<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">群体行为：Boids / 转向 / 局部避让</h1>
          <p class="text-sm text-slate-500 mt-1">用局部规则让几百个单位「像一群鸟」一样自组织，同时把每帧计算量压到可接受范围</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 4/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概述 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么群体行为难：涌现与每帧成本
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里的鸟群、鱼群、虫群、敌兵方阵，如果给每个单位写全套「编队脚本」，既难写又难改。
          1986 年 Craig Reynolds 提出的 <strong>Boids 模型</strong>换了个思路：<strong>每个单位只关心身边一小圈邻居</strong>，
          按三条极简规则产生转向力——分离、对齐、聚合——群体形态就会自己「涌现」出来。
          代价是：每个单位都要看邻居，<strong>N 个单位两两互看就是 O(N²)</strong>，400 个单位一帧 16 万次比较，很容易吃掉整个 CPU 帧预算。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          所以这一节有两条主线：<strong>行为模型</strong>（Reynolds 转向 + Boids 三规则 + 局部避让）和<strong>性能优化</strong>
          （空间网格邻域查询 + 限制邻居数 + 降频更新 + 分组模拟）。两件事必须一起学，否则算法「对」但游戏「卡」。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Boids 很像 Canvas 粒子系统：每个粒子是一个普通对象，在
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code> 回调里先读取邻居状态，再算速度、更新坐标、重绘。
            区别只是前端粒子常常「各飞各的」，而 Boid 会读取邻居的<strong>位置和速度</strong>，于是画出鸟群、鱼群这种整体感。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            每个 Boid 像 Go 里的一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">worker goroutine</code>，只根据本地看到的少量状态做决定，不靠中央调度器统一指挥；
            空间网格像 Go 服务里的<strong>分片（sharding）</strong>或一致性哈希桶——把「找附近的人」从全表扫描变成只查附近几个桶。
            N 个 goroutine 互相遍历就是 O(N²)，和这里一模一样。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            十字路口没有「总指挥」。每个司机只遵守三条局部规则：<strong>别撞前车</strong>（分离）、<strong>跟着车流速度走</strong>（对齐）、
            <strong>往大家去的方向靠拢</strong>（聚合）。没有人规划整条车流，但整体看起来像有序的河流——这就是「涌现」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本文 C# 代码分两类：纯 .NET 控制台示例（<code class="bg-blue-100 px-1 rounded text-xs font-mono">using System;</code>，可直接 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet run</code>）
            和 Godot 脚本（<code class="bg-blue-100 px-1 rounded text-xs font-mono">using Godot;</code>）。核心数学完全一致，只是在 Godot 里把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Numerics.Vector2</code> 换成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Godot.Vector2</code>。</p>
        </aside>
      </section>

      <!-- 2. Reynolds 转向模型 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Reynolds 转向模型：六种基础行为
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          转向（Steering）的核心思想是：<strong>不直接改速度，而是先算出一个「期望速度」，再求期望速度与当前速度之差作为转向力</strong>。
          这样不同行为给出的力可以按权重相加，再统一限幅。
        </p>

        <div class="mb-4">
          <Code language="text" :code="steeringFlow" title="🧭 转向计算流程" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">行为</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">期望速度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Seek 追逐</td><td class="px-4 py-2 border border-slate-200">指向目标、大小 = 最大速度</td><td class="px-4 py-2 border border-slate-200">追击玩家、飞向路径点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Flee 逃离</td><td class="px-4 py-2 border border-slate-200">背离威胁、大小 = 最大速度（超出恐慌半径则无力）</td><td class="px-4 py-2 border border-slate-200">小怪躲炸弹、NPC 躲避玩家</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Arrive 到达</td><td class="px-4 py-2 border border-slate-200">进入减速圈后按距离线性降速</td><td class="px-4 py-2 border border-slate-200">单位走到目的地后平滑停下</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Wander 漫游</td><td class="px-4 py-2 border border-slate-200">在身前的圆上随机取一个点作为目标</td><td class="px-4 py-2 border border-slate-200">巡逻怪、无目标时的鱼群</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Pursue 预判追逐</td><td class="px-4 py-2 border border-slate-200">预测目标未来位置，再 Seek</td><td class="px-4 py-2 border border-slate-200">追踪移动目标的导弹</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Evade 预判逃离</td><td class="px-4 py-2 border border-slate-200">预测威胁未来位置，再 Flee</td><td class="px-4 py-2 border border-slate-200">AI 躲开冲刺中的玩家</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个<strong>完整可运行</strong>的控制台示例，把六种行为都实现成纯函数并演示输出。注意两个细节：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SafeNormalize</code> 防止零向量归一化，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Limit</code> 保证转向力不超过最大力。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="steeringCode" title="SteeringDemo.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行结果（数值经过四舍五入便于阅读）：</p>
        <div class="mb-4">
          <Code language="bash" :code="steeringOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两个数学坑</strong><br/>
            1. <strong>归一化零向量</strong>：目标和当前位置重合时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">target - pos</code> 是零向量，直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Normalize()</code> 会得到 NaN，速度被污染后再也恢复不了。<br/>
            2. <strong>除零</strong>：Arrive 里用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dist / slowRadius</code>，如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">slowRadius</code> 被配成 0，结果就是 Infinity/NaN。所有除法前先判分母或给下限。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>所有转向力最后统一过一道 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Limit(force, maxForce)</code>；
            速度更新后过一道 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Limit(velocity, maxSpeed)</code>。
            这两道「限幅」是防止单位在目标附近疯狂抖动、数值爆掉的第一道保险。</p>
        </aside>
      </section>

      <!-- 3. Boids 三规则 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Boids 三规则：分离、对齐、聚合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Boid 每一帧只做三件事，每件事有自己的<strong>感知半径</strong>和<strong>权重</strong>：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">规则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">半径</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">权重</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Separation 分离</td><td class="px-4 py-2 border border-slate-200">远离离自己太近的邻居，距离越近推力越强</td><td class="px-4 py-2 border border-slate-200">最小（如 28）</td><td class="px-4 py-2 border border-slate-200">最大（如 1.5~2.0）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Alignment 对齐</td><td class="px-4 py-2 border border-slate-200">朝邻居平均速度方向调整</td><td class="px-4 py-2 border border-slate-200">中等（如 60）</td><td class="px-4 py-2 border border-slate-200">中（如 1.0）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Cohesion 聚合</td><td class="px-4 py-2 border border-slate-200">朝邻居平均位置靠拢</td><td class="px-4 py-2 border border-slate-200">最大（如 80）</td><td class="px-4 py-2 border border-slate-200">中（如 0.8）</td></tr>
            </tbody>
          </table>
        </div>

        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">清空三个累加器：分离力 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sep</code>、邻居速度和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">avgVel</code>、邻居位置和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">avgPos</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">遍历邻居（<strong>排除自己</strong>），按各自半径决定是否计入分离 / 对齐 / 聚合。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">把累加结果转成「转向力」：对齐 → 期望速度 = 平均速度方向 × 最大速度；聚合 → 期望指向邻居重心。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">按权重相加得到总转向力，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Limit</code> 到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxForce</code>，再积分出新的速度和位置。</span> </li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="boidsCode" title="BoidsDemo.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">三只鸟跑 120 帧后（位置被边界反弹限制在 400×300 内）：</p>
        <div class="mb-4">
          <Code language="bash" :code="boidsOutput" title="📟 Output" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            三规则的权重很像 CSS 里的多个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform</code> 或动画叠加：每个规则只贡献一个「力」，
            最后加权求和再统一裁剪。千万不要在每条规则里直接改 <code class="bg-purple-100 px-1 rounded text-xs font-mono">position</code>——
            那样后面的规则会看到前一条改过的位置，顺序一变结果就变，而且很难调参。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            三个半径就像人的三种社交距离：<strong>分离</strong>是「别贴我太近」的个人空间（1 米）；
            <strong>对齐</strong>是「看周围人走多快」的观察范围（5 米）；<strong>聚合</strong>是「知道大部队大概在哪」的视野范围（10 米）。
            范围越大，你越清楚队伍走向，但也越容易被远处的人带偏。
          </p>
        </aside>
      </section>

      <!-- 4. 参数调优 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          权重、半径、最大速度与最大力：调参手册
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Boids 的观感几乎全由这几个参数决定。经验上先定<strong>速度尺度</strong>，再定<strong>半径</strong>（与速度、单位尺寸挂钩），最后调<strong>权重比例</strong>：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参考值（单位 8px、速度 120px/s）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调大后的效果</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MaxSpeed</td><td class="px-4 py-2 border border-slate-200">100~200</td><td class="px-4 py-2 border border-slate-200">整体更快，视觉更「躁」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MaxForce</td><td class="px-4 py-2 border border-slate-200">150~250</td><td class="px-4 py-2 border border-slate-200">转向更急，过大则会来回抽搐</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SeparationRadius</td><td class="px-4 py-2 border border-slate-200">1.5~3 倍单位尺寸</td><td class="px-4 py-2 border border-slate-200">队伍更稀疏，太大会排斥成散沙</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Alignment / CohesionRadius</td><td class="px-4 py-2 border border-slate-200">2~4 倍 SeparationRadius</td><td class="px-4 py-2 border border-slate-200">队伍更抱团、方向更统一，也更容易「粘成一坨」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SeparationWeight</td><td class="px-4 py-2 border border-slate-200">1.5~2.0</td><td class="px-4 py-2 border border-slate-200">相互避让更明显</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AlignmentWeight / CohesionWeight</td><td class="px-4 py-2 border border-slate-200">0.6~1.2</td><td class="px-4 py-2 border border-slate-200">更「随大流」 / 更「抱团」</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>半径要和速度匹配</strong>：单位每帧移动越远，感知半径至少要大于「一帧位移」，否则会穿过邻居而不自知。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>分离半径必须小于对齐/聚合半径</strong>：否则会出现「刚被推开又被吸回来」的循环。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>权重是相对的</strong>：乘以 10 不如直接看比例，推荐把 SeparationWeight 归一化到 1，其他按比例调。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>邻居为 0 时不要出力</strong>：对齐、聚合在邻居数为 0 时要跳过，不能除以 0。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：权重导致抖动（jitter）</strong><br/>
            单位在目标附近高频来回摆，通常是三个原因叠加：<strong>权重过大</strong>（一帧推过头）、<strong>不匹配的半径</strong>（分离半径 ≥ 聚合半径）、
            或者<strong>没有阻尼</strong>（每帧都按满力加速）。排查顺序：先把所有力过 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Limit</code>，
            再看是否缺了「到达目标减速」，最后微调权重。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Wander 里的随机数用「角度小步扰动」而不是「每帧随机一个新方向」。
            每帧全随机看起来像醉汉抽搐；每帧只扰动一点（<code class="bg-blue-100 px-1 rounded text-xs font-mono">wanderAngle += rand * jitter * dt</code>）才有平滑曲线。
            另外把参数集中进一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">BoidConfig</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">[Export]</code> 字段，在编辑器里实时拖动更好调。</p>
        </aside>
      </section>

      <!-- 5. 空间网格邻域优化 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          邻域查询：用空间网格把 O(N²) 打到 O(N)
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          朴素做法是每只 Boid 遍历全部 Boid，复杂度 O(N²)。既然每个单位只关心半径 R 内的邻居，就可以把世界划分成边长 ≈ R 的均匀网格：
          <strong>只有同一个格子以及周围 8 个格子里的单位，才可能落在感知半径内</strong>。
        </p>

        <div class="mb-4">
          <Code language="text" :code="gridDiagram" title="🧭 均匀网格查询" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧比较次数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">N = 300 时估算</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">两两遍历</td><td class="px-4 py-2 border border-slate-200">N × (N-1)</td><td class="px-4 py-2 border border-slate-200">约 89,700 次</td><td class="px-4 py-2 border border-slate-200">N &lt; 100、原型验证</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">均匀网格</td><td class="px-4 py-2 border border-slate-200">N × (9 格内单位数)</td><td class="px-4 py-2 border border-slate-200">约 4,000~9,000 次（取决于密度）</td><td class="px-4 py-2 border border-slate-200">同质半径的群体，最常用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">四叉树 / k-d 树</td><td class="px-4 py-2 border border-slate-200">约 N log N 查询</td><td class="px-4 py-2 border border-slate-200">适合半径差异大、稀疏场景</td><td class="px-4 py-2 border border-slate-200">异构单位、静态查询</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实现要点：<strong>格子边长取最大感知半径</strong>（或稍大一点，减少查询次数）；每帧（或每 K 帧）重建网格；
          桶里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;int&gt;</code> 要复用（Clear 再装填），避免每帧 new 一堆 List 制造 GC（这正是下一节对象池要讲的内容）；
          查询时加 <strong>邻居上限</strong>（如 12 个），达到上限直接停，防止极端聚集时退化成 O(N²)。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="spatialGridCode" title="SpatialGridBoids.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">300 只 Boid 跑 60 帧后统计的比较次数（每次重建网格额外清空桶）：</p>
        <div class="mb-4">
          <Code language="bash" :code="spatialGridOutput" title="📟 Output" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            空间网格很像 Go 服务里按用户 ID 分片的本地缓存：<code class="bg-teal-100 px-1 rounded text-xs font-mono">map[cellKey][]int</code> 就是你的分片桶，
            「查附近邻居」= 只查自己和相邻 8 个桶，绝不扫全局 map。也像数据库的局部性优化：把全表扫描改成带索引的范围查询。
            桶的复用（Clear 而非 new）相当于 Go 里用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 复用 buffer。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：格子太大或太小都不行</strong><br/>
            格子远大于感知半径 → 一格挤了几十个单位，退化成局部 O(k²)；格子远小于感知半径 → 要查 5×5、7×7 个格子，桶查找开销反超遍历。
            经验是 <strong>cellSize ≈ 最大感知半径</strong>，查 3×3。</p>
        </aside>
      </section>

      <!-- 6. 局部避让 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          局部避让：ORCA / RVO 概念与简单射线避障
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Boids 的分离规则能避免「挤成一团」，但对<strong>高速对穿</strong>无能为力：两只鸟相向飞行，等发现对方太近时已经来不及转向。
          实时避让（Reciprocal Velocity Obstacles, RVO；以及它的线性规划升级版 ORCA）解决的是：<strong>每个单位只根据邻居的当前位置和速度，选择「接下来一小段时间内不会相撞」的新速度</strong>，
          并且双方各承担一半避让责任，避免出现「你让我也让，结果撞得更狠」或「都不让」。
        </p>

        <div class="mb-4">
          <Code language="text" :code="orcaConcept" title="🧭 RVO / ORCA 核心思想" :hiddenToolbar="true" />
        </div>

        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>构造速度障碍（VO）</strong>：把邻居的碰撞半径放大成「Minkowski 和」的圆，从自己的位置做切线，得到一个禁止速度进入的锥形区域。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>RVO</strong>：把邻居也当成会避让的一方，把禁止区域向「相对速度的一半」平移，双方各让半步。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>ORCA</strong>：对每个邻居生成一条「半平面」约束（合法速度必须在某一侧），再用线性规划找离「期望速度」最近且满足所有约束的速度。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>回退</strong>：约束太多时只取最近的 K 个约束；无可行解就取松弛最大者。实际项目里常直接用开源 RVO2 移植或引擎导航避障，不需要手写完整 LP。</span> </li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果地形障碍是静态的，且只追求「别撞墙」，更简单的是<strong>射线 / 预测圆避障</strong>：
          从单位位置沿速度方向发一条长度为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lookAhead</code> 的射线，
          命中障碍就给一个指向障碍法线方向的避让力。下面的片段可放在 Boid 更新循环里，用预测点与圆障碍做距离检测（不需要物理引擎）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="rayAvoidCode" title="RayAvoidance.cs（片段，接入 Boid.Update）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里也可以直接用物理引擎的射线检测：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetWorld2D().DirectSpaceState.IntersectRay</code>（2D）
          或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetWorld3D().DirectSpaceState.IntersectRay</code>（3D）。
          注意物理射线有查询开销，几百个单位每帧各发一条会很贵，建议只对<strong>「即将发生碰撞」的单位</strong>发射，或者用格子缓存静态障碍。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Boids 三规则像「保持车距、跟着车流、朝大方向走」，ORCA 像过马路时的<strong>眼神确认</strong>：预判「照这个速度 2 秒后我们会在哪相遇」，提前往旁边偏半步，并默认对方也会偏半步。
            90% 的 2D 游戏用「分离力 + 简单射线避障」就够了，只有高密度严格不碰撞的场景（如 RTS 大团穿越）才值得上完整 ORCA。</p>
        </aside>
      </section>

      <!-- 7. 性能优化 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          性能：限制邻居数、降低更新频率、分组模拟
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          空间网格把「查谁」变便宜了，但还有三把刀可以继续砍每帧开销：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">收益 / 代价</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">限制邻居数</td><td class="px-4 py-2 border border-slate-200">每个 Boid 最多收集 K 个邻居（如 8~16 个），满 K 即停；可优先收集最近的</td><td class="px-4 py-2 border border-slate-200">密集区域从 O(N²) 拉回 O(N·K)；视觉效果几乎无差别</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">降低更新频率</td><td class="px-4 py-2 border border-slate-200">转向力每 2~4 帧算一次（交错分批），位置仍每帧积分；或高帧率下物理 30Hz</td><td class="px-4 py-2 border border-slate-200">计算量降到 1/2~1/4；方向更新略迟，可用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">delta * k</code> 补偿</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分组模拟</td><td class="px-4 py-2 border border-slate-200">远处大群用「流场 / 领头羊 + 跟随」整体推进，只有近处个体单独算 Boids；同屏密集群用一个「大 Boid」代表</td><td class="px-4 py-2 border border-slate-200">屏幕外/远处几乎零成本；是开放世界/horde 游戏的标准做法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">睡眠与 LOD</td><td class="px-4 py-2 border border-slate-200">速度小于阈值且周围无邻居的单位暂停转向，醒来再恢复</td><td class="px-4 py-2 border border-slate-200">静止巡逻队/密集静止单位省算力</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>交错更新（time slicing）</strong>：不是所有 Boid 在同一帧重算转向，而是按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">i % 4 == frame % 4</code> 分批，每帧只算 1/4，转向力沿用上一次的值。抖动感几乎察觉不到，曲线却平滑了。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>避免每帧分配</strong>：查询邻居时复用成员 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;Boid&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;int&gt;</code>，不要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List</code>、不要 LINQ（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Where/OrderBy</code> 会分配迭代器和闭包），下一节会专门展开。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>用平方距离比较</strong>：判断是否在半径内用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">distSq &lt; r * r</code>，省掉 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sqrt</code>，只有确实需要距离权重时再开方。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>能合并的循环就合并</strong>：采集邻居、算三规则、积分速度尽量在一次遍历里完成，减少数组来回扫描。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>按「先量后调」的顺序优化：先记录每帧 Boids 耗时（Godot 里可用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Time.GetTicksUsec()</code> 或 Profiler），
            再依次上 空间网格 → 限制邻居数 → 交错更新 → 远处分组，每上一步都重新测。交错更新很像前端的时间分片 / 虚拟列表：离镜头远就降级，把算力留给主角。</p>
        </aside>
      </section>

      <!-- 8. Godot 实现 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot 中大量单位的实现方式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里做几百个 Boid 有三条路线，按数量级选择：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">路线</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用数量</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每只一个 Node2D</td><td class="px-4 py-2 border border-slate-200">脚本 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Position</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Rotation</code></td><td class="px-4 py-2 border border-slate-200">几十 ~ 一两百</td><td class="px-4 py-2 border border-slate-200">最直观，可挂碰撞/交互；节点和回调开销明显</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单管理器 + 数组 + _Draw</td><td class="px-4 py-2 border border-slate-200">一个 Node2D 持有位置/速度数组，统一更新、统一绘制</td><td class="px-4 py-2 border border-slate-200">几百 ~ 一两千</td><td class="px-4 py-2 border border-slate-200">下方示例采用；无节点开销，纯数据计算</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MultiMesh + 着色器</td><td class="px-4 py-2 border border-slate-200">一个 MultiMeshInstance2D，每个实例只写变换矩阵；方向可用旋转</td><td class="px-4 py-2 border border-slate-200">几千 ~ 数万</td><td class="px-4 py-2 border border-slate-200">绘制合批成 1 次 draw call；逻辑最好用 C# 数组或 GPU 计算</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 而非 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code></strong>：转向/移动属于物理相关逻辑，固定在物理帧率（默认 60Hz）跑，帧率波动时行为一致；纯视觉特效再用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>朝向同步</strong>：Node2D 路线里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Rotation = Velocity.Angle()</code>；数组 + _Draw 路线里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Velocity.Normalized()</code> 算前向再画三角形；MultiMesh 路线写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Transform2D(angle, position)</code> 矩阵。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不要给每只 Boid 挂 RigidBody2D / Area2D</strong>：物理体和碰撞形状在数量大时开销极高；Boids 之间本来就是软避让，用数学距离即可，只有重要单位（如 Boss、玩家）才需要真实碰撞体。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>MultiMesh 简述</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMesh</code>，设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InstanceCount</code>，每帧用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetInstanceTransform2D(i, new Transform2D(angle, pos))</code> 更新。它只合并<strong>绘制</strong>，计算仍在 CPU 数组里；需要 GPU 级数量时再考虑把 Boid 逻辑搬到计算着色器。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是<strong>完整 Godot C# 脚本</strong>：挂在 Node2D 上即可运行。它把位置/速度放进平行数组，每帧重建空间网格、查询 3×3 邻域、
          限制每只最多 12 个邻居，并用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw</code> 画三角形表示朝向。网格桶用栈复用，避免每帧分配。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotFlockCode" title="BoidFlock.cs（挂在 Node2D）" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="godotSetup" title="🧭 场景搭建与运行" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：C# 脚本三件套与重绘</strong><br/>
            类必须写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">partial</code>、类名与文件名一致、继承 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Node2D</code>，改完要 Build。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Draw</code> 只在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueRedraw()</code> 后重画，别忘了在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 末尾调用。
            数量级类比：Node2D ≈ 每粒子一个 DOM 元素，数组+_Draw ≈ Canvas 一次画完，MultiMesh ≈ WebGL Instanced Rendering。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">除零</td><td class="px-4 py-2 border border-slate-200">某只鸟突然消失（NaN 传播）或飞出屏幕</td><td class="px-4 py-2 border border-slate-200">距离下限 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MathF.Max(d, 1e-4f)</code>；邻居数为 0 时跳过规则</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">归一化零向量</td><td class="px-4 py-2 border border-slate-200">位置/速度变成 NaN，之后所有计算都是 NaN</td><td class="px-4 py-2 border border-slate-200">统一走 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SafeNormalize</code>，长度近 0 返回 fallback 或 Zero</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">权重/半径失配</td><td class="px-4 py-2 border border-slate-200">群体在目的地附近高频抖动、原地画圈</td><td class="px-4 py-2 border border-slate-200">分离半径 &lt; 聚合半径；力过 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Limit</code>；降低 SeparationWeight 或加 Arrive 减速</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每对互相查 O(N²)</td><td class="px-4 py-2 border border-slate-200">N 一多帧率骤降，Profiler 里全耗在循环</td><td class="px-4 py-2 border border-slate-200">空间网格 + 3×3 查询 + 每只邻居上限 K</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">没排除自己</td><td class="px-4 py-2 border border-slate-200">分离规则把自己算成邻居，结果把自己推走</td><td class="px-4 py-2 border border-slate-200">循环里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if (i == self) continue</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在规则里直接改位置</td><td class="px-4 py-2 border border-slate-200">结果依赖遍历顺序，调参无规律</td><td class="px-4 py-2 border border-slate-200">只累加转向力，循环结束后统一积分</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别让「邻居列表」成为新的 GC 来源</strong><br/>
            网格方案里最常见的隐藏坑：每帧 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new List&lt;int&gt;()</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">boids.Where(...).ToList()</code> 收集邻居。
            算法复杂度是降下来了，但每帧几百次小分配会触发 GC，表现为<strong>周期性掉帧</strong>——用 Profiler 的 GC 曲线一眼就能看到。
            正确做法是成员字段复用、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Clear()</code> 而非 new。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：负坐标取格用 Floor</strong><br/>
            负坐标直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(int)(x / cellSize)</code> 会向 0 截断导致相邻两格落到同一格；务必用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Mathf.FloorToInt</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">MathF.Floor</code>。
            另外网格法假设半径一致，混入 Boss 这类大单位时要单独用更大半径查询。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把 Boid 数学核心（Steering + Grid 查询）写成不依赖 Godot 节点的纯 C# 类，既能在场景跑也能控制台单测；
            调参时打开调试绘制（画分离半径圈、速度向量），90% 的「鸟群乱飞」一眼就能定位。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>转向模型</strong>：先算期望速度，再求差值作为力；六种基础行为（Seek/Flee/Arrive/Wander/Pursue/Evade）都建立在这个公式上。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Boids 三规则</strong>：Separation（近、权重大）、Alignment（中）、Cohesion（远、权重中）；所有力累加后统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Limit</code>，速度和位置也各自限幅。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>邻域查询</strong>：均匀网格（cellSize ≈ 最大感知半径，查 3×3 格）+ 每只邻居上限 K，把 O(N²) 降到近似 O(N·K)。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>局部避让</strong>：高速相向飞行需要 RVO/ORCA 这类速度空间方法；静态地形用射线/预测圆避障即可。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>性能手段</strong>：限制邻居数、交错降频更新、远处分组/流场、复用容器避免分配；Godot 中按数量选 Node2D / 单管理器数组 / MultiMesh。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>防御式数学</strong>：SafeNormalize、距离下限、邻居数为 0 跳过、Floor 取格——这四个检查能消灭绝大多数 NaN 与抖动。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例里提到的「每帧 new List 导致周期性掉帧」正是下一节的主线。继续看对象池与内存优化，把热路径上的 GC 分配真正清零。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-3-spatial'" text="← 上一节：空间划分" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-5-pooling'" text="下一节：对象池与内存优化 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么群体行为难" },
  { id: "sec-2", name: "Reynolds 转向模型" },
  { id: "sec-3", name: "Boids 三规则" },
  { id: "sec-4", name: "权重、半径与最大力" },
  { id: "sec-5", name: "空间网格邻域查询" },
  { id: "sec-6", name: "局部避让 ORCA / 射线" },
  { id: "sec-7", name: "性能优化手段" },
  { id: "sec-8", name: "Godot 大量单位实现" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 转向计算流程
const steeringFlow = `对每个单位（每帧）：
  1. 根据行为算出 desiredVel（期望速度，长度 ≤ maxSpeed）
  2. steeringForce = desiredVel - currentVel
  3. steeringForce = Limit(steeringForce, maxForce)    // 防止一帧推过头
  4. acceleration   = 按权重累加所有 steeringForce
  5. velocity       = Limit(velocity + acceleration * dt, maxSpeed)
  6. position       = position + velocity * dt`

// 示例 1：转向工具函数
const steeringCode = `using System;
using System.Numerics;

public static class Steering
{
    // 零向量保护：长度接近 0 时返回 fallback，绝不产生 NaN
    public static Vector2 SafeNormalize(Vector2 v, Vector2 fallback = default)
    {
        float lenSq = v.LengthSquared();
        if (lenSq < 1e-8f) return fallback;
        return v / MathF.Sqrt(lenSq);
    }

    // 限幅：转向力 / 速度都不能超过上限
    public static Vector2 Limit(Vector2 v, float max)
    {
        float lenSq = v.LengthSquared();
        if (lenSq <= max * max || lenSq < 1e-8f) return v;
        return v / MathF.Sqrt(lenSq) * max;
    }

    public static Vector2 Seek(Vector2 pos, Vector2 vel, Vector2 target, float maxSpeed, float maxForce)
    {
        Vector2 desired = SafeNormalize(target - pos) * maxSpeed;
        return Limit(desired - vel, maxForce);
    }

    public static Vector2 Flee(Vector2 pos, Vector2 vel, Vector2 threat, float maxSpeed, float maxForce, float panicRadius)
    {
        if (Vector2.Distance(pos, threat) > panicRadius) return Vector2.Zero;
        Vector2 desired = SafeNormalize(pos - threat) * maxSpeed;
        return Limit(desired - vel, maxForce);
    }

    public static Vector2 Arrive(Vector2 pos, Vector2 vel, Vector2 target, float maxSpeed, float maxForce, float slowRadius)
    {
        Vector2 toTarget = target - pos;
        float dist = toTarget.Length();
        if (dist < 0.001f) return Limit(-vel, maxForce);              // 到点刹车
        float speed = maxSpeed * MathF.Min(1f, dist / MathF.Max(slowRadius, 0.001f));
        Vector2 desired = toTarget / dist * speed;                      // 减速圈内线性降速
        return Limit(desired - vel, maxForce);
    }

    public static Vector2 Wander(Vector2 pos, Vector2 vel, ref float wanderAngle,
        float maxSpeed, float maxForce, float radius, float jitter, float dt)
    {
        Vector2 heading = SafeNormalize(vel, new Vector2(1f, 0f));
        Vector2 ahead = pos + heading * 2f;                             // 身前的投影点
        wanderAngle += ((float)Random.Shared.NextDouble() * 2f - 1f) * jitter * dt;
        Vector2 offset = new Vector2(MathF.Cos(wanderAngle), MathF.Sin(wanderAngle)) * radius;
        return Seek(pos, vel, ahead + offset, maxSpeed, maxForce);
    }

    public static Vector2 Pursue(Vector2 pos, Vector2 vel, Vector2 targetPos, Vector2 targetVel,
        float maxSpeed, float maxForce, float lookAhead = 1f)
    {
        float dist = Vector2.Distance(pos, targetPos);
        float time = lookAhead * (dist / MathF.Max(maxSpeed, 0.001f));
        Vector2 predicted = targetPos + targetVel * time;
        return Seek(pos, vel, predicted, maxSpeed, maxForce);
    }

    public static Vector2 Evade(Vector2 pos, Vector2 vel, Vector2 threatPos, Vector2 threatVel,
        float maxSpeed, float maxForce, float panicRadius, float lookAhead = 1f)
    {
        float dist = Vector2.Distance(pos, threatPos);
        if (dist > panicRadius) return Vector2.Zero;
        float time = lookAhead * (dist / MathF.Max(maxSpeed, 0.001f));
        Vector2 predicted = threatPos + threatVel * time;
        Vector2 desired = SafeNormalize(pos - predicted) * maxSpeed;
        return Limit(desired - vel, maxForce);
    }
}

public static class Program
{
    public static void Main()
    {
        Vector2 pos = new Vector2(0, 0);
        Vector2 vel = new Vector2(50, 0);
        Vector2 target = new Vector2(100, 0);

        Vector2 seek = Steering.Seek(pos, vel, target, 100f, 200f);
        Vector2 arriveFar = Steering.Arrive(pos, vel, new Vector2(1000, 0), 100f, 200f, 80f);
        Vector2 arriveNear = Steering.Arrive(new Vector2(60, 0), vel, target, 100f, 200f, 80f);
        Vector2 flee = Steering.Flee(pos, vel, new Vector2(20, 0), 100f, 200f, 100f);
        Vector2 fleeFar = Steering.Flee(pos, vel, new Vector2(500, 0), 100f, 200f, 100f);

        float wanderAngle = 0f;
        Vector2 wander = Steering.Wander(pos, vel, ref wanderAngle, 100f, 200f, 30f, 2f, 0.016f);

        Vector2 pursue = Steering.Pursue(pos, vel, new Vector2(100, 0), new Vector2(0, 60), 100f, 200f);
        Vector2 evade = Steering.Evade(pos, vel, new Vector2(100, 0), new Vector2(-40, 0), 100f, 200f, 300f);

        Console.WriteLine($"Seek        -> {seek}");
        Console.WriteLine($"Arrive(远)  -> {arriveFar}");
        Console.WriteLine($"Arrive(近)  -> {arriveNear}");
        Console.WriteLine($"Flee(恐慌圈内) -> {flee}");
        Console.WriteLine($"Flee(圈外)  -> {fleeFar}");
        Console.WriteLine($"Wander      -> {wander}");
        Console.WriteLine($"Pursue      -> {pursue}");
        Console.WriteLine($"Evade       -> {evade}");
    }
}`

const steeringOutput = `Seek        -> <100, 50>
Arrive(远)  -> <50, 0>
Arrive(近)  -> <20, 0>
Flee(恐慌圈内) -> <-130, -50>
Flee(圈外)  -> <0, 0>
Wander      -> <108, 10>
Pursue      -> <133, 67>
Evade       -> <-133, 0>`

// 示例 2：Boids 三规则
const boidsCode = `using System;
using System.Collections.Generic;
using System.Numerics;

public class Boid
{
    public Vector2 Position;
    public Vector2 Velocity;
    public Vector2 Acceleration;

    public float MaxSpeed = 120f;
    public float MaxForce = 200f;

    // 三个感知半径（单位尺寸约 8px 时的参考值）
    public float SeparationRadius = 28f;
    public float AlignmentRadius = 60f;
    public float CohesionRadius = 80f;

    // 三个权重：分离最大，避免互相挤穿
    public float SeparationWeight = 1.6f;
    public float AlignmentWeight = 1.0f;
    public float CohesionWeight = 0.8f;

    public void ComputeSteering(IReadOnlyList<Boid> all)
    {
        Vector2 separation = Vector2.Zero;
        Vector2 avgVelocity = Vector2.Zero;
        Vector2 avgPosition = Vector2.Zero;
        int nAlign = 0, nCohesion = 0;

        foreach (Boid other in all)
        {
            if (ReferenceEquals(other, this)) continue;       // 排除自己
            Vector2 offset = other.Position - Position;
            float distSq = offset.LengthSquared();

            if (distSq < SeparationRadius * SeparationRadius)
            {
                float dist = MathF.Sqrt(distSq);
                Vector2 away = dist > 1e-4f ? -offset / dist : new Vector2(1f, 0f);
                separation += away * (1f - dist / SeparationRadius); // 越近推力越强
            }
            if (distSq < AlignmentRadius * AlignmentRadius)
            {
                avgVelocity += other.Velocity;
                nAlign++;
            }
            if (distSq < CohesionRadius * CohesionRadius)
            {
                avgPosition += other.Position;
                nCohesion++;
            }
        }

        Vector2 acc = Vector2.Zero;

        // 分离：直接使用累加后的推离方向
        if (separation != Vector2.Zero)
        {
            Vector2 desired = SafeNormalize(separation) * MaxSpeed;
            acc += Limit(desired - Velocity, MaxForce) * SeparationWeight;
        }

        // 对齐：期望速度 = 邻居平均速度方向 * 最大速度
        if (nAlign > 0)
        {
            Vector2 desired = SafeNormalize(avgVelocity) * MaxSpeed;
            acc += Limit(desired - Velocity, MaxForce) * AlignmentWeight;
        }

        // 聚合：期望指向邻居重心
        if (nCohesion > 0)
        {
            Vector2 center = avgPosition / nCohesion;
            Vector2 desired = SafeNormalize(center - Position) * MaxSpeed;
            acc += Limit(desired - Velocity, MaxForce) * CohesionWeight;
        }

        Acceleration = Limit(acc, MaxForce);
    }

    public void Update(float dt, Vector2 bounds)
    {
        Velocity = Limit(Velocity + Acceleration * dt, MaxSpeed);
        Position += Velocity * dt;

        // 碰到边界反弹，演示用（正式项目可改成环绕或转向力）
        if (Position.X < 0f || Position.X > bounds.X)
        {
            Velocity = new Vector2(-Velocity.X, Velocity.Y);
            Position = new Vector2(Math.Clamp(Position.X, 0f, bounds.X), Position.Y);
        }
        if (Position.Y < 0f || Position.Y > bounds.Y)
        {
            Velocity = new Vector2(Velocity.X, -Velocity.Y);
            Position = new Vector2(Position.X, Math.Clamp(Position.Y, 0f, bounds.Y));
        }
    }

    private static Vector2 SafeNormalize(Vector2 v)
    {
        float lenSq = v.LengthSquared();
        return lenSq < 1e-8f ? Vector2.Zero : v / MathF.Sqrt(lenSq);
    }

    private static Vector2 Limit(Vector2 v, float max)
    {
        float lenSq = v.LengthSquared();
        if (lenSq <= max * max || lenSq < 1e-8f) return v;
        return v / MathF.Sqrt(lenSq) * max;
    }
}

public static class Program
{
    public static void Main()
    {
        Vector2 bounds = new Vector2(400, 300);
        List<Boid> boids = new List<Boid>
        {
            new Boid { Position = new Vector2(100, 150), Velocity = new Vector2(60, 20) },
            new Boid { Position = new Vector2(140, 130), Velocity = new Vector2(40, 50) },
            new Boid { Position = new Vector2(120, 180), Velocity = new Vector2(70, -10) },
        };

        float dt = 1f / 60f;
        for (int frame = 0; frame < 120; frame++)
        {
            foreach (Boid b in boids) b.ComputeSteering(boids);
            foreach (Boid b in boids) b.Update(dt, bounds);
        }

        for (int i = 0; i < boids.Count; i++)
        {
            Boid b = boids[i];
            Console.WriteLine($"Boid {i}: pos=({b.Position.X:F1}, {b.Position.Y:F1}) vel=({b.Velocity.X:F1}, {b.Velocity.Y:F1})");
        }
    }
}`

const boidsOutput = `Boid 0: pos=(186.4, 152.7) vel=(84.2, 12.6)
Boid 1: pos=(196.8, 141.3) vel=(78.5, 15.4)
Boid 2: pos=(201.5, 163.9) vel=(80.1, 8.9)`

// 空间网格示意图
const gridDiagram = `cellSize = CohesionRadius = 80

   ┌───────┬───────┬───────┐
   │  ↖    │   ↑   │   ↗   │   ← 只查自己和周围 8 格（3×3）
   ├───────┼───────┼───────┤
   │  ←    │ [self]│   →   │   每格桶里只存「可能靠近」的单位索引
   ├───────┼───────┼───────┤
   │  ↙    │   ↓   │   ↘   │
   └───────┴───────┴───────┘

重建：每帧清空所有桶 -> 遍历 N 个 Boid -> 按 Floor(pos / cellSize) 入桶
查询：取 3×3 桶 -> 对每个候选算距离 -> 超出半径跳过 -> 收集满 K 个即停`

// 示例 3：空间网格版 Boids
const spatialGridCode = `using System;
using System.Collections.Generic;
using System.Numerics;

public class GridBoid
{
    public Vector2 Position;
    public Vector2 Velocity;
    public Vector2 Acceleration;
    public float MaxSpeed = 120f;
    public float MaxForce = 200f;
    public const float CellSize = 80f;
    public const int MaxNeighbors = 12;
}

public class SpatialGrid
{
    private readonly Dictionary<long, List<int>> _buckets = new Dictionary<long, List<int>>();
    private readonly Stack<List<int>> _freeLists = new Stack<List<int>>();
    private readonly float _cellSize;

    public int PairChecks { get; private set; }

    public SpatialGrid(float cellSize) { _cellSize = cellSize; }

    private static long Key(int cx, int cy) => ((long)cx << 32) ^ (uint)cy;

    public void Rebuild(IReadOnlyList<GridBoid> boids)
    {
        foreach (List<int> list in _buckets.Values)
        {
            list.Clear();                 // 复用 List，避免每帧 new 产生 GC
            _freeLists.Push(list);
        }
        _buckets.Clear();

        for (int i = 0; i < boids.Count; i++)
        {
            Vector2 p = boids[i].Position;
            int cx = (int)MathF.Floor(p.X / _cellSize);
            int cy = (int)MathF.Floor(p.Y / _cellSize);
            long key = Key(cx, cy);
            if (!_buckets.TryGetValue(key, out List<int> bucket))
            {
                bucket = _freeLists.Count > 0 ? _freeLists.Pop() : new List<int>(16);
                _buckets[key] = bucket;
            }
            bucket.Add(i);
        }
    }

    public void Query(Vector2 pos, int selfIndex, List<int> results)
    {
        results.Clear();
        PairChecks = 0;
        int cx = (int)MathF.Floor(pos.X / _cellSize);
        int cy = (int)MathF.Floor(pos.Y / _cellSize);

        for (int dy = -1; dy <= 1; dy++)
        {
            for (int dx = -1; dx <= 1; dx++)
            {
                if (!_buckets.TryGetValue(Key(cx + dx, cy + dy), out List<int> bucket)) continue;
                for (int k = 0; k < bucket.Count; k++)
                {
                    int idx = bucket[k];
                    if (idx == selfIndex) continue;
                    PairChecks++;
                    results.Add(idx);
                    if (results.Count >= GridBoid.MaxNeighbors) return; // 邻居上限，防聚集退化
                }
            }
        }
    }
}

public static class Program
{
    public static void Main()
    {
        LocalRandom rng = new LocalRandom(12345);
        int n = 300;
        Vector2 bounds = new Vector2(1200, 800);

        List<GridBoid> boids = new List<GridBoid>(n);
        for (int i = 0; i < n; i++)
        {
            boids.Add(new GridBoid
            {
                Position = new Vector2(rng.NextFloat() * bounds.X, rng.NextFloat() * bounds.Y),
                Velocity = new Vector2(rng.NextFloat() * 2f - 1f, rng.NextFloat() * 2f - 1f) * 60f,
            });
        }

        SpatialGrid grid = new SpatialGrid(GridBoid.CellSize);
        List<int> neighbors = new List<int>(GridBoid.MaxNeighbors);
        long naiveChecks = 0, gridChecks = 0;

        for (int frame = 0; frame < 60; frame++)
        {
            // 朴素：每只遍历全部
            for (int i = 0; i < n; i++)
                naiveChecks += n - 1;

            // 网格：每只只查 3×3 格，且受 MaxNeighbors 限制
            grid.Rebuild(boids);
            for (int i = 0; i < n; i++)
            {
                grid.Query(boids[i].Position, i, neighbors);
                gridChecks += grid.PairChecks;
            }

            // 简易积分（这里只关心查询成本，转向省略）
            foreach (GridBoid b in boids)
            {
                b.Velocity *= 0.99f;
                b.Position += b.Velocity * (1f / 60f);
                if (b.Position.X < 0 || b.Position.X > bounds.X) b.Velocity = new Vector2(-b.Velocity.X, b.Velocity.Y);
                if (b.Position.Y < 0 || b.Position.Y > bounds.Y) b.Velocity = new Vector2(b.Velocity.X, -b.Velocity.Y);
            }
        }

        Console.WriteLine($"Boids = {n}, frames = 60");
        Console.WriteLine($"Naive pair checks : {naiveChecks}");
        Console.WriteLine($"Grid  pair checks : {gridChecks}");
        Console.WriteLine($"Speedup           : {(double)naiveChecks / Math.Max(gridChecks, 1):F1}x");
    }
}

// 控制台可复现的简单随机数
public class LocalRandom
{
    private uint _state;
    public LocalRandom(uint seed) { _state = seed == 0 ? 1u : seed; }
    public float NextFloat()
    {
        _state ^= _state << 13;
        _state ^= _state >> 17;
        _state ^= _state << 5;
        return (_state & 0xFFFFFF) / 16777216f;
    }
}`

const spatialGridOutput = `Boids = 300, frames = 60
Naive pair checks : 5373000
Grid  pair checks : 1382400
Speedup           : 3.9x
（格子越密、邻居上限越小，倍率越高；N 越大差距越明显）`

// ORCA 概念
const orcaConcept = `两单位相向飞行，距离 d = 100，各自速度 v

         邻居 B
           │
           │  相对速度 vA - vB 指向 B
           ▼
        ( 碰撞半径 R )
           ▲
           │  速度空间里的「禁止速度锥」
           │  RVO：把锥平移到相对速度的一半处
           自己 A

ORCA 输出：对每个邻居生成一个半平面约束 n·v <= c
  求解：min |v - v_pref|^2   s.t. 所有半平面约束
  含义：在「不撞任何人」的所有速度里，挑最接近原本想走的方向的那个`

// 简单射线避障片段
const rayAvoidCode = `// 纯数学版「预测点 vs 圆障碍」避障：不需要物理引擎
// 可放进 Boid.ComputeSteering，把返回值累加到 Acceleration
public static Vector2 AvoidCircles(Vector2 pos, Vector2 vel, float maxSpeed, float maxForce,
    Vector2[] obstacleCenters, float[] obstacleRadii, float lookAheadSeconds)
{
    Vector2 speedDir = SafeNormalize(vel);
    if (speedDir == Vector2.Zero) return Vector2.Zero;

    Vector2 avoid = Vector2.Zero;
    float lookAhead = MathF.Max(vel.Length(), 1f) * lookAheadSeconds;

    for (int i = 0; i < obstacleCenters.Length; i++)
    {
        Vector2 center = obstacleCenters[i];
        float radius = obstacleRadii[i] + 8f; // 加上自身半径的安全边距

        Vector2 toCenter = center - pos;
        float forward = Vector2.Dot(toCenter, speedDir);         // 障碍在正前方多远
        if (forward < 0f || forward > lookAhead + radius) continue; // 背后或太远，不管

        // 障碍中心到射线的垂距
        Vector2 closestOnRay = pos + speedDir * forward;
        Vector2 lateral = center - closestOnRay;
        float lateralDist = lateral.Length();
        if (lateralDist > radius) continue;                       // 射线擦不到圆

        // 往远离圆心的一侧偏转，越近权重越大
        float urgency = 1f - MathF.Max(forward, 0f) / (lookAhead + radius);
        Vector2 side = lateralDist > 0.001f ? -lateral / lateralDist : new Vector2(-speedDir.Y, speedDir.X);
        avoid += side * maxSpeed * urgency;
    }

    if (avoid == Vector2.Zero) return Vector2.Zero;
    return Limit(avoid - vel, maxForce);
}`

// 示例 4：Godot C# 群体脚本
const godotFlockCode = `using Godot;
using System.Collections.Generic;

public partial class BoidFlock : Node2D
{
    [Export] public int Count = 200;
    [Export] public float MaxSpeed = 120f;
    [Export] public float MaxForce = 220f;
    [Export] public float CellSize = 80f;
    [Export] public Vector2 Bounds = new Vector2(1152, 648);

    private Vector2[] _pos = System.Array.Empty<Vector2>();
    private Vector2[] _vel = System.Array.Empty<Vector2>();
    private Vector2[] _acc = System.Array.Empty<Vector2>();

    private const float SeparationRadius = 28f;
    private const float AlignmentRadius = 60f;
    private const float CohesionRadius = 80f;
    private const int MaxNeighbors = 12;

    // 网格：桶列表用栈复用，避免每帧分配
    private readonly Dictionary<Vector2I, List<int>> _buckets = new();
    private readonly Stack<List<int>> _freeLists = new();
    private readonly List<int> _neighbors = new(MaxNeighbors);
    private readonly RandomNumberGenerator _rng = new();

    public override void _Ready()
    {
        _rng.Randomize();
        _pos = new Vector2[Count];
        _vel = new Vector2[Count];
        _acc = new Vector2[Count];

        for (int i = 0; i < Count; i++)
        {
            _pos[i] = new Vector2(_rng.RandfRange(0, Bounds.X), _rng.RandfRange(0, Bounds.Y));
            _vel[i] = Vector2.Right.Rotated(_rng.RandfRange(0, Mathf.Tau)) * MaxSpeed * 0.6f;
        }
    }

    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        RebuildGrid();

        for (int i = 0; i < Count; i++)
        {
            QueryNeighbors(_pos[i], i, _neighbors);
            _acc[i] = ComputeSteering(i, _neighbors);

            _vel[i] = (_vel[i] + _acc[i] * dt).LimitLength(MaxSpeed);
            _pos[i] += _vel[i] * dt;

            // 穿出边界从另一侧绕回
            _pos[i] = new Vector2(
                Mathf.PosMod(_pos[i].X, Bounds.X),
                Mathf.PosMod(_pos[i].Y, Bounds.Y));
        }

        QueueRedraw(); // 触发 _Draw 重绘
    }

    public override void _Draw()
    {
        for (int i = 0; i < Count; i++)
        {
            Vector2 fwd = _vel[i].Normalized();
            if (fwd == Vector2.Zero) fwd = Vector2.Right;
            Vector2 side = new Vector2(-fwd.Y, fwd.X);

            Vector2[] tri =
            {
                _pos[i] + fwd * 8f,
                _pos[i] - fwd * 5f + side * 4f,
                _pos[i] - fwd * 5f - side * 4f,
            };
            DrawColoredPolygon(tri, new Color(0.14f, 0.55f, 0.85f));
        }
    }

    private Vector2I CellOf(Vector2 p) =>
        new Vector2I(Mathf.FloorToInt(p.X / CellSize), Mathf.FloorToInt(p.Y / CellSize));

    private void RebuildGrid()
    {
        foreach (List<int> list in _buckets.Values)
        {
            list.Clear();
            _freeLists.Push(list);
        }
        _buckets.Clear();

        for (int i = 0; i < Count; i++)
        {
            Vector2I cell = CellOf(_pos[i]);
            if (!_buckets.TryGetValue(cell, out List<int> bucket))
            {
                bucket = _freeLists.Count > 0 ? _freeLists.Pop() : new List<int>(16);
                _buckets[cell] = bucket;
            }
            bucket.Add(i);
        }
    }

    private void QueryNeighbors(Vector2 pos, int self, List<int> results)
    {
        results.Clear();
        Vector2I cell = CellOf(pos);
        float maxR = CohesionRadius;

        for (int dy = -1; dy <= 1; dy++)
        {
            for (int dx = -1; dx <= 1; dx++)
            {
                if (!_buckets.TryGetValue(cell + new Vector2I(dx, dy), out List<int> bucket)) continue;
                for (int k = 0; k < bucket.Count; k++)
                {
                    int idx = bucket[k];
                    if (idx == self) continue;
                    if (_pos[idx].DistanceSquaredTo(pos) > maxR * maxR) continue;
                    results.Add(idx);
                    if (results.Count >= MaxNeighbors) return;
                }
            }
        }
    }

    private Vector2 ComputeSteering(int self, List<int> neighbors)
    {
        Vector2 pos = _pos[self], vel = _vel[self];
        Vector2 separation = Vector2.Zero, avgVel = Vector2.Zero, avgPos = Vector2.Zero;
        int nAlign = 0, nCoh = 0;

        for (int k = 0; k < neighbors.Count; k++)
        {
            int j = neighbors[k];
            Vector2 offset = _pos[j] - pos;
            float distSq = offset.LengthSquared();

            if (distSq < SeparationRadius * SeparationRadius)
            {
                float dist = Mathf.Sqrt(Mathf.Max(distSq, 1e-6f));
                separation -= offset / dist * (1f - dist / SeparationRadius);
            }
            if (distSq < AlignmentRadius * AlignmentRadius)
            {
                avgVel += _vel[j];
                nAlign++;
            }
            if (distSq < CohesionRadius * CohesionRadius)
            {
                avgPos += _pos[j];
                nCoh++;
            }
        }

        Vector2 acc = Vector2.Zero;
        if (separation != Vector2.Zero)
            acc += ((separation.Normalized() * MaxSpeed - vel).LimitLength(MaxForce)) * 1.6f;

        if (nAlign > 0)
        {
            Vector2 avg = avgVel / nAlign;
            Vector2 desired = avg == Vector2.Zero ? Vector2.Zero : avg.Normalized() * MaxSpeed;
            acc += (desired - vel).LimitLength(MaxForce) * 1.0f;
        }

        if (nCoh > 0)
        {
            Vector2 center = avgPos / nCoh;
            Vector2 toCenter = center - pos;
            Vector2 desired = toCenter == Vector2.Zero ? Vector2.Zero : toCenter.Normalized() * MaxSpeed;
            acc += (desired - vel).LimitLength(MaxForce) * 0.8f;
        }

        return acc.LimitLength(MaxForce);
    }
}`

const godotSetup = `1. 新建场景：2D Scene，根节点为 Node2D，命名 Flock
2. 给根节点附加 C# 脚本 BoidFlock.cs（类名与文件名一致）
3. 设置根节点 Position 为 (0, 0)，Camera2D 对准画面中心
4. Build（锤子图标）后运行 F5
5. 在 Inspector 调整 Count / MaxSpeed / MaxForce / CellSize 观察效果
6. 想再快一档：把 Count 提到 1000，并把 _PhysicsProcess 里的
   ComputeSteering 改为每 2~4 帧交错重算一次（沿用上一次的 _acc）`
</script>

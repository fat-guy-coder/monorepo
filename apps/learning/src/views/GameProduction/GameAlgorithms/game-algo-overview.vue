<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">游戏算法总览与选型</h1>
          <p class="text-sm text-slate-500 mt-1">生成 / 随机 / 优化三大类全景地图：知道有哪些武器，更知道什么场景该拔哪一把</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 总览</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 全景图 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          游戏算法全景图：生成 / 随机 / 优化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏开发里的算法看着五花八门，其实可以按<strong>「它要解决什么问题」</strong>归成三大类：
          <strong>生成算法</strong>负责「无中生有地造内容」，<strong>随机算法</strong>负责「让不确定性可控、可复现」，
          <strong>优化与搜索算法</strong>负责「在一堆候选里快速找到最好的那个」。
          先把这张地图刻在脑子里，之后遇到新需求就能先定位类别，再挑具体算法。
        </p>

        <div class="mb-4">
          <Code language="text" :code="panoramaDiagram" title="🧭 游戏算法全景地图" :hiddenToolbar="true" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🏗️ 生成（Generation）</p>
            <p class="text-xs text-cyan-700 leading-relaxed">给定参数和种子，产出地形、地牢、地图、纹理、群落。关键词：<strong>结构 + 变化 + 可复现</strong>。</p>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">🎲 随机（Randomness）</p>
            <p class="text-xs text-violet-700 leading-relaxed">掉落、暴击、洗牌、刷怪、采样。关键词：<strong>公平 + 可控制 + 可种子复现</strong>。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">⚡ 优化（Optimization）</p>
            <p class="text-xs text-emerald-700 leading-relaxed">寻路、碰撞加速、空间查询、AI 决策、资源分配。关键词：<strong>少算无用功 + 控制复杂度</strong>。</p>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            三大类就像前端工程的三类工具：<strong>生成</strong> ≈ 脚手架 / 设计系统的 token 自动派生样式（输入配置，产出界面）；
            <strong>随机</strong> ≈ 固定 seed 的 mock 数据，让快照测试每次结果一致；
            <strong>优化</strong> ≈ 不再用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">array.find()</code> 全量遍历，而是先建 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Map&lt;id, item&gt;</code> 索引，
            查询从 O(n) 变成 O(1)。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把做游戏想成经营一家餐厅：<strong>生成</strong>是中央厨房按菜谱和库存自动备菜（预制、标准化又带变化）；
            <strong>随机</strong>是每天抽签决定特价菜——要公平、可查账、明天还能重来；
            <strong>优化</strong>是传菜动线和分单系统，决定高峰期会不会卡死。菜谱再好吃，动线堵了也白搭。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>现实项目里三类经常混用：一个 Roguelike 关卡 = 用<strong>种子</strong>驱动<strong>噪声</strong>生成地形 +
          <strong>加权随机</strong>摆道具 + <strong>空间哈希</strong>做碰撞 + <strong>A*</strong>算敌人寻路。分类是为了选型时思路清晰，不是给算法划禁区。</p>
        </aside>
      </section>

      <!-- 2. 三大类适用场景 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          三大类适用场景与代表算法
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先看总表，熟悉每类的「手感」；再看下面的分项说明，记住每个算法<strong>擅长什么、不擅长什么</strong>。
          复杂度一栏是典型量级（n 为数据规模，o 为倍频程数，V/E 为图节点/边数），后文第 4 节会细讲。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代表算法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏中例子</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型复杂度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">生成</td>
                <td class="px-4 py-2 border border-slate-200">怎么从规则/种子造出内容？</td>
                <td class="px-4 py-2 border border-slate-200">噪声 + fBm、BSP、随机游走、元胞自动机、WFC、L-System、泊松盘采样</td>
                <td class="px-4 py-2 border border-slate-200">地形、洞穴、地牢、生物群系、树丛散布、程序化贴图</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(n·o) 采样；WFC 最坏指数级</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">随机</td>
                <td class="px-4 py-2 border border-slate-200">怎么让「不确定」公平且可控？</td>
                <td class="px-4 py-2 border border-slate-200">SplitMix64、PCG、Xorshift、加权表、Fisher-Yates、蓄水池抽样、坐标哈希</td>
                <td class="px-4 py-2 border border-slate-200">掉落、暴击、洗牌、刷怪、抽卡保底、随机种子</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(1) / 抽样 O(n)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">优化</td>
                <td class="px-4 py-2 border border-slate-200">怎么少扫候选、快速找最优/可行解？</td>
                <td class="px-4 py-2 border border-slate-200">A*、BFS/Dijkstra、Flow Field、空间哈希、四叉树/BVH、DP、Minimax、MCTS</td>
                <td class="px-4 py-2 border border-slate-200">寻路、范围伤害查询、视野、背包最优解、棋类 AI</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(log n) / O(E log V) / O(n²) 对比</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🏗️ 生成：从「规则」长出「内容」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>噪声家族（Value / Perlin / Simplex / Cellular）</strong>：把随机变成「连续起伏」。连续坐标得到相似值，是地形、云、贴图的基石；叠加多个倍频程（fBm）得到粗细层次。→ 详见 <Link :route="'game-algo-gen-1-noise'" text="噪声基础" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>地形与群落</strong>：高度图 + 湿度/温度第二层噪声 → 海水、沙滩、草地、雪线、生物群系；径向衰减做岛屿。→ 详见 <Link :route="'game-algo-gen-2-terrain'" text="程序化地形" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>地牢/关卡结构</strong>：BSP 递归切分房间、房间+走廊、随机游走挖洞、元胞自动机平滑洞穴；生成后必须做<strong>连通性校验</strong>（BFS/DFS），否则玩家会卡在孤岛房间。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>规则约束生成</strong>：波函数坍缩（WFC）按邻接规则拼图块；L-System / 语法生成植物与建筑；适合「要符合美术风格拼接规则」的内容。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>散布与采样</strong>：纯随机撒树容易扎堆或留大片空白；用<strong>泊松盘采样 / 抖动网格 / 蓝噪声</strong>得到均匀又自然的分布。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎲 随机：可控的不确定性</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>伪随机数发生器（PRNG）</strong>：SplitMix64 / PCG / Xorshift / LCG。同一个 seed 产出同一条序列；<strong>不要</strong>把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random()</code> 无参构造或时间当种子用于玩法逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>权重与抽样</strong>：加权掉落表（累计权重）、无放回加权抽取、洗牌用 Fisher-Yates（O(n) 原地）、从流里等概率抽 k 个用蓄水池抽样（O(n) 内存 O(k)）；暴击/保底用「可注入 rng」方便单测。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>独立随机流</strong>：主种子按系统/房间派生多个子种子（地形、掉落、刷怪互不污染）。别让一个全局 RNG 被不同系统按不确定顺序消耗，否则加一行代码就全盘错位。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>坐标哈希</strong>：噪声/无限地图需要「不用顺序生成、任意坐标直接算」的随机——用整数哈希 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash(x, y, seed)</code>，天然支持并行与分块加载。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚡ 优化与搜索：把「全部枚举」变成「只算必要的」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>图搜索与寻路</strong>：BFS 无权最短路；Dijkstra 带权；A* = Dijkstra + 启发函数（网格常用曼哈顿/欧氏，启发须≤真实代价）；群体寻路用 Flow Field（一次算整张流场，几百个单位共读）；专用导航用 Godot <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationServer2D</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>空间划分</strong>：暴力两两检测 O(n²) 在几百个物体时就爆；空间哈希（网格分桶）适合均匀分布和范围查询，四叉树/八叉树/BVH 适合稀疏或多尺度场景，kd-tree 适合最近邻。物理引擎内部同样依赖 broadphase。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>动态规划与贪心</strong>：背包容量有限的最优选择用 0-1 背包 DP；若物品可分割或无约束则贪心即可；别把 NP 难问题硬上暴力搜索。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>博弈与决策</strong>：回合制棋类 Minimax + Alpha-Beta 剪枝；不确定性/大分支空间用 MCTS（蒙特卡洛树搜索）；实时 AI 选行为常用效用评分或行为树。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <strong>生成</strong>像代码生成（<code class="bg-teal-100 px-1 rounded text-xs font-mono">go generate</code> / 模板渲染）：输入参数决定输出，重跑可复现；
            <strong>随机</strong>像压测时固定 seed 造数据、或可重放的事件日志——线上问题是第 12345 个请求引发的，固定 seed 就能复现；
            <strong>优化</strong>像给数据库加索引：全表扫描（O(n)）对比 B+Tree/哈希索引（O(log n)/O(1)），空间哈希就是内存版的「按分片键建索引」，
            A* 则像带预估剩余耗时的 Dijkstra 路由。区别是游戏对「每帧时间预算」和「零 GC 抖动」极其敏感。
          </p>
        </aside>
      </section>

      <!-- 3. 选型决策表 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          选型决策表：遇到需求先查这张表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          实际做游戏时，需求往往是「我要一个能跑能跳的地牢 / 要 200 个敌人各打各的 / 要掉落看起来随机但别太坑」。
          按<strong>问题 → 首选 → 进阶 → 关键权衡</strong>四列来查，能省掉大量试错：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">你的需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">进阶 / 变体</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键权衡</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">起伏地形、山脉、云</td>
                <td class="px-4 py-2 border border-slate-200">fBm 叠加 Perlin/Simplex 噪声</td>
                <td class="px-4 py-2 border border-slate-200">Ridged 噪声做山脊、domain warp 做扭曲</td>
                <td class="px-4 py-2 border border-slate-200">octaves 越多细节越多也越贵；注意值域归一</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">洞穴、细胞裂纹、鹅卵石</td>
                <td class="px-4 py-2 border border-slate-200">Cellular / Worley（F1、F2-F1）</td>
                <td class="px-4 py-2 border border-slate-200">3D 噪声阈值做真洞穴</td>
                <td class="px-4 py-2 border border-slate-200">要连通的洞穴还需洪水填充检查</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">地牢房间 + 走廊</td>
                <td class="px-4 py-2 border border-slate-200">BSP / 房间+走廊</td>
                <td class="px-4 py-2 border border-slate-200">随机游走、元胞自动机（洞穴风）</td>
                <td class="px-4 py-2 border border-slate-200">常出现「房间不连通、出生点被堵」，必须后处理</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">拼接式美术关卡</td>
                <td class="px-4 py-2 border border-slate-200">WFC（波函数坍缩）</td>
                <td class="px-4 py-2 border border-slate-200">加权 WFC、约束传播 + 回溯</td>
                <td class="px-4 py-2 border border-slate-200">最坏情况回溯爆炸，需要设置重试上限</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">掉落 / 暴击 / 抽卡</td>
                <td class="px-4 py-2 border border-slate-200">加权表 + 可注入 RNG</td>
                <td class="px-4 py-2 border border-slate-200">保底计数、PRD 伪随机分布、无放回池</td>
                <td class="px-4 py-2 border border-slate-200">体验公平性 vs 纯数学概率；必须可单测</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">洗牌 / 随机抽图</td>
                <td class="px-4 py-2 border border-slate-200">Fisher-Yates 原地洗牌</td>
                <td class="px-4 py-2 border border-slate-200">牌堆 + 弃牌堆（避免连续重复）</td>
                <td class="px-4 py-2 border border-slate-200">别用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">sort(() =&gt; rng() - 0.5)</code>，分布不均匀</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">回放 / 每日挑战 / 存档</td>
                <td class="px-4 py-2 border border-slate-200">种子 + 独立 PRNG 流 / 坐标哈希</td>
                <td class="px-4 py-2 border border-slate-200">记录种子 + 算法版本号 + 输入日志</td>
                <td class="px-4 py-2 border border-slate-200">全局随机、迭代顺序、浮点差异都会破坏复现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">物体均匀散布且不扎堆</td>
                <td class="px-4 py-2 border border-slate-200">泊松盘采样 / 抖动网格</td>
                <td class="px-4 py-2 border border-slate-200">蓝噪声贴图采样</td>
                <td class="px-4 py-2 border border-slate-200">泊松盘要设最小间距；抖动网格实现简单</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">单个单位从 A 走到 B</td>
                <td class="px-4 py-2 border border-slate-200">网格 A*（二叉堆优化）</td>
                <td class="px-4 py-2 border border-slate-200">JPS 跳点搜索、分层 HPA*、Navmesh</td>
                <td class="px-4 py-2 border border-slate-200">启发函数要可采纳；动态障碍要重算或局部修补</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">几百个单位同时寻路</td>
                <td class="px-4 py-2 border border-slate-200">Flow Field 流场</td>
                <td class="px-4 py-2 border border-slate-200">分帧排队 A*、导航网格 + 局部避障</td>
                <td class="px-4 py-2 border border-slate-200">流场按「目标点」共享，单目标群体收益最大</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">大量物体范围伤害/邻居查询</td>
                <td class="px-4 py-2 border border-slate-200">空间哈希（均匀网格）</td>
                <td class="px-4 py-2 border border-slate-200">四叉树/八叉树、BVH（稀疏/多尺度）</td>
                <td class="px-4 py-2 border border-slate-200">格边长要匹配查询半径；动态物体注意增删维护</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">有限容量下选最优组合</td>
                <td class="px-4 py-2 border border-slate-200">0-1 背包 DP</td>
                <td class="px-4 py-2 border border-slate-200">价值/重量比贪心（可分割时）</td>
                <td class="px-4 py-2 border border-slate-200">DP 复杂度 O(物品数 × 容量)，容量要离散化</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">回合制棋类 / 对抗 AI</td>
                <td class="px-4 py-2 border border-slate-200">Minimax + Alpha-Beta</td>
                <td class="px-4 py-2 border border-slate-200">MCTS、评估函数 + 迭代加深</td>
                <td class="px-4 py-2 border border-slate-200">分支因子与深度是天花板，评估函数决定棋力</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：先选「够用的最简单方案」</strong><br/>
            不要一上来就上 WFC 或 Flow Field 武装到牙齿。能 O(n) 遍历解决的几百个物体，空间哈希的构建开销可能反而更大；
            单目标寻路用流场不如 A* 直接。判断标准只有三个：<strong>正确性够不够、帧预算超不超、可复现/可测试做没做到</strong>。
            复杂度指标要结合你的实际数据规模——n=50 时 O(n²) 往往比「高级算法 + 一堆对象分配」更快。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选型时把算法包成<strong>纯 C# 类 + 清晰的输入输出</strong>（不依赖 Node 树），先在控制台用固定数据验证正确性和耗时，
            再薄薄包一层 Godot Node 接入场景。比如「加权掉落表」只暴露 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Pick(roll)</code>，测试直接喂 0、49、50、99 边界值，不用真跑一万次玄学验证。</p>
        </aside>
      </section>

      <!-- 4. 复杂度与性能意识 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          复杂度与性能意识：先算预算，再谈优化
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏和普通业务程序最大的不同是<strong>实时帧预算</strong>：60 FPS 意味着每帧只有约 16.6 毫秒，而且渲染、物理、脚本、音频、UI 全都要分这笔钱。
          算法再优雅，如果每帧超预算，玩家看到的就是掉帧和卡顿。先建立「数量级直觉」：
        </p>

        <div class="mb-4">
          <Code language="text" :code="budgetCheatSheet" title="⏱️ 帧预算与复杂度速查" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏里的例子</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">n 翻倍时</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">O(1)</td><td class="px-4 py-2 border border-slate-200">常数时间</td><td class="px-4 py-2 border border-slate-200">数组下标、字典/网格哈希查格、整数哈希噪声格点</td><td class="px-4 py-2 border border-slate-200">不变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">O(log n)</td><td class="px-4 py-2 border border-slate-200">对数增长</td><td class="px-4 py-2 border border-slate-200">四叉树/平衡树查询、二叉堆取最值</td><td class="px-4 py-2 border border-slate-200">+1 次比较</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">O(n)</td><td class="px-4 py-2 border border-slate-200">线性扫描</td><td class="px-4 py-2 border border-slate-200">遍历敌人、Fisher-Yates 洗牌、一次噪声采样（×octaves）</td><td class="px-4 py-2 border border-slate-200">×2</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">O(n log n)</td><td class="px-4 py-2 border border-slate-200">排序级</td><td class="px-4 py-2 border border-slate-200">按距离排序、A*（O(E log V)）</td><td class="px-4 py-2 border border-slate-200">约 ×2.2</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-amber-700">O(n²)</td><td class="px-4 py-2 border border-slate-200">两两配对</td><td class="px-4 py-2 border border-slate-200">暴力碰撞/邻居检查、无索引的全对全距离</td><td class="px-4 py-2 border border-slate-200">×4</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-red-700">O(2ⁿ) / O(b^d)</td><td class="px-4 py-2 border border-slate-200">指数/搜索树</td><td class="px-4 py-2 border border-slate-200">朴素博弈搜索、WFC 回溯、无剪枝枚举组合</td><td class="px-4 py-2 border border-slate-200">×2ⁿ，很快不可用</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">性能优化的五个真实杠杆</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>减少工作量（换算法/数据结构）</strong>：空间哈希替代两两遍历、流场替代逐个 A*、缓存上一帧结果。收益通常最大（一个数量级以上）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>把工作移出热路径</strong>：地形在加载/分块时预生成，别在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里每帧重算；纹理上传、寻路请求可以分帧摊销（每帧只处理预算内的请求）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>消除热路径分配</strong>：C# 里每次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new float[]</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List&lt;T&gt;()</code>、LINQ 闭包、字符串拼接都在制造 GC 压力；复用缓冲（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ArrayPool</code> / 成员数组）、用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">struct</code>、热路径避免装箱。噪声采样每帧几百万次时，一次小分配都会被放大。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>利用引擎内置实现</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code>、物理 broadphase、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationServer</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMesh</code> 都是 C++ 实现，批量生成全图噪声优先用引擎 API，手写版留给学习、特殊约束或需要跨引擎复现的场合。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600"><strong>测量再优化</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Diagnostics.Stopwatch</code> 或 Godot Profiler 找真正热点。直觉猜热点 90% 会猜错（典型报错：优化了每帧跑一次的初始化代码）。</span></li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Big-O 只描述增长趋势，不描述常数与内存行为</strong><br/>
            1. <strong>常数因子与缓存局部性</strong>：连续数组遍历（顺序内存访问）常常比「理论更优但指针乱跳/大量哈希」的树结构更快；n 小时 O(n²) 可能快过 O(n log n) 的建树。<br/>
            2. <strong>隐藏成本</strong>：Dictionary 查一个整数键 vs 二维数组下标，前者有哈希和分支开销；C# 迭代器/foreach 在热路径里也可能产生分配。<br/>
            3. <strong>看最坏还是看平均</strong>：WFC 平均很快、最坏指数级；A* 最坏也受图规模限制；要评估输入规模上限和极端情况。<br/>
            4. <strong>摊还成本</strong>：空间哈希构建 O(n)、每次查询 O(1)，如果只查一次就销毁，总成本可能和暴力扫描差不多——适合「构建一次、查询很多次」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>控制台里用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Stopwatch</code> 测算法时，记得<strong>预热</strong>（先跑几轮让 JIT 完成编译）再取中位数，并保证几组算法用同一份输入数据。
            帧率问题别只看「算法耗时」，还要看 GC 次数（Godot 调试器 Monitors 里有内存/对象数）——卡顿尖峰往往来自分配而非计算。</p>
        </aside>
      </section>

      <!-- 5. 确定性 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          确定性、随机种子与可复现
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          「同一个种子必须生成同一个世界、同一串掉落、同一波刷怪」——这条要求贯穿生成与随机两类算法，也是<strong>测试、存档、回放、每日挑战、多人联机</strong>的共同基础。
          核心思想只有一句：<strong>用显式输入（种子 + 坐标 / 索引）通过纯函数算出随机结果，不依赖全局状态和调用顺序。</strong>
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否可复现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题 / 说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">自定义 PRNG（SplitMix64 / PCG）+ 显式 seed</td><td class="px-4 py-2 border border-slate-200 text-emerald-700 font-semibold">✅ 强</td><td class="px-4 py-2 border border-slate-200">算法透明、行为稳定，可跨引擎/跨版本复用；注意调用顺序</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">坐标哈希 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Hash(x, y, seed)</code></td><td class="px-4 py-2 border border-slate-200 text-emerald-700 font-semibold">✅ 强</td><td class="px-4 py-2 border border-slate-200">与调用顺序无关，可随机访问/并行/分块；适合噪声与无限地图</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">全局 <code class="bg-slate-100 px-1 rounded text-xs font-mono">rand()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 默认随机种子</td><td class="px-4 py-2 border border-slate-200 text-red-700 font-semibold">❌ 不可</td><td class="px-4 px-2 border border-slate-200">每次启动都变；且全局序列被谁先调用影响，加一行代码全错位</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">string.GetHashCode()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">System.HashCode</code></td><td class="px-4 py-2 border border-slate-200 text-red-700 font-semibold">❌ 进程间不同</td><td class="px-4 py-2 border border-slate-200">.NET 字符串哈希带进程级随机种子，绝不能用它做游戏逻辑哈希</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">遍历 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Dictionary</code> / <code class="bg-slate-100 px-1 rounded text-xs font-semibold font-mono">HashSet</code> 决定顺序</td><td class="px-4 py-2 border border-slate-200 text-amber-700 font-semibold">⚠️ 弱</td><td class="px-4 py-2 border border-slate-200">枚举顺序无稳定契约，增删/版本变化可能改变结果；需顺序时先排序或改用列表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">跨平台浮点 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">MathF.Sin</code> 等超越函数</td><td class="px-4 py-2 border border-slate-200 text-amber-700 font-semibold">⚠️ 近似</td><td class="px-4 py-2 border border-slate-200">同运行时同平台稳定；跨 CPU/运行时可能末位不同，严格联机锁步需整数/定点或哈希校验</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">给游戏做「确定性随机」的标准流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>主种子只存一个</strong>：存档和分享码里保存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">worldSeed</code>（如 2026），再附带生成器版本号，便于日后算法升级时兼容旧存档。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>派生子种子</strong>：按「系统 + 对象 ID」派生，如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash(worldSeed, SaltTerrain)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash(worldSeed, SaltLoot, chestId)</code>；不同系统互不污染，随时可单独重算。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>空间类用坐标哈希</strong>：噪声、地表装饰、区块事件用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(x, y, chunkSeed)</code> 直接算，不依赖加载顺序；分块异步加载也不会结果漂移。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>事件类用独立 RNG 流</strong>：每次抽卡/掉落一个独立 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SplitMix64</code> 实例（或记录调用计数），并把「逻辑顺序」固定下来；不要在遍历 Dictionary 时抽随机数。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600"><strong>把 RNG 当参数传进去</strong>：写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RollDrops(Rng rng, int chestId)</code> 而不是函数内部直接调全局随机；测试时传同 seed 断言输出，或直接传入指定 roll 值测边界。</span></li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：最常见破坏复现的四个坑</strong><br/>
            1. <strong>用时间/无参构造做种子</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">new Random()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Randi()</code> 不设种子，回放永远对不上。<br/>
            2. <strong>共享全局 RNG</strong>：A 系统多调用一次随机，B 系统后续序列全变——加特效/改 UI 导致玩法结果变化，极难排查。<br/>
            3. <strong>用 string.GetHashCode() 生成种子</strong>：.NET 每次启动哈希盐不同，同字符串不同进程得到不同值。<br/>
            4. <strong>依赖 Dictionary 枚举顺序</strong>或并行线程的完成顺序。<br/>
            严格多人锁步还要额外警惕浮点跨平台差异；一般单机做回放/存档，固定 seed + 固定版本 + 同平台即可。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给每个生成器写一个「同 seed 两次输出一致、换 seed 输出不同」的自检；
            关键生成结果（地图哈希/掉落序列）写进存档校验字段。种子不是枷锁，而是让「随机」从玄学变成可工程化的调试对象。</p>
        </aside>
      </section>

      <!-- 6. 实战一：种子随机 + 权重表 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          C# 实战一：种子随机流与权重掉落表
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个完整可运行的控制台程序（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet new console</code> 后替换 Program.cs 即可）。
          它包含两个核心积木：<strong>SplitMix64</strong>（确定性 PRNG，输出 [0, 1) 浮点与整数区间）和 <strong>WeightedTable&lt;T&gt;</strong>（累计权重 + 线性查找，权重表项数通常很少）。
          注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Pick(int roll)</code> 接收具体随机数，把「随机」和「规则」解耦，方便测试。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="seededLootCode" title="SeededLoot.cs（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code> 的预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="seededLootOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么用 SplitMix64</strong>：64 位状态、几十条位运算、分布质量远好于简单 LCG，且代码短到可以抄进任何项目；它不追求密码学安全（游戏随机不需要，也不能拿它做加密/防作弊令牌）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么取高位</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextFloat()</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextU64() &gt;&gt; 40</code> 取高 24 位，低位的随机质量通常较差；再除以 2<sup>24</sup> 得到精确可表示的 [0, 1) 浮点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>取模偏差</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">% total</code> 在 total 不整除 2<sup>64</sup> 时有极小偏差，对掉落（total 通常是几十几百、除以 2<sup>64</sup> 的偏差可忽略）没问题；若做严格等概率抽奖，用拒绝采样或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random.Shared</code> 仅用于非核心表现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可测试性设计</strong>：和 Blitz 掉落表的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roll_with(roll)</code> 思路一致——把随机数作为函数参数传入，边界值（0、49、50、95）可以直接断言，不靠跑一万次统计。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果掉落表有几十上百条且查询非常频繁，可以把线性查找换成累计权重数组 + <code class="bg-blue-100 px-1 rounded text-xs font-mono">Array.BinarySearch</code>（O(log n)），但通常掉落发生在事件触发时、每秒不到几百次，线性查找的常数更小。
            真正要优化的是「不要每次抽奖都重建表」——把表缓存在成员字段或静态只读字段里。</p>
        </aside>
      </section>

      <!-- 7. 实战二：空间哈希 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          C# 实战二：空间哈希把 O(n²) 降成近似 O(n)
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          经典优化场景：1000 个查询点、5000 个实体，每个查询要找半径 25 内的所有实体。暴力法每次扫描全部 5000 个点（1000 × 5000 = 500 万次距离计算）；
          空间哈希把世界按格子分桶，查询时只检查周围 <strong>3×3</strong> 个格子里的候选点。
          下面程序同时跑两种方式并<strong>断言命中总数一致</strong>，这才是优化代码该有的验证方式——先证明等价，再比较耗时。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="spatialHashCode" title="SpatialHashBench.cs（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（耗时随机器不同而变化，关注数量级与一致性）：</p>
        <div class="mb-4">
          <Code language="bash" :code="spatialHashOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">格子边长 ≥ 查询半径</td><td class="px-4 py-2 border border-slate-200">这样任何半径内的点最多落在相邻 3×3 格内；如果格子太小（比如半径的 1/3），就得查 7×7，反而更慢。格子太大则每格候选过多，退化成线性扫描。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">用平方距离</td><td class="px-4 py-2 border border-slate-200">比较 <code class="bg-slate-100 px-1 rounded text-xs font-mono">dx*dx + dy*dy &lt;= r*r</code>，省掉每次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MathF.Sqrt</code>；只有需要精确距离时才开方。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">负数坐标</td><td class="px-4 py-2 border border-slate-200">示例世界坐标非负，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(int)(x / cellSize)</code> 截断即可；若世界含负坐标必须改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MathF.Floor(x / cellSize)</code>，否则 -0.2 和 +0.2 会掉进同一格造成查询错误。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">动态增删</td><td class="px-4 py-2 border border-slate-200">上面是静态构建。移动实体时要记录旧格、从旧格 List 移除、加入新格，空 List 可保留或清理；每帧重建整张表在实体数不多时也可能够用，视规模而定。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：空间哈希不是银弹</strong><br/>
            1. <strong>数据分布极端不均</strong>：所有实体挤在同一个格子时，单格退化成 O(n) 线性扫描——游戏里常见于「出生点一堆怪」，可在格子过满时细分或换四叉树。<br/>
            2. <strong>查询半径差异大</strong>：固定格边长只适合半径相近的查询；范围伤害半径从 5 到 500 都有时，考虑分层网格或多尺度结构。<br/>
            3. <strong><code class="bg-amber-100 px-1 rounded text-xs font-mono">Dictionary&lt;(int,int), List&lt;int&gt;&gt;</code> 的开销</strong>：每个格子一个 List 对象，格子多时分配/GC 高；扁平世界且范围已知时可直接用二维数组或「格子 → 链表头 + 对象池」进一步压榨。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            空间哈希就像把一张大表按 <code class="bg-teal-100 px-1 rounded text-xs font-mono">shard key</code> 分成很多小 map：查询时只查相关分片，不扫全库。
            原子操作、并发查询时也天然分片（但示例用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Dictionary</code>，并发写需要加锁或按分片锁）；Godot 物理引擎的 broadphase、RTS 的群体碰撞查询都是同一思想。
          </p>
        </aside>
      </section>

      <!-- 8. Godot / C# 结合 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          与 Godot / C# 的结合方式
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          写游戏算法时，先问一句：<strong>「引擎是不是已经有了？」</strong> Godot 4 内置了不少用 C++ 实现的高质量算法模块，C# 可以直接调用；
          手写纯 C# 的价值在于<strong>可控、可测、可跨引擎复现，以及特殊规则</strong>。推荐架构：<strong>纯 C# 算法核心 + 很薄的 Godot Node 外壳</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">任务</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 内置（优先）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">什么时候手写</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">噪声 / 程序化贴图</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FastNoiseLite</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">NoiseTexture2D</code></td><td class="px-4 py-2 border border-slate-200">学习原理、自定义域扭曲/组合、跨引擎同种子复现</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">寻路</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AStar2D</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">AStar3D</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">AStarGrid2D</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">NavigationServer2D</code></td><td class="px-4 py-2 border border-slate-200">Flow Field、特殊通行规则、批量单位寻路、自定义代价地形</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">随机数</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>（支持设 Seed）</td><td class="px-4 py-2 border border-slate-200">可复现回放/联机逻辑、独立随机流、纯 .NET 单测</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">物理/碰撞/范围检测</td><td class="px-4 py-2 border border-slate-200">物理引擎 broadphase、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Area2D</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">Area3D</code> 查询</td><td class="px-4 py-2 border border-slate-200">非物理语义的大规模查询（弹幕、阵型、自研物理）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">地图/铺瓦</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">TileMapLayer</code>（4.3+）、<code class="bg-slate-100 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code></td><td class="px-4 py-2 border border-slate-200">生成逻辑本身、特殊布局/网格坐标转换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">存档/资源序列化</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">ConfigFile</code></td><td class="px-4 py-2 border border-slate-200">紧凑种子存档、校验哈希、自定义二进制格式</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">C# 接入 Godot 的工程习惯</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>算法核心不继承 Node</strong>：比如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NoiseGenerator</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DungeonBuilder</code> 写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public static class</code> 或普通类，输出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[,]</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int[,]</code>/自定义 struct，便于在控制台/单元测试里直接跑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Node 外壳只做三件事</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 暴露参数、把输入转成算法调用、把结果塞进引擎资源（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Image</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ImageTexture</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code>/节点）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重活放在加载/生成阶段</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 或显式 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Generate()</code> 里算完，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process(delta)</code> 里只做增量更新/动画；海量绘制用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMesh</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw()</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueRedraw()</code>，别一帧创建几百个节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多线程注意主线程 API</strong>：纯算法/噪声采样可以丢进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WorkerThreadPool</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Parallel.For</code>，但<strong>节点增删、贴图创建/上传、场景树操作必须回主线程</strong>（用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code> 或等任务完成后在主线程应用结果）。共享的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> 实例跨线程读也有风险，每线程一份或用手写纯函数更稳。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>C# 脚本惯例</strong>：类名与文件名一致、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>、继承节点基类；初始化写在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code>；日志用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Print</code>。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个完整的 Godot C# 节点脚本把前面两类算法落到一个可运行场景里：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> 生成高度和湿度决定地表类型，
          用带种子的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Random</code> 按固定顺序点缀树木，最后在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw()</code> 里直接画格子预览。
          新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LevelPreview.cs</code>，挂在场景根 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code> 上即可（项目需为 Godot .NET 版）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotLevelPreviewCode" title="LevelPreview.cs（Godot 4 .NET）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">首次编译运行前记得先 Build（或命令行构建），Output 面板会打印：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotBuildAndOutput" title="📟 Build & Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Random</code> 在这里安全</strong>：它在循环里严格按行主序消耗、种子由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Seed</code> 决定，且没有别的系统共享它；如果要更强跨平台/跨版本稳定性，换回实战一的 SplitMix64 即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>噪声开两份不同 seed</strong>：高度用 Simplex、湿度用 Perlin 且 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Seed + 7919</code>，避免两张图完全相关（否则「高地永远潮湿」）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNoise2D</code> 的值域</strong>：Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> 输出已大致归一在 [-1, 1] 附近；手写 Perlin 原始值通常只有 ±0.707，两者阈值不能直接照搬（详见噪声篇）。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot C# 的三个集成坑</strong><br/>
            1. <strong>忘了 Build</strong>：C# 不是解释执行，改了代码不构建，跑的还是旧 DLL。<br/>
            2. <strong>在构造函数里访问节点/场景树</strong>：构造时节点尚未进树，初始化统一放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready()</code>。<br/>
            3. <strong>工作线程里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AddChild</code> / 创建贴图</strong>：轻则报错、重则崩溃；结果回主线程再提交。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            架构和 Go 后端的「<strong>领域逻辑（纯函数/内部包）+ Handler 薄层</strong>」一模一样：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">LevelPreview</code> 像 HTTP handler，只负责解析参数（<code class="bg-teal-100 px-1 rounded text-xs font-mono">[Export]</code>）和写响应（贴图/节点/信号）；
            生成算法像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">internal/gamegen</code> 包，可单测、可基准测试（<code class="bg-teal-100 px-1 rounded text-xs font-mono">go test -bench</code> ≈ 控制台 Stopwatch）。别把业务规则塞进 handler——同理别把算法塞进 Node。
          </p>
        </aside>
      </section>

      <!-- 9. 如何阅读本模块 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          如何阅读本模块：子文档地图与学习路线
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          本模块分三大板块，代码统一用 <strong>C#</strong>（方便和 Godot / .NET 对接），同时给出可直接运行的纯 .NET 控制台程序，方便你脱离引擎先验证算法本身。
          前置知识只需要：C# 基础（数组、循环、方法、类与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">struct</code>、泛型）、二维坐标与向量加减法、基本的取整/取模。Godot 部分建议先了解 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 子文档地图</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">📄</span><span><strong>你正在读：游戏算法总览与选型</strong>（本篇）——全景地图、选型表、性能与确定性意识。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">1️⃣</span><span><strong>生成篇 1/8：</strong><Link :route="'game-algo-gen-1-noise'" text="噪声基础：Perlin / Simplex / Value / Cellular" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />——手写三种噪声、插值、fBm、种子复现、Godot 接入。本篇的下一站。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">2️⃣</span><span><strong>生成篇 2/8：</strong><Link :route="'game-algo-gen-2-terrain'" text="程序化地形" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />——把噪声高度图变成可玩地形：海陆、坡度、生物群系、区块。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">3️⃣-8️⃣</span><span><strong>生成篇其余各节（以左侧菜单为准）</strong>：地牢/房间结构（BSP、随机游走、元胞自动机）、地图与生物群系、规则拼图（WFC）、物体散布与采样（泊松盘、抖动网格）、程序化纹理与特效、关卡/结构生成等。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">🎲</span><span><strong>随机篇（game-algo-random）</strong>：PRNG 原理与选型、加权表与保底、洗牌/采样、正态与泊松分布、可复现随机流设计等，和生成篇的噪声/地图配合使用。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">⚡</span><span><strong>优化篇（game-algo-optimization）</strong>：A* 与网格寻路、流场、空间划分（空间哈希/四叉树/BVH）、动态规划、博弈搜索等，专注「大量候选里快速找解」。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">推荐阅读顺序</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>先读本篇</strong>，建立「生成 / 随机 / 优化」三分类 + 种子确定性的全局观，遇到后续问题能回到第 3 节查表。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>按顺序读生成篇 1→8</strong>：噪声是后面地形、纹理、群系的共同底座，不要跳过手写实现；每篇的 C# 示例建议真的建一个控制台项目跑一遍、改 seed 看输出变化。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>生成篇 + 随机篇交叉实践</strong>：比如「噪声定地形 + 加权表定矿石 + 泊松盘撒树」，拼一个小型地图生成器；重点练「主种子派生多个子流」。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full items-center justify-center text-xs font-bold flex">4</span><span class="text-slate-600"><strong>最后读优化篇</strong>：当你的地图/单位数量开始变大，再学寻路与空间划分，并始终用实测数据（Stopwatch / Profiler）验证收益。</span></li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">每篇的固定学习套路</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先跑通控制台版</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet new console -n Demo</code> 新建项目，替换 Program.cs，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code> 看输出。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>改参数观察规律</strong>：改 seed、改 frequency、改 octaves/gain，对比输出与耗时；「能预测改参数后的结果」才算真的懂了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>再包进 Godot 节点</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Image</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw()</code> 可视化出来；看到结果，手感会完全不同。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>总结自己的参数表</strong>：记录「好用的参数区间」（如 fBm 常用 4~6 octaves、gain≈0.5、lacunarity≈2.0），以后项目里直接复用。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>边学边攒一个自己的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GameAlgorithms</code> 类库，把 PRNG、加权表、噪声、空间哈希写成<strong>无引擎依赖的纯 C#</strong> 文件；
            每个类配一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Main</code> 或测试用例。将来换引擎（Godot → 其他）时，这些算法资产可以整套带走。</p>
        </aside>
      </section>

      <!-- 10. 常见误区 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与误区
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把「随机」和「噪声」混为一谈</strong>：纯随机（白噪声）相邻值毫无关系，做地形/纹理像电视雪花；噪声是「相邻坐标结果相近」的连续随机。离散事件用 PRNG，空间连续变化用噪声。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>玩法逻辑里用全局不规范随机</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Random()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Randi()</code> 不设种子、共享全局流、用 <code class="bg-slate-100 text-slate-700 px-1 rounded text-xs font-mono">string.GetHashCode()</code> 当种子——回放、存档、测试全都不可靠。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>生成完不校验可玩性</strong>：地牢房间不连通、出生点落在墙里、全图 90% 是海、刷新点被障碍堵死。生成算法必须配「后验约束」：连通性 BFS、最小陆地比例、必要房间数，不满足就重试（并设最大重试次数）。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>不看值域直接套阈值</strong>：手写 Perlin 原始值约 ±0.707，Simplex 缩放后约 ±1，Value 噪声在 [0,1]，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> 约 [-1,1]——阈值照搬别人的参数，结果不是全海就是全山。先用统计（min/max/直方图）确认值域再映射。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>过早优化 / 凭直觉优化</strong>：在没有 Profile 的情况下手写复杂数据结构，甚至把每帧只做一次的初始化优化半天。先测基线，再针对真正的热点动手。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>热路径里不断分配内存</strong>：每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List&lt;T&gt;</code>、LINQ 查询、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new int[]</code>、字符串格式化，都会造成 GC 抖动；噪声/寻路这类循环里尤其致命。预分配、复用缓冲、用 struct/数组。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>重复造引擎已有的轮子</strong>：明明 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AStarGrid2D</code> / 物理 broadphase 已经够用且是 C++ 实现，却先手写一套慢的再调优。手写用于学习与特殊需求，生产优先验证引擎内置是否满足。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把 Big-O 当唯一标准</strong>：忽视常数、内存局部性、分配次数和实际 n 的大小；O(n²) 在 n=30 时通常是最优解，O(n) 的哈希表反而因构建和 GC 更慢。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>不封版本就改生成算法</strong>：直接改噪声/生成逻辑会让老存档、老种子生成的世界变样甚至崩坏。存档里记算法版本，必要时保留旧版本生成器分支。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两个「看起来没问题」的隐蔽错误</strong><br/>
            1. <strong>Dictionary 枚举顺序决定随机消耗顺序</strong>：同一个 seed 在不同运行/增删元素后结果变化，且很难复现；需要稳定顺序时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List</code> 或按 key 排序后再处理。<br/>
            2. <strong>跨平台浮点严格一致性</strong>：单机回放一般没影响，但多人锁步联机中，<code class="bg-amber-100 px-1 rounded text-xs font-mono">MathF.Sin</code>/<code class="bg-amber-100 px-1 rounded text-xs font-mono">Pow</code> 在不同平台可能末位不同，累积后分叉；关键模拟用定点/整数或定期校验哈希。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>给自己定一条硬规则：<strong>每个随机/生成模块都必须能用固定种子复现，并有一个「不变量测试」</strong>——
            例如「100 次采样值都在预期区间」「两套实现结果一致」「生成地图后所有房间可达」。这些测试几秒钟就能跑完，能挡住 90% 的回归问题。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三大类定位</strong>：生成造内容（噪声/fBm、地牢结构、WFC、采样）；随机控结果（PRNG、权重表、洗牌、坐标哈希）；优化省算力（寻路、空间划分、DP、搜索）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型先问三个问题</strong>：数据规模多大（n）？是生成一次还是每帧都算？需要可复现/可测试吗？答案直接决定复杂度上限与数据结构选择。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>确定性是工程底线</strong>：一个主种子 → 派生子种子 → 空间用坐标哈希、事件用独立 RNG 流；RNG 当参数注入；不依赖全局状态、时间、遍历顺序和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string.GetHashCode()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>性能靠测量</strong>：60 FPS 只有 16.6 ms 总预算；先 Profile、再看算法与分配、把重活移出热路径；Big-O 之外还要看常数、缓存与 GC。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与 Godot/C# 结合</strong>：优先确认引擎内置模块（FastNoiseLite、AStar、Navigation、物理 broadphase），纯算法核心与 Node 外壳分离；主线程提交场景/贴图操作。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          接下来就进入生成篇的第一站——<Link :route="'game-algo-gen-1-noise'" text="噪声基础：Perlin / Simplex / Value / Cellular" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />。
          准备好一个 .NET 控制台项目，把第 6、7 节的两个示例亲手跑一遍，然后从最基础的 Value Noise 开始手写——你会看到「随机」是怎么一步步变成「地形」的。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            学完本篇可以把这三类算法记成前端性能优化的老朋友：<strong>生成</strong> ≈ 用设计 token/配置批量产出组件变体；<strong>随机</strong> ≈ 固定 seed 让快照测试稳定可复现；
            <strong>优化</strong> ≈ 用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Map</code> 索引 + 虚拟列表替代全量扫描与全量渲染。核心思想都是：<strong>用确定的数据和结构，替代不可控的扫荡。</strong>
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <span></span>
        <Link :route="'game-algo-gen-1-noise'" text="下一节：噪声基础 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "全景图：三大类" },
  { id: "sec-2", name: "适用场景与代表算法" },
  { id: "sec-3", name: "选型决策表" },
  { id: "sec-4", name: "复杂度与性能意识" },
  { id: "sec-5", name: "确定性与种子复现" },
  { id: "sec-6", name: "实战一：种子随机 + 权重表" },
  { id: "sec-7", name: "实战二：空间哈希" },
  { id: "sec-8", name: "与 Godot / C# 结合" },
  { id: "sec-9", name: "如何阅读本模块" },
  { id: "sec-10", name: "常见误区" },
  { id: "sec-11", name: "小结" },
]

const panoramaDiagram = `                        游戏算法全景
          ┌───────────────────┼───────────────────┐
        生成                随机                优化
   「造出内容」         「控制不确定性」       「快速找解」
   ──────────          ──────────           ──────────
   噪声 + fBm           PRNG / 种子          A* / Dijkstra / BFS
   地形 / 生物群系      加权掉落表           Flow Field 流场
   地牢 BSP / 游走      洗牌 Fisher-Yates    空间哈希 / 四叉树 / BVH
   WFC / L-System       泊松盘 / 蓝噪声      背包 DP / 贪心
   纹理 / 散布          坐标哈希             Minimax / MCTS
          └───────────────────┴───────────────────┘
             共同底座：数学（向量/插值/概率） + 确定性（seed）`

const budgetCheatSheet = `帧率        每帧总预算     说明
60 FPS      16.6 ms        主流动作/平台游戏目标
30 FPS      33.3 ms        策略/重模拟游戏可接受
120 FPS     8.3 ms         高刷/竞技游戏，留给脚本的时间极少

经验量级（C# 桌面端，仅作直觉参考，务必实测）：
  · 100 万次简单算术 / 数组访问      ≈ 1~5 ms
  · 100 万次 Dictionary 查询          ≈ 10~30 ms
  · 64×64 网格（4096 点）fBm 5 octaves ≈ 远小于 1 ms
  · 256×256 贴图（65536 点）fBm 5 octaves ≈ 数 ms（加载期一次做没问题）
  · 1000×5000 暴力距离检测（500 万次） ≈ 十几到几十 ms（每帧做就超预算）

原则：
  加载期一次性生成  → 接受几十上百 ms
  每帧循环里执行    → 目标控制在你预算的 1~2 ms 以内
  不确定就测        → Stopwatch / Godot Profiler，先基线后优化`

const seededLootCode = `using System;

// 确定性随机数：SplitMix64（同一个 seed 永远产出同一串数）
public sealed class SplitMix64
{
    private ulong _state;

    public SplitMix64(ulong seed)
    {
        _state = seed;
    }

    public ulong NextU64()
    {
        unchecked
        {
            _state += 0x9E3779B97F4A7C15UL;
            ulong z = _state;
            z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9UL;
            z = (z ^ (z >> 27)) * 0x94D049BB133111EBUL;
            return z ^ (z >> 31);
        }
    }

    // [0, 1)：取高 24 位，避免低位质量差
    public float NextFloat() => (NextU64() >> 40) * (1f / 16777216f);

    // [min, maxExclusive)
    public int Range(int min, int maxExclusive)
        => min + (int)(NextU64() % (ulong)(maxExclusive - min));
}

// 加权表：累计权重数组，查表 O(项数)，项数少时比二分更快
public sealed class WeightedTable<T>
{
    private readonly T[] _items;
    private readonly int[] _cumulative;
    private readonly int _total;

    public WeightedTable((T item, int weight)[] entries)
    {
        _items = new T[entries.Length];
        _cumulative = new int[entries.Length];
        int sum = 0;
        for (int i = 0; i < entries.Length; i++)
        {
            if (entries[i].weight <= 0)
                throw new ArgumentException("权重必须为正数");
            _items[i] = entries[i].item;
            sum += entries[i].weight;
            _cumulative[i] = sum;
        }
        _total = sum;
    }

    // 传入具体的 roll（0 <= roll < total），方便测试直接喂边界值
    public T Pick(int roll)
    {
        int r = roll % _total;
        for (int i = 0; i < _cumulative.Length; i++)
        {
            if (r < _cumulative[i]) return _items[i];
        }
        return _items[_items.Length - 1];
    }

    // 玩法代码里的常规用法：从 PRNG 取随机数再查表
    public T Pick(SplitMix64 rng) => Pick(rng.Range(0, _total));
}

class Program
{
    static void Main()
    {
        var table = new WeightedTable<string>(new (string, int)[]
        {
            ("普通矿石", 50),
            ("草药", 30),
            ("稀有遗物", 15),
            ("传说核心", 5),
        });

        // 同一 seed 跑两遍：结果必须逐项一致
        var a = new SplitMix64(2026UL);
        var b = new SplitMix64(2026UL);
        var c = new SplitMix64(2027UL);

        Console.Write("seed 2026: ");
        for (int i = 0; i < 8; i++) Console.Write(table.Pick(a) + " ");
        Console.WriteLine();

        Console.Write("seed 2026: ");
        for (int i = 0; i < 8; i++) Console.Write(table.Pick(b) + " ");
        Console.WriteLine();

        Console.Write("seed 2027: ");
        for (int i = 0; i < 8; i++) Console.Write(table.Pick(c) + " ");
        Console.WriteLine();

        // 可测试性：直接喂边界值验证权重区间
        Console.WriteLine($"roll=0 -> {table.Pick(0)}, roll=49 -> {table.Pick(49)}, roll=50 -> {table.Pick(50)}, roll=95 -> {table.Pick(95)}");
    }
}`

const seededLootOutput = `seed 2026: 草药 普通矿石 普通矿石 稀有遗物 普通矿石 普通矿石 草药 传说核心
seed 2026: 草药 普通矿石 普通矿石 稀有遗物 普通矿石 普通矿石 草药 传说核心
seed 2027: 普通矿石 普通矿石 草药 普通矿石 普通矿石 普通矿石 普通矿石 草药
roll=0 -> 普通矿石, roll=49 -> 普通矿石, roll=50 -> 草药, roll=95 -> 传说核心`

const spatialHashCode = `using System;
using System.Collections.Generic;
using System.Diagnostics;

class Program
{
    // 内嵌最小 PRNG（同 SplitMix64 思路），保证每次运行数据一致
    static ulong _state = 0x1234ABCD5678EF90UL;

    static ulong NextU64()
    {
        unchecked
        {
            _state += 0x9E3779B97F4A7C15UL;
            ulong z = _state;
            z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9UL;
            z = (z ^ (z >> 27)) * 0x94D049BB133111EBUL;
            return z ^ (z >> 31);
        }
    }

    static float Rand01() => (NextU64() >> 40) * (1f / 16777216f);

    static void Main()
    {
        const int N = 5000;          // 实体数量
        const int Q = 1000;          // 查询次数
        const float WorldSize = 1000f;
        const float Radius = 25f;
        const float RadiusSq = Radius * Radius;

        var pts = new (float X, float Y)[N];
        for (int i = 0; i < N; i++)
            pts[i] = (Rand01() * WorldSize, Rand01() * WorldSize);

        var queries = new (float X, float Y)[Q];
        for (int i = 0; i < Q; i++)
            queries[i] = (Rand01() * WorldSize, Rand01() * WorldSize);

        // 1) 暴力法：每个查询扫全部实体，O(N·Q)
        var sw = Stopwatch.StartNew();
        long bruteTotal = 0;
        foreach (var q in queries)
        {
            int count = 0;
            for (int i = 0; i < N; i++)
            {
                float dx = pts[i].X - q.X;
                float dy = pts[i].Y - q.Y;
                if (dx * dx + dy * dy <= RadiusSq) count++;
            }
            bruteTotal += count;
        }
        sw.Stop();
        Console.WriteLine($"暴力法  : 命中 {bruteTotal}, 耗时 {sw.ElapsedMilliseconds} ms");

        // 2) 空间哈希：格子边长 >= 查询半径，因此只需查周围 3x3 格
        sw.Restart();
        int cellSize = (int)MathF.Ceiling(Radius);
        var grid = new Dictionary<(int, int), List<int>>();
        for (int i = 0; i < N; i++)
        {
            var key = ((int)(pts[i].X / cellSize), (int)(pts[i].Y / cellSize));
            if (!grid.TryGetValue(key, out var list))
            {
                list = new List<int>();
                grid[key] = list;
            }
            list.Add(i);
        }

        long hashTotal = 0;
        foreach (var q in queries)
        {
            int cx = (int)(q.X / cellSize);
            int cy = (int)(q.Y / cellSize);
            int count = 0;
            for (int oy = -1; oy <= 1; oy++)
            {
                for (int ox = -1; ox <= 1; ox++)
                {
                    if (!grid.TryGetValue((cx + ox, cy + oy), out var list)) continue;
                    foreach (int idx in list)
                    {
                        float dx = pts[idx].X - q.X;
                        float dy = pts[idx].Y - q.Y;
                        if (dx * dx + dy * dy <= RadiusSq) count++;
                    }
                }
            }
            hashTotal += count;
        }
        sw.Stop();
        Console.WriteLine($"空间哈希: 命中 {hashTotal}, 耗时 {sw.ElapsedMilliseconds} ms");
        Console.WriteLine($"结果一致: {bruteTotal == hashTotal}");
    }
}`

const spatialHashOutput = `暴力法  : 命中 9809, 耗时 28 ms
空间哈希: 命中 9809, 耗时 2 ms
结果一致: True`

const godotLevelPreviewCode = `using Godot;
using System.Collections.Generic;

public partial class LevelPreview : Node2D
{
    [Export] public int Seed { get; set; } = 2026;
    [Export] public int MapSize { get; set; } = 48;
    [Export] public int CellPixels { get; set; } = 16;

    private FastNoiseLite _heightNoise = null!;
    private FastNoiseLite _moistureNoise = null!;
    private readonly List<Vector2I> _treeCells = new();
    private System.Random _rng = null!;

    public override void _Ready()
    {
        // 高度：Simplex + fBm，负责海陆与山地
        _heightNoise = new FastNoiseLite
        {
            Seed = Seed,
            NoiseType = FastNoiseLite.NoiseTypeEnum.Simplex,
            Frequency = 0.035f,
            FractalType = FastNoiseLite.FractalTypeEnum.Fbm,
            FractalOctaves = 4,
        };

        // 湿度：Perlin，换一个派生 seed 避免与高度相关
        _moistureNoise = new FastNoiseLite
        {
            Seed = Seed + 7919,
            NoiseType = FastNoiseLite.NoiseTypeEnum.Perlin,
            Frequency = 0.02f,
        };

        // 随机散布：固定种子 + 固定遍历顺序 = 可复现
        _rng = new System.Random(Seed);
        for (int y = 0; y < MapSize; y++)
        {
            for (int x = 0; x < MapSize; x++)
            {
                float h = _heightNoise.GetNoise2D(x, y);
                float m = _moistureNoise.GetNoise2D(x, y);
                // 只在草地附近、湿度足够且概率命中时放树
                if (h > -0.05f && h < 0.35f && m > 0.0f && _rng.NextDouble() < 0.06)
                {
                    _treeCells.Add(new Vector2I(x, y));
                }
            }
        }

        QueueRedraw();
        GD.Print($"Seed={Seed} 地图 {MapSize}x{MapSize}，树 {_treeCells.Count} 棵");
    }

    public override void _Draw()
    {
        for (int y = 0; y < MapSize; y++)
        {
            for (int x = 0; x < MapSize; x++)
            {
                float h = _heightNoise.GetNoise2D(x, y);
                Color c = h < -0.15f ? Color.FromHtml("#1e40af") // 水
                        : h < 0.10f  ? Color.FromHtml("#e2e8f0") // 沙滩
                        : h < 0.45f  ? Color.FromHtml("#4d7c0f") // 草地
                        : Color.FromHtml("#6b7280");               // 山地
                DrawRect(new Rect2(x * CellPixels, y * CellPixels, CellPixels, CellPixels), c);
            }
        }
        foreach (var cell in _treeCells)
        {
            var center = new Vector2((cell.X + 0.5f) * CellPixels, (cell.Y + 0.5f) * CellPixels);
            DrawCircle(center, CellPixels * 0.35f, Color.FromHtml("#065f46"));
        }
    }
}`

const godotBuildAndOutput = `# 在 Godot 编辑器中点击右上角 Build 后按 F5；或用命令行构建：
dotnet build

# Output 面板输出（示意，树的数量由 Seed 与噪声决定）：
Seed=2026 地图 48x48，树 73 棵`

const summaryCard = `┌──────────────── 游戏算法速查 ────────────────┐
│ 生成：噪声+fBm → 地形纹理；BSP/游走/元胞 → 地牢；WFC → 拼图关卡 │
│ 随机：SplitMix64 + 显式 seed；权重表 Pick(roll)；Fisher-Yates  │
│ 优化：A*/Flow Field 寻路；空间哈希/四叉树加速；DP/贪心选最优     │
│ 确定性：主 seed → 子种子；空间用坐标哈希；RNG 当参数注入          │
│ 性能：帧预算 16.6ms；先测量；重活移出热路径；热路径零分配        │
│ 落地：纯 C# 核心 + Godot 薄壳；优先引擎内置，手写用于学习/特殊需求 │
└──────────────────────────────────────────────┘`
</script>

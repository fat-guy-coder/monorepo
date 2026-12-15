<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">关卡图与可玩性验证：连通性 / 种子复现</h1>
          <p class="text-sm text-slate-500 mt-1">把生成出的关卡抽象成图，用 BFS/DFS 验证连通、路径、环路与钥匙锁顺序，再用 seed + 版本号保证可复现</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 8/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          生成不是终点：为什么关卡要抽象成图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面几节解决了「怎么生成房间 / 地牢 / 图块 / 散布物」。但生成算法只保证<strong>按规则产出了东西</strong>，
          不保证产出的东西<strong>好玩、能通关</strong>：出口可能被围死、钥匙可能锁在需要它才能开的门后面、半数房间是进了就掉头的死胡同。
          所以专业流程一定是：<strong>生成 → 抽象成图 → 自动验证 → 不合格就换派生种子重试（有上限）</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关卡元素</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">图论对象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">房间 / 区域</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">节点 Node</td><td class="px-4 py-2 border border-slate-200">带类型（战斗/宝箱/商店/休息/Boss）、难度、可能带钥匙</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">门 / 走廊 / 传送</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">边 Edge</td><td class="px-4 py-2 border border-slate-200">可带锁（需要某把钥匙），可单向</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">最短通关路线</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">关键路径</td><td class="px-4 py-2 border border-slate-200">起点到出口的最短路径（BFS 求），决定通关长度</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可选内容</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">分支 / 死路</td><td class="px-4 py-2 border border-slate-200">离开主路后不再汇回的支路；末端房间度数 ≤ 1</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">绕路近道</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">环路 Cycle</td><td class="px-4 py-2 border border-slate-200">提供第二条路线，让玩家有选择，不是错误</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="graphDiagram" title="🧭 一间小地牢的图抽象" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            生成的关卡图像 <strong>Vue Router 的路由表 + 权限守卫</strong>：路由是节点、跳转是边、<code class="bg-purple-100 px-1 rounded text-xs font-mono">meta.requiresAuth</code> 是锁。
            上线前写的 E2E 测试（从登录页能否走到每个页面、有没有死链、有没有路由环）就等价于这里的自动验证。
            也像构建后跑 <code class="bg-purple-100 px-1 rounded text-xs font-mono">link checker</code> 检查站点所有页面是否可达。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            关卡图很像 Go 微服务的<strong>依赖拓扑图</strong>：服务是节点、RPC 调用是边、鉴权 token 是锁。上线前做连通性 / 循环依赖检查（拓扑排序）与健康检查，就像这里的 BFS 可达性和环检测；区别是游戏里「环」通常是好事（多条路线），而服务依赖里的环通常是灾难（<code class="bg-teal-100 px-1 rounded text-xs font-mono">go mod</code> 循环引用、死锁）。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-5">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            像商场开业前的<strong>消防疏散演练</strong>：每个店铺是房间、走廊是边、防火门是单向/锁门。验收要问：所有店铺都能从入口走到吗？每个店铺都能走到安全出口吗？安全通道的钥匙放在锁后面的房间里了吗？死胡同比例会不会太高？
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>验证必须是<strong>生成管线的一部分</strong>，而不是上线前的人工抽查。
            发现不合格关卡时，<strong>绝不能无上限地 while(true) 重生成</strong>——必须限制尝试次数、每次用独立派生种子，并在全部失败时返回失败报告让上层决定降级（放宽约束 / 换模板 / 报错）。</p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          图模型：Room / Edge / LevelGraph
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先用一套最小的数据结构把关卡装起来。设计要点：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>房间 Id 连续且等于下标</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0..N-1</code>，邻接表用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;Edge&gt;[]</code> 索引，遍历顺序天然稳定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>无向走廊存两条有向弧，但逻辑边只记一条</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Edges.Count</code> 是真实边数，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Outgoing/Incoming</code> 给 BFS 直接遍历。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>钥匙挂在房间上（KeyId）、锁挂在门上（LockId）</strong>：编号从 0 开始，-1 表示没有。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要依赖 Dictionary / HashSet 的遍历顺序</strong>：需要排序时按 Id 或枚举名显式 OrderBy；这一点直接影响种子复现。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="levelGraphCode" title="LevelGraph.cs（示例 1：完整图模型）" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">KeyId</code> 和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">LockId</code> 做成可写（set），是因为生成器通常先建好房间和走廊，再回头「埋钥匙、上锁」；<code class="bg-blue-100 px-1 rounded text-xs font-mono">SetLock</code> 会同时给无向走廊的两个方向都上锁，避免出现「顺向要钥匙、反向不要」的漏洞。</p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          连通性验证：BFS / DFS 全可达
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          连通性验证回答两个问题，<strong>两个都要查</strong>：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>正向可达</strong>：从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Start</code> 做 BFS/DFS，访问数必须等于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RoomCount</code>——否则有孤立房间。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>反向可达</strong>：从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Exit</code> 沿入边反向做 BFS，所有房间都必须能被访问——否则存在「进得去、出不来」的陷阱区（单向门时尤其常见）。</span></li>
        </ol>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">算法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">容器</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">BFS</td><td class="px-4 py-2 border border-slate-200 font-mono">Queue</td><td class="px-4 py-2 border border-slate-200">连通性、最短路径（边数最少）、分层距离</td><td class="px-4 py-2 border border-slate-200 font-mono">O(V + E)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">DFS</td><td class="px-4 py-2 border border-slate-200 font-mono">Stack / 递归</td><td class="px-4 py-2 border border-slate-200">连通性、环检测（回边）、遍历分量</td><td class="px-4 py-2 border border-slate-200 font-mono">O(V + E)</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把验证器写成完整文件：BFS 正反向可达、最短路径、无向走廊环检测、死路比例，以及可玩性指标与统一报告。
          报告里所有浮点和种子都用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CultureInfo.InvariantCulture</code> 格式化，保证不同系统输出一致。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="validatorCode" title="GraphValidator.cs（示例 2：验证器 + 验证报告）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">对一个合法关卡运行后，报告输出类似：</p>
        <div class="mb-4">
          <Code language="text" :code="validatorOutput" title="📟 ValidationReport.ToText()（输出示意）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「连通性」拆成<strong>拓扑连通</strong>与<strong>带钥匙连通</strong>两层：
            这里的 BFS 只看拓扑（忽略锁），专门检查结构缺陷；锁/钥匙是否能按顺序打开由下一节的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">LockKeySolver</code> 做状态空间搜索。
            两层都通过才叫「真的能通关」。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：只查一个方向不够</strong><br/>
            如果关卡里有单向门（跳崖、单向传送、单行道），<code class="bg-amber-100 px-1 rounded text-xs font-mono">Start</code> 正向可达所有房间，不代表每个房间都能回到出口。反例：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Exit -&gt; A -&gt; Start</code>（两条都是单向），正向从 Start 只能到 A——必须正反各跑一次并分别报告。</p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          关键路径、分支与环路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          连通只回答「能不能到」，关卡结构好不好还想知道<strong>路有多长、有多少可选内容、有没有绕路</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>关键路径（主路径）</strong>：BFS 求出的 Start → Exit 最短路径，序列长度减 1 就是<strong>最短通关边数</strong>。它决定速通时间和最低必须经历的房间。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分支</strong>：不在主路径上的房间。支路末端（度数 ≤ 1、且不是起点/终点）是死路。死路可以是奖励房（宝箱/商店），但比例过高说明玩家在走回头路。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>环路</strong>：DFS 遇到回边（已访问且不是父节点）说明存在环。用<strong>圈秩（cyclomatic number）</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">E - V + C</code>（E 边数、V 节点数、C 连通分量数）可以量化「有几个独立环」，C=1 时就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">E - V + 1</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>捷径效应</strong>：给主路径两个非相邻节点加一条边，会同时制造一个环 + 一条更短的主路径（示例：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0-1-2-3-4-5-6-7</code> 加边 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">4-6</code> 后，主路径变成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0-1-2-3-4-6-7</code>）。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="structureAnalysis" title="🧭 结构指标速查" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            关键路径像<strong>页面主流程（注册 → 下单 → 支付）</strong>，分支像「帮助中心 / 活动页」这类可选入口，环路像面包屑与返回按钮形成的多条到达路径。前端用 Bundle Analyzer 看主包 / 懒加载分支占比，游戏里则看主路径房间占比与死路比例——都是「必要内容 vs 可选内容」的度量。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：有环 ≠ 坏关卡</strong><br/>
            不要一看到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">HasCycle=true</code> 就把关卡判为失败。环提供绕路、探索感和回退路线，是地牢设计的常见正向元素。
            真正要拦的是：孤立房间、出不去、钥匙锁死循环、死路比例爆表。把环作为<strong>指标记录</strong>，而不是硬性拒绝条件。</p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Lock-and-Key 依赖：钥匙 / 锁顺序可解
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          锁与钥匙是最经典的<strong>依赖关系</strong>：要过锁门 L，必须先拿到钥匙 K；要拿到 K，又必须先通过某些房间。
          常见死局：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>钥匙在锁后面</strong>：门 L 在主路径上，钥匙 K 就在 L 后面的房间里 → 永远拿不到 K。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>循环依赖</strong>：钥匙 A 在锁 B 后，钥匙 B 在锁 A 后 → 两扇门都打不开。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分支钥匙被锁在唯一主干后面</strong>：支路里其实有备用路线，但都被同一把锁挡住。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用<strong>状态空间 BFS</strong> 精确判断：状态是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(当前房间, 已拿到的钥匙位图)</code>。
          从起点状态出发，能走的边 = 未上锁，或锁的编号已出现在钥匙位图里；进入新房间时把房间里的钥匙并入位图。
          只要 BFS 能到达出口状态，就说明<strong>存在一条合法的拿钥匙→开门顺序</strong>。最多支持 64 把钥匙（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ulong</code> 位图）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="lockKeyCode" title="LockKeySolver.cs（示例 3：状态空间搜索）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">把钥匙放在它自己的锁后面，验证器会给出：</p>
        <div class="mb-4">
          <Code language="text" :code="lockKeyOutput" title="📟 不可解示例输出" :hiddenToolbar="true" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            像密室逃脱：房间是节点、密码门是锁、线索是钥匙。店员验收密室时会亲自走一遍「先找到哪条线索、再开哪扇门」；如果某条线索被锁在需要它才能打开的房间，那就是设计事故。状态空间 BFS 就是自动替你「走一遍所有可能顺序」的验收员。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>另一种常见做法是建「钥匙 / 锁依赖图」再做拓扑排序——实现简单，但在<strong>多个分支提供同一把钥匙</strong>或<strong>可选路线</strong>时容易误判。
            状态空间 BFS 对地图规模（几十个房间、几把钥匙）来说完全够快；状态数上限约为 <code class="bg-blue-100 px-1 rounded text-xs font-mono">房间数 × 2^(钥匙数)</code>，钥匙数超过 10 把时建议改成分层裁剪或按章节拆分验证。</p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          种子复现与调试：把「这次关卡」冻结成一行日志
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          程序化关卡的经典痛点：「昨天那个好关卡再也出不来了」。要保证<strong>同一个 seed 产出同一个关卡</strong>，需要同时冻结四样东西：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">记录项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">形式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么必须</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">baseSeed</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">0x0000000001352576</td><td class="px-4 py-2 border border-slate-200">玩家/策划输入的原始种子；固定 16 位小写十六进制，不随区域设置变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">attemptSeed</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">0x593794995d9792b0</td><td class="px-4 py-2 border border-slate-200">实际喂给 RNG 的种子（第 N 次重试的派生种子）；复现直接用它</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">算法版本</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">levelgen-1.0.0</td><td class="px-4 py-2 border border-slate-200">改了生成顺序/参数就升版本，旧播种子的快照才有解释力</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">引擎/运行时版本</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">4.4.stable.mono.official</td><td class="px-4 py-2 border border-slate-200">内置 RNG（如 Godot 的 RandomNumberGenerator）实现可能随版本调整</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">生成参数</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">rooms=12, maxAttempts=20</td><td class="px-4 py-2 border border-slate-200">参数也是关卡输入的一部分</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">推荐的日志格式（一行即可完整回放）：</p>
        <div class="mb-4">
          <Code language="text" :code="seedLogFormat" title="🧾 生成日志" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">复现与批量验证时，直接从日志/命令行拿 seed：</p>
        <div class="mb-4">
          <Code language="bash" :code="reproCommands" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重试必须派生独立种子</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">attemptSeed = Mix(baseSeed, attempt)</code>（示例用 SplitMix64 混合），不要继续复用同一条 RNG 流，否则「第几次失败」会影响下一次结果，复现日志里的 attemptSeed 也失去意义。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要在运行时用不稳定来源做种</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DateTime.Now</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Guid.NewGuid()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string.GetHashCode()</code>（.NET 每个进程随机化）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">object.GetHashCode()</code> 都不能用于可复现种子。字符串转种子用固定算法（如 FNV-1a）并记录。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>RNG 调用顺序就是契约</strong>：在循环里先抽「分支挂点」再抽「房间类型」还是反过来，产出的关卡完全不同。改调用顺序等于改算法——必须升 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AlgorithmVersion</code> 并更新快照。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>写金标测试（Golden Seeds）</strong>：挑 20~50 个 seed，把「验证是否通过 + 房间数 + 边数 + 主路径长度 + 房间类型分布」存成快照；CI 每次改动都跑一遍。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这就像前端把用户操作录成 <strong>fixture / 快照测试</strong>：seed = 随机数据的输入，AlgorithmVersion = 快照版本。也像 React 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">key</code> 与状态快照——同样的输入必须得到可对比的输出，否则回归测试无从谈起。另外 <code class="bg-purple-100 px-1 rounded text-xs font-mono">string.GetHashCode()</code> 的随机化，可以类比对象属性遍历顺序 / Map 迭代顺序不应假设稳定。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想彻底跨引擎版本稳定，可以把随机源换成自己实现的固定 PRNG（如下一节随机算法里的 PCG32 / SplitMix64），并在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GenerationResult</code> 里同时记录 <code class="bg-blue-100 px-1 rounded text-xs font-mono">PRNG 版本</code> 与引擎版本。这样即使将来升级 Godot，旧 seed 仍能复现旧关卡。</p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          可玩性指标：难度曲线、房间类型分布、通关路径长度
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「连通 + 可解」只是及格线，真正决定体验的是这些<strong>软指标</strong>。它们不需要复杂的模拟，从图上就能算出来，适合写进验证报告并做上下限检查：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">指标</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">怎么算</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">健康范围（示例）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异常时做什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">难度曲线</td><td class="px-4 py-2 border border-slate-200">取主路径（或全部可达房间按进度）每个房间的 Difficulty，按路径顺序排列</td><td class="px-4 py-2 border border-slate-200">总体单调上升；局部回落 ≤ 0.15；Boss 前有休息房</td><td class="px-4 py-2 border border-slate-200">重排房间类型 / 重新分配难度，或在报告中标警告</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">房间类型分布</td><td class="px-4 py-2 border border-slate-200">统计各 RoomType 数量 / 占比</td><td class="px-4 py-2 border border-slate-200">Combat 40%~55%；Treasure 10%~20%；Shop、Rest 各 ≤ 15%；Start/Exit/Boss 各 1</td><td class="px-4 py-2 border border-slate-200">调整权重表或强制保底（如出口前必出 Rest）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">最短通关路径长度</td><td class="px-4 py-2 border border-slate-200">BFS 主路径边数；或主路径房间数 / 总房间数</td><td class="px-4 py-2 border border-slate-200">按目标时长定；主线占比 50%~75% 比较均衡</td><td class="px-4 py-2 border border-slate-200">主线太短 → 增加主干房间 / 限制捷径；太长 → 增加分支</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">死路比例</td><td class="px-4 py-2 border border-slate-200">（非 Start/Exit 且邻居数 ≤ 1 的房间数） / 总房间数</td><td class="px-4 py-2 border border-slate-200">≤ 0.35~0.45；且死路末端最好给奖励</td><td class="px-4 py-2 border border-slate-200">把部分死路改造成环路、或合并短支路</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">环路数量</td><td class="px-4 py-2 border border-slate-200">圈秩 E - V + 1（连通时）</td><td class="px-4 py-2 border border-slate-200">1~3 个环通常足够提供绕路感</td><td class="px-4 py-2 border border-slate-200">仅记录，不拒绝；过多时警惕主路径被捷径截短</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="metricNotes" title="📐 难度曲线与小例子" :hiddenToolbar="true" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把<strong>硬性条件</strong>（连通、可达出口、路径存在、锁可解）和<strong>软性指标</strong>（难度曲线、分布、死路比例）分开：硬性条件不过 → 判定本次生成失败并重试；软性指标只记录 + 超阈值时警告（或计入「关卡评分」，从候选中挑最高分）。不要把所有指标都变成硬失败，否则约束一多，生成成功率会断崖式下跌。</p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot C# 实战：种子化 LevelGenerator + 验证报告
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的零件组装成完整的 Godot C# 生成器。流程如下：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>派生种子</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">attemptSeed = DeriveSeed(baseSeed, attempt)</code>，每次尝试独立。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>固定顺序生成</strong>：先主干（Start → Boss → Exit），再分支（每条新边都挂到已有节点，保证连通），再放锁与钥匙（钥匙在锁之前），最后加环路捷径。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>调用验证器</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GraphValidator.Validate(...)</code> 返回完整 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ValidationReport</code>。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>有上限重试</strong>：通过就返回结果；不通过记录 issues 并换下一个派生种子；达到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxAttempts</code> 后返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Success=false</code> + 最后一次报告，绝不无限循环。</span></li>
        </ol>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GenerationResult</code> 把地图、验证报告、实际种子、基础种子、尝试次数、算法版本、Godot 版本一次性带回，方便调用方展示或写入存档/日志。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="levelGeneratorCode" title="LevelGenerator.cs（示例 4：Godot 节点，挂在空场景根节点即可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后在 Output 面板得到报告与一行可复现日志：</p>
        <div class="mb-4">
          <Code language="bash" :code="generatorOutput" title="📟 Output（数值为示意，房间类型由种子决定）" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Generate()</code> 很像 Go 服务里的<strong>带重试的请求处理</strong>：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">MaxAttempts</code> 是重试上限，派生种子像每次重试的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">request-id</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">trace-id</code>，<code class="bg-teal-100 px-1 rounded text-xs font-mono">ValidationReport</code> 像结构化错误响应。
            区别是游戏重试要<strong>确定性</strong>（第 k 次重试的种子必须可算），而不是随机退避；全部失败时明确返回错误对象，而不是 panic 或无限循环。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别在生成中途混入其他 RNG 调用</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">BuildGraph</code> 里每次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">rng.Randf()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">rng.RandiRange()</code> 都会推进随机流。
            如果生成一半插了一条日志采样、特效随机或「不影响结果」的额外随机调用，后面的房间类型会整体错位，同 seed 不再产出同关卡。
            生成函数只用传入的这个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">rng</code> 实例，不要访问全局随机数。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>生成器返回<strong>结果对象</strong>而不是直接改场景：先生成并验证，确认成功后再实例化房间节点/敌人/宝箱。
            这样同一份 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">LevelGraph</code> 可以被测试、存档、联机同步复用，也方便在编辑器里预览或做「重新生成」按钮。</p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">while (!valid) Regenerate();</td><td class="px-4 py-2 border border-slate-200">约束太紧时卡死主线程；日志无限刷屏</td><td class="px-4 py-2 border border-slate-200">for attempt 0..MaxAttempts；每次独立种子；失败返回报告</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">只做 start 正向 BFS</td><td class="px-4 py-2 border border-slate-200">单向门导致「进得去出不来」的区域漏检</td><td class="px-4 py-2 border border-slate-200">正向 BFS + 从 Exit 反向 BFS 分别判定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">seed 用 decimal / 本地化格式 / 字符串哈希</td><td class="px-4 py-2 border border-slate-200">换机器、换区域设置、重启进程就复现不出</td><td class="px-4 py-2 border border-slate-200">固定小写 16 位十六进制 + InvariantCulture + FNV-1a</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">依赖 Dictionary / HashSet 遍历顺序</td><td class="px-4 py-2 border border-slate-200">房间顺序、RNG 消费顺序随运行时变化</td><td class="px-4 py-2 border border-slate-200">按 Id / 枚举值显式排序后再消费随机数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">连通就认为可通关</td><td class="px-4 py-2 border border-slate-200">钥匙在锁后面 / 循环依赖，玩家卡关</td><td class="px-4 py-2 border border-slate-200">连通验证之外再加 LockKeySolver 状态空间搜索</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">把「有环」或任一软指标超限当硬失败</td><td class="px-4 py-2 border border-slate-200">大量正常关卡被拒，生成成功率骤降</td><td class="px-4 py-2 border border-slate-200">区分硬性条件与软性评分；只记录环数量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">生成器内部混用全局随机数</td><td class="px-4 py-2 border border-slate-200">同 seed 结果漂移，重试也与日志对不上</td><td class="px-4 py-2 border border-slate-200">只使用传入的实例 rng，禁止访问全局随机源</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：重生成死循环是最常见的线上事故</strong><br/>
            「验证失败就直接重生成」在约束宽松时看起来没问题，一旦关卡规模变大或配置出错（比如钥匙编号越界、死路阈值写死成 0），
            就会在主线程里永远循环，游戏直接卡死且没有任何错误信息。上线前请务必用极端参数测试：
            极小房间数、极大房间数、0 钥匙、全锁门、所有房间单向——确认最坏情况下也能在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MaxAttempts</code> 次内带着错误报告返回。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>日志里把「失败原因」也记下来（哪些房间不可达、哪把锁不可解、死路比例多少），并做<strong>失败原因聚合</strong>：
            如果 90% 的失败都是「死路比例过高」，说明当前生成策略偏向长支路，应该调生成参数，而不是继续提高 <code class="bg-blue-100 px-1 rounded text-xs font-mono">MaxAttempts</code> 硬碰运气。</p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>图抽象</strong>：房间 = 节点、门/走廊 = 边；钥匙在节点上、锁在边上；单向边使方向变得重要。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>连通性</strong>：起点正向 BFS 查全可达，终点反向 BFS 查全可出；复杂度都是 O(V+E)。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结构指标</strong>：BFS 最短路径 = 关键路径；DFS 回边 = 环；圈秩 E-V+1 量化环数；死路比例看分支质量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Lock-and-Key</strong>：在 (房间, 钥匙位图) 状态空间里做 BFS，能到出口就是存在合法拿钥匙顺序。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>种子复现</strong>：记录 baseSeed + attemptSeed + AlgorithmVersion + 引擎版本 + 参数；固定十六进制格式、固定 RNG 调用顺序、禁止遍历顺序不稳定和全局随机源。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可玩性</strong>：硬性条件决定是否重试，软性指标（难度曲线、房间类型分布、通关长度、死路比例、环数量）用于评分和调参。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工程底线</strong>：重试必须有上限；失败返回验证报告；生成与实例化解耦。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节开始进入<strong>随机算法</strong>模块：先把「随机数本身」搞清楚（Seed / LCG / PCG / Xorshift），后面做权重随机、洗牌、战斗暴击都会建立在今天这套「可复现随机」的观念之上。
        </p>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-7-loot-build'" text="← 上一节：战利品与构筑生成" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-rng-1-prng'" text="下一节：伪随机数：Seed / LCG / PCG / Xorshift →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么关卡要抽象成图" },
  { id: "sec-2", name: "图模型：LevelGraph" },
  { id: "sec-3", name: "连通性验证：BFS / DFS" },
  { id: "sec-4", name: "关键路径、分支与环路" },
  { id: "sec-5", name: "Lock-and-Key 依赖" },
  { id: "sec-6", name: "种子复现与调试" },
  { id: "sec-7", name: "可玩性指标" },
  { id: "sec-8", name: "Godot 实战：LevelGenerator" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const graphDiagram = `房间类型：S=Start  C=Combat  T=Treasure  B=Boss  E=Exit
钥匙/锁：   (K0)=房间里有 0 号钥匙   [L0]=这扇门需要 0 号钥匙

                  支路1: C
                    |
S --- C --- C --[L0]-- C --- B --- E
      |              |
      T(K0)          +--- 环路捷径 ---> C ---+
                     (从 C 直接连到 B 前一个 C)

抽象成图：
  节点(房间): 0:S  1:C  2:C(K?)  3:C  4:C  5:C  6:C  7:B  8:E
  边(逻辑):  0-1, 1-2, 2-3, 3-4, 4-5, 5-6, 6-7, 7-8
             1-9(支路), 4-6(环路捷径)
  锁:        边 3-4 上 LockId=0
  关键路径:  0 -> 1 -> 2 -> 3 -> 4 -> 6 -> 7 -> 8（走了捷径，6 条边）
  环:        4 -> 5 -> 6 -> 4`

const levelGraphCode = `using System;
using System.Collections.Generic;

public enum RoomType { Start, Combat, Elite, Treasure, Shop, Rest, Boss, Exit }

public sealed class Room
{
    public int Id { get; init; }
    public RoomType Type { get; init; }
    public string Label { get; init; } = "";
    public float Difficulty { get; init; }      // 0~1，用于难度曲线
    public int KeyId { get; set; } = -1;        // 房间里的钥匙编号，-1 = 无
}

public sealed class Edge
{
    public int From { get; init; }
    public int To { get; init; }
    public int LockId { get; set; } = -1;       // 门需要的钥匙编号，-1 = 不锁
    public bool OneWay { get; init; }
}

public sealed class LevelGraph
{
    private readonly List<Room> _rooms = new();
    private readonly List<Edge> _edges = new();      // 逻辑边：无向边只记一条
    private readonly List<List<Edge>> _out = new();  // 邻接表，下标 = 房间 Id
    private readonly List<List<Edge>> _in = new();

    public int RoomCount => _rooms.Count;
    public IReadOnlyList<Room> Rooms => _rooms;
    public IReadOnlyList<Edge> Edges => _edges;
    public Room GetRoom(int id) => _rooms[id];
    public IReadOnlyList<Edge> Outgoing(int id) => _out[id];
    public IReadOnlyList<Edge> Incoming(int id) => _in[id];

    public Room AddRoom(RoomType type, string label, float difficulty = 0.3f)
    {
        int id = _rooms.Count;
        var room = new Room { Id = id, Type = type, Label = label, Difficulty = Math.Clamp(difficulty, 0f, 1f) };
        _rooms.Add(room);
        _out.Add(new List<Edge>());
        _in.Add(new List<Edge>());
        return room;
    }

    public void AddEdge(int from, int to, bool oneWay = false)
    {
        EnsureRoom(from);
        EnsureRoom(to);
        if (oneWay)
        {
            var edge = new Edge { From = from, To = to, OneWay = true };
            _edges.Add(edge); _out[from].Add(edge); _in[to].Add(edge);
            return;
        }
        var forward = new Edge { From = from, To = to };
        var backward = new Edge { From = to, To = from };
        _edges.Add(forward);
        _out[from].Add(forward); _in[to].Add(forward);
        _out[to].Add(backward);  _in[from].Add(backward);
    }

    // 无向走廊上锁：两个方向都设置 LockId
    public bool SetLock(int a, int b, int lockId)
    {
        bool changed = false;
        foreach (var e in _out[a]) if (e.To == b && !e.OneWay) { e.LockId = lockId; changed = true; }
        foreach (var e in _out[b]) if (e.To == a && !e.OneWay) { e.LockId = lockId; changed = true; }
        return changed;
    }

    public void SetKey(int roomId, int keyId) => _rooms[roomId].KeyId = keyId;

    public bool HasUndirectedEdge(int a, int b)
    {
        foreach (var e in _out[a]) if (e.To == b && !e.OneWay) return true;
        return false;
    }

    private void EnsureRoom(int id)
    {
        if (id < 0 || id >= _rooms.Count) throw new ArgumentOutOfRangeException(nameof(id), $"房间 {id} 不存在");
    }
}`

const validatorCode = `using System;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.Text;

public sealed class ValidationReport
{
    public bool IsValid { get; set; }
    public bool AllReachableFromStart { get; set; }
    public bool AllCanReachExit { get; set; }
    public bool PathExists { get; set; }
    public bool LocksSolvable { get; set; }
    public bool HasCycle { get; set; }
    public int RoomCount { get; set; }
    public int EdgeCount { get; set; }
    public int UnreachableCount { get; set; }
    public int ShortestPathLength { get; set; } = -1;
    public int DeadEndCount { get; set; }
    public float DeadEndRatio { get; set; }
    public List<int> ShortestPath { get; set; } = new();
    public List<int> Cycle { get; set; } = new();
    public List<float> DifficultyCurve { get; set; } = new();
    public SortedDictionary<string, int> RoomTypeCounts { get; set; } = new();
    public List<string> Issues { get; set; } = new();
    public ulong Seed { get; set; }
    public string AlgorithmVersion { get; set; } = GraphValidator.AlgorithmVersion;

    public string ToText()
    {
        var sb = new StringBuilder();
        sb.AppendLine($"[LevelGraph] rooms={RoomCount} edges={EdgeCount} seed=0x{Seed:x16} version={AlgorithmVersion}");
        sb.AppendLine($"  valid={IsValid} reachable={AllReachableFromStart} canReachExit={AllCanReachExit} locks={LocksSolvable} hasCycle={HasCycle}");
        sb.AppendLine($"  shortestPathEdges={ShortestPathLength} deadEnds={DeadEndCount} ({DeadEndRatio.ToString("P0", CultureInfo.InvariantCulture)}) unreachable={UnreachableCount}");
        if (ShortestPath.Count > 0) sb.AppendLine($"  mainPath={string.Join(" -> ", ShortestPath)}");
        if (Cycle.Count > 0) sb.AppendLine($"  cycle={string.Join(" -> ", Cycle)}");
        if (DifficultyCurve.Count > 0)
            sb.AppendLine("  difficulty=" + string.Join(" ", DifficultyCurve.Select(d => d.ToString("0.00", CultureInfo.InvariantCulture))));
        sb.AppendLine("  roomTypes=" + string.Join(" ", RoomTypeCounts.Select(kv => $"{kv.Key}:{kv.Value}")));
        foreach (var issue in Issues) sb.AppendLine("  ISSUE: " + issue);
        return sb.ToString().TrimEnd();
    }
}

public static class GraphValidator
{
    public const string AlgorithmVersion = "validator-1.0.0";
    public const float MaxDeadEndRatio = 0.45f;

    public static ValidationReport Validate(LevelGraph g, int startId, int exitId, ulong seed = 0)
    {
        var r = new ValidationReport { Seed = seed, RoomCount = g.RoomCount, EdgeCount = g.Edges.Count };

        // 1) 连通性：起点正向 BFS + 终点反向 BFS（单向门要两个方向都查）
        var fromStart = Reachable(g, startId, reverse: false);
        var toExit = Reachable(g, exitId, reverse: true);
        r.AllReachableFromStart = fromStart.Count == g.RoomCount;
        r.AllCanReachExit = toExit.Count == g.RoomCount;
        r.UnreachableCount = g.RoomCount - fromStart.Count;
        var unreachable = g.Rooms.Where(room => !fromStart.Contains(room.Id)).Select(room => room.Id).ToList();
        if (unreachable.Count > 0) r.Issues.Add("起点不可达房间: " + string.Join(",", unreachable));
        var stuck = g.Rooms.Where(room => !toExit.Contains(room.Id)).Select(room => room.Id).ToList();
        if (stuck.Count > 0) r.Issues.Add("无法到达出口的房间: " + string.Join(",", stuck));

        // 2) 最短通关路径（按边数，忽略锁；锁由第 4 步专门验证）
        var path = ShortestPath(g, startId, exitId);
        r.PathExists = path.Count > 0;
        r.ShortestPath = path;
        r.ShortestPathLength = path.Count > 0 ? path.Count - 1 : -1;
        if (!r.PathExists) r.Issues.Add("起点到出口不存在路径");

        // 3) 环检测（无向走廊）+ 死路比例
        bool hasCycle = TryFindUndirectedCycle(g, out var cycle);
        r.HasCycle = hasCycle;
        r.Cycle = cycle;
        r.DeadEndCount = g.Rooms.Count(room =>
            room.Type != RoomType.Start && room.Type != RoomType.Exit && NeighborCount(g, room.Id) <= 1);
        r.DeadEndRatio = g.RoomCount > 0 ? (float)r.DeadEndCount / g.RoomCount : 0f;
        if (r.DeadEndRatio > MaxDeadEndRatio)
            r.Issues.Add("死路比例过高: " + (r.DeadEndRatio * 100f).ToString("0", CultureInfo.InvariantCulture) + "%");

        // 4) 钥匙 / 锁依赖
        var lockResult = LockKeySolver.Solve(g, startId, exitId);
        r.LocksSolvable = lockResult.Solvable;
        if (!lockResult.Solvable) r.Issues.Add("钥匙/锁不可解: " + lockResult.Reason);

        // 5) 可玩性指标：房间类型分布 + 最短路径难度曲线
        foreach (var room in g.Rooms)
        {
            string key = room.Type.ToString();
            r.RoomTypeCounts[key] = r.RoomTypeCounts.TryGetValue(key, out int n) ? n + 1 : 1;
        }
        r.DifficultyCurve = path.Select(id => g.GetRoom(id).Difficulty).ToList();

        r.IsValid = r.AllReachableFromStart && r.AllCanReachExit && r.PathExists
                    && r.LocksSolvable && r.DeadEndRatio <= MaxDeadEndRatio;
        return r;
    }

    // BFS：返回从 startId 可达的所有房间；reverse=true 时沿入边反向走。
    public static HashSet<int> Reachable(LevelGraph g, int startId, bool reverse = false)
    {
        var visited = new HashSet<int> { startId };
        var queue = new Queue<int>();
        queue.Enqueue(startId);
        while (queue.Count > 0)
        {
            int cur = queue.Dequeue();
            foreach (var e in reverse ? g.Incoming(cur) : g.Outgoing(cur))
            {
                int next = reverse ? e.From : e.To;
                if (visited.Add(next)) queue.Enqueue(next);
            }
        }
        return visited;
    }

    // BFS 最短路：返回含首尾的房间序列；无路返回空列表。
    public static List<int> ShortestPath(LevelGraph g, int startId, int goalId)
    {
        if (startId == goalId) return new List<int> { startId };
        var parent = new int[g.RoomCount];
        Array.Fill(parent, -1);
        parent[startId] = startId;
        var queue = new Queue<int>();
        queue.Enqueue(startId);
        while (queue.Count > 0)
        {
            int cur = queue.Dequeue();
            foreach (var e in g.Outgoing(cur))
            {
                if (parent[e.To] != -1) continue;
                parent[e.To] = cur;
                if (e.To == goalId)
                {
                    var path = new List<int>();
                    for (int node = goalId; ; node = parent[node])
                    {
                        path.Add(node);
                        if (node == startId) break;
                    }
                    path.Reverse();
                    return path;
                }
                queue.Enqueue(e.To);
            }
        }
        return new List<int>();
    }

    private static int NeighborCount(LevelGraph g, int id)
    {
        var set = new HashSet<int>();
        foreach (var e in g.Outgoing(id)) set.Add(e.To);
        foreach (var e in g.Incoming(id)) set.Add(e.From);
        return set.Count;
    }

    // 无向环：DFS 遇到「已访问且不是父节点」的邻居即有环。
    public static bool TryFindUndirectedCycle(LevelGraph g, out List<int> cycle)
    {
        var result = new List<int>();
        cycle = result;
        var visited = new bool[g.RoomCount];
        var parent = new int[g.RoomCount];
        Array.Fill(parent, -1);
        bool found = false;
        void Dfs(int u)
        {
            if (found) return;
            visited[u] = true;
            foreach (var e in g.Outgoing(u))
            {
                if (e.OneWay) continue;
                int v = e.To;
                if (!visited[v]) { parent[v] = u; Dfs(v); if (found) return; }
                else if (v != parent[u])
                {
                    var chain = new List<int>();
                    int cur = u;
                    while (cur != -1 && cur != v && chain.Count <= g.RoomCount) { chain.Add(cur); cur = parent[cur]; }
                    if (cur == v) { result.Add(v); chain.Reverse(); result.AddRange(chain); result.Add(v); found = true; return; }
                }
            }
        }
        for (int i = 0; i < g.RoomCount && !found; i++)
            if (!visited[i]) Dfs(i);
        return found;
    }
}`

const validatorOutput = `[LevelGraph] rooms=12 edges=12 seed=0x593794995d9792b0 version=validator-1.0.0
  valid=True reachable=True canReachExit=True locks=True hasCycle=True
  shortestPathEdges=6 deadEnds=3 (25%) unreachable=0
  mainPath=0 -> 1 -> 2 -> 3 -> 4 -> 6 -> 7
  cycle=4 -> 5 -> 6 -> 4
  difficulty=0.00 0.14 0.29 0.43 0.57 0.86 1.00
  roomTypes=Boss:1 Combat:4 Elite:1 Exit:1 Rest:1 Shop:1 Start:1 Treasure:2`

const structureAnalysis = `指标                      计算                          本例值（12 房间示例）
------------------------  ----------------------------  ------------------------
最短通关边数              BFS 路径长度 - 1              6（走 4-6 捷径，跳过房间 5）
主路径房间占比            主路径房间数 / 总房间数        7 / 12 ≈ 58%
死路房间                  非 Start/Exit 且邻居数 <= 1    3（支路末端，占比 25%）
圈秩（独立环数）           E - V + 1（连通图）           12 - 12 + 1 = 1
环路径                     DFS 回边重建                  4 -> 5 -> 6 -> 4
难度曲线                  主路径上各房间 Difficulty      0.00 0.14 0.29 0.43 0.57 0.86 1.00`

const lockKeyCode = `using System;
using System.Collections.Generic;

public sealed class LockKeyResult
{
    public bool Solvable { get; init; }
    public List<int> Path { get; init; } = new();
    public string Reason { get; init; } = "";
}

public static class LockKeySolver
{
    // 状态 = (当前房间, 已持有的钥匙位图)；最多支持 64 把钥匙。
    public static LockKeyResult Solve(LevelGraph g, int startId, int exitId)
    {
        ulong startKeys = KeyMask(g.GetRoom(startId));
        var start = (room: startId, keys: startKeys);
        var visited = new HashSet<(int room, ulong keys)> { start };
        var cameFrom = new Dictionary<(int room, ulong keys), (int room, ulong keys)>();
        var queue = new Queue<(int room, ulong keys)>();
        queue.Enqueue(start);

        while (queue.Count > 0)
        {
            var state = queue.Dequeue();
            if (state.room == exitId)
                return new LockKeyResult { Solvable = true, Path = Reconstruct(cameFrom, start, state) };

            foreach (var edge in g.Outgoing(state.room))
            {
                if (edge.LockId >= 0 && (edge.LockId >= 64 || (state.keys & (1UL << edge.LockId)) == 0))
                    continue; // 没带对应钥匙，或钥匙编号超出 64 位上限

                int nextRoom = edge.To;
                ulong nextKeys = state.keys | KeyMask(g.GetRoom(nextRoom));
                var next = (room: nextRoom, keys: nextKeys);
                if (visited.Add(next)) { cameFrom[next] = state; queue.Enqueue(next); }
            }
        }
        return new LockKeyResult { Solvable = false, Reason = "钥匙与锁形成循环依赖，或出口被锁在不可达区域" };
    }

    private static ulong KeyMask(Room room)
        => room.KeyId >= 0 && room.KeyId < 64 ? 1UL << room.KeyId : 0UL;

    private static List<int> Reconstruct(
        Dictionary<(int room, ulong keys), (int room, ulong keys)> cameFrom,
        (int room, ulong keys) start, (int room, ulong keys) goal)
    {
        var path = new List<int>();
        for (var cur = goal; ; cur = cameFrom[cur])
        {
            path.Add(cur.room);
            if (cur == start) break;
        }
        path.Reverse();
        return path;
    }
}`

const lockKeyOutput = `地图：0(Start) -- 1(Combat) --[锁 0]-- 2(Treasure, 钥匙 0) -- 3(Exit)
拓扑上：起点正向 BFS 可达所有房间，canReachExit=True
带钥匙：状态 BFS 从 (0, 0b) 出发，走到 1 后面对锁 0，钥匙位图为空 → 无法前进

[LevelGraph] rooms=4 edges=3 seed=0x0000000000001234 version=validator-1.0.0
  valid=False reachable=True canReachExit=True locks=False hasCycle=False
  shortestPathEdges=3 deadEnds=0 (0%) unreachable=0
  mainPath=0 -> 1 -> 2 -> 3
  difficulty=0.00 0.30 0.50 1.00
  roomTypes=Combat:1 Exit:1 Start:1 Treasure:1
  ISSUE: 钥匙/锁不可解: 钥匙与锁形成循环依赖，或出口被锁在不可达区域`

const seedLogFormat = `[LevelGen] seed=0x593794995d9792b0 baseSeed=0x0000000001352576 attempts=1 version=levelgen-1.0.0 godot=4.4.stable.mono.official rooms=12 maxAttempts=20
说明：
  baseSeed     = 20260214 = 0x0000000001352576（策划/玩家输入）
  attemptSeed  = DeriveSeed(baseSeed, 0) = 0x593794995d9792b0（真正喂给 RNG）
  version      = 生成算法版本（改动 RNG 调用顺序 / 布局策略时递增）
  godot        = 引擎版本（内置 RNG 行为可能随版本变化）`

const reproCommands = `# 1) 用基础种子跑生成（Godot 无头模式示意）
Godot_v4.4-stable_mono_win64_console.exe --headless --path . -- --seed 0x1352576 --rooms 12
# 2) 复现日志里的具体尝试：把 attemptSeed 原样传回
Godot_v4.4-stable_mono_win64_console.exe --headless --path . -- --seed 0x593794995d9792b0 --rooms 12
# 3) 批量回归：两次运行结果 diff 无输出 = 可复现
Godot_v4.4-stable_mono_win64_console.exe --headless --path . -- --seeds 1..100 --rooms 12 > run_a.txt
Godot_v4.4-stable_mono_win64_console.exe --headless --path . -- --seeds 1..100 --rooms 12 > run_b.txt
diff run_a.txt run_b.txt`

const metricNotes = `难度曲线（主路径 8 个房间，Difficulty = 主线进度）：
  房间:  S    C    C    C    C    C    C    B    E
  难度: 0.00 0.14 0.29 0.43 0.57 0.71 0.86 0.86 1.00
  判断：非递减；Boss 前安排 Rest 房，避免残血连战

难度骤降（软警告）：curve[i] < curve[i-1] - 0.15

房间类型分布（示例阈值）：Start/Exit/Boss 各 == 1（硬性）
  Combat 40%~55%，Treasure 10%~20%，Shop / Rest 各 <= 15%

通关路径长度：shortestPathEdges = 主路径边数，按目标时长（如 8~12 分钟）反推
  主线占比 < 50% 易迷路；> 80% 太线性、探索感不足`

const levelGeneratorCode = `using System;
using System.Collections.Generic;
using System.Linq;
using Godot;

public sealed class GenerationResult
{
    public bool Success { get; init; }
    public int Attempts { get; init; }
    public ulong BaseSeed { get; init; }
    public ulong Seed { get; init; }
    public string AlgorithmVersion { get; init; } = "";
    public string GodotVersion { get; init; } = "";
    public LevelGraph? Graph { get; init; }
    public ValidationReport? Report { get; init; }
}

public partial class LevelGenerator : Node
{
    public const string AlgorithmVersion = "levelgen-1.0.0";
    public const int MaxAttempts = 20;

    // 用 long 方便 Inspector 导出；内部统一转成 ulong 处理
    [Export] public long Seed { get; set; } = 20260214L;
    [Export] public int RoomCount { get; set; } = 12;

    public override void _Ready()
    {
        var result = Generate((ulong)Seed, RoomCount);
        if (result.Success && result.Report != null)
        {
            GD.Print(result.Report.ToText());
            GD.Print($"[LevelGen] success seed=0x{result.Seed:x16} baseSeed=0x{result.BaseSeed:x16} attempts={result.Attempts} version={result.AlgorithmVersion} godot={result.GodotVersion}");
        }
        else
        {
            GD.PushError($"[LevelGen] failed seed=0x{result.BaseSeed:x16} attempts={result.Attempts}");
            if (result.Report != null) GD.Print(result.Report.ToText());
        }
    }

    public GenerationResult Generate(ulong baseSeed, int roomCount)
    {
        ValidationReport? lastReport = null;
        for (int attempt = 0; attempt < MaxAttempts; attempt++)
        {
            ulong attemptSeed = DeriveSeed(baseSeed, attempt);
            var rng = new RandomNumberGenerator { Seed = attemptSeed };
            var graph = BuildGraph(rng, roomCount);
            int startId = graph.Rooms.First(r => r.Type == RoomType.Start).Id;
            int exitId = graph.Rooms.First(r => r.Type == RoomType.Exit).Id;
            var report = GraphValidator.Validate(graph, startId, exitId, attemptSeed);
            lastReport = report;

            if (report.IsValid)
            {
                return new GenerationResult
                {
                    Success = true, Attempts = attempt + 1,
                    BaseSeed = baseSeed, Seed = attemptSeed,
                    AlgorithmVersion = AlgorithmVersion,
                    GodotVersion = Engine.GetVersionInfo()["string"].AsString(),
                    Graph = graph, Report = report,
                };
            }
            GD.Print($"[LevelGen] attempt {attempt + 1} rejected: {string.Join("; ", report.Issues)}");
        }

        return new GenerationResult
        {
            Success = false, Attempts = MaxAttempts,
            BaseSeed = baseSeed, Seed = DeriveSeed(baseSeed, MaxAttempts - 1),
            AlgorithmVersion = AlgorithmVersion, Report = lastReport,
        };
    }

    // 每次尝试用独立派生种子：失败重试不污染下一次的随机流。
    private static ulong DeriveSeed(ulong baseSeed, int attempt)
    {
        ulong z = unchecked(baseSeed + 0x9E3779B97F4A7C15UL * (ulong)(attempt + 1));
        z = unchecked((z ^ (z >> 30)) * 0xBF58476D1CE4E5B9UL);
        z = unchecked((z ^ (z >> 27)) * 0x94D049BB133111EBUL);
        return z ^ (z >> 31);
    }

    private static LevelGraph BuildGraph(RandomNumberGenerator rng, int roomCount)
    {
        int total = Math.Max(8, roomCount);
        int mainCount = Math.Max(5, total * 2 / 3);
        int branchCount = total - mainCount;
        var graph = new LevelGraph();

        // 1) 主干：Start -> ... -> Exit，难度随进度线性上升
        for (int i = 0; i < mainCount; i++)
        {
            RoomType type = i == 0
                ? RoomType.Start
                : i == mainCount - 1
                    ? RoomType.Exit
                    : PickMainRoomType(rng, i, mainCount);

            string label = i == 0 ? "入口" : i == mainCount - 1 ? "出口" : $"走廊-{i}";
            float difficulty = (float)i / (mainCount - 1);
            graph.AddRoom(type, label, difficulty);
        }
        for (int i = 0; i < mainCount - 1; i++)
            graph.AddEdge(i, i + 1);

        // 2) 分支：新房间永远挂在已有房间上，因此不会破坏连通性
        var branchAnchor = new Dictionary<int, int>();
        var branchIds = new List<int>();
        for (int b = 0; b < branchCount; b++)
        {
            bool chain = b > 0 && rng.Randf() < 0.35f;
            int anchor = chain
                ? branchIds[rng.RandiRange(0, branchIds.Count - 1)]
                : rng.RandiRange(1, mainCount - 2);

            var anchorRoom = graph.GetRoom(anchor);
            RoomType type = PickBranchRoomType(rng);
            float difficulty = Math.Clamp(anchorRoom.Difficulty + 0.08f, 0f, 1f);
            var room = graph.AddRoom(type, $"支路-{b}", difficulty);
            graph.AddEdge(anchor, room.Id);
            branchAnchor[room.Id] = anchor;
            branchIds.Add(room.Id);
        }

        // 3) 钥匙与锁：锁放在主干前段，钥匙优先藏在锁之前的分支里
        int lockFrom = Math.Clamp(1 + mainCount / 3, 1, mainCount - 3);
        int keyRoomId = 1;
        int candidate = branchIds.FirstOrDefault(id => branchAnchor[id] >= 1 && branchAnchor[id] <= lockFrom);
        if (candidate != 0) keyRoomId = candidate;
        graph.SetKey(keyRoomId, 0);
        graph.SetLock(lockFrom, lockFrom + 1, 0);

        // 4) 环路：锁后加一条捷径，制造「主干 + 环路」结构
        int loopA = lockFrom + 1;
        int loopB = mainCount - 2;
        if (loopB - loopA >= 2 && !graph.HasUndirectedEdge(loopA, loopB))
            graph.AddEdge(loopA, loopB);

        return graph;
    }

    private static RoomType PickMainRoomType(RandomNumberGenerator rng, int index, int mainCount)
    {
        if (index == mainCount - 2) return RoomType.Boss;
        double roll = rng.Randf();
        return roll < 0.55 ? RoomType.Combat : roll < 0.75 ? RoomType.Elite : roll < 0.88 ? RoomType.Shop : RoomType.Rest;
    }

    private static RoomType PickBranchRoomType(RandomNumberGenerator rng)
    {
        double roll = rng.Randf();
        return roll < 0.45 ? RoomType.Combat : roll < 0.75 ? RoomType.Treasure : roll < 0.90 ? RoomType.Shop : RoomType.Rest;
    }
}`

const generatorOutput = `[LevelGraph] rooms=12 edges=12 seed=0x593794995d9792b0 version=validator-1.0.0
  valid=True reachable=True canReachExit=True locks=True hasCycle=True
  shortestPathEdges=6 deadEnds=3 (25%) unreachable=0
  mainPath=0 -> 1 -> 2 -> 3 -> 4 -> 6 -> 7
  cycle=4 -> 5 -> 6 -> 4
  difficulty=0.00 0.14 0.29 0.43 0.57 0.86 1.00
  roomTypes=Boss:1 Combat:4 Elite:1 Exit:1 Rest:1 Shop:1 Start:1 Treasure:2
[LevelGen] success seed=0x593794995d9792b0 baseSeed=0x0000000001352576 attempts=1 version=levelgen-1.0.0 godot=4.4.stable.mono.official

# 说明：以上为输出结构示意；实际房间类型/死路数由种子与 Godot 内置 RNG 决定，
# 但同一台机器 + 同一 Godot 版本 + 同一 seed 必须得到完全一致的输出。`
</script>

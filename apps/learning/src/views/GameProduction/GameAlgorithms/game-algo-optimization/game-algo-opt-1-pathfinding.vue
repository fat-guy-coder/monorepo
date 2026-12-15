<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">寻路基础：BFS / Dijkstra / A*</h1>
          <p class="text-sm text-slate-500 mt-1">从网格图到启发式搜索：用二叉堆写一个能打的 A*，再和 Godot 内置寻路工具对齐</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 1/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 寻路的本质 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          寻路的本质：图、网格与代价
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          RPG 里点一下地面角色就自动绕过障碍，RTS 里一队士兵跨越整张地图，塔防敌人沿固定路线进攻——这些「怎么走」的问题，
          数学上都抽象成同一件事：<strong>在一张带权图里找一条从起点到终点总代价最小的路径</strong>。
          地形可以是一格一格的<strong>网格</strong>、若干个巡逻点组成的<strong>路点图</strong>，也可以是烘焙出来的三角形<strong>NavMesh</strong>；
          它们本质上都是「节点 + 边 + 边权」。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在网格上，节点就是格子，边就是相邻格之间的移动，边权就是「走这一步的代价」：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>四方向</strong>（上/下/左/右）：每步代价 1，路径只能横平竖直，适合回合制、格子感强的 2D 游戏。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>八方向</strong>（再加四个对角）：直走代价 1，斜走代价 √2 ≈ 1.414（实战常用 10 和 14，或用 float 1.41421356）。斜走要禁止穿墙角。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>地形代价</strong>：草地 1、泥地 3、火焰 8、墙 = 不可走（无穷大）。代价让「短」和「好走」可以权衡。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三种最经典的算法可以放在同一张地图上理解：BFS 只会数步数，Dijkstra 会累加代价，A* 则多了一个「离终点还有多远」的估算来少走弯路。
        </p>
        <div class="mb-4">
          <Code language="text" :code="searchOverview" title="🧭 三种算法速览" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">启发函数 h</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">公式（dx、dy 为目标与当前格的坐标差）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用移动</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">曼哈顿距离</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">|dx| + |dy|</td><td class="px-4 py-2 border border-slate-200">四方向</td><td class="px-4 py-2 border border-slate-200">简单；用在八方向会高估，导致路径非最优</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">欧几里得距离</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">sqrt(dx² + dy²)</td><td class="px-4 py-2 border border-slate-200">任意</td><td class="px-4 py-2 border border-slate-200">永远不高估但偏松，搜的节点更多</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">对角距离（Octile）</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">min × √2 + (max - min)</td><td class="px-4 py-2 border border-slate-200">八方向</td><td class="px-4 py-2 border border-slate-200">最紧、最常用；也是可采纳且一致的</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把地图想成一张前端依赖图：BFS 像从入口组件开始<strong>逐层</strong>找依赖，先找到的层数最少；
            Dijkstra 像给每条 <code class="bg-purple-100 px-1 rounded text-xs font-mono">import</code> 边标上打包体积权重，找总代价最小的加载路径；
            A* 的启发函数像 VS Code 的符号搜索按「与光标的距离」估算优先级——先试最有希望的候选，少翻无关文件。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            网格寻路在 Go 后端对应<strong>带权图最短路</strong>：Dijkstra 像服务网格里按延迟选路（OSPF 的最短路径也是同一套），
            A* 像给路由搜索加上目标方向的距离估计；优先队列就是 Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">container/heap</code>——
            只是 Go 要自己实现 <code class="bg-teal-100 px-1 rounded text-xs font-mono">heap.Interface</code>，C# 有现成的二叉堆模板。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            导航软件找路线：BFS 是「不管哪条路，只数经过几个路口」；Dijkstra 是「每段路按实际耗时加权，找总耗时最短」；
            A* 是「除了已经花掉的时间，还看一眼直线距离估算大概还要多久」，优先展开「看起来快到了」的路口。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>游戏里的寻路很少直接返回「相邻格序列」。实战通常分为三步：<strong>算路径 → 拉直/路径平滑 → 让单位沿路径移动</strong>。
            本篇专注第一步和性能；流场、JPS、D* Lite 等进阶手段放在下一节。</p>
        </aside>
      </section>

      <!-- 2. BFS -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          BFS：无权最短路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>广度优先搜索（BFS）</strong>从起点出发，先访问距离为 1 的所有邻居，再访问距离为 2 的……用<strong>队列</strong>保证这个顺序。
          每条边代价都为 1 时，一个节点<strong>第一次被访问时</strong>经过的步数就是最短步数，所以 BFS 是「无权图最短路」的标准解法。
          BFS 的时间复杂度是 O(V + E)，V 是节点数、E 是边数；网格上 E ≈ 4V，也就是线性于地图大小。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          实现要点：用一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dist</code> 数组记录距离并兼作访问标记，
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prev</code> 数组记录「我是从哪一格来的」，到达终点后沿 prev 反向回溯就得到路径。
          队列用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue&lt;T&gt;</code>，它基于环形数组，出队/入队均为 O(1)。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="bfsCode" title="GridBfs.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="bfsOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>什么时候用 BFS</strong>：所有格子代价相同（普通四方向网格）、只需要「最少步数」、或寻找连通区域/洪水填充/传播距离（流场的距离场就是多源 BFS/Dijkstra）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么不是 DFS</strong>：DFS 用栈，可能沿一条岔路走到黑，第一次到达终点不保证最短；BFS 的队列天然按层展开。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>BFS 的局限</strong>：它不知道终点在哪，会向四面八方均匀扩散——地图越大，搜过的格子越多。这正好引出 Dijkstra 和 A*。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>BFS 只有在<strong>边权相同</strong>时才保证最优。如果把泥地/对角移动也塞进 BFS，路径可能「步数最少但耗时更长」。
            另外，起始格或终点格本身是墙、或越界时请先检查，否则会出现 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IndexOutOfRangeException</code> 或永远找不到路径。</p>
        </aside>
      </section>

      <!-- 3. Dijkstra -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Dijkstra：带权最短路与优先队列
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当地图有不同代价（草地、泥地、对角移动 √2），BFS 的「先到先得」就不成立了，应该改成<strong>每次从候选集合里取出当前累计代价 g 最小的节点</strong>。
          这就是 <strong>Dijkstra 算法</strong>。它维护一个<strong>优先队列</strong>（最小堆）：
        </p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">起点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dist = 0</code> 入队；其余为无穷大。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">从堆中弹出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dist</code> 最小的节点 u；如果这个值是过期条目（比已记录的 dist 大），跳过。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">对 u 的每条出边 (u → v，权 w)，若 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dist[u] + w &lt; dist[v]</code>，更新 dist[v] 并把 v 压入堆。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">堆空时，dist 数组就是所有可达节点的最短代价；复杂度 O((V + E) log V)。</span> </li>
        </ol>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# / .NET 6+（包括 Godot 4 使用的 .NET 8）内置了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PriorityQueue&lt;TElement, TPriority&gt;</code>，
          底层就是二叉堆，日常写 Dijkstra 不必手搓。注意它<strong>不支持修改堆内元素的优先级</strong>，通用做法是「更新时直接再压入一条新条目，弹出时检查是否过期」。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="dijkstraCode" title="DijkstraDemo.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（从节点 0 到各点的最小代价）：</p>
        <div class="mb-4">
          <Code language="bash" :code="dijkstraOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意代码里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (d &gt; dist[u]) continue;</code>：因为堆里可能存在同一节点的旧条目，
          弹出时只要发现「堆里的 d 已经比当前最优 dist 大」就直接跳过。这个<strong>惰性删除</strong>技巧在 A* 和后面的流场里都会反复出现。
        </p>
      </section>

      <!-- 4. A* 原理 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          A*：f = g + h 与启发函数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Dijkstra 依然是「没有方向感」的：它只会按已经花掉的代价 g 向外扩散，目标在东北角，它也会把西南角搜一遍。
          <strong>A* 算法</strong>在优先级里多加了一项启发式估计 h（从当前节点到终点的预估代价）：
        </p>
        <div class="mb-4">
          <Code language="text" :code="astarFormula" title="🧮 核心公式" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>g(n)</strong>：从起点到 n 的<strong>实际</strong>累计代价（已知）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>h(n)</strong>：从 n 到终点的<strong>估计</strong>代价（启发函数，例如八方向网格用对角距离）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>f(n) = g(n) + h(n)</strong>：经过 n 到达终点的总代价估计；A* 每次从<strong>开集</strong>（待探索）中取出 f 最小的节点，放进<strong>闭集</strong>（已确定）。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两个关键性质决定 A* 是否可靠：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">性质</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">被破坏的后果</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">可采纳（admissible）</td><td class="px-4 py-2 border border-slate-200">h(n) 永不高估真实剩余代价，即 h(n) ≤ 真实值</td><td class="px-4 py-2 border border-slate-200">可能提前认为某条贵路最优，返回<strong>非最优路径</strong></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">一致 / 单调（consistent）</td><td class="px-4 py-2 border border-slate-200">h(n) ≤ w(n→m) + h(m)，即 f 沿任意边走不会变小</td><td class="px-4 py-2 border border-slate-200">节点出闭集后还需要重新打开（reopen），否则可能出错</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>对角距离（Octile）</strong>是八方向网格最常用的启发函数：横竖差先尽可能用斜步抵消，剩下的走直线。
          它恰好等于「没有任何障碍时八方向最短路径的代价」，因此可采纳且一致；用曼哈顿距离去配八方向则会高估（斜走一步真实代价 1.414，而曼哈顿记为 2）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：启发函数高估是 A* 头号陷阱。</strong><br/>
            例如给欧几里得距离乘 1.5、在八方向网格里用曼哈顿距离、或者把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">h</code> 当成「惩罚」随意放大——
            A* 会变得更快，但可能返回一条明显的绕路。更隐蔽的是：<strong>启发函数一定要配合移动规则</strong>，
            地图允许斜走就不要用曼哈顿；反过来，特地把 h 放大（weighted A*）是有意牺牲最优性换速度，必须明确知道自己在做什么。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Dijkstra 像「从家出发，只看实际已走的公里数」的导航；A* 像同时看「已走公里 + 直线到目的地的距离」——
            在十字路口会优先选更靠近目的地的方向，但前提是「直线距离」不能撒谎说目的地比实际更近（高估会把它带沟里）。
          </p>
        </aside>
      </section>

      <!-- 5. A* 完整实现 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          A* 完整实现：二叉堆 + 八方向 + 路径回溯
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这份 C# 实现自带一个<strong>数组版最小二叉堆</strong>（Push/Pop 都是 O(log n)），
          支持八方向带代价寻路：直走代价 1，斜走代价 √2；斜走前检查两个正交邻格，避免贴墙穿角。
          开闭集用一维数组 + 扁平索引 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id = y * width + x</code>，
          避免 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashSet</code> 和字典的额外开销。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程：起点 g = 0 入堆 → 弹出 f 最小的节点 → 若已进闭集则跳过（惰性删除）→ 标记闭集、到达终点则停 →
          遍历八个邻居，计算 ng = g + 步长，若更优则更新 g、cameFrom 并压堆 → 最后从终点沿 cameFrom 回溯并反转。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="astarCode" title="GridAStar.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">编译运行并查看输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="astarRun" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="astarOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>堆里的重复条目</strong>：节点被更优路径更新时会再压一次堆；弹出时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">closed[cur]</code> 跳过旧条目，这是最省事也最不容易错的写法（类似 Dijkstra 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">d &gt; dist[u]</code>）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么闭集在弹出时标记</strong>：如果一发现邻居就标记为已访问，可能先通过一条贵路到达它，之后更便宜的路径就被拦住了。只有 f 最小的节点被弹出时才真正确定。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>对角距离与代价匹配</strong>：本示例直走 1、斜走 √2，启发函数也用同一套比例；若项目用整数 10/14，启发函数也要同步成 10/14，否则会破坏可采纳性。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写网格 A* 时固定使用「平铺一维数组 + 二叉堆 + 惰性删除」三件套；
            邻居方向表存成 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">static readonly</code>；每格存储的 comeFrom 用 int 下标而不是对象引用。
            这样一次寻路几乎没有托管堆分配，GC 友好，也方便后续做帧预算分摊。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这份 A* 很像前端的 <strong>A* 拼图 / 最短路径可视化</strong>：开集像待处理的任务队列，闭集像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">visited</code> 集合，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">cameFrom</code> 就像每个节点的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">parent</code> 指针；
            最后沿 parent 回溯到起点，和 Vue 组件链向上 <code class="bg-purple-100 px-1 rounded text-xs font-mono">$parent</code> 找根节点是同一个套路。
          </p>
        </aside>
      </section>

      <!-- 6. 地图表示 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          地图表示：网格 vs 路点图 vs NavMesh
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「图」不一定是一格一格的。选哪种表示，决定了寻路精度、内存和烘焙成本：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表示方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点 / 边</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点 / 适用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">网格</td><td class="px-4 py-2 border border-slate-200">每个格子 = 节点，相邻 = 边</td><td class="px-4 py-2 border border-slate-200">实现简单、动态改地形容易、天然支持 AStarGrid2D</td><td class="px-4 py-2 border border-slate-200">大地图节点多；路径有锯齿需平滑。适合 2D / 策略 / 塔防 / 网格 RPG</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">路点图</td><td class="px-4 py-2 border border-slate-200">手工或自动放置的关键点（Waypoint），点间连边</td><td class="px-4 py-2 border border-slate-200">节点极少、搜索飞快、路径自然连接关键路口</td><td class="px-4 py-2 border border-slate-200">制作成本高，不可走区域大时容易漏点；适合固定关卡、小规模</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">NavMesh</td><td class="px-4 py-2 border border-slate-200">可走区域烘焙成多边形/三角形网格</td><td class="px-4 py-2 border border-slate-200">支持任意多边形地形、路径精确、内置路径平滑与寻路代理</td><td class="px-4 py-2 border border-slate-200">需要烘焙、动态障碍处理更复杂；适合 3D / 复杂 2D 场景</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>选型经验</strong>：2D 俯视角、地形规则或需要频繁改格子，用<strong>网格</strong>；关卡固定、节点不多且希望精确控制拐点，用<strong>路点图</strong>；
          复杂地形、角色能贴着任意形状障碍走，用 <strong>NavMesh</strong>。很多游戏会混用：大地图用 NavMesh 或路点，局部战斗/战术站位用网格。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这三种地图表示很像后端的图数据建模：<strong>网格</strong>像稠密矩阵（存储直观、遍历快但占空间），<strong>路点图</strong>像邻接表（稀疏、只存关键点）,
            <strong>NavMesh</strong>像按业务区域切分的图（多边形 = 区域，区域间有连通边）。
            服务调用关系、依赖图做最短路/可达性分析时，同样先考虑「图稠不稠、要不要动态改边」再选算法。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>网格地图的「对角线穿墙」是很常见的视觉 bug：角色从两堵墙的夹角斜着穿过去。
            要么用<strong>对角移动需两个正交邻格都可走</strong>的规则（本文做法），要么给墙角加碰撞体/把对角代价调高。
            另外，地图更新（如建筑被摧毁）后别忘了重建对应的寻路数据；用 NavMesh 时动态障碍通常要配合 <code class="bg-amber-100 px-1 rounded text-xs font-mono">NavigationObstacle2D/3D</code> 或运行时重新烘焙。</p>
        </aside>
      </section>

      <!-- 7. Godot 内置寻路 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Godot 内置寻路：AStar2D / AStarGrid2D / NavigationServer
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 4 已经提供了高层寻路工具，不用每次都手写 A*。先搞清楚各自的职责：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类 / 单例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AStar2D / AStar3D</td><td class="px-4 py-2 border border-slate-200">任意点图的 A*（路点图）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddPoint(id, pos)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">ConnectPoints(a, b)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">SetPointWeight</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">GetPointPath(from, to)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AStarGrid2D</td><td class="px-4 py-2 border border-slate-200">规则网格的 A*</td><td class="px-4 py-2 border border-slate-200">设置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Region</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">CellSize</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">DiagonalMode</code> 后调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Update()</code>；用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetPointSolid</code> 标墙、<code class="bg-slate-100 px-1 rounded text-xs font-mono">SetPointWeight</code> 设地形代价、<code class="bg-slate-100 px-1 rounded text-xs font-mono">GetPointPath</code> 取路径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">NavigationServer2D/3D</td><td class="px-4 py-2 border border-slate-200">NavMesh 导航（烘焙 + 路径 + 避让）</td><td class="px-4 py-2 border border-slate-200">配合 <code class="bg-slate-100 px-1 rounded text-xs font-mono">NavigationRegion2D</code> 烘焙区域、<code class="bg-slate-100 px-1 rounded text-xs font-mono">NavigationAgent2D</code> 做单位移动，支持路径优化与局部避让</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>与手写 A* 的关系</strong>：内置节点底层也是 A*，只是把堆、开闭集、路径回溯都封装好了；优点是省代码、经过引擎优化、接入 NavigationServer 后还能享受避让和动态区域更新。
          手写实现的理由通常只有三类：<strong>需要引擎没暴露的定制</strong>（如特殊代价模型、JPS、流场、层级路径）、<strong>需要极致的确定性/可控内存</strong>（回放、帧预算硬约束），
          或<strong>学习/调试算法</strong>。能用内置时优先用内置。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotAStarCode" title="GridPathDemo.cs（挂在 Node2D 上）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">Build 后运行，Output 面板输出（路径点坐标已带 Offset 偏移）：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotAStarOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>DiagonalMode</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Never</code>（仅四方向）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Always</code>（允许斜穿）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnlyIfNoObstacles</code>（不切墙角，最接近本文手写实现）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>GetPointPath vs GetIdPath</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetPointPath</code> 返回世界/本地坐标序列，适合直接移动或画线；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetIdPath</code> 返回格子 ID 序列，适合逻辑处理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>NavMesh 入口</strong>：在场景放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationRegion2D</code> 并烘焙 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationPolygon</code>，角色挂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationAgent2D</code>，设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TargetPosition</code> 后沿 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNextPathPosition()</code> 移动。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：AStarGrid2D 的使用顺序坑。</strong><br/>
            先设置 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Region</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">CellSize</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Offset</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">DiagonalMode</code>，<strong>然后必须调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Update()</code></strong>，
            否则内部网格还没建好，后续 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetPointSolid</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetPointPath</code> 可能报错或结果为空。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Region</code> 是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Rect2I(0, 0, 宽, 高)</code>，格子 id 范围是 0..宽-1、0..高-1，越界会直接报错。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>C# 中用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">new AStarGrid2D()</code> 创建即可，不必作为节点加入场景树；
            路径返回的坐标是<b>本地坐标</b>，如果你的网格原点不在 (0, 0)，用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Offset</code> 或自己加偏移。
            小型演示可以直接在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Draw()</code> 里把路径画出来，调试非常直观。</p>
        </aside>
      </section>

      <!-- 8. 性能优化 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          性能优化：二叉堆、零分配与按帧分摊
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一张 128 × 128 的网格有 16384 个格子，一次最坏情况寻路要处理上万个节点。如果每秒几十个单位同时请求路径，
          算法本身再快也会被 GC 和排序拖垮。实战优化按收益排序如下：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>优先队列必须是堆</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List.Sort()</code> 每次弹出前排序是 O(n log n)，n 次弹出合计 O(n² log n)；二叉堆 Push/Pop 各 O(log n)，整体 O((V + E) log V)。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>热路径禁止 LINQ 与重复分配</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Where</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OrderBy</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Select</code> 每次都会分配枚举器和闭包；每次寻路 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new bool[]</code> 也会制造垃圾。把 g 数组、closed 数组、堆数组作为成员<strong>复用</strong>，用递增的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">visitStamp</code>（时间戳）代替每次清零。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>数据结构选紧凑类型</strong>：格子下标用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code>，代价用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float</code> 或整数 10/14；避免 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;Vector2, Node&gt;</code> 这类带哈希和对象的表示。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>缓存与失效</strong>：同一单位在一段时间内目的地不变就复用路径；只在目标移动超过阈值、或路径被新障碍挡住时重算；大量单位去同一目标时改用下一节的<strong>流场</strong>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>按帧分摊</strong>：请求丢进队列，每帧只处理固定预算（如 2 毫秒或 500 次节点扩展），没算完的下一帧继续。玩家单位优先，远处 NPC 可以延后或降频。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="frameBudget" title="⏱️ 按帧分摊的调度思路" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          再退一步：如果地图格数不大、单位不多，先别过早优化。先用 Profiler 确认路径搜索确实占了大头（Godot 的 Debugger → Profiler 可以看脚本耗时），
          再针对性地做堆实现、复用缓冲和帧预算。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把寻路器写成一个<strong>有状态对象</strong>：构造时按地图尺寸分配好数组和堆，<code class="bg-emerald-100 px-1 rounded text-xs font-mono">FindPath</code> 只读写内部缓冲并返回结果。
            同时提供 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">MapChanged(x, y)</code> 之类的增量更新入口；只有在确实需要的时候才全量重建。对路点图/网格规模做个上限断言，防止误把 1000 × 1000 当成局部网格。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            按帧分摊很像浏览器里的<strong>时间切片（time slicing）</strong>：把一次大计算拆成小块，每帧只做一部分，避免掉帧；
            复用数组像复用对象池/缓存 DOM 节点，减少 GC；惰性删除堆条目像 React 的事件队列里标记过期更新、真正处理时再检查版本号。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">下面这些问题几乎每个手写寻路的开发者都会踩一次，按出现频率排序：</p>

        <ol class="space-y-4 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <div class="text-slate-600"><strong>启发函数高估。</strong> 八方向网格用了曼哈顿距离（斜步真实 1.414，曼哈顿记 2），或为了加速给 h 乘了大于 1 的系数却不接受次优路径。表现：路径明显绕远，且节点数异常少。<br/><span class="text-slate-500">修复：启发函数与移动规则、边权比例严格匹配；八方向用 Octile 距离；若用 weighted A* 就明确标注为近似解。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <div class="text-slate-600"><strong>闭集处理错误。</strong> 常见两种：一是「一入开集/发现邻居就标 visited」，结果先到的贵路径挡住后来更便宜的路径；二是启发函数不一致时节点进闭集后不再允许重新打开（reopen），错失更优解。表现：偶发非最优路径，换个地图顺序就出问题。<br/><span class="text-slate-500">修复：只在节点「出堆」时标记 closed；使用一致启发函数；若必须用不一致 h，则允许更优 g 到来时重开节点。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <div class="text-slate-600"><strong>对角穿墙。</strong> 允许斜走但只检查目标格是否可走，角色就会从两个墙角的缝隙斜穿过去，甚至穿过只占半格的障碍。表现：视频里角色卡进墙里或穿过栅栏。<br/><span class="text-slate-500">修复：对角移动要求两个正交邻格都可走；或把对角移动代价调高/使用 NavMesh 精确碰撞。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <div class="text-slate-600"><strong>优先队列用 List.Sort 每次排序。</strong> 每次取最小值都 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">list.Sort()</code> 然后删第一个：单次 O(n log n)，整趟 O(n² log n)；1000 个节点就可能吃掉数毫秒，几百个单位每帧请求直接卡死。表现：单位一多帧率暴跌、Profiler 里 Linq/Sort 占大头。<br/><span class="text-slate-500">修复：二叉堆（手写 MinHeap 或 .NET 的 PriorityQueue）；避免在热循环里使用 LINQ 排序。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <div class="text-slate-600"><strong>不可走格未处理。</strong> 起点/终点是墙、坐标越界、地图边缘邻居越界、目标完全被围住没有路——不检查会导致数组越界崩溃、无限循环或返回空路径后调用方 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NullReferenceException</code>。表现：玩家点一下墙里，游戏报错或单位原地抽搐。<br/><span class="text-slate-500">修复：入口统一校验边界与可走性；找不到路径返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code> 或空列表并明确约定；调用方在移动前检查路径有效性，目标不可走时找最近的可走格。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span>
            <div class="text-slate-600"><strong>堆中重复条目没过滤。</strong> 用惰性删除时，弹出旧条目若不检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">closed[cur]</code>，会把已经确定的最优节点再展开一次，轻则多余计算，重则把路径又改坏。<br/><span class="text-slate-500">修复：弹出后先检查闭集/过期值；理解「堆里允许重复，处理时过滤」这一惯用法。</span></div>
          </li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：排错顺序建议。</strong>
            先用一张很小的地图（5×5）验证最优性，逐步加墙/对角/权重；打印每次弹出的 f 值，检查是否出现「f 比之前小」——如果出现且使用了不一致启发函数，就是闭集/重开的问题；
            如果路径在墙边斜穿，先查对角规则；如果只有大图才慢，查排序与分配而不是查正确性。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这些坑在 Go 后端同样存在：用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sort.Slice</code> 每次重排做优先队列，相当于把堆退化成 O(n log n) 每次弹出；
            热路径里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">append</code> 新切片不复用会放大 GC；<code class="bg-teal-100 px-1 rounded text-xs font-mono">container/heap</code> 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Pop</code> 记得更新堆中元素并调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">heap.Fix</code>（或像这里用惰性重复条目）。
            幂等与边界检查（空队列、不可达、过期条目）也是同一个思路。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>寻路 = 带权图最短路</strong>：网格/路点图/NavMesh 只是图的不同表示；节点是格子或路点，边权是移动代价。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>BFS</strong>：无权、队列、O(V+E)，按层扩散保证最少步数；<strong>Dijkstra</strong>：带权、最小堆、按 g 出堆，O((V+E) log V)。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>A*</strong>：优先级 f = g + h，h 要可采纳且最好一致；八方向用 Octile 距离；开闭集 + 二叉堆 + 惰性删除 + cameFrom 回溯是可复用的模板。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 内置</strong>：网格用 AStarGrid2D（记得 Update、DiagonalMode、SetPointWeight），路点用 AStar2D，复杂地形用 NavigationServer + NavigationAgent；能用内置就少手写。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>性能</strong>：堆代替排序、避免 LINQ 与逐次分配、复用数组与时间戳、按帧预算分摊、缓存路径；单位特别多时下一节的流场才是正解。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>常见错误</strong>：h 高估、闭集时机、对角穿墙、List.Sort 做优先队列、不可走格未检查、堆中旧条目未过滤。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          单个单位找路，A* 已经够用；但当 200 个士兵同时追同一个玩家，或者地图频繁变化、需要动态重规划时，逐个跑 A* 就不划算了。
          下一节进入流场、JPS 与 D* Lite——它们分别解决「多单位共享」「压缩对称路径」「动态变化」三类问题。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-rng-8-fairness'" text="← 上一节：公平性与防刷" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-2-flowfield'" text="下一节：流场与进阶寻路 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "寻路的本质" },
  { id: "sec-2", name: "BFS：无权最短路" },
  { id: "sec-3", name: "Dijkstra 与优先队列" },
  { id: "sec-4", name: "A* 与启发函数" },
  { id: "sec-5", name: "A* 完整实现" },
  { id: "sec-6", name: "地图表示对比" },
  { id: "sec-7", name: "Godot 内置寻路" },
  { id: "sec-8", name: "性能优化" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const searchOverview = `BFS       : 无权图，按步数层层扩散            时间 O(V + E)
Dijkstra  : 带权图，按已花代价 g 最小出堆      时间 O((V + E) log V)
A*        : 带权图 + 启发 h，按 f = g + h 出堆  时间 O((V + E) log V)（最坏），通常远小于 Dijkstra

网格移动与代价：
  四方向：上 / 下 / 左 / 右              直走代价 1
  八方向：再加四个对角                    直走 1，斜走 sqrt(2) ≈ 1.414

选型直觉：
  每格代价相同、只要最少步数  ->  BFS
  边权不同、没有目标方向感    ->  Dijkstra
  知道目标位置、想少搜节点    ->  A*`

const astarFormula = `g(n)  : 起点 -> n 的实际代价（已知、逐步累加）
h(n)  : n -> 终点的预估代价（启发函数，例如八方向用 Octile 距离）
f(n)  = g(n) + h(n)

优先级：每次从开集取出 f 最小的节点，弹出后放进闭集
终止条件：弹出的节点就是终点（此时 g 为最优），然后沿 cameFrom 回溯

可采纳：h(n) <= 真实剩余代价    -> 保证找到最优路径
一致  ：h(n) <= w(n,m) + h(m)   -> f 沿边不下降，闭集无需重开`

const bfsCode = `using System;
using System.Collections.Generic;

public static class GridBfs
{
    // 1 = 可走，0 = 墙（第一维是 x，第二维是 y）
    private static readonly int[,] Map =
    {
        { 1, 1, 1, 1, 0, 1 },
        { 0, 0, 1, 0, 0, 1 },
        { 1, 1, 1, 1, 1, 1 },
        { 1, 0, 0, 0, 1, 0 },
        { 1, 1, 1, 1, 1, 1 },
    };

    private static readonly int[] Dx = { 1, -1, 0, 0 };
    private static readonly int[] Dy = { 0, 0, 1, -1 };

    public static List<(int x, int y)> FindPath(
        int[,] map, (int x, int y) start, (int x, int y) goal)
    {
        int w = map.GetLength(0), h = map.GetLength(1);
        if (!Walkable(start) || !Walkable(goal)) return null;

        var dist = new int[w, h];
        var prev = new (int x, int y)[w, h];
        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                dist[x, y] = -1;               // -1 表示还没访问
                prev[x, y] = (-1, -1);
            }
        }

        var queue = new Queue<(int x, int y)>();
        queue.Enqueue(start);
        dist[start.x, start.y] = 0;

        while (queue.Count > 0)
        {
            var cur = queue.Dequeue();
            if (cur == goal) break;

            for (int k = 0; k < 4; k++)
            {
                var next = (x: cur.x + Dx[k], y: cur.y + Dy[k]);
                if (!Walkable(next) || dist[next.x, next.y] != -1) continue;
                dist[next.x, next.y] = dist[cur.x, cur.y] + 1;
                prev[next.x, next.y] = cur;
                queue.Enqueue(next);
            }
        }

        if (dist[goal.x, goal.y] == -1) return null;

        var path = new List<(int x, int y)>();
        for (var cur = goal; cur != (-1, -1); cur = prev[cur.x, cur.y])
            path.Add(cur);
        path.Reverse();
        return path;

        bool Walkable((int x, int y) p) =>
            p.x >= 0 && p.y >= 0 && p.x < w && p.y < h && map[p.x, p.y] == 1;
    }

    public static void Main()
    {
        var path = FindPath(Map, (0, 0), (4, 5));
        if (path == null) { Console.WriteLine("无路可走"); return; }
        Console.WriteLine($"最短步数：{path.Count - 1}");
        Console.WriteLine("路径：" + string.Join(" -> ", path));
    }
}`

const bfsOutput = `最短步数：9
路径：(0, 0) -> (0, 1) -> (0, 2) -> (1, 2) -> (2, 2) -> (2, 3) -> (2, 4) -> (3, 4) -> (4, 4) -> (4, 5)`

const dijkstraCode = `using System;
using System.Collections.Generic;

public static class DijkstraDemo
{
    // 邻接表：Graph[u] = 若干条 (to, weight) 有向边
    private static readonly List<(int to, int weight)>[] Graph =
    {
        new() { (1, 4), (2, 1) },
        new() { (2, 2), (3, 5) },
        new() { (1, 1), (3, 8), (4, 10) },
        new() { (4, 2) },
        new() { },
    };

    public static int[] ShortestPaths(int source)
    {
        int n = Graph.Length;
        var dist = new int[n];
        Array.Fill(dist, int.MaxValue);
        dist[source] = 0;

        // .NET 6+ 内置的最小堆优先队列（Godot 4 的 .NET 8 可直接用）
        var pq = new PriorityQueue<int, int>();
        pq.Enqueue(source, 0);

        while (pq.TryDequeue(out int u, out int d))
        {
            if (d > dist[u]) continue;                  // 过期的旧条目，跳过

            foreach (var (v, w) in Graph[u])
            {
                int nd = d + w;
                if (nd < dist[v])
                {
                    dist[v] = nd;
                    pq.Enqueue(v, nd);                  // 惰性删除：直接压入新条目
                }
            }
        }
        return dist;
    }

    public static void Main()
    {
        int[] dist = ShortestPaths(0);
        for (int i = 0; i < dist.Length; i++)
            Console.WriteLine($"0 -> {i} : {dist[i]}");
    }
}`

const dijkstraOutput = `0 -> 0 : 0
0 -> 1 : 2
0 -> 2 : 1
0 -> 3 : 7
0 -> 4 : 9`

const astarCode = `using System;
using System.Collections.Generic;

// 通用最小二叉堆：数组实现，Push / Pop 均为 O(log n)
public sealed class MinHeap
{
    private int[] _items = new int[128];
    private float[] _keys = new float[128];
    private int _count;

    public int Count => _count;

    public void Push(int item, float key)
    {
        if (_count == _items.Length)
        {
            Array.Resize(ref _items, _count * 2);
            Array.Resize(ref _keys, _count * 2);
        }
        int i = _count++;
        while (i > 0)
        {
            int parent = (i - 1) >> 1;
            if (_keys[parent] <= key) break;
            _items[i] = _items[parent];
            _keys[i] = _keys[parent];
            i = parent;
        }
        _items[i] = item;
        _keys[i] = key;
    }

    public (int item, float key) Pop()
    {
        int topItem = _items[0];
        float topKey = _keys[0];
        _count--;
        if (_count > 0)
        {
            int lastItem = _items[_count];
            float lastKey = _keys[_count];
            int i = 0;
            while (true)
            {
                int left = i * 2 + 1;
                if (left >= _count) break;
                int right = left + 1;
                int child = right < _count && _keys[right] < _keys[left] ? right : left;
                if (_keys[child] >= lastKey) break;
                _items[i] = _items[child];
                _keys[i] = _keys[child];
                i = child;
            }
            _items[i] = lastItem;
            _keys[i] = lastKey;
        }
        return (topItem, topKey);
    }
}

public sealed class GridAStar
{
    // 前 4 个是四方向，后 4 个是对角方向
    private static readonly int[] Dx = { 1, -1, 0, 0, 1, 1, -1, -1 };
    private static readonly int[] Dy = { 0, 0, 1, -1, 1, -1, 1, -1 };
    private const float Straight = 1f;
    private const float Diagonal = 1.41421356f;

    private readonly int _w, _h;
    private readonly int[,] _map; // 1 = 可走，0 = 墙

    public GridAStar(int[,] map)
    {
        _map = map;
        _w = map.GetLength(0);
        _h = map.GetLength(1);
    }

    private bool Walkable(int x, int y) =>
        x >= 0 && y >= 0 && x < _w && y < _h && _map[x, y] == 1;

    // 八方向对角距离（Octile）：可采纳且一致
    private static float Octile(int ax, int ay, int bx, int by)
    {
        int dx = Math.Abs(ax - bx), dy = Math.Abs(ay - by);
        int min = Math.Min(dx, dy), max = Math.Max(dx, dy);
        return (max - min) * Straight + min * Diagonal;
    }

    private int Id(int x, int y) => y * _w + x;
    private int X(int id) => id % _w;
    private int Y(int id) => id / _w;

    public List<(int x, int y)> FindPath((int x, int y) start, (int x, int y) goal)
    {
        if (!Walkable(start.x, start.y) || !Walkable(goal.x, goal.y)) return null;

        int total = _w * _h;
        var g = new float[total];
        Array.Fill(g, float.PositiveInfinity);
        var cameFrom = new int[total];
        Array.Fill(cameFrom, -1);
        var closed = new bool[total];
        var open = new MinHeap();

        int startId = Id(start.x, start.y);
        int goalId = Id(goal.x, goal.y);
        g[startId] = 0f;
        open.Push(startId, Octile(start.x, start.y, goal.x, goal.y));

        while (open.Count > 0)
        {
            var (cur, _) = open.Pop();
            if (closed[cur]) continue;              // 堆里可能有重复旧条目
            closed[cur] = true;
            if (cur == goalId) break;

            int cx = X(cur), cy = Y(cur);
            for (int k = 0; k < 8; k++)
            {
                int nx = cx + Dx[k], ny = cy + Dy[k];
                if (!Walkable(nx, ny)) continue;

                bool isDiag = k >= 4;
                // 禁止穿墙切角：对角移动要求两个正交邻格都可走
                if (isDiag && (!Walkable(cx + Dx[k], cy) || !Walkable(cx, cy + Dy[k])))
                    continue;

                int nid = Id(nx, ny);
                if (closed[nid]) continue;

                float ng = g[cur] + (isDiag ? Diagonal : Straight);
                if (ng >= g[nid]) continue;

                g[nid] = ng;
                cameFrom[nid] = cur;
                float f = ng + Octile(nx, ny, goal.x, goal.y);
                open.Push(nid, f);                  // 惰性删除
            }
        }

        if (goalId != startId && cameFrom[goalId] == -1) return null;

        var path = new List<(int x, int y)>();
        for (int cur = goalId; cur != -1; cur = cameFrom[cur])
            path.Add((X(cur), Y(cur)));
        path.Reverse();
        return path;
    }
}

public static class Program
{
    public static void Main()
    {
        // 6 x 6 环形通道：外圈可走，内部全是墙
        int[,] map =
        {
            { 1, 1, 1, 1, 1, 1 },
            { 1, 0, 0, 0, 0, 1 },
            { 1, 0, 0, 0, 0, 1 },
            { 1, 0, 0, 0, 0, 1 },
            { 1, 0, 0, 0, 0, 1 },
            { 1, 1, 1, 1, 1, 1 },
        };
        var astar = new GridAStar(map);
        var path = astar.FindPath((0, 0), (5, 2));
        if (path == null) { Console.WriteLine("没有可行路径"); return; }
        Console.WriteLine($"路径步数：{path.Count - 1}");
        Console.WriteLine("路径：" + string.Join(" -> ", path));
    }
}`

const astarRun = `# 在项目根目录编译并运行（.NET 8）
dotnet run`

const astarOutput = `路径步数：7
路径：(0, 0) -> (1, 0) -> (2, 0) -> (3, 0) -> (4, 0) -> (5, 0) -> (5, 1) -> (5, 2)`

const godotAStarCode = `using Godot;
using System.Collections.Generic;

public partial class GridPathDemo : Node2D
{
    [Export] public int CellSize { get; set; } = 32;

    private readonly AStarGrid2D _astar = new();
    private Vector2[] _path = System.Array.Empty<Vector2>();

    public override void _Ready()
    {
        // 1. 先配置网格参数，再 Update() 建立内部数据
        _astar.Region = new Rect2I(0, 0, 12, 8);
        _astar.CellSize = new Vector2(CellSize, CellSize);
        _astar.Offset = new Vector2(CellSize * 0.5f, CellSize * 0.5f);
        _astar.DiagonalMode = AStarGrid2D.DiagonalModeEnum.OnlyIfNoObstacles;
        _astar.Update();

        // 2. 放置障碍：x = 6 的竖墙，y = 6、7 留缺口
        for (int y = 0; y <= 5; y++)
            _astar.SetPointSolid(new Vector2I(6, y));

        // 3. 给泥地加权：进入该格代价变为 4 倍
        _astar.SetPointWeight(new Vector2I(8, 4), 4.0f);

        var start = new Vector2I(1, 1);
        var goal = new Vector2I(10, 6);
        if (_astar.IsPointSolid(start) || _astar.IsPointSolid(goal))
        {
            GD.Print("起点或终点不可走");
            return;
        }

        _path = _astar.GetPointPath(start, goal);
        GD.Print($"AStarGrid2D 路径节点数：{_path.Length}");
        foreach (Vector2 p in _path)
            GD.Print($"  -> {p}");

        QueueRedraw();
    }

    public override void _Draw()
    {
        for (int i = 0; i + 1 < _path.Length; i++)
            DrawLine(_path[i], _path[i + 1], Colors.Cyan, 3f);
        foreach (Vector2 p in _path)
            DrawCircle(p, 5f, Colors.Yellow);
    }
}`

const godotAStarOutput = `AStarGrid2D 路径节点数：11
  -> (48, 48)
  -> (80, 80)
  -> ...`

const frameBudget = `请求队列：Queue<PathRequest>（优先级：玩家单位 > 近处敌人 > 远处 NPC）
每帧 _Process(delta)：
    float budgetMs = 2.0f;
    var sw = Stopwatch.StartNew();
    while (queue.Count > 0 && sw.Elapsed.TotalMilliseconds < budgetMs)
    {
        var req = queue.Dequeue();
        // 只推进部分扩展步骤（或一次完整但限制节点上限）
        if (req.Step(maxNodesThisTick))
            回调把路径返回给单位;
        else
            queue.Enqueue(req);   // 没算完，下一帧继续
    }

降频补充：
    远处 NPC 每 0.5s 才请求一次；目标移动 < 1 格不重算；路径缓存带 TTL`
</script>

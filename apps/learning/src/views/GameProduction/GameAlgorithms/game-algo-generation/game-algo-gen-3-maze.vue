<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">迷宫生成：DFS 回溯 / Prim / Kruskal</h1>
          <p class="text-sm text-slate-500 mt-1">在网格上「挖墙」造出一棵生成树：奇偶坐标技巧、三种经典算法、Recursive Division、后处理与 Godot C# 落地</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 3/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 网格迷宫模型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          网格迷宫模型：格、墙与奇偶坐标技巧
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          迷宫生成本质上是一个<strong>图论问题</strong>：把每个「可站立的格子」看成顶点，把相邻格子之间可打通的墙看成一条边。
          一个没有环、任意两点都存在唯一通路的<strong>完美迷宫（perfect maze）</strong>，恰好就是这张网格图的一棵<strong>生成树</strong>——
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">W × H</code> 个格，恰好打通 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">W × H - 1</code> 面墙。
          所以所有经典迷宫算法，都可以理解为「用不同顺序挑选哪些边进入生成树」。
        </p>

        <div class="mb-4">
          <Code language="text" :code="gridModelDiagram" title="🧭 单元格坐标系 vs 瓦片坐标系" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          最常用、也最不容易写错的表示法叫<strong>奇偶坐标技巧</strong>：逻辑上只关心 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CellW × CellH</code> 个单元格；
          但真正存成渲染/寻路用的网格时，尺寸扩成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(2 * CellW + 1) × (2 * CellH + 1)</code>，
          让<strong>奇数行奇数列是格子、其余都是墙</strong>。这样「一格 + 一面墙 + 相邻一格」在数组里天然占 3 个位置，打通两格只需要把中间那格改成可通行。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">公式 / 规则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">总瓦片尺寸</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">(2*CellW+1, 2*CellH+1)</td>
                <td class="px-4 py-2 border border-slate-200">最外圈永远是墙，省略边界判断的一部分麻烦</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单元格 → 瓦片</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">(2*cx+1, 2*cy+1)</td>
                <td class="px-4 py-2 border border-slate-200">x、y 都是奇数；x 向右、y 向下，与 Godot 2D 一致</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">两格之间的墙</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">(2*cx+1+dx, 2*cy+1+dy)</td>
                <td class="px-4 py-2 border border-slate-200">(dx, dy) 是朝向邻居的单位方向，本质上是两格瓦片坐标的中点</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">格子上的度数</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">4 方向上「打开的墙」数</td>
                <td class="px-4 py-2 border border-slate-200">度数为 1 = 死路（dead-end），度数为 2 = 走廊</td>
              </tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么不用「每格存 4 bit 墙壁」？</strong>两种模型都可以：位掩码模型内存小、适合无限迷宫；奇偶数组模型更直观，能直接当 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code> 的地图数据用，本文统一用奇偶数组模型。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>连通性验证</strong>：生成后从起点做一次 BFS/DFS，如果访问到的格子数等于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CellW * CellH</code>，说明没有孤岛；再多打通了墙就会产生环。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据结构选择</strong>：C# 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool[,]</code> 存「是否可通行」最省事，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code> = 地板、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code> = 墙；需要多瓦片材质时再升级成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int[,]</code> 存瓦片 id。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把网格迷宫想成一栋按<strong>棋盘格</strong>划好的办公楼：每个办公室（单元格）占据奇数坐标，办公室之间的隔断（墙）占偶数坐标。
            打掉两间办公室之间那堵隔断，就是在它俩之间开一扇门。「奇偶坐标技巧」只是提前给每堵隔断预留了位置，施工时不用临时挪墙。
          </p>
        </aside>
      </section>

      <!-- 2. 算法总览 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          四种经典算法总览：同一棵生成树，不同的「长法」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三种主流算法（DFS 回溯、随机 Prim、随机 Kruskal）都在这张网格图上构造生成树，区别只在<strong>「下一个打开的格子/边从哪选」</strong>。
          选法不同，长出来的迷宫「手感」差别很大——这是关卡设计里真正要挑的东西：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">算法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心数据结构</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">迷宫形态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">难度 / 适用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">DFS 回溯</td>
                <td class="px-4 py-2 border border-slate-200">栈（递归或显式）</td>
                <td class="px-4 py-2 border border-slate-200">长走廊多、分支少、蜿蜒</td>
                <td class="px-4 py-2 border border-slate-200">偏难、最像「迷宫」</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(W·H)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机 Prim</td>
                <td class="px-4 py-2 border border-slate-200">边界候选列表</td>
                <td class="px-4 py-2 border border-slate-200">枝杈多、短走廊、均匀</td>
                <td class="px-4 py-2 border border-slate-200">中等、适合探索型关卡</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(W·H)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机 Kruskal</td>
                <td class="px-4 py-2 border border-slate-200">并查集 + 洗牌边表</td>
                <td class="px-4 py-2 border border-slate-200">局部随机、多方向分叉</td>
                <td class="px-4 py-2 border border-slate-200">中等、实现最「对称」</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(E·α(V)) ≈ O(W·H)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Recursive Division</td>
                <td class="px-4 py-2 border border-slate-200">递归分割 + 开洞</td>
                <td class="px-4 py-2 border border-slate-200">大房间加规则墙、结构感强</td>
                <td class="px-4 py-2 border border-slate-200">易读、适合场景化地牢</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(W·H)</td>
              </tr>
            </tbody>
          </table>
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>初始化网格：全部是墙（或按算法要求全部开放），选一个起点单元格。</li>
          <li>维护一个「待扩展集合」：DFS 用当前路径栈、Prim 用边界候选、Kruskal 用全局洗牌边表。</li>
          <li>循环取候选，检查合法性（是否越界 / 是否已访问 / 两点是否已连通），打通中间的墙。</li>
          <li>直到所有单元格都被访问（或所有边处理完）。</li>
          <li>后处理：去死路、选起终点、验证连通性。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            DFS 回溯像 <strong>递归遍历组件树</strong>或浏览器历史栈：一条路走到底，走不通就 <code class="bg-purple-100 px-1 rounded text-xs font-mono">pop()</code> 回上一格再试，栈里存的就是「我来时的路」；
            随机 Prim 像<strong>BFS 水波纹扩散</strong>——从起点一圈圈向未访问的前沿推进，只是每次从前沿随机挑一个；
            Kruskal 像 <strong>Vite/Rollup 合并模块</strong>：把所有候选连接按随机顺序检查，只有能合并两个不同集群的连接才生效（并查集 ≈ 模块依赖环检测里的连通分量）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 里写迷宫生成，三种算法的骨架都对应熟悉的模式：DFS 的显式栈就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">stack = append(stack, v)</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">stack = stack[:len(stack)-1]</code>；
            Prim 的「取边界候选」可以用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">container/heap</code> 或这里更省事的<strong>切片 swap-remove 随机取</strong>；
            Kruskal 的并查集（DSU）在 Go 后端常用于<strong>合并连通分量</strong>（比如检测服务依赖图 / 网络拓扑里哪些节点已经连通），路径压缩 + 按大小合并后单次查询近似 O(1)。
            另外 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand.New(rand.NewSource(seed))</code> 对应 C# 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">new Random(seed)</code>，都不要用全局随机源。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想要同一个游戏里多种手感，不必写多套代码——把「下一步从哪个候选里选」抽成函数即可：
            选栈顶 = DFS，选随机边界 = Prim，选随机最小边 = Kruskal。很多 Roguelike 的迷宫都是「DFS 打底 + 随机打通额外墙形成环」的混合体。</p>
        </aside>
      </section>

      <!-- 3. DFS 回溯 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          示例 1：DFS 回溯（显式栈）——长走廊、偏难的迷宫
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          DFS 回溯（recursive backtracker）的思路：从起点出发，随机挑一个<strong>未访问的邻居</strong>，打通中间的墙走过去，把新格压栈；
          如果四周都访问过了（死路），就<strong>回溯</strong>——弹出栈顶回到上一个还有岔路没走的格子，继续尝试。
          因为它总是沿着一条路尽可能走远，生成的迷宫会有大量长走廊和长分支，玩家探索时容易「一条路走到黑」，难度偏高。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          实现上强烈建议用<strong>显式栈</strong>代替递归函数：一个 100×100 的迷宫有 10000 个格子，最坏情况下递归深度接近 10000，小栈线程或大一点的迷宫就可能触发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StackOverflowException</code>（.NET 里无法 catch，进程直接崩溃）。显式栈用堆上的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Stack&lt;(int, int)&gt;</code> 就完全没有这个问题。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mazeDfsCode" title="MazeDfsGenerator.cs（Godot C#，返回网格）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CellW = 8, CellH = 5, Seed = 2026</code> 生成后，打印成字符画大致长这样（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">█</code> 墙、空格地板、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">S</code> 起点、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">E</code> 终点）：
        </p>
        <div class="mb-4">
          <Code language="text" :code="mazeDfsOutput" title="📟 迷宫字符画（示意）" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>方向洗牌用 Fisher-Yates</strong>：每步把 4 个方向重排一遍，用<strong>局部</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">rng</code> 取随机数，而不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Randi()</code>，这样同一个种子在任何机器都能复现同一张迷宫。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>打通墙的坐标</strong>：当前格瓦片坐标是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(2*cx+1, 2*cy+1)</code>，朝方向 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(dx, dy)</code> 走一步，中间墙的坐标就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(2*cx+1+dx, 2*cy+1+dy)</code>；千万别写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2*(cx+dx)+1</code>，那是邻居格本身。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>访问标记</strong>：用单独的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool[CellW, CellH]</code> 判断「单元格是否进过栈」，不要拿瓦片网格里的可通行值判断（墙格没打通且邻居未访问时容易混淆）。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：递归版看着简洁，但迟早炸栈</strong><br/>
            教程里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Carve(cx, cy)</code> 递归写法在 20×20 以内没问题，一旦关卡编辑器允许用户拉大尺寸（比如 64×64 或 128×128），最坏路径长度是几万，<code class="bg-amber-100 px-1 rounded text-xs font-mono">StackOverflowException</code> 会直接终结进程且无法捕获。
            老老实实用显式栈，还能顺手暂停/分帧生成或做逐步动画。
          </p>
        </aside>
      </section>

      <!-- 4. Prim -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          示例 2：随机 Prim——枝杈多、分布均匀
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          随机 Prim 的视角是「<strong>已访问区域 vs 未访问区域</strong>」：从一个起点格开始，把它所有未访问的邻居（连同「它从哪个已访问格过来」）放进<strong>边界候选列表</strong> frontier。
          每轮从 frontier 里<strong>随机</strong>取出一个候选，如果它还没被访问，就打通它与来源格之间的墙并标记访问，再把它的未访问邻居加入 frontier。
          因为它总是从整条边界上随机挑一个点生长，迷宫像藤蔓一样四处冒芽，<strong>短分支多、空间利用均匀</strong>，不会出现 DFS 那种又长又绕的大走廊。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mazePrimCode" title="MazePrimGenerator.cs（Godot C#，返回网格）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">随机 Prim 与 DFS 的手感差异，可以用两张示意字符画对比：</p>
        <div class="mb-4">
          <Code language="text" :code="mazeShapeCompare" title="🧭 DFS vs Prim 形态对比（示意）" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把 frontier 当集合而不是队列</strong>：出队时随机取一个下标（拿到后和末尾交换再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveAt(Count - 1)</code>），是 O(1)；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List.RemoveAt(0)</code> 会退化成 O(n)。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重复候选是正常的</strong>：同一个未访问格可能被多个已访问邻居加入 frontier。出队时先检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">visited</code>，访问过就直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">continue</code>，不需要在入队时去重（代价是表会略长）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与「权威 Prim」的区别</strong>：真正的 Prim 最小生成树每次取权重最小的边；这里所有边权重相同，随机取就是「随机最小边」的一种等价实现，得到的仍是完美迷宫。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            随机 Prim 像 <strong>DOM 事件冒泡前的「广度优先渲染」</strong>或模拟疫情传播：已访问区是「感染区」，frontier 是紧贴感染区的一圈「边界人群」，
            每次从边界人群里随机抽一个人感染，再把他身边的邻居拉进边界。结果就是均匀地向四周扩散，而不是像 DFS 那样一条胡同钻到底。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把造迷宫想成<strong>修地铁</strong>：DFS 是一个工程师拿着图纸沿一条线往前挖，挖到断头再回头换方向——线路长、站间距大；
            Prim 是很多施工队同时在已开发区域的边缘随机选点开新站——站点分布均匀，换乘支线多。两者都能连成一张网，体验完全不同。
          </p>
        </aside>
      </section>

      <!-- 5. Kruskal -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          示例 3：随机 Kruskal + 并查集——随机合并出一棵树
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Kruskal 的思路最「全局」：先把网格里<strong>所有相邻格之间的边</strong>（横向 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(CellW-1)*CellH</code> 条 + 纵向 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CellW*(CellH-1)</code> 条）列出来，用随机数<strong>洗牌</strong>。
          然后按洗牌顺序逐条看：如果这条边连接的两个格<strong>还不在同一个连通分量</strong>里，就打通这面墙并把两个分量合并；否则跳过（否则会成环）。
          这正是并查集（Disjoint Set Union, DSU）最经典的用武之地。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mazeKruskalCode" title="MazeKruskalGenerator.cs（Godot C#，含并查集）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实现要点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">坑</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">边表编号</td>
                <td class="px-4 py-2 border border-slate-200">单元格 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(cx, cy)</code> → 下标 <code class="bg-slate-100 px-1 rounded text-xs font-mono">cy * CellW + cx</code></td>
                <td class="px-4 py-2 border border-slate-200">注意 x/y 不要乘反，否则并查集逻辑全错</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Find 路径压缩</td>
                <td class="px-4 py-2 border border-slate-200">沿 parent 一直向上找根，再把沿途节点的 parent 直接指向根</td>
                <td class="px-4 py-2 border border-slate-200">递归 Find 在按大小合并下深度 O(log n)，但迭代更稳</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Union 按大小合并</td>
                <td class="px-4 py-2 border border-slate-200">把小的树挂到大的树根上，记录 <code class="bg-slate-100 px-1 rounded text-xs font-mono">size[root]</code></td>
                <td class="px-4 py-2 border border-slate-200">不按大小合并、路径压缩退化时树会变长</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">洗牌而不是排序</td>
                <td class="px-4 py-2 border border-slate-200">用 Fisher-Yates 洗牌（O(E)）等价于「随机权重排序」</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">OrderBy(_ =&gt; rng.Next())</code> 既慢又可能出现不稳定序，直接手写洗牌</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么最后一定是一棵生成树？总共有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">N</code> 个格，初始有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">N</code> 个连通分量；
          每条被接受的边都把两个分量合并成一个，且不会成环；当处理完足够的边后所有格属于同一个分量，恰好接受 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">N - 1</code> 条边，连通且无环。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            并查集在 Go 后端里是「动态连通性」的经典结构：<code class="bg-teal-100 px-1 rounded text-xs font-mono">Find</code> 像查「这个节点属于哪个集群」，<code class="bg-teal-100 px-1 rounded text-xs font-mono">Union</code> 像把两个孤立节点合并进同一集群。
            比如做服务依赖检测、灰度分组合并、或者把网络拓扑里已经连通的机器合并，都是同一套 <code class="bg-teal-100 px-1 rounded text-xs font-mono">parent []int</code> + 合并逻辑；
            区别是 Go 的网络场景里图可能有几万上百万个节点，通常还会加并发保护或分片，而迷宫只在关卡加载时跑一次，单线程数组足够了。
          </p>
        </aside>

              </section>

      <!-- 6. Recursive Division 与后处理 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Recursive Division 与后处理：死路、起终点距离保证
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Recursive Division（递归分割）</strong>走相反的路线：先把整个内部区域<strong>全部打通</strong>，然后放一处横墙或竖墙把区域一分为二，并且<strong>在墙上只留一个洞</strong>保证两边仍然连通；
          接着对两个子区域递归做同样的事，直到区域小到无法再分。它生成的是「大空间 + 规则墙体」的迷宫，视觉上更像建筑地牢，墙线整齐，适合手绘风或房间派地牢的底图。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="recursiveDivisionCode" title="RecursiveDivision.cs（Godot C#，放入任意生成器类中）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          生成出完美迷宫只是第一步，实际关卡还需要<strong>调难度</strong>。两个最常用的后处理：
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">后处理 A：Dead-end 填充 / 编织（braiding）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          完美迷宫里死路（只开了一个方向的格子）很多，容易让玩家反复撞墙。做法是扫描所有单元格：统计它 4 个方向里通了几面墙；如果只剩 1 个开口（死路），以一定概率 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">braid</code> 随便打通一堵通往邻近格子的墙。
          这样会<strong>引入少量环</strong>，死路显著减少、可选路线更多，迷宫也更简单。注意：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">braid = 0</code> 是完美迷宫，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">braid = 1</code> 几乎填平所有死路（经典 Pac-Man 风格）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="braidCode" title="MazePostProcess.cs（去死路 + 起终点 BFS）" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">后处理 B：起点 / 终点距离保证</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          如果随手把起点放在左上角、终点放在右下角，有可能因为随机迷宫的绕路导致两点<strong>实际最短路很短</strong>（或特别长），关卡节奏失控。
          稳妥做法是：选定起点后做一次标准 <strong>BFS</strong> 求所有格到起点的最短路距离（在完美迷宫里边权为 1，BFS 就是最短路），
          在所有距离 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">&gt;= minDistance</code> 的格里随机挑一个作为终点，或者干脆取<strong>最远的格</strong>作为终点。
          BFS 顺便还能验证「所有单元格都可达」，一举两得。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把关卡生成拆成<strong>纯函数管线</strong>：
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Generate(seed)</code> → <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Braid(braid)</code> → <code class="bg-emerald-100 px-1 rounded text-xs font-mono">PickStartEnd(minDist)</code> → <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Validate()</code>。
            每一步只依赖上一步结果和种子，不碰场景树；这样既能单元测试，也能离线预生成、把种子存进存档，玩家每次读档都能复原同一张地图。
          </p>
        </aside>

                      </section>

      <!-- 7. Godot 渲染 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          在 Godot 中落地：_Draw 调试绘制与 TileMapLayer 渲染
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          生成器只返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool[,]</code>，渲染可以很简单：原型阶段用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D._Draw()</code> 直接画方块最快，
          正式关卡再换 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer.SetCell</code> 铺瓦片、接碰撞层和光照。下面这个脚本把生成、绘图、按键重随机串成一条可运行的最小流程：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mazeRenderCode" title="MazeView.cs（Godot C#，_Draw + TileMapLayer 提示）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坐标系</strong>：瓦片 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(x, y)</code> 的绘制矩形是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Rect2(x * TileSize, y * TileSize, TileSize, TileSize)</code>，与 TileMap 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector2I(x, y)</code> 一一对应，不用做任何偏移。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用 TileMapLayer 时</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">layer.SetCell(new Vector2I(x, y), 0, new Vector2I(floorSrcX, floorSrcY))</code>；墙格用墙的 atlas 坐标，或者不画（依赖背景色）。若墙格不画，记得清掉旧的 cell：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Layer.Clear()</code> 后再逐格 SetCell。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>_Draw 重绘时机</strong>：改了数据要调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueRedraw()</code>，否则画面还是上一帧的缓存；按键重新生成时记得 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Seed</code> 或换一个种子，避免每次都得到同一张图。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>碰撞与寻路</strong>：正式玩法不要把格子坐标再算一遍，直接把奇偶网格转成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AStarGrid2D</code>：墙格 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPointSolid</code>，寻路时传瓦片坐标即可。</span></li>
        </ul>

                <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">QueueRedraw()</code> ≈ React 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setState()</code> 后触发一次重新渲染；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Draw</code> 里遍历 <code class="bg-purple-100 px-1 rounded text-xs font-mono">bool[,]</code> 画 <code class="bg-purple-100 px-1 rounded text-xs font-mono">DrawRect</code>，就像用 Canvas 2D 按二维数组逐格 <code class="bg-purple-100 px-1 rounded text-xs font-mono">fillRect</code> 画像素画。
          </p>
        </aside>
      </section>

      <!-- 8. 性能与种子复现 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          性能、内存与种子复现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          迷宫生成是非常「便宜」的算法：100×100 的格子（201×201 瓦片）在任何一种算法下都只需要毫秒级时间，通常只在<strong>关卡加载时跑一次</strong>，
          真正需要关注的是：大体量（例如 512×512 的沙盒地图）时的内存、不要在主线程每帧重复生成、以及<strong>随机种子可控</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">算法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">时间</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">额外空间</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">备注</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">DFS 回溯</td>
                <td class="px-4 py-2 border border-slate-200">O(N)，N = CellW·CellH</td>
                <td class="px-4 py-2 border border-slate-200">visited[N] + 栈 ≤ N</td>
                <td class="px-4 py-2 border border-slate-200">每格只进栈一次；方向数组复用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机 Prim</td>
                <td class="px-4 py-2 border border-slate-200">O(N) 期望</td>
                <td class="px-4 py-2 border border-slate-200">frontier 最多 O(边数) ≈ 4N</td>
                <td class="px-4 py-2 border border-slate-200">重复候选导致列表略长，swap-remove O(1)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机 Kruskal</td>
                <td class="px-4 py-2 border border-slate-200">O(E) 洗牌 + O(E·α(N)) 合并</td>
                <td class="px-4 py-2 border border-slate-200">边表 E ≈ 2N 条 + parent/size</td>
                <td class="px-4 py-2 border border-slate-200">E ≈ 2N 的 struct 边表在大地图上仍很小</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Recursive Division</td>
                <td class="px-4 py-2 border border-slate-200">O(N)</td>
                <td class="px-4 py-2 border border-slate-200">递归深度 O(log N)</td>
                <td class="px-4 py-2 border border-slate-200">墙线规则，产生的走廊数量较少</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后处理 BFS</td>
                <td class="px-4 py-2 border border-slate-200">O(N)</td>
                <td class="px-4 py-2 border border-slate-200">距离表 dist[N] + 队列</td>
                <td class="px-4 py-2 border border-slate-200">顺带完成连通性校验</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">种子复现：同一 seed → 同一张迷宫</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          可复现的关键只有一条：<strong>把随机数生成器绑定到本地对象，而不是全局状态</strong>。
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new System.Random(seed)</code> 或 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 并显式赋 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Seed</code>，所有随机调用都从它取；
          别用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Randi()</code>（全局共享，前面任何别处调用一次都会改变后续序列）。
          大世界按区块生成时，用<strong>主种子 + 区块坐标</strong>确定性地派生区块种子：写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ScatterSeed(worldSeed, cx, cy)</code>，把三者用质数乘法和移位异或混合后截成非零正整数（同一三元组永远得到同一结果），再传给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new System.Random(seed)</code>。
          这样玩家存档只需要保存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WorldSeed</code> 和已探索区块列表，回到任意区块都能精确重建同一张迷宫。验证时连续生成两次并打印网格哈希（debug 构建的 Output 里对比 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed=2026 hash=8F3A21C9 wallsCarved=191</code> 是否一致）即可。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>生成入口只接收一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">int seed</code>，内部不读时间、不读全局随机、不读 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">OS.GetTicksMsec()</code>。
            想「每次刷新换一张」由调用方传新的 seed（并显示在 UI 上方便复现问题）；想「读档还原」就直接传存档里的 seed。
            .NET 的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">System.Random(seed)</code> 序列在多数实现中稳定，但如果需要跨 .NET 版本/平台严格一致（比如联机同种子），建议自己实现一个简单的 xorshift/PCG 或直接用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>。
          </p>
        </aside>

              </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>

        <div class="mb-4">
          <Code language="text" :code="mazeErrorChecklist" title="🧭 排查顺序（按出现频率）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：墙格/邻居坐标越界或算错</strong><br/>
            数组必须是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(2*CellW+1) × (2*CellH+1)</code>；写成了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">2*CellW × 2*CellH</code> 会在最后一格越界。
            打通墙壁时写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">2*(cx+dx)+1</code> 则是把邻居格当墙；记住奇数坐标是格、偶数坐标才是墙。
            在 C# 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bool[,]</code> 越界会抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IndexOutOfRangeException</code>，但若你用了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetLength</code> 或循环边界写错可能静默截断，最后表现为地图缺一块。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：递归 DFS 导致栈溢出</strong><br/>
            递归深度在 DFS 里等于路径长度，最坏接近 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CellW * CellH</code>。32×32 恰好还行，但 128×128 就可能崩。
            解决：改用显式 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Stack&lt;(int cx, int cy)&gt;</code>；或者把递归深度限制住、超出时用栈续跑。
            同理，递归的并查集 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Find</code> 建议改成迭代版本，虽然按大小合并后深度只有 O(log n)，但迭代更省心。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：随机源不可复现</strong><br/>
            生成器里直接调 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Randi()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">System.Random.Shared</code>，或者每次都 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Random()</code>（内部按时间播种）——结果就是同种子地图每次不同、联机两端地图不一致、玩家读档后地图变了。
            即使你调了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Seed(seed)</code>，只要期间项目里任何其他系统在生成前也调用了全局随机，序列就会被污染。用局部 RNG 是最稳的。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：生成后地图不连通（有孤岛 / 墙没打通）</strong><br/>
            典型原因：只把目标格设为可通行却忘了打开中间墙；Kruskal 边表坐标索引写错；Prim 在出队时没检查 <code class="bg-amber-100 px-1 rounded text-xs font-mono">visited</code> 导致重复处理打乱逻辑。
            排查方式：生成后跑一次 BFS，统计可到达的单元格数量；若不是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CellW * CellH</code> 就在编辑器里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.PushError</code> 报出来。
            另外，正常完美迷宫从起点到终点<strong>一定存在唯一通路</strong>，如果出现「起点终点被墙隔开」，基本就是连通性已经坏了。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：边界没封死 / 后处理破坏外墙</strong><br/>
            奇偶模型最外圈（<code class="bg-amber-100 px-1 rounded text-xs font-mono">x = 0</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">x = 2*CellW</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">y = 0</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">y = 2*CellH</code>）必须是墙。
            后处理编织时只允许打通<strong>两个单元格之间</strong>的墙，不要把外墙打通；递归分割时也别把外边界设成地板。
            如果后面要和寻路/AStarGrid2D 配合，边界有洞还会导致角色走出地图。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想快速定位算法 bug，用小尺寸（如 <code class="bg-blue-100 px-1 rounded text-xs font-mono">4×3</code>）配合字符画打印：
            墙用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">#</code>、地板用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.</code>，一眼就能看出哪条通道断了。确定逻辑正确后再放大尺寸测性能。
            调试时还可以把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">visited</code> 和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">frontier</code> 的数量打印出来，对照 <code class="bg-blue-100 px-1 rounded text-xs font-mono">CellW * CellH</code> 检查是否有漏格。</p>
        </aside>

              </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结：选算法就是选迷宫手感
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模型</strong>：奇偶坐标技巧把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CellW×CellH</code> 的格子扩成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(2W+1)×(2H+1)</code> 瓦片；格子坐标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(2cx+1, 2cy+1)</code>，墙坐标是两格中点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DFS 回溯</strong>：栈 + 随机方向洗牌，长走廊、偏难；用显式栈避免大规模迷宫栈溢出。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>随机 Prim</strong>：边界候选集合 + swap-remove 随机取，枝杈多、均匀；重复候选需要出队时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">visited</code> 判重。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>随机 Kruskal</strong>：全部边洗牌 + 并查集合并不同分量，结构对称；注意边表到墙坐标的换算。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Recursive Division</strong>：先全开再递归加墙开洞，规则墙线、建筑感强。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后处理</strong>：braiding 去死路加环调难度；BFS 保证起终点距离并顺带验证连通；地图渲染优先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AStarGrid2D</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>种子</strong>：生成器只认 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed</code> 参数 + 局部 RNG；大世界按区块坐标派生种子，存档只存主种子即可还原。</span></li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">经典高难度迷宫、路径长</td><td class="px-4 py-2 border border-slate-200">DFS 回溯（可把 braid 设为 0）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">探索型 Roguelike、分叉多</td><td class="px-4 py-2 border border-slate-200">随机 Prim 或 Kruskal</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">喜欢整齐墙线、可读性强</td><td class="px-4 py-2 border border-slate-200">Recursive Division</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">带环、多路径、竞速玩法</td><td class="px-4 py-2 border border-slate-200">任一算法 + braiding 后处理</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          下一节会把这套「生成树 + 连通性」的思路升级到<strong>房间 + 走廊</strong>的地牢生成：BSP 房间划分、房间图连接、门与楼梯的摆放。
          迷宫算法是地牢生成的骨架基础——现在把网格、栈、并查集和种子复现练熟，下一节会轻松很多。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-2-terrain'" text="← 上一节：程序化地形" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-4-dungeon'" text="下一节：地牢生成 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "网格迷宫模型" },
  { id: "sec-2", name: "算法总览" },
  { id: "sec-3", name: "示例1：DFS 回溯" },
  { id: "sec-4", name: "示例2：随机 Prim" },
  { id: "sec-5", name: "示例3：Kruskal" },
  { id: "sec-6", name: "Recursive Division 与后处理" },
  { id: "sec-7", name: "Godot 渲染" },
  { id: "sec-8", name: "性能与种子复现" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 网格模型示意图
const gridModelDiagram = `真实网格 (CellW=3, CellH=2) -> 瓦片网格 (7 x 5)
  # # # # # # #
  # . # . # . #     . = 单元格 (cx, cy) -> 瓦片 (2*cx+1, 2*cy+1)
  # # # # # # #     # = 墙；两格中点 (2*cx+1+dx, 2*cy+1+dy) 是待打通的墙
  # . # . # . #     例：格 (1,0) 向右走到 (2,0)，打通中间的 (4,1)
  # # # # # # #     6 个单元格的完美迷宫恰好打通 5 面墙 = 一棵生成树`

// DFS 生成器 C# 代码
const mazeDfsCode = `using Godot;
using System;
using System.Collections.Generic;

public partial class MazeDfsGenerator : Node2D
{
    [Export] public int CellW = 16;
    [Export] public int CellH = 12;
    [Export] public int Seed = 2026;

    // 返回 (2*CellW+1) x (2*CellH+1) 瓦片网格：true = 地板，false = 墙
    public bool[,] Generate()
    {
        bool[,] grid = new bool[CellW * 2 + 1, CellH * 2 + 1]; // 默认全是墙
        System.Random rng = new System.Random(Seed);
        bool[,] visited = new bool[CellW, CellH];
        var stack = new Stack<(int cx, int cy)>();            // 显式栈，避免递归爆栈

        grid[1, 1] = true;                                     // 起点格 (0,0)
        visited[0, 0] = true;
        stack.Push((0, 0));

        int[] dx = { 0, 1, 0, -1 };
        int[] dy = { -1, 0, 1, 0 };
        int[] dirs = new int[4];

        while (stack.Count > 0)
        {
            var (cx, cy) = stack.Peek();
            dirs[0] = 0; dirs[1] = 1; dirs[2] = 2; dirs[3] = 3;
            for (int i = 3; i > 0; i--)                        // Fisher-Yates 洗牌
            {
                int j = rng.Next(i + 1);
                (dirs[i], dirs[j]) = (dirs[j], dirs[i]);
            }

            bool moved = false;
            foreach (int d in dirs)
            {
                int nx = cx + dx[d], ny = cy + dy[d];
                if (nx < 0 || ny < 0 || nx >= CellW || ny >= CellH) continue;
                if (visited[nx, ny]) continue;

                // 打开当前格与邻居格之间的中点墙
                grid[2 * cx + 1 + dx[d], 2 * cy + 1 + dy[d]] = true;
                grid[2 * nx + 1, 2 * ny + 1] = true;
                visited[nx, ny] = true;
                stack.Push((nx, ny));
                moved = true;
                break;                                         // 深度优先：找到就走
            }
            if (!moved) stack.Pop();                           // 死路：回溯
        }
        return grid;
    }
}`

// DFS 输出示意
const mazeDfsOutput = `#################
#S#     #       #
# # ### # ##### #
#   # # # #   # #
##### # # # # # #
#     # #   # # #
# ####### ### # #
# #     #   # # #
# # ### ### # ###
#   #         #E#
#################`

// Prim 生成器 C# 代码
const mazePrimCode = `using Godot;
using System;
using System.Collections.Generic;

public partial class MazePrimGenerator : Node2D
{
    [Export] public int CellW = 16;
    [Export] public int CellH = 12;
    [Export] public int Seed = 2026;

    public bool[,] Generate()
    {
        bool[,] grid = new bool[CellW * 2 + 1, CellH * 2 + 1];
        System.Random rng = new System.Random(Seed);
        bool[,] visited = new bool[CellW, CellH];
        int[] dx = { 0, 1, 0, -1 };
        int[] dy = { -1, 0, 1, 0 };

        // 候选：(新格 cx,cy) + 来源已访问格 (px,py)
        var frontier = new List<(int cx, int cy, int px, int py)>();

        void AddFrontier(int cx, int cy)
        {
            for (int d = 0; d < 4; d++)
            {
                int nx = cx + dx[d], ny = cy + dy[d];
                if (nx < 0 || ny < 0 || nx >= CellW || ny >= CellH) continue;
                if (!visited[nx, ny]) frontier.Add((nx, ny, cx, cy));
            }
        }

        visited[0, 0] = true;
        grid[1, 1] = true;
        AddFrontier(0, 0);

        while (frontier.Count > 0)
        {
            int idx = rng.Next(frontier.Count);                 // O(1) 随机取候选
            var cand = frontier[idx];
            frontier[idx] = frontier[frontier.Count - 1];
            frontier.RemoveAt(frontier.Count - 1);

            if (visited[cand.cx, cand.cy]) continue;            // 重复候选，跳过

            visited[cand.cx, cand.cy] = true;
            grid[2 * cand.cx + 1, 2 * cand.cy + 1] = true;
            // 打通来源格与新格之间的中点墙
            grid[2 * cand.px + 1 + (cand.cx - cand.px),
                 2 * cand.py + 1 + (cand.cy - cand.py)] = true;
            AddFrontier(cand.cx, cand.cy);
        }
        return grid;
    }
}`

// 形态对比
const mazeShapeCompare = `DFS 回溯（长走廊、少分叉）      随机 Prim（多枝杈、短走廊）
###################           ###################
#S              # #           #S# #   #     #   #
# ############# # #           # # # # # ### # # #
# #           # # #           # #   #   #   # # #
# # ######### # # #           # ##### ### ### # #
# # #       # # # #           #     #   #     # #
# # # ##### # # # #           # ##### # ##### # #
# # # #   #   # # #           # #   # #     #   #
# # # # ### ### # #           # # ### ##### ### #
# # # #   #     # #           # #     #     #   #
# # # ##### ##### #           # ##### # ### # ###
# # #             #           #   #   # #   #   #
# # ###############           # # # ### # ### # #
#E                              #E                #
###################           ###################`

// Kruskal 生成器 C# 代码
const mazeKruskalCode = `using Godot;
using System;
using System.Collections.Generic;

public partial class MazeKruskalGenerator : Node2D
{
    [Export] public int CellW = 16;
    [Export] public int CellH = 12;
    [Export] public int Seed = 2026;

    private struct Edge { public int ax, ay, bx, by; }   // 连接两个相邻单元格
    private int[] _parent = Array.Empty<int>();
    private int[] _size = Array.Empty<int>();

    private int Find(int x)
    {
        int root = x;
        while (_parent[root] != root) root = _parent[root];
        while (_parent[x] != root)                    // 路径压缩（迭代版）
        {
            int next = _parent[x];
            _parent[x] = root;
            x = next;
        }
        return root;
    }

    private bool Union(int a, int b)
    {
        int ra = Find(a), rb = Find(b);
        if (ra == rb) return false;                   // 同一分量，连上会成环
        if (_size[ra] < _size[rb]) (ra, rb) = (rb, ra);
        _parent[rb] = ra;
        _size[ra] += _size[rb];
        return true;
    }

    public bool[,] Generate()
    {
        int numCells = CellW * CellH;
        bool[,] grid = new bool[CellW * 2 + 1, CellH * 2 + 1];
        System.Random rng = new System.Random(Seed);

        // 1. 枚举所有相邻单元格之间的边
        var edges = new List<Edge>();
        for (int y = 0; y < CellH; y++)
        for (int x = 0; x < CellW; x++)
        {
            if (x + 1 < CellW) edges.Add(new Edge { ax = x, ay = y, bx = x + 1, by = y });
            if (y + 1 < CellH) edges.Add(new Edge { ax = x, ay = y, bx = x, by = y + 1 });
        }
        // 2. Fisher-Yates 洗牌 = 给每条边随机权重
        for (int i = edges.Count - 1; i > 0; i--)
        {
            int j = rng.Next(i + 1);
            (edges[i], edges[j]) = (edges[j], edges[i]);
        }
        // 3. 初始化并查集 + 打开所有单元格
        _parent = new int[numCells];
        _size = new int[numCells];
        for (int i = 0; i < numCells; i++) { _parent[i] = i; _size[i] = 1; }
        for (int y = 0; y < CellH; y++)
        for (int x = 0; x < CellW; x++)
            grid[2 * x + 1, 2 * y + 1] = true;

        // 4. 按随机顺序合并不同分量，打通中点墙
        foreach (Edge e in edges)
        {
            int idA = e.ay * CellW + e.ax;
            int idB = e.by * CellW + e.bx;
            if (!Union(idA, idB)) continue;
            grid[2 * e.ax + 1 + (e.bx - e.ax), 2 * e.ay + 1 + (e.by - e.ay)] = true;
        }
        return grid;
    }
}`

// Recursive Division C# 代码
const recursiveDivisionCode = `using Godot;
using System;

public partial class MazeRecursiveDivision : Node2D
{
    [Export] public int CellW = 16;
    [Export] public int CellH = 12;
    [Export] public int Seed = 2026;

    public bool[,] Generate()
    {
        bool[,] grid = new bool[CellW * 2 + 1, CellH * 2 + 1];
        for (int y = 1; y < grid.GetLength(1) - 1; y++)       // 内部先全部打开
            for (int x = 1; x < grid.GetLength(0) - 1; x++)
                grid[x, y] = true;                           // 外圈保持 false = 墙
        Divide(grid, 0, 0, CellW - 1, CellH - 1, new System.Random(Seed));
        return grid;
    }

    // 单元格范围 [left..right] x [top..bottom]
    private void Divide(bool[,] g, int left, int top, int right, int bottom, System.Random rng)
    {
        int w = right - left + 1, h = bottom - top + 1;
        if (w < 2 && h < 2) return;

        bool horizontal = w < 2 ? true
                        : h < 2 ? false
                        : h > w ? true
                        : w > h ? false
                        : rng.Next(2) == 0;

        if (horizontal)
        {
            int k = top + rng.Next(h - 1);                   // 横墙在 k 与 k+1 行之间
            int wallY = 2 * k + 2;
            int gapX = 2 * (left + rng.Next(w)) + 1;         // 唯一洞的位置
            for (int x = 2 * left; x <= 2 * right + 2; x++) g[x, wallY] = false;
            g[gapX, wallY] = true;
            Divide(g, left, top, right, k, rng);
            Divide(g, left, k + 1, right, bottom, rng);
        }
        else
        {
            int k = left + rng.Next(w - 1);                  // 竖墙在 k 与 k+1 列之间
            int wallX = 2 * k + 2;
            int gapY = 2 * (top + rng.Next(h)) + 1;
            for (int y = 2 * top; y <= 2 * bottom + 2; y++) g[wallX, y] = false;
            g[wallX, gapY] = true;
            Divide(g, left, top, k, bottom, rng);
            Divide(g, k + 1, top, right, bottom, rng);
        }
    }
}`

// 后处理代码
const braidCode = `using Godot;
using System;
using System.Collections.Generic;

public partial class MazePostProcess : Node2D
{
    private static readonly int[] Dx = { 0, 1, 0, -1 };
    private static readonly int[] Dy = { -1, 0, 1, 0 };

    // 后处理 A：以概率 braid 打通死路，制造少量环
    // braid: 0 = 完美迷宫；0.3~0.6 = 更简单；1 = 尽量消除所有死路
    public void Braid(bool[,] grid, int cellW, int cellH, double braid, System.Random rng)
    {
        for (int cy = 0; cy < cellH; cy++)
        for (int cx = 0; cx < cellW; cx++)
        {
            int openCount = 0, closedCount = 0, chosenD = -1;
            for (int d = 0; d < 4; d++)
            {
                int nx = cx + Dx[d], ny = cy + Dy[d];
                if (nx < 0 || ny < 0 || nx >= cellW || ny >= cellH) continue;
                bool open = grid[2 * cx + 1 + Dx[d], 2 * cy + 1 + Dy[d]];
                if (open) openCount++;
                else
                {
                    closedCount++;
                    if (rng.Next(closedCount) == 0) chosenD = d;   // 蓄水池随机选一堵
                }
            }
            if (openCount == 1 && closedCount > 0 && rng.NextDouble() < braid)
                grid[2 * cx + 1 + Dx[chosenD], 2 * cy + 1 + Dy[chosenD]] = true;
        }
    }

    // 后处理 B：从起点 BFS，验证全图连通，并返回最远终点
    public bool PickStartEnd(bool[,] grid, int cellW, int cellH,
        int startCx, int startCy, int minDist, out int endCx, out int endCy)
    {
        int[,] dist = new int[cellW, cellH];
        for (int y = 0; y < cellH; y++)
            for (int x = 0; x < cellW; x++) dist[x, y] = -1;

        var queue = new Queue<(int x, int y)>();
        dist[startCx, startCy] = 0;
        queue.Enqueue((startCx, startCy));
        int bestDist = -1, reached = 0;
        endCx = startCx; endCy = startCy;

        while (queue.Count > 0)
        {
            var (x, y) = queue.Dequeue();
            reached++;
            if (dist[x, y] > bestDist) { bestDist = dist[x, y]; endCx = x; endCy = y; }
            for (int d = 0; d < 4; d++)
            {
                int nx = x + Dx[d], ny = y + Dy[d];
                if (nx < 0 || ny < 0 || nx >= cellW || ny >= cellH) continue;
                if (dist[nx, ny] != -1) continue;
                if (!grid[2 * x + 1 + Dx[d], 2 * y + 1 + Dy[d]]) continue;  // 有墙
                dist[nx, ny] = dist[x, y] + 1;
                queue.Enqueue((nx, ny));
            }
        }
        if (bestDist < minDist)
            GD.PushWarning($"Maze max distance {bestDist} < required {minDist}");
        return reached == cellW * cellH;          // true = 没有孤岛
    }
}`

// Godot 渲染代码
const mazeRenderCode = `using Godot;

public partial class MazeView : Node2D
{
    [Export] public int CellW = 16;
    [Export] public int CellH = 12;
    [Export] public int Seed = 2026;
    [Export] public int TileSize = 16;
    [Export] public bool UseTileMap = false;
    [Export] public TileMapLayer Layer;           // 使用瓦片时在 Inspector 拖入

    private bool[,] _grid = new bool[0, 0];
    private Vector2I _startTile;
    private Vector2I _endTile;

    public override void _Ready() => Regenerate(Seed);

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event is InputEventKey k && k.Pressed && k.Keycode == Key.R)
            Regenerate(Seed + 1);                // 按 R 换种子重新生成
    }

    public void Regenerate(int newSeed)
    {
        Seed = newSeed;
        var gen = new MazeDfsGenerator { CellW = CellW, CellH = CellH, Seed = Seed };
        _grid = gen.Generate();

        var post = new MazePostProcess();
        post.Braid(_grid, CellW, CellH, 0.15, new System.Random(Seed * 31 + 7));
        bool ok = post.PickStartEnd(_grid, CellW, CellH, 0, 0, CellW + CellH,
            out int ex, out int ey);
        _startTile = new Vector2I(1, 1);
        _endTile = new Vector2I(2 * ex + 1, 2 * ey + 1);
        GD.Print($"Maze seed={Seed} connected={ok} size={_grid.GetLength(0)}x{_grid.GetLength(1)}");

        if (UseTileMap && Layer != null) RenderToTileMap();
        QueueRedraw();
    }

    private void RenderToTileMap()
    {
        Layer.Clear();
        for (int y = 0; y < _grid.GetLength(1); y++)
        for (int x = 0; x < _grid.GetLength(0); x++)
        {
            // TileSet source 0：atlas (0,0) 是墙，(1,0) 是地板
            Vector2I atlas = _grid[x, y] ? new Vector2I(1, 0) : new Vector2I(0, 0);
            Layer.SetCell(new Vector2I(x, y), 0, atlas);
        }
    }

    public override void _Draw()
    {
        for (int y = 0; y < _grid.GetLength(1); y++)
        for (int x = 0; x < _grid.GetLength(0); x++)
        {
            if (!_grid[x, y]) continue;                       // 墙不画，露出背景
            Color c = (x == _startTile.X && y == _startTile.Y) ? Colors.LimeGreen
                    : (x == _endTile.X && y == _endTile.Y) ? Colors.OrangeRed
                    : Colors.White;
            DrawRect(new Rect2(x * TileSize, y * TileSize, TileSize, TileSize), c);
        }
    }
}`

// 错误排查清单
const mazeErrorChecklist = `排查顺序（从最常见到较少见）
1. 尺寸：grid.GetLength(0) == 2*CellW+1 且 GetLength(1) == 2*CellH+1 ?
2. 打通的是中点墙 (2*cx+1+dx, 2*cy+1+dy) 而不是邻居格 ?
3. 边界外圈是否全为墙（false）?
4. 随机源是否局部 rng，且 seed 固定时结果一致 ?
5. 生成后 BFS：reached == CellW * CellH ?
6. 递归函数的最坏深度是否可能超过几千（改显式栈）?
7. Kruskal：id = cy * CellW + cx，边表是否漏了横向或纵向边 ?
8. 后处理：Braid 是否只动内部墙、没有把边界打通 ?
9. Godot：改数据后有没有 QueueRedraw() / Layer.Clear() ?`

</script>

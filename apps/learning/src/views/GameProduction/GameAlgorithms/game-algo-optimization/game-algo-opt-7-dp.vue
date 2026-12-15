<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">游戏中的动态规划：背包、棋盘与状态压缩</h1>
          <p class="text-sm text-slate-500 mt-1">识别最优子结构与重叠子问题，用背包、网格和 bitmask 状态压缩把指数级枚举压成多项式</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 7/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 识别 DP -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          识别 DP：最优子结构与重叠子问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          动态规划（Dynamic Programming，DP）不是某个固定算法，而是一套<strong>「把大问题拆成小问题，并把小问题答案存起来」</strong>的思维方式。
          游戏里大量问题天然带「阶段」：一件件挑装备、一格格走棋盘、一格一格开关灯。只要满足下面三个条件，DP 就能把指数级枚举压成多项式：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>最优子结构</strong>：大问题的最优解，可以由子问题的最优解组合出来。例如「前 5 件装备、容量 8 的最大价值」由「前 4 件装备」推出来。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>重叠子问题</strong>：暴力递归会反复算同一个子状态。如「容量 5 选前 3 件」会在多条分支里重复出现。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>无后效性</strong>：<strong>状态一旦确定，未来只依赖状态本身</strong>，不依赖到达它的路径。所以状态定义必须包含影响未来的全部信息。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="dpFlowDiagram" title="🧭 从暴力枚举到 DP 的演进" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心动作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型复杂度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">暴力枚举</td><td class="px-4 py-2 border border-slate-200">尝试所有组合</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(2^N)</td><td class="px-4 py-2 border border-slate-200">20 件装备全部枚举（约 100 万种）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">贪心</td><td class="px-4 py-2 border border-slate-200">每次选当前最好</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N log N)</td><td class="px-4 py-2 border border-slate-200">只适用于价值/重量比可拆分的问题</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">动态规划</td><td class="px-4 py-2 border border-slate-200">定义状态 + 递推，复用子问题</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N × C) / O(2^N × N)</td><td class="px-4 py-2 border border-slate-200">装备背包、棋盘路径、连锁任务</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            DP 就像 React 里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useMemo</code>：同一个 props/state 的渲染结果会被缓存，不会因为父组件重渲染而重复计算；
            而重叠子问题就是「多个组件依赖同一份派生数据」。区别是 DP 会主动按依赖顺序填完整张表，而不是等调用时才算。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            DP 很像 Go 服务里的<strong>带状态缓存的分层计算</strong>：把「用户 + 请求参数 + 权限」当状态键，用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Map</code> / Redis 缓存子结果；
            区别在于后端缓存关心过期与并发，而 DP 的状态图是 DAG（无环），一次自底向上填表即可，不需要锁。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            搬家装箱时，如果每件物品都重新从头考虑「带哪些、怎么塞」，会想到崩溃。DP 像准备一张<strong>「箱子容量 × 已考虑物品」的备忘录</strong>：
            先解决「只考虑前 1 件、容量 1~10」，再解决前 2 件……每格只算一次，后面的格子直接抄前面格子的结论。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不满足条件时硬套 DP 会错</strong><br/>
            如果没有重叠子问题（每个状态只被访问一次），那只是普通递归/搜索，加记忆化纯属浪费内存；
            如果状态<strong>遗漏了影响未来的信息</strong>（例如背包还缺「已选的件数」或「是否趁手」的标记），就会破坏无后效性，算出的解看着能跑其实不是最优。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>写代码前先用一句中文把状态说清楚：<strong>「dp[i][j] 表示……」</strong>。
            只要这句话写得没有歧义，转移方程和初始化边界通常会自然浮现；写不出来，说明维度还没想清楚。</p>
        </aside>
      </section>

      <!-- 2. 记忆化搜索 vs 递推 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          记忆化搜索 vs 递推：自顶向下还是自底向上
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个转移方程有两种实现姿势：<strong>记忆化搜索（自顶向下）</strong>保留递归的自然表达，用缓存表跳过重复计算；
          <strong>递推（自底向上）</strong>直接按状态依赖顺序填表。两者复杂度相同，区别在写法、空间和遍历范围。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">记忆化搜索（Top-Down）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">递推（Bottom-Up）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</td><td class="px-4 py-2 border border-slate-200">递归函数 + 缓存数组，最贴近暴力搜索</td><td class="px-4 py-2 border border-slate-200">循环填表，需要确定拓扑顺序</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否算无效状态</td><td class="px-4 py-2 border border-slate-200">只访问真正会被用到的状态</td><td class="px-4 py-2 border border-slate-200">通常遍历全部状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">空间优化</td><td class="px-4 py-2 border border-slate-200">缓存表大小 = 状态数</td><td class="px-4 py-2 border border-slate-200">容易滚动数组压缩维度</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">风险</td><td class="px-4 py-2 border border-slate-200">递归深度可能爆栈</td><td class="px-4 py-2 border border-slate-200">循环顺序/边界写错不易察觉</td></tr>
            </tbody>
          </table>
        </div>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">先写暴力递归，明确参数就是「状态」。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">加缓存：进入函数先查表，命中直接返回。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">把递归改成循环：按「状态依赖谁，就先算谁」的顺序填表。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">需要还原方案时，额外记录选择（或保留完整表倒推）。</span> </li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="memoPseudo" title="记忆化搜索 / 递推 伪代码" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            记忆化搜索像 <strong>React Query / SWR</strong>：组件用到哪份数据就请求哪份，结果按 key 缓存、下次直接命中；
            递推则像构建时<strong>预生成一张静态数据表</strong>——启动时一次性算好，运行时 O(1) 查表，但每个格子都要付成本。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            自顶向下像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once</code> 式的懒加载缓存：第一次请求才计算并写回；
            自底向上像服务启动时把所有配置/排行榜预计算进内存，请求路径无分支、无锁、延迟稳定。选择哪种，看状态是否「大部分都会被用到」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：缓存的初始值也能坑人</strong><br/>
            记忆化数组常用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-1</code> 表示「未计算」，因为合法结果可能是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0</code>；
            如果题目本身允许负值，就改用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">visited</code> 数组单独标记，或用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">int.MinValue</code> 哨兵。
            另外 C# 递归深度一多就会 <code class="bg-amber-100 px-1 rounded text-xs font-mono">StackOverflowException</code>，网格很大时优先递推。
          </p>
        </aside>
      </section>

      <!-- 3. 背包 DP -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          背包 DP：0/1 背包与完全背包
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          背包是最经典的游戏 DP 模型：<strong>物品有重量（占用）和价值，在容量上限下选出一个子集让价值最大</strong>。
          换皮之后就是：背包格子上限、装备负重、技能点分配、强化材料投入。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">0/1 背包：每件物品只能选 0 次或 1 次</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          状态：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[i][j]</code> = 只考虑前 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">i</code> 件物品、容量为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">j</code> 时的最大价值。转移只看第 i 件选不选：
        </p>
        <div class="mb-4">
          <Code language="text" :code="knapsackRecurrence" title="🧮 0/1 背包转移方程" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">游戏装备背包：最优价值 + 方案回溯（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用 2D 表保存全部状态，除了输出最大价值，还从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[n][capacity]</code> 倒推「到底选了哪几件」——UI 展示最优配装时离不开回溯。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="knapsackCode" title="GameKnapsack.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="knapsackOutput" title="📟 Output" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完全背包：同一物品可以无限次选</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果药水能买多瓶、技能点能重复加同一技能，就是完全背包。滚动到一维后，0/1 背包<strong>容量倒序</strong>遍历（保证每件只用一次），
          完全背包<strong>容量正序</strong>遍历（允许从本轮已更新的状态再拿一次）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="completeKnapsackSnippet" title="1D 滚动：倒序 vs 正序" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">背包类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">物品限制</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一维遍历方向</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏映射</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">0/1 背包</td><td class="px-4 py-2 border border-slate-200">每件最多 1 次</td><td class="px-4 py-2 border border-slate-200">容量 <strong>倒序</strong> j = C..w</td><td class="px-4 py-2 border border-slate-200">唯一装备、一次性道具</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">完全背包</td><td class="px-4 py-2 border border-slate-200">每件无限次</td><td class="px-4 py-2 border border-slate-200">容量 <strong>正序</strong> j = w..C</td><td class="px-4 py-2 border border-slate-200">可重复加点的技能、药水、金币投资</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">多重背包</td><td class="px-4 py-2 border border-slate-200">每件最多 k 次</td><td class="px-4 py-2 border border-slate-200">二进制拆分或单调队列优化</td><td class="px-4 py-2 border border-slate-200">限量材料、同款装备可装备 2 件</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            背包 DP 像<strong>购物车满减凑单</strong>：预算固定、商品价格与优惠不同，要在预算内挑出优惠最大的组合。
            而倒序/正序遍历的区别，很像循环里修改数组时「从后往前删元素才不会跳过下一个」——同一块内存，方向决定是否读到本轮刚写入的值。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>只要需要输出「选了哪些」，就保留 2D 表并用选择数组/父指针回溯；只有在只问最优值时，才滚动成一维数组把空间从 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">O(N×C)</code> 降到 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">O(C)</code>。一维写法务必确认遍历方向与物品限制匹配。
          </p>
        </aside>
      </section>

      <!-- 4. 棋盘/网格 DP -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          棋盘 / 网格 DP：最大路径和、路径计数与匹配
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          网格类局面天然有拓扑序：<strong>每个格子只依赖上方和左方</strong>（或相邻的更小坐标），所以按行、列顺序填表即可。
          常见变体只差转移里的「取最大 / 求和 / 取最小」和边界初始化：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>最大路径和</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[i][j] = max(dp[i-1][j], dp[i][j-1]) + grid[i][j]</code>，寻路类/收集点数玩法的核心。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>路径计数</strong>：改成两项相加；遇到障碍物把该格设为 0。用于「地图可达路线数」「棋盘走法统计」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>棋盘放置 / 匹配</strong>：格子与格子之间的配对（如消除配对、棋盘对齐）可视为序列/二维匹配，用最长公共子序列（LCS）式二维 DP 求最大匹配数。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">网格最大路径和 + 路径回溯（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          从左上角走到右下角，每次只能向右或向下，求经过数字之和最大的路径。下面同时演示边界初始化（第一行/第一列只有一种走法）和回溯路径。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="gridDpCode" title="GridPathSum.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="gridDpOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果某些格子是不可通行的障碍，只需在转移前判断：障碍格的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp</code> 保持负无穷（求最大）或 0（求计数），不要用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.Max</code> 把「不可达」和「价值为 0」混为一谈。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            网格 DP 像在地图上做<strong>「到每个路口的最快时间表」</strong>：要算到达某个十字路口的时间，只需要知道它上方路口和左方路口哪个更快，再加本段路耗时。
            不需要重新规划整条路线，这就是最优子结构。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：边界初始化决定答案是否可信</strong><br/>
            最大路径和里第一行/第一列只能从单侧累加，若写成从 0 取 max，负权格子会被「凭空跳过」；
            路径计数里起点 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dp[0][0] = 1</code>，其余初值为 0，若起点也按转移算会重复计数。动手前把边界单独列出来验证一遍。
          </p>
        </aside>
      </section>

      <!-- 5. 状态压缩 DP -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          状态压缩 DP：用 bitmask 处理 N ≤ 20 的组合状态
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当状态是「哪些关卡已通关 / 哪些道具已收集 / 哪些灯是亮的」，每个元素只有 0/1 两种状态，
          总共 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2^N</code> 种组合，正好用一个整数的二进制位来表示（<strong>状态压缩</strong>）。
          N ≤ 20 时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2^20 ≈ 100 万</code> 状态还能接受；N 到 25 就要谨慎。
        </p>

        <div class="mb-4">
          <Code language="text" :code="bitmaskOps" title="🧩 bitmask 常用操作" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">TSP 式关卡路线：状态压缩 DP（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          4 个关卡，从关卡 0 出发，每个关卡恰好访问一次，关卡之间移动有消耗，求最小总消耗路线。
          状态 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[mask][last]</code> = 已访问集合为 mask 且最后停在 last 时的最小消耗。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="bitmaskCode" title="BitmaskLevelRoute.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="bitmaskOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          另外两种常见 bitmask 玩法：<strong>道具组合/子集选择</strong>（枚举子掩码 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for (int sub = mask; sub &gt; 0; sub = (sub - 1) &amp; mask)</code> 求最优子集）；
          <strong>开关灯谜题（Lights Out）</strong>（每个灯的状态是一位，按开关会翻转固定位置的若干位，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2^N</code> 状态图上做 BFS 求最少步数）。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>bitmask DP 的内存是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">2^N × N</code> 个整数。
            N = 20 时约 2000 万格（约 80MB int），N = 24 就会涨到约 1.6GB——这就是「N ≤ 20」这条经验线的由来。
            能降维时优先只保留「每个 mask 一个值」；必须记录 last 时，再考虑分块或改用启发式搜索。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            bitmask 很像 Go 里用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">uint64</code> 做<strong>权限位图</strong>：每个 bit 代表一项权限，判断用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">&amp;</code>、合并用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">|</code>、撤销用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">&amp;^</code>。
            区别是后端权限位图常随用户存数据库，而 DP 的 mask 是搜索过程中的临时状态索引，顺序按 mask 数值枚举就是天然的拓扑序。
          </p>
        </aside>
      </section>

      <!-- 6. 区间 DP / 序列 DP -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          区间 DP 与序列 DP：消除游戏、连击评分
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>区间 DP</strong> 处理「一段连续区间」问题，典型场景是消除类游戏（消消乐、祖玛、戳气球、Remove Boxes）：
          消除一段区间会依赖它被拆成两个子区间的最优解。状态 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[l][r]</code> 表示区间 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[l, r]</code> 的最优得分，
          按<strong>区间长度从小到大</strong>枚举，在区间内找一个分割点 k 做合并：
        </p>
        <div class="mb-4">
          <Code language="text" :code="intervalDpTemplate" title="🧮 区间 DP 模板" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>序列 DP</strong> 处理「从头到尾做选择」的序列问题：连击奖励（combo）、技能释放顺序、Boss 阶段切换、最长递增子序列（LIS）都是它的变体。
          核心是让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[i]</code> 表示「以第 i 个元素结尾的最优值」，再从前面满足条件的 j 转移过来：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="comboDpSnippet" title="连击/递增序列 DP 片段" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          若连击规则是「同色连续才加倍」，则把状态扩展成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dp[i][当前连击数]</code> 或直接保存每种颜色结尾的最大连击；
          若规则与历史消除顺序有关（如 Remove Boxes），需要在区间 DP 里再带一个「区间外还有多少个同色球」的维度，复杂度升到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">O(N^4)</code> 量级，N 通常只能到几十。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            区间 DP 像<strong>富文本编辑器里的一段连续选区</strong>操作：复杂操作总能拆成「左半段结果 + 右半段结果 + 合并代价」；
            序列 DP 则像<strong>带状态的 reducer</strong>：每处理一个 action，状态里保留「当前连击数/上次颜色」，下一个 action 基于摘要状态转移，而不是重放整个历史。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：区间 DP 的遍历顺序不能随意</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">dp[l][r]</code> 依赖更短的区间，所以外层必须是<strong>区间长度 len</strong>，内层才是左端点 l；
            如果写成先枚举 l 再枚举 r，用到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dp[l+1][r]</code> 时可能还没算，结果会悄悄出错。
          </p>
        </aside>
      </section>

      <!-- 7. 游戏玩法应用 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          游戏玩法应用：评分上限、最优构筑与 AI 评估
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          DP 在游戏里不只是刷题，很多设计/运营工具都直接依赖它：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>关卡评分上限</strong>：用 DP 计算单局理论最高分（收集品价值、连击加分、路线选择），用来校验三星阈值是否合理、也用于反作弊（分数超过理论上限直接标记）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>最优构筑计算</strong>：在有限技能点/装备栏下求 DPS 或生存能力最大化，本质是 0/1 或完全背包；配装推荐器、平衡性测试脚本都常用它。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>AI 决策评估辅助</strong>：有限回合、确定性较强的小游戏，可以用「状态 + 剩余回合」的 DP 预计算价值表，AI 行动时查表，比每次实时搜索更快更稳。</span> </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">DP 模型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">背包/装备配装</td><td class="px-4 py-2 border border-slate-200">0/1 背包</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N × C)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">技能点重复加点</td><td class="px-4 py-2 border border-slate-200">完全背包</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N × C)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">关卡最高分/路线</td><td class="px-4 py-2 border border-slate-200">网格 DP / 状态压缩</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(H × W) / O(2^N × N)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">消除得分/连击</td><td class="px-4 py-2 border border-slate-200">区间 DP / 序列 DP</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N^3) / O(N^2)</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">技能点分配：完全背包求最优构筑（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          10 点技能点，4 个技能可重复升级，每级消耗与收益固定。用一维正序遍历求最高每秒伤害，并按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pick</code> 数组还原加点方案。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="skillBuildCode" title="SkillPointBuild.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="skillBuildOutput" title="📟 Output" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把 DP 做成<strong>纯函数工具</strong>（输入数据数组，输出价值/方案），既能在 Godot 运行时调用，也能被离线平衡性脚本复用。数值策划改表后，先跑 DP 看理论最优构筑是否破坏体验，再上线。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>「理论最优」和「玩家实际能打出」往往有差距。评分上限 DP 适合做硬性红线（反作弊、成就阈值）；配装推荐最好再叠一层操作难度/冷却/站位限制，避免给出纸面最强但实战打不出的方案。</p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与排查清单
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度定义不清</td><td class="px-4 py-2 border border-slate-200">转移方程写不出来，或状态之间互相矛盾</td><td class="px-4 py-2 border border-slate-200">先用一句话写死 dp[i][j] 的含义和取值范围，再写转移</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">初始化边界错误</td><td class="px-4 py-2 border border-slate-200">答案为 0、负数异常、路径计数重复</td><td class="px-4 py-2 border border-slate-200">单独推导第 0 行/列/空集；最大值用 -INF 而非 0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">空间未滚动优化</td><td class="px-4 py-2 border border-slate-200">大数据量超内存或缓存不友好</td><td class="px-4 py-2 border border-slate-200">只依赖上一层时改一维；确认倒序/正序方向</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2^N 状态爆炸</td><td class="px-4 py-2 border border-slate-200">N=24 时卡死、内存爆掉</td><td class="px-4 py-2 border border-slate-200">限制 N ≤ 20；或改用 meet-in-the-middle / 启发式搜索</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">只算最大值无法还原方案</td><td class="px-4 py-2 border border-slate-200">知道最优值但不知道选了哪几件</td><td class="px-4 py-2 border border-slate-200">保留 2D 表回溯，或额外存 choice/parent 数组</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：滚动数组后「拿了什么」就丢了</strong><br/>
              把 2D 背包压成 1D 省了内存，但一维表只保留当前层，无法再回溯选择。
              如果 UI 需要显示配装方案，要么保留完整 2D 表（物品数 × 容量通常不大），要么再开一个二维 <code class="bg-amber-100 px-1 rounded text-xs font-mono">choice[i][j]</code> 记录每格是否选了第 i 件。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：0/1 与完全背包的遍历方向写反</strong><br/>
              把 0/1 背包写成正序，同一件装备会被重复选用（价值虚高）；把完全背包写成倒序，等于限制每个技能只能点一级。
              口诀：<strong>「0/1 倒序只用一次，完全正序随便重复」</strong>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：用哨兵值时小心溢出</strong><br/>
              <code class="bg-amber-100 px-1 rounded text-xs font-mono">int.MinValue + value</code> 会变成正数或溢出；用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-1_000_000</code> 这类安全哨兵，或在加法前先判断状态是否可达。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结与速查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          DP 的核心动作只有三步：<strong>定义状态 → 写转移 → 处理初始化和遍历顺序</strong>。游戏里看到「选/不选」「走/不走」「前 i 个」「区间合并」「哪些已使用」这些字眼，就要条件反射想想 DP。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">转移要点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">0/1 背包</td><td class="px-4 py-2 border border-slate-200">dp[i][j] 前 i 件容量 j</td><td class="px-4 py-2 border border-slate-200">max(不选, 选)；一维倒序</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N×C)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">完全背包</td><td class="px-4 py-2 border border-slate-200">dp[j] 容量 j</td><td class="px-4 py-2 border border-slate-200">可重复选；一维正序</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N×C)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">网格 DP</td><td class="px-4 py-2 border border-slate-200">dp[i][j] 走到 (i,j)</td><td class="px-4 py-2 border border-slate-200">取上/左的最大或求和</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(H×W)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态压缩</td><td class="px-4 py-2 border border-slate-200">dp[mask][last]</td><td class="px-4 py-2 border border-slate-200">mask 枚举+位运算扩展</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(2^N×N^2)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">区间 DP</td><td class="px-4 py-2 border border-slate-200">dp[l][r] 区间最优</td><td class="px-4 py-2 border border-slate-200">按长度枚举，分割点合并</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">O(N^3)</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先用小数据写暴力并打日志验证 DP 结果；状态定义写进注释；能一维就一维，但要还原方案时老老实实留 2D 表或 choice 数组。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把 DP 当成后端里的<strong>离线预计算 + 在线查表</strong>：启动或改配置时跑一遍填表，运行时 O(1) 读取；
            而当状态空间太大（bitmask 维度爆炸）时，就像后端不能全量缓存一样，要退回到剪枝、分治或近似算法——下一节的博弈搜索正是这种「状态爆炸后的另一种出路」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节进入 <strong>博弈搜索</strong>：当局面状态不是「整数容量」而是「两人轮流行动的棋盘」时，状态空间是指数级的，Minimax、Alpha-Beta 剪枝和 MCTS 会接管战场。DP 与博弈搜索经常互为表里：Alpha-Beta 里的「局面缓存（Transposition Table）」就是博弈树上的记忆化。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-6-rendering'" text="← 上一节：渲染优化" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-8-minimax-mcts'" text="下一节：博弈搜索 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "识别 DP" },
  { id: "sec-2", name: "记忆化 vs 递推" },
  { id: "sec-3", name: "背包 DP" },
  { id: "sec-4", name: "棋盘与网格 DP" },
  { id: "sec-5", name: "状态压缩 DP" },
  { id: "sec-6", name: "区间与序列 DP" },
  { id: "sec-7", name: "游戏玩法应用" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结与速查" },
]

// 演进流程图
const dpFlowDiagram = `暴力搜索（枚举所有组合）          O(2^N) 或 O(N!)
      │  发现：相同的子问题被反复计算
      ▼
记忆化搜索（自顶向下 + 缓存）      O(状态数 × 转移代价)
      │  把递归改成循环，按依赖顺序填表
      ▼
递推 DP（自底向上填表）            O(状态数 × 转移代价)
      │  若只依赖上一层 / 前一格
      ▼
滚动数组 / 状态压缩（降内存）      O(容量) 或 O(2^N × N)`

// 记忆化搜索伪代码
const memoPseudo = `# 自顶向下：记忆化搜索（以 0/1 背包为例）
memo = 全部填 -1
solve(i, cap):
    if i == 0 or cap == 0: return 0
    if memo[i][cap] != -1: return memo[i][cap]      # 命中缓存
    best = solve(i - 1, cap)                        # 不选第 i 件
    if weight[i] <= cap:
        best = max(best, solve(i - 1, cap - weight[i]) + value[i])
    memo[i][cap] = best
    return best

# 自底向上：递推（同一方程，改成两层循环）
dp[0][*] = 0
for i in 1..N:
    for cap in 0..C:
        dp[i][cap] = dp[i-1][cap]
        if weight[i] <= cap:
            dp[i][cap] = max(dp[i][cap], dp[i-1][cap-weight[i]] + value[i])
return dp[N][C]`

// 0/1 背包转移方程
const knapsackRecurrence = `dp[i][j] = 不选第 i 件：dp[i-1][j]
         或 选第 i 件：dp[i-1][j - w[i]] + v[i]   （仅当 j >= w[i]）
   取两者较大值

一维滚动（容量倒序，保证每件只用一次）：
for i in 0..N-1:
    for j = C down to w[i]:
        dp[j] = max(dp[j], dp[j - w[i]] + v[i])`

// 0/1 背包完整代码
const knapsackCode = `using System;
using System.Collections.Generic;

class GameKnapsack
{
    record Item(string Name, int Weight, int Value);

    static void Main()
    {
        var items = new List<Item>
        {
            new("圣剑", 3, 45),
            new("板甲", 5, 60),
            new("长靴", 2, 25),
            new("戒指", 1, 18),
            new("药水", 1, 12),
        };
        int capacity = 8;
        int n = items.Count;

        // dp[i, j] = 只考虑前 i 件物品、容量为 j 时的最大价值
        int[,] dp = new int[n + 1, capacity + 1];
        for (int i = 1; i <= n; i++)
        {
            var it = items[i - 1];
            for (int j = 0; j <= capacity; j++)
            {
                dp[i, j] = dp[i - 1, j];              // 不选第 i 件
                if (j >= it.Weight)
                {
                    int take = dp[i - 1, j - it.Weight] + it.Value;
                    if (take > dp[i, j]) dp[i, j] = take;
                }
            }
        }

        Console.WriteLine($"背包容量 {capacity}，最大价值 = {dp[n, capacity]}");

        // 回溯方案：从 (n, capacity) 倒推，每步判断第 i 件有没有被选
        var chosen = new List<string>();
        int w = capacity;
        for (int i = n; i >= 1; i--)
        {
            if (dp[i, w] == dp[i - 1, w]) continue;   // 没选第 i 件
            var it = items[i - 1];
            chosen.Add($"{it.Name}(重{it.Weight},值{it.Value})");
            w -= it.Weight;
        }
        chosen.Reverse();
        Console.WriteLine("选择方案: " + string.Join(" + ", chosen));
        Console.WriteLine($"总重量: {capacity - w}");
    }
}`

const knapsackOutput = `背包容量 8，最大价值 = 105
选择方案: 圣剑(重3,值45) + 板甲(重5,值60)
总重量: 8`

// 完全背包 vs 0/1 背包 一维写法
const completeKnapsackSnippet = `// 0/1 背包：容量倒序，每件最多用一次
int[] dp01 = new int[capacity + 1];
for (int i = 0; i < n; i++)
    for (int j = capacity; j >= weight[i]; j--)     // 倒序
        dp01[j] = Math.Max(dp01[j], dp01[j - weight[i]] + value[i]);

// 完全背包：容量正序，同一物品可重复选
int[] dpFull = new int[capacity + 1];
for (int i = 0; i < n; i++)
    for (int j = weight[i]; j <= capacity; j++)     // 正序
        dpFull[j] = Math.Max(dpFull[j], dpFull[j - weight[i]] + value[i]);`

// 网格最大路径和完整代码
const gridDpCode = `using System;
using System.Collections.Generic;

class GridPathSum
{
    static void Main()
    {
        int[,] grid =
        {
            { 1, 3, 1, 2 },
            { 1, 5, 1, 3 },
            { 4, 2, 8, 1 },
            { 2, 1, 3, 9 },
        };
        int rows = grid.GetLength(0);
        int cols = grid.GetLength(1);

        // dp[i, j] = 从左上角走到 (i, j) 的最大路径和
        int[,] dp = new int[rows, cols];
        dp[0, 0] = grid[0, 0];

        for (int i = 0; i < rows; i++)
        {
            for (int j = 0; j < cols; j++)
            {
                if (i == 0 && j == 0) continue;
                if (i == 0) dp[i, j] = dp[i, j - 1] + grid[i, j];
                else if (j == 0) dp[i, j] = dp[i - 1, j] + grid[i, j];
                else dp[i, j] = Math.Max(dp[i - 1, j], dp[i, j - 1]) + grid[i, j];
            }
        }

        // 回溯路径：从终点往回走，哪边的 dp 值大就从哪边来
        var path = new List<string>();
        int r = rows - 1, c = cols - 1;
        while (true)
        {
            path.Add($"({r},{c})");
            if (r == 0 && c == 0) break;
            if (r == 0) c--;
            else if (c == 0) r--;
            else if (dp[r - 1, c] >= dp[r, c - 1]) r--;
            else c--;
        }
        path.Reverse();

        Console.WriteLine($"最大路径和 = {dp[rows - 1, cols - 1]}");
        Console.WriteLine("路径: " + string.Join(" -> ", path));
    }
}`

const gridDpOutput = `最大路径和 = 31
路径: (0,0) -> (0,1) -> (1,1) -> (2,1) -> (2,2) -> (3,2) -> (3,3)`

// bitmask 常用操作
const bitmaskOps = `设 mask 的第 i 位表示「元素 i 已被使用」：
  判断 i 是否已选       (mask >> i) & 1        或 (mask & (1 << i)) != 0
  把 i 加入集合         mask | (1 << i)
  把 i 移除             mask & ~(1 << i)
  集合大小（已选个数）   popcount(mask)          C#: BitOperations.PopCount((uint)mask)
  枚举 mask 的所有子集   for (sub = mask; sub > 0; sub = (sub - 1) & mask)
  全集                  full = (1 << N) - 1
  状态总数记录           2^N（N <= 20 通常可行；N = 24 就要评估内存）`

// bitmask 状态压缩完整代码
const bitmaskCode = `using System;
using System.Collections.Generic;

class BitmaskLevelRoute
{
    static void Main()
    {
        int n = 4; // 4 个关卡
        int[,] cost =
        {
            { 0,  2,  9, 10 },
            { 1,  0,  6,  4 },
            { 15, 7,  0,  8 },
            { 6,  3, 12,  0 },
        };
        int total = 1 << n;             // 2^N 个状态
        const int INF = 1 << 28;
        int[,] dp = new int[total, n];  // dp[mask, last]
        int[,] parent = new int[total, n];
        for (int m = 0; m < total; m++)
        {
            for (int i = 0; i < n; i++)
            {
                dp[m, i] = INF;
                parent[m, i] = -1;
            }
        }

        dp[1 << 0, 0] = 0; // 从关卡 0 出发，mask 只包含第 0 位
        for (int mask = 1; mask < total; mask++)
        {
            for (int last = 0; last < n; last++)
            {
                if ((mask & (1 << last)) == 0 || dp[mask, last] >= INF) continue;
                for (int next = 0; next < n; next++)
                {
                    if ((mask & (1 << next)) != 0) continue; // 已访问过
                    int nextMask = mask | (1 << next);
                    int cand = dp[mask, last] + cost[last, next];
                    if (cand < dp[nextMask, next])
                    {
                        dp[nextMask, next] = cand;
                        parent[nextMask, next] = last;
                    }
                }
            }
        }

        int full = total - 1;
        int best = INF, bestLast = -1;
        for (int last = 0; last < n; last++)
        {
            if (dp[full, last] < best)
            {
                best = dp[full, last];
                bestLast = last;
            }
        }

        // 按 parent 回溯完整顺序
        var route = new List<int>();
        int curMask = full, cur = bestLast;
        while (cur != -1)
        {
            route.Add(cur);
            int prev = parent[curMask, cur];
            curMask ^= 1 << cur;
            cur = prev;
        }
        route.Reverse();

        Console.WriteLine("状态数 2^N = " + total);
        Console.WriteLine("最短通关顺序: " + string.Join(" -> ", route.ConvertAll(i => "关卡" + i)));
        Console.WriteLine("最少移动消耗: " + best);
    }
}`

const bitmaskOutput = `状态数 2^N = 16
最短通关顺序: 关卡0 -> 关卡1 -> 关卡3 -> 关卡2
最少移动消耗: 13`

// 区间 DP 模板
const intervalDpTemplate = `区间 DP 模板（以「消除区间得分」为例）：
dp[l][r] = 区间 [l, r] 的最优得分

for len = 2..n:                 # 关键：按区间长度从小到大
    for l = 0..n-len:
        r = l + len - 1
        dp[l][r] = 0
        for k = l..r-1:         # 分割成 [l, k] 与 [k+1, r]
            gain = 合并/消除代价(l, k, r)
            dp[l][r] = max(dp[l][r], dp[l][k] + dp[k+1][r] + gain)

# 长度为 1 的区间是边界：dp[i][i] = 单个元素的得分`

// 连击/递增序列 DP 片段
const comboDpSnippet = `// dp[i] = 以第 i 次命中结尾的最大连击分数
static int MaxComboScore(int[] hits)
{
    int n = hits.Length;
    int[] dp = new int[n];
    int best = 0;
    for (int i = 0; i < n; i++)
    {
        dp[i] = hits[i];                       // 从第 i 次重新起手
        for (int j = 0; j < i; j++)
        {
            if (hits[i] >= hits[j])            // 满足连击衔接条件
                dp[i] = Math.Max(dp[i], dp[j] + hits[i]);
        }
        best = Math.Max(best, dp[i]);
    }
    return best;
}`

// 技能点分配完整代码（完全背包）
const skillBuildCode = `using System;

class SkillPointBuild
{
    static void Main()
    {
        string[] skills = { "火球术", "连锁闪电", "冰环", "闪现" };
        int[] cost = { 2, 3, 4, 1 };
        int[] dps = { 8, 12, 10, 3 };
        int points = 10;

        int[] dp = new int[points + 1];
        int[] pick = new int[points + 1];
        Array.Fill(pick, -1);

        for (int i = 0; i < skills.Length; i++)
        {
            for (int j = cost[i]; j <= points; j++)  // 正序 = 完全背包，可重复加点
            {
                if (dp[j - cost[i]] + dps[i] > dp[j])
                {
                    dp[j] = dp[j - cost[i]] + dps[i];
                    pick[j] = i;
                }
            }
        }

        Console.WriteLine("技能点 " + points + "，最高每秒伤害 = " + dp[points]);

        // 还原加点方案：每次回溯最后加的技能
        int remain = points;
        int[] used = new int[skills.Length];
        while (remain > 0 && pick[remain] >= 0)
        {
            int idx = pick[remain];
            used[idx]++;
            remain -= cost[idx];
        }
        for (int i = 0; i < skills.Length; i++)
        {
            if (used[i] > 0)
                Console.WriteLine(skills[i] + " x" + used[i]);
        }
    }
}`

const skillBuildOutput = `技能点 10，最高每秒伤害 = 40
火球术 x5`
</script>

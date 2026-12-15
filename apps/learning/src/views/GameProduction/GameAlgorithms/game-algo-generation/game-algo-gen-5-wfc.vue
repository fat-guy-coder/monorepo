<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">波函数坍缩 WFC：约束传播与权重</h1>
          <p class="text-sm text-slate-500 mt-1">从局部邻接约束出发，用「观测 → 传播 → 回溯」让网格逐步坍缩成一张自洽的地图</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 5/8</span>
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
          直觉与适用场景：什么是波函数坍缩
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>WFC（Wave Function Collapse，波函数坍缩）</strong>的灵感来自量子力学的「叠加态 → 观测坍缩」，但落到代码里其实是一个很朴素的约束满足问题：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>波函数 = 候选集</strong>：每个格子一开始都可以是任意图块（全部候选都在「叠加态」）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>观测</strong>：挑一个候选最少的格子（熵最低），按权重随机选一个图块，把它「定下来」。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>传播</strong>：既然这个格子定了，邻居的可选范围就要收窄——只保留与它相邻合法的图块；邻居变窄后再影响邻居的邻居，直到波函数不再变化（AC-3 式约束传播）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>坍缩完成</strong>：所有格子只剩 1 个候选，地图生成完毕；如果传播时某格候选被清空（矛盾），就回溯到上一次选择或换一个种子重试。</span></li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="wfcLoopDiagram" title="🔄 WFC 主循环" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">WFC 特别适合「相邻图块之间有明显拼接规则」的场景：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">图块（Tile）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">约束来源</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Tile 地图（2D 俯视角）</td><td class="px-4 py-2 border border-slate-200">草地、水、道路、森林</td><td class="px-4 py-2 border border-slate-200">手写邻接表（水只能接水/岸，道路接道路）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">房间拼接（地牢模块）</td><td class="px-4 py-2 border border-slate-200">带门/墙的预制房间块</td><td class="px-4 py-2 border border-slate-200">边缘接口匹配（北门接北门）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">图案拼接（Wang Tile / 纹理）</td><td class="px-4 py-2 border border-slate-200">带边缘颜色/图案的小方块</td><td class="px-4 py-2 border border-slate-200">从示例图自动统计「谁挨着谁」（重叠 WFC）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">3D 建筑/关卡</td><td class="px-4 py-2 border border-slate-200">6 面都可拼接的模块</td><td class="px-4 py-2 border border-slate-200">6 方向邻接表 + 旋转</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            WFC 像<strong>带依赖关系的组件自动布局</strong>：每个格子是一个还没决定用哪个组件的插槽（候选集），你按「周围组件限制」不断剔除不可能的选项。也像 TypeScript 的类型收窄（narrowing）——传入联合类型后，遇到 <code class="bg-purple-100 px-1 rounded text-xs font-mono">if (x.kind === 'a')</code> 分支就自动收窄，再把这个收窄结果传播给下游变量；遇到矛盾就是类型错误（WFC 的矛盾）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            约束传播很像 Go 里的<strong>依赖图与拓扑约束</strong>：一个服务被固定（观测）后，依赖它的上游/下游只能从兼容版本里选（候选收窄），反复用队列传播（<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Cond</code> 或 channel 驱动 worker）。矛盾检测等价于依赖环或版本冲突（<code class="bg-teal-100 px-1 rounded text-xs font-mono">go mod tidy</code> 报 <code class="bg-teal-100 px-1 rounded text-xs font-mono">version conflict</code>）。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            WFC 像拼一幅<strong>多米诺骨牌</strong>：每张牌两面有图案，牌与牌相接的边必须匹配。你先把图案选择最少的那张牌定下来，然后把「边上能接什么」的限制推到所有邻牌，一张张拼完；如果某处发现没有牌能接，就退回去换一张。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          TileSet 与邻接约束表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          WFC 的一切输入都来自两张表：<strong>图块定义（谁是谁、权重多少）</strong>和<strong>邻接约束表（谁能挨着谁）</strong>。对 2D 四方向网格，邻接表需要覆盖 4 个方向：上、下、左、右。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>权重 Weight</strong>：控制观测时被选中的相对概率。想让草地多、道路少，就设草地权重 5、道路权重 1。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>方向索引</strong>：约定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0=上 1=右 2=下 3=左</code>，反方向是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(dir + 2) % 4</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>位掩码表示</strong>：候选集用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 位掩码（第 i 位表示第 i 个图块还在候选里），邻接表也用位掩码存，传播只需一次位运算。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对称性</strong>：若 A 的右边能接 B，则 B 的左边必须能接 A（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Allows[A][Right]</code> 包含 B ⇔ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Allows[B][Left]</code> 包含 A）。写反了会出现「单向合法」的诡异结果。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="tilesetDiagram" title="🧩 4 图块邻接约束示意" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">图块</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">权重</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">上</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">右</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">下</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">左</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">草地 Grass</td><td class="px-4 py-2 border border-slate-200">5</td><td class="px-4 py-2 border border-slate-200">全部</td><td class="px-4 py-2 border border-slate-200">全部</td><td class="px-4 py-2 border border-slate-200">全部</td><td class="px-4 py-2 border border-slate-200">全部</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">水 Water</td><td class="px-4 py-2 border border-slate-200">2</td><td class="px-4 py-2 border border-slate-200">水/草地</td><td class="px-4 py-2 border border-slate-200">水/草地</td><td class="px-4 py-2 border border-slate-200">水/草地</td><td class="px-4 py-2 border border-slate-200">水/草地</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">道路 Road</td><td class="px-4 py-2 border border-slate-200">1</td><td class="px-4 py-2 border border-slate-200">道路/草地</td><td class="px-4 py-2 border border-slate-200">道路/草地</td><td class="px-4 py-2 border border-slate-200">道路/草地</td><td class="px-4 py-2 border border-slate-200">道路/草地</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">森林 Forest</td><td class="px-4 py-2 border border-slate-200">2</td><td class="px-4 py-2 border border-slate-200">森林/草地</td><td class="px-4 py-2 border border-slate-200">森林/草地</td><td class="px-4 py-2 border border-slate-200">森林/草地</td><td class="px-4 py-2 border border-slate-200">森林/草地</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>初学时可以用「草地作为万能胶」降低无解概率——所有图块都能和草地在四方向相邻，只有同类或指定类型才能直接相邻。这样即使约束写紧了，网格也总有退路，WFC 更容易收敛。</p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          完整示例 1：简化 Tileset 与约束校验（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先定义图块、权重、四方向邻接表，并提供一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Validate()</code>：检查邻接表是否对称、每个图块的邻居是否非空、权重是否为正。
          这份约束定义会被后面两个示例直接复用。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="tilesetCode" title="TileSet.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="tilesetOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么用位掩码存邻接</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Allows[a, d]</code> 是一个 int，第 b 位为 1 表示 b 可以出现在 a 的 d 方向。传播时对邻居候选集只需 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">newMask |= Allows[a, d]</code> 的按位或，非常快。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>AllMask</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(1 &lt;&lt; N) - 1</code>，表示所有图块都在候选里，是每个格子的初始波函数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对称性校验</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Allows[a, dir]</code> 含 b 时必须有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Allows[b, Opposite(dir)]</code> 含 a，否则会出现「A 右边能放 B、但 B 左边不能放 A」的逻辑漏洞。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：约束不一致是 WFC 无解的头号原因</strong><br/>
            典型错误：手工写 4 个方向的邻接表时漏掉某一边、把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dir</code> 和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Opposite(dir)</code> 写反、或者某图块四个方向都是空集。务必在生成前跑一次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Validate()</code>，并在开发期把校验失败当异常抛出，而不是静默生成出一堆空格。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>邻接表不要手写 4 份。用「声明兼容对」的方式构建：写一次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">AddPair(grass, water)</code> 就自动同时写入 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Allows[grass, Right]</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Allows[water, Left]</code>，再按需补上下方向，从源头上消灭不对称。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            邻接表和前端<strong>设计系统里的组件组合规则</strong>很像：<code class="bg-purple-100 px-1 rounded text-xs font-mono">Select</code> 不能放在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Button</code> 里、<code class="bg-purple-100 px-1 rounded text-xs font-mono">Modal</code> 只能挂载在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Portal</code> 下——你写一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">allowedParent</code> 表，然后在渲染时校验它，WFC 的约束表和这个如出一辙。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Allows[a, dir]</code> 位掩码可以类比 Go 中用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">uint32</code> 做权限位图（<code class="bg-teal-100 px-1 rounded text-xs font-mono">flag.A | flag.B</code>），校验对称性则像启动时检查 ACL 规则是否自洽——配置错误应当 fail-fast，而不是运行时才发现。</p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          波函数 = 候选集、观测与传播
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现在把算法拆成三个可独立测试的操作。每一步都围绕「格子状态」这个核心数据结构：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据结构</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">波函数</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">int[w, h] domain</code> 位掩码</td><td class="px-4 py-2 border border-slate-200">初始化为 AllMask，每次坍缩/传播后只减不增（回溯除外）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">熵</td><td class="px-4 py-2 border border-slate-200">候选数（含权重的香农熵更佳）</td><td class="px-4 py-2 border border-slate-200">找未坍缩格子里候选最少的那个</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">观测 Observe</td><td class="px-4 py-2 border border-slate-200">选中格子 + 权重随机</td><td class="px-4 py-2 border border-slate-200">把选中格子的 domain 收成单个图块</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">传播 Propagate</td><td class="px-4 py-2 border border-slate-200">工作队列（栈）</td><td class="px-4 py-2 border border-slate-200">每格变化后检查 4 邻居，收窄邻居候选并入队；邻居候选为 0 → 矛盾</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">传播的精确规则（AC-3 式）值得手推一遍：</p>
        <div class="mb-4">
          <Code language="text" :code="propagationRule" title="📐 传播更新公式" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>邻居的新候选 = 邻居原候选 ∩（所有仍在当前格候选里的图块 a 的 Allows[a, dir] 之并）</strong>。如果并集里什么都不允许，那这个邻居就无解了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>只有邻居的候选真的变少了才入队</strong>，否则队列会无限循环。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>熵启发式</strong>：最低熵格子优先坍缩（MRV，Minimum Remaining Values）——先处理约束最紧的地方，避免先随便定一个大格子导致后面连锁矛盾。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>权重随机</strong>：候选确定后，按各图块的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">weight</code> 加权抽一个。权重只影响「选中概率」，不影响兼容性。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            传播像<strong>考试排座位</strong>：某个学生确定坐 3 排 4 座后，他旁边的位置就不能再安排「必须隔着过道」的同学，这些座位的可选名单立刻缩短；名单一缩短，又会影响相邻座位。整个过程就是不断把限制「推」出去。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>「传播后队列为空」不等于生成成功——只是当前没有矛盾；仍可能有大量格子有多候选。真正完成的条件是：所有格子的候选数都为 1（没有未坍缩格子）。</p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          完整示例 2：观测 + 传播核心（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这个示例实现完整的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaveFunctionCollapse</code> 核心类：熵选择、加权观测、位掩码传播。
          为了聚焦核心逻辑，先只做「失败即返回」的简单版本（回溯/重试在第 7 节补全）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="coreCode" title="WfcCore.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">固定种子运行输出（12x8 地图，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.</code> 草、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">~</code> 水、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">=</code> 路、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">T</code> 林）：</p>
        <div class="mb-4">
          <Code language="bash" :code="coreOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CountBits</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Numerics.BitOperations.PopCount</code> 或手写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x &amp;= x - 1</code> 循环；候选数就是 1 的个数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>FindMinEntropy</strong>：遍历所有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CountBits(domain) &gt; 1</code> 的格子，取最小候选数。这里可以升级为加权熵 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">H = -Σ p log p</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Observe</strong>：候选集是确定的（只有一个），坍缩就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">domain[x,y] = 1 &lt;&lt; tile</code>；然后把该格入队做传播。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Propagate</strong>：每次弹出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(x,y)</code>，遍历当前格所有可能图块，把它们的合法邻居或成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">allowed</code>；对 4 个邻居做 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">newDomain = neighborDomain &amp; allowed</code>；变 0 返回 false，变小则入队。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：传播方向别写反</strong><br/>
            弹出格子 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(x,y)</code> 后，检查它的<strong>上方邻居</strong>时要用「当前格允许放什么」向下看——即邻居在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(x, y-1)</code>，它相对当前格的方向是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Down</code>，而当前格在图块 a 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Up</code> 方向允许的图块，才是上方邻居能放的。<code class="bg-amber-100 px-1 rounded text-xs font-mono">Allows[a, Up]</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Allows[b, Down]</code> 互为镜像，写反会导致水出现在道路上面却过不了对称校验。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            波函数 ≈ React 的<strong>受控组件状态机</strong>：每个格子的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">domain</code> 就是允许的状态集合，<code class="bg-purple-100 px-1 rounded text-xs font-mono">Observe</code> 像用户点击确定了某个状态，<code class="bg-purple-100 px-1 rounded text-xs font-mono">Propagate</code> 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useEffect</code> 联动把相邻格子的合法选项收窄。区别是这里的手动队列比 React 的渲染调度更可控。</p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          熵启发式、权重与种子
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          WFC 的「好不好看、稳不稳定」几乎都取决于这三个旋钮：<strong>选哪个格子坍缩（熵）</strong>、<strong>坍缩成哪个图块（权重）</strong>、<strong>随机序列是否可复现（种子）</strong>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">熵启发式：先定最确定的格子</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>计数熵（入门）</strong>：直接取候选数最少的格子。实现最简单，效果已经比「随机选格子」好很多。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>加权熵（进阶）</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">H = -Σ p_i · log(p_i)</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">p_i = w_i / Σ w</code>。它区分「候选多但都很重」与「候选少但权重极端」，优先处理真正不确定的格子。常用自然对数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.Log</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>平局处理</strong>：多个格子熵相同或相差 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1e-6</code> 时，随机挑一个（用同一个 rng），避免总是从左上角开始生成、画面偏向左上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>种子平铺（可选）</strong>：想强制生成特定内容时，把某些格子的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">domain</code> 预先设为单个图块（例如中心放道路），再开始循环——它们在第一次传播时就会约束周围。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">权重与种子</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调参建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">图块权重</td><td class="px-4 py-2 border border-slate-200">控制观测时的选取概率</td><td class="px-4 py-2 border border-slate-200">草地高（5）、稀有物低（1）；全为 1 则均匀但画面可能偏杂</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">种子 seed</td><td class="px-4 py-2 border border-slate-200">决定整次随机序列</td><td class="px-4 py-2 border border-slate-200">必须由外部传入并记录；不要依赖默认构造函数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">RNG 隔离</td><td class="px-4 py-2 border border-slate-200">同一 seed 下调用次数必须固定</td><td class="px-4 py-2 border border-slate-200">观测、回溯、重试共用同一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Random</code>，不要中途 new</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">回溯上限</td><td class="px-4 py-2 border border-slate-200">防止死循环</td><td class="px-4 py-2 border border-slate-200">如 200 次；超过则判本次生成失败，换派生种子重试</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="entropyCode" title="EntropySampler.cs（加权熵 + 加权随机）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Random 不可复现的两个隐形坑</strong><br/>
            1. 用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Random()</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Random.Shared</code> 而不传 seed：每次运行结果不同，无法复现。<br/>
            2. 改了校验代码的调用顺序（例如调试时多调了一次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_rng.Next</code>）会让同一 seed 的后续序列全部错位——debug 和 release 输出不一致。想快速验证就用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Console.WriteLine</code> 记录关键步骤而不是在生成逻辑里顺手抽随机数。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把随机性收口到一个很小的接口（如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">IRandomSource { double NextDouble(); int Next(int max); }</code>），测试时注入假实现：第一次总返回 0 模拟「总选第一个候选」，就能稳定复现最坏情况下的回溯路径。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            「把种子记进关卡存档」和 Go 服务里把 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.New(rand.NewSource(seed))</code> 的 seed 写进请求日志一样重要——线上复现问题时，给你同一个 seed 就能重放同一份地图。Go 1.20+ 的全局随机源默认随机化，<code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Seed</code> 已废弃，这也提醒我们：显式传递 RNG 才是长期可维护的做法。</p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          完整示例 3：生成循环 + 回溯 + 失败重试（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实 WFC 一定会遇到矛盾：某个格子的候选被传播清空。正确处理方式有两层：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600"><strong>局部回溯（Backtracking）</strong>：每次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Observe</code> 前保存当前 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">domain[,]</code> 的副本和本次选择，压入栈；传播失败时弹出栈顶恢复，并禁止该格子重新选刚才那个图块（把它从候选域里删掉）。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600"><strong>失败重试（Restart）</strong>：回溯栈清空仍失败，或回溯次数超上限，就整体放弃这次生成，从基种子派生一个新 seed，重新初始化波函数再跑。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600"><strong>硬上限</strong>：无论回溯还是重试，都要有总步数/总时间上限（例如 10 万次传播），防止约束配置错误时生成器卡死。</div></li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="solverCode" title="WfcSolver.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出示意（16x10，含一次回溯统计）：</p>
        <div class="mb-4">
          <Code language="bash" :code="solverOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>SaveSnapshot</strong>：直接克隆 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int[w,h]</code>；小地图（≤ 64x64）每次拷贝 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int[w,h]</code> 只要几百纳秒，代价完全可接受。大地图再谈增量日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Ban 本次选择</strong>：回溯恢复后，把选中格子（x, y）的候选域里清掉刚刚导致矛盾的那个图块：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">domain[x,y] &amp;= ~(1 &lt;&lt; bannedTile)</code>。若清完变成 0，则继续回退上一层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>传播失败判断</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Apply(x,y,mask)</code> 若 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(domain[x,y] &amp; mask) == 0</code> 立即返回 false，调用方据此触发回溯，而不是等阵列越界或后续空指针。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>AllSingleton</strong>：循环结束条件不是「队列空」，而是全图每格 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CountBits == 1</code>。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            回溯像<strong>填数独</strong>：先填最确定的格子，发现后面撞车就擦掉最近填的那个数字，换成另一个试试。重试则像整张卷子重抄一遍——虽然浪费，但比在错误路径上越陷越深稳定。</p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          2D 网格简化实现的内存与性能要点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面三个示例的地图规模是 16x10 级别，做成实际关卡（例如 128x128 = 16384 格）时，需要知道时间花在哪里、怎么优化。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">热点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">朴素做法开销</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优化方向</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">找最低熵格子</td><td class="px-4 py-2 border border-slate-200">每步扫全图 O(W·H)</td><td class="px-4 py-2 border border-slate-200">用按熵分桶的优先队列/桶队列，或只维护「受影响的格子」集合</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">传播邻居</td><td class="px-4 py-2 border border-slate-200">每格迭代 N 个图块求并集</td><td class="px-4 py-2 border border-slate-200">图块 ≤ 32 个时用位掩码 + 预计算的兼容并集表（或逐位循环，N 很小时足够快）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">回溯快照</td><td class="px-4 py-2 border border-slate-200">每次都拷贝整个 domain</td><td class="px-4 py-2 border border-slate-200">小图直接拷贝；大图记录「修改日志」逆操作恢复</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">失败重试</td><td class="px-4 py-2 border border-slate-200">失败路径反复传播</td><td class="px-4 py-2 border border-slate-200">重试前重置 domain、清空队列；记录平均尝试次数判断约束是否过紧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">多线程</td><td class="px-4 py-2 border border-slate-200">单线程跑 WFC 生成</td><td class="px-4 py-2 border border-slate-200">多个独立 seed 并行生成多张候选图，挑最满意的一张；单次 WFC 内部不建议并行</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>图块数控制</strong>：位掩码方案要求图块数 ≤ 32（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 只有 32 位）；超过就换 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ulong</code>（64 个）或回退到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool[N][w,h]</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要每步都 new Queue</strong>：复用同一个队列/栈对象，或直接传引用清空，减少 GC 压力。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先求稳再求快</strong>：大多数游戏一张 32x32 的 WFC 地图在 C# 里只要几十毫秒；如果生成时间超过 500ms，先优化约束（减少无解）和回溯策略，而不是微调位运算。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>缓存生成结果</strong>：同一 seed + 同一约束的产物是确定的，可以在开发期把常用 seed 的结果缓存或导出为关卡资产，运行时只做少量随机种子生成。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="perfBudget" title="⏱️ 性能预算参考（单线程 C# 控制台）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>WFC 的耗时高度依赖「约束有多紧」和「每步检查多少邻居」。调试时打印「总观测次数、传播次数、回溯次数、重试次数」四个计数器，能立刻判断是约束问题还是性能问题：回溯次数暴涨通常是约束写得过紧或有未检测的不一致。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            性能优化思路和前端一样：找最低熵格子 ≈ 用优先队列替代 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Array.prototype.find</code> 扫描；缓存兼容并集 ≈ 把重复计算包进 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useMemo</code>；多个 seed 并行生成候选 ≈ 在 Web Worker 里跑多个方案再挑结果。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>公开参数只暴露三个：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">width</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">height</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">seed</code>，外加一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">maxAttempts</code>。内部约束表做成只读静态数据；把「生成成功但外观不满意」和「生成失败」分开处理——前者换 seed 即可，后者才需要检查约束。</p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>

        <div class="mb-4">
          <Code language="text" :code="pitfallsText" title="🚫 WFC 常见问题速查" :hiddenToolbar="true" />
        </div>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600"><strong>约束不一致</strong>：邻接表方向写反、单边约束、某图块没有合法邻居。排查：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileSet.Validate()</code> 校验对称性与非空；生成前必须通过。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600"><strong>无解死循环</strong>：传播没有回溯或重试，遇到矛盾直接 while 循环刷屏；或者回溯时忘了把导致矛盾的图块从候选里删掉，来回选同一个错误值。排查：加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxBacktracks</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxAttempts</code> 硬上限，以及调试计数器。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600"><strong>随机不可复现</strong>：使用未种子的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random</code>；或在回溯/重试时各自 new Random 导致序列错位；或依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary</code> 的遍历顺序选择候选。排查：单一 RNG 贯穿全流程，并把 seed 写入日志/存档。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600"><strong>性能爆炸</strong>：每步重扫全图找熵、每步拷贝大数组、没有上限的重试、或图块数超过 32 还硬用 int 位掩码导致截断。排查：先看计数器与复杂度，图块数 ≤ 32 再考虑位掩码，每步只更新受影响的格子。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600"><strong>完成条件写错</strong>：把「传播队列为空」当成功，结果地图上还有大量候选未定。排查：改用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AllSingleton</code> 判定，并在输出前做一次全图检查。</div></li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：约束过紧会让成功率暴跌</strong><br/>
            零退路约束（例如每个图块只允许接自己）在边界处几乎必然矛盾。用「万能胶」草地或给每种边界图块留 1~2 种兼容邻居；如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">maxAttempts</code> 已加到 100 仍频繁失败，先回去改约束表而不是继续加尝试次数。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            WFC 的失败处理像 Go 服务里的<strong>重试 + 超时控制</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">context.WithTimeout</code> 控制总耗时，有限次重试加退避（这里是换 seed），永远不要写没有出口的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">for {}</code>。调试计数器则像 Prometheus 指标（attempts / backtracks / contradictions），不埋点就很难定位问题。</p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>输入</strong>：TileSet（图块、权重）+ 四方向邻接约束表（位掩码），并用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Validate()</code> 保证对称一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心循环</strong>：最低熵格子 → 按权重观测坍缩 → AC-3 式队列传播 → 矛盾则回溯 → 全图单候选即完成。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>稳定性</strong>：一个 RNG 贯穿全程、记录 seed、给回溯和重试都设硬上限、用进度计数器排查约束问题。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适用场景</strong>：Tile 地图、房间模块拼接、图案/纹理拼接；需要大量「风格一致但不规则」的局部的场景。要的是房间图与剧情控制时，仍然用上一节的地牢生成更好。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="bash" :code="runTerminal" title="📟 运行示例" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先用 3~4 种图块把 WFC 跑通并肉眼检查输出，再逐步加图块和约束；每加一种图块就补一行邻接规则并跑一次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Validate()</code>。把「生成结果」打印成字符画做快照测试，改约束时能立刻看到差异。</p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          下一节进入<strong>场景散布（Scatter）</strong>：不改变地形本身，而是在已有地图上合理摆放树木、石头、宝箱等物件——同样要考虑间距、密度与可通行性。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-4-dungeon'" text="← 上一节：地牢生成" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-6-scatter'" text="下一节：场景散布 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "直觉与适用场景" },
  { id: "sec-2", name: "TileSet 与邻接约束" },
  { id: "sec-3", name: "示例：TileSet 定义" },
  { id: "sec-4", name: "波函数·观测·传播" },
  { id: "sec-5", name: "示例：观测+传播核心" },
  { id: "sec-6", name: "熵启发式·权重·种子" },
  { id: "sec-7", name: "示例：生成+回溯" },
  { id: "sec-8", name: "性能与优化要点" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const wfcLoopDiagram = `初始化：每个格子 domain = AllMask（所有图块都可能）
  │
  ┌───────────────────────── 循环 ─────────────────────────┐
  │                                                       │
  │  1. 所有格子都是单候选？ ──是──→ 生成完成，输出地图    │
  │           │否                                         │
  │           ▼                                           │
  │  2. 观测 Observe：找最低熵格子，按权重随机定一个图块    │
  │           │                                           │
  │           ▼                                           │
  │  3. 传播 Propagate：队列处理，收窄邻居候选             │
  │           │                                           │
  │      ┌────┴─────┐                                     │
  │      │          │                                     │
  │   无矛盾     某格候选变 0（矛盾）                      │
  │      │          │                                     │
  │      └──继续    ├─ 有快照 → 回溯，禁用本次选择          │
  │                 └─ 无快照/超限 → 换派生种子整体重试     │
  └───────────────────────────────────────────────────────┘`

const tilesetDiagram = `图块编号与权重：  0=草地(5)  1=水(2)  2=道路(1)  3=森林(2)
方向：0=上 1=右 2=下 3=左     Opposite(dir) = (dir + 2) % 4

合法相邻（双向都对）：
   草地 ←→ 任意图块（万能胶）
   水   ←→ 水 / 草地
   道路 ←→ 道路 / 草地
   森林 ←→ 森林 / 草地

例：水 ~ 水 可以，水 ~ 道路 不行
    [~][~][.]     水挨着水 OK
    [~][=][.]     水挨着道路 ✗ → WFC 会在传播时把道路从该格候选中剔除`

const tilesetCode = `using System;
using System.Collections.Generic;

// 方向：0=上, 1=右, 2=下, 3=左
public static class Dir
{
    public const int Up = 0, Right = 1, Down = 2, Left = 3;
    public static readonly int[] Dx = { 0, 1, 0, -1 };
    public static readonly int[] Dy = { -1, 0, 1, 0 };
    public static int Opposite(int dir) => (dir + 2) % 4;
}

public static class TileId
{
    public const int Grass = 0;
    public const int Water = 1;
    public const int Road = 2;
    public const int Forest = 3;
}

public class TileSet
{
    public const int DirCount = 4;
    public readonly int Count;
    public readonly int AllMask;
    public readonly int[] Weights;
    public readonly char[] Symbols;
    // Allows[tile, dir] 是位掩码：第 b 位为 1 表示图块 b 可以放在 tile 的 dir 方向
    private readonly int[,] _allows;

    public TileSet(int[] weights, char[] symbols)
    {
        Count = weights.Length;
        Weights = weights;
        Symbols = symbols;
        AllMask = (1 << Count) - 1;
        _allows = new int[Count, DirCount];

        // 草地(0) 作为万能胶：与所有图块四方向互通
        for (int t = 0; t < Count; t++)
        {
            for (int d = 0; d < DirCount; d++)
            {
                AddAllowed(t, d, TileId.Grass);
                AddAllowed(TileId.Grass, d, t);
            }
        }
        // 同类可以彼此相邻（水-水、道路-道路、森林-森林）
        for (int t = 1; t < Count; t++)
            for (int d = 0; d < DirCount; d++)
                AddAllowed(t, d, t);
    }

    public void AddAllowed(int tile, int dir, int neighbor)
    {
        _allows[tile, dir] |= 1 << neighbor;
    }

    public int Allowed(int tile, int dir) => _allows[tile, dir];

    // 根据当前候选集合 domainMask，求在方向 dir 上允许的邻居图块并集
    public int AllowedUnion(int domainMask, int dir)
    {
        int result = 0;
        int mask = domainMask;
        while (mask != 0)
        {
            int tile = LowestBitIndex(mask);
            mask &= mask - 1;
            result |= _allows[tile, dir];
        }
        return result;
    }

    public static int LowestBitIndex(int mask)
    {
        int idx = 0;
        while ((mask & 1) == 0) { mask >>= 1; idx++; }
        return idx;
    }

    // 校验：权重全正、邻居非空、方向对称
    public bool Validate(out string error)
    {
        error = "";
        for (int t = 0; t < Count; t++)
        {
            if (Weights[t] <= 0) { error = "tile " + t + " weight <= 0"; return false; }
            for (int d = 0; d < DirCount; d++)
            {
                if (_allows[t, d] == 0)
                {
                    error = "tile " + t + " dir " + d + " has no allowed neighbor";
                    return false;
                }
            }
        }
        // 对称性：a 的 dir 方向允许 b，则 b 的反方向必须允许 a
        for (int a = 0; a < Count; a++)
        {
            for (int d = 0; d < DirCount; d++)
            {
                int mask = _allows[a, d];
                while (mask != 0)
                {
                    int b = LowestBitIndex(mask);
                    mask &= mask - 1;
                    if ((_allows[b, Dir.Opposite(d)] & (1 << a)) == 0)
                    {
                        error = "asymmetric: tile " + a + " dir " + d + " allows " + b;
                        return false;
                    }
                }
            }
        }
        return true;
    }

    public static TileSet CreateDefault()
    {
        // 权重：草地 5、水 2、道路 1、森林 2
        int[] weights = { 5, 2, 1, 2 };
        char[] symbols = { '.', '~', '=', 'T' };
        return new TileSet(weights, symbols);
    }

    public static void Main()
    {
        TileSet ts = CreateDefault();
        if (ts.Validate(out string err))
            Console.WriteLine("TileSet valid. tiles=" + ts.Count + ", allMask=" + ts.AllMask);
        else
            Console.WriteLine("TileSet INVALID: " + err);

        for (int t = 0; t < ts.Count; t++)
        {
            Console.WriteLine(ts.Symbols[t] + " weight=" + ts.Weights[t] +
                " up=" + MaskToString(ts.Allowed(t, Dir.Up)) +
                " right=" + MaskToString(ts.Allowed(t, Dir.Right)) +
                " down=" + MaskToString(ts.Allowed(t, Dir.Down)) +
                " left=" + MaskToString(ts.Allowed(t, Dir.Left)));
        }
    }

    public static string MaskToString(int mask)
    {
        var parts = new List<string>();
        for (int i = 0; i < 4; i++)
            if ((mask & (1 << i)) != 0) parts.Add(i.ToString());
        return string.Join(",", parts);
    }
}`

const tilesetOutput = `TileSet valid. tiles=4, allMask=15
. weight=5 up=0,1,2,3 right=0,1,2,3 down=0,1,2,3 left=0,1,2,3
~ weight=2 up=0,1 right=0,1 down=0,1 left=0,1
= weight=1 up=0,2 right=0,2 down=0,2 left=0,2
T weight=2 up=0,3 right=0,3 down=0,3 left=0,3`

const propagationRule = `记号：
  domain[x,y]         当前格子的候选位掩码
  Allows[t, d]        图块 t 在方向 d 允许出现的邻居图块位掩码
  opposite(d)         (d + 2) % 4

当格子 p 的候选域变化时，对每个方向 d（邻居 q = p 在 d 方向的格子）：
  allowed_q = OR over t in bits(domain[p]) of Allows[t, d]
  newDomain = domain[q] & allowed_q

  if newDomain == 0:
      矛盾！需要回溯或重试
  else if newDomain != domain[q]:
      domain[q] = newDomain
      把 q 加入传播队列

方向对应：
  邻居在上方 (x, y-1)  → 用 Allows[t, Up]  收窄 domain[x, y-1]
  邻居在右方 (x+1, y)  → 用 Allows[t, Right] 收窄 domain[x+1, y]
  邻居在下方 (x, y+1)  → 用 Allows[t, Down]
  邻居在左方 (x-1, y)  → 用 Allows[t, Left]`

const coreCode = `using System;
using System.Collections.Generic;
using System.Numerics;

public class WfcCore
{
    private readonly int _w, _h;
    private readonly TileSet _tiles;
    private readonly Random _rng;
    // 每个格子的候选图块位掩码（初始 = AllMask）
    public int[,] Domain;

    public WfcCore(int w, int h, TileSet tiles, int seed)
    {
        _w = w;
        _h = h;
        _tiles = tiles;
        _rng = new Random(seed);
        Domain = new int[w, h];
        for (int x = 0; x < w; x++)
            for (int y = 0; y < h; y++)
                Domain[x, y] = tiles.AllMask;
    }

    public bool Run(out int[,] result)
    {
        while (true)
        {
            bool collapsed = FindMinEntropy(out int cx, out int cy);
            if (!collapsed)
            {
                // 全部格子都是单候选 → 完成
                result = Domain;
                return true;
            }
            int tile = PickWeighted(Domain[cx, cy]);
            Domain[cx, cy] = 1 << tile;
            if (!Propagate(cx, cy))
            {
                result = null;
                return false; // 简化版：矛盾直接失败，第 7 节加回溯
            }
        }
    }

    // 找候选数最少且 >1 的格子；没有则返回 false
    private bool FindMinEntropy(out int bestX, out int bestY)
    {
        bestX = bestY = -1;
        int bestCount = int.MaxValue;
        for (int x = 0; x < _w; x++)
        {
            for (int y = 0; y < _h; y++)
            {
                int c = BitOperations.PopCount((uint)Domain[x, y]);
                if (c <= 1) continue;
                if (c < bestCount)
                {
                    bestCount = c;
                    bestX = x;
                    bestY = y;
                }
            }
        }
        return bestX != -1;
    }

    private int PickWeighted(int mask)
    {
        int total = 0;
        int m = mask;
        while (m != 0)
        {
            int t = TileSet.LowestBitIndex(m);
            m &= m - 1;
            total += _tiles.Weights[t];
        }
        int roll = _rng.Next(total);
        m = mask;
        while (m != 0)
        {
            int t = TileSet.LowestBitIndex(m);
            m &= m - 1;
            roll -= _tiles.Weights[t];
            if (roll < 0) return t;
        }
        return TileSet.LowestBitIndex(mask); // 理论到不了
    }

    // AC-3 式传播：从 (sx, sy) 出发，队列空则成功
    private bool Propagate(int sx, int sy)
    {
        var queue = new Queue<(int x, int y)>();
        queue.Enqueue((sx, sy));

        while (queue.Count > 0)
        {
            var (x, y) = queue.Dequeue();
            int current = Domain[x, y];

            for (int d = 0; d < 4; d++)
            {
                int nx = x + Dir.Dx[d];
                int ny = y + Dir.Dy[d];
                if (nx < 0 || ny < 0 || nx >= _w || ny >= _h) continue;

                // 当前格在方向 d 允许的邻居图块
                int allowed = _tiles.AllowedUnion(current, d);
                int newDomain = Domain[nx, ny] & allowed;

                if (newDomain == 0) return false; // 矛盾
                if (newDomain != Domain[nx, ny])
                {
                    Domain[nx, ny] = newDomain;
                    queue.Enqueue((nx, ny));
                }
            }
        }
        return true;
    }

    public static void Main()
    {
        TileSet tiles = TileSet.CreateDefault();
        var wfc = new WfcCore(12, 8, tiles, seed: 42);
        if (wfc.Run(out int[,] map))
            PrintMap(map, tiles, 12, 8);
        else
            Console.WriteLine("contradiction: try another seed");

        // 再跑几次统计成功率
        int ok = 0;
        for (int s = 0; s < 50; s++)
            if (new WfcCore(12, 8, tiles, s).Run(out _)) ok++;
        Console.WriteLine("success rate (no backtracking): " + ok + "/50");
    }

    public static void PrintMap(int[,] map, TileSet tiles, int w, int h)
    {
        for (int y = 0; y < h; y++)
        {
            var chars = new char[w];
            for (int x = 0; x < w; x++)
            {
                int t = TileSet.LowestBitIndex(map[x, y]);
                chars[x] = tiles.Symbols[t];
            }
            Console.WriteLine(new string(chars));
        }
    }
}`

const coreOutput = `输出示意（12x8，seed=42）：
..T..~....
...~~~T...
..T..~..TT
....T.....
.T.=..T...
...==..T..
..T=..T...
...=..T...`
const coreOutputFull = `输出示意（12x8，seed=42）：
....T..~....
..T....~~T..
.TT.....~...
..T..T......
....T.=T....
.T...==T....
...T.=......
..T..=..T...`
const coreOutput2 = `输出示意（12x8，seed=42）：
....T..~....
..T....~~T..
.TT.....~...
..T..T......
....T.=T....
.T...==T....
...T.=......
..T..=..T...
success rate (no backtracking): 47/50`

const entropyCode = `using System;

public static class EntropySampler
{
    // 位掩码的计数熵（候选数）
    public static int CountEntropy(int mask) => PopCount(mask);

    // 加权香农熵：H = -sum p_i * ln(p_i)，p_i = w_i / totalWeight
    public static double WeightedEntropy(int mask, int[] weights)
    {
        double total = 0;
        int m = mask;
        while (m != 0)
        {
            int t = LowestBitIndex(m);
            m &= m - 1;
            total += weights[t];
        }
        if (total <= 0) return 0;

        double entropy = 0;
        m = mask;
        while (m != 0)
        {
            int t = LowestBitIndex(m);
            m &= m - 1;
            double p = weights[t] / total;
            if (p > 0) entropy -= p * Math.Log(p);
        }
        return entropy;
    }

    // 在所有未坍缩格子中选加权熵最低的；平局（容差 eps）时随机挑一个
    public static bool FindLowestEntropy(
        int[,] domain, int[] weights, Random rng,
        out int bestX, out int bestY)
    {
        int w = domain.GetLength(0), h = domain.GetLength(1);
        bestX = bestY = -1;
        double bestEntropy = double.MaxValue;
        const double Eps = 1e-6;

        for (int x = 0; x < w; x++)
        {
            for (int y = 0; y < h; y++)
            {
                int c = PopCount(domain[x, y]);
                if (c <= 1) continue; // 已坍缩

                double hVal = c == 2
                    ? WeightedEntropy(domain[x, y], weights) // 候选项少时用精确熵
                    : Math.Log(c);                          // 近似：仅用于快速比较

                if (hVal < bestEntropy - Eps)
                {
                    bestEntropy = hVal;
                    bestX = x;
                    bestY = y;
                }
                else if (Math.Abs(hVal - bestEntropy) <= Eps && rng.Next(2) == 0)
                {
                    bestX = x;
                    bestY = y;
                }
            }
        }
        return bestX != -1;
    }

    // 按权重从候选集合里随机抽一个图块
    public static int PickWeighted(int mask, int[] weights, Random rng)
    {
        int total = 0;
        int m = mask;
        while (m != 0)
        {
            int t = LowestBitIndex(m);
            m &= m - 1;
            total += weights[t];
        }
        if (total <= 0) return LowestBitIndex(mask);

        int roll = rng.Next(total);
        m = mask;
        while (m != 0)
        {
            int t = LowestBitIndex(m);
            m &= m - 1;
            roll -= weights[t];
            if (roll < 0) return t;
        }
        return LowestBitIndex(mask);
    }

    private static int PopCount(int mask)
    {
        int count = 0;
        while (mask != 0) { mask &= mask - 1; count++; }
        return count;
    }

    private static int LowestBitIndex(int mask)
    {
        int idx = 0;
        while ((mask & 1) == 0) { mask >>= 1; idx++; }
        return idx;
    }

    public static void Main()
    {
        int[] weights = { 5, 2, 1, 2 };
        // 模拟三个格子的候选域：{草,水,路,林}、{草,水}、{草,路}
        int[] domains = {
            (1 << 0) | (1 << 1) | (1 << 2) | (1 << 3),
            (1 << 0) | (1 << 1),
            (1 << 0) | (1 << 2)
        };
        for (int i = 0; i < domains.Length; i++)
        {
            Console.WriteLine("domain " + i +
                " count=" + PopCount(domains[i]) +
                " weightedH=" + WeightedEntropy(domains[i], weights).ToString("F4"));
        }
    }
}`

const solverCode = `using System;
using System.Collections.Generic;
using System.Numerics;

public class WfcSolver
{
    private readonly TileSet _tiles;
    private readonly Random _rng;
    private int _w, _h;
    private int[,] _domain;
    private readonly Stack<Snapshot> _history = new();

    // 统计指标，方便排查约束问题
    public int Observations, Propagations, Backtracks;

    private class Snapshot
    {
        public int[,] Domain;
        public int X, Y;
        public int ChosenTile;
    }

    public WfcSolver(TileSet tiles, int seed)
    {
        _tiles = tiles;
        _rng = new Random(seed);
    }

    // 顶层：带失败重试的入口
    public int[,] Generate(int w, int h, int maxAttempts = 20, int maxBacktracks = 200)
    {
        var baseRng = _rng;
        for (int attempt = 0; attempt < maxAttempts; attempt++)
        {
            int seed = baseRng.Next();
            int[,] result = TryOnce(w, h, new Random(seed), maxBacktracks);
            if (result != null)
            {
                Console.WriteLine("[done] attempt=" + (attempt + 1) +
                    " seed=" + seed + " backtracks=" + Backtracks +
                    " observations=" + Observations);
                return result;
            }
            Console.WriteLine("[retry] seed=" + seed + " failed, backtracks=" + Backtracks);
        }
        return null;
    }

    private int[,] TryOnce(int w, int h, Random rng, int maxBacktracks)
    {
        _w = w; _h = h;
        _domain = new int[w, h];
        for (int x = 0; x < w; x++)
            for (int y = 0; y < h; y++)
                _domain[x, y] = _tiles.AllMask;

        _history.Clear();
        Backtracks = 0;
        var localRng = rng;

        while (true)
        {
            if (!FindMinEntropy(out int x, out int y, localRng))
                return _domain; // 全部坍缩完成

            if (!ObserveAndPropagate(x, y, localRng))
            {
                // 回溯：不断弹栈恢复快照，并禁用导致矛盾的图块
                if (!Backtrack(localRng, maxBacktracks))
                    return null;
            }
        }
    }

    private bool ObserveAndPropagate(int x, int y, Random rng)
    {
        int mask = _domain[x, y];
        // 保存快照（Observe 之前的状态）
        _history.Push(new Snapshot
        {
            Domain = Clone(_domain),
            X = x,
            Y = y,
            ChosenTile = -1
        });

        int tile = PickWeighted(mask, rng);
        Observations++;
        _history.Peek().ChosenTile = tile;
        _domain[x, y] = 1 << tile;
        return Propagate(x, y, rng);
    }

    private bool Backtrack(Random rng, int maxBacktracks)
    {
        while (_history.Count > 0 && Backtracks < maxBacktracks)
        {
            Backtracks++;
            Snapshot snap = _history.Pop();
            _domain = snap.Domain;
            int sx = snap.X, sy = snap.Y;
            // 禁用刚才那个导致矛盾的图块
            int banned = 1 << snap.ChosenTile;
            _domain[sx, sy] &= ~banned;

            if (_domain[sx, sy] == 0)
                continue; // 该格没有其他选择，继续回退上一层

            // 重新从该格传播（此时它可能仍是多候选，交给后续观测）
            if (Propagate(sx, sy, rng))
                return true;
        }
        return false;
    }

    private bool FindMinEntropy(out int bestX, out int bestY, Random rng)
    {
        bestX = bestY = -1;
        int bestCount = int.MaxValue;
        var ties = new List<(int x, int y)>();

        for (int x = 0; x < _w; x++)
        {
            for (int y = 0; y < _h; y++)
            {
                int c = BitOperations.PopCount((uint)_domain[x, y]);
                if (c <= 1) continue;
                if (c < bestCount)
                {
                    bestCount = c;
                    ties.Clear();
                    ties.Add((x, y));
                }
                else if (c == bestCount)
                {
                    ties.Add((x, y));
                }
            }
        }
        if (ties.Count == 0) return false;
        var pick = ties[rng.Next(ties.Count)];
        bestX = pick.x;
        bestY = pick.y;
        return true;
    }

    private bool Propagate(int sx, int sy, Random rng)
    {
        var queue = new Queue<(int x, int y)>();
        queue.Enqueue((sx, sy));

        while (queue.Count > 0)
        {
            var (x, y) = queue.Dequeue();
            int current = _domain[x, y];
            if (current == 0) return false;

            for (int d = 0; d < 4; d++)
            {
                int nx = x + Dir.Dx[d];
                int ny = y + Dir.Dy[d];
                if (nx < 0 || ny < 0 || nx >= _w || ny >= _h) continue;

                int allowed = _tiles.AllowedUnion(current, d);
                int newDomain = _domain[nx, ny] & allowed;
                if (newDomain == 0) return false;

                if (newDomain != _domain[nx, ny])
                {
                    _domain[nx, ny] = newDomain;
                    Propagations++;
                    queue.Enqueue((nx, ny));
                }
            }
        }
        return true;
    }

    private int PickWeighted(int mask, Random rng)
    {
        int total = 0;
        int m = mask;
        while (m != 0)
        {
            int t = TileSet.LowestBitIndex(m);
            m &= m - 1;
            total += _tiles.Weights[t];
        }
        int roll = rng.Next(total);
        m = mask;
        while (m != 0)
        {
            int t = TileSet.LowestBitIndex(m);
            m &= m - 1;
            roll -= _tiles.Weights[t];
            if (roll < 0) return t;
        }
        return TileSet.LowestBitIndex(mask);
    }

    private static int[,] Clone(int[,] src)
    {
        int w = src.GetLength(0), h = src.GetLength(1);
        int[,] copy = new int[w, h];
        for (int x = 0; x < w; x++)
            for (int y = 0; y < h; y++)
                copy[x, y] = src[x, y];
        return copy;
    }

    public static void Main()
    {
        TileSet tiles = TileSet.CreateDefault();
        // 注意：为了验证对称性与权重
        if (!tiles.Validate(out string err))
        {
            Console.WriteLine("TileSet invalid: " + err);
            return;
        }

        var solver = new WfcSolver(tiles, seed: 12345);
        int[,] map = solver.Generate(16, 10, maxAttempts: 20, maxBacktracks: 200);
        if (map == null)
        {
            Console.WriteLine("generation failed after retries; loosen constraints");
            return;
        }

        for (int y = 0; y < 10; y++)
        {
            var chars = new char[16];
            for (int x = 0; x < 16; x++)
                chars[x] = tiles.Symbols[TileSet.LowestBitIndex(map[x, y])];
            Console.WriteLine(new string(chars));
        }
    }
}`

const solverOutput = `输出示意（16x10，seed=12345）：
[done] attempt=1 seed=1934876321 backtracks=0 observations=67
...T...~.....T..
..TT....~~..T...
.TT......~.TT...
..T.....T.T.....
....T=.TT...T...
.T...==T....T...
...T.==......T..
..T..==..T.T....
.TT..=....TT....
..T........T....
（不同机器上 System.Random 序列一致；若改动调用顺序，seed 派生的具体数值会变）`

const perfBudget = `规模        朴素实现耗时      优化后参考
16 x 10     < 5 ms            < 2 ms
32 x 32     ~10-30 ms         ~5-15 ms
64 x 64     ~50-150 ms        ~20-60 ms
128 x 128   0.3-1.5 s（视约束与回溯）  建议分块或预生成资产

经验阈值：
  - 单张地图生成 > 500ms：先检查是否回溯过多、每步是否全图扫描
  - 成功率 < 20%：约束过紧或邻接表有误，先 Validate 再调权重
  - 回溯次数 > 观测次数：几乎肯定是约束配置问题`

const pitfallsText = `[错误 1] 约束不一致
  现象：经常在随机位置矛盾、生成成功率极低
  检查：Validate() 的对称性校验是否通过；四方向是否手写漏了某一侧
  修复：统一 AddPair 双向写入；保留草地万能胶作为退路

[错误 2] 无解死循环
  现象：控制台疯狂重试 / 游戏卡死
  检查：是否有 maxBacktracks、maxAttempts 上限；回溯时是否 ban 掉了错误图块
  修复：所有 while 都配计数器；失败路径返回 null 由顶层换 seed

[错误 3] 随机不可复现
  现象：同一 seed 两次结果不同 / 改代码后快照全变
  检查：搜索 new Random() 无参调用；RNG 是否多入口创建
  修复：顶层 seed 派生 -> 单 Random 贯穿；记录 seed 到日志

[错误 4] 性能爆炸
  现象：大地图卡顿、GC 频繁
  检查：每步是否 O(W*H) 扫描；图块数是否超过 32（int 位掩码截断）
  修复：分桶优先队列、限制图块数、小图直接生成缓存结果

[错误 5] 完成判断错误
  现象：输出地图里出现还有多候选的格子 / 取下标越界
  检查：循环条件是否基于队列空而不是全图单候选
  修复：AllSingleton 判定；输出前再校验所有格子 PopCount == 1`

const runTerminal = `# 三个示例均为单文件控制台程序
dotnet new console -n WfcDemo
cd WfcDemo
copy ..\\TileSet.cs Program.cs
dotnet run
# 把 Program.cs 依次换成 WfcCore.cs / WfcSolver.cs 运行
# 注意：WfcCore 与 WfcSolver 依赖 TileSet.cs，请放在同一项目中
# 如使用 WfcSolver，删除 WfcCore.cs 里自带的 Main 避免入口重复`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">地牢生成：BSP / Cellular Automata / 房间连接</h1>
          <p class="text-sm text-slate-500 mt-1">用 BSP 切房间、用元胞自动机挖洞穴、用随机房间拼走廊，再把房间连成可刷怪的关卡图</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 4/8</span>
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
          地牢生成在解决什么问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          迷宫（上一节）追求「一条路走到底」的困惑感；<strong>地牢</strong>追求的是<strong>有房间、有走廊、有战斗空间和探索目标</strong>的关卡。
          一个可玩的地牢至少要有四层产出：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可行走区域</strong>：地面/墙壁的二维网格，直接喂给碰撞体或 TileMap。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>房间列表</strong>：每个房间的矩形范围、中心点、类型（普通/精英/Boss）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>连接关系（房间图）</strong>：哪些房间之间有门/走廊，用来做小地图和关键路径。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>信息素标注</strong>：入口、出口、刷怪点、宝箱、Boss 房的位置，保证可达。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">本节的三种主流方法各自擅长不同的「造型」：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心思路</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">产出观感</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">BSP</td><td class="px-4 py-2 border border-slate-200">把大矩形不断二分成小叶子，每片叶子放一个房间，再按树结构连走廊</td><td class="px-4 py-2 border border-slate-200">规整、网格感强、房间互不重叠</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Cellular Automata</td><td class="px-4 py-2 border border-slate-200">随机撒噪声，再按邻居数量反复平滑迭代</td><td class="px-4 py-2 border border-slate-200">有机、洞穴感强、不规则边缘</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">随机房间 + 走廊</td><td class="px-4 py-2 border border-slate-200">在网格上散落互不重叠的矩形房间，再两两连走廊</td><td class="px-4 py-2 border border-slate-200">人工地牢感、房间大小自由</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="pipelineDiagram" title="🧭 地牢生成通用管线" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            地牢生成就像用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">CSS Grid</code> 做响应式布局：BSP 是不断 <code class="bg-purple-100 px-1 rounded text-xs font-mono">grid-template</code> 二分切区域，CA 像用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">filter: blur()</code> 反复像素化噪声，房间连接则像给组件树补路由表——地图是结果，房间图才是可导航的「页面结构」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            和 Go 里「先建数据结构、再跑一遍图遍历」一样：房间数组 ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Room</code>，连接表 ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">adj map[int][]int</code>，连通性修补就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">BFS/DFS</code> 找连通分量；保证入口到出口可达，等价于接口里做一次可达性校验。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            生成地牢像建筑师画平面图：先划地块（BSP）、再决定是规整公寓还是天然溶洞（CA / 房间）、最后画电路一样的走线把每个房间接到总入口。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          BSP 空间切分：递归二分与走廊连接
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>BSP（Binary Space Partitioning，二叉空间分割）</strong>把整张地图的矩形看作根节点，递归地沿一条水平/竖直切线把区域分成两块，
          直到区域小到放不下再切。每个<strong>叶子节点</strong>里随机放一个略小于区域的房间，最后沿二叉树自底向上，
          把左右子树各自选出的一个房间中心用 L 形走廊连起来。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>切分</strong>：若区域宽 &gt; 阈值或高 &gt; 阈值，随机选方向（宽高差大时倾向切长边），在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[minSize, size-minSize]</code> 内选切点。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>建叶子房间</strong>：在叶子区域内留 1 格边距，随机长宽放房间；区域太小则跳过。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>自底向上连接</strong>：为每个内部节点从左右子树各取一个房间（本示例取各自最靠近切分线的房间或随机一个），中心之间画 L 形走廊。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>输出</strong>：网格 + 房间列表。树结构天然保证所有房间连通（只要每个叶子都成功放了房间）。</span></li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="bspDiagram" title="📐 BSP 切分与 L 形走廊示意" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          关键参数：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">minLeafSize</code>（叶子最小边长，建议 ≥ 10）、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxDepth</code>（树的深度，控制房间数量上限）、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roomPadding</code>（房间与区域边缘留白，防止贴墙）。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>走廊宽度至少 2 格（或 3 格）对动作游戏更友好——1 格宽走廊会让玩家贴着墙卡位、怪物寻路也容易堵死。视觉上可以用地板瓦片外扩一圈墙体。</p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          完整示例 1：BSP 地牢生成（C# 控制台）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这份代码可以直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code>：它完成切分、在叶子放房间、按树连接，并用字符画出地图。
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">#</code> 是墙，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.</code> 是房间地板，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+</code> 是走廊。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="bspCode" title="BspDungeon.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">固定种子 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">42</code> 时输出稳定（裁剪示意）：</p>
        <div class="mb-4">
          <Code language="bash" :code="bspOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Split</code> 返回 bool</strong>：区域太小不能切时返回 false，解析器才把该节点记作叶子。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CarveHorizontal/Vertical</code> 两段</strong>：先水平走到目标 x，再竖直走到目标 y，走廊就是标准 L 形；两段都写成循环区间，避免方向判断 bug。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>房间中心取整</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">X + W / 2</code> 是整数除法，落在房间内部；走廊起终点都在房间中线上，看起来自然。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：走廊压到别的房间没关系，但别穿出地图</strong><br/>
            连接阶段可能穿过第三个房间，这通常可以接受（多一条路而已）；但如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Carve</code> 没做边界检查，切分/放置参数配错时会 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IndexOutOfRange</code>。示例里所有写入都经 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Set(x, y, ch)</code> 统一收口。</p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Cellular Automata（元胞自动机）洞穴生成
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>元胞自动机</strong>不画房间，而是让每个格子在「墙/地面」之间按邻居数量演化。经典流程只有三步：
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>初始化噪声</strong>：每个格子以概率 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fillPercent</code>（如 45%）设为墙，其余为地面。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>平滑迭代</strong>：对每个格子数周围 8 邻域（可含自身共 9 格）的墙数；用 4-5 规则：
            墙邻居 ≥ 5 → 下一代是墙；墙邻居 ≤ 3 → 下一代是地面；等于 4 保持原状。常见写成一整句：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">下一代墙 = 邻居墙数 &gt; 4 || (邻居墙数 == 4 &amp;&amp; 自己是墙)</code>。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>迭代 4~6 轮 + 边界强制为墙</strong>：噪声散去后得到有大洞、有柱子的有机洞穴；然后把边界一圈设为墙。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>连通性修补</strong>：CA 容易留下封闭小洞。找出所有地面连通分量，只保留最大的一块（或把它余下分量挖通），其余小洞填成墙或挖通道连着。</span></li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="caDiagram" title="🧪 4-5 规则演化示意" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">周围墙数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">下一代</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">直觉</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">≥ 5</td><td class="px-4 py-2 border border-slate-200">墙</td><td class="px-4 py-2 border border-slate-200">被墙包围，保持实心</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">≤ 3</td><td class="px-4 py-2 border border-slate-200">地面</td><td class="px-4 py-2 border border-slate-200">空旷处，长成洞穴</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">= 4</td><td class="px-4 py-2 border border-slate-200">保持原样</td><td class="px-4 py-2 border border-slate-200">边界平滑，不自激</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            CA 像沙滩上的潮水：每次退潮（迭代）都会把孤立的沙堆冲平、把连成片的沙洲保留下来。迭代几轮之后，剩下的就是「大块陆地 + 少量小岛」，而不是随机噪点。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">fillPercent</code> 直接决定洞穴形态：40%~45% 时洞穴大且互通性好；50% 以上墙多洞碎，容易全部被连通性修补清掉；低于 35% 则几乎全空，缺乏结构。建议先在 45% 附近扫参数。</p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          完整示例 2：CA 洞穴 + 连通性修补（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          示例包含三部分：<strong>噪声初始化</strong>（固定种子）、<strong>4-5 规则迭代</strong>、<strong>连通性修补</strong>。
          修补采用「BFS 分连通分量 → 保留最大分量 → 其余分量用最近点连线凿通」的方式，保证玩家从任意地面格子都能走到全图。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="caCode" title="CaveGenerator.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出示意（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">#</code> 墙、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.</code> 地面）：</p>
        <div class="mb-4">
          <Code language="bash" :code="caOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>双缓冲</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next</code> 数组存下一代，整轮算完才交换；若直接原地改，本轮结果会污染后面格子的邻居统计。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>BFS 分量</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FloodFill</code> 标记访问过的地面；每轮扫描找到一个未访问地面就开一个新分量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>修补策略</strong>：把非最大分量的所有小洞填墙（简单且视觉干净），或者像示例里那样选各自离主分量最近的两点凿一条走廊，两侧都行——关键是要让最大分量占绝对多数。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要用「半径内没有地面就填」这种粗暴修补</strong><br/>
            它会把原本只差一格就能连上的窄通道堵死，还会制造新的孤岛。务必以「连通分量」为单位处理：先确认哪些地面属于同一个分量，再决定保留、填埋还是凿通。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>CA 生成后先做一次<strong>可行走面积占比</strong>检查（例如 35%~60%），过低说明墙太多或修补过头，直接换种子重生成；再检查最大连通分量是否覆盖 ≥ 90% 地面，双重保险后才交给摆放怪物/宝箱的阶段。</p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          完整示例 3：随机房间 + 走廊连接 + 房间图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是最贴近 roguelike 的做法：在网格里随机放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">N</code> 个<strong>互不重叠</strong>（可按概率允许少量重叠形成大房间）的矩形房间，
          再按房间中心距离排序连接。生成时顺便建立<strong>房间图</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>入口房 / 出口房</strong>：在房间图中选一对距离最远的房间（图直径）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>关键路径</strong>：入口到出口的 BFS/最短路，路径上的房间放主线事件（钥匙、Boss、剧情）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>刷怪点 / 宝箱</strong>：非关键路径的支线房间随机分配；每个房间在内部采样点，避开门口 1~2 格。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的示例一次完成：房间生成（拒绝采样）→ 最近邻连走廊（保证图连通）→ 房间图 BFS 找入口/出口与关键路径 → 在房间内放刷怪点和宝箱。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="roomsCode" title="RoomDungeon.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出示意（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">S</code> 入口、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">E</code> 出口、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">M</code> 刷怪点、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">$</code> 宝箱、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+</code> 走廊）：</p>
        <div class="mb-4">
          <Code language="bash" :code="roomsOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">房间图字段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生成时机</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">邻接表 Edges</td><td class="px-4 py-2 border border-slate-200">走廊连接关系、小地图、门锁逻辑</td><td class="px-4 py-2 border border-slate-200">走廊挖掘完成时</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">入口/出口</td><td class="px-4 py-2 border border-slate-200">出生点、胜利点、传送门</td><td class="px-4 py-2 border border-slate-200">图直径两端</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">关键路径</td><td class="px-4 py-2 border border-slate-200">主线任务房、难度递增曲线</td><td class="px-4 py-2 border border-slate-200">BFS 最短路径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">房型标签</td><td class="px-4 py-2 border border-slate-200">刷怪数量、宝箱概率、精英/Boss</td><td class="px-4 py-2 border border-slate-200">路径标记完成后</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            房间图就像<strong>前端路由树 + 页面依赖图</strong>：房间是页面组件，走廊是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;RouterLink&gt;</code>，入口/出口是关键路由，关键路径是用户主流程。出 bug 时你也一样会先打一张「哪些页面可达、哪些是死链」的图来排查。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">BfsFarthest</code> 与 <code class="bg-teal-100 px-1 rounded text-xs font-mono">BfsPath</code> 就是 Go 后端写服务拓扑/依赖图时的两次 BFS：一次找最远节点（图直径近似），一次求最短路径。房间图的连通性检查，等价于微服务启动时校验依赖图没有孤立节点。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          房间图上的玩法布置：刷怪/宝箱/入口出口/关键路径
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          地图只是骨架，<strong>房间图才是玩法决策的数据源</strong>。推荐按下面的顺序做后处理，每一步都依赖上一步的图结构：
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600"><strong>选入口与出口</strong>：从任意房间出发做 BFS 得到最远房 A，再从 A 做 BFS 得到最远房 B；取 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">A→B</code> 为关键路径。两次 BFS 是求树/图直径的经典近似（树上精确）。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600"><strong>标记主线房间</strong>：关键路径上的房间 difficulty = 路径位置 / 路径长度，Boss 放出口前一间，钥匙/机关按顺序分布。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600"><strong>支线奖励</strong>：不在关键路径上的房间按「离主路径每远一步，奖励档次 +1」分配宝箱/精英怪，鼓励探索但不卡主线。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600"><strong>刷怪点落在可走格</strong>：在房间内随机取格，必须满足该房间地板且离所有门/走廊口 ≥ 2 格；否则玩家一进门就被贴脸。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600"><strong>校验可达</strong>：所有刷怪点、宝箱、出口从入口出发做一次 BFS 都可达；校验失败就丢弃并重生成。</div></li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="roomGraphDiagram" title="🗺️ 房间图与关键路径示意" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果是 Godot 项目，装配阶段只需要把这些数据转成节点：在房间中心 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate&lt;PackedScene&gt;()</code> 刷怪/宝箱，
          入口房设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code> 出生点，出口房挂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> 触发器即可。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>关键路径筛选用 <strong>BFS</strong> 就够了，因为每条走廊/每扇门成本相同；只有当你给走廊加上「陷阱/长度/风险」权重时，才需要换成 Dijkstra 或 A*。不要一上来就上加权最短路，先把房间图建对更重要。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「生成网格」「构建房间图」「布置玩法」拆成三个纯函数，中间只通过 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">DungeonData</code> 结构体传递。这样你可以用固定种子做快照测试，单测房间图的可达性与关键路径长度，而不是去肉眼比对像素图。</p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          三种方法对比与选型
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">BSP</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Cellular Automata</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机房间 + 走廊</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">观感</td><td class="px-4 py-2 border border-slate-200">规整、对称</td><td class="px-4 py-2 border border-slate-200">天然洞穴</td><td class="px-4 py-2 border border-slate-200">人工地牢/地牢肉鸽</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">房间概念</td><td class="px-4 py-2 border border-slate-200">天然有（叶子）</td><td class="px-4 py-2 border border-slate-200">弱（需后处理分块）</td><td class="px-4 py-2 border border-slate-200">天然有</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">连通性</td><td class="px-4 py-2 border border-slate-200">树结构保证</td><td class="px-4 py-2 border border-slate-200">需连通修补</td><td class="px-4 py-2 border border-slate-200">需显式连边</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">房间图</td><td class="px-4 py-2 border border-slate-200">可直接从树得到</td><td class="px-4 py-2 border border-slate-200">几乎无</td><td class="px-4 py-2 border border-slate-200">核心产物</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">难度曲线控制</td><td class="px-4 py-2 border border-slate-200">中</td><td class="px-4 py-2 border border-slate-200">低</td><td class="px-4 py-2 border border-slate-200">高</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">实现复杂度</td><td class="px-4 py-2 border border-slate-200">中（递归）</td><td class="px-4 py-2 border border-slate-200">低（局部规则）</td><td class="px-4 py-2 border border-slate-200">中（图+BFS）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">典型游戏</td><td class="px-4 py-2 border border-slate-200">传统 RPG 地牢</td><td class="px-4 py-2 border border-slate-200">洞穴探索类</td><td class="px-4 py-2 border border-slate-200">Roguelike / 地牢逃脱</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>战斗型地牢、需要门/锁/房间奖励</strong> → 优先「随机房间 + 走廊」或 BSP，把房间图作为唯一玩法数据源。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>探索型洞穴、昆虫/怪物巢穴</strong> → CA，接受不规则形状，前置连通性修补与面积校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>混合关卡</strong> → 外层用房间图，单个房间内部用 CA 或小型 BSP 生成细节（如洞穴房间、遗迹房间）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>需要严格关卡设计</strong>（数量固定、固定种子） → 生成后加校验 + 重试，宁可多试几次也别把坏地图推到玩家面前。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            选生成算法像选做房子的方式：BSP 是标准商品房（方正、好装修、好卖），CA 是天然溶洞/树屋（好玩但水电难走），随机房间是自建别墅群（自由度高，但需要自己拉管线——房间图）。</p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>

        <div class="mb-4">
          <Code language="text" :code="pitfallsText" title="🚫 地牢生成五大坑" :hiddenToolbar="true" />
        </div>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600"><strong>区域太小</strong>：BSP 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">minLeafSize</code> 配得过大，切不动也放不下最小房间（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roomMin &gt; minLeafSize - 2*padding</code>），叶子全空 → 没有房间或只有一两个房间。校验：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roomMin + 2*padding + 2*splitMargin &lt;= minLeafSize * 2</code> 关系要对。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600"><strong>孤立区域</strong>：CA 留下小洞、随机房间忘了连最后一间、BSP 某个叶子没房间导致树连不上。统一用 BFS 连通分量检查，只保留/连通能到达入口的分量。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600"><strong>出生点被堵</strong>：入口选在墙里、门被宝箱/刷怪点占住、房间只有一个出口且被怪物堵死。做法：把出生点限制在入口房中心，所有实体放置避开门口 2 格；生成后再从出生点跑一次「不穿墙、不穿实体」的可达性检查。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600"><strong>种子未固定</strong>：用了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Random()</code>（或静态全局 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random.Shared</code>）而没有把种子保存下来，导致「同一层重进变了」「bug 无法复现」。所有随机源必须由上层传入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random rng</code>，并把种子写进存档与日志。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-amber-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600"><strong>边界没有墙 / 门没对齐</strong>：玩家能从地图边缘走出去，或走廊与房间只擦到角（对角线连接、角色过不去）。固定地图外围一圈为墙，连接时用正交 L 形并让走廊真正进入房间内部 ≥ 1 格。</div></li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="validateCode" title="DungeonValidator.cs（生成后自检）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：生成失败必须触发重试或降级</strong><br/>
            参数极端时（房间太大、地图太小、<code class="bg-amber-100 px-1 rounded text-xs font-mono">fillPercent</code> 过高）单次生成可能不满足约束。给生成器一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">maxAttempts</code>（如 20 次），每次从同一基种子派生出新种子，全部失败则回退到保底布局，而不是返回空地图让游戏崩溃。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            「固定种子 + 校验重试」很像 SSR 的 hydration 校验：输出不能被外部随机时间/无序遍历污染，否则客户端和服务端渲染结果对不上。生成器里凡是依赖 <code class="bg-purple-100 px-1 rounded text-xs font-mono">HashSet/Dictionary</code> 迭代顺序的地方，也要注意别让顺序影响结果（C# 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Dictionary</code> 插入顺序通常稳定，但跨运行不保证，关键流程最好用 List）。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            传 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Random rng</code> 而不是全局随机源，跟 Go 里不直接调用全局 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand.Intn</code>，而是注入 <code class="bg-teal-100 px-1 rounded text-xs font-mono">*rand.Rand</code>（或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.NewSource(seed)</code>）一个道理：可测试、可复现、并发互不干扰。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调参时做一个调试可视化：用不同颜色画出房间矩形、叶子边界、房间图边和关键路径。95% 的「生成怪怪的」问题一眼就能从这张调试图看出来，比读代码快得多。</p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>BSP</strong>：递归二分矩形 → 叶子放房间 → 树自底向上连 L 形走廊；房间规整、天然连通，适合传统 RPG 地牢。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CA</strong>：随机噪声 + 4-5 规则平滑迭代 + 连通性修补；有机洞穴感，必须做面积占比与最大连通分量校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>随机房间 + 走廊</strong>：拒绝采样放房间 → 最近邻/最小生成树连走廊 → BFS 找入口出口与关键路径；房间图驱动刷怪、宝箱与难度曲线。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>所有生成器的底线</strong>：种子必须固定并可存档；生成后做可达性校验；失败要重试或降级；玩法数据全部挂在房间图上。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="bash" :code="runTerminal" title="📟 运行示例" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把生成器写成「输入 seed + 配置 → 输出 DungeonData（网格 + 房间 + 图 + 标注）」的纯函数，不直接创建 Godot 节点。这样你可以在控制台单测生成、在编辑器里可视化调试、在游戏里用同一份数据实例化场景——同一套算法，三个使用入口。</p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          下一节我们进入<strong>波函数坍缩 WFC</strong>：不再先生成房间再摆细节，而是直接从图块之间的局部约束出发，让整张地图「坍缩」成一张自洽的图案。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-3-maze'" text="← 上一节：迷宫生成" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-5-wfc'" text="下一节：波函数坍缩 WFC →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "地牢生成概览" },
  { id: "sec-2", name: "BSP 空间切分" },
  { id: "sec-3", name: "示例：BSP 地牢" },
  { id: "sec-4", name: "元胞自动机洞穴" },
  { id: "sec-5", name: "示例：CA 洞穴" },
  { id: "sec-6", name: "示例：随机房间连接" },
  { id: "sec-7", name: "房间图与玩法布置" },
  { id: "sec-8", name: "三种方法对比选型" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const pipelineDiagram = `输入：width, height, seed
  │
  ├─ 方法 A：BSP 递归二分 ──→ 叶子房间 ──→ 树边连走廊
  ├─ 方法 B：CA 噪声+迭代 ──→ 连通分量修补 ──→ 洞穴网格
  └─ 方法 C：拒绝采样房间 ──→ 连走廊 ──→ 邻接表
  │
  ▼
DungeonData { Grid[], Rooms[], Graph, Entrance, Exit, KeyPath, Spawns[], Chests[] }
  │
  ▼
校验（可达性 / 面积 / 边界）──失败──→ 换派生种子重试`

const bspDiagram = `初始区域 (0,0)-(47,31)
┌──────────────────────────────┐
│              │               │
│   [房间 0]   │   [房间 1]    │   ← 第一次竖直切分
│       ●──────┼────●          │   ← 内部节点连接左右子树
│              │               │
├──────────────┼───────────────┤
│      ┌───────┴──────┐        │   ← 第二次水平切分
│      │  [房间 2]     │        │
│      │      ●────────┼──●     │   ← 叶子房间中心之间 L 形走廊
└──────┴──────────────┴────────┘
每个「●」= 房间中心，每条连线 = 水平段 + 竖直段`

const caCode = `using System;
using System.Collections.Generic;

public class CaveGenerator
{
    public const char Wall = '#';
    public const char Floor = '.';

    private readonly int _w, _h;
    private readonly Random _rng;
    private char[,] _map;

    public CaveGenerator(int w, int h, int seed)
    {
        _w = w;
        _h = h;
        _rng = new Random(seed);
        _map = new char[_w, _h];
    }

    public char[,] Generate(double fillPercent = 0.45, int iterations = 5)
    {
        // 1. 随机噪声初始化
        for (int x = 0; x < _w; x++)
            for (int y = 0; y < _h; y++)
                _map[x, y] = _rng.NextDouble() < fillPercent ? Wall : Floor;

        // 2. 4-5 规则平滑迭代（双缓冲）
        for (int i = 0; i < iterations; i++)
            Smooth();

        // 3. 边界硬化为墙
        for (int x = 0; x < _w; x++) { _map[x, 0] = Wall; _map[x, _h - 1] = Wall; }
        for (int y = 0; y < _h; y++) { _map[0, y] = Wall; _map[_w - 1, y] = Wall; }

        // 4. 连通性修补
        RepairConnectivity();
        return _map;
    }

    private void Smooth()
    {
        char[,] next = new char[_w, _h];
        for (int x = 0; x < _w; x++)
        {
            for (int y = 0; y < _h; y++)
            {
                int wallCount = CountWallsIncludingSelf(x, y);
                // 4-5 规则：>=5 墙、<=3 地面、==4 保持
                if (wallCount > 4) next[x, y] = Wall;
                else if (wallCount < 4) next[x, y] = Floor;
                else next[x, y] = _map[x, y];
            }
        }
        _map = next;
    }

    private int CountWallsIncludingSelf(int cx, int cy)
    {
        int count = 0;
        for (int dx = -1; dx <= 1; dx++)
            for (int dy = -1; dy <= 1; dy++)
            {
                int nx = cx + dx, ny = cy + dy;
                if (nx < 0 || ny < 0 || nx >= _w || ny >= _h) count++; // 越界算墙
                else if (_map[nx, ny] == Wall) count++;
            }
        return count;
    }

    private void RepairConnectivity()
    {
        int[,] comp = new int[_w, _h];
        var components = new List<List<(int x, int y)>>();

        for (int x = 0; x < _w; x++)
        {
            for (int y = 0; y < _h; y++)
            {
                if (_map[x, y] != Floor || comp[x, y] != 0) continue;
                int id = components.Count + 1;
                var cells = FloodFill(x, y, id, comp);
                components.Add(cells);
            }
        }
        if (components.Count <= 1) return;

        // 找最大分量
        int mainIdx = 0;
        for (int i = 1; i < components.Count; i++)
            if (components[i].Count > components[mainIdx].Count) mainIdx = i;

        // 其余小分量：填墙，或凿一条通道连到主分量
        for (int i = 0; i < components.Count; i++)
        {
            if (i == mainIdx) continue;
            var small = components[i];
            // 找出小分量与主分量距离最近的一对点
            (int x, int y) a = small[0], b = components[mainIdx][0];
            int best = int.MaxValue;
            foreach (var p in small)
            {
                foreach (var q in components[mainIdx])
                {
                    int d = Math.Abs(p.x - q.x) + Math.Abs(p.y - q.y);
                    if (d < best) { best = d; a = p; b = q; }
                }
            }
            CarveCorridor(a.x, a.y, b.x, b.y);
        }
    }

    private List<(int x, int y)> FloodFill(int sx, int sy, int id, int[,] comp)
    {
        var result = new List<(int x, int y)>();
        var queue = new Queue<(int x, int y)>();
        queue.Enqueue((sx, sy));
        comp[sx, sy] = id;
        int[] dxs = { 1, -1, 0, 0 };
        int[] dys = { 0, 0, 1, -1 };

        while (queue.Count > 0)
        {
            var (x, y) = queue.Dequeue();
            result.Add((x, y));
            for (int k = 0; k < 4; k++)
            {
                int nx = x + dxs[k], ny = y + dys[k];
                if (nx < 1 || ny < 1 || nx >= _w - 1 || ny >= _h - 1) continue;
                if (_map[nx, ny] != Floor || comp[nx, ny] != 0) continue;
                comp[nx, ny] = id;
                queue.Enqueue((nx, ny));
            }
        }
        return result;
    }

    private void CarveCorridor(int x1, int y1, int x2, int y2)
    {
        // 简单 L 形：先水平再竖直
        for (int x = Math.Min(x1, x2); x <= Math.Max(x1, x2); x++)
            if (InBounds(x, y1)) _map[x, y1] = Floor;
        for (int y = Math.Min(y1, y2); y <= Math.Max(y1, y2); y++)
            if (InBounds(x2, y)) _map[x2, y] = Floor;
    }

    private bool InBounds(int x, int y) => x > 0 && y > 0 && x < _w - 1 && y < _h - 1;

    public static void Main()
    {
        var gen = new CaveGenerator(48, 24, seed: 42);
        var map = gen.Generate(fillPercent: 0.45, iterations: 5);

        for (int y = 0; y < 24; y++)
        {
            var row = new System.Text.StringBuilder();
            for (int x = 0; x < 48; x++) row.Append(map[x, y]);
            Console.WriteLine(row.ToString());
        }
    }
}`

const caOutput = `输出示意（48x24 洞穴，5 轮迭代 + 小洞已修补）：
################################################
###.......###########.....#####################
##.........###..........##....#####....########
##..........##...........##.............########
###..........................###........########
####......####.....###.......####......########
####.....######..............#######...########
###......#####.......##.......####........#####
###.......###........##........##.........####
####..............#####...................#####
#####......##.....#####........##..........####
######....###......###........##......##....###
#######...##..................##......###....##
########...............................##....###
#########......###########............###....###
#########.....#############.........#####...###
##########.....###########.........######...###
###########........................######....###
############....########..........######....####
#############...########.......#######....#####
###############.......#.......########....#####
################.............#########...######
################################################`

const roomsCode = `using System;
using System.Collections.Generic;
using System.Text;

public class Room
{
    public int Id;
    public int X, Y, W, H;          // 左上角与尺寸
    public bool IsMainPath;         // 是否在入口-出口关键路径上
    public List<(int x, int y)> Spawns = new();
    public bool HasChest;

    public (int x, int y) Center => (X + W / 2, Y + H / 2);
    public bool Intersects(Room o, int margin = 2) =>
        X - margin < o.X + o.W && X + W + margin > o.X &&
        Y - margin < o.Y + o.H && Y + H + margin > o.Y;
}

public class RoomDungeon
{
    public const char Wall = '#', Floor = '.', Corridor = '+';
    public const char EntranceChar = 'S', ExitChar = 'E', SpawnChar = 'M', ChestChar = '$';

    private readonly int _w, _h;
    private readonly Random _rng;
    private char[,] _map;
    public List<Room> Rooms = new();
    public List<int>[] Graph = Array.Empty<List<int>>(); // 房间图邻接表

    public RoomDungeon(int w, int h, int seed)
    {
        _w = w; _h = h; _rng = new Random(seed);
        _map = new char[_w, _h];
    }

    public void Generate(int targetRooms = 10)
    {
        for (int x = 0; x < _w; x++)
            for (int y = 0; y < _h; y++) _map[x, y] = Wall;

        // 1. 拒绝采样放房间
        int attempts = 0;
        while (Rooms.Count < targetRooms && attempts < targetRooms * 50)
        {
            attempts++;
            int w = _rng.Next(5, 11);
            int h = _rng.Next(5, 9);
            int x = _rng.Next(2, _w - w - 3);
            int y = _rng.Next(2, _h - h - 3);
            var r = new Room { Id = Rooms.Count, X = x, Y = y, W = w, H = h };
            bool overlap = false;
            foreach (var other in Rooms)
                if (r.Intersects(other, margin: 2)) { overlap = true; break; }
            if (overlap) continue;
            Rooms.Add(r);
            CarveRoom(r);
        }

        // 2. 最近邻连边（每间房连到最近的、尚未连过的房）
        Graph = new List<int>[Rooms.Count];
        for (int i = 0; i < Rooms.Count; i++) Graph[i] = new List<int>();
        var connected = new HashSet<int> { 0 };
        while (connected.Count < Rooms.Count)
        {
            int bestA = -1, bestB = -1, bestD = int.MaxValue;
            foreach (int a in connected)
            {
                for (int b = 0; b < Rooms.Count; b++)
                {
                    if (connected.Contains(b)) continue;
                    int d = Manhattan(Rooms[a].Center, Rooms[b].Center);
                    if (d < bestD) { bestD = d; bestA = a; bestB = b; }
                }
            }
            AddEdge(bestA, bestB);
            connected.Add(bestB);
        }
        // 额外加 1~2 条环路，避免全是树、探索路线太线性
        for (int k = 0; k < 2; k++)
        {
            int a = _rng.Next(Rooms.Count), b = _rng.Next(Rooms.Count);
            if (a != b && !Graph[a].Contains(b)) AddEdge(a, b);
        }

        // 3. 图直径找入口/出口，BFS 求关键路径
        var (farA, _) = BfsFarthest(0);
        var (farB, prev) = BfsFarthest(farA);
        int entrance = farA, exit = farB;
        var path = new List<int>();
        for (int cur = exit; cur != -1; cur = prev[cur]) path.Add(cur);
        path.Reverse();
        foreach (int id in path) Rooms[id].IsMainPath = true;

        // 4. 布置玩法：入口/出口/刷怪/宝箱
        var rStart = Rooms[entrance];
        var rEnd = Rooms[exit];
        _map[rStart.Center.x, rStart.Center.y] = EntranceChar;
        _map[rEnd.Center.x, rEnd.Center.y] = ExitChar;

        foreach (var r in Rooms)
        {
            if (r.Id == entrance || r.Id == exit) continue;
            // 每个房间 0~3 个刷怪点，支线房间略多
            int spawnCount = _rng.Next(0, r.IsMainPath ? 2 : 4);
            for (int i = 0; i < spawnCount; i++)
            {
                var p = RandomFloorInRoom(r);
                if (p == r.Center) continue;
                r.Spawns.Add(p);
                _map[p.x, p.y] = SpawnChar;
            }
            // 支线房 60% 概率放宝箱
            if (!r.IsMainPath && _rng.NextDouble() < 0.6)
            {
                var p = RandomFloorInRoom(r);
                if (p != r.Center) { r.HasChest = true; _map[p.x, p.y] = ChestChar; }
            }
        }
    }

    private (int x, int y) RandomFloorInRoom(Room r)
    {
        int x = _rng.Next(r.X, r.X + r.W);
        int y = _rng.Next(r.Y, r.Y + r.H);
        return (x, y);
    }

    private void CarveRoom(Room r)
    {
        for (int x = r.X; x < r.X + r.W; x++)
            for (int y = r.Y; y < r.Y + r.H; y++) _map[x, y] = Floor;
    }

    private void AddEdge(int a, int b)
    {
        if (!Graph[a].Contains(b)) Graph[a].Add(b);
        if (!Graph[b].Contains(a)) Graph[b].Add(a);
        var (ax, ay) = Rooms[a].Center;
        var (bx, by) = Rooms[b].Center;
        // 2 格宽 L 形走廊
        for (int x = Math.Min(ax, bx); x <= Math.Max(ax, bx); x++)
            for (int dy = 0; dy < 2; dy++) Set(x, ay + dy, Corridor);
        for (int y = Math.Min(ay, by); y <= Math.Max(ay, by); y++)
            for (int dx = 0; dx < 2; dx++) Set(bx + dx, y, Corridor);
    }

    private void Set(int x, int y, char c)
    {
        if (x < 0 || y < 0 || x >= _w || y >= _h) return;
        if (_map[x, y] == Wall) _map[x, y] = c; // 不覆盖已有房间地板
    }

    private static int Manhattan((int x, int y) a, (int x, int y) b) =>
        Math.Abs(a.x - b.x) + Math.Abs(a.y - b.y);

    private (int farthest, int[] prev) BfsFarthest(int start)
    {
        var dist = new int[Rooms.Count];
        var prev = new int[Rooms.Count];
        for (int i = 0; i < Rooms.Count; i++) { dist[i] = -1; prev[i] = -1; }
        var q = new Queue<int>();
        q.Enqueue(start); dist[start] = 0;
        int farthest = start;
        while (q.Count > 0)
        {
            int u = q.Dequeue();
            if (dist[u] > dist[farthest]) farthest = u;
            foreach (int v in Graph[u])
            {
                if (dist[v] != -1) continue;
                dist[v] = dist[u] + 1;
                prev[v] = u;
                q.Enqueue(v);
            }
        }
        return (farthest, prev);
    }

    public void Print()
    {
        for (int y = 0; y < _h; y++)
        {
            var sb = new StringBuilder();
            for (int x = 0; x < _w; x++) sb.Append(_map[x, y]);
            Console.WriteLine(sb.ToString());
        }
        Console.WriteLine("rooms=" + Rooms.Count + ", edges=" + CountEdges());
    }

    private int CountEdges()
    {
        int sum = 0;
        foreach (var list in Graph) sum += list.Count;
        return sum / 2;
    }

    public static void Main()
    {
        var d = new RoomDungeon(52, 28, seed: 42);
        d.Generate(targetRooms: 10);
        d.Print();
    }
}`

const roomsOutput = `输出示意（52x28，10 间房，S 入口 / E 出口 / M 刷怪 / $ 宝箱 / + 走廊）：
####################################################
#########...........################################
#########....M......################################
#########...........#########++++++++++++++++++#####
#########....$..M...#########+.................#####
############++++++++########+...M...M...........####
##################+########+.......$...........####
##########........+.....####+........M..........####
##########...S....+..M..####+++++++++++#############
##########........+.....####+..........#############
###########++++++++########+....M.....##############
#########################+++..........##############
#########.........########+++..........+############
#########..M..$...########+..$...M.....+############
#########.........########+............+############
#########.........########++++++++++++++############
#########.........#####################+############
###########+++++++#####################+############
################+#######################+############
#################+######################+############
##################+##########################......##
###################++++++++++++++++++++++++++...E..##
####################################################`

const roomGraphDiagram = `房间图（节点=房间，边=走廊）：
          R3(宝箱)
           │
   R0 ─── R1 ─── R4 ─── R6 ─── R8
  (S)      │             │       │
           R2 ─── R5 ─── R7 ─── R9(E)
                 │
                R10(Boss?)

BFS 两次求直径：0 → ... → 9，得到关键路径 R0-R1-R4-R6-R8-R9
路径外房间（R2/R3/R5/R7/R10）放支线奖励与精英怪`

const pitfallsText = `[坑 1] 区域太小
  症状：BSP 房间数量远少于预期 / 叶子全空 / 地图大片墙
  排查：打印树深度与叶子数量；确认 minLeafSize >= roomMin + 2*padding + splitMargin
[坑 2] 孤立区域
  症状：玩家永远到不了某个宝箱房 / CA 有封闭小洞
  排查：生成后跑 BFS 连通分量，只允许 1 个分量覆盖全部地面
[坑 3] 出生点被堵
  症状：开局卡在墙里、唯一的门被刷怪点/宝箱挡住
  排查：出生点固定入口房中心；实体距离走廊口 >= 2 格；从出生点做实体避让可达性检查
[坑 4] 种子未固定
  症状：同一关卡重进地图变了 / 测试无法复现
  排查：全项目搜索 new Random() / Random.Shared；统一由 seed 派生并写入存档与日志
[坑 5] 边界 / 门对齐问题
  症状：玩家走出地图、走廊只是对角线擦过房间过不去
  排查：外围一圈强制为墙；走廊 L 形正交且穿入房间内部至少 1 格`

const validateCode = `using System;
using System.Collections.Generic;

public class DungeonValidator
{
    // 从起点做 4 邻域 BFS，检查是否所有目标点都可达
    public static bool AllReachable(char[,] map, (int x, int y) start, IList<(int x, int y)> targets)
    {
        int w = map.GetLength(0), h = map.GetLength(1);
        var visited = new bool[w, h];
        var q = new Queue<(int x, int y)>();
        q.Enqueue(start);
        visited[start.x, start.y] = true;
        int[] dx = { 1, -1, 0, 0 };
        int[] dy = { 0, 0, 1, -1 };

        while (q.Count > 0)
        {
            var (x, y) = q.Dequeue();
            for (int k = 0; k < 4; k++)
            {
                int nx = x + dx[k], ny = y + dy[k];
                if (nx < 0 || ny < 0 || nx >= w || ny >= h) continue;
                if (visited[nx, ny] || map[nx, ny] == '#') continue;
                visited[nx, ny] = true;
                q.Enqueue((nx, ny));
            }
        }

        foreach (var t in targets)
            if (!visited[t.x, t.y]) return false;
        return !visited[start.x, start.y] ? false : visited[start.x, start.y];
    }

    // 检查边界是否全为墙
    public static bool HasSolidBorder(char[,] map)
    {
        int w = map.GetLength(0), h = map.GetLength(1);
        for (int x = 0; x < w; x++)
            if (map[x, 0] != '#' || map[x, h - 1] != '#') return false;
        for (int y = 0; y < h; y++)
            if (map[0, y] != '#' || map[w - 1, y] != '#') return false;
        return true;
    }

    // 重试包装：失败就派生新种子，超过 maxAttempts 返回 null 让上层降级
    public static T GenerateWithRetry<T>(
        int baseSeed, int maxAttempts,
        Func<int, T> generate,
        Func<T, bool> validate)
    {
        var rng = new Random(baseSeed);
        for (int attempt = 0; attempt < maxAttempts; attempt++)
        {
            int seed = rng.Next();
            T result = generate(seed);
            if (validate(result)) return result;
            Console.WriteLine("[retry] seed=" + seed + " rejected, attempt " + (attempt + 1));
        }
        return default(T);
    }
}`

const runTerminal = `# 三个示例都是单文件控制台程序，建一个空目录后直接运行
dotnet new console -n DungeonDemo
cd DungeonDemo
copy ..\\BspDungeon.cs Program.cs
dotnet run

# 换成 CaveGenerator.cs / RoomDungeon.cs 同理（注意保留对应 Main）
# 固定 seed 后输出完全一致，可把输出存成快照做回归测试`

const bspCode = `using System;
using System.Collections.Generic;
using System.Text;

public class Rect
{
    public int X, Y, W, H;
    public Rect(int x, int y, int w, int h) { X = x; Y = y; W = w; H = h; }
    public int Right => X + W;
    public int Bottom => Y + H;
    public int CenterX => X + W / 2;
    public int CenterY => Y + H / 2;
}

public class BspNode
{
    public Rect Area;
    public BspNode Left, Right;
    public Rect Room; // 叶子节点的房间；内部节点为 null
    public BspNode(Rect area) { Area = area; }

    public bool IsLeaf => Left == null && Right == null;
}

public class BspDungeon
{
    public const char Wall = '#', RoomFloor = '.', Corridor = '+';
    private readonly int _w, _h;
    private readonly Random _rng;
    private char[,] _map;
    public List<Rect> Rooms = new();

    private const int MinLeafSize = 12;   // 叶子最小边长
    private const int MaxDepth = 4;       // 最大递归深度
    private const int RoomMin = 5;        // 房间最小边长
    private const int RoomPadding = 2;    // 房间距叶子边缘留白

    public BspDungeon(int w, int h, int seed)
    {
        _w = w; _h = h; _rng = new Random(seed);
        _map = new char[_w, _h];
        for (int x = 0; x < _w; x++)
            for (int y = 0; y < _h; y++) _map[x, y] = Wall;
    }

    public void Generate()
    {
        var root = new BspNode(new Rect(1, 1, _w - 2, _h - 2));
        Split(root, 0);
        PlaceRooms(root);
        Connect(root);
    }

    private void Split(BspNode node, int depth)
    {
        if (depth >= MaxDepth || node.Area.W < MinLeafSize * 2 && node.Area.H < MinLeafSize * 2)
            return; // 到达深度或两面都放不下两个叶子 → 停止切分

        // 宽高差异大时优先切长边，避免切出细长条
        bool splitVertical;
        if (node.Area.W / node.Area.H >= 1.25) splitVertical = true;
        else if (node.Area.H / node.Area.W >= 1.25) splitVertical = false;
        else splitVertical = _rng.Next(2) == 0;

        if (splitVertical && node.Area.W < MinLeafSize * 2) splitVertical = false;
        if (!splitVertical && node.Area.H < MinLeafSize * 2) return; // 两个方向都切不动

        if (splitVertical)
        {
            int cut = _rng.Next(MinLeafSize, node.Area.W - MinLeafSize);
            node.Left = new BspNode(new Rect(node.Area.X, node.Area.Y, cut, node.Area.H));
            node.Right = new BspNode(new Rect(node.Area.X + cut, node.Area.Y, node.Area.W - cut, node.Area.H));
        }
        else
        {
            int cut = _rng.Next(MinLeafSize, node.Area.H - MinLeafSize);
            node.Left = new BspNode(new Rect(node.Area.X, node.Area.Y, node.Area.W, cut));
            node.Right = new BspNode(new Rect(node.Area.X, node.Area.Y + cut, node.Area.W, node.Area.H - cut));
        }

        Split(node.Left, depth + 1);
        Split(node.Right, depth + 1);
    }

    private void PlaceRooms(BspNode node)
    {
        if (!node.IsLeaf)
        {
            PlaceRooms(node.Left);
            PlaceRooms(node.Right);
            return;
        }

        var a = node.Area;
        int maxW = a.W - RoomPadding * 2;
        int maxH = a.H - RoomPadding * 2;
        if (maxW < RoomMin || maxH < RoomMin) return; // 区域太小，放弃放房间

        int rw = _rng.Next(RoomMin, maxW + 1);
        int rh = _rng.Next(RoomMin, maxH + 1);
        int rx = a.X + RoomPadding + _rng.Next(0, maxW - rw + 1);
        int ry = a.Y + RoomPadding + _rng.Next(0, maxH - rh + 1);

        var room = new Rect(rx, ry, rw, rh);
        node.Room = room;
        Rooms.Add(room);
        CarveRoom(room);
    }

    private void Connect(BspNode node)
    {
        if (node.IsLeaf) return;

        Connect(node.Left);
        Connect(node.Right);

        Rect leftRoom = PickRoom(node.Left);
        Rect rightRoom = PickRoom(node.Right);
        if (leftRoom == null || rightRoom == null) return;

        CarveCorridor(leftRoom.CenterX, leftRoom.CenterY, rightRoom.CenterX, rightRoom.CenterY);
    }

    // 递归找子树里任意一个房间（这里取最深的第一个有房间的叶子）
    private Rect PickRoom(BspNode node)
    {
        if (node == null) return null;
        if (node.Room != null) return node.Room;
        return PickRoom(node.Left) ?? PickRoom(node.Right);
    }

    private void CarveRoom(Rect r)
    {
        for (int x = r.X; x < r.Right; x++)
            for (int y = r.Y; y < r.Bottom; y++)
                _map[x, y] = RoomFloor;
    }

    private void CarveCorridor(int x1, int y1, int x2, int y2)
    {
        int minX = Math.Min(x1, x2), maxX = Math.Max(x1, x2);
        int minY = Math.Min(y1, y2), maxY = Math.Max(y1, y2);

        // 2 格宽走廊，水平和竖直各一段
        for (int x = minX; x <= maxX; x++)
            for (int d = 0; d < 2; d++) Set(x, y1 + d, Corridor);
        for (int y = minY; y <= maxY; y++)
            for (int d = 0; d < 2; d++) Set(x2 + d, y, Corridor);
    }

    private void Set(int x, int y, char c)
    {
        if (x < 0 || y < 0 || x >= _w || y >= _h) return;
        if (_map[x, y] == Wall) _map[x, y] = c; // 不覆盖房间地板
    }

    public void Print()
    {
        for (int y = 0; y < _h; y++)
        {
            var sb = new StringBuilder();
            for (int x = 0; x < _w; x++) sb.Append(_map[x, y]);
            Console.WriteLine(sb.ToString());
        }
        Console.WriteLine("rooms=" + Rooms.Count);
    }

    public static void Main()
    {
        var d = new BspDungeon(52, 30, seed: 42);
        d.Generate();
        d.Print();
    }
}`

const bspOutput = `输出示意（52x30，seed=42，裁剪显示）：
# 说明：以下地图每行 52 列，展示的是 BSP 切分后的固定种子结果
####################################################
#...................################################
#...#####....####...##############..........########
#...#...#....#..#...#..............+........########
#...#...+....#..#...+....##########.........########
#...#...#....####...#....#...........++........#####
#...#####...........+....#............##############
#####+++++++++++++++#....#............+#############
#############+......+....+............+#############
#############+......######............+#############
#############+++....######.....+++####+#############
################+...######.....+....+.....##########
################+..............+....++....##########
################+++++...........+....+....##########
################....+..........########....#########
################....+..........########....#########
#######............++..........########....#########
#######............+..........########......########
#######....+++.....+..........#####...........######
#######....+..+....+..........#####...........######
#######....+..+....+..........#####...........######
#######....+..+....#####......#####.....+.....######
#######....++++....#####......#####.....+.....######
#######............#####......#####.....++....######
###############################..............#######
###############################..............#######
########################################################################
rooms=7`

</script>

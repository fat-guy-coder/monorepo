<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">噪声基础：Perlin / Simplex / Value / Cellular</h1>
          <p class="text-sm text-slate-500 mt-1">从「每帧乱跳的随机数」到「连续平滑的随机场」：Value、Perlin、Simplex、Worley 的原理对比，叠加 fBm 分形与域扭曲，再用 Godot FastNoiseLite 落地</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 1/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 随机 vs 噪声 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          随机 vs 噪声：为什么需要「连续」的随机
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面随机算法模块里用的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RNG.Randf()</code> 是<strong>独立同分布</strong>的：每次调用互不相关，
          相邻两次结果可以从 0.01 直接跳到 0.98。把它按像素铺成一张图，得到的是雪花状的<strong>白噪声</strong>——每一格都刺眼，看不出任何结构。
          而游戏里要生成地形、云、木纹、洞穴，需要的是「<strong>相邻位置的值差不多，但整体又不可预测</strong>」的随机场，这就是<strong>噪声（noise）</strong>。
        </p>

        <div class="mb-4">
          <Code language="text" :code="noiseDiagram" title="🧭 两种随机的本质区别" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          噪声有两个关键性质，只要抓住它们，后面所有变体都好理解：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>连续性（smoothness）</strong>：输入坐标挪动一点点，输出也只变化一点点。地形才会是缓坡而不是满屏尖刺。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>确定性（determinism）</strong>：同一个坐标 + 同一个 seed，无论何时、在哪台机器调用，结果都一样。噪声不是「状态机随机数」，而是一个纯函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float Noise(x, y, seed)</code>。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">RNG 随机数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">噪声函数</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">输入</td><td class="px-4 py-2 border border-slate-200">无（内部状态推进）</td><td class="px-4 py-2 border border-slate-200">空间坐标 + 种子</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">相邻输出</td><td class="px-4 py-2 border border-slate-200">毫无关系</td><td class="px-4 py-2 border border-slate-200">平滑过渡</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">重复查询同一点</td><td class="px-4 py-2 border border-slate-200">得到新值</td><td class="px-4 py-2 border border-slate-200">得到同一个值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</td><td class="px-4 py-2 border border-slate-200">暴击判定、刷怪时机</td><td class="px-4 py-2 border border-slate-200">地形高度、纹理、云、洞穴</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            白噪声像<strong>电视没信号时的雪花</strong>——每颗像素随机跳，眼睛找不到结构；噪声像<strong>起伏的沙丘</strong>——站上去每一步高度都在变，
            但相邻两步差距很小，整体是平滑起伏的。你想要的是「可预测地不可预测」的沙丘，而不是雪花。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 就是白噪声——逐次调用互不相干；
            而噪声更像 CSS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">radial-gradient</code> 或 SVG 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">feTurbulence</code>：
            它是坐标的<strong>纯函数</strong>，同一位置永远算出同一像素，且相邻像素平滑过渡。甚至可以把噪声看成「会记住空间位置的随机数」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            RNG 像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand.Rand</code> 的流式状态：每次 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Intn()</code> 推进内部状态；
            噪声像用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">hash(seed, x, y)</code> 做的一致性哈希——相同 key 永远映射到相同桶，且相邻 key 经插值后变化平缓。
            它没有状态，天然可复现、可并行、可随时对任意坐标随机访问。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>噪声的输出通常归一化到 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[-1, 1]</code>（Perlin/Simplex）或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[0, 1]</code>（Value/Cellular）。
            做地形高度、贴图亮度前记得用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">n * 0.5 + 0.5</code> 或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Mathf.Remap</code> 搬到需要区间，后面示例会反复强调。</p>
        </aside>
      </section>

      <!-- 2. Value Noise -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Value Noise：给晶格随机值，再平滑插值
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Value Noise 是最直观的一种噪声：把平面切成边长 1 的<strong>晶格（lattice）</strong>，在每个整数格点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(ix, iy)</code> 上用哈希生成一个随机值（比如 0~1），
          格点之间的点则用周围 4 个格点的值做<strong>双线性插值</strong>。问题在于：如果直接用线性插值，晶格边界处会出现可见的「折痕」（一阶导数不连续），
          所以通常用 <strong>smoothstep 曲线</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">t*t*(3-2t)</code>（或 quintic <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">6t^5-15t^4+10t^3</code>）先把插值参数「抹圆」，再插值。
        </p>

        <div class="mb-4">
          <Code language="text" :code="valueNoiseDiagram" title="🧭 Value Noise 四步流程" :hiddenToolbar="true" />
        </div>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>定位晶格</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ix = floor(x)</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fx = x - ix</code> 得到格内偏移 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fx, fy ∈ [0, 1)</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>取四角随机值</strong>：对四个整数格点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(ix, iy) (ix+1, iy) (ix, iy+1) (ix+1, iy+1)</code> 分别哈希得到一个值。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>平滑权重</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">u = Smooth(fx)</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v = Smooth(fy)</code>，避免边界折痕。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>双线性混合</strong>：先沿 x 混上下两条边，再沿 y 混结果：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lerp(lerp(a,b,u), lerp(c,d,u), v)</code>。</span> </li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">输出范围</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[0, 1]</code>（格点值本身在 0~1）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">计算量</td><td class="px-4 py-2 border border-slate-200">很小：4 次哈希 + 插值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">视觉缺点</td><td class="px-4 py-2 border border-slate-200">有「块状/平台」感，极值都出现在格点上，看起来偏方</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</td><td class="px-4 py-2 border border-slate-200">快速原型、像素风抖动、低成本高度图</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Value Noise 就像给 Canvas 每个 8×8 网格顶点随机涂一个亮度，再对着网格做<strong>平滑缩放（bilinear sampling）</strong>——
            很接近图像处理里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ctx.drawImage(img, ..., ctx.imageSmoothingEnabled = true)</code>：
            先把少量随机像素放大，再让浏览器帮你插值，天然得到柔和过渡。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            「格点哈希 + 插值」很像 Go 里为每个整数分片算一个伪随机数，再做 <strong>consistent hashing 邻接插值</strong>：
            空间换成了 hash ring，值域平滑。而且因为每个格点只依赖 <code class="bg-teal-100 px-1 rounded text-xs font-mono">hash(seed, ix, iy)</code>，
            不需要保存整张表，任意坐标都能 O(1) 即时算出——像无状态服务，横向扩展零成本。
          </p>
        </aside>
      </section>

      <!-- 3. Perlin -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Perlin Noise：晶格存梯度，点乘后再插值
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Perlin 由 Ken Perlin 在 1983 年为电影《电子世界争霸战》特效发明（后获奥斯卡技术奖）。它和 Value Noise 的结构一模一样——仍是划分晶格、仍是在四角取值、仍是平滑插值——
          唯一但关键的区别是：<strong>晶格上存的不是「值」，而是一个方向向量（梯度）</strong>。
          要计算某个点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">p</code> 的噪声值，先从 p 指向四个角点，得到四个距离向量 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">d = p - corner</code>，
          再与每个角点的梯度做<strong>点乘</strong>，最后用平滑权重混合四个点乘结果。
        </p>

        <div class="mb-4">
          <Code language="text" :code="perlinDiagram" title="🧭 Perlin Noise 一步计算分解" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么点乘？</strong>梯度代表「这个格子最想往哪个方向涨」。距离向量与梯度同向时点积为正，反向时为负；离角点越远幅值越大。于是每个角点都会「推动」附近的数值形成斜坡。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么更自然？</strong>格点处距离为 0，点积为 0——噪声恰好在格点经过 0，整体分布对称、连续，不像 Value Noise 那样停留在某个随机高度，因此没有明显的方块感。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>2D 公式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">n = lerp(lerp(dot(g00, d00), dot(g10, d10), u), lerp(dot(g01, d01), dot(g11, d11), u), v)</code>，其中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">u = Fade(fx), v = Fade(fy)</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Fade(t) = 6t^5 - 15t^4 + 10t^3</code>。输出约在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[-0.7, 0.7]</code>，工程上常乘 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1.414</code> 或用 Simplex 的近似范围。</span> </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Value Noise 像在四个角各放一个<strong>水龙头</strong>，只控制出水量（水位高低），房间中间的水位按距离加权平均；
            Perlin 像在每个角放一只<strong>吹风机</strong>，控制的是风向和风力，房间中央感受到的是四个吹风机吹出的风叠加。
            后者自然多了弧度，不会在角落形成尖顶或平台。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Perlin 的输出不是严格 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[-1, 1]</code></strong><br/>
            2D 下理论范围约为 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[-0.707, 0.707]</code>，3D 更低。如果直接拿 <code class="bg-amber-100 px-1 rounded text-xs font-mono">n * 0.5 + 0.5</code> 当 0~1，会发现结果永远挤在 0.15~0.85 附近，地形对比度很差。
            正确做法是乘以归一化系数（约 1.414 / 1.155），或干脆改用 Simplex/FastNoiseLite 并按其文档范围处理。
          </p>
        </aside>
      </section>

      <!-- 4. Simplex 与对比 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Simplex Noise 与四类噪声对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Perlin 在 2D 上每点要采样 4 个角点，3D 要 8 个，4D 要 16 个——维度越高越贵；而且它的晶格是正方形，「0 值线」沿着网格分布，超低对比度时能看出横竖对齐的<strong>轴向伪影</strong>。
          2001 年 Ken Perlin 推出 <strong>Simplex Noise</strong>：把平面切成<strong>等边三角形（单形 simplex）</strong>而不是正方形。
          2D 单形是三角形，每个点只需考虑 3 个顶点（3D 是四面体 4 个顶点，4D 是 5 个），计算量随维度线性增长而不是指数增长；三角晶格也更接近各向同性，轴向伪影更轻。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实现上，Simplex 先把输入坐标通过<strong>斜切变换（skew）</strong>映射到「单形网格」坐标，确定落在哪个三角形里，再对 3 个顶点分别取梯度、点乘、用径向衰减核
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(0.5 - d^2)^4</code> 加权求和。公式稍复杂但思路和 Perlin 一样：<strong>角点梯度 · 距离点乘 · 平滑加权</strong>。
          现代引擎的 <strong>OpenSimplex / FastNoiseLite 的 OpenSimplex2</strong> 就是其改良版（避免专利且伪影更少），Godot 默认内置的 FastNoiseLite 可以直接选。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">晶格上存什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2D 采样点数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">输出范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点 / 伪影</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Value</td><td class="px-4 py-2 border border-slate-200">随机标量</td><td class="px-4 py-2 border border-slate-200">4</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[0,1]</code></td><td class="px-4 py-2 border border-slate-200">块状/平台感，有网格对齐倾向</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Perlin</td><td class="px-4 py-2 border border-slate-200">随机梯度向量</td><td class="px-4 py-2 border border-slate-200">4</td><td class="px-4 py-2 border border-slate-200">约 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[-0.7,0.7]</code></td><td class="px-4 py-2 border border-slate-200">自然，「方格子」轴向伪影</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Simplex</td><td class="px-4 py-2 border border-slate-200">三角形/单形顶点梯度</td><td class="px-4 py-2 border border-slate-200">3</td><td class="px-4 py-2 border border-slate-200">约 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[-1,1]</code></td><td class="px-4 py-2 border border-slate-200">高维更省、各向同性好，公式复杂</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Cellular/Worley</td><td class="px-4 py-2 border border-slate-200">每格一个特征点</td><td class="px-4 py-2 border border-slate-200">周围 3×3 共 9 格</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[0, ~1.4]</code></td><td class="px-4 py-2 border border-slate-200">细胞/裂纹/斑点感，非平滑波</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            选噪声类型像选 <strong>CSS 渐变类型</strong>：Value 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">linear-gradient</code> 的色带（有块面）；
            Perlin 像多段 <code class="bg-purple-100 px-1 rounded text-xs font-mono">radial-gradient</code> 叠加（柔和但受网格影响）；
            Simplex 像用 Canvas 画<strong>三角网格</strong>再插值（更均匀，CPU 更省）；Worley 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">repeating-radial-gradient</code>——它不是波，而是一堆圆心之间的距离场。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Perlin → Simplex 的优化很像 Go 里把<strong>固定正方形的二维遍历</strong>换成<strong>三角形/蜂窝分片</strong>：
            每点需要访问的邻居从 <code class="bg-teal-100 px-1 rounded text-xs font-mono">2^N</code> 个降到 <code class="bg-teal-100 px-1 rounded text-xs font-mono">N+1</code> 个，维度越高越明显——类比缓存局部性与分片边界。
            而 Value/Perlin 全都能写成无状态纯函数，像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func Noise(x, y float64) float64</code>，天然并发安全。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写游戏时<strong>不要自己从零实现 Simplex/OpenSimplex</strong>——公式里的斜切常数和衰减核很容易写错，
            在 Godot 里直接用内置 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">FastNoiseLite</code>，按需要切换 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Simplex</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">OpenSimplex2</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Perlin</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Cellular</code> 即可，性能由 C++ 实现。
          </p>
        </aside>
      </section>

      <!-- 5. Cellular / Worley -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Cellular / Worley Noise：F1、F2 与细胞感
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前三类噪声都在描述「平滑起伏的波浪」；<strong>Worley Noise（又被称作 Cellular Noise）</strong>走的是另一条路：
          把平面切成晶格，每个格子里随机放一个<strong>特征点（feature point）</strong>。对于任意查询点 p，去找它周围 3×3 共 9 个格子里的特征点，量出距离：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>F1</strong>：到<strong>最近</strong>特征点的距离。输出像一颗颗「绒球」/细胞核，中心为 0、边界变大。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>F2</strong>：到<strong>第二近</strong>特征点的距离。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>F2 − F1</strong>：在「两个特征点势力范围交界处」为 0，越靠近某个特征点越大——反过来看就是<strong>细胞壁/裂纹</strong>，做洞穴、石砖、龟裂、魔法护盾、生物细胞都极好用。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="worleyDiagram" title="🧭 Worley：F1 / F2 / F2-F1 的视觉含义" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">输出</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">F1</td><td class="px-4 py-2 border border-slate-200">最近细胞核距离</td><td class="px-4 py-2 border border-slate-200">斑点纹理、细胞、陨石坑、泡泡</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">F2</td><td class="px-4 py-2 border border-slate-200">第二近距离</td><td class="px-4 py-2 border border-slate-200">细胞大小/密度判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">F2 − F1（或 F1−F2）</td><td class="px-4 py-2 border border-slate-200">到细胞边界的距离</td><td class="px-4 py-2 border border-slate-200">洞穴壁、龟裂纹、碎石缝隙、叶脉</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">细胞 ID / 值</td><td class="px-4 py-2 border border-slate-200">每个特征点再哈希一个值</td><td class="px-4 py-2 border border-slate-200">随机色块、不同房间类型、地砖花色</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          工程细节：查询点的 3×3 邻域已经足够，因为最近的两个特征点不可能跳过一整格相邻格子；距离度量可用欧氏距离或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">F1 - F2</code> 差值。
          FastNoiseLite 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cellular</code> 类型还支持选择返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Distance</code>（F1）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Distance2</code>（F2）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Distance2Sub</code>（F2−F1）等。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Worley 就像同时向田地里扔很多颗石子：<strong>F1</strong> 是离你最近的那颗石子有多远；<strong>F2</strong> 是第二近的石子有多远；
            <strong>F2 − F1</strong> 在两颗石子势力的分界线上为 0，远离边界就正得越多。沿「F2 − F1 接近 0」的线描出来，就是田地被石子的势力范围切出的一道道「田埂」。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            页面里的<strong>Voronoi 图 / 最近外卖站点划分</strong>就是 Worley 的几何本体：每个点归属最近站点，F1 是配送距离，F2−F1 是站点边界。
            Canvas 里很多人用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">d3-delaunay</code> 或手写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.hypot</code> 遍历近邻点来画细胞——和游戏里每像素查 3×3 邻域是同一招。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Worley 的「3×3 邻域找最近两个点」类似 Go 里做<strong>空间最近邻</strong>（GeoHash / 网格分桶）：先按格子分桶，
            查询时只扫周围 9 个桶而不是全量点集，把 O(N) 降到固定常数。每个特征点独立哈希，天然可分片、可缓存。
          </p>
        </aside>
      </section>

      <!-- 6. 分形、域扭曲、tileable -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          分形：fBm、octave、lacunarity、gain，以及域扭曲与平铺
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          单层 Perlin/Simplex 只是「一团平滑的云」，细节不够。真实山脉、海岸线、云层都是<strong>自相似分形</strong>：大轮廓里套中小轮廓，中小轮廓里再套小细节。
          <strong>fBm（fractional Brownian motion，分形布朗运动）</strong>就是把多层不同频率的噪声叠起来：
          每一层叫一个 <strong>octave（八度）</strong>，每升一层，<strong>频率乘以 lacunarity（通常 2.0）</strong>、<strong>振幅乘以 gain（通常 0.5）</strong>。
        </p>

        <div class="mb-4">
          <Code language="text" :code="fbmFormula" title="🧭 fBm 公式与参数" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常用取值 / 调整效果</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">octaves</td><td class="px-4 py-2 border border-slate-200">叠加层数</td><td class="px-4 py-2 border border-slate-200">4~8。越大细节越多、越贵；地形 5~6 足够</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">lacunarity</td><td class="px-4 py-2 border border-slate-200">每层频率倍率</td><td class="px-4 py-2 border border-slate-200">默认 2.0；调大细节更「碎」，调小更「整」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">gain</td><td class="px-4 py-2 border border-slate-200">每层振幅倍率</td><td class="px-4 py-2 border border-slate-200">默认 0.5；越接近 1 越粗糙（高频更明显），越小越平滑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">frequency</td><td class="px-4 py-2 border border-slate-200">基础频率（缩放）</td><td class="px-4 py-2 border border-slate-200">越大特征越密；地形常用 0.005~0.02</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">seed</td><td class="px-4 py-2 border border-slate-200">随机种子</td><td class="px-4 py-2 border border-slate-200">决定整张图的「长相」，必须可固定</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>归一化</strong>：fBm 的结果范围会随 octaves 变化（振幅和 = 1 + gain + gain² + …）。用下列公式累积后除以振幅总和，才能保证结果仍落在原噪声范围附近：
        </p>
        <div class="mb-4">
          <Code language="text" :code="fbmNormFormula" title="📐 归一化 fBm 伪代码" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">域扭曲（Domain Warping）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把「样本坐标」本身先用噪声推歪，再拿这个歪掉的坐标去采样主噪声：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">q = (x, y) + warp * (noiseA(x,y), noiseB(x,y))</code>，然后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">result = fbm(q)</code>。
          效果是原本规整的云团被揉成漩涡、海岸线变得曲折、岩石有流动感；warp 强度过大则会失去大结构，变成混乱的絮状。Godot 的 FastNoiseLite 没有内置 domain warping，但可以直接对坐标手动偏移后两次采样（也常配合 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite.DomainWarpEnabled</code>，Godot 4.3+ 已内置域扭曲开关）。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">Tileable（无缝平铺）简述</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>周期化（periodic）</strong>：让晶格哈希坐标对周期 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">P</code> 取模，即 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hash(((ix % P) + P) % P, ((iy % P) + P) % P)</code>，左右上下边界自动接上。FastNoiseLite 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetFractalType</code> 之外，C# 侧没有直接的 period 设置时，可对采样坐标做镜像/取模或者用内置的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> 配合自定义周期封装；Cellular 的周期返回也支持。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>四维环形映射（torus）</strong>：把 2D 平铺图像映射到 4D 噪声的环面上采样（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(cos, sin) × (cos, sin)</code>），天然无缝但 4 倍成本，适合做云层/贴图。 </span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>混合边缘（blend）</strong>：生成比需要大一圈的图，首尾 overlap 后用 smoothstep 线性混合。简单通用、适合一次性烘焙贴图。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：fBm 不是「层数越多越好」</strong><br/>
            octaves 每加 1 层就多一次噪声采样；8 层 512×512 的地图只是 200 万次采样尚可，但若在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 每帧整张图重算就会卡成幻灯片。
            而且高频层在地图上可能小于 1 像素，只会造成闪烁噪点。地形 5 层、纹理 4 层左右通常已足够，细节靠域扭曲和着色补。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住这组调参直觉：<strong>frequency 管「多大」</strong>（波长）、<strong>amplitude 管「多高」</strong>（起伏）、<strong>octaves 管「多细」</strong>、<strong>lacunarity 管「细节间隔」</strong>、<strong>gain 管「细节强度」</strong>。
            新手最常见的错误是把 frequency 和 amplitude 同时乱调，结果要么像砂纸要么像一马平川。</p>
        </aside>
      </section>

      <!-- 7. 示例1：手写 Value / Perlin -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          示例1：手写 Value Noise 与 Perlin Noise（C# 控制台可跑）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先不依赖引擎，用纯 C# 写一个极简的 2D Value Noise 与 Perlin Noise，理解每一步在做什么。
          哈希函数把整数坐标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(x, y, seed)</code> 映射成伪随机数；注意必须用<strong>可重复的整数哈希</strong>，不能调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="handwrittenNoiseCode" title="NoiseDemo.cs（纯 .NET 控制台）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（同一行展示 8 个连续采样点，可以看到值平滑变化而不是乱跳）：</p>
        <div class="mb-4">
          <Code language="bash" :code="handwrittenNoiseOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Hash2D</strong>：用大质数乘法 + 异或混合，输出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[0, 1)</code> 的确定性随机值。这是「晶格随机值」的来源。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>ValueNoise</strong>：四角哈希值双线性插值，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Smoothstep</code> 抹平边界；输出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[0,1]</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>PerlinNoise</strong>：角点梯度来自哈希选择 4/8 个方向向量，距离向量与梯度点乘，最后用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Fade</code> 五阶曲线混合；乘以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1.414</code> 后输出约 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[-1,1]</code>。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>手写噪声只用于理解原理。真实项目里请使用引擎内置或成熟库（Godot <code class="bg-emerald-100 px-1 rounded text-xs font-mono">FastNoiseLite</code>、C# 可用的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">FastNoiseLite</code>/SimplexNoise 库）。
            如果要维护自己的实现，务必写好测试：检查<strong>同一输入两次结果相同</strong>、<strong>相邻采样差值有上界</strong>、<strong>输出落在预期范围</strong>。
          </p>
        </aside>
      </section>

      <!-- 8. 示例2：FastNoiseLite -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          示例2：Godot FastNoiseLite 生成高度与生物群系（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 4 内置了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code>（Resource 类型，C# 类名同名），
          支持 Value、Perlin、Simplex、OpenSimplex2、Cellular 等多种噪声，并自带分形叠加。在 C# 里直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new FastNoiseLite()</code> 设置参数，
          然后逐格调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNoise2D(x, y)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNoise3D(x, y, z)</code> 即可。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">参数映射表（Godot 4.4 C#）</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot / Inspector 名称</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 属性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用与常用值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">noise_type</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">NoiseType</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FastNoiseLite.NoiseTypeEnum.Simplex</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">OpenSimplex2</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Perlin</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Value</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Cellular</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">seed</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Seed</code></td><td class="px-4 py-2 border border-slate-200">int，决定地图长相；联机/回放必须同步</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">frequency</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Frequency</code></td><td class="px-4 py-2 border border-slate-200">默认 0.01；值越大特征越密（地形 0.005~0.02）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">fractal_type</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FractalType</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FractalTypeEnum.Fbm</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">None</code> 等</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">fractal_octaves</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FractalOctaves</code></td><td class="px-4 py-2 border border-slate-200">默认 5；地形 4~6</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">fractal_lacunarity</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FractalLacunarity</code></td><td class="px-4 py-2 border border-slate-200">默认 2.0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">fractal_gain</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FractalGain</code></td><td class="px-4 py-2 border border-slate-200">默认 0.5；越接近 1 越粗糙</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">cellular_distance_function</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CellularDistanceFunction</code></td><td class="px-4 py-2 border border-slate-200">Euclidean / Manhattan 等</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">cellular_return_type</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CellularReturnType</code></td><td class="px-4 py-2 border border-slate-200">Distance / Distance2 / Distance2Sub（F2-F1）等</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">domain_warp_enabled</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DomainWarpEnabled</code></td><td class="px-4 py-2 border border-slate-200">Godot 4.3+ 内置域扭曲开关</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面脚本挂在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code> 上，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里生成一张 96×96 的高度/生物群系表，
          并打印一些统计与示例格。它用到的三种噪声各自固定参数，便于比较。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="fastNoiseLiteCode" title="TerrainNoiseSample.cs（Godot 4 C#）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后 Output 类似：</p>
        <div class="mb-4">
          <Code language="bash" :code="fastNoiseLiteOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          关键点：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNoise2D</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[-1,1]</code>（经过 fBm 叠加后仍大致在该范围），
          先乘 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0.5</code> 再加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0.5</code> 映射到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[0,1]</code>；海拔用它，
          温度/湿度用另外两个不同 seed 的噪声（避免三种属性完全正相关）。生物群系按「低海拔=海、低温度=雪、中等海拔+高湿度=森林、高温低湿=沙漠」的阈值切分。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">FastNoiseLite</code> 可以想成浏览器里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">OffscreenCanvas</code> 内置滤镜：你只配参数（type/seed/frequency）然后 <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetNoise2D(u, v)</code> 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">getImageData(x, y)</code> 按坐标取值。
            结果也是确定性的：同参数同坐标永远相同，方便把生成的地图缓存成图片或数据。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready()</code> 生成一次，别放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process()</code></strong><br/>
            高度图、生物群落表生成后缓存到数组/字段里即可；每帧重新对每个像素调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNoise2D</code> 再叠加多个噪声层，
            在 1080p 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ImageTexture</code> 上就是几十万次调用/帧，必然掉帧。需要动态变化时改 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Frequency</code> 或偏移坐标，或者只在玩家跨区块时增量生成。
          </p>
        </aside>
      </section>

      <!-- 9. 示例3：Worley -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          示例3：Worley / 细胞噪声生成洞穴地图（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这里手写一个 2D Worley 噪声：每个整数晶格哈希出一个特征点（在该格内偏移 0~1），对查询点的 3×3 邻域找最近与次近距离 F1、F2。
          然后用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">F2 - F1</code> 生成<strong>洞穴</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">F2 - F1</code> 接近 0 的地方是「墙」，变成空地；其余是「岩层」。
          再对同一张细胞图做第二层 F1 阈值就能得到大小不一的洞室。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为了让结果可直接在 Godot 里看到，脚本把生成结果绘制成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Image</code> 并赋给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code> 的子节点；同时打印空地比例，方便确认阈值是否合理。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="worleyCaveCode" title="WorleyCaveSample.cs（Godot 4 C#）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出类似（空地比例取决于 threshold）：</p>
        <div class="mb-4">
          <Code language="bash" :code="worleyCaveOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>F2 − F1 为什么像洞壁？</strong>在两个特征点「势力范围」交界处 F1≈F2，差值接近 0；越靠近某个特征点中心，F1 越小 F2 越大，差值越大。所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">diff &lt; threshold</code> 天然勾勒出连通的网格状缝隙，挖空后就是洞穴通道。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>F1 控制洞室大小</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">F1 &lt; r</code> 会在每个特征点周围掏出一个圆形空室；把 F1 与 F2-F1 组合（或叠加 fBm 扰动）能得到更自然的洞穴。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>坐标缩放</strong>：输入坐标乘以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cellScale</code>（如 0.08）控制细胞分辨率；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cellScale = 1</code> 时每个像素一个细胞，结果会变成细碎噪点。</span> </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把这个算法想成<strong>城市里的消防站分布</strong>：每个街区（晶格）建一个消防站（特征点）。F1 是离你最近的消防站距离，F2 是第二近的；
            当两座消防站离你一样近时（F2−F1≈0），你就站在它们辖区的分界线上。这些分界线在游戏里就是洞穴的洞壁。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>如果不想手写 3×3 邻域循环，Godot 直接用它内建的 Cellular：
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">noise.NoiseType = FastNoiseLite.NoiseTypeEnum.Cellular</code>，再设
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CellularDistanceFunction = Euclidean</code>、
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CellularReturnType = Distance2Sub</code>（即 F2−F1），配合 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CellularJitter</code> 调整特征点随机程度（0=规则网格，1=完全随机）。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排错清单
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">把噪声当每次独立随机</td><td class="px-4 py-2 border border-slate-200">每帧/每次调用都 <code class="bg-slate-100 px-1 rounded text-xs font-mono">new FastNoiseLite()</code> 或用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.Randi()</code> 当噪声</td><td class="px-4 py-2 border border-slate-200">噪声是坐标纯函数；一个配置好的实例反复按坐标采样，不要每次新建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">频率/振幅尺度混乱</td><td class="px-4 py-2 border border-slate-200">frequency=1.0 用在 512 像素地图上——每格都是独立值；或者把振幅和频率相乘</td><td class="px-4 py-2 border border-slate-200">frequency 与地图分辨率匹配（0.005~0.02）；振幅只在最终映射时乘</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧重复生成</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里遍历整张高度图，帧率骤降</td><td class="px-4 py-2 border border-slate-200">生成一次缓存到数组/Image，只按需更新局部区块</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">未固定 seed</td><td class="px-4 py-2 border border-slate-200">每次加载地形都不同；联机两端地图不一致；复现 bug 困难</td><td class="px-4 py-2 border border-slate-200">seed 从配置/存档传入并记录日志；联机由主机下发 seed</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">忽略输出范围</td><td class="px-4 py-2 border border-slate-200">Perlin 直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">n*0.5+0.5</code> 导致对比度低、阈值永远切不出海平面</td><td class="px-4 py-2 border border-slate-200">确认噪声类型与范围；必要时 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Remap</code> 或先统计 min/max 再归一化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">fBm 不归一化</td><td class="px-4 py-2 border border-slate-200">octaves=8 时振幅和接近 2，输出溢出 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[-1,1]</code>，地形过曝</td><td class="px-4 py-2 border border-slate-200">除以振幅总和 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(1-gain^octaves)/(1-gain)</code>，FastNoiseLite 内置已处理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">把 Value Noise 的 0~1 当 -1~1</td><td class="px-4 py-2 border border-slate-200">混合多种噪声时偏移量不一致，生物群系温度全偏高</td><td class="px-4 py-2 border border-slate-200">统一输出约定：全用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[-1,1]</code> 或全用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[0,1]</code>，在封装层转换一次</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：相邻区块接缝处的种子与坐标</strong><br/>
            分块生成地形时，<strong>世界坐标</strong>（<code class="bg-amber-100 px-1 rounded text-xs font-mono">worldX = chunkX * chunkSize + localX</code>）再乘 frequency；如果每个区块都从局部 0 开始采样，
            每个区块的图长得一模一样且在边界处断裂。这是 TileMap / 无限地图里最常见的低级 bug。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：排查噪声问题时加一个「可视化调试图」</strong>——把噪声值映射成灰度写入 PNG/Image 并在编辑器里看。
            比例不对、范围错、频率错、接缝断裂，肉眼一看灰度图立刻就能定位，比日志里猜数字高效得多。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话记忆</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">噪声 vs 随机</td><td class="px-4 py-2 border border-slate-200">随机看次数，噪声看坐标；噪声 = 确定性 + 连续性</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Value Noise</td><td class="px-4 py-2 border border-slate-200">晶格存值，平滑插值；便宜但有块状感</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Perlin Noise</td><td class="px-4 py-2 border border-slate-200">晶格存梯度，距离向量点乘后插值；自然但受方格影响</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Simplex Noise</td><td class="px-4 py-2 border border-slate-200">三角单形晶格，3 点采样，高维更省、伪影更少</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Worley / Cellular</td><td class="px-4 py-2 border border-slate-200">找最近/次近特征点；F1=细胞核，F2−F1=细胞壁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">fBm</td><td class="px-4 py-2 border border-slate-200">多层叠加：octaves 层数、lacunarity 频率倍率、gain 振幅倍率</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FastNoiseLite</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">NoiseType/Seed/Frequency/FractalOctaves</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNoise2D/3D</code></td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节会把这里的手写噪声换成 <strong>高度图管线</strong>：直接使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code> 的 fBm + 域扭曲生成地形高度，
          按海拔阈值切出海平面，再叠加温度/湿度层映射成生物群系，最后落到 Godot <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMap</code> 或 3D 网格上。理解了本页的噪声基底，后面的地形、洞穴、纹理都会轻松很多。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践清单：</strong>① 一个噪声实例配好参数反复用；② seed 固定并记录；③ frequency 按分辨率调；④ 结果统一归一化再映射；
            ⑤ 生成结果缓存，不进 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Process</code>；⑥ 用世界坐标采样避免区块接缝。做到这六条，90% 的噪声翻车都能避免。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把这一页收束成一个 Go 视角：噪声函数就是<strong>无状态、确定性、可并行的纯函数</strong> <code class="bg-teal-100 px-1 rounded text-xs font-mono">func Noise(seed int64, x, y float64) float64</code>。
            用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.WaitGroup</code> 按行并行生成高度图是安全且线性的；只要 seed 与算法版本确定，世界就完全可复现——
            这正是多人游戏地图同步、回放系统与自动化测试的基石。
          </p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-overview'" text="← 上一节：游戏算法总览与选型" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-2-terrain'" text="下一节：程序化地形 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "随机 vs 噪声" },
  { id: "sec-2", name: "Value Noise" },
  { id: "sec-3", name: "Perlin Noise" },
  { id: "sec-4", name: "Simplex 与对比" },
  { id: "sec-5", name: "Cellular / Worley" },
  { id: "sec-6", name: "fBm 与域扭曲" },
  { id: "sec-7", name: "示例1：手写噪声" },
  { id: "sec-8", name: "示例2：FastNoiseLite" },
  { id: "sec-9", name: "示例3：Worley 洞穴" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

const noiseDiagram = `随机数 RNG：  rand() -> 0.12 0.87 0.33 0.91 0.05 ...   （相邻值毫无关系）
噪声 Noise：   Noise(x)  x=0.0 0.1 0.2 0.3 0.4 0.5 ...
                        值 0.50 0.53 0.61 0.72 0.66 0.58 ...（平滑连续）

噪声是坐标的纯函数：
    float n = Noise(x, y, seed);   // 同一个 (x,y,seed) 永远同结果
    // 变化的是「位置」，不是「调用次数」`

const valueNoiseDiagram = `输入点 p = (2.3, 4.7)
  1) 晶格索引: ix=2, iy=4   格内偏移: fx=0.3, fy=0.7
  2) 四角随机值:  h(2,4)=0.2   h(3,4)=0.8
                   h(2,5)=0.6   h(3,5)=0.4
  3) 平滑权重:   u = smooth(0.3)=0.216   v = smooth(0.7)=0.784
  4) 双线性混合:
       top    = lerp(0.2, 0.8, u) = 0.330
       bottom = lerp(0.6, 0.4, u) = 0.557
       value  = lerp(top, bottom, v) = 0.508`

const perlinDiagram = `输入点 p = (2.3, 4.7)，四角各有梯度向量 g：
       g(2,4)                 g(3,4)
         ↖                      ↗
          ●----------------------●
          |   d00 = p - (2,4)    |
          |   dot(g00, d00)      |
          |                      |
          ●----------------------●
         ↙                      ↘
       g(2,5)                 g(3,5)

  n = lerp( lerp(dot(g00,d00), dot(g10,d10), u),
            lerp(dot(g01,d01), dot(g11,d11), u), v )
  u = fade(fx), v = fade(fy), fade(t) = 6t^5 - 15t^4 + 10t^3`

const worleyDiagram = `特征点分布（每格随机一点）：

  F1 = 到最近特征点的距离
       ●···
       ·  ·       中心处 F1=0，向外变大 -> 一颗颗「细胞核」

  F2 - F1 = 到细胞边界的距离
      ┌─────┐
      │     │     边界处 F1≈F2 -> 差值≈0 -> 画出来就是「细胞壁」
      └──┐  │     中心处 F1 小、F2 大 -> 差值大 -> 「细胞内腔」
         └──┘

  用 F2-F1 < 阈值 当「洞壁」，可得到连通的洞穴通道`

const fbmFormula = `fbm(x, y) = Σ_{i=0}^{octaves-1} gain^i * noise( x * freq * lacunarity^i,
                                                     y * freq * lacunarity^i )

例：freq=0.01, octaves=4, lacunarity=2, gain=0.5
  i=0: freq=0.010, 振幅=1.00   -> 大山脉轮廓
  i=1: freq=0.020, 振幅=0.50   -> 中等丘陵
  i=2: freq=0.040, 振幅=0.25   -> 岩石起伏
  i=3: freq=0.080, 振幅=0.125  -> 细碎纹理

频率越高(细)，振幅越小(弱) -> 大结构主导，细节丰富`

const fbmNormFormula = `float sum = 0f, amp = 1f, freq = baseFreq, norm = 0f;
for (int i = 0; i < octaves; i++) {
    sum  += amp * noise(freq * x, freq * y);
    norm += amp;
    freq *= lacunarity;
    amp  *= gain;
}
return sum / norm;   // 归一化，避免 octaves 越多越溢出`

const handwrittenNoiseCode = `using System;

public static class NoiseDemo
{
    // 确定性整数哈希 -> [0, 1)
    private static float Hash2D(int x, int y, int seed)
    {
        unchecked
        {
            uint h = (uint)(x * 374761393 + y * 668265263 + seed * 2147483647);
            h = (h ^ (h >> 13)) * 1274126177u;
            h ^= h >> 16;
            return (h & 0x00FFFFFF) / 16777216f;
        }
    }

    // 四角梯度方向（8 个方向，单位向量）
    private static readonly float[] Gx = { 1f, -1f, 0f, 0f, 0.7071f, -0.7071f, 0.7071f, -0.7071f };
    private static readonly float[] Gy = { 0f, 0f, 1f, -1f, 0.7071f, 0.7071f, -0.7071f, -0.7071f };

    private static void GetGradient(int x, int y, int seed, out float gx, out float gy)
    {
        int idx = (int)(Hash2D(x, y, seed) * 8f) & 7;
        gx = Gx[idx];
        gy = Gy[idx];
    }

    private static float Smooth(float t) => t * t * (3f - 2f * t);
    private static float Fade(float t) => t * t * t * (t * (t * 6f - 15f) + 10f);
    private static float Lerp(float a, float b, float t) => a + (b - a) * t;

    public static float ValueNoise(float x, float y, int seed)
    {
        int ix = (int)MathF.Floor(x), iy = (int)MathF.Floor(y);
        float fx = x - ix, fy = y - iy;
        float a = Hash2D(ix, iy, seed);
        float b = Hash2D(ix + 1, iy, seed);
        float c = Hash2D(ix, iy + 1, seed);
        float d = Hash2D(ix + 1, iy + 1, seed);
        float u = Smooth(fx), v = Smooth(fy);
        return Lerp(Lerp(a, b, u), Lerp(c, d, u), v);
    }

    public static float PerlinNoise(float x, float y, int seed)
    {
        int ix = (int)MathF.Floor(x), iy = (int)MathF.Floor(y);
        float fx = x - ix, fy = y - iy;

        GetGradient(ix, iy, seed, out float g00x, out float g00y);
        GetGradient(ix + 1, iy, seed, out float g10x, out float g10y);
        GetGradient(ix, iy + 1, seed, out float g01x, out float g01y);
        GetGradient(ix + 1, iy + 1, seed, out float g11x, out float g11y);

        float n00 = g00x * fx + g00y * fy;
        float n10 = g10x * (fx - 1f) + g10y * fy;
        float n01 = g01x * fx + g01y * (fy - 1f);
        float n11 = g11x * (fx - 1f) + g11y * (fy - 1f);

        float u = Fade(fx), v = Fade(fy);
        float n = Lerp(Lerp(n00, n10, u), Lerp(n01, n11, u), v);
        return Math.Clamp(n * 1.414f, -1f, 1f); // 归一化到约 [-1,1]
    }

    public static float Fbm(float x, float y, int seed, int octaves,
                            float lacunarity = 2f, float gain = 0.5f)
    {
        float sum = 0f, amp = 1f, freq = 1f, norm = 0f;
        for (int i = 0; i < octaves; i++)
        {
            sum += amp * PerlinNoise(x * freq, y * freq, seed + i * 101);
            norm += amp;
            freq *= lacunarity;
            amp *= gain;
        }
        return sum / norm;
    }

    public static void Main()
    {
        Console.Write("Value : ");
        for (int i = 0; i < 8; i++) Console.Write($"{ValueNoise(i * 0.1f, 0.5f, 7):F2} ");
        Console.WriteLine();

        Console.Write("Perlin: ");
        for (int i = 0; i < 8; i++) Console.Write($"{PerlinNoise(i * 0.1f, 0.5f, 7):F2} ");
        Console.WriteLine();

        Console.Write("fBm x8: ");
        for (int i = 0; i < 8; i++) Console.Write($"{Fbm(i * 0.1f, 0.5f, 7, 4):F2} ");
        Console.WriteLine();
    }
}`

const handwrittenNoiseOutput = `Value : 0.53 0.50 0.46 0.44 0.43 0.44 0.47 0.50
Perlin: 0.12 -0.17 -0.33 -0.29 0.00 0.40 0.66 0.76
fBm x8: 0.20 0.11 -0.02 -0.08 0.02 0.24 0.48 0.56
（具体数值随哈希实现细节略有不同，重点看相邻值平滑变化而非乱跳）`

const fastNoiseLiteCode = `using Godot;
using System;

public partial class TerrainNoiseSample : Node2D
{
    private const int Size = 96;

    public override void _Ready()
    {
        // 1) 高度噪声：OpenSimplex2 + fBm，大尺度起伏
        var heightNoise = new FastNoiseLite
        {
            Seed = 1337,
            NoiseType = FastNoiseLite.NoiseTypeEnum.OpenSimplex2,
            Frequency = 0.012f,
            FractalType = FastNoiseLite.FractalTypeEnum.Fbm,
            FractalOctaves = 5,
            FractalLacunarity = 2.0f,
            FractalGain = 0.5f,
        };

        // 2) 温度 / 湿度：换 seed，避免与海拔完全相关
        var tempNoise = new FastNoiseLite
        {
            Seed = 2024,
            NoiseType = FastNoiseLite.NoiseTypeEnum.Simplex,
            Frequency = 0.008f,
            FractalType = FastNoiseLite.FractalTypeEnum.Fbm,
            FractalOctaves = 3,
        };
        var moistNoise = new FastNoiseLite
        {
            Seed = 9001,
            NoiseType = FastNoiseLite.NoiseTypeEnum.Simplex,
            Frequency = 0.015f,
            FractalType = FastNoiseLite.FractalTypeEnum.Fbm,
            FractalOctaves = 3,
        };

        // 3) 可选域扭曲：把采样坐标先用噪声推歪
        var warpX = new FastNoiseLite { Seed = 42, Frequency = 0.01f };
        var warpY = new FastNoiseLite { Seed = 43, Frequency = 0.01f };
        const float WarpStrength = 18f;

        var heights = new float[Size, Size];
        var biomes = new string[Size, Size];
        int sea = 0, plain = 0, forest = 0, desert = 0, snow = 0;

        for (int y = 0; y < Size; y++)
        {
            for (int x = 0; x < Size; x++)
            {
                // 世界坐标（这里 1 格 = 16 像素），区块生成时务必用全局坐标
                float wx = x * 16f;
                float wy = y * 16f;

                float dx = warpX.GetNoise2D(wx, wy) * WarpStrength;
                float dy = warpY.GetNoise2D(wx, wy) * WarpStrength;
                float sx = wx + dx;
                float sy = wy + dy;

                // GetNoise2D 大致返回 [-1,1]，映射到 [0,1]
                float h = heightNoise.GetNoise2D(sx, sy) * 0.5f + 0.5f;
                float t = tempNoise.GetNoise2D(sx, sy) * 0.5f + 0.5f;
                float m = moistNoise.GetNoise2D(sx, sy) * 0.5f + 0.5f;
                heights[x, y] = h;

                // 按海拔 / 温度 / 湿度切生物群系
                string biome;
                if (h < 0.38f) biome = "sea";
                else if (t < 0.28f) biome = "snow";
                else if (m > 0.58f) biome = "forest";
                else if (t > 0.66f && m < 0.38f) biome = "desert";
                else biome = "plain";

                biomes[x, y] = biome;
                switch (biome)
                {
                    case "sea": sea++; break;
                    case "plain": plain++; break;
                    case "forest": forest++; break;
                    case "desert": desert++; break;
                    case "snow": snow++; break;
                }
            }
        }

        int total = Size * Size;
        GD.Print($"[TerrainNoise] {Size}x{Size} 共 {total} 格");
        GD.Print($"  sea={sea} plain={plain} forest={forest} desert={desert} snow={snow}");
        GD.Print($"  采样 (32,48) height={heights[32, 48]:F3} biome={biomes[32, 48]}");
        GD.Print($"  采样 (16,16) height={heights[16, 16]:F3} biome={biomes[16, 16]}");

        // 3D 示例：高度直接作为 GetNoise3D 的 z 坐标可生成洞穴（3D 噪声切片）
        float cave = heightNoise.GetNoise3D(32f * 16f, 48f * 16f, 64f);
        GD.Print($"  GetNoise3D(512,768,64) = {cave:F3}");
    }
}`

const fastNoiseLiteOutput = `[TerrainNoise] 96x96 共 9216 格
  sea=2410 plain=3018 forest=2140 desert=1096 snow=552
  采样 (32,48) height=0.462 biome=forest
  采样 (16,16) height=0.301 biome=sea
  GetNoise3D(512,768,64) = -0.218
（具体数字取决于 FastNoiseLite 版本与参数，分布比例应是海/平原占大头）`

const worleyCaveCode = `using Godot;
using System;

public partial class WorleyCaveSample : Node2D
{
    private const int Size = 128;
    private const float CellScale = 0.09f;   // 越小细胞越大
    private const float CaveThreshold = 0.16f; // F2-F1 小于此值 -> 挖空成洞穴

    // 特征点哈希：每个格子内的偏移 (0..1, 0..1)
    private static Vector2 FeaturePoint(int cx, int cy, int seed)
    {
        return new Vector2(Hash01(cx, cy, seed), Hash01(cx, cy, seed + 7919));
    }

    private static uint HashU(int x, int y, int seed)
    {
        unchecked
        {
            uint h = (uint)(x * 374761393 + y * 668265263 + seed * 1274126177);
            h = (h ^ (h >> 13)) * 1274126177u;
            return h ^ (h >> 16);
        }
    }

    private static float Hash01(int x, int y, int seed) => (HashU(x, y, seed) & 0xFFFFFF) / 16777216f;

    // 返回 (F1, F2)：最近与次近特征点距离
    public static Vector2 WorleyF1F2(float x, float y, int seed)
    {
        int gx = (int)MathF.Floor(x);
        int gy = (int)MathF.Floor(y);
        float f1 = float.MaxValue;
        float f2 = float.MaxValue;

        for (int oy = -1; oy <= 1; oy++)
        {
            for (int ox = -1; ox <= 1; ox++)
            {
                int cx = gx + ox;
                int cy = gy + oy;
                Vector2 fp = new Vector2(cx, cy) + FeaturePoint(cx, cy, seed);
                float d = (new Vector2(x, y) - fp).Length();
                if (d < f1) { f2 = f1; f1 = d; }
                else if (d < f2) { f2 = d; }
            }
        }
        return new Vector2(f1, f2);
    }

    public override void _Ready()
    {
        var img = Image.CreateEmpty(Size, Size, false, Image.Format.Rgba8);
        int caveCells = 0, chamberCells = 0;
        const int Seed = 12345;

        for (int py = 0; py < Size; py++)
        {
            for (int px = 0; px < Size; px++)
            {
                float wx = (px + 0.5f) * CellScale;
                float wy = (py + 0.5f) * CellScale;
                Vector2 d = WorleyF1F2(wx, wy, Seed);
                float f1 = d.X, f2 = d.Y;
                float edge = f2 - f1;          // 细胞壁距离

                Color c;
                if (edge < CaveThreshold)
                {
                    c = new Color(0.05f, 0.07f, 0.10f); // 洞穴通道（暗）
                    caveCells++;
                }
                else if (f1 < 0.22f)
                {
                    c = new Color(0.16f, 0.22f, 0.30f); // 洞室中心（稍亮）
                    chamberCells++;
                }
                else
                {
                    float v = Mathf.Clamp(0.45f + edge * 0.8f, 0f, 1f);
                    c = new Color(v * 0.55f, v * 0.5f, v * 0.45f); // 岩层
                }
                img.SetPixel(px, py, c);
            }
        }

        var sprite = new Sprite2D { Texture = ImageTexture.CreateFromImage(img), Centered = false };
        AddChild(sprite);

        float total = Size * Size;
        GD.Print($"[WorleyCave] 地图 {Size}x{Size}");
        GD.Print($"  洞穴通道占比 = {caveCells / total:P1}");
        GD.Print($"  洞室中心占比 = {chamberCells / total:P1}");
        Vector2 probe = WorleyF1F2(64 * 0.5f * CellScale, 64 * 0.5f * CellScale, Seed);
        GD.Print($"  探针 F1={probe.X:F3} F2={probe.Y:F3} F2-F1={probe.Y - probe.X:F3}");
    }
}`

const worleyCaveOutput = `[WorleyCave] 地图 128x128
  洞穴通道占比 = 21.4%
  洞室中心占比 = 18.9%
  探针 F1=0.271 F2=0.354 F2-F1=0.083
（调整 CellScale 控制细胞大小，调整 CaveThreshold 控制通道粗细）`
</script>

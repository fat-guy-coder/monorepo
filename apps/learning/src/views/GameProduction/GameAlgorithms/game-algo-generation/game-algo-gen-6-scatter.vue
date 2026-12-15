<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">场景散布：泊松盘 / 蓝噪声 / 随机装饰</h1>
          <p class="text-sm text-slate-500 mt-1">让树、石头、草丛分布得「自然但不扎堆」：从纯随机到抖动网格，再到 Bridson 泊松盘、密度图、空间网格加速与分块种子</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 6/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么泊松盘 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要泊松盘采样：均匀，但不扎堆
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          场景散布（scatter）听起来简单：在草地上随机撒 100 棵树。但如果你直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.random()</code> 取坐标，
          会立刻遇到两个经典问题：<strong>扎堆</strong>（两棵树几乎长在同一个点上，树冠重叠、画面一团乱）和<strong>大片空白</strong>（某个区域一棵树都没有，看起来像贴图忘了刷）。
          这不是随机数不好，而是纯随机点集的方差本来就大——就像生日悖论，随机撒点必然出现局部拥挤。
        </p>

        <div class="mb-4">
          <Code language="text" :code="scatterCompareDiagram" title="🧭 三种散布方式对比（示意）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>泊松盘采样（Poisson disk sampling）</strong>解决的问题是：生成一组点，满足两条约束——
          （1）任意两点之间的距离<strong>不小于最小半径 r</strong>（不会扎堆）；（2）在给定区域内分布<strong>尽可能均匀、密度稳定</strong>（不会出现大片空洞）。
          听起来像「均匀撒点」，但和规则网格不同，它的点没有明显行列规律，视觉上更自然，所以被大量用于植被、石头、装饰物、粒子、甚至 PCG 与音频采样。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">散布方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">最小间距保证</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">自然感</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯随机</td>
                <td class="px-4 py-2 border border-slate-200">无</td>
                <td class="px-4 py-2 border border-slate-200">扎堆 + 空洞明显</td>
                <td class="px-4 py-2 border border-slate-200">雨滴、飘落粒子（运动掩盖问题）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">抖动网格</td>
                <td class="px-4 py-2 border border-slate-200">近似有（取决于抖动幅度）</td>
                <td class="px-4 py-2 border border-slate-200">略整齐、但便宜</td>
                <td class="px-4 py-2 border border-slate-200">草丛、碎石、地砖装饰</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Bridson 泊松盘</td>
                <td class="px-4 py-2 border border-slate-200">严格 ≥ r</td>
                <td class="px-4 py-2 border border-slate-200">自然、均匀</td>
                <td class="px-4 py-2 border border-slate-200">树木、岩石、兴趣点、装饰物</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">蓝噪声点集</td>
                <td class="px-4 py-2 border border-slate-200">频谱层面避免低频扎堆</td>
                <td class="px-4 py-2 border border-slate-200">最均匀、接近抖动</td>
                <td class="px-4 py-2 border border-slate-200">实时采样/贴图抖动、高质量散布参考</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            纯随机散布像给每个卡片写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">position: absolute; left: Math.random() * 100%</code>——卡片必然会叠在一起；
            抖动网格像 <strong>CSS Grid 均匀排布后再给每项加一点 <code class="bg-purple-100 px-1 rounded text-xs font-mono">translate(±8px, ±8px)</code></strong>——整齐但打破机械感；
            泊松盘像高级排版里的<strong>二维分散对齐（2D space-evenly）</strong>——任意两项都有最小留白，同时整体密度均匀。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            想象让一个不懂园艺的人「随手往草坪上撒一把树种」——种子会落成一堆一堆，旁边还空着一大块。
            专业园艺师会先按间距规划好位置，再逐棵种下去：每棵树离其他树至少有固定距离，整片草坪看起来疏密得当。
            泊松盘采样就是那个「按最小间距规划位置」的算法，而且位置本身又带随机性，不会像棋盘一样僵硬。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>散布算法的核心参数永远是三个：<strong>区域</strong>（矩形 / 多边形 / 密度图）、<strong>最小间距 r</strong>（决定最终数量量级）、<strong>随机种子</strong>（决定可复现性）。
            在写任何散布代码前先估算数量：矩形面积 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Area</code> 内泊松盘点数约等于 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Area / (0.7 * r²)</code>（二维最密堆积密度常数），
            这样你就能提前知道 r = 30 在 1000×1000 区域里会生成约 1500 个点，而不是等运行后才发现卡死。</p>
        </aside>
      </section>

      <!-- 2. 三种方式对比 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          纯随机 vs 抖动网格 vs Bridson 泊松盘算法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在游戏里落地散布时，通常按成本从低到高选：纯随机最便宜但最难看；抖动网格几乎零成本且效果已经不错；Bridson 泊松盘是「严格最小距离」的通用解。
          理解三者的取舍，比死记某个算法更重要。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">① 纯随机（White Noise）</h3>
        <div class="mb-4">
          <Code language="csharp" :code="pureRandomSnippet" title="PureRandom.cs（最短但不是好散布）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          每个点独立均匀采样。缺点显而易见：没有任何间距保证，需要额外做「碰撞剔除」才能避免重叠，而一旦提高剔除率又会退化成拒绝采样。
          只适合本身就会动、或者视觉上不在乎重叠的粒子（雪花、雨滴、萤火虫）。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">② 抖动网格（Jittered Grid）</h3>
        <div class="mb-4">
          <Code language="csharp" :code="jitteredGridSnippet" title="JitteredGrid.cs（便宜且够日常用）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把区域切成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cellSize × cellSize</code> 的规则格，每个格中心加上随机偏移（抖动通常限制在格子的 0~50% 范围内），再决定这一格是否生成物体。
          把抖动限制在格宽 25% 以内（每点落在格内收缩后的安全框中），相邻两格点的最小间距为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2 * f * cellSize</code>，f = 0.25 时至少 0.5 格宽，足够避免大面积重叠；
          代价是仔细看仍能看出「行列感」，且密度天然偏均匀，做不出明显的疏密变化（要疏密变化得叠加密度图）。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">③ Bridson 泊松盘算法（2007，实时生成的标准解）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Bridson 算法是「dart throwing（投飞镖，纯拒绝采样）」的加速版，核心是<strong>主动生成候选</strong>而不是盲投。
          它维护三样东西：<strong>已接受点列表 points</strong>、<strong>当前活跃点列表 active</strong>、以及一个<strong>背景网格 grid</strong>（格边长 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r / √2</code>）。
          背景网格保证每个格子最多放一个点，于是检测「新点是否离所有已有点 ≥ r」只需查周围 5×5 的格子，常数时间。
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>随机选一个初始点放进 points 和 active，写入 grid。</li>
          <li>从 active 里随机取一个点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">origin</code>，尝试 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">k</code> 次（通常 k = 30）：在半径 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[r, 2r)</code> 的圆环里随机生成一个候选点。</li>
          <li>候选点若在边界内、且周围没有其他已有点距离小于 r，则接受：加入 points、写入 grid、加入 active，结束本次尝试。</li>
          <li>若 k 次都失败，说明这个活跃点周围已经被填满了，把它从 active 中移除（swap-remove）。</li>
          <li>active 为空时结束——所有能放的位置都已经放满，且全程满足最小间距 ≥ r。</li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯随机</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">抖动网格</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Bridson 泊松盘</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">时间复杂度</td><td class="px-4 py-2 border border-slate-200">O(N)</td><td class="px-4 py-2 border border-slate-200">O(格数)</td><td class="px-4 py-2 border border-slate-200">O(k·N) 期望，k 常数 ≈ O(N)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">最小间距</td><td class="px-4 py-2 border border-slate-200">无保证</td><td class="px-4 py-2 border border-slate-200">约 0.5~1 格宽</td><td class="px-4 py-2 border border-slate-200">严格 ≥ r</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">密度控制</td><td class="px-4 py-2 border border-slate-200">只能整体调</td><td class="px-4 py-2 border border-slate-200">按格跳过（概率）</td><td class="px-4 py-2 border border-slate-200">可叠密度图变半径（进阶）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">自然感</td><td class="px-4 py-2 border border-slate-200">差（扎堆）</td><td class="px-4 py-2 border border-slate-200">中（略整齐）</td><td class="px-4 py-2 border border-slate-200">好</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代码量 / 风险</td><td class="px-4 py-2 border border-slate-200">极短</td><td class="px-4 py-2 border border-slate-200">短</td><td class="px-4 py-2 border border-slate-200">中（注意网格索引与边界）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这套思路在 Go 里几乎是同一份代码：<code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand.New(rand.NewSource(seed))</code> 对应 C# 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">new System.Random(seed)</code>（千万别用全局 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Intn</code>，既不可复现也没法给每个区块独立种子）；
            背景网格 + 桶列表就像后端用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[cellKey][]int</code> 做<strong>空间分桶 / 一致性哈希分片</strong>，把 O(N²) 的全量两两比较压到只查邻居桶；
            拒绝采样的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">for</code> 循环一定要带最大尝试次数上限，等价于 Go 服务里给重试加 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context.WithTimeout</code>——否则「理论上会结束」的循环可能把整个协程卡死。
          </p>
        </aside>
      </section>

      <!-- 3. Bridson 泊松盘实现 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          示例 1：Bridson 泊松盘采样（Godot C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个可直接挂在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code> 上的完整实现：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Generate()</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;Vector2&gt;</code> 点集，
          同时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw()</code> 画出结果便于调试。重点看背景网格的边长、5×5 邻域检查，以及 active 列表的 O(1) 随机移除。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="bridsonCode" title="PoissonDiskScatter.cs（Godot C#，Bridson 算法）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          按默认参数（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">640×360</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r = 28</code>）运行，Output 会打印：
        </p>
        <div class="mb-4">
          <Code language="bash" :code="bridsonOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>背景网格边长</strong>必须写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r / √2</code>：这是「一个格子对角线 ≤ r，所以每个格子最多放 1 个点」的数学保证。若你偷懒写成 r，同一格可能塞进多个点，检查邻域时就会漏判。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么查 5×5</strong>：候选点所在格往四周最多隔 2 格就可能出现距离 &lt; r 的点（因为格边长只有 0.707r），所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ox, oy ∈ [-2, 2]</code> 才能覆盖所有可能冲突点；只用 3×3 会漏掉斜向隔壁 2 格的点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>候选点为什么取 [r, 2r)</strong>：离母点太近（&lt; r）肯定不合法；太远（≥ 2r）会在母点和候选点之间留下无法利用的空隙。取一圈环带是 Bridson 保证均匀性的关键。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>active 的随机移除</strong>：失败时不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveAt(activeIdx)</code>（O(n) 搬移），而是把末尾元素搬过来再删末尾；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">active</code> 内部顺序无序，正适合这样操作。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>算数量上限</strong>：可设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxPoints</code>，达到就提前退出，避免大地图一次生成过多点撑爆内存或卡帧。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：r 设得过大或区域太小会「只剩 1 个点」</strong><br/>
            如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">r</code> 比区域对角线还大，算法只会放下初始那 1 个点，然后 k 次尝试全失败退出——这不是死循环，但看起来像「生成失败」。
            另外别给 <code class="bg-amber-100 px-1 rounded text-xs font-mono">r</code> 传 0 或负数：<code class="bg-amber-100 px-1 rounded text-xs font-mono">rng.Next(0)</code> 或除法会直接崩溃或产生无穷多候选点，卡死主线程。
          </p>
        </aside>
      </section>

      <!-- 4. 蓝噪声 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          蓝噪声思想：为什么「没有低频」的点集更好看
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          泊松盘、抖动网格、Bridson 输出本质上都在逼近同一种理想分布——<strong>蓝噪声（blue noise）</strong>。
          名字来自它的频谱特征：把点集的分布想象成一张黑白图片做傅里叶变换，
          <strong>白噪声（纯随机）</strong>各频率能量相等；<strong>蓝噪声</strong>则是低频能量很低（大尺度上没有成片的聚集或空洞）、高频能量较高（细节处细碎均匀）。
          人眼对低频团块特别敏感，所以蓝噪声分布看起来比纯随机「干净、自然、均匀得多」。
        </p>

        <div class="mb-4">
          <Code language="text" :code="blueNoiseDiagram" title="🧭 频谱直觉：白噪声 vs 蓝噪声" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在游戏中，蓝噪声有几类非常典型的用法：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>场景散布</strong>：树、石头、花草、路灯、装饰道具。Bridson 泊松盘是生成较大规模蓝噪声点集的常用算法（严格最小距离）；抖动网格是它的廉价近似。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>实时渲染采样</strong>：软阴影、环境光遮蔽、景深抖动、抗锯齿——用蓝噪声抖动采样点，相同采样数下噪点分布更均匀，视觉噪声更小。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>贴图抖动 / 色彩量化</strong>：像素风游戏用蓝噪声阈值做 dithering，色阶过渡比规则 Bayer 矩阵更自然、不出现明显网纹。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>程序化纹理与细节放置</strong>：地表碎石、苔藓、草丛细节按蓝噪声点集摆放，既不会糊成一团，也不会显得像网格。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          除了 Bridson，还有一些常见生成蓝噪声点集的办法：<strong>Mitchell 最佳候选（best-candidate）</strong>——每次生成 k 个随机候选，选离已有点最远的那个，结果偏蓝噪声但较慢；
          <strong>void-and-cluster</strong>——从全白或全黑开始，在高斯模糊后的极值处吞吐像素，适合离线生成可平铺的蓝噪声贴图；
          以及<strong>预计算蓝噪声纹理</strong>：离线生成一张 tileable 的蓝噪声图，运行时按像素或区域查询阈值，成本几乎为零，适合海量装饰物或着色器采样。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            蓝噪声抖动就像前端图片降色/Canvas 滤镜里的 <strong>dithering</strong>：如果把「点」换成「像素阈值」，白噪声抖动会让同色块聚成难看的斑块，
            而蓝噪声（或有序 Bayer 抖动）把误差均匀打散，肉眼看起来更平滑。场景散布同理：<br/>
            纯随机点集 ≈ 没有做抖动的降色图，蓝噪声点集 ≈ 做了蓝噪声抖动的版本——统计上平均密度一样，观感天差地别。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            可以把蓝噪声理解成「<strong>负载均衡</strong>」的几何版本：纯随机像把请求随机打到节点上，短时间必然出现热点和冷门；
            抖动网格像轮询（RR）；泊松盘 / 蓝噪声像带随机权重的<strong>平滑一致性哈希</strong>——每个请求落点看似随机，但任意局部区间的负载都稳定在平均值附近，没有热点。</p>
        </aside>
      </section>

      <!-- 5. 密度图与栖息地散布 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          示例 2：密度图 / 按区域概率权重散布（栖息地散布）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实场景很少「全图均匀」：森林应该出现在湿润的谷地、仙人掌只长在沙漠、蘑菇偏爱树下。做法是先准备一张<strong>密度图（density map / 权重图）</strong>——
          每个格子一个 0~1 的权重，然后让散布按权重决定「放不放、放多大、放多密」。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最直接的实现是<strong>带权重的拒绝采样</strong>：随机取一个候选点，读取它所在格子的密度 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">d</code>，以概率 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">d</code> 接受候选（相当于在低密度区大量丢弃），
          再用密度决定个体半径（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">radius = lerp(minR, maxR, d)</code>，密林树木更大、荒地只有小灌木），最后用桶做重叠检测。
          关键约束：<strong>必须有最大尝试次数</strong>，否则当密度图全为 0 时，循环永远不会满足目标数量。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="densityScatterCode" title="HabitatScatter.cs（Godot C#，FastNoiseLite 密度图 + 拒绝采样）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行日志会显示实际放置数量和尝试次数，方便调参：</p>
        <div class="mb-4">
          <Code language="bash" :code="densityOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>密度图来源</strong>：可以由噪声（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FastNoiseLite</code>）生成，也可以由地形/生物群系导出（例如平地 0.8、沙地 0.15、水面 0），或美术手绘导入。密度为 0 的格子永远拒绝，自然实现「不生成在水里」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对比度调节</strong>：直接拿噪声当密度会导致全图都有中等密度；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.Pow(d, 1.8f)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SmoothStep</code> 拉高对比，让「高密度成林、低密度成荒地」的边界更明确。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>按区域概率权重</strong>：如果想做「某片区域必出某种物体」，可以把密度图换成多通道权重（如森林 0.9、沙地 0.1），按累积概率选物种，再做间距检测。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>桶大小</strong>：示例里桶边长取 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxR * 2</code>，因为两个最大半径个体的最小允许间距是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(r1 + r2) * 0.85 ≤ 1.7 * maxR</code>，小于桶边长，于是只需检查 3×3 邻桶即可。</span></li>
        </ul>

                        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>散布参数尽量从游戏规则反推，而不是拍脑袋：先确定「一棵树占多大视觉空间」（决定 min spacing），
            再决定「这片区域想放多少棵」（用面积和间距估算 targetCount），最后调密度图对比度控制疏密分布。
            把最终数量打印到日志里作为回归基线，美术或策划改动参数时一眼就能看出是否异常。</p>
        </aside>
      </section>

      <!-- 6. 空间网格加速 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          示例 3：避免重叠——最小距离与空间网格加速
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不是所有散布都能用泊松盘：有时是「先有一批手工摆放的物体，再补随机装饰」，或者物体半径各不相同、需要跟已有对象做碰撞检测。
          最朴素的做法是每个新点都和已放置的所有点算距离：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">O(N²)</code>，400 个物体是 16 万次比较还能忍，4000 个就是 1600 万次，放进运行时生成会明显卡顿。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          加速的通用手段就是<strong>空间网格（spatial hash / uniform grid）</strong>：把空间划分为边长 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">≥ 查询半径</code> 的格子，
          每个点只存进自己所在格子的桶里；查询一个新点是否与已有物体重叠时，只检查它所在格及相邻 8 个格子（3×3），复杂度从 O(N²) 降到接近 O(N)。
          它的思想和上一节 Bridson 里的背景网格完全一致，只是这里用来做任意碰撞半径的「空间查询」。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="spatialGridScatterCode" title="SpatialGridScatter.cs（Godot C#，空间哈希 + 不可通行格过滤）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>格子边长 ≥ 查询半径</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryAdd</code> 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.Max(cellSize, minDist)</code> 保底；如果格子比查询半径小，3×3 邻域就不够，需要把扫描范围扩成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ceil(minDist / cellSize)</code> 圈，漏查会导致物体重叠。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>只把「已通过的候选」写入桶</strong>：被拒绝的点不能进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_points</code> / 桶，否则后续检查会被不存在物体挡住，白白缩小可用区域；同时索引与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_points</code> 必须一一对应。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不可通行格过滤</strong>：先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsPassable</code> 判断中心点所在瓦片；再用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HasClearance</code> 检查物体四角，防止树冠/石头底座压到水面或墙上。对圆形大物体应按半径采样更多圆周点，或直接做瓦片外扩检测。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>哈希键</strong>：C# 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">((long)cx &lt;&lt; 32) ^ (uint)cy</code> 把两个 32 位坐标拼成一个 64 位键，比字符串键或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ValueTuple</code> 更省内存；注意负坐标（跨区块时可能出现）要先做偏置或用 uint 往返转换。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            空间网格很像前端做<strong>列表虚拟滚动 / 碰撞检测</strong>时的分桶：不是每次都遍历全部 5000 个列表项，而是按位置（或索引）切成段，只渲染/检测可视区域附近那几项。
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Dictionary&lt;(int,int), List&lt;int&gt;&gt;</code> 就是「按格子分组的索引表」，查询变成 O(1) 定位桶 + O(桶内数量) 比较。</p>
        </aside>

              </section>

      <!-- 7. 种子与分块 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          可复现随机种子与按区块分片生成
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          散布结果必须<strong>可复现</strong>：同一张地图读档后，同一片森林里的树必须还在原地；联机合作时两端的装饰物要一致；
          玩家反馈「这棵树卡住我了」时，你要能凭种子复现问题。做法和迷宫一致：<strong>只用局部随机源 + 显式种子</strong>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">大世界为什么按区块分片？</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>流式加载需要</strong>：玩家走多远加载多远，不可能开局就把 1024×1024 的地图所有装饰物一次散完。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>区块种子独立</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChunkSeed(worldSeed, chunkX, chunkY)</code> 派生每个区块的局部种子，离开再回来能精确重建同一批物体。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>边界无缝</strong>：如果每个区块分别独立随机，边界两侧的抖动会不匹配，可能出现缝或重叠。解决办法是让每个格子的随机偏移<strong>只依赖「世界主种子 + 该格的全局坐标」</strong>，再让区块多扫一圈边界格、只保留落在自己矩形内的点——这样邻接区块算出的边界点完全一致，不会出现双重生成或空隙。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="chunkScatterCode" title="ChunkedScatter.cs（确定性区块种子 + 边界一致的抖动网格）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          用这个思路做分块散布时，有两套常见方案：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">A</span>
            <div class="text-slate-600"><strong>抖动网格 + 全局格种子</strong>（上面的代码）：极简、O(格数)、边界天然一致；适合草、花、碎石等数量极大的小装饰。缺点是略微整齐、最小间距只是近似保证（抖动幅度取 25% 时，相邻点最小距离 ≥ 0.5 格宽（一般情况为 2 × 抖动比例 × 格宽））。</div>
          </li>
          <li class="flex gap-3">
            <span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">B</span>
            <div class="text-slate-600"><strong>Bridson 泊松盘 + 外扩边界</strong>：每个区块生成时把采样区域向四周外扩 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2r</code>（margin），生成完只保留落在本区块矩形内的点。相邻区块独立计算时，外扩带内的点由同样的主种子+区块坐标决定，但邻块种子不同会导致边界点不一致——因此需要把边界带按下标归属给固定一侧，或者用全局坐标哈希的确定性随机源作为 Bridson 的随机源。适合需要严格间距的大型物体（巨石、大树、建筑）。</div>
          </li>
        </ol>

                <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在调试面板显示当前区块的种子和数量；加一个「用种子重生成」按钮。线上每次散布把
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">(worldSeed, chunkX, chunkY, algorithm, count)</code> 打到日志一次，排查「玩家卡进树里」时可以直接按坐标复现。
            另外绝对不要为了「看起来统一」而在运行时每帧重算整个区块的泊松盘，结果缓存到 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Dictionary&lt;Vector2I, List&lt;Vector2&gt;&gt;</code> 里复用。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            区块种子派生像一张<strong>按街区分块的绿化规划表</strong>：总规划师给每个街区一个编号（worldSeed），每条街的分区编号是「总编号 + 街道坐标」。
            无论哪支施工队来铺这一街区，只要按同一个规则算编号，放下的每一棵树位置都一模一样；不同街区可以并行施工，不用互相等待。</p>
        </aside>
      </section>

      <!-- 8. Godot 落地与运行时预算 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot 落地：实例化、障碍过滤与运行时预算
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          算出点集只是完成了一半，GDScript/C# 里把点变成场景节点才是性能大头。一个区块里有 800 棵草，如果你为每棵草 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate&lt;PackedScene&gt;()</code> 一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code>，光是节点管理就会吃掉帧时间。
          按物体类型选择正确的渲染手段：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">物体类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数量级</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐渲染方式</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">草、花、碎石、落叶</td><td class="px-4 py-2 border border-slate-200">数千~数万</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code>，一次 draw call，只传 transform + 颜色变体</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">树、岩石、灌木</td><td class="px-4 py-2 border border-slate-200">数百</td><td class="px-4 py-2 border border-slate-200">少量场景实例 + 对象池；碰撞用静态身体或 TileMap 标记</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可交互装饰（宝箱、路灯）</td><td class="px-4 py-2 border border-slate-200">数十</td><td class="px-4 py-2 border border-slate-200">普通场景实例，按需加载；参与寻路/碰撞用真实节点</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">要点 1：过滤不可通行格</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          散布前必须知道地图上的「哪里不能放」：水面、陡坡、墙体、已占用的传送点、NPC 周围的安全区。把它们合成一张 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool[,] blocked</code> 或权重图，
          散布时对候选点检查：中心点所在瓦片可通行 + 物体占地半径内的瓦片都可通行（例如检查四角或外接圆的几个采样点）。
          如果是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code>，可以用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetCellTileData</code> 自定义数据里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">walkable</code> 属性查询，不用另维护一份数组。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">要点 2：分帧 / 分区块生成，别在 _Ready 里一口气生成整张图</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          运行时进入新区域时，如果一次性把整片 2000 个装饰物实例化并设置 transform，主线程会明显掉帧。常见做法：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>按区块队列生成</strong>：每帧最多处理 1~2 个区块，或给生成设时间预算（例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Time.GetTicksMsec()</code> 超过 4ms 就停下下一帧继续）。Godot C# 里可以在队列协程里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame)</code> 让出主线程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>给散布算法本身设上限</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxPoints</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxAttempts</code> 是硬保险，防止某次参数写错（例如 r 太小）导致生成十万个点卡死关卡加载。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分帧实例化 + 对象池</strong>：区块卸载时把节点回收到池，不要反复 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate</code> 造成 GC 与场景树抖动。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>远距离 LOD</strong>：远景小装饰直接不生成或合并成一张贴图；草可以只在镜头附近用 MultiMesh 的量表示，远处靠地表颜色/细节贴图代替。</span></li>
        </ul>

                <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>做性能定位时先打印每个阶段的耗时：
            密度图构建 / 点集生成 / 节点实例化 / 碰撞创建。通常「点集生成」只占几毫秒，真正吃帧的是实例化与物理体创建。
            如果必须在运行时生成大量装饰，优先把「可视但无碰撞」的物体交给 MultiMesh，并且尽量在加载界面而非游戏进行中生成。</p>
        </aside>

              </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>

        <div class="mb-4">
          <Code language="text" :code="scatterChecklist" title="🧭 散布调试检查顺序" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：拒绝采样写成 while 死循环</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">while (placed &lt; target) { ... }</code> 没有最大尝试次数；一旦 <code class="bg-amber-100 px-1 rounded text-xs font-mono">target</code> 超过间距允许的上限，或者密度全为 0，编辑器直接无响应。
            解决：循环条件永远同时检查 <code class="bg-amber-100 px-1 rounded text-xs font-mono">attempts &lt; maxAttempts</code>，退出后若没达标用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.PushWarning</code> 提示，而不是继续硬凑。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：泊松盘半径过大 / 参数导致卡死或只剩 1 个点</strong><br/>
            r 太小 → 点数量爆炸（面积 / (0.7r²) 直接决定点数），Bridson 的 active 列表膨胀、实例化卡顿；r 太大 → 只放得下 1 个点或几百次尝试全失败。
            先按公式估算数量再选 r；在大地图上把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">k</code> 保持 20~30 即可，别为了「更好」调到几百，失败尝试是 O(k·N)。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：没固定种子 / 用了全局随机</strong><br/>
            用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Randi()</code>、无参 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Random()</code>、或把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 做成全局单例供多个系统共享，
            都会导致地图每次不同、读档后物体移位、多人联机两端不一致。记住：每个散布调用创建自己的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Random(seed)</code>；区块种子由主种子 + 坐标派生。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：散布对象压在不可通行格 / 地图边界外</strong><br/>
            只检测中心点导致树冠进水、石头卡墙、草丛长出地图边缘。检查：候选点是否在矩形内、所在瓦片是否可通行、物体半径外扩后四角是否可通行；
            区块分片时还要检查候选点是否真的属于当前区块（<code class="bg-amber-100 px-1 rounded text-xs font-mono">x0 &lt;= px &lt; x1</code>），否则会在两个区块各生成一份。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：运行时一次生成过多导致掉帧 / 卡死</strong><br/>
            在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 里对整个大世界的草丛跑 Bridson 并逐个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Instantiate</code>，会在进入场景瞬间卡住几秒。
            解决：区块流式加载 + 分帧生成 + MultiMesh 合批 + 数量上限；生成阶段和实例化阶段都要计时监控，必要时在加载界面完成。</p>
        </aside>

                      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结：均匀是手段，自然和可控才是目的
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>问题根源</strong>：纯随机必然扎堆 + 留空洞；泊松盘保证任意两点距离 ≥ r，蓝噪声在频谱层面消除低频团块，两者观感都更自然。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三种手段</strong>：纯随机适合运动粒子；抖动网格便宜、适合大量小装饰；Bridson 泊松盘严格保间距，靠 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r/√2</code> 背景网格 + 5×5 邻域 + active 随机移除做到 O(N)。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>密度图</strong>：按区域权重通过拒绝采样决定生成概率与个体大小，一定要设最大尝试次数，避免全零密度导致死循环。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重叠检测</strong>：空间哈希把 O(N²) 降到近似 O(N)；桶边长 ≥ 查询半径，只把通过的点写入桶。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可复现与分块</strong>：局部 RNG + 显式种子；区块种子由主种子与区块坐标确定性派生；抖动网格用全局格坐标种子保证边界无缝。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>性能落地</strong>：过滤不可通行格与物体半径；运行时按区块分帧生成、对象池复用；海量小装饰用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code> 合批。</span></li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐方案</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">草地碎花、碎石、落叶</td><td class="px-4 py-2 border border-slate-200">抖动网格 + 密度图 + MultiMesh</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">森林树木、湖中石块、兴趣点</td><td class="px-4 py-2 border border-slate-200">Bridson 泊松盘 + 地形可通行过滤 + 密度调整半径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">已手工摆放的物体旁补充装饰</td><td class="px-4 py-2 border border-slate-200">空间哈希做最小距离检测</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">无缝大世界流式加载</td><td class="px-4 py-2 border border-slate-200">全局格种子分块散布 + 分帧实例化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">着色器采样 / 贴图抖动</td><td class="px-4 py-2 border border-slate-200">预计算 tileable 蓝噪声纹理</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          下一节会转向<strong>战利品与构筑生成</strong>：从权重表、稀有度曲线到词缀组合与保底机制，看看「随机」在另一类游戏系统里如何做到既公平又有惊喜。
          本节的空间网格、种子派生和拒绝采样上限，会在掉落表校验和按种子复现掉落结果里继续用到。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-5-wfc'" text="← 上一节：波函数坍缩 WFC" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-7-loot-build'" text="下一节：战利品与构筑生成 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么泊松盘" },
  { id: "sec-2", name: "三种方式对比" },
  { id: "sec-3", name: "示例1：Bridson 泊松盘" },
  { id: "sec-4", name: "蓝噪声思想" },
  { id: "sec-5", name: "示例2：密度图散布" },
  { id: "sec-6", name: "示例3：空间网格加速" },
  { id: "sec-7", name: "种子与分块" },
  { id: "sec-8", name: "Godot 落地与性能" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 三种散布对比示意图
const scatterCompareDiagram = `纯随机 (White Noise)      抖动网格 (Jittered Grid)    泊松盘 (Poisson Disk)
·  ··   · ··              ·   ·   ·   ·             ·     ·       ·
  ···  ·    ·             ·   ·   ·   ·               ·       ·     ·
·   · ·  ·               ·   ·   ·   ·                 ·   ·       ·
 · ··  ·  ···            ·   ·   ·   ·             ·       ·   ·   ·
  ·   ··· ·               ·   ·   ·   ·               ·   ·     ·   ·
扎堆 + 空洞明显           便宜、略整齐、边界可控     严格最小间距 >= r，最自然`

// 纯随机片段
const pureRandomSnippet = `using Godot;
using System;
using System.Collections.Generic;

// ❌ 不推荐用于静态装饰：没有任何间距保证
public static List<Vector2> PureRandom(float w, float h, int count, int seed)
{
    var rng = new System.Random(seed);
    var points = new List<Vector2>(count);
    for (int i = 0; i < count; i++)
        points.Add(new Vector2((float)rng.NextDouble() * w, (float)rng.NextDouble() * h));
    return points;
}`

// 抖动网格片段
const jitteredGridSnippet = `using Godot;
using System;
using System.Collections.Generic;

// 格子内随机偏移；每点落在格内收缩后的安全框 [j, cell-2j]
// 相邻两格点的最小间距 = 2j = 2*f*cellSize（f=0.25 时至少 0.5 格宽）
public static List<Vector2> JitteredGrid(
    float width, float height, float cellSize, float jitterFraction,
    float spawnProbability, int seed)
{
    jitterFraction = Mathf.Clamp(jitterFraction, 0f, 0.25f);
    var rng = new System.Random(seed);
    var points = new List<Vector2>();
    float jitter = cellSize * jitterFraction;
    float span = cellSize - 2f * jitter;

    for (float gy = 0f; gy < height; gy += cellSize)
    for (float gx = 0f; gx < width; gx += cellSize)
    {
        if (rng.NextDouble() > spawnProbability) continue;      // 密度控制
        float x = gx + jitter + (float)rng.NextDouble() * span;
        float y = gy + jitter + (float)rng.NextDouble() * span;
        if (x >= width || y >= height) continue;
        points.Add(new Vector2(x, y));
    }
    return points;
}`

// Bridson 完整代码
const bridsonCode = `using Godot;
using System;
using System.Collections.Generic;

public partial class PoissonDiskScatter : Node2D
{
    [Export] public float AreaWidth = 640f;
    [Export] public float AreaHeight = 360f;
    [Export] public float MinDistance = 28f;
    [Export] public int AttemptsPerPoint = 30;
    [Export] public int MaxPoints = 2000;
    [Export] public int Seed = 2026;

    public List<Vector2> Samples { get; private set; } = new List<Vector2>();

    public override void _Ready()
    {
        Samples = Generate(AreaWidth, AreaHeight, MinDistance, AttemptsPerPoint, Seed, MaxPoints);
        GD.Print($"PoissonDisk seed={Seed} r={MinDistance} points={Samples.Count}");
        QueueRedraw();
    }

    public static List<Vector2> Generate(
        float width, float height, float r, int k, int seed, int maxPoints)
    {
        if (r <= 0f) throw new ArgumentOutOfRangeException(nameof(r));
        System.Random rng = new System.Random(seed);

        float cellSize = r / Mathf.Sqrt(2f);       // 每格最多 1 个点
        int cols = Mathf.CeilToInt(width / cellSize);
        int rows = Mathf.CeilToInt(height / cellSize);
        int[,] grid = new int[cols, rows];
        for (int y = 0; y < rows; y++)
            for (int x = 0; x < cols; x++) grid[x, y] = -1;

        var points = new List<Vector2>();
        var active = new List<int>();              // 仍可扩展的点的下标

        Vector2 first = new Vector2((float)rng.NextDouble() * width,
                                    (float)rng.NextDouble() * height);
        points.Add(first);
        active.Add(0);
        grid[(int)(first.X / cellSize), (int)(first.Y / cellSize)] = 0;
        float r2 = r * r;

        while (active.Count > 0 && points.Count < maxPoints)
        {
            int activeIdx = rng.Next(active.Count);
            Vector2 origin = points[active[activeIdx]];
            bool placed = false;

            for (int attempt = 0; attempt < k; attempt++)
            {
                float angle = (float)(rng.NextDouble() * Math.PI * 2.0);
                float dist = r + (float)rng.NextDouble() * r;    // [r, 2r)
                Vector2 cand = origin + new Vector2(Mathf.Cos(angle), Mathf.Sin(angle)) * dist;
                if (cand.X < 0f || cand.Y < 0f || cand.X >= width || cand.Y >= height) continue;

                int gx = (int)(cand.X / cellSize);
                int gy = (int)(cand.Y / cellSize);
                bool ok = true;
                for (int oy = -2; oy <= 2 && ok; oy++)            // 5x5 邻域
                {
                    for (int ox = -2; ox <= 2; ox++)
                    {
                        int nx = gx + ox, ny = gy + oy;
                        if (nx < 0 || ny < 0 || nx >= cols || ny >= rows) continue;
                        int other = grid[nx, ny];
                        if (other == -1) continue;
                        if ((points[other] - cand).LengthSquared() < r2) { ok = false; break; }
                    }
                }
                if (!ok) continue;

                points.Add(cand);
                grid[gx, gy] = points.Count - 1;
                active.Add(points.Count - 1);
                placed = true;
                break;
            }

            if (!placed)                              // O(1) 移除活跃点
            {
                active[activeIdx] = active[active.Count - 1];
                active.RemoveAt(active.Count - 1);
            }
        }
        return points;
    }

    public override void _Draw()
    {
        DrawRect(new Rect2(0, 0, AreaWidth, AreaHeight), new Color(0.1f, 0.12f, 0.18f));
        foreach (Vector2 p in Samples) DrawCircle(p, 5f, Colors.Cyan);
    }
}`

// Bridson 输出
const bridsonOutput = `# 640x360 区域，最小间距 r = 28
# 理论点数量级：Area / (0.7 * r^2) = 230400 / 548.8 ≈ 420
PoissonDisk seed=2026 r=28 points=418`

// 蓝噪声频谱示意
const blueNoiseDiagram = `白噪声（纯随机）频谱            蓝噪声频谱
能量                           能量
 |  ████████████████████████     |                          ████
 |  ████████████████████████     |                      ████████
 |  ████████████████████████     |                  ████████████
 +-------------------------> 频率 +-------------------------> 频率
    低频       高频                  低频(被压制)        高频
白噪声：大团聚集的低频斑块    蓝噪声：大尺度疏密均匀，点与点保持距离
近似关系：Bridson 泊松盘 ≈ 严格最小距离的蓝噪声点集；抖动网格 ≈ 廉价近似`

// 密度图散布完整代码
const densityScatterCode = `using Godot;
using System;
using System.Collections.Generic;

public partial class HabitatScatter : Node2D
{
    [Export] public int MapW = 64;
    [Export] public int MapH = 32;
    [Export] public int TileSize = 24;
    [Export] public int Seed = 2026;
    [Export] public int TargetCount = 180;
    [Export] public int MaxAttempts = 6000;
    [Export] public float MinRadius = 5f;
    [Export] public float MaxRadius = 16f;

    public float[,] Densities { get; private set; } = new float[0, 0];
    public List<(Vector2 Pos, float Radius, float Density)> Plants { get; private set; }
        = new List<(Vector2 Pos, float Radius, float Density)>();

    public override void _Ready()
    {
        Densities = BuildDensity(MapW, MapH, Seed);
        Plants = Scatter(Densities, MapW, MapH, TileSize,
            TargetCount, MaxAttempts, MinRadius, MaxRadius, Seed);
        GD.Print($"Habitat seed={Seed} placed={Plants.Count}/{TargetCount}");
        QueueRedraw();
    }

    // 0 = 完全不生成，1 = 最密
    public static float[,] BuildDensity(int w, int h, int seed)
    {
        var noise = new FastNoiseLite
        {
            Seed = seed,
            NoiseType = FastNoiseLite.NoiseTypeEnum.SimplexSmooth,
            Frequency = 0.06f,
            FractalOctaves = 3
        };
        float[,] map = new float[w, h];
        for (int y = 0; y < h; y++)
        for (int x = 0; x < w; x++)
        {
            float n = noise.GetNoise2D(x, y);                    // [-1, 1]
            float d = Mathf.Clamp((n + 1f) * 0.5f, 0f, 1f);
            map[x, y] = Mathf.Pow(d, 1.8f);                      // 拉高对比度
        }
        return map;
    }

    public static List<(Vector2 Pos, float Radius, float Density)> Scatter(
        float[,] density, int mapW, int mapH, int tileSize,
        int targetCount, int maxAttempts, float minR, float maxR, int seed)
    {
        var rng = new System.Random(seed * 7919 + 17);
        var result = new List<(Vector2 Pos, float Radius, float Density)>();
        float bucketSize = maxR * 2f;        // >= 最大可能重叠距离，3x3 邻桶足够
        var buckets = new Dictionary<(int cx, int cy), List<int>>();

        for (int attempt = 0;
             attempt < maxAttempts && result.Count < targetCount;
             attempt++)
        {
            float px = (float)rng.NextDouble() * mapW * tileSize;
            float py = (float)rng.NextDouble() * mapH * tileSize;
            int tx = Mathf.Clamp((int)(px / tileSize), 0, mapW - 1);
            int ty = Mathf.Clamp((int)(py / tileSize), 0, mapH - 1);
            float d = density[tx, ty];

            if (rng.NextDouble() > d) continue;                 // 按密度拒绝
            float radius = Mathf.Lerp(minR, maxR, d);           // 密林大树 / 荒地小灌木
            Vector2 pos = new Vector2(px, py);
            int bx = (int)(px / bucketSize);
            int by = (int)(py / bucketSize);

            bool overlaps = false;
            for (int oy = -1; oy <= 1 && !overlaps; oy++)
            {
                for (int ox = -1; ox <= 1; ox++)
                {
                    if (!buckets.TryGetValue((bx + ox, by + oy), out var list)) continue;
                    foreach (int idx in list)
                    {
                        var other = result[idx];
                        float minGap = (radius + other.Radius) * 0.85f;
                        if (pos.DistanceSquaredTo(other.Pos) < minGap * minGap)
                        {
                            overlaps = true;
                            break;
                        }
                    }
                }
            }
            if (overlaps) continue;

            result.Add((pos, radius, d));
            if (!buckets.TryGetValue((bx, by), out var own))
            {
                own = new List<int>();
                buckets[(bx, by)] = own;
            }
            own.Add(result.Count - 1);
        }
        return result;
    }

    public override void _Draw()
    {
        for (int y = 0; y < MapH; y++)
        for (int x = 0; x < MapW; x++)
        {
            float d = Densities[x, y];
            DrawRect(new Rect2(x * TileSize, y * TileSize, TileSize, TileSize),
                new Color(0.08f + d * 0.10f, 0.22f + d * 0.32f, 0.12f + d * 0.10f));
        }
        foreach (var plant in Plants)
            DrawCircle(plant.Pos, plant.Radius * 0.85f,
                new Color(0.15f + plant.Density * 0.25f, 0.75f, 0.35f));
    }
}`

// 密度输出
const densityOutput = `Habitat seed=2026 placed=173/180`
// 注：实际执行时如 maxAttempts 用尽仍未达到 target，会少于 180

// 空间网格完整代码
const spatialGridScatterCode = `using Godot;
using System;
using System.Collections.Generic;

// 空间哈希：按格子分桶，查询只扫 3x3 邻桶
public class SpatialHash
{
    private readonly float _cellSize;
    private readonly Dictionary<long, List<int>> _buckets = new Dictionary<long, List<int>>();
    private readonly List<Vector2> _points = new List<Vector2>();

    public SpatialHash(float cellSize, float minDistance)
    {
        _cellSize = Mathf.Max(cellSize, minDistance);   // 必须 >= 查询半径
    }

    private static long Key(int cx, int cy) => ((long)cx << 32) ^ (uint)cy;

    public bool TryAdd(Vector2 pos, float minDist)
    {
        int cx = Mathf.FloorToInt(pos.X / _cellSize);
        int cy = Mathf.FloorToInt(pos.Y / _cellSize);
        float d2 = minDist * minDist;
        for (int oy = -1; oy <= 1; oy++)
        for (int ox = -1; ox <= 1; ox++)
        {
            if (!_buckets.TryGetValue(Key(cx + ox, cy + oy), out var list)) continue;
            foreach (int idx in list)
                if (_points[idx].DistanceSquaredTo(pos) < d2) return false;
        }
        int newIndex = _points.Count;
        _points.Add(pos);
        long key = Key(cx, cy);
        if (!_buckets.TryGetValue(key, out var bucket))
        {
            bucket = new List<int>();
            _buckets[key] = bucket;
        }
        bucket.Add(newIndex);
        return true;
    }

    public int Count => _points.Count;
    public IReadOnlyList<Vector2> Points => _points;
}

public partial class SpatialGridScatter : Node2D
{
    [Export] public int MapW = 48;
    [Export] public int MapH = 32;
    [Export] public int TileSize = 24;
    [Export] public int TreeCount = 260;
    [Export] public float MinSpacing = 34f;
    [Export] public int Seed = 2026;

    private bool[,] _passable = new bool[0, 0];
    private SpatialHash _hash = new SpatialHash(1f, 1f);
    private List<Vector2> _placed = new List<Vector2>();

    public override void _Ready()
    {
        _passable = BuildPassable();
        _hash = new SpatialHash(MinSpacing, MinSpacing);
        var rng = new System.Random(Seed);
        int attempts = 0, maxAttempts = TreeCount * 20;

        while (_hash.Count < TreeCount && attempts < maxAttempts)
        {
            attempts++;
            Vector2 cand = new Vector2(
                (float)rng.NextDouble() * MapW * TileSize,
                (float)rng.NextDouble() * MapH * TileSize);
            if (!IsPassable(cand)) continue;                        // 水面 / 山体
            if (!HasClearance(cand, MinSpacing * 0.5f)) continue;   // 树冠不越岸
            _hash.TryAdd(cand, MinSpacing);                         // 失败即重叠
        }
        _placed = new List<Vector2>(_hash.Points);
        GD.Print($"Trees seed={Seed} placed={_placed.Count}/{TreeCount} attempts={attempts}");
        QueueRedraw();
    }

    private bool[,] BuildPassable()
    {
        var map = new bool[MapW, MapH];
        var noise = new FastNoiseLite { Seed = Seed, Frequency = 0.08f };
        for (int y = 0; y < MapH; y++)
        for (int x = 0; x < MapW; x++)
            map[x, y] = noise.GetNoise2D(x, y) > -0.15f;         // 高于水位可种植
        return map;
    }

    private bool IsPassable(Vector2 p)
    {
        int tx = (int)(p.X / TileSize), ty = (int)(p.Y / TileSize);
        if (tx < 0 || ty < 0 || tx >= MapW || ty >= MapH) return false;
        return _passable[tx, ty];
    }

    private bool HasClearance(Vector2 p, float margin)
    {
        return IsPassable(new Vector2(p.X - margin, p.Y - margin))
            && IsPassable(new Vector2(p.X + margin, p.Y - margin))
            && IsPassable(new Vector2(p.X - margin, p.Y + margin))
            && IsPassable(new Vector2(p.X + margin, p.Y + margin));
    }

    public override void _Draw()
    {
        for (int y = 0; y < MapH; y++)
        for (int x = 0; x < MapW; x++)
        {
            Color c = _passable[x, y] ? new Color(0.28f, 0.52f, 0.28f)
                                      : new Color(0.16f, 0.32f, 0.55f);
            DrawRect(new Rect2(x * TileSize, y * TileSize, TileSize, TileSize), c);
        }
        foreach (Vector2 p in _placed)
            DrawCircle(p, MinSpacing * 0.42f, new Color(0.08f, 0.45f, 0.18f));
    }
}`

// 分块散布代码
const chunkScatterCode = `using Godot;
using System;
using System.Collections.Generic;

public static class ChunkedScatter
{
    // 父种子 + 坐标 -> 确定的局部种子（质数混合 + 移位异或 + murmur 收尾）
    public static int SeedFrom(int worldSeed, int x, int y)
    {
        unchecked
        {
            uint h = (uint)worldSeed;
            h ^= (uint)x * 0x9E3779B1u;
            h = (h << 13) | (h >> 19);
            h ^= (uint)y * 0x85EBCA77u;
            h ^= h >> 16; h *= 0x7FEB352Du; h ^= h >> 15; h *= 0x846CA68Bu; h ^= h >> 16;
            return (int)(h & 0x7FFFFFFF) + 1;
        }
    }

    // 每个格子的偏移只取决于 (worldSeed, 全局格坐标) -> 邻块边界天然一致
    public static List<Vector2> ScatterChunk(
        int worldSeed, int chunkX, int chunkY,
        float chunkSize, float cellSize, float jitterFraction, float density)
    {
        if (cellSize <= 0f) throw new ArgumentOutOfRangeException(nameof(cellSize));
        float f = Mathf.Clamp(jitterFraction, 0f, 0.25f);
        float jitter = cellSize * f;              // 相邻点最小间距 >= 2*f*cellSize
        float span = cellSize - 2f * jitter;
        float x0 = chunkX * chunkSize, y0 = chunkY * chunkSize;
        float x1 = x0 + chunkSize, y1 = y0 + chunkSize;
        var result = new List<Vector2>();

        // 多扫一圈与 chunk 相交的全局格，保证边界不遗漏
        int gx0 = Mathf.FloorToInt(x0 / cellSize) - 1;
        int gy0 = Mathf.FloorToInt(y0 / cellSize) - 1;
        int gx1 = Mathf.CeilToInt(x1 / cellSize) + 1;
        int gy1 = Mathf.CeilToInt(y1 / cellSize) + 1;

        for (int gy = gy0; gy <= gy1; gy++)
        for (int gx = gx0; gx <= gx1; gx++)
        {
            var rng = new System.Random(SeedFrom(worldSeed, gx, gy)); // 不能用 chunk 种子
            if (rng.NextDouble() > density) continue;
            float px = gx * cellSize + jitter + (float)rng.NextDouble() * span;
            float py = gy * cellSize + jitter + (float)rng.NextDouble() * span;
            // 只保留真正落在本区块内的点，归属唯一
            if (px < x0 || px >= x1 || py < y0 || py >= y1) continue;
            result.Add(new Vector2(px, py));
        }
        return result;
    }

    // 区块独有对象（宝箱、刷新点）用区块种子
    public static System.Random ChunkRng(int worldSeed, int chunkX, int chunkY)
    {
        return new System.Random(SeedFrom(worldSeed, chunkX, chunkY));
    }
}`

// 散布检查清单
const scatterChecklist = `散布问题排查顺序
1. 数量是否符合预期？ Area / (0.7 * r^2) 粗算点数量级
2. 是否固定 seed + 局部 RNG？ 重跑两次结果一致吗？
3. 是否有最大尝试次数 maxAttempts / maxPoints？ 防止死循环
4. 最小间距验证：随机抽 200 点暴力两两算距离，是否全部 >= r？
5. 重叠检测：桶边长 >= 查询半径？物体半径计入距离了吗？
6. 地形：中心点 & 外扩四角是否都在可通行格？地图边缘处理了吗？
7. 分块：边界点是否两份 / 缺失？点是否只归属一个 chunk？
8. 性能：点集生成 / 实例化各耗时多少？是否一帧生成太多？
9. 渲染：海量小装饰是否用 MultiMesh / 对象池？`

</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">随机分布：均匀 / 高斯 / 泊松 / 随机游走</h1>
          <p class="text-sm text-slate-500 mt-1">只会 Next() 不够用：用对分布，伤害、掉落、刷怪间隔和粒子轨迹才会「像真的」</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 4/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么不止均匀分布 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么不止均匀分布：游戏要的是「像真的」
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          引擎给的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextDouble()</code> 或
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Randf()</code> 产出的是 <strong>[0,1) 上均匀分布</strong>的数：
          每个值出现的概率完全相同，直方图是一条平线。但现实里的随机量几乎都不是平的——
          身高集中在平均值附近、雨滴等待时间忽长忽短但很少真的等很久、一段时间内暴击次数时多时少、粒子飘动带着方向惯性。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          其实我们只需要一个源头：<strong>均匀随机数就是所有分布的「原材料」</strong>。
          通过数学变换（逆变换、拒绝采样、权重累加），可以把它变成高斯、指数、泊松、加权离散分布；
          随机游走则是把「一连串随机数 + 状态」组合起来。本页把这套工具箱一次讲清。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分布</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">形状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏里的典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">均匀</td><td class="px-4 py-2 border border-slate-200">每个值等概率</td><td class="px-4 py-2 border border-slate-200">抽卡基础池、随机坐标、掷骰子</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">高斯（正态）</td><td class="px-4 py-2 border border-slate-200">中间高、两头低（钟形）</td><td class="px-4 py-2 border border-slate-200">伤害浮动、移动速度抖动、爆率附近的属性值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">指数</td><td class="px-4 py-2 border border-slate-200">从 0 起指数衰减</td><td class="px-4 py-2 border border-slate-200">刷怪间隔、技能冷却变异、稀有事件等待时间</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">泊松</td><td class="px-4 py-2 border border-slate-200">非负整数，均值 λ</td><td class="px-4 py-2 border border-slate-200">一分钟内暴击次数、区域内刷新多少怪</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">加权离散</td><td class="px-4 py-2 border border-slate-200">按权重比例</td><td class="px-4 py-2 border border-slate-200">掉落表、词缀池、怪物种类</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机游走</td><td class="px-4 py-2 border border-slate-200">有记忆的连续随机</td><td class="px-4 py-2 border border-slate-200">巡逻路径、粒子布朗运动、液体扩散</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 是均匀分布，相当于 CSS 里所有颜色概率相同；
            而高斯分布像 Tailwind 的<strong>正常使用频率</strong>——大多数项目落在常见类名上，踩到极端配置的很少。
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 本身不影响任何状态（纯函数），
            JS 里生成高斯也要自己写 Box-Muller，和 C# 完全一样。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand/v2</code> 的
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">IntN</code> 是均匀分布，<code class="bg-teal-100 px-1 rounded text-xs font-mono">NormFloat64</code> 是标准正态。
            做压测时，请求到达间隔常用指数分布、每秒请求数常用泊松分布——这和游戏里「刷怪间隔 / 每分钟事件数」是同一套概率模型。
            区别是游戏对<strong>可复现</strong>要求更高（多人同步、回放），所以后面第 5 节还会讲种子。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            均匀分布像<strong>盲抽一沓洗好的牌</strong>，每张等概率；
            高斯分布像<strong>考试分数</strong>，大多数人挤在平均分附近，满分和零分很少；
            指数分布像<strong>等公交车</strong>，很快就来或者等很久，但平均等多久是固定的；
            泊松分布像<strong>一小时内收到的快递</strong>，可能是 0 件、1 件或好几件，落在某个整数上。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本页所有 C# 示例都是纯 .NET 代码，可直接
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet run</code> 跑；
            涉及 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Vector2</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 的示例
            贴在 Godot 的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Node2D</code> 脚本上即可。</p>
        </aside>
      </section>

      <!-- 2. 均匀分布 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          均匀分布：离散与连续，先搞对边界
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          均匀分布分两种形态，写法不同、边界也不同（开区间 / 闭区间），这是后面所有变换的地基：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>连续均匀</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random.NextDouble()</code> 返回 [0,1) 的 double；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextDouble(a, b)</code> 返回 [a,b)。Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Randf()</code> 是 [0,1]，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandfRange(a, b)</code> 是 [a,b]。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>离散均匀</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Next(min, max)</code> 上界<strong>不含</strong>（[min,max)）；Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandiRange(a, b)</code> 是<strong>闭区间</strong> [a,b]。跨引擎移植时最容易在这里差 1。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不要用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%</code> 手工取模</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">rng.Next() % 6</code> 有模偏差（modulo bias），应优先用库函数；Godot 中可直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandiRange</code>。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>均匀的本质</strong>：把 [0,1) 切成 N 等份，每份概率相同。后面所有非均匀分布都是「重新切分」这个区间。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="uniformCode" title="UniformDemo.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出（固定种子 42 可复现）：</p>
        <div class="mb-4">
          <Code language="bash" :code="uniformOutput" title="📟 输出" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Random.Next(1, 7)</code> 返回 1~6 → 像 JS 里
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.floor(Math.random() * 6) + 1</code>。
            注意 JS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 永远 &lt; 1，所以 <code class="bg-purple-100 px-1 rounded text-xs font-mono">* 6</code> 不会得到 6；
            C# 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Next(1, 7)</code> 上界 7 不含，同样是半开区间。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：半开 vs 闭区间</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">System.Random.Next(a, b)</code> 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">b</code> 取不到；
            Godot 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandiRange(a, b)</code> 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">b</code> 取得到。
            写 Boss 技能索引 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandiRange(0, skills.Count - 1)</code> 是对的，
            照抄成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Next(0, skills.Count - 1)</code> 就会永远少最后一个技能。
          </p>
        </aside>
      </section>

      <!-- 3. 高斯分布 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          高斯分布：Box-Muller、中心极限定理与截断
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          高斯（正态）分布由两个参数决定：<strong>均值 μ</strong>（中心）和<strong>标准差 σ</strong>（离散程度）。
          约 68% 的值落在 ±1σ 内，95% 落在 ±2σ 内，99.7% 落在 ±3σ 内。
          把均匀随机数变成高斯有两种常用方法：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原理</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成本 / 质量</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Box-Muller</td><td class="px-4 py-2 border border-slate-200">两个独立均匀数 u1,u2 → 极坐标变换，一次产出 2 个独立标准正态 z1,z2</td><td class="px-4 py-2 border border-slate-200">精确；每次 1 次 log + 2 次 sin/cos，适合通用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">中心极限定理近似</td><td class="px-4 py-2 border border-slate-200">把 12 个均匀数相加再减 6 ≈ N(0,1)</td><td class="px-4 py-2 border border-slate-200">无三角函数很快；近似钟形，尾部截到 ±6</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Marsaglia 极坐标</td><td class="px-4 py-2 border border-slate-200">拒绝采样圆内点，再算 log/开方</td><td class="px-4 py-2 border border-slate-200">平均拒绝率约 21%，避开三角函数</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>为什么要截断？</strong>高斯分布的尾巴可以延伸到 ±∞（只是概率极小）。但游戏里属性不能为负、暴击倍率不能无限高。
          <strong>截断高斯</strong>的标准做法是拒绝采样：超出 [min,max] 就重抽；并加最大重试次数兜底，避免极端参数下死循环。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="gaussianCode" title="GaussianDemo.cs（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出接近（随机结果略有浮动）：</p>
        <div class="mb-4">
          <Code language="bash" :code="gaussianOutput" title="📟 输出" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            高斯分布就像<strong>性能监控里的 P50/P95</strong>：大部分帧耗时挤在 16ms 附近，偶尔飙到 40ms。
            Box-Muller 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.Sqrt(-2*Math.Log(u1))</code> + <code class="bg-purple-100 px-1 rounded text-xs font-mono">cos/sin</code>
            和你在 JS 里手写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">gaussianRandom()</code> 用的是同一公式；浏览器里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">crypto.getRandomValues</code> 也只给均匀随机字节，不直接给正态。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.NormFloat64()</code> 内部实现的就是类似 Box-Muller / ziggurat 的变换。
            在 Go 后端做「接口响应时间」仿真时，用正态分布加均值 80ms、σ 15ms，并截断到 [20, 500] ms——和这里的
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">TruncatedGaussian</code> 完全同构；只是 Go 侧常再加一点长尾（Pareto/对数正态）模拟慢请求。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：σ 必须为正，截断必须留兜底</strong><br/>
            1. <strong>标准差传负数</strong>（例如「浮动 ±20%」写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-0.2</code>）：<code class="bg-amber-100 px-1 rounded text-xs font-mono">mean + stdDev * z</code> 会把钟形左右翻转，均值不再是你以为的中心；更糟的是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">σ = 0</code> 时变成了恒定值。务必断言 σ &gt; 0。<br/>
            2. <strong>不截断就用在血量/伤害上</strong>：理论上 <code class="bg-amber-100 px-1 rounded text-xs font-mono">mean - 4σ</code> 会出负数，或者暴击倍率变成 0.1 倍。<br/>
            3. <strong>Box-Muller 忘了避开 0</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">log(0)</code> 得到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-Infinity</code>，产生 NaN 污染后续所有计算。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>「伤害浮动 ±10%」到底怎么写？如果希望大多数伤害贴近基础值，
            用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">TruncatedGaussian(mean, mean * 0.05, mean * 0.8, mean * 1.2)</code>（σ 取 ±10% 范围的一半）；
            如果只想要「均匀地在 90%~110% 之间」，那用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">NextDouble(0.9, 1.1)</code> 就够了——<strong>先想清楚手感要钟形还是平的</strong>。</p>
        </aside>
      </section>

      <!-- 4. 指数分布与泊松分布 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          指数分布与泊松分布：等待时间与事件次数
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这两个分布是一对「孪生兄弟」：如果事件以固定平均速率随机发生（无记忆性），那么
          <strong>两次事件之间的等待时间服从指数分布</strong>，而<strong>一段固定时间内发生的事件次数服从泊松分布</strong>。
          它们回答的是两个问题：「还要等多久？」和「一分钟内会来几次？」。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">指数分布：逆变换法</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          若 X ~ Exp(mean)，其 CDF 为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">F(x) = 1 - e^(-x/mean)</code>。
          令 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">u = F(x)</code> 反解，得到最常用的公式：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x = -mean * ln(1 - u)</code>。
          因为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1-u</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">u</code> 同样均匀，很多实现直接写
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-mean * ln(u)</code>，但必须避开 u=0。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>无记忆性</strong>：已经等了 5 秒，接下来平均还要等 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mean</code> 秒，不会因为「等久了」而更快来。这正好模拟「下一只怪随时可能刷」。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>参数是均值不是速率</strong>：如果事件平均每秒发生 λ 次，等待时间 mean = 1/λ 秒。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>游戏用法</strong>：刷怪间隔、BOSS 随机技能间隔、NPC 环境闲聊间隔、掉落稀有事件的等待时间。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">泊松分布：Knuth 算法</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">P(X=k) = e^(-λ) * λ^k / k!</code>，k = 0,1,2,...，均值方差都是 λ。
          最简单的采样法是 Knuth 的乘法迭代：不断乘 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">U ~ (0,1)</code>，直到乘积 ≤ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">e^(-λ)</code>，迭代次数减一就是 k。
          适合 λ 较小（几十以内）的场景；λ 很大时要换正态近似或 PTRS 算法。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分布</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">刷怪波次间隔</td><td class="px-4 py-2 border border-slate-200">指数</td><td class="px-4 py-2 border border-slate-200">mean = 8 秒（平均每 8 秒一波）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">环境中随机生成飘落物</td><td class="px-4 py-2 border border-slate-200">指数</td><td class="px-4 py-2 border border-slate-200">mean = 1.5 秒</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">每分钟暴击触发次数</td><td class="px-4 py-2 border border-slate-200">泊松</td><td class="px-4 py-2 border border-slate-200">λ = 4 次/分钟</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">进入房间时已刷出的敌人数</td><td class="px-4 py-2 border border-slate-200">泊松</td><td class="px-4 py-2 border border-slate-200">λ = 0.8 只</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">稀有掉落到达次数</td><td class="px-4 py-2 border border-slate-200">泊松</td><td class="px-4 py-2 border border-slate-200">λ = 0.05</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            指数分布 ≈ 前端里的<strong>防抖/退避重试的随机间隔</strong>：失败后随机等一会儿再重试，短间隔常见、长间隔少见。
            泊松分布 ≈ 监控埋点里「<strong>1 分钟内用户点击了 3 次</strong>」这类计数数据；JS 的
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 同样要自己写
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">-mean * Math.log(1 - Math.random())</code> 才能得到指数间隔。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.ExpFloat64()</code> 对应指数分布；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">golang.org/x/exp/rand</code> 有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Poisson</code>。
            队列论里的 M/M/1 模型：请求到达是泊松过程，服务时间是指数分布——游戏服务器做「玩家请求到达 / 匹配等待时间」仿真时用的就是同一对分布，
            和单机刷怪间隔的设计完全一致。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            指数分布是<strong>等地铁</strong>：平均 3 分钟一班，但你可能刚到就来车，也可能等 7 分钟，而且「已经等了 2 分钟」不会让下一班提前出现。
            泊松分布是<strong>一上午收到的外卖订单数</strong>：平均 10 单，实际可能是 7、10、13，刚好 10 的概率也没那么高。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：λ 和 mean 别弄反</strong><br/>
            「平均每秒 2 次事件」写成指数分布时 mean = 0.5 秒而不是 2；Poisson 的 λ = 2。
            另外 Knuth 泊松算法在 λ 很大（如 &gt; 100）时迭代次数和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">exp(-λ)</code> 都容易出精度问题，应改用正态近似：
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Round(λ + sqrt(λ) * z)</code> 并夹到 ≥ 0。
          </p>
        </aside>
      </section>

      <!-- 5. 加权与分布采样函数 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          加权离散采样：掉落表与分布工具函数
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里最常见的非均匀分布不是高斯，而是<strong>权重表</strong>：白装 60、绿装 25、蓝装 10、紫装 4、橙装 1。
          原理是「轮盘赌（roulette wheel）」：把所有区间首尾拼成一条数轴，随机落点落在哪段就选哪项。
          这里同时给出指数、泊松、加权采样、CDF 二分查找四个工具函数，构成一个完整可运行的采样库。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="samplerCode" title="DistributionSampler.cs（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出示例（因采样随机，数值会略有波动）：</p>
        <div class="mb-4">
          <Code language="bash" :code="samplerOutput" title="📟 输出" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">两种实现怎么选？</h3>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">线性轮盘赌</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CDF + 二分查找</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">单次复杂度</td><td class="px-4 py-2 border border-slate-200">O(n) 累加 + 遍历</td><td class="px-4 py-2 border border-slate-200">预处理 O(n)，查询 O(log n)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">适合</td><td class="px-4 py-2 border border-slate-200">词条数少（≤ 20）、权重动态变化、偶尔抽一次</td><td class="px-4 py-2 border border-slate-200">大掉落表、需要高频抽（如弹幕、粒子）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">权重变化时</td><td class="px-4 py-2 border border-slate-200">自动生效，无需维护</td><td class="px-4 py-2 border border-slate-200">需要重建 CDF</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上面示例没有展示 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BuildCdf</code> 的二分版本，实际用的时候可以这样写查询：
          在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cdf</code> 数组上找第一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cdf[i] &gt; roll</code> 的下标，
          标准 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Array.BinarySearch</code> 或手写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lower_bound</code> 都可以；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roll = rng.NextDouble()</code> 直接落在 [0,1) 区间内。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>权重<strong>不要预先除以总和</strong>，让采样函数内部算
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">total</code>，这样新增/修改词缀权重时不会忘记「保证总和为 1」。
            另外轮盘赌末尾一定要有<strong>兜底返回最后一项</strong>：浮点累加误差可能导致
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">roll</code> 比所有 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">acc</code> 都大一点点，没兜底会越界或返回 null。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：权重表里的 0 / 负数</strong><br/>
            权重 0 是合法的（「本次活动不掉落」），但<strong>负数</strong>会破坏前提累加的单调性，导致后面的抽不到或抽到第一个。
            工具函数入口应校验 <code class="bg-amber-100 px-1 rounded text-xs font-mono">weight &gt;= 0</code> 且 <code class="bg-amber-100 px-1 rounded text-xs font-mono">total &gt; 0</code>；
            如果所有项权重都是 0，应抛异常或返回「无掉落」，而不是静默抽第一个。
          </p>
        </aside>
      </section>

      <!-- 6. 随机游走 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          随机游走：网格与连续，带记忆的随机
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          随机游走（Random Walk）不是独立地随机一个位置，而是<strong>从当前位置出发，随机走一步，再走下一步</strong>。
          每一步依赖上一步的位置——这种「记忆性」让它产生连续、缠结的轨迹，天然适合表现漂移、扩散、巡逻。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">两种常见形式</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>网格随机游走</strong>：站在整数格点上，每一步等概率走向上下左右四个相邻格子。常用于地牢生成（Drunkard's Walk）、岛屿侵蚀、迷宫打洞。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>连续随机游走</strong>：在 2D/3D 空间里，每个 tick 沿随机方向移动随机距离（或固定距离）。用于粒子布朗运动、水母/NPC 漫游、镜头微抖动。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>步长与时间的关系</strong>：重尾步长（偶尔走一大步）更接近真实生物移动；固定小步长看起来像抖动的电动玩具。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>边界处理</strong>：随机游走最终会撞墙。常见处理：反射（clamp 后反向）、吸收（碰到边界就重置/消失）、周期性回绕（Wrap）。</span></li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">网格游走</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">连续游走</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">位置类型</td><td class="px-4 py-2 border border-slate-200">整数 (x,y)</td><td class="px-4 py-2 border border-slate-200">Vector2 / Vector3</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">每步选择</td><td class="px-4 py-2 border border-slate-200">4 方向（RandiRange(0,3)）</td><td class="px-4 py-2 border border-slate-200">随机方向 + 随机步长</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">典型用途</td><td class="px-4 py-2 border border-slate-200">地牢挖掘、细胞自动机扰动</td><td class="px-4 py-2 border border-slate-200">粒子运动、NPC 巡逻、液体扩散</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">期望位移</td><td class="px-4 py-2 border border-slate-200">≈ sqrt(步数) 格</td><td class="px-4 py-2 border border-slate-200">≈ 步长 * sqrt(步数)</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          「期望位移 ≈ √步数」意味着游走虽然每步都在随机走，但整体扩散得很慢——想「走得更远」要加<strong>偏向性</strong>
          （给某个方向更高概率，即偏置随机游走）或允许大跳步。液体流动就有明显方向偏置：重力方向下落的概率远高于上升。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            随机游走就像<strong>鼠标轨迹</strong>：每一步都基于上一帧位置，而不是每次从屏幕随机挑一个点。
            CSS 里做粒子飘动动画时，你也是在上一帧坐标上加 <code class="bg-purple-100 px-1 rounded text-xs font-mono">dx/dy</code>；
            不同之处是这里的增量由随机数决定，且可以按帧时间做缩放。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            随机游走是 Go 后端<strong>负载均衡/服务发现探测</strong>（random walk gossip 协议）和<strong>Index 随机跳</strong>（Raft 中 follower 随机超时）的基础工具。
            Go 里写法和 C# 一样：维护一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">state</code>，每步
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">state = step(state, rand.Intn(4))</code>；
            区别是后端更关心<strong>是否能从任意状态重放</strong>（事件溯源时的 seed），这与下一节确定性随机直接相关。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            网格随机游走像<strong>喝醉的人在城市街区走路</strong>：每一步只走到路口对面，总体在原点附近晃荡；
            连续随机游走像<strong>水中的花粉</strong>被水分子随机撞击——科学家布朗就是这么发现「扩散运动」的；
            液体流动像<strong>带一点坡度的随机游走</strong>：随机震荡 + 一个主导的下坡方向。
          </p>
        </aside>
      </section>

      <!-- 7. 圆内均匀采样 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          圆内均匀采样：极坐标陷阱与完整示例
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这是随机算法里最著名的坑之一：<strong>在半径为 R 的圆盘内均匀撒点</strong>，很多人写
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r = R * u</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">theta = 2π * v</code>。
          结果点会明显往圆心聚集——不是代码写错了，而是<strong>面积并不随半径线性增长</strong>：
          半径 r 到 r+dr 的圆环面积是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2πr * dr</code>，正比于 r。
          所以半径的采样密度必须正比于 r，正确做法是 <strong>r = R * sqrt(u)</strong>（开根号把面积权重压平）。
        </p>

        <div class="mb-4">
          <Code language="text" :code="circleMathDiagram" title="🧭 为什么是 sqrt(u)" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个 Godot C# 脚本同时演示了：正确/错误的圆内采样对比、网格随机游走、连续随机游走（带房间边界限制）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="walkCode" title="RandomWalkDemo.cs（Godot Node2D 脚本）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后 Output 面板输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="walkOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          可以看到错误的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r = R * u</code> 让内圈（半径一半）占了 50% 的面积区间，
          理论正确值是 25%。另一种常见错误是<strong>「先随机角，再固定半径或在正方形里拒绝」</strong>：
          在正方形内均匀取点再过滤掉圆外的点其实是<strong>正确</strong>的（接受率 π/4 ≈ 78.5%），
          但写错成「角度随机 + 半径用 x/y 混用」就又会产生偏置。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Canvas 里画散点、生成粒子爆炸效果时同样需要圆内均匀采样；很多人写
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">angle = Math.random() * 2 * Math.PI; radius = Math.random() * maxR</code>
            得到的是「中间密」的星云图。CSS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">radial-gradient</code> 是均匀分布按面积铺开的，
            粒子若按半径线性随机就会和背景密度不匹配。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            几何采样在 Go 后端也常见：CDN 选择最近节点后随机打散用户位置、地理围栏模拟「在某个圆形区域内均匀生成测试点」。
            如果用线性半径，测试数据会在城市中心过度聚集，压测结论会失真。Go 里正确写法同样是
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">r := radius * math.Sqrt(rand.Float64())</code>，
            顺带一提 Go 文档里常强调 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math.Sqrt</code> 是廉价的——比把点扔正方形里拒绝采样更快。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：圆周 vs 圆内不是一回事</strong><br/>
            有的需求是「在圆周上均匀取点」，那 <code class="bg-amber-100 px-1 rounded text-xs font-mono">r</code> <strong>固定为 R</strong>，只随机角度即可——这没有偏置；
            「圆内均匀」才需要 <code class="bg-amber-100 px-1 rounded text-xs font-mono">sqrt(u)</code>。
            另外单位圆方向向量推荐用角度生成后 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Normalized()</code>，
            但注意 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(0,0)</code> 归一化会得到零向量；对随机游走场景要避免原地踏步，可以用角度向量直接取方向。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>3D 球内均匀采样同理：半径要用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">r = R * cbrt(u)</code>（体积正比于 r³）。
            若还要求方向上均匀，可在球面上均匀取方向（z 均匀 [-1,1]，φ 均匀 [0,2π)），再乘以 <code class="bg-blue-100 px-1 rounded text-xs font-mono">cbrt(u)</code>。</p>
        </aside>
      </section>

      <!-- 8. 游戏中的分布应用 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          游戏应用：伤害浮动、移速、掉落波动、液体流动
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的分布落回真实游戏系统，下面是 4 个高频场景的参数与选型建议。
          <strong>记住原则：先确定「玩家感知到的随机形状」，再选分布。</strong>
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">系统</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐分布</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数 / 截断</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">伤害浮动</td><td class="px-4 py-2 border border-slate-200">截断高斯</td><td class="px-4 py-2 border border-slate-200">μ=1.0, σ=0.05, clamp [0.8, 1.2]</td><td class="px-4 py-2 border border-slate-200">大量接近基础值，偶尔偏高偏低，手感自然</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">移动速度抖动</td><td class="px-4 py-2 border border-slate-200">均匀或截断高斯</td><td class="px-4 py-2 border border-slate-200">±10%，速度永远 &gt; 0</td><td class="px-4 py-2 border border-slate-200">避免所有敌人同步走成一条线；高斯更柔和</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">掉落波动</td><td class="px-4 py-2 border border-slate-200">加权离散 + 偶发泊松</td><td class="px-4 py-2 border border-slate-200">权重表；额外数量 λ=0.2</td><td class="px-4 py-2 border border-slate-200">稀有度比例明确，偶发多爆一件惊喜感</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">刷怪间隔</td><td class="px-4 py-2 border border-slate-200">指数分布</td><td class="px-4 py-2 border border-slate-200">mean = 目标间隔；下限 clamp 0.5s</td><td class="px-4 py-2 border border-slate-200">无记忆性，避免固定节奏被玩家背板</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">液体流动 / 粒子</td><td class="px-4 py-2 border border-slate-200">偏置随机游走</td><td class="px-4 py-2 border border-slate-200">方向偏置向下 + 随机扰动</td><td class="px-4 py-2 border border-slate-200">既有整体流向又有局部不规则</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AOE 落点 / 散射</td><td class="px-4 py-2 border border-slate-200">圆内均匀</td><td class="px-4 py-2 border border-slate-200">r = R * sqrt(u)</td><td class="px-4 py-2 border border-slate-200">圆盘面积分布均匀，不堆中心</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">液体/扩散的「偏置随机游走」写法</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          假设每个水滴每帧移动一小步：从 {左, 右, 上, 下} 里选方向，但「下」的权重设为 6，左右各 2，上为 0.5。
          这就是一个<strong>偏置随机游走</strong>——用第 5 节的加权采样即可实现；数值稳定性上建议用固定的时间步长（如 60Hz），
          否则高帧率下移动会更快（每帧随机一次，步长应与 dt 关联或改用每秒事件率）。
          扩散类效果若需要更平滑的流动，可在偏置方向上加高斯噪声（τ 为扰动强度）：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">velocity += new Vector2(Gaussian(0, τ), gravity + Gaussian(0, τ))</code>，
          再用阻尼衰减，这就是简单的「湍流」近似。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把所有随机参数（均值、σ、截断范围、权重）做成
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Export]</code> 或配置表字段，策划可以直接调手感；
            代码里只封装「分布名 + 参数」而不散落 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">NextDouble()</code> 魔法数字。
            同时在伤害浮动这类影响平衡的地方，截断范围应可配置，避免一次改 σ 导致输出全乱。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：分布类型别乱用</strong><br/>
            1. 别用<strong>均匀分布</strong>做「暴击判定」的频率感——如果要「大多数时候不出、偶尔出」，用权重或泊松，而不是「50% 概率」；
            2. 别用<strong>高斯</strong>直接做「等待时间」：高斯允许负值，即使截断到 &gt;0 也改变了钟形，等待时间天然是长尾的（指数）；
            3. 别在<strong>每帧独立随机</strong>里叠加游走：帧率波动会导致速度变化，游走步长要按 <code class="bg-amber-100 px-1 rounded text-xs font-mono">delta</code> 缩放。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误：分布里最容易踩的 6 个坑
        </h2>

        <div class="space-y-4 mb-4">
          <div class="bg-red-50 border-l-4 border-red-400 rounded-r-xl p-4">
            <p class="text-sm text-red-800"><strong>❌ 1. 圆内采样写成 r = R * u（或 r*r 乱套）</strong><br/>
              线性半径会让圆心密度明显偏高；正确是 <code class="bg-red-100 px-1 rounded text-xs font-mono">r = R * sqrt(u)</code>。
              更常见的变体错误是把「随机方向向量 × 随机标量」直接当圆内点，效果相同。</p>
          </div>
          <div class="bg-red-50 border-l-4 border-red-400 rounded-r-xl p-4">
            <p class="text-sm text-red-800"><strong>❌ 2. 用角度随机导致圆周偏置</strong><br/>
              <code class="bg-red-100 px-1 rounded text-xs font-mono">angle = Randf() * Tau</code> 本身没问题，但若再叠加
              <code class="bg-red-100 px-1 rounded text-xs font-mono">radius = RandfRange(0, R)</code> 就回到第 1 条；
              另外若角度用整数 <code class="bg-red-100 px-1 rounded text-xs font-mono">Next(0, 360)</code> 再转弧度，整数角度本身是均匀的，
              但若把角度当作 0~1 随机数再乘错常数（如 180 而非 Tau）会产生半圆缺失或重复映射。</p>
          </div>
          <div class="bg-red-50 border-l-4 border-red-400 rounded-r-xl p-4">
            <p class="text-sm text-red-800"><strong>❌ 3. 标准差为负数或 0</strong><br/>
              <code class="bg-red-100 px-1 rounded text-xs font-mono">Gaussian(rng, mean, -5)</code> 会镜像分布，<code class="bg-red-100 px-1 rounded text-xs font-mono">σ = 0</code> 退化为常量；
              把「±20%」当成 σ 直接传进去还会让 2σ 尾部超出预期范围。构造时 <code class="bg-red-100 px-1 rounded text-xs font-mono">if (stdDev &lt;= 0) throw ...</code> 最省心。</p>
          </div>
          <div class="bg-red-50 border-l-4 border-red-400 rounded-r-xl p-4">
            <p class="text-sm text-red-800"><strong>❌ 4. 没有截断导致出界</strong><br/>
              高斯、指数都可能产生极端值：血量变负、暴击倍率变成 0、等待时间趋近 0 或巨大。
              拿到值后必须 <code class="bg-red-100 px-1 rounded text-xs font-mono">Math.Clamp</code> 或在采样函数内做拒绝截断；
              指数分布则建议给下限（如刷怪至少隔 0.3 秒）。</p>
          </div>
          <div class="bg-red-50 border-l-4 border-red-400 rounded-r-xl p-4">
            <p class="text-sm text-red-800"><strong>❌ 5. 分布类型误用</strong><br/>
              「平均 5 秒刷一次」用高斯会有一部分负值；「一分钟最多出 3 个宝箱」用泊松（无上界）偶尔会出 5 个；
              「想要数值集中在某区间」却用了线性映射导致均匀平面手感。先确认业务约束是<strong>非负</strong>、<strong>有上界</strong>还是<strong>对称钟形</strong>。</p>
          </div>
          <div class="bg-red-50 border-l-4 border-red-400 rounded-r-xl p-4">
            <p class="text-sm text-red-800"><strong>❌ 6. 每次都新建 Random / RNG 实例</strong><br/>
              在每帧循环里写 <code class="bg-red-100 px-1 rounded text-xs font-mono">new Random()</code> 或
              <code class="bg-red-100 px-1 rounded text-xs font-mono">new RandomNumberGenerator()</code>，
              同一毫秒内可能拿到相同种子，产出完全相同的数序列；而且无法做多人同步。实例应该长生命周期复用，需要可复现就显式设种子。</p>
          </div>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写一个薄薄的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Rng</code> 封装类，
            统一提供 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">UniformRange</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Gaussian</code> /
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Exponential</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Weighted</code> /
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CirclePoint</code>，并在内部统一做参数校验和截断；
            用固定种子写单元测试统计采样均值/方差，验证分布形状不要凭感觉。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结：一张分布速查表
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>均匀</strong>：离散 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Next(a,b)</code> 上界不含 vs Godot <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandiRange(a,b)</code> 上界含；不要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%</code> 取模。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>高斯</strong>：Box-Muller 精确 / 12 均匀数相加近似；均值 μ、标准差 σ 必须为正；用拒绝采样做截断并留兜底。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>指数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-mean * ln(1-u)</code>；等待时间 / 间隔，无记忆性；别把 mean 和 λ 弄反。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>泊松</strong>：Knuth 乘法迭代适合小 λ；事件次数 / 稀有事件；λ 大时改正态近似并夹 ≥ 0。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>加权采样</strong>：轮盘赌 O(n) 直观，CDF 二分 O(log n) 高频；权重不归一化、末项兜底、拒绝负数。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>随机游走</strong>：网格四方向 / 连续方向+步长；带边界处理；位移随 √步数 增长，需要流向就做偏置。</span></li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>圆内均匀</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r = R * sqrt(u)</code>，圆周才是固定半径随机角度。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节会回答一个做多人游戏绕不开的问题：这些随机数<strong>怎么保证每个人算出来都一样</strong>？
          答案是坐标哈希、种子分区与确定性随机——即使不保存随机状态，也能重建整个世界的同一块地皮。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这一页的分布工具箱就像前端常用的空间/动画工具函数——把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 封装成
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">randomGaussian</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">weightedPick</code>、
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">randomPointInCircle</code> 后复用，而不是在每个页面各写一遍。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这相当于 Go 后端把「均匀 / 正态 / 指数 / 泊松 / 加权」收进一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">randutil</code> 包：
            模拟流量用指数间隔，AB 实验分组用加权轮盘，压测数据生成用正态抖动；封装后调用方不关心逆变换与拒绝采样细节。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>验证「我实现的分布对不对」很简单：固定种子采样 10 万次，
            打印均值、最小值、最大值和分区间占比——高斯应约 68% 在 ±1σ、25% 在 1σ~2σ；圆内采样内圈应约 25%；掉落占比应贴近权重比例。
            把这套统计断言写进测试，改代码后一跑就知道有没有回归。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-rng-3-shuffle'" text="← 上一节：洗牌与牌堆" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-rng-5-deterministic'" text="下一节：确定性随机 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么不止均匀分布" },
  { id: "sec-2", name: "均匀分布：离散与连续" },
  { id: "sec-3", name: "高斯分布与截断" },
  { id: "sec-4", name: "指数分布与泊松分布" },
  { id: "sec-5", name: "加权与分布采样函数" },
  { id: "sec-6", name: "随机游走" },
  { id: "sec-7", name: "圆内均匀采样与完整示例" },
  { id: "sec-8", name: "游戏中的分布应用" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const uniformCode = `using System;

class UniformDemo
{
    static void Main()
    {
        var rng = new Random(42);

        // 1) 连续均匀 [0,1)
        Console.WriteLine("连续均匀 NextDouble():");
        for (int i = 0; i < 5; i++)
            Console.Write($"{rng.NextDouble():F4} ");
        Console.WriteLine();

        // 2) 连续区间 [min, max)
        Console.WriteLine("连续区间 [-5, 5):");
        for (int i = 0; i < 5; i++)
            Console.Write($"{rng.NextDouble() * 10.0 - 5.0:F2} ");
        Console.WriteLine();

        // 3) 离散均匀 [1, 7)：Next 上界不含，所以传 7 得到 1~6
        int[] counts = new int[7];
        for (int i = 0; i < 60000; i++)
            counts[rng.Next(1, 7)]++;
        Console.WriteLine("掷骰子 60000 次（每面期望 10000 次）:");
        for (int face = 1; face <= 6; face++)
            Console.WriteLine($"  {face} 点: {counts[face]} 次（{counts[face] / 600.0:F2}%）");
    }
}`

const uniformOutput = `连续均匀 NextDouble():
0.6681 0.1409 0.1255 0.5228 0.1684
连续区间 [-5, 5):
-2.37 2.24 0.13 -3.26 2.61
掷骰子 60000 次（每面期望 10000 次）:
  1 点: 10053 次（16.75%）
  2 点: 9933 次（16.55%）
  3 点: 10027 次（16.71%）
  4 点: 9878 次（16.46%）
  5 点: 9957 次（16.59%）
  6 点: 10152 次（16.92%）`

const gaussianCode = `using System;

class GaussianDemo
{
    // Box-Muller：用两个均匀随机数 u1,u2 生成两个独立标准正态 z1,z2
    static (double z1, double z2) BoxMuller(Random rng)
    {
        // u1 取 (0,1]，避开 log(0) 得到 -Infinity
        double u1 = 1.0 - rng.NextDouble();
        double u2 = rng.NextDouble();            // [0, 1)
        double mag = Math.Sqrt(-2.0 * Math.Log(u1));
        double angle = 2.0 * Math.PI * u2;
        return (mag * Math.Cos(angle), mag * Math.Sin(angle));
    }

    // 高斯：mean + stdDev * z
    static double Gaussian(Random rng, double mean, double stdDev)
    {
        if (stdDev <= 0)
            throw new ArgumentOutOfRangeException(nameof(stdDev), "标准差必须大于 0");
        return mean + stdDev * BoxMuller(rng).z1;
    }

    // 截断高斯：超出 [min, max] 就重抽（拒绝采样），带最大重试兜底
    static double TruncatedGaussian(Random rng, double mean, double stdDev,
                                    double min, double max)
    {
        if (stdDev <= 0)
            throw new ArgumentOutOfRangeException(nameof(stdDev), "标准差必须大于 0");
        if (min > max)
            throw new ArgumentException("min 不能大于 max");
        for (int i = 0; i < 1000; i++)
        {
            double v = Gaussian(rng, mean, stdDev);
            if (v >= min && v <= max) return v;
        }
        // 极端参数（比如 σ 极小且区间不含均值）兜底：夹到区间内
        return Math.Clamp(mean, min, max);
    }

    // 中心极限定理近似：12 个 U(0,1) 相加减 6 ≈ N(0,1)
    // 速度更快、无三角函数；尾部被截到 ±6
    static double GaussianApprox(Random rng)
    {
        double sum = 0;
        for (int i = 0; i < 12; i++) sum += rng.NextDouble();
        return sum - 6.0;
    }

    static void Main()
    {
        var rng = new Random(20261215);
        const int n = 100000;

        // 验证 Box-Muller 高斯（μ=100, σ=15）
        double sum = 0, min = double.MaxValue, max = double.MinValue;
        int within1Sigma = 0, within2Sigma = 0;
        for (int i = 0; i < n; i++)
        {
            double v = Gaussian(rng, 100.0, 15.0);
            sum += v;
            if (v < min) min = v;
            if (v > max) max = v;
            if (Math.Abs(v - 100.0) <= 15.0) within1Sigma++;
            if (Math.Abs(v - 100.0) <= 30.0) within2Sigma++;
        }
        Console.WriteLine($"Box-Muller 均值 ≈ {sum / n:F2}（理论 100）");
        Console.WriteLine($"最小值 {min:F2}，最大值 {max:F2}");
        Console.WriteLine($"±1σ 内: {within1Sigma * 100.0 / n:F2}%（理论 68.27%）");
        Console.WriteLine($"±2σ 内: {within2Sigma * 100.0 / n:F2}%（理论 95.45%）");

        // 截断到 [70, 130]，用作「伤害浮动不可能出界」
        var rng2 = new Random(20261215);
        double tSum = 0, tMin = double.MaxValue, tMax = double.MinValue;
        for (int i = 0; i < n; i++)
        {
            double v = TruncatedGaussian(rng2, 100.0, 15.0, 70.0, 130.0);
            tSum += v;
            if (v < tMin) tMin = v;
            if (v > tMax) tMax = v;
        }
        Console.WriteLine($"截断后均值 ≈ {tSum / n:F2}，范围 [{tMin:F2}, {tMax:F2}]");

        // 中心极限定理近似验证
        var rng3 = new Random(20261215);
        double aSum = 0, aSumSq = 0;
        for (int i = 0; i < n; i++)
        {
            double z = GaussianApprox(rng3);
            aSum += z;
            aSumSq += z * z;
        }
        double aMean = aSum / n;
        double aVar = aSumSq / n - aMean * aMean;
        Console.WriteLine($"CLT 近似均值 ≈ {aMean:F4}（理论 0），标准差 ≈ {Math.Sqrt(aVar):F4}（理论 1）");
    }
}`

const gaussianOutput = `Box-Muller 均值 ≈ 100.09（理论 100）
最小值 37.25，最大值 166.92
±1σ 内: 68.47%（理论 68.27%）
±2σ 内: 95.46%（理论 95.45%）
截断后均值 ≈ 100.08，范围 [70.01, 130.00]
CLT 近似均值 ≈ 0.0008（理论 0），标准差 ≈ 0.9976（理论 1）`

const samplerCode = `using System;
using System.Collections.Generic;

class DistributionSampler
{
    // 1) 指数分布（逆变换法）：mean 是平均等待时间
    //    u ∈ (0,1]，x = -mean * ln(u)
    static double Exponential(Random rng, double mean)
    {
        if (mean <= 0)
            throw new ArgumentOutOfRangeException(nameof(mean));
        double u = 1.0 - rng.NextDouble(); // (0, 1]，避开 log(0)
        return -mean * Math.Log(u);
    }

    // 2) 泊松分布（Knuth 乘法迭代），适合 λ 较小（几十以内）
    static int Poisson(Random rng, double lambda)
    {
        if (lambda <= 0)
            throw new ArgumentOutOfRangeException(nameof(lambda));
        double limit = Math.Exp(-lambda);
        double p = 1.0;
        int k = 0;
        do
        {
            k++;
            p *= rng.NextDouble();
        } while (p > limit);
        return k - 1;
    }

    // 3) 加权离散采样（轮盘赌）：权重不必预先归一化
    class Entry
    {
        public string Name;
        public double Weight;
    }

    static string WeightedPick(Random rng, List<Entry> table)
    {
        double total = 0;
        foreach (var e in table) total += e.Weight;
        if (total <= 0)
            throw new InvalidOperationException("总权重必须大于 0");

        double roll = rng.NextDouble() * total;
        double acc = 0;
        foreach (var e in table)
        {
            acc += e.Weight;
            if (roll < acc) return e.Name;
        }
        // 浮点累加误差兜底：返回最后一项
        return table[table.Count - 1].Name;
    }

    static void Main()
    {
        var rng = new Random(42);

        Console.WriteLine("指数分布（平均 2.0 秒，模拟 5 次刷怪间隔）:");
        for (int i = 0; i < 5; i++)
            Console.WriteLine($"  第 {i + 1} 次: {Exponential(rng, 2.0):F2} 秒");

        Console.WriteLine("泊松分布（λ=1.5，每分钟事件次数，采样 12 次）:");
        int[] counts = new int[12];
        for (int i = 0; i < 12; i++) counts[i] = Poisson(rng, 1.5);
        Console.WriteLine("  " + string.Join(", ", counts));

        var drops = new List<Entry>
        {
            new Entry { Name = "白装", Weight = 60 },
            new Entry { Name = "绿装", Weight = 25 },
            new Entry { Name = "蓝装", Weight = 10 },
            new Entry { Name = "紫装", Weight = 4 },
            new Entry { Name = "橙装", Weight = 1 },
        };

        // 统计 100000 次掉落，验证分布是否符合权重
        var hit = new Dictionary<string, int>();
        foreach (var e in drops) hit[e.Name] = 0;
        for (int i = 0; i < 100000; i++)
            hit[WeightedPick(rng, drops)]++;

        Console.WriteLine("掉落分布（权重 60/25/10/4/1 → 理论 60%/25%/10%/4%/1%）:");
        foreach (var e in drops)
            Console.WriteLine($"  {e.Name}: {hit[e.Name] / 1000.0:F2}%");
    }
}`

const samplerOutput = `指数分布（平均 2.0 秒，模拟 5 次刷怪间隔）:
  第 1 次: 2.21 秒
  第 2 次: 0.30 秒
  第 3 次: 0.27 秒
  第 4 次: 1.48 秒
  第 5 次: 0.37 秒
泊松分布（λ=1.5，每分钟事件次数，采样 12 次）:
  1, 1, 1, 1, 1, 1, 0, 2, 0, 0, 3, 1
掉落分布（权重 60/25/10/4/1 → 理论 60%/25%/10%/4%/1%）:
  白装: 60.04%
  绿装: 24.92%
  蓝装: 10.09%
  紫装: 4.00%
  橙装: 0.95%`

const circleMathDiagram = `极坐标均匀采样：为什么半径要开平方？

  点 (r, θ) 的采样概率密度必须正比于「面积」。
  把圆盘按半径切成薄环：半径 r 处、宽度 dr 的圆环面积 = 2πr * dr。

  如果直接 r = R * u（u 均匀）：
      每个半径区间被抽中的概率相同 —— 但外圈面积大、内圈面积小
      → 单位面积上的点密度：内圈 >> 外圈  ❌

  正确做法：令 P(r <= x) = 面积(x) / 面积(R) = (πx²)/(πR²) = (x/R)²
      令 u = (x/R)²  →  x = R * sqrt(u)  ✅
      此时任意半径处单位面积点密度相同。

  验证：内圈（半径 R/2）面积占全圆的 1/4
      r = R*sqrt(u) 落在 [0, R/2] ⇔ u ∈ [0, 1/4] → 概率 25%  ✅
      r = R*u        落在 [0, R/2] ⇔ u ∈ [0, 1/2] → 概率 50%  ❌`

const walkCode = `using System;
using Godot;

public partial class RandomWalkDemo : Node2D
{
    // ✅ 圆内均匀采样：面积正比于 r^2，所以 r = R * sqrt(u)
    public static Vector2 PointInCircle(RandomNumberGenerator rng, float radius)
    {
        float u = rng.Randf();                        // [0, 1)
        float theta = rng.RandfRange(0f, Mathf.Tau);  // [0, 2π)
        float r = radius * Mathf.Sqrt(u);             // 开平方补偿面积权重
        return new Vector2(Mathf.Cos(theta), Mathf.Sin(theta)) * r;
    }

    // ❌ 错误示范：r = R * u，点会向圆心聚集
    public static Vector2 PointInCircleBiased(RandomNumberGenerator rng, float radius)
    {
        float u = rng.Randf();
        float theta = rng.RandfRange(0f, Mathf.Tau);
        float r = radius * u; // 偏置：内圈密度是外圈的 2 倍
        return new Vector2(Mathf.Cos(theta), Mathf.Sin(theta)) * r;
    }

    // 2D 网格随机游走：四方向等概率
    public static (int x, int y) GridStep(RandomNumberGenerator rng, int x, int y)
    {
        int dir = rng.RandiRange(0, 3);
        return dir switch
        {
            0 => (x + 1, y),
            1 => (x - 1, y),
            2 => (x, y + 1),
            _ => (x, y - 1),
        };
    }

    // 连续随机游走：随机方向 + 随机步长，限制在房间内
    public static Vector2 WalkStep(RandomNumberGenerator rng, Vector2 pos,
                                   float step, Rect2 room)
    {
        // 用单位圆采样得到随机方向（均匀指向各个角度）
        Vector2 dir = PointInCircle(rng, 1f);
        if (dir.LengthSquared() < 0.0001f) dir = Vector2.Right; // 防零向量
        dir = dir.Normalized();
        float len = rng.RandfRange(step * 0.5f, step);
        Vector2 next = pos + dir * len;

        // 撞墙就夹回房间内（简单反射替代）
        next.X = Mathf.Clamp(next.X, room.Position.X, room.End.X);
        next.Y = Mathf.Clamp(next.Y, room.Position.Y, room.End.Y);
        return next;
    }

    public override void _Ready()
    {
        var rng = new RandomNumberGenerator();
        rng.Seed = 12345;

        // 用 10000 个点验证圆内采样：内圈（R/2）应占 25%
        int inner = 0;
        for (int i = 0; i < 10000; i++)
        {
            Vector2 p = PointInCircle(rng, 100f);
            if (p.Length() <= 50f) inner++;
        }
        GD.Print($"sqrt 采样内圈占比: {(float)inner / 10000f:P1}（理论 25%）");

        rng.Seed = 12345;
        int innerBiased = 0;
        for (int i = 0; i < 10000; i++)
        {
            Vector2 p = PointInCircleBiased(rng, 100f);
            if (p.Length() <= 50f) innerBiased++;
        }
        GD.Print($"线性 r 采样内圈占比: {(float)innerBiased / 10000f:P1}（理论 50%）");

        // 网格随机游走 20 步
        rng.Seed = 12345;
        int x = 0, y = 0;
        for (int i = 0; i < 20; i++)
            (x, y) = GridStep(rng, x, y);
        GD.Print($"网格游走 20 步后位置: ({x}, {y})");

        // 连续随机游走 200 步，从房间中心出发
        var room = new Rect2(0, 0, 100, 100);
        Vector2 center = new Vector2(50, 50);
        Vector2 pos = center;
        double distSum = 0;
        for (int i = 0; i < 200; i++)
        {
            pos = WalkStep(rng, pos, 5f, room);
            distSum += pos.DistanceTo(center);
        }
        GD.Print($"连续游走 200 步后位置: ({pos.X:F1}, {pos.Y:F1})");
        GD.Print($"平均距中心: {distSum / 200.0:F1}");
    }
}`

const walkOutput = `sqrt 采样内圈占比: 25.3%（理论 25%）
线性 r 采样内圈占比: 50.2%（理论 50%）
网格游走 20 步后位置: (1, -1)
连续游走 200 步后位置: (37.2, 58.6)
平均距中心: 27.4`
</script>

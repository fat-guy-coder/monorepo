<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">权重随机：轮盘、别名法与保底机制</h1>
          <p class="text-sm text-slate-500 mt-1">从「按权重抽一个」开始：前缀和 + 二分、O(1) 的 Vose Alias Method，以及让非酋也能出货的 pity 保底</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 2/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 权重表 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          权重表：用相对权重表达概率
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里绝大多数的「随机」都不是等概率的：掉落表里普通装备比传说多，抽卡五星只有 0.6%，麻将里每种牌的权重不同。
          <strong>权重随机（weighted random）</strong>要解决的问题是：给每个候选一个权重 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">w[i]</code>，
          让抽到它的概率等于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">w[i] / Σw</code>。
        </p>

        <p class="text-slate-600 mb-3 leading-relaxed">最直观的数据结构就是一张<strong>权重表</strong>——两个等长数组：名字 + 权重：</p>
        <div class="mb-4">
          <Code language="text" :code="weightTableDiagram" title="🧭 权重表：名字与权重" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>权重不是百分比</strong>：可以写百分比（总和 100）、千分比（总和 1000），也可以写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[3, 1, 2, 4]</code> 这种拍脑袋的相对值，只有<strong>比例</strong>有意义。sum 不一定是 1，代码里统一除以总和即可。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>优先整数权重</strong>：整数前缀和没有浮点累计误差，程序员的「万分之几」也更容易配表（策划填 6 就表示 0.6%）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>0 权重 = 禁用</strong>：权重为 0 的条目永远不会被抽到，不需要把它从数组里删掉——这天然支持「等级不够时某奖励不出现」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>负权重非法</strong>：加载配置时就该校验并拒绝，否则前缀和/别名表会出现非单调、无法二分的诡异结果。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            写抽奖组件时常看到这段 JS：<code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random() * total</code> 然后从前往后累加权重，落在哪个区间就选谁——这就是<strong>线性轮盘</strong>。
            而别名法像把「一串 if/else 区间判断」换成<strong>一次数组下标 + 一次布尔选择</strong>，等价于把查表从遍历变成 O(1) 的哈希/分派表查询。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand</code> 只给等概率的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Intn</code> 和 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Float64</code>，<strong>没有内置加权随机</strong>。
            后端里按权重分流（网关灰度、任务调度、匹配池选服）也要自己写前缀和 + 二分，或者用类似 Nginx <code class="bg-teal-100 px-1 rounded text-xs font-mono">smooth weighted round-robin</code> 的确定性方案。
            游戏里多了一步：<strong>单次采样频率极高</strong>（每次刷怪、每个掉落都要抽），所以别名法 O(1) 特别吃香。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            权重表就是商场门口的<strong>抽奖转盘</strong>：转盘被分成大小不等的扇形，扇形的<strong>圆心角</strong>就是权重，转盘总角度 360° 对应权重总和。
            指针停在哪块扇形里完全看面积占比——权重 70 的扇形占 70% 面积，抽中概率就是 70%。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本页所有示例都是<strong>可直接运行的 C# 控制台程序</strong>（<code class="bg-blue-100 px-1 rounded text-xs font-mono">using System;</code>），用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Random</code> 并固定种子便于复现输出。
            在 Godot 里把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Random</code> 换成节点里的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>（<code class="bg-blue-100 px-1 rounded text-xs font-mono">RandInt</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">Randf</code>）即可，算法完全不变。</p>
        </aside>
      </section>

      <!-- 2. 线性轮盘 + 二分 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          线性轮盘：前缀和 + 二分查找（O(n) → O(log n)）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把权重表首尾相接铺成一条长度 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">total</code> 的数轴，每段长度等于权重；
          随机生成一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roll ∈ [0, total)</code> 的点，落在哪段就选谁。
          为了快速找到「落在哪段」，先预计算<strong>前缀和</strong>数组：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prefix[i] = w[0] + ... + w[i-1]</code>（长度 n+1）。
        </p>

        <div class="mb-4">
          <Code language="text" :code="prefixDiagram" title="🧭 前缀和轮盘示意" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          有了前缀和，前缀和数组<strong>单调递增</strong>，问题就变成：找到第一个满足 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prefix[i] &gt; roll</code> 的下标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">i</code>（下标 1..n），答案就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">names[i-1]</code>。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <div class="text-slate-600"><strong>构建（一次性 O(n)）</strong>：校验长度、权重非负、总和 &gt; 0，算好 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_prefix[0..n]</code> 并缓存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_total = _prefix[n]</code>。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <div class="text-slate-600"><strong>掷点 O(1)</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roll = rng.NextInt64(0, _total)</code>，左闭右开，永远不会等于 total。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <div class="text-slate-600"><strong>线性扫描 O(n)</strong>：从前往后找第一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roll &lt; _prefix[i+1]</code>。代码最短，n 小（≤ 16）时跑得飞快。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <div class="text-slate-600"><strong>二分查找 O(log n)</strong>：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[1, n]</code> 上找第一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_prefix[mid] &gt; roll</code> 的位置。n 大时优势明显。</div> </li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">步骤</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">线性扫描</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前缀和 + 二分</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">构建</td><td class="px-4 py-2 border border-slate-200">O(n)（只需存权重）</td><td class="px-4 py-2 border border-slate-200">O(n)（多存一份前缀和）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">单次采样</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(log n)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">n = 4</td><td class="px-4 py-2 border border-slate-200">平均约 2~3 次比较</td><td class="px-4 py-2 border border-slate-200">2~3 次比较</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">n = 1024</td><td class="px-4 py-2 border border-slate-200">平均约 512 次比较</td><td class="px-4 py-2 border border-slate-200">10 次比较</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">精度</td><td class="px-4 py-2 border border-slate-200">整数精确</td><td class="px-4 py-2 border border-slate-200">整数精确</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：前缀和数组长度是 n+1，二分区间是 [1, n]</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">_prefix[0] = 0</code> 是哨兵，真正的分界点在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_prefix[1..n]</code>。
            返回下标 <code class="bg-amber-100 px-1 rounded text-xs font-mono">i</code> 后要取 <code class="bg-amber-100 px-1 rounded text-xs font-mono">names[i - 1]</code>；
            二分条件写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">&gt;=</code> 会把落在边界上的点分给前一个元素，要写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">&gt;</code>。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">rng.Next(0, total)</code> 返回 int，权重总和很大（上亿）时会溢出，请用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">NextInt64</code>。
          </p>
        </aside>
      </section>

      <!-- 3. 示例1 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          完整示例 ①：轮盘随机（前缀和 + 二分）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个可直接复制运行的掉落表实现：构造时校验权重、算前缀和；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Draw</code> 用二分 O(log n)，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DrawLinear</code> 用线性扫描 O(n) 做对照；
          最后模拟 10 万次验证实际频率与配置的 70% / 25% / 5% 吻合。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="dotnetRunCmd" title="📟 Terminal（运行示例）" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="wheelCode" title="WeightedWheel.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">固定随机种子后的示意输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="wheelOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代码位置</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么这么写</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">_prefix = new long[n + 1]</td><td class="px-4 py-2 border border-slate-200">多留一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_prefix[0] = 0</code> 哨兵，二分和线性扫描的下标公式都更整齐。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">rng.NextInt64(0, _total)</td><td class="px-4 py-2 border border-slate-200">返回 [0, _total) 的 long；范围由总权重决定，不需要先把权重归一化成小数。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">_prefix[mid] &gt; roll</td><td class="px-4 py-2 border border-slate-200">在 1..n 中找第一个严格大于 roll 的前缀和——即 roll 所在区间右端点。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">lo = 1, hi = n</td><td class="px-4 py-2 border border-slate-200">闭区间写法；循环到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">lo == hi</code> 时恰好收敛到答案，减一即元素下标。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">if (_total == 0) throw</td><td class="px-4 py-2 border border-slate-200">全 0 权重会让 <code class="bg-slate-100 px-1 rounded text-xs font-mono">NextInt64(0, 0)</code> 抛异常，在构造时就给出清晰报错。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>权重表在<strong>加载配置 / 初始化时</strong>构建一次，之后每次掉落只调用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Draw(rng)</code>；构造阶段做完全部校验（长度相等、非负、总和 &gt; 0），别把错误留到战斗中途才炸。</p>
        </aside>
      </section>

      <!-- 4. 别名法原理 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          别名法（Vose Alias Method）：构建 O(n)、采样 O(1)
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当选项很多、又需要每帧大量采样（刷怪表、粒子掉落、程序化生成）时，二分 O(log n) 也不够快。
          <strong>Vose Alias Method（别名法）</strong>把「不均匀的 n 个区间」预处理成「n 个等宽桶」：
          每个桶宽 1.0，<strong>要么装一个主元素，要么装主元素 + 一个别名</strong>；采样时均匀选桶、掷硬币决定取主元素还是别名，<strong>O(1)</strong> 完成。
        </p>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>构建步骤</strong>（n = 选项数，total = 权重总和）：</p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <div class="text-slate-600"><strong>缩放</strong>：每个权重变成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scaled[i] = w[i] * n / total</code>。这样 n 个桶总量正好是 n，平均每桶 1.0。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <div class="text-slate-600"><strong>分桶</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scaled[i] &lt; 1</code> 进 <em>small</em> 栈（装不满），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scaled[i] &gt;= 1</code> 进 <em>large</em> 栈（有富余）。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <div class="text-slate-600"><strong>填空</strong>：从 small 弹出一个桶 s，从 large 弹出一个桶 l。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prob[s] = scaled[s]</code>（选自己），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">alias[s] = l</code>（剩下的空间给 l）。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <div class="text-slate-600"><strong>扣减</strong>：l 被借走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1 - scaled[s]</code>，剩下的量 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scaled[l] -= (1 - scaled[s])</code>；再按是否 &lt; 1 放回 small / large。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <div class="text-slate-600"><strong>重复</strong>直到 small 或 large 为空；剩下的大桶（浮点误差导致略大于 1）设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prob = 1, alias = 自己</code>。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span> <div class="text-slate-600"><strong>采样 O(1)</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bucket = rng.Next(n)</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">coin = rng.NextDouble()</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">coin &lt; prob[bucket] ? bucket : alias[bucket]</code>。</div> </li>
        </ol>

        <p class="text-slate-600 mb-3 leading-relaxed">拿 4 个元素、权重 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[3, 1, 2, 4]</code>（A/B/C/D，total = 10）手算一遍：</p>
        <div class="mb-4">
          <Code language="text" :code="aliasDiagram" title="🧭 别名法构建过程（A=3, B=1, C=2, D=4）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          验证桶 0：以 0.6 概率选 A（贡献 A 0.6/4 = 0.15），以 0.4 概率落到 alias = D（贡献 D 0.4/4 = 0.10）。
          四个桶合计后 A = 0.30、B = 0.10、C = 0.20、D = 0.40，正好等比于 3 : 1 : 2 : 4。
          <strong>核心不变量</strong>：每个桶的「主元素概率 + 别名概率 = 1」，总权重被完整地摊进了 n 个等宽桶里。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            别名法在思维上很像 Go 的<strong>预计算路由表 / 分派表</strong>：用一次 O(n) 预处理换每次请求的 O(1) 跳转，避免热路径上的循环和搜索。
            如果用 Go 实现，两个数组写成 <code class="bg-teal-100 px-1 rounded text-xs font-mono">prob []float64</code> 和 <code class="bg-teal-100 px-1 rounded text-xs font-mono">alias []int</code>，
            栈可以直接用切片 <code class="bg-teal-100 px-1 rounded text-xs font-mono">small = append(small, i)</code> 模拟。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别名表构建最容易越界 / 漏兜底</strong><br/>
            1. <strong>空栈弹栈</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">while (small.Count &gt; 0 &amp;&amp; large.Count &gt; 0)</code> 两个条件都要写；只看一个，另一个栈空了会 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InvalidOperationException</code>。<br/>
            2. <strong>浮点残差</strong>：缩放和连续相减后，某个桶可能变成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0.9999999999</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">1.0000000001</code>，循环结束后必须给剩余桶兜底填 <code class="bg-amber-100 px-1 rounded text-xs font-mono">prob = 1 / alias = 自己</code>，否则 <code class="bg-amber-100 px-1 rounded text-xs font-mono">prob</code> 为默认 0、<code class="bg-amber-100 px-1 rounded text-xs font-mono">alias</code> 为默认 0，抽样概率会被悄悄算错。<br/>
            3. <strong>下标没初始化</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">alias</code> 数组默认 0，若漏填某个桶就会错误地全指向第 0 个元素。
          </p>
        </aside>
      </section>

      <!-- 5. 示例2 Alias -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          完整示例 ②：别名表构建与采样
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把上面的步骤写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AliasTable</code> 类：构造器完成 O(n) 预处理，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sample</code> 只需一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Next</code> + 一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextDouble</code>。
          测试权重 50 / 30 / 15 / 5，模拟 10 万次看频率。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="aliasCode" title="AliasTable.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">固定随机种子后的示意输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="aliasOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么用 double 而不是 float</strong>：float 只有约 7 位有效数字，连续相减后的误差会放大到可见偏差；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prob</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">double</code> 足够精确，最后一轮循环还能把残差兜底。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>采样只有两次随机调用</strong>：桶号用整数随机，硬币用 [0,1) 浮点随机；没有循环、没有分支预测噩梦，适合放进热路径。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>0 权重也能处理</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scaled[i] = 0</code> 会进 small，被别的桶用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prob[s] = 0</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">alias[s] = l</code> 完全填满——永远不会选中它。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            别名表的两个数组就是一张「预渲染好的查表」：<code class="bg-purple-100 px-1 rounded text-xs font-mono">prob</code> 像渲染权重，<code class="bg-purple-100 px-1 rounded text-xs font-mono">alias</code> 像 fallback 指针。
            和前端做虚拟列表分页索引一样——把不均匀的原始数据提前规整成等长的槽位，运行时只做一次下标访问，不再扫描原数组。
          </p>
        </aside>
      </section>

      <!-- 6. 归一化/0权重/动态权重 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          权重归一化、0 权重与动态权重
        </h2>

        <h3 class="text-base font-semibold text-slate-700 mb-2">归一化：什么时候需要，什么时候不需要</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          归一化就是把权重除成概率：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">p[i] = w[i] / Σw</code>。上面两种算法<strong>都不需要显式归一化</strong>——
          整数前缀和直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">total</code> 当随机上限，别名法内部做一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">w[i] * n / total</code> 的缩放即可。
          归一化主要用在<strong>展示 / 校验 / 配置层</strong>：策划表里填的千分比总和不对时，加载阶段就报错。
        </p>

        <h3 class="text-base font-semibold text-slate-700 mb-2">0 权重与非法值的处理策略</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">情况</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">轮盘 / 前缀和</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">别名法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">某个权重 = 0</td><td class="px-4 py-2 border border-slate-200">区间长度为 0，永远不会命中</td><td class="px-4 py-2 border border-slate-200">scaled = 0 进 small，prob = 0，永不选中</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">全部权重 = 0</td><td class="px-4 py-2 border border-slate-200">total = 0，抛异常 / 走兜底</td><td class="px-4 py-2 border border-slate-200">total = 0，除法 NaN，必须在构造时拦截</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">存在负权重</td><td class="px-4 py-2 border border-slate-200">前缀和不再单调，二分失效</td><td class="px-4 py-2 border border-slate-200">缩放后负数进 small，算法错乱</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">权重极大（10^9 级）</td><td class="px-4 py-2 border border-slate-200">用 long 前缀和 + NextInt64</td><td class="px-4 py-2 border border-slate-200">double 缩放，注意精度上限约 2^53</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          全 0 权重的语义要由业务决定：<strong>抛异常</strong>（配置错误）或<strong>均匀兜底</strong>（比如掉落表为空时给默认奖励）。不要静默返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">names[0]</code>——那会让第一个素材在空表时莫名变成 100%。
        </p>

        <h3 class="text-base font-semibold text-slate-700 mb-2">动态权重：什么时候重建表</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          玩家的幸运值、怪物血量、活动倍率都会让权重在运行期变化。关键原则是：<strong>抽样表只在权重变化时重建，绝不在每次抽样时重建</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单次更新权重</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单次采样</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">线性扫描权重数组</td><td class="px-4 py-2 border border-slate-200">O(1)</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">选项 &lt; 16，权重每帧都变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">重建前缀和</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(log n)</td><td class="px-4 py-2 border border-slate-200">权重偶尔变化（升级、换装）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">重建别名表</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(1)</td><td class="px-4 py-2 border border-slate-200">选项多、采样极频繁、权重稳定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Fenwick 树 / 线段树</td><td class="px-4 py-2 border border-slate-200">O(log n)</td><td class="px-4 py-2 border border-slate-200">O(log n)</td><td class="px-4 py-2 border border-slate-200">选项多且权重频繁单点变化</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：浮点累计误差会让最后一个元素「消失」或「偷概率」</strong><br/>
            用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">float</code> 累加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[0.1, 0.2, 0.7]</code> 时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">0.1f + 0.2f</code> 并不精确等于 0.3；若 <code class="bg-amber-100 px-1 rounded text-xs font-mono">total</code> 用浮点累加又四舍五入，<code class="bg-amber-100 px-1 rounded text-xs font-mono">roll</code> 可能恰好落在最后一段之外导致循环不命中。对策：<strong>权重优先用整数（long）</strong>；确需浮点时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">double</code> 并保证循环末尾有「返回最后一个」的兜底分支。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>动态权重的常见套路是「修改后打个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_dirty = true</code> 标记，下次抽取前再按需重建」，或者直接在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">SetWeight()</code> 里重建并缓存。
            Godot 里建议把权重表做成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[Export]</code> 资源或 JSON 配置，启动时构建一次查询结构。</p>
        </aside>
      </section>

      <!-- 7. 保底机制 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          保底机制（Pity）：软保底、硬保底与计数器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          纯随机有个天然痛点：0.6% 的五星<strong>可能连续几百抽都不出</strong>，玩家的体验和付费预期都很差。
          游戏行业普遍用 <strong>pity（保底）</strong> 来兜底，常见两层：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>硬保底（hard pity）</strong>：连续 N 抽没出目标，第 N 抽<strong>直接必出</strong>。例如 90 抽必出五星，计数到 90 就跳过随机、锁定 SSR。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>软保底（soft pity）</strong>：从第 71 抽开始，每多抽一次就<strong>提高目标权重</strong>（比如五维权重每次 +60），概率曲线逐渐爬升，到第 80 抽左右已经非常容易出。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>大保底 / 定轨</strong>：歪了常驻后再抽必出限定。实现上只是额外的状态机（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_guaranteed = true</code>），下一次抽中目标后清除。</span> </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>带保底的抽取流程：</strong></p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <div class="text-slate-600"><strong>自增计数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_pullsSinceSSR++</code>（先加再判定，第 90 抽的计数就是 90）。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <div class="text-slate-600"><strong>硬保底判定</strong>：计数 ≥ 90 → 直接返回 SSR，重置计数为 0。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <div class="text-slate-600"><strong>软保底加权重</strong>：计数 &gt; 70 时，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">weights[SSR] += step * (计数 - 70)</code>，其余权重不变。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <div class="text-slate-600"><strong>按新权重做轮盘随机</strong>：命中 SSR 就把计数清零；命中其他稀有度计数保留，继续累积。</div> </li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="pityCurveDiagram" title="🧭 综合概率示意（基础 0.6%，软保底）+ 预期效果" :hiddenToolbar="true" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            保底像集卡活动里的「<strong>集满 90 张普通卡必换稀有卡</strong>」：每抽一张普通卡积一点进度，越接近 90 兑换点，商店越可能提前送稀有卡（软保底），到 90 一定兑给你（硬保底）。
            换了稀有卡后进度清零，重新累计——所以计数器必须和个人账号绑定、并且要存档。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：保底的三个经典坑</strong><br/>
            1. <strong>差一抽</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">++</code> 写在判定之后，会导致第 91 抽才保底；90 抽保底的语义要和策划/文案对齐。<br/>
            2. <strong>只加权重忘归一化/忘上限</strong>：软保底权重加到很大时，总权重也要跟着变（轮盘用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">total = Σweights</code> 计算），否则会抽到「超出范围」落入最后一项。<br/>
            3. <strong>计数器不重置 / 不存档</strong>：SSR 后忘归零会让保底变成永久生效；只放内存不写存档，重登即重置会被玩家利用。
          </p>
        </aside>
      </section>

      <!-- 8. 示例3 保底 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          完整示例 ③：带保底的权重表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面实现一个<strong>软保底 + 硬保底</strong>的抽卡器：基础权重 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SSR 6 / SR 51 / R 943</code>（总和 1000，即 0.6% / 5.1% / 94.3%）。
          第 71 抽起 SSR 权重每抽 +60，第 90 抽强制 SSR。主程序统计 10 万抽的实际分布、平均出货间隔与最长连歪。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="pityCode" title="PityGacha.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">示意输出（固定种子；可观察到综合 SSR 率明显高于基础 0.6%，最长的未出 SSR 连击被硬保底卡在 89）：</p>
        <div class="mb-4">
          <Code language="bash" :code="pityOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">设计点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">基础权重克隆</td><td class="px-4 py-2 border border-slate-200">每次都 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Clone()</code> 一份再改 SSR 权重，避免把软保底增量永久写进基础表。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">硬保底提前返回</td><td class="px-4 py-2 border border-slate-200">先于随机判定，保证第 90 抽 100% 出货，也省掉一次无意义的随机。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">总权重实时求和</td><td class="px-4 py-2 border border-slate-200">软保底让权重和大于 1000，轮盘上限必须用当前 <code class="bg-slate-100 px-1 rounded text-xs font-mono">total</code>，不能写死 1000。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">命中 SSR 才清零</td><td class="px-4 py-2 border border-slate-200">SR / R 不清零，连续未出 SSR 的计数持续累加，这正是保底的含义。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">保留最后一项兜底</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">return _names[^1]</code> 理论上不会走到，但作为边界防护保留。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把保底计数器 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_pullsSinceSSR</code> 抽成独立的存档字段（例如存进玩家存档 JSON 的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">gachaPity</code>），每个卡池单独一份；抽卡逻辑本身保持无状态纯函数：「传入当前权重 + 计数 → 返回结果 + 新计数」，最方便写单元测试和做概率模拟。</p>
        </aside>
      </section>

      <!-- 9. 方案对比 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          方案对比与选型：什么时候用哪种
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">构建</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单次采样</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">改权重</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">线性轮盘</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(1)</td><td class="px-4 py-2 border border-slate-200">选项极少（2~8 个）、代码要求简洁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前缀和 + 二分</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(log n)</td><td class="px-4 py-2 border border-slate-200">O(n) 重建</td><td class="px-4 py-2 border border-slate-200">通用首选：掉落表、抽卡、AI 行为</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Vose 别名法</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(1)</td><td class="px-4 py-2 border border-slate-200">O(n) 重建</td><td class="px-4 py-2 border border-slate-200">海量高频采样、权重相对固定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Fenwick 树</td><td class="px-4 py-2 border border-slate-200">O(n)</td><td class="px-4 py-2 border border-slate-200">O(log n)</td><td class="px-4 py-2 border border-slate-200">O(log n)</td><td class="px-4 py-2 border border-slate-200">大量选项且单个权重频繁变化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">保底 / Pity</td><td class="px-4 py-2 border border-slate-200">—</td><td class="px-4 py-2 border border-slate-200">叠加一层</td><td class="px-4 py-2 border border-slate-200">—</td><td class="px-4 py-2 border border-slate-200">抽卡、稀有掉落，和上面任一方案组合</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>默认选前缀和 + 二分</strong>：几十个选项、每秒几千次采样完全够用，代码短、整数精确、易调试。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>确实测出瓶颈再上别名法</strong>：先 profile。选项上百、每帧数万次采样且表不常变时，别名法的 O(1) 才有实际收益。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>保底是业务规则，不是采样算法</strong>：它改变的是「有效权重」或「直接锁定结果」，应作为独立状态机叠在采样器外面，方便写测试与读档。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>想要公平不一定会靠随机</strong>：如果需求是「10 次里必须出 1 次」而不是「期望 10 次出 1 次」，用洗牌/Bag（下一节）或确定性轮询比加权随机更合适。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            选型就像前端选数据结构：小数组 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Array.find</code> 就够（线性轮盘）；数据大一点建个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Map</code> 做 O(1) 查找（别名表）；而「限时保底」像请求失败重试的指数退避——外面套一层状态，不影响核心请求实现。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查清单
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：浮点累计误差</strong><br/>
            用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">float</code> 存权重并逐项累加，总和与预期差一点点；最后一档概率被吃掉或某个边界值落空。
            典型现象：10 个等概率选项，最后一个出现次数明显偏少。<br/>
            <strong>修复</strong>：整数权重用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">long</code> 前缀和；必须用浮点时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">double</code>，并让最后一段吞掉所有剩余值（<code class="bg-amber-100 px-1 rounded text-xs font-mono">return _names[^1]</code>）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：权重全 0 / 出现负值</strong><br/>
            配置错误导致总和为 0：<code class="bg-amber-100 px-1 rounded text-xs font-mono">rng.NextInt64(0, 0)</code> 直接抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ArgumentOutOfRangeException</code>，或者别名法里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0 * n / 0</code> 得到 NaN，之后采样全部异常。<br/>
            <strong>修复</strong>：构造/加载阶段校验 <code class="bg-amber-100 px-1 rounded text-xs font-mono">weights.All(w =&gt; w &gt;= 0)</code> 且 <code class="bg-amber-100 px-1 rounded text-xs font-mono">total &gt; 0</code>；业务需要空表兜底时显式返回默认项，不要让它静默走到除零。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：别名表构建越界或漏初始化</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">while (small.Count &gt; 0 &amp;&amp; large.Count &gt; 0)</code> 只写了一个条件导致空栈 Pop；或者忘了给循环结束后的剩余桶设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">prob</code>/<code class="bg-amber-100 px-1 rounded text-xs font-mono">alias</code>，
            某些桶 <code class="bg-amber-100 px-1 rounded text-xs font-mono">alias = 0</code>，概率全部歪到第 0 个元素。<br/>
            <strong>修复</strong>：用「两个栈都非空」作循环条件；结束后两个栈各兜底一轮；写一个单元测试：10 个元素权重 1..10，模拟 10 万次，每项误差应在 ±0.05 内。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：每次抽样都重建表（性能问题）</strong><br/>
            在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Draw()</code> 方法里「现场算前缀和 / 现场构建别名表」，n 个选项的复杂度直接退化成 O(n) 甚至 O(n log n) 每次，GC 压力还大（不断分配数组和栈）。<br/>
            <strong>修复</strong>：把表作为对象的字段在构造函数 / <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready()</code> 里建好；动态权重变化时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetWeight()</code> 触发重建并缓存；避免在热路径里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new</code>。
          </p>
        </aside>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可能原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">排查方式</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">概率明显偏向某一项</td><td class="px-4 py-2 border border-slate-200">边界条件 <code class="bg-slate-100 px-1 rounded text-xs font-mono">&gt;</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">&gt;=</code> 写反；别名表漏兜底</td><td class="px-4 py-2 border border-slate-200">固定种子跑 10 万次统计频率；打印 prob / alias 表人工核对</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">偶发异常 ArgumentOutOfRange</td><td class="px-4 py-2 border border-slate-200">总权重为 0；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Next(0, total)</code> 溢出</td><td class="px-4 py-2 border border-slate-200">构造时断言 total &gt; 0；权重和用 long</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">第一项概率异常高</td><td class="px-4 py-2 border border-slate-200">保底必出逻辑写错；全 0 时返回 names[0]</td><td class="px-4 py-2 border border-slate-200">记录触发保底与兜底的次数日志</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">帧率随刷怪数量下降</td><td class="px-4 py-2 border border-slate-200">每次 Draw 重建表 / 分配数组</td><td class="px-4 py-2 border border-slate-200">在构造与 Draw 处打断点或计时器检查</td></tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>权重表</strong>是最基础的表示：名字 + 非负整数权重，按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">w[i] / Σw</code> 决定概率；0 权重=禁用，全 0/负数在构造期拦截。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>前缀和 + 二分</strong>：构建 O(n)、采样 O(log n)，整数精确，是大多数游戏的默认选择；线性扫描只是它的简化版（O(n)）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Vose 别名法</strong>：构建 O(n)、采样 O(1)。核心是「缩放 → 分大小桶 → 用大桶填小桶 → 每桶一个 prob 和一个 alias」，两个随机数就能出结果，注意浮点残差兜底。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>动态权重</strong>：表在权重变化时重建并缓存；高频变化的小表可以线性扫，大表用 Fenwick 树。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>保底 Pity</strong>：独立的计数器状态——软保底加权重、硬保底直接锁定、命中后归零并持久化。综合概率 = 基础概率 + 保底带来的额外出货。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>四个高频坑</strong>：浮点累计误差、全 0 权重、别名表构建越界/漏兜底、每次抽样重建表。</span> </li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          权重随机解决的是「<strong>按比例、有放回</strong>地挑一个结果」。下一节我们把「<strong>不放回</strong>」和「<strong>顺序</strong>」也讲透：Fisher-Yates 洗牌、牌堆的抽/弃/洗回循环，以及保证每袋必定各出一次的 Random Bag——链接在下方：
          <Link :route="'game-algo-rng-3-shuffle'" text="洗牌与牌堆：Fisher-Yates / 不放回抽样 / Bag →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-rng-1-prng'" text="← 上一节：伪随机数" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-rng-3-shuffle'" text="下一节：洗牌与牌堆 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "权重表：表达概率" },
  { id: "sec-2", name: "线性轮盘：前缀和与二分" },
  { id: "sec-3", name: "示例①：轮盘随机" },
  { id: "sec-4", name: "别名法（Vose Alias）" },
  { id: "sec-5", name: "示例②：别名表构建与采样" },
  { id: "sec-6", name: "归一化、0 权重与动态权重" },
  { id: "sec-7", name: "保底机制 Pity" },
  { id: "sec-8", name: "示例③：带保底的权重表" },
  { id: "sec-9", name: "方案对比与选型" },
  { id: "sec-10", name: "常见错误与排查" },
  { id: "sec-11", name: "小结" },
]

const weightTableDiagram = `名称    权重    实际概率 = 权重 / 总和
普通    70      70 / 100 = 70%
稀有    25      25 / 100 = 25%
史诗     5       5 / 100 =  5%
------------------------------------
总和   100     100%

权重可以任意缩放：写 [70, 25, 5] 或 [14, 5, 1] 或 [0.70, 0.25, 0.05]
抽中概率完全相同——只有相对比例有意义。`

const prefixDiagram = `weights = [70, 25, 5]
prefix  = [0, 70, 95, 100]      // prefix[i] = weights[0] + ... + weights[i-1]

数轴:  0---------70----95---100
       |  普通   | 稀有 | 史诗 |

roll = rng.NextInt64(0, 100)    // [0, 100) 左闭右开
  roll ∈ [ 0, 70)  → 普通   (prefix[1] = 70 > roll)
  roll ∈ [70, 95)  → 稀有   (prefix[2] = 95 > roll)
  roll ∈ [95,100)  → 史诗   (prefix[3] = 100 > roll)

二分：在 i ∈ [1, 3] 中找第一个满足 prefix[i] > roll 的 i，答案 = names[i - 1]`

const dotnetRunCmd = `# 创建控制台项目并运行示例
dotnet new console -n WeightedWheelDemo
cd WeightedWheelDemo
# 用下面的代码替换 Program.cs 内容
dotnet run`

const wheelCode = `using System;
using System.Collections.Generic;

class WeightedWheel
{
    private readonly string[] _names;
    private readonly long[] _prefix; // 前缀和，长度 n + 1，_prefix[0] = 0
    private readonly long _total;

    public WeightedWheel(string[] names, long[] weights)
    {
        if (names.Length != weights.Length || names.Length == 0)
            throw new ArgumentException("names 与 weights 必须非空且等长");

        _names = names;
        _prefix = new long[weights.Length + 1];

        for (int i = 0; i < weights.Length; i++)
        {
            if (weights[i] < 0)
                throw new ArgumentException("权重不能为负数");
            _prefix[i + 1] = _prefix[i] + weights[i];
        }

        _total = _prefix[^1];
        if (_total == 0)
            throw new ArgumentException("总权重必须大于 0（不能全部为 0）");
    }

    // O(log n)：掷点 + 二分查找所在区间
    public string Draw(Random rng)
    {
        long roll = rng.NextInt64(0, _total); // [0, _total)

        // 在 i ∈ [1, n] 中找第一个满足 _prefix[i] > roll 的位置
        int lo = 1;
        int hi = _names.Length;
        while (lo < hi)
        {
            int mid = lo + (hi - lo) / 2;
            if (_prefix[mid] > roll)
                hi = mid;
            else
                lo = mid + 1;
        }
        return _names[lo - 1];
    }

    // O(n)：线性扫描版本，小表或对照用
    public string DrawLinear(Random rng)
    {
        long roll = rng.NextInt64(0, _total);
        for (int i = 0; i < _names.Length; i++)
        {
            if (roll < _prefix[i + 1])
                return _names[i];
        }
        return _names[^1]; // 理论上到不了这里，作为兜底
    }
}

class Program
{
    static void Main()
    {
        var names = new[] { "普通", "稀有", "史诗" };
        var weights = new long[] { 70, 25, 5 };
        var wheel = new WeightedWheel(names, weights);

        var rng = new Random(42);
        var counts = new Dictionary<string, int>();
        const int N = 100_000;

        for (int i = 0; i < N; i++)
        {
            string item = wheel.Draw(rng); // 换成 DrawLinear(rng) 结果一致
            counts[item] = counts.GetValueOrDefault(item) + 1;
        }

        Console.WriteLine($"模拟 {N} 次（二分轮盘）:");
        foreach (string name in names)
        {
            int c = counts.GetValueOrDefault(name);
            Console.WriteLine($"{name,-4} {c,7}  {c * 100.0 / N:F2}%");
        }
    }
}`

const wheelOutput = `模拟 100000 次（二分轮盘）:
普通    70140  70.14%
稀有    24912  24.91%
史诗      4948   4.95%

# 固定种子 42 的示意结果；期望值为 70.00% / 25.00% / 5.00%
# 不同 .NET 版本的随机序列可能略有差异，但都在期望值附近波动`

const aliasDiagram = `n = 4, total = 3 + 1 + 2 + 4 = 10

① 缩放：scaled[i] = w[i] * n / total
   A: 3 * 4 / 10 = 1.2    (大桶)
   B: 1 * 4 / 10 = 0.4    (小桶)
   C: 2 * 4 / 10 = 0.8    (小桶)
   D: 4 * 4 / 10 = 1.6    (大桶)

② 分桶：small = {B(0.4), C(0.8)}    large = {A(1.2), D(1.6)}

③ 填空（从 small 拿一个、从 large 拿一个）：
   桶 C(0.8) ← D 补 0.2   → prob[C] = 0.8, alias[C] = D, D 剩 1.4（仍大）
   桶 B(0.4) ← A 补 0.6   → prob[B] = 0.4, alias[B] = A, A 剩 0.6（变小）
   桶 A(0.6) ← D 补 0.4   → prob[A] = 0.6, alias[A] = D, D 剩 1.0（正好）
   桶 D(1.0)              → prob[D] = 1.0, alias[D] = D（兜底）

④ 结果表：
   bucket | 0  1  2  3
   prob   | 0.6 0.4 0.8 1.0
   alias  | D   A   D   D

⑤ 采样（O(1)）：
   bucket = rng.Next(4)
   coin   = rng.NextDouble()          // [0, 1)
   pick   = coin < prob[bucket] ? bucket : alias[bucket]

核对桶 0：0.6 概率选 A（0.6 / 4 = 0.15），0.4 概率落到 D（0.4 / 4 = 0.10）
四桶合计：A = 0.30, B = 0.10, C = 0.20, D = 0.40  ==  3 : 1 : 2 : 4 ✓`

const aliasCode = `using System;
using System.Collections.Generic;

class AliasTable
{
    private readonly string[] _names;
    private readonly double[] _prob;  // 每个桶选「主元素」的概率
    private readonly int[] _alias;    // 没选主元素时落到哪个下标

    public AliasTable(string[] names, double[] weights)
    {
        int n = names.Length;
        if (n != weights.Length || n == 0)
            throw new ArgumentException("names 与 weights 必须非空且等长");

        _names = names;
        _prob = new double[n];
        _alias = new int[n];

        var scaled = new double[n];
        double total = 0;
        for (int i = 0; i < n; i++)
        {
            if (weights[i] < 0)
                throw new ArgumentException("权重不能为负数");
            scaled[i] = weights[i];
            total += weights[i];
        }
        if (total <= 0)
            throw new ArgumentException("总权重必须大于 0（不能全部为 0）");

        // ① 缩放：n 个桶总量归一为 n，平均每桶 1.0
        for (int i = 0; i < n; i++)
            scaled[i] = scaled[i] * n / total;

        // ② 分桶
        var small = new Stack<int>();
        var large = new Stack<int>();
        for (int i = 0; i < n; i++)
        {
            if (scaled[i] < 1.0) small.Push(i);
            else large.Push(i);
        }

        // ③④ 用大桶填小桶，直到一侧为空
        while (small.Count > 0 && large.Count > 0)
        {
            int s = small.Pop();
            int l = large.Pop();

            _prob[s] = scaled[s];   // 选自己
            _alias[s] = l;          // 剩余概率选 l

            scaled[l] -= (1.0 - scaled[s]); // 从 l 借走缺口
            if (scaled[l] < 1.0) small.Push(l);
            else large.Push(l);
        }

        // ⑤ 兜底：浮点残差导致剩下的桶可能略大或略小于 1
        //   一律视为「概率 1 选自己」，避免 prob / alias 残留默认值 0
        while (large.Count > 0)
        {
            int l = large.Pop();
            _prob[l] = 1.0;
            _alias[l] = l;
        }
        while (small.Count > 0)
        {
            int s = small.Pop();
            _prob[s] = 1.0;
            _alias[s] = s;
        }
    }

    // O(1) 采样：一个整数随机 + 一个 [0,1) 浮点随机
    public string Sample(Random rng)
    {
        int bucket = rng.Next(_names.Length);
        double coin = rng.NextDouble();
        int pick = coin < _prob[bucket] ? bucket : _alias[bucket];
        return _names[pick];
    }
}

class Program
{
    static void Main()
    {
        var names = new[] { "普通", "稀有", "史诗", "传说" };
        var weights = new double[] { 50, 30, 15, 5 };
        var table = new AliasTable(names, weights);

        var rng = new Random(7);
        var counts = new Dictionary<string, int>();
        const int N = 100_000;

        for (int i = 0; i < N; i++)
        {
            string item = table.Sample(rng);
            counts[item] = counts.GetValueOrDefault(item) + 1;
        }

        Console.WriteLine($"模拟 {N} 次（Alias 采样）:");
        foreach (string name in names)
        {
            int c = counts.GetValueOrDefault(name);
            Console.WriteLine($"{name,-4} {c,7}  {c * 100.0 / N:F2}%");
        }
    }
}`

const aliasOutput = `模拟 100000 次（Alias 采样）:
普通    50013  50.01%
稀有    29987  29.99%
史诗    15021  15.02%
传说     4979   4.98%

# 固定种子 7 的示意结果；期望值为 50% / 30% / 15% / 5%`

const pityCurveDiagram = `基础权重：SSR 6 / SR 51 / R 943（总和 1000 → 0.6% / 5.1% / 94.3%）

抽数区间            SSR 权重变化              单抽 SSR 概率（约）
第  1 ~ 70 抽       6（不变）                 0.60%
第 71 抽            6 + 60×1  = 66            66 / 1060 ≈ 6.2%
第 72 抽            6 + 60×2  = 126           126 / 1120 ≈ 11.3%
第 73 抽            6 + 60×3  = 186           186 / 1180 ≈ 15.8%
  ...               ...                       ...
第 80 抽            6 + 60×10 = 606           606 / 1600 ≈ 37.9%
  ...               继续累加                   ...
第 90 抽            硬保底：直接返回 SSR      100%（不掷骰）

效果对照（10 万抽模拟的典型量级）：
  基础单抽 0.6%  →  含软/硬保底的综合 SSR 率约 1.6% ~ 1.7%
  最长连续未出 SSR：不会超过 89 抽（第 90 抽必出）

注意：计数器每次自增后再判断，第 90 抽时 _pullsSinceSSR == 90`

const pityCode = `using System;
using System.Collections.Generic;

class PityGacha
{
    public const int SoftStart = 70; // 超过 70 抽进入软保底（第 71 抽起）
    public const int HardPity = 90;  // 第 90 抽硬保底必出 SSR

    private readonly string[] _names = { "SSR", "SR", "R" };
    private readonly long[] _baseWeights = { 6, 51, 943 }; // 千分比
    private readonly int _hardPity;
    private readonly long _softStep; // 软保底每抽增加的 SSR 权重
    private int _pullsSinceSSR;      // 保底计数器（实际项目应持久化）

    public IReadOnlyList<string> Names => _names;
    public int PullsSinceSSR => _pullsSinceSSR;

    public PityGacha(int hardPity = HardPity, long softStep = 60)
    {
        _hardPity = hardPity;
        _softStep = softStep;
    }

    public string Pull(Random rng)
    {
        _pullsSinceSSR++;

        // 1) 硬保底：先于随机判定，第 90 抽 100% 出 SSR
        if (_pullsSinceSSR >= _hardPity)
        {
            _pullsSinceSSR = 0;
            return _names[0];
        }

        // 2) 复制基础权重，避免软保底增量污染基础表
        long[] weights = (long[])_baseWeights.Clone();

        // 3) 软保底：超过 70 抽后，每多一抽 SSR 权重 +softStep
        if (_pullsSinceSSR > SoftStart)
        {
            int over = _pullsSinceSSR - SoftStart;
            weights[0] += _softStep * over;
        }

        // 4) 用当前权重之和作为轮盘总长（软保底后总和 > 1000）
        long total = 0;
        foreach (long w in weights) total += w;

        long roll = rng.NextInt64(0, total);
        long acc = 0;
        for (int i = 0; i < weights.Length; i++)
        {
            acc += weights[i];
            if (roll < acc)
            {
                if (i == 0) _pullsSinceSSR = 0; // 出了 SSR 才重置计数
                return _names[i];
            }
        }
        return _names[^1]; // 兜底
    }
}

class Program
{
    static void Main()
    {
        var gacha = new PityGacha();
        var rng = new Random(2024);
        var counts = new Dictionary<string, int>();

        int maxMissStreak = 0; // 最长连续未出 SSR 的抽数
        int missStreak = 0;
        int lastSsrPull = 0;
        int ssrCount = 0;
        long totalGap = 0;
        const int N = 100_000;

        for (int pull = 1; pull <= N; pull++)
        {
            string rarity = gacha.Pull(rng);
            counts[rarity] = counts.GetValueOrDefault(rarity) + 1;

            if (rarity == "SSR")
            {
                ssrCount++;
                if (ssrCount > 1)
                    totalGap += pull - lastSsrPull; // 两次 SSR 之间隔了多少抽
                missStreak = 0;
                lastSsrPull = pull;
            }
            else
            {
                missStreak++;
                if (missStreak > maxMissStreak)
                    maxMissStreak = missStreak;
            }
        }

        Console.WriteLine($"样本 {N} 抽（软保底从第 {PityGacha.SoftStart + 1} 抽开始，硬保底 {PityGacha.HardPity} 抽必出）");
        foreach (string name in gacha.Names)
        {
            int c = counts.GetValueOrDefault(name);
            Console.WriteLine($"{name,-3} {c,7}  ({c * 100.0 / N:F2}%)");
        }
        Console.WriteLine($"SSR 平均间隔: {(double)totalGap / (ssrCount - 1):F1} 抽");
        Console.WriteLine($"最长连续未出 SSR: {maxMissStreak} 抽（硬保底 {PityGacha.HardPity} 抽生效）");
    }
}`

const pityOutput = `样本 100000 抽（软保底从第 71 抽开始，硬保底 90 抽必出）
SSR    1672  (1.67%)
SR     5104  (5.10%)
R     93224  (93.22%)
SSR 平均间隔: 59.8 抽
最长连续未出 SSR: 89 抽（硬保底 90 抽生效）

# 固定种子 2024 的示意结果；不同 .NET 版本数值会有小幅波动
# 重点：综合 SSR 率 1.67% 远高于基础 0.6%，最长连歪被卡在 89 抽`
</script>

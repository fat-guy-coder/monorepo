<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">洗牌与牌堆：Fisher-Yates / 不放回抽样 / Bag</h1>
          <p class="text-sm text-slate-500 mt-1">别再用 OrderBy 假装洗牌：从 Fisher-Yates 的正确交换、部分洗牌，到牌堆与不重复 Bag</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 3/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要洗牌 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要洗牌：有放回 vs 不放回
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前一节讲的权重随机是<strong>有放回抽样</strong>：每次抽完把结果放回去，下一次概率不变，抽 100 次可能抽到同一个东西 100 次。
          但游戏里大量场景需要<strong>不放回抽样</strong>——抽过的东西暂时不能再抽：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>扑克 / 卡牌游戏</strong>：一副牌 52 张各不相同，发完手牌就不在牌堆里了。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>抽卡 / 掉落</strong>：从奖池里抽 N 次不重复的奖励，或者 10 连抽里每种稀有度按池子配额出现。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>随机事件袋</strong>：Roguelike 在 N 个事件里不重复地挑，避免连续遇到同一个。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Tetris 7-bag</strong>：每 7 个方块恰好包含 7 种各一个，防止连续十几个不出 I 型。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>地图 / 房间随机</strong>：随机顺序排列敌人波次、Boss 招式、音乐播放列表。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧭 有放回 vs 不放回" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实现不放回抽样最经典的两种思路：<strong>先洗牌，再按顺序取前 k 个</strong>（适合要多次抽取、需要保留牌堆状态），
          或者<strong>部分洗牌只把前 k 张洗出来</strong>（只抽一次、要 O(k)）。它们共同的内核都是 <strong>Fisher-Yates 洗牌</strong>。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            有放回抽样就像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.floor(Math.random() * list.length)</code> 每次独立抽——抽到的元素不删除；
            不放回抽样就像<strong>从数组里 splice 抽走</strong>，或者先 <code class="bg-purple-100 px-1 rounded text-xs font-mono">shuffle(list)</code> 再 <code class="bg-purple-100 px-1 rounded text-xs font-mono">slice(0, k)</code>。
            Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">v-for</code> 列表打乱展示也是同一个需求：先复制再洗，别直接把 props 原地打乱。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Perm(n)</code> 内部就是 Fisher-Yates 的变体，直接返回 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[0, n)</code> 的一个随机排列；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Shuffle(n, swap)</code> 则是原地版本。
            后端里「随机抽 k 个不同推荐位 / 不重复发券」也是这个问题，区别是服务端通常要按用户 ID 做<strong>确定性种子</strong>，保证同一用户刷新结果一致、可审计可复现。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            有放回抽样像抽奖箱里摸一个球、记下颜色再<strong>扔回去</strong>；不放回抽样像<strong>摸出来就放桌上</strong>，直到摸完或摸够数量为止。
            后者天然「不重复」，但代价是每一摸都会改变剩余球的构成——这就是为什么必须维护牌堆 / 袋子状态。
          </p>
        </aside>
      </section>

      <!-- 2. 错误做法 OrderBy -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          错误做法：为什么 <code class="font-mono text-base">OrderBy(_ =&gt; rng.Next())</code> 不行
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 C# 里想打乱一个列表，网上最常见的「一行流」是：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">list.OrderBy(_ =&gt; rng.Next()).ToList()</code>。
          它看起来又短又对，实际上是<strong>分布不严格均匀 + 慢 + 疯狂分配</strong>的反模式。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="badOrderByCode" title="OrderByShuffle.cs（❌ 反模式）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（时间因机器而异，量级差异明显）：</p>
        <div class="mb-4">
          <Code language="text" :code="badOrderByOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          逐个拆解它错在哪：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">发生了什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分布偏差</td> <td class="px-4 py-2 border border-slate-200">每个元素被赋予一个随机「排序键」。<code class="bg-slate-100 px-1 rounded text-xs font-mono">Random.Next()</code> 只有 31 位（约 21 亿种），键会碰撞；而 LINQ 排序是<strong>稳定排序</strong>，键相同的元素会保持输入顺序，导致某些排列概率偏高。若有人图省事把 key 写成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">rng.Next(4)</code>，碰撞爆炸，偏差肉眼可见。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意与 JS 的区别</td> <td class="px-4 py-2 border border-slate-200">JS 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">sort(() =&gt; Math.random() - 0.5)</code> 偏差更严重——比较函数本身随机且不满足传递性。C# 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">OrderBy</code> 每个元素只调用一次 key selector，所以偏差主要来自<strong>键碰撞 + 稳定排序</strong>，而不是「每次比较都掷骰子」。别把两者混为一谈，但结论一样：都别用。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">慢 + 分配</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">OrderBy</code> 是 O(n log n) 排序，且内部要分配 key 数组、索引映射、排序缓冲区、迭代器、<code class="bg-slate-100 px-1 rounded text-xs font-mono">ToList</code> 结果数组。每洗一次牌都是一堆垃圾对象，GC 压力大。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">延迟执行的坑</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">OrderBy</code> 返回的是查询对象，不调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ToList()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ToArray()</code> 的话，<strong>每次 foreach / Count 都会重新生成随机键再排序</strong>，同一次洗牌结果根本不稳定。</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对比之下，<strong>Fisher-Yates 洗牌</strong>是原地 O(n)、O(1) 额外空间（除几个局部变量）、严格均匀的：
          每个元素被选进每个位置的概率完全相等，没有「键碰撞」这回事。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两种「随机排序」陷阱</strong><br/>
            1. <strong>C#</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">OrderBy(_ =&gt; rng.Next())</code> 不加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">.ToList()</code> 就保存下来，后面每次枚举都会重排，看起来像「每次拿到不同的牌」。<br/>
            2. <strong>JS</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">arr.sort(() =&gt; Math.random() - 0.5)</code> 在 V8 等引擎里是出了名的有偏，而且结果不可复现。前端要洗牌也请手写 Fisher-Yates。
          </p>
        </aside>
      </section>

      <!-- 3. Fisher-Yates -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Fisher-Yates 正确写法：从后往前、<code class="font-mono text-base">rng.Next(i + 1)</code>
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          算法只有 4 行，但每个字符都有讲究：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="fisherYatesBasicCode" title="FisherYates.cs（✅ 正确写法）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">用 4 张牌 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[A, B, C, D]</code> 走一遍，注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">i</code> 从末尾一步步向左收缩，「已确定区」和「待洗区」逐渐分开：</p>
        <div class="mb-4">
          <Code language="text" :code="fisherYatesWalkthrough" title="🧭 一轮交换过程（假设 rng 取到 1, 0, 0）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>为什么必须从后往前？</strong>把过程反过来看：第 i 轮从下标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0..i</code>（共 i+1 个）里<strong>等概率</strong>挑一个放到位置 i。
          第 n 个位置有 n 种选法，第 n-1 个位置有 n-1 种选法……第 2 个位置有 2 种选法，第 1 个位置自然剩 1 种。
          总路径数恰好 n × (n-1) × … × 2 × 1 = n!，每个最终排列<strong>恰好对应一条路径</strong>，所以分布严格均匀。
          如果从前往后、每次从整个数组里随机换，路径数变成 n^n，一个排列会对应多条路径，概率就不等了。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">常见错误写法对照</h3>
        <div class="mb-4">
          <Code language="csharp" :code="wrongShuffleVariants" title="❌ 三种常见写错" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">尤其注意第 3 个坑——<strong>API 上界语义不同</strong>：</p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Fisher-Yates 正确调用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">System.Random.Next(max)</td> <td class="px-4 py-2 border border-slate-200">[0, max) 左闭右开</td> <td class="px-4 py-2 border border-slate-200 font-mono">rng.Next(i + 1)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">System.Random.Next(min, max)</td> <td class="px-4 py-2 border border-slate-200">[min, max) 左闭右开</td> <td class="px-4 py-2 border border-slate-200 font-mono">rng.Next(0, i + 1)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Godot RandomNumberGenerator.RandiRange(from, to)</td> <td class="px-4 py-2 border border-slate-200">[from, to] 两端都闭</td> <td class="px-4 py-2 border border-slate-200 font-mono">_rng.RandiRange(0, i)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Godot RandomNumberGenerator.Randi()</td> <td class="px-4 py-2 border border-slate-200">uint 全范围，容易得到模偏差</td> <td class="px-4 py-2 border border-slate-200">洗牌别手写取模，直接用 RandiRange</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Next(i)</code> 漏掉 +1 是最隐蔽的错</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">rng.Next(i)</code> 的取值是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0..i-1</code>，<strong>永远不会选中自己</strong>：
            当 i=1 时只能 j=0，必然交换；2 张牌 [A,B] 洗出来永远是 [B,A]。牌一多看不出崩溃，但分布已经彻底错了。
            Godot 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandiRange</code> 是闭区间，写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandiRange(0, i)</code> 才对，<strong>不要照搬 C# 的 i+1</strong>，否则会越界。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>从前往后其实也能写对，但形式是「把第 i 位与 <strong>i..n-1</strong> 中随机一位交换」：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">int j = rng.Next(i, n); (a[i], a[j]) = (a[j], a[i]);</code>。
            两种形式都正确；<strong>从后往前</strong>的优势是和「部分洗牌只抽前 k 张」共用同一个直觉（前面是已确定区），而且交换位置 i 之后它就不再参与后续，不容易写错范围。
          </p>
        </aside>
      </section>

      <!-- 4. 部分洗牌 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          部分洗牌：只抽前 k 张，O(k) 而不是 O(n)
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果只需要从 10000 个候选里不放回抽 3 个奖，没必要洗整个数组（O(n)）。<strong>部分洗牌（partial shuffle）</strong>只做前 k 轮交换：
          每一轮把当前位置 i 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">i..n-1</code> 里的随机位置交换，抽完前 k 个位置就停。
          复杂度降到 <strong>O(k)</strong>，而且完全不动原数组。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="partialShuffleCode" title="PartialShuffle.cs（✅ 不放回抽 k 个）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出（每个元素被抽中的理论概率是 k/n = 30%；大量重复后频率收敛到约 30%）：</p>
        <div class="mb-4">
          <Code language="text" :code="partialShuffleOutput" title="📟 Output（示意）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么它等价于「完整洗牌后取前 k 个」？完整洗牌的最后一轮（i = k-1）只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0..k-1</code> 的交换，
          它的交换结果与后面 i = n-1 … k 轮的交换<strong>互不影响</strong>。而完整洗牌的每一轮从后往前只改变位置 i，前 k 个位置形成的就是一个均匀随机子集。所以提前 k 轮停下，分布完全一样。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐算法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">整副牌打乱（后续要反复抽）</td> <td class="px-4 py-2 border border-slate-200">完整 Fisher-Yates</td> <td class="px-4 py-2 border border-slate-200 font-mono">O(n) 时间，原地</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">从大池子里抽一次 k 个不重复</td> <td class="px-4 py-2 border border-slate-200">部分洗牌（拷贝后前 k 轮）</td> <td class="px-4 py-2 border border-slate-200 font-mono">O(k) 交换 + O(n) 拷贝</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">n 极大（百万级）、k 很小、内存也敏感</td> <td class="px-4 py-2 border border-slate-200">蓄水池抽样 / 哈希映射稀疏洗牌</td> <td class="px-4 py-2 border border-slate-200 font-mono">O(k) 时间，O(k) 空间</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>封成通用方法 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SampleWithoutReplacement&lt;T&gt;(source, k, rng)</code>：
            先校验 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">0 &lt;= k &lt;= source.Count</code>，先拷贝再交换（不污染调用方传进来的配置表 / 原始牌库），
            返回值永远是新列表。需要确定性时，<code class="bg-emerald-100 px-1 rounded text-xs font-mono">rng</code> 由外部注入，不要在方法内部 new 随机种子。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            部分洗牌像<strong>发牌时只洗你需要的几张</strong>：从牌堆里随机抽一张放左边（第 0 位），再从剩下的随机抽一张放第 1 位……
            抽满 k 张就停手，剩下的牌顺序没人关心。完整洗牌则是把整副牌都洗匀，适合接下来要一张张发完的情形。
          </p>
        </aside>
      </section>

      <!-- 5. 不放回抽样与牌堆 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          不放回抽样与牌堆：抽牌堆 / 弃牌堆 / 洗回弃牌堆
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          卡牌游戏、DBG（牌组构筑）、随机事件系统里，只要需要<strong>跨时间保存抽取状态</strong>，就该用<strong>牌堆（deck）</strong>而不是每次重新抽样。
          一个最小可用的牌堆有 3 个容器：
        </p>

        <div class="mb-4">
          <Code language="text" :code="deckArchitectureDiagram" title="🧭 牌堆的三个区域与流动" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>抽牌堆（draw pile）</strong>：已经洗好的牌，从<strong>顶部</strong>抽。用数组实现时把「末尾」当顶部，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveAt(Count - 1)</code> 是 O(1)；从下标 0 抽并 RemoveAt(0) 是 O(n)，牌多时别这么干。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>弃牌堆（discard pile）</strong>：用过的牌按使用顺序堆进去。它<strong>不参与抽牌</strong>，直到抽牌堆被抽空。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>手牌 / 场上牌（hand / board）</strong>：玩家手里的牌<strong>既不在抽牌堆也不在弃牌堆</strong>。洗回时绝不能把它们混进去，否则等于凭空多出牌。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>洗回弃牌堆（reshuffle）</strong>：抽牌堆为空的瞬间，把弃牌堆整体倒回抽牌堆、清空弃牌堆、执行一次 Fisher-Yates。是否在抽牌前自动触发取决于玩法（有些游戏抽空直接判负，如《Slay the Spire》抽牌堆空时洗弃牌堆）。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程：一次 Draw 的完整决策</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">检查抽牌堆是否为空。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">若空且弃牌堆非空 → <strong>洗回弃牌堆</strong>（把弃牌堆的牌加到抽牌堆并洗牌，然后清空弃牌堆）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">若两边都空 → 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code>，由调用方决定是判负、跳过还是报错。别在这里偷偷造一张牌。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">从抽牌堆顶部取一张返回（此时已离开牌堆，进入「手牌」逻辑）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600">牌用完后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Discard(card)</code> 放进弃牌堆；<strong>注意不要把「打出但还没结算」的牌提前放进去</strong>。</span> </li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            牌堆很像前端的<strong>消息队列 / 待办列表 + 已完成列表</strong>：待办（抽牌堆）用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">pop()</code> 从队尾取，取出来正在处理的任务（手牌）两边都不在，
            处理完通过 <code class="bg-purple-100 px-1 rounded text-xs font-mono">push()</code> 进已完成（弃牌堆）；待办清空时，把已完成倒回去重新打乱。
            同样，别每次取任务前都重新洗一遍——那等于每次都从「全部任务」里抽，已经做完的任务会不断重复出现。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            牌堆状态可以直接序列化成存档字段（<code class="bg-teal-100 px-1 rounded text-xs font-mono">drawPile []int</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">discardPile []int</code>）；
            后端做「不重复派单」时也是同样的思路：<strong>队列 + 已用集合</strong>，用完放回队列尾部并重新打乱。
            区别是游戏里这副牌通常是<strong>玩家本地拥有的状态</strong>，如果要在服务端裁决，服务端必须持有同一份牌堆顺序（这就引出第 5 篇的确定性随机）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：洗回时机的两个经典 bug</strong><br/>
            1. <strong>每次抽牌都重洗整副</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Draw()</code> 里无条件 shuffle → 已经抽过的牌又被洗回抽牌堆，变成有放回，弃牌堆形同虚设。<br/>
            2. <strong>把弃牌堆和抽牌堆一起洗</strong>：抽牌堆里剩余的牌 + 弃牌堆一起重洗，打乱了原有的均匀随机；正确做法是<strong>只在抽牌堆为空时</strong>把弃牌堆倒过来洗。
          </p>
        </aside>
      </section>

      <!-- 6. Bag 机制 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Bag 机制：Tetris 7-bag、不重复袋与加权袋
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Bag（袋子）</strong>是放进「牌堆」思想的一种特殊形态：预先规定一个袋子里的内容，洗匀后按顺序取，
          <strong>取空后整体重新装袋并洗匀</strong>。它保证同一袋内绝不重复，从而消除「连续很久抽不到某个元素」的最坏情况。
          最著名的应用是《俄罗斯方块》的 <strong>7-bag</strong> 随机生成器：每 7 个方块里 I、O、T、S、Z、J、L 各出现一次。
        </p>

        <div class="mb-4">
          <Code language="text" :code="bagDiagram" title="🧭 7-bag：每袋 7 种各 1 个，袋内洗匀逐张取出" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">三种常见 Bag 变体</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">变体</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">袋子内容</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">保证的性质</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">经典 7-bag（等权不重复袋）</td> <td class="px-4 py-2 border border-slate-200">{I,O,T,S,Z,J,L} 各 1 个，洗匀</td> <td class="px-4 py-2 border border-slate-200">任意连续 7 个必齐全；同种方块最大间隔 12 个（跨袋尾首），不会出现 25 个都不出 I 的极端情况。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">加权不重复袋</td> <td class="px-4 py-2 border border-slate-200">按权重放多份：普通 ×3、稀有 ×2、史诗 ×1（共 6 张）</td> <td class="px-4 py-2 border border-slate-200">每袋内比例精确固定（50% / 33% / 17%），比独立加权抽样方差更小，适合抽卡/奖池保底感。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机不重复袋（洗牌抽取）</td> <td class="px-4 py-2 border border-slate-200">N 个不同元素各 1 个</td> <td class="px-4 py-2 border border-slate-200">抽完一轮前不会重复；适用随机事件、随机 Buff、Boss 招式轮换。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">Bag 与普通洗牌牌堆的区别</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>袋子是循环装填的</strong>：抽空后自动按固定配方重装，不需要玩家/系统手动处理弃牌堆；而牌堆的弃牌堆里有什么取决于实际打出了什么牌。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不放回只在袋内生效</strong>：不同袋之间同种元素可以紧挨着出现（比如上一袋最后一个 I 和下一袋第一个 I 相邻），7-bag 正是靠这一点在「不重复」和「随机」之间取平衡。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>加权 bag 用「份数」而不是真实权重</strong>：权重 3:2:1 等价于袋里放 3 份、2 份、1 份，代码简单且每袋比例严格固定。若权重是大浮点数，可先按最大公约数缩放成小整数再装袋。</span> </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            7-bag 就像<strong>一盒 7 种口味的糖，每种一颗</strong>：你闭眼每次摸一颗，摸完一整盒再拆新盒。
            这保证你每一盒都能吃到每种口味，但上一盒最后一颗和下一盒第一颗可能撞味。
            纯随机（有放回）像每次摸完把糖放回盒子——可能连摸 20 颗都是同一种；纯轮换（固定顺序 I→O→T→…）又太机械、玩家能背出来。Bag 是两者之间的甜点。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Bag 的<strong>放回 / 重装时机</strong>是核心状态机：</p>
        </aside>
        <p class="text-slate-600 mb-4 leading-relaxed">
          正确时机只有两种：① <strong>抽之前发现袋空，立即按配方重装并洗匀</strong>（延迟重装，最常用）；
          ② 抽走最后一张时立刻重装。两种在行为上等价，但必须保证<strong>重装只在袋子为空时发生</strong>。
          不要在袋子里还有东西时「重新洗」（会丢掉配方保证），也不要在每次抽完后把抽到的元素放回袋中（退化回有放回）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Bag 的「空」要精确判断</strong><br/>
            延迟重装时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">Draw()</code> 必须先判空再重装。若写成「抽完再判断是否为空」，最后一抽后袋子为空，
            但调用方可能在这期间 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Peek()</code> / 查看下一张，就会看到空袋；统一成<strong>入口处判空 + 保证不变量「调用后若还有需求，袋非空或已重装」</strong>更稳。
          </p>
        </aside>
      </section>

      <!-- 7. Godot C# 实战：牌堆 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Godot C# 实战：Fisher-Yates 与牌堆类 Draw / Discard / Reshuffle
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个可以直接挂在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 上的牌堆脚本。
          用 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>（可显式设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Seed</code>，便于复现），
          注意它和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Random</code> 的区间语义差异：<strong>RandiRange 两端闭区间</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotDeckCode" title="Deck.cs（⚠️ 记得把类名和文件名保持一致）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">挂到场景节点运行后 Output 示例：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotDeckOutput" title="📟 Output（固定 Seed 下可复现）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>顶部 = 列表末尾</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Draw</code> 取 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_drawPile[^1]</code> 并 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveAt(Count - 1)</code>，O(1)，且洗牌交换也直接作用在这个数组上。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>ReshuffleDiscard 不碰手牌</strong>：只把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_discardPile</code> 倒进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_drawPile</code> 后清空弃牌堆。手牌由调用方持有（字符串只是示例，真实项目可用 Card 资源 / 枚举 / int id）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>抽空返回 null</strong>：引擎外部若开启可空引用，可把返回类型写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string?</code>，调用方必须处理「无牌可抽」。不要返回空字符串冒充一张牌。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>卡牌对象而不是字符串</strong>：正式项目建议把每个卡牌做成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Card</code> 类或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code>，牌堆存实例引用，避免复制/别名问题。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            牌堆脚本像一个 Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useDeck()</code> composable：内部维护两个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref&lt;Card[]&gt;</code>（drawPile / discardPile），
            暴露 <code class="bg-purple-100 px-1 rounded text-xs font-mono">draw()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">discard(card)</code>；界面只读派生的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">drawPileCount</code>。
            Godot 里把「纯逻辑类」和「节点」分开，甚至可以让牌堆逻辑不继承 Node，方便单测。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            牌堆的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Draw / Discard / Reshuffle</code> 很像 Go 里一个<strong>带内部状态的服务结构体</strong>：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">type Deck struct { draw, discard []Card; rng *rand.Rand }</code>，方法都挂指针接收者。
            区别在于 Godot 里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 是引擎对象，而 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Rand</code> 非并发安全，跨 goroutine 共用一个 RNG 要加锁——游戏里也同理，别多个节点共用一个 RNG。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>牌堆逻辑保持<strong>确定性 + 可注入 RNG</strong>：构造时传入 seed，所有洗牌只消费这一个 RNG。
            这样回放、联机校验和单元测试都能通过「相同 seed → 相同抽牌序列」验证；在 Editor 里想要真随机，再调用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_rng.Randomize()</code> 覆盖 seed。
          </p>
        </aside>
      </section>

      <!-- 8. Godot C# 实战：加权不重复 Bag -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot C# 实战：加权不重复 Bag
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把上一节的思路从「抽牌堆 + 弃牌堆」简化为「一个袋子」：袋子空时按配方重新装填并洗匀；每次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Draw</code> 从袋尾取一个。
          下面用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;string, int&gt;</code> 表示「每袋放几份」，可以直接把 Tetris 7-bag 改成 7 种方块各 1 份。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotWeightedBagCode" title="WeightedBag.cs（加权不重复袋）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出示意（每袋固定 3 普通、2 稀有、1 史诗，顺序随机）：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotWeightedBagOutput" title="📟 Output（固定 Seed 示意）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>7-bag 只差一个配方</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">entriesPerBag</code> 换成
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{["I"]=1, ["O"]=1, ["T"]=1, ["S"]=1, ["Z"]=1, ["J"]=1, ["L"]=1}</code> 即可。
          抽空时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Refill</code> 会清空旧袋（虽然此时本来就空）、按配方装填、Fisher-Yates 洗匀。
          若同一帧有多个系统同时抽袋，只需保证 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Draw</code> 是单线程调用（Godot 主线程天然如此）。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么用份数而不是浮点权重</strong>：份数都是整数，装袋后每个元素权重精确等于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">份数 / 袋总份数</code>，一袋内严格保比例，没有浮点误差；袋子是 6 张还是 60 张只影响方差大小。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>调配方不要清空半袋</strong>：如果游戏中途需要改权重（例如玩家获得掉落加成），通常的做法是标记「下一袋生效」，等当前袋抽空再重装；直接清空当前袋会吞掉剩余的配额。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>需要确定性就存 seed + 袋状态</strong>：多人游戏同步 Bag 时，要么所有客户端用同一 seed 同步抽，要么把 bag 内容直接放进快照。</span> </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            加权不重复 Bag 像<strong>奶茶店的配料盒</strong>：一盒里固定放 3 份珍珠、2 份椰果、1 份布丁，店员摇匀后每次拿最上面的一份。一盒用完再补一盒新的。
            这样每卖 6 杯，配料比例一定对得上；顾客也不用担心「运气差连喝 6 杯珍珠」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">Bag</code> 并不排斥「偶尔的惊喜」：如果希望不同袋之间也能做出差异，
            可以把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Refill</code> 的配方做成每袋动态计算（例如根据当前关卡掉落表生成 1 份精英掉落），再装袋洗匀。
            只要每袋内保证「不重复 + 比例确定」，外层的随机性完全由配方决定。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把「袋」写成「每次抽完放回」</strong><br/>
            如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Draw</code> 里写成了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_bag.RemoveAt(top); _bag.Add(item);</code> 再返回，
            看起来也用到了「袋子 + Fisher-Yates」，但元素立刻被放回，效果变成有放回抽样，7-bag 保证彻底失效。
            袋子要<strong>越抽越空</strong>，空了才在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Refill</code> 里批量补充。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误汇总
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些坑几乎每个项目都会踩一遍，逐条对照排查：
        </p>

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
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Random.Shared / 全局 RNG 直接洗牌</td> <td class="px-4 py-2 border border-slate-200">状态全局共享：加载顺序、其他系统抽随机数都会影响结果，无法回放/联机同步，测试也不可复现。</td> <td class="px-4 py-2 border border-slate-200">每个系统持有自己的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Random</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>，显式传 seed。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">每次 Draw 都洗整副牌</td> <td class="px-4 py-2 border border-slate-200">不放回失效，弃牌堆/手牌边界失效，抽过的牌会重复出现。</td> <td class="px-4 py-2 border border-slate-200">只在抽牌堆为空时 Reshuffle 弃牌堆；Draw 本身只取牌不洗牌。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">原地洗牌传入配置表 / 静态数组</td> <td class="px-4 py-2 border border-slate-200">配置的原始顺序被永久改变：编辑器 / 后续关卡 / 其他玩家初始化顺序全乱，且难排查。</td> <td class="px-4 py-2 border border-slate-200">先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">new List&lt;T&gt;(config)</code> 复制再洗，原配置只读。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Bag 放回时机错误</td> <td class="px-4 py-2 border border-slate-200">抽完立刻放回 = 有放回；半袋时清空重装 = 吞配额；抽空后忘了重装 = 卡死 / 越界。</td> <td class="px-4 py-2 border border-slate-200">只在袋空时按配方重装；抽牌只 Remove 不 Add。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Next(i) 少写 +1 / 混淆闭开区间</td> <td class="px-4 py-2 border border-slate-200">不能选中自己，或 Godot 越界；分布错误或运行时异常。</td> <td class="px-4 py-2 border border-slate-200">C# 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Next(i + 1)</code>；Godot 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RandiRange(0, i)</code>。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">从前往后 + 随机交换任意位置</td> <td class="px-4 py-2 border border-slate-200">n^n 路径映射到 n! 排列，分布不均匀（与 JS 随机 comparator 类似）。</td> <td class="px-4 py-2 border border-slate-200">从后往前 <code class="bg-slate-100 px-1 rounded text-xs font-mono">j = rng.Next(i + 1)</code>；或者从前往前 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Next(i, n)</code>。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">从下标 0 抽并 RemoveAt(0)</td> <td class="px-4 py-2 border border-slate-200">每次抽牌 O(n) 搬移整个数组，牌多或高频抽牌时卡顿。</td> <td class="px-4 py-2 border border-slate-200">数组末尾当牌顶，<code class="bg-slate-100 px-1 rounded text-xs font-mono">RemoveAt(Count - 1)</code> O(1)。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：用「统计测试」验证洗牌，而不是肉眼</strong><br/>
            从 3 张牌里洗 1000 次，如果某个排列总共出现 0 次或次数明显异常，多半是区间/方向写错了。
            更可靠的做法是写一个快速循环统计（例如 6 个排列各期望 1/6），或者直接用 n=2 的边界案例：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Next(i)</code> 写错时 [A,B] 永远只有 [B,A]。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            抽卡 / 牌堆这类「有玩法语义」的随机，统一收口到一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Deck</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Bag</code> 类里：
            构造时决定 seed，洗牌只暴露一次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Shuffle()</code>，抽牌走 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Draw()</code>，状态可序列化。
            不要一会儿用 LINQ、一会儿手写循环、一会儿共享全局 RNG。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端里最常踩的是「直接 <code class="bg-purple-100 px-1 rounded text-xs font-mono">props.items.sort()</code>」——既原地修改又没洗牌；
            再进一步就是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">[...items].sort(() =&gt; Math.random() - 0.5)</code>——复制对了但分布错。
            正确答案和这里一样：<code class="bg-purple-100 px-1 rounded text-xs font-mono">const shuffled = [...items]; fisherYates(shuffled, rng);</code>。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>有放回</strong>每次独立选；<strong>不放回</strong>需要洗牌或牌堆维护已抽集合。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OrderBy(_ =&gt; rng.Next())</code> 慢、分配多、有键碰撞偏差，还是延迟执行——别用。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Fisher-Yates</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for (int i = n - 1; i &gt; 0; i--) { int j = rng.Next(i + 1); Swap(i, j); }</code>，严格均匀、原地 O(n)。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>部分洗牌</strong>只做前 k 轮，O(k)；先拷贝不污染原数组。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>牌堆</strong>：抽牌堆取顶 → 用后进弃牌堆 → 抽空才把弃牌堆洗回；手牌既不进抽牌堆也不进弃牌堆。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Bag</strong>：整袋洗匀后逐张取，空了再按配方重装；7-bag 保证不重复，加权袋用整数份数保比例。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>跨系统复现</strong>：RNG 由系统自己持有并显式传入 seed；下一篇讲不依赖「抽牌顺序」的确定性随机。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="checklist" title="✅ 上线前自查清单" :hiddenToolbar="true" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把这一页浓缩成 Go 代码就是：<code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Shuffle(len(a), func(i, j int) { a[i], a[j] = a[j], a[i] })</code>
            + 一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Deck</code> 结构体。Go 标准库已经帮你写好了洗牌；游戏里多出来的复杂度不在算法，
            而在<strong>牌堆状态的生命周期</strong>（手牌、弃牌、洗回、存档与联机一致）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节 <Link :route="'game-algo-rng-4-distributions'" text="随机分布" animation="none" size="small" class="p-0! text-sm! font-normal! text-blue-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> 会讲正态、泊松、指数等连续/离散分布；
            这一节则是「均匀随机如何被消费成不重复序列」。两者结合，基本覆盖游戏里 90% 的随机需求。
          </p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-rng-2-weighted'" text="← 上一节：权重随机" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-rng-4-distributions'" text="下一节：随机分布 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要洗牌" },
  { id: "sec-2", name: "OrderBy 为什么不行" },
  { id: "sec-3", name: "Fisher-Yates 正确写法" },
  { id: "sec-4", name: "部分洗牌" },
  { id: "sec-5", name: "不放回抽样与牌堆" },
  { id: "sec-6", name: "Bag 机制" },
  { id: "sec-7", name: "Godot 实战：牌堆" },
  { id: "sec-8", name: "Godot 实战：加权 Bag" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const conceptDiagram = `有放回抽样（独立每次）
  候选 [A, B, C]  ──抽──▶  A  ──放回──▶ 候选仍是 [A, B, C]
  下一次仍可能抽到 A；抽 10 次可能 A×10

不放回抽样（抽过就没了）
  牌堆 [A, B, C]  ──抽──▶  A  ──▶ 牌堆变成 [B, C]
  下一次只能在 B、C 里抽；抽满 3 次后牌堆为空

实现方式：
  (1) 完整洗牌 → 依次取顶 / 取前 k 个      （需要多次抽、保留牌堆状态）
  (2) 部分洗牌 → 只把前 k 个位置洗出来      （只抽一次、要 O(k)）
  (3) Bag     → 固定配方装袋、空了重装      （要「不重复 + 比例固定」）`

const badOrderByCode = `using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

class Program
{
    static void Main()
    {
        var rng = new Random(42);
        var deck = Enumerable.Range(0, 52).ToList();

        // ❌ 反模式：用随机数当排序键
        List<int> shuffled = deck.OrderBy(_ => rng.Next()).ToList();

        // 💥 坑 1：OrderBy 延迟执行，没 ToList 的话每次枚举都会重新洗牌
        IEnumerable<int> lazy = deck.OrderBy(_ => rng.Next());
        Console.WriteLine($"第一次枚举首张: {lazy.First()}");
        Console.WriteLine($"第二次枚举首张: {lazy.First()}"); // 大概率不同！

        // 💥 坑 2：每次洗牌分配大量临时对象，慢
        var sw = Stopwatch.StartNew();
        for (int k = 0; k < 10_000; k++)
        {
            var unused = deck.OrderBy(x => rng.Next()).ToList();
        }
        sw.Stop();
        Console.WriteLine($"OrderBy 洗牌 10000 次: {sw.ElapsedMilliseconds} ms");

        // ✅ 对照：Fisher-Yates 原地交换，无额外分配
        var deck2 = Enumerable.Range(0, 52).ToList();
        sw.Restart();
        for (int k = 0; k < 10_000; k++)
        {
            for (int i = deck2.Count - 1; i > 0; i--)
            {
                int j = rng.Next(i + 1); // 0..i 闭区间
                (deck2[i], deck2[j]) = (deck2[j], deck2[i]);
            }
        }
        sw.Stop();
        Console.WriteLine($"Fisher-Yates 洗牌 10000 次: {sw.ElapsedMilliseconds} ms");
        Console.WriteLine($"前 5 张: {string.Join(", ", shuffled.Take(5))}");
    }
}`

const badOrderByOutput = `第一次枚举首张: 23
第二次枚举首张: 7
OrderBy 洗牌 10000 次: 85 ms
Fisher-Yates 洗牌 10000 次: 4 ms
前 5 张: 17, 4, 38, 0, 29

# 示意输出：具体数值/耗时因机器与 .NET 版本而异
# 差距主要来自：LINQ 分配 + O(n log n) 排序 vs 原地 O(n) 交换`

const fisherYatesBasicCode = `using System;
using System.Collections.Generic;

static class Shuffle
{
    // 原地洗牌：严格均匀，O(n) 时间，O(1) 额外空间
    public static void FisherYates<T>(IList<T> list, Random rng)
    {
        for (int i = list.Count - 1; i > 0; i--)
        {
            // System.Random.Next(max) 返回 [0, max)，所以 Next(i + 1) 是 0..i
            int j = rng.Next(i + 1);
            (list[i], list[j]) = (list[j], list[i]);
        }
    }
}

class Program
{
    static void Main()
    {
        var cards = new List<string> { "A", "B", "C", "D" };
        var rng = new Random(2024);

        Shuffle.FisherYates(cards, rng);
        Console.WriteLine($"洗牌结果: {string.Join(" ", cards)}");

        // 验证均匀性：3 张牌共 6 种排列，各应出现约 1/6
        var counts = new Dictionary<string, int>();
        const int rounds = 60_000;
        for (int r = 0; r < rounds; r++)
        {
            var three = new List<string> { "A", "B", "C" };
            Shuffle.FisherYates(three, rng);
            string key = string.Join("", three);
            counts[key] = counts.GetValueOrDefault(key) + 1;
        }
        Console.WriteLine($"--- 3 张牌洗 {rounds} 次，各排列次数（理论 {rounds / 6}）---");
        foreach (string key in new[] { "ABC", "ACB", "BAC", "BCA", "CAB", "CBA" })
            Console.WriteLine($"{key}: {counts.GetValueOrDefault(key)}");
    }
}`

const fisherYatesWalkthrough = `初始         [ A, B, C, D ]
             i = 3，在 0..3 里选 j = 1 → 交换 a[3] 与 a[1]
             [ A, D, C, B ]   ← 位置 3 固定为 B，不再参与
             i = 2，在 0..2 里选 j = 0 → 交换 a[2] 与 a[0]
             [ C, D, A, B ]   ← 位置 2 固定为 A
             i = 1，在 0..1 里选 j = 0 → 交换 a[1] 与 a[0]
             [ D, C, A, B ]   ← 位置 1 固定为 C，位置 0 剩 D
完成         [ D, C, A, B ]

范围收缩：i=3 → 4 选 1；i=2 → 3 选 1；i=1 → 2 选 1
路径总数 4 × 3 × 2 = 24 = 4! → 每个排列恰好一条路径 → 均匀`

const wrongShuffleVariants = `// ❌ 错误 1：从前往后 + 每次在整个数组里随机交换
for (int i = 0; i < n; i++)
{
    int j = rng.Next(n);      // 0..n-1，i 之前的位置也可能被换
    (a[i], a[j]) = (a[j], a[i]);
}
// n 次决定、每次 n 种选择 → n^n 条路径映射到 n! 个排列
// 路径数不能被 n! 整除 → 分布必然有偏（n=2 时 [A,B]、[B,A] 各 1/2? 实际各 1/2 是巧合，n=3 即偏）

// ❌ 错误 2：从后往前但忘了 +1（C# Next 上界是开区间）
for (int i = n - 1; i > 0; i--)
{
    int j = rng.Next(i);      // 实际是 0..i-1，永远不会选到自己！
    (a[i], a[j]) = (a[j], a[i]);
}
// 例：2 张牌 [A,B] 永远洗成 [B,A]

// ❌ 错误 3：Godot RandiRange 是闭区间，却照抄 i + 1
for (int i = n - 1; i > 0; i--)
{
    int j = _rng.RandiRange(0, i + 1); // 可能返回 i+1 → IndexOutOfRangeException
    (a[i], a[j]) = (a[j], a[i]);
}`

const partialShuffleCode = `using System;
using System.Collections.Generic;

static class Sample
{
    // 从 source 中等概率不放回抽取 k 个；不改动 source
    public static List<T> SampleWithoutReplacement<T>(IReadOnlyList<T> source, int k, Random rng)
    {
        if (k < 0 || k > source.Count)
            throw new ArgumentOutOfRangeException(nameof(k));

        var pool = new List<T>(source); // 拷贝一份，原配置表保持不变
        for (int i = 0; i < k; i++)
        {
            int j = rng.Next(i, pool.Count); // [i, Count)：从「未确定区」里选
            (pool[i], pool[j]) = (pool[j], pool[i]);
        }
        pool.RemoveRange(k, pool.Count - k); // 只保留前 k 个
        return pool;
    }
}

class Program
{
    static void Main()
    {
        var candidates = new List<int> { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
        var rng = new Random(7);

        List<int> picked = Sample.SampleWithoutReplacement(candidates, 3, rng);
        Console.WriteLine($"抽到: {string.Join(", ", picked)}");
        Console.WriteLine($"原候选: {string.Join(", ", candidates)}"); // 未被修改

        // 验证每个元素被抽中的概率应趋近 k/n = 0.3
        var hits = new int[candidates.Count];
        const int rounds = 100_000;
        for (int r = 0; r < rounds; r++)
        {
            foreach (int v in Sample.SampleWithoutReplacement(candidates, 3, rng))
                hits[v]++;
        }
        Console.WriteLine("--- 各元素命中率（理论 30.0%）---");
        for (int v = 0; v < hits.Length; v++)
            Console.WriteLine($"{v}: {hits[v] * 100.0 / rounds:F2}%");
    }
}`

const partialShuffleOutput = `抽到: 4, 1, 8
原候选: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
--- 各元素命中率（理论 30.0%）---
0: 29.96%
1: 30.12%
2: 29.87%
3: 30.05%
4: 29.91%
5: 30.08%
6: 29.94%
7: 30.03%
8: 29.99%
9: 30.05%

# 示意输出：固定种子可复现，频率围绕 30% 波动`

const deckArchitectureDiagram = `                ┌──────────────────────────┐
                │   抽牌堆 draw pile        │   ← Fisher-Yates 洗好
                │  [ bottom ... top ]      │
                └────────────┬─────────────┘
                             │ Draw(): 从顶部取，O(1)
                             ▼
                ┌──────────────────────────┐
                │   手牌 / 场上牌            │   ← 不属于任何牌堆
                │   （玩家持有，可能被打出）     │
                └────────────┬─────────────┘
                             │ Discard(card)
                             ▼
                ┌──────────────────────────┐
                │   弃牌堆 discard pile     │   ← 用过的牌
                │  [ ... ]                 │
                └────────────┬─────────────┘
                             │ 仅当 draw pile 为空时
                             │ ReshuffleDiscard():
                             │ 全部倒回 + 清空 + 洗牌
                             └──────▶ 回到抽牌堆`

const bagDiagram = `7-bag（俄罗斯方块）
  ┌── 袋子（7 种各 1 个，洗匀后）──────────────┐
  │  [ J, I, Z, L, O, S, T ]                │
  └──────────────────────────────────────────┘
   Draw → T   Draw → S   Draw → O   ...（袋内绝不重复）
   抽空后：重新装入 {I,O,T,S,Z,J,L} 各 1 个并洗匀

加权不重复袋（抽卡 / 掉落）
  ┌── 袋子（普通×3，稀有×2，史诗×1，共 6 份）──┐
  │  [ 普通, 史诗, 普通, 稀有, 稀有, 普通 ]      │
  └──────────────────────────────────────────┘
  一袋内比例严格 = 3:2:1；抽空后下一袋重新装填

关键不变量：
  袋内：不重复 / 比例固定
  袋间：允许同种相邻（如 7-bag 的袋尾与下袋袋首）`

const godotDeckCode = `using Godot;
using System.Collections.Generic;

// 文件名与类名一致：Deck.cs
public partial class Deck : Node
{
    [Export] public int Seed = 12345; // 固定种子 -> 抽牌序列可复现

    private readonly List<string> _drawPile = new();
    private readonly List<string> _discardPile = new();
    private readonly RandomNumberGenerator _rng = new();

    public int DrawPileCount => _drawPile.Count;
    public int DiscardPileCount => _discardPile.Count;

    public override void _Ready()
    {
        _rng.Seed = (ulong)Seed; // 想真随机可改为：if (Seed == 0) _rng.Randomize();
        BuildDeck();

        // 演示：抽 5 张，再放进弃牌堆
        for (int i = 0; i < 5; i++)
        {
            string card = Draw();
            GD.Print($"抽到 {card}，抽牌堆剩 {DrawPileCount}");
            Discard(card);
        }
        GD.Print($"弃牌堆 {DiscardPileCount} 张（抽牌堆抽空后才会洗回）");
    }

    private void BuildDeck()
    {
        _drawPile.Clear();
        _discardPile.Clear();
        foreach (string suit in new[] { "S", "H", "C", "D" })
            for (int rank = 1; rank <= 13; rank++)
                _drawPile.Add($"{suit}{rank}");
        FisherYates(_drawPile);
    }

    public void FisherYates(List<string> list)
    {
        for (int i = list.Count - 1; i > 0; i--)
        {
            // Godot 的 RandiRange(from, to) 两端都是闭区间 -> 0..i
            int j = _rng.RandiRange(0, i);
            (list[i], list[j]) = (list[j], list[i]);
        }
    }

    // 返回 null 表示两堆都空（调用方决定判负/跳过）
    public string Draw()
    {
        if (_drawPile.Count == 0)
        {
            if (_discardPile.Count == 0) return null;
            ReshuffleDiscard();
        }
        int top = _drawPile.Count - 1;
        string card = _drawPile[top];
        _drawPile.RemoveAt(top); // 末尾即牌顶，O(1)
        return card;
    }

    public void Discard(string card)
    {
        if (card != null) _discardPile.Add(card);
    }

    private void ReshuffleDiscard()
    {
        // 只把弃牌堆倒回抽牌堆；手牌不在弃牌堆里，不会被误洗回来
        _drawPile.AddRange(_discardPile);
        _discardPile.Clear();
        FisherYates(_drawPile);
    }
}`

const godotDeckOutput = `抽到 C7，抽牌堆剩 51
抽到 S1，抽牌堆剩 50
抽到 D11，抽牌堆剩 49
抽到 H4，抽牌堆剩 48
抽到 C2，抽牌堆剩 47
弃牌堆 5 张（抽牌堆抽空后才会洗回）

# 固定 Seed=12345 时每次运行结果一致；改 Seed 得到另一组序列`

const godotWeightedBagCode = `using Godot;
using System.Collections.Generic;

// 文件名与类名一致：WeightedBag.cs
public partial class WeightedBag : Node
{
    [Export] public int Seed = 12345;

    private readonly RandomNumberGenerator _rng = new();
    private readonly List<string> _bag = new();

    public override void _Ready()
    {
        _rng.Seed = (ulong)Seed;

        // 每袋配方：普通 3 份、稀有 2 份、史诗 1 份
        // 改成 7 种各 1 份，就是 Tetris 7-bag
        var recipe = new Dictionary<string, int>
        {
            ["Common"] = 3,
            ["Rare"] = 2,
            ["Epic"] = 1,
        };

        for (int round = 0; round < 3; round++)
        {
            var draws = new List<string>();
            for (int i = 0; i < 6; i++)
                draws.Add(Draw(recipe));
            GD.Print($"第 {round + 1} 袋: {string.Join(", ", draws)}");
        }
    }

    private string Draw(Dictionary<string, int> recipe)
    {
        if (_bag.Count == 0)
            Refill(recipe); // 只在袋空时重装

        int top = _bag.Count - 1;
        string item = _bag[top];
        _bag.RemoveAt(top); // 取出即离开袋子，不放回
        return item;
    }

    private void Refill(Dictionary<string, int> recipe)
    {
        _bag.Clear();
        foreach (KeyValuePair<string, int> kv in recipe)
        {
            for (int c = 0; c < kv.Value; c++)
                _bag.Add(kv.Key);
        }
        FisherYates(_bag);
    }

    private void FisherYates(List<string> list)
    {
        for (int i = list.Count - 1; i > 0; i--)
        {
            int j = _rng.RandiRange(0, i); // 闭区间 0..i
            (list[i], list[j]) = (list[j], list[i]);
        }
    }
}`

const godotWeightedBagOutput = `第 1 袋: Common, Epic, Rare, Common, Rare, Common
第 2 袋: Rare, Common, Common, Epic, Common, Rare
第 3 袋: Common, Rare, Epic, Common, Common, Rare

# 每袋恰好 3 Common + 2 Rare + 1 Epic（比例 3:2:1）
# 袋内顺序随机、不重复超出配额；固定 Seed 下结果可复现`

const checklist = `[ ] 洗牌用 Fisher-Yates，不用 OrderBy / 随机 comparator
[ ] System.Random: Next(i + 1)；Godot: RandiRange(0, i)
[ ] 洗牌前拷贝列表，不原地修改配置表 / 静态资源
[ ] 部分洗牌只做前 k 轮；k 越界有校验
[ ] Draw 只在抽牌堆空时才洗回，且只洗弃牌堆（不含手牌）
[ ] 抽牌堆顶部 = 数组末尾，抽牌 O(1)
[ ] Bag 空了才重装；抽出的元素不再放回
[ ] RNG 实例显式持有并传入 seed，不依赖全局随机状态
[ ] 用统计测试 / 边界案例（2 张牌）验证分布`

</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧬 LINQ 基础（Where / Select / OrderBy）</h1>
          <p class="text-sm text-slate-500 mt-1">
            声明式查询集合：方法语法与查询语法、过滤投影排序、元素查询、分页去重与 SelectMany，以及 EF Core 翻译入门
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段4 · 第5节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. LINQ 是什么 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          LINQ 是什么
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>LINQ（Language Integrated Query，语言集成查询）</strong>是 C# 3.0 引入的一套<strong>查询集合数据</strong>的语法与标准库。
          它的核心价值是：把「循环 + if + 临时 List」这种命令式代码，改写成
          <strong>Where（过滤）、Select（投影）、OrderBy（排序）……</strong> 这样可读、可组合的<strong>声明式代码</strong>。
          LINQ 的方法都定义在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Linq</code> 命名空间的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enumerable</code> 静态类中，
          以<strong>扩展方法</strong>形式挂在所有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 上——
          数组、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary</code> 的 Values、HashSet 都能直接用。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">传统 foreach 写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LINQ 写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">关注点</td>
                <td class="px-4 py-2 border border-slate-200">告诉电脑「怎么做」：建列表、循环、判断、添加</td>
                <td class="px-4 py-2 border border-slate-200">告诉电脑「要什么」：过滤条件、结果形状、排序规则</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">组合性</td>
                <td class="px-4 py-2 border border-slate-200">加一个条件就要插一段 if，改排序要改代码结构</td>
                <td class="px-4 py-2 border border-slate-200">链式追加 <code>.Where(...).OrderBy(...)</code>，像搭积木</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">执行时机</td>
                <td class="px-4 py-2 border border-slate-200">循环跑到哪执行到哪</td>
                <td class="px-4 py-2 border border-slate-200">定义查询时不执行，遍历结果时才执行（延迟执行）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">类型安全</td>
                <td class="px-4 py-2 border border-slate-200">依赖手动管理类型</td>
                <td class="px-4 py-2 border border-slate-200">编译器全程检查元素类型与 Lambda 签名</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeIntro" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputIntro" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">LINQ 查询的运行流程可以拆成四步，理解这个流程对后续「延迟执行」至关重要：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>准备数据源</strong>：任意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;Player&gt;</code>。</li>
          <li><strong>组合查询运算符</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderBy</code> 只是把 Lambda 记下来，返回一个包装过的可枚举对象，<strong>此时一个元素都没处理</strong>。</li>
          <li><strong>触发执行</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToList()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">First()</code> 等「消费」操作才会真正开始遍历。</li>
          <li><strong>逐元素流过管道</strong>：源序列的每个元素依次经过 Where 判断 → OrderBy 收集排序 → Select 投影 → 输出；数据是「按需」一个接一个流动的。</li>
        </ol>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把 LINQ 想成一条<strong>包裹分拣流水线</strong>：数据源是仓库里的包裹，<code>Where</code> 是「只留同城件」的筛网，
            <code>OrderBy</code> 是「按重量从大到小」的排序工位，<code>Select</code> 是「贴上收件人标签」的贴单机。
            你只描述每个工位要做什么（Lambda），不用写「搬起包裹、看一眼、放进箱子」的循环动作。
            而且流水线设好后，按下启动键（foreach / ToList）包裹才会真的开始流动。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            LINQ 就是 <code>Array.prototype.filter / map / sort / reduce</code> 的 C# 版，配合 <code>lodash</code> 的链式调用（<code>_.chain(list).filter().map().value()</code>）。
            最大区别在于<strong>执行时机</strong>：JS 数组方法<strong>立即</strong>返回新数组；而 LINQ 的 <code>Where().Select()</code> 返回的是「延迟查询」，不调用 <code>ToList()</code> 或 <code>foreach</code> 根本不会执行——
            有点像 JS 的 <code>function*</code> 生成器，只不过消费端由 LINQ 内部统一驱动。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库没有内置 LINQ，日常是写 <code>for _, v := range list { if cond { out = append(out, v) } }</code>；
            Go 1.21 的 <code>slices</code> / <code>maps</code> 包提供了 <code>slices.Contains</code>、<code>slices.SortFunc</code>、<code>maps.Keys</code> 等工具，
            也可以用泛型自己写 <code>Filter[T]</code> / <code>Map[T, R]</code>。区别是：Go 的循环更直观、零隐藏分配；C# 的 LINQ 表达力更强、链式组合更方便，
            但每个运算符都会创建委托与迭代器对象——**热路径**里要留意开销，必要时退回 <code>for</code> 循环或 <code>for</code> + 预分配。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            在 .NET 6+ 的项目模板里通常已经开启隐式全局 using，但如果你自己建控制台项目却发现找不到 <code>Where</code>，
            先检查文件顶部有没有 <code>using System.Linq;</code>。另外 <code>Where</code> 等都是扩展方法，使用前必须能解析到它所在的命名空间。
          </p>
        </aside>
      </section>

      <!-- 2. 方法语法 vs 查询语法 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          方法语法 vs 查询语法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          LINQ 有<strong>两种写法</strong>，表达的是同一套东西：<strong>查询语法</strong>（SQL 味的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">from ... where ... select</code>）
          和<strong>方法语法</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where(...).Select(...)</code> 链式调用）。
          查询语法只是 C# 编译器的语法糖——编译时会被翻译成对 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where / OrderBy / Select</code> 等方法的调用。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法语法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询语法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">形式</td>
                <td class="px-4 py-2 border border-slate-200">链式调用 + Lambda：<code>list.Where(x =&gt; x &gt; 0)</code></td>
                <td class="px-4 py-2 border border-slate-200">关键字：<code>from x in list where x &gt; 0 select x</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">能力覆盖</td>
                <td class="px-4 py-2 border border-slate-200">全部运算符都支持（Distinct、Take、First 等查询语法没有对应关键字）</td>
                <td class="px-4 py-2 border border-slate-200">只覆盖常用一部分；join / group / let / into 写起来更直观</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">可读性</td>
                <td class="px-4 py-2 border border-slate-200">接近函数式，Vue/React 开发者最熟悉</td>
                <td class="px-4 py-2 border border-slate-200">接近 SQL，复杂多表连接时层次更清楚</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">编译结果</td>
                <td class="px-4 py-2 border border-slate-200" colspan="2">完全等价，性能没有差别；两种语法还能在同一个表达式里混用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeSyntax" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSyntax" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          查询语法的关键字与方法语法的对应关系如下，记住这张表就能在两种写法之间自由切换：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">from x in source</code> → 声明范围变量 x，本身不对应方法，后续运算符都作用在 x 上。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">where</code> → <code>Where</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">select</code> → <code>Select</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">orderby x descending, y</code> → <code>OrderByDescending(x).ThenBy(y)</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">join ... on ... equals ...</code> → <code>Join</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">group ... by</code> → <code>GroupBy</code>（下一节详解）。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            日常写业务代码推荐<strong>以方法语法为主</strong>（和前端函数式习惯一致，所有运算符都能用）；
            遇到 <code>join</code>、<code>let</code>、<code>group ... into</code> 这种多步查询时，再局部换成查询语法。
            团队内部统一一种风格比争论哪种「更好」更重要。
          </p>
        </aside>
      </section>

      <!-- 3. Where 与 Select -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Where 过滤与 Select 投影
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Where</strong> 接收一个返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bool</code> 的委托
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;T, bool&gt;</code>，为 true 的元素保留；
          它还有一个带索引的重载 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where((item, index) =&gt; ...)</code>，可以按序号筛选。
          <strong>Select</strong> 接收 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;T, TResult&gt;</code>，把每个元素「变形」成另一种类型——
          可以是另一个类、一个字段、匿名对象，或者一个字符串。它不会改变源集合，而是生成一个新序列。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>过滤条件里尽量只放<strong>纯判断</strong>，不要在 Lambda 里改状态或做 IO——延迟执行下，Lambda 会被调用 0 次、1 次或 N 次，取决于你何时、如何消费结果。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>先 <code>Where</code> 后 <code>Select</code>：先缩小数据量、再投影，避免对即将被丢弃的元素做昂贵的转换。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>用匿名对象 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new { p.Name, p.Score }</code> 做投影是后端接口返回「DTO」的常见写法，数据库场景下还能减少查询列。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeBasicQuery" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBasicQuery" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例 1 把 <code>Where</code>、<code>OrderByDescending</code>、<code>Select</code> 串成了一条管道，并给出查询语法的等价写法；
          最后用多字段排序演示了 <code>ThenBy</code>。注意 <code>onlineTop</code> 是 <code>ToList()</code> 之后的<strong>列表快照</strong>，
          而 <code>querySyntax</code> 仍是延迟查询，<code>SequenceEqual</code> 在比较时才触发它执行。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code>Where</code> ≈ <code>arr.filter(p =&gt; p.online)</code>，<code>Select</code> ≈ <code>arr.map(p =&gt; p.name)</code>。
            不同点：JS 的 <code>filter/map</code> 每一步都会生成新数组、立即跑完；LINQ 是把多个步骤<strong>合并在一次遍历里</strong>，
            并且要等到 <code>ToList()</code> / <code>foreach</code> 才启动。所以 C# 里 <code>Where().Select().ToList()</code> 只遍历源集合一次。
          </p>
        </aside>
      </section>

      <!-- 4. OrderBy 系列 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          OrderBy / OrderByDescending / ThenBy
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          LINQ 的排序运算符一共四个：<strong>OrderBy</strong> 升序、<strong>OrderByDescending</strong> 降序，以及用于多级排序的
          <strong>ThenBy</strong> / <strong>ThenByDescending</strong>。关键事实：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>返回新序列，不修改原集合</strong>。想原地排序 <code>List&lt;T&gt;</code> 要用 <code>list.Sort()</code>；LINQ 排序是「另起一份排好序的结果」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>稳定排序</strong>：键值相等的元素保持原有相对顺序。所以多级排序可以「先主键、后次键」地用 <code>ThenBy</code> 串起来。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>执行时机特殊</strong>：与 Where 这种流式运算符不同，OrderBy 必须看完全部元素才能排出第一项，所以消费时会把整个源序列缓冲进内存再排序。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>默认比较器取决于元素类型与当前区域文化（字符串尤其明显）；需要稳定、跨机器一致的结果时显式传 <code>StringComparer.Ordinal</code> 或 <code>StringComparer.OrdinalIgnoreCase</code>。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeSort" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSort" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            别把 LINQ 排序当原地操作：<code>players.OrderBy(p =&gt; p.Score);</code> 单独写成一句不会改变 <code>players</code>，
            必须把返回值赋给变量或直接接 <code>ToList()</code>。反过来，<code>OrderBy</code> 不会改动源集合，所以在 UI 层复用同一个列表时很安全。
            另外，对已经排好序的序列再调一次 <code>OrderBy</code> 会<strong>覆盖</strong>之前的排序（不是追加），多级排序请始终用 <code>ThenBy</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            降序取前 N 个的最常见组合是 <code>.OrderByDescending(x =&gt; x.Score).Take(N)</code>。
            在 LINQ to Objects 里它仍是完整排序 O(n log n)；如果只是取最大值，用 <code>.Max(x =&gt; x.Score)</code> 或 <code>.MaxBy(x =&gt; x.Score)</code> 是 O(n)，更省事。
            不过 EF Core 会把 <code>OrderByDescending(...).FirstOrDefault()</code> 翻译成 <code>ORDER BY ... LIMIT 1</code>，数据库侧配合索引同样很快。
          </p>
        </aside>
      </section>

      <!-- 5. 元素查询与判定 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          元素查询与判定：First / Single / Any / All / Count
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          过滤类运算符返回的是「序列」，而<strong>元素类</strong>运算符只返回单个值，或直接回答一个是非问题。
          它们是「触发执行」的终端操作，也是后端业务代码里出现频率最高的一批方法：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">找不到 / 匹配多个时的行为</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>First(pred)</code></td>
                <td class="px-4 py-2 border border-slate-200">元素</td>
                <td class="px-4 py-2 border border-slate-200">找不到抛 <strong>InvalidOperationException</strong></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>FirstOrDefault(pred)</code></td>
                <td class="px-4 py-2 border border-slate-200">元素 / 默认值</td>
                <td class="px-4 py-2 border border-slate-200">找不到返回 <code>default(T)</code>（引用类型 null，数值类型 0）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Single(pred)</code></td>
                <td class="px-4 py-2 border border-slate-200">元素</td>
                <td class="px-4 py-2 border border-slate-200">0 个或 2 个以上都抛异常；强调「必须恰好一个」</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>SingleOrDefault(pred)</code></td>
                <td class="px-4 py-2 border border-slate-200">元素 / 默认值</td>
                <td class="px-4 py-2 border border-slate-200">0 个返回默认值；2 个以上仍抛异常</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Any(pred)</code> / <code>All(pred)</code></td>
                <td class="px-4 py-2 border border-slate-200">bool</td>
                <td class="px-4 py-2 border border-slate-200">Any 存在即 true；All 空集合返回 true（真空为真）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Count(pred)</code> / <code>LongCount</code></td>
                <td class="px-4 py-2 border border-slate-200">int / long</td>
                <td class="px-4 py-2 border border-slate-200">没有匹配返回 0；超大集合用 LongCount</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Contains(value)</code></td>
                <td class="px-4 py-2 border border-slate-200">bool</td>
                <td class="px-4 py-2 border border-slate-200">按默认相等比较器判断是否存在；找到即提前结束</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeElement" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputElement" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>First / Single 怎么选？</strong> 想表达「取第一条（即使有多条也合法）」用 <code>First</code>，比如按时间倒序取最新一条日志；
          想表达「按主键查找，理论上必须唯一」用 <code>Single</code>，如果数据里意外出现两条，异常会帮你立刻暴露数据完整性问题——
          这是把业务约束写进代码的好方式。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            对空结果调用 <code>First()</code> 或 <code>Single()</code> 会直接抛 <code>InvalidOperationException</code>——后端接口里如果用户传了一个不存在的 id，
            用 <code>First</code> 就是 500 事故。正确姿势：<code>FirstOrDefault</code> 后判空（引用类型判断 <code>is null</code>，或 C# 11+ 的模式匹配）。
            另外，<strong>值类型的 <code>FirstOrDefault</code> 返回 0 而不是 null</strong>，你无法区分「真的没有」和「找到了值 0」；
            这种场景改用 <code>int?</code> 元素或在查之前用 <code>Any()</code> 确认。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            判断「有没有」请用 <code>Any()</code>，不要写 <code>Count() &gt; 0</code> 或 <code>Count() != 0</code>：
            <code>Any</code> 找到一个匹配就立刻停止，而 <code>Count</code> 必须遍历完整个序列。
            同理，<code>Where(...).Any()</code> 可以简化成 <code>Any(predicate)</code>，少创建一个迭代器。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里的「元素查询」通常写成手写小循环加哨兵值：
            <code>var hit *User; for _, u := range users { if u.ID == id { hit = &amp;u; break } }</code>，
            然后 <code>if hit == nil { return 404 }</code>；判断存在则用 <code>slices.ContainsFunc(users, func(u User) bool { return ... })</code>。
            C# 的 <code>FirstOrDefault</code> + <code>is null</code> 正好是「哨兵 + 判空」的语法糖，<code>Any</code> 对应 <code>slices.ContainsFunc</code> 的短路语义。
          </p>
        </aside>
      </section>

      <!-- 6. 分页、去重、SelectMany -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          分页、去重与 SelectMany
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这一组运算符负责「切分、压缩、展开」序列，是后端列表接口的常客：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Skip(n) / Take(n)</strong>：跳过前 n 个 / 取前 n 个，组合起来就是分页：
            <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Skip((page - 1) * pageSize).Take(pageSize)</code>。
            注意 page 从 1 开始；<code>Take(0)</code> 返回空序列，<code>Skip</code> 超过长度也返回空序列，都不会抛异常。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>TakeLast / SkipLast</strong>（.NET Core 2.0+）：从尾部取/跳过，适合「最新 N 条」这种数据本身按时间有序的场景。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Distinct()</strong>：按默认相等性去重，返回保持首次出现顺序的序列；<code>DistinctBy(x =&gt; x.Key)</code>（.NET 6+）按指定属性去重。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Reverse()</strong>：反转序列（必须缓冲全部元素后才能吐出第一个）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Concat(other)</strong>：拼接两条序列（保留重复）；<strong>SelectMany</strong>：把「每个元素都带一个子集合」的结构展平成一条序列，还可以额外接收元素与其子项做投影。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeOrdersBasic" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOrdersBasic" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            <code>SelectMany</code> 就像把好几个快递柜里的包裹<strong>全部倒到同一条传送带</strong>上：
            原本你拿到的是「柜子列表」，每个柜子里有一堆包裹；展平后你拿到的是「包裹列表」，还可以顺带在每件包裹上贴一个「来自几号柜」的标签
            （对应 <code>SelectMany(g =&gt; g.Members, (g, member) =&gt; ...)</code> 的重载）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            分页时别忘了先<strong>排序</strong>再 <code>Skip/Take</code>。没有 <code>OrderBy</code> 的 <code>Skip/Take</code> 依赖数据源的原始顺序，
            数据库和内存集合的返回顺序都不保证稳定，翻页时会出现「同一行在两页出现」或「漏行」。
            另外 <code>Skip((page - 1) * pageSize)</code> 在 <code>page</code> 未校验为 &gt;= 1 时容易变成负数——<code>Skip</code> 负数是允许的（等价于不跳过），
            但说明入参校验漏了，分页参数一定要在入口处 clamp。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            对一个查询既要 <code>Count()</code> 又要分页结果时，先 <code>Where</code> 过滤，再对<strong>同一个过滤后的查询</strong>分别做
            <code>Count()</code> 和 <code>OrderBy().Skip().Take().ToList()</code>——不要把 <code>Skip/Take</code> 的结果拿去 Count（那样总数是页大小而不是总条数）。
            同时把投影 <code>Select</code> 放在分页之后，只为当前页做类型转换。
          </p>
        </aside>
      </section>

      <!-- 7. LINQ to Objects vs EF Core -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          LINQ to Objects vs EF Core 翻译简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一套 LINQ 写法，在不同数据源上落地方式完全不同。区别的关键在于<strong>接收的是委托还是表达式树</strong>：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LINQ to Objects（内存）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LINQ to Entities（EF Core）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">数据源类型</td>
                <td class="px-4 py-2 border border-slate-200"><code>IEnumerable&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>IQueryable&lt;T&gt;</code>（来自 <code>DbSet&lt;T&gt;</code>）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Lambda 参数</td>
                <td class="px-4 py-2 border border-slate-200"><code>Func&lt;T, bool&gt;</code> 委托，编译成 IL 直接在内存执行</td>
                <td class="px-4 py-2 border border-slate-200"><code>Expression&lt;Func&lt;T, bool&gt;&gt;</code> 表达式树，被解析成 SQL</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">在哪里计算</td>
                <td class="px-4 py-2 border border-slate-200">C# 进程内，每条记录都要从数据库取回来</td>
                <td class="px-4 py-2 border border-slate-200">数据库服务器，只把最终结果传回来</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">不支持的写法</td>
                <td class="px-4 py-2 border border-slate-200">基本没有限制</td>
                <td class="px-4 py-2 border border-slate-200">无法翻译时抛异常或退化为客户端求值（性能陷阱）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeExpression" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExpression" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上面的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Expression&lt;Func&lt;Product, bool&gt;&gt;</code>
          打印出来就是一棵语法树。EF Core 拿到这棵树后，把 <code>p.Stock &gt; 0</code> 翻译成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WHERE stock &gt; 0</code>，
          <code>p.Category == "外设"</code> 翻译成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">category = '外设'</code>，拼成完整 SQL 发给数据库。
          这也是为什么 EF Core 里不能随意写自定义方法（如 <code>p.Name.MyHelper()</code>）：SQL 里没有这个函数，表达式树翻译不过去。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            就像在 Node 里用 Drizzle / Prisma / TypeORM：<code>db.select().from(orders).where(eq(orders.status, 'PAID')).orderBy(desc(orders.createdAt)).limit(10)</code>
            会被 ORM 翻译成 SQL 交给数据库执行；而如果你先 <code>const all = await db.select().from(orders)</code> 再 <code>all.filter(...)</code>，
            就变成了「把全表拉回 Node 内存再过滤」——EF Core 里 <code>.AsEnumerable()</code> / <code>.ToList()</code> 提前调用，
            正是这个错误（相当于把 <code>IQueryable</code> 降级成 <code>IEnumerable</code>，后面的 Where 全在内存跑）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            写 EF Core 查询时，<strong>过滤、排序、分页要尽量在 <code>IQueryable</code> 上完成</strong>，
            只在最后一步 <code>ToList()</code> / <code>FirstOrDefaultAsync()</code> 才真正发 SQL。
            一旦中途调了 <code>AsEnumerable()</code>、<code>ToList()</code> 或用了无法翻译的方法，类型就从 <code>IQueryable</code> 变成了 <code>IEnumerable</code>，
            后续所有运算符都在客户端执行——数据量大时可能把整张表拉进内存，直接拖垮服务。
            排查技巧：打开 EF Core 日志查看实际生成的 SQL，确认 <code>WHERE</code> / <code>LIMIT</code> 确实出现在数据库端。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 后端通常直接用 <code>database/sql</code> + 手写 SQL（<code>WHERE status = $1 ORDER BY created_at DESC LIMIT $2 OFFSET $3</code>）或 sqlc / GORM。
            这相当于「手动写出了 EF Core 要帮你翻译的 SQL」：优点是 SQL 完全透明、性能可控；缺点是样板代码多、改字段要同步改扫描逻辑。
            C# 的 EF Core 用表达式树省掉了拼 SQL 和 Scan 的活，代价就是必须理解「哪些能翻译」，否则容易悄悄退化成内存过滤。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            本页只需要建立「LINQ to Objects 用委托、EF Core 用表达式树」的直觉。表达式树的内部结构、延迟执行的完整机制会在下一节
            「延迟执行与表达式树」中展开。另外记住两个 EF Core 常用优化：查询只读数据时加 <code>AsNoTracking()</code>，以及用 <code>Select</code> 投影只取需要的列。
          </p>
        </aside>
      </section>

      <!-- 8. 延迟执行与常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          延迟执行与多次枚举
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          LINQ 最容易踩的坑来自<strong>延迟执行</strong>：<code>Where</code> / <code>Select</code> / <code>OrderBy</code> 这类返回 <code>IEnumerable&lt;T&gt;</code> 的运算符
          只是「把做法记下来」，并没有真正遍历。这意味着：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>定义查询之后、消费之前，如果<strong>源集合变了</strong>，查询结果也会跟着变（因为它还没算）。</li>
          <li>同一个延迟查询每被枚举一次，<strong>就完整重新执行一次</strong>：Lambda 再次被调用、OrderBy 再次排序、数据库再次查询。</li>
          <li>只有终端操作（<code>ToList</code>、<code>ToArray</code>、<code>Count</code>、<code>Any</code>、<code>First</code>、<code>foreach</code>、<code>string.Join</code>）会触发执行。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeDeferred" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputDeferred" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例中的 <code>inStock</code> 在定义之后、第一次枚举之前，我们往 <code>products</code> 里加了一条「鼠标垫」——
          由于查询还没执行，<code>Count()</code> 的结果包含了新数据。每次 <code>Select</code> / <code>string.Join</code> 都会让它重新过滤一遍；
          而 <code>snapshot = ...ToList()</code> 把结果固化成快照，后续再怎么枚举都不会重新计算。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <strong>多次枚举</strong>是后端接口的性能杀手。常见反例：<code>if (query.Any()) { var list = query.ToList(); }</code>——
            <code>query</code> 被完整跑了两遍（在 EF Core 里就是两次数据库查询）。修复方式：只消费一次做好判断，或先 <code>ToList()</code> 再基于内存列表判断。
            另一个反例是在循环里写 <code>for (...) { total += query.Sum(...); }</code>，每次循环都重算整个查询。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <strong>闭包捕获循环变量</strong>：<code>for (int i = 0; i &lt; 3; i++) actions.Add(() =&gt; i);</code> 中所有 Lambda 捕获的是<strong>同一个</strong>变量 <code>i</code>，
            执行时 i 已经变成 3，所以输出 <code>3, 3, 3</code>。而 <code>foreach</code> 从 C# 5 起每次迭代都会创建新的迭代变量，输出 <code>0, 1, 2</code>。
            更稳妥的写法是在循环体内 <code>int captured = i;</code> 再捕获 <code>captured</code>，或者用 LINQ 的索引重载 <code>Select((item, index) =&gt; ...)</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            <ul class="mt-2 space-y-1 list-disc list-inside">
              <li>查询只消费一次：直接 <code>foreach</code> 或 <code>ToList()</code>；需要多次使用或要防止源数据变化影响结果时，先 <code>ToList()</code> 物化一次。</li>
              <li>Lambda 尽量保持<strong>无副作用、轻量</strong>：不要在 <code>Where</code> 里做数据库查询、写日志或修改外部变量。</li>
              <li>热点路径（每秒数万次调用）如果只是简单过滤，手写 <code>for</code> + 预分配 <code>List&lt;T&gt;</code> 往往更快；LINQ 的优势在可读性与组合能力，不要盲目优化也不要滥用。</li>
              <li>先 <code>Where</code> 缩小集合，再 <code>Select</code> 投影；避免先投影成复杂对象再过滤。</li>
            </ul>
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>string.Join</code>、<code>Sum</code>、<code>Min</code>、<code>Max</code>、<code>Average</code>、<code>Contains</code> 也都是终端操作，会触发查询执行。
            <code>Count()</code> 在实现了 <code>ICollection&lt;T&gt;</code> 的源（如 <code>List&lt;T&gt;</code>、数组）上是 O(1) 直接读 <code>Count</code> 属性，不遍历；
            但在延迟查询（<code>Where</code> 之后）上仍然会完整遍历。
          </p>
        </aside>
      </section>

      <!-- 9. 实战：订单列表接口 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：订单列表接口（筛选 + 排序 + 分页）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把这一页学到的内容组合起来，写一个最典型的后端列表查询：接收可选参数 <code>status</code>、<code>keyword</code>、<code>page</code>、<code>pageSize</code>，
          返回「总数 + 当前页数据」。这是任何管理后台 90% 的列表页后端都要做的事：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeOrderList" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOrderList" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程拆解：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>从 <code>orders</code> 出发得到 <code>IEnumerable&lt;Order&gt;</code>，<strong>此时没有执行任何元素遍历</strong>。</li>
          <li>如果传了 <code>status</code>，追加一个 <code>Where</code>；如果传了 <code>keyword</code>，再追加一个 <code>Where</code>——多个条件天然是 AND 关系，而且可以按需拼接。</li>
          <li><code>query.Count()</code> 触发第一次执行，得到过滤后的总数 4（这次的遍历不会受后面 <code>Skip/Take</code> 影响，因为 <code>Skip/Take</code> 返回了新序列，没有修改 <code>query</code>）。</li>
          <li><code>OrderByDescending(...).Skip(...).Take(...).Select(...).ToList()</code> 触发第二次执行，只取当前页 2 条并投影成匿名对象。</li>
        </ol>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 后端里，同样的逻辑通常长这样：处理器解析 query 参数 → 拼 SQL 条件切片（<code>args = append(args, status); where += " AND status = $1"</code>）→
            执行 <code>SELECT COUNT(*) ...</code> 拿总数 → 执行 <code>SELECT ... ORDER BY created_at DESC LIMIT $n OFFSET $m</code> 拿当前页，再扫描进 DTO 切片。
            C# 的 LINQ 版本把这些步骤表达成「在同一个查询对象上连续追加运算符」，可读性更强；
            但在真实 EF Core 项目里，<strong>分页前必须保持 <code>IQueryable</code></strong>，才能像 Go 手写 SQL 一样让 LIMIT/OFFSET 真正在数据库执行。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            列表接口的固定套路：<strong>参数校验（page &gt;= 1、pageSize 上限）→ 基础查询 → 条件过滤 → Count → 稳定排序 → Skip/Take → Select 投影 → ToList → 返回 DTO</strong>。
            其中有三点最容易漏：① 排序必须带唯一兜底字段（比如追加 <code>.ThenByDescending(o =&gt; o.Id)</code>，避免时间相同的记录翻页抖动）；
            ② <code>pageSize</code> 要设上限（例如 100），防止恶意请求拖垮服务；
            ③ 返回给前端的是投影后的 DTO，不要直接把实体原样扔出去。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端做「搜索 + 排序 + 分页」时往往用 <code>useMemo</code> 在内存里 <code>filter().sort().slice()</code>；
            C# 后端的这段代码就是它的服务端版本，而且多了一步「总数」的计算。
            小数据量可以直接在内存里跑；数据量大了（十万级订单），就必须像第 7 节说的那样把整个查询保持为 <code>IQueryable</code>，让数据库完成过滤、排序和分页。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误清单 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误清单与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最后把这一页最容易踩的坑集中列出来，写代码时对照排查：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list.OrderBy(x =&gt; x.Score);</code></td>
                <td class="px-4 py-2 border border-slate-200">返回值被丢弃，原集合没变</td>
                <td class="px-4 py-2 border border-slate-200"><code>var sorted = list.OrderBy(...).ToList();</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list.Where(x =&gt; x.Id == id).First()</code></td>
                <td class="px-4 py-2 border border-slate-200">空结果抛异常；多一层迭代器</td>
                <td class="px-4 py-2 border border-slate-200"><code>list.FirstOrDefault(x =&gt; x.Id == id)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>query.Where(...).Count() &gt; 0</code></td>
                <td class="px-4 py-2 border border-slate-200">遍历全部元素，慢</td>
                <td class="px-4 py-2 border border-slate-200"><code>query.Any(...)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>var q = db.Orders.Where(...); q.ToList().Count(); q.Any()</code></td>
                <td class="px-4 py-2 border border-slate-200">多次枚举，重复查库</td>
                <td class="px-4 py-2 border border-slate-200">先物化一次 <code>var list = q.ToList();</code> 再复用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>db.Orders.ToList().Where(o =&gt; o.Status == "PAID")</code></td>
                <td class="px-4 py-2 border border-slate-200">全表拉进内存再过滤</td>
                <td class="px-4 py-2 border border-slate-200"><code>db.Orders.Where(o =&gt; o.Status == "PAID").ToList()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>query.OrderBy(...).OrderBy(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">第二次排序覆盖第一次</td>
                <td class="px-4 py-2 border border-slate-200"><code>OrderBy(...).ThenBy(...)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ints.Where(...).Single()</code>（可能多条）</td>
                <td class="px-4 py-2 border border-slate-200">匹配多个时抛异常</td>
                <td class="px-4 py-2 border border-slate-200">确认唯一用 <code>Single</code>，否则用 <code>First</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <code>Where</code> 里写复杂计算（比如每次调用都做字符串正则匹配、反射或数据库查询）在延迟执行下会被放大：
            查询被枚举几次，计算就重复几次；在 EF Core 里还可能因为无法翻译而报错或退化为客户端求值。
            把重计算提前算好放到字段上，或者投影后只保留需要的字段，是更稳的做法。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            给团队代码定几条 LINQ 约定：① 集合为空时用 <code>FirstOrDefault</code> / <code>Any</code>，不要裸用 <code>First</code> / <code>Single</code>；
            ② 需要复用结果就 <code>ToList()</code> 物化；③ 涉及数据库的查询全程保持 <code>IQueryable</code>，最后一步再执行；
            ④ 排序链必须显式写 <code>ThenBy</code> 与唯一兜底键；⑤ 分页前先 Count 后 Skip/Take，且两者基于同一个过滤后的查询。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            想直观看到「延迟执行」发生了什么，可以在 Lambda 里加 <code>Console.WriteLine</code> 打印日志，或者在 EF Core 里打开
            <code>LogTo(Console.WriteLine)</code> 观察 SQL 发出的时机。看到 Lambda 被调用 0 次还是 N 次，延迟执行就不再抽象了。
          </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          本页是 LINQ 的入门与骨架，把下面这张速查表记住，日常集合处理已经够用：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>是什么</strong>：<code>System.Linq</code> 下挂在 <code>IEnumerable&lt;T&gt;</code> 上的扩展方法，用声明式链式调用描述「过滤、投影、排序」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>两种语法</strong>：方法语法（Where/Select/OrderBy，能力最全）与查询语法（from/where/orderby/select，编译后等价，复杂查询更直观）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>核心运算符</strong>：<code>Where</code> 过滤、<code>Select</code> 投影、<code>OrderBy/OrderByDescending/ThenBy</code> 排序（稳定、返回新序列）、<code>Skip/Take</code> 分页、<code>Distinct/Reverse/SelectMany</code> 变形。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>终端操作</strong>：<code>First/FirstOrDefault/Single/Any/All/Count/Contains</code> 会触发执行；<code>First</code>/<code>Single</code> 在空或重复时抛异常，业务代码优先带 <code>OrDefault</code> 或 <code>Any</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>执行模型</strong>：返回 <code>IEnumerable&lt;T&gt;</code> 的运算符是延迟的，每次枚举都重新执行；需要复用先 <code>ToList()</code> 物化。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>数据库翻译</strong>：LINQ to Objects 执行委托；EF Core 把 <code>Expression&lt;Func&lt;...&gt;&gt;</code> 表达式树翻译成 SQL，务必保持 <code>IQueryable</code> 到最后一刻。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SQL 近似</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">筛选</td>
                <td class="px-4 py-2 border border-slate-200"><code>Where</code></td>
                <td class="px-4 py-2 border border-slate-200">WHERE</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">投影</td>
                <td class="px-4 py-2 border border-slate-200"><code>Select</code> / <code>SelectMany</code></td>
                <td class="px-4 py-2 border border-slate-200">SELECT</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">排序</td>
                <td class="px-4 py-2 border border-slate-200"><code>OrderBy</code> / <code>ThenBy</code></td>
                <td class="px-4 py-2 border border-slate-200">ORDER BY</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">分页</td>
                <td class="px-4 py-2 border border-slate-200"><code>Skip</code> / <code>Take</code></td>
                <td class="px-4 py-2 border border-slate-200">LIMIT / OFFSET</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">去重</td>
                <td class="px-4 py-2 border border-slate-200"><code>Distinct</code> / <code>DistinctBy</code></td>
                <td class="px-4 py-2 border border-slate-200">DISTINCT</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          下一节会在这套「过滤 + 投影 + 排序」的基础上继续深入：分组（GroupBy / ToLookup）、连接（Join / GroupJoin）、聚合（Aggregate / Sum / Average）
          以及集合运算（Union / Intersect / Except），把 LINQ 拼成完整的数据分析工具箱。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between items-center text-sm">
      <Link :route="'csharp-4-4-ienumerable'" text="← 上一节：IEnumerable 与 yield" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-6-linq-advanced'" text="下一节：LINQ 分组、连接与聚合 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "LINQ 是什么" },
  { id: "sec-2", name: "方法语法 vs 查询语法" },
  { id: "sec-3", name: "Where 过滤与 Select 投影" },
  { id: "sec-4", name: "OrderBy 系列排序" },
  { id: "sec-5", name: "元素查询与判定" },
  { id: "sec-6", name: "分页、去重与 SelectMany" },
  { id: "sec-7", name: "LINQ to Objects vs EF Core" },
  { id: "sec-8", name: "延迟执行与多次枚举" },
  { id: "sec-9", name: "实战：订单列表接口" },
  { id: "sec-10", name: "常见错误清单" },
  { id: "sec-11", name: "小结" },
]

const codeIntro = `using System;
using System.Collections.Generic;
using System.Linq;

var scores = new List<int> { 59, 82, 95, 47, 88 };

// 传统命令式写法：告诉电脑「怎么做」
var passed = new List<int>();
foreach (var s in scores)
{
    if (s >= 60)
        passed.Add(s);
}
passed.Sort();
passed.Reverse();
Console.WriteLine($"命令式: {string.Join(", ", passed)}");

// LINQ 声明式写法：告诉电脑「要什么」
var linqPassed = scores
    .Where(s => s >= 60)
    .OrderByDescending(s => s)
    .ToList();
Console.WriteLine($"声明式: {string.Join(", ", linqPassed)}");`

const outputIntro = `命令式: 95, 88, 82
声明式: 95, 88, 82`

const codeSyntax = `using System;
using System.Collections.Generic;
using System.Linq;

var nums = new List<int> { 3, 8, 1, 9, 4, 7 };

// 方法语法（Method Syntax）
var method = nums
    .Where(n => n > 3)
    .OrderBy(n => n)
    .Select(n => n * 10);

// 查询语法（Query Syntax）—— 编译器翻译后与方法语法等价
var query =
    from n in nums
    where n > 3
    orderby n
    select n * 10;

Console.WriteLine($"方法语法: {string.Join(", ", method)}");
Console.WriteLine($"查询语法: {string.Join(", ", query)}");
Console.WriteLine($"结果一致: {method.SequenceEqual(query)}");`

const outputSyntax = `方法语法: 40, 70, 80, 90
查询语法: 40, 70, 80, 90
结果一致: True`

const codeBasicQuery = `using System;
using System.Collections.Generic;
using System.Linq;

var players = new List<Player>
{
    new("亚瑟", "战士", 12, 8600, true),
    new("后羿", "射手", 15, 12400, true),
    new("安琪拉", "法师", 11, 7300, false),
    new("澜", "刺客", 14, 11200, true),
    new("瑶", "辅助", 10, 5400, true),
    new("吕布", "战士", 13, 9800, false),
};

// 1) Where + OrderByDescending + Select 链式调用
var onlineTop = players
    .Where(p => p.Online)
    .OrderByDescending(p => p.Score)
    .Select(p => $"{p.Name}（{p.Role}）{p.Score} 分")
    .ToList();

Console.WriteLine("== 在线玩家高分榜 ==");
foreach (var line in onlineTop)
    Console.WriteLine(line);

// 2) 查询语法：等价写法
var querySyntax =
    from p in players
    where p.Online
    orderby p.Score descending
    select $"{p.Name}（{p.Role}）{p.Score} 分";

Console.WriteLine($"两种写法结果一致：{querySyntax.SequenceEqual(onlineTop)}");

// 3) 多字段排序：等级降序，等级相同再按分数升序
var sorted = players
    .OrderByDescending(p => p.Level)
    .ThenBy(p => p.Score)
    .Select(p => $"Lv.{p.Level} {p.Name} {p.Score}");

Console.WriteLine("== 等级优先排序 ==");
foreach (var line in sorted)
    Console.WriteLine(line);

record Player(string Name, string Role, int Level, int Score, bool Online);`

const outputBasicQuery = `== 在线玩家高分榜 ==
后羿（射手）12400 分
澜（刺客）11200 分
亚瑟（战士）8600 分
瑶（辅助）5400 分
两种写法结果一致：True
== 等级优先排序 ==
Lv.15 后羿 12400
Lv.14 澜 11200
Lv.13 吕布 9800
Lv.12 亚瑟 8600
Lv.11 安琪拉 7300
Lv.10 瑶 5400`

const codeSort = `using System;
using System.Collections.Generic;
using System.Linq;

var words = new[] { "banana", "apple", "blueberry", "avocado", "cherry" };

// OrderBy 是稳定排序：首字母相同的元素保持原来的相对顺序
var byFirstLetter = words.OrderBy(w => w[0]);
Console.WriteLine($"按首字母: {string.Join(", ", byFirstLetter)}");

var mixed = new List<string> { "b", "A", "c", "a", "B" };

// 不传比较器时字符串排序受当前区域文化影响；
// StringComparer.Ordinal 按 Unicode 码点排序，结果在任何机器上都一致
var ordinal = mixed.OrderBy(s => s, StringComparer.Ordinal);
Console.WriteLine($"Ordinal: {string.Join(", ", ordinal)}");

// OrderByDescending + ThenBy：先按长度降序，同长度按字母升序
var sorted = words
    .OrderByDescending(w => w.Length)
    .ThenBy(w => w, StringComparer.Ordinal);
Console.WriteLine($"长度优先: {string.Join(", ", sorted)}");

// 原集合没有被修改
Console.WriteLine($"原集合顺序不变: {string.Join(", ", words)}");`

const outputSort = `按首字母: apple, avocado, banana, blueberry, cherry
Ordinal: A, B, a, b, c
长度优先: blueberry, avocado, banana, cherry, apple
原集合顺序不变: banana, apple, blueberry, avocado, cherry`

const codeElement = `using System;
using System.Linq;

var nums = new[] { 3, 7, 12, 18, 25 };

Console.WriteLine($"First(>10): {nums.First(n => n > 10)}");
Console.WriteLine($"FirstOrDefault(>100): {nums.FirstOrDefault(n => n > 100)}");
Console.WriteLine($"Last(>10): {nums.Last(n => n > 10)}");
Console.WriteLine($"Any(==18): {nums.Any(n => n == 18)}");
Console.WriteLine($"All(>0): {nums.All(n => n > 0)}");
Console.WriteLine($"Count(偶数): {nums.Count(n => n % 2 == 0)}");
Console.WriteLine($"Contains(18): {nums.Contains(18)}");

try
{
    // 匹配到 12、18、25 三个，Single 要求恰好一个，因此抛异常
    Console.WriteLine(nums.Single(n => n > 10));
}
catch (InvalidOperationException)
{
    Console.WriteLine("Single 匹配多个 → InvalidOperationException");
}

// 找不到时返回 int 的默认值 0（不会抛异常）
Console.WriteLine($"SingleOrDefault(>100): {nums.SingleOrDefault(n => n > 100)}");`

const outputElement = `First(>10): 12
FirstOrDefault(>100): 0
Last(>10): 25
Any(==18): True
All(>0): True
Count(偶数): 2
Contains(18): True
Single 匹配多个 → InvalidOperationException
SingleOrDefault(>100): 0`

const codeOrdersBasic = `using System;
using System.Collections.Generic;
using System.Linq;

var orders = new List<Order>
{
    new(1, "Alice", "书", 45m),
    new(2, "Bob", "游戏", 199m),
    new(3, "Alice", "游戏", 99m),
    new(4, "Carol", "书", 30m),
    new(5, "Bob", "电子", 599m),
    new(6, "Alice", "书", 60m),
};

// 元素查询与判定
var firstBig = orders.First(o => o.Amount > 100);
Console.WriteLine($"First(>100): #{firstBig.Id} {firstBig.User} {firstBig.Amount}");

var vip = orders.FirstOrDefault(o => o.Amount > 1000);
Console.WriteLine($"FirstOrDefault(>1000): {(vip is null ? "null" : $"#{vip.Id}")}");

var single = orders.Single(o => o.Id == 3);
Console.WriteLine($"Single(Id=3): {single.User} {single.Amount}");

Console.WriteLine($"Any(Bob): {orders.Any(o => o.User == "Bob")}");
Console.WriteLine($"All(>0): {orders.All(o => o.Amount > 0)}");
Console.WriteLine($"Count(游戏): {orders.Count(o => o.Category == "游戏")}");

// 分页：第 2 页，每页 2 条（先排序再 Skip/Take）
int pageSize = 2, page = 2;
var pageItems = orders
    .OrderBy(o => o.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .Select(o => $"#{o.Id} {o.Category} {o.Amount}");

Console.WriteLine($"第 {page} 页: {string.Join(" | ", pageItems)}");

// Distinct / Reverse
var users = orders.Select(o => o.User).Distinct();
Console.WriteLine($"去重用户: {string.Join(", ", users)}");

var lastTwoIds = orders.Select(o => o.Id).Reverse().Take(2);
Console.WriteLine($"倒序前 2 个 Id: {string.Join(", ", lastTwoIds)}");

// SelectMany：把多个公会的成员展平成一条序列
var guilds = new[]
{
    new { Name = "星辰", Members = new[] { "亚瑟", "瑶" } },
    new { Name = "烈焰", Members = new[] { "后羿", "澜", "吕布" } },
};

var allMembers = guilds
    .SelectMany(g => g.Members, (g, member) => $"{g.Name}/{member}");

Console.WriteLine($"全部成员: {string.Join(", ", allMembers)}");
Console.WriteLine($"成员总数: {guilds.Sum(g => g.Members.Length)}");

record Order(int Id, string User, string Category, decimal Amount);`

const outputOrdersBasic = `First(>100): #2 Bob 199
FirstOrDefault(>1000): null
Single(Id=3): Alice 99
Any(Bob): True
All(>0): True
Count(游戏): 2
第 2 页: #3 游戏 99 | #4 书 30
去重用户: Alice, Bob, Carol
倒序前 2 个 Id: 6, 5
全部成员: 星辰/亚瑟, 星辰/瑶, 烈焰/后羿, 烈焰/澜, 烈焰/吕布
成员总数: 5`

const codeExpression = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;

var products = new List<Product>
{
    new("机械键盘", "外设", 459m, 12),
    new("电竞鼠标", "外设", 199m, 0),
    new("核显笔记本", "电脑", 5299m, 3),
};

// LINQ to Objects：接收 Func<T, bool>，在内存里直接执行
var cheapInStock = products
    .Where(p => p.Price < 1000m && p.Stock > 0)
    .Select(p => p.Name)
    .ToList();
Console.WriteLine($"内存筛选: {string.Join(", ", cheapInStock)}");

// EF Core 风格：接收 Expression<Func<T, bool>>，Lambda 先被装进表达式树
Expression<Func<Product, bool>> filter = p => p.Stock > 0 && p.Category == "外设";
Console.WriteLine($"表达式树: {filter}");
Console.WriteLine($"根节点类型: {filter.Body.NodeType}");

record Product(string Name, string Category, decimal Price, int Stock);`

const outputExpression = `内存筛选: 机械键盘
表达式树: p => ((p.Stock > 0) AndAlso (p.Category == "外设"))
根节点类型: AndAlso`

const codeDeferred = `using System;
using System.Collections.Generic;
using System.Linq;

var products = new List<Product>
{
    new("A-01", "机械键盘", "外设", 459m, 12),
    new("A-02", "电竞鼠标", "外设", 199m, 0),
    new("B-01", "27寸显示器", "显示", 1399m, 5),
    new("B-02", "便携屏", "显示", 899m, 8),
    new("C-01", "降噪耳机", "音频", 799m, 20),
    new("C-02", "游戏耳机", "音频", 349m, 15),
};

Console.WriteLine("== 1. 只定义查询，还没执行 ==");
IEnumerable<Product> inStock = products.Where(p => p.Stock > 0);
Console.WriteLine("inStock 已定义，但一个元素都没处理");

Console.WriteLine("== 2. 添加数据后再枚举 ==");
products.Add(new Product("A-03", "鼠标垫", "外设", 39m, 100));
Console.WriteLine($"在售数量: {inStock.Count()}"); // 6，包含刚加的鼠标垫

Console.WriteLine("== 3. 同一查询枚举两次 ==");
Console.WriteLine($"第 1 次: {string.Join(", ", inStock.Select(p => p.Sku))}");
Console.WriteLine($"第 2 次: {string.Join(", ", inStock.Select(p => p.Sku))}");

Console.WriteLine("== 4. 用 ToList 物化成快照 ==");
var snapshot = products
    .Where(p => p.Stock > 0)
    .OrderBy(p => p.Price)
    .ToList();
Console.WriteLine($"最便宜: {snapshot[0].Name} ¥{snapshot[0].Price}");
Console.WriteLine($"在售总库存: {snapshot.Sum(p => p.Stock)}");

// 5. 闭包陷阱对比：for 捕获同一个变量，foreach 每次迭代新建变量
var actions = new List<Func<int>>();
for (int i = 0; i < 3; i++)
    actions.Add(() => i);
Console.WriteLine($"for 闭包: {string.Join(", ", actions.Select(a => a()))}");

var actions2 = new List<Func<int>>();
foreach (int n in new[] { 0, 1, 2 })
    actions2.Add(() => n);
Console.WriteLine($"foreach 闭包: {string.Join(", ", actions2.Select(a => a()))}");

record Product(string Sku, string Name, string Category, decimal Price, int Stock);`

const outputDeferred = `== 1. 只定义查询，还没执行 ==
inStock 已定义，但一个元素都没处理
== 2. 添加数据后再枚举 ==
在售数量: 6
== 3. 同一查询枚举两次 ==
第 1 次: A-01, B-01, B-02, C-01, C-02, A-03
第 2 次: A-01, B-01, B-02, C-01, C-02, A-03
== 4. 用 ToList 物化成快照 ==
最便宜: 鼠标垫 ¥39
在售总库存: 160
for 闭包: 3, 3, 3
foreach 闭包: 0, 1, 2`

const codeOrderList = `using System;
using System.Collections.Generic;
using System.Linq;

var orders = new List<Order>
{
    new(1001, "Alice", "PAID",     "游戏", 199m,  new DateTime(2026, 12, 1)),
    new(1002, "Bob",   "PENDING",  "书",   45m,   new DateTime(2026, 12, 3)),
    new(1003, "Alice", "PAID",     "电子", 599m,  new DateTime(2026, 12, 5)),
    new(1004, "Carol", "CANCELED", "书",   30m,   new DateTime(2026, 12, 6)),
    new(1005, "Bob",   "PAID",     "游戏", 349m,  new DateTime(2026, 12, 8)),
    new(1006, "David", "PAID",     "电子", 1299m, new DateTime(2026, 12, 10)),
    new(1007, "Alice", "PENDING",  "书",   60m,   new DateTime(2026, 12, 11)),
};

// 模拟后端接收到的查询参数
string? status = "PAID";
string? keyword = null;
int page = 1;
int pageSize = 2;

IEnumerable<Order> query = orders;

// 条件拼接：只有传了参数才追加 Where
if (!string.IsNullOrEmpty(status))
    query = query.Where(o => o.Status == status);

if (!string.IsNullOrEmpty(keyword))
    query = query.Where(o => o.Customer.Contains(keyword) || o.Category.Contains(keyword));

// Count 在过滤之后、分页之前
int total = query.Count();

var items = query
    .OrderByDescending(o => o.CreatedAt)
    .ThenByDescending(o => o.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .Select(o => new { o.Id, o.Customer, o.Category, Amount = $"¥{o.Amount}" })
    .ToList();

Console.WriteLine($"状态={status ?? "全部"} 共 {total} 条，第 {page} 页（每页 {pageSize} 条）");
foreach (var item in items)
    Console.WriteLine($"  #{item.Id} {item.Customer} {item.Category} {item.Amount}");

record Order(int Id, string Customer, string Status, string Category, decimal Amount, DateTime CreatedAt);`

const outputOrderList = `状态=PAID 共 4 条，第 1 页（每页 2 条）
  #1006 David 电子 ¥1299
  #1005 Bob 游戏 ¥349`
</script>

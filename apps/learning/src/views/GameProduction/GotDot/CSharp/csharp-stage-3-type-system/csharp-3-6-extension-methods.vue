<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 扩展方法</h1>
          <p class="text-sm text-slate-500 mt-1">
            不修改原类型也能“加方法”：静态类 + this 参数、using 作用域、LINQ 的本质、实例方法优先规则与设计取舍
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段3 · 第6节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要扩展方法 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要扩展方法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          写业务代码时经常遇到这种需求：想给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> 加一个“转标题格式”的方法，
          或者给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">decimal</code> 加一个“含税计算”，
          又或者给第三方库的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;Order&gt;</code> 加一个“筛选已支付订单”。
          问题在于：<strong>这些类型你改不了</strong>——<code>string</code> 是系统类型且被密封，第三方库的源码不在你手里，不可能去改它们的类定义。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          传统做法是写静态工具类：<code>StringTools.TitleCase(title)</code>。能工作，但读起来是“函数在操作数据”，不是“数据自己会做这件事”；
          而且工具类一多，调用方很难猜到该去哪个类里找。<strong>扩展方法（extension method）</strong>允许你在类型外部“挂”一个看起来像实例方法的方法，
          调用时把主语写在点前面：<code>title.TitleCase()</code>。它本质仍是<strong>静态方法 + 编译期语法糖</strong>，并没有真的修改原类型。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">静态工具类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">扩展方法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">调用方式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StringTools.TitleCase(title)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">title.TitleCase()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">可读性</td>
                <td class="px-4 py-2 border border-slate-200">像函数式调用，数据在括号里</td>
                <td class="px-4 py-2 border border-slate-200">像实例方法，可链式调用 <code>a.Foo().Bar()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">能否被 IDE 点出来</td>
                <td class="px-4 py-2 border border-slate-200">要自己知道类名才能调用</td>
                <td class="px-4 py-2 border border-slate-200">输入点号后出现在 IntelliSense 里（需引入命名空间）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">本质</td>
                <td class="px-4 py-2 border border-slate-200">普通静态方法</td>
                <td class="px-4 py-2 border border-slate-200">普通静态方法 + 编译器改写调用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">是否修改原类型</td>
                <td class="px-4 py-2 border border-slate-200">否</td>
                <td class="px-4 py-2 border border-slate-200">否（只是编译期重新绑定）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeWhy" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputWhy" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          扩展方法很像 JavaScript 里往原型上挂方法：<code>String.prototype.titleCase = function () { ... }</code>，之后任何字符串都能 <code>"hi".titleCase()</code>。
          不过 JS 原型修改是<strong>运行时全局生效</strong>的，容易造成“原型污染”、和别的库冲突；C# 扩展方法只是<strong>编译期语法糖</strong>，不修改原类型，
          只有显式 <code>using</code> 了所在命名空间才可见，冲突还可以靠命名空间隔离。
          另外，JS 的 <code>Array.prototype.map/filter</code> 原生内置方法，就相当于 C# 的 LINQ 扩展方法；lodash 的 <code>_.chunk(arr)</code> 则像静态工具类。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go <strong>没有扩展方法</strong>：方法只能定义在类型所在的同一个包内，所以不能给 <code>string</code> 或标准库类型加方法。
          Go 的做法是写包级自由函数：<code>strings.TrimSpace(s)</code>、<code>strings.Fields(s)</code>，或者定义包装类型 <code>type Email string</code> 再给它加方法。
          C# 的 <code>title.TitleCase()</code> 编译后就是 <code>StringExtensions.TitleCase(title)</code>，和 Go 的 <code>strings.TrimSpace(s)</code> 在调用层面是同一件事，
          只是 C# 让你把函数名放到点号后面，并且支持链式调用——这正是 LINQ 能写成 <code>list.Where(...).OrderBy(...).Select(...)</code> 的原因。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          扩展方法像给别人的电器配一个<strong>外接转接头</strong>：你不需要拆开电视机改电路，只要在外部插上转接头，就能用统一的方式操作它。
          “静态工具类”则像把所有转接头都锁在工具箱里，每次用之前得先喊出工具箱的名字和转接头编号。
          但转接头装太多也会乱：不同厂家各出一个同名转接头（不同命名空间的同名扩展方法），插上去就可能产生歧义。
          </p>
        </aside>
      </section>

      <!-- 2. 定义语法 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          定义语法：静态类 + this 参数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          定义扩展方法必须同时满足<strong>三个条件</strong>，缺一不可：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <div class="text-slate-600"><strong>所在的类必须是静态类</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static class</code>），而且<strong>不能是泛型类</strong>（<code>static class Ext&lt;T&gt;</code> 非法，方法本身可以泛型）。</div>
          </li>
          <li class="flex gap-3">
            <span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <div class="text-slate-600"><strong>方法自身必须是静态方法</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public static</code>），因为扩展方法本质是静态方法。</div>
          </li>
          <li class="flex gap-3">
            <span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <div class="text-slate-600"><strong>第一个参数前面加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code></strong>，这个参数就是被扩展的“接收者（receiver）”。它一般都是按值传递；C# 7.2+ 也允许 <code>this ref</code> / <code>this in</code> 用于 struct 接收者，但不能是 <code>out</code>，且 <code>this</code> 只能出现在<strong>第一个参数</strong>上。</div>
          </li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeSyntax" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSyntax" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          编译器改写过程（以 <code>price.WithTax(0.1m)</code> 为例）：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译器看到 <code>price</code> 是 <code>decimal</code>，先找 <code>decimal</code> 及其基类上有没有实例方法 <code>WithTax</code>——没有。</li>
          <li>接着在当前文件可见的扩展方法中查找：找到 <code>NumberExtensions.WithTax(this decimal amount, decimal rate)</code>。</li>
          <li>把调用重写成普通静态调用：<code>NumberExtensions.WithTax(price, 0.1m)</code>；<code>price</code> 变成第一个参数 <code>amount</code>，<code>0.1m</code> 对应第二个参数 <code>rate</code>。</li>
          <li>之后完全按普通静态方法编译执行，运行时并不知道“这是一个扩展方法”——没有任何额外开销。</li>
          <li>链式调用 <code>price.WithTax(0.1m).Format()</code> 同理：前一步返回 <code>decimal</code>，再对结果调用 <code>DecimalFormatExtensions.Format(...)</code>。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          定义时最常见的两个编译错误：
          （1）把扩展方法放进普通类或泛型静态类，报 <strong>CS1106：扩展方法必须定义在非泛型静态类中</strong>；
          （2）方法忘了加 <code>static</code> 却写了 <code>this</code>，报 <strong>CS1105：扩展方法必须是 static</strong>。
          另外，<code>this</code> 只能放在第一个参数上；把它放到第二个参数，方法就退化成普通静态方法，点号调用会找不到它。
          还有一点：扩展方法<strong>不能访问接收者的私有成员</strong>，也不能是 <code>virtual</code>/<code>override</code>——它在这个类外面，只享有 <code>public</code>（或同程序集 <code>internal</code>）可见性。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          扩展方法虽然写在静态类里，但你可以用 <code>private static</code> 私有扩展方法做“类内部语法糖”——它只在同一个静态类内可见，常用来让计算逻辑可读。
          公开给别的类型用的扩展方法才写 <code>public static</code>。另外，扩展方法也要遵守普通静态方法的规则：参数校验、命名清晰、副作用可控。
          </p>
        </aside>
      </section>

      <!-- 3. 调用语法与作用域 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          调用语法、作用域与 using
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          扩展方法<strong>不是类型的成员</strong>，它能否被调用完全取决于<strong>声明所在的命名空间是否在当前文件可见</strong>。规则和普通类型一样：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>扩展方法在调用方<strong>同一个命名空间</strong>里：直接可用，不需要 <code>using</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>扩展方法在<strong>另一个命名空间</strong>里：必须在该文件顶部 <code>using</code> 那个命名空间；否则点号后根本看不到它，编译报 <strong>CS1061</strong>（“类型不包含此成员的定义，是否缺少 using 指令”）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>扩展方法在<strong>全局命名空间</strong>（不包 namespace）：任何地方都可见，但不推荐大量这样写，容易污染全局。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>也可以用静态调用语法显式调用：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StringExtensions.Shout(raw)</code>——在发生歧义或需要强调来源时很有用。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeScope" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputScope" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上面还有个有意思的点：<code>missing</code> 的值是 <code>null</code>，调用 <code>missing.SafeLength()</code> 却没有抛 <code>NullReferenceException</code>。
          因为扩展方法编译后是静态调用 <code>StringExtensions.SafeLength(missing)</code>，<strong>把 null 当普通参数传进去</strong>，并没有真的“在 null 上调用方法”。
          这让你可以写 null 安全的扩展方法，但也可能把本该暴露的 null 问题藏起来。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          命名空间冲突是扩展方法最常见的坑：如果命名空间 A 和 B 都定义了同签名的 <code>Shout(this string)</code>，而某个文件同时 <code>using A; using B;</code>，
          调用 <code>"x".Shout()</code> 会报 <strong>CS0121：调用在以下方法或属性之间不明确</strong>。
          解决办法：只 <code>using</code> 需要的那个命名空间；或者给 using 起别名/用完全限定静态调用；或者干脆避免给 <code>string</code>、<code>object</code> 这类公共类型起太极端的通用方法名（如 <code>Format</code>、<code>ToJson</code>）。
          使用框架自带的 <code>using System.Linq;</code> 后，<code>.Where()</code>、<code>.OrderBy()</code> 也都是以扩展方法的形式进入作用域的。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          把扩展方法按<strong>领域/类型</strong>分到明确的命名空间里，例如 <code>MyApp.Text</code> 放字符串扩展、<code>MyApp.Domain</code> 放业务订单扩展，
          不要全部塞进 <code>MyApp.Common</code> 一个巨型命名空间；文件名与静态类名一致（<code>StringExtensions.cs</code>），
          一个静态类只负责一类扩展。这样调用方按需 <code>using</code>，IntelliSense 干净，也降低命名冲突概率。
          </p>
        </aside>
      </section>

      <!-- 4. 扩展 IEnumerable / string / 自定义类型 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          扩展 IEnumerable、string 与自定义类型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          扩展方法最常落在三类接收者上：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>接口 / 泛型集合（价值最高）</strong>：扩展 <code>IEnumerable&lt;T&gt;</code>、<code>IReadOnlyList&lt;T&gt;</code>，所有数组、List、查询结果都能用——LINQ 就是这么设计的。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>BCL 标量类型（string / decimal / DateTime）</strong>：补足常用小工具，如安全截断、格式化、归一化；但要注意别和系统方法或第三方库撞名。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>自己的领域类型</strong>：当类型定义在别的程序集/模块，或行为本身是某个上下文特有的组合查询（如“已支付订单总额”），扩展方法能避免在领域类里堆满所有调用方的专属方法。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeExtendTypes" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExtendTypes" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 <code>PaidTotal</code> 和 <code>CountByStatus</code> 扩展的是 <code>IEnumerable&lt;Order&gt;</code> 而不是 <code>List&lt;Order&gt;</code>：
          这样无论传入 <code>List&lt;Order&gt;</code>、<code>Order[]</code> 还是 LINQ 查询结果，都能直接调用。
          <strong>接收者尽量声明为最宽的接口类型</strong>，是扩展方法可复用性的关键。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          扩展方法只能访问接收者的<strong>公开成员</strong>。如果 <code>Order</code> 把状态藏在私有字段里、只暴露了 <code>Pay()</code> 之类的方法，
          扩展方法无法直接读写私有状态，强行靠公共属性绕来绕去反而破坏封装。此时应该把行为实现为 <code>Order</code> 的<strong>实例方法</strong>。
          另外，给 <code>IEnumerable&lt;T&gt;</code> 写扩展时别在每个方法里调用 <code>ToList()</code> 把延迟执行变成立刻执行，
          否则链式调用每一步都分配一个新集合，既慢又改变语义。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          对 <code>string</code> 做扩展时，建议给接收者参数命名清晰、方法名用动词短语（<code>NormalizeEmail</code>、<code>IsValidEmail</code>），
          并且只做“纯”操作——不修改外部状态。多个 string 扩展容易冲突，可以加业务前缀（如 <code>ToOrderCode</code>）或限制命名空间。
          在 .NET 6+ 里，参数校验直接用 <code>ArgumentNullException.ThrowIfNull(source);</code> 代替手写 if。
          </p>
        </aside>
      </section>

      <!-- 5. 与 LINQ 的关系 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          与 LINQ 的关系：LINQ 就是一大套扩展方法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多教程只教你写 <code>from x in list where ... select ...</code>，却没点破一件事：
          <strong>LINQ 的方法语法全部是 <code>System.Linq.Enumerable</code> 静态类上的扩展方法</strong>。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enumerable.Where&lt;TSource&gt;(this IEnumerable&lt;TSource&gt; source, Func&lt;TSource, bool&gt; predicate)</code>
          正是扩展方法签名。之所以 <code>using System.Linq;</code> 之后所有集合都能用 <code>.Where()</code>、<code>.Select()</code>、<code>.OrderBy()</code>，就是因为这些扩展方法进入了作用域。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          查询语法（query syntax）在编译后会<strong>原样转成</strong>这些扩展方法调用：<code>from n in nums where n % 2 == 0 select n * n</code>
          等价于 <code>nums.Where(n =&gt; n % 2 == 0).Select(n =&gt; n * n)</code>。理解了这一点，你就能自己写出“LINQ 风格”的扩展方法：
          接收 <code>IEnumerable&lt;T&gt;</code>、接收 <code>Func&lt;T, bool&gt;</code> 之类的 Lambda、用 <code>yield return</code> 保持延迟执行。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLinq" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputLinq" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么 <code>yield return</code> 重要？<code>WhereEven</code> 返回 <code>IEnumerable&lt;int&gt;</code> 时并没有立刻遍历，
          直到 <code>ToList()</code> / <code>foreach</code> 真正消费时才逐项计算。这让你自定义的扩展能和标准 LINQ 无缝组合，
          且不会产生不必要的中间集合。<code>WhereNot</code> 则展示了<strong>泛型扩展方法 + 委托参数</strong>的组合，几乎就是 <code>Enumerable.Where</code> 的简化版。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 的 <code>arr.filter(...).map(...)</code> 是原生挂在 <code>Array.prototype</code> 上的方法；C# 的 <code>list.Where(...).Select(...)</code> 则是
          <code>System.Linq</code> 命名空间里的扩展方法，两者调用形式几乎相同，但 C# 的可以随时通过 <code>using</code> 开关、且不污染类型本身。
          RxJS 的 <code>source.pipe(filter(...), map(...))</code> 和 Go 的 <code>slices</code> 包，也都是同一种“操作链 + 高阶函数”思想的不同实现。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 1.21 起的泛型标准库 <code>slices</code> / <code>maps</code> 提供了 <code>slices.Contains</code>、<code>slices.SortFunc</code>、<code>maps.Keys</code> 等函数。
          你可以在 Go 里写自己的泛型函数 <code>func Filter[T any](s []T, pred func(T) bool) []T</code>，但只能写成 <code>Filter(list, f)</code>；
          C# 里同样的东西写成扩展方法就能 <code>list.Filter(f).Select(...)</code> 一路链下去。
          LINQ 的方法链 ≈ Go 里把每一步函数返回值不断传给下一个函数（类似 <code>slices</code> 包函数组合），只是 C# 用扩展方法把“数据”放在了最前面。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          自己写集合扩展时<strong>不要重复造 LINQ 已有的轮子</strong>：如果只是想过滤偶数，用 <code>Where(n =&gt; n % 2 == 0)</code> 就行，
          没必要造一个通用的 <code>WhereEven</code> 到处放。真正值得写扩展的是<strong>有领域语义</strong>的查询，比如 <code>IEnumerable&lt;Order&gt;.PaidTotal()</code>、
          <code>IEnumerable&lt;User&gt;.ActiveOnly()</code>，它们把业务规则封装成可读的方法名，同时内部复用 LINQ。
          另外，自定义的延迟执行扩展只有在返回 <code>IEnumerable&lt;T&gt;</code> 且用 <code>yield</code> 时才是延迟的；一旦返回 <code>List&lt;T&gt;</code> 就是立即执行。
          </p>
        </aside>
      </section>

      <!-- 6. 优先级规则 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          优先级规则：实例方法永远优先
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当你写 <code>x.Foo()</code> 时，编译器按固定顺序找 <code>Foo</code>：
          <strong>先找类型（及其基类）上的实例方法；只有找不到可用的实例方法时，才会去搜索扩展方法。</strong>
          这意味着扩展方法<strong>永远无法覆盖或重载已有实例方法</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优先级</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查找位置</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">1（最高）</td>
                <td class="px-4 py-2 border border-slate-200">声明类型及其基类的<strong>实例方法</strong></td>
                <td class="px-4 py-2 border border-slate-200">包括 <code>object.ToString()</code>、接口方法实现、继承来的方法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">2</td>
                <td class="px-4 py-2 border border-slate-200">同一命名空间内的扩展方法</td>
                <td class="px-4 py-2 border border-slate-200">按“最内层命名空间 → 外层”逐级查找</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">3</td>
                <td class="px-4 py-2 border border-slate-200"><code>using</code> 引入的命名空间里的扩展方法</td>
                <td class="px-4 py-2 border border-slate-200">同一层级多个匹配且难分优劣时报 CS0121 歧义错误</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codePriority" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPriority" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上面 <code>MyExtensions.ToString(this int[] arr)</code> 永远不会被调用，因为 <code>int[]</code> 继承了 <code>object.ToString()</code>。
          同理，你写一个 <code>ToString(this string)</code>、<code>Where(this List&lt;T&gt;, ...)</code> 试图“改进”标准库方法也是无效的——
          实例方法存在时扩展方法根本没有机会出场。只有实例方法<strong>参数不匹配</strong>时，编译器才会尝试扩展方法，
          例如 <code>string.Substring(start)</code> 只有单参数/双参数重载，若你扩展一个 <code>Substring(this string, int start, int length, bool safe)</code>，
          调用 <code>s.Substring(0, 3, true)</code> 时实例重载不匹配，就会落到扩展方法。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          扩展方法是<strong>静态绑定</strong>的：编译器只看变量的<strong>声明类型</strong>，不看运行时实际类型，也不参与虚方法分派。
          例如：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[] arr = [1, 2, 3]; IEnumerable&lt;int&gt; seq = arr;</code>
          之后 <code>arr.JoinWith("-")</code> 可以调用（扩展在 <code>int[]</code> 上），但 <code>seq.JoinWith("-")</code> 编译报 CS1061（<code>IEnumerable&lt;int&gt;</code> 上没有这个扩展）。
          同样，给基类扩展的方法，调用方写法在子类声明的变量上也只按声明类型解析。解决思路：扩展更宽的接口（如 <code>IEnumerable&lt;T&gt;</code>），或者把变量声明成实际需要的类型。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          实例方法像是电器机身自带的按键，扩展方法像是外接键盘上的快捷键。
          如果机身上已经有“电源键”，你外接键盘上再设一个“电源键”也不会改变机身按键的行为——机器永远优先响应自带按键。
          外接键盘只有针对机身没有的功能（或自带按键组合不支持的参数）才会生效。
          </p>
        </aside>
      </section>

      <!-- 7. 泛型扩展方法 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          泛型扩展方法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          扩展方法本身可以带泛型参数和约束，这让它可以对<strong>任意 <code>IEnumerable&lt;T&gt;</code></strong> 生效。
          类型推断规则：接收者推断出第一个类型参数 <code>T</code>，Lambda 的返回值推断出 <code>TKey</code> 或 <code>TResult</code>，
          通常调用时完全不用写尖括号。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeGeneric" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputGeneric" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          关键点：<strong>泛型写在方法上，不是写在类上</strong>。下面这种写法是违规的：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeGenericBad" title="❌ 错误示例（仅示意，不能编译）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          （1）<code>static class GenericExtensions&lt;T&gt;</code> 这种泛型静态类里<strong>不能定义扩展方法</strong>，编译器报 CS1106；
          正确做法是把 <code>&lt;T&gt;</code> 挪到方法上。<br/>
          （2）泛型类型推断<strong>不能只靠返回值</strong>，必须能从接收者或参数推断出来。例如 <code>list.Map(x =&gt; x.ToString())</code> 能推断出 <code>TResult = string</code>；
          但如果写一个 <code>static T Create&lt;T&gt;(this object o) =&gt; ...</code>，调用 <code>o.Create()</code> 是推断不出 <code>T</code> 的，必须显式写 <code>o.Create&lt;Order&gt;()</code>。<br/>
          （3）约束（<code>where TKey : IComparable&lt;TKey&gt;</code>）要尽量宽松：能用 <code>IComparable&lt;T&gt;</code> 就别写死成具体类；能用 <code>Func&lt;T, ...&gt;</code> 让调用方传比较逻辑，就更灵活。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          泛型扩展方法像 TypeScript 的泛型工具函数：<code>function groupBy&lt;T, K&gt;(items: T[], key: (x: T) =&gt; K): Map&lt;K, T[]&gt;</code>。
          调用时 <code>groupBy(users, u =&gt; u.role)</code> 同样靠参数自动推断类型，不需要写 <code>groupBy&lt;User, string&gt;(...)</code>。
          区别还是调用位置：TS 是 <code>groupBy(items, fn)</code>，C# 扩展方法是 <code>items.GroupBy(fn)</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          给集合写可复用的扩展方法时：
          （1）接收者用接口 <code>IEnumerable&lt;T&gt;</code> / <code>IReadOnlyList&lt;T&gt;</code>，而不是 <code>List&lt;T&gt;</code>；
          （2）返回 <code>IEnumerable&lt;TResult&gt;</code> 并配合 <code>yield return</code> 保持延迟执行，除非明确需要物化（物化方法命名尽量体现，如 <code>ToPaidList()</code>）；
          （3）空序列要有明确定义（返回默认值、抛 <code>InvalidOperationException</code> 还是返回 null，文档写清），例如上面的 <code>LongestBy</code> 选择对空序列抛出异常，与 LINQ 的 <code>Max()</code> 行为一致。
          </p>
        </aside>
      </section>

      <!-- 8. 何时不该用 + 静态类限制 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          何时不该用扩展方法 &amp; 静态类限制
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          扩展方法很好用，但它不是万能的。它只能加“方法”，不能加状态；不能访问私有成员，也不能被多态重写。
          如果行为强依赖类型内部状态或外部服务，扩展现有类型往往是<strong>选错了工具</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeWhenNot" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputWhenNot" title="📟 Terminal" />
        </div>

        <div class="mb-4">
          <p class="text-sm font-semibold text-slate-700 mb-2">什么时候不该用扩展方法：</p>
          <ul class="space-y-2 text-slate-600 mb-4">
            <li class="flex items-start gap-2">
              <span class="text-cyan-500 mt-1">▸</span>
              <span><strong>需要访问私有字段 / 维护对象不变量</strong>：比如订单状态机流转、余额扣减——应写成类型的实例方法，让封装和校验留在内部。</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-cyan-500 mt-1">▸</span>
              <span><strong>需要外部依赖（数据库、HttpClient、配置、日志器）</strong>：扩展方法没有构造函数，只能靠静态字段或方法内 <code>new</code>，难以测试和替换；应使用服务类 + 依赖注入（<code>OrderService</code>）。</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-cyan-500 mt-1">▸</span>
              <span><strong>想“覆盖 / 修改”已存在的实例方法</strong>：做不到，实例方法永远优先；不要制造“看起来改了其实没生效”的假象。</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-cyan-500 mt-1">▸</span>
              <span><strong>小范围使用的私有逻辑</strong>：直接写成同类的 private 方法更简单，没必要为一次调用专门建一个静态扩展类。</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-cyan-500 mt-1">▸</span>
              <span><strong>会大量污染公共类型</strong>：往 <code>string</code> / <code>object</code> / <code>int</code> 上加一堆通用名字（<code>IsValid</code>、<code>Format</code>、<code>Print</code>）容易和别的库冲突，IntelliSense 也会被无关方法塞满。</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-cyan-500 mt-1">▸</span>
              <span><strong>需要子类重写行为或多态分派</strong>：扩展方法是静态绑定、不能是 virtual，想做扩展点请用虚方法、接口或策略模式。</span>
            </li>
          </ul>
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">静态类（static class）的限制</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">不能实例化</td>
                <td class="px-4 py-2 border border-slate-200">不能 <code>new</code>，也不能声明该类型的变量/字段/参数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">所有成员必须静态</td>
                <td class="px-4 py-2 border border-slate-200">只能包含静态字段、静态方法、静态属性、常量、嵌套类型、静态构造函数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">不能继承 / 实现接口</td>
                <td class="px-4 py-2 border border-slate-200">编译器自动标记为 <code>abstract sealed</code>，不能被继承，也不能当接口实现类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">扩展方法必须是顶层静态类</td>
                <td class="px-4 py-2 border border-slate-200">且该静态类<strong>不能是泛型类</strong>；泛型参数放在方法上</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">扩展方法不能是虚/抽象/重写</td>
                <td class="px-4 py-2 border border-slate-200">只能静态解析，不能通过接口/基类多态分派</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">传统上只能扩展“方法”</td>
                <td class="px-4 py-2 border border-slate-200">不能扩展属性、索引器、事件、运算符（C# 14 的扩展成员新语法才补上扩展属性和运算符，本文聚焦经典扩展方法）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          给 <code>null</code> 补扩展方法是一把双刃剑。像 <code>SafeLength(this string? s)</code> 这样的 null 安全辅助是有意设计的；
          但如果你给 <code>Order</code> 写 <code>IsPaid(this Order order)</code> 却不校验参数，调用 <code>order.IsPaid()</code> 会在方法内部访问
          <code>order.Status</code> 时抛出 <code>NullReferenceException</code>，堆栈指向扩展方法内部而不是调用点，排查反而更绕。
          非 null 安全的方法开头建议加 <code>ArgumentNullException.ThrowIfNull(order);</code>，让失败尽早、清晰。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          扩展方法像公司的“跨部门协助流程”：别人家的员工你不能直接改他的岗位职责（实例方法），只能在流程手册里加一条“看到某岗位的人可以这样协作”（扩展方法）。
          但如果这件事需要动用他抽屉里的私人物品（私有字段），或者需要公司资源审批（依赖注入的服务），就不该写成外部流程，而应该让对方部门自己出制度（实例方法/服务类）。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误 / 误区</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 报错</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">忘了 <code>using</code> 扩展方法所在命名空间</td>
                <td class="px-4 py-2 border border-slate-200">CS1061：类型不包含该成员定义，是否缺少 using</td>
                <td class="px-4 py-2 border border-slate-200">引入对应命名空间，或显式静态调用 <code>XxxExtensions.Method(obj)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">把扩展方法写进普通类 / 泛型静态类</td>
                <td class="px-4 py-2 border border-slate-200">CS1106：扩展方法必须定义在非泛型静态类中</td>
                <td class="px-4 py-2 border border-slate-200">改为顶层 <code>static class XxxExtensions</code>，泛型参数放到方法上</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">方法声明不是 <code>static</code></td>
                <td class="px-4 py-2 border border-slate-200">CS1105：扩展方法必须是 static</td>
                <td class="px-4 py-2 border border-slate-200">类和方法都加 <code>static</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">两个命名空间同名扩展同时 using</td>
                <td class="px-4 py-2 border border-slate-200">CS0121：调用不明确</td>
                <td class="px-4 py-2 border border-slate-200">只引入一个、使用别名或完全限定静态调用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">扩展方法名与实例方法同名，想“覆盖”原行为</td>
                <td class="px-4 py-2 border border-slate-200">编译通过但调用的是实例方法，扩展永远不生效</td>
                <td class="px-4 py-2 border border-slate-200">换一个明确的名字，不要和实例成员撞名</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">在扩展方法里悄悄改外部对象/静态状态</td>
                <td class="px-4 py-2 border border-slate-200">副作用隐蔽，链式调用结果不可预测</td>
                <td class="px-4 py-2 border border-slate-200">扩展方法尽量写成纯函数；有状态操作放回实例方法或服务类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">把 <code>Where</code>/<code>Select</code> 等已有 LINQ 能力重复实现</td>
                <td class="px-4 py-2 border border-slate-200">命名冲突、维护成本、语义不一致</td>
                <td class="px-4 py-2 border border-slate-200">复用 System.Linq，只封装有业务含义的组合查询</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          （1）扩展方法只做“在类型外部也能自然表达”的<strong>无状态、可复用</strong>操作；
          （2）接收者优先用接口/泛型接口，返回类型尽量保持延迟执行；
          （3）一个文件一个 <code>XxxExtensions</code> 静态类，按领域命名空间组织；
          （4）公共扩展方法做非空校验（<code>ArgumentNullException.ThrowIfNull</code>），名字用明确动词短语，避免和实例方法、BCL、第三方库撞名；
          （5）给第三方或 BCL 类型补能力用扩展方法，给自己拥有的类型加核心行为直接写实例方法；
          （6）方法超过 20 行或有多个依赖时，停下来想想是不是该拆成服务/领域方法。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          扩展方法不会出现在 <code>typeof(string).GetMethods()</code> 的结果里，也不是类型的真实成员——它只是编译器在调用点匹配到的静态方法。
          所以调试时可把调用点临时改成 <code>XxxExtensions.Shout(raw)</code> 来确认到底调到了哪个命名空间的实现；
          在团队代码评审中，看到 <code>using</code> 一个陌生的扩展命名空间，记得顺手确认它带来的副作用和命名是否合理。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          TypeScript 里给已有模块“扩展类型”通常靠声明合并 / 模块增强（module augmentation），比如给 <code>String</code> 接口补一个方法声明，
          让编辑器认识 <code>"x".shout()</code>；真正运行时还是要在某个地方把它挂到原型或写成工具函数。
          C# 扩展方法把“声明 + 实现”统一成一个静态方法，不需要改原型，也不会在运行时给任何对象挂新成员。
          这也是为什么在 C# 里大胆扩展 <code>IEnumerable&lt;T&gt;</code> 是安全且常见的做法。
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
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>定义三要素</strong>：非泛型静态类 + 静态方法 + 第一个参数带 <code>this</code>；本质是编译期把 <code>x.Foo(a)</code> 改写为 <code>XxxExtensions.Foo(x, a)</code>，不修改原类型、无运行时开销。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>作用域靠命名空间</strong>：同命名空间直接可用，跨命名空间要 <code>using</code>；多个命名空间同名扩展同时可见会产生 CS0121 歧义。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>接收者选最宽的接口</strong>：扩展 <code>IEnumerable&lt;T&gt;</code> 比扩展 <code>List&lt;T&gt;</code> 通用得多；配合 <code>yield return</code> 保持延迟执行。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>LINQ 就是扩展方法集合</strong>：<code>System.Linq.Enumerable</code> 里的 <code>Where</code>/<code>Select</code>/<code>OrderBy</code> 全是扩展方法，查询语法只是它们的语法糖。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>实例方法永远优先</strong>：扩展方法不能覆盖已有实例方法，不能 virtual/override，且按变量的<strong>声明类型</strong>静态绑定。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>泛型写在方法上</strong>：静态扩展类不能是泛型类；类型参数可由接收者和 Lambda 推断；约束尽量宽松。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>设计取舍</strong>：核心领域行为、需要私有状态/多态/依赖注入的，放回实例方法或服务类；扩展方法用于跨类型、无状态、可组合的小能力。</span>
          </li>
        </ul>

        <div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
          <p class="text-sm font-semibold text-slate-700 mb-2">一句话记忆</p>
          <p class="text-sm text-slate-600">
            “扩展方法是静态方法的隐身衣：类静态、方法静态、首个参数加 this；using 决定它看不看得见，实例方法永远排在它前面；它适合给别人的类型加无状态小能力，不适合替对象管状态或做依赖注入。”
          </p>
        </div>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-3-5-lambdas'" text="← 上一节：Lambda 表达式与 Func/Action" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-7-pattern-matching'" text="下一节：模式匹配 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要扩展方法" },
  { id: "sec-2", name: "定义语法：静态类 + this" },
  { id: "sec-3", name: "调用语法与 using 作用域" },
  { id: "sec-4", name: "扩展 IEnumerable / string / 自定义类型" },
  { id: "sec-5", name: "与 LINQ 的关系" },
  { id: "sec-6", name: "优先级规则：实例方法优先" },
  { id: "sec-7", name: "泛型扩展方法" },
  { id: "sec-8", name: "何时不该用 & 静态类限制" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const codeWhy = `using System;
using System.Linq;

string title = "hello world";

// 普通静态方法：主语被迫当参数，读起来像“函数在操作数据”
Console.WriteLine(StringTools.TitleCaseRaw(title)); // 输出: Hello World

// 扩展方法：读起来像“数据自己会做这件事”
Console.WriteLine(title.TitleCase());               // 输出: Hello World
Console.WriteLine(title.WordCount());               // 输出: 2

static class StringTools
{
    // ① 普通静态方法
    public static string TitleCaseRaw(string input) =>
        string.Join(' ', input.Split(' ', StringSplitOptions.RemoveEmptyEntries)
            .Select(w => char.ToUpper(w[0]) + w[1..]));

    // ② 扩展方法：只是把第一个参数标记为 this
    public static string TitleCase(this string input) => TitleCaseRaw(input);

    public static int WordCount(this string input) =>
        input.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
}`

const outputWhy = `Hello World
Hello World
2`

const codeSyntax = `using System;

decimal price = 199.5m;

Console.WriteLine(price.WithTax(0.1m));          // 输出: 219.50
Console.WriteLine(price.WithTax(0.1m).Format()); // 输出: ¥219.50
Console.WriteLine(42.IsBetween(1, 100));         // 输出: True
Console.WriteLine(120.IsBetween(1, 100));        // 输出: False

static class NumberExtensions
{
    // 三要素：静态非泛型类 + 静态方法 + 第一个参数带 this
    public static decimal WithTax(this decimal amount, decimal rate) =>
        amount * (1 + rate);

    public static bool IsBetween(this int value, int min, int max) =>
        value >= min && value <= max;
}

static class DecimalFormatExtensions
{
    public static string Format(this decimal value) => $"¥{value:F2}";
}

// 编译后 price.WithTax(0.1m) 会被改写成：
//   NumberExtensions.WithTax(price, 0.1m)
// price.WithTax(0.1m).Format() 则变成：
//   DecimalFormatExtensions.Format(NumberExtensions.WithTax(price, 0.1m))`

const outputSyntax = `219.50
¥219.50
True
False`

const codeScope = `using System;
using MyApp.Text;   // ← 必须引入扩展方法所在命名空间，否则 CS1061

string raw = "  hello   world  ";
Console.WriteLine(raw.Shout());      // 输出:   HELLO   WORLD  !
Console.WriteLine(raw.WordCount());  // 输出: 2
Console.WriteLine(raw.SafeLength()); // 输出: 17

string? missing = null;
Console.WriteLine(missing.SafeLength()); // 输出: 0（扩展方法可在 null 上调用）

namespace MyApp.Text
{
    public static class StringExtensions
    {
        public static string Shout(this string s) => s.ToUpperInvariant() + "!";

        public static int WordCount(this string s) =>
            s.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;

        // 接收者声明为可空，安全检查后再访问成员
        public static int SafeLength(this string? s) => s is null ? 0 : s.Length;
    }
}`

const outputScope = `  HELLO   WORLD  !
2
17
0`

const codeExtendTypes = `using System;
using System.Collections.Generic;
using System.Linq;

var order = new Order("ORD-1001", 299.00m, "paid");
Console.WriteLine(order.Summary()); // 输出: ORD-1001 | 299.00 | PAID
Console.WriteLine(order.IsPaid());  // 输出: True

var cart = new List<Order>
{
    new("ORD-1001", 299.00m, "paid"),
    new("ORD-1002", 89.50m, "pending"),
    new("ORD-1003", 520.00m, "paid"),
};

// 扩展 IEnumerable<Order>：List / 数组 / LINQ 查询结果都能用
Console.WriteLine($"已支付总额: {cart.PaidTotal():F2}"); // 输出: 已支付总额: 819.00
Console.WriteLine($"已支付订单数: {cart.CountByStatus("paid")}"); // 输出: 已支付订单数: 2

record Order(string Id, decimal Amount, string Status);

static class OrderExtensions
{
    // 扩展自定义类型
    public static bool IsPaid(this Order order) =>
        order.Status.Equals("paid", StringComparison.OrdinalIgnoreCase);

    public static string Summary(this Order order) =>
        $"{order.Id} | {order.Amount:F2} | {order.Status.ToUpperInvariant()}";

    // 扩展接口：可复用性最强
    public static decimal PaidTotal(this IEnumerable<Order> orders)
    {
        decimal total = 0;
        foreach (var o in orders)
        {
            if (o.IsPaid()) total += o.Amount;
        }
        return total;
    }

    public static int CountByStatus(this IEnumerable<Order> orders, string status) =>
        orders.Count(o => o.Status.Equals(status, StringComparison.OrdinalIgnoreCase));
}`

const outputExtendTypes = `ORD-1001 | 299.00 | PAID
True
已支付总额: 819.00
已支付订单数: 2`

const codeLinq = `using System;
using System.Collections.Generic;
using System.Linq;

var nums = new List<int> { 1, 2, 3, 4, 5, 6 };

// 方法语法：直接调用 System.Linq 提供的扩展方法
var a = nums.Where(n => n % 2 == 0).Select(n => n * n).ToList();

// 查询语法：编译后完全等价于上面的扩展方法调用链
var b = (from n in nums
         where n % 2 == 0
         select n * n).ToList();

Console.WriteLine("方法语法: " + string.Join(", ", a)); // 输出: 方法语法: 4, 16, 36
Console.WriteLine("查询语法: " + string.Join(", ", b)); // 输出: 查询语法: 4, 16, 36
Console.WriteLine($"两者一致: {a.SequenceEqual(b)}");    // 输出: 两者一致: True

// 自己实现的 LINQ 风格扩展方法
var custom = nums.WhereEven().Select(n => n * 10).ToList();
Console.WriteLine("自定义扩展: " + string.Join(", ", custom)); // 输出: 自定义扩展: 20, 40, 60

var notEven = nums.WhereNot(n => n % 2 == 0).ToList();
Console.WriteLine("不是偶数: " + string.Join(", ", notEven)); // 输出: 不是偶数: 1, 3, 5

static class EnumerableExtensions
{
    // 迭代器方法 + 扩展方法：yield return 实现惰性求值
    public static IEnumerable<int> WhereEven(this IEnumerable<int> source)
    {
        foreach (var n in source)
        {
            if (n % 2 == 0) yield return n;
        }
    }

    // 泛型扩展方法：T 由接收者推断
    public static IEnumerable<T> WhereNot<T>(
        this IEnumerable<T> source, Func<T, bool> predicate)
    {
        foreach (var item in source)
        {
            if (!predicate(item)) yield return item;
        }
    }
}`

const outputLinq = `方法语法: 4, 16, 36
查询语法: 4, 16, 36
两者一致: True
自定义扩展: 20, 40, 60
不是偶数: 1, 3, 5`

const codePriority = `using System;
using System.Linq;

var list = new[] { 3, 1, 2 };

// int[] 继承了 object.ToString()，实例方法优先，扩展方法不会被选中
Console.WriteLine(list.ToString());    // 输出: System.Int32[]
Console.WriteLine(list.JoinWith("-")); // 输出: 3-1-2

var name = "hello";
Console.WriteLine(name.ToUpper());     // 输出: HELLO（string 实例方法）
Console.WriteLine(name.ExtToUpper());  // 输出: [扩展] HELLO

// 声明类型决定扩展方法查找：IEnumerable<int> 上没有 JoinWith
int[] arr = [1, 2, 3];
IEnumerable<int> seq = arr;
Console.WriteLine(seq.Count());        // 输出: 3（System.Linq 扩展）
// Console.WriteLine(seq.JoinWith("-")); // 编译错误 CS1061

static class MyExtensions
{
    // 与实例方法同名：永远不会被选中，不要这样写
    public static string ToString(this int[] arr) => string.Join(",", arr);

    public static string JoinWith(this int[] arr, string sep) =>
        string.Join(sep, arr);

    public static string ExtToUpper(this string s) => "[扩展] " + s.ToUpperInvariant();
}`

const outputPriority = `System.Int32[]
3-1-2
HELLO
[扩展] HELLO
3`

const codeGeneric = `using System;
using System.Collections.Generic;
using System.Linq;

var words = new List<string> { "kiwi", "banana", "apple", "fig" };
Console.WriteLine(words.LongestBy(w => w.Length)); // 输出: banana

var scores = new Dictionary<string, int>
{
    ["亚瑟"] = 88,
    ["露娜"] = 95,
    ["凯"] = 79,
};
var top = scores.LongestBy(kv => kv.Value);
Console.WriteLine($"最高分: {top.Key} = {top.Value}"); // 输出: 最高分: 露娜 = 95

// Map 是惰性的，后面可以继续接 Where
var squares = new[] { 1, 2, 3, 4 }.Map(n => n * n).Where(n => n > 5);
Console.WriteLine(string.Join(", ", squares)); // 输出: 9, 16

static class GenericExtensions
{
    // 泛型扩展方法：T 由接收者推断，TKey 由 keySelector 返回值推断
    public static T LongestBy<T, TKey>(
        this IEnumerable<T> source, Func<T, TKey> keySelector)
        where TKey : IComparable<TKey>
    {
        using var e = source.GetEnumerator();
        if (!e.MoveNext())
            throw new InvalidOperationException("序列不能为空");

        T best = e.Current;
        TKey bestKey = keySelector(best);

        while (e.MoveNext())
        {
            TKey key = keySelector(e.Current);
            if (key.CompareTo(bestKey) > 0)
            {
                best = e.Current;
                bestKey = key;
            }
        }
        return best;
    }

    // 泛型扩展 + yield：惰性映射，不创建中间集合
    public static IEnumerable<TResult> Map<T, TResult>(
        this IEnumerable<T> source, Func<T, TResult> selector)
    {
        foreach (var item in source)
            yield return selector(item);
    }
}`

const outputGeneric = `banana
最高分: 露娜 = 95
9, 16`

const codeGenericBad = `// ❌ 编译器报错 CS1106：
//    扩展方法必须定义在非泛型静态类中
static class GenericExtensions<T>
{
    public static T First(this IEnumerable<T> source) => source.First();
}

// ✅ 正确写法：泛型参数写在扩展方法上
static class GenericExtensions
{
    public static T FirstOrDefaultSafe<T>(this IEnumerable<T> source) =>
        source.FirstOrDefault()!;
}`

const codeWhenNot = `using System;

var user = new User("alice", 20);
Console.WriteLine(user.Display()); // 输出: Alice (20)
Console.WriteLine(user.IsAdult()); // 输出: True

// 需要配置/外部依赖（税率）的逻辑 → 用服务类注入，而不是扩展方法
var pricing = new PricingService(taxPercent: 10m);
Console.WriteLine($"含税价: {pricing.Total(200m):F2}"); // 输出: 含税价: 220.00

record User(string Name, int Age)
{
    // 与类型强相关、依赖内部状态的行为，放回类型内部
    public bool IsAdult() => Age >= 18;
    public string Display() => $"{char.ToUpper(Name[0])}{Name[1..]} ({Age})";
}

class PricingService
{
    private readonly decimal _taxPercent;

    public PricingService(decimal taxPercent) => _taxPercent = taxPercent;

    public decimal Total(decimal amount) => amount * (1 + _taxPercent / 100m);
}`

const outputWhenNot = `Alice (20)
True
含税价: 220.00`
</script>

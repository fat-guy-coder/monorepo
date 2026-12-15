<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">⚡ Lambda 表达式与 Func/Action</h1>
          <p class="text-sm text-slate-500 mt-1">
            从匿名方法到 => 语法的进化：Func/Action/Predicate、闭包与循环变量陷阱、static Lambda、表达式树与性能考量
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段3 · 第5节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要 Lambda -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 Lambda：委托的“现场写法”
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节学过：<strong>委托（delegate）是一种类型</strong>，它描述“方法长什么样”（参数、返回值），变量里存的是对方法的引用。
          但每次想传一段小逻辑，都要先在外面写一个具名方法，或者用 C# 2 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delegate (int n) { ... }</code>，非常啰嗦。
          <strong>Lambda 表达式</strong>（C# 3 引入）就是“委托的简写”：不用起名字，直接把一段逻辑写在需要它的地方。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">具名方法</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static bool IsEven(int n) =&gt; n % 2 == 0;</code></td>
                <td class="px-4 py-2 border border-slate-200">可复用、可读，但要跑到别处定义</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">匿名方法（C# 2）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delegate (int n) { return n % 2 == 0; }</code></td>
                <td class="px-4 py-2 border border-slate-200">能内联，但关键字多、噪音大</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Lambda 表达式（C# 3+）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">n =&gt; n % 2 == 0</code></td>
                <td class="px-4 py-2 border border-slate-200">紧凑、类型可推断，是现在的主流写法</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          关键认知：<strong>Lambda 本身不是类型，也没有独立类型</strong>。它必须被转换成某个具体的委托类型（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;int, bool&gt;</code>）或表达式树类型。
          编译时，编译器会为 Lambda 生成一个隐藏的方法，再创建一个指向它的委托实例。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeWhyLambda" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputWhyLambda" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 Lambda <code>x =&gt; x * 2</code> 和 JavaScript 的箭头函数 <code>x =&gt; x * 2</code> 几乎长得一模一样。
          区别在于：JS 箭头函数是<strong>一等公民</strong>，自己有 <code>Function</code> 类型；而 C# Lambda 必须先被某个委托类型“接住”（例如 <code>Func&lt;int, int&gt;</code>），
          编译器才能确定它的参数和返回类型。另外 JS 的 <code>this</code> 在箭头函数里是词法绑定，而 C# 没有 <code>this</code> 绑定问题，只有下面会讲的“捕获变量”。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 Lambda 对应 Go 的<strong>函数字面量（func literal）</strong>：<code>func(x int) bool { return x%2 == 0 }</code>。
          不过 Go 的函数类型是语言内建的，写成 <code>func(int) bool</code> 就能直接当变量类型；C# 的委托本质是“带签名的类”，语言预置了 <code>Func&lt;&gt;</code> / <code>Action&lt;&gt;</code> 这两个通用委托，所以 <code>Func&lt;int, bool&gt;</code> 就是 Go 里 <code>func(int) bool</code> 的角色。
          在 Go 后端的 <code>net/http</code> 中，中间件 <code>func(http.Handler) http.Handler</code> 和 C# 里传 Lambda 给别的方法做回调是同一个思路。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          委托类型像一张“岗位说明书”（要几个人、干什么、交回什么），具名方法像专门招一个正式员工，而 Lambda 像在需要时直接写一张一次性便签：“偶数留下”。
          岗位说明书只规定格式，便签上写的才是真正执行的工作——同一个岗位可以随时换成不同的便签内容。
          </p>
        </aside>
      </section>

      <!-- 2. Lambda 语法 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Lambda 语法：表达式 Lambda vs 语句 Lambda
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Lambda 的通用形式是 <strong>参数列表 =&gt; 主体</strong>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">=&gt;</code> 读作 “goes to” 或“映射到”。
          主体有两种形态：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>表达式 Lambda（expression lambda）</strong>：主体是一个表达式，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">x =&gt; x * x</code>。不需要写 <code>return</code>，表达式的值就是返回值；如果目标委托是 <code>Action</code> 这样的 void 委托，则表达式作为语句执行。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>语句 Lambda（statement lambda）</strong>：主体用花括号包起来，可以写多条语句、<code>if</code>、局部变量，必须有 <code>return</code> 才会返回值。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>参数列表</strong>：无参写 <code>()</code>；单参数可省略括号和类型（<code>x =&gt; ...</code>）；多参数必须带括号（<code>(a, b) =&gt; ...</code>）；也可以用显式类型 <code>(int a, int b) =&gt; ...</code>，参数类型必须要么全写、要么全不写。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>丢弃符 <code>_</code></strong>：表示“这个参数我不用”，C# 9+ 支持多个 <code>_</code> 表示多个不用的参数。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeSyntax" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSyntax" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          编译器把 <code>(a, b) =&gt; a &gt; b ? a : b</code> 转换的流程：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>根据目标委托类型 <code>Func&lt;int, int, int&gt;</code> 推断出参数 <code>a、b</code> 都是 <code>int</code>，返回类型是 <code>int</code>。</li>
          <li>在编译器生成的隐藏类里合成一个静态方法 <code>bool/int &lt;Lambda&gt;(int a, int b)</code>，方法体就是 Lambda 主体。</li>
          <li>在调用处创建委托实例，让委托的方法指针指向这个合成方法。</li>
          <li>运行时调用委托，实际执行的就是那个合成方法——性能与直接调用方法几乎一致，只多了一次间接调用。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          语句 Lambda 里所有路径都必须返回兼容类型的值。例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;int, int&gt; f = x =&gt; &#123; if (x &gt; 0) return x; &#125;;</code>
          会编译报错 <strong>CS0161：并非所有代码路径都返回值</strong>。要么补全 <code>return</code>，要么把最后一句改成表达式 <code>return x &lt;= 0 ? 0 : x;</code>。
          另外，语言本身没有“表达式 Lambda 必须单行”的限制，但语句 Lambda 一旦带上花括号，就更适合抽成具名方法以保持可读性。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          在重载方法里传 Lambda 时，如果编译器无法确定该绑定到哪个委托类型，会报“委托类型不明确”或“无法推断参数类型”。
          此时最简单的办法是给参数显式加类型：<code>(int x) =&gt; x + 1</code>，或者先把 Lambda 存进一个有明确类型的 <code>Func&lt;int, int&gt;</code> 变量再传。
          C# 10+ 还允许在参数列表前显式写返回类型（例如 <code>static int (int x) =&gt; x</code>），这只在重载无法靠参数类型区分返回类型时才需要。
          </p>
        </aside>
      </section>

      <!-- 3. Func / Action / Predicate -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Func、Action 与 Predicate：内置委托三兄弟
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System</code> 命名空间中预置了通用委托，绝大多数场景<strong>不需要自己定义 delegate</strong>：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">签名含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action</code> / <code>Action&lt;T1,...&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">0~16 个参数，<strong>无返回值</strong>（void）</td>
                <td class="px-4 py-2 border border-slate-200">事件、日志、for-each 回调、<code>List&lt;T&gt;.ForEach</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;TResult&gt;</code> / <code>Func&lt;T1,...,TResult&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">0~16 个参数，<strong>最后一个类型是返回值</strong></td>
                <td class="px-4 py-2 border border-slate-200">LINQ 的 <code>Where</code> / <code>Select</code>、工厂、转换器</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Predicate&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">1 个参数，返回 <code>bool</code>（等价于 <code>Func&lt;T, bool&gt;</code>）</td>
                <td class="px-4 py-2 border border-slate-200">历史 API：<code>List&lt;T&gt;.FindAll</code>、<code>Array.Find</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeBuiltinDelegates" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBuiltinDelegates" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 <code>Filter</code> 这个例子：<strong>把“判断逻辑”作为参数传进去的高阶方法</strong>，正是 Lambda 最大的价值。
          方法只负责遍历骨架，具体“什么算匹配”交给调用方决定——这就是策略模式最轻量的实现。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <code>Predicate&lt;T&gt;</code> 和 <code>Func&lt;T, bool&gt;</code> 虽然签名一样，但<strong>不是同一个委托类型，不能互相赋值</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Predicate&lt;int&gt; p = ...; Func&lt;int, bool&gt; f = p;</code> 编译失败。
          把 Lambda 直接传给参数时编译器可以自动转换；但把已存在的变量传过去时，需要 <code>x =&gt; p(x)</code> 包一层，或直接使用与目标 API 匹配的类型。
          例如 <code>numbers.Where(isPositive)</code> 若 <code>isPositive</code> 是 <code>Predicate&lt;int&gt;</code> 会报错，写成 <code>numbers.Where(n =&gt; isPositive(n))</code> 即可。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          日常回调参数优先用 <code>Func</code> / <code>Action</code>；只有两种情况下才自定义委托：
          （1）需要表达领域语义，如 <code>delegate bool OrderFilter(Order order)</code>，让 API 自解释；
          （2）这是跨模块/对外公开的事件或扩展点（如 <code>public event EventHandler&lt;OrderPaidEventArgs&gt;</code>），需要稳定的命名类型和 XML 文档。
          同一个方法参数超过 3 个类型参数时，考虑用 record 参数对象，而不是堆一个 <code>Func&lt;A,B,C,D,E,F,R&gt;</code>。
          </p>
        </aside>
      </section>

      <!-- 4. 闭包与捕获变量 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          闭包与捕获变量
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果 Lambda 只用自己的参数，那它就像普通方法一样简单。但 C# 允许 Lambda <strong>引用外部的局部变量或参数</strong>，这种“Lambda + 被它引用的外部变量”的组合叫<strong>闭包（closure）</strong>。
          被引用的外部变量称为<strong>被捕获的变量（captured variable）</strong>。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          编译器实现闭包的方式很关键：它会在背后生成一个隐藏类（display class），把被捕获的变量提升为该类的<strong>字段</strong>，
          然后把原局部变量替换成对这个对象的字段访问。因此：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>捕获的是<strong>变量本身（引用）</strong>，不是当时的值——Lambda 执行时读到的是变量的<strong>当前值</strong>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>被捕获变量的生命周期被延长到“堆上闭包对象不再被引用”为止，不再随方法返回而消失。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>同一个方法里每次进入作用域（例如每次调用 <code>MakeCounter()</code>）都会创建一个独立的闭包对象，所以多个计数器互不干扰。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeClosure" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputClosure" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          以 <code>MakeCounter()</code> 为例的执行流程：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>调用 <code>MakeCounter()</code>，堆上创建一个编译器合成的闭包对象，字段 <code>count</code> 初始化为 0。</li>
          <li>返回一个委托，它的目标方法绑定到这个闭包对象，方法体执行 <code>return ++this.count;</code>。</li>
          <li>外部调用 <code>counterA()</code>：委托通过闭包对象读取 <code>count</code>，自增为 1 并返回。</li>
          <li>再调用 <code>counterA()</code>：还是同一个闭包对象，<code>count</code> 变成 2。</li>
          <li>调用 <code>counterB = MakeCounter()</code>：创建了<strong>另一个</strong>闭包对象，它的 <code>count</code> 独立从 0 开始。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这就是 JavaScript 的闭包：<code>function makeCounter() { let count = 0; return () =&gt; ++count; }</code> 在 JS 里行为完全一样。
          区别是 JS 引擎按作用域链自动管理，而 C# 编译器用“隐藏类字段”的方式手动模拟。
          React 里常见的“闭包陷阱”（<code>useEffect</code> 里读到的 state 是旧值、事件处理函数捕获了旧 props）本质也是捕获变量而非快照值——排查思路相通。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的闭包同样按引用捕获外部变量：<code>count := 0; inc := func() int &#123; count++; return count &#125;</code>，
          每次 <code>count++</code> 都修改同一份变量，语义与 C# 一致。
          Go 里 <code>http.HandleFunc</code> 的 handler、带超时的 <code>context.WithTimeout</code> 回调，也常捕获配置或状态变量；需要注意的同样是“变量会被后续修改”和“闭包让变量逃逸到堆上”。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          捕获变量像在便签上写“按冰箱里现在的牛奶量来做菜”，而不是“按写便签时的牛奶量”。
          别人后来又往冰箱里加了牛奶，你照着便签做菜时用的就是新的量。想让便签固定在某个值上，就必须写“按照我此刻记下的数字 2”——也就是在闭包里新建一个只读的局部变量。
          </p>
        </aside>
      </section>

      <!-- 5. 捕获循环变量陷阱 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          捕获循环变量陷阱（面试高频）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          闭包捕获的是变量本身，这会导致一个经典陷阱：在 <code>for</code> 循环里为每个迭代创建 Lambda，如果直接捕获循环变量 <code>i</code>，
          <strong>所有 Lambda 共享同一个 <code>i</code></strong>，循环结束后 <code>i</code> 已经走到终止值，于是你调用每个 Lambda 都得到同一个最终值。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLoopTrap" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputLoopTrap" title="📟 Terminal" />
        </div>

        <div class="mb-4">
          <div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
            <p class="text-sm font-semibold text-slate-700 mb-2">为什么 <code>for</code> 会错、<code>foreach</code> 却不会？</p>
            <ul class="space-y-1 text-sm text-slate-600">
              <li>▸ <code>for (int i = 0; ...)</code> 的变量 <code>i</code> 在整个循环外声明，<strong>自始至终只有一个变量</strong>；三次迭代捕获的是同一个 <code>i</code>。</li>
              <li>▸ 修复方法 <code>int copy = i;</code> 在循环体内声明，<strong>每次迭代都会创建一个新的局部变量</strong>，三个 Lambda 各自捕获不同的 <code>copy</code>。</li>
              <li>▸ <code>foreach</code> 的迭代变量在 C# 5 之后改为<strong>每次迭代独立</strong>，所以直接捕获 <code>n</code> 就是 0、1、2。</li>
              <li>▸ C# 1~4 时代 <code>foreach</code> 也有同样的坑，升级到 C# 5+ 后修复；这也是历史上大量 bug 的来源。</li>
            </ul>
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          别以为只有 <code>for</code> 有坑——<strong>在循环体内捕获“循环外声明的变量”同样危险</strong>，例如：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string prefix = ""; foreach (var s in list) &#123; prefix += s; handlers.Add(() =&gt; Console.WriteLine(prefix)); &#125;</code>，
          所有 handler 打印的都是循环结束后的最终 <code>prefix</code>。凡是需要在 Lambda 中“记住创建时刻的值”，就在创建 Lambda 的作用域内建一个专门变量（之后不再修改），或把该值作为参数传给一个工厂方法。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这是 Go 和 C# 的“同款历史坑”：Go 1.22 之前，<code>for i := 0; i &lt; 3; i++</code> 中的 <code>i</code> 整个循环只声明一次，
          循环里 <code>go func() &#123; fmt.Println(i) &#125;()</code> 三个 goroutine 往往都打印 3；Go 1.22 起改为每次迭代新变量，类似 C# 5 对 <code>foreach</code> 的修复。
          写 Go 定时任务、并发 worker 时，显式做 <code>i := i</code> 复制是当年最经典的面试题。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          在循环中创建 Lambda 时，<strong>只捕获那些创建后不再修改的局部变量</strong>。
          如果无法保证，就把当前值作为参数传入工厂方法：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static Func&lt;int&gt; Constant(int v) =&gt; () =&gt; v;</code>，
          这样从类型层面就杜绝了“共享变量被后续修改”的可能。现代项目启用可空与静态分析后，建议对不捕获任何变量的 Lambda 一律加 <code>static</code>。
          </p>
        </aside>
      </section>

      <!-- 6. static Lambda 与性能考量 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          static Lambda 与性能考量
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 9 引入了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static</code> 修饰的 Lambda：<code>static x =&gt; x * 2</code>。
          它的含义不是“静态方法”，而是<strong>禁止这个 Lambda 捕获任何外部变量或 <code>this</code></strong>。好处有两个：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>零闭包分配</strong>：不捕获变量的 Lambda 不需要 display class 对象，编译器会为其生成静态方法并缓存委托实例，每次执行到 Lambda 不再 new 对象。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>把意图写进编译期</strong>：如果以后有人不小心在 Lambda 里引用了外部变量，编译器立即报 <code>CS8820</code>，避免无意中产生闭包分配或捕获陷阱。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          而有捕获的 Lambda，每次执行到“创建该 Lambda 的语句”时（例如每进入一次方法、每轮循环），编译器通常会创建一个闭包对象并让它保存被捕获变量的值。
          在热点路径（每帧、每个请求、大循环）里频繁创建捕获型 Lambda，会带来额外的 GC 压力。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeStaticLambda" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputStaticLambda" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          性能优化要先测量再优化。Lambda 本身的调用开销极小（一次委托调用），绝大多数业务代码不需要为了“省一个闭包对象”把可读性写没。
          真正需要注意的场景是：<strong>每帧执行</strong>（游戏循环、渲染）、<strong>每请求热路径</strong>（高频中间件、序列化）、以及<strong>捕获大对象导致生命周期延长</strong>。
          另外，表达式树（下一节）的构造和 <code>Compile()</code> 比普通 Lambda 昂贵得多，<strong>绝对不要在循环里反复 Compile 表达式树</strong>，应缓存编译结果。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          除了 <code>static</code> Lambda，还有两种常见的“零分配”写法：
          （1）把不需要捕获的 Lambda 缓存到 <code>static readonly</code> 字段里（如 <code>private static readonly Func&lt;int, int&gt; Double = static x =&gt; x * 2;</code>）；
          （2）直接传方法组（method group），如 <code>.Select(FormatName)</code>，编译器同样会做缓存。
          反过来，如果 Lambda 每次都要捕获不同变量，就不用强求 <code>static</code>，那是闭包该干的活。
          </p>
        </aside>
      </section>

      <!-- 7. 表达式树简介 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          表达式树简介：Lambda 的另一种归宿
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同样的 Lambda 语法，除了可以转成 <code>Func&lt;...&gt;</code>（编译后的<strong>可执行委托</strong>），还可以转成
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Expression&lt;Func&lt;...&gt;&gt;</code>（<strong>表达式树</strong>）。
          此时编译器不再生成可执行方法，而是生成一段<strong>描述 Lambda 结构的对象树</strong>代码：根节点是 lambda，子节点是参数、二元运算、常量等。
          程序可以在运行时遍历这棵树，读它、改它、翻译它。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>核心用途一：翻译成别的语言。</strong>EF Core 把 <code>db.Users.Where(u =&gt; u.Age &gt; 18)</code> 中的表达式树翻译成 SQL 的 <code>WHERE Age &gt; 18</code>；MongoDB 驱动把它翻译成 BSON 过滤器；AutoMapper 用表达式树生成映射代码。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>核心用途二：动态构建查询。</strong>需要根据用户筛选条件拼接 <code>And</code> / <code>Or</code> 时，可以直接用 <code>Expression.AndAlso</code>、<code>Expression.Parameter</code> 等 API 拼树。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>核心用途三：编译后执行。</strong>调用 <code>expr.Compile()</code> 可以把表达式树还原成委托再执行，但有一定开销。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeExpressionTree" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExpressionTree" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          普通 Lambda 像“已经编译好的函数”，表达式树像 <strong>Babel 生成的 AST（抽象语法树）</strong>。
          前端工具拿到 AST 可以做代码转换、tree-shaking、自动加 polyfill；C# 的 ORM 拿到表达式树可以做 SQL 翻译。
          Vue 模板编译、TypeScript 类型转译这些“先分析结构、再生成目标代码”的思路，和表达式树完全一致。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有表达式树这一语言特性。Go 的数据库访问要么手写 SQL（<code>database/sql</code>），要么用 GORM 这样的库通过<strong>反射 + 链式调用</strong>读取结构体字段和 tag 来拼 SQL。
          C# 的 <code>Expression&lt;Func&lt;T, bool&gt;&gt;</code> 能做到“强类型校验 + 精确翻译成 SQL”（字段写错在编译期就报错），
          这相当于 Go 的 <code>gorm.Where("age &gt; ?", 18)</code> 但少了字符串魔法、多了编译期检查。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          表达式树只支持<strong>表达式形式</strong>的 Lambda。写成语句 Lambda（带花括号、<code>if</code>、局部变量）会直接编译报错 <strong>CS0834</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Expression&lt;Func&lt;int, int&gt;&gt; e = x =&gt; &#123; return x + 1; &#125;;</code> 不合法。
          此外，空条件运算符 <code>?.</code>、命名参数/可选参数、元组字面量等在表达式树中也有使用限制，写 ORM 查询时尽量用简单表达式，
          把复杂后处理放到查询物化之后（<code>AsEnumerable()</code> / <code>ToList()</code> 之后）用普通 Lambda 完成。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          委托是“已经做好的菜”，端上桌直接吃；表达式树是“菜谱”——你可以看懂它写了什么（“先加盐再炖 10 分钟”），
          也能把它翻译成另一种语言给别的厨房做（SQL），还能照着菜谱现做一次（<code>Compile()</code>）。
          但菜谱没法直接吃，现做也要花时间，所以热路径上不要反复编译它。
          </p>
        </aside>
      </section>

      <!-- 8. 实战：LINQ / 事件 / 回调 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实战：Lambda 在 LINQ、回调与事件中的用法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个例子把一个游戏后端/运营后台常见场景串起来：<strong>过滤玩家列表生成报表（LINQ）</strong>、
          <strong>把排序规则作为回调传入</strong>、<strong>用 Lambda 订阅并取消订阅事件</strong>。
          注意每个 Lambda 的“目标类型”分别是什么：<code>Func&lt;Player, bool&gt;</code>、<code>Comparison&lt;Player&gt;</code>、<code>Action&lt;Player&gt;</code>、<code>Action&lt;string, int&gt;</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRealWorld" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRealWorld" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程拆解（重点看 LINQ 的延迟执行）：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>var report = players.Where(...).OrderByDescending(...).Select(...)</code> 只是<strong>搭建管道</strong>，此时一个 Lambda 都没有执行。</li>
          <li>后面的 <code>string.Join</code> 遍历 <code>report</code> 时，管道才逐元素拉取：先判断等级、再排序、再格式化。</li>
          <li><code>SortAndRun</code> 把“如何比较两个玩家”抽成 <code>Comparison&lt;Player&gt;</code> 参数，调用方用一个 Lambda 表达规则；<code>List.Sort</code> 内部反复调用它。</li>
          <li>事件订阅 <code>shop.OnSold += onSold</code> 把 Lambda 包装成一个委托存进事件的调用列表；<code>Sell</code> 里 <code>OnSold?.Invoke(...)</code> 依次调用所有订阅者。</li>
          <li>取消订阅 <code>shop.OnSold -= onSold</code> 必须用<strong>同一个委托实例</strong>，所以上面的 Lambda 先存进了变量 <code>onSold</code>。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          不要直接写 <code>shop.OnSold += (item, price) =&gt; ...</code> 然后再尝试 <code>shop.OnSold -= (item, price) =&gt; ...</code>——两次写出的 Lambda 会生成<strong>两个不同的委托实例</strong>，
          减法根本匹配不到原订阅者，导致内存泄漏或重复通知。事件订阅一定要把 Lambda 存到字段/局部变量，或者改用具名方法。
          同理，LINQ 查询是延迟执行的：如果被捕获的 <code>threshold</code> 变量在枚举前被修改，查询会使用新值。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          上面 <code>Where</code>、<code>OrderByDescending</code>、<code>Select</code> 里的 Lambda 都加了 <code>static</code>，因为它们不需要捕获任何外部变量。
          这不影响功能，但能表明意图并避免不必要的闭包分配。实体框架里对 <code>IQueryable&lt;T&gt;</code> 使用 Lambda 时则要注意：它会被当成表达式树翻译成 SQL，
          不要在其中调用 C# 自定义方法（除非该法有专门的 SQL 翻译器），否则运行时报“无法翻译”。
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 报错</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">在 <code>for</code> 中捕获 <code>i</code></td>
                <td class="px-4 py-2 border border-slate-200">所有 Lambda 都返回最终值（3, 3, 3）</td>
                <td class="px-4 py-2 border border-slate-200">循环体内复制局部变量，或改工厂方法传值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">语句 Lambda 有分支漏写 <code>return</code></td>
                <td class="px-4 py-2 border border-slate-200">CS0161：并非所有代码路径都返回值</td>
                <td class="px-4 py-2 border border-slate-200">补全所有分支，或用条件表达式收尾</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">往 <code>Where</code> 传 <code>Predicate&lt;T&gt;</code> 变量</td>
                <td class="px-4 py-2 border border-slate-200">CS1503：无法从 Predicate 转成 Func</td>
                <td class="px-4 py-2 border border-slate-200">用 <code>n =&gt; p(n)</code> 包一层，或统一用 <code>Func&lt;T, bool&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">用内联 Lambda 订阅事件后想取消订阅</td>
                <td class="px-4 py-2 border border-slate-200">取消无效，重复触发 / 内存泄漏</td>
                <td class="px-4 py-2 border border-slate-200">先把 Lambda 赋给变量，加减使用同一变量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">在循环里 <code>expr.Compile()</code></td>
                <td class="px-4 py-2 border border-slate-200">性能骤降，CPU 与 GC 飙升</td>
                <td class="px-4 py-2 border border-slate-200">编译一次后缓存委托；热路径优先普通 Lambda</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Lambda 捕获大对象/长生命周期事件</td>
                <td class="px-4 py-2 border border-slate-200">闭包延长对象生命周期，内存难释放</td>
                <td class="px-4 py-2 border border-slate-200">只捕获需要的字段/值；及时取消事件订阅</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          （1）无捕获的 Lambda 一律加 <code>static</code>；
          （2）能用 <code>Func</code>/<code>Action</code> 表达的回调就别造新委托，公开事件和领域语义除外；
          （3）Lambda 保持短小（1~3 行），超过就抽成具名方法；
          （4）不要在 Lambda 里写复杂的副作用逻辑，尤其避免捕获可变的共享状态；
          （5）订阅事件必须成对管理（<code>+=</code> 与 <code>-=</code>），必要时让发布者实现 <code>IDisposable</code>；
          （6）面对 <code>IQueryable</code>（EF Core）保持表达式简单，复杂计算放到内存枚举之后。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          闭包和捕获变量很像“共享一份公共记事本”：写在便签上的指令会自动读取记事本的最新内容。
          好处是大家能协作更新同一状态，坏处是如果记事本在你写便签之后又被改了，便签执行时用的就不是你当时的想法了。
          所以团队约定：要么每张便签自带所需的值（参数/副本），要么明确谁可以改这本记事本。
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
            <span><strong>Lambda 是委托的简写</strong>：<code>参数 =&gt; 表达式</code> 或 <code>参数 =&gt; &#123; 语句; return ...; &#125;</code>，没有独立类型，必须由目标委托或表达式树确定类型。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>内置委托</strong>：有返回值用 <code>Func&lt;T..., TResult&gt;</code>，无返回值用 <code>Action&lt;T...&gt;</code>，判断用 <code>Predicate&lt;T&gt;</code>（历史 API 常见，和 <code>Func&lt;T, bool&gt;</code> 不互通）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>闭包捕获的是变量不是值</strong>：编译器生成隐藏类保存被捕获变量；<code>for</code> 循环变量共享，<code>foreach</code> 自 C# 5 起每次迭代独立。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>static Lambda</strong>（C# 9）禁止捕获，零闭包分配且能防止误捕获；无捕获的 Lambda 优先加上。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>表达式树</strong> <code>Expression&lt;Func&lt;...&gt;&gt;</code> 把 Lambda 变成可分析的数据结构，是 EF Core 翻译 SQL 的基础；只支持表达式形式，<code>Compile()</code> 有成本要缓存。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>三大应用场景</strong>：LINQ 过滤/投影/排序、把规则作为回调参数、事件订阅（注意保存实例才能取消订阅）。</span>
          </li>
        </ul>

        <div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
          <p class="text-sm font-semibold text-slate-700 mb-2">一句话记忆</p>
          <p class="text-sm text-slate-600">
            “Lambda 是委托的现场便签；<code>Func</code>/<code>Action</code> 是便签的格式模板；闭包把外部变量搬进堆上隐藏类，变量会跟着变；<code>static</code> 禁止搬运、省分配；表达式树是把便签变成可翻译的菜谱。”
          </p>
        </div>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-3-4-delegates'" text="← 上一节：委托与事件" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-6-extension-methods'" text="下一节：扩展方法 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 Lambda" },
  { id: "sec-2", name: "Lambda 语法" },
  { id: "sec-3", name: "Func / Action / Predicate" },
  { id: "sec-4", name: "闭包与捕获变量" },
  { id: "sec-5", name: "捕获循环变量陷阱" },
  { id: "sec-6", name: "static Lambda 与性能" },
  { id: "sec-7", name: "表达式树简介" },
  { id: "sec-8", name: "实战：LINQ / 事件 / 回调" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const codeWhyLambda = `using System;
using System.Collections.Generic;
using System.Linq;

var nums = new List<int> { 1, 2, 3, 4, 5, 6 };

// 1. 传统做法：先定义一个具名方法
static bool IsEven(int n) => n % 2 == 0;
Console.WriteLine(string.Join(", ", nums.Where(IsEven))); // 输出: 2, 4, 6

// 2. C# 2 匿名方法写法
Func<int, bool> oldStyle = delegate (int n) { return n % 2 == 0; };
Console.WriteLine(string.Join(", ", nums.Where(oldStyle))); // 输出: 2, 4, 6

// 3. C# 3 Lambda 表达式：同一个逻辑，一行写完
Func<int, bool> lambda = n => n % 2 == 0;
Console.WriteLine(string.Join(", ", nums.Where(lambda))); // 输出: 2, 4, 6

// 最常见：直接把 Lambda 内联传给 LINQ
var evens = nums.Where(n => n % 2 == 0).Select(n => n * 10).ToList();
Console.WriteLine(string.Join(", ", evens)); // 输出: 20, 40, 60`

const outputWhyLambda = `2, 4, 6
2, 4, 6
2, 4, 6
20, 40, 60`

const codeSyntax = `using System;
using System.Collections.Generic;
using System.Linq;

// 没有参数
Action hello = () => Console.WriteLine("Hello Lambda");
hello();

// 单个参数：可省略括号和参数类型
Func<int, int> square = x => x * x;

// 多个参数：括号不能省，参数类型可推断
Func<int, int, int> max = (a, b) => a > b ? a : b;

// 显式指定参数类型（重载导致无法推断时使用）
Func<string, int, string> repeat =
    (string s, int times) => string.Concat(Enumerable.Repeat(s, times));

// 语句 Lambda：花括号内可以写 if / 局部变量 / return
Func<int, string> classify = n =>
{
    if (n < 0) return "负数";
    if (n == 0) return "零";
    return $"正数({n})";
};

// 丢弃不需要的参数
Func<int, int, int> takeFirst = (first, _) => first;

Console.WriteLine($"square(5) = {square(5)}");          // 输出: square(5) = 25
Console.WriteLine($"max(3, 7) = {max(3, 7)}");          // 输出: max(3, 7) = 7
Console.WriteLine($"repeat = {repeat("ab", 3)}");       // 输出: repeat = ababab
Console.WriteLine($"classify(-5) = {classify(-5)}");    // 输出: classify(-5) = 负数
Console.WriteLine($"classify(0) = {classify(0)}");      // 输出: classify(0) = 零
Console.WriteLine($"classify(9) = {classify(9)}");      // 输出: classify(9) = 正数(9)
Console.WriteLine($"takeFirst(1, 2) = {takeFirst(1, 2)}"); // 输出: takeFirst(1, 2) = 1`

const outputSyntax = `Hello Lambda
square(5) = 25
max(3, 7) = 7
repeat = ababab
classify(-5) = 负数
classify(0) = 零
classify(9) = 正数(9)
takeFirst(1, 2) = 1`

const codeBuiltinDelegates = `using System;
using System.Collections.Generic;

// Func<T, TResult>：有返回值（最多 16 个输入参数）
Func<int, int, int> add = (a, b) => a + b;
Func<string, int> length = s => s.Length;

// Action<T>：无返回值
Action<string> log = message => Console.WriteLine($"[INFO] {message}");
Action noArgs = () => Console.WriteLine("无参数 Action 被调用");

// Predicate<T>：接收一个参数、返回 bool 的专用委托
Predicate<int> isPositive = n => n > 0;

// 自定义高阶方法：把“判断规则”作为参数传入
static List<T> Filter<T>(List<T> source, Predicate<T> match)
{
    var result = new List<T>();
    foreach (var item in source)
    {
        if (match(item)) result.Add(item);
    }
    return result;
}

string word = "hello";
Console.WriteLine($"add(3, 4) = {add(3, 4)}");           // 输出: add(3, 4) = 7
Console.WriteLine($"length({word}) = {length(word)}"); // 输出: length(hello) = 5
log("服务启动完成");                                   // 输出: [INFO] 服务启动完成
noArgs();                                              // 输出: 无参数 Action 被调用

var nums = new List<int> { -2, 0, 5, -7, 9 };
var positives = Filter(nums, isPositive);
Console.WriteLine($"正数: {string.Join(", ", positives)}"); // 输出: 正数: 5, 9

// 注意：Predicate<T> 变量不能直接传给 LINQ 的 Where（需要 Func<T, bool>）
// var bad = nums.Where(isPositive); // 编译错误 CS1503
var viaWrap = nums.Where(n => isPositive(n)).ToList();
Console.WriteLine($"wrap 后同样可用: {string.Join(", ", viaWrap)}"); // 输出: wrap 后同样可用: 5, 9`

const outputBuiltinDelegates = `add(3, 4) = 7
length(hello) = 5
[INFO] 服务启动完成
无参数 Action 被调用
正数: 5, 9
wrap 后同样可用: 5, 9`

const codeClosure = `using System;
using System.Collections.Generic;
using System.Linq;

// 返回一个“每次调用都 +1”的计数器
static Func<int> MakeCounter()
{
    int count = 0;          // 被闭包捕获 → 提升为隐藏类的字段
    return () => ++count;   // 每次调用读写同一个 count
}

var counterA = MakeCounter();
var counterB = MakeCounter();

Console.WriteLine(counterA()); // 输出: 1
Console.WriteLine(counterA()); // 输出: 2
Console.WriteLine(counterB()); // 输出: 1（独立闭包，互不影响）

// 闭包与外部共享同一个变量
int total = 0;
Action<int> addToTotal = x => total += x;
addToTotal(10);
addToTotal(5);
Console.WriteLine($"total = {total}"); // 输出: total = 15

// 工厂方法：把每次迭代的值作为参数传入，每个闭包绑定自己的参数
static Func<int> Constant(int value) => () => value;

var snapshots = new List<Func<int>>();
for (int i = 0; i < 3; i++)
{
    snapshots.Add(Constant(i));
}
Console.WriteLine(string.Join(", ", snapshots.Select(f => f()))); // 输出: 0, 1, 2`

const outputClosure = `1
2
1
total = 15
0, 1, 2`

const codeLoopTrap = `using System;
using System.Collections.Generic;
using System.Linq;

// ❌ 经典陷阱：for 循环变量 i 在整个循环中只有一份
var broken = new List<Func<int>>();
for (int i = 0; i < 3; i++)
{
    broken.Add(() => i);
}
Console.WriteLine("for 直接捕获 i -> " + string.Join(", ", broken.Select(f => f())));
// 输出: for 直接捕获 i -> 3, 3, 3

// ✅ 修复 1：循环体内复制一份局部变量（每次迭代新建一个变量）
var fixed1 = new List<Func<int>>();
for (int i = 0; i < 3; i++)
{
    int copy = i;
    fixed1.Add(() => copy);
}
Console.WriteLine("复制局部变量 -> " + string.Join(", ", fixed1.Select(f => f())));
// 输出: 复制局部变量 -> 0, 1, 2

// ✅ 修复 2：foreach 的迭代变量从 C# 5 起“每次迭代独立”
var fixed2 = new List<Func<int>>();
foreach (var n in new[] { 0, 1, 2 })
{
    fixed2.Add(() => n);
}
Console.WriteLine("foreach 迭代变量 -> " + string.Join(", ", fixed2.Select(f => f())));
// 输出: foreach 迭代变量 -> 0, 1, 2

// ✅ 修复 3：static lambda 在编译期直接禁止捕获外部变量
// var invalid = new List<Func<int>>();
// for (int i = 0; i < 3; i++)
//     invalid.Add(static () => i); // 编译错误 CS8820：static lambda 不能引用 i`

const outputLoopTrap = `for 直接捕获 i -> 3, 3, 3
复制局部变量 -> 0, 1, 2
foreach 迭代变量 -> 0, 1, 2`

const codeStaticLambda = `using System;
using System.Collections.Generic;
using System.Linq;

static int Apply(Func<int, int> f, int x) => f(x);

// 无捕获 / static lambda：不产生闭包对象，委托可被编译器缓存复用
Func<int, int> doubleIt = static x => x * 2;
Func<int, int> tripleIt = static x => x * 3;
Console.WriteLine(Apply(doubleIt, 10)); // 输出: 20
Console.WriteLine(Apply(tripleIt, 10)); // 输出: 30

// 捕获外部变量：编译器生成闭包对象来保存 offset
int offset = 100;
Func<int, int> addOffset = x => x + offset;
Console.WriteLine(addOffset(5)); // 输出: 105

// 捕获的是变量：闭包外修改 offset，闭包内读到的也跟着变
offset = 200;
Console.WriteLine(addOffset(5)); // 输出: 205

// 无捕获的场景：数组平方直接用 static lambda，避免任何闭包对象
var squares = new[] { 1, 2, 3, 4, 5 }.Select(static n => n * n).ToList();
Console.WriteLine(string.Join(", ", squares)); // 输出: 1, 4, 9, 16, 25

// 把委托缓存到静态字段，避免每次调用都重新创建
static class Ops
{
    public static readonly Func<int, int> Square = static x => x * x;
}

Console.WriteLine(Ops.Square(6)); // 输出: 36`

const outputStaticLambda = `20
30
105
205
1, 4, 9, 16, 25
36`

const codeExpressionTree = `using System;
using System.Linq.Expressions;

// 普通 Lambda → 可执行委托
Func<int, bool> func = n => n > 2 && n < 10;
Console.WriteLine(func(5)); // 输出: True

// 表达式树 → 描述 Lambda 结构的对象树，可在运行时检查
Expression<Func<int, bool>> expr = n => n > 2 && n < 10;

Console.WriteLine(expr); // 输出: n => ((n > 2) AndAlso (n < 10))

var andAlso = (BinaryExpression)expr.Body;
var lessThan = (BinaryExpression)andAlso.Right;
Console.WriteLine($"根运算: {andAlso.NodeType}");   // 输出: 根运算: AndAlso
Console.WriteLine($"右侧常量: {lessThan.Right}");   // 输出: 右侧常量: 10

// 编译后执行（有成本，实际项目中应缓存编译结果）
var compiled = expr.Compile();
Console.WriteLine(compiled(5));  // 输出: True
Console.WriteLine(compiled(12)); // 输出: False

// ❌ 语句 Lambda 不能转成表达式树：
// Expression<Func<int, int>> bad = x => { return x + 1; }; // 编译错误 CS0834`

const outputExpressionTree = `True
n => ((n > 2) AndAlso (n < 10))
根运算: AndAlso
右侧常量: 10
True
False`

const codeRealWorld = `using System;
using System.Collections.Generic;
using System.Linq;

record Player(string Name, int Level, int Gold);

var players = new List<Player>
{
    new("亚瑟", 12, 350),
    new("露娜", 18, 120),
    new("凯", 8, 900),
    new("瑶", 15, 0),
};

// ① LINQ：Where / OrderByDescending / Select 都接收 Lambda
//    此时只是搭建管道，尚未执行（延迟执行）
var report = players
    .Where(static p => p.Level >= 10)
    .OrderByDescending(static p => p.Gold)
    .Select(static p => $"{p.Name}(Lv.{p.Level}, 金币:{p.Gold})");

// 开始枚举时才真正执行各个 Lambda
Console.WriteLine("高等级玩家：" + string.Join(" | ", report));

// ② 回调：把“排序规则”和“逐个处理”作为 Lambda 传入
static void SortAndRun(List<Player> list, Comparison<Player> compare, Action<Player> onEach)
{
    list.Sort(compare);
    foreach (var p in list) onEach(p);
}

Console.WriteLine("按等级升序：");
SortAndRun(players,
    static (a, b) => a.Level.CompareTo(b.Level),
    static p => Console.WriteLine($"  {p.Name} Lv.{p.Level}"));

// ③ 事件：Lambda 订阅事件；要留变量才能取消订阅
var shop = new Shop();
Action<string, int> onSold = static (item, price) =>
    Console.WriteLine($"[通知] 售出 {item}，收入 {price} 金币");

shop.OnSold += onSold;
shop.Sell("生命药水", 50);
shop.Sell("魔法卷轴", 120);

shop.OnSold -= onSold;   // 用同一个委托实例取消订阅
shop.Sell("铁剑", 80);   // 已取消，不再打印通知

class Shop
{
    public event Action<string, int>? OnSold;

    public void Sell(string item, int price)
    {
        Console.WriteLine($"[商店] 交易：{item} +{price} 金币");
        OnSold?.Invoke(item, price);
    }
}`

const outputRealWorld = `高等级玩家：亚瑟(Lv.12, 金币:350) | 露娜(Lv.18, 金币:120) | 瑶(Lv.15, 金币:0)
按等级升序：
  凯 Lv.8
  亚瑟 Lv.12
  瑶 Lv.15
  露娜 Lv.18
[商店] 交易：生命药水 +50 金币
[通知] 售出 生命药水，收入 50 金币
[商店] 交易：魔法卷轴 +120 金币
[通知] 售出 魔法卷轴，收入 120 金币
[商店] 交易：铁剑 +80 金币`
</script>

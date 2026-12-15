<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">✨ C# 10-13 新特性</h1>
          <p class="text-sm text-slate-500 mt-1">file-scoped namespace · global using · record struct · required / init · 原始字符串 · 集合表达式 · 列表模式 · 泛型 math · 主构造函数 · params 集合</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第1节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么关注现代 C# -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么必须跟上现代 C#
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 从 2020 年起保持<strong>每年一个主版本</strong>的节奏：C# 10（.NET 6）、C# 11（.NET 7）、C# 12（.NET 8）、C# 13（.NET 9）。和早期「几年憋一个大版本」不同，现在每个版本都是<strong>一批小而实用的语法糖 + 少量类型系统能力</strong>。你会在面试、开源项目、ASP.NET Core 9、.NET 9 官方模板里天天见到这些写法——不认识它们，读别人的代码就像看天书；会用它们，代码量能砍掉三分之一，类型安全还更高。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">版本</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代表特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么痛点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">C# 10</td>
                <td class="px-4 py-2 border border-slate-200">文件范围命名空间、global using、record struct、隐式 using</td>
                <td class="px-4 py-2 border border-slate-200">样板代码太多，每个文件都重复 using 和缩进</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">C# 11</td>
                <td class="px-4 py-2 border border-slate-200">required、原始字符串字面量、列表模式、UTF-8 字面量、静态抽象成员、泛型 math</td>
                <td class="px-4 py-2 border border-slate-200">对象初始化缺校验、JSON/正则转义地狱、泛型算不了数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">C# 12</td>
                <td class="px-4 py-2 border border-slate-200">主构造函数、集合表达式、默认 Lambda 参数、任意类型别名、内联数组</td>
                <td class="px-4 py-2 border border-slate-200">构造函数样板、<code class="bg-slate-100 px-1 rounded text-xs font-mono">new int[] { 1, 2, 3 }</code> 冗长</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">C# 13</td>
                <td class="px-4 py-2 border border-slate-200">params 集合、新 Lock 类型、ref struct 实现接口、partial 属性</td>
                <td class="px-4 py-2 border border-slate-200">可变参数只能传数组、锁性能、Span 与抽象解耦</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          现代 C# 的年度节奏就像 JS 从 ES2015 之后每年发一版（ES2016 → ES2024）：语法糖越来越多、代码越来越短。如果你写过 TS，<code>record</code> 类似 <code>readonly</code> 数据类、<code>required</code> 像强制字段的 interface + 运行时校验、集合表达式 <code>[1, 2, 3]</code> 就是数组字面量回归。差别是 C# 的很多特性是<strong>编译期 + 运行时双保障</strong>，而不是纯编译期。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>这些新特性绝大多数是<strong>编译期语法糖</strong>，生成的 IL 与旧写法几乎一致，不会让程序变慢；但部分特性（如 <code class="bg-blue-100 px-1 rounded text-xs font-mono">required</code>、索引/范围）依赖运行时特性或编译器合成的 attribute，目标框架太老（如 netstandard2.0）时需要手动补 polyfill。先看 csproj 的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">&lt;TargetFramework&gt;</code> 和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">&lt;LangVersion&gt;</code> 再决定用哪些。</p>
        </aside>
      </section>

      <!-- 2. 文件范围命名空间与 global using -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          C# 10：file-scoped namespace 与 global using
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          老项目里每个文件都长这样：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">namespace X { class A { ... } }</code>，大括号把整个文件包起来，所有代码被迫缩进一级。C# 10 的<strong>文件范围命名空间</strong>允许用分号结束命名空间声明，后面所有类型都属于它，文件立刻「扁」了一级。配合<strong>全局 using</strong>，把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Linq</code> 等写到一处，项目里几十个文件不再重复抄写。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeNamespaceOld" title="OrderService.cs（旧写法）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="codeNamespaceNew" title="OrderService.cs（新写法）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="codeGlobalUsing" title="GlobalUsings.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>一个文件只能用一种方式</strong>：文件范围命名空间不能再嵌套普通命名空间块；同一项目不同文件可以混用，方便渐进迁移。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>global using 只能在 using 指令出现的位置</strong>（文件顶部或 global using 文件里），且必须在普通 using 之前；可以用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">global using static</code> 和 <code class="bg-slate-100 px-1 rounded text-xs font-mono">global using X = Y;</code> 别名。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>ImplicitUsings</strong> 是 SDK 自动帮你生成 global using 的功能（控制台项目默认开启），不是同一件事但目的一致：减少文件顶部噪音。</span>
          </li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code>namespace</code> 对应 Go 的 <code>package</code> 归属；Go 每个 .go 文件顶部都要写 <code>import "fmt"</code>，C# 以前每个文件都要写 <code>using System;</code>。<code>global using</code> 相当于 Go 项目里把公共依赖收敛到 <code>internal/</code> 包的统一入口——差别在于 Go 的 import 永远逐文件显式、按包隔离，而 C# 的 global using 对整个编译项目全局生效，一旦冲突要小心同名类型（如 <code>System.Timers.Timer</code> vs <code>System.Threading.Timer</code>）。
          </p>
        </aside>
      </section>

      <!-- 3. record struct / required / init / 原始字符串 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          record struct、required / init 与原始字符串
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 9 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code> 只有引用类型版本，创建一个小点、一个范围就要堆分配。C# 10 补上<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record struct</code></strong>：值类型、自动生成相等性、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">with</code>，游戏里的坐标、颜色、区间最合适。C# 11 的 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">required</code></strong> 让对象初始化器「必须赋值」，<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">init</code></strong> 保证赋值只发生在初始化阶段；<strong>原始字符串字面量</strong>用三个引号包住 JSON、SQL、XML，再也不用写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">\"</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRequired" title="OrderModels.cs" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code>required</code> 像快递下单页面的「必填项」——不填根本提交不了（编译期报错）；<code>init</code> 像签收后封箱——下单时能填，之后谁也别改；<code>record struct</code> 则像一张打印好的名片：按<strong>内容</strong>比较两盒名片是否一样（值相等），而不是比较它们是不是同一盒（引用相等）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code>required</code> 只是把「必须初始化」提前到编译期，不做非空校验。<code>new Order { Id = null! }</code> 依然能绕过它（<code>!</code> 告诉编译器「我保证非空」）。真正的业务校验（如金额必须大于 0）还是要在构造函数或工厂方法里做。另外，<code>required</code> 对 <code>init</code> / <code>set</code> 属性有效，不能标在字段上。</p>
        </aside>
      </section>

      <!-- 4. 示例 1 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          示例 1：现代语法初体验（可运行）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把上面几个特性放进一个完整程序：文件范围命名空间、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record struct</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">with</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">required</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">init</code>、原始字符串、默认 Lambda 参数。新建控制台项目后直接替换 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code> 即可运行。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample1" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample1" title="📟 Terminal" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译时：<code>required</code> 被编译器检查，<code>new Order { Amount = 1 }</code> 直接报错 CS9035，不会生成 IL 检查。</li>
          <li>运行时：<code>new Point(3, 4)</code> 在栈上（或内联进外层对象）构造，零堆分配；<code>with { X = 10 }</code> 生成新值，原 <code>p</code> 不变。</li>
          <li>原始字符串里的换行和缩进在编译期按「结束三引号所在列的缩进」自动剥离，得到干净的 JSON 文本。</li>
          <li>默认 Lambda 参数在编译期被翻译成普通静态方法参数的默认值，调用时省略即用默认。</li>
        </ol>
      </section>

      <!-- 5. 列表模式与默认 Lambda 参数 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          C# 11 列表模式 + C# 12 默认 Lambda 参数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>列表模式（list pattern）</strong>让你用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[1, 2, .. var rest]</code> 这样的「形状」去匹配数组、<code>List&lt;T&gt;</code>、<code>Span&lt;T&gt;</code>，并顺手把元素捕获成变量。它和属性模式、类型模式、关系模式可以自由组合，写协议拆包、命令分发比一串 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (arr.Length == ... &amp;&amp; arr[0] == ...)</code> 清晰得多。<strong>默认 Lambda 参数</strong>则补上了 C# 一直以来的小缺口：Lambda 现在可以写默认值，写小工具函数不用再专门开一个方法。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePattern" title="Patterns.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>切片模式 <code class="bg-slate-100 px-1 rounded text-xs font-mono">..</code></strong> 可以出现在任意位置：开头 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[.., var last]</code>、中间 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[var first, .. var mid, var last]</code>、也可以不带变量只表示「任意个」<code class="bg-slate-100 px-1 rounded text-xs font-mono">[1, ..]</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>捕获变量 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.. var rest</code></strong> 的类型是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code>（零分配切片），只能用于 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Span</code> 友好位置，不能存进字段或跨 await。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>默认 Lambda 参数</strong>必须是末尾连续参数，且默认值必须是编译期常量（不能是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">DateTime.Now</code>）。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>列表模式按<strong>从上到下</strong>短路匹配，范围宽的模式放前面会把后面的分支全部「吃掉」：<code>[.., 5]</code> 写在 <code>[1, ..]</code> 前面，那 <code>[1, 5]</code> 会先命中前者。和 <code>switch</code> 的 <code>case</code> 一样，务必<strong>从具体到宽泛</strong>排列。</p>
        </aside>
      </section>

      <!-- 6. abstract 静态成员与泛型 math -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          C# 11：abstract 静态成员与泛型 math
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 11 允许<strong>接口声明静态抽象成员</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static abstract</code>），实现类必须提供对应的静态成员。这看起来很小，实际解锁了<strong>泛型 math</strong>：标准库把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">double</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">decimal</code> 等数值类型都标记成实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">INumber&lt;T&gt;</code>，于是你可以写一个泛型方法，里面直接用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">+</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T.Zero</code>，编译器会为每个具体类型生成专门代码。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeGenericMath" title="MathDemo.cs" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          泛型 math 对应 Go 1.18+ 的泛型约束 <code>~int | ~float64</code> 或 <code>constraints.Ordered</code>——Go 靠约束里联合类型 + 内建运算符来「按类型生成代码」；C# 走得更远：把运算符和 <code>Zero</code>、<code>One</code> 等静态成员抽象成接口 <code>INumber&lt;T&gt;</code>，连 <code>decimal</code> 这种高精度类型也能纳入同一套泛型算法，而且接口可以由第三方类型自己实现。Go 则要求类型底层是内建数值类型。
          </p>
        </aside>
      </section>

      <!-- 7. 示例 2 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          示例 2：列表模式 + 静态抽象 + 泛型 math + 主构造函数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这个例子把 C# 11/12 的核心能力串起来：用<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static abstract</code> 接口定义图形契约，用<strong>主构造函数</strong>（C# 12）省掉字段声明，用<strong>集合表达式</strong> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[1, 2, 3]</code> 初始化数组和 Span，用<strong>列表模式</strong>做形状分类，用<strong>泛型 math</strong> 写一份求和代码。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample2" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample2" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Classify([1, 2, 3, 4, 5])</code> 一行：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[1, 2, 3, 4, 5]</code> 本身没有「自然类型」，但因为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Classify</code> 的参数类型是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[]</code>，编译器做了<strong>目标类型推导</strong>，自动生成数组。这就是集合表达式与旧写法最大的区别——它必须「知道目标类型」。
        </p>
      </section>

      <!-- 8. C# 12 主构造函数 / 集合表达式 / 别名 / 内联数组 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          C# 12：主构造函数、集合表达式、类型别名、内联数组
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>主构造函数（primary constructor）</strong>把依赖直接写在类名后面，省掉 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">private readonly IXxx _xxx; public Ctor(IXxx xxx) { _xxx = xxx; }</code> 五件套。注意它和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code> 的主构造函数<strong>不是一回事</strong>：普通类的参数只活在类体作用域里，不会自动变成公共属性，也不参与相等性比较。<strong>集合表达式</strong>统一了数组、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 的初始化写法，还支持 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">..</code> 展开。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePrimaryCtor" title="PrimaryCtorDemo.cs" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeCollectionExpr" title="CollectionExprDemo.cs" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          主构造函数就像 TypeScript 的构造函数参数属性 <code>constructor(private readonly db: DB) {}</code>——不用先声明字段再在构造函数里赋值。集合表达式 <code>[1, 2, 3]</code> 则像 JS 数组字面量终于反哺回强类型世界：TS 里 <code>const xs: number[] = [1, 2, 3]</code> 一直都有，C# 以前要写 <code>new[] { 1, 2, 3 }</code> 或 <code>new List&lt;int&gt; { 1, 2, 3 }</code>；现在类型由左边决定，右边统一用方括号，还支持 <code>[0, ...head, 99]</code> 这种展开（对应 JS 的 <code>[0, ...head, 99]</code>）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>集合表达式不能写 <code>var xs = [1, 2, 3];</code>——<code>[1, 2, 3]</code> 没有自然类型，编译器会报 CS9176「集合表达式没有目标类型」。必须显式指定左边类型（<code>int[] xs</code>、<code>List&lt;int&gt; xs</code>、<code>ReadOnlySpan&lt;int&gt; xs</code>）或作为已知参数类型的实参传递。另外，主构造函数参数<strong>没有</strong> <code>readonly</code> 语义，若被方法捕获且在构造后被修改，行为不像字段那么直观——要长期保存就立刻落到 <code>private readonly</code> 字段。</p>
        </aside>

        <div class="mb-4">
          <Code language="csharp" :code="codeInlineArray" title="InlineArrayDemo.cs" />
        </div>
      </section>

      <!-- 9. C# 13 亮点 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          C# 13 亮点：params 集合、新 Lock、ref struct 接口
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 13 的更新更偏「性能与抽象能力」：<strong>params 集合</strong>终于不再要求参数是数组，可以是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 等，调用方可以直接传 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 而不必 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToArray()</code>；<strong>新 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Lock</code></strong> 让 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 语句针对新类型走更轻量的实现；<strong>ref struct 可以实现接口</strong>，配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">allows ref struct</code> 约束，让高性能缓冲区也能参与泛型抽象。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCSharp13" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCSharp13" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 13 特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">旧做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">新写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">params 集合</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">params int[]</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">list.ToArray()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">params IEnumerable&lt;int&gt;</code> 直接吃 List</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">新 Lock</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">private readonly object _gate = new();</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">private readonly Lock _gate = new();</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">ref struct 接口</td>
                <td class="px-4 py-2 border border-slate-200">只能为每种 Span 写重载</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">where T : IBuffer, allows ref struct</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Threading.Lock</code> 在 .NET 9+ 才有对应类型；如果你的项目还在多目标 net8.0，写了 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Lock</code> 会找不到类型。升级包时记得同步 csproj 的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">TargetFramework</code> 与 <code class="bg-blue-100 px-1 rounded text-xs font-mono">LangVersion</code>。</p>
        </aside>
      </section>

      <!-- 10. 示例 3：实战 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          示例 3：实战——配置 + 订单折扣引擎
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把现代语法用到接近后端的场景：<strong>主构造函数注入依赖</strong>（替代一大坨构造函数样板）、<strong>原始字符串</strong>内嵌 JSON 配置、<strong>集合表达式</strong>声明规则表、<strong>record</strong> 表达规则对象、<strong>UTF-8 字面量</strong>避免网络发送时重复编码、<strong>params 集合</strong>写聚合工具方法。注意这个程序同时用到了 C# 11/12/13 的特性，建议目标框架用 .NET 9+。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample3" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample3" title="📟 Terminal" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>DiscountEngine</code> 用主构造函数接收 <code>rules</code> 和 <code>logger</code>，在字段初始化器里把规则物化成数组，避免每次请求遍历惰性序列。</li>
          <li><code>Apply</code> 查到规则后用 <code>rate</code> 计算折后价，并通过 <code>ILogger</code> 输出审计日志——这就是依赖注入在 C# 里的日常形态。</li>
          <li><code>Total(params IEnumerable&lt;int&gt;)</code>（C# 13）让调用方既能传散参数、数组、集合表达式，也能直接传 <code>List&lt;int&gt;</code> 而不产生拷贝。</li>
          <li><code>"ping"u8</code> 在编译期就生成 UTF-8 字节序列，写 Socket / 写响应体时直接拿 <code>ReadOnlySpan&lt;byte&gt;</code> 用，零转码。</li>
        </ol>
      </section>

      <!-- 11. 常见错误与最佳实践 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与最佳实践
        </h2>

        <div class="mb-4">
          <Code language="csharp" :code="codeMistakes" title="Mistakes.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>原始字符串字面量的缩进不是随便写的——编译器以<strong>结束三引号的缩进列</strong>为准，剥离所有内容行前相同数量的空白；如果某行内容缩进比结束三引号更少，会直接编译失败（CS8999 类错误）。结尾的三引号必须单独占一行（或紧跟在内容后但规则不同），写多行 JSON/SQL 时保持统一缩进最省心。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code>required</code> 不是运行时校验，<code>record</code> 的 <code>init</code> 属性也不是深度不可变——<code>record</code> 里若含 <code>List&lt;T&gt;</code> 或数组，集合内容仍可修改；集合表达式生成的数组一样可变。需要真正不可变集合时用 <code>System.Collections.Immutable</code> 或 <code>ReadOnlyMemory&lt;T&gt;</code> 封装。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          <br/>1. DTO / 事件 / API 请求响应模型优先用 <code>record</code> + <code>required</code> + <code>init</code>，把「必填」写进类型系统。
          <br/>2. csproj 统一打开 <code>&lt;Nullable&gt;enable&lt;/Nullable&gt;</code>、<code>&lt;ImplicitUsings&gt;enable&lt;/ImplicitUsings&gt;</code>、<code>&lt;LangVersion&gt;latest&lt;/LangVersion&gt;</code>，团队代码风格才一致。
          <br/>3. 大 JSON / SQL 用原始字符串，小拼接用插值字符串；不要为了「用新语法」强行改造老代码——把迁移拆成小 PR，每步跑通测试。
          <br/>4. 集合表达式比 <code>new List&lt;T&gt; { ... }</code> 更短，但记住它依赖目标类型；公共 API 参数类型写清楚，调用方才能享受简洁写法。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比（迁移视角）：</strong><br/>
          升级 C# 版本很像 Node 项目升 ECMAScript 版本：语法变短了，但旧代码不强制改、可以逐文件迁移（C# 的文件范围命名空间与旧 namespace 块可以混用，就像 ESM 与 CommonJS 可以混跑）。别一次性全仓 sed 替换——先改新文件 + 公共模型层，再顺手清理老文件最稳。
          </p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          📌 小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话记住</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">namespace X;</code></td><td class="px-4 py-2 border border-slate-200">分号结尾，少缩进一级（C# 10）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">global using</code></td><td class="px-4 py-2 border border-slate-200">项目级 using，集中声明一次（C# 10）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">record struct</code></td><td class="px-4 py-2 border border-slate-200">值类型版的 record，无堆分配（C# 10）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">required / init</code></td><td class="px-4 py-2 border border-slate-200">初始化必填 + 初始化后只读（C# 11）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">原始字符串 <code>"\"\"\""</code></td><td class="px-4 py-2 border border-slate-200">三引号包多行，不转义（C# 11）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">列表模式 <code>[1, .. var rest]</code></td><td class="px-4 py-2 border border-slate-200">按形状匹配集合，切片零分配（C# 11）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">静态抽象 + 泛型 math</td><td class="px-4 py-2 border border-slate-200">接口约束到 <code>INumber&lt;T&gt;</code>，一份代码算所有数值（C# 11）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">主构造函数</td><td class="px-4 py-2 border border-slate-200">类名后接参数，省掉构造函数样板（C# 12）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">集合表达式 <code>[1, 2, 3]</code></td><td class="px-4 py-2 border border-slate-200">统一初始化语法，必须有目标类型（C# 12）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">params 集合 / Lock</td><td class="px-4 py-2 border border-slate-200">可变参数支持 List 等集合；更轻的锁类型（C# 13）</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 leading-relaxed">
          C# 现代特性的主线是<strong>「把意图写进语法，让编译器替你检查」</strong>：<code>required</code> 把必填写进类型、集合表达式把初始化统一、泛型 math 把运算符抽象进接口。下一节我们进入 <code>Span&lt;T&gt;</code> 与 <code>Memory&lt;T&gt;</code>——如果说这些语法是让代码更短更安全，那么 Span 就是让 C# 在性能敏感路径上追平 C/C++ 和 Go slice 的关键工具。
        </p>
      </section>

      <footer class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-6-8-parallel-plinq'" text="← 上一节：Parallel 与 PLINQ" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-7-2-span-memory'" text="下一节：Span&lt;T&gt; 与 Memory&lt;T&gt; →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      </footer>
    </main>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么跟上现代 C#" },
  { id: "sec-2", name: "文件范围命名空间与 global using" },
  { id: "sec-3", name: "record struct / required / 原始字符串" },
  { id: "sec-4", name: "示例 1：现代语法初体验" },
  { id: "sec-5", name: "列表模式与默认 Lambda 参数" },
  { id: "sec-6", name: "abstract 静态成员与泛型 math" },
  { id: "sec-7", name: "示例 2：模式匹配 + 泛型数学" },
  { id: "sec-8", name: "C# 12 主构造函数与集合表达式" },
  { id: "sec-9", name: "C# 13 亮点" },
  { id: "sec-10", name: "示例 3：折扣引擎实战" },
  { id: "sec-11", name: "常见错误与最佳实践" },
  { id: "sec-12", name: "小结" },
]

const codeNamespaceOld = `// 旧写法（C# 9 及以前）：大括号包住整个文件，内容整体缩进一级
namespace MyApp.Services
{
    public class OrderService
    {
        public string Name => "OrderService";
    }
}`

const codeNamespaceNew = `// 新写法（C# 10+）：分号结束，文件其余部分直接写类
// 注意：一个文件只能有一个文件范围命名空间，不能和上面的块写法混在同一文件；
// 同一项目里不同文件可以混用两种写法，方便渐进迁移
namespace MyApp.Services;

public class OrderService
{
    public string Name => "OrderService";
}`

const codeGlobalUsing = `// GlobalUsings.cs —— 全局 using 通常集中放在项目根目录
global using System;
global using System.Collections.Generic;
global using System.Linq;
// 整个项目的 .cs 都能直接使用这些命名空间，无需逐文件重复 using

// 常见做法：csproj 里打开隐式 using，SDK 自动生成一整套 global using
// <PropertyGroup>
//   <TargetFramework>net9.0</TargetFramework>
//   <ImplicitUsings>enable</ImplicitUsings>
//   <Nullable>enable</Nullable>
//   <LangVersion>latest</LangVersion>
// </PropertyGroup>`

const codeRequired = `// 用法：对象初始化器必须给 required 成员赋值
var o = new OrderNew { Id = "A-1", Amount = 10m };
// var bad = new OrderNew { Amount = 10m };  // ❌ CS9035：缺少 required 成员 Id
Console.WriteLine(o.Id);   // A-1

// 原始字符串字面量（C# 11）：三引号，内容原样保留，无需转义
var sql = """
    SELECT id, amount
    FROM orders
    WHERE status = 'PAID'
    """;
Console.WriteLine(sql);

// 旧写法：构造函数赋值 + 手写校验
public class OrderOld
{
    public string Id { get; }
    public decimal Amount { get; }

    public OrderOld(string id, decimal amount)
    {
        Id = id ?? throw new ArgumentNullException(nameof(id));
        Amount = amount;
    }
}

// 新写法（C# 11）：required + init，对象初始化器语法，编译期强制赋值
public class OrderNew
{
    public required string Id { get; init; }
    public decimal Amount { get; init; }
}

// record struct 与 record class 对比
public readonly record struct Point(int X, int Y);   // 值类型：栈/内联存储，无 GC 压力
public record PointRef(int X, int Y);                // 引用类型：堆分配，可继承`

const codeExample1 = `using System;

namespace ModernCSharp.Demo;   // C# 10：文件范围命名空间

// record struct（C# 10）：值类型、自动相等性、自带 ToString
public readonly record struct Point(int X, int Y);

public record Order
{
    public required string Id { get; init; }   // C# 11 required：初始化器必须赋值
    public decimal Amount { get; init; }
    public string? Note { get; init; }         // 可空引用类型：可以不赋值
}

public static class Program
{
    public static void Main()
    {
        var p = new Point(3, 4);
        Console.WriteLine(p);              // Point { X = 3, Y = 4 }

        var p2 = p with { X = 10 };        // with：基于原值复制并修改
        Console.WriteLine(p2);             // Point { X = 10, Y = 4 }

        var order = new Order { Id = "ORD-001", Amount = 99.5m };
        Console.WriteLine($"{order.Id}: {order.Amount}"); // ORD-001: 99.5
        // order.Amount = 1;               // ❌ 编译错误：init 属性初始化后只读

        // 原始字符串字面量（C# 11）：三个引号，内容原样保留，不用转义引号
        var json = """
            {
              "event": "order.created",
              "id": "ORD-001",
              "amount": 99.5
            }
            """;
        Console.WriteLine(json);

        // 默认 Lambda 参数（C# 12）
        var greet = (string name, string prefix = "Hello") => $"{prefix}, {name}!";
        Console.WriteLine(greet("C#"));          // Hello, C#!
        Console.WriteLine(greet("C#", "Hi"));    // Hi, C#!
    }
}`

const outputExample1 = `$ dotnet run
Point { X = 3, Y = 4 }
Point { X = 10, Y = 4 }
ORD-001: 99.5
{
  "event": "order.created",
  "id": "ORD-001",
  "amount": 99.5
}
Hello, C#!
Hi, C#!`

const codePattern = `int[] order = [10, 20, 30];

string result = order switch
{
    [] => "空",
    [var a, var b] => $"恰好两个：{a},{b}",
    [var first, .., var last] => $"首={first} 尾={last} 长度={order.Length}",
    _ => "其他",
};
Console.WriteLine(result);   // 首=10 尾=30 长度=3

// 列表模式可配合类型、关系、属性模式组合
object[] row = ["VIP", 3, 199.5m];
if (row is [string level, int count, decimal total] && count > 0)
{
    Console.WriteLine($"等级 {level}，{count} 件，共 {total}"); // 等级 VIP，3 件，共 199.5
}

// 默认 Lambda 参数（C# 12）
var format = (decimal amount, string currency = "CNY") => $"{amount:F2} {currency}";
Console.WriteLine(format(12.5m));            // 12.50 CNY
Console.WriteLine(format(12.5m, "USD"));     // 12.50 USD`

const codeGenericMath = `using System.Numerics;

// 旧写法：每个数值类型复制一份方法（或装箱 + Convert.ToDouble 丢精度）
static int SumInt(int[] xs) { int s = 0; foreach (var x in xs) s += x; return s; }
static double SumDouble(double[] xs) { double s = 0; foreach (var x in xs) s += x; return s; }

// 新写法（C# 11）：约束到 INumber<T>，一份代码覆盖所有数值类型
static T Sum<T>(ReadOnlySpan<T> values) where T : INumber<T>
{
    T total = T.Zero;                    // 静态抽象成员：每个 T 自带 Zero
    foreach (T v in values)
    {
        total += v;                      // 运算符由 INumber<T> 约束提供
    }
    return total;
}

// 自己实现静态抽象接口：每个图形自带静态元数据
static string Label<T>() where T : IShape => T.Kind;   // 通过泛型约束访问静态成员

Console.WriteLine(SumInt([1, 2, 3]));               // 6
Console.WriteLine(SumDouble([1.5, 2.5]));           // 4
Console.WriteLine(Sum<int>([1, 2, 3, 4]));          // 10
Console.WriteLine(Sum<double>([1.5, 2.5]));         // 4
Console.WriteLine(Sum<decimal>([1.1m, 2.2m]));      // 3.3
Console.WriteLine(Label<Circle>());                 // Circle

public interface IShape
{
    static abstract string Kind { get; }
    double Area();
}

public sealed class Circle(double r) : IShape
{
    public static string Kind => "Circle";
    public double Area() => Math.PI * r * r;
}`

const codeExample2 = `using System;
using System.Numerics;

// C# 11：接口可以声明静态抽象成员，实现类必须提供
public interface IShape
{
    static abstract string Kind { get; }
    double Area();
}

// C# 12：主构造函数直接写在类名后，省掉字段和构造函数
public sealed class Circle(double radius) : IShape
{
    public static string Kind => "Circle";
    public double Area() => Math.PI * radius * radius;
}

public sealed class Square(double side) : IShape
{
    public static string Kind => "Square";
    public double Area() => side * side;
}

public static class Program
{
    // C# 11 泛型 math：约束到 INumber<T>，一份代码吃遍 int/long/double/decimal
    public static T Sum<T>(ReadOnlySpan<T> values) where T : INumber<T>
    {
        T total = T.Zero;
        foreach (T v in values)
        {
            total += v;
        }
        return total;
    }

    // 通过泛型约束同时拿到静态成员 T.Kind 和实例方法 shape.Area()
    public static string Describe<T>(T shape) where T : IShape
        => $"{T.Kind} 面积 = {shape.Area():F2}";

    public static void Main()
    {
        // C# 11 列表模式 + C# 12 集合表达式
        Console.WriteLine(Classify([1, 2, 3, 4, 5])); // 以 1 开头，后面还有 4 个
        Console.WriteLine(Classify([9, 8]));          // 普通数组，长度 2
        Console.WriteLine(Classify([]));              // 空数组
        Console.WriteLine(Classify([0, 1, 2, 3, 4, 5])); // 以 5 结尾

        // 集合表达式支持 .. 展开
        int[] head = [1, 2];
        int[] merged = [0, .. head, 3];
        Console.WriteLine(string.Join(",", merged));  // 0,1,2,3

        // 泛型 math：同一方法处理不同数值类型
        Console.WriteLine(Sum<int>([1, 2, 3, 4]));    // 10
        Console.WriteLine(Sum<double>([1.5, 2.5]));   // 4
        Console.WriteLine(Sum<decimal>([1.1m, 2.2m])); // 3.3

        // 静态抽象成员 + 主构造函数
        Console.WriteLine(Describe(new Circle(2)));   // Circle 面积 = 12.57
        Console.WriteLine(Describe(new Square(3)));   // Square 面积 = 9.00
    }

    private static string Classify(int[] xs) => xs switch
    {
        [] => "空数组",
        [var only] => $"只有一个元素：{only}",
        [1, .. var rest] => $"以 1 开头，后面还有 {rest.Length} 个",
        [.., 5] => "以 5 结尾",
        _ => $"普通数组，长度 {xs.Length}",
    };
}`

const outputExample2 = `$ dotnet run
以 1 开头，后面还有 4 个
普通数组，长度 2
空数组
以 5 结尾
0,1,2,3
10
4
3.3
Circle 面积 = 12.57
Square 面积 = 9.00`

const codePrimaryCtor = `// C# 12 类型别名：任意类型都能起别名（含元组、数组、泛型），需写在文件顶部
using OrderMap = System.Collections.Generic.Dictionary<string, decimal>;
using Point = (int X, int Y);

// C# 12 主构造函数：参数作用域覆盖整个类体（字段初始化器、方法、属性）
public class UserRepository(string connectionString, Action<string> log)
{
    private readonly string _conn = connectionString; // ✅ 可用于字段初始化

    public void Save(string name)
    {
        log($"保存 {name} 到 {_conn}");                // ✅ logger 参数被捕获进方法
    }
}

// ⚠️ 主构造函数参数不是真正的字段：
// - 不能写 public/readonly 修饰符
// - 不能用 this.connectionString
// - 需要对外暴露时自己落成属性：
public class Config(string env)
{
    public string Env { get; } = env;
}

// record 的主构造函数是另一回事：自动生成同名公共属性、相等性、with
public record User(string Name, int Age);

// 别名的用法：
// OrderMap totals = new();
// Point p = (1, 2);`

const codeCollectionExpr = `// 集合表达式（C# 12）：左边目标类型决定右边生成什么
int[] a = [1, 2, 3];                          // 数组
List<string> names = ["alice", "bob"];        // List<string>
ReadOnlySpan<int> span = [4, 5, 6];           // Span（可能走栈上）
IEnumerable<int> seq = [7, 8];                // 序列

// .. 展开：把已有集合摊平进来
int[] prefix = [1, 2];
int[] all = [0, .. prefix, 3, 4];             // 0,1,2,3,4
List<int> list = [.. all, 99];                // List 也能展开
Console.WriteLine(string.Join(",", list));    // 0,1,2,3,4,99

// ❌ 错误：没有目标类型
// var bad = [1, 2, 3];                       // CS9176：集合表达式没有目标类型
// ✅ 修正：写清类型或作为已知参数传参
var ok = new[] { 1, 2, 3 };                   // 旧写法仍可用`

const codeInlineArray = `var buffer = new FourInts();
buffer[0] = 10;
buffer[1] = 20;
buffer[2] = 30;
buffer[3] = 40;
for (int i = 0; i < 4; i++)
{
    Console.Write(buffer[i] + " ");   // 10 20 30 40
}
Console.WriteLine();

// C# 12 内联数组：给自定义结构体一块连续内联内存
// 适合高性能场景（如替代小数组字段，减少堆分配），日常业务几乎用不到
[System.Runtime.CompilerServices.InlineArray(4)]
public struct FourInts
{
    private int _first;   // 只声明一个元素，编译器按内联 4 个展开
}`

const codeCSharp13 = `using System.Collections.Generic;
using System.Linq;
using System.Threading;

// —— 1. params 集合（C# 13）：不再局限于数组 ——
static int SumNew(params IEnumerable<int> nums) => nums.Sum();

static int SumFast(params ReadOnlySpan<int> nums)
{
    int total = 0;
    foreach (int n in nums) total += n;
    return total;
}

Console.WriteLine(SumNew(1, 2, 3));                    // 6 （逐个展开）
Console.WriteLine(SumNew([4, 5, 6]));                  // 15（集合表达式）
Console.WriteLine(SumNew(new List<int> { 7, 8 }));     // 15（List 直接传入）
Console.WriteLine(SumFast(1, 2, 3, 4));                // 10（完全不分配）

// —— 2. 新 Lock 类型（C# 13）：比 lock (object) 更轻 ——
var gate = new Lock();
int counter = 0;
lock (gate)
{
    counter++;
}
Console.WriteLine(counter);                            // 1

// —— 3. ref struct 实现接口 + allows ref struct（C# 13）——
static int ReadLength<T>(T buffer) where T : IBufferWriterLike, allows ref struct
    => buffer.Length;

var small = new SmallBuffer { Length = 8 };
Console.WriteLine(ReadLength(small));                  // 8

public interface IBufferWriterLike
{
    int Length { get; }
}

public ref struct SmallBuffer : IBufferWriterLike
{
    public int Length { get; set; }
}`

const outputCSharp13 = `$ dotnet run
6
15
15
10
1
8`

const codeExample3 = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

public interface ILogger { void Info(string msg); }

public sealed class ConsoleLogger : ILogger
{
    public void Info(string msg) => Console.WriteLine($"[INFO] {msg}");
}

public sealed record DiscountRule(string Code, string[] Prefixes, decimal Rate);

// C# 12 主构造函数：依赖直接写在类名后，省掉字段 + 构造函数样板
public sealed class DiscountEngine(IEnumerable<DiscountRule> rules, ILogger logger)
{
    private readonly DiscountRule[] _rules = rules.ToArray(); // 参数可用于字段初始化

    public decimal Apply(string couponCode, decimal amount)
    {
        var rule = _rules.FirstOrDefault(r => r.Code == couponCode);
        if (rule is null) return amount;

        decimal discounted = amount * (1m - rule.Rate);
        logger.Info($"优惠券 {couponCode} 减免 {rule.Rate * 100:F0}%，{amount} -> {discounted}");
        return discounted;
    }

    public bool Matches(string orderNo)
        => _rules.Any(r => r.Prefixes.Any(p => orderNo.StartsWith(p, StringComparison.Ordinal)));
}

public static class Program
{
    public static void Main()
    {
        // 原始字符串字面量（C# 11）：内嵌配置，引号无需转义
        var configJson = """
            {
              "rules": [
                { "code": "VIP", "prefixes": ["VIP-"], "rate": 0.20 },
                { "code": "GAME", "prefixes": ["G-", "GAME-"], "rate": 0.10 }
              ]
            }
            """;
        Console.WriteLine($"配置包含 VIP 规则：{configJson.Contains("VIP")}"); // True

        // 集合表达式 + record + 目标类型 new
        DiscountRule[] rules =
        [
            new("VIP", ["VIP-"], 0.20m),
            new("GAME", ["G-", "GAME-"], 0.10m),
            new("SUMMER", ["S-"], 0.05m),
        ];

        var engine = new DiscountEngine(rules, new ConsoleLogger());
        Console.WriteLine(engine.Apply("VIP", 200m));          // 160.00
        Console.WriteLine(engine.Apply("GAME", 100m));         // 90.00
        Console.WriteLine(engine.Apply("NONE", 100m));         // 100
        Console.WriteLine(engine.Matches("VIP-2024-001"));     // True

        // C# 13 params 集合：散参数 / 集合表达式 / List 都能传
        Console.WriteLine(Total(10, 20, 30));                  // 60
        Console.WriteLine(Total([1, 2, 3, 4]));                // 10
        Console.WriteLine(Total(new List<int> { 5, 5 }));      // 10

        // C# 11 UTF-8 字符串字面量：编译期转成只读字节，网络/文件写入零转码
        ReadOnlySpan<byte> payload = "ping"u8;
        Console.WriteLine($"UTF-8 字节数：{payload.Length}, '{Encoding.UTF8.GetString(payload)}'");
    }

    // C# 13：params 收集合类型后，调用方传 List 不必先 ToArray()
    private static int Total(params IEnumerable<int> numbers) => numbers.Sum();
}`

const outputExample3 = `$ dotnet run
配置包含 VIP 规则：True
[INFO] 优惠券 VIP 减免 20%，200 -> 160.00
160.00
[INFO] 优惠券 GAME 减免 10%，100 -> 90.00
90.00
100
True
60
10
10
UTF-8 字节数：4, 'ping'`

const codeMistakes = `// ❌ 1. 集合表达式没有目标类型 → CS9176
// var xs = [1, 2, 3];
// ✅ 写清左边类型
int[] xs = [1, 2, 3];

// ❌ 2. required 成员未赋值 → CS9035
// var o = new Order { Amount = 10m };
// ✅ 全部必填项都要给，不要用 null! 糊弄
var o = new Order { Id = "A-1", Amount = 10m };

// ❌ 3. 列表模式顺序写反：宽泛模式在前，后面分支永远走不到
int[] pair = [1, 5];
string bad = pair switch
{
    [1, ..] => "以 1 开头",     // [1, 5] 在这里就匹配了
    [.., 5] => "以 5 结尾",     // ❌ 永远不会执行
    _ => "其他",
};
// ✅ 从具体到宽泛排列

// ❌ 4. 主构造函数参数当属性访问 → 编译错误
// public class A(int x) { public int Get() => this.x; }   // this.x 不存在
// ✅ 落到字段或属性
public class A(int x)
{
    private readonly int _x = x;
    public int Get() => _x;
}

// ❌ 5. 原始字符串缩进小于结束三引号 → 编译错误
// var badRaw = """
//   two spaces
//         """;    // 内容缩进(2) < 结束引号缩进(8)，不合法
// ✅ 内容行缩进 >= 结束三引号缩进

public record Order
{
    public required string Id { get; init; }
    public decimal Amount { get; init; }
}`

// 说明：codeMistakes 中注释掉的错误写法仅用于展示编译错误，实际项目中请勿保留
</script>

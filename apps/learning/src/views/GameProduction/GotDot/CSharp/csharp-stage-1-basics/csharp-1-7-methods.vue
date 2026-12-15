<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 方法、参数与重载</h1>
          <p class="text-sm text-slate-500 mt-1">把逻辑封装成可复用的「方法」，搞懂值传递与 ref/out/in、默认参数、params 与重载</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第7节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          方法定义与调用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          方法（Method）就是一段带名字、可重复调用的代码块。C# 的方法签名由<strong>访问修饰符 + 返回类型 + 方法名 + 参数列表</strong>组成：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public static int Add(int a, int b)</code>。
          调用时把实参传进去，方法执行完把结果返回给调用方。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>类中的方法</strong>：写在 class 里，常用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static</code> 标记的方法通过「类名.方法名」调用，无需先创建对象。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>局部函数</strong>：直接写在顶级语句或另一个方法内部，不需要 class，只能在本方法内部调用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>命名规范</strong>：方法名用「大驼峰 PascalCase」，动词开头（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CalculateTotal</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParseScore</code>）。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeBasic" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBasic" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code>static</code> 方法就像 JS 里挂在对象上的工具函数（如 <code>Math.max()</code>、<code>Array.isArray()</code>）——不需要实例化就能直接「类名.方法名」调用；局部函数则像写在函数体里的 <code>function helper()</code>，只服务于当前作用域。区别在于 C# 强类型：参数和返回值类型必须显式声明，漏传参数编译期就会报错。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 class 静态方法 ≈ Go 的包级函数（<code>fmt.Println</code> 就是包名.函数名）。但 Go 没有「类」也没有方法重载，所有函数都是顶层声明；C# 可以把一组相关方法收进 <code>static class Calculator</code> 里，相当于给 Go 的一组工具函数加了个命名空间。顶级语句里的局部函数 ≈ Go 函数内部的闭包/匿名函数，只是 C# 局部函数是具名的、可递归的。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          一个方法只做一件事（单一职责）。当方法体超过一屏或出现「步骤1/步骤2」注释时，就该拆成多个小方法了。方法名要能说清「做什么」，而不是「怎么做」。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          返回值、void 与表达式主体方法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>返回值</strong>：方法声明里写返回类型，方法体里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return</code> 返回结果，所有代码路径都必须有返回值。
          <strong>void</strong>：不返回任何值，方法执行完直接结束（可以提前 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return;</code> 跳出）。
          <strong>表达式主体方法</strong>：方法体只有一行时，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">=&gt;</code> 写成一行，更简洁。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeReturn" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputReturn" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">有返回值</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int Add(int a, int b) { return a + b; }</code></td>
                <td class="px-4 py-2 border border-slate-200">计算结果、查询数据</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">void</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">void Print(string s) { ... }</code></td>
                <td class="px-4 py-2 border border-slate-200">打印日志、修改状态、副作用操作</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">表达式主体</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int Add(int a, int b) =&gt; a + b;</code></td>
                <td class="px-4 py-2 border border-slate-200">单行逻辑、属性/构造函数（后面会大量出现）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          方法就像一台自动售货机：参数是你投进去的硬币和按下的按钮（输入），返回类型是你取到的饮料（输出），<code>void</code> 就是只吞钱不吐货的「服务」——比如投币充电桩，充完电就结束，不给你带东西走。表达式主体方法则是「一键快捷按钮」，省掉了点开菜单的步骤。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          参数传递：值传递 vs ref / out / in
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是 C# 新手最容易踩坑的地方。默认情况下，方法参数是<strong>按值传递</strong>：调用方把变量的「副本」交给方法，方法里怎么改都不影响外面。
          想要让方法<strong>修改调用方的变量</strong>，就得用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ref</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">out</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">in</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRef" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRef" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键字</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调用前必须初始化？</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法内能修改吗？</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">（默认）值传递</td>
                <td class="px-4 py-2 border border-slate-200">必须</td>
                <td class="px-4 py-2 border border-slate-200">只改副本，不影响外部</td>
                <td class="px-4 py-2 border border-slate-200">绝大多数普通参数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ref</code></td>
                <td class="px-4 py-2 border border-slate-200">必须</td>
                <td class="px-4 py-2 border border-slate-200">读写都行，改的是外部变量</td>
                <td class="px-4 py-2 border border-slate-200">计数器累加、交换两个变量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">out</code></td>
                <td class="px-4 py-2 border border-slate-200">不必，但方法返回前必须赋值</td>
                <td class="px-4 py-2 border border-slate-200">必须赋值（通常只写不读）</td>
                <td class="px-4 py-2 border border-slate-200">TryParse 模式：返回 bool + 一个结果</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">in</code></td>
                <td class="px-4 py-2 border border-slate-200">必须</td>
                <td class="px-4 py-2 border border-slate-200">只读，编译期禁止修改</td>
                <td class="px-4 py-2 border border-slate-200">大结构体只读传参，避免复制开销</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 font-medium">执行流程拆解（以 ref 为例）：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>调用 <code>Increment(ref number)</code>，编译器检查 <code>number</code> 已经初始化。</li>
          <li>方法参数 <code>x</code> 不复制值，而是直接指向 <code>number</code> 所在的存储位置。</li>
          <li>方法内执行 <code>x++</code>，实际改的就是调用方的 <code>number</code>。</li>
          <li>方法返回后，<code>number</code> 已经是新值 11。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>ref</code> 和 <code>out</code> 在<strong>调用时也必须写上关键字</strong>：<code>Increment(ref number)</code>，漏写会编译报错。<br/>
          (2) <code>out</code> 参数在方法内任何 return 之前都必须被赋值，否则编译不通过；不需要传入初值。<br/>
          (3) 字符串和数组是<strong>引用类型</strong>：即使不加 <code>ref</code>，方法里修改 <code>arr[0]</code> 也会影响外部；但方法里给参数重新赋值（<code>arr = new int[5]</code>）不会影响外部变量指向。这和第 8 节「数组是引用类型」直接相关。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code>ref</code>/<code>out</code> 对应 Go 里传指针 <code>func Inc(x *int)</code>，调用时写 <code>&amp;number</code>；区别是 C# 用关键字在调用处显式标记「这个参数会被改」，Go 只看参数类型。Go 的「返回值 (T, error)」双返回值在 C# 里更常写成 <code>bool TryXxx(..., out T result)</code>——比如 <code>int.TryParse</code>，既避免异常开销，又符合 .NET 惯例。<code>in</code> 则类似 Go 的只读视野（const 指针语义），为性能优化服务。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          默认参数、命名参数与 params 可变参数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这三个特性让方法调用更灵活：<strong>默认参数</strong>给可选参数一个默认值；<strong>命名参数</strong>按参数名传值，不必记顺序；
          <strong>params</strong> 让方法接收任意数量的同类型参数，调用时不用手动 new 数组。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>默认参数</strong>必须放在参数列表末尾：可选参数不能出现在必选参数前面。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>命名参数</strong>可以跳过中间的可选参数，也可以调换顺序；常用来提升「布尔开关」类调用的可读性。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>params</strong> 必须是参数列表的最后一个，类型必须是数组；不传参时得到空数组（长度为 0）。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeParams" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputParams" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          默认参数就是 JS 的函数默认值 <code>function f(a, b = 1) {}</code>，但 C# 更强的是<strong>命名参数</strong>，对应 TS 里调用时传对象 <code>f({ count: 2, note: "加急" })</code> 的体验，不过不用手动解构。而 <code>params</code> ≈ JS 的剩余参数 <code>function f(...nums) {}</code>——最大差别是 C# 的 <code>params</code> 要求类型一致（<code>params int[]</code>），且可以直接传一个现成的数组。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) 默认参数的值是<strong>编译期</strong>写进调用方的，修改默认值后调用方如果没重新编译可能还用旧值——库的开发者要谨慎。<br/>
          (2) <code>params</code> 每次调用都会隐式分配一个新数组（除非直接传数组），在热路径（循环 / 游戏每帧逻辑）里频繁调用会有 GC 压力。<br/>
          (3) 不要把 <code>params object[]</code> 当作「万能参数」滥用，它会牺牲类型安全，编译期发现不了传错类型。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的变长参数 <code>func Sum(nums ...int) int</code> 和 C# 的 <code>params int[]</code> 几乎一一对应：调用 <code>Sum(1, 2, 3)</code>，也能 <code>Sum(data...)</code> 展开切片。但 Go <strong>没有</strong>默认参数和命名参数——Go 社区用「Functional Options」模式（传一串 <code>WithTimeout(3 * time.Second)</code> 配置函数）解决可选参数问题；C# 直接用默认参数 + 命名参数就够用，更简洁。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          方法重载（Overload）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>方法重载</strong>是指同一个类里可以定义多个<strong>同名</strong>方法，只要它们的<strong>参数列表不同</strong>（参数个数、类型或顺序不同）。
          编译器会根据调用时传入的实参，在编译期自动选出最匹配的那个版本。注意：<strong>只靠返回值类型不同不算重载</strong>。
        </p>

        <p class="text-slate-600 mb-2 font-medium">执行流程拆解（重载解析）：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译器看到调用 <code>Formatter.Format(3.14159)</code>。</li>
          <li>收集所有名为 <code>Format</code> 的候选方法。</li>
          <li>按实参个数、类型逐轮筛选，选出唯一最匹配的签名。</li>
          <li>若找不到（或出现二义性），编译期直接报错，而不是运行时才崩。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeOverload" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOverload" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          重载让 API 更好用，但不要让重载之间「行为不一致」——比如 <code>Log("x")</code> 写 INFO 级别、<code>Log("x", 2)</code> 却写 ERROR 级别，调用者会困惑。同一个方法名的所有重载应该语义一致，只是参数形态不同。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          重载在 JS 里是「运行时判断参数类型/个数」来分支（<code>if (typeof x === 'string') ...</code>），而 C# 是<strong>编译期静态分派</strong>，不用写任何判断代码，且有类型检查。TS 虽然有重载签名声明，但实现体仍然要运行时判断；C# 是真正不同的方法体，各自独立。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 语言<strong>不支持</strong>方法重载（同名函数在同一个包里只能有一个），所以 Go 标准库习惯用不同名字区分，例如 <code>strconv.Atoi</code> / <code>strconv.ParseInt</code>，或者用可变参数 <code>Println(a ...any)</code>。C# 有重载，<code>string.Format</code>、<code>Console.WriteLine</code> 都有几十个重载；写后端接口时，<code>Ok()</code> / <code>Ok(data)</code> / <code>Ok(data, message)</code> 这种便利方法就是靠重载实现的。
          </p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          局部函数与递归
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>局部函数</strong>（Local Function）是定义在方法体内部的函数，只有当前方法能调用它，适合把复杂逻辑拆成小步骤又不愿暴露到类级别时使用。
          <strong>递归</strong>是方法直接或间接调用自己，用「把大问题拆成同结构的小问题」的方式求解，<strong>必须要有终止条件</strong>，否则会栈溢出。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRecursion" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRecursion" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) 递归忘记写终止条件（或终止条件永远到不了）会导致 <code>StackOverflowException</code>——.NET 里这个异常通常<strong>无法被 try/catch 捕获</strong>，进程会直接崩溃。<br/>
          (2) 朴素递归求斐波那契 <code>Fib(n)</code> 的时间复杂度是 O(2^n)，n=40 就会卡顿，应改用循环或记忆化（Memoization / 动态规划）。<br/>
          (3) 局部函数捕获外部变量后，每次调用会多一次闭包分配；性能敏感的代码可以加上 <code>static</code> 修饰局部函数（<code>static int Helper()</code>），禁止捕获外部变量。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          递归就像「俄罗斯套娃」：打开最外层，里面还是同款套娃，直到打开最小那个（终止条件）才结束。而局部函数像是家里只在一个房间用的「临时管家」——只在这个房间服务，不会跑到客厅去。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：订单结算器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个完整示例把本节所有知识点串起来：命名参数 + 可选参数计算总价、<code>out</code> 做输入校验、<code>ref</code> 更新历史最高值、<code>params</code> 拼接商品列表、局部函数封装实现。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeOrder" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOrder" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          1. <strong>参数超过 3 个且有同类型参数时，优先用命名参数调用</strong>：<code>CalculateTotal(price: 299m, quantity: 2, discountRate: 0.9m)</code> 一眼就能看懂每个数字是什么，比 <code>CalculateTotal(299, 2, 0.9m)</code> 安全得多。<br/>
          2. <strong>校验类方法用「TryXxx + out」模式</strong>而不是抛异常，让调用方用 if 自然处理失败分支。<br/>
          3. <strong>用 decimal 处理金额</strong>，不要用 double/float（二进制浮点会有精度误差）。<br/>
          4. 方法内部拆步骤用局部函数，对外只暴露一个清晰入口。
          </p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与最佳实践
        </h2>

        <div class="space-y-4 mb-4">
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 1：以为值传递会修改外部变量</p>
            <Code language="csharp" :code="badValueTransfer" title="Bad.cs" />
          </div>
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 2：用返回值类型不同「伪造」重载</p>
            <Code language="csharp" :code="badOverload" title="Bad.cs" />
          </div>
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 3：递归没有终止条件 / 终止条件走不到</p>
            <Code language="csharp" :code="badRecursion" title="Bad.cs" />
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：重载二义性</strong>
          当默认参数 + 多个重载同时存在时，编译器可能无法判断该选哪个。例如同时存在 <code>void F(int a)</code> 和 <code>void F(int a, int b = 0)</code>，调用 <code>F(1)</code> 会报「调用不明确」编译错误。设计重载时避免签名的可选参数区间重叠。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          1. 方法尽量「纯」：同样输入总得到同样输出，副作用（IO、修改外部状态）集中在少数方法里。<br/>
          2. 一个方法不超过 20~30 行，一个参数列表不超过 4~5 个参数；参数太多时考虑抽一个配置类/record。<br/>
          3. 布尔参数在调用处用命名参数 <code>Save(path, overwrite: true)</code>，避免「魔法 true」。<br/>
          4. 用到 <code>out</code> 时先用 <code>out string error</code> 这种明确命名，别写成 <code>out string s</code>。<br/>
          5. 可变参数 API 优先传已有数组/集合，减少隐式分配。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          写 Go 后端时经常用 <code>func (s *Service) Create(ctx context.Context, req *CreateReq) (*Resp, error)</code>——第一个参数永远是 <code>context</code>，错误作为返回值。C# 里对应的风格是：必选参数在前，可选参数（如 <code>CancellationToken ct = default</code>）放在最后且带默认值；错误用异常或 Try 模式。看到 Go 的「返回值太多」，在 C# 里通常就会用 out 参数或返回一个结果对象来收拢。
          </p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>方法是可复用的代码单元，签名 = 访问修饰符 + 返回类型 + 方法名 + 参数列表；单行方法可用 <code>=&gt;</code> 表达式主体。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>默认按值传递；<code>ref</code> 读写外部变量、<code>out</code> 专门输出结果（Try 模式）、<code>in</code> 只读引用避免复制。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>默认参数放末尾、命名参数提升可读性、<code>params</code> 收任意数量同类型参数（位于最后）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>重载 = 同名不同参数列表，编译期静态解析；仅返回值不同不算重载。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>局部函数服务于当前方法；递归必须有终止条件且注意复杂度与栈深度。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>实战口诀：金额用 decimal、多参数用命名、校验用 TryXxx、内部拆调用局部函数。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节我们会学习<strong>数组与多维数组</strong>——你会看到 <code>ref</code> 和「引用类型」在数组上的具体体现，以及 <code>Array</code> 类提供的排序、复制、查找等方法。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-1-6-control-flow'" text="← 上一节：条件与循环" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-1-8-arrays'" text="下一节：数组与多维数组 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "方法定义与调用" },
  { id: "sec-2", name: "返回值、void 与表达式主体" },
  { id: "sec-3", name: "值传递 vs ref/out/in" },
  { id: "sec-4", name: "默认参数、命名参数与 params" },
  { id: "sec-5", name: "方法重载" },
  { id: "sec-6", name: "局部函数与递归" },
  { id: "sec-7", name: "实战：订单结算器" },
  { id: "sec-8", name: "常见错误与最佳实践" },
  { id: "sec-9", name: "小结" },
]

const codeBasic = `using System;

Console.WriteLine("=== 1. 定义与调用方法 ===");

// 调用静态方法：类名.方法名
int sum = Calculator.Add(10, 20);
Console.WriteLine($"Add(10, 20) = {sum}");

double avg = Calculator.Average(80, 90, 70);
Console.WriteLine($"Average = {avg:F2}");

// 调用局部函数
PrintGreeting("Blitz");
PrintGreeting("C#");

// 局部函数：直接写在顶级语句里，只能在本作用域调用
void PrintGreeting(string name)
{
    Console.WriteLine($"你好，{name}！");
}

// 静态类：把相关工具方法归类到一起
static class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }

    public static double Average(int x, int y, int z)
    {
        // 注意除以 3.0，避免整数除法
        return (x + y + z) / 3.0;
    }
}`

const outputBasic = `=== 1. 定义与调用方法 ===
Add(10, 20) = 30
Average = 80.00
你好，Blitz！
你好，C#！`

const codeReturn = `using System;
using System.Linq;

// 有返回值：所有路径都必须 return
string Grade(int score)
{
    if (score >= 90) return "优秀";
    if (score >= 60) return "及格";
    return "不及格";
}

// void：没有返回值，可以提前 return 结束
void PrintBanner(string title)
{
    if (string.IsNullOrWhiteSpace(title))
    {
        Console.WriteLine("(标题为空，跳过打印)");
        return;                       // 提前结束
    }
    Console.WriteLine($"*** {title} ***");
}

// 表达式主体方法：一行搞定，用 => 代替 { return ...; }
int Square(int x) => x * x;
string Repeat(string s, int times) => string.Concat(Enumerable.Repeat(s, times));

Console.WriteLine(Grade(95));         // 输出: 优秀
Console.WriteLine(Grade(72));         // 输出: 及格
Console.WriteLine(Grade(40));         // 输出: 不及格

PrintBanner("任务完成");               // 输出: *** 任务完成 ***
PrintBanner("");                      // 输出: (标题为空，跳过打印)

Console.WriteLine($"Square(7) = {Square(7)}");          // 输出: Square(7) = 49
Console.WriteLine(Repeat("ab", 3));                     // 输出: ababab`

const outputReturn = `优秀
及格
不及格
*** 任务完成 ***
(标题为空，跳过打印)
Square(7) = 49
ababab`

const codeRef = `using System;

int number = 10;

// 1) 值传递：方法拿到的是副本，改副本不影响外面
ChangeValue(number);
Console.WriteLine($"值传递后 number = {number}");        // 输出: 10

// 2) ref：传入变量本身，方法内可读可写
Increment(ref number);
Console.WriteLine($"ref 之后 number = {number}");       // 输出: 11

// 3) out：专门用来带回结果，调用前不必初始化
if (TryParseScore("95", out int score))
{
    Console.WriteLine($"out 解析成功: score = {score}"); // 输出: 95
}
if (!TryParseScore("abc", out int failed))
{
    Console.WriteLine($"out 解析失败: score = {failed}"); // 输出: 0
}

// 4) in：只读引用，适合传大结构体避免复制
Point p = new Point { X = 3, Y = 4 };
double dist = Distance(in p);
Console.WriteLine($"距离 = {dist:F2}");                 // 输出: 5.00

void ChangeValue(int x)
{
    x = 999;                                 // 只改副本
    Console.WriteLine($"方法内 x = {x}");     // 输出: 999
}

void Increment(ref int x)
{
    x++;                                     // 改的是调用方的 number
}

bool TryParseScore(string text, out int result)
{
    // out 参数在返回前必须被赋值
    if (int.TryParse(text, out int parsed) && parsed >= 0 && parsed <= 100)
    {
        result = parsed;
        return true;
    }
    result = 0;
    return false;
}

double Distance(in Point pt)
{
    // pt.X = 0;  // ❌ 编译错误：in 参数是只读的
    return Math.Sqrt(pt.X * pt.X + pt.Y * pt.Y);
}

struct Point
{
    public int X;
    public int Y;
}`

const outputRef = `方法内 x = 999
值传递后 number = 10
ref 之后 number = 11
out 解析成功: score = 95
out 解析失败: score = 0
距离 = 5.00`

const codeParams = `using System;

// 默认参数：没传的用默认值
PrintOrder("键盘", 2);
PrintOrder("鼠标", 3, 99.5m);
PrintOrder("显示器", 1, 1299m, "加急");

// 命名参数：跳过中间可选参数，可读性拉满
PrintOrder(item: "耳机", price: 199m);
CreateUser(name: "阿伟", age: 18, isVip: true);

// params：任意数量参数，调用时直接罗列
Console.WriteLine($"Sum(1, 2, 3) = {Sum(1, 2, 3)}");       // 输出: 6
Console.WriteLine($"Sum() = {Sum()}");                     // 输出: 0

int[] data = { 5, 10, 15, 20 };
Console.WriteLine($"Sum(data) = {Sum(data)}");             // 输出: 50

void PrintOrder(string item, int count = 1, decimal price = 0m, string note = "普通")
{
    Console.WriteLine($"[订单] {item} x{count} 单价 {price} 备注: {note}");
}

void CreateUser(string name, int age, bool isVip = false, string role = "user")
{
    Console.WriteLine($"用户 {name}, {age} 岁, VIP={isVip}, 角色={role}");
}

int Sum(params int[] numbers)
{
    int total = 0;
    foreach (int n in numbers)
    {
        total += n;
    }
    return total;
}`

const outputParams = `[订单] 键盘 x2 单价 0 备注: 普通
[订单] 鼠标 x3 单价 99.5 备注: 普通
[订单] 显示器 x1 单价 1299 备注: 加急
[订单] 耳机 x1 单价 199 备注: 普通
用户 阿伟, 18 岁, VIP=True, 角色=user
Sum(1, 2, 3) = 6
Sum() = 0
Sum(data) = 50`

const codeOverload = `using System;

// 同名方法，参数列表不同 => 重载
Console.WriteLine(Formatter.Format(42));               // 输出: 42
Console.WriteLine(Formatter.Format(3.14159));          // 输出: 3.142
Console.WriteLine(Formatter.Format(3.14159, 2));       // 输出: 3.14
Console.WriteLine(Formatter.Format("hi"));             // 输出: hi
Console.WriteLine(Formatter.Format("hi", true));       // 输出: HI

static class Formatter
{
    public static string Format(int value) => value.ToString();

    // 与上面的 int 版本参数类型不同
    public static string Format(double value) => value.ToString("F3");

    // 参数个数不同
    public static string Format(double value, int digits) => value.ToString($"F{digits}");

    public static string Format(string text) => text;

    public static string Format(string text, bool upper) => upper ? text.ToUpper() : text;
}`

const outputOverload = `42
3.142
3.14
hi
HI`

const codeRecursion = `using System;

Console.WriteLine($"Factorial(5) = {Factorial(5)}");    // 输出: 120
Console.WriteLine($"Fib(10) = {Fib(10)}");              // 输出: 55
PrintTree(3);

// 递归：自己调用自己，必须有终止条件
long Factorial(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n <= 1) return 1;            // 终止条件
    return n * Factorial(n - 1);     // 递归调用，向终止条件逼近
}

// 表达式主体版递归
int Fib(int n) => n <= 1 ? n : Fib(n - 1) + Fib(n - 2);

// 局部函数可以带默认参数
void PrintTree(int depth, int level = 0)
{
    Console.WriteLine($"{new string(' ', level * 2)}- 节点(层级 {level})");
    if (level == depth) return;      // 到底就停
    PrintTree(depth, level + 1);
}`

const outputRecursion = `Factorial(5) = 120
Fib(10) = 55
- 节点(层级 0)
  - 节点(层级 1)
    - 节点(层级 2)
      - 节点(层级 3)`

const codeOrder = `using System;

Console.WriteLine("=== 订单结算器 ===");

// 命名参数 + 可选参数：一眼看懂每个实参的含义
decimal total = CalculateTotal(price: 299m, quantity: 2, discountRate: 0.9m);
Console.WriteLine($"订单总价: {total}");                 // 输出: 538.2

// out：Try 模式做校验，失败不抛异常
if (!TryValidateQuantity(0, out string error))
{
    Console.WriteLine($"参数错误: {error}");             // 输出: 数量必须大于 0
}

// ref：把更新结果写回调用方变量
decimal best = 0m;
UpdateBest(total, ref best);
UpdateBest(400m, ref best);
Console.WriteLine($"历史最高: {best}");                  // 输出: 538.2

// params：调用时直接罗列商品名
Console.WriteLine(JoinItems("商品", "键盘", "鼠标", "显示器"));

// 局部函数：实现细节收在当前作用域里，不污染外部
decimal CalculateTotal(decimal price, int quantity = 1, decimal discountRate = 1.0m)
{
    if (price < 0) throw new ArgumentOutOfRangeException(nameof(price));
    if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
    if (discountRate < 0 || discountRate > 1) throw new ArgumentOutOfRangeException(nameof(discountRate));
    return price * quantity * discountRate;
}

bool TryValidateQuantity(int quantity, out string error)
{
    if (quantity <= 0)
    {
        error = "数量必须大于 0";
        return false;
    }
    error = "";
    return true;
}

void UpdateBest(decimal candidate, ref decimal best)
{
    if (candidate > best)
    {
        best = candidate;
    }
}

string JoinItems(string prefix, params string[] items)
{
    return $"{prefix}: {string.Join(", ", items)}";
}`

const outputOrder = `=== 订单结算器 ===
订单总价: 538.2
参数错误: 数量必须大于 0
历史最高: 538.2
商品: 键盘, 鼠标, 显示器`

const badValueTransfer = `// ❌ 期望修改外部变量，但值传递只改了副本
int hp = 100;
void TakeDamage(int value)
{
    value -= 30;          // 改的是副本，外部 hp 还是 100
}
TakeDamage(hp);
Console.WriteLine(hp);    // 输出: 100（不是 70！）

// ✅ 正确做法：返回值写回，或用 ref
int TakeDamageReturn(int value) => value - 30;
hp = TakeDamageReturn(hp);
Console.WriteLine(hp);    // 输出: 70`

const badOverload = `// ❌ 编译错误：仅返回值类型不同不能构成重载
int GetValue() => 1;
string GetValue() => "1";

// ✅ 正确：通过参数列表区分
int GetValue(int index) => index;
string GetValue(string key) => key;`

const badRecursion = `// ❌ 忘记写终止条件：n 永远减不到 0 以下，栈溢出
int CountDown(int n)
{
    Console.WriteLine(n);
    return CountDown(n - 1);   // 没有 if (n == 0) return 0;
}

// ❌ 终止条件不可达：n 从 2 开始，每次 +2，永远不等于 1
int BadEven(int n)
{
    if (n == 1) return 1;
    return BadEven(n + 2);
}

// ✅ 正确：保证每一步都向终止条件逼近
int CountDownSafe(int n)
{
    if (n <= 0) return 0;
    Console.WriteLine(n);
    return CountDownSafe(n - 1);
}`
</script>

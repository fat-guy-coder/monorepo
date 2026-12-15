<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 模式匹配</h1>
          <p class="text-sm text-slate-500 mt-1">
            从 is 类型判断到 switch 表达式、属性/列表/递归模式，用声明式方式解构数据与分发逻辑
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段3 · 第7节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要模式匹配 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要模式匹配
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>模式匹配（Pattern Matching）</strong>是 C# 7 开始引入、在 C# 9~11 大幅增强的一组语法：
          它把「<strong>检查一个值是否符合某种形状</strong>」和「<strong>匹配成功后把数据取出来</strong>」合并成一句表达式。
          传统写法要先用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is</code> 判断、再强制转型、再访问成员；
          模式匹配则直接描述数据的<strong>结构</strong>，编译器帮你完成判断、转型与变量绑定。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>更少的样板代码</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (x is { Length: &gt; 0 } s)</code> 一句完成非空判断 + 长度判断 + 取变量。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>更安全</strong>：switch 表达式可以检查是否穷尽所有情况，漏掉分支时编译器给出警告。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>更适合数据</strong>：处理 JSON 解析结果、AST、消息/事件联合类型时，比层层 if-else 清晰得多。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法示例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">类型模式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj is string s</code></td>
                <td class="px-4 py-2 border border-slate-200">运行期类型判断 + 转型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">常量 / 关系 / 逻辑模式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">x is &gt;= 0 and &lt; 10</code></td>
                <td class="px-4 py-2 border border-slate-200">数值区间、枚举、状态判断</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">属性 / 位置模式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ Age: &gt;= 18 }</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(0, 0)</code></td>
                <td class="px-4 py-2 border border-slate-200">按属性值或解构结果匹配</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">列表模式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[var first, .. var rest]</code></td>
                <td class="px-4 py-2 border border-slate-200">匹配数组/列表长度与前缀、后缀</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">递归模式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add(var l, var r)</code></td>
                <td class="px-4 py-2 border border-slate-200">树形 / 嵌套数据结构（AST、JSON 树）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TypeScript 里用<strong>可辨识联合类型（Discriminated Union）</strong> + <code>switch (x.kind)</code>
            做类型收窄，React 里按 <code>type</code> 字段渲染不同组件；C# 模式匹配把这件事做得更彻底——
            不仅看标签，还能直接匹配属性值、区间、数组长度和嵌套结构，并且匹配成功后自动拿到强类型变量。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里最接近的是<strong>类型 switch</strong>：<code>switch v := x.(type) { case int: ... case string: ... }</code>，
            以及类型断言 <code>v, ok := x.(string)</code>。但 Go 没有属性模式、位置模式、列表模式和关系模式，
            复杂条件只能展开成 <code>if</code>。C# 把这些能力统一进一套模式语法，还允许用 <code>when</code> 附加守卫条件。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            模式匹配像快递分拣规则：不是先问「你是什么类型」再自己拆开看，而是直接描述
            「目的地是北京、重量小于 1kg、且带易碎标签的包裹 → 走空运」。规则本身就是对包裹形状的描述，命中后还能顺便拿到具体信息（重量、单号）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            模式可以出现在三个地方：<code>is</code> 表达式（<code>if (x is ...)</code>）、
            <code>switch</code> 语句的 <code>case</code> 标签、以及 <code>switch</code> 表达式的分支。
            本文按「简单模式 → 组合模式 → 实战分发」的顺序逐个击破。
          </p>
        </aside>
      </section>

      <!-- 2. is 模式与类型模式 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          is 模式与类型模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最基础的用法是 <strong>类型模式</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">expr is Type</code>
          判断对象是否为该类型（包含子类），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">expr is Type name</code>
          在判断成功的同时<strong>声明一个变量</strong>并完成安全转型。配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">not</code>
          可以取反，配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is null</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is not null</code> 做空判断。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个例子遍历一个装混合类型对象的数组，用 <code>is</code> 模式依次分类，并演示了 <code>null</code> 模式与 <code>not</code> 模式：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeIsPatterns" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputIsPatterns" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程（以 <code>v is int n &amp;&amp; n &gt; 10</code> 为例）：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>读取 <code>v</code> 的运行时类型，判断是否能转换为 <code>int</code>；</li>
          <li>如果失败，整个 <code>is</code> 表达式为 <code>false</code>，<code>n</code> 不会被赋值，后面的 <code>&amp;&amp;</code> 短路不执行；</li>
          <li>如果成功，把拆箱后的值绑定到变量 <code>n</code>，再检查 <code>n &gt; 10</code>；</li>
          <li>两个条件都为真时进入该分支；否则继续下一个 <code>else if</code>。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <code>is</code> 会<strong>考虑继承关系</strong>，<code>dog is Animal</code> 为 <code>true</code>；
            而 <code>obj.GetType() == typeof(Animal)</code> 检查的是<strong>精确类型</strong>。想判断「是不是 Animal 家族」用 <code>is</code>，
            想判断「是不是恰好就是基类本身」才用 <code>GetType()</code>（这在反射和序列化里很常用）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            模式变量（如 <code>is string s</code> 中的 <code>s</code>）的作用域是整个外层块，
            但只有在模式匹配为真时才「确定赋值」。如果在 <code>if</code> 条件里声明了 <code>s</code>，却试图在 <code>if</code> 块外面访问它，
            编译器会报 CS0165（使用了未赋值的局部变量）。把使用放到匹配成功的分支里。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            优先用 <code>is null</code> / <code>is not null</code> 代替 <code>== null</code> / <code>!= null</code>：
            模式匹配不会受自定义 <code>operator ==</code> 重载影响，语义永远是「引用是否为空 / 是否可空值无值」，更不容易出意外。
          </p>
        </aside>
      </section>

      <!-- 3. 常量 / 关系 / 逻辑模式 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          常量 / 关系 / 逻辑模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          除了类型，模式还能直接匹配<strong>值</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>常量模式</strong>：字面量、<code>const</code> 常量、<code>enum</code> 成员、<code>null</code>。例如 <code>"GET"</code>、<code>Color.Red</code>、<code>null</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>关系模式</strong>：<code>&lt;</code>、<code>&lt;=</code>、<code>&gt;</code>、<code>&gt;=</code>，右边必须是编译期常量，例如 <code>&gt;= 18</code>、<code>&lt; 0</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>逻辑模式</strong>：<code>and</code>、<code>or</code>、<code>not</code> 把子模式组合起来，优先级为 <code>not</code> &gt; <code>and</code> &gt; <code>or</code>，不确定时加括号。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          用 switch 表达式把温度映射成体感等级，可以看到常量模式、关系模式和逻辑模式的配合：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSwitchTemperature" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSwitchTemperature" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这些模式同样可以直接写在 <code>is</code> 里：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeLogicalIs" title="is-patterns.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            关系模式的右侧必须是<strong>常量</strong>，不能是变量或属性。写 <code>x is &gt; min</code>（其中 <code>min</code> 是局部变量）
            会编译报错 CS9135；应把阈值声明为常量（<code>const int Min = 10;</code> 后用 <code>&gt; Min</code>）或者用 <code>when</code> 守卫：
            <code>x is int n when n &gt; min</code>。另外 <code>and</code> / <code>or</code> 连接的是<strong>模式</strong>，不是布尔表达式。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            逻辑模式让区间判断变得非常直观：<code>score is &gt;= 90 and &lt;= 100</code>。
            注意它和数学里的 <code>90 &lt;= score &lt;= 100</code> 不同——C# 不允许链式比较，必须用 <code>and</code> 显式连接两个关系模式。
          </p>
        </aside>
      </section>

      <!-- 4. 属性模式 / 位置模式与解构 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          属性模式、位置模式与解构
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当值的类型已经确定，我们往往关心的是它<strong>内部的属性或解构结果</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>属性模式</strong>：<code>{ Age: &gt;= 18, Name: not null }</code>，冒号左边是属性名，右边是子模式。
              嵌套写法 <code>{ Address: { City: "北京" } }</code>；C# 10 起支持<strong>扩展属性模式</strong> <code>{ Address.City: "北京" }</code>，可以用点号一路写下去。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>位置模式</strong>：<code>(0, 0)</code>、<code>(var x, var y)</code>，按 <code>Deconstruct</code> 的<strong>位置顺序</strong>匹配。
              <code>record Point(int X, int Y)</code> 会自动生成 <code>Deconstruct(out int X, out int Y)</code>，所以可以直接写位置模式。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>解构（Deconstruction）</strong>：普通类只要自己实现 <code>public void Deconstruct(out string name, out int age)</code>，也能用位置模式，也可以写 <code>var (name, age) = user;</code>。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codePositionalProperty" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPositionalProperty" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          自实现 <code>Deconstruct</code> 的普通类示例：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeCustomDeconstruct" title="deconstruct.cs" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            属性模式像查简历：「年龄 18 岁以上、且 City 字段是北京」——你不需要把整份简历转成别的格式，直接按字段名看；
            位置模式像按顺序拆快递盒：「第一个格子是发票、第二个格子是商品」——顺序由 <code>Deconstruct</code> 决定，位置不能错。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            属性模式里的属性必须可读（有 getter）；写 <code>{ X: var x }</code> 时如果对象本身是 <code>null</code>，属性模式<strong>直接匹配失败</strong>而不会抛 NRE，
            这正是它比手写 <code>obj.Address.City</code> 更安全的地方。但如果你在匹配之前就手动访问 <code>obj.Address.City</code>，依然会 NRE。
            另外位置模式的参数个数和顺序必须与 <code>Deconstruct</code> 完全一致，否则报 CS8129 / CS7036。
          </p>
        </aside>
      </section>

      <!-- 5. 列表模式与递归模式 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          列表模式与递归模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 11 引入的<strong>列表模式</strong>可以按元素序列匹配数组、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 等可计数、可索引的集合：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>[1, 2, 3]</code>：长度恰好为 3，且三个元素依次等于 1、2、3。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>[var first, .. var rest]</code>：取出第一个元素，其余放进 <code>rest</code>；<code>..</code> 也可以放在中间（如 <code>[var first, .., var last]</code>），但一个列表模式里最多出现一次。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>递归模式</strong>：子模式本身又可以是属性/位置/列表模式，一层套一层，天然适合描述树形结构。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的例子用列表模式识别「空 / 单元素 / 短序列 / 长序列」：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeListPatterns" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputListPatterns" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          递归模式可以把这种匹配能力嵌套到任意深度，例如直接匹配嵌套的「命令」结构：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeRecursivePattern" title="recursive.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRecursivePattern" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            列表模式只能用于有 <code>Length</code>/<code>Count</code> 和索引器的类型，普通的 <code>IEnumerable&lt;T&gt;</code>（比如 <code>yield return</code> 生成的序列）
            <strong>不能</strong>直接使用列表模式。如果需要匹配，先 <code>ToList()</code> 或 <code>ToArray()</code>。
            另外，没有 <code>..</code> 的列表模式是<strong>精确长度匹配</strong>，<code>[var first, .. var rest]</code> 和 <code>[var first]</code> 效果完全不同。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            列表模式就像 JavaScript 里的数组解构 <code>const [first, ...rest] = arr</code>，区别在于 C# 还能把解构和条件判断合在一起，
            并在 <code>switch</code> 的多个分支里按长度和元素值分流。递归模式则类似 <code>JSON.parse</code> 后的嵌套结构匹配，但类型安全、无需手写 <code>typeof</code> 判断。
          </p>
        </aside>
      </section>

      <!-- 6. switch 表达式与 when 守卫 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          switch 表达式、when 守卫与 var / null 模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>switch 表达式</strong>（C# 8+）是 switch 语句的表达式版本：输入值写在 <code>switch</code> 前，每个分支用 <code>=&gt;</code> 返回结果，
          整个表达式必须覆盖所有可能情况（或提供 <code>_</code> 兜底）。它有三大核心模式：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_</code>（弃元模式）与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var x</code>（var 模式）：都匹配任何值，区别是 <code>var</code> 能捕获值供后续使用，<code>_</code> 只是忽略。注意 <code>var</code> 也会匹配 <code>null</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code> 常量模式：专门匹配空值，通常放在最前面。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when 表达式</code>（守卫）：在模式本身匹配成功后，再附加一个布尔条件。分支从上到下依次尝试，先命中先返回。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          一个完整的输入解析示例，同时用到了 <code>null</code>、常量、<code>var</code> 模式和 <code>when</code> 守卫：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSwitchNullVar" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSwitchNullVar" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          模式同样可以用于传统 <code>switch</code> 语句（适合每个分支要执行多行语句、不适合返回值的场景）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeSwitchStatement" title="switch-statement.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            switch 表达式的分支<strong>按书写顺序从上到下匹配</strong>，顺序错了语义就变了：
            把 <code>_</code> 或 <code>var x</code> 写在前面，后面的分支永远到不了（编译器报 CS8510 不可达），
            或把宽泛的 <code>&gt; 0</code> 写在 <code>&gt;= 100</code> 前，大值分支永远不命中。
            同时小心 <code>var</code> 模式会吞掉 <code>null</code>，如果 <code>null</code> 要走特殊逻辑，<code>null</code> 分支必须写在 <code>var</code> 前面。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            对枚举、bool、可空值类型的 switch 表达式，如果没写 <code>_</code> 兜底且漏了某些值，编译器会给出 CS8509 警告；
            一旦运行时真的落到没有分支的情况，会抛 <code>SwitchExpressionException</code>。
            对封闭的类型（如枚举、sealed 层级）尽量穷尽所有分支，让编译器帮你检查；对外部输入的字符串等开放值，用 <code>_</code> 兜底。
          </p>
        </aside>
      </section>

      <!-- 7. 实战：表达式求值与路由分发 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：多态数据结构与路由分发
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          模式匹配最闪光的两个场景：<strong>处理封闭的多态数据结构</strong>（AST、消息体、JSON 节点）和<strong>按请求特征分发</strong>（路由、命令处理）。
        </p>

        <h3 class="text-base font-semibold text-slate-700 mb-2">实战 1：递归求值一个表达式 AST</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用 <code>record</code> 定义四种节点，<code>Evaluate</code> 用位置模式递归地把树折叠成一个整数。
          新增节点类型时，switch 表达式会提示你补齐分支（如果对基类使用 <code>sealed</code> 还能获得编译期穷尽检查）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeAstEvaluator" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputAstEvaluator" title="📟 Terminal" />
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2 mt-6">实战 2：HTTP 路由分发</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把「方法 + 路径」组成元组，直接用<strong>元组模式</strong>匹配；具体路由写在前面，带 <code>when</code> 的兜底规则写在后面，
          最后用 <code>_</code> 处理未匹配的请求。这和 Go 1.22+ 的 <code>http.ServeMux</code> 方法路由、ASP.NET Core 的端点路由是同一个思路，
          只是模式匹配版本不依赖框架，几行就能看懂。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRouterDispatch" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRouterDispatch" title="📟 Terminal" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里处理 AST 通常要给每个节点类型实现 <code>Eval() int</code> 方法（接口多态），或用类型 switch 手工判断；
            处理路由用 <code>switch r.Method</code> 再嵌套 <code>if</code> 匹配路径。C# 的模式匹配把「类型 + 属性 + 守卫」压缩进一个分支表达式，
            <code>switch</code> 表达式还能直接当值返回。两者没有优劣之分：Go 的接口让新增节点只需实现方法，C# 的封闭 record 层级则用穷尽检查换取集中式分发。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            1) 对封闭的数据模型（只有自己知道的几种节点/消息类型）用 <code>record</code> + switch 表达式，享受集中、可穷尽检查的分发；<br/>
            2) 对开放的扩展点（第三方插件、业务子类）继续用 <code>virtual</code>/<code>override</code> 或接口多态；<br/>
            3) 复杂的 <code>when</code> 条件提取成命名良好的局部函数或方法，保持分支可读；<br/>
            4) 每个 switch 表达式都考虑是否需要 <code>_</code> 兜底以及兜底行为。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            C# 12 起支持对 record 做<strong>属性模式 + 位置模式混用</strong>，例如 <code>{ Name: "张三", Age: &gt;= 18 }</code>；
            对 <code>abstract record</code> 声明为 <code>sealed</code> 后，再对它的子类型做 switch 表达式时，编译器能给出真正的穷尽性检查，
            漏掉任何一种节点会直接报错，非常适合协议消息、事件、命令这类封闭层级。
          </p>
        </aside>
      </section>

      <!-- 8. 常见错误与最佳实践 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与最佳实践
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：分支顺序写反，宽泛模式挡住后面的分支</strong><br/>
            <code>_</code> / <code>var x</code> 放在前面会让后续分支不可达（CS8510）；<code>&gt; 0</code> 写在 <code>&gt;= 100</code> 前面会让大值永远走第一个分支。
            规则：<strong>特殊到一般，范围从小到大后到大，兜底放最后</strong>。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：把 var 模式当成类型安全判断</strong><br/>
            <code>var x</code> 匹配一切，包括 <code>null</code>。想先判空再用属性模式，写 <code>null =&gt; ...</code> 或 <code>{ } =&gt; ...</code>（<code>{ }</code> 匹配非 null 的任何对象）。
            例如 <code>var s when s.Length &gt; 0</code> 在 <code>s</code> 为 <code>null</code> 时会抛 NRE；把 <code>null =&gt; ...</code> 放前面即可避免。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：在关系模式里使用变量</strong><br/>
            <code>x is &gt; min</code> 非法（CS9135），关系模式右侧必须是编译期常量。需要动态阈值时用 <code>when</code>：<code>x is var n when n &gt; min</code>；
            或者把阈值定义为 <code>const</code>。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：switch 表达式没覆盖所有情况</strong><br/>
            对 <code>enum</code> 或 <code>string</code> 等类型没写 <code>_</code> 兜底，编译只是警告 CS8509，运行时可能抛 <code>SwitchExpressionException</code>。
            开放输入一定要兜底；封闭类型可以用 sealed + record 层级让编译器强制穷尽。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：列表模式匹配 IEnumerable 或写错长度</strong><br/>
            列表模式不支持延迟执行的 <code>IEnumerable&lt;T&gt;</code>，需要先转成数组/列表；没有 <code>..</code> 的列表模式是精确长度匹配，
            <code>[1, 2]</code> 不会匹配 <code>[1, 2, 3]</code>。不确定长度时用 <code>[var first, .. var rest]</code>。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            1) 多种类型/状态的分发优先用 switch 表达式而不是长串 <code>if/else if</code>；<br/>
            2) 用属性模式做「同时校验多个字段」的守卫，例如 <code>{ IsActive: true, Balance: &gt; 0 }</code>，替代嵌套 if；<br/>
            3) 递归数据结构（AST、JSON、树）用位置/属性模式递归下降，每层保持一个纯函数；<br/>
            4) 不要彻底抛弃多态——模式匹配适合封闭数据结构与路由分发，开放扩展点仍用虚方法/接口。<br/>
            5) 在团队里约定 switch 分支顺序：具体 → 一般 → 兜底。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这套代码在前端里通常写成 <code>switch (node.type)</code> + 多次 <code>as</code> 断言 + <code>&&</code> 条件；
            C# 的模式匹配相当于把「类型收窄 + 解构 + 守卫」合并成 <code>case</code> 里的一个模式。
            如果你写过 Rust 的 <code>match</code> 或 Python 3.10 的 <code>match/case</code>，会发现概念高度相似。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is Type t</code></td>
                <td class="px-4 py-2 border border-slate-200">类型判断 + 绑定变量</td>
                <td class="px-4 py-2 border border-slate-200">考虑继承；失败不抛异常</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is null / is not null</code></td>
                <td class="px-4 py-2 border border-slate-200">空值模式</td>
                <td class="px-4 py-2 border border-slate-200">不受 == 重载影响</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&gt;= 18 and &lt; 60</code></td>
                <td class="px-4 py-2 border border-slate-200">关系 + 逻辑模式</td>
                <td class="px-4 py-2 border border-slate-200">关系右侧必须为常量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ Age: &gt;= 18 }</code></td>
                <td class="px-4 py-2 border border-slate-200">属性模式（可扩展 { A.B: ... }）</td>
                <td class="px-4 py-2 border border-slate-200">对象为 null 时匹配失败不抛异常</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(var x, var y)</code></td>
                <td class="px-4 py-2 border border-slate-200">位置模式 / 解构</td>
                <td class="px-4 py-2 border border-slate-200">依赖 Deconstruct；record 自动生成</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[var first, .. var rest]</code></td>
                <td class="px-4 py-2 border border-slate-200">列表模式</td>
                <td class="px-4 py-2 border border-slate-200">C# 11；需要数组/列表/Span</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">x switch { ... =&gt; ... }</code></td>
                <td class="px-4 py-2 border border-slate-200">switch 表达式</td>
                <td class="px-4 py-2 border border-slate-200">从上到下匹配；注意穷尽性</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var s when cond</code></td>
                <td class="px-4 py-2 border border-slate-200">var 模式 + when 守卫</td>
                <td class="px-4 py-2 border border-slate-200">var 匹配一切含 null；守卫在模式后判断</td>
              </tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>模式匹配的核心是「按形状判断 + 绑定变量」，比 <code>is</code> + 强转 + 属性访问更短也更安全。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>switch 表达式分支按顺序匹配：特殊在前、兜底在后；注意 <code>var</code> 会吞掉 <code>null</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>封闭数据结构（AST、协议消息）用 record + 递归模式集中分发；开放扩展点继续用多态。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>下一步学特性与反射：用声明式元数据 + 运行时检查，实现框架级的自动装配与序列化。</span>
          </li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            回到 Go 后端：类型 switch 对应本页的类型模式，<code>if v, ok := x.(string); ok</code> 对应 <code>is string s</code>，
            Go 1.22 的 <code>mux.HandleFunc("GET /api/users/{id}", ...)</code> 对应本页的元组路由分发。
            区别是 Go 没有解构、属性模式和列表模式，复杂条件需要更多手写 <code>if</code>，但也少了很多语法糖的学习成本。
          </p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between items-center text-sm">
      <Link :route="'csharp-3-6-extension-methods'" text="← 上一节：扩展方法" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-8-reflection-attributes'" text="下一节：特性与反射 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要模式匹配" },
  { id: "sec-2", name: "is 模式与类型模式" },
  { id: "sec-3", name: "常量 / 关系 / 逻辑模式" },
  { id: "sec-4", name: "属性模式、位置模式与解构" },
  { id: "sec-5", name: "列表模式与递归模式" },
  { id: "sec-6", name: "switch 表达式与 when 守卫" },
  { id: "sec-7", name: "实战：AST 与路由分发" },
  { id: "sec-8", name: "常见错误与最佳实践" },
  { id: "sec-9", name: "小结" },
]

const codeIsPatterns = `using System;

object?[] values = { 42, "hello", 3.14, null, true, 7 };

foreach (var v in values)
{
    if (v is int n && n > 10)
    {
        Console.WriteLine($"整数且大于 10: {n}");
    }
    else if (v is string s && s.Length > 0)
    {
        Console.WriteLine($"非空字符串: {s} (长度 {s.Length})");
    }
    else if (v is null)
    {
        Console.WriteLine("null 值");
    }
    else if (v is bool b)
    {
        Console.WriteLine($"布尔值: {b}");
    }
    else
    {
        Console.WriteLine($"其他: {v} ({v.GetType().Name})");
    }
}

// not 模式：判断不是某种类型/值
string?[] names = { "亚瑟", "", null };
foreach (var name in names)
{
    Console.WriteLine(name is not null and not "" ? $"有效名称: {name}" : "无效名称");
}`

const outputIsPatterns = `整数且大于 10: 42
非空字符串: hello (长度 5)
其他: 3.14 (Double)
null 值
布尔值: True
其他: 7 (Int32)
有效名称: 亚瑟
无效名称
无效名称`

const codeSwitchTemperature = `using System;

int[] temperatures = { -5, 0, 12, 22, 28, 35, 42 };

foreach (int t in temperatures)
{
    string level = t switch
    {
        < 0 => "严寒",
        0 or (>= 1 and <= 15) => "寒冷",
        > 15 and <= 25 => "舒适",
        > 25 and <= 35 => "炎热",
        _ => "酷热",
    };

    Console.WriteLine($"{t,3}°C => {level}");
}`

const outputSwitchTemperature = ` -5°C => 严寒
  0°C => 寒冷
 12°C => 寒冷
 22°C => 舒适
 28°C => 炎热
 35°C => 炎热
 42°C => 酷热`

const codeLogicalIs = `using System;

int score = 85;
bool pass = score is >= 60 and < 100;
Console.WriteLine($"及格: {pass}");

DayOfWeek day = DayOfWeek.Saturday;
bool weekend = day is DayOfWeek.Saturday or DayOfWeek.Sunday;
Console.WriteLine($"周末: {weekend}");

string? input = null;
bool hasText = input is not null and not "";
Console.WriteLine($"非空字符串: {hasText}");`

const codePositionalProperty = `using System;

Point[] points =
{
    new Point(0, 0),
    new Point(0, 5),
    new Point(3, 0),
    new Point(3, 4),
    new Point(-2, -2),
};

foreach (Point p in points)
{
    string desc = p switch
    {
        (0, 0) => "原点",
        (0, var y) when y > 0 => $"y 轴正方向，y={y}",
        (var x, 0) when x > 0 => $"x 轴正方向，x={x}",
        (var x, var y) when x == y => $"对角线上的点 ({x},{y})",
        _ => $"普通点 ({p.X},{p.Y})",
    };
    Console.WriteLine(desc);
}

// 解构赋值：把 record 拆成两个变量
var (dx, dy) = points[3];
Console.WriteLine($"解构 (3,4)：dx={dx}, dy={dy}");

// 属性模式 + 递归属性模式
Person[] people =
{
    new Person("张三", 28, new Address("北京", "朝阳区")),
    new Person("李四", 17, new Address("上海", "")),
    new Person("王五", 35, null),
};

foreach (Person person in people)
{
    string tag = person switch
    {
        { Age: < 18 } => "未成年",
        { Address: { City: "北京" } } => "北京居民",
        { Address: null } => "地址缺失",
        { Age: >= 18, Address: { City: var city } } => $"成年，来自 {city}",
        _ => "其他",
    };
    Console.WriteLine($"{person.Name}: {tag}");
}

record Point(int X, int Y);
record Address(string City, string District);
record Person(string Name, int Age, Address? Address);`

const outputPositionalProperty = `原点
y 轴正方向，y=5
x 轴正方向，x=3
普通点 (3,4)
对角线上的点 (-2,-2)
解构 (3,4)：dx=3, dy=4
张三: 北京居民
李四: 未成年
王五: 地址缺失`

const codeCustomDeconstruct = `using System;

var user = new User("亚瑟", 30);

// 解构赋值
var (name, age) = user;
Console.WriteLine($"{name} / {age}");

// 位置模式：按 Deconstruct 的参数顺序匹配
string group = user switch
{
    (_, < 18) => "未成年",
    (var n, >= 18 and < 60) => $"{n}：劳动年龄",
    _ => "退休",
};
Console.WriteLine(group);

class User
{
    public string Name { get; }
    public int Age { get; }

    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }

    public void Deconstruct(out string name, out int age)
    {
        name = Name;
        age = Age;
    }
}`

const codeListPatterns = `using System;

int[][] sequences =
{
    new[] { 1, 2, 3 },
    new[] { 1, 2 },
    new[] { 5 },
    Array.Empty<int>(),
    new[] { 10, 20, 30, 40 },
};

foreach (int[] seq in sequences)
{
    string info = seq switch
    {
        [] => "空序列",
        [var only] => $"单元素 {only}",
        [var first, .. var rest] when rest.Length <= 2 => $"首元素 {first}，其余 {rest.Length} 个",
        [var first, .., var last] => $"长序列：{first} ... {last}",
        _ => "其他",
    };
    Console.WriteLine($"[{string.Join(",", seq)}] => {info}");
}`

const outputListPatterns = `[1,2,3] => 首元素 1，其余 2 个
[1,2] => 首元素 1，其余 1 个
[5] => 单元素 5
[] => 空序列
[10,20,30,40] => 长序列：10 ... 40`

const codeRecursivePattern = `using System;
using System.Linq;

// 嵌套结构：命令行 = 命令 + 参数数组
var commands = new[]
{
    new Command("deploy", new[] { "--env", "prod" }),
    new Command("deploy", new[] { "--env", "dev", "--dry-run" }),
    new Command("deploy"),
    new Command("status"),
    new Command("logs", new[] { "-f" }),
};

foreach (Command cmd in commands)
{
    string plan = cmd switch
    {
        // 递归匹配：属性 Name 是字符串，Args 是列表模式
        { Name: "deploy", Args: ["--env", var env] } => $"部署到 {env}",
        { Name: "deploy", Args: ["--env", var env, .. var extra] }
            when extra.Contains("--dry-run") => $"预演部署到 {env}（忽略 {extra.Length} 个参数）",
        { Name: "deploy" } => "部署（使用默认环境）",
        { Name: "status" } => "查看状态",
        { Name: "logs", Args: [var flag, ..] } => $"查看日志，参数 {flag}",
        _ => "未知命令",
    };
    Console.WriteLine(plan);
}

record Command(string Name, string[]? Args = null);`

const outputRecursivePattern = `部署到 prod
预演部署到 dev（忽略 1 个参数）
部署（使用默认环境）
查看状态
查看日志，参数 -f`

const codeSwitchNullVar = `using System;

string?[] inputs = { "42", "-7", "0", "", null, "  12  ", "abc" };

foreach (string? raw in inputs)
{
    string label = raw switch
    {
        null => "空值",
        "" => "空字符串",
        var s when string.IsNullOrWhiteSpace(s) => "全空白",
        var s when int.TryParse(s.Trim(), out int n) && n > 0 => $"正整数 {n}",
        var s when int.TryParse(s.Trim(), out int n) && n < 0 => $"负整数 {n}",
        "0" => "零",
        var s => $"无法解析：{s}",
    };

    string shown = raw ?? "<null>";
    Console.WriteLine($"[{shown}] => {label}");
}`

const outputSwitchNullVar = `[42] => 正整数 42
[-7] => 负整数 -7
[0] => 零
[] => 空字符串
[<null>] => 空值
[  12  ] => 正整数 12
[abc] => 无法解析：abc`

const codeSwitchStatement = `using System;

object payload = 150;

switch (payload)
{
    case int amount when amount > 100:
        Console.WriteLine($"大额转账：{amount}");
        break;
    case int amount:
        Console.WriteLine($"普通转账：{amount}");
        break;
    case string message:
        Console.WriteLine($"文本消息：{message}");
        break;
    case null:
        Console.WriteLine("空负载");
        break;
    default:
        Console.WriteLine("未知负载类型");
        break;
}`

const codeAstEvaluator = `using System;

// 构造 (2 * 3) + (-4)
Expr expr = new Add(
    new Mul(new Num(2), new Num(3)),
    new Neg(new Num(4)));

Console.WriteLine($"{Format(expr)} = {Evaluate(expr)}");

static int Evaluate(Expr e) => e switch
{
    Num(var value) => value,
    Add(var left, var right) => Evaluate(left) + Evaluate(right),
    Mul(var left, var right) => Evaluate(left) * Evaluate(right),
    Neg(var inner) => -Evaluate(inner),
    _ => throw new InvalidOperationException($"未知节点: {e.GetType().Name}"),
};

static string Format(Expr e) => e switch
{
    Num(var value) => value.ToString(),
    Add(var left, var right) => $"({Format(left)} + {Format(right)})",
    Mul(var left, var right) => $"({Format(left)} * {Format(right)})",
    Neg(var inner) => $"(-{Format(inner)})",
    _ => "?",
};

abstract record Expr { }
record Num(int Value) : Expr;
record Add(Expr Left, Expr Right) : Expr;
record Mul(Expr Left, Expr Right) : Expr;
record Neg(Expr Inner) : Expr;`

const outputAstEvaluator = `((2 * 3) + (-4)) = 2`

const codeRouterDispatch = `using System;

var requests = new (string Method, string Path)[]
{
    ("GET", "/api/users/42"),
    ("GET", "/api/users"),
    ("POST", "/api/orders"),
    ("DELETE", "/api/users/42"),
    ("PATCH", "/api/users/42"),
    ("GET", "/health"),
    ("GET", "/unknown"),
};

foreach (var req in requests)
{
    Console.WriteLine($"{req.Method} {req.Path} => {Dispatch(req.Method, req.Path)}");
}

static string Dispatch(string method, string path) => (method, path) switch
{
    ("GET", "/health") => "200 OK: healthy",
    ("GET", "/api/users") => "200 OK: 用户列表",
    ("GET", "/api/users/42") => "200 OK: 用户 42",
    ("POST", "/api/orders") => "201 Created: 订单已创建",
    ("DELETE", "/api/users/42") => "204 No Content: 用户已删除",
    ("GET", var p) when p.StartsWith("/api/users/") => "200 OK: 按前缀匹配的用户详情",
    (var m, var p) when p.StartsWith("/api/") => $"404 Not Found: {m} {p}",
    _ => "405 Method Not Allowed",
};`

const outputRouterDispatch = `GET /api/users/42 => 200 OK: 用户 42
GET /api/users => 200 OK: 用户列表
POST /api/orders => 201 Created: 订单已创建
DELETE /api/users/42 => 204 No Content: 用户已删除
PATCH /api/users/42 => 404 Not Found: PATCH /api/users/42
GET /health => 200 OK: healthy
GET /unknown => 405 Method Not Allowed`
</script>

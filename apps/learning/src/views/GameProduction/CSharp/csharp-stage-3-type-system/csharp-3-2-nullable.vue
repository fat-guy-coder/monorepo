<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🛡️ 可空类型与 null 安全</h1>
          <p class="text-sm text-slate-500 mt-1">Nullable&lt;T&gt; / T? · HasValue / Value / GetValueOrDefault · ?? 与 ??= · ?. 空条件 · 可空引用类型 (NRT) · null 检查最佳实践</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段3 · 第2节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要可空类型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要可空类型：null 的两面性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 里的类型分两大家族：<strong>引用类型</strong>（class、string、数组、接口…）默认就可以是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>；<strong>值类型</strong>（int、double、bool、struct、enum…）默认<strong>不能</strong>为 null，因为它们直接存在栈上，总得有个值——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code> 默认是 0，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bool</code> 默认是 false。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          问题来了：业务里「没有值」和「值是 0」完全是两回事——用户还没填年龄（没有值） vs 用户年龄确实是 0（新生儿）；考试成绩未录入 vs 考了 0 分；数据库字段 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NULL</code> vs 数字 0。C# 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Nullable&lt;T&gt;</code>（简写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T?</code>）让<strong>值类型也能表示「没有值」</strong>；又用 <strong>可空引用类型（NRT）</strong>在编译期帮我们检查引用类型的 null 风险。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本质</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能否为 null</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">int</td><td class="px-4 py-2 border border-slate-200">值类型</td><td class="px-4 py-2 border border-slate-200">不能（默认 0）</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">int? / Nullable&lt;int&gt;</td><td class="px-4 py-2 border border-slate-200">Nullable&lt;T&gt; 结构体（包装 int + 一个 bool 标记）</td><td class="px-4 py-2 border border-slate-200">能（默认 null）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">string</td><td class="px-4 py-2 border border-slate-200">引用类型；开启 NRT 后承诺「非 null」</td><td class="px-4 py-2 border border-slate-200">运行时仍可能 null，但编译器会警告</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">string?</td><td class="px-4 py-2 border border-slate-200">同一个 System.String，只是注解「可能为 null」</td><td class="px-4 py-2 border border-slate-200">能（显式声明）</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">int</code> 像一个<strong>必填的纸质表格栏</strong>：不填也会被默认写上「0」，看的人分不清「没问过」还是「答案就是 0」。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">int?</code> 则像<strong>允许留白的表格栏</strong>：空白（null）代表「没收集到」，写「0」就真的是 0—— <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Nullable&lt;T&gt;</code> 就是在值旁边多夹了一张「有没有填」的勾选纸（内部那个 bool 字段）。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          TypeScript 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">number | null</code> 与 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">int?</code> 语义几乎一致，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">string | undefined</code> 则要看场景用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">string?</code> 或可选参数。<br/>
          最大差别：<strong>TS 的可空性完全是编译期注解</strong>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">strictNullChecks</code> 关掉就形同虚设；C# 的值类型可空是<strong>运行时真实存在的类型</strong>（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Nullable&lt;int&gt;</code>），而引用类型可空（NRT）反而类似 TS——只是编译期的静态分析警告。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">int?</code>，表示「可能没有的整数」通常用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*int</code> 指针，或者数据库层用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sql.NullInt64{Int64, Valid}</code>——后者对应 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Nullable&lt;T&gt;</code>（值 + 有效性标记），而 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">int?</code> 不需要堆分配、也没有解引用 panic。处理 JSON 请求体时 Go 常用指针字段区分「字段缺失」与「零值」，C# 里直接用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">int?</code> 就能表达同样的三态：缺失 / null / 有值。
          </p>
        </aside>
      </section>

      <!-- 2. Nullable<T> -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Nullable&lt;T&gt;：HasValue / Value / GetValueOrDefault
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Nullable&lt;T&gt;</code> 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System</code> 命名空间下的泛型结构体（只能包装<strong>非可空值类型</strong>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int?</code> 就是它的语法糖）。它对外暴露几个核心成员：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HasValue</code>（bool）：是否包着一个真实值。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code>（T）：取出里面的值；<strong>为 null 时读取会抛 InvalidOperationException</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValueOrDefault()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValueOrDefault(T 默认值)</code>：安全取值，没有值时返回 T 的默认值或你给的兜底值。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="nullableBasicCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="nullableBasicOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int? maybeScore = null;</code>：栈上分配一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Nullable&lt;int&gt;</code> 结构，内部 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">hasValue = false</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">value</code> 字段清零。</li>
          <li>读 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HasValue</code>：只是读那个 bool，O(1) 无分配。</li>
          <li>读 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code>：先检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">hasValue</code>，为 false 立刻抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>，不会返回垃圾值。</li>
          <li>读 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValueOrDefault()</code>：hasValue 为 true 返回内部值，否则返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">default(T)</code>（int 是 0）或调用方传入的默认值。</li>
          <li>装箱 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object? boxed = maybeScore;</code>：没有值的可空类型装箱直接得到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code> 引用；有值则装箱成普通的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code> 对象——所以装箱后 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is int</code> 为 true，而不是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Nullable&lt;int&gt;</code>。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>永远不要在没有先确认 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HasValue</code> 的情况下直接写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">x.Value</code>——它在值为 null 时抛异常；更推荐用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">x ?? 默认值</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">x.GetValueOrDefault(...)</code>。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">int? x</code> 不能直接赋给 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">int y</code>（编译错误 CS0266：无法隐式转换），要么 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">x ?? 0</code>，要么明确判断后取 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Value</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>可空类型支持<strong>提升运算符（lifted operators）</strong>：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">int? a = 5; int? b = a + 1;</code> 可以直接加减；比较时 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">null == null</code> 为 true，而 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">null &lt; 5</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">null == 5</code> 都是 false。所以「有没有值」优先用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">HasValue</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">is null</code>，别拿比较运算符猜。</p>
        </aside>
      </section>

      <!-- 3. ?? 与 ??= -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          ?? 与 ??=：空合并运算符
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code>（null-coalescing operator）是最常用的「判空兜底」语法糖：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a ?? b</code> 表示「a 不为 null 就用 a，否则用 b」。它和三元 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a != null ? a : b</code> 等价，但更短、且 a 只求值一次。可以链式写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a ?? b ?? c ?? 默认</code>，从左到右取第一个非 null。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="coalesceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="coalesceOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用类型</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">??</td><td class="px-4 py-2 border border-slate-200">左边为 null 则取右边</td><td class="px-4 py-2 border border-slate-200">可空值类型、引用类型（含可空引用）</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">??=</td><td class="px-4 py-2 border border-slate-200">左边为 null 才把右边赋值给左边（懒初始化）</td><td class="px-4 py-2 border border-slate-200">可赋值的变量 / 属性 / 字段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">?.</td><td class="px-4 py-2 border border-slate-200">左边为 null 就短路返回 null，否则继续访问成员</td><td class="px-4 py-2 border border-slate-200">引用类型、可空值类型</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">?[]</td><td class="px-4 py-2 border border-slate-200">数组/集合为 null 时短路返回 null</td><td class="px-4 py-2 border border-slate-200">数组、索引器</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">??</code> <strong>只判断 null</strong>，不判断空字符串、0、false、空数组！后端表单字段传上来的是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">""</code> 时，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">input ?? "默认值"</code> 结果仍是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">""</code>；字符串要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">string.IsNullOrEmpty</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IsNullOrWhiteSpace</code>，数字兜底别把合法的 0 当成「没值」。</p>
        </aside>
      </section>

      <!-- 4. ?. 空条件运算符 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          ?. 空条件运算符与链式短路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code> 是 C# 6 引入的空条件运算符（null-conditional operator）：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">user?.Name</code> 在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">user</code> 为 null 时直接返回 null，<strong>不会抛 NullReferenceException</strong>。可以无限链式：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a?.b?.c?.d</code>，遇到第一个 null 就整体短路。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键理解：<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code> 的结果一定是可空的</strong>（值类型会提升成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int?</code>，引用类型仍是引用类型但可能为 null），所以通常配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> 给出默认值。它也可以用于<strong>调用方法 / 委托</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.Invoke()</code>）和<strong>索引</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?[i]</code>），不能直接接在属性赋值左边（不能写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">user?.Name = "x"</code>）。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">user 为 null 时</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">user 非 null 时</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">user.Name</td><td class="px-4 py-2 border border-slate-200">NullReferenceException 💥</td><td class="px-4 py-2 border border-slate-200">Name 的值</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">user?.Name</td><td class="px-4 py-2 border border-slate-200">null</td><td class="px-4 py-2 border border-slate-200">Name 的值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">user?.Profile?.City</td><td class="px-4 py-2 border border-slate-200">null（短路，不再访问 Profile）</td><td class="px-4 py-2 border border-slate-200">Profile 为 null 时也是 null</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">user?.Name.Length</td><td class="px-4 py-2 border border-slate-200">⚠️ 编译警告 + 若 user 非空但 Name 为 null 仍 NRE</td><td class="px-4 py-2 border border-slate-200">Name 非空才安全</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">user?.Name?.Length</td><td class="px-4 py-2 border border-slate-200">null</td><td class="px-4 py-2 border border-slate-200">Name 为 null 时也是 null</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">user?.profile?.city ?? "未知"</code> 就是 JS 的可选链 + 空值合并：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">user?.profile?.city ?? "未知"</code>——几乎一模一样的语法和短路规则（JS 使用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">?.</code> 和 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">??</code>）。区别是：C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">?[]</code> 用方括号而不是 JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">?.[]</code>；C# 还多了 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">??=</code> 与可空值类型这些面向强类型的设计。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 处理可能为 nil 的指针 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*User</code> 时必须逐层 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">if user != nil &amp;&amp; user.Profile != nil</code>，否则直接 panic；C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">?.</code> 相当于把这种逐层 nil 检查压缩成一个运算符。Go 里给 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">net/http</code> 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">r.Context()</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.QueryRow</code> 判空写惯了的同学，可以把它理解成「语法级防御」，但注意：C# 仍然建议连每一级都加 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">?.</code>，不要指望一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">?.</code> 保护整条链。
          </p>
        </aside>
      </section>

      <!-- 5. 可空引用类型 NRT -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          可空引用类型 (NRT)：string? 与编译期警告
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 8 引入了<strong>可空引用类型（Nullable Reference Types, NRT）</strong>。开启后（新建项目默认 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;Nullable&gt;enable&lt;/Nullable&gt;</code>，或文件顶部 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">#nullable enable</code>），编译器会区分：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code>：<strong>非空引用类型</strong>——你承诺它永远不为 null，可以直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Length</code> 不判空。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string?</code>：<strong>可空引用类型</strong>——明确告诉调用方「可能为 null」，用之前编译器会要求判空（警告 CS8602）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>流分析（flow analysis）</strong>：编译器跟着 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (x is not null)</code> 分支走——判空之后在分支内就按非空处理，无需再写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">!</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">#nullable enable / disable / restore</code>：按文件或代码块开关检查，方便老项目渐进迁移。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="nrtCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="nrtOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见警告编号</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">处理方式</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">CS8602</td><td class="px-4 py-2 border border-slate-200">对可能为 null 的引用直接解引用（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">s.Length</code>）</td><td class="px-4 py-2 border border-slate-200">先判空 / 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code></td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">CS8603</td><td class="px-4 py-2 border border-slate-200">可能返回 null，但方法签名声明返回非空</td><td class="px-4 py-2 border border-slate-200">改签名返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string?</code> 或返回兜底值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">CS8618</td><td class="px-4 py-2 border border-slate-200">非空属性 / 字段在构造函数结束时仍未赋值</td><td class="px-4 py-2 border border-slate-200">构造函数赋值、给默认值，或声明为可空 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">required</code></td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200 font-mono">CS8600</td><td class="px-4 py-2 border border-slate-200">把可能为 null 的值赋给非空变量</td><td class="px-4 py-2 border border-slate-200">使用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> 兜底或判空后再赋值</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>NRT 是<strong>纯编译期静态分析</strong>，不会改变运行时类型，也不会在运行时拦截 null（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">typeof(string) == typeof(string?)</code> 为 true）。<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">null!</code>（null-forgiving operator）只是<strong>对编译器撒谎</strong>「我保证它不为 null」——它不生成任何检查，骗过编译器后运行时 null 该崩还是崩。只有在真的确定（如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ArgumentNullException.ThrowIfNull</code> 之后、或框架保证注入）时才用。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>开启 NRT 后把警告当错误看：<strong>方法签名如实标注可空性</strong>——「可能没有」的参数/返回值就写 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">T?</code>，「永远有」就写 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">T</code>；能判空就用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">is null / is not null</code> 配合流分析，尽量少用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">!</code>。</p>
        </aside>
      </section>

      <!-- 6. 实战 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战：参数校验、空集合与配置读取
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端代码里 null 安全主要落在三处：<strong>① 公共方法入口</strong>——对必须非空的参数用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException.ThrowIfNull</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException.ThrowIfNullOrWhiteSpace</code> 尽早失败，报错带参数名；<strong>② 集合返回值</strong>——「没有元素」返回空集合而不是 null，调用方永不判空；<strong>③ 配置 / 外部输入</strong>——缺失项用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> 合并默认值，可选字段显式建模为可空。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="practiceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="practiceOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">ArgumentNullException</code> 像<strong>快递柜的扫码入口</strong>：没扫码（参数为 null）当场「滴」一声拒绝，提示「请放包裹」，而不是让包裹糊里糊涂进流程、在分拣中心才爆仓。<br/>
          「空集合 vs null」像<strong>冰箱里的鸡蛋盒</strong>：吃完了就格子空着（空集合，<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Count == 0</code>），而不是把整个鸡蛋盒扔掉（null）——拿盒子的人永远不用先确认「盒子在哪」。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ArgumentNullException.ThrowIfNull(x)</code> ≈ 表单提交前的必填校验，只不过它抛的是给<strong>开发者</strong>看的异常（编程错误），而不是给用户看的 400 提示（输入错误）；后者应返回业务错误或 400。<br/>
          「集合返回空数组而不是 null」≈ 前端写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const list = res.data ?? []</code> 的习惯——在 C# 里把这一层提前到<strong>被调用方</strong>：生产者保证不为 null，消费者就不需要到处写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">?.length ?? 0</code>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 后端惯用法是「空 slice 而不是 nil slice」返回给调用方（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">return []Item{}</code>），C# 对应返回 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Array.Empty&lt;string&gt;()</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">new List&lt;string&gt;()</code>。<br/>
          Go 里对必填参数常写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">if req.Body == nil { return ErrInvalid }</code>；C# 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ArgumentNullException.ThrowIfNull</code> 相当于一行完成判空 + 抛带参数名的异常，ASP.NET Core 的模型校验则会把坏输入转成 400。
          </p>
        </aside>
      </section>

      <!-- 7. 常见错误 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与最佳实践
        </h2>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="errorOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>无脑 .Value</strong>：只在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HasValue</code> 为 true 或已知非空时读 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code>；否则用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>?. 少写一层</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">user?.Profile.City</code> 只保护了 user；Profile 为 null 照样 NRE，要写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">user?.Profile?.City</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把 ?? 当「空值判断」</strong>：空字符串、0、false 都不是 null；字符串用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsNullOrWhiteSpace</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>滥用 null!</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">!</code> 不产生运行时检查，只关掉警告；每用一个都要能说出「为什么这里一定非空」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用异常表达用户输入错误</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException</code> 表示编程错误（调用方 bug）；用户传参缺失应该在校验层返回 400 / 业务错误码。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>关闭了 NRT（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">#nullable disable</code>）的文件里，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">string</code> 和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">string?</code> 完全等价，编译器<strong>不再给任何 null 警告</strong>——这时它退化回「oblivious」状态，风险全由运行时承担。迁移老项目时建议逐个文件开启，而不是全局关掉。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">.csproj</code> 里把可空检查升级为错误：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">&lt;Nullable&gt;enable&lt;/Nullable&gt;</code> + <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">&lt;WarningsAsErrors&gt;nullable&lt;/WarningsAsErrors&gt;</code>，防止新代码偷偷引入 CS8602 之类「先合并再修」的债务。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>记住三条工程铁律：<strong>① 可能没有就用可空类型显式表达</strong>（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">int?</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">string?</code>），别用 0 或 "" 假装缺失；<strong>② 集合永远返回空集合而不是 null</strong>；<strong>③ 入口处校验，内部信任</strong>——公共 API 边界做一次 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">ThrowIfNull</code>，之后就不必层层判空。</p>
        </aside>
      </section>

      <!-- 8. 小结 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">知识点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Nullable&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T?</code></td><td class="px-4 py-2 border border-slate-200">给值类型加「可能没有值」的能力；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HasValue</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValueOrDefault</code>，null 上读 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Value</code> 抛异常</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??=</code></td><td class="px-4 py-2 border border-slate-200">只在左边为 null 时生效；不处理 ""、0、false；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??=</code> 用于懒初始化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?[]</code></td><td class="px-4 py-2 border border-slate-200">空条件访问，遇到 null 短路返回 null；结果可空，链式每一级都要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code></td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200">NRT</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> 承诺非空、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string?</code> 显式可空；编译器流分析 + CS8602/CS8603 警告；运行时不变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">null 检查</td><td class="px-4 py-2 border border-slate-200">入口用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException.ThrowIfNull</code>；判空用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is null / is not null</code>；集合返回空集合；谨慎使用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null!</code></td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 leading-relaxed">
          一句话总结：<strong>把「可能没有值」这件事写进类型系统</strong>——值类型用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T?</code>，引用类型用 NRT 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string?</code>，再用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThrowIfNull</code> 在边界处处理它。这样大量 NullReferenceException 会在编译期就被拦下，而不是在线上日志里出现。
        </p>
        <p class="text-slate-600 leading-relaxed mt-3">
          延伸阅读：<Link :route="'csharp-3-1-enums'" text="枚举与位标志" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700! inline!" /> · <Link :route="'csharp-3-3-generics'" text="泛型基础与约束" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700! inline!" />
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-3-1-enums'" text="← 上一节：枚举与位标志" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-3-generics'" text="下一节：泛型基础与约束 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要可空类型" },
  { id: "sec-2", name: "Nullable<T> 成员" },
  { id: "sec-3", name: "?? 与 ??=" },
  { id: "sec-4", name: "?. 空条件运算符" },
  { id: "sec-5", name: "可空引用类型 (NRT)" },
  { id: "sec-6", name: "实战：参数校验与配置" },
  { id: "sec-7", name: "常见错误与最佳实践" },
  { id: "sec-8", name: "小结" },
]

const nullableBasicCode = `using System;

// 值类型默认不能为 null：int 默认是 0，无法区分「没有值」和「值是 0」
int score = 0;
Console.WriteLine($"int 默认: {score}");

// 加上 ? 就变成 Nullable<int>，可以表示「没有分数」
int? maybeScore = null;
Console.WriteLine($"has value? {maybeScore.HasValue}"); // False

// HasValue / Value / GetValueOrDefault
int? high = 95;
Console.WriteLine($"HasValue = {high.HasValue}");          // True
Console.WriteLine($"Value    = {high.Value}");             // 95
Console.WriteLine($"GetValueOrDefault() = {high.GetValueOrDefault()}"); // 95
Console.WriteLine($"null 的 GetValueOrDefault() = {maybeScore.GetValueOrDefault()}"); // 0
Console.WriteLine($"指定默认值 = {maybeScore.GetValueOrDefault(-1)}"); // -1

// Value 在 null 上会抛 InvalidOperationException
// （编译器看到可空类型直接读 .Value 会给出警告 CS8629）
try
{
    Console.WriteLine(maybeScore.Value);
}
catch (InvalidOperationException)
{
    Console.WriteLine("访问 null 的 .Value 抛出 InvalidOperationException");
}

// Nullable<T> 是泛型结构体，T? 只是语法糖
Nullable<int> same = high;
Console.WriteLine($"Nullable<int> 和 int? 是同一类型: {typeof(Nullable<int>) == typeof(int?)}");

// 装箱：null 的可空类型装箱后是 null 引用；有值的装箱成 T
object? boxedNull = maybeScore;
object? boxedValue = high;
Console.WriteLine($"boxedNull is null: {boxedNull is null}"); // True
Console.WriteLine($"boxedValue: {boxedValue}");               // 95

// 提升运算符：可空类型也能直接参与算术运算
int? next = high + 1;
Console.WriteLine($"high + 1 = {next}"); // 96
int? none = maybeScore + 1;
Console.WriteLine($"null + 1 = {(none is null ? "null" : none.ToString())}"); // null`

const nullableBasicOutput = `$ dotnet run
int 默认: 0
has value? False
HasValue = True
Value    = 95
GetValueOrDefault() = 95
null 的 GetValueOrDefault() = 0
指定默认值 = -1
访问 null 的 .Value 抛出 InvalidOperationException
Nullable<int> 和 int? 是同一类型: True
boxedNull is null: True
boxedValue: 95
high + 1 = 96
null + 1 = null`

const coalesceCode = `using System;

// ??：左边为 null 就用右边（只对可空类型/引用类型生效）
string? nick = null;
string display = nick ?? "匿名玩家";
Console.WriteLine(display); // 匿名玩家

int? retryCount = null;
int effective = retryCount ?? 3;
Console.WriteLine($"重试次数: {effective}"); // 3

// 注意：?? 只判断 null，不判断 0 / 空字符串 / false
string empty = "";
Console.WriteLine($"\\"\\" ?? \\"默认\\" = {empty ?? "默认"}"); // 输出空行

// ??=：只有在左边为 null 时才赋值（懒初始化）
string? cache = null;
cache ??= "从数据库加载";
Console.WriteLine(cache); // 从数据库加载
cache ??= "不会覆盖已有值";
Console.WriteLine(cache); // 从数据库加载

// ?. ：如果对象是 null，整条表达式短路返回 null，不抛 NullReferenceException
User? user = null;
Console.WriteLine(user?.Name ?? "未登录"); // 未登录
Console.WriteLine(user?.Profile?.City ?? "未知城市"); // 未知城市（链式短路）

user = new User { Name = "Alice", Profile = new Profile { City = "上海" } };
Console.WriteLine(user?.Name);                  // Alice
Console.WriteLine(user?.Profile?.City);         // 上海
Console.WriteLine(user?.Profile?.City?.Length); // 2

// ?[]：数组为 null 时短路
string[]? tags = null;
Console.WriteLine(tags?[0] ?? "没有标签"); // 没有标签

// 在调用前判空：事件/委托常用
Action? onClick = null;
onClick?.Invoke(); // 不执行，也不抛异常
Console.WriteLine("onClick?.Invoke() 安全通过");

// 链式 ??：取第一个非 null 的值
string? fromBody = null;
string? fromQuery = null;
string? fromHeader = "zh-CN";
Console.WriteLine($"语言: {fromBody ?? fromQuery ?? fromHeader ?? "en-US"}"); // zh-CN

class User
{
    public string? Name { get; init; }
    public Profile? Profile { get; init; }
}

class Profile
{
    public string? City { get; init; }
}`

const coalesceOutput = `$ dotnet run
匿名玩家
重试次数: 3
"" ?? "默认" =
从数据库加载
从数据库加载
未登录
未知城市
Alice
上海
2
没有标签
onClick?.Invoke() 安全通过
语言: zh-CN`

const nrtCode = `#nullable enable
using System;
using System.Collections.Generic;

// string（非空）: 承诺永远不为 null，编译器据此免去判空
// string?（可空）: 明确告诉调用方「这个值可能没有」
string GetDisplayName(string? input)
{
    // return input;   // ⚠️ 警告 CS8603: 可能返回 null
    return input ?? "未命名";
}

string? query = null; // 模拟 Console.ReadLine() 的返回值（它的签名就是 string?）
string name = query ?? "Guest";
Console.WriteLine($"name = {name} (长度 {name.Length})"); // 无需判空
Console.WriteLine(GetDisplayName(null)); // 未命名（可空入参 + ?? 兜底）

// 流分析：编译器跟着 if 分支走
string? raw = GetInput(); // 假设来自外部输入
if (raw is not null)
{
    Console.WriteLine(raw.ToUpper()); // 这里 raw 被视为非空，没有警告
}

// 可空参数 + 空集合规范
List<string> tags = ParseTags(null);
Console.WriteLine($"tags.Count = {tags.Count}"); // 0，而不是 null

static string? GetInput() => "hello";

static List<string> ParseTags(string? csv)
{
    if (string.IsNullOrWhiteSpace(csv))
        return new List<string>();     // ✅ 无数据就返回空集合，绝不返回 null
    return new List<string>(csv.Split(','));
}

// #nullable 可以按文件/代码块开关：
// 下面这段关闭后警告消失，但风险不再被检查
#nullable disable
string legacy = null;
Console.WriteLine(legacy == null ? "legacy 是 null" : legacy);
#nullable restore

// 回到启用状态：非法写法会重新触发警告
// string bad = null;   // ⚠️ 警告 CS8600`

const nrtOutput = `$ dotnet run
name = Guest (长度 5)
未命名
HELLO
tags.Count = 0
legacy 是 null`

const practiceCode = `using System;
using System.Collections.Generic;
using System.Linq;

// 1. 公共方法参数校验：尽早失败，报错信息明确
static void SendEmail(string to, string subject, string? body = null)
{
    ArgumentNullException.ThrowIfNull(to);            // .NET 6+，为 null 时抛 ArgumentNullException
    ArgumentException.ThrowIfNullOrWhiteSpace(subject);
    string content = body ?? "(无正文)";
    Console.WriteLine($"发送给 {to}: {subject} - {content}");
}

SendEmail("alice@example.com", "欢迎", null);
try
{
    SendEmail(null!, "测试");
}
catch (ArgumentNullException ex)
{
    Console.WriteLine($"参数校验拦截: {ex.ParamName}"); // to
}

// 2. 使用模式匹配而不是 == null / .Equals
static int GetLength(string? s) => s is null ? 0 : s.Length;
Console.WriteLine(GetLength(null));  // 0
Console.WriteLine(GetLength("abc")); // 3

// 3. 可选配置对象：属性默认值 + 合并
var opts = new ServerOptions();
var host = opts.Host ?? "0.0.0.0";
var port = opts.Port ?? 8080;
Console.WriteLine($"监听 {host}:{port}");

// 4. 集合：空集合代表「没有元素」，null 代表「调用方出错/不适用」
static int TotalPrice(IEnumerable<int>? prices)
    => prices?.Sum() ?? 0;
Console.WriteLine(TotalPrice(null));             // 0
Console.WriteLine(TotalPrice(new[] { 10, 20 })); // 30

// 5. null! 是告诉编译器「我知道它不为 null」，不是运行时检查
string? maybe = null;
string forced = maybe!;   // 编译通过，但运行时 forced 仍然是 null
Console.WriteLine(forced is null); // True —— null! 不会凭空造出值

// 6. 从环境变量式字典读取配置：缺失项用 ?? 合并默认值
var env = new Dictionary<string, string?>
{
    ["DB_HOST"] = "127.0.0.1",
    ["DB_PORT"] = null,
    ["DB_USER"] = "root",
};

string dbHost = env.GetValueOrDefault("DB_HOST") ?? "localhost";
int dbPort = int.TryParse(env.GetValueOrDefault("DB_PORT"), out var p) ? p : 3306;
string? password = env.GetValueOrDefault("DB_PASSWORD"); // 未配置，可能是 null

var cfg = new DbConfig(dbHost, dbPort, password);
Console.WriteLine(cfg);
Console.WriteLine($"password 是否已配置: {cfg.Password is not null}");
Console.WriteLine($"password 长度: {cfg.Password?.Length ?? 0}");

record DbConfig(string Host, int Port, string? Password)
{
    public override string ToString()
        => $"server={Host};port={Port};password={(Password is null ? "(空)" : "******")}";
}

class ServerOptions
{
    public string? Host { get; set; }
    public int? Port { get; set; }
}`

const practiceOutput = `$ dotnet run
发送给 alice@example.com: 欢迎 - (无正文)
参数校验拦截: to
0
3
监听 0.0.0.0:8080
0
30
True
server=127.0.0.1;port=3306;password=(空)
password 是否已配置: False
password 长度: 0`

const errorCode = `using System;
using System.Collections.Generic;

// ❌ 错误 1：可空值类型不能直接赋给非可空类型
int? maybe = null;
// int n = maybe;            // CS0266：无法隐式转换 int? -> int
int ok1 = maybe ?? 0;         // ✅
// int bad = maybe.Value;    // 编译通过，运行时 InvalidOperationException

// ❌ 错误 2：?. 不判断下一级对象
User? user = new User { Name = null };
// Console.WriteLine(user?.Name.Length); // NRE：user 非空，? 保护不到 Name
Console.WriteLine(user?.Name?.Length ?? 0); // ✅ 0

// ❌ 错误 3：?? 不会处理空字符串 / 0 / false
string input = "";
string result = input ?? "默认值";   // 仍然是 ""
Console.WriteLine($"结果长度: {result.Length}"); // 0
string fallback = string.IsNullOrEmpty(input) ? "默认值" : input;
Console.WriteLine(fallback); // 默认值

// ❌ 错误 4：NRT 只是编译期检查，运行时 null 依然能穿透
string nonNull = GetNull()!; // 编译期被 ! 骗过
Console.WriteLine(nonNull is null ? "运行时仍然是 null" : nonNull);

// ❌ 错误 5：把 null 集合直接交给调用方
List<string>? items = null;
Console.WriteLine($"空集合兜底: {(items ?? new List<string>()).Count}"); // 0

static string? GetNull() => null;

class User
{
    public string? Name { get; init; }
}`

const errorOutput = `$ dotnet run
0
结果长度: 0
默认值
运行时仍然是 null
空集合兜底: 0`
</script>

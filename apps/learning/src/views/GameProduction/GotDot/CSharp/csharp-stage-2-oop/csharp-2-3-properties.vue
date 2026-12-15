<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">属性与自动属性</h1>
          <p class="text-sm text-slate-500 mt-1">私有字段 + 属性：把校验、只读、计算与序列化统一收敛到访问器里</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段2 · 第3节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- ========== 1. 为什么需要属性 ========== -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要属性：把字段藏起来
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们学会了构造函数与对象初始化器。但如果类的字段直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code>，
          任何人都能把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">balance</code> 改成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-99999</code>，
          类的“状态不变量”形同虚设。<strong>属性（Property）</strong>就是 C# 给出的解决方案：
          对外看起来像字段一样读写，内部却是<strong>一对访问器方法</strong>（get / set），可以在里面做校验、计算、权限控制。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="syntaxCode" title="字段 vs 属性" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          编译器会把属性编译成元数据里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">get_Balance()</code> 和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">set_Balance(value)</code> 方法，调用方写的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">account.Balance</code> 只是语法糖。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed font-medium">一次赋值在运行时的完整流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>调用方写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">account.Deposit(500m)</code>，方法内部执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Balance += amount</code>。</li>
          <li>编译器生成对 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">get_Balance()</code> 与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">set_Balance(1500m)</code> 的调用。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">set</code> 访问器先校验 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">value &gt;= 0</code>，不合法立即抛异常。</li>
          <li>校验通过后才写入私有字段 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_balance</code>，对象始终保持合法状态。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 属性就像 JS 对象的 <code>get balance() / set balance(v)</code> 访问器，或者 Vue 的 <code>computed</code>：
            自动属性 <code>{ get; set; }</code> 等价于「私有字段 + 普通 getter/setter 语法糖」；
            <code>{ get; init; }</code> 类似 TypeScript 的 <code>readonly</code> 字段；
            <code>required</code> 类似 TS 接口里的必填字段。
            区别在于：Vue 的 <code>computed</code> 会缓存并自动追踪依赖，而 C# 计算属性每次访问都会重新执行 getter。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有属性，标准做法是私有字段 + <code>GetBalance() / SetBalance()</code> 方法（Go 靠首字母大小写控制导出）。
            C# 的属性本质就是这种 getter/setter 方法，只是编译器让你用字段语法调用，并且序列化库、ORM、数据绑定引擎会自动识别属性。
            Go 的 <code>json</code> 标签默认只序列化导出字段，C# 的 <code>System.Text.Json</code> 默认只序列化公共属性——这也是 C# 里推荐用属性而非公共字段的原因之一。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            字段是金库里的现金，属性是银行柜台窗口。你不能直接冲进金库拿钱，必须通过柜台：柜员会核对身份、检查余额、记录流水。
            <code>private set</code> 相当于「只有银行工作人员能从内部调账」，<code>init</code> 相当于「开户时一次性设定账户类型，之后不能改」。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面看一个完整的银行账户示例：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Balance</code>
          对外可读不可写（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">private set</code>），所有修改只能走
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Deposit</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Withdraw</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="bankAccountCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="bankAccountOutput" title="📟 Terminal" />
        </div>
      </section>

      <!-- ========== 2. 自动属性家族 ========== -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          自动属性家族：只读、init、required、私有 set、计算属性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不是每个属性都需要手写私有字段和校验。C# 提供了多种“语法糖”，按<strong>可变性</strong>从宽到严排列：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时可赋值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">{ get; set; }</td><td class="px-4 py-2 border border-slate-200">任意时刻</td><td class="px-4 py-2 border border-slate-200">可变的 DTO / 配置项</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">{ get; private set; }</td><td class="px-4 py-2 border border-slate-200">外部只读，类内部可改</td><td class="px-4 py-2 border border-slate-200">状态只允许通过方法改变（如余额）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">{ get; init; }</td><td class="px-4 py-2 border border-slate-200">对象初始化器 / 构造函数</td><td class="px-4 py-2 border border-slate-200">不可变数据模型、DTO</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">{ get; }</td><td class="px-4 py-2 border border-slate-200">声明处 / 构造函数</td><td class="px-4 py-2 border border-slate-200">创建后完全只读（如 GUID Id）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">required + { get; init; }</td><td class="px-4 py-2 border border-slate-200">初始化时必须显式赋值</td><td class="px-4 py-2 border border-slate-200">必填字段、防止漏填</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">X =&gt; 表达式</td><td class="px-4 py-2 border border-slate-200">只读，每次访问实时计算</td><td class="px-4 py-2 border border-slate-200">派生值（总额、全名）</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>自动属性</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public string Name { get; set; } = string.Empty;</code>——编译器自动生成隐藏后备字段，支持用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">= 默认值</code> 初始化。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>init 属性</strong>（C# 9）：只在对象初始化器和构造函数中可赋值，之后变成只读，适合“构造期决定、运行期不变”的数据。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>required 成员</strong>（C# 11）：配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Product { ... }</code>，漏写就编译报错（CS9035），比运行期抛异常更早发现。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>计算属性</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public decimal FinalPrice =&gt; Price * (1 - Discount);</code>——不占存储，永远与依赖字段一致，不会出现“忘了同步”的脏数据。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>表达式体访问器</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">get =&gt; _stock;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">set =&gt; _name = value;</code>，让简单访问器更紧凑。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>init</code> 和 <code>readonly</code> 只保证「引用/属性本身不能重新赋值」，<strong>不保证对象内容不可变</strong>。
            例如 <code>public List&lt;string&gt; Tags { get; init; } = new();</code>，外部依然可以 <code>obj.Tags.Add("x")</code>。
            要真正只读，应暴露 <code>IReadOnlyList&lt;string&gt;</code> 并在内部保留私有集合。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            在 Visual Studio / Rider 中输入 <code>prop</code> 回车可生成自动属性，<code>propfull</code> 回车可生成带私有字段的完整属性；
            自动属性需要默认值时直接用 <code>= 默认值;</code> 初始化，非常适合可空引用类型场景。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Product</code> 示例把上述写法串在一起：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Id</code> 是只读自动属性，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sku</code> 是 init 属性，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Name</code> 是 required + init，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FinalPrice</code> 是计算属性，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stock</code> 是带校验的完整属性。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="productCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="productOutput" title="📟 Terminal" />
        </div>
      </section>

      <!-- ========== 3. 索引器 ========== -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          索引器 indexer 简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>索引器（Indexer）</strong>是一种特殊的“带参数的属性”，让对象可以使用方括号
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj[key]</code> 读写。
          语法是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public T this[参数列表] { get; set; }</code>，
          在元数据中默认名字是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Item</code>。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>参数可以是任意类型，也可以有多个参数（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this[int row, int col]</code>），不同参数列表可以重载。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>索引器不能是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static</code>，也不是字段，本质仍是 get/set 方法。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>索引器<strong>不会被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Text.Json</code> 序列化</strong>，也不参与数据绑定。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="indexerCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="indexerOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            索引器有点像 JS 里用 <code>obj[key]</code> 动态读写属性，或者用 <code>Proxy</code> 拦截 <code>get/set</code>；
            也是 <code>Map</code> 的 <code>.get() / .set()</code> 的语法糖版本。C# 把这种能力正式定义为类成员，并支持在读写时加校验。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            当“不存在”是正常情况时，索引器应该返回默认值或用 <code>TryGetValue</code> 风格的方法，而不是直接抛
            <code>KeyNotFoundException</code>。示例里的 <code>ScoreBoard</code> 未登记玩家返回 0，就是一种友好的语义设计。
          </p>
        </aside>
      </section>

      <!-- ========== 4. 序列化与绑定 ========== -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          属性在序列化与绑定中的作用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          写后端时，属性不仅是封装工具，还是<strong>框架发现成员的“公开契约”</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Text.Json</code> 序列化 JSON、
          ASP.NET Core 的模型绑定（Model Binding）、EF Core 映射数据库列、WPF / Blazor 的数据绑定，默认都只看<strong>公共属性</strong>。
          理解了这一点，你就能解释“为什么字段没出现在 JSON 里”“为什么反序列化后值是空的”。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">序列化（写 JSON）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反序列化（读 JSON）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public get + set</td><td class="px-4 py-2 border border-slate-200">✅ 会输出</td><td class="px-4 py-2 border border-slate-200">✅ 会写入</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public get + init</td><td class="px-4 py-2 border border-slate-200">✅ 会输出</td><td class="px-4 py-2 border border-slate-200">✅ 会写入（.NET 5+）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public get 计算属性</td><td class="px-4 py-2 border border-slate-200">✅ 会输出（除非 [JsonIgnore]）</td><td class="px-4 py-2 border border-slate-200">❌ 无 setter，被忽略</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public get + private set</td><td class="px-4 py-2 border border-slate-200">✅ 会输出</td><td class="px-4 py-2 border border-slate-200">❌ 默认不写入（需 [JsonInclude]）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public 字段</td><td class="px-4 py-2 border border-slate-200">❌ 默认忽略</td><td class="px-4 py-2 border border-slate-200">❌ 默认忽略</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private 字段 / 索引器</td><td class="px-4 py-2 border border-slate-200">❌</td><td class="px-4 py-2 border border-slate-200">❌</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          常用的序列化特性：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[JsonPropertyName("user_id")]</code>
          把 C# 的 PascalCase 属性映射成蛇形 JSON 字段，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[JsonIgnore]</code>
          把密码哈希、计算属性等敏感或冗余字段排除出 JSON。下面是一个完整示例：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="jsonCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="jsonOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            计算属性只要有 public getter 就会被序列化进 JSON。若 <code>DisplayName</code> 没有加 <code>[JsonIgnore]</code>，
            它会出现在输出里；而反序列化时因为没有 setter 又被静默丢弃——看似无害，却可能让前端拿到多余字段或让 API 契约失控。
            序列化模型上，<strong>只读派生属性记得加 <code>[JsonIgnore]</code></strong>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>encoding/json</code> 靠首字母大写的导出字段 + <code>json:"user_id"</code> 标签；
            C# 的 <code>System.Text.Json</code> 靠公共属性 + <code>[JsonPropertyName]</code> 特性。
            Go 的 <code>json:"-"</code> 对应 C# 的 <code>[JsonIgnore]</code>。
            两者都在“把领域对象暴露给序列化器”时提醒你：<strong>成员可见性就是 API 契约</strong>。
          </p>
        </aside>
      </section>

      <!-- ========== 5. 属性 vs 字段与常见错误 ========== -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          属性 vs 字段与常见错误
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字段（Field）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性（Property）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">本质</td><td class="px-4 py-2 border border-slate-200">直接存储槽</td><td class="px-4 py-2 border border-slate-200">get / set 方法 + 可选后备字段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">校验与拦截</td><td class="px-4 py-2 border border-slate-200">无法拦截</td><td class="px-4 py-2 border border-slate-200">可在访问器中校验、计算、记录日志</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">默认可见性</td><td class="px-4 py-2 border border-slate-200">private</td><td class="px-4 py-2 border border-slate-200">private（显式写 public 才公开 getter/setter）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">序列化 / 绑定</td><td class="px-4 py-2 border border-slate-200">默认忽略</td><td class="px-4 py-2 border border-slate-200">公共属性自动参与</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">重命名 / 重构</td><td class="px-4 py-2 border border-slate-200">常被外部直接引用</td><td class="px-4 py-2 border border-slate-200">只读属性可转向计算属性，调用方无感</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">典型角色</td><td class="px-4 py-2 border border-slate-200">私有的内部状态（<code>_count</code>）</td><td class="px-4 py-2 border border-slate-200">对外数据接口（<code>Count</code>）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告 1：公开字段是“技术债种子”。</strong>
            一旦写了 <code>public decimal Balance;</code>，外部代码就会直接依赖它。等你想加校验或改成计算属性时，
            二进制兼容性和调用方源码都可能被破坏；而且 <code>System.Text.Json</code> 默认根本不序列化字段，
            你会困惑“为什么 API 返回空对象”。<strong>从第一天起就用属性。</strong>
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告 2：属性与后备字段同名，访问器递归到自身。</strong>
            写 <code>public int Age { get =&gt; Age; set =&gt; Age = value; }</code> 不会报编译错误，但运行时会无限递归直到
            <code>StackOverflowException</code> 崩溃。正确写法是后备字段用不同名字（如 <code>_age</code> 或 <code>age</code>），
            并让 getter/setter 明确指向它：<code>get =&gt; _age; set =&gt; _age = value;</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告 3：别在 getter 里做重活或有副作用。</strong>
            getter 应当廉价、幂等、不修改状态、不访问数据库/网络；setter 里的校验要快速失败。
            计算属性 <code>Total</code> 每次访问都会重新遍历计算——若对象很大且被高频读取，
            应在数据变化时缓存到字段，而不是在 getter 里偷偷做昂贵操作。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong><br/>
            1）字段一律 <code>private</code>，对外只暴露必要属性；<br/>
            2）能用不可变就用不可变：<code>required</code> + <code>{ get; init; }</code> 建模 DTO 与配置；<br/>
            3）需要受控修改时用 <code>{ get; private set; }</code> + 业务方法，不要暴露公共 setter；<br/>
            4）集合属性对外返回 <code>IReadOnlyList&lt;T&gt;</code> 或只读视图，不直接返回 <code>List&lt;T&gt;</code>；<br/>
            5）派生值用计算属性，避免多处手动同步。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            把已有的公共字段重构为属性时，可以用 IDE 的「封装字段（Encapsulate Field）」重构（VS 中 <code>Ctrl+R, E</code>），
            自动生成私有字段 + 属性并改写所有引用；配合 <code>dotnet build</code> 检查编译错误，比手改安全得多。
          </p>
        </aside>
      </section>

      <!-- ========== 6. 小结 ========== -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>属性是 get/set 的语法糖</strong>：对外用法像字段，底层是方法，可校验、可计算、可控制可见性。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>按可变性选写法</strong>：<code>{ get; set; }</code> → <code>{ get; init; }</code> → <code>{ get; }</code>，越不可变越安全；<code>required</code> 让漏赋值在编译期暴露。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>私有 set 是状态封装的核心</strong>：余额、库存这类不变量只能通过业务方法变更。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>计算属性不存数据</strong>：始终从依赖字段实时推导，消除同步负担；但别在 getter 里做昂贵操作。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>索引器</strong>让对象支持 <code>obj[key]</code> 访问，本质也是属性，但默认不参与 JSON 序列化。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>序列化 / 绑定只看公共属性</strong>：用 <code>[JsonPropertyName]</code> 映射字段名、<code>[JsonIgnore]</code> 隐藏敏感或派生字段。</span>
          </li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节将深入 <strong>访问修饰符与封装</strong>，看看属性背后更完整的可见性规则：public / private / protected / internal / protected internal / private protected。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'csharp-2-2-constructors'" text="← 上一节：构造函数与对象初始化器" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-2-4-access-modifiers'" text="下一节：访问修饰符与封装 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要属性" },
  { id: "sec-2", name: "自动属性家族" },
  { id: "sec-3", name: "索引器 indexer" },
  { id: "sec-4", name: "序列化与绑定" },
  { id: "sec-5", name: "属性 vs 字段与常见错误" },
  { id: "sec-6", name: "小结" },
]

const syntaxCode = `// ❌ 公开字段：任何人可以乱改，无法加校验
public decimal Balance;

// ✅ 私有字段 + 属性：读写必须走访问器
private decimal _balance;
public decimal Balance
{
    get => _balance;
    private set
    {
        if (value < 0)
            throw new InvalidOperationException("余额不能为负");
        _balance = value;
    }
}`

const bankAccountCode = `using System;

var account = new BankAccount("Alice", 1000m);
Console.WriteLine($"账户: {account.Owner}, 余额: {account.Balance:F2}");

account.Deposit(500m);
Console.WriteLine($"存款 500 后余额: {account.Balance:F2}");

try
{
    account.Withdraw(2000m);
}
catch (InvalidOperationException e)
{
    Console.WriteLine($"取款失败: {e.Message}");
}

Console.WriteLine($"最终余额: {account.Balance:F2}");

// account.Balance = 999999m;   // 编译错误 CS0200：没有公共 setter
// Console.WriteLine(account._balance); // 编译错误 CS0122：private 字段不可见

public class BankAccount
{
    // 私有字段：真正的数据存放处
    private decimal _balance;

    // 只读自动属性：构造函数中赋值，之后不变
    public string Owner { get; }

    // 完整属性：get 公开；set 私有，只能由类内部调用
    public decimal Balance
    {
        get => _balance;
        private set
        {
            if (value < 0)
                throw new InvalidOperationException("余额不能为负");
            _balance = value;
        }
    }

    public BankAccount(string owner, decimal initialBalance)
    {
        if (string.IsNullOrWhiteSpace(owner))
            throw new ArgumentException("户主不能为空", nameof(owner));

        Owner = owner;
        Balance = initialBalance;   // 类内部可访问 private set
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "存款金额必须大于 0");
        Balance += amount;          // 走 public get + private set
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "取款金额必须大于 0");
        if (amount > Balance)
            throw new InvalidOperationException("余额不足");
        Balance -= amount;
    }
}`

const bankAccountOutput = `账户: Alice, 余额: 1000.00
存款 500 后余额: 1500.00
取款失败: 余额不足
最终余额: 1500.00`

const productCode = `using System;

var product = new Product
{
    Sku = "SKU-001",
    Name = "机械键盘",
    Price = 399m,
    Discount = 0.1m,
    Stock = 10
};

Console.WriteLine($"商品: {product.Name} ({product.Sku})");
Console.WriteLine($"原价: {product.Price:F2} 元, 折后: {product.FinalPrice:F2} 元");
Console.WriteLine($"库存: {product.Stock} 件");

product.Stock = 7;
Console.WriteLine($"调整后库存: {product.Stock} 件");

try
{
    product.Stock = -1;
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("拦截非法库存: 库存不能为负数");
}

Console.WriteLine($"商品 ID 非空: {product.Id != Guid.Empty}");

// product.Id = Guid.NewGuid(); // 编译错误 CS8852：init 属性初始化后不可改
// product.Name = "鼠标";        // 编译错误 CS8852
// new Order { Amount = 1m };    // 编译错误 CS9035：缺少 required 的 Customer

public class Product
{
    // 只读自动属性：声明时初始化，之后不能赋值
    public Guid Id { get; } = Guid.NewGuid();

    // init 属性：对象初始化器可赋值
    public string Sku { get; init; } = string.Empty;

    // required + init：创建对象时必须显式赋值
    public required string Name { get; init; }

    public decimal Price { get; init; }
    public decimal Discount { get; init; }

    // 表达式体计算属性：不存数据，每次访问实时计算
    public decimal FinalPrice => Price * (1 - Discount);

    // 完整属性：私有字段 + 带校验的 setter
    private int _stock;

    public int Stock
    {
        get => _stock;
        set
        {
            if (value < 0)
                throw new ArgumentOutOfRangeException(nameof(value), "库存不能为负数");
            _stock = value;
        }
    }
}

public class Order
{
    public required string Customer { get; init; }
    public decimal Amount { get; set; }
}`

const productOutput = `商品: 机械键盘 (SKU-001)
原价: 399.00 元, 折后: 359.10 元
库存: 10 件
调整后库存: 7 件
拦截非法库存: 库存不能为负数
商品 ID 非空: True`

const indexerCode = `using System;
using System.Collections.Generic;

var board = new ScoreBoard();
board["Alice"] = 95;
board["Bob"] = 88;

Console.WriteLine($"Alice 得分: {board["Alice"]}");
Console.WriteLine($"未登记玩家得分: {board["Nobody"]}");

try
{
    board["Alice"] = -5;
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("拦截: 分数不能为负数");
}

Console.WriteLine($"Alice 仍为: {board["Alice"]}");

public class ScoreBoard
{
    private readonly Dictionary<string, int> _scores = new();

    // 索引器：this[string name]，用 obj[name] 读写
    public int this[string name]
    {
        get => _scores.TryGetValue(name, out int score) ? score : 0;
        set
        {
            if (value < 0)
                throw new ArgumentOutOfRangeException(nameof(value), "分数不能为负数");
            _scores[name] = value;
        }
    }
}`

const indexerOutput = `Alice 得分: 95
未登记玩家得分: 0
拦截: 分数不能为负数
Alice 仍为: 95`

const jsonCode = `using System;
using System.Text.Json;
using System.Text.Json.Serialization;

var user = new UserDto
{
    Id = 1,
    Name = "Alice",
    Email = "alice@example.com",
    PasswordHash = "sha256:secret"
};

var options = new JsonSerializerOptions { WriteIndented = true };
string json = JsonSerializer.Serialize(user, options);
Console.WriteLine(json);

string input = """
{
  "user_id": 2,
  "name": "Bob",
  "email": "bob@example.com"
}
""";

UserDto? loaded = JsonSerializer.Deserialize<UserDto>(input);
Console.WriteLine($"反序列化: {loaded?.Id} / {loaded?.Name} / {loaded?.Email}");
Console.WriteLine($"显示名: {loaded?.DisplayName}");

public class UserDto
{
    // JSON 字段名映射：user_id 对应 C# 的 Id
    [JsonPropertyName("user_id")]
    public int Id { get; init; }

    [JsonPropertyName("name")]
    public string Name { get; init; } = string.Empty;

    [JsonPropertyName("email")]
    public string Email { get; init; } = string.Empty;

    // 敏感字段：序列化、反序列化都排除
    [JsonIgnore]
    public string PasswordHash { get; init; } = string.Empty;

    // 计算属性：不存储，也不希望出现在 JSON 里
    [JsonIgnore]
    public string DisplayName => $"{Name} <{Email}>";
}`

const jsonOutput = `{
  "user_id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
反序列化: 2 / Bob / bob@example.com
显示名: Bob <bob@example.com>`
</script>

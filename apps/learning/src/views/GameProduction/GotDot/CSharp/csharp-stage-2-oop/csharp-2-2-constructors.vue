<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🔧 构造函数与对象初始化器</h1>
          <p class="text-sm text-slate-500 mt-1">让 new 出来的对象一开始就处于合法、完整的状态</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段2 · 第2节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要构造函数：默认构造函数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>构造函数（constructor）</strong>是类里一种特殊的方法：名字必须和类名完全相同、没有返回值（连
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">void</code> 都不写），
          在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 创建对象时由运行时<strong>自动调用</strong>，不能像普通方法那样显式调用。
          它的职责只有一个：<strong>把对象初始化到合法状态</strong>，需要外部传入的数据通过参数拿进来。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          编译器很贴心：<strong>如果一个类没有声明任何构造函数，编译器会自动生成一个 public 无参构造函数</strong>，
          里面什么都不做（字段保留默认值：数值为 0、bool 为 false、引用为 null）。这就是上一节
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Hero()</code> 能编译通过的原因。
          但<strong>一旦你自己写了任意一个构造函数，这个自动生成的无参构造就消失了</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeDefaultCtor" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outDefaultCtor" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类里声明的构造函数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">编译器是否自动生成无参构造</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">new Foo() 能否编译</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">一个都没有</td>
                <td class="px-4 py-2 border border-slate-200">✅ 生成 public Foo() { }</td>
                <td class="px-4 py-2 border border-slate-200">✅ 可以</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">只有带参构造 Foo(string name)</td>
                <td class="px-4 py-2 border border-slate-200">❌ 不生成</td>
                <td class="px-4 py-2 border border-slate-200">❌ 编译错误 CS7036</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">静态构造函数 static Foo()</td>
                <td class="px-4 py-2 border border-slate-200">✅ 仍会生成（静态构造不算实例构造）</td>
                <td class="px-4 py-2 border border-slate-200">✅ 可以</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          构造函数就像<strong>新车出厂流程</strong>：<code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs">new</code> 只是把车壳造出来（字段清零），
          构造函数负责装好发动机、加满油、贴好车架号（<code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs">Plate = plate</code>）。
          默认构造函数 = 什么都不装的出厂流程，车能发动但缺零件；带参构造函数 = 按订单配置（颜色、排量）装配。
          对象初始化器则是车出厂后<strong>再加装选配</strong>。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          几乎就是 TS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class Account { constructor(owner, balance) { ... } }</code>，
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Account("小红", 200)</code> 写法一致。
          区别：JS 没有构造函数重载（同名只能一个），需要靠默认参数或工厂函数；C# 支持真正的<strong>构造函数重载</strong>，
          而且声明了带参构造后 JS 仍能 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Account()</code> 得到一堆 undefined，
          C# 则直接在编译期报错，逼你补全参数。</p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          构造函数重载与 this 链式调用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个类可以定义多个<strong>参数列表不同</strong>的构造函数，这就是<strong>构造函数重载</strong>：
          调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new User("阿强")</code> 时，编译器按实参个数和类型挑选匹配的那一个。
          常见需求是「只要传名字，其他字段用默认值」。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果每个重载都复制一份赋值逻辑，改默认值时要改好几处。C# 用
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: this(...)</code> <strong>构造函数初始化器</strong>让一个构造函数「转调」另一个构造函数：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public User(string name) : this(name, 1, "player") { }</code>
          意思是「先调用三参构造函数完成初始化，再执行我的函数体」。
          最终<strong>所有初始化逻辑只写在一处</strong>（通常叫主构造函数），其他重载只是薄薄的转发层。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeChaining" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outChaining" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>执行流程拆解</strong>（以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new User("游客")</code> 为例）：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译器匹配到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">User(string name)</code>。</li>
          <li>发现它有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: this(name, 1, "player")</code>，于是先调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">User(string, int, string)</code>。</li>
          <li>三参构造函数体执行：给 Name / Level / Role 赋值并打印日志。</li>
          <li>三参构造函数返回，接着执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">User(string)</code> 的空函数体 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ }</code>。</li>
          <li>对象创建完成，引用返回给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">guest</code>。</li>
        </ol>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 struct 没有构造函数，社区约定用工厂函数 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func NewUser(name string) *User</code> 代替。
          想要「可选配置」时，Go 通常用 <strong>Functional Options</strong>：
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">NewServer(WithPort(8080), WithTLS())</code>，或干脆暴露字段让调用方写
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">&amp;User{Name: "x", Level: 1}</code>。
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">new User { Level = 1 }</code> 对象初始化器最像后者，
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">: this(...)</code> 链式重载则把默认值收拢在类型内部，不会出现 Go 里「零值可用但未校验」的隐患。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">: this(...)</code> 必须指向<strong>另一个真实存在且参数匹配</strong>的构造函数，
          不能自己调自己形成环，否则编译报错 CS0516；它也只能出现在构造函数签名后，不能写进函数体。
          另外 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">: base(...)</code>（调父类构造）和 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">: this(...)</code> 一次只能用一个。</p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          对象初始化器与集合初始化器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果类有很多可选字段，为每种组合写重载太啰嗦。<strong>对象初始化器</strong>允许你在
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 之后用花括号按名字给<strong>可写成员</strong>赋值：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Item { Name = "铁剑", Price = 120m }</code>。
          它本质上是语法糖——编译器会生成「先调用无参构造函数，再逐条赋值」的代码，<strong>执行顺序一定是构造函数体在前、初始化器赋值在后</strong>，
          所以构造函数里还看不到初始化器设的值。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>集合初始化器</strong>是同一思路的延伸：对实现了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable</code> 且带
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add</code> 方法的集合（如
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;K,V&gt;</code>），
          花括号里的每一项会被翻译成一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add(...)</code> 调用；
          字典还可以用索引器 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">["key"] = value</code> 初始化。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeInitializer" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outInitializer" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          对象初始化器 ≈ TS 里「先 new 再 Object.assign」或直接写对象字面量
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const item = { name: "铁剑", price: 120 }</code>，
          但 C# 的对象必须先有类型、先跑构造函数，初始化器只是在构造完成后逐个 setter。
          集合初始化器 ≈ 数组/Map 字面量 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[a, b]</code>、
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Map([["铁剑", 120]])</code>。区别是 C# 里花括号里写的是 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Item { ... }</code> 而不是裸字面量。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          对象初始化器只能给<strong>可访问且可写</strong>的字段/属性赋值。像 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">public string Name { get; }</code> 这种只读属性、
          或 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">private set</code> 的属性，在初始化器里写会编译失败 CS0200；
          它也不能调用普通方法（<code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">new Item { Print() }</code> 不合法）。
          需要"必须先赋值、不能省略"的字段，C# 11+ 可用 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">required</code> 修饰，漏写会在编译期报错。</p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          静态构造函数与主构造函数（C# 12）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>静态构造函数</strong>用来初始化类级别的静态字段。它没有访问修饰符、没有参数、不能手动调用，
          由运行时保证<strong>在第一次访问该类型时自动执行，且整个进程生命周期只执行一次</strong>（CLR 内部有线程安全保证）。
          适合加载全局配置、初始化只读字典等一次性工作。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>主构造函数（Primary Constructor，C# 12 / .NET 8）</strong>把构造参数直接写在类名后的括号里：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class Product(string name, decimal price) { ... }</code>。
          它的参数作用域覆盖整个类体，可以在字段/属性初始化器或方法里使用；但注意<strong>参数本身不是字段</strong>，
          如果实例化后还需要访问该值，必须显式声明属性或字段保存它。类和结构体都支持，非常省样板代码。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeStaticPrimary" title="Program.cs（需要 .NET 8 / C# 12 及以上）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outStaticPrimary" title="📟 Terminal" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的包级变量初始化 + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func init()</code> 对应静态构造函数：程序启动时自动跑一次，
          但 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">init()</code> 是包维度且在 main 之前；C# 的静态构造是<strong>类型维度</strong>、懒加载到首次使用时才触发，
          也可以配合 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Lazy&lt;T&gt;</code> 实现线程安全单例。Go 没有「主构造函数」语法，
          但 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type Product struct { name string; price float64 }</code> + 工厂函数 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">NewProduct(...)</code>
          的组合，和 primary constructor 的「声明即构造签名」思路接近。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          静态构造函数的触发时机是「首次访问类型的静态成员 / 首次创建实例 / 首次调用该类型上声明的静态方法」。
          单纯使用类型名做 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">typeof(DbConfig)</code> 或声明变量并不触发。
          如果你的项目 SDK 低于 .NET 8，主构造函数会编译失败，请退回到普通构造函数写法。</p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          析构函数、Dispose 与构造顺序
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象的<strong>开始</strong>由构造函数掌控，<strong>结束</strong>则分两条路：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>析构函数（finalizer，语法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">~ClassName()</code>）</strong>：GC 回收对象前若发现它有终结器，会先调用它。它<strong>没有参数、不能重载、时机完全不确定</strong>，只用于兜底释放非托管资源。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>IDisposable.Dispose()</strong>：确定性释放的正式方案。实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 后，配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 语句/声明，离开作用域立即释放（即使抛异常也会释放），等价于 try-finally。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeDispose" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outDispose" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          析构函数语法长这样（<strong>仅作语法展示，不要照抄到普通业务类上</strong>——没有非托管句柄就不该写终结器）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeFinalizer" title="FinalizerDemo.cs（仅语法示意）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outFinalizer" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>完整构造顺序</strong>（从 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 到销毁）：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>静态阶段（仅第一次使用该类型时）</strong>：静态字段初始化器按声明顺序执行 → 静态构造函数体执行。</li>
          <li><strong>实例分配</strong>：在托管堆分配内存，所有字段设为默认值。</li>
          <li><strong>实例字段初始化器</strong>：按声明顺序执行（若用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: this(...)</code>，只在实际构造链的最底层执行一次）。</li>
          <li><strong>构造函数体</strong>：先执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: this(...)</code> 指向的目标构造函数体，再执行当前构造函数体。</li>
          <li><strong>对象初始化器赋值</strong>：构造函数全部完成后，按书写顺序逐个赋值<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new T { A = 1, B = 2 }</code>。</li>
          <li><strong>使用 → 销毁</strong>：优先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 触发 Dispose；否则等待 GC 回收，有终结器的在回收前执行终结器。</li>
        </ol>
        <p class="text-slate-600 mb-4 leading-relaxed">
          补一句继承的情况：C# 中子类实例字段初始化器先于基类构造函数执行，之后才进入基类构造 → 子类构造体
          （这一点和 Java 相反，后续学继承时还会遇到）。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IDisposable + using</code> 就像 TS 的
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try { ... } finally { cleanup() }</code> 的语法糖；
          Node 里流/数据库连接用完要 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await close()</code>，C# 里就是
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">using</code> 块结束时自动调用 Dispose。
          析构函数 ≈ Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">FinalizationRegistry</code> 回调：
          时机不可控，只能兜底，不能当正常清理逻辑用。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer file.Close()</code> 和 C# 的
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">using var f = File.Open(...)</code> 解决同一个问题：
          <strong>保证函数退出前释放资源</strong>。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Closer</code> 接口 ≈ C# 的
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IDisposable</code> 接口。Go 没有析构函数，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">runtime.SetFinalizer</code>
          也与 C# finalizer 一样不推荐依赖；数据库连接池（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">database/sql</code> 的 Close）在两边都要显式关闭。</p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战：服务器配置对象与会话资源
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本节所有概念放进一个贴近后端的例子：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ServerOptions</code>
          提供三个构造函数重载，全部通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: this(...)</code> 汇聚到三参主构造函数，
          在主构造函数里做<strong>参数校验</strong>；可选字段用对象初始化器补；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Session</code>
          实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code>，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 块保证会话一定关闭。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codePractical" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outPractical" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          <strong>构造即合法</strong>——在构造函数里校验参数（端口范围、非空字符串、余额非负），不合法立刻抛
          <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">ArgumentException</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">ArgumentOutOfRangeException</code>，
          绝不允许创建出「半成品对象」等以后再出问题。多个重载时用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">: this(...)</code>
          收敛到唯一一个做校验和赋值的主构造函数；可选字段才交给对象初始化器。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          构造函数校验就像<strong>入职登记</strong>：身份证、岗位、工牌必须当场核对齐全（不合法直接拒绝入职），
          而不是先进公司再发现没工牌。对象初始化器像入职后<strong>自己再去领电脑、配门禁</strong>——可选、事后补，
          但核心身份（构造函数参数）已经定了，改不了。</p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与避坑
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：写了带参构造后，new Foo() 突然编译不过</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">class User { public User(string name) { ... } }</code> 之后调用
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">new User()</code> 报 CS7036。
          需要无参构造就显式补一个（最好转发到主构造）；或者给参数加默认值。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：在构造函数里以为对象初始化器已经生效</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">new Item { Stock = 5 }</code> 执行顺序是「先构造，后赋值」。
          如果构造函数里读取 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">Stock</code> 做校验，它还是默认值 0。
          必须在构造时确定的依赖，放进构造函数参数。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：在构造函数里做重活或调用可重写方法</strong><br/>
          构造函数里做网络 IO、读大文件会让 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">new</code> 变慢且容易抛异常，产生半初始化对象；
          调用虚方法（<code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">virtual</code>）更危险，子类字段还没初始化就可能被调到。
          构造函数只做轻量的赋值与校验，重活交给单独方法或工厂。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：以为加了析构函数就会及时清理</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">~MyClass()</code> 何时执行完全由 GC 决定，程序退出时甚至可能不执行；
          且带终结器的对象需要额外 GC 轮次才能回收，性能更差。持有文件/连接请实现
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">IDisposable</code> 并用 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">using</code>，
          Dispose 里记得 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">GC.SuppressFinalize(this)</code>。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：静态构造函数写法不对 / 抛异常</strong><br/>
          静态构造不能加 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">public</code>、不能有参数、不能手动调用。
          更严重的是它一旦抛异常，类型会被标记为初始化失败，之后每次访问都抛
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">TypeInitializationException</code>，很难调试——别把可能失败的 IO 放进静态构造。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 6：以为主构造函数的参数就是字段</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">class Product(string name)</code> 里的 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">name</code>
          只是构造参数，不能写 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">product.name</code>。
          需要对外暴露就写 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">public string Name { get; } = name;</code>；
          只在方法里用到参数也可以直接捕获，但每次访问都会重新读取构造时传入的值，语义要清楚。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          参数默认值也能减少重载数量，例如 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">public User(string name, int level = 1, string role = "player")</code>，
          但注意默认值是在<strong>编译期</strong>嵌入调用方的，改了默认值需要重新编译所有调用方；跨程序集/公共库优先用
          <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">: this(...)</code> 重载链更稳妥。</p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>构造函数</strong>与类同名、无返回值，在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 时自动调用，负责把对象初始化到合法状态。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>默认构造函数</strong>只在类里没有任何构造函数时由编译器生成；声明了任意构造函数后需自己补无参版本。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>重载 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: this(...)</code></strong>：把初始化逻辑收敛到唯一主构造函数，其他重载转发默认值。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>对象初始化器 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ A = 1 }</code></strong>（先构造后赋值）与<strong>集合初始化器</strong>（逐项调用 Add / 索引器）是简洁赋值的语法糖。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>静态构造函数</strong>首次访问类型时执行一次、无参数无修饰符；<strong>C# 12 主构造函数</strong>把参数写进类签名，需显式保存成属性/字段。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>析构函数不可靠，Dispose + using 才是确定性释放</strong>；构造顺序：静态初始化 → 字段初始化器 → 构造函数体 → 对象初始化器赋值 → 使用 → Dispose/GC。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 下一步：</strong>
          本节示例里 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">public string Name { get; } = name;</code> 已经悄悄用上了属性。
          下一节 <strong>属性与自动属性</strong> 会正式讲：为什么字段要包成属性、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">get/set</code> 访问器、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">init</code>、
          表达式属性、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">required</code>，以及属性如何配合对象初始化器写出更安全的 API。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-2-1-classes-objects'" text="← 上一节：类与对象" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-2-3-properties'" text="下一节：属性与自动属性 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要构造函数与默认构造" },
  { id: "sec-2", name: "重载与 this 链式调用" },
  { id: "sec-3", name: "对象初始化器与集合初始化器" },
  { id: "sec-4", name: "静态构造与主构造函数" },
  { id: "sec-5", name: "析构、Dispose 与构造顺序" },
  { id: "sec-6", name: "实战：服务器配置与会话" },
  { id: "sec-7", name: "常见错误" },
  { id: "sec-8", name: "小结" },
]

const codeDefaultCtor = `using System;

// 1) 没有声明任何构造函数的类：编译器自动生成 public Account() { }
var a = new Account();
a.Owner = "小明";
a.Balance = 100m;
Console.WriteLine($"{a.Owner} 余额 {a.Balance}");

// 2) 声明了带参构造函数的类：必须按签名传参
var b = new Account("小红", 200m);
Console.WriteLine($"{b.Owner} 余额 {b.Balance}");

// 3) 同时手写无参构造，链到主构造函数给默认值
var c = new Account();
Console.WriteLine($"默认账户: {c.Owner} 余额 {c.Balance}");

class Account
{
    public string Owner { get; set; } = "未命名";
    public decimal Balance { get; set; }

    // 规律：不写任何构造 → 编译器免费送一个无参构造；
    // 一旦写了任何一个构造 → 编译器不再自动生成

    // 无参构造转调主构造
    public Account() : this("游客", 0m) { }

    // 主构造函数：唯一真正做初始化的地方
    public Account(string owner, decimal balance)
    {
        if (balance < 0)
            throw new ArgumentOutOfRangeException(nameof(balance), "余额不能为负");
        Owner = owner;
        Balance = balance;
    }
}`

const outDefaultCtor = `小明 余额 100
小红 余额 200
默认账户: 游客 余额 0`

const codeChaining = `using System;

// 三个重载按传参不同分别命中
var guest = new User("游客");               // -> this(name, 1, "player")
var normal = new User("阿强", 5);           // -> this(name, level, "player")
var admin = new User("管理员", 99, "admin"); // 直接命中主构造

Console.WriteLine(guest);
Console.WriteLine(normal);
Console.WriteLine(admin);

class User
{
    public string Name { get; }
    public int Level { get; }
    public string Role { get; }

    // 薄转发层：只负责补默认值，不写任何赋值逻辑
    public User(string name) : this(name, 1, "player") { }
    public User(string name, int level) : this(name, level, "player") { }

    // 主构造函数：所有初始化逻辑集中在这里
    public User(string name, int level, string role)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("名字不能为空", nameof(name));
        Name = name;
        Level = level;
        Role = role;
        Console.WriteLine($"[构造] {Name} 初始化完成");
    }

    public override string ToString() => $"{Name} | Lv.{Level} | {Role}";
}`

const outChaining = `[构造] 游客 初始化完成
[构造] 阿强 初始化完成
[构造] 管理员 初始化完成
游客 | Lv.1 | player
阿强 | Lv.5 | player
管理员 | Lv.99 | admin`

const codeInitializer = `using System;
using System.Collections.Generic;

// 对象初始化器：先执行构造函数，再按顺序给可写成员赋值
var sword = new Item { Name = "铁剑", Price = 120m, Stock = 5 };
Console.WriteLine(sword);

// 集合初始化器：花括号里的每一项 = 一次 Add(...)
var bag = new List<Item>
{
    sword,
    new Item { Name = "生命药水", Price = 15.5m, Stock = 10 },
    new Item { Name = "回城卷轴", Price = 8m, Stock = 3 },
};

// 字典初始化器（索引器写法）
var priceTable = new Dictionary<string, decimal>
{
    ["铁剑"] = 120m,
    ["生命药水"] = 15.5m,
};

decimal total = 0m;
foreach (var item in bag)
{
    decimal subtotal = item.Price * item.Stock;
    total += subtotal;
    Console.WriteLine($"  {item.Name} x{item.Stock} = {subtotal:F2}");
}
Console.WriteLine($"背包总价值: {total:F2}");
Console.WriteLine($"铁剑单价: {priceTable["铁剑"]}");

class Item
{
    public Item()
    {
        // 注意：此刻初始化器里的赋值还没有发生！
        Console.WriteLine("[构造函数] 先执行");
    }

    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }

    public override string ToString() => $"{Name} 单价 {Price:F2} 库存 {Stock}";
}`

const outInitializer = `[构造函数] 先执行
铁剑 单价 120.00 库存 5
[构造函数] 先执行
[构造函数] 先执行
  铁剑 x5 = 600.00
  生命药水 x10 = 155.00
  回城卷轴 x3 = 24.00
背包总价值: 779.00
铁剑单价: 120`

const codeStaticPrimary = `using System;

Console.WriteLine("程序开始");

// 第一次访问 DbConfig 的静态成员时，才触发静态构造函数
Console.WriteLine($"连接串: {DbConfig.ConnectionString}");
Console.WriteLine($"连接串: {DbConfig.ConnectionString}"); // 不会再次执行

var p = new Product("铁剑", 120m);
Console.WriteLine(p);

// 静态构造函数：无访问修饰符、无参数、不能手动调用
class DbConfig
{
    public static readonly string ConnectionString;

    static DbConfig()
    {
        Console.WriteLine("[静态构造函数] 加载默认配置");
        ConnectionString = "Host=localhost;Database=game";
    }
}

// C# 12 主构造函数：参数写在类名后的括号里
class Product(string name, decimal price)
{
    // 参数不是字段！需要保留就显式声明属性保存
    public string Name { get; } = name;
    public decimal Price { get; } = price;

    public override string ToString() => $"{Name} 单价 {Price:F2}";
}`

const outStaticPrimary = `程序开始
[静态构造函数] 加载默认配置
连接串: Host=localhost;Database=game
连接串: Host=localhost;Database=game
铁剑 单价 120.00`

const codeDispose = `using System;

var session = new GameSession("玩家 1001");
session.Send("你好");
session.Dispose();
session.Dispose(); // 重复释放应当安全（幂等），第二次直接返回

// using 语句：离开块时自动 Dispose，即使块内抛异常也会执行
using (var temp = new GameSession("临时会话"))
{
    temp.Send("进入副本");
}
Console.WriteLine("using 块已结束");

// using 声明（C# 8+）：在当前作用域结束时自动 Dispose
using var chat = new GameSession("聊天频道");
chat.Send("集合");
Console.WriteLine("main 即将结束");

class GameSession : IDisposable
{
    private readonly string _name;
    private bool _disposed;

    public GameSession(string name)
    {
        _name = name;
        Console.WriteLine($"[open] {_name} 打开");
    }

    public void Send(string message)
    {
        if (_disposed)
            throw new ObjectDisposedException(nameof(GameSession));
        Console.WriteLine($"[send] {_name}: {message}");
    }

    public void Dispose()
    {
        if (_disposed) return; // 幂等：防止重复释放
        _disposed = true;
        Console.WriteLine($"[dispose] {_name} 释放");
        GC.SuppressFinalize(this); // 若将来加了终结器，告诉 GC 不必再调用
    }
}`

const outDispose = `[open] 玩家 1001 打开
[send] 玩家 1001: 你好
[dispose] 玩家 1001 释放
[open] 临时会话 打开
[send] 临时会话: 进入副本
[dispose] 临时会话 释放
using 块已结束
[open] 聊天频道 打开
[send] 聊天频道: 集合
main 即将结束
[dispose] 聊天频道 释放`

const codeFinalizer = `using System;

using var buffer = new NativeBuffer();
Console.WriteLine("NativeBuffer 已创建，离开作用域时自动 Dispose");

class NativeBuffer : IDisposable
{
    private IntPtr _handle; // 假设指向非托管内存
    private bool _disposed;

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this); // 已主动释放，不用再跑终结器
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing)
        {
            // 释放其他托管 IDisposable 成员
        }
        // 释放非托管资源
        _disposed = true;
    }

    // 析构函数 / 终结器：语法是 ~类名()，只用于非托管资源兜底
    ~NativeBuffer()
    {
        Dispose(false);
    }
}`

const outFinalizer = `NativeBuffer 已创建，离开作用域时自动 Dispose`

const codePractical = `using System;

// 实战：配置对象（校验 + 重载链 + 对象初始化器）+ 可释放会话
var defaults = new ServerOptions();
var dev = new ServerOptions("127.0.0.1", 8080) { MaxConnections = 64, Debug = true };
var prod = new ServerOptions("0.0.0.0", 443, 4096);

Console.WriteLine(defaults);
Console.WriteLine(dev);
Console.WriteLine(prod);

using (var session = new Session("玩家 1001"))
{
    session.Send("欢迎进入游戏");
} // 离开 using 块自动调用 Dispose
Console.WriteLine("会话已关闭，主流程继续");

// 非法参数在构造时立即暴露，而不是等运行到一半才崩
try
{
    var bad = new ServerOptions("127.0.0.1", 70000);
    Console.WriteLine(bad);
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"配置被拒绝: {ex.Message}");
}

class ServerOptions
{
    public string Host { get; }
    public int Port { get; }
    public int MaxConnections { get; set; }
    public bool Debug { get; set; }

    // 无参构造 -> 链到三参主构造
    public ServerOptions() : this("0.0.0.0", 3000, 256) { }

    // 两参构造 -> 链到三参主构造
    public ServerOptions(string host, int port) : this(host, port, 1024) { }

    // 主构造函数：唯一做校验与赋值的地方
    public ServerOptions(string host, int port, int maxConnections)
    {
        if (string.IsNullOrWhiteSpace(host))
            throw new ArgumentException("host 不能为空", nameof(host));
        if (port is < 1 or > 65535)
            throw new ArgumentOutOfRangeException(nameof(port), "端口必须在 1-65535 之间");
        if (maxConnections <= 0)
            throw new ArgumentOutOfRangeException(nameof(maxConnections), "最大连接数必须大于 0");

        Host = host;
        Port = port;
        MaxConnections = maxConnections;
    }

    public override string ToString() =>
        $"ServerOptions {{ Host = {Host}, Port = {Port}, MaxConnections = {MaxConnections}, Debug = {Debug} }}";
}

class Session : IDisposable
{
    private readonly string _user;
    private bool _disposed;

    public Session(string user)
    {
        _user = user;
        Console.WriteLine($"[open] 会话建立: {_user}");
    }

    public void Send(string message)
    {
        if (_disposed)
            throw new ObjectDisposedException(nameof(Session));
        Console.WriteLine($"[send] -> {_user}: {message}");
    }

    public void Dispose()
    {
        if (_disposed) return;
        _disposed = true;
        Console.WriteLine($"[dispose] 会话关闭: {_user}");
    }
}`

const outPractical = `ServerOptions { Host = 0.0.0.0, Port = 3000, MaxConnections = 256, Debug = False }
ServerOptions { Host = 127.0.0.1, Port = 8080, MaxConnections = 64, Debug = True }
ServerOptions { Host = 0.0.0.0, Port = 443, MaxConnections = 4096, Debug = False }
[open] 会话建立: 玩家 1001
[send] -> 玩家 1001: 欢迎进入游戏
[dispose] 会话关闭: 玩家 1001
会话已关闭，主流程继续
配置被拒绝: 端口必须在 1-65535 之间 (Parameter 'port')`
</script>

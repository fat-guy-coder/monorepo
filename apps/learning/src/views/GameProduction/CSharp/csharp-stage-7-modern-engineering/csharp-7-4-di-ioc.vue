<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 依赖注入与 IoC 容器</h1>
          <p class="text-sm text-slate-500 mt-1">依赖倒置 · 构造函数注入 · ServiceCollection 三大生命周期 · Options 模式 · 手写迷你容器 · 与 Go Wire 对比</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第4节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 什么是 IoC 与依赖倒置 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          什么是 IoC 与依赖倒置
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看一个典型的坏味道：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderService</code> 里直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new SqlOrderRepository()</code>，甚至自己 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new SqlConnection("...")</code>。这样一来，高层业务逻辑被<strong>焊死</strong>在低层数据库实现上：单元测试没法换成内存假实现，换数据库要改业务类，连接字符串散落各处。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          解法分三层理解：<strong>依赖倒置原则（DIP）</strong>说「高层模块和低层模块都应该依赖抽象，而不是互相依赖具体实现」；<strong>控制反转（IoC）</strong>说「对象创建与依赖装配的控制权，从业务代码反转给外部（框架/容器/组合根）」；<strong>依赖注入（DI）</strong>是实现 IoC 最常用的手段——对象只声明「我需要什么」（通常在构造函数参数里），由外部把真实实例<strong>注入</strong>进来。<strong>IoC 容器</strong>则是自动完成「注册表 → 依赖图构造 → 生命周期管理」的工具（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.DependencyInjection</code>）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本项目里的对应</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">依赖倒置原则（DIP）</td>
                <td class="px-4 py-2 border border-slate-200">依赖抽象接口，不依赖具体实现</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">OrderService</code> 只认识 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IOrderRepository</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">控制反转（IoC）</td>
                <td class="px-4 py-2 border border-slate-200">创建对象的控制权交给外部</td>
                <td class="px-4 py-2 border border-slate-200">入口/容器负责决定 new 哪个实现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">依赖注入（DI）</td>
                <td class="px-4 py-2 border border-slate-200">通过构造函数/属性/方法把依赖传进来</td>
                <td class="px-4 py-2 border border-slate-200">构造函数注入（C# 的绝对主流）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">IoC 容器</td>
                <td class="px-4 py-2 border border-slate-200">按注册表自动构造依赖图并管理生命周期</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ServiceCollection</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ServiceProvider</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="tightVsLoose" title="Program.cs（不用容器的依赖注入）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意第 4 步「组合根（Composition Root）」：全程序<strong>只有入口这一处</strong>知道 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOrderRepository</code> 对应 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SqlOrderRepository</code>。写测试时换成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InMemoryOrderRepository</code> 即可，业务类一行不改。这就是 DI 的全部本质——<strong>容器只是把「组合根」自动化，不是 DI 本身</strong>。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          没有 DI 的代码像<strong>餐厅大厨每天自己跑菜市场</strong>：买菜、挑菜、搬回来全包，换个供应商就要改大厨的做菜流程，而且每个大厨都认识具体摊贩。<br/>
          有 DI 后，大厨只在采购单上写「我需要 2 斤牛肉」（构造函数声明接口），<strong>采购部（IoC 容器）</strong>按公司规定去指定供应商拿货送进后厨。大厨完全不用知道牛肉来自哪个摊。组合根就是公司采购制度——全公司只在采购部这一处改供应商。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ServiceCollection</code> 很像 NestJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">providers: [...]</code> 或 Angular 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Injectable({ providedIn: 'root' })</code>；构造函数注入 ≈ NestJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">constructor(private readonly repo: OrderRepo)</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetRequiredService&lt;T&gt;()</code> ≈ 在测试里从 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Test.createTestingModule(...).get(OrderService)</code> 取实例；Vue 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">provide/inject</code> 和 React 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Context</code> 只是「按 key 取值的 Service Locator」，不负责自动构造依赖图，不能算完整 IoC 容器。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 标准库<strong>没有</strong> IoC 容器，惯用做法是「手动依赖注入」：在 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">main</code> 里把 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db</code> 包成 repository、再传给 service；接口往往定义在<strong>使用方</strong>（消费者侧）而不是实现方，小而精。需要少写装配代码时，Go 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">google/wire</code>（编译期生成 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">wire_gen.go</code>，几乎没有运行时开销）或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">uber-go/fx</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">dig</code>（运行时反射容器）。C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Microsoft.Extensions.DependencyInjection</code> 是框架内置的运行时容器：显式注册 + 自动构造 + 生命周期管理（Scoped 跟请求绑定），ASP.NET Core 的控制器、过滤器、EF Core 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">DbContext</code> 都靠它装配。
          </p>
        </aside>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">容器解析一个服务的执行流程</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>启动时把所有「服务类型 → 实现类型 + 生命周期」登记到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ServiceCollection</code>（注册表）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BuildServiceProvider()</code> 冻结注册表，建立内部解析缓存（call site cache）。</li>
          <li>调用方（测试 / 作用域 / 框架）请求 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetRequiredService&lt;OrderService&gt;()</code>。</li>
          <li>容器查注册表找到实现类型，再看缓存：Singleton 命中全局缓存、Scoped 命中当前 Scope 缓存就直接返回，否则准备构造。</li>
          <li>反射检查实现类型的 public 构造函数，递归解析每个参数类型（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOrderRepository</code> → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InMemoryOrderRepository</code> → 继续解析它的参数……），自底向上构造整棵依赖树。</li>
          <li>按生命周期放进对应缓存（Singleton 全局 / Scoped 当前作用域 / Transient 不缓存），并登记需要释放的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 对象，等 Scope 或 Provider 释放时统一 Dispose。</li>
        </ol>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>别把概念混在一起：<strong>DI 是一种写法</strong>（依赖从外面传进来），<strong>IoC 容器是一种工具</strong>（帮你自动装配）。小脚本、小工具里手动 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">new</code> 并传参完全没问题，不一定非要上容器；ASP.NET Core 这类框架已经内置容器，跟着框架用它就好。</p>
        </aside>
      </section>

      <!-- 2. 构造函数注入与注册方式 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          构造函数注入与注册方式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 的 DI 容器在 NuGet 包 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.DependencyInjection</code></strong> 里（ASP.NET Core 自带，控制台/Worker 需手动安装）。核心就三样东西：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ServiceCollection</code>（注册表）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BuildServiceProvider()</code>（造容器）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IServiceProvider</code>（解析入口）。
        </p>

        <h3 class="text-slate-800 font-semibold mb-2 mt-2">注册方式速查</h3>
        <div class="mb-4">
          <Code language="csharp" :code="registrationForms" title="注册方式（片段）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>接口 → 实现</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddScoped&lt;IOrderRepository, InMemoryOrderRepository&gt;()</code>，解析时请求接口，容器 new 实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自注册</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddTransient&lt;OrderService&gt;()</code>（单泛型参数）等价于注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderService → OrderService</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>实例 / 工厂</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddSingleton&lt;IClock&gt;(existing)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddSingleton&lt;IClock&gt;(sp =&gt; new SystemClock())</code>；工厂能拿到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IServiceProvider</code> 手动拼装。工厂注册的实例，释放责任归容器（若实现 IDisposable）——但<strong>外部传入的现成实例</strong>默认不归容器释放。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TryAdd 系列</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">services.TryAddSingleton&lt;IClock, SystemClock&gt;()</code>（需 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.DependencyInjection.Extensions</code>），已注册过就不覆盖，类库提供默认实现时常用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>键控服务</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddKeyedSingleton&lt;IClock, UtcClock&gt;("utc")</code>，用一个 key 区分同一接口的多个实现（.NET 8+），下一节详细看。</span></li>
        </ul>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">构造函数注入：容器如何「喂」依赖</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 里构造函数注入是默认方式：把依赖声明成构造函数参数，<strong>通常以接口类型声明，赋值给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly</code> 字段</strong>。容器解析时自动找到 public 构造函数，递归解析每个参数。一个类有多个 public 构造函数时，容器选参数最多且都能解析的那个——为了不踩坑，<strong>最佳实践是只保留一个 public 构造函数</strong>（需要多构造入口时用静态工厂方法）。参数上还能加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[FromKeyedServices("utc")]</code> 指定键控服务，或让某参数带默认值。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          解析接口：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetRequiredService&lt;T&gt;()</code> 未注册直接抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>（推荐）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetService&lt;T&gt;()</code> 未注册返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>（适合可选依赖）。这两个都是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IServiceProvider</code> 的扩展方法。
        </p>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">完整示例：注册、生命周期、键控服务</h3>
        <div class="mb-4">
          <Code language="bash" :code="ex1Install" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="ex1Code" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ex1Output" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对照输出看结论：<strong>Transient</strong> 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderService</code> 每次解析都是新对象（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">False</code>），但它依赖的 <strong>Scoped</strong> 仓库在同一个 Scope 内始终是同一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">repo#1</code>；换到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">scope2</code> 仓库变成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">repo#2</code>；<strong>Singleton</strong> 的时钟跨 Scope 仍是同一实例；<strong>Keyed</strong> 服务按 key <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"utc"</code> 单独解析出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UtcClock</code>。另外 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateScopes = true</code> 让「从根容器直接解析 Scoped」立刻抛异常，而不是悄悄把它当单例用。（输出中的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HH:mm</code> 是运行时刻。）
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>① <strong>重复注册是合法的</strong>：同一个服务注册两次，解析单个实例时<strong>最后一次生效</strong>，而注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 会拿到<strong>全部</strong>注册（按注册顺序）——插件/策略模式常用，但排查「为什么我的实现没生效」时先查有没有被后面覆盖。② 实现类必须有 <strong>public 构造函数</strong>（默认 DI 只选 public 构造函数），内部类/private 构造函数会解析失败。③ 注册成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AddSingleton&lt;T&gt;(new T())</code> 的现成实例不会被容器 Dispose，而工厂/类型注册创建的实例会由容器负责释放。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetRequiredService&lt;T&gt;()</code> 像 NestJS 测试里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">app.get(OrderService)</code> 或 Angular 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">TestBed.inject(OrderService)</code>——未注册就抛错，类似 Angular 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">NullInjectorError: No provider for ...</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetService&lt;T&gt;()</code> 返回 null 则像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">inject(Token, { optional: true })</code>。
          </p>
        </aside>
      </section>

      <!-- 3. 三大生命周期与键控服务 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          三大生命周期与键控服务
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「注册成什么生命周期」是 DI 里最需要想清楚的决策，也是线上 bug 的高发区。三种生命周期对应三种实例复用范围：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生命周期</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注册方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实例复用范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">释放时机</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Singleton</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddSingleton</code></td>
                <td class="px-4 py-2 border border-slate-200">整个 Provider 只有一个实例</td>
                <td class="px-4 py-2 border border-slate-200">Provider Dispose 时</td>
                <td class="px-4 py-2 border border-slate-200">配置、缓存、日志工厂、无状态工具、HttpClientFactory</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Scoped</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddScoped</code></td>
                <td class="px-4 py-2 border border-slate-200">每个 Scope 一个实例</td>
                <td class="px-4 py-2 border border-slate-200">Scope Dispose 时</td>
                <td class="px-4 py-2 border border-slate-200">EF Core DbContext、请求上下文、当前用户、工作单元</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Transient</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddTransient</code></td>
                <td class="px-4 py-2 border border-slate-200">每次解析都新建</td>
                <td class="px-4 py-2 border border-slate-200">随所在 Scope 一起释放（由容器跟踪）</td>
                <td class="px-4 py-2 border border-slate-200">轻量无状态对象、命令/处理器、包装器</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在控制台程序里，Scope 要自己用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">scopeFactory.CreateScope()</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">provider.CreateScope()</code> 创建，用完 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 释放；在 ASP.NET Core 里，<strong>每个 HTTP 请求自动对应一个 Scope</strong>，请求结束自动释放——这正是把 DbContext 注册成 Scoped 就能「一个请求一个上下文、互不串数据」的原因。
        </p>

        <h3 class="text-slate-800 font-semibold mb-2 mt-4">键控服务：一个接口多个实现</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一接口有多个实现（比如本地时钟、UTC 时钟、测试假时钟）时，以前得注册多个子接口或用工厂手动区分；.NET 8 引入<strong>键控服务（Keyed Services）</strong>：注册时给实现一个 key，解析时按 key 取；构造函数里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[FromKeyedServices("key")]</code> 标记参数。不传 key 解析非键控服务、传错 key 都拿不到实例。（下面示例沿用第 2 节安装的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.DependencyInjection</code> 包。）
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="keyedSnippet" title="Program.cs（键控服务）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="keyedOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Scoped 服务<strong>不能从根 Provider 直接解析</strong>：在开启 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ValidateScopes</code> 时抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>；关闭校验时它会被放到根作用域，变成「事实上的单例」，请求结束也不会释放。写后台任务、定时器、事件处理器时尤其要小心：它们不属于任何请求，想用 Scoped 依赖必须注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code>，每次工作单元手动 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CreateScope()</code>。另外 Transient 如果实现了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>，容器会把它跟踪到当前 Scope 结束才释放——高频解析 Transient 可释放对象会让内存缓慢上涨。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>生命周期决策口诀：<strong>无状态 + 线程安全 + 创建昂贵 / 要全局共享</strong> → Singleton（比如配置、缓存、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">HttpClientFactory</code>）；<strong>有「一次请求/一个工作单元」状态</strong> → Scoped（DbContext、请求上下文）；<strong>轻量、无状态、每次都要干净对象</strong> → Transient；拿不准时<strong>倾向 Transient</strong>，它最不会引起跨请求串状态，代价只是多一点分配。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Angular / NestJS 的依赖注入生命周期几乎一一对应：Singleton ≈ Angular 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">providedIn: 'root'</code>、NestJS 默认 provider；Scoped ≈ NestJS <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Injectable({ scope: Scope.REQUEST })</code>（每个请求一份）；Transient ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Scope.TRANSIENT</code>；Keyed Service ≈ NestJS 的自定义 provider token（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Inject('CLOCK')</code>）。
          </p>
        </aside>
      </section>

      <!-- 4. 生命周期陷阱：Singleton 捕获 Scoped -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          生命周期陷阱：Singleton 捕获 Scoped
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最经典、也最隐蔽的 DI 事故叫<strong>捕获依赖（Captive Dependency）</strong>：<strong>长生命周期的服务把短生命周期的服务「扣留」在自己字段里</strong>。最常见的组合是 Singleton 依赖 Scoped——Singleton 活多久，被它扣住的 Scoped 就活多久，于是「每个请求一个的 DbContext / 请求上下文」变成了全局唯一。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据串号 / 泄漏</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RequestContext</code>（当前用户、请求 ID）永远停在第一个请求上，后续请求全读到别人的身份信息。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>使用已释放对象</strong>：请求结束 Scope Dispose，DbContext 被释放，但 Singleton 还握着引用，下一次访问抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>线程安全</strong>：DbContext 等 Scoped 对象本就不是线程安全的，Singleton 被多线程共享时并发访问直接崩。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内存不释放</strong>：Scoped 对象本应在请求后回收，被 Singleton 引用后整个请求级别的对象图常驻内存。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 容器自带两种校验开关：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateScopes</code>（禁止从根 Provider 解析 Scoped，并在构造 call site 时检查生命周期匹配）和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateOnBuild</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BuildServiceProvider</code> 时验证所有已注册服务都能被构造）。注意：<strong>直接调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">services.BuildServiceProvider()</code> 默认两项都是关闭的</strong>，必须显式开启；ASP.NET Core 在 Development 环境会默认开启。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateOnBuild</code> 在构建阶段就把错误收集起来，以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code> 抛出——生产环境也建议打开，启动时失败好过线上事故。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="ex2Code" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ex2Output" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          示例的 B 部分是正确修法：Singleton 不直接依赖 Scoped，而是注入 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code></strong>（它本身是 Singleton），每次需要请求级依赖时开一个新 Scope、用完立即释放。这样 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GoodCache</code> 活得再久，也不会扣留任何 Scoped 实例。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="aspnetValidation" title="Program.cs（ASP.NET Core 中强制校验，片段）" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          Singleton 是<strong>公司正式员工</strong>，Scoped 是<strong>访客临时门禁卡</strong>（只对当次来访有效）。正式员工如果把某位访客的门禁卡挂在自己工牌上长期用——要么过期刷不开（ObjectDisposedException），要么拿的是别人的卡进了别的楼层（数据串号）。正确做法是每次要接待访客时去前台领一张当次有效的卡（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">IServiceScopeFactory.CreateScope()</code>），用完归还。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>换个方向的「捕获」也要警惕：① Singleton 依赖 Transient，而该 Transient 是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>——Transient 被 Singleton 持有，生命周期被拉长到应用退出才释放（如果它持有连接/文件句柄就是泄漏）；② Singleton 注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IServiceProvider</code> 后，在方法里调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">provider.GetRequiredService&lt;RequestContext&gt;()</code>：开校验会抛，关校验就退化成根作用域实例——和直接捕获一样糟；③ <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">BackgroundService</code> / 定时器 / 事件回调里想用 Scoped 服务，同样走 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code>；④ 别用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AddSingleton</code> 包装 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">DbContext</code> 或其它 Scoped 依赖。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 任何 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">BuildServiceProvider</code> 都显式开启 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ValidateScopes = true, ValidateOnBuild = true</code>，把生命周期错误卡在启动阶段，并为 DI 配置写集成测试；② 生命周期只能「由长到短依赖」：Singleton 可依赖 Singleton；Scoped 可依赖 Scoped/Singleton；Transient 可依赖任意（但自身若被长生命周期扣留，等于被拉长）；③ 需要「长生命周期对象里按工作单元使用 Scoped」时，统一用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code>；④ Singleton 内不要存请求级可变状态，若必须存，记得线程安全并思考是否真的该是 Singleton。</p>
        </aside>
      </section>

      <!-- 5. Options 模式 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Options 模式：IOptions / Snapshot / Monitor
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          直接用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IConfiguration["App:Title"]</code> 到处取字符串，没有类型检查、拼错 key 运行时才知道、还得到处转换 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code>。<strong>Options 模式</strong>把配置节绑定成强类型对象（POCO），由容器以三种接口提供，决定「值何时读取、是否随热更新变化」：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">自身生命周期</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配置变更后的行为</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可注入到</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IOptions&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">Singleton</td>
                <td class="px-4 py-2 border border-slate-200"><strong>不更新</strong>，首次访问时计算并永久缓存</td>
                <td class="px-4 py-2 border border-slate-200">任意生命周期</td>
                <td class="px-4 py-2 border border-slate-200">启动后不变的配置（连接串、功能开关）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IOptionsSnapshot&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">Scoped</td>
                <td class="px-4 py-2 border border-slate-200">每个 Scope 重新计算一次，新请求拿到新值</td>
                <td class="px-4 py-2 border border-slate-200">Scoped / Transient（<strong>不能注入 Singleton</strong>）</td>
                <td class="px-4 py-2 border border-slate-200">每个请求要读最新配置（限流阈值、灰度比例）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IOptionsMonitor&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">Singleton</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CurrentValue</code> 始终反映最新值，可订阅 <code class="bg-slate-100 px-1 rounded text-xs font-mono">OnChange</code></td>
                <td class="px-4 py-2 border border-slate-200">任意生命周期（含 Singleton）</td>
                <td class="px-4 py-2 border border-slate-200">Singleton 服务 + 热更新 + 变更回调；命名配置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Get("name")</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          绑定方式通常是在注册时写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">services.Configure&lt;AppOptions&gt;(config.GetSection("App"))</code>，或需要校验/命名时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">services.AddOptions&lt;AppOptions&gt;().Bind(section).Validate(...).ValidateOnStart()</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Bind</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateOnStart</code> 来自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.Options.ConfigurationExtensions</code> 与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.Options</code>）。下面这个完整示例用内存配置源模拟 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.json</code>，并调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">config.Reload()</code> 模拟配置热更新。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="ex3Install" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="ex3Code" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ex3Output" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          看输出就能记住三者差异：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptions</code> 在第二个 Scope 里仍是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">v1</code>（永远只读第一次）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptionsSnapshot</code> 在新 Scope 里变成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">v2</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptionsMonitor</code> 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CurrentValue</code> 也立刻读到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">v2</code>。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IOptions&lt;T&gt;</code> ≈ 构建时注入的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">import.meta.env.VITE_API_URL</code> 或 Node 在启动时读一次 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">process.env</code>——之后改了也不生效；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IOptionsSnapshot&lt;T&gt;</code> ≈ 每个请求的 middleware 现读一次最新配置；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IOptionsMonitor&lt;T&gt;</code> ≈ 配置中心推送 + 订阅回调（Redis pub/sub、Nacos 监听），任何地方随时读最新值。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里通常是入口用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">viper</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">envconfig</code> 把配置读进一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Config</code> struct，再作为构造函数参数传给 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">NewOrderService(cfg, repo)</code>——这就是 Go 版的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IOptions</code>。想热更新时用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">viper.WatchConfig()</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">OnConfigChange</code> 回调，或用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">atomic.Value</code> 存最新配置——大体对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IOptionsMonitor</code>。差别在于 C# 的 Options 直接和 DI 生命周期绑定（Snapshot 是 Scoped），Go 没有容器，热更新的生命周期和并发安全要自己设计。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>① 把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IOptionsSnapshot&lt;T&gt;</code> 注入 Singleton 会触发第 4 节的捕获依赖（开 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ValidateScopes</code> 直接报错）；Singleton 要读热更新请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IOptionsMonitor&lt;T&gt;</code>。② 读一次 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">monitor.CurrentValue</code> 存进字段，之后就不再更新——要么每次访问 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CurrentValue</code>，要么用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OnChange</code> 主动刷新本地缓存（返回的订阅记得随对象一起 Dispose）。③ 配置绑定不会自动校验：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MaxRetries</code> 缺省就是 0、输错数字可能静默失败；关键配置加上 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Validate(...)</code> + <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ValidateOnStart()</code>，启动即失败。</p>
        </aside>
      </section>

      <!-- 6. 手写一个迷你 IoC 容器 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          手写一个迷你 IoC 容器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          理解容器最好的方式是拆开看看。核心其实只有三步：<strong>注册</strong>（记下「接口 → 实现 + 生命周期」）、<strong>解析</strong>（反射找构造函数，递归解析参数）、<strong>缓存</strong>（按生命周期存进不同字典）。下面用约 60 行实现一个支持 Singleton / Scoped / Transient、构造函数注入和 Scope 的迷你容器，输出与微软容器一致。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="ex4Code" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ex4Output" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Scope 的本质</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateScope()</code> 新建一个共享 root 单例表、但拥有独立 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_scoped</code> 字典的容器实例——Scope 之间天然隔离，单例天然共享。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>构造函数注入的本质</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ctor.GetParameters().Select(p =&gt; Resolve(p.ParameterType))</code>，一行递归把整棵依赖树造出来；选择「参数最多的构造函数」是微软容器的贪心策略。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>真实容器多做的事</strong>：生成并缓存表达式树/IL 工厂（比每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Invoke</code> 快很多）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 多实现注入、开放泛型、Keyed Services、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ActivatorUtilities</code>、循环依赖检测、Scope 校验、线程安全与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 跟踪释放。我们的演示版线程不安全，也故意没做循环检测和释放。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>手写容器只用于学习原理，<strong>生产项目直接用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Microsoft.Extensions.DependencyInjection</code></strong>。另外要分清 <strong>DI</strong> 和 <strong>Service Locator（服务定位器）</strong>：如果到处注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IServiceProvider</code> 再在方法里 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">GetService</code>，依赖关系就藏进了实现体：看不出类需要什么、单元测试难构造、生命周期错误也难发现。只在框架层、工厂、动态插件场景才注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IServiceProvider</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code>。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          上面这个 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">MiniContainer</code> 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Resolve&lt;T&gt;()</code> 很像 Vue 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">inject('key')</code> / React 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">useContext(Context)</code>：按 key 从注册表里取东西。区别是 Vue/React 的 provide 通常由父组件手动决定值、不会自动递归 new 出缺失的依赖，也没有「每请求一个 / 全局一个」的内置生命周期——这正是 IoC 容器比单纯 provide/inject 多出来的部分。
          </p>
        </aside>
      </section>

      <!-- 7. 与 Go 依赖注入 / Wire 对比 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          与 Go 依赖注入 / Wire 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          你写 Go 后端时大概率从没在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">main</code> 里配置过「容器」，因为 Go 的哲学是<strong>显式装配</strong>：依赖就是构造函数参数，谁需要什么一眼可见。C# 则把容器做进了框架核心（ASP.NET Core 必须用它来创建控制器、中间件、过滤器）。两者没有优劣，只是取舍不同：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go（手动 DI / Wire）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#（Microsoft.Extensions.DependencyInjection）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">装配方式</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">main</code> 手动 <code class="bg-slate-100 px-1 rounded text-xs font-mono">NewXxx(dep)</code>，或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">wire.Build(...)</code> 生成装配代码</td>
                <td class="px-4 py-2 border border-slate-200">在组合根 <code class="bg-slate-100 px-1 rounded text-xs font-mono">services.AddScoped&lt;I, Impl&gt;()</code>，容器运行时自动装配</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">生命周期</td>
                <td class="px-4 py-2 border border-slate-200">无内置概念；请求级依赖靠 middleware 创建、handler 局部变量传参</td>
                <td class="px-4 py-2 border border-slate-200">Singleton / Scoped / Transient 一等公民，与请求作用域自动绑定</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">接口位置</td>
                <td class="px-4 py-2 border border-slate-200">习惯定义在<strong>消费方</strong>（小接口），按需组合</td>
                <td class="px-4 py-2 border border-slate-200">通常放共享抽象层/ Contracts 项目，供多方引用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">原理</td>
                <td class="px-4 py-2 border border-slate-200">Wire 是<strong>编译期代码生成</strong>；dig/fx 是<strong>运行时反射容器</strong></td>
                <td class="px-4 py-2 border border-slate-200">运行时容器 + 缓存的工厂调用；注册也可用源生成器生成（呼应上一节）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">可读性 / 魔法</td>
                <td class="px-4 py-2 border border-slate-200">非常显式，读 <code class="bg-slate-100 px-1 rounded text-xs font-mono">main</code> 就知道整个依赖图</td>
                <td class="px-4 py-2 border border-slate-200">注册分散在多个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddXxx</code> 扩展方法里，需要工具或文档辅助理解</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">测试替换</td>
                <td class="px-4 py-2 border border-slate-200">直接传 fake struct / mock；构建快</td>
                <td class="px-4 py-2 border border-slate-200">构造 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ServiceCollection</code> 注册 fake，或手写 fake 继承接口；测试替换也简单</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-2">Go 手动装配</h3>
        <div class="mb-4">
          <Code language="go" :code="goManualCode" title="main.go（片段）" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">Go Wire：编译期生成装配代码</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Wire 的写法是声明一个「注入器」函数，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">wire.Build(...)</code> 列出构造函数，运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">wire</code> 命令后生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">wire_gen.go</code>：一堆普通的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NewXxx(...)</code> 调用，没有反射。这和上一节的 C# 源生成器思路完全一致——<strong>把运行时的装配工作挪到编译期</strong>。
        </p>
        <div class="mb-4">
          <Code language="go" :code="goWireCode" title="wire.go（构建标签 wireinject）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="wireCommands" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">同等功能的 C# 写法</h3>
        <div class="mb-4">
          <Code language="csharp" :code="csharpEquivalentCode" title="Program.cs（组合根片段）" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          看到 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">wire.Build</code> 时请直接联想上一节的源生成器：两者都是「写声明 → 编译期生成普通代码 → 运行时零反射」。而 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">fx</code>/<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">dig</code> 则接近 C# 的运行时容器。C# 生态里也有「用源生成器自动写注册代码」的库（如 Injectio），相当于把 Wire 的体验搬进了 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ServiceCollection</code>。写 Go 时记住：<strong>手动 DI 不是落后，是显式</strong>；写 C# 时记住：<strong>容器不是魔法，它做的就是我们第 6 节那几十行的事</strong>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>把 Go 的经验迁移到 C# 的两个坑：① Go 里「interface 定义在使用方」的习惯到 C# 常变成抽取一大堆只有一两个方法的接口——其实 C# 同样可以为测试方便只抽必要的接口，不必每个类都配接口；② Go 的包级变量/全局单例到 C# 常被注册成 Singleton——<strong>Singleton 会被多线程并发访问</strong>，可变状态必须线程安全（类似 Go 里共享 map 要加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 或用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">sync.Map</code>），更好的做法是尽量让 Singleton 无状态。</p>
        </aside>
      </section>

      <!-- 8. 常见错误与最佳实践 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与最佳实践
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘了注册</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetRequiredService</code> 抛「Unable to resolve service for type ...」时，先检查接口和实现是否都注册、泛型参数是否写反（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddScoped&lt;TService, TImplementation&gt;</code> 的第一个类型参数应写接口，写成实现会编译失败）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Singleton 捕获 Scoped</strong>：第 4 节的重点，务必开 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateScopes</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateOnBuild</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>从根容器解析 Scoped</strong>：控制台程序里忘了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateScope()</code>，直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">provider.GetRequiredService&lt;AppDbContext&gt;()</code>，要么抛错要么变成全局单例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Service Locator 满天飞</strong>：类里注入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IServiceProvider</code> 然后在方法里 GetService，依赖不可见、测试困难；改成构造函数注入。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptionsSnapshot</code> 注入 Singleton</strong>：同样是捕获依赖；Singleton 要热更新用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptionsMonitor</code>，或者干脆用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptions</code> + 重启发布。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Singleton 里存可变请求状态</strong>：比如在 Singleton 缓存里放「当前用户」字段，并发请求互相覆盖；状态放 Scoped，或作为方法参数传递。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ServiceProvider</code> 混用</strong>：手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new ServiceCollection().BuildServiceProvider()</code> 造出第二个容器，单例变成两份、Scoped 无法共享；组合根只应有一个。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>循环依赖</strong>：A 的构造函数要 B、B 的构造函数要 A，容器会报循环依赖错误（运行时会提示 A circular dependency was detected）——用拆分类职责、引入接口/事件/延迟工厂打破环，不要靠属性注入硬绕。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 组合根只放一处（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Program.cs</code> / 各功能模块的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">AddXxx()</code> 扩展方法），业务类里不出现 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">new</code> 服务；② 依赖通过构造函数注入 + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">readonly</code> 字段，只保留一个 public 构造函数；③ 按「无状态/请求级/轻量」选生命周期，DbContext 一律 Scoped；④ 开启 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ValidateScopes</code> + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ValidateOnBuild</code>（所有环境），配置加 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ValidateOnStart</code>；⑤ Singleton 保持无状态或线程安全；⑥ 长生命周期对象需要 Scoped 依赖时用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code> 按工作单元建 Scope；⑦ 用集成测试构造容器解析一遍所有服务，验证依赖图健康。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查 DI 问题三板斧：① 启动时开 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ValidateOnBuild</code>，让它直接列出来哪个服务构造不出来；② 在测试里 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using var scope = provider.CreateScope(); scope.ServiceProvider.GetRequiredService&lt;YourService&gt;();</code> 验证解析；③ 打印或列出 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IServiceCollection</code> 里的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ServiceDescriptor</code>（服务类型、实现类型、生命周期），确认没有被后面的注册覆盖。</p>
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API / 概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ServiceCollection</code></td><td class="px-4 py-2 border border-slate-200">注册表，收集「服务类型 → 实现 + 生命周期」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddSingleton / AddScoped / AddTransient</code></td><td class="px-4 py-2 border border-slate-200">按生命周期注册服务（全局一个 / 每 Scope 一个 / 每次新建）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddKeyedSingleton / [FromKeyedServices]</code></td><td class="px-4 py-2 border border-slate-200">同一接口多个实现，按 key 选择（.NET 8+）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">BuildServiceProvider(ServiceProviderOptions)</code></td><td class="px-4 py-2 border border-slate-200">构建容器，<code class="bg-slate-100 px-1 rounded text-xs font-mono">ValidateScopes</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ValidateOnBuild</code> 校验生命周期与依赖图</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CreateScope() / IServiceScopeFactory</code></td><td class="px-4 py-2 border border-slate-200">创建独立作用域；Scope 是 Scoped 实例的复用边界</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetRequiredService / GetService</code></td><td class="px-4 py-2 border border-slate-200">从 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IServiceProvider</code> 解析服务：抛错 / 返回 null</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetRequiredKeyedService</code></td><td class="px-4 py-2 border border-slate-200">按 key 解析键控服务，key 不存在抛错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IOptions&lt;T&gt; / IOptionsSnapshot&lt;T&gt; / IOptionsMonitor&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">强类型配置：单例不变 / 每 Scope 刷新 / 实时最新 + 变更回调</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Configure&lt;T&gt; / Bind / Validate / ValidateOnStart</code></td><td class="px-4 py-2 border border-slate-200">绑定配置节、启动时校验配置合法性</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话记住</strong>：DI 是「依赖从构造函数进来」，IoC 容器是「按注册表递归构造依赖图 + 按生命周期缓存」，而依赖倒置是「依赖接口不依赖实现」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三大生命周期</strong>：Singleton 全局一个（无状态/线程安全）、Scoped 每作用域一个（请求上下文/DbContext）、Transient 每次新建（轻量无状态）；<strong>长生命周期不能捕获短生命周期</strong>，需要时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IServiceScopeFactory</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Options 三兄弟</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptions</code> 启动读一次；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptionsSnapshot</code> 每 Scope 刷新（不能进 Singleton）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptionsMonitor</code> 单例实时读 + 变更订阅。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与 Go 对照</strong>：Go 手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NewXxx(dep)</code> / Wire 编译期生成 ≈ 显式装配；C# 容器自动装配 + 生命周期管理；Wire 与上一节的源生成器是同一思想。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 下节预告：</strong>ASP.NET Core 把本节的一切都用到了极致：控制器/中间件从 DI 拿依赖、每个 HTTP 请求自动开一个 Scope、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> 通过 Options 模式绑定、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">WebApplication.CreateBuilder(args)</code> 内部就是帮你建了一个 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ServiceCollection</code>。下一节进入 <strong>ASP.NET Core Web API 入门</strong>，把这两节的 DI 与 Options 用到一个真实接口上。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-7-3-source-generators'" text="← 上一节：源生成器与编译期代码生成" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-7-5-aspnet-core'" text="下一节：ASP.NET Core Web API 入门 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "什么是 IoC 与依赖倒置" },
  { id: "sec-2", name: "构造函数注入与注册方式" },
  { id: "sec-3", name: "三大生命周期与键控服务" },
  { id: "sec-4", name: "生命周期陷阱：Singleton 捕获 Scoped" },
  { id: "sec-5", name: "Options 模式" },
  { id: "sec-6", name: "手写迷你 IoC 容器" },
  { id: "sec-7", name: "与 Go 依赖注入 / Wire 对比" },
  { id: "sec-8", name: "常见错误与最佳实践" },
  { id: "sec-9", name: "小结" },
]

const tightVsLoose = `using System;

// ✅ 1) 抽象：高层与低层都依赖它
public interface IOrderRepository
{
    void Save(string order);
}

// 2) 低层实现
public sealed class SqlOrderRepository : IOrderRepository
{
    public void Save(string order) => Console.WriteLine($"[SQL] INSERT {order}");
}

// 3) 高层只依赖抽象，具体依赖从构造函数进来
public sealed class OrderService
{
    private readonly IOrderRepository _repo;
    public OrderService(IOrderRepository repo) => _repo = repo;
    public void Place(string order) => _repo.Save(order);
}

// 4) 组合根（入口）：唯一决定「接口 -> 实现」的地方
public static class Program
{
    public static void Main()
    {
        var service = new OrderService(new SqlOrderRepository());
        service.Place("机械键盘");   // 输出: [SQL] INSERT 机械键盘
    }
}`

const registrationForms = `var services = new ServiceCollection();

// 接口 -> 实现
services.AddSingleton<IClock, SystemClock>();
services.AddScoped<IOrderRepository, SqlOrderRepository>();
services.AddTransient<OrderService>();

// 自己注册自己（单泛型参数）
services.AddTransient<OrderValidator>();

// 注册现成实例（单例；容器不负责 Dispose 这个外部实例）
services.AddSingleton<IClock>(new FixedClock(new DateTime(2025, 1, 1)));

// 工厂：手动构造或有条件选择实现
services.AddSingleton<IClock>(sp => new SystemClock());

// 键控服务：一个接口多个实现，用 key 区分
services.AddKeyedSingleton<IClock, UtcClock>("utc");

// 开放泛型：所有 IRepository<T> 都用 EfRepository<T>
services.AddScoped(typeof(IRepository<>), typeof(EfRepository<>));`

const ex1Install = `$ dotnet new console -n DiDemo
$ cd DiDemo
$ dotnet add package Microsoft.Extensions.DependencyInjection --version 8.0.1
$ dotnet run`

const ex1Code = `using System;
using System.Threading;
using Microsoft.Extensions.DependencyInjection;

// ===== 1. 注册：接口 -> 实现 + 生命周期 =====
var services = new ServiceCollection();
services.AddSingleton<IClock, SystemClock>();
services.AddKeyedSingleton<IClock, UtcClock>("utc");
services.AddScoped<IOrderRepository, InMemoryOrderRepository>();
services.AddTransient<OrderService>();

var provider = services.BuildServiceProvider(new ServiceProviderOptions
{
    ValidateScopes = true,
    ValidateOnBuild = true,
});

// 2. Scoped 服务不能直接从根容器解析
try
{
    _ = provider.GetRequiredService<IOrderRepository>();
}
catch (InvalidOperationException)
{
    Console.WriteLine("根容器直接解析 Scoped：被拦截 ✔");
}

// 3. 每个 Scope 是一份独立的「作用域」
using var scope1 = provider.CreateScope();
var s1 = scope1.ServiceProvider.GetRequiredService<OrderService>();
var s2 = scope1.ServiceProvider.GetRequiredService<OrderService>();
var repo1a = scope1.ServiceProvider.GetRequiredService<IOrderRepository>();
var repo1b = scope1.ServiceProvider.GetRequiredService<IOrderRepository>();

Console.WriteLine($"同一 Scope 内两次解析 Transient OrderService 相同? {ReferenceEquals(s1, s2)}");
Console.WriteLine($"同一 Scope 内两次解析 Scoped 仓库相同? {ReferenceEquals(repo1a, repo1b)}");
Console.WriteLine("scope1 下单: " + s1.PlaceOrder("机械键盘"));
Console.WriteLine("scope1 下单: " + s2.PlaceOrder("无线鼠标"));

using var scope2 = provider.CreateScope();
var s3 = scope2.ServiceProvider.GetRequiredService<OrderService>();
var repo2 = scope2.ServiceProvider.GetRequiredService<IOrderRepository>();
var clock1 = scope1.ServiceProvider.GetRequiredService<IClock>();
var clock2 = scope2.ServiceProvider.GetRequiredService<IClock>();
var utc = scope1.ServiceProvider.GetRequiredKeyedService<IClock>("utc");

Console.WriteLine($"不同 Scope 的 Scoped 仓库相同? {ReferenceEquals(repo1a, repo2)}");
Console.WriteLine($"跨 Scope 的 Singleton 相同? {ReferenceEquals(clock1, clock2)}");
Console.WriteLine($"Keyed 服务解析成功, Kind = {utc.Now.Kind}");
Console.WriteLine("scope2 下单: " + s3.PlaceOrder("显示器"));

// ===== 抽象（接口）与实现（类型声明必须放在顶级语句之后） =====
interface IClock { DateTime Now { get; } }
sealed class SystemClock : IClock { public DateTime Now => DateTime.Now; }
sealed class UtcClock : IClock { public DateTime Now => DateTime.UtcNow; }

interface IOrderRepository { string Save(string order); }
sealed class InMemoryOrderRepository : IOrderRepository
{
    private static int _counter;
    private readonly int _id = Interlocked.Increment(ref _counter);
    public string Save(string order) => $"[repo#{_id}] 已保存: {order}";
}

sealed class OrderService
{
    private readonly IOrderRepository _repo;
    private readonly IClock _clock;

    // 构造函数注入：容器解析时自动把依赖传进来
    public OrderService(IOrderRepository repo, IClock clock)
    {
        _repo = repo;
        _clock = clock;
    }

    public string PlaceOrder(string item)
        => _repo.Save($"{item} @ {_clock.Now:HH:mm}");
}`

const ex1Output = `$ dotnet run
根容器直接解析 Scoped：被拦截 ✔
同一 Scope 内两次解析 Transient OrderService 相同? False
同一 Scope 内两次解析 Scoped 仓库相同? True
scope1 下单: [repo#1] 已保存: 机械键盘 @ 10:30
scope1 下单: [repo#1] 已保存: 无线鼠标 @ 10:30
不同 Scope 的 Scoped 仓库相同? False
跨 Scope 的 Singleton 相同? True
Keyed 服务解析成功, Kind = Utc
scope2 下单: [repo#2] 已保存: 显示器 @ 10:30`

const keyedSnippet = `using System;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedSingleton<IClock, UtcClock>("utc");
services.AddTransient<Worker>();

var provider = services.BuildServiceProvider();
Console.WriteLine("Keyed 解析: " + provider.GetRequiredKeyedService<IClock>("utc").Name);
Console.WriteLine("构造函数注入: " + provider.GetRequiredService<Worker>().Describe());

interface IClock { string Name { get; } }
sealed class UtcClock : IClock { public string Name => "UTC"; }

sealed class Worker
{
    private readonly IClock _clock;
    public Worker([FromKeyedServices("utc")] IClock clock) => _clock = clock;
    public string Describe() => "Worker 使用 " + _clock.Name;
}`

const keyedOutput = `Keyed 解析: UTC
构造函数注入: Worker 使用 UTC`

const ex2Code = `using System;
using Microsoft.Extensions.DependencyInjection;

Console.WriteLine("--- A. 错误示范：Singleton 依赖 Scoped ---");
var badServices = new ServiceCollection();
badServices.AddScoped<RequestContext>();
badServices.AddSingleton<BadCache>();

try
{
    var badProvider = badServices.BuildServiceProvider(new ServiceProviderOptions
    {
        ValidateScopes = true,
        ValidateOnBuild = true,
    });
    _ = badProvider.GetRequiredService<BadCache>();
    Console.WriteLine("没有报错（不应该走到这里）");
}
catch (AggregateException ex)
{
    foreach (var inner in ex.InnerExceptions)
        Console.WriteLine("构建期拦截: " + inner.Message);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine("解析期拦截: " + ex.Message);
}

Console.WriteLine();
Console.WriteLine("--- B. 正确示范：Singleton 注入 IServiceScopeFactory，按需开 Scope ---");
var goodServices = new ServiceCollection();
goodServices.AddScoped<RequestContext>();
goodServices.AddSingleton<GoodCache>();

var provider = goodServices.BuildServiceProvider(new ServiceProviderOptions
{
    ValidateScopes = true,
    ValidateOnBuild = true,
});

var cache = provider.GetRequiredService<GoodCache>();
Console.WriteLine("第一次请求上下文: " + cache.NewRequestId());
Console.WriteLine("第二次请求上下文: " + cache.NewRequestId());

sealed class RequestContext
{
    public string RequestId { get; } = Guid.NewGuid().ToString("N")[..8];
}

sealed class BadCache
{
    public RequestContext Context { get; }
    public BadCache(RequestContext context) => Context = context;
}

sealed class GoodCache
{
    private readonly IServiceScopeFactory _scopeFactory;
    public GoodCache(IServiceScopeFactory scopeFactory) => _scopeFactory = scopeFactory;

    public string NewRequestId()
    {
        using var scope = _scopeFactory.CreateScope();
        return scope.ServiceProvider.GetRequiredService<RequestContext>().RequestId;
    }
}`

const ex2Output = `$ dotnet run
--- A. 错误示范：Singleton 依赖 Scoped ---
构建期拦截: Error while validating the service descriptor 'ServiceType: BadCache Lifetime: Singleton ImplementationType: BadCache': Cannot consume scoped service 'RequestContext' from singleton 'BadCache'.

--- B. 正确示范：Singleton 注入 IServiceScopeFactory，按需开 Scope ---
第一次请求上下文: 1ecfcb16
第二次请求上下文: def77b21
（每次运行生成的两个 ID 都不同，重点看两次不是同一个）`

const aspnetValidation = `// ASP.NET Core 中所有环境强制校验生命周期（Development 环境默认已开启）
var builder = WebApplication.CreateBuilder(args);
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});`

const ex3Install = `$ dotnet add package Microsoft.Extensions.DependencyInjection --version 8.0.1
$ dotnet add package Microsoft.Extensions.Options --version 8.0.2
$ dotnet add package Microsoft.Extensions.Configuration --version 8.0.0
$ dotnet add package Microsoft.Extensions.Options.ConfigurationExtensions --version 8.0.0`

const ex3Code = `using System;
using System.Collections.Generic;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;

// 内存配置源（模拟 appsettings.json）
var config = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string?>
    {
        ["App:Title"] = "订单服务 v1",
        ["App:MaxRetries"] = "3",
    })
    .Build();

var services = new ServiceCollection();
services.Configure<AppOptions>(config.GetSection("App"));
services.AddTransient<SettingsProbe>();
var provider = services.BuildServiceProvider();

using (var scope1 = provider.CreateScope())
{
    scope1.ServiceProvider.GetRequiredService<SettingsProbe>().Print("初始");
}

// 模拟配置热更新
config["App:Title"] = "订单服务 v2";
config.Reload();

using (var scope2 = provider.CreateScope())
{
    scope2.ServiceProvider.GetRequiredService<SettingsProbe>().Print("更新后");
}

sealed class AppOptions
{
    public string Title { get; set; } = "";
    public int MaxRetries { get; set; }
}

sealed class SettingsProbe
{
    private readonly IOptions<AppOptions> _options;
    private readonly IOptionsSnapshot<AppOptions> _snapshot;
    private readonly IOptionsMonitor<AppOptions> _monitor;

    public SettingsProbe(IOptions<AppOptions> options,
                         IOptionsSnapshot<AppOptions> snapshot,
                         IOptionsMonitor<AppOptions> monitor)
    {
        _options = options;
        _snapshot = snapshot;
        _monitor = monitor;
    }

    public void Print(string stage)
    {
        Console.WriteLine($"[{stage}] IOptions         = {_options.Value.Title} (MaxRetries={_options.Value.MaxRetries})");
        Console.WriteLine($"[{stage}] IOptionsSnapshot = {_snapshot.Value.Title}");
        Console.WriteLine($"[{stage}] IOptionsMonitor  = {_monitor.CurrentValue.Title}");
    }
}`

const ex3Output = `[初始] IOptions         = 订单服务 v1 (MaxRetries=3)
[初始] IOptionsSnapshot = 订单服务 v1
[初始] IOptionsMonitor  = 订单服务 v1
[更新后] IOptions         = 订单服务 v1 (MaxRetries=3)
[更新后] IOptionsSnapshot = 订单服务 v2
[更新后] IOptionsMonitor  = 订单服务 v2`

const ex4Code = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection;

var root = new MiniContainer()
    .Register<ILogger, ConsoleLogger>(Lifetime.Singleton)
    .Register<IRepo, SqlRepo>(Lifetime.Scoped)
    .Register<AppService, AppService>(Lifetime.Transient);

var scopeA = root.CreateScope();
var a1 = scopeA.Resolve<AppService>();
var a2 = scopeA.Resolve<AppService>();
a1.Run("scopeA 第一次");
a2.Run("scopeA 第二次");
Console.WriteLine($"scopeA 内两个 Transient 相同? {ReferenceEquals(a1, a2)}");

var scopeB = root.CreateScope();
var b1 = scopeB.Resolve<AppService>();
b1.Run("scopeB");
Console.WriteLine($"跨 Scope 的 Singleton ILogger 相同? {ReferenceEquals(scopeA.Resolve<ILogger>(), scopeB.Resolve<ILogger>())}");
Console.WriteLine($"跨 Scope 的 Scoped IRepo 相同? {ReferenceEquals(scopeA.Resolve<IRepo>(), scopeB.Resolve<IRepo>())}");

enum Lifetime { Singleton, Scoped, Transient }

sealed record ServiceDescriptor(Type ServiceType, Type ImplementationType, Lifetime Lifetime);

sealed class MiniContainer
{
    private readonly List<ServiceDescriptor> _descriptors;
    private readonly Dictionary<Type, object> _singletons;
    private readonly Dictionary<Type, object> _scoped = new();

    public MiniContainer()
    {
        _descriptors = new List<ServiceDescriptor>();
        _singletons = new Dictionary<Type, object>();
    }

    // Scope 构造：共享 root 的注册表与单例表，但拥有自己的 _scoped 字典
    private MiniContainer(List<ServiceDescriptor> descriptors, Dictionary<Type, object> singletons)
    {
        _descriptors = descriptors;
        _singletons = singletons;
    }

    public MiniContainer Register<TService, TImpl>(Lifetime lifetime)
        where TImpl : TService
    {
        _descriptors.Add(new ServiceDescriptor(typeof(TService), typeof(TImpl), lifetime));
        return this;
    }

    public MiniContainer CreateScope() => new(_descriptors, _singletons);

    public T Resolve<T>() => (T)Resolve(typeof(T));

    private object Resolve(Type serviceType)
    {
        var descriptor = _descriptors.FirstOrDefault(d => d.ServiceType == serviceType)
            ?? throw new InvalidOperationException($"未注册服务: {serviceType.Name}");

        if (descriptor.Lifetime == Lifetime.Singleton &&
            _singletons.TryGetValue(serviceType, out var single))
            return single;

        if (descriptor.Lifetime == Lifetime.Scoped &&
            _scoped.TryGetValue(serviceType, out var scoped))
            return scoped;

        // 1) 贪心选参：挑参数最多的 public 构造函数
        var ctor = descriptor.ImplementationType
            .GetConstructors(BindingFlags.Public | BindingFlags.Instance)
            .OrderByDescending(c => c.GetParameters().Length)
            .First();

        // 2) 递归解析构造函数参数
        var args = ctor.GetParameters().Select(p => Resolve(p.ParameterType)).ToArray();
        var instance = ctor.Invoke(args);

        // 3) 按生命周期缓存
        switch (descriptor.Lifetime)
        {
            case Lifetime.Singleton:
                lock (_singletons) { _singletons[serviceType] = instance; }
                break;
            case Lifetime.Scoped:
                _scoped[serviceType] = instance;
                break;
        }
        return instance;
    }
}

interface ILogger { void Log(string msg); }
sealed class ConsoleLogger : ILogger
{
    public void Log(string msg) => Console.WriteLine("  [log] " + msg);
}

interface IRepo { string Id { get; } }
sealed class SqlRepo : IRepo
{
    private static int _n;
    public string Id { get; } = $"repo#{++_n}";
}

sealed class AppService
{
    public ILogger Logger { get; }
    public IRepo Repo { get; }

    public AppService(ILogger logger, IRepo repo)
    {
        Logger = logger;
        Repo = repo;
    }

    public void Run(string msg) => Logger.Log($"{msg} (repo={Repo.Id})");
}`

const ex4Output = `$ dotnet run
  [log] scopeA 第一次 (repo=repo#1)
  [log] scopeA 第二次 (repo=repo#1)
scopeA 内两个 Transient 相同? False
  [log] scopeB (repo=repo#2)
跨 Scope 的 Singleton ILogger 相同? True
跨 Scope 的 Scoped IRepo 相同? False`

const goManualCode = `package main

import "context"

type OrderRepository interface {
    Save(ctx context.Context, order string) error
}

// 依赖通过构造函数显式传入（面向接口）
type OrderService struct {
    repo OrderRepository
}

func NewOrderService(repo OrderRepository) *OrderService {
    return &OrderService{repo: repo}
}

func main() {
    db := openDB()                       // 组合根：手动装配整个依赖图
    repo := NewSQLOrderRepository(db)
    svc := NewOrderService(repo)
    _ = svc
}`

const goWireCode = `//go:build wireinject

package main

import "github.com/google/wire"

// wire 会读取 wire.Build 里列出的构造函数，
// 生成 wire_gen.go：里面是普通 NewXxx(...) 调用，没有反射。
func InitOrderService(db *DB) *OrderService {
    wire.Build(NewSQLOrderRepository, NewOrderService)
    return nil
}`

const wireCommands = `$ go install github.com/google/wire/cmd/wire@latest
$ wire
wire: main/wire_gen.go: wrote 1 file
$ go run .`

const csharpEquivalentCode = `// 组合根：注册三个阶段的服务（对比 Go 手动 new 三个对象）
var services = new ServiceCollection();
services.AddScoped<IOrderRepository, SqlOrderRepository>();   // 对应 NewSQLOrderRepository(db)
services.AddScoped<OrderService>();                          // 对应 NewOrderService(repo)
var provider = services.BuildServiceProvider();

using var scope = provider.CreateScope();
var orderService = scope.ServiceProvider.GetRequiredService<OrderService>();`
</script>

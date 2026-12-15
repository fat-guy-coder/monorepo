<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">服务定位器与依赖注入（Service Locator / DI）</h1>
          <p class="text-sm text-slate-500 mt-1">把「我需要什么」从隐藏代码里拿到明面上：构造注入、服务定位器、Godot 组合根与手写 DI 容器</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 解耦与通信 · 3/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要依赖注入 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要依赖注入：类自己 new 依赖的麻烦
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一篇的<strong>观察者 / 事件总线</strong>解决「变化怎么通知」；这一篇解决另一类耦合：<strong>对象怎么拿到它要用的服务</strong>。
          最直接的写法是在类内部 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 或者用全局单例：
          HUD 自己 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new AudioService()</code>，存档逻辑自己
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode("/root/SaveManager")</code>。
          类看起来能跑，但它<strong>把自己和具体实现焊死了</strong>。
        </p>
        <div class="mb-4">
          <Code language="text" :code="tightCouplingDiagram" title="🧭 类内部直接创建依赖：测试与替换都很难" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>无法替换</strong>：测试 HUD 时只能真的创建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioService</code>、真的读磁盘；想换成假实现得改业务类代码。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>依赖不可见</strong>：只看类名和构造函数，不知道它偷偷用了哪些全局对象；改一个单例会影响所有调用方。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生命周期纠缠</strong>：服务需要「每局游戏一个新实例」时，全局单例做不到；场景节点被单例缓存后又容易泄漏。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>初始化顺序脆弱</strong>：依赖在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里现找，谁先谁后全靠约定，出问题就是空引用。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>依赖注入（Dependency Injection, DI）</strong>的思路是：类不自己创建依赖，而是声明「我需要哪些接口」，
          由<strong>外部（组合根 / 容器）</strong>把实现传进来。于是依赖关系变成了类签名的一部分，一眼可见、可替换、可测试。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            依赖注入像<strong>餐厅点菜时把食材直接送到后厨</strong>：厨师（业务类）只声明「我需要牛肉和番茄」，由采购（组合根）选好送进来；
            换供应商只要改采购，不用改菜谱。服务定位器则像后厨放一个<strong>公共仓库</strong>，厨师做菜做到一半自己跑去仓库翻找——仓库里有什么得自己确认，缺货就当场翻车。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <strong>构造注入</strong>像 React/Vue 组件的 <strong>props</strong>：父组件把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">api</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">store</code> 通过参数传进来，组件不自己 import 全局实例；
            <strong>服务定位器</strong>像在组件里直接 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useContainer().get(Api)</code> 或 Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">inject('api')</code>——用起来短，但依赖藏在函数体里，测试得先准备全局环境。
            Angular 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">constructor(private http: HttpClient)</code> 就是典型构造注入。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 后端里最地道的 DI 不是框架，而是<strong>在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main()</code> 里手动装配</strong>：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">store := NewPostgresStore(db)</code> → <code class="bg-teal-100 px-1 rounded text-xs font-mono">svc := NewUserService(store)</code> → <code class="bg-teal-100 px-1 rounded text-xs font-mono">handler := NewHandler(svc)</code>，
            业务层只依赖接口。服务定位器则类似包级全局变量或进程内 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Map</code> 注册表——写起来快，但依赖关系隐式、单测要重置全局状态。
            区别是 Go 通常靠「显式手工装配 + 接口」，C# 生态里还会用现成 DI 容器（ASP.NET Core 自带）。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>DI 不是「必须上框架」。游戏里最常见、成本最低的 DI 就是：<strong>纯 C# 逻辑类用构造函数接收接口，在唯一的组合根（如 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GameRoot._Ready</code>）里把实现 new 好传进去</strong>。
            本文会先讲清服务定位器（因为 Godot 的 Autoload 天然就是它），再讲构造注入与小容器，最后给出选型经验。</p>
        </aside>
      </section>

      <!-- 2. 控制反转与三种注入方式 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          控制反转与依赖注入的三种方式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>控制反转（Inversion of Control, IoC）</strong>是一个更宽泛的原则：对象不再自己控制「创建什么、何时调用」，
          而是把控制权交给外部（框架、容器、组合根）。经典说法是 Hollywood Principle：「Don't call us, we'll call you」。
          <strong>依赖注入是 IoC 的一种具体形式</strong>：依赖的创建权从类内部反转到外部，再通过参数/属性传回来。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注入方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">怎么做</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">构造注入</td><td class="px-4 py-2 border border-slate-200">依赖作为构造函数参数传入</td><td class="px-4 py-2 border border-slate-200">绝大多数纯 C# 服务 / 控制器 / 逻辑类</td><td class="px-4 py-2 border border-slate-200">必填依赖不可为空；依赖多时说明类职责可能过重</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性注入</td><td class="px-4 py-2 border border-slate-200">公开可赋值属性（或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Initialize</code> 方法）</td><td class="px-4 py-2 border border-slate-200">Godot Node（引擎要求无参构造）、可选依赖</td><td class="px-4 py-2 border border-slate-200">可能忘记赋值 → 使用前校验非空</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口注入</td><td class="px-4 py-2 border border-slate-200">类实现 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IInjectXxx</code>，由容器调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">InjectXxx(dep)</code></td><td class="px-4 py-2 border border-slate-200">少量受控扩展点、跨层注入</td><td class="px-4 py-2 border border-slate-200">C# 不常用，侵入性强；要有明确契约</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="injectionFormsCode" title="三种注入方式对比（纯 C#）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么<strong>构造注入是首选</strong>？因为它满足三点：<strong>依赖必填</strong>（缺参数编译不过，不会运行到一半才空引用）、
          <strong>不可变</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">readonly</code> 字段构造后即固定，状态清晰）、
          <strong>可读</strong>（看构造函数就知道这个类需要什么）。属性注入和接口注入留给「对象不是我们 new 的」场景——最典型的就是 Godot 节点。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 节点不能随意用构造函数注入</strong><br/>
            场景里的节点由引擎实例化，C# 脚本必须保留无参构造函数；而且构造函数执行时节点还没进场景树、拿不到子节点。
            所以 Godot Node 通常采用：<strong><code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 后的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Initialize(...)</code>（方法/属性注入）</strong>，或用 <strong><code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export]</code> 编辑器注入</strong>，或把逻辑拆到纯 C# 类里再用构造注入。
          </p>
        </aside>
      </section>

      <!-- 3. 服务定位器 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          服务定位器：全局注册表 GetService&lt;T&gt;()
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>服务定位器（Service Locator）</strong>把「依赖」集中放进一个全局注册表：
          启动时把服务注册进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;Type, object&gt;</code>，
          任何需要服务的地方调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetService&lt;T&gt;()</code> 按接口类型取出来。
          它确实实现了「调用方不依赖具体实现类」，但依赖关系是在<strong>运行时、方法体内部</strong>才确定的。
        </p>
        <div class="mb-4">
          <Code language="text" :code="serviceLocatorDiagram" title="🧭 服务定位器：对象主动去注册表取依赖" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          先看一个最小但完整的服务定位器实现（也就是一个手写的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceContainer</code>；下文为了区分场景，分别命名为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceRegistry</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceLocator</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DiContainer</code>）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="serviceLocatorCoreCode" title="ServiceRegistry.cs（服务定位器核心）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          使用方式：注册阶段把所有实现放进去，之后业务类在构造函数或方法里按接口取：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="serviceLocatorUsageCode" title="使用服务定位器" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          服务定位器的<strong>优点</strong>很直接：接入成本低（一行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resolve</code> 就能用）、不需要改构造函数签名、
          对 Godot 节点这类「引擎负责实例化、但到处都要用服务」的类很友好。
          Godot 的 Autoload 单例，本质上就是一个<strong>手写的服务定位器</strong>——下一节和第 5 节会看到。
        </p>
      </section>

      <!-- 4. 服务定位器 vs 依赖注入 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          服务定位器 vs 依赖注入：问题与取舍
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          服务定位器常被批评为「反模式」，不是因为它不能用，而是因为很容易被滥用成<strong>隐藏的全局状态</strong>。
          对比一下两者的核心差异：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">服务定位器</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">依赖注入</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">依赖声明</td><td class="px-4 py-2 border border-slate-200">藏在方法体里：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Locator.Get&lt;IAudio&gt;()</code></td><td class="px-4 py-2 border border-slate-200">写在构造函数 / 属性签名上，一目了然</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">失败时机</td><td class="px-4 py-2 border border-slate-200">运行时：没注册就抛异常 / 空引用</td><td class="px-4 py-2 border border-slate-200">编译期可查缺参；容器在启动时可校验注册表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">测试隔离</td><td class="px-4 py-2 border border-slate-400 text-amber-700">依赖全局注册表，测试要 setup/teardown，易互相污染</td><td class="px-4 py-2 border border-slate-200">直接传入 Fake，测试互不影响、可并行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">全局状态</td><td class="px-4 py-2 border border-slate-200">注册表本身是进程/全局单例，容易越塞越多</td><td class="px-4 py-2 border border-slate-200">容器实例作用域清晰，可为每局/每场景建独立容器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接入成本</td><td class="px-4 py-2 border border-slate-200">低，随处可调</td><td class="px-4 py-2 border border-slate-200">需要组合根 / 容器与一点样板</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 适配</td><td class="px-4 py-2 border border-slate-200">非常顺手：Autoload 就是它</td><td class="px-4 py-2 border border-slate-200">纯 C# 类很自然；Node 需 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Initialize</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code></td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          结论不是「服务定位器一律禁用」，而是<strong>分层使用</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>核心玩法 / 可测试逻辑</strong>：优先构造注入，依赖显式声明，测试直接传 Fake。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>全局基础设施</strong>（音频、存档、输入、场景切换）：用 Autoload 作为轻量服务定位器完全可以，Godot 项目里很常见；但服务数量要克制。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>边界适配</strong>：Node 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里从定位器取一次服务，存进字段或转交给纯 C# 逻辑类——把定位器收束在入口，而不是散落各处。</span> </li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：服务定位器最危险的不是写法，是「随手拿」</strong><br/>
            一旦业务逻辑里随处可见 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ServiceLocator.Instance.Get&lt;T&gt;()</code>，
            这个类就悄悄依赖了全世界：单测要启动整套全局服务，改注册表可能炸掉远处某个模块。
            更隐蔽的是初始化顺序：你无法从代码里看出「必须先 Register 再 Get」。<strong>可测试的代码应该能从构造函数直接看出全部依赖。</strong>
          </p>
        </aside>
      </section>

      <!-- 5. 完整示例 1：Godot 游戏服务定位器 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          完整示例 1：Godot 游戏服务定位器（Autoload 单例版）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里落地服务定位器最自然的方式：写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceLocator</code> Autoload，
          再写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameBoot</code> 在启动时注册全部服务。
          注册完成后，任何节点都可以在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里按接口取服务。
        </p>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>Autoload 顺序</strong>（Project Settings → Globals → Autoload，从上到下初始化）：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceLocator</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameBoot</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godotServiceLocatorCode" title="autoload/ServiceLocator.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="audioManagerCode" title="services/AudioManager.cs（接口 + 实现）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="gameBootCode" title="autoload/GameBoot.cs（注册服务 + 触发业务）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="shopButtonCode" title="ui/ShopButton.cs（消费者：按接口取服务）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">注册完成后自动打开商店按钮并购买一件物品，Output 大致如下：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotServiceLocatorOutput" title="📟 Output" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这个示例的关键点：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ShopButton</code> 只依赖
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IAudioService</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ISaveService</code> 两个接口，
          不知道具体实现是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioManager</code> 还是别的什么；
          而 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameBoot</code> 是唯一知道「哪个接口对应哪个实现」的地方。
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            ① 只注册<strong>接口</strong>（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Register&lt;IAudioService&gt;(audio)</code>），调用方也按接口取，不按具体类取；
            ② 注册集中在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GameBoot</code>，业务节点不互相注册；
            ③ <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Get&lt;T&gt;</code> 找不到时抛带服务名的明确异常，别返回 null 让调用方远处崩溃；
            ④ 注册<strong>幂等检查</strong>：重复注册直接报错，避免偷偷覆盖导致行为诡异。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Autoload 的初始化顺序</strong><br/>
            Autoload 按列表<strong>自上而下</strong>执行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_EnterTree</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code>。
            若 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GameBoot</code> 排在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ServiceLocator</code> 下面，或业务 Autoload 在 GameBoot 之前就 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 里取服务，就会拿到「未注册」异常。
            把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ServiceLocator</code> 放第一位、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GameBoot</code> 紧随其后；注册逻辑写在 GameBoot 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_EnterTree</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 时确认顺序。
          </p>
        </aside>
      </section>

      <!-- 6. 完整示例 2：构造注入的 HUD / 存档 / 音频服务 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          完整示例 2：构造注入的 HUD / 存档 / 音频服务
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现在把核心逻辑放进<strong>纯 C# 类</strong>（不继承 Node），依赖全部通过构造函数传入。
          这样 HUD 逻辑可以脱离 Godot 场景树运行，单测不需要启动引擎。
          真正挂在场景里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameRoot</code> 只负责在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里当<strong>组合根</strong>：创建实现、注入给 HUD。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="constructorInjectionCode" title="GameRoot.cs（接口 + 实现 + HUD + 组合根）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">在 Godot 场景中挂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameRoot</code>，Build 后运行：</p>
        <div class="mb-4">
          <Code language="bash" :code="constructorInjectionOutput" title="📟 Output" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对照前面的紧耦合写法，变化在于：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HudController</code> 内部<strong>一行 new 都没有</strong>，它也拿不到全局单例。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>写单测时直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new HudController(new FakeAudioService(), new FakeSaveService())</code>，不启动 Godot、不碰磁盘。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>要换存档实现（内存 → 本地文件 → 云存档），只改组合根这一处。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>依赖数量从构造函数签名直接看出来：如果构造函数要 8 个参数，就该拆分职责了。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 节点版 HUD 受引擎「无参构造」限制，不能直接构造注入；改为组合根在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Initialize(...)</code> 方法注入，或用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 编辑器注入（见第 8 节）。
        </p>
      </section>

      <!-- 7. 完整示例 3：手写 DI 容器 + Fake 测试 + ASP.NET Core 对比 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          完整示例 3：手写 DI 容器 + Fake 测试替换
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当依赖变多，手动 new 再一路传参会变成体力活。这时可以用一个小容器：<strong>字典注册 + 工厂委托</strong>。
          它比完整的反射 DI 框架简单得多，但已经具备核心能力：注册接口 → 工厂生产实现、单例 / 瞬时生命周期、按类型解析。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本项目手写容器</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ASP.NET Core DI</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注册</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RegisterSingleton&lt;I, T&gt;(factory)</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">services.AddSingleton&lt;I, T&gt;()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单例</td><td class="px-4 py-2 border border-slate-200">首次 Resolve 创建并缓存</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddSingleton</code>，整个应用生命周期一个实例</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">瞬时</td><td class="px-4 py-2 border border-slate-200">每次 Resolve 都调用工厂</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AddTransient</code>，每次解析新实例</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解析方式</td><td class="px-4 py-2 border border-slate-200">显式工厂里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">c.Resolve&lt;T&gt;()</code> 传参</td><td class="px-4 py-2 border border-slate-200">反射自动匹配构造函数参数（也可用工厂）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">测试替换</td><td class="px-4 py-2 border border-slate-200">注册 Fake 后 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Resolve</code></td><td class="px-4 py-2 border border-slate-200">测试时替换 ServiceCollection 注册或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">WebApplicationFactory</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用域</td><td class="px-4 py-2 border border-slate-200">单例 / 瞬时两档足够游戏使用</td><td class="px-4 py-2 border border-slate-200">另有 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddScoped</code>（每请求一个，对应游戏里每局/每场景）</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">容器本体（纯 C#，约 50 行）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="diContainerCode" title="DiContainer.cs（字典注册 + 工厂委托）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          用同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DiContainer</code> 演示<strong>生产装配</strong>与<strong>测试替换 Fake</strong>：
          业务类与示例 2 相同（接口 + 实现 + HUD），测试里把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IAudioService</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ISaveService</code> 换成了会记录调用的 Fake：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="diContainerTestCode" title="HudTests.cs（Fake 替换 + 测试断言）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">在 Godot 里挂一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">node</code> 或直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code> 的控制台入口调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HudTests.Run()</code>：</p>
        <div class="mb-4">
          <Code language="bash" :code="diContainerTestOutput" title="📟 Output" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">同样的装配在 ASP.NET Core 里长这样（内置容器，反射自动构造注入）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="aspNetCoreDiCode" title="Program.cs（ASP.NET Core 写法对照）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 ASP.NET Core 里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">app.Services.GetRequiredService&lt;T&gt;()</code> 在解析那一刻确实是服务定位器用法，
          但<strong>业务类内部不需要调用它</strong>——控制器/服务的构造函数参数由框架自动注入。反例是到处写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HttpContext.RequestServices.GetService&lt;T&gt;()</code>，
          那才是把 DI 用成了服务定位器。手写容器也保持同样纪律：<strong>只在组合根和边界解析，业务类用构造参数拿到依赖。</strong>
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>游戏的 DI 容器很小就够了：
            一个字典存工厂委托，单例与瞬时两种生命周期，启动时注册、边界处解析。
            <strong>不要为了 DI 引入反射扫描、自动装配、复杂的生命周期管理</strong>——Godot 场景节点有引擎自己的生命周期，框架很难比场景树 + <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Export]</code> 更懂。
            手写容器最大的价值是「测试可替换」和「依赖关系集中可见」。
          </p>
        </aside>
      </section>

      <!-- 8. Godot 实践：_Ready 注入、[Export]、何时不用 DI 框架 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot 实践：_Ready 注入、[Export] 注入与何时不用框架
        </h2>
        <h3 class="text-md font-semibold text-slate-700 mb-2">方式 A：组合根在 _Ready 注入依赖</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          场景节点由引擎创建，不能走构造函数，但可以加一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Initialize(...)</code> 方法（属性/方法注入）。
          父节点（组合根）在自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里调用它。
          注意 Godot 的子节点先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>：子节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里不要假设依赖已经注入，用到时再访问或在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Initialize</code> 里统一刷新 UI。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godotReadyInjectionCode" title="GameRoot.cs（组合根在 _Ready 里注入）" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">方式 B：[Export] 把依赖在编辑器里拖进去</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          对于「场景里已经存在的节点/资源」（音效播放器、存档节点、技能数据表、子弹预制体），最地道的 Godot 注入其实是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code>：
          在 Inspector 里拖引用，编译期有类型、可视化配置、不用写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 魔法路径。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="exportInjectionCode" title="HudView.cs（[Export] 编辑器注入）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 注入与构造注入并不冲突：
          <strong>节点/资源和基础设施（AudioStreamPlayer、NodePath）用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code>；纯 C# 服务接口用组合根构造注入</strong>。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">何时不用 DI 框架？</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>小项目 / Game Jam</strong>：两三个全局服务，Autoload 直接访问完全够用；等出现「测试要替换实现」或「初始化顺序失控」再上容器。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>服务本身就是唯一全局设施</strong>：如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveService</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioManager</code>，做成 Autoload 比注册容器更直白。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>依赖来自场景树 / 编辑器</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> 就是 Godot 的「注入」；不要用反射 DI 框架去接管场景节点。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>第三方 DI 框架</strong>（反射扫描、自动绑定）：对 Godot C# 的节点生命周期、场景切换、释放清理支持参差不齐，容易引入难查的问题；手写 50 行容器通常性价比更高。</span> </li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            组合根像<strong>餐厅后厨的开工准备</strong>：营业前统一把食材（服务）备好、分发给各工位（HUD、战斗、存档）；
            <code class="bg-orange-100 px-1 rounded text-xs font-mono">[Export]</code> 像厨房墙上提前挂好的<strong>专用厨具</strong>，谁用谁拿、位置固定；
            服务定位器像<strong>公共储物柜</strong>，急用时很方便，但用多了大家都来翻，缺东西时才发现没人补货。
            小厨房不需要复杂的供应链系统，够用就好。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断要不要上 DI 容器的简单标准：
            <strong>「我能不能在不开 Godot 编辑器的情况下测试核心玩法逻辑？」</strong>
            如果答案是需要先启动一堆 Autoload 和场景，那就在核心逻辑处改用构造注入；如果只是 UI 脚本取个音频服务，Autoload + 服务定位器完全合理。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>① 服务未注册 → 空引用 / 解析异常</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Get&lt;T&gt;()</code> 返回 null 或抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InvalidOperationException</code>。修法：启动时显式注册 + 失败快速（异常带服务名）+ 需要可选依赖时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryGet</code>；在组合根里做一次「启动自检」把所有必需服务 Resolve 一遍。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>② 初始化顺序错误</strong>：Autoload 顺序靠后、或在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code> 时就取还没注册的服务、或子节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 早于父节点注入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Initialize</code>。修法：ServiceLocator 排第一；依赖在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Initialize</code> 里使用而非 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>，或改为惰性获取。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>③ 单例持有场景节点导致泄漏</strong>：Autoload 服务缓存了当前场景的 HUD/玩家节点或订阅了它们的事件；切换场景后节点被 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code>，但服务仍持有强引用，旧节点无法释放、方法继续被调用。修法：服务尽量不持有节点引用；必须持有时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeakRef</code> / ID 查表 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsInstanceValid</code>，并在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 清理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>④ 测试不可替换</strong>：业务类里直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new AudioService()</code>、或直接读静态 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceLocator.Instance</code>、或依赖静态全局状态；测试时无法注入 Fake。修法：核心逻辑改为构造注入接口，容器注册处替换成 Fake，避免在业务类里直接访问全局单例。</span> </li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="commonDiMistakesCode" title="❌ 四种典型错误写法与修正" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：单例服务的释放责任</strong><br/>
            Autoload / 单例服务如果持有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AudioStreamPlayer</code>、订阅者列表、场景节点引用，
            在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_ExitTree</code>（退出游戏）或场景切换时都要主动清理订阅与引用。
            「单例不会死」不等于「放在里面的东西不用清理」——相反，正因为单例活得久，它持有的每个节点引用都可能成为泄漏源。
            调试时可在场景切换前后检查单例持有的引用数，或用 Godot 的 <strong>Debugger → Monitors → Object Count</strong> 观察节点数是否持续增长。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            ① 核心逻辑用纯 C# 类 + 构造注入接口；
            ② 全局基础设施用 Autoload 服务定位器，且只在边界节点取用；
            ③ 场景内节点/资源依赖用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Export]</code> 编辑器注入；
            ④ 注册集中在组合根，缺失服务报清晰错误；
            ⑤ 服务不持有场景节点，必须持有时用完即清、切场景时断开事件。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          服务定位器与依赖注入解决的都是「对象怎么拿到协作对象」，区别在于<strong>依赖是隐式还是显式</strong>。
          一张表做选型：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">纯 C# 玩法逻辑 / 规则系统</td><td class="px-4 py-2 border border-slate-200">构造函数注入接口</td><td class="px-4 py-2 border border-slate-200">显式依赖、可单测、可替换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">需要依赖注入的多个类 + 统一装配</td><td class="px-4 py-2 border border-slate-200">手写 DI 容器（字典 + 工厂）</td><td class="px-4 py-2 border border-slate-200">集中装配、测试注册 Fake</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">全局唯一基础设施（音频/存档/输入）</td><td class="px-4 py-2 border border-slate-200">Autoload 单例 / 轻量服务定位器</td><td class="px-4 py-2 border border-slate-200">Godot 原生支持、少样板</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">场景内节点、资源引用</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 编辑器注入</td><td class="px-4 py-2 border border-slate-200">可视化、类型安全、无需路径查找</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Node 需要拿到 C# 服务</td><td class="px-4 py-2 border border-slate-200">组合根调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Initialize(...)</code></td><td class="px-4 py-2 border border-slate-200">绕开无参构造限制，依赖仍在边界显式传入</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>控制反转</strong>：把「创建依赖、调用时机」的控制权交给外部；<strong>依赖注入</strong>是 IoC 的具体实现，构造注入是 C# 首选。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>服务定位器</strong> = 全局注册表 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetService&lt;T&gt;()</code>；核心问题是隐式依赖、全局状态、测试难、初始化顺序难查，适合作为边界设施而非核心逻辑。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 项目实践</strong>：Autoload 做轻量定位器、手写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServiceLocator</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Initialize</code> 注入、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 编辑器注入；小项目无需 DI 框架。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>手写 DI 容器</strong>用字典 + 工厂委托即可；测试期间注册 Fake 替换实现，这正是 ASP.NET Core DI 的核心用法，只是框架靠反射自动构造注入。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>💡 下一步：</strong>下一篇 <Link :route="'game-dp-decouple-4-sandbox-typeobject'" text="子类沙箱与类型对象" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
          讲另一种减少继承耦合的思路——用数据组合代替子类爆炸，它也常与依赖注入配合使用（把「类型定义」作为服务注入）。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-decouple-2-event-queue'" text="← 上一节：事件队列与消息系统" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-decouple-4-sandbox-typeobject'" text="下一节：子类沙箱与类型对象 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>
<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要依赖注入" },
  { id: "sec-2", name: "控制反转与三种注入" },
  { id: "sec-3", name: "服务定位器模式" },
  { id: "sec-4", name: "服务定位器 vs 依赖注入" },
  { id: "sec-5", name: "示例1：Godot 服务定位器" },
  { id: "sec-6", name: "示例2：构造注入 HUD/存档/音频" },
  { id: "sec-7", name: "示例3：手写 DI 容器 + Fake" },
  { id: "sec-8", name: "Godot 注入实践与选型" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const tightCouplingDiagram = `【紧耦合：类内部自己创建依赖】
  ┌────────────┐  new()   ┌──────────────┐
  │    HUD     │─────────►│ AudioService │（具体实现，无法替换）
  │            │──new()──►│ FileSave     │（测试真写磁盘）
  └────────────┘          └──────────────┘
  依赖藏在实现里：构造函数看不出，测试时换不掉。

【依赖注入：外部把实现传进来】
  ┌──────────────┐       ┌────────────────────┐
  │   GameRoot   │──new─►│ AudioService       │
  │ (组合根)     │──new─►│ SaveService        │
  └──────┬───────┘       └────────────────────┘
         │ 构造/Initialize(IAudioService, ISaveService)
         ▼
  ┌────────────┐  只依赖接口，测试可传 Fake
  │    HUD     │
  └────────────┘`

const injectionFormsCode = `// 1. 构造注入（首选）：依赖必填、readonly 不可变、签名即文档
public sealed class HudController
{
    private readonly IAudioService _audio;
    private readonly ISaveService _save;
    public HudController(IAudioService audio, ISaveService save)
    {
        _audio = audio;
        _save = save;
    }
    public void OnDamaged(int amount) => _audio.PlaySfx("hurt");
}

// 2. 属性/方法注入：适合 Godot Node / 可选依赖（使用前判空）
public partial class HudNode : Godot.CanvasLayer
{
    public IAudioService? Audio { get; set; }
    public void Initialize(IAudioService audio) => Audio = audio;
}

// 3. 接口注入：类实现约定接口，由外部调用注入方法（C# 较少用）
public interface IAudioConsumer { void InjectAudio(IAudioService audio); }
public sealed class ShopPanel : IAudioConsumer
{
    private IAudioService? _audio;
    public void InjectAudio(IAudioService audio) => _audio = audio;
}`

const serviceLocatorDiagram = `【服务定位器：对象主动去注册表取】
  启动阶段（Register）                    运行阶段（Get）
  ┌────────────────────┐            ┌──────────────────┐
  │ AudioManager       │──注册────► │  ServiceRegistry │
  │ SaveService        │──注册────► │ : Dictionary     │
  │ (自动或启动时装配) │            │  Type -> object  │
  └────────────────────┘            └────────┬─────────┘
                                             │ Get<IAudioService>()
                                             ▼
                                    ┌──────────────────┐
                                    │   ShopButton     │ 方法体内部才取依赖
                                    └──────────────────┘
  外部只看得到接口，但「按钮需要音频」这件事在构造函数里是隐形的。`

const serviceLocatorCoreCode = `using System;
using System.Collections.Generic;

// 服务定位器核心：类型 → 实例 的全局注册表
public sealed class ServiceRegistry
{
    private readonly Dictionary<Type, object> _services = new();

    public void Register<T>(T service, bool overwrite = false) where T : class
    {
        ArgumentNullException.ThrowIfNull(service);
        Type key = typeof(T);
        if (!overwrite && _services.ContainsKey(key))
            throw new InvalidOperationException($"服务 {key.Name} 已注册（避免静默覆盖）");
        _services[key] = service;
    }

    public T Get<T>() where T : class
    {
        if (_services.TryGetValue(typeof(T), out object? svc))
            return (T)svc;
        throw new InvalidOperationException($"服务 {typeof(T).Name} 未注册：请检查启动装配顺序");
    }

    public bool TryGet<T>(out T? service) where T : class
    {
        if (_services.TryGetValue(typeof(T), out object? svc))
        {
            service = (T)svc;
            return true;
        }
        service = null;
        return false;
    }

    public void Unregister<T>() where T : class => _services.Remove(typeof(T));
}`

const serviceLocatorUsageCode = `public interface IAudioService { void PlaySfx(string id); }
public interface ISaveService { void Save(string slot, string data); }
public sealed class ConsoleAudio : IAudioService
{
    public void PlaySfx(string id) => Console.WriteLine($"[Audio] play {id}");
}
public sealed class MemorySave : ISaveService
{
    private readonly Dictionary<string, string> _slots = new();
    public void Save(string slot, string data)
    {
        _slots[slot] = data;
        Console.WriteLine($"[Save] {slot} = {data}");
    }
}
// 业务类：依赖藏在方法体里——这是服务定位器方便也是隐患的地方
public sealed class ShopButton
{
    private readonly ServiceRegistry _registry;
    public ShopButton(ServiceRegistry registry) => _registry = registry;
    public void Buy()
    {
        // 看构造函数完全看不出需要音频和存档，只看这两行才知道
        _registry.Get<ISaveService>().Save("slot1", "gold=90");
        _registry.Get<IAudioService>().PlaySfx("buy");
    }
}
// 启动装配 + 运行
var registry = new ServiceRegistry();
registry.Register<IAudioService>(new ConsoleAudio());
registry.Register<ISaveService>(new MemorySave());
new ShopButton(registry).Buy();
// [Save] slot1 = gold=90
// [Audio] play buy`


const godotServiceLocatorCode = `using Godot;
using System;
using System.Collections.Generic;
// autoload/ServiceLocator.cs（Autoload 顺序：第 1 位）
public partial class ServiceLocator : Node
{
    public static ServiceLocator Instance { get; private set; }
    private readonly Dictionary<Type, object> _services = new();
    public override void _EnterTree() => Instance = this;
    public override void _ExitTree()
    {
        _services.Clear();
        if (ReferenceEquals(Instance, this))
            Instance = null;
    }
    public void Register<T>(T service, bool overwrite = false) where T : class
    {
        ArgumentNullException.ThrowIfNull(service);
        Type key = typeof(T);
        if (!overwrite && _services.ContainsKey(key))
            throw new InvalidOperationException($"服务 {key.Name} 已注册");
        _services[key] = service;
    }
    public T Get<T>() where T : class
    {
        if (_services.TryGetValue(typeof(T), out object? svc))
            return (T)svc;
        throw new InvalidOperationException($"服务 {typeof(T).Name} 未注册，请检查 GameBoot 装配");
    }
    public bool TryGet<T>(out T? service) where T : class
    {
        if (_services.TryGetValue(typeof(T), out object? svc))
        {
            service = (T)svc;
            return true;
        }
        service = null;
        return false;
    }
}`

const audioManagerCode = `using Godot;
using System.Collections.Generic;
public interface IAudioService
{
    void PlaySfx(string id, float volume = 1f);
}
public interface ISaveService
{
    void Save(string slot, string payload);
    string Load(string slot);
}
// services/AudioManager.cs：挂在 GameBoot 场景下的节点
public partial class AudioManager : Node, IAudioService
{
    [Export] public AudioStreamPlayer SfxPlayer { get; set; }
    public void PlaySfx(string id, float volume = 1f)
    {
        GD.Print($"[Audio] 播放 {id} (volume={volume})");
        // 实际项目：按 id 取 AudioStream，赋给 SfxPlayer.Stream 后 Play()
    }
}
// 内存版存档服务（真实项目可替换成读写 user://save.json 的实现）
public sealed class MemorySaveService : ISaveService
{
    private readonly Dictionary<string, string> _slots = new();
    public void Save(string slot, string payload)
    {
        _slots[slot] = payload;
        GD.Print($"[Save] {slot} = {payload}");
    }
    public string Load(string slot) => _slots.TryGetValue(slot, out string? data) ? data : "";
}`

const gameBootCode = `using Godot;

// autoload/GameBoot.cs（Autoload 顺序：第 2 位，紧跟在 ServiceLocator 后面）
// 职责：唯一的注册点（组合根）
public partial class GameBoot : Node
{
    public override void _Ready()
    {
        ServiceLocator locator = GetNode<ServiceLocator>("/root/ServiceLocator");

        // 注册接口 → 实现；只暴露接口，业务代码拿不到具体类型细节
        AudioManager audio = GetNode<AudioManager>("AudioManager");
        locator.Register<IAudioService>(audio);
        locator.Register<ISaveService>(new MemorySaveService());

        // 启动自检：确保关键服务都能解析（缺了立刻在启动时报错）
        _ = locator.Get<IAudioService>();
        _ = locator.Get<ISaveService>();
        GD.Print("[Boot] 服务注册完成");

        // 调试：模拟玩家点了一次商店按钮
        ShopButton button = GetNode<ShopButton>("../Main/UI/ShopButton");
        button.Buy("sword", 10);
    }
}`

const shopButtonCode = `using Godot;

// ui/ShopButton.cs：消费者只关心接口，且只在边界（_Ready）访问定位器一次
public partial class ShopButton : Button
{
    private IAudioService _audio;
    private ISaveService _save;

    public override void _Ready()
    {
        ServiceLocator locator = GetNode<ServiceLocator>("/root/ServiceLocator");
        _audio = locator.Get<IAudioService>();
        _save = locator.Get<ISaveService>();
    }

    public void Buy(string itemId, int price)
    {
        _save.Save("slot1", $"buy:{itemId};cost:{price}");
        _audio.PlaySfx("coin", 0.8f);
        GD.Print($"[Shop] 已购买 {itemId}");
    }
}`

const godotServiceLocatorOutput = `# dotnet build 成功后运行主场景：
[Boot] 服务注册完成
[Save] slot1 = buy:sword;cost:10
[Audio] 播放 coin (volume=0.8)
[Shop] 已购买 sword`

const constructorInjectionCode = `using System;
using System.Collections.Generic;
using Godot;
public interface IAudioService { void PlaySfx(string id); }
public interface ISaveService { void Save(string slot, string payload); string? Load(string slot); }
// 具体实现 1：音频（真实项目里可以包装 AudioStreamPlayer）
public sealed class AudioService : IAudioService
{
    public void PlaySfx(string id) => Console.WriteLine($"[Audio] play {id}");
}
// 具体实现 2：存档（可再派生 FileSaveService / CloudSaveService）
public sealed class SaveService : ISaveService
{
    private readonly Dictionary<string, string> _store = new();
    private readonly string _namespace;
    public SaveService(string ns = "default") => _namespace = ns;
    public void Save(string slot, string payload)
    {
        _store[slot] = payload;
        Console.WriteLine($"[Save:{_namespace}] {slot} = {payload}");
    }
    public string? Load(string slot) =>
        _store.TryGetValue(slot, out string? value) ? value : null;
}
// 核心逻辑：完全不知道具体实现是谁，也不访问任何全局对象
public sealed class HudController
{
    private readonly IAudioService _audio;
    private readonly ISaveService _save;
    private int _hp = 100;
    public HudController(IAudioService audio, ISaveService save)
    {
        _audio = audio;
        _save = save;
    }
    public void OnPlayerDamaged(int amount)
    {
        _hp = Math.Max(0, _hp - amount);
        Console.WriteLine($"[HUD] HP={_hp}");
        _audio.PlaySfx("hurt");
        if (_hp == 0) _save.Save("autosave", $"hp={_hp};state=dead");
    }
}
// 组合根：唯一知道「接口 → 具体实现」的地方
public partial class GameRoot : Node
{
    public override void _Ready()
    {
        IAudioService audio = new AudioService();
        ISaveService save = new SaveService("slot1");
        var hud = new HudController(audio, save);   // 构造注入
        hud.OnPlayerDamaged(35);
        hud.OnPlayerDamaged(70);                    // 合计 105 → HP 归 0，触发自动存档
    }
}`

const constructorInjectionOutput = `[HUD] HP=65
[Audio] play hurt
[HUD] HP=0
[Audio] play hurt
[Save:slot1] autosave = hp=0;state=dead`


const diContainerCode = `using System;
using System.Collections.Generic;
// DiContainer.cs：字典注册 + 工厂委托（约 50 行，够游戏用）
public sealed class DiContainer
{
    // 类型 → 工厂：传入容器，方便工厂里继续 Resolve 其他依赖
    private readonly Dictionary<Type, Func<DiContainer, object>> _factories = new();
    private readonly Dictionary<Type, object> _singletons = new();
    public void RegisterSingleton<TService>(TService instance) where TService : class
    {
        ArgumentNullException.ThrowIfNull(instance);
        _singletons[typeof(TService)] = instance;
        _factories[typeof(TService)] = _ => instance;
    }
    // 单例工厂：首次解析时创建并缓存
    public void RegisterSingleton<TService>(Func<DiContainer, TService> factory) where TService : class
        => _factories[typeof(TService)] = c => c.GetOrCreateSingleton(factory);
    // 瞬时工厂：每次解析都重新创建
    public void RegisterTransient<TService>(Func<DiContainer, TService> factory) where TService : class
        => _factories[typeof(TService)] = c => factory(c);
    public TService Resolve<TService>() where TService : class
    {
        if (_factories.TryGetValue(typeof(TService), out Func<DiContainer, object>? factory))
            return (TService)factory(this);
        throw new InvalidOperationException($"服务 {typeof(TService).Name} 未注册，无法解析");
    }
    public bool IsRegistered<TService>() => _factories.ContainsKey(typeof(TService));
    private TService GetOrCreateSingleton<TService>(Func<DiContainer, TService> factory)
        where TService : class
    {
        Type key = typeof(TService);
        if (_singletons.TryGetValue(key, out object? existing))
            return (TService)existing;
        TService created = factory(this);
        _singletons[key] = created;
        return created;
    }
}`

const diContainerTestCode = `using System;
using System.Collections.Generic;
// 被测业务类（接口定义同示例 2）
public interface IAudioService { void PlaySfx(string id); }
public interface ISaveService { void Save(string slot, string payload); }
public sealed class HudController
{
    private readonly IAudioService _audio;
    private readonly ISaveService _save;
    private int _hp = 100;
    public HudController(IAudioService audio, ISaveService save)
    {
        _audio = audio;
        _save = save;
    }
    public void OnPlayerDamaged(int amount)
    {
        _hp = Math.Max(0, _hp - amount);
        _audio.PlaySfx("hurt");
        if (_hp == 0) _save.Save("autosave", $"hp={_hp}");
    }
}
// Fake：只记录调用，不发声、不读写磁盘
public sealed class FakeAudioService : IAudioService
{
    public List<string> Played { get; } = new();
    public void PlaySfx(string id) => Played.Add(id);
}
public sealed class FakeSaveService : ISaveService
{
    public Dictionary<string, string> Slots { get; } = new();
    public void Save(string slot, string payload) => Slots[slot] = payload;
}
// 测试：把容器里的实现换成 Fake，断言行为（实际项目用 xUnit / NUnit）
public static class HudTests
{
    public static void Run()
    {
        var container = new DiContainer();
        container.RegisterSingleton<IAudioService>(new FakeAudioService());
        container.RegisterSingleton<ISaveService>(new FakeSaveService());
        container.RegisterTransient<HudController>(c =>
            new HudController(c.Resolve<IAudioService>(), c.Resolve<ISaveService>()));
        var hud = container.Resolve<HudController>();
        var audio = (FakeAudioService)container.Resolve<IAudioService>();
        var save = (FakeSaveService)container.Resolve<ISaveService>();
        hud.OnPlayerDamaged(30);
        hud.OnPlayerDamaged(70);   // 累计 100 → HP=0
        Assert(audio.Played.Count == 2 && audio.Played[0] == "hurt", "应该播放两次 hurt");
        Assert(save.Slots["autosave"] == "hp=0", "HP 归零时应写入 autosave=hp=0");
        Console.WriteLine("[Test] 2 passed");
    }
    private static void Assert(bool condition, string message)
    {
        if (!condition) throw new Exception($"FAIL: {message}");
    }
}`

const diContainerTestOutput = `# 由测试入口 / 控制台调用 HudTests.Run()：
[Test] 2 passed
# 如果把业务类里硬编码的 new AudioService() 换不掉，这里就无法跑 Fake 断言；
# 通过容器只替换注册的 2 行，被测代码一行不改。`

const aspNetCoreDiCode = `// Program.cs（ASP.NET Core 内置 DI 对照，非本项目代码）
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IAudioService, AudioService>();   // 对应 RegisterSingleton
builder.Services.AddSingleton<ISaveService, SaveService>();
builder.Services.AddTransient<HudController>();                 // 对应 RegisterTransient
var app = builder.Build();

// 解析：容器反射 HudController 构造函数并自动注入参数
using var scope = app.Services.CreateScope();
var hud = scope.ServiceProvider.GetRequiredService<HudController>();
hud.OnPlayerDamaged(100);
app.Run();

// 测试替换（xUnit + WebApplicationFactory 思路）：
// services.RemoveAll<IAudioService>();
// services.AddSingleton<IAudioService, FakeAudioService>();`

const godotReadyInjectionCode = `using Godot;

// 组合根：场景里先放好 AudioManager、HudView 等节点，在 _Ready 里把依赖接上
public partial class GameRoot : Node
{
    public override void _Ready()
    {
        // 基础设施：可以来自节点，也可以是纯 C# 实现
        var audio = new AudioService();                 // 或 GetNode<AudioManager>("AudioManager")
        var save = new SaveService("slot1");

        // Godot 子节点 _Ready 先于父节点执行，所以这里调用 Initialize 是安全的
        var hud = GetNode<HudView>("UI/Hud");
        hud.Initialize(audio, save);
        hud.OnPlayerDamaged(40);

        // 其他系统用同一组实例
        var shop = GetNode<ShopView>("UI/Shop");
        shop.Initialize(audio, save);
    }
}`

const exportInjectionCode = `using Godot;

// HudView.cs：场景内节点/资源用 [Export] 在 Inspector 里注入
public partial class HudView : CanvasLayer
{
    [Export] public AudioStreamPlayer SfxPlayer { get; set; } = null!;
    [Export] public Label HpLabel { get; set; } = null!;
    [Export] public NodePath SaveServicePath { get; set; } = NodePath.Empty;

    private ISaveService _save = null!;

    public override void _Ready()
    {
        if (SaveServicePath.IsEmpty)
            throw new InvalidOperationException("HudView.SaveServicePath 未在 Inspector 中设置");
        if (GetNode(SaveServicePath) is ISaveService save)
            _save = save;
        else
            throw new InvalidOperationException("SaveServicePath 指向的节点未实现 ISaveService");
    }

    public void OnPlayerDamaged(int hp)
    {
        HpLabel.Text = $"HP: {hp}";
        SfxPlayer.Play();                       // 音频资源由 [Export] 注入
        if (hp == 0) _save.Save("autosave", "hp=0");
    }
}`

const commonDiMistakesCode = `// ❌ 1. 服务未注册 / 返回 null：远处才空引用崩溃
// 修法：启动自检 + 明确异常信息 + 可选依赖用 TryGet 并判空
if (!locator.TryGet<IAudioService>(out var audio))
    GD.PushError("IAudioService 未注册：检查 GameBoot 是否在 ServiceLocator 之后启动");
// ❌ 2. 初始化顺序：Autoload 列表顺序反了 / 太早取服务
// ServiceLocator 放在 GameBoot 后面 → GameBoot._Ready 时 ServiceLocator 还没进树
// 修法：Project Settings 里 ServiceLocator 排第一；业务节点延迟到 Initialize 再取
// ❌ 3. 单例缓存场景节点 → 切场景后旧节点泄漏 / 幽灵调用
public partial class AudioManager : Node, IAudioService
{
    public Node2D CurrentPlayer;   // 场景切换后旧 Player 已 QueueFree，这里仍引用着
}
// ✅ 修法：不存节点；必须存时存 ID + 校验，场景退出时清空
private ulong _playerId;
public void BindPlayer(Node2D player) => _playerId = player.GetInstanceId();
public Node2D? GetPlayerOrNull()
{
    var obj = GodotObject.InstanceFromId(_playerId);
    return obj is Node2D p && IsInstanceValid(p) && !p.IsQueuedForDeletion() ? p : null;
}
// ❌ 4. 测试不可替换：业务类内部直接创建具体实现 / 访问全局单例
public sealed class BadHud
{
    private readonly IAudioService _audio = new AudioService();   // 焊死
    private readonly ISaveService _save = ServiceLocator.Instance.Get<ISaveService>(); // 依赖全局
}
// ✅ 修法：依赖从构造函数传入，测试传入 Fake；
//    只有 Godot Node 边界才访问 ServiceLocator，并把结果传给纯 C# 逻辑类`

</script>

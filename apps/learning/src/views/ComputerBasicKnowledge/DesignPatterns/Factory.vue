<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🏭 工厂模式（简单工厂 / 工厂方法）</h1>
          <p class="text-sm text-slate-500 mt-1">把「new 一个对象」收进工厂：创建与使用分离，新增产品尽量不动旧代码</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">创建型模式</span>
        </div>
      </div>
    </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />
      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题：为什么不能到处 new</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>工厂模式（Factory Pattern）</strong>是一类创建型设计模式：它把「实例化哪个具体类」的决定从调用方移到工厂里。
          调用方只面向<strong>产品接口</strong>编程，拿到对象后直接使用，不再关心对象是怎么造出来的。
          它的核心价值只有一句话：<strong>将对象的创建与使用分离</strong>。</p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          想象一个电商结算函数，最初只接支付宝，于是里面写了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new AlipayChannel()</code>。
          半年后要加微信支付，你得回来改这个函数；再后面要加 PayPal、银联、海外钱包，每次都要改、每次都要重测整套结算流程。
          更糟的是，单元测试想换一个假的支付通道，却发现创建逻辑和业务逻辑缠在一起。</p>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-red-50 border border-red-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-red-800 mb-2">❌ 没有工厂：调用方直接 new</p>
            <ul class="space-y-1.5 text-xs text-red-700 leading-relaxed">
              <li>▸ 业务代码认识所有具体类，依赖面大</li>
              <li>▸ 新增产品要回来改 if / switch</li>
              <li>▸ 构造参数（配置、连接、路径）散落各处</li>
              <li>▸ 测试时很难替换成 Mock 实现</li>
            </ul>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-2">✅ 有工厂：调用方只面向接口</p>
            <ul class="space-y-1.5 text-xs text-emerald-700 leading-relaxed">
              <li>▸ 业务代码只依赖 <code class="bg-emerald-100 px-1 rounded font-mono">Product</code> 接口</li>
              <li>▸ 具体类变化被关在工厂内部</li>
              <li>▸ 构造细节集中管理，便于配置化</li>
              <li>▸ 测试注入一个 MockFactory 即可</li>
            </ul>
          </div>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            工厂模式就像前端里的<strong>组件映射表 / 动态组件</strong>：Vue 里写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;component :is="widgetMap[type]" /&gt;</code>，
            或 React 里写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">const Comp = registry[type] ?? Fallback</code>——调用方只说「我要 type」，不 import 具体组件。
            工厂方法更进一步，相当于「每个业务页面各自实现一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">createWidget()</code>」，把选择权交给子类。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有构造函数重载，社区惯例就是用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">NewXxx(cfg) (*Xxx, error)</code> 这类构造函数当工厂；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql</code> 的驱动注册表（<code class="bg-teal-100 px-1 rounded text-xs font-mono">sql.Register</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">sql.Open</code>）则是「产品注册表」的教科书案例：
            调用方只拿到 <code class="bg-teal-100 px-1 rounded text-xs font-mono">*sql.DB</code>，背后是 MySQL 还是 PostgreSQL 由注册表和 DSN 决定。
            工厂方法在 Go 里常表现为返回接口的构造器 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func NewUploader(kind string) (Uploader, error)</code>，配合 <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 的 Handler 接口做可插拔中间件。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            去 4S 店买车，你只需要告诉销售「我要一辆 SUV」，不需要自己冲进车间焊接钢板、装发动机。
            销售台就是<strong>工厂</strong>，整车就是<strong>产品</strong>，「我要 SUV」就是<strong>产品类型参数</strong>。
            如果品牌要新增一款电动车，你有两种做法：让销售台多记一个车型（简单工厂），或者新开一家专门卖电动车的门店（工厂方法，每家店自己决定造什么）。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>严格来说，<strong>简单工厂不在 GoF 23 种设计模式里</strong>，它更像一种编码习惯；
            而<strong>工厂方法</strong>和下一节的<strong>抽象工厂</strong>才是正式的 GoF 模式。面试和工程里都别把三者混为一谈——先记住一句话：
            <strong>简单工厂用 if / switch 选择产品，工厂方法用子类 / 注册表选择产品，抽象工厂一次创建一族产品。</strong>
          </p>
        </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：四个角色各管什么</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看工厂方法的标准结构。所谓「延迟到子类」，是指抽象工厂只声明 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">createProduct(): Product</code>，
          真正 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return new ConcreteProduct()</code> 的动作放在每个具体工厂里。
          简单工厂则是把具体工厂合并成一个带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">switch</code> 的类，其他角色相同。</p>
        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🧱 工厂方法模式结构" :hiddenToolbar="true" />
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">1. 抽象产品 Product</p>
            <p class="text-xs text-cyan-700 leading-relaxed">所有产品的共同接口：<code class="bg-cyan-100 px-1 rounded font-mono">drive()</code>、<code class="bg-cyan-100 px-1 rounded font-mono">render()</code>、<code class="bg-cyan-100 px-1 rounded font-mono">pay()</code>。调用方只依赖它，这是解耦的落点。</p>
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">2. 具体产品 ConcreteProduct</p>
            <p class="text-xs text-cyan-700 leading-relaxed"><code class="bg-cyan-100 px-1 rounded font-mono">Car</code>、<code class="bg-cyan-100 px-1 rounded font-mono">Bike</code>、<code class="bg-cyan-100 px-1 rounded font-mono">AlipayChannel</code> 等真正干活的类。产品族越丰富，这里类越多，但彼此独立。</p>
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">3. 抽象工厂 Factory / Creator</p>
            <p class="text-xs text-cyan-700 leading-relaxed">声明 <code class="bg-cyan-100 px-1 rounded font-mono">createProduct(): Product</code>。简单工厂里退化为一个静态方法，工厂方法里是一个接口 / 抽象类。</p>
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">4. 具体工厂 ConcreteFactory</p>
            <p class="text-xs text-cyan-700 leading-relaxed">每个产品配一个工厂（或注册表条目），决定实例化哪个具体产品，并收敛构造参数与初始化细节。</p>
          </div>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">客户端只走这条路径</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600 text-sm">客户端向<strong>抽象工厂</strong>发出创建请求（例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">factory.create()</code>）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600 text-sm">具体工厂执行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new ConcreteProduct()</code>，完成构造与依赖配置。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600 text-sm">工厂以<strong>抽象产品</strong>类型返回对象，客户端看不到也不需要具体类名。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600 text-sm">客户端通过产品接口调用业务方法，从此「创建」与「使用」彻底分开。</span>
          </li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：工厂不是「工具函数集合」</strong><br/>
            如果一个工厂只是把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Xxx()</code> 原样转手返回、没有任何参数收敛、没有隐藏分支或配置差异，
            那它只是多了一层无意义的间接调用。判断标准：<strong>工厂里是否藏着一个「会变化的选择」</strong>——
            类型分支、环境配置、构造参数、实例化前的校验或缓存，至少占一样才值得抽工厂。</p>
        </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 / 日常工程</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          工厂模式不是「看到 new 就套一个工厂」，真正值得用它的信号通常有三个：
          <strong>创建逻辑有分支或配置差异</strong>、<strong>构造过程比较重</strong>（连库、读文件、实例化场景）、
          <strong>使用方希望替换实现</strong>（测试 Mock、多平台适配、多渠道接入）。下面按四个场景展开。</p>
        <!-- 3.1 前端 -->
        <h3 class="text-md font-semibold text-slate-700 mb-2">🎯 前端（TypeScript / Vue / React）</h3>
        <ul class="space-y-2 text-slate-600 mb-3">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>UI 组件工厂：</strong>后台配置驱动的表单/图表渲染器，按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">schema.type</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TextInput</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Select</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DatePicker</code> 的工厂函数或注册表；新增控件只注册新条目，不改渲染器主流程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>支付渠道工厂：</strong>结算台根据用户选择的渠道创建对应 SDK 适配器（支付宝、微信、Stripe），统一暴露 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pay()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">query()</code> 接口。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志 / 埋点工厂：</strong>开发环境走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ConsoleLogger</code>，生产环境走上报到采集端的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoteLogger</code>；业务代码只调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">logger.info()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>图表库工厂：</strong>低代码平台按配置创建折线图 / 饼图 / 地图的 series 配置生成器，屏蔽不同图表库的参数差异。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-32">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端场景要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">表单 / 图表 / 弹窗的「类型 → 组件 / 配置」映射超过 3 个分支，且预计还会增加；不同环境（开发 / 测试 / 生产）需要切换实现；构造前需要统一做校验或默认值补全。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-4 py-2 border border-slate-200">只有一两个静态组件且不会增长；只是把 <code class="bg-slate-100 px-1 rounded text-xs font-mono">h(Comp)</code> 包一层。Vue 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">&lt;component :is&gt;</code> 本身已是轻量工厂，再包一层抽象类纯属冗余。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">常见误用</td><td class="px-4 py-2 border border-slate-200">工厂返回的对象里混入全局状态；工厂函数 async 化后忘记处理失败态；把业务规则（价格计算、权限判断）塞进工厂，导致「造对象」变成「做生意」。</td></tr>
            </tbody>
          </table>
        </div>
        <!-- 3.2 后端 Go -->
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">⚙️ 后端 · Go</h3>
        <ul class="space-y-2 text-slate-600 mb-3">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>存储 / 数据库工厂：</strong>配置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">storage.driver = "local" | "s3" | "oss"</code>，工厂返回统一的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Storage</code> 接口（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Put/Get/Delete</code>），业务层不感知 SDK 差异。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>消息队列 / 通知工厂：</strong>按渠道创建 EmailSender、SmsSender、PushSender；按环境创建 Kafka / RabbitMQ / 内存队列实现，便于本地开发零依赖启动。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志器工厂：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NewLogger(cfg)</code> 根据配置返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">slog</code> / Zap / 内存测试 logger，统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Info/Warn/Error</code> 接口。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>中间件 / 策略处理器：</strong>按事件类型 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event.Type</code> 从注册表取出 handler，本质上是工厂方法 + Map 注册表。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-32">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后端 · Go 场景要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">同一接口有多种后端实现，由配置 / 环境变量 / 租户决定；构造需要读配置、建连接、起后台 goroutine，希望集中管理生命周期；测试要替换成 fake 实现。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-4 py-2 border border-slate-200">Go 社区倾向「返回具体类型 + 少量接口」，不需要为每个实现造一个工厂 struct；只有一个实现时，直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">NewService(repo)</code> 即可，别硬套 Factory 接口。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">常见误用</td><td class="px-4 py-2 border border-slate-200">工厂返回接口，却在内部 type assert 回具体类型；忘记处理 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(T, error)</code> 的构造错误；在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">init()</code> 里静默 panic 而不是把错误返回给调用方。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把工厂想成 Go 的「<strong>构造函数 + 接口返回 + 注册表</strong>」三件套：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">func NewStorage(cfg Config) (Storage, error)</code> 是简单工厂；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">type StorageFactory func(cfg Config) (Storage, error)</code> 可以作为工厂方法注入依赖；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]StorageFactory</code> 是产品注册表。
            和 Java 的抽象工厂相比，Go 更常把「族」表达为一个接口里的多个构造函数字段或一个 Provider struct，而不是继承树。</p>
        </aside>
        <!-- 3.3 游戏 Godot + C# -->
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">🎮 游戏开发：Godot + C#</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          游戏里「按配置 / 关卡数据批量生成对象」极其常见：刷怪、掉落、技能弹道、UI 提示、场景道具。
          在 Godot C# 中，<strong>工厂通常不直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 节点</strong>（Node 生命周期由场景树管理），
          而是持有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code>，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate&lt;T&gt;()</code> 创建实例，再统一初始化属性、挂父节点。
          子弹、特效这类高频对象则常用「工厂 + 对象池」组合，避免频繁实例化与 GC。</p>
        <ul class="space-y-2 text-slate-600 mb-3">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>敌人 / 子弹工厂：</strong>数据表写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">enemyId</code>，工厂负责加载对应场景、设置血量 / 移速 / 掉落表、注入 AI 组件；关卡脚本只写「在波次 2 生成 5 只 Slime」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>道具 / 技能工厂：</strong>掉落表产出的是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ItemId</code>，工厂映射到场景、图标、效果策略，避免把资源路径硬编码在每个宝箱脚本里。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>关卡元素工厂：</strong>地图编辑器导出的 tile 数据 → 工厂按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">tileType</code> 生成可破坏物、机关、NPC，统一处理碰撞层。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-32">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot + C# 场景要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">同一抽象有多种预制体 / 数据变体（敌人类、道具类、子弹类）；生成逻辑需要统一挂父节点、设位置、初始化属性；策划要改数值时只改数据表不碰场景脚本。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-4 py-2 border border-slate-200">场景里只有一个固定节点，直接导出 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export] PackedScene</code> 拖进去即可；高频子弹若用工厂每次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Instantiate</code> 而不池化，反而制造 GC 卡顿。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">常见误用</td><td class="px-4 py-2 border border-slate-200">工厂自己做成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Autoload</code> 却持有大量场景节点引用导致泄漏；在子线程生成后直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddChild</code>；工厂缓存了已被 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code> 的节点。</td></tr>
            </tbody>
          </table>
        </div>
        <!-- 3.4 日常工程 -->
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">🛠️ 日常工程：业务代码里最常见的样子</h3>
        <ul class="space-y-2 text-slate-600 mb-3">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>文件解析器工厂：</strong>按扩展名返回 CSV / JSON / XML 解析器，统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parse(text): Row[]</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>通知发送工厂：</strong>按用户偏好返回短信 / 邮件 / 站内信发送器；同一接口便于统一重试与限流装饰器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>支付渠道工厂：</strong>前后端都需要，前端创建 SDK 适配器，后端创建渠道客户端，两边接口形状可以保持一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>文档导出工厂：</strong>同一份报表按格式参数导出 PDF / Excel / Markdown，避免每种导出各写一套入口。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-32">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">日常工程要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">多格式 / 多渠道 / 多供应商接入，且未来还会增加；每种实现的构造方式不同（SDK 初始化、证书加载、HTTP 客户端）；调用方只需要统一行为。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-4 py-2 border border-slate-200">只有一种格式且无扩展计划；用 if 两三条就能说清；把简单逻辑拆成接口 + 工厂 + 实现三个文件只会增加阅读跳转成本。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">常见误用</td><td class="px-4 py-2 border border-slate-200">工厂返回的对象带有共享可变状态（如复用同一个 HTTP Client 却修改其默认 header）；工厂吞掉构造异常返回 null；新增类型时只改 switch 不补注册表，导致两条路径行为不一致。</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">🧩 容易混淆的模式：和谁不一样</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心关注点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">和工厂方法的关键区别</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">简单工厂</td>
                <td class="px-4 py-2 border border-slate-200">一个类用条件分支创建不同产品</td>
                <td class="px-4 py-2 border border-slate-200">不是 GoF 模式；新增产品要改工厂 switch，违反开闭原则；没有子类多态。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">工厂方法</td>
                <td class="px-4 py-2 border border-slate-200">一个产品等级结构；子类 / 注册表决定实例化</td>
                <td class="px-4 py-2 border border-slate-200">本页主角；每种产品可配独立工厂，新增产品无需改旧工厂。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">抽象工厂</td>
                <td class="px-4 py-2 border border-slate-200">多个产品等级结构组成「产品族」</td>
                <td class="px-4 py-2 border border-slate-200">一个工厂一次创建 Button + Checkbox + Input 多个相关产品，保证风格一致；详见下一篇。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">Builder 建造者</td>
                <td class="px-4 py-2 border border-slate-200">分步组装一个复杂对象</td>
                <td class="px-4 py-2 border border-slate-200">Builder 关注「一个复杂对象怎么一步步搭出来」；工厂只关心「选哪个类、怎么给初值」，通常一步返回。对象有 10 个可选参数时优先 Builder 或命名参数。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">Prototype 原型</td>
                <td class="px-4 py-2 border border-slate-200">复制已有对象来创建新对象</td>
                <td class="px-4 py-2 border border-slate-200">Prototype 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">clone()</code> 复制现成实例，适合构造成本高或需要保留运行时配置的对象；工厂从类 / 蓝图创建。两者可组合：工厂内部缓存一个原型再 clone。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">依赖注入 / DI 容器</td>
                <td class="px-4 py-2 border border-slate-200">由外部提供对象依赖</td>
                <td class="px-4 py-2 border border-slate-200">DI 解决「依赖从哪来」，工厂解决「按条件造哪个实现」；DI 容器内部大量使用工厂/注册表实现。</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
      <!-- 4. 简单工厂 vs 工厂方法 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          简单工厂 vs 工厂方法：演进、开闭原则与取舍</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者不是「谁更高级」，而是依赖关系不同。简单工厂是<strong>一个具体类依赖所有具体产品</strong>；
          工厂方法是<strong>每个具体工厂只依赖一个具体产品</strong>，由客户端决定使用哪个工厂。
          当产品种类少且稳定时，简单工厂清晰直接；当产品经常增加、或不同环境需要替换整组创建逻辑时，再演进到工厂方法或注册表。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">简单工厂</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂方法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">选择产品的时机</td><td class="px-4 py-2 border border-slate-200">运行时传参数，工厂内部 switch</td><td class="px-4 py-2 border border-slate-200">编译期 / 装配期选定具体工厂，或运行时查注册表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">新增产品</td><td class="px-4 py-2 border border-slate-200">新增产品类 + <strong>修改工厂 switch</strong></td><td class="px-4 py-2 border border-slate-200">新增产品类 + 新增工厂类（旧工厂 0 修改）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">类数量</td><td class="px-4 py-2 border border-slate-200">少（1 个工厂）</td><td class="px-4 py-2 border border-slate-200">多（N 个产品约 N 个工厂）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">开闭原则</td><td class="px-4 py-2 border border-slate-200">不满足（对扩展开放、对修改也说「要改」）</td><td class="px-4 py-2 border border-slate-200">满足（只新增、不改旧）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">客户端复杂度</td><td class="px-4 py-2 border border-slate-200">低：只传一个字符串 / 枚举</td><td class="px-4 py-2 border border-slate-200">中：需要拿到具体工厂（可由配置 / 注册表再包一层）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">适合</td><td class="px-4 py-2 border border-slate-200">分支少、产品稳定、集中管理</td><td class="px-4 py-2 border border-slate-200">产品常扩展、创建逻辑因产品而异、可插拔扩展</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">开闭原则到底保护了什么</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          开闭原则（OCP）要求<strong>对扩展开放、对修改关闭</strong>。它保护的并不是「少敲几行代码」，而是<strong>已有测试和已上线路径的稳定性</strong>：
          每修改一次被大量复用的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch</code>，就有引入误删分支、漏写 default、参数顺序错位的风险。
          工厂方法把「选择逻辑」拆到独立的小类或注册条目里，新增产品只增加新文件，旧文件的 Git diff 为零、回归测试范围也最小。
          但要注意：<strong>开闭原则不是免费的</strong>——代价是类数量和间接层增加，团队要能理解「改哪、加哪」。</p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">什么时候直接从简单工厂升级</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600 text-sm"><strong>产品数量要涨：</strong>switch 超过 5 个分支或半年内新增两次以上，开始考虑注册表 / 工厂方法。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600 text-sm"><strong>每个产品的构造方式不同：</strong>有的需要 SDK 初始化、有的要读证书、有的带异步加载——把各自构造逻辑放进独立工厂更清晰。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600 text-sm"><strong>整组实现需要按环境切换：</strong>生产是真实现、测试是全套 Mock——这时抽象工厂或「工厂族」更合适，见下一篇。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600 text-sm"><strong>团队协作并行开发：</strong>各产品由不同人 / 不同模块负责，不希望所有人都改同一个工厂文件而发生冲突。</span>
          </li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：工厂方法会带来「类爆炸」</strong><br/>
            每多一个产品就多一个工厂类，如果产品之间只有构造参数不同、算法完全一样（例如只是连接串不同），
            没必要复制出多套工厂——改用<strong>参数化工厂</strong>（一个工厂接受配置对象）或<strong>注册表</strong>更务实。
            另外，不要为了「以后可能扩展」提前给单实现系统套三层抽象，YAGNI 同样重要。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先写简单工厂，等「第二个变化轴」出现再重构；重构时保留对外工厂入口不变（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">createProduct(type)</code> 签名不改），里面改查注册表。
            这样调用方零改动，测试也无需重写，是最平滑的演进方式。每个具体工厂保持无状态、可重复创建，便于测试与并发。</p>
        </aside>
      </section>
      <!-- 5. 动画演示一：生产流水线 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">🎬</span>
          动画演示一：生产流水线 —— 创建与使用分离</h2>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          点击任意产品类型，观察订单如何交给工厂、工厂如何决定实例化哪个具体类、产品如何从工厂「滑出」。
          整个过程中，客户端的「使用」环节只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Product</code> 接口，不出现具体类名。</p>
        <!-- 动态状态标签 -->
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2.5 py-1 rounded-full">🧾 产品: {{ currentMeta.icon }} {{ currentMeta.name }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full font-mono">step {{ pipeStep }} / 4</span>
          <span class="px-2.5 py-1 rounded-full" :class="pipeStep >= 3 ? 'bg-emerald-50 text-emerald-700' : pipeStep >= 2 ? 'bg-amber-50 text-amber-700' : 'bg-blue-50 text-blue-700'">{{ pipeStatus }}</span>
        </div>
        <!-- 控制按钮 -->
        <div class="flex flex-wrap items-center gap-2 mb-4">
          <button v-for="item in productTypes" :key="item.key" @click="selectProduct(item.key)" :disabled="pipeRunning && selectedProduct !== item.key" :class="[selectedProduct === item.key ? 'bg-cyan-500 text-white border-cyan-500 shadow-sm' : 'bg-white text-slate-600 border-slate-300 hover:border-cyan-400 hover:text-cyan-600',
                     'px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95 active:shadow-inner disabled:opacity-50 disabled:cursor-not-allowed']">
            {{ item.icon }} {{ item.name }}</button>
          <button @click="runPipeline" :disabled="pipeRunning" class="px-3 py-1.5 bg-emerald-500 text-white rounded-lg text-xs font-medium hover:bg-emerald-600 active:scale-95 transition-all duration-150 disabled:opacity-40 disabled:cursor-not-allowed">
            ▶ 开始生产</button>
          <button @click="resetPipeline" class="px-3 py-1.5 bg-white border border-slate-300 text-slate-500 rounded-lg text-xs font-medium hover:bg-slate-50 active:scale-95 transition-all duration-150">
            ↺ 重置</button>
        </div>
        <!-- 流水线舞台 -->
        <div class="rounded-xl border border-slate-200 bg-linear-to-r from-slate-50 via-cyan-50/40 to-blue-50 p-4 md:p-6 mb-3">
          <div class="flex flex-col md:flex-row items-stretch md:items-center gap-3">
            <!-- 订单节点 -->
            <div class="flex-1 rounded-xl border-2 p-4 transition-all duration-500" :class="pipeStep >= 1 ? 'border-cyan-400 bg-white shadow-lg scale-[1.02]' : 'border-slate-200 bg-white/60 opacity-50'">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-semibold text-slate-500">① 客户端 · 订单</span>
                <span class="text-[10px] px-2 py-0.5 rounded-full transition-all duration-500" :class="pipeStep >= 1 ? 'bg-cyan-100 text-cyan-700' : 'bg-slate-100 text-slate-400'">
                  {{ pipeStep >= 1 ? '已创建' : '待命中' }}</span>
              </div>
              <div class="text-3xl mb-1 transition-all duration-500" :class="pipeStep >= 1 ? 'scale-110' : 'scale-100'">{{ currentMeta.icon }}</div>
              <p class="text-sm font-medium text-slate-700">{{ currentMeta.order }}</p>
              <p class="text-[11px] text-slate-400 mt-1 font-mono">createProduct('{{ selectedProduct }}')</p>
              <p class="text-[11px] mt-2 transition-all duration-500" :class="pipeStep >= 1 ? 'text-cyan-600' : 'text-slate-400'">
                客户端不知道具体类，只传一个类型标识</p>
            </div>
            <!-- 箭头 1 -->
            <div class="flex justify-center md:w-10 text-2xl transition-all duration-500" :class="pipeStep >= 1 ? 'text-cyan-500 translate-x-1' : 'text-slate-300'">→</div>
            <!-- 工厂节点 -->
            <div class="flex-1 rounded-xl border-2 p-4 transition-all duration-500 relative overflow-hidden" :class="pipeStep === 2 ? 'border-amber-400 bg-amber-50 ring-4 ring-amber-200 shadow-xl scale-[1.03]' : pipeStep >= 3 ? 'border-emerald-400 bg-emerald-50/70' : 'border-slate-200 bg-white/60 opacity-50'">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-semibold text-slate-500">② 工厂 · 加工</span>
                <span class="text-[10px] px-2 py-0.5 rounded-full transition-all duration-500" :class="pipeStep === 2 ? 'bg-amber-200 text-amber-800' : pipeStep >= 3 ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-400'">
                  {{ pipeStep === 2 ? '加工中…' : pipeStep >= 3 ? '已完成' : '待命' }}</span>
              </div>
              <div class="text-3xl mb-1 transition-all duration-500" :class="pipeStep === 2 ? 'animate-pulse' : ''">🏭</div>
              <p class="text-sm font-medium text-slate-700">{{ currentMeta.className }}.create()</p>
              <p class="text-[11px] text-slate-500 mt-1 font-mono">return {{ currentMeta.ctor }}</p>
              <div class="mt-3 h-1.5 rounded-full bg-slate-200 overflow-hidden">
                <div class="h-full bg-amber-400 transition-all duration-700 ease-out" :style="{ width: pipeStep === 2 ? '100%' : (pipeStep >= 3 ? '100%' : '0%') }"></div>
              </div>
              <p class="text-[11px] mt-2 transition-all duration-500" :class="pipeStep === 2 ? 'text-amber-700' : 'text-slate-400'">
                工厂根据类型决定实例化哪个具体产品类</p>
            </div>
            <!-- 箭头 2 -->
            <div class="flex justify-center md:w-10 text-2xl transition-all duration-500" :class="pipeStep >= 3 ? 'text-emerald-500 translate-x-1' : 'text-slate-300'">→</div>
            <!-- 产品节点 -->
            <div class="flex-1 rounded-xl border-2 p-4 transition-all duration-500" :class="pipeStep >= 3 ? 'border-emerald-400 bg-white shadow-lg translate-x-0 opacity-100 scale-100' : 'border-dashed border-slate-200 bg-white/30 -translate-x-8 opacity-30 scale-90'">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-semibold text-slate-500">③ 产品 · 出厂</span>
                <span class="text-[10px] px-2 py-0.5 rounded-full transition-all duration-500" :class="pipeStep >= 3 ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-400'">
                  {{ pipeStep >= 3 ? '已出厂' : '未生产' }}</span>
              </div>
              <div class="text-3xl mb-1 transition-all duration-500" :class="pipeStep >= 3 ? 'scale-110' : 'scale-75'">{{ currentMeta.icon }}</div>
              <p class="text-sm font-medium text-slate-700">{{ currentMeta.name }} 实例</p>
              <p class="text-[11px] text-slate-500 mt-1 font-mono">{{ currentMeta.ctor }}</p>
              <p class="text-[11px] mt-2 transition-all duration-500" :class="pipeStep >= 3 ? 'text-emerald-600' : 'text-slate-400'">
                {{ pipeStep >= 3 ? 'new 完成，以 Product 类型交付' : '等待工厂加工…' }}</p>
            </div>
          </div>
          <!-- 使用环节 -->
          <div class="mt-4 rounded-xl border-2 border-dashed p-3 transition-all duration-500" :class="pipeStep >= 4 ? 'border-cyan-400 bg-cyan-50' : 'border-slate-200 bg-white/40 opacity-50'">
            <div class="flex items-center gap-3">
              <span class="text-xl">🧑‍💻</span>
              <div class="flex-1">
                <p class="text-xs font-semibold text-slate-600">④ 客户端使用（只依赖 Product 接口）</p>
                <p class="text-xs font-mono mt-1 transition-all duration-500" :class="pipeStep >= 4 ? 'text-cyan-700' : 'text-slate-400'">
                  {{ pipeStep >= 4 ? currentMeta.use : 'product.use()  // 等待产品出厂' }}</p>
              </div>
              <span class="text-[10px] px-2 py-0.5 rounded-full transition-all duration-500" :class="pipeStep >= 4 ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-400'">
                {{ pipeStep >= 4 ? '✅ 解耦成功' : '未开始' }}</span>
            </div>
          </div>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>动画里的「订单 → 工厂 → 产品」三步，对应代码里的三个概念：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">type</code> 参数、<code class="bg-blue-100 px-1 rounded text-xs font-mono">createProduct(type)</code> 方法、<code class="bg-blue-100 px-1 rounded text-xs font-mono">Product</code> 返回值。
            注意产品节点虽然「滑出」了，但客户端拿到的变量类型是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Product</code> 而不是具体类——这就是「创建与使用分离」在类型系统里的体现。</p>
        </aside>
      </section>
      <!-- 6. 动画演示二：扩展对比 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">🎬</span>
          动画演示二：扩展对比 —— 新增「船 Boat」时改了多少旧代码</h2>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          同一个需求：工厂原来只造汽车和自行车，现在要新增「船」。切换两种实现，逐步观察：
          <strong>简单工厂需要回头改旧的 switch 分支（红色警告）</strong>，
          <strong>工厂方法只需新增文件、旧代码零修改（绿色通过）</strong>。</p>
        <!-- 状态标签 -->
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="px-2.5 py-1 rounded-full font-mono" :class="extMode === 'simple' ? 'bg-amber-100 text-amber-800' : 'bg-emerald-100 text-emerald-700'">
            {{ extMode === 'simple' ? '简单工厂 SimpleFactory' : '工厂方法 Factory Method' }}</span>
          <span class="bg-slate-100 px-2.5 py-1 rounded-full">步骤 {{ extStep }} / 3</span>
          <span class="px-2.5 py-1 rounded-full transition-all duration-300" :class="extMetrics.modifiedFiles > 0 ? 'bg-red-50 text-red-700' : extStep >= 3 ? 'bg-emerald-50 text-emerald-700' : 'bg-blue-50 text-blue-700'">
            {{ extStatusText }}</span>
        </div>
        <!-- 控制按钮 -->
        <div class="flex flex-wrap items-center gap-2 mb-4">
          <button @click="extSwitchMode('simple')" :class="[extMode === 'simple' ? 'bg-amber-500 text-white border-amber-500' : 'bg-white text-slate-600 border-slate-300 hover:border-amber-400', 'px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95']">
            简单工厂</button>
          <button @click="extSwitchMode('method')" :class="[extMode === 'method' ? 'bg-emerald-500 text-white border-emerald-500' : 'bg-white text-slate-600 border-slate-300 hover:border-emerald-400', 'px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95']">
            工厂方法</button>
          <span class="w-px h-5 bg-slate-200 mx-1"></span>
          <button @click="extNext" :disabled="extStep >= 3" class="px-3 py-1.5 bg-cyan-500 text-white rounded-lg text-xs font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150 disabled:opacity-40 disabled:cursor-not-allowed">
            下一步 →</button>
          <button @click="extPlay" :disabled="extPlaying" class="px-3 py-1.5 bg-indigo-500 text-white rounded-lg text-xs font-medium hover:bg-indigo-600 active:scale-95 transition-all duration-150 disabled:opacity-40 disabled:cursor-not-allowed">
            {{ extPlaying ? '播放中…' : '▶ 自动播放' }}</button>
          <button @click="extReset" class="px-3 py-1.5 bg-white border border-slate-300 text-slate-500 rounded-lg text-xs font-medium hover:bg-slate-50 active:scale-95 transition-all duration-150">
            ↺ 重置</button>
        </div>
        <!-- 步骤进度条 -->
        <div class="grid grid-cols-3 gap-2 mb-4">
          <div v-for="n in 3" :key="n" class="rounded-lg p-2.5 border transition-all duration-500" :class="extStep >= n
              ? (extMode === 'simple' && n >= 2 ? (extStep === n ? 'bg-red-50 border-red-300 ring-2 ring-red-100' : 'bg-red-50/60 border-red-200') : (extStep === n ? 'bg-emerald-50 border-emerald-300 ring-2 ring-emerald-100' : 'bg-emerald-50/60 border-emerald-200'))
              : 'bg-slate-50 border-slate-200 opacity-60'">
            <p class="text-[11px] leading-relaxed transition-all duration-500" :class="extStep >= n ? (extMode === 'simple' && n >= 2 ? 'text-red-700 font-medium' : 'text-emerald-700 font-medium') : 'text-slate-400'">
              {{ currentSteps[n - 1] }}</p>
          </div>
        </div>
        <!-- 指标卡片 -->
        <div class="grid grid-cols-3 gap-3 mb-4">
          <div class="rounded-xl border p-3 text-center transition-all duration-500" :class="extMetrics.modifiedFiles > 0 ? 'border-red-300 bg-red-50' : 'border-slate-200 bg-slate-50'">
            <p class="text-[10px] text-slate-500 mb-1">需要修改的旧文件</p>
            <p class="text-2xl font-bold transition-all duration-500" :class="extMetrics.modifiedFiles > 0 ? 'text-red-600' : 'text-slate-400'">{{ extMetrics.modifiedFiles }}</p>
            <p class="text-[10px] text-slate-400 mt-1">SimpleFactory.ts</p>
          </div>
          <div class="rounded-xl border border-slate-200 bg-slate-50 p-3 text-center">
            <p class="text-[10px] text-slate-500 mb-1">新增文件</p>
            <p class="text-2xl font-bold text-cyan-600 transition-all duration-500">{{ extMetrics.newFiles }}</p>
            <p class="text-[10px] text-slate-400 mt-1">{{ extMode === 'simple' ? 'Boat.ts' : 'Boat.ts + BoatFactory.ts' }}</p>
          </div>
          <div class="rounded-xl border p-3 text-center transition-all duration-500" :class="extMetrics.passed ? 'border-emerald-300 bg-emerald-50' : extStep >= 3 ? 'border-red-300 bg-red-50' : 'border-slate-200 bg-slate-50'">
            <p class="text-[10px] text-slate-500 mb-1">开闭原则</p>
            <p class="text-lg font-bold transition-all duration-500" :class="extMetrics.passed ? 'text-emerald-600' : extStep >= 3 ? 'text-red-600' : 'text-slate-400'">
              {{ extStep < 3 ? '—' : extMetrics.passed ? '✅ 通过' : '❌ 违反' }}</p>
            <p class="text-[10px] text-slate-400 mt-1">{{ extStep < 3 ? '等待步骤完成' : extMetrics.passed ? '只扩展，不修改' : '修改了旧代码' }}</p>
          </div>
        </div>
        <!-- 代码 diff 面板 -->
        <div class="rounded-xl border border-slate-200 bg-slate-950 overflow-hidden mb-3">
          <div class="flex items-center justify-between px-4 py-2 border-b border-slate-800">
            <span class="text-xs text-slate-400 font-mono">{{ extMode === 'simple' ? 'diff · SimpleFactory 方案' : 'diff · Factory Method 方案' }}</span>
            <span class="text-[10px] px-2 py-0.5 rounded-full" :class="extMode === 'simple' ? 'bg-red-500/20 text-red-300' : 'bg-emerald-500/20 text-emerald-300'">
              {{ extMode === 'simple' ? '修改已有分支' : '纯新增文件' }}</span>
          </div>
          <div class="p-3 overflow-x-auto">
            <div v-for="(line, i) in currentDiff" :key="extMode + '-' + i" :class="[extDiffClass(line), 'px-3 py-1 rounded font-mono text-xs whitespace-pre transition-all duration-500']">
              {{ line.text }}</div>
          </div>
        </div>
        <div class="rounded-xl p-3 border-l-4 transition-all duration-500" :class="extStep >= 3
            ? (extMode === 'simple' ? 'bg-red-50 border-red-400' : 'bg-emerald-50 border-emerald-400')
            : 'bg-slate-50 border-slate-200'">
          <p class="text-sm transition-all duration-500" :class="extStep >= 3 ? (extMode === 'simple' ? 'text-red-800' : 'text-emerald-800') : 'text-slate-500'">
            <strong>{{ extStep >= 3 ? (extMode === 'simple' ? '⚠️ 结论：' : '✅ 结论：') : '💡 当前观察：' }}</strong>
            {{ extConclusion }}</p>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-xl p-4 mt-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把「新增文件」当成唯一指标</strong><br/>
            工厂方法确实不修改旧代码，但它不是零成本：每新增一个产品就多一个工厂类，阅读链路变成「客户端 → 抽象工厂 → 具体工厂 → 具体产品」。
            如果产品间差异很小（只是几个配置项不同），用简单工厂 + 数据表或注册表会更轻。
            开闭原则要的是「变化不扩散」，不是「类数量越多越好」。</p>
        </aside>
      </section>
      <!-- 7. 实现代码 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实现代码：四个由浅入深的完整示例</h2>
        <h3 class="text-md font-semibold text-slate-700 mb-2">示例一：简单工厂 —— 日志器（TypeScript）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          最适合上手的例子：按运行环境创建控制台 / 文件 / 远程日志器。注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">never</code> 穷尽检查——
          新增类型时编译器会提醒你补分支，这是简单工厂里减少漏改的实用技巧。</p>
        <div class="mb-3">
          <Code language="ts" :code="loggerSimpleFactoryCode" title="logger-factory.ts" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed text-sm">
          运行输出如下。业务代码只认识 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Logger</code> 接口，换环境只需改工厂参数：</p>
        <div class="mb-4">
          <Code language="bash" :code="loggerSimpleFactoryOutput" title="📟 Output" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">示例二：工厂方法 —— 支付渠道（TypeScript）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          结算流程只接收一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentFactory</code>，不关心背后是支付宝还是微信。
          每个渠道的 SDK 初始化、签名、回调校验都关在各自的渠道类与工厂里；要加新渠道只需新增两个类，旧代码不动。</p>
        <div class="mb-3">
          <Code language="ts" :code="paymentFactoryMethodCode" title="payment-factory.ts" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed text-sm">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="paymentFactoryMethodOutput" title="📟 Output" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">示例三：产品注册表 —— UI 控件工厂（TypeScript）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          当产品种类多、需要插件式扩展时，把「switch」换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 注册表：
          每个产品模块在启动时注册自己的创建函数，渲染器只 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">registry.create(type)</code>。
          这同时解决了「多人平行开发改同一个工厂文件」的冲突问题。</p>
        <div class="mb-3">
          <Code language="ts" :code="widgetRegistryCode" title="widget-factory.ts" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed text-sm">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="widgetRegistryOutput" title="📟 Output" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mt-6 mb-2">示例四：游戏敌人 / 子弹工厂（Godot 4 + C#）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          在 Godot C# 里，工厂持有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code>，按枚举或数据表实例化敌人节点、设置属性、挂到父节点。
          子弹这种高频对象建议再加对象池；下面的工厂是「纯 C# + Godot 节点」的薄封装，初始化统一放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code>。</p>
        <div class="mb-3">
          <Code language="csharp" :code="godotEnemyFactoryCode" title="EnemyFactory.cs（Godot 4 .NET）" />
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            示例一翻成 Go 就是：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">func NewLogger(env string) (Logger, error) { switch env { case "prod": return newRemoteLogger(), ... } }</code>；
            示例三的注册表就是 Go 后端常见的
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">var handlers = map[string]func(Event) error&#123;&#125;</code>，
            在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">init()</code> 或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Register()</code> 里填充。
            差别在于 Go 习惯把错误作为第二个返回值：构造失败要显式返回 <code class="bg-teal-100 px-1 rounded text-xs font-mono">(nil, err)</code>，而不是抛异常。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 工厂的三个坑</strong><br/>
            1. <strong>别用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Enemy()</code></strong> 创建节点——必须走 <code class="bg-amber-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate&lt;T&gt;()</code>，否则没有场景树生命周期与序列化属性。<br/>
            2. <strong>AddChild 必须在主线程</strong>：如果在工作线程生成数据，回到主线程再实例化节点（可用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code>）。<br/>
            3. <strong>子弹要池化</strong>：高频 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Instantiate</code> + <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code> 会制造 GC 抖动；工厂内部维护空闲队列，用完 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Reset()</code> 复用，而不是直接销毁。</p>
        </aside>
      </section>
      <!-- 8. 产品注册表与工程化 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          产品注册表与工程化：让工厂真正可扩展、可测试</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          简单工厂最大的痛点是 switch 会不断变长；工厂方法虽然符合开闭原则，但客户端仍要自己决定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new AlipayFactory()</code> 还是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new WechatPayFactory()</code>。
          工程上常用<strong>产品注册表（Registry）</strong>把两者优点合起来：调用方仍只传类型字符串，内部用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 查找创建函数，新增产品只需注册一行。</p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面示例三已经展示了注册表的最小形态。工程化落地时有两条经验：
          <strong>一是「自注册」</strong>——每个插件模块在末尾调用一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">register(kind, creator)</code>，
          宿主依次 import 插件模块即可，无需维护中心列表；
          <strong>二是「配置驱动」</strong>——把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">type → creator</code> 的映射集中到一个工厂装配文件里，
          根据环境变量 / 配置文件决定注册哪些实现，业务代码只调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">registry.create(type)</code>。
          注意重复注册要显式抛错，避免热更新或模块重复加载时静默覆盖。</p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">工厂与依赖注入、测试的关系</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工程问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">测试想替换实现</td><td class="px-4 py-2 border border-slate-200">构造函数接收工厂接口或创建函数，而不是在函数内部直接调静态工厂；测试传 Mock 创建器。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">多次创建同类型对象</td><td class="px-4 py-2 border border-slate-200">默认每次返回新实例；只有无状态、不可变对象（如只读配置）才可缓存。不要缓存带连接 / 订阅 / 节点引用的对象。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">产品需要参数</td><td class="px-4 py-2 border border-slate-200">把参数放进配置对象传给 <code class="bg-slate-100 px-1 rounded text-xs font-mono">create(type, options)</code>，并在工厂里补默认值与校验；别让调用方直接拼构造参数。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">错误处理</td><td class="px-4 py-2 border border-slate-200">未知类型明确抛错 / 返回 error，并列出已注册类型，方便排查拼写错误；不要静默 fallback 到某个默认产品除非产品需求明确要求。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">生命周期</td><td class="px-4 py-2 border border-slate-200">需要释放资源的实现（连接、文件句柄、场景节点）提供 <code class="bg-slate-100 px-1 rounded text-xs font-mono">dispose()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Close()</code>，由调用方统一关闭；工厂不要偷偷长期持有。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给工厂起清晰的业务名（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">PaymentChannelFactory</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">WidgetFactory</code>），返回值一律声明为抽象产品接口；
            工厂内部不要写业务规则、不要发网络请求、不要打印日志；为未知类型和重复注册写测试。
            一句话检验：<strong>把工厂删掉换成直接 new，调用方会多出几处需要改的地方？</strong>如果答案是「很多处」，这个工厂就是值得的。</p>
        </aside>
      </section>
      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与反模式</h2>
        <div class="mb-4">
          <Code language="ts" :code="factoryPitfallsCode" title="factory-pitfalls.ts（反例）" />
        </div>
        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>工厂里塞业务逻辑</strong>：工厂负责「怎么造」，不负责「造出来之后怎么算价格、怎么发通知」。把业务逻辑放工厂会导致复用困难，也让单元测试不得不构造完整依赖。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>返回具体类型再让调用方强转</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">create()</code> 返回具体类，调用方再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">as</code> 回接口，等于白拆。返回值类型声明为抽象产品，才能把实现关在里面。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>switch 漏了 default / 新类型静默返回 null</strong>：未知类型应该快速失败（抛错或返回明确错误），而不是返回空对象让问题延迟到业务深处崩溃。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>工厂缓存并复用有状态对象</strong>：把带连接、上下文、监听器的对象缓存起来当单例，会导致并发串数据、资源泄漏；这属于单例模式的职责，不是工厂的。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>为每个产品复制整套工厂，但构造逻辑完全相同</strong>：如果只是配置值不同，用参数化工厂 / 配置表更清晰，避免类爆炸。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>工厂方法里做异步初始化却返回同步对象</strong>：读配置、连数据库、加载场景等异步操作要明确返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Promise</code>，或拆成「create + init」两阶段，否则调用方拿到的是半成品。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>绕过工厂直接 new</strong>：项目里已经定了工厂，但某个页面为了省事又直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new AlipayChannel()</code>，导致 mock 注入、埋点、限流全部失效。用 lint 规则或代码审查守住入口。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把简单工厂和工厂方法混在一起讲不清</strong>：客户端既传 type，又自己 new 工厂，还额外维护注册表——一个项目里应统一一种创建入口，避免多处真相。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两个隐蔽坑</strong><br/>
            1. <strong>构造参数顺序依赖</strong>：简单工厂把参数写死在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new FileLogger("./logs/app.log")</code>，以后要支持按租户分目录就得改工厂签名；提前用配置对象收口参数。<br/>
            2. <strong>注册表被重复注册覆盖</strong>：热更新 / 模块重复加载时，后注册的悄悄覆盖先注册的；<code class="bg-amber-100 px-1 rounded text-xs font-mono">register</code> 遇到同名键应抛错或明确覆盖策略，别静默吞掉。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Vue 3 中把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">v-if / v-else-if</code> 写成长链渲染不同表单控件，就是「散落在模板里的简单工厂」；
            把它收敛成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;component :is="fieldMap[field.type]" /&gt;</code> 或注册表，和本页讲的演进路线完全一致。
            区别只是前端工厂返回「组件 / 渲染函数」，后端工厂返回「类实例」。</p>
        </aside>
      </section>
      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结</h2>
        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查：工厂模式" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>本质：</strong>创建与使用分离。客户端依赖抽象产品，工厂封装「实例化哪个具体类」以及构造细节。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>简单工厂：</strong>一个工厂 + switch，简单但新增产品要改旧代码；适合产品少而稳定，可配合 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">never</code> 穷尽检查。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工厂方法：</strong>每个产品一个工厂（或注册表条目），子类决定实例化，新增产品只加文件不改旧代码，符合开闭原则，代价是类变多。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>注册表：</strong>简单工厂的调用体验 + 工厂方法的扩展性，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 把 switch 变数据，适合插件化和多人并行开发。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要混淆：</strong>Builder 管「一个复杂对象分步组装」，Prototype 管「复制现成对象」，抽象工厂管「一次造一整族相关产品」（下一篇）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>游戏场景：</strong>Godot + C# 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate&lt;T&gt;()</code> 做工厂，统一初始化与挂树；高频子弹叠加对象池。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇进入<strong>抽象工厂模式</strong>：当产品不止一个等级结构，而且它们必须<strong>成套搭配</strong>（暗色按钮 + 暗色输入框 + 暗色对话框）时，
          工厂方法就不够用了。带着本页的「产品」「工厂」两个角色去读，会轻松很多。</p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先用最简单的写法解决问题，把「创建」集中在少数入口；
            当变化真正出现时，按「简单工厂 → 注册表 → 工厂方法」的路径平滑演进。
            每次重构都保持对外调用签名不变，并用测试锁住旧行为——模式只是手段，<strong>让变化可控</strong>才是目的。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            工厂模式像餐厅后厨：顾客（客户端）看菜单（产品接口）点单（传类型），不需要认识后厨的每个厨师（具体产品）。
            简单工厂像一位全能厨师按单切换菜谱；工厂方法像每位厨师只负责一道招牌菜，新菜来了就新增岗位，不必打扰老厨师；
            注册表像传菜系统的菜品编码表，新菜上线只需在系统里登记一个编码。</p>
        </aside>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'Singleton'" text="← 上一节：单例模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'AbstractFactory'" text="下一节：抽象工厂模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '简单工厂 vs 工厂方法' },
  { id: 'sec-5', name: '🎬 动画一：生产流水线' },
  { id: 'sec-6', name: '🎬 动画二：扩展对比' },
  { id: 'sec-7', name: '实现代码' },
  { id: 'sec-8', name: '产品注册表与工程化' },
  { id: 'sec-9', name: '常见错误' },
  { id: 'sec-10', name: '小结' },
]

// ===== 动画一：生产流水线 =====
type ProductKey = 'car' | 'bike' | 'truck'

interface ProductMeta {
  icon: string
  name: string
  order: string
  ctor: string
  className: string
  use: string
}

const productTypes: Array<{ key: ProductKey; icon: string; name: string }> = [
  { key: 'car', icon: '🚗', name: '汽车' },
  { key: 'bike', icon: '🚲', name: '自行车' },
  { key: 'truck', icon: '🚚', name: '卡车' },
]

const productMeta: Record<ProductKey, ProductMeta> = {
  car: {
    icon: '🚗',
    name: '汽车',
    order: '订单：我要一辆家用汽车',
    ctor: 'new Car()',
    className: 'CarFactory',
    use: 'car.drive() → 发动机启动，时速 60km',
  },
  bike: {
    icon: '🚲',
    name: '自行车',
    order: '订单：我要一辆通勤自行车',
    ctor: 'new Bike()',
    className: 'BikeFactory',
    use: 'bike.ride() → 脚踏驱动，零油耗',
  },
  truck: {
    icon: '🚚',
    name: '卡车',
    order: '订单：我要一辆载货卡车',
    ctor: 'new Truck()',
    className: 'TruckFactory',
    use: 'truck.load() → 装载 8 吨货物',
  },
}

const selectedProduct = ref<ProductKey>('car')
const currentMeta = computed(() => productMeta[selectedProduct.value])
const pipeStep = ref(0)
const pipeRunning = ref(false)
let pipeTimers: number[] = []

const pipeStatus = computed(() => {
  const name = currentMeta.value.name
  switch (pipeStep.value) {
    case 1:
      return '① 订单已创建：客户端只描述需求，不出现 new 关键字'
    case 2:
      return '② 工厂加工中：根据类型决定实例化 ' + name + ' 类'
    case 3:
      return '③ ' + name + ' 实例出厂：创建完成，以 Product 接口返回'
    case 4:
      return '④ 客户端使用：只调用接口方法，与具体类解耦'
    default:
      return '待命：点击产品类型或「开始生产」'
  }
})

function clearPipeTimers() {
  pipeTimers.forEach(t => clearTimeout(t))
  pipeTimers = []
}

function runPipeline() {
  clearPipeTimers()
  pipeRunning.value = true
  pipeStep.value = 0
  pipeTimers.push(window.setTimeout(() => { pipeStep.value = 1 }, 120))
  pipeTimers.push(window.setTimeout(() => { pipeStep.value = 2 }, 1000))
  pipeTimers.push(window.setTimeout(() => { pipeStep.value = 3 }, 2200))
  pipeTimers.push(window.setTimeout(() => { pipeStep.value = 4 }, 3000))
  pipeTimers.push(window.setTimeout(() => { pipeRunning.value = false }, 3150))
}

function selectProduct(key: ProductKey) {
  selectedProduct.value = key
  runPipeline()
}

function resetPipeline() {
  clearPipeTimers()
  pipeRunning.value = false
  pipeStep.value = 0
}

// ===== 动画二：扩展对比 =====
type ExtMode = 'simple' | 'method'

interface DiffLine {
  text: string
  group: 'plain' | 'newfile' | 'modified' | 'untouched'
}

const extMode = ref<ExtMode>('simple')
const extStep = ref(0)
const extPlaying = ref(false)
let extTimer: number | null = null

const simpleSteps = [
  '① 新增文件 Boat.ts：产品类本身很容易加',
  '② 必须打开旧的 SimpleFactory.ts，在 switch 里插入 case 分支',
  '⚠️ 修改了已上线的旧代码：违反开闭原则，回归风险 +1',
]

const methodSteps = [
  '① 新增文件 Boat.ts：产品类本身不变',
  '② 新增文件 BoatFactory.ts：把创建逻辑放进新的工厂类',
  '✅ 旧文件 0 行改动：扩展而非修改，符合开闭原则',
]

const currentSteps = computed(() => (extMode.value === 'simple' ? simpleSteps : methodSteps))

const simpleDiff: DiffLine[] = [
  { text: '// 文件 1：Boat.ts（新增）', group: 'newfile' },
  { text: "class Boat implements Product {", group: 'newfile' },
  { text: "  drive(): string { return '船在水上航行' }", group: 'newfile' },
  { text: '}', group: 'newfile' },
  { text: '', group: 'plain' },
  { text: '// 文件 2：SimpleFactory.ts（已有文件，必须修改 ⚠️）', group: 'modified' },
  { text: 'class SimpleFactory {', group: 'untouched' },
  { text: '  create(type: string): Product {', group: 'untouched' },
  { text: '    switch (type) {', group: 'modified' },
  { text: "      case 'car': return new Car()", group: 'untouched' },
  { text: "      case 'bike': return new Bike()", group: 'untouched' },
  { text: "+     case 'boat': return new Boat()  // ← 只能插进这里", group: 'modified' },
  { text: "      default: throw new Error('未知产品类型')", group: 'untouched' },
  { text: '    }', group: 'untouched' },
  { text: '  }', group: 'untouched' },
  { text: '}', group: 'untouched' },
]

const methodDiff: DiffLine[] = [
  { text: '// 文件 1：Boat.ts（新增）', group: 'newfile' },
  { text: "class Boat implements Product {", group: 'newfile' },
  { text: "  drive(): string { return '船在水上航行' }", group: 'newfile' },
  { text: '}', group: 'newfile' },
  { text: '', group: 'plain' },
  { text: '// 文件 2：BoatFactory.ts（新增）', group: 'newfile' },
  { text: 'class BoatFactory implements ProductFactory {', group: 'newfile' },
  { text: '  create(): Product {', group: 'newfile' },
  { text: '    return new Boat()', group: 'newfile' },
  { text: '  }', group: 'newfile' },
  { text: '}', group: 'newfile' },
  { text: '', group: 'plain' },
  { text: '// 已有文件：CarFactory.ts / BikeFactory.ts / checkout()', group: 'untouched' },
  { text: '// 修改行数：0  ✅ 无需打开任何旧文件', group: 'untouched' },
]

const currentDiff = computed(() => (extMode.value === 'simple' ? simpleDiff : methodDiff))

function extDiffClass(line: DiffLine) {
  const step = extStep.value
  const mode = extMode.value
  if (line.group === 'newfile') {
    if (step >= 1) {
      if (mode === 'method') return 'bg-emerald-500/15 text-emerald-300 border-l-4 border-emerald-400'
      return 'bg-cyan-500/10 text-cyan-200 border-l-4 border-cyan-500/60'
    }
    return 'text-slate-500'
  }
  if (line.group === 'modified') {
    if (step >= 2) {
      if (mode === 'simple') return 'bg-red-500/25 text-red-200 border-l-4 border-red-400 font-semibold'
      return 'bg-emerald-500/15 text-emerald-300 border-l-4 border-emerald-400'
    }
    return 'text-slate-300'
  }
  if (line.group === 'untouched') {
    if (step >= 3 && mode === 'method') return 'text-emerald-300/80'
    if (step >= 3 && mode === 'simple') return 'text-slate-500 line-through decoration-red-500/60'
    return 'text-slate-300'
  }
  return 'text-slate-500'
}

const extMetrics = computed(() => {
  const step = extStep.value
  if (extMode.value === 'simple') {
    const modifiedFiles = step >= 2 ? 1 : 0
    const newFiles = step >= 1 ? 1 : 0
    return {
      modifiedFiles,
      newFiles,
      passed: false,
      reachedEnd: step >= 3,
    }
  }
  const newFiles = step >= 2 ? 2 : step >= 1 ? 1 : 0
  return {
    modifiedFiles: 0,
    newFiles,
    passed: step >= 3,
    reachedEnd: step >= 3,
  }
})

const extStatusText = computed(() => {
  if (extStep.value < 3) {
    return extMode.value === 'simple' ? '简单工厂：准备修改旧分支' : '工厂方法：准备新增类'
  }
  return extMetrics.value.passed ? '✅ 旧代码零修改，通过' : '❌ 修改了旧文件，违反开闭原则'
})

const extConclusion = computed(() => {
  if (extStep.value < 3) {
    if (extStep.value === 0) return '点击「下一步」暂停观察每一步；或点「自动播放」连续演示。'
    if (extStep.value === 1) return 'Boat 产品类本身两种方案都要新增，真正拉开差距的是第 2 步「创建逻辑放哪里」。'
    if (extMode.value === 'simple') return '看红框：必须回到已经稳定的 SimpleFactory.ts 里插入 case 分支。'
    return '新增 BoatFactory 后，旧的 CarFactory / BikeFactory / 结算流程完全不需要打开。'
  }
  if (extMode.value === 'simple') {
    return '新增产品需要修改旧工厂类，违反开闭原则；合并分支冲突和回归风险都集中在同一个 switch 上。'
  }
  return '新增产品只增加 Boat.ts 与 BoatFactory.ts 两个文件，旧代码零修改；符合开闭原则，代价是类数量增加。'
})

function clearExtTimer() {
  if (extTimer !== null) {
    clearInterval(extTimer)
    extTimer = null
  }
}

function extReset() {
  clearExtTimer()
  extPlaying.value = false
  extStep.value = 0
}

function extNext() {
  if (extStep.value < 3) extStep.value += 1
}

function extSwitchMode(mode: ExtMode) {
  extMode.value = mode
  extReset()
}

function extPlay() {
  clearExtTimer()
  extPlaying.value = true
  extStep.value = 0
  let count = 0
  extTimer = window.setInterval(() => {
    count += 1
    extStep.value = count
    if (count >= 3) {
      clearExtTimer()
      extPlaying.value = false
    }
  }, 900)
}

onUnmounted(() => {
  clearPipeTimers()
  clearExtTimer()
})

// ===== 文本示意图 =====
const structureDiagram = `                ┌─────────────────────────┐
                │   Client（客户端）       │
                └────────────┬────────────┘
                             │ 只依赖抽象
                ┌────────────▼────────────┐
                │  Factory（抽象工厂）     │
                │  + create(): Product    │
                └────────────┬────────────┘
                  ┌──────────┴──────────┐
        ┌─────────▼────────┐  ┌─────────▼────────┐
        │ ConcreteFactoryA │  │ ConcreteFactoryB │
        │ create()→new A   │  │ create()→new B   │
        └─────────┬────────┘  └─────────┬────────┘
                  │                     │
        ┌─────────▼────────┐  ┌─────────▼────────┐
        │ ConcreteProductA │  │ ConcreteProductB │
        │  implements      │  │  implements      │
        │  Product         │  │  Product         │
        └──────────────────┘  └──────────────────┘

简单工厂：把两个 ConcreteFactory 合成一个类，内部用 switch(type) 分支。`

const loggerSimpleFactoryOutput = `[console] 服务启动
[console] WARN 磁盘使用率 85%
[file:./logs/app.log] 收到订单 #1001`

const paymentFactoryMethodOutput = `[alipay] 创建渠道，加载支付宝 SDK
[alipay] 支付 128 元，订单 ORD-2026-001
[wechat] 创建渠道，加载微信支付 SDK
[wechat] 支付 256 元，订单 ORD-2026-002`

const widgetRegistryOutput = `已注册控件: text, select, date
render text   → <input type="text" />  (label=用户名)
render select → <select> 选项: 普通, VIP </select>  (label=等级)
render date   → <input type="date" />  (label=生日)
未知控件报错: 未注册的控件: upload`

const summaryCard = `┌────────────────────────────────────────────────────────────┐
│                    工厂模式一页纸速查                        │
├────────────────────────────────────────────────────────────┤
│ 本质：创建与使用分离；客户端依赖抽象产品，工厂决定具体类     │
│                                                            │
│ 简单工厂：1 个工厂 + switch(type)                          │
│   ✓ 简单、集中管理   ✗ 新增产品要改旧工厂（违反 OCP）        │
│   适合：分支少、产品稳定；用 never 做穷尽检查               │
│                                                            │
│ 工厂方法：抽象工厂 + 每个产品一个具体工厂                    │
│   ✓ 新增产品只加类，符合 OCP   ✗ 类数量膨胀                 │
│   适合：产品常扩展 / 构造方式各异 / 需替换创建逻辑           │
│                                                            │
│ 注册表：Map<type, creator>，兼具简单调用与可扩展            │
│   适合：插件化、多人并行开发、类型较多                      │
│                                                            │
│ 容易混淆：                                                   │
│   Builder  = 一个复杂对象分步组装                            │
│   Prototype= 复制已有实例（clone）                           │
│   Abstract Factory = 一次创建一族相关产品（下一篇）          │
│                                                            │
│ 检查清单：                                                   │
│   □ 返回类型是抽象产品接口，而非具体类                       │
│   □ 未知类型明确报错，不静默返回 null                        │
│   □ 工厂不写业务逻辑、不缓存有状态对象                       │
│   □ 构造参数用配置对象收口，默认值在工厂内补全               │
│   □ 测试可通过注入 Mock 工厂替换实现                         │
└────────────────────────────────────────────────────────────┘`

const loggerSimpleFactoryCode = `// 抽象产品：所有日志器的统一接口
interface Logger {
  log(message: string): void
  warn(message: string): void
}

class ConsoleLogger implements Logger {
  log(message: string): void { console.log('[console] ' + message) }
  warn(message: string): void { console.log('[console] WARN ' + message) }
}

class FileLogger implements Logger {
  constructor(private readonly path: string) {}
  log(message: string): void { console.log('[file:' + this.path + '] ' + message) }
  warn(message: string): void { console.log('[file:' + this.path + '] WARN ' + message) }
}

class RemoteLogger implements Logger {
  constructor(private readonly endpoint: string) {}
  log(message: string): void { console.log('[http] POST ' + this.endpoint + ' ' + message) }
  warn(message: string): void { console.log('[http] POST ' + this.endpoint + ' WARN ' + message) }
}

type LoggerType = 'console' | 'file' | 'remote'

// 简单工厂：集中所有创建逻辑与构造参数
class LoggerFactory {
  static create(type: LoggerType): Logger {
    switch (type) {
      case 'console': return new ConsoleLogger()
      case 'file': return new FileLogger('./logs/app.log')
      case 'remote': return new RemoteLogger('https://logs.example.com/ingest')
      default: {
        const exhaustive: never = type // 新增类型时编译期会报错
        throw new Error('未知日志类型: ' + exhaustive)
      }
    }
  }
}

// 业务代码只依赖 Logger 接口，换环境只改工厂参数
const logger: Logger = LoggerFactory.create('console')
logger.log('服务启动')
logger.warn('磁盘使用率 85%')
const prodLogger: Logger = LoggerFactory.create('file')
prodLogger.log('收到订单 #1001')`

const paymentFactoryMethodCode = `// 抽象产品：支付渠道
interface PaymentChannel {
  readonly name: string
  pay(orderId: string, amount: number): string
}

// 抽象工厂：只声明「创建什么产品」，不管具体是哪一个
interface PaymentFactory {
  create(): PaymentChannel
}

// ---------- 支付宝 ----------
class AlipayChannel implements PaymentChannel {
  readonly name = 'alipay'
  pay(orderId: string, amount: number): string {
    return '[alipay] 支付 ' + amount + ' 元，订单 ' + orderId
  }
}
class AlipayFactory implements PaymentFactory {
  create(): PaymentChannel {
    console.log('[alipay] 创建渠道，加载支付宝 SDK')
    return new AlipayChannel()
  }
}

// ---------- 微信支付 ----------
class WechatPayChannel implements PaymentChannel {
  readonly name = 'wechat'
  pay(orderId: string, amount: number): string {
    return '[wechat] 支付 ' + amount + ' 元，订单 ' + orderId
  }
}
class WechatPayFactory implements PaymentFactory {
  create(): PaymentChannel {
    console.log('[wechat] 创建渠道，加载微信支付 SDK')
    return new WechatPayChannel()
  }
}

// 客户端：只认识抽象工厂与抽象产品
function checkout(factory: PaymentFactory, orderId: string, amount: number): void {
  const channel = factory.create()
  console.log(channel.pay(orderId, amount))
}

// 装配层根据配置决定用哪个具体工厂
function pickFactory(provider: 'alipay' | 'wechat'): PaymentFactory {
  return provider === 'alipay' ? new AlipayFactory() : new WechatPayFactory()
}

checkout(pickFactory('alipay'), 'ORD-2026-001', 128)
checkout(pickFactory('wechat'), 'ORD-2026-002', 256)

// 将来新增 PayPal：只需新增 PaypalChannel + PaypalFactory
// checkout 与 pickFactory 的调用方式无需改变`

const widgetRegistryCode = `// 抽象产品：框架无关的控件描述
interface UIWidget {
  kind: string
  label: string
  render(): string
}
type WidgetCreator = (label: string) => UIWidget

// 简单工厂升级版：产品注册表
class WidgetRegistry {
  private creators = new Map<string, WidgetCreator>()

  register(kind: string, creator: WidgetCreator): void {
    if (this.creators.has(kind)) throw new Error('控件已注册: ' + kind)
    this.creators.set(kind, creator)
  }

  create(kind: string, label: string): UIWidget {
    const creator = this.creators.get(kind)
    if (!creator) throw new Error('未注册的控件: ' + kind)
    return creator(label)
  }

  kinds(): string[] { return [...this.creators.keys()] }
}

// 各控件模块自行注册：新增控件不改渲染器
const widgets = new WidgetRegistry()

widgets.register('text', (label) => ({
  kind: 'text', label,
  render: () => '<input type="text" />  (label=' + label + ')',
}))
widgets.register('select', (label) => ({
  kind: 'select', label,
  render: () => '<select> 选项: 普通, VIP </select>  (label=' + label + ')',
}))
widgets.register('date', (label) => ({
  kind: 'date', label,
  render: () => '<input type="date" />  (label=' + label + ')',
}))

console.log('已注册控件: ' + widgets.kinds().join(', '))
console.log('render text   → ' + widgets.create('text', '用户名').render())
console.log('render select → ' + widgets.create('select', '等级').render())
console.log('render date   → ' + widgets.create('date', '生日').render())
try {
  widgets.create('upload', '头像')
} catch (error) {
  console.log('未知控件报错: ' + (error as Error).message)
}`

const godotEnemyFactoryCode = `using Godot;
using System.Collections.Generic;

public enum EnemyKind { Slime, Bat, Boss }

// 工厂：统一负责实例化场景、初始化属性、挂到父节点
public partial class EnemyFactory : Node
{
    [Export] public PackedScene SlimeScene { get; set; }
    [Export] public PackedScene BatScene { get; set; }
    [Export] public PackedScene BossScene { get; set; }

    private readonly Dictionary<EnemyKind, PackedScene> _scenes = new();

    public override void _Ready()
    {
        _scenes[EnemyKind.Slime] = SlimeScene;
        _scenes[EnemyKind.Bat] = BatScene;
        _scenes[EnemyKind.Boss] = BossScene;
    }

    public Enemy Create(EnemyKind kind, Vector2 position, int level)
    {
        if (!_scenes.TryGetValue(kind, out var scene) || scene == null)
        {
            GD.PushError("EnemyFactory: 未绑定场景 " + kind);
            return null;
        }

        var enemy = scene.Instantiate<Enemy>(); // 必须走 Instantiate，不能 new Enemy()
        enemy.Position = position;
        enemy.Init(level);                      // 统一注入等级 / 血量 / 掉落表
        AddChild(enemy);                        // 场景树操作必须在主线程
        return enemy;
    }
}

// 使用方（关卡脚本）只描述要什么，不关心场景路径：
// factory.Create(EnemyKind.Slime, new Vector2(320, 180), level: 3);`

const factoryPitfallsCode = `// ❌ 1. 吞掉错误，返回 null（调用方很容易忘判空）
class BadFactory {
  static create(type: string): PaymentChannel | null {
    if (type === 'alipay') return new AlipayChannel()
    if (type === 'wechat') return new WechatPayChannel()
    return null
  }
}

// ❌ 2. 返回具体类，调用方还要分辨、强转
class BadPaymentFactory {
  static create(type: string): AlipayChannel | WechatPayChannel {
    return type === 'alipay' ? new AlipayChannel() : new WechatPayChannel()
  }
}

// ❌ 3. 缓存有状态对象：第一次是 alipay，后面所有订单都串成 alipay
class BadStatefulFactory {
  private static cached: PaymentChannel | null = null
  static get(type: string): PaymentChannel {
    if (!this.cached) this.cached = BadFactory.create(type) as PaymentChannel
    return this.cached
  }
}

// ✅ 正确：返回抽象接口、每次新实例、未知类型快速失败
function createPayment(type: string): PaymentChannel {
  switch (type) {
    case 'alipay': return new AlipayChannel()
    case 'wechat': return new WechatPayChannel()
    default: throw new Error('未知支付类型: ' + type)
  }
}`

</script>

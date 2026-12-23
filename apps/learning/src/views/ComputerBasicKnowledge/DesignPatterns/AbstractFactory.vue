<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">抽象工厂模式 Abstract Factory</h1>
          <p class="text-sm text-slate-500 mt-1">创建一整套相关产品：Button / Checkbox / Input 必须来自同一工厂，才能风格一致、彼此兼容——从主题切换、跨平台 UI 到 Go 存储套餐</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">创建型模式</span>
        </div>
      </div>
    </header>
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />
      <!-- 1. 概念 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>抽象工厂模式（Abstract Factory）</strong>是一种创建型设计模式：它提供一个接口，用于创建<strong>一系列相关或相互依赖的对象（产品族）</strong>，
          而无需指定它们的具体类。它和工厂模式最大的区别在于「<strong>成套</strong>」——不是单独造一个产品，而是一次性定义一整套必须搭配使用的产品如何创建。
          客户端只拿到一个工厂引用，调用它的多个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">createXxx()</code>，拿到的产品天然同属一族。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先分清两个概念：<strong>产品等级结构</strong>是同一类产品在不同实现之间的继承/实现关系（例如 Button ← DarkButton、LightButton）；
          <strong>产品族</strong>是同一个工厂里、同一套风格或平台下的一组产品（例如 DarkButton + DarkCheckbox + DarkInput）。
          抽象工厂解决的问题就是：<strong>让产品族成套出现，避免客户端把不同族的产品混在一起。</strong>
        </p>
        <div class="mb-4">
          <Code language="text" :code="problemDiagram" title="🧭 没有抽象工厂 vs 有抽象工厂" :hiddenToolbar="true" />
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🧩 成套创建</p>
            <p class="text-xs text-cyan-700 leading-relaxed">Button、Checkbox、Input 由同一个工厂产出，风格、token、交互规范天然一致。</p>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">🧱 隔离具体类</p>
            <p class="text-xs text-violet-700 leading-relaxed">业务代码只依赖抽象工厂与抽象产品，切换整套实现时业务代码零改动。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🔒 防混用</p>
            <p class="text-xs text-emerald-700 leading-relaxed">客户端只持有唯一工厂引用，从结构上避免「暗色按钮配亮色输入框」这类混搭。</p>
          </div>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            抽象工厂就像组件库的 <strong>ThemeProvider / ConfigProvider</strong>：你选了一套主题（暗色 / 亮色 / 高对比度），
            它提供给整棵组件树的 Button、Input、Checkbox 都来自同一套 design token，而不是某个组件偷偷用了另一套颜色。
            Element Plus 的 ConfigProvider、Ant Design 的 ConfigProvider、Vuetify 的 theme 都是这个思路：<strong>整套换肤，而不是单个控件换色</strong>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            后端里最典型的「产品族」是<strong>基础设施套餐</strong>：对象存储 + 消息队列 + 计数器，本地开发用 MinIO / 内存队列 / 内存计数，线上用 S3 / SQS / DynamoDB。
            抽象工厂接口 <code class="bg-teal-100 px-1 rounded text-xs font-mono">StorageSuiteFactory</code> 一次产出三者，业务代码只认套餐接口，启动时按环境注入不同实现。
            再比如数据库驱动家族、dev / staging / prod 三套依赖组合，都符合「一族一起换」的特征。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            家具工厂：一个「现代风工厂」只生产现代风的椅子、沙发、茶几；另一个「古典风工厂」只生产古典风的同三件套。
            客户只要选定一家工厂，买到的家具就互相搭配；如果跑到现代工厂买椅子、再去古典工厂买茶几，风格就会割裂——
            抽象工厂就是让你「<strong>只挑工厂，不单独挑零件</strong>」。又像麦当劳套餐：汉堡、薯条、可乐由同一套餐定义，不让你把套餐 A 的汉堡配套餐 B 的饮料还不自知。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断是否该用抽象工厂，看两个信号：
            ① 系统里有<strong>多套风格 / 平台 / 环境</strong>，每套都由<strong>多个同类产品</strong>组成；
            ② 这些产品之间<strong>存在兼容性约束</strong>（同一主题 token、同一协议版本、同一云厂商 SDK）。两者同时满足，抽象工厂才值得引入；否则简单的工厂方法或直接 new 可能更合适。</p>
        </aside>
      </section>
      <!-- 2. 结构 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：产品族 + 产品等级结构
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          抽象工厂的结构比工厂方法多一层：<strong>一个抽象工厂里有一组创建方法</strong>，每个方法对应一个「产品等级结构」；
          <strong>每个具体工厂负责一整个产品族</strong>，它产出的所有具体产品属于同一族。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">UI 主题例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">AbstractFactory 抽象工厂</td>
                <td class="px-4 py-2 border border-slate-200">声明一组创建方法，每个方法返回一种抽象产品</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UIComponentFactory</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">ConcreteFactory 具体工厂</td>
                <td class="px-4 py-2 border border-slate-200">实现创建方法，返回同一个产品族的具体产品</td>
                <td class="px-4 py-2 border border-slate-200">DarkThemeFactory / LightThemeFactory</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">AbstractProduct 抽象产品</td>
                <td class="px-4 py-2 border border-slate-200">定义某一类产品的接口（产品等级结构的顶端）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Button / Checkbox / Input</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">ConcreteProduct 具体产品</td>
                <td class="px-4 py-2 border border-slate-200">具体工厂创建、客户端使用的对象</td>
                <td class="px-4 py-2 border border-slate-200">DarkButton / LightInput 等</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">Client 客户端</td>
                <td class="px-4 py-2 border border-slate-200">只依赖抽象工厂和抽象产品，通过注入获得一个具体工厂</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">renderSettingsPage(factory)</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 抽象工厂结构" :hiddenToolbar="true" />
        </div>
        <div class="mb-4">
          <Code language="text" :code="familyVsGradeDiagram" title="🧬 产品族 vs 产品等级结构" :hiddenToolbar="true" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">一次渲染的完整流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>决定具体工厂</strong>：启动时根据配置 / 系统主题 / 运行环境选择 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DarkThemeFactory()</code>，产出一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UIComponentFactory</code> 引用。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>注入客户端</strong>：业务页面只接收 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">factory: UIComponentFactory</code>，不知道也不关心具体是哪个主题。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>连续获取整套产品</strong>：依次调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createButton()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createCheckbox()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createInput()</code>，全部来自同一具体工厂。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>以抽象产品使用</strong>：客户端只调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">button.render()</code> 等抽象方法，不依赖具体类。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <span class="text-slate-600"><strong>切换整套实现</strong>：换主题只需把工厂换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LightThemeFactory</code>，页面代码一行不改。</span>
          </li>
        </ol>
              </section>
      <!-- 3. 适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 Godot+C# / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          抽象工厂最适合「<strong>一整套东西一起换</strong>」的场景：主题、平台、云厂商、测试替身、章节美术包。核心判断是：
          <strong>「这些产品是否必须成族出现？换族时是否希望业务代码不动？」</strong>
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>主题化 UI 系统</strong>：Dark / Light / High-Contrast 三套主题，每套都包含 Button、Input、Checkbox、Dialog 等控件。主题工厂保证切换后所有控件风格一致，不会出现「按钮暗色、输入框亮色」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨平台组件适配</strong>：Web / 移动端 / 小程序三套实现，接口一致，页面层只写一份业务逻辑；按运行平台注入不同工厂。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>测试环境隔离</strong>：生产工厂创建真实组件 / 请求客户端，测试工厂创建 Mock 实现；页面代码不需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (isTest)</code> 分支。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>设计系统换肤 / 插件皮肤</strong>：插件市场允许第三方提供整套 UI 皮肤；每个皮肤对应一个具体工厂，宿主只依赖抽象工厂。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>注意</strong>：如果是 CSS 变量 / design token 就能解决的纯视觉换肤，优先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ThemeProvider</code>，不必为每个样式都造类；抽象工厂更适合「产品带逻辑、带平台差异」的场景。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>云资源套餐</strong>：对象存储 + 消息队列 + 计数器 / 锁，本地开发用内存实现，线上用云厂商 SDK；业务 service 只接受一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StorageSuiteFactory</code> 接口。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>多存储 / 多协议家族</strong>：一套代码同时支持「本地文件 + 内存缓存」与「S3 + Redis」，或者数据库 + 迁移器 + 事务管理器成套切换。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>测试替身整套替换</strong>：测试时注入 FakeSuiteFactory，一次性替掉存储 / 队列 / 计数三个依赖，避免真实 IO。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>Go 的克制</strong>：Go 偏好小接口，只在「多个实现必须配套」时才把几个接口收进一个工厂接口；如果三个依赖总是分别注入，就别强行绑成套餐。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>主题皮肤 / 关卡美术套件</strong>：地牢、雪原、赛博三套风格，每套都产出 Button、Panel、ProgressBar 等 UI 控件；换章节主题只需换 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IThemeFactory</code> 实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>平台输入适配</strong>：键鼠 / 手柄 / 触屏三套输入提示图标与控件，成套切换，避免游戏内提示与实际设备不一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>DLC / 活动皮肤包</strong>：新皮肤 = 新具体工厂 + 一组新具体产品，核心玩法代码不变。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>注意</strong>：Godot 自带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Theme</code> 资源能解决纯样式问题；当控件还需要程序化构建 / 绑定逻辑 / 多平台实现差异时，抽象工厂才有额外价值。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程与生活</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>家具成套</strong>：现代 / 古典两套家具工厂，各自生产椅子、沙发、茶几；客户选工厂，不混搭。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>快餐套餐</strong>：A 套餐 = 汉堡 A + 薯条 A + 可乐 A；换套餐 = 整组一起换，而不是单点混搭。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>汽车配置包</strong>：运动版 / 舒适版各自配套座椅、轮毂、内饰；配置包内部保持一致。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">📋 何时用 / 何时别用 / 常见误用</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">判断维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">具体说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">✅ 何时用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 有多个产品族（主题 / 平台 / 云厂商 / 环境），且每族包含多种产品；<br/>
                  ② 产品族内部有强兼容约束，混用会产生 bug；<br/>
                  ③ 希望业务代码与具体实现解耦，换族不改业务；<br/>
                  ④ 创建逻辑集中且复杂（产品需要配合初始化，如注入同一套 token）；<br/>
                  ⑤ 测试 / 插件场景需要整套替换实现。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">❌ 何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 只有一种产品或只有一套实现 → 直接工厂方法或 new；<br/>
                  ② 产品之间没有兼容约束 → 各自用独立工厂 / 依赖注入即可；<br/>
                  ③ 产品等级（产品种类）经常新增而产品族稳定 → 每次加产品都要改所有工厂，成本高；<br/>
                  ④ 纯样式换肤，CSS 变量 / Theme 资源就能完成 → 不要为每个按钮造类；<br/>
                  ⑤ 小项目 / 原型阶段 → 抽象层成本高于收益；<br/>
                  ⑥ 客户端需要按需自由组合不同族产品 → 抽象工厂的「成套」反而变成限制。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">⚠️ 常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 客户端绕过工厂直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">new</code> 某个具体产品，导致混搭；<br/>
                  ② 抽象工厂接口塞入与产品创建无关的业务方法；<br/>
                  ③ 把互不相关的产品硬凑成一个「套餐」，失去内聚；<br/>
                  ④ 为新需求不断往接口加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">createXxx()</code>，所有具体工厂被迫一起改；<br/>
                  ⑤ 只建抽象工厂却只有一个具体工厂 → 过度设计；<br/>
                  ⑥ 工厂返回的对象内部又共享可变全局状态 → 切换族时状态串味。
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 与工厂方法 / 简单工厂 / 建造者的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">创建什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关注点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">简单工厂</td>
                <td class="px-4 py-2 border border-slate-200">一种产品的不同实现</td>
                <td class="px-4 py-2 border border-slate-200">用条件分支集中创建，一个工厂类搞定</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">createLogger("file")</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂方法</td>
                <td class="px-4 py-2 border border-slate-200">一种产品</td>
                <td class="px-4 py-2 border border-slate-200">把创建延迟到子类，每种产品一个具体工厂</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyFactory.createEnemy()</code></td>
              </tr>
              <tr class="bg-cyan-50/40">
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">抽象工厂</td>
                <td class="px-4 py-2 border border-slate-200"><strong>一族多种产品</strong></td>
                <td class="px-4 py-2 border border-slate-200">同一工厂产出的多个产品必须配套，关注产品族兼容</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DarkThemeFactory</code> 产出 Button + Checkbox + Input</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建造者 Builder</td>
                <td class="px-4 py-2 border border-slate-200">一个复杂对象</td>
                <td class="px-4 py-2 border border-slate-200">分步骤组装参数，关注「怎么一步步构造」</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new QueryBuilder().where(...).build()</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          它们不是互斥关系：<strong>抽象工厂的每个 create 方法</strong>在实现上经常就是<strong>工厂方法</strong>；抽象工厂强调「多个产品一起管理」，
          工厂方法强调「单个产品的创建时机由子类决定」，简单工厂强调「一个函数按参数返回不同实现」，建造者强调「复杂对象的组装过程」。
          一句话：<strong>工厂方法管一个产品，抽象工厂管一族产品，建造者管一个产品的装配步骤。</strong>
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：抽象工厂有一个不对称的开闭原则</strong><br/>
            它对<strong>新增产品族</strong>很友好：加一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">HighContrastThemeFactory</code> 及对应产品，客户端与已有工厂都不用改。
            但对<strong>新增产品等级</strong>（例如加一个 Select 下拉框）很痛苦：抽象工厂接口要加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">createSelect()</code>，
            所有具体工厂、所有具体产品类都得跟着改。如果产品种类会频繁增加，这个模式可能让你维护到怀疑人生。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「选择哪一个具体工厂」这件决策<strong>集中在一处</strong>（启动入口 / 环境配置 / 主题设置），
            其余业务代码一律只接收抽象工厂参数；需要测试时注入 Fake 工厂。这样「换族」只改一处配置，
            「防混用」由类型系统 + 单一工厂引用天然保证，而不需要到处写校验逻辑。</p>
        </aside>
              </section>
      <!-- 4. 动画一 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：切换工厂，整套产品同步换族
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下方模拟一个设置页面的三个控件：Button、Checkbox、Input。点击切换工厂（暗色 / 亮色），
          三个产品卡片<strong>同步</strong>变成对应族的配色；再点击「自动播放」按顺序调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createButton()</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createCheckbox()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createInput()</code>，
          观察「已创建」标记和底部日志——三个产品始终来自同一个具体工厂。
        </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span :class="['px-2.5 py-1 rounded-full font-medium border transition-all duration-500', afThemeMeta[afTheme].factoryClass]">
              {{ afThemeMeta[afTheme].icon }} 当前工厂：{{ afThemeMeta[afTheme].name }}
            </span>
            <span :class="['px-2.5 py-1 rounded-full font-mono transition-all duration-500', afStatusPillClass]">{{ afStatusText }}</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2.5 py-1 rounded-full">已创建：{{ afCreatedCount }} / 3</span>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <button v-for="opt in afFactoryOptions" :key="opt.key" @click="selectAfTheme(opt.key)"
              :class="['px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95', afTheme === opt.key ? 'bg-cyan-500 text-white border-cyan-400 shadow' : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-50']">
              {{ opt.icon }} {{ opt.name }}
            </button>
            <span class="text-[11px] text-slate-400">切换工厂 → 三个产品卡片同步变为该族配色</span>
          </div>
          <div :class="['rounded-xl border p-4 mb-4 transition-all duration-500', afThemeMeta[afTheme].previewBg, afThemeMeta[afTheme].previewText]">
            <p class="text-[11px] font-mono opacity-60 mb-3">// 预览：{{ afThemeMeta[afTheme].name }} 渲染的整套控件</p>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div v-for="(p, i) in afProducts" :key="p.key"
                :class="['rounded-lg p-3 border-2 transition-all duration-500', afIsCreated(i) ? 'opacity-100 translate-y-0 border-slate-300 ring-2 ring-cyan-300/60 shadow-md' : 'opacity-45 translate-y-1 border-transparent']">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-[10px] font-mono opacity-70">{{ p.method }}</span>
                  <span :class="['text-[10px] px-1.5 py-0.5 rounded-full font-mono', afIsCreated(i) ? 'bg-emerald-500/20 text-emerald-500' : 'bg-slate-500/20 text-slate-400']">{{ afIsCreated(i) ? '✓ 已创建' : '待创建' }}</span>
                </div>
                <div v-if="p.key === 'button'" class="flex items-center justify-center h-10">
                  <span :class="['px-4 py-1.5 rounded-lg text-xs font-semibold border transition-all duration-500', afThemeMeta[afTheme].buttonClass]">确认</span>
                </div>
                <div v-else-if="p.key === 'checkbox'" class="flex items-center gap-2 h-10">
                  <span :class="['w-5 h-5 rounded border-2 flex items-center justify-center text-xs transition-all duration-500', afThemeMeta[afTheme].checkboxClass, afThemeMeta[afTheme].checkClass]">✓</span>
                  <span class="text-xs">自动保存</span>
                </div>
                <div v-else class="flex items-center h-10">
                  <span :class="['w-full px-3 py-1.5 rounded-lg border text-xs transition-all duration-500', afThemeMeta[afTheme].inputClass]">玩家名称…</span>
                </div>
                <p class="text-[10px] mt-2 opacity-60">来自 {{ afThemeMeta[afTheme].name }}</p>
              </div>
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <button @click="playAf" class="px-4 py-1.5 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150">{{ afPlaying ? '⏸ 暂停' : '▶ 自动播放' }}</button>
            <button @click="afNext" :disabled="afStep >= 3" class="px-4 py-1.5 rounded-lg bg-white border border-cyan-300 text-cyan-700 text-xs font-medium hover:bg-cyan-50 disabled:opacity-40 active:scale-95 transition-all duration-150">⏭ 下一步</button>
            <button @click="resetAf" class="px-4 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span class="text-[11px] text-slate-400 ml-auto">一个工厂 → 整套产品同族</span>
          </div>
          <div class="bg-slate-900 rounded-xl p-3 min-h-[92px]">
            <p class="text-[10px] text-slate-400 mb-1 font-mono">// 工厂调用轨迹</p>
            <p v-if="afLog.length === 0" class="text-xs text-slate-500 font-mono">点击「下一步」或「自动播放」开始演示……</p>
            <p v-for="(line, i) in afLog" :key="line + i"
              :class="['text-xs font-mono leading-relaxed', line.startsWith('✅') ? 'text-emerald-400' : line.startsWith('🔄') ? 'text-amber-300' : 'text-cyan-300']">{{ line }}</p>
          </div>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这个动画就是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ThemeProvider</code> 换肤的类级版本：切换暗色 / 亮色后，
            Button、Checkbox、Input 的 token 一起变，而不是某个组件单独变色。区别在于抽象工厂把「切换」建模成了<strong>换工厂实例</strong>，
            因此连组件构造逻辑、平台实现都能一起替换，而不只是换 CSS 变量。</p>
        </aside>
              </section>
      <!-- 5. 动画二 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：错误混用 vs 抽象工厂的天然隔离
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看「直接 new」模式：客户端依次创建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DarkButton()</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DarkCheckbox()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new LightInput()</code>。
          前两个同属暗色族，第三个却来自亮色族——<strong class="text-red-600">产品族检测立即报警：暗色按钮 + 亮色输入框混搭冲突</strong>。
          再切到「抽象工厂」模式：客户端只持有一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UIComponentFactory</code> 引用，
          三次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createXxx()</code> 全部由同一个工厂完成，产品族检测始终是一致标签。
        </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span :class="['px-2.5 py-1 rounded-full font-medium', mixMode === 'mixed' ? 'bg-red-100 text-red-700' : 'bg-emerald-100 text-emerald-700']">
              {{ mixMode === 'mixed' ? '❌ 模式一：直接 new，可混搭' : '✅ 模式二：只经过抽象工厂' }}
            </span>
            <span :class="['px-2.5 py-1 rounded-full font-mono transition-all duration-500', mixCurrent?.conflict ? 'bg-red-100 text-red-700' : mixCurrent ? 'bg-cyan-100 text-cyan-700' : 'bg-slate-100 text-slate-500']">{{ mixCurrent?.title ?? '待机：选择模式后点击播放' }}</span>
            <span v-if="mixMode === 'safe'" class="bg-indigo-50 text-indigo-700 px-2.5 py-1 rounded-full">🏭 持有工厂：{{ afThemeMeta[mixCurrent?.factory ?? safeFactory].name }}</span>
            <span v-else class="bg-white border border-slate-200 text-slate-500 px-2.5 py-1 rounded-full">工厂：无（直接 new）</span>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <div class="flex rounded-lg overflow-hidden border border-slate-200 bg-white">
              <button @click="setMixMode('mixed')" :class="['px-3 py-1.5 text-xs font-medium transition-all duration-150 active:scale-95', mixMode === 'mixed' ? 'bg-red-500 text-white' : 'text-slate-600 hover:bg-slate-50']">❌ 直接 new 混搭</button>
              <button @click="setMixMode('safe')" :class="['px-3 py-1.5 text-xs font-medium transition-all duration-150 active:scale-95', mixMode === 'safe' ? 'bg-emerald-500 text-white' : 'text-slate-600 hover:bg-slate-50']">✅ 抽象工厂</button>
            </div>
            <template v-if="mixMode === 'safe'">
              <button @click="setSafeFactory('dark')" :class="['px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95', safeFactory === 'dark' ? 'bg-slate-800 text-cyan-300 border-slate-700' : 'bg-white text-slate-600 border-slate-200']">🌙 DarkThemeFactory</button>
              <button @click="setSafeFactory('light')" :class="['px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95', safeFactory === 'light' ? 'bg-blue-600 text-white border-blue-400' : 'bg-white text-slate-600 border-slate-200']">☀️ LightThemeFactory</button>
            </template>
            <span class="text-[11px] text-slate-400">切换模式 / 工厂会自动重置</span>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-4">
            <div v-for="slot in mixSlots" :key="slot.key"
              :class="['rounded-xl border-2 p-3 transition-all duration-500', slot.theme === null ? 'border-dashed border-slate-300 bg-white' : mixCurrent?.conflict ? 'border-red-400 bg-red-50 ring-2 ring-red-200' : 'border-emerald-300 bg-white']">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-semibold text-slate-700">{{ slot.icon }} {{ slot.name }}</span>
                <span v-if="slot.theme" :class="['text-[10px] px-1.5 py-0.5 rounded-full font-mono', slot.theme === 'dark' ? 'bg-slate-800 text-cyan-300' : 'bg-blue-50 text-blue-700 border border-blue-200']">{{ slot.theme === 'dark' ? 'Dark 族' : 'Light 族' }}</span>
                <span v-else class="text-[10px] text-slate-400 font-mono">未创建</span>
              </div>
              <div v-if="slot.theme === null" class="h-14 rounded-lg bg-slate-50 border border-dashed border-slate-200 flex items-center justify-center text-[11px] text-slate-400">还没有产品</div>
              <template v-else>
                <div v-if="slot.key === 'button'" class="h-14 flex items-center justify-center">
                  <span :class="['px-4 py-1.5 rounded-lg text-xs font-semibold border transition-all duration-500', slot.theme === 'dark' ? 'bg-cyan-500 text-slate-900 border-cyan-300' : 'bg-blue-600 text-white border-blue-400']">确认</span>
                </div>
                <div v-else-if="slot.key === 'checkbox'" class="h-14 flex items-center gap-2">
                  <span :class="['w-5 h-5 rounded border-2 flex items-center justify-center text-xs transition-all duration-500', slot.theme === 'dark' ? 'bg-slate-800 border-cyan-400 text-cyan-400' : 'bg-white border-blue-500 text-blue-600']">✓</span>
                  <span class="text-xs text-slate-600">自动保存</span>
                </div>
                <div v-else class="h-14 flex items-center">
                  <span :class="['w-full px-3 py-1.5 rounded-lg border text-xs transition-all duration-500', slot.theme === 'dark' ? 'bg-slate-800 border-slate-600 text-slate-100' : 'bg-white border-slate-300 text-slate-800']">玩家名称…</span>
                </div>
                <p v-if="mixCurrent?.conflict" class="text-[10px] text-red-500 mt-2 font-medium">⚠️ 与其他产品不同族</p>
              </template>
            </div>
          </div>
          <div :class="['rounded-xl border-2 p-3 mb-3 transition-all duration-500', mixCurrent?.conflict ? 'border-red-300 bg-red-50' : mixDetected.complete ? 'border-emerald-300 bg-emerald-50' : 'border-slate-200 bg-white']">
            <div class="flex flex-wrap items-center gap-2 text-xs">
              <span class="font-semibold text-slate-600">🔍 产品族检测：</span>
              <span class="font-mono text-slate-600">{{ mixDetected.text }}</span>
              <span v-if="mixCurrent?.conflict" class="ml-auto text-red-600 font-semibold">❌ 混搭冲突：存在两个产品族</span>
              <span v-else-if="mixDetected.complete" class="ml-auto text-emerald-600 font-semibold">✅ 同一产品族，兼容</span>
              <span v-else class="ml-auto text-slate-400">尚未创建完整</span>
            </div>
            <p v-if="mixCurrent" class="text-[11px] text-slate-500 mt-2">{{ mixCurrent.desc }}</p>
            <p v-else class="text-[11px] text-slate-400 mt-2">抽象工厂把所有 createXxx() 收进同一个对象：只要客户端只拿一个工厂引用，就不可能混搭产品族。</p>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <button @click="playMix" class="px-4 py-1.5 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150">{{ mixPlaying ? '⏸ 暂停' : '▶ 播放' }}</button>
            <button @click="mixNext" :disabled="mixIndex >= mixList.length - 1" class="px-4 py-1.5 rounded-lg bg-white border border-cyan-300 text-cyan-700 text-xs font-medium hover:bg-cyan-50 disabled:opacity-40 active:scale-95 transition-all duration-150">⏭ 下一步</button>
            <button @click="resetMix" class="px-4 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span class="text-[11px] text-slate-400 ml-auto">{{ mixMode === 'mixed' ? '客户端自己 new 每个产品 → 混了都不知道' : '客户端只持有一个工厂 → 产品自带同一个族标签' }}</span>
          </div>
          <div class="bg-slate-900 rounded-xl p-3 min-h-[92px]">
            <p class="text-[10px] text-slate-400 mb-1 font-mono">// 产品创建与冲突检测轨迹</p>
            <p v-if="mixLog.length === 0" class="text-xs text-slate-500 font-mono">点击「播放」观察不同创建方式的结果……</p>
            <p v-for="(line, i) in mixLog" :key="line + i"
              :class="['text-xs font-mono leading-relaxed', line.startsWith('❌') ? 'text-red-400' : line.startsWith('✅') ? 'text-emerald-400' : line.startsWith('⚠️') ? 'text-amber-300' : line.startsWith('T') ? 'text-cyan-300' : 'text-slate-300']">{{ line }}</p>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：混搭往往不会立刻报错，但会在细节里爆炸</strong><br/>
            暗色按钮配亮色输入框，代码能编译、页面能渲染，但可能踩到这些坑：① CSS 变量 / theme context 不一致，hover / focus 颜色错乱；
            ② 图标集不同（线性 vs 填充）；③ 无障碍对比度不达标；④ 主题切换时只更新了一半控件。
            抽象工厂通过「<strong>创建时就限定在同一工厂</strong>」把这类问题消灭在构造阶段，而不是等 QA 截图时才发现。</p>
        </aside>
                      </section>
      <!-- 6. TS 实现 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：跨平台 UI 控件工厂（TypeScript）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个完整可运行的最小实现：三个抽象产品（Button / Checkbox / Input）、一个抽象工厂、两个具体工厂（暗色 / 亮色），
          客户端函数只接收 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UIComponentFactory</code>。注意 <strong>renderSettingsPage 完全不认识任何具体类</strong>，
          所以换主题只需要换启动处传入的工厂。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="tsUiAbstractFactoryCode" title="ui-abstract-factory.ts（完整可运行）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="tsUiAbstractFactoryOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>抽象工厂接口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UIComponentFactory</code> 只有三个创建方法，全部返回抽象产品；它不关心产品怎样渲染。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>具体工厂成族</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DarkThemeFactory</code> 的三个方法都返回 Dark 族产品；只要不写错，产出的对象天然兼容。新增主题 = 新增一个工厂类 + 三个产品类，已有代码不动。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>客户端只认抽象</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">renderSettingsPage(factory)</code> 不出现任何 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DarkButton()</code>，换主题无需改页面逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选择工厂的位置</strong>：示例用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prefersDark</code> 一个布尔值集中决策；实际项目里通常来自用户设置、系统主题或环境变量。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">反面教材：绕过工厂直接 new</h3>
        <div class="mb-4">
          <Code language="ts" :code="tsMixedUiBadCode" title="ui-mixed-bad.ts（为什么需要抽象工厂）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>主题切换漏改</strong>：页面里有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DarkButton()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DarkCheckbox()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new LightInput()</code> 三处创建，改暗色主题时只改了两处，就出现了混搭。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>隐式契约被打破</strong>：同一套控件可能共享 CSS 变量、图标集、无障碍对比度约定；混入别的族不会编译报错，却会在视觉或交互上出错。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>扩展成本扩散</strong>：新增第三套主题时，所有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 的位置都要改，违反开闭原则；测试想整套换成 mock 也要逐个替换。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>抽象工厂的解法</strong>：把「创建哪个族」收敛成一次工厂选择，页面只调用抽象工厂；新增主题只新增具体工厂，不漏改。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>遵循「<strong>工厂选择集中一次</strong>」原则：只在入口 / 配置层写 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">const factory = isDark ? new DarkThemeFactory() : new LightThemeFactory()</code>；
            其余模块统一通过参数、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">provide/inject</code> 或容器获取工厂。只要业务代码不出现具体产品类名，混搭就从根源上不可能发生。</p>
        </aside>
              </section>
      <!-- 7. C# Godot -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实现代码：Godot + C# 主题控件工厂
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里，纯换色可以直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Theme</code> 资源；但当一整套 UI 还要「按章节 / 平台程序化构建不同控件」时，
          可以用 C# 抽象工厂把「地牢风」「雪原风」的 Button / Panel / ProgressBar 成套创建。客户端 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SettingsMenu</code> 只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IThemeFactory</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="csharpGodotThemeFactoryCode" title="ThemeFactory.cs（Godot 4 C#）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>抽象工厂接口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IThemeFactory</code> 负责创建一整套界面控件；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ThemeName</code> 方便调试和日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>具体族</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DungeonThemeFactory</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SnowThemeFactory</code> 各自给控件上色 / 设置文案，拿到的控件风格一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>客户端</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Build(IThemeFactory factory)</code> 只面向接口编程；换章节皮肤时把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DungeonThemeFactory</code> 换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SnowThemeFactory</code> 即可，界面布局代码零改动。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>结合 Autoload / 导出属性</strong>：实际项目里可以把选中的工厂保存在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ThemeService</code> 中，或通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 在编辑器里指定，避免在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里硬编码。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要和 Godot 自带 Theme 资源重复造轮子</strong><br/>
            如果需求只是「颜色、字体、边距不同」，用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Theme</code> 资源 + 切换主题更简单，也方便美术在编辑器里调整。
            抽象工厂适合「控件需要程序化创建、带不同行为 / 资源加载逻辑、或者不同平台要用不同 Control 子树」的情况；
            强行把纯样式也用 C# 工厂包一层，只会增加维护成本。</p>
        </aside>
              </section>
      <!-- 8. Go -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实现代码：Go 后端——对象存储套件工厂
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 后端常见的抽象工厂场景是「<strong>基础设施套餐</strong>」：一次切换对象存储、消息队列、计数器三件套。
          下面定义三个抽象产品接口和一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StorageSuiteFactory</code> 抽象工厂，
          分别提供本地开发族与云上族。业务函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uploadAvatar</code> 只依赖套餐工厂。
        </p>
        <div class="mb-4">
          <Code language="go" :code="goStorageSuiteCode" title="storage_suite.go（完整可运行）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="goStorageSuiteOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>三个抽象产品</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectStore</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Counter</code> 各自只暴露最小行为，符合 Go「小接口」哲学。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>套餐工厂</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LocalSuiteFactory</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CloudSuiteFactory</code> 各自返回同一族的三个实现；业务代码只接收 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StorageSuiteFactory</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>输出的差异</strong>：同一段 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uploadAvatar</code> 代码，在本地族下打印 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[local]</code>，在云上族下打印 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[cloud]</code>；切换族只需要改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">main</code> 里传入的工厂。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>测试替身</strong>：写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FakeSuiteFactory</code>，三个方法返回内存实现或可断言对象，测试时一次替换整套依赖。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在 Go 里用抽象工厂要守住「<strong>真的需要配套</strong>」这条线：
            如果存储、队列、计数器三个依赖在不同 service 里各自独立注入，就不必把它们绑成一个套餐接口；
            只有当它们必须成族切换（本地 / 云、不同厂商）时才合并成 factory，避免为了模式而模式。</p>
        </aside>
              </section>
      <!-- 9. 工程演进 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          工程演进：新增产品族 vs 新增产品等级
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          抽象工厂最常被讨论的取舍是开闭原则的「不对称性」。先看一张图：
        </p>
        <div class="mb-4">
          <Code language="text" :code="evolutionDiagram" title="📈 两种扩展方向" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">扩展方向</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">改动范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">开闭原则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">新增产品族</td>
                <td class="px-4 py-2 border border-slate-200">只新增具体工厂 + 对应具体产品</td>
                <td class="px-4 py-2 border border-slate-200 text-emerald-600">✅ 友好</td>
                <td class="px-4 py-2 border border-slate-200">已有工厂、客户端、抽象层都不动；只需在选工厂处增加一个分支</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">新增产品等级</td>
                <td class="px-4 py-2 border border-slate-200">抽象工厂 + 所有具体工厂 + 所有具体产品</td>
                <td class="px-4 py-2 border border-slate-200 text-red-600">⚠️ 痛苦</td>
                <td class="px-4 py-2 border border-slate-200">例如新增 Select：接口加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">createSelect()</code>，每个主题工厂都要实现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">产品族 + 产品等级都常变</td>
                <td class="px-4 py-2 border border-slate-200">几乎每次都在改接口</td>
                <td class="px-4 py-2 border border-slate-200 text-amber-600">❌ 不适合</td>
                <td class="px-4 py-2 border border-slate-200">考虑改用可组合的「产品注册表 / 函数式工厂 / 依赖注入」</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          所以选型时要先判断哪一边更稳定：如果<strong>产品种类（Button / Input / Checkbox）相对固定</strong>，但<strong>主题 / 平台 / 环境经常增加</strong>，抽象工厂非常合适；
          反过来，如果每两周就冒出一个新控件类型，而主题只有一套，就不该用它——每次加控件都要改所有工厂会很痛。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">简化方案：函数式「产品套件」</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当产品之间只是同一套 token 的不同应用、不需要多态类层次时，可以用函数返回一整套工厂函数，既保留「成套」语义，又避免大量类文件：
        </p>
        <div class="mb-4">
          <Code language="ts" :code="tsFunctionalKitCode" title="ui-kit-functional.ts（更轻量的抽象工厂）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回对象套件</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createUiKit("dark")</code> 返回三个创建函数，它们闭包共享同一份 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ThemeTokens</code>，天然同族。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适合「纯配置驱动」</strong>：ThemeTokens 作为数据表，新增主题只加一行数据；新增产品等级则需在每个 kit 里加函数，但比维护一堆类轻得多。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不放弃扩展点</strong>：如果以后某个平台需要特殊行为，仍可把某个函数替换成类实现，抽象工厂与函数式套件可以共存。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与依赖注入结合</strong>：把 kit / factory 作为参数传给渲染函数或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">provide</code>，测试传入 mock kit。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要为了「以后可能加主题」提前抽象</strong><br/>
            如果现在只有一套主题且短期内不会增加，引入抽象工厂只会增加一层间接调用。等到<strong>第二套实现真实出现</strong>、并且产品确实需要配套切换时再抽象，
            成本更低、接口也更贴合真实需求。设计模式是应对变化的工具，不是预防所有变化的安全带。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让抽象工厂只负责「<strong>创建</strong>」，不要让它接管渲染、状态管理或业务规则；
            变更方向可以加一个「注册表」兜底：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">ThemeRegistry.register("dark", new DarkThemeFactory())</code>，
            启动时按名称取工厂。这样新增产品族只改注册处，甚至不需要改选择逻辑。</p>
        </aside>
              </section>
      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与规避方式
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-44">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">客户端绕过工厂直接 new</td>
                <td class="px-4 py-2 border border-slate-200">产品族混搭，主题切换不完整，抽象层形同虚设</td>
                <td class="px-4 py-2 border border-slate-200">业务层只接收抽象工厂注入；用 lint / 架构测试禁止 import 具体产品类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">硬凑「产品套餐」</td>
                <td class="px-4 py-2 border border-slate-200">把互不相关的产品塞进同一工厂接口，失去内聚，所有实现被迫实现无关方法</td>
                <td class="px-4 py-2 border border-slate-200">先满足「成族 + 兼容约束」再合并；无关依赖各自注入</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">频繁新增产品等级</td>
                <td class="px-4 py-2 border border-slate-200">每次加控件都要改抽象工厂 + 所有具体工厂，违背开闭原则</td>
                <td class="px-4 py-2 border border-slate-200">改用函数式套件 / 注册表 / 拆小接口，或重新评估是否值得</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">工厂承担业务逻辑</td>
                <td class="px-4 py-2 border border-slate-200">工厂既创建又处理业务，职责膨胀，难测试、难复用</td>
                <td class="px-4 py-2 border border-slate-200">工厂只负责创建与必要配置；业务逻辑留在 service / 组件中</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">只有一套实现也造抽象层</td>
                <td class="px-4 py-2 border border-slate-200">过度设计：多了一层接口和文件，却没有第二个实现</td>
                <td class="px-4 py-2 border border-slate-200">第二套实现出现后再抽象；原型期直接 new 或简单工厂</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">具体产品共享可变全局状态</td>
                <td class="px-4 py-2 border border-slate-200">切换产品族时状态残留，出现「暗色主题带着亮色缓存」</td>
                <td class="px-4 py-2 border border-slate-200">产品尽量无状态 / 不可变；共享状态由上层显式管理并按族隔离</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">切换族时只换了一部分</td>
                <td class="px-4 py-2 border border-slate-200">已渲染控件与新建控件不同族，页面出现两套风格</td>
                <td class="px-4 py-2 border border-slate-200">切换时整页重建（如 key / 重新 mount）或让所有控件订阅同一 theme source</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：抽象工厂和单例组合要谨慎</strong><br/>
            很多人会把工厂也做成单例（「反正全局只要一个主题工厂」）。但主题 / 环境可能在运行时切换，单例工厂会让「切换」变得困难或需要可变全局状态。
            通常把工厂作为<strong>普通对象注入</strong>更好：需要切换时换一个新实例传给组件树 / 请求；确实需要全局访问时再考虑用状态容器管理「当前工厂」。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            组件库里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ConfigProvider</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">ThemeProvider</code> 就是抽象工厂思想的产品化：
            你只配置一次主题，内部所有组件都从同一个上下文取 token。自己手写抽象工厂时也应该学它——<strong>把「当前族」放在一个上下文 / 顶层 provider 里</strong>，
            而不是让每个组件自己决定用哪个工厂。</p>
        </aside>
              </section>
      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <div class="mb-4">
          <Code language="text" :code="abstractFactorySummaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：抽象工厂提供「创建一族相关产品」的接口，客户端只选工厂，不单独选零件，从而保证成套兼容。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结构</strong>：抽象工厂（多个 createXxx）+ 具体工厂（每族一个）+ 抽象产品（产品等级顶端）+ 具体产品（具体族实现）+ 只依赖抽象的客户端。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适用</strong>：多套主题 / 平台 / 环境 / 云厂商，且每套由多个需配套的产品组成；换族不想改业务代码；需要防止混用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不适用</strong>：只有一套实现、产品间无兼容约束、产品等级频繁新增、纯 CSS / Theme 资源可解决、小项目原型。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>取舍</strong>：加产品族 ✅ 容易（只加新工厂 + 新产品）；加产品等级 ⚠️ 痛苦（所有工厂一起改）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>落地</strong>：工厂选择集中一处；通过依赖注入 / provide 传给客户端；测试用 Fake 工厂整套替换；别把工厂塞满业务逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>姊妹模式</strong>：工厂方法管「一个产品」，抽象工厂管「一族产品」，建造者管「复杂对象的组装」；实现上抽象工厂常由工厂方法组成。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节是 <Link :route="'Observer'" text="观察者模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />：
          抽象工厂解决「对象怎么成套创建」，观察者解决「对象之间怎么在不耦合的前提下同步变化」。在真实项目里它们经常一起出现——
          例如主题切换后，通过事件 / 观察者通知所有组件刷新，而新一套控件仍然由主题工厂负责创建。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把这篇记成两句话：<strong>「组件库换肤靠 Provider，抽象工厂靠换工厂实例」</strong>；
            <strong>「成套的约束放在工厂里，不要把混搭风险留给业务代码」</strong>。当你想在页面里写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">new DarkButton()</code> 时，
            先问问自己：这里是不是应该只认工厂？</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            后端抽象工厂 = 「一套基础设施套餐」：对象存储 + 队列 + 计数 / 锁 / 缓存一起切换。
            选型时记住 Go 的克制：真的成套才合并接口，否则让依赖各自注入；工厂本身通常无状态，在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main</code> 里选好传下去即可，不必做成全局单例。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>抽象工厂是为「<strong>产品族变化</strong>」准备的工具，不是「所有创建逻辑的收容所」。
            只有当第二套实现真的出现、且套装内部必须兼容时再引入；引入后坚持：客户端只依赖抽象、工厂选择集中一次、测试用 Fake 工厂、新增族不改业务代码。</p>
        </aside>
      </section>
    </main>
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'Factory'" text="← 上一节：工厂模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Observer'" text="下一节：观察者模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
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
  { id: 'sec-4', name: '🎬 动画一：产品族成套切换' },
  { id: 'sec-5', name: '🎬 动画二：错误混用与隔离' },
  { id: 'sec-6', name: '实现：TS 跨平台 UI 控件工厂' },
  { id: 'sec-7', name: '实现：Godot C# 主题控件工厂' },
  { id: 'sec-8', name: '实现：Go 存储套件工厂' },
  { id: 'sec-9', name: '工程演进：族 vs 等级' },
  { id: 'sec-10', name: '常见错误' },
  { id: 'sec-11', name: '小结' },
]
/* ==================== 主题元数据 ==================== */
type AfThemeKey = 'dark' | 'light'
interface AfThemeMeta {
  key: AfThemeKey
  name: string
  label: string
  icon: string
  previewBg: string
  previewText: string
  buttonClass: string
  checkboxClass: string
  checkClass: string
  inputClass: string
  factoryClass: string
}
const afThemeMeta: Record<AfThemeKey, AfThemeMeta> = {
  dark: {
    key: 'dark',
    name: 'DarkThemeFactory',
    label: '暗色主题',
    icon: '🌙',
    previewBg: 'bg-slate-900',
    previewText: 'text-slate-100',
    buttonClass: 'bg-cyan-500 text-slate-900 border-cyan-300',
    checkboxClass: 'bg-slate-800 border-cyan-400',
    checkClass: 'text-cyan-400',
    inputClass: 'bg-slate-800 border-slate-600 text-slate-100',
    factoryClass: 'bg-slate-800 text-cyan-300 border-slate-700',
  },
  light: {
    key: 'light',
    name: 'LightThemeFactory',
    label: '亮色主题',
    icon: '☀️',
    previewBg: 'bg-slate-100',
    previewText: 'text-slate-800',
    buttonClass: 'bg-blue-600 text-white border-blue-400',
    checkboxClass: 'bg-white border-blue-500',
    checkClass: 'text-blue-600',
    inputClass: 'bg-white border-slate-300 text-slate-800',
    factoryClass: 'bg-blue-50 text-blue-700 border-blue-200',
  },
}
/* ==================== 动画一：产品族成套切换 ==================== */
const afTheme = ref<AfThemeKey>('dark')
const afStep = ref(-1)
const afPlaying = ref(false)
const afLog = ref<string[]>([])
let afTimer: ReturnType<typeof setInterval> | null = null
const afFactoryOptions = [afThemeMeta.dark, afThemeMeta.light]
const afProducts = [
  { key: 'button', icon: '🔘', name: 'Button', method: 'createButton()' },
  { key: 'checkbox', icon: '☑️', name: 'Checkbox', method: 'createCheckbox()' },
  { key: 'input', icon: '⌨️', name: 'Input', method: 'createInput()' },
]
const afTitles = computed(() => {
  const t = afThemeMeta[afTheme.value]
  return [
    '① ' + t.name + '.createButton() → ' + t.label + '按钮',
    '② ' + t.name + '.createCheckbox() → ' + t.label + '复选框',
    '③ ' + t.name + '.createInput() → ' + t.label + '输入框',
    '✅ 三个控件全部来自 ' + t.name + '，风格统一、互相兼容',
  ]
})
const afStepLogs = computed(() => {
  const t = afThemeMeta[afTheme.value]
  const cap = afTheme.value === 'dark' ? 'Dark' : 'Light'
  return [
    'createButton() → ' + cap + 'Button（' + t.label + '按钮）',
    'createCheckbox() → ' + cap + 'Checkbox（' + t.label + '复选框）',
    'createInput() → ' + cap + 'Input（' + t.label + '输入框）',
    '✅ 产品族检测：' + cap + ' / ' + cap + ' / ' + cap + ' → 同一族，可安全组合',
  ]
})
const afStatusText = computed(() => {
  if (afStep.value < 0) return '待机：选择一个工厂，点击「下一步」或「自动播放」'
  return afTitles.value[Math.min(afStep.value, 3)]
})
const afCreatedCount = computed(() => {
  if (afStep.value < 0) return 0
  return Math.min(afStep.value + 1, 3)
})
const afStatusPillClass = computed(() => {
  if (afStep.value < 0) return 'bg-slate-100 text-slate-500'
  if (afStep.value >= 3) return 'bg-emerald-100 text-emerald-700'
  return 'bg-cyan-100 text-cyan-700'
})
function afIsCreated(i: number): boolean {
  return afStep.value >= i
}
function stopAfTimer() {
  if (afTimer !== null) {
    clearInterval(afTimer)
    afTimer = null
  }
  afPlaying.value = false
}
function selectAfTheme(t: AfThemeKey) {
  if (afTheme.value === t) return
  stopAfTimer()
  afTheme.value = t
  afLog.value = ['🔄 切换工厂 → ' + afThemeMeta[t].name + '，三个产品卡片同步切换为' + afThemeMeta[t].label]
}
function afNext() {
  if (afStep.value < 3) {
    afStep.value++
    afLog.value.push(afStepLogs.value[afStep.value])
  }
}
function resetAf() {
  stopAfTimer()
  afStep.value = -1
  afLog.value = []
}
function playAf() {
  if (afPlaying.value) {
    stopAfTimer()
    return
  }
  if (afStep.value >= 3) {
    afStep.value = -1
    afLog.value = []
  }
  afPlaying.value = true
  afStep.value++
  afLog.value.push(afStepLogs.value[afStep.value])
  afTimer = setInterval(() => {
    if (afStep.value >= 3) {
      stopAfTimer()
      return
    }
    afStep.value++
    afLog.value.push(afStepLogs.value[afStep.value])
  }, 900)
}
/* ==================== 动画二：错误混用与隔离 ==================== */
type AfMixMode = 'mixed' | 'safe'
type AfSlotTheme = AfThemeKey | null
interface MixSlots {
  button: AfSlotTheme
  checkbox: AfSlotTheme
  input: AfSlotTheme
}
interface MixStep {
  title: string
  desc: string
  slots: MixSlots
  factory: AfThemeKey | null
  conflict: boolean
  log: string
}
const mixedSteps: MixStep[] = [
  { title: '客户端直接 new DarkButton()', desc: '绕过工厂，自己决定第一个产品', slots: { button: 'dark', checkbox: null, input: null }, factory: null, conflict: false, log: 'new DarkButton() → 暗色按钮' },
  { title: '再 new DarkCheckbox()', desc: '前两个恰好同族，暂时看不出问题', slots: { button: 'dark', checkbox: 'dark', input: null }, factory: null, conflict: false, log: 'new DarkCheckbox() → 与 Button 同属 Dark 族' },
  { title: '又 new LightInput()', desc: '第三个产品来自另一族，风格开始打架', slots: { button: 'dark', checkbox: 'dark', input: 'light' }, factory: null, conflict: true, log: '⚠️ new LightInput() → 与 DarkButton / DarkCheckbox 不同族' },
  { title: '❌ 冲突：产品族不一致', desc: '暗色按钮 + 亮色输入框，主题切换时无法同步，还可能违反隐式契约', slots: { button: 'dark', checkbox: 'dark', input: 'light' }, factory: null, conflict: true, log: '❌ 产品族检测：Dark / Dark / Light → 混搭冲突' },
]
const mixMode = ref<AfMixMode>('mixed')
const safeFactory = ref<AfThemeKey>('dark')
const mixIndex = ref(-1)
const mixPlaying = ref(false)
const mixLog = ref<string[]>([])
let mixTimer: ReturnType<typeof setInterval> | null = null
const safeSteps = computed<MixStep[]>(() => {
  const f = safeFactory.value
  const label = afThemeMeta[f].label
  const cap = f === 'dark' ? 'Dark' : 'Light'
  return [
    { title: '客户端只持有一个抽象工厂', desc: 'const factory: UIComponentFactory = new ' + cap + 'ThemeFactory()', slots: { button: null, checkbox: null, input: null }, factory: f, conflict: false, log: '持有工厂引用：' + cap + 'ThemeFactory（唯一入口）' },
    { title: 'factory.createButton()', desc: '返回 ' + label + ' Button', slots: { button: f, checkbox: null, input: null }, factory: f, conflict: false, log: 'createButton() → ' + cap + 'Button' },
    { title: 'factory.createCheckbox()', desc: '返回同一族的 Checkbox', slots: { button: f, checkbox: f, input: null }, factory: f, conflict: false, log: 'createCheckbox() → ' + cap + 'Checkbox' },
    { title: 'factory.createInput()', desc: '返回同一族的 Input', slots: { button: f, checkbox: f, input: f }, factory: f, conflict: false, log: 'createInput() → ' + cap + 'Input' },
    { title: '✅ 全部来自同一工厂，天然同族', desc: '客户端没有机会混入其他族的产品', slots: { button: f, checkbox: f, input: f }, factory: f, conflict: false, log: '✅ 产品族检测：' + cap + ' / ' + cap + ' / ' + cap + ' → 一致' },
  ]
})
const mixList = computed<MixStep[]>(() => mixMode.value === 'mixed' ? mixedSteps : safeSteps.value)
const mixCurrent = computed<MixStep | null>(() => mixList.value[mixIndex.value] ?? null)
const mixSlots = computed(() => {
  const s = mixCurrent.value
  return [
    { key: 'button', icon: '🔘', name: 'Button', theme: s?.slots.button ?? null },
    { key: 'checkbox', icon: '☑️', name: 'Checkbox', theme: s?.slots.checkbox ?? null },
    { key: 'input', icon: '⌨️', name: 'Input', theme: s?.slots.input ?? null },
  ] as { key: string; icon: string; name: string; theme: AfSlotTheme }[]
})
const mixDetected = computed(() => {
  const s = mixCurrent.value
  if (!s) return { text: '尚未创建任何产品', conflict: false, complete: false }
  const created: [string, AfThemeKey][] = []
  Object.entries(s.slots).forEach(([k, v]) => {
    if (v !== null) created.push([k, v])
  })
  if (created.length === 0) return { text: '尚未创建任何产品', conflict: false, complete: false }
  const part = created.map(([k, v]) => k + '=' + (v === 'dark' ? 'Dark' : 'Light')).join(' · ')
  const unique = new Set(created.map(([, v]) => v))
  return {
    text: part,
    conflict: unique.size > 1,
    complete: created.length === 3 && unique.size === 1,
  }
})
function stopMixTimer() {
  if (mixTimer !== null) {
    clearInterval(mixTimer)
    mixTimer = null
  }
  mixPlaying.value = false
}
function mixNext() {
  if (mixIndex.value < mixList.value.length - 1) {
    mixIndex.value++
    mixLog.value.push(mixList.value[mixIndex.value].log)
  }
}
function resetMix() {
  stopMixTimer()
  mixIndex.value = -1
  mixLog.value = []
}
function setMixMode(mode: AfMixMode) {
  if (mixMode.value === mode) return
  mixMode.value = mode
  resetMix()
}
function setSafeFactory(f: AfThemeKey) {
  if (safeFactory.value === f) return
  safeFactory.value = f
  resetMix()
}
function playMix() {
  if (mixPlaying.value) {
    stopMixTimer()
    return
  }
  if (mixIndex.value >= mixList.value.length - 1) {
    mixIndex.value = -1
    mixLog.value = []
  }
  mixPlaying.value = true
  mixIndex.value++
  mixLog.value.push(mixList.value[mixIndex.value].log)
  mixTimer = setInterval(() => {
    if (mixIndex.value >= mixList.value.length - 1) {
      stopMixTimer()
      return
    }
    mixIndex.value++
    mixLog.value.push(mixList.value[mixIndex.value].log)
  }, 1000)
}
onUnmounted(() => {
  stopAfTimer()
  stopMixTimer()
})
/* ==================== 代码常量 ==================== */
const problemDiagram = `没有抽象工厂：客户端到处 new，产品族悄悄混搭
┌──────────────────┐
│   SettingsPage   │── new DarkButton()    ──▶ 暗色按钮
│                  │── new DarkCheckbox()  ──▶ 暗色复选框
│                  │── new LightInput()    ──▶ 亮色输入框 ⚠️ 混进来了！
└──────────────────┘
主题切换 = 改所有 new 的位置；新增产品 = 改所有页面
有抽象工厂：客户端只认一个工厂，整套产品自动同族
┌──────────────┐  createXxx()  ┌──────────────────────┐   ┌───────────────────┐
│ SettingsPage │ ────────────▶ │ UIComponentFactory   │──▶│ Button  Checkbox  │
└──────────────┘               │ ▲ DarkThemeFactory   │   │ Input  ← 同族同源  │
                               │ ▲ LightThemeFactory  │   └───────────────────┘
                               └──────────────────────┘
换主题 = 换一个工厂实例；业务代码一行不改`
const structureDiagram = `                    ┌──────────────────────────┐
                    │   UIComponentFactory     │  ← 抽象工厂
                    │ + createButton()         │
                    │ + createCheckbox()       │
                    │ + createInput()          │
                    └───────────┬──────────────┘
                      ▲                    ▲
        ┌─────────────┴─────┐   ┌──────────┴──────────┐
        │ DarkThemeFactory  │   │ LightThemeFactory   │  ← 具体工厂
        │ （暗色产品族）      │   │ （亮色产品族）        │
        └─────────┬─────────┘   └──────────┬──────────┘
                  │                        │
   ┌──────────────▼────────────┐  ┌────────▼─────────────────┐
   │ DarkButton / DarkCheckbox │  │ LightButton / LightCheckbox│
   │ DarkInput                 │  │ LightInput                 │  ← 具体产品
   └───────────────────────────┘  └────────────────────────────┘
        （产品族 A）                    （产品族 B）`
const familyVsGradeDiagram = `                产品等级结构（同一类产品）→
              Button        Checkbox       Input
       ┌───────────────┬───────────────┬───────────────┐
Dark   │ DarkButton    │ DarkCheckbox  │ DarkInput     │  ← 产品族：暗色
Light  │ LightButton   │ LightCheckbox │ LightInput    │  ← 产品族：亮色
       └───────────────┴───────────────┴───────────────┘
                    ↑ 同一行必须互相兼容（产品族）
                    ↑ 同一列是同一产品等级的不同实现`
const tsUiAbstractFactoryCode = `// ===== 抽象产品：三个产品等级结构 =====
interface Button {
  render(): string;
}
interface Checkbox {
  render(): string;
}
interface Input {
  render(placeholder: string): string;
}
// ===== 抽象工厂：创建一整套 UI 的接口 =====
interface UIComponentFactory {
  createButton(): Button;
  createCheckbox(): Checkbox;
  createInput(): Input;
}
// ===== 具体产品 · 暗色族 =====
class DarkButton implements Button {
  render(): string { return "[DarkButton] 深色底 + 青色描边"; }
}
class DarkCheckbox implements Checkbox {
  render(): string { return "[DarkCheckbox] 深色方框 + 青色对勾"; }
}
class DarkInput implements Input {
  render(p: string): string { return "[DarkInput] 深灰底输入框（" + p + "）"; }
}
// ===== 具体产品 · 亮色族 =====
class LightButton implements Button {
  render(): string { return "[LightButton] 白底 + 蓝色主按钮"; }
}
class LightCheckbox implements Checkbox {
  render(): string { return "[LightCheckbox] 白底方框 + 蓝色对勾"; }
}
class LightInput implements Input {
  render(p: string): string { return "[LightInput] 白底输入框（" + p + "）"; }
}
// ===== 具体工厂：每个工厂负责一整个产品族 =====
class DarkThemeFactory implements UIComponentFactory {
  createButton(): Button { return new DarkButton(); }
  createCheckbox(): Checkbox { return new DarkCheckbox(); }
  createInput(): Input { return new DarkInput(); }
}
class LightThemeFactory implements UIComponentFactory {
  createButton(): Button { return new LightButton(); }
  createCheckbox(): Checkbox { return new LightCheckbox(); }
  createInput(): Input { return new LightInput(); }
}
// ===== 客户端：只依赖抽象工厂与抽象产品 =====
function renderSettingsPage(factory: UIComponentFactory): void {
  const button = factory.createButton();
  const checkbox = factory.createCheckbox();
  const input = factory.createInput();
  console.log(button.render());
  console.log(checkbox.render());
  console.log(input.render("玩家名称"));
}
const prefersDark = true;
const factory: UIComponentFactory = prefersDark
  ? new DarkThemeFactory()
  : new LightThemeFactory();
renderSettingsPage(factory);`
const tsUiAbstractFactoryOutput = `[DarkButton] 深色底 + 青色描边
[DarkCheckbox] 深色方框 + 青色对勾
[DarkInput] 深灰底输入框（玩家名称）`
const tsMixedUiBadCode = `// ❌ 没有抽象工厂：客户端直接 new 具体产品
function renderMixedPage(): void {
  const button = new DarkButton();
  const checkbox = new DarkCheckbox();
  const input = new LightInput(); // 主题切到暗色时，这一行忘了改
  console.log(button.render());
  console.log(checkbox.render());
  console.log(input.render("玩家名称")); // 亮色输入框混进暗色页面
}
// 问题不只是"看起来不搭"：
// 1) 主题切换要改 N 处，漏一处就混搭
// 2) 产品间有隐式契约（共享 CSS 变量 / 图标集 / 无障碍对比度）
// 3) 新增第三套主题时，所有 new 的位置都要改（违反开闭原则）
// ✅ 用工厂集中决策：客户端只拿一次工厂
function renderSettingsPage(factory: UIComponentFactory): void {
  const button = factory.createButton();
  const checkbox = factory.createCheckbox();
  const input = factory.createInput();
  console.log(button.render(), checkbox.render(), input.render("玩家名称"));
}`
const csharpGodotThemeFactoryCode = `using Godot;
// ===== 抽象工厂：一整套主题皮肤 =====
public interface IThemeFactory
{
    string ThemeName { get; }
    Button CreateButton();
    Panel CreatePanel();
    ProgressBar CreateProgressBar();
}
// ===== 具体族：地牢主题 =====
public class DungeonThemeFactory : IThemeFactory
{
    public string ThemeName => "dungeon";
    public Button CreateButton() => new Button { Text = "进入地牢", Modulate = new Color("#d4af37") };
    public Panel CreatePanel() => new Panel { Modulate = new Color("#2b2118") };
    public ProgressBar CreateProgressBar() => new ProgressBar { Modulate = new Color("#8b0000") };
}
// ===== 具体族：雪原主题 =====
public class SnowThemeFactory : IThemeFactory
{
    public string ThemeName => "snow";
    public Button CreateButton() => new Button { Text = "开始冒险", Modulate = new Color("#7dd3fc") };
    public Panel CreatePanel() => new Panel { Modulate = new Color("#e0f2fe") };
    public ProgressBar CreateProgressBar() => new ProgressBar { Modulate = new Color("#0284c7") };
}
// ===== 客户端：Build 只依赖抽象工厂 =====
public partial class SettingsMenu : Control
{
    public override void _Ready()
    {
        IThemeFactory factory = new DungeonThemeFactory();
        Build(factory);
    }
    public void Build(IThemeFactory factory)
    {
        var title = new Label { Text = "主题: " + factory.ThemeName };
        AddChild(title);
        AddChild(factory.CreatePanel());
        AddChild(factory.CreateButton());
        AddChild(factory.CreateProgressBar());
    }
}`
const goStorageSuiteCode = `package main
import "fmt"
// ===== 抽象产品：三种基础设施能力 =====
type ObjectStore interface {
	Put(key, data string) error
}
type Queue interface {
	Publish(msg string) error
}
type Counter interface {
	Incr(key string) int
}
// ===== 抽象工厂：一套「存储套餐」 =====
type StorageSuiteFactory interface {
	NewObjectStore() ObjectStore
	NewQueue() Queue
	NewCounter() Counter
}
// ===== 本地开发族 =====
type localStore struct{}
func (localStore) Put(k, v string) error {
	fmt.Printf("[local] put %s=%s\\n", k, v)
	return nil
}
type localQueue struct{}
func (localQueue) Publish(msg string) error {
	fmt.Printf("[local] publish %s\\n", msg)
	return nil
}
type localCounter struct{ n int }
func (c *localCounter) Incr(key string) int {
	c.n++
	fmt.Printf("[local] incr %s -> %d\\n", key, c.n)
	return c.n
}
type LocalSuiteFactory struct{}
func (LocalSuiteFactory) NewObjectStore() ObjectStore { return localStore{} }
func (LocalSuiteFactory) NewQueue() Queue             { return localQueue{} }
func (LocalSuiteFactory) NewCounter() Counter         { return &localCounter{} }
// ===== 云上族 =====
type cloudStore struct{}
func (cloudStore) Put(k, v string) error {
	fmt.Printf("[cloud] PUT s3://bucket/%s (%d bytes)\\n", k, len(v))
	return nil
}
type cloudQueue struct{}
func (cloudQueue) Publish(msg string) error {
	fmt.Printf("[cloud] SQS send: %s\\n", msg)
	return nil
}
type cloudCounter struct{ n int }
func (c *cloudCounter) Incr(key string) int {
	c.n++
	fmt.Printf("[cloud] DynamoDB incr %s -> %d\\n", key, c.n)
	return c.n
}
type CloudSuiteFactory struct{}
func (CloudSuiteFactory) NewObjectStore() ObjectStore { return cloudStore{} }
func (CloudSuiteFactory) NewQueue() Queue             { return cloudQueue{} }
func (CloudSuiteFactory) NewCounter() Counter         { return &cloudCounter{} }
// ===== 客户端：只认套餐工厂，不关心具体厂商 =====
func uploadAvatar(f StorageSuiteFactory, key string) {
	store := f.NewObjectStore()
	_ = store.Put(key, "avatar-bytes")
	q := f.NewQueue()
	_ = q.Publish("avatar-uploaded:" + key)
	c := f.NewCounter()
	fmt.Println("upload count:", c.Incr("avatar"))
}
func main() {
	uploadAvatar(LocalSuiteFactory{}, "u/7.png")
	uploadAvatar(CloudSuiteFactory{}, "u/7.png")
}`
const goStorageSuiteOutput = `[local] put u/7.png=avatar-bytes
[local] publish avatar-uploaded:u/7.png
[local] incr avatar -> 1
upload count: 1
[cloud] PUT s3://bucket/u/7.png (12 bytes)
[cloud] SQS send: avatar-uploaded:u/7.png
[cloud] DynamoDB incr avatar -> 1
upload count: 1`
const evolutionDiagram = `① 新增一个产品族（新主题 / 新平台）—— 友好 ✅
   只需新增 HighContrastThemeFactory + 对应产品，
   抽象工厂 / 客户端 / 已有工厂都不用改，只在选工厂处加一项。
② 新增一个产品等级（例如加一个 Select 下拉框）—— 痛苦 ⚠️
   UIComponentFactory 加 createSelect()
   ├─ DarkThemeFactory   加 createSelect()
   ├─ LightThemeFactory  加 createSelect()
   ├─ HighContrast...    加 createSelect()
   └─ 所有具体产品类 + 客户端也可能要适配`
const tsFunctionalKitCode = `// 如果产品只是「同一套 token 的不同应用」，可用函数式工厂：
// 返回一整套创建函数，仍然保证产品族同源。
interface ThemeTokens {
  primary: string;
  surface: string;
  border: string;
  text: string;
}
const themeTokens: Record<"dark" | "light", ThemeTokens> = {
  dark: { primary: "#06b6d4", surface: "#0f172a", border: "#334155", text: "#e2e8f0" },
  light: { primary: "#2563eb", surface: "#ffffff", border: "#cbd5e1", text: "#1e293b" },
};
function createUiKit(theme: "dark" | "light") {
  const t = themeTokens[theme];
  return {
    createButton: () => ({ bg: t.primary, color: "#ffffff", border: t.primary }),
    createCheckbox: () => ({ bg: t.surface, border: t.primary, check: t.primary }),
    createInput: () => ({ bg: t.surface, border: t.border, color: t.text }),
  };
}
// 客户端拿到的是一整套互相同源的 token
const kit = createUiKit("dark");
console.log(kit.createButton().bg); // #06b6d4
console.log(kit.createInput().bg);  // #0f172a`
const abstractFactorySummaryCard = `抽象工厂模式 Abstract Factory 一页纸
──────────────────────────────────────────────
目的：创建一族相关/相互依赖的产品，保证成套兼容
核心：产品族（同一套） × 产品等级结构（同一类产品）
角色：AbstractFactory / ConcreteFactory /
      AbstractProduct / ConcreteProduct / Client
──────────────────────────────────────────────
客户端只认抽象工厂 + 抽象产品
具体工厂一共产出一整族产品
换族 = 换一个工厂实例，业务代码不改
防混用 = 只持有一个工厂引用
──────────────────────────────────────────────
适用：主题皮肤、跨平台 UI、Fake 测试套件、云资源套餐、游戏美术包
别用：只有一套实现 / 无兼容约束 / 产品等级频繁新增 / 纯 CSS 换肤
取舍：新增产品族 ✅ 简单；新增产品等级 ⚠️ 改所有工厂
──────────────────────────────────────────────
TS / C# / Go : UIComponentFactory / IThemeFactory /
               StorageSuiteFactory（本地族 / 云端族）
简化：函数式 createUiKit(theme) 返回一整套函数；
     工厂选择集中一处，通过 DI / provide 注入`
</script>
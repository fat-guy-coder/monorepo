<template> <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200"> <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between"> <div>
          <h1 class="text-2xl font-bold text-slate-800">适配器模式 Adapter</h1>
          <p class="text-sm text-slate-500 mt-1">给不兼容的接口包一层「转接头」：不改旧代码、不动客户端，让遗留系统、第三方 SDK 与异构数据无缝接入</p> </div> <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">结构型模式</span> </div> </div> </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />
      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> <strong>适配器模式（Adapter Pattern）</strong>是一种结构型设计模式：它把一个类的接口<strong>转换成客户端期望的另一个接口</strong>， 让原本因为接口不兼容而无法协作的对象可以一起工作。注意它的关键词是「<strong>接口转换</strong>」——它不改变被适配者的功能，也不新增业务能力， 只是在中间做一次<strong>翻译</strong>。 </p>
        <p class="text-slate-600 mb-4 leading-relaxed"> 它要解决的问题非常具体：你手里有一个「能干活但接口对不上」的现成组件（旧接口、第三方库、SDK、异构数据）， 而新系统只认一套统一的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Target</code> 接口。 直接改旧组件往往不可能（闭源、强依赖、牵一发动全身），直接把调用方改成旧接口又会让业务层被污染。 适配器就是两者之间那个「<strong>只做翻译、不掺杂业务</strong>」的薄层。 </p>
        <div class="mb-4"> <Code language="text" :code="problemDiagram" title="🧭 没有适配器 vs 有适配器" :hiddenToolbar="true" /> </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4"> <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🔌 接口不兼容</p>
            <p class="text-xs text-cyan-700 leading-relaxed">客户端要的是 <code class="font-mono">pay(amount)</code>，旧 SDK 提供的是 <code class="font-mono">submitOrder(params, callback)</code>，参数形状、同步/异步模型都不一样。</p>
          </div> <div class="bg-violet-50 border border-violet-200 rounded-xl p-4"> <p class="text-sm font-semibold text-violet-800 mb-1">🧱 改不动旧代码</p>
            <p class="text-xs text-violet-700 leading-relaxed">遗留系统、第三方库、游戏平台插件往往是黑盒或不可回归测试，直接修改风险巨大，甚至根本拿不到源码。</p> </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4"> <p class="text-sm font-semibold text-emerald-800 mb-1">🛡️ 隔离变化</p>
            <p class="text-xs text-emerald-700 leading-relaxed">所有「格式差异」被收拢到一个适配器里；第三方升级、数据源替换时，只改适配器，业务层一行不动。</p> </div> </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> <code class="bg-purple-100 px-1 rounded text-xs font-mono">axios</code> 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transformResponse</code> / 接口层的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mapUserResponse()</code> 就是适配器： 后端老接口返回 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ ret, data: { user_name } }</code>，前端组件只认 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ id, name }</code>； 写一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">adapter</code> 函数把前者翻译成后者，组件就完全不用关心字段名。再比如给地图/支付各家 SDK 各包一个统一封装，也是同一件事。 </p> </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Go 标准库把适配器用在了语言最核心的抽象上：<code class="bg-teal-100 px-1 rounded text-xs font-mono">strings.Reader</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">bytes.Buffer</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">os.File</code> 都是把不同来源适配成 <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Reader</code>， 让 <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Copy</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">bufio.Scanner</code> 可以统一消费； <code class="bg-teal-100 px-1 rounded text-xs font-mono">gzip.NewWriter(w)</code> 则把任意 <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Writer</code> 适配成压缩写入器。 后端领域层常用「<strong>防腐层 ACL（Anti-Corruption Layer）</strong>」：领域包定义端口 <code class="bg-teal-100 px-1 rounded text-xs font-mono">UserRepo</code>，遗留系统/第三方 SDK 由 adapter 翻译成领域模型，避免外部字段名和协议渗进业务代码。 </p> </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 最常见的就是 <strong>Type-C 转接头 / 电源转换插头</strong>：笔记本上是 Type-C 口，会议室投影仪是 HDMI 口，中间加一个转接头，两边都不用换； 出国旅行带一个转换插头，国标三扁插头就能插进欧标圆孔插座。转接头不会「发电」，也不会「提升画质」，它只负责把插头形状变成对方能接受的样子——这正是 Adapter 的职责边界。 </p> </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：4 个角色 + 两种实现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 适配器模式的结构非常稳定，只有 4 个角色。客户端始终只面向 <strong>Target</strong> 编程， 适配器同时「实现 Target」并「持有/继承 Adaptee」，在中间完成调用翻译。 </p>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端例子</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 例子</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Client 客户端</td>
                <td class="px-4 py-2 border border-slate-200">只依赖 Target 接口，不知道 Adaptee 存在</td>
                <td class="px-4 py-2 border border-slate-200">业务页面 / 组件 / store</td>
                <td class="px-4 py-2 border border-slate-200">service 层 / usecase</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Target 目标接口</td>
                <td class="px-4 py-2 border border-slate-200">客户端期望的统一接口协议</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UserRepo</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">PaymentGateway</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UserRepo</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">io.Reader</code></td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">Adapter 适配器</td>
                <td class="px-4 py-2 border border-slate-200">实现 Target，内部把请求翻译并委托给 Adaptee</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">LegacyUserAdapter</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">LegacyRepoAdapter</code></td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">Adaptee 被适配者</td>
                <td class="px-4 py-2 border border-slate-200">已有组件，功能可用但接口不兼容，通常不能修改</td>
                <td class="px-4 py-2 border border-slate-200">老 API / 第三方 SDK / 浏览器旧 API</td>
                <td class="px-4 py-2 border border-slate-200">遗留系统客户端 / 第三方支付 SDK</td> </tr> </tbody> </table> </div> <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 适配器结构（对象适配器 vs 类适配器）" :hiddenToolbar="true" /> </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">两种主流实现方式</h3> <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象适配器（组合）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类适配器（继承）</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">核心关系</td>
                <td class="px-4 py-2 border border-slate-200">Adapter <strong>持有</strong> Adaptee 实例，通过委托调用</td>
                <td class="px-4 py-2 border border-slate-200">Adapter <strong>继承</strong> Adaptee 并实现 Target</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">语言要求</td>
                <td class="px-4 py-2 border border-slate-200">任何面向对象语言都支持（Go 的接口 + 组合也是如此）</td>
                <td class="px-4 py-2 border border-slate-200">需要多重继承（C++ / Python），TS / Java / C# 只能单继承</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">复用性</td>
                <td class="px-4 py-2 border border-slate-200">可适配 Adaptee 的任意子类，运行时可替换实例</td>
                <td class="px-4 py-2 border border-slate-200">绑定到具体 Adaptee 类及其子类，不够灵活</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">可覆写行为</td>
                <td class="px-4 py-2 border border-slate-200">不能直接 override Adaptee 方法，但可包装/补充</td>
                <td class="px-4 py-2 border border-slate-200">可直接重写 Adaptee 的部分行为（但常是反模式）</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">推荐度</td>
                <td class="px-4 py-2 border border-slate-200 text-emerald-700 font-semibold">✅ 首选（组合优于继承）</td>
                <td class="px-4 py-2 border border-slate-200 text-amber-700">⚠️ 仅特殊场景使用</td> </tr> </tbody> </table> </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">一次请求的完整流程</h3> <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>Client 发起调用</strong>：按 Target 约定的签名调用，例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">gateway.pay({ orderNo, amountYuan })</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>Adapter 收到请求</strong>：它实现了 Target，所以能接住这次调用。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>转换参数 / 调用形式</strong>：字段改名（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">amountYuan</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">totalFee</code>）、单位换算（元 → 分）、回调转 Promise、坐标轴翻转、协议拼接等。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>委托给 Adaptee</strong>：调用旧接口 / SDK 的原始方法，拿到 Adaptee 格式的结果。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600"><strong>转换返回并回传</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ code: "10000", trade_no }</code> 翻译成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ success: true, txId }</code>，Client 全程只看到 Target 类型。</span> </li>
        </ol>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>适配器应该<strong>薄而蠢</strong>——只做「形状转换」。 不要在 Adapter 里偷偷塞重试、限流、业务校验、缓存，那些是装饰者（Decorator）或代理（Proxy）的职责； 一旦适配器开始处理业务规则，它就会变成最难测试、最难替换的「上帝类」。转换逻辑越纯粹，越可以用一个纯函数测试覆盖。</p> </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 Godot+C# / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 判断该不该用适配器，先问一句：<strong>「是不是两个东西都能干活，但接口对不上？」</strong> 如果是，并且至少有一边<strong>改不了 / 不想改 / 不该改</strong>，适配器就是正解。下面按四个领域拆开看。 </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>旧接口响应适配到新模型</strong>：后端 v1 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ret / user_name / create_time</code>，新前端统一使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id / name / createdAt</code>。写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LegacyUserAdapter.toUser()</code> 集中在 API 层翻译，组件和 store 保持干净。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>第三方地图 / 支付 / 埋点 SDK 包装</strong>：高德、腾讯地图的初始化与打点参数完全不同，业务只调用自己定义的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MapProvider.addMarker()</code>；换供应商时只新增一个 Adapter 类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>浏览器 / 运行环境兼容层</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">localStorage</code>、IndexedDB、内存 Map 统一适配成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">KeyValueStore</code>，SSR 与测试环境可无缝替换。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>旧组件 / 老库接入新协议</strong>：老组件只触发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@change(value)</code>，新表单框架需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v-model</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">modelValue</code>，包一个适配组件或 composable 即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Web Stream 与 Node Stream 互通</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadableStream</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node Readable</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AsyncIterable</code> 之间互相适配，让统一的管道代码只认一种流。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>防腐层 ACL</strong>：领域层只定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">interface</code> 端口（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserRepo</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentGateway</code>），在 infra 层用 Adapter 包装遗留数据库、老服务或第三方 API，把外部 DTO 转成领域模型。领域代码零依赖外部协议。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>标准库的 io 抽象</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">strings.Reader</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bytes.Buffer</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bytes.Reader</code> 都是把具体数据适配为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.Reader</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.Copy</code> 只认这个抽象，所以可对接文件、网络、内存、压缩流。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>数据库 / 缓存客户端适配</strong>：业务定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cache.Get(ctx, key) (string, error)</code>，Redis 客户端、内存缓存、单机 map 各自写一个 Adapter，单测可注入内存实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>旧 HTTP / RPC 协议过渡</strong>：新服务用 JSON + 统一响应 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ code, data, message }</code>，老客户端还在调 XML 或字段完全不兼容的 v1 接口，加一个「请求适配层」把老格式转换成新 handler 输入，比维护两套业务实现省得多。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>输入设备适配</strong>：游戏逻辑只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IInputSource { MoveAxis, JumpJustPressed }</code>；键盘、手柄、屏幕虚拟摇杆、AI 自动演示器各写一个 Adapter。玩家换设备、加手柄支持、录回放输入，都不用改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code> 脚本。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>旧存档格式适配</strong>：v1 存档是扁平的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">player_name / hp</code>，v2 改成了嵌套结构和资源路径。加载时先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveV1Adapter.ToV2()</code> 转成当前模型，再走统一的校验逻辑，老玩家存档不会丢。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>平台 / 插件 SDK 统一接口</strong>：Steam 成就、移动端内购、Web 端试玩版的接口完全不同；游戏内只调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IAchievementService.Unlock(id)</code>，每个平台一个 Adapter，移植时只增加适配器。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>新旧渲染 / 音频后端包装</strong>：第三方音频中间件或自研 ECS 接口与 Godot 原生 API 形状不一致时，用适配器把「播放、暂停、淡出」统一成项目内的音频服务接口。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程与生活</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>Type-C 转 HDMI / 转 USB-A</strong>：接口形状转换，不改变信号内容；同一个转接头可服务多种设备。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>数据导入管道</strong>：运营给的是 CSV / Excel，系统内部要的是 JSON 领域对象；导入模块写一个「表格行 → 领域对象」适配器，校验逻辑和业务逻辑保持分离。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>系统集成 / 中间件</strong>：老 ERP 用 SOAP，新中台用 REST；集成层做协议转换，而不是让业务代码直接调 SOAP。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">📋 何时用 / 何时别用 / 常见误用</h3> <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">判断维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">具体说明</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">✅ 何时用</td>
                <td class="px-4 py-2 border border-slate-200"> ① 想复用现有类，但它的接口与客户端期望不符；<br/> ② 需要接入无法修改源码的第三方 SDK / 遗留系统 / 平台插件；<br/> ③ 需要让多个不兼容的实现（多家支付、多种地图、多种数据源）对外呈现<strong>同一套接口</strong>；<br/> ④ 新旧接口并存过渡期，需要一边保兼容一边迁移；<br/> ⑤ 接口差异需要被隔离，避免污染业务层（防腐层）。 </td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">❌ 何时别用</td>
                <td class="px-4 py-2 border border-slate-200"> ① 双方接口本来就一致，直接调用即可，加 Adapter 只是多一层无意义转发；<br/> ② 差异其实来自你<strong>自己的代码设计不合理</strong>（能统一接口就该直接统一，适配器只是延迟问题）；<br/> ③ 需求是「动态增加功能」而不是「转换接口」→ 用装饰者；<br/> ④ 需求是「控制访问 / 延迟加载 / 权限」→ 用代理；<br/> ⑤ 需求是「把一堆子系统简化成一个入口」→ 用外观；<br/> ⑥ 性能极敏感的每帧热路径，且接口已经是同一个（别为了形式统一凭空包一层分配对象）。 </td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">⚠️ 常见误用</td>
                <td class="px-4 py-2 border border-slate-200"> ① 把业务规则、重试、鉴权、缓存塞进 Adapter，导致它变成「什么都管」的上帝类；<br/> ② 客户端仍然直接用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if</code> 判断字段格式，适配没有收敛到同一个入口；<br/> ③ 为同一套 Adaptee 复制出多个几乎一样的 Adapter（缺少参数化或基类）；<br/> ④ 用 Adapter 掩盖本应修复的接口设计，越包越厚，调用链难追踪；<br/> ⑤ Adapter 里混用「静默兜底」：字段缺失就悄悄返回默认值，线上问题被吞掉。 </td>
              </tr> </tbody> </table> </div> <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 与装饰者 / 代理 / 外观模式的区别</h3>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心目的</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口关系</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否新增行为</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th> </tr> </thead> <tbody class="text-slate-600">
              <tr class="bg-cyan-50/40"> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">适配器 Adapter</td>
                <td class="px-4 py-2 border border-slate-200">让不兼容接口协作</td>
                <td class="px-4 py-2 border border-slate-200">实现 Target，<strong>转换</strong> Adaptee 接口</td>
                <td class="px-4 py-2 border border-slate-200">否（只翻译，不增强）</td>
                <td class="px-4 py-2 border border-slate-200">旧 API 接入、第三方 SDK 包装、ACL</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">装饰者 Decorator</td>
                <td class="px-4 py-2 border border-slate-200">动态叠加职责</td>
                <td class="px-4 py-2 border border-slate-200">与组件<strong>实现同一接口</strong>，持有并委托</td>
                <td class="px-4 py-2 border border-slate-200">是（委托前后增加行为）</td>
                <td class="px-4 py-2 border border-slate-200">日志 / 缓存 / 重试 / 咖啡加料 / 角色 buff</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">代理 Proxy</td>
                <td class="px-4 py-2 border border-slate-200">控制对对象的访问</td>
                <td class="px-4 py-2 border border-slate-200">与目标<strong>实现同一接口</strong></td>
                <td class="px-4 py-2 border border-slate-200">通常否，重点是访问控制（可能延迟创建）</td>
                <td class="px-4 py-2 border border-slate-200">权限校验、懒加载、远程代理、虚拟代理</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">外观 Facade</td>
                <td class="px-4 py-2 border border-slate-200">简化复杂子系统</td>
                <td class="px-4 py-2 border border-slate-200"><strong>定义新的简化接口</strong>，背后协调多个对象</td>
                <td class="px-4 py-2 border border-slate-200">否（是编排，不是单对象包装）</td>
                <td class="px-4 py-2 border border-slate-200">一键下单、启动流程封装、SDK 聚合</td> </tr> </tbody> </table> </div>
        <p class="text-slate-600 mb-4 leading-relaxed"> 一句话记忆：<strong>适配器改「接口形状」，装饰者加「额外行为」，代理控「访问权限」，外观做「入口合并」</strong>。 实际项目里它们经常组合：用适配器包住第三方 SDK，再用装饰者给这个适配器加日志、重试和缓存。 </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：适配器不是「垃圾站」</strong><br/> 如果旧接口有 30 个字段，而新模型只需要其中 3 个，适配器应该明确只翻译这 3 个，并对缺失字段给出清晰的错误或默认值策略， <strong>不要</strong>把整个旧对象原样塞进一个新类型里（那只是换了个名字）。 另外，当旧接口的语义与新接口根本不同（不只是形状不同）时，说明需要的是业务层重写，而不是加一个 Adapter。 </p> </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让适配器<strong>集中在边界层</strong>（API client、infra / acl 包、输入服务层）， 并对外只暴露领域接口。为每个 Adapter 写一份「形状转换」的单元测试，输入一条真实旧数据、断言输出新模型——这类测试又快又能挡住第三方升级带来的灰犀牛。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>小项目 / 单一数据源时，一个<strong>适配函数</strong>（<code class="bg-blue-100 px-1 rounded text-xs font-mono">adaptUser(raw): User</code>）往往比类更轻、更好测； 当出现「两家以上实现并存」「需要运行时切换」「需要 mock 替换」时，再升级为接口 + 多个 Adapter 类，循序渐进，避免一上来就 UML 满天飞。</p> </aside>
      </section>
      <!-- 4. 动画一：插头插座适配 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：未适配失败 vs 接入 Adapter 成功
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> Client 只会按标准接口 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">request(payload)</code> 发请求，而右边的旧系统只认识 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">legacyCall(raw)</code>。 先在「未适配」模式下点发送：请求直冲旧接口，因为方法不存在而<strong class="text-red-600">红色失败</strong>； 再切到「已适配」模式：请求先进入中间 Adapter 完成形状转换，再调用旧接口并<strong class="text-emerald-600">绿色成功</strong>返回统一响应。 </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <!-- 状态栏 -->
          <div class="flex flex-wrap items-center gap-2 mb-4 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2.5 py-1 rounded-full">🔌 模式：{{ plugAdapted ? '已适配' : '未适配' }}</span> <span :class="[
              'px-2.5 py-1 rounded-full font-mono transition-all duration-500',
              plugFailed ? 'bg-red-100 text-red-700' : plugSuccess ? 'bg-emerald-100 text-emerald-700' : 'bg-cyan-50 text-cyan-700'
            ]">{{ plugStatusText }}</span>
            <span class="bg-white text-slate-500 px-2.5 py-1 rounded-full border border-slate-200">📨 传输进度 {{ Math.round(plugPos) }}%</span> </div>
          <!-- 节点与连线 -->
          <div class="flex items-stretch gap-2 mb-4">
            <!-- Client -->
            <div :class="[
              'flex-1 min-w-0 rounded-xl border-2 px-3 py-3 text-center transition-all duration-500',
              clientActive ? 'border-cyan-400 bg-cyan-50 shadow-lg scale-105' : 'border-slate-200 bg-white'
            ]"> <div class="text-2xl mb-1">🧑‍💻</div> <p class="text-xs font-semibold text-slate-800">Client</p>
              <p class="text-[10px] font-mono text-cyan-700 mt-1 break-all">request(payload)</p> <p class="text-[10px] text-slate-400 mt-1">只认标准接口</p>
            </div>
            <!-- 连接 1 -->
            <div class="flex flex-col items-center justify-center shrink-0 w-10 text-center">
              <span class="text-lg transition-all duration-500" :class="clientActive ? 'text-cyan-500' : 'text-slate-300'">→</span>
              <span class="text-[9px] mt-1 px-1 rounded" :class="!plugAdapted && plugRunning ? 'bg-red-100 text-red-600' : 'bg-slate-100 text-slate-500'">
                {{ !plugAdapted && plugRunning ? '直连 ✗' : '标准 ✓' }}
              </span> </div>
            <!-- Adapter -->
            <div v-if="plugAdapted" :class="[
              'flex-1 min-w-0 rounded-xl border-2 px-3 py-3 text-center transition-all duration-500',
              adapterActive ? 'border-fuchsia-400 bg-fuchsia-50 shadow-lg scale-105' : 'border-fuchsia-200 bg-white'
            ]"> <div class="text-2xl mb-1">🔌</div> <p class="text-xs font-semibold text-fuchsia-700">Adapter</p>
              <p class="text-[10px] font-mono text-fuchsia-600 mt-1 break-all">request() → legacyCall()</p>
              <p class="text-[10px] text-slate-400 mt-1">转换参数与返回</p> </div>
            <div v-else class="flex-1 min-w-0 rounded-xl border-2 border-dashed border-red-300 bg-red-50/50 px-3 py-3 text-center">
              <div class="text-2xl mb-1 opacity-60">🚫</div> <p class="text-xs font-semibold text-red-500">未接入 Adapter</p>
              <p class="text-[10px] text-red-400 mt-1">两端接口对不上</p> </div>
            <!-- 连接 2 -->
            <div class="flex flex-col items-center justify-center shrink-0 w-10 text-center">
              <span class="text-lg transition-all duration-500" :class="adapteeActive ? (plugFailed ? 'text-red-500' : plugSuccess ? 'text-emerald-500' : 'text-amber-500') : 'text-slate-300'">→</span>
              <span class="text-[9px] mt-1 px-1 rounded" :class="plugFailed && adapteeActive ? 'bg-red-100 text-red-600' : 'bg-slate-100 text-slate-500'">
                {{ plugAdapted ? '已转换 ✓' : '不兼容 ✗' }}
              </span> </div>
            <!-- Adaptee -->
            <div :class="[
              'flex-1 min-w-0 rounded-xl border-2 px-3 py-3 text-center transition-all duration-500',
              adapteeActive && plugFailed ? 'border-red-400 bg-red-50 shadow-lg scale-105' :
              adapteeActive && plugSuccess ? 'border-emerald-400 bg-emerald-50 shadow-lg scale-105' :
              adapteeActive ? 'border-amber-400 bg-amber-50 shadow-lg scale-105' : 'border-amber-200 bg-white'
            ]"> <div class="text-2xl mb-1">🗄️</div> <p class="text-xs font-semibold text-amber-700">Adaptee（旧接口）</p>
              <p class="text-[10px] font-mono text-amber-600 mt-1 break-all">legacyCall(raw)</p>
              <p class="text-[10px] text-slate-400 mt-1">{{ plugFailed && adapteeActive ? '没有 request() 方法' : plugSuccess ? '调用成功' : '形状不同' }}</p>
            </div> </div>
          <!-- 请求包轨道 -->
          <div class="relative h-11 bg-slate-200/80 rounded-full mb-4 overflow-visible">
            <div class="absolute inset-0 flex items-center justify-between px-4 text-[10px] font-mono text-slate-400 pointer-events-none">
              <span>Client</span> <span>Adapter</span> <span>Adaptee</span> </div> <div :class="[
              'absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-8 h-8 rounded-full flex items-center justify-center text-sm shadow-lg transition-all duration-500 ease-out',
              plugPacketClass
            ]" :style="{ left: plugPos + '%' }">
              📨
            </div> </div>
          <!-- 控制按钮 -->
          <div class="flex flex-wrap items-center gap-2 mb-4"> <div class="flex rounded-lg overflow-hidden border border-slate-200 bg-white"> <button
                @click="setPlugMode(false)"
                :class="[
                  'px-3 py-1.5 text-xs font-medium transition-all duration-150 active:scale-95',
                  !plugAdapted ? 'bg-red-500 text-white' : 'text-slate-600 hover:bg-slate-50'
                ]">未适配</button> <button
                @click="setPlugMode(true)"
                :class="[
                  'px-3 py-1.5 text-xs font-medium transition-all duration-150 active:scale-95',
                  plugAdapted ? 'bg-emerald-500 text-white' : 'text-slate-600 hover:bg-slate-50'
                ]">已适配（接 Adapter）</button> </div> <button
              @click="runPlug"
              :disabled="plugRunning"
              class="px-4 py-1.5 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 disabled:opacity-40 active:scale-95 transition-all duration-150">▶ 发送请求</button>
            <button
              @click="resetPlug"
              class="px-4 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
          </div>
          <!-- 调用日志 -->
          <div class="bg-slate-900 rounded-xl p-3 min-h-[88px]"> <p class="text-[10px] text-slate-400 mb-1 font-mono">// 调用轨迹</p>
            <p v-if="plugLog.length === 0" class="text-xs text-slate-500 font-mono">点击「发送请求」开始演示……</p>
            <TransitionGroup name="log" tag="div" class="space-y-1">
              <p v-for="(line, i) in plugLog" :key="line + i" :class="[ 'text-xs font-mono leading-relaxed transition-all duration-300', line.startsWith('❌') || line.includes('TypeError') ? 'text-red-400' : line.includes('成功') || line.includes('统一') ? 'text-emerald-400' : line.includes('Adapter') ? 'text-fuchsia-300' : 'text-cyan-300' ]">{{ line }}</p>
            </TransitionGroup> </div> </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 这就是「国标插头出国」的完整过程：<strong>未适配</strong>时三扁插头直接怼进欧标圆孔——物理上不匹配（红色失败）； <strong>接入转换插头</strong>后，电还是那度电、电压还是那个电压，但插脚形状被转成了圆头，于是成功通电（绿色成功）。 转换插头没有「发电」，它只负责把「接口形状」翻译过去——这正是 Adapter 不做业务、只做转换的边界。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：动画里 Adapter 做的是「双向翻译」</strong><br/> 请求方向：把客户端标准参数转成旧接口需要的形式；返回方向：把旧接口的原始响应转回客户端统一的响应结构。 很多实现只做了「入参转换」忘了「出参转换」，结果调用能跑但返回类型错位，类型检查形同虚设——这在前端类型 TS 里尤其常见。 </p> </aside>
      </section>
      <!-- 5. 动画二：多适配器切换 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：多适配器切换——统一 pay() 对接支付 A / B SDK
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 业务层只认统一接口 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentGateway.pay({ amountYuan, orderNo })</code>。 切换「支付 A SDK」或「支付 B SDK」时，<strong>客户端一行代码都不改</strong>，只是换了一个 Adapter： A 适配器把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pay()</code> 转成回调风格的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">submitOrder()</code>，B 适配器转成三参数的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createCharge()</code>， 最后都把各自原始返回统一成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentResult</code>。 </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <!-- 状态 -->
          <div class="flex flex-wrap items-center gap-2 mb-4 text-xs">
            <span class="bg-fuchsia-100 text-fuchsia-700 px-2.5 py-1 rounded-full">当前供应商：{{ payInfo.name }}</span> <span :class="[
              'px-2.5 py-1 rounded-full font-mono transition-all duration-500',
              payStage === 'result' ? 'bg-emerald-100 text-emerald-700' :
              payStage === 'idle' ? 'bg-slate-200 text-slate-600' : 'bg-cyan-100 text-cyan-700'
            ]">{{ payStatusText }}</span>
            <span class="bg-white text-slate-500 px-2.5 py-1 rounded-full border border-slate-200">已实现 {{ payInfo.adapter }}</span> </div>
          <!-- 供应商切换 -->
          <div class="flex flex-wrap gap-2 mb-4"> <button
              @click="selectProvider('alipay')"
              :class="[
                'px-3 py-2 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95',
                payProvider === 'alipay' ? 'bg-cyan-500 text-white border-cyan-500 shadow' : 'bg-white text-slate-600 border-slate-200 hover:border-cyan-300'
              ]">🅰️ 支付 A SDK（回调 / 分）</button> <button
              @click="selectProvider('wechat')"
              :class="[
                'px-3 py-2 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95',
                payProvider === 'wechat' ? 'bg-cyan-500 text-white border-cyan-500 shadow' : 'bg-white text-slate-600 border-slate-200 hover:border-cyan-300'
              ]">🅱️ 支付 B SDK（Promise / 位置参数）</button> </div>
          <!-- 4 步流水线 -->
          <div class="flex items-stretch gap-2 mb-4"> <div :class="[
              'flex-1 min-w-0 rounded-xl border-2 p-3 transition-all duration-500',
              payStageIndex === 0 ? 'border-cyan-400 bg-cyan-50 shadow-lg scale-105' : payStageIndex > 0 ? 'border-cyan-200 bg-white' : 'border-slate-200 bg-white opacity-70'
            ]"> <p class="text-[10px] text-slate-400 mb-1">① 客户端统一调用</p>
              <p class="text-xs font-semibold text-slate-800 mb-1">Client → PaymentGateway</p>
              <p class="text-[10px] font-mono text-cyan-700 break-all leading-relaxed">{{ payInfo.unifiedCall }}</p> </div>
            <div class="flex items-center text-slate-300 shrink-0">→</div> <div :class="[
              'flex-1 min-w-0 rounded-xl border-2 p-3 transition-all duration-500',
              payStageIndex === 1 ? 'border-fuchsia-400 bg-fuchsia-50 shadow-lg scale-105' : payStageIndex > 1 ? 'border-fuchsia-200 bg-white' : 'border-slate-200 bg-white opacity-70'
            ]"> <p class="text-[10px] text-slate-400 mb-1">② Adapter 翻译</p>
              <p class="text-xs font-semibold text-fuchsia-700 mb-1">{{ payInfo.adapter }}</p>
              <p class="text-[10px] font-mono text-fuchsia-600 break-all leading-relaxed">{{ payInfo.call }}</p> </div>
            <div class="flex items-center text-slate-300 shrink-0">→</div> <div :class="[
              'flex-1 min-w-0 rounded-xl border-2 p-3 transition-all duration-500',
              payStageIndex === 2 ? 'border-amber-400 bg-amber-50 shadow-lg scale-105' : payStageIndex > 2 ? 'border-amber-200 bg-white' : 'border-slate-200 bg-white opacity-70'
            ]"> <p class="text-[10px] text-slate-400 mb-1">③ 第三方 SDK 执行</p>
              <p class="text-xs font-semibold text-amber-700 mb-1">{{ payInfo.sdkClass }}</p>
              <p class="text-[10px] font-mono text-amber-600 break-all leading-relaxed">{{ payInfo.sdkLine }}</p> </div>
            <div class="flex items-center text-slate-300 shrink-0">→</div> <div :class="[
              'flex-1 min-w-0 rounded-xl border-2 p-3 transition-all duration-500',
              payStageIndex === 3 ? 'border-emerald-400 bg-emerald-50 shadow-lg scale-105' : 'border-slate-200 bg-white opacity-70'
            ]"> <p class="text-[10px] text-slate-400 mb-1">④ 统一返回</p> <p class="text-xs font-semibold text-emerald-700 mb-1">PaymentResult</p>
              <p class="text-[10px] font-mono text-emerald-600 break-all leading-relaxed">{{ payInfo.mapped }}</p> </div> </div>
          <!-- 转换对照 -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-4"> <div class="bg-white rounded-lg border border-slate-200 p-3">
              <p class="text-[10px] text-slate-400 mb-1 font-mono">// 客户端看到的世界（永远不变）</p>
              <p class="text-xs font-mono text-cyan-700 break-all">interface PaymentGateway</p>
              <p class="text-xs font-mono text-slate-700 break-all">pay(req: PaymentRequest): Promise&lt;PaymentResult&gt;</p> </div>
            <div class="bg-white rounded-lg border border-fuchsia-200 p-3 transition-all duration-500" :class="payStageIndex === 1 ? 'ring-2 ring-fuchsia-300' : ''">
              <p class="text-[10px] text-slate-400 mb-1 font-mono">// 当前 Adapter 的翻译动作</p>
              <p class="text-xs font-mono text-fuchsia-700 break-all">{{ payInfo.adapterNote }}</p>
              <p class="text-xs font-mono text-slate-700 break-all">{{ payInfo.translateNote }}</p> </div> </div>
          <!-- 控制按钮 -->
          <div class="flex flex-wrap items-center gap-2"> <button
              @click="runPay"
              :disabled="payRunning"
              class="px-4 py-2 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 disabled:opacity-40 active:scale-95 transition-all duration-150">▶ 发起支付</button>
            <button
              @click="resetPay"
              class="px-4 py-2 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span class="text-[11px] text-slate-400 ml-auto">切换供应商会自动重置，方便对比两个 Adapter 的差异</span> </div> </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 这就是 Go 里最经典的「接口 + 多实现」写法：定义一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type PaymentGateway interface { Pay(ctx context.Context, req PaymentRequest) (PaymentResult, error) }</code>， 分别写 <code class="bg-teal-100 px-1 rounded text-xs font-mono">AlipayAdapter</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">WechatAdapter</code> 实现它，在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main</code> 或依赖注入处选择注入哪一个。 业务代码只持有接口，测试时还能塞一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">FakeGateway</code>——切换实现零成本，这就是面向接口编程的收益。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在真实项目里，供应商切换通常由配置或用户支付方式决定： <code class="bg-blue-100 px-1 rounded text-xs font-mono">const gateway = provider === 'alipay' ? new AlipayAdapter(aliSdk) : new WechatAdapter(wxSdk)</code>。 注意 Adapter 只负责「翻译调用」，订单状态机、幂等、对账这些属于业务编排，应该放在 service 层，而不是塞进某个支付 Adapter 里。</p> </aside>
      </section>
      <!-- 6. 实现代码：对象适配器 vs 类适配器 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：对象适配器 vs 类适配器（TypeScript）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 先看最纯粹的结构示例：客户端只认识 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MediaPlayer</code>，旧播放器只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">playLegacyFormat()</code>。 下面同时给出<strong>对象适配器（组合）</strong>和<strong>类适配器（继承）</strong>两种写法，它们的客户端调用完全相同， 但内部耦合方式不同。 </p>
        <div class="mb-4"> <Code language="ts" :code="objectVsClassAdapterCode" title="adapter-basic.ts（对象适配器 + 类适配器）" /> </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行结果（两种适配器对外表现一致）：</p> <div class="mb-4">
          <Code language="bash" :code="basicAdapterOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象适配器的关键在「组合」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">constructor(private legacy: LegacyPlayer)</code> 把 Adaptee 当作成员持有，运行时可以传入任意子类或 mock，测试非常方便。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类适配器的关键在「继承」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">extends LegacyPlayer implements MediaPlayer</code>，它既是 Adaptee 又是 Target，无需额外对象；代价是只能适配这一个具体类，而且 TS/Java/C# 都是单继承，很难同时适配多个类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>现代 TS / Go 几乎都选对象适配器</strong>：Go 没有继承，只有结构体嵌入与接口组合；TS 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">implements</code> 也天然鼓励组合。类适配器在 C++ 多继承里才比较常见。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>客户端不需要 new Adaptee</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">startPlayback(player: MediaPlayer)</code> 只接收 Target 类型，调用方（组装根）负责把 Adapter 和 Adaptee 拼起来。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> React 生态里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">function toReactComponent(legacyWidget)</code>、Vue 里把 jQuery 插件包成组件， 都是对象适配器：不修改旧插件，用一个新组件持有旧插件实例，把 props / 事件翻译成旧 API 调用。 <code class="bg-purple-100 px-1 rounded text-xs font-mono">class X extends LegacyWidget</code> 则像类适配器——继承旧类再补上新接口，通常只在旧类专门为你预留扩展点时使用。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：类适配器容易「继承错东西」</strong><br/> 类适配器继承了 Adaptee 的全部公开方法，客户端如果拿到具体类型就可能绕过 Target 直接调旧方法，接口边界形同虚设。 另外，当 Adaptee 有状态或带资源（连接、文件句柄）时，继承会让生命周期更难控制。 除非你明确需要「复用 Adaptee 的受保护成员」或语言没有组合习惯，否则优先用对象适配器。 </p> </aside>
      </section>
      <!-- 7. 前端实战 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          前端实战：旧 API 响应适配新模型 + 第三方 SDK 包装
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 真实前端项目里，适配器最常见的两个落点：<strong>① 接口响应 → 前端模型</strong>，<strong>② 第三方 SDK → 项目统一接口</strong>。 下面两个例子都可以直接放进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">src/api/adapters/</code> 目录里使用。 </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">场景 A：旧接口返回适配成新前端模型</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 旧接口使用下划线字段、Unix 秒时间戳和数字状态码 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ret</code>， 而组件与 Pinia store 统一使用 camelCase、ISO 时间和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">User</code> 模型。 与其在几十个组件里散落 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">row.user_name</code>，不如在 API 边界做一次集中适配。 </p>
        <div class="mb-4"> <Code language="ts" :code="legacyUserAdapterCode" title="src/api/adapters/legacyUserAdapter.ts" /> </div>
        <div class="mb-4"> <Code language="bash" :code="legacyUserOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>转换入口只有一处</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LegacyUserAdapter.toUser()</code> 统一处理状态码、字段重命名、空值默认值和单位换算（秒 → 毫秒 → ISO）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>旧接口失败也要翻译成统一错误</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ret !== 0</code> 时抛出带业务信息的 Error，让上层只用一种错误处理方式。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>渐进迁移友好</strong>：等后端彻底升级到 v2 后，只需让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fetchUser()</code> 不再调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LegacyUserAdapter</code>，组件与 store 零改动。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">场景 B：多家支付 SDK 包装成统一 PaymentGateway</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 两个第三方 SDK 的风格天差地别：A 是<strong>回调式</strong>、金额单位是<strong>分</strong>、成功标志是字符串 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"10000"</code>； B 是 <strong>Promise</strong>、位置参数、成功标志是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"ok"</code>。 用两个 Adapter 把它们统一成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentGateway</code>，结算页只写一次调用逻辑。 </p>
        <div class="mb-4"> <Code language="ts" :code="paymentGatewayAdapterCode" title="src/api/adapters/paymentAdapter.ts" /> </div>
        <div class="mb-4"> <Code language="bash" :code="paymentAdapterOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>回调 → Promise 是典型的适配器工作</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PayAAdapter.pay()</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Promise</code> 包住回调式 SDK，业务层就能统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await gateway.pay()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>单位换算放在适配器边界</strong>：业务传「元」，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.round(amountYuan * 100)</code> 只在 Adapter 里做一次，避免每个页面各自 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">* 100</code> 导致有的地方漏乘。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>统一结果结构</strong>：无论哪家 SDK，调用方拿到的都是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ success, txId, provider }</code>，展示层不用写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (provider === 'a')</code> 解析字段。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把适配器看作「<strong>系统边界上的翻译官</strong>」，并给它写测试。 例如断言 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">LegacyUserAdapter.toUser(raw)</code> 对空头像、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">ret !== 0</code> 的处理； 这样第三方接口或老接口一旦变更，测试会第一时间告诉你「翻译规则过时了」，而不是等线上页面显示 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">undefined</code>。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果只是给单个请求加 <code class="bg-blue-100 px-1 rounded text-xs font-mono">fetch()</code> 前后打日志、重试、超时，别用适配器——那属于<strong>装饰者</strong>： 接口不变，只是在调用前后加行为。区分要点很简单：<strong>「输入输出形状变了吗？」</strong>变了才是 Adapter；形状没变只是多了前后逻辑，是 Decorator。</p> </aside>
      </section>
      <!-- 8. Go 后端 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          后端·Go：io 流抽象与 ACL 防腐层适配
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> Go 没有继承，讲适配器反而更本质：<strong>「定义一个小接口 → 为各种不兼容实现写适配器」</strong>。 Go 社区有句口头禅「accept interfaces, return structs」，其核心收益之一就是适配器随处可见且零仪式感—— 只要方法签名对上了，任何类型都自动实现了接口，必要时再加一层薄薄的 wrapper 做翻译。 </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">例子 1：领域端口 + 遗留系统适配器（ACL）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 领域层只定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserRepo</code> 端口和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserDTO</code> 模型， 底层是遗留系统的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LegacyClient.QueryUser(uid)</code> 和它自己的字段（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Uid / NickName</code>）。 适配器负责把遗留模型翻译成领域模型，业务函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">welcome</code> 完全不知道遗留系统的存在。 </p>
        <div class="mb-4"> <Code language="go" :code="goAclAdapterCode" title="acl_adapter.go（完整可运行）" /> </div> <div class="mb-4">
          <Code language="bash" :code="goAclOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>依赖方向被翻转</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserRepo</code> 定义在业务侧，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LegacyRepoAdapter</code> 在基础设施侧实现它；业务不 import 遗留包，遗留协议变更不会波及领域逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>测试极简</strong>：写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fakeRepo</code> 返回固定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserDTO</code> 即可测试 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">welcome</code>，不需要起遗留系统。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>错误也要翻译</strong>：真实项目里遗留系统的错误码（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-1001</code>）应在 Adapter 里映射成领域错误（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ErrNotFound</code>），避免错误码泄漏到上层。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">例子 2：io.Reader / io.Writer —— 标准库级别的适配器</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> Go 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io</code> 包是适配器思想最漂亮的应用： <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">strings.NewReader</code> 把字符串适配成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.Reader</code>， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bytes.Buffer</code> 把内存缓冲适配成 Reader 和 Writer， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">gzip.NewWriter</code> 把任意 Writer 适配成「写入前自动压缩」的 Writer， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.TeeReader</code> 把 Reader 适配成「边读边抄一份」的 Reader。 </p>
        <div class="mb-4"> <Code language="go" :code="goIoAdapterCode" title="io_adapter.go（完整可运行）" /> </div> <div class="mb-4">
          <Code language="bash" :code="goIoOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>适配器可以无限套娃</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">strings.Reader → TeeReader → io.ReadAll</code>，每一层都只实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Read</code>，组合出「读取同时旁路记录」的能力。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>gzip.Writer 不是改接口而是改行为</strong>：它同样接收 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.Writer</code>、仍然是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.Writer</code>，写进去的数据会自动压缩——这一点其实更接近<strong>装饰者</strong>。标准库经常把适配器与装饰者混在一起用，按「接口变没变」来区分即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>HTTP 场景的常见组合</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.MaxBytesReader(w, r.Body, n)</code> 把请求体适配成带容量限制的 Reader；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">multipart.Reader</code> 把 multipart 请求体适配成按 part 逐个读取的接口，都是同一思路。</span></li>
        </ul> <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">标准库适配器</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">把什么适配成什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-teal-700">strings.NewReader</td>
                <td class="px-4 py-2 border border-slate-200">字符串 → io.Reader</td> <td class="px-4 py-2 border border-slate-200">单测构造请求体、无需落盘</td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-teal-700">bytes.Buffer</td>
                <td class="px-4 py-2 border border-slate-200">内存缓冲 → io.Reader / io.Writer</td>
                <td class="px-4 py-2 border border-slate-200">压缩到内存、测试捕获输出</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-teal-700">gzip.NewWriter</td>
                <td class="px-4 py-2 border border-slate-200">任意 io.Writer → 自动压缩的 io.Writer</td>
                <td class="px-4 py-2 border border-slate-200">写 gzip 文件 / HTTP 响应压缩</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-teal-700">io.TeeReader</td>
                <td class="px-4 py-2 border border-slate-200">io.Reader → 读取时顺带写入另一 Writer 的 Reader</td>
                <td class="px-4 py-2 border border-slate-200">审计、日志、缓存原响应</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-teal-700">http.MaxBytesReader</td>
                <td class="px-4 py-2 border border-slate-200">r.Body → 带大小上限的 io.ReadCloser</td>
                <td class="px-4 py-2 border border-slate-200">防止超大请求体耗尽内存</td> </tr> </tbody> </table> </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 如果你写过数据库 <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql/driver</code>，会发现 <code class="bg-teal-100 px-1 rounded text-xs font-mono">driver.Rows</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">driver.Connector</code> 也是适配器协议： 不同数据库驱动把各自协议适配成统一 driver 接口，<code class="bg-teal-100 px-1 rounded text-xs font-mono">sql.DB</code> 只面向接口。理解了这个模式，再看各种 <code class="bg-teal-100 px-1 rounded text-xs font-mono">xxxStore</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">xxxClient</code> 就会很自然。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：Go 接口别定义在使用方之外</strong><br/> 把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">UserRepo</code> 定义在业务包（使用方），而不是提前塞进一个大而全的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">model</code> 包让所有实现去对齐。 Go 的接口是隐式的，适配器本身只是「满足接口的薄包装」；如果接口定义得太大（十几个方法），适配器会变得臃肿——按使用方需求拆小接口， <strong>需要几个方法就定义几个方法</strong>，剩下的用组合拼。 </p> </aside>
      </section>
      <!-- 9. 游戏开发 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          游戏开发（Godot + C#）：输入设备与旧存档适配
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 游戏项目里适配器模式出现频率很高：输入设备五花八门、老存档要兼容、平台 SDK 各搞各的。 核心原则和前面一样——<strong>玩法脚本面向统一的「端口」编程</strong>，把平台差异关在适配器里。 </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">场景 A：不同输入设备统一成 IInputSource</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 游戏逻辑只关心「移动向量 + 是否刚按下跳跃」。键盘用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.GetAxis</code>， 旧版触摸摇杆则是两个独立方法且 Y 轴朝下。为摇杆写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TouchInputAdapter</code>， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code> 只需要注入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IInputSource</code>。 </p>
        <div class="mb-4"> <Code language="csharp" :code="godotInputAdapterCode" title="InputAdapters.cs（Godot 4 C#）" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>玩家控制脚本零设备分支</strong>：没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (isMobile)</code>，也没有直接读 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input</code> 单例；换设备只是换一个注入的适配器实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坐标轴翻转在边界完成</strong>：屏幕坐标 Y 向下、游戏世界 Y 向上，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TouchInputAdapter</code> 里统一取反，游戏逻辑永远拿到「右为正、上为正」的向量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>额外收益：输入回放 / 自动演示</strong>：再写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReplayInputAdapter</code> 从录像读输入，就能做回放系统或自动跑测试，玩法代码无需知道输入来自哪里。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">场景 B：旧存档 v1 → 当前模型 v2</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 老玩家存档里是扁平的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">player_name</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hp</code> 等字段， 新版本改成了属性命名和嵌套结构。加载入口先按版本分派，v1 数据交给适配器转换，再进入统一的校验/加载流程——不写两套加载逻辑。 </p>
        <div class="mb-4"> <Code language="csharp" :code="godotSaveAdapterCode" title="SaveV1Adapter.cs（旧存档适配）" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适配器是纯函数式的</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToV2(SaveV1 old)</code> 无副作用、易单测；旧字段缺失、默认值、版本号补齐都在这里明确处理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>版本分派放在入口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveLoader</code> 读文件头版本号，v1 走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveV1Adapter</code>，v2 直接反序列化，之后统一走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Validate(SaveData)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>平台 SDK 同理</strong>：Steam 成就、移动端 Game Center、Web 平台存档，各自一个 Adapter 实现项目里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IPlatformService</code>，发布到不同平台只替换组装处。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> Godot 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">IInputSource</code> 和前端里把不同来源的键盘/触摸/手柄事件统一成同一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useControls()</code> 返回值是一回事； <code class="bg-purple-100 px-1 rounded text-xs font-mono">SaveV1Adapter.ToV2</code> 也像前端做埋点/用户数据迁移时写的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">migrateUserV1toV2(data)</code>—— 旧数据不可控，但入口可以统一。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：适配器不要每帧 new</strong><br/> 游戏逻辑里输入适配器如果每帧都在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new TouchInputAdapter(...)</code>， 会在 C# 托管堆上不断制造垃圾（GC 尖峰）。适配器应是<strong>启动时创建一次、长期持有</strong>的轻量对象， 内部尽量减少分配（返回 struct 或直接读字段），这和在 Go 里提前把 adapter 在启动时组装好是同一个工程习惯。 </p> </aside>
      </section>
      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与规避方式
        </h2> <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-44">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">只适配入参，忘了出参</td>
                <td class="px-4 py-2 border border-slate-200">调用成功但返回字段还是旧格式，上层拿到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">undefined</code></td>
                <td class="px-4 py-2 border border-slate-200">Adapter 同时负责「入参翻译 + 返回值翻译 + 错误翻译」三件事</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">在适配器里写业务逻辑</td>
                <td class="px-4 py-2 border border-slate-200">重试、校验、限流、缓存全挤在一起，难测试、难复用、职责膨胀</td>
                <td class="px-4 py-2 border border-slate-200">Adapter 只做形状转换；增强行为用装饰者/代理，业务编排放 service</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">业务代码到处 if 判断格式</td>
                <td class="px-4 py-2 border border-slate-200">每个页面都散落 <code class="bg-slate-100 px-1 rounded text-xs font-mono">row.user_name ?? row.name</code>，改一处漏十处</td>
                <td class="px-4 py-2 border border-slate-200">统一收敛到 API 边界的 Adapter，上层只认一种模型</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">接口不兼容却不提取 Target</td>
                <td class="px-4 py-2 border border-slate-200">客户端直接依赖多个 SDK 类型，切换供应商要改业务代码</td>
                <td class="px-4 py-2 border border-slate-200">先在业务侧定义最小 Target 接口，再为每个实现写 Adapter</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">静默吞掉异常 / 字段缺失</td>
                <td class="px-4 py-2 border border-slate-200">旧接口返回错误码时仍返回「空用户」，线上问题被掩盖</td>
                <td class="px-4 py-2 border border-slate-200">显式映射错误为统一异常/错误类型；默认值要有明确业务依据</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">同一 Adaptee 复制多个 Adapter</td>
                <td class="px-4 py-2 border border-slate-200">功能相似但细微差别，修复一个漏另一个</td>
                <td class="px-4 py-2 border border-slate-200">参数化配置或抽出公共基类，只保留真正不同的转换点</td> </tr> </tbody> </table> </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：类型断言「糊弄」也是适配器误用</strong><br/> 在 TS 里写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">raw as unknown as User</code>，或在 Go 里靠 <code class="bg-amber-100 px-1 rounded text-xs font-mono">map[string]any</code> 硬转字段名， 本质是「<strong>没有写适配器，只是让编译器闭嘴</strong>」。字段一旦改名，类型断言不会报错，运行时才爆炸。 真正的适配器应该逐字段、显式地构造目标对象——虽然啰嗦，但转换规则一目了然，也能写测试锁住它。 </p> </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 很多项目把「适配」和「归一化（normalize）」混在一起。适配器负责<strong>接口形状</strong>的转换，比如把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">avatar_url</code> 改成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">avatar</code>； 而「把后端分页结构拍平成列表 + 缓存字典」属于数据归一化/领域建模，不要都塞进 Adapter，否则以后换一个只改字段名的适配器会拖家带口。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>给适配器定一个体检问题：<strong>「删掉 Adaptee，这个 Adapter 还剩什么？」</strong> 理想答案是「只剩字段映射、类型转换、错误映射」。如果还剩权限校验、重试策略、订单状态流转，说明职责跑偏了，该拆分。</p> </aside>
      </section>
      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2> <div class="mb-4"> <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>定位</strong>：适配器解决的是「<strong>接口不兼容</strong>」——把 Adaptee 的接口转换成客户端期望的 Target 接口，不新增业务能力。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四角色</strong>：Client 只认 Target；Adapter 实现 Target 并持有/继承 Adaptee；Adaptee 是改不动但能干的旧组件。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两种写法</strong>：对象适配器（组合，推荐，Go/TS 都适用）优先；类适配器（继承，C++ 多继承场景）谨慎使用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个落点</strong>：接口响应转前端模型、第三方 SDK 包装成统一 Gateway、后端/游戏里的防腐层与设备/存档适配。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>和邻居的区别</strong>：适配器改接口形状；装饰者加行为；代理控访问；外观简化入口。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>纪律</strong>：入参、出参、错误三向翻译；不写业务、不静默吞错、不用类型断言糊弄。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed"> 下一节是 <Link :route="'Decorator'" text="装饰者模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />： 如果说适配器是「把插头变个形状，电还是那度电」，那装饰者就是「在原有插座上逐层外挂稳压器、滤波器和电表」—— 接口始终不变，每包一层就多一份职责，而且顺序可以自由组合。 </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 把这篇记成前端 API 层的三句话：<strong>「旧字段进不来，新模型出不去，就在 adapter 文件里翻译」</strong>。 就像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">axios</code> 的响应拦截器或一个纯函数 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mapUserResponse()</code>， 它不负责重试，只负责把后端给的形状变成前端要的形状。 </p> </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 在 Go 里，适配器就是「<strong>领域定义小接口，基础设施写薄包装</strong>」：<code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Reader</code> 是对所有数据源的适配， ACL 适配器是对遗留系统的隔离；理解了「接口归使用方、实现靠适配器」，你的 Go 项目分层会立刻清晰很多。 </p> </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>当你发现自己在业务代码里反复写「取值兼容 / 格式转换 / 字段重命名」时，就是该抽 Adaptor 的信号。 先写一个纯函数版适配器 + 一组输入输出测试，等真的出现多个实现或运行时切换需求，再升级成接口 + 多 Adapter 类，别一步到位过度设计。</p> </aside>
      </section> </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8"> <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Strategy'" text="← 上一节：策略模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Decorator'" text="下一节：装饰者模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav> </footer> </div> </template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: "sec-1", name: "概念与解决的问题" },
  { id: "sec-2", name: "结构与角色" },
  { id: "sec-3", name: "详细适用场景与模式区别" },
  { id: "sec-4", name: "动画一：插头插座适配" },
  { id: "sec-5", name: "动画二：多适配器切换" },
  { id: "sec-6", name: "实现：对象 vs 类适配器" },
  { id: "sec-7", name: "前端实战：API / SDK 适配" },
  { id: "sec-8", name: "后端·Go：io 与 ACL 适配" },
  { id: "sec-9", name: "游戏：输入与旧存档适配" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

/* ==================== 动画一：插头插座适配 ==================== */
type PlugStage = 'idle' | 'toAdaptee' | 'fail' | 'toAdapter' | 'adapteeVia' | 'success'

const plugAdapted = ref(false)
const plugStage = ref<PlugStage>('idle')
const plugPos = ref(4)
const plugLog = ref<string[]>([])
let plugTimers: ReturnType<typeof setTimeout>[] = []

const plugRunning = computed(() => plugStage.value !== 'idle')
const plugFailed = computed(() => plugStage.value === 'fail')
const plugSuccess = computed(() => plugStage.value === 'success')
const clientActive = computed(() => plugRunning.value)
const adapterActive = computed(() =>
  plugAdapted.value && ['toAdapter', 'adapteeVia', 'success'].includes(plugStage.value)
)
const adapteeActive = computed(() =>
  ['toAdaptee', 'fail', 'adapteeVia', 'success'].includes(plugStage.value)
)

const plugStatusText = computed(() => {
  switch (plugStage.value) {
    case 'idle': return '待机：选择模式后发送请求'
    case 'toAdaptee': return '请求直连旧接口……'
    case 'fail': return '❌ 接口不兼容：adaptee.request 不存在'
    case 'toAdapter': return '请求进入适配器：开始转换……'
    case 'adapteeVia': return '适配器调用 legacyCall()，旧接口正常工作'
    case 'success': return '✅ 转换返回成功：客户端拿到统一响应'
  }
})

const plugPacketClass = computed(() => {
  if (plugFailed.value) return 'bg-red-500 text-white shadow-red-300'
  if (plugSuccess.value) return 'bg-emerald-500 text-white shadow-emerald-300'
  return 'bg-cyan-500 text-white shadow-cyan-300'
})

function clearPlugTimers() {
  plugTimers.forEach((t) => clearTimeout(t))
  plugTimers = []
}

function resetPlug() {
  clearPlugTimers()
  plugStage.value = 'idle'
  plugPos.value = 4
  plugLog.value = []
}

function setPlugMode(adapted: boolean) {
  plugAdapted.value = adapted
  resetPlug()
}

function runPlug() {
  resetPlug()
  plugLog.value.push('Client: target.request({ payload: "订单 #42" })')
  if (plugAdapted.value) {
    plugStage.value = 'toAdapter'
    plugPos.value = 50
    plugTimers.push(setTimeout(() => {
      plugStage.value = 'adapteeVia'
      plugPos.value = 86
      plugLog.value.push('Adapter: 转换参数 -> adaptee.legacyCall("order=42")')
    }, 650))
    plugTimers.push(setTimeout(() => {
      plugStage.value = 'success'
      plugPos.value = 50
      plugLog.value.push('Adaptee: legacyCall 返回 "OK:42"')
      plugLog.value.push('Adapter: 转换返回 -> { status: 200, data: "订单 #42 已处理" }')
      plugLog.value.push('✅ 调用成功，Client 只看到统一的响应')
    }, 1400))
  } else {
    plugStage.value = 'toAdaptee'
    plugPos.value = 86
    plugTimers.push(setTimeout(() => {
      plugStage.value = 'fail'
      plugPos.value = 86
      plugLog.value.push('❌ TypeError: adaptee.request is not a function')
      plugLog.value.push('旧接口只提供 legacyCall(raw)，客户端无法直连')
    }, 750))
  }
}

/* ==================== 动画二：多适配器切换 ==================== */
type PayProvider = 'alipay' | 'wechat'
type PayStage = 'idle' | 'unified' | 'translate' | 'sdk' | 'result'

const payProvider = ref<PayProvider>('alipay')
const payStage = ref<PayStage>('idle')
let payTimers: ReturnType<typeof setTimeout>[] = []

const payProviders = {
  alipay: {
    name: '支付 A SDK（回调式）',
    adapter: 'AlipayAdapter',
    adapterNote: 'pay(req) -> submitOrder(params, cb)',
    translateNote: '回调包装成 Promise；元 -> 分；code "10000" -> success',
    unifiedCall: 'gateway.pay({ amountYuan: 99, orderNo: "ORD-2026" })',
    call: 'sdk.submitOrder({ outTradeNo: "ORD-2026", totalFee: 9900 }, cb)',
    sdkClass: 'LegacyPayA',
    sdkLine: 'cb({ code: "10000", trade_no: "A-2026" })',
    mapped: '{ success: true, txId: "A-2026", provider: "alipay" }',
  },
  wechat: {
    name: '支付 B SDK（Promise）',
    adapter: 'WechatAdapter',
    adapterNote: 'pay(req) -> createCharge(amountCents, currency, orderNo)',
    translateNote: '对象参数拆成三位置参数；元 -> 分；status "ok" -> success',
    unifiedCall: 'gateway.pay({ amountYuan: 99, orderNo: "ORD-2026" })',
    call: 'sdk.createCharge(9900, "CNY", "ORD-2026")',
    sdkClass: 'NewPayB',
    sdkLine: 'return { status: "ok", chargeId: "W-2026" }',
    mapped: '{ success: true, txId: "W-2026", provider: "wechat" }',
  },
} as const

const payInfo = computed(() => payProviders[payProvider.value])
const payRunning = computed(() => payStage.value !== 'idle')
const payStageIndex = computed(() => {
  switch (payStage.value) {
    case 'unified': return 0
    case 'translate': return 1
    case 'sdk': return 2
    case 'result': return 3
    default: return -1
  }
})

const payStatusText = computed(() => {
  switch (payStage.value) {
    case 'idle': return '待机：选择供应商后发起支付'
    case 'unified': return '① 客户端发起统一调用 pay()'
    case 'translate': return '② Adapter 翻译参数与调用形式'
    case 'sdk': return '③ 第三方 SDK 执行，返回原始结果'
    case 'result': return '④ Adapter 映射为统一 PaymentResult'
  }
})

function clearPayTimers() {
  payTimers.forEach((t) => clearTimeout(t))
  payTimers = []
}

function resetPay() {
  clearPayTimers()
  payStage.value = 'idle'
}

function selectProvider(p: PayProvider) {
  payProvider.value = p
  resetPay()
}

function runPay() {
  resetPay()
  payStage.value = 'unified'
  payTimers.push(setTimeout(() => { payStage.value = 'translate' }, 750))
  payTimers.push(setTimeout(() => { payStage.value = 'sdk' }, 1500))
  payTimers.push(setTimeout(() => { payStage.value = 'result' }, 2250))
}

onUnmounted(() => {
  clearPlugTimers()
  clearPayTimers()
})

/* ==================== 代码常量 ==================== */
const problemDiagram = `没有适配器（接口对不上，无法协作）
┌──────────┐   request(payload)   ✗   ┌──────────────────┐
│  Client  │ ───────────────────────▶ │  Adaptee(旧接口) │
└──────────┘   期望：request(...)       │  legacyCall(raw) │
                                      └──────────────────┘

有适配器（Adapter 在中间做翻译）
┌──────────┐   request(payload)   ┌─────────────┐  legacyCall(raw)  ┌──────────────────┐
│  Client  │ ──────────────────▶ │   Adapter   │ ────────────────▶ │  Adaptee(旧接口) │
└──────────┘   ◀────────────────── │ 实现 Target │ ◀──────────────── │  legacyCall(raw) │
              返回统一结果          └─────────────┘   返回原始结果      └──────────────────┘`

const structureDiagram = `对象适配器（组合，推荐）                    类适配器（继承）
┌──────────┐        ┌──────────┐          ┌──────────┐        ┌──────────┐
│  Client  │ ─uses─▶│  Target  │          │  Client  │ ─uses─▶│  Target  │
└──────────┘        │ interface│          └──────────┘        │ interface│
                    └────▲─────┘                              └────▲─────┘
                         │ implements                              │ implements
                    ┌────┴─────┐                              ┌────┴─────┐
                    │ Adapter  │ ──has-a──▶ ┌──────────┐      │ Adapter  │ ──extends──▶ ┌──────────┐
                    │          │            │ Adaptee  │      │          │              │ Adaptee  │
                    └──────────┘            │ legacy() │      └──────────┘              │ legacy() │
                                            └──────────┘                               └──────────┘
关键：Adapter 实现 Target，把调用翻译后委托给 Adaptee；Client 永远只依赖 Target。`

const objectVsClassAdapterCode = `// ===== 目标接口：客户端只认这个 =====
interface MediaPlayer {
  play(fileType: string, fileName: string): string;
}

// ===== 被适配者：老播放器的接口形状完全不同 =====
class LegacyPlayer {
  playLegacyFormat(fileName: string): string {
    return "[LegacyPlayer] 播放旧格式：" + fileName;
  }
}

// ===== 方式一：对象适配器 —— 组合（推荐） =====
class PlayerAdapter implements MediaPlayer {
  constructor(private legacy: LegacyPlayer) {}

  play(fileType: string, fileName: string): string {
    if (fileType === "legacy") {
      // 关键：把 Target 的调用翻译成 Adaptee 的调用
      return this.legacy.playLegacyFormat(fileName);
    }
    return "[Modern] 播放：" + fileName;
  }
}

// ===== 方式二：类适配器 —— 继承被适配者（TS 只能单继承） =====
class ClassPlayerAdapter extends LegacyPlayer implements MediaPlayer {
  play(fileType: string, fileName: string): string {
    if (fileType === "legacy") {
      return this.playLegacyFormat(fileName); // 直接复用父类方法
    }
    return "[Modern] 播放：" + fileName;
  }
}

// ===== 客户端只依赖 MediaPlayer，不知道背后是谁 =====
function startPlayback(player: MediaPlayer) {
  console.log(player.play("legacy", "old_movie.mov"));
  console.log(player.play("mp4", "new_video.mp4"));
}

startPlayback(new PlayerAdapter(new LegacyPlayer()));
startPlayback(new ClassPlayerAdapter());`

const basicAdapterOutput = `[LegacyPlayer] 播放旧格式：old_movie.mov
[Modern] 播放：new_video.mp4
[LegacyPlayer] 播放旧格式：old_movie.mov
[Modern] 播放：new_video.mp4`

const legacyUserAdapterCode = `// ===== 旧接口返回：下划线字段 + Unix 秒时间戳 + 数值状态码 =====
interface LegacyUserResponse {
  ret: number;
  msg: string;
  data: {
    uid: number;
    user_name: string;
    avatar_url: string;
    create_time: number;
  };
}

// ===== 新前端模型：camelCase + ISO 时间 =====
interface User {
  id: number;
  name: string;
  avatar: string;
  createdAt: string;
}

// ===== 适配器：集中处理所有「形状不一致」 =====
class LegacyUserAdapter {
  static toUser(raw: LegacyUserResponse): User {
    if (raw.ret !== 0) {
      throw new Error("旧接口返回失败：" + raw.msg);
    }
    const d = raw.data;
    return {
      id: d.uid,
      name: d.user_name || "匿名用户",
      avatar: d.avatar_url || "/default-avatar.png",
      createdAt: new Date(d.create_time * 1000).toISOString(),
    };
  }
}

// ===== API 边界：组件 / store 只拿 User =====
async function fetchUser(id: number): Promise<User> {
  const res = await fetch("/api/v1/user?id=" + id);
  const json = (await res.json()) as LegacyUserResponse;
  return LegacyUserAdapter.toUser(json);
}

// 用一段真实形状的旧数据演示转换结果
const raw: LegacyUserResponse = {
  ret: 0,
  msg: "ok",
  data: {
    uid: 7,
    user_name: "阿狸",
    avatar_url: "",
    create_time: 1735689600,
  },
};

console.log(LegacyUserAdapter.toUser(raw));`

const legacyUserOutput = `{
  id: 7,
  name: '阿狸',
  avatar: '/default-avatar.png',
  createdAt: '2025-01-01T00:00:00.000Z'
}`

const paymentGatewayAdapterCode = `// ===== 统一接口（Target）：业务只认这个 =====
interface PaymentRequest {
  orderNo: string;
  amountYuan: number;
}

interface PaymentResult {
  success: boolean;
  txId: string;
  provider: string;
}

interface PaymentGateway {
  pay(req: PaymentRequest): Promise<PaymentResult>;
}

// ===== 第三方 A：回调风格、金额用「分」、返回 code 字符串 =====
class LegacyPayA {
  submitOrder(
    params: { outTradeNo: string; totalFee: number },
    cb: (res: { code: string; trade_no: string }) => void
  ): void {
    cb({ code: "10000", trade_no: "A-" + params.outTradeNo.slice(-4) });
  }
}

// ===== 第三方 B：Promise 风格、位置参数、返回 status =====
class NewPayB {
  async createCharge(amountCents: number, currency: string, orderNo: string) {
    return {
      status: "ok",
      chargeId: "B-" + orderNo.slice(-4),
      currency,
    };
  }
}

// ===== 适配器 A：回调 -> Promise，元 -> 分，code -> success =====
class PayAAdapter implements PaymentGateway {
  constructor(private sdk: LegacyPayA) {}

  pay(req: PaymentRequest): Promise<PaymentResult> {
    return new Promise((resolve, reject) => {
      this.sdk.submitOrder(
        {
          outTradeNo: req.orderNo,
          totalFee: Math.round(req.amountYuan * 100),
        },
        (res) => {
          if (res.code === "10000") {
            resolve({ success: true, txId: res.trade_no, provider: "pay-a" });
          } else {
            reject(new Error("支付 A 失败：" + res.code));
          }
        }
      );
    });
  }
}

// ===== 适配器 B：三位置参数 -> 统一对象，status -> success =====
class PayBAdapter implements PaymentGateway {
  constructor(private sdk: NewPayB) {}

  async pay(req: PaymentRequest): Promise<PaymentResult> {
    const res = await this.sdk.createCharge(
      Math.round(req.amountYuan * 100),
      "CNY",
      req.orderNo
    );
    return {
      success: res.status === "ok",
      txId: res.chargeId,
      provider: "pay-b",
    };
  }
}

// ===== 业务层：同一份 checkout 代码，切换网关零改动 =====
async function checkout(gateway: PaymentGateway, req: PaymentRequest) {
  const result = await gateway.pay(req);
  console.log(result.provider, result.success, result.txId);
}

const req: PaymentRequest = { orderNo: "ORD-2026", amountYuan: 99 };

checkout(new PayAAdapter(new LegacyPayA()), req);
checkout(new PayBAdapter(new NewPayB()), req);`

const paymentAdapterOutput = `pay-a true A-2026
pay-b true B-2026`

const goAclAdapterCode = `package main

import "fmt"

// ===== 领域层定义的端口（Target）=====
type UserDTO struct {
	ID   int
	Name string
}

type UserRepo interface {
	FindByID(id int) (UserDTO, error)
}

// ===== 遗留系统的返回结构和客户端（Adaptee）=====
type LegacyUser struct {
	Uid      int
	NickName string
}

type LegacyClient struct{}

func (c *LegacyClient) QueryUser(uid int) (*LegacyUser, error) {
	return &LegacyUser{Uid: uid, NickName: "阿狸"}, nil
}

// ===== 适配器：把遗留接口翻译成领域端口（防腐层 ACL）=====
type LegacyRepoAdapter struct {
	client *LegacyClient
}

func NewLegacyRepoAdapter(c *LegacyClient) *LegacyRepoAdapter {
	return &LegacyRepoAdapter{client: c}
}

func (a *LegacyRepoAdapter) FindByID(id int) (UserDTO, error) {
	u, err := a.client.QueryUser(id)
	if err != nil {
		return UserDTO{}, err
	}
	return UserDTO{ID: u.Uid, Name: u.NickName}, nil
}

// ===== 业务只依赖 UserRepo，换数据源不改业务 =====
func welcome(repo UserRepo, id int) {
	u, _ := repo.FindByID(id)
	fmt.Printf("欢迎，%s（ID=%d）\\n", u.Name, u.ID)
}

func main() {
	welcome(NewLegacyRepoAdapter(&LegacyClient{}), 7)
}`

const goAclOutput = `欢迎，阿狸（ID=7）`

const goIoAdapterCode = `package main

import (
	"bytes"
	"compress/gzip"
	"fmt"
	"io"
	"strings"
)

func main() {
	// strings.Reader 把 string 适配成 io.Reader
	var src io.Reader = strings.NewReader("hello adapter")

	// TeeReader：读取时顺带把原文抄一份到 seen
	var seen bytes.Buffer
	src = io.TeeReader(src, &seen)

	// io.ReadAll 只认 io.Reader，不关心背后是字符串、文件还是网络
	data, _ := io.ReadAll(src)

	// gzip.Writer 把 bytes.Buffer 适配成「写入自动压缩」的 io.Writer
	var compressed bytes.Buffer
	gz := gzip.NewWriter(&compressed)
	_, _ = gz.Write(data)
	_ = gz.Close()

	fmt.Println("原文:", string(data))
	fmt.Println("旁路记录:", seen.String())
	fmt.Println("压缩后字节数:", compressed.Len())
}`

const goIoOutput = `原文: hello adapter
旁路记录: hello adapter
压缩后字节数: 35`

const godotInputAdapterCode = `using Godot;
using System;

// ===== 游戏统一输入接口（Target）=====
public interface IInputSource
{
    Vector2 MoveAxis { get; }
    bool JumpJustPressed { get; }
}

// ===== 键盘输入（新系统自带实现）=====
public class KeyboardInput : IInputSource
{
    public Vector2 MoveAxis =>
        new Vector2(Input.GetAxis("ui_left", "ui_right"), Input.GetAxis("ui_up", "ui_down"));
    public bool JumpJustPressed => Input.IsActionJustPressed("ui_accept");
}

// ===== 旧版触摸摇杆（Adaptee）：方法名、坐标方向都不同 =====
public class VirtualJoystick
{
    public float GetHorizontal() => 0.8f;
    public float GetVerticalInverted() => -0.5f; // 屏幕坐标 y 向下
    public bool IsTouched() => true;
}

// ===== 适配器：把触摸摇杆读数翻译成 IInputSource =====
public class TouchInputAdapter : IInputSource
{
    private readonly VirtualJoystick _stick;
    public TouchInputAdapter(VirtualJoystick stick) => _stick = stick;

    public Vector2 MoveAxis =>
        new Vector2(_stick.GetHorizontal(), -_stick.GetVerticalInverted());
    public bool JumpJustPressed => _stick.IsTouched();
}

// ===== 玩家只认 IInputSource，接键盘还是摇杆都不用改 =====
public partial class Player : CharacterBody2D
{
    private IInputSource _input = new KeyboardInput();

    public void UseInput(IInputSource input) => _input = input;

    public override void _PhysicsProcess(double delta)
    {
        Velocity = _input.MoveAxis * 200f;
        MoveAndSlide();
        if (_input.JumpJustPressed)
            GD.Print("跳跃！");
    }
}`

const godotSaveAdapterCode = `using System;
using System.Text.Json;

// ===== 旧存档 v1：扁平字符串字段 =====
public class SaveV1
{
    public string player_name = "Hero";
    public int hp = 100;
}

// ===== 当前存档模型 v2 =====
public class SaveData
{
    public string Name { get; set; } = "";
    public int Hp { get; set; } = 100;
    public int Version { get; set; } = 2;
}

// ===== 适配器：旧模型 -> 新模型（纯函数，易测试）=====
public static class SaveV1Adapter
{
    public static SaveData ToV2(SaveV1 old)
    {
        return new SaveData
        {
            Name = string.IsNullOrWhiteSpace(old.player_name) ? "无名旅人" : old.player_name,
            Hp = Math.Clamp(old.hp, 1, 999),
            Version = 2,
        };
    }
}

// ===== 加载入口：按版本分派，转换后走统一校验 =====
public static class SaveLoader
{
    public static SaveData Load(string json, int version)
    {
        if (version == 1)
        {
            var old = JsonSerializer.Deserialize<SaveV1>(json)!;
            return SaveV1Adapter.ToV2(old);
        }
        return JsonSerializer.Deserialize<SaveData>(json)!;
    }

    public static void Validate(SaveData data)
    {
        if (data.Name.Length > 16) data.Name = data.Name.Substring(0, 16);
    }
}`

const summaryCard = `适配器模式 Adapter 一页纸
──────────────────────────────────────────────
目的：把不兼容接口转成客户端期望的接口（只翻译，不增强）
角色：Client ──▶ Target ◀── Adapter ──▶ Adaptee
实现：对象适配器（组合，推荐） / 类适配器（继承）
翻译三件套：入参形状 + 返回值形状 + 错误类型
──────────────────────────────────────────────
何时用：旧 API 接新模型、第三方 SDK 包装、ACL 防腐层、
        多实现统一接口、新旧协议过渡
何时别用：接口本就一致、需要增强行为（→装饰者）、
          需要访问控制（→代理）、需要简化入口（→外观）
──────────────────────────────────────────────
前端：LegacyUserAdapter.toUser(raw)；PayAAdapter / PayBAdapter
Go：UserRepo 端口 + LegacyRepoAdapter；io.Reader / io.Writer
游戏：IInputSource + TouchInputAdapter；SaveV1Adapter.ToV2
纪律：薄、纯、集中；入参出参错误都要翻译；别用类型断言糊弄`
</script>

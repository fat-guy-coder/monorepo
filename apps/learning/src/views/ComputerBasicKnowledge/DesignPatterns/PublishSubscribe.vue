<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">发布订阅模式 Publish-Subscribe</h1>
          <p class="text-sm text-slate-500 mt-1">发布者只管把事件交给 Broker，订阅者按 Topic 领取——多一层中介，换来彻底的解耦</p>
        </div>
        <div class="flex items-center gap-3 shrink-0">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">行为型模式</span>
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
          概念与解决的问题
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>发布订阅模式（Publish-Subscribe Pattern）</strong>在发布者（Publisher）和订阅者（Subscriber）之间
          插入一个独立的<strong>中介者（Broker / Event Bus / Message Broker）</strong>。
          发布者不直接调用任何人，只把「某个 <strong>Topic</strong> 上发生的事件」交给 Broker；
          订阅者提前向 Broker 登记「我对哪些 Topic 感兴趣」，Broker 收到事件后按 Topic 查表，
          把消息<strong>只投递</strong>给匹配的订阅者。双方互不持有引用，甚至可能不在同一个进程、同一台机器上。
        </p>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4">
          <p class="text-sm font-semibold text-slate-700 mb-2">它解决的真实问题</p>
          <p class="text-sm text-slate-600 leading-relaxed mb-2">
            想象一个支付成功后的处理流程：<strong>扣库存、发邮件、写埋点、发积分</strong>。
            如果支付服务直接持有所有下游对象，每加一个下游都要改支付服务的代码；一旦某个下游挂了或变慢，还会拖住支付主流程。
          </p>
          <div class="mb-2">
            <Code language="ts" :code="problemCode" title="❌ 没有 Broker：发布者认识所有接收者" />
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            发布订阅把它拆成两半：发布者只执行一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">publish('order:paid', order)</code>；
            哪个服务关心这件事，谁就自己 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe</code>。
            新增「积分服务」只需要在积分服务里订阅一行，支付服务和 Broker 都不动——这就是<strong>开闭原则</strong>在通信层面的体现。
          </p>
        </div>

        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧭 发布订阅：星形依赖 + Topic 路由" :hiddenToolbar="true" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🔌 彻底解耦</p>
            <p class="text-xs text-cyan-700 leading-relaxed">发布者与订阅者都不认识对方，只依赖 Broker 和一份<strong>事件契约</strong>（Topic 名 + 负载结构）。</p>
          </div>
          <div class="bg-fuchsia-50 border border-fuchsia-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-fuchsia-800 mb-1">📡 按 Topic 寻址</p>
            <p class="text-xs text-fuchsia-700 leading-relaxed">不是广播给所有人，而是 Broker 查路由表，只把事件投递给<strong>订阅了这个 Topic</strong> 的人。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🔀 可同步也可异步</p>
            <p class="text-xs text-emerald-700 leading-relaxed">内存 EventBus 常常同步分发，消息队列则异步投递；同步/异步是<strong>投递策略</strong>，不是模式的定义。</p>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端天天在用发布订阅：Node 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventEmitter</code>（<code class="bg-purple-100 px-1 rounded text-xs font-mono">emitter.on('data', fn)</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">emitter.emit('data', x)</code>）、
            Vue 项目里常见的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt</code> 事件总线（<code class="bg-purple-100 px-1 rounded text-xs font-mono">bus.on('user:login', fn)</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">bus.emit('user:login', user)</code>）、
            DOM 自定义事件 <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.dispatchEvent(new CustomEvent('xxx', { detail }))</code>，
            以及跨标签页的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">BroadcastChannel</code>。
            它们共同点：<strong>发送方只给事件名，不持有回调；订阅方自己登记</strong>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里写一个进程内 EventBus，核心就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string][]Handler</code>（或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]map[int]Handler</code>）配 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.RWMutex</code>；
            想异步投递，就在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Publish</code> 里把事件塞进带缓冲的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">chan Event</code>，再由后台 goroutine 取出、查表、分发。
            跨进程/跨服务时换成 NATS、Kafka、RabbitMQ、Redis Pub/Sub——概念完全一样：<strong>发布方只认 broker 地址和 topic</strong>。
            Go 的 channel 本身只是点对点/扇出管道，要自己加订阅表和路由才算完整 Broker。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            像<strong>小区公告栏 / 微信公众号 / 快递驿站</strong>：物业贴通知时只负责贴到公告栏（Broker），不需要挨家挨户敲门；
            你关心「停水通知」就关注那个栏目（subscribe），不关心的栏目完全不会打扰你。
            贴通知的人不知道到底有谁在看，看的人也不需要认识物业——而且公告栏可以同时贴很多类通知，按栏目分流。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>发布订阅与观察者模式最本质的区别不是「同步或异步」，而是
            <strong>中间有没有一个独立的 Broker</strong>。观察者是 Subject 直接持有 Observer 列表并调用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">update()</code>；
            发布订阅是 Publisher → Broker ← Subscriber 的星形结构，双方只共享 Topic 名与事件负载。
            下一篇 <strong>发布订阅与观察者模式区别</strong> 会把两者放在一起逐项对比。
          </p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：Broker 如何按 Topic 路由
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          发布订阅的核心角色只有四个：发布者、订阅者、Broker 和 Topic。写代码时可以把它们合并成函数，
          但「<strong>谁维护订阅表、按什么键路由</strong>」这一职责一定要落在 Broker 身上，否则又会退回成直接调用。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端对应</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 对应</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Publisher 发布者</td>
                <td class="px-4 py-2 border border-slate-200">业务事件发生时调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">publish(topic, payload)</code>，不关心谁在听</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">bus.emit('order:paid', order)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">bus.Publish("order:paid", order)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Subscriber 订阅者</td>
                <td class="px-4 py-2 border border-slate-200">向 Broker 注册某个 Topic 的回调；不再需要时退订</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">bus.on('order:paid', fn)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">id := bus.Subscribe(...)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">Broker / EventBus</td>
                <td class="px-4 py-2 border border-slate-200">维护 <code class="bg-slate-100 px-1 rounded text-xs font-mono">topic → 订阅者集合</code> 的路由表；收到消息后查表、过滤、分发；负责同步/异步与异常隔离</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">mitt()</code> / Node <code class="bg-slate-100 px-1 rounded text-xs font-mono">EventEmitter</code></td>
                <td class="px-4 py-2 border border-slate-200">自写 Hub / NATS / Kafka / Redis Pub/Sub</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">Topic / Event 事件</td>
                <td class="px-4 py-2 border border-slate-200">路由键 + 负载。路由键是订阅策略（精确匹配、通配符），负载是事件发生的事实数据</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">'user:login'</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">{ userId }</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Event{Topic string; Data any}</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 发布订阅结构图（星形依赖）" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">一次 publish 的完整执行流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>启动时订阅</strong>：各订阅者调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bus.on('order:paid', handler)</code>，Broker 在路由表里把该回调加入这个 Topic 的集合，并返回一个退订函数/订阅 ID。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>事件发生</strong>：业务代码调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bus.publish('order:paid', order)</code>，只提供 Topic 和负载。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>查路由表</strong>：Broker 用 Topic 找到订阅者集合；没有订阅者时直接丢弃或进入死信队列，不报错。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>分发</strong>：同步模式下按快照依次调用回调；异步模式下把消息放入队列，由 worker 并发处理。单个订阅者不得影响其他订阅者（try/catch 或独立 goroutine）。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600"><strong>退订</strong>：订阅者销毁或不再关心时调用返回的退订函数 / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">off(topic, handler)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Unsubscribe</code>，Broker 从集合里移除。</span></li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">同步分发 vs 异步队列</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">同步 EventBus（内存）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异步 Broker / MQ</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">publish 行为</td>
                <td class="px-4 py-2 border border-slate-200">立刻遍历回调并执行完才返回</td>
                <td class="px-4 py-2 border border-slate-200">写入队列/日志后立即返回（或等待 broker ack）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">调用栈</td>
                <td class="px-4 py-2 border border-slate-200">清晰，调试器能看到完整链路；但订阅者异常可能冒到发布者</td>
                <td class="px-4 py-2 border border-slate-200">发布与消费解耦，异常不会冒泡给发布者，但链路断开、难以断点跟踪</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">适用</td>
                <td class="px-4 py-2 border border-slate-200">前端组件通信、游戏内事件、配置/缓存失效通知</td>
                <td class="px-4 py-2 border border-slate-200">订单后通知、日志审计、跨服务事件、削峰填谷</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">代价</td>
                <td class="px-4 py-2 border border-slate-200">一个慢订阅者会拖慢整次 publish；需要手动隔离异常</td>
                <td class="px-4 py-2 border border-slate-200">最终一致、需幂等与重试、要处理消息积压与乱序</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Broker 不是免费午餐</strong><br/>
            引入 Broker 后，它自身成了新的<strong>单点与上帝对象</strong>：所有事件都从这里过，Trace 时事件链「断」在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">publish()</code> 里，看不到谁最终处理了。
            另外，如果发布方用同步 EventBus 又期望消费方做完某些事，那么「谁抛了异常、谁还没执行」会比直接调用更难排查。
            所以务必：(1) 按业务域拆分 Bus；(2) Topic 命名统一规范；(3) 所有订阅可退订；(4) 关键链路保留日志与 traceId。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>用「<strong>领域名词 + 过去式</strong>」命名事件，例如
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">order:paid</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">user:registered</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">player:died</code>。
            事件表达的是「已经发生的事实」，负载是事实数据；如果语义是「命令某人做某事」，直接调用接口或用命令模式更合适，不要伪装成事件。
          </p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 Godot+C# / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          判断适不适合用发布订阅，先问一句：<strong>「触发方是不是应该知道接收方？接收方数量会不会经常变？两者能不能异步处理？」</strong>
          如果「触发方不该知道谁在听、而且以后会不断加新的监听者」，发布订阅就很合适；
          如果只是两个对象之间明确的「我变了你更新」，观察者或直接调用更简单。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨组件事件总线</strong>：Vue 3 移除了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">$on/$emit</code> 后，轻量场景常用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mitt</code> 建一个模块级 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bus</code>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">emit('user:logout')</code> 通知购物车、播放器、WebSocket 一起清理。注意：全局 bus 要按域拆分，组件卸载时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">off</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DOM 自定义事件</strong>：子组件 / Web Component 摸不到父级时可以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dispatchEvent(new CustomEvent('item-selected', { detail, bubbles: true }))</code>，外层监听器通过事件冒泡接到；浏览器原生 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CustomEvent</code> 就是内置的 topic + payload 模型。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨标签页 / 跨窗口：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BroadcastChannel('auth')</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">postMessage</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onmessage</code> 让一个标签页退出登录，其他标签页自动同步清 token——发送方完全不知道有几个标签页在听。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Node 服务与构建工具：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fs.createReadStream().on('data', ...)</code>、Vite 插件钩子、Webpack Tapable、HTTP 服务器的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">'request'</code> 事件，都是 EventEmitter 风格：事件源只发事件，插件自己注册监听。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>微前端 / 插件化架构：主应用通过全局事件总线广播 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">route:changed</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">theme:changed</code>，各子应用独立订阅，增减子应用不影响主应用</strong></span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>进程内事件总线：单体内用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map[string]map[int]Handler</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.RWMutex</code> + 缓冲 channel 实现一个小 Hub，订单模块 publish，库存/通知/积分模块各自 subscribe。适合把「主流程」与「副作用」解耦。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>跨服务消息队列：NATS（轻量、主题通配符友好）、Kafka（持久化日志、可回放）、RabbitMQ（exchange + routing key）、Redis Pub/Sub（最轻但可能丢消息）。发布服务只写 topic + JSON，消费者各自维护自己的消费位点。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>WebSocket 房间广播：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map[roomID]map[*Client]struct{}</code> 维护房间订阅表，消息进来后查表推送给该房间所有连接——这就是「房间即 Topic」的内存 Broker。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>配置热更新 / 缓存失效：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">config:changed</code> 事件通知各组件重载限流阈值；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cache:evict</code> 通知各实例清理本地缓存。</strong></span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>全局信号总线（EventBus Autoload）：Godot 自带 Signal 是节点级的「发布者直接持有连接」；跨场景常再建一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalBus</code> Autoload，用 C# <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 暴露 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OrderPaid</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerDied</code> 等事件，UI、音效、任务系统各挂各的，场景切换互不影响。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>成就 / 任务系统：任务系统只订阅 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">player:killed</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">item:collected</code>，策划新增任务不需要改战斗代码；新增成就也只需在成就系统里多订阅一个 topic。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>音频 / 特效 / 震动反馈：音效管理器订阅 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">combat:hit</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ui:click</code>，战斗与 UI 完全不 import 音频节点；以后加「手柄震动」再订阅同一个事件即可。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>存档 / 统计上报：订阅 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">level:cleared</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">shop:purchased</code> 异步埋点，不阻塞玩法逻辑；注意节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree()</code> 里一定要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code> 退订。</strong></span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程与生活</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>公众号 / 邮件列表：作者写一篇文章发布到平台，平台按关注关系推送给读者；作者不知道读者是谁，退关也不影响后续写作。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>公司内部通知群：财务发「报销流程更新」到「全员」频道，/hr 再发「新人培训」到「新人」频道，员工只进自己需要的频道。</strong></span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>物流驿站：快递到了先入库（Broker 收消息），再按收件人/驿站通知取件，发件人从不需要知道收件人在哪个驿站。</strong></span></li>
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
                  ① 多个消费者关心同一类业务事件，且未来会持续新增消费者；<br/>
                  ② 发布方不应该依赖接收方的模块（例如支付服务不该 import 邮件、积分模块）；<br/>
                  ③ 事件可以异步处理，或需要削峰、重试、持久化（消息队列场景）；<br/>
                  ④ 跨组件 / 跨模块 / 跨进程 / 跨服务通信，双方运行期互不引用；<br/>
                  ⑤ 需要按主题、通配符或用户分组做多对多广播。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">❌ 何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 只是两个对象之间「A 变了通知 B」→ 直接调用或观察者模式更简单；<br/>
                  ② 需要同步得到结果、拿到返回值并立即做决策（RPC / 查询）→ 直接调用；<br/>
                  ③ 订阅者只有固定一两个、事件类型也很稳定 → 引入 Broker 反而增加理解成本；<br/>
                  ④ 强一致要求高（扣款与发货必须同一事务）→ 不要用异步事件假装事务，用本地事务/消息表；<br/>
                  ⑤ 团队里事件命名随意、没有文档 → 会变成「谁都在发，谁都不知道谁在听」的黑盒。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">⚠️ 常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 把全局 EventBus 当万能胶水，任何调用都绕一圈事件，导致调用链无法追踪；<br/>
                  ② 用事件发送「命令」（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">'please_send_email'</code>）而不是「事实」（<code class="bg-slate-100 px-1 rounded text-xs font-mono">'user:registered'</code>）；<br/>
                  ③ 忘记退订：组件销毁 / 节点释放后回调仍在 Bus 里，造成内存泄漏或幽灵更新；<br/>
                  ④ 同步 publish 没隔离异常：一个订阅者 throw，后续订阅者全部收不到消息；<br/>
                  ⑤ 遍历订阅集合时回调里直接 on/off 修改集合，导致死循环或漏发；<br/>
                  ⑥ 跨服务事件没有幂等键与重试策略，消息重复消费导致重复扣款。
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 与观察者 / 中介者 / 消息队列的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式 / 机制</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心目的</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">依赖形态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅 Pub/Sub</td>
                <td class="px-4 py-2 border border-slate-200">发布者与订阅者通过 Broker 按 Topic 解耦通信</td>
                <td class="px-4 py-2 border border-slate-200">Publisher → Broker ← Subscribers（星形，多对多）</td>
                <td class="px-4 py-2 border border-slate-200">事件总线、消息队列、前端 mitt、全局信号总线</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者 Observer</td>
                <td class="px-4 py-2 border border-slate-200">主题状态变化时通知依赖它的观察者</td>
                <td class="px-4 py-2 border border-slate-200">Subject 直接持有 Observer 列表（一对多）</td>
                <td class="px-4 py-2 border border-slate-200">DOM 事件、Vue 响应式、价格变动告警</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">中介者 Mediator</td>
                <td class="px-4 py-2 border border-slate-200">把对象间复杂的网状交互收敛成星形，协调多个同事对象</td>
                <td class="px-4 py-2 border border-slate-200">Colleague ↔ Mediator（双向、有时含业务协调逻辑）</td>
                <td class="px-4 py-2 border border-slate-200">聊天室、对话框控件联动、塔台调度</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">消息队列 MQ（实现形态）</td>
                <td class="px-4 py-2 border border-slate-200">跨进程/跨服务的发布订阅，强调持久化、ack、重试、削峰</td>
                <td class="px-4 py-2 border border-slate-200">Producer → Broker(topic/queue) → Consumer Group</td>
                <td class="px-4 py-2 border border-slate-200">Kafka、RabbitMQ、NATS JetStream、Redis Streams</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意：<strong>消息队列是发布订阅思想在网络与存储层面的实现</strong>，两者不是并列关系。
          内存 EventBus 和 Kafka 都可以叫 Pub/Sub，区别在于 Broker 的能力（是否持久化、是否能回放、是否跨进程）。
          而<strong>中介者模式</strong>虽然也有 Broker 式中心节点，但中介者通常会承担业务协调（知道各同事含义并指挥它们），
          发布订阅的 Broker 是通用的「按 Topic 转发员」，不理解业务语义。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把简单调用包成事件</strong><br/>
            「点击按钮 → 打开弹窗」这种一对一、需要立即返回结果的交互，直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">openModal()</code> 就很好；
            强行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bus.emit('open-modal')</code> 只会让你在调试时找不到到底是谁打开的弹窗。
            事件总线适合「<strong>一对多、发送方不该认识接收方、结果不需要立即返回</strong>」的副作用通知。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Topic 命名建议用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">领域:动作</code> 的冒号分段格式（如 <code class="bg-blue-100 px-1 rounded text-xs font-mono">order:paid</code>），
            它天然适合做前缀与通配符匹配（<code class="bg-blue-100 px-1 rounded text-xs font-mono">order:*</code>）；也可以把事件名定义成常量或事件类型联合，
            避免在各个模块里手写字符串写错一个字母。
          </p>
        </aside>
      </section>

      <!-- 4. 动画演示一：Topic 路由 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：Broker 按 Topic 路由消息
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          左侧是 <strong>Publisher</strong>，中间是 <strong>Broker（路由表）</strong>，右侧是 4 个订阅者。
          点击上方 Topic 可以切换发布的事件类型；点击「▶ 播放」或「⏭ 下一步」，消息包会先从 Publisher 飞到 Broker，
          Broker 查表后只把消息投递给<strong>订阅了该 Topic</strong> 的节点（青色高亮），
          没订阅的节点变灰并标注「跳过」——这就是「按 Topic 路由」而不是无脑广播。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-fuchsia-50 text-fuchsia-700 px-2.5 py-1 rounded-full font-mono">Topic: {{ psTopic }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full">匹配订阅者：{{ psMatchedCount }} / {{ psSubs.length }}</span>
          <span class="bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full font-mono">Payload：{{ psCurrent.payload }}</span>
          <span
            :class="psPlaying ? 'bg-emerald-50 text-emerald-700' : psStep >= psMaxStep ? 'bg-cyan-50 text-cyan-700' : psStep > 0 ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500'"
            class="px-2.5 py-1 rounded-full font-mono"
          >{{ psPhaseLabel }}</span>
        </div>

        <p class="text-xs text-slate-500 mb-3">当前步骤：{{ psStepText }}</p>

        <div class="flex flex-wrap gap-2 mb-3">
          <button
            v-for="t in psTopics"
            :key="t.id"
            @click="selectPsTopic(t.id)"
            :class="psTopic === t.id ? 'bg-fuchsia-500 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
            class="px-4 py-2 rounded-lg text-sm font-medium active:scale-95 transition-all duration-150"
          >{{ t.icon }} {{ t.label }}</button>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button
            @click="playPs"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >▶ 播放</button>
          <button
            @click="nextPs"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >⏭ 下一步</button>
          <button
            @click="resetPs"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <div class="overflow-x-auto">
            <div class="relative h-[400px] min-w-[680px]">

              <!-- 连线 -->
              <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 100 100" preserveAspectRatio="none">
                <line x1="17" y1="50" x2="41" y2="50" stroke="#94a3b8" stroke-width="1.4" vector-effect="non-scaling-stroke" />
                <line
                  v-for="(sub, i) in psSubs"
                  :key="'line-' + sub.name"
                  x1="59"
                  y1="50"
                  x2="77"
                  :y2="sub.y"
                  :stroke="psMatched[i] ? (psStep >= 3 ? '#06b6d4' : '#a5f3fc') : '#cbd5e1'"
                  stroke-width="1.4"
                  :stroke-dasharray="psMatched[i] ? '0' : '5 5'"
                  vector-effect="non-scaling-stroke"
                  class="transition-all duration-500"
                />
              </svg>

              <!-- Publisher -->
              <div
                :class="[
                  'absolute left-[2%] top-1/2 -translate-y-1/2 w-[150px] rounded-2xl border-2 p-3 text-center transition-all duration-500 z-10',
                  psStep === 1
                    ? 'border-cyan-500 bg-cyan-50 shadow-lg shadow-cyan-200 scale-105'
                    : psStep >= 2
                      ? 'border-emerald-400 bg-emerald-50'
                      : 'border-slate-300 bg-white'
                ]"
              >
                <p class="text-[10px] font-mono text-slate-500 mb-1">«Publisher»</p>
                <p class="text-sm font-bold text-slate-800 mb-1">🏭 支付服务</p>
                <p class="text-[11px] font-mono text-slate-500 mb-2">publish(topic, payload)</p>
                <p
                  :class="psStep === 1 ? 'text-cyan-700' : psStep >= 2 ? 'text-emerald-600' : 'text-slate-400'"
                  class="text-[11px] font-mono transition-all duration-500"
                >{{ psStep === 0 ? '等待发布…' : psStep === 1 ? 'emit 中…' : '已交给 Broker ✓' }}</p>
              </div>

              <!-- Broker -->
              <div
                :class="[
                  'absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 w-[210px] rounded-2xl border-2 p-3 transition-all duration-500 z-10',
                  psStep === 2
                    ? 'border-fuchsia-500 bg-fuchsia-50 shadow-lg shadow-fuchsia-200 scale-105'
                    : psStep >= 3
                      ? 'border-fuchsia-400 bg-fuchsia-50'
                      : 'border-slate-300 bg-white'
                ]"
              >
                <p class="text-[10px] font-mono text-slate-500 mb-1 text-center">«Broker / EventBus»</p>
                <p class="text-sm font-bold text-slate-800 mb-2 text-center">🛰️ 路由中心</p>
                <div class="space-y-1">
                  <div
                    v-for="t in psTopics"
                    :key="'route-' + t.id"
                    :class="psTopic === t.id ? (psStep >= 2 ? 'bg-fuchsia-100 text-fuchsia-800 border-fuchsia-300' : 'bg-slate-50 text-slate-600 border-slate-200') : 'bg-slate-50/60 text-slate-400 border-slate-200'"
                    class="flex items-center justify-between px-2 py-1 rounded-md border text-[10px] font-mono transition-all duration-500"
                  >
                    <span>{{ t.label }}</span>
                    <span class="font-semibold">{{ psSubs.filter(s => s.topics.includes(t.id)).length }} 订阅</span>
                  </div>
                </div>
                <p
                  :class="psStep >= 2 ? 'text-fuchsia-700 font-semibold' : 'text-slate-400'"
                  class="text-[10px] mt-2 text-center font-mono transition-all duration-500"
                >{{ psStep < 2 ? '等待消息…' : psStep === 2 ? '查表：路由到 ' + psMatchedCount + ' 个' : '分发完成 → ' + psMatchedCount + ' 个命中' }}</p>
              </div>

              <!-- Subscribers -->
              <div
                v-for="(sub, i) in psSubs"
                :key="sub.name"
                :style="{ top: sub.y + '%' }"
                :class="[
                  'absolute left-[77%] -translate-y-1/2 w-[200px] rounded-xl border-2 p-2.5 transition-all duration-500 z-10',
                  !psMatched[i]
                    ? 'border-dashed border-slate-300 bg-slate-100 opacity-50'
                    : psStep >= 4
                      ? 'border-emerald-400 bg-emerald-50 shadow-md'
                      : psStep === 3
                        ? 'border-cyan-500 bg-cyan-50 shadow-lg shadow-cyan-200 scale-105'
                        : psStep === 2
                          ? 'border-cyan-300 bg-cyan-50/60'
                          : 'border-slate-200 bg-white'
                ]"
              >
                <div class="flex items-center justify-between mb-1">
                  <span class="text-xs font-semibold text-slate-800">{{ sub.icon }} {{ sub.name }}</span>
                  <span
                    :class="!psMatched[i] ? 'bg-slate-200 text-slate-500' : psStep >= 4 ? 'bg-emerald-500 text-white' : psStep === 3 ? 'bg-cyan-500 text-white' : 'bg-slate-100 text-slate-500'"
                    class="text-[10px] px-2 py-0.5 rounded-full font-medium transition-all duration-500"
                  >{{ !psMatched[i] ? '不匹配 · 跳过' : psStep >= 4 ? '已收到 ✓' : psStep === 3 ? '接收中' : '订阅中' }}</span>
                </div>
                <p class="text-[10px] font-mono text-slate-500 mb-1">topics: {{ sub.topics.join(', ') }}</p>
                <p
                  :class="!psMatched[i] ? 'text-slate-400' : psStep >= 4 ? 'text-emerald-700' : psStep === 3 ? 'text-cyan-700' : 'text-slate-400'"
                  class="text-[10px] font-mono transition-all duration-500"
                >{{ !psMatched[i] ? '未订阅该 Topic，不会被调用' : psStep >= 4 ? '执行 ' + sub.handler : psStep === 3 ? '收到 payload…' : '等待 ' + sub.name + ' 相关事件' }}</p>
              </div>

              <!-- 消息包：Publisher → Broker -->
              <div
                class="absolute w-4 h-4 rounded-full bg-cyan-500 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-20"
                :style="{
                  left: psStep === 1 ? '12%' : '50%',
                  top: '50%',
                  opacity: psStep === 1 || psStep === 2 ? 1 : 0
                }"
              ></div>

              <!-- 消息包：Broker → 匹配订阅者 -->
              <template v-for="(sub, i) in psSubs" :key="'pkt-' + sub.name">
                <div
                  v-if="psMatched[i]"
                  class="absolute w-4 h-4 rounded-full bg-fuchsia-500 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-20"
                  :style="{
                    left: psStep >= 3 ? '77%' : '50%',
                    top: psStep >= 3 ? sub.y + '%' : '50%',
                    opacity: psStep === 2 || psStep === 3 ? 1 : 0
                  }"
                ></div>
              </template>
            </div>
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[140px]">
          <p class="text-slate-400 mb-2">// Broker 路由日志（与上方节点高亮同步）</p>
          <p v-if="psStep === 0" class="text-slate-500">等待点击「播放」或「下一步」：Publisher 准备 publish('{{ psTopic }}', payload) ...</p>
          <p
            v-for="(line, i) in psLogLines"
            :key="'pslog-' + i"
            class="leading-6 transition-all duration-500"
            :class="line.cls"
          >{{ line.text }}</p>
          <p v-if="psStep >= 4" class="text-emerald-300 mt-1">✓ 本轮路由结束：{{ psMatchedCount }} 个订阅者收到，{{ psSubs.length - psMatchedCount }} 个被跳过</p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：消息包从 Publisher 到 Broker 只有<strong>一跳</strong>，Publisher 根本不知道右边有几个订阅者；
          真正决定「谁收到」的是 Broker 路由表里的 <code class="bg-slate-100 text-slate-700 px-1 rounded text-xs font-mono">topic → 订阅者集合</code> 映射。
          切换 Topic 试试：同一套节点和代码，只换一个事件名，命中名单就完全不同。
        </p>
      </section>

      <!-- 5. 动画演示二：解耦全景 / 新增订阅者 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：解耦全景——新增订阅者无需改发布者
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          场景：订单支付成功后发布一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">order:paid</code>，多个下游同时收到消息。
          点击「＋ 新增订阅者」，观察新订阅者如何直接接入 Broker 开始收消息——左边的 <strong>Publisher 卡片和 Broker 核心代码都不需要改一行</strong>。
          点击「▶ 播放广播 / ⏭ 下一步」可以把同一条消息广播给当前所有订阅者；每一轮广播日志里都会标注「改动 0 行」。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full font-mono">Topic: order:paid</span>
          <span class="bg-fuchsia-50 text-fuchsia-700 px-2.5 py-1 rounded-full">当前订阅者：{{ ps2Subs.length }} / {{ psPool.length }}</span>
          <span class="bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-full">Publisher 改动：0 行</span>
          <span class="bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-full">Broker 核心改动：0 行</span>
          <span
            :class="ps2Playing ? 'bg-emerald-50 text-emerald-700' : ps2Step >= ps2MaxStep ? 'bg-cyan-50 text-cyan-700' : ps2Step > 0 ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500'"
            class="px-2.5 py-1 rounded-full font-mono"
          >{{ ps2PhaseLabel }}</span>
        </div>

        <p class="text-xs text-slate-500 mb-3">当前步骤：{{ ps2StepText }}</p>

        <div class="flex flex-wrap gap-2 mb-5">
          <button
            @click="addPsSubscriber"
            :disabled="ps2Count >= psPool.length"
            :class="ps2Count >= psPool.length ? 'bg-slate-100 text-slate-400 cursor-not-allowed' : 'bg-fuchsia-500 text-white'"
            class="px-4 py-2 rounded-lg text-sm font-medium active:scale-95 transition-all duration-150"
          >＋ 新增订阅者</button>
          <button
            @click="playPs2"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >▶ 播放广播</button>
          <button
            @click="nextPs2"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >⏭ 下一步</button>
          <button
            @click="resetPs2"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <div class="overflow-x-auto">
            <div class="relative h-[380px] min-w-[680px]">

              <!-- 连线 -->
              <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 100 100" preserveAspectRatio="none">
                <line x1="17" y1="50" x2="41" y2="50" stroke="#94a3b8" stroke-width="1.4" vector-effect="non-scaling-stroke" />
                <line
                  v-for="(sub, i) in ps2Subs"
                  :key="'line2-' + sub.name"
                  x1="59"
                  y1="50"
                  x2="77"
                  :y2="ps2PosY(i)"
                  :stroke="ps2Step >= 3 ? '#06b6d4' : '#cbd5e1'"
                  stroke-width="1.4"
                  vector-effect="non-scaling-stroke"
                  class="transition-all duration-500"
                />
              </svg>

              <!-- Publisher -->
              <div
                :class="[
                  'absolute left-[2%] top-1/2 -translate-y-1/2 w-[150px] rounded-2xl border-2 p-3 text-center transition-all duration-500 z-10',
                  ps2Step === 1
                    ? 'border-cyan-500 bg-cyan-50 shadow-lg shadow-cyan-200 scale-105'
                    : ps2Step >= 2
                      ? 'border-emerald-400 bg-emerald-50'
                      : 'border-slate-300 bg-white'
                ]"
              >
                <p class="text-[10px] font-mono text-slate-500 mb-1">«Publisher»</p>
                <p class="text-sm font-bold text-slate-800 mb-1">🏭 支付服务</p>
                <p class="text-[10px] font-mono text-slate-500 mb-2">publish('order:paid', order)</p>
                <p class="text-[10px] text-emerald-600 font-medium">代码改动：0 行 ✓</p>
                <p
                  :class="ps2Step === 1 ? 'text-cyan-700' : ps2Step >= 2 ? 'text-emerald-600' : 'text-slate-400'"
                  class="text-[10px] font-mono mt-1 transition-all duration-500"
                >{{ ps2Step === 0 ? '等待发布…' : ps2Step === 1 ? 'emit 中…' : '发布完成，不知道谁在听' }}</p>
              </div>

              <!-- Broker -->
              <div
                :class="[
                  'absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 w-[210px] rounded-2xl border-2 p-3 transition-all duration-500 z-10',
                  ps2Step === 2
                    ? 'border-fuchsia-500 bg-fuchsia-50 shadow-lg shadow-fuchsia-200 scale-105'
                    : ps2Step >= 3
                      ? 'border-fuchsia-400 bg-fuchsia-50'
                      : 'border-slate-300 bg-white'
                ]"
              >
                <p class="text-[10px] font-mono text-slate-500 mb-1 text-center">«Broker / EventBus»</p>
                <p class="text-sm font-bold text-slate-800 mb-2 text-center">🛰️ 路由中心</p>
                <div class="bg-white/70 border border-fuchsia-200 rounded-lg p-2 mb-2">
                  <p class="text-[10px] font-mono text-fuchsia-700">subscriptions</p>
                  <p class="text-[11px] font-mono text-slate-700 mt-1">'order:paid' → [ {{ ps2Subs.length }} 个处理器 ]</p>
                </div>
                <p class="text-[10px] text-emerald-600 font-medium text-center">Broker 核心改动：0 行 ✓</p>
                <p
                  :class="ps2Step >= 2 ? 'text-fuchsia-700 font-semibold' : 'text-slate-400'"
                  class="text-[10px] mt-1 text-center font-mono transition-all duration-500"
                >{{ ps2Step < 2 ? '等待消息…' : ps2Step === 2 ? '查表：order:paid → ' + ps2Subs.length + ' 个' : '广播给 ' + ps2Subs.length + ' 个订阅者' }}</p>
              </div>

              <!-- Subscribers -->
              <div
                v-for="(sub, i) in ps2Subs"
                :key="sub.name"
                :style="{ top: ps2PosY(i) + '%' }"
                :class="[
                  'absolute left-[77%] -translate-y-1/2 w-[200px] rounded-xl border-2 p-2.5 transition-all duration-500 z-10',
                  ps2Step >= 4
                    ? 'border-emerald-400 bg-emerald-50 shadow-md'
                    : ps2Step === 3
                      ? 'border-cyan-500 bg-cyan-50 shadow-lg shadow-cyan-200 scale-105'
                      : ps2NewIdx === i
                        ? 'border-fuchsia-400 bg-fuchsia-50 ring-4 ring-fuchsia-100'
                        : 'border-slate-200 bg-white'
                ]"
              >
                <div class="flex items-center justify-between mb-1">
                  <span class="text-xs font-semibold text-slate-800">{{ sub.icon }} {{ sub.name }}</span>
                  <span
                    :class="ps2Step >= 4 ? 'bg-emerald-500 text-white' : ps2Step === 3 ? 'bg-cyan-500 text-white' : ps2NewIdx === i ? 'bg-fuchsia-500 text-white' : 'bg-slate-100 text-slate-500'"
                    class="text-[10px] px-2 py-0.5 rounded-full font-medium transition-all duration-500"
                  >{{ ps2Step >= 4 ? '已收到 ✓' : ps2Step === 3 ? '接收中' : ps2NewIdx === i ? '新订阅' : '已订阅' }}</span>
                </div>
                <p class="text-[10px] font-mono text-slate-500 mb-1">on('order:paid', handler)</p>
                <p
                  :class="ps2Step >= 4 ? 'text-emerald-700' : ps2Step === 3 ? 'text-cyan-700' : 'text-slate-400'"
                  class="text-[10px] font-mono transition-all duration-500"
                >{{ ps2Step >= 4 ? '执行 ' + sub.handler : ps2Step === 3 ? '收到 payload…' : sub.handler }}</p>
              </div>

              <!-- 消息包：Publisher → Broker -->
              <div
                class="absolute w-4 h-4 rounded-full bg-cyan-500 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-20"
                :style="{
                  left: ps2Step === 1 ? '12%' : '50%',
                  top: '50%',
                  opacity: ps2Step === 1 || ps2Step === 2 ? 1 : 0
                }"
              ></div>

              <!-- 消息包：Broker → 所有订阅者 -->
              <div
                v-for="(sub, i) in ps2Subs"
                :key="'pkt2-' + sub.name"
                class="absolute w-4 h-4 rounded-full bg-fuchsia-500 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-20"
                :style="{
                  left: ps2Step >= 3 ? '77%' : '50%',
                  top: ps2Step >= 3 ? ps2PosY(i) + '%' : '50%',
                  opacity: ps2Step === 2 || ps2Step === 3 ? 1 : 0
                }"
              ></div>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 mb-4 text-xs">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-3 text-cyan-800 leading-relaxed">
            <strong>① 发布者零改动：</strong>Publisher 只调一次 <code class="bg-cyan-100 px-1 rounded font-mono">publish('order:paid', order)</code>，它永远不知道有几个订阅者。
          </div>
          <div class="bg-fuchsia-50 border border-fuchsia-200 rounded-xl p-3 text-fuchsia-800 leading-relaxed">
            <strong>② Broker 零改动：</strong>新增订阅者只是在路由表里多加一个 handler，路由逻辑与分发代码保持原样。
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3 text-emerald-800 leading-relaxed">
            <strong>③ 订阅者一行接入：</strong>新服务只需 <code class="bg-emerald-100 px-1 rounded font-mono">bus.on('order:paid', handler)</code>，立即开始收消息。
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[150px]">
          <p class="text-slate-400 mb-2">// 解耦全景日志</p>
          <p class="text-cyan-300">[Publisher] publish('order:paid', {{ '{ orderId: "A1024", amount: 199 }' }}) —— 代码未改动</p>
          <p
            :class="ps2Step >= 2 ? 'text-fuchsia-300' : 'text-slate-600'"
            class="leading-6 transition-all duration-500"
          >[Broker] route('order:paid') → {{ ps2Subs.length }} 个订阅者 —— 核心未改动</p>
          <p
            v-for="(sub, i) in ps2Subs"
            :key="'log2-' + sub.name"
            :class="ps2Step >= 3 ? 'text-emerald-300' : 'text-slate-600'"
            class="leading-6 transition-all duration-500"
          >[{{ sub.name }}] {{ ps2Step >= 3 ? '收到消息 → ' + sub.handler + ' ✓' : '已订阅，等待消息…' }}</p>
          <p v-if="ps2Added > 0" class="text-amber-300 mt-1">＋ 已新增 {{ ps2Added }} 个订阅者：只需在订阅者侧加一行 subscribe，无一处改动 Publisher / Broker</p>
          <p v-if="ps2Step >= 4" class="text-emerald-300 mt-1">✓ 广播完成：{{ ps2Subs.length }} 个订阅者全部收到同一条消息</p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：无论右侧是 2 个还是 4 个订阅者，左侧 Publisher 卡片上的「代码改动：0 行」始终不变。
          对比观察者模式——如果新订阅者需要一种新的通知时机或新的事件类型，Subject 往往得跟着改；
          而发布订阅里，扩展被收敛到「新订阅者自己订阅一个已有事件」或「新增一种事件名」上，发布者与 Broker 都不用动。
        </p>
      </section>

      <!-- 6. 实现一：TS EventBus 基础 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码一：从零写出 EventBus（TypeScript）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          核心数据结构是一张 <strong>Topic → 回调集合</strong>的 Map。几个关键设计点：
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code> 防止同一回调重复注册；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">on()</code> 返回<strong>退订函数</strong>，让调用方无需保存原 handler 引用；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">once()</code> 用一层包装实现只触发一次；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">publish()</code> 先拷贝快照再遍历，防止回调里 on/off 改坏迭代。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="eventBusBasicCode" title="event-bus-basic.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（订阅顺序即执行顺序）：</p>
        <div class="mb-4">
          <Code language="bash" :code="eventBusBasicOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>on 返回 cleanup</strong>：相比 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">off(topic, fn)</code>，返回退订函数对匿名回调特别友好，也适合在 Vue 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onUnmounted</code> 里统一清理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>once 的包装技巧</strong>：先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">off</code> 再调用原始 handler，保证即使 handler 内部抛错也不会被重复触发。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>快照遍历</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Array.from(set)</code> 之后即使回调里退订自己或订阅新回调，也不会导致本次遍历跳过元素或死循环。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常隔离</strong>：每个 handler 包在 try/catch 中并记录日志，一个订阅者出错不影响后续订阅者收到消息；publish 返回实际成功投递的数量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>空 Topic 清理</strong>：当某个 Topic 的订阅者集合清空后把 key 一起删掉，避免路由表里堆积无用的空数组。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这段实现几乎就是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt</code> 的迷你版：mitt 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">on</code> 同样返回 <code class="bg-purple-100 px-1 rounded text-xs font-mono">off</code> 函数，内部也是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ [event]: handler[] }</code>。
            Node 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventEmitter</code> 多了一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">maxListeners</code> 告警，防止同一个事件挂太多监听器导致内存泄漏。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把这套 Map + Set 翻译成 Go，就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]map[int]Handler</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.RWMutex</code>；
            JS 的单线程让「拷贝快照」成为关键细节，而 Go 的并发环境还要给读写都加锁，并注意把 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Publish</code> 的慢回调挪到 goroutine 里。
          </p>
        </aside>
      </section>

      <!-- 7. 实现二：类型安全 + 异步队列 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实现代码二：类型安全 EventBus 与异步队列（TypeScript）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          字符串 topic 最大的坑是拼错事件名、传错 payload 形状，编译器却不管。做法是定义一个
          <strong>事件契约表</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AppEvents</code>，把 topic 与 payload 类型绑定；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">on</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">emit</code> 用泛型
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">K extends keyof AppEvents</code> 约束。
          再在它之上加一个<strong>异步队列</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">emitAsync</code> 只负责入队并返回，由后台微任务按顺序排空队列。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="typedBusCode" title="typed-event-bus.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（注意同步 `emit` 与异步 `emitAsync` 的顺序差异）：</p>
        <div class="mb-4">
          <Code language="bash" :code="typedBusOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>编译期约束</strong>：调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bus.emit('order:paid', { orderId: 'A1' })</code> 少传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">amount</code> 会直接报类型错误；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bus.emit('order:payed', ...)</code> 拼错 topic 也报错。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件契约集中维护</strong>：所有事件名和负载类型集中在一处，相当于后端 proto / AsyncAPI 的极简版；前后端 / 模块之间可以对着一张表对齐。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同步 vs 异步</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">emit</code> 会等所有 handler 同步部分执行完才返回；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">emitAsync</code> 先把任务塞进队列，调用方立即返回，适合「主流程不被通知拖慢」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异步队列的坑</strong>：真实项目里要处理失败重试、顺序、并发上限；生产级可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">p-queue</code> 或直接交给后端消息队列，别自己写无限增长的数组。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：异步 handler 不会被 emit 等待</strong><br/>
            如果订阅者本身是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">async</code> 函数，<code class="bg-amber-100 px-1 rounded text-xs font-mono">emit()</code> 只调用了它并拿到一个 Promise，并不知道它内部什么时候完成，更不会等它。
            如果你需要「等所有订阅者处理完」，得让 handler 返回 Promise 并用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Promise.allSettled</code> 聚合，或者显式提供 <code class="bg-amber-100 px-1 rounded text-xs font-mono">emitAsyncAndWait</code>。
            另外，在异步回调里用了已被销毁的组件状态，这是前端「幽灵更新」的高发区。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>不需要一上来就写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">emitAsync</code>。
            大多数前端场景同步 <code class="bg-blue-100 px-1 rounded text-xs font-mono">emit</code> 就够用，而且调试更直观；
            只有当你发现发布方（比如支付按钮点击、动画帧回调）被某个慢订阅者拖慢，或者订阅者需要独立失败重试时，再升级成异步队列或后端 MQ。
          </p>
        </aside>
      </section>

      <!-- 8. 实现三：Go EventBus -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实现代码三：Go 用 channel + 订阅表实现 EventBus
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 版本的 Broker 由三部分组成：<strong>订阅表</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map[topic]map[subscriptionID]Handler</code>（用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.RWMutex</code> 保护）、
          <strong>事件队列</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chan Event</code>（带缓冲，让 Publish 不阻塞）、
          以及一个<strong>dispatch goroutine</strong>（循环从队列取事件、查表、为每个订阅者启 goroutine 调用）。
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Unsubscribe</code> 用订阅 ID 精确移除，避免函数值不可比较的问题。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goBusCode" title="main.go" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（并发 goroutine 执行，行顺序可能变化，但事件不会丢）：</p>
        <div class="mb-4">
          <Code language="bash" :code="goBusOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>读锁下拷贝 handler 切片</strong>：dispatch 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RLock</code> 里把订阅者复制到局部 slice 后立刻 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RUnlock</code>，再执行回调；否则回调里调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Subscribe</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Unsubscribe</code> 会死锁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每个 handler 独立 goroutine</strong>：一个慢 handler 不会阻塞同事件的其他订阅者；代价是输出顺序不确定，需要顺序时用同一个 worker 串行调用，或按 topic 分片。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Publish 只入队</strong>：带缓冲 channel 写满时才会阻塞，相当于一个简单的背压；生产环境会配合 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select { case b.queue &lt;- evt: default: 丢弃并告警 }</code> 做降级。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>优雅关闭</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Close()</code> 关闭队列后由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaitGroup.Wait()</code> 等待正在执行的 handler 结束；更完整的实现会用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">context.Context</code> 通知 handler 取消。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对比 mq</strong>：进程内 Hub 没有持久化，进程退出队列里的事件就丢了；需要「至少一次」投递时，把 Publish 换成写 Kafka/NATS，订阅表换成 consumer group。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这段代码把 Go 的并发原语用齐了：<code class="bg-teal-100 px-1 rounded text-xs font-mono">map</code> 做订阅表、<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.RWMutex</code> 做读写保护、<code class="bg-teal-100 px-1 rounded text-xs font-mono">chan</code> 做异步队列与背压、<code class="bg-teal-100 px-1 rounded text-xs font-mono">goroutine + WaitGroup</code> 做并发分发与退出等待。
            它和 <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 的中间件链不同：中间件是「请求依次穿过处理器」，EventBus 是「一个事件扇出给多个订阅者」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>如果后面要换成 NATS/Kafka，尽量让业务代码只依赖一个窄接口：
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Publish(ctx, topic, payload)</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Subscribe(topic, handler) (cancel, error)</code>。
            进程内实现和外部 MQ 都实现这个接口，单元测试用内存版，生产换 MQ，业务代码一行不用改。</p>
        </aside>
      </section>

      <!-- 9. Godot 信号总线 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          游戏实战：Godot + C# 的全局信号总线（EventBus）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">signal</code> 天生像观察者：节点之间直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">connect</code>，发送方持有接收方的 Callable。
          当你想让「战斗系统发事件、UI/音效/任务各自听」时，可以建一个 Autoload 的 <strong>SignalBus</strong> 作为 Broker：
          发布者调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalBus.Instance.PublishOrderPaid(...)</code>，
          订阅者用 C# 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code> 挂上强类型回调，节点离开场景树时在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree()</code> 里退订。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotBusCode" title="SignalBus.cs / UiController.cs / PaymentService.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（一条支付事件同时驱动 UI、音效与任务系统）：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotBusOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Autoload 单例</strong>：在 Project Settings → Autoload 里把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalBus.cs</code> 注册为全局节点；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree()</code> 中赋值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance</code>，任意场景都能访问。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>强类型 event</strong>：相比字符串 topic，C# <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event Action&lt;OrderPaidEvent&gt;</code> 有编译期检查；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">record</code> 定义不可变负载，避免订阅者互相修改同一个对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生命周期纪律</strong>：Godot 节点被 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">queue_free()</code> 后，如果没 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code>，SignalBus 的 event 仍持有它的方法引用，导致泄漏或访问已释放节点；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 中订阅、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 中退订，成对出现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>顺序与异常</strong>：C# 事件按订阅顺序同步执行，任一订阅者抛异常会中断后面的订阅者。关键事件可以在 Bus 里遍历 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetInvocationList()</code> 逐个 try/catch；或者约定事件只做轻量通知，重逻辑交给下一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code> / 协程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>局部事件优先用原生 signal</strong>：父节点通知自己的子节点（如血条 UI 跟随角色）、一次性动画结束回调，直接用 Godot 原生 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code> 即可，不必都塞进全局 Bus。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Godot 的 SignalBus 等同于前端的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt</code> 全局 bus；原生 <code class="bg-purple-100 px-1 rounded text-xs font-mono">[Signal]</code> 更像 DOM 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener</code>——绑定在某个节点上。
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_ExitTree()</code> 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">-=</code>，等价于 Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onUnmounted(() => bus.off(...))</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Autoload 不是「重启就安全」</strong><br/>
            场景重新加载、编辑器热重载或手动替换 Autoload 节点时，订阅者缓存的旧引用可能指向已释放实例。
            不要在订阅者里长期缓存 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SignalBus.Instance</code> 副本，每次使用时访问静态属性；
            如果某个系统会跨场景常驻，确保只在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_EnterTree</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">_ExitTree</code> 里成对订阅退订，或者在重新进入场景时先 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-=</code> 再 <code class="bg-amber-100 px-1 rounded text-xs font-mono">+=</code> 防重复。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查清单
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          发布订阅写起来简单，但线上事故往往出在「退订、异常、命名、异步」这几件小事上。下面按发生频率从高到低排列。
        </p>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忘记退订，导致内存泄漏 / 幽灵更新</strong>：事件总线持有回调 = 持有组件实例。组件卸载、节点释放、请求结束后没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">off()</code>，旧回调仍会在下次事件时执行，访问已销毁的状态。Vue 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onUnmounted</code>，Godot 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree()</code>，Go 用订阅 ID / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">context</code> 取消。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>同步遍历时修改订阅集合</strong>：handler 内部退订自己或订阅新回调，如果直接遍历原数组/Set，可能跳过下一个订阅者或陷入死循环。必须像文中的实现一样先拷贝快照再遍历。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>事件命名随意、没有契约</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">paid</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">order_paid</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">orderPaid</code> 混用，拼错一个字母就静默不触发。用统一前缀 + 冒号分层，或像 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AppEvents</code> 那样集中声明类型。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把命令伪装成事件</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">'send_email'</code> 表达的是命令，容易出现「谁来发、发几次、失败了算谁的」的争议；改用事实事件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">'user:registered'</code>，由邮件服务自己决定是否欢迎邮件。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>没有异常隔离</strong>：同步 publish 中一个订阅者 throw，后面的订阅者全部收不到消息，且异常冒到发布者业务代码里。每个回调单独 try/catch（前端/TS），Go 里独立 goroutine + recover，C# 里遍历 invocation list。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把 EventBus 当全局数据库 / 万能胶水</strong>：系统里任何模块都 emit，谁都在 on，最后没人知道一个按钮点击会触发多少逻辑。约束：按业务域拆 Bus；一个事件尽量只表达一个事实；关键链路同步展示或记录 traceId。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>误以为事件一定按发布顺序到达消费者（跨进程场景）</strong>：Kafka 单分区内有序，但多分区/多消费者并发时不保证；NATS 核心默认是至多一次。需要顺序就按 key 路由到同一分区，需要可靠就开启持久化与手动 ack，并做幂等。</span></li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可能原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复方向</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">事件「偶尔」不触发</td>
                <td class="px-4 py-2 border border-slate-200">topic 拼写不一致；订阅晚于发布；异步场景消息被丢弃</td>
                <td class="px-4 py-2 border border-slate-200">集中事件常量/类型；确认订阅初始化时机；开启持久化与 ack</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">页面切换后控制台报错 / 无限请求</td>
                <td class="px-4 py-2 border border-slate-200">组件卸载未退订，旧回调仍响应事件</td>
                <td class="px-4 py-2 border border-slate-200">on 返回的 cleanup 放进 onUnmounted / _ExitTree</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">一个下游异常导致其他下游没收到</td>
                <td class="px-4 py-2 border border-slate-200">同步遍历无异常隔离</td>
                <td class="px-4 py-2 border border-slate-200">逐回调 try/catch；或异步分发、独立 goroutine</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">同一事件重复处理 / 重复扣款</td>
                <td class="px-4 py-2 border border-slate-200">消息重试、重复投递，消费者没有幂等</td>
                <td class="px-4 py-2 border border-slate-200">负载带全局唯一 eventId，消费端做去重表</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">publish 很慢，主流程被拖住</td>
                <td class="px-4 py-2 border border-slate-200">同步 EventBus 里混入了慢操作（网络、IO）</td>
                <td class="px-4 py-2 border border-slate-200">改成异步队列 / goroutine，或把慢操作交给消息队列</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：订阅者顺序不是契约</strong><br/>
            即使内存 EventBus 按注册顺序同步调用，也不要把业务逻辑建立在「A 订阅者一定比 B 先执行」上。
            一旦将来换成异步队列、并发 goroutine 或 Kafka，顺序假设就会崩。需要顺序时，把两个动作合成一个订阅者，或显式用状态/事务保证先后。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给 EventBus 定四条团队纪律——
            ① 订阅一定用返回的清理函数，并在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">onUnmounted</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_ExitTree</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">defer cancel()</code> 里调用；
            ② 事件名统一 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">领域:过去式</code> 并有类型声明；
            ③ emit 里的 handler 做异常隔离，返回投递计数方便排查；
            ④ 事件只传递必要的事实数据（ID + 关键字段），不要传整个可变对象 / DOM 节点 / 数据库连接。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查「事件到底发没发、谁收到了」时，可以临时给 Bus 加一个全局拦截器：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">bus.onAny((topic, payload, count) =&gt; console.debug(topic, payload, count))</code>，
            或者在后端给每条事件注入 traceId 并打结构化日志。比在几十个 handler 里各自 console.log 高效得多。
          </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话定义</strong>：发布者把事件按 Topic 交给 Broker，Broker 查路由表只投递给订阅了该 Topic 的订阅者；双方互不相识，只共享事件契约。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个角色</strong>：Publisher、Subscriber、Broker/EventBus、Topic/Event。核心职责是「Broker 按 Topic 路由」，少了 Broker 就退回成观察者或直接调用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>解耦的本质</strong>：依赖从「发布者 → 每个接收者」变成「发布者 → Broker ← 订阅者」的星形；新增订阅者只改自己这一端，发布者与 Broker 核心零改动。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同步还是异步是投递策略</strong>：内存 EventBus 常同步分发、调试直观；跨进程/需要削峰、重试、持久化时用消息队列异步投递，但要处理幂等、乱序与积压。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个必备健壮性</strong>：on 返回退订函数 + 销毁时成对清理；publish 前拷贝快照 + 逐回调异常隔离；事件契约集中声明（类型表/常量），避免拼写错误静默失效。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨端对应</strong>：前端 mitt / EventEmitter / CustomEvent / BroadcastChannel；Go 自写 Hub + channel 或 NATS/Kafka/Redis Pub/Sub；Godot 用 Autoload SignalBus + C# event，原生 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 留给局部通信。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>使用边界</strong>：一对多、发送方不该认识接收方、结果不必立即返回时用它；明确的一对一调用、需要同步返回值或强事务时，直接调用更清晰。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇 <Link :route="'PublishSubscribeAndObserverDifference'" text="发布订阅与观察者模式区别" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />
          会把观察者模式和发布订阅放在同一张对照表里：到底有没有 Broker、耦合方向有何不同、什么时候该选哪一种，一次讲清。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把今天的全部内容收回前端：<code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt.on</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">off</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">emit</code> 是日常最常用的发布订阅；
            浏览器 <code class="bg-purple-100 px-1 rounded text-xs font-mono">CustomEvent</code> 是内置的 topic + detail 事件；<code class="bg-purple-100 px-1 rounded text-xs font-mono">BroadcastChannel</code> 是跨标签页的 Broker。
            记住「订阅 → 发布 → 路由 → 退订」四段式，你在任何项目里都能快速看懂、也更容易写出不漏退订的事件机制。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Observer'" text="← 上一节：观察者模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
        <Link :route="'PublishSubscribeAndObserverDifference'" text="下一节：发布订阅与观察者模式区别 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: "sec-1", name: "概念与问题" },
  { id: "sec-2", name: "结构与角色" },
  { id: "sec-3", name: "详细适用场景" },
  { id: "sec-4", name: "动画一：Topic 路由" },
  { id: "sec-5", name: "动画二：解耦与新增订阅" },
  { id: "sec-6", name: "实现一：EventBus 基础" },
  { id: "sec-7", name: "实现二：类型与异步" },
  { id: "sec-8", name: "实现三：Go EventBus" },
  { id: "sec-9", name: "Godot 信号总线" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

// ---------------- 代码常量 ----------------
const problemCode = `// ❌ 没有 Broker：支付服务必须认识所有下游
class PaymentService {
  constructor(
    private inventory: InventoryService,
    private mail: MailService,
    private analytics: AnalyticsService,
  ) {}

  onPaid(order: Order) {
    this.inventory.deduct(order)          // 写死：扣库存
    this.mail.sendReceipt(order)          // 写死：发邮件
    this.analytics.track('paid', order)   // 写死：埋点
    // 新增「积分服务」？回来改 PaymentService……
  }
}

// ✅ 发布订阅：发布者只认 topic，订阅者自己接入
bus.publish('order:paid', order)

bus.on('order:paid', (order: Order) => inventory.deduct(order))
bus.on('order:paid', (order: Order) => mail.sendReceipt(order))
bus.on('order:paid', (order: Order) => analytics.track('paid', order))
// 新增积分服务：只在积分模块加一行 bus.on('order:paid', ...)`

const conceptDiagram = `                ┌──────────────────────────────┐
                │        Broker / EventBus      │
                │ 路由表:                        │
                │   'order:paid'      → [A, C]  │
                │   'user:registered' → [B, C]  │
                └───────▲──────────────┬───────┘
                        │              │ 按 Topic 查表投递
    publish(topic,data) │              ├──────────────► [A] 订单服务
                        │              ├──────────────► [B] 邮件服务
  ┌───────────────┐     │              └──────────────► [C] 日志服务
  │  Publisher    │─────┘
  │ 支付服务       │                 每个订阅者只登记自己关心的 Topic
  └───────────────┘                 发布者不知道订阅者存在（星形依赖）

  关键：依赖方向是 Publisher → Broker ← Subscriber
        同步 / 异步只是 Broker 的投递策略，不是模式定义`

const structureDiagram = `┌──────────────────┐        ┌───────────────────────────┐
│   Publisher      │        │        Broker             │
├──────────────────┤        ├───────────────────────────┤
│ + publish(topic, │───────▶│ - routes: Map<topic, Set> │
│     payload)     │  一次   │ + subscribe(topic, fn)    │
└──────────────────┘  投递   │ + unsubscribe(topic, fn)  │
                             │ + dispatch(topic, payload)│
                             └──────┬─────────┬──────────┘
                                    │ 查表    │ 查表
                        ┌───────────▼──┐  ┌───▼────────────┐
                        │ Subscriber A │  │ Subscriber B   │
                        │ 订单服务      │  │ 邮件服务        │
                        └──────────────┘  └────────────────┘
                        ▲ 只订阅 order:paid   ▲ 只订阅 user:registered

  依赖方向：Publisher → Broker ← Subscriber（双方互不持有引用）`

const eventBusBasicCode = `type Handler<T = unknown> = (payload: T) => void
type OrderPaid = { orderId: string; amount: number }

class EventBus {
  private handlers = new Map<string, Set<Handler>>()

  // 订阅：返回一个退订函数，调用方无需保存原 handler
  on<T = unknown>(topic: string, handler: Handler<T>): () => void {
    let set = this.handlers.get(topic)
    if (!set) {
      set = new Set()
      this.handlers.set(topic, set)
    }
    set.add(handler as Handler)
    return () => this.off(topic, handler)
  }

  // 只触发一次：先退订再执行
  once<T = unknown>(topic: string, handler: Handler<T>): () => void {
    const wrapper: Handler = (payload) => {
      this.off(topic, wrapper)
      handler(payload)
    }
    return this.on(topic, wrapper)
  }

  off<T = unknown>(topic: string, handler: Handler<T>): void {
    const set = this.handlers.get(topic)
    if (!set) return
    set.delete(handler as Handler)
    if (set.size === 0) this.handlers.delete(topic) // 空 topic 一起清理
  }

  publish<T = unknown>(topic: string, payload: T): number {
    const set = this.handlers.get(topic)
    if (!set || set.size === 0) return 0
    // 拷贝快照：回调里可能 on/off，避免遍历中集合被改动
    const snapshot = Array.from(set)
    let delivered = 0
    for (const handler of snapshot) {
      try {
        handler(payload)
        delivered++
      } catch (err) {
        // 异常隔离：一个订阅者出错不影响后面的订阅者
        console.error('[EventBus] handler error:', topic, err)
      }
    }
    return delivered
  }
}

const bus = new EventBus()

const offLogger = bus.on<OrderPaid>('order:paid', (order) => {
  console.log('[logger] order paid:', order.orderId, order.amount)
})
bus.on<OrderPaid>('order:paid', (order) => {
  console.log('[inventory] deduct stock for', order.orderId)
})
bus.once<OrderPaid>('order:paid', (order) => {
  console.log('[welcome] first-time bonus for', order.orderId)
})

console.log('delivered =', bus.publish('order:paid', { orderId: 'A1024', amount: 199 }))
offLogger()
console.log('delivered =', bus.publish('order:paid', { orderId: 'A1025', amount: 99 }))`

const eventBusBasicOutput = `[logger] order paid: A1024 199
[inventory] deduct stock for A1024
[welcome] first-time bonus for A1024
delivered = 3
[inventory] deduct stock for A1025
delivered = 2`

const typedBusCode = `// 1) 事件契约：topic 与 payload 类型一一对应
interface AppEvents {
  'order:paid': { orderId: string; amount: number }
  'user:registered': { userId: string; email: string }
}

type Listener<T> = (payload: T) => void
type AnyListener = (payload: never) => void

class TypedEventBus {
  private map = new Map<keyof AppEvents, Set<AnyListener>>()

  on<K extends keyof AppEvents>(topic: K, listener: Listener<AppEvents[K]>): () => void {
    let set = this.map.get(topic)
    if (!set) {
      set = new Set()
      this.map.set(topic, set)
    }
    set.add(listener as AnyListener)
    return () => {
      set!.delete(listener as AnyListener)
      if (set!.size === 0) this.map.delete(topic)
    }
  }

  emit<K extends keyof AppEvents>(topic: K, payload: AppEvents[K]): number {
    const set = this.map.get(topic)
    if (!set) return 0
    let count = 0
    for (const raw of Array.from(set)) {
      ;(raw as Listener<AppEvents[K]>)(payload)
      count++
    }
    return count
  }
}

// 2) 异步队列：emitAsync 只入队，调用方立即返回
class AsyncEventBus extends TypedEventBus {
  private queue: Array<() => void> = []
  private draining = false

  emitAsync<K extends keyof AppEvents>(topic: K, payload: AppEvents[K]): void {
    this.queue.push(() => {
      this.emit(topic, payload)
    })
    void this.drain()
  }

  // 按入队顺序在微任务中排空：不阻塞发布方
  private async drain(): Promise<void> {
    if (this.draining) return
    this.draining = true
    while (this.queue.length > 0) {
      const task = this.queue.shift()!
      await Promise.resolve().then(task)
    }
    this.draining = false
  }
}

const asyncBus = new AsyncEventBus()

asyncBus.on('user:registered', async (u) => {
  await new Promise<void>((resolve) => setTimeout(resolve, 20))
  console.log('[mail] welcome ->', u.email)
})
asyncBus.on('user:registered', (u) => {
  console.log('[profile] init ->', u.userId)
})

asyncBus.emitAsync('user:registered', { userId: 'u7', email: 'a@b.com' })
console.log('[caller] publish returned, main thread free')

// 编译期保护（取消注释会报错）：
// asyncBus.emit('order:paid', { orderId: 'A1' })        // 缺少 amount
// asyncBus.emit('order:payed', { orderId: 'A1', amount: 1 }) // topic 拼错`

const typedBusOutput = `[caller] publish returned, main thread free
[profile] init -> u7
[mail] welcome -> a@b.com

说明：
- emitAsync 立即返回，发布方日志最先打印
- [profile] 是同步 handler，在微任务里最先执行
- [mail] 内部 await 了 20ms，最后才打印`

const goBusCode = `package main

import (
	"fmt"
	"sync"
)

type Event struct {
	Topic string
	Data  any
}

type Handler func(Event)

type EventBus struct {
	mu       sync.RWMutex
	handlers map[string]map[int]Handler // topic -> (订阅ID -> 回调)
	nextID   int
	queue    chan Event
	wg       sync.WaitGroup
}

func NewEventBus(buffer int) *EventBus {
	b := &EventBus{
		handlers: make(map[string]map[int]Handler),
		queue:    make(chan Event, buffer),
	}
	go b.dispatch()
	return b
}

func (b *EventBus) Subscribe(topic string, h Handler) int {
	b.mu.Lock()
	defer b.mu.Unlock()
	if b.handlers[topic] == nil {
		b.handlers[topic] = make(map[int]Handler)
	}
	id := b.nextID
	b.nextID++
	b.handlers[topic][id] = h
	return id
}

func (b *EventBus) Unsubscribe(topic string, id int) {
	b.mu.Lock()
	defer b.mu.Unlock()
	if m := b.handlers[topic]; m != nil {
		delete(m, id)
		if len(m) == 0 {
			delete(b.handlers, topic)
		}
	}
}

// Publish 只负责入队，不阻塞发布者
func (b *EventBus) Publish(topic string, data any) {
	b.queue <- Event{Topic: topic, Data: data}
}

// dispatch 后台 goroutine：从队列取事件 -> 查表 -> 并发调用
func (b *EventBus) dispatch() {
	for evt := range b.queue {
		b.mu.RLock()
		subs := b.handlers[evt.Topic]
		handlers := make([]Handler, 0, len(subs))
		for _, h := range subs {
			handlers = append(handlers, h)
		}
		b.mu.RUnlock() // 先拷贝再解锁，避免回调里再次加锁造成死锁

		for _, h := range handlers {
			b.wg.Add(1)
			go func(fn Handler, e Event) {
				defer b.wg.Done()
				fn(e)
			}(h, evt)
		}
	}
}

func (b *EventBus) Close() {
	close(b.queue)
	b.wg.Wait()
}

func main() {
	bus := NewEventBus(16)

	loggerID := bus.Subscribe("order:paid", func(e Event) {
		fmt.Println("[logger] order paid:", e.Data)
	})
	bus.Subscribe("order:paid", func(e Event) {
		fmt.Println("[inventory] deduct stock:", e.Data)
	})
	bus.Subscribe("user:registered", func(e Event) {
		fmt.Println("[mail] welcome:", e.Data)
	})

	bus.Publish("order:paid", "A1024")
	bus.Publish("order:paid", "A1025")

	bus.Unsubscribe("order:paid", loggerID) // 退订日志服务
	bus.Publish("order:paid", "A1026")

	bus.Close()
}`

const goBusOutput = `[logger] order paid: A1024
[inventory] deduct stock: A1024
[logger] order paid: A1025
[inventory] deduct stock: A1025
[inventory] deduct stock: A1026

说明：
- A1026 时 logger 已退订，只有 inventory 收到
- 每个 handler 在不同 goroutine 执行，并发场景下日志顺序可能变化
- Close 会等待所有在途 handler 执行完后返回`

const godotBusCode = `// SignalBus.cs —— 挂到 Project Settings > Autoload（全局单例）
using System;
using Godot;

public partial class SignalBus : Node
{
    public static SignalBus Instance { get; private set; } = null!;

    // 用 C# event 充当 topic：事件名 + 强类型负载
    public event Action<OrderPaidEvent>? OrderPaid;

    public override void _EnterTree()
    {
        Instance = this;
    }

    public void PublishOrderPaid(OrderPaidEvent evt) => OrderPaid?.Invoke(evt);
}

public record OrderPaidEvent(string OrderId, int Amount);

// UiController.cs —— 订阅者之一：只关心显示
public partial class UiController : Node
{
    public override void _Ready()
    {
        SignalBus.Instance.OrderPaid += OnOrderPaid;
    }

    public override void _ExitTree()
    {
        SignalBus.Instance.OrderPaid -= OnOrderPaid; // 节点销毁必须退订
    }

    private void OnOrderPaid(OrderPaidEvent evt)
    {
        GD.Print($"[UI] 显示支付成功: {evt.OrderId}, 金额 {evt.Amount}");
    }
}

// AudioController.cs —— 另一个订阅者：播放音效
public partial class AudioController : Node
{
    public override void _Ready() => SignalBus.Instance.OrderPaid += OnOrderPaid;
    public override void _ExitTree() => SignalBus.Instance.OrderPaid -= OnOrderPaid;

    private void OnOrderPaid(OrderPaidEvent evt)
    {
        GD.Print("[Audio] 播放金币音效");
    }
}

// PaymentService.cs —— 发布者：完全不知道 UI / Audio 的存在
public partial class PaymentService : Node
{
    public void OnPaymentSuccess(string orderId, int amount)
    {
        SignalBus.Instance.PublishOrderPaid(new OrderPaidEvent(orderId, amount));
    }
}`

const godotBusOutput = `[UI] 显示支付成功: A1024, 金额 199
[Audio] 播放金币音效

说明：
- PaymentService 只调用 PublishOrderPaid，不持有任何 UI / Audio 引用
- 场景切换时各节点在 _ExitTree 中 -= 退订，回到场景时 _Ready 重新订阅
- 新增「任务系统」只需再订阅 OrderPaid，不用改 PaymentService`

const summaryCard = `╔══════════════════════════════════════════════════════════╗
║              发布订阅模式 Publish-Subscribe               ║
╠══════════════════════════════════════════════════════════╣
║ 结构：Publisher → Broker ← Subscriber（星形，多对多）     ║
║ 路由：topic → 订阅者集合；只投递给匹配该 topic 的订阅者   ║
║ 角色：Publisher / Subscriber / Broker / Topic             ║
║ 关键：发布者不认识订阅者，双方只共享事件契约              ║
║ 投递：内存 EventBus 多同步；MQ 多异步（削峰/重试/持久化） ║
║ 健壮：on 返回 cleanup + 销毁退订 + 快照遍历 + 异常隔离    ║
║ 命名：领域:过去式（order:paid / user:registered）         ║
║ 对比：有 Broker 才是 Pub/Sub；Subject 直接持有才是 Observer║
╚══════════════════════════════════════════════════════════╝`

// ---------------- 动画一：Topic 路由 ----------------
type PsTopicId = 'order:paid' | 'user:registered'

interface PsSub {
  name: string
  icon: string
  topics: PsTopicId[]
  y: number
  handler: string
}

const psTopics: Array<{ id: PsTopicId; label: string; icon: string; payload: string }> = [
  { id: 'order:paid', label: 'order:paid', icon: '💳', payload: "{ orderId: 'A1024', amount: 199 }" },
  { id: 'user:registered', label: 'user:registered', icon: '👤', payload: "{ userId: 'u7', email: 'a@b.com' }" },
]

const psSubs: PsSub[] = [
  { name: '订单服务', icon: '📦', topics: ['order:paid'], y: 13, handler: 'createShipment()' },
  { name: '邮件服务', icon: '📧', topics: ['user:registered'], y: 37, handler: 'sendWelcomeMail()' },
  { name: '日志服务', icon: '📝', topics: ['order:paid', 'user:registered'], y: 61, handler: 'writeAuditLog()' },
  { name: '库存服务', icon: '🏷️', topics: ['order:paid'], y: 85, handler: 'deductStock()' },
]

const psTopic = ref<PsTopicId>('order:paid')
const psStep = ref(0)
const psPlaying = ref(false)
const psMaxStep = 4
let psTimer: number | null = null

const psCurrent = computed(() => psTopics.find((t) => t.id === psTopic.value)!)
const psMatched = computed<boolean[]>(() => psSubs.map((s) => s.topics.includes(psTopic.value)))
const psMatchedCount = computed(() => psMatched.value.filter(Boolean).length)

const psPhaseLabel = computed(() => {
  if (psPlaying.value) return '▶ 路由中'
  if (psStep.value >= psMaxStep) return '✓ 路由完成'
  if (psStep.value > 0) return '⏸ 已暂停'
  return '○ 待机'
})

const psStepTexts = [
  '待机：Publisher 准备发布事件',
  'Publisher 调用 publish(topic, payload)，只交给 Broker',
  'Broker 用 topic 查路由表，找出匹配的订阅者集合',
  'Broker 把消息投递给匹配的订阅者，不匹配的跳过',
  '完成：订阅者收到消息，本轮路由结束',
]
const psStepText = computed(() => psStepTexts[Math.min(psStep.value, psStepTexts.length - 1)])

const psLogLines = computed<Array<{ text: string; cls: string }>>(() => {
  const lines: Array<{ text: string; cls: string }> = []
  if (psStep.value >= 1) {
    lines.push({ text: "[Publisher] publish('" + psTopic.value + "', payload)", cls: 'text-cyan-300' })
  }
  if (psStep.value >= 2) {
    const hits = psSubs.filter((s) => s.topics.includes(psTopic.value)).map((s) => s.name).join(', ')
    lines.push({
      text: "[Broker] subscriptions.get('" + psTopic.value + "') → 命中 " + psMatchedCount.value + " 个: " + hits,
      cls: 'text-fuchsia-300',
    })
  }
  if (psStep.value >= 3) {
    psSubs.forEach((sub, i) => {
      if (psMatched.value[i]) {
        lines.push({ text: '[Broker → ' + sub.name + '] 投递消息，执行 ' + sub.handler, cls: 'text-emerald-300' })
      } else {
        lines.push({ text: "[Broker → " + sub.name + "] 未订阅 '" + psTopic.value + "'，跳过", cls: 'text-slate-500' })
      }
    })
  }
  return lines
})

const stopPsTimer = () => {
  if (psTimer !== null) {
    window.clearInterval(psTimer)
    psTimer = null
  }
  psPlaying.value = false
}

const psAdvance = () => {
  if (psStep.value >= psMaxStep) {
    stopPsTimer()
    return
  }
  psStep.value++
  if (psStep.value >= psMaxStep) stopPsTimer()
}

const playPs = () => {
  if (psPlaying.value) return
  if (psStep.value >= psMaxStep) psStep.value = 0
  psPlaying.value = true
  psStep.value++
  if (psStep.value >= psMaxStep) {
    stopPsTimer()
    return
  }
  psTimer = window.setInterval(() => psAdvance(), 950)
}

const nextPs = () => {
  stopPsTimer()
  if (psStep.value >= psMaxStep) {
    psStep.value = 1
    return
  }
  psStep.value++
}

const resetPs = () => {
  stopPsTimer()
  psStep.value = 0
}

const selectPsTopic = (id: PsTopicId) => {
  stopPsTimer()
  psTopic.value = id
  psStep.value = 0
}

// ---------------- 动画二：解耦全景 / 新增订阅者 ----------------
interface Ps2Sub {
  name: string
  icon: string
  handler: string
}

const psPool: Ps2Sub[] = [
  { name: '审计服务', icon: '🧾', handler: 'audit.record(order)' },
  { name: '推送服务', icon: '📲', handler: 'push.notifyBuyer(order)' },
  { name: '缓存刷新', icon: '⚡', handler: 'cache.refresh(order)' },
  { name: '数据仓库', icon: '🗄️', handler: 'dw.sync(order)' },
]

const ps2Count = ref(2)
const ps2Step = ref(0)
const ps2Playing = ref(false)
const ps2Added = ref(0)
const ps2NewIdx = ref(-1)
const ps2MaxStep = 4
let ps2Timer: number | null = null

const ps2Subs = computed<Ps2Sub[]>(() => psPool.slice(0, ps2Count.value))

const ps2PosY = (i: number) => {
  const n = ps2Subs.value.length
  return ((i + 0.5) / n) * 100
}

const ps2PhaseLabel = computed(() => {
  if (ps2Playing.value) return '▶ 广播中'
  if (ps2Step.value >= ps2MaxStep) return '✓ 广播完成'
  if (ps2Step.value > 0) return '⏸ 已暂停'
  return '○ 待机'
})

const ps2StepTexts = [
  '待机：等待点击「播放广播」或「新增订阅者」',
  'Publisher 调用一次 publish(\'order:paid\', order)，不关心几个订阅者',
  'Broker 查路由表：order:paid → 当前所有订阅者',
  'Broker 把同一条消息广播给每一个订阅者',
  '完成：所有订阅者都收到消息，Publisher 与 Broker 代码均未改动',
]
const ps2StepText = computed(() => ps2StepTexts[Math.min(ps2Step.value, ps2StepTexts.length - 1)])

const stopPs2Timer = () => {
  if (ps2Timer !== null) {
    window.clearInterval(ps2Timer)
    ps2Timer = null
  }
  ps2Playing.value = false
}

const ps2Advance = () => {
  if (ps2Step.value >= ps2MaxStep) {
    stopPs2Timer()
    return
  }
  ps2Step.value++
  if (ps2Step.value >= ps2MaxStep) stopPs2Timer()
}

const playPs2 = () => {
  if (ps2Playing.value) return
  if (ps2Step.value >= ps2MaxStep) ps2Step.value = 0
  ps2Playing.value = true
  ps2Step.value++
  if (ps2Step.value >= ps2MaxStep) {
    stopPs2Timer()
    return
  }
  ps2Timer = window.setInterval(() => ps2Advance(), 950)
}

const nextPs2 = () => {
  stopPs2Timer()
  if (ps2Step.value >= ps2MaxStep) {
    ps2Step.value = 1
    return
  }
  ps2Step.value++
}

const addPsSubscriber = () => {
  if (ps2Count.value >= psPool.length) return
  stopPs2Timer()
  ps2Step.value = 0
  ps2NewIdx.value = ps2Count.value
  ps2Count.value++
  ps2Added.value++
}

const resetPs2 = () => {
  stopPs2Timer()
  ps2Count.value = 2
  ps2Step.value = 0
  ps2Added.value = 0
  ps2NewIdx.value = -1
}

onUnmounted(() => {
  stopPsTimer()
  stopPs2Timer()
})
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">发布订阅与观察者模式区别</h1>
          <p class="text-sm text-slate-500 mt-1">有没有第三方的 Broker，决定了耦合方式、扩展成本与通信形态</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-500 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">行为型模式 · 对比</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概念与核心区别 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与核心区别
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          观察者模式和发布订阅模式经常被混为一谈：两者都是「事件发生 → 通知多方」，在很多框架里名字甚至被互换使用。
          真正把它们区分开的只有一件事：<strong>事件从发出者到接收者之间，有没有一个独立的中间层（Broker / Event Bus）</strong>。
          有中间层的是发布订阅；没有中间层、发出者直接持有并调用接收者的是观察者。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-2">👁️ 观察者模式（Observer）</p>
            <ul class="space-y-1.5 text-xs text-violet-700 leading-relaxed">
              <li>▸ Subject（主题）自己维护一个 Observer 列表</li>
              <li>▸ 状态变化时，Subject <strong>直接调用</strong>每个 observer.update()</li>
              <li>▸ 一对多、同步为主、关系明确但耦合较紧</li>
              <li>▸ 典型：DOM 事件监听、Vue 响应式依赖、Godot Signal</li>
            </ul>
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-2">📡 发布订阅模式（Pub/Sub）</p>
            <ul class="space-y-1.5 text-xs text-cyan-700 leading-relaxed">
              <li>▸ Publisher 和 Subscriber 都只认识 Broker（事件总线 / 消息队列）</li>
              <li>▸ 双方只约定 <strong>Topic / 事件名</strong>，互不持有引用</li>
              <li>▸ 多对多、可同步可异步、多一层调度与过滤</li>
              <li>▸ 典型：mitt 事件总线、Kafka / NATS / Redis Pub/Sub</li>
            </ul>
          </div>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4">
          <p class="text-sm text-slate-700 leading-relaxed">
            <strong>一句话记住：</strong>观察者 = 「我认识你，我直接喊你」；发布订阅 = 「我发到公告栏（Broker），谁订阅谁来取」。
            注意：<strong>同步还是异步不是分界线</strong>——观察者也可以异步调用，内存事件总线也常常同步分发；分界线的本质是<strong>依赖方向</strong>：
            观察者是 Subject → Observer 的直接依赖，发布订阅是 Publisher → Broker ← Subscriber 的星形依赖。
          </p>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            观察者就像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">button.addEventListener('click', handler)</code>：按钮对象直接保存你的回调，点击时逐个调用；
            Vue 的响应式依赖收集也偏观察者（Dep 直接持有 effect 订阅者）。
            发布订阅就像用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt</code> 建一个全局 Event Bus：组件 A 只 <code class="bg-purple-100 px-1 rounded text-xs font-mono">emit</code> 事件名，组件 B 只 <code class="bg-purple-100 px-1 rounded text-xs font-mono">on</code> 事件名，
            两者互相 import 都不需要。浏览器跨标签页的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">BroadcastChannel</code> 更接近发布订阅：消息经浏览器通道转发，发送方不知道谁在听。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            观察者类似 Go 里一个领域结构体持有接口切片：<code class="bg-teal-100 px-1 rounded text-xs font-mono">type Order struct { listeners []OrderListener }</code>，下单后直接 <code class="bg-teal-100 px-1 rounded text-xs font-mono">for _, l := range listeners { l.OnPaid(order) }</code>，同步、直接、容易测试；
            发布订阅类似一个通用事件 Hub：发布方只往 <code class="bg-teal-100 px-1 rounded text-xs font-mono">hub.Publish("order.paid", evt)</code> 投递，由 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.RWMutex + map[string][]Handler</code> 或 goroutine 队列分发；
            跨进程时换成 NATS / Kafka / RabbitMQ，发布方只认识 broker 地址和 topic。
            注意：Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">channel</code> 是点对点或扇出的管道原语，本身不是完整 Broker，要自己写分发器才算发布订阅。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            观察者像<strong>班主任直接点名</strong>：班里每个同学的名单都在班主任手里，有通知时班主任逐个喊名字——快、准，但班主任必须认识每个人，转学/加人要改名单。
            发布订阅像<strong>小区公告栏 / 微信公众号</strong>：物业或作者只把通知贴到公告栏/发给平台（Broker），居民自己关注哪个栏目就来取；
            作者根本不知道读者是谁，平台还可以做分类、排队、异步推送。想换一批读者？双方都不用认识彼此。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>面试或评审时别说「观察者是同步的，发布订阅是异步的」——这句话只描述了常见实现，不是定义。
            正确的说法是：<strong>观察者中 Subject 直接持有 Observer 引用；发布订阅中 Publisher 与 Subscriber 通过中介者 Broker 解耦，事件按 Topic 路由。</strong>
            同步/异步、是否持久化、是否跨进程，都是在这个结构之上叠加的「投递策略」。</p>
        </aside>
      </section>

      <!-- 2. 架构对比与流程 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          架构对比与执行流程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看两张结构图。注意依赖箭头方向：观察者模式里 Subject 的代码必须知道 Observer 接口；发布订阅里 Publisher 与 Subscriber 的代码都只依赖 Broker，
          双方之间没有任何编译期或运行期引用。
        </p>

        <div class="mb-4">
          <Code language="text" :code="architectureDiagram" title="🧭 两种模式的结构对比" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅模式</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">中间层</td>
                <td class="px-4 py-2 border border-slate-200">无，Subject 即分发者</td>
                <td class="px-4 py-2 border border-slate-200">有，Broker / Event Bus / MQ 负责路由调度</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">依赖方向</td>
                <td class="px-4 py-2 border border-slate-200">Subject 直接依赖 Observer 列表</td>
                <td class="px-4 py-2 border border-slate-200">Publisher → Broker ← Subscriber（星形）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">关系类型</td>
                <td class="px-4 py-2 border border-slate-200">一对多（一个 Subject 对多个 Observer）</td>
                <td class="px-4 py-2 border border-slate-200">多对多（多个发布者对多个订阅者，按 Topic 分组）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">寻址方式</td>
                <td class="px-4 py-2 border border-slate-200">直接持有对象引用并调用方法</td>
                <td class="px-4 py-2 border border-slate-200">按 Topic / 事件名查路由表，双方无需认识对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">耦合度</td>
                <td class="px-4 py-2 border border-slate-200">较紧：Subject 知道观察者接口</td>
                <td class="px-4 py-2 border border-slate-200">较松：只共享事件契约（事件名 + 负载结构）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">常见通信方式</td>
                <td class="px-4 py-2 border border-slate-200">同步直接调用（也可以 async，但不改变结构）</td>
                <td class="px-4 py-2 border border-slate-200">同步分发或异步队列，取决于 Broker 实现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">扩展方式</td>
                <td class="px-4 py-2 border border-slate-200">新增同类观察者通常只需 subscribe；新通知类型/差异化通知要改 Subject</td>
                <td class="px-4 py-2 border border-slate-200">新增参与者只需写自己的 publish / subscribe，Broker 核心不变</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">性能开销</td>
                <td class="px-4 py-2 border border-slate-200">低：一次直接方法调用</td>
                <td class="px-4 py-2 border border-slate-200">稍高：多一次查表、调度、序列化（跨进程时更明显）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">调试难度</td>
                <td class="px-4 py-2 border border-slate-200">调用栈清晰，容易断点跟踪</td>
                <td class="px-4 py-2 border border-slate-200">链路间接，需要日志 / trace / 事件监控</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程拆解</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-violet-50/60 border border-violet-100 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-2">👁️ Observer：一次通知 4 步</p>
            <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
              <li>Observer 调用 <code class="bg-white px-1 rounded text-xs font-mono">subject.subscribe(this)</code>，被放进 Subject 的列表</li>
              <li>Subject 内部状态变化，准备通知</li>
              <li>Subject 遍历列表，直接调用 <code class="bg-white px-1 rounded text-xs font-mono">observer.update(state)</code></li>
              <li>所有 observer 处理完毕，控制权回到 Subject（同步场景）</li>
            </ol>
          </div>
          <div class="bg-cyan-50/60 border border-cyan-100 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-2">📡 Pub/Sub：一次通知 5 步</p>
            <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
              <li>Subscriber 调用 <code class="bg-white px-1 rounded text-xs font-mono">bus.subscribe('topic', handler)</code> 注册到 Broker</li>
              <li>Publisher 调用 <code class="bg-white px-1 rounded text-xs font-mono">bus.publish('topic', payload)</code></li>
              <li>Broker 按 topic 查路由表，找到对应的订阅者集合</li>
              <li>Broker 决定投递策略：同步调用 / 入队异步 / 持久化 / 过滤</li>
              <li>各 Subscriber 各自处理，Publisher 通常不等待或只拿到「已入队」回执</li>
            </ol>
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：事件契约也是耦合</strong><br/>
            发布订阅解耦的是「对象引用」，不是「契约」。Publisher 和 Subscriber 依然共同依赖 Topic 名称与 payload 结构，
            拼错事件名、改了字段名，同样会出问题——只是这种耦合从编译期挪到了运行期，所以更需要类型化事件表（见第 7 节实现代码）与事件命名规范。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不是「解耦越彻底越好」</strong><br/>
            把本该直接调用的两个类硬塞进全局 Event Bus，会让调用关系变得隐式：看 A 的代码不知道谁在处理结果，看 B 的代码不知道谁触发了它。
            只有「发送方不该知道接收方是谁」或「接收方需要动态增减 / 跨模块 / 跨进程」时，才值得引入 Broker。
          </p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          光看定义不够，下面按<strong>前端 / 后端·Go / 游戏开发（Godot + C#）/ 日常工程</strong>四类场景拆开，
          每一类都给出「何时用 / 何时别用 / 常见误用」，读完可以直接对照自己的项目做选择。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎨 前端场景</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          前端几乎每天都在用这两种模式：DOM 事件、框架响应式、组件通信、状态管理。判断标准是：<strong>发送方是否需要拿到接收方的引用，以及两者是否由同一个父级直接掌握</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明与前端落点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">何时用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>DOM 事件监听、Vue 响应式依赖、父子组件 props/emit、Godot 风格的一对一回调、列表项与详情面板的选中联动。<br/>
                  <strong>发布订阅：</strong>跨模块全局事件（mitt / 自定义 Event Bus）、WebSocket 消息分发、埋点与日志广播、插件/微前端之间的松耦合通信、BroadcastChannel 跨标签页同步。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>一个发送方对应成百上千个订阅者且每次都要全量通知（考虑批量/虚拟化/节流）。<br/>
                  <strong>发布订阅：</strong>父子组件直接通信（用 props / emit 更清晰）；同一页面内强顺序的流程编排（直接调用或状态机更可控）；需要返回值/请求-响应语义的调用（用 Promise / RPC，而不是「发个事件等回复」）。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 全局单例 Event Bus 当「万能胶」，任何通信都走它，结果事件满天飞、无法追踪；<br/>
                  ② 组件卸载时忘记 off / 取消订阅，形成内存泄漏或重复触发；<br/>
                  ③ 事件名用裸字符串 <code class="bg-slate-100 px-1 rounded text-xs font-mono">'update'</code> 且无类型约束，改名后全项目搜不到；<br/>
                  ④ 用发布订阅做「请求-响应」，让 A 发事件、B 处理后发另一个事件，逻辑被拆得七零八落。
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端·Go 场景</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          单体服务内部常用观察者式的领域回调；一旦跨越模块边界、进程边界或需要削峰填谷，就升级为发布订阅（进程内事件总线或消息队列）。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明与 Go 落点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">何时用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>聚合根内部状态变化后触发同进程内少量监听者（如订单状态变更刷新缓存、记录审计日志）、进度回调、<code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Handler</code> 中间件链式处理。<br/>
                  <strong>发布订阅：</strong>订单支付成功后通知库存 / 积分 / 消息推送 / 数据仓库等多个下游；微服务间领域事件（Kafka / NATS / RabbitMQ / Redis Pub/Sub）；WebSocket 房间广播；异步任务队列。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>监听者跨进程或数量不可控地增长（接口切片难以治理）；需要重试 / 持久化 / 顺序保证的场景。<br/>
                  <strong>发布订阅：</strong>强一致的同步事务流程（比如扣款和发券必须在同一数据库事务内）；只是两个 handler 的内部协作，没必要上消息队列；调试期要求明确调用栈的简单逻辑。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">for</code> 循环里同步调用订阅者，某个下游慢请求把整个 HTTP 处理拖死——要么异步化，要么给每个 handler 加超时；<br/>
                  ② 发布事件放在数据库事务提交之前，下游收到事件去查库却查不到数据（应使用事务后提交钩子或 outbox 表）；<br/>
                  ③ 把 <code class="bg-slate-100 px-1 rounded text-xs font-mono">channel</code> 当成完整消息队列：没有持久化、没有 ACK、缓冲满了会阻塞或丢消息；<br/>
                  ④ 订阅者并发修改共享 map / 切片没有加锁（<code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.RWMutex</code> 或单 goroutine 事件循环）。
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 里写进程内发布订阅，最小骨架是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type Bus struct { mu sync.RWMutex; subs map[string][]func(event Event) }</code>，
            发布时用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">RLock</code> 复制一份 handler 切片再释放锁、然后在锁外逐个调用，避免在持锁期间调用业务代码导致死锁。
            一旦需要「重启不丢、可以重放、消费失败能重试」，就别自己造轮子了，直接换 Kafka / NATS JetStream —— 那才是带持久化和投递保证的发布订阅基础设施。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发场景（Godot + C#）</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">signal</code> 天生偏观察者：节点直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Connect</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code>，发布者持有连接列表。
          而全局 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameEventBus</code>（Autoload 单例）更接近发布订阅：玩法系统、UI、音效、成就系统只认事件名。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明与 Godot + C# 落点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">何时用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者（Signal / C# event）：</strong>父节点与子节点、同一场景内的紧密组件（<code class="bg-slate-100 px-1 rounded text-xs font-mono">Health.OnDied</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Button.Pressed</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">AnimationPlayer.AnimationFinished</code>）。<br/>
                  <strong>发布订阅（Autoload EventBus）：</strong>跨场景的全局事件——击杀数变化、Boss 阶段切换、成就解锁、货币变更、存档提示、音频总线切换、UI 与玩法彻底解耦的场合。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>需要跨场景广播给未知数量监听者（Signal 连接需要双方有引用）。<br/>
                  <strong>发布订阅：</strong>每帧高频事件（移动、碰撞、动画更新）——EventBus 每次查表 + 装箱/分配会放大 GC；需要严格顺序的初始化流程；一个实体内部组件通信（直接用 get_node / 注入更清晰）。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 场景切换后旧节点没有断开 Signal / 取消订阅 EventBus，导致空引用异常或重复响应；<br/>
                  ② 用 EventBus 传每帧数据（如体力值实时同步），性能与调试都变差，UI 直接绑定属性或读取状态更合适；<br/>
                  ③ 事件 payload 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">object[]</code> 或 Godot <code class="bg-slate-100 px-1 rounded text-xs font-mono">Variant</code> 裸传，消费端强转容易运行时崩；应定义强类型事件 record / class；<br/>
                  ④ 用 Autoload EventBus 代替场景树内的父子引用，结果是「谁触发了这个事件」只能靠全局搜索。
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🛠️ 日常工程场景</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          不只游戏与 Web，很多基础设施也是这两种模式的组合：配置中心变更推送、日志采集、告警、Webhook、CI 事件、消息通知。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">何时用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>一个对象有明确的所有者与生命周期，状态变更后只需通知紧邻的几个依赖（编辑器保存后刷新预览、表单字段变化触发校验）。<br/>
                  <strong>发布订阅：</strong>一对多通知且接收方经常增减（告警规则 → 邮件 / 钉钉 / PagerDuty）、跨团队系统集成（支付平台回调 → 多个业务系统）、配置变更广播、埋点采集管道。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  <strong>观察者：</strong>观测者数量动态变化、跨进程、需要重试与审计。<br/>
                  <strong>发布订阅：</strong>要求所有接收方「同时成功或同时回滚」的分布式事务（发布订阅通常最终一致）；只有一个固定接收方的简单场景（直接函数调用更易读）。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 认为「发出去了就等于处理了」——异步发布订阅没有确认机制时可能丢消息，关键事件要有持久化 + 重试 + 死信队列；<br/>
                  ② 事件内容带大量冗余字段或包含敏感信息，导致消费方耦合到旧结构、难以演进；应发布稳定的事件契约；<br/>
                  ③ 同一个事件被重复投递时消费端没有幂等处理（至少一次投递语义下很常见）；<br/>
                  ④ 订阅关系散落在各处无文档，排障时不知道一个事件到底触发了哪些下游。
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先问三个问题再选型——
            ① 发送方是否必须知道接收方？② 接收方会不会动态增减或跨模块/跨进程？③ 需要同步拿到结果还是可以异步最终一致？
            三个问题里只要有一个指向「解耦 / 多变 / 异步」，就考虑发布订阅；否则优先观察者或直接调用。
            另外，<strong>发布订阅也常用于把「强耦合」升级为「可测试的中间层」</strong>：测试时只需断言事件被发出，而不必构造真实的下游服务。</p>
        </aside>
      </section>

      <!-- 4. 动画演示一：双模式并排 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：双模式并排发送消息
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          点击「发送消息」，左侧观察者模式中 Subject 把消息<strong>直接推给</strong>三个观察者（2 个节点、3 条直连）；
          右侧发布订阅中消息先到 Broker，再由 Broker 按 Topic 路由给订阅者（3 个节点）。观察消息包走了几跳，以及发布者到底依赖了几个对象。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3">
          <button
            class="px-4 py-2 rounded-lg bg-cyan-500 text-white text-sm font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150"
            @click="playDual"
          >▶ 发送消息</button>
          <button
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-600 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150"
            @click="resetDual"
          >↺ 重置</button>
          <span class="ml-auto bg-slate-100 px-3 py-1 rounded-full text-xs text-slate-600">状态：{{ dualPhaseText }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-4 text-xs">
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full">Observer 跳数：2（Subject → Observer）</span>
          <span class="bg-violet-50 text-violet-700 px-2.5 py-1 rounded-full">PubSub 跳数：3（Publisher → Broker → Subscriber）</span>
          <span class="bg-amber-50 text-amber-700 px-2.5 py-1 rounded-full">发布者依赖对象：Observer 3 个 vs PubSub 1 个（Broker）</span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-3">
          <!-- Observer 面板 -->
          <div class="relative h-72 bg-violet-50/60 rounded-xl border border-violet-200 overflow-hidden">
            <span class="absolute top-2 left-3 text-[11px] font-semibold text-violet-500">观察者模式 · Subject 直接持有 Observer</span>

            <!-- 直连竖线 -->
            <div
              v-for="col in obsCols"
              :key="'line-' + col"
              class="absolute top-[62px] bottom-[58px] w-0.5 bg-violet-300 -translate-x-1/2"
              :style="{ left: col }"
            ></div>

            <!-- Subject -->
            <div
              class="absolute top-[32px] left-1/2 -translate-x-1/2 px-4 py-1.5 rounded-xl text-xs font-semibold text-white transition-all duration-300"
              :class="obsStep > 0 && obsStep < 3 ? 'bg-cyan-500 ring-4 ring-cyan-200 scale-105' : 'bg-cyan-600'"
            >Subject</div>

            <!-- 消息包 -->
            <div
              v-for="col in obsCols"
              :key="'pkt-' + col"
              class="absolute w-6 h-6 rounded-full bg-cyan-400 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-10"
              :style="{ left: col, top: obsPacketTop, opacity: obsStep > 0 ? 1 : 0 }"
            ></div>

            <!-- Observers -->
            <div
              v-for="(name, i) in obsObservers"
              :key="name"
              class="absolute bottom-[12px] -translate-x-1/2 px-2.5 py-1.5 rounded-lg text-[11px] font-medium text-white whitespace-nowrap transition-all duration-300"
              :class="obsStep >= 3 ? 'bg-violet-600 ring-4 ring-violet-200 scale-105' : 'bg-violet-400'"
              :style="{ left: obsCols[i] }"
            >{{ name }}<span v-if="obsStep >= 3"> ✓</span></div>

            <span class="absolute bottom-2 left-3 text-[10px] text-violet-400">耦合：Subject ⇄ Observer（须互相认识）</span>
          </div>

          <!-- PubSub 面板 -->
          <div class="relative h-72 bg-cyan-50/60 rounded-xl border border-cyan-200 overflow-hidden">
            <span class="absolute top-2 left-3 text-[11px] font-semibold text-cyan-600">发布订阅 · 通过 Broker 按 Topic 路由</span>

            <!-- 连接线 -->
            <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 100 100" preserveAspectRatio="none">
              <line x1="50" y1="24" x2="50" y2="38" stroke="#94a3b8" stroke-width="1" vector-effect="non-scaling-stroke" />
              <line x1="50" y1="48" x2="25" y2="76" stroke="#94a3b8" stroke-width="1" vector-effect="non-scaling-stroke" />
              <line x1="50" y1="48" x2="75" y2="76" stroke="#94a3b8" stroke-width="1" vector-effect="non-scaling-stroke" />
            </svg>

            <!-- Publisher -->
            <div
              class="absolute top-[32px] left-1/2 -translate-x-1/2 px-4 py-1.5 rounded-xl text-xs font-semibold text-white transition-all duration-300"
              :class="pubStep === 1 ? 'bg-cyan-500 ring-4 ring-cyan-200 scale-105' : 'bg-cyan-600'"
            >Publisher</div>

            <!-- Broker -->
            <div
              class="absolute top-[40%] left-1/2 -translate-x-1/2 -translate-y-1/2 px-4 py-2 rounded-xl text-xs font-semibold text-white text-center transition-all duration-300"
              :class="pubStep === 1 || pubStep === 2 ? 'bg-fuchsia-500 ring-4 ring-fuchsia-200 scale-105' : 'bg-fuchsia-600'"
            >
              Broker / Topic
              <div class="text-[9px] font-normal opacity-80">按事件名路由</div>
            </div>

            <!-- 消息包：Publisher → Broker -->
            <div
              class="absolute left-1/2 w-5 h-5 rounded-full bg-fuchsia-400 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-10"
              :style="{ top: pubStep >= 1 ? '38%' : '14%', opacity: pubStep === 1 ? 1 : 0 }"
            ></div>

            <!-- 消息包：Broker → Subscribers -->
            <div
              v-for="col in pubCols"
              :key="'pkt-' + col"
              class="absolute w-5 h-5 rounded-full bg-amber-400 shadow-lg ring-2 ring-white -translate-x-1/2 -translate-y-1/2 transition-all duration-500 ease-in-out z-10"
              :style="{
                left: pubStep >= 3 ? col : '50%',
                top: pubStep >= 3 ? '75%' : '46%',
                opacity: pubStep >= 2 ? 1 : 0
              }"
            ></div>

            <!-- Subscribers -->
            <div
              v-for="(name, i) in pubSubscribers"
              :key="name"
              class="absolute bottom-[12px] -translate-x-1/2 px-2.5 py-1.5 rounded-lg text-[11px] font-medium text-white whitespace-nowrap transition-all duration-300"
              :class="pubStep >= 3 ? 'bg-emerald-600 ring-4 ring-emerald-200 scale-105' : 'bg-emerald-400'"
              :style="{ left: pubCols[i] }"
            >{{ name }}<span v-if="pubStep >= 3"> ✓</span></div>

            <span class="absolute bottom-2 left-3 text-[10px] text-cyan-500">解耦：Publisher → Broker ← Subscriber</span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-xs">
          <div class="bg-violet-50 border border-violet-200 rounded-lg p-3 text-violet-700 leading-relaxed">
            <strong>观察者链路：</strong>Subject 持有 3 个 Observer 引用 → 一次通知要分别调用 3 次 <code class="bg-violet-100 px-1 rounded font-mono">update()</code>；
            发布者与每个接收者之间各有一条直接依赖，数量随接收者线性增长。
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-lg p-3 text-cyan-700 leading-relaxed">
            <strong>发布订阅链路：</strong>Publisher 只做一次 <code class="bg-cyan-100 px-1 rounded font-mono">publish(topic, msg)</code>；Broker 查表并分发；
            双方都只依赖 Broker 与 Topic，接收者数量变化不影响发布者。
          </div>
        </div>
      </section>

      <!-- 5. 动画演示二：解耦演进 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：新增参与者时的解耦演进
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          点击「新增订阅者」或「新增发布者」，对比两种模式下需要改动的地方：左侧观察者模式中，新参与者必须接入 Subject 侧（红色）；
          右侧发布订阅中，新参与者只需自己调用 Broker 的 subscribe / publish，Broker 核心零改动（绿色）。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3">
          <button
            class="px-4 py-2 rounded-lg bg-violet-500 text-white text-sm font-medium hover:bg-violet-600 active:scale-95 transition-all duration-150"
            @click="addSubscriber"
          >＋ 新增订阅者</button>
          <button
            class="px-4 py-2 rounded-lg bg-cyan-500 text-white text-sm font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150"
            @click="addPublisher"
          >＋ 新增发布者</button>
          <button
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-600 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150"
            @click="resetEvolution"
          >↺ 重置</button>
          <span class="ml-auto bg-slate-100 px-3 py-1 rounded-full text-xs text-slate-600">动作：{{ evolutionText }}</span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <!-- Observer 演进 -->
          <div class="rounded-xl border border-rose-200 bg-rose-50/60 p-4">
            <div class="flex items-center justify-between gap-2 mb-3">
              <p class="text-sm font-semibold text-rose-700">👁️ Observer：要认识新参与者</p>
              <span class="text-xs bg-rose-100 text-rose-700 px-2 py-0.5 rounded-full whitespace-nowrap">涉及文件 +{{ obsFileCount }} 处</span>
            </div>

            <div class="flex flex-wrap items-center gap-2 mb-3">
              <span class="px-3 py-1.5 rounded-lg bg-cyan-500 text-white text-xs font-semibold">Subject</span>
              <span class="text-slate-300 text-xs">→</span>
              <span
                v-for="(name, i) in obsObservers"
                :key="name"
                class="px-2.5 py-1.5 rounded-lg bg-violet-500 text-white text-[11px] transition-all duration-300"
                :class="pulseObs && i === obsObservers.length - 1 ? 'ring-4 ring-violet-200 scale-110' : ''"
              >{{ name }}</span>
            </div>

            <div class="flex flex-wrap gap-2 mb-3 text-[11px] text-slate-600">
              <span
                class="bg-white border border-slate-200 px-2 py-1 rounded-full transition-all duration-300"
                :class="pulseObs && lastAction === 'pub' ? 'ring-2 ring-rose-300 scale-105 text-rose-700' : ''"
              >发布者 × {{ obsPublishers }}</span>
              <span class="bg-white border border-slate-200 px-2 py-1 rounded-full">Subject 持有 {{ obsObservers.length }} 个引用</span>
            </div>

            <ul class="space-y-1.5 text-[11px] text-rose-700 min-h-[76px] leading-relaxed">
              <li v-for="(log, i) in obsLog.slice(-3)" :key="i" class="flex gap-1.5">
                <span class="shrink-0">✗</span><span>{{ log }}</span>
              </li>
            </ul>

            <div class="mt-3 pt-2 border-t border-rose-200 text-[11px] text-rose-600">
              变更代价：新增参与者要动到 Subject 的接线 / 通知逻辑，耦合向外扩散。
            </div>
          </div>

          <!-- PubSub 演进 -->
          <div class="rounded-xl border border-emerald-200 bg-emerald-50/60 p-4">
            <div class="flex items-center justify-between gap-2 mb-3">
              <p class="text-sm font-semibold text-emerald-700">📡 Pub/Sub：只加自己这一端</p>
              <span class="text-xs bg-emerald-100 text-emerald-700 px-2 py-0.5 rounded-full whitespace-nowrap">新增代码 +{{ pubFileCount }} 处</span>
            </div>

            <div class="flex flex-wrap items-center gap-2 mb-3">
              <span
                v-for="(name, i) in pubSubscribers"
                :key="name"
                class="px-2.5 py-1.5 rounded-lg bg-emerald-500 text-white text-[11px] transition-all duration-300"
                :class="pulsePub && i === pubSubscribers.length - 1 ? 'ring-4 ring-emerald-200 scale-110' : ''"
              >{{ name }}</span>
              <span class="text-slate-300 text-xs">→</span>
              <span class="px-3 py-1.5 rounded-lg bg-fuchsia-500 text-white text-xs font-semibold">Broker</span>
              <span class="text-slate-300 text-xs">←</span>
              <span
                class="px-2.5 py-1.5 rounded-lg bg-cyan-500 text-white text-[11px] transition-all duration-300"
                :class="pulsePub && lastAction === 'pub' ? 'ring-4 ring-cyan-200 scale-110' : ''"
              >Publisher × {{ pubPublishers }}</span>
            </div>

            <div class="flex flex-wrap gap-2 mb-3 text-[11px] text-slate-600">
              <span class="bg-white border border-slate-200 px-2 py-1 rounded-full">Broker 核心改动：0 行</span>
              <span class="bg-white border border-slate-200 px-2 py-1 rounded-full">Topic：order:created</span>
            </div>

            <ul class="space-y-1.5 text-[11px] text-emerald-700 min-h-[76px] leading-relaxed">
              <li v-for="(log, i) in pubLog.slice(-3)" :key="i" class="flex gap-1.5">
                <span class="shrink-0">✓</span><span>{{ log }}</span>
              </li>
            </ul>

            <div class="mt-3 pt-2 border-t border-emerald-200 text-[11px] text-emerald-600">
              变更代价：新参与者只依赖 Broker 与事件契约，发布者与订阅者互不感知。
            </div>
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把「加订阅者必须改 Subject」说绝对</strong><br/>
            严格来说，经典观察者模式只要 Observer 接口一致，新增一个同类观察者也只是调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">subject.subscribe(newObserver)</code>，并不一定修改 Subject 类。
            真正的成本差异出现在：① 新增的是<strong>新的通知类型或需要差异化通知</strong>，Subject 必须改；② 新增发布者要驱动同一批订阅者，它必须想办法拿到 Subject 引用；
            ③ 接收方数量动态且跨模块时，Subject 成了「人人都要认识的上帝对象」。而 PubSub 的 Broker 是通用路由器，扩展天然收敛在新增参与者自身。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>用事件总线时坚持两条纪律——
            ① <strong>按业务域拆 Bus，而不是一个全局大杂烩</strong>（如 orderBus、uiBus、audioBus），避免任何模块都能发任何事件；
            ② <strong>事件名用「领域名词 + 过去式」</strong>（如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">order:paid</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">player:died</code>），表示「已经发生的事实」，而不是命令（命令应直接调用）。
            这样新增参与者只是订阅一个既有事实，扩展最自然。</p>
        </aside>
      </section>

      <!-- 6. 动画演示三：同步 vs 异步投递 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          🎬 动画演示三：同步直连 vs 异步 Broker 投递
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三种订阅者分别要处理 500ms、700ms、400ms。切换到「同步直连」，调用方要等三个订阅者<strong>依次处理完</strong>（约 1600ms）才返回；
          切换到「异步 Broker」，调用方只负责把事件入队（约 20ms）就立刻返回，三个订阅者在后台<strong>并发处理</strong>（约 700ms 全部完成）。
          这个差异来自投递策略，而不是「观察者 vs 发布订阅」的定义本身。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3">
          <button
            class="px-4 py-2 rounded-lg text-sm font-medium active:scale-95 transition-all duration-150"
            :class="deliveryMode === 'sync' ? 'bg-amber-500 text-white' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
            @click="setDeliveryMode('sync')"
          >同步直连</button>
          <button
            class="px-4 py-2 rounded-lg text-sm font-medium active:scale-95 transition-all duration-150"
            :class="deliveryMode === 'async' ? 'bg-cyan-500 text-white' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
            @click="setDeliveryMode('async')"
          >异步 Broker</button>
          <button
            class="px-4 py-2 rounded-lg bg-slate-800 text-white text-sm font-medium hover:bg-slate-700 active:scale-95 transition-all duration-150 disabled:opacity-40"
            :disabled="deliveryRunning"
            @click="playDelivery"
          >▶ 发送事件</button>
          <button
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-600 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150"
            @click="resetDelivery"
          >↺ 重置</button>
        </div>

        <div class="flex flex-wrap gap-2 mb-4 text-xs">
          <span class="bg-slate-100 px-2.5 py-1 rounded-full text-slate-600">模式：{{ deliveryMode === 'sync' ? '同步直连（Observer 风格）' : '异步队列（PubSub Broker）' }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full">publish 返回耗时：{{ deliveryMode === 'sync' ? '≈ 1600 ms' : '≈ 20 ms' }}</span>
          <span class="bg-violet-50 text-violet-700 px-2.5 py-1 rounded-full">全部处理完耗时：{{ deliveryMode === 'sync' ? '≈ 1600 ms' : '≈ 700 ms' }}</span>
          <span class="bg-slate-100 px-2.5 py-1 rounded-full text-slate-600">已用时：{{ deliveryElapsed }} ms</span>
          <span
            class="px-2.5 py-1 rounded-full transition-all duration-300"
            :class="deliveryMode === 'sync' && deliveryRunning ? 'bg-rose-100 text-rose-700' : 'bg-emerald-50 text-emerald-700'"
          >调用方：{{ deliveryCallerText }}</span>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4 space-y-3">
          <div v-for="(sub, i) in deliverySubs" :key="sub.name" class="flex items-center gap-3">
            <span class="w-28 text-xs text-slate-600 shrink-0">{{ sub.name }}</span>
            <div class="flex-1 h-6 bg-white border border-slate-200 rounded-full overflow-hidden">
              <div
                class="h-full rounded-full transition-all duration-100 flex items-center justify-end pr-2 text-[10px] text-white"
                :class="deliveryMode === 'sync' ? 'bg-amber-400' : 'bg-cyan-500'"
                :style="{ width: (deliveryProgress[i] * 100) + '%' }"
              >
                <span v-if="deliveryProgress[i] >= 1">✓ 完成</span>
              </div>
            </div>
            <span class="w-12 text-right text-xs font-mono" :class="deliveryProgress[i] >= 1 ? 'text-emerald-600' : 'text-slate-400'">{{ Math.round(deliveryProgress[i] * 100) }}%</span>
            <span class="w-14 text-right text-[11px] text-slate-400">耗时 {{ sub.cost }}ms</span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-xs">
          <div class="bg-amber-50 border border-amber-200 rounded-lg p-3 text-amber-800 leading-relaxed">
            <strong>同步直连：</strong>调用方线程被占住，订阅者 A 完成才轮到 B、B 完成才轮到 C；任意一个慢订阅者都会拖慢整体。
            优点是没有队列、没有并发竞争，调用栈清晰，适合「必须立刻反映到界面 / 必须同事务完成」的场景。
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-lg p-3 text-cyan-800 leading-relaxed">
            <strong>异步 Broker：</strong>调用方快速返回，Broker 把事件放进队列，由后台 worker 并发执行；适合通知、日志、推送、清理等「不阻塞主流程」的副作用。
            代价是结果最终一致、需要处理失败重试与重复投递的幂等。
          </div>
        </div>
      </section>

      <!-- 7. 实现代码 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实现代码：从观察者到类型安全的事件总线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面三个 TypeScript 示例从简到繁：① 经典观察者（Subject 直接持有 Observer）；② 类型安全的发布订阅 Event Bus（编译期约束事件名与负载）；
          ③ 支持同步 / 异步投递与错误隔离的 Broker。示例都带输出注释，可放进任意 TS 环境直接运行。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">示例一：观察者模式（Subject 直接调用 Observer）</h3>
        <div class="mb-4">
          <Code language="ts" :code="observerCode" title="observer.ts（完整可运行）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4 text-sm">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>退订返回值：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe()</code> 返回取消函数，调用方保存并在卸载 / 销毁时调用，避免「注册容易、取消难」的内存泄漏（对应 Vue 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onUnmounted</code> 清理）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Set 去重：</strong>用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set&lt;Observer&lt;T&gt;&gt;</code> 而不是数组，避免同一个观察者被重复注册导致重复收到通知。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同步调用：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">notify()</code> 中逐个同步调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update()</code>，Subject 明确知道每个观察者的存在——这就是观察者模式的标志。若一个观察者抛异常，需要自己决定是否隔离。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">示例二：类型安全的发布订阅 Event Bus</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          发布订阅最大的坑是「事件名写错、负载结构变了没人发现」。用一张事件类型映射表，可以让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">publish</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe</code> 都获得编译期检查。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="pubSubCode" title="event-bus.ts（完整可运行）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4 text-sm">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Map 按 Topic 分组：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">handlers</code> 的 key 是事件名，value 是处理器集合；Publisher 不需要知道任何订阅者对象，只把消息交给 Bus。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>订阅者与发布者互不 import：</strong>示例中库存、积分、欢迎信三个订阅者和订单发布者之间没有任何引用关系，这也是发布订阅与观察者最直观的代码差异。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>契约即耦合：</strong>类型映射表把「事件名 + 负载结构」集中在一处，改字段时编译器会帮你找到所有订阅方，降低运行期事故。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">示例三：异步 Broker（入队即返回 + 错误隔离）</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          真实系统里的发布订阅往往需要异步：发布方不想被慢订阅者拖住，也不希望某个订阅者抛异常导致其他订阅者收不到消息。
          下面的 Broker 支持两种投递模式，并默认隔离单个订阅者的错误。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="asyncBrokerCode" title="async-broker.ts（完整可运行）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4 text-sm">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异步 publish 返回快：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">async: true</code> 时只把任务推入队列就立即 resolve，订阅者的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await sleep(...)</code> 在后台继续执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>错误隔离：</strong>一个订阅者抛错只打印日志，其他订阅者照常执行；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">isolateErrors: false</code> 则模拟严格模式，任一失败整个 publish 失败。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>单队列串行 drain：</strong>示例用一个简单队列保证任务按序出队；真实系统要加并发上限、重试、超时、死信队列——这就是 Kafka / NATS 等消息中间件解决的问题。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>前端项目里如果只是少量跨组件通信，优先用官方机制（props / emit / provide-inject / Pinia），
            确需跨模块时再用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">mitt</code> 这类轻量库；自己的业务代码不需要手写通用 Event Bus，
            但理解它的实现能帮你知道「为什么 on 之后一定要 off」「为什么事件名要集中管理」。</p>
        </aside>
      </section>

      <!-- 8. 常见误解 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见误解：这些到底属于哪一种？
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多争论来自「按实现细节归类」还是「按设计意图归类」。判断时只盯一个问题：<strong>发送方和接收方之间是否有一个不依赖双方的第三方中介？</strong>
          下面把前端与后端最常被问到的技术逐个定性。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">技术 / API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">更接近</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">DOM addEventListener</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者</td>
                <td class="px-4 py-2 border border-slate-200">目标节点（Subject）直接保存监听器列表并派发；没有独立的 Broker 对象，监听器直接依赖目标。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Vue $emit / props</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者（直接通信）</td>
                <td class="px-4 py-2 border border-slate-200">子组件直接向父组件发事件，父子之间有明确的组件关系与引用链；不是通过全局总线路由。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Vue 响应式 ref / watch</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者</td>
                <td class="px-4 py-2 border border-slate-200">依赖收集时 Dep 直接持有 effect 订阅者，赋值时同步触发；没有中间调度 broker。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">mitt / 自定义 Event Bus</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅</td>
                <td class="px-4 py-2 border border-slate-200">emit 与 on 双方都只认识 bus 实例和事件名，互相没有引用。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs"> Node EventEmitter</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">偏观察者（常被口语称作 pubsub）</td>
                <td class="px-4 py-2 border border-slate-200">事件发射器本身就是 Subject，监听器直接挂在它身上；只有当 EventEmitter 被当作全局共享 bus 用时，才呈现出发布订阅架构。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">RxJS Subject / Observable</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">混合（观察者 + 多播/管道）</td>
                <td class="px-4 py-2 border border-slate-200">Observable 订阅=观察者模式；Subject 可多播；跨组件共享的全局 Subject 相当于轻量 Broker，但缺少路由与队列语义。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Godot Signal</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者</td>
                <td class="px-4 py-2 border border-slate-200">Signal 属于发出它的对象，连接关系直接挂在对象上；Autoload EventBus 才是发布订阅。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Go channel</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">管道/队列原语（非 Broker）</td>
                <td class="px-4 py-2 border border-slate-200">本质是点对点或手动扇出；没有 Topic 路由表、多订阅者广播与持久化。基于 channel 可以手写 Hub 实现进程内发布订阅。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Kafka / NATS / RabbitMQ</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅</td>
                <td class="px-4 py-2 border border-slate-200">生产者与消费者完全通过 broker + topic 交互，支持持久化、消费组、重试、多订阅者。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Redis Pub/Sub</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅（轻量）</td>
                <td class="px-4 py-2 border border-slate-200">经 Redis 按 channel 广播；但「即发即忘」不持久化，订阅者离线期间消息丢失，需要可靠投递换 Redis Streams / Kafka。</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="space-y-3 mb-4">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-700 mb-1">❓ addEventListener 到底是观察者还是发布订阅？</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              按结构归为<strong>观察者</strong>：Button 对象自己保存回调列表，点击时直接调用。虽然浏览器内部有事件派发机制、也支持冒泡捕获与委托，
              但「事件目标直接持有监听器」这一点没有变，没有一个独立 Broker 让按钮和监听函数互相不认识。当然，如果面试官把「on/emit」的 API 形态都叫发布订阅，不必纠缠术语，
              <strong>直接说出「有无中介、依赖方向如何、同步还是异步」才是加分项</strong>。
            </p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-700 mb-1">❓ 用了 Promise / setTimeout 就是发布订阅吗？</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              不是。<strong>异步不是判断标准</strong>。观察者也可以在通知时把任务丢进微任务队列；内存 Event Bus 默认也往往是同步遍历处理器。
              决定模式的是结构：有没有一个不依赖双方的 Broker 负责接收、路由与调度。
            </p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-700 mb-1">❓ 发布订阅一定比观察者高级吗？</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              不是。它多了一层间接性，换来解耦、动态扩展与异步调度，也付出了调试困难、契约隐式、可能重复/丢失消息的代价。
              小范围内强相关的组件用观察者（或直接调用）<strong>更简单也更可靠</strong>；跨模块、多消费者、需要削峰或重试时才升级到发布订阅。
            </p>
          </div>
        </div>
      </section>

      <!-- 9. 选型建议 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          选型建议：从观察者到发布订阅的决策路径
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          选型的核心不是「哪个模式更好」，而是「你要的耦合程度与投递语义」。下面给出一张决策表、一套混合架构建议，以及从简单模式向发布订阅演进的路线。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">你的需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建议选择</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">父容器通知几个直接子组件更新</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者 / 直接调用</td>
                <td class="px-4 py-2 border border-slate-200">关系固定且生命周期一致，直接调用最清晰。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">一个状态被多个视图/组件监听，且需要立即同步刷新</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">观察者（或框架响应式）</td>
                <td class="px-4 py-2 border border-slate-200">同步、确定性高，不需要额外调度层。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">跨模块、跨页面、组件互不引用</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅（领域 Event Bus）</td>
                <td class="px-4 py-2 border border-slate-200">双方只依赖事件契约，模块可独立开发与卸载。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">一次操作触发多个不确定的下游副作用（通知、积分、审计、推送）</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅（可异步）</td>
                <td class="px-4 py-2 border border-slate-200">下游数量与实现可动态变化，主流程不被拖慢。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">跨进程 / 跨服务，需要重试、持久化、削峰</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">发布订阅 + 消息队列（Kafka / NATS）</td>
                <td class="px-4 py-2 border border-slate-200">进程内 Event Bus 无法提供持久化与投递保证。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">调用方必须立刻拿到处理结果或失败原因</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">直接调用 / 观察者同步通知</td>
                <td class="px-4 py-2 border border-slate-200">「发事件等回复」会把控制流拆碎，请求-响应语义用函数 / RPC 更直接。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">两个人写的小模块，互相都能看见源码</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-600">先用直接调用</td>
                <td class="px-4 py-2 border border-slate-400">过度解耦会让阅读成本大于收益，等边界稳定再抽事件。</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">混合架构：两者并不是二选一</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>小范围用观察者，大范围用发布订阅：</strong>同一个系统里，组件内部用 Signal / 回调 / 响应式（观察者），跨模块集成用领域事件总线（发布订阅），两者自然共存。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>按领域拆分总线：</strong>不要一个全局 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">eventBus</code> 承载所有事件；按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">orderBus</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uiBus</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">audioBus</code> 拆分，限制依赖边界，也方便单独卸载与测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件只表达「已发生的事实」：</strong>如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">order:paid</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">player:died</code>；需要某个组件做动作时，由订阅者自己决定，而不是把命令塞进事件名让别人猜。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>保留逃生通道：</strong>关键链路（支付、扣库存）不要只靠「发事件碰运气」，应保留显式调用或事务性 outbox 表；发布订阅用来做非阻塞的延伸处理。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">演进路线：什么时候从观察者升级为发布订阅</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>直接调用：</strong>两个对象能直接引用时，先写普通方法调用，代码最短、调用栈最清楚。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>观察者：</strong>发送方需要通知多个接收方、且生命周期由同一个所有者管理时，引入 Observer 接口 + 订阅列表。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>进程内 Event Bus：</strong>接收方跨模块、数量动态增加、发送方不该知道接收方时，抽出 Broker + 类型化事件表。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>消息队列：</strong>需要跨进程、持久化、重试、削峰、多消费组时，把 Broker 换成 Kafka / NATS / RabbitMQ，并补上幂等与监控。</span></li>
        </ol>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在代码评审中问两个问题就能避开 80% 的过度设计——
            ① 「这个事件有明确的多个接收方吗？」只有一个接收方，就直接调用；② 「接收方的生命周期和发送方一致吗？」一致且关系固定，观察者 / 直接引用更易维护。
            另外，为每个事件总线配一个「事件清单」文档或在类型上集中声明，防止半年后没人知道 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">update:data</code> 是谁在发、谁在听。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端框架其实就在做类似取舍：<strong>Vue 的 props / emit</strong> 是明确的父子通信（观察者式直连），<strong>Pinia</strong> 是共享状态仓库（组件读同一份数据，不互相发事件），
            <strong>mitt / 全局事件总线</strong> 才是发布订阅。当你想用事件总线传「我要拿 A 的结果」，通常说明该用状态管理或直接调用；
            当你要通知「订单已支付」这种事实、且订阅方会越来越多时，事件总线才真正值回票价。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与反模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些坑在观察者和发布订阅里都高频出现，尤其是「用起来很爽、出问题很难查」的事件总线。
        </p>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忘记取消订阅：</strong>组件销毁 / 场景切换 / 请求结束后没有 off，导致回调继续执行、持有已卸载对象的内存，甚至一次事件触发十几个重复回调。统一约定：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe()</code> 返回取消函数，并在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onUnmounted</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 中调用。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>事件名是魔法字符串：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">'user_login'</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">'user:login'</code> 混用，拼错不报错、只是静默不触发。集中定义常量或事件类型映射表，禁用零散字面量。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>通知过程中修改订阅列表：</strong>在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update()</code> 回调里退订自己或其他观察者，同步遍历数组会跳过元素或死循环。遍历前先复制一份快照（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[...handlers]</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Array.from(set)</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>一个回调异常拖垮全部通知：</strong>同步遍历中第一个订阅者抛错，后面的订阅者根本收不到。对非关键通知做错误隔离（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">try/catch</code> + 上报），同时保留明确日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用全局总线隐藏本该直连的逻辑：</strong>「点击按钮 → 发事件 → 另一个模块改状态 → 再发事件 → 第三个模块更新 UI」，调用链被切碎，读代码像破案。只有发送方不该知道接收方时才用事件；请求-响应、顺序流程用直接调用或状态机。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>依赖事件到达顺序：</strong>异步 Broker 下多个订阅者并发执行、消息重试后乱序，A 假设 B 已处理完再执行是脆弱设计。需要顺序时应使用同一个消费队列或显式依赖，或者在 payload 里带状态机版本。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>异步 publish 后不处理失败：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">void broker.publish(...)</code> 吞掉了 Promise 的 rejection，订阅者失败无人知晓。至少要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.catch()</code> 记录，关键路径要有重试与告警。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把高频道具塞进 EventBus：</strong>每帧移动、滚动、鼠标移动都走全局事件总线会造成频繁查表、分配与调试噪音；这类数据用本地直接绑定或按帧节流的专用通道。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：内存泄漏的两种典型形态</strong><br/>
            ① <strong>观察者列表只增不减</strong>：长生命周期 Subject 持有短生命周期 Observer，页面/场景销毁后对象无法回收；<br/>
            ② <strong>匿名函数无法退订</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">bus.subscribe('x', () =&gt; ...)</code> 之后拿不到同一个函数引用，就无法 off。解决办法是保存引用，或使用 subscribe 返回的取消函数，或像 Vue 那样在生命周期钩子里自动清理。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：发布订阅的「分布式幻觉」</strong><br/>
            进程内 Event Bus 是内存里的函数调用，<strong>不是消息队列</strong>：进程崩了消息就没了，没有持久化、ACK、重试、消费组。
            需要「重启不丢、下游失败能重试、流量高峰能缓冲」时，必须使用真正的消息中间件，并且消费端要做幂等（同一个事件可能被投递多次）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查事件相关 bug 时，最有效的手段是给总线加「开发期调试开关」：
            在 subscribe / publish / unsubscribe 时打印 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[bus] publish order:paid handlers=2</code> 这类日志，并记录调用栈；
            线上则借助 trace id 把发布与消费串起来。比起猜「是谁发的事件」，可观测性投入回报极高。</p>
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
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>唯一核心区别：</strong>有没有独立的 Broker / Event Bus 作为中介。观察者是 Subject 直接持有 Observer；发布订阅是 Publisher → Broker ← Subscriber。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同步 / 异步是投递策略：</strong>观察者可异步、内存 Bus 可同步；判断模式不要看是否用了 Promise，而要看依赖方向与是否有第三方调度。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>解耦有代价：</strong>发布订阅换来动态扩展、跨模块与异步削峰，也带来隐式契约、调试困难、泄漏与重复投递问题；用类型化事件表 + 取消函数 + 可观测性来对冲。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型顺序：</strong>直接调用 → 观察者 → 进程内 Event Bus → 消息队列。能直连就别上总线，只有接收方未知或会动态增长时才值得解耦。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>归类速查：</strong>addEventListener / Vue 响应式 / Godot Signal / 经典 Observer 偏观察者；mitt / 领域 Event Bus / Kafka / NATS 偏发布订阅；RxJS Subject 与 Node EventEmitter 视用法属于混合或偏观察者。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一步去看<Link :route="'Strategy'" text="策略模式 Strategy" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />：
          如果说发布订阅解决的是「对象之间怎么通知」，策略模式解决的是「算法之间怎么替换」——同样是把变化隔离开，但关注点从通信结构转到了行为封装。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            记住前端里最常用的两张图就够了：<strong>响应式 / DOM 事件</strong>是「对象直接持有订阅者」的观察者；<strong>mitt / EventBus / BroadcastChannel</strong> 是「通过事件名路由」的发布订阅。
            以后看到 <code class="bg-purple-100 px-1 rounded text-xs font-mono">.on()</code> 先问一句：接收者是挂在发送者身上，还是挂在中间人身上？答案立刻分明。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'PublishSubscribe'" text="← 上一节：发布订阅模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Strategy'" text="下一节：策略模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "概念与核心区别" },
  { id: "sec-2", name: "架构对比与流程" },
  { id: "sec-3", name: "详细适用场景" },
  { id: "sec-4", name: "🎬 动画一：双模式并排" },
  { id: "sec-5", name: "🎬 动画二：解耦演进" },
  { id: "sec-6", name: "🎬 动画三：同步 vs 异步" },
  { id: "sec-7", name: "实现代码" },
  { id: "sec-8", name: "常见误解" },
  { id: "sec-9", name: "选型建议" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

/* ========== 动画一：双模式并排 ========== */
const obsCols = ['16%', '50%', '84%']
const obsObservers = ['Observer 1', 'Observer 2', 'Observer 3']
const pubCols = ['25%', '75%']
const pubSubscribers = ['Subscriber 1', 'Subscriber 2']

const obsStep = ref(0)
const pubStep = ref(0)
let dualTimer: number | null = null

const obsPacketTop = computed(() => {
  const tops = ['17%', '37%', '57%', '74%']
  return tops[Math.min(obsStep.value, 3)]
})

const dualPhaseText = computed(() => {
  if (obsStep.value === 0) return '待发送，点击「发送消息」'
  if (obsStep.value === 1) return '消息离开源节点，Observer 直连 / PubSub 投向 Broker'
  if (obsStep.value === 2) return 'Observer 逐条调用中 / Broker 查表路由中'
  return '投递完成：两侧订阅者均收到消息'
})

function clearDualTimer() {
  if (dualTimer !== null) {
    window.clearInterval(dualTimer)
    dualTimer = null
  }
}

function playDual() {
  clearDualTimer()
  obsStep.value = 0
  pubStep.value = 0
  let step = 0
  dualTimer = window.setInterval(() => {
    step += 1
    obsStep.value = step
    pubStep.value = step
    if (step >= 3) {
      clearDualTimer()
    }
  }, 520)
}

function resetDual() {
  clearDualTimer()
  obsStep.value = 0
  pubStep.value = 0
}

/* ========== 动画二：解耦演进 ========== */
const obsObserversDyn = ref(['Observer 1', 'Observer 2'])
const obsPublishers = ref(1)
const pubSubscribersDyn = ref(['Subscriber 1', 'Subscriber 2'])
const pubPublishers = ref(1)
const obsLog = ref(['初始接线：Subject.observers = [Observer 1, Observer 2]'])
const pubLog = ref(['初始接线：Subscriber 1 / 2 向 Broker 订阅 order:created'])
const obsFileCount = ref(0)
const pubFileCount = ref(0)
const lastAction = ref<'none' | 'sub' | 'pub'>('none')
const pulseObs = ref(false)
const pulsePub = ref(false)
let pulseTimer: number | null = null

const evolutionText = computed(() => {
  if (lastAction.value === 'sub') return '新增订阅者：Observer 需动 Subject 侧，PubSub 只加一行 subscribe'
  if (lastAction.value === 'pub') return '新增发布者：Observer 要持有 Subject，PubSub 只调用 publish'
  return '点击按钮，对比新增参与者时两边要改多少代码'
})

function triggerPulse() {
  if (pulseTimer !== null) window.clearTimeout(pulseTimer)
  pulseObs.value = true
  pulsePub.value = true
  pulseTimer = window.setTimeout(() => {
    pulseObs.value = false
    pulsePub.value = false
    pulseTimer = null
  }, 900)
}

function addSubscriber() {
  const obsName = 'Observer ' + (obsObserversDyn.value.length + 1)
  const pubName = 'Subscriber ' + (pubSubscribersDyn.value.length + 1)
  obsObserversDyn.value = [...obsObserversDyn.value, obsName]
  pubSubscribersDyn.value = [...pubSubscribersDyn.value, pubName]
  obsFileCount.value += 2
  pubFileCount.value += 1
  lastAction.value = 'sub'
  obsLog.value = [
    ...obsLog.value,
    '新增 ' + obsName + '：需接入 Subject 引用，若通知方式不同还要改 Subject.notify',
  ]
  pubLog.value = [
    ...pubLog.value,
    '新增 ' + pubName + '：bus.subscribe("order:created", handler)，Broker 无需修改',
  ]
  triggerPulse()
}

function addPublisher() {
  obsPublishers.value += 1
  pubPublishers.value += 1
  obsFileCount.value += 2
  pubFileCount.value += 1
  lastAction.value = 'pub'
  obsLog.value = [
    ...obsLog.value,
    '新增发布者 ×' + obsPublishers.value + '：必须持有 Subject 引用并触发其状态变化',
  ]
  pubLog.value = [
    ...pubLog.value,
    '新增发布者 ×' + pubPublishers.value + '：bus.publish("order:created", payload)，只认识 Broker',
  ]
  triggerPulse()
}

function resetEvolution() {
  if (pulseTimer !== null) {
    window.clearTimeout(pulseTimer)
    pulseTimer = null
  }
  pulseObs.value = false
  pulsePub.value = false
  obsObserversDyn.value = ['Observer 1', 'Observer 2']
  obsPublishers.value = 1
  pubSubscribersDyn.value = ['Subscriber 1', 'Subscriber 2']
  pubPublishers.value = 1
  obsLog.value = ['初始接线：Subject.observers = [Observer 1, Observer 2]']
  pubLog.value = ['初始接线：Subscriber 1 / 2 向 Broker 订阅 order:created']
  obsFileCount.value = 0
  pubFileCount.value = 0
  lastAction.value = 'none'
}

/* ========== 动画三：同步 vs 异步投递 ========== */
type DeliveryMode = 'sync' | 'async'
const deliverySubs = [
  { name: '订阅者 A', cost: 500 },
  { name: '订阅者 B', cost: 700 },
  { name: '订阅者 C', cost: 400 },
]
const deliveryOffsets = [0, 500, 1200]
const deliveryMode = ref<DeliveryMode>('sync')
const deliveryRunning = ref(false)
const deliveryDone = ref(false)
const deliveryElapsed = ref(0)
const deliveryProgress = ref<number[]>([0, 0, 0])
let deliveryTimer: number | null = null

const totalSyncMs = deliverySubs.reduce((sum, sub) => sum + sub.cost, 0)
const totalAsyncMs = Math.max(...deliverySubs.map((sub) => sub.cost))

const deliveryCallerText = computed(() => {
  if (!deliveryRunning.value && !deliveryDone.value) return '待发送'
  if (deliveryMode.value === 'sync') {
    return deliveryDone.value ? '已解除阻塞（等完所有订阅者）' : '阻塞中：被订阅者逐个拖住'
  }
  if (deliveryElapsed.value < 60 && !deliveryDone.value) return '正在入队...'
  return deliveryDone.value ? '全程空闲（后台已处理完）' : '空闲：已拿到返回，后台并发处理中'
})

function clearDeliveryTimer() {
  if (deliveryTimer !== null) {
    window.clearInterval(deliveryTimer)
    deliveryTimer = null
  }
}

function computeProgress(mode: DeliveryMode, elapsed: number): number[] {
  return deliverySubs.map((sub, i) => {
    if (mode === 'sync') {
      return Math.max(0, Math.min(1, (elapsed - deliveryOffsets[i]) / sub.cost))
    }
    return Math.max(0, Math.min(1, elapsed / sub.cost))
  })
}

function setDeliveryMode(mode: DeliveryMode) {
  if (deliveryRunning.value) return
  deliveryMode.value = mode
  resetDelivery()
}

function playDelivery() {
  if (deliveryRunning.value) return
  clearDeliveryTimer()
  deliveryElapsed.value = 0
  deliveryProgress.value = [0, 0, 0]
  deliveryDone.value = false
  deliveryRunning.value = true
  const mode = deliveryMode.value
  const total = mode === 'sync' ? totalSyncMs : totalAsyncMs
  deliveryTimer = window.setInterval(() => {
    deliveryElapsed.value = Math.min(total, deliveryElapsed.value + 50)
    deliveryProgress.value = computeProgress(mode, deliveryElapsed.value)
    if (deliveryElapsed.value >= total) {
      deliveryDone.value = true
      deliveryRunning.value = false
      clearDeliveryTimer()
    }
  }, 50)
}

function resetDelivery() {
  clearDeliveryTimer()
  deliveryRunning.value = false
  deliveryDone.value = false
  deliveryElapsed.value = 0
  deliveryProgress.value = [0, 0, 0]
}

onUnmounted(() => {
  clearDualTimer()
  clearDeliveryTimer()
  if (pulseTimer !== null) {
    window.clearTimeout(pulseTimer)
    pulseTimer = null
  }
})

/* ========== 代码常量 ========== */
const architectureDiagram = `  观察者模式（Observer）                     发布订阅模式（Pub/Sub）
  ┌──────────────────────┐                  ┌──────────────────────┐
  │        Subject       │                  │      Publisher       │
  │  observers: O1,O2,O3 │                  │  publish(topic,msg)  │
  └──┬────────┬────────┬─┘                  └──────────┬───────────┘
     │ 直接    │ 直接    │ 直接                          │ 只认识 broker
     ▼ 调用    ▼ 调用    ▼ 调用                          ▼
  ┌──────┐ ┌──────┐ ┌──────┐                ┌──────────────────────┐
  │ Obs1 │ │ Obs2 │ │ Obs3 │                │  Broker / Event Bus  │
  └──────┘ └──────┘ └──────┘                │ 路由表: topic->[]     │
     ▲ 同步逐个通知，Subject 持有引用          └──┬────────┬─────────┘
                                                 │ 路由    │ 路由
                                                 ▼         ▼
                                            ┌────────┐ ┌────────┐
                                            │ Sub 1  │ │ Sub 2  │
                                            └────────┘ └────────┘

区别一句话：
  Observer : Subject ──直接依赖──▶ Observer（一对多，无中间层）
  Pub/Sub  : Publisher ──▶ Broker ──▶ Subscriber（多对多，有中间层）`

const observerCode = `// 观察者模式：Subject 直接持有 Observer 引用，同步逐个调用 update()
interface Observer<T> {
  update(event: T): void;
}

class Subject<T> {
  private observers = new Set<Observer<T>>();

  subscribe(observer: Observer<T>): () => void {
    this.observers.add(observer);
    return () => {
      this.observers.delete(observer);
    };
  }

  notify(event: T): void {
    // Subject 知道每个 Observer 的存在，直接调用
    for (const observer of this.observers) {
      observer.update(event);
    }
  }
}

interface OrderEvent {
  orderId: string;
  amount: number;
}

class StockDisplay implements Observer<OrderEvent> {
  update(event: OrderEvent): void {
    console.log("[库存看板] 扣减库存, 订单=" + event.orderId + ", 数量=" + event.amount);
  }
}

class EmailService implements Observer<OrderEvent> {
  update(event: OrderEvent): void {
    console.log("[邮件服务] 发送确认邮件, 订单=" + event.orderId);
  }
}

const orderSubject = new Subject<OrderEvent>();
const unsubDisplay = orderSubject.subscribe(new StockDisplay());
orderSubject.subscribe(new EmailService());

orderSubject.notify({ orderId: "ORD-1001", amount: 2 });
// 输出:
// [库存看板] 扣减库存, 订单=ORD-1001, 数量=2
// [邮件服务] 发送确认邮件, 订单=ORD-1001

unsubDisplay(); // 退订后不再收到
orderSubject.notify({ orderId: "ORD-1002", amount: 1 });
// 输出:
// [邮件服务] 发送确认邮件, 订单=ORD-1002`

const pubSubCode = `type Handler<T> = (payload: T) => void | Promise<void>;
type AnyHandler = (payload: any) => void | Promise<void>;

interface OrderCreated {
  orderId: string;
  amount: number;
}

interface UserRegistered {
  userId: string;
  email: string;
}

// 事件契约集中声明：事件名拼错或负载不对，编译期就能发现
interface EventMap {
  "order:created": OrderCreated;
  "user:registered": UserRegistered;
}

class TypedEventBus<Events> {
  private handlers = new Map<keyof Events, Set<AnyHandler>>();

  subscribe<K extends keyof Events>(topic: K, handler: Handler<Events[K]>): () => void {
    const set = this.handlers.get(topic) ?? new Set<AnyHandler>();
    set.add(handler as AnyHandler);
    this.handlers.set(topic, set);
    return () => {
      set.delete(handler as AnyHandler);
    };
  }

  publish<K extends keyof Events>(topic: K, payload: Events[K]): void {
    const set = this.handlers.get(topic);
    if (!set) return;
    // 发布者不认识任何订阅者；Broker 按 topic 路由
    set.forEach((handler) => handler(payload));
  }

  subscriberCount<K extends keyof Events>(topic: K): number {
    return this.handlers.get(topic)?.size ?? 0;
  }
}

const bus = new TypedEventBus<EventMap>();

const offInventory = bus.subscribe("order:created", function (event) {
  console.log("[库存] 订单 " + event.orderId + " 扣减 " + event.amount + " 件");
});
bus.subscribe("order:created", function (event) {
  console.log("[积分] 订单 " + event.orderId + " 增加 " + event.amount * 10 + " 积分");
});
bus.subscribe("user:registered", function (event) {
  console.log("[欢迎信] 发送给 " + event.email);
});

// 发布者只认识 bus 和事件名，不认识任何订阅者
bus.publish("order:created", { orderId: "ORD-1001", amount: 3 });
console.log("order:created 订阅者数量 = " + bus.subscriberCount("order:created"));
// 输出:
// [库存] 订单 ORD-1001 扣减 3 件
// [积分] 订单 ORD-1001 增加 30 积分
// order:created 订阅者数量 = 2

offInventory();
bus.publish("order:created", { orderId: "ORD-1002", amount: 1 });
// 输出:
// [积分] 订单 ORD-1002 增加 10 积分`

const asyncBrokerCode = `type AsyncHandler<T> = (payload: T) => void | Promise<void>;
type AnyHandler = (payload: any) => void | Promise<void>;

interface BrokerOptions {
  async: boolean;          // true: 入队后立即返回; false: 等全部处理完
  isolateErrors: boolean;  // 单个订阅者抛错不影响其他订阅者
}

const sleep = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms));

class AsyncBroker<Events> {
  private handlers = new Map<keyof Events, Set<AnyHandler>>();
  private queue: Array<() => Promise<void>> = [];
  private draining = false;

  constructor(
    private options: BrokerOptions = { async: true, isolateErrors: true }
  ) {}

  subscribe<K extends keyof Events>(topic: K, handler: AsyncHandler<Events[K]>): () => void {
    const set = this.handlers.get(topic) ?? new Set<AnyHandler>();
    set.add(handler as AnyHandler);
    this.handlers.set(topic, set);
    return () => {
      set.delete(handler as AnyHandler);
    };
  }

  async publish<K extends keyof Events>(topic: K, payload: Events[K]): Promise<void> {
    const set = this.handlers.get(topic);
    if (!set || set.size === 0) return;

    const jobs = Array.from(set).map((handler) => async () => {
      try {
        await handler(payload);
      } catch (error) {
        if (!this.options.isolateErrors) throw error;
        console.error("[Broker] 订阅者处理失败, topic=" + String(topic), error);
      }
    });

    if (this.options.async) {
      // 关键：只入队，不等待 => 发布方立刻返回
      this.queue.push(...jobs);
      this.drain();
      return;
    }

    await Promise.all(jobs.map((job) => job()));
  }

  private drain(): void {
    if (this.draining) return;
    this.draining = true;
    const run = async () => {
      while (this.queue.length > 0) {
        const job = this.queue.shift();
        if (job) await job();
      }
      this.draining = false;
    };
    void run();
  }
}

interface Events {
  "order:created": { orderId: string; amount: number };
}

async function main() {
  const broker = new AsyncBroker<Events>({ async: true, isolateErrors: true });

  broker.subscribe("order:created", async (event) => {
    await sleep(300);
    console.log("[库存] 处理完成 " + event.orderId);
  });
  broker.subscribe("order:created", async (event) => {
    await sleep(100);
    throw new Error("积分服务暂时不可用");
  });
  broker.subscribe("order:created", async (event) => {
    await sleep(200);
    console.log("[推送] 处理完成 " + event.orderId);
  });

  const start = Date.now();
  await broker.publish("order:created", { orderId: "ORD-2001", amount: 2 });
  console.log("publish 返回耗时 = " + (Date.now() - start) + "ms  (未等待订阅者)");

  await sleep(400);
  console.log("后台订阅者全部处理结束");
}
// 输出(耗时随环境略有波动):
// publish 返回耗时 = 1ms  (未等待订阅者)
// [Broker] 订阅者处理失败, topic=order:created  Error: 积分服务暂时不可用
// [推送] 处理完成 ORD-2001
// [库存] 处理完成 ORD-2001
// 后台订阅者全部处理结束`

const summaryCard = `┌──────────────── 观察者 vs 发布订阅 ────────────────┐
│ 观察者  Subject 直接持有 Observer[]，同步/异步调用 update() │
│ 发布订阅 Publisher → Broker(Event Bus) → Subscriber          │
│         双方只认 Broker 与 Topic，互不持有引用                 │
│ 分界线  有无独立中间层（不是同步/异步）                        │
│ 扩展    观察者新参与者需接入 Subject 侧；PubSub 只加自己这一端   │
│ 选型    能直连就别上总线；接收方未知/动态/跨进程时用发布订阅      │
│ 纪律    subscribe 返回取消函数；事件契约集中声明；异步要处理失败   │
│ 归类    DOM事件/Vue响应/Signal→观察者；mitt/Kafka/NATS→发布订阅  │
└────────────────────────────────────────────────────┘`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">观察者模式 Observer</h1>
          <p class="text-sm text-slate-500 mt-1">主题状态一变，所有订阅它的观察者自动收到通知——一对多依赖的经典解法</p>
        </div>
        <div class="flex items-center gap-3 shrink-0">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">行为型模式</span>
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
          <strong>观察者模式（Observer Pattern）</strong>定义对象间的一种<strong>一对多</strong>的依赖关系：
          当一个对象（称为 <strong>Subject / 主题 / 被观察者</strong>）的状态发生改变时，
          所有依赖它的对象（称为 <strong>Observer / 观察者</strong>）都会得到通知并被自动更新。
          主题不需要知道观察者是谁、要拿通知做什么，只负责维护一份「订阅名单」并在变化时逐个调用它们的更新方法。
        </p>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4">
          <p class="text-sm font-semibold text-slate-700 mb-2">它解决的真实问题</p>
          <p class="text-sm text-slate-600 leading-relaxed mb-2">
            假设你在写一个商品价格模块：价格变化后，<strong>图表要重绘、超价要告警、审计要落日志</strong>。
            如果不用观察者模式，最直觉的写法是在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setPrice()</code> 里把这三件事挨个写死：
          </p>
          <div class="mb-2">
            <Code language="ts" :code="problemCode" title="❌ 强耦合的写法（反面教材）" />
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            问题很明显：以后再加「推送 App 通知」「写缓存」，都得回来改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PriceSubject</code>；
            各个消费者还和主题绑死在一起，无法单独开关、无法测试、无法复用。
            观察者模式把「谁关心我」抽象成一份可增删的列表，主题只管 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">notify()</code>，
            新增消费者只需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">attach()</code>，符合开闭原则。
          </p>
        </div>

        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧭 观察者模式：一对多通知模型" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            观察者模式就是前端天天在用的三件事：
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">button.addEventListener('click', fn)</code>（DOM 元素是主题，回调是观察者）、
            Vue 的响应式系统（<code class="bg-purple-100 px-1 rounded text-xs font-mono">ref</code> 是被观察的状态，<code class="bg-purple-100 px-1 rounded text-xs font-mono">watchEffect</code> / 模板渲染是观察者），
            以及 Node 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventEmitter</code>。
            区别在于：DOM 与 Vue 把「订阅表 + 通知」藏进了框架内部，而观察者模式让你亲手写出这套机制。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 后端里，观察者常见形态是「<strong>状态变化后扇出通知</strong>」：
            一个价格/库存/订单对象的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">SetStatus</code> 触发多个下游动作——
            用 <strong>回调函数切片</strong>（<code class="bg-teal-100 px-1 rounded text-xs font-mono">[]func(Event)</code>）同步通知，
            或给每个观察者分配一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">chan Event</code> 异步通知。
            Go 没有内置的 Observer 类库，标准库 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Cond</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">context</code> 取消广播、
            以及 WebSocket 房间广播都是同一思想的变体——只是要自己操心锁、通道缓冲和退订清理。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            观察者模式就像<strong>杂志订阅</strong>：你在一家报社（Subject）登记地址（attach），
            报社出版新一期杂志时，不需要认识你本人，只要照着名单统一寄出（notify），每个订户自己决定拿到杂志后怎么用（update）；
            你搬家不想再看了，就打电话退订（detach），下次寄送名单里自然没有你。
            注意：是<strong>报社直接寄给你</strong>（主题认识观察者），这和「把稿子交给邮政/中转站，由中转站按主题分发」的发布订阅模式不同。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>观察者模式的关键词是「<strong>主题持有观察者列表</strong>」。
            如果中间多了一层事件中心、发布者与订阅者互相不认识，那更像是<strong>发布订阅模式</strong>——
            下一篇会详细区分两者。这里先记住：<strong>直接持有、直接调用 update</strong> 才是经典观察者。
          </p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：谁通知谁，怎么通知
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          经典观察者模式只有四个角色。实际写 TS 时经常把接口和实现合并，但角色分工一定要想清楚，
          否则很容易写成「主题里到处 if/else 判断观察者类型」的伪观察者。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应到前端</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应到 Go</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Subject（接口）</td>
                <td class="px-4 py-2 border border-slate-200">声明订阅管理：attach / detach / notify</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EventTarget</code> 接口</td>
                <td class="px-4 py-2 border border-slate-200">类型/接口定义：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Subscribe / Unsubscribe / Notify</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">ConcreteSubject</td>
                <td class="px-4 py-2 border border-slate-200">维护状态与观察者列表，状态变更时调用 notify</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ref&lt;number&gt;(0)</code> 这类响应式数据</td>
                <td class="px-4 py-2 border border-slate-200">带 <code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.RWMutex</code> 的结构体</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Observer（接口）</td>
                <td class="px-4 py-2 border border-slate-200">约定更新入口：<code class="bg-slate-100 px-1 rounded text-xs font-mono">update(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">事件回调函数 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">watch</code> 回调</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">func(event Event)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">ConcreteObserver</td>
                <td class="px-4 py-2 border border-slate-200">实现具体响应：重绘图表、亮红灯、写日志……</td>
                <td class="px-4 py-2 border border-slate-200">组件 / 渲染副作用 / 日志函数</td>
                <td class="px-4 py-2 border border-slate-200">各个下游 service 的回调或消费者 goroutine</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="📐 类图（简化版）" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">一次完整通知的执行流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>订阅</strong>：观察者调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subject.attach(observer)</code>（或函数式 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe(fn)</code>），主题把它放进列表。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>状态变化</strong>：外部调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setState(newValue)</code>，主题先更新自身状态，再触发通知。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>遍历通知</strong>：主题遍历观察者列表，<strong>逐个</strong>调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update(...)</code>；当前观察者完成后再轮到下一个。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>各自更新</strong>：每个观察者用自己的逻辑响应，彼此不知道对方存在，也不知道列表里还有谁。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600"><strong>退订</strong>：观察者不再需要通知时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">detach(observer)</code>，之后的通知自然跳过它。</span></li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">推送模型 vs 拉取模型</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          通知时「数据怎么给」有两种经典做法，选择它会影响耦合程度与性能：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推模型 Push</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">拉模型 Pull</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">update 签名</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">update(value, payload)</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">update(subject)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">观察者依赖</td>
                <td class="px-4 py-2 border border-slate-200">只依赖数据形状，不依赖主题类</td>
                <td class="px-4 py-2 border border-slate-200">需要知道 Subject 接口并主动调 getter</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">数据量</td>
                <td class="px-4 py-2 border border-slate-200">每次通知都携带完整数据，可能浪费</td>
                <td class="px-4 py-2 border border-slate-200">各观察者按需拉取，只取自己关心的字段</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">一致性</td>
                <td class="px-4 py-2 border border-slate-200">通知里就是快照，简单直观</td>
                <td class="px-4 py-2 border border-slate-200">拉取时可能已被后续修改，需自行注意时序</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">适用</td>
                <td class="px-4 py-2 border border-slate-200">事件/消息型、数据小的场景（前端事件、日志、告警）</td>
                <td class="px-4 py-2 border border-slate-200">状态对象庞大、观察者各取所需（Vue 响应式、模型视图）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：通知过程中不要直接修改观察者列表</strong><br/>
            如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">notify()</code> 正在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">for (const o of observers)</code> 遍历，
            某个观察者在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">update()</code> 里调用了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">detach()</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">attach()</code>，
            数组在迭代中被 <code class="bg-amber-100 px-1 rounded text-xs font-mono">splice/push</code> 修改，可能<strong>跳过下一个观察者</strong>或造成重复通知。
            稳妥做法：遍历前拷贝一份快照 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[...this.observers]</code>，本轮按快照通知，修改从下一轮生效。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>主题的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">attach</code> 要<strong>幂等</strong>（重复订阅同一观察者不应触发两次），
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">detach</code> 要<strong>安全</strong>（退订不存在的观察者不报错）；
            现代 TS 更推荐让 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">subscribe()</code> 返回一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">() =&gt; void</code> 退订函数，
            调用方只需保存这一个函数，不容易拿错引用，也方便在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">onUnmounted</code> 里统一清理。</p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端 · Go / 游戏开发 / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察者模式不是「越多越好」的装饰品。判断是否该用，抓住一句话：
          <strong>一个对象的内部变化，是否需要让数量不固定、且彼此独立的多个消费者同步响应？</strong>
          下面从四个工程视角拆解，每个视角都给出「何时用 / 何时别用 / 常见误用」。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端工程</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">DOM 事件、组件自定义事件；表单联动（一个筛选器变化，表格/统计/URL 同步更新）；Vue/React 状态变化驱动多个视图</td>
                <td class="px-4 py-2 border border-slate-200">父子组件简单传 props 就能解决；只有 1 个消费者且未来明确不会增加；需要严格同步返回值</td>
                <td class="px-4 py-2 border border-slate-200">手写全局 singleton event bus 跨组件广播，结果事件流向无迹可寻；忘记在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">onUnmounted</code> 退订造成内存泄漏</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">全局快捷键、主题切换、i18n 语言变更、离线状态变化等「广播型」事件</td>
                <td class="px-4 py-2 border border-slate-200">跨路由/跨模块的复杂通信，用 Pinia/Vuex 状态或正经的事件中心更可追踪</td>
                <td class="px-4 py-2 border border-slate-200">同一事件既被 UI 监听又被业务监听，且订阅顺序被隐式依赖（例如先渲染再计算）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端工程 · Go</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">进程内配置/开关变更后刷新多个缓存与连接池；网关/房间广播（WebSocket 房间内所有连接）；限流器/熔断器状态变化通知监控指标</td>
                <td class="px-4 py-2 border border-slate-200">跨服务通信（用消息队列/Kafka/NATS 等发布订阅基础设施）；需要可靠投递、持久化、重试的业务事件</td>
                <td class="px-4 py-2 border border-slate-200">在持锁状态下同步调用观察者回调，回调里又访问同一把锁 → 死锁；慢消费者阻塞 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Notify</code> 拖垮主流程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">单机进程内、通知语义是「best effort」的最佳努力通知（丢了可接受、下次变化会补上）</td>
                <td class="px-4 py-2 border border-slate-200">观察者回调会 panic 且未 recover、或回调耗时不可控——会直接拖垮主题调用方</td>
                <td class="px-4 py-2 border border-slate-200">向已关闭的 channel 发送导致 panic；观察者 goroutine 退出未退订，channel 堆积或泄漏；map 遍历顺序被误当成通知顺序</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">玩家生命值/金币变化驱动血条 UI、成就系统、音效；Boss 进入二阶段通知小怪与场景机关（Godot 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code> 就是一等公民的观察者）</td>
                <td class="px-4 py-2 border border-slate-200">每帧高频变化的物理位置（应直接轮询/在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里读，没必要每次变化发信号）</td>
                <td class="px-4 py-2 border border-slate-200">节点释放后信号连接没断开导致报错或悬空回调；把 UI 更新写成信号链里层层嵌套，难以调试</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">C# 事件 <code class="bg-slate-100 px-1 rounded text-xs font-mono">event Action&lt;int&gt;</code> 用于非 Node 的纯 C# 模型层，Godot 信号用于节点间</td>
                <td class="px-4 py-2 border border-slate-200">需要强顺序保证的战斗结算（应显式调用阶段函数，而非依赖订阅顺序）</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code> 忘记 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code>，切换场景后旧 UI 仍在响应</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🧰 日常工程 / 业务系统</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">工作流引擎的状态流转钩子（订单从待支付→已支付时触发库存、积分、通知）；监控告警规则；配置中心热更新</td>
                <td class="px-4 py-2 border border-slate-200">核心交易链路要求「必须全部成功或补偿」——这种一致性要靠事务/可靠消息，不能靠内存里的观察者</td>
                <td class="px-4 py-2 border border-slate-200">把观察者当成「异步任务队列」用：没有持久化、没有重试，进程重启通知就丢了</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">领域模型内部事件（DDD 中聚合根发布领域事件，进程内分发给同一事务/后续副作用）</td>
                <td class="px-4 py-2 border border-slate-200">观察者之间存在强依赖链（B 依赖 A 更新结果）时，改成显式编排步骤更清晰</td>
                <td class="px-4 py-2 border border-slate-200">一个观察者抛异常导致后面所有观察者都没执行——必须做异常隔离</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">与发布订阅 / 事件总线的区别速览</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">观察者 Observer</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">发布订阅 Publish-Subscribe</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件总线 EventBus</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">中介</td>
                <td class="px-4 py-2 border border-slate-200">无，Subject 直接持有 Observer</td>
                <td class="px-4 py-2 border border-slate-200">有，Broker / Topic 作为中介</td>
                <td class="px-4 py-2 border border-slate-200">有，常是进程内 Broker 的轻量实现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">耦合度</td>
                <td class="px-4 py-2 border border-slate-200">双方通过接口认识（主题认识观察者）</td>
                <td class="px-4 py-2 border border-slate-200">发布者、订阅者互不知晓，只认识 Broker / topic</td>
                <td class="px-4 py-2 border border-slate-200">双方只认识总线与事件名</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">通信粒度</td>
                <td class="px-4 py-2 border border-slate-200">主题的所有观察者都收到同一份通知</td>
                <td class="px-4 py-2 border border-slate-200">按 topic 过滤，只有匹配订阅者收到</td>
                <td class="px-4 py-2 border border-slate-200">按事件名/频道分发</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">典型同步性</td>
                <td class="px-4 py-2 border border-slate-200">通常同步逐个调用 update</td>
                <td class="px-4 py-2 border border-slate-200">可同步可异步（队列、跨进程）</td>
                <td class="px-4 py-2 border border-slate-200">进程内多同步，也可异步派发</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">典型实现</td>
                <td class="px-4 py-2 border border-slate-200">DOM 事件、Vue 响应式、Go channel 扇出</td>
                <td class="px-4 py-2 border border-slate-200">Kafka、NATS、Redis Pub/Sub、Godot 信号总线</td>
                <td class="px-4 py-2 border border-slate-200">mitt、EventEmitter、Go 自研 EventBus</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把「观察者」滥用成万能胶水</strong><br/>
          观察者最大的代价是<strong>间接性</strong>：调用栈变浅，但数据流变隐晦。团队里常见病是「一个点击发出 6 个事件，每个事件又被 3 个模块监听」，
          出 bug 时没人知道谁改了状态。经验法则：<strong>显式调用能写清楚的地方就别上观察者</strong>；
          只有「消费者数量会增长、且彼此不需要知道对方」时才值得引入。事件命名要带领域前缀（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">price:changed</code>），并给关键事件写清文档。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 Vue 3 里，<code class="bg-blue-100 px-1 rounded text-xs font-mono">watch</code> 默认是「浅层 + 异步批处理」的观察者，
          而 <code class="bg-blue-100 px-1 rounded text-xs font-mono">watchEffect</code> 会自动收集依赖。理解观察者模式后你会明白：
          Vue 并没有魔法，它只是用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Proxy</code> 拦截读写，记录「哪个 effect 读了哪个属性」，
          属性变更时再反过来通知这些 effect 重新执行——本质上就是自动化的观察者模式。
          </p>
        </aside>
      </section>

      <!-- 4. 动画演示一 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          动画演示一：状态变更 → 逐个通知观察者
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          左侧是 <strong>PriceSubject</strong>（持有 3 个观察者）。点击「⚡ 状态变更」，主题节点变红发光，
          状态值沿着箭头<strong>依次</strong>送到每一个观察者——消息到达哪个节点，哪个节点就弹跳并更新显示。
          「下一步」可以一步一步看清每个观察者被调用的瞬间；「重置」回到初始状态。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-4">
          <span class="bg-rose-50 text-rose-700 px-2 py-1 rounded-full text-xs font-mono">Subject 状态: {{ subjectValue }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full text-xs font-mono">已通知 {{ notifiedCount }}/{{ activeSubs.length }}</span>
          <span
            :class="playing ? 'bg-emerald-50 text-emerald-700' : done ? 'bg-cyan-50 text-cyan-700' : started ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500'"
            class="px-2 py-1 rounded-full text-xs font-mono"
          >{{ phaseLabel }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button
            @click="fireObserver"
            class="px-4 py-2 rounded-lg bg-rose-500 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >⚡ 状态变更</button>
          <button
            @click="playObserver"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >▶ 播放</button>
          <button
            @click="nextObserver"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >⏭ 下一步</button>
          <button
            @click="resetObserver"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <div class="grid grid-cols-1 md:grid-cols-[170px_1fr_220px] md:gap-x-3 md:items-center">
            <!-- Subject -->
            <div
              :class="[
                'md:row-span-3 self-center rounded-2xl border-2 p-4 text-center transition-all duration-500 mb-3 md:mb-0',
                started && !done
                  ? 'border-rose-500 bg-rose-50 shadow-lg shadow-rose-200 scale-105'
                  : done
                    ? 'border-emerald-400 bg-emerald-50'
                    : 'border-slate-300 bg-white'
              ]"
            >
              <p class="text-[11px] font-mono text-slate-500 mb-1">«Subject»</p>
              <p class="text-sm font-bold text-slate-800 mb-1">📡 PriceSubject</p>
              <p class="text-[11px] text-slate-500 mb-2">observers: [3]</p>
              <p
                :class="started && !done ? 'text-rose-600' : done ? 'text-emerald-600' : 'text-slate-400'"
                class="text-2xl font-bold font-mono transition-all duration-500"
              >{{ subjectValue }}</p>
              <p class="text-[10px] text-slate-400 mt-1">{{ started && !done ? 'notify() 调用中…' : done ? 'notify() 完成' : 'setPrice() 等待触发' }}</p>
            </div>

            <!-- 每行：箭头 + 观察者 -->
            <template v-for="(obs, i) in obsList" :key="obs.role">
              <div class="relative h-12 flex items-center">
                <div
                  :class="[
                    'absolute left-5 right-2 top-1/2 h-0.5 transition-all duration-500',
                    activeIdx === i ? 'bg-rose-400' : lastVals[i] >= 0 ? 'bg-emerald-300' : 'bg-slate-200'
                  ]"
                ></div>
                <div
                  :class="[
                    'absolute top-1/2 -mt-1.5 w-3 h-3 rounded-full bg-rose-500 shadow-md transition-all duration-500',
                    activeIdx === i ? 'opacity-100 scale-110' : 'opacity-0 scale-50'
                  ]"
                  :style="{ left: activeIdx === i ? 'calc(100% - 30px)' : '18px' }"
                ></div>
                <span
                  :class="activeIdx === i ? 'text-rose-600 font-semibold' : lastVals[i] >= 0 ? 'text-emerald-600' : 'text-slate-400'"
                  class="absolute left-2 top-0 text-[10px] font-mono transition-all duration-500"
                >update(v)</span>
                <span
                  :class="activeIdx === i ? 'text-rose-500 translate-x-1' : 'text-slate-300'"
                  class="absolute right-0 top-1/2 -translate-y-1/2 text-sm transition-all duration-500"
                >→</span>
              </div>
              <div
                :class="[
                  'rounded-xl border-2 p-3 transition-all duration-500 mb-3 md:mb-0',
                  activeIdx === i
                    ? 'border-rose-500 bg-rose-50 shadow-lg -translate-y-1 scale-105'
                    : lastVals[i] >= 0
                      ? 'border-emerald-300 bg-emerald-50'
                      : 'border-slate-200 bg-white'
                ]"
              >
                <div class="flex items-center justify-between mb-1">
                  <span class="text-sm font-semibold text-slate-800">{{ obs.icon }} {{ obs.name }}</span>
                  <span
                    :class="activeIdx === i ? 'bg-rose-500 text-white' : lastVals[i] >= 0 ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-500'"
                    class="text-[10px] px-2 py-0.5 rounded-full font-medium transition-all duration-500"
                  >{{ activeIdx === i ? '更新中' : lastVals[i] >= 0 ? '已更新' : '等待' }}</span>
                </div>
                <p class="text-[11px] font-mono text-slate-500">{{ obs.role }}.update()</p>
                <p
                  :class="activeIdx === i ? 'text-rose-700' : lastVals[i] >= 0 ? 'text-emerald-700' : 'text-slate-400'"
                  class="text-xs mt-1 font-mono transition-all duration-500"
                >{{ lastVals[i] >= 0 ? '收到状态 = ' + lastVals[i] : '尚未收到通知' }}</p>
              </div>
            </template>
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[110px]">
          <p class="text-slate-400 mb-2">// 通知日志（与上方节点高亮同步）</p>
          <p v-if="!started" class="text-slate-500">等待调用 subject.setPrice(nextValue) ...</p>
          <p v-else class="text-rose-300">[Subject] setPrice({{ subjectValue }}) → notify() 开始遍历 observers</p>
          <p
            v-for="(obs, i) in obsList"
            :key="'log-' + obs.role"
            class="leading-6 transition-all duration-500"
            :class="activeIdx === i ? 'text-cyan-300 font-semibold' : lastVals[i] >= 0 ? 'text-emerald-300' : 'text-slate-600'"
          >
            {{ lastVals[i] >= 0 ? '[Observer] ' + obs.role + '.update(' + lastVals[i] + ') ✓' : '[Observer] ' + obs.role + ' 等待通知…' }}
          </p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：主题变红后，通知是<strong>串行</strong>到达每个观察者的——这正是同步 <code>notify()</code> 遍历列表的表现。
          三个观察者彼此不知道对方收到了什么，主题也不知道它们拿数据做了什么，这就是「一对多、松耦合」的直观形态。
        </p>
      </section>

      <!-- 5. 动画演示二 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          动画演示二：订阅 / 退订——通知链路动态变化
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察者的列表是<strong>动态</strong>的。点击「退订/重新订阅 Observer2」，可以看到 Observer2 的链路变成灰色虚线，
          之后的状态变更会<strong>跳过它</strong>；重新订阅后，链路恢复实线，它又回到通知名单里。
          也可以单独切换其他节点，感受 <code>attach()</code> / <code>detach()</code> 如何改变观察者列表。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-4">
          <span class="bg-rose-50 text-rose-700 px-2 py-1 rounded-full text-xs font-mono">Subject 状态: {{ subjectValue2 }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full text-xs font-mono">已通知 {{ notifiedCount2 }}/{{ activeSubs2.length }}</span>
          <span class="bg-slate-100 text-slate-500 px-2 py-1 rounded-full text-xs font-mono">跳过 {{ 3 - activeSubs2.length }}</span>
          <span
            :class="playing2 ? 'bg-emerald-50 text-emerald-700' : done2 ? 'bg-cyan-50 text-cyan-700' : started2 ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500'"
            class="px-2 py-1 rounded-full text-xs font-mono"
          >{{ phaseLabel2 }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button
            @click="toggleObserver2"
            :class="subs2[1] ? 'bg-amber-500 text-white' : 'bg-emerald-600 text-white'"
            class="px-4 py-2 rounded-lg text-sm font-medium active:scale-95 transition-all duration-150"
          >{{ subs2[1] ? '⛔ 退订 Observer2' : '➕ 重新订阅 Observer2' }}</button>
          <button
            @click="fireObserver2"
            class="px-4 py-2 rounded-lg bg-rose-500 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >⚡ 状态变更</button>
          <button
            @click="playObserver2"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >▶ 播放</button>
          <button
            @click="nextObserver2"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >⏭ 下一步</button>
          <button
            @click="resetObserver2"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <div class="grid grid-cols-1 md:grid-cols-[170px_1fr_230px] md:gap-x-3 md:items-center">
            <!-- Subject2 -->
            <div
              :class="[
                'md:row-span-3 self-center rounded-2xl border-2 p-4 text-center transition-all duration-500 mb-3 md:mb-0',
                started2 && !done2
                  ? 'border-rose-500 bg-rose-50 shadow-lg shadow-rose-200 scale-105'
                  : done2
                    ? 'border-emerald-400 bg-emerald-50'
                    : 'border-slate-300 bg-white'
              ]"
            >
              <p class="text-[11px] font-mono text-slate-500 mb-1">«Subject»</p>
              <p class="text-sm font-bold text-slate-800 mb-1">📡 PriceSubject</p>
              <p class="text-[11px] text-slate-500 mb-2">observers: [{{ activeSubs2.length }}]</p>
              <p
                :class="started2 && !done2 ? 'text-rose-600' : done2 ? 'text-emerald-600' : 'text-slate-400'"
                class="text-2xl font-bold font-mono transition-all duration-500"
              >{{ subjectValue2 }}</p>
              <p class="text-[10px] text-slate-400 mt-1">{{ started2 && !done2 ? '正在遍历名单…' : done2 ? '本轮通知结束' : '等待状态变更' }}</p>
            </div>

            <template v-for="(obs, i) in obsList" :key="'sub-' + obs.role">
              <div class="relative h-12 flex items-center">
                <div
                  v-if="subs2[i]"
                  :class="[
                    'absolute left-5 right-2 top-1/2 h-0.5 transition-all duration-500',
                    activeIdx2 === i ? 'bg-rose-400' : lastVals2[i] >= 0 ? 'bg-emerald-300' : 'bg-slate-200'
                  ]"
                ></div>
                <div
                  v-else
                  class="absolute left-5 right-2 top-1/2 border-t-2 border-dashed border-slate-300"
                ></div>
                <div
                  v-if="subs2[i]"
                  :class="[
                    'absolute top-1/2 -mt-1.5 w-3 h-3 rounded-full bg-rose-500 shadow-md transition-all duration-500',
                    activeIdx2 === i ? 'opacity-100 scale-110' : 'opacity-0 scale-50'
                  ]"
                  :style="{ left: activeIdx2 === i ? 'calc(100% - 30px)' : '18px' }"
                ></div>
                <span
                  :class="!subs2[i] ? 'text-slate-400' : activeIdx2 === i ? 'text-rose-600 font-semibold' : lastVals2[i] >= 0 ? 'text-emerald-600' : 'text-slate-400'"
                  class="absolute left-2 top-0 text-[10px] font-mono transition-all duration-500"
                >{{ subs2[i] ? 'update(v)' : '已退订 · 跳过' }}</span>
                <span
                  :class="!subs2[i] ? 'text-slate-300' : activeIdx2 === i ? 'text-rose-500 translate-x-1' : 'text-slate-300'"
                  class="absolute right-0 top-1/2 -translate-y-1/2 text-sm transition-all duration-500"
                >{{ subs2[i] ? '→' : '⤫' }}</span>
              </div>
              <div
                :class="[
                  'rounded-xl border-2 p-3 transition-all duration-500 mb-3 md:mb-0',
                  !subs2[i]
                    ? 'border-dashed border-slate-300 bg-slate-100 opacity-60'
                    : activeIdx2 === i
                      ? 'border-rose-500 bg-rose-50 shadow-lg -translate-y-1 scale-105'
                      : lastVals2[i] >= 0
                        ? 'border-emerald-300 bg-emerald-50'
                        : 'border-slate-200 bg-white'
                ]"
              >
                <div class="flex items-center justify-between mb-1">
                  <span class="text-sm font-semibold text-slate-800">{{ obs.icon }} {{ obs.name }}</span>
                  <span
                    :class="!subs2[i] ? 'bg-slate-200 text-slate-500' : activeIdx2 === i ? 'bg-rose-500 text-white' : lastVals2[i] >= 0 ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-500'"
                    class="text-[10px] px-2 py-0.5 rounded-full font-medium transition-all duration-500"
                  >{{ !subs2[i] ? '未订阅' : activeIdx2 === i ? '更新中' : lastVals2[i] >= 0 ? '已更新' : '已订阅' }}</span>
                </div>
                <div class="flex items-center justify-between">
                  <p class="text-[11px] font-mono text-slate-500">{{ obs.role }}.update()</p>
                  <button
                    v-if="i !== 1"
                    @click="toggleSub(i)"
                    :class="subs2[i] ? 'bg-rose-50 text-rose-600 hover:bg-rose-100' : 'bg-emerald-50 text-emerald-700 hover:bg-emerald-100'"
                    class="text-[10px] px-2 py-0.5 rounded-full font-medium active:scale-95 transition-all duration-150"
                  >{{ subs2[i] ? '退订' : '订阅' }}</button>
                  <span v-else class="text-[10px] text-amber-600 font-medium">★ 重点切换</span>
                </div>
                <p
                  :class="!subs2[i] ? 'text-slate-400' : activeIdx2 === i ? 'text-rose-700' : lastVals2[i] >= 0 ? 'text-emerald-700' : 'text-slate-400'"
                  class="text-xs mt-1 font-mono transition-all duration-500"
                >{{ !subs2[i] ? '不在观察者列表中，不会被调用' : lastVals2[i] >= 0 ? '收到状态 = ' + lastVals2[i] : '等待通知' }}</p>
              </div>
            </template>
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[120px]">
          <p class="text-slate-400 mb-2">// 观察者列表变化与通知日志</p>
          <p class="text-violet-300 mb-1">observers = [{{ activeSubs2.map(i => obsList[i].role).join(', ') || '空' }}]</p>
          <p v-if="!started2" class="text-slate-500">等待 setPrice() 或切换订阅状态…</p>
          <template v-else>
            <p class="text-rose-300">[Subject] setPrice({{ subjectValue2 }}) → notify()</p>
            <p
              v-for="(line, i) in subLogs2"
              :key="'sublog-' + i"
              class="leading-6 transition-all duration-500"
              :class="i === activeIdx2 ? 'text-cyan-300 font-semibold' : subs2[i] && lastVals2[i] >= 0 ? 'text-emerald-300' : !subs2[i] ? 'text-slate-600' : 'text-slate-500'"
            >{{ line }}</p>
          </template>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：退订后，<strong>观察者列表长度立刻减少</strong>，通知日志里直接跳过该节点；
          重新订阅则重新 <code>attach()</code>，下一轮通知恢复投递。这也是为什么前端组件卸载时必须退订——
          否则组件销毁了，主题名单里还留着它的回调。
        </p>
      </section>

      <!-- 6. 基础实现代码 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码一：从零写出经典观察者模式（TypeScript）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先用最标准的接口写法实现一遍：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Observer</code> 接口约定
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update(value)</code>，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Subject</code> 接口约定订阅管理与通知；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PriceSubject</code> 维护价格与观察者列表。
          这段代码可以直接丢进任意 TS 项目（或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ts-node</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bun run</code>）运行。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="observerBasicCode" title="observer-basic.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（顺序与 attach 顺序一致）：</p>
        <div class="mb-4">
          <Code language="bash" :code="observerBasicOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>attach 幂等</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">includes</code> 防止同一观察者被注册两次，否则一次状态变化会触发两次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>detach 安全</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">indexOf</code> 判断存在再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">splice</code>，对不存在的观察者静默返回，不抛错。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态与通知绑定</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setPrice</code> 先赋值再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">notify</code>，保证观察者读到的一定是新值；不要把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">notify</code> 写成 public 让外部随意调用，避免状态与通知脱节。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>setPrice 判断是否真的变化</strong>：示例刻意没加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (p === this.price) return</code>，实际项目里加上它可以避免「值没变也通知一圈」的无谓开销。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            上面这段 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Subject/Observer</code> 的接口分工，和 Vue 内部
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Dep</code>（依赖收集器，对应 Subject）与
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">ReactiveEffect</code>（响应式副作用，对应 Observer）几乎同构：
            effect 执行时把自己 <code class="bg-purple-100 px-1 rounded text-xs font-mono">track</code> 进 Dep 的订阅集合，数据变化时 Dep 遍历集合并 <code class="bg-purple-100 px-1 rounded text-xs font-mono">trigger</code> 它们。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            如果把这套接口翻译成 Go：<code class="bg-teal-100 px-1 rounded text-xs font-mono">type Observer interface &#123; Update(price float64) &#125;</code>，
            Subject 内部用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Observer</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.RWMutex</code> 保护；
            要实现「同一观察者不重复注册」，Go 里通常用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[Observer]struct&#123;&#125;</code> 而不是 slice（但 map 遍历无序）。
            第 8 节会给出带退订与 channel 的 Go 版本。
          </p>
        </aside>
      </section>

      <!-- 7. 推/拉模型与健壮实现 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实现代码二：推模型 vs 拉模型 + 通知修改安全
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          经典 GoF 书里把观察者分为<strong>推（push）</strong>和<strong>拉（pull）</strong>两种更新方式。
          推模型由主题把变化后的数据直接塞进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update(payload)</code>；
          拉模型只传主题引用，观察者自己调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getState()</code> 拿需要的字段。
          下面代码同时演示两种模型，以及「通知过程中有观察者退订」时的安全遍历方式。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="pushPullCode" title="push-pull.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（注意拉模型里各观察者只取了自己要的字段）：</p>
        <div class="mb-4">
          <Code language="bash" :code="pushPullOutput" title="📟 Output" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">通知安全：拷贝快照 + 异常隔离</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          真实项目里，观察者的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update()</code> 可能做三件危险的事：
          <strong>抛异常</strong>、<strong>退订自己</strong>、<strong>吞掉/阻塞</strong>。
          主题的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">notify()</code> 必须保证：
          一个观察者出问题不影响其他观察者；遍历期间修改列表不破坏本轮通知；顺序稳定可预期。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="robustNotifyCode" title="robust-subject.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="robustNotifyOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code></strong>：天然去重、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">delete</code> O(1)，比数组 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">indexOf + splice</code> 更干净；但 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code> 迭代顺序即插入顺序（ES2015 规范保证），可预期。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么快照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for (const fn of [...this.observers])</code> 让本轮通知基于开始时的名单；通知期间新增的观察者从下一轮开始生效，退订的观察者本轮仍会被调用一次（可以接受且语义清晰）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常隔离</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">try/catch</code> 包住单个观察者调用，记录错误后继续下一个；否则第一个观察者抛错会「一锅端」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回退订函数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe(fn)</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">() =&gt; void</code>，调用方不用记住原始函数引用，也不怕传错对象；多次调用退订函数是安全的（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">delete</code> 幂等）。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：异常隔离不是万能的</strong><br/>
          捕获后如果只是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">console.error</code> 而不上报，线上会悄悄丢通知。
          更好的做法是：把观察者错误交给统一错误上报（Sentry / 日志告警），并在关键路径下拒绝「静默失败」；
          如果业务要求「所有观察者都成功才算成功」，那观察者模式就不合适了，应改成显式编排或事务流程。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>推模型和拉模型并非二选一。Vue 的响应式更接近拉模型（追踪后按需读取属性），
          而 DOM 事件是典型推模型（<code class="bg-blue-100 px-1 rounded text-xs font-mono">MouseEvent</code> 对象直接交给你）。
          工程里常见的折中是「<strong>推轻量信号，拉完整状态</strong>」——通知里带 <code class="bg-blue-100 px-1 rounded text-xs font-mono">&#123; changedKeys &#125;</code>，
          观察者再按需读取，避免每次通知都复制大对象。
          </p>
        </aside>
      </section>

      <!-- 8. 退订、内存泄漏与 WeakMap/AbortController -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实现代码三：退订与内存泄漏——AbortController / WeakMap / Vue 清理
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察者模式在生产里最常踩的坑是<strong>忘记退订</strong>：主题是长生命周期对象（全局 store、单例 service、DOM 节点、window），
          观察者是短生命周期对象（组件实例、弹窗、路由页面）。观察者销毁了但名单里还在，主题就一直持有它的引用——
          轻则重复触发，重则内存泄漏，甚至回调里访问已销毁的状态报错。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">1) AbortController：一次 abort 清理所有订阅</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AbortController</code> 原本是给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fetch</code> 用的，
          但它天生是一个「取消信号」：把它传给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">addEventListener</code>、观察者订阅或自定义异步任务，
          调用一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">controller.abort()</code> 就能批量退订，特别适合组件卸载 / 请求结束时统一收尾。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="abortControllerCode" title="abortable-subject.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="abortControllerOutput" title="📟 Output" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2) WeakMap：把 DOM 节点与退订函数绑定，避免强引用</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          典型场景：给动态创建的 DOM 节点挂上观察者，节点被移除后希望自动回收。
          用普通 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map&lt;HTMLElement, () =&gt; void&gt;</code> 保存退订函数，会<strong>反向强引用节点</strong>，
          导致节点永远无法被 GC；换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeakMap</code> 后，键是弱引用——
          当节点没有其他引用时可以被回收，对应的条目也随之消失，不会再拖住整个观察者链路。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="weakMapCode" title="weakmap-binding.ts" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：WeakMap 不是「自动退订」魔法</strong><br/>
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">WeakMap</code> 的键只有在<strong>没有任何其他强引用</strong>时才会被回收。
          如果观察者回调闭包里捕获了主题、或者主题的观察者列表仍然强引用回调（回调又闭包捕获了 DOM 节点），
          WeakMap 里的条目也救不了你——因为<strong>真正的强引用链在 Subject 的订阅列表里</strong>。
          所以 WeakMap 适合保存「辅助元数据 / 退订句柄」；<strong>真正断链仍然要靠显式退订或 AbortSignal</strong>。
          另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">WeakMap</code> 不可遍历、无法 <code class="bg-amber-100 px-1 rounded text-xs font-mono">size</code>，不能拿来做订阅列表本身。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">3) Vue 中：watch / watchEffect 与 onUnmounted</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          Vue 3 的响应式系统本身就是观察者模式，提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">watch</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">watchEffect</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onCleanup</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">effectScope</code> 管理订阅生命周期。
          组件内创建的 watcher 会在组件卸载时自动停止，但<strong>手动创建的第三方订阅</strong>（比如自己写的 Subject）必须自己清理。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="vueObserverCode" title="use-price-observer.ts（Vue 3）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>watch 返回 stop 函数</strong>：调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">stop()</code> 即退订；在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setup</code> 里创建的 watcher 也会随组件卸载自动停止。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>onCleanup</strong>：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">watch</code> 回调里注册清理函数，effect 重新执行前或停止时会先执行它，适合取消上一轮请求 / 定时器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>effectScope</strong>：把一组 effect 包进同一个 scope，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scope.stop()</code> 一次性停止全部，适合 composable 内部管理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自己写的 Subject</strong>：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onMounted</code> 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subscribe</code>，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onUnmounted</code> 里调用返回的退订函数，成对出现。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">AbortController</code> 像前端的「总电闸」：<code class="bg-purple-100 px-1 rounded text-xs font-mono">fetch(url, &#123; signal &#125;)</code>、
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener('click', fn, &#123; signal &#125;)</code>、
          自定义 <code class="bg-purple-100 px-1 rounded text-xs font-mono">subscribe(fn, signal)</code> 共用同一个 signal，拉闸即全部取消；
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">WeakMap</code> 像贴在 DOM 节点上的「便利贴」：节点还在时能查到对应退订函数，节点被回收时便利贴跟着消失，不会反过来拽住节点。
          </p>
        </aside>
      </section>

      <!-- 9. Go 后端与 Godot 实战 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          后端与游戏实战：Go channel 观察者 + Godot C# 信号
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ Go：带锁与 channel 的观察者（支持退订）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          Go 里实现观察者有两种主流风格：<strong>回调切片</strong>（同步、简单）与<strong>每观察者一个 channel</strong>（异步、可扇出）。
          下面给出 channel 版：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Notify</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RLock</code> 保护订阅表并做非阻塞发送（缓冲区满就丢弃本轮，避免慢消费者拖住主题）；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Unsubscribe</code> 用写锁删除并关闭 channel。注意：<strong>不要在持锁时执行用户回调</strong>，否则回调里再订阅/退订就会死锁。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goObserverCode" title="observer.go（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（map 遍历顺序不保证，但本示例逐个读取固定通道，输出稳定）：</p>
        <div class="mb-4">
          <Code language="bash" :code="goObserverOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么非阻塞发送</strong>：如果某个观察者处理很慢、channel 缓冲满了，阻塞式发送会让整个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Notify</code> 卡住。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select + default</code> 丢弃本轮通知，符合「价格变化是高频、最新值更重要」的语义。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>关闭 channel 的时机</strong>：本示例 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Notify</code> 全程持有读锁、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Unsubscribe</code> 获取写锁后才 close，因此不会出现「向已关闭 channel 发送」的 panic。生产代码若把发送挪出锁外，需要额外用原子标志/关闭信号协调。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>通知顺序</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map</code> 遍历顺序是随机的；若业务依赖通知顺序，改用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[]*Subscriber</code> 切片并加序号。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨服务怎么办</strong>：进程内观察者没有持久化、没有重试、重启即丢；真正需要可靠跨服务通知时，应换用 Kafka / NATS / Redis Streams 这类消息中间件（发布订阅模式）。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context.Context</code> 的取消广播本身就是观察者模式：
          多个 goroutine 通过 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ctx.Done()</code> 等待同一个只读 channel，
          <code class="bg-teal-100 px-1 rounded text-xs font-mono">cancel()</code> 一调用，所有监听者同时收到关闭信号（这正是「一个主题状态变化 → 所有观察者被唤醒」）。
          区别在于 channel 的广播是「消费一次就没了」，需要多个观察者各收到一次时，要用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">close(ch)</code> 而非发送值，
          或者像上面那样给每个观察者单独发给一个 channel。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2 mt-6">🎮 Godot + C#：一等公民的 [Signal]</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">signal</code> 就是观察者模式的引擎级实现：
          声明方（信号发射者）持有订阅者列表，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code> 时逐个调用已连接的回调。
          C# 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 特性声明强类型事件，订阅方在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 连接、
          在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 断开，否则节点释放后仍被场景树外的对象引用会出错。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotSignalCode" title="Player.cs & HealthBar.cs（Godot 4 .NET）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 信号的两个高频坑</strong><br/>
            1. <strong>忘记断开连接</strong>：UI 节点在切场景被 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code> 后，若玩家节点仍持有它的回调，触发信号时会报错或执行到已失效对象。订阅时记下 <code class="bg-amber-100 px-1 rounded text-xs font-mono">+=</code>，销毁时配对 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-=</code>（或使用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Connect(..., CONNECT_ONE_SHOT)</code> 处理一次性事件）。<br/>
            2. <strong>每帧高频发射</strong>：把位置移动、动画进度每帧 <code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal</code> 给十几个 UI 节点，开销会超过直接读取。低频状态（生命值、金币、阶段切换）适合信号，高频连续量适合轮询或合并节流。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          把游戏里的信号想成<strong>教室里的铃</strong>：打铃的是学校（Subject），听到铃声后，学生收拾书包（UI 血条）、老师关灯（音效）、班长记考勤（成就系统）各做各的；
          学校并不关心谁听到、做了什么。如果某个同学退学了（节点销毁），自然不该再收到铃响——所以退订必须及时。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查清单
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把观察者写成具体类型判断</strong>：主题里写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (o instanceof ChartView) ... else if (o instanceof Alert) ...</code>，等于没解耦，新增观察者照样要改主题。主题只应调用接口方法，不关心实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>遍历时直接修改列表</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">forEach</code> 里某观察者调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">detach</code> 导致跳过下一个；或者 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">attach</code> 导致新观察者立刻被本轮通知。遍历前拷贝快照（或用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code> 快照）。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忘记退订</strong>：组件销毁 / 请求结束 / 节点释放时没有 `detach` 或调用退订函数，主题继续持有回调，造成内存泄漏与幽灵更新。Vue 里成对写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onMounted/onUnmounted</code>，DOM 监听用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AbortController</code>，Godot 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>重复订阅</strong>：同一观察者 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">attach</code> 两次，状态一变触发两次更新，图表重绘两遍、日志写两条。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">includes</code> 去重。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>一个观察者抛错拖垮全部</strong>：通知循环没有异常隔离，第一个观察者抛异常，后面所有观察者都收不到。至少 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">try/catch</code> 并上报。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>在主题里做观察者的业务</strong>：主题为了「方便」直接修改观察者状态或调用其非接口方法，导致观察者与主题双向强依赖，测试时需要构造一大串。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>依赖通知顺序</strong>：同一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">notify()</code> 里，观察者 B 假设 A 已经先执行完。同步模式下顺序取决于注册顺序，异步模式下更是不可控——有先后依赖就该显式编排。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>Go 里持锁执行回调</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RLock</code> 里直接调用用户回调，回调中又调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Unsubscribe</code> 请求写锁 → 死锁。锁内只拷贝订阅者列表/发 channel，锁外或非阻塞地执行业务。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把观察者当可靠消息队列</strong>：进程内观察者是「尽力而为」，没有持久化、没有重试、重启即丢。订单支付后的扣库存、发券这类必须最终一致的场景，应使用消息队列 / 事务消息。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：隐蔽问题——值没变也通知</strong><br/>
          如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">setState(10)</code> 在当前值就是 10 时仍触发 <code class="bg-amber-100 px-1 rounded text-xs font-mono">notify()</code>，
          在表单联动、图表重绘场景会造成大量无意义更新，甚至触发循环（观察者又写回同一个值）。<br/>
          做法：主题内做 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (next === this.state) return</code>；对对象状态用浅比较 / 版本号判断；
          观察者写回主题时格外小心形成「A 改 B，B 又改 A」的<b>通知风暴</b>（必要时加 reentrancy 保护或合并到微任务）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试观察者问题有个笨但好用的办法：在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">attach</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">detach</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">notify</code> 里打一条带订阅者名字的日志，
          或者开发环境给主题挂一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">debugObservers()</code> 返回当前名单。
          遇到「为什么回调触发两次」时，先看名单有没有重复；遇到「为什么退订后还在触发」，先看退订的引用是不是同一个函数（匿名函数每次创建都是新引用，无法被移除）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把观察者接口保持<strong>最小</strong>（一个 update 方法足矣），
          主题只做「维护名单 + 状态变更 + 通知」三件事；订阅 API 返回退订函数；遍历用快照；回调异常隔离并上报；
          生命周期上坚持「谁订阅，谁退订」（组件 / 请求 / 场景节点在销毁路径上必须清理）。
          满足这五条，观察者模式基本不会出大问题。</p>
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
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话定义</strong>：主题（Subject）持有观察者（Observer）列表，状态变化时逐个调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">update()</code>，实现一对多、松耦合的通知。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个角色</strong>：Subject / ConcreteSubject / Observer / ConcreteObserver；现代写法常把 Observer 简化成回调函数，但「主题掌握名单」这一核心不能变。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>推 vs 拉</strong>：推模型把数据直接塞进 update，简单但可能浪费；拉模型只通知「变了」，观察者按需读取，适合状态庞大的场景。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>健壮性四件套</strong>：订阅幂等（Set 去重）、遍历快照（防迭代中修改）、异常隔离（try/catch）、退订函数（subscribe 返回 cleanup）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>防泄漏</strong>：组件 / 请求 / 节点销毁时显式退订；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AbortController</code> 批量取消，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeakMap</code> 存辅助句柄，Godot 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code> 配对。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨端对应</strong>：前端 DOM 事件 / Vue 响应式 / mitt，Go channel 扇出 / context 取消，Godot <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 与 C# <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code>，本质都是「主题名单 + 通知」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与发布订阅的分界</strong>：观察者是主题<strong>直接</strong>持有并调用观察者；一旦引入 Broker / topic，发布者与订阅者互不认识，就是下一篇的发布订阅模式。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节我们进入<Link :route="'PublishSubscribe'" text="发布订阅模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />：
          在观察者的基础上再加一层事件中心（Broker / EventBus），让发布者和订阅者彻底互不相识，顺便把「主题路由」也做成可交互动画来观察。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          把今天的全部内容收回前端：DOM 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener</code> 是观察者，Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref + watchEffect</code> 是自动化观察者，
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">AbortController</code> 是退订总闸。理解它们共同的「订阅 → 通知 → 退订」三段式，你就能在自己的组件和工具库里写出更可靠的事件机制。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'AbstractFactory'" text="← 上一节：抽象工厂模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
        <Link :route="'PublishSubscribe'" text="下一节：发布订阅模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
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
  { id: "sec-4", name: "动画一：逐个通知" },
  { id: "sec-5", name: "动画二：订阅与退订" },
  { id: "sec-6", name: "实现一：经典观察者" },
  { id: "sec-7", name: "实现二：推/拉与安全" },
  { id: "sec-8", name: "实现三：退订与防泄漏" },
  { id: "sec-9", name: "后端与游戏实战" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

// ---------------- 代码常量 ----------------
const problemCode = `// ❌ 反面教材：主题知道所有消费者，新增一个就要改主题
class PriceSubject {
  setPrice(price: number) {
    this.price = price
    this.chart.redraw(price)      // 写死：图表
    this.alert.check(price)       // 写死：告警
    this.audit.log(price)         // 写死：日志
    // 以后加「推送 App 通知」？回来改这里……
  }
}

// ✅ 观察者思路：主题只维护一份名单，变化时统一通知
class Subject {
  private observers: ((price: number) => void)[] = []
  subscribe(fn: (price: number) => void) {
    this.observers.push(fn)
    return () => {
      this.observers = this.observers.filter((x) => x !== fn)
    }
  }
  notifyPrice(price: number) {
    for (const fn of [...this.observers]) fn(price)
  }
}`

const conceptDiagram = `                  ┌─────────────────────────┐
                  │   Subject（主题）        │
                  │  state = 100            │
                  │  observers: [O1, O2, O3]│
                  └───────────┬─────────────┘
               setState(100)  │  notify() 逐个调用 update
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
  │ Observer A    │   │ Observer B    │   │ Observer C    │
  │ 重绘图表       │   │ 价格超限告警   │   │ 写入审计日志   │
  └───────────────┘   └───────────────┘   └───────────────┘

  关键：Subject 只认识 Observer 接口，不认识具体实现
        Observer 之间互不知晓，也不依赖通知顺序`

const structureDiagram = `┌────────────────────────┐        ┌────────────────────────┐
│     «interface»        │        │     «interface»        │
│        Subject         │        │       Observer         │
├────────────────────────┤        ├────────────────────────┤
│ + attach(o: Observer)  │───────▶│ + update(value)        │
│ + detach(o: Observer)  │  持有   │                        │
│ + notify()             │  名单   │                        │
└───────────△────────────┘        └───────────△────────────┘
            │                                 │
┌───────────┴────────────┐        ┌───────────┴────────────┐
│   ConcreteSubject      │        │   ConcreteObserver     │
├────────────────────────┤        ├────────────────────────┤
│ - state                │ notify │ - name                 │
│ - observers: Observer[]│───────▶│ + update(value)        │
│ + getState()           │        │   自己的响应逻辑         │
│ + setState(v)          │        └────────────────────────┘
└────────────────────────┘`

const observerBasicCode = `// 观察者接口：只约定一个更新入口
interface Observer {
  update(price: number): void
}

// 主题接口：订阅管理 + 通知
interface Subject {
  attach(observer: Observer): void
  detach(observer: Observer): void
  notify(): void
}

// 具体主题：维护价格状态与观察者列表
class PriceSubject implements Subject {
  private observers: Observer[] = []
  private price = 0

  attach(observer: Observer): void {
    // 幂等：同一观察者不重复注册
    if (!this.observers.includes(observer)) {
      this.observers.push(observer)
    }
  }

  detach(observer: Observer): void {
    const index = this.observers.indexOf(observer)
    if (index !== -1) {
      this.observers.splice(index, 1)
    }
  }

  notify(): void {
    // 遍历快照，防止 update 内退订/订阅破坏本轮迭代
    for (const observer of [...this.observers]) {
      observer.update(this.price)
    }
  }

  setPrice(price: number): void {
    if (price === this.price) return // 值没变就不打扰观察者
    this.price = price
    this.notify()
  }

  getPrice(): number {
    return this.price
  }
}

// 具体观察者 A：写日志
class PriceLogger implements Observer {
  constructor(private name: string) {}
  update(price: number): void {
    console.log('[' + this.name + '] 记录价格: ' + price)
  }
}

// 具体观察者 B：超价告警
class PriceAlert implements Observer {
  constructor(private threshold: number) {}
  update(price: number): void {
    if (price > this.threshold) {
      console.log('[告警] 价格 ' + price + ' 超过阈值 ' + this.threshold)
    } else {
      console.log('[告警] 价格 ' + price + ' 正常')
    }
  }
}

const subject = new PriceSubject()
const logger = new PriceLogger('日志')
const alert = new PriceAlert(100)

subject.attach(logger)
subject.attach(alert)

subject.setPrice(88)
// 输出:
// [日志] 记录价格: 88
// [告警] 价格 88 正常

subject.setPrice(120)
// 输出:
// [日志] 记录价格: 120
// [告警] 价格 120 超过阈值 100

subject.detach(alert)
subject.setPrice(150)
// 输出:
// [日志] 记录价格: 150（告警已退订，不再收到）`

const observerBasicOutput = `[日志] 记录价格: 88
[告警] 价格 88 正常
[日志] 记录价格: 120
[告警] 价格 120 超过阈值 100
[日志] 记录价格: 150`

const pushPullCode = `// ---------- 推模型：主题把数据直接推送过去 ----------
interface PushObserver {
  update(payload: { price: number; prev: number }): void
}

class PushSubject {
  private observers: PushObserver[] = []
  private price = 0

  subscribe(observer: PushObserver): () => void {
    this.observers.push(observer)
    return () => {
      this.observers = this.observers.filter((o) => o !== observer)
    }
  }

  setPrice(price: number): void {
    const prev = this.price
    if (price === prev) return
    this.price = price
    // 快照遍历 + 异常隔离
    for (const o of [...this.observers]) {
      try {
        o.update({ price, prev })
      } catch (err) {
        console.error('[Push] observer failed:', err)
      }
    }
  }
}

// ---------- 拉模型：主题只通知「变了」，观察者自己来取 ----------
interface PullSubject {
  getPrice(): number
  getSymbol(): string
  getUpdatedAt(): number
}

interface PullObserver {
  update(subject: PullSubject): void
}

class PullSubjectImpl implements PullSubject {
  private observers: PullObserver[] = []
  private price = 0
  private symbol = 'GOLD'
  private updatedAt = 0

  subscribe(observer: PullObserver): () => void {
    this.observers.push(observer)
    return () => {
      this.observers = this.observers.filter((o) => o !== observer)
    }
  }

  getPrice(): number { return this.price }
  getSymbol(): string { return this.symbol }
  getUpdatedAt(): number { return this.updatedAt }

  setPrice(price: number): void {
    if (price === this.price) return
    this.price = price
    this.updatedAt = Date.now()
    for (const o of [...this.observers]) o.update(this)
  }
}

// 拉模型观察者：只关心 price，不需要整包数据
class PullChart implements PullObserver {
  update(subject: PullSubject): void {
    console.log('[Chart] 重绘 ' + subject.getSymbol() + ' = ' + subject.getPrice())
  }
}

class PullAudit implements PullObserver {
  update(subject: PullSubject): void {
    console.log('[Audit] 新价格 ' + subject.getPrice() + ' @ ' + subject.getUpdatedAt())
  }
}

// 推送演示
const push = new PushSubject()
push.subscribe({
  update: (p) => console.log('[Push] 变化: ' + p.prev + ' → ' + p.price),
})
push.setPrice(100)
push.setPrice(101)

// 拉取演示
const pull = new PullSubjectImpl()
pull.subscribe(new PullChart())
pull.subscribe(new PullAudit())
pull.setPrice(200)`

const pushPullOutput = `[Push] 变化: 0 → 100
[Push] 变化: 100 → 101
[Chart] 重绘 GOLD = 200
[Audit] 新价格 200 @ 1700000000000`

const robustNotifyCode = `type Listener<T> = (value: T) => void

class RobustSubject<T> {
  private listeners = new Set<Listener<T>>()
  private value: T

  constructor(initial: T) {
    this.value = initial
  }

  // 返回退订函数：调用方不需要记住原始引用
  subscribe(listener: Listener<T>): () => void {
    this.listeners.add(listener)
    let active = true
    return () => {
      if (!active) return
      active = false
      this.listeners.delete(listener)
    }
  }

  getValue(): T {
    return this.value
  }

  setValue(next: T): void {
    if (Object.is(next, this.value)) return
    this.value = next
    this.notify(next)
  }

  notify(payload: T): void {
    // 1) 快照：本轮通知只看开始时名单
    const snapshot = [...this.listeners]
    for (const listener of snapshot) {
      // 2) 异常隔离：一个观察者失败不影响其他观察者
      try {
        listener(payload)
      } catch (err) {
        console.error('[Subject] listener error:', err)
      }
    }
  }
}

const subject = new RobustSubject<number>(0)

// 观察者 A：第一次收到通知后主动退订自己（一次性监听）
const offA = subject.subscribe((v) => {
  console.log('[A] 收到 ' + v + '，然后退订')
  offA()
})

// 观察者 B：故意抛错，测试异常隔离
subject.subscribe((v) => {
  console.log('[B] 开始处理 ' + v)
  throw new Error('B 炸了')
})

// 观察者 C：正常接收
subject.subscribe((v) => console.log('[C] 收到 ' + v))

subject.setValue(1)
// 通知期间 A 退订了自己，但本轮快照里还有它；B 抛错被捕获；C 仍照常收到
subject.setValue(2)
// 第二轮：A 已不在名单，B 仍抛错但被隔离，C 收到 2`

const robustNotifyOutput = `[A] 收到 1，然后退订
[B] 开始处理 1
[Subject] listener error: Error: B 炸了
[C] 收到 1
[B] 开始处理 2
[Subject] listener error: Error: B 炸了
[C] 收到 2`

const abortControllerCode = `class AbortableSubject<T> {
  private listeners = new Set<(value: T) => void>()

  subscribe(listener: (value: T) => void, signal?: AbortSignal): () => void {
    // 已经取消的 signal：直接返回一个空退订函数，不真正注册
    if (signal?.aborted) {
      return () => {}
    }

    this.listeners.add(listener)

    const off = () => {
      this.listeners.delete(listener)
      signal?.removeEventListener('abort', off)
    }

    if (signal) {
      // 只触发一次：abort 时自动移除监听
      signal.addEventListener('abort', off, { once: true })
    }

    return off
  }

  notify(value: T): void {
    for (const listener of [...this.listeners]) {
      try {
        listener(value)
      } catch (err) {
        console.error('[Subject] listener error:', err)
      }
    }
  }

  size(): number {
    return this.listeners.size
  }
}

const priceSubject = new AbortableSubject<number>()
const controller = new AbortController()

// 组件 A 用 controller.signal 订阅
priceSubject.subscribe((v) => console.log('[组件A] 价格 ' + v), controller.signal)
// 组件 B 不绑定 signal，手动保存退订函数
const offB = priceSubject.subscribe((v) => console.log('[组件B] 价格 ' + v))
// DOM 监听也可以共用同一个 signal
const button = { addEventListener: (_: string, fn: () => void) => fn() }
button.addEventListener('click', () => console.log('[DOM] 点击'), controller.signal)

priceSubject.notify(99)
console.log('订阅数: ' + priceSubject.size())

// 组件卸载：一次 abort，A 的订阅和 DOM 监听全部清理
controller.abort()
console.log('abort 后订阅数: ' + priceSubject.size())

priceSubject.notify(100) // 只剩 B 收到
offB() // B 也手动退订
priceSubject.notify(101) // 无人收到`

const abortControllerOutput = `[组件A] 价格 99
[组件B] 价格 99
订阅数: 2
abort 后订阅数: 1
[组件B] 价格 100`

const weakMapCode = `// 场景：给动态生成的 DOM 卡片绑定价格观察者
interface CardElement {
  id: string
  textContent: string
}

class PriceStore {
  private listeners = new Set<(price: number) => void>()

  subscribe(fn: (price: number) => void): () => void {
    this.listeners.add(fn)
    return () => this.listeners.delete(fn)
  }

  publish(price: number): void {
    for (const fn of [...this.listeners]) fn(price)
  }

  listenerCount(): number {
    return this.listeners.size
  }
}

const store = new PriceStore()

// 用 WeakMap 记录「DOM 节点 → 退订函数」的辅助关系
// 键是弱引用：节点无其他引用时可被回收，不会反过来强引用节点
const subscriptions = new WeakMap<CardElement, () => void>()

function bindCard(card: CardElement): void {
  // 先清理旧绑定，避免重复订阅
  const previous = subscriptions.get(card)
  if (previous) previous()

  const off = store.subscribe((price) => {
    card.textContent = '当前价格: ' + price
  })
  subscriptions.set(card, off)
}

function unbindCard(card: CardElement): void {
  const off = subscriptions.get(card)
  if (off) {
    off()
    subscriptions.delete(card)
  }
}

const card1: CardElement = { id: 'card-1', textContent: '' }
const card2: CardElement = { id: 'card-2', textContent: '' }

bindCard(card1)
bindCard(card2)
store.publish(66)
console.log(card1.id + ' -> ' + card1.textContent)
console.log(card2.id + ' -> ' + card2.textContent)
console.log('订阅数: ' + store.listenerCount())

// 卡片被移除时显式解绑
unbindCard(card2)
store.publish(77)
console.log(card1.id + ' -> ' + card1.textContent)
console.log(card2.id + ' -> ' + card2.textContent + '（不再更新）')
console.log('订阅数: ' + store.listenerCount())`

const vueObserverCode = `import {
  ref,
  watch,
  watchEffect,
  onCleanup,
  onUnmounted,
  effectScope,
} from 'vue'

// 1) watch：显式监听一个响应式源，返回 stop 函数
const count = ref(0)
const stopWatch = watch(count, (next, prev) => {
  console.log('[watch] ' + prev + ' → ' + next)
})

count.value++ // 触发 watch（默认异步刷新到微任务）
stopWatch()   // 退订
count.value++ // 不再触发

// 2) watchEffect：自动收集依赖，onCleanup 做每轮清理 / 停止前清理
const query = ref('vue')
const stopEffect = watchEffect((onCleanup) => {
  const controller = new AbortController()
  console.log('[watchEffect] 搜索: ' + query.value)

  onCleanup(() => {
    controller.abort() // 下一轮执行前取消上一轮请求
  })
})
query.value = 'observer'
stopEffect()

// 3) effectScope：把一组 effect 打包，scope.stop() 一次性退订
const scope = effectScope()
scope.run(() => {
  watch(count, (v) => console.log('[scope watch] count = ' + v))
  watchEffect(() => console.log('[scope effect] count = ' + count.value))
})
count.value = 10
scope.stop()
count.value = 11 // scope 内所有 effect 都已停止

// 4) 组件里订阅自己写的 Subject：onMounted 订阅 / onUnmounted 退订
class ExternalSubject {
  private listeners = new Set<(v: string) => void>()
  subscribe(fn: (v: string) => void) {
    this.listeners.add(fn)
    return () => this.listeners.delete(fn)
  }
  publish(v: string) {
    for (const fn of [...this.listeners]) fn(v)
  }
}
const external = new ExternalSubject()

// 在 <script setup> 或 composable 中：
let off: (() => void) | null = null
// onMounted(() => { off = external.subscribe((v) => console.log(v)) })
// onUnmounted(() => { off?.(); off = null })
console.log('示例完成，实际项目请把最后两行放进 onMounted / onUnmounted')`

const goObserverCode = `package main

import (
	"fmt"
	"sync"
	"time"
)

type Subscriber struct {
	ID int
	Ch chan string
}

type Subject struct {
	mu   sync.RWMutex
	next int
	subs map[int]*Subscriber
}

func NewSubject() *Subject {
	return &Subject{subs: make(map[int]*Subscriber)}
}

// Subscribe 注册一个观察者，返回订阅者和退订函数
func (s *Subject) Subscribe(buffer int) (*Subscriber, func()) {
	s.mu.Lock()
	defer s.mu.Unlock()

	id := s.next
	s.next++
	sub := &Subscriber{ID: id, Ch: make(chan string, buffer)}
	s.subs[id] = sub

	cancel := func() {
		s.mu.Lock()
		defer s.mu.Unlock()
		if existing, ok := s.subs[id]; ok {
			close(existing.Ch)
			delete(s.subs, id)
		}
	}
	return sub, cancel
}

// Notify 向所有观察者非阻塞发送；慢消费者本轮直接丢弃
func (s *Subject) Notify(msg string) int {
	s.mu.RLock()
	defer s.mu.RUnlock()

	sent := 0
	for _, sub := range s.subs {
		select {
		case sub.Ch <- msg:
			sent++
		default:
			// 缓冲区满：丢弃本轮消息，不阻塞主题
		}
	}
	return sent
}

func main() {
	subject := NewSubject()

	sub1, _ := subject.Subscribe(4)
	sub2, cancel2 := subject.Subscribe(4)

	fmt.Println("收到通知数:", subject.Notify("price=100.5"))

	// 这里按固定顺序读取结果，方便观察输出（实际服务中每个观察者各自起 goroutine 消费）
	fmt.Println("Sub1:", <-sub1.Ch)
	fmt.Println("Sub2:", <-sub2.Ch)

	// 退订 Sub2：关闭它的通道，之后通知不再发送给它
	cancel2()

	fmt.Println("收到通知数:", subject.Notify("price=101.0"))
	fmt.Println("Sub1:", <-sub1.Ch)

	select {
	case msg, ok := <-sub2.Ch:
		if !ok {
			fmt.Println("Sub2: channel 已关闭（已退订）")
		} else {
			fmt.Println("Sub2:", msg)
		}
	case <-time.After(50 * time.Millisecond):
		fmt.Println("Sub2: 未收到（已退订）")
	}
}`

const goObserverOutput = `收到通知数: 2
Sub1: price=100.5
Sub2: price=100.5
收到通知数: 1
Sub1: price=101.0
Sub2: channel 已关闭（已退订）`

const godotSignalCode = `// ---------- 主题（信号的发射者）----------
using Godot;

public partial class Player : Node2D
{
    // 声明强类型信号：参数 (当前生命值, 最大生命值)
    [Signal]
    public delegate void HealthChangedEventHandler(int current, int max);

    private int _health = 100;

    public void TakeDamage(int amount)
    {
        int next = Mathf.Max(0, _health - amount);
        if (next == _health) return;

        _health = next;
        // 通知所有已连接的观察者
        EmitSignal(SignalName.HealthChanged, _health, 100);
    }
}

// ---------- 观察者 A：血条 UI ----------
using Godot;

public partial class HealthBar : Label
{
    private Player _player;

    public override void _Ready()
    {
        _player = GetNode<Player>("/root/Main/Player");
        _player.HealthChanged += OnHealthChanged; // 订阅
        OnHealthChanged(100, 100);                // 初始化显示
    }

    public override void _ExitTree()
    {
        // 节点离开场景树时退订，防止悬空回调
        if (IsInstanceValid(_player))
        {
            _player.HealthChanged -= OnHealthChanged;
        }
    }

    private void OnHealthChanged(int current, int max)
    {
        Text = current + "/" + max;
    }
}

// ---------- 观察者 B：低血量音效 ----------
using Godot;

public partial class LowHealthSfx : AudioStreamPlayer
{
    private Player _player;

    public override void _Ready()
    {
        _player = GetNode<Player>("/root/Main/Player");
        _player.HealthChanged += OnHealthChanged;
    }

    public override void _ExitTree()
    {
        if (IsInstanceValid(_player))
        {
            _player.HealthChanged -= OnHealthChanged;
        }
    }

    private void OnHealthChanged(int current, int max)
    {
        if (current > 0 && current <= max * 0.3f)
        {
            Play();
        }
    }
}`

const summaryCard = `╔══════════════════════════════════════════════════════╗
║              观察者模式 Observer 速查                  ║
╠══════════════════════════════════════════════════════╣
║ 一句话：Subject 持有 Observer 列表，状态变化逐个 update  ║
║                                                      ║
║ 角色：Subject / ConcreteSubject / Observer / Concrete ║
║ 流程：attach → setState → notify → update × N → detach ║
║                                                      ║
║ 推 vs 拉：                                             ║
║   推 = update(payload)  数据随通知到                   ║
║   拉 = update(subject)  观察者按需 getter              ║
║                                                      ║
║ 健壮性：幂等订阅(Set) + 遍历快照 + 异常隔离 + 退订函数    ║
║ 防泄漏：AbortController / WeakMap 辅助 / onUnmounted   ║
║        Godot += 与 -= 配对                            ║
║ Go 对应：[]func(Event) 或 chan Event + RWMutex 退订     ║
║ 易错点：遍历中改名单、忘退订、重复订阅、回调抛错、持锁回调  ║
╚══════════════════════════════════════════════════════╝`

// ---------------- 观察者数据 ----------------
interface ObsInfo {
  name: string
  role: string
  icon: string
}

const obsList: ObsInfo[] = [
  { name: '图表组件', role: 'ChartView', icon: '📊' },
  { name: '价格告警', role: 'PriceAlert', icon: '🔔' },
  { name: '审计日志', role: 'AuditLog', icon: '📝' },
]

// ---------------- 动画一：一对一逐个通知 ----------------
const subjectValue = ref(0)
const started = ref(false)
const done = ref(false)
const playing = ref(false)
const activeIdx = ref(-1)
const notifiedCount = ref(0)
const lastVals = ref<number[]>([-1, -1, -1])
let obsTimer: number | null = null

const activeSubs = computed<number[]>(() => [0, 1, 2])

const phaseLabel = computed(() => {
  if (playing.value) return '▶ 通知中'
  if (done.value) return '✓ 通知完成'
  if (started.value) return '⏸ 已暂停'
  return '○ 等待状态变更'
})

const stopObsPlay = () => {
  if (obsTimer !== null) {
    window.clearInterval(obsTimer)
    obsTimer = null
  }
  playing.value = false
}

const advanceObserver = () => {
  const queue = activeSubs.value
  if (notifiedCount.value >= queue.length) {
    done.value = true
    activeIdx.value = -1
    stopObsPlay()
    return
  }
  const idx = queue[notifiedCount.value]
  activeIdx.value = idx
  lastVals.value[idx] = subjectValue.value
  notifiedCount.value++
  if (notifiedCount.value >= queue.length) {
    done.value = true
    stopObsPlay()
  }
}

const beginObsRun = (auto: boolean) => {
  stopObsPlay()
  subjectValue.value++
  started.value = true
  done.value = false
  notifiedCount.value = 0
  activeIdx.value = -1
  lastVals.value = [-1, -1, -1]
  if (auto) {
    playing.value = true
    obsTimer = window.setInterval(() => advanceObserver(), 850)
  } else {
    advanceObserver()
  }
}

const fireObserver = () => beginObsRun(true)

const playObserver = () => {
  if (playing.value) return
  if (!started.value || done.value) {
    beginObsRun(true)
    return
  }
  playing.value = true
  obsTimer = window.setInterval(() => advanceObserver(), 850)
}

const nextObserver = () => {
  stopObsPlay()
  if (!started.value || done.value) {
    beginObsRun(false)
    return
  }
  advanceObserver()
}

const resetObserver = () => {
  stopObsPlay()
  started.value = false
  done.value = false
  subjectValue.value = 0
  activeIdx.value = -1
  notifiedCount.value = 0
  lastVals.value = [-1, -1, -1]
}

// ---------------- 动画二：订阅 / 退订 ----------------
const subs2 = ref<boolean[]>([true, true, true])
const subjectValue2 = ref(0)
const started2 = ref(false)
const done2 = ref(false)
const playing2 = ref(false)
const activeIdx2 = ref(-1)
const notifiedCount2 = ref(0)
const lastVals2 = ref<number[]>([-1, -1, -1])
let subTimer: number | null = null

const activeSubs2 = computed<number[]>(() =>
  [0, 1, 2].filter((i) => subs2.value[i]),
)

const phaseLabel2 = computed(() => {
  if (playing2.value) return '▶ 通知中'
  if (done2.value) return '✓ 本轮结束'
  if (started2.value) return '⏸ 已暂停'
  return '○ 等待状态变更'
})

const subLogs2 = computed<string[]>(() => {
  return [0, 1, 2].map((i) => {
    const role = obsList[i].role
    if (!subs2.value[i]) {
      return '[' + (i + 1) + '] ' + role + '：不在 observers 列表中，跳过'
    }
    if (lastVals2.value[i] >= 0) {
      return '[' + (i + 1) + '] ' + role + '.update(' + lastVals2.value[i] + ') ✓'
    }
    return '[' + (i + 1) + '] ' + role + '：等待 notify()…'
  })
})

const stopSubPlay = () => {
  if (subTimer !== null) {
    window.clearInterval(subTimer)
    subTimer = null
  }
  playing2.value = false
}

const advanceSub = () => {
  const queue = activeSubs2.value
  if (notifiedCount2.value >= queue.length) {
    done2.value = true
    activeIdx2.value = -1
    stopSubPlay()
    return
  }
  const idx = queue[notifiedCount2.value]
  activeIdx2.value = idx
  lastVals2.value[idx] = subjectValue2.value
  notifiedCount2.value++
  if (notifiedCount2.value >= queue.length) {
    done2.value = true
    stopSubPlay()
  }
}

const beginSubRun = (auto: boolean) => {
  stopSubPlay()
  subjectValue2.value++
  started2.value = true
  done2.value = false
  notifiedCount2.value = 0
  activeIdx2.value = -1
  lastVals2.value = [-1, -1, -1]
  if (auto) {
    playing2.value = true
    subTimer = window.setInterval(() => advanceSub(), 850)
  } else {
    advanceSub()
  }
}

const fireObserver2 = () => beginSubRun(true)

const playObserver2 = () => {
  if (playing2.value) return
  if (!started2.value || done2.value) {
    beginSubRun(true)
    return
  }
  playing2.value = true
  subTimer = window.setInterval(() => advanceSub(), 850)
}

const nextObserver2 = () => {
  stopSubPlay()
  if (!started2.value || done2.value) {
    beginSubRun(false)
    return
  }
  advanceSub()
}

const resetObserver2 = () => {
  stopSubPlay()
  started2.value = false
  done2.value = false
  subjectValue2.value = 0
  activeIdx2.value = -1
  notifiedCount2.value = 0
  lastVals2.value = [-1, -1, -1]
}

const toggleSub = (i: number) => {
  const next = [...subs2.value]
  next[i] = !next[i]
  subs2.value = next
  resetObserver2()
}

const toggleObserver2 = () => {
  toggleSub(1)
}

onUnmounted(() => {
  stopObsPlay()
  stopSubPlay()
})
</script>

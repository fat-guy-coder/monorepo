<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">观察者与事件总线（Observer / EventBus / Signal）</h1>
          <p class="text-sm text-slate-500 mt-1">让「变化」自动通知关心它的人：Godot Signal、C# event、EventBus 与自定义事件中心</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 解耦与通信 · 1/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要观察者 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要观察者：直接引用的耦合之痛
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里最常见的通信是<strong>直接引用</strong>：玩家扣血时，玩家脚本自己找到 HUD 节点改血条；击杀敌人时，战斗脚本再找音效节点、计分板。
          每多一个「关心这个变化的人」，发送方就多知道一个类、多拿一个节点。这就是<strong>紧耦合</strong>。
        </p>

        <div class="mb-4">
          <Code language="text" :code="directCouplingDiagram" title="🧭 直接引用：发送方认识所有人" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>改一处牵连一片</strong>：HUD 换路径/改名，玩家脚本就坏；新增「低血量泛红」还得再改玩家脚本。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>测试困难</strong>：单测玩家扣血逻辑，必须先造 HUD、音效节点，否则空引用崩溃。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生命周期易错</strong>：玩家缓存了 HUD 引用，HUD 先被销毁后再访问就是「对象已释放」。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>观察者模式（Observer）</strong>把关系反过来：发送方（Subject）只维护一份订阅者列表，状态变化时依次通知；
          订阅者自己决定「我关心谁」。发送方不知道订阅者是谁、有几个、何时来去。
        </p>

        <div class="mb-4">
          <Code language="text" :code="observerConceptDiagram" title="🧭 观察者模式：订阅 + 通知" :hiddenToolbar="true" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            观察者模式就像<strong>微信公众号</strong>：公众号（Subject）不关心谁订阅，只负责发文；读者（Observer）关注时登记，发文时自动收到推送，不想看就取消关注。
            新增读者不必修改公众号的代码。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            就像前端的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">element.addEventListener('click', fn)</code>、
            Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">emit</code> 或 mitt 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">on / off / emit</code>。
            你注册监听，状态变化时通知你，触发方不需要持有点击处理器引用。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 里类似 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Cond</code> 的广播唤醒、回调函数列表，或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 把处理者解耦。
            差别是 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">channel</code> 通常是一对一/一对多队列，观察者更强调「同步通知多个订阅者」；
            多协程访问订阅者列表时需用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Mutex</code> 保护，游戏单线程主循环虽无并发问题，但退订与重入仍要小心。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>观察者不是「所有调用都走事件」。一对一、必须立刻拿返回值的逻辑（如「拿道具并判断背包满没满」）用直接调用更清晰；
            观察者适合「<strong>一对多通知</strong>」——一个变化，多个互不相关的模块各自响应。</p>
        </aside>
      </section>

      <!-- 2. 观察者 vs 发布-订阅 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          观察者模式 vs 发布-订阅 / 事件总线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者常被混着讲，但有一个关键区别：<strong>观察者订阅的是「对象本身」，发布-订阅订阅的是「中央 broker」</strong>。
          前者是直接引用式订阅（Subscriber 持有 Subject 引用）；后者引入事件总线（EventBus / Broker），双方都认识总线，但互不认识。
        </p>

        <div class="mb-4">
          <Code language="text" :code="observerVsPubsubDiagram" title="🧭 两种解耦程度对比" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">观察者（直接订阅 Subject）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">发布-订阅 / 事件总线（经 Broker）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关系</td><td class="px-4 py-2 border border-slate-200">Subscriber ──► Subject（直接引用）</td><td class="px-4 py-2 border border-slate-200">Publisher ──► Broker ──► Subscriber</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">发送方认识谁</td><td class="px-4 py-2 border border-slate-200">只认识抽象接口 / 委托，不认识具体类</td><td class="px-4 py-2 border border-slate-200">双方都不认识对方，只知道事件类型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">订阅入口</td><td class="px-4 py-2 border border-slate-200">先拿 Subject 节点，再 <code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code></td><td class="px-4 py-2 border border-slate-200">直接向全局 EventBus 订阅，不需知道发送方</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点</td><td class="px-4 py-2 border border-slate-200">显式、可读、范围清晰、易追踪</td><td class="px-4 py-2 border border-slate-200">跨场景、系统间完全解耦、C#/GDScript 共享</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点</td><td class="px-4 py-2 border border-slate-200">发送方销毁后订阅失效；跨场景要找节点</td><td class="px-4 py-2 border border-slate-200">全局隐式依赖、调试难；忘记退订会泄漏</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 对应</td><td class="px-4 py-2 border border-slate-200">节点上的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code></td><td class="px-4 py-2 border border-slate-200">Autoload 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">EventBus</code> Signal；或自定义 EventHub</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察者的骨架就三个要素：<strong>维护列表</strong>（Subject 里的订阅者集合）、<strong>订阅 / 退订</strong>（Subscribe / Unsubscribe）、
          <strong>状态变化后通知</strong>（Notify）。发布-订阅只是把列表搬到独立事件中心，用事件类型而不是 Subject 实例做 key——即第 6 节的自定义事件中心。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：解耦不是越彻底越好</strong><br/>
            如果全项目所有交互都走 EventBus，日志里只看到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">OnEnemyDied</code>，却很难查是哪个系统发的、为什么发。
            经验法则：<strong>局部、确定的一对一关系用直接调用或节点 Signal；跨场景、跨系统的一对多通知才上 EventBus。</strong>
          </p>
        </aside>
      </section>

      <!-- 3. Godot Signal -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Godot Signal 本身就是观察者实现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里写观察者，第一选择永远是<strong>引擎内置 Signal</strong>：节点声明信号 → 其他节点用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code> 订阅 → 状态变化时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code> 通知。
          引擎管理列表、连接和销毁清理，C# 与 GDScript 节点还可以互相监听同一信号。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>委托名必须以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventHandler</code> 结尾</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal] public delegate void HealthChangedEventHandler(int current, int max);</code>；源生成器据此生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalName.HealthChanged</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>发送用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code></strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal(SignalName.HealthChanged, _health, MaxHealth);</code>，参数顺序与委托一致。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>订阅 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code>、退订 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code></strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged += OnHealthChanged;</code>，方法签名需匹配委托。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>脚本类必须 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code></strong>，改完信号要重新 Build，编辑器才会刷新 Inspector 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalName</code>。</span> </li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="signalSyntaxCode" title="Player.cs（信号声明、发送与外部连接）" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">C# event 与 Godot Signal 对比</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 原生 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code> 也是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code>，很容易与 Godot Signal 混淆，但它们是两套机制：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# event</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot Signal</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">声明</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">public event Action&lt;int&gt; Changed;</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal] delegate void ChangedEventHandler(int v);</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Changed?.Invoke(v);</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EmitSignal(SignalName.Changed, v);</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GDScript 可连接</td><td class="px-4 py-2 border border-slate-200">否（C# 世界可见）</td><td class="px-4 py-2 border border-slate-200">是，编辑器 Signals 面板可见可连</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">销毁自动清理</td><td class="px-4 py-2 border border-slate-200">否；长期存活的发布者会持有订阅者导致泄漏</td><td class="px-4 py-2 border border-slate-200">引擎在发送方或接收方释放时自动断开（仍建议显式退订）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">编辑器可视化</td><td class="px-4 py-2 border border-slate-200">无</td><td class="px-4 py-2 border border-slate-200">Inspector 的 Node 面板可直接连线</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">多播语义</td><td class="px-4 py-2 border border-slate-200">委托链，可 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetInvocationList()</code>，可返回值（不推荐）</td><td class="px-4 py-2 border border-slate-200">无返回值，按连接顺序依次调用</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Godot Signal 很像 <strong>DOM 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventTarget</code></strong>：
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">EmitSignal</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">dispatchEvent</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">+=</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">-=</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">removeEventListener</code>。
            区别是 Godot 信号是<strong>强类型委托</strong>，参数在编译期检查；C# <code class="bg-purple-100 px-1 rounded text-xs font-mono">event</code> 更像类型安全的 EventEmitter。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：委托名漏掉 EventHandler 后缀</strong><br/>
            写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">delegate void HealthChanged(int v);</code> 会触发 GD 诊断错误、构建失败；
            参数类型写错或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal</code> 少传参数，运行时报错或静默截断。每次改信号签名第一时间重新 Build。
          </p>
        </aside>
      </section>

      <!-- 4. 完整示例 1：血量变化 HUD 订阅 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          完整示例 1：血量变化，HUD 订阅更新
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          场景结构：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main</code>（Node2D）下挂
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code>（Node2D，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player.cs</code>）和
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HUD/HealthLabel</code>（Label）。
          玩家维护血量并发出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code>；HUD 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 订阅、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 退订。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="healthHudPlayerCode" title="Player.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="healthHudHudCode" title="Hud.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main</code> 中调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage(30)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage(25)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Heal(10)</code>，构建运行后 Output：</p>
        <div class="mb-4">
          <Code language="bash" :code="healthHudOutput" title="📟 Output" />
        </div>

        <ol class="space-y-2 mb-4 text-sm leading-relaxed text-slate-600">
          <li><strong>1.</strong> 子节点先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>：HUD 拿到玩家节点并订阅 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code>，手动刷新初始血量。</li>
          <li><strong>2.</strong> 父节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main._Ready</code> 调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code>：玩家改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_health</code>，立刻 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code>。</li>
          <li><strong>3.</strong> 信号<strong>同步</strong>调用 HUD 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnHealthChanged</code>；HUD 不持有任何业务引用，只响应数字。</li>
          <li><strong>4.</strong> 场景切换/节点释放时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 执行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code>，连接干净移除。</li>
        </ol>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>订阅与退订<strong>成对出现在同一对生命周期方法</strong>里：
            节点级监听用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_ExitTree</code>；
            需要节点每次进出场景树都重新监听时用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_EnterTree</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_ExitTree</code>。
            回调统一用命名方法，退订时才能写出完全相同的委托。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：<code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 只调一次，<code class="bg-amber-100 px-1 rounded text-xs font-mono">_EnterTree</code> 可多次</strong><br/>
            订阅写在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_EnterTree</code> 时，节点移出再加入场景树会再次执行，重复订阅会让一次信号回调两次。
            要么只用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code>，要么订阅前先 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-=</code> 一次（幂等订阅）。
          </p>
        </aside>
      </section>

      <!-- 5. 完整示例 2：EventBus Autoload 得分广播 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          完整示例 2：EventBus Autoload 得分广播
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当「加分」和「显示分数」位于不同场景、不同系统甚至不同语言时，让计分系统去找 HUD 不现实。
          这时引入全局 <strong>Autoload EventBus</strong>：挂在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/root/EventBus</code> 的 Node，声明一组全局事件信号，任何地方都能发布和订阅。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">第一步：创建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">autoload/EventBus.cs</code>：</p>
        <div class="mb-4">
          <Code language="csharp" :code="eventBusCode" title="autoload/EventBus.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          第二步：<strong>Project → Project Settings → Globals → Autoload</strong>，Path 填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://autoload/EventBus.cs</code>，Node Name 填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventBus</code>，Enable。
          第三步：计分系统只「改分数 + 广播」，HUD 只「监听 + 显示」，互不引用：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="scoreSystemCode" title="gameplay/ScoreSystem.cs（发布者）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="scoreHudCode" title="ui/ScoreHud.cs（订阅者）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">击败敌人（或调试代码调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddScore</code>）后：</p>
        <div class="mb-4">
          <Code language="bash" :code="scoreHudOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          GDScript 编写的 UI 也能直接连接同一个信号（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">get_node("/root/EventBus").connect("ScoreChanged", ...)</code>），
          无需任何适配层——这是用 Godot Signal 而不是 C# 原生 event 做 EventBus 的重要收益。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">EventBus Autoload 的利弊</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">利</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">弊</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">耦合</td><td class="px-4 py-2 border border-slate-200">跨场景零引用；双方互不认识</td><td class="px-4 py-2 border border-slate-200">全局隐式依赖：看不出谁在听、谁在发</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调试</td><td class="px-4 py-2 border border-slate-200">所有全局事件集中一处，易查全貌</td><td class="px-4 py-2 border border-slate-200">一次广播触发一串不相关回调，调用栈难追</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生命周期</td><td class="px-4 py-2 border border-slate-200">Autoload 常驻，不随场景切换消失</td><td class="px-4 py-2 border border-slate-200">长期存活；订阅者忘记退订（尤其 C# 事件/lambda）会残留泄漏</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跨语言</td><td class="px-4 py-2 border border-slate-200">C# 与 GDScript 共享同一信号</td><td class="px-4 py-2 border border-slate-200">参数与命名需统一，改签名要同步两端</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可测试性</td><td class="px-4 py-2 border border-slate-200">测试可挂载 Autoload 模拟全局环境</td><td class="px-4 py-2 border border-slate-200">依赖全局节点，单测较难隔离（不如构造注入）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要把 EventBus 当垃圾桶</strong><br/>
            只放<strong>跨系统、全局语义</strong>的事件（得分变化、游戏暂停、关卡完成、增益生效）；节点内部的「按钮被点」「冷却结束」用节点自己的 Signal。
            EventBus 里<strong>不要塞业务逻辑和状态机</strong>——需要全局状态（当前分数、当前关卡）放到专门的状态服务，EventBus 只广播「状态变了」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            EventBus Autoload 很像 Go 里一个<strong>全局发布订阅注册中心</strong>（例如 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Map[Type] -&gt; []func(Event)</code> 的进程内消息总线）。
            优点都是模块间不互相 import 具体实现；缺点都是「全局可变状态 + 隐式调用链」。后端里通常更偏好显式依赖注入，游戏里 EventBus 则是原型阶段的高性价比选择。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>💡 命名规范：</strong>用过去式表示已发生事件（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ScoreChanged</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyDied</code>）；
          需要返回值或「请求」语义（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanOpenDoor</code>）不要用 Signal，改用直接调用或接口。调试时在发布处加统一日志开关，打印事件名与参数，排查链条会容易很多。
        </p>
      </section>

      <!-- 6. 完整示例 3：自定义事件中心 C# 实现 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          完整示例 3：自定义事件中心 C# 实现（类型安全 + 可退订）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot Signal 已经很好用，但如果你想要：<strong>① 不依赖节点树</strong>（纯 C# 逻辑、可单测）、
          <strong>② 用事件类型而不是字符串做 key</strong>、<strong>③ 拿到可 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dispose()</code> 的订阅句柄</strong>，
          可以手写一个轻量事件中心。核心思路与第 2 节相同，只是把订阅者列表按事件类型分桶。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Type</code> 为键</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;Type, List&lt;Delegate&gt;&gt;</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Subscribe&lt;T&gt;</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Publish&lt;T&gt;</code> 靠泛型自动对上号。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>通知前快照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToArray()</code> 复制后再遍历，回调里增删订阅不会让遍历器失效。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>异常隔离</strong>：单个回调抛异常不拖垮其他订阅者；<strong>可释放句柄</strong>：返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDisposable</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dispose()</code> 一行退订且可重复调用。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="eventHubCode" title="EventHub.cs（自定义事件中心核心）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="eventHubDemoCode" title="EventHubDemo.cs（订阅、发布、回调中退订）" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="eventHubOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意两个语义：<strong>快照遍历</strong>保证回调中退订不会抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InvalidOperationException</code>；
          但本轮前面的回调退订了某个订阅者，该订阅者仍可能因快照在本次被调用一次。
          若业务要求「退订后立即不再收到当前事件」，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Subscription</code> 上加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDisposed</code> 并在循环里检查——这正是第 8 节「重入」的起点。
          把订阅返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDisposable</code> 作为标准 API，则把「订阅必须配对退订」从口头约定变成了类型上可传递的资源。
        </p>
      </section>

      <!-- 7. 订阅退订规范与生命周期 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          订阅与退订规范：生命周期配对
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          观察者模式在游戏里最常见的 bug 不是「收不到消息」，而是「<strong>收得太多</strong>」或「<strong>收到已销毁对象的消息</strong>」。
          订阅是一次资源申请，退订是释放。原则一句话：<strong>在哪个生命周期进入就订阅，就在对应的退出点退订</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">订阅位置</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">退订位置</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">普通节点监听节点 Signal</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code></td><td class="px-4 py-2 border border-slate-200">最常用组合；<code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 只跑一次</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每次进出场景树都重新生效</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_EnterTree</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code></td><td class="px-4 py-2 border border-slate-200">成对执行；订阅前先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code> 防重复</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">动态创建的监听者</td><td class="px-4 py-2 border border-slate-200">创建后 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code> 或销毁前</td><td class="px-4 py-2 border border-slate-200">可配合 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IDisposable</code> 句柄管理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯 C# 对象（非节点）</td><td class="px-4 py-2 border border-slate-200">构造或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Initialize</code></td><td class="px-4 py-2 border border-slate-200">显式 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Dispose</code></td><td class="px-4 py-2 border border-slate-200">没有 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code>，必须由持有者释放</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          匿名 lambda 最容易「退不掉」：每次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code> 都创建新的委托对象，
          再写同样的 lambda 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code> 并不相等。正确做法是把委托存成字段：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="lambdaUnsubscribeCode" title="lambda 退订的正确写法" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 的自动清理不是「可以忘记退订」的理由</strong><br/>
            引擎确实会在节点释放时自动断开信号，但显式 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-=</code> 仍然重要：
            ① 节点退出场景树但尚未释放时（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RemoveChild</code>），旧连接会让停用节点继续响应；
            ② C# <code class="bg-amber-100 px-1 rounded text-xs font-mono">event</code> 或手写事件中心<strong>没有</strong>自动清理，Autoload 会一直持有已销毁对象，造成泄漏与幽灵回调；
            ③ 重复订阅会让一次事件执行多次，且一次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-=</code> 只能移除一个。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 EventBus / EventHub 上提供 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GetSubscriberCount&lt;T&gt;()</code> 或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">PrintDiagnostics()</code>，
            切场景前后打印订阅数，能快速发现「只增不减」的泄漏；开发期订阅/退订时记录调用方节点路径，排查重复订阅非常直观。</p>
        </aside>
      </section>

      <!-- 8. 事件风暴与重入 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          避免事件风暴与重入
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Signal 和同步事件是<strong>立刻执行</strong>的：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code> 返回前所有订阅者已跑完。
          这带来两个典型问题：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>事件风暴</strong>：一个事件触发 N 个订阅者，每个又发更多事件形成扇出爆炸；或 A 发事件让 B 改状态、B 又发事件让 A 再改，形成无限循环 / 帧卡死。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>重入</strong>：处理函数还没返回，同一发送方又通过另一条路径触发同一信号，嵌套进入同一段逻辑，状态被读到「改了一半」的中间态。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="eventStormDiagram" title="🧭 两种典型的失控循环" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          典型反例：金币变化 → 发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GoldChanged</code> → 成就系统检查「金币超过 100 就发奖」→ 发奖又调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddGold</code> → 再发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GoldChanged</code>……
          没做边界判断就会递归到栈溢出。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>幂等边界</strong>：成就只发一次（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (_granted) return;</code>），且只在状态<strong>真正变化</strong>时发信号（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (_gold == old) return;</code>）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>重入守卫 / 延迟发送</strong>：用一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_queued</code> 标记把派生操作合并，再通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable.From(...).CallDeferred()</code> 或事件队列延后执行，切断同步递归链。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>快照订阅列表</strong>：遍历前复制数组，不在回调里直接增删正在遍历的列表（自定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventHub.Publish</code> 已内置保护）。</span> </li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="eventStormGoodCode" title="✅ 修正：变化检测 + 幂等 + 延迟二次通知" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：信号同步执行，顺序 = 连接顺序</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal</code> 之后那行代码，一定在所有监听者跑完后才执行。若某个监听者改了另一个监听者依赖的状态，最终结果会依赖「谁先连接」。
            不要让信号回调依赖隐含顺序；需要顺序就集中到一个协调者里显式调用（命令模式 / 事件队列擅长的场景）。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>💡 延伸：</strong>下一节 <Link :route="'game-dp-decouple-2-event-queue'" text="事件队列与消息系统" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" /> 专门讲「不立即执行」的通信方式：
          当事件风暴不可控、或需要在物理/场景树遍历中安全改状态时，把同步通知换成队列即可。本篇讲「谁通知谁」，下一篇讲「什么时候处理」。
        </p>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">下面四个坑覆盖了事件系统 90% 的线上问题：</p>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>① 重复订阅</strong>：订阅写在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>，或刷新界面时重复 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Connect</code>。表现：一次扣血血条扣两次、一次得分加双倍、音效叠放两遍。<strong>修法：幂等订阅（先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code> 再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code>）或只订阅一次。</strong></span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>② 忘记退订</strong>：Autoload 比场景节点活得久，事件列表里存着旧 HUD 的方法，旧 HUD 无法被 GC 回收，新场景进来后旧回调还继续跑（幽灵回调）。C# <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code> 和自定义 EventHub 尤其要注意。<strong>修法：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 配对，或用 IDisposable 句柄。</strong></span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>③ 通知过程中修改订阅列表</strong>：回调里顺手订阅/退订，底层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List</code> 正被 foreach 遍历会抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InvalidOperationException: Collection was modified</code>，或跳过订阅者。<strong>修法：先快照再遍历，或把增删延后到遍历结束。</strong></span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>④ 把简单直接调用全改成事件</strong>：按钮直接调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OpenInventory()</code> 本来一目了然；改成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Emit(OpenInventoryRequest)</code> 后要全局搜索才知道谁处理、顺序如何、有没有漏接。<strong>修法：按下表选择通信方式。</strong></span> </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="commonMistakesCode" title="❌ 重复订阅 / 忘记退订 / 遍历中改列表" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="whenNotToEventTable" title="🧭 直接调用 vs 事件：选择速查" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：订阅时先想好「怎么退订」</strong><br/>
            写下 <code class="bg-amber-100 px-1 rounded text-xs font-mono">+=</code> 之前先确定三件事：退订写在哪？回调是命名方法还是 lambda？是否可能被调用多次（幂等）？三件事答不上来就先别写订阅。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            ① 节点内监听优先用节点自己的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Signal]</code>，全局跨系统才用 EventBus；
            ② <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code>/<code class="bg-emerald-100 px-1 rounded text-xs font-mono">_ExitTree</code> 成对订阅退订；
            ③ lambda 必须存字段或使用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">IDisposable</code> 句柄；
            ④ 订阅入口做幂等（先 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">-=</code> 再 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">+=</code>）；
            ⑤ 全局事件命名统一用「名词 + 过去式」。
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
          本篇从「直接引用为什么麻烦」出发，走过观察者、发布-订阅/EventBus、Godot Signal 和手写事件中心。记住这张选择表：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">通信需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">A 需要立刻拿到 B 的结果</td><td class="px-4 py-2 border border-slate-200">直接方法调用 / 接口调用</td><td class="px-4 py-2 border border-slate-200">有返回值、同步明确、易调试</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">子节点状态变化，父/兄弟节点更新</td><td class="px-4 py-2 border border-slate-200">节点自身 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code></td><td class="px-4 py-2 border border-slate-200">显式连接、编辑器可见、自动清理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">跨场景/跨系统广播（得分、暂停）</td><td class="px-4 py-2 border border-slate-200">EventBus Autoload</td><td class="px-4 py-2 border border-slate-200">双方互不引用，C#/GDScript 通用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">纯 C# 逻辑、需要测试隔离</td><td class="px-4 py-2 border border-slate-200">自定义 EventHub（类型 key + 句柄）</td><td class="px-4 py-2 border border-slate-200">不依赖节点树，可单元测试</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">连锁改状态、需帧末安全结算</td><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-decouple-2-event-queue'" text="事件队列与消息系统" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">延迟处理，切断同步递归与生命周期风险</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>观察者</strong> = Subject 维护订阅列表并通知；<strong>发布-订阅</strong> = 观察者上多一层中央 broker（EventBus）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot Signal 本身就是观察者实现</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 委托 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal(SignalName.Xxx)</code>；C# 原生 event 不能跨语言、也不随节点销毁自动清理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>订阅必须配对退订</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code>，lambda 要存字段。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>警惕风暴与重入</strong>：幂等 + 变化检测 + 快照遍历 + 必要时延迟或排队。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 下一步：</strong>把本页的「血量 → HUD」示例改成 EventBus 版本，再给 HUD 加一个「低血量泛红」订阅者。
            体会一下：新增订阅者时玩家脚本一行都不用改——这就是观察者带来的解耦收益。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-arch-4-command'" text="← 上一节：命令模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-decouple-2-event-queue'" text="下一节：事件队列与消息系统 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要观察者" },
  { id: "sec-2", name: "观察者 vs 发布-订阅" },
  { id: "sec-3", name: "Godot Signal 与 C# event" },
  { id: "sec-4", name: "示例1：血量 HUD 订阅" },
  { id: "sec-5", name: "示例2：EventBus 广播" },
  { id: "sec-6", name: "示例3：自定义事件中心" },
  { id: "sec-7", name: "订阅退订与生命周期" },
  { id: "sec-8", name: "事件风暴与重入" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const directCouplingDiagram = `直接引用（紧耦合）
┌──────────┐  GetNode  ┌────────────┐
│  Player  │──────────►│ HealthHud  │  扣血 → 改血条
│TakeDamage│──┐       └────────────┘
└──────────┘  │       ┌────────────┐
              ├──────►│SfxPlayer   │  扣血 → 播音效
              │       └────────────┘
              │       ┌────────────┐
              └──────►│ScorePanel  │  扣血 → 扣分
                      └────────────┘
每加一个关心血量的模块，Player 就多认识一个类、多拿一个节点。`

const observerConceptDiagram = `观察者模式（一对多通知）
             订阅 Subscribe
┌───────────────┐ ◄────────── ┌──────────────┐
│    Subject    │             │    HudA      │
│ HealthChanged │             └──────────────┘
│  (订阅者列表) │ ── Notify ─► ┌──────────────┐
│               │             │  SfxPlayer   │
└───────────────┘             └──────────────┘
                              ┌──────────────┐
                       ──────►│ Achievement  │
                              └──────────────┘
Subject 只认识「订阅者列表」；新订阅者自己登记即可。`

const observerVsPubsubDiagram = `【观察者】直接订阅 Subject（需拿到实例）
  Subscriber A ──► Subject ──回调──► Subscriber B
  关系显式、范围局部；Subject 销毁后订阅失效。

【发布-订阅】经中央 Broker（EventBus）
  Publisher ──Publish(ScoreChanged)──► ┌──────────┐
                                       │ EventBus │
                                       └──────────┘
                         ScoreChanged ─┬─► ScoreHud
                                       └─► Achievement
  双方只依赖 EventBus 与事件类型，互不认识；全局、隐式、可跨场景。`

const signalSyntaxCode = `using Godot;

public partial class Player : Node2D
{
    // 声明：委托名必须以 EventHandler 结尾
    [Signal] public delegate void HealthChangedEventHandler(int current, int max);
    private int _health;

    public void TakeDamage(int amount)
    {
        _health = Mathf.Max(0, _health - amount);
        // 发送：用源生成器生成的 SignalName 常量，避免手写字符串拼错
        EmitSignal(SignalName.HealthChanged, _health, 100);
    }
}

// 订阅 / 退订：player.HealthChanged += OnHealthChanged;  player.HealthChanged -= OnHealthChanged;
// 跨语言 / lambda 用 Callable（退订保存同一个 Callable）：
// Callable cb = Callable.From<int, int>((cur, max) => GD.Print($"HP: {cur}/{max}"));
// player.Connect(Player.SignalName.HealthChanged, cb);  player.Disconnect(Player.SignalName.HealthChanged, cb);
// 幂等连接：if (!player.IsConnected(...)) player.Connect(...);
// 一次性连接：player.Connect(..., cb, (uint)ConnectFlags.OneShot);`

const healthHudPlayerCode = `using Godot;

// Player.cs：挂在 Main/Player（Node2D）
public partial class Player : Node2D
{
    [Signal]
    public delegate void HealthChangedEventHandler(int current, int max);

    [Export]
    public int MaxHealth { get; set; } = 100;

    private int _health;

    public override void _Ready()
    {
        _health = MaxHealth;
    }

    public void TakeDamage(int amount)
    {
        if (amount <= 0) return;
        int old = _health;
        _health = Mathf.Max(0, _health - amount);
        if (_health != old)
            EmitSignal(SignalName.HealthChanged, _health, MaxHealth);
        GD.Print($"[Player] 受到 {amount} 伤害，HP={_health}/{MaxHealth}");
    }

    public void Heal(int amount)
    {
        if (amount <= 0) return;
        int old = _health;
        _health = Mathf.Min(MaxHealth, _health + amount);
        if (_health != old)
            EmitSignal(SignalName.HealthChanged, _health, MaxHealth);
        GD.Print($"[Player] 恢复 {amount} 生命，HP={_health}/{MaxHealth}");
    }
}`

const healthHudHudCode = `using Godot;

// Hud.cs：挂在 Main/HUD（CanvasLayer 或 Control 均可）
public partial class Hud : CanvasLayer
{
    private Label _healthLabel;
    private Player _player;

    public override void _Ready()
    {
        _healthLabel = GetNode<Label>("HealthLabel");
        _player = GetNode<Player>("../Player");

        _player.HealthChanged += OnHealthChanged;          // 订阅
        Refresh(_player.MaxHealth, _player.MaxHealth);     // 手动刷新初始显示
    }

    public override void _ExitTree()
    {
        if (IsInstanceValid(_player))
            _player.HealthChanged -= OnHealthChanged;      // 退订：与订阅严格配对
    }

    private void OnHealthChanged(int current, int max)
    {
        Refresh(current, max);
    }

    private void Refresh(int current, int max)
    {
        _healthLabel.Text = $"HP: {current}/{max}";
        GD.Print($"[HUD] 血条刷新 -> {current}/{max}");
    }
}`

const healthHudOutput = `# dotnet build 成功后运行主场景：
[HUD] 血条刷新 -> 100/100
[Player] 受到 30 伤害，HP=70/100
[HUD] 血条刷新 -> 70/100
[Player] 受到 25 伤害，HP=45/100
[HUD] 血条刷新 -> 45/100
[Player] 恢复 10 生命，HP=55/100
[HUD] 血条刷新 -> 55/100
# 切换场景：Hud 触发 _ExitTree 执行 -= 退订
# 之后即使 Player 继续发信号，旧 Hud 不会再收到任何回调。`

const eventBusCode = `using Godot;

// autoload/EventBus.cs
// 注册：Project Settings -> Globals -> Autoload
//       Path = res://autoload/EventBus.cs, Node Name = EventBus
// 定位：只做全局事件中转，不放业务状态与逻辑
public partial class EventBus : Node
{
    public static EventBus Instance { get; private set; }

    [Signal]
    public delegate void ScoreChangedEventHandler(int newScore, int delta);

    [Signal]
    public delegate void LevelCompletedEventHandler(int levelId, int totalScore);

    public override void _EnterTree() => Instance = this;

    public override void _ExitTree()
    {
        if (ReferenceEquals(Instance, this))
            Instance = null;
    }
}`

const scoreSystemCode = `using Godot;

// gameplay/ScoreSystem.cs：发布者
public partial class ScoreSystem : Node
{
    private int _score;
    private EventBus _bus;

    public override void _Ready()
    {
        // 通过标准路径访问 Autoload，不依赖静态 Instance 是否已赋值
        _bus = GetNode<EventBus>("/root/EventBus");
    }

    public override void _ExitTree()
    {
        _bus = null;   // 发布者不订阅，无需退订
    }

    public void AddScore(int delta)
    {
        if (delta == 0) return;
        int old = _score;
        _score += delta;
        // 只广播「发生了什么」，不关心谁在听、听了做什么
        _bus.EmitSignal(EventBus.SignalName.ScoreChanged, _score, delta);
        GD.Print($"[ScoreSystem] 加分 {old} -> {_score} (delta={delta})");
    }
}`

const scoreHudCode = `using Godot;

// ui/ScoreHud.cs：订阅者，只需要知道 EventBus
public partial class ScoreHud : CanvasLayer
{
    private Label _scoreLabel;
    private EventBus _bus;

    public override void _Ready()
    {
        _scoreLabel = GetNode<Label>("ScoreLabel");
        _scoreLabel.Text = "Score: 0";

        _bus = GetNode<EventBus>("/root/EventBus");
        _bus.ScoreChanged += OnScoreChanged;
    }

    public override void _ExitTree()
    {
        if (IsInstanceValid(_bus))
            _bus.ScoreChanged -= OnScoreChanged;
    }

    private void OnScoreChanged(int newScore, int delta)
    {
        _scoreLabel.Text = $"Score: {newScore}";
        GD.Print($"[ScoreHud] 显示更新 newScore={newScore} delta={delta}");
    }
}`

const scoreHudOutput = `[ScoreSystem] 加分 0 -> 10 (delta=10)
[ScoreHud] 显示更新 newScore=10 delta=10
[ScoreSystem] 加分 10 -> 25 (delta=15)
[ScoreHud] 显示更新 newScore=25 delta=15`

const eventHubCode = `using System;
using System.Collections.Generic;

// EventHub.cs：与 Godot 无关的轻量事件中心（纯 C#，可单元测试）
public sealed class EventHub
{
    private readonly Dictionary<Type, List<Delegate>> _handlers = new();
    private readonly object _gate = new();

    // 订阅：返回可 Dispose 的句柄
    public IDisposable Subscribe<T>(Action<T> handler)
    {
        if (handler == null) throw new ArgumentNullException(nameof(handler));
        lock (_gate)
        {
            if (!_handlers.TryGetValue(typeof(T), out List<Delegate>? list))
            {
                list = new List<Delegate>();
                _handlers[typeof(T)] = list;
            }
            list.Add(handler);
        }
        return new Subscription<T>(this, handler);
    }

    internal void Unsubscribe<T>(Action<T> handler)
    {
        lock (_gate)
            if (_handlers.TryGetValue(typeof(T), out List<Delegate>? list))
                list.Remove(handler);
    }

    public void Publish<T>(T evt)
    {
        Delegate[] snapshot;
        lock (_gate)
        {
            if (!_handlers.TryGetValue(typeof(T), out List<Delegate>? list) || list.Count == 0)
                return;
            snapshot = list.ToArray();   // 快照：通知期间的增删不影响本次遍历
        }
        foreach (Delegate d in snapshot)
        {
            try { ((Action<T>)d)(evt); }
            catch (Exception ex)   // 单个订阅者异常隔离
            {
                Console.Error.WriteLine($"[EventHub] {typeof(T).Name} 回调异常：{ex.Message}");
            }
        }
    }
}

// Subscription.cs：订阅句柄，Dispose 即退订，多次调用安全（幂等）
public sealed class Subscription<T> : IDisposable
{
    private EventHub? _hub;
    private Action<T>? _handler;

    public Subscription(EventHub hub, Action<T> handler)
    {
        _hub = hub;
        _handler = handler;
    }

    public void Dispose()
    {
        EventHub? hub = _hub;
        Action<T>? handler = _handler;
        if (hub == null || handler == null) return;
        _hub = null;
        _handler = null;
        hub.Unsubscribe(handler);
    }
}`

const eventHubDemoCode = `using System;
using Godot;

public readonly record struct DamageEvent(int TargetId, int Amount, string Source);
public readonly record struct EnemyDiedEvent(int EnemyId, int ScoreReward);

public partial class EventHubDemo : Node
{
    private readonly EventHub _hub = new();   // 实际项目中由组合根共享同一实例
    private IDisposable? _achievementSub;

    public override void _Ready()
    {
        _achievementSub = _hub.Subscribe<EnemyDiedEvent>(OnEnemyDied);
        _hub.Subscribe<EnemyDiedEvent>(OnPlaySound);
        _hub.Subscribe<DamageEvent>(OnDamage);
        _hub.Publish(new EnemyDiedEvent(EnemyId: 7, ScoreReward: 50));
        _hub.Publish(new DamageEvent(TargetId: 3, Amount: 12, Source: "Fire"));
    }

    public override void _ExitTree()
    {
        _achievementSub?.Dispose();   // 离开场景树时释放句柄，避免旧回调残留
        _achievementSub = null;
    }

    private void OnEnemyDied(EnemyDiedEvent evt)
    {
        GD.Print($"[成就] 敌人 {evt.EnemyId} 被击杀，奖励 {evt.ScoreReward} 分");
        _achievementSub?.Dispose();   // 回调中退订自己：快照遍历保证不会崩溃
        _achievementSub = null;
    }

    private void OnPlaySound(EnemyDiedEvent evt) => GD.Print($"[音效] 播放死亡音效 id={evt.EnemyId}");

    private void OnDamage(DamageEvent evt) =>
        GD.Print($"[伤害] 目标 {evt.TargetId} -{evt.Amount}（来自 {evt.Source}）");
}`

const eventHubOutput = `[成就] 敌人 7 被击杀，奖励 50 分
[音效] 播放死亡音效 id=7
[伤害] 目标 3 -12（来自 Fire）
# OnEnemyDied 在回调里 Dispose 了自己；Publish 遍历快照，本轮不抛 Collection was modified。`

const lambdaUnsubscribeCode = `using System;
using Godot;

// ❌ 每次写新 lambda 无法退订（两个"看起来一样"的 lambda 也是不同委托）
// Action<int> a = x => GD.Print(x); Action<int> b = x => GD.Print(x);
// Console.WriteLine(a == b);   // False

// ✅ 把委托存字段，订阅与退订用同一个委托对象
public partial class GoodListener : Node
{
    private EventHub _hub;                        // 假设由外部注入
    private Action<DamageEvent>? _onDamage;
    private IDisposable? _subscription;

    public override void _Ready()
    {
        _onDamage = HandleDamage;
        _subscription = _hub.Subscribe(_onDamage);
    }

    public override void _ExitTree()
    {
        _subscription?.Dispose();
        _subscription = null;
        _onDamage = null;
    }

    private void HandleDamage(DamageEvent evt) =>
        GD.Print($"[GoodListener] 目标 {evt.TargetId} 受伤 {evt.Amount}");
}`

const eventStormDiagram = `【循环风暴】
GoldChanged ──► 成就检查"≥100 发奖" ──AddGold(100)──► GoldChanged ──► ... 无限递归

【重入】
TakeDamage(10) ─► Emit(HealthChanged) ─► OnHealthChanged 检查"血量低于 30%"
  └─► 触发 DecreaseArmor() ─► Emit(ArmorChanged) ... 而 TakeDamage 尚未返回`

const eventStormGoodCode = `using Godot;

// 假设 EventBus 已声明 [Signal] ScoreChangedEventHandler(int newScore, int delta)
public partial class AchievementSystem : Node
{
    private int _gold;
    private bool _granted;
    private bool _queued;
    private int _pendingGold;

    public override void _Ready() => EventBus.Instance.ScoreChanged += OnScoreChanged;

    public override void _ExitTree()
    {
        if (IsInstanceValid(EventBus.Instance))
            EventBus.Instance.ScoreChanged -= OnScoreChanged;
    }

    public void AddGold(int delta)
    {
        int old = _gold;
        _gold += delta;
        if (delta == 0 || _gold == old) return;   // ✅ 变化检测：没变就不广播
        EventBus.Instance.EmitSignal(EventBus.SignalName.ScoreChanged, _gold, delta);
    }

    private void OnScoreChanged(int gold, int delta)
    {
        if (_granted || gold < 100) return;
        _granted = true;           // ✅ 幂等：成就只发一次
        _pendingGold += 100;
        if (_queued) return;       // ✅ 合并多次派生操作
        _queued = true;
        Callable.From(FlushPendingRewards).CallDeferred();   // ✅ 切断同步递归链
    }

    private void FlushPendingRewards()
    {
        _queued = false;
        int reward = _pendingGold;
        _pendingGold = 0;
        if (reward > 0) AddGold(reward);   // 已脱离原通知链，安全
    }
}`

const commonMistakesCode = `// ❌ 1. 重复订阅：每次 _EnterTree 无条件 += → 回调执行多次
public override void _EnterTree() => _player.HealthChanged += OnHealthChanged;

// ✅ 幂等订阅：先 -= 再 +=（最多只连接一次）
public void BindPlayer(Player player)
{
    if (_player != null) _player.HealthChanged -= OnHealthChanged;
    _player = player;
    _player.HealthChanged += OnHealthChanged;
}

// ❌ 2. 忘记退订：全局事件长期持有旧 HUD，场景切换后仍回调（泄漏）
public override void _Ready() => _hub.Subscribe<DamageEvent>(OnDamage);   // 无 _ExitTree

// ✅ 用句柄管理：_ExitTree 释放
private IDisposable? _sub;
public override void _Ready() => _sub = _hub.Subscribe<DamageEvent>(OnDamage);
public override void _ExitTree() { _sub?.Dispose(); _sub = null; }

// ❌ 3. 遍历中改列表：回调里退订 → InvalidOperationException
foreach (Action<DamageEvent> h in _handlers) h(evt);

// ✅ 快照遍历：遍历副本，回调中可随意增删
foreach (Action<DamageEvent> h in _handlers.ToArray())
{
    try { h(evt); }
    catch (Exception ex) { GD.PushError($"回调异常：{ex.Message}"); }
}`

const whenNotToEventTable = `问题                          推荐做法
──────────────────────────── ─────────────────────────────────
需要返回值 / 成功与否         直接调用方法或接口
两个类一对一、关系固定         直接引用或构造函数注入
按钮 → 打开面板                直接调用 OpenPanel()，或节点 Signal
子节点 → 更新同场景 UI        节点自身 [Signal]
跨场景广播（得分 / 暂停）     EventBus Autoload
任意模块都可能响应的全局事件   自定义 EventHub（类型安全）
需要延迟 / 安全时机处理       事件队列（下一篇）

判断口诀：
「发送方需要知道结果吗？」      是 → 直接调用
「接收方不固定、可能多个吗？」  是 → 观察者 / 事件
「它们在同一个局部场景吗？」    是 → 节点 Signal
「跨场景 / 跨语言吗？」         是 → EventBus`
</script>

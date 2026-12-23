<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">MVC、MVP、MVVM 架构模式</h1>
          <p class="text-sm text-slate-500 mt-1">同一份思想的三次演进：把数据、界面、交互拆开，再决定由谁做中介、数据往哪个方向流</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">架构模式</span>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概念与演进 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>MVC、MVP、MVVM</strong> 不是三个互不相干的设计，而是同一条思路的三次演进：把<strong>数据（Model）</strong>、<strong>界面（View）</strong>和<strong>交互协调（Controller / Presenter / ViewModel）</strong>拆开，
          各自只做自己的事。它们共同解决的是<strong>界面代码与业务数据搅在一起</strong>的问题：按钮事件里直接算业务、业务规则里偷偷操作 DOM/节点，改 UI 怕坏逻辑，测逻辑又离不开界面。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三者的差异集中在两个问题：<strong>谁来当 View 与 Model 之间的中介？</strong>以及<strong>数据往哪个方向流？</strong>
          MVC 里 View 直接观察 Model；MVP 加入 Presenter，View 与 Model 彻底互不认识；MVVM 把中介换成带响应式能力的 ViewModel，让 View 与 ViewModel 通过绑定自动同步。
        </p>
        <div class="mb-4">
          <Code language="text" :code="evolutionDiagram" title="🧭 三种架构的演进关系" :hiddenToolbar="true" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <strong>Vue</strong> 天生是 MVVM 心智：<code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;template&gt;</code> 是 View，<code class="bg-purple-100 px-1 rounded text-xs font-mono">ref / reactive / computed</code> 加事件函数是 ViewModel，
            API / Pinia 里的业务数据是 Model，<code class="bg-purple-100 px-1 rounded text-xs font-mono">v-model</code> 就是双向绑定。
            <strong>React</strong> 更接近「View + 单向数据流」：props/state 向下流，事件向上回调，Flux/Redux 把状态集中在 Store（可理解为强化版 Model），并没有官方强制的 Controller/Presenter 层。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <strong>分层架构</strong>几乎就是 MVC 的落地：<code class="bg-teal-100 px-1 rounded text-xs font-mono">handler</code>（解析请求、校验参数）= Controller，<code class="bg-teal-100 px-1 rounded text-xs font-mono">service + repository</code> = Model，
            View 有两种形态——服务端模板渲染时是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">html/template</code>，前后端分离时则是返回给前端的 JSON（View 交给前端框架）。
            Gin/Echo 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">gin.Context</code> 就是 Controller 的输入输出通道。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            餐厅里三种服务方式：<strong>MVC</strong> 是顾客（View）看菜单点餐、服务员（Controller）把单送进厨房（Model），厨房出餐按铃通知顾客取餐（观察者）；
            <strong>MVP</strong> 是服务员全程传话，顾客和厨房互不接触，顾客只听服务员的；<strong>MVVM</strong> 是自助点餐屏（View）与后厨系统（ViewModel）实时同步——你一点单，厨房状态自动变，菜好了屏幕自动显示取餐码，无需谁手动传话。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 一句话记忆：</strong>三者都是「<strong>Model 管数据、View 管展示</strong>」；区别只在中间那层是谁、以及 View 怎么拿到最新数据：
          <strong>MVC 靠观察者通知，MVP 靠 Presenter 手工推，MVVM 靠响应式绑定自动同步</strong>。</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色边界
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先认清五个角色与它们各自的边界。边界意识比背定义重要：每个角色「该做什么」和「不该做什么」同样关键。
        </p>
        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 三种架构的结构关系" :hiddenToolbar="true" />
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">📦 Model · 模型</p>
            <p class="text-xs text-slate-600 leading-relaxed">数据 + 业务规则 + 持久化/接口调用。不感知任何界面，也不该出现 HTTP 响应对象、DOM、节点引用。三种架构里职责不变。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">🖥️ View · 视图</p>
            <p class="text-xs text-slate-600 leading-relaxed">只负责把数据展示出来、把用户操作交出去。理想状态是「哑视图」：渲染文本/状态，点击时调用外部传入的回调，不直接改数据。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">🎮 Controller · 控制器（MVC）</p>
            <p class="text-xs text-slate-600 leading-relaxed">接收用户输入、翻译成对 Model 的调用（或选择下一个 View）。不写业务规则，也不做数据持久化。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">🎯 Presenter · 主持人（MVP）</p>
            <p class="text-xs text-slate-600 leading-relaxed">View 与 Model 之间唯一中介。持有 View 接口和 Model，负责取数据、格式化、调用 View 接口更新界面。View 不认识 Model。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 md:col-span-2">
            <p class="text-sm font-semibold text-slate-800 mb-2">🧠 ViewModel · 视图模型（MVVM）</p>
            <p class="text-xs text-slate-600 leading-relaxed">把 Model 数据转换成 View 可直接绑定的可观察状态与命令。不持有 View 引用，也不直接操作控件；View 通过绑定/依赖追踪自动刷新，用户输入通过绑定或命令写回 ViewModel。</p>
          </div>
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left">
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">该做</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不该做</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">出现在</th>
            </tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Model</td><td class="px-4 py-2 border border-slate-200">数据读写、校验、业务规则、通知变更</td><td class="px-4 py-2 border border-slate-200">拼 HTML / 改节点、读请求对象</td><td class="px-4 py-2 border border-slate-200">MVC / MVP / MVVM</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">View</td><td class="px-4 py-2 border border-slate-200">渲染数据、转发用户事件、维护局部 UI 状态</td><td class="px-4 py-2 border border-slate-200">写业务逻辑、直接调 API 改数据</td><td class="px-4 py-2 border border-slate-200">MVC / MVP / MVVM</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Controller</td><td class="px-4 py-2 border border-slate-200">路由、参数提取与校验、调用 Model、选 View</td><td class="px-4 py-2 border border-slate-200">写 SQL、堆业务判断、拼 HTML 细节</td><td class="px-4 py-2 border border-slate-200">MVC</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Presenter</td><td class="px-4 py-2 border border-slate-200">响应 View 事件、调用 Model、格式化后推给 View</td><td class="px-4 py-2 border border-slate-200">引用具体控件类、在 View 里反向持有 Model</td><td class="px-4 py-2 border border-slate-200">MVP</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">ViewModel</td><td class="px-4 py-2 border border-slate-200">暴露可观察状态 / 命令、派生数据、调用 Model</td><td class="px-4 py-2 border border-slate-200">持有 View 引用、直接操作 DOM / 节点</td><td class="px-4 py-2 border border-slate-200">MVVM</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            典型 Go 项目对应：<code class="bg-teal-100 px-1 rounded text-xs font-mono">internal/handler</code>（Controller，绑定参数与返回 DTO）、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">internal/service</code>（Model 业务层）、<code class="bg-teal-100 px-1 rounded text-xs font-mono">internal/repository</code>（Model 数据层）、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">templates/*.html</code> 或 JSON 响应（View）。判断边界的一条硬规则：<strong>用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go test</code> 测 Model 时不需要启动 HTTP 服务器</strong>，测通了说明边界干净。</p>
        </aside>
      </section>

      <!-- 3. 数据流：单向与双向 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          数据流向：单向 vs 双向
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          看懂数据流向，就能看懂三者为什么在架构表里长得不一样。<strong>MVC</strong>：用户输入经 Controller 改 Model，Model 通过<strong>观察者模式</strong>单向通知 View；
          <strong>MVP</strong>：用户事件 View→Presenter，Presenter 调 Model 后<strong>手动</strong>调 View 接口刷新；<strong>MVVM</strong>：View 与 ViewModel 之间是<strong>双向绑定</strong>——输入自动写回状态，状态变化自动刷新界面。
          React 生态的 Flux/Redux 又把流向收敛为严格的<strong>单向数据流</strong>。
        </p>
        <div class="mb-4">
          <Code language="text" :code="flowDiagram" title="🔄 单向数据流 vs 双向绑定" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left">
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">架构</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用户输入路径</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">View 如何更新</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据流类型</th>
            </tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">MVC</td><td class="px-4 py-2 border border-slate-200">View → Controller → Model</td><td class="px-4 py-2 border border-slate-200">观察者模式：Model 变更通知 View 重新读取</td><td class="px-4 py-2 border border-slate-200">输入单向 + 通知单向</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">MVP</td><td class="px-4 py-2 border border-slate-200">View → Presenter → Model</td><td class="px-4 py-2 border border-slate-200">Presenter 拿到结果后主动调用 View 接口</td><td class="px-4 py-2 border border-slate-200">手动双向协调（View 被动）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">MVVM</td><td class="px-4 py-2 border border-slate-200">View ↔ ViewModel → Model</td><td class="px-4 py-2 border border-slate-200">响应式绑定自动同步（Vue 依赖追踪 / 数据绑定）</td><td class="px-4 py-2 border border-slate-200">View↔ViewModel 双向，VM→Model 单向</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">React + Flux/Redux</td><td class="px-4 py-2 border border-slate-200">View → dispatch Action → Store</td><td class="px-4 py-2 border border-slate-200">Store 变更触发订阅组件重渲染</td><td class="px-4 py-2 border border-slate-200">严格单向数据流</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>双向绑定方便，但会让「数据从哪来、在哪被改」变得不透明。
          状态一旦被多个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">v-model</code>、多个组件同时写，排查 bug 会非常痛苦。
          实践建议：<strong>表单/输入用双向绑定，业务状态保持单向</strong>；派生数据用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">computed</code>，不要用 watch 手动同步两个字段。</p>
        </aside>
      </section>

      <!-- 4. 三种架构对比 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          三种架构全面对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把 MVC / MVP / MVVM 放在同一张表里对比，选型时先看这六个维度就够了。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left">
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MVC</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MVP</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MVVM</th>
            </tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心中介</td><td class="px-4 py-2 border border-slate-200">Controller</td><td class="px-4 py-2 border border-slate-200">Presenter</td><td class="px-4 py-2 border border-slate-200">ViewModel</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">View 与 Model 关系</td><td class="px-4 py-2 border border-slate-200">View 可直接读 Model（观察者）</td><td class="px-4 py-2 border border-slate-200">完全隔离，互不引用</td><td class="px-4 py-2 border border-slate-200">不直接接触，经 ViewModel 转换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">View 更新方式</td><td class="px-4 py-2 border border-slate-200">观察 Model 变更后刷新</td><td class="px-4 py-2 border border-slate-200">Presenter 调 View 接口推送</td><td class="px-4 py-2 border border-slate-200">绑定/响应式自动同步</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">View 可测试性</td><td class="px-4 py-2 border border-slate-200">较弱，需连带 Model</td><td class="px-4 py-2 border border-slate-200">强，Presenter 可脱离 View 单测</td><td class="px-4 py-2 border border-slate-200">强，ViewModel 不依赖 View</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">样板代码</td><td class="px-4 py-2 border border-slate-200">较少</td><td class="px-4 py-2 border border-slate-200">多（大量 View 接口方法）</td><td class="px-4 py-2 border border-slate-200">少（绑定声明式完成）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代表框架 / 语言</td><td class="px-4 py-2 border border-slate-200">Rails、Django、Go html/template</td><td class="px-4 py-2 border border-slate-200">早期 Android、MFC、Swing</td><td class="px-4 py-2 border border-slate-200">Vue 3、WPF、Avalonia、Kotlin/Compose</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>不要被名字束缚。Vue 项目里没有单独叫 Controller 的文件夹，但 <code class="bg-blue-100 px-1 rounded text-xs font-mono">onClick</code> 处理函数就是 Controller 的职责；
          React 项目也没有 ViewModel 类，但自定义 Hook + 状态就是 ViewModel 的等价物。模式描述的是<strong>职责边界</strong>，不是文件命名。</p>
        </aside>
      </section>

      <!-- 5. 详细适用场景 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          详细适用场景
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这三种架构没有绝对优劣，关键看在哪个平台上、用什么框架、界面复杂度如何。下面从四个开发视角给出「何时用 / 何时别用 / 常见误用」。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发（Vue / React）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          <strong>Vue</strong> 默认就是 MVVM：模板即 View，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ref / reactive</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">computed</code> 是 ViewModel，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Pinia store</code> 与服务端数据是 Model；
          组件大时把状态逻辑抽成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">useXxx</code> 组合式函数（可复用 ViewModel）。
          <strong>React</strong> 是「View + 单向数据流」：状态在哪、数据怎么流、谁负责展示，靠 props/state 与自定义 Hook 自己划边界；全局状态常用 Redux/Zustand 当 Store。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">表单密集、多组件共享状态、复杂交互页面：用 MVVM 心智拆「模板 / 响应式状态 / 数据来源」；列表页等简单页面保持默认组件写法即可。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">纯静态展示页、一次性活动页别硬造 ViewModel 层；小组件内部交互状态不必抽 store；不要为「架构完整」把每个组件都套四层。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">Vue 里直接改 props、解构 reactive 导致丢响应性；在模板里写 API 请求和业务计算；computed 里做副作用；React 里直接改 state 对象、双向绑定滥用导致状态来源不清。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          Go 后端通常有两种形态：<strong>服务端渲染 MVC</strong>（Handler 作 Controller、Service/Repo 作 Model、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">html/template</code> 作 View）适合后台、内部工具；
          <strong>前后端分离 API</strong>（Controller–Service–Repository 分层，响应 JSON，View 交给前端）是当前主流。两种形态下 Model 与 Controller 的边界一致：Controller 只负责协议转换，业务在 Service。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 后端场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">CRUD 服务、管理后台（模板渲染或 API）、需要清晰分层与可测试性的业务系统：handler(Controller) / service+repo(Model) / template 或 DTO(View)。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">一次性脚本、CLI 工具、极简微服务不必强行分三层；复杂领域逻辑应按领域拆分（DDD），而不是在所有 handler 里套同样的 MVC 壳。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">handler 里直接写 SQL 和业务判断（胖 Controller）；Model 混入 <code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Request</code> / JSON 标签；模板里写业务逻辑；直接返回数据库实体导致字段泄漏。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          游戏 UI 最适合「View / ViewModel / Model」分离：<strong>View</strong> 是 Control 节点（血条 ProgressBar、背包格、伤害飘字），<strong>ViewModel/Presenter</strong> 是纯 C# 状态对象（把 Model 数据转成显示文本与比例，通过 C# event 或 Godot signal 通知），
          <strong>Model</strong> 是玩家数值、背包、存档等纯数据/规则类——不继承 Node，能直接写单元测试。多个 UI（HUD、结算面板、小地图）可绑定同一个 ViewModel。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">多面板共享同一份数据（HUD + 背包 + 商店）；数值系统需要单测；UI 动效/布局迭代频繁而规则稳定；网络推送直接更新玩家数据。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">原型冲刺、单一简单 HUD 别过度分层；每帧高频变化（血条每帧掉血）别每次全量刷新 ViewModel，可改为阈值/批量刷新避免分配与开销。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里硬刷新所有 UI；UI 脚本里用硬编码节点路径直接读写数据；信号订阅后忘记在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code> 解绑导致泄漏或重复触发。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          报表与数据看板：数据库/接口是 Model，图表/表格模板是 View，筛选条件与分页控制是 Controller/ViewModel；
          内容管理系统：文章数据是 Model，页面模板是 View，后台的发布/编辑操作是 Controller；
          甚至「同一份数据展示到 Web、小程序、大屏」时，MVC 的分离思想能避免每个端各写一套业务计算。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工程场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">同一份数据需要多端/多模板展示；界面调整频繁但数据结构相对稳定；希望数据变化后所有视图自动同步。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">一次性数据导出脚本、简单 CRUD 页面（一个 SQL + 一个表格足够），不必为此搭完整的 Model/View/ViewModel 体系。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">数据变更后忘了同步视图，或各端各自重算导致口径不一致；双向同步缺少校验导致互相覆盖。</td></tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- 6. 三者选型对比 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          三者选型对比：一张表决定用谁
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前端、后端、游戏与日常工程四个领域的判断压缩成一张速查表。选型时先问三个问题：
          <strong>界面是否由状态驱动？View 是否需要高可测？团队与框架已经站在哪一边？</strong>
          答案基本就能锁定主基调。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景 / 诉求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">备选 / 组合</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">判断理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr class="bg-emerald-50/40">
                <td class="px-4 py-2 border border-slate-200">Vue / Angular / WPF 后台、表单页</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">MVVM</td>
                <td class="px-4 py-2 border border-slate-200">组合式函数复用 ViewModel</td>
                <td class="px-4 py-2 border border-slate-200">响应式绑定天然省去手写 render，表单 v-model 最省事</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">React 应用、要求数据流可预测</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">单向数据流 + Hook</td>
                <td class="px-4 py-2 border border-slate-200">借鉴 MVVM：Hook 当 ViewModel</td>
                <td class="px-4 py-2 border border-slate-200">props 向下、事件向上；全局状态交给 Store，避免多点写入</td>
              </tr>
              <tr class="bg-cyan-50/40">
                <td class="px-4 py-2 border border-slate-200">Go 服务端模板渲染、管理后台</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">MVC</td>
                <td class="px-4 py-2 border border-slate-200">handler 薄、service 厚</td>
                <td class="px-4 py-2 border border-slate-200">请求 → Controller → Model → 模板，结构直观且框架原生支持</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Go 前后端分离 API</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">MVC 分层（Controller–Service–Repo）</td>
                <td class="px-4 py-2 border border-slate-200">JSON 视作 View 输出</td>
                <td class="px-4 py-2 border border-slate-200">不硬搬 MVP / MVVM；关键是 Model 可脱离 HTTP 单测</td>
              </tr>
              <tr class="bg-amber-50/40">
                <td class="px-4 py-2 border border-slate-200">原生客户端 / 老式桌面 UI（Android、Swing、旧 Unity UI）</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">MVP</td>
                <td class="px-4 py-2 border border-slate-200">View 抽接口 + FakeView 单测</td>
                <td class="px-4 py-2 border border-slate-200">缺少响应式绑定，需要 Presenter 手动把结果推给 View</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Godot + C# 游戏 HUD、多面板</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">MVC / 事件驱动</td>
                <td class="px-4 py-2 border border-slate-200">复杂面板用 ViewModel / Presenter</td>
                <td class="px-4 py-2 border border-slate-200">Control 节点是 View，C# event / Signal 是观察者，数值类可单测</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">日常工程：报表、多端展示、一次性脚本</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">多端展示用 MVC 思想</td>
                <td class="px-4 py-2 border border-slate-200">一次性脚本不分层</td>
                <td class="px-4 py-2 border border-slate-200">同一份数据多视图时先拆数据与展示；脚本怎么顺手怎么来</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">选 MVC 的信号</p>
            <p class="text-xs text-cyan-700 leading-relaxed">请求-响应式流程、服务端模板渲染、View 可以直接读取 Model（如后端模板、管理端列表页）。</p>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">选 MVP 的信号</p>
            <p class="text-xs text-amber-700 leading-relaxed">View 框架没有绑定能力、交互流程复杂、测试覆盖率要求高，需要 FakeView 驱动单测。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">选 MVVM 的信号</p>
            <p class="text-xs text-emerald-700 leading-relaxed">框架提供响应式或数据绑定（Vue、Angular、WPF），界面由状态驱动，表单与派生数据较多。</p>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：这些是「主基调」而不是互斥标签。</strong><br/>
            真实项目常见混合体：Vue 页面（MVVM）里嵌一个复杂表单向导（Presenter 思路），后端 Go 做 MVC 分层，游戏 HUD 用事件驱动。
            只要守住<strong>状态单一来源、依赖保持单向、View 只读渲染</strong>三条底线，混合使用完全没有问题；真正有害的是为了「架构纯正」而过度分层。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先确定状态的唯一来源（Model / store / 纯数据类），再决定谁负责翻译输入（Controller / Presenter / ViewModel），最后让 View 只做声明式渲染。
          架构图是手段，可测试与可维护才是目的——当抽象妨碍了团队协作，就该简化它。</p>
        </aside>
      </section>

      <!-- 7. 动画一：MVC 数据流 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          🎬 动画一：MVC 数据流
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个计数器场景，两条路径对比：<strong>「用户输入」</strong>——用户点击 View 按钮，事件流向 Controller，Controller 调用 Model 把 count 从 0 改成 1，Model 再通知 View 刷新；
          <strong>「模型主动更新」</strong>——定时器或服务器推送直接改了 Model，Model 主动通知观察者 View 自动刷新，Controller 全程不参与。观察节点高亮、箭头点亮与 count 数值变化。
        </p>
        <div class="bg-slate-50 rounded-xl border border-slate-200 p-4 mb-4">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="setMcMode('input')" :disabled="mcRunning" class="px-3 py-2 text-sm font-medium rounded-lg border active:scale-95 transition-all duration-150 disabled:opacity-50" :class="mcMode === 'input' ? 'bg-cyan-600 text-white border-cyan-600' : 'bg-white text-slate-600 border-slate-300 hover:bg-slate-100'">🖱️ 用户输入路径</button>
            <button @click="setMcMode('model')" :disabled="mcRunning" class="px-3 py-2 text-sm font-medium rounded-lg border active:scale-95 transition-all duration-150 disabled:opacity-50" :class="mcMode === 'model' ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-600 border-slate-300 hover:bg-slate-100'">📡 模型主动更新路径</button>
            <button @click="playMc" :disabled="mcRunning" class="px-4 py-2 bg-cyan-600 text-white text-sm font-medium rounded-lg hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">▶ 播放数据流</button>
            <button @click="resetMc" class="px-3 py-2 bg-white border border-slate-300 text-slate-600 text-sm rounded-lg hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2 py-1 rounded-full">路径：{{ mcMode === 'input' ? 'View → Controller → Model → View' : 'Model 变更 → 通知 View' }}</span>
            <span class="bg-white border border-slate-200 text-slate-600 px-2 py-1 rounded-full">状态：{{ mcStatus }}</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2 py-1 rounded-full font-mono">count = {{ mcCount }}</span>
          </div>
          <div class="overflow-x-auto">
            <div class="relative w-[620px] h-[330px] mx-auto rounded-xl bg-white border border-slate-200">
              <svg viewBox="0 0 620 330" class="absolute inset-0 w-full h-full pointer-events-none">
                <defs>
                  <marker id="mcArrowGray" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#cbd5e1" /></marker>
                  <marker id="mcArrowCyan" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#06b6d4" /></marker>
                  <marker id="mcArrowGreen" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#10b981" /></marker>
                </defs>
                <line v-for="e in mcEdges" :key="e.id" :x1="e.x1" :y1="e.y1" :x2="e.x2" :y2="e.y2" stroke-linecap="round" :stroke-dasharray="e.dashed ? '8 7' : undefined" :style="{ stroke: e.stroke, strokeWidth: e.width }" :marker-end="e.marker" class="transition-all duration-500" />
              </svg>
              <span v-for="e in mcEdges" :key="'l-' + e.id" class="absolute -translate-x-1/2 -translate-y-1/2 text-[11px] font-medium px-1.5 py-0.5 rounded-full border bg-white transition-all duration-300" :class="mcEdge === e.id ? 'border-cyan-400 text-cyan-700' : 'border-slate-200 text-slate-500'" :style="{ left: e.lx + 'px', top: e.ly + 'px' }">{{ e.label }}</span>
              <div v-for="n in mcNodes" :key="n.id" class="absolute -translate-x-1/2 -translate-y-1/2 z-10" :style="{ left: n.x + 'px', top: n.y + 'px' }">
                <div :class="mcNodeClass(n.id)">
                  <div class="text-xl">{{ n.icon }}</div>
                  <div class="text-xs font-semibold text-slate-800">{{ n.title }}</div>
                  <div class="text-[10px] text-slate-500">{{ n.sub }}</div>
                </div>
              </div>
            </div>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mt-3">
            <div class="bg-slate-900 rounded-xl p-3 h-44 overflow-y-auto font-mono text-xs leading-relaxed">
              <p v-if="mcLogs.length === 0" class="text-slate-500">点击「播放数据流」查看每一步的执行日志…</p>
              <p v-for="(line, i) in mcLogs" :key="i" :class="i === mcLogs.length - 1 ? 'text-cyan-300' : 'text-slate-300'">{{ i + 1 }}. {{ line }}</p>
            </div>
            <div class="bg-white border border-slate-200 rounded-xl p-3 text-xs leading-relaxed text-slate-600">
              <p class="font-semibold text-slate-800 mb-1">🎯 当前观察点</p>
              <p class="mb-2">{{ mcStatus }}</p>
              <p class="mb-1">📦 Model 内部状态：<span class="font-mono text-emerald-700">count = {{ mcCount }}</span></p>
              <p class="mb-2">🖥️ View 渲染内容：<span class="font-mono text-cyan-700">{{ mcViewText }}</span></p>
              <p class="text-slate-500">用户输入路径经过 Controller；模型主动更新路径由 Model 直接通知观察者 View，Controller 不参与。</p>
            </div>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 观察重点：</strong>两条路径里 View 都不直接修改 count：用户输入路径里按钮只触发 Controller；模型主动更新路径里 Model 的变化通过 notify 推给 View。
          如果哪天你在 View 按钮里看到直接写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">model.count++</code>，那说明 MVC 的分层已经被绕开了。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>「模型主动更新」这条路径正是 MVC 相比 MVP 更自然的地方：View 观察 Model，所以服务器推送、定时轮询等异步数据可以直接触发界面刷新。
          在 MVP 里，这类更新需要 Presenter 额外订阅 Model 再手动推给 View；在 MVVM 里，则交给响应式系统自动完成。</p>
        </aside>
      </section>

      <!-- 8. 动画二：MVC / MVP / MVVM 对比 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          🎬 动画二：MVC / MVP / MVVM 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          切换上方三个架构标签，看同一场景「计数器 +1」下<strong>组件连接方式与箭头方向</strong>如何变化：MVC 是三角结构，View 与 Model 之间有观察者连线；MVP 是直线结构，View 与 Model 之间隔着 Presenter；
          MVVM 同样是直线，但 View 与 ViewModel 之间是双向绑定。点击「播放一次交互」观察数据流经过的边与节点，下方可切换「优点 / 缺点 / 适用」。
        </p>
        <div class="bg-slate-50 rounded-xl border border-slate-200 p-4 mb-4">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button v-for="a in archTabs" :key="a.key" @click="setArch(a.key)" :disabled="cmpRunning" class="px-4 py-2 text-sm font-medium rounded-lg border active:scale-95 transition-all duration-150 disabled:opacity-50" :class="arch === a.key ? 'bg-cyan-600 text-white border-cyan-600' : 'bg-white text-slate-600 border-slate-300 hover:bg-slate-100'">{{ a.label }}</button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="playCmp" :disabled="cmpRunning" class="px-4 py-2 bg-cyan-600 text-white text-sm font-medium rounded-lg hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">▶ 播放一次交互</button>
            <button @click="resetCmp" class="px-3 py-2 bg-white border border-slate-300 text-slate-600 text-sm rounded-lg hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2 py-1 rounded-full">{{ archDef.title }} · {{ archDef.alias }}</span>
            <span class="bg-white border border-slate-200 text-slate-600 px-2 py-1 rounded-full font-mono">场景：计数器 count = {{ cmpCount }}</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2 py-1 rounded-full">状态：{{ cmpStatus }}</span>
          </div>
          <div class="overflow-x-auto">
            <div class="relative w-[760px] h-[340px] mx-auto rounded-xl bg-white border border-slate-200">
              <svg viewBox="0 0 760 340" class="absolute inset-0 w-full h-full pointer-events-none">
                <defs>
                  <marker id="cmpArrowGray" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#cbd5e1" /></marker>
                  <marker id="cmpArrowCyan" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#06b6d4" /></marker>
                </defs>
                <line v-for="e in cmpEdges" :key="e.id" :x1="e.x1" :y1="e.y1" :x2="e.x2" :y2="e.y2" stroke-linecap="round" :stroke-dasharray="e.dashed ? '8 7' : undefined" :style="{ stroke: e.stroke, strokeWidth: e.width }" :marker-end="e.marker" class="transition-all duration-500" />
              </svg>
              <span v-for="e in cmpEdges" :key="'l-' + e.id" class="absolute -translate-x-1/2 -translate-y-1/2 text-[10px] font-medium px-1.5 py-0.5 rounded-full border bg-white transition-all duration-300" :class="cmpEdge === e.id ? 'border-cyan-400 text-cyan-700' : 'border-slate-200 text-slate-500'" :style="{ left: e.lx + 'px', top: e.ly + 'px' }">{{ e.label }}</span>
              <div v-for="n in archDef.nodes" :key="n.id" class="absolute -translate-x-1/2 -translate-y-1/2 z-10" :style="{ left: n.x + 'px', top: n.y + 'px' }">
                <div :class="cmpNodeClass(n.id)">
                  <div class="text-xl">{{ n.icon }}</div>
                  <div class="text-xs font-semibold text-slate-800">{{ n.title }}</div>
                  <div class="text-[10px] text-slate-500">{{ n.sub }}</div>
                </div>
              </div>
            </div>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mt-3">
            <div class="bg-white border border-slate-200 rounded-xl p-3 text-xs leading-relaxed text-slate-600">
              <p class="font-semibold text-slate-800 mb-1">🧭 箭头方向差异</p>
              <p class="mb-2">{{ archDef.arrowNote }}</p>
              <div class="flex items-center gap-1 mb-2">
                <button @click="setCmpInfoTab('pros')" class="px-2 py-1 rounded-md border text-[11px] font-medium active:scale-95 transition-all duration-150" :class="cmpInfoTab === 'pros' ? 'bg-emerald-100 text-emerald-700 border-emerald-300' : 'bg-white text-slate-500 border-slate-200 hover:bg-slate-50'">✅ 优点</button>
                <button @click="setCmpInfoTab('cons')" class="px-2 py-1 rounded-md border text-[11px] font-medium active:scale-95 transition-all duration-150" :class="cmpInfoTab === 'cons' ? 'bg-red-100 text-red-700 border-red-300' : 'bg-white text-slate-500 border-slate-200 hover:bg-slate-50'">❌ 缺点</button>
                <button @click="setCmpInfoTab('when')" class="px-2 py-1 rounded-md border text-[11px] font-medium active:scale-95 transition-all duration-150" :class="cmpInfoTab === 'when' ? 'bg-blue-100 text-blue-700 border-blue-300' : 'bg-white text-slate-500 border-slate-200 hover:bg-slate-50'">🎯 适用</button>
              </div>
              <ul class="space-y-1">
                <li v-for="(item, i) in cmpInfoItems" :key="i" class="flex items-start gap-1">
                  <span class="mt-0.5 text-cyan-500">▸</span><span>{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="bg-slate-900 rounded-xl p-3 h-44 overflow-y-auto font-mono text-xs leading-relaxed">
              <p v-if="cmpLogs.length === 0" class="text-slate-500">点击「播放一次交互」查看 {{ archDef.title }} 路径…</p>
              <p v-for="(line, i) in cmpLogs" :key="i" :class="i === cmpLogs.length - 1 ? 'text-cyan-300' : 'text-slate-300'">{{ i + 1 }}. {{ line }}</p>
            </div>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>切换架构时留意「模型更新后谁负责刷新 View」：
          MVC 是 Model 直接通知 View（第三条虚线）；MVP 是 Model 把数据返回给 Presenter，再由 Presenter 调 View 接口（多一跳）；MVVM 是 Model 数据进入 ViewModel 后，响应式系统自动更新 View（绑定链自动完成）。
          多出的那一跳就是 Presenter/MVVM 样板代码的来源，也是可测试性的代价与收益所在。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>播放时注意箭头是否发光。MVC 的「观察者通知」是虚线——不是调用，而是发布/订阅；MVP 全是实线调用——每一步都要 Presenter 显式写代码；
          MVVM 的 View↔ViewModel 是双向实线——输入与展示都由绑定自动完成。箭头方向与线型，就是三种架构最直观的差别。</p>
        </aside>
      </section>

      <!-- 9. 实现代码 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实现代码：同一个计数器，三种写法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用 TypeScript 分别实现 MVC、MVP、MVVM（Vue 3 响应式版本），再给出 Go 分层 MVC 与 Godot C# 的 ViewModel 示例。对比三段 TS 代码，最容易看出三者的差异：<strong>Model 几乎不变，变的是 View 与 Model 之间那层怎么连</strong>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">① MVC：Model 观察者通知 + View 主动读取 + Controller 转发事件</h3>
        <div class="mb-4">
          <Code language="ts" :code="mvcCode" title="mvc-counter.ts" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">② MVP：View 接口被动渲染 + Presenter 唯一中介</h3>
        <div class="mb-4">
          <Code language="ts" :code="mvpCode" title="mvp-counter.ts" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">③ MVVM：Vue 3 响应式 ViewModel + 双向绑定</h3>
        <div class="mb-4">
          <Code language="ts" :code="mvvmCode" title="mvvm-counter.ts" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>MVVM 示例中的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useCounterViewModel</code> 就是组合式函数（自定义 Hook）。
          View 只做 <code class="bg-purple-100 px-1 rounded text-xs font-mono">@click="increment"</code> 和插值展示；<code class="bg-purple-100 px-1 rounded text-xs font-mono">v-model</code> 把输入双向绑到 <code class="bg-purple-100 px-1 rounded text-xs font-mono">count</code>；
          React 里可以用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useState + 自定义 Hook</code> 写出等价结构，但数据流要保持单向（setState 更新，不在 render 里变异）。</p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">④ 后端 · Go：Controller–Service–Repository 与两种 View</h3>
        <div class="mb-4">
          <Code language="go" :code="goMvcCode" title="counter_mvc.go" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">CounterService</code> 在这里只是简单转发，真实项目中它才是业务核心：
          <code class="bg-teal-100 px-1 rounded text-xs font-mono">handler</code> 只做参数解析/鉴权/状态码，<code class="bg-teal-100 px-1 rounded text-xs font-mono">service</code> 做校验与事务，<code class="bg-teal-100 px-1 rounded text-xs font-mono">repository</code> 管 SQL。
          <strong>API 模式下没有服务端 View</strong>：JSON 就是 View 的输入数据，前端组件才是真正的 View——但 MVC 的边界在服务端依然成立。</p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⑤ 游戏 · Godot + C#：UI 节点与数据分离</h3>
        <div class="mb-4">
          <Code language="csharp" :code="godotCode" title="HudViewModel.cs" />
        </div>
        <p class="text-slate-600 leading-relaxed text-sm">
          要点：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerStats</code> 不继承 Node，可在纯 C# 测试里直接实例化；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HudViewModel</code> 用 C# event 通知变化，不引用任何控件；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HudView</code> 只负责把事件参数写进 Label 和 ProgressBar。多一个背包面板时，它可以复用同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerStats</code> 与 ViewModel，而不必复制规则。
        </p>
      </section>

      <!-- 10. 常见错误与选型指南 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与选型指南
        </h2>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：View 直接操作 Model。</strong><br/>
          MVC 里 View 可以「读」Model，但「写」应当经 Controller；MVP / MVVM 中 View 根本不该认识 Model。
          一旦按钮回调里出现 <code class="bg-amber-100 px-1 rounded text-xs font-mono">model.count++</code> 或直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">fetch</code> 后改数据，中介层就被架空了，测试与复用都会崩坏。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：Vue 响应式边界踩坑。</strong><br/>
          解构 <code class="bg-amber-100 px-1 rounded text-xs font-mono">const { count } = reactive(...)</code> 会丢失响应性（要用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">toRefs</code>）；直接修改 props；在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">computed</code> 里发请求或改状态；
          用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">watch</code> 在两个字段之间来回写导致循环更新。这些都会让「ViewModel 自动同步」变成玄学。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：Presenter / ViewModel 持有 View 或控件。</strong><br/>
          Presenter 只应依赖 View 接口（不是具体控件类）；ViewModel 不应持有 View 引用，更不该直接操作 DOM/节点。
          否则单测就得模拟整个界面，MVP/MVVM 最大的收益（可测试性）也就没了。</p>
        </aside>
        <p class="text-sm text-slate-500 mb-4">具体选型速查见第 6 节「三者选型对比」：按场景给出首选架构、备选组合与判断理由。</p>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>面试与代码评审中，说清「谁负责改数据、谁负责通知界面」比背全称更有价值。
          架构模式是手段：能让业务更好测、界面更好改、bug 更好查，它就是对的；妨碍团队协作的抽象，就是过度设计。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          MVC、MVP、MVVM 共享同一核心：<strong>数据（Model）与界面（View）分离</strong>。三者的演进围绕「中间层是谁」与「View 如何获得最新数据」展开：
          MVC 让 View 通过观察者直接观察 Model；MVP 用 Presenter 把 View 与 Model 彻底隔开，View 只被动等调用；MVVM 用带响应式能力的 ViewModel 和双向绑定，把手工同步交给框架。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Model</strong>：数据 + 业务 + 持久化，不感知界面；<strong>View</strong>：只渲染与转发事件，保持「哑」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Controller</strong>（MVC）转发输入改 Model，View 观察 Model；<strong>Presenter</strong>（MVP）是唯一中介，View 通过接口被动刷新；<strong>ViewModel</strong>（MVVM）暴露可观察状态，View 与之双向绑定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据流</strong>：MVC 输入单向 + 观察者通知；MVP 手动双向协调；MVVM 绑定双向；React/Flux 严格单向数据流。表单可用双向，业务状态尽量单向。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>落地</strong>：Vue ≈ MVVM（模板 / ref / computed / Pinia）；Go 后端 handler–service–repository 分层，View 是模板或 JSON；Godot+C# 用 Control 节点（View）+ 状态对象（ViewModel）+ 纯数据类（Model）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型</strong>：看平台框架、界面复杂度与测试要求；小页面保持简单，大界面保持边界。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            回到餐厅：MVC 是顾客看菜单、服务员传单、厨房出餐按铃（观察者）；MVP 是服务员全程传话、顾客只听服务员的；MVVM 是自助点餐屏与后厨系统实时同步。
            下次写界面时问自己一句：<strong>「谁在传话？菜好了怎么通知顾客？」</strong>——答案会告诉你正在用哪种架构，以及该不该调整。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'InterceptorFilter'" text="← 上一节：拦截过滤器模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <span></span>
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'
import { Code, Nav, Link } from 'components'

// ========== 目录 ==========
const navList = [
  { id: "sec-1", name: "概念与演进" },
  { id: "sec-2", name: "结构与角色边界" },
  { id: "sec-3", name: "数据流向：单向与双向" },
  { id: "sec-4", name: "三种架构对比" },
  { id: "sec-5", name: "详细适用场景" },
  { id: "sec-6", name: "三者选型对比" },
  { id: "sec-7", name: "动画一：MVC 数据流" },
  { id: "sec-8", name: "动画二：三种架构对比" },
  { id: "sec-9", name: "实现代码" },
  { id: "sec-10", name: "常见错误与选型指南" },
  { id: "sec-11", name: "小结" },
]
// ========== 示意图文本 ==========
const evolutionDiagram = `1979 Smalltalk MVC ──► 1990s Taligent MVP ──► 2005 Microsoft WPF MVVM
        │                       │                       │
 View 观察 Model          View 与 Model 解耦        View ↔ ViewModel 双向绑定
 Controller 处理输入      Presenter 当唯一中介      ViewModel 暴露可观察状态

共同目标：把「数据 / 界面 / 交互」拆开，让每一层只关心自己
演进动力：让 View 更好测、耦合更低、同步更自动`

const structureDiagram = `MVC    View ◄──观察者── Model ◄──调用── Controller ◄──事件── View
       (View 直接读取 Model 字段)

MVP    View ◄──接口── Presenter ◄──调用── Model
       (View 只认识 Presenter 接口，Model 完全不认识 View)

MVVM   View ◄──双向绑定── ViewModel ◄──数据── Model
       (ViewModel 不持有 View 引用，靠响应式系统同步)`

const flowDiagram = `单向数据流（MVC / React + Flux）
用户输入 ──► Controller / Action ──► 更新 Model / Store ──► 重新渲染 View
（数据永远沿一个方向流动，状态变更可追踪）

双向绑定（MVVM）
View ── v-model / 绑定写入 ──► ViewModel ──► Model
View ◄── 依赖追踪 / 自动更新 ── ViewModel ◄── Model 变更
（输入与展示自动同步，代码更少，但状态来源需要约束）`

// ========== 代码示例 ==========
const mvcCode = `// ========== Model：数据 + 业务规则 + 观察者通知 ==========
type Listener = () => void

class CounterModel {
  private count = 0
  private listeners: Listener[] = []

  getCount(): number { return this.count }
  subscribe(fn: Listener): void { this.listeners.push(fn) }
  private notify(): void { this.listeners.forEach((fn) => fn()) }

  increment(): void {
    this.count += 1
    this.notify() // 数据变更后通知所有观察者（View）
  }
}

// ========== View：只负责渲染，把用户操作交给 Controller ==========
interface CounterView {
  render(count: number): void
  onIncrement(handler: () => void): void
}

class TextView implements CounterView {
  private handler: () => void = () => {}
  private output = ''

  render(count: number): void {
    this.output = 'count = ' + count
    console.log('[View] ' + this.output)
  }
  onIncrement(handler: () => void): void {
    this.handler = handler // 真实 DOM 里绑定到 button.addEventListener('click', handler)
  }
  click(): void { this.handler() } // 模拟用户点击
}
// ========== Controller：接收用户事件并调用 Model ==========
class CounterController {
  constructor(private model: CounterModel, private view: CounterView) {
    this.view.onIncrement(() => this.increment())
    this.model.subscribe(() => this.view.render(this.model.getCount()))
  }
  increment(): void {
    this.model.increment() // View 不直接改 Model，统一经 Controller
  }
}
const model = new CounterModel()
const view = new TextView()
new CounterController(model, view)

view.render(model.getCount()) // 输出: [View] count = 0
view.click() // 输出: [View] count = 1
view.click() // 输出: [View] count = 2`
const mvpCode = `// ========== Model：纯数据与规则 ==========
class CounterModel {
  private count = 0
  getCount(): number { return this.count }
  increment(): number {
    this.count += 1
    return this.count
  }
}
// ========== View 接口：被动、只暴露给 Presenter 调用 ==========
interface CounterView {
  renderCount(text: string): void
  bindIncrement(handler: () => void): void
}

class DomCounterView implements CounterView {
  private clickHandler: () => void = () => {}
  renderCount(text: string): void { console.log('[View] 显示: ' + text) }
  bindIncrement(handler: () => void): void {
    this.clickHandler = handler // 真实 DOM: button.onclick = handler
  }
  simulateClick(): void { this.clickHandler() }
}
// ========== Presenter：View 与 Model 之间唯一的中介 ==========
class CounterPresenter {
  constructor(private view: CounterView, private model: CounterModel) {
    this.view.bindIncrement(() => this.onIncrement())
  }
  // 首次展示：从 Model 取数据，格式化成字符串交给 View
  init(): void {
    this.view.renderCount('count = ' + this.model.getCount())
  }
  onIncrement(): void {
    const next = this.model.increment()
    this.view.renderCount('count = ' + next) // 由 Presenter 主动推给 View
  }
}
const mvpView = new DomCounterView()
const presenter = new CounterPresenter(mvpView, new CounterModel())
presenter.init() // 输出: [View] 显示: count = 0
mvpView.simulateClick() // 输出: [View] 显示: count = 1
mvpView.simulateClick() // 输出: [View] 显示: count = 2
// Presenter 只依赖 CounterView 接口 → 单测时传入假 View 即可`
const mvvmCode = `import { ref, computed, watch } from 'vue'
// ========== Model：数据与持久化，不感知任何 View ==========
class CounterRepository {
  private value = 0
  load(): number { return this.value }
  save(v: number): void { this.value = v } // 实际项目里是接口调用 / localStorage
}
// ========== ViewModel：响应式状态 + 命令，供 View 绑定 ==========
function useCounterViewModel(repo: CounterRepository) {
  const count = ref(repo.load()) // 可观察状态
  const double = computed(() => count.value * 2) // 派生状态，自动追踪 count

  function increment(): void {
    count.value += 1 // 改 ViewModel 状态 → 依赖它的 View 自动更新
    repo.save(count.value)
  }
  function setFromInput(v: number): void {
    count.value = v // v-model 双向绑定：View 输入直接写回状态
  }
  // 反向同步示例：ViewModel 状态变化时同步副作用
  watch(count, (v) => console.log('[VM] count 变化 →', v))

  return { count, double, increment, setFromInput }
}
const repo = new CounterRepository()
const vm = useCounterViewModel(repo)
console.log(vm.count.value, vm.double.value) // 输出: 0 0
vm.increment() // 输出: [VM] count 变化 → 1
console.log(vm.count.value, vm.double.value) // 输出: 1 2
vm.setFromInput(10) // 输出: [VM] count 变化 → 10
console.log(vm.count.value, vm.double.value) // 输出: 10 20
// ========== View（Vue 模板）：只声明绑定，不写业务 ==========
// <button @click="increment">+1</button>
// <span>{{ count }} / {{ double }}</span>
// <input type="number" v-model.number="count" />

// React 等价心智：const [count, setCount] = useState(0)
// const double = count * 2；按钮 onClick={() => setCount(count + 1)}
// 保持单向数据流，不在 render 中直接修改状态`

const goMvcCode = `package main
import (
	"encoding/json"
	"html/template"
	"net/http"
	"strconv"
)
// ========== Model：领域数据 + 业务规则 ==========
type Counter struct{ Count int }
func (c *Counter) Increment() int {
	c.Count++
	return c.Count
}
type CounterService struct{ store *Counter }
func (s *CounterService) Increment() int { return s.store.Increment() }
func (s *CounterService) Current() int   { return s.store.Count }
// ========== Controller：解析请求 → 调 Model → 选择 View ==========
type CounterController struct{ svc *CounterService }
// 传统 MVC：Controller 渲染服务端模板（View = HTML）
func (c *CounterController) PageView(tpl *template.Template) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		if r.Method == http.MethodPost {
			c.svc.Increment()
			http.Redirect(w, r, "/page", http.StatusSeeOther)
			return
		}
		data := struct{ Count, Double int }{c.svc.Current(), c.svc.Current() * 2}
		_ = tpl.Execute(w, data) // View 只负责把 Model 数据渲染成 HTML
	}
}
// 前后端分离：Controller 只返回 JSON（View = 前端组件）
func (c *CounterController) APIPost(w http.ResponseWriter, r *http.Request) {
	step, err := strconv.Atoi(r.URL.Query().Get("step"))
	if err != nil || step <= 0 {
		http.Error(w, "bad step", http.StatusBadRequest)
		return
	}
	for i := 0; i < step; i++ {
		c.svc.Increment()
	}
	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(map[string]int{
		"code": 0, "count": c.svc.Current(),
	})
}
const pageTpl = template.Must(template.New("counter").Parse(
	"<h1>count = {{.Count}}</h1><p>double = {{.Double}}</p>"))
func main() {
	ctrl := &CounterController{svc: &CounterService{store: &Counter{}}}
	http.HandleFunc("/page", ctrl.PageView(pageTpl))
	http.HandleFunc("/api/counter", ctrl.APIPost)
	_ = http.ListenAndServe(":8080", nil)
}`
const godotCode = `using Godot;
using System;
// ========== Model：纯数据 + 规则，不继承 Node，可独立单测 ==========
public class PlayerStats
{
    public int Hp { get; private set; } = 100;
    public int MaxHp { get; private set; } = 100;
    public void Heal(int amount) => Hp = Math.Min(MaxHp, Hp + amount);
    public void TakeDamage(int amount) => Hp = Math.Max(0, Hp - amount);
}
// ========== ViewModel：把 Model 转成 UI 所需文本与比例，不引用控件 ==========
public class HudViewModel
{
    private readonly PlayerStats stats;
    public event Action<string, float> OnHudChanged;

    public HudViewModel(PlayerStats stats) { this.stats = stats; }

    public void Refresh()
    {
        var text = "HP " + stats.Hp + " / " + stats.MaxHp;
        var ratio = (float)stats.Hp / stats.MaxHp;
        OnHudChanged?.Invoke(text, ratio); // 通知订阅的 View 刷新
    }
    public void Damage(int amount)
    {
        stats.TakeDamage(amount); // View → ViewModel → Model
        Refresh();                // Model 变化后通知 View
    }
}
// ========== View：只绑定与渲染，不写数值规则 ==========
public partial class HudView : Control
{
    [Export] public Label HpLabel;
    [Export] public ProgressBar HpBar;
    private HudViewModel viewModel;

    public override void _Ready()
    {
        viewModel = new HudViewModel(new PlayerStats());
        viewModel.OnHudChanged += Render;
        viewModel.Refresh();
    }
    public override void _ExitTree()
    {
        if (viewModel != null) viewModel.OnHudChanged -= Render; // 防止信号泄漏
    }
    public void _on_damage_button_pressed()
    {
        viewModel.Damage(10); // 按钮只转交命令，不直接改数据
    }
    private void Render(string text, float ratio)
    {
        HpLabel.Text = text;
        HpBar.Value = ratio * 100;
    }
}`
// ========== 动画一：MVC 数据流 ==========
interface McStep { node: string; edge: string; count: number; status: string; log: string; delay: number }

const mcNodes = [
  { id: 'view', title: 'View 视图', icon: '🖥️', sub: '按钮 + 显示 count', x: 310, y: 50 },
  { id: 'controller', title: 'Controller', icon: '🎮', sub: '接收事件、调 Model', x: 115, y: 270 },
  { id: 'model', title: 'Model', icon: '📦', sub: '数据 + 业务规则', x: 505, y: 270 },
]
const mcMode = ref<'input' | 'model'>('input')
const mcNode = ref('')
const mcEdge = ref('')
const mcCount = ref(0)
const mcStatus = ref('等待开始')
const mcRunning = ref(false)
const mcLogs = ref<string[]>([])
let mcTimers: number[] = []

const mcViewText = computed(() => 'count = ' + mcCount.value)

function mcNodeClass(id: string): string {
  const base = 'w-[150px] rounded-xl border-2 p-3 text-center shadow-sm transition-all duration-500 '
  if (id === 'view') return base + (mcNode.value === 'view' ? 'border-cyan-400 bg-cyan-50 ring-4 ring-cyan-100 scale-105' : 'border-cyan-200 bg-white')
  if (id === 'controller') return base + (mcNode.value === 'controller' ? 'border-amber-400 bg-amber-50 ring-4 ring-amber-100 scale-105' : 'border-amber-200 bg-white')
  return base + (mcNode.value === 'model' ? 'border-emerald-400 bg-emerald-50 ring-4 ring-emerald-100 scale-105' : 'border-emerald-200 bg-white')
}

const mcEdges = computed(() => {
  const base = [
    { id: 'vc', x1: 258, y1: 108, x2: 167, y2: 212, label: '① 用户事件', lx: 192, ly: 146 },
    { id: 'cm', x1: 193, y1: 270, x2: 427, y2: 270, label: '② 调用 Model', lx: 310, ly: 248 },
    { id: 'mv', x1: 453, y1: 212, x2: 362, y2: 108, label: '③ 通知刷新（观察者）', lx: 432, ly: 142, dashed: true },
  ]
  return base.map((e) => {
    const active = mcEdge.value === e.id
    const isNotify = e.id === 'mv'
    return {
      ...e,
      stroke: active ? (isNotify ? '#10b981' : '#06b6d4') : '#cbd5e1',
      width: active ? 5 : 2.5,
      marker: active ? (isNotify ? 'url(#mcArrowGreen)' : 'url(#mcArrowCyan)') : 'url(#mcArrowGray)',
    }
  })
})

function buildMcSteps(mode: 'input' | 'model'): McStep[] {
  if (mode === 'input') {
    return [
      { node: 'view', edge: '', count: 0, status: '用户点击 View 上的「+1」按钮', log: '🖱️ View: 用户点击 +1 按钮，触发事件（View 不直接改 Model）', delay: 700 },
      { node: 'controller', edge: 'vc', count: 0, status: 'Controller 收到事件，调用 model.increment()', log: '🎮 Controller: 收到 onClick 事件 → 调用 model.increment()', delay: 800 },
      { node: 'model', edge: 'cm', count: 1, status: 'Model 将 count 从 0 更新为 1，并通知观察者', log: '📦 Model: count 0 → 1；notify() 通知所有观察者', delay: 850 },
      { node: 'view', edge: 'mv', count: 1, status: 'View 收到通知，重新渲染显示 count = 1', log: '👁️ View: 观察者收到 notify → 刷新界面 count = 1', delay: 800 },
    ]
  }
  return [
    { node: 'model', edge: '', count: 2, status: '定时器 / 服务器推送到达：Model 单方面更新 count 0 → 2', log: '📦 Model: 异步数据到达（定时器 / WebSocket 推送），count 0 → 2，不经过 Controller', delay: 900 },
    { node: 'view', edge: 'mv', count: 2, status: 'Model 自动通知 View：无需用户操作，界面刷新为 2', log: '👁️ View: 观察 Model 变化，自动重绘 count = 2（Controller 全程未参与）', delay: 850 },
  ]
}
function clearMcTimers() { mcTimers.forEach((t) => clearTimeout(t)); mcTimers = [] }
function resetMc() {
  clearMcTimers()
  mcRunning.value = false
  mcNode.value = ''
  mcEdge.value = ''
  mcCount.value = 0
  mcStatus.value = '等待开始'
  mcLogs.value = []
}
function setMcMode(mode: 'input' | 'model') {
  if (mcRunning.value) return
  mcMode.value = mode
  resetMc()
}
function playMc() {
  resetMc()
  mcRunning.value = true
  let elapsed = 0
  buildMcSteps(mcMode.value).forEach((step) => {
    mcTimers.push(window.setTimeout(() => {
      mcNode.value = step.node
      mcEdge.value = step.edge
      mcCount.value = step.count
      mcStatus.value = step.status
      mcLogs.value.push(step.log)
    }, elapsed))
    elapsed += step.delay
  })
  mcTimers.push(window.setTimeout(() => {
    mcRunning.value = false
    mcNode.value = ''
    mcEdge.value = ''
  }, elapsed + 450))
}
// ========== 动画二：MVC / MVP / MVVM 对比 ==========
type Arch = 'mvc' | 'mvp' | 'mvvm'
interface ArchNode { id: string; title: string; sub: string; icon: string; x: number; y: number }
interface ArchEdge { id: string; from: string; to: string; label: string; dashed?: boolean; offset?: number }
interface ArchFlow { node?: string; edge?: string; count: number; text: string; delay: number }
interface ArchDef {
  title: string
  alias: string
  nodes: ArchNode[]
  edges: ArchEdge[]
  flow: ArchFlow[]
  arrowNote: string
  pros: string[]
  cons: string[]
  when: string[]
}
const archDefs: Record<Arch, ArchDef> = {
  mvc: {
    title: 'MVC',
    alias: 'Model–View–Controller',
    nodes: [
      { id: 'view', title: 'View', sub: '模板 / DOM', icon: '🖥️', x: 140, y: 75 },
      { id: 'controller', title: 'Controller', sub: '接收用户输入', icon: '🎮', x: 620, y: 75 },
      { id: 'model', title: 'Model', sub: '数据 + 业务', icon: '📦', x: 380, y: 245 },
    ],
    edges: [
      { id: 'e-vc', from: 'view', to: 'controller', label: '用户事件' },
      { id: 'e-cm', from: 'controller', to: 'model', label: '调用更新' },
      { id: 'e-mv', from: 'model', to: 'view', label: '观察者通知', dashed: true },
    ],
    flow: [
      { node: 'view', count: 0, text: '🖱️ View: 用户点击「+1」（View 不直接改 Model）', delay: 700 },
      { node: 'controller', edge: 'e-vc', count: 0, text: '🎮 Controller: 收到事件 → 调用 model.increment()', delay: 750 },
      { node: 'model', edge: 'e-cm', count: 1, text: '📦 Model: count 0 → 1，notify 观察者', delay: 800 },
      { node: 'view', edge: 'e-mv', count: 1, text: '👁️ View: 观察者收到通知，刷新显示 1', delay: 750 },
    ],
    arrowNote: '三角形：View → Controller → Model；Model ──观察者(虚线)──► View（单向通知）。Model 更新后直接通知 View。',
    pros: ['结构直观、历史最久，服务端模板与小型应用通用', 'View 通过观察者与 Model 解耦，可多个视图共享同一 Model', 'Controller 只做事件转发，职责简单'],
    cons: ['View 与 Model 仍有直接联系，测试 View 需连带 Model', '界面复杂时 Controller 容易膨胀，观察者多了难追踪', 'View 直接读 Model 字段，字段变更影响多个 View'],
    when: ['快速搭建原型或小型 CRUD', '服务端模板渲染：Go html/template、Django、Rails'],
  },
  mvp: {
    title: 'MVP',
    alias: 'Model–View–Presenter',
    nodes: [
      { id: 'view', title: 'View', sub: '被动界面', icon: '🖥️', x: 110, y: 170 },
      { id: 'presenter', title: 'Presenter', sub: '唯一中介', icon: '🎯', x: 380, y: 170 },
      { id: 'model', title: 'Model', sub: '数据 + 业务', icon: '📦', x: 650, y: 170 },
    ],
    edges: [
      { id: 'e-vp', from: 'view', to: 'presenter', label: '事件转交', offset: 26 },
      { id: 'e-pv', from: 'presenter', to: 'view', label: '更新视图', offset: 26 },
      { id: 'e-pm', from: 'presenter', to: 'model', label: '调用 Model', offset: 26 },
      { id: 'e-mp', from: 'model', to: 'presenter', label: '返回数据', offset: 26 },
    ],
    flow: [
      { node: 'view', edge: 'e-vp', count: 0, text: '🖱️ View: 点击 +1 → 调用 presenter.onIncrement()', delay: 700 },
      { node: 'presenter', edge: 'e-pm', count: 0, text: '🎯 Presenter: 收到事件 → 调用 model.increment()', delay: 750 },
      { node: 'model', edge: 'e-mp', count: 1, text: '📦 Model: count 0 → 1，把结果返回 Presenter', delay: 800 },
      { node: 'presenter', edge: 'e-pv', count: 1, text: '🎯 Presenter: 调用 view.renderCount(\'count = 1\')', delay: 750 },
      { node: 'view', count: 1, text: '🖥️ View: 被动刷新显示 1（View 从不认识 Model）', delay: 700 },
    ],
    arrowNote: '直线：View ⇄ Presenter ⇄ Model。View 与 Model 之间没有任何连线；所有调用都经过 Presenter 转交。',
    pros: ['View 与 Model 完全隔离，View 只依赖 Presenter 定义的接口', 'View 是被动的，Presenter 可脱离界面完整单测', '适合复杂表单、桌面与移动端 UI'],
    cons: ['Presenter 要手写大量 View 接口方法，样板代码多', 'View 接口一多，改界面时 Presenter 也要跟着改', '数据绑定需手动同步，不如 MVVM 省事'],
    when: ['UI 逻辑复杂、要求高可测性的客户端', '缺少数据绑定能力的框架：原生 Android、Swing、Unity 部分 UI'],
  },
  mvvm: {
    title: 'MVVM',
    alias: 'Model–View–ViewModel',
    nodes: [
      { id: 'view', title: 'View', sub: '模板 + 双向绑定', icon: '🖥️', x: 110, y: 170 },
      { id: 'viewmodel', title: 'ViewModel', sub: '响应式状态 + 命令', icon: '🧠', x: 380, y: 170 },
      { id: 'model', title: 'Model', sub: '数据 / API / Store', icon: '📦', x: 650, y: 170 },
    ],
    edges: [
      { id: 'e-vv', from: 'view', to: 'viewmodel', label: 'v-model 输入', offset: 26 },
      { id: 'e-vv2', from: 'viewmodel', to: 'view', label: '响应式更新', offset: 26 },
      { id: 'e-vm', from: 'viewmodel', to: 'model', label: '调用服务', offset: 26 },
      { id: 'e-mv', from: 'model', to: 'viewmodel', label: '数据变更', offset: 26 },
    ],
    flow: [
      { node: 'view', edge: 'e-vv', count: 0, text: '🖱️ View: 点击 +1 → 调用 ViewModel.increment()', delay: 700 },
      { node: 'viewmodel', edge: 'e-vm', count: 0, text: '🧠 ViewModel: 调用 Model 保存，等待数据', delay: 750 },
      { node: 'model', edge: 'e-mv', count: 1, text: '📦 Model: count 0 → 1，把新数据返回 ViewModel', delay: 800 },
      { node: 'viewmodel', edge: 'e-vv2', count: 1, text: '🧠 ViewModel: count.value = 1（可观察状态变更）', delay: 750 },
      { node: 'view', count: 1, text: '🖥️ View: 绑定自动更新显示 1（无需手动操作 DOM）', delay: 700 },
    ],
    arrowNote: '直线 + 双向：View ⇄ ViewModel（绑定双向同步），ViewModel → Model 调用，Model 变更回流 ViewModel。',
    pros: ['双向绑定省去手动同步，代码量少', 'ViewModel 不持有 View 引用，易于单元测试', '与 Vue / WPF / Avalonia 等响应式框架天然契合'],
    cons: ['双向绑定让数据流方向不透明，复杂状态难追踪', '响应式系统有学习成本，调试依赖追踪不直观', '滥用 watch 副作用会造成循环更新'],
    when: ['表单 / 管理后台等交互密集场景：Vue 3、WPF、Avalonia', '多视图绑定同一份状态，需要自动同步'],
  },
}
const archTabs: { key: Arch; label: string }[] = [
  { key: 'mvc', label: '① MVC' },
  { key: 'mvp', label: '② MVP' },
  { key: 'mvvm', label: '③ MVVM' },
]
const arch = ref<Arch>('mvc')
const cmpInfoTab = ref<'pros' | 'cons' | 'when'>('pros')
const cmpActiveNode = ref('')
const cmpEdge = ref('')
const cmpCount = ref(0)
const cmpStatus = ref('等待开始')
const cmpRunning = ref(false)
const cmpLogs = ref<string[]>([])
let cmpTimers: number[] = []

const archDef = computed(() => archDefs[arch.value])
const cmpInfoItems = computed(() => {
  const d = archDef.value
  if (cmpInfoTab.value === 'pros') return d.pros
  if (cmpInfoTab.value === 'cons') return d.cons
  return d.when
})

const cmpGeometry = computed(() => {
  const map = new Map(archDef.value.nodes.map((n) => [n.id, n]))
  return archDef.value.edges.map((e) => {
    const a = map.get(e.from)!
    const b = map.get(e.to)!
    const dx = b.x - a.x
    const dy = b.y - a.y
    const len = Math.hypot(dx, dy) || 1
    const ux = dx / len
    const uy = dy / len
    const px = -uy
    const py = ux
    const off = e.offset || 0
    const trim = 84
    const x1 = a.x + ux * trim + px * off
    const y1 = a.y + uy * trim + py * off
    const x2 = b.x - ux * trim + px * off
    const y2 = b.y - uy * trim + py * off
    let lx = (x1 + x2) / 2
    let ly = (y1 + y2) / 2
    if (off === 0) {
      if (Math.abs(uy) < 0.2) ly -= 16
      else { lx += px * 16; ly += py * 16 }
    }
    return { ...e, x1, y1, x2, y2, lx, ly }
  })
})

const cmpEdges = computed(() => cmpGeometry.value.map((e) => {
  const active = cmpEdge.value === e.id
  return {
    ...e,
    stroke: active ? '#06b6d4' : (e.dashed ? '#94a3b8' : '#cbd5e1'),
    width: active ? 5 : 2.5,
    marker: active ? 'url(#cmpArrowCyan)' : 'url(#cmpArrowGray)',
  }
}))

function cmpNodeClass(id: string): string {
  const base = 'w-[150px] rounded-xl border-2 p-3 text-center shadow-sm transition-all duration-500 '
  return base + (cmpActiveNode.value === id ? 'border-cyan-400 bg-cyan-50 ring-4 ring-cyan-100 scale-105' : 'border-slate-200 bg-white')
}

function clearCmpTimers() { cmpTimers.forEach((t) => clearTimeout(t)); cmpTimers = [] }
function resetCmp() {
  clearCmpTimers()
  cmpRunning.value = false
  cmpActiveNode.value = ''
  cmpEdge.value = ''
  cmpCount.value = 0
  cmpStatus.value = '等待开始'
  cmpLogs.value = []
}
function setArch(key: Arch) {
  if (cmpRunning.value) return
  arch.value = key
  resetCmp()
}
function setCmpInfoTab(tab: 'pros' | 'cons' | 'when') { cmpInfoTab.value = tab }
function playCmp() {
  resetCmp()
  cmpRunning.value = true
  let elapsed = 0
  archDefs[arch.value].flow.forEach((step) => {
    cmpTimers.push(window.setTimeout(() => {
      cmpActiveNode.value = step.node || ''
      cmpEdge.value = step.edge || ''
      cmpCount.value = step.count
      cmpStatus.value = step.text
      cmpLogs.value.push(step.text)
    }, elapsed))
    elapsed += step.delay
  })
  cmpTimers.push(window.setTimeout(() => {
    cmpRunning.value = false
    cmpActiveNode.value = ''
    cmpEdge.value = ''
  }, elapsed + 450))
}

onUnmounted(() => {
  clearMcTimers()
  clearCmpTimers()
})
</script>

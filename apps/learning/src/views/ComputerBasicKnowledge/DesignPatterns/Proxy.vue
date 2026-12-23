<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">代理模式 Proxy</h1>
          <p class="text-sm text-slate-500 mt-1">为其他对象提供替身以控制访问：延迟加载、权限校验、缓存加速、远程调用</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">结构型模式</span>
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
          <strong>代理模式（Proxy Pattern）</strong>是一种结构型设计模式：为其他对象提供一种<strong>代理（替身）以控制对这个对象的访问</strong>。
          代理对象与真实对象（RealSubject）实现<strong>同一个接口</strong>，客户端面向接口编程，看起来像在直接调用真实对象；实际上请求先经过代理，代理可以在<strong>转发之前</strong>或<strong>转发之后</strong>加入控制逻辑——权限校验、缓存命中、延迟创建、远程转发、引用计数、日志审计等。
        </p>

        <div class="mb-4">
          <Code language="text" :code="proxyOverviewDiagram" title="🧭 代理模式一图看懂" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">它解决的核心问题</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象创建/加载太贵</strong>：报表引擎、大图、大场景，启动时初始化既慢又可能用不上——用<strong>虚拟代理</strong>延迟到首次使用再创建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>访问需要管控</strong>：不是谁都能删文档、调管理接口——用<strong>保护代理</strong>在转发前鉴权，拒绝时根本不触碰真实对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重复请求太昂贵</strong>：同一份数据被反复查询——用<strong>缓存代理</strong>返回上次结果，命中路径连真实对象都不碰。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象在别处</strong>：服务端、另一台机器、另一个进程——用<strong>远程代理</strong>（Stub）伪装成本地对象，内部负责序列化与网络传输。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生命周期需要托管</strong>：多个使用方共享昂贵对象，没人用了才能释放——用<strong>智能引用代理</strong>做引用计数，归零时自动关闭。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            代理就像<strong>明星的经纪人</strong>：想找明星拍广告必须先过经纪人——档期不合直接拒绝（保护代理）、已有素材先给素材（缓存代理）、明星忙不过来排到以后（虚拟代理）、外地活动由本地助理对接（远程代理）。客户接触到的始终是统一入口「经纪人」，不需要知道明星此刻在干嘛。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端天天在和代理打交道：Vue 3 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">reactive()</code> 用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">new Proxy()</code> 拦截读写以收集依赖/触发更新；Axios 拦截器在请求前后统一加 Token、处理错误；<code class="bg-purple-100 px-1 rounded text-xs font-mono">loading="lazy"</code> 与 <code class="bg-purple-100 px-1 rounded text-xs font-mono">IntersectionObserver</code> 做的图片懒加载也是虚拟代理思想。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">httputil.ReverseProxy</code> 就是现成的远程代理：请求打到本机网关，代理负责鉴权、改写路径、转发到真实后端并带回响应。基于 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 的中间件 <code class="bg-teal-100 px-1 rounded text-xs font-mono">logging(auth(rateLimit(handler)))</code> 与「转发前后插入控制逻辑」是同一个思想。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>代理模式的判断口诀只有三句：<strong>① 和真实对象实现同一个接口；② 内部持有真实对象（或能创建它）；③ 请求先到代理，由代理决定放行、拦截、延迟或直接返回。</strong>少了第③点、只是单纯转发，通常只是多余的包装层。</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          代理模式的结构非常简洁：一个抽象主题、一个真实主题、一个代理，加上调用它们的客户端。关键在于 <strong>Proxy 和 RealSubject 实现同一个 Subject 接口</strong>，Client 才能在两者之间无感切换，代理才能真正「伪装」成真实对象。
        </p>

        <div class="mb-4">
          <Code language="text" :code="proxyStructureDiagram" title="🏛️ 类图（文字版）" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本页例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Subject（抽象主题）</td><td class="px-4 py-2 border border-slate-200">定义真实对象和代理的公共接口，客户端只依赖它</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Image</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReportProvider</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">DocumentService</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">RealSubject（真实主题）</td><td class="px-4 py-2 border border-slate-200">真正执行业务逻辑的对象，通常昂贵、敏感或位于远端</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RealImage</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">HeavyReportProvider</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Proxy（代理）</td><td class="px-4 py-2 border border-slate-200">实现同一接口，持有/创建真实对象，转发前后加访问控制逻辑</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ProxyImage</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">CacheProxy</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ShieldProxy</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Client（客户端）</td><td class="px-4 py-2 border border-slate-200">通过 Subject 接口使用代理，不知道也不关心背后是谁</td><td class="px-4 py-2 border border-slate-200">页面代码 / Controller / 游戏角色逻辑</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">代理的五种常见形态</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心目的</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">虚拟代理 Virtual</td><td class="px-4 py-2 border border-slate-200">延迟创建/加载昂贵对象</td><td class="px-4 py-2 border border-slate-200">留空引用，首次调用时再 new/load，之后复用</td><td class="px-4 py-2 border border-slate-200">懒加载图片、报表、大场景、ORM 延迟加载</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">保护代理 Protection</td><td class="px-4 py-2 border border-slate-200">按调用者身份控制访问</td><td class="px-4 py-2 border border-slate-200">转发前检查角色/权限，不满足直接拒绝</td><td class="px-4 py-2 border border-slate-200">只读文档、管理接口、路由守卫、网关鉴权</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">缓存代理 Cache</td><td class="px-4 py-2 border border-slate-200">复用昂贵调用的结果</td><td class="px-4 py-2 border border-slate-200">以参数为 key 存结果，命中直接返回</td><td class="px-4 py-2 border border-slate-200">API 响应缓存、ORM 二级缓存、CDN 边缘缓存</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">远程代理 Remote</td><td class="px-4 py-2 border border-slate-200">代表位于别处的对象</td><td class="px-4 py-2 border border-slate-200">本地方法 → 序列化 → 网络 → 反序列化</td><td class="px-4 py-2 border border-slate-200">gRPC Stub、RPC、反向代理、游戏 RemotePlayer</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">智能引用 SmartRef</td><td class="px-4 py-2 border border-slate-200">管理对象生命周期/附加操作</td><td class="px-4 py-2 border border-slate-200">引用计数、访问日志、首次访问计数、归零释放</td><td class="px-4 py-2 border border-slate-200">连接池代理、共享资源自动释放、访问审计</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：代理 ≠ 装饰器，也不是「多包一层就完事」</strong><br/>
            代理的职责是<strong>控制对真实对象的访问</strong>（让不让访问、何时创建、从哪拿结果），通常只转发给<strong>一个</strong>真实对象；如果需求是「在不改原对象的前提下叠加新功能」（加日志、加密、压缩），那是<strong>装饰者模式</strong>。结构长得很像（都实现同一接口、都持有目标），但<strong>意图</strong>不同——这是面试和 Code Review 最爱问的区别。</p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">代理模式是现实工程中出场率最高的设计模式之一。先看四领域速查表，注明<strong>何时用、何时别用、常见误用</strong>，再分别展开具体落点。</p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景域</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">🔗 前端</td><td class="px-4 py-2 border border-slate-200">Vue 3 reactive、图片懒加载、API 缓存代理、路由守卫</td><td class="px-4 py-2 border border-slate-200">统一拦截读写/请求；对象创建成本高或使用率低</td><td class="px-4 py-2 border border-slate-200">简单直连就够、无访问控制或复用诉求</td><td class="px-4 py-2 border border-slate-200">把前端保护代理当安全边界；缓存不分用户维度</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-teal-700">⚙️ 后端·Go</td><td class="px-4 py-2 border border-slate-200">ReverseProxy 网关、鉴权/限流中间件、缓存 Repository、RPC Stub</td><td class="px-4 py-2 border border-slate-200">跨切面控制（鉴权/日志/限流）；下游昂贵或不可靠</td><td class="px-4 py-2 border border-slate-200">仅一个调用点、没有复用与治理需求</td><td class="px-4 py-2 border border-slate-200">中间件顺序错导致先缓存后鉴权；代理吞掉错误</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">🎮 游戏 Godot+C#</td><td class="px-4 py-2 border border-slate-200">资源懒加载代理、无敌/护盾代理、远程玩家代理</td><td class="px-4 py-2 border border-slate-200">首帧别卡；伤害需要统一拦截；联机状态在远端</td><td class="px-4 py-2 border border-slate-200">高频热路径上为教条式抽象多层转发</td><td class="px-4 py-2 border border-slate-200">加载期间重复创建资源；护盾代理改乱真实 HP</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">🛠️ 日常工程</td><td class="px-4 py-2 border border-slate-200">Nginx/Vite 反向代理、CDN、企业网关、包镜像、柜台代办</td><td class="px-4 py-2 border border-slate-200">隐藏真实服务、统一入口、缓存与安全治理</td><td class="px-4 py-2 border border-slate-200">内网直连可解决、代理反而增加故障点</td><td class="px-4 py-2 border border-slate-200">代理层写业务逻辑；忘记透传客户端 IP/超时设置</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端：拦截「访问」而不是改「行为」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>Vue 3 响应式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reactive(obj)</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Proxy(obj, handler)</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">get</code> 收集依赖，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">set</code> 触发更新。这是<strong>语言级元编程代理</strong>，不是 GoF 的类结构代理，但「不改变原对象、拦截访问」的本质一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>图片/组件懒加载</strong>：占位图或骨架屏先上，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IntersectionObserver</code> 检测进入视口才加载真实资源；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">defineAsyncComponent</code> 也是延迟加载真实组件。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>API 缓存代理</strong>：在 service 层包一层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createCachedService(api, ttl)</code>，多个组件请求同一接口只发一次，命中缓存直接返回。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>路由守卫/权限指令</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">beforeEach</code> 进入页面前检查登录态，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v-permission</code> 渲染前拦截无权操作。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端·Go：反向代理与中间件</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">Go 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">httputil.ReverseProxy</code> 是标准库提供的远程代理。下面的例子在转发前后挂了鉴权与日志：未带 Token 的请求在网关层就被拒绝，真实后端完全收不到。</p>
        <div class="mb-4">
          <Code language="go" :code="goReverseProxyCode" title="main.go — 带鉴权的反向代理" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>缓存 Repository</strong>：定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">type UserRepo interface</code>，真实实现查数据库，外层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CachedRepo</code> 实现同一接口，key 命中即返回，业务代码无感知。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>中间件链</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 包装 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 本身就是「同一接口 + 持有真实对象 + 前后加逻辑」，与代理天然同构（更准确地说是装饰器/责任链的混合，但控制访问这一面就是保护代理）。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>RPC Stub</strong>：gRPC 生成的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserServiceClient</code> 就是远程代理，调用本地方法背后是 protobuf 序列化 + 网络调用。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 Godot + C#：懒加载与护盾代理</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>资源懒加载代理</strong>：UI 先显示占位图/占位模型；首次需要时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceLoader.LoadThreadedRequest</code> 异步加载，加载期间再次请求应<strong>复用同一个加载任务</strong>而非重复发起。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>无敌/护盾代理</strong>：角色对外只暴露 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IHealthTarget</code>，护盾代理先吸收伤害；伤害被完全吸收或处于无敌帧时，请求根本不会到达真实角色。装饰器则是「伤害先减半、再追加冰冻效果」这类增强——区别在于是否拦截访问、是否阻止到达真实对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>联机远程玩家代理</strong>：本地为每个远端玩家维护代理对象，读取位置返回最近同步快照，操作时发 RPC 给服务器，避免游戏逻辑到处写网络代码。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="godotShieldProxyCode" title="ShieldProxy.cs — 游戏中的保护代理" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🛠️ 日常工程：无处不在的「中间人」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>开发环境</strong>：Vite 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">server.proxy</code> 把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/api</code> 转发给本机 3000 端口，解决跨域并隐藏真实地址——远程代理 + 开发期保护。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>生产网关</strong>：Nginx/HAProxy/CDN 边缘节点统一入口，负责 TLS、鉴权、限流、缓存、灰度、故障转移。客户端只知道域名，不知道后面有几台真实服务器。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>公司网络代理</strong>：浏览器经过代理访问外网，代理决定放行/拦截并记录日志——保护代理 + 日志代理的现实版本。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>包管理器镜像</strong>：缓存远端包，命中直接返回（缓存代理），上游故障时仍能构建（故障转移）。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔍 和装饰器、适配器的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代理 Proxy</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">装饰器 Decorator</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适配器 Adapter</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">核心意图</td><td class="px-4 py-2 border border-slate-200">控制访问：拦截、延迟、缓存、远程</td><td class="px-4 py-2 border border-slate-200">动态叠加功能：在调用前后加行为</td><td class="px-4 py-2 border border-slate-200">转换接口：让不兼容的接口协同工作</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">接口关系</td><td class="px-4 py-2 border border-slate-200">与真实对象<strong>相同接口</strong></td><td class="px-4 py-2 border border-slate-200">与被装饰者<strong>相同接口</strong></td><td class="px-4 py-2 border border-slate-200">实现客户端期望的<strong>新接口</strong>，包装旧接口</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">是否一定转发</td><td class="px-4 py-2 border border-slate-200">不一定：可拦截、缓存命中直接返回或延迟创建</td><td class="px-4 py-2 border border-slate-200">一定转发，且前后加逻辑</td><td class="px-4 py-2 border border-slate-200">一定转发，并做参数/返回值转换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">持有对象数</td><td class="px-4 py-2 border border-slate-200">通常 1 个（或延迟创建 1 个）</td><td class="px-4 py-2 border border-slate-200">1 个，可层层嵌套叠加</td><td class="px-4 py-2 border border-slate-200">1 个不兼容对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">典型例子</td><td class="px-4 py-2 border border-slate-200">懒加载图片、鉴权中间件、缓存代理、反向代理</td><td class="px-4 py-2 border border-slate-200">咖啡加奶加糖、中间件加日志、加密流</td><td class="px-4 py-2 border border-slate-200">旧接口适配新系统、第三方 SDK 封装、Type-C 转接头</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选型时先问「我是在<strong>决定能不能/何时/从哪</strong>访问真实对象，还是在<strong>给每次调用加功能</strong>，还是在<strong>翻译接口</strong>？」答案分别是代理 / 装饰器 / 适配器。三者可以组合：网关 = 保护代理 + 缓存代理 + 日志装饰器，但每层职责要单一、命名要能一眼看出意图（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">CachedXxxProxy</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">AuthXxxProxy</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">LoggingXxxDecorator</code>）。</p>
        </aside>
      </section>

      <!-- 4. 虚拟代理 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          虚拟代理：延迟加载与占位图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>虚拟代理（Virtual Proxy）</strong>把真实对象的创建推迟到<strong>第一次真正需要它</strong>的时候。在首次访问之前，代理只是轻量空壳：可以返回占位图、骨架屏或默认值，避免启动阶段的昂贵初始化。首次调用时由代理创建真实对象，之后所有调用都转发给它——这就是懒加载的本质。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>Client 构造/拿到 Proxy（很快，不初始化真实对象）。</li>
          <li>Client 调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">display()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">generate()</code>。</li>
          <li>Proxy 检查内部真实对象引用是否为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code>。</li>
          <li>为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code>：创建真实对象（加载磁盘 / 请求网络 / 初始化引擎），记录创建次数。</li>
          <li>把调用转发给真实对象并返回结果。</li>
          <li>后续调用：引用已存在，直接转发，<strong>不再创建</strong>——创建次数恒为 1。</li>
        </ol>

        <div class="mb-4">
          <Code language="ts" :code="virtualLazyProxyCode" title="lazy-proxy.ts — 虚拟代理（延迟初始化）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>占位图/骨架屏</strong>：真实图片/组件还没加载好时，代理先返回轻量占位内容；加载完成后切换为真实内容。接口要允许「尚未就绪」状态，或由代理内部触发加载并等待。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并发首次请求</strong>：如果首次加载是异步的，两个调用同时进来可能触发两次创建。工程上要缓存「加载中的 Promise/任务」而不是只缓存结果，让并发调用共享同一次创建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>加载失败处理</strong>：真实对象创建失败时要把内部引用恢复为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code> 或记录错误状态，否则后续调用会拿着半成品对象继续执行。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：懒加载不是「越懒越好」</strong><br/>
            如果首次使用发生在战斗/动画帧里，懒加载会把卡顿从启动阶段<strong>推迟到最糟糕的时刻</strong>。正确做法是<strong>预判时机提前加载</strong>（进入关卡、镜头即将看到、鼠标悬停预取），虚拟代理只负责「没准备好之前别创建」，而不是「坚决不提前」。</p>
        </aside>
      </section>

      <!-- 5. 保护代理 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          保护代理：访问控制
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>保护代理（Protection Proxy）</strong>根据调用者身份/权限决定是否放行请求。它把权限检查从真实业务里剥离出来，真实对象只关心业务逻辑；代理负责在转发前判断「你有没有资格」。无权限时<strong>直接拒绝，调用链到此为止</strong>。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="protectionProxyCode" title="protection-proxy.ts — 文档权限控制" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>读/写权限分离</strong>：读操作范围可以更大，写/删操作只允许高权限角色。每个方法的策略可以不同，但都应集中在代理里。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认拒绝（fail-closed）</strong>：权限判断写成白名单——「不属于明确允许的角色就拒绝」，而不是列举要拦的角色。新角色加入时不会意外获得权限。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>前后端一致</strong>：前端保护代理只负责体验（隐藏按钮、提前提示）；真正的安全校验必须在后端（Go 中间件 / 服务端权限服务）再做一次。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：前端保护代理不是安全边界</strong><br/>
            浏览器里的权限判断可以被 DevTools、抓包请求或改内存绕过。前端保护代理的价值是<strong>减少无效请求、改善交互、统一入口</strong>；数据安全、越权防护必须由服务端实施（如 Go 中间件校验 JWT + 资源归属校验）。把「前端已经拦住了」当安全结论是严重误用。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>保护代理的日志本身很有价值——记录<strong>谁在什么时候尝试访问什么、是否被拒绝</strong>。但不要在日志里打印敏感参数（Token、密码、身份证号）；审计日志只记必要字段并脱敏。</p>
        </aside>
      </section>

      <!-- 6. 缓存代理 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          缓存代理：结果复用与快路径
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>缓存代理（Cache Proxy）</strong>在转发前先看「这个请求是不是最近算过/取过」：命中则立即返回缓存结果，未命中才转发给真实对象并缓存结果。它把「贵」的调用次数降下来——对调用方来说接口完全没变，只是变快了。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="cacheProxyCode" title="cache-proxy.ts — 带 TTL 与并发合并的缓存代理" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>缓存 Promise 做请求合并</strong>：同一个 key 的并发请求同时到来时，第一次把「进行中的 Promise」写进缓存，后面的请求复用这个 Promise，真实接口只调用一次。这是异步缓存代理最容易漏掉的细节。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TTL 过期与失效</strong>：缓存不能永久有效；写操作（更新/删除）后要主动失效对应 key，或用版本号/时间戳作为 key 的一部分，避免读到脏数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>失败不缓存</strong>：上游报错时把刚写入的 Promise 删掉，否则同一个错误会被缓存到 TTL 过期，上游恢复后也一直失败。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>key 要带用户/租户维度</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">user:42</code> 的结果缓存到全局 key <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">profile</code> 下，下一个用户就会看到别人的数据——经典的串数据 bug。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>缓存代理遵循 Cache-Aside 思路：读时先查缓存 → 未命中查真实源 → 回填缓存；写时<strong>先更新真实源再删除缓存</strong>。返回可变对象（数组/对象）时返回副本（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">structuredClone</code> 或浅拷贝）或约定只读，避免调用方改坏所有共享引用。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            React Query / SWR / Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useRequest</code> 都可以理解为「自动化的缓存代理」：同一 queryKey 的组件共享一次请求、重复挂载直接读缓存、按 staleTime 决定是否后台刷新。自己手写薄薄的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">createCachedApi</code> 时，别忘了并发合并与失败清理。</p>
        </aside>
      </section>

      <!-- 7. 远程代理与智能引用 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          远程代理与智能引用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          除了懒加载、鉴权、缓存，代理还有两种高频形态：<strong>远程代理</strong>让远端对象看起来像本地对象（隐藏网络细节），<strong>智能引用</strong>在访问真实对象时附带生命周期管理（引用计数、自动关闭、访问统计）。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">远程代理：本地替身，背后是网络</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">远程代理（Remote Proxy / Stub）把本地方法调用转换成网络协议请求，再把响应还原为本地结果。调用方不需要知道序列化格式、超时、重试等细节。</p>
        <div class="mb-4">
          <Code language="ts" :code="remoteProxyCode" title="remote-proxy.ts — 远程用户服务代理" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与网络层的关系</strong>：远程代理通常只做「协议转换 + 错误映射 + 超时/重试/取消」，不要把业务判断塞进去；Go 的 gRPC client、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">httputil.ReverseProxy</code>、游戏里的远端玩家代理都属于这一类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>延迟是特性不是 bug</strong>：每次远程调用可能有几十到几百毫秒延迟；高频小调用要批处理，或让代理带本地缓存/预测（游戏联机的客户端预测 + 服务器校正）。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">智能引用：引用计数与自动释放</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">智能引用代理（Smart Reference）在每次访问前后附带额外操作：最典型的是维护引用计数——第一个使用者获取时真正建立连接，引用归零时自动关闭资源。</p>
        <div class="mb-4">
          <Code language="ts" :code="smartRefProxyCode" title="smart-reference.ts — 引用计数连接代理" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>典型场景</strong>：连接池、共享文件句柄、大纹理/音频的多处引用、共享缓存条目。谁先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">retain()</code> 谁负责对应的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">release()</code>，配对调用是关键纪律。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>防泄漏</strong>：忘记 release 会让资源永不释放，多 release 会提前关闭别人的连接。调试模式可记录每次 retain/release 的调用栈，或在游戏里与节点生命周期绑定（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 时统一释放）。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里的远程代理 = gRPC/HTTP client；智能引用 = 给 <code class="bg-teal-100 px-1 rounded text-xs font-mono">*sql.DB</code> 连接池 / <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Closer</code> 加统一生命周期包装（<code class="bg-teal-100 px-1 rounded text-xs font-mono">defer rows.Close()</code> 的思路）。Go 没有析构器，「归零自动释放」通常由显式 Close 保证，或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">runtime.SetFinalizer</code> 兜底——不要把释放正确性押在 GC 时机上。</p>
        </aside>
      </section>

      <!-- 8. Vue 3 的 Proxy 响应式 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          前端视角：Vue 3 的 Proxy 响应式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Vue 3 的响应式系统是 JS 原生 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Proxy</code> 最著名的实战：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reactive()</code> 返回代理对象，读写属性时经过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">get</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">set</code> 拦截——读时收集依赖（effect），写时触发依赖重新执行（trigger）。这和 GoF 代理的「控制访问」本质一致，只是发生在语言运行时层面。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="vueReactiveProxyCode" title="mini-reactive.ts — 手写 Vue 3 Proxy 响应式核心" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Vue 2：Object.defineProperty</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Vue 3：Proxy</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">新增/删除属性</td><td class="px-4 py-2 border border-slate-200">❌ 拦截不到，需要 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Vue.set</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">$delete</code></td><td class="px-4 py-2 border border-slate-200">✅ 代理整个对象，新增/删除属性天然可拦截</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">数组索引/长度</td><td class="px-4 py-2 border border-slate-200">❌ 需要单独重写数组方法</td><td class="px-4 py-2 border border-slate-200">✅ 索引赋值、<code class="bg-slate-100 px-1 rounded text-xs font-mono">push</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">pop</code> 都能拦截</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">初始化性能</td><td class="px-4 py-2 border border-slate-200">递归遍历所有属性并转换，数据大时慢</td><td class="px-4 py-2 border border-slate-200">惰性代理：真正访问嵌套对象时才包一层</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可拦截操作</td><td class="px-4 py-2 border border-slate-200">主要只有 get/set</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">get/set/deleteProperty/has/ownKeys</code> 等 13 种</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Proxy 只能代理对象，而且「代理 ≠ 原对象」</strong><br/>
            1. <code class="bg-slate-100 px-1 rounded text-xs font-mono">reactive(1)</code> 对原始值无效；对象被代理后 <code class="bg-slate-100 px-1 rounded text-xs font-mono">reactiveObj === rawObj</code> 为 <code class="bg-slate-100 px-1 rounded text-xs font-mono">false</code>，拿代理对象当 Map/Set 的 key 或与原始对象比较会出问题。<br/>
            2. 解构会拿到普通值而失去响应式（需 <code class="bg-slate-100 px-1 rounded text-xs font-mono">toRefs</code>）；第三方类实例（Date、DOM 节点、ECharts 实例）通常不应 <code class="bg-slate-100 px-1 rounded text-xs font-mono">reactive</code> 包装，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">shallowRef</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">markRaw</code> 标记即可。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试响应式问题时，Vue 提供了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">isProxy()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">toRaw()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">isReactive()</code> 等工具；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">watchEffect</code> 本质上就是这里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">effect()</code>：先跑一遍收集依赖，之后依赖变化就重跑。看懂上面的 mini 实现，再看 Vue 源码的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">baseHandlers.ts</code> 会轻松很多。</p>
        </aside>
      </section>

      <!-- 9. 动画演示 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          🎬 动画演示
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面两个动画分别演示代理的核心能力：<strong>动画 A</strong> 看请求如何在 Proxy 关卡被放行、拦截或缓存命中直接返回；<strong>动画 B</strong> 看虚拟代理如何做到「第一次才创建，第二次直接复用」。
        </p>

        <!-- 动画 A -->
        <div class="border border-slate-200 rounded-xl p-4 mb-6 bg-white">
          <h3 class="text-md font-semibold text-slate-700 mb-3">🎬 动画 A：代理拦截请求 —— 放行 / 拦截 / 命中缓存</h3>

          <div class="flex flex-wrap items-center gap-2 mb-3">
            <span class="text-xs font-medium text-slate-500">请求场景：</span>
            <button v-for="scene in proxyScenes" :key="scene.key" @click="selectProxyScene(scene.key)"
              :class="['text-xs px-3 py-1.5 rounded-lg border transition-all duration-150 active:scale-95', proxyScene === scene.key ? 'bg-cyan-500 text-white border-cyan-500 shadow-sm' : 'bg-white text-slate-600 border-slate-200 hover:border-cyan-300']">
              {{ scene.icon }} {{ scene.label }}
            </button>
          </div>

          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="proxyRun" :disabled="proxyPlaying"
              class="px-4 py-1.5 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">▶ 播放</button>
            <button @click="proxyReset"
              class="px-4 py-1.5 rounded-lg bg-slate-200 text-slate-700 text-sm hover:bg-slate-300 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span :class="['text-xs px-2.5 py-1 rounded-full font-mono transition-all duration-300', proxyStageClass]">{{ proxyStageText }}</span>
            <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full">📦 真实调用次数: {{ proxyRealCalls }}</span>
          </div>

          <div class="relative pt-14 pb-2 bg-slate-50 rounded-xl px-3">
            <!-- 请求小球 -->
            <div class="absolute top-3 -translate-x-1/2 transition-all duration-700 ease-in-out z-10" :style="{ left: proxyPos + '%' }">
              <div :class="['px-3 py-1 rounded-full text-xs font-semibold shadow whitespace-nowrap transition-all duration-300', proxyBallClass]">{{ proxyBallText }}</div>
            </div>
            <div class="grid grid-cols-3 gap-3 items-stretch">
              <div class="rounded-xl border-2 border-slate-200 bg-white p-3 text-center">
                <div class="text-2xl">🧑‍💻</div>
                <div class="text-sm font-semibold text-slate-700 mt-1">Client</div>
                <div class="text-xs text-slate-400 mt-1">只依赖 Subject 接口</div>
              </div>
              <div :class="['rounded-xl border-2 p-3 text-center transition-all duration-300', proxyGateClass]">
                <div class="text-2xl">🚪</div>
                <div class="text-sm font-semibold mt-1">Proxy</div>
                <div class="text-xs mt-1 opacity-80">{{ proxyGateNote }}</div>
              </div>
              <div :class="['rounded-xl border-2 p-3 text-center transition-all duration-300', proxyRealClass]">
                <div class="text-2xl">🗄️</div>
                <div class="text-sm font-semibold mt-1">RealSubject</div>
                <div class="text-xs mt-1 opacity-80">{{ proxyRealNote }}</div>
              </div>
            </div>
          </div>

          <div v-if="proxyResult" :class="['mt-3 rounded-lg px-3 py-2 text-xs font-medium transition-all duration-300', proxyResultClass]">{{ proxyResult }}</div>

          <div v-if="proxyLog.length" class="mt-3 bg-slate-900 rounded-xl p-3 max-h-36 overflow-y-auto">
            <p v-for="(line, i) in proxyLog" :key="i" class="text-xs font-mono text-emerald-300 leading-relaxed">▸ {{ line }}</p>
          </div>
          <p v-else class="mt-3 text-xs text-slate-400">选择场景后点击「播放」，观察请求在 Proxy 关卡的不同走向。</p>
        </div>

        <!-- 动画 B -->
        <div class="border border-slate-200 rounded-xl p-4 bg-white">
          <h3 class="text-md font-semibold text-slate-700 mb-3">🎬 动画 B：虚拟代理懒加载 —— 首次创建，再次复用</h3>

          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="lazyRun" :disabled="lazyPlaying || lazyState === 'loading'"
              class="px-4 py-1.5 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">
              {{ lazyState === 'ready' ? '▶ 再次调用 display()' : '▶ 调用 display()' }}
            </button>
            <button @click="lazyReset"
              class="px-4 py-1.5 rounded-lg bg-slate-200 text-slate-700 text-sm hover:bg-slate-300 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span :class="['text-xs px-2.5 py-1 rounded-full font-mono transition-all duration-300', lazyStageClass]">{{ lazyStageText }}</span>
            <span class="text-xs bg-white border border-slate-200 px-2.5 py-1 rounded-full">🏗️ 创建次数: <strong class="text-cyan-700">{{ lazyCreateCount }}</strong></span>
            <span class="text-xs bg-white border border-slate-200 px-2.5 py-1 rounded-full">📞 调用次数: {{ lazyCallCount }}</span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-3 items-center bg-slate-50 rounded-xl p-4">
            <div class="rounded-xl border-2 border-slate-200 bg-white p-3 text-center">
              <div class="text-2xl">🧑‍💻</div>
              <div class="text-sm font-semibold text-slate-700 mt-1">Client</div>
              <div class="text-xs text-slate-400 mt-1">调用 display()</div>
            </div>
            <div class="rounded-xl border-2 border-cyan-300 bg-cyan-50 p-3 text-center">
              <div class="text-2xl">🚪</div>
              <div class="text-sm font-semibold text-cyan-800 mt-1">ProxyImage</div>
              <div class="text-xs text-cyan-700 mt-1">{{ lazyState === 'idle' ? 'realImage = null' : (lazyState === 'loading' ? '正在创建 realImage…' : 'realImage 已就绪') }}</div>
            </div>
            <div :class="['rounded-xl border-2 p-3 text-center transition-all duration-500', lazyRealClass, lazyFlash ? 'ring-2 ring-cyan-400 scale-[1.02]' : '']">
              <div v-if="lazyState === 'idle'" class="text-2xl opacity-50">🫥</div>
              <div v-else-if="lazyState === 'loading'" class="flex justify-center">
                <span class="inline-block w-7 h-7 rounded-full border-4 border-amber-200 border-t-amber-500 animate-spin"></span>
              </div>
              <div v-else class="text-2xl">🖼️</div>
              <div class="text-sm font-semibold mt-1">RealImage</div>
              <div class="text-xs mt-1">
                <template v-if="lazyState === 'idle'">未创建（灰色占位）</template>
                <template v-else-if="lazyState === 'loading'">加载中… 首次创建</template>
                <template v-else>已就绪 · 创建 {{ lazyCreateCount }} 次</template>
              </div>
            </div>
          </div>

          <div class="mt-2 text-xs text-slate-400">提示：先点一次「调用 display()」← 真实对象被创建（创建次数 1）；再点「再次调用 display()」← 直接复用，创建次数仍是 1。</div>

          <div v-if="lazyLog.length" class="mt-3 bg-slate-900 rounded-xl p-3 max-h-36 overflow-y-auto">
            <p v-for="(line, i) in lazyLog" :key="i" class="text-xs font-mono text-cyan-300 leading-relaxed">▸ {{ line }}</p>
          </div>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4 mt-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>观察动画 A 的「真实调用次数」：只有<strong>放行</strong>场景会变成 1，拦截和缓存命中都保持 0——这就是代理「不碰真实对象也能完成请求」的价值。观察动画 B 的「创建次数 vs 调用次数」：调用可以很多次，创建永远只有 1 次。</p>
        </aside>
      </section>

      <!-- 10. 完整实现：组合代理 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          完整实现：多层代理的组合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          工程中往往不是「一个代理干所有事」，而是<strong>多个职责单一的代理层层嵌套</strong>。因为它们实现同一个接口，所以可以像积木一样组合。下面的例子把缓存代理、保护代理、虚拟代理叠在一起：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cache → Auth → Lazy → Real</code>。注意<strong>顺序很重要</strong>：缓存放最外层，命中时连后续检查都省了；但缓存 key 必须能区分用户/角色，否则可能把 A 用户的结果复用到 B 用户。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="combinedProxyCode" title="combined-proxy.ts — 缓存 + 权限 + 懒加载组合" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="combinedProxyOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>组合顺序的思考</strong>：日志一般放最外层（记录所有请求，包括被拒的）；鉴权通常在缓存之前（避免越权读缓存）；缓存 key 必须区分用户/角色；懒加载放靠近真实对象的内层（只有真的要执行时才创建）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每层只做一件事</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CacheReportProxy</code> 只管缓存、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AuthReportProxy</code> 只管鉴权、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LazyReportProxy</code> 只管延迟创建。每层能独立单测，也能按需拆装。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>什么时候别叠太多层</strong>：只转发、没有任何控制逻辑的层直接删；三层以上都在改同一件事（比如都在查权限），把权限收敛到一个专门的层，避免规则散落、排查困难。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            多层代理就像进公司办业务：<strong>前台</strong>先看有没有预约（保护代理）→ <strong>登记处</strong>查你上次是不是已经办过、直接给结果（缓存代理）→ <strong>相关负责人</strong>只有在真正需要时才从会议室出来（虚拟代理）。每层只做自己的事，但对外都表现为「同一个公司窗口」。</p>
        </aside>
      </section>

      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与避坑指南
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>代理与真实对象接口不一致</strong>：代理多了/少了方法或签名不同，Client 无法用同一引用替换。始终让两者 <code class="bg-slate-100 px-1 rounded text-xs font-mono">implements</code> 同一个接口。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把业务逻辑写进代理</strong>：代理里出现「打折计算」「扣血公式」，真实对象反而成了空壳。代理只管<strong>访问控制</strong>，业务规则留在 RealSubject。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把前端保护代理当安全边界</strong>：只在客户端拦截权限，攻击者直接调接口就绕过了。安全校验必须在服务端再做一次。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>缓存代理没处理并发与失败</strong>：缓存最终值而不是进行中的 Promise，导致并发首请求重复创建；或把 rejected Promise 缓存在 Map 里一直失败；或 key 没带用户维度导致串数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>懒加载代理的并发竞态</strong>：异步初始化没加锁，两个调用同时发现 <code class="bg-slate-100 px-1 rounded text-xs font-mono">real === null</code>，创建了两次真实对象（图片加载两次、连接建两个）。用「保存加载中的 Promise + 失败后清空」解决。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>每个方法手写一遍代理</strong>：接口有 20 个方法，代理里 20 段相同前置判断，改规则要改 20 处。用动态代理/通用 handler 生成转发逻辑，把控制点收敛到一处。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忘记处理真实对象初始化失败</strong>：第一次创建抛异常后内部状态没复位，后续调用拿着半初始化对象继续跑，错误被放大。失败时清理引用并保留可重试能力。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>教条式叠代理</strong>：在每帧调用几百次的高频路径上叠三四层转发，只为「看起来像设计模式」，性能开销和调试成本都上升。没有控制诉求就别包代理。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要混淆 JS 的 Proxy 和 GoF 代理模式</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Proxy(target, handler)</code> 是 JavaScript 的<strong>语言级元编程</strong>机制，可以拦截属性读写、函数调用、原型访问等 13 种操作；GoF 代理模式是<strong>面向对象结构型设计模式</strong>，核心是「同接口 + 持有真实对象 + 控制访问」。Vue 3 用前者实现响应式，后者解释「为什么需要替身」——两者可以一起谈，但不能画等号。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：缓存共享可变对象会被调用方改坏</strong><br/>
            缓存代理直接返回同一个数组/对象引用时，第一个调用方 <code class="bg-amber-100 px-1 rounded text-xs font-mono">push()</code> 或改字段，后面所有命中缓存的调用方都会看到被污染的数据，而且很难定位。要么返回副本，要么冻结对象（<code class="bg-amber-100 px-1 rounded text-xs font-mono">Object.freeze</code>），要么在文档/类型上明确只读约定。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让代理保持「薄而透明」——<strong>实现同一接口、只做访问控制、真实逻辑留在 RealSubject</strong>。每个代理都能独立单测：放行路径、拒绝路径、真实对象创建次数、缓存命中次数；对外暴露可观测指标（命中率、拦截次数、创建次数），线上排查会轻松很多。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>用「三问」快速区分相似模式：<strong>① 我是不是在控制「能不能用/什么时候用/从哪拿结果」？→ 代理。② 我是不是在每次调用前后「叠加新功能」且原对象必须被调用？→ 装饰器。③ 我是不是在「把不兼容接口转换成客户端期望的接口」？→ 适配器。</strong>拿不准时先写直白实现，出现明确的访问控制需求再引入代理。</p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话定义</strong>：代理为真实对象提供一个同接口的替身，在请求到达真实对象前决定<strong>放行、拦截、延迟、缓存或转发</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>五种形态</strong>：虚拟（懒加载）、保护（权限）、缓存（结果复用）、远程（网络替身）、智能引用（引用计数/生命周期）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>前端</strong>：Vue 3 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Proxy</code> 响应式、图片/组件懒加载、API 缓存、路由守卫；前端保护代理只是体验层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后端·Go</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">httputil.ReverseProxy</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 中间件、缓存 Repository、gRPC Stub。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>游戏</strong>：资源懒加载代理避免首帧卡顿、护盾/无敌代理拦截伤害、远程玩家代理隐藏网络同步。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>和装饰器/适配器</strong>：代理控制<strong>访问</strong>，装饰器叠加<strong>功能</strong>，适配器转换<strong>接口</strong>；三者结构像、意图不同。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          代理模式的核心价值是<strong>把「访问决策」集中到一个可替换的中间层</strong>：真实对象保持纯粹，调用方保持简单，中间层负责权限、时机、缓存和位置。下一节进入<strong>责任链模式</strong>——同样是「请求先经过中间层」，但责任链关注的是让请求沿着多个处理者传递，直到有人处理它。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把代理想成前端的「统一请求入口」：Vue 的响应式 Proxy 拦截属性读写、Axios 拦截器拦截请求响应、路由守卫拦截页面访问——它们都在做同一件事：<strong>在真正干活的人前面放一个可控关卡，决定「让不让过、什么时候过、要不要直接给结果」</strong>。这是代理模式最值得记住的直觉。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Decorator'" text="← 上一节：装饰者模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'ChainOfResponsibility'" text="下一节：责任链模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

// ============ 目录 ============
const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '虚拟代理' },
  { id: 'sec-5', name: '保护代理' },
  { id: 'sec-6', name: '缓存代理' },
  { id: 'sec-7', name: '远程代理与智能引用' },
  { id: 'sec-8', name: 'Vue 3 的 Proxy 响应式' },
  { id: 'sec-9', name: '🎬 动画演示' },
  { id: 'sec-10', name: '完整实现：组合代理' },
  { id: 'sec-11', name: '常见错误' },
  { id: 'sec-12', name: '小结' },
]

// ============ 文本图示 ============
const proxyOverviewDiagram = `代理模式解决的核心问题：客户端不直接接触真实对象

   Client ──▶  Proxy ──▶  RealSubject
                 │
                 ├─ 放行转发（权限通过）
                 ├─ 直接拒绝（红色：未触达真实对象）
                 ├─ 缓存返回（绿色快路径：未触达真实对象）
                 └─ 延迟创建（首次请求时才 new RealSubject）

  判断口诀：同接口 + 持有真实对象 + 请求先经过代理做控制`

const proxyStructureDiagram = `<<interface>> Subject
        + request(): Result
        ▲
        │ implements
  ┌─────┴──────────────┐
  │                    │
RealSubject        Proxy
+ request()        - real: RealSubject | null
                   + request(): Result
                        │
                        └── 在转发前后做控制：
                            权限 / 缓存 / 懒加载 / 远程 / 引用计数

Client ──▶ Subject（实际指向 Proxy，对 Client 透明）`

const summaryCard = `┌──────────────────────────────────────────────────────────┐
│                     代理模式 Proxy                         │
├──────────────────────────────────────────────────────────┤
│ 本质：为真实对象提供「同接口替身」，控制对它的访问         │
│ 结构：Subject / RealSubject / Proxy / Client              │
│ 口诀：同接口 + 持有真实对象 + 转发前后加控制逻辑           │
├──────────────────────────────────────────────────────────┤
│ 五种形态                                                   │
│  Virtual    虚拟代理   延迟创建昂贵对象（懒加载/占位图）    │
│  Protection 保护代理   权限校验，不通过直接拒绝             │
│  Cache      缓存代理   命中直接返回，未命中才转发            │
│  Remote     远程代理   本地替身隐藏网络/RPC 细节             │
│  SmartRef   智能引用   引用计数、自动释放、访问审计          │
├──────────────────────────────────────────────────────────┤
│ 场景落点                                                   │
│  前端 : Vue 3 reactive / 图片懒加载 / API 缓存 / 路由守卫  │
│  后端 : httputil.ReverseProxy / 中间件 / 缓存 Repo / Stub  │
│  游戏 : 资源懒加载代理 / 护盾无敌代理 / 远程玩家代理        │
│  工程 : Nginx / Vite proxy / CDN / 企业网关                │
├──────────────────────────────────────────────────────────┤
│ vs 装饰器：装饰器叠加功能且必转发；代理控制访问可不转发     │
│ vs 适配器：适配器转换接口；代理保持同一接口                 │
└──────────────────────────────────────────────────────────┘`

// ============ 代码示例 ============
const goReverseProxyCode = `package main

import (
	"log"
	"net/http"
	"net/http/httputil"
	"net/url"
)

func main() {
	target, _ := url.Parse("http://127.0.0.1:3000")
	proxy := httputil.NewSingleHostReverseProxy(target)

	// 保护代理：鉴权不通过直接拒绝，真实后端不会收到请求
	handler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.Header.Get("Authorization") == "" {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return
		}
		log.Printf("proxy: %s %s", r.Method, r.URL.Path)
		proxy.ServeHTTP(w, r) // 放行：转发给真实后端
	})

	log.Fatal(http.ListenAndServe(":8080", handler))
}`

const godotShieldProxyCode = `using System;

public interface IHealthTarget { int TakeDamage(int amount); }

// 真实主题：真正扣血的玩家
public class RealPlayer : IHealthTarget
{
    public int Hp { get; private set; } = 100;
    public int TakeDamage(int amount)
    {
        Hp = Math.Max(0, Hp - amount);
        Console.WriteLine($"RealPlayer 剩余 HP={Hp}");
        return Hp;
    }
}

// 保护代理：护盾先吸收伤害；完全挡住或无敌时不触达真实角色
public class ShieldProxy : IHealthTarget
{
    private readonly IHealthTarget _target;
    private int _shield = 30;
    public bool Invincible { get; set; }

    public ShieldProxy(IHealthTarget target) { _target = target; }

    public int TakeDamage(int amount)
    {
        if (Invincible) return -1; // 无敌帧：完全拦截
        if (_shield > 0)
        {
            int absorbed = Math.Min(_shield, amount);
            _shield -= absorbed;
            amount -= absorbed;
        }
        return amount <= 0 ? -1 : _target.TakeDamage(amount);
    }
}`

const virtualLazyProxyCode = `interface ReportProvider { generate(): string }

// 真实主题：构造即昂贵（模拟初始化报表引擎）
class HeavyReportProvider implements ReportProvider {
  constructor() {
    console.log('[Real] 初始化报表引擎…（模拟耗时 2 秒）')
  }
  generate(): string {
    console.log('[Real] 生成报表')
    return '2026 年度营收报表'
  }
}

// 虚拟代理：真实对象延迟到第一次使用时才创建
class LazyReportProxy implements ReportProvider {
  private real: HeavyReportProvider | null = null
  private createCount = 0

  generate(): string {
    if (this.real === null) {
      console.log('[Proxy] 首次调用 → 开始懒加载')
      this.real = new HeavyReportProvider()
      this.createCount += 1
    } else {
      console.log('[Proxy] 复用真实对象（创建次数 ' + this.createCount + '）')
    }
    return this.real.generate()
  }
  get createdTimes(): number { return this.createCount }
}

const report = new LazyReportProxy()
console.log('骨架已渲染，报表尚未创建')
console.log(report.generate())
console.log(report.generate())
console.log('创建次数:', report.createdTimes) // 1`

const protectionProxyCode = `interface DocumentService {
  read(docId: string): string
  delete(docId: string): void
}
interface User { name: string; role: 'guest' | 'editor' | 'admin' }

// 真实主题：只管业务，不做权限判断
class RealDocumentService implements DocumentService {
  private readonly docs = new Map<string, string>([
    ['readme', '公开文档内容'],
    ['secret', '绝密商业计划'],
  ])
  read(docId: string): string { return this.docs.get(docId) ?? '文档不存在' }
  delete(docId: string): void {
    this.docs.delete(docId)
    console.log('[Real] 已删除文档: ' + docId)
  }
}

// 保护代理：默认拒绝（fail-closed）
class ProtectDocumentProxy implements DocumentService {
  constructor(
    private readonly target: DocumentService,
    private readonly user: User,
  ) {}

  read(docId: string): string {
    if (docId.startsWith('secret') && this.user.role === 'guest') {
      console.log('[Proxy] 拒绝读取: ' + this.user.name + ' 无权限')
      return '[403] 无权访问该文档'
    }
    return this.target.read(docId)
  }

  delete(docId: string): void {
    if (this.user.role !== 'admin') {
      console.log('[Proxy] 拒绝删除: 仅 admin 可删除')
      return
    }
    this.target.delete(docId)
  }
}

const service = new RealDocumentService()
const guest = new ProtectDocumentProxy(service, { name: '访客A', role: 'guest' })
console.log(guest.read('readme')) // 放行
console.log(guest.read('secret')) // 被拦截
guest.delete('readme')            // 被拦截，Real 未执行`

const cacheProxyCode = `interface DataFetcher { fetch(key: string): Promise<string> }

class SlowApiFetcher implements DataFetcher {
  async fetch(key: string): Promise<string> {
    console.log('[Real] 请求上游 API: ' + key)
    await new Promise((resolve) => setTimeout(resolve, 300))
    return 'result:' + key
  }
}

interface CacheEntry { value: Promise<string>; expireAt: number }

// 缓存代理：TTL + 并发请求合并 + 失败不缓存
class CacheProxy implements DataFetcher {
  private readonly cache = new Map<string, CacheEntry>()
  constructor(private target: DataFetcher, private ttlMs: number = 5000) {}

  async fetch(key: string): Promise<string> {
    const now = Date.now()
    const hit = this.cache.get(key)
    if (hit && hit.expireAt > now) {
      console.log('[Proxy] 缓存命中: ' + key)
      return hit.value
    }
    console.log('[Proxy] 未命中，转发: ' + key)
    const pending = this.target.fetch(key)
    // 缓存 Promise：并发请求共享同一次调用
    this.cache.set(key, { value: pending, expireAt: now + this.ttlMs })
    try {
      return await pending
    } catch (err) {
      this.cache.delete(key) // 失败不缓存
      throw err
    }
  }
}

const fetcher: DataFetcher = new CacheProxy(new SlowApiFetcher(), 5000)
async function demo(): Promise<void> {
  const [a, b] = await Promise.all([fetcher.fetch('user:42'), fetcher.fetch('user:42')])
  console.log('并发结果一致:', a === b)
  console.log(await fetcher.fetch('user:42')) // 命中缓存
}
void demo()`

const remoteProxyCode = `interface UserProfile { id: number; name: string }
interface UserService { findById(id: number): Promise<UserProfile> }

// 远程代理：本地对象，背后是网络调用；调用方像调本地方法一样用
class RemoteUserServiceProxy implements UserService {
  constructor(private readonly baseUrl: string) {}

  async findById(id: number): Promise<UserProfile> {
    console.log('[RemoteProxy] 请求远端: ' + this.baseUrl + '/users/' + id)
    const response = await fetch(this.baseUrl + '/users/' + id)
    if (!response.ok) throw new Error('远程调用失败: HTTP ' + response.status)
    return (await response.json()) as UserProfile
  }
}

const users: UserService = new RemoteUserServiceProxy('https://api.example.com')
users.findById(42).then((u) => console.log('拿到用户:', u.name))`

const smartRefProxyCode = `interface Connection { query(sql: string): string }

class RealConnection implements Connection {
  constructor(private readonly dsn: string) {
    console.log('[Real] 建立连接: ' + dsn)
  }
  query(sql: string): string {
    console.log('[Real] 执行 SQL: ' + sql)
    return 'rows(sql=' + sql + ')'
  }
  close(): void { console.log('[Real] 关闭连接') }
}

// 智能引用代理：引用计数，归零自动关闭；未激活时拒绝查询
class SmartConnectionProxy implements Connection {
  private real: RealConnection | null = null
  private refCount = 0
  constructor(private readonly dsn: string) {}

  retain(): void {
    this.refCount += 1
    if (this.refCount === 1) this.real = new RealConnection(this.dsn)
    console.log('[Proxy] retain → refCount = ' + this.refCount)
  }

  release(): void {
    if (this.refCount === 0) return
    this.refCount -= 1
    console.log('[Proxy] release → refCount = ' + this.refCount)
    if (this.refCount === 0) {
      this.real?.close()
      this.real = null
    }
  }

  query(sql: string): string {
    if (this.real === null) throw new Error('连接未激活：请先 retain()')
    return this.real.query(sql)
  }
}

const conn = new SmartConnectionProxy('postgres://game:5432')
conn.retain()                 // refCount 1 → 建立连接
console.log(conn.query('SELECT 1'))
conn.retain()                 // refCount 2 → 复用
conn.release()                // refCount 1
conn.release()                // refCount 0 → 自动关闭`

const vueReactiveProxyCode = `type Effect = () => void
let activeEffect: Effect | null = null
const targetMap = new WeakMap<object, Map<PropertyKey, Set<Effect>>>()

function track(target: object, key: PropertyKey): void {
  if (!activeEffect) return
  let depsMap = targetMap.get(target)
  if (!depsMap) {
    depsMap = new Map()
    targetMap.set(target, depsMap)
  }
  let deps = depsMap.get(key)
  if (!deps) {
    deps = new Set()
    depsMap.set(key, deps)
  }
  deps.add(activeEffect)
}

function trigger(target: object, key: PropertyKey): void {
  targetMap.get(target)?.get(key)?.forEach((fn) => fn())
}

function reactive<T extends object>(raw: T): T {
  return new Proxy(raw, {
    get(target, key, receiver) {
      track(target, key) // 读取时收集依赖
      return Reflect.get(target, key, receiver)
    },
    set(target, key, value, receiver) {
      const old = Reflect.get(target, key, receiver)
      const ok = Reflect.set(target, key, value, receiver)
      if (!Object.is(old, value)) trigger(target, key) // 变化时触发更新
      return ok
    },
  })
}

function effect(fn: Effect): void {
  activeEffect = fn
  fn() // 首次执行，收集依赖
  activeEffect = null
}

const state = reactive({ count: 0 })
effect(() => console.log('[effect] count = ' + state.count))
state.count += 1 // 触发 effect 重新执行，打印 count = 1
state.count += 1 // 再次触发，打印 count = 2`

const combinedProxyCode = `interface ReportService { get(id: string): string }

// 真实主题：昂贵初始化 + 真正业务
class RealReportService implements ReportService {
  constructor() { console.log('[Real] 初始化报表服务（很重）') }
  get(id: string): string {
    console.log('[Real] 生成报表: ' + id)
    return 'report#' + id
  }
}

// 第 1 层：虚拟代理（延迟创建）
class LazyReportProxy implements ReportService {
  private real: RealReportService | null = null
  get(id: string): string {
    if (this.real === null) {
      console.log('[Lazy] 首次请求 → 创建真实报表服务')
      this.real = new RealReportService()
    }
    return this.real.get(id)
  }
}

// 第 2 层：保护代理（admin 才能看 secret）
class AuthReportProxy implements ReportService {
  constructor(private target: ReportService, private role: string) {}
  get(id: string): string {
    if (id.startsWith('secret') && this.role !== 'admin') {
      throw new Error('403 forbidden: ' + id)
    }
    return this.target.get(id)
  }
}

// 第 3 层：缓存代理（按 id 缓存结果）
class CacheReportProxy implements ReportService {
  private cache = new Map<string, string>()
  constructor(private target: ReportService) {}
  get(id: string): string {
    const hit = this.cache.get(id)
    if (hit !== undefined) {
      console.log('[Cache] 命中 ' + id + '，跳过后续层')
      return hit
    }
    console.log('[Cache] 未命中 ' + id)
    const value = this.target.get(id)
    this.cache.set(id, value)
    return value
  }
}

// 组合顺序：Cache → Auth → Lazy → Real
const service: ReportService = new CacheReportProxy(
  new AuthReportProxy(new LazyReportProxy(), 'admin'),
)
console.log(service.get('daily'))     // 未命中 → 首次创建 → 生成
console.log(service.get('daily'))     // 命中缓存 → 不创建、不执行 Real
console.log(service.get('secret-1'))  // 首次访问 secret → 生成并缓存
console.log(service.get('secret-1'))  // 命中缓存`

const combinedProxyOutput = `[Cache] 未命中 daily
[Lazy] 首次请求 → 创建真实报表服务
[Real] 初始化报表服务（很重）
[Real] 生成报表: daily
report#daily
[Cache] 命中 daily，跳过后续层
report#daily
[Cache] 未命中 secret-1
[Real] 生成报表: secret-1
report#secret-1
[Cache] 命中 secret-1，跳过后续层
report#secret-1`

// ============ 动画 A：代理拦截请求 ============
type ProxyScene = 'allow' | 'deny' | 'cache'
type ProxyStage = 'idle' | 'checking' | 'forwarding' | 'done' | 'denied' | 'cacheHit' | 'cached'

const proxyScenes: { key: ProxyScene; label: string; icon: string }[] = [
  { key: 'allow', label: '权限通过 · 转发', icon: '🚀' },
  { key: 'deny', label: '无权限 · 拦截', icon: '⛔' },
  { key: 'cache', label: '命中缓存 · 快路径', icon: '⚡' },
]

const proxyScene = ref<ProxyScene>('allow')
const proxyStage = ref<ProxyStage>('idle')
const proxyPos = ref(16)
const proxyPlaying = ref(false)
const proxyRealCalls = ref(0)
const proxyLog = ref<string[]>([])
const proxyResult = ref('')

let proxyTimers: number[] = []
const proxyLater = (fn: () => void, ms: number) => { proxyTimers.push(window.setTimeout(fn, ms)) }
const clearProxyTimers = () => {
  proxyTimers.forEach((id) => window.clearTimeout(id))
  proxyTimers = []
}

const proxyStageText = computed(() => {
  const map: Record<ProxyStage, string> = {
    idle: '⚪ 待机',
    checking: '🔍 Proxy 检查中…',
    forwarding: '🚀 转发中 → RealSubject',
    done: '✅ RealSubject 已处理',
    denied: '⛔ 已拦截 · 403',
    cacheHit: '⚡ 命中缓存 · 快路径',
    cached: '✅ 已从缓存返回结果',
  }
  return map[proxyStage.value]
})

const proxyStageClass = computed(() => {
  switch (proxyStage.value) {
    case 'checking': return 'bg-amber-100 text-amber-700'
    case 'forwarding': return 'bg-cyan-100 text-cyan-700'
    case 'done':
    case 'cacheHit':
    case 'cached': return 'bg-emerald-100 text-emerald-700'
    case 'denied': return 'bg-red-100 text-red-700'
    default: return 'bg-slate-100 text-slate-500'
  }
})

const proxyGateClass = computed(() => {
  if (proxyStage.value === 'denied') return 'border-red-400 bg-red-50'
  if (proxyStage.value === 'cacheHit' || proxyStage.value === 'cached') return 'border-emerald-400 bg-emerald-50'
  if (proxyStage.value === 'checking') return 'border-amber-400 bg-amber-50'
  if (proxyStage.value === 'forwarding' || proxyStage.value === 'done') return 'border-cyan-400 bg-cyan-50'
  return 'border-slate-200 bg-white'
})

const proxyGateNote = computed(() => {
  if (proxyStage.value === 'denied') return '权限不足 · 拒绝'
  if (proxyStage.value === 'cacheHit' || proxyStage.value === 'cached') return '直接返回缓存'
  if (proxyStage.value === 'checking') return '校验权限 / 缓存状态…'
  if (proxyStage.value === 'forwarding' || proxyStage.value === 'done') return '放行并转发'
  return '访问控制关卡'
})

const proxyRealClass = computed(() => {
  if (proxyStage.value === 'done') return 'border-emerald-400 bg-emerald-50'
  if (proxyStage.value === 'forwarding') return 'border-cyan-400 bg-cyan-50'
  if (proxyStage.value === 'idle') return 'border-slate-200 bg-white'
  return 'border-dashed border-slate-300 bg-slate-100 opacity-70'
})

const proxyRealNote = computed(() => {
  if (proxyStage.value === 'done') return '已执行 · 返回结果'
  if (proxyStage.value === 'forwarding') return '接收请求…'
  if (proxyStage.value === 'denied' || proxyStage.value === 'cacheHit' || proxyStage.value === 'cached') return '未被触达 💤'
  return '重量级对象'
})

const proxyBallText = computed(() => {
  if (proxyStage.value === 'denied') return '⛔ 403'
  if (proxyStage.value === 'cacheHit' || proxyStage.value === 'cached') return '⚡ 200 (cache)'
  if (proxyStage.value === 'done') return '✅ 200 OK'
  if (proxyStage.value === 'forwarding') return '→ RealSubject'
  if (proxyStage.value === 'checking') return '🔍 校验中'
  return '📨 GET /api/data'
})

const proxyBallClass = computed(() => {
  if (proxyStage.value === 'denied') return 'bg-red-500 text-white'
  if (proxyStage.value === 'cacheHit' || proxyStage.value === 'cached') return 'bg-emerald-500 text-white'
  if (proxyStage.value === 'forwarding' || proxyStage.value === 'done') return 'bg-cyan-600 text-white'
  if (proxyStage.value === 'checking') return 'bg-amber-400 text-slate-800'
  return 'bg-slate-300 text-slate-600'
})

const proxyResultClass = computed(() => {
  if (proxyScene.value === 'deny') return 'bg-red-50 text-red-700 border border-red-200'
  if (proxyScene.value === 'cache') return 'bg-emerald-50 text-emerald-700 border border-emerald-200'
  return 'bg-cyan-50 text-cyan-700 border border-cyan-200'
})

const selectProxyScene = (scene: ProxyScene) => {
  proxyScene.value = scene
  proxyReset()
}

const proxyReset = () => {
  clearProxyTimers()
  proxyStage.value = 'idle'
  proxyPos.value = 16
  proxyPlaying.value = false
  proxyRealCalls.value = 0
  proxyLog.value = []
  proxyResult.value = ''
}

const proxyRun = () => {
  clearProxyTimers()
  proxyLog.value = []
  proxyResult.value = ''
  proxyRealCalls.value = 0
  proxyPos.value = 16
  proxyStage.value = 'checking'
  proxyPlaying.value = true

  if (proxyScene.value === 'allow') {
    proxyLog.value.push('Client → Proxy：GET /api/data')
    proxyLater(() => {
      proxyPos.value = 50
      proxyLog.value.push('Proxy：权限校验通过，准备转发')
    }, 60)
    proxyLater(() => {
      proxyStage.value = 'forwarding'
      proxyLog.value.push('Proxy → RealSubject：转发请求')
    }, 750)
    proxyLater(() => { proxyPos.value = 84 }, 900)
    proxyLater(() => {
      proxyStage.value = 'done'
      proxyRealCalls.value = 1
      proxyLog.value.push('RealSubject：执行真实逻辑并返回结果')
      proxyResult.value = 'HTTP 200 · 数据来自 RealSubject（真实调用 1 次）'
      proxyPlaying.value = false
    }, 1600)
    return
  }

  if (proxyScene.value === 'deny') {
    proxyLog.value.push('Client → Proxy：GET /api/secret')
    proxyLater(() => {
      proxyPos.value = 50
      proxyLog.value.push('Proxy：检查权限（role = guest）…')
    }, 60)
    proxyLater(() => {
      proxyStage.value = 'denied'
      proxyLog.value.push('Proxy：⛔ 权限校验失败，拦截请求')
      proxyLog.value.push('Proxy → Client：403 Forbidden，请求到此为止')
      proxyResult.value = 'HTTP 403 · Proxy 拦截，RealSubject 未执行'
      proxyPlaying.value = false
    }, 850)
    return
  }

  // 缓存命中
  proxyLog.value.push('Client → Proxy：GET /api/data')
  proxyLater(() => {
    proxyPos.value = 50
    proxyLog.value.push('Proxy：检查缓存…')
  }, 60)
  proxyLater(() => {
    proxyStage.value = 'cacheHit'
    proxyLog.value.push('Proxy：⚡ 命中缓存，跳过 RealSubject')
  }, 750)
  proxyLater(() => {
    proxyStage.value = 'cached'
    proxyPos.value = 16
    proxyLog.value.push('Proxy → Client：200（直接返回缓存结果，快路径）')
    proxyResult.value = 'HTTP 200 (cache) · Proxy 直接返回，RealSubject 0 次调用'
    proxyPlaying.value = false
  }, 1350)
}

// ============ 动画 B：虚拟代理懒加载 ============
type LazyState = 'idle' | 'loading' | 'ready'

const lazyState = ref<LazyState>('idle')
const lazyCreateCount = ref(0)
const lazyCallCount = ref(0)
const lazyPlaying = ref(false)
const lazyFlash = ref(false)
const lazyLog = ref<string[]>([])

let lazyTimers: number[] = []
const lazyLater = (fn: () => void, ms: number) => { lazyTimers.push(window.setTimeout(fn, ms)) }
const clearLazyTimers = () => {
  lazyTimers.forEach((id) => window.clearTimeout(id))
  lazyTimers = []
}

const lazyStageText = computed(() => {
  if (lazyState.value === 'idle') return '⚪ 未创建（代理已就绪）'
  if (lazyState.value === 'loading') return '⏳ 正在创建 RealSubject…'
  return '✅ 已就绪（后续零创建）'
})

const lazyStageClass = computed(() => {
  if (lazyState.value === 'idle') return 'bg-slate-100 text-slate-500'
  if (lazyState.value === 'loading') return 'bg-amber-100 text-amber-700'
  return 'bg-emerald-100 text-emerald-700'
})

const lazyRealClass = computed(() => {
  if (lazyState.value === 'idle') return 'border-dashed border-slate-300 bg-slate-100 text-slate-400'
  if (lazyState.value === 'loading') return 'border-amber-400 bg-amber-50 text-amber-800'
  return 'border-emerald-400 bg-emerald-50 text-emerald-800'
})

const lazyReset = () => {
  clearLazyTimers()
  lazyState.value = 'idle'
  lazyCreateCount.value = 0
  lazyCallCount.value = 0
  lazyPlaying.value = false
  lazyFlash.value = false
  lazyLog.value = []
}

const lazyRun = () => {
  if (lazyState.value === 'loading') return
  clearLazyTimers()
  lazyLog.value = []
  lazyCallCount.value += 1
  lazyPlaying.value = true

  if (lazyState.value === 'idle') {
    lazyState.value = 'loading'
    lazyLog.value.push('Client → Proxy：调用 display()')
    lazyLog.value.push('Proxy：realImage 为 null → 首次请求，开始创建 RealImage')
    lazyLater(() => {
      lazyState.value = 'ready'
      lazyCreateCount.value += 1
      lazyLog.value.push('RealImage：加载完成（创建第 ' + lazyCreateCount.value + ' 次）')
      lazyLog.value.push('Proxy → RealImage：转发 display()，显示图片')
      lazyPlaying.value = false
      lazyFlash.value = true
      lazyLater(() => { lazyFlash.value = false }, 700)
    }, 1100)
    return
  }

  // ready：复用，不再创建
  lazyFlash.value = true
  lazyLog.value.push('Client → Proxy：再次调用 display()')
  lazyLog.value.push('Proxy：已持有 RealImage → 直接转发，不重复创建')
  lazyLater(() => {
    lazyLog.value.push('RealImage：立即显示图片（复用已创建对象，创建次数仍为 ' + lazyCreateCount.value + '）')
    lazyPlaying.value = false
    lazyFlash.value = false
  }, 650)
}

onUnmounted(() => {
  clearProxyTimers()
  clearLazyTimers()
})
</script>

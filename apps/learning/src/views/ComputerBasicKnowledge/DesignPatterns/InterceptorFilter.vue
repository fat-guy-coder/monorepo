<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">拦截过滤器模式 Interceptor Filter</h1>
          <p class="text-sm text-slate-500 mt-1">在请求进入业务核心前后插入可插拔的 preHandle / postHandle：认证、日志、跨域、压缩一次配好</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">架构模式</span>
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
          <strong>拦截过滤器模式（Intercepting Filter）</strong>是一种架构模式：在请求真正到达核心业务（Target）之前、以及响应返回客户端之前，
          安排一条<strong>可插拔的过滤器链（Filter Chain）</strong>，让每个过滤器只做一件横切的事——认证、日志、跨域、编码压缩、参数校验。
          核心业务代码完全不知情，新增需求时只需增删过滤器，而不是去每个接口里复制粘贴。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          它要解决的核心问题是<strong>横切关注点（Cross-Cutting Concerns）</strong>：认证、日志、限流几乎每个接口都需要，却又不属于「下单」「查订单」这类业务本身。
          把它们写进每个业务处理器会迅速膨胀、重复且改一处漏一片；拦截过滤器把这些逻辑抽离出来，用管道的方式统一编排。
        </p>
        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧭 拦截过滤器一句话模型" :hiddenToolbar="true" />
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🔌 可插拔（Pluggable）</p>
            <p class="text-xs text-cyan-700 leading-relaxed">过滤器像积木一样注册到链上，启用/禁用/调整顺序不需要改动 Target 业务代码。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">↩️ 双向处理（Pre / Post）</p>
            <p class="text-xs text-emerald-700 leading-relaxed">请求进入时正序执行 preHandle，响应返回时<strong>逆序</strong>执行 postHandle，形成「洋葱模型」。</p>
          </div>
          <div class="bg-red-50 border border-red-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-red-800 mb-1">⛔ 短路（Short-Circuit）</p>
            <p class="text-xs text-red-700 leading-relaxed">任意过滤器在 preHandle 阶段可直接拒绝请求并写好响应，后续过滤器与 Target 全部跳过。</p>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            拦截过滤器就像前端的 <strong>axios 拦截器</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">interceptors.request.use</code> 做 preHandle（塞 Token、加时间戳），
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">interceptors.response.use</code> 做 postHandle（统一解包 data、401 跳登录）。
            再如 <strong>Vue Router 导航守卫</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">beforeEach</code> 决定放行还是重定向，<code class="bg-purple-100 px-1 rounded text-xs font-mono">afterEach</code> 做收尾统计——都是「预处理 + 后处理 + 短路」。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 里它就是标准的 <strong>HTTP Middleware</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code> 把下一个 handler 包一层；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">next.ServeHTTP(w, r)</code> 调用前是 preHandle，调用后是 postHandle，不调用 next 就是短路。
            gRPC 的 <strong>Unary Interceptor</strong> 也是同一套路：调用 handler 前认证/限流，之后记录耗时与错误。区别是经典拦截过滤器把 pre / post 拆成两个显式钩子，而 Go 中间件通常把后处理写在 next 调用之后。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            机场安检：旅客（Request）登机（Target）前依次经过「证件查验 → 行李扫描 → 人身安检」，每个关卡独立、可增可减；
            证件有问题第一步就拦下（短路），后面关卡不用排队。下飞机（Response）时又按相反顺序取行李、过边检，正是 postHandle 逆序执行的感觉。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 一句话记忆：</strong>拦截过滤器 = 「<strong>可插拔的请求/响应管道</strong>」。
          重点不在链式传递本身，而在 <strong>preHandle 正序 + postHandle 逆序 + 任意节点可短路</strong> 这一套完整的处理生命周期。</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          经典拦截过滤器由四类参与者组成：<strong>FilterManager</strong> 负责装配与调度，<strong>FilterChain</strong> 负责按顺序推进，
          <strong>Filter</strong> 是具体处理单元，<strong>Target</strong> 是最终的业务处理器；它们围绕 <strong>Request / Response</strong> 上下文协作。
        </p>
        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 拦截过滤器结构图" :hiddenToolbar="true" />
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">🧩 FilterManager · 过滤器管理器</p>
            <p class="text-xs text-slate-600 leading-relaxed">对外只暴露 <code class="bg-slate-200 px-1 rounded text-xs font-mono">handle(req)</code>。内部创建 FilterChain、配置顺序并决定何时调用 Target，是客户端和整条管道之间唯一的门面。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">⛓️ FilterChain · 过滤器链</p>
            <p class="text-xs text-slate-600 leading-relaxed">保存有序的过滤器列表。正向遍历 <code class="bg-slate-200 px-1 rounded text-xs font-mono">preHandle</code>，返回 false 立刻中断；回程逆序遍历 <code class="bg-slate-200 px-1 rounded text-xs font-mono">postHandle</code>。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">🔧 Filter · 过滤器</p>
            <p class="text-xs text-slate-600 leading-relaxed">每个过滤器只做单一职责（认证、日志、CORS、压缩……），实现统一的 preHandle / postHandle 接口接入，彼此不直接依赖。</p>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-2">🎯 Target · 目标业务处理器</p>
            <p class="text-xs text-slate-600 leading-relaxed">真正干活的业务对象（Controller、Handler、Service）。只接收「过滤干净」的 Request、产出 Response，不关心链上有哪些过滤器。</p>
          </div>
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left">
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心职责</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端参照</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 参照</th>
            </tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">FilterManager</td><td class="px-4 py-2 border border-slate-200">注册过滤器、驱动链、调用 Target</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">axios.create()</code> 实例</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Server.Handler</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">FilterChain</td><td class="px-4 py-2 border border-slate-200">维护顺序、执行 pre / post</td><td class="px-4 py-2 border border-slate-200">拦截器数组 / 守卫队列</td><td class="px-4 py-2 border border-slate-200">middleware 嵌套闭包</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Filter</td><td class="px-4 py-2 border border-slate-200">单一横切逻辑，可短路</td><td class="px-4 py-2 border border-slate-200">请求/响应拦截器回调</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Target</td><td class="px-4 py-2 border border-slate-200">核心业务逻辑</td><td class="px-4 py-2 border border-slate-200">API 真正到达的后端接口</td><td class="px-4 py-2 border border-slate-200">业务 <code class="bg-slate-100 px-1 rounded text-xs font-mono">http.HandlerFunc</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Request / Response</td><td class="px-4 py-2 border border-slate-200">贯穿全链的上下文，可被读写</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">config</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">AxiosResponse</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">*http.Request</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ResponseWriter</code></td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.ResponseWriter</code> 是流式写入的：下游一旦写了 header 或 body，上游 postHandle 就没法再改响应。
            所以需要在后置阶段修改响应（如压缩）时，要先用中间层把响应缓存起来，回程统一处理——这正是显式区分 Request / Response 对象的价值。</p>
        </aside>
      </section>

      <!-- 3. 执行流程与短路 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          执行流程：preHandle / postHandle / 短路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">一次完整请求可拆成 7 步。假设链上是 CORS → Auth → Log → Gzip，Target 是业务处理器：</p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600 text-sm leading-relaxed"><strong>客户端发送请求</strong>：FilterManager 创建 Request（和空的 Response 容器），交给 FilterChain。</div></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600 text-sm leading-relaxed"><strong>正序 preHandle</strong>：CORS → Auth → Log → Gzip 依次执行，每个过滤器可读/改 Request，也可提前写 Response。</div></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600 text-sm leading-relaxed"><strong>检查短路</strong>：某个 preHandle 返回 false（如 Auth 没查到 Token），立即停止，不再调用后续过滤器与 Target，直接返回错误响应。</div></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600 text-sm leading-relaxed"><strong>Target 执行业务</strong>：全部 preHandle 通过后，业务处理器拿到「干净」的请求，产出结果写入 Response。</div></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600 text-sm leading-relaxed"><strong>逆序 postHandle</strong>：Gzip → Log → Auth → CORS，与 preHandle 顺序正好相反，逐层包装响应。</div></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span><div class="text-slate-600 text-sm leading-relaxed"><strong>返回响应</strong>：最终 Response 交给客户端，FilterManager 统一释放资源。</div></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">7</span><div class="text-slate-600 text-sm leading-relaxed"><strong>异常兜底</strong>：任意阶段抛异常时，由最外层的异常过滤器统一转成标准错误响应（如 500 JSON）。</div></li>
        </ol>
        <div class="mb-4">
          <Code language="text" :code="flowDiagram" title="⏱️ 正常路径 vs 短路路径" :hiddenToolbar="true" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">为什么 postHandle 必须逆序？</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>包装 / 解包对称</strong>：preHandle 按「外层 → 内层」包装，postHandle 就要按「内层 → 外层」解开；Gzip 贴近 Target 才能合理压缩响应。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>计时正确</strong>：Log 在 pre 记录起点、post 记录结束，要包住 Auth 与 Gzip 的耗时，所以 Log 排在它们之前（pre 先、post 后）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>最外层兜底</strong>：CORS 要保证任何响应（包括下游 401）都带跨域头，就必须是最外层——pre 最先、post 最后。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>短路时不要「半途而废」：Auth 返回 false 后，FilterChain 必须立刻结束循环，不能继续调用后面的 preHandle 或 Target。
          如果是 OPTIONS 预检请求，CORS 应直接把 204 写进 Response 并返回 false，别让请求白白落到业务层。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>短路后的 postHandle 有两种流派：一是全部跳过（本页演示与核心代码采用，逻辑简单），
          二是回滚已执行的 preHandle（适合释放事务、临时文件等资源）。无论选哪种，<strong>必须在团队内约定一致并写进注释</strong>，否则会出现「日志耗时少了、审计重复」之类的隐蔽 bug。</p>
        </aside>
      </section>

      <!-- 4. 与责任链的关系与区别 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          与责任链模式：关系与区别
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多人第一次见拦截过滤器会问：「这不就是责任链吗？」——<strong>形似而神不同</strong>。
          责任链的核心是「<strong>谁来处理这个请求</strong>」：请求沿链传递，直到某个处理器接手并终结；
          拦截过滤器的核心是「<strong>处理前后所有过滤器都过一遍</strong>」：请求必须穿过整条管道，最终到达 Target（除非主动短路），响应还要沿原路返回。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left">
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比维度</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">责任链模式</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">拦截过滤器模式</th>
            </tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心问题</td><td class="px-4 py-2 border border-slate-200">由哪个处理器处理请求？</td><td class="px-4 py-2 border border-slate-200">处理前后要经过哪些通用逻辑？</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否所有节点都执行</td><td class="px-4 py-2 border border-slate-200">不是：某个节点处理完就停止</td><td class="px-4 py-2 border border-slate-200">是：所有过滤器都执行（除非短路）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">最终去处</td><td class="px-4 py-2 border border-slate-200">链尾可能「无人处理」，请求悬空</td><td class="px-4 py-2 border border-slate-200">一定落到 Target（或短路返回错误）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否响应回程</td><td class="px-4 py-2 border border-slate-200">没有统一的回程概念</td><td class="px-4 py-2 border border-slate-200">有：postHandle 按逆序返回</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点耦合</td><td class="px-4 py-2 border border-slate-200">每个节点持有「下一个」，形成单向链表</td><td class="px-4 py-2 border border-slate-200">过滤器彼此独立，由 FilterChain 统一驱动</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</td><td class="px-4 py-2 border border-slate-200">审批流、日志级别处理、异常捕获、客服升级</td><td class="px-4 py-2 border border-slate-200">Web 中间件、网关鉴权、axios 拦截器、gRPC 拦截器</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="chainVsFilterDiagram" title="🔍 责任链 vs 拦截过滤器：流向对比" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者并非水火不容：<strong>拦截过滤器常用责任链式的链表结构实现</strong>，而现代框架（Express、ASP.NET Core、Go http middleware、Servlet Filter）
          把两者融合成了「<strong>洋葱模型</strong>」：请求穿过所有层，每层在调用 next 前后各做一点事。
          一句话记：<strong>责任链回答「谁来做」，拦截过滤器回答「做前后要套什么壳」</strong>。
        </p>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>若被问到「拦截过滤器和装饰器模式的区别」：装饰器是在装配期给单个对象叠加能力，
          拦截过滤器面向每次请求，可在运行时根据内容短路、改头、记耗时，并且带 postHandle 回程。两者都用了包装思想，但关注点不同。</p>
        </aside>
      </section>

      <!-- 5. 详细适用场景 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          详细适用场景
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          拦截过滤器的本质是「<strong>横切逻辑的集中编排</strong>」。只要发现多个地方都在重复做同一件与业务无关的事，就该考虑把它搬进过滤器链。
          下面从四个开发视角说明：何时用、何时别用、最容易用错的地方。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发（Vue / React）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          <strong>axios 拦截器</strong>管 HTTP 请求/响应（Token 注入、统一错误提示、loading 计数），<strong>Vue Router 导航守卫</strong>管页面跳转（登录校验、权限、埋点），
          <strong>Express / Koa / Next.js middleware</strong> 管 SSR 请求。典型顺序：请求拦截器按「日志 → 鉴权 → 重试」注册；响应拦截器自动逆序，「统一错误处理」通常最后注册（最先接触原始响应）。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">所有接口都要带 Token / 统一处理 401、集中统计请求耗时或 loading、路由跳转前统一鉴权、SSR 统一设置安全响应头。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">只有 1~2 个接口要特殊处理时，直接在该请求里加 header 更直观；组件内部展示逻辑（按钮禁用）别塞进拦截器；拦截器里别做重计算或弹窗链。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">拦截器里循环依赖 router 导致死循环；多个拦截器重复弹错误提示；业务字段转换散落在多个拦截器；抛异常未处理导致 Promise 链静默失败。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          Go 的 <strong>net/http middleware</strong> 是最经典的落地形态：认证（JWT 校验、塞 context）、访问日志、Recovery（panic 转 500）、CORS、限流、请求 ID、压缩响应。
          统一使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code> 签名，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Chain(handler, mw...)</code> 装配；
          gRPC 侧对应 <strong>UnaryInterceptor / StreamInterceptor</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 后端场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">认证鉴权、跨域、请求日志、panic 恢复、限流熔断、请求 ID 透传、响应压缩——横跨几十个 handler 且与业务无关。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">强依赖具体业务参数的校验（下单前查库存）放 service 层；事务管理别塞进通用中间件；纯内部 RPC 服务不必硬套网关式中间件。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">短路后忘记 return，继续调用 next 写入两次响应；请求级状态存到全局变量造成数据竞争；顺序写反（日志在 Recovery 外层导致 panic 日志丢失）；高吞吐场景乱做全量响应缓冲。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          <strong>网络层</strong>收到服务器消息后，先经过会话校验、格式校验、版本号校验、反作弊阈值检查、限流与重放过滤，再交给玩法系统；
          <strong>输入层</strong>同理：玩家点击/按键 → 状态校验（弹窗是否打开、角色是否存活）→ 游戏逻辑 → 返回结果触发提示音/震动。
          Godot+C# 可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;IMessageFilter&gt;</code> 或 Autoload 单例显式实现。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">服务器消息统一校验（登录态、序列号、字段合法性）、反作弊指纹、输入前状态校验、聊天敏感词过滤、断线重连后的消息去重。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">每帧都会触发的高频纯数据查询（如碰撞检测）不要走过滤器链——每层虚调用与分配会吃掉帧预算；一次性逻辑也别硬套链。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">在网络回调里直接改节点状态，应经管道校验后统一派发；过滤器里 LINQ 分配/字符串拼接导致 GC 抖动；把「权威校验」全交给客户端过滤器而服务端不复验。</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          CI/CD 流水线（代码检查 → 单测 → 构建 → 安全扫描 → 部署）、API 网关（Nginx / Kong / Envoy 插件链）、
          消息队列消费者（反序列化 → 幂等检查 → 鉴权 → 业务处理 → 指标上报）、文档发布（敏感词扫描 → 格式校验 → 生成资源），都是拦截过滤器的影子。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工程场景说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-4 py-2 border border-slate-200">多个独立步骤按固定顺序处理同一份输入，任意一步失败即终止后续；步骤需能独立开关或插入。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-red-600">何时别用</td><td class="px-4 py-2 border border-slate-200">步骤之间需要复杂分支或并行聚合时，用工作流引擎/状态机更清晰；只有两步且几乎不变时顺序写函数调用就够。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">常见误用</td><td class="px-4 py-2 border border-slate-200">把后处理错写成和预处理同序；没记录每一步的进出日志，出问题不知在哪层被拦；禁用某环节后没回归验证整条链路。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <strong>Vite 插件</strong> 也是一条拦截过滤器链：每个插件都能在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform</code> 阶段处理源码，返回 null 表示放行、返回结果表示改写；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">enforce: 'pre' | 'post'</code> 控制执行顺序，和 FilterManager 手动排列过滤器顺序是同一个诉求。</p>
        </aside>
      </section>

      <!-- 6. 动画一：请求/响应管道 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          🎬 动画一：请求 / 响应管道
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          点击「播放请求」观察 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GET /api/orders</code> 的完整旅程：
          <strong>preHandle 从左到右</strong>经过「认证 → 日志 → 编码」到达 Target，再<strong>postHandle 从右到左</strong>逆序返回。
          点「切换无 Token」再播放，认证过滤器会在 preHandle 阶段直接<strong>短路</strong>，后续节点变灰跳过，401 立即返回。
        </p>
        <div class="bg-slate-50 rounded-xl border border-slate-200 p-4 mb-4">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="playAf" :disabled="afRunning" class="px-4 py-2 bg-cyan-600 text-white text-sm font-medium rounded-lg hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">▶ 播放请求</button>
            <button @click="toggleAfToken" class="px-3 py-2 text-sm font-medium rounded-lg border active:scale-95 transition-all duration-150" :class="afMissingToken ? 'bg-red-50 text-red-700 border-red-300 hover:bg-red-100' : 'bg-emerald-50 text-emerald-700 border-emerald-300 hover:bg-emerald-100'">{{ afMissingToken ? '🔓 当前：无 Token（会短路）' : '🔐 当前：有 Token（正常放行）' }}</button>
            <button @click="resetAf" class="px-3 py-2 bg-white border border-slate-300 text-slate-600 text-sm rounded-lg hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2 py-1 rounded-full">阶段：{{ afPhaseText }}</span>
            <span class="px-2 py-1 rounded-full" :class="afPhase === 'rejected' ? 'bg-red-100 text-red-700' : afPhase === 'done' ? 'bg-emerald-100 text-emerald-700' : afPhase === 'idle' ? 'bg-white text-slate-500 border border-slate-200' : 'bg-cyan-100 text-cyan-700'">状态：{{ afStatus }}</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2 py-1 rounded-full">📦 已执行过滤器：{{ afExecutedCount }} / 3</span>
          </div>
          <div class="overflow-x-auto">
            <div class="relative bg-white rounded-xl border border-slate-200 px-2 pt-11 pb-4 overflow-hidden min-w-[620px]">
              <div v-if="afPacket.visible" class="absolute top-2 z-10 transition-all duration-500 ease-in-out -translate-x-1/2" :style="{ left: afPacket.pos + '%' }">
                <div class="px-2 py-1 rounded-full text-[11px] font-semibold text-white whitespace-nowrap shadow transition-all duration-300" :class="afPacket.kind === 'request' ? 'bg-blue-500' : afPacket.kind === 'response' ? 'bg-emerald-500' : 'bg-red-500'">{{ afPacket.kind === 'request' ? '📨 请求' : afPacket.kind === 'response' ? '📦 响应' : '⛔ 401' }}</div>
              </div>
              <div class="grid grid-cols-5 gap-1 items-center">
                <div v-for="n in afNodes" :key="n.id" class="flex flex-col items-center px-1">
                  <div class="w-full rounded-lg border-2 px-1 py-2 text-center transition-all duration-500" :class="n.boxClass">
                    <div class="text-lg">{{ n.icon }}</div>
                    <div class="text-[11px] font-semibold text-slate-700">{{ n.name }}</div>
                    <div class="text-[10px] text-slate-500">{{ n.sub }}</div>
                  </div>
                </div>
              </div>
              <div class="flex justify-between mt-3 text-[10px] text-slate-400 px-2">
                <span>⬅ 响应：postHandle 逆序返回</span>
                <span>请求：preHandle 正序前进 ➡</span>
              </div>
            </div>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mt-3">
            <div class="bg-slate-900 rounded-xl p-3 h-44 overflow-y-auto font-mono text-xs leading-relaxed">
              <p v-if="afLogs.length === 0" class="text-slate-500">点击「播放请求」查看每一步的执行日志…</p>
              <p v-for="(line, i) in afLogs" :key="i" :class="i === afLogs.length - 1 ? 'text-cyan-300' : 'text-slate-300'">{{ i + 1 }}. {{ line }}</p>
            </div>
            <div class="bg-white border border-slate-200 rounded-xl p-3 text-xs leading-relaxed text-slate-600">
              <p class="font-semibold text-slate-800 mb-1">🎯 当前观察点</p>
              <p class="mb-2">{{ afStatus }}</p>
              <p class="font-semibold text-slate-800 mb-1">🔍 过滤器职责</p>
              <p>🔐 <strong>认证</strong>：pre 校验 Token，post 写审计头</p>
              <p>📝 <strong>日志</strong>：pre 开始计时，post 记录耗时</p>
              <p>🗜️ <strong>编码</strong>：pre 解析请求体，post 压缩响应</p>
              <p class="mt-2 text-slate-500">短路时：auth 写 401 并返回 false，后续节点全部跳过。</p>
            </div>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 观察重点：</strong>有 Token 时 3 个过滤器的 preHandle 与 postHandle 都触发（6 次钩子调用）；
          无 Token 时 postHandle <strong>一次都没有执行</strong>，日志过滤器也无法记录 401 的耗时——这就是为什么有些框架要求「短路时也要回滚已执行的 postHandle」。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>动画里请求包和响应包走同一条路线，只是方向相反。真实系统中 postHandle 拿到的 Response 已是被 Target 和内层过滤器加工过的版本，
          外层过滤器可以在它之上再加头、再压缩、再记日志——像套娃一样一层层包回来。</p>
        </aside>
      </section>

      <!-- 7. 动画二：过滤器注册与顺序 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          🎬 动画二：过滤器注册、开关与顺序
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          过滤器链最灵活的地方在于：<strong>启用/禁用一个过滤器、调整注册顺序</strong>，都会改变请求实际走过的路径与总耗时。
          试着关闭「认证」、把「Gzip」挪到「Auth」前面，或用「推荐顺序 / 错误顺序」预设，再点「重新播放请求流」，
          观察灰色节点被跳过、日志与总耗时如何变化，以及下方给出的顺序体检结果。
        </p>
        <div class="bg-slate-50 rounded-xl border border-slate-200 p-4 mb-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-3">
            <div v-for="(f, idx) in regFilters" :key="f.id" class="rounded-lg border-2 bg-white p-2 flex items-center justify-between gap-2 transition-all duration-300" :class="f.enabled ? 'border-cyan-300' : 'border-slate-200 opacity-60'">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-lg">{{ f.icon }}</span>
                <div class="min-w-0">
                  <p class="text-xs font-semibold text-slate-800 truncate">{{ f.name }}</p>
                  <p class="text-[10px] text-slate-500">pre {{ f.preCost }}ms · post {{ f.postCost }}ms</p>
                </div>
              </div>
              <div class="flex items-center gap-1 shrink-0">
                <button @click="moveReg(idx, -1)" :disabled="regRunning || idx === 0" class="w-6 h-6 rounded border border-slate-300 text-slate-600 text-xs hover:bg-slate-100 active:scale-95 transition-all duration-150 disabled:opacity-30" title="上移">↑</button>
                <button @click="moveReg(idx, 1)" :disabled="regRunning || idx === regFilters.length - 1" class="w-6 h-6 rounded border border-slate-300 text-slate-600 text-xs hover:bg-slate-100 active:scale-95 transition-all duration-150 disabled:opacity-30" title="下移">↓</button>
                <button @click="toggleReg(f)" :disabled="regRunning" class="px-2 h-6 rounded text-[11px] font-medium active:scale-95 transition-all duration-150 disabled:opacity-40" :class="f.enabled ? 'bg-emerald-100 text-emerald-700 hover:bg-emerald-200' : 'bg-slate-200 text-slate-500 hover:bg-slate-300'">{{ f.enabled ? '启用' : '禁用' }}</button>
              </div>
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="playReg" :disabled="regRunning" class="px-4 py-2 bg-cyan-600 text-white text-sm font-medium rounded-lg hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">▶ 重新播放请求流</button>
            <button @click="applyRegPreset('good')" :disabled="regRunning" class="px-3 py-2 bg-emerald-50 text-emerald-700 border border-emerald-300 text-sm rounded-lg hover:bg-emerald-100 active:scale-95 transition-all duration-150 disabled:opacity-40">✅ 推荐顺序</button>
            <button @click="applyRegPreset('bad')" :disabled="regRunning" class="px-3 py-2 bg-red-50 text-red-700 border border-red-300 text-sm rounded-lg hover:bg-red-100 active:scale-95 transition-all duration-150 disabled:opacity-40">❌ 错误顺序</button>
            <button @click="resetReg" class="px-3 py-2 bg-white border border-slate-300 text-slate-600 text-sm rounded-lg hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2 py-1 rounded-full">阶段：{{ regPhaseText }}</span>
            <span class="px-2 py-1 rounded-full font-mono" :class="regRunning ? 'bg-cyan-100 text-cyan-700' : 'bg-white border border-slate-200 text-slate-600'">⏱️ 预计总耗时：{{ regTotalCost }}ms</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2 py-1 rounded-full">🧩 启用节点：{{ regEnabledCount }} / 4</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2 py-1 rounded-full">状态：{{ regStatus }}</span>
          </div>
          <div class="overflow-x-auto mb-3">
            <div class="relative bg-white rounded-xl border border-slate-200 px-2 pt-11 pb-4 overflow-hidden min-w-[680px]">
              <div v-if="regPacket.visible" class="absolute top-2 z-10 transition-all duration-500 ease-in-out -translate-x-1/2" :style="{ left: regPacket.pos + '%' }">
                <div class="px-2 py-1 rounded-full text-[11px] font-semibold text-white whitespace-nowrap shadow transition-all duration-300" :class="regPacket.kind === 'request' ? 'bg-blue-500' : 'bg-emerald-500'">{{ regPacket.kind === 'request' ? '📨 请求' : '📦 响应' }}</div>
              </div>
              <div class="grid grid-cols-6 gap-1 items-center">
                <div v-for="n in regNodes" :key="n.id" class="flex flex-col items-center px-1">
                  <div class="w-full rounded-lg border-2 px-1 py-2 text-center transition-all duration-500" :class="n.boxClass">
                    <div class="text-lg">{{ n.icon }}</div>
                    <div class="text-[11px] font-semibold text-slate-700 truncate">{{ n.name }}</div>
                    <div class="text-[10px] text-slate-500">{{ n.sub }}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="bg-white border border-slate-200 rounded-xl p-3 mb-3">
            <p class="text-xs font-semibold text-slate-700 mb-2">🔗 当前执行序列</p>
            <div class="flex flex-wrap items-center gap-1">
              <template v-for="(item, i) in regSequence" :key="i">
                <span class="px-2 py-0.5 rounded text-[11px] font-mono transition-all duration-300" :class="item === 'Client' ? 'bg-slate-100 text-slate-600' : item === 'Target' ? 'bg-cyan-100 text-cyan-700' : item.includes('pre') ? 'bg-blue-50 text-blue-700' : 'bg-emerald-50 text-emerald-700'">{{ item }}</span>
                <span v-if="i !== regSequence.length - 1" class="text-slate-300 text-xs">{{ regIsForward(i) ? '→' : '←' }}</span>
              </template>
            </div>
            <p class="text-[11px] text-slate-500 mt-2">前半段（→）为 preHandle 正序，后半段（←）为 postHandle 逆序。</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            <div class="bg-white border border-slate-200 rounded-xl p-3">
              <p class="text-xs font-semibold text-slate-700 mb-2">🩺 顺序体检</p>
              <ul class="space-y-1">
                <li v-for="(w, i) in regWarnings" :key="i" class="text-xs leading-relaxed flex items-start gap-1" :class="w.ok ? 'text-emerald-700' : 'text-amber-700'">
                  <span class="mt-0.5">{{ w.ok ? '✅' : '⚠️' }}</span><span>{{ w.text }}</span>
                </li>
              </ul>
            </div>
            <div class="bg-slate-900 rounded-xl p-3 h-40 overflow-y-auto font-mono text-xs leading-relaxed">
              <p v-if="regLogs.length === 0" class="text-slate-500">点击「重新播放请求流」查看执行日志…</p>
              <p v-for="(line, i) in regLogs" :key="i" :class="i === regLogs.length - 1 ? 'text-cyan-300' : 'text-slate-300'">{{ i + 1 }}. {{ line }}</p>
            </div>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>顺序错误往往不报错，却会悄悄破坏功能。比如 Gzip 放在 Auth 前面：
          preHandle 先压缩请求再认证，postHandle 却变成「先压缩、后认证」——认证过滤器想往响应头写审计信息时，响应已被压成二进制。
          这类问题很难在单测里暴露，必须靠<strong>明确约定顺序 + 启动时校验</strong>预防。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>注册顺序的经验法则：<strong>外到内 = 通用 → 具体 → 业务</strong>。
          跨域、请求 ID、日志这类最外层最先进入；认证、限流居中；编码、参数解析贴近 Target。回程自动反过来，于是日志能记全链路耗时、CORS 能兜住所有响应。</p>
        </aside>
      </section>

      <!-- 8. 实现代码 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实现代码：从零搭建一条过滤器链
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先用 TypeScript 写出经典结构（Request/Response、Filter、FilterChain、FilterManager），再补上具体过滤器与装配示例，
          最后看它在真实框架中的写法：前端 axios / Vue Router，以及后端 Go middleware / gRPC interceptor。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">① 核心接口：Request / Response / Filter / FilterChain / FilterManager</h3>
        <div class="mb-4">
          <Code language="ts" :code="coreCode" title="intercepting-filter.ts" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">② 具体过滤器：CORS、认证、日志、压缩</h3>
        <div class="mb-4">
          <Code language="ts" :code="filtersCode" title="filters.ts" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed text-sm">
          要点：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">preHandle</code> 返回 boolean，false 即短路；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">postHandle</code> 不返回值，由 FilterManager 逆序调用；
          所有过滤器共享同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">req / res</code> 上下文，所以 Auth 写入的
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x-user</code> 能被后置审计逻辑读到。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">③ 前端落地：axios 拦截器 + Vue Router 导航守卫</h3>
        <div class="mb-4">
          <Code language="ts" :code="frontendCode" title="frontend-interceptors.ts" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 注意对应关系：</strong>axios 的 request 拦截器按<strong>注册顺序</strong>执行（正序，像 preHandle），
          response 拦截器按<strong>注册逆序</strong>执行（像 postHandle）。Vue Router 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">beforeEach</code> 返回 false 或路由对象就是短路。</p>
        </aside>
        <h3 class="text-md font-semibold text-slate-700 mb-2">④ 后端落地：Go HTTP Middleware + gRPC Interceptor</h3>
        <div class="mb-4">
          <Code language="go" :code="goCode" title="middleware.go" />
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 中间件没有显式的 postHandle 方法，它的后处理就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">next.ServeHTTP(w, r)</code> 之后的代码。
            由于 defer 会在函数返回时执行，也可以写成 <code class="bg-teal-100 px-1 rounded text-xs font-mono">defer logCost()</code> 保证下游 panic 也记录耗时——这是 Go 版的逆序收尾。
            gRPC 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">grpc.ChainUnaryInterceptor</code> 则按注册顺序串联，语义与 FilterChain 完全一致。</p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-2">✅ 做得对的地方</p>
            <ul class="space-y-2 text-xs text-emerald-800 leading-relaxed">
              <li>▸ 每个过滤器只负责一件事，命名即职责（AuthFilter / CorsFilter）。</li>
              <li>▸ 请求级状态放 req 上下文或闭包，不放共享实例字段。</li>
              <li>▸ 启动时校验顺序，集成测试覆盖「带 Token / 无 Token / OPTIONS 预检」三条路径。</li>
              <li>▸ 短路时写完整响应（状态码 + 标准 JSON），立即 return。</li>
            </ul>
          </div>
          <div class="bg-red-50 border border-red-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-red-800 mb-2">❌ 常见反模式</p>
            <ul class="space-y-2 text-xs text-red-800 leading-relaxed">
              <li>▸ 把业务逻辑（下单后发短信）塞进过滤器，复用时四处耦合。</li>
              <li>▸ 共享实例上记录耗时起点，并发请求互相覆盖。</li>
              <li>▸ 重复提示同一错误：axios 拦截器提示 401，组件里又提示一次。</li>
              <li>▸ 过度设计：只有两个接口的项目也搞插件化框架。</li>
            </ul>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：短路后继续往下走。</strong><br/>
          Express 里忘记写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">return</code>、Go 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">http.Error</code> 后还调用 next，会导致请求被处理两次、响应头被写两次
          （Go 直接报 <code class="bg-amber-100 px-1 rounded text-xs font-mono">superfluous response.WriteHeader call</code>），或客户端收到 401 后又收到一段 200 的漏网数据。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：在共享实例上存请求级状态。</strong><br/>
          把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">startAt = Date.now()</code> 写在过滤器实例字段里，并发下必出 bug：两个请求交错执行时后者覆盖前者的 startAt，
          日志耗时变成负数或随机值。正确做法是把开始时间挂在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">req.context</code> 或局部闭包上。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：顺序写反。</strong><br/>
          CORS 放在 Auth 后面，未登录的 401 就不带跨域头，浏览器报 CORS 错误，用户看到的不是「请登录」而是「网络异常」；
          Log 放在 Gzip 后面会漏记压缩耗时。口诀：<strong>CORS / 日志最外层，认证居中，编码压缩最内层</strong>。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>为每个过滤器写独立单测：构造假 Target 记录是否被调用，分别断言「放行」「短路」「post 执行顺序」。
          过滤器通过 Request/Response 解耦，直接用请求对象调用即可测试，不需要启动整个框架。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>真实项目优先用框架自带机制（axios 拦截器、路由守卫、Go middleware、gRPC interceptor、NestJS Guards/Interceptors），
          只有框架不提供或需要高度定制（游戏网络协议管道、自定义网关）时才手写 FilterManager。理解模式是为了「用得对」，而不是「每处都自己造」。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          拦截过滤器模式用一条<strong>可插拔的管道</strong>收纳所有横切关注点：请求在 preHandle 阶段正序通过过滤器，到达 Target 执行业务，
          响应在 postHandle 阶段逆序返回；任何过滤器都可以在 preHandle 返回 false 来短路，把请求挡在业务之外。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>角色</strong>：FilterManager 装配调度；FilterChain 管顺序与双向执行；Filter 单一职责；Target 只管业务；Request/Response 是全链上下文。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与责任链的区别</strong>：责任链是「找到处理者就停」，拦截过滤器是「所有过滤器都过一遍（除非短路），响应还要走回程」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>顺序法则</strong>：CORS / 请求 ID / 日志在外层，认证鉴权在中层，编码压缩贴近 Target；postHandle 自动逆序。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>落地形态</strong>：前端 axios 拦截器 + 路由守卫；后端 Go net/http middleware + gRPC interceptor；游戏网络消息过滤与输入校验管道。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>避坑</strong>：短路立刻 return、请求级状态别放共享实例、顺序可校验、过滤器保持无业务。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            记成一句话：<strong>拦截过滤器 ≈ 前端请求的「洋葱模型」</strong>。请求从外往里剥（提交拦截器 / beforeEach），响应从里往外包（响应拦截器 / afterEach），任何一层都能提前喊停。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 里，它就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code> 的层层包装，或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">grpc.UnaryServerInterceptor</code>。
            记住：<code class="bg-teal-100 px-1 rounded text-xs font-mono">next.ServeHTTP</code> 之前是 preHandle，之后是 postHandle，不调用 next 就是短路。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            下次过安检时想想这条链：证件、行李、人身三道检查按顺序来，哪道不通过就立刻终止；过了安检登机（Target），下飞机再按相反顺序取行李、过边检。
            机场可以随时增减检查口，而不改变航班起降流程——这就是可插拔过滤器的价值。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Prototype'" text="← 上一节：原型模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'MVC'" text="下一节：MVC、MVP、MVVM 架构模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed, onUnmounted } from 'vue'
import { Code, Nav, Link } from 'components'

// ========== 目录 ==========
const navList = [
  { id: "sec-1", name: "概念与解决的问题" },
  { id: "sec-2", name: "结构与角色" },
  { id: "sec-3", name: "执行流程与短路" },
  { id: "sec-4", name: "与责任链的关系" },
  { id: "sec-5", name: "详细适用场景" },
  { id: "sec-6", name: "动画一：请求/响应管道" },
  { id: "sec-7", name: "动画二：注册与顺序" },
  { id: "sec-8", name: "实现代码" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

// ========== 示意图文本 ==========
const conceptDiagram = `Client ──► FilterManager ──► FilterChain ──► Target（业务）
                 │                │
                 │          [CORS] → [Auth] → [Log] → [Gzip]
                 ▼                ▼
          handle(req)       preHandle 正序 → Target → postHandle 逆序

横切关注点：认证、日志、跨域、压缩、限流、参数校验、请求 ID……
它们不属于业务，却每个接口都要 —— 统一交给过滤器链`

const structureDiagram = `               ┌──────────────┐
  Client ───►  │ FilterManager │  持有 FilterChain，对外暴露 handle(req)
               └──────┬───────┘
                      │ 驱动
                      ▼
               ┌──────────────┐
               │  FilterChain  │  filters: [CORS, Auth, Log, Gzip]
               └──────┬───────┘
        preHandle 正序 │             ▲ postHandle 逆序
                      ▼             │
   ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐
   │ Client │──►│ CORS   │──►│ Auth   │──►│ Log    │──►│ Target │
   │        │◄──│ post   │◄──│ post   │◄──│ post   │◄──│ 业务   │
   └────────┘   └────────┘   └────────┘   └────────┘   └────────┘
                      │
              短路：Auth preHandle 返回 false
                      └──► 立即返回 401，后续节点与 Target 全部跳过`

const flowDiagram = `正常路径（洋葱模型）
Client ──► [CORS pre] ─► [Auth pre] ─► [Log pre] ─► [Gzip pre] ─► Target
Client ◄── [CORS post] ◄─ [Auth post] ◄─ [Log post] ◄─ [Gzip post] ◄─ 响应

短路路径（Auth pre 返回 false）
Client ──► [CORS pre] ─► [Auth pre  ✗ 401] ──╳ 后续 pre / Target / post 全部跳过
Client ◄── 401 Unauthorized（立即返回）

OPTIONS 预检短路（CORS pre 返回 false）
Client ──► [CORS pre  ✓ 写 204] ──╳ 不进入 Auth / Log / Target
Client ◄── 204 No Content`

const chainVsFilterDiagram = `责任链：谁来处理？
Client ──► [Handler A 不处理] ──► [Handler B 处理 ✓] ──╳ 结束（C 不会执行）

拦截过滤器：处理前后各过一遍
Client ──► [CORS] ──► [Auth] ──► [Log] ──► Target ──► 响应
Client ◄── [CORS post] ◄─ [Auth post] ◄─ [Log post] ◄──┘

融合形态（Go middleware / Express / Servlet）：
        pre                pre               pre
Client ──► mw1 ──► next ──► mw2 ──► next ──► handler
Client ◄── mw1 ◄── return ◄─ mw2 ◄── return ◄─ 响应
              post              post`

// ========== 代码示例 ==========
const coreCode = `interface HttpRequest { method: string; path: string; headers: Record<string, string>; body?: unknown }
interface HttpResponse { status: number; headers: Record<string, string>; body: unknown }

// 过滤器：只关心 pre / post 两个钩子
interface Filter {
  name: string
  // 返回 false = 短路：后续过滤器与 Target 都不再执行
  preHandle(req: HttpRequest, res: HttpResponse): boolean
  // 到达 Target 的请求，回程才会逆序调用
  postHandle(req: HttpRequest, res: HttpResponse): void
}

class FilterChain {
  private filters: Filter[] = []
  use(filter: Filter): this { this.filters.push(filter); return this }
  // 正序 preHandle，任意一步返回 false 立刻中断
  runPre(req: HttpRequest, res: HttpResponse): boolean {
    for (const filter of this.filters) {
      if (!filter.preHandle(req, res)) return false
    }
    return true
  }
  // 逆序 postHandle：从最后一个过滤器开始
  runPost(req: HttpRequest, res: HttpResponse): void {
    for (let i = this.filters.length - 1; i >= 0; i--) this.filters[i].postHandle(req, res)
  }
}

class FilterManager {
  private chain = new FilterChain()
  constructor(private target: (req: HttpRequest) => HttpResponse) {}
  addFilter(filter: Filter): this { this.chain.use(filter); return this }

  handle(req: HttpRequest): HttpResponse {
    const res: HttpResponse = { status: 200, headers: {}, body: null }
    // 1. preHandle 正序；false 即短路，直接返回过滤器写好的响应
    if (!this.chain.runPre(req, res)) return res
    // 2. 所有 preHandle 通过，调用 Target 执行业务
    const targetRes = this.target(req)
    res.status = targetRes.status
    res.headers = { ...res.headers, ...targetRes.headers }
    res.body = targetRes.body
    // 3. postHandle 逆序包装响应
    this.chain.runPost(req, res)
    return res
  }
}`

const filtersCode = `// 跨域：最外层；OPTIONS 预检直接短路
class CorsFilter implements Filter {
  name = 'cors'
  preHandle(req: HttpRequest, res: HttpResponse): boolean {
    res.headers['Access-Control-Allow-Origin'] = '*'
    res.headers['Access-Control-Allow-Headers'] = 'Authorization, Content-Type'
    if (req.method === 'OPTIONS') { res.status = 204; return false }
    return true
  }
  postHandle(_req: HttpRequest, _res: HttpResponse): void {}
}

// 认证：失败短路返回 401，成功把用户写入请求头
class AuthFilter implements Filter {
  name = 'auth'
  constructor(private verify: (req: HttpRequest) => string | null) {}
  preHandle(req: HttpRequest, res: HttpResponse): boolean {
    const user = this.verify(req)
    if (!user) { res.status = 401; res.body = { code: 401, message: 'unauthorized' }; return false }
    req.headers['x-user'] = user
    return true
  }
  postHandle(req: HttpRequest, res: HttpResponse): void {
    res.headers['x-audit-user'] = req.headers['x-user'] || 'anonymous'
  }
}

// 日志：pre 记起点，post 算耗时（生产环境起点应存请求上下文）
class LoggingFilter implements Filter {
  name = 'log'
  private startedAt = 0
  preHandle(req: HttpRequest): boolean { this.startedAt = Date.now(); console.log('[req] ' + req.method + ' ' + req.path); return true }
  postHandle(req: HttpRequest, res: HttpResponse): void {
    console.log('[res] ' + res.status + ' ' + req.path + ' ' + (Date.now() - this.startedAt) + 'ms')
  }
}

// 压缩：贴近 Target，post 阶段压缩响应体
class GzipFilter implements Filter {
  name = 'gzip'
  preHandle(_req: HttpRequest): boolean { return true }
  postHandle(_req: HttpRequest, res: HttpResponse): void {
    if (String(res.body ?? '').length > 1024) res.headers['Content-Encoding'] = 'gzip'
  }
}

// 装配：CORS → Auth → Log → Gzip
const manager = new FilterManager((req) => req.path === '/api/orders'
  ? { status: 200, headers: {}, body: [{ id: 1, amount: 99 }] }
  : { status: 404, headers: {}, body: { message: 'not found' } })

manager
  .addFilter(new CorsFilter())
  .addFilter(new AuthFilter((req) => req.headers['authorization'] === 'Bearer good-token' ? 'user-42' : null))
  .addFilter(new LoggingFilter())
  .addFilter(new GzipFilter())

const ok = manager.handle({ method: 'GET', path: '/api/orders', headers: { authorization: 'Bearer good-token' } })
// [req] GET /api/orders → [res] 200 /api/orders 1ms → ok.headers 含 x-audit-user: user-42

const denied = manager.handle({ method: 'GET', path: '/api/orders', headers: {} })
// [req] GET /api/orders → denied.status = 401；postHandle 未执行，没有 [res] 日志与 x-audit-user

const preflight = manager.handle({ method: 'OPTIONS', path: '/api/orders', headers: {} })
// 204：Auth / Target 均未执行`

const frontendCode = `import axios from 'axios'
import { createRouter, createWebHistory } from 'vue-router'

// 1. axios 拦截器：request 正序（preHandle），response 逆序（postHandle）
const http = axios.create({ baseURL: '/api', timeout: 5000 })

http.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) config.headers.Authorization = 'Bearer ' + token
  return config
})

http.interceptors.response.use(
  (res) => res.data,
  (err) => {
    if (err.response?.status === 401) {
      localStorage.removeItem('token')
      window.location.hash = '/login'
    }
    return Promise.reject(err) // 短路：后续 then 不执行
  },
)

// 2. Vue Router 导航守卫：beforeEach 返回 false/路由即短路
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', name: 'home', component: { template: '<div>home</div>' } },
    { path: '/login', name: 'login', component: { template: '<div>login</div>' } },
    { path: '/orders', name: 'orders', meta: { requiresAuth: true }, component: { template: '<div>orders</div>' } },
  ],
})

router.beforeEach((to) => {
  if (to.meta.requiresAuth && !localStorage.getItem('token')) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
  return true
})

// afterEach ≈ postHandle：只有放行后才执行
router.afterEach((to) => { document.title = String(to.meta.title || 'Learning') })

export { http, router }`

const goCode = `package middleware

import (
	"context"
	"log"
	"net/http"
	"strings"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/status"
)

// Middleware 是 Go 实现拦截过滤器的标准签名
type Middleware func(http.Handler) http.Handler

// Chain 把中间件串成洋葱：请求正序进入，响应逆序返回
func Chain(h http.Handler, mws ...Middleware) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- {
		h = mws[i](h)
	}
	return h
}

// Logging：pre 记录开始时间，post 记录耗时（defer 保证 panic 也记录）
func Logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		defer func() { log.Printf("%s %s cost=%dms", r.Method, r.URL.Path, time.Since(start).Milliseconds()) }()
		next.ServeHTTP(w, r)
	})
}

type userKey struct{}

// Auth：校验失败直接短路 401（不调用 next）
func Auth(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
		if token != "good-token" {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return // 短路
		}
		ctx := context.WithValue(r.Context(), userKey{}, "user-42")
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

// CORS：pre 写跨域头，OPTIONS 预检直接短路
func CORS(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Access-Control-Allow-Origin", "*")
		w.Header().Set("Access-Control-Allow-Headers", "Authorization, Content-Type")
		if r.Method == http.MethodOptions {
			w.WriteHeader(http.StatusNoContent)
			return
		}
		next.ServeHTTP(w, r)
	})
}

// 装配：CORS 在最外层，Logging 包住 Auth 与业务
func NewServer() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("/api/orders", func(w http.ResponseWriter, r *http.Request) {
		user, _ := r.Context().Value(userKey{}).(string)
		w.Header().Set("Content-Type", "application/json")
		w.Write([]byte("{\\"code\\":0,\\"user\\":\\"" + user + "\\"}"))
	})
	return Chain(mux, CORS, Logging, Auth)
}

// gRPC Unary Interceptor：结构与 FilterChain 一致
func AuthInterceptor(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
	md, _ := metadata.FromIncomingContext(ctx)
	if v := md.Get("authorization"); len(v) == 0 || v[0] != "Bearer good-token" {
		return nil, status.Error(codes.Unauthenticated, "missing token")
	}
	resp, err := handler(ctx, req) // preHandle 完成后调用 Target，返回途中即 post 时机
	log.Printf("grpc %s err=%v", info.FullMethod, err)
	return resp, err
}`

// ========== 动画通用辅助 ==========
type NodeState = 'idle' | 'pre' | 'post' | 'done' | 'rejected' | 'skipped'

function nodeBoxClass(state: NodeState): string {
  switch (state) {
    case 'pre': return 'border-cyan-400 bg-cyan-50 ring-4 ring-100 scale-105'
    case 'post': return 'border-emerald-400 bg-emerald-50 ring-4 ring-emerald-100 scale-105'
    case 'done': return 'border-emerald-300 bg-emerald-50'
    case 'rejected': return 'border-red-500 bg-red-50 ring-4 ring-red-100'
    case 'skipped': return 'border-slate-200 bg-slate-100 opacity-40'
    default: return 'border-slate-200 bg-slate-50'
  }
}

const STATE_LABELS: Record<NodeState, string> = {
  idle: '待命', pre: 'preHandle…', post: 'postHandle…', done: '✓ 完成', rejected: '✗ 拒绝', skipped: '跳过',
}
function nodeStateLabel(state: NodeState): string { return STATE_LABELS[state] }

// ========== 动画一：请求 / 响应管道 ==========
const afFilters = [
  { id: 'auth', name: '认证', icon: '🔐' },
  { id: 'log', name: '日志', icon: '📝' },
  { id: 'encode', name: '编码', icon: '🗜️' },
]
const afState = reactive<Record<string, NodeState>>({ auth: 'idle', log: 'idle', encode: 'idle', target: 'idle' })
const afPhase = ref<'idle' | 'request' | 'target' | 'response' | 'done' | 'rejected'>('idle')
const afStatus = ref('等待开始')
const afRunning = ref(false)
const afMissingToken = ref(false)
const afLogs = ref<string[]>([])
const afPacket = reactive({ visible: false, pos: 10, kind: 'request' as 'request' | 'response' | 'reject' })
let afTimers: number[] = []

const afPhaseText = computed(() => {
  const map: Record<string, string> = { idle: '待命', request: '请求 preHandle', target: 'Target 业务', response: '响应 postHandle', done: '完成', rejected: '已短路' }
  return map[afPhase.value] || afPhase.value
})
const afExecutedCount = computed(() => afFilters.filter((f) => ['done', 'pre', 'post', 'rejected'].includes(afState[f.id])).length)
const afNodes = computed(() => {
  const clientActive = afPacket.visible && afPacket.pos === 10
  return [
    { id: 'client', name: 'Client', icon: '💻', sub: '浏览器 / 调用方', boxClass: clientActive ? 'border-blue-400 bg-blue-50 ring-4 ring-blue-100' : 'border-slate-200 bg-slate-50' },
    ...afFilters.map((f) => ({ id: f.id, name: f.name, icon: f.icon, sub: nodeStateLabel(afState[f.id]), boxClass: nodeBoxClass(afState[f.id]) })),
    { id: 'target', name: 'Target', icon: '🎯', sub: nodeStateLabel(afState.target), boxClass: nodeBoxClass(afState.target) },
  ]
})

interface AfStep { pos: number; kind: 'request' | 'response' | 'reject'; phase: 'idle' | 'request' | 'target' | 'response' | 'done' | 'rejected'; status: string; log: string; states: Record<string, NodeState>; delay: number }
function afStep(pos: number, kind: AfStep['kind'], phase: AfStep['phase'], status: string, log: string, states: Record<string, NodeState>, delay = 650): AfStep {
  return { pos, kind, phase, status, log, states, delay }
}

function buildAfSteps(missing: boolean): AfStep[] {
  const steps: AfStep[] = [afStep(10, 'request', 'request', 'Client 发出请求，进入 FilterManager', '💻 Client 发起 GET /api/orders', {}, 500)]
  if (missing) {
    steps.push(
      afStep(30, 'request', 'request', '认证过滤器 preHandle：校验 Token', '🔐 认证 preHandle: 请求头没有 Authorization → 校验失败', { auth: 'pre' }, 750),
      afStep(30, 'reject', 'rejected', '❌ 认证短路：写入 401，跳过日志 / 编码 / Target', '⛔ 短路：auth 返回 false，log / encode / Target 全部跳过', { auth: 'rejected', log: 'skipped', encode: 'skipped', target: 'skipped' }, 900),
      afStep(10, 'reject', 'rejected', '401 Unauthorized 直接返回 Client（postHandle 未执行）', '↩ 401 Unauthorized 返回 Client；postHandle 一次也没执行', {}, 850),
    )
    return steps
  }
  steps.push(
    afStep(30, 'request', 'request', '认证 preHandle：Token 有效，写入 x-user', '🔐 认证 preHandle: 解析 JWT → user=42 ✓', { auth: 'pre' }, 650),
    afStep(50, 'request', 'request', '日志 preHandle：记录起始时间', '📝 日志 preHandle: t0 开始计时', { auth: 'done', log: 'pre' }, 650),
    afStep(70, 'request', 'request', '编码 preHandle：解析请求体', '🗜️ 编码 preHandle: 解析 JSON body', { log: 'done', encode: 'pre' }, 650),
    afStep(90, 'request', 'target', '🎯 Target 执行业务：查询订单 → 200 OK', '🎯 Target: 查询订单，生成响应 200 OK', { encode: 'done', target: 'pre' }, 750),
    afStep(70, 'response', 'response', '编码 postHandle：gzip 压缩响应体', '🗜️ 编码 postHandle: gzip 压缩响应', { encode: 'post', target: 'done' }, 650),
    afStep(50, 'response', 'response', '日志 postHandle：计算耗时', '📝 日志 postHandle: 耗时 12ms', { encode: 'done', log: 'post' }, 650),
    afStep(30, 'response', 'response', '认证 postHandle：写入审计信息', '🔐 认证 postHandle: 写入审计用户 user=42', { log: 'done', auth: 'post' }, 650),
    afStep(10, 'response', 'done', '✅ 响应返回 Client：200 OK', '✅ Client 收到 200 OK + 审计头 + gzip 编码', { auth: 'done' }, 650),
  )
  return steps
}

function clearAfTimers() { afTimers.forEach((t) => clearTimeout(t)); afTimers = [] }
function resetAf() {
  clearAfTimers()
  afRunning.value = false
  Object.keys(afState).forEach((k) => { afState[k] = 'idle' })
  afPhase.value = 'idle'
  afStatus.value = '等待开始'
  afLogs.value = []
  afPacket.visible = false
  afPacket.pos = 10
  afPacket.kind = 'request'
}
function applyAfStep(step: AfStep) {
  afPacket.visible = true
  afPacket.pos = step.pos
  afPacket.kind = step.kind
  afPhase.value = step.phase
  afStatus.value = step.status
  afLogs.value.push(step.log)
  Object.assign(afState, step.states)
}
function playAf() {
  resetAf()
  afRunning.value = true
  afPacket.visible = true
  let elapsed = 0
  buildAfSteps(afMissingToken.value).forEach((step) => {
    afTimers.push(window.setTimeout(() => applyAfStep(step), elapsed))
    elapsed += step.delay
  })
  afTimers.push(window.setTimeout(() => { afRunning.value = false; afPacket.visible = false }, elapsed + 500))
}
function toggleAfToken() { resetAf(); afMissingToken.value = !afMissingToken.value }

// ========== 动画二：过滤器注册与顺序 ==========
interface RegFilter { id: string; name: string; short: string; icon: string; enabled: boolean; preCost: number; postCost: number }
const regFilters = reactive<RegFilter[]>([
  { id: 'cors', name: '跨域 CorsFilter', short: 'CORS', icon: '🌐', enabled: true, preCost: 1, postCost: 1 },
  { id: 'auth', name: '认证 AuthFilter', short: 'Auth', icon: '🔐', enabled: true, preCost: 2, postCost: 1 },
  { id: 'log', name: '日志 LogFilter', short: 'Log', icon: '📝', enabled: true, preCost: 1, postCost: 1 },
  { id: 'gzip', name: '编码 GzipFilter', short: 'Gzip', icon: '🗜️', enabled: true, preCost: 1, postCost: 3 },
])
const regState = reactive<Record<string, NodeState>>({ cors: 'idle', auth: 'idle', log: 'idle', gzip: 'idle', target: 'idle' })
const regPhase = ref<'idle' | 'request' | 'target' | 'response' | 'done'>('idle')
const regStatus = ref('等待开始')
const regRunning = ref(false)
const regLogs = ref<string[]>([])
const regPacket = reactive({ visible: false, pos: 8.3, kind: 'request' as 'request' | 'response' })
let regTimers: number[] = []

const regPhaseText = computed(() => {
  const map: Record<string, string> = { idle: '待命', request: '请求 preHandle', target: 'Target 业务', response: '响应 postHandle', done: '完成' }
  return map[regPhase.value] || regPhase.value
})
const regEnabledCount = computed(() => regFilters.filter((f) => f.enabled).length)
const regTotalCost = computed(() => regFilters.filter((f) => f.enabled).reduce((sum, f) => sum + f.preCost + f.postCost, 0) + 5)
const regSequence = computed(() => {
  const enabled = regFilters.filter((f) => f.enabled)
  const list = ['Client']
  enabled.forEach((f) => list.push(f.short + '·pre'))
  list.push('Target')
  ;[...enabled].reverse().forEach((f) => list.push(f.short + '·post'))
  list.push('Client')
  return list
})
// 前半段为正向（→），Target 之后为回程（←）
function regIsForward(index: number): boolean {
  return index < regFilters.filter((f) => f.enabled).length + 1
}

const regNodes = computed(() => {
  const clientActive = regPacket.visible && regPacket.pos === 8.3
  return [
    { id: 'client', name: 'Client', icon: '💻', sub: '请求 / 响应', boxClass: clientActive ? 'border-blue-400 bg-blue-50 ring-4 ring-blue-100' : 'border-slate-200 bg-slate-50' },
    ...regFilters.map((f) => ({
      id: f.id, name: f.short, icon: f.icon,
      sub: f.enabled ? nodeStateLabel(regState[f.id]) : '已禁用',
      boxClass: f.enabled ? nodeBoxClass(regState[f.id]) : 'border-slate-200 bg-slate-100 opacity-40',
    })),
    { id: 'target', name: 'Target', icon: '🎯', sub: nodeStateLabel(regState.target), boxClass: nodeBoxClass(regState.target) },
  ]
})

const regWarnings = computed(() => {
  const list: { ok: boolean; text: string }[] = []
  const enabled = regFilters.filter((f) => f.enabled)
  if (enabled.length === 0) list.push({ ok: false, text: '过滤器链为空：认证、日志、跨域全部失效，请求裸奔直达 Target。' })
  if (!enabled.some((f) => f.id === 'auth')) list.push({ ok: false, text: '认证过滤器未启用：未登录请求也能访问业务接口。' })
  if (enabled.findIndex((f) => f.id === 'cors') > 0) list.push({ ok: false, text: 'CorsFilter 不在最前：预检请求/跨域头可能在下游才处理，401 响应容易缺跨域头。' })
  const gzipIdx = enabled.findIndex((f) => f.id === 'gzip')
  const authIdx = enabled.findIndex((f) => f.id === 'auth')
  const logIdx = enabled.findIndex((f) => f.id === 'log')
  if (gzipIdx >= 0 && authIdx >= 0 && gzipIdx < authIdx) list.push({ ok: false, text: 'GzipFilter 排在 AuthFilter 之前：会先压缩再认证，回程顺序也随之错乱。' })
  if (gzipIdx >= 0 && logIdx > gzipIdx) list.push({ ok: false, text: 'LogFilter 排在 GzipFilter 之后：耗时统计会遗漏外层。' })
  if (list.length === 0) list.push({ ok: true, text: '顺序良好：CORS → Auth → Log → Gzip（回程自动逆序）。' })
  return list
})

interface RegStep { nodeId: string; kind: 'request' | 'response'; phase: 'idle' | 'request' | 'target' | 'response' | 'done'; status: string; log: string; state: NodeState | null; delay: number }
function regPos(nodeId: string): number {
  if (nodeId === 'client') return 8.3
  if (nodeId === 'target') return 91.7
  const idx = regFilters.findIndex((f) => f.id === nodeId)
  return idx < 0 ? 91.7 : 25 + idx * 16.67
}

function buildRegSteps(): RegStep[] {
  const steps: RegStep[] = []
  const enabled = regFilters.filter((f) => f.enabled)
  steps.push({ nodeId: 'client', kind: 'request', phase: 'request', state: null, delay: 450, status: 'Client 发出请求，进入 FilterChain', log: '💻 Client 发送 GET /api/orders，链上有 ' + enabled.length + ' 个启用过滤器' })
  if (enabled.length === 0) {
    steps.push({ nodeId: 'target', kind: 'request', phase: 'target', state: 'pre', delay: 750, status: '⚠️ 没有任何过滤器：请求直达 Target', log: '⚠️ 过滤器链为空：未认证、无日志、无跨域，裸奔到 Target' })
  } else {
    enabled.forEach((f) => {
      steps.push({ nodeId: f.id, kind: 'request', phase: 'request', state: 'pre', delay: 650, status: f.name + ' preHandle 执行中', log: f.icon + ' ' + f.name + ' preHandle (+' + f.preCost + 'ms)' })
    })
    steps.push({ nodeId: 'target', kind: 'request', phase: 'target', state: 'pre', delay: 750, status: '🎯 Target 执行业务并生成响应', log: '🎯 Target 查询订单 → 生成响应 (+5ms)' })
    ;[...enabled].reverse().forEach((f) => {
      steps.push({ nodeId: f.id, kind: 'response', phase: 'response', state: 'post', delay: 650, status: f.name + ' postHandle 执行中（逆序）', log: f.icon + ' ' + f.name + ' postHandle (+' + f.postCost + 'ms)' })
    })
  }
  steps.push({ nodeId: 'client', kind: 'response', phase: 'done', state: null, delay: 650, status: '✅ 响应返回 Client', log: '✅ Client 收到响应，预计总耗时约 ' + regTotalCost.value + 'ms' })
  return steps
}

function clearRegTimers() { regTimers.forEach((t) => clearTimeout(t)); regTimers = [] }
function resetReg() {
  clearRegTimers()
  regRunning.value = false
  Object.keys(regState).forEach((k) => { regState[k] = 'idle' })
  regPhase.value = 'idle'
  regStatus.value = '等待开始'
  regLogs.value = []
  regPacket.visible = false
  regPacket.pos = 8.3
  regPacket.kind = 'request'
}
function applyRegStep(step: RegStep) {
  regPacket.visible = true
  regPacket.pos = regPos(step.nodeId)
  regPacket.kind = step.kind
  regPhase.value = step.phase
  regStatus.value = step.status
  regLogs.value.push(step.log)
  const markPrevDone = () => {
    Object.keys(regState).forEach((k) => {
      if (k !== step.nodeId && (regState[k] === 'pre' || regState[k] === 'post')) regState[k] = 'done'
    })
  }
  if (step.nodeId === 'client') {
    if (step.kind === 'response') { markPrevDone(); regState.target = 'done' }
    return
  }
  if (step.state) { markPrevDone(); regState[step.nodeId] = step.state }
}
function playReg() {
  resetReg()
  regRunning.value = true
  regPacket.visible = true
  let elapsed = 0
  buildRegSteps().forEach((step) => {
    regTimers.push(window.setTimeout(() => applyRegStep(step), elapsed))
    elapsed += step.delay
  })
  regTimers.push(window.setTimeout(() => { regRunning.value = false; regPacket.visible = false }, elapsed + 500))
}
function toggleReg(filter: RegFilter) {
  if (regRunning.value) return
  filter.enabled = !filter.enabled
  resetReg()
}
function moveReg(index: number, dir: number) {
  if (regRunning.value) return
  const target = index + dir
  if (target < 0 || target >= regFilters.length) return
  const tmp = regFilters[index]
  regFilters[index] = regFilters[target]
  regFilters[target] = tmp
  resetReg()
}
function applyRegPreset(kind: 'good' | 'bad') {
  if (regRunning.value) return
  const order = kind === 'good' ? ['cors', 'auth', 'log', 'gzip'] : ['gzip', 'auth', 'log', 'cors']
  const snapshot = new Map(regFilters.map((f) => [f.id, f]))
  order.forEach((id, i) => {
    const f = snapshot.get(id)
    if (f) { f.enabled = true; regFilters[i] = f }
  })
  resetReg()
}

onUnmounted(() => { clearAfTimers(); clearRegTimers() })
</script>

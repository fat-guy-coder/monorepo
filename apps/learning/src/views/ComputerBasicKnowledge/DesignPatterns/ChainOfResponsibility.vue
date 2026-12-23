<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">责任链模式 Chain of Responsibility</h1>
          <p class="text-sm text-slate-500 mt-1">把请求沿着处理者链传递，直到某个处理者接住它：解耦发送者与接收者、可插拔的前置/后置管道</p>
        </div>
        <div class="flex items-center gap-3">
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
          <strong>责任链模式（Chain of Responsibility）</strong>是一种行为型设计模式：把多个处理者串成一条链，请求沿着链依次传递；每个处理者收到请求后，要么<strong>自己处理并结束传递</strong>，要么<strong>转交给下一个处理者</strong>。
          发送者只把请求交给链头的第一个处理者，<strong>不需要知道最终是谁处理了它</strong>，也不需要知道链里到底挂了几个处理者。
        </p>
        <div class="mb-4"><Code language="text" :code="chainOverviewDiagram" title="🧭 责任链模式一图看懂" :hiddenToolbar="true" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">它解决的核心问题</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>发送者与处理者强耦合</strong>：调用方原本要写一串 if/else 判断「该找谁办」；改成责任链后，调用方只认链头，新增/删除/调整处理者都不用改调用代码。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多个候选都能处理</strong>：审批、校验、拦截、伤害减免等场景天然是「一个一个试，谁合适谁接」——链式结构正好表达这种「依次尝试」的语义。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>横切逻辑散落各处</strong>：鉴权、日志、限流、参数清洗在每个接口都要写一遍；把它们做成独立环（中间件）串成链，业务 Handler 保持干净。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>处理流程需要可配置</strong>：不同租户/不同关卡需要不同处理顺序或不同环节，链可以在运行时动态拼装，而不是写死在代码里。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>请求可能无人处理</strong>：链尾必须有<strong>默认处理者</strong>（兜底/拒绝/记录），否则请求静默丢失——这是责任链最经典的设计要点之一。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            责任链就像<strong>医院挂号后的转诊</strong>：先到社区医生（处理小病）→ 处理不了转给专科医生 → 再不行转给专家会诊 → 最后还有总值班兜底。患者只需要走进第一个诊室，不用自己判断该挂哪个科；每个医生只做自己能力范围内的事，超出范围就写转诊单交给下一位。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端天天在用责任链：DOM 事件<strong>冒泡</strong>时子元素 → 父元素 → document → window 依次拿到事件，某层 <code class="bg-purple-100 px-1 rounded text-xs font-mono">stopPropagation()</code> 就到此为止；Axios 的<strong>请求/响应拦截器</strong>（请求拦截器逐层加 Token/签名，响应拦截器逐层解包/统一报错）；表单<strong>校验器</strong>把多条规则串起来依次检查。它们的共同点都是「请求经过一串环节，谁接住谁负责」。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 中间件就是教科书级的责任链：<code class="bg-teal-100 px-1 rounded text-xs font-mono">Logging(Auth(RateLimit(mux)))</code> 每一层都是一个 Handler，调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">next.ServeHTTP(w, r)</code> 就是「转交给下一个处理者」，不调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">next</code> 并直接 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Error</code> 就是「短路」。标准库 <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Handler</code> 接口只有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ServeHTTP</code> 一个方法，天然适合层层包装。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>责任链模式看两根线就能判断：<strong>① 链（每个处理者持有 next 引用）；② 传递（自己搞不定就交给 next，或者处理完主动停）。</strong>只做了①没有②，那只是链表；只做了②没有①，那只是连续调用。真正让责任链有价值的，是<strong>发送者只认识链头</strong>，以及<strong>链的组成可以变化</strong>。</p>
        </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          责任链的结构非常轻：一个抽象处理者（声明 handle 接口和 next 指针）、若干具体处理者（实现自己的判断与处理逻辑）、一个客户端（只向链头发请求）。具体处理者之间的连接关系由客户端或配置层组装，<strong>处理者本身不需要知道自己排在链的第几位</strong>。
        </p>
        <div class="mb-4"><Code language="text" :code="chainStructureDiagram" title="🏛️ 类图（文字版）" :hiddenToolbar="true" /></div>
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
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Handler（抽象处理者）</td><td class="px-4 py-2 border border-slate-200">定义处理请求的统一接口；持有下一个处理者的引用；提供 setNext 组装链</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Approver</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Middleware</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">DamageHandler</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">ConcreteHandler（具体处理者）</td><td class="px-4 py-2 border border-slate-200">判断自己能否处理；能则处理并返回，不能则调用 next；可访问 next 但不应关心 next 是谁</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">TeamLeader</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">AuthMiddleware</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ShieldHandler</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">DefaultHandler（默认处理者）</td><td class="px-4 py-2 border border-slate-200">可选但强烈推荐：兜底处理主链没人接的请求（记录、拒绝、降级）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">HrDefaultApprover</code> / 404 兜底中间件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Client（客户端）</td><td class="px-4 py-2 border border-slate-200">构造/获取链，只向链头提交请求；不关心链里有几环、最终谁处理</td><td class="px-4 py-2 border border-slate-200">页面代码 / Controller / 游戏战斗系统</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          处理请求时有两种经典写法，直接影响链的「可停止性」：<strong>纯责任链</strong>（每个处理者处理完就结束，没人处理就交给下一个）与<strong>不纯责任链</strong>（每个处理者都可以在前后加逻辑，也可以短路或继续传递）。工程里两者都存在，下一节会展开对比。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：责任链的「链」不是循环链表</strong><br/>
            处理者的 next 指针应当形成一条<strong>有向单链（DAG 的更简单形式）</strong>。如果组装时出现 A → B → A 的环，请求会无限递归直到栈溢出或死循环；如果某个处理者「处理完又继续传递」，会导致下游被重复触发（例如一次请求打了两次日志、扣了两次库存）。组装链的代码必须保证无环，且清晰约定「处理 = 停止 / 检验 = 继续」。</p>
        </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">责任链的出场率极高：从浏览器的 DOM 事件冒泡到服务端中间件、从表单校验到游戏里的伤害减免链，本质都是「请求沿着若干个处理者传递，直到被某环接住或耗尽」。先看四领域速查表，注明<strong>何时用、何时别用、常见误用</strong>，再分别展开落点。</p>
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
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">🔗 前端</td><td class="px-4 py-2 border border-slate-200">事件冒泡、Axios 拦截器、表单校验链、权限守卫链、请求重试链</td><td class="px-4 py-2 border border-slate-200">多个候选规则依次判断；多个横切逻辑需要按顺序套在请求前后</td><td class="px-4 py-2 border border-slate-200">只有唯一规则或固定 2~3 步顺序逻辑，直接 if/else 更直白</td><td class="px-4 py-2 border border-slate-200">拦截器里忘记 <code class="bg-slate-100 px-1 rounded text-xs font-mono">return config</code>；校验链遇错短路导致只报第一个错误</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-teal-700">⚙️ 后端·Go</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Handler</code> 中间件、鉴权/限流/日志/恢复、错误处理链、支付风控规则链</td><td class="px-4 py-2 border border-slate-200">横切关注点需要复用与任意组合；请求需前置处理 + 后置收尾</td><td class="px-4 py-2 border border-slate-200">单一接口只有一个简单校验，不需要抽象成中间件</td><td class="px-4 py-2 border border-slate-200">中间件顺序写反（recover 放最内层）；短路返回后忘记 <code class="bg-slate-100 px-1 rounded text-xs font-mono">return</code> 导致继续执行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">🎮 游戏 Godot+C#</td><td class="px-4 py-2 border border-slate-200">伤害减免链（无敌→护盾→护甲→扣血）、输入处理链、Buff 状态判定链、任务目标检查链</td><td class="px-4 py-2 border border-slate-200">多种效果按固定顺序结算；新 Buff/装备可插拔加入结算流程</td><td class="px-4 py-2 border border-slate-200">每帧上千次的高频纯计算，为每层分配对象反而拖慢帧率</td><td class="px-4 py-2 border border-slate-200">无敌拦截后仍继续扣护盾；减免顺序错乱导致负伤害或回血</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">🛠️ 日常工程</td><td class="px-4 py-2 border border-slate-200">审批流、工单流转、风控规则、垃圾邮件过滤、日志分级路由、Nginx 模块链</td><td class="px-4 py-2 border border-slate-200">处理规则多且可能增减；每个环节职责单一，谁处理不该由调用方指定</td><td class="px-4 py-2 border border-slate-200">流程固定且每一步都必须执行（那是管道/流水线，不强调「谁接住」）</td><td class="px-4 py-2 border border-slate-200">没有默认处理者导致申请静默丢失；链太长难以排查在哪个环节被吞掉</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端：事件冒泡与拦截器链</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>DOM 事件冒泡 / 捕获</strong>：点击事件沿捕获链 down → target → 冒泡链 up 传递，任一层调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">stopPropagation()</code> 就中断后续传递，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">preventDefault()</code> 则只阻止默认行为不停止传递——逐层都拿到机会，直到某层「接住」。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>Axios 请求/响应拦截器</strong>：请求拦截器数组按注册顺序执行（加 Token、加签名、加 TraceId），响应拦截器按逆序执行（统一解包、统一弹错）。请求拦截器里抛错或 Promise.reject 相当于短路，后续请求拦截器和真正请求都不会发出。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>路由守卫</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">beforeEach</code> → 组件内守卫 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">beforeRouteLeave</code> 依次检查；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next(false)</code> 或返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code> 就是拦截，不再进入下一个守卫。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>表单校验</strong>：注意这里往往是「不短路」的变体——收集所有字段的全部错误一起展示，而不是遇到第一个错误就停。责任链的关键是「每个处理者都要有机会」，是否短路是配置选择。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端·Go：中间件链与错误处理链</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>HTTP 中间件</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Middleware func(http.Handler) http.Handler</code> 用一个 Handler 包住下一个 Handler；调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next.ServeHTTP(w, r)</code> 前后都能插逻辑——这就是「不纯责任链」：前置校验 + 后置收尾 + 短路返回一次表达。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>错误处理链</strong>：业务层返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">error</code>，上层依次映射为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ErrNotFound</code> → 404、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ErrForbidden</code> → 403、未知错误 → 500；常用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">errors.Is</code> 逐层判断，可参照 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">net/http</code> / 框架的 ErrorHandler 中间件思想。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>Go 的顺手工具</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Chain(h, mws...)</code> 从后往前包装即可得到先执行最外层中间件的链；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">context.Context</code> 则是沿链传递请求级数据与取消信号的载体。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 Godot + C#：伤害减免链与输入链</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>伤害减免链</strong>：一次攻击进来，按 无敌帧判定 → 护盾吸收 → 护甲减伤 → 最终扣血 的顺序结算。每个环节只做自己的事情；新增「元素抗性」「减伤 Buff」只需在链中插一环，不用改战斗入口。无敌帧生效时直接拦截，后续环节全部不再执行——这正是责任链的短路语义。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>输入处理链</strong>：Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_GuiInput</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 本身就是事件传递链：UI 先吃掉的点击不会再传给角色；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetViewport().SetInputAsHandled()</code> 等价于「这环接住了，停止传递」。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>Buff/状态判定链</strong>：角色能否移动/施法，依次检查 眩晕 → 沉默 → 冰冻 → 正常；任一状态拦截即返回，天然对应链式短路。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🛠️ 日常工程：审批流与规则引擎</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>审批流</strong>：请假、报销、采购按金额/天数逐级上报；每级可以批准、驳回或转交，最后一环是兜底处理者。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>风控规则链</strong>：一笔支付依次过 黑名单 → 限额 → 频次 → 设备指纹 → 人工审核；命中风险规则即拦截并记账。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>邮件过滤</strong>：正常邮件 → 垃圾特征 → 病毒扫描 → 自动回复/归档，逐层处理或打标签后继续。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔍 和装饰器、组合、状态、命令的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">责任链 Chain</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">装饰器 Decorator</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组合 Composite</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态 State</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">核心意图</td><td class="px-4 py-2 border border-slate-200">让多个处理者依次尝试，直到某一环接住</td><td class="px-4 py-2 border border-slate-200">不改变接口地层层叠加功能</td><td class="px-4 py-2 border border-slate-200">把树形结构当单个对象操作</td><td class="px-4 py-2 border border-slate-200">行为随内部状态改变，状态切换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">是否一定传递</td><td class="px-4 py-2 border border-slate-200"><strong>否</strong>：能处理就停，也可短路拒掉</td><td class="px-4 py-2 border border-slate-200">是，每一层都要调用被装饰者</td><td class="px-4 py-2 border border-slate-200">递归到所有子节点</td><td class="px-4 py-2 border border-slate-200">由当前状态对象决定下一步</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">持有后继</td><td class="px-4 py-2 border border-slate-200">一个 next（线性链）</td><td class="px-4 py-2 border border-slate-200">一个被装饰对象</td><td class="px-4 py-2 border border-slate-200">一组 children</td><td class="px-4 py-2 border border-slate-200">状态机/上下文</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">典型例子</td><td class="px-4 py-2 border border-slate-200">审批流、中间件、事件冒泡、伤害减免链</td><td class="px-4 py-2 border border-slate-200">加日志/加密/限流的包装器、流式 IO</td><td class="px-4 py-2 border border-slate-200">场景树、UI 组件树、文件目录统一计算大小</td><td class="px-4 py-2 border border-slate-200">角色待机/奔跑/攻击状态、订单状态机</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选区时先问三个问题：<strong>「是不是有多个候选处理者依次尝试？」→ 责任链；「是不是每一环都必须执行并叠加功能？」→ 装饰器/管道；「是不是树形结构统一处理？」→ 组合。</strong>实战里常把责任链和装饰器混用：Go 中间件从结构上看就是装饰器，从「鉴权失败短路、后续不执行」的语义上看就是责任链——不必纠结标签，记住<strong>「按顺序传递、可短路、可插拔」</strong>三个特征即可。</p>
        </aside>
      </section>
      <!-- 4. 纯链 vs 不纯链 + 顺序与默认处理者 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          纯链 vs 不纯链：顺序、短路与默认处理者
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同样是「链接起来」，责任链有两种行为契约。<strong>纯责任链</strong>：请求被某一环处理后就结束，否则传下去，所有处理者地位对等；<strong>不纯责任链</strong>：每一环都可以先做前置校验、再决定是否传给下一环；下一环处理完还能回来做后置收尾；也可以直接短路拒绝。审批、校验、伤害减免更接近纯链（或过滤式），中间件、拦截器则是典型的不纯链。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯责任链 Pure</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不纯责任链 Impure</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">处理者关系</td><td class="px-4 py-2 border border-slate-200">对等：要么处理，要么转交</td><td class="px-4 py-2 border border-slate-200">分层：外层包内层，有前置/后置</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">是否可能执行多个</td><td class="px-4 py-2 border border-slate-200">通常只有一个（或校验链全部跑一遍收集错误）</td><td class="px-4 py-2 border border-slate-200">每层前置/后置都可以执行，目标层执行业务</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">返回时机</td><td class="px-4 py-2 border border-slate-200">「谁处理谁返回」：一旦处理直接 return</td><td class="px-4 py-2 border border-slate-200">走完前置 → 目标 → 逆向走完后置，或在中途短路</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">典型例子</td><td class="px-4 py-2 border border-slate-200">请假审批、垃圾邮件过滤、伤害减免</td><td class="px-4 py-2 border border-slate-200">Go 中间件、Axios 拦截器、事件捕获/冒泡对</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">基础实现：请假审批链（纯链）</h3>
        <div class="mb-4"><Code language="ts" :code="chainBasicCode" title="approval-chain.ts — 组长 → 经理 → 总监" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">注意链尾没有处理者时返回「无人能处理」——这其实是一个隐式的默认处理。工程实现中更推荐把默认处理者显式加到链尾（下一段代码里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DefaultApprover</code>），而不是依赖 null 检查。</p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">不纯链：前置校验 + 短路 + 后置收尾</h3>
        <div class="mb-4"><Code language="ts" :code="pureImpureCode" title="impure-pipeline.ts — 不纯责任链（请求管道）" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">顺序与默认处理者：两个最容易翻车的地方</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>顺序决定语义</strong>：鉴权必须在限流之前还是之后？身份不明时无法按用户配额限流，所以通常先 Auth 再 RateLimit；日志放最外层才能记录被拒绝的请求；recover 放最外面才能兜住后续所有环节的 panic。</li>
          <li><strong>默认处理者兜底</strong>：若请求到达链尾无人处理，至少返回明确的错误/拒绝/记录，绝不能静默返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">undefined</code>。审批链的 HR 兜底、HTTP 的 404 Handler、游戏伤害链的 HpHandler 都是默认处理者。</li>
          <li><strong>约定短路语义</strong>：处理者返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code> 表示「已处理，停止」还是「继续传递」？团队里必须统一，并在抽象类/接口注释中写清楚，否则接链的人必然踩坑。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：链不是越长越好</strong><br/>
            链长 N 意味着最坏情况下请求要经过 N 个处理者，延迟叠加、调用栈加深、调试时难以追踪「到底是谁吞了请求」。建议：<strong>每环职责单一、链长控制在可把控范围（通常 3~7 环）、给请求加 TraceId 并记录每一环的决策日志</strong>。超长链应考虑把规则合并或用表驱动/规则引擎替代。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：处理者里不要偷懒不传 next</strong><br/>
            只在「明确拒绝/短路」的分支不调用 next；在「我处理不了」的分支一定要调用 next。漏传 next 会导致请求<strong>静默消失</strong>（没有报错、没有响应、日志也没有），是线上最难排查的 bug 之一。可以在测试里断言：每种请求要么被某环处理，要么被默认处理者接住。</p>
        </aside>
      </section>
      <!-- 5. 前端视角 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          前端视角：拦截器链、事件冒泡与校验链
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前端的「责任链」几乎都围绕请求与事件展开。Axios 拦截器和路由守卫是<strong>顺序执行 + 可短路</strong>的不纯链；表单校验则常是<strong>全部跑完、汇总错误</strong>的纯过滤链。下面用一个最小可运行的拦截器组合函数 + 校验器实现，把这两种形态都串起来。
        </p>
        <div class="mb-4"><Code language="ts" :code="interceptorChainCode" title="interceptor-chain.ts — 请求拦截器链 + 表单校验链" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>短路：抛错 / return Promise.reject</strong>：拦截器返回 rejected Promise 时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for ... await</code> 会中断循环，后续拦截器不再执行；这正是「未登录不发请求」的实现方式。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后置逻辑靠「逆序」</strong>：若希望响应拦截器与请求拦截器对称（外层包内层），常用洋葱模型：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await next()</code> 之前是请求前置，之后是响应后置。Axios 的请求拦截器按注册顺序、响应拦截器按逆序执行，思路相同。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件冒泡中的「接住」</strong>：为列表项绑定点击处理时，子元素调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event.stopPropagation()</code> 后父级监听器不再触发；Vue 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@click.stop</code> 就是这一语义的语法糖。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>校验链的选择</strong>：表单通常希望「暴露全部错误」，所以校验器不短路，遍历所有规则把错误收集起来；而「提交请求的校验」则希望「不合规就别发」，于是抛错短路。同一套结构，不同短路策略。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把请求拦截器链想象成<strong>机场安检</strong>：先刷身份证（身份校验）→ 再安检随身物品（安全检查）→ 再登机口核验（权限校验）。任何一关没过就被拦下（短路），后面的关卡不再检查；全部通过才见到「登机口业务 Handler」。而响应拦截器就是下飞机后倒着再过一遍的流程（取行李、报关、入境），顺序与去程相反。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>写拦截器时最容易犯的错是「忘了返回 config/issues」——数组里的下一个拦截器拿到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">undefined</code>，报错信息却指向很远的地方。给拦截器链加类型签名（每个拦截器必须返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RequestConfig</code> 或 Promise），并写单元测试断言「某个拦截器 reject 时，后面拦截器调用次数为 0」。</p>
        </aside>
      </section>
      <!-- 6. 后端 Go -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          后端视角·Go：HTTP 中间件与错误处理链
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 没有装饰器语法，但 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 接口（只有一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServeHTTP</code> 方法）让「包一层」极其自然：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func Middleware(next http.Handler) http.Handler</code> 就是链的一环。下面用一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Chain</code> 辅助函数从后往前包装，实现「日志 → 鉴权 → 业务」的完整链路。
        </p>
        <div class="mb-4"><Code language="go" :code="goMiddlewareCode" title="main.go — 中间件责任链（前置/短路/后置）" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>包装顺序 = 执行顺序</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Chain(h, Logging, Auth)</code> 从最后一个开始包，得到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Logging(Auth(h))</code>。日志在最外层，所以即使 Auth 短路返回 401，日志依然会记录这次请求——非常实用。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>短路 = 不调用 next</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Auth</code> 校验失败直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Error(w, ...)</code> 并 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">return</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mux</code>（业务 Handler）完全不会被调用。注意 return 后不要再写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next.ServeHTTP</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>后置 = next 之后的代码</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next.ServeHTTP(w, r)</code> 返回后继续执行的代码就是响应后置；想拿到状态码可以包一层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResponseWriter</code> 记录 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteHeader</code>。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">defer</code> 写后置逻辑还能保证 panic 时也执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>recover 中间件</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">defer func() { if err := recover(); err != nil { ... } }()</code> 放在最外层，可把下游任何 Handler 的 panic 转成 500，同时保证日志与监控不丢。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>错误处理链</strong>：Go 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">errors.Is</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">errors.As</code> 在业务出口可以按「错误种类」逐层匹配：先匹配领域错误（404/409），再匹配鉴权错误（401/403），最后兜底 500。这相当于把「谁处理这个 error」也做成了一条责任链。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.ServeMux</code> 本身就是「默认处理者」：没有路由匹配时返回 404；中间件链是「多个处理者依次尝试」的责任链变体，其中每一环既可以在前置阶段「接住它处理掉」（短路），也可以在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">next.ServeHTTP</code> 之后「收尾」（后置）。<code class="bg-teal-100 px-1 rounded text-xs font-mono">context.Context</code> 是沿链传递 traceId、用户身份、超时与取消信号的统一载体——不要往 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Request</code> 里塞自定义全局 map。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：中间件顺序写反是最常见的生产事故</strong><br/>
            recover 必须在最外层（否则后面的 panic 兜不住）；CORS 必须在鉴权之前（预检 OPTIONS 请求不应被鉴权拦截）；日志建议放最外层（才能记录被拒请求）；限流通常在鉴权之后（按用户额度限流）。改中间件顺序前先想清楚「谁应该在谁挡下来之前看到请求」，并给链写集成测试。</p>
        </aside>
      </section>
      <!-- 7. 游戏 Godot+C# -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          游戏开发 Godot + C#：伤害减免链与输入处理链
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          战斗系统里「一次伤害如何结算」几乎天然是一条责任链：<strong>无敌帧判定 → 护盾吸收 → 护甲减伤 → 扣血</strong>。每个环节决定「拦下」还是「修正数值后继续传」，新增装备或 Buff 只需插入新的一环，不用改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code> 的调用方。
        </p>
        <div class="mb-4"><Code language="csharp" :code="godotDamageChainCode" title="DamageChain.cs — 无敌 → 护盾 → 护甲 → 扣血" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>短路 vs 修正</strong>：无敌帧/完全吸收是「短路拦截」（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Blocked = true</code>，不再传给后续），护甲是「修正后继续传」（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Amount</code> 变小后继续）。同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageContext</code> 在链上流动，避免每环都返回新对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>链的组装放在战斗初始化</strong>：在角色 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里按配置组装 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetNext</code>；拾取/移除装备时重建链或动态插拔节点，不要在每次受击时重新 new 一堆 Handler（减少 GC 压力）。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>输入处理链</strong>：Godot 的输入事件从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input</code> 到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 逐级向下传；暂停菜单/对话 UI 吃掉输入后，角色不会跟着移动。想显式「接住」就调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetViewport().SetInputAsHandled()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>性能提醒</strong>：伤害链只在受击时跑一次，通常几十纳秒级，完全没必要为它做池化；但<strong>每帧每个实体都跑的纯计算</strong>（比如寻路/避障）不要硬套责任链，直接内联或数据驱动更合适。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：链的顺序直接决定战斗数值</strong><br/>
            「先护盾后护甲」与「先护甲后护盾」算出来的结果完全不同（护甲先减伤、护盾吸收得更少）。顺序不是代码细节，而是玩法规则，应该写进设计文档并用测试固定下来（例如：10 点伤害、20 护甲、10 盾 → 护盾吃 10、扣血 0）。另外注意不要让减免把伤害变成负数——最终在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HpHandler</code> 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.Max(0, ...)</code> 兜底，并保留「最小伤害 1 点」这类玩法约束。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试战斗问题时，给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageContext</code> 加一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Trail</code> 列表，每一环把「谁、前后数值、是否拦截」记下来。一次攻击结束后打印整条轨迹，能直接看到「40 点直接被护盾全额吃掉」到底是哪一环的锅。</p>
        </aside>
      </section>
      <!-- 8. 动画演示 A -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          🎬 动画演示 A：审批请求沿链传递
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          选择不同请假天数，观察请求节点如何从左侧进入处理者链：每一环都先判断「我能不能批」。不能批就把请求<strong>继续传递</strong>（显示「无法处理 → 传递」），直到某一环<strong>接住并停止</strong>。15 天会穿透前三环，最后由默认处理者（HR）兜底。
        </p>
        <div class="border border-slate-200 rounded-xl p-4 bg-white">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <span class="text-xs font-medium text-slate-500">请假天数：</span>
            <button v-for="a in coAmounts" :key="a" @click="selectCoAmount(a)"
              :class="['text-xs px-3 py-1.5 rounded-lg border transition-all duration-150 active:scale-95', coAmount === a ? 'bg-cyan-500 text-white border-cyan-500 shadow-sm' : 'bg-white text-slate-600 border-slate-200 hover:border-cyan-300']">
              {{ a }} 天
            </button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="coPlay" :disabled="coPlaying"
              class="px-4 py-1.5 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">▶ 播放</button>
            <button @click="coNext" :disabled="coPlaying || coFinished"
              class="px-4 py-1.5 rounded-lg bg-sky-100 text-sky-700 text-sm hover:bg-sky-200 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">⏭ 下一步</button>
            <button @click="coReset"
              class="px-4 py-1.5 rounded-lg bg-slate-200 text-slate-700 text-sm hover:bg-slate-300 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span :class="['text-xs px-2.5 py-1 rounded-full font-mono transition-all duration-300', coStageClass]">{{ coStageText }}</span>
            <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full">🔁 传递次数: {{ coHops }}</span>
          </div>
          <div class="relative pt-16 pb-2 bg-slate-50 rounded-xl px-3">
            <div class="absolute top-3 -translate-x-1/2 transition-all duration-500 ease-in-out z-10" :style="{ left: coPos + '%' }">
              <div :class="['px-3 py-1 rounded-full text-xs font-semibold shadow whitespace-nowrap transition-all duration-300', coBallClass]">{{ coBallText }}</div>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-3 items-stretch">
              <div v-for="(h, i) in coHandlers" :key="h.name"
                :class="['rounded-xl border-2 p-3 text-center transition-all duration-300', coCardClass(i)]">
                <div class="text-2xl">{{ h.icon }}</div>
                <div class="text-sm font-semibold mt-1">{{ h.name }}</div>
                <div class="text-xs opacity-80 mt-1">{{ h.rule }}</div>
                <div class="text-[11px] mt-1 font-mono">{{ coStatusLabel(i) }}</div>
              </div>
            </div>
          </div>
          <div v-if="coResult" :class="['mt-3 rounded-lg px-3 py-2 text-xs font-medium transition-all duration-300', coResultClass]">{{ coResult }}</div>
          <div v-if="coLog.length" class="mt-3 bg-slate-900 rounded-xl p-3 max-h-36 overflow-y-auto">
            <p v-for="(line, i) in coLog" :key="i" class="text-xs font-mono text-emerald-300 leading-relaxed">▸ {{ line }}</p>
          </div>
          <p v-else class="mt-3 text-xs text-slate-400">选择请假天数后点击「播放」或逐步点「下一步」，观察请求在链上的每一次转交。</p>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4 mt-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>观察 <strong>1 天 / 3 天 / 7 天 / 15 天</strong> 四种请求的差异：越早被「接住」的请求，经过的环数越少；15 天请求穿透到最后一环，由默认处理者兜底——这就是为什么链尾必须有默认处理者。再注意每次点击「下一步」时，只有一次「接住」发生，后续环节不再收到请求。</p>
        </aside>
      </section>
      <!-- 9. 动画演示 B -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          🎬 动画演示 B：中间件管道 —— 前置 / 后置 / 短路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不纯责任链的典型形态：请求从左侧出发，依次经过 <strong>Logger → Auth → RateLimit → Controller</strong> 的前置逻辑；如果在某一环被拒绝（红色短路），<strong>后续环节全部跳过</strong>，响应立刻沿来路返回。全部通过时，响应再从 Controller 开始倒序经过各环的后置逻辑，最后回到客户端。
        </p>
        <div class="border border-slate-200 rounded-xl p-4 bg-white">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <span class="text-xs font-medium text-slate-500">请求场景：</span>
            <button v-for="s in mwScenarios" :key="s.key" @click="selectMwScenario(s.key)"
              :class="['text-xs px-3 py-1.5 rounded-lg border transition-all duration-150 active:scale-95', mwScenario === s.key ? 'bg-cyan-500 text-white border-cyan-500 shadow-sm' : 'bg-white text-slate-600 border-slate-200 hover:border-cyan-300']">
              {{ s.icon }} {{ s.label }}
            </button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="mwPlay" :disabled="mwPlaying"
              class="px-4 py-1.5 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">▶ 播放</button>
            <button @click="mwNext" :disabled="mwPlaying || mwFinished"
              class="px-4 py-1.5 rounded-lg bg-sky-100 text-sky-700 text-sm hover:bg-sky-200 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">⏭ 下一步</button>
            <button @click="mwReset"
              class="px-4 py-1.5 rounded-lg bg-slate-200 text-slate-700 text-sm hover:bg-slate-300 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span :class="['text-xs px-2.5 py-1 rounded-full font-mono transition-all duration-300', mwStageClass]">{{ mwStageText }}</span>
            <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full">↩️ 后置层数: {{ mwPostCount }}</span>
          </div>
          <div class="relative bg-slate-50 rounded-xl p-4 pt-14 pb-16">
            <div v-if="mwReqVisible" class="absolute top-2 -translate-x-1/2 transition-all duration-500 ease-in-out z-10" :style="{ left: mwReqPos + '%' }">
              <div class="px-3 py-1 rounded-full text-xs font-semibold shadow whitespace-nowrap transition-all duration-300"
                :class="mwBlocked ? 'bg-red-500 text-white' : 'bg-cyan-600 text-white'">{{ mwReqText }}</div>
            </div>
            <div v-if="mwRespPos >= 0" class="absolute bottom-2 -translate-x-1/2 transition-all duration-500 ease-in-out z-10" :style="{ left: mwRespPos + '%' }">
              <div class="px-3 py-1 rounded-full text-xs font-semibold shadow whitespace-nowrap transition-all duration-300"
                :class="mwScenario === 'ok' ? 'bg-emerald-500 text-white' : 'bg-red-500 text-white'">{{ mwRespText }}</div>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-3 items-stretch">
              <div v-for="(layer, i) in mwLayers" :key="layer.name"
                :class="['rounded-xl border-2 p-3 text-center transition-all duration-300', mwCardClass(i)]">
                <div class="text-2xl">{{ layer.icon }}</div>
                <div class="text-sm font-semibold mt-1">{{ layer.name }}</div>
                <div class="text-[11px] opacity-80 mt-1 leading-relaxed">{{ layer.pre }}</div>
                <div class="text-[11px] mt-1 font-mono font-semibold">{{ mwStateLabel(i) }}</div>
              </div>
            </div>
          </div>
          <div v-if="mwResult" :class="['mt-3 rounded-lg px-3 py-2 text-xs font-medium transition-all duration-300', mwResultClass]">{{ mwResult }}</div>
          <div v-if="mwLog.length" class="mt-3 bg-slate-900 rounded-xl p-3 max-h-40 overflow-y-auto">
            <p v-for="(line, i) in mwLog" :key="i" class="text-xs font-mono text-cyan-300 leading-relaxed">▸ {{ line }}</p>
          </div>
          <p v-else class="mt-3 text-xs text-slate-400">选择场景后点击「播放」，观察请求下行、响应上行，以及短路时哪些环被跳过。</p>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4 mt-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>对比三个场景：<strong>畅通</strong>时 4 层前置 + 4 层后置全部执行；<strong>Auth 短路</strong>时 RateLimit 与 Controller 变灰跳过，但外层 Logger 的后置仍然执行（因为它已经进来了）；<strong>RateLimit 短路</strong>时 Controller 被跳过，Auth 的后置会执行。这正是 Go 中间件里「日志包在最外层仍然能记到被拒请求」的原因。</p>
        </aside>
      </section>
      <!-- 10. 完整实现 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          完整实现：可组装的审批链 + 默认处理者 + 轨迹审计
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把前面的散点合成一个贴近生产的实现：抽象节点负责「判断 → 处理或转交」的固定流程；具体节点只实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">decide</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ActionApprover</code> 是一个可配置的通用节点（传入最大天数与名称即可），最后用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">buildChain</code> 从配置数组组装，并自动追加默认处理者。每个请求都带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">trail</code> 轨迹，方便审计与排障。
        </p>
        <div class="mb-4"><Code language="ts" :code="fullApprovalChainCode" title="approval-pipeline.ts — 配置化审批链 + 兜底 + 审计轨迹" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4"><Code language="bash" :code="fullApprovalOutput" title="📟 Output" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>配置驱动，而不是硬编码 if/else</strong>：审批级别、金额上下限来自配置/数据库，新增审批级别只改配置数组；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">buildChain</code> 负责校验配置是否为空、是否有非法区间，避免配置错导致无人处理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认处理者显式化</strong>：无论配置怎么改，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">buildChain</code> 都在尾部挂上 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DefaultApprover</code>，保证任何请求都有确定结果（记录并转人工），绝不静默丢失。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>决策与审计分离</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">trail</code> 只记录「哪一环做了什么决定」，不参与审批逻辑；需要落库或发消息时，在链的出口统一处理，避免每个处理者各自写日志格式不一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>单测策略</strong>：<strong>① 每个节点单独测</strong>「能处理时返回决定、不能处理时返回 null」；<strong>② 组装后的链测</strong>「不同天数落到哪个节点、结果正确」；<strong>③ 边界测试</strong>「空配置、链尾兜底、天数恰好等于上限」。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让每个处理者的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">decide()</code> 保持<strong>纯函数</strong>——只依赖入参、不读写外部状态，返回「处理结果」或 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">null</code>（表示转交）。副作用（写库、发通知、打日志）统一放在链的出口或专门的包装层里。这样链的顺序可以随意调整，测试也只需对比返回值。</p>
        </aside>
      </section>
      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与避坑指南
        </h2>
        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忘记调用 next</strong>：处理不了的分支直接 return，请求凭空消失。约定「不能处理必须调用 next」，并用测试覆盖所有天数/金额区间。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>处理完又继续传递</strong>：明明已经批准，后面又调到下一环重复批准/重复扣款。处理成功后必须立即 return，不要落到「调用 next」的分支。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>没有默认处理者</strong>：链尾返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">undefined</code> 或空字符串，前端看到「成功」但业务没发生。链尾必须显式兜底。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>链中出现环</strong>：配置或动态拼接错误导致 A → B → A，请求无限循环直接栈溢出。构建链时用 Set 检测重复节点，并在开发环境断言无环。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>短路后没 return</strong>：Go 中间件里写了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Error(...)</code> 却继续执行 <code class="bg-slate-100 px-1 rounded text-xs font-mono">next.ServeHTTP</code>，响应头被写两次、业务照样执行。Go 里短路分支必须显式 return。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>中间件/拦截器顺序拍脑袋</strong>：鉴权放在限流后面导致匿名请求也吃配额；日志放在内层导致被短路请求没有记录；recover 放内层兜不住 panic。顺序是设计决策，要写进文档和测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>链路共享可变上下文乱改</strong>：多个处理器并发修改同一个请求对象的字段，顺序一变结果就变；或者处理完不清理上下文，被复用的对象带到下一次请求。给上下文定义清晰字段，处理者只写自己负责的字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把业务判断塞进中间件</strong>：在 Logger/Auth 里写「如果用户是 VIP 则打 8 折」——中间件应该只做通用横切逻辑，业务规则放业务 Handler 或专门的业务链节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把所有 if/else 都改造成链</strong>：只有 2 个分支、永远不变的条件，用责任链反而让阅读者跳三四个文件才知道发生了什么。模式是为了应对变化，不是为了让代码看起来「高级」。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：责任链（Chain）≠ 管道（Pipeline）</strong><br/>
            责任链的重点是<strong>「多个候选处理者，谁合适谁接」</strong>，语言层面允许「某一环接住就停止」；管道（pipeline）的重点是<strong>每个阶段都必须执行并转换数据</strong>（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">map → filter → reduce</code>、音视频处理管线）。中间件属于两者的交叉：结构是管道，短路语义是责任链。设计时先想清楚：<strong>是「可能只有一环执行」还是「每一环都必须执行」？</strong>前者用责任链，后者用管道。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：异步链要小心并行与顺序</strong><br/>
            如果下一环是异步的（<code class="bg-amber-100 px-1 rounded text-xs font-mono">await next()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Promise</code>），必须 <code class="bg-amber-100 px-1 rounded text-xs font-mono">await</code> 才能保证后置逻辑在响应之后执行；忘了 await 会导致响应后置先于业务完成、错误被吞掉、日志顺序错乱。另外不要用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">forEach</code> 去跑异步链——它不会等待。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把责任链做成<strong>可观测</strong>的：每个请求带一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">traceId</code>，每一环记录「进入 / 决策 / 转交或短路」；对关键链输出「在每一环停留的耗时」指标；测试里断言「每个请求最终都有唯一一个处理者」。一个健康的责任链，应该能在日志里一眼看出请求去过哪、被谁接住、为什么被拒。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>用「三问」快速选型：<strong>① 是不是多个处理者依次尝试、某一环接手就停？→ 责任链。② 是不是每一环都要执行、逐层包装叠加功能？→ 装饰器/中间件。③ 是不是固定的步骤流水线，每步都做数据转换？→ 管道。</strong>真实项目里三者经常混用，理解意图比记住名词重要。</p>
        </aside>
      </section>
      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <div class="mb-4"><Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话定义</strong>：把多个处理者串成链，请求沿链传递，某一环处理后停止；发送者只认识链头。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结构</strong>：Handler（接口 + next）、ConcreteHandler（判断/处理/转交）、DefaultHandler（兜底）、Client（发请求）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两种形态</strong>：纯链（对等处理者，接住即停）与不纯链（前置/后置 + 短路，如中间件、拦截器）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>前端</strong>：DOM 事件冒泡、Axios 拦截器、路由守卫、表单校验链；注意返回值、短路与逆序后置。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后端·Go</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 中间件链（Logging/Auth/RateLimit/recover）、错误映射链；顺序与 return 是关键。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>游戏</strong>：伤害减免链（无敌→护盾→护甲→扣血）、输入处理链、Buff 判定链；短路与数值修正要分清。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与装饰器/管道</strong>：责任链强调「候选依次尝试、可停」；装饰器强调「层层叠加」；管道强调「每步都执行并转换」。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          责任链模式的核心价值是<strong>把「该谁处理」的决策从调用方手里拿走，分散到一条可配置、可插拔的链上</strong>：调用方保持简单，每个处理者职责单一，链的组成可以随业务变化而调整。下一节进入<strong>命令模式</strong>——同样是把请求封装成对象，但命令模式关注的是把请求「变成可存储、可排队、可撤销的对象」，而不是沿链传递。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把责任链想成前端的「请求/事件处理流水线」：DOM 事件逐层冒泡、Axios 拦截器逐层加工、路由守卫逐层放行或拦截——它们都在做同一件事：<strong>让请求依次经过一串关卡，每一关都可以选择「接住处理」或「交给下一关」</strong>。写链的时候永远记住两个约定：<strong>谁能处理谁就停，处理不了必须交给下一环</strong>。</p>
        </aside>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Proxy'" text="← 上一节：代理模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Command'" text="下一节：命令模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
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
  { id: 'sec-4', name: '纯链 vs 不纯链' },
  { id: 'sec-5', name: '前端：拦截器与校验链' },
  { id: 'sec-6', name: '后端·Go：中间件链' },
  { id: 'sec-7', name: '游戏：伤害减免链' },
  { id: 'sec-8', name: '🎬 动画演示 A' },
  { id: 'sec-9', name: '🎬 动画演示 B' },
  { id: 'sec-10', name: '完整实现' },
  { id: 'sec-11', name: '常见错误' },
  { id: 'sec-12', name: '小结' },
]
// ============ 文本图示 ============
const chainOverviewDiagram = `责任链模式解决的核心问题：发送者只认识链头，处理者依次尝试
   Client ──▶ [Handler1] ──▶ [Handler2] ──▶ [Handler3] ──▶ [Default]
                  │            │            │            │
              不能处理?     不能处理?     能处理!      兜底处理
                  └───────────┘            │
                  转交 next                └── 处理完停止，后续不再收到请求
                                   ┌───────────────────────────────┐
                                   │ 纯链  : 谁处理谁返回，立即停止  │
                                   │ 不纯链: 前置→目标→后置，可短路  │
                                   └───────────────────────────────┘
  判断口诀：持有 next + 依次传递 + 能处理就停止（或短路拒绝）`
const chainStructureDiagram = `<<abstract>> Handler
        - next: Handler | null
        + setNext(h: Handler): Handler
        + handle(req): Result
        ▲
        │ extends
  ┌─────┼──────────────┬─────────────────┐
ConcreteA         ConcreteB        DefaultHandler
+ handle()        + handle()       + handle()
  │ 不能处理          │ 不能处理          │ 兜底
  └──▶ next ────────▶ next ────────────▶ 返回结果
Client ──▶ Handler（实际从链头进入，不关心最终由谁处理）`
const summaryCard = `┌──────────────────────────────────────────────────────────┐
│               责任链模式 Chain of Responsibility          │
├──────────────────────────────────────────────────────────┤
│ 本质：多个处理者串成链，请求沿链传递，某环处理后停止     │
│ 结构：Handler / ConcreteHandler / DefaultHandler / Client│
│ 口诀：持有 next + 依次传递 + 能处理则停（不能传 next）   │
├──────────────────────────────────────────────────────────┤
│ 两种形态                                                   │
│  Pure    纯链    对等处理者，谁合适谁接；处理即返回       │
│  Impure  不纯链  前置/后置 + 短路；中间件/拦截器/管道     │
├──────────────────────────────────────────────────────────┤
│ 场景落点                                                   │
│  前端 : 事件冒泡 / Axios 拦截器 / 路由守卫 / 表单校验链   │
│  后端 : http.Handler 中间件 / 鉴权限流 / 错误映射链       │
│  游戏 : 伤害减免链 / 输入处理链 / Buff 判定链             │
│  工程 : 审批流 / 风控规则链 / 垃圾邮件过滤                 │
├──────────────────────────────────────────────────────────┤
│ 三个必做：链尾默认处理者 · 短路后 return · 约定顺序       │
│ vs 装饰器：装饰器每层都执行；责任链可停可短路             │
│ vs 管道  ：管道每步都转换；责任链强调谁接住谁负责         │
└──────────────────────────────────────────────────────────┘`
// ============ 代码示例 ============
const chainBasicCode = `interface LeaveRequest { applicant: string; days: number }
abstract class Approver {
  protected next: Approver | null = null
  setNext(handler: Approver): Approver { this.next = handler; return handler }
  handle(req: LeaveRequest): string {
    if (this.canApprove(req)) return this.approve(req)
    if (this.next) return this.next.handle(req) // 不能处理：转交下一环
    return '无人能处理：' + req.days + ' 天请假'
  }
  protected abstract canApprove(req: LeaveRequest): boolean
  protected abstract approve(req: LeaveRequest): string
}
class TeamLeader extends Approver {
  protected canApprove(req: LeaveRequest): boolean { return req.days <= 2 }
  protected approve(req: LeaveRequest): string {
    return '组长批准了 ' + req.applicant + ' 的 ' + req.days + ' 天请假'
  }
}
class Manager extends Approver {
  protected canApprove(req: LeaveRequest): boolean { return req.days <= 5 }
  protected approve(req: LeaveRequest): string {
    return '经理批准了 ' + req.applicant + ' 的 ' + req.days + ' 天请假'
  }
}
class Director extends Approver {
  protected canApprove(req: LeaveRequest): boolean { return req.days <= 10 }
  protected approve(req: LeaveRequest): string {
    return '总监批准了 ' + req.applicant + ' 的 ' + req.days + ' 天请假'
  }
}
class DefaultApprover extends Approver {
  protected canApprove(_req: LeaveRequest): boolean { return true } // 兜底：永远接住
  protected approve(req: LeaveRequest): string {
    return '默认处理：' + req.applicant + ' 的 ' + req.days + ' 天请假需人工复核'
  }
}
// 组装：组长 → 经理 → 总监 → 默认处理者
const chain = new TeamLeader()
chain.setNext(new Manager()).setNext(new Director()).setNext(new DefaultApprover())
for (const req of [
  { applicant: '张三', days: 1 },
  { applicant: '李四', days: 4 },
  { applicant: '王五', days: 8 },
  { applicant: '赵六', days: 15 },
]) {
  console.log(chain.handle(req))
}
// 输出:
// 组长批准了 张三 的 1 天请假
// 经理批准了 李四 的 4 天请假
// 总监批准了 王五 的 8 天请假
// 默认处理：赵六 的 15 天请假需人工复核`
const pureImpureCode = `interface Ctx {
  method: string
  path: string
  token: string | null
  userId: string | null
  body: string
}
type Next = () => Promise<void>
type Middleware = (ctx: Ctx, next: Next) => Promise<void>
// 不纯责任链：每一环可以「前置处理 + 决定是否 next + 后置收尾」
const logging: Middleware = async (ctx, next) => {
  const start = Date.now()
  console.log('[pre ] ' + ctx.method + ' ' + ctx.path) // 前置
  await next() // 交给下一环；若下游短路，也会回到这里
  console.log('[post] ' + ctx.path + ' 耗时 ' + (Date.now() - start) + 'ms') // 后置
}
const auth: Middleware = async (ctx, next) => {
  if (!ctx.token) {
    ctx.body = '401 unauthorized'
    return // 短路：不调用 next，后续限流与业务都不会执行
  }
  ctx.userId = 'user:' + ctx.token
  await next()
}
const rateLimit: Middleware = async (ctx, next) => {
  console.log('[rate] check quota for ' + ctx.userId) // 简化：只打印配额检查
  await next()
}
// 业务 Handler 放在链的最内层
const controller: Middleware = async (ctx) => { ctx.body = 'order list for ' + ctx.userId }
async function runPipeline(ctx: Ctx): Promise<void> {
  // 从左到右依次包装：logging 最外层，auth 次之，rateLimit 再次，controller 最内层
  const chain = [logging, auth, rateLimit, controller]
  const run = async (index: number): Promise<void> => {
    const mw = chain[index]
    if (!mw) return
    await mw(ctx, () => run(index + 1))
  }
  await run(0)
}
async function demo(): Promise<void> {
  const ok: Ctx = { method: 'GET', path: '/orders', token: 'abc', userId: null, body: '' }
  await runPipeline(ok)
  console.log('ok 结果:', ok.body)
  const bad: Ctx = { method: 'GET', path: '/orders', token: null, userId: null, body: '' }
  await runPipeline(bad)
  console.log('bad 结果:', bad.body)
  // bad 中 rateLimit 的 [rate] 与 controller 都不会打印——被 auth 短路跳过
}
void demo()
// 输出顺序:
// [pre ] GET /orders
// [rate] check quota for user:abc
// [post] /orders 耗时 0ms
// ok 结果: order list for user:abc
// [pre ] GET /orders
// [post] /orders 耗时 0ms
// bad 结果: 401 unauthorized`
const interceptorChainCode = `// ---------- 形态 1：请求拦截器链（不纯链 + 短路） ----------
interface RequestConfig { url: string; headers: Record<string, string> }
type ReqInterceptor = (config: RequestConfig) => RequestConfig | Promise<RequestConfig>
let authToken: string | null = 'jwt-123'
const interceptors: ReqInterceptor[] = [
  (config) => {
    config.headers['X-Trace-Id'] = 'trace-' + Date.now()
    return config
  },
  (config) => {
    if (!authToken) throw new Error('未登录：拦截请求')
    config.headers.Authorization = 'Bearer ' + authToken
    return config
  },
  (config) => {
    if (config.url.startsWith('http://')) throw new Error('只允许 https')
    return config
  },
]
async function sendRequest(config: RequestConfig): Promise<RequestConfig> {
  let current = config
  for (const interceptor of interceptors) {
    current = await interceptor(current) // 抛错即中断后续拦截器（短路）
  }
  return current // 真正发请求的位置：后续接入 fetch/axios
}
// ---------- 形态 2：表单校验链（纯过滤链 + 不短路） ----------
interface Rule { field: string; message: string; check(value: string): boolean }
const rules: Rule[] = [
  { field: 'name', message: '不能为空', check: (v) => v.trim().length > 0 },
  { field: 'name', message: '至少 2 个字符', check: (v) => v.length >= 2 },
  { field: 'email', message: '格式不正确', check: (v) => v.includes('@') },
  { field: 'password', message: '至少 8 位', check: (v) => v.length >= 8 },
]
function validateForm(form: Record<string, string>): string[] {
  const errors: string[] = []
  for (const rule of rules) {
    // 注意：这里不短路，收集全部错误后一起返回
    if (!rule.check(form[rule.field] ?? '')) {
      errors.push(rule.field + ': ' + rule.message)
    }
  }
  return errors
}
async function demo(): Promise<void> {
  const config = await sendRequest({ url: 'https://api.example.com/orders', headers: {} })
  console.log('已发送:', config.headers.Authorization, config.headers['X-Trace-Id'])
  authToken = null
  try { await sendRequest({ url: 'https://api.example.com/orders', headers: {} }) }
  catch (err) { console.log('被拦截:', (err as Error).message) }
  console.log(validateForm({ name: 'A', email: 'bad', password: '123' }))
  // ['name: 至少 2 个字符', 'email: 格式不正确', 'password: 至少 8 位']
}
void demo()`
const goMiddlewareCode = `package main
import (
	"log"
	"net/http"
	"time"
)
type Middleware func(http.Handler) http.Handler
// Chain 从后往前包装：Chain(h, Logging, Auth) => Logging(Auth(h))
func Chain(h http.Handler, mws ...Middleware) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- { h = mws[i](h) }
	return h
}
func Recover(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if err := recover(); err != nil {
				log.Printf("panic: %v", err)
				http.Error(w, "internal server error", http.StatusInternalServerError)
			}
		}()
		next.ServeHTTP(w, r)
	})
}
func Logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		next.ServeHTTP(w, r) // 后置代码在 next 返回后执行
		log.Printf("%s %s 耗时 %s", r.Method, r.URL.Path, time.Since(start))
	})
}
func Auth(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.Header.Get("Authorization") == "" {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return // 短路：不调用 next，业务 Handler 不会执行
		}
		next.ServeHTTP(w, r)
	})
}
func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/api/orders", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("orders ok"))
	})
	// 执行顺序：Recover → Logging → Auth → mux
	handler := Chain(mux, Recover, Logging, Auth)
	log.Fatal(http.ListenAndServe(":8080", handler))
}
// curl -i http://localhost:8080/api/orders
//   未带 Authorization -> 401 unauthorized（Logging 仍会打印这一条）
// curl -i -H "Authorization: Bearer x" http://localhost:8080/api/orders
//   200 orders ok（Logging 打印耗时）`
const godotDamageChainCode = `using System;
public class DamageContext {
    public int Amount;
    public bool Blocked;
    public string Trail = "";
    public void Log(string who, string note) { Trail += "[" + who + "] " + note + " | "; }
}
public abstract class DamageHandler {
    protected DamageHandler? Next;
    public DamageHandler SetNext(DamageHandler next) { Next = next; return next; }
    public abstract void Handle(DamageContext ctx);
    protected void Pass(DamageContext ctx) {
        if (!ctx.Blocked) Next?.Handle(ctx); // 约定：未被拦截才继续传递
    }
}
// 第 1 环：无敌帧 —— 直接拦截（短路）
public class InvincibleHandler : DamageHandler {
    private readonly bool _invincible;
    public InvincibleHandler(bool invincible) { _invincible = invincible; }
    public override void Handle(DamageContext ctx) {
        if (_invincible) {
            ctx.Blocked = true;
            ctx.Log("无敌帧", "拦截 " + ctx.Amount + " 点伤害");
            return; // 后续护盾/护甲/扣血都不执行
        }
        Pass(ctx);
    }
}
// 第 2 环：护盾吸收 —— 吸收完可能拦截
public class ShieldHandler : DamageHandler {
    private int _shield;
    public ShieldHandler(int shield) { _shield = shield; }
    public override void Handle(DamageContext ctx) {
        if (_shield > 0 && ctx.Amount > 0) {
            int absorbed = Math.Min(_shield, ctx.Amount);
            _shield -= absorbed;
            ctx.Amount -= absorbed;
            ctx.Log("护盾", "吸收 " + absorbed + "，剩余盾 " + _shield);
            if (ctx.Amount == 0) {
                ctx.Blocked = true;
                ctx.Log("护盾", "完全吸收，停止传递");
                return;
            }
        }
        Pass(ctx);
    }
}
// 第 3 环：护甲减伤 —— 修正数值后继续传递
public class ArmorHandler : DamageHandler {
    private readonly int _armor;
    public ArmorHandler(int armor) { _armor = armor; }
    public override void Handle(DamageContext ctx) {
        int before = ctx.Amount;
        ctx.Amount = Math.Max(0, ctx.Amount - _armor);
        ctx.Log("护甲", before + " -> " + ctx.Amount);
        Pass(ctx);
    }
}
// 第 4 环：最终扣血（链尾默认处理者）
public class HpHandler : DamageHandler {
    public int Hp { get; private set; } = 100;
    public override void Handle(DamageContext ctx) {
        Hp = Math.Max(0, Hp - ctx.Amount);
        ctx.Log("HP", "扣 " + ctx.Amount + "，剩余 HP=" + Hp);
    }
}
// 组装与使用（放在角色 _Ready 中，不要每帧重建）:
// var chain = new InvincibleHandler(false)
//     .SetNext(new ShieldHandler(15))
//     .SetNext(new ArmorHandler(5))
//     .SetNext(new HpHandler());
// var ctx = new DamageContext { Amount = 30 };
// chain.Handle(ctx);
// ctx.Trail => "[护盾] 吸收 15... [护甲] 15 -> 10 [HP] 扣 10... "`
const fullApprovalChainCode = `interface ApprovalContext {
  applicant: string
  days: number
  trail: string[]
}
interface Decision { approved: boolean; by: string; note: string }
abstract class ApprovalNode {
  protected next: ApprovalNode | null = null
  setNext(node: ApprovalNode): ApprovalNode { this.next = node; return node }
  handle(ctx: ApprovalContext): Decision {
    const own = this.decide(ctx)
    if (own) {
      ctx.trail.push(this.name + ' → ' + (own.approved ? '批准' : '驳回'))
      return own
    }
    ctx.trail.push(this.name + ' → 转交')
    if (!this.next) return { approved: false, by: 'none', note: '链尾无处理者' }
    return this.next.handle(ctx)
  }
  protected abstract get name(): string
  protected abstract decide(ctx: ApprovalContext): Decision | null
}
// 通用节点：maxDays 内批准，否则返回 null 表示转交
class ActionApprover extends ApprovalNode {
  constructor(private readonly label: string, private readonly maxDays: number) { super() }
  protected get name(): string { return this.label }
  protected decide(ctx: ApprovalContext): Decision | null {
    return ctx.days <= this.maxDays
      ? { approved: true, by: this.label, note: '在权限 ' + this.maxDays + ' 天内' }
      : null
  }
}
// 默认处理者：永远接住，记录并转人工
class DefaultApprover extends ApprovalNode {
  protected get name(): string { return 'HR默认处理者' }
  protected decide(_ctx: ApprovalContext): Decision | null {
    return { approved: false, by: 'HR', note: '超过所有审批级别，转人工复核' }
  }
}
interface ApproverConfig {
  label: string
  maxDays: number
}
// 配置驱动组装：自动挂默认处理者 + 校验配置
function buildChain(configs: ApproverConfig[]): ApprovalNode {
  if (configs.length === 0) throw new Error('审批链配置不能为空')
  const nodes = [...configs]
    .sort((a, b) => a.maxDays - b.maxDays)
    .map((c) => new ActionApprover(c.label, c.maxDays))
  nodes.push(new DefaultApprover())
  for (let i = 0; i < nodes.length - 1; i++) nodes[i].setNext(nodes[i + 1])
  return nodes[0]
}
const chain = buildChain([
  { label: '组长', maxDays: 2 },
  { label: '经理', maxDays: 5 },
  { label: '总监', maxDays: 10 },
])
function submit(applicant: string, days: number): void {
  const ctx: ApprovalContext = { applicant, days, trail: [] }
  const decision = chain.handle(ctx)
  console.log('[' + applicant + '] ' + days + ' 天 -> ' + (decision.approved ? '批准' : '驳回') + ' by ' + decision.by)
  console.log('  trail: ' + ctx.trail.join(' ; '))
}
submit('张三', 1)
submit('李四', 4)
submit('赵六', 15)`
const fullApprovalOutput = `[张三] 1 天 -> 批准 by 组长
  trail: 组长 → 批准
[李四] 4 天 -> 批准 by 经理
  trail: 组长 → 转交 ; 经理 → 批准
[赵六] 15 天 -> 驳回 by HR
  trail: 组长 → 转交 ; 经理 → 转交 ; 总监 → 转交 ; HR默认处理者 → 驳回`
// ============ 动画 A：审批请求沿链传递 ============
interface CoHandler { name: string; icon: string; limit: number; rule: string }
const coHandlers: CoHandler[] = [
  { name: '组长', icon: '👔', limit: 2, rule: '≤ 2 天' },
  { name: '经理', icon: '👓', limit: 5, rule: '≤ 5 天' },
  { name: '总监', icon: '🎩', limit: 10, rule: '≤ 10 天' },
  { name: 'HR 默认处理者', icon: '🛟', limit: Infinity, rule: '默认兜底' },
]
const coAmounts = [1, 3, 7, 15]
const coCenters = [16, 39, 62, 85]
const coAmount = ref(1)
const coCursor = ref(-1)
const coPos = ref(3)
const coStatuses = ref<string[]>(['idle', 'idle', 'idle', 'idle'])
const coPlaying = ref(false)
const coLog = ref<string[]>([])
const coResult = ref('')
type CoFrameKind = 'arrive' | 'pass' | 'handle'
interface CoFrame { kind: CoFrameKind; idx: number; pos: number }
const coSteps = computed(() => {
  const list: { idx: number; pass: boolean }[] = []
  for (let i = 0; i < coHandlers.length; i++) {
    if (coAmount.value <= coHandlers[i].limit) {
      list.push({ idx: i, pass: false })
      break
    }
    list.push({ idx: i, pass: true })
  }
  return list
})
const coFrames = computed<CoFrame[]>(() => {
  const frames: CoFrame[] = []
  for (const step of coSteps.value) {
    frames.push({ kind: 'arrive', idx: step.idx, pos: coCenters[step.idx] })
    frames.push({ kind: step.pass ? 'pass' : 'handle', idx: step.idx, pos: coCenters[step.idx] })
  }
  return frames
})
const coFinished = computed(() => {
  const last = coFrames.value[coFrames.value.length - 1]
  return !!last && coCursor.value >= coFrames.value.length - 1
})
const coLastFrame = computed<CoFrame | null>(() => {
  if (coCursor.value < 0) return null
  return coFrames.value[coCursor.value] ?? null
})
const coHops = computed(() => {
  let count = 0
  for (let i = 0; i <= coCursor.value && i < coFrames.value.length; i++) {
    if (coFrames.value[i].kind === 'pass') count++
  }
  return count
})
const coStageText = computed(() => {
  const f = coLastFrame.value
  if (!f) return '⚪ 待机'
  const h = coHandlers[f.idx]
  if (f.kind === 'arrive') return '🔍 ' + h.name + ' 检查中…'
  if (f.kind === 'pass') return '↪ ' + h.name + ' 无法处理 → 传递'
  return '✅ ' + h.name + ' 已处理 → 停止'
})
const coStageClass = computed(() => {
  const f = coLastFrame.value
  if (!f) return 'bg-slate-100 text-slate-500'
  if (f.kind === 'arrive') return 'bg-amber-100 text-amber-700'
  if (f.kind === 'pass') return 'bg-cyan-100 text-cyan-700'
  return 'bg-emerald-100 text-emerald-700'
})
const coBallText = computed(() => {
  const f = coLastFrame.value
  if (!f) return '📝 请假 ' + coAmount.value + ' 天'
  if (f.kind === 'arrive') return '🔍 检查中'
  if (f.kind === 'pass') return '↪ 转交下一环'
  return '✅ 已接住'
})
const coBallClass = computed(() => {
  const f = coLastFrame.value
  if (!f) return 'bg-slate-200 text-slate-600'
  if (f.kind === 'arrive') return 'bg-amber-400 text-slate-800'
  if (f.kind === 'pass') return 'bg-cyan-600 text-white'
  return 'bg-emerald-500 text-white'
})
const coResultClass = computed(() => {
  const f = coLastFrame.value
  if (f && f.kind === 'handle' && f.idx === coHandlers.length - 1) {
    return 'bg-amber-50 text-amber-700 border border-amber-200'
  }
  return 'bg-emerald-50 text-emerald-700 border border-emerald-200'
})
const coCardClass = (i: number) => {
  const s = coStatuses.value[i]
  if (s === 'checking') return 'border-amber-400 bg-amber-50'
  if (s === 'passed') return 'border-cyan-400 bg-cyan-50'
  if (s === 'handled') return 'border-emerald-400 bg-emerald-50'
  return 'border-slate-200 bg-white'
}
const coStatusLabel = (i: number) => {
  const s = coStatuses.value[i]
  if (s === 'checking') return '检查中…'
  if (s === 'passed') return '无法处理 → 传递'
  if (s === 'handled') return '✅ 已处理 → 停止'
  return '等待请求'
}
let coTimer: number | null = null
const clearCoTimer = () => {
  if (coTimer !== null) {
    window.clearTimeout(coTimer)
    coTimer = null
  }
}
const coReset = () => {
  clearCoTimer()
  coPlaying.value = false
  coCursor.value = -1
  coPos.value = 3
  coStatuses.value = ['idle', 'idle', 'idle', 'idle']
  coLog.value = []
  coResult.value = ''
}
const selectCoAmount = (value: number) => {
  coAmount.value = value
  coReset()
}
// 应用下一帧；返回是否还有后续帧
const coApplyNext = (): boolean => {
  const next = coCursor.value + 1
  if (next >= coFrames.value.length) return false
  const f = coFrames.value[next]
  coCursor.value = next
  coPos.value = f.pos
  const h = coHandlers[f.idx]
  if (f.kind === 'arrive') {
    coStatuses.value[f.idx] = 'checking'
    coLog.value.push('请求到达 ' + h.name + '（' + h.rule + '），开始判断…')
    return true
  }
  if (f.kind === 'pass') {
    coStatuses.value[f.idx] = 'passed'
    coLog.value.push(h.name + '：超出权限 → 无法处理，转交下一环')
    return true
  }
  coStatuses.value[f.idx] = 'handled'
  coLog.value.push(h.name + '：已处理 → 停止传递，后续处理者不再收到请求')
  if (f.idx === coHandlers.length - 1) {
    coResult.value = '🛟 默认处理者兜底：' + coAmount.value + ' 天请假由 HR 登记并转人工复核'
  } else {
    coResult.value = '✅ ' + h.name + ' 批准了 ' + coAmount.value + ' 天请假'
  }
  return false
}
const coNext = () => {
  if (coPlaying.value || coFinished.value) return
  coApplyNext()
}
const coPlay = () => {
  if (coPlaying.value) return
  if (coFinished.value) coReset()
  coPlaying.value = true
  const loop = () => {
    const more = coApplyNext()
    if (more && coPlaying.value) {
      coTimer = window.setTimeout(loop, 900)
    } else {
      coPlaying.value = false
    }
  }
  coTimer = window.setTimeout(loop, 350)
}
// ============ 动画 B：中间件管道 ============
type MwScenario = 'ok' | 'auth' | 'rate'
type MwFrameKind = 'enter' | 'pass' | 'handle' | 'block' | 'back' | 'backDone' | 'finish'
interface MwFrame { kind: MwFrameKind; layer: number; pos: number }
const mwScenarios: { key: MwScenario; label: string; icon: string }[] = [
  { key: 'ok', label: 'Token 有效 · 畅通', icon: '✅' },
  { key: 'auth', label: 'Auth 鉴权失败 · 短路', icon: '🔐' },
  { key: 'rate', label: 'RateLimit 限流 · 短路', icon: '🚦' },
]
const mwLayers = [
  { name: 'Logger', icon: '📝', pre: '记录请求开始', post: '写入耗时与状态码' },
  { name: 'Auth', icon: '🔐', pre: '校验 JWT Token', post: '注入用户 ID' },
  { name: 'RateLimit', icon: '🚦', pre: '检查 100 req/min', post: '归还令牌' },
  { name: 'Controller', icon: '🎯', pre: '执行业务逻辑', post: '序列化 JSON' },
]
const mwCenters = [16, 39, 62, 85]
const mwScenario = ref<MwScenario>('ok')
const mwStates = ref<string[]>(['idle', 'idle', 'idle', 'idle'])
const mwCursor = ref(-1)
const mwReqPos = ref(3)
const mwRespPos = ref(-1)
const mwPlaying = ref(false)
const mwLog = ref<string[]>([])
const mwResult = ref('')
const mwStop = computed(() => {
  if (mwScenario.value === 'ok') return 4
  if (mwScenario.value === 'auth') return 1
  return 2
})
const mwFrames = computed<MwFrame[]>(() => {
  const frames: MwFrame[] = []
  const stop = mwStop.value
  for (let i = 0; i < stop; i++) {
    frames.push({ kind: 'enter', layer: i, pos: mwCenters[i] })
    frames.push({ kind: i === 3 ? 'handle' : 'pass', layer: i, pos: mwCenters[i] })
  }
  if (mwScenario.value !== 'ok') {
    frames.push({ kind: 'block', layer: stop, pos: mwCenters[stop] })
  }
  // 响应逆序返回：先经过最后一个已执行的层（短路场景为 stop-1），一路回到 Logger
  for (let i = stop - 1; i >= 0; i--) {
    frames.push({ kind: 'back', layer: i, pos: mwCenters[i] })
    frames.push({ kind: 'backDone', layer: i, pos: i === 0 ? 3 : mwCenters[i - 1] })
  }
  frames.push({ kind: 'finish', layer: -1, pos: 3 })
  return frames
})
const mwFinished = computed(() => {
  const last = mwFrames.value[mwFrames.value.length - 1]
  return !!last && mwCursor.value >= mwFrames.value.length - 1
})
const mwLastFrame = computed<MwFrame | null>(() => {
  if (mwCursor.value < 0) return null
  return mwFrames.value[mwCursor.value] ?? null
})
const mwBlocked = computed(() => mwStates.value.some((s) => s === 'blocked'))
const mwReqVisible = computed(() => mwCursor.value >= 0 && mwReqPos.value >= 0)
const mwPostCount = computed(() => {
  let count = 0
  for (let i = 0; i <= mwCursor.value && i < mwFrames.value.length; i++) {
    if (mwFrames.value[i].kind === 'back') count++
  }
  return count
})
const mwPhase = computed<'idle' | 'forward' | 'back' | 'done'>(() => {
  if (mwCursor.value < 0) return 'idle'
  if (mwFinished.value) return 'done'
  const f = mwLastFrame.value
  if (!f) return 'idle'
  if (f.kind === 'back' || f.kind === 'backDone' || f.kind === 'block') return 'back'
  return 'forward'
})
const mwStageText = computed(() => {
  if (mwPhase.value === 'idle') return '⚪ 待机'
  if (mwPhase.value === 'forward') return '➡️ 前置阶段：请求下行'
  if (mwPhase.value === 'back') return '⬅️ 后置阶段：响应上行'
  return '✅ 已完成'
})
const mwStageClass = computed(() => {
  if (mwPhase.value === 'idle') return 'bg-slate-100 text-slate-500'
  if (mwPhase.value === 'forward') return 'bg-cyan-100 text-cyan-700'
  if (mwPhase.value === 'back') return 'bg-violet-100 text-violet-700'
  return 'bg-emerald-100 text-emerald-700'
})
const mwReqText = computed(() => {
  if (mwBlocked.value) return '⛔ 请求被拦截'
  if (mwPhase.value === 'forward') return '📨 GET /api/orders'
  if (mwPhase.value === 'back') return '📨 GET /api/orders'
  return '📨 请求'
})
const mwRespText = computed(() => {
  if (mwScenario.value === 'ok') return '📦 200 OK'
  if (mwScenario.value === 'auth') return '⛔ 401 Unauthorized'
  return '⛔ 429 Too Many Requests'
})
const mwResultClass = computed(() => {
  if (mwScenario.value === 'ok') return 'bg-emerald-50 text-emerald-700 border border-emerald-200'
  return 'bg-red-50 text-red-700 border border-red-200'
})
const mwCardClass = (i: number) => {
  const s = mwStates.value[i]
  if (s === 'req') return 'border-cyan-400 bg-cyan-50'
  if (s === 'passed' || s === 'handled') return 'border-emerald-400 bg-emerald-50'
  if (s === 'blocked') return 'border-red-400 bg-red-50'
  if (s === 'skipped') return 'border-dashed border-slate-300 bg-slate-100 opacity-50'
  if (s === 'resp') return 'border-violet-400 bg-violet-50'
  if (s === 'done') return 'border-emerald-300 bg-emerald-50'
  return 'border-slate-200 bg-white'
}
const mwStateLabel = (i: number) => {
  const s = mwStates.value[i]
  if (s === 'req') return '▶ 前置执行中'
  if (s === 'passed') return '✓ 前置通过'
  if (s === 'handled') return '✓ 业务处理'
  if (s === 'blocked') return '⛔ 短路拒绝'
  if (s === 'skipped') return '— 已跳过'
  if (s === 'resp') return '◀ 后置执行中'
  if (s === 'done') return '✓ 完成'
  return '等待'
}
let mwTimer: number | null = null
const clearMwTimer = () => {
  if (mwTimer !== null) {
    window.clearTimeout(mwTimer)
    mwTimer = null
  }
}
const mwReset = () => {
  clearMwTimer()
  mwPlaying.value = false
  mwCursor.value = -1
  mwStates.value = ['idle', 'idle', 'idle', 'idle']
  mwReqPos.value = 3
  mwRespPos.value = -1
  mwLog.value = []
  mwResult.value = ''
}
const selectMwScenario = (value: MwScenario) => {
  mwScenario.value = value
  mwReset()
}
const mwApplyNext = (): boolean => {
  const next = mwCursor.value + 1
  if (next >= mwFrames.value.length) return false
  const f = mwFrames.value[next]
  mwCursor.value = next
  if (f.kind === 'enter') {
    const layer = mwLayers[f.layer]
    mwStates.value[f.layer] = 'req'
    mwReqPos.value = f.pos
    mwLog.value.push('→ 请求进入 ' + layer.name + ' 前置：' + layer.pre)
    return true
  }
  if (f.kind === 'pass') {
    const layer = mwLayers[f.layer]
    mwStates.value[f.layer] = 'passed'
    mwLog.value.push(layer.name + '：前置通过，交给下一环')
    return true
  }
  if (f.kind === 'handle') {
    const layer = mwLayers[f.layer]
    mwStates.value[f.layer] = 'handled'
    mwLog.value.push(layer.name + '：执行业务 Handler')
    return true
  }
  if (f.kind === 'block') {
    const layer = mwLayers[f.layer]
    mwStates.value[f.layer] = 'blocked'
    for (let j = f.layer + 1; j < mwLayers.length; j++) {
      mwStates.value[j] = 'skipped'
    }
    mwReqPos.value = f.pos
    mwRespPos.value = f.pos
    const reason = mwScenario.value === 'auth' ? 'Token 缺失/过期' : '超过 100 req/min'
    mwLog.value.push('⛔ ' + layer.name + '：' + reason + ' → 短路返回，后续环节全部跳过')
    return true
  }
  if (f.kind === 'back') {
    const layer = mwLayers[f.layer]
    mwStates.value[f.layer] = 'resp'
    mwRespPos.value = f.pos
    mwLog.value.push('← 响应进入 ' + layer.name + ' 后置：' + layer.post)
    return true
  }
  if (f.kind === 'backDone') {
    const layer = mwLayers[f.layer]
    mwStates.value[f.layer] = 'done'
    mwRespPos.value = f.pos
    mwLog.value.push(layer.name + '：后置完成，响应继续回传')
    return true
  }
  // finish
  mwReqPos.value = -1
  mwRespPos.value = f.pos
  if (mwScenario.value === 'ok') {
    mwResult.value = '✅ 200 OK · 4 层前置 + 4 层后置全部执行'
    mwLog.value.push('响应回到客户端：200 OK（Logger 已记录耗时）')
  } else if (mwScenario.value === 'auth') {
    mwResult.value = '⛔ 401 Unauthorized · Auth 短路，RateLimit 与 Controller 被跳过'
    mwLog.value.push('响应回到客户端：401（RateLimit / Controller 全程未执行）')
  } else {
    mwResult.value = '⛔ 429 Too Many Requests · RateLimit 短路，Controller 被跳过'
    mwLog.value.push('响应回到客户端：429（Controller 未执行，Auth 后置归还了上下文）')
  }
  return false
}
const mwNext = () => {
  if (mwPlaying.value || mwFinished.value) return
  mwApplyNext()
}
const mwPlay = () => {
  if (mwPlaying.value) return
  if (mwFinished.value) mwReset()
  mwPlaying.value = true
  const loop = () => {
    const more = mwApplyNext()
    if (more && mwPlaying.value) {
      mwTimer = window.setTimeout(loop, 850)
    } else {
      mwPlaying.value = false
    }
  }
  mwTimer = window.setTimeout(loop, 350)
}
onUnmounted(() => {
  clearCoTimer()
  clearMwTimer()
})
</script>
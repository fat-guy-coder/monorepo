<template> <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200"> <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between"> <div>
          <h1 class="text-2xl font-bold text-slate-800">装饰者模式 Decorator</h1>
          <p class="text-sm text-slate-500 mt-1">在运行时给对象逐层「套壳」叠加职责：接口保持不变，每包一层就多一项能力，比子类继承灵活得多</p> </div> <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">结构型模式</span> </div> </div> </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />
      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题：为什么不用继承？
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> <strong>装饰者模式（Decorator Pattern）</strong>是一种结构型设计模式：允许在不修改原对象、也不改变其接口的前提下， 通过把对象放进一个「<strong>实现了同一接口的特殊封装对象</strong>」里，<strong>在运行时动态地为它追加职责</strong>。 每个装饰器都持有内层组件，在把请求委托给内层之前或之后做点额外的事；多个装饰器层层嵌套，就形成了一条可自由组装的能力链。 </p>
        <p class="text-slate-600 mb-4 leading-relaxed"> 它要解决的核心痛点是「<strong>组合爆炸</strong>」。假设一杯咖啡有 3 种可选配料（奶油、糖、牛奶），每一种都可以加或不加， 还要考虑叠加顺序——如果靠继承为每种组合建一个子类，3 种配料就需要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">2³ = 8</code> 个子类； 再加一种配料就翻倍成 16 个，再加一种 32 个……如果不同配料还能重复叠加，子类数量直接失控。 装饰者把「组合」从<strong>编译期的类继承树</strong>搬到了<strong>运行期的对象嵌套</strong>：只需要每种配料一个装饰器类，任意拼装、任意顺序、随时增删。 </p>
        <div class="mb-4"> <Code language="text" :code="inheritanceExplosionDiagram" title="🧭 继承方案 vs 装饰者方案" :hiddenToolbar="true" /> </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4"> <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🔁 接口不变</p>
            <p class="text-xs text-cyan-700 leading-relaxed">装饰器与被装饰对象实现<strong>同一个接口</strong>，对客户端来说「包了几层」完全透明，拿到的还是那个 <code class="font-mono">Coffee</code> / <code class="font-mono">http.Handler</code> / <code class="font-mono">ICharacter</code>。</p>
          </div> <div class="bg-violet-50 border border-violet-200 rounded-xl p-4"> <p class="text-sm font-semibold text-violet-800 mb-1">🧱 动态叠加</p>
            <p class="text-xs text-violet-700 leading-relaxed">「加牛奶、加糖、加日志、加缓存」发生在<strong>运行时</strong>，由 client 决定包哪几层、以什么顺序包；不需要在编译期穷举组合。</p> </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4"> <p class="text-sm font-semibold text-emerald-800 mb-1">🧩 单一职责</p>
            <p class="text-xs text-emerald-700 leading-relaxed">日志、缓存、压缩、重试各写一个装饰器，彼此独立、可单独测试；核心组件只保留核心业务，不被横切逻辑污染。</p> </div> </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 前端到处都是装饰者：React 的<strong>高阶组件（HOC）</strong> <code class="bg-purple-100 px-1 rounded text-xs font-mono">withAuth(Page)</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">withLogging(Component)</code> 接收一个组件、返回一个增强版组件； 高阶函数 <code class="bg-purple-100 px-1 rounded text-xs font-mono">withRetry(fn)</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">withCache(fn)</code> 接收一个函数、返回同签名的新函数； <code class="bg-purple-100 px-1 rounded text-xs font-mono">axios</code> 的请求 / 响应拦截器、Vue 的 composable 组合、Node 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Transform</code> 流管道，本质上都是「套一层、委托内层、前后加点料」。 </p> </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 中间件是装饰者最经典的范例： <code class="bg-teal-100 px-1 rounded text-xs font-mono">func withLogging(next http.Handler) http.Handler</code> 接收一个 handler 并返回一个新的 handler， 返回值仍然是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code>，可以继续被 <code class="bg-teal-100 px-1 rounded text-xs font-mono">withAuth</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">withRecover</code> 层层包裹。 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">gzip.NewWriter(w)</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">bufio.NewReader(r)</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">promhttp.Handler()</code> 同样是在不改变 <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Reader/Writer</code> 接口的情况下追加压缩、缓冲、埋点能力。 </p> </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 就像<strong>穿衣服 / 点奶茶</strong>：先穿一件基础 T 恤（核心组件），天冷了套一件外套（加保暖），再围一条围巾（加装饰），最后戴手套。 每一件衣服都还是「穿在身上」且不改变你本人的身体；你可以自由决定加几件、什么顺序、什么时候脱掉最外层。 奶茶也是：基础茶底 + 珍珠 + 奶盖 + 少冰，每加一样价格和描述累加，杯子本身没变——这就是装饰者在生活中的样子。 </p> </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：同接口 + 持有内层 + 委托
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 装饰者的结构只比组合多了一条关键约束：<strong>装饰器和被装饰者实现同一个 Component 接口</strong>， 并且装饰器内部<strong>持有</strong>一个 Component 引用。正因如此，装饰器可以包住具体组件，也可以包住另一个装饰器， 无限嵌套后对外仍然是一个 Component——这就是「透明性」。 </p>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">咖啡例子</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 中间件例子</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Component 抽象组件</td>
                <td class="px-4 py-2 border border-slate-200">定义客户端使用的统一接口，具体组件与装饰器都实现它</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Coffee.cost()/description()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Handler</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">ConcreteComponent 具体组件</td>
                <td class="px-4 py-2 border border-slate-200">真正干核心业务的对象，可被装饰</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SimpleCoffee</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">helloHandler</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">Decorator 抽象装饰器</td>
                <td class="px-4 py-2 border border-slate-200">实现 Component，内部持有 Component（被装饰者），默认把调用转发给它</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CoffeeDecorator</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">withLogging / withAuth</code></td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">ConcreteDecorator 具体装饰器</td>
                <td class="px-4 py-2 border border-slate-200">在委托前后增加额外状态或行为</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MilkDecorator / SugarDecorator</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">日志 / 鉴权 / 压缩包装函数</code></td>
              </tr> </tbody> </table> </div> <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 装饰者结构图" :hiddenToolbar="true" /> </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">三条铁律（缺一不可）</h3> <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>同接口</strong>：装饰器实现与组件完全相同的接口，否则客户端拿到装饰后的对象就无法按原类型使用（透明性被破坏）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>持有并委托内层</strong>：装饰器构造时接收一个 Component（抽象类型，不是具体类），在方法里先/后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">inner.process()</code>；不委托就变成了「替换」而不是「装饰」。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>只加职责，不改变接口语义</strong>：装饰器可以在前后记录日志、加价格、压缩输出，但调用的契约（参数、返回类型、主要语义）必须保持；如果你想改变接口形状，那是适配器的事。</span> </li>
        </ol> <h3 class="text-md font-semibold text-slate-700 mb-2">一次调用如何穿透多层装饰</h3> <div class="mb-4">
          <Code language="text" :code="callFlowDiagram" title="🧭 请求去程与回程" :hiddenToolbar="true" /> </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>装饰器的<strong>顺序是有语义的</strong>： 比如「日志 → 缓存 → 核心」和「缓存 → 日志 → 核心」行为不同——前者缓存命中时日志仍会记录，后者缓存命中时根本不会进入日志层。 设计时要在脑子里跑一遍「请求先去哪层、返回从哪层回」，并在构造链的地方写注释说明顺序意图。</p> </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 Godot+C# / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 判断该不该用装饰者，先问：<strong>「接口需要保持不变吗？我是不是想在调用前后动态加一些可选行为？」</strong> 如果是，并且这些行为需要<strong>任意组合、随时开关</strong>，装饰者就比继承合适；如果行为是固定的、组合很少，可能直接堆几个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if</code> 更简单。 </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>高阶组件（HOC）/ 高阶函数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withAuth(Page)</code> 在未登录时拦截渲染、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLoading(Component)</code> 在请求期间注入骨架屏；被包装组件的 props / 接口保持不变。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>请求包装链</strong>：日志 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLogging</code>、缓存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withCache</code>、重试 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withRetry</code>、超时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withTimeout</code>，按需组合成最终 API 函数；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">axios</code> 拦截器、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fetch</code> 中间件是同一思想的框架化实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Vue 复用机制</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v-focus</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v-permission</code> 自定义指令在元素上「附加行为」而不改变组件本身；Composable（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">useLoading(useFetch())</code>）也是把能力一层层包在现有逻辑外。（老式 mixin 同样是在组件外加能力，但命名冲突和来源不清，优先选 composable / HOC。）</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Node 流与 Web Streams</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">zlib.createGzip()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Transform</code> 流把可读流套成「边读边压缩 / 边读边解析」的流；多个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.pipe()</code> 串联就是装饰链。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>表单 / 组件增强</strong>：给基础输入组件包一层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withDebounce</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withValidation</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withTelemetry</code>，避免为每种小功能派生 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DebouncedValidatedInput</code> 这种子类。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>HTTP 中间件（http.Handler 包装）</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLogging</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withAuth</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withRecover</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withCORS</code> 都是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func(next http.Handler) http.Handler</code>，按需嵌套，核心 handler 只写业务。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>io 流包装</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">gzip.NewWriter(w)</code> 包装 Writer 自动压缩、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bufio.NewReader(r)</code> 包装 Reader 自动缓冲、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">io.LimitReader(r, n)</code> 限制读取量——接口没变，能力叠加。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>可观测与弹性包装</strong>：给服务接口/客户端包一层指标埋点（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">promhttp</code>）、链路追踪、重试、熔断装饰器；核心逻辑保持纯粹。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>CRUD 仓储增强</strong>：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UserRepo</code> 外面包一层缓存装饰器或事务装饰器，接口不变，业务层无感知。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>角色属性 / Buff 叠加</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ICharacter { Attack(), Defense(), Describe() }</code> 是 Component；武器装饰器加攻击、护甲装饰器加防御、狂暴 Buff 装饰器把攻击乘倍率、中毒 Buff 在回合结束时扣血——所有效果都是可叠加的装饰器，装备/状态变化时重新组合即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>可组合的状态效果（DoT / 护盾 / 减伤）</strong>：每个状态效果包一层逻辑，比在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage()</code> 里写十几个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (hasShield)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (hasArmor)</code> 更清晰，也更容易做「效果到期自动移除最外层」。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>技能 / 伤害管线</strong>：伤害计算器核心是「基础伤害」，外面依次套「暴击倍率」「元素克制」「护盾吸收」「最终减伤」装饰器；顺序就是结算顺序，一目了然，也方便调试面板逐层展示每一步。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>Godot 节点 / 资源包装</strong>：给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioStreamPlayer</code> 包一层淡入淡出、给存档流包一层压缩/加密，都属于同接口或窄接口的行为叠加。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程与生活</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>衣服 / 奶茶 / 礼物包装</strong>：T 恤 + 外套 + 围巾；茶底 + 珍珠 + 奶盖；礼品盒 + 丝带 + 贺卡——每加一层属性（价格、描述、保暖度）都在原有基础上累加。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>物流包装流水线</strong>：包裹 → 气泡膜 → 纸箱 → 防潮袋 → 运单；每一步都还是「可运输的包裹」，但多了一道保护。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>咖啡 / 汉堡点单</strong>：加芝士、加培根、加酱料，价格累加，基础商品不变；点单系统只需要一个基础 SKU 加一组可选项。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">📋 何时用 / 何时别用 / 常见误用</h3> <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">判断维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">具体说明</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">✅ 何时用</td>
                <td class="px-4 py-2 border border-slate-200"> ① 需要在不修改原类、不产生大量子类的情况下，动态追加职责；<br/> ② 可选功能可以<strong>任意组合、重复叠加、运行时开关</strong>（咖啡配料、中间件、Buff）；<br/> ③ 横切关注点（日志、缓存、重试、鉴权、埋点）需要从核心业务中剥离；<br/> ④ 要求对客户端透明：包装后的对象仍可当作原接口使用（如仍是一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">http.Handler</code>、仍是一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Coffee</code>）；<br/> ⑤ 需要能「一层层剥掉」——例如 Buff 到期移除最外层装饰器，比在核心对象里撤销状态更清晰。 </td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">❌ 何时别用</td>
                <td class="px-4 py-2 border border-slate-200"> ① 功能组合固定且很少：直接写子类或简单分支，别硬套层层嵌套；<br/> ② 需要<strong>改变接口形状</strong>或转换数据格式 → 用适配器；<br/> ③ 需要<strong>控制访问权限 / 延迟创建 / 远程代理</strong> → 用代理；<br/> ④ 需要把多个子系统合并成简化入口 → 用外观；<br/> ⑤ 性能极敏感且调用链很长（例如每帧调用的渲染/AI 逻辑），多层虚调用与分配可能成为负担；<br/> ⑥ 包装后依赖内部固定顺序、且顺序经常变动时，复杂链会让 bug 很难定位。 </td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">⚠️ 常见误用</td>
                <td class="px-4 py-2 border border-slate-200"> ① 装饰器顺序写反：日志想覆盖缓存命中却没包在最外层；<br/> ② 装饰器「不委托内层」直接返回新结果，导致内层逻辑丢失（变成替换）；<br/> ③ 每个小功能都派生一个子类，重现继承爆炸；<br/> ④ 装饰器偷偷增加新方法（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">getCached()</code>），但客户端只持有 Component 类型根本调不到，接口不一致；<br/> ⑤ 多层包装后调试困难，堆栈里全是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Decorator.process</code>，缺乏命名与日志；<br/> ⑥ 把有状态/资源生命周期的对象包得太多层，忘记在合适的层释放资源。 </td>
              </tr> </tbody> </table> </div> <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 与适配器 / 代理 / 外观模式的区别</h3>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心目的</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口关系</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否新增行为</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th> </tr> </thead> <tbody class="text-slate-600">
              <tr class="bg-cyan-50/40"> <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">装饰者 Decorator</td>
                <td class="px-4 py-2 border border-slate-200">动态叠加职责</td>
                <td class="px-4 py-2 border border-slate-200">与组件<strong>实现同一接口</strong>，持有并委托内层</td>
                <td class="px-4 py-2 border border-slate-200"><strong>是</strong>，在委托前后加行为</td>
                <td class="px-4 py-2 border border-slate-200">咖啡加料、HOC、中间件、Buff、日志/缓存/重试</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">适配器 Adapter</td>
                <td class="px-4 py-2 border border-slate-200">让不兼容接口协作</td>
                <td class="px-4 py-2 border border-slate-200">实现 Target，<strong>转换</strong> Adaptee 接口</td>
                <td class="px-4 py-2 border border-slate-200">否（只翻译，不增强）</td> <td class="px-4 py-2 border border-slate-200">旧 API、第三方 SDK 包装、ACL</td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">代理 Proxy</td>
                <td class="px-4 py-2 border border-slate-200">控制对对象的访问</td>
                <td class="px-4 py-2 border border-slate-200">与目标<strong>实现同一接口</strong>，通常一对一代理</td>
                <td class="px-4 py-2 border border-slate-200">通常否，重点是访问控制 / 延迟创建</td>
                <td class="px-4 py-2 border border-slate-200">权限拦截、懒加载、远程代理、缓存代理</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">外观 Facade</td>
                <td class="px-4 py-2 border border-slate-200">简化复杂子系统</td>
                <td class="px-4 py-2 border border-slate-200"><strong>定义新的简化接口</strong>，背后协调多个对象</td>
                <td class="px-4 py-2 border border-slate-200">否（是编排，不是单对象包装）</td>
                <td class="px-4 py-2 border border-slate-200">一键下单、启动流程封装、SDK 聚合</td> </tr> </tbody> </table> </div>
        <p class="text-slate-600 mb-4 leading-relaxed"> 最容易混淆的是<strong>装饰者与代理</strong>：两者都实现同一接口、都持有目标对象。区别在于<strong>意图</strong>—— 装饰者是为了「<strong>加上新能力</strong>」且通常可以任意多层叠加（加糖再加奶再加奶油）； 代理是为了「<strong>控制访问</strong>」且一般只包一层（鉴权、懒加载、远程调用），并不以叠加功能为目的。 而<strong>适配器</strong>是「换接口形状」，<strong>外观</strong>是「合并入口」，看到接口有没有变、目的是什么就能分辨。 </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：装饰器不是「万能 if 消除器」</strong><br/> 如果逻辑之间需要互相知道状态（例如「免疫护盾存在时，减伤 Buff 不生效」），把它们写成互不感知的独立装饰器会造成隐式依赖。 这时候应把这些交互规则收敛到上层编排（或状态机 / 效果管理器）里，而不是让装饰器彼此偷偷 reach 对方的内部字段。 </p> </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给装饰链一个<strong>集中装配点</strong>（工厂函数或 composition root）： <code class="bg-emerald-100 px-1 rounded text-xs font-mono">const handler = withLogging(withAuth(withHeader(core)))</code>。 链的顺序只在这一处决定，业务里不会到处出现 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">new XxxDecorator(...)</code>； 调试时也能一眼看出完整调用顺序。每个装饰器保持无状态或状态自包含，便于单测。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>函数式语言 / 现代 TS 里，<strong>高阶函数往往比装饰器类更轻</strong>： <code class="bg-blue-100 px-1 rounded text-xs font-mono">withRetry(withCache(fetchPrice))</code> 不需要抽象基类，也不必处理 <code class="bg-blue-100 px-1 rounded text-xs font-mono">this</code> 绑定。 但如果你需要「运行时维护一个可增删的装饰器列表」「需要按类型识别某一层」「需要显式暴露层信息」， 接口 + 装饰器类会更结构化。两种都是装饰者，按场景选形态即可。</p> </aside>
      </section>
      <!-- 4. 动画一：层层包裹 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：咖啡逐层包裹——装饰器环从外圈套上
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 中心是核心组件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SimpleCoffee</code>（¥5）。 每点一次「加奶油 / 加糖 / 加奶」，就会在<strong>最外圈新增一个装饰器环</strong>——它实现同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Coffee</code> 接口， 并持有里面那一层；描述与总价实时累加。点「移除最外层」等价于「这个 Buff 到期 / 撤掉最后一层包装」。 <br/><span class="text-xs text-slate-400">（最多叠加 5 层，方便观察环的套叠关系）</span> </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <!-- 状态栏 -->
          <div class="flex flex-wrap items-center gap-2 mb-4 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2.5 py-1 rounded-full">🧱 装饰层数：{{ layers.length }} / {{ MAX_LAYERS }}</span>
            <span v-if="layers.length > 0" class="bg-fuchsia-100 text-fuchsia-700 px-2.5 py-1 rounded-full">最外层：{{ layers[layers.length - 1].icon }} {{ layers[layers.length - 1].name }}Decorator</span>
            <span v-else class="bg-slate-200 text-slate-600 px-2.5 py-1 rounded-full">尚未包装，仅核心组件</span>
            <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full font-mono">总价 ¥{{ totalPrice }}</span> </div>
          <!-- 环形包裹舞台 -->
          <div class="relative h-[420px] flex items-center justify-center bg-gradient-to-br from-slate-50 to-blue-50 rounded-xl border border-slate-200 mb-4 overflow-hidden">
            <TransitionGroup
              name="ring"
              tag="div"
              class="absolute inset-0"
              enter-active-class="transition-all duration-500 ease-out"
              enter-from-class="opacity-0 scale-50"
              enter-to-class="opacity-100 scale-100"
              leave-active-class="transition-all duration-300 ease-in"
              leave-from-class="opacity-100 scale-100"
              leave-to-class="opacity-0 scale-50"> <div
                v-for="(layer, i) in layers"
                :key="layer.id"
                class="absolute inset-0 m-auto rounded-full border-4 transition-all duration-500"
                :class="layer.ringClass"
                :style="{ width: (150 + i * 58) + 'px', height: (150 + i * 58) + 'px' }"> <span
                  class="absolute left-1/2 -translate-x-1/2 -top-3.5 whitespace-nowrap text-[11px] font-medium px-2 py-0.5 rounded-full border shadow-sm"
                  :class="layer.chipClass">
                  {{ layer.icon }} {{ layer.name }} +¥{{ layer.price }}
                </span> </div> </TransitionGroup>
            <!-- 核心组件 -->
            <div class="relative z-10 w-28 h-28 rounded-full bg-gradient-to-br from-amber-700 to-amber-900 text-white flex flex-col items-center justify-center shadow-xl transition-all duration-500">
              <span class="text-3xl">☕</span> <span class="text-xs font-semibold mt-1">基础咖啡</span> <span class="text-[10px] opacity-80">¥5</span>
            </div>
            <!-- 底部提示 -->
            <p v-if="layers.length === 0" class="absolute bottom-4 left-0 right-0 text-center text-xs text-slate-400"> 点击下方按钮，在核心组件外逐层套上装饰器 </p>
          </div>
          <!-- 描述 / 价格结果 -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-4">
            <div class="bg-white rounded-lg border border-slate-200 p-3 transition-all duration-500">
              <p class="text-[10px] text-slate-400 mb-1 font-mono">// description()（每层向外追加）</p>
              <p class="text-sm font-medium text-slate-800">{{ description }}</p> </div>
            <div class="bg-white rounded-lg border border-emerald-200 p-3 transition-all duration-500">
              <p class="text-[10px] text-slate-400 mb-1 font-mono">// cost()（每层向内委托后累加）</p>
              <p class="text-sm font-medium text-emerald-700"> 基础 5 <span v-for="(layer, i) in layers" :key="layer.id" class="transition-all duration-300"> + {{ layer.price }}<span class="text-[10px] text-slate-400">({{ layer.name }})</span> </span> = <strong class="text-lg">¥{{ totalPrice }}</strong> </p>
            </div> </div>
          <!-- 嵌套表达式 -->
          <div class="bg-slate-900 rounded-xl p-3 mb-4 overflow-x-auto"> <p class="text-[10px] text-slate-400 mb-1 font-mono">// 当前对象嵌套结构（最外层在左）</p>
            <p class="text-xs font-mono text-emerald-300 whitespace-nowrap transition-all duration-500">{{ wrapExpression }}</p> </div>
          <!-- 按钮 -->
          <div class="flex flex-wrap items-center gap-2"> <button
              v-for="meta in layerMetas"
              :key="meta.type"
              @click="addLayer(meta.type)"
              :disabled="layers.length >= MAX_LAYERS"
              :class="[
                'px-3 py-2 rounded-lg text-xs font-medium border transition-all duration-150 active:scale-95 disabled:opacity-40 disabled:cursor-not-allowed',
                meta.btnClass
              ]">+ {{ meta.icon }} {{ meta.name }} ¥{{ meta.price }}</button> <button
              @click="removeLayer"
              :disabled="layers.length === 0"
              class="px-3 py-2 rounded-lg bg-white border border-red-200 text-red-600 text-xs font-medium hover:bg-red-50 disabled:opacity-40 active:scale-95 transition-all duration-150">✂️ 移除最外层</button>
            <button
              @click="resetLayers"
              class="px-3 py-2 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
          </div> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每加一层，接口不变</strong>：最外层的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MilkDecorator</code> 仍然 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">implements Coffee</code>；客户端调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">coffee.cost()</code> 时，并不知道背后包了几层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>价格是「向内委托 + 加上自己」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Milk.cost() = inner.cost() + 3</code>，一层层递归到基础咖啡的 5 元，再一层层带着结果返回累加。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>移除最外层就是解包</strong>：当前对象引用改成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">inner</code> 即可，内层完全不受影响——这也是为什么装饰者适合「临时效果」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>顺序可复现</strong>：先加奶油再加糖，与先加糖再加奶油，总价相同但 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">description()</code> 的拼接顺序和调用链不同；实际业务里像「日志 → 缓存 → 核心」这种顺序会影响缓存命中时日志是否执行。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 这就像冬天出门：先穿基础 T 恤（核心组件），再套针织衫（加一层）、再套冲锋衣（再加一层）、最后围围巾。 你本人还是你，别人看到的还是「一个穿好衣服的人」；如果进屋热了，脱掉最外面的围巾（移除最外层），里面的衣服照样完整。 如果要用继承实现「T 恤 + 针织衫 + 冲锋衣 + 围巾」和「T 恤 + 冲锋衣」等所有穿法，就得分别为每种组合建一个子类——没人会这么写代码。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：别让装饰器「反客为主」</strong><br/> 动画中每个环只做一件事（加价格 / 改描述），并且都委托了内层。如果某个「糖装饰器」在实际代码里直接把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">cost()</code> 写死成 10 元而不调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">inner.cost()</code>， 那先加的奶油就白加了——这不是装饰，是覆盖。每个装饰器方法的第一习惯动作应该是「调用内层并拿到结果」，再在这个结果上加工。 </p> </aside>
      </section>
      <!-- 5. 动画二：调用链穿透 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：调用链穿透——日志 / 缓存 / 压缩如何逐层进出
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 这套文本处理管线是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Logging(Cache(Compress(Core)))</code>。 点击「播放请求」：请求<strong>由外向内</strong>依次穿过日志、缓存、压缩，抵达核心组件完成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">trim + upper</code>； 结果再<strong>由内向外</strong>返回，压缩层改写结果、缓存层写入缓存、日志层打印耗时，最终回到客户端——客户端始终只看到同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">process(input)</code> 接口。 </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <!-- 状态栏 -->
          <div class="flex flex-wrap items-center gap-2 mb-4 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2.5 py-1 rounded-full">🧬 管线深度：4 层（3 装饰器 + 1 核心）</span> <span :class="[
              'px-2.5 py-1 rounded-full font-mono transition-all duration-500',
              callDirection === 'down' ? 'bg-cyan-100 text-cyan-700' :
              callDirection === 'up' ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-600'
            ]">{{ callDirectionText }}</span>
            <span class="bg-white text-slate-500 px-2.5 py-1 rounded-full border border-slate-200">步骤 {{ callStep + 1 }} / {{ callSteps.length }}</span>
          </div>
          <!-- 节点链 -->
          <div class="grid grid-cols-5 gap-2 mb-3 min-w-[560px] overflow-x-auto"> <div
              v-for="(node, i) in callNodes"
              :key="node.name"
              :class="[
                'rounded-xl border-2 p-3 text-center transition-all duration-500',
                callActiveNode === i ? 'border-cyan-400 bg-cyan-50 shadow-lg scale-105' : 'border-slate-200 bg-white'
              ]"> <div class="text-xl mb-1">{{ node.icon }}</div>
              <p class="text-[11px] font-semibold text-slate-800 leading-tight">{{ node.name }}</p>
              <p class="text-[9px] text-slate-400 font-mono mt-1 break-all">{{ node.desc }}</p>
              <p v-if="callActiveNode === i" class="text-[9px] text-cyan-600 mt-1 font-medium">● 当前执行</p> </div> </div>
          <!-- 穿透轨道 -->
          <div class="relative h-9 mb-4"> <div class="absolute top-1/2 left-[10%] right-[10%] h-1 -translate-y-1/2 bg-slate-200 rounded-full"></div>
            <div
              class="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 transition-all duration-500 ease-out"
              :style="{ left: callDotPos + '%' }"> <div :class="[
                'w-7 h-7 rounded-full flex items-center justify-center text-xs shadow-lg transition-all duration-500',
                callDirection === 'up' ? 'bg-emerald-500 text-white' : 'bg-cyan-500 text-white',
                callActiveNode < 0 ? 'opacity-0' : 'opacity-100'
              ]">{{ callDirection === 'up' ? '◀' : '▶' }}</div> </div> </div>
          <!-- 当前步骤详情 -->
          <div class="bg-slate-900 rounded-xl p-4 mb-4 min-h-[112px]"> <template v-if="callStepInfo">
              <div class="flex flex-wrap items-center gap-2 mb-2"> <span :class="[
                  'text-[10px] px-2 py-0.5 rounded-full font-mono',
                  callStepInfo.dir === 'down' ? 'bg-cyan-500/20 text-cyan-300' : 'bg-emerald-500/20 text-emerald-300'
                ]">{{ callStepInfo.dir === 'down' ? '去程 ▼' : '回程 ▲' }}</span>
                <span class="text-sm font-semibold text-white">{{ callStepInfo.title }}</span> </div>
              <p class="text-xs text-slate-300 mb-2 leading-relaxed">{{ callStepInfo.detail }}</p>
              <p class="text-[11px] font-mono text-amber-300 whitespace-pre-wrap break-all">{{ callStepInfo.code }}</p> </template>
            <p v-else class="text-xs text-slate-500 font-mono leading-relaxed"> // 点击「播放请求」观察：<br/> // 请求 → 日志装饰器 → 缓存装饰器 → 压缩装饰器 → 核心组件<br/> // 结果 ← 日志装饰器 ← 缓存装饰器 ← 压缩装饰器 ← 核心组件 </p>
          </div>
          <!-- 步骤轨迹 -->
          <div class="space-y-1 max-h-48 overflow-y-auto mb-4 pr-1"> <div
              v-for="(step, i) in callSteps"
              :key="i"
              :class="[
                'flex items-start gap-2 text-xs px-2.5 py-1.5 rounded-lg transition-all duration-300',
                i === callStep ? 'bg-cyan-50 text-cyan-800 border border-cyan-200 shadow-sm' :
                i < callStep ? 'bg-white text-slate-500 border border-slate-100' : 'text-slate-300 border border-transparent'
              ]"> <span class="font-mono shrink-0">{{ step.dir === 'down' ? '↓' : '↑' }}</span>
              <span class="shrink-0">{{ callNodes[step.node].icon }}</span> <span><strong>{{ step.title }}</strong>：{{ step.detail }}</span> </div>
          </div>
          <!-- 按钮 -->
          <div class="flex flex-wrap items-center gap-2"> <button
              @click="runCall"
              :disabled="callRunning"
              class="px-4 py-2 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 disabled:opacity-40 active:scale-95 transition-all duration-150">▶ 播放请求</button>
            <button
              @click="resetCall"
              class="px-4 py-2 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span class="text-[11px] text-slate-400 ml-auto">注意：去程与回程经过同一批装饰器，但执行的代码位置不同</span> </div> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>去程做「前置处理」</strong>：日志层记录开始时间、缓存层查 key、压缩层准备包装；它们都在调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">super/inner.process()</code> 之前执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心只做核心的事</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseTextProcessor.process()</code> 只负责 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">trim().toUpperCase()</code>，完全不知道日志、缓存、压缩的存在。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>回程做「后置处理」</strong>：内层返回后，压缩层加工结果，缓存层把加工后的最终结果存起来，日志层打印耗时——这解释了为什么「缓存包在压缩外面」时，缓存里存的是压缩后的结果。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>链的每一层都可以独立替换</strong>：不想缓存就去掉 Cache 层；想加「指标上报」就在最外层再包一个 MetricsDecorator，核心组件与其他装饰器一行不改。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 这条穿透链和前端请求管线完全同构：<code class="bg-purple-100 px-1 rounded text-xs font-mono">fetch</code> 核心请求外面套 <code class="bg-purple-100 px-1 rounded text-xs font-mono">retry</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">cache</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">logger</code> 的时候， 「日志在缓存里还是缓存外」直接决定了缓存命中时要不要打日志、日志里看到的是真实请求还是缓存结果。 axios 拦截器链、Koa/Express 中间件的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">await next()</code> 前后两段，正是动画里的去程与回程。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试多层装饰链时，给每一层起「可读的名字」并在入口打印一条带层名的日志（或用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">console.time(层名)</code>）， 比在调试器里看一长串 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Decorator.process</code> 栈帧高效得多。 如果发现某层经常被单独开关，考虑把它做成构造参数或配置项，而不是复制两条链。</p> </aside>
      </section>
      <!-- 6. 实现代码：咖啡装饰器 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：经典咖啡装饰器（TypeScript）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 先写最标准的教科书版本，把「同接口 + 持有内层 + 委托 + 前后加工」四件事写清楚： <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Coffee</code> 是组件接口， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SimpleCoffee</code> 是核心组件， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CoffeeDecorator</code> 是抽象装饰器（持有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">inner: Coffee</code> 并默认委托）， 三个具体装饰器各自在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cost()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">description()</code> 上加工。 </p>
        <div class="mb-4"> <Code language="ts" :code="coffeeDecoratorCode" title="coffee.ts（完整可运行）" /> </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行结果：</p> <div class="mb-4"> <Code language="bash" :code="coffeeOutput" title="📟 Output" />
        </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>构造参数类型是抽象组件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Coffee</code>，不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SimpleCoffee</code></strong>：所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new MilkDecorator(new SugarDecorator(coffee))</code> 才能成立，装饰器可以包装饰器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>抽象基类把「委托」写一次</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cost()</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">this.coffee.cost()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">description()</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">this.coffee.description()</code>；子类用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">super.cost() + 2</code> 在委托结果上加工，避免漏掉委托。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>客户端只看接口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">let coffee: Coffee = new SimpleCoffee()</code>，之后每一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">coffee = new XxxDecorator(coffee)</code> 都把引用替换成更外层的装饰器；业务代码完全不需要知道当前包了几层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不能用继承代替吗？</strong>这里只有 3 种配料，继承方案要写 8 个子类；如果把配料增加到 10 种（考虑组合与重复），子类数量就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2¹⁰ = 1024</code> 个，完全不可维护。装饰器只需要 10 个小类，再加一行组合逻辑。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 在 React 里这段代码大概长这样：<code class="bg-purple-100 px-1 rounded text-xs font-mono">withMilk(withSugar(withCream(Coffee)))</code>， 每个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">withXxx</code> 都是接收组件返回组件的 HOC； 在函数式 TS 里则是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">withMilk(withSugar(costFn))</code>。类装饰器与 HOC 的区别只是「用对象还是函数」承载内层引用，思想完全一样。 </p> </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>装饰器之间不要互相耦合，每个装饰器只依赖抽象组件。 对于「是否允许重复叠加」要有明确策略：像糖、奶油这种可以重复叠加的，装饰器天然支持； 像某些只能生效一次的状态（如护盾），要么在装配层去重，要么在装饰器里显式处理，避免上线后叠出 100 层护盾。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：TypeScript 装饰器语法 ≠ 设计模式装饰者</strong><br/> TS/JavaScript 里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">@Component()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">@Injectable()</code> 是<strong>语言层面的注解装饰器</strong>， 它们用来给类/方法附加元数据或改写定义，虽然名字相同，但和 GoF 的装饰者模式不是同一回事。 不过「在函数前后加逻辑」的写法（如某些 AOP 装饰器）与本文模式思想相通，理解时别把「语法糖」和「结构型模式」混为一谈。 </p> </aside>
      </section>
      <!-- 7. 前端实战 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          前端实战：高阶函数包装链 + 类装饰器文本管线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 前端里最实用的装饰者形态是<strong>高阶函数</strong>：它接收一个同签名函数，返回一个「多了某层能力」的同签名函数。 下面两个例子都可以直接跑：第一个是给异步请求加日志 / 重试 / 缓存的完整包装链；第二个是动画里文本处理管线的类装饰器版本。 </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">场景 A：日志 + 重试 + 缓存包装请求函数</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 核心组件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fetchPrice(sku)</code> 模拟一个会偶发失败的远程查询； 我们用三个高阶函数给它套上 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLogging</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withRetry</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withCache</code>。 注意包装顺序：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Logging(Cache(Retry(fetchPrice)))</code>——缓存命中时仍在外层日志里记录，而重试只包住真正调用的地方。 </p>
        <div class="mb-4"> <Code language="ts" :code="hofApiDecoratorCode" title="apiDecorators.ts（完整可运行）" /> </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（耗时可能略有差异）：</p> <div class="mb-4">
          <Code language="bash" :code="hofApiOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每个包装器只依赖函数类型</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AsyncFn&lt;TArgs, TResult&gt;</code> 让日志、重试、缓存都不知道核心函数是查价格还是拉用户，真正做到通用可复用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>组合顺序就是职责顺序</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLogging(withCache(withRetry(fetchPrice)))</code> 里，Retry 在最内层，每次失败只重试真实调用；Cache 包在 Retry 外，重试成功后结果会被缓存；Logging 在最外层，无论命中缓存还是真实请求都会记录一条日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>避免「每次调用都新建缓存」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withCache</code> 里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 是在包装时创建的闭包状态，所以<strong>包装一次、复用返回值</strong>；如果每次请求都重新执行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withCache(fn)(args)</code>，缓存永远命中不了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与 axios 拦截器的对应关系</strong>：请求拦截器 ≈ 去程前置处理，响应拦截器 ≈ 回程后置处理，多个拦截器按注册顺序包裹；框架帮你维护链，而这里我们手动组合。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">场景 B：文本处理管线（日志 / 缓存 / 压缩装饰器类）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed"> 动画里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Logging(Cache(Compress(Core)))</code> 用类装饰器实现如下。 它比咖啡例子多了一点：缓存层有<strong>状态</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code>），压缩层在<strong>回程</strong>加工内层结果——非常适合观察「前后置处理」的差异。 </p>
        <div class="mb-4"> <Code language="ts" :code="textPipelineDecoratorCode" title="textPipeline.ts（完整可运行）" /> </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p> <div class="mb-4">
          <Code language="bash" :code="textPipelineOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>第二次调用命中缓存</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CacheDecorator</code> 的 Map 里已经存了第一次的结果，直接返回，不再进入压缩装饰器和核心组件；但外层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LoggingDecorator</code> 照样打印日志，因为它在缓存层外面。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>正则空白压缩在回程执行</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CompressDecorator</code> 先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">const out = super.process(input)</code> 拿到内层结果，再把连续空白压成一个空格返回。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>换顺序会改变行为</strong>：如果把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LoggingDecorator</code> 放到缓存层里面，第二次调用日志就不会打印；把压缩放到缓存外面，缓存里存的就是未压缩版本、每次命中后都重新压缩。顺序本身就是配置。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把装饰链的组装写成一个导出函数（例如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">createApiClient()</code>）， 让业务代码只 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">import</code> 最终实例；同时为每个装饰器写独立单测（喂固定输入、断言输出）， 再写一条「组合链」测试断言最终行为。装饰者模式最大的风险是顺序误差，测试要把顺序意图<strong>显式锁住</strong>。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>不要用装饰者来做「数据形状转换」： 如果目标是把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">{ user_name }</code> 变成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">{ name }</code>，那是适配器； 如果只是「在调用前后加行为、接口不变」，才是装饰者。判断方法：<strong>包装前后函数/对象的类型签名有没有变？</strong>没变才是装饰者。</p> </aside>
      </section>
      <!-- 8. 后端·Go -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          后端·Go：中间件式 http.Handler 包装
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> Go 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 是完美的 Component 接口： 只有一个方法 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ServeHTTP(w, r)</code>。 装饰器就是一个函数：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func(next http.Handler) http.Handler</code>—— 吃进一个 handler，吐出一个「先做点事再调用 next」的 handler，返回类型仍然是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code>， 所以能无限嵌套。 </p>
        <div class="mb-4"> <Code language="go" :code="goMiddlewareDecoratorCode" title="middleware.go（完整可运行）" /> </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（耗时数字会随机器变化）：</p> <div class="mb-4">
          <Code language="bash" :code="goMiddlewareOutput" title="📟 Output" /> </div> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.HandlerFunc</code> 本身也是适配器</strong>：它把普通函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func(w, r)</code> 适配成实现了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.Handler</code> 接口的类型。所以中间件里可以返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http.HandlerFunc(func(...) {...})</code>——适配器 + 装饰者配合使用。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>嵌套顺序 = 执行顺序</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLogging(withAuth(withHeader(helloHandler{})))</code> 中最外层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withLogging</code> 的代码最先执行，然后进入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withAuth</code>；被鉴权拦截时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withHeader</code> 不会执行，但日志层的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[LOG] &lt;-</code> 仍会打印（因为它在返回路径上）。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>装饰器负责「前后」，核心 handler 只写业务</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">helloHandler</code> 里只有写响应的逻辑；如果以后要加限流、恢复 panic、指标采集，各写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">withXxx</code> 包在最外层即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>工程里常见封装</strong>：很多项目会写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">middleware.Chain(handler, mw1, mw2, ...)</code> 辅助函数，从右往左包或按列表顺序包；无论哪种，本质都是把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code> 叠起来，记得把顺序约定写进函数名或文档。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 标准库里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">gzip.NewWriter</code> 包装 Writer、<code class="bg-teal-100 px-1 rounded text-xs font-mono">bufio.NewReader</code> 包装 Reader、<code class="bg-teal-100 px-1 rounded text-xs font-mono">io.LimitReader</code> 包装 Reader 限制长度， 和这里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">withLogging</code> 包装 Handler 是同一个模式的三种表现：<strong>接口不变，返回一个「多了某种能力」的同接口对象</strong>。 当你能一眼看明白 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.HandlerFunc</code> 的嵌套执行路径，Go 的大部分中间件与库代码对你来说就都透明了。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：中间件顺序与「中途终止」</strong><br/> 鉴权装饰器在拒绝时直接返回、不调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">next</code>，那么内层所有中间件和业务 handler 都不会执行； 但外层中间件的「后置部分」仍会执行（这就是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">withLogging</code> 仍能记录 401 的原因）。 另外，如果中间件改写响应体（比如压缩），<code class="bg-amber-100 px-1 rounded text-xs font-mono">http.ResponseWriter</code> 需要包一层自定义 writer 并正确转发 <code class="bg-amber-100 px-1 rounded text-xs font-mono">WriteHeader</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Write</code>，不要忘记实现 <code class="bg-amber-100 px-1 rounded text-xs font-mono">http.Flusher</code> 等可选接口，否则流式响应会被破坏。 </p> </aside>
      </section>
      <!-- 9. 游戏开发 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          游戏开发（Godot + C#）：角色装备与 Buff 属性叠加
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 游戏里「角色 + 装备 + Buff」是装饰者的天然舞台：基础角色是核心组件，每件装备、每个 Buff 都是一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterDecorator</code>，实现同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ICharacter</code> 接口，并在攻击力、防御力或描述上做叠加。 装备穿上/脱下、Buff 到期消失，只需要在链的外层「加一个 / 去掉最外层」。 </p>
        <div class="mb-4"> <Code language="csharp" :code="godotBuffDecoratorCode" title="CharacterDecorators.cs（Godot 4 C#）" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>属性叠加自动生效</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Attack()</code> 从最外层一路委托到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseHero</code> 拿到 20，再逐层加工：铁剑 +15 得到 35，狂暴 Buff 乘 1.5 得到 52。防御同理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>描述也是累加的</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Describe()</code> 每层追加自己的名字（"基础角色 + 铁剑 + 护甲 + 狂暴"），调试面板 / UI 可以直接展示当前所有生效效果。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>顺序影响结果（乘法 vs 加法）</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Rage(Weapon(hero))</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(20 + 15) * 1.5 = 52</code>，而 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Weapon(Rage(hero))</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">20 * 1.5 + 15 = 45</code>。游戏结算规则要事先约定「加法类装备先算，百分比 Buff 后算」并固定装配顺序。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用组合替代 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;string, float&gt;</code> 万能表</strong>：属性表也能加 Buff，但每加一种奇怪效果就得在结算处写 if；装饰器把每种效果的公式封装在自己的类里，新增效果 = 新增一个装饰器类，不改已有结算代码。</span></li>
        </ul> <h3 class="text-md font-semibold text-slate-700 mb-2">实战建议：把「装配顺序」集中管理</h3> <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>角色生成时按固定顺序包：<strong>基础属性 → 装备（加法）→ 护甲 → 增益 Buff（乘法）→ 减益 / 临时效果</strong>；并在 Character 或 BuffSystem 里维护一个有序的效果列表。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>Buff 到期时从头重新构建整条链（根据当前生效效果列表重新包一遍），比试图在链中间「抽掉某一层」简单且不易出错；效果数量通常个位数，重建成本可忽略。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>如果把装饰器换成每次攻击临时组合，注意<strong>不要在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 每帧 new 装饰器</strong>；状态变化时重建一次即可，减少 GC 压力。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 这和前端「基础组件 + 多个 HOC / 指令叠加」一模一样：一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Button</code> 外面可以包 <code class="bg-purple-100 px-1 rounded text-xs font-mono">withPermission</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">withLoading</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">withTooltip</code>， 每层只关心自己的那点增强；游戏角色外面包装备和 Buff 也是同一个模型，只不过「输出」从渲染变成了攻击力和防御力。 </p> </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 游戏角色的装备栏就像出门穿衣服：基础角色是早上起床的你，盔甲是保暖外套，武器是手里的雨伞，狂暴 Buff 是喝了三杯咖啡的亢奋状态。 别人（战斗结算）只关心「你现在打一下有多疼、挨一下有多痛」，而每个加成来源可以随时穿上或脱掉——这正是装饰者「同接口 + 可叠可拆」的含义。 </p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：装饰器与「状态效果管理器」边界</strong><br/> 装饰器适合封装「属性怎么算」，但 Buff 的持续时间、叠加层数上限、互斥规则、驱散优先级属于<strong>效果管理系统</strong>的职责。 不要让 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RageBuffDecorator</code> 自己去计时或修改角色身上的其他 Buff——那会把生命周期和控制流揉进属性计算里。 常见的清晰分工是：管理器决定「当前有哪些效果、按什么顺序装配」，装饰器只负责「这一层属性怎么叠加」。 </p> </aside>
      </section>
      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与避坑指南
        </h2> <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-48">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th> </tr> </thead> <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">装饰器不委托内层</td>
                <td class="px-4 py-2 border border-slate-200">内层逻辑被跳过，前面的装饰全部失效，退化成「替换」</td>
                <td class="px-4 py-2 border border-slate-200">在抽象装饰器里提供默认委托，子类调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">super/inner</code> 拿到结果再加工</td>
              </tr> <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">包装顺序写反</td>
                <td class="px-4 py-2 border border-slate-200">缓存命中时日志不记录、压缩层把缓存 key 也改了、鉴权在业务之后才执行</td>
                <td class="px-4 py-2 border border-slate-200">先在纸上画出「去程 / 回程」箭头，把顺序集中在装配点，用测试锁定行为</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">构造参数用具体类</td>
                <td class="px-4 py-2 border border-slate-200">装饰器只能包一种组件，无法嵌套自身，也无法包 mock</td>
                <td class="px-4 py-2 border border-slate-200">持有 Component 抽象接口，而不是 ConcreteComponent</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">装饰器悄悄加新方法</td>
                <td class="px-4 py-2 border border-slate-200">客户端拿到 Component 接口根本调用不到；一旦强转又破坏透明性与可替换性</td>
                <td class="px-4 py-2 border border-slate-200">只重写接口中已有的方法；需要新能力时扩展 Component 接口或单独提供查询接口</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">用装饰器做数据格式转换</td>
                <td class="px-4 py-2 border border-slate-200">接口签名变了，上层仍需知道内部类型；职责与适配器混淆</td>
                <td class="px-4 py-2 border border-slate-200">形状转换交给 Adapter；装饰器只做「同接口下的增强」</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">状态放在错误层级</td>
                <td class="px-4 py-2 border border-slate-200">每次调用新建包装器，缓存 / 重试计数永远清零；或共享状态导致串数据</td>
                <td class="px-4 py-2 border border-slate-200">有状态装饰器包装一次长期持有；多请求场景按 key 隔离状态</td> </tr> <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">为固定少量组合套装饰者</td>
                <td class="px-4 py-2 border border-slate-200">层层嵌套、调用链过长，可读性反而低于直接写清楚的两个方法</td>
                <td class="px-4 py-2 border border-slate-200">只有「可组合、可选、动态」时才上装饰者；固定组合直接写清楚</td> </tr> </tbody> </table> </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：最常见的线上事故——日志 / 缓存 / 重试的顺序</strong><br/> 某团队给接口加了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">withCache(withLogging(withRetry(api)))</code>，结果缓存命中时完全没有日志， 线上排查时误以为「请求根本没发」。把日志移到最外层 <code class="bg-amber-100 px-1 rounded text-xs font-mono">withLogging(withCache(...))</code> 后问题立刻清晰。 另一个坑是把重试包在日志外层，导致每次重试都打一条「请求开始」却只有一条「请求结束」。 记住：<strong>包装顺序就是执行顺序与观测语义</strong>，不是随便套的。 </p> </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> Vue 里混用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mixin</code> 和 HOC 时，如果多个 mixin 都定义了同名生命周期或方法，合并顺序很难预测， 这正是装饰链「顺序敏感 + 隐式叠加」的翻版。现代前端更推荐把能力写成显式 composable 并以函数调用顺序组合， 或在装配点把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">withA(withB(target))</code> 的名称与顺序写清楚，避免隐式覆盖。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试装饰链时可以用一个「调试装饰器」临时插在链的最外层，打印每一层的输入输出与耗时， 或者给每个装饰器实现一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">describe()</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">DebugString()</code> 方法递归输出嵌套结构。 Go 里可以写一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Recover</code> 中间件放在最外层防 panic 打挂整个服务，这本身就是「不影响业务行为的装饰器」。</p> </aside>
      </section>
      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2> <div class="mb-4"> <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>定位</strong>：装饰者模式在<strong>不改变接口</strong>的前提下，用组合的方式在运行时动态给对象叠加职责，是对「子类组合爆炸」的替代。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三铁律</strong>：装饰器实现同一 Component 接口；持有内层组件（抽象类型）；调用内层并委托，在前后加工。缺一条就不再是装饰者。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两个方向</strong>：去程做前置处理（日志开始、查缓存、鉴权），回程做后置处理（压缩、写缓存、打印耗时、累加价格）；包装顺序决定执行顺序与语义。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>各端落点</strong>：前端 HOC / 高阶函数 / axios 拦截器 / Node 流；Go <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code> 中间件与 io 流包装；Godot+C# 角色 Buff / 装备 / 伤害管线；生活里的衣服 / 奶茶 / 快递包装。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>别混用</strong>：装饰者加行为（接口不变），适配器换接口，代理控访问，外观并入口。看到「接口变了吗」就能快速区分。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工程纪律</strong>：集中在装配点组装链；有状态装饰器长期持有；每个装饰器独立可测；用测试锁住顺序意图；别为了简单组合过度包装。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed"> 下一节是 <Link :route="'Proxy'" text="代理模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />： 它和装饰者长得非常像——同样实现同一接口、同样持有目标对象——但目的从「叠加职责」变成了「控制访问」： 权限拦截、懒加载、远程代理、缓存代理。读完装饰者再看代理，你会发现它们的区别主要在<strong>意图</strong>而不在结构。 </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 把这篇记成前端的三句话：<strong>「HOC 就是组件装饰器，withRetry 就是函数装饰器，axios 拦截器就是请求装饰器」</strong>。 判断是否该用：接口要不要变？不变、只是想可选地在调用前后加行为、而且这些行为能自由组合——那就套一层。 </p> </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Go 里的装饰者就是「<strong>吃进同类型、吐出同类型</strong>」的包装函数：<code class="bg-teal-100 px-1 rounded text-xs font-mono">func(http.Handler) http.Handler</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">gzip.NewWriter(io.Writer)</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">bufio.NewReader(io.Reader)</code>。 理解了这层，中间件链、流管道和各种 <code class="bg-teal-100 px-1 rounded text-xs font-mono">WithXxx</code> 包装就跟看普通函数嵌套一样简单。 </p> </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把装饰器当成「能力的乐高积木」：每块只做一件事、可独立测试、可任意替换； 把「怎么拼」集中在一个组装函数里。当你需要给同一段核心逻辑做不同配置（开发环境要日志、生产环境要缓存 + 限流）时， 只需换不同的组装链，核心逻辑和装饰器本身都不用改——这就是开闭原则最直观的样子。</p> </aside>
      </section> </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8"> <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Adapter'" text="← 上一节：适配器模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Proxy'" text="下一节：代理模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav> </footer> </div> </template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: "sec-1", name: "概念与解决的问题" },
  { id: "sec-2", name: "结构与角色" },
  { id: "sec-3", name: "详细适用场景与模式区别" },
  { id: "sec-4", name: "动画一：咖啡逐层包裹" },
  { id: "sec-5", name: "动画二：调用链穿透" },
  { id: "sec-6", name: "实现：经典咖啡装饰器" },
  { id: "sec-7", name: "前端实战：HOF / 文本管线" },
  { id: "sec-8", name: "后端·Go：Handler 中间件" },
  { id: "sec-9", name: "游戏：装备与 Buff 叠加" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

/* ==================== 动画一：咖啡逐层包裹 ==================== */
type LayerType = 'cream' | 'sugar' | 'milk'

interface LayerMeta {
  type: LayerType
  name: string
  price: number
  icon: string
  decoratorClass: string
  ringClass: string
  chipClass: string
  btnClass: string
}

interface CoffeeLayer extends LayerMeta {
  id: number
}

const MAX_LAYERS = 5

const layerMetas: LayerMeta[] = [
  {
    type: 'cream',
    name: '奶油',
    price: 2,
    icon: '🧈',
    decoratorClass: 'CreamDecorator',
    ringClass: 'border-amber-300 bg-amber-100/25',
    chipClass: 'bg-amber-100 text-amber-800 border-amber-200',
    btnClass: 'bg-amber-50 text-amber-800 border-amber-200 hover:bg-amber-100',
  },
  {
    type: 'sugar',
    name: '糖',
    price: 1,
    icon: '🍬',
    decoratorClass: 'SugarDecorator',
    ringClass: 'border-pink-300 bg-pink-100/25',
    chipClass: 'bg-pink-100 text-pink-800 border-pink-200',
    btnClass: 'bg-pink-50 text-pink-800 border-pink-200 hover:bg-pink-100',
  },
  {
    type: 'milk',
    name: '牛奶',
    price: 3,
    icon: '🥛',
    decoratorClass: 'MilkDecorator',
    ringClass: 'border-sky-300 bg-sky-100/25',
    chipClass: 'bg-sky-100 text-sky-800 border-sky-200',
    btnClass: 'bg-sky-50 text-sky-800 border-sky-200 hover:bg-sky-100',
  },
]

const layers = ref<CoffeeLayer[]>([])
let layerSeq = 0

const totalPrice = computed(() => 5 + layers.value.reduce((sum, l) => sum + l.price, 0))

const description = computed(() => {
  const parts = ['基础咖啡']
  for (const l of layers.value) parts.push(l.name)
  return parts.join(' + ')
})

const wrapExpression = computed(() => {
  let expr = 'new SimpleCoffee()'
  for (const l of layers.value) {
    expr = 'new ' + l.decoratorClass + '(' + expr + ')'
  }
  return expr
})

function addLayer(type: LayerType) {
  if (layers.value.length >= MAX_LAYERS) return
  const meta = layerMetas.find((m) => m.type === type)
  if (!meta) return
  layerSeq += 1
  layers.value.push({ ...meta, id: layerSeq })
}

function removeLayer() {
  if (layers.value.length === 0) return
  layers.value.pop()
}

function resetLayers() {
  layers.value = []
}

/* ==================== 动画二：调用链穿透 ==================== */
interface CallNode {
  name: string
  icon: string
  desc: string
}

interface CallStep {
  node: number
  dir: 'down' | 'up'
  title: string
  detail: string
  code: string
}

const callNodes: CallNode[] = [
  { name: 'Client', icon: '🧑‍💻', desc: 'process(input)' },
  { name: '日志装饰器', icon: '📝', desc: 'log + timer' },
  { name: '缓存装饰器', icon: '⚡', desc: 'Map cache' },
  { name: '压缩装饰器', icon: '🗜️', desc: 'compact' },
  { name: '核心组件', icon: '⚙️', desc: 'trim + upper' },
]

const callSteps: CallStep[] = [
  {
    node: 1,
    dir: 'down',
    title: '日志装饰器 · 进入',
    detail: '记录开始时间并打印输入，随后把请求原样委托给内层。',
    code: 'const started = Date.now(); console.log("[LOG] ->", input); return super.process(input)',
  },
  {
    node: 2,
    dir: 'down',
    title: '缓存装饰器 · 进入',
    detail: '用输入生成缓存 key，查 Map 未命中，继续委托压缩层。',
    code: 'const hit = this.cache.get(input); if (hit !== undefined) return hit; const out = super.process(input)',
  },
  {
    node: 3,
    dir: 'down',
    title: '压缩装饰器 · 进入',
    detail: '去程不做处理，先拜托内层核心组件算出结果，准备回程再加工。',
    code: 'const out = super.process(input) // 返回后执行 out.replace(/\\s+/g, " ")',
  },
  {
    node: 4,
    dir: 'down',
    title: '核心组件 · 执行',
    detail: '真正干活的只有这一层：去除首尾空白并转大写。',
    code: 'return input.trim().toUpperCase() // "  hello   decorator  " -> "HELLO   DECORATOR"',
  },
  {
    node: 3,
    dir: 'up',
    title: '压缩装饰器 · 返回',
    detail: '拿到内核结果后，把连续空白压成一个空格再返回。',
    code: 'out.replace(/\\s+/g, " ") // "HELLO   DECORATOR" -> "HELLO DECORATOR"',
  },
  {
    node: 2,
    dir: 'up',
    title: '缓存装饰器 · 返回',
    detail: '把加工后的最终结果写入 Map，下次相同输入直接命中。',
    code: 'this.cache.set(input, out); return out',
  },
  {
    node: 1,
    dir: 'up',
    title: '日志装饰器 · 返回',
    detail: '打印输出与耗时，把结果交给客户端。',
    code: 'console.log("[LOG] <-", out, Date.now() - started + "ms"); return out',
  },
  {
    node: 0,
    dir: 'up',
    title: '客户端 · 收到结果',
    detail: '调用方只看到一个普通的 process(text) 调用，完全不知道中间穿过了三层装饰器。',
    code: 'const result = pipeline.process("  hello   decorator  ")',
  },
]

const callStep = ref(-1)
const callRunning = ref(false)
let callTimers: ReturnType<typeof setTimeout>[] = []

const callStepInfo = computed(() => (callStep.value >= 0 ? callSteps[callStep.value] : null))
const callActiveNode = computed(() => (callStepInfo.value ? callStepInfo.value.node : -1))
const callDirection = computed(() => (callStepInfo.value ? callStepInfo.value.dir : ''))

const callDirectionText = computed(() => {
  if (callStep.value < 0) return '待机：等待发起请求'
  return callDirection.value === 'down' ? '去程 ▼ 逐层进入装饰器' : '回程 ▲ 逐层加工并返回'
})

const callDotPos = computed(() => {
  if (callActiveNode.value < 0) return 10
  return 10 + (callActiveNode.value / 4) * 80
})

function clearCallTimers() {
  callTimers.forEach((t) => clearTimeout(t))
  callTimers = []
}

function resetCall() {
  clearCallTimers()
  callRunning.value = false
  callStep.value = -1
}

function runCall() {
  if (callRunning.value) return
  resetCall()
  callRunning.value = true
  callStep.value = 0
  for (let i = 1; i < callSteps.length; i++) {
    callTimers.push(setTimeout(() => {
      callStep.value = i
      if (i === callSteps.length - 1) {
        callRunning.value = false
      }
    }, i * 750))
  }
}

onUnmounted(() => {
  clearCallTimers()
})

/* ==================== 代码常量 ==================== */
const inheritanceExplosionDiagram = `继承方案：3 种配料 -> 2^3 = 8 个子类（再加一种翻倍）
                        Coffee
      ┌──────────────────┼──────────────────┐
     /                  /                   \\
  Coffee+Cream      Coffee+Sugar        Coffee+Milk      ... 还有 4 个两两/三种组合
  (若配料可重复叠加，子类数量直接失控)

装饰者方案：每种配料只需 1 个装饰器，运行时任意组合
  Coffee coffee = new SimpleCoffee();
  coffee = new CreamDecorator(coffee);   // 奶油
  coffee = new SugarDecorator(coffee);   // 糖
  coffee = new MilkDecorator(coffee);    // 牛奶
  // 想换组合只是换一行；加第 4 种配料 = 新增 1 个类，不改已有代码`

const structureDiagram = `             ┌───────────────────────────┐
             │      <<interface>>        │
             │        Component          │
             │  + operation(): string    │
             └─────────────┬─────────────┘
                 implements│
        ┌──────────────────┼───────────────────────┐
        │                  │                       │
┌───────┴────────┐  ┌──────┴──────────────┐  ┌─────┴──────────────┐
│ConcreteComponent│  │  Decorator (abstract)│  │ ConcreteDecoratorB │
│ + operation()  │  │ - inner: Component   │  │ + operation()      │
│  核心业务       │  │ + operation() 委托    │  │ + addedBehavior()  │
└────────────────┘  └──────┬──────────────┘  └────────────────────┘
                           │ extends
                    ┌──────┴──────────────┐
                    │ ConcreteDecoratorA  │
                    │ + operation()       │  // 先调 inner.operation()，再加工
                    │ + addedBehavior()   │
                    └─────────────────────┘

透明性：ConcreteDecoratorA 里面还可以再持有 Decorator / ConcreteComponent，
客户端拿到的始终是 Component 类型。`

const callFlowDiagram = `客户端持有引用：Logging( Cache( Compress( Core ) ) )

去程 ▼（前置处理）                     回程 ▲（后置处理）
Client                                  Client
  │  process(input)                       ▲  返回加工后的结果
  ▼                                       │
Logging  记录开始时间、打印输入 ───────▶  Logging  打印输出、耗时
  │                                       ▲
  ▼                                       │
Cache    查 key，未命中则继续 ─────────▶  Cache    写入缓存
  │                                       ▲
  ▼                                       │
Compress 先委托内层，准备回程压缩 ─────▶  Compress 压缩内层返回的结果
  │                                       ▲
  ▼                                       │
Core     trim().toUpperCase() ─────────▶  Core     返回核心结果`

const coffeeDecoratorCode = `// ===== Component：组件接口 =====
interface Coffee {
  cost(): number;
  description(): string;
}

// ===== ConcreteComponent：核心组件 =====
class SimpleCoffee implements Coffee {
  cost(): number {
    return 5;
  }
  description(): string {
    return "简单咖啡";
  }
}

// ===== Decorator：抽象装饰器，持有同接口组件并默认委托 =====
abstract class CoffeeDecorator implements Coffee {
  constructor(protected inner: Coffee) {}

  cost(): number {
    return this.inner.cost();
  }
  description(): string {
    return this.inner.description();
  }
}

// ===== ConcreteDecorator：具体装饰器 =====
class MilkDecorator extends CoffeeDecorator {
  cost(): number {
    return super.cost() + 3;
  }
  description(): string {
    return super.description() + " + 牛奶";
  }
}

class SugarDecorator extends CoffeeDecorator {
  cost(): number {
    return super.cost() + 1;
  }
  description(): string {
    return super.description() + " + 糖";
  }
}

class CreamDecorator extends CoffeeDecorator {
  cost(): number {
    return super.cost() + 2;
  }
  description(): string {
    return super.description() + " + 奶油";
  }
}

// ===== 客户端：按需随意叠加，接口始终是 Coffee =====
let coffee: Coffee = new SimpleCoffee();
console.log(coffee.description(), "= ¥" + coffee.cost());

coffee = new MilkDecorator(coffee);
console.log(coffee.description(), "= ¥" + coffee.cost());

coffee = new SugarDecorator(coffee);
coffee = new CreamDecorator(coffee);
console.log(coffee.description(), "= ¥" + coffee.cost());`

const coffeeOutput = `简单咖啡 = ¥5
简单咖啡 + 牛奶 = ¥8
简单咖啡 + 牛奶 + 糖 + 奶油 = ¥11`

const hofApiDecoratorCode = `// 统一的异步函数类型：接收参数、返回 Promise
type AsyncFn<TArgs extends unknown[], TResult> = (...args: TArgs) => Promise<TResult>;

// ===== 装饰器 1：日志（在调用前后打印）=====
function withLogging<TArgs extends unknown[], TResult>(
  fn: AsyncFn<TArgs, TResult>,
  label: string
): AsyncFn<TArgs, TResult> {
  return async (...args: TArgs): Promise<TResult> => {
    const started = Date.now();
    console.log("[LOG] -> " + label, args);
    try {
      const result = await fn(...args);
      console.log("[LOG] <- " + label + " (" + (Date.now() - started) + "ms)");
      return result;
    } catch (err) {
      console.log("[LOG] !! " + label + " 失败:", err);
      throw err;
    }
  };
}

// ===== 装饰器 2：重试（失败自动重试 maxAttempts 次）=====
function withRetry<TArgs extends unknown[], TResult>(
  fn: AsyncFn<TArgs, TResult>,
  maxAttempts = 3
): AsyncFn<TArgs, TResult> {
  return async (...args: TArgs): Promise<TResult> => {
    let lastError: unknown;
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
      try {
        return await fn(...args);
      } catch (err) {
        lastError = err;
        console.log("[RETRY] 第 " + attempt + " 次失败，准备重试");
      }
    }
    throw lastError;
  };
}

// ===== 装饰器 3：缓存（命中则直接返回）=====
function withCache<TArgs extends unknown[], TResult>(
  fn: AsyncFn<TArgs, TResult>,
  keyOf: (...args: TArgs) => string
): AsyncFn<TArgs, TResult> {
  const cache = new Map<string, TResult>();
  return async (...args: TArgs): Promise<TResult> => {
    const key = keyOf(...args);
    const hit = cache.get(key);
    if (hit !== undefined) {
      console.log("[CACHE] 命中 " + key);
      return hit;
    }
    const result = await fn(...args);
    cache.set(key, result);
    return result;
  };
}

// ===== 核心组件：第一次调用会模拟网络抖动失败 =====
let calls = 0;
async function fetchPrice(sku: string): Promise<number> {
  calls += 1;
  if (calls === 1) {
    throw new Error("网络抖动");
  }
  return sku === "SWORD" ? 120 : 30;
}

// ===== 组合：Logging( Cache( Retry( fetchPrice ) ) ) =====
const robustFetchPrice = withLogging(
  withCache(withRetry(fetchPrice, 3), (sku) => "price:" + sku),
  "fetchPrice"
);

async function main() {
  console.log("结果:", await robustFetchPrice("SWORD")); // 重试后成功
  console.log("结果:", await robustFetchPrice("SWORD")); // 命中缓存
}

main();`

const hofApiOutput = `[LOG] -> fetchPrice [ 'SWORD' ]
[RETRY] 第 1 次失败，准备重试
[LOG] <- fetchPrice (1ms)
结果: 120
[LOG] -> fetchPrice [ 'SWORD' ]
[CACHE] 命中 price:SWORD
[LOG] <- fetchPrice (0ms)
结果: 120`

const textPipelineDecoratorCode = `// ===== Component：文本处理器接口 =====
interface TextProcessor {
  process(input: string): string;
}

// ===== ConcreteComponent：核心组件，只做 trim + upper =====
class BaseTextProcessor implements TextProcessor {
  process(input: string): string {
    return input.trim().toUpperCase();
  }
}

// ===== Decorator：抽象装饰器，默认委托内层 =====
abstract class TextDecorator implements TextProcessor {
  constructor(protected inner: TextProcessor) {}

  process(input: string): string {
    return this.inner.process(input);
  }
}

// ===== ConcreteDecorator 1：日志（去程前置 + 回程后置）=====
class LoggingDecorator extends TextDecorator {
  process(input: string): string {
    const started = Date.now();
    console.log("[LOG] -> process(" + JSON.stringify(input) + ")");
    const out = super.process(input);
    console.log("[LOG] <- " + JSON.stringify(out) + " in " + (Date.now() - started) + "ms");
    return out;
  }
}

// ===== ConcreteDecorator 2：缓存（有状态，命中就不再往下走）=====
class CacheDecorator extends TextDecorator {
  private cache = new Map<string, string>();

  process(input: string): string {
    const hit = this.cache.get(input);
    if (hit !== undefined) {
      console.log("[CACHE] 命中: " + JSON.stringify(input));
      return hit;
    }
    const out = super.process(input);
    this.cache.set(input, out);
    return out;
  }
}

// ===== ConcreteDecorator 3：压缩（回程把连续空白压成一个）=====
class CompressDecorator extends TextDecorator {
  process(input: string): string {
    const out = super.process(input);
    return out.replace(/\\s+/g, " ");
  }
}

// ===== 装配顺序：Logging( Cache( Compress( Core ) ) ) =====
let processor: TextProcessor = new BaseTextProcessor();
processor = new CompressDecorator(processor);
processor = new CacheDecorator(processor);
processor = new LoggingDecorator(processor);

console.log("结果 1:", processor.process("  hello   decorator  "));
console.log("结果 2:", processor.process("  hello   decorator  "));`

const textPipelineOutput = `[LOG] -> process("  hello   decorator  ")
[LOG] <- "HELLO DECORATOR" in 0ms
结果 1: HELLO DECORATOR
[LOG] -> process("  hello   decorator  ")
[CACHE] 命中: "  hello   decorator  "
[LOG] <- "HELLO DECORATOR" in 1ms
结果 2: HELLO DECORATOR`

const goMiddlewareDecoratorCode = `package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"time"
)

// ===== 核心组件：只负责写响应 =====
type helloHandler struct{}

func (h helloHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	name := strings.TrimPrefix(r.URL.Path, "/")
	fmt.Fprintf(w, "hello %s", name)
}

// ===== 装饰器 1：日志（去程打印开始，回程打印耗时）=====
func withLogging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		fmt.Println("[LOG] ->", r.Method, r.URL.Path)
		next.ServeHTTP(w, r)
		fmt.Println("[LOG] <-", r.Method, r.URL.Path, time.Since(start))
	})
}

// ===== 装饰器 2：鉴权（拒绝时不调用 next，但外层日志仍会收尾）=====
func withAuth(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.Header.Get("X-Token") != "secret" {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return
		}
		next.ServeHTTP(w, r)
	})
}

// ===== 装饰器 3：响应头 =====
func withHeader(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("X-Powered-By", "decorator-demo")
		next.ServeHTTP(w, r)
	})
}

func main() {
	// 最外层先执行：Logging -> Auth -> Header -> helloHandler
	handler := withLogging(withAuth(withHeader(helloHandler{})))

	fmt.Println("--- 带 token 的请求 ---")
	req := httptest.NewRequest(http.MethodGet, "/world", nil)
	req.Header.Set("X-Token", "secret")
	rec := httptest.NewRecorder()
	handler.ServeHTTP(rec, req)
	fmt.Println("status:", rec.Code, "body:", rec.Body.String())

	fmt.Println("--- 无 token 的请求 ---")
	req2 := httptest.NewRequest(http.MethodGet, "/world", nil)
	rec2 := httptest.NewRecorder()
	handler.ServeHTTP(rec2, req2)
	fmt.Println("status:", rec2.Code, "body:", strings.TrimSpace(rec2.Body.String()))
}`

const goMiddlewareOutput = `--- 带 token 的请求 ---
[LOG] -> GET /world
[LOG] <- GET /world 24µs
status: 200 body: hello world
--- 无 token 的请求 ---
[LOG] -> GET /world
[LOG] <- GET /world 5µs
status: 401 body: unauthorized`

const godotBuffDecoratorCode = `using Godot;
using System;

// ===== Component：角色统一接口 =====
public interface ICharacter
{
    string Name { get; }
    int Attack();
    int Defense();
    string Describe();
}

// ===== ConcreteComponent：基础角色 =====
public class BaseHero : ICharacter
{
    public string Name => "骑士";
    public int Attack() => 20;
    public int Defense() => 10;
    public string Describe() => "基础角色";
}

// ===== Decorator：抽象装饰器，持有同接口角色并默认委托 =====
public abstract class CharacterDecorator : ICharacter
{
    protected readonly ICharacter Inner;
    protected CharacterDecorator(ICharacter inner) => Inner = inner;

    public virtual string Name => Inner.Name;
    public virtual int Attack() => Inner.Attack();
    public virtual int Defense() => Inner.Defense();
    public virtual string Describe() => Inner.Describe();
}

// ===== ConcreteDecorator：武器（加法攻击）=====
public class WeaponDecorator : CharacterDecorator
{
    private readonly string _weapon;
    private readonly int _bonus;

    public WeaponDecorator(ICharacter inner, string weapon, int bonus) : base(inner)
    {
        _weapon = weapon;
        _bonus = bonus;
    }

    public override int Attack() => Inner.Attack() + _bonus;
    public override string Describe() => Inner.Describe() + " + " + _weapon;
}

// ===== ConcreteDecorator：护甲（加法防御）=====
public class ArmorDecorator : CharacterDecorator
{
    private readonly int _bonus;
    public ArmorDecorator(ICharacter inner, int bonus) : base(inner) => _bonus = bonus;

    public override int Defense() => Inner.Defense() + _bonus;
    public override string Describe() => Inner.Describe() + " + 护甲";
}

// ===== ConcreteDecorator：狂暴 Buff（乘法攻击）=====
public class RageBuffDecorator : CharacterDecorator
{
    private readonly double _multiplier;
    public RageBuffDecorator(ICharacter inner, double multiplier = 1.5) : base(inner)
    {
        _multiplier = multiplier;
    }

    public override int Attack() => (int)(Inner.Attack() * _multiplier);
    public override string Describe() => Inner.Describe() + " + 狂暴";
}

public static class DecoratorDemo
{
    public static void Run()
    {
        // 基础角色 -> 铁剑 -> 护甲 -> 狂暴
        ICharacter hero = new BaseHero();
        hero = new WeaponDecorator(hero, "铁剑", 15);
        hero = new ArmorDecorator(hero, 8);
        hero = new RageBuffDecorator(hero, 1.5);

        GD.Print(hero.Describe());          // 基础角色 + 铁剑 + 护甲 + 狂暴
        GD.Print("攻击: " + hero.Attack());  // (20 + 15) * 1.5 = 52
        GD.Print("防御: " + hero.Defense()); // 10 + 8 = 18

        // 顺序对比：先乘后加与先加后乘结果不同
        ICharacter a = new WeaponDecorator(new RageBuffDecorator(new BaseHero()), "铁剑", 15);
        ICharacter b = new RageBuffDecorator(new WeaponDecorator(new BaseHero(), "铁剑", 15));
        GD.Print("先乘后加: " + a.Attack()); // 20 * 1.5 + 15 = 45
        GD.Print("先加后乘: " + b.Attack()); // (20 + 15) * 1.5 = 52
    }
}`

const summaryCard = `装饰者模式 Decorator 一页纸
──────────────────────────────────────────────
目的：不改变接口，在运行时动态给对象叠加职责（比继承灵活）
角色：Component ◀── ConcreteComponent
                 ◀── Decorator（持有 inner: Component）◀── ConcreteDecorator
铁律：同接口 + 持有内层（抽象类型）+ 委托并在前后加工
方向：去程做前置处理，回程做后置处理；顺序 = 语义
──────────────────────────────────────────────
何时用：可选功能任意组合 / 运行时开关、横切关注点剥离、
        动态可拆的附加职责（Buff、中间件、拦截器）
何时别用：接口形状要变（→适配器）、访问控制（→代理）、
          合并子系统入口（→外观）、组合固定且很少
──────────────────────────────────────────────
前端：HOC / withLogging(withCache(withRetry(fn)))、axios 拦截器
Go：func(http.Handler) http.Handler；gzip.NewWriter / bufio.NewReader
游戏：WeaponDecorator / ArmorDecorator / RageBuffDecorator
纪律：集中装配、长期持有有状态装饰器、独立单测、用测试锁顺序`

</script>

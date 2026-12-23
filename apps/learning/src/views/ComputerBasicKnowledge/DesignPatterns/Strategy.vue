<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">策略模式 Strategy</h1>
          <p class="text-sm text-slate-500 mt-1">把可替换的算法封装成策略，Context 只持有策略槽并委托执行——消灭 if/else，运行时自由切换</p>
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
          <strong>策略模式（Strategy Pattern）</strong>定义一系列算法，把每一个算法封装到拥有相同接口的独立类/对象中，
          使它们可以<strong>互相替换</strong>；上下文（Context）不自己实现算法，只持有一个策略引用，
          把计算委托给当前策略完成。客户端可以在运行时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setStrategy()</code> 换一种算法，
          调用方代码不需要任何条件分支。
        </p>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4">
          <p class="text-sm font-semibold text-slate-700 mb-2">它解决的真实问题</p>
          <p class="text-sm text-slate-600 leading-relaxed mb-2">
            电商结算经常要算优惠：原价、8 折、满 100 减 30、满 300 减 80，后面还会加「满 500 减 150」「新人券」「会员日」……
            如果写成 if/else，每加一种优惠都要改同一个函数；条件一多分支互相缠绕，想复用某一段算法也无从下手。
          </p>
          <div class="mb-2">
            <Code language="ts" :code="problemCode" title="❌ 条件分支不断膨胀：每加一种优惠都要改 checkout" />
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            策略模式把每种优惠算法拆成独立策略：<strong>原价策略、8 折策略、满减策略</strong>各自实现
            <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">calculate(price)</code>；
            Context 只认 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DiscountStrategy</code> 接口，通过
            <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setStrategy()</code> 在运行时切换。
            新增优惠只需新增一个策略类并注册，结算流程与 Context 一行都不用改。
          </p>
        </div>

        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧭 从 if/else 到策略槽" :hiddenToolbar="true" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🧩 封装算法族</p>
            <p class="text-xs text-cyan-700 leading-relaxed">每种算法一个独立单元，实现同一接口，职责单一、可单独测试与复用。</p>
          </div>
          <div class="bg-fuchsia-50 border border-fuchsia-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-fuchsia-800 mb-1">🔁 运行时替换</p>
            <p class="text-xs text-fuchsia-700 leading-relaxed">Context 持有一个策略槽，调用 <code class="bg-fuchsia-100 px-1 rounded text-xs font-mono">setStrategy()</code> 即可换算法，调用方无感。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🚫 消灭条件分支</p>
            <p class="text-xs text-emerald-700 leading-relaxed">把 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">if (type === ...)</code> 变成「选哪个策略」，调用处只剩委托。</p>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            表单校验规则表（<code class="bg-purple-100 px-1 rounded text-xs font-mono">required</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">email</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">minLen</code> 各是一个校验函数，按字段配置取用）、
            支付方式选择（支付宝 / 微信 / 余额各封装一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">pay()</code>）、
            动画库的缓动函数（<code class="bg-purple-100 px-1 rounded text-xs font-mono">linear</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">easeInOut</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">bounce</code> 都是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(t) =&gt; number</code>）、
            列表排序（<code class="bg-purple-100 px-1 rounded text-xs font-mono">sort</code> 接收比较函数 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(a, b) =&gt; number</code> 本身就是策略模式的影子）。
            React 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onClick={handler}</code>、Vue 的插槽/事件回调，也常被用于「把算法作为参数传入」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有类继承，但策略到处都是：<code class="bg-teal-100 px-1 rounded text-xs font-mono">sort.Slice(xs, func(i, j int) bool)</code> 传比较策略；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 接口可替换不同处理器；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql/driver.Driver</code> 可切换 MySQL / PostgreSQL；
            函数式选项 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func WithTimeout(d time.Duration) Option</code> 每个 Option 就是一种「如何配置服务」的策略；
            支付网关、短信渠道、重试退避算法通常都是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">interface</code> + 注册表 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]Gateway</code>。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            打开地图导航去机场，同一个起点终点可以选<strong>「时间最短」「距离最短」「避开收费」「风景优先」</strong>——
            目的地（Context）不变，只是切换了一套路况计算策略，路线结果随之不同；以后地图新增「骑行优先」策略，你的「出发」按钮也不用改。
            又像出门旅行选「穷游 / 舒适游 / 豪华游」三套预算算法：行程不变，算法换了，花费就换了。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>策略模式的核心不是「有个接口」，而是<strong>把「变化的那一步」抽出来作为可替换单元</strong>。
            前端写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">{ discount: (p) =&gt; p * 0.8, normal: (p) =&gt; p }</code> 这样的函数 Map，
            同样算策略模式——用函数代替类，在 JS/TS 里往往更轻。
          </p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：Context 只负责「用」，策略只负责「算」
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          策略模式只有三个角色：<strong>策略接口</strong>（算法契约）、<strong>具体策略</strong>（每种算法实现）、
          <strong>上下文 Context</strong>（持有策略并委托）。客户端可以自己选策略，也可以让工厂/注册表按名字返回策略。
          职责边界很清晰：策略<strong>不知道</strong> Context 的存在，Context <strong>不关心</strong> 算法怎么实现。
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
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Strategy 策略接口</td>
                <td class="px-4 py-2 border border-slate-200">定义所有策略的统一方法签名与语义</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">type Validator = (v: string) =&gt; string | null</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">type Gateway interface { Pay(...) }</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">ConcreteStrategy 具体策略</td>
                <td class="px-4 py-2 border border-slate-200">实现一种具体算法；不同策略可替换、可组合</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">normal</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">discount80</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">full100</code> 函数</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Alipay{}</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">WechatPay{}</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">Context 上下文</td>
                <td class="px-4 py-2 border border-slate-200">持有策略引用（策略槽），提供 <code class="bg-slate-100 px-1 rounded text-xs font-mono">setStrategy</code> 与委托方法；自身不写算法分支</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PriceContext</code> / 校验器组合</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CheckoutService{ gateway }</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">Client 客户端 / 注册表</td>
                <td class="px-4 py-2 border border-slate-200">决定当前使用哪个策略并注入 Context；策略多了以后用工厂/Map 按 key 查找</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">strategies[type]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">gateways["alipay"]</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🏗️ 策略模式结构图" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">一次策略调用的完整流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>定义契约</strong>：先确定算法输入输出，例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">calculate(price: number): number</code>；接口要窄，别把 Context 的状态塞进来。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>实现策略</strong>：每种算法一个类/函数，彼此独立；策略内不写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (type === ...)</code>，否则等于没拆。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>注入 Context</strong>：构造时传入默认策略，或运行时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setStrategy()</code> 替换；Context 只保留一个策略字段。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>委托执行</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.checkout(price)</code> 内部就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">return this.strategy.calculate(price)</code>，不再有任何分支。</span></li>
          <li class="flex gap-3"><span class="flex-shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600"><strong>选择策略</strong>：由客户端按配置/请求参数选择；策略数量多时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map&lt;string, Strategy&gt;</code> 注册表，并用工厂兜底未知 key。</span></li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">谁来选策略？三种常见组织方式</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">客户端直接注入</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new PriceContext(new Discount80Strategy())</code></td>
                <td class="px-4 py-2 border border-slate-200">调用方本来就明确知道要用哪种算法；策略很少</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">Context 内部 setter</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ctx.setStrategy(s)</code>，适合运行期切换（如切换难度）</td>
                <td class="px-4 py-2 border border-slate-200">同一个 Context 生命周期内算法会变；无需重建对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">注册表 / 工厂按 key 查找</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">registry.get(type)</code>，找不到抛错或回退默认策略</td>
                <td class="px-4 py-2 border border-slate-200">策略由配置 / 请求参数 / 数据库字段决定；策略数量持续增长</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：选策略的分支不能消失，只能被「挪走」</strong><br/>
            if/else 并不会凭空消失：如果规则简单（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">price &gt;= 100 ? price - 30 : price</code>），一个三元表达式就够了，别硬套策略类。
            策略模式适合「算法之间差异大、会持续新增、需要被独立测试/替换」的场景；把整个选择逻辑塞进 Context 或注册表，调用方才能真正无分支。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>策略接口尽量<strong>只接收完成计算所需的最小数据</strong>，不要把 Context、Event、数据库连接整个传进去；
            如果某个策略需要额外参数（如 8 折的折扣率、满减的门槛），把参数放在策略自己的构造函数里，
            统一接口保持 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">calculate(price)</code>——这样 Context 调用所有策略的方式完全一致。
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
          判断要不要用策略，先看两件事：<strong>「算法是否有多种可替换实现？未来会不会继续加？」</strong> 以及
          <strong>「换算法时，调用方是否应该保持不变？」</strong>。如果两者都是「是」，就把变化的那一步抽成策略；
          如果只是两三行简单判断，保持原样更清晰。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>表单校验</strong>：每个规则一个校验函数（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">required</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">email</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">minLen</code>），字段配置规则名数组，遍历调用；新增规则不改校验器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>价格 / 优惠计算</strong>：结算页按活动类型选折扣策略；「原价 / 8 折 / 满减 / 会员价」互不干扰，也方便写单元测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>支付方式</strong>：收银台选中支付宝 / 微信 / 余额后，把对应支付策略注入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PayContext</code>；每个渠道的 SDK 调用、参数拼装各自封装。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>排序与缓动</strong>：表格点击表头可切换「按价格 / 按销量 / 按上新时间」排序，每列一个比较函数；动画库的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">easing</code> 也是同一套思路。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>上传 / 渲染适配</strong>：小文件直传、大文件分片、断点续传分别一个上传策略；Canvas / SVG / DOM 三种渲染管线也可以按能力切换。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>函数式选项</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NewServer(WithAddr(":9000"), WithTimeout(10), WithDebug())</code>，每个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Option</code> 是一种配置策略，新增参数不影响已有调用方。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>支付 / 短信 / 存储网关</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentGateway</code> 接口 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map[string]PaymentGateway</code>；测试时注入 Mock 网关，生产按配置切换。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>限流 / 重试 / 退避算法</strong>：固定窗口、滑动窗口、令牌桶是不同的限流策略；指数退避、抖动退避是不同的重试策略——框架通常把它们抽象成接口/函数。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>序列化 / 压缩</strong>：JSON / Protobuf / MsgPack，gzip / zstd，都通过统一的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Marshal/Unmarshal</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Compress/Decompress</code> 接口切换。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>路由匹配与鉴权</strong>：不同场景用不同认证策略（JWT / Session / API Key），网关中间件持有策略槽，按请求头选择。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>伤害公式</strong>：普通伤害按「攻击 - 防御」，暴击按倍率、真实伤害无视防御、元素伤害按抗性；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageCalculator.SetStrategy()</code> 在攻击命中时按武器/技能切换。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>技能 / 武器行为</strong>：近战、远程、AOE 是不同的命中判定与结算策略；新增武器类型只加一个策略类，战斗循环不变。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>难度与数值曲线</strong>：简单 / 普通 / 困难各自给出敌人血量与伤害倍率；同一套关卡生成与战斗代码按难度策略缩放。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>敌人 AI 与移动</strong>：追击 / 巡逻 / 逃跑可以做成状态模式，但「同一状态下如何选路」——直线、寻路、绕障——用策略更合适；掉落表、暴击判定也常按策略切换。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程与生活</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>导航路线</strong>：最快 / 最短 / 避开收费 / 风景优先，目的地不变，换的是路况计算策略。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>快递配送</strong>：标准件走陆运、加急件走空运、生鲜走冷链，下单接口不变，按运费策略选择路线与计价。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>学习与复习</strong>：艾宾浩斯间隔复习、题海刷题、费曼输出——目标相同，学习策略可替换；备考后期换「只刷错题」。</span></li>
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
                  ① 同一任务有 3 种以上可替换算法，且未来会继续新增（优惠、支付、校验、AI、压缩）；<br/>
                  ② 调用方不该知道具体算法细节，只想按名字/配置/运行期状态选一个；<br/>
                  ③ 算法逻辑复杂，需要各自独立测试、调试和复用；<br/>
                  ④ 需要运行时动态切换算法（难度切换、渠道切换、缓存降级）；<br/>
                  ⑤ 不同算法之间有公共骨架，但变化点可以抽成一个方法时（此时可结合模板方法）。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">❌ 何时别用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 只有两三个分支、逻辑几行就能写完 → if/else 或三元表达式更直接；<br/>
                  ② 算法之间共享大量状态、需要频繁往返访问 Context 内部字段 → 接口会变重，考虑模板方法或把算法放回 Context；<br/>
                  ③ 选择策略本身仍是一大坨业务规则 → 只是把 if/else 从计算处挪到选择处，没有真正简化；<br/>
                  ④ 每个策略只有一行、且不需要独立测试 → 用 Map 存函数即可，不必为每个策略建 class。
                </td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">⚠️ 常见误用</td>
                <td class="px-4 py-2 border border-slate-200">
                  ① 策略内部又写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if (type === 'vip')</code>，等于换个地方继续分支；<br/>
                  ② Context 在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">checkout()</code> 里仍保留 if/else 选策略，没有把选择职责交给客户端或注册表；<br/>
                  ③ 策略接口定义成万能方法 <code class="bg-slate-100 px-1 rounded text-xs font-mono">execute(ctx: Context)</code>，策略直接改 Context 状态 → 变成状态模式/中介者；<br/>
                  ④ 注册表 <code class="bg-slate-100 px-1 rounded text-xs font-mono">map.get()</code> 不判空，未知 key 直接空指针；<br/>
                  ⑤ 新建策略后忘记注册，配置里写了 key 却运行时报 unknown strategy；<br/>
                  ⑥ 给每个策略都 new 新对象，其实策略无状态可复用单例。
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 与状态 / 命令 / 模板方法 / 工厂的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心意图</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键区别</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">策略 Strategy</td>
                <td class="px-4 py-2 border border-slate-200">封装可互换算法，让 Context 委托执行</td>
                <td class="px-4 py-2 border border-slate-200">算法之间<strong>平级可替换</strong>，由外部或注册表选择；策略通常无状态</td>
                <td class="px-4 py-2 border border-slate-200">折扣计算、支付渠道、校验规则、伤害公式</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">状态 State</td>
                <td class="px-4 py-2 border border-slate-200">对象在内部状态改变时改变自身行为</td>
                <td class="px-4 py-2 border border-slate-200">状态之间会<strong>自己切换</strong>（状态对象知道下一状态），且往往需要生命周期/上下文数据</td>
                <td class="px-4 py-2 border border-slate-200">订单状态机、敌人 AI 状态、播放器播放/暂停</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">命令 Command</td>
                <td class="px-4 py-2 border border-slate-200">把请求封装成对象，支持参数化、排队、撤销</td>
                <td class="px-4 py-2 border border-slate-200">强调<strong>「做什么」的请求</strong>与撤销/重做；策略强调<strong>「怎么算」的算法</strong></td>
                <td class="px-4 py-2 border border-slate-200">编辑器撤销栈、宏录制、任务队列</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">模板方法 Template Method</td>
                <td class="px-4 py-2 border border-slate-200">父类定义算法骨架，子类重写某些步骤</td>
                <td class="px-4 py-2 border border-slate-200">基于<strong>继承</strong>、编译期绑定；策略基于<strong>组合</strong>、运行期可换</td>
                <td class="px-4 py-2 border border-slate-200">构建流程、生命周期钩子、游戏循环</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">工厂 Factory</td>
                <td class="px-4 py-2 border border-slate-200">根据参数创建并返回对象</td>
                <td class="px-4 py-2 border border-slate-200">工厂负责<strong>创建</strong>，策略负责<strong>计算</strong>；常配合使用（工厂返回策略）</td>
                <td class="px-4 py-2 border border-slate-200">按渠道创建支付策略、按类型创建解析器</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最容易混的是<strong>策略 vs 状态</strong>：两者结构几乎一模一样（Context 持有抽象接口 + 多个实现），但意图不同——
          状态模式里「当前状态决定下一个状态」，切换通常发生在内部；策略模式里「谁来选策略」与算法无关，
          算法之间没有跳转关系，同一个 Context 可以在任意时刻被外部切到任意策略。如果代码里策略之间互相知道、会自动流转，那其实是状态模式。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别为了消灭一个三元表达式建十个类</strong><br/>
            策略模式有成本：一个策略一个文件/类、接口定义、注册表、按名字查找失败的处理。
            如果业务只是「满 100 减 30 还是满 200 减 70」这种同构算法，用一个带参数的
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">FullReduction(threshold, reduce)</code> 策略就够，不必为每个门槛复制一个类；
            反过来，如果每个分支的公式、依赖、行为差异很大，那才是策略的用武之地。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>策略注册表一定要有<strong>显式失败</strong>与<strong>兜底</strong>策略：
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">const s = registry.get(type)</code> 后立刻判断，未知类型抛带 key 的错误或回退到原价策略并打告警日志。
            同时把注册表封装在模块内部，只暴露 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">register</code> 与 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">resolve</code>，
            避免各业务文件随意 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">registry.set</code> 互相覆盖。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 TypeScript 里可以让注册表的 key 受联合类型约束：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">type DiscountType = 'normal' | 'discount80' | 'full100'</code>，
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">Map&lt;DiscountType, DiscountFn&gt;</code>，这样写错 key 在编译期就能发现，比字符串裸奔安全得多。
          </p>
        </aside>
      </section>

      <!-- 4. 动画演示一：运行时切换策略 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：Context 策略槽与运行时切换
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上半部分是策略管道：<strong>输入金额 → Context 策略槽 → 当前策略 → 输出</strong>。
          先选一个输入金额（¥80 / ¥200 / ¥350），再点击下方任意策略卡片把它装进 Context 的槽位，然后点「▶ 播放」或「⏭ 下一步」。
          观察两件事：① 切换策略时 Context 自身代码不变，只是槽位里的策略变了；② 同一笔输入经过不同策略，输出与节省金额完全不同。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full font-mono">输入：¥{{ stPrice }}</span>
          <span class="bg-fuchsia-50 text-fuchsia-700 px-2.5 py-1 rounded-full font-mono">Context.strategy = {{ stActive.id }}</span>
          <span class="bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full">{{ stActive.icon }} {{ stActive.name }}</span>
          <span
            :class="stPlaying ? 'bg-emerald-50 text-emerald-700' : stStep >= stMaxStep ? 'bg-cyan-50 text-cyan-700' : stStep > 0 ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500'"
            class="px-2.5 py-1 rounded-full font-mono"
          >{{ stPhaseLabel }}</span>
        </div>

        <p class="text-xs text-slate-500 mb-3">当前步骤：{{ stStepText }}</p>

        <div class="flex flex-wrap items-center gap-2 mb-3">
          <span class="text-xs text-slate-500">输入金额：</span>
          <button
            v-for="p in stPrices"
            :key="'price-' + p"
            @click="setStPrice(p)"
            :class="stPrice === p ? 'bg-cyan-600 text-white' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
            class="px-3 py-1.5 rounded-lg text-xs font-mono font-medium active:scale-95 transition-all duration-150"
          >¥{{ p }}</button>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button
            @click="playSt"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >▶ 播放</button>
          <button
            @click="nextSt"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >⏭ 下一步</button>
          <button
            @click="resetSt"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <div class="overflow-x-auto">
            <div class="min-w-[640px]">
              <!-- 移动光点 -->
              <div class="relative h-9 mb-1">
                <div class="absolute left-[12%] right-[12%] top-1/2 h-0.5 bg-slate-200 -translate-y-1/2"></div>
                <div
                  class="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-4 h-4 rounded-full bg-cyan-500 ring-2 ring-white shadow transition-all duration-500 ease-in-out"
                  :style="{ left: stTokenLeft, opacity: stStep === 0 ? 0 : 1 }"
                ></div>
              </div>

              <div class="grid grid-cols-4 gap-3">
                <!-- 输入 -->
                <div
                  :class="[
                    'rounded-xl border-2 p-3 transition-all duration-500 min-h-[124px]',
                    stStep === 1 ? 'border-cyan-500 bg-cyan-50 shadow-lg shadow-cyan-200 scale-105' : stStep > 1 ? 'border-emerald-300 bg-white' : 'border-slate-200 bg-white'
                  ]"
                >
                  <p class="text-[10px] font-mono text-slate-500 mb-1">STEP 1 · 输入</p>
                  <p class="text-xl font-bold text-slate-800">¥{{ stPrice }}</p>
                  <p class="text-[10px] font-mono text-slate-500 mt-1">context.checkout({{ stPrice }})</p>
                  <p v-if="stStep > 1" class="text-[10px] text-emerald-600 mt-1">已传入 Context ✓</p>
                  <p v-else-if="stStep === 1" class="text-[10px] text-cyan-600 mt-1">进入 Context…</p>
                  <p v-else class="text-[10px] text-slate-400 mt-1">等待输入</p>
                </div>

                <!-- Context -->
                <div
                  :class="[
                    'rounded-xl border-2 p-3 transition-all duration-500 min-h-[124px]',
                    stStep === 2 ? 'border-fuchsia-500 bg-fuchsia-50 shadow-lg shadow-fuchsia-200 scale-105' : stStep > 2 ? 'border-emerald-300 bg-white' : 'border-slate-200 bg-white'
                  ]"
                >
                  <p class="text-[10px] font-mono text-slate-500 mb-1">STEP 2 · Context</p>
                  <p class="text-xs font-bold text-slate-800 mb-1">🎛️ 策略槽</p>
                  <div
                    :class="stStep >= 2 ? 'border-fuchsia-400 bg-white text-fuchsia-700' : 'border-slate-300 bg-slate-50 text-slate-500'"
                    class="rounded-lg border border-dashed px-2 py-1 text-[10px] font-mono transition-all duration-500 truncate"
                  >strategy = {{ stActive.name }}</div>
                  <p class="text-[10px] font-mono text-slate-500 mt-1">→ strategy.calculate()</p>
                </div>

                <!-- 当前策略 -->
                <div
                  :class="[
                    'rounded-xl border-2 p-3 transition-all duration-500 min-h-[124px]',
                    stStep === 3 ? 'border-cyan-500 bg-cyan-50 shadow-lg shadow-cyan-200 scale-105' : stStep > 3 ? 'border-emerald-300 bg-white' : 'border-slate-200 bg-white'
                  ]"
                >
                  <p class="text-[10px] font-mono text-slate-500 mb-1">STEP 3 · 当前策略</p>
                  <p class="text-xs font-bold text-slate-800 mb-1">{{ stActive.icon }} {{ stActive.name }}</p>
                  <p class="text-[10px] font-mono text-cyan-700 break-all">{{ stActive.desc }}</p>
                  <p v-if="stStep >= 3" class="text-[10px] font-mono text-slate-600 mt-1 break-all">{{ stActiveCalc.formula }}</p>
                  <p v-else class="text-[10px] text-slate-400 mt-1">等待委托…</p>
                </div>

                <!-- 输出 -->
                <div
                  :class="[
                    'rounded-xl border-2 p-3 transition-all duration-500 min-h-[124px] text-center',
                    stStep >= 4 ? 'border-emerald-500 bg-emerald-50 shadow-lg shadow-emerald-200 scale-105' : 'border-dashed border-slate-300 bg-slate-50'
                  ]"
                >
                  <p class="text-[10px] font-mono text-slate-500 mb-1">STEP 4 · 输出</p>
                  <template v-if="stStep >= 4">
                    <p class="text-xl font-bold text-emerald-700">¥{{ stActiveCalc.result }}</p>
                    <p class="text-[10px] text-emerald-600">节省 ¥{{ stActiveCalc.saved }}</p>
                  </template>
                  <template v-else>
                    <p class="text-xl font-bold text-slate-300">¥ ?</p>
                    <p class="text-[10px] text-slate-400">等待策略计算</p>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>

        <p class="text-xs font-semibold text-slate-600 mb-2">点击策略卡片，把它装入 Context 的策略槽：</p>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-3 mb-4">
          <button
            v-for="s in stStrategies"
            :key="s.id"
            @click="selectStStrategy(s.id)"
            :class="stActiveId === s.id
              ? 'border-cyan-500 bg-cyan-50 ring-2 ring-cyan-200 shadow-md'
              : 'border-slate-200 bg-white hover:border-cyan-300 hover:bg-cyan-50/40'"
            class="text-left rounded-xl border-2 p-3 active:scale-95 transition-all duration-150"
          >
            <div class="flex items-center justify-between gap-2 mb-1">
              <span class="text-xs font-semibold text-slate-800">{{ s.icon }} {{ s.name }}</span>
              <span
                v-if="stActiveId === s.id"
                class="text-[10px] bg-cyan-500 text-white px-1.5 py-0.5 rounded-full whitespace-nowrap"
              >槽位中</span>
            </div>
            <p class="text-[10px] font-mono text-slate-500 break-all">{{ s.desc }}</p>
            <p class="text-[10px] text-slate-400 mt-1">{{ s.savedTag }}</p>
          </button>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[130px]">
          <p class="text-slate-400 mb-2">// 策略管道日志（Context 只负责委托）</p>
          <p v-if="stStep === 0" class="text-slate-500">等待运行：context.checkout({{ stPrice }})，当前策略「{{ stActive.name }}」...</p>
          <p
            v-for="(line, i) in stLogLines"
            :key="'stlog-' + i"
            class="leading-6 transition-all duration-500"
            :class="line.cls"
          >{{ line.text }}</p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：切换策略后，输入卡片、Context 卡片的结构与代码没有任何变化，只是「槽位」里的策略名变了；
          输入相同金额 ¥200 时，原价输出 200、8 折输出 160、满 100 减 30 输出 170——同一个 <code class="bg-slate-100 text-slate-700 px-1 rounded text-xs font-mono">checkout(200)</code> 调用，
          结果由策略决定。这就是「委托」和「运行期可替换」。
        </p>
      </section>

      <!-- 5. 动画演示二：if-else vs 注册表 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：if/else 链 vs 策略注册表
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          两个面板接收<strong>完全相同的输入</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ type, price: 200 }</code>：
          左侧用一串 if/else 从头顺序比较；右侧用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 注册表按 key 直接查。
          点击「▶ 播放 / ⏭ 下一步」看两边轨迹；再点击「＋ 新增策略」加入「满 500 减 150」并自动选中它——
          左侧链变长、要判断更多次，右侧只多一条注册表项、查询仍是一次。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-cyan-50 text-cyan-700 px-2.5 py-1 rounded-full font-mono">输入：{ type: '{{ st2Target }}', price: {{ st2Price }} }</span>
          <span class="bg-amber-50 text-amber-700 px-2.5 py-1 rounded-full font-mono">左侧判断：{{ st2LeftChecks }} 次</span>
          <span class="bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-full font-mono">右侧查表：{{ st2RightLookups }} 次</span>
          <span class="bg-fuchsia-50 text-fuchsia-700 px-2.5 py-1 rounded-full">策略数：{{ st2Branches.length }}{{ st2Added ? '（已新增 1）' : '' }}</span>
          <span
            :class="st2Playing ? 'bg-emerald-50 text-emerald-700' : st2Done ? 'bg-cyan-50 text-cyan-700' : st2Step > 0 ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500'"
            class="px-2.5 py-1 rounded-full font-mono"
          >{{ st2PhaseLabel }}</span>
        </div>

        <p class="text-xs text-slate-500 mb-3">当前步骤：{{ st2StepText }}</p>

        <div class="flex flex-wrap items-center gap-2 mb-3">
          <span class="text-xs text-slate-500">目标策略：</span>
          <button
            v-for="b in st2Branches"
            :key="'pick-' + b.id"
            @click="selectSt2Target(b.id)"
            :class="st2Target === b.id ? 'bg-fuchsia-500 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
            class="px-3 py-1.5 rounded-lg text-xs font-mono font-medium active:scale-95 transition-all duration-150"
          >{{ b.name }}</button>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button
            @click="playSt2"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150"
          >▶ 播放</button>
          <button
            @click="nextSt2"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >⏭ 下一步</button>
          <button
            @click="resetSt2"
            class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150"
          >↺ 重置</button>
          <button
            @click="addSt2Strategy"
            :disabled="st2Added"
            :class="st2Added ? 'bg-slate-100 text-slate-400 cursor-not-allowed' : 'bg-fuchsia-500 text-white'"
            class="px-4 py-2 rounded-lg text-sm font-medium active:scale-95 transition-all duration-150"
          >＋ 新增策略：满 500 减 150</button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <!-- 左侧 if/else -->
          <div class="rounded-xl border-2 border-amber-200 bg-amber-50/40 p-4">
            <div class="flex items-center justify-between gap-2 mb-3">
              <p class="text-sm font-bold text-slate-800">❌ if/else 链（OrderService.ts）</p>
              <span class="text-[10px] font-mono bg-amber-200 text-amber-800 px-2 py-0.5 rounded-full whitespace-nowrap">顺序判断 {{ st2LeftChecks }} 次</span>
            </div>
            <p class="text-[10px] font-mono text-slate-500 mb-2">function calcPrice(type: string, price: number) {</p>
            <div class="space-y-2">
              <div
                v-for="(b, i) in st2Branches"
                :key="'branch-' + b.id"
                :class="[
                  'rounded-lg border px-3 py-2 font-mono text-[11px] transition-all duration-500',
                  b.id === st2Target && st2Step >= i + 1
                    ? 'border-emerald-400 bg-emerald-50 md:scale-[1.02]'
                    : st2Step === i + 1
                      ? 'border-amber-400 bg-amber-50 md:scale-[1.02]'
                      : st2Step > i + 1
                        ? 'border-rose-200 bg-rose-50/60 opacity-70'
                        : 'border-slate-200 bg-slate-50 opacity-50'
                ]"
              >
                <div class="flex items-center justify-between gap-2">
                  <span class="text-slate-800">if (type === '{{ b.id }}')</span>
                  <span v-if="b.id === st2Target && st2Step >= i + 1" class="text-emerald-600 whitespace-nowrap">✓ 命中</span>
                  <span v-else-if="st2Step === i + 1" class="text-amber-600 whitespace-nowrap">判断中…</span>
                  <span v-else-if="st2Step > i + 1" class="text-rose-500 whitespace-nowrap">✗ 不匹配</span>
                  <span v-else class="text-slate-400 whitespace-nowrap">未判断</span>
                </div>
                <div class="text-slate-500 mt-0.5 truncate">return {{ b.expr }}</div>
              </div>
            </div>
            <div class="mt-3 rounded-lg border border-amber-200 bg-white px-3 py-2 font-mono text-[11px]">
              <p v-if="st2Done" class="text-emerald-700">return {{ st2Result }} // 共判断 {{ st2Checks }} 次才命中</p>
              <p v-else-if="st2Computing" class="text-cyan-700">执行命中分支：calc({{ st2Price }}) …</p>
              <p v-else-if="st2Step > 0" class="text-amber-600">继续比较下一个 else if …</p>
              <p v-else class="text-slate-400">} // 等待运行</p>
            </div>
            <p class="text-[11px] text-amber-700 mt-3 leading-relaxed">
              每新增一种优惠，都要在链尾追加一个 else if（约 +2 行），并且排在越后面判断次数越多。
              {{ st2Added ? '当前已新增 1 个分支，文件变长。' : '试试点击「＋ 新增策略」。' }}
            </p>
          </div>

          <!-- 右侧注册表 -->
          <div class="rounded-xl border-2 border-emerald-200 bg-emerald-50/40 p-4">
            <div class="flex items-center justify-between gap-2 mb-3">
              <p class="text-sm font-bold text-slate-800">✅ 策略注册表（Context 不变）</p>
              <span class="text-[10px] font-mono bg-emerald-200 text-emerald-800 px-2 py-0.5 rounded-full whitespace-nowrap">查表 {{ st2RightLookups }} 次</span>
            </div>
            <div
              :class="st2Step === 1 ? 'border-fuchsia-400 bg-white ring-2 ring-fuchsia-100' : 'border-slate-200 bg-white'"
              class="rounded-lg border px-3 py-2 font-mono text-[11px] mb-2 transition-all duration-500"
            >
              <span class="text-slate-500">registry.get(</span><span class="text-fuchsia-600">'{{ st2Target }}'</span><span class="text-slate-500">)</span>
              <span v-if="st2Step >= 1" class="text-emerald-600"> → 直接命中 ✓</span>
              <span v-else class="text-slate-400"> …</span>
            </div>
            <div class="space-y-2">
              <div
                v-for="b in st2Branches"
                :key="'reg-' + b.id"
                :class="b.id === st2Target && st2Step >= 1 ? 'border-emerald-400 bg-white shadow-md' : 'border-slate-200 bg-white/70 opacity-60'"
                class="rounded-lg border px-3 py-2 font-mono text-[11px] flex items-center justify-between gap-2 transition-all duration-500"
              >
                <span class="truncate">
                  <span class="text-fuchsia-600">'{{ b.id }}'</span> → {{ b.name }}
                  <span v-if="b.id === 'full500' && st2Added" class="text-[10px] bg-fuchsia-100 text-fuchsia-700 px-1.5 rounded-full ml-1">NEW</span>
                </span>
                <span v-if="b.id === st2Target && st2Step >= 1" class="text-emerald-600 whitespace-nowrap">✓</span>
                <span v-else class="text-slate-400 whitespace-nowrap">…</span>
              </div>
            </div>
            <div class="mt-3 rounded-lg border border-emerald-200 bg-white px-3 py-2 font-mono text-[11px]">
              <p v-if="st2Done" class="text-emerald-700">final = strategy.calc({{ st2Price }}) = {{ st2Result }} // 只查表 1 次</p>
              <p v-else-if="st2Computing" class="text-cyan-700">strategy.calc({{ st2Price }}) …</p>
              <p v-else-if="st2Step > 0" class="text-slate-500">已命中，可立即计算（无需等待左侧比较）</p>
              <p v-else class="text-slate-400">// 等待 lookup</p>
            </div>
            <p class="text-[11px] text-emerald-700 mt-3 leading-relaxed">
              新增策略只需 <code class="bg-emerald-100 px-1 rounded font-mono">registerDiscount('full500', ...)</code>，
              注册表多一行，Context / checkout 代码 0 改动，查询始终 O(1)。
            </p>
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[120px]">
          <p class="text-slate-400 mb-2">// 同一输入的两条执行轨迹</p>
          <p class="text-amber-300">[if/else] 输入 type='{{ st2Target }}'，price={{ st2Price }}</p>
          <p v-if="st2LeftChecks > 0" class="text-slate-300 leading-6">[if/else] 顺序比较 {{ st2LeftChecks }} 次 → {{ st2LeftChecks === st2Checks ? '命中 ' + st2Target : '比较中…' }}</p>
          <p class="text-emerald-300 leading-6">[registry] get('{{ st2Target }}') → {{ st2Step >= 1 ? '1 次命中' : '等待' }}（O(1)，与策略数量无关）</p>
          <p v-if="st2Done" class="text-cyan-300 leading-6">[result] 两边结果一致：¥{{ st2Result }}（{{ st2TargetBranch.name }}）</p>
          <p v-if="st2Added && st2Done" class="text-fuchsia-300 leading-6">[对比] 新增策略后：左侧判断 {{ st2Checks }} 次且链 +2 行；右侧查表 1 次、Context 0 改动</p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：策略注册表的好处不只是「查得快」，而是<strong>把扩展点从「修改现有函数」变成了「增加一条注册」</strong>。
          注意：真实业务里策略数量通常不多，if/else 的判断次数差异不是关键；真正的收益是开闭原则、可测试性与 Context 的稳定。
        </p>
      </section>

      <!-- 6. 实现一：TS 折扣策略 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码一：用接口 + Context 写折扣策略（TypeScript）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先写最经典的 OOP 版本：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DiscountStrategy</code> 接口定义
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">calculate(price)</code>；
          原价、按比例打折、满减各是一个具体策略。参数（折扣率、门槛与减免额）放在构造器里，
          让所有策略对外都保持同一个方法签名——这是策略能互换的关键。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="strategyBasicCode" title="price-strategy.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="strategyBasicOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>参数化策略</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PercentOffStrategy(0.8)</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PercentOffStrategy(0.9)</code> 是同一个类，不用为每个折扣率复制代码。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Context 只认接口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PriceContext</code> 不 import 任何具体策略类也能工作——它只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DiscountStrategy</code>，符合依赖倒置。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回值带上下文</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">checkout()</code> 顺手算好 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">saved</code>，前端可直接显示「已省 ¥40」，无需再算一遍。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>小数处理</strong>：8 折用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.round(price * rate * 100) / 100</code> 避免浮点误差；真实金额建议用「分」为单位的整数运算。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            如果用函数式写法，上面这一堆可以缩成：
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">const strategies = { normal: (p) =&gt; p, discount80: (p) =&gt; p * 0.8 }</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">ctx.checkout(price)</code> 变成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">strategies[type](price)</code>。
            对象里每个函数就是一个策略，键就是策略名；需要携带参数时用工厂函数闭包 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(rate) =&gt; (p) =&gt; p * rate</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里没有 implements 关键字，只要类型有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Calculate(price int) int</code> 方法就自动满足接口；
            折扣策略这种无状态逻辑，通常直接用函数类型 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type DiscountFn func(int) int</code> 更省事——
            函数类型就是只有一个方法的接口。
          </p>
        </aside>
      </section>

      <!-- 7. 实现二：注册表与表单校验 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实现代码二：Map 策略注册表与表单校验策略（TypeScript）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          策略多了以后，客户端不想写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch</code> 去 new 具体策略，
          就用一个 <strong>Map 注册表</strong>：启动时把「名字 → 策略」登记进去，运行时按名字
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">get()</code> 查找。
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 而不是普通对象，还能避免 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">__proto__</code> 之类的原型键污染。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="registryCode" title="discount-registry.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="registryOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          同样的套路放到前端<strong>表单校验</strong>：每个校验规则是一个策略函数，字段配置一组规则名，校验器按顺序查表执行。
          新增「密码强度」规则只需注册一行，所有表单的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">validateField</code> 自动可用。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="validationCode" title="form-validation-strategies.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="validationOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>注册即扩展</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">registerDiscount</code> 做重复 key 检查，防止后注册的策略悄悄覆盖已有策略；生产环境可按环境注册不同策略（测试用 mock 渠道）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>未知 key 显式失败</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">checkout</code> 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (!strategy) throw ...</code>，错误信息带上原始 key，排查不用猜；也可以回退到默认策略并打日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>校验器短路</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">validateField</code> 遇到第一个错误立即返回，后面的规则不再执行；想一次返回全部错误改成收集数组即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类型收紧</strong>：把 key 从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string</code> 改成联合类型 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DiscountType</code>，注册和查询都受编译期检查；但对外接后端配置时保留 string 入口再校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>需要参数的规则</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">minLen</code> 实际项目里要带长度参数，可以用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">minLen(6)</code> 工厂返回一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Validator</code>，规则配置写成对象而不是字符串。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：注册时机与加载顺序</strong><br/>
            注册表是模块级单例时，必须保证「先注册、后使用」——esbuild / Vite 的 tree-shaking 可能把只被动态引用的模块裁掉，
            或因为循环依赖导致注册代码还没执行就调用了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">checkout</code>。
            做法：在统一入口（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">strategies/index.ts</code>）显式 import 各策略文件并在启动时注册；
            测试里每个用例用独立 registry 或提供 <code class="bg-amber-100 px-1 rounded text-xs font-mono">clear()</code>，避免用例之间互相污染。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>策略注册表也可以暴露给业务做「动态扩展」：
            比如插件系统里，插件加载时调用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">registerDiscount</code> 注入自己的策略。
            这时 key 冲突策略要提前定好（抛错 / 覆盖并告警 / 加插件前缀），否则两个插件注册同名 key 会出现难以排查的行为漂移。
          </p>
        </aside>
      </section>

      <!-- 8. 实现三：Go 函数式选项与支付网关 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实现代码三：Go 函数式选项 + 支付网关策略
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 里的策略有两种典型面貌：一种是<strong>函数式选项</strong>——每个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Option</code> 是一种「如何配置服务」的策略，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NewServer(opts ...Option)</code> 依次执行；另一种是<strong>接口 + 注册表</strong>——支付网关按名字查表，
          Context 持有当前网关，通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetGateway</code> 运行期切换，测试时注入 Mock。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goStrategyCode" title="main.go" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="goStrategyOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Option 的好处</strong>：新增配置项只需要加一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WithXxx</code> 函数，已有调用方与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NewServer</code> 签名都不变；零值语义由构造函数统一兜底，不用写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if timeout == 0</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>接口切换</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CheckoutService</code> 只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PaymentGateway</code> 接口，测试时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">gateway: gateways["mock"]</code>，生产换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">alipay</code>，业务代码零改动。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>注册表用 map</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">var gateways = map[string]PaymentGateway{...}</code>，新增渠道加一行；查找前先检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ok</code>，不要直接调用零值（nil 接口调用会 panic）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并发安全</strong>：如果 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetGateway</code> 会在请求处理期间被调用，需要加锁或做成配置只读；更常见的做法是每个请求从注册表取一次网关传进去，避免共享可变状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>别把错误吞掉</strong>：真实网关会返回错误，接口返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(string, error)</code>，Context 层根据 error 决定重试还是降级，不要在策略里 panic。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">WithAddr</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">WithTimeout</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">WithDebug</code> 这套写法在 Go 生态里随处可见：
            gRPC 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">grpc.DialOption</code>、OpenTelemetry 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">trace.TracerOption</code>、数据库驱动的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">driver.Connector</code>。
            它们本质都是策略模式：把「可替换的构建行为」作为参数传进构造函数，而不是用继承或全局配置。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>策略的实现尽量<strong>无状态、可复用</strong>：像 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Alipay{}</code> 这种空结构体可以直接放进包级变量，
            所有请求共享同一个实例，没有并发写字段的问题；如果策略确实需要每次请求的数据（如用户 ID、订单号），
            把这些数据作为方法参数传进去，而不是存在策略对象的字段里。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Go 1.18+ 的泛型还可以写更通用的策略容器：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">type Registry[K comparable, V any] map[K]V</code>，
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">func (r Registry[K, V]) GetOr(key K, fallback V) V</code>。
            不过对多数项目，一个普通 map + 显式的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ok</code> 判断就足够清晰，不必过度抽象。
          </p>
        </aside>
      </section>

      <!-- 9. Godot + C# 游戏实战 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          游戏实战：Godot + C# 的伤害公式与难度策略
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里的数值公式是策略模式的天然舞台：普通攻击、暴击、真实伤害、元素伤害……公式各不相同，
          但战斗结算流程都是「传入基础攻击、防御、暴击倍率 → 返回最终伤害」。
          把公式抽成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDamageStrategy</code>，
          战斗控制器只持有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageCalculator</code>，
          在攻击命中时按武器/技能切换策略；难度则用另一组策略统一缩放敌人数值。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotStrategyCode" title="DamageStrategy.cs / DifficultyStrategy.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotStrategyOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>公式与流程分离</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageCalculator.DealDamage</code> 负责调用策略与日志，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDamageStrategy</code> 只负责算式；改公式不用碰战斗流程，写单测只需测策略类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>运行时切换</strong>：角色装备不同武器时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">calculator.SetStrategy(new PiercingDamage())</code>，同一套攻击逻辑立刻变成穿透伤害。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>难度策略</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDifficultyStrategy</code> 把「敌人数值曲线」也抽成策略，同一关卡换难度只换策略；不要在每个敌人类里写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (difficulty == "hard")</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与状态模式分工</strong>：敌人「追击 / 攻击 / 逃跑」用状态模式（会自己流转）；「同一状态下如何计算伤害/选路」用策略（外部按武器/场景切换）。两者可以同时用，不冲突。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Godot 资源化</strong>：如果想让策划在 Inspector 里配策略，可以把策略做成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 子类，导出参数（门槛、倍率）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageCalculator.SetStrategy</code> 接收该 Resource 即可。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">interface</code> 对应 TS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">interface</code>，<code class="bg-purple-100 px-1 rounded text-xs font-mono">DamageCalculator.SetStrategy</code> 对应前端的
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">priceContext.setStrategy()</code>；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Mathf.Max(1, ...)</code> 保证最小伤害，类似前端计算金额时 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.max(0, price)</code> 防止负数。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要在策略里直接改角色状态</strong><br/>
            策略应该只负责「算」并返回结果，不要把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">player.Hp -= dmg</code>、播放受击动画、触发死亡事件写进策略类——
            否则策略从「可替换算法」变成了「带副作用的业务流程」，既难测试，也会在切换公式时意外触发两遍特效。
            副作用留给 <code class="bg-amber-100 px-1 rounded text-xs font-mono">BattleController</code> 或事件系统处理。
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
          策略模式本身很简单，踩坑多半出在「接口设计」和「注册表管理」上。按发生频率排列如下。
        </p>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>策略里还在 if/else</strong>：把原来一个大 if/else 拆成十个策略类，但每个类里又根据参数写分支，或者 Context 里仍有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (type === ...) this.strategy = ...</code>。结果只是分支搬了家。选择策略应交给客户端、工厂或注册表。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>策略接口太宽，依赖 Context 内部</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">calculate(ctx: Context)</code> 让策略直接读写 Context 的字段，策略之间开始隐式耦合；接口应只接收最小必要数据并返回结果。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>注册表查不到时直接崩</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">registry.get(type)!</code> 强断言，线上配置出现新值就 undefined 报错。应显式抛带 key 的错误，或回退默认策略并记录告警。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>新增策略忘了注册</strong>：代码里写了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">class Full500Strategy</code>，注册表里没加，测试时「看起来实现了」但运行时永远走不到。注册表和策略定义尽量放同一模块，或在启动时做完整性校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>有状态策略被复用</strong>：策略对象里存了「本次请求的折扣率」等可变字段，却被多个请求共享，导致并发串数据。策略应无状态，数据作为方法参数传入，或在构造/工厂时一次性确定。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把策略模式当万能解</strong>：两个分支、三行逻辑也建接口、建 Context、建注册表，代码量暴涨 10 倍。先判断「算法是否会持续增加、是否需要独立测试/切换」，否则老实用 if/else 或函数 Map。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>混淆策略与状态</strong>：让策略对象知道「下一个策略是谁」并自动跳转，这已经是状态模式；策略之间不应互相引用。</span></li>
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
                <td class="px-4 py-2 border border-slate-200">新增策略后运行时报 unknown strategy</td>
                <td class="px-4 py-2 border border-slate-200">忘记注册；key 拼写不一致；注册模块未执行</td>
                <td class="px-4 py-2 border border-slate-200">统一入口注册；联合类型约束 key；启动时自检注册表</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">切换策略不生效</td>
                <td class="px-4 py-2 border border-slate-200">Context 每次调用都 new 默认策略；或持有副本</td>
                <td class="px-4 py-2 border border-slate-200">确认 setStrategy / 注册表注入的是同一个 Context 实例</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">并发下计算结果串了</td>
                <td class="px-4 py-2 border border-slate-200">策略对象有可变字段，被多请求共享</td>
                <td class="px-4 py-2 border border-slate-200">策略改为无状态；参数走方法入参或不可变配置</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">策略类膨胀、大量重复代码</td>
                <td class="px-4 py-2 border border-slate-200">同构算法复制了多个类，只是参数不同</td>
                <td class="px-4 py-2 border border-slate-200">合并为参数化策略（如 FullReductionStrategy(threshold, reduce)）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">测试之间互相影响</td>
                <td class="px-4 py-2 border border-slate-200">全局注册表在测试里被改写且未清理</td>
                <td class="px-4 py-2 border border-slate-200">每个测试新建 registry，或提供 clear / 依赖注入</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：策略接口里别塞「准备」和「善后」</strong><br/>
            有些实现会在策略接口上加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">before()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">after()</code> 钩子，或者在计算里做 IO（查数据库、调接口）。
            这样策略就不再是纯算法，可测试性和可预测性都会下降。需要生命周期或外部依赖时，先在 Context 层准备好数据再传给策略；
            策略应尽量保持「纯函数」：同样输入得到同样输出。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给每个策略写单测时用同一组输入表驱动：
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">case: { id: 'full100', price: 80, expect: 80 }</code>，覆盖边界值（刚好满门槛、差 1 分、0 元、极大值）。
            类型安全 + 注册表自检 + 边界单测，三件套齐了，策略模式就很难出线上问题。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查「到底用了哪个策略」时，可以在 Context 里加一个可选的日志钩子：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">logger.debug('checkout using strategy', this.strategy.name, price)</code>；
            策略接口加一个只读 <code class="bg-blue-100 px-1 rounded text-xs font-mono">name</code>，
            既方便日志排查，也方便界面显示「当前优惠方式」。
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
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话定义</strong>：把一组可互换的算法封装成实现同一接口的策略，Context 持有策略槽并委托，运行时通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setStrategy</code> 或注册表切换。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个角色</strong>：Strategy（算法契约）、ConcreteStrategy（具体算法）、Context（持有并委托）；策略选择交给客户端或注册表/工厂。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>带来的好处</strong>：消除 Context 里的条件分支；每种算法独立可测；新增策略符合开闭原则；运行时切换零成本。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>实现的坑</strong>：接口只收最小数据、策略保持无状态、参数放构造函数；注册表要重复检查与未知 key 显式失败；同构算法用参数化策略别复制类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与其他模式</strong>：策略是「平级可替换、外部选」；状态是「内部自动流转」；命令是「封装请求支持撤销」；模板方法是「继承骨架」；工厂负责「创建」常与策略配合。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨端对应</strong>：前端校验规则 / 支付方式 / 排序比较器 / 缓动函数（或函数 Map）；Go 函数式选项 / 网关接口 + map / 限流退避；Godot C# 伤害公式 / 难度曲线 / 武器技能行为。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>使用边界</strong>：算法会持续增加、需要替换与独立测试时用它；两三个简单分支、或策略需要频繁读写 Context 状态时，直接 if/else 或模板方法更合适。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇 <Link :route="'Adapter'" text="适配器模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />
          解决的是另一类问题：接口不兼容时如何用一层转换让它们协作——和策略的「可替换」不同，适配器关注的是「转接头」。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            记住前端里三处现成的策略：<code class="bg-purple-100 px-1 rounded text-xs font-mono">Array.prototype.sort((a, b) =&gt; ...)</code> 传的是排序策略；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">easing(t)</code> 是动画缓动策略；
            表单字段上的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">rules: ['required', 'email']</code> 是校验策略列表。
            下次写业务代码遇到「一堆 if (type === ...) 各算各的」，先想想能不能把它们放进一个 Map —— 那往往就是策略模式最轻量的落地方式。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'PublishSubscribeAndObserverDifference'" text="← 上一节：发布订阅与观察者模式区别" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
        <Link :route="'Adapter'" text="下一节：适配器模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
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
  { id: "sec-4", name: "动画一：运行时切换策略" },
  { id: "sec-5", name: "动画二：if-else vs 注册表" },
  { id: "sec-6", name: "实现一：折扣策略" },
  { id: "sec-7", name: "实现二：注册表与校验" },
  { id: "sec-8", name: "实现三：Go 选项与网关" },
  { id: "sec-9", name: "Godot C# 游戏实战" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

// ---------------- 代码常量 ----------------
const problemCode = `// ❌ 每新增一种优惠，都要回来改这个函数
function calcPrice(type: string, price: number): number {
  if (type === 'normal') {
    return price
  } else if (type === 'discount80') {
    return Math.round(price * 0.8 * 100) / 100
  } else if (type === 'full100') {
    return price >= 100 ? price - 30 : price
  } else if (type === 'full300') {
    return price >= 300 ? price - 80 : price
  }
  throw new Error('unknown discount type: ' + type)
}

// 接下来还要加：full500 / newUser / vipDay / coupon...
// 分支越来越长，改动风险越来越大，单测只能整个函数一起测`

const conceptDiagram = `❌ 过程式：一个函数里堆满条件分支
   Checkout ──▶ if/else ──▶ [原价][8折][满100减30][满300减80][...]

✅ 策略模式：Context 只持有一个可替换的策略槽
   ┌───────────────┐         «interface»
   │ PriceContext  │──────▶  DiscountStrategy
   │ - strategy ───┼──┐      + calculate(price): number
   │ + setStrategy │  │              ▲
   │ + checkout    │  │      ┌───────┼──────────┐
   └───────────────┘  │  Normal  Discount80  FullReduction
                      │  Strategy  Strategy    Strategy
                      └─ 运行时指向当前策略，调用 strategy.calculate(price)

   切换：context.setStrategy(new FullReductionStrategy(100, 30))
   流程：context.checkout(200) → 170（Context 自身没有任何 if）`

const structureDiagram = `                «interface»
              DiscountStrategy
        ┌──────────────────────────────┐
        │ + name: string               │
        │ + calculate(price): number   │
        └──────────────▲───────────────┘
              ┌────────┼────────────┐
              │        │            │
      NormalStrategy  Discount80Strategy  FullReductionStrategy
        (price)       (price * 0.8)      (price >= 100 ? price-30 : price)

              ┌────────────────────────────┐
              │        PriceContext        │
              │ - strategy: DiscountStrategy
              │ + setStrategy(s)           │
              │ + checkout(price)          │──▶ strategy.calculate(price)
              └────────────────────────────┘
   Context 只依赖接口；具体策略由客户端 / 注册表注入`

const strategyBasicCode = `interface DiscountStrategy {
  readonly name: string
  calculate(price: number): number
}

class NormalStrategy implements DiscountStrategy {
  readonly name = '原价'
  calculate(price: number): number {
    return price
  }
}

class PercentOffStrategy implements DiscountStrategy {
  readonly name: string
  constructor(private readonly rate: number) {
    this.name = Math.round(rate * 10) + ' 折'
  }
  calculate(price: number): number {
    return Math.round(price * this.rate * 100) / 100
  }
}

class FullReductionStrategy implements DiscountStrategy {
  readonly name: string
  constructor(
    private readonly threshold: number,
    private readonly reduce: number,
  ) {
    this.name = '满 ' + threshold + ' 减 ' + reduce
  }
  calculate(price: number): number {
    return price >= this.threshold ? price - this.reduce : price
  }
}

class PriceContext {
  private strategy: DiscountStrategy

  constructor(strategy: DiscountStrategy) {
    this.strategy = strategy
  }

  setStrategy(strategy: DiscountStrategy): void {
    this.strategy = strategy
  }

  checkout(price: number): { strategy: string; original: number; final: number; saved: number } {
    const final = this.strategy.calculate(price)
    return {
      strategy: this.strategy.name,
      original: price,
      final,
      saved: price - final,
    }
  }
}

const ctx = new PriceContext(new NormalStrategy())
console.log(ctx.checkout(200))
ctx.setStrategy(new PercentOffStrategy(0.8))
console.log(ctx.checkout(200))
ctx.setStrategy(new FullReductionStrategy(100, 30))
console.log(ctx.checkout(80))
console.log(ctx.checkout(200))`

const strategyBasicOutput = `{ strategy: '原价', original: 200, final: 200, saved: 0 }
{ strategy: '8 折', original: 200, final: 160, saved: 40 }
{ strategy: '满 100 减 30', original: 80, final: 80, saved: 0 }
{ strategy: '满 100 减 30', original: 200, final: 170, saved: 30 }`

const registryCode = `// 用 Map 注册策略：新增策略不用改 Context，也不用改 if/else
type DiscountFn = (price: number) => number

interface DiscountEntry {
  name: string
  calc: DiscountFn
}

const discountRegistry = new Map<string, DiscountEntry>([
  ['normal', { name: '原价', calc: (p) => p }],
  ['discount80', { name: '8 折', calc: (p) => Math.round(p * 0.8 * 100) / 100 }],
  ['full100', { name: '满 100 减 30', calc: (p) => (p >= 100 ? p - 30 : p) }],
  ['full300', { name: '满 300 减 80', calc: (p) => (p >= 300 ? p - 80 : p) }],
])

function registerDiscount(id: string, name: string, calc: DiscountFn): void {
  if (discountRegistry.has(id)) {
    throw new Error('duplicate discount strategy: ' + id)
  }
  discountRegistry.set(id, { name, calc })
}

// Context / checkout：只查表 + 委托，永远不写分支
function checkout(type: string, price: number): number {
  const strategy = discountRegistry.get(type)
  if (!strategy) {
    throw new Error('unknown discount type: ' + type)
  }
  return strategy.calc(price)
}

// 新增「满 500 减 150」：只加这一行注册，checkout 完全不动
registerDiscount('full500', '满 500 减 150', (p) => (p >= 500 ? p - 150 : p))

console.log(checkout('normal', 200))      // 200
console.log(checkout('discount80', 200))  // 160
console.log(checkout('full100', 200))     // 170
console.log(checkout('full500', 600))     // 450
console.log([...discountRegistry.keys()]) // normal / discount80 / full100 / full300 / full500`

const registryOutput = `200
160
170
450
[ 'normal', 'discount80', 'full100', 'full300', 'full500' ]`

const validationCode = `// 表单校验：每种规则一个策略函数，按名字注册到 Map
type Validator = (value: string) => string | null

const validators = new Map<string, Validator>()

validators.set('required', (v) => (v.trim() === '' ? '不能为空' : null))
validators.set('email', (v) =>
  /^[^@]+@[^@]+\\.[^@]+$/.test(v) ? null : '邮箱格式不正确',
)
validators.set('minLen', (v) => (v.length >= 6 ? null : '至少 6 位'))

// 校验器：按配置的规则顺序查找策略并执行，遇错短路
function validateField(value: string, rules: string[]): string | null {
  for (const rule of rules) {
    const validator = validators.get(rule)
    if (!validator) throw new Error('unknown validation rule: ' + rule)
    const err = validator(value)
    if (err) return err
  }
  return null
}

console.log(validateField('', ['required', 'minLen']))        // 不能为空
console.log(validateField('abc', ['required', 'minLen']))     // 至少 6 位
console.log(validateField('a@b', ['required', 'email']))      // 邮箱格式不正确
console.log(validateField('a@b.com', ['required', 'email']))  // null`

const validationOutput = `不能为空
至少 6 位
邮箱格式不正确
null`

const goStrategyCode = `package main

import "fmt"

// ---------- 1) 函数式选项：每个 Option 是一种「如何配置」的策略 ----------
type Server struct {
	Addr    string
	Timeout int
	Debug   bool
}

type Option func(*Server)

func WithAddr(addr string) Option {
	return func(s *Server) { s.Addr = addr }
}

func WithTimeout(sec int) Option {
	return func(s *Server) { s.Timeout = sec }
}

func WithDebug() Option {
	return func(s *Server) { s.Debug = true }
}

func NewServer(opts ...Option) *Server {
	s := &Server{Addr: ":8080", Timeout: 5}
	for _, opt := range opts {
		opt(s)
	}
	return s
}

// ---------- 2) 支付网关：接口 + 注册表 + 运行期切换 ----------
type PaymentGateway interface {
	Name() string
	Pay(orderID string, amount int) (string, error)
}

type Alipay struct{}

func (Alipay) Name() string { return "alipay" }
func (Alipay) Pay(orderID string, amount int) (string, error) {
	return fmt.Sprintf("alipay:%s:%d", orderID, amount), nil
}

type WechatPay struct{}

func (WechatPay) Name() string { return "wechat" }
func (WechatPay) Pay(orderID string, amount int) (string, error) {
	return fmt.Sprintf("wechat:%s:%d", orderID, amount), nil
}

type MockPay struct{}

func (MockPay) Name() string { return "mock" }
func (MockPay) Pay(orderID string, amount int) (string, error) {
	return "mock-ok", nil
}

var gateways = map[string]PaymentGateway{
	"alipay": Alipay{},
	"wechat": WechatPay{},
	"mock":   MockPay{},
}

type CheckoutService struct {
	gateway PaymentGateway
}

func (s *CheckoutService) SetGateway(g PaymentGateway) {
	s.gateway = g
}

func (s *CheckoutService) Pay(orderID string, amount int) (string, error) {
	if s.gateway == nil {
		return "", fmt.Errorf("gateway not configured")
	}
	return s.gateway.Pay(orderID, amount)
}

func main() {
	s := NewServer(WithAddr(":9000"), WithTimeout(10), WithDebug())
	fmt.Printf("server: addr=%s timeout=%d debug=%v\\n", s.Addr, s.Timeout, s.Debug)

	svc := &CheckoutService{gateway: gateways["mock"]} // 测试用 Mock
	receipt, _ := svc.Pay("A1024", 199)
	fmt.Println("mock ->", receipt)

	svc.SetGateway(gateways["alipay"]) // 运行时切换策略
	receipt, _ = svc.Pay("A1024", 199)
	fmt.Println("prod ->", receipt)

	g, ok := gateways["wechat"]
	fmt.Println("lookup wechat:", ok, g.Name())
}`

const goStrategyOutput = `server: addr=:9000 timeout=10 debug=true
mock -> mock-ok
prod -> alipay:A1024:199
lookup wechat: true wechat`

const godotStrategyCode = `// DamageStrategy.cs —— 把伤害公式封装成可替换策略
using Godot;

public interface IDamageStrategy
{
    string Name { get; }
    int Calculate(int baseDamage, int defense, float critMultiplier);
}

public class NormalDamage : IDamageStrategy
{
    public string Name => "普通伤害";
    public int Calculate(int baseDamage, int defense, float critMultiplier)
        => Mathf.Max(1, baseDamage - defense);
}

public class CriticalDamage : IDamageStrategy
{
    public string Name => "暴击伤害";
    public int Calculate(int baseDamage, int defense, float critMultiplier)
        => Mathf.Max(1, Mathf.RoundToInt((baseDamage - defense * 0.5f) * critMultiplier));
}

public class PiercingDamage : IDamageStrategy
{
    public string Name => "穿透伤害";
    public int Calculate(int baseDamage, int defense, float critMultiplier)
        => baseDamage; // 无视防御
}

// DamageCalculator.cs —— Context：只持有策略槽并委托计算
public class DamageCalculator
{
    private IDamageStrategy _strategy = new NormalDamage();

    public void SetStrategy(IDamageStrategy strategy) => _strategy = strategy;

    public int DealDamage(int baseDamage, int defense, float critMultiplier = 1.5f)
    {
        var dmg = _strategy.Calculate(baseDamage, defense, critMultiplier);
        GD.Print($"[{_strategy.Name}] base={baseDamage} def={defense} => {dmg}");
        return dmg;
    }
}

// ---------- 难度策略：同一战斗流程按难度替换数值曲线 ----------
public interface IDifficultyStrategy
{
    float EnemyHpMultiplier { get; }
    float EnemyDamageMultiplier { get; }
}

public class EasyDifficulty : IDifficultyStrategy
{
    public float EnemyHpMultiplier => 0.8f;
    public float EnemyDamageMultiplier => 0.5f;
}

public class HardDifficulty : IDifficultyStrategy
{
    public float EnemyHpMultiplier => 1.5f;
    public float EnemyDamageMultiplier => 1.4f;
}

// 使用示例：挂在任意 Node 的 _Ready 中
public partial class BattleController : Node
{
    public override void _Ready()
    {
        var calc = new DamageCalculator();
        calc.DealDamage(100, 20);        // 普通：80
        calc.SetStrategy(new CriticalDamage());
        calc.DealDamage(100, 20, 1.5f);  // 暴击：(100 - 10) * 1.5 = 135
        calc.SetStrategy(new PiercingDamage());
        calc.DealDamage(100, 20);        // 穿透：100

        IDifficultyStrategy diff = new HardDifficulty();
        GD.Print($"hard hp x{diff.EnemyHpMultiplier}, dmg x{diff.EnemyDamageMultiplier}");
    }
}`

const godotStrategyOutput = `[普通伤害] base=100 def=20 => 80
[暴击伤害] base=100 def=20 => 135
[穿透伤害] base=100 def=20 => 100
hard hp x1.5, dmg x1.4`

const summaryCard = `╔══════════════════════════════════════════════════════════╗
║                     策略模式 Strategy                     ║
╠══════════════════════════════════════════════════════════╣
║ 结构：Strategy 接口 ← 多个 ConcreteStrategy；Context 持有 ║
║ 委托：context.checkout() → strategy.calculate()          ║
║ 切换：setStrategy() 运行期替换，或客户端 / 注册表按 key 选║
║ 收益：消除 if/else 链；算法可独立测试；新增策略不改 Context║
║ 要点：接口只收最小参数；策略无状态；参数放构造器         ║
║ 注册表：Map<key, strategy>，重复检查 + 未知 key 显式失败 ║
║ 对比：策略=外部选、平级；状态=内部自动流转               ║
║ 跨端：校验/支付/排序/缓动；Go Option/网关；C# 伤害/难度  ║
╚══════════════════════════════════════════════════════════╝`

// ---------------- 动画一：运行时切换策略 ----------------
interface StStrategy {
  id: string
  name: string
  icon: string
  desc: string
  savedTag: string
}

const stStrategies: StStrategy[] = [
  { id: 'normal', name: '原价策略', icon: '🏷️', desc: 'price', savedTag: '不打折' },
  { id: 'discount80', name: '8 折策略', icon: '⚡', desc: 'price * 0.8', savedTag: '省 20%' },
  { id: 'full100', name: '满 100 减 30', icon: '🎁', desc: 'price >= 100 ? price - 30 : price', savedTag: '满减门槛 100' },
  { id: 'full300', name: '满 300 减 80', icon: '💎', desc: 'price >= 300 ? price - 80 : price', savedTag: '大额满减' },
]

const stPrices = [80, 200, 350]
const stPrice = ref(200)
const stActiveId = ref('normal')
const stStep = ref(0)
const stPlaying = ref(false)
const stMaxStep = 4
let stTimer: number | null = null

const stActive = computed<StStrategy>(() => stStrategies.find((s) => s.id === stActiveId.value) ?? stStrategies[0])

const stCalcFor = (id: string, price: number) => {
  if (id === 'discount80') {
    const result = Math.round(price * 0.8 * 100) / 100
    return { result, saved: price - result, formula: '¥' + price + ' × 0.8 = ¥' + result }
  }
  if (id === 'full100') {
    if (price >= 100) {
      const result = price - 30
      return { result, saved: 30, formula: '¥' + price + ' - 30 = ¥' + result }
    }
    return { result: price, saved: 0, formula: '¥' + price + ' 未满 100，按原价' }
  }
  if (id === 'full300') {
    if (price >= 300) {
      const result = price - 80
      return { result, saved: 80, formula: '¥' + price + ' - 80 = ¥' + result }
    }
    return { result: price, saved: 0, formula: '¥' + price + ' 未满 300，按原价' }
  }
  return { result: price, saved: 0, formula: '原价 ¥' + price + '（不打折）' }
}

const stActiveCalc = computed(() => stCalcFor(stActiveId.value, stPrice.value))

const stPhaseLabel = computed(() => {
  if (stPlaying.value) return '▶ 策略执行中'
  if (stStep.value >= stMaxStep) return '✓ 执行完成'
  if (stStep.value > 0) return '⏸ 已暂停'
  return '○ 待机'
})

const stStepText = computed(() => {
  const a = stActive.value
  if (stStep.value === 0) return '待机：Context 已持有「' + a.name + '」，点击「播放」或「下一步」运行管道'
  if (stStep.value === 1) return '输入：¥' + stPrice.value + ' 进入 context.checkout(price)'
  if (stStep.value === 2) return '委托：Context 不自己判断，直接调用 strategy.calculate(price)'
  if (stStep.value === 3) return '策略执行：' + a.name + ' → ' + stActiveCalc.value.formula
  return '输出：最终 ¥' + stActiveCalc.value.result + '，节省 ¥' + stActiveCalc.value.saved
})

const stTokenLeft = computed(() => {
  const pos = [12, 37, 63, 88]
  const idx = Math.min(Math.max(stStep.value - 1, 0), 3)
  return pos[idx] + '%'
})

const stLogLines = computed<Array<{ text: string; cls: string }>>(() => {
  const lines: Array<{ text: string; cls: string }> = []
  if (stStep.value >= 1) {
    lines.push({ text: '[Client] context.checkout(' + stPrice.value + ')', cls: 'text-cyan-300' })
  }
  if (stStep.value >= 2) {
    lines.push({ text: '[Context] this.strategy.calculate(' + stPrice.value + ')  // 委托给 ' + stActive.value.name, cls: 'text-fuchsia-300' })
  }
  if (stStep.value >= 3) {
    lines.push({ text: '[' + stActive.value.name + '] ' + stActiveCalc.value.formula, cls: 'text-amber-300' })
  }
  if (stStep.value >= 4) {
    lines.push({ text: '[Output] 最终 ¥' + stActiveCalc.value.result + '，节省 ¥' + stActiveCalc.value.saved, cls: 'text-emerald-300' })
  }
  return lines
})

const stopStTimer = () => {
  if (stTimer !== null) {
    window.clearInterval(stTimer)
    stTimer = null
  }
  stPlaying.value = false
}

const stAdvance = () => {
  if (stStep.value >= stMaxStep) {
    stopStTimer()
    return
  }
  stStep.value++
  if (stStep.value >= stMaxStep) stopStTimer()
}

const playSt = () => {
  if (stPlaying.value) return
  if (stStep.value >= stMaxStep) stStep.value = 0
  stPlaying.value = true
  stStep.value++
  if (stStep.value >= stMaxStep) {
    stopStTimer()
    return
  }
  stTimer = window.setInterval(() => stAdvance(), 950)
}

const nextSt = () => {
  stopStTimer()
  if (stStep.value >= stMaxStep) {
    stStep.value = 1
    return
  }
  stStep.value++
}

const resetSt = () => {
  stopStTimer()
  stStep.value = 0
}

const selectStStrategy = (id: string) => {
  stopStTimer()
  stActiveId.value = id
  stStep.value = 0
}

const setStPrice = (p: number) => {
  stopStTimer()
  stPrice.value = p
  stStep.value = 0
}

// ---------------- 动画二：if-else vs 注册表 ----------------
interface St2Branch {
  id: string
  name: string
  expr: string
  calc: (p: number) => number
}

const st2Initial: St2Branch[] = [
  { id: 'normal', name: '原价', expr: 'price', calc: (p) => p },
  { id: 'discount80', name: '8 折', expr: 'Math.round(price * 0.8 * 100) / 100', calc: (p) => Math.round(p * 0.8 * 100) / 100 },
  { id: 'full100', name: '满 100 减 30', expr: 'price >= 100 ? price - 30 : price', calc: (p) => (p >= 100 ? p - 30 : p) },
  { id: 'full300', name: '满 300 减 80', expr: 'price >= 300 ? price - 80 : price', calc: (p) => (p >= 300 ? p - 80 : p) },
]

const st2Extra: St2Branch = {
  id: 'full500',
  name: '满 500 减 150',
  expr: 'price >= 500 ? price - 150 : price',
  calc: (p) => (p >= 500 ? p - 150 : p),
}

const st2Price = 200
const st2Branches = ref<St2Branch[]>([...st2Initial])
const st2Target = ref('full100')
const st2Step = ref(0)
const st2Playing = ref(false)
const st2Added = ref(false)
let st2Timer: number | null = null

const st2TargetIndex = computed(() => st2Branches.value.findIndex((b) => b.id === st2Target.value))
const st2TargetBranch = computed<St2Branch>(() => st2Branches.value.find((b) => b.id === st2Target.value) ?? st2Branches.value[0])
const st2Checks = computed(() => Math.max(st2TargetIndex.value + 1, 1))
const st2MaxStep = computed(() => st2Checks.value + 2)
const st2Result = computed(() => st2TargetBranch.value.calc(st2Price))
const st2LeftChecks = computed(() => (st2Step.value === 0 ? 0 : Math.min(st2Step.value, st2Checks.value)))
const st2RightLookups = computed(() => (st2Step.value >= 1 ? 1 : 0))
const st2Computing = computed(() => st2Step.value > st2Checks.value && st2Step.value < st2MaxStep.value)
const st2Done = computed(() => st2Step.value >= st2MaxStep.value)

const st2PhaseLabel = computed(() => {
  if (st2Playing.value) return '▶ 对比中'
  if (st2Done.value) return '✓ 对比完成'
  if (st2Step.value > 0) return '⏸ 已暂停'
  return '○ 待机'
})

const st2StepText = computed(() => {
  if (st2Step.value === 0) {
    return '待机：两个面板接收同一输入 { type: \'' + st2Target.value + '\', price: ' + st2Price + ' }'
  }
  if (st2Step.value <= st2Checks.value) {
    const b = st2Branches.value[st2Step.value - 1]
    return '左侧第 ' + st2Step.value + ' 次顺序判断 if (type === \'' + b.id + '\')；右侧在 step 1 直接 registry.get(\'' + st2Target.value + '\') 命中'
  }
  if (st2Step.value < st2MaxStep.value) {
    return '命中后执行计算：' + st2TargetBranch.value.expr + '（两边执行的是同一个算法）'
  }
  return '对比完成：左侧判断 ' + st2Checks.value + ' 次，右侧查表 1 次，结果一致 ¥' + st2Result.value
})

const stopSt2Timer = () => {
  if (st2Timer !== null) {
    window.clearInterval(st2Timer)
    st2Timer = null
  }
  st2Playing.value = false
}

const st2Advance = () => {
  if (st2Step.value >= st2MaxStep.value) {
    stopSt2Timer()
    return
  }
  st2Step.value++
  if (st2Step.value >= st2MaxStep.value) stopSt2Timer()
}

const playSt2 = () => {
  if (st2Playing.value) return
  if (st2Step.value >= st2MaxStep.value) st2Step.value = 0
  st2Playing.value = true
  st2Step.value++
  if (st2Step.value >= st2MaxStep.value) {
    stopSt2Timer()
    return
  }
  st2Timer = window.setInterval(() => st2Advance(), 900)
}

const nextSt2 = () => {
  stopSt2Timer()
  if (st2Step.value >= st2MaxStep.value) {
    st2Step.value = 1
    return
  }
  st2Step.value++
}

const selectSt2Target = (id: string) => {
  stopSt2Timer()
  st2Target.value = id
  st2Step.value = 0
}

const addSt2Strategy = () => {
  if (st2Added.value) return
  stopSt2Timer()
  st2Branches.value = [...st2Branches.value, st2Extra]
  st2Added.value = true
  st2Target.value = st2Extra.id
  st2Step.value = 0
}

const resetSt2 = () => {
  stopSt2Timer()
  st2Branches.value = [...st2Initial]
  st2Target.value = 'full100'
  st2Added.value = false
  st2Step.value = 0
}

onUnmounted(() => {
  stopStTimer()
  stopSt2Timer()
})
</script>

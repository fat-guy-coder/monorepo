<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 自定义异常与异常设计</h1>
          <p class="text-sm text-slate-500 mt-1">继承 Exception · 三个标准构造函数 · 业务异常 vs 系统异常 · InnerException 包装 · 异常过滤器 · 日志与全局异常处理 · 错误码取舍</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第2节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要自定义异常 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要自定义异常
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们见过 BCL 自带的一大堆异常：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FormatException</code>……它们描述的是<strong>通用的错误机制</strong>（参数错、状态错、格式错），但不知道你的业务。上层 catch 到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidOperationException</code> 时，根本分不清是「库存不足」「订单已支付」还是「余额不够」——只能去解析 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Message</code> 字符串，这是最脆弱的做法。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">自定义异常解决三个问题：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类型即语义</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (InsufficientStockException)</code> 一眼看出发生了什么，上层按类型路由，不靠字符串解析。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>携带结构化数据</strong>：库存不足可以带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sku</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Requested</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Available</code>，错误码、重试标记、HTTP 状态码都能成为属性，供上层直接读取。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分层契约</strong>：领域层只抛业务异常，API 层只处理「业务异常 → 4xx、系统异常 → 500」，边界清晰，新人不会在 Controller 里写一堆字符串判断。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">参数为 null / 越界 / 格式错，标准语义完全够用</td><td class="px-4 py-2 border border-slate-200">直接用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentOutOfRangeException</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">业务规则被违反（库存不足、余额不够、重复支付）</td><td class="px-4 py-2 border border-slate-200"><strong>自定义业务异常</strong>，带 ErrorCode 和业务字段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">外部依赖失败（数据库、HTTP、消息队列）</td><td class="px-4 py-2 border border-slate-200">基础设施异常包装底层异常（保留 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">为每个小错误都建一个类（几十个异常类）</td><td class="px-4 py-2 border border-slate-200">❌ 过度设计；用<strong>少量异常类 + ErrorCode 属性</strong>区分更易维护</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          把餐厅比作软件系统：<strong>业务异常</strong>像「这道菜卖完了」——服务员听得懂，直接告诉客人换一道或明天再来，不需要惊动经理；<strong>系统异常</strong>像「后厨燃气泄漏」——不是顾客能理解的，也不是服务员能处理的，必须立刻上报经理（全局异常处理器）、拉响警报（Error 日志/告警）、疏散客人（返回 500 和通用提示）。而 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">InnerException</code> 就像事故报告里附上的「现场照片」：事故单上写着「厨房无法出餐」（外层包装），照片里拍清了「燃气阀门损坏」（根因）。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          在 JS/TS 里你也会写自定义错误：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class InsufficientStockError extends Error { constructor(sku, requested, available) { super('库存不足'); this.name = 'InsufficientStockError'; this.sku = sku; /* ... */ } }</code>，然后用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">err instanceof InsufficientStockError</code> 判断。C# 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">catch (InsufficientStockException ex)</code> 就是它的静态类型版本。NestJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">HttpException</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">NotFoundException</code> 和全局 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ExceptionFilter</code>，几乎就是 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">BusinessException</code> + ASP.NET Core 全局异常中间件的前端版。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里自定义异常对应<strong>自定义 error 类型</strong>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type BusinessError struct { Code string; Message string }</code> 实现 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Error() string</code>，调用方用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.As(err, &amp;be)</code> 取出结构化字段——这和 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">catch (BusinessException ex)</code> 读取 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ex.ErrorCode</code> 是同一思路。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">fmt.Errorf("保存订单失败: %w", err)</code> 对应 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">new DataAccessException("保存订单失败", inner)</code>。<strong>差别</strong>：Go 的错误是返回值，所有调用点都看得见；C# 的异常是控制流，签名上看不出来，因此 C# 更依赖「文档 + 全局异常处理」把漏网的异常兜住，而 Go 更依赖每层 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">if err != nil</code> 的纪律。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>命名约定：自定义异常类名以 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Exception</code> 结尾（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">InsufficientStockException</code>），放在业务/领域对应的命名空间下。不用强制为每个错误码建一个类——3~8 个业务异常类 + 若干 ErrorCode 常量，往往比 50 个空壳异常类更好维护。</p>
        </aside>
      </section>

      <!-- 2. 自定义异常类与三个标准构造函数 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          自定义异常类与三个标准构造函数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 设计指南要求自定义异常提供<strong>三个标准构造函数</strong>，此外可以再加一个「业务专用构造函数」把结构化数据一并传进来：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">构造函数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">XxxException()</td><td class="px-4 py-2 border border-slate-200">无参。序列化、反射、某些框架/测试工具要求有无参构造</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">XxxException(string message)</td><td class="px-4 py-2 border border-slate-200">只描述错误，对应 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base(message)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">XxxException(string message, Exception inner)</td><td class="px-4 py-2 border border-slate-200"><strong>包装</strong>底层异常时用，保留 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">XxxException(string sku, int requested, int available)</td><td class="px-4 py-2 border border-slate-200">业务专用：内部拼好 Message，并填充只读属性</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="customExceptionCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="customExceptionOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">属性为什么设成只读（get-only）？</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sku</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Requested</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Available</code> 都是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ get; }</code>。异常一旦抛出，它描述的是<strong>那一刻</strong>的事实，不应该在传播途中被修改（否则日志里记的数据和最终上层看到的不一致）。只读属性 + 在构造函数里赋值，保证了异常对象不可变。同理，异常类通常建议设计成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sealed</code>（除非你明确想让人继承），避免调用方用奇怪的子类干扰 catch 路由。
        </p>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">序列化构造函数（简介，了解即可）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 .NET Framework 时代，异常需要支持二进制序列化（跨 AppDomain 传输），约定加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Serializable]</code> 和第四个构造函数：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="serializationCode" title="Legacy.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BinaryFormatter</code> 从 .NET 5 起被标记过时（有安全风险：反序列化可执行任意代码），.NET 8 默认禁用，.NET 9 已移除。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>现代 .NET 进程间/服务间用 JSON 等文本协议，<strong>新代码不需要再写序列化构造函数</strong>；如果用了第三方分析器（如 CA1032 / 老的 FxCop 规则）提示缺少它，可按项目规范忽略或加上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>给 API 返回错误时，只序列化你自己的 DTO（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ code, message }</code>），<strong>不要直接序列化 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code> 对象</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StackTrace</code> 会泄露服务器路径和内部结构。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个常见坑：① <strong>不要继承 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ApplicationException</code></strong>——这是 .NET 1.0 时代的建议，微软后来明确表示不推荐，直接继承 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Exception</code> 即可；② <strong>包装异常时忘了传 inner</strong>：只写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">throw new InsufficientStockException("库存不足")</code> 而丢掉原始 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ex</code>，日志里看不到根因，排查时只能猜。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>自定义异常模板：<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">public sealed class XxxException : Exception</code>，提供无参/消息/消息+inner 三个构造 + 一个业务构造；业务字段用只读属性；把所有构造的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">base(...)</code> 调用写清楚。异常类本身尽量「哑」——只装数据，不写复杂逻辑，更不要在里面又抛异常。</p>
        </aside>
      </section>

      <!-- 3. 异常分类：业务异常 vs 系统异常 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          异常分类：业务异常 vs 系统异常
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          生产项目里最重要的一条分界线是：<strong>这个错误是不是「预期内、能向调用方解释清楚」的？</strong>据此把所有异常分成两类，处理方式完全不同：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">业务异常（Business / Domain）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">系统异常（Infrastructure / System）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">是否预期</td><td class="px-4 py-2 border border-slate-200">预期内，是业务流程的一部分</td><td class="px-4 py-2 border border-slate-200">非预期：依赖挂了、代码 bug、配置错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">例子</td><td class="px-4 py-2 border border-slate-200">库存不足、余额不够、订单已支付、无权操作</td><td class="px-4 py-2 border border-slate-200">数据库超时、Redis 不可用、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NullReferenceException</code>、磁盘满</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">继承</td><td class="px-4 py-2 border border-slate-200">统一继承自定义 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BusinessException</code> 基类，带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ErrorCode</code></td><td class="px-4 py-2 border border-slate-200">继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InfrastructureException</code>，包装底层异常</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">给用户看什么</td><td class="px-4 py-2 border border-slate-200">直接展示 Message（面向用户的中文提示）</td><td class="px-4 py-2 border border-slate-200">只展示通用提示（「系统繁忙」）+ traceId</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">HTTP 状态码</td><td class="px-4 py-2 border border-slate-200">400 / 401 / 403 / 404 / 409 / 422</td><td class="px-4 py-2 border border-slate-200">500 / 502 / 503</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">日志级别</td><td class="px-4 py-2 border border-slate-200">Info / Warn，不强求堆栈</td><td class="px-4 py-2 border border-slate-200">Error + 完整堆栈，必要时触发告警</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">谁处理</td><td class="px-4 py-2 border border-slate-200">业务层或 API 层翻译成响应</td><td class="px-4 py-2 border border-slate-200">全局异常处理器兜底</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="hierarchyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="hierarchyOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 catch 的顺序：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BusinessException</code> 是更具体的类型，必须写在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (Exception)</code> 之前。上面第一个 catch 还演示了 <strong>when 过滤器按 ErrorCode 精准处理</strong>：同样是业务异常，只有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ORDER_ALREADY_PAID</code> 被当作幂等成功处理，其他的走通用业务异常分支。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>业务异常的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Message</code> 会被直接展示给最终用户，所以<strong>不要放技术细节</strong>（SQL 语句、表名、堆栈、类名）也不要把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ex.Message</code> 原样拼接进去——像 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">"数据库连接失败: 密码认证失败 for user root"</code> 这类消息既泄露内部信息，用户也看不懂。技术细节放日志和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InnerException</code>，对外的 Message 写业务话术。</p>
        </aside>
      </section>

      <!-- 4. 包装异常与 InnerException -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          包装异常（Wrap）与 InnerException 链
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异常从底层一路传到顶层，会经过「数据访问层 → 仓储层 → 服务层 → API 层」。每一层看到的信息量不同：数据库驱动只知道「连接超时」，仓储层知道「保存订单失败: ORDER-1001」，API 层需要把它变成 HTTP 500 或 503。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>包装（Wrap）</strong>：在<strong>层边界</strong>捕获底层异常，抛出自己的异常并把原异常作为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">inner</code> 传入。外层 Message 表述「这层在做什么失败了」，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code> 保存「真正的原因」。异常链可以有多层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要每层都包装</strong>：只在<strong>语义发生变化</strong>的边界包一次。如果「数据访问层」和「仓储层」是同一层概念，就没必要包两次——否则日志会变成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ServiceException → RepositoryException → DataAccessException → SqlException → TimeoutException</code>，噪音极大。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>找根因</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ex.InnerException</code> 只指向下一层，想拿到最里层要写循环一直走到底（类似剥洋葱）。日志框架打印 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ex.ToString()</code> 时会自动输出整条链。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重抛 vs 包装</strong>：如果本层只是「记一笔然后继续失败」，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>；如果要给上层提供新的语义/结构化字段，用包装并传 inner。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="wrapCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="wrapOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">cause</code>（ES2022）就是 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">InnerException</code>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">throw new Error("保存订单失败", { cause: err })</code>，打印时 Chrome/Node 会把 cause 链一起显示。找根因的循环在 JS 里叫 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">while (e.cause) e = e.cause</code>——和 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">while (ex.InnerException != null) ex = ex.InnerException</code> 一模一样。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 1.13 引入的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">fmt.Errorf("保存订单失败: %w", err)</code> 就是包装异常——<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">%w</code> 保留错误链；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.Unwrap(err)</code> 等价于读 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">InnerException</code>，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.Is</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.As</code> 会自动沿链查找（C# 没有内置对应，所以上面要自己写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">GetRootCause</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Find&lt;T&gt;</code>）。Go 里常见的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sentinel error</code>（如 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ErrNotFound</code>）在 C# 里对应一个不带数据的简单异常类型。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果要在 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">catch</code> <strong>之外</strong>重新抛出已捕获的异常（比如存到变量里稍后异步处理），直接 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">throw ex;</code> 会丢堆栈，用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ExceptionDispatchInfo.Capture(ex).Throw();</code> 才能保留原始堆栈（可空引用类型下编译器不会认为它抛出了，记得后面补 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">throw;</code> 或 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">return</code>）。</p>
        </aside>
      </section>

      <!-- 5. 异常过滤器与异常处理策略 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          异常过滤器与处理策略（重试示例）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节讲过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 的基本用法。在真实项目里，它最常见的角色是<strong>区分「可恢复 / 可重试」和「不可恢复」</strong>：只有瞬时的网络/限流类异常值得重试，业务拒绝、卡号冻结之类的重试多少次都没用。把「是否瞬时」做成异常的属性，catch 过滤器就能干净地表达重试策略：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="retryCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="retryOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>第 1 次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Charge</code> 抛出瞬时超时，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when (ex.IsTransient &amp;&amp; attempt &lt; 3)</code> 为 true → 进入第一个 catch，打印「重试」。</li>
          <li>循环继续，第 2 次调用抛出限流（仍瞬时），过滤器仍为 true → 再次重试。</li>
          <li>第 3 次抛出「卡号被冻结」（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsTransient = false</code>）→ 第一个 catch 的过滤器为 false，进入第二个 catch，打印「放弃」。</li>
          <li>第二个 catch 执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>，保留堆栈继续往上，被最外层 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (PaymentException)</code>（模拟全局处理器）接住。</li>
          <li>真实项目里重试之间要加<strong>退避</strong>（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(...)</code> 指数退避），并设置总超时/取消令牌，避免把故障下游压垮。</li>
        </ol>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>异常处理遵循「<strong>谁能处理谁 catch</strong>」：本层能恢复（重试、降级、给默认值）才 catch；处理不了就让它传播，最多补充上下文后包装。重试只针对<strong>幂等</strong>操作（扣款前需幂等键），非幂等操作盲目重试可能造成重复扣款。生产级重试优先用成熟库（如 Polly / Microsoft.Extensions.Http.Resilience），别手写越来越复杂的 while。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>异常过滤器 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">when</code> 里<strong>不要写有副作用的代码</strong>（计数器自增、发消息、改状态）。过滤器可能在异常搜索阶段被调用、条件求值顺序与调试器附加方式有关，副作用会导致「重试次数莫名多一次」「日志重复」这类诡异 bug。另外，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (Exception)</code> 后什么都不做只 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">throw;</code> 是冗余的（不 catch 也会传播），除非你确实要在中间记录日志或清理资源。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          重试策略像打客服电话：听到「线路忙，请稍后再拨」（<strong>瞬时错误</strong>）你会等几秒再打；听到「您的号码已停机」（<strong>非瞬时错误</strong>）就不要再浪费时间重拨了，立刻换方式解决。而 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">when</code> 过滤器就是你在拨号前先看一眼提示音，不是所有接通失败都值得重试。
          </p>
        </aside>
      </section>

      <!-- 6. 不要用异常控制流程 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          不要用异常控制流程 &amp;&amp; 日志与异常
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          自定义异常让「抛出」变得方便，但方便不等于该用。<strong>异常是给异常情况的</strong>——下面这些属于流程分支，不该靠 throw/catch 实现：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="flowAntiPatternCode" title="AntiPattern.cs" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">日志与异常的配合原则</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在一个边界记录一次</strong>：通常在 API 层/全局处理器记录完整异常（类型 + Message + StackTrace + InnerException + traceId），领域层和仓储层不要「catch 一下、log 一下、再 throw 一下」。重复日志会淹没真正有用的那一条。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志里带上下文</strong>：用户 ID、订单号、请求 ID、关键参数。只打 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"保存失败"</code> 等于没打；要打 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"保存订单失败 orderId=ORD-1001 userId=42"</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要记录密码、Token、身份证、银行卡号</strong>等敏感信息；异常 Message 里也不要拼进去。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志级别对应异常性质</strong>：业务异常 → Info/Warn；系统异常 → Error；预期内的高频校验失败（如用户输错密码）→ Info，不要刷 Error 触发误报警。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个高频反模式：① <strong>「log and throw」每层都做</strong>——一次请求失败打 5 条一模一样的 ERROR 日志，真正根因反而被淹没；② <strong>只 log <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ex.Message</code></strong>——丢失堆栈和 InnerException，线上只能靠猜。用结构化日志时把异常对象整个传给日志 API（如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">logger.LogError(ex, "...")</code> / Serilog 的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Log.Error(ex, "...")</code>），它会自动展开 internal exception 链。</p>
        </aside>
      </section>

      <!-- 7. 全局异常处理（ASP.NET Core 伏笔） -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          全局异常处理（ASP.NET Core 伏笔）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Web 后端里，每个 Action 都写一层大 try/catch 是不可维护的。标准做法是<strong>全局异常处理</strong>：业务代码只管抛，有一处统一的「异常 → HTTP 响应」翻译层。它是下一阶段 ASP.NET Core 中 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ExceptionHandlerMiddleware</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IExceptionHandler</code>（.NET 8+）+ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ProblemDetails</code> 的核心思想。下面用一个 30 行的「中间件模拟器」把它的行为跑出来：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="globalHandlerCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="globalHandlerOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意输出里的关键设计：<strong>业务异常返回精确的 4xx + 业务错误码 + 用户可读文案</strong>；<strong>系统异常统一 500 + 通用文案 + traceId</strong>，详细堆栈只进服务端日志。测试或排查时拿 traceId 去日志里搜，就能对应上「哪个请求的哪次堆栈」。另外注意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">POST /pay?order=999</code> 那行——代码里偷懒抛了 BCL 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>，被全局处理器当成了 500 系统异常。这正说明：<strong>想让客户端收到 409，就应该抛自定义的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BusinessException</code>（比如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderStateException</code>）</strong>，而不是依赖 BCL 异常类型去猜。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>在 ASP.NET Core 中，真实写法是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Services.AddExceptionHandler&lt;GlobalExceptionHandler&gt;(); app.UseExceptionHandler();</code>（.NET 8+），或在传统 Startup 里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UseExceptionHandler("/error")</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>后台任务（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BackgroundService</code> / 定时任务）没有 HTTP 管道兜底，必须自己 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/catch</code> 防止未处理异常导致进程崩溃。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>不要把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code> 直接返回给客户端（哪怕序列化成 JSON），只返回你自己的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ErrorResponse</code> DTO。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这段 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ExceptionMiddleware</code> 几乎逐行对应 Go 后端的 <strong>错误处理中间件</strong>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func ErrorHandler(next http.Handler) http.Handler</code>，里面 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer func() { if r := recover(); r != nil { ... } }()</code> 兜底 panic，再用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.As(err, &amp;bizErr)</code> 把业务错误映射成 4xx JSON。差别在于：Go 里是 handler 显式把 error 交给中间件（或直接写响应），C# 里是异常自动飞到中间件。你在 Go 学的「统一错误响应结构 + traceId + 日志分级」完全可以原样搬到 C#。
          </p>
        </aside>
      </section>

      <!-- 8. 错误码 vs 异常设计取舍 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          错误码 vs 异常：设计取舍
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          架构讨论里经常问「到底用异常还是返回错误码？」。答案是看<strong>边界</strong>，而且两者可以共存——通常内部用异常，边界翻译成错误码：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">进程内业务规则校验</td><td class="px-4 py-2 border border-slate-200">异常（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BusinessException</code>）</td><td class="px-4 py-2 border border-slate-200">不让调用方漏判；结构清晰</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">参数 / 输入格式校验（高频、预期内）</td><td class="px-4 py-2 border border-slate-200">返回值（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code> / ValidationResult）或抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code> 仅在 API 边界</td><td class="px-4 py-2 border border-slate-200">避免异常开销与控制流混乱</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">对外 HTTP / RPC 响应</td><td class="px-4 py-2 border border-slate-200">错误码 JSON <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ code, message, traceId }</code> + HTTP 状态码</td><td class="px-4 py-2 border border-slate-200">跨进程边界，异常对象无法且不适合直接传输</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">业务「失败态」如支付结果、批处理子项</td><td class="px-4 py-2 border border-slate-200">结果对象 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PaymentResult</code>（成功/失败/待定）</td><td class="px-4 py-2 border border-slate-200">失败是正常结果的一部分，不是「异常」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">热路径、每秒数万次调用</td><td class="px-4 py-2 border border-slate-200">返回值 / 状态枚举</td><td class="px-4 py-2 border border-slate-200">异常只在失败时昂贵，但失败率一高就成瓶颈</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">跨服务统一错误协议</td><td class="px-4 py-2 border border-slate-200">错误码常量（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ORDER_ALREADY_PAID</code>）</td><td class="px-4 py-2 border border-slate-200">前端/调用方按码处理，文案可随时改</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          推荐的混合架构：<strong>内部用异常（有类型、带数据、能包装），对外输出错误码（稳定、可序列化、和语言无关）</strong>。这正是上面全局处理器做的事——它本身不改变业务代码的写法，只是在边界完成「异常 → 错误码」的翻译。换个角度看：<strong>错误码是 API 契约的一部分</strong>，一旦发布就要向后兼容；<strong>异常类型是内部实现细节</strong>，可以自由重构（只要全局处理器同步更新映射）。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          前端调用你的 API 时拿到的永远是 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch</code> 的 HTTP 状态码 + JSON body 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">code</code>，而不是服务端的异常对象。你在前端 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try { const res = await api.pay() } catch (e) { /* 根据 e.code 提示用户 */ }</code> 里处理的「错误码」，就是后端全局异常处理器从 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">BusinessException.ErrorCode</code> 翻译出来的。前端也可以用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Response</code> 状态 + body 判断，不必总靠 throw。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>ErrorCode 用稳定的英文大写常量（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">INSUFFICIENT_STOCK</code>），不要用中文或数字序号；<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Message</code> 可以随产品文案调整，但 ErrorCode 一旦被前端/调用方依赖就别改。团队里可以把 ErrorCode 定义成 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">static class ErrorCodes</code> 常量，或枚举 + 映射表，避免各处手写字符串拼错。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误清单
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>继承 ApplicationException</strong>：老文档的过时建议，直接继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把 Message 当错误码用</strong>：上层写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (ex.Message.Contains("库存"))</code>——文案一改就崩；用类型或 ErrorCode。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自定义异常没有无参构造</strong>：大多数场景能跑，但遇到需要反射/反序列化创建异常的框架或测试工具会失败。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在异常里放可变属性或复杂对象</strong>：异常是不可变的事实快照，属性应 get-only，且不要塞整个 EF 实体或数据库连接。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>catch 到业务异常后又包成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code> 抛出</strong>：上层再也分不清业务/系统异常，只能全按 500。要么不 catch 直接传播，要么用同类业务异常包装。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>测试里只 assert 异常类型不 assert 数据</strong>：库存不足异常要断言 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sku</code>/<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Available</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ErrorCode</code>（C# 测试可用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Assert.Throws&lt;T&gt;</code> / FluentAssertions 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Should().Throw&lt;T&gt;()</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为每个错误码建一个异常类</strong>：类爆炸、全局处理器映射表比代码还长；用少数异常类型 + ErrorCode 属性更实际。</span></li>
        </ul>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          📝 小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>自定义异常 = 类型语义 + 结构化数据 + 分层契约；类名以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code> 结尾，直接继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code>，属性只读。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>三个标准构造：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(message)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(message, inner)</code>，可再加业务构造；序列化构造是旧时代产物，新代码无需写。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>分清<strong>业务异常</strong>（4xx、给用户看、Info/Warn）与<strong>系统异常</strong>（500、通用文案 + traceId、Error 日志 + 告警）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>在层边界包装一次并保留 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code>；需要原样重抛时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>。日志在边界记一次，记完整异常链。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 过滤器适合区分可重试/不可重试，但条件里别做有副作用的事；重试只用于幂等操作。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>内部用异常、边界翻译成错误码/HTTP 状态码；全局异常处理器是 ASP.NET Core 的标准做法，和 Go 的错误处理中间件思路一致。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节我们学习 <strong>using 与 IDisposable</strong>：异常让「出错」有了统一的传播轨道，而资源释放（文件、数据库连接、锁）必须无论如何都发生——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 就是编译成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/finally + Dispose()</code> 的语法糖。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-5-1-exceptions'" text="← 上一节：异常处理 try / catch / finally" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-5-3-using-disposable'" text="下一节：using 与 IDisposable →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么自定义异常" },
  { id: "sec-2", name: "三个标准构造函数" },
  { id: "sec-3", name: "业务异常 vs 系统异常" },
  { id: "sec-4", name: "包装异常与 InnerException" },
  { id: "sec-5", name: "异常过滤器与重试" },
  { id: "sec-6", name: "别用异常控流程 / 日志" },
  { id: "sec-7", name: "全局异常处理" },
  { id: "sec-8", name: "错误码 vs 异常" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const customExceptionCode = `using System;
using System.Collections.Generic;

try
{
    var inventory = new Inventory();
    inventory.Deduct("SWORD-01", 2);
    inventory.Deduct("SWORD-01", 10);   // 库存不足
}
catch (InsufficientStockException ex)
{
    Console.WriteLine($"自定义异常: {ex.GetType().Name}");
    Console.WriteLine($"Message: {ex.Message}");
    Console.WriteLine($"商品: {ex.Sku}, 需要: {ex.Requested}, 剩余: {ex.Available}");
}

class Inventory
{
    private readonly Dictionary<string, int> _stock = new()
    {
        ["SWORD-01"] = 5,
        ["SHIELD-01"] = 3,
    };

    public void Deduct(string sku, int quantity)
    {
        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity), quantity, "扣减数量必须大于 0");

        if (!_stock.TryGetValue(sku, out int available))
            throw new InvalidOperationException($"商品不存在: {sku}");

        if (available < quantity)
            throw new InsufficientStockException(sku, requested: quantity, available);

        _stock[sku] = available - quantity;
        Console.WriteLine($"扣减成功: {sku} 剩余 {_stock[sku]}");
    }
}

// 自定义异常：三个标准构造 + 一个业务构造
public sealed class InsufficientStockException : Exception
{
    public string Sku { get; } = string.Empty;
    public int Requested { get; }
    public int Available { get; }

    // ① 无参构造
    public InsufficientStockException() { }

    // ② 仅消息
    public InsufficientStockException(string message) : base(message) { }

    // ③ 消息 + 内部异常（包装底层异常时用）
    public InsufficientStockException(string message, Exception inner) : base(message, inner) { }

    // 业务专用构造：组织好 Message，并填充结构化字段
    public InsufficientStockException(string sku, int requested, int available)
        : base($"商品 {sku} 库存不足：需要 {requested}，仅剩 {available}")
    {
        Sku = sku;
        Requested = requested;
        Available = available;
    }
}`

const customExceptionOutput = `$ dotnet run
扣减成功: SWORD-01 剩余 3
自定义异常: InsufficientStockException
Message: 商品 SWORD-01 库存不足：需要 10，仅剩 3
商品: SWORD-01, 需要: 10, 剩余: 3`

const serializationCode = `using System;
using System.Runtime.Serialization;

// 旧式写法：.NET Framework 二进制序列化时代
[Serializable]
public sealed class InsufficientStockException : Exception
{
    public string Sku { get; } = string.Empty;

    public InsufficientStockException() { }
    public InsufficientStockException(string message) : base(message) { }
    public InsufficientStockException(string message, Exception inner) : base(message, inner) { }

    // ④ 序列化构造：仅供 BinaryFormatter / ISerializable 使用（已过时/移除）
    private InsufficientStockException(SerializationInfo info, StreamingContext context)
        : base(info, context)
    {
        Sku = info.GetString(nameof(Sku)) ?? string.Empty;
    }

    public override void GetObjectData(SerializationInfo info, StreamingContext context)
    {
        base.GetObjectData(info, context);
        info.AddValue(nameof(Sku), Sku);
    }
}
// 现代 .NET：不需要上述代码，跨进程用 JSON DTO 传输错误`;

const hierarchyCode = `using System;

var service = new OrderAppService();
string[] requests = { "buy:1", "buy:-1", "pay:already-paid", "pay:db-down" };

foreach (string req in requests)
{
    try
    {
        Console.WriteLine($"[OK] {req} -> {service.Handle(req)}");
    }
    catch (BusinessException ex) when (ex.ErrorCode == "ORDER_ALREADY_PAID")
    {
        // 按业务码精准处理：重复支付按幂等成功返回
        Console.WriteLine($"[幂等] {ex.Message}，按成功处理");
    }
    catch (BusinessException ex)
    {
        // 预期内的业务失败：给用户看的提示
        Console.WriteLine($"[业务异常 {ex.ErrorCode}] {ex.Message}");
    }
    catch (Exception ex)
    {
        // 非预期失败：给程序员/运维看的
        Console.WriteLine($"[系统异常] {ex.GetType().Name}: {ex.Message}");
    }
}

class OrderAppService
{
    public string Handle(string request)
    {
        string[] parts = request.Split(':');
        return parts[0] switch
        {
            "buy" => Buy(parts[1]),
            "pay" => Pay(parts[1]),
            _ => throw new BusinessException("ORDER_INVALID", $"未知操作: {request}"),
        };
    }

    private static string Buy(string qtyText)
    {
        if (!int.TryParse(qtyText, out int qty) || qty <= 0)
            throw new BusinessException("ORDER_QUANTITY", $"购买数量非法: {qtyText}");
        return $"已创建订单，数量 {qty}";
    }

    private static string Pay(string status)
    {
        if (status == "already-paid")
            throw new BusinessException("ORDER_ALREADY_PAID", "订单已支付，请勿重复支付");

        if (status == "db-down")
            throw new InfrastructureException("数据库连接失败", new TimeoutException("connect timeout"));

        return "支付成功";
    }
}

// 业务异常基类：预期内、可以展示给用户的错误
class BusinessException : Exception
{
    public string ErrorCode { get; }

    public BusinessException(string errorCode, string message)
        : base(message)
    {
        ErrorCode = errorCode;
    }

    public BusinessException(string errorCode, string message, Exception inner)
        : base(message, inner)
    {
        ErrorCode = errorCode;
    }
}

// 基础设施异常：依赖挂了 / 系统级失败
class InfrastructureException : Exception
{
    public InfrastructureException(string message, Exception inner)
        : base(message, inner) { }
}`

const hierarchyOutput = `$ dotnet run
[OK] buy:1 -> 已创建订单，数量 1
[业务异常 ORDER_QUANTITY] 购买数量非法: -1
[幂等] 订单已支付，请勿重复支付，按成功处理
[系统异常] InfrastructureException: 数据库连接失败`

const wrapCode = `using System;

try
{
    SaveOrder();
}
catch (Exception ex)
{
    Console.WriteLine($"最终异常: {ex.GetType().Name}");
    Console.WriteLine($"消息: {ex.Message}");
    Exception root = GetRootCause(ex);
    Console.WriteLine($"根因: {root.GetType().Name} - {root.Message}");
}

static void SaveOrder()
{
    try
    {
        // 模拟数据库驱动抛出的底层异常
        throw new TimeoutException("connect timeout");
    }
    catch (TimeoutException ex)
    {
        // 在仓储层边界包装一次：补充业务上下文 + 保留根因
        throw new DataAccessException("保存订单失败: ORDER-1001", ex);
    }
}

static Exception GetRootCause(Exception ex)
{
    while (ex.InnerException is not null)
        ex = ex.InnerException;
    return ex;
}

class DataAccessException : Exception
{
    public DataAccessException(string message, Exception inner) : base(message, inner) { }
}`

const wrapOutput = `$ dotnet run
最终异常: DataAccessException
消息: 保存订单失败: ORDER-1001
根因: TimeoutException - connect timeout`

const retryCode = `using System;

try
{
    RunPayment();
}
catch (PaymentException ex)
{
    // 模拟全局异常处理器：重试耗尽或不可重试，最终在此收口
    Console.WriteLine($"[全局处理器] 最终失败: {ex.Message}，内部原因: {ex.InnerException?.GetType().Name ?? "null"}");
}

static void RunPayment()
{
    var client = new FlakyPaymentClient();

    for (int attempt = 1; ; attempt++)
    {
        try
        {
            string receipt = client.Charge("ORDER-1001", 99.00m);
            Console.WriteLine($"[成功] 第 {attempt} 次尝试: {receipt}");
            return;
        }
        catch (PaymentException ex) when (ex.IsTransient && attempt < 3)
        {
            // 只有瞬时错误且未超过最大次数才重试
            Console.WriteLine($"[重试] 第 {attempt} 次失败: {ex.Message}");
        }
        catch (PaymentException ex)
        {
            // 不可重试，或重试次数已耗尽
            Console.WriteLine($"[放弃] 第 {attempt} 次失败: {ex.Message}");
            throw;   // 交给全局处理器，保留堆栈
        }
    }
}

class PaymentException : Exception
{
    public bool IsTransient { get; }

    public PaymentException(string message, bool isTransient, Exception? inner = null)
        : base(message, inner)
    {
        IsTransient = isTransient;
    }
}

class FlakyPaymentClient
{
    private int _calls;

    public string Charge(string orderId, decimal amount)
    {
        _calls++;
        if (_calls == 1)
            throw new PaymentException("网关超时", isTransient: true, inner: new TimeoutException("gateway timeout"));
        if (_calls == 2)
            throw new PaymentException("网关限流 429", isTransient: true);
        if (_calls == 3)
            throw new PaymentException("卡号被冻结", isTransient: false);

        return $"RCPT-{orderId}-{amount}";
    }
}`

const retryOutput = `$ dotnet run
[重试] 第 1 次失败: 网关超时
[重试] 第 2 次失败: 网关限流 429
[放弃] 第 3 次失败: 卡号被冻结
[全局处理器] 最终失败: 卡号被冻结，内部原因: null`

const flowAntiPatternCode = `using System;

// ❌ 反模式：用异常做正常分支
static bool IsValidAge_Bad(string input)
{
    try
    {
        int age = int.Parse(input);
        return age is >= 0 and <= 150;
    }
    catch (FormatException)
    {
        return false;   // 用户输错是常态，每次都抛异常太贵
    }
}

// ✅ 正确：预期内的失败走返回值
static bool IsValidAge_Good(string input)
{
    return int.TryParse(input, out int age) && age is >= 0 and <= 150;
}

Console.WriteLine(IsValidAge_Bad("abc"));
Console.WriteLine(IsValidAge_Good("abc"));

// ❌ 反模式：用异常提前跳出循环
var numbers = new[] { 1, 2, 0, 4 };
try
{
    foreach (int n in numbers)
    {
        if (n == 0) throw new InvalidOperationException("遇到 0 停止");
        Console.WriteLine($"处理 {n}");
    }
}
catch (InvalidOperationException)
{
    Console.WriteLine("循环被异常中断");
}

// ✅ 正确：用 break 表达正常控制流
foreach (int n in numbers)
{
    if (n == 0) break;
    Console.WriteLine($"处理 {n}");
}`

const flowAntiPatternOutput = `$ dotnet run
False
False
处理 1
处理 2
循环被异常中断
处理 1
处理 2`

const globalHandlerCode = `using System;

var middleware = new ExceptionMiddleware();
string[] requests =
{
    "GET /orders/1",
    "GET /orders/999",
    "POST /orders?qty=-1",
    "POST /pay?order=999",
    "GET /boom",
};

foreach (string req in requests)
{
    (int status, string body) = middleware.Invoke(req);
    Console.WriteLine($"{req} -> HTTP {status} {body}");
}

// 模拟 ASP.NET Core 的全局异常处理中间件
class ExceptionMiddleware
{
    private int _traceSeq;

    public (int Status, string Body) Invoke(string request)
    {
        try
        {
            Dispatch(request);
            return (200, "{\\"ok\\":true}");
        }
        catch (BusinessException ex)
        {
            // 业务异常：预期内，按自带状态码返回，日志级别不高
            return (ex.StatusCode, $"{{\\"code\\":\\"{ex.ErrorCode}\\",\\"message\\":\\"{ex.Message}\\"}}");
        }
        catch (Exception ex)
        {
            // 系统异常：完整记日志（含堆栈），响应只给 traceId，不泄露内部细节
            string traceId = $"trace-{++_traceSeq:0000}";
            Console.WriteLine($"  [ERROR] traceId={traceId} {ex.GetType().Name}: {ex.Message}");
            return (500, $"{{\\"code\\":\\"INTERNAL_ERROR\\",\\"message\\":\\"服务器繁忙，请稍后重试\\",\\"traceId\\":\\"{traceId}\\"}}");
        }
    }

    private static void Dispatch(string request)
    {
        if (request == "GET /orders/1")
            return;

        if (request == "GET /orders/999")
            throw new OrderNotFoundException("ORD-999");

        if (request == "POST /orders?qty=-1")
            throw new BusinessException("INVALID_QUANTITY", "数量必须大于 0", 400);

        if (request == "POST /pay?order=999")
            throw new InvalidOperationException("订单已取消，无法支付");   // 未分类异常 -> 500

        throw new InvalidOperationException("数据库连接失败");
    }
}

class BusinessException : Exception
{
    public string ErrorCode { get; }
    public int StatusCode { get; }

    public BusinessException(string errorCode, string message, int statusCode = 400, Exception? inner = null)
        : base(message, inner)
    {
        ErrorCode = errorCode;
        StatusCode = statusCode;
    }
}

class OrderNotFoundException : BusinessException
{
    public OrderNotFoundException(string orderId)
        : base("ORDER_NOT_FOUND", $"订单不存在: {orderId}", 404) { }
}`

const globalHandlerOutput = `$ dotnet run
GET /orders/1 -> HTTP 200 {"ok":true}
GET /orders/999 -> HTTP 404 {"code":"ORDER_NOT_FOUND","message":"订单不存在: ORD-999"}
POST /orders?qty=-1 -> HTTP 400 {"code":"INVALID_QUANTITY","message":"数量必须大于 0"}
  [ERROR] traceId=trace-0001 InvalidOperationException: 订单已取消，无法支付
POST /pay?order=999 -> HTTP 500 {"code":"INTERNAL_ERROR","message":"服务器繁忙，请稍后重试","traceId":"trace-0001"}
  [ERROR] traceId=trace-0002 InvalidOperationException: 数据库连接失败
GET /boom -> HTTP 500 {"code":"INTERNAL_ERROR","message":"服务器繁忙，请稍后重试","traceId":"trace-0002"}`
</script>

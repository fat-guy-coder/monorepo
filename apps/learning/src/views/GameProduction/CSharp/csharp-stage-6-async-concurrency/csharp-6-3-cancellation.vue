<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🚫 取消令牌 CancellationToken</h1>
          <p class="text-sm text-slate-500 mt-1">协作式取消 · CTS / Token · Register 回调 · CancelAfter 超时 · LinkedTokenSource · 异步传播与 ASP.NET / HttpClient</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第3节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 协作式取消原理 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么要取消：协作式取消原理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们学会了用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAny</code> 组合异步任务，也处理了异常。但还有一个现实问题：<strong>任务跑出去之后，如果用户不想等了怎么办？</strong>比如用户关闭了网页、点击了「取消下载」、请求已经超时、服务器要优雅停机。如果任由任务继续跑，就等于白烧 CPU、白占连接、白拖慢其他请求。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 的答案是 <strong>CancellationToken（取消令牌）</strong>，而且它贯彻的是<strong>协作式取消（cooperative cancellation）</strong>：取消不是由外部「强杀」线程，而是由控制方发出一个信号，执行方在<strong>安全点</strong>自己检查这个信号，发现已取消就主动停下、清理资源，再通过抛异常把「我被取消了」这件事向上报告。为什么不像老式 API 那样强杀？因为强杀线程可能让它正写到一半的文件、锁、数据库事务处于损坏状态。协作式取消保证任务只在它自己认为安全的地方退出。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">控制方（发信号的人）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code></td>
                <td class="px-4 py-2 border border-slate-200">决定什么时候取消：调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cancel()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter()</code>，并把自己的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Token</code> 发给执行方</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">执行方（听信号的人）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code></td>
                <td class="px-4 py-2 border border-slate-200">只读凭证：查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsCancellationRequested</code>、调 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThrowIfCancellationRequested()</code>、注册回调，把 token 继续传给下游 API</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>控制方创建一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>，把它的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Token</code> 交给异步方法。</li>
          <li>执行方在长循环或每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 之前检查 token（或直接把 token 传给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient</code> 等可取消 API）。</li>
          <li>控制方调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cancel()</code>：token 内部状态被置为「已取消」，所有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register</code> 的回调被触发。</li>
          <li>执行方在下一次检查点发现已取消，抛出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>，跳过后续逻辑。</li>
          <li>异常沿 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 链向上传播，调用方捕获后做清理 / 返回 499 / 记录日志；过程中 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 照常执行。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="cancelBasicCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="cancelBasicOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          协作式取消像餐厅里客人想退掉还没上的菜：客人不是冲进厨房把锅抢下来（强杀），而是告诉服务员「这道菜不要了」，服务员在传菜单/领班在出菜口挂上「取消」标记（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Cancel()</code>）；厨师每做完一步都会瞄一眼单子（安全点检查），发现取消就停手并把已经备好的料处理掉（清理），然后告诉前台「这单取消了」（抛异常）。如果某道菜已经下锅正在最后一步，厨师会在这一步做完后才停——这就是为什么取消是「协作」的：不检查标记的代码永远不会被取消。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这就是浏览器里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortController</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortSignal</code>！前端写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const c = new AbortController()</code>，把 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">c.signal</code> 传给 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch(url, { signal })</code>，需要取消时调 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">c.abort()</code>；在 Node 里还有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortSignal.timeout(ms)</code>。<br/>
          对应关系：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortController</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">CancellationTokenSource</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Token</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal.aborted</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IsCancellationRequested</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal.addEventListener("abort", fn)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">token.Register(fn)</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortError</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">OperationCanceledException</code>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里对应的就是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.Context</code>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx, cancel := context.WithCancel(context.Background())</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer cancel()</code>，把 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx</code> 作为函数第一个参数一路往下传；执行方用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">select { case &lt;-ctx.Done(): return ctx.Err() }</code> 检查，通过 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx.Err()</code> 区分 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.Canceled</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.DeadlineExceeded</code>。<br/>
          差异：Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Done()</code> 是一个 channel，可以被 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">select</code> 多路复用，也可以携带超时/截止时间（Deadline）和键值 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">WithValue</code>；C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CancellationToken</code> 只是一个轻量 struct，只管「取消」这一件事——超时要自己用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CancelAfter</code> 做，没有键值包。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 是<strong>值类型（struct）</strong>，可以随便复制、按值传递，复制出来的 token 共享同一个底层状态；它非常轻量，不会因为传来传去产生分配开销。<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code> 才是持有定时器、回调列表、状态机的「重」对象，通常只由创建它的一方持有并 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Dispose</code>。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>取消是协作式的，<strong>没检查 token 的代码不会被取消</strong>。另外从 .NET Core 起 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Abort()</code> 已不可用（调用会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">PlatformNotSupportedException</code>），不要指望强杀线程；也注意 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run(action, token)</code> 的 token 只决定「任务还没开始就取消」，<strong>不会打断已经在跑的委托</strong>——委托内部必须自己检查 token（下一节详细讲）。</p>
        </aside>
      </section>

      <!-- 2. CTS 与 CancellationToken 核心 API -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          CancellationTokenSource 与 CancellationToken
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者的分工可以用一句话记住：<strong>CTS 是开关，Token 是开关状态的只读观察窗</strong>。只有控制方应该拿到 CTS（能 Cancel），执行方只拿 Token（只能看、只能注册回调、只能把 token 传下去）。一旦 CTS.Cancel()，对应的 Token 就<strong>永久</strong>处于已取消状态——取消令牌是一次性的，没有「重置」API，想再来一次就新建一个 CTS。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200" rowspan="5"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Token</code></td>
                <td class="px-4 py-2 border border-slate-200">获取只读令牌，发给执行方</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cancel()</code></td>
                <td class="px-4 py-2 border border-slate-200">同步发出取消信号并执行回调；重复调用无副作用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAsync()</code></td>
                <td class="px-4 py-2 border border-slate-200">.NET 8+：异步执行回调，避免慢回调卡住调用线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter(ms / TimeSpan)</code></td>
                <td class="px-4 py-2 border border-slate-200">设定超时，到点自动 Cancel</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code></td>
                <td class="px-4 py-2 border border-slate-200">释放定时器与回调注册（用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 管理）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200" rowspan="6"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CanBeCanceled</code></td>
                <td class="px-4 py-2 border border-slate-200">这个 token 是否关联了一个 CTS（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">None</code> 为 false）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsCancellationRequested</code></td>
                <td class="px-4 py-2 border border-slate-200">是否已被请求取消，适合在循环里轮询</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThrowIfCancellationRequested()</code></td>
                <td class="px-4 py-2 border border-slate-200">已取消则抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>，否则什么都不做</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register(Action)</code></td>
                <td class="px-4 py-2 border border-slate-200">注册取消时的回调，返回可注销的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenRegistration</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitHandle</code></td>
                <td class="px-4 py-2 border border-slate-200">用于和旧式等待句柄互操作；异步代码里别用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken.None</code></td>
                <td class="px-4 py-2 border border-slate-200">永不取消的默认令牌，常用作参数默认值 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">= default</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="tokenCoreCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="tokenCoreOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>别把 CTS 传给执行方</strong>——它手里有开关，一不小心就会 Cancel 掉别人的任务；对外只暴露 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>。②<strong>CTS 用完要 Dispose</strong>：它可能持有 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancelAfter</code> 的定时器和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Register</code> 的回调链；释放后不要再对它调 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Cancel()</code>，也不要对已释放的 CTS 的 token 调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Register</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WaitHandle</code>，可能抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code>。③<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Cancel()</code> 之后状态不可逆，不存在「重新打开」。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>接收取消能力的 API 统一把 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken cancellationToken = default</code> 放在参数列表<strong>最后</strong>；不必为 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken.None</code> 判空（它是 struct），但可以用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">token.CanBeCanceled</code> 判断要不要注册回调/创建链接令牌。</p>
        </aside>
      </section>

      <!-- 3. ThrowIfCancellationRequested 与轮询 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          ThrowIfCancellationRequested 与轮询
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          执行方检查取消信号有两种姿势：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>抛异常式（推荐）</strong>：在安全点调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">token.ThrowIfCancellationRequested()</code>。一旦取消就抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>，自动跳出多层循环、跳过后续逻辑，最终让返回的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 进入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Canceled</code> 状态，调用方用统一的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (OperationCanceledException)</code> 处理即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>轮询式</strong>：循环条件里查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">token.IsCancellationRequested</code>，为 true 就 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">break</code> / 返回。适合「需要优雅收尾、保留部分结果、不想走异常路径」的场景，比如批处理任务把已完成进度写回磁盘再退出。缺点是每一层循环、每个调用栈都得手动传标志，容易漏。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键设计点是<strong>检查频率</strong>：每轮迭代都查当然可以，但对超紧的 CPU 循环，每百万次查一次足够及时，还能少一点额外读取；对于一个很耗时的同步操作（比如一次大排序、一次加密），可以拆成小块，在块与块之间检查。下面这个例子把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Timer</code> 当作「0.5 秒后按下取消」的控制端。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="pollingCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="pollingOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 方法里想「挂起等待」又不想 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> 占线程，用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay(Timeout.InfiniteTimeSpan, token)</code>——它会在取消时抛 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">TaskCanceledException</code> 醒来，且等待期间不占用任何线程。千万别用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">token.WaitHandle.WaitOne()</code> 或 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Monitor.Wait</code> 去等取消信号，那会把线程池线程堵死。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          轮询像你在 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">while</code> 循环里每步看一眼 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal.aborted</code> 再决定要不要继续；抛异常式则像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch</code> 内部检测到 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">abort</code> 后主动 reject 一个 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortError</code>，把控制权一口气交回给 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try/catch</code>。区别是 JS 里通常用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortError</code> 做 reject 原因，C# 用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">OperationCanceledException</code> 家族。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要在「检查」和「干活」之间放一个很长的不可中断步骤：比如先 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ThrowIfCancellationRequested()</code> 再执行一个 10 秒的同步计算，那取消要等 10 秒后才生效。把长步骤拆分，或把 token 传给下游真正支持取消的 API（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Delay(ms, token)</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">stream.ReadAsync(buffer, token)</code> 等）；同时要注意检查点是否落在「数据半写」的位置，避免取消导致状态不一致——清理逻辑放进 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> 或用事务回滚。</p>
        </aside>
      </section>

      <!-- 4. Register 回调与 CancelAfter -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Register 回调与 CancelAfter 超时
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有时候执行方不是「循环里检查」，而是「正在等某个外部资源」，需要一个<strong>推送式通知</strong>：一旦取消，立刻执行一段清理/唤醒逻辑。这就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">token.Register(callback)</code> 的用途——它返回一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenRegistration</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 后该回调会被注销（不再触发）。如果注册时 token 已经被取消，回调会<strong>立即同步执行</strong>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register(Action callback)</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register(Action&lt;object?&gt; callback, object? state)</code>：回调在调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cancel()</code> 的那个线程上<strong>同步</strong>执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter(int millisecondsDelay)</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter(TimeSpan delay)</code>：内部启动定时器，到点自动 Cancel；再次调用会重置计时；传 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Timeout.InfiniteTimeSpan</code> 取消定时；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new CancellationTokenSource(TimeSpan)</code> 构造函数等价于「创建 + CancelAfter」。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="registerCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="registerOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">token.Register(fn)</code> 就像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal.addEventListener("abort", fn)</code>，而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">registration.Dispose()</code> 就像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal.removeEventListener("abort", fn)</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">cts.CancelAfter(1000)</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortSignal.timeout(1000)</code>。区别：浏览器里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">abort</code> 事件监听器抛错通常被浏览器吞掉/报 uncaught，C# 的回调抛异常会被 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Cancel()</code> 收集并统一抛 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AggregateException</code>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.WithTimeout(ctx, 2*time.Second)</code> 等价于 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">new CancellationTokenSource(TimeSpan.FromSeconds(2))</code>；Go 必须有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer cancel()</code> 释放定时器，C# 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">using var cts</code>。想监听 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx.Done()</code> 又不阻塞，Go 起一个 goroutine <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go func(){ &lt;-ctx.Done(); cleanup() }()</code>，C# 则用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">token.Register(cleanup)</code>，省掉一个 goroutine。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①回调是<strong>同步</strong>跑的：如果你在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Register</code> 里写耗时逻辑，会拖慢调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Cancel()</code> 的线程；.NET 8+ 可用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await cts.CancelAsync()</code> 让回调异步执行。②<strong>不要写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async void</code> 回调</strong>——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Register(async () =&gt; ...)</code> 会变成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async void</code>，异常没人接、取消也不等它完成；需要异步收尾就注册一个同步回调去触发信号，或改为显式等待任务。③回调里抛异常会让 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Cancel()</code> 抛出 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AggregateException</code>（若 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Cancel()</code> 在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancelAfter</code> 的定时线程触发，则可能直接成为未处理异常），所以回调里务必自己 try/catch。④<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancelAfter</code> 传负数（除 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">-1</code> 外）会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ArgumentOutOfRangeException</code>；及时 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dispose</code> CTS 释放内部定时器。</p>
        </aside>
      </section>

      <!-- 5. 链接令牌 CreateLinkedTokenSource -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          链接令牌 CreateLinkedTokenSource
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实业务几乎从来不止一个取消源：一个请求既要响应<strong>用户主动取消</strong>（关闭页面、点停止按钮），又要响应<strong>整体超时</strong>；一个后台任务既要响应<strong>程序停机</strong>，又要响应<strong>单次操作超时</strong>。如果只能传一个 token 就头疼了。解决办法是用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource.CreateLinkedTokenSource(tokenA, tokenB)</code> 把多个 token「并联」成一个新的 token：<strong>任意一个父令牌取消，链接令牌立即一起取消</strong>；而取消链接 CTS 本身不会反向取消父令牌。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>旧重载：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateLinkedTokenSource(CancellationToken token1, CancellationToken token2)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>新重载：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateLinkedTokenSource(params ReadOnlySpan&lt;CancellationToken&gt; tokens)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">params CancellationToken[]</code>，可以链接任意多个。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>约束：传入的每个 token 都必须 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CanBeCanceled == true</code>，传 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken.None</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">default</code> 会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>被链接的 CTS 必须 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose</code>：它在内部向每个父 token 注册了回调，不释放会让父 token 一直持有你，造成生命周期延长/内存泄漏。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="linkedCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="linkedOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          链接令牌像工厂里的<strong>串联急停按钮</strong>：车间有「用户总控停止按钮」和「超时定时器」两个急停开关串联在同一条控制回路上，只要任意一个被按下，机器就停（链接令牌取消）；但你在中间接线盒里按继电器（取消 linkedCts）并不会让源头那两个按钮「弹起来」（不会反向取消父令牌）。用完后要把接线盒拆掉（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Dispose</code>），否则两个应急开关永远拖着一根线。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这正好解释 Go 里为什么是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.WithTimeout(parentCtx, 2*time.Second)</code> 而不是凭空造一个超时 ctx——<strong>子 ctx 会自动继承父 ctx 的取消</strong>，父取消子也取消，父没取消就到 2 秒后由定时器取消。C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CreateLinkedTokenSource(parentToken, timeoutToken)</code> 就是同一套语义的手动版本；Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer cancel()</code> ≈ C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">using var linkedCts</code>。差别是 Go 把父/超时/截止时间封装在一个 Context 里，C# 需要你显式链接。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>「调用方传进来的 token + 本次操作的超时」是最常见的组合：<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(5));</code> + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">using var linked = CancellationTokenSource.CreateLinkedTokenSource(callerToken, timeoutCts.Token);</code>，然后把 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">linked.Token</code> 传给内部调用；如果 callerToken 本身可能不可取消（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CanBeCanceled == false</code>），先判断再决定是否链接，或只把 timeout token 传下去。</p>
        </aside>
      </section>

      <!-- 6. 异步方法中的取消与异常 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          把 token 传播到 async 方法 &amp; 取消异常家族
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异步代码里取消的黄金法则是：<strong>token 要一路透传</strong>。你的方法接收 token，也必须把 token 传给每一个能接收它的下游等待：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(ms, token)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient.GetAsync(url, token)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stream.ReadAsync(buffer, token)</code>、EF Core 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToListAsync(token)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ChannelReader.ReadAsync(token)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim.WaitAsync(token)</code>……漏传一个，取消就会被最慢的那一步卡住。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关于取消异常家族，先理清继承关系：<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> 是基类，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code> 继承自它</strong>。手动调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThrowIfCancellationRequested()</code> 抛的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>；而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 一个已被取消的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code>（比如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(1000, token)</code> 被取消）时，抛出来的通常是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code>。所以捕获时应该写基类 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>，并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 过滤确认「是我们自己的 token 取消的」，避免误吞别处抛出的取消异常。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">抛出的异常</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Task 状态</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">token.ThrowIfCancellationRequested()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code></td>
                <td class="px-4 py-2 border border-slate-200">若 token 与任务关联 → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Canceled</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(ms, token)</code> 被取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Canceled</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run(action, token)</code> 在排队阶段被取消</td>
                <td class="px-4 py-2 border border-slate-200">await 时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Canceled</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">已开始的委托内部检查失败</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>（如果异常里的 token 与任务 token 一致则任务变 Canceled，否则 Faulted）</td>
                <td class="px-4 py-2 border border-slate-200">取决于异常携带的 token</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">对已取消任务调 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">task.Wait()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code>（内部包 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code>）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Canceled</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="asyncCancelCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="asyncCancelOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          前端 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch(url, { signal })</code> 被 abort 时，Promise 不是 resolve 一个空值，而是 reject 一个 name 为 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortError</code> 的 DOMException——调用方必须显式识别「这是取消，不是网络错误」，否则容易把取消显示成「请求失败」。C# 同理：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">OperationCanceledException</code> 不是业务失败，UI/接口层通常要把它映射成「操作已取消」或 HTTP 499，而不是 500。<br/>
          另外 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.Run(fn, signal)</code> 在 JS 里根本没有对应物——因为 JS 单线程没有「抢占」概念，只有显式检查 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">signal.aborted</code>；C# 虽然有多线程，但取消语义同样是「显式检查」，不能靠 token 自己打断代码。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 惯例是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func Query(ctx context.Context, id int) error</code>——<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx</code> 放<strong>第一个参数</strong>，返回值里带回 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">err</code>；C# 惯例是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task&lt;T&gt; QueryAsync(int id, CancellationToken cancellationToken = default)</code>——token 放<strong>最后一个可选参数</strong>，取消通过异常表达。Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">select { case &lt;-ctx.Done(): return ctx.Err() }</code> 是显式分支，C# 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ThrowIfCancellationRequested()</code> / 把 token 传给 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Delay</code> 是隐式抛出；Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.Is(err, context.Canceled)</code> 对应 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">catch (OperationCanceledException) when (token.IsCancellationRequested)</code>。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run(work, token)</code> 的 token <strong>只管排队</strong>：委托一旦开始跑，取消 token 不会让它停下，必须在委托内部检查或把 token 传给内部的可取消 API（正确写法是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run(async () =&gt; await Task.Delay(1000, cts.Token), cts.Token)</code>）。②不要写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (Exception) { return null; }</code> 式吞掉取消异常，否则上层以为任务正常完成、统计口径全错。③在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 方法里不要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> 代替 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay</code>：前者阻塞线程且不接收 token。</p>
        </aside>
      </section>

      <!-- 7. 实战：HttpClient 与 ASP.NET Core -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：HttpClient 与 ASP.NET Core 中的取消
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          取消令牌在真实后端里有两处最高频的落点：<strong>服务端</strong>和<strong>出站 HTTP 调用</strong>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ASP.NET Core</strong>：每个请求都有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpContext.RequestAborted</code>，它是客户端断开连接 / 请求中止时触发的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code>。Minimal API 可以直接在处理器参数里声明 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken ct</code>，框架会自动绑定到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RequestAborted</code>；Controller 里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpContext.RequestAborted</code> 或方法参数。把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ct</code> 传给数据库查询和下游 HttpClient，客户端一走，服务端立刻停掉无意义的工作。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>HttpClient</strong>：所有异步方法都有带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 的重载。客户端自带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Timeout</code>（默认 100 秒），超时后抛出的也是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code>，所以必须用内层异常区分：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ex.InnerException is TimeoutException</code> 说明是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient.Timeout</code> 触发，否则多半是调用方 token 取消。</span></li>
        </ul>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">示例 A：ASP.NET Core 最小 API 响应客户端断开</h3>
        <div class="mb-4">
          <Code language="csharp" :code="aspnetCode" title="Program.cs (ASP.NET Core)" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="aspnetOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">示例 B：HttpClient 使用本次调用的超时令牌</h3>
        <div class="mb-4">
          <Code language="csharp" :code="httpClientCode" title="Program.cs (HttpClient)" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="httpClientOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>ASP.NET Core 里处理器参数的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 只在「客户端断开 / 请求中止」时取消，服务端停机时也会触发。如果你做的是「发个短信 / 写审计日志」这种<strong>希望客户端断开后也继续完成</strong>的任务，不要直接传 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">RequestAborted</code>；应改用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IHostApplicationLifetime.ApplicationStopping</code> 或自己创建的 token（并交由后台队列可靠执行）。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>不要一看到 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TaskCanceledException</code> 就喊「取消」</strong>：HttpClient 的超时抛的也是它，排查时先看 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ex.InnerException is TimeoutException</code> 以及 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ex.CancellationToken.IsCancellationRequested</code>。②给每个请求单独设超时优先用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource.CancelAfter</code> + 链接令牌，而不是反复改 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HttpClient.Timeout</code>（它是实例级全局设置，会影响该实例上的所有请求；一个 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HttpClient</code> 应复用而不是每请求 new）。③ASP.NET Core 里不要在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch</code> 中吞掉取消后还继续用已中止的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HttpContext</code> 写响应，连接已断时写入会失败或被忽略。</p>
        </aside>
      </section>

      <!-- 8. 与 Go context.Context 对比 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          与 Go context.Context 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果你的后端经验来自 Go，把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.Context</code> 这套心智模型平移过来会非常顺，但也要注意两边的边界差异。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">手动取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.WithCancel(parent)</code> → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">cancel()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new CancellationTokenSource()</code> → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">cts.Cancel()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">超时 / 截止时间</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithTimeout</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithDeadline</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ctx.Deadline()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new CTS(TimeSpan)</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter</code>；没有 Deadline 属性</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">继承父取消</td>
                <td class="px-4 py-2 border border-slate-200">子 ctx 自动随父 ctx 取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateLinkedTokenSource(parent, other)</code> 手动链接</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">检查取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">select { &lt;-ctx.Done(): ... }</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ctx.Err()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsCancellationRequested</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThrowIfCancellationRequested()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">取消的表达</td>
                <td class="px-4 py-2 border border-slate-200">返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">error</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.Canceled</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DeadlineExceeded</code>）</td>
                <td class="px-4 py-2 border border-slate-200">抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> 家族，任务状态 Canceled</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">携带键值</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.WithValue</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ctx.Value(key)</code></td>
                <td class="px-4 py-2 border border-slate-200">无直接对应：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsyncLocal&lt;T&gt;</code> / DI 作用域 / 显式参数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">参数位置与清理</td>
                <td class="px-4 py-2 border border-slate-200">第一个参数 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ctx</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">defer cancel()</code></td>
                <td class="px-4 py-2 border border-slate-200">最后一个可选参数 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using var cts</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">同一段逻辑：Go 版</h3>
        <div class="mb-4">
          <Code language="go" :code="goContextCode" title="main.go" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="goContextOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">同一段逻辑：C# 版</h3>
        <div class="mb-4">
          <Code language="csharp" :code="csharpContextCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="csharpContextOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          把两边放在一起看就明白：Go 把「取消 + 超时 + 截止时间 + 键值」打包进一个接口类型的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Context</code>，用 channel 表达「信号已发出」；C# 故意拆开——<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CTS</code> 管状态，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Token</code> 是只读视图，超时是 CTS 的能力，超时和父取消的合并要靠链接令牌，异常体系负责通知。Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx.Err() == context.DeadlineExceeded</code> 与 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.Canceled</code> 分得清清楚楚；C# 里两种原因都抛 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">OperationCanceledException</code> 家族，想知道「是超时还是用户取消」得自己看是哪个 token 被取消了（比如 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">timeoutCts.IsCancellationRequested</code>）。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用一段对照代码把最常见的坑串起来：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 的 token 不打断委托、吞掉取消异常、以及正确的处理姿势。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakesCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="mistakesOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">方法接收了 token 却不传给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code> / SDK 调用</td>
                <td class="px-4 py-2 border border-slate-200">取消要等最慢一步自然结束才生效</td>
                <td class="px-4 py-2 border border-slate-200">每一个可取消 API 都带上 token</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run(work, token)</code> 就以为能停掉已开始的任务</td>
                <td class="px-4 py-2 border border-slate-200">CPU 计算照跑完，cancel 形同虚设</td>
                <td class="px-4 py-2 border border-slate-200">委托内部循环检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">token.ThrowIfCancellationRequested()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (OperationCanceledException) {}</code> 空吞</td>
                <td class="px-4 py-2 border border-slate-200">上层把取消当成功，数据不完整却无感知</td>
                <td class="px-4 py-2 border border-slate-200">捕获后记录并重抛，或用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 过滤出自己关心的取消</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">把 CTS 当参数传给被调方</td>
                <td class="px-4 py-2 border border-slate-200">被调方可以 Cancel 掉调用方的整个流程</td>
                <td class="px-4 py-2 border border-slate-200">只传 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">创建 CTS / linked CTS 不 Dispose</td>
                <td class="px-4 py-2 border border-slate-200">定时器与父 token 的回调注册泄漏</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using var</code> 包裹，生命周期与操作一致</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register</code> 里写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void</code> 或抛异常</td>
                <td class="px-4 py-2 border border-slate-200">异常逃逸 / Cancel 抛 AggregateException / 异步清理没人等</td>
                <td class="px-4 py-2 border border-slate-200">回调保持同步且带 try/catch；需要异步用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAsync()</code> 或显式任务</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitHandle</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> 等待取消</td>
                <td class="px-4 py-2 border border-slate-200">阻塞线程池线程，高并发下线程饥饿</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(Timeout.InfiniteTimeSpan, token)</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把取消当成 API 契约的一部分来设计：①任何可能耗时（&gt; 几十毫秒）或涉及 I/O 的公开方法都接收 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken cancellationToken = default</code>；②只暴露 Token，CTS 留在创建者手里并用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 管理；③「本次操作超时」用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancelAfter</code> + 链接令牌，而不是改全局超时；④取消后要做的清理放 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> / <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">using</code>，不要依赖 catch 里手写；⑤最外层（API 层 / UI 层）统一把取消映射成明确的结果（如 499、用户提示「已取消」），而不是 500 错误。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>测试取消逻辑时可以用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">new CancellationToken(true)</code> 拿一个「生来就已取消」的 token 来验证方法是否立刻响应；或者用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancelAfter(1)</code> 模拟超时。即使测试时不需要取消，也别把方法的 token 参数删掉——调用方总是在某个时刻需要的。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>协作式取消</strong>：外部只发信号，执行方在安全点主动检查并停止；不会强杀线程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CTS 是开关，Token 是只读凭证</strong>：CTS 留在控制方并 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 释放，Token 作为最后一个可选参数一路透传。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>检查取消两种方式</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThrowIfCancellationRequested()</code> 抛异常走统一处理；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsCancellationRequested</code> 适合优雅退出保留进度。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Register 与 CancelAfter</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Register</code> 同步推送清理通知（返回可注销对象），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter</code> 做超时，CTS 构造时也能直接传时间。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>链接令牌</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateLinkedTokenSource</code> 合并多个取消源（如「用户取消 + 超时」），记得 Dispose；父令牌不能是不可取消的 None。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常家族</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code> 继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>；await 取消的任务通常抛前者，捕获时写基类并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 过滤，别吞异常。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>实战落点</strong>：ASP.NET Core 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RequestAborted</code>（Minimal API 自动绑定 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 参数）；HttpClient 传给每个请求，并区分 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient.Timeout</code> 引发的 TaskCanceledException。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对标 Go</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.Context</code> ≈ CTS + Token + 超时 + 链接，但 Go 用 channel 与 error 值表达、C# 用 Token 状态 + 异常；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithTimeout(parent)</code> 的父子继承正好对应 C# 的链接令牌。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 记住这一句：</strong>Token 是「一路传下去的只读信号」，CTS 是「谁创建谁负责、用完就 Dispose 的开关」；每个耗时操作都问自己一句——「用户取消了，我多久能停下来并干净地收尾？」</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-6-2-task-combinators'" text="← 上一节：Task 组合与异常处理" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-6-4-threads-threadpool'" text="下一节：线程与线程池 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "协作式取消原理" },
  { id: "sec-2", name: "CTS 与 CancellationToken" },
  { id: "sec-3", name: "ThrowIfCancellationRequested 与轮询" },
  { id: "sec-4", name: "Register 回调与 CancelAfter" },
  { id: "sec-5", name: "链接令牌 CreateLinkedTokenSource" },
  { id: "sec-6", name: "异步传播与取消异常" },
  { id: "sec-7", name: "实战：HttpClient 与 ASP.NET Core" },
  { id: "sec-8", name: "与 Go context.Context 对比" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const cancelBasicCode = `using System;
using System.Threading;
using System.Threading.Tasks;

// 1. 控制方：创建「取消开关」
using var cts = new CancellationTokenSource();
CancellationToken token = cts.Token;

// 2. 模拟另一个角色：1 秒后按下取消按钮
_ = Task.Run(async () =>
{
    await Task.Delay(1000);
    Console.WriteLine("[控制方] 1 秒到了，调用 Cancel()");
    cts.Cancel();
});

// 3. 执行方：每次迭代都在安全点检查，并把 token 传给可取消 API
try
{
    int i = 0;
    while (true)
    {
        token.ThrowIfCancellationRequested();   // 已取消就抛 OperationCanceledException
        Console.WriteLine($"执行方: 处理第 {++i} 项");
        await Task.Delay(400, token);           // 等待期间取消会立刻醒来
    }
}
catch (OperationCanceledException)
{
    Console.WriteLine("[主线程] 捕获到取消异常，清理资源并退出");
}

Console.WriteLine("程序结束，没有残留任务");`

const cancelBasicOutput = `$ dotnet run
执行方: 处理第 1 项
执行方: 处理第 2 项
执行方: 处理第 3 项
[控制方] 1 秒到了，调用 Cancel()
[主线程] 捕获到取消异常，清理资源并退出
程序结束，没有残留任务`

const tokenCoreCode = `using System;
using System.Threading;

// CancellationToken.None：永不取消的默认令牌
CancellationToken none = CancellationToken.None;
Console.WriteLine($"None.CanBeCanceled = {none.CanBeCanceled}");                    // False
Console.WriteLine($"None.IsCancellationRequested = {none.IsCancellationRequested}"); // False

using var cts = new CancellationTokenSource();
CancellationToken token = cts.Token;

Console.WriteLine($"初始 CanBeCanceled = {token.CanBeCanceled}");                    // True
Console.WriteLine($"初始 IsCancellationRequested = {token.IsCancellationRequested}"); // False

cts.Cancel();   // 一旦取消，永久保持已取消状态

Console.WriteLine($"取消后 IsCancellationRequested = {token.IsCancellationRequested}"); // True
Console.WriteLine($"取消后 CanBeCanceled = {token.CanBeCanceled}");                    // True

// 重复 Cancel 不会抛异常，只是再次通知（回调不会重复执行）
cts.Cancel();
Console.WriteLine("第二次 Cancel 无异常");

// 在已取消的 token 上调用 ThrowIfCancellationRequested 会立刻抛异常
try
{
    token.ThrowIfCancellationRequested();
}
catch (OperationCanceledException ex)
{
    Console.WriteLine($"异常类型: {ex.GetType().Name}");                        // OperationCanceledException
    Console.WriteLine($"异常携带的 token 与源一致: {ex.CancellationToken == token}"); // True
}

// 也可以直接构造一个「生来就已取消」的 token（不经过 CTS）
var preCanceled = new CancellationToken(canceled: true);
Console.WriteLine($"Token(true) 生来就是已取消: {preCanceled.IsCancellationRequested}"); // True`

const tokenCoreOutput = `$ dotnet run
None.CanBeCanceled = False
None.IsCancellationRequested = False
初始 CanBeCanceled = True
初始 IsCancellationRequested = False
取消后 IsCancellationRequested = True
取消后 CanBeCanceled = True
第二次 Cancel 无异常
异常类型: OperationCanceledException
异常携带的 token 与源一致: True
Token(true) 生来就是已取消: True`

const pollingCode = `using System;
using System.Threading;

using var cts = new CancellationTokenSource();
// 用 Timer 模拟 0.5 秒后用户按下「停止」
using Timer timer = new(_ => cts.Cancel(), null, 500, Timeout.Infinite);

long checksum = 0;
try
{
    for (long i = 0; ; i++)
    {
        // 只在每 10 万次迭代检查一次，降低检查开销
        if (i % 100_000 == 0)
            cts.Token.ThrowIfCancellationRequested();

        checksum += i % 13;
    }
}
catch (OperationCanceledException)
{
    Console.WriteLine("[主线程] 在安全点退出，中间结果可保存或丢弃");
}
finally
{
    Console.WriteLine("[finally] 释放资源，无论是否取消都会执行");
}`

const pollingOutput = `$ dotnet run
[主线程] 在安全点退出，中间结果可保存或丢弃
[finally] 释放资源，无论是否取消都会执行`

const registerCode = `using System;
using System.Threading;
using System.Threading.Tasks;

// ---------- 第一部分：Register 回调 ----------
using var cts = new CancellationTokenSource();
CancellationToken token = cts.Token;

IDisposable reg1 = token.Register(() => Console.WriteLine("[回调1] 释放数据库连接"));
IDisposable reg2 = token.Register(() => Console.WriteLine("[回调2] 写入取消日志"));

reg2.Dispose();   // 注销第二个回调：处理完就不再需要它了

// ---------- 第二部分：CancelAfter 超时 ----------
cts.CancelAfter(TimeSpan.FromSeconds(1));   // 1 秒后自动调用 Cancel()
Console.WriteLine("开始工作，1 秒后自动超时...");

try
{
    await Task.Delay(TimeSpan.FromSeconds(10), token);
}
catch (OperationCanceledException)
{
    Console.WriteLine($"[主线程] 捕获取消异常，IsCancellationRequested = {token.IsCancellationRequested}");
}
finally
{
    reg1.Dispose();   // 注销剩余回调，避免长期持有引用
}

// ---------- 第三部分：轮询 + 超时（不抛异常） ----------
using var cts2 = new CancellationTokenSource();
cts2.CancelAfter(700);
CancellationToken t2 = cts2.Token;

int ticks = 0;
while (!t2.IsCancellationRequested)
{
    ticks++;
    Console.WriteLine($"tick {ticks}");
    Thread.Sleep(200);   // 真实异步代码应改为 await Task.Delay(200, t2)
}
Console.WriteLine($"超时退出，共 {ticks} 个 tick");`

const registerOutput = `$ dotnet run
开始工作，1 秒后自动超时...
[回调1] 释放数据库连接
[主线程] 捕获取消异常，IsCancellationRequested = True
tick 1
tick 2
tick 3
tick 4
超时退出，共 4 个 tick`

const linkedCode = `using System;
using System.Threading;
using System.Threading.Tasks;

// 场景：用户随时可能点「停止」，同时本次操作最多允许 2 秒
using var userCts = new CancellationTokenSource();
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(2));
using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(userCts.Token, timeoutCts.Token);
CancellationToken token = linkedCts.Token;

Console.WriteLine($"链接后 CanBeCanceled = {token.CanBeCanceled}");   // True

// 1 秒后模拟用户点击「停止」
_ = Task.Run(async () =>
{
    await Task.Delay(1000);
    Console.WriteLine("[用户] 点击停止 -> userCts.Cancel()");
    userCts.Cancel();
});

try
{
    await Task.Delay(TimeSpan.FromSeconds(10), token);
}
catch (OperationCanceledException)
{
    string reason = userCts.IsCancellationRequested ? "用户主动取消" : "总体超时";
    Console.WriteLine($"[任务] 被取消，原因：{reason}");
}

Console.WriteLine($"linked 已取消: {linkedCts.IsCancellationRequested}，timeoutCts 已取消: {timeoutCts.IsCancellationRequested}");

// 反向验证：取消 linkedCts 不会取消父令牌
using var parentCts = new CancellationTokenSource();
using var linked2 = CancellationTokenSource.CreateLinkedTokenSource(parentCts.Token, timeoutCts.Token);
linked2.Cancel();
Console.WriteLine($"取消 linked2 后 parentCts 仍取消? {parentCts.IsCancellationRequested}");`

const linkedOutput = `$ dotnet run
链接后 CanBeCanceled = True
[用户] 点击停止 -> userCts.Cancel()
[任务] 被取消，原因：用户主动取消
linked 已取消: True，timeoutCts 已取消: False
取消 linked2 后 parentCts 仍取消? False`

const asyncCancelCode = `using System;
using System.Threading;
using System.Threading.Tasks;

async Task<int> SumAsync(int count, CancellationToken ct)
{
    int sum = 0;
    for (int i = 1; i <= count; i++)
    {
        ct.ThrowIfCancellationRequested();   // 1. 同步循环里主动检查
        await Task.Delay(150, ct);          // 2. 异步等待也接收 token
        sum += i;
        Console.WriteLine($"  [任务] 完成第 {i} 项，当前和 = {sum}");
    }
    return sum;
}

Console.WriteLine("开始计算...");
using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(350));

try
{
    int result = await SumAsync(100, cts.Token);
    Console.WriteLine($"计算完成: {result}");
}
catch (OperationCanceledException ex)
{
    // TaskCanceledException 继承自 OperationCanceledException，这里用基类接住
    Console.WriteLine($"捕获取消异常: {ex.GetType().Name}");
    Console.WriteLine($"是 TaskCanceledException 吗? {ex is TaskCanceledException}");
    Console.WriteLine($"是我们自己的 token 取消的吗? {ex.CancellationToken == cts.Token}");
    Console.WriteLine($"IsCancellationRequested = {cts.Token.IsCancellationRequested}");
}

// 带过滤条件的捕获：只处理本次操作 token 引发的取消
using var cts2 = new CancellationTokenSource(TimeSpan.FromMilliseconds(50));
try
{
    await Task.Delay(1000, cts2.Token);
}
catch (OperationCanceledException ex) when (ex.CancellationToken == cts2.Token)
{
    Console.WriteLine($"when 过滤命中，安全地处理取消: {ex.GetType().Name}");
}`

const asyncCancelOutput = `$ dotnet run
开始计算...
  [任务] 完成第 1 项，当前和 = 1
  [任务] 完成第 2 项，当前和 = 3
捕获取消异常: TaskCanceledException
是 TaskCanceledException 吗? True
是我们自己的 token 取消的吗? True
IsCancellationRequested = True
when 过滤命中，安全地处理取消: TaskCanceledException`

const aspnetCode = `// Program.cs —— ASP.NET Core Web 项目（dotnet new web）
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/slow", async (CancellationToken ct) =>   // 自动绑定到 HttpContext.RequestAborted
{
    try
    {
        // 客户端断开连接时，ct 会取消，Task.Delay 立刻抛出
        await Task.Delay(TimeSpan.FromSeconds(10), ct);
        return Results.Ok(new { message = "完成" });
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine("[服务端] 客户端断开 -> RequestAborted 触发 -> 停止无意义的工作");
        return Results.StatusCode(499);   // Client Closed Request（连接已断，响应通常写不回去）
    }
});

app.Run();`

const aspnetOutput = `$ dotnet run
Now listening on: http://localhost:5000
$ curl -m 1 http://localhost:5000/slow
curl: (28) Operation timed out after 1002 milliseconds with 0 bytes received
[服务端] 客户端断开 -> RequestAborted 触发 -> 停止无意义的工作`

const httpClientCode = `using System;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

using var http = new HttpClient
{
    // 实例级全局超时：作用于这个 HttpClient 上的每一次请求
    Timeout = TimeSpan.FromSeconds(5),
};

// 本次调用单独的超时：0.5 秒（用链接令牌也能同时响应调用方的 token）
using var callCts = new CancellationTokenSource(TimeSpan.FromMilliseconds(500));

try
{
    string body = await http.GetStringAsync("https://httpbin.org/delay/3", callCts.Token);
    Console.WriteLine($"收到 {body.Length} 个字符");
}
catch (OperationCanceledException) when (callCts.IsCancellationRequested)
{
    Console.WriteLine("本次调用自己的超时（callCts）触发了");
}
catch (TaskCanceledException ex) when (ex.InnerException is TimeoutException)
{
    // HttpClient.Timeout 到点时，.NET 5+ 会抛 TaskCanceledException，内层是 TimeoutException
    Console.WriteLine($"HttpClient.Timeout 触发的超时: {ex.InnerException.Message}");
}`

const httpClientOutput = `$ dotnet run
本次调用自己的超时（callCts）触发了`

const goContextCode = `package main

import (
    "context"
    "fmt"
    "time"
)

func work(ctx context.Context) error {
    for i := 1; i <= 10; i++ {
        select {
        case <-ctx.Done():
            return ctx.Err() // context deadline exceeded / context canceled
        case <-time.After(350 * time.Millisecond):
            fmt.Printf("完成第 %d 项\\n", i)
        }
    }
    return nil
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 1*time.Second)
    defer cancel() // 释放定时器等资源

    if err := work(ctx); err != nil {
        fmt.Println("任务结束:", err)
    }
}`

const goContextOutput = `$ go run .
完成第 1 项
完成第 2 项
任务结束: context deadline exceeded`

const csharpContextCode = `using System;
using System.Threading;
using System.Threading.Tasks;

async Task WorkAsync(CancellationToken ct)
{
    for (int i = 1; i <= 10; i++)
    {
        // await Task.Delay(350, ct) 同时承担了「等 350ms」和「监听取消」两件事
        await Task.Delay(350, ct);
        Console.WriteLine($"完成第 {i} 项");
    }
}

// 等价于 context.WithTimeout(context.Background(), 1*time.Second)
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(1));
try
{
    await WorkAsync(cts.Token);   // token 像 ctx 一样一路传下去
}
catch (OperationCanceledException ex)
{
    Console.WriteLine($"任务结束: {ex.GetType().Name}");
}`

const csharpContextOutput = `$ dotnet run
完成第 1 项
完成第 2 项
任务结束: TaskCanceledException`

const mistakesCode = `using System;
using System.Threading;
using System.Threading.Tasks;

// ❌ 错误 1：Task.Run 传了 token，但委托内部从不检查 —— Cancel 后仍会跑完
using (var cts = new CancellationTokenSource())
{
    Task t = Task.Run(() =>
    {
        Thread.Sleep(1000);   // token 没传进来，取消无法打断它
        Console.WriteLine("❌ 委托内部没有检查 token，Cancel 后依然执行完毕");
    }, cts.Token);

    cts.CancelAfter(100);
    await t;   // 任务正常完成，不会抛取消异常
}

// ✅ 正确：把 token 传进委托内部，并传给可取消 API
using (var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(100)))
{
    try
    {
        await Task.Run(async () =>
        {
            await Task.Delay(1000, cts.Token);
            Console.WriteLine("这行不会执行");
        }, cts.Token);
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine("✅ 正确：任务在约 100ms 后以 Canceled 状态结束");
    }
}

// ❌ 错误 2：吞掉取消异常，调用方以为成功了
try
{
    await Task.Delay(50, new CancellationToken(true));
}
catch (OperationCanceledException)
{
    // 什么都不做：调用方拿不到取消信号
}

// ✅ 正确：只在能处理时捕获，并明确记录 / 转换为取消结果
try
{
    await Task.Delay(50, new CancellationToken(true));
}
catch (OperationCanceledException ex) when (ex.CancellationToken.IsCancellationRequested)
{
    Console.WriteLine($"✅ 明确记录并处理取消: {ex.GetType().Name}");
}`

const mistakesOutput = `$ dotnet run
❌ 委托内部没有检查 token，Cancel 后依然执行完毕
✅ 正确：任务在约 100ms 后以 Canceled 状态结束
✅ 明确记录并处理取消: TaskCanceledException`
</script>

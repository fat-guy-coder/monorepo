<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 Task 组合与异常处理</h1>
          <p class="text-sm text-slate-500 mt-1">Task.WhenAll · Task.WhenAny · Task.Delay/Run · AggregateException · 超时控制 · SemaphoreSlim 并发限流</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第2节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么要组合任务 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么要组合任务：从单个 await 到并发编排
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们学会了「一个异步操作怎么等」：拿到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code>，然后 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 它。但真实后端接口很少只调一个下游：一个商品详情页可能要<strong>同时</strong>查商品、库存、优惠、推荐、评论 5 个服务；搜索可能要请求 3 个镜像取最快响应；批量任务一次有几百条数据，又不能无限制地同时打爆数据库。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果写成一串 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>，这些本可并行的等待会变成<strong>串行</strong>的，总耗时是大家之和。组合器（combinators）就是用来把多个 Task 组织起来的工具：<strong>一起等全部</strong>、<strong>抢最先完成的</strong>、<strong>统一设超时</strong>、<strong>限制同时跑几个</strong>，以及在这些场景下正确处理异常。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          组长要收集 3 份市场调研报告。串行做法是自己盯着 A 写完，再等 B 写，再等 C 写；组合做法是同一时间把任务派给 A、B、C：<br/>
          <strong>Task.WhenAll</strong>＝等三个人全部交稿才汇总；<br/>
          <strong>Task.WhenAny</strong>＝谁先交稿就先用谁的（其他人还在写，不会自动停）；<br/>
          <strong>超时控制</strong>＝规定 2 小时没交稿就当没这个人，先按已有结果汇报；<br/>
          <strong>SemaphoreSlim</strong>＝办公室只有 2 个工位，最多 2 个人同时写，其余人排队。
          </p>
        </aside>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JS / 前端</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code></td><td class="px-4 py-2 border border-slate-200">等全部完成（成功或失败）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Promise.all / allSettled</code> 系列</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WaitGroup</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">errgroup</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAny</code></td><td class="px-4 py-2 border border-slate-200">等任意一个完成，返回那个 Task</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Promise.race</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">select</code> + <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">time.After</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Delay</code></td><td class="px-4 py-2 border border-slate-200">不阻塞线程的定时等待</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">setTimeout</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">time.After</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code></td><td class="px-4 py-2 border border-slate-200">把 CPU 任务投给线程池</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">worker_threads</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">go func()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WaitAsync + CTS</code></td><td class="px-4 py-2 border border-slate-200">超时 / 取消等待</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">AbortSignal.timeout</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">context.WithTimeout</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code></td><td class="px-4 py-2 border border-slate-200">限制最大并发数</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">p-limit</code></td><td class="px-4 py-2 border border-slate-200">带缓冲的 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">chan</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">errgroup.SetLimit</code></td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node / 浏览器里你早就用过这套：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.all([a, b, c])</code> 等全部；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.race([a, b])</code> 抢最快；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.allSettled</code> 想看每个的成功失败；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortSignal.timeout(2000)</code> 做超时；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">p-limit(3)</code> 限流；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">setTimeout</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.Delay</code>。<br/>
          一个重要差别：JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.all</code> 是<strong>快速失败</strong>——任意一个 reject 就立刻 reject，不等其他；而 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.WhenAll</code> 会<strong>等所有任务都结束</strong>之后再抛出异常，且能通过 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Exception</code> 看到全部失败。<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.WhenAll</code> 更像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.allSettled</code> + 失败时抛聚合异常。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住两个事实，能避掉后面 80% 的坑：① Task 是 <strong>hot（立即启动）</strong>的，把 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">WorkAsync()</code> 放进数组的那一刻任务就已经在跑了，传给 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">WhenAll</code> 只是「等它们」；② 组合器本身<strong>不会取消</strong>任何任务，取消需要 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>（下一节）。</p>
        </aside>
      </section>

      <!-- 2. Task.WhenAll -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Task.WhenAll：全部完成后再继续
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 接收一组 Task，返回一个新的 Task：当<strong>所有</strong>任务都进入终态（成功、失败或取消）时，这个新 Task 才完成。常用的重载有：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll(params Task[])</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll(IEnumerable&lt;Task&gt;)</code>：返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code>，不关心结果，只等全部结束（适合纯副作用任务）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll(params Task&lt;T&gt;[])</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll(IEnumerable&lt;Task&lt;T&gt;&gt;)</code>：返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;T[]&gt;</code>，await 后直接得到结果数组。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结果顺序</strong>：返回的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T[]</code> 与传入任务的<strong>数组顺序一一对应</strong>，不是按完成先后排序——这样调用方可以按下标知道结果属于谁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并发性</strong>：并发的关键在于「先把所有 Task 都创建出来」，Task 在创建时就开始跑；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> 只负责在终点集合大家。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="whenAllCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="whenAllOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意结果数组 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[10, 20, 30]</code>：并发阶段完成顺序是 C → B → A，但 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> 返回的结果仍按输入顺序 A、B、C 排列。顺序执行耗时约 600ms（300 + 200 + 100），并发只需约 300ms（三者中最长的那个）。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要在循环里写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach (var x in items) { result.Add(await WorkAsync(x)); }</code> ——那还是串行。正确做法是先把任务放进数组（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">items.Select(x =&gt; WorkAsync(x)).ToArray()</code>），再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.WhenAll(tasks)</code>。同时注意 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Select</code> 返回的是惰性 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable</code>，如果把它枚举两次会<strong>把任务启动两次</strong>——用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.ToArray()</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.ToList()</code> 物化一次。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 等的是「全部进入终态」，某个任务失败时它<strong>不会取消其他任务</strong>。比如 3 个请求里 A 在 100ms 就失败了，B 和 C 仍会完整跑完，直到 300ms 后 WhenAll 才结束并抛出异常（第 5 节演示）。想要「一个失败就取消其余」，需要共享 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>（下一节）。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const [a, b, c] = await Promise.all([getA(), getB(), getC()])</code> 与 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">var results = await Task.WhenAll(getA(), getB(), getC());</code> 结构完全一样：先同时发起，再同时等，结果按数组顺序解构。区别仍是失败语义：JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.all</code> 一票否决立即 reject，C# 的 WhenAll 等全部跑完再把失败汇总抛出。
          </p>
        </aside>
      </section>

      <!-- 3. Task.WhenAny -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Task.WhenAny：谁先完成就用谁
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAny</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;Task&gt;</code>（对 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;T&gt;</code> 集合则返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;Task&lt;T&gt;&gt;</code>）——外层 Task 在<strong>任意一个</strong>任务完成时完成，它的结果就是那个最先完成的 Task 本身。所以要拿真正的值需要 <strong>await 两次</strong>：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;Task&lt;string&gt;&gt; outer = Task.WhenAny(mirrors)</code>：外层只表示「有任务完成了」。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;string&gt; winner = await outer</code>：拿到最先完成的那个内层 Task（它已经完成）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string value = await winner</code>：如果它成功了，取出结果；如果它失败了，这里会抛出它的异常。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="whenAnyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="whenAnyOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Task.WhenAll</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Task.WhenAny</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">何时完成</td><td class="px-4 py-2 border border-slate-200">全部任务进入终态</td><td class="px-4 py-2 border border-slate-200">任意一个任务进入终态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">返回类型</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task&lt;T[]&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task&lt;Task&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task&lt;Task&lt;T&gt;&gt;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">结果</td><td class="px-4 py-2 border border-slate-200">全部结果，按输入顺序</td><td class="px-4 py-2 border border-slate-200">最先完成的那个 Task</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">失败时</td><td class="px-4 py-2 border border-slate-200">等全部结束后抛出第一个异常</td><td class="px-4 py-2 border border-slate-200">WhenAny 本身不抛，await 内层 Task 时才抛</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">会取消其他任务吗</td><td class="px-4 py-2 border border-slate-200">不会</td><td class="px-4 py-2 border border-slate-200">不会，落败者继续跑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">典型场景</td><td class="px-4 py-2 border border-slate-200">并行拉取多个独立数据源后汇总</td><td class="px-4 py-2 border border-slate-200">多镜像抢答、超时控制、健康检查</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个高频错误：① <strong>只 await 一次</strong>，拿到的是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task&lt;string&gt;</code> 而不是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">string</code>，直接拼进字符串会打印出 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">System.Threading.Tasks.Task...</code>；② <strong>落败者的异常没人管</strong>——WhenAny 不会自动观察其余任务，如果某个落败者稍后抛异常，它就是未观察异常。示例里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.WhenAll(mirrors)</code> 收尾，就是为了把所有任务都等完、异常都观察掉。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">WhenAny</code> 只认「<strong>完成</strong>」，不认「<strong>成功</strong>」：最先完成的任务可能是 Faulted 或 Canceled，await 内层 Task 时照样抛异常。如果你的需求是「取最先<strong>成功</strong>的结果」，要在循环里反复 WhenAny、跳过失败/取消的任务，直到有成功结果或全部耗尽。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.race([a, b, c])</code> 与 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.WhenAny</code> 最接近：谁先 settle 就用谁。差别是 JS 的 race 会直接把第一个 Promise 的 resolve/reject 透传出来；C# 因为异常必须由 await 触发，所以把「完成的 Task」原样还给你，由你决定要不要 await 它、以及怎么处理落败者。
          </p>
        </aside>
      </section>

      <!-- 4. Task.Delay 与 Task.Run -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Task.Delay 与 Task.Run：定时等待 vs CPU 任务
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这两个方法名字里都有 Task，但用途完全不同，新手常常混用或误用：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.Delay</strong>：创建一个「定时器 Task」，到时间后完成。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(1000)</code> 等待期间<strong>不占线程</strong>；相比 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep(1000)</code> 会把当前线程睡死，这在 async 方法里是反模式。支持重载 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(ms, CancellationToken)</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Timeout.Infinite</code> 表示一直等，直到令牌取消——这是「等待某个取消信号」的惯用法。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.Run</strong>：把一个委托投递到<strong>线程池</strong>执行，返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;T&gt;</code>。适合 CPU 密集计算（排序、压缩、哈希、复杂解析），避免阻塞调用线程。如果传入的是 async 委托，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 会自动 unwrap 成最终结果的 Task（不会返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;Task&gt;</code>）。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="delayRunCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="delayRunOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>三个常见误用：① async 方法里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>——线程照样被阻塞，异步白写了；② 用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Factory.StartNew(async () =&gt; ...)</code>——老 API 不认识 async，返回的是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task&lt;Task&gt;</code>，await 一次只等到「任务提交」而不是任务完成，统一用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code>（注意也不是拿它包 IO）；③ 以为 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Delay(0)</code> 一定会异步让出——它直接返回已完成的 Task，想让出当前执行流程用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Yield()</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay(Timeout.Infinite, token)</code> 是一个非常实用的写法：等一个「不会自己到来的事件」，直到取消令牌触发（抛 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>）。下一节学完取消令牌后，你可以用它实现「优雅停机等待」「后台心跳暂停」等逻辑。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Delay(ms)</code> 对应 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">time.After(ms)</code>（返回 channel，配合 select 使用），<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Run</code> 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go func()</code>。<br/>
          有意思的是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">time.Sleep</code> 与 C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> 的差别：Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">time.Sleep</code> 只是挂起当前 goroutine，调度器会把 P 让给别的 goroutine，不浪费 OS 线程；C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> 睡的是整个 OS 线程，所以异步代码必须用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await Task.Delay</code> 才能达到 Go 那种「挂起但不占线程」的效果。
          </p>
        </aside>
      </section>

      <!-- 5. 异常处理与 AggregateException -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          异常处理：try/catch around await 与 AggregateException
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          多个任务并发时，异常模型有三个关键点：<br/>
          <strong>① 单个任务</strong>：异常存在它自己的 Task 里，状态变 Faulted；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await task</code> 时抛出原始异常。<br/>
          <strong>② await WhenAll</strong>：等所有任务都结束后，抛出一个异常（通常是列表中第一个失败的异常），你在 try/catch 里只 catch 得到它一个。<br/>
          <strong>③ WhenAll 返回的 Task 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Exception</code></strong>：类型是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code>，它的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerExceptions</code> 里有<strong>所有失败任务的原始异常</strong>，想看全貌必须从这里读。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="aggregateExceptionCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="aggregateExceptionOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          观察时序：A 在 100ms 就失败了，B 在 200ms 失败，但 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch</code> 直到 300ms C 完成后才执行——这正是 WhenAll「等全部结束才抛」的表现。抛出的第一个异常来自任务数组中靠前的失败任务（示例中是 A），但这属于实现细节，<strong>不要依赖异常的具体顺序</strong>，需要区分时按异常类型或内容判断。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">try { await Task.WhenAll(tasks); } catch (Exception ex) { ... }</code> 只能拿到<strong>第一个</strong>异常，其他失败会被静默忽略。如果你的业务需要「记录所有下游失败」或在重试时知道哪些数据源挂了，一定要在 catch 里读 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">allTask.Exception</code> 或逐个检查任务的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IsFaulted</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Exception</code>。嵌套的聚合异常用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Flatten()</code> 摊平。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想让「一个任务失败不拖累整批」，有两种常用模式：① 在每个任务内部 try/catch，把结果包装成 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">(Data, Error)</code> 返回，这样 WhenAll 永远不会因业务失败而抛异常，调用方按项查看（第 9 节实战会这样写）；② 让 WhenAll 抛异常后统一在 catch 里收集 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">allTask.Exception</code>，适合「部分失败可以接受但需要告警」的场景。两种都别忘了：失败项的结果可能是 null / default。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 里想拿到每一路的成功/失败，用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.allSettled([...])</code> 得到 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">{ status: 'fulfilled' | 'rejected', ... }[]</code>；C# 的对应做法是 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await WhenAll</code> 之后遍历任务检查 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">task.IsCompletedSuccessfully</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">task.Exception</code>，或者在每个任务内部 catch 并返回结果对象（相当于手写 allSettled）。
          </p>
        </aside>
      </section>

      <!-- 6. 超时控制 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          超时控制：WaitAsync + CancellationTokenSource
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下游可能很慢，接口不能无限等。C# 里做超时有三种主流写法，关键差别是「超时后底层操作到底停没停」：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">超时抛出的异常</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">底层操作会停吗</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">task.WaitAsync(timeout)</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">TimeoutException</code></td><td class="px-4 py-2 border border-slate-200">❌ 不停，只是不再等</td><td class="px-4 py-2 border border-slate-200">.NET 6+；对方 API 不接受 token 时的快速兜底</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">CTS(timeout)</code> + 传入 token</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>（常见子类 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">TaskCanceledException</code>）</td><td class="px-4 py-2 border border-slate-200">✅ 协作式取消，底层真正停下</td><td class="px-4 py-2 border border-slate-200">推荐；下游 API 支持 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WhenAny(task, Task.Delay)</code></td><td class="px-4 py-2 border border-slate-200">自己判断</td><td class="px-4 py-2 border border-slate-200">❌ 不停</td><td class="px-4 py-2 border border-slate-200">老框架（.NET Framework）或需要自定义逻辑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">HttpClient.Timeout</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">TaskCanceledException</code></td><td class="px-4 py-2 border border-slate-200">✅ HttpClient 内部取消请求</td><td class="px-4 py-2 border border-slate-200">HTTP 请求的默认超时（实例级）</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="timeoutCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="timeoutOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WaitAsync</code> 超时后只是「不再等这个 Task」，底层 HTTP 请求、数据库查询可能仍在后台跑，继续占用连接和资源，甚至产生副作用。因此最佳实践是<strong>优先用带 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 的写法</strong>，把取消信号一路传进下游 API；<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WaitAsync</code> 只作为最后的保险栓。另外注意异常类型：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TaskCanceledException</code> 是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> 的子类，且 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HttpClient</code> 超时抛的是前者——catch 顺序要留意。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>区分「业务取消」和「超时」可以看是哪个令牌触发的：给超时单独建一个 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>，用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">catch (OperationCanceledException) when (timeoutCts.IsCancellationRequested)</code> 就能把超时翻译成「下游超时」的业务错误，把用户主动取消翻译成「请求已取消」。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>真实服务里通常要合并两种取消信号：<strong>调用方取消</strong>（例如 ASP.NET Core 的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">HttpContext.RequestAborted</code>）和<strong>下游超时</strong>（自己创建的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>）。用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource.CreateLinkedTokenSource(callerToken, timeoutCts.Token)</code> 合并成一个令牌，再传给 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">GetAsync</code> / <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">File.ReadAllTextAsync</code>。下一节会系统讲解 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 的创建、传递与释放。</p>
        </aside>
        <div class="mb-4">
          <Code language="csharp" :code="linkedCtsCode" title="Program.cs（合并多个取消源）" />
        </div>
      </section>

      <!-- 7. 并发限流 SemaphoreSlim -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          并发限流：SemaphoreSlim 控制同时在跑的数量
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 会把你给的所有任务全部启动——如果一次塞 1000 个 HTTP 请求或 10000 条数据库写入，下游可能直接被打挂、本地连接池也可能耗尽。限流的思路是引入一个「同时执行许可证」计数器：最多 N 个任务同时进入临界区，其余的异步排队。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 里最常用的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim(maxCount, maxCount)</code>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await gate.WaitAsync()</code> 拿许可证（异步等待，不阻塞线程），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">gate.Release()</code> 归还。它比传统 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Semaphore</code> 轻量，且提供异步等待。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          SemaphoreSlim 像停车场入口的道闸和车位计数器：一共有 3 个车位（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">maxCount = 3</code>）。车到入口时如果还有空位就直接进（WaitAsync 立即返回），没空位就在道闸外排队等（WaitAsync 返回未完成的 Task，不占线程）；车离场时抬杆并释放一个车位（Release）。如果永远不点「空出一个车位」（忘了 Release / 异常路径没释放），后面的车就永远进不去——停车场彻底堵死。
          </p>
        </aside>
        <div class="mb-4">
          <Code language="csharp" :code="semaphoreCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="semaphoreOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          简要输出（每次运行的开始/完成顺序可能因调度不同，但峰值并发恒为 3）：
        </p>
        <div class="mb-4">
          <Code language="bash" :code="semaphoreCondensedOutput" title="📟 Terminal（关键行）" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">替代写法：Parallel.ForEachAsync（.NET 6+）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果需求就是「对一批数据做异步处理并限制并发」，BCL 自带的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 更简洁，内置 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code> 和取消令牌：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="parallelForEachAsyncCode" title="Program.cs（等价限流写法）" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>① <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Release()</code> 必须放在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> 里，且只在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WaitAsync()</code> 成功返回后才 Release，否则一次异常就会让许可证永久泄漏、后续任务全部卡死；② 限流器要<strong>全局共享</strong>（单例 / DI 注入的生命周期对象），每个请求内部 new 一个 SemaphoreSlim 只能限制请求内部、限制不了整体；③ 不要在 async 代码里用同步的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Semaphore.Wait()</code>，它阻塞线程；④ 别用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEach(items, async item =&gt; ...)</code> 做异步并发——async lambda 会变成 async void，不被等待，异常还会炸进程。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>并发数不是越大越好——数据库连接池大小、下游 QPS 限制、本地 CPU 核心数都是天花板。给限流器设一个合理上限（例如数据库写入 4~8、外部 HTTP 5~10、CPU 任务约等于核数），并配合<strong>超时</strong>与<strong>重试退避</strong>；限流等待也应接受 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">WaitAsync(ct)</code>，请求被取消时排队中的任务及时退出。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          在 Go 里用带缓冲的 channel 当计数信号量：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sem := make(chan struct{}, 3)</code>，进入前 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sem &lt;- struct{}{}</code>，完成后 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer func() { &lt;-sem }()</code>；或者直接用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.Group.SetLimit(3)</code>。<br/>
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">SemaphoreSlim(3, 3)</code> 在语义上几乎一一对应，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel.ForEachAsync</code> 则更像 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.SetLimit</code> + 自动收集错误。区别是 C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Release()</code> 显式归还（要写 finally），Go 用 defer 更不容易忘。
          </p>
        </aside>
      </section>

      <!-- 8. 与 Go errgroup / WaitGroup 对比 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          对比 Go errgroup / WaitGroup：同样的并发编排，不同的默认行为
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sync.WaitGroup</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">golang.org/x/sync/errgroup</code> 是最常见的并发编排工具，和本节 API 有清晰的对应关系，但默认行为有几处关键差异：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">差异要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">等全部完成</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WaitGroup.Wait()</code></td><td class="px-4 py-2 border border-slate-200">WhenAll 能收集结果和聚合异常；WaitGroup 只有计数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">等全部 + 传结果</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task&lt;T[]&gt;</code> 返回值</td><td class="px-4 py-2 border border-slate-200">写进共享 slice + mutex 或 chan</td><td class="px-4 py-2 border border-slate-200">C# 直接按输入顺序返回数组</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">失败处理</td><td class="px-4 py-2 border border-slate-200">WhenAll 抛第一个异常，<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">.Exception</code> 看全部</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">errgroup.Wait()</code> 返回第一个非 nil error</td><td class="px-4 py-2 border border-slate-200">errgroup 默认只保留第一个 error；C# 可看全部</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">失败即取消其余</td><td class="px-4 py-2 border border-slate-200">不会自动取消，需要共享 CTS 手动串联</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">errgroup.WithContext</code> 首个失败自动取消 ctx</td><td class="px-4 py-2 border border-slate-200">Go 默认 fail-fast；C# 默认 wait-all</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">限流</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">errgroup.SetLimit</code> / 带缓冲 chan</td><td class="px-4 py-2 border border-slate-200">语义相同</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">超时</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WaitAsync</code> / CTS 传 token</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">context.WithTimeout</code></td><td class="px-4 py-2 border border-slate-200">都是协作式，需要下游检查 ctx/token</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">抢最快</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAny</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">select</code> + <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">time.After</code></td><td class="px-4 py-2 border border-slate-200">Go 的 select 可同时监听 channel 关闭/超时/信号；C# 用组合 Task 表达</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="go" :code="goErrgroupCode" title="Go：errgroup 并发 + 限流 + 失败取消" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面这段 Go 代码用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errgroup.WithContext</code> 创建派生 ctx：任意一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">g.Go</code> 返回 error 后，ctx 被取消，其余任务如果检查了 ctx 就会尽快退出，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">g.Wait()</code> 返回第一个错误。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SetLimit(3)</code> 负责限流。在 C# 里要实现等价行为，需要：创建共享 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>、把它传给每个任务、在某个任务失败时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cancel()</code> 其余任务、再用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 限流——下一节的取消令牌会把这些拼图补齐。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          把本节 API 一对一映射回 Go 生态：<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.WhenAll</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.WaitGroup</code>（不带结果/错误）；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.WhenAll</code> + 异常 ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.Wait()</code>（带错误聚合）；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">WhenAll + CTS 手动取消</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.WithContext</code> 的自动取消；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.WhenAny</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">select</code> 第一个就绪的 case；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">SemaphoreSlim</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.SetLimit</code> / 带缓冲 channel；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">WaitAsync + CTS</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.WithTimeout</code>。<br/>
          最值得记住的差异：Go 有<strong>内置的协作取消传播</strong>（context 沿调用链下发），errgroup 默认第一个失败就取消兄弟任务；C# 默认是「全部跑完再汇报」，取消要靠你显式传 token 并手动 Cancel。
          </p>
        </aside>
      </section>

      <!-- 9. 实战：并发聚合流水线 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：限流 + 超时 + 部分失败兜底的并发聚合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最后把本节所有武器组合起来，写一个贴近生产环境的「聚合 5 个下游数据源」的例子：全局最多 2 个并发（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code>）、每个下游最多等 500ms（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync</code>）、单个数据源超时或报错时自己兜底返回错误信息，不影响其他数据源（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> + 内部 try/catch）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="pipelineCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="pipelineOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          结果数组的顺序与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">jobs</code> 数组一致（商品 → 库存 → 优惠 → 推荐 → 评论），即使库存、优惠失败了，其他三个依然成功返回。耗时约 850ms 而不是 5 个耗时相加（100 + 900 + 150 + 200 + 300 = 1650ms），因为限流 2 让多个请求重叠执行，库存的 500ms 超时也没有拖垮整体。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>限流先于超时</strong>：示例先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await gate.WaitAsync()</code> 再进入超时包装，所以「排队等许可证」的时间不计入 500ms。如果你希望超时包含排队时间，把整个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync</code> 也包进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.WaitAsync(timeout)</code>，但要想清楚超时后许可证是否已经拿到、会不会泄漏。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>真实 HTTP 换成真取消</strong>：示例里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(...).WaitAsync(...)</code> 超时后底层 delay 还在走（无害）；生产里应改成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new CancellationTokenSource(500ms)</code> 并把 token 传给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http.GetAsync(url, ct)</code>，让请求真正中止。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回值携带错误而不是靠异常</strong>：每个子任务返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(Name, Data, Error)</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> 永不因单个数据源失败而整体抛异常，调用方可以对每一项做降级展示。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>「聚合多个下游」的生产模板就是这四步：① 共享 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 做全局限流；② 每个子任务 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">try/finally</code> 保证释放许可证；③ 每个子任务内部 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">try/catch</code> 把失败转成结构化结果（日志 + 错误原因），必要时加 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">WaitAsync</code> 超时；④ 外层 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">await Task.WhenAll</code> 汇总。如果业务要求「关键数据源失败就整体失败」，再给关键子任务抛异常并配合取消令牌。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>这种「自己兜底返回 Error」的模式会吞掉异常，所以每个 catch 分支<strong>必须</strong>记录日志（带数据源名称、耗时、异常类型和堆栈），否则线上只看到「某服务降级」却不知道失败原因。另外别把用户主动取消（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>）也当成普通错误吞掉——请求被取消时应该让取消继续向上传播（下一节的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (OperationCanceledException) { throw; }</code>）。</p>
        </aside>
      </section>

      <!-- 10. 常见错误与最佳实践 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与最佳实践速查
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ 反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">循环里逐个 await 独立任务</td><td class="px-4 py-2 border border-slate-200">变成串行，耗时累加</td><td class="px-4 py-2 border border-slate-200">先创建全部 Task 数组，再 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WhenAll</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">惰性 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Select</code> 枚举两次</td><td class="px-4 py-2 border border-slate-200">同一批任务被启动两遍</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">.ToArray()</code> 物化一次</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WhenAny</code> 后忘记 await 内层 Task</td><td class="px-4 py-2 border border-slate-200">拿到的是 Task 对象，且失败没被观察到</td><td class="px-4 py-2 border border-slate-200">二次 await 内层 Task；收尾观察落败者</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">以为 WhenAll 一个失败会取消其余</td><td class="px-4 py-2 border border-slate-200">失败后其余任务仍跑完，浪费资源/产生副作用</td><td class="px-4 py-2 border border-slate-200">需要 fail-fast 时共享 CTS，失败时 Cancel（下一节）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">以为 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WaitAsync</code> 会停掉底层请求</td><td class="px-4 py-2 border border-slate-200">后台连接/查询继续耗资源</td><td class="px-4 py-2 border border-slate-200">传 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 给下游 API</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Semaphore 忘记 Release 或放在 finally 外</td><td class="px-4 py-2 border border-slate-200">许可证泄漏，后续任务永久排队</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">try/finally</code> 中 Release；先 Wait 再 try</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEach</code> + async lambda</td><td class="px-4 py-2 border border-slate-200">async void，不被等待，异常炸进程</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 或 WhenAll + SemaphoreSlim</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 包同步 IO / 每请求 new HttpClient</td><td class="px-4 py-2 border border-slate-200">占用线程池线程 / socket 耗尽</td><td class="px-4 py-2 border border-slate-200">用异步 IO API；复用 HttpClient</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">无限并发地 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WhenAll</code> 上千个任务</td><td class="px-4 py-2 border border-slate-200">打满下游、连接池耗尽、超时雪崩</td><td class="px-4 py-2 border border-slate-200">全局 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 限流 + 每项超时</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">try/catch around WhenAll 只处理第一个异常</td><td class="px-4 py-2 border border-slate-200">其余失败被静默忽略</td><td class="px-4 py-2 border border-slate-200">读 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">allTask.Exception</code> 或逐项封装结果</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>「fire-and-forget」在组合器场景里也很常见：比如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach (var t in tasks) _ = t.ContinueWith(...);</code> 用来观察异常。这类代码要确保 continuation 自己处理了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">t.Exception</code>（否则 ReadOnly 观察也会漏）；更推荐把错误处理写在任务内部或者统一在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.WhenAll</code> 后面检查，逻辑更清晰、也更好测试。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选择组合器先问自己两个问题：① <strong>我要等全部，还是只要最快一个？</strong>（WhenAll / WhenAny）② <strong>某个失败时，我希望其他任务继续跑还是尽快停？</strong>（继续 → 逐项兜底；尽快停 → 共享 CancellationTokenSource，下一节）。第二个问题的答案决定了你需不需要引入取消令牌，而不是无脑给所有代码加 CancellationToken。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>并发编排五条铁律：① 独立任务先启动再 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">WhenAll</code>；② 每个 Task 必须有归属——要么被 await，要么被显式观察异常；③ 给每个下游调用设超时并尽量传 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>；④ 用共享的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 控制总并发，<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Release</code> 放 finally；⑤ 对多个结果按输入顺序取值，对多个失败从 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Exception.InnerExceptions</code> 或结构化结果里取全，不要只看第一个。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.WhenAll</strong>：先启动所有任务，再一起 await；typed 重载返回结果数组且<strong>顺序与输入一致</strong>；等全部进入终态后才完成，失败时抛第一个异常，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Exception</code> 是包含全部失败的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code>；<strong>不会取消</strong>其他任务。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.WhenAny</strong>：返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;Task&gt;</code>，要 await 两次才拿到结果；落败者继续跑，记得观察它们的异常；只认「完成」不认「成功」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.Delay / Task.Run</strong>：Delay 是异步定时器（代替 async 里的 Thread.Sleep），Run 把 CPU 任务交给线程池；不要用 Run 包 IO，也别用 StartNew 包 async lambda。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常处理</strong>：await 抛原始异常，try/catch 包 await；WhenAll 的 try/catch 只看得到第一个异常，需要全貌就看 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">allTask.Exception.InnerExceptions</code>，或让每个任务返回带错误字段的结构化结果实现部分失败兜底。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>超时</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync</code> 只停止等待并抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TimeoutException</code>，不取消底层；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code> + 传 token 才能真正取消（抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCanceledException</code>）；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateLinkedTokenSource</code> 合并多个取消源。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>限流</strong>：共享的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim(N, N)</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Release</code>（finally），或用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Go 对照</strong>：WaitGroup ≈ WhenAll（无结果）；errgroup ≈ WhenAll + 错误聚合 + <strong>默认首个失败即取消</strong>；SetLimit ≈ SemaphoreSlim；context.WithTimeout ≈ CTS + 传 token。C# 默认 wait-all，需要 fail-fast 就自己用 CTS 串联。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节<strong>取消令牌 CancellationToken</strong>：令牌从哪里来、怎么一路传进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient</code> / 文件 IO / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateLinkedTokenSource</code> 的组合取消、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelAfter</code> 定时取消，以及服务端优雅停机与请求中断的正确处理方式——把本节里「手动取消其余任务」的拼图补齐。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-6-1-task-async-await'" text="← 上一节：async/await 与 Task" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-6-3-cancellation'" text="下一节：取消令牌 CancellationToken →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么要组合任务" },
  { id: "sec-2", name: "Task.WhenAll" },
  { id: "sec-3", name: "Task.WhenAny" },
  { id: "sec-4", name: "Task.Delay 与 Task.Run" },
  { id: "sec-5", name: "异常处理与 AggregateException" },
  { id: "sec-6", name: "超时控制" },
  { id: "sec-7", name: "并发限流 SemaphoreSlim" },
  { id: "sec-8", name: "对比 Go errgroup/WaitGroup" },
  { id: "sec-9", name: "实战：并发聚合流水线" },
  { id: "sec-10", name: "常见错误与最佳实践" },
  { id: "sec-11", name: "小结" },
]

const whenAllCode = `using System;
using System.Diagnostics;
using System.Linq;
using System.Threading.Tasks;

async Task<int> LoadPriceAsync(string name, int delayMs, int price)
{
    Console.WriteLine($"  → {name} 开始加载");
    await Task.Delay(delayMs);
    Console.WriteLine($"  ← {name} 完成");
    return price;
}

(string Name, int Delay, int Price)[] items =
{
    ("A", 300, 10),
    ("B", 200, 20),
    ("C", 100, 30),
};

// 顺序：拿到上一个结果，才发起下一个请求
var sw = Stopwatch.StartNew();
int[] sequential = new int[items.Length];
for (int i = 0; i < items.Length; i++)
    sequential[i] = await LoadPriceAsync(items[i].Name, items[i].Delay, items[i].Price);
sw.Stop();
Console.WriteLine($"顺序: [{string.Join(", ", sequential)}], 耗时约 {sw.ElapsedMilliseconds}ms");

// 并发：先把三个任务都启动，再 Task.WhenAll 一起等
sw.Restart();
Task<int>[] tasks = items.Select(x => LoadPriceAsync(x.Name, x.Delay, x.Price)).ToArray();
int[] concurrent = await Task.WhenAll(tasks);
sw.Stop();
Console.WriteLine($"并发: [{string.Join(", ", concurrent)}], 耗时约 {sw.ElapsedMilliseconds}ms");`

const whenAllOutput = `$ dotnet run
  → A 开始加载
  ← A 完成
  → B 开始加载
  ← B 完成
  → C 开始加载
  ← C 完成
顺序: [10, 20, 30], 耗时约 625ms
  → A 开始加载
  → B 开始加载
  → C 开始加载
  ← C 完成
  ← B 完成
  ← A 完成
并发: [10, 20, 30], 耗时约 311ms
（完成顺序是 C → B → A，但结果数组仍按输入顺序 [A, B, C] 排列；毫秒数因机器而异）`

const whenAnyCode = `using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

var finishedOrder = new ConcurrentQueue<string>();

async Task<string> QueryMirrorAsync(string name, int delayMs)
{
    await Task.Delay(delayMs);
    finishedOrder.Enqueue(name);
    return $"{name}: 数据";
}

Task<string>[] mirrors = new[]
{
    QueryMirrorAsync("镜像A", 300),
    QueryMirrorAsync("镜像B", 100),
    QueryMirrorAsync("镜像C", 200),
};

Task<string> firstFinished = await Task.WhenAny(mirrors);   // 外层 await → Task<string>
string fastest = await firstFinished;                       // 内层 await → string
Console.WriteLine($"最快响应：{fastest}");

string[] all = await Task.WhenAll(mirrors);                 // 没有取消落败者，等它们收尾
Console.WriteLine($"完成顺序：{string.Join(" → ", finishedOrder)}");
Console.WriteLine($"全部结果：{string.Join(" | ", all)}");`

const whenAnyOutput = `$ dotnet run
最快响应：镜像B: 数据
完成顺序：镜像B → 镜像C → 镜像A
全部结果：镜像A: 数据 | 镜像B: 数据 | 镜像C: 数据
（注意全部结果仍按 mirrors 数组顺序；镜像A 要 300ms 才完成，但 WhenAny 在 100ms 就返回了）`

const delayRunCode = `using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

Console.WriteLine("Task.Delay 开始，1 秒后打印...");
await Task.Delay(1000);                 // 异步定时器：等待期间不占线程
Console.WriteLine("1 秒到了");

// Task.Run：把 CPU 密集型计算丢到线程池
Task<long> cpuTask = Task.Run(() => Enumerable.Range(1, 1_000_000).Sum(x => (long)x));
Console.WriteLine("CPU 任务已提交，主线程继续做别的事...");
long total = await cpuTask;
Console.WriteLine($"1..1,000,000 求和 = {total}");

// Task.Delay(Timeout.Infinite, token)：把"等一个信号"也变成 await（下一节细讲取消令牌）
using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(200));
try
{
    await Task.Delay(Timeout.Infinite, cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("无限等待被取消令牌唤醒");
}`

const delayRunOutput = `$ dotnet run
Task.Delay 开始，1 秒后打印...
1 秒到了
CPU 任务已提交，主线程继续做别的事...
1..1,000,000 求和 = 500000500000
无限等待被取消令牌唤醒`

const aggregateExceptionCode = `using System;
using System.Threading.Tasks;

async Task<int> StepAsync(string name, int delayMs, int value, bool fail)
{
    await Task.Delay(delayMs);
    if (fail)
        throw new InvalidOperationException($"{name} 失败");
    Console.WriteLine($"{name} 成功，返回 {value}");
    return value;
}

Task<int>[] tasks = new[]
{
    StepAsync("A", 100, 1, fail: true),
    StepAsync("B", 200, 2, fail: true),
    StepAsync("C", 300, 3, fail: false),
};

Task<int[]> allTask = Task.WhenAll(tasks);

try
{
    int[] results = await allTask;      // 等所有任务都结束后，抛出"第一个"异常
    Console.WriteLine(string.Join(",", results));
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"await 只抛出第一个异常: {ex.Message}");
}

// await 之后所有任务都已完成；从 Exception（AggregateException）里能看到全部失败
Console.WriteLine($"A 状态={tasks[0].Status}, B 状态={tasks[1].Status}, C 状态={tasks[2].Status}");
AggregateException agg = allTask.Exception!;
Console.WriteLine($"AggregateException.InnerExceptions 共 {agg.InnerExceptions.Count} 个：");
foreach (Exception inner in agg.InnerExceptions)
    Console.WriteLine($"  - {inner.Message}");`

const aggregateExceptionOutput = `$ dotnet run
C 成功，返回 3
await 只抛出第一个异常: A 失败
A 状态=Faulted, B 状态=Faulted, C 状态=RanToCompletion
AggregateException.InnerExceptions 共 2 个：
  - A 失败
  - B 失败`

const timeoutCode = `using System;
using System.Threading;
using System.Threading.Tasks;

async Task<string> SlowQueryAsync(CancellationToken ct = default)
{
    await Task.Delay(2000, ct);
    return "查询结果";
}

// 方式 1：WaitAsync —— 只限制"等待"，不取消底层操作（.NET 6+）
try
{
    string result = await SlowQueryAsync().WaitAsync(TimeSpan.FromMilliseconds(300));
    Console.WriteLine(result);
}
catch (TimeoutException)
{
    Console.WriteLine("方式1：等待超时（TimeoutException），但底层查询仍在后台跑");
}

// 方式 2：CancellationTokenSource 定时取消 —— 底层操作真正停下
using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(300));
try
{
    string result = await SlowQueryAsync(cts.Token);
    Console.WriteLine(result);
}
catch (OperationCanceledException)   // TaskCanceledException 是它的子类
{
    Console.WriteLine("方式2：操作被取消（OperationCanceledException），底层已停止");
}

// 方式 3：经典写法 —— WhenAny 看"查询"和"定时器"谁先完成（.NET 6 之前通用）
Task<string> query = SlowQueryAsync();
Task timer = Task.Delay(300);
Task winner = await Task.WhenAny(query, timer);
if (winner == timer)
{
    Console.WriteLine("方式3：WhenAny 判断超时，放弃等待（底层查询仍在后台跑）");
}
else
{
    Console.WriteLine(await query);
}

Console.WriteLine("主流程结束；方式1和方式3遗留的查询会在后台自然跑完，不阻止进程退出");`

const timeoutOutput = `$ dotnet run
方式1：等待超时（TimeoutException），但底层查询仍在后台跑
方式2：操作被取消（OperationCanceledException），底层已停止
方式3：WhenAny 判断超时，放弃等待（底层查询仍在后台跑）
主流程结束；方式1和方式3遗留的查询会在后台自然跑完，不阻止进程退出`

const linkedCtsCode = `using System;
using System.Threading;
using System.Threading.Tasks;

using var requestAborted = new CancellationTokenSource();   // 模拟客户端取消
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(2));
using var linked = CancellationTokenSource.CreateLinkedTokenSource(
    requestAborted.Token, timeoutCts.Token);

try
{
    await Task.Delay(5000, linked.Token);   // 任意支持 CancellationToken 的异步 API
}
catch (OperationCanceledException) when (timeoutCts.IsCancellationRequested)
{
    Console.WriteLine("下游超时（2 秒）");
}`

const semaphoreCode = `using System;
using System.Diagnostics;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

var gate = new SemaphoreSlim(3, 3);   // 许可证 3 张 → 最多 3 个并发
int running = 0;
int peak = 0;

async Task<string> DownloadAsync(int id)
{
    await gate.WaitAsync();            // 没许可证就在这里异步排队（不阻塞线程）
    try
    {
        int now = Interlocked.Increment(ref running);
        int observed = peak;
        while (now > observed && Interlocked.CompareExchange(ref peak, now, observed) != observed)
            observed = peak;

        Console.WriteLine($"  ↓ 开始 #{id}（当前并发 {now}）");
        await Task.Delay(150);
        Console.WriteLine($"  ↑ 完成 #{id}");
        return $"item-{id}";
    }
    finally
    {
        Interlocked.Decrement(ref running);
        gate.Release();                // 必须释放，否则后面的永远在排队
    }
}

var sw = Stopwatch.StartNew();
string[] results = await Task.WhenAll(Enumerable.Range(1, 9).Select(DownloadAsync));
sw.Stop();

Console.WriteLine($"完成 {results.Length} 个，峰值并发 = {peak}，总耗时约 {sw.ElapsedMilliseconds}ms");`

const semaphoreOutput = `$ dotnet run
  ↓ 开始 #1（当前并发 1）
  ↓ 开始 #2（当前并发 2）
  ↓ 开始 #3（当前并发 3）
  ↑ 完成 #3
  ↓ 开始 #4（当前并发 3）
  ↑ 完成 #1
  ↓ 开始 #5（当前并发 3）
  ↑ 完成 #2
  ↓ 开始 #6（当前并发 3）
  ↑ 完成 #5
  ↓ 开始 #7（当前并发 3）
  ↑ 完成 #4
  ↓ 开始 #8（当前并发 3）
  ↑ 完成 #6
  ↓ 开始 #9（当前并发 3）
  ↑ 完成 #7
  ↑ 完成 #8
  ↑ 完成 #9
完成 9 个，峰值并发 = 3，总耗时约 544ms
（开始/完成的具体顺序与毫秒数因线程调度而异，峰值并发恒为 3）`

const semaphoreCondensedOutput = `完成 9 个，峰值并发 = 3，总耗时约 450~550ms
（9 个任务 × 150ms，限流 3 → 约 3 批 = 450ms，加上定时器精度和调度误差约 500ms）`

const parallelForEachAsyncCode = `using System;
using System.Linq;
using System.Threading.Tasks;

await Parallel.ForEachAsync(
    Enumerable.Range(1, 9),
    new ParallelOptions { MaxDegreeOfParallelism = 3 },
    async (id, ct) =>
    {
        await Task.Delay(150, ct);
        Console.WriteLine($"处理完成 #{id}");
    });`

const goErrgroupCode = `// Go：并发请求 urls，最多 3 个同时进行，任意一个失败则取消其余
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(3)

for _, u := range urls {
    u := u
    g.Go(func() error {
        return fetch(ctx, u)
    })
}

if err := g.Wait(); err != nil {
    log.Fatal(err)
}`

const pipelineCode = `using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

var gate = new SemaphoreSlim(2);        // 全局限流：最多 2 个下游请求同时进行
var sw = Stopwatch.StartNew();

async Task<(string Name, string? Data, string? Error)> LoadAsync(string name, int delayMs, bool fail = false)
{
    await gate.WaitAsync();
    try
    {
        // 每个下游最多等 500ms；超时抛 TimeoutException，但不会取消底层操作
        await Task.Delay(delayMs).WaitAsync(TimeSpan.FromMilliseconds(500));
        if (fail)
            throw new InvalidOperationException("数据源返回 500");
        return (name, $"{name}-data", null);
    }
    catch (TimeoutException)
    {
        return (name, null, "超时(>500ms)");
    }
    catch (Exception ex)
    {
        return (name, null, ex.Message);   // 单个数据源失败自己兜底，不连累其他任务
    }
    finally
    {
        gate.Release();
    }
}

Task<(string Name, string? Data, string? Error)>[] jobs =
{
    LoadAsync("商品服务", 100),
    LoadAsync("库存服务", 900),       // 会超时
    LoadAsync("优惠服务", 150, fail: true), // 会失败
    LoadAsync("推荐服务", 200),
    LoadAsync("评论服务", 300),
};

var results = await Task.WhenAll(jobs);   // 结果顺序与 jobs 数组一致
foreach (var (name, data, error) in results)
    Console.WriteLine(error is null ? $"✅ {name}: {data}" : $"❌ {name}: {error}");

sw.Stop();
Console.WriteLine($"全部结束，耗时约 {sw.ElapsedMilliseconds}ms（限流 2，逐项兜底）");`

const pipelineOutput = `$ dotnet run
✅ 商品服务: 商品服务-data
❌ 库存服务: 超时(>500ms)
❌ 优惠服务: 数据源返回 500
✅ 推荐服务: 推荐服务-data
✅ 评论服务: 评论服务-data
全部结束，耗时约 846ms（限流 2，逐项兜底）
（毫秒数因机器负载而异；库存服务的底层 900ms 延迟仍在后台跑完，但不影响总耗时）`
</script>

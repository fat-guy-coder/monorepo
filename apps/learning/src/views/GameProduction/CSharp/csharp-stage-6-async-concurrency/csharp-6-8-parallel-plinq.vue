<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">⚡ Parallel 与 PLINQ</h1>
          <p class="text-sm text-slate-500 mt-1">Parallel.For / ForEach / ForEachAsync · ParallelOptions · PLINQ 与数据分区 · 线程安全 · 性能调优 · 对比 Go errgroup</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第8节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 并行 vs 异步 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          并行 vs 异步：先搞清瓶颈
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前几节的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code> 解决的是 <strong>IO 密集型</strong>问题：线程在等网络 / 磁盘 / 数据库时被释放出来去干别的，CPU 其实没怎么干活。而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel</code> 和 <strong>PLINQ</strong> 解决的是 <strong>CPU 密集型</strong>问题：任务本身就在烧 CPU，想更快只能把工作切开、同时塞给多个 CPU 核心。两者<strong>目标不同、不要混用</strong>：在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 里调异步 IO 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void</code>，只会白白占住线程池线程、降低吞吐。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异步 async/await</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">并行 Parallel / PLINQ</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">解决的问题</td>
                <td class="px-4 py-2 border border-slate-200">不阻塞线程地等待 IO</td>
                <td class="px-4 py-2 border border-slate-200">多核同时算，缩短 CPU 计算时间</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">瓶颈</td>
                <td class="px-4 py-2 border border-slate-200">网络 / 磁盘 / 数据库延迟</td>
                <td class="px-4 py-2 border border-slate-200">CPU / 内存带宽</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">典型 API</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Task&lt;T&gt;</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">await</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Task.WhenAll</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.ForEachAsync</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.For</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.ForEach</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">AsParallel()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">占用线程</td>
                <td class="px-4 py-2 border border-slate-200">等待期间<strong>释放</strong>线程</td>
                <td class="px-4 py-2 border border-slate-200">每个核心<strong>持续占用</strong>一个线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">加速上限</td>
                <td class="px-4 py-2 border border-slate-200">取决于 IO 并发数</td>
                <td class="px-4 py-2 border border-slate-200">受 CPU 核数限制，Amdahl 定律</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">收益前提</td>
                <td class="px-4 py-2 border border-slate-200">任务是 IO-bound、可并发发起</td>
                <td class="px-4 py-2 border border-slate-200">任务是 CPU-bound、彼此独立、无共享写</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>异步</strong>像一个人做饭：锅里烧着水（等 IO），趁等的时候去切菜（做别的事）——<strong>还是只有一个人</strong>，只是不干等。<br/>
          <strong>并行</strong>像请了 4 个厨师同时切 4 筐菜——<strong>人手真的变多了</strong>，总耗时缩短，但前提是这 4 筐菜互不相干，且没有两个人抢同一把刀（共享可变状态）。如果活只有一小盘，叫 4 个人来的来回沟通成本反而更慢。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JavaScript 主线程是<strong>单线程</strong>的，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.all</code> 只是并发等待 IO，并不会让计算变快（计算还是在一个线程上一个接一个做）。真正的 CPU 并行要用 <strong>Web Worker</strong> 或 Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">worker_threads</code> / 进程池（如 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">piscina</code>）：主线程把数组切片分发给多个 worker 同时算，最后收集结果——这就是 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Parallel.For</code> / PLINQ 干的事。区别在于 C# 的线程池是语言和运行时内置的，不用自己建 worker 通信。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">goroutine</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.WaitGroup</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup</code> 对应 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel.For</code>；Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.WithCancel</code> 取消对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CancellationTokenSource</code>；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.SetLimit(n)</code> 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ParallelOptions.MaxDegreeOfParallelism</code>。PLINQ（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">AsParallel()</code>）在 Go 标准库里没有直接对应，一般手写 worker pool（channel 发任务、channel 收结果）或者用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup</code> 自己拼。注意 Go 的 goroutine 数量默认不受核数限制（可以开几十万个），而 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel.For</code> 默认按 CPU 核数调度线程池，<strong>要自己控制并发度</strong>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>动手前先问一句：<strong>「我的程序在等 IO 还是在算东西？」</strong>在等网络 / 数据库 → 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">async/await</code>（多个 IO 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 或 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code>）；在烧 CPU 处理大数组 / 图像 / 加密 / 计算 → 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code> 或 PLINQ。在 ASP.NET Core 的请求处理里<strong>慎用</strong> <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code>：它会占住线程池线程，高并发时可能把整个服务的线程池饿死、响应变慢。</p>
        </aside>
      </section>

      <!-- 2. Parallel.For / ForEach -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Parallel.For / Parallel.ForEach
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For(fromInclusive, toExclusive, body)</code> 把区间 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[from, to)</code> 切成若干份，交给线程池并行执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">body(i)</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEach(source, body)</code> 则是对集合里的每个元素并行执行 body。它们是<strong>同步阻塞调用</strong>（方法返回时所有迭代已完成），返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelLoopResult</code>（可看 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsCompleted</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LowestBreakIteration</code>）。下面用一个 CPU 密集的累加对比顺序循环与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 的耗时。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="forCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="forOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For(0, 4, ...)</code> 把 4 个迭代划分到多个工作线程（默认最多约 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Environment.ProcessorCount</code> 个），每个线程从内部队列取迭代执行。</li>
          <li>每个线程执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SumRange</code> 得到局部结果，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked.Add(ref parallelTotal, partial)</code> 原子合并——<strong>不能写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">parallelTotal += partial</code></strong>，那是「读-改-写」三步，多个线程交错会丢结果。</li>
          <li>某次迭代执行完，线程不会立刻销毁，而是回到线程池复用；如果某个线程任务排空，还会「偷」其他线程队列里的任务（work stealing）保持负载均衡。</li>
          <li>所有迭代完成（或有人 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">state.Break()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">state.Stop()</code>）后，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 才返回，所以后面对 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">parallelTotal</code> 的读取是安全的。</li>
        </ol>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Parallel.ForEach</strong> 的 body 可以多接收一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelLoopState</code> 参数：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">state.Break()</code> 请求在当前迭代之后停止（会记录最低的中断索引），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">state.Stop()</code> 立即停止（不保证顺序）。两者都是<strong>协作式</strong>的——正在跑的其他迭代不会被强杀，只是不再领新任务。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>body 内抛异常</strong>：Parallel 会停止派发新迭代，等已在跑的迭代结束后把异常包成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code> 抛出（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ex.Flatten().InnerExceptions</code> 可拿到全部），调用方必须 try/catch。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要在 body 里写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> lambda</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 接受的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action&lt;int&gt;</code>，写成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async i =&gt; { await ...; }</code> 会变成 <strong>async void</strong>——循环不等它完成就返回，异常也抓不到，还可能并发数失控。IO 密集请用下一节的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code>。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code> 的异常是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AggregateException</code>，不是普通异常，直接 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (FormatException)</code> 是抓不到的（它包在 Aggregate 里）；要么 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (AggregateException ae)</code> 再遍历 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ae.InnerExceptions</code>，要么用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ae.Flatten()</code>。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code> 返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ParallelLoopResult</code> 不是 Task，<strong>不能 await 它</strong>——在 UI 线程调用会卡界面，要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run(() =&gt; Parallel.For(...))</code> 包一层再 await。</p>
        </aside>
      </section>

      <!-- 3. ParallelOptions 与 ForEachAsync -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          ParallelOptions 与 Parallel.ForEachAsync
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          所有 Parallel API 都有带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelOptions</code> 的重载，它是控制并行行为的「总开关」：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">默认值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MaxDegreeOfParallelism</code></td>
                <td class="px-4 py-2 border border-slate-200">-1（≈ CPU 核数）</td>
                <td class="px-4 py-2 border border-slate-200">最多同时跑几个任务；设 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Environment.ProcessorCount</code> 或更小。设 0 或负数（除 -1）会抛 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ArgumentOutOfRangeException</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CancellationToken</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CancellationToken.None</code></td>
                <td class="px-4 py-2 border border-slate-200">取消后不再派发新迭代，并抛 <code class="bg-slate-100 px-1 rounded text-xs font-mono">OperationCanceledException</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">TaskScheduler</code></td>
                <td class="px-4 py-2 border border-slate-200">null（当前调度器）</td>
                <td class="px-4 py-2 border border-slate-200">一般不用改；特殊 UI 场景可指定</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          当任务本身是<strong>异步 IO</strong>（调用 API、查数据库、发消息），应该用 .NET 6 引入的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code>：body 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;T, CancellationToken, ValueTask&gt;</code>，可以被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>，它<strong>限制并发数</strong>（不是无限并发），并自动把并发限制内的调度做掉。下面模拟 8 个耗时 300ms 的 IO 请求：顺序 await 要 2.4 秒，限流 4 并发只要约 0.6 秒。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="forEachAsyncCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="forEachAsyncOutput" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认并发度</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 不传 options 时默认按 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Environment.ProcessorCount</code> 并发。IO 任务想开更高可以显式设 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code>，但注意下游服务的限流 / 连接池大小，别把对方打挂。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>协作取消</strong>：body 收到的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ct</code> 来自 options 的令牌，会链接到外部取消；把它继续传给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient.GetAsync</code>，取消就能立刻打断在途请求。若某个迭代抛出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> 而令牌确实已取消，整个循环会以取消结束。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不能依赖执行顺序</strong>：输出顺序、副作用顺序都不保证。需要顺序就回到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> / 普通 foreach。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>和 Task.WhenAll 的选择</strong>：任务数量少、想全部同时发起 → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll(tasks)</code> 更直接；任务很多、需要限制并发度、需要自带取消 → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code>；想边完成边处理 → 配合 Channel / 异步流。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个常见误用：① 用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEach</code> + <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Wait()</code> 去跑 IO 任务——每个线程傻等，并发度一高就把线程池打满，还可能死锁；② <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 的 body 里<strong>不要</strong>做重 CPU 计算（会占用线程池调度器的线程，影响并发效率），CPU 密集用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEach</code>。另外注意 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task</code>，一定要 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code>。</p>
        </aside>

        <div class="mb-4">
          <Code language="csharp" :code="forAsyncCode" title="Parallel.ForAsync + 取消（片段）" />
        </div>
      </section>

      <!-- 4. PLINQ 与数据分区 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          PLINQ 与数据分区
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          PLINQ（Parallel LINQ）让你在熟悉的 LINQ 查询上只加一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.AsParallel()</code>，查询就会被拆到多核上跑。它适合<strong>纯函数式、无副作用、数据量大且计算重</strong>的过滤 / 映射 / 聚合（判断质数、图像像素变换、日志解析、统计）。核心操作符：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsParallel()</code>：把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 转成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelQuery&lt;T&gt;</code>，后续运算符并行执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsOrdered()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsUnordered()</code>：并行默认<strong>不保证顺序</strong>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsOrdered()</code> 会额外做合并/重排来恢复原始顺序，有性能开销，只在真的需要顺序时才加。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsSequential()</code>：让查询后半段回到串行（例如并行算出候选集后要保序输出、或某个操作不宜并行）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithDegreeOfParallelism(n)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithCancellation(ct)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ForAll(action)</code>（并行执行副作用，注意自身要线程安全）。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="plinqCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="plinqOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">数据分区：并行是怎么切数据的</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          PLINQ 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 并不是每处理一个元素就派一次任务，而是先把数据源<strong>分区（Partitioning）</strong>：数组 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 这类支持索引的源按<strong>范围分区</strong>（如 4 个核心切成 4 段连续区间，各线程处理一大块）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>（比如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield</code> 流）只能用<strong>块分区</strong>（每个线程一次抢一小块，比如 4 个元素，抢完再抢）。分区大小影响负载均衡和调度开销；对特别大的数组还可以手动用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Partitioner.Create</code> 指定块大小，避免每元素一次委托调用。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="partitionerCode" title="Partitioner 按块处理（片段）" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>数据分区</strong>像把一摞试卷分给 4 位老师批改：直接每人拿 1/4 摞最省事（范围分区），但如果每位老师改得快慢不同，改完才能再分剩下的（块分区）能更均衡，但「分卷子」的沟通成本更高。<br/>
          <strong>AsOrdered</strong> 像 4 位老师各改各的，最后还要按学号把卷子重新排好才能统一登记——并行没变慢，但排序合并是额外开销。如果只统计总分，根本不需要管顺序。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          可以把 PLINQ 想成「自动帮你分片并汇总的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">map/filter/reduce</code>」：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">arr.filter(isPrime)</code> 像顺序 LINQ，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">arr.asParallel().filter(isPrime)</code> 像把数组切成几块丢给多个 worker 并行处理，再合并结果。前端手写这个要自己管理 worker 数量、分片大小、任务队列和结果合并，PLINQ 一行 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AsParallel()</code> 全包了——但代价是你得接受「默认不保序」和「小数据上反而慢」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>PLINQ 不是免费的：① 数据量小（比如几百个元素）或每个元素计算极轻时，切分 + 调度 + 合并的开销比计算还贵，<strong>顺序 LINQ 更快</strong>；② 查询里调用有副作用的方法（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">list.Add</code>、修改共享字段、计数器 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">count++</code>）会竞态出错，PLINQ 要求委托尽量是纯函数；③ 顺序敏感的地方（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Take</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Zip</code> / 索引相关）务必加 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AsOrdered()</code>，但别滥用，排序合并会吃掉收益；④ PLINQ 只能用于内存中的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，EF Core 的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IQueryable&lt;T&gt;</code> 要先把数据拉进内存再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AsParallel()</code>（且通常数据库自己已经并行，没意义）。</p>
        </aside>
      </section>

      <!-- 5. 线程安全与共享状态 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          线程安全与共享状态陷阱
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          并行代码 90% 的 bug 出在<strong>多个线程同时读写同一份状态</strong>。典型竞态（race condition）：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sum++</code> 编译成「读取 → 加一 → 写回」三步，两个线程可能读到同一个旧值，各自加一后写回，少加一次；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;.Add</code> 内部是「数组扩容 + 写元素 + 更新 size」，并发调用可能导致越界、数据丢失甚至抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IndexOutOfRangeException</code>。解决思路从优到劣：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>最好：不共享</strong>——每个迭代只读输入、只写自己的局部变量，最后再合并。</li>
          <li><strong>线程本地累加</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localInit</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localFinally</code>：每个线程维护自己的累加器，结束时用一次原子操作合并到总结果——几乎没有竞争。</li>
          <li><strong>原子操作</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked.Increment</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked.Add</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked.CompareExchange</code>，适合单个数字计数器，高频用会有缓存行竞争。</li>
          <li><strong>锁</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock (gate) { ... }</code>，锁内代码必须<strong>极短</strong>（不要 IO、不要长计算、不要嵌套多把锁），否则并行退化成串行。</li>
          <li><strong>并发集合</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentDictionary&lt;K,V&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentBag&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentQueue&lt;T&gt;</code>，多个线程同时增删改时用它们替代普通集合。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="sharedStateCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="sharedStateOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>竞态 bug 最坑的地方是<strong>「测试时跑对了」</strong>：某个 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">badSum++</code> 循环次数不太大、机器负载不高时可能碰巧每次都是 100000；一旦线上并发升高或换了机器，结果就开始偶发偏差。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">volatile</code> 只能保证可见性、<strong>不能</strong>保证 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">++</code> 的原子性，别拿它当并发计数器；在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 块里也<strong>不能</strong>写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code>（编译错误 CS1996），异步场景要互斥请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim.WaitAsync</code>。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写并行代码优先追求<strong>「无共享」</strong>：循环体只读输入、写局部变量，结果通过 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For&lt;TLocal&gt;</code> 的线程本地累加或 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ConcurrentBag</code> 汇总；必须共享的单个整数用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>；锁只保护<strong>最小临界区</strong>；PLINQ 查询里绝不写副作用（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Select</code> / <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Where</code> 只做纯计算），需要副作用时先投影成结果再在循环外统一处理。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          竞态、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Interlocked</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">lock</code> 在 Go 里分别对应 data race、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">atomic.AddInt64</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.Mutex</code>；并发安全集合对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.Map</code>（或 channel 串行化）。关键差别是：Go 有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go run -race</code> 竞争检测器，能大概率抓出数据竞争；C# 没有等价的官方运行时检测器，只能靠代码审查和纪律（或加锁 / 原子操作）。另外 Go 更鼓励「通过通信共享内存」（channel），C# 则是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel</code> + 线程本地累加来避免共享。
          </p>
        </aside>
      </section>

      <!-- 6. 性能测量与调优 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          性能测量与调优 · 何时不该并行
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「并行一定更快」是错觉。并行加速受 <strong>Amdahl 定律</strong>约束：如果 90% 的工作能并行、10% 必须串行，即使无限多核，最高也只能快 10 倍；再加上每次并行的<strong>调度 / 分区 / 合并开销</strong>和<strong>内存带宽</strong>瓶颈，常见实用加速比在 2~6 倍。测量时注意：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先预热（JIT）再计时</strong>：第一次调用会触发方法 JIT 编译，计入耗时会严重失真；要么先跑一遍再 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stopwatch.Restart()</code>，要么用 <strong>BenchmarkDotNet</strong> 做专业基准测试（自动预热、多轮统计、防死代码消除）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>看核心数</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Environment.ProcessorCount</code> 决定理论上限；容器里受 CPU quota 限制时它可能不准，要配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code> 显式限制，避免和同机其他服务争抢。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>控制变量</strong>：测之前确认不是 Debug 构建（用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run -c Release</code>），避免同时跑其他重任务；多次运行取中位数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>调并发度</strong>：CPU 密集默认 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism = Environment.ProcessorCount</code> 附近；超线程机器可能 1x 核数更稳；同时混有 IO 时可略调高。调优靠测，不靠猜。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>减少分配与共享</strong>：循环体内避免创建大量临时对象；优先使用线程本地累加，而不是每迭代抢一次锁；大数组按块处理减少委托调用次数。</span></li>
        </ul>

        <h3 class="text-slate-800 font-semibold mb-2 mt-4">何时不该并行</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工作项太细小</strong>：每个迭代只有几纳秒（比如简单加法），调度开销远大于计算本身，并行会更慢。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>强依赖共享可变状态</strong>：每一步都要读写同一字典 / 列表，锁竞争会把并行抵消掉。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>本质是 IO 等待</strong>：调接口、读写磁盘、等数据库——用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code>，别用阻塞版 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结果必须严格保序</strong>且顺序敏感：并行 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsOrdered</code> / 排序合并的开销可能抵消收益，顺序执行更简单。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>服务端请求路径里</strong>：ASP.NET Core 每个请求已经占线程池线程，再在请求里跑满核 CPU 并行会抢其他请求资源、拖高尾延迟。CPU 密集任务应放到后台队列 / 单独 worker，再按需限流。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据规模太小</strong>：几百几千个元素启动 PLINQ 不划算，先用普通 LINQ，真到瓶颈再上。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调优顺序永远是「<strong>先算法，再架构，最后并行</strong>」：把 O(n²) 改成 O(n log n) 的收益往往远大于从 1 核跑到 8 核（上限 8 倍且常打折）。用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet-counters</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet-trace</code>、BenchmarkDotNet 先量化瓶颈在哪，再决定是否并行。</p>
        </aside>
      </section>

      <!-- 7. 对比 Go goroutine + errgroup -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          与 Go goroutine + errgroup 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 和 Go 都能并发利用多核，但哲学不同：C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel</code> 是「数据并行」——你声明要对一段数据或集合做什么，运行库负责切分和调度；Go 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errgroup</code> 是「任务并行」——你显式起 goroutine，自己组织每个任务，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SetLimit</code> 限流、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ctx</code> 传播取消。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">并行遍历</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.For / ForEach</code></td>
                <td class="px-4 py-2 border border-slate-200">for + <code class="bg-slate-100 px-1 rounded text-xs font-mono">go func()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">errgroup.Go</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">限制并发度</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ParallelOptions.MaxDegreeOfParallelism</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">errgroup.SetLimit(n)</code> / 带缓冲 channel 做信号量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CancellationTokenSource.Token</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">ParallelOptions.CancellationToken</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">context.WithCancel</code> + 检查 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ctx.Done()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">等待全部完成</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.For</code> 阻塞返回 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">await Parallel.ForEachAsync</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">g.Wait()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">wg.Wait()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">错误传播</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AggregateException</code> 收集多个异常</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">errgroup</code> 只返回第一个非 nil error，并取消其余任务</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">数据并行查询</td>
                <td class="px-4 py-2 border border-slate-200">PLINQ <code class="bg-slate-100 px-1 rounded text-xs font-mono">AsParallel()</code>，语言内建</td>
                <td class="px-4 py-2 border border-slate-200">无标准库同款，手写 worker pool + channel</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">默认并发模型</td>
                <td class="px-4 py-2 border border-slate-200">ThreadPool，默认约 CPU 核数</td>
                <td class="px-4 py-2 border border-slate-200">M:N 调度，goroutine 默认不限数量</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="go" :code="goErrgroupCode" title="main.go（对比参照）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="goErrgroupOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对照 C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync(ids, options, async (id, ct) =&gt; ...)</code>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">g.SetLimit(4)</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism = 4</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errgroup.WithContext</code> ≈ 外部 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">g.Wait()</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Parallel.ForEachAsync</code>。一个明显差异：<strong>errgroup 里任何一个任务返回 error，会自动取消整个 group 的 context</strong>，其余任务能感知并尽快退出；C# 的 Parallel 默认不会因一个迭代异常就自动取消其他迭代（只会停止派发新迭代），要做到「一处出错、全部取消」需要自己在 catch 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">cts.Cancel()</code>。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          从 Go 视角看 C#：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel.ForEachAsync</code> 几乎就是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">SetLimit</code> 的内置版本，只是把「起 goroutine 的循环」和「任务函数」合成了一次调用；PLINQ 则更像 Go 里「扇出（fan-out）worker pool + 扇入（fan-in）结果 channel」的手写模式的声明式封装。如果你在 Go 里用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">for _, x := range items { g.Go(...) }</code> 处理一批独立任务，在 C# 里对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel.ForEachAsync(items, ...)</code> 最贴近。
          </p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误清单
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并行循环里修改共享变量 / 普通 List</strong>：结果丢数据或抛异常，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code> / 线程本地累加 / 并发集合。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Parallel.For 里写 async lambda</strong>：变成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void</code>，循环不等完成就返回、异常逃逸。改 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拿 Parallel.For 跑 IO / 阻塞调用</strong>：线程数被占满甚至死锁；IO 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>PLINQ 查询里有副作用</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Select(x =&gt; { count++; return x; })</code> 计数器乱掉；查询保持纯函数，副作用放 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ForAll</code> 或之后处理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>依赖 PLINQ 默认顺序</strong>：忘了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsOrdered()</code> 导致输出顺序不定；反过来每处都加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsOrdered()</code> 又白白损失性能——按需选择。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>捕获 AggregateException 姿势不对 / 忘记 catch</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 抛的是聚合异常，要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Flatten()</code> 或遍历 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerExceptions</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 记得 await。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>MaxDegreeOfParallelism 设得过大 / 等于 0</strong>：设 0 直接抛异常；设几百只会造成线程争抢和内存膨胀；容器环境要按 CPU 配额设。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用 Debug 构建或单次 Stopwatch 下结论</strong>：JIT 预热、GC、机器负载都会干扰；用 Release + 多轮取中位数或 BenchmarkDotNet。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>小数据也强上 PLINQ</strong>：数据少、计算轻时串行更快，先用普通 LINQ 跑通、有 profiling 证据再并行。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="mistakeCode" title="常见错误对照（片段）" />
        </div>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API / 概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.For / ForEach</code></td><td class="px-4 py-2 border border-slate-200">CPU 密集循环并行，同步阻塞，返回 ParallelLoopResult</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Parallel.ForEachAsync</code></td><td class="px-4 py-2 border border-slate-200">异步 IO 并发 + 并发度限制 + 取消，可 await</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ParallelOptions</code></td><td class="px-4 py-2 border border-slate-200">MaxDegreeOfParallelism / CancellationToken / TaskScheduler</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">AsParallel / AsOrdered / AsSequential</code></td><td class="px-4 py-2 border border-slate-200">开启 PLINQ / 保序（有开销）/ 退回串行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Interlocked / lock / Concurrent*</code></td><td class="px-4 py-2 border border-slate-200">原子操作 / 临界区 / 线程安全集合</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">localInit / localFinally</code></td><td class="px-4 py-2 border border-slate-200">线程本地累加，最后合并，减少竞争</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Partitioner.Create</code></td><td class="px-4 py-2 border border-slate-200">按块分区，降低大数据的调度与委托开销</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">BenchmarkDotNet / Stopwatch</code></td><td class="px-4 py-2 border border-slate-200">测量加速比，Release + 预热 + 多轮</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心区分</strong>：等 IO → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code>（异步流 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ForEachAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code>）；烧 CPU → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PLINQ</code>。混用是最大的坑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并行三原则</strong>：任务彼此独立、尽量不共享可变状态、测了再决定要不要并行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对比 Go</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errgroup</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SetLimit</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.Context</code>；PLINQ ≈ 声明式的 worker pool，Go 里要手写 channel 扇出/扇入。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 阶段 6 完结：</strong>异步流解决「等待 IO 时不堵线程、流式处理」，Parallel / PLINQ 解决「CPU 多核并行」。下一阶段进入 <strong>C# 10-13 新特性</strong>：记录结构、全局 using、主构造函数、集合表达式、原始字符串、必需成员、模式匹配增强，以及 .NET 现代工程化——让前面学到的语法写得更简洁。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-6-7-async-streams'" text="← 上一节：异步流 IAsyncEnumerable" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-7-1-modern-csharp'" text="下一节：C# 10-13 新特性 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "并行 vs 异步" },
  { id: "sec-2", name: "Parallel.For / ForEach" },
  { id: "sec-3", name: "ParallelOptions 与 ForEachAsync" },
  { id: "sec-4", name: "PLINQ 与数据分区" },
  { id: "sec-5", name: "线程安全与共享状态" },
  { id: "sec-6", name: "性能测量与调优" },
  { id: "sec-7", name: "对比 Go errgroup" },
  { id: "sec-8", name: "常见错误清单" },
  { id: "sec-9", name: "小结" },
]

const forCode = `using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

// 模拟 CPU 密集计算：求区间内平方数之和的变体
static long SumRange(int start, int end)
{
    long sum = 0;
    for (int i = start; i < end; i++)
    {
        long x = (long)i * i;
        sum += x % 1_000_000_007;   // 取模防止溢出，同时保证真实计算量
    }
    return sum;
}

const int Chunk = 10_000_000;
Console.WriteLine($"CPU 逻辑核心数: {Environment.ProcessorCount}");

// ① 顺序循环
var sw = Stopwatch.StartNew();
long total = 0;
for (int i = 0; i < 4; i++)
    total += SumRange(i * Chunk, (i + 1) * Chunk);
sw.Stop();
Console.WriteLine($"顺序: 耗时={sw.ElapsedMilliseconds}ms");

// ② Parallel.For：4 个区间同时算
sw.Restart();
long parallelTotal = 0;
Parallel.For(0, 4, i =>
{
    long partial = SumRange(i * Chunk, (i + 1) * Chunk);
    Interlocked.Add(ref parallelTotal, partial);   // 原子累加，避免竞态
});
sw.Stop();
Console.WriteLine($"并行: 耗时={sw.ElapsedMilliseconds}ms");
Console.WriteLine($"结果一致: {total == parallelTotal}");`

const forOutput = `$ dotnet run -c Release
CPU 逻辑核心数: 8
顺序: 耗时=412ms
并行: 耗时=118ms
结果一致: True
（耗时因机器核数和负载不同而异；核心越多加速越明显，但一般达不到线性 4 倍）`

const forEachAsyncCode = `using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

static async Task<string> FetchAsync(int id, CancellationToken ct)
{
    await Task.Delay(300, ct);   // 模拟 HTTP / 数据库 IO
    return $"数据-{id}";
}

int[] ids = [1, 2, 3, 4, 5, 6, 7, 8];

// ① 顺序 await：总耗时约 8 × 300ms = 2400ms
var sw = Stopwatch.StartNew();
foreach (int id in ids)
    Console.WriteLine("顺序: " + await FetchAsync(id, CancellationToken.None));
Console.WriteLine($"顺序耗时: {sw.ElapsedMilliseconds}ms");

// ② Parallel.ForEachAsync：最多 4 个并发，总耗时约 2 轮 × 300ms = 600ms
sw.Restart();
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 4,
    CancellationToken = CancellationToken.None,
};

await Parallel.ForEachAsync(ids, options, async (id, ct) =>
{
    string data = await FetchAsync(id, ct);
    Console.WriteLine($"并行: {data}");
});
Console.WriteLine($"并行耗时: {sw.ElapsedMilliseconds}ms");`

const forEachAsyncOutput = `$ dotnet run -c Release
顺序: 数据-1
顺序: 数据-2
...
顺序: 数据-8
顺序耗时: 2410ms
并行: 数据-2
并行: 数据-1
并行: 数据-3
并行: 数据-4
并行: 数据-6
并行: 数据-5
并行: 数据-8
并行: 数据-7
并行耗时: 607ms
（并行输出顺序不固定，取决于每个任务的完成时机）`

const forAsyncCode = `using System;
using System.Threading;
using System.Threading.Tasks;

// .NET 8+ 提供 Parallel.ForAsync：按索引并行执行异步任务
using var cts = new CancellationTokenSource();
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 2,
    CancellationToken = cts.Token,
};

try
{
    await Parallel.ForAsync(0, 1000, options, async (i, ct) =>
    {
        await Task.Delay(10, ct);
        if (i == 5)
            cts.Cancel();   // 模拟外部取消（例如客户端断开连接）
    });
}
catch (OperationCanceledException)
{
    Console.WriteLine("并行循环已取消");
}`

const plinqCode = `using System;
using System.Diagnostics;
using System.Linq;

static bool IsPrime(int n)
{
    if (n < 2) return false;
    for (int i = 2; (long)i * i <= n; i++)
        if (n % i == 0) return false;
    return true;
}

var numbers = Enumerable.Range(1, 2_000_000).ToArray();

// ① 顺序 LINQ
var sw = Stopwatch.StartNew();
var seqPrimes = numbers.Where(IsPrime).ToList();
sw.Stop();
Console.WriteLine($"顺序: 素数数量={seqPrimes.Count}, 耗时={sw.ElapsedMilliseconds}ms");

// ② PLINQ：只加一个 AsParallel()
sw.Restart();
var parPrimes = numbers.AsParallel()
    .Where(IsPrime)
    .ToList();
sw.Stop();
Console.WriteLine($"PLINQ: 素数数量={parPrimes.Count}, 耗时={sw.ElapsedMilliseconds}ms");
Console.WriteLine($"结果一致: {seqPrimes.Count == parPrimes.Count}");

// ③ AsOrdered：并行计算但保证输出顺序
var ordered = numbers.AsParallel().AsOrdered()
    .Where(IsPrime)
    .Take(10)
    .ToArray();
Console.WriteLine("前 10 个素数(有序): " + string.Join(", ", ordered));

// ④ 默认无序：Take(10) 不保证取到最小的 10 个
var unordered = numbers.AsParallel()
    .Where(IsPrime)
    .Take(10)
    .ToArray();
Console.WriteLine("取 10 个素数(无序): " + string.Join(", ", unordered));`

const plinqOutput = `$ dotnet run -c Release
顺序: 素数数量=148933, 耗时=1240ms
PLINQ: 素数数量=148933, 耗时=318ms
结果一致: True
前 10 个素数(有序): 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
取 10 个素数(无序): 2, 3, 5, 7, 11, 13, 17, 19, 23, 29
（耗时因机器而异；无序查询的结果不保证顺序，这次碰巧从小到大，不能依赖）`

const partitionerCode = `using System.Collections.Concurrent;
using System.Threading.Tasks;

// 手动按块分区：每 10 万个元素为一组，减少每次迭代的调度 / 委托开销
Parallel.ForEach(
    Partitioner.Create(0, data.Length, 100_000),
    range =>
    {
        for (int i = range.Item1; i < range.Item2; i++)
        {
            Process(data[i]);   // range.Item1 / Item2 是本块的起止下标
        }
    });`

const sharedStateCode = `using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

// ❌ 错误：多个线程同时 sum++ / list.Add
int badSum = 0;
Parallel.For(0, 100_000, i => badSum++);
Console.WriteLine($"❌ 直接 ++: {badSum}（期望 100000，实际往往偏小）");

// ✅ 方案一：Interlocked 原子操作
int goodSum = 0;
Parallel.For(0, 100_000, i => Interlocked.Increment(ref goodSum));
Console.WriteLine($"✅ Interlocked.Increment: {goodSum}");

// ✅ 方案二：每个线程本地累加，最后合并（localInit / localFinally）
long threadLocalSum = 0;
Parallel.For(
    0,
    100_000,
    localInit: () => 0L,
    body: (i, state, local) => local + i,
    localFinally: local => Interlocked.Add(ref threadLocalSum, local));
Console.WriteLine($"✅ 线程本地累加: {threadLocalSum}");

// ✅ 方案三：锁保护非线程安全集合
var result = new List<int>();
object gate = new();
Parallel.For(0, 1000, i =>
{
    lock (gate)
    {
        if (i % 100 == 0) result.Add(i);
    }
});
result.Sort();
Console.WriteLine($"lock 保护 List: {result.Count} 个 -> {string.Join(",", result)}");`

const sharedStateOutput = `$ dotnet run -c Release
❌ 直接 ++: 84317（期望 100000，实际往往偏小；每次运行都可能不同，偶尔也会碰巧正确）
✅ Interlocked.Increment: 100000
✅ 线程本地累加: 4999950000
lock 保护 List: 10 个 -> 0,100,200,300,400,500,600,700,800,900`

const goErrgroupCode = `package main

import (
	"context"
	"fmt"

	"golang.org/x/sync/errgroup"
)

func main() {
	// WithContext：任意任务返回 error 时自动取消 ctx
	g, ctx := errgroup.WithContext(context.Background())
	g.SetLimit(4) // 对应 MaxDegreeOfParallelism = 4

	for i := 0; i < 8; i++ {
		i := i
		g.Go(func() error {
			select {
			case <-ctx.Done():
				return ctx.Err() // 对应 CancellationToken 被取消
			default:
			}

			// 模拟耗时任务
			fmt.Printf("处理任务 %d\\n", i)
			return nil
		})
	}

	if err := g.Wait(); err != nil { // 等待全部完成，返回第一个错误
		fmt.Println("出错:", err)
		return
	}
	fmt.Println("全部完成")
}`

const goErrgroupOutput = `$ go run .
处理任务 1
处理任务 0
处理任务 2
处理任务 3
处理任务 5
处理任务 4
处理任务 7
处理任务 6
全部完成
（并发执行顺序不固定，仅示意；SetLimit(4) 保证同时最多 4 个任务）`

const mistakeCode = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

// ❌ 1. Parallel.For 中用 async lambda → async void，循环提前返回
// Parallel.For(0, 10, async i =>
// {
//     await Task.Delay(100);   // 编译器不会等它完成！
//     Console.WriteLine(i);
// });

// ✅ 应该用 Parallel.ForEachAsync（可以 await，且限制并发）
await Parallel.ForEachAsync(
    Enumerable.Range(0, 10),
    new ParallelOptions { MaxDegreeOfParallelism = 4 },
    async (i, ct) =>
    {
        await Task.Delay(100, ct);
        Console.WriteLine(i);
    });

// ❌ 2. 迭代中的异常被忽略 / 捕获类型不对
try
{
    Parallel.For(0, 10, i =>
    {
        if (i == 3) throw new InvalidOperationException("故意的错误");
    });
}
catch (AggregateException ae)   // Parallel.For 抛的是聚合异常
{
    foreach (var inner in ae.Flatten().InnerExceptions)
        Console.WriteLine("捕获: " + inner.Message);
}

// ❌ 3. PLINQ 查询中修改共享状态（竞态，结果不可预测）
int count = 0;
// var bad = nums.AsParallel().Where(x => { count++; return x > 0; }).ToList();
// ✅ 纯函数过滤，结果长度直接取 Count
// var good = nums.AsParallel().Where(x => x > 0).ToList();`

// 说明：mistakeCode 中注释掉的错误写法仅用于对照演示
</script>

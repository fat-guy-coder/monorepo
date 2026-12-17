<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧵 线程与线程池</h1>
          <p class="text-sm text-slate-500 mt-1">Thread 基础 · 前台/后台线程 · Join/IsAlive · ThreadPool 原理 · Task.Run · I/O 与 CPU 密集 · Parallel · 线程安全 · 对比 Go GMP</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第4节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么还要理解线程 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          从 Task 到线程：为什么还要理解线程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前几节我们一直在和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code> 打交道，好像「异步」和「线程」是两回事。其实底层只有两种资源：<strong>线程</strong>（操作系统调度的执行单元）和<strong>等待中的 I/O</strong>（不需要线程主动运行，等硬件/内核通知即可）。理解线程，你才能回答三个关键问题：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CPU 密集的活儿该丢给谁？</strong>——线程池（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel</code>），因为真要把 CPU 用起来必须有人占着核。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>I/O 密集的活儿为什么不该占线程？</strong>——网络/磁盘/数据库等待期间线程可以空出来服务别人；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code> 正是让线程在等待期间被释放的机制。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>什么时候需要自己 new 一个 Thread？</strong>——几乎只在「长时间常驻、不能被线程池复用打断」的场景（比如专用循环、STA 组件宿主）。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          另外，多线程带来了<strong>并发共享状态</strong>的问题：两个线程同时改同一个变量会发生什么？<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentBag</code> 分别在什么层次解决它？本节把这些串起来，下一节再深入锁与同步原语。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread</code></td>
                <td class="px-4 py-2 border border-slate-200">OS 级线程，独立调用栈，由内核抢占式调度</td>
                <td class="px-4 py-2 border border-slate-200">常驻后台循环、专用宿主线程、需要线程属性控制</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadPool</code></td>
                <td class="px-4 py-2 border border-slate-200">运行时维护的一批可复用工作线程 + 任务队列</td>
                <td class="px-4 py-2 border border-slate-200">托管短任务、不直接手写，通常通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 使用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code></td>
                <td class="px-4 py-2 border border-slate-200">异步操作抽象；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 把同步委托排进线程池</td>
                <td class="px-4 py-2 border border-slate-200">CPU 密集短任务、把同步 API 包成可等待</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code></td>
                <td class="px-4 py-2 border border-slate-200">编译器的状态机，让等待 I/O 时不占用线程</td>
                <td class="px-4 py-2 border border-slate-200">HTTP、数据库、文件、队列等 I/O 操作</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel</code></td>
                <td class="px-4 py-2 border border-slate-200">基于线程池的数据并行封装（循环/集合）</td>
                <td class="px-4 py-2 border border-slate-200">批量 CPU 计算、图像处理、大数据分片</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>线程</strong>像餐厅里雇来的全职厨师：每个厨师有自己的工位（栈）、能同时做菜（占用 CPU 核），但雇人成本高（创建/销毁线程要内核参与，还要预留约 1MB 栈空间）。<br/>
          <strong>线程池</strong>像餐厅后厨的固定帮厨团队：单子来了就排到出单口（任务队列），谁空谁接单，人不够时经理慢慢加人（爬山算法），不忙时人留在后厨待命而不是立刻炒鱿鱼。<br/>
          <strong>async/await</strong>像点了需要长时间炖的汤：厨师把汤放上灶台设好定时器（发起异步 I/O），然后<strong>离开灶台去接别的单</strong>；汤好了厨房响起提示（内核完成通知），有空的人再回来继续调味（续体）。如果厨师傻站在灶台前等汤炖好（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> / 同步阻塞调用），那这个厨师就白白被占住了。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          浏览器的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise</code> + 事件循环根本不会为一次 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch</code> 新开线程——等待网络时主线程在跑别的任务，网络好了回调进微任务队列；这就像 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">async/await</code> 等待 I/O 时不占线程。<br/>
          只有真要做 CPU 密集计算时，JS 才需要 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Worker()</code> / Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">worker_threads</code>——对应 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.Run</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Thread</code>。区别是 Node 的 worker 是重量的、带独立隔离环境的线程；C# 线程共享同一进程内存，直接传引用，效率高但也更容易写出数据竞争。<br/>
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go func()</code> 启动的是<strong>goroutine</strong>，不是 OS 线程：初始栈只有 2KB、可增长，由 Go 运行时自己的调度器（GMP 模型）调度到少量 OS 线程上复用。C# 没有用户态 goroutine，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Thread</code> 是真正的 OS 线程，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Run</code> 则把工作交给 CLR 线程池。所以 Go 里随手起十万个 goroutine 很常见，C# 里随手 new 十万个 Thread 会直接 OOM/卡死——需要用线程池或异步。<br/>
          还有一个关键差异：Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">time.Sleep</code> / 阻塞 channel 只会让当前 goroutine 挂起，OS 线程去跑别的 goroutine；C# 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> 会真的把整个 OS 线程睡住。<code class="bg-teal-100 text-teal-700 px-1.5 py-0.5 rounded text-xs">Task.Delay</code> + <code class="bg-teal-100 text-teal-700 px-1.5 py-0.5 rounded text-xs">await</code> 才对应 Go 的 <code class="bg-teal-100 text-teal-700 px-1.5 py-0.5 rounded text-xs">time.Sleep</code> 语义。
          </p>
        </aside>
      </section>

      <!-- 2. Thread 类基础 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Thread 类基础与前台/后台线程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Thread(...)</code> 创建一个 OS 线程对象，传入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadStart</code>（无参）或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParameterizedThreadStart</code>（带一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object?</code> 参数）委托。<strong>创建 ≠ 启动</strong>：调 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Start()</code> 后线程才真正开始执行，之前可以设置 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Name</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsBackground</code>、优先级等属性。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>前台线程（IsBackground = false，默认）</strong>：只要还有一个前台线程活着，进程就不会退出。主线程本身也是前台线程。适合「必须跑完才允许程序结束」的工作。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后台线程（IsBackground = true）</strong>：所有前台线程都结束后，运行时直接终止所有后台线程并退出进程——后台线程没有机会执行 finally 或收尾代码。适合监控、心跳、缓存清理这类「程序都要走了就别管了」的工作。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>线程池里的线程都是后台线程</strong>：这也解释了为什么「主线程退出后，一个没 await 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 可能来不及跑完」。控制台程序想等某个工作完成，要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Join</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Name</strong>：仅用于调试，默认 null；设置后再改为无效，一般创建后立刻命名好（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"Worker-A"</code>），日志里一眼看出是谁。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="basicThreadCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="basicThreadOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>Thread 委托里未处理的异常会直接终止整个进程</strong>（.NET Core+ 默认行为，无法像 Task 那样被 await 捕获），务必在入口处 try/catch，或者干脆用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 让异常进入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task</code> 再统一 await 处理。②<strong>创建 Thread 很贵</strong>：每个线程要预留约 1MB 栈空间和内核对象，切换还要内核态调度；不要「每个请求 new 一个 Thread」或循环里 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new Thread</code> 上千个。③<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IsBackground</code> 必须在线程启动前设置，启动后修改会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>；<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Name</code> 也只能在线程启动前设置一次。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Thread.CurrentThread</code> 拿到的是<strong>当前正在执行这段代码的线程</strong>，不是「主线程」。在 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 方法里 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await</code> 前后它可能指向不同线程（线程池调度），所以不要用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ManagedThreadId</code> 判断「是不是同一个执行上下文」——用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">AsyncLocal&lt;T&gt;</code> 或同步上下文才靠谱。</p>
        </aside>
      </section>

      <!-- 3. Sleep / Join / IsAlive -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Thread.Sleep / Join / IsAlive 与协作式停止
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          生命周期相关的方法就三个核心：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep(ms)</code> 让当前线程休眠指定毫秒（期间不占 CPU，但线程被占着无法干别的活）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsAlive</code> 表示线程是否已经 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Start()</code> 且尚未结束（注意：<strong>还没 Start 的新线程 IsAlive 也是 false</strong>）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Join()</code> 阻塞当前线程直到目标线程结束，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Join(int ms)</code> 最多等 ms 毫秒，返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">true</code> 表示目标线程已结束、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">false</code> 表示超时了。</p>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">怎么让线程「停下来」？</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET Core / .NET 5+ 没有安全可用的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Abort()</code>（调用抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PlatformNotSupportedException</code>），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Interrupt()</code> 也只是在 Sleep/Wait 时注入异常，容易把清理逻辑打断，不推荐。正确做法和上一节一致：<strong>协作式停止</strong>——给线程传一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code>（或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">volatile bool</code> 停止标志），线程循环时检查，退出前做完清理。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="lifecycleCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="lifecycleOutput" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="joinTimeoutCode" title="Program.cs（Join 超时别再等）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="joinTimeoutOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">thread.Join()</code> 很像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await promise</code>——「等这个任务结束再往下走」；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">thread.Join(200)</code> 像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.race([p, timeout(200)])</code>——最多等 200ms，但区别是 Join 超时只是<strong>不继续等</strong>，不会取消目标线程（它还在后台继续跑）。<br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> 像 JS 里没有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await</code> 的忙等/同步阻塞——在浏览器主线程上写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">while (Date.now() &lt; end) {}</code> 会卡死页面；在 C# 的 async 方法里写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> 一样会把线程池线程占死。用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await Task.Delay(ms)</code>（像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">setTimeout</code> 被 Promise 包装）才能释放线程。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>不要在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 方法里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code></strong> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">thread.Join()</code>：异步方法的意义就是让出线程，你在这里一阻塞，高并发下线程池会被瞬间占满（线程饥饿），吞吐量断崖下跌；应改为 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay</code> / 等待 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task</code>。②<strong>不要在 UI 线程同步等待后台线程又让后台线程 Invoke 回 UI 线程</strong>（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Join</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code> + 跨线程更新控件），经典死锁；用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async/await</code> 回到 UI 上下文。③<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Join</code> 的目标线程如果上抛未处理异常，异常不会通过 Join 传给你，而是直接弄崩进程；<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Join()</code> 对未启动线程调用会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ThreadStateException</code>，别对没 Start 的线程 Join。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>如果只是想「并行跑一个短任务并等待结果」，<strong>优先用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Run(...)</code> 而不是 new Thread + Join</strong>：线程池复用线程、异常自动装进 Task、还能和 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">WhenAll</code> / <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 无缝组合。只有「长时间常驻、独占线程」时再考虑独立 Thread，并且设 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IsBackground = true</code>、配好停止令牌。</p>
        </aside>
      </section>

      <!-- 4. ThreadPool 原理 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          线程池 ThreadPool 原理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          既然线程那么贵，而服务器的请求/任务又源源不断，最合理的做法就是<strong>把线程复用起来</strong>。.NET 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadPool</code> 是进程级全局的线程池，每个 .NET 进程（每个线程）默认都有一份，由 CLR 自动管理：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>你提交的工作项（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadPool.QueueUserWorkItem</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 等）进入全局/本地工作队列。</li>
          <li>线程池里有若干空闲工作线程，谁空闲谁从队列取任务；队列按「本地队列 + 工作窃取（work stealing）」组织，减少锁竞争。</li>
          <li><strong>最小线程数</strong>默认等于逻辑 CPU 核数（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadPool.GetMinThreads</code> 可查），保证启动时立刻有足够并行度。</li>
          <li>当任务排队、所有线程都忙时，线程池用<strong>爬山算法（hill climbing）</strong>逐渐加线程：通常每秒只增加 1 个左右，观察吞吐是否提升，直到达到最大线程数或不再划算——所以突然涌入大量<strong>阻塞型</strong>任务时，线程池跟不上，会看到请求延迟飙升。</li>
          <li>任务完成后线程不销毁，回到池里待命；空闲久了可能被回收（保持少量缓存）。</li>
          <li>真正的异步 I/O（网络、磁盘、管道）由操作系统完成端口/事件机制（Windows IOCP、Linux epoll）通知，<strong>等待期间不占线程池线程</strong>——这就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code> 高并发的基础。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="threadPoolCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="threadPoolOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          爬山算法像客服中心排班：一开始按核数配 8 个客服（最小线程数）；电话突然暴增、排队很长时，主管不会瞬间招 500 人（那样成本爆炸且可能只是临时高峰），而是每过一阵加一个人，观察排队有没有变短——如果加了人队列还是长，说明瓶颈在别处（比如大家都在傻等客户核实信息，对应代码里的同步阻塞），继续加人只会更糟。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node.js 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">libuv</code> 也有一个默认 4 线程的线程池（用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">UV_THREADPOOL_SIZE</code> 调整），专门处理 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">crypto</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">dns.lookup</code> 等没有原生异步接口的操作——这就是「线程池」的概念；而 Node 的网络 I/O 走 epoll/kqueue + 事件循环，不占线程池，对应 C# 的 async socket I/O 不占线程池。浏览器里虽然你写不了线程池，但浏览器内部也是固定数量的渲染/IO 线程池在干活。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 运行时的调度器相当于把「线程池 + 任务队列 + 调度」内置成了 GMP：<strong>G</strong> 是 goroutine（任务）、<strong>M</strong> 是 OS 线程（工作线程）、<strong>P</strong> 是处理器上下文（逻辑执行槽，数量默认是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">GOMAXPROCS</code>）。Go 按需创建 M、自带本地运行队列和 work stealing，这一点和 .NET 线程池很像。区别在于 Go 的调度单位是廉价的 goroutine，你写的同步风格代码阻塞在 channel/netpoll 上时会被运行时自动挂起并换别的 G 上线程；.NET 的线程池调度单位是 OS 线程，要释放线程必须显式 <code class="bg-teal-100 text-teal-700 px-1.5 py-0.5 rounded text-xs">await</code> 真正的异步 API（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">HttpClient</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Delay</code>、EF Core 异步等）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>线程饥饿（thread starvation）</strong>：如果几十个任务在线程池里同步阻塞（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>、同步 HTTP、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code>、长时间锁等待），线程池要慢慢加线程，新增请求只能干等——你以为高并发靠线程池扛，其实全在排队。②不要随便调大 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ThreadPool.SetMinThreads</code> 来「治标」：它能让线程立刻可用，但掩盖了应该改 async 的根本问题，还会增加内存和上下文切换开销；只对确实有突发同步阻塞的遗留代码临时缓解。③<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">QueueUserWorkItem</code> 返回的是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">bool</code>（能否入队）而不是可以等待完成的对象；要等待结果或捕获异常请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code>。</p>
        </aside>
      </section>

      <!-- 5. Task.Run 与线程池 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Task.Run 与线程池
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          日常写业务代码几乎不直接碰 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadPool.QueueUserWorkItem</code>，而是用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code>：它把委托排进线程池，同时给你一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 用来 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>、组合、取消、捕获异常。几个关键认知：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.Run 的默认调度器是线程池</strong>：委托在某个线程池工作线程上同步执行。如果委托是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> 的，等到达第一个真正的异步等待（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay</code> / HTTP / DB）时，当前线程就被还回线程池，之后续体再由线程池安排——<strong>可能换成另一个线程</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>LongRunning 选项</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Factory.StartNew(work, CancellationToken.None, TaskCreationOptions.LongRunning, TaskScheduler.Default)</code> 会为委托创建一个<strong>专用线程</strong>而不是占用线程池（等价于 new Thread 但保留 Task 的异常/等待语义）。适合持续数秒以上、一直占着 CPU 或长时间阻塞的常驻任务。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.Run 不是取消的魔法</strong>：如上一节所说，传进 Task.Run 的 token 只影响「还没开始就被取消」的情况，委托开始后需要自己检查 token。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要用 Task.Run 包装纯异步 I/O</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run(async () =&gt; await http.GetAsync(...))</code> 只是把「发起请求」这一步丢到线程池，没有任何收益，反而多一次调度；直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await http.GetAsync(...)</code> 即可。Task.Run 的用武之地是<strong>同步的、CPU 密集的</strong>代码，或只有同步 API 的遗留库。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="taskRunCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="taskRunOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>怎么判断一段代码该不该放进 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code>？问一句：「它是在<strong>等</strong>外部资源（CPU 闲着），还是在<strong>算</strong>东西（CPU 忙着）？」等外部资源 → 找对应的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">XxxAsync</code> 直接 await；算东西 → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 丢给线程池。如果是「只有同步 API，但内部其实在等 I/O」（比如老驱动/第三方库），才用 Task.Run 包一层，并明白它会占一个池线程直到结束。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>库代码（类库 / 通用组件）不要自己 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 启动后台工作并「发射后不管」——应该由调用方决定是否并行；如果要并行，提供同步/异步两套方法或让调用方自己包。应用层（Controller / 后台服务）做 CPU 密集计算时用 Task.Run 或 Parallel 是合理的。另：<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 返回的 Task 一定要被 await / 被观察，否则异常会静默丢失。</p>
        </aside>
      </section>

      <!-- 6. I/O 密集 vs CPU 密集 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          I/O 密集型 vs CPU 密集型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是并发编程里最重要的一次分类，几乎所有「该用 async 还是 Task.Run / Parallel」的问题都归结于它：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">I/O 密集型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CPU 密集型</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">特征</td>
                <td class="px-4 py-2 border border-slate-200">大部分时间在等待：网络、数据库、磁盘、消息队列、定时器</td>
                <td class="px-4 py-2 border border-slate-200">大部分时间在计算：加密、压缩、图像/视频处理、序列化、复杂算法、游戏逻辑</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">瓶颈</td>
                <td class="px-4 py-2 border border-slate-200">外部系统的延迟与带宽</td>
                <td class="px-4 py-2 border border-slate-200">CPU 核数与算法复杂度</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">正确工具</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient.GetAsync</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code>、EF Core 异步、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stream.ReadAsync</code>）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For/ForEach</code>、PLINQ；常驻任务用专用线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">并发时的线程占用</td>
                <td class="px-4 py-2 border border-slate-200">等待期间 0 个线程；1 个线程可同时照看数千个 I/O</td>
                <td class="px-4 py-2 border border-slate-200">每个正在计算的任务占 1 个线程；并行度不会超过 CPU 核数太多</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">反模式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>、同步 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code>、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 包 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await http.GetAsync</code>、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 调同步 HTTP</td>
                <td class="px-4 py-2 border border-slate-200">在请求处理线程里直接跑重计算（拖慢同线程其他请求）、开远超核数的线程（上下文切换反而更慢）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 里跑 CPU 计算</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="ioVsCpuCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ioVsCpuOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node.js 单线程事件循环就是最好的教材：一次 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.promises.readFile</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch</code> 等待期间主线程照常处理其他请求（I/O 密集靠异步）；但如果你在主线程写一个死循环或 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">crypto.pbkdf2Sync</code> 做重计算，整个服务就卡住（CPU 密集必须丢 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">worker_threads</code> 或子进程）。C# 的对应关系：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await</code> ≈ 事件循环等待（不占线程）；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.Run</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Parallel</code> ≈ worker 池（占线程）。<br/>
          区别是 C# 天生多线程：即使你在一个请求里写了 CPU 密集代码，别的请求仍可能在其他线程池线程上跑；但在线程池线程被占满时，整个服务同样会「卡住」。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 程序员写 HTTP 处理器时可以直接用「看起来同步」的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">http.Get</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">db.Query</code>，因为运行时会在底层网络等待时挂起 goroutine、利用 netpoller，不占 OS 线程——这是 I/O 密集的「零心智负担」方案。C# 没有这种自动转换：同步的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">HttpClient.Send</code> / 同步数据库调用会实打实占住一个线程直到返回，所以必须显式选 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">GetAsync</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ToListAsync</code>。CPU 密集时两边思路一致：Go 起 goroutine + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">WaitGroup</code>（或用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup</code> 限并发），C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Run</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Parallel</code>，并发度都受 CPU 核数约束。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①判断是不是 I/O 密集别看代码「有没有 await」，要看<strong>底层有没有真正的异步系统调用</strong>：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Run(() =&gt; File.ReadAllBytes(path))</code> 只是把同步读文件丢到线程池，线程还是被占着；用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await File.ReadAllBytesAsync(path)</code> 才真正释放线程。②<strong>不要为了「多线程」把普通短任务无脑包 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code></strong>：如果一个请求里只有一次 2ms 的 CPU 计算，直接算比调度线程池还快；并行只有在任务足够重（几十毫秒以上）且可拆分时才划算。③<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 适合异步 I/O 并配合 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code> 限流；在里面塞重 CPU 计算会阻塞线程池，应换回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEach</code>。</p>
        </aside>
      </section>

      <!-- 7. Parallel 简介 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Parallel 简介：数据并行
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel</code> 类是「数据并行」的便捷封装：把一个循环 / 集合拆成多块，由线程池并行处理，提交线程自己也会参与工作（避免白等）。它适用于<strong>每次迭代独立、CPU 重、次数多</strong>的计算。核心 API：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For(fromInclusive, toExclusive, body)</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEach(source, body)</code>：同步并行循环，返回时所有迭代结束。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code>（.NET 6+）：异步并行，body 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;T, CancellationToken, ValueTask&gt;</code>，适合并发的异步 I/O（配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code> 限流）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelOptions</code>：控制 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code>（最大并发度，-1 表示自动）和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code>（取消）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>聚合结果</strong>：不要直接往共享变量里加（有竞态），用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code> 做最后汇总，或使用带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localInit</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localFinally</code> 的重载——每个分区用自己的局部变量累加，最后合并一次，减少竞争。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>提前停止</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelLoopState.Stop()</code> 尽量不再启动新迭代；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Break()</code> 保证索引小于当前值的迭代会完成，两者都不能中断已在跑的迭代。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常</strong>：任一迭代抛异常，循环结束后会把所有异常打包成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code> 抛出（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 时直接抛第一个异常，但其余迭代也可能已执行）。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="parallelCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="parallelOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Parallel.ForEach</code> 类似把 1000 条数据的处理分给一个 Worker 池（Node 里需要自己用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">worker_threads</code> + 任务队列 + 池化库，比如 Piscina），而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Parallel.ForEachAsync</code> 配 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">MaxDegreeOfParallelism</code> 就像前端手写一个「并发上限 4 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise</code> 池」——区别是 JS 的并发池里的任务都是异步等待（不占线程），而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Parallel.ForEach</code> 是 CPU 并行（真占线程）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>不要在并行 body 里修改共享 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> / 普通 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dictionary</code></strong>：它们不是线程安全的，并发写入可能丢数据、抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IndexOutOfRangeException</code> 甚至损坏结构；用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ConcurrentBag/Dictionary</code> 或先 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Select</code> 再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ToArray</code>。②<strong>迭代次数很少或每次很轻时别用 Parallel</strong>：调度和同步的开销可能比循环本身还大（一般每次迭代工作量 &gt; 几微秒到毫秒级才划算）。③<strong>不要在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code> 里做同步 I/O</strong>（同步 HTTP、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>）：那会占满线程池线程，应该换 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> + 异步 API。④<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Break()</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Stop()</code> 不是打断正在执行的迭代，block 内部的耗时操作不会被强行终止。</p>
        </aside>
      </section>

      <!-- 8. 线程安全概念 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          线程安全：竞态、原子性与共享状态
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          多线程最反直觉的地方在于：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">count++</code> 看起来是一行，实际上被编译成「<strong>读</strong> count 到寄存器 → <strong>加</strong> 1 → <strong>写</strong>回内存」三步。两个线程可能同时读到 5，各自算出 6 再写回——最终只加了一次，这就是<strong>竞态条件（race condition）</strong>。另外还有<strong>可见性</strong>问题：没有同步时，一个线程的写入不保证另一个线程立刻看到（编译器/JIT/CPU 可能缓存或重排）。线程安全的三板斧：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不共享</strong>（最好）：把状态留在局部变量 / 方法参数 / 每个任务自己的副本里（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localInit</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localFinally</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadLocal&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[ThreadStatic]</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不可变</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code> / 只读集合 / 每次返回新对象，读共享不可变数据天然安全。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同步保护</strong>：计数器用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code>（原子读改写）；复合逻辑用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code>（互斥临界区）；多人读写容器用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentDictionary / ConcurrentBag / Channel&lt;T&gt;</code>。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="threadSafetyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="threadSafetyOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 单线程事件循环让普通对象修改天然没有「同时读写」的竞态（写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">obj.count++</code> 不会被另一线程打断），但 <strong>async 交错</strong>依然能制造逻辑竞态：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">if (cache[id]) return cache[id]; const data = await fetch(); cache[id] = data;</code> 两个并发请求可能都 cache miss 然后各发一次请求（check-then-act）。C# 里既有这种 async 竞态，又有真多线程竞态。<br/>
          如果前端用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">SharedArrayBuffer</code> + Worker，就必须用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Atomics.add</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Atomics.wait</code>——<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Atomics.add</code> 就是 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Interlocked.Increment</code>，而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Atomics.compareExchange</code> 像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Interlocked.CompareExchange</code>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的并发哲学是「不要通过共享内存来通信，而是通过通信来共享内存」——用 channel 把数据所有权交给一个 goroutine，天然避免共享可变状态；C# 相应地有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Channel&lt;T&gt;</code>（生产者/消费者）和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ConcurrentQueue&lt;T&gt;</code>。Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.Mutex</code> ≈ C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">lock</code>（底层都是 Monitor / 互斥量），<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync/atomic</code> 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">atomic.AddInt64</code> ≈ C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Interlocked.Add</code>。<br/>
          重要差异：Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go test -race</code> 有内置竞态检测器可用；C# 没有官方内置的同等工具，更要靠设计（不共享、不可变、把锁范围最小化）和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">System.Collections.Concurrent</code>。另外 ASP.NET Core 请求之间<strong>每个请求不固定在线程池的同一线程上</strong>（await 后会换线程），类似 Go 里 goroutine 不可依赖线程本地存储；所以别把「当前请求用户」塞进 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ThreadLocal</code>，要用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">AsyncLocal&lt;T&gt;</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">HttpContextAccessor</code>。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写多线程代码的默认策略是「先假设会出事」：①局部变量优先；②共享只读做不可变；③计数器用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>；④复合操作才上 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">lock</code>，锁对象用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">private readonly object _gate = new();</code>，临界区里只放必要的几行、不要做 I/O、不要调外部回调（避免死锁）；⑤不要在 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 里 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">await</code>（不能编译），需要异步互斥时用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim.WaitAsync</code>；⑥长循环定期检查 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 的对象不能是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">this</code>（外部代码也能锁你）、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">typeof(X)</code>（全局共享）、字符串字面量（驻留字符串全局共享）或值类型（装箱后每次锁不同对象，等于没锁）；应该用私有只读 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">object</code>。②<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">volatile</code> 只保证字段读写的可见性与一定顺序，<strong>不保证复合操作原子性</strong>：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">volatile int x; x++;</code> 依然会丢更新，且局部变量不能标 volatile。③<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[ThreadStatic]</code> 的值在线程池线程复用时会残留上一个请求的数据，还跨不过 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code>；ASP.NET Core 里别用错。④不要嵌套锁顺序不一致（A 等 B、B 等 A → 死锁），并警惕在持锁期间调用外部代码。</p>
        </aside>
      </section>

      <!-- 9. 对比 Go goroutine (GMP) -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          与 Go goroutine（GMP）对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果你是 Go 后端出身，最常问的问题就是「C# 的线程/线程池和 Go 的 goroutine 到底什么关系？」一句话概括：<strong>goroutine 是 Go 运行时层面的用户态轻量任务，由 GMP 调度器复用到少量 OS 线程上；C# 的 Thread 就是 OS 线程，线程池是 OS 线程的复用池，async/await 则是在等待 I/O 时释放 OS 线程的语法机制。</strong>
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go goroutine + GMP</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# Thread / ThreadPool / async</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">执行体</td>
                <td class="px-4 py-2 border border-slate-200">goroutine（G）：用户态、初始栈约 2KB 可增长</td>
                <td class="px-4 py-2 border border-slate-200">Thread = OS 线程，预留约 1MB 栈；Task 本身不是线程，只是异步抽象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">调度器</td>
                <td class="px-4 py-2 border border-slate-200">GMP：P（逻辑处理器，默认 GOMAXPROCS=核数）上是本地 runqueue，M（OS 线程）执行 G，work stealing</td>
                <td class="px-4 py-2 border border-slate-200">CLR ThreadPool：全局 + 本地工作队列，work stealing，爬山算法动态增删工作线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">启动并发任务</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">go func() { ... }</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run(() =&gt; ...)</code>（轻量、线程池）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Thread(...)</code>（重量、专用线程）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">等待/阻塞</td>
                <td class="px-4 py-2 border border-slate-200">同步风格；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">time.Sleep</code> / channel / 网络等待会挂起 G，M 去跑别的 G</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 真正异步 API 时释放线程；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> / 同步等待会占住整个 OS 线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">并发上限/并行</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GOMAXPROCS</code> 控制同时跑用户代码的 P 数量；goroutine 数可轻松百万</td>
                <td class="px-4 py-2 border border-slate-200">线程池最小线程数默认核数；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParallelOptions.MaxDegreeOfParallelism</code> 显式限流</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">等待一组任务</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sync.WaitGroup</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errgroup.Group</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context.Context</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code>（上一节）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">错误处理</td>
                <td class="px-4 py-2 border border-slate-200">每个 goroutine 自己返回 / 传 channel 给 errgroup 汇总</td>
                <td class="px-4 py-2 border border-slate-200">异常存进 Task，await / WhenAll 时统一抛出（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code>）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">同一个小需求：5 个任务并发算平方和</h3>
        <div class="mb-4">
          <Code language="go" :code="goGoroutineCode" title="main.go" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="goGoroutineOutput" title="📟 Terminal (Go)" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="csharpTaskCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="csharpTaskOutput" title="📟 Terminal (C#)" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">那到底什么时候用 Thread、什么时候用 async？</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">选择</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">HTTP / 数据库 / 文件 / 队列 / 定时等待</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code>，直接 await 异步 API</td>
                <td class="px-4 py-2 border border-slate-200">等待期间不占线程，吞吐最高；别包 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">短/中等时长 CPU 计算（单次，如加密、解析、压缩）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code>（或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Run</code>）</td>
                <td class="px-4 py-2 border border-slate-200">复用线程池，异常/取消/等待语义齐全，避免阻塞调用方线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">大批量可并行 CPU 计算（循环/集合）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For / ForEach</code></td>
                <td class="px-4 py-2 border border-slate-200">自动分区、work stealing、线程局部聚合；控制 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">大批量异步 I/O（调用 N 个接口/下载）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> + 限并发</td>
                <td class="px-4 py-2 border border-slate-200">并发受控，防止把下游打挂；等待不占线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">长时间常驻的后台循环（消息泵、游戏循环、专用硬件）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Thread</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsBackground = true</code>）或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCreationOptions.LongRunning</code>；服务场景优先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BackgroundService</code></td>
                <td class="px-4 py-2 border border-slate-200">不占用线程池名额，避免长期霸占池线程饿死其他任务</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">必须 STA / 依赖线程亲和性的旧组件（WinForms/COM/串口）</td>
                <td class="px-4 py-2 border border-slate-200">独立 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread</code>（启动前设置 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SetApartmentState(ApartmentState.STA)</code>）</td>
                <td class="px-4 py-2 border border-slate-200">线程池线程不保证 STA 也不保证亲和性；注意 STA 仅 Windows 可用</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          迁移心智模型时记住三条：①<strong>「goroutine 便宜」不要平移到「Thread 便宜」</strong>——Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go handle(req)</code> 是日常，C# 里对应的是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await HandleAsync(req, ct)</code>（异步 I/O，不占线程）或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Run</code>（CPU 计算，走线程池），绝不是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">new Thread</code>。②<strong>Go 的「同步写法自动异步」在 C# 不存在</strong>——调用哪个 API 决定占不占线程，必须选 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*Async</code> 版本。③<strong>GMP 的 P 数量 ≈ 线程池的有效并行度 ≈ CPU 核数</strong>；Go 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">GOMAXPROCS</code> 调，C# 用线程池/ParallelOptions 调；两边都需要 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.Context</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CancellationToken</code> 做取消。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          Go 的 goroutine 像公司给每个任务发一张「轻量工单」，由少数几个「全能调度员」（P/M）在工位间来回切换，工单本身不占工位（2KB 纸片）；只有正在被处理的那几张工单才临时占一个工位（OS 线程）。当工单在等外部快递（网络 I/O），调度员就把它放一边去处理别的工单。<br/>
          C# 的 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Thread</code> 是「直接雇一个正式员工占一个工位」；<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">ThreadPool</code> 是「固定编制的共享员工团队」；<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">async/await</code> 是「流程卡点——发起外部协作后主动离开工位，收到回执再回来」；而 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Thread.Sleep</code> 是「员工抱着电话干等，什么事都不干却占着工位」。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误与最佳实践 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本节最容易踩的坑浓缩成对照代码：错误地用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread</code> 处理短任务、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code> 同步阻塞异步方法、在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>，以及正确的替代写法。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakesThreadCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="mistakesThreadOutput" title="📟 Terminal" />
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
                <td class="px-4 py-2 border border-slate-200">每个请求 / 每个任务 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Thread</code></td>
                <td class="px-4 py-2 border border-slate-200">栈内存爆炸、调度开销大、并发一高直接崩</td>
                <td class="px-4 py-2 border border-slate-200">短任务 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code>；I/O 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code>；常驻任务才独立 Thread</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> 方法里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">task.Wait()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code></td>
                <td class="px-4 py-2 border border-slate-200">占死线程池线程 → 线程饥饿；UI 线程可能死锁</td>
                <td class="px-4 py-2 border border-slate-200">全程 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>，等待用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code>，不要 sync-over-async</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 包 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await http.GetAsync(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">无收益，多一次线程池调度；还容易被误以为在「并行」</td>
                <td class="px-4 py-2 border border-slate-200">直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await http.GetStringAsync(url, ct)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code></td>
                <td class="px-4 py-2 border border-slate-200">编译错误 CS1996（lock 体内不允许 await）</td>
                <td class="px-4 py-2 border border-slate-200">异步互斥用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim.WaitAsync()</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Release()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">误用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Abort()</code> 停止线程</td>
                <td class="px-4 py-2 border border-slate-200">.NET Core+ 抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PlatformNotSupportedException</code>；即使老框架也会破坏状态</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> / 停止标志协作退出</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">在锁里做 I/O、日志慢调用或回调外部代码</td>
                <td class="px-4 py-2 border border-slate-200">临界区变长、吞吐骤降；嵌套锁顺序不一致会死锁</td>
                <td class="px-4 py-2 border border-slate-200">锁只保护内存字段的必要几行；先算好/取好数据再加锁更新</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadLocal</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ThreadStatic</code> 存请求级状态</td>
                <td class="px-4 py-2 border border-slate-200">线程池复用导致数据串请求；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 后可能换线程读不到</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsyncLocal&lt;T&gt;</code> / 显式参数 / DI Scoped / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpContext</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查线程池问题的三板斧：①看 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ThreadPool.ThreadCount</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">PendingWorkItemCount</code> 和 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CompletedWorkItemCount</code>（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet-counters monitor --counters System.Runtime</code> 更直观），线程数持续上涨而完成数不涨，通常是同步阻塞把池子榨干了。②用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet-stack</code> / dump 看线程栈，找出卡在 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Wait</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Sleep</code> 的调用链。③搜索代码里的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">.Wait()</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>记住这条选型口诀：<strong>「等外部，用 async；算东西，Task.Run / Parallel；常驻独占，才 new Thread」</strong>。默认不要手动创建线程；需要线程时优先 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code>（短 CPU 任务）、<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Parallel</code>（批量 CPU）、<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">BackgroundService</code>（ASP.NET Core 常驻任务）；真要用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Thread</code>，设 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IsBackground</code>、给 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Name</code>、入口 try/catch、配 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 退出，并确保线程数有上限。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>①<strong>公开方法 / 库里面不要偷偷起后台线程或 Task.Run 并且不暴露等待/取消手段</strong>：调用方无法关闭、测试里进程不退出、停机时任务被腰斩。②使用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread</code> 时把异常全部吞掉只在日志里打印也不行——至少记录清楚，重要失败要通过别的机制（Task/Channel/错误回调）通知上层。③<strong>进程退出时后台线程会被直接杀掉</strong>，不要把关键持久化逻辑放在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IsBackground = true</code> 线程的尾部指望它执行；收尾应挂在主机生命周期回调或显式等待任务完成。④<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Factory.StartNew</code> 默认调度器不是线程池时（如 UI 调度器）行为会不同，写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 的替代时务必显式指定 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TaskScheduler.Default</code>。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Thread 是 OS 线程</strong>：昂贵（约 1MB 栈、内核调度），默认前台会阻止进程退出；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsBackground = true</code> 的后台线程在主线程结束时被直接终止。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Sleep / Join / IsAlive</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sleep</code> 睡住整个线程，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Join(ms)</code> 最多等 ms 毫秒并返回 bool，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsAlive</code> 表示运行中（未启动也为 false）；停止线程靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 协作退出，没有可用的 Thread.Abort。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ThreadPool</strong>：复用工作线程 + 任务队列 + 爬山算法，最小线程数默认等于 CPU 核数；同步阻塞会引发线程饥饿，异步 I/O 等待时不占线程池线程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task.Run 走线程池</strong>：适合 CPU 密集同步委托；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TaskCreationOptions.LongRunning</code> 会起专用线程；不要用它包纯异步 I/O；token 不会打断已开始的委托。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>I/O 密集用 async/await，CPU 密集用 Task.Run / Parallel</strong>：前者等待时不占线程，后者靠线程池核数并行；反模式是在 async 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code>、用 Parallel 跑同步 I/O。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Parallel</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">For / ForEach</code> 做同步数据并行（配合 localInit/localFinally 聚合、Interlocked 合并、ParallelOptions 限并发/取消），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ForEachAsync</code> 做异步 I/O 并行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>线程安全</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">count++</code> 非原子；优先不共享/不可变，计数器用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code>，复合操作用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 保护私有锁对象，集合用并发容器；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">volatile</code> 不保证原子性；lock 里不能 await。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对标 Go GMP</strong>：goroutine 是 2KB 起的用户态任务、由 GMP 调度到 OS 线程；C# Thread 是 OS 线程、线程池是线程复用、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">go func()</code> 的常见替代、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> ≈ netpoller 式等待且不占线程；Go 的同步写法自动挂起 goroutine，C# 必须显式 await 真正的异步 API。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 记住这一句：</strong>线程是稀缺的 OS 资源，<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">async/await</code> 让你在等待 I/O 时把线程还回去，<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> / <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Parallel</code> 让你把 CPU 计算分给线程池；不要用阻塞把线程池榨干，也不要在多线程里随意共享可变状态——下一节我们深入锁、Monitor 与 Interlocked 的细节。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-6-3-cancellation'" text="← 上一节：取消令牌 CancellationToken" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-6-5-lock-sync'" text="下一节：锁、Monitor 与 Interlocked →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么还要理解线程" },
  { id: "sec-2", name: "Thread 基础与前后台线程" },
  { id: "sec-3", name: "Sleep / Join / IsAlive" },
  { id: "sec-4", name: "ThreadPool 原理" },
  { id: "sec-5", name: "Task.Run 与线程池" },
  { id: "sec-6", name: "I/O 密集 vs CPU 密集" },
  { id: "sec-7", name: "Parallel 简介" },
  { id: "sec-8", name: "线程安全概念" },
  { id: "sec-9", name: "对比 Go goroutine (GMP)" },
  { id: "sec-10", name: "常见错误与最佳实践" },
  { id: "sec-11", name: "小结" },
]

const basicThreadCode = `using System;
using System.Threading;

Console.WriteLine($"主线程: Name={Thread.CurrentThread.Name ?? "(无)"}, IsBackground={Thread.CurrentThread.IsBackground}, IsThreadPoolThread={Thread.CurrentThread.IsThreadPoolThread}");

// 方式一：无参 ThreadStart
var worker = new Thread(() =>
{
    Console.WriteLine($"工作线程: IsAlive={Thread.CurrentThread.IsAlive}, IsBackground={Thread.CurrentThread.IsBackground}");
    Console.WriteLine($"工作线程: Name={Thread.CurrentThread.Name}, IsThreadPoolThread={Thread.CurrentThread.IsThreadPoolThread}");
    Thread.Sleep(300);
    Console.WriteLine("工作线程: 计算完成");
});
worker.Name = "Worker-A";
worker.IsBackground = false;   // 前台线程：会阻止进程退出（也是默认值）
worker.Start();                // 创建后必须 Start 才真正运行
worker.Join();                 // 主线程等待工作线程结束

Console.WriteLine($"Join 返回后: IsAlive={worker.IsAlive}");

// 方式二：ParameterizedThreadStart，传一个 object? 参数
var calc = new Thread(obj =>
{
    int n = (int)obj!;
    Console.WriteLine($"参数化线程: 收到 n={n}, n*n={n * n}");
});
calc.Start(12);
calc.Join();

Console.WriteLine("主线程结束");`

const basicThreadOutput = `$ dotnet run
主线程: Name=(无), IsBackground=False, IsThreadPoolThread=False
工作线程: IsAlive=True, IsBackground=False
工作线程: Name=Worker-A, IsThreadPoolThread=False
工作线程: 计算完成
Join 返回后: IsAlive=False
参数化线程: 收到 n=12, n*n=144
主线程结束`

const lifecycleCode = `using System;
using System.Threading;

// 线程没有可用的 Thread.Abort，用 CancellationToken 协作式停止
using var cts = new CancellationTokenSource();

// 1. 慢任务：演示 Join(timeout)
var slow = new Thread(() =>
{
    Console.WriteLine("[slow] 开始，预计 600ms");
    Thread.Sleep(600);
    Console.WriteLine("[slow] 完成");
});
slow.Start();

// Join(200) 最多等 200ms：超时返回 false，此时线程仍然活着
bool finished = slow.Join(200);
Console.WriteLine($"Join(200) 返回 {finished}，IsAlive={slow.IsAlive}");

slow.Join();   // 不带参数：一直等到线程结束
Console.WriteLine($"再次 Join 后 IsAlive={slow.IsAlive}");

// 2. 用 token + IsAlive 让线程优雅退出
var counter = new Thread(() =>
{
    int n = 0;
    while (!cts.IsCancellationRequested)
    {
        n++;
        Thread.Sleep(200);
    }
    Console.WriteLine($"[counter] 收到停止信号，共计数 {n} 次后退出");
});
counter.Start();
Thread.Sleep(350);   // 让 counter 跑两轮
cts.Cancel();
counter.Join();
Console.WriteLine($"counter IsAlive={counter.IsAlive}");

// 3. 后台线程：不会阻止进程退出
var bg = new Thread(() =>
{
    Console.WriteLine("[bg] 后台线程启动，准备睡 5 秒");
    Thread.Sleep(5000);
    Console.WriteLine("[bg] 这行通常看不到：主线程退出时后台线程被直接终止");
});
bg.IsBackground = true;
bg.Start();
bg.Join(100);   // 稍等一下确保启动日志打印；Join(100) 返回 false
Console.WriteLine("主线程结束 -> 进程退出，后台线程被操作系统终止");`

const lifecycleOutput = `$ dotnet run
[slow] 开始，预计 600ms
Join(200) 返回 False，IsAlive=True
[slow] 完成
再次 Join 后 IsAlive=False
[counter] 收到停止信号，共计数 2 次后退出
counter IsAlive=False
[bg] 后台线程启动，准备睡 5 秒
主线程结束 -> 进程退出，后台线程被操作系统终止`

const joinTimeoutCode = `using System;
using System.Threading;

using var cts = new CancellationTokenSource();

var worker = new Thread(() =>
{
    while (!cts.IsCancellationRequested)
    {
        Console.WriteLine("[worker] 干活中...");
        Thread.Sleep(300);
    }
    Console.WriteLine("[worker] 收到停止信号，清理后退出");
});
worker.IsBackground = true;
worker.Start();

// Join(500) 超时后返回 false：注意「不等了」不等于「取消了」
if (!worker.Join(500))
{
    Console.WriteLine("等待 500ms 超时，准备通知 worker 停止");
    cts.Cancel();
    worker.Join();   // 取消后很快就能等到它退出
}
Console.WriteLine($"worker 已结束: IsAlive={worker.IsAlive}");`

const joinTimeoutOutput = `$ dotnet run
[worker] 干活中...
[worker] 干活中...
等待 500ms 超时，准备通知 worker 停止
[worker] 收到停止信号，清理后退出
worker 已结束: IsAlive=False`

const threadPoolCode = `using System;
using System.Threading;
using System.Threading.Tasks;

Console.WriteLine($"主线程是线程池线程? {Thread.CurrentThread.IsThreadPoolThread}");   // False

// 线程池最小线程数（默认等于逻辑 CPU 核数，因机器而异）
ThreadPool.GetMinThreads(out int minWorker, out int minIo);
Console.WriteLine($"最小工作线程数（默认=CPU 核数）: {minWorker}, 最小 IO 线程数: {minIo}");

// 方式一：QueueUserWorkItem —— 无返回值，用 TaskCompletionSource 等它完成
var tcs = new TaskCompletionSource<string>(TaskCreationOptions.RunContinuationsAsynchronously);
ThreadPool.QueueUserWorkItem(state =>
{
    string msg = $"[QueueUserWorkItem] IsThreadPoolThread={Thread.CurrentThread.IsThreadPoolThread}, state={state}";
    tcs.SetResult(msg);
}, "任务A");
Console.WriteLine(await tcs.Task);

// 方式二：Task.Run —— 有返回值、可 await，底层同样走线程池
Task<int> answer = Task.Run(() => 6 * 7);
Console.WriteLine($"Task.Run 结果: {await answer}");

// 批量提交 200 个短 CPU 任务
int done = 0;
for (int i = 0; i < 200; i++)
{
    ThreadPool.QueueUserWorkItem(_ =>
    {
        int x = 0;
        for (int j = 0; j < 1000; j++) x += j;   // 模拟短计算
        Interlocked.Increment(ref done);
    });
}

// 等待所有工作项完成（简单轮询；真实项目直接用 Task.Run + WhenAll）
while (Volatile.Read(ref done) < 200)
    Thread.Sleep(10);

Console.WriteLine($"线程池完成工作项: {done}");`

const threadPoolOutput = `$ dotnet run
主线程是线程池线程? False
最小工作线程数（默认=CPU 核数）: 12, 最小 IO 线程数: 1
[QueueUserWorkItem] IsThreadPoolThread=True, state=任务A
Task.Run 结果: 42
线程池完成工作项: 200`

const taskRunCode = `using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

// 1. Task.Run 默认在线程池上执行同步委托
Task<int> t1 = Task.Run(() =>
{
    Console.WriteLine($"任务 1 在线程池线程? {Thread.CurrentThread.IsThreadPoolThread}");
    return 1 + 1;
});
Console.WriteLine($"任务 1 结果: {await t1}");

// 2. LongRunning：给长时间运行的委托一个专用线程，不占用线程池
var sw = Stopwatch.StartNew();
Task longTask = Task.Factory.StartNew(() =>
{
    Console.WriteLine($"LongRunning 在线程池线程? {Thread.CurrentThread.IsThreadPoolThread}");   // False
    Thread.Sleep(200);
}, CancellationToken.None, TaskCreationOptions.LongRunning, TaskScheduler.Default);
await longTask;
Console.WriteLine($"LongRunning 耗时约 {sw.ElapsedMilliseconds}ms");

// 3. async 委托：await 等待期间线程被还给线程池，续体可能换线程
Task<string> t2 = Task.Run(async () =>
{
    await Task.Delay(100);
    return $"await 后在线程池线程? {Thread.CurrentThread.IsThreadPoolThread}（线程可能换了，不保证是同一个）";
});
Console.WriteLine(await t2);

// 4. 纯异步 I/O 不需要套 Task.Run：直接调用 async 方法并 await
async Task<string> FetchAsync(string url)
{
    await Task.Delay(100);   // 真实场景是 HttpClient.GetStringAsync
    return $"下载完成: {url}";
}
Console.WriteLine(await FetchAsync("https://example.com"));   // ✅ 不包 Task.Run`

const taskRunOutput = `$ dotnet run
任务 1 在线程池线程? True
任务 1 结果: 2
LongRunning 在线程池线程? False
LongRunning 耗时约 200ms
await 后在线程池线程? True（线程可能换了，不保证是同一个）
下载完成: https://example.com`

const ioVsCpuCode = `using System;
using System.Diagnostics;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

// ---------- I/O 密集型：等待外部资源，await 期间不占线程 ----------
async Task<string> FakeIoAsync(string name, int ms)
{
    await Task.Delay(ms);   // 真实场景：HttpClient / 数据库 / 文件异步读取
    return name;
}

var sw = Stopwatch.StartNew();
string[] results = await Task.WhenAll(
    FakeIoAsync("A", 300), FakeIoAsync("B", 300), FakeIoAsync("C", 300),
    FakeIoAsync("D", 300), FakeIoAsync("E", 300));
sw.Stop();
Console.WriteLine($"5 个 I/O 任务并发: {string.Join(",", results)}，总耗时约 {sw.ElapsedMilliseconds}ms（≈300ms，不是 1500ms）");

// ---------- CPU 密集型：真正烧 CPU，交给线程池并行 ----------
long CpuHeavy(int n)
{
    long sum = 0;
    for (int i = 0; i < n; i++) sum += i % 7;
    return sum;
}

sw.Restart();
Task<long>[] cpuTasks =
{
    Task.Run(() => CpuHeavy(20_000_000)),
    Task.Run(() => CpuHeavy(20_000_000)),
    Task.Run(() => CpuHeavy(20_000_000)),
    Task.Run(() => CpuHeavy(20_000_000)),
};
long total = (await Task.WhenAll(cpuTasks)).Sum();
sw.Stop();
Console.WriteLine($"4 个 CPU 任务并行完成，总结果 {total}，耗时约 {sw.ElapsedMilliseconds}ms（取决于 CPU 核数）");

// ---------- 反例：在 async 方法里用 Thread.Sleep 阻塞线程 ----------
async Task BadAsync()
{
    Thread.Sleep(300);       // 阻塞当前线程 300ms，期间线程什么都干不了
    await Task.Delay(300);   // 真正的异步等待
}
sw.Restart();
await BadAsync();
Console.WriteLine($"async 里混用 Thread.Sleep 的单个调用就耗时约 {sw.ElapsedMilliseconds}ms");`

const ioVsCpuOutput = `$ dotnet run
5 个 I/O 任务并发: A,B,C,D,E，总耗时约 302ms（≈300ms，不是 1500ms）
4 个 CPU 任务并行完成，总结果 239999988，耗时约 64ms（取决于 CPU 核数）
async 里混用 Thread.Sleep 的单个调用就耗时约 600ms`

const parallelCode = `using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

// 1. Parallel.For：并行计算 0^2 + 1^2 + ... + 9^2
long sum = 0;
Parallel.For(0, 10, i =>
{
    Interlocked.Add(ref sum, (long)i * i);
});
Console.WriteLine($"平方和 = {sum}");   // 285

// 2. 带线程局部聚合的 Parallel.For：每个分区只在最后做一次原子加
long total = 0;
Parallel.For<long>(
    fromInclusive: 1,
    toExclusive: 101,
    localInit: () => 0L,
    body: (i, state, local) => local + i,
    localFinally: local => Interlocked.Add(ref total, local));
Console.WriteLine($"1+2+...+100 = {total}");   // 5050

// 3. Parallel.ForEach + Break：找到目标后通知其他迭代尽快停止
var items = new[] { "alpha", "beta", "gamma", "delta" };
Parallel.ForEach(items, (item, state) =>
{
    Console.WriteLine($"  处理 {item}（线程 {Thread.CurrentThread.ManagedThreadId}）");
    if (item == "beta")
    {
        Console.WriteLine("  找到 beta，调用 state.Break()");
        state.Break();
    }
});

// 4. Parallel.ForEachAsync (.NET 6+)：异步 I/O 并行 + 限并发 + 取消
using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(250));
int processed = 0;
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = 4,   // 最多 4 个并发
    CancellationToken = cts.Token,
};
try
{
    await Parallel.ForEachAsync(Enumerable.Range(1, 10), options, async (i, ct) =>
    {
        await Task.Delay(100, ct);   // 模拟异步 I/O
        Interlocked.Increment(ref processed);
    });
}
catch (OperationCanceledException)
{
    Console.WriteLine($"Parallel.ForEachAsync 被取消，已处理 {processed} 项");
}`

const parallelOutput = `$ dotnet run
平方和 = 285
1+2+...+100 = 5050
  处理 alpha（线程 1）
  处理 beta（线程 13）
  处理 gamma（线程 10）
  找到 beta，调用 state.Break()
  处理 delta（线程 15）
  ...（线程号与处理顺序每次运行可能不同，Break 前已开始的迭代仍会跑完）
Parallel.ForEachAsync 被取消，已处理 8 项`

const threadSafetyCode = `using System;
using System.Collections.Concurrent;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

// 竞态：count++ 是「读-改-写」三步，不是原子操作
int unsafeCount = 0;
Parallel.For(0, 200_000, _ => { unsafeCount++; });
Console.WriteLine($"❌ 无保护 count++: {unsafeCount}（通常 < 200000，每次运行可能不同）");

// 方式 1：Interlocked 原子操作（适合计数器）
int safeCount = 0;
Parallel.For(0, 200_000, _ => Interlocked.Increment(ref safeCount));
Console.WriteLine($"✅ Interlocked.Increment: {safeCount}");

// 方式 2：lock 保护临界区（适合多条语句 / 复合操作）
object gate = new();
int lockCount = 0;
Parallel.For(0, 200_000, _ =>
{
    lock (gate)
    {
        lockCount++;
    }
});
Console.WriteLine($"✅ lock: {lockCount}");

// 方式 3：线程安全集合，而不是多线程直接 List.Add
var bag = new ConcurrentBag<int>();
Parallel.For(0, 1000, i => bag.Add(i));
Console.WriteLine($"✅ ConcurrentBag 数量: {bag.Count}, 总和: {bag.Sum()}");

// 线程局部变量：每个分区一个累加器，互不竞争，最后汇总一次
long grandTotal = 0;
Parallel.For<long>(
    0, 100,
    () => 0L,
    (i, state, local) => local + i,
    local => Interlocked.Add(ref grandTotal, local));
Console.WriteLine($"✅ 线程局部累加 0+...+99 = {grandTotal}");`

const threadSafetyOutput = `$ dotnet run
❌ 无保护 count++: 183712（通常 < 200000，每次运行可能不同）
✅ Interlocked.Increment: 200000
✅ lock: 200000
✅ ConcurrentBag 数量: 1000, 总和: 499500
✅ 线程局部累加 0+...+99 = 4950`

const goGoroutineCode = `package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    var wg sync.WaitGroup
    results := make(chan int, 5)

    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            time.Sleep(100 * time.Millisecond) // 挂起 goroutine，不占 OS 线程
            results <- id * id
        }(i)
    }

    wg.Wait()
    close(results)

    sum := 0
    for r := range results {
        sum += r
    }
    fmt.Println("平方和:", sum) // 1+4+9+16+25 = 55
}`

const goGoroutineOutput = `$ go run .
平方和: 55`

const csharpTaskCode = `using System;
using System.Linq;
using System.Threading.Tasks;

// Task.Run ≈ go func()：都交给运行时调度，而不是手动 new Thread
Task<int>[] tasks = Enumerable.Range(1, 5)
    .Select(id => Task.Run(async () =>
    {
        await Task.Delay(100);   // 等待期间释放线程（对应 Go 里 goroutine 被挂起）
        return id * id;
    }))
    .ToArray();

int[] results = await Task.WhenAll(tasks);   // ≈ wg.Wait() + 收集 channel 结果
Console.WriteLine($"平方和: {results.Sum()}");   // 55`

const csharpTaskOutput = `$ dotnet run
平方和: 55`

const mistakesThreadCode = `using System;
using System.Threading;
using System.Threading.Tasks;

// ❌ 反例 1：每个短任务 new Thread —— 线程昂贵且不复用
// var t = new Thread(() => HandleRequest(req));
// t.Start();
//
// ✅ 正确：短 CPU 任务交给线程池
// await Task.Run(() => HandleRequest(req));

// ❌ 反例 2：同步等待异步方法（UI 线程可能死锁；服务端占用线程池线程）
// var data = client.GetStringAsync(url).Result;
// var text = client.GetStringAsync(url).Wait();
//
// ✅ 正确：全链路 async/await
// var data = await client.GetStringAsync(url);

// ❌ 反例 3：在 lock 里 await —— 编译错误 CS1996
// lock (gate) { await Task.Delay(10); }

// ✅ 正确：异步互斥用 SemaphoreSlim
using var gate = new SemaphoreSlim(1, 1);
await gate.WaitAsync();
try
{
    await Task.Delay(10);
    Console.WriteLine("✅ SemaphoreSlim 保护下的异步临界区执行完成");
}
finally
{
    gate.Release();
}

// ✅ 正确：常驻任务独立线程要设后台 + 停止令牌 + 异常保护
using var cts = new CancellationTokenSource();
var daemon = new Thread(() =>
{
    try
    {
        while (!cts.IsCancellationRequested)
            Thread.Sleep(100);
        Console.WriteLine("✅ 常驻线程收到取消信号，优雅退出");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"[daemon] 异常已捕获: {ex.Message}");
    }
})
{ IsBackground = true, Name = "DaemonWorker" };
daemon.Start();
cts.Cancel();
daemon.Join();`

const mistakesThreadOutput = `$ dotnet run
✅ SemaphoreSlim 保护下的异步临界区执行完成
✅ 常驻线程收到取消信号，优雅退出`
</script>

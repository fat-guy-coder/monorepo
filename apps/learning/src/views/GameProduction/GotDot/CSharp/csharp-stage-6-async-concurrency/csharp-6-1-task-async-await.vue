<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">⚡ async/await 与 Task</h1>
          <p class="text-sm text-slate-500 mt-1">同步 vs 异步 · Task 与 Task&lt;T&gt; · 状态机原理 · 线程池调度 · 异常传播 · 异步 HTTP 与文件 IO</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第1节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 同步 vs 异步 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          同步 vs 异步：线程到底在等什么
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同步代码调用一个耗时操作（查数据库、调 HTTP、读文件）时，当前线程会<strong>停在那一行干等</strong>——IO 设备在干活，线程在发呆。一个线程同一时间只能服务一个请求，所以 1000 个并发请求就需要约 1000 个线程；每个线程还要占 1MB 左右的栈空间，线程上下文切换也很昂贵。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异步的思路是：发起耗时操作后<strong>把线程还回去</strong>，等 IO 操作真正完成，运行时再安排一个线程接着执行后面的代码。等待的是 IO 而不是 CPU，所以等待期间完全没必要占着一个线程。C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code> 就是让这件事写起来像同步代码一样自然。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">同步写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异步写法（async/await）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">等待 IO 时线程在干嘛</td><td class="px-4 py-2 border border-slate-200">阻塞，什么都做不了</td><td class="px-4 py-2 border border-slate-200">被释放，可以服务其他请求</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">吞吐量上限</td><td class="px-4 py-2 border border-slate-200">受线程数限制</td><td class="px-4 py-2 border border-slate-200">少量线程撑起大量并发 IO</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">代码长相</td><td class="px-4 py-2 border border-slate-200">顺序写下来</td><td class="px-4 py-2 border border-slate-200">也像顺序写下来，只是多了 async/await</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">适合场景</td><td class="px-4 py-2 border border-slate-200">CPU 密集计算</td><td class="px-4 py-2 border border-slate-200">IO 密集（网络 / 磁盘 / 数据库）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">何时拿到结果</td><td class="px-4 py-2 border border-slate-200">方法返回时</td><td class="px-4 py-2 border border-slate-200">await 那个 Task 时</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          同步编程像餐厅服务员帮一桌点完单后，站在厨房门口一直盯着厨师把菜做完，期间别的桌叫人都没人理；异步编程像把单子交给后厨，服务员立刻去服务下一桌，菜好了厨房按铃通知，服务员再端过去。服务员（线程）数量不变，但能同时照顾很多桌（并发请求），因为「等菜」的时候服务员没有干站着。
          </p>
        </aside>
        <div class="mb-4">
          <Code language="csharp" :code="coffeeCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="coffeeOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JavaScript 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fetch(url)</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await fetch(url)</code> 和 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await http.GetAsync(url)</code> 是同一个模型：发起操作 → 立刻拿到一个「未来结果的凭证」（Promise / Task）→ 用 await 等它，等待期间不阻塞当前线程。浏览器里如果写同步的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">XMLHttpRequest</code>，页面会整个卡死——前端因为单线程被迫异步，C# 后端因为线程很贵也选择异步。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>异步不是「多线程加速」。<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay(1000)</code> 不是开一个线程睡 1 秒，而是设了一个定时器；单个操作的耗时还是 1 秒，异步的收益在于<strong>等待期间释放线程</strong>，让并发吞吐量大幅上升。如果是 CPU 密集计算（算哈希、压缩、排序），那需要的是 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> / 并行，而不是 async IO。</p>
        </aside>
      </section>

      <!-- 2. Task 与 Task<T> -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Task 与 Task&lt;T&gt;：异步操作的「回执单」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 表示「一个已经开始、将来会完成的异步操作」，你可以把它当成<strong>取餐号</strong>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;T&gt;</code> 是带结果的取餐号，完成后可以从里面取到一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T</code>。它<strong>不是线程</strong>——它只是对某个异步工作状态的句柄，底层可能由定时器、IO 完成端口、线程池或纯粹的内存状态来驱动。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task</strong>：无返回值的异步操作。对应 JS 里不带结果的 Promise，或者 Go 里只关心「做完没」的任务。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task&lt;T&gt;</strong>：带返回值的异步操作。await 它得到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T</code>；同一个已完成的 Task 可以重复 await（每次都立即返回同一结果），也可以直接读 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">task.Result</code>（前提是已完成）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>终态</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RanToCompletion</code>（成功）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Faulted</code>（抛异常）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Canceled</code>（被取消）。未完成的 Task 通常是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitingForActivation</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>常用创建方式</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.CompletedTask</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.FromResult</code>（已完成）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code>（定时）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code>（投递给线程池）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> 方法（编译器生成）。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          Task 像奶茶店的取餐号：拿到号不代表奶茶做好了，它只是让你「稍后凭号取餐」的凭证。你可以去逛一圈再回来（await），也可以站在柜台前死等（.Result，把路堵死）；做好了叫号（RanToCompletion），做失败了店员告诉你原因（Faulted），订单取消了就是 Canceled。号本身不是做奶茶的店员，Task 也不是线程。
          </p>
        </aside>
        <div class="mb-4">
          <Code language="csharp" :code="taskBasicsCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="taskBasicsOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task&lt;T&gt;</code> 几乎就是 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise&lt;T&gt;</code>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.FromResult(42)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.resolve(42)</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await task</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await promise</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Task.WhenAll</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.all</code>（下一节细讲）。两者都是 <strong>hot / eager</strong> 的：调用异步方法时工作立刻开始，不是等到 await 才开始（这一点和 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IEnumerable</code> 惰性序列不同）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task</code> 当成线程来用：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new Task(() =&gt; ...).Start()</code> 是过时写法，直接 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run(...)</code>。<br/>另外，对尚未完成的 Task 访问 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">task.Result</code> 会<strong>同步阻塞</strong>当前线程直到完成（和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Wait()</code> 一样），在 UI 线程或旧 ASP.NET 请求线程上可能死锁——第 8 节会模拟这个事故。</p>
        </aside>
      </section>

      <!-- 3. async/await 与状态机 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          async/await 语法糖与状态机原理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 没有运行时魔法，它们是<strong>编译器语法糖</strong>。编译器把带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> 的方法改写成：一个实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncStateMachine</code> 的状态机结构体 + 一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code> 方法 + 一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsyncTaskMethodBuilder</code>。理解状态机，你就能解释「为什么 async 方法在第一个 await 就返回」「为什么续体可能换线程」「为什么 async 有传染性」。
        </p>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">执行流程拆解（配合下面代码）</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>调用方执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LoadUserAsync()</code>，方法在<strong>当前线程</strong>上同步执行到第一个未完成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 之前。</li>
          <li>执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(400)</code> 拿到未完成的 Task，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetAwaiter()</code> 检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsCompleted</code>，结果为 false。</li>
          <li>编译器保存当前状态（state = 1、局部变量提升为状态机字段），通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OnCompleted</code> 注册续体，然后<strong>立即返回</strong>一个未完成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;string&gt;</code> 给调用方。</li>
          <li>调用方拿到 Task 后没有被阻塞，继续执行下一行（示例中的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[2]</code>）。</li>
          <li>400ms 后定时器触发，Task.Delay 完成，续体被安排到线程池执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code>。</li>
          <li>状态机从 state = 1 恢复，跳过 await 之前的代码，拿到结果并执行剩余语句，最后把结果设置到返回的 Task 上（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[3]</code>）。</li>
          <li>调用方在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await task</code> 处被唤醒，取出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"Alice"</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[4]</code>）。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="stateMachineDemoCode" title="Program.cs（观察「到 await 就返回」）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="stateMachineDemoOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">编译器生成的状态机（简化伪代码）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真正的生成代码很长（还要处理异常、ExecutionContext、builder 状态），但核心骨架如下，看懂了就能脑补任何 async 方法：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="stateMachinePseudoCode" title="编译器生成代码 · 极度简化示意" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>标了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 的方法，如果方法体里一个 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code> 都没有，编译器会警告 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CS1998</code>，并且整个方法<strong>同步执行完才返回</strong>。async 不是「开线程」，它只是给编译器一个生成状态机的信号；有没有真正异步，取决于你 await 的东西是不是异步 API。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>调用 async 方法却<strong>忘记 await</strong>（fire-and-forget）是经典线上事故：调用方继续往下走，后台任务还在跑；异常被吞进没人观察的 Task；如果后面的代码 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dispose</code> 了它要用的资源，后台任务就会炸。只有明确的后台任务才允许不 await，而且必须记录并自行处理异常。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>命名约定：异步方法以小写的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Async</code> 结尾（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ReadConfigAsync</code>），让调用方一眼看出「这里需要 await」。返回值优先用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task&lt;T&gt;</code>，不要用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">async void</code>（下一节第 6 点专门讲它为什么危险）。</p>
        </aside>
      </section>

      <!-- 4. 线程池调度 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          线程池调度：await 期间真的没有线程在等
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当异步 IO 完成时（例如网卡收到响应、磁盘读完数据），操作系统会通过 IOCP（Windows）或 epoll（Linux）通知运行时，运行时再把「续体」投递到 <strong>线程池（ThreadPool）</strong> 执行。整个等待期间，没有任何线程为这次 IO 空转。续体执行时可能落在<strong>不同的线程</strong>上——从代码里打印 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Environment.CurrentManagedThreadId</code> 能看到 await 前后线程号变化，所以<strong>不要依赖线程本地变量（ThreadStatic）在 await 前后保持不变</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">网络 / 磁盘 / 数据库 IO</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">await http.GetAsync(...)</code>、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">File.ReadAllTextAsync</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run(() =&gt; 同步 API)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">定时等待</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay(ms)</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep(ms)</code>（占着线程睡）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">CPU 密集计算</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run(() =&gt; 计算())</code>、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code></td><td class="px-4 py-2 border border-slate-200">在 async 方法里直接同步算，卡住调用方线程</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">纯内存小计算</td><td class="px-4 py-2 border border-slate-200">直接同步调用</td><td class="px-4 py-2 border border-slate-200">无脑包一层 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code>，白白增加调度开销</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="sequentialVsConcurrentCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="sequentialVsConcurrentOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面「并发等待」用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 作为预览：十个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(1000)</code> 的等待时间相互重叠，总耗时约 1 秒而不是 10 秒，而且全程没有占用 10 个线程。下一节会详细讲 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAny</code> 等组合器。
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先判断操作是「等 IO」还是「算 CPU」——等 IO 就用<strong>真正的异步 API</strong>（async all the way，一路 await 到最外层）；算 CPU 才用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 或 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Parallel</code>。千万不要用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 包住同步 IO——那只是把「阻塞一个线程」换成「阻塞线程池里的一个线程」，并发能力并没有变好。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 goroutine 调度器（GMP 模型）和 netpoller 也在做同一件事：goroutine 在等待网络 IO 时不占 OS 线程，数据到了再被调度回来继续跑——你在 Go 里写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">resp, err := http.Get(url)</code> 看起来是同步阻塞风格，但运行时在底层帮你挂起了 goroutine。<br/>
          区别：Go 是<strong>运行时自动挂起</strong>，函数不需要变成 async；C# 是<strong>编译期状态机 + 显式 await</strong>，调用链上的每个方法都要标 async 并 await（所谓的「染色函数」）。所以 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go f()</code> 更像 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Run</code>，而 C# 的 async 方法更像 Go 里「不阻塞 OS 线程的等待」。两者都靠少量内核线程调度大量并发任务，只是调度主体不同。
          </p>
        </aside>
      </section>

      <!-- 5. ConfigureAwait(false) -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          ConfigureAwait(false)：续体要不要回到「原来的上下文」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 默认会捕获当前的<strong>同步上下文</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SynchronizationContext.Current</code>，例如 WPF / WinForms 的 UI 线程）或 <strong>TaskScheduler.Current</strong>（旧 ASP.NET 的请求上下文），等操作完成后把续体<strong>Post 回去</strong>执行，保证「await 之后还能操作 UI 控件」。这就是为什么在控制台里 await 前后的线程号可能不同，而在 WPF 事件处理器里，await 之后依然在 UI 线程上。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code> 告诉运行时：<strong>不需要回到捕获的上下文</strong>，续体直接在完成它的线程（通常是线程池线程）上继续跑。它只影响 await <strong>之后</strong>的续体在哪个线程执行，不影响方法开头在哪个线程启动。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="configureAwaitCode" title="类库与 UI 层（示意）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>通用类库 / 框架代码</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code>。类库不应该依赖调用方的 UI 上下文，少一次 Post 回上下文也更高效，还能避免调用方同步阻塞时发生死锁（见第 8 节）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>应用层 / UI 事件处理器</strong>：默认（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(true)</code>）就好。因为 await 后要更新 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TextBox</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Button</code> 等 UI 控件，必须在 UI 线程上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ASP.NET Core</strong>：没有传统 SynchronizationContext，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code> 更多是习惯和微优化；但如果你写的是同时面向 .NET Framework 的共享类库，仍然应该加上。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>加了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code> 之后，await 后面的代码<strong>不再保证在 UI 线程 / 原上下文里</strong>。此时触碰 UI 控件、HttpContext、或线程亲和的缓存（如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ThreadStatic</code> 字段）会抛跨线程异常或读到脏数据。另外，它不是「把方法挪到后台线程」的开关，也不是同步阻塞调用异步的许可证。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记忆口诀：<strong>「库用 false，UI 用 true（默认）」</strong>。类库里每个 await 都加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">.ConfigureAwait(false)</code> 略显啰嗦，但在写共享库时这是 Industry 惯例；业务层（Controller / Service 面向当前请求）保持默认即可。</p>
        </aside>
      </section>

      <!-- 6. async void -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          async void 的坑：异常会直接炸掉进程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void</code> 方法<strong>不返回 Task</strong>，所以调用方无法 await 它，也无法用 try/catch 捕获它内部的异常。当 async void 方法在 await 之后抛出异常时，异常会被 Post 到 SynchronizationContext（没有上下文时就丢到线程池），成为<strong>未处理异常</strong>——在 .NET Core / .NET 5+ 控制台程序里会直接终止进程，而且调用处的 try/catch 根本接不住。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          唯一合法的 async void 场景是<strong>事件处理器</strong>（因为事件签名的返回类型就是 void，由框架调用）。即使如此，也要在处理器内部用 try/catch 把异常兜住，避免炸掉 UI 线程。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="asyncVoidDemoCode" title="Program.cs（⚠️ 运行后会直接崩溃）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="asyncVoidDemoOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">正确写法</h3>
        <div class="mb-4">
          <Code language="csharp" :code="asyncVoidFixCode" title="正确写法（类内成员示意）" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>除了手写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async void</code>，还要警惕<strong>隐式 async void</strong>：把 async lambda 传给返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Action</code> 的方法，例如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">list.ForEach(async x =&gt; await WorkAsync(x))</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEach(items, async x =&gt; ...)</code>。后者不会等每个异步操作完成，异常也会炸进程；并发异步请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code>（下一节）。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>async void 无法被 await，意味着单元测试没法可靠地等它完成（测试跑完了后台任务还在跑，断言失败或偶发通过），调用方也无法知道它什么时候结束、是否成功。除了事件处理器，<strong>一律返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task</code></strong>。</p>
        </aside>
      </section>

      <!-- 7. 异常在 Task 中的传播 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          异常在 Task 中的传播：Faulted 状态与 AggregateException
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          async 方法里抛出的异常不会直接抛给调用方，而是被状态机捕获并<strong>存进返回的 Task</strong>，Task 状态变为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Faulted</code>。调用方在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 这个 Task 时，异常才会<strong>原样重新抛出</strong>（保留原始类型和调用栈，通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ExceptionDispatchInfo</code> 还原），所以直接写 try/catch 包住 await 即可，和同步代码手感一致。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>await task</strong>：抛出最初的那个异常类型（例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileNotFoundException</code>），可以直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (FileNotFoundException)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>task.Exception</strong>：类型永远是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code>，里面包着原始异常（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerExceptions</code>）。多个任务失败时能一次看到全部（下一节 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhenAll</code> 会用到）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>task.Result / task.Wait()</strong>：同步阻塞等待，失败时抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code>（需要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (AggregateException)</code> 再取 InnerException），和 await 的异常体验不一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>第一个 await 之前就抛异常</strong>：也一样被存进 Task（调用 async 方法本身不会同步抛出），只是 Task 返回时已经是 Faulted 状态。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="taskExceptionCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="taskExceptionOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>如果 Task 失败了但<strong>从来没有被 await，也没有人读 task.Exception</strong>，这个异常就是「未观察异常（unobserved）」。.NET Core 默认不会让它崩进程，也不一定会打印日志——它会被静默吞掉，排查时非常痛苦。fire-and-forget 的任务必须在方法内部自己 try/catch + 记录日志，或者由统一的后台任务调度器管理。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在业务代码里，异常处理就写成 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">try { await DoAsync(); } catch (具体异常) { ... }</code>，不要用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code> + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">AggregateException</code> 去接。只有需要「汇总多个任务的失败」时才去读 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">WhenAllTask.Exception</code>。catch 时先接具体异常再兜底 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Exception</code>，并且至少记录日志或转成业务错误，不要空 catch 吞掉。</p>
        </aside>
      </section>

      <!-- 8. 同步调用异步与死锁 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          同步方法调用异步：.Result / .Wait() / GetAwaiter().GetResult() 的死锁风险
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          新手最常见的「想偷懒」写法是在同步方法里压住异步任务：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FetchAsync().Result</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Wait()</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.GetAwaiter().GetResult()</code>。在控制台里它看起来能跑，但在 WPF / WinForms / 旧 ASP.NET（.NET Framework）里，它可能让整个界面或请求<strong>永久卡死</strong>。
        </p>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">死锁是怎么一步步发生的</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>UI 线程调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FetchAsync()</code>，方法执行到第一个未完成的 await（例如网络 IO）。</li>
          <li>await 捕获 UI 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SynchronizationContext</code>，并把「拿到 IO 结果后继续执行的续体」登记为 Post 回 UI 线程。</li>
          <li>UI 线程调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.GetAwaiter().GetResult()</code>（或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code>），开始同步阻塞，UI 消息泵停摆，无法再处理任何排队消息。</li>
          <li>IO 完成，运行时把续体 Post 到 UI 的消息队列，等着 UI 线程来执行。</li>
          <li>UI 线程等 Task 完成，Task 等续体执行，续体等 UI 线程空闲 —— 三方循环等待，<strong>死锁</strong>。</li>
        </ol>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">等待方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否阻塞线程</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异常包装</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">有 SyncContext 时</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">await task</code></td><td class="px-4 py-2 border border-slate-200">否</td><td class="px-4 py-2 border border-slate-200">原始异常</td><td class="px-4 py-2 border border-slate-200">✅ 正常恢复</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">task.Result</code></td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200">AggregateException</td><td class="px-4 py-2 border border-slate-200">❌ 可能死锁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">task.Wait()</code></td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200">AggregateException</td><td class="px-4 py-2 border border-slate-200">❌ 可能死锁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">task.GetAwaiter().GetResult()</code></td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200">原始异常（不包装）</td><td class="px-4 py-2 border border-slate-200">❌ 仍然可能死锁</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用一个自制的「单线程消息泵」模拟 WPF 的 UI 线程（真实控制台没有 SynchronizationContext，直接写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code> 只会阻塞、不会死锁）。这段代码可以直接运行，用 1.5 秒的 Join 超时来证明死锁真的发生了。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="deadlockDemoCode" title="Program.cs（死锁现场复现）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="deadlockDemoOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">正确修法</h3>
        <div class="mb-4">
          <Code language="csharp" :code="deadlockFixCode" title="修法（类内成员示意）" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>「ASP.NET Core 没有 SynchronizationContext，所以 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code> 没事」是危险的误解：它确实极少直接死锁，但在高并发下会<strong>占着线程池线程空等</strong>，线程池来不及扩容时请求全部排队甚至雪崩（线程池饥饿），和死锁的后果一样严重。正确姿势只有一条：<strong>async all the way</strong>，让 await 一路向上传染到最外层入口。另外，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code> 捕获到的是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AggregateException</code>，直接 catch 原始异常类型会漏掉。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>控制台程序没有 SynchronizationContext，所以本文所有可运行示例里的顶层 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await</code> 都不会死锁（C# 7.1+ 支持顶级语句里的 await）。但如果你确实处在无法改签名的同步入口，临时手段是 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run(() =&gt; FetchAsync()).GetAwaiter().GetResult()</code>：把异步工作丢到没有 SyncContext 的线程池线程上再等，能避开上下文死锁，但它依然是阻塞，能改异步就改异步。</p>
        </aside>
      </section>

      <!-- 9. 与 Go 对比 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          对比 Go goroutine / channel：两套并发心智模型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          你已经了解 Go 的 goroutine 和 channel，这正是理解 C# 异步的最好参照。两者都在解决「用少量线程支撑大量并发」，但抽象层次和编程模型不同：Go 给你的是<strong>并发执行体 + 通信通道</strong>，C# 给你的是<strong>异步操作句柄（Task）+ await 等待点</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# async/await + Task</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go goroutine + channel</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">并发单位</td><td class="px-4 py-2 border border-slate-200">Task（Promise 式结果句柄）</td><td class="px-4 py-2 border border-slate-200">goroutine（可执行栈 + 调度实体）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">启动方式</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">async</code> 方法调用即启动到第一个 await；<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 投递线程池</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">go f()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">代码风格</td><td class="px-4 py-2 border border-slate-200">async 染色：一路 await；等待点显式标出</td><td class="px-4 py-2 border border-slate-200">同步阻塞风格，运行时自动挂起等待 IO 的 goroutine</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">等待多个任务</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">WhenAny</code>（下一节）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">sync.WaitGroup</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">errgroup</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">select</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">错误处理</td><td class="px-4 py-2 border border-slate-200">异常存进 Task，await 时抛出，try/catch 捕获</td><td class="px-4 py-2 border border-slate-200">显式返回 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">error</code>，调用方 if err != nil</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">取消</td><td class="px-4 py-2 border border-slate-200">协作式 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>（第 3 节）</td><td class="px-4 py-2 border border-slate-200">协作式 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">context.Context</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">通信方式</td><td class="px-4 py-2 border border-slate-200">Task 返回值 / 共享内存 + lock / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">channel 一等公民；也支持共享内存 + mutex</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">资源开销</td><td class="px-4 py-2 border border-slate-200">状态机对象（堆分配，可优化）</td><td class="px-4 py-2 border border-slate-200">goroutine 栈初始约 2KB，按需增长</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 async/await 和 JS 的 async/await 几乎是同一套语法和同一个心智模型（Promise ↔ Task，事件循环 ↔ 状态机 + 线程池）。它们共同的「缺点」叫<strong>着色函数（colored functions）</strong>：一个函数变成 async，调用它的函数也得是 async 并 await，一路向上传播；不能在一个同步函数里直接「用」异步结果，除非阻塞等待（前端没有 .Result，只能回调/Promise）。Go 的 goroutine 没有这个染色问题：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">go f()</code> 就在那儿跑，调用方不用改签名。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          记住这几组对应就够用了：<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task</code> ≈ 异步操作的 Promise（不是 goroutine 本身）；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.Run</code> ≈ 起一个后台 worker（类似 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go func()</code> 但借用线程池）；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await</code> ≈ goroutine 在 IO 上被 runtime 挂起 + 调度；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">CancellationToken</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.Context</code> 的取消信号；<br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Task.WhenAll</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errgroup.Group.Wait()</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">WaitGroup</code>，但异常聚合方式不同（下一节细讲）。<br/>
          差别最大的是错误模型：Go 把错误当值返回，调用方必须显式处理；C# 把错误当异常抛，一不留神就会漏掉（fire-and-forget），所以 C# 里「必须 await 或显式观察 Task」等同于 Go 里「必须检查 err」。
          </p>
        </aside>
      </section>

      <!-- 10. 实战：异步 HTTP + 文件 IO -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          实战：异步 HTTP + 文件 IO 全链路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实后端接口最常见的链路就是「调下游 HTTP → 解析 JSON → 写缓存文件 / 读回」。下面这个例子把本节的要点串起来：复用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpClient</code> 实例、设置超时、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetAsync</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EnsureSuccessStatusCode</code>、异步读写文件、try/catch 区分网络/超时异常。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="httpFileIoCode" title="Program.cs（需要联网，离线时会走 catch 分支）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="httpFileIoOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-4">常用的异步 IO API</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异步 API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">读整个文本文件</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">File.ReadAllTextAsync</code></td><td class="px-4 py-2 border border-slate-200">内部用异步流读取，不阻塞调用线程</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">写整个文本文件</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">File.WriteAllTextAsync</code></td><td class="px-4 py-2 border border-slate-200">大文件优先流式读写，避免一次占内存</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">按行读取大文件</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">File.ReadLinesAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">StreamReader.ReadLineAsync</code></td><td class="px-4 py-2 border border-slate-200">.NET 7+ 可用 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 逐行处理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">流拷贝</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Stream.CopyToAsync</code></td><td class="px-4 py-2 border border-slate-200">上传/下载/文件复制通用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">HTTP 请求</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">HttpClient.GetAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">SendAsync</code></td><td class="px-4 py-2 border border-slate-200">配合 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Timeout</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>（下一节）</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>千万别每次请求都 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new HttpClient()</code>（哪怕写了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using</code>）——频繁创建和销毁会耗尽本地端口 / socket，报 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SocketException</code>。正确做法：<strong>复用同一个 HttpClient 实例</strong>（它被设计为线程安全、可并发发起请求），或者注入 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IHttpClientFactory</code> 创建的客户端（ASP.NET Core 推荐，能自动处理 DNS 刷新和生命周期）。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>上述示例的输出依赖网络：能访问 jsonplaceholder 时会打印 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">title = delectus aut autem</code>；离线或超时则进入 catch 分支打印 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">网络请求失败（离线也能继续）</code>。注意 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">HttpClient</code> 超时抛出的是 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">TaskCanceledException</code>（继承自 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>），这就是为什么要单独 catch 它。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>生产级 HTTP 调用三件套：① 复用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">HttpClient</code>（或 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IHttpClientFactory</code>）；② 明确超时并传入 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>（下一节）；③ 检查 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">EnsureSuccessStatusCode()</code> 并用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ReadAsStringAsync</code> / 流式读取消费响应。文件路径用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Path.Combine</code> 拼接，别手拼反斜杠。</p>
        </aside>
      </section>

      <!-- 11. 常见错误与最佳实践 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与最佳实践速查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面散落的坑集中成一张表，写代码时对照检查：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ 反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">task.Result</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">.Wait()</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">GetAwaiter().GetResult()</code></td><td class="px-4 py-2 border border-slate-200">阻塞线程；有 SyncContext 时死锁；异常被包装</td><td class="px-4 py-2 border border-slate-200">一路 async/await 到最外层入口</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">把 async 方法写成 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">async void</code></td><td class="px-4 py-2 border border-slate-200">异常炸进程，无法 await，无法测试</td><td class="px-4 py-2 border border-slate-200">返回 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task</code>；事件处理器除外且内部 try/catch</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">调用异步方法不加 await（fire-and-forget）</td><td class="px-4 py-2 border border-slate-200">异常丢失、资源提前释放、顺序错乱</td><td class="px-4 py-2 border border-slate-200">必须 await；真后台任务用显式队列 + 内部兜底日志</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Task.Run(() =&gt; 同步 IO 方法)</code></td><td class="px-4 py-2 border border-slate-200">只是把阻塞挪到线程池，线程照样被占</td><td class="px-4 py-2 border border-slate-200">直接用异步 API（<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">*Async</code>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">async 方法里用 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code></td><td class="px-4 py-2 border border-slate-200">阻塞当前线程，失去异步意义</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">await Task.Delay</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">每次请求 new HttpClient</td><td class="px-4 py-2 border border-slate-200">端口/socket 耗尽</td><td class="px-4 py-2 border border-slate-200">复用静态单例或 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">IHttpClientFactory</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">空 catch 吞异常 / 只 catch Exception 不记录</td><td class="px-4 py-2 border border-slate-200">故障被隐藏，排查无迹可寻</td><td class="px-4 py-2 border border-slate-200">按具体异常分类处理，至少记录日志或转换业务错误</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">在 await 前后依赖线程本地状态</td><td class="px-4 py-2 border border-slate-200">续体可能换线程，数据丢失或串台</td><td class="px-4 py-2 border border-slate-200">把状态作为参数/局部字段传递，或用 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">AsyncLocal</code></td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>看到「丢弃 Task」（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">_ = DoAsync();</code>）要立刻警觉：这等于放出一个无人监管的异步任务。如果确实要 fire-and-forget，至少在方法内部包一层 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">try/catch</code> 记录异常，并明确它和请求生命周期的关系（请求结束时后台任务可能被取消或释放依赖）。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写下异步代码前的四条自检：① 这是 IO 等待还是 CPU 计算？（IO 用异步 API，CPU 用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code>）② 我是否 await 了每个 Task？③ 异常是否在 await 处被 try/catch 处理或向上传播？④ 类库里的 await 是否加了 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code>？下一节还会加上第 ⑤ 条：是否传了 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>。</p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同步 vs 异步</strong>：同步在 IO 上干等、占着线程；异步把线程还回去，靠回调/续体在 IO 完成后再继续。异步的收益是并发吞吐，不是单次耗时。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Task / Task&lt;T&gt;</strong>：异步操作的回执单，不是线程；有成功、失败、取消三种终态；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.CompletedTask</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.FromResult</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay</code> 是常用工厂。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态机原理</strong>：async 方法被编译器改写成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncStateMachine</code>，执行到第一个未完成的 await 就把控制权交还调用方，返回 Task；续体在完成后恢复执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>线程池与上下文</strong>：异步等待期间不占线程；续体可能换线程；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code> 让续体不回原上下文（类库用 false，UI 用默认 true）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个大坑</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void</code> 异常炸进程；fire-and-forget 异常被吞；同步阻塞异步（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Result</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetAwaiter().GetResult()</code>）在单线程上下文里死锁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常传播</strong>：异常存进 Task 变 Faulted，await 时原样重抛（保留类型与栈）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">task.Exception</code> 是 AggregateException，多个任务失败要靠它看全貌。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Go 对照</strong>：Task ≈ Promise 句柄，goroutine ≈ 执行体；Go 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">go</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">context</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errgroup</code>，C# 用 async/await + CancellationToken + WhenAll/WhenAny。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节进入<strong>Task 组合与异常处理</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 并发跑多个任务、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAny</code> 抢最快结果、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AggregateException</code> 汇总多个失败、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync</code> 做超时、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 做并发限流——把单个 Task 变成真正的并发编排。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-5-8-xml-config'" text="← 上一节：XML 与配置读取" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-6-2-task-combinators'" text="下一节：Task 组合与异常处理 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "同步 vs 异步" },
  { id: "sec-2", name: "Task 与 Task<T>" },
  { id: "sec-3", name: "async/await 状态机原理" },
  { id: "sec-4", name: "线程池与不阻塞线程" },
  { id: "sec-5", name: "ConfigureAwait(false)" },
  { id: "sec-6", name: "async void 的坑" },
  { id: "sec-7", name: "异常在 Task 中的传播" },
  { id: "sec-8", name: "同步调用异步与死锁" },
  { id: "sec-9", name: "对比 Go goroutine/channel" },
  { id: "sec-10", name: "实战：异步 HTTP + 文件 IO" },
  { id: "sec-11", name: "常见错误与最佳实践" },
  { id: "sec-12", name: "小结" },
]

const coffeeCode = `using System;
using System.Threading.Tasks;

async Task<string> PrepareCoffeeAsync()
{
    Console.WriteLine($"开始磨豆（线程 {Environment.CurrentManagedThreadId}）");
    await Task.Delay(500);
    Console.WriteLine($"咖啡好了（线程 {Environment.CurrentManagedThreadId}）");
    return "☕ 美式";
}

Console.WriteLine($"下单（线程 {Environment.CurrentManagedThreadId}）");
Task<string> preparing = PrepareCoffeeAsync();
Console.WriteLine($"等待期间去做别的事：洗杯子（线程 {Environment.CurrentManagedThreadId}）");
string coffee = await preparing;
Console.WriteLine($"收到 {coffee}");`

const coffeeOutput = `$ dotnet run
下单（线程 1）
开始磨豆（线程 1）
等待期间去做别的事：洗杯子（线程 1）
咖啡好了（线程 5）        ← 续体恢复时线程号可能变化（因运行环境而异）
收到 ☕ 美式`

const taskBasicsCode = `using System;
using System.Threading.Tasks;

// 1) 已经完成的 Task：没有真正异步，只是"立即可用的回执"
Task<int> cached = Task.FromResult(42);
Console.WriteLine($"cached: IsCompleted={cached.IsCompleted}, Status={cached.Status}");

// 2) 无返回值的 Task：Task.CompletedTask 是单例，避免 new Task 分配
Task done = Task.CompletedTask;
Console.WriteLine($"done: IsCompleted={done.IsCompleted}, Status={done.Status}");

// 3) Task<T> 携带结果：await 取出的是 T（不是 Task<T>）
Task<string> delayed = GetMessageAsync();
Console.WriteLine($"刚调用完: Status={delayed.Status}, IsCompleted={delayed.IsCompleted}");

string message = await delayed;
Console.WriteLine($"await 之后: {message}, Status={delayed.Status}");

// 4) Task.Run：把一段同步计算放到线程池
Task<int> sumTask = Task.Run(() =>
{
    int sum = 0;
    for (int i = 1; i <= 100; i++) sum += i;
    return sum;
});
Console.WriteLine("Task.Run 已提交，主线程继续执行下一行");
int sum = await sumTask;
Console.WriteLine($"1..100 求和 = {sum}, Status={sumTask.Status}");

static async Task<string> GetMessageAsync()
{
    await Task.Delay(300);
    return "异步结果已就绪";
}`

const taskBasicsOutput = `$ dotnet run
cached: IsCompleted=True, Status=RanToCompletion
done: IsCompleted=True, Status=RanToCompletion
刚调用完: Status=WaitingForActivation, IsCompleted=False
await 之后: 异步结果已就绪, Status=RanToCompletion
Task.Run 已提交，主线程继续执行下一行
1..100 求和 = 5050, Status=RanToCompletion`

const stateMachineDemoCode = `using System;
using System.Threading.Tasks;

async Task<string> LoadUserAsync()
{
    Console.WriteLine("  [1] LoadUserAsync 开始同步执行");
    await Task.Delay(400);   // ← 第一个未完成的 await：方法在这里“交还控制权”
    Console.WriteLine("  [3] 400ms 后从 await 恢复（续体）");
    return "Alice";
}

Console.WriteLine("[0] 调用 LoadUserAsync()");
Task<string> task = LoadUserAsync();          // 方法只执行到第一个 await 就返回 Task
Console.WriteLine($"[2] 调用方拿回 Task 继续执行：IsCompleted={task.IsCompleted}");

// 模拟调用方在等待期间做别的事
await Task.Delay(150);
Console.WriteLine("[2.5] 调用方已经干了别的事，现在才 await 结果");

string name = await task;
Console.WriteLine($"[4] 得到结果: {name}");`

const stateMachineDemoOutput = `$ dotnet run
[0] 调用 LoadUserAsync()
  [1] LoadUserAsync 开始同步执行
[2] 调用方拿回 Task 继续执行：IsCompleted=False
[2.5] 调用方已经干了别的事，现在才 await 结果
  [3] 400ms 后从 await 恢复（续体）
[4] 得到结果: Alice`

const stateMachinePseudoCode = `// 编译器把 LoadUserAsync 改写成类似下面的状态机（仅示意核心逻辑）
struct LoadUserStateMachine : IAsyncStateMachine
{
    public int State;                        // 0 = 开始, 1 = 等 Delay, -2 = 完成
    public TaskAwaiter DelayAwaiter;         // 保存 awaiter，恢复时拿结果
    public string Result;                    // 提升为字段的"返回值"

    public void MoveNext()
    {
        if (State == 0)
        {
            Console.WriteLine("  [1] LoadUserAsync 开始同步执行");
            DelayAwaiter = Task.Delay(400).GetAwaiter();

            if (!DelayAwaiter.IsCompleted)
            {
                State = 1;
                // 注册续体：Delay 完成后再次调用 MoveNext
                DelayAwaiter.OnCompleted(MoveNext);
                return;                      // ← 关键：立即返回，调用方拿到未完成的 Task
            }
        }

        if (State == 1)
        {
            DelayAwaiter.GetResult();        // 若有异常，在这里重新抛出
            Console.WriteLine("  [3] 400ms 后从 await 恢复（续体）");
            Result = "Alice";
        }

        State = -2;
        // builder.SetResult(Result) —— 把结果写到返回给调用方的 Task 上
    }
}`

const sequentialVsConcurrentCode = `using System;
using System.Diagnostics;
using System.Linq;
using System.Threading.Tasks;

async Task<int> SimulateIoAsync(int id)
{
    await Task.Delay(1000);   // 异步等待 1 秒：期间不占用任何线程
    return id * 10;
}

// 方式 A：逐个 await —— 10 个任务排成队，约 10 秒
var sw = Stopwatch.StartNew();
int totalSequential = 0;
for (int i = 1; i <= 10; i++)
    totalSequential += await SimulateIoAsync(i);
sw.Stop();
Console.WriteLine($"顺序 await：结果和={totalSequential}，耗时约 {sw.ElapsedMilliseconds}ms");

// 方式 B：先同时启动，再一起等 —— 10 个等待重叠，约 1 秒
sw.Restart();
Task<int>[] tasks = Enumerable.Range(1, 10).Select(SimulateIoAsync).ToArray();
int[] results = await Task.WhenAll(tasks);
sw.Stop();
Console.WriteLine($"并发等待：结果和={results.Sum()}，耗时约 {sw.ElapsedMilliseconds}ms");`

const sequentialVsConcurrentOutput = `$ dotnet run
顺序 await：结果和=550，耗时约 10093ms
并发等待：结果和=550，耗时约 1014ms
（毫秒数因机器负载而异，关键是 10000ms 级 vs 1000ms 级）`

const configureAwaitCode = `// 通用类库：不依赖调用方上下文，续体可以回到线程池
public async Task<string> ReadConfigAsync(string path)
{
    string text = await File.ReadAllTextAsync(path).ConfigureAwait(false);
    return text.Trim();
}

// UI 事件处理器：await 后要回来更新界面，所以不要 ConfigureAwait(false)
private async void OnLoadClicked(object sender, RoutedEventArgs e)
{
    try
    {
        string text = await ReadConfigAsync("config.json"); // 默认回到 UI 线程
        titleLabel.Text = text;                             // 安全：仍在 UI 线程
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}`

const asyncVoidDemoCode = `using System;
using System.Threading.Tasks;

async void FireAndForget()
{
    await Task.Delay(300);
    throw new InvalidOperationException("async void 里炸了");
}

async Task SafeAsync()
{
    await Task.Delay(100);
    throw new InvalidOperationException("async Task 里炸了");
}

try
{
    FireAndForget();       // 返回 void，try/catch 根本盯不住它
    Console.WriteLine("FireAndForget 已调用，try 块继续执行");
}
catch (Exception ex)
{
    Console.WriteLine("❌ 不会走到这里: " + ex.Message);
}

try
{
    await SafeAsync();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"✅ async Task 的异常能被捕获: {ex.Message}");
}

await Task.Delay(1000);
Console.WriteLine("如果还能看到这行，说明没崩");`

const asyncVoidDemoOutput = `$ dotnet run
FireAndForget 已调用，try 块继续执行
✅ async Task 的异常能被捕获: async Task 里炸了
Unhandled exception. System.InvalidOperationException: async void 里炸了
   at Program.<<Main>$>g__FireAndForget|0_0() in .../Program.cs:line 7
   at System.Threading.Tasks.Task.<>c.<ThrowAsync>b__128_1(Object state)
   at System.Threading.ThreadPoolWorkQueue.Dispatch()
   ...
（进程直接退出，最后一行永远不会打印；上面的 "try/catch 不会被打印" 分支没有执行）`

const asyncVoidFixCode = `// ✅ 事件处理器：唯一合法的 async void 场景，内部自己兜底
private async void OnSaveClicked(object sender, EventArgs e)
{
    try
    {
        await SaveAsync();
    }
    catch (Exception ex)
    {
        MessageBox.Show($"保存失败: {ex.Message}");
    }
}

// ✅ 普通异步方法：返回 Task，让调用方 await / 捕获异常
private async Task SaveAsync()
{
    await File.WriteAllTextAsync("data.txt", "saved");
}

// ❌ 不要这样：隐式 async void（ForEach 接收的是 Action）
// list.ForEach(async x => await WorkAsync(x));`

const taskExceptionCode = `using System;
using System.IO;
using System.Threading.Tasks;

async Task<string> ReadConfigAsync(string path)
{
    await Task.Delay(50);   // 模拟异步 IO 的准备阶段
    if (!File.Exists(path))
        throw new FileNotFoundException($"配置文件不存在: {path}", path);
    return await File.ReadAllTextAsync(path);
}

string missing = Path.Combine(Path.GetTempPath(), $"not-exist-{Guid.NewGuid():N}.json");

// 方式一：await + try/catch（推荐）
try
{
    string content = await ReadConfigAsync(missing);
    Console.WriteLine(content);
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"✅ try/catch 捕获: {ex.Message}");
}

// 方式二：先拿到 Task 不 await，观察它的内部状态
Task<string> faulty = ReadConfigAsync(missing);
await Task.Delay(100);  // 等它自己跑完（异常已被存进 Task，不会直接抛出）
Console.WriteLine($"IsFaulted = {faulty.IsFaulted}, Status = {faulty.Status}");
Console.WriteLine($"Exception 类型 = {faulty.Exception?.GetType().Name}");
Console.WriteLine($"InnerException 类型 = {faulty.Exception?.InnerException?.GetType().Name}");

// 方式三：.Result 会把异常包进 AggregateException
try
{
    _ = faulty.Result;
}
catch (AggregateException ex)
{
    Console.WriteLine($".Result 抛出 AggregateException，里面有 {ex.InnerExceptions.Count} 个异常: {ex.InnerException?.GetType().Name}");
}

Console.WriteLine("程序继续正常运行，没有被异常炸掉");`

const taskExceptionOutput = `$ dotnet run
✅ try/catch 捕获: 配置文件不存在: <临时目录>/not-exist-xxxx.json
IsFaulted = True, Status = Faulted
Exception 类型 = AggregateException
InnerException 类型 = FileNotFoundException
.Result 抛出 AggregateException，里面有 1 个异常: FileNotFoundException
程序继续正常运行，没有被异常炸掉
（路径因系统与随机 Guid 而异）`

const deadlockDemoCode = `using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

static async Task<string> FetchAsync()
{
    await Task.Delay(200);   // 模拟网络 IO；续体会被 Post 回捕获的 SyncContext
    return "服务器数据";
}

var ctx = new UiSyncContext();
var uiThread = new Thread(() =>
{
    SynchronizationContext.SetSynchronizationContext(ctx);
    ctx.Post(_ =>
    {
        Console.WriteLine("[UI 线程] 调用 FetchAsync().GetAwaiter().GetResult() ...");
        string data = FetchAsync().GetAwaiter().GetResult();  // ❌ 把唯一的 UI 线程卡住
        Console.WriteLine($"[UI 线程] 拿到: {data}");
    }, null);
    ctx.RunOnCurrentThread();   // 消息泵：本应由它执行排队回来的续体
});
uiThread.IsBackground = true;
uiThread.Start();

bool finished = uiThread.Join(1500);
Console.WriteLine(finished
    ? "✅ 没有死锁"
    : "❌ 1.5 秒无响应：续体排在队列里，而唯一的 UI 线程正卡在 GetResult() —— 死锁！");

// 模拟 WPF/WinForms 的单线程消息泵
sealed class UiSyncContext : SynchronizationContext
{
    private readonly BlockingCollection<(SendOrPostCallback Callback, object? State)> _queue = new();

    public override void Post(SendOrPostCallback d, object? state) => _queue.Add((d, state));

    public void RunOnCurrentThread()
    {
        foreach (var (callback, state) in _queue.GetConsumingEnumerable())
            callback(state);
    }
}`

const deadlockDemoOutput = `$ dotnet run
[UI 线程] 调用 FetchAsync().GetAwaiter().GetResult() ...
❌ 1.5 秒无响应：续体排在队列里，而唯一的 UI 线程正卡在 GetResult() —— 死锁！
（后台 UI 线程一直卡在 GetResult 等 Task 完成，Task 的续体在等 UI 线程空闲，程序只能靠 IsBackground 退出）`

const deadlockFixCode = `// ❌ 反模式：在同步方法里阻塞等待异步
public string GetData() => FetchAsync().GetAwaiter().GetResult();

// ✅ 正解：把同步方法改成异步，让 await 一路向上传染到入口
public async Task<string> GetDataAsync() => await FetchAsync();

// ✅ 类库的补充手段：续体不回调用方上下文，避免死锁（但别在 UI 代码里这么调用）
private static async Task<string> FetchAsync()
{
    await Task.Delay(200).ConfigureAwait(false);
    return "服务器数据";
}`

const httpFileIoCode = `using System;
using System.IO;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;

using var http = new HttpClient { Timeout = TimeSpan.FromSeconds(5) };
string cachePath = Path.Combine(Path.GetTempPath(), "csharp-async-todo.json");

async Task<string> FetchTodoAsync(int id)
{
    string url = $"https://jsonplaceholder.typicode.com/todos/{id}";
    Console.WriteLine($"→ GET {url}");
    using HttpResponseMessage response = await http.GetAsync(url);
    response.EnsureSuccessStatusCode();             // 非 2xx 抛 HttpRequestException
    string json = await response.Content.ReadAsStringAsync();
    await File.WriteAllTextAsync(cachePath, json);  // 异步写缓存
    Console.WriteLine("← 已写入本地缓存");
    return json;
}

try
{
    string json = await FetchTodoAsync(1);
    using JsonDocument doc = JsonDocument.Parse(json);
    string title = doc.RootElement.GetProperty("title").GetString() ?? "";
    Console.WriteLine($"title = {title}");

    string cached = await File.ReadAllTextAsync(cachePath);  // 异步读回
    Console.WriteLine($"缓存大小 = {cached.Length} 字符");
}
catch (HttpRequestException ex)
{
    Console.WriteLine($"网络请求失败（离线也能继续）: {ex.Message}");
}
catch (TaskCanceledException)
{
    Console.WriteLine("请求超时（5 秒）");
}
finally
{
    if (File.Exists(cachePath))
        File.Delete(cachePath);
}`

const httpFileIoOutput = `$ dotnet run
→ GET https://jsonplaceholder.typicode.com/todos/1
← 已写入本地缓存
title = delectus aut autem
缓存大小 = 83 字符`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">锁、Monitor 与 Interlocked</h1>
          <p class="text-sm text-slate-500 mt-1">驯服多线程共享状态：竞态条件、lock / Monitor、死锁、CAS 原子操作与内存可见性</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第5节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 竞态条件 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          竞态条件：为什么需要锁
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们学会了用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Run</code> 和线程池把工作丢到多个线程上并行执行。
          一旦<strong>多个线程读写同一块内存</strong>，问题就来了：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">counter++</code>
          看似一行代码，在 CPU 层面却是「<strong>读 → 加一 → 写回</strong>」三步，不是原子操作。两个线程可能同时读到旧值，各自加一后写回同一个数字——其中一次自增凭空消失。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">术语</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">竞态条件（Race Condition）</td>
                <td class="px-4 py-2 border border-slate-200">结果的正确性依赖线程执行的先后顺序</td>
                <td class="px-4 py-2 border border-slate-200">两个线程同时自增计数器，结果小于预期</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">数据竞争（Data Race）</td>
                <td class="px-4 py-2 border border-slate-200">多个线程无同步地访问同一内存，且至少有一个是写</td>
                <td class="px-4 py-2 border border-slate-200">一个线程读 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_balance</code>，另一个没加锁直接改它</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用两个 Task 各自自增 10 万次，期望结果是 20 万。为了稳定复现问题，每次自增在「读」和「写回」之间调用
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Yield()</code> 让出时间片，放大交错窗口：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="raceCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="raceOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          实际结果每次运行都不同（常见 12 万～18 万），但几乎总是小于期望值 200000。到底发生了什么？挑一段典型交错来看：
        </p>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>线程 1 执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int temp = counter</code>，读到 100。</li>
          <li>线程 1 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Yield()</code>，被操作系统挂起，temp 里还是 100。</li>
          <li>线程 2 执行到同一行，也读到 100，然后算好 101 写回内存。</li>
          <li>线程 1 恢复执行，把自己算好的 101 写回内存。</li>
          <li>两次自增结束，内存里只从 100 变成了 101 —— 丢了一次更新（Lost Update）。</li>
        </ol>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          两个人同时用两台 ATM 给同一个账户存钱。柜员 A 看到余额 1000，加上 100 准备写 1100；柜员 B 也看到余额 1000，加上 100 准备写 1100。
          两人先后写入 1100 —— 两笔存款只生效了一笔。解决办法不是让柜员眼疾手快，而是<strong>规定同一时间只能有一个人操作这个账户</strong>（加锁），或者<strong>让「读取并改余额」变成一个不可分割的动作</strong>（原子操作）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 主线程是<strong>单线程 + 事件循环</strong>，同一时刻只有一段 JS 在跑，所以 Vue/React 里普通状态更新根本不用担心这种数据竞争。
          但 Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">worker_threads</code> 共享
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">SharedArrayBuffer</code> 时就不一样了：
          需要 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.add</code>（≈ C# 的
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>）或
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.wait</code> / 互斥结构，普通读写同样会丢更新。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 goroutine 共享同一块堆内存，同样会出现数据竞争。Go 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 保护临界区，
          用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync/atomic</code> 做原子计数，还能用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">go run -race</code> 直接抓竞争。
          C# 对应的是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">lock</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>，但没有内置的 race detector。
          Go 还有一句名言：「不要通过共享内存来通信，而要通过通信来共享内存」—— 对应的 C# 工具是下一节的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>竞态 bug 最可怕的地方是「<strong>时有时无</strong>」：测试机单核时可能永远不复现，上线到多核服务器才爆炸，或者压力越大丢得越多。
          排查思路不是加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>，而是找到所有共享的可变状态，然后二选一：
          <strong>加同步（lock / Interlocked）</strong>或<strong>消除共享（不可变数据 / 单线程独占 / Channel 传递副本）</strong>。
          </p>
        </aside>
      </section>

      <!-- 2. lock 语句与 Monitor -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          lock 语句与 Monitor：同一把锁的两种写法
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 里最常用的互斥锁就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 语句。它需要一把「锁对象」（任意引用类型实例），
          进入时尝试获取，获取不到就<strong>阻塞等待</strong>；同一时刻只有一个线程能持有这把锁。关键点是：<strong>lock 的粒度是「对象」，不是代码块</strong>——
          只有锁<strong>同一个对象</strong>的代码块之间才互斥。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 只是语法糖，编译器会把它展开成
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Monitor.Enter</code> +
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/finally</code> +
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Monitor.Exit</code>。
          下面这个银行账户示例同时给出了两种写法，结果完全等价：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="lockCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="lockOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          10 个任务各循环 1000 次、每次加 1，初始余额 1000 → 最终必然是 1000 + 10000 = 11000。计算过程：
        </p>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>线程尝试进入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock (_gate)</code>，检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_gate</code> 是否被别的线程持有。</li>
          <li>空闲 → 记录持有者线程并进入临界区；已被占用 → 当前线程挂起，进入等待队列。</li>
          <li>临界区内安全地完成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_balance += amount</code>。</li>
          <li>离开代码块时，编译器生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Monitor.Exit</code> 释放锁，唤醒等待队列里的一个线程。</li>
          <li>即使临界区抛出异常，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 也保证锁被释放——这就是手写 Monitor 时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lockTaken</code> 判断的意义。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          编译器眼中的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock (_gate) { _balance += amount; }</code> 大致等价于下面这段：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="lockExpansionCode" title="lock 的编译展开（示意）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>可重入（Reentrant）</strong>：同一个线程在持有锁时再次 lock 同一个对象不会死锁，Monitor 用递归计数记录重入次数；但不要滥用，嵌套重入会让逻辑难以推理。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁的是对象，保护的是不变式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock</code> 里应该放「所有访问同一份可变状态的入口」——读写都要在锁里，只锁写不锁读仍然可能读到中间状态。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>同步原语，不是异步原语</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock</code> 会阻塞<strong>线程</strong>，不能在锁里 await（第 8 节细讲）。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>银行账户的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Balance</code> 属性一定要一起加锁。
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">decimal</code> 是 128 位值类型，读写不是单条原子指令；不加锁读可能读到「正在被改写」的中间态，
          而且业务上也会看到「扣款一半」的不一致快照。只给写加锁、读不加锁，等于给数据竞争留了后门。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>临界区要尽量短：不要在锁里做网络 IO、读大文件、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Thread.Sleep</code>，
          更不要在锁里调用外部传入的回调/事件/虚方法——你不知道对方会去拿哪把锁，死锁往往就是这样产生的。锁里只做「内存状态读写 + 简单计算」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>锁对象统一用私有只读字段：
          <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">private readonly object _gate = new();</code>（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">_lock</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">_syncRoot</code> 也可以）。
          它是 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">readonly</code>，防止锁对象被偷偷换掉；它是 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">private</code>，外部代码无法锁住它。
          在 .NET 9+ 还可以用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">System.Threading.Lock</code> 类型（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">private readonly Lock _gate = new();</code>），与 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">lock</code> 语句兼容且更高效；
          本文用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">object</code> 以兼容所有版本。
          </p>
        </aside>
      </section>

      <!-- 3. 锁对象选择 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          锁对象怎么选：不要 lock this / string / 公开对象
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          锁对象的选择有一条朴素原则：<strong>越私有、越专用、越不可能被外部拿到，越安全</strong>。
          每个需要保护的实例配一个独立的私有锁对象，既能防止外部干扰，也能让互不相关的实例并发执行、互不阻塞：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="lockObjectCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="lockObjectOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          两个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Counter</code> 实例各有自己的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_gate</code>，
          a 和 b 可以同时自增，不会互相等待。而字符串字面量 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"abc"</code> 会被 CLR <strong>驻留（String Interning）</strong>，
          所以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">s1</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">s2</code> 指向同一个对象——这正是不能 lock 字符串的原因。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ 错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (this)</code></td>
                <td class="px-4 py-2 border border-slate-200">外部代码也能 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (myObj)</code>，意外制造竞争甚至死锁；公开对象不可控。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (typeof(MyService))</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Type</code> 对象全进程唯一，所有用到这个类型的代码共用一把全局锁。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock ("myLock")</code></td>
                <td class="px-4 py-2 border border-slate-200">字符串字面量被 intern，进程内任何同字面量代码锁的都是同一个对象；不同运行时/拼接结果又不一定相同，行为不可预测。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (_publicField)</code></td>
                <td class="px-4 py-2 border border-slate-200">外部可以读取并锁住、甚至替换这个字段，锁的作用域完全失控。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (new object())</code></td>
                <td class="px-4 py-2 border border-slate-200">每次都是新对象，线程之间根本不互斥，等于没加锁。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (someValueType)</code></td>
                <td class="px-4 py-2 border border-slate-200">值类型会被装箱成不同对象，且编译器直接报 <strong>CS0185</strong>：lock 需要引用类型。</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>锁对象字段必须是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">readonly</code>。
          如果写成普通的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">private object _gate = new();</code>，
          某天有人为了「重置状态」把它重新赋值成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new object()</code>，
          正在等待旧锁的线程和新来的线程就会各持有不同的锁，互斥瞬间失效。修 bug 时别只盯着业务字段，也检查锁对象有没有被换过。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>静态状态要用<strong>静态锁对象</strong>保护：
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">private static readonly object s_gate = new();</code>。
          如果多个实例共享一个静态计数器却各自锁自己的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">_gate</code>，每个实例锁的不是同一个对象，保护不了静态字段。
          反过来，实例字段也不要用静态锁，否则所有实例被串行化，白白损失并发度。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          浏览器里 DOM 只在主线程操作，不需要锁；但如果用 Node <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">worker_threads</code> 多工作线程共享
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">SharedArrayBuffer</code>，就得靠专门的同步原语。
          另外像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">async-mutex</code> 这种库的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">runExclusive</code>，每次被锁的对象也应该是库自己管理的私有实例，
          而不是随手拿一个全局变量当锁——和 C# 选锁对象的道理完全一样：<strong>锁越私密越安全</strong>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有「随便找个对象当锁」的烦恼，因为锁是专门类型 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code>；
          但它有同样的约束：<strong>不要按值传递/复制使用过的 Mutex</strong>（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">go vet</code> 会警告 copy lock），
          因为复制会得到两把互不相干的锁，和 C# 重新赋值 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">_gate</code> 是同一类事故。
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 字段通常写成 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">mu sync.Mutex</code> 放在结构体里，零值即可用，天然私有。
          </p>
        </aside>
      </section>

      <!-- 4. 死锁与加锁顺序 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          死锁与加锁顺序
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          拿到一把锁之后还想拿第二把锁，是死锁最常见的土壤。经典场景是转账：A → B 需要同时锁住 A 和 B 两个账户，如果两个方向的转账同时发生，就可能出现
          「线程 1 持有 A 等 B，线程 2 持有 B 等 A」，谁也走不下去。死锁的四个必要条件各自都容易理解：
          <strong>互斥</strong>、<strong>持有并等待</strong>、<strong>不可抢占</strong>、<strong>循环等待</strong>。
          我们无法消除前三个（锁的本质如此），但可以<strong>打破循环等待</strong>——让所有线程以全局一致的顺序获取锁。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的程序先复现死锁，再用「按账户 Id 从小到大加锁」修复。为了稳定复现，示例用
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Barrier(2)</code> 确保两个任务都拿到第一把锁后再继续：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="deadlockCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="deadlockOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">死锁版本的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>任务 1 执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TransferUnsafe(alice, bob)</code>，拿到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">alice._gate</code>。</li>
          <li>任务 2 执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TransferUnsafe(bob, alice)</code>，拿到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bob._gate</code>。</li>
          <li>两个任务在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StartBarrier.SignalAndWait()</code> 汇合，确认双方都持有第一把锁后同时放行。</li>
          <li>任务 1 请求 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bob._gate</code>（被任务 2 持有）→ 阻塞。</li>
          <li>任务 2 请求 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">alice._gate</code>（被任务 1 持有）→ 阻塞。循环等待形成，永远解不开。</li>
          <li>主线程用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAny(all, Task.Delay(1000))</code> 等了 1 秒发现任务还没完成，超时后打印「发生死锁」。</li>
          <li>修复版 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TransferSafe</code> 先比较 Id，永远先锁 Id 小的再锁 Id 大的：Carol(1) 和 Dave(2) → 双方都先锁 Carol 再锁 Dave，同一时刻只有一个线程在做第二把锁的获取，不会循环等待。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          除了固定顺序，另一个兜底手段是<strong>给等待加超时</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Monitor.TryEnter</code> 超时就放弃并返回错误，
          避免无限期挂起（代价是业务要处理「暂时失败、稍后重试」）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="tryEnterCode" title="带超时的加锁（示意）" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          两辆车在只有一条车道的窄桥上对向行驶，桥中间各有一个人拿着对方的通行证——不先让对方过桥，谁都不肯后退。死锁就是这样：每个线程都「讲道理地」等着对方释放资源，结果谁也动不了。
          工程上的解法是规定通行顺序（按账户 Id 排序加锁），或者设一个等待超时，超时就退回路口重新来（<code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs">Monitor.TryEnter</code> + 重试）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 主线程不会出现「线程死锁」，但会出现<strong>异步逻辑死锁</strong>：Promise A <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">await</code> B 的结果，B 又 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">await</code> A 的结果，两个 Promise 永远 pending。
          Node 后端也常见类似场景：请求 1 占了数据库连接池的连接 A 等连接 B，请求 2 占了连接 B 等连接 A，连接池被耗尽后整个服务卡死。
          本质都是「持有并等待 + 循环等待」，修复同样是统一获取顺序或设置超时。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 也能用同样方式死锁，但 Go 运行时有一个杀手锏：
          当<strong>所有</strong> goroutine 都阻塞时，会直接 panic 并打印 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">all goroutines are asleep - deadlock!</code>。
          如果还有别的 goroutine 在跑（比如 HTTP 服务器监听循环），Go 就不会报错，服务只是某个请求永远挂着——这点和 C# 一样，只能靠设计规避。
          另外 Go 的 Mutex <strong>不可重入</strong>，同一个 goroutine 重复 Lock 会直接死锁；C# 的 lock/Monitor 可重入，二者在这一点上不同，移植代码时要特别小心。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要在持有一把锁时调用<strong>外部可控的代码</strong>（事件订阅者、接口实现、回调、属性 getter）。
          对方可能去获取另一把锁，而你完全不知道它的锁顺序，死锁就会以极难排查的方式出现。正确做法是：在锁内只收集/修改数据，出锁之后再触发通知或回调。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给每个业务对象定义明确的「锁层级 / 锁顺序」，并在注释里写下来（例如「资金相关锁按 Account.Id 升序获取」）；
          全局都遵守同一顺序，循环等待就无法成立。能用一把锁解决的问题不要拆成两把；能通过不可变快照 + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked.Exchange</code> 无锁替换的，就不要引入嵌套锁。
          </p>
        </aside>
      </section>

      <!-- 5. Interlocked -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Interlocked：CAS 与无锁原子操作
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果共享状态只是<strong>单个数字或引用</strong>，用锁有点杀鸡用牛刀。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Interlocked</code>
          提供了一组由 CPU 原子指令支撑的操作：不需要加锁、不会让线程阻塞，开销远小于 Monitor。最核心的三个：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Increment / Decrement / Add</code></strong>：原子的加一 / 减一 / 加任意值，常用来做计数器、统计指标。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Exchange</code></strong>：原子地把新值写进去，并返回旧值，常用于「状态替换 / 一次性初始化」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CompareExchange</code></strong>：CAS（Compare-And-Swap）——「如果当前值等于我期望的旧值，就换成新值，并告诉我原来的值」。它是所有无锁算法的基础积木，配合循环实现「乐观更新」。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="interlockedCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="interlockedOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          重点看 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UpdateMax</code> 的 CAS 循环，它是无锁编程的典型套路：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>读出当前 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">max</code> 的快照 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">current</code>。</li>
          <li>如果候选值不比它大，直接结束（无需修改）。</li>
          <li>调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CompareExchange(ref max, candidate, current)</code>：仅当内存里的 max 仍等于 current 时才写入 candidate。</li>
          <li>返回值等于 current 表示「没人抢先改」，更新成功；否则说明别的线程改过了，把返回值当作新的 current 重试。</li>
          <li>循环直到成功或发现候选值已经不够大。全程无锁、无阻塞、无死锁风险。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code> 如何选？
          记住这条边界：<strong>只有一个字段需要原子更新 → Interlocked；多个字段必须一起保持一致，或需要读-判断-写这整套逻辑独占 → lock</strong>。
          比如「余额 + 流水号 + 交易记录列表」必须同时变，就要用锁；而「请求计数 +1」「最大延迟取最大值」用 Interlocked 足够。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code> 和普通读写混用。
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked.Increment(ref counter)</code> 已经完成了「加一并写回」，别再写成
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">counter = Interlocked.Increment(ref counter)</code>；
          读取被 Interlocked 修改的字段时，请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked.Read</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Volatile.Read</code>（对 long 尤其重要），
          不要用裸的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">long</code> 读写去假设可见性和原子性。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>CAS 有经典的 <strong>ABA 问题</strong>：你读到的值从 A 被改成 B 又改回 A，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CompareExchange</code> 会误以为「没人动过」而成功。
          对简单计数器无伤大雅，但对<strong>对象引用组成的数据结构</strong>（无锁栈、无锁链表）可能破坏一致性。业务代码里不要手写无锁集合，优先用
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ConcurrentDictionary</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Channel</code> 或直接加锁。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked.Increment</code> 就像 JS 里多 Worker 共享
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Int32Array</code> 时用的
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.add(arr, 0, 1)</code>；
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">CompareExchange</code> 对应
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.compareExchange</code>；
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Exchange</code> 对应
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.exchange</code>。
          区别是浏览器里没有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">lock</code> 语句，多 Worker 共享状态只能靠 Atomics 自己写 CAS 循环或 postMessage 传消息。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync/atomic</code> 一一对应：
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">atomic.Int64.Add(1)</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked.Increment</code>，
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">atomic.CompareAndSwapInt32</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">atomic.Int64.CompareAndSwap</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked.CompareExchange</code>。
          Go 1.19+ 推荐使用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">atomic.Int64</code> 等类型而不是裸的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">atomic.AddInt64(&amp;x, 1)</code> 函数，C# 则一直是传 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ref</code> 的方式。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>统计指标、限流计数、一次性初始化、不可变状态对象引用替换（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Volatile.Write(ref _state, newState)</code>）优先用 Interlocked / 不可变数据；
          需要「读-判断-写」多步逻辑、或者多个字段要保持不变式时，老老实实用锁。无锁代码难写难测，业务代码里够用就好。
          </p>
        </aside>
      </section>

      <!-- 6. volatile 与内存模型 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          volatile 与内存模型
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          之前的问题都是「操作不是原子的」，还有一种更隐蔽的问题：<strong>线程看到的数据不是最新的</strong>。
          现代 CPU 有缓存、编译器和 JIT 会重排指令、甚至把循环里不变的内存读取提到循环外面。例如下面的工作线程：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">while (!_stop) loops++;</code>，
          如果 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_stop</code> 是普通字段，JIT 在 Release 模式下可能只读一次就把它缓存在寄存器里，
          主线程把它改成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">true</code> 后工作线程<strong>永远看不到</strong>，程序挂死。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">volatile</code> 关键字告诉编译器和运行时：这个字段每次读写都必须真正访问内存，并带有内存屏障语义（写 = release，读 = acquire），
          阻止重排和缓存。它保证<strong>可见性</strong>，但<strong>完全不保证原子性</strong>：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="volatileCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="volatileOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          执行流程如下（空转次数因 CPU 性能而异，每次运行都不同）：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>主线程创建 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StopFlagWorker</code> 并启动一个独立 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread</code> 运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Run()</code>。</li>
          <li>工作线程在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">while (!_stop)</code> 中反复读取 volatile 字段，因为每次都必须重新从内存读，能看到主线程的修改。</li>
          <li>主线程 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Thread.Sleep(500)</code> 后调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RequestStop()</code>，把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_stop</code> 写成 true（release 语义，之前的写入对外可见）。</li>
          <li>工作线程读到 true（acquire 语义），跳出循环并打印空转次数，线程结束。</li>
          <li>主线程 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">thread.Join()</code> 返回，打印确认信息。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          理解内存模型，只需要抓住两个词：<strong>acquire（获取）</strong>和 <strong>release（释放）</strong>。
          一个写操作带 release 语义，另一个线程的读操作带 acquire 语义，并且读到了这个写入的值，那么写线程在写之前的所有内存修改，对读线程在读之后都保证可见（happens-before）。
          常见的「建立 happens-before」的方式有：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原语</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能不能保护 counter++</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">volatile</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Volatile.Read/Write</code></td>
                <td class="px-4 py-2 border border-slate-200">单次读 acquire / 单次写 release，保证可见性与顺序</td>
                <td class="px-4 py-2 border border-slate-200">❌ 不能（读-改-写仍可交错）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Interlocked.*</code></td>
                <td class="px-4 py-2 border border-slate-200">原子操作 + 完整内存屏障</td>
                <td class="px-4 py-2 border border-slate-200">✅ 能（仅限单个变量）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitor</code></td>
                <td class="px-4 py-2 border border-slate-200">Exit 是 release，Enter 是 acquire（同一对象）</td>
                <td class="px-4 py-2 border border-slate-200">✅ 能（临界区内所有读写都受保护）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Volatile.Read / Write</code></td>
                <td class="px-4 py-2 border border-slate-200">把 volatile 语义用于局部变量、数组元素、不能标 volatile 的类型</td>
                <td class="px-4 py-2 border border-slate-200">❌ 不能（只是可见性工具）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">volatile</code> <strong>不等于线程安全</strong>！
          它只能修饰字段（不能修饰局部变量 / 参数），而且 64 位类型 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">long</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">double</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">decimal</code> 不允许用 volatile（编译错误 CS0677），
          对这些类型要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Volatile.Read/Write</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>。
          另外不要把 volatile 字段直接传给 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>（编译器会警告 CS0420：引用不会被视为 volatile）——用 Interlocked 就不要再标 volatile。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          在 JS 里，普通对象通过 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">postMessage</code> 是<strong>结构化克隆</strong>（拷贝一份，各玩各的），所以天然没有可见性问题。
          但 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">SharedArrayBuffer</code> 是真正共享的内存：MDN 明确要求跨 Worker 访问时必须使用
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.load</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.store</code>，
          普通下标读写不保证顺序与可见性。<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.load</code> 就相当于 C# 的 volatile 读。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 内存模型同样用 happens-before 描述：channel 发送先于对应接收、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 的 Unlock 先于后续 Lock、
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Once</code> 的 Do 完成先于返回、atomic 操作也有顺序保证。
          Go 没有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">volatile</code> 关键字：需要可见性时用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">atomic.Load</code>/<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Store</code>，
          或者用 channel/close 广播停止信号；更地道的做法是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">context.Context</code> 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Done()</code> channel。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>现代 C# 业务代码里，<strong>裸 volatile 用得越来越少</strong>。需要「让循环停下来」时，优先传 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>（异步友好、可组合、能取消 await）；
          需要发布一个不可变状态对象时，用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Volatile.Write(ref _state, newState)</code> + <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Volatile.Read</code>；
          只有在写底层库、无锁算法或性能临界路径时，才需要直接权衡 volatile 与内存屏障。
          </p>
        </aside>
      </section>

      <!-- 7. 其他同步原语 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          其他同步原语：SemaphoreSlim / ReaderWriterLockSlim / ManualResetEventSlim
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          互斥锁只解决「同一时刻一个人」的问题。实际工程里还有三类常见需求：<strong>限制同时进行的数量</strong>、<strong>读多写少</strong>、<strong>线程间发信号</strong>。
          对应到 .NET 的原语如下：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原语</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键 API / 注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SemaphoreSlim</code></td>
                <td class="px-4 py-2 border border-slate-200">限制并发数（信号量）；也可用 (1,1) 当异步互斥锁</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaitAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Release</code>；非重入；不绑定线程；轻量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReaderWriterLockSlim</code></td>
                <td class="px-4 py-2 border border-slate-200">读多写少：多读并发，写独占</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnterReadLock/WriteLock</code>；绑定线程，不支持 await；比 lock 重</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ManualResetEventSlim</code></td>
                <td class="px-4 py-2 border border-slate-200">手动复位事件：Set 后所有等待者放行，直到 Reset</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set / Reset / Wait</code>；阻塞线程；一次性启动协调常用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Barrier</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CountdownEvent</code></td>
                <td class="px-4 py-2 border border-slate-200">让 N 个线程在某个点集合 / 等待 N 件事全部完成</td>
                <td class="px-4 py-2 border border-slate-200">同步阻塞；异步场景优先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.WhenAll</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2">SemaphoreSlim：限制同时进行的数量</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          信号量维护一个计数器：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync()</code> 在计数大于 0 时减一并通过，否则异步等待；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Release()</code> 把计数加一，唤醒等待者。下面的例子限制最多 3 个任务同时运行：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="semaphoreCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="semaphoreOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">ManualResetEventSlim：等待一个信号</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「后台先加载配置，加载完通知主线程继续启动」。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ManualResetEventSlim(false)</code> 初始是「关闭」状态，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Wait()</code> 会阻塞线程直到有人调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Set()</code>。
          之所以叫「手动复位」，是因为 Set 后信号一直保持打开，所有 Wait 都能通过，直到你显式调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Reset()</code> 才关上（对比 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AutoResetEvent</code>：放行一个等待者后自动复位）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mreCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="mreOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">ReaderWriterLockSlim：读多写少</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          缓存、配置中心这类场景：99% 是读，偶尔写。普通 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 让读与读之间也互相排队；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReaderWriterLockSlim</code> 允许任意多个读锁同时持有，只有写锁需要独占：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="rwLockCode" title="ReaderWriterLockSlim 用法（片段）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>一定要在 finally 里退出锁</strong>：少写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ExitReadLock</code>，后续所有写线程永久阻塞，而且这种 bug 很难排查。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>支持升级</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnterUpgradeableReadLock</code> 允许读线程在持有读锁时检查数据，再按需升级成写锁；同线程默认不可重入（除非构造时传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LockRecursionPolicy.SupportsRecursion</code>）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>它也是「线程绑定」的同步原语</strong>：和 Monitor 一样，不能跨 await 使用；异步场景请用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SemaphoreSlim</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ConcurrentDictionary</code> + 不可变值。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim.Release()</code> 必须放在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> 中，确保异常路径也能归还名额，否则计数泄漏、后续任务永远进不来。
          而且 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> <strong>不可重入</strong>：同一个逻辑流程里重复 WaitAsync 会把信号量耗尽，自己把自己锁死（和 lock 不同）。
          另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ManualResetEventSlim</code> 实现了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>，长期运行的服务里记得 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using</code>，避免内核句柄泄漏。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 就像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">p-limit(3)</code> 或浏览器的「同一域名最多 6 个并发连接」；
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">ReaderWriterLockSlim</code> 像读写锁模式的缓存（读多写少时才划算）；
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">ManualResetEventSlim</code> 像手写一个 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">new Promise(resolve =&gt; { ...; resolve() })</code>，
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Wait()</code> 就是 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">await promise</code>。区别是 Promise 是异步的、不占线程，而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Wait()</code> 是阻塞的——在 C# 异步代码里后者要换成 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">TaskCompletionSource</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> ≈ Go 的带缓冲 channel 当信号量（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sem := make(chan struct{}, 3)</code>，占位 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sem &lt;- struct{}{}</code>、释放 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">&lt;-sem</code>）或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">golang.org/x/sync/semaphore</code>；
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ReaderWriterLockSlim</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.RWMutex</code>（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">RLock/RUnlock</code>）；
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ManualResetEventSlim</code> ≈ 用一个 channel 广播：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">done := make(chan struct{})</code>，准备完成时 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">close(done)</code>，等待方 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">&lt;-done</code>（close 会让所有接收者同时返回）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>优先使用高层抽象而不是手搓原语：限制并发用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code> 或 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">MaxDegreeOfParallelism</code>；
          协调多个异步任务完成用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code>；生产者-消费者用下一节的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code>。
          <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">ReaderWriterLockSlim</code> 只有「读远多于写且临界区不短」时才值得引入，先测量再优化。
          </p>
        </aside>
      </section>

      <!-- 8. async 中不要 lock -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          async 中不要 lock：用 SemaphoreSlim.WaitAsync
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Monitor</code> 是<strong>线程绑定</strong>的：A 线程 Enter，就必须由 A 线程 Exit。
          而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 之后代码可能在线程池的<strong>另一个线程</strong>上恢复执行。
          所以 C# 编译器直接禁止在 lock 语句体里写 await：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="asyncLockWrongCode" title="错误示例（无法编译）" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="asyncLockErrorOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          有些语言（比如老式 Java 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">synchronized</code> 块）不检查这种用法，结果就是各种诡异 bug 或线程饥饿。C# 在编译期帮你拦住了。
          正确的异步互斥做法是用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SemaphoreSlim(1, 1)</code> 当「异步互斥锁」：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await WaitAsync()</code> 获取，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Release()</code> 释放。
          等待期间不占用线程，线程池可以去干别的活：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="asyncLockCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="asyncLockOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          这个例子模拟了典型的「读-等待-写」流程：先读出旧余额，再 await 一段异步 IO（比如写数据库/调接口），最后写回。
          去掉 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">asyncLock</code> 的话，10 个任务几乎同时读到 1000，各自在 await 之后都写回 1100，
          最终结果很可能只有 1100 而不是 2000——JS 的异步函数也会在 await 处交错，是完全相同的逻辑问题。
        </p>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>第 1 个任务调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await asyncLock.WaitAsync()</code>，计数 1 → 0，立即进入临界区。</li>
          <li>其余 9 个任务也调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitAsync()</code>，计数为 0，返回未完成的 Task 并挂起等待（不占线程）。</li>
          <li>第一个任务读出 balance = 1000，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(10)</code>，控制权回到线程池；此时其他任务仍在等待信号量，不能进入临界区。</li>
          <li>第一个任务恢复，写回 balance = 1100，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 中 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Release()</code> 计数 +1，唤醒下一个等待者。</li>
          <li>下一个任务进入时读到 1100，加 100 写回 1200……10 个任务依次累加，最终 2000。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 里不能有 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code>（CS1996），也<strong>不要在 lock 里调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Result</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.Wait()</code></strong>。
          后者虽然能编译，但会同步阻塞线程，还可能死锁（比如 UI/ASP.NET 旧版同步上下文、线程池线程耗尽）。正确姿势是「一路 async 到底」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim(1, 1)</code> <strong>不可重入</strong>。如果在持有它的时候又调用了一个内部也 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await WaitAsync()</code> 同一个信号量的方法，
          就会永久等待（自己等自己释放）。解决办法：合理划分方法职责，确保外层持有锁时不重入；或者把共享状态交给单消费者 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Channel</code> 串行处理。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 没有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">lock</code>，但 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">async/await</code> 一样会在 await 处把控制权交出去：
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">const old = state; await delay(10); state = old + n;</code> 两个并发调用同样会丢更新。
          Node 里常用的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">async-mutex</code> 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">mutex.runExclusive(async () =&gt; &#123; ... &#125;)</code>，
          等价于 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim(1,1)</code> + try/finally。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有 async/await，但它教会我们另一种思路：<strong>不要共享内存</strong>，而是让一个专门的 goroutine 独占状态，其他协程通过 channel 发命令/数据给它处理（Actor 模型）。
          C# 里也可以用同样的套路：开一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;Command&gt;</code>，单个消费者循环逐条处理，天然串行、不需要锁——这就是下一节的主角。
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 阻塞的是持有它的 OS 线程，所以 Go 也强调临界区要短；C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim.WaitAsync</code> 则连线程都不占。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 纯内存、同步的短临界区 → 继续用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">lock</code>，即使方法本身是 async 也可以（只要 await 在 lock 之外）；
          ② 临界区里必须 await → 用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim(1,1)</code>，并给 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">WaitAsync(ct)</code> 传 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>，Release 放 finally；
          ③ 复杂状态协调 → 考虑用 Channel 单消费者串行化，或把状态做成不可变对象用 CAS 替换。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断能否用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 的标准很简单——看锁里有没有 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await</code>。
          有就用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim.WaitAsync</code>；没有就 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 更轻量、可重入、自动释放。
          不要因为「方法签名有 async」就把所有同步锁都换成 SemaphoreSlim——同步状态更新用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">lock</code> 完全没问题。
          </p>
        </aside>
      </section>

      <!-- 9. 与 Go 对比 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          与 Go 的 sync.Mutex / sync.WaitGroup 对比
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果你已经学过 Go 的并发章节，把两张表放在一起看会非常清晰：C# 和 Go 解决的是同一批问题，只是语法和默认习惯不同。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">互斥锁</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (obj)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitor</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Mutex</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">读写锁</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReaderWriterLockSlim</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.RWMutex</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">可重入？</td>
                <td class="px-4 py-2 border border-slate-200">✅ 可重入（Monitor 记录重入次数）</td>
                <td class="px-4 py-2 border border-slate-200">❌ 不可重入，重复 Lock 直接死锁</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">释放方式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock</code> 自动 finally；Monitor 手动 Exit</td>
                <td class="px-4 py-2 border border-slate-200">习惯 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">defer mu.Unlock()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">原子计数 / CAS</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Interlocked.Increment / CompareExchange</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync/atomic</code>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">atomic.Int64.Add</code> 等）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">等待 N 个任务完成</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.WhenAll(tasks)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.WaitGroup</code>（Add / Done / Wait）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">限制并发数</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SemaphoreSlim(3,3)</code></td>
                <td class="px-4 py-2 border border-slate-200">带缓冲 channel 当信号量 / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x/sync/semaphore</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">广播事件</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ManualResetEventSlim</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TaskCompletionSource</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chan struct{}</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">close(ch)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">竞态检测</td>
                <td class="px-4 py-2 border border-slate-200">无官方内置 race detector，靠设计、代码审查和压测</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">go run -race</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">go test -race</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          同样的「两个 goroutine 各加 20 万次」用 Go 写出来，就是 C# 第 2 节银行账户 / 第 5 节 Interlocked 的等价物：
        </p>

        <div class="mb-4">
          <Code language="go" :code="goMutexCode" title="main.go" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          几个容易踩的移植差异：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>WaitGroup ↔ Task.WhenAll</strong>：Go 启动 N 个 goroutine 前要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">wg.Add(N)</code>，每个 goroutine 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">defer wg.Done()</code>，最后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">wg.Wait()</code>。C# 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.WhenAll</code> 直接收集任务并等待，还能拿到汇总结果、观察异常。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>可重入性不同</strong>：Go 的 Mutex 不可重入，同一 goroutine 里两次 Lock 会挂死；C# 的 lock 同一线程可以嵌套进入同一个锁，但跨线程仍然互斥。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁对象 vs 专用类型</strong>：Go 用结构体字段 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mu sync.Mutex</code>，零值可用但不能复制；C# 用任意引用对象当锁，必须自己保证私有、readonly、唯一。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>阻塞模型不同</strong>：Go 的 goroutine 轻量，Mutex.Lock 阻塞 OS 线程但调度器会换别的 goroutine 上 CPU；C# 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock</code> 同样阻塞线程，在 async 世界会拖垮线程池，所以需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SemaphoreSlim.WaitAsync</code>。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Go 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">sync.WaitGroup</code> 和 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> 都对应前端的
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Promise.all(tasks)</code>；Go 的带缓冲 channel 信号量对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">p-limit</code>；
          Go 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">sync.RWMutex</code> 对应浏览器/Node 中常见的读写锁库。
          概念名字不同，要解决的问题三边几乎一一对应。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          回到 Go 后端生态：你在 Gin 的中间件里用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.Mutex</code> 保护内存缓存或限流计数，对应 ASP.NET Core 服务里用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">lock</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>；
          用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.WaitGroup</code> 并发调用多个下游服务，对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code>。
          下一节的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code> 则会和 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">chan</code> 做一次彻底对照。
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
          把这一节当成速查清单。下面这些反例都来自真实项目里的「多线程 bug 博物馆」：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="badPatternsCode" title="反例速查（不要照抄）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>只锁写不锁读</strong>：改数据的地方加了 lock，读数据的地方（属性、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToString()</code>、日志打印）没加 → 读到半更新状态或数据撕裂。读写都要走同一把锁。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁粒度太粗</strong>：把整个方法（包括 IO、序列化、外部调用）包进 lock → 所有请求排成一列，吞吐暴跌。只包住真正访问共享状态的最短代码。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>多把锁嵌套顺序不一致</strong>：A 锁里拿 B，B 锁里拿 A → 死锁。全局统一锁顺序，或避免嵌套锁。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>把 volatile 当锁用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">volatile int counter</code> 然后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">counter++</code> → 可见性有了，原子性没有，照样丢更新。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>在 async 方法里用 lock 包 await 或 .Result</strong>：前者编译失败，后者阻塞线程、可能死锁。用 SemaphoreSlim.WaitAsync 或把异步操作移到锁外。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁对象被替换或共享</strong>：重新赋值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_gate</code>、用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock(this)</code> / 字符串字面量 → 互斥范围失控。使用私有 readonly 专用对象。</span>
          </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>动手加锁前先问自己三个问题：<br/>
          ① <strong>这份状态真的需要共享吗？</strong>能改成每个任务各持一份局部变量 / 不可变对象，就不需要锁；<br/>
          ② <strong>只有单个字段吗？</strong>计数器、标志位、最大值 → 用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Interlocked</code>；<br/>
          ③ <strong>访问模式是什么？</strong>同步短临界区 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">lock</code>；跨 await 的异步临界区 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim(1,1)</code>；限制并发 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim(n,n)</code>；生产者-消费者 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code>；停止信号 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选型速记表——<strong>单变量原子更新 → Interlocked</strong>；<strong>多字段不变式（同步）→ lock</strong>；
          <strong>异步互斥 → SemaphoreSlim(1,1)</strong>；<strong>限并发 → SemaphoreSlim(n,n)</strong>；<strong>线程间发信号 → ManualResetEventSlim / TaskCompletionSource</strong>；
          <strong>读多写少 → ReaderWriterLockSlim（谨慎）</strong>；<strong>任务/消息传递 → Channel&lt;T&gt;（下一节）</strong>。
          </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>竞态的本质</strong>：多个线程无同步地读写共享可变状态，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">counter++</code> 是读-改-写三步，可能丢更新；这类 bug 时有时无，要靠设计与同步原语预防，不能靠运气。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>lock 与 Monitor</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lock (obj)</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitor.Enter/Exit</code> + try/finally 的语法糖，可重入、异常安全；锁的是对象，保护的是所有访问同一状态的入口（读写都要在锁内）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁对象选择</strong>：永远使用私有 readonly 专用对象 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">private readonly object _gate = new();</code>；不要 lock this、typeof、字符串字面量、公开对象、每次 new 的对象或值类型。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>死锁</strong>：打破循环等待——所有代码按全局一致的顺序加锁（如按 Id 排序），或使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitor.TryEnter</code> 超时；锁内不调用外部代码。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Interlocked</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Increment/Add/Exchange/CompareExchange</code> 基于硬件原子指令和 CAS，无锁无阻塞；适合单个计数器/标志/引用替换，不适合多字段复杂不变式。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>volatile 与内存模型</strong>：volatile 只保证单次读写的可见性与顺序（acquire/release），不保证原子性；lock 的 Exit/Enter 和 Interlocked 自带内存屏障；停止循环优先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CancellationToken</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>其他原语</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SemaphoreSlim</code> 限并发/异步互斥（非重入、Release 放 finally）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReaderWriterLockSlim</code> 读多写少；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ManualResetEventSlim</code> 手动复位事件广播。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>async 的规则</strong>：lock 里不能 await（CS1996），跨 await 的互斥用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SemaphoreSlim(1,1)</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaitAsync</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">finally Release</code>；不要在锁里同步等待异步任务。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>与 Go 对应</strong>：lock ≈ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Mutex</code>（但 C# 可重入，Go 不可重入）；Interlocked ≈ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync/atomic</code>；Task.WhenAll ≈ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.WaitGroup</code>；SemaphoreSlim ≈ 带缓冲 channel 信号量。</span>
          </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          锁就像「单人试衣间门口的钥匙」：一次只能一个人拿钥匙进去；Interlocked 像「自动发号机」，按钮一按就原子地吐出下一个号码，不需要一把钥匙；volatile 像「公告栏上的停止营业牌」，每次都要亲自抬头看，而不是凭记忆以为还没关门；
          SemaphoreSlim 像「只有 3 个车位的停车场」，第 4 辆车在门口排队等空位；ManualResetEventSlim 像「大门被彻底打开后，所有人都可以进出，直到有人重新把门关上（Reset）」。
          </p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          这一节我们一直在「管住共享内存」：加锁、原子操作、内存屏障。下一节换一种更优雅的思路——<strong>不直接共享内存，而是通过线程安全的队列传递消息</strong>。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Channels</code> 提供异步友好的生产者-消费者通道，内置等待、完成、背压和取消语义，
          很多需要手写 lock + 等待队列的场景都可以被一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code> 替代。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-6-4-threads-threadpool'" text="← 上一节：线程与线程池" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-6-6-channels-producer-consumer'" text="下一节：Channel 与生产者消费者 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "竞态条件" },
  { id: "sec-2", name: "lock 与 Monitor" },
  { id: "sec-3", name: "锁对象怎么选" },
  { id: "sec-4", name: "死锁与加锁顺序" },
  { id: "sec-5", name: "Interlocked" },
  { id: "sec-6", name: "volatile 与内存模型" },
  { id: "sec-7", name: "其他同步原语" },
  { id: "sec-8", name: "async 中不要 lock" },
  { id: "sec-9", name: "Go 对比" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

// 1. 竞态条件
const raceCode = `using System.Threading;

int counter = 0;

void Increment()
{
    int temp = counter;   // 读
    Thread.Yield();       // 让出时间片，放大交错窗口
    counter = temp + 1;   // 写回
}

Task t1 = Task.Run(() =>
{
    for (int i = 0; i < 100_000; i++) Increment();
});
Task t2 = Task.Run(() =>
{
    for (int i = 0; i < 100_000; i++) Increment();
});

await Task.WhenAll(t1, t2);
Console.WriteLine("期望结果: 200000");
Console.WriteLine($"实际结果: {counter}");`

const raceOutput = `$ dotnet run
期望结果: 200000
实际结果: 121635

# 实际结果每次运行都不同（常见 12 万～18 万），几乎总是小于 200000`

// 2. lock 与 Monitor
const lockCode = `using System.Threading;

var account = new BankAccount(1_000m);

var tasks = Enumerable.Range(0, 10).Select(i => Task.Run(() =>
{
    for (int j = 0; j < 1_000; j++)
    {
        if (i % 2 == 0) account.AddWithLock(1m);
        else account.AddWithMonitor(1m);
    }
})).ToArray();

await Task.WhenAll(tasks);
Console.WriteLine($"最终余额: {account.Balance}"); // 输出: 最终余额: 11000

sealed class BankAccount
{
    private readonly object _gate = new();
    private decimal _balance;

    public BankAccount(decimal initial) => _balance = initial;

    public decimal Balance
    {
        get { lock (_gate) return _balance; }
    }

    // 写法一：lock 语句（推荐）
    public void AddWithLock(decimal amount)
    {
        lock (_gate)
        {
            _balance += amount;
        }
    }

    // 写法二：显式 Monitor —— 编译器其实把 lock 展开成这样
    public void AddWithMonitor(decimal amount)
    {
        bool lockTaken = false;
        Monitor.Enter(_gate, ref lockTaken);
        try
        {
            _balance += amount;
        }
        finally
        {
            if (lockTaken) Monitor.Exit(_gate);
        }
    }
}`

const lockOutput = `$ dotnet run
最终余额: 11000`

const lockExpansionCode = `bool lockTaken = false;
Monitor.Enter(_gate, ref lockTaken);
try
{
    _balance += amount;
}
finally
{
    if (lockTaken) Monitor.Exit(_gate);
}`

// 3. 锁对象选择
const lockObjectCode = `using System.Threading;

var a = new Counter();
var b = new Counter();

var t1 = Task.Run(() => { for (int i = 0; i < 100_000; i++) a.Increment(); });
var t2 = Task.Run(() => { for (int i = 0; i < 100_000; i++) b.Increment(); });

await Task.WhenAll(t1, t2);
Console.WriteLine($"a = {a.Value}, b = {b.Value}");

object s1 = "abc";
object s2 = "abc";
Console.WriteLine($"字符串字面量是同一个对象吗? {ReferenceEquals(s1, s2)}");

sealed class Counter
{
    private readonly object _gate = new();
    private int _value;

    public void Increment()
    {
        lock (_gate)
        {
            _value++;
        }
    }

    public int Value
    {
        get { lock (_gate) return _value; }
    }
}`

const lockObjectOutput = `$ dotnet run
a = 100000, b = 100000
字符串字面量是同一个对象吗? True`

// 4. 死锁与加锁顺序
const deadlockCode = `using System.Threading;

var alice = new Account(1, "Alice", 1000m);
var bob = new Account(2, "Bob", 1000m);

Task all = Task.WhenAll(
    Task.Run(() => Account.TransferUnsafe(alice, bob, 100m)),
    Task.Run(() => Account.TransferUnsafe(bob, alice, 50m)));

Task winner = await Task.WhenAny(all, Task.Delay(1000));
Console.WriteLine(winner == all ? "两笔转账都完成" : "1 秒后仍未完成 → 发生死锁！");

var carol = new Account(1, "Carol", 1000m);
var dave = new Account(2, "Dave", 1000m);

await Task.WhenAll(
    Task.Run(() => Account.TransferSafe(carol, dave, 100m)),
    Task.Run(() => Account.TransferSafe(dave, carol, 50m)));

Console.WriteLine(carol);
Console.WriteLine(dave);

sealed class Account
{
    // 仅用于让两个任务都拿到第一把锁后再继续，稳定复现死锁
    private static readonly Barrier StartBarrier = new(2);
    private readonly object _gate = new();

    public int Id { get; }
    public string Name { get; }
    public decimal Balance { get; private set; }

    public Account(int id, string name, decimal balance)
    {
        Id = id;
        Name = name;
        Balance = balance;
    }

    // ❌ 危险：先锁 from 再锁 to —— 两个方向相反的转账会死锁
    public static void TransferUnsafe(Account from, Account to, decimal amount)
    {
        lock (from._gate)
        {
            StartBarrier.SignalAndWait();
            lock (to._gate)
            {
                from.Balance -= amount;
                to.Balance += amount;
            }
        }
    }

    // ✅ 按 Id 全局统一顺序加锁：先小后大，打破循环等待
    public static void TransferSafe(Account from, Account to, decimal amount)
    {
        Account first = from.Id < to.Id ? from : to;
        Account second = from.Id < to.Id ? to : from;

        lock (first._gate)
        {
            lock (second._gate)
            {
                from.Balance -= amount;
                to.Balance += amount;
            }
        }
    }

    public override string ToString() => $"{Name}: {Balance}";
}`

const deadlockOutput = `$ dotnet run
1 秒后仍未完成 → 发生死锁！
Carol: 950
Dave: 1050`

const tryEnterCode = `bool lockTaken = false;
try
{
    lockTaken = Monitor.TryEnter(_gate, TimeSpan.FromSeconds(1));
    if (!lockTaken)
    {
        Console.WriteLine("等待锁超时，放弃本次操作，稍后重试");
        return;
    }
    // 只有拿到锁才进入临界区
    _balance += amount;
}
finally
{
    if (lockTaken) Monitor.Exit(_gate);
}`

// 5. Interlocked
const interlockedCode = `using System.Threading;

int counter = 0;

var tasks = Enumerable.Range(0, 4).Select(_ => Task.Run(() =>
{
    for (int i = 0; i < 100_000; i++)
    {
        Interlocked.Increment(ref counter);
    }
})).ToArray();

await Task.WhenAll(tasks);
Console.WriteLine($"Interlocked.Increment 结果: {counter}");

int total = 0;
Interlocked.Add(ref total, 10);
Interlocked.Add(ref total, 32);
Console.WriteLine($"Interlocked.Add 结果: {total}");

int max = 0;

// CAS 循环：只有当候选值更大且「没人抢先改」时才写入
void UpdateMax(int candidate)
{
    int current = Volatile.Read(ref max);
    while (candidate > current)
    {
        int previous = Interlocked.CompareExchange(ref max, candidate, current);
        if (previous == current)
            return;                 // 交换成功，max 已更新为 candidate
        current = previous;         // 被别人抢先改了，用最新值重试
    }
}

foreach (int value in new[] { 42, 17, 99, 63 })
    UpdateMax(value);

Console.WriteLine($"CAS 求最大值: {max}");

int slot = 1;
int old = Interlocked.Exchange(ref slot, 2);
Console.WriteLine($"Exchange: 旧值={old}, 新值={slot}");`

const interlockedOutput = `$ dotnet run
Interlocked.Increment 结果: 400000
Interlocked.Add 结果: 42
CAS 求最大值: 99
Exchange: 旧值=1, 新值=2`

// 6. volatile
const volatileCode = `using System.Threading;

var worker = new StopFlagWorker();
var thread = new Thread(worker.Run);
thread.Start();

Thread.Sleep(500);
worker.RequestStop();
thread.Join();
Console.WriteLine("主线程：已确认工作线程退出。");

sealed class StopFlagWorker
{
    // volatile：每次读取都真正访问内存，避免 JIT 把读取提到循环外
    private volatile bool _stop;

    public void RequestStop() => _stop = true;

    public void Run()
    {
        long loops = 0;
        while (!_stop)
        {
            loops++;
        }
        Console.WriteLine($"收到停止信号，空转了 {loops:N0} 次后退出。");
    }
}`

const volatileOutput = `$ dotnet run
收到停止信号，空转了 394,694,984 次后退出。
主线程：已确认工作线程退出。

# 空转次数取决于 CPU 性能，每次运行都不同`

// 7. SemaphoreSlim
const semaphoreCode = `using System.Threading;

var gate = new SemaphoreSlim(3, 3); // 最多 3 个任务同时进入
int active = 0;
int maxActive = 0;

async Task RunJobAsync(int id)
{
    await gate.WaitAsync();
    try
    {
        int now = Interlocked.Increment(ref active);
        while (true)
        {
            int snapshot = Volatile.Read(ref maxActive);
            if (now <= snapshot) break;
            if (Interlocked.CompareExchange(ref maxActive, now, snapshot) == snapshot) break;
        }

        Console.WriteLine($"任务 {id:D2} 开始（当前活跃: {now}）");
        await Task.Delay(200); // 模拟耗时操作
        Console.WriteLine($"任务 {id:D2} 完成");
    }
    finally
    {
        Interlocked.Decrement(ref active);
        gate.Release(); // 必须在 finally 中归还名额
    }
}

var jobs = Enumerable.Range(1, 10).Select(RunJobAsync).ToArray();
await Task.WhenAll(jobs);
Console.WriteLine($"历史最大并发数: {maxActive}");`

const semaphoreOutput = `$ dotnet run
任务 01 开始（当前活跃: 1）
任务 02 开始（当前活跃: 2）
任务 03 开始（当前活跃: 3）
任务 01 完成
任务 04 开始（当前活跃: 1）
任务 02 完成
...
任务 10 完成
历史最大并发数: 3

# 任务开始/完成顺序每次可能不同，但任何时刻活跃数都不会超过 3`

// 7. ManualResetEventSlim
const mreCode = `using System.Threading;

using var ready = new ManualResetEventSlim(false);

var loader = Task.Run(() =>
{
    Console.WriteLine("后台：正在加载配置...");
    Thread.Sleep(300);
    Console.WriteLine("后台：配置已就绪");
    ready.Set();
});

ready.Wait(); // 阻塞主线程，直到 Set() 被调用
Console.WriteLine("主线程：收到就绪信号，继续启动服务");
await loader;

ready.Reset(); // 手动复位：之后 Wait 会重新阻塞
Console.WriteLine($"Reset 后再检查 IsSet = {ready.IsSet}");`

const mreOutput = `$ dotnet run
后台：正在加载配置...
后台：配置已就绪
主线程：收到就绪信号，继续启动服务
Reset 后再检查 IsSet = False`

// 7. ReaderWriterLockSlim
const rwLockCode = `var rw = new ReaderWriterLockSlim();
var cache = new Dictionary<string, string>();

string? Read(string key)
{
    rw.EnterReadLock();          // 多个读线程可同时持有
    try { return cache.GetValueOrDefault(key); }
    finally { rw.ExitReadLock(); }
}

void Write(string key, string value)
{
    rw.EnterWriteLock();         // 写线程独占
    try { cache[key] = value; }
    finally { rw.ExitWriteLock(); }
}`

// 8. async 与 SemaphoreSlim
const asyncLockWrongCode = `sealed class AccountService
{
    private readonly object _gate = new();

    public async Task DepositAsync(int amount)
    {
        lock (_gate)
        {
            await Task.Delay(10); // ❌ CS1996：无法在 lock 语句体中使用 await
        }
    }
}`

const asyncLockErrorOutput = `$ dotnet build
error CS1996: 无法在 lock 语句体中使用 await`

const asyncLockCode = `using System.Threading;

var asyncLock = new SemaphoreSlim(1, 1); // 计数 1 → 异步互斥锁
int balance = 1000;

async Task DepositAsync(int amount)
{
    await asyncLock.WaitAsync();
    try
    {
        int old = balance;          // 读
        await Task.Delay(10);       // 模拟异步 IO（此时不能锁线程）
        balance = old + amount;     // 写回
    }
    finally
    {
        asyncLock.Release();
    }
}

var tasks = Enumerable.Range(0, 10)
    .Select(_ => Task.Run(() => DepositAsync(100)))
    .ToArray();

await Task.WhenAll(tasks);
Console.WriteLine($"最终余额: {balance}"); // 输出: 最终余额: 2000`

const asyncLockOutput = `$ dotnet run
最终余额: 2000`

// 9. Go 对比
const goMutexCode = `package main

import (
	"fmt"
	"sync"
)

func main() {
	var mu sync.Mutex
	counter := 0
	var wg sync.WaitGroup

	for i := 0; i < 2; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := 0; j < 200000; j++ {
				mu.Lock()
				counter++
				mu.Unlock() // 实际项目里习惯写 defer mu.Unlock()
			}
		}()
	}

	wg.Wait()
	fmt.Println(counter) // 输出: 400000
}`

// 10. 常见错误
const badPatternsCode = `// ❌ 1. 每次 new 一把新锁：线程之间根本不互斥
lock (new object()) { counter++; }

// ❌ 2. 锁字符串字面量：被 intern，全进程共享同一个对象
lock ("counter-lock") { counter++; }

// ❌ 3. 锁 this / typeof：外部代码也能锁住同一个对象
lock (this) { _state++; }
lock (typeof(OrderService)) { _state++; }

// ❌ 4. lock 里 await：编译错误 CS1996
lock (_gate) { await Task.Delay(100); }

// ❌ 5. lock 里同步等待异步任务：阻塞线程，可能死锁
lock (_gate) { return LoadAsync().Result; }

// ❌ 6. 锁对象被重新赋值：两批线程锁的不是同一个对象
private object _gate = new();
void ResetGate() => _gate = new object();

// ✅ 正确姿势：私有、只读、专用的锁对象
private readonly object _gate = new();`
</script>

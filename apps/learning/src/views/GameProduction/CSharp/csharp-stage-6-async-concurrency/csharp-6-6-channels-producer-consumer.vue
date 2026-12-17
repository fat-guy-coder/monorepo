<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">Channel 与生产者消费者</h1>
          <p class="text-sm text-slate-500 mt-1">用 System.Threading.Channels 搭建异步、线程安全、带背压的生产者-消费者管道</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第6节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要 Channel -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 Channel：从锁到消息队列
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code> 保护共享内存。
          但如果想实现「生产者塞任务、消费者取任务」的队列，只靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Queue&lt;T&gt;</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code> 远远不够：
          队列空时消费者怎么<strong>异步等待</strong>而不空转 CPU？队列满时生产者怎么等？生产者全部结束后怎么通知消费者「没有更多数据了」？生产者中途崩溃怎么把异常告诉消费者？怎么取消等待？
          这些手写要组合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Monitor.Wait/Pulse</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ManualResetEventSlim</code> 和取消令牌，极易写错。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Channels</code> 把这些需求封装成了一个 API：
          <strong>线程安全、异步优先、FIFO 的通道</strong>。它在 .NET Core 3.0+ / .NET 5+ 中内置；更老的 .NET Standard 项目可安装同名 NuGet 包
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Channels</code>。核心类型：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel&lt;T&gt;</code></strong>：通道本体，通过静态工厂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel.CreateUnbounded&lt;T&gt;()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(capacity)</code> 创建。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code></strong>：写入端，只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync / TryWrite / WaitToWriteAsync / Complete / TryComplete</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code></strong>：读取端，只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAsync / TryRead / WaitToReadAsync / ReadAllAsync / Completion</code>。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先看一个最小可运行示例：无界通道，一个生产者写入 1～5，一个消费者用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 读完，生产者结束后调用 Complete：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异步等待</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">完成语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">背压 / 容量</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue&lt;T&gt;</code> + lock</td>
                <td class="px-4 py-2 border border-slate-200">❌ 要自己 Monitor.Wait/Pulse</td>
                <td class="px-4 py-2 border border-slate-200">自己维护标志位</td>
                <td class="px-4 py-2 border border-slate-200">自己判断 Count</td>
                <td class="px-4 py-2 border border-slate-200">单线程或纯同步小工具</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ConcurrentQueue&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">❌ 只能轮询 / 自旋</td>
                <td class="px-4 py-2 border border-slate-200">无</td>
                <td class="px-4 py-2 border border-slate-200">无界</td>
                <td class="px-4 py-2 border border-slate-200">多线程并发入队出队，消费者无需等待</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BlockingCollection&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">❌ 阻塞线程（Take/Add）</td>
                <td class="px-4 py-2 border border-slate-200">CompleteAdding</td>
                <td class="px-4 py-2 border border-slate-200">boundedCapacity，满时阻塞</td>
                <td class="px-4 py-2 border border-slate-200">旧代码、纯同步线程模型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">✅ await，不占线程</td>
                <td class="px-4 py-2 border border-slate-200">Complete / TryComplete（可带异常）</td>
                <td class="px-4 py-2 border border-slate-200">有界 / 无界 + FullMode 策略</td>
                <td class="px-4 py-2 border border-slate-200">现代异步后端：任务队列、流水线、限流缓冲</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="basicChannelCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="basicChannelOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">最小示例的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Channel.CreateUnbounded&lt;int&gt;()</code> 创建一个没有容量上限的通道，写入永远不会因为「满了」而等待。</li>
          <li>生产者循环 1～5 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync(i)</code>，每次几乎是同步完成（无界通道总有空间）；写完 5 后调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Writer.TryComplete()</code> 表示「不会再有新元素」。</li>
          <li>消费者执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach (int item in channel.Reader.ReadAllAsync())</code>：内部循环等待数据、取出一条、交出给循环体。</li>
          <li>消费者读到 5 之后再次等待时，发现通道已完成且已排空，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 正常结束，循环退出。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.WhenAll(producer, consumer)</code> 等两边都结束，最后打印「全部完成」。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意：生产/消费日志的<strong>打印顺序每次可能不同</strong>（两个任务在各自线程上跑，谁先抢到控制台不确定），
          但<strong>消费顺序永远是 1 → 2 → 3 → 4 → 5</strong>，每条元素只被消费一次——这是通道 FIFO 和线程安全的保证。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          通道就像面包店里的<strong>传送带 / 取餐台</strong>：生产者（烘焙师）把出炉的面包装到传送带上，消费者（打包员）从另一头取走。
          <strong>无界通道</strong> = 无限长的传送带，烘焙师一直放，哪怕打包员跟不上，面包越堆越多（内存暴涨）；
          <strong>有界通道</strong> = 烤盘只有 N 个位置，满了烘焙师就得等打包员腾出位置（背压）——虽然看起来慢了，但整个系统不会爆炸。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          如果你用过 Node / 浏览器，Channel 的几个近亲是：RxJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Subject</code>（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">next()</code> ≈ WriteAsync、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">complete()</code> ≈ Complete、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">for await (const x of iterable)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">await foreach</code>）；
          Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Worker.postMessage</code> 消息队列；以及 Node Stream 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">highWaterMark</code> 背压机制——
          区别是 Stream 的背压靠 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">write()</code> 返回 false，而 Channel 直接让你 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">await WriteAsync()</code> 挂起等待。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          如果你写过 Go 的并发章节，会觉得 Channel 非常眼熟：它就是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">chan T</code> 的 .NET 版本——同样有容量、阻塞读写、关闭信号、多生产者多消费者、
          方向限制（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code> 对应 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">&lt;-chan T</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">chan&lt;- T</code>）。
          最大区别是 C# 版本完全 async 化：等待时不占线程，而且关闭时可以携带异常。第 7 节会做完整逐项对照。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Channel 是<strong>队列</strong>，不是<strong>锁</strong>，也不是<strong>广播器</strong>。
          ① 只想限制并发数（同时最多 3 个外部调用） → 用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code>，不需要 Channel；
          ② 多个消费者读同一个 Channel 时，每条元素只交给<strong>其中一个</strong>消费者（分工），不是每人一份（广播）——广播请每个订阅者一个独立 Channel，或改用事件/观察者模式。
          </p>
        </aside>
      </section>

      <!-- 2. 创建通道 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          创建通道：Unbounded 与 Bounded
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          创建通道全部通过静态类 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Channel</code> 的工厂方法。两种容量模式：
          <strong>无界（Unbounded）</strong>不限制元素数量，写入不会因容量等待，适合「生产速率有上限或内存可控」的场景；
          <strong>有界（Bounded）</strong>指定容量 N，满了之后按 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FullMode</code> 策略处理（默认等待 = 背压），是生产环境更安全的默认选择。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="createChannelCode" title="创建通道的常见方式" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">选项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">默认值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义与建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BoundedChannelOptions.Capacity</code></td>
                <td class="px-4 py-2 border border-slate-200">必须传入且 &gt; 0</td>
                <td class="px-4 py-2 border border-slate-200">最多缓冲多少条；传 0 或负数直接抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ArgumentOutOfRangeException</code>。按「允许的突发量 × 单条大小」估算。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FullMode</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Wait</code></td>
                <td class="px-4 py-2 border border-slate-200">满了怎么办：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Wait</code>（等一下，背压）/ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropOldest</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropNewest</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropWrite</code>，详见第 5 节。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SingleReader</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code></td>
                <td class="px-4 py-2 border border-slate-200">声明「只有一个读者」的优化提示。确实只有一个消费者才设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code>，不要谎报。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SingleWriter</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code></td>
                <td class="px-4 py-2 border border-slate-200">声明「只有一个写者」的优化提示。同样必须属实。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AllowSynchronousContinuations</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code></td>
                <td class="px-4 py-2 border border-slate-200">设为 true 时，生产者写入后可能<strong>直接在生产者线程上同步执行消费者的后续代码</strong>，减少调度延迟；但消费者慢会拖住生产者，甚至引发重入/死锁。除非压测证明收益，否则保持 false。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">丢弃回调</td>
                <td class="px-4 py-2 border border-slate-200">无</td>
                <td class="px-4 py-2 border border-slate-200">有界通道可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(options, itemDropped)</code> 重载接收被丢弃的元素，用于计数/告警。</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          和 Go 的方向通道一样，C# 把读写两端拆成了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code>。
          对外只暴露对应的一端，可以在编译期防止「消费者误写」或「生产者误读」：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="workQueueCode" title="封装读写两端（示意）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(0)</code> 会抛出 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ArgumentOutOfRangeException</code>。
          C# 的 Channel <strong>没有 Go 那种「无缓冲 rendezvous」</strong>：Go 的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">make(chan T)</code> 要求发送方和接收方同时到达才算完成；C# 容量 1 的通道会先把元素放进缓冲区，
          发送方立即返回，并不等待消费者真正取走。需要严格「交接确认」时，要额外加一个回执 Channel 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TaskCompletionSource</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SingleReader</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SingleWriter</code> 是给实现的<strong>承诺</strong>，不是限制器。
          如果设了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SingleReader = true</code> 却起了两个消费者，属于未定义行为/可能丢数据或异常。
          别为了「可能快一点」乱设，先保持默认 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">false</code>，确定读写者唯一时再标 true。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>默认使用<strong>有界 + Wait</strong>：<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(new BoundedChannelOptions(100) { FullMode = BoundedChannelFullMode.Wait })</code>。
          只有在你确知上游速率可控、或关心最新值可以丢弃时，才考虑无界或 Drop 策略。
          组件对外暴露 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code> 而不是 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code>；容量和策略最好从配置读取，方便线上调参。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">new ReadableStream({ highWaterMark: 100 })</code> 或 Node Stream 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">objectMode: true</code> 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">highWaterMark</code>，
          就是「有界容量」的同类概念；超过水位后 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">write()</code> 返回 false 提醒你暂停生产。
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">SingleReader/SingleWriter</code> 则类似某些流库里「已知单消费者」的优化提示，都是基于使用方承诺换取实现性能。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(n)</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">make(chan T, n)</code>；
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Channel.CreateUnbounded&lt;T&gt;()</code> 在 Go 里没有内置等价物（通常自己用切片 + 锁 + 条件变量实现，或用大缓冲 channel 凑合）；
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">make(chan T)</code>（容量 0）在 C# 里没有直接对应。
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code> ≈ Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">&lt;-chan T</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">chan&lt;- T</code> 单向类型。
          </p>
        </aside>
      </section>

      <!-- 3. 读写 API -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          写入与读取：WriteAsync / ReadAsync / TryWrite / TryRead / WaitToReadAsync
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Channel 的 API 只有十来个方法，但每个都有明确的语义，混用很容易写出「看似能跑、偶尔丢数据」的 bug。先过一遍速查表：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">writer.WriteAsync(item, ct)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ValueTask</code></td>
                <td class="px-4 py-2 border border-slate-200">写入一条；满时（Wait 模式）异步等待直到有空位；通道已完成后抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">writer.TryWrite(item)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool</code></td>
                <td class="px-4 py-2 border border-slate-200"><strong>立即返回，不等待</strong>。Wait 模式下满返回 false；已完成返回 false；Drop 模式下即使丢弃也可能返回 true（靠回调统计）。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">writer.WaitToWriteAsync(ct)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ValueTask&lt;bool&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">等待「可能可以写」；已完成返回 false。一般直接用 WriteAsync 即可。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reader.ReadAsync(ct)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ValueTask&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">读取一条；空时异步等待；通道已完成且为空时抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reader.TryRead(out item)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bool</code></td>
                <td class="px-4 py-2 border border-slate-200"><strong>立即返回，不等待</strong>。空或已完成返回 false；有数据时取出并返回 true。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reader.WaitToReadAsync(ct)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ValueTask&lt;bool&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">异步等待「至少有一条可读」；已完成且排空返回 false；带异常完成时抛出异常。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reader.ReadAllAsync(ct)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">配合 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await foreach</code> 使用：读完全部缓冲数据，通道完成且排空后正常结束；带异常完成则抛出异常。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">writer.Complete(error?)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">void</code></td>
                <td class="px-4 py-2 border border-slate-200">标记写入结束；重复调用抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>。安全版本是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete</code>（返回 bool）。</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          组合这些 API 最常见的方式是「外层 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitToReadAsync</code> 等有数据，内层 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryRead</code> 把当前能拿的都拿完」。
          下面用容量为 2 的有界通道 + 慢消费者（每次处理 150ms）演示：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="boundedReadCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="boundedReadOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          重点观察生产者的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[生产]</code> 日志并没有一口气全部打印——它被容量 2 卡住了：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>生产者 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync(消息-1)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync(消息-2)</code> 立即完成：缓冲区上限 2，此时 [1, 2] 满。</li>
          <li>生产者调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync(消息-3)</code>：没有空位，返回未完成的 ValueTask，生产者挂起（不占线程）。</li>
          <li>消费者 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitToReadAsync()</code> 立即返回 true；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryRead</code> 取出消息-1，缓冲区空出一个位置，唤醒生产者把消息-3 放进去。</li>
          <li>消费者处理消息-1 时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(150)</code> 变慢，期间生产者最多只能推进到缓冲区再次满为止（消息-4 卡住）。</li>
          <li>循环推进，直到消息-5 写入后生产者调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryComplete()</code>。</li>
          <li>消费者把剩余元素读完，再次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitToReadAsync()</code> 时返回 false（已完成且排空），while 循环正常退出。</li>
          <li>两个任务都结束，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">channel.Reader.Completion.IsCompleted</code> 为 True。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么内层要用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">while (reader.TryRead(out ...))</code> 而不是直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await reader.ReadAsync()</code> 死循环？
          两种写法都正确：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitToReadAsync + TryRead</code> 的写法有一个额外好处——当通道已完成后，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WaitToReadAsync</code> 返回 <strong>false</strong>，你能优雅地结束循环，而不是靠捕获异常来控制流程。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryWrite</code> <strong>不会等待</strong>。在默认 Wait 模式下，缓冲区满时它直接返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">false</code>，元素根本没有入队。
          如果你写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">channel.Writer.TryWrite(item);</code> 却不检查返回值，就等于「悄悄丢数据」。
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryWrite</code> 适合「尝试入队，失败就返回 429/503 或走降级逻辑」；需要等待空位请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await WriteAsync</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">while (true) { var x = await reader.ReadAsync(); ... }</code> 而不处理关闭：
          通道完成且排空后 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAsync</code> 会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ChannelClosedException</code>，把它当正常结束信号来 catch 虽然能跑，但会混淆「正常关闭」和「真正异常」。
          优先用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WaitToReadAsync</code> 返回 false 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 正常退出。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>几乎所有异步 API 都接受可选的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code>：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">WriteAsync(item, ct)</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ReadAsync(ct)</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">WaitToReadAsync(ct)</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync(ct)</code>。
          取消时抛 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code>；在 ASP.NET Core 中把 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">HttpContext.RequestAborted</code> 传进去，客户端断开连接时等待会自动结束，不会泄漏后台等待任务。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          浏览器的 Web Streams API 和它几乎一一对应：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">reader.read()</code> 返回 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">&#123; value, done &#125;</code>，
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">controller.close()</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Complete()</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">controller.error(err)</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Complete(err)</code>；
          Node 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">for await (const chunk of readable)</code> 就像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">await foreach (var x in reader.ReadAllAsync())</code>。
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">TryRead</code> 类似带 0 超时的轮询/非阻塞 peek。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">WriteAsync</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ch &lt;- v</code>（缓冲满就阻塞）；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ReadAsync</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">&lt;-ch</code>；
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">TryWrite</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">TryRead</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">select &#123; case v := &lt;-ch: ... default: &#125;</code>（非阻塞尝试）；
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">for v := range ch</code>。
          区别是 C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 承载取消，Go 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">context.Context</code>。
          </p>
        </aside>
      </section>

      <!-- 4. Complete 与完成语义 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Complete 与完成语义：关闭写入端，排空缓冲
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Complete()</code> 的准确含义是「<strong>写入端关闭，不会再有新元素进来</strong>」，
          而不是「立刻停止读取」。已经缓冲在通道里的元素仍然可以被消费者正常读完；只有当通道同时<strong>已完成 + 已排空</strong>时，读取端才会收到结束信号。
          这套语义和生产-消费管道的优雅收尾完全吻合：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>关闭写入端</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Writer.Complete()</code> 标记完成；之后再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync</code> 会抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> 返回 false。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>排空旧元素</strong>：消费者继续读缓冲区里的数据，一个不丢；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryRead</code> 在有数据时仍返回 true。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>结束信号</strong>：排空后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaitToReadAsync</code> 返回 false，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAllAsync</code> 正常结束，所有消费者循环退出。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>重复关闭</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete()</code> 第二次调用会抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete()</code> 返回 false，不会抛异常。清理路径里推荐用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>带异常关闭</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete(exception)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete(exception)</code> 会把「上游出错」传给消费者：已有缓冲元素正常读完，随后读取端抛出异常（具体类型见下方注意）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>多生产者</strong>：必须在<strong>所有</strong>生产者都写完之后再 Complete，否则还没写完的生产者会撞上 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>。常用模式是所有生产者回到一个协调者，由协调者统一 Complete。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>多消费者</strong>：完成是<strong>广播</strong>的，每个消费者都会在自己读完/排空后看到结束，各自退出。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先看多生产者 + 协调者关闭的完整示例。3 个生产者各写 3 条消息（故意不同步，模拟耗时不同），一个后台 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">closer</code> 等全部生产者结束后才调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryComplete()</code>：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="completionCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="completionOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">多生产者收尾的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>启动 3 个生产者任务和一个更早启动的消费者任务；消费者立刻在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 里等待第一条数据。</li>
          <li>生产者 P1/P2/P3 分别以 30ms/60ms/90ms 间隔各写 3 条，通道无界，写入不会阻塞。</li>
          <li>closer 任务执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.WhenAll(producers)</code>，确认 3 个生产者全部写完 9 条后，调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryComplete()</code>。</li>
          <li>消费者把剩余消息消费完；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 看到「已完成 + 已排空」后正常退出，打印「共处理 9 条」。</li>
          <li>主线程 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.WhenAll(closer, consumer)</code> 返回，打印「主程序退出」。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          那么上游中途崩溃怎么办？<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Complete(error)</code> 让消费者先拿到已缓冲的元素，再收到异常。
          下面用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAsync</code> 循环演示（已缓冲的 1、2 仍可读出，之后抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ChannelClosedException</code>）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="faultedCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="faultedOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>消费者侧的异常类型不完全统一。在 .NET 8 中实测：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAsync</code> 把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Complete(error)</code> 的异常包装为
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ChannelClosedException</code>（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InnerException</code> 才是原始异常）；
          而 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WaitToReadAsync</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 会<strong>直接抛出原始异常</strong>。
          所以消费循环要么统一 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (Exception ex)</code> 并记录（区分 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> 取消与真正故障），要么统一用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAsync</code> 并 catch <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ChannelClosedException</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>「忘记 Complete」是 Channel 头号生产事故。消费者会永远停在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await WaitToReadAsync()</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 上，表现为后台任务永不退出、集成测试挂死、服务优雅停机超时。
          另一个变体是<strong>多生产者时某个生产者提前 Complete</strong>：其他生产者随后 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WriteAsync</code> 会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ChannelClosedException</code>。
          规则：<strong>写入端只有唯一的「关闭负责人」</strong>——要么是单独的生产者，要么是等 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll(producers)</code> 之后关闭的协调者。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>生产者用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">try / catch</code> 包住整个生产流程，无论成功失败都关闭通道并把异常带上：
          <br/>
          <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">try &#123; await ProduceAsync(writer); writer.TryComplete(); &#125;</code><br/>
          <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">catch (Exception ex) &#123; writer.TryComplete(ex); &#125;</code>
          <br/>
          消费者在循环外统一 catch：<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">OperationCanceledException</code> 视为正常停机，其他异常记日志/上报指标。这样既不会漏掉上游错误，也不会忘记关通道。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node Stream 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">readable.push(null)</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">writable.end()</code> 等价于 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Complete()</code>：告诉下游「没有更多数据」，但已经写入缓冲的数据还会继续被读完。
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">destroy(err)</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">controller.error(err)</code> 等价于 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Complete(err)</code>；
          RxJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">subject.complete()</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">subject.error(err)</code> 也是同一套语义。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Complete()</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">close(ch)</code>：关闭后接收方仍能把缓冲数据读完，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">for range ch</code> 才结束，之后读取得到零值（用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">v, ok := &lt;-ch</code> 判断）。
          差异有三：① Go 向已关闭 channel 发送会 <strong>panic</strong>，C# 抛 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ChannelClosedException</code> 或 TryWrite 返回 false；
          ② Go 只能由发送方关闭且重复 close 会 panic，C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">TryComplete()</code> 可安全重复调用；
          ③ Go 关闭时不能携带原因，错误要另开 err channel 或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">errgroup</code> 传递，而 C# 有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Complete(error)</code>。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          餐厅打烊就是 <code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs font-mono">Complete()</code>：厨师不再接新单（写入端关闭），但已经点好、还在台上的菜必须全部做完并端给客人（排空缓冲）；等最后一份菜上完，服务员才下班（消费者读到结束）。
          如果厨房中途着火（<code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs font-mono">Complete(error)</code>），已做好的菜照常上，然后必须告诉客人「抱歉，出问题了」；而如果厨师忘了喊「停止接单」，服务员会一直站在柜台等下一单，永远不会下班。
          </p>
        </aside>
      </section>

      <!-- 5. 有界通道与背压 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          有界通道与背压：FullMode 四种策略
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>背压（Backpressure）</strong>是指：当消费者处理不过来时，把压力反向传回生产者，让它减速或等待，避免数据在内存里无限堆积。
          无界通道没有背压——生产者跑得再快 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync</code> 都立刻完成，代价是内存持续上涨，最终 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OutOfMemoryException</code>，而且服务是慢慢变慢、延迟越来越大，而不是干净地拒绝请求。
          有界通道 + 默认的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FullMode.Wait</code> 就是最标准的背压实现：缓冲满时生产者的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync</code> 挂起，直到消费者腾出位置。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          但有些数据「旧的不如新的」，或者业务允许丢弃，这时可以选择另外三种 FullMode。由于官方文档的描述比较抽象，我们直接用一个程序实测容量为 3 的通道在写入 1～6 时各模式的表现（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryWrite</code> + 丢弃回调 + 最后排空）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="fullModeCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="fullModeOutput" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FullMode</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">满了怎么办</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实测保留（容量 3，写 1～6）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Wait</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync</code> 异步等待空位；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> 直接返回 false</td>
                <td class="px-4 py-2 border border-slate-200">[1, 2, 3]（4～6 未入队）</td>
                <td class="px-4 py-2 border border-slate-200">默认首选：订单、任务、消息等不允许丢的数据</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropOldest</code></td>
                <td class="px-4 py-2 border border-slate-200">丢弃队头最旧的元素，腾位置给新元素</td>
                <td class="px-4 py-2 border border-slate-200">[4, 5, 6]（丢掉 1, 2, 3）</td>
                <td class="px-4 py-2 border border-slate-200">只关心最新值：行情快照、实时监控指标、UI 状态帧</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropNewest</code></td>
                <td class="px-4 py-2 border border-slate-200">丢弃缓冲区里最新的一条（队尾），再放入新元素</td>
                <td class="px-4 py-2 border border-slate-200">[1, 2, 6]（丢掉 3, 4, 5）</td>
                <td class="px-4 py-2 border border-slate-200">保留最早的数据 + 最新一条（少见，注意它不等于「丢弃新来的」）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropWrite</code></td>
                <td class="px-4 py-2 border border-slate-200">丢弃<strong>正在写入的这一条</strong>，但操作本身视为「成功」</td>
                <td class="px-4 py-2 border border-slate-200">[1, 2, 3]（丢掉 4, 5, 6）</td>
                <td class="px-4 py-2 border border-slate-200">高负载时保旧弃新、限流丢包；注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> 仍返回 true</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          两个容易被忽略的细节：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>丢弃回调</strong>：三种 Drop 模式都可能在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> 返回 true 的同时把元素丢掉（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropWrite</code> 尤其反直觉）。
              想准确知道丢了多少，必须使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(options, itemDropped)</code> 重载，在回调里累加计数器/打指标，而不是看 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> 的返回值。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>DropNewest 的真实行为</strong>：它丢弃的是<strong>已经缓冲的最新一条</strong>，然后把新来的放进去；所以容量 3 写 1～6 后剩下 [1, 2, 6]，而不是 [3, 4, 5] 或 [1, 2, 3]。使用前务必用测试锁定预期。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          生产中最常见的用法还是固定一个容量 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DropOldest</code> 保留最新值，例如只保留最近 3 条行情快照：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="dropOldestSnippet" title="最新值通道（片段）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Drop 模式是「<strong>静默丢数据</strong>」策略，绝对不能用于订单、支付、库存扣减、日志审计等要求不丢的消息。
          只适用于「后一条会覆盖前一条语义」的可替换数据（行情、指标、最新状态、视频帧）；
          并且一定要通过 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">itemDropped</code> 回调和监控指标把丢弃数暴露出来，否则线上出问题你都不知道丢了多少。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>背压会沿着 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await WriteAsync</code> 一路传回上游。如果生产者是 HTTP 请求处理线程，消费者变慢会让 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WriteAsync</code> 一直等，请求响应变慢甚至超时——这是背压的<strong>正常特性</strong>，不是 bug。
          如果业务希望「宁可快速失败也不要排队」，就给 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WriteAsync</code> 传带超时的 CancellationToken，或改用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryWrite</code>，入队失败立刻返回 429/503。另外切忌在异步代码里对 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WriteAsync(...).Result</code> 同步等待，容易线程池饥饿或死锁。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>按数据语义选策略：<br/>
          ① <strong>一条都不能丢</strong> → 有界 + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Wait</code>，容量尽量大并配合队列长度监控，同时考虑持久化（真正不丢要靠数据库/MQ）；<br/>
          ② <strong>只要最新值</strong> → 有界 + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">DropOldest</code>，丢弃计数上报指标；<br/>
          ③ <strong>快速失败/拒绝</strong> → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TryWrite</code> 判断返回值，返回 429/503；<br/>
          ④ <strong>所有通道都应有容量上限</strong>，无界只能出现在你明确论证过上游速率受控且内存有界的场景。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node 的流背压：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">writable.write(chunk)</code> 在缓冲超过 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">highWaterMark</code> 时返回 false，调用方应等待 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">drain</code> 事件再继续写——这就是手写版的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Wait</code> 模式；
          RxJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">auditTime</code> / 丢弃操作符大概就是 Drop 策略；
          浏览器里「只保留最新一帧」用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">requestAnimationFrame</code> 丢弃过期帧，和 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">DropOldest</code> 同理。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的缓冲 channel 满了之后 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ch &lt;- v</code> 阻塞，等价于 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Wait</code>；
          Go 没有内置 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">DropOldest/DropNewest/DropWrite</code>，要自己写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">select &#123; case ch &lt;- v: default: &#125;</code>（丢弃新来的，≈ DropWrite）或接收端主动消费/丢弃。
          Go 的无缓冲 channel 则是最严格的背压——发送方必须等到接收方就绪；C# 没有直接等价物。
          </p>
        </aside>
      </section>

      <!-- 6. 生产者-消费者实战 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          生产者-消费者模式实战
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          综合前面的知识，搭一个贴近后端服务的订单处理管道：4 个生产者任务模拟接收上游订单（共 20 单），写入容量 16 的有界通道（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Wait</code> 背压）；
          3 个 worker 消费者并发处理，其中订单号能被 5 整除的模拟「处理失败」，其余成功；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentDictionary</code> 汇总每个订单的状态，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked</code> 统计成功/失败数：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="pipelineCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="pipelineOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">这个管道的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>创建容量 16、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FullMode.Wait</code>、允许多读多写的通道。</li>
          <li>启动 3 个 worker 消费者任务，每个都 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 持续消费；多个消费者会自动「分工」，同一条订单只会被一个 worker 取到。</li>
          <li>启动 4 个生产者任务，每个写入 5 条订单（订单号 1～20）；某条订单号 % 5 == 0 时 worker 只计数失败、写入结果字典，不抛异常（真实项目里通常会记录日志并投递到死信通道）。</li>
          <li>主线程 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.WhenAll(producers)</code> 等所有生产者写完。</li>
          <li>调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">channel.Writer.TryComplete()</code> 关闭写入端（注意：不是在每个生产者里 Complete）。</li>
          <li>worker 读完剩余元素后 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 结束；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.WhenAll(workers)</code> 等全部消费者退出。</li>
          <li>输出统计：成功 16、失败 4、总计 20。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          真实项目里每个元素处理失败不应该让 worker 退出，而是要在循环体内 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/catch</code>，决定重试还是转入「死信通道」（另一个 Channel，由单独的任务记录/告警/人工处理）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="deadLetterCode" title="死信通道模式（片段）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>消费者循环里<strong>一定要处理单条元素的异常</strong>。如果 worker 在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 体内直接抛异常且没人捕获，整个 worker 任务会 faulted，
          <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 循环终止——单 worker 时通道再也没人消费，有界通道很快写满，所有生产者卡在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WriteAsync</code> 上，故障迅速扩散。
          多 worker 时少一个消费者，但同样要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll(workers)</code> 把异常观察并记录，否则会被静默吞掉。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Channel 是<strong>进程内队列</strong>，数据在内存里：进程重启/崩溃后队列中的任务就丢了，不能当持久化消息队列用。
          要求「重启不丢、跨服务分发、削峰填谷」的场景应该用 RabbitMQ / Kafka / Redis Streams + 数据库 Outbox 模式；
          Channel 适合「单进程内衔接快慢模块」「后台任务队列」「请求与后台处理的解耦」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>一个健壮的管道模板：<br/>
          ① 有界通道：<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(new BoundedChannelOptions(capacity) &#123; FullMode = Wait &#125;)</code>；<br/>
          ② 先启动消费者、再启动生产者（避免无谓等待）；<br/>
          ③ 生产者组统一 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAll</code> → 唯一负责人 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TryComplete()</code> → 等消费者退出；<br/>
          ④ 消费者内逐条 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">try/catch</code> + 重试/死信；<br/>
          ⑤ 全链路传 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 做优雅停机；<br/>
          ⑥ 暴露指标：队列长度（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">reader.CanCount ? reader.Count : -1</code>）、成功/失败/丢弃计数、处理延迟。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这个架构很像 Node 里的 worker pool：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">piscina</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">bullmq</code> / 手写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">p-limit</code> + 任务队列；
          也像浏览器里「主线程把重活丢给固定数量的 Web Worker」。
          区别是 C# 的通道和 worker 共用同一个进程地址空间，不需要 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">postMessage</code> 序列化（除非你主动序列化跨进程），复制成本更低；
          代价就是上面警告说的：没有持久化，进程退出数据即丢。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这就是 Go 最经典的 <strong>worker pool</strong>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">jobs := make(chan WorkItem, 16)</code>，启动 N 个 worker <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">for job := range jobs</code>，
          生产者 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">jobs &lt;- job</code>，全部生产完 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">close(jobs)</code>，用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">sync.WaitGroup</code> 等 worker 退出。
          换成 C# 后，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">range jobs</code> → <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">await foreach (var job in reader.ReadAllAsync())</code>，
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">wg.Wait()</code> → <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">await Task.WhenAll(workers)</code>，结构几乎可以逐行对照。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          餐厅后厨：4 个接单员（生产者）把订单放进一个最多夹 16 张的订单夹（有界 Channel），夹子满了接单员必须等厨师取单（背压）；
          3 个厨师（workers）从订单夹里抢单，每张单只由一个厨师做；打烊时接单员全部下班后，店长宣布「停止接单」（Complete），厨师把夹子里剩下的订单全部做完才收工。
          某道菜做砸了（异常），不能直接摔门走人（让 worker 挂掉），而是要倒掉重做或标记报废交给值班经理（死信通道），然后继续接下一单。
          </p>
        </aside>
      </section>

      <!-- 7. 与 Go channel 对比 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          与 Go channel 对比
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 的 channel 是语言内建、使用 goroutine 的并发原语；C# 的 Channel 是库、围绕 async/await 设计。两者解决同一个「通过传递消息来共享数据」的问题，但细节差异不少：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# Channel&lt;T&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go chan</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">无缓冲（rendezvous）</td>
                <td class="px-4 py-2 border border-slate-200">❌ 无直接等价物（最小容量 1 且会先缓冲）</td>
                <td class="px-4 py-2 border border-slate-200">✅ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">make(chan T)</code>，收发双方必须同时就绪</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">有界缓冲</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel.CreateBounded&lt;T&gt;(n)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">make(chan T, n)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">无界缓冲</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Channel.CreateUnbounded&lt;T&gt;()</code></td>
                <td class="px-4 py-2 border border-slate-200">❌ 无内置；自己加锁 + 切片或超大缓冲凑合</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">方向限制</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">&lt;-chan T</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chan&lt;- T</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">阻塞发送 / 接收</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await WriteAsync</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await ReadAsync</code>（异步，不占线程）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ch &lt;- v</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">&lt;-ch</code>（阻塞当前 goroutine，但调度器可跑其他 goroutine）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">非阻塞尝试</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryRead</code> 返回 bool</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">default</code> 分支</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">多路复用（同时等多个通道）</td>
                <td class="px-4 py-2 border border-slate-200">❌ 无 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select</code>；可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.WhenAny(reader.WaitToReadAsync(), ...)</code> 模拟（注意取消与竞态）</td>
                <td class="px-4 py-2 border border-slate-200">✅ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select</code> 原生支持多 channel + default + 超时 + context</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">关闭 / 完成</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete(ex?)</code>；可携带异常；重复关闭安全方式为 TryComplete</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">close(ch)</code>；只能关闭一次；不能携带原因（错误另用 channel/errgroup）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">关闭后读取</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAllAsync</code> 正常结束；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryRead</code> 返回 false；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAsync</code> 抛异常</td>
                <td class="px-4 py-2 border border-slate-200">立即返回零值，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v, ok := &lt;-ch</code> 的 ok 为 false；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for range</code> 结束</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">关闭后写入</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync</code> 抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite</code> 返回 false</td>
                <td class="px-4 py-2 border border-slate-200">✅ panic（运行时错误）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">FullMode / 丢弃策略</td>
                <td class="px-4 py-2 border border-slate-200">内置 Wait / DropOldest / DropNewest / DropWrite + itemDropped 回调</td>
                <td class="px-4 py-2 border border-slate-200">❌ 无内置；select/default 手写丢弃</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">取消</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CancellationToken</code>（所有异步 API 可选参数）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">context.Context</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.Done()</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          同样的「有界缓冲生产者-消费者」在 Go 里短小精悍：
        </p>

        <div class="mb-4">
          <Code language="go" :code="goChannelCode" title="main.go" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">select</code> 多路复用是 C# 最明显的短板。Go 里可以同时监听多个通道、超时和取消：
        </p>

        <div class="mb-4">
          <Code language="go" :code="goSelectCode" title="select 多路复用（片段）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 没有对应的语法，只能把多个读端包装成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.WhenAny</code> 等第一个就绪的：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="csharpWhenAnyCode" title="C# 模拟多路等待（片段）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>为什么 C# 没有 select</strong>：C# 的异步原语建立在 Task/ValueTask 和 Continuation 上，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaitToReadAsync</code> 返回的 ValueTask 只能被 await 一次；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WhenAny</code> 之后取消未完成的 ValueTask 需要配合 CancellationTokenSource，写起来比 Go 繁琐。需要多路合并时，常见做法是给每个上游起一个转发任务，统一写入一个「汇总 Channel」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>错误传播更强</strong>：Go 的错误只能走独立 channel/errgroup；C# 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete(error)</code> 直接沿通道传到消费端，管道的收尾更自然。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不要用 Go 的思维写 C# 同步等待</strong>：Go 里阻塞一个 goroutine 代价很小，所以到处 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ch &lt;- v</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">&lt;-ch</code>；C# 里必须用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await WriteAsync/ReadAsync</code>，如果调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.Result</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.Wait()</code> 就会阻塞线程池线程，并发一高就线程池饥饿。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 没有 Go channel 这种语言级原语，但有名字很像的东西：浏览器/Node 都有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">MessageChannel</code>（两个 port 互发 postMessage），
          它<strong>没有容量、没有完成信号、没有背压、不能传异常</strong>，和 C#/Go 的 Channel 只是重名巧合；
          Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">ReadableStream</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">TransformStream</code> 才更接近 Channel + 背压的思路。
          多路复用方面，JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Promise.race</code> 有点类似 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Task.WhenAny</code>，而 Go 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">select</code> 只能靠库或手写回调模拟。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          在 Go 后端里，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">chan</code> 是 Goroutine 之间的「传送带」；在 C# 后端（ASP.NET Core）里，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code> 是请求线程与后台 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">BackgroundService</code> 之间的传送带。
          一个常见 ASP.NET Core 模式：Controller 收到事件后 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">await channel.Writer.WriteAsync(msg)</code> 快速返回，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">BackgroundService</code> 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ExecuteAsync</code> 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 慢慢处理——在 Go 里就是 handler 往 channel 发、后台 goroutine 消费的相同架构。
          </p>
        </aside>
      </section>

      <!-- 8. BlockingCollection 简介 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          BlockingCollection 简介：Channel 的前辈
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Channels</code> 出现之前，.NET 的生产者-消费者标准答案是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Collections.Concurrent.BlockingCollection&lt;T&gt;</code>（.NET 4 起）。
          它包装一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IProducerConsumerCollection&lt;T&gt;</code>（默认 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentQueue&lt;T&gt;</code>，也可以指定栈/包），
          提供阻塞式 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Take</code>、有界容量 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">boundedCapacity</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CompleteAdding()</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetConsumingEnumerable()</code>。
          它<strong>完全是同步阻塞 API</strong>：队列空时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Take()</code> 占住一个线程睡觉，队列满时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add()</code> 同样阻塞线程。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="blockingCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="blockingOutput" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">BlockingCollection&lt;T&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Channel&lt;T&gt;</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">异步等待</td>
                <td class="px-4 py-2 border border-slate-200">❌ 阻塞线程（Take / Add）</td>
                <td class="px-4 py-2 border border-slate-200">✅ await，等待期间释放线程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">完成信号</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CompleteAdding()</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetConsumingEnumerable()</code> 自然结束</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete()</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAllAsync</code> 自然结束</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">容量与背压</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">boundedCapacity</code>，满时 Add 阻塞</td>
                <td class="px-4 py-2 border border-slate-200">有界/无界 + FullMode 四种策略</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">取消支持</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryTake(out item, timeout, ct)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetConsumingEnumerable(ct)</code></td>
                <td class="px-4 py-2 border border-slate-200">所有异步 API 直接接收 CancellationToken</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">错误传播</td>
                <td class="px-4 py-2 border border-slate-200">❌ 无内置</td>
                <td class="px-4 py-2 border border-slate-200">✅ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete(exception)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">底层容器 / 特性</td>
                <td class="px-4 py-2 border border-slate-200">可传入自定义 ConcurrentStack/Bag/Queue；支持 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CopyTo</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryAdd</code></td>
                <td class="px-4 py-2 border border-slate-200">固定 FIFO 队列；有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Reader</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Writer</code> 方向分离</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">推荐场景</td>
                <td class="px-4 py-2 border border-slate-200">维护老代码、纯同步线程模型、极简脚本</td>
                <td class="px-4 py-2 border border-slate-200">现代异步代码（ASP.NET Core、后台服务）首选</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">BlockingCollection&lt;T&gt;</code> 的坑：① <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CompleteAdding()</code> 之后再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Add()</code> 会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>；
          ② 完成后且已取空，再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Take()</code> 同样抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>（不是返回默认值）；③ 它实现了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>，记得 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using</code>。
          最重要的是：在 async 代码里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Take()</code> 会阻塞线程池线程，高并发下会把线程池耗尽，
          即使你把它包在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Task.Run</code> 里也一样占线程。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>新代码统一用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code>；只有当你需要「指定 ConcurrentStack/Bag 作为底层容器」或「纯同步控制台工具」时才考虑 BlockingCollection。
          维护老代码时，至少把 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">CompleteAdding()</code> 放在 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">finally</code> 里，消费端使用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">GetConsumingEnumerable(ct)</code> 或 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TryTake(..., ct)</code> 支持取消，不要用无限阻塞的 Take 在生产服务里裸奔。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">BlockingCollection&lt;T&gt;</code> 相当于 Java 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">BlockingQueue</code>：异步世界（Node/浏览器）里几乎没有等价物，因为 JS 不能让线程「睡在 Take 上」。
          JS 里的 Worker 通信、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">postMessage</code> 队列都是事件驱动的；想做阻塞队列只能用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Atomics.wait</code> 在 SharedArrayBuffer 上模拟，或者改用基于 Promise 的队列（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">async-mutex</code> + 数组），那更接近 Channel 的思路。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">BlockingCollection</code> 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">Add/Take/CompleteAdding</code> ≈ Go 的缓冲 channel 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">ch &lt;- v / &lt;-ch / close(ch)</code>（语义相近，都是阻塞原语）。
          但 Go 的 goroutine 调度器让阻塞很廉价，C# 的线程很贵，所以 C# 才需要 Channel 的异步 API 来「释放线程」。这也是你从 Go 转写 C# 并发代码时最需要注意的心态差异。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">Channel 的 API 不多，坑却非常集中。逐个对照，看看你的代码有没有中招：</p>

        <div class="mb-4">
          <Code language="csharp" :code="badChannelCode" title="反例速查（不要照抄）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>忘记 Complete</strong>：消费者 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await foreach</code> 永不退出；测试卡死、后台服务停不下来。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">try/finally</code> 或协调者在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.WhenAll(producers)</code> 之后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>多生产者提前 Complete</strong>：只有「唯一关闭负责人」可以关闭；每个生产者各自 Complete 会让其他生产者抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelClosedException</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>忽略 TryWrite 返回值</strong>：满或已关闭时返回 false，元素没有入队；要等待用 WriteAsync，要快速失败就检查 bool 并做降级/返回 429。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>无界通道 + 慢消费者</strong>：内存持续增长直到 OOM，且延迟越拖越大。默认有界 + Wait；监控队列长度和消费延迟。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>用容量 0 模拟 Go 无缓冲通道</strong>：直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ArgumentOutOfRangeException</code>；C# 最小容量是 1，且语义不是 rendezvous。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>消费者不处理单条异常</strong>：一个坏元素让 worker 任务 faulted，循环退出；有界通道写满后生产者全部卡住。循环体内 try/catch + 重试/死信通道。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Drop 模式悄悄丢数据</strong>：只用于可替换的最新值类数据，并用 itemDropped 回调 + 指标把丢弃数暴露出来；订单/支付类绝对不能用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>SingleReader/SingleWriter 谎报</strong>：多消费者却设 SingleReader = true 属于违反契约；不确定就保持 false。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>把 Channel 当广播</strong>：多个消费者从同一个通道读是「抢单」分工，每条只给一个人；需要所有订阅者都收到消息，要为每个订阅者建独立通道或换事件总线。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>在异步代码里同步阻塞</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync(...).Wait()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAsync().Result</code> 会占住线程并可能死锁；一路 await 到底。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不注意取消</strong>：停机时生产者/消费者还在等待；把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CancellationToken</code> 贯穿 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync / ReadAllAsync</code>，并在取消时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete(new OperationCanceledException(ct))</code> 或让消费者按取消退出。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="gracefulCode" title="带取消的消费循环（片段）" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「有界通道 + 多 worker + 统一关闭 + 取消 + 死信 + 指标」当作标准管道模板；
          通道只用于进程内快慢解耦，需要跨进程/持久化请上 RabbitMQ / Kafka / Redis Streams；
          共享状态用锁/Interlocked（上一节），并发限流用 SemaphoreSlim，停止信号用 CancellationToken，各司其职。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选型速查：<br/>
          ① 单进程内「请求来了丢后台异步处理」→ 有界 Channel + <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">BackgroundService</code> 消费；<br/>
          ② 只关心最新值（行情/指标/UI 帧）→ 有界 + <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">DropOldest</code> + 丢弃指标；<br/>
          ③ 允许限流拒绝 → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">TryWrite</code> 失败返回 429/503；<br/>
          ④ 纯同步旧代码 → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">BlockingCollection</code>；<br/>
          ⑤ 跨进程/持久化/重试 → 外部消息队列；<br/>
          ⑥ 只是限制并发数 → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">SemaphoreSlim</code>，不用 Channel。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Channel 是什么</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Threading.Channels</code> 提供的线程安全、异步优先的 FIFO 通道；把读写拆成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelReader&lt;T&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ChannelWriter&lt;T&gt;</code>，用 await 等待而不是阻塞线程。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>创建</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateUnbounded&lt;T&gt;()</code> 不限制容量（有 OOM 风险）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateBounded&lt;T&gt;(options)</code> 容量必须大于 0，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FullMode</code> 决定满了怎么办；默认有界 + Wait 最安全；SingleReader/SingleWriter 必须属实。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>读写 API</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WriteAsync/ReadAsync</code> 会等待，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryWrite/TryRead</code> 立即返回 bool（TryWrite 满时 false，不会等），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WaitToReadAsync + TryRead</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAllAsync</code> 优雅消费到结束。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>完成语义</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete</code> 只关闭写入端，已缓冲的元素继续可读；要等生产者全部结束再由唯一负责人 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryComplete()</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete(exception)</code> 先排空再向消费者报错。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>背压</strong>：有界 + Wait 让快生产者在满时等待，内存有界；DropOldest/DropNewest/DropWrite 适合可丢弃的最新值数据，必须用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateBounded(options, itemDropped)</code> 统计丢弃；绝对不要用于必须送达的业务数据。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>实战</strong>：多生产者 → 有界通道 → 多 worker；消费者内逐条 try/catch + 重试/死信；协调者统一关闭；全链路 CancellationToken；指标监控队列长度、成功/失败/丢弃数；记住 Channel 仅限进程内、不持久化。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>与 Go 对比</strong>：有界 ≈ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">make(chan T, n)</code>；无缓冲 rendezvous 无直接对应；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Complete</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">close</code>（但 C# 可带异常、重复关闭有 TryComplete 安全版）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReadAllAsync</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">range</code>；C# 没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">select</code>，多路复用靠 Task.WhenAny 或汇总通道。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>BlockingCollection</strong>：Channel 的同步前辈，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Add/Take/CompleteAdding/GetConsumingEnumerable</code>，会阻塞线程，不支持 async/异常传播；老代码维护用，新代码选 Channel。</span>
          </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          上一节的锁像是「大家轮流使用同一本账本」；这一节的 Channel 像是「把活儿写成纸条放进一个固定大小的收件箱」——投递纸条的人不用等收件人当场处理（异步），
          但收件箱满了就得等（背压），收件人下岗前要把箱里的纸条全部处理完（排空），投递方全部收工后清空并贴上「今日截止」（Complete）。
          这种「传递消息而不是抢夺账本」的方式，正是 Go 和 C# 都在推荐的并发设计方向。
          </p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          这一节我们一直在用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 消费 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">channel.Reader.ReadAllAsync()</code> 返回的异步序列。
          下一节我们就专门来拆解这个语法背后的类型：<strong>异步流 IAsyncEnumerable</strong>——自己如何编写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 的异步迭代器，
          如何用它优雅地实现分页拉取、流式读取和推送数据，以及它和 Channel 如何互相配合。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-6-5-lock-sync'" text="← 上一节：锁、Monitor 与 Interlocked" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-6-7-async-streams'" text="下一节：异步流 IAsyncEnumerable →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 Channel" },
  { id: "sec-2", name: "创建通道" },
  { id: "sec-3", name: "读写 API" },
  { id: "sec-4", name: "Complete 与完成语义" },
  { id: "sec-5", name: "有界通道与背压" },
  { id: "sec-6", name: "生产者-消费者实战" },
  { id: "sec-7", name: "与 Go channel 对比" },
  { id: "sec-8", name: "BlockingCollection" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 1. 最小示例
const basicChannelCode = `using System.Threading.Channels;

var channel = Channel.CreateUnbounded<int>();

var producer = Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++)
    {
        await channel.Writer.WriteAsync(i);
        Console.WriteLine($"生产: {i}");
    }
    channel.Writer.TryComplete();
});

var consumer = Task.Run(async () =>
{
    await foreach (int item in channel.Reader.ReadAllAsync())
    {
        Console.WriteLine($"消费: {item}");
    }
});

await Task.WhenAll(producer, consumer);
Console.WriteLine("全部完成");`

const basicChannelOutput = `$ dotnet run
生产: 1
消费: 1
生产: 2
生产: 3
生产: 4
生产: 5
消费: 2
消费: 3
消费: 4
消费: 5
全部完成

# 生产/消费日志的先后顺序每次可能不同；消费顺序一定是 1 → 5`

// 2. 创建通道
const createChannelCode = `using System.Threading.Channels;

// 1. 无界：不限制条数，写入永不因容量等待（注意内存风险）
Channel<int> unbounded = Channel.CreateUnbounded<int>();

// 2. 无界 + 性能选项
var unboundedOptions = new UnboundedChannelOptions
{
    SingleReader = true,   // 承诺只有一个消费者
    SingleWriter = false,
};
Channel<string> unbounded2 = Channel.CreateUnbounded<string>(unboundedOptions);

// 3. 有界：容量 N，默认 FullMode.Wait（满时写入方等待）
Channel<string> bounded = Channel.CreateBounded<string>(100);

// 4. 有界 + 完整选项
var options = new BoundedChannelOptions(100)
{
    FullMode = BoundedChannelFullMode.Wait,
    SingleReader = false,
    SingleWriter = false,
    AllowSynchronousContinuations = false, // 保持默认，别让生产者线程跑消费者代码
};
Channel<string> bounded2 = Channel.CreateBounded<string>(options);`

const workQueueCode = `sealed class WorkQueue
{
    // 上限 50：上游再快也只能领先下游 50 条
    private readonly Channel<string> _channel =
        Channel.CreateBounded<string>(new BoundedChannelOptions(50)
        {
            FullMode = BoundedChannelFullMode.Wait,
        });

    // 只暴露单向能力：生产者只能写，消费者只能读
    public ChannelWriter<string> Writer => _channel.Writer;
    public ChannelReader<string> Reader => _channel.Reader;
}`

// 3. 有界读写示例
const boundedReadCode = `using System.Threading.Channels;

var channel = Channel.CreateBounded<string>(new BoundedChannelOptions(2)
{
    SingleReader = true,
    SingleWriter = true,
    FullMode = BoundedChannelFullMode.Wait,
});

var producer = Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++)
    {
        string message = $"消息-{i}";
        await channel.Writer.WriteAsync(message); // 缓冲区满时会等待
        Console.WriteLine($"[生产] {message}");
    }
    channel.Writer.TryComplete();
});

var consumer = Task.Run(async () =>
{
    while (await channel.Reader.WaitToReadAsync()) // 有数据可读或通道已关闭
    {
        while (channel.Reader.TryRead(out string? message)) // 把当前可读的都取走
        {
            Console.WriteLine($"[消费] {message}");
            await Task.Delay(150);               // 模拟慢消费者
        }
    }
});

await Task.WhenAll(producer, consumer);
Console.WriteLine($"通道是否已完成: {channel.Reader.Completion.IsCompleted}");`

const boundedReadOutput = `$ dotnet run
[生产] 消息-1
[生产] 消息-2
[生产] 消息-3
[消费] 消息-1
[消费] 消息-2
[生产] 消息-4
[消费] 消息-3
[生产] 消息-5
[消费] 消息-4
[消费] 消息-5
通道是否已完成: True

# 一种典型输出，生产/消费交错的具体位置每次可能略有不同`

// 4. 多生产者 + 完成语义
const completionCode = `using System.Threading.Channels;

var channel = Channel.CreateUnbounded<string>();
var producerCount = 3;

async Task ProducerAsync(int id)
{
    for (int i = 1; i <= 3; i++)
    {
        await channel.Writer.WriteAsync($"P{id}-消息{i}");
        await Task.Delay(30 * id); // 模拟不同耗时
    }
}

var producers = Enumerable.Range(1, producerCount)
    .Select(id => ProducerAsync(id))
    .ToArray();

// 唯一的关闭负责人：等所有生产者都写完，再关闭写入端
var closer = Task.Run(async () =>
{
    await Task.WhenAll(producers);
    channel.Writer.TryComplete();
});

var consumer = Task.Run(async () =>
{
    int total = 0;
    await foreach (string item in channel.Reader.ReadAllAsync())
    {
        total++;
        Console.WriteLine($"[消费] {item}");
    }
    Console.WriteLine($"[消费] 通道已关闭并排空，共处理 {total} 条");
});

await Task.WhenAll(closer, consumer);
Console.WriteLine("主程序退出");`

const completionOutput = `$ dotnet run
[消费] P1-消息1
[消费] P2-消息1
[消费] P3-消息1
[消费] P1-消息2
[消费] P1-消息3
[消费] P2-消息2
[消费] P3-消息2
[消费] P2-消息3
[消费] P3-消息3
[消费] 通道已关闭并排空，共处理 9 条
主程序退出

# 消费交错顺序每次可能不同，但总数一定是 9`

// 4. 带异常关闭
const faultedCode = `using System.Threading.Channels;

var channel = Channel.CreateUnbounded<int>();
channel.Writer.TryWrite(1);
channel.Writer.TryWrite(2);
channel.Writer.TryComplete(new InvalidOperationException("上游服务崩溃"));

try
{
    while (true)
    {
        int item = await channel.Reader.ReadAsync(); // 先读完缓冲元素
        Console.WriteLine($"读到: {item}");
    }
}
catch (ChannelClosedException ex)
{
    Console.WriteLine($"通道异常关闭: {ex.InnerException?.Message}");
}`

const faultedOutput = `$ dotnet run
读到: 1
读到: 2
通道异常关闭: 上游服务崩溃`

// 5. FullMode 四策略实测
const fullModeCode = `using System.Threading.Channels;

foreach (var mode in new[]
{
    BoundedChannelFullMode.Wait,
    BoundedChannelFullMode.DropOldest,
    BoundedChannelFullMode.DropNewest,
    BoundedChannelFullMode.DropWrite,
})
{
    int dropped = 0;
    var channel = Channel.CreateBounded<int>(
        new BoundedChannelOptions(3) { FullMode = mode },
        _ => Interlocked.Increment(ref dropped)); // 丢弃回调

    var tryResults = new List<string>();
    for (int i = 1; i <= 6; i++)
        tryResults.Add($"{i}:{channel.Writer.TryWrite(i)}");

    channel.Writer.TryComplete();

    var kept = new List<int>();
    await foreach (int item in channel.Reader.ReadAllAsync())
        kept.Add(item);

    Console.WriteLine($"{mode,-10} TryWrite=[{string.Join(" ", tryResults)}] kept=[{string.Join(",", kept)}] dropped={dropped}");
}`

const fullModeOutput = `$ dotnet run
Wait       TryWrite=[1:True 2:True 3:True 4:False 5:False 6:False] kept=[1,2,3] dropped=0
DropOldest TryWrite=[1:True 2:True 3:True 4:True 5:True 6:True] kept=[4,5,6] dropped=3
DropNewest TryWrite=[1:True 2:True 3:True 4:True 5:True 6:True] kept=[1,2,6] dropped=3
DropWrite  TryWrite=[1:True 2:True 3:True 4:True 5:True 6:True] kept=[1,2,3] dropped=3`

const dropOldestSnippet = `// 只保留最新 3 条价格快照：慢消费者不会拖慢行情接收
int droppedCount = 0;

var priceChannel = Channel.CreateBounded<decimal>(
    new BoundedChannelOptions(3)
    {
        FullMode = BoundedChannelFullMode.DropOldest,
        SingleReader = true,
        SingleWriter = true,
    },
    _ => Interlocked.Increment(ref droppedCount)); // 统计被挤掉的数据

// 生产者：写完就走，永远不阻塞
priceChannel.Writer.TryWrite(101.5m);

// 消费者：总是拿到最近的价格
if (priceChannel.Reader.TryRead(out decimal latest))
    Console.WriteLine($"最新价格: {latest}");`

// 6. 生产者-消费者实战
const pipelineCode = `using System.Collections.Concurrent;
using System.Threading.Channels;

var channel = Channel.CreateBounded<WorkItem>(new BoundedChannelOptions(16)
{
    SingleReader = false,
    SingleWriter = false,
    FullMode = BoundedChannelFullMode.Wait, // 满了让生产者等 → 背压
});

int processed = 0;
int failed = 0;
var results = new ConcurrentDictionary<int, string>();

// 3 个消费者（worker）：多个消费者会从通道「抢」任务，每单只处理一次
var workers = Enumerable.Range(1, 3).Select(_ => Task.Run(async () =>
{
    await foreach (WorkItem item in channel.Reader.ReadAllAsync())
    {
        if (item.Id % 5 == 0) // 模拟处理失败的业务分支
        {
            Interlocked.Increment(ref failed);
            results[item.Id] = "失败";
            continue;
        }
        await Task.Delay(10); // 模拟处理耗时
        results[item.Id] = "成功";
        Interlocked.Increment(ref processed);
    }
})).ToArray();

// 4 个生产者：模拟 20 个订单到达
var producers = Enumerable.Range(1, 4).Select(p => Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++)
    {
        int id = (p - 1) * 5 + i;
        await channel.Writer.WriteAsync(new WorkItem(id, $"订单-{id}"));
    }
})).ToArray();

await Task.WhenAll(producers);      // 1. 等所有生产者写完
channel.Writer.TryComplete();       // 2. 由唯一负责人关闭写入端
await Task.WhenAll(workers);        // 3. 等消费者把剩余任务排空

Console.WriteLine($"处理成功: {processed}, 失败: {failed}, 总计: {results.Count}");

sealed record WorkItem(int Id, string Name);`

const pipelineOutput = `$ dotnet run
处理成功: 16, 失败: 4, 总计: 20`

const deadLetterCode = `var deadLetter = Channel.CreateBounded<WorkItem>(
    new BoundedChannelOptions(100) { FullMode = BoundedChannelFullMode.Wait });

await foreach (WorkItem item in channel.Reader.ReadAllAsync(ct))
{
    try
    {
        await ProcessAsync(item, ct);
    }
    catch (Exception ex) when (ex is not OperationCanceledException)
    {
        // 单条失败不能拖垮整个 worker：记录日志并转入死信通道
        logger.LogError(ex, "处理失败: {Id}", item.Id);
        await deadLetter.Writer.WriteAsync(item, ct);
    }
}`

// 7. Go 对比
const goChannelCode = `package main

import (
	"fmt"
	"sync"
)

func main() {
	jobs := make(chan int, 3) // 有界缓冲通道，容量 3
	var wg sync.WaitGroup

	// 消费者（worker）
	wg.Add(1)
	go func() {
		defer wg.Done()
		for job := range jobs { // 等价于 await foreach + Complete
			fmt.Println("消费:", job)
		}
	}()

	// 生产者
	for i := 1; i <= 5; i++ {
		jobs <- i // 缓冲满时阻塞 → 背压
	}
	close(jobs) // 等价于 Writer.Complete()

	wg.Wait()
}`

const goSelectCode = `select {
case v := <-ch1:
	fmt.Println("来自 ch1:", v)
case v := <-ch2:
	fmt.Println("来自 ch2:", v)
case <-ctx.Done():
	return ctx.Err()
default:
	// 所有通道都没数据：不阻塞，走这里
}`

const csharpWhenAnyCode = `// C# 没有 select：用 Task.WhenAny 模拟「等任意一个通道可读」
using var cts = new CancellationTokenSource();

Task<bool> wait1 = ch1.Reader.WaitToReadAsync(cts.Token).AsTask();
Task<bool> wait2 = ch2.Reader.WaitToReadAsync(cts.Token).AsTask();

var first = await Task.WhenAny(wait1, wait2, Task.Delay(500, cts.Token));

cts.Cancel(); // 取消还没完成的等待（否则 WaitToReadAsync 仍在挂起）

if (first == wait1 && wait1.IsCompletedSuccessfully && wait1.Result)
{
    if (ch1.Reader.TryRead(out var item))
        Console.WriteLine($"ch1 有数据: {item}");
}
else if (first == wait2 && wait2.IsCompletedSuccessfully && wait2.Result)
{
    if (ch2.Reader.TryRead(out var item))
        Console.WriteLine($"ch2 有数据: {item}");
}
else
{
    Console.WriteLine("超时或已关闭");
}`

// 8. BlockingCollection
const blockingCode = `using System.Collections.Concurrent;

using var collection = new BlockingCollection<int>(boundedCapacity: 3);

var producer = Task.Run(() =>
{
    for (int i = 1; i <= 5; i++)
    {
        collection.Add(i);              // 满了会阻塞当前线程
        Console.WriteLine($"[生产] {i}");
    }
    collection.CompleteAdding();        // 不再允许添加
});

var consumer = Task.Run(() =>
{
    foreach (int item in collection.GetConsumingEnumerable())
    {
        Console.WriteLine($"[消费] {item}");
        Thread.Sleep(100);              // 慢消费者，阻塞线程
    }
});

await Task.WhenAll(producer, consumer);
Console.WriteLine("全部完成");`

const blockingOutput = `$ dotnet run
[生产] 1
[生产] 2
[生产] 3
[生产] 4
[消费] 1
[消费] 2
[生产] 5
[消费] 3
[消费] 4
[消费] 5
全部完成

# 典型输出，生产/消费交错顺序每次可能不同`

// 9. 常见错误
const badChannelCode = `// ❌ 1. 生产者结束后忘记 Complete：消费者永远卡在 ReadAllAsync
var ch1 = Channel.CreateUnbounded<int>();
await ch1.Writer.WriteAsync(1);
// 少了 ch1.Writer.TryComplete();
await foreach (var item in ch1.Reader.ReadAllAsync()) { /* 永远不结束 */ }

// ❌ 2. 多生产者时，其中一个写完就 Complete
_ = Task.Run(async () =>
{
    for (int i = 0; i < 10; i++) await ch2.Writer.WriteAsync(i);
    ch2.Writer.Complete(); // 其他生产者再写 → ChannelClosedException
});

// ❌ 3. 忽略 TryWrite 返回值：满了就悄悄丢数据
ch3.Writer.TryWrite(item); // Wait 模式下满时返回 false，item 未入队

// ❌ 4. 用无界通道应付慢消费者：内存持续上涨
var unbounded = Channel.CreateUnbounded<byte[]>();

// ❌ 5. 用容量 0 模拟 Go 的无缓冲通道：直接抛异常
Channel.CreateBounded<int>(0); // ArgumentOutOfRangeException

// ❌ 6. 消费者不处理单条异常：一个坏元素干掉整个 worker
await foreach (var item in ch4.Reader.ReadAllAsync())
    await ProcessAsync(item); // 抛异常 → worker 退出，通道没人消费

// ❌ 7. 把 Channel 当广播：多个消费者会「抢」数据，不是每人一份
// 需要广播请为每个订阅者建独立通道，或改用事件总线`

const gracefulCode = `using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));

try
{
    await foreach (WorkItem item in channel.Reader.ReadAllAsync(cts.Token))
    {
        await ProcessAsync(item, cts.Token);
    }
}
catch (OperationCanceledException)
{
    // 停机/超时：记录已处理进度，必要时把未处理项写回持久化存储
    Console.WriteLine("收到取消信号，消费循环退出");
}
catch (Exception ex)
{
    // 通道带异常完成，或处理逻辑出了故障
    Console.WriteLine($"消费失败: {ex.Message}");
}`
</script>

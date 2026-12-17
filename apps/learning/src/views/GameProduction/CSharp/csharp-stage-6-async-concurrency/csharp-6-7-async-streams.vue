<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🌊 异步流 IAsyncEnumerable</h1>
          <p class="text-sm text-slate-500 mt-1">await foreach · yield return · CancellationToken · 分页流式处理 · 与 Channel / 异步 LINQ 配合</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段6 · 第7节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要异步流 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要异步流
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code> 搭了生产者-消费者流水线。还有一种更常见、更轻量的需求：<strong>「数据源源源不断地产出元素，调用方想来一个处理一个」</strong>——后端分页接口一页一页拉数据、读取超大日志文件、消费 SSE 推送、实时行情。用同步 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 做不到：迭代器方法里不能写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>，IO 会把线程堵死；返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;List&lt;T&gt;&gt;</code> 又必须等全部数据收集完才返回，首元素延迟高、内存占用大。C# 8 引入的 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>（异步流）</strong>正好卡在两者之间：一个<strong>可以 await 的迭代器</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">IEnumerable&lt;T&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">IAsyncEnumerable&lt;T&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Task&lt;List&lt;T&gt;&gt;</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">推进方式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveNext()</code> 返回 bool</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveNextAsync()</code> 返回 ValueTask&lt;bool&gt;</td>
                <td class="px-4 py-2 border border-slate-200">一次 await 拿全部</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">消费语法</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">foreach</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">await foreach</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">await + foreach</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">等待 IO</td>
                <td class="px-4 py-2 border border-slate-200">阻塞当前线程</td>
                <td class="px-4 py-2 border border-slate-200">await 释放线程，非阻塞</td>
                <td class="px-4 py-2 border border-slate-200">非阻塞，但要等全量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">内存占用</td>
                <td class="px-4 py-2 border border-slate-200">流式，O(1)</td>
                <td class="px-4 py-2 border border-slate-200">流式，O(1)</td>
                <td class="px-4 py-2 border border-slate-200">全量 O(n)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">提前停止</td>
                <td class="px-4 py-2 border border-slate-200">break 即停止后续计算</td>
                <td class="px-4 py-2 border border-slate-200">break 即 DisposeAsync，后续不再拉取</td>
                <td class="px-4 py-2 border border-slate-200">数据早就全拉完了</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">取消</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">原生支持 CancellationToken</td>
                <td class="px-4 py-2 border border-slate-200">方法内部自行支持</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">内存集合、LINQ to Objects</td>
                <td class="px-4 py-2 border border-slate-200">分页 API、日志流、SSE、数据库游标</td>
                <td class="px-4 py-2 border border-slate-200">数据量小、必须一次性拿到</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">IEnumerable</code> 像自助餐：菜全摆好了，你拿个盘子一个个夹，但后厨不能临时给你现做。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Task&lt;List&lt;T&gt;&gt;</code> 像团购外卖：后厨把 100 份全做完才一起送，第一口要等很久，还得全收下。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">IAsyncEnumerable&lt;T&gt;</code> 像回转寿司传送带：厨房做好一盘就传过来，你吃一盘等下一盘；不想吃了起身就走，厨房也不用把剩下的全做出来。中间的「等下一盘」就是 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">await</code>，期间你还腾出手干别的。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">async IAsyncEnumerable&lt;T&gt;</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">yield return</code> 几乎就是 JavaScript 的<strong>异步生成器</strong>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">async function* gen() { yield await fetchPage(); }</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">await foreach</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">for await (const x of gen())</code>。Node 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ReadableStream</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">response.body.getReader()</code> 也是同一思想：分块拉取、按需处理、提前 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">break</code> 就停止。区别是 C# 把取消令牌 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">CancellationToken</code> 做进了标准接口，JS 一般用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortSignal</code> 配合手动传递。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 标准库没有「异步迭代器」语法，对应生态是 <strong><code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">chan T</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">for v := range ch</code></strong>：生产者 goroutine 往 channel 里发，消费者边收边处理；取消用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.WithCancel</code> 配合 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">select { case &lt;-ctx.Done(): ... }</code>。关键差异是<strong>推 vs 拉</strong>：Go 是生产者主动推、消费者被动收，需要缓冲 channel 或额外同步控制节奏；C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IAsyncEnumerable</code> 是消费者主动拉（调用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">MoveNextAsync</code> 才产下一个），<strong>天然背压</strong>——消费者处理慢，生产者就停在 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield return</code> 处不往下走。想做「推」模式，C# 里就用上一节的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Channel&lt;T&gt;</code>；两者还能组合（第 5 节）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选型口诀——数据在<strong>内存里且同步可得</strong> → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>；数据要<strong>等 IO、量大或可以边来边处理</strong> → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>；数据<strong>很少且下游必须拿到完整集合</strong> → <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Task&lt;List&lt;T&gt;&gt;</code>。ASP.NET Core 的模型绑定对 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code> 有原生支持，返回它就会自动逐块写出 JSON，不需要自己攒成 List。</p>
        </aside>
      </section>

      <!-- 2. 核心类型与 await foreach -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          核心类型与 await foreach / yield return
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异步流的两个核心接口只有寥寥几个成员，和同步版一一对应：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>：只有一个方法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerator&lt;T&gt; GetAsyncEnumerator(CancellationToken ct = default)</code>。每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 都会调用它拿一个新的枚举器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerator&lt;T&gt;</code>：继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncDisposable</code>，有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T Current</code> 属性、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValueTask&lt;bool&gt; MoveNextAsync()</code> 方法、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValueTask DisposeAsync()</code> 方法。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>编译器把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code> 的方法改写成状态机类，实现上面两个接口——和普通 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield</code> 迭代器完全同源，只是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext</code> 变成了可等待版本。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="basicCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="basicOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetNumbersAsync(4)</code> 时<strong>方法体一行都没执行</strong>，只是创建并返回一个状态机对象（惰性）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetAsyncEnumerator()</code> 拿到枚举器，然后第一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNextAsync()</code>，方法体开始跑，遇到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await Task.Delay(200)</code> 时把控制权交还给调用方（线程被释放，不会阻塞）。</li>
          <li>200ms 后定时器完成，状态机从上次暂停处恢复，执行到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return 10</code>：挂起并让这次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNextAsync()</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">true</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Current</code> 为 10。</li>
          <li>循环体处理完 10，再次调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNextAsync()</code>，状态机从 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code> 下一行继续，进入下一轮 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code>……</li>
          <li>循环结束（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">false</code>），或消费者 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">break</code> / 抛异常时，编译器生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 会调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await enumerator.DisposeAsync()</code>，源方法里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 块随之执行（非常适合释放 HTTP 响应、文件句柄、数据库游标）。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不能拿普通 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach</code> 遍历 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>，会直接编译失败（编译器提示该类型没有合适的公共 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator</code> 定义，CS1579）。必须写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code>，且所在方法本身要标 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async</code>（顶级语句天然支持 await）。反过来，把同步集合当异步流遍历也没必要——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 用普通 foreach 更快，没有状态机开销。</p>
        </aside>
      </section>

      <!-- 3. 取消传递与 ConfigureAwait -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          取消传递与 [EnumeratorCancellation]
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异步流最容易踩的坑就是<strong>取消令牌传不进去</strong>。编译器生成的枚举器并不知道你的方法签名里有个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 参数，所以需要一个标记 attribute 来告诉它：「把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetAsyncEnumerator(ct)</code> 收到的令牌绑定到这个参数上」。这个 attribute 就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[EnumeratorCancellation]</code>（位于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Runtime.CompilerServices</code>）。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>方法签名的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 参数必须标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[EnumeratorCancellation]</code>，且是<strong>唯一的令牌参数</strong>（建议放在最后一个参数）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>调用方两种传法：直接当参数传 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadLogsAsync("a.log", ct)</code>，或流式写法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadLogsAsync("a.log").WithCancellation(ct)</code>。后者让「方法签名」与「消费节奏」解耦，组合上游 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable</code> 时更顺手。两者同时传时编译器会自动创建<strong>链接令牌（linked token）</strong>，任意一个取消都生效。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>方法体里每个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 都要把令牌继续往下传（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task.Delay(300, ct)</code>），并在合适位置 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ct.ThrowIfCancellationRequested()</code>，这样取消才能<strong>立即</strong>中断而不是等当前元素做完。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="cancelCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="cancelOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">ConfigureAwait：该不该切回同步上下文</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 默认会捕获当前的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SynchronizationContext</code>，在恢复时切回原线程（WPF/WinForms 为了能安全更新 UI 控件需要这个行为）。<strong>类库代码</strong>不应该假设有 UI 上下文，切回去只会带来无谓的线程切换甚至死锁风险，因此习惯写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.ConfigureAwait(false)</code>。异步流同样支持：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">source.ConfigureAwait(false)</code> 返回一个包装后的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>，表示「这个流里所有 await 都不用切回原上下文」。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="configureAwaitCode" title="ConfigureAwait.cs（片段）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          ASP.NET Core 没有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SynchronizationContext</code>，所以应用层代码写不写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code> 性能差别很小；但如果你写的是给 WPF / MAUI / Unity 复用的库，或者想养成一致的库编写习惯，就加上。<strong>经验法则：库代码全部加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigureAwait(false)</code>，应用顶层代码按需。</strong>
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个与取消相关的编译坑：① 方法里有 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CancellationToken</code> 参数却忘了标 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[EnumeratorCancellation]</code>，编译器只给警告 <strong>CS8425</strong>（默认不报错！），结果 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WithCancellation(ct)</code> 传的令牌被悄悄忽略，线上取消不生效。把警告当错误处理（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">&lt;TreatWarningsAsErrors&gt;</code>）能提前发现。② 不要在方法体里写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (OperationCanceledException) { }</code> 把取消异常吞掉——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 靠它知道循环被取消，吞掉后调用方会误以为「正常结束」。</p>
        </aside>
      </section>

      <!-- 4. 实战：分页拉取流式处理 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战：分页拉取的流式处理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是异步流最经典的生产场景：第三方 API / 数据库只支持分页查询，你希望调用方<strong>像遍历一个普通集合一样</strong>消费全部记录，而不关心页码、游标、下一页还有没有。把「分页循环」封装进异步迭代器，调用方一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 就搞定；而且当调用方提前 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">break</code> 时，后面的页<strong>根本不会被请求</strong>——省网络、省配额、省内存。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="paginationCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="paginationOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">为什么比 Task&lt;List&lt;T&gt;&gt; 好</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>首元素延迟低</strong>：第一页返回（约 150ms）就能开始处理，不用等 5 页全拉完（约 750ms）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内存常数级</strong>：内存里只留当前元素，100 万行数据也不会 OOM；配合边处理边写库 / 写文件 / 推送客户端。如果已经有全量 List，内存占用是 O(n)。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可组合</strong>：调用方可以对同一个流先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">break</code> 做预览、或者套一层 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Take(7)</code>（需 System.Linq.Async）只取前 7 条，后面的分页请求自然省掉。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>惰性但会重放</strong>：每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 都是重新执行一遍方法体（重新请求第 1 页）。如果担心重复请求，可以在源头缓存，或者接入 Channel 做单次消费广播。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          就像前端写分页加载时的封装：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">async function* fetchAllUsers(pageSize) { let page = 1; while (true) { const batch = await fetchPage(page++, pageSize); if (!batch.length) break; yield* batch; } }</code>，然后 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">for await (const u of fetchAllUsers(20))</code>。C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">yield return user</code> 对应 JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">yield user</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">yield break</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">return</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里做同样的事通常是「一个 goroutine 循环调分页接口，往 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">chan User</code> 里发，发完 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">close(ch)</code>」，消费者 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">for u := range ch</code>。如果消费者提前退出，需要 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">cancel()</code> + 生产者检查 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx.Done()</code> 才能让生产者停下，否则 goroutine 泄漏、继续白白请求分页。C# 的拉模式则自动实现：消费者 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">break</code> 后没人再调 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">MoveNextAsync</code>，分页循环就停住了——<strong>没有生产者 goroutine，也就没有泄漏</strong>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>异步方法是<strong>惰性求值</strong>的，「调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">StreamAllUsersAsync()</code>」本身不发起任何请求，必须开始 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 才执行。反过来，如果你在循环外写了参数校验（如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">if (pageSize &lt;= 0) throw ...</code>），它也不会在调用时立即抛出，而是拖到第一次 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MoveNextAsync</code> 才抛——想立即校验，就把校验拆到非 async 的外层方法里做。</p>
        </aside>
      </section>

      <!-- 5. 与 Channel 配合 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          与 Channel 配合：推模式桥接拉模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异步流是<strong>拉模式</strong>（消费者要一个才产一个），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code> 是<strong>推模式</strong>（生产者随时往缓冲区写）。.NET 为两者搭好了桥：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ChannelReader&lt;T&gt;.ReadAllAsync(ct)</code> 直接返回一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>，直到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Writer.Complete()</code> 才结束。这适合<strong>多生产者汇聚成一个流</strong>、或者<strong>单个数据源需要被缓冲 / 限流</strong>的场景：有界 Channel 自动形成背压，生产者写满就 await 等待。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="channelCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="channelOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程：生产者独立在后台任务里跑，写满容量 2 的缓冲区后会卡在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAsync</code>（等消费者腾位置）；消费者用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 把 Channel 当流消费，处理慢了读取自然慢，整个流水线自动降速。这种「异步流 + Channel」组合在后台 worker、日志采集、事件聚合里非常常见。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>使用 Channel + <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync</code> 时，生产者<strong>必须</strong>在结束时调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Writer.Complete()</code>，否则 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 永远等不到 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">false</code>，程序卡死。生产者如果抛异常，要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">try { ... } catch (Exception ex) { channel.Writer.Complete(ex); }</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryComplete(ex)</code> 把异常传给消费者，否则消费者同样会无限等待。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllAsync()</code> 和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 默认不取消，记得传 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ct</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">.WithCancellation(ct)</code>。</p>
        </aside>
      </section>

      <!-- 6. System.Linq.Async -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          System.Linq.Async：异步 LINQ 扩展
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          BCL 自带的 LINQ 只认 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，对 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code> 没辙。社区官方维护的 NuGet 包 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Linq.Async</code></strong>（来自 dotnet/reactive 仓库）补齐了整套异步操作符：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhereAwait</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SelectAwait</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Take</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Skip</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToListAsync</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToAsyncEnumerable</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsAsyncEnumerable</code> 等。它<strong>不在 BCL 里</strong>，需要显式装包。
        </p>
        <div class="mb-4">
          <Code language="bash" :code="linqInstall" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="linqAsyncCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="linqAsyncOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意操作符的命名规律：同步版本的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select</code> 接收同步委托；需要每次调用都 await 的用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WhereAwait</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SelectAwait</code>（串行 await 每个元素），能并发执行异步转换的用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SelectAwaitWithCancellation</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Merge</code> 等。所有操作符依然保持<strong>惰性</strong>——不遍历就不执行。
        </p>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">System.Linq.Async</code> 适合「读多、每步可能异步」的管道；如果只是简单过滤/投影（纯内存计算），先用 await foreach 拉进来后直接上普通 LINQ 往往更简单、也更好调试。另外包名容易和 .NET 运行时自带的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">System.Linq</code> 混淆，记得是 NuGet 特指的这个包。</p>
        </aside>
      </section>

      <!-- 7. 常见错误与最佳实践 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与最佳实践
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用 foreach 消费异步流</strong>：编译失败（CS1579，找不到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator</code>），应改为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code>；反过来 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 一个同步集合会报 CS8411。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在带 catch 的 try 里 yield return</strong>：编译错误 CS1626（「不能在包含 catch 子句的 try 块中 yield」）。异步迭代器可以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try { yield return x; } finally { ... }</code>，但不能直接 catch 后继续 yield；需要异常处理就用 await foreach 的消费方或把单次拉取拆成普通 async 方法，在方法里 try/catch。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘了 [EnumeratorCancellation]</strong>：如第 3 节所述，CS8425 只是警告，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithCancellation</code> 静默失效。另外同一个方法只能有一个带此标记的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 参数，按惯例放在参数列表最后。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>以为只执行一次</strong>：异步流是惰性重放的，写一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var stream = GetOrdersAsync();</code> 然后遍历两次，两次都会各自执行完整查询（常见性能坑是「先 Count 再遍历」触发两次数据库查询）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>手动枚举不释放</strong>：如果不用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 而手写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await enumerator.MoveNextAsync()</code>，必须 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await using</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await enumerator.DisposeAsync()</code>，否则源里的 finally 不执行、连接泄漏。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在流里疯狂 buffering / ToList</strong>：一边写异步流省内存、一边又 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await stream.ToListAsync()</code>，等于把流式的优点全丢了；真需要全量数据就用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;List&lt;T&gt;&gt;</code>，意图更清晰。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="mistakeCode" title="常见错误对照（片段）" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 异步流方法签名统一写成 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">async IAsyncEnumerable&lt;T&gt; FooAsync([EnumeratorCancellation] CancellationToken ct = default)</code>；② 内部所有 await 和 IO 调用都把 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ct</code> 继续传下去；③ 需要释放的资源用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">try/finally</code> 包住（异步迭代器支持 finally + await）；④ 消费端用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">await foreach ... WithCancellation(ct)</code>，提前停止直接 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">break</code>；⑤ 库代码加 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">.ConfigureAwait(false)</code>；⑥ 需要多生产者汇聚或缓冲时才引入 Channel，并务必 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Complete()</code>。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 异步流的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">[EnumeratorCancellation] CancellationToken</code> ≈ Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ctx context.Context</code> 一路透传到下游函数（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">select { case &lt;-ctx.Done(): return ctx.Err() }</code>）；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield return</code> ≈ 往 channel 发一条（但拉模式自动背压）；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ConfigureAwait(false)</code> 在 Go 里根本不存在——goroutine 本来就能被调度到任意 OS 线程，没有「必须切回 UI 线程」的概念，这是 C# 为兼容桌面 UI 框架付出的复杂度。
          </p>
        </aside>
      </section>

      <!-- 8. 小结 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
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
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">异步可枚举流，提供 GetAsyncEnumerator(ct)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IAsyncEnumerator&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200">Current / MoveNextAsync() / DisposeAsync()</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">async IAsyncEnumerable&lt;T&gt;</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">yield return</code></td><td class="px-4 py-2 border border-slate-200">异步迭代器，边 await 边产出元素</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">await foreach</code></td><td class="px-4 py-2 border border-slate-200">消费异步流，自动 DisposeAsync，break 停止</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[EnumeratorCancellation]</code></td><td class="px-4 py-2 border border-slate-200">把 WithCancellation 的令牌绑定到方法参数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">WithCancellation(ct)</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ConfigureAwait(false)</code></td><td class="px-4 py-2 border border-slate-200">消费端注入取消令牌 / 关闭上下文捕获</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ChannelReader.ReadAllAsync(ct)</code></td><td class="px-4 py-2 border border-slate-200">把 Channel 桥接成异步流，Complete 结束</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">System.Linq.Async</code></td><td class="px-4 py-2 border border-slate-200">WhereAwait / SelectAwait / ToListAsync 等异步 LINQ</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话记住</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code> = 可以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 的流式数据源，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> 消费，拉模式自带背压。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两大杀手级场景</strong>：分页 API 封装成流（提前 break 省请求）、大文件 / 大结果集边读边处理（内存 O(1)）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>记忆点</strong>：同步版 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach + MoveNext</code> → 异步版 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach + MoveNextAsync</code>；取消靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[EnumeratorCancellation]</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WithCancellation</code> 双保险。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 下节预告：</strong>异步解决的是「等 IO 时不堵线程」，而下一节要讲的是「把 CPU 核心全用起来」——<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.For</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Parallel.ForEachAsync</code> 与 PLINQ。两者目标不同、不要混用。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-6-6-channels-producer-consumer'" text="← 上一节：Channel 与生产者消费者" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-6-8-parallel-plinq'" text="下一节：Parallel 与 PLINQ →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要异步流" },
  { id: "sec-2", name: "核心类型与 await foreach" },
  { id: "sec-3", name: "取消传递与 ConfigureAwait" },
  { id: "sec-4", name: "实战：分页拉取流式处理" },
  { id: "sec-5", name: "与 Channel 配合" },
  { id: "sec-6", name: "System.Linq.Async" },
  { id: "sec-7", name: "常见错误与最佳实践" },
  { id: "sec-8", name: "小结" },
]

const basicCode = `using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Threading.Tasks;

// 异步迭代器：async + yield return，每产出一个元素前可以 await
static async IAsyncEnumerable<int> GetNumbersAsync(int count)
{
    for (int i = 1; i <= count; i++)
    {
        await Task.Delay(200);   // 模拟耗时 IO（查库 / 调远程接口），不阻塞线程
        yield return i * 10;     // 算好一个就交出去，不等全部算完
    }
}

var sw = Stopwatch.StartNew();
Console.WriteLine("开始消费（每行间隔约 200ms）：");

await foreach (int n in GetNumbersAsync(4))
{
    Console.WriteLine($"{sw.ElapsedMilliseconds,4}ms 收到 {n}");
}

Console.WriteLine($"消费结束，总耗时约 {sw.ElapsedMilliseconds}ms");`

const basicOutput = `$ dotnet run
开始消费（每行间隔约 200ms）：
 201ms 收到 10
 403ms 收到 20
 605ms 收到 30
 807ms 收到 40
消费结束，总耗时约 810ms
（具体毫秒数因机器而异，重点看「每隔约 200ms 就输出一行」）`

const cancelCode = `using System;
using System.Collections.Generic;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

// CancellationToken 要标 [EnumeratorCancellation]，且放最后一个参数
static async IAsyncEnumerable<string> ReadLogsAsync(
    string source,
    [EnumeratorCancellation] CancellationToken ct = default)
{
    for (int i = 1; i <= 10; i++)
    {
        ct.ThrowIfCancellationRequested();   // 每个元素前检查一次
        await Task.Delay(300, ct);           // 等待也传 ct，取消能立刻打断
        yield return $"{source}#{i}";
    }
}

// 1 秒后自动取消（相当于上游请求被客户端断开 / 超时）
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(1));

try
{
    await foreach (string line in ReadLogsAsync("app.log").WithCancellation(cts.Token))
    {
        Console.WriteLine("读到: " + line);
    }
}
catch (OperationCanceledException)
{
    Console.WriteLine("已按预期取消（1 秒超时），不会继续读第 4 行");
}`

const cancelOutput = `$ dotnet run
读到: app.log#1
读到: app.log#2
读到: app.log#3
已按预期取消（1 秒超时），不会继续读第 4 行`

const configureAwaitCode = `// 1) 在异步流消费端关闭上下文捕获（库代码推荐）
await foreach (Record r in ReadRecordsAsync(ct).ConfigureAwait(false))
{
    Process(r);
}

// 2) 异步迭代器内部，对普通 Task 的 await 同样加 ConfigureAwait(false)
static async IAsyncEnumerable<Record> ReadRecordsAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    await OpenConnectionAsync(ct).ConfigureAwait(false);
    while (await TryReadAsync(ct).ConfigureAwait(false) is { } record)
    {
        yield return record;
    }
}`

const paginationCode = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

const int TotalUsers = 24;

// 模拟后端分页接口：返回第 page 页，每页 size 条
async Task<IReadOnlyList<User>> FetchPageAsync(int page, int size)
{
    await Task.Delay(150);   // 模拟网络往返
    int start = (page - 1) * size + 1;
    if (start > TotalUsers)
        return Array.Empty<User>();

    int count = Math.Min(size, TotalUsers - start + 1);
    return Enumerable.Range(start, count)
        .Select(id => new User(id, $"用户{id:D2}"))
        .ToList();
}

// 把「一页一页拉」包装成异步流：调用方看到的是一条连续的数据流
async IAsyncEnumerable<User> StreamAllUsersAsync(int pageSize)
{
    int page = 1;
    while (true)
    {
        var batch = await FetchPageAsync(page, pageSize);
        if (batch.Count == 0)
            yield break;

        foreach (var user in batch)
            yield return user;            // 拉一页，吐一页

        if (batch.Count < pageSize)
            yield break;                  // 最后一页不满，说明已经到底
        page++;
    }
}

int processed = 0;
await foreach (var user in StreamAllUsersAsync(pageSize: 5))
{
    processed++;
    if (user.Id % 10 == 0)
        Console.WriteLine($"里程碑: {user}");
}
Console.WriteLine($"流式处理完成，共 {processed} 个用户");

// 提前 break：只消费前 7 个，第 2 页之后的分页请求根本不会发出
var preview = new List<string>();
await foreach (var user in StreamAllUsersAsync(pageSize: 5))
{
    preview.Add(user.Name);
    if (preview.Count == 7)
        break;
}
Console.WriteLine("预览: " + string.Join(", ", preview));

// 类型声明必须放在顶级语句之后
record User(int Id, string Name);`

const paginationOutput = `$ dotnet run
里程碑: User { Id = 10, Name = 用户10 }
里程碑: User { Id = 20, Name = 用户20 }
流式处理完成，共 24 个用户
预览: 用户01, 用户02, 用户03, 用户04, 用户05, 用户06, 用户07`

const channelCode = `using System;
using System.Threading.Channels;
using System.Threading.Tasks;

var channel = Channel.CreateBounded<string>(capacity: 2);

// 生产者：后台任务，慢速写入（容量 2 → 写满会背压等待）
var producer = Task.Run(async () =>
{
    try
    {
        for (int i = 1; i <= 5; i++)
        {
            await Task.Delay(200);
            await channel.Writer.WriteAsync($"任务{i}");
            Console.WriteLine($"  生产 任务{i}");
        }
        channel.Writer.Complete();   // 关键：告诉消费者不会再有数据了
    }
    catch (Exception ex)
    {
        channel.Writer.TryComplete(ex);   // 异常也要让消费者感知，避免卡死
    }
});

// 消费者：ChannelReader.ReadAllAsync() 直接返回 IAsyncEnumerable<T>
await foreach (string item in channel.Reader.ReadAllAsync())
{
    await Task.Delay(300);           // 模拟慢处理，背压会自动让生产者减速
    Console.WriteLine($"消费 {item}");
}

await producer;
Console.WriteLine("流水线结束");`

const channelOutput = `$ dotnet run
（实际顺序取决于调度，以下为一种典型输出）
  生产 任务1
  生产 任务2
消费 任务1
  生产 任务3
  生产 任务4
消费 任务2
  生产 任务5
消费 任务3
消费 任务4
消费 任务5
流水线结束`

const linqInstall = `$ dotnet add package System.Linq.Async
$ dotnet run`

const linqAsyncCode = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

static async IAsyncEnumerable<int> SourceAsync()
{
    for (int i = 1; i <= 6; i++)
    {
        await Task.Delay(50);
        yield return i;
    }
}

static async ValueTask<bool> IsEvenAsync(int x)
{
    await Task.Delay(10);
    return x % 2 == 0;
}

static async ValueTask<int> SquareAsync(int x)
{
    await Task.Delay(10);
    return x * x;
}

// 需要 NuGet 包 System.Linq.Async
var result = SourceAsync()
    .WhereAwait(IsEvenAsync)    // 异步谓词：只留偶数
    .SelectAwait(SquareAsync)   // 异步映射：求平方
    .Take(3);                   // 惰性：最多取 3 个

await foreach (int x in result)
{
    Console.WriteLine(x);
}`

const linqAsyncOutput = `$ dotnet run
4
16
36`

const mistakeCode = `using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

// ❌ 1. 用普通 foreach 遍历异步流 → 编译错误 CS1579（找不到 GetEnumerator）
// foreach (int x in GetNumbersAsync(4)) { }

// ❌ 2. 带 catch 的 try 里 yield return → 编译错误 CS1626
static async IAsyncEnumerable<int> BadAsync()
{
    try
    {
        await Task.Delay(10);
        yield return 1;          // CS1626：不能在带 catch 的 try 中 yield
    }
    catch (Exception)
    {
        // 想在这里兜底并继续 yield 是不允许的
    }
}

// ✅ 2'. 允许的是 try/finally（用于释放资源）
static async IAsyncEnumerable<string> GoodAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    using var client = new HttpClient();
    try
    {
        await Task.Delay(10, ct);
        yield return "ok";
    }
    finally
    {
        await Task.CompletedTask;   // 清理逻辑这里可以 await
    }
}`

// 说明：mistakeCode 中的 BadAsync 仅用于展示编译错误，实际项目中请勿保留
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧹 using 与 IDisposable</h1>
          <p class="text-sm text-slate-500 mt-1">资源泄漏 · IDisposable · using 语句/声明 · await using · Dispose 模式 · GC 与终结器</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第3节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 资源泄漏 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          资源泄漏：忘记释放的代价
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面的异常章节讲的是「出错时程序怎么不崩」。这一节解决另一个更隐蔽的问题：<strong>用完的资源怎么保证归还</strong>。
          在 C# 里，普通对象的内存由 GC（垃圾回收器）自动管理，你不用 free；但有一类东西 GC 管不了——<strong>操作系统资源</strong>：
          打开的文件句柄、数据库连接、Socket、锁、原生内存、GDI 句柄……它们必须在<strong>确定的时刻</strong>归还。
          如果忘了归还，就会发生<strong>资源泄漏</strong>：程序看起来只是慢一点，跑久了却出现「打开文件过多」「连接池耗尽」「Socket 泄漏」。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用一个模拟连接类来演示三种写法：忘记 Dispose、手动 Dispose、交给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 自动 Dispose。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="leakCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="leakOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          资源就像<strong>酒店房卡</strong>：你 Check in 拿到房卡，退房时不还房卡，系统就不知道房间已经空了——哪怕你人早就走了（对象没人引用了）。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code> 是「主动退房」：立刻把房间还回去。<br/>
          GC 是「保洁员发现你行李都没了，过几天才帮你退房」：不确定什么时候发生，高峰期可能房间全被占满（连接池耗尽）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>「反正 GC 会回收」是<strong>最大的误区</strong>。GC 只回收<strong>托管堆内存</strong>，对文件句柄、数据库连接、Socket 这类非托管资源<strong>没有任何感知</strong>。即使某个类写了终结器（finalizer）兜底，终结器运行时机不确定、在专门线程上跑、还会拖慢 GC。生产代码必须<strong>显式、确定地释放</strong>——这就是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 存在的意义。</p>
        </aside>
      </section>

      <!-- 2. IDisposable -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          IDisposable 与 Dispose()
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System</code> 命名空间里最常用的接口之一，只有一个成员：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="idisposableDef" title="IDisposable.cs（BCL 定义，精简）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>约定</strong>：实现了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code>，就代表「我持有需要主动归还的资源，用完请调 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code>」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>幂等</strong>：重复调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 必须是安全的（第二次什么都不做），自己实现时要用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bool _disposed</code> 标记保护。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>释放后不可用</strong>：Dispose 之后再用对象，应该抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException.ThrowIf(_disposed, this)</code>，.NET 8+）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>典型实现者</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileStream</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StreamReader/StreamWriter</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DbConnection / DbCommand / DbDataReader</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpResponseMessage</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationTokenSource</code>（注意不是 HttpClient 本身每次新建）。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JavaScript 长期没有「确定性析构」。Node 里打开文件描述符 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.open()</code> 要手动 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.close(fd)</code>，通常包在 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try / finally</code> 里；浏览器里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">AbortController</code> 用完要 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">abort()</code> 释放监听。现在 TC39 的 Explicit Resource Management 提案给 JS/TS 引入了 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">using</code> 关键字、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Symbol.dispose</code> 和 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Symbol.asyncDispose</code>——<strong>设计几乎就是照着 C# 的 IDisposable 抄的</strong>。而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">FinalizationRegistry</code> 对应 C# 的终结器，同样「时机不确定、不推荐依赖」。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有 IDisposable 接口，释放资源靠 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer</code>：打开文件后立刻 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer f.Close()</code>，查数据库后 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer rows.Close()</code>，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">context.WithCancel</code> 后 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer cancel()</code>。语义和 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">using</code> 几乎一样：<strong>离开作用域时释放，异常/panic 也照常执行</strong>。差别在作用域：Go 的 defer 在<strong>函数返回</strong>时执行，C# 的 using 在<strong>代码块结束</strong>时执行（更细粒度）；另外 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer f.Close()</code> 会吞掉 Close 的返回值，生产代码常写成 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer func() { err = f.Close() }()</code> 来检查关闭错误。
          </p>
        </aside>
      </section>

      <!-- 3. using 语句与 using 声明 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          using 语句与 using 声明
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 提供了两种语法糖帮你自动调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code>：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">释放时机</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">using 语句</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">using (var x = new X()) { ... }</td>
                <td class="px-4 py-2 border border-slate-200">{ } 结束处</td>
                <td class="px-4 py-2 border border-slate-200">C# 1.0 起就有；需要精确控制范围时</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">using 声明</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">using var x = new X();</td>
                <td class="px-4 py-2 border border-slate-200">所在代码块（方法/if/循环体）结束处</td>
                <td class="px-4 py-2 border border-slate-200">C# 8.0+；减少一层缩进，最常用</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="usingCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="usingOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new OperationScope(...)</code>：拿到一个实现了 IDisposable 的对象。</li>
          <li>进入 using 作用域，执行大括号里的业务代码。</li>
          <li>无论正常走到块尾、执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">break</code>，还是抛出异常，都会先调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code>。</li>
          <li>多个资源嵌套时，释放顺序是 <strong>LIFO（后进先出）</strong>：先释放内层、再释放外层——比如先关闭事务、再关闭连接。</li>
        </ol>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using var</code> 的作用域是<strong>整个所在代码块</strong>，不是「到下一行结束」。如果在方法开头 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using var file = File.Open(...)</code>，随后又做了一大堆耗时计算，文件句柄会被握到方法结束才释放。想更早释放，就给它套一个 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">{ }</code> 显式作用域，或者用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using (...)</code> 语句。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>别把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 的资源<strong>返回</strong>出去——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using var fs = new FileStream(...); return fs;</code> 会在方法返回前就把流关掉，调用方拿到的是一把已销毁的流。要返回资源就<strong>不要用 using</strong>，改为在方法文档里约定由调用方负责 Dispose。</p>
        </aside>
      </section>

      <!-- 4. 编译展开 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          using 的编译展开：底层就是 try / finally
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 不是运行时魔法，而是编译器生成的一段 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try / finally</code>。
          理解展开后的形态，你就能看懂两个细节：为什么 <strong>new 抛异常时不会调用 Dispose</strong>（因为对象还没创建出来，finally 会先判空），以及为什么 <strong>Dispose 里要避免抛异常</strong>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="expandCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="expandOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          展开后的等价代码（简化示意，省略了编译器实际生成的 null 检查与 try 块边界）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="expansionSnippet" title="编译展开示意（伪代码）" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>如果 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code> 自己抛出异常，它会<strong>覆盖掉 try 块里正在传播的原始异常</strong>——最后你在 catch 里看到的是「释放失败」而不是真正的根因。所以 Dispose 实现应当尽量吞掉/记录释放时的异常，至少不要把「关闭失败」包成未处理异常抛给业务代码。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          等价于手写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try { const r = open(); ... } finally { r?.close(); }</code>。JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">finally</code> 本来就保证无论是否抛异常都执行；C# 的 using 只是把「声明 + 判空 + 在 finally 里 Dispose」这个固定模式收编成关键字，避免你每次手写都快忘。ESLint 里禁止不加 finally 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fd.close()</code>，精神与 C# 分析器 CA2000（对象应在丢失前释放）一致。</p>
        </aside>
      </section>

      <!-- 5. IAsyncDisposable -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          IAsyncDisposable 与 await using
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现代异步资源（网络连接、云存储流、消息队列会话）关闭时往往要<strong>等一个异步操作</strong>：flush 缓冲、发送关闭握手、把连接还给连接池。
          用同步 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 可能阻塞线程甚至造成死锁。.NET Core 3.0 引入了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncDisposable</code>：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="asyncDef" title="IAsyncDisposable.cs（BCL 定义）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await using</code>（支持语句和声明两种形式）使用，编译器会生成异步的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try / finally { await DisposeAsync(); }</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="asyncCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="asyncOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配套关键字</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IDisposable</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">void Dispose()</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">using</td>
                <td class="px-4 py-2 border border-slate-200">FileStream、StreamReader、同步锁、CancellationTokenSource</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IAsyncDisposable</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">ValueTask DisposeAsync()</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">await using</td>
                <td class="px-4 py-2 border border-slate-200">DbConnection（异步关闭）、Socket 会话、HttpContent 流、连接池租约</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          异步释放对应 Go 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer tx.Rollback(ctx)</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer conn.Close()</code> 这类「函数退出时清理」的写法——不过 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Close()</code> 本身是同步的（很多驱动在内部忽略 ctx 或立即返回）。C# 把「关闭也可能是异步的」提升为接口契约：一边 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await conn.OpenAsync()</code> 打开，一边 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await using</code> 异步关闭，整条链路不阻塞任何线程。写 ASP.NET Core 后端时，数据库访问基本都是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">await using var conn = ...</code>。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>一个类可以<strong>同时实现两个接口</strong>：同步路径实现 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>，异步路径实现 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IAsyncDisposable</code>（如 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Stream</code> 的 .NET 实现）。调用方按自己上下文选一种即可；<strong>不要</strong>在异步代码里写 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">disposable.DisposeAsync().AsTask().GetAwaiter().GetResult()</code>，在 UI / ASP.NET 同步上下文里极易死锁。</p>
        </aside>
      </section>

      <!-- 6. Dispose 模式 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现 Dispose 模式（Dispose(bool)）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果<strong>只持有托管资源</strong>（比如包装一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileStream</code>、一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpResponseMessage</code>），实现一个简单的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 就够了。
          但如果类<strong>直接持有非托管资源</strong>（原生内存、句柄），或需要支持继承（子类可能持有自己的资源），就要用标准的 <strong>Dispose 模式</strong>：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>公共 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">void Dispose()</code> → 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose(disposing: true)</code>，然后 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GC.SuppressFinalize(this)</code>。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected virtual void Dispose(bool disposing)</code> → 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_disposed</code> 防重入；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">disposing == true</code> 时才释放托管资源，非托管资源两种情况下都要释放。</li>
          <li>终结器 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">~ClassName()</code> → 仅作兜底，调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose(disposing: false)</code>。</li>
          <li>方法入口加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException.ThrowIf(_disposed, this)</code>，释放后拒绝再用。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="patternCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="patternOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>只有真正持有<strong>非托管资源</strong>的类才需要终结器。给普通类加 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">~ClassName()</code> 会把对象提升到终结队列，至少多活一轮 GC，且终结器在专用线程上执行、会拖慢回收。现代 .NET 推荐把非托管资源包进 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SafeHandle</code> 子类，由它处理释放与终结，业务类只管理 SafeHandle 即可。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          ① 类里若持有其他 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code> 字段，<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Dispose(bool disposing)</code> 中在 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">if (disposing)</code> 里逐个调用它们的 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code>。
          ② <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code> 应为幂等，重复调用不报错。
          ③ 优先用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">using var</code> 让编译器替你管，只有写库/框架类时才需要自己实现模式。</p>
        </aside>
      </section>

      <!-- 7. GC 与终结器 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          GC、终结器与托管 / 非托管资源
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的内存世界分成两块：<strong>托管资源</strong>（由 CLR 分配在托管堆上，GC 负责回收）和<strong>非托管资源</strong>（操作系统的东西，GC 不认识）。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using / Dispose</code> 只针对后者以及实现了 IDisposable 的包装对象。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">托管资源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">非托管资源</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">例子</td>
                <td class="px-4 py-2 border border-slate-200">class 实例、string、List&lt;T&gt;、数组</td>
                <td class="px-4 py-2 border border-slate-200">文件句柄、Socket、数据库连接、GDI 句柄、原生内存（Marshal.AllocHGlobal）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">谁来还</td>
                <td class="px-4 py-2 border border-slate-200">GC 自动回收（分代：Gen0 / Gen1 / Gen2）</td>
                <td class="px-4 py-2 border border-slate-200">必须显式释放（Dispose / Close / 终结器兜底）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">时机</td>
                <td class="px-4 py-2 border border-slate-200">不确定，压力大时触发</td>
                <td class="px-4 py-2 border border-slate-200">using 块结束——确定、及时</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">泄漏后果</td>
                <td class="px-4 py-2 border border-slate-200">内存上涨，GC 最终兜底</td>
                <td class="px-4 py-2 border border-slate-200">句柄耗尽 / 连接池耗尽 / 文件被锁，程序无法继续</td>
              </tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">GC 与终结器的工作方式</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>GC 从根（栈变量、静态字段等）出发标记可达对象，回收不可达对象占用的托管内存。</li>
          <li>如果不可达对象有<strong>终结器</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">~ClassName()</code>），GC 不会立刻回收它，而是放入终结队列。</li>
          <li>终结器在专用线程上<strong>稍后异步执行</strong>，对象因此至少多存活一轮 GC（甚至晋升到下一代），内存压力更大。</li>
          <li>终结器里只应释放非托管资源（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose(disposing: false)</code>），<strong>不要</strong>触碰其他托管对象——它们的释放顺序不确定，可能已经被回收了。</li>
          <li>调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GC.SuppressFinalize(this)</code> 后，GC 知道「已经手动清理过」，不再执行终结器。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          托管内存 ≈ JS 的对象堆，靠标记清除自动回收；非托管资源 ≈ 浏览器里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Blob URL / WebSocket / MediaStream</code>——退出页面 GC 会回收 JS 对象，但如果不 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">URL.revokeObjectURL()</code>、不 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ws.close()</code>、不 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">track.stop()</code>，底层资源会一直占着。终结器 ≈ 浏览器偶尔兜底清理的弱引用回调，靠不住。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 运行时同样有 GC 自动回收堆内存，非托管资源靠 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">runtime.SetFinalizer</code> 兜底（同样不保证及时），标准库的做法是提供 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Close()</code> 方法 + 文档要求调用方 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer Close()</code>。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.Pool</code> 是「复用」而非「释放」，常被拿来类比对象池（C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ArrayPool&lt;T&gt;</code>），别和 Dispose 混淆。</p>
        </aside>
      </section>

      <!-- 8. 常见场景与陷阱 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见场景：文件 / 数据库连接 / HttpClient
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看一个最贴近后端实战的场景：<strong>事务的自动回滚</strong>。如果业务中途抛异常而忘了 rollback 或 dispose，事务会一直挂着、占着连接。
          用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 后，只要没有显式 Commit，退出作用域时 Dispose 就知道该回滚。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="txCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="txOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">三类常见资源的正确姿势</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">资源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否每次 using</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">文件 / 流</td>
                <td class="px-4 py-2 border border-slate-200">✅ 每次都 using</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">using var fs = File.OpenRead(path);</code> 或用 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">File.ReadAllText</code> 这类静态方法（内部已帮你关）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">数据库连接 / 命令 / 读取器</td>
                <td class="px-4 py-2 border border-slate-200">✅ 每次 using（或 await using）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">await using var conn = new NpgsqlConnection(cs);</code> Dispose 是把连接<strong>还给连接池</strong>，不是真的断线</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">HttpClient</td>
                <td class="px-4 py-2 border border-slate-200">⚠️ 不要每次新建</td>
                <td class="px-4 py-2 border border-slate-200">单例复用（<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">static readonly HttpClient</code>）或注入 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">IHttpClientFactory</code>；只对每次响应产生的 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">HttpResponseMessage</code> 用 using</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using var client = new HttpClient();</code> 放在每次请求里是<strong>反模式</strong>：HttpClient 被 Dispose 后底层 TCP 连接进入 TIME_WAIT，高频请求会迅速耗尽本地端口（Socket exhaustion）。HttpClient 设计为<strong>长期复用</strong>，它不需要每次释放；需要释放的是每次请求返回的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HttpResponseMessage</code>。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>记住口诀——<strong>「谁创建、谁释放；包在 using 里；跨方法传递的由调用方释放」</strong>。返回值带 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code> 的方法（如 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">DbContext.Database.BeginTransaction()</code>、<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">File.Open</code>）调用方必须用 using 接住；类里保存的 IDisposable 字段则在自己的 Dispose 里释放。可开启分析器规则 CA2000 / CA2213 自动提醒。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 对 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">null</code> 是安全的：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using var x = GetMaybeNull();</code> 如果拿到 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">null</code>，编译器展开时会判空跳过 Dispose，不会 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">NullReferenceException</code>。另外 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 走的是 duck typing：只要类型有公共无参 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code> 方法（或 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">DisposeAsync()</code>）即可，不必显式声明实现接口（如 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ref struct</code> 也能用）。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误速查
        </h2>
        <div class="mb-4">
          <Code language="csharp" :code="pitfallCode" title="常见错误对照" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘记 using</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.OpenRead</code> 打开后直接丢弃变量——句柄泄漏，直到 GC 终结器才释放。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>using 声明作用域太大</strong>：方法开头打开，直到方法结束才关；套 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ }</code> 或改用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using (...)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把 using 中的资源 return 出去</strong>：返回前就被 Dispose，调用方拿到失效对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Dispose 后继续用</strong>：应在方法入口检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_disposed</code> 并抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在 Dispose 里释放托管对象时没加 disposing 判断</strong>：终结器线程里访问已被回收的托管对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每次请求 new HttpClient</strong>：见上一节警告，应复用。</span></li>
        </ul>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>资源泄漏</strong>是「用完没还」：GC 只管托管内存，文件句柄 / 数据库连接 / Socket 等非托管资源必须显式释放。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable.Dispose()</code> 是释放契约：幂等、释放后拒绝再用、抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using 语句</code>（块级）与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using 声明</code>（所在块末尾）自动释放，异常也会释放，多个资源按 LIFO 释放。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>底层展开为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try / finally</code>，构造失败不会释放、Dispose 抛异常会掩盖原始异常。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncDisposable.DisposeAsync()</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await using</code> 用于异步关闭的资源。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>写持有非托管资源的基类时用 <strong>Dispose(bool) 模式</strong>；平时业务代码只管用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code>，别乱加终结器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>类比记忆：前端 ≈ Node 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/finally</code> 与 TC39 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code>；Go ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">defer f.Close()</code>。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节我们把 using 用到最常见的资源上：<strong>文件和目录操作</strong>。你会看到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.ReadAllText</code> 这类静态方法内部已经帮你用好了 using，而自己开 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileStream</code> 时就得自己包。准备好了吗？
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-5-2-custom-exceptions'" text="← 上一节：自定义异常与异常设计" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-5-4-file-io'" text="下一节：文件与目录操作 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "资源泄漏的代价" },
  { id: "sec-2", name: "IDisposable 与 Dispose()" },
  { id: "sec-3", name: "using 语句与声明" },
  { id: "sec-4", name: "编译展开：try/finally" },
  { id: "sec-5", name: "IAsyncDisposable 与 await using" },
  { id: "sec-6", name: "实现 Dispose 模式" },
  { id: "sec-7", name: "GC、终结器与托管/非托管" },
  { id: "sec-8", name: "常见场景与陷阱" },
  { id: "sec-9", name: "常见错误速查" },
  { id: "sec-10", name: "小结" },
]

const leakCode = `using System;

// 场景 A：忘记 Dispose
OpenAndForget();

// 场景 B：手动 Dispose
OpenManually();

// 场景 C：using 自动 Dispose
OpenWithUsing();

static void OpenAndForget()
{
    var conn = new FakeConnection("A");
    conn.Query();
    // 忘记 conn.Dispose() —— 资源要等 GC 兜底，且不保证及时
}

static void OpenManually()
{
    var conn = new FakeConnection("B");
    conn.Query();
    conn.Dispose();
}

static void OpenWithUsing()
{
    using var conn = new FakeConnection("C");
    conn.Query();
    // 方法/代码块结束时自动调用 conn.Dispose()
}

class FakeConnection : IDisposable
{
    public string Name { get; }
    private bool _disposed;

    public FakeConnection(string name)
    {
        Name = name;
        Console.WriteLine($"  [打开] {Name} 获取了系统资源");
    }

    public void Query() => Console.WriteLine($"  [查询] {Name} 执行 SQL");

    public void Dispose()
    {
        if (_disposed) return;   // 幂等：重复调用直接返回
        _disposed = true;
        Console.WriteLine($"  [释放] {Name} 归还了系统资源");
    }
}`

const leakOutput = `$ dotnet run
=== 场景 A：忘记 Dispose ===
  [打开] A 获取了系统资源
  [查询] A 执行 SQL
=== 场景 B：手动 Dispose ===
  [打开] B 获取了系统资源
  [查询] B 执行 SQL
  [释放] B 归还了系统资源
=== 场景 C：using 自动 Dispose ===
  [打开] C 获取了系统资源
  [查询] C 执行 SQL
  [释放] C 归还了系统资源`

const idisposableDef = `namespace System
{
    public interface IDisposable
    {
        void Dispose();
    }
}`

const usingCode = `using System;

NormalWork();
try
{
    ThrowWork();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"捕获到: {ex.Message}");
}
NestedWork();

static void NormalWork()
{
    // ① using 语句：块结束即释放
    using (var s = new OperationScope("using 语句：普通流程"))
    {
        Console.WriteLine("  执行业务逻辑");
    }
}

static void ThrowWork()
{
    // ② using 声明：方法/块结束时释放，抛异常也会执行 Dispose
    using var s = new OperationScope("using 声明：抛异常也会释放");
    Console.WriteLine("  执行业务逻辑");
    throw new InvalidOperationException("模拟失败");
}

static void NestedWork()
{
    // ③ 嵌套 using：释放顺序与声明顺序相反（LIFO）
    using (var outer = new OperationScope("外层"))
    using (var inner = new OperationScope("内层"))
    {
        Console.WriteLine("  处理嵌套资源");
    }
}

class OperationScope : IDisposable
{
    private readonly string _name;
    private readonly DateTime _start = DateTime.Now;

    public OperationScope(string name)
    {
        _name = name;
        Console.WriteLine($"[进入] {_name}");
    }

    public void Dispose() =>
        Console.WriteLine($"[退出] {_name}，耗时 {(DateTime.Now - _start).TotalMilliseconds:F0} ms");
}`

const usingOutput = `$ dotnet run
[进入] using 语句：普通流程
  执行业务逻辑
[退出] using 语句：普通流程，耗时 0 ms
# 注：耗时取决于机器，首次调用可能因 JIT 预热显示个位数毫秒；重点是释放时机，不是数字
[进入] using 声明：抛异常也会释放
  执行业务逻辑
[退出] using 声明：抛异常也会释放，耗时 0 ms
捕获到: 模拟失败
[进入] 外层
[进入] 内层
  处理嵌套资源
[退出] 内层，耗时 0 ms
[退出] 外层，耗时 0 ms`

const expandCode = `using System;

// ① 正常使用 using
using (var r = new Resource())
{
    Console.WriteLine("使用资源");
}

// ② 构造失败时：finally 中的判空保护生效
SafeOpen(fail: false);

try
{
    SafeOpen(fail: true);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine("捕获: " + ex.Message);
}

static void SafeOpen(bool fail)
{
    Resource? r = null;
    try
    {
        Console.WriteLine("尝试创建资源");
        if (fail) throw new InvalidOperationException("构造失败");
        r = new Resource();
        Console.WriteLine("资源创建成功");
    }
    finally
    {
        // 与编译器展开 using 后的逻辑一致：只有创建成功才 Dispose
        if (r is not null) r.Dispose();
    }
}

class Resource : IDisposable
{
    public void Dispose() => Console.WriteLine("Dispose 被调用");
}`

const expandOutput = `$ dotnet run
使用资源
Dispose 被调用
尝试创建资源
资源创建成功
Dispose 被调用
尝试创建资源
捕获: 构造失败`

const expansionSnippet = `// 你写的：
using (var r = new Resource())
{
    DoWork(r);
}

// 编译器展开后（示意，忽略实际生成的额外保护分支）：
Resource? r = null;
try
{
    r = new Resource();
    DoWork(r);
}
finally
{
    if (r != null) r.Dispose();
}`

const asyncDef = `namespace System
{
    public interface IAsyncDisposable
    {
        ValueTask DisposeAsync();
    }
}`

const asyncCode = `using System;
using System.Threading.Tasks;

// ① await using 语句：块结束异步释放
await using (var conn = new AsyncDbConnection("AsyncConn#1"))
{
    await conn.QueryAsync("SELECT 1");
}
Console.WriteLine("已离开 await using 块");

// ② await using 声明：所在方法/代码块末尾异步释放
await using var conn2 = new AsyncDbConnection("AsyncConn#2");
await conn2.QueryAsync("SELECT 2");
Console.WriteLine("块内最后一行，随后触发 DisposeAsync");

class AsyncDbConnection : IAsyncDisposable
{
    public string Name { get; }

    public AsyncDbConnection(string name)
    {
        Name = name;
        Console.WriteLine($"[打开] {Name}");
    }

    public async Task<int> QueryAsync(string sql)
    {
        await Task.Delay(50);          // 模拟网络往返
        Console.WriteLine($"  执行: {sql}");
        return 1;
    }

    public async ValueTask DisposeAsync()
    {
        // 模拟异步关闭：flush 缓冲 / 发送关闭握手 / 归还连接池
        await Task.Delay(50);
        Console.WriteLine($"[异步释放] {Name} 连接已归还连接池");
    }
}`

const asyncOutput = `$ dotnet run
[打开] AsyncConn#1
  执行: SELECT 1
[异步释放] AsyncConn#1 连接已归还连接池
已离开 await using 块
[打开] AsyncConn#2
  执行: SELECT 2
块内最后一行，随后触发 DisposeAsync
[异步释放] AsyncConn#2 连接已归还连接池`

const patternCode = `using System;

UseBuffer();

// 手动触发 GC 做演示：因为 Dispose 中已 SuppressFinalize，
// 终结器不会再运行；程序结束时也不会有终结器输出。
GC.Collect();
GC.WaitForPendingFinalizers();
Console.WriteLine("程序结束");

static void UseBuffer()
{
    using var buf = new NativeBuffer();
    buf.Write("hello");

    // 释放后再用 -> ObjectDisposedException（.NET 8+）
    // buf.Dispose();
    // buf.Write("after dispose");   // 抛 ObjectDisposedException
}

class NativeBuffer : IDisposable
{
    private IntPtr _handle;                // 模拟非托管资源句柄
    private readonly byte[] _managed = new byte[1024];
    private bool _disposed;

    public NativeBuffer()
    {
        _handle = new IntPtr(1234);
        Console.WriteLine($"分配非托管资源，句柄 = {_handle}");
    }

    public void Write(string text)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        Console.WriteLine($"写入: {text}");
    }

    // 公共释放入口
    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);   // 已手动清理，告诉 GC 不用再跑终结器
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;

        if (disposing)
        {
            // 释放托管资源（例如清空对托管对象的引用）
            Console.WriteLine("  释放托管资源");
        }

        // 释放非托管资源：disposing false/true 都要做
        Console.WriteLine($"  释放非托管句柄 {_handle}");
        _handle = IntPtr.Zero;
        _disposed = true;
    }

    // 终结器：仅作兜底（忘记 Dispose 时），GC 线程执行，时机不确定
    ~NativeBuffer()
    {
        Console.WriteLine("终结器运行（兜底）");
        Dispose(disposing: false);
    }
}`

const patternOutput = `$ dotnet run
分配非托管资源，句柄 = 1234
写入: hello
  释放托管资源
  释放非托管句柄 1234
程序结束`

const txCode = `using System;

// 模拟数据库事务：未 Commit 就 Dispose 时自动回滚
try
{
    Transfer(simulateError: false);
}
catch (Exception ex)
{
    Console.WriteLine("错误: " + ex.Message);
}

try
{
    Transfer(simulateError: true);
}
catch (Exception ex)
{
    Console.WriteLine("错误: " + ex.Message);
}

static void Transfer(bool simulateError)
{
    using var tx = new FakeTransaction("tx-001");
    Console.WriteLine("  扣款 100");
    if (simulateError)
        throw new InvalidOperationException("余额不足");
    Console.WriteLine("  入账 100");
    tx.Commit();     // 提交后 Dispose 什么也不做
}

class FakeTransaction : IDisposable
{
    private readonly string _name;
    private bool _committed;

    public FakeTransaction(string name)
    {
        _name = name;
        Console.WriteLine($"[BEGIN] 事务 {_name} 开始");
    }

    public void Commit()
    {
        _committed = true;
        Console.WriteLine($"[COMMIT] 事务 {_name} 提交");
    }

    public void Dispose()
    {
        if (_committed) return;
        Console.WriteLine($"[ROLLBACK] 事务 {_name} 未提交，自动回滚");
    }
}`

const txOutput = `$ dotnet run
[BEGIN] 事务 tx-001 开始
  扣款 100
  入账 100
[COMMIT] 事务 tx-001 提交
[BEGIN] 事务 tx-001 开始
  扣款 100
[ROLLBACK] 事务 tx-001 未提交，自动回滚
错误: 余额不足`

const pitfallCode = `using System;
using System.IO;
using System.Net.Http;
using System.Threading.Tasks;

// ❌ 1. 打开流却忘记释放：句柄泄漏，直到 GC 终结器才兜底
FileStream leaked = File.OpenRead("app.log");

// ✅ 正确：交给 using
using (FileStream fs = File.OpenRead("app.log"))
{
    // 使用 fs ...
}

class Pitfalls
{
    // ❌ 2. 把 using 中的资源返回出去：返回前就被 Dispose
    public static FileStream BadOpen(string path)
    {
        using var fs = new FileStream(path, FileMode.Open);
        return fs;   // 调用方拿到的流已关闭！
    }

    // ✅ 正确：返回资源时不要在这里 using，由调用方负责
    public static FileStream GoodOpen(string path)
        => new FileStream(path, FileMode.Open);

    // ❌ 3. using 声明作用域过大：整个方法都握着文件
    public static void TooLongScope()
    {
        using var fs = File.OpenRead("big.bin");
        // ... 大量耗时计算，文件句柄一直被占用 ...
    }

    // ✅ 正确：需要尽早释放就套一个显式块
    public static void TightScope()
    {
        {
            using var fs = File.OpenRead("big.bin");
            // 只在这里使用 fs
        }
        // 到这里句柄已经归还，后面的耗时计算不影响
        // ... 大量耗时计算 ...
    }

    // ❌ 4. 每次请求都 new HttpClient 并 using（Socket 耗尽反模式）
    public static async Task BadHttp()
    {
        using var client = new HttpClient();
        await client.GetStringAsync("https://example.com");
    }

    // ✅ 正确：HttpClient 长期复用，HttpResponseMessage 每次用 using
    private static readonly HttpClient SharedClient = new();

    public static async Task GoodHttp()
    {
        using var resp = await SharedClient.GetAsync("https://example.com");
        string body = await resp.Content.ReadAsStringAsync();
    }
}`
</script>

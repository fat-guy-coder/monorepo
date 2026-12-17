<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🌊 Stream 与内存流</h1>
          <p class="text-sm text-slate-500 mt-1">Stream 抽象、FileStream / MemoryStream / BufferedStream、字符流与编码、压缩流与异步 IO</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第5节</span>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要 Stream -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 Stream：字节流 vs 字符流
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们看到 <code>File.ReadAllText</code> / <code>File.WriteAllText</code> 几行就能读写文件。
          但两个问题很快就会逼你回到更底层的 <strong>Stream</strong>：
          <strong>①</strong> 文件可能有几个 GB，不能一次性读进内存；
          <strong>②</strong> 数据来源不只是文件——还可能是网络、内存、压缩包、加密流。
          如果为每种来源都写一套读写 API，代码会爆炸。.NET 的答案是抽象出「<strong>有序字节序列</strong>」——
          <code>Stream</code>，所有来源都实现同一套 <code>Read</code> / <code>Write</code> / <code>Seek</code> / <code>Flush</code> 接口。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字节流（Stream）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字符流（TextReader / TextWriter）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">搬运单位</td>
                <td class="px-4 py-2 border border-slate-200"><code>byte</code>（原始字节）</td>
                <td class="px-4 py-2 border border-slate-200"><code>char</code>（.NET 内部 UTF-16 码元）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">代表类型</td>
                <td class="px-4 py-2 border border-slate-200"><code>Stream</code>、<code>FileStream</code>、<code>MemoryStream</code>、<code>GZipStream</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>StreamReader</code>、<code>StreamWriter</code>、<code>StringReader</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">关心编码吗</td>
                <td class="px-4 py-2 border border-slate-200">不关心，只认字节</td>
                <td class="px-4 py-2 border border-slate-200">负责字节 ↔ 字符的编码转换（UTF-8 等）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">图片、音频、压缩包、二进制协议、大文件复制</td>
                <td class="px-4 py-2 border border-slate-200">按行读日志、写 CSV、解析配置文件</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            <code>Stream</code> 就像一根<strong>水管</strong>：水（字节）沿着管道源源不断地流过，你不需要知道水是从水厂（文件）、水箱（内存）还是地下井（网络）来的。
            <code>Read</code> 是你拿一个<strong>水桶</strong>（<code>byte[] buffer</code>）接一段水，桶的大小由你定，一次能接到多少取决于水流；
            <code>Position</code> / <code>Seek</code> 是管道上的<strong>刻度阀门</strong>，可以拨回去重读；
            <code>Flush</code> 是把蓄水池里还没放的水<strong>全放出去</strong>；
            <code>Dispose</code> 就是<strong>关总阀</strong>——不关的话别人（其他代码）就接不上这根管子。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Node.js 里你早就用过同样的东西：<code>fs.createReadStream</code> / <code>fs.createWriteStream</code> 读大文件，用 <code>for await (const chunk of rs)</code> 逐块处理 <code>chunk</code>（就是 <code>Buffer</code>，≈ C# 的 <code>byte[]</code>）。
            浏览器里的 Web Streams API（<code>ReadableStream</code>）也是这套模型，<code>reader.read()</code> 返回 <code>{ done, value }</code> ≈ C# <code>Read</code> 返回 0 表示读完。
            <code>stream.pipe(dest)</code> ≈ <code>source.CopyTo(dest)</code>；<code>MemoryStream</code> ≈ Node 的 <code>Buffer.alloc()</code>。
            区别：Node 的流默认是异步事件驱动，C# 的 <code>Stream</code> 同步 / 异步两套 API 并存，异步是显式加 <code>Async</code> 后缀。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 用两个<strong>接口</strong>表达了几乎一模一样的思想：<code>io.Reader</code>（<code>Read(p []byte) (n int, err error)</code>）和 <code>io.Writer</code>（<code>Write(p []byte) (n int, err error)</code>）。
            C# 的 <code>Stream</code> = <code>io.Reader</code> + <code>io.Writer</code> + <code>io.Seeker</code> 打成一个大抽象类；
            <code>CopyTo</code> ≈ <code>io.Copy</code>，<code>StreamReader</code> ≈ <code>bufio: bufio.Reader / bufio.Scanner</code>，<code>BufferedStream</code> ≈ <code>bufio.Writer</code>，
            <code>GZipStream</code> ≈ <code>compress/gzip</code> 的 <code>gzip.NewWriter</code> / <code>gzip.NewReader</code>。
            关键差别：Go 的接口是隐式实现、按方法签名组合（哪些方法有就有哪些能力）；C# 是显式继承抽象类 <code>Stream</code>，并通过 <code>CanRead</code> / <code>CanWrite</code> / <code>CanSeek</code> 在<strong>运行时</strong>声明能力。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            为什么所有示例都强调「缓冲区」？因为每次调用操作系统读写（系统调用）都不便宜，一次只读 1 个字节会让 CPU 大部分时间耗在切换上。
            用 4KB ～ 80KB 的 <code>byte[]</code> 一次接一桶水，吞吐量能高几个数量级。
            <code>Stream.CopyTo</code> 内部的默认缓冲区就是 <strong>81920 字节（80KB）</strong>，这也是 .NET 文档推荐的经验值附近。
          </p>
        </aside>
      </section>

      <!-- 2. Stream 抽象类家族 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Stream 抽象类家族：一套接口，多种后台
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>System.IO.Stream</code> 是抽象基类，规定了所有字节流必须具备的能力。学会看它的成员，就等于学会了所有子类。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">备注</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">CanRead / CanWrite / CanSeek</td><td class="px-4 py-2 border border-slate-200">能力查询</td><td class="px-4 py-2 border border-slate-200">网络流通常不能 Seek；只读流 CanWrite = false</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Read(buf, offset, count)</td><td class="px-4 py-2 border border-slate-200">读入字节数组</td><td class="px-4 py-2 border border-slate-200">返回实际读到的字节数，0 = 读完（EOF）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ReadAsync(...)</td><td class="px-4 py-2 border border-slate-200">异步读</td><td class="px-4 py-2 border border-slate-200">返回 <code>ValueTask&lt;int&gt;</code>，.NET 7+ 推荐</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Write(buf, offset, count)</td><td class="px-4 py-2 border border-slate-200">写出字节</td><td class="px-4 py-2 border border-slate-200">写入后 Position 前移 count</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">CopyTo / CopyToAsync(dest)</td><td class="px-4 py-2 border border-slate-200">把本流剩余内容全拷贝到目标流</td><td class="px-4 py-2 border border-slate-200">内部循环读 + 写，自动处理短读</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Seek(offset, origin)</td><td class="px-4 py-2 border border-slate-200">移动读写位置</td><td class="px-4 py-2 border border-slate-200">origin：Begin / Current / End；返回新位置</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Position / Length</td><td class="px-4 py-2 border border-slate-200">当前读写位置 / 总字节数</td><td class="px-4 py-2 border border-slate-200">Position 可直接读写，等价于 Seek</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Flush()</td><td class="px-4 py-2 border border-slate-200">把缓冲区内容冲刷到下游</td><td class="px-4 py-2 border border-slate-200">有缓冲的流（FileStream、BufferedStream、GZipStream）必须调</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Dispose() / DisposeAsync()</td><td class="px-4 py-2 border border-slate-200">释放非托管资源</td><td class="px-4 py-2 border border-slate-200">关文件句柄 / 网络连接；用 <code>using</code> 保证调用</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">常见子类分工：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>FileStream</code>：磁盘文件，支持 Seek，自带内部缓冲区。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>MemoryStream</code>：内存中的字节数组，读写都在 RAM，不碰磁盘，常用于「把数据在内存里先拼好/序列化成字节」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>BufferedStream</code>：<strong>装饰器</strong>，包在别的流外面加一层缓冲区；<code>GZipStream</code> / <code>CryptoStream</code> 同样是装饰器——包一层换一种能力（压缩、加密），而不改变下游 API。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>NetworkStream</code> / <code>SslStream</code>：TCP 套接字上的字节流（阶段 6 网络编程会用），<code>CanSeek = false</code>——网络上的字节流走了就没了，没法倒回去。</span></li>
        </ul>

        <p class="text-slate-600 mb-2 leading-relaxed">一次完整「流式搬运」的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>打开/创建流（如 <code>new FileStream(path, FileMode.Open)</code>），拿到可读/可写的字节通道。</li>
          <li>准备固定大小的缓冲区（如 <code>new byte[4096]</code>）。</li>
          <li>循环调用 <code>Read(buffer, 0, buffer.Length)</code>：拿到本次实际读到的字节数 <code>n</code>；<code>n == 0</code> 表示到文件尾。</li>
          <li>处理这 <code>n</code> 个字节（写入另一个流、解压、解析协议……必须用 <code>n</code> 而不是 <code>buffer.Length</code>！）。</li>
          <li>循环结束后 <code>Flush()</code>（若有缓冲），再由 <code>Dispose()</code>（<code>using</code> 自动完成）归还句柄。</li>
          <li>异步版本把第 3、4 步换成 <code>await ReadAsync(...)</code> / <code>await CopyToAsync(...)</code>：线程在等待磁盘或网络时被释放去干别的活。</li>
        </ol>
      </section>

      <!-- 3. MemoryStream -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          MemoryStream：把内存当成文件
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>MemoryStream</code> 的底层是一个可自动扩容的 <code>byte[]</code>。它最轻量、没有 IO 开销，常用于：
          先在内存里拼出完整数据再一次性发送、单元测试中替代真实文件、图片/Excel 等库要求传入 <code>Stream</code> 时的入口。
          注意：写入后 <code>Position</code> 停在末尾，<strong>要读刚才写的内容，必须先把位置拨回 0</strong>（或调用 <code>ToArray()</code>）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeMemStream" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputMemStream" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Write</code> 之后 <code>Length</code> 和 <code>Position</code> 都等于写入的字节数——因为指针停在数据末尾。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Position = 0</code> 等价于 <code>Seek(0, SeekOrigin.Begin)</code>，把读写指针拨回开头才能从第 1 个字节读起。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>CopyTo(copy)</code> 从当前 <code>Position</code> 开始拷贝剩余内容，所以调用前同样要先 <code>Position = 0</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>ToArray()</code> 会<strong>复制</strong>出一份新的字节数组（安全但多一次内存拷贝）；<code>GetBuffer()</code> 直接暴露内部数组（零拷贝，但可能比 Length 长，且只能用于 <code>new MemoryStream(capacity, publiclyVisible: true)</code> 创建的流）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>new MemoryStream(byte[] buffer)</code> 用现有数组初始化，<strong>不可扩容</strong>，容量就是数组长度；<code>new MemoryStream()</code> 可自动扩容。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>MemoryStream</code> 适合几十 MB 以内的数据。如果拼接的是几百 MB 甚至 GB 级内容，它会不断翻倍扩容并把数据拷来拷去，
            这时应该直接用 <code>FileStream</code> 边生成边写盘，或者流式发给网络，而不是在内存里攒。
          </p>
        </aside>
      </section>

      <!-- 4. FileStream 与 using -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          FileStream 与 using：分块读写，别把大文件塞进内存
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>FileStream</code> 把磁盘文件映射成字节流。构造函数的三个核心参数决定行为：
          <code>FileMode</code>（Create / CreateNew / Open / OpenOrCreate / Append / Truncate）、
          <code>FileAccess</code>（Read / Write / ReadWrite）、
          <code>FileShare</code>（允不允许别的进程同时读写：Read / Write / ReadWrite / None，默认 None）。
          下面这个例子用 4KB 缓冲区复制 1MB 文件——任何时刻内存里只有 4KB 数据，文件多大都不怕。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeFileStream" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputFileStream" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>循环里 <code>while ((read = input.Read(...)) &gt; 0)</code> 是字节流搬运的标准范式：<code>read</code> 是本次真实读到的字节数，最后一次通常小于缓冲区长度。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>output.Write(buffer, 0, read)</code> 第三个参数必须是 <code>read</code>，不是 <code>buffer.Length</code>——否则会把上次残留的旧数据也写进文件尾部。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>知道确切长度时，<code>ReadExactly(buffer)</code>（.NET 7+）比手写循环更干净，读不满会抛 <code>EndOfStreamException</code> 而不是静默返回。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>如果只是原样拷贝且不需要在中间处理，直接 <code>input.CopyTo(output)</code> 或 <code>File.Copy(source, target, overwrite: true)</code> 就够了，不必手写循环。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>需要异步时：<code>new FileStream(..., FileOptions.Asynchronous)</code> + <code>await input.ReadAsync(buffer)</code> / <code>await input.CopyToAsync(output)</code>，并搭配 <code>await using</code>。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            不要以为 <code>Flush()</code> 一定会把数据写到磁盘——无参的 <code>Flush()</code> 只是把 .NET 内部缓冲区交给操作系统（进入 OS 缓存）。
            要强制落盘（例如写关键日志/账本后），用 <code>fs.Flush(flushToDisk: true)</code>，代价是明显变慢。
            另外 <code>using</code> 会在离开作用域时自动 <code>Dispose</code>，而 <code>Dispose</code> 内部会调用 <code>Flush</code>，所以正常用 <code>using</code> 就不会丢尾巴数据。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            忘了 <code>Dispose</code> / <code>using</code>，文件句柄会一直被占用（Windows 上默认 <code>FileShare.None</code>，别的代码再打开同一文件直接抛 <code>IOException</code>），
            而且要等到 GC 触发终结器才释放，时机完全不可控；高并发服务下句柄耗尽会导致整个进程无法再打开任何文件。
            <strong>凡是用到 <code>Stream</code> / <code>StreamReader</code> / <code>StreamWriter</code>，一律写 <code>using</code> 或 <code>await using</code>。</strong>
          </p>
        </aside>
      </section>

      <!-- 5. StreamReader / StreamWriter 与编码 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          StreamReader / StreamWriter：字符流与编码
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>Stream</code> 只认字节。当你处理的是<strong>文本</strong>时，直接用 <code>StreamReader</code> / <code>StreamWriter</code> 包装一个 <code>Stream</code>：
          它们在字节流和 <code>string</code> 之间做编码转换（默认 UTF-8），并提供 <code>ReadLine()</code>、<code>WriteLine()</code> 这种「面向行」的方法。
          它们本质是装饰器：内部仍然持有你传入的那个流。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeTextStream" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputTextStream" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>ReadLine()</code> 返回 <code>string?</code>，读到文件尾返回 <code>null</code>——所以循环写法是 <code>while ((line = reader.ReadLine()) is not null)</code>。它不会把整文件装进内存，适合大日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>ReadToEnd()</code> 一次读出全部剩余文本，只适合小文件；大文件用它和用 <code>ReadAllText</code> 一样危险。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>StreamWriter</code> 默认使用「UTF-8 无 BOM」；但如果你显式传 <code>Encoding.UTF8</code> 给它，它会在文件开头<strong>写出 BOM</strong>（EF BB BF 三个字节）。需要无 BOM 时用 <code>new UTF8Encoding(encoderShouldEmitUTF8Identifier: false)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>StreamWriter.AutoFlush = true</code> 会在每次写入后自动冲刷，适合日志实时性要求高但量不大的场景；代价是系统调用变多。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>构造时传 <code>leaveOpen: true</code> 可以只释放 Reader/Writer 而不关闭底层流（比如底层流之后还要继续读）。默认 <code>leaveOpen: false</code>：关 Writer 会连带关掉底层流。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>更懒的写法：<code>File.ReadLines(path)</code> 返回 <code>IEnumerable&lt;string&gt;</code>，内部就是 <code>StreamReader</code> + <code>yield</code>，适合 LINQ 过滤日志。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Node.js 里用 <code>readline.createInterface({ input: fs.createReadStream('app.log') })</code> 按行读文件，和 <code>StreamReader.ReadLine()</code> 是同一个套路；
            <code>StreamWriter</code> 的编码参数 ≈ 写文件时显式指定 <code>'utf8'</code>。
            但浏览器/Node 的字符串是 UTF-16、磁盘上通常是 UTF-8 字节，<code>TextDecoder('utf-8')</code> 干的就是 <code>StreamReader</code> 的解码活——选错编码（比如把 GBK 当 UTF-8）就会看到「乱码」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code>StreamReader</code> 对应 Go 的 <code>bufio.Reader</code>（<code>ReadString('\n')</code>）或 <code>bufio.Scanner</code>（<code>scanner.Scan()</code> + <code>scanner.Text()</code>）。
            注意 Go 的 <code>bufio.Scanner</code> 单行默认上限 64KB，超长行会报 <code>bufio.ErrTooLong</code>；C# 的 <code>StreamReader.ReadLine</code> 没有这个固定上限（但超长行本身也值得警惕）。
            Go 里字符串是 UTF-8 字节、<code>string</code> 本身不做编码转换；C# 里 <code>string</code> 是 UTF-16，所以<strong>必须</strong>经由 <code>StreamReader</code> / <code>StreamWriter</code> 才能把「编码」这件事屏蔽掉。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            读写同一个文件时，<strong>先写完并 Dispose/Flush 再用另一个流去读</strong>。不要一边持有写流一边去打开读流（Windows 默认 FileShare.None 会直接失败），
            也不要在 <code>StreamWriter</code> 的 <code>using</code> 块还没结束时就读取文件，那样缓冲区里的内容还没落盘，读到的是不完整文件。
          </p>
        </aside>
      </section>

      <!-- 6. BufferedStream、压缩流与异步 IO -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          BufferedStream、压缩流与异步 IO
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这一节把三个「进阶但高频」的流配件讲清楚，它们都体现了同一个设计模式——<strong>装饰器（Decorator）</strong>：
          拿一个已有流，包一层，就得到新能力，而调用方依然只面对 <code>Stream</code> 接口。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>BufferedStream</strong>：给「本身没有缓冲区」的流加缓冲。例如一个逐字节读的自定义流 / 某些网络流，连续调 <code>ReadByte()</code> 会非常慢，包一层 <code>BufferedStream</code> 后它会一次性预读一大块。注意：<code>FileStream</code> 自己已经有缓冲区（默认 4KB，可在构造函数指定 <code>bufferSize</code>），再包 <code>BufferedStream</code> 属于重复缓冲，一般没必要。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>GZipStream</strong>：<code>new GZipStream(inner, CompressionLevel.Optimal)</code> 写入时压缩、<code>new GZipStream(inner, CompressionMode.Decompress)</code> 读取时解压。底层的 <code>inner</code> 可以是 <code>FileStream</code>、<code>MemoryStream</code>、<code>NetworkStream</code>，所以「压缩后写入文件 / 压缩后发送网络」复用同一套代码。同族的还有 <code>DeflateStream</code>（无 GZip 头尾）、<code>BrotliStream</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异步 IO</strong>：<code>ReadAsync</code> / <code>WriteAsync</code> / <code>CopyToAsync</code> / <code>FlushAsync</code> + <code>await using</code>。异步 IO 的价值不是「开新线程」，而是等待磁盘/网络时<strong>把线程还给线程池</strong>；高并发服务里同步阻塞会迅速耗尽线程池。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>传 <code>CancellationToken</code> 给异步方法（如 <code>CopyToAsync(dest, cancellationToken)</code>）可以在客户端断开/请求超时时取消正在进行的 IO——这正是 Go 里 <code>context.Context</code> 的对应物。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeCompressAsync" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCompressAsync" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">压缩—解压流水线的执行流程（注意永远是「从外到内」装饰、反向拆包）：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>创建最底层的 <code>FileStream dest</code>（负责真正的磁盘写入）。</li>
          <li>用 <code>new GZipStream(dest, CompressionLevel.Optimal)</code> 包住它——之后往 GZipStream 写字节，会先压缩再转写给 FileStream。</li>
          <li>打开源 <code>FileStream source</code>，调用 <code>source.CopyToAsync(gzip)</code>：源流分块读 → 压缩 → 落盘。</li>
          <li>离开 <code>await using</code> 作用域时，GZipStream 先 Dispose（写出 gzip 头部/尾部校验信息），然后 FileStream 关闭——顺序很重要，因为 gzip 尾部只在 Dispose/Flush 时补齐。</li>
          <li>读取时反过来：<code>GZipStream(gzInput, CompressionMode.Decompress)</code> 从磁盘读压缩字节，解压后通过 <code>Read</code> / <code>CopyToAsync</code> 吐给调用方。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            装饰器流在 Node.js 里几乎一模一样：<code>fs.createReadStream('data.txt').pipe(zlib.createGzip()).pipe(fs.createWriteStream('data.txt.gz'))</code>，
            几个 <code>.pipe()</code> 串成管道就是 C# 里多层 <code>new XxxStream(inner)</code> 的嵌套。
            <code>await using</code> 对应 Node 里手动 <code>.destroy()</code> / <code>stream/promises</code> 的 <code>pipeline()</code>（它会自动清理每个流）；
            忘记关闭 GZip 写入流导致文件损坏，在两边都是经典坑。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code>GZipStream</code> ≈ <code>gzip.NewWriter(w)</code> / <code>gzip.NewReader(r)</code>，用法同样是「包住一个 <code>io.Writer</code> / <code>io.Reader</code>，最后必须 <code>Close()</code> 才会写 gzip 尾部」；
            <code>CopyToAsync</code> ≈ <code>io.Copy(dst, src)</code>；
            取消令牌 <code>CancellationToken</code> ≈ <code>context.Context</code>——Go 的 <code>io.Copy</code> 本身不接收 context，通常要靠中间包装一个检查取消的 Reader/Writer，而 C# 的 <code>*Async</code> 方法直接把 token 做成了可选参数。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            用 <code>GZipStream</code> 写入时，<strong>必须 Dispose 或 Flush 它</strong>（<code>using</code> / <code>await using</code> 会替你做到），否则 gzip 文件的尾部元数据没写出去，
            生成的 .gz 文件是损坏的，解压时会报「数据意外结束 / InvalidDataException」。
            另外如果两个流共享同一个底层流，注意 <code>leaveOpen</code> 参数（默认 <code>false</code>：关闭 GZipStream 会连带关闭底层流）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            异步 IO 不是「银弹」：如果是 CPU 密集计算（例如对 100MB 数据做复杂逐字节运算），<code>await</code> 并不能加速，线程依然在算。
            异步 IO 解决的是「<strong>等 IO 时别占着线程</strong>」——磁盘、网络、管道这类等待场景才真正受益。
            控制台小工具、一次性脚本里同步写法完全够用；ASP.NET Core 请求处理链路里则应优先异步。
          </p>
        </aside>
      </section>

      <!-- 7. 常见错误与最佳实践 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面三段对照代码都可以直接运行，输出见注释——每个坑都配了正确写法。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCommonErrors" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="outputCommonErrors" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>Read</code> 的返回值是「本次<strong>可能</strong>读到的字节数」，不是「要了多少就给多少」。
            磁盘文件通常接近读满，但网络流、管道、压缩流（<code>GZipStream</code>）、加密流（<code>CryptoStream</code>）经常返回比请求少得多的字节数。
            把 <code>Read</code> 当 <code>ReadExactly</code> 用，在网络程序里一定会偶发 bug——而且往往只在生产环境、大包、跨网络时才出现。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>StreamReader</code> 默认会检测字节序标记（BOM）。如果文件不是 UTF-8 而是 GBK/GB2312 等编码，用默认构造读出来就是乱码或 <code>U+FFFD</code> 替换符；
            必须显式传 <code>new StreamReader(path, Encoding.GetEncoding("GBK"))</code>（.NET Core 还需注册 <code>CodePagesEncodingProvider.Instance</code>）。
            写文件同理：与外部系统交换文本时，先用十六进制工具确认对方期望的是「UTF-8 带 BOM」还是「UTF-8 无 BOM」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong><br/>
            按数据量选 API，别一上来就手写流：<br/>
            · 小文件（几 KB ～ 几 MB）直接 <code>File.ReadAllText</code> / <code>WriteAllText</code> / <code>ReadAllBytes</code>，代码最短；<br/>
            · 大文件（几十 MB 以上）用 <code>FileStream</code> + <code>CopyTo</code> / <code>CopyToAsync</code>，或 <code>File.ReadLines</code> 逐行处理；<br/>
            · 文本优先 <code>StreamReader</code> / <code>StreamWriter</code>，二进制才碰 <code>byte[]</code>；<br/>
            · 所有 <code>IDisposable</code> 流一律 <code>using</code> / <code>await using</code>，异步 IO 一律传 <code>CancellationToken</code>；<br/>
            · 缓冲区 4KB ～ 80KB 起步，不要写 <code>new byte[1]</code> 逐字节读。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            记住「<strong>流的拥有权（ownership）</strong>」原则：谁 new 的流谁 Dispose。方法接收别人传进来的 <code>Stream</code> 时，一般<strong>不要</strong>主动关闭它
            （除非方法签名/文档明确说明会接管）；需要包装时传 <code>leaveOpen: true</code>，把关闭权交还给调用方。这是 IDisposable 类库设计中最常见的约定。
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选方案</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">小文本文件读写</td><td class="px-4 py-2 border border-slate-200"><code>File.ReadAllText</code> / <code>WriteAllText</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">大文本逐行处理</td><td class="px-4 py-2 border border-slate-200"><code>StreamReader.ReadLine</code> 或 <code>File.ReadLines</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">大文件复制</td><td class="px-4 py-2 border border-slate-200"><code>File.Copy</code> / <code>FileStream.CopyToAsync</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">内存里组装字节（图片、序列化结果）</td><td class="px-4 py-2 border border-slate-200"><code>MemoryStream</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">压缩 / 解压文件或网络数据</td><td class="px-4 py-2 border border-slate-200"><code>GZipStream</code> 包住 <code>FileStream</code> / 其他流</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">无缓冲流提速</td><td class="px-4 py-2 border border-slate-200"><code>BufferedStream</code>（FileStream 本身已有缓冲，无需再包）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">高并发 IO / 网络请求</td><td class="px-4 py-2 border border-slate-200"><code>*Async</code> + <code>await using</code> + <code>CancellationToken</code></td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Stream</code> = 有序字节序列的统一抽象；<code>Read</code> 返回实际读到的字节数，<code>0</code> 代表 EOF。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>MemoryStream</code> 在内存、<code>FileStream</code> 在磁盘、<code>GZipStream</code>/<code>BufferedStream</code> 是装饰器；写完后要读记得 <code>Position = 0</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>文本用 <code>StreamReader</code>/<code>StreamWriter</code> 并明确编码（注意 BOM）；字节用 <code>byte[]</code> 缓冲区分块搬运。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>异步 IO 用 <code>ReadAsync</code>/<code>CopyToAsync</code> + <code>await using</code>；所有流都必须 <code>using</code> 管理生命周期。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-2">
          <p class="text-sm text-blue-800"><strong>💡 下一节预告：</strong>
            流处理的是「字节」，而真实业务里我们传输的大多是结构化对象。下一节
            <code>System.Text.Json</code> 会把对象序列化成 UTF-8 字节 / 字符串，再交给这一节的 <code>FileStream</code> 或 <code>NetworkStream</code> 发出去——两节合起来就是完整的「对象 ↔ 文件 / 网络」链路。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-5-4-file-io'" text="← 上一节：文件与目录操作" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-5-6-json-system-text'" text="下一节：System.Text.Json 序列化 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 Stream" },
  { id: "sec-2", name: "Stream 抽象类家族" },
  { id: "sec-3", name: "MemoryStream：内存当文件" },
  { id: "sec-4", name: "FileStream 与 using" },
  { id: "sec-5", name: "StreamReader / StreamWriter" },
  { id: "sec-6", name: "缓冲、压缩流与异步 IO" },
  { id: "sec-7", name: "常见错误与最佳实践" },
  { id: "sec-8", name: "小结" },
]

const codeMemStream = `using System;
using System.IO;
using System.Text;

// 1. 写入字节到内存流
using var ms = new MemoryStream();
byte[] data = Encoding.UTF8.GetBytes("Hello, Stream!");
ms.Write(data, 0, data.Length);

Console.WriteLine($"Length = {ms.Length}, Position = {ms.Position}");

// 2. 倒回开头再读（关键：当前位置在末尾）
ms.Position = 0;
byte[] buffer = new byte[ms.Length];
int read = ms.Read(buffer, 0, buffer.Length);
Console.WriteLine($"读回 {read} 字节: {Encoding.UTF8.GetString(buffer, 0, read)}");

// 3. CopyTo 另一个流（从当前 Position 开始拷贝剩余内容）
ms.Position = 0;
using var copy = new MemoryStream();
ms.CopyTo(copy);
Console.WriteLine($"CopyTo 后目标长度 = {copy.Length}");

// 4. ToArray 拿到底层字节的副本
byte[] bytes = ms.ToArray();
Console.WriteLine($"前 3 字节: {bytes[0]}, {bytes[1]}, {bytes[2]}");

// 5. Seek 定位到第 8 个字节（0 基索引 7）再读一个字节
ms.Seek(7, SeekOrigin.Begin);
int b = ms.ReadByte();
Console.WriteLine($"第 8 个字节是: {(char)b}");`

const outputMemStream = `$ dotnet run
Length = 14, Position = 14
读回 14 字节: Hello, Stream!
CopyTo 后目标长度 = 14
前 3 字节: 72, 101, 108
第 8 个字节是: S`

const codeFileStream = `using System;
using System.IO;
using System.Linq;
using System.Text;

string source = "big.txt";
string target = "big.copy.txt";

// 造一个 1 MB 的 ASCII 测试文件（16 字节 × 65536，无换行）
string content = string.Concat(Enumerable.Repeat("0123456789ABCDEF", 65536));
File.WriteAllText(source, content);

// 分块复制：任何时刻内存里只有一个 4KB 缓冲区
using (FileStream input = new FileStream(source, FileMode.Open, FileAccess.Read))
using (FileStream output = new FileStream(target, FileMode.Create, FileAccess.Write))
{
    byte[] buffer = new byte[4096];
    int read;
    long total = 0;
    while ((read = input.Read(buffer, 0, buffer.Length)) > 0)
    {
        output.Write(buffer, 0, read);   // 只写本次实际读到的 read 个字节
        total += read;
    }
    Console.WriteLine($"复制完成: {total} 字节");
}

Console.WriteLine($"源文件大小 = {new FileInfo(source).Length}");
Console.WriteLine($"目标文件大小 = {new FileInfo(target).Length}");

// 用 Seek + Position 定位到偏移 1024，读 4 个字节
using (var fs = new FileStream(target, FileMode.Open, FileAccess.Read))
{
    fs.Seek(1024, SeekOrigin.Begin);
    byte[] middle = new byte[4];
    fs.ReadExactly(middle);
    Console.WriteLine($"Position = {fs.Position}，偏移 1024 处内容 = {Encoding.ASCII.GetString(middle)}");
}

File.Delete(source);
File.Delete(target);`

const outputFileStream = `$ dotnet run
复制完成: 1048576 字节
源文件大小 = 1048576
目标文件大小 = 1048576
Position = 1028，偏移 1024 处内容 = 0123`

const codeTextStream = `using System;
using System.IO;
using System.Text;

string path = "app.log";

// StreamWriter：按字符写文件，UTF-8 且明确不写 BOM
using (var writer = new StreamWriter(
    path,
    append: false,
    encoding: new UTF8Encoding(encoderShouldEmitUTF8Identifier: false)))
{
    writer.WriteLine("2026-12-15 09:00:00 [INFO] 服务启动");
    writer.WriteLine("2026-12-15 09:00:02 [WARN] 缓存未命中");
    writer.WriteLine("2026-12-15 09:00:05 [ERROR] 数据库连接超时");
    writer.Flush();   // 把内部字符缓冲区刷到磁盘
}

// StreamReader：按行读，不把整个文件载入内存
int errorCount = 0;
using (var reader = new StreamReader(path, Encoding.UTF8))
{
    string? line;
    int lineNo = 0;
    while ((line = reader.ReadLine()) is not null)
    {
        lineNo++;
        if (line.Contains("[ERROR]"))
        {
            errorCount++;
            Console.WriteLine($"第 {lineNo} 行出错: {line}");
        }
    }
}

Console.WriteLine($"共统计 ERROR: {errorCount} 条");

// 等价写法：File.ReadLines 也是逐行枚举的
foreach (string l in File.ReadLines(path))
{
    if (l.Contains("[WARN]"))
        Console.WriteLine("发现 WARN: " + l);
}

File.Delete(path);`

const outputTextStream = `$ dotnet run
第 3 行出错: 2026-12-15 09:00:05 [ERROR] 数据库连接超时
共统计 ERROR: 1 条
发现 WARN: 2026-12-15 09:00:02 [WARN] 缓存未命中`

const codeCompressAsync = `using System;
using System.IO;
using System.IO.Compression;
using System.Linq;
using System.Text;

string plainPath = "data.txt";
string gzPath = "data.txt.gz";
string restoredPath = "data.restored.txt";

// 准备一段高度重复的文本：每行 53 字节 × 2000 行 + 3 字节 UTF-8 BOM = 106003 字节
string payload = string.Concat(
    Enumerable.Repeat("C# Stream 压缩实战 - 重复文本压缩率很高\\n", 2000));
await File.WriteAllTextAsync(plainPath, payload, Encoding.UTF8);

// 1. 压缩：FileStream -> GZipStream（装饰器）-> 写入
await using (FileStream source = new FileStream(
    plainPath, FileMode.Open, FileAccess.Read, FileShare.Read, 4096, useAsync: true))
await using (FileStream dest = new FileStream(
    gzPath, FileMode.Create, FileAccess.Write, FileShare.None, 4096, useAsync: true))
await using (var gzip = new GZipStream(dest, CompressionLevel.Optimal, leaveOpen: false))
{
    await source.CopyToAsync(gzip);
}

// 2. 解压：FileStream -> GZipStream（读取模式）-> 还原文件
await using (FileStream gzInput = new FileStream(gzPath, FileMode.Open, FileAccess.Read))
await using (var gunzip = new GZipStream(gzInput, CompressionMode.Decompress))
await using (FileStream output = new FileStream(restoredPath, FileMode.Create, FileAccess.Write))
{
    await gunzip.CopyToAsync(output);
}

long plainSize = new FileInfo(plainPath).Length;
long gzSize = new FileInfo(gzPath).Length;
string restored = await File.ReadAllTextAsync(restoredPath);

Console.WriteLine($"原始: {plainSize} 字节");
Console.WriteLine($"压缩后 < 原始: {gzSize < plainSize}");
Console.WriteLine($"还原一致: {restored == payload}");

File.Delete(plainPath);
File.Delete(gzPath);
File.Delete(restoredPath);`

const outputCompressAsync = `$ dotnet run
原始: 106003 字节
压缩后 < 原始: True
还原一致: True`

const codeCommonErrors = `using System;
using System.IO;

// ---------- 坑 1：忘记释放流 ----------
// FileStream 默认 FileShare.None：前一个流没 Dispose，再开同一文件就会失败
var leaked = new FileStream("leaked.bin", FileMode.Create);
leaked.Write(new byte[] { 1, 2, 3 });
try
{
    using var probe = new FileStream("leaked.bin", FileMode.Open, FileAccess.ReadWrite);
}
catch (IOException)
{
    Console.WriteLine("再次打开失败：leaked.bin 仍被占用");
}
leaked.Dispose();   // 真实代码应该用 using，别等 GC

// ✅ using 块：离开作用域自动 Dispose（编译成 try/finally）
using (var fs = new FileStream("data.bin", FileMode.Create))
{
    fs.Write(new byte[] { 1, 2, 3 });
}

// ---------- 坑 2：假设一次 Read 就能读满 ----------
using (var input = new FileStream("data.bin", FileMode.Open, FileAccess.Read))
{
    byte[] buf = new byte[8];
    int first = input.Read(buf, 0, buf.Length);   // 文件只有 3 字节，返回值是 3 不是 8
    Console.WriteLine($"第一次 Read 返回: {first} 字节");

    // ✅ 已知长度用 ReadExactly；长度未知就循环 Read 直到返回 0
    input.Position = 0;
    input.ReadExactly(buf, 0, 3);
    Console.WriteLine($"ReadExactly: {BitConverter.ToString(buf, 0, 3)}");
}

// ---------- 坑 3：把整个文件读进内存 ----------
File.WriteAllLines("huge.log", new[] { "line1", "line2", "line3" });
// ❌ byte[] all = File.ReadAllBytes("huge.log");   // 大文件会直接 OOM

// ✅ 逐行流式读取，内存里只保留当前行
using (var reader = new StreamReader("huge.log"))
{
    int lines = 0;
    while (reader.ReadLine() is not null) lines++;
    Console.WriteLine($"逐行读取到 {lines} 行");
}

File.Delete("leaked.bin");
File.Delete("data.bin");
File.Delete("huge.log");`

const outputCommonErrors = `$ dotnet run
再次打开失败：leaked.bin 仍被占用
第一次 Read 返回: 3 字节
ReadExactly: 01-02-03
逐行读取到 3 行`
</script>

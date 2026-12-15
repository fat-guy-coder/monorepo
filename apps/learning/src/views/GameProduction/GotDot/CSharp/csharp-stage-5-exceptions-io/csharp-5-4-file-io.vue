<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">📁 文件与目录操作</h1>
          <p class="text-sm text-slate-500 mt-1">Path · Directory · File · 文本读写 · FileStream 入门 · 编码与 BOM · 异常处理 · 日志与配置实战</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第4节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 全景 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          System.IO 全景：这一节的地图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 管住了资源释放。这一节进入最经典的文件 IO 场景：<strong>读写文件、遍历目录、处理路径</strong>。.NET 把能力分在几个类里，先建立地图，后面逐个击破：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型成员</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Path</td>
                <td class="px-4 py-2 border border-slate-200">纯字符串层面的路径运算，不碰磁盘</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Combine / GetFileName / GetExtension / GetTempPath</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">File</td>
                <td class="px-4 py-2 border border-slate-200">静态方法，一步完成文件读写 / 复制 / 删除</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">ReadAllText / WriteAllText / Copy / Move / Delete / Exists</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">FileInfo</td>
                <td class="px-4 py-2 border border-slate-200">面向对象的单个文件对象，带元数据</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Name / Length / Extension / Delete / CopyTo / MoveTo</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Directory</td>
                <td class="px-4 py-2 border border-slate-200">静态方法，创建 / 枚举 / 删除目录</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">CreateDirectory / GetFiles / GetDirectories / Delete</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">DirectoryInfo</td>
                <td class="px-4 py-2 border border-slate-200">面向对象的目录对象</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Exists / Create / GetFiles / GetDirectories / Parent</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">FileStream</td>
                <td class="px-4 py-2 border border-slate-200">字节级的文件流，支持定位与分块读写</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Read / Write / Seek / Position / Length</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">StreamReader / StreamWriter</td>
                <td class="px-4 py-2 border border-slate-200">把字节流按编码包装成文本读写器</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">ReadLine / ReadToEnd / WriteLine / Flush</td>
              </tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>静态类 vs Info 类</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Directory</code> 适合一次性操作；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileInfo</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DirectoryInfo</code> 适合围绕同一个对象做多步操作，还能读属性（大小、只读、时间）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>简单任务用 File 静态方法</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.ReadAllText</code> 内部已经 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 了流，你不需要自己管释放。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>大文件 / 流式处理用 FileStream</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllLines</code> 会把整个文件读进内存，GB 级文件要改用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.ReadLines</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StreamReader</code> 逐行读。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">System.IO</code> 就像 Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">path</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.promises</code> 合体：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Path</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">path.join / path.extname / path.dirname</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">File.WriteAllText</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.writeFileSync</code>（同步一步到位）；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">File.ReadLines</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">readline.createInterface</code>。浏览器里没有文件系统，所以前端平时很少碰这些；Node 写脚本 / CLI 工具时面对的正是同一套概念（句柄、流、编码、BOM、ENOENT）。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.ReadFile / os.WriteFile</code> 对应 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">File.ReadAllBytes / WriteAllBytes</code>；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.MkdirAll</code> 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Directory.CreateDirectory</code>（都会自动创建中间目录）；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">filepath.Join</code> 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Path.Combine</code>；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.TempDir()</code> 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Path.GetTempPath()</code>；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">bufio.Scanner</code> 逐行读 ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">File.ReadLines</code>。最大差别是错误处理：Go 每一步返回 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">(value, error)</code>，C# 用异常（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">FileNotFoundException</code> 等），但 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">File.Exists</code> 与 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.Stat</code> 一样都是「不抛异常式检查」。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          写后端服务时，日志与配置是文件 IO 的两大主角。Go 服务通常用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">log/slog</code> 输出到 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.Stdout</code> 或滚动文件，用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">encoding/json</code> 解析 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">config.json</code>；C# 一一对应：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">System.Text.Json.JsonSerializer</code> 读配置、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">File.AppendAllText</code> 追加日志。本节最后的实战就是把这两件事串起来。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>Path</strong> 像「地址书写规则」：只管把省 / 市 / 街道拼对、判断是不是以「/」开头，根本不去实地看房子在不在。<br/>
          <strong>File / Directory</strong> 像「快递员」：真的上门取件、送件、搬家、销户，地址不存在或者门锁着就会报错。<br/>
          <strong>FileStream</strong> 像「搬家货车」：不关心箱子里是书还是衣服，只按字节一车一车搬，还能指定从第几米开始搬。
          </p>
        </aside>
      </section>

      <!-- 2. Path -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Path 类：只在字符串层面处理路径
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path</code> 是纯静态工具类，<strong>不访问磁盘</strong>。它的全部工作就是操作路径字符串，而且会自动适配当前操作系统：Windows 用反斜杠、Linux/macOS 用正斜杠。
          最重要的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.Combine</code>——<strong>永远不要用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a + "/" + b</code> 拼路径</strong>，跨平台会出各种双斜杠和漏分隔符问题。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="pathCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="pathOutput" title="📟 Terminal（Windows 下运行）" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">输入 → 输出示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Combine</td><td class="px-4 py-2 border border-slate-200">拼接多段路径，自动补分隔符</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">("logs","app.log") → logs\app.log</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetFileName</td><td class="px-4 py-2 border border-slate-200">取最后一段文件名</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">logs\app.log → app.log</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetDirectoryName</td><td class="px-4 py-2 border border-slate-200">取所在目录</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">logs\app.log → logs</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetExtension</td><td class="px-4 py-2 border border-slate-200">取扩展名（带点）</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">app.log → .log</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetFileNameWithoutExtension</td><td class="px-4 py-2 border border-slate-200">取不带扩展名的文件名</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">app.log → app</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ChangeExtension</td><td class="px-4 py-2 border border-slate-200">换扩展名</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">app.log → app.bak</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetFullPath</td><td class="px-4 py-2 border border-slate-200">相对路径转绝对路径，并折叠 ..</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">logs/2026/../app.log → .../logs/app.log</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">IsPathRooted</td><td class="px-4 py-2 border border-slate-200">判断是否绝对路径（不以分隔符开头）</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">logs/app.log → False</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetTempPath</td><td class="px-4 py-2 border border-slate-200">系统临时目录</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">%TEMP%\ 或 /tmp/</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">GetRelativePath</td><td class="px-4 py-2 border border-slate-200">求相对某个基准目录的路径（.NET Core 2.0+）</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">(root, root/logs/a.log) → logs/a.log</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>输出示例里的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">logs\2026\12\app.log</code> 是 Windows 结果；在 Linux/macOS 上同一个 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Path.Combine</code> 会返回正斜杠。上面的示例代码用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Replace(Path.DirectorySeparatorChar, '/')</code> 统一成斜杠方便展示——写<strong>配置文件 / 日志 / 对外 API</strong> 时也建议统一存正斜杠，避免跨平台比对失败。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Path.Combine("C:/data", "/etc/passwd")</code> 这种「第二段以分隔符开头」的情况，<strong>不会像你想的那样拼成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">C:/data/etc/passwd</code></strong>，而是直接返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">/etc/passwd</code>（后段是绝对路径就覆盖前段）。如果路径来自用户输入，务必检查 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Path.GetFullPath</code> 后是否仍在允许目录内，防止路径穿越（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">../../</code>）。</p>
        </aside>
      </section>

      <!-- 3. 读写文本文件 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          读写文本文件：File 静态类
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最常见的文件操作就是对<strong>文本文件</strong>整读整写。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File</code> 提供了一组一步到位的方法，内部自动打开流、写入、关闭，<strong>自动带 using 语义</strong>，你不需要自己释放任何东西。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">行为</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存 / 适用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ReadAllText(path)</td><td class="px-4 py-2 border border-slate-200">整个文件读成一个 string；文件不存在抛 FileNotFoundException</td><td class="px-4 py-2 border border-slate-200">小文件；返回 string</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ReadAllLines(path)</td><td class="px-4 py-2 border border-slate-200">整个文件读成 string[]，自动去掉行尾换行符</td><td class="px-4 py-2 border border-slate-200">中小文件；返回数组</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ReadLines(path)</td><td class="px-4 py-2 border border-slate-200">返回 IEnumerable&lt;string&gt;，<strong>延迟逐行读取</strong>，可中途 break</td><td class="px-4 py-2 border border-slate-200">大文件 / 日志；一边读一边处理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">WriteAllText(path, text)</td><td class="px-4 py-2 border border-slate-200">覆盖写入；文件不存在则创建，父目录不存在抛异常</td><td class="px-4 py-2 border border-slate-200">生成配置文件 / 报告</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">WriteAllLines(path, lines)</td><td class="px-4 py-2 border border-slate-200">逐行覆盖写入，每行自动加换行</td><td class="px-4 py-2 border border-slate-200">CSV / 文本列表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">AppendAllText(path, text)</td><td class="px-4 py-2 border border-slate-200">追加到文件末尾；文件不存在则创建</td><td class="px-4 py-2 border border-slate-200">日志追加</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">AppendAllLines(path, lines)</td><td class="px-4 py-2 border border-slate-200">按行追加</td><td class="px-4 py-2 border border-slate-200">批量追加记录</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="textCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="textOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllLines</code> 像把整本电话簿<strong>复印一份带回桌上</strong>：翻查快，但电话簿很厚时桌面放不下（吃内存）。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">ReadLines</code> 像<strong>站在原书前一行一行翻</strong>：只占一页的空间，找到要找的人就能立刻走（break），但只能顺序读、不能回头。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>对几百 MB 甚至 GB 的日志文件调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">File.ReadAllText</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ReadAllLines</code> 会把<strong>整个文件一次性载入内存</strong>，极易 OOM。大文件要么用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">File.ReadLines</code> 逐行流式处理，要么用下一节的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">StreamReader</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">FileStream</code> 分块读写。另一个坑：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">WriteAllText</code> 是<strong>覆盖</strong>不是追加，写日志请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AppendAllText</code>。</p>
        </aside>
      </section>

      <!-- 4. 目录操作 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          目录操作：Directory 与 DirectoryInfo
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          目录操作的核心就四件事：<strong>创建、枚举、判断存在、删除</strong>。注意几个细节：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateDirectory</code> 会<strong>自动递归创建中间目录</strong>（相当于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">mkdir -p</code>），目录已存在时<strong>不报错</strong>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Delete</code> 默认只能删空目录，要删非空目录必须传 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">recursive: true</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="dirCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="dirOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>枚举模式</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetFiles(dir, "*.log")</code> 支持通配符（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*.json</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">app-*.log</code>）。注意 Windows 文件系统对扩展名通配有个历史怪癖：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*.txt</code> 会匹配到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.txt</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.txtx</code>？实际上 .NET 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*.txt</code> 有 3 字符扩展名怪癖（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*.txt</code> 也匹配 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.txtx</code>），需要精确匹配时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">*.log</code> 后按 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.GetExtension</code> 再过滤，或用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EnumerationOptions</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>SearchOption</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TopDirectoryOnly</code>（默认，只看当前层）vs <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AllDirectories</code>（递归子目录）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DirectoryInfo</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new DirectoryInfo(path)</code> 不会检查磁盘；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exists</code> 才真正去查。拿到对象后可反复 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetFiles()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parent</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Create()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>没有 Directory.Copy</strong>：.NET 没有内置的整目录复制，需要自己递归遍历 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Copy</code>（示例里写了一个，注意连子目录结构一起建）。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Directory.Delete(path)</code> 对<strong>非空目录</strong>会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IOException</code>；只有明确要清空整棵目录树时才传 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">recursive: true</code>，而且<strong>路径一定要先校验</strong>——传错变量可能把数据目录整个删掉。另外 File/Directory 枚举的顺序<strong>不保证</strong>稳定，需要按序输出时自己 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Array.Sort</code>。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Node 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.mkdirSync(path, { recursive: true })</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Directory.CreateDirectory</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.readdirSync</code> 只返回名字，要 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">withFileTypes</code> 才知道是文件还是目录——而 C# 直接拆成 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetFiles</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetDirectories</code> 两个方法，返回完整路径。删非空目录 Node 4.12 起 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">{ recursive: true }</code> 对应 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">recursive: true</code>，命名都一样。
          </p>
        </aside>
      </section>

      <!-- 5. File/FileInfo -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          文件操作：存在、复制、移动、删除、属性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          文本读写之外，文件本身还有生命周期操作：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exists</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Copy</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Move</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Delete</code>、只读属性。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileInfo</code> 则额外提供 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Length</code>（字节数）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsReadOnly</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreationTime</code> 等元数据。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="fileCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="fileOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>File.Copy(src, dest, overwrite)</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">overwrite</code> 默认 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">false</code>，目标已存在会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOException</code>。要覆盖就显式写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">overwrite: true</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>File.Move(src, dest)</strong>：同一磁盘上是改名（O(1)），跨磁盘是「复制 + 删除」；目标已存在默认抛异常，.NET Core 3.0+ 可用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Move(src, dest, overwrite: true)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>File.Delete</strong>：文件不存在<strong>不抛异常</strong>（幂等）；但 Windows 上目标只读会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UnauthorizedAccessException</code>，需先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.SetAttributes(path, FileAttributes.Normal)</code>。删除是立即从目录项移除，不经过回收站。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>FileInfo 缓存</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Length</code> 等属性是创建 / 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Refresh()</code> 时缓存的值，文件被外部修改后要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Refresh()</code> 才会更新。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">File.Exists</code> 检查的是「调用那一瞬间」的状态，存在 <strong>TOCTOU（检查后、使用前文件被删）</strong> 竞态。所以它不是安全保证，异常处理仍是必须的：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">if (File.Exists(p)) File.ReadAllText(p)</code> 只是减少常见异常，真正的兜底还是 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">try/catch</code>。反过来，想「原子创建，存在就失败」用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">FileMode.CreateNew</code> 或 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">File.WriteAllText</code> 不适用时用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">File.Open(path, FileMode.CreateNew)</code>。</p>
        </aside>
      </section>

      <!-- 6. 编码 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          编码：UTF-8 与 BOM
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          文本文件在磁盘上其实是<strong>字节</strong>。把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> 写成字节叫<strong>编码</strong>，反过来叫<strong>解码</strong>。现代 .NET 的默认编码是 <strong>UTF-8 无 BOM</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.WriteAllText(path, text)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AppendAllText</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllText</code> 的<strong>无编码参数重载</strong>：UTF-8，写入不带 BOM。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>BOM（Byte Order Mark）</strong>是文件开头 3 个字节 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EF BB BF</code>，用来告诉读工具「这是 UTF-8」。Windows 记事本旧版本喜欢加，Linux/Unix 生态和 JSON 规范<strong>不推荐</strong>加。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>想显式控制 BOM：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new UTF8Encoding(encoderShouldEmitUTF8Identifier: false)</code>（无 BOM）或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">true</code>（带 BOM）。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Encoding.UTF8</code> 这个静态实例自身是带 BOM 的，传给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StreamWriter</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.WriteAllText</code> 的编码参数时会写出 BOM；读取时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StreamReader</code> 默认会自动识别并剥离 BOM。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="encodingCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="encodingOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Encoding.UTF8</code> 写出来的 <strong>JSON / CSV 会带 BOM</strong>，某些严格解析器（比如按字节比较首字符的脚本、Node 的某些 JSON.parse 场景）会把 BOM 当成非法字符。写 JSON 配置、API 交换文件时优先用<strong>无参重载</strong>（默认无 BOM）或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new UTF8Encoding(false)</code>。另一个坑：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Encoding.ASCII</code> 会把中文全变成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">?</code>，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Encoding.Default</code> 在 .NET Core 起固定是 UTF-8（不再是系统代码页），涉及 GBK 文件要显式注册 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CodePagesEncodingProvider</code>。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          编码就像约定「中文用拼音还是五笔记录」：双方约定不同，读出来就是乱码。<br/>
          BOM 像信封最外面贴的一张「本信为 UTF-8」的小标签：读的人看到标签就知道怎么解码；但对不需要标签的机器分拣系统来说，这张贴纸反而是多出来的杂物（多 3 个字节）。
          </p>
        </aside>
      </section>

      <!-- 7. FileStream -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          FileStream 简介：字节级的文件流
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File</code> 的静态方法适合「整读整写」；当你需要<strong>随机定位</strong>、<strong>分块读写</strong>、<strong>精细控制打开模式与共享权限</strong>时，就要直接操作 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileStream</code>。
          它实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code>，必须用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 包住（正好复习上一节）。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FileMode</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">文件存在时</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">文件不存在时</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Create</td><td class="px-4 py-2 border border-slate-200">覆盖清空</td><td class="px-4 py-2 border border-slate-200">创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">CreateNew</td><td class="px-4 py-2 border border-slate-200">抛 IOException</td><td class="px-4 py-2 border border-slate-200">创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Open</td><td class="px-4 py-2 border border-slate-200">打开</td><td class="px-4 py-2 border border-slate-200">抛 FileNotFoundException</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">OpenOrCreate</td><td class="px-4 py-2 border border-slate-200">打开（不清空）</td><td class="px-4 py-2 border border-slate-200">创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Append</td><td class="px-4 py-2 border border-slate-200">定位到末尾追加</td><td class="px-4 py-2 border border-slate-200">创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Truncate</td><td class="px-4 py-2 border border-slate-200">截断为 0 字节</td><td class="px-4 py-2 border border-slate-200">抛 FileNotFoundException</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          另外两个参数：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileAccess</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Read</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Write</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadWrite</code>）和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileShare</code>（其他进程能怎么共享打开：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">None</code> 独占 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Read</code> 允许别人读 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadWrite</code>）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="streamCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="streamOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">FileStream</code> ≈ Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.createReadStream / createWriteStream</code> 背后的文件描述符（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.open</code> 拿到的 fd）：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Seek / Position</code> 像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.read(fd, buffer, offset, length, position)</code> 里的 position 参数；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">StreamWriter</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">readline / iconv-lite</code> 把字节按编码解成字符。浏览器里对应的抽象是 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Blob.stream()</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">TextDecoderStream</code>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">FileStream</code> ≈ Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*os.File</code>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Seek</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">f.Seek(offset, io.SeekStart)</code>，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Read / Write</code> ≈ <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Reader / io.Writer</code>。C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">StreamWriter / StreamReader</code> 对应 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">bufio.Writer / bufio.Scanner</code>。Go 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer f.Close()</code> 保证关闭，C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">using</code>；两边都提醒：<strong>写完后要 Flush 或关闭，缓冲里没刷出去的数据会丢</strong>。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>日常业务首选 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">File.ReadAllText / WriteAllText</code>（简单、内部已释放）；<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">StreamReader / StreamWriter</code> 用于大文件逐行处理；只有需要<strong>按字节随机读写</strong>（二进制格式、断点续传、索引文件）时才直接上 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">FileStream</code>。下一节会系统展开 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Stream</code>、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">MemoryStream</code>、缓冲区与异步流。</p>
        </aside>
      </section>

      <!-- 8. 异常处理 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          异常处理：文件占用、无权限、路径不存在
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          文件 IO 是「和外部世界打交道」，失败是常态：文件可能不存在、被别人占用、没权限、磁盘满了、父目录不存在。.NET 的规则是<strong>出错就抛异常</strong>，除非你提前用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exists</code> 判断。先认清常见的异常类型：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异常</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型触发</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">应对</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">FileNotFoundException</td><td class="px-4 py-2 border border-slate-200">读一个不存在的文件</td><td class="px-4 py-2 border border-slate-200">先 Exists 判断，或捕获后给默认值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">DirectoryNotFoundException</td><td class="px-4 py-2 border border-slate-200">写文件但父目录不存在</td><td class="px-4 py-2 border border-slate-200">写前 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Directory.CreateDirectory</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">IOException</td><td class="px-4 py-2 border border-slate-200">文件被占用、磁盘满、共享冲突</td><td class="px-4 py-2 border border-slate-200">重试（退避）或提示用户关闭文件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">UnauthorizedAccessException</td><td class="px-4 py-2 border border-slate-200">无权限、目标是目录、只读文件删除</td><td class="px-4 py-2 border border-slate-200">检查路径与权限，别盲重试</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">PathTooLongException</td><td class="px-4 py-2 border border-slate-200">Windows 路径过长（> 260 字符旧限制等）</td><td class="px-4 py-2 border border-slate-200">缩短目录层级或用长路径支持</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ArgumentException / NotSupportedException</td><td class="px-4 py-2 border border-slate-200">路径含非法字符 / 格式不支持</td><td class="px-4 py-2 border border-slate-200">校验并清理用户输入</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="errorOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用异常过滤 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code></strong> 只捕获想处理的异常：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (IOException ex) when (ex.HResult == ...)</code>，比笼统 catch 更安全。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要用异常做正常流程</strong>：用户还没配置过文件是<strong>预期状态</strong>，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Exists</code> 判断后走默认配置，比等抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileNotFoundException</code> 再 catch 清晰。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>文件占用是暂时性故障</strong>：另一个进程（或 Windows 上的杀毒软件、索引服务）短暂锁文件很常见。自动重试 2~3 次、每次等几百毫秒（指数退避）比立刻失败更稳。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常要带上下文</strong>：重新抛出时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw new AppException($"读取配置 {path} 失败", ex)</code> 保留内部异常（inner exception），别只 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw ex</code>。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          文件被占用就像<strong>自习室里有人把书摊在桌上占座</strong>：你推门进去发现位置被占（IOException），不能直接把人书扔了，要么等对方收拾东西（重试），要么换个位置。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">FileShare.Read</code> 相当于约定「我可以借给你在旁边看，但别改上面的字」——打开方式的约定决定了冲突时是报错还是允许并发。
          </p>
        </aside>
      </section>

      <!-- 9. 临时文件 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          临时文件：Path.GetTempPath 与 GetTempFileName
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          导出报表、上传大文件落盘、编译中间产物……都需要<strong>临时文件</strong>。不要自己硬编码 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">C:\temp</code>（可能不存在或没权限），用系统 API：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.GetTempPath()</code>：返回系统临时目录（Windows 是用户 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">%TEMP%</code>，Linux 通常是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/tmp</code>），以分隔符结尾。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.GetTempFileName()</code>：在临时目录<strong>创建一个空的唯一文件</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">tmpXXXX.tmp</code>）并返回完整路径。注意：Windows 上它最多创建 65535 个后可能抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOException</code>，且会立即落盘建文件。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>只想要路径不建文件</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.Combine(Path.GetTempPath(), Path.GetRandomFileName())</code>（返回随机名但不创建）或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Guid.NewGuid().ToString("N")</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用完要删</strong>：临时文件不会自动消失。用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/finally</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 包一个「退出时删除」的类；.NET 7+ 还可以用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileOptions.DeleteOnClose</code> 让流一关就自动删。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="tempCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="tempOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>临时文件遵循三条：① 放系统临时目录，别放程序目录（可能只读）或当前工作目录（不可控）；② 文件名带随机部分（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">GetRandomFileName()</code> / GUID），避免并发冲突；③ <strong>用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> 或 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 边界保证清理</strong>，哪怕中途异常也不留垃圾。需要「关流即删」时用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">new FileStream(path, new FileStreamOptions { Mode = FileMode.Create, Options = FileOptions.DeleteOnClose })</code>。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 创建临时文件用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.CreateTemp("", "upload-*.tmp")</code>（相当于 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">GetTempFileName</code>，但支持前缀模式），删掉用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer os.Remove(path)</code>。后端上传大文件时常见的模式是「先写临时文件，校验通过后 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.Rename</code> 到正式路径」——原子替换，避免半成品被读到；.NET 里同样可以用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">File.Move(temp, final, overwrite: true)</code> 实现。
          </p>
        </aside>
      </section>

      <!-- 10. 实战 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          实战：日志文件与配置文件（JSON）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本节知识串成一个真实的小服务骨架：启动时<strong>读取或生成 JSON 配置</strong>，运行时<strong>按天追加日志</strong>，结束时<strong>按保留天数清理旧日志</strong>。用到的点：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.Combine</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Exists</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteAllText / ReadAllText / AppendAllText</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Directory.GetFiles</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Text.Json</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="appCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="appOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">首次运行生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">settings.json</code>：</p>
        <div class="mb-4">
          <Code language="json" :code="configJson" title="settings.json" />
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写日志 / 存配置时记住几点：① <strong>日志用追加</strong>（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">AppendAllText</code>）并带时间戳，方便排查；② 写文件前<strong>确保父目录存在</strong>（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">Directory.CreateDirectory</code> 幂等）；③ 配置读取失败要有<strong>降级默认值</strong>，别让服务起不来；④ 配置/JSON 用<strong>无 BOM UTF-8</strong>；⑤ 多进程并发写同一日志时 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">AppendAllText</code> 每次打开关闭也存在竞争，生产环境优先用成熟的日志库（如 Serilog / NLog）或独立日志收集。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>上面的示例在<strong>单进程低并发</strong>下运行良好，但不能直接当生产日志库：多个实例同时 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AppendAllText</code> 同一文件时，Windows 上可能撞上文件占用（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IOException</code>），或者两行日志交错。生产做法：日志走单写入者（队列 / 后台线程）或第三方日志框架，文件滚动、缓冲、并发都由框架处理。</p>
        </aside>
      </section>

      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误速查
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>字符串拼路径</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"logs" + "/" + name</code>，换成 Windows 或出现多余斜杠就出问题。统一用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.Combine</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>直接写不存在的目录</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.WriteAllText("logs/app.log", ...)</code> 在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">logs/</code> 不存在时抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DirectoryNotFoundException</code>。写之前先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Directory.CreateDirectory(Path.GetDirectoryName(path)!)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ReadAllLines 读大文件</strong>：内存爆掉；改用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.ReadLines</code> 流式读取。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>WriteAllText 当追加用</strong>：每次运行都覆盖掉旧日志；追加用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AppendAllText / AppendAllLines</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>FileStream 忘记 using</strong>：文件一直被占用，别的进程删不掉 / 写不进；回到上一节的规则——凡是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 一律 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘记处理 IOException</strong>：用户开着 Excel 占用 CSV，程序直接崩溃；给文件操作加异常处理或重试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>依赖 Delete 抛异常判断存在</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Delete</code> 对不存在文件不报错，别用它判断文件是否存在；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Exists</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>路径来自用户输入不做校验</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.Combine(baseDir, userInput)</code> 可能被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">..</code> 或绝对路径逃逸；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.GetFullPath</code> 归一化后检查是否仍以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">baseDir</code> 开头。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>写文件后不 Flush 就以为落盘</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StreamWriter</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileStream</code> 有缓冲，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 结束时的 Dispose 会 Flush；自己长期持有的写入器要在关键节点手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Flush()</code>（例如请求结束时）。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要写死盘符或相对路径<strong>推断</strong>运行目录：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">"data/config.json"</code> 相对的是<strong>当前工作目录</strong>，IDE 里运行和双击 exe 运行时往往不是同一个目录。需要定位程序所在目录用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AppContext.BaseDirectory</code>；需要用户可写数据目录，用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData)</code> 再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Path.Combine</code> 应用名。</p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Path</strong> 只算字符串：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Combine / GetFileName / GetExtension / GetFullPath / GetTempPath</code>，跨平台不要手拼斜杠。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>File 静态类</strong>一步完成读写：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllText / ReadAllLines / ReadLines / WriteAllText / AppendAllText</code>，内部已自动释放，大文件用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadLines</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Directory / DirectoryInfo</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CreateDirectory</code> 自动建父目录；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Delete</code> 删非空目录要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">recursive: true</code>；枚举结果顺序不保证。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>File / FileInfo</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exists / Copy(overwrite) / Move / Delete</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileInfo</code> 带大小、扩展名、只读等元数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>编码</strong>：默认 UTF-8 无 BOM；显式 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Encoding.UTF8</code> 会带 BOM（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EF BB BF</code>）；JSON/配置建议无 BOM。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>FileStream</strong> 是字节级流：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileMode / FileAccess / FileShare</code> 控制打开行为，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Seek / Position / Length</code> 用于定位，必须 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileNotFoundException / DirectoryNotFoundException / IOException / UnauthorizedAccessException</code> 各有触发场景；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">File.Exists</code> 避免预期内异常，用 try/catch + 重试处理占用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>临时文件</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Path.GetTempPath()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetTempFileName()</code> + finally 清理，或用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileOptions.DeleteOnClose</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类比记忆</strong>：Node ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">fs / path</code>；Go ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">os.ReadFile / os.MkdirAll / filepath.Join / defer Close()</code>。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节我们继续深入文件 IO 的底层抽象：<strong>Stream 与内存流</strong>——理解 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stream</code> 统一读写模型后，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileStream</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MemoryStream</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NetworkStream</code>、压缩流就可以一套代码通吃。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-5-3-using-disposable'" text="← 上一节：using 与 IDisposable" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-5-5-streams'" text="下一节：Stream 与内存流 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "System.IO 全景" },
  { id: "sec-2", name: "Path 类" },
  { id: "sec-3", name: "读写文本文件" },
  { id: "sec-4", name: "Directory 与 DirectoryInfo" },
  { id: "sec-5", name: "File 与 FileInfo" },
  { id: "sec-6", name: "编码：UTF-8 与 BOM" },
  { id: "sec-7", name: "FileStream 简介" },
  { id: "sec-8", name: "异常处理" },
  { id: "sec-9", name: "临时文件" },
  { id: "sec-10", name: "实战：日志与配置" },
  { id: "sec-11", name: "常见错误速查" },
  { id: "sec-12", name: "小结" },
]

const pathCode = `using System;
using System.IO;

var full = Path.Combine("logs", "2026", "12", "app.log");

// 展示用：统一把系统分隔符换成 /（输出跨平台一致）
string Show(string p) => p.Replace(Path.DirectorySeparatorChar, '/');

Console.WriteLine("Combine: " + Show(full));
Console.WriteLine("GetFileName: " + Path.GetFileName(full));
Console.WriteLine("GetDirectoryName: " + Show(Path.GetDirectoryName(full)!));
Console.WriteLine("GetExtension: " + Path.GetExtension(full));
Console.WriteLine("GetFileNameWithoutExtension: " + Path.GetFileNameWithoutExtension(full));
Console.WriteLine("ChangeExtension: " + Show(Path.ChangeExtension(full, ".bak")));
Console.WriteLine("HasExtension: " + Path.HasExtension(full));
Console.WriteLine("IsPathRooted(logs/app.log): " + Path.IsPathRooted("logs/app.log"));
Console.WriteLine("IsPathRooted(GetFullPath): " + Path.IsPathRooted(Path.GetFullPath("logs/app.log")));
Console.WriteLine("GetTempPath 非空: " + (Path.GetTempPath().Length > 0));
Console.WriteLine("DirectorySeparatorChar == '/': " + (Path.DirectorySeparatorChar == '/'));

// 两种分隔符都能识别
Console.WriteLine("GetFileName(a/b/c.txt): " + Path.GetFileName("a/b/c.txt"));

// GetFullPath 会把 .. 折叠掉
string normalized = Show(Path.GetFullPath("logs/2026/../app.log"));
Console.WriteLine("GetFullPath 折叠 .. 后以 logs/app.log 结尾: " + normalized.EndsWith("logs/app.log"));`

const pathOutput = `$ dotnet run
Combine: logs/2026/12/app.log
GetFileName: app.log
GetDirectoryName: logs/2026/12
GetExtension: .log
GetFileNameWithoutExtension: app
ChangeExtension: logs/2026/12/app.bak
HasExtension: True
IsPathRooted(logs/app.log): False
IsPathRooted(GetFullPath): True
GetTempPath 非空: True
DirectorySeparatorChar == '/': False
GetFileName(a/b/c.txt): c.txt
GetFullPath 折叠 .. 后以 logs/app.log 结尾: True`

const textCode = `using System;
using System.IO;

string dir = Path.Combine(".", "fileio-demo");
Directory.CreateDirectory(dir);
string notesPath = Path.Combine(dir, "notes.txt");

// 覆盖写入（UTF-8 无 BOM）
File.WriteAllText(notesPath, "第一行\\n第二行\\n");

// 追加：字符串 / 多行（AppendAllLines 用 Environment.NewLine 换行，Windows 下是 CRLF）
File.AppendAllText(notesPath, "第三行\\n");
File.AppendAllLines(notesPath, new[] { "第四行", "第五行" });

// 一次性全读
Console.WriteLine("--- ReadAllText ---");
string all = File.ReadAllText(notesPath);
Console.Write(all);

// 一次性按行读
Console.WriteLine("--- ReadAllLines ---");
string[] lines = File.ReadAllLines(notesPath);
for (int i = 0; i < lines.Length; i++)
    Console.WriteLine($"[{i}] {lines[i]}");

// 流式逐行读：适合大文件，可提前 break
Console.WriteLine("--- ReadLines (延迟读取) ---");
foreach (string line in File.ReadLines(notesPath))
{
    if (line.Contains("第四"))
        Console.WriteLine("命中: " + line);
}

Console.WriteLine($"文件存在: {File.Exists(notesPath)}，大小: {new FileInfo(notesPath).Length} 字节");
File.Delete(notesPath);
Console.WriteLine($"删除后存在: {File.Exists(notesPath)}");`

const textOutput = `$ dotnet run
--- ReadAllText ---
第一行
第二行
第三行
第四行
第五行
--- ReadAllLines ---
[0] 第一行
[1] 第二行
[2] 第三行
[3] 第四行
[4] 第五行
--- ReadLines (延迟读取) ---
命中: 第四行
文件存在: True，大小: 52 字节
删除后存在: False

# 注：前 3 行用单字节 LF（每行 3 个汉字 9 字节 + 1 = 10）；
# AppendAllLines 在 Windows 下写 CRLF（每行 9 + 2 = 11），故 10 + 10 + 10 + 11 + 11 = 52。
# Linux/macOS 下换行统一为 LF，结果为 50 字节。`

const dirCode = `using System;
using System.IO;

string root = Path.Combine(".", "fileio-demo-dir");
if (Directory.Exists(root))
    Directory.Delete(root, recursive: true);   // 先清场，保证可重复运行

// CreateDirectory 自动递归创建中间目录，已存在也不报错
Directory.CreateDirectory(Path.Combine(root, "logs", "2026"));
Directory.CreateDirectory(Path.Combine(root, "backup"));

File.WriteAllText(Path.Combine(root, "logs", "2026", "a.log"), "log-a");
File.WriteAllText(Path.Combine(root, "logs", "2026", "b.log"), "log-b");
File.WriteAllText(Path.Combine(root, "readme.md"), "# demo");

Console.WriteLine("--- GetDirectories (顶层目录名) ---");
string[] dirs = Directory.GetDirectories(root);
Array.Sort(dirs);   // 枚举顺序不保证，排序便于展示
foreach (string d in dirs)
    Console.WriteLine("  " + Path.GetFileName(d));

Console.WriteLine("--- GetFiles (递归只找 .log，按名排序) ---");
string[] logs = Directory.GetFiles(root, "*.log", SearchOption.AllDirectories);
Array.Sort(logs);
foreach (string f in logs)
    Console.WriteLine("  " + Path.GetRelativePath(root, f).Replace(Path.DirectorySeparatorChar, '/'));

// DirectoryInfo：面向对象的目录视图
var info = new DirectoryInfo(root);
Console.WriteLine($"目录名: {info.Name}，存在: {info.Exists}");

// 递归统计所有文件大小（FileInfo.Length 为字节数）
long total = 0;
foreach (FileInfo file in info.GetFiles("*", SearchOption.AllDirectories))
    total += file.Length;
Console.WriteLine($"递归文件总大小: {total} 字节");

// .NET 没有 Directory.Copy：手写递归复制（保持目录结构）
foreach (string src in Directory.GetFiles(root, "*", SearchOption.AllDirectories))
{
    string rel = Path.GetRelativePath(root, src);
    string dest = Path.Combine(root, "backup", rel);
    Directory.CreateDirectory(Path.GetDirectoryName(dest)!);
    File.Copy(src, dest, overwrite: true);
}
string backupDir = Path.Combine(root, "backup");
Console.WriteLine("备份后 backup 下文件数: " +
    Directory.GetFiles(backupDir, "*", SearchOption.AllDirectories).Length);`

const dirOutput = `$ dotnet run
--- GetDirectories (顶层目录名) ---
  backup
  logs
--- GetFiles (递归只找 .log，按名排序) ---
  logs/2026/a.log
  logs/2026/b.log
目录名: fileio-demo-dir，存在: True
递归文件总大小: 16 字节
备份后 backup 下文件数: 3`

const fileCode = `using System;
using System.IO;
using System.Text;

string dir = Path.Combine(".", "fileio-demo-meta");
Directory.CreateDirectory(dir);

string src = Path.Combine(dir, "report.csv");
File.WriteAllText(src, "id,name\\n1,Alice\\n2,Bob\\n");

// 元数据：FileInfo
var info = new FileInfo(src);
Console.WriteLine($"文件名: {info.Name}");
Console.WriteLine($"扩展名: {info.Extension}");
Console.WriteLine($"大小: {info.Length} 字节");
Console.WriteLine($"只读: {info.IsReadOnly}");

// 复制 -> 改名移动
string copy = Path.Combine(dir, "report_copy.csv");
File.Copy(src, copy, overwrite: true);
string moved = Path.Combine(dir, "archive.csv");
File.Move(copy, moved);   // 同目录改名（跨磁盘则是复制 + 删除）
Console.WriteLine($"复制后源仍在: {File.Exists(src)}，改名后原名还在: {File.Exists(copy)}");

// 只读属性：Windows 上只读文件直接 Delete 会抛 UnauthorizedAccessException
string ro = Path.Combine(dir, "readonly.txt");
File.WriteAllText(ro, "locked");
File.SetAttributes(ro, FileAttributes.ReadOnly);
Console.WriteLine($"只读属性: {File.GetAttributes(ro).HasFlag(FileAttributes.ReadOnly)}");
File.SetAttributes(ro, FileAttributes.Normal);
File.Delete(ro);

// 临时文件：GetTempFileName 会立刻创建空文件
string temp = Path.GetTempFileName();
File.WriteAllText(temp, "tmp");
Console.WriteLine($"临时文件存在: {File.Exists(temp)}，路径以 .tmp 结尾: {temp.EndsWith(".tmp")}");
File.Delete(temp);

// 编码对比：GetBytes 只把字符编成字节，不包含 BOM；
// BOM 是编码对象的 GetPreamble()（写文件时由 StreamWriter 自动放在最前面）
string text = "你好";
byte[] payload = new UTF8Encoding(encoderShouldEmitUTF8Identifier: false).GetBytes(text);
byte[] preamble = new UTF8Encoding(encoderShouldEmitUTF8Identifier: true).GetPreamble();
Console.WriteLine($"文本字节数: {payload.Length}，带 BOM 编码的前导字节数: {preamble.Length}");
Console.WriteLine($"BOM 字节: {preamble[0]:X2} {preamble[1]:X2} {preamble[2]:X2}");

Directory.Delete(dir, recursive: true);`

const fileOutput = `$ dotnet run
文件名: report.csv
扩展名: .csv
大小: 22 字节
只读: False
复制后源仍在: True，改名后原名还在: False
只读属性: True
临时文件存在: True，路径以 .tmp 结尾: True
文本字节数: 6，带 BOM 编码的前导字节数: 3
BOM 字节: EF BB BF`

const encodingCode = `using System;
using System.IO;
using System.Text;

string dir = Path.Combine(".", "fileio-demo-encoding");
Directory.CreateDirectory(dir);
string path = Path.Combine(dir, "bom.txt");

string content = "你好，世界";

// 1. 无参重载：UTF-8 无 BOM
File.WriteAllText(path, content);
byte[] bytes1 = File.ReadAllBytes(path);
Console.WriteLine($"WriteAllText 默认: {bytes1.Length} 字节，有 BOM: {HasBom(bytes1)}");

// 2. 显式传 Encoding.UTF8：带 BOM（EF BB BF）
File.WriteAllText(path, content, Encoding.UTF8);
byte[] bytes2 = File.ReadAllBytes(path);
Console.WriteLine($"传 Encoding.UTF8: {bytes2.Length} 字节，有 BOM: {HasBom(bytes2)}");

// 3. 显式无 BOM 的 UTF8Encoding
File.WriteAllText(path, content, new UTF8Encoding(encoderShouldEmitUTF8Identifier: false));
byte[] bytes3 = File.ReadAllBytes(path);
Console.WriteLine($"new UTF8Encoding(false): {bytes3.Length} 字节，有 BOM: {HasBom(bytes3)}");

// 4. 读取时 BOM 会被自动识别并剥离，string 内容一致
string readBack = File.ReadAllText(path);
Console.WriteLine($"读回内容: {readBack}，长度相同: {readBack == content}");

static bool HasBom(byte[] b) =>
    b.Length >= 3 && b[0] == 0xEF && b[1] == 0xBB && b[2] == 0xBF;

Directory.Delete(dir, recursive: true);`

const encodingOutput = `$ dotnet run
WriteAllText 默认: 15 字节，有 BOM: False
传 Encoding.UTF8: 18 字节，有 BOM: True
new UTF8Encoding(false): 15 字节，有 BOM: False
读回内容: 你好，世界，长度相同: True`

const streamCode = `using System;
using System.IO;
using System.Text;

string dir = Path.Combine(".", "fileio-demo-stream");
Directory.CreateDirectory(dir);
string path = Path.Combine(dir, "data.bin");

// FileStream：字节级读写 + 随机定位
using (var fs = new FileStream(path, FileMode.Create, FileAccess.ReadWrite, FileShare.None))
{
    byte[] payload = Encoding.UTF8.GetBytes("hello stream");
    fs.Write(payload, 0, payload.Length);

    // 回到开头，只读前 5 个字节
    fs.Seek(0, SeekOrigin.Begin);
    byte[] head = new byte[5];
    int read = fs.Read(head, 0, head.Length);
    Console.WriteLine($"写入 {payload.Length} 字节，读回 {read} 字节: {Encoding.UTF8.GetString(head)}");
    Console.WriteLine($"当前位置: {fs.Position}，总长度: {fs.Length}");
}   // 离开 using 自动 Flush + Close，文件锁释放

// 文本包装：StreamWriter / StreamReader（也要 using）
using (var writer = new StreamWriter(path, append: false, Encoding.UTF8))
{
    writer.WriteLine("第一行");
    writer.WriteLine("第二行");
}
using (var reader = new StreamReader(path, Encoding.UTF8))
{
    string? line;
    int no = 1;
    while ((line = reader.ReadLine()) != null)
        Console.WriteLine($"行{no++}: {line}");
}

Directory.Delete(dir, recursive: true);`

const streamOutput = `$ dotnet run
写入 12 字节，读回 5 字节: hello
当前位置: 5，总长度: 12
行1: 第一行
行2: 第二行`

const errorCode = `using System;
using System.IO;

string dir = Path.Combine(".", "fileio-demo-error");
Directory.CreateDirectory(dir);
string shared = Path.Combine(dir, "data.txt");
File.WriteAllText(shared, "hello");

// 1. 读不存在的文件 -> FileNotFoundException
try
{
    File.ReadAllText(Path.Combine(dir, "missing.txt"));
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"FileNotFoundException: 找不到 {Path.GetFileName(ex.FileName ?? "")}");
}

// 2. 把目录当文件读 -> UnauthorizedAccessException（Windows）
try
{
    File.ReadAllText(dir);
}
catch (Exception ex) when (ex is UnauthorizedAccessException or IOException)
{
    Console.WriteLine("读目录失败: " + ex.GetType().Name);
}

// 3. 文件被独占占用 -> IOException（同进程也会触发）
using (var hold = new FileStream(shared, FileMode.Open, FileAccess.ReadWrite, FileShare.None))
{
    try
    {
        File.ReadAllText(shared);
    }
    catch (IOException ex)
    {
        Console.WriteLine("文件被占用: " + ex.GetType().Name);
    }
}   // 离开 using 释放锁

// 4. 写入不存在的父目录 -> DirectoryNotFoundException（IOException 子类）
try
{
    File.WriteAllText(Path.Combine(dir, "no-such-dir", "a.txt"), "x");
}
catch (DirectoryNotFoundException)
{
    Console.WriteLine("DirectoryNotFoundException: 父目录不存在");
}

// 5. 防御式写法：预期内的情况先判断，不走异常流程
string optional = Path.Combine(dir, "missing.txt");
if (File.Exists(optional))
    Console.WriteLine(File.ReadAllText(optional));
else
    Console.WriteLine("目标不存在，跳过（避免异常控制流）");

Directory.Delete(dir, recursive: true);`

const errorOutput = `$ dotnet run
FileNotFoundException: 找不到 missing.txt
读目录失败: UnauthorizedAccessException
文件被占用: IOException
DirectoryNotFoundException: 父目录不存在
目标不存在，跳过（避免异常控制流）`

const tempCode = `using System;
using System.IO;

// 1. GetTempFileName：创建并返回唯一空文件
string tempFile = Path.GetTempFileName();
try
{
    File.WriteAllText(tempFile, "upload payload");
    Console.WriteLine($"临时文件扩展名: {Path.GetExtension(tempFile)}，大小: {new FileInfo(tempFile).Length} 字节");
}
finally
{
    // 无论成功失败都清理（Delete 对已删除文件不抛异常）
    if (File.Exists(tempFile)) File.Delete(tempFile);
}
Console.WriteLine($"清理后存在: {File.Exists(tempFile)}");

// 2. 只要随机路径不提前建文件（避免提前占位）
string randomPath = Path.Combine(Path.GetTempPath(), Path.GetRandomFileName());
Console.WriteLine($"随机路径有扩展名: {Path.HasExtension(randomPath)}");
Console.WriteLine($"随机路径在临时目录下: {randomPath.StartsWith(Path.GetTempPath())}");

// 3. .NET 7+：DeleteOnClose —— 流关闭时自动删除
string autoPath = Path.Combine(Path.GetTempPath(), "auto-" + Guid.NewGuid().ToString("N") + ".tmp");
var options = new FileStreamOptions
{
    Mode = FileMode.CreateNew,
    Access = FileAccess.Write,
    Share = FileShare.None,
    Options = FileOptions.DeleteOnClose,
};
using (var fs = new FileStream(autoPath, options))
{
    byte[] data = System.Text.Encoding.UTF8.GetBytes("bye");
    fs.Write(data, 0, data.Length);
    Console.WriteLine($"流打开期间文件存在: {File.Exists(autoPath)}");
}
Console.WriteLine($"流关闭后自动删除，存在: {File.Exists(autoPath)}");`

const tempOutput = `$ dotnet run
临时文件扩展名: .tmp，大小: 14 字节
清理后存在: False
随机路径有扩展名: True
随机路径在临时目录下: True
流打开期间文件存在: True
流关闭后自动删除，存在: False`

const appCode = `using System;
using System.IO;
using System.Text.Json;

string root = Path.Combine(".", "fileio-demo-app");
Directory.CreateDirectory(root);

string configPath = Path.Combine(root, "settings.json");
string logPath = Path.Combine(root, "app.log");

// 1. 读取或创建配置（JSON）
AppConfig config;
if (File.Exists(configPath))
{
    string json = File.ReadAllText(configPath);
    config = JsonSerializer.Deserialize<AppConfig>(json)!;
    Console.WriteLine("已加载现有配置");
}
else
{
    config = new AppConfig("Debug", 3);
    string json = JsonSerializer.Serialize(config, new JsonSerializerOptions { WriteIndented = true });
    File.WriteAllText(configPath, json);   // 默认 UTF-8 无 BOM
    Console.WriteLine("首次运行：已生成默认配置");
}

// 2. 追加日志：按天切分文件，带时间戳
string dateStamp = DateTime.Now.ToString("yyyy-MM-dd");
string dailyLog = Path.Combine(root, $"app-{dateStamp}.log");
string line = $"[{DateTime.Now:HH:mm:ss}] [{config.Level}] 服务启动，保留天数={config.RetentionDays}"
    + Environment.NewLine;
File.AppendAllText(dailyLog, line);

Console.WriteLine("配置级别: " + config.Level);
Console.WriteLine("日志文件已写入: " + Path.GetFileName(dailyLog));
Console.WriteLine("--- 日志内容 ---");
Console.Write(File.ReadAllText(dailyLog));

// 3. 清理过期日志：文件名 app-yyyy-MM-dd.log，保留最近 N 天
DateTime cutoff = DateTime.Today.AddDays(-config.RetentionDays);
int removed = 0;
foreach (string file in Directory.GetFiles(root, "app-*.log"))
{
    string stem = Path.GetFileNameWithoutExtension(file);   // 形如 app-2026-12-15
    if (stem.Length == 14 && DateTime.TryParse(stem[3..], out DateTime day) && day < cutoff)
    {
        File.Delete(file);
        removed++;
    }
}
Console.WriteLine($"清理过期日志: {removed} 个");

// 演示结束，清理临时演示目录
Directory.Delete(root, recursive: true);

record AppConfig(string Level, int RetentionDays);`

const appOutput = `$ dotnet run
首次运行：已生成默认配置
配置级别: Debug
日志文件已写入: app-2026-12-15.log
--- 日志内容 ---
[10:30:12] [Debug] 服务启动，保留天数=3
清理过期日志: 0 个`

const configJson = `{
  "Level": "Debug",
  "RetentionDays": 3
}`
</script>

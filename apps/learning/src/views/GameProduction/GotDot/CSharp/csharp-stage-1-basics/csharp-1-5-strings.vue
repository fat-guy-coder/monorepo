<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🔤 字符串与插值</h1>
          <p class="text-sm text-slate-500 mt-1">string 不可变性、插值/verbatim/原始字面量、常用方法、比较与 StringBuilder</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第5节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概述 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么字符串值得单独学一节
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在后端开发里，字符串几乎无处不在：HTTP 请求路径、JSON 报文、SQL 语句、日志、用户输入。
          C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code>
          看起来和 JS 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> 很像，
          但底层设计有本质差别：它是<strong>不可变的 UTF-16 字符序列</strong>，比较默认区分大小写，拼接有性能陷阱，还要处理区域（Culture）与编码问题。
          这一节把这些差异一次讲透。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# string</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JS string</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">可变性</td><td class="px-4 py-2 border border-slate-200">不可变（每次操作产生新对象）</td><td class="px-4 py-2 border border-slate-200">不可变（原始值）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">内部编码</td><td class="px-4 py-2 border border-slate-200">UTF-16（char = 1 个码元）</td><td class="px-4 py-2 border border-slate-200">UTF-16（引擎实现）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">比较运算符</td><td class="px-4 py-2 border border-slate-200">== 逐字符 Ordinal，区分大小写</td><td class="px-4 py-2 border border-slate-200">== 区分大小写</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">模板拼接</td><td class="px-4 py-2 border border-slate-200">$"..." 插值字符串</td><td class="px-4 py-2 border border-slate-200">`${...}` 模板字面量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">大量拼接</td><td class="px-4 py-2 border border-slate-200">用 StringBuilder</td><td class="px-4 py-2 border border-slate-200">用数组 join 或引擎优化</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            C# 的 string 就像<strong>刻好字的石碑</strong>——你不能在石碑上刮掉一个字再写新的，只能重新刻一块新碑（分配新字符串）。
            而 <code>StringBuilder</code> 像一块<strong>可擦写的白板</strong>，写满一段再整体复印（ToString）成石碑。
          </p>
        </aside>
      </section>

      <!-- 2. 不可变性 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          string 不可变性：所有方法都返回新串
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一旦创建，<code>string</code> 对象的字符内容永远不会改变。
          <code>ToUpper()</code>、<code>Replace()</code>、<code>Trim()</code>、<code>+</code> 拼接……这些操作都<strong>返回一个新字符串</strong>，
          原变量如果没被重新赋值，内容完全不变。这是「上一条」设计选择的直接后果。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeImmutable" title="Program.cs" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>创建 <code>original = "hello"</code>，堆上出现一个字符串对象。</li>
          <li>调用 <code>original.ToUpper()</code>，内部新建字符串对象 <code>"HELLO"</code> 并返回。</li>
          <li><code>upper</code> 指向新对象；<code>original</code> 仍指向旧对象，两者引用不同。</li>
          <li><code>s += "def"</code> 等价于 <code>s = s + "def"</code>，变量 <code>s</code> 被重新指向一个新对象，旧对象 <code>"abc"</code> 仍被 <code>oldRef</code> 持有。</li>
          <li>循环里反复拼接时，每一步都会让上一步的临时字符串变成垃圾，等待 GC 回收。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 的字符串也是不可变的：<code>str.toUpperCase()</code> 并不会改变 <code>str</code>，<code>arr.join</code> 同理。
            不同点在于：JS 里 <code>s += "x"</code> 会被 V8 的“字符串拼接树（ConsString）”优化得很快，
            而 C# 会老老实实分配新字符串（每次 O(n) 拷贝），所以 C# 里在循环中拼接时必须换 <code>StringBuilder</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>string</code> 同样是不可变字节序列，<code>strings.ReplaceAll</code> 也返回新串，
            大量拼接用 <code>strings.Builder</code>（C# 的 <code>StringBuilder</code> 几乎一一对应）。
            区别：Go 字符串是不可变 <code>byte</code> 序列（默认 UTF-8），C# <code>string</code> 是 UTF-16 <code>char</code> 序列——
            所以 Go 的 <code>len(s)</code> 是字节数，C# 的 <code>s.Length</code> 是码元个数。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            C# 编译器会把字面量常量拼接（如 <code>"a" + "b"</code>）在编译期合并成一个常量；
            但涉及变量的拼接（<code>a + b</code>）只能在运行时分配新字符串。
          </p>
        </aside>
      </section>

      <!-- 3. 字面量四种写法 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          字面量四写法：普通、插值、Verbatim、原始字符串
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 提供了多种写字符串字面量的语法，分别解决「转义麻烦」「拼接麻烦」「引号/反斜杠太多」的问题，按场景选用即可。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">普通 <code>"..."</code></td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">"line\nnext"</td><td class="px-4 py-2 border border-slate-200">短文本，需要转义符</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">插值 <code>$"..."</code></td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">$"Hi {name}"</td><td class="px-4 py-2 border border-slate-200">日志、拼接变量与表达式</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Verbatim <code>@"..."</code></td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">@"C:\data\a.txt"</td><td class="px-4 py-2 border border-slate-200">Windows 路径、正则、多行文本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">插值 + Verbatim <code>$@"..."</code> 或 <code>@$"..."</code></td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">$@"C:\logs\{name}"</td><td class="px-4 py-2 border border-slate-200">路径里带变量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">原始字符串 <code>"""..."""</code></td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">"""多行 + "引号" + \ 原样"""</td><td class="px-4 py-2 border border-slate-200">JSON、SQL、XML 等嵌套引号场景</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeLiterals" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>插值字符串里的 <code>{表达式:格式}</code>：冒号后是格式化规范，例如 <code>{hp:F1}</code> 保留 1 位小数，<code>{id,6}</code> 右对齐 6 个字符（负数左对齐）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>@</code> 字符串里双引号要用两个 <code>""</code> 表示；它还可以自然跨行，换行符会保留在字符串里。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>原始字符串的结束引号缩进决定每行前缀被裁剪的长度；要输出三个连续引号，就用四个引号包裹（<code>""""...""""</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>原始字符串也能插值：<code>$$"""..."""</code> 表示用双花括号做插值槽，这样单花括号可以直接出现在 JSON 里。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>@"..."</code> 中<strong>反斜杠不转义</strong>，所以别再写 <code>@"C:\\Users"</code>——那会得到真正的双反斜杠 <code>C:\\Users</code>。
            在 verbatim 字符串里，反斜杠就是普通字符；只有双引号仍然需要写成 <code>""</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            插值字符串里如果要输出字面量花括号（比如 JSON），普通 <code>$"..."</code> 需要把左右花括号各写两遍作为转义（占位内容包在一对双写花括号里）；嫌麻烦就用 <code>$$"""..."""</code> 原始插值字符串。
          </p>
        </aside>
      </section>

      <!-- 4. 常用方法 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          常用方法与字符串操作
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这张表覆盖日常 90% 的字符串处理需求。注意区分<strong>实例方法</strong>（作用于某个字符串）和<strong>静态方法</strong>（如 <code>string.Join</code>、<code>string.IsNullOrEmpty</code>）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>Split(sep)</code></td><td class="px-4 py-2 border border-slate-200">按分隔符切成数组</td><td class="px-4 py-2 border border-slate-200">string[]</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>string.Join(sep, list)</code></td><td class="px-4 py-2 border border-slate-200">把集合用分隔符粘起来</td><td class="px-4 py-2 border border-slate-200">string</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Replace(a, b)</code></td><td class="px-4 py-2 border border-slate-200">把子串 a 全部替换为 b</td><td class="px-4 py-2 border border-slate-200">string（新串）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Trim() / TrimStart / TrimEnd</code></td><td class="px-4 py-2 border border-slate-200">去掉两端/单侧空白（或指定字符）</td><td class="px-4 py-2 border border-slate-200">string</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Substring(start, len)</code></td><td class="px-4 py-2 border border-slate-200">截取子串（越界抛异常）</td><td class="px-4 py-2 border border-slate-200">string</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Contains / StartsWith / EndsWith</code></td><td class="px-4 py-2 border border-slate-200">是否包含/以…开头/结尾</td><td class="px-4 py-2 border border-slate-200">bool</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>IndexOf / LastIndexOf</code></td><td class="px-4 py-2 border border-slate-200">找子串位置</td><td class="px-4 py-2 border border-slate-200">int（找不到返回 -1）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>ToLower / ToUpper</code></td><td class="px-4 py-2 border border-slate-200">大小写转换（受区域影响）</td><td class="px-4 py-2 border border-slate-200">string</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>string.IsNullOrEmpty / IsNullOrWhiteSpace</code></td><td class="px-4 py-2 border border-slate-200">判空（含纯空白）</td><td class="px-4 py-2 border border-slate-200">bool</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>PadLeft / PadRight</code></td><td class="px-4 py-2 border border-slate-200">补位对齐</td><td class="px-4 py-2 border border-slate-200">string</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeMethods" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Trim()</code> 和 <code>Split()</code> 是处理用户输入的黄金搭档：先 Trim 去首尾空格，再 Split 拆字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Substring</code> 的位置越界会抛 <code>ArgumentOutOfRangeException</code>；现代写法可用范围运算符 <code>s[..5]</code>、<code>s[7..13]</code>，语义更直观但同样会越界。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>判断空字符串优先用 <code>string.IsNullOrWhiteSpace</code>：它同时把 <code>null</code>、<code>""</code>、全空格都视为“空”，省掉一个 null 判断。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            <code>Split</code> 后做去空处理用 <code>StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries</code>，
            例如 <code>input.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)</code>，
            一行搞定「切分 + 去空格 + 去空项」，避免手动循环清洗。
          </p>
        </aside>
      </section>

      <!-- 5. 比较 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          比较：==、Equals 与 StringComparison
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          字符串比较是后端最容易埋坑的地方。C# 有四种常见的比较“口味”：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>a == b</code></td><td class="px-4 py-2 border border-slate-200">逐码元精确比较（Ordinal），区分大小写</td><td class="px-4 py-2 border border-slate-200">协议字段、令牌、字典 key</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>a.Equals(b)</code></td><td class="px-4 py-2 border border-slate-200">同 ==；<code>a</code> 为 null 时抛 NRE</td><td class="px-4 py-2 border border-slate-200">已知非空的比较</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>string.Equals(a, b, cmp)</code></td><td class="px-4 py-2 border border-slate-200">可指定 <code>StringComparison</code>，null 安全</td><td class="px-4 py-2 border border-slate-200">推荐：任意场景</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>string.Compare(a, b, cmp)</code></td><td class="px-4 py-2 border border-slate-200">返回负数/0/正数（排序用）</td><td class="px-4 py-2 border border-slate-200">排序、找插入位置</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>StringComparison</code> 常用枚举值：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Ordinal</code>：按 UTF-16 码元逐位比较，最快、最可预测——文件名、HTTP 头、数据库 key 都用它。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>OrdinalIgnoreCase</code>：不区分大小写的码元比较——校验 <code>"ERROR"</code> 之类枚举值、邮箱去重。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>CurrentCulture</code> / <code>InvariantCulture</code>：面向人类语言的排序/比较（德语 ä 与 ae 等规则），不要用于安全敏感判断。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>不区分大小写时不要用 <code>a.ToLower() == b.ToLower()</code>：会多分配两个临时字符串，且受当前区域影响（经典土耳其语 i/İ 问题）。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            用 <code>ToLower()</code> 做不区分大小写比较是一个经典坑：某些区域下 <code>"I".ToLower()</code> 不是 <code>"i"</code>。
            始终用 <code>string.Equals(a, b, StringComparison.OrdinalIgnoreCase)</code>，性能更好、语义更明确。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 的 <code>===</code> 相当于 C# 的 <code>==</code>（都区分大小写、逐字符比较），
            JS 的 <code>a.toLowerCase() === b.toLowerCase()</code> 则对应 C# 里不推荐的手写 <code>ToLower</code> 写法；
            C# 的 <code>localeCompare</code> 接近 <code>string.Compare(a, b, StringComparison.CurrentCulture)</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>a == b</code> 相当于 C# 的 Ordinal 比较（精确字节相等），
            <code>strings.EqualFold(a, b)</code> 对应 <code>StringComparison.OrdinalIgnoreCase</code>（Unicode 大小写折叠）。
            <code>strings.Compare</code> 返回 -1/0/1 与 C# 的 <code>string.Compare</code> 思路一致；
            但 C# 多了一层 Culture 概念，这也是 Go 字符串默认只看字节、而 C# 要看当前线程文化的原因。
          </p>
        </aside>
      </section>

      <!-- 6. 格式化 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          格式化：ToString 与 string.Format
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数字和日期的“展示形态”由<strong>格式字符串</strong>与<strong>区域（Culture）</strong>共同决定。
          同样一个 <code>1234.5</code>，在美国区域是 <code>$1,234.50</code>，在德国区域是 <code>1.234,50 €</code>。
          后端处理“机器读的格式”（如 JSON、CSV）时要用 <code>CultureInfo.InvariantCulture</code> 或 ISO 格式，避免不同服务器输出不一致。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeFormat" title="Program.cs" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">格式符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例（1234.5）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>F2</code></td><td class="px-4 py-2 border border-slate-200">定点小数，2 位</td><td class="px-4 py-2 border border-slate-200">1234.50</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>N2</code></td><td class="px-4 py-2 border border-slate-200">千分位 + 2 位小数</td><td class="px-4 py-2 border border-slate-200">1,234.50</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>C2</code></td><td class="px-4 py-2 border border-slate-200">货币（受区域影响）</td><td class="px-4 py-2 border border-slate-200">$1,234.50（en-US）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>P1</code></td><td class="px-4 py-2 border border-slate-200">百分比，1 位小数</td><td class="px-4 py-2 border border-slate-200">123,450.0 %</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>X</code></td><td class="px-4 py-2 border border-slate-200">十六进制</td><td class="px-4 py-2 border border-slate-200">4D2（整数）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>D8</code></td><td class="px-4 py-2 border border-slate-200">十进制补零到 8 位</td><td class="px-4 py-2 border border-slate-200">00001234（整数）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            日期时间在接口/日志里统一用 ISO 8601：<code>DateTime.UtcNow.ToString("O", CultureInfo.InvariantCulture)</code>
            或 <code>DateTimeOffset.UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ")</code>，可读、可排序、无时区歧义。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            默认的 <code>ToString()</code> 和 <code>"C"</code>/<code>"N"</code> 格式依赖当前线程的 <code>CultureInfo</code>。
            同一个程序部署到中文 Windows 和 Linux 容器里，小数点和千分位可能不同，导致接口数据被前端解析失败。
            凡是给机器读的数字/日期，显式指定 <code>CultureInfo.InvariantCulture</code>。
          </p>
        </aside>
      </section>

      <!-- 7. StringBuilder -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          StringBuilder：可变字符串与大量拼接
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          因为 <code>string</code> 不可变，循环里用 <code>+=</code> 拼接 N 次的复杂度是 O(N²) 级别的拷贝量。
          <code>StringBuilder</code>（命名空间 <code>System.Text</code>）内部维护一个可扩容的字符缓冲区，
          <code>Append</code> 是均摊 O(1)，最后一次性 <code>ToString()</code> 生成结果。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeStringBuilder" title="Program.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>StringBuilder</code> 的常用操作：<code>Append</code> / <code>AppendLine</code> / <code>AppendFormat</code>、
          <code>Insert(index, value)</code>、<code>Remove(index, length)</code>、<code>Replace(old, new)</code>、<code>Clear()</code>。
          预估长度时可以传入初始容量 <code>new StringBuilder(capacity: 4096)</code>，减少扩容拷贝。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">固定几段拼接</td><td class="px-4 py-2 border border-slate-200"><code>$"..."</code> 插值</td><td class="px-4 py-2 border border-slate-200">可读性最好，编译器拼接开销可接受</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">循环拼接字符串</td><td class="px-4 py-2 border border-slate-200"><code>StringBuilder</code></td><td class="px-4 py-2 border border-slate-200">避免 O(N²) 内存拷贝</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">用分隔符连接集合</td><td class="px-4 py-2 border border-slate-200"><code>string.Join</code></td><td class="px-4 py-2 border border-slate-200">内部已优化，最简洁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">生成大段 CSV / HTML / SQL</td><td class="px-4 py-2 border border-slate-200"><code>StringBuilder</code> + 预设容量</td><td class="px-4 py-2 border border-slate-200">减少 GC 压力</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code>StringBuilder</code> ≈ Go 的 <code>strings.Builder</code>（一样用 <code>WriteString</code>/<code>Append</code> 累积、最后 <code>String()</code> 取出），
            <code>string.Join</code> ≈ <code>strings.Join</code>。在 Go 里拼接还是靠 <code>+</code> 的次数不多，但循环里同样必须换成 Builder；
            另外 Go 的 <code>bytes.Buffer</code> 相当于 C# 里对二进制字节流用 <code>MemoryStream</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            经验法则：<strong>静态写死的几段用插值，循环/未知次数用 StringBuilder，集合连接用 string.Join</strong>。
            不要为了“性能”把两三个变量拼接也写成 StringBuilder，那反而牺牲可读性且不一定更快。
          </p>
        </aside>
      </section>

      <!-- 8. 编码 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          编码与 UTF-8：字节与字符之间
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          内存里的 <code>string</code> 是 UTF-16 码元序列，但写到网络、文件、数据库时通常是 UTF-8 字节。
          .NET 里通过 <code>System.Text.Encoding</code> 在两者之间转换：
          <code>Encoding.UTF8.GetBytes(string)</code> 得到 <code>byte[]</code>，
          <code>Encoding.UTF8.GetString(byte[])</code> 还原回字符串。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeEncoding" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code>Length</code> 和索引器 <code>s[i]</code> 按 UTF-16 <code>char</code> 计数，不是“用户看到的字”个数；emoji 等增补平面字符占 2 个 <code>char</code>（代理对）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>要按真实 Unicode 码点处理，用 <code>StringInfo</code> 或 <code>s.EnumerateRunes()</code>；要按字形簇（如带肤色的 emoji 组合）切分，用 <code>StringInfo.GetTextElementEnumerator</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>读写文本文件时显式传 <code>Encoding.UTF8</code>（<code>File.ReadAllText / WriteAllText</code>），避免依赖系统默认编码（Windows 上可能是 GBK）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>字节流切分（如按块读 TCP）时不能直接切在 UTF-8 多字节字符中间，应先用 <code>Decoder</code> 或按协议长度接收完整消息再解码。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            浏览器里 <code>new TextEncoder().encode("你好")</code> 得到 UTF-8 字节，<code>new TextDecoder().decode(bytes)</code> 还原——
            和 C# 的 <code>Encoding.UTF8.GetBytes / GetString</code> 完全同构。
            Node.js 的 <code>Buffer.from(str, "utf8")</code> 同理；而 JS 字符串的 <code>.length</code> 也按 UTF-16 码元计数，
            <code>"🎮".length === 2</code> 与 C# 一模一样。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>string</code> 本身就是 UTF-8 字节，<code>[]rune(s)</code> 才得到码点数组；
            C# 相反，<code>string</code> 是 UTF-16，<code>byte[] utf8 = Encoding.UTF8.GetBytes(s)</code> 才得到字节。
            Go 的 <code>utf8.RuneCountInString(s)</code> 对应 C# 的 <code>s.EnumerateRunes().Count()</code>，
            而 <code>len(s)</code>（字节数）对应 C# 的 <code>Encoding.UTF8.GetByteCount(s)</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            默认 <code>Encoding.GetEncoding("GBK")</code> 在 .NET Core/.NET 5+ 会抛异常——需要先
            <code>Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)</code>（NuGet 包 <code>System.Text.Encoding.CodePages</code>）。
            新项目统一 UTF-8 就没这个问题；老项目对接 GBK 接口时别踩这个坑。
          </p>
        </aside>
      </section>

      <!-- 9. 实战 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：拆解一行日志
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本节知识串起来：给定一行形如
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">2026-12-15 09:30:12 [ERROR] order-service: timeout after 3000ms</code>
          的日志，提取时间、级别、服务名与消息内容，并做不区分大小写的级别判断。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLog" title="Program.cs" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>Split(' ', 4)</code>：只切前 3 个空格，第 4 段保留消息原文（消息里可能还有空格）。</li>
          <li>拼接前两段并用 <code>ParseExact</code> 按固定格式解析时间，避免受区域影响。</li>
          <li><code>Trim('[', ']')</code>：一次去掉两端的方括号，得到级别字符串。</li>
          <li><code>IndexOf(':')</code> 定位服务名与消息的分界，再用范围运算符 <code>..</code> 切片。</li>
          <li><code>StringComparison.OrdinalIgnoreCase</code> 判断级别，不依赖 <code>ToLower()</code>。</li>
        </ol>

        <div class="mb-4">
          <Code language="bash" :code="codeLogOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            解析有结构的外部输入时，优先用<strong>限定拆分次数的 Split</strong> + <strong>明确分隔位置</strong>，
            并对每个子结果做 <code>Trim</code>；关键字段用固定格式解析（<code>ParseExact</code>）而不是宽松解析，尽早暴露格式错误。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误速查
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>以为 Replace/Trim 会改原串</strong>：忘了接收返回值，<code>s.Trim();</code> 这一行实际什么都没做。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>循环里 += 拼接</strong>：数据量一大就慢到难以忍受，换 <code>StringBuilder</code> 或 <code>string.Join</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对可为 null 的字符串调用方法</strong>：<code>user?.Name.Trim()</code> 仍会抛 NRE，应为 <code>user?.Name?.Trim() ?? ""</code> 或先判 <code>string.IsNullOrWhiteSpace</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Substring 越界</strong>：<code>"abc".Substring(2, 5)</code> 直接抛 <code>ArgumentOutOfRangeException</code>；先检查长度或用 <code>Math.Min</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Split 只有一个参数时默认保留空项</strong>：<code>"a,,b".Split(',')</code> 返回 3 项（中间是空串），需要 <code>RemoveEmptyEntries</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用 == 比较大小写不同的输入</strong>：<code>"YES" == "yes"</code> 为 false，协议字段规范化后再比，或用 <code>OrdinalIgnoreCase</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把 Length 当作汉字/emoji 个数</strong>：<code>"🎮".Length</code> 是 2；数据库 varchar 长度与 .NET Length 单位也可能不同（UTF-8 字节 vs 码元）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>直接拼接用户输入进 SQL/HTML</strong>：SQL 注入 / XSS。用参数化查询与 HTML 编码（如 <code>WebUtility.HtmlEncode</code>），不要手写字符串拼接。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            开启可空引用类型（<code>&lt;Nullable&gt;enable&lt;/Nullable&gt;</code>）后，编译器会对可能为 null 的 <code>string?</code> 解引用给出警告，
            千万别用 <code>!</code>（null-forgiving）一键压制——那只是把运行时崩溃推迟到线上。正确做法是判空或给默认值。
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
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不可变</strong>：所有字符串方法都返回新串，记得接收返回值；循环拼接用 <code>StringBuilder</code> 或 <code>string.Join</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>字面量</strong>：日常用 <code>$"..."</code> 插值；路径/正则用 <code>@""</code>；JSON/SQL 多行用 <code>"""..."""</code>（或 <code>$$"""..."""</code> 插值）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>常用方法</strong>：Trim/Split/Join/Replace/Substring/Contains/Index，配合范围运算符 <code>s[a..b]</code> 更简洁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>比较</strong>：协议字段用 <code>==</code>（Ordinal）；忽略大小写用 <code>string.Equals(a, b, StringComparison.OrdinalIgnoreCase)</code>；排序用 <code>string.Compare</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>格式化</strong>：<code>{value:格式}</code>；给机器读的数字/日期显式传 <code>CultureInfo.InvariantCulture</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>编码</strong>：内存 UTF-16、传输/存储 UTF-8；<code>Encoding.UTF8</code> 显式转换；注意 <code>Length</code> 是码元不是字形数。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节进入<strong>条件与循环</strong>：用 if/switch 做分支决策，用 for/foreach/while 驱动重复逻辑，并写出 FizzBuzz 和九九乘法表。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'csharp-1-4-operators'" text="← 上一节：运算符与表达式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-1-6-control-flow'" text="下一节：条件与循环 →" animation="none" size="small" class="p-0! text-cyan-600! font-medium! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么单独学字符串" },
  { id: "sec-2", name: "不可变性" },
  { id: "sec-3", name: "字面量四写法" },
  { id: "sec-4", name: "常用方法" },
  { id: "sec-5", name: "比较与 StringComparison" },
  { id: "sec-6", name: "格式化" },
  { id: "sec-7", name: "StringBuilder" },
  { id: "sec-8", name: "编码与 UTF-8" },
  { id: "sec-9", name: "实战：拆解日志" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

const codeImmutable = `// Program.cs
string original = "hello";
string upper = original.ToUpper();

Console.WriteLine(original);   // hello
Console.WriteLine(upper);      // HELLO
Console.WriteLine(object.ReferenceEquals(original, upper)); // False

// 看似"修改"变量，其实是让变量指向了一个新字符串
string s = "abc";
string oldRef = s;
s += "def";
Console.WriteLine(s);                    // abcdef
Console.WriteLine(oldRef);               // abc
Console.WriteLine(object.ReferenceEquals(s, oldRef)); // False

// 每次拼接都会分配新对象：3 次拼接产生 3 个中间字符串
string a = "A";
string b = a + "B";   // "AB" 新对象
string c = b + "C";   // "ABC" 新对象
Console.WriteLine(c); // ABC`

const codeLiterals = `// Program.cs
string name = "Alice";
int level = 12;

// 1) 普通字符串：需要转义
Console.WriteLine("路径: C:\\\\Users\\\\admin");
// 输出: 路径: C:\\Users\\admin

// 2) 插值字符串 $：把表达式直接塞进花括号
Console.WriteLine($"玩家 {name}，等级 {level}，血量 {87.5:F1}");
// 输出: 玩家 Alice，等级 12，血量 87.5

// 插值里可以写任意表达式
int gold = 250;
Console.WriteLine($"{name} 的等级是 {level + 1}，金币够买 {gold / 30} 瓶药水");
// 输出: Alice 的等级是 13，金币够买 8 瓶药水

// 3) Verbatim @：反斜杠不转义，双引号写两遍，可跨行
string path = @"C:\\Users\\admin\\Desktop\\data.json";
Console.WriteLine(path);
// 输出: C:\\Users\\admin\\Desktop\\data.json

string json = @"{
  ""name"": ""Alice"",
  ""level"": 12
}";
Console.WriteLine(json);
// 输出:
// {
//   "name": "Alice",
//   "level": 12
// }

// 4) 原始字符串字面量（C# 11+）：引号与反斜杠都不用转义
string raw = """
    第一行
    "引号" 和 \\n 原样保留
    "quoted"
    """;
Console.WriteLine(raw);
// 输出:
// 第一行
// "引号" 和 \\n 原样保留
// "quoted"

// 插值 + 原始字符串：$$ 表示用双花括号做插值槽
string table = $$"""
    SELECT * FROM users WHERE name = '{{name}}'
    """;
Console.WriteLine(table);
// 输出: SELECT * FROM users WHERE name = 'Alice'`

const codeMethods = `// Program.cs
string csv = "  apple, banana, cherry, date  ";

string trimmed = csv.Trim();
Console.WriteLine($"[{trimmed}]");
// 输出: [apple, banana, cherry, date]

string[] parts = trimmed.Split(", ");
Console.WriteLine(parts.Length);              // 4
Console.WriteLine(string.Join(" | ", parts)); // apple | banana | cherry | date

string replaced = trimmed.Replace("banana", "blueberry");
Console.WriteLine(replaced);
// 输出: apple, blueberry, cherry, date

Console.WriteLine(trimmed.Contains("cherry"));   // True
Console.WriteLine(trimmed.StartsWith("apple"));  // True
Console.WriteLine(trimmed.EndsWith("date"));     // True
Console.WriteLine(trimmed.IndexOf("banana"));    // 7
Console.WriteLine(trimmed.Substring(7, 6));      // banana
Console.WriteLine(trimmed[..5]);                 // apple（范围运算符）
Console.WriteLine(trimmed.Length);               // 27

// Split 的高级重载：去空项 + 去每项首尾空白
string messy = " a , , b ,c ";
string[] clean = messy.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
Console.WriteLine(string.Join("-", clean));      // a-b-c

// 比较：大小写敏感 vs 忽略大小写
string a = "Admin";
string b = "admin";
Console.WriteLine(a == b);                                            // False
Console.WriteLine(a.Equals(b, StringComparison.OrdinalIgnoreCase));   // True
Console.WriteLine(string.Equals(a, b, StringComparison.OrdinalIgnoreCase)); // True
Console.WriteLine(string.Compare(a, b, StringComparison.Ordinal));    // -32
Console.WriteLine(string.Compare("a", "b", StringComparison.Ordinal) < 0); // True

// 判空
string? input = null;
Console.WriteLine(string.IsNullOrWhiteSpace(input)); // True
Console.WriteLine(string.IsNullOrWhiteSpace("   ")); // True`

const codeFormat = `// Program.cs
using System.Globalization;

double price = 1234.5;

// 给机器读：固定 InvariantCulture
Console.WriteLine(price.ToString("F2", CultureInfo.InvariantCulture)); // 1234.50
Console.WriteLine(price.ToString("N2", CultureInfo.InvariantCulture)); // 1,234.50

// 给用户看：随当前区域变化（下面按 en-US 示意）
Console.WriteLine(price.ToString("C", CultureInfo.GetCultureInfo("en-US"))); // $1,234.50

DateTime now = new DateTime(2026, 12, 15, 9, 30, 0);
Console.WriteLine(now.ToString("yyyy-MM-dd HH:mm:ss", CultureInfo.InvariantCulture));
// 输出: 2026-12-15 09:30:00
Console.WriteLine(now.ToString("O", CultureInfo.InvariantCulture));
// 输出: 2026-12-15T09:30:00.0000000

// 传统 string.Format 写法（等价于插值的占位符版）
string msg = string.Format(CultureInfo.InvariantCulture, "订单 {0}：{1:F2} 元，共 {2} 件", "A001", 99.9m, 3);
Console.WriteLine(msg);
// 输出: 订单 A001：99.90 元，共 3 件

// 数字格式速查
int n = 1234567;
Console.WriteLine(n.ToString("N0", CultureInfo.InvariantCulture)); // 1,234,567
Console.WriteLine(n.ToString("X"));                                // 12D687
Console.WriteLine(n.ToString("D8"));                               // 0001234567
Console.WriteLine((0.256).ToString("P1", CultureInfo.InvariantCulture)); // 25.6 %`

const codeStringBuilder = `// Program.cs
using System.Diagnostics;
using System.Text;

const int Count = 50_000;

// 反例：循环里用 += 拼接
var sw = Stopwatch.StartNew();
string bad = "";
for (int i = 0; i < Count; i++)
{
    bad += i + ",";
}
sw.Stop();
Console.WriteLine($"string +=      耗时: {sw.ElapsedMilliseconds,5} ms, 长度: {bad.Length}");

// 正例：StringBuilder
sw.Restart();
var sb = new StringBuilder(capacity: 600_000);
for (int i = 0; i < Count; i++)
{
    sb.Append(i).Append(',');
}
string good = sb.ToString();
sw.Stop();
Console.WriteLine($"StringBuilder  耗时: {sw.ElapsedMilliseconds,5} ms, 长度: {good.Length}");

// 两者结果完全一致，长度都是 288,890（0~49999 的数字位数之和 + 逗号）
Console.WriteLine(bad == good); // True

// StringBuilder 其他常用操作
var log = new StringBuilder();
log.AppendLine("[INFO] 服务启动");
log.AppendLine("[WARN] 端口占用");
log.Replace("WARN", "ERROR");
log.Insert(0, "=== 日志开始 ===\\n");
log.Remove(0, 13);
Console.WriteLine(log.ToString());
// 输出:
// [INFO] 服务启动
// [ERROR] 端口占用`

const codeEncoding = `// Program.cs
using System.Linq;
using System.Text;

string text = "你好，C#!";
Console.WriteLine(text.Length);                 // 6（UTF-16 char 个数）
Console.WriteLine(text[0]);                     // 你

byte[] utf8 = Encoding.UTF8.GetBytes(text);
Console.WriteLine(utf8.Length);                 // 12
Console.WriteLine(string.Join(" ", utf8));      // 228 189 160 229 165 189 239 188 140 67 35 33
Console.WriteLine(Encoding.UTF8.GetString(utf8) == text); // True
Console.WriteLine(Encoding.UTF8.GetByteCount(text));      // 12

// 同样两个汉字：UTF-8 占 6 字节，UTF-16 占 4 字节
Console.WriteLine(Encoding.UTF8.GetByteCount("中文"));    // 6
Console.WriteLine(Encoding.Unicode.GetByteCount("中文")); // 4

// emoji 是增补平面字符，在 UTF-16 里占两个 char（代理对）
string emoji = "🎮";
Console.WriteLine(emoji.Length);                    // 2
Console.WriteLine(emoji.EnumerateRunes().Count());  // 1

// 文件读写显式指定 UTF-8
File.WriteAllText("log.txt", "中文日志", Encoding.UTF8);
string back = File.ReadAllText("log.txt", Encoding.UTF8);
Console.WriteLine(back == "中文日志" ? "一致" : "不一致"); // 一致`

const codeLog = `// Program.cs
using System.Globalization;

string log = "2026-12-15 09:30:12 [ERROR] order-service: timeout after 3000ms";

// 只切前 3 个空格：第 4 段保留消息原文（其中可能还有空格）
string[] tokens = log.Split(' ', 4);

DateTime time = DateTime.ParseExact(
    tokens[0] + " " + tokens[1],
    "yyyy-MM-dd HH:mm:ss",
    CultureInfo.InvariantCulture);

string level = tokens[2].Trim('[', ']');
string rest = tokens[3];
int colon = rest.IndexOf(':');
string service = rest[..colon].Trim();
string message = rest[(colon + 1)..].Trim();

Console.WriteLine($"时间: {time:HH:mm:ss}");   // 时间: 09:30:12
Console.WriteLine($"级别: {level}");            // 级别: ERROR
Console.WriteLine($"服务: {service}");          // 服务: order-service
Console.WriteLine($"消息: {message}");          // 消息: timeout after 3000ms
Console.WriteLine(string.Equals(level, "error", StringComparison.OrdinalIgnoreCase)); // True`

const codeLogOutput = `$ dotnet run
时间: 09:30:12
级别: ERROR
服务: order-service
消息: timeout after 3000ms
True`
</script>

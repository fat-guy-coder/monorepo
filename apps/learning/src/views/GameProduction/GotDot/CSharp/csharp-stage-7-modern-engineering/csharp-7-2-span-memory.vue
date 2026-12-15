<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧠 Span&lt;T&gt; 与 Memory&lt;T&gt;</h1>
          <p class="text-sm text-slate-500 mt-1">零分配切片 · stackalloc · 字符串 AsSpan · stack-only 约束 · ArrayPool · 异步缓冲 · 与 Go slice 对比</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第2节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要 Span -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 Span&lt;T&gt;：一次 Split 的分配账
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看一个后端天天遇到的小事：解析一行逗号分隔的数字 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"10,20,30,40"</code>。用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">line.Split(',')</code> 写起来最顺手，但它在堆上做了什么？先分配一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string[]</code> 数组，再为<strong>每个片段分配一个新的 string 对象</strong>并拷贝字符。高 QPS 接口每秒调用几万次，就是几万次小对象分配——GC 不直接卡死你，但它会频繁触发、推高 P99 延迟，这就是 .NET 里常说的<strong>「分配压力」</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">堆分配</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据拷贝</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">line.Split(',')</code></td>
                <td class="px-4 py-2 border border-slate-200">数组 + N 个 string</td>
                <td class="px-4 py-2 border border-slate-200">是（每个片段一份）</td>
                <td class="px-4 py-2 border border-slate-200">直观但最贵</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">line.Substring(a, len)</code></td>
                <td class="px-4 py-2 border border-slate-200">1 个 string</td>
                <td class="px-4 py-2 border border-slate-200">是</td>
                <td class="px-4 py-2 border border-slate-200">取子串就拷贝</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">line.AsSpan(a, len)</code></td>
                <td class="px-4 py-2 border border-slate-200"><strong>0</strong></td>
                <td class="px-4 py-2 border border-slate-200"><strong>否</strong></td>
                <td class="px-4 py-2 border border-slate-200">只记录「起点 + 长度」</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new byte[4096]</code></td>
                <td class="px-4 py-2 border border-slate-200">4096 字节</td>
                <td class="px-4 py-2 border border-slate-200">每次新建</td>
                <td class="px-4 py-2 border border-slate-200">大缓冲区交给 ArrayPool 复用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code></strong>（.NET Core 2.1 / C# 7.2 引入）解决的就是这个问题：它是对<strong>一段连续内存的轻量视图</strong>（引用 + 长度），可以指向数组、字符串（只读）、栈内存 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">stackalloc</code>，切片时不复制、不分配。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>Span&lt;T&gt;</code> 就像 JavaScript 的 <code>TypedArray.subarray(2, 5)</code> 或 Node 的 <code>Buffer.slice()</code>——返回的是原 <code>ArrayBuffer</code> 上的一段<strong>视图</strong>，改视图就是改原内存，且不会拷贝数据；而 <code>line.Split(',')</code> 更像每次都在做 <code>JSON.parse(JSON.stringify(...))</code> 式的深拷贝。不同点是：JS 的 TypedArray 视图是普通对象，可以随便存进变量、跨 <code>await</code>、丢进数组；C# 的 <code>Span</code> 是 <code>ref struct</code>，被编译器严令只能待在栈上（后面细讲）。
          </p>
        </aside>
      </section>

      <!-- 2. Span 与 ReadOnlySpan -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Span&lt;T&gt; 与 ReadOnlySpan&lt;T&gt;：内存上的「窗口」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 可读可写，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code> 只读。两者都是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ref struct</code>，内部只有一个托管引用和一个整数长度——<strong>它不拥有内存，只「看着」别人的内存</strong>。你可以把它想象成在长纸条上放了一把带长度的尺子：尺子本身几乎不占空间，尺子范围内的字符还是原来那段内存。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSpanBasics" title="SpanBasics.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSpanBasics" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>只读优先</strong>：方法参数若只读取数据，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code>；调用方传数组、字符串、Span 都能隐式转换，而 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Span&lt;T&gt;</code> 不能从字符串构造。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>string → ReadOnlySpan&lt;char&gt;</strong> 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AsSpan()</code>；<strong>数组 → Span&lt;T&gt;</strong> 用隐式转换或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AsSpan()</code>；<strong>Span → 数组</strong> 没得免费，只能 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ToArray()</code> 拷贝。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 px-1 rounded text-xs font-mono">Span&lt;T&gt;</code> 是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">readonly ref struct</code> 的反面——它本身不能变长缩短，切片返回的是<strong>另一个 Span 值</strong>，原变量不变。</span>
          </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          把原始数组想成图书馆的一整排书架，<code>Span&lt;T&gt;</code> 就是你夹在书页里的<strong>两张书签</strong>——书签 1 标起点、书签 2 标终点，你说「第 2 到第 5 本」只是在移动书签，书一本都没搬（零拷贝）。而 <code>ToArray()</code> / <code>Split()</code> 则是把这些书真的复印一份带回家（分配 + 拷贝）。
          </p>
        </aside>
      </section>

      <!-- 3. 切片与 Range -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          切片：Slice、Range 与 Index
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 8 引入的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Range</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a..b</code>）和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Index</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">^n</code> 表示倒数第 n 个）对所有支持切片的类型都可用，包括 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T[]</code>。关键区别：<strong>切 string 会分配新 string，切 Span 不会</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSlicing" title="Slicing.cs" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分配</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">span[2..5]</td><td class="px-4 py-2 border border-slate-200">索引 2、3、4（左闭右开）</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">span[..3]</td><td class="px-4 py-2 border border-slate-200">从开头到索引 2</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">span[3..]</td><td class="px-4 py-2 border border-slate-200">从索引 3 到末尾</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">span[^2..]</td><td class="px-4 py-2 border border-slate-200">最后两个元素</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">span.Slice(2, 3)</td><td class="px-4 py-2 border border-slate-200">起始索引 + 长度（老 API）</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">str.Substring(2, 3)</td><td class="px-4 py-2 border border-slate-200">字符串子串</td><td class="px-4 py-2 border border-slate-200">新 string</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">str.AsSpan(2, 3)</td><td class="px-4 py-2 border border-slate-200">字符串只读窗口</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>切片越界不会「悄悄截断」，而是<strong>立即抛出 <code>ArgumentOutOfRangeException</code></strong>（和数组索引越界同级别）。另外 <code>span[a..b]</code> 是相对当前 Span 的索引，不是原始数组的绝对索引——连续切片时特别容易算错，建议给切片变量起清晰名字，比如 <code>remaining</code>、<code>token</code>。</p>
        </aside>
      </section>

      <!-- 4. 示例 1 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          示例 1：零分配解析逗号分隔数字
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对比旧写法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Split</code> 与新写法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;char&gt;</code>：后者只用两个整数（起点、长度）在字符串上移动窗口，全程不产生 GC 分配。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int.Parse</code> 本身就有接受 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;char&gt;</code> 的重载。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample1" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample1" title="📟 Terminal" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>line.AsSpan()</code> 得到指向整个字符串的只读窗口，长度 11。</li>
          <li><code>rest.IndexOf(',')</code> 找到下一个逗号的位置，没找到返回 -1。</li>
          <li><code>rest[..comma]</code> 切出当前片段（只是改窗口长度），直接交给 <code>int.Parse</code>。</li>
          <li><code>rest[(comma + 1)..]</code> 把窗口向右移动，跳过逗号；<code>IsEmpty</code> 为 true 时结束。</li>
          <li>整个过程堆分配次数为 0，且不会修改原字符串（字符串本来就不可变）。</li>
        </ol>
      </section>

      <!-- 5. stackalloc -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          stackalloc：栈上的临时缓冲区
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">stackalloc</code> 在<strong>当前线程栈</strong>上分配一段连续内存，方法返回时自动回收，<strong>不走 GC 堆、不需要 Dispose</strong>。它特别适合几百字节以内、生命周期短的临时缓冲（格式化整数、拼装小包头、排序小数组）。配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 才能安全地当数组用。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeStackalloc" title="Stackalloc.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>分配大小是编译期常量时</strong>栈指针一条指令就挪好了；大小是运行时变量（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">stackalloc byte[n]</code>）也可以，但大小时刻警惕栈溢出。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不只是数组字面量</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Span&lt;int&gt; s = [1, 2, 3];</code> 这种集合表达式在非逃逸场景下编译器也可能优化成栈上存储。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>初值不保证为零</strong>？C# 规范保证 <code>stackalloc</code> 出的内存会被清零（避免信息泄露），但仍不要依赖它来省事——显式赋值更清晰。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>默认线程栈只有 <strong>~1MB</strong>，递归或深调用链已经吃掉不少。<strong>不要在循环里反复 <code>stackalloc</code> 大块内存</strong>——栈帧里的分配要到方法返回才释放，循环 1000 次 × 4KB 就可能直接 <code>StackOverflowException</code>（无法 catch，进程直接挂）。经验阈值：几百字节以内用 stackalloc，超过 1KB 用 <code>ArrayPool</code>。</p>
        </aside>
      </section>

      <!-- 6. 字符串处理 AsSpan -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          字符串处理：AsSpan 与框架的 Span 重载
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          字符串是不可变的，所以只能得到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;char&gt;</code>（不能改字符）。.NET 现代版本给大量常用 API 加了 Span 重载：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int.Parse(ReadOnlySpan&lt;char&gt;)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse(ReadOnlySpan&lt;char&gt;)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Encoding.UTF8.GetBytes(ReadOnlySpan&lt;char&gt;, Span&lt;byte&gt;)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string.Concat</code> 等。用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"{0}"</code> 风格拼接也别忘了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string.Create</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryFormat</code> 能直接写入字符 Span。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeStringSpan" title="StringSpan.cs" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">string</code> 当 <code>ReadOnlySpan&lt;char&gt;</code> 用时，索引单位是 <strong>UTF-16 code unit</strong>，不是 Unicode 字符。中文在 UTF-16 里通常是 1 个 <code>char</code>（BMP 内），但 emoji、部分生僻字占 2 个 <code>char</code>（代理对），按索引硬切可能把字符劈成两半。处理国际化文本请用 <code>System.Globalization.StringInfo</code> 或 <code>Rune</code>。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code>s[i:j]</code> 是对 string 的字节切片，同样零拷贝；C# 用 <code>s.AsSpan(i, j - i)</code> 或 <code>s.AsSpan()[i..j]</code>。差别：Go string 是 UTF-8 字节序列，按字节索引；C# string 是 UTF-16 code unit 序列，按 char 索引。Go 里 <code>[]byte(s)</code> 会拷贝，C# 里 <code>Encoding.UTF8.GetBytes</code> 也会拷贝；如果只是发常量字节，C# 的 <code>"GET "u8</code>（C# 11）直接在编译期生成 <code>ReadOnlySpan&lt;byte&gt;</code>，连拷贝都省了。
          </p>
        </aside>
      </section>

      <!-- 7. 示例 2 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          示例 2：stackalloc + 切片 + 手写整数格式化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          模拟一个高性能场景：把整数写进栈上字符缓冲区（类似 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int.TryFormat(span, out written)</code> 的底层思路）。示例同时展示：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">stackalloc</code> 分配、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Fill</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Reverse</code>、Range 切片、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">^</code> 倒数索引，以及切片共享同一块内存的「原地修改」效果。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample2" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample2" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意示例里为了打印结果调用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToArray()</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new string(chars[..written])</code>——<strong>这些只应出现在演示/日志/最终返回给外部的边界</strong>，不要在热循环里对每个切片都调用，否则又把省下的分配还给回去了。
        </p>
      </section>

      <!-- 8. stack-only 约束 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          stack-only 约束：为什么 Span 不能做字段、不能跨 await
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 声明为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ref struct</code>，编译器强制它<strong>只能活在栈上</strong>。这不是为了刁难你，而是安全底线：Span 内部是一个指向托管对象的<strong>原始引用</strong>（类似指针），<strong>GC 无法追踪它</strong>。如果把它存进堆上的字段，GC 压缩移动对象后这个引用就悬空了，直接读写野内存。只让它跟着当前栈帧走，生命周期就天然不超过被引用的数组/字符串，GC 也不用认识它。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能否用 Span</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因 / 替代</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">方法参数 / 局部变量</td>
                <td class="px-4 py-2 border border-slate-200 text-emerald-600 font-medium">✅ 可以</td>
                <td class="px-4 py-2 border border-slate-200">栈帧内生命周期清晰</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">作为类的字段 / 属性</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不行</td>
                <td class="px-4 py-2 border border-slate-200">CS8345；改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Memory&lt;T&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">作为泛型类型参数（<code>List&lt;Span&lt;int&gt;&gt;</code>）</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不行</td>
                <td class="px-4 py-2 border border-slate-200">可能被装箱/存堆；C# 13 需 <code class="bg-slate-100 px-1 rounded text-xs font-mono">allows ref struct</code> 约束才允许</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">装箱为 <code>object</code> / 放进数组</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不行</td>
                <td class="px-4 py-2 border border-slate-200">会逃到堆上</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">被 Lambda 捕获 / 迭代器捕获</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不行</td>
                <td class="px-4 py-2 border border-slate-200">闭包会被提升到堆对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">跨 <code>await</code> 存活（async 方法）</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不行</td>
                <td class="px-4 py-2 border border-slate-200">状态机会被搬到堆上；改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Memory&lt;T&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">返回指向 stackalloc 的 Span</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不行</td>
                <td class="px-4 py-2 border border-slate-200">CS8352，返回后栈帧销毁</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeStackOnly" title="StackOnlyErrors.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>C# 13 起放宽了部分限制：async 方法里可以<strong>局部</strong>使用 ref struct（只要不跨越 <code>await</code>），也可以把 Span 传给带 <code>allows ref struct</code> 约束的泛型方法。但<strong>核心红线不变</strong>：Span 不能存进类字段、不能被长期持有、不能跨越异步挂起点。看到编译错误别硬绕，先问自己「这个缓冲区是否要活过当前方法」——是就换 <code>Memory&lt;T&gt;</code>。</p>
        </aside>
      </section>

      <!-- 9. Memory<T> -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          Memory&lt;T&gt; 与 ReadOnlyMemory&lt;T&gt;：能长期保存的「窗口」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Memory&lt;T&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlyMemory&lt;T&gt;</code> 是普通 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-semibold">struct</code>：可以存进类字段、方法返回值、异步方法参数、闭包，生命周期安全由 GC 管理（它内部存的是托管数组引用，不是裸指针）。它不直接支持索引读写，需要时通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Span</code> 临时取一个 Span——<strong>Span 仅在该同步代码块里有效</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeMemoryBasics" title="MemoryBasics.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>选型口诀</strong>：同步、短生命周期、只读视图 → <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code>；要存字段 / 返回 / 跨 async → <code class="bg-slate-100 px-1 rounded text-xs font-mono">Memory&lt;T&gt;</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlyMemory&lt;T&gt;</code>；在同步方法里再 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.Span</code> 操作。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Memory 也能切片</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">memory[2..5]</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">memory.Slice(2, 3)</code> 和 Span 一样是零拷贝。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>隐式转换</strong>：数组 <code class="bg-slate-100 px-1 rounded text-xs font-mono">byte[]</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">string</code> 可以隐式转成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlyMemory&lt;T&gt;</code>；也可以 <code class="bg-slate-100 px-1 rounded text-xs font-mono">array.AsMemory(offset, count)</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>框架异步 API 已大量改用 Memory</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Stream.ReadAsync(Memory&lt;byte&gt;)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Socket.ReceiveAsync(Memory&lt;byte&gt;)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlyMemory&lt;char&gt;</code> 做解析器的输入。</span>
          </li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          把 Go 的 slice 拆成两半来理解 C#：<strong>能不能长期保存</strong>看你用哪个类型。Go slice 值可以随便存进 struct、返回、塞进 channel，因为运行时和 GC 都理解 slice 头；C# 里承担「可长期保存的 slice」角色的是 <code>Memory&lt;T&gt;</code>，而 <code>Span&lt;T&gt;</code> 更像 Go 里只在一个函数内使用的切片临时变量——编译期强制它不能逃逸。Go 的切片边界检查 panic 对应 C# 的 <code>ArgumentOutOfRangeException</code>；Go 的 <code>cap</code> 在 C# Span 里没有，Span 不可扩容，要扩容就换 <code>List&lt;T&gt;</code> / <code>ArrayBufferWriter&lt;T&gt;</code>。
          </p>
        </aside>
      </section>

      <!-- 10. ArrayPool + 示例 3 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          ArrayPool 与示例 3：异步读取流的零分配路径
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当缓冲区超出栈的安全尺寸（比如网络收包 4KB、文件分块读取 64KB），又不能放栈上时，<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-bold">ArrayPool&lt;T&gt;</code></strong> 登场：它在托管堆上维护一组可复用的数组池，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Rent(minimumLength)</code> 借、用完 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Return(array)</code> 还。高频请求下<strong>复用同一批数组</strong>，避免每次都 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new byte[4096]</code> 把 LOH/Gen0 搅得鸡飞狗跳。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArrayPool&lt;T&gt;.Shared</code> 是框架内置的线程安全共享池。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample3" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample3" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Rent 返回的数组可能比你申请的长</strong>（池按 2 的幂或分级块管理），永远用实际读取长度 <code class="bg-slate-100 px-1 rounded text-xs font-mono">read</code> 去切片，不要拿 <code class="bg-slate-100 px-1 rounded text-xs font-mono">rented.Length</code> 当有效数据长度。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>必须还</strong>：借了不还（尤其是异常路径）会让池不断新建数组，等于白用；用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">try/finally</code> 包住。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>内容不保证干净</strong>：上一次使用者的残留数据还在。涉及密码、令牌等敏感信息，归还时用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Return(rented, clearArray: true)</code>；或自己 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Clear()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>异步边界用 Memory 传递</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">rented.AsMemory(0, 4096)</code> 可以直接喂给 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadAsync(Memory&lt;byte&gt;)</code>；拿 Span 解析时放进同步辅助方法里。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>归还后的数组<strong>不属于你了</strong>——别的请求可能立刻租到它并写入数据。归还后还拿着引用继续读就是数据竞争 + 数据错乱。另外不要把租来的数组长期保存（例如塞进缓存），池的意义是「短租快还」；<code>ArrayPool.Create()</code> 自定义池也不适合跨请求持有。</p>
        </aside>
      </section>

      <!-- 11. 性能对比与基准 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          性能对比与基准测试思路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          怎么证明「Span 真的更快、不分配」？分三个层次：<strong>① 看分配字节数</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GC.GetAllocatedBytesForCurrentThread()</code> 简单直接）；<strong>② 看耗时</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stopwatch</code> 只适合粗看）；<strong>③ 上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BenchmarkDotNet</code></strong>（自动预热、多轮迭代、防死代码消除、统计误差、出报告）。微基准最大的坑是 JIT 分层编译与死代码消除——调用结果没被使用，JIT 可能直接把循环优化没。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeBenchmark" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBenchmark" title="📟 Terminal" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeBenchmarkDotNet" title="ParseBench.cs（BenchmarkDotNet）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Release 构建</strong>：Debug 下 JIT 不做优化、还会生成额外代码，测出来的数字没有参考价值。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>先看 Allocated，再看 Mean</strong>：零分配常常带来更稳定的 P99 和更少的 GC 停顿，有时单次耗时只快一点点，但吞吐稳定性差异巨大。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>用真实数据规模</strong>：10 个元素的字符串和 10KB 的 JSON 行、单线程和并发下，结论可能反过来（小数据上 Span 的 setup 开销占比更高）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>别忘了可读性成本</strong>：Span 版解析代码更长、边界更多，非热点路径用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Split</code> 完全可以接受；优化前先用 profiler 确认热点。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>代码里算的是「当前线程托管堆分配字节数」，只统计 GC 堆上的分配，不包含栈分配和原生内存（比如 <code>ArrayPool</code> 第一次建池时的分配）。想看全貌用 dotnet-counters / dotnet-trace 观察 Gen0/Gen1/Gen2 速率与 GC 暂停时间，配合 BenchmarkDotNet 的 <code>[MemoryDiagnoser]</code> 一起看。</p>
        </aside>
      </section>

      <!-- 12. 与 Go slice 对比 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          与 Go slice 对比：同一直觉，不同约束
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果你写过 Go，看 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 第一反应一定是「这不就是 slice 吗」。直觉上确实很像——都是「指向连续内存的视图，切片不拷贝」；但 Go slice 可以<strong>随意保存、跨 goroutine、返回、存 struct 字段</strong>，因为它由 Go 运行时和 GC 完全托底。C# 为了不引入 GC 追踪的新指针类型，把「能长期保存的视图」拆给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Memory&lt;T&gt;</code>，把「栈上临时视图」留给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go slice</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# Span&lt;T&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# Memory&lt;T&gt;</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">结构</td>
                <td class="px-4 py-2 border border-slate-200">ptr + len + cap</td>
                <td class="px-4 py-2 border border-slate-200">ref + len（无 cap）</td>
                <td class="px-4 py-2 border border-slate-200">object + offset + len</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">切片</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">s[2:5]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">span[2..5]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">mem[2..5]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">能否存字段 / 跨 async</td>
                <td class="px-4 py-2 border border-slate-200">✅ 随便</td>
                <td class="px-4 py-2 border border-slate-200">❌ 仅栈帧内</td>
                <td class="px-4 py-2 border border-slate-200">✅ 可以</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">扩容</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">append</code> 按需扩容</td>
                <td class="px-4 py-2 border border-slate-200">❌ 固定长度</td>
                <td class="px-4 py-2 border border-slate-200">❌ 固定长度（用 List/Writer）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">越界行为</td>
                <td class="px-4 py-2 border border-slate-200">panic</td>
                <td class="px-4 py-2 border border-slate-200">抛异常</td>
                <td class="px-4 py-2 border border-slate-200">抛异常</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">字符串索引单位</td>
                <td class="px-4 py-2 border border-slate-200">字节（UTF-8）</td>
                <td class="px-4 py-2 border border-slate-200">char（UTF-16）</td>
                <td class="px-4 py-2 border border-slate-200">char（UTF-16）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">内存所有权</td>
                <td class="px-4 py-2 border border-slate-200">共享底层数组</td>
                <td class="px-4 py-2 border border-slate-200">共享底层数组/字符串/栈</td>
                <td class="px-4 py-2 border border-slate-200">共享托管数组</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go（写法对照）：</strong><br/>
          Go：<code>func parse(s string) int { for _, p := range strings.Split(s, ",") { ... } }</code> 想零分配也要手写索引扫描；C# 同样用 <code>ReadOnlySpan&lt;char&gt;</code> 手写窗口滑动，等价于 Go 里对 <code>string</code> 做字节级扫描（<code>bytes.IndexByte</code> / <code>strings.IndexByte</code>）。Go 用 <code>sync.Pool</code> 复用 <code>[]byte</code> 缓冲，对应 C# 的 <code>ArrayPool&lt;byte&gt;.Shared</code>——一个通用池，一个专用数组池，目的都是降低分配与 GC 压力。
          </p>
        </aside>
      </section>

      <!-- 13. 实战：解析请求行 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span>
          实战示例 4：零分配解析 HTTP 请求行
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面学到的东西组合成一个真实场景：从 Socket 读到第一行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GET /api/orders?id=42 HTTP/1.1</code>，沿空格拆出方法、目标、版本，再沿 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?</code> 拆出路径和查询串。全程只在原字符串上切片，<strong>零堆分配</strong>，解析完还能直接拿来比较、打印或路由。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeExample4" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExample4" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          <br/>1. 解析/校验类公共 API 同步方法优先用 <code>ReadOnlySpan&lt;char&gt;</code> 参数，调用方传 string 或 span 都零成本。
          <br/>2. 只在边界把 Span 转回 string（<code>ToString()</code>）或写进响应缓冲；热循环内部全程保持 Span。
          <br/>3. 处理 byte 流（网络包、文件）时对 <code>byte[]</code> 用 <code>AsSpan(0, count)</code>，UTF-8 解码用 <code>Encoding.UTF8.GetString(span)</code> 只在最后一步做。
          <br/>4. 大缓冲区用 <code>ArrayPool&lt;T&gt;.Shared</code> 借还；几百字节的小缓冲区考虑 <code>stackalloc</code>；超过 1KB 别放栈上。
          <br/>5. 优化前先测量（BenchmarkDotNet + <code>[MemoryDiagnoser]</code>），只给确认的热点路径上 Span，别把整个业务层都改成 Span 风格。
          </p>
        </aside>
      </section>

      <!-- 14. 常见坑 -->
      <section id="sec-14" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">14</span>
          常见坑与最佳实践
        </h2>

        <div class="mb-4">
          <Code language="csharp" :code="codeMistakes" title="Mistakes.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Span 切片指向的是原存储，<strong>生命周期可能比你以为的长</strong>——比如一个方法接收 <code>ReadOnlySpan&lt;char&gt;</code> 并在里面启动后台任务保存它，必定编译不过；但如果你把 Span 里的数据 <code>ToArray()</code> 传出去，又回到了分配。性能与生命周期的取舍点要明确：要么同步处理完，要么在边界物化（或复制进租来的池数组）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要用 <code>RuntimeHelpers.GetSubArray</code>、<code>MemoryMarshal</code> 之类的底层 API 去「强行」突破 ref struct 限制，除非你非常清楚自己在干什么。大多数编译错误（字段、跨 await、泛型参数）其实是设计信号：这段内存需要 <code>Memory&lt;T&gt;</code>，或者需要重新设计数据流。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比（避坑视角）：</strong><br/>
          前端里 <code>subarray</code>/<code>slice</code> 的坑是共享底层 buffer 导致「改了视图原数据也变」；C# 的 <code>Span</code> 同样共享底层内存，写操作（<code>Fill</code>、<code>Reverse</code>、<code>span[i] = x</code>）会直接改原数组——这不是 bug，是特性。分清 <code>Span</code>（可写）和 <code>ReadOnlySpan</code>（只读），就像 TS 里 <code>number[]</code> 和 <code>readonly number[]</code> 的区别。
          </p>
        </aside>
      </section>

      <!-- 15. 小结 -->
      <section id="sec-15" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">15</span>
          📌 小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型 / 工具</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键限制</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Span&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">同步、短生命周期、可写的连续内存视图</td>
                <td class="px-4 py-2 border border-slate-200">只能在栈上；不能做字段 / 跨 await / 装箱</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">只读解析、字符串窗口、API 参数</td>
                <td class="px-4 py-2 border border-slate-200">同上；字符串只能得到这个</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Memory&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">字段、返回值、跨 async 的缓冲区</td>
                <td class="px-4 py-2 border border-slate-200">需要 .Span 才能索引；只能在同步代码块里用 Span</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ReadOnlyMemory&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">只读的长期视图（异步解析器入参）</td>
                <td class="px-4 py-2 border border-slate-200">同上，不可写</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">stackalloc</code></td>
                <td class="px-4 py-2 border border-slate-200">几百字节内的栈上临时缓冲</td>
                <td class="px-4 py-2 border border-slate-200">不能逃逸出方法；大块/循环里用会栈溢出</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ArrayPool&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">大缓冲区的复用池（网络/文件/IO）</td>
                <td class="px-4 py-2 border border-slate-200">必须 Return；长度可能大于申请值；内容不保证清零</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Range / Index</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">span[a..b]</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">^2</code> 切片语法</td>
                <td class="px-4 py-2 border border-slate-200">切 Span/Memory 零分配，切 string/数组会分配</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 leading-relaxed">
          一句话总结：<strong>想清楚「这块内存要活多久、在不在堆上、要不要跨 await」</strong>——同步短命用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code>，长期/异步用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Memory&lt;T&gt;</code>，小临时缓冲用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">stackalloc</code>，大缓冲复用用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArrayPool</code>。下一节我们看<strong>源生成器（Source Generators）</strong>——另一种「编译期替你干活」的现代 .NET 工程化利器，把反射、序列化、依赖注入注册等运行时开销搬到编译期。
        </p>
      </section>

      <footer class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-7-1-modern-csharp'" text="← 上一节：C# 10-13 新特性" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-7-3-source-generators'" text="下一节：源生成器与编译期代码生成 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      </footer>
    </main>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 Span<T>" },
  { id: "sec-2", name: "Span 与 ReadOnlySpan" },
  { id: "sec-3", name: "切片：Slice / Range / Index" },
  { id: "sec-4", name: "示例 1：零分配解析数字" },
  { id: "sec-5", name: "stackalloc 栈上缓冲区" },
  { id: "sec-6", name: "字符串处理 AsSpan" },
  { id: "sec-7", name: "示例 2：stackalloc 实战" },
  { id: "sec-8", name: "stack-only 约束" },
  { id: "sec-9", name: "Memory<T> 与 ReadOnlyMemory<T>" },
  { id: "sec-10", name: "ArrayPool 与示例 3" },
  { id: "sec-11", name: "性能对比与基准测试" },
  { id: "sec-12", name: "与 Go slice 对比" },
  { id: "sec-13", name: "实战：解析 HTTP 请求行" },
  { id: "sec-14", name: "常见坑与最佳实践" },
  { id: "sec-15", name: "小结" },
]

const codeSpanBasics = `using System;

int[] numbers = [10, 20, 30, 40, 50];

// 数组隐式转 Span<T> / 显式 AsSpan
Span<int> span = numbers;
Span<int> middle = numbers.AsSpan(1, 3);   // 指向 20, 30, 40 的窗口

Console.WriteLine($"span.Length = {span.Length}");     // span.Length = 5
Console.WriteLine($"middle.Length = {middle.Length}"); // middle.Length = 3

// 改 Span 就是改原数组（共享内存，零拷贝）
middle[0] = 200;
Console.WriteLine(numbers[1]);                         // 200

// ReadOnlySpan 只读：名字表达意图，防止误改
ReadOnlySpan<int> readOnly = numbers;
Console.WriteLine(readOnly[0]);                        // 10
// readOnly[0] = 999;                                  // ❌ 编译错误：只读

// string -> ReadOnlySpan<char>：不需要分配新字符串
string text = "hello, span";
ReadOnlySpan<char> chars = text.AsSpan(7);             // "span"
Console.WriteLine(chars.Length);                       // 4
Console.WriteLine(chars.ToString());                   // span

// Span 不拥有内存：把它置空不影响原数组
middle = default;
Console.WriteLine(string.Join(",", numbers));          // 10,200,30,40,50`

const outputSpanBasics = `$ dotnet run
span.Length = 5
middle.Length = 3
200
10
4
span
10,200,30,40,50`

const codeSlicing = `using System;

int[] arr = [0, 1, 2, 3, 4, 5, 6];
Span<int> s = arr;

// Range：左闭右开 [start, end)
Console.WriteLine(string.Join(",", s[2..5].ToArray()));   // 2,3,4
Console.WriteLine(string.Join(",", s[..3].ToArray()));    // 0,1,2
Console.WriteLine(string.Join(",", s[5..].ToArray()));    // 5,6
Console.WriteLine(string.Join(",", s[^2..].ToArray()));   // 5,6
Console.WriteLine(string.Join(",", s[1..^1].ToArray()));  // 1,2,3,4,5

// Slice(start, length)：与 [start..(start+length)] 等价
Console.WriteLine(string.Join(",", s.Slice(2, 3).ToArray())); // 2,3,4

// 相对索引：对切片再切片，是在上一个窗口内部计数
Span<int> tail = s[4..];          // [4, 5, 6]
Console.WriteLine(tail[0]);       // 4
Console.WriteLine(tail[^1]);      // 6

// 对比：string 切片会分配新 string，Span 切片不会
string str = "abcdefg";
string sub1 = str[2..5];          // 分配新 string "cde"
ReadOnlySpan<char> sub2 = str.AsSpan()[2..5]; // 零分配视图
Console.WriteLine($"{sub1} / {sub2.ToString()}"); // cde / cde

// 越界直接抛异常，不会静默截断
try
{
    _ = s[5..99];
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("切片越界：ArgumentOutOfRangeException");
}`

const outputSlicing = `2,3,4
0,1,2
5,6
5,6
1,2,3,4,5
2,3,4
4
6
cde / cde
切片越界：ArgumentOutOfRangeException`

const codeExample1 = `using System;

public static class Program
{
    public static void Main()
    {
        string line = "10,20,30,40";

        // 旧写法：Split 为每个片段分配一个新 string，再逐个 int.Parse
        int oldTotal = 0;
        foreach (string part in line.Split(','))
        {
            oldTotal += int.Parse(part);
        }

        // 新写法：ReadOnlySpan<char> 只是原字符串上的一扇窗口，零分配
        ReadOnlySpan<char> rest = line.AsSpan();
        int newTotal = 0;
        while (!rest.IsEmpty)
        {
            int comma = rest.IndexOf(',');
            ReadOnlySpan<char> part = comma >= 0 ? rest[..comma] : rest; // 切片 = 改窗口边界
            newTotal += int.Parse(part);                                 // int.Parse 有 Span 重载
            rest = comma >= 0 ? rest[(comma + 1)..] : ReadOnlySpan<char>.Empty;
        }

        Console.WriteLine($"Split 结果: {oldTotal}");  // Split 结果: 100
        Console.WriteLine($"Span  结果: {newTotal}");  // Span  结果: 100

        // 切片不复制数据：取 [0, 2) 这段字符
        ReadOnlySpan<char> first = line.AsSpan(0, 2);
        Console.WriteLine(first.ToString());           // 10
    }
}`

const outputExample1 = `$ dotnet run
Split 结果: 100
Span  结果: 100
10`

const codeStackalloc = `using System;

Span<int> buffer = stackalloc int[4];   // 在栈上开 4 个 int（16 字节）
for (int i = 0; i < buffer.Length; i++)
{
    buffer[i] = i * i;
}
Console.WriteLine(string.Join(",", buffer.ToArray())); // 0,1,4,9

// 栈上缓冲区同样支持隐式转换、切片、Fill
buffer.Fill(7);
Console.WriteLine(string.Join(",", buffer.ToArray())); // 7,7,7,7

// 动态大小：运行时才知道长度（注意别太大）
int n = 3;
Span<byte> scratch = stackalloc byte[n];
scratch[0] = 1;
Console.WriteLine(scratch.Length);                     // 3

// 注意：stackalloc 只在这一帧有效，不能把它作为返回值交出去；
// 需要返回数据时，把缓冲区留给调用方传入（见示例 2 的 FormatInt）。`

const codeStringSpan = `using System;
using System.Text;

string raw = "port=8080";

// 1. 手动查找 + 切片，全程零分配
int eq = raw.IndexOf('=');
ReadOnlySpan<char> key = raw.AsSpan(0, eq);
ReadOnlySpan<char> valueSpan = raw.AsSpan(eq + 1);
if (int.TryParse(valueSpan, out int port))
{
    Console.WriteLine($"{key.ToString()} => {port}");    // port => 8080
}

// 2. 把 UTF-8 编码直接写进栈上字节缓冲区（典型的零分配编码）
Span<byte> utf8 = stackalloc byte[64];
int written = Encoding.UTF8.GetBytes("订单已创建", utf8);
Console.WriteLine(written);                              // 15（5 个中文 × 3 字节）
Console.WriteLine(Encoding.UTF8.GetString(utf8[..written])); // 订单已创建

// 3. 数字直接格式化进字符 Span，不经过中间 string
Span<char> numBuf = stackalloc char[32];
if (12345.678m.TryFormat(numBuf, out int charsWritten, "F2"))
{
    Console.WriteLine(numBuf[..charsWritten].ToString()); // 12345.68
}

// 4. UTF-8 字符串字面量：编译期生成只读字节，适合协议常量
ReadOnlySpan<byte> crlf = "\\r\\n"u8;
Console.WriteLine(crlf.Length == 2);                      // True

// 5. ReadOnlySpan 直接比较、前缀判断
ReadOnlySpan<char> path = "/api/orders".AsSpan();
Console.WriteLine(path.StartsWith("/api"));               // True
Console.WriteLine(path.SequenceEqual("/api/orders".AsSpan())); // True`

const codeExample2 = `using System;

public static class Program
{
    public static void Main()
    {
        // stackalloc：在栈上开一块小缓冲区，不经过 GC 堆
        Span<int> buffer = stackalloc int[8];
        for (int i = 0; i < buffer.Length; i++)
            buffer[i] = (i + 1) * 10;
        Console.WriteLine(string.Join(",", buffer.ToArray())); // 10,20,30,40,50,60,70,80

        // 切片：buffer[2..6] 是一个新 Span，共享同一块栈内存
        Span<int> middle = buffer[2..6];
        middle.Fill(-1);                                      // 原地修改
        Console.WriteLine(string.Join(",", buffer.ToArray())); // 10,20,-1,-1,-1,-1,70,80

        // Range + ^：从末尾计数
        Span<int> tail = buffer[^2..];
        Console.WriteLine(string.Join(",", tail.ToArray()));   // 70,80

        // 实战：把整数格式化到栈上字符缓冲区，避免 ToString 分配
        Span<char> chars = stackalloc char[16];
        if (FormatInt(123456, chars, out int written))
            Console.WriteLine(new string(chars[..written]));   // 123456

        // 原地反转 Span：零分配
        Span<int> nums = [1, 2, 3, 4, 5];
        nums.Reverse();
        Console.WriteLine(string.Join(",", nums.ToArray()));   // 5,4,3,2,1
    }

    public static bool FormatInt(int value, Span<char> dest, out int written)
    {
        written = 0;
        if (value < 0 || dest.Length == 0) return false;

        Span<char> tmp = stackalloc char[16];
        int len = 0;
        do
        {
            tmp[len++] = (char)('0' + value % 10);
            value /= 10;
        } while (value > 0);

        if (len > dest.Length) return false;

        // 倒着写回目标 Span
        for (int i = 0; i < len; i++)
            dest[i] = tmp[len - 1 - i];

        written = len;
        return true;
    }
}`

const outputExample2 = `$ dotnet run
10,20,30,40,50,60,70,80
10,20,-1,-1,-1,-1,70,80
70,80
123456
5,4,3,2,1`

const codeStackOnly = `using System;
using System.Threading.Tasks;

// ❌ 2. 在 async 方法里跨 await 持有 Span
// static async Task BadAsync()
// {
//     byte[] arr = new byte[16];
//     Span<byte> span = arr;
//     await Task.Delay(10);
//     span[0] = 1;                     // 跨 await：Span 不能活这么久
// }

// ✅ 用 Memory<byte> 跨 await，await 之后再在同步方法里取 Span
static async Task GoodAsync()
{
    byte[] arr = new byte[16];
    Memory<byte> memory = arr;
    await Task.Delay(10);
    Process(memory);                     // 传 Memory 给同步方法
}

static void Process(Memory<byte> memory) => memory.Span[0] = 1;

// ❌ 3. 把 stackalloc 的 Span 返回给调用方：编译错误 CS8352
// static Span<int> BadReturn()
// {
//     Span<int> local = stackalloc int[4];
//     return local;                    // 返回后栈帧销毁，引用悬空
// }

// ✅ 由调用方提供缓冲区
static void FillInto(Span<int> target)
{
    Span<int> local = stackalloc int[4];
    local[0] = 42;
    local.CopyTo(target);
}

// ❌ 1. 作为类字段：编译错误 CS8345
// public class BadHolder { public Span<byte> Buffer { get; set; } }

// ✅ 用 Memory<T> 存字段，使用时临时取 Span
public class BufferHolder
{
    public Memory<byte> Buffer { get; set; } = new byte[1024];

    public void Fill()
    {
        Span<byte> span = Buffer.Span;   // 仅在同步方法内有效
        span.Fill(1);
    }
}`

const codeMemoryBasics = `using System;
using System.Threading.Tasks;

public static class Program
{
    // 同步方法：可以自由使用 Span
    private static void DemoMemory()
    {
        // Memory<T> 是普通 struct：可以存字段、返回值、跨 await
        Memory<byte> buffer = new byte[16];
        Span<byte> slice = buffer.Span[4..12];   // 仅在当前同步方法内使用
        slice.Fill(0xAB);
        Console.WriteLine(buffer.Span[4]);       // 171
        Console.WriteLine(buffer.Span[11]);      // 171
        Console.WriteLine(buffer.Length);        // 16

        // Memory 切片零拷贝
        byte[] data = [1, 2, 3, 4, 5, 6];
        Memory<byte> mem = data;
        Memory<byte> part = mem[2..5];           // [3, 4, 5]
        part.Span[0] = 30;
        Console.WriteLine(string.Join(",", data)); // 1,2,30,4,5,6

        // string 只能得到 ReadOnlyMemory<char>
        ReadOnlyMemory<char> rom = "hello world".AsMemory(6);
        Console.WriteLine(rom.Span.ToString());  // world
    }

    // 异步方法：参数/局部变量可以持有 Memory，但不能持有 Span
    private static async Task ConsumeAsync(ReadOnlyMemory<char> text)
    {
        await Task.Delay(1);                 // 挂起期间 Memory 安全地存在状态机里
        Console.WriteLine(ParseLength(text));
    }

    private static int ParseLength(ReadOnlyMemory<char> text)
    {
        ReadOnlySpan<char> span = text.Span; // 同步方法里取 Span 使用
        return span.Trim().Length;
    }

    public static async Task Main()
    {
        DemoMemory();
        await ConsumeAsync("  C# Span  ".AsMemory()); // 7
    }
}`

const codeExample3 = `using System;
using System.Buffers;
using System.IO;
using System.Text;
using System.Threading.Tasks;

public static class Program
{
    public static async Task Main()
    {
        string path = Path.Combine(Path.GetTempPath(), "span-demo.txt");
        await File.WriteAllTextAsync(path, "C# Span 实战\\n第二行：零分配读取\\n最后一行\\n");

        await using (FileStream fs = File.OpenRead(path))
        {
            // 从池里借一块缓冲区（可能比请求的大），用完必须归还
            byte[] rented = ArrayPool<byte>.Shared.Rent(4096);
            try
            {
                // Memory<byte> 可以安全跨越 await
                int read = await fs.ReadAsync(rented.AsMemory(0, 4096));

                // 注意：Rent 返回的数组可能更长，有效数据只有 [0, read) 这一段
                int lines = CountLines(rented.AsMemory(0, read));
                Console.WriteLine($"读取 {read} 字节，共 {lines} 行");
                Console.WriteLine($"首行: {FirstLine(rented.AsMemory(0, read))}");
            }
            finally
            {
                // 敏感数据可传 clearArray: true 清零后再归还
                ArrayPool<byte>.Shared.Return(rented);
            }
        }

        // Windows 下文件句柄释放后才能删除
        File.Delete(path);
    }

    // 同步方法内部可以自由使用 Span（异步方法把 Memory 传进来）
    private static int CountLines(ReadOnlyMemory<byte> memory)
    {
        ReadOnlySpan<byte> data = memory.Span;
        int count = 0;
        foreach (byte b in data)
            if (b == (byte)'\\n') count++;
        return count;
    }

    private static string FirstLine(ReadOnlyMemory<byte> data)
    {
        ReadOnlySpan<byte> span = data.Span;   // 从 Memory 拿 Span，仅在此同步方法内
        int idx = span.IndexOf((byte)'\\n');
        ReadOnlySpan<byte> line = idx >= 0 ? span[..idx] : span;
        return Encoding.UTF8.GetString(line);
    }
}`

const outputExample3 = `$ dotnet run
读取 56 字节，共 3 行
首行: C# Span 实战`

const codeBenchmark = `using System;
using System.Diagnostics;

// 局部微基准：先预热，再测「当前线程在托管堆分配了多少字节」
static long AllocatedBytes(Action action)
{
    action();                                   // 预热：触发 JIT 编译
    long before = GC.GetAllocatedBytesForCurrentThread();
    action();
    return GC.GetAllocatedBytesForCurrentThread() - before;
}

static int ParseSplit(string text)
{
    int total = 0;
    foreach (string part in text.Split(','))
        total += int.Parse(part);
    return total;
}

static int ParseSpan(string text)
{
    ReadOnlySpan<char> rest = text.AsSpan();
    int total = 0;
    while (!rest.IsEmpty)
    {
        int comma = rest.IndexOf(',');
        total += int.Parse(comma >= 0 ? rest[..comma] : rest);
        rest = comma >= 0 ? rest[(comma + 1)..] : ReadOnlySpan<char>.Empty;
    }
    return total;
}

string line = "1,2,3,4,5,6,7,8,9,10";
Console.WriteLine($"Split 分配: {AllocatedBytes(() => ParseSplit(line))} 字节");
Console.WriteLine($"Span  分配: {AllocatedBytes(() => ParseSpan(line))} 字节");

// 计时思路：Stopwatch 粗测；正式比较请用 BenchmarkDotNet
var sw = Stopwatch.StartNew();
for (int i = 0; i < 100_000; i++)
{
    _ = ParseSpan(line);
}
sw.Stop();
Console.WriteLine($"Span x100000: {sw.ElapsedMilliseconds} ms");`

const outputBenchmark = `$ dotnet run -c Release
Split 分配: 352 字节      ← 数组 + 10 个 string，具体数随运行时而变
Span  分配: 0 字节        ← 全程无堆分配
Span x100000: 38 ms       ← 粗测值，仅供量级参考`

const codeBenchmarkDotNet = `using System;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]                    // 输出 Allocated 列
public class ParseBench
{
    private readonly string _line = "1,2,3,4,5,6,7,8,9,10";

    [Benchmark(Baseline = true)]
    public int Split()
    {
        int total = 0;
        foreach (string part in _line.Split(','))
            total += int.Parse(part);
        return total;
    }

    [Benchmark]
    public int Span()
    {
        ReadOnlySpan<char> rest = _line.AsSpan();
        int total = 0;
        while (!rest.IsEmpty)
        {
            int comma = rest.IndexOf(',');
            total += int.Parse(comma >= 0 ? rest[..comma] : rest);
            rest = comma >= 0 ? rest[(comma + 1)..] : ReadOnlySpan<char>.Empty;
        }
        return total;
    }
}

// 项目引用 BenchmarkDotNet 后执行：
// BenchmarkRunner.Run<ParseBench>();
//
// 典型结果（Release）：
// | Method | Mean      | Ratio | Allocated |
// |------- |----------:|------:|----------:|
// | Split  | 120.0 ns  | 1.00  |     696 B |
// | Span   |  35.0 ns  | 0.29  |         - |`

const codeExample4 = `using System;

public static class Program
{
    public static void Main()
    {
        // 模拟从 Socket 读到的第一行请求
        string requestLine = "GET /api/orders?id=42 HTTP/1.1";
        ReadOnlySpan<char> line = requestLine.AsSpan();

        // 第一个空格：分隔 method 与后面部分
        int sp1 = line.IndexOf(' ');
        if (sp1 <= 0 || sp1 == line.Length - 1)
        {
            Console.WriteLine("400 Bad Request");
            return;
        }
        ReadOnlySpan<char> method = line[..sp1];
        ReadOnlySpan<char> rest = line[(sp1 + 1)..];

        // 第二个空格：分隔 target 与 version
        int sp2 = rest.IndexOf(' ');
        if (sp2 <= 0 || sp2 == rest.Length - 1)
        {
            Console.WriteLine("400 Bad Request");
            return;
        }
        ReadOnlySpan<char> target = rest[..sp2];
        ReadOnlySpan<char> version = rest[(sp2 + 1)..];

        // target 再按 ? 拆成 path 和 query
        int q = target.IndexOf('?');
        ReadOnlySpan<char> path = q >= 0 ? target[..q] : target;
        ReadOnlySpan<char> query = q >= 0 ? target[(q + 1)..] : ReadOnlySpan<char>.Empty;

        Console.WriteLine($"method={method.ToString()}");
        Console.WriteLine($"path={path.ToString()}");
        Console.WriteLine($"query={query.ToString()}");
        Console.WriteLine($"version={version.ToString()}");

        // 比较、前缀判断全部零分配
        if (method.SequenceEqual("GET"))
            Console.WriteLine("路由到查询处理器");
        Console.WriteLine(path.StartsWith("/api/orders"));
    }
}`

const outputExample4 = `$ dotnet run
method=GET
path=/api/orders
query=id=42
version=HTTP/1.1
路由到查询处理器
True`

const codeMistakes = `using System;
using System.IO;
using System.Threading.Tasks;

// ❌ 2. 在 async 方法里声明 Span 并跨 await
// static async Task ReadBadAsync(Stream s)
// {
//     byte[] buf = new byte[1024];
//     Span<byte> span = buf;
//     await s.ReadAsync(buf);
//     Console.WriteLine(span[0]);      // 跨 await 不允许
// }

// ✅ 用 Memory<byte> 跨 await，解析放到同步方法里
static async Task ReadGoodAsync(Stream s)
{
    byte[] buf = new byte[1024];
    int n = await s.ReadAsync(buf.AsMemory(0, buf.Length));
    Console.WriteLine(ParseFirstByte(buf.AsMemory(0, n)));
}
static byte ParseFirstByte(ReadOnlyMemory<byte> data) => data.Span[0];

// ❌ 3. 返回局部 stackalloc 的 Span → 编译错误 CS8352
// static Span<int> Bad() { Span<int> s = stackalloc int[4]; return s; }
// ✅ 让调用方传入缓冲区
static void Good(Span<int> dest) => dest[0] = 1;

// ❌ 4. ArrayPool 常见错误集合（伪代码）
// var arr = ArrayPool<byte>.Shared.Rent(1024);
// int n = await stream.ReadAsync(arr);            // 不知道有效长度
// ArrayPool<byte>.Shared.Return(arr);
// Process(arr[..1024]);                           // 归还后还读 = 数据竞争
// ✅ 正确姿势：
// var arr = ArrayPool<byte>.Shared.Rent(1024);
// try { int n = await stream.ReadAsync(arr.AsMemory(0, 1024)); Process(arr.AsMemory(0, n)); }
// finally { ArrayPool<byte>.Shared.Return(arr); }

// ❌ 5. 在热循环里把每个切片 ToString()/ToArray()，等于放弃零分配
// foreach (var token in tokens) { var s = token.ToString(); ... }  // 每个都分配
// ✅ 直接在 Span 上比较 / TryParse；只在最终输出边界物化

// ❌ 1. 想用 Span 当字段 → 编译错误 CS8345
// public class BadParser { private Span<char> _buffer; }

// ✅ 字段用 Memory<T> / ReadOnlyMemory<T>
public class Parser
{
    private Memory<char> _buffer = new char[256];
    public void Reset() => _buffer.Span.Clear();
}`

// 说明：codeMistakes 中注释掉的错误写法仅用于展示编译错误，实际项目中请勿保留
</script>

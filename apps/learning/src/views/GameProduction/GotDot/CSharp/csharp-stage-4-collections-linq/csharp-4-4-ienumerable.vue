<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🔁 IEnumerable 与 yield</h1>
          <p class="text-sm text-slate-500 mt-1">遍历协议 · foreach 原理 · yield return / yield break · 状态机与延迟执行 · 自定义可枚举类型 · 继承体系与坑</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段4 · 第4节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要 IEnumerable -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 IEnumerable：统一的遍历协议
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数组、List、Dictionary、HashSet、Queue、Stack、HashSet……它们在内存里长得完全不一样，却都能写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code>，也都能直接调用 LINQ 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select</code>。原因就是它们共享同一个抽象：<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code></strong>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>（可枚举）</strong>：只有一个方法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt; GetEnumerator()</code>。它的含义是「我能发给你一个从头开始的游标」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt;</code>（枚举器 / 游标）</strong>：有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Current</code>（当前元素）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code>（前进一格，返回是否还有元素）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code>（释放资源）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>两者都是<strong>协变</strong>的（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">out T</code>），所以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;string&gt;</code> 可以当作 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;object&gt;</code> 使用。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="commonInterfaceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="commonInterfaceOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>IEnumerable</strong> 像一座「可以借阅的书架」，<strong>IEnumerator</strong> 像你借来的「一枚书签」。每次 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">foreach</code> 都会向书架借<strong>一枚全新的书签</strong>，从第一本书开始逐本往后翻（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">MoveNext</code>），书签当前指着的书就是 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">Current</code>。所以同一个书架可以被不同人同时各拿一枚书签翻（多次枚举互不干扰），也可以只翻两页就还回去（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">break</code> + Dispose）。<br/>
          注意：<strong>书架本身不是书</strong>——IEnumerable 存的是「怎么遍历」的规则，而不是把结果数据全装出来。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JavaScript 的<strong>可迭代协议</strong>和它几乎一一对应：实现了 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[Symbol.iterator]()</code> 的对象（即 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Iterable</code>）≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code>；每次调用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[Symbol.iterator]()</code> 返回的迭代器对象（有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">next()</code> 返回 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">{ value, done }</code>）≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IEnumerator&lt;T&gt;</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">for...of</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">foreach</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">function*</code> 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">yield</code> ≈ C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">yield return</code>。差别：JS 的 generator 对象通常<strong>只能消费一次</strong>，而 C# 的迭代器方法每次 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">foreach</code> 都会新建一个状态机实例，可以反复枚举。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">for range</code> 能遍历 slice、map、string、channel，但它是<strong>编译器内建</strong>的语法，没有统一的「可枚举接口」。Go 1.23 引入了 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">iter.Seq[V]</code>（一个接受 yield 回调的函数类型），才在语言层面有了和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code> 对标的「可遍历抽象」。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Reader</code> 也常被拿来类比 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;byte&gt;</code>：都是「按需拉取 + 小接口 + 多种实现」，但 Reader 是一次一个字节块、有错误返回值的流式读取，IEnumerable 则强调逐个元素的顺序遍历。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">foreach</code> 其实<strong>不强制要求</strong>实现 IEnumerable：编译器按「模式」查找公开的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">GetEnumerator()</code>，只要它返回一个有 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">MoveNext()</code> 和 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Current</code> 的对象就能编译（数组和 string 就是特例）。但实现 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 才能真正接入 LINQ、集合表达式、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">yield</code> 生态和所有泛型算法。</p>
        </aside>
      </section>

      <!-- 2. foreach 原理 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          foreach 的底层展开
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 只是语法糖。编译器会把它改写成「拿枚举器 → try / while(MoveNext) → finally Dispose」的结构；如果实现了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code>，即使循环里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">break</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return</code> 或抛异常，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 也一定会被调用。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="foreachExpandCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="foreachExpandOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>GetEnumerator()</strong>：向集合要一个「全新的游标」，游标初始指向第一个元素之前。</li>
          <li><strong>MoveNext()</strong>：把游标向前挪一格；返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">true</code> 表示落到了有效元素上，返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">false</code> 表示到底了、循环结束。</li>
          <li><strong>Current</strong>：读取游标当前落点的元素，赋值给循环变量（只读副本，改循环变量不会改集合）。</li>
          <li><strong>回到第 2 步</strong>，没到底就一直重复。</li>
          <li><strong>Dispose()</strong>：无论正常结束、break 还是异常，离开循环时都在 finally 里释放游标持有的资源（例如文件句柄、数据库游标）。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach</code> 里直接修改正在遍历的集合（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List.Add</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Remove</code> 等），下一次 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MoveNext</code> 时枚举器会检测到版本号变化并抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>（上面示例已复现）。正确做法：要边遍历边删，用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">for</code> 倒序循环、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">RemoveAll</code>，或先把要删的元素收集到新列表再统一删。</p>
        </aside>
      </section>

      <!-- 3. yield return / yield break -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          yield return / yield break
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          自己手写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator</code> 又长又繁琐。C# 2.0 起提供了「迭代器方法」：方法返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt;</code>，方法体里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return 值</code> 产出一个元素并<strong>暂停</strong>，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield break</code> 提前结束迭代。编译器会替你生成整个状态机类。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>调用方法 ≠ 执行方法体</strong>：调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Countdown(4)</code> 只返回一个状态机对象，方法体一行都没跑；第一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code> 才真正开始执行，跑到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code> 就「挂起」，把控制权交还调用方。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>yield return</strong>：产出当前值并记住执行到哪一行、所有局部变量值；下次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code> 从<strong>下一行</strong>继续。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>yield break</strong>：相当于「提前 return」，告诉枚举器没有更多元素了。即使不写，方法走到末尾也会自动结束。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="yieldCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="yieldOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">编译器生成了什么</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Countdown</code> 会被编译器改造成一个隐藏类，大致逻辑如下（示意，不是真实 IL）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="stateMachinePseudoCode" title="编译器生成的等价物（示意）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>局部变量（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">from</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">i</code>）被提升为<strong>字段</strong>，否则暂停再恢复时值就丢了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">state</code> 整数记录「我停在哪个 yield 后面」，每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext</code> 用 switch 跳到上次暂停处继续。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>状态初值是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Before(0)</code>：第一次 MoveNext 从方法开头跑；结束后变成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">After(-1)</code>，再 MoveNext 永远返回 false。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>如果方法体里有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/finally</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 会负责执行 finally 并清理状态机。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">yield return</code> 有语法限制（编译错误 CS1626 / CS1631）：<strong>不能写在带 catch 的 try 块里</strong>，也不能写在 catch 或 finally 块里；但可以写在<strong>只有 finally 的 try 块</strong>里（编译器需要在迭代器被 Dispose 时执行 finally）。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">yield</code> 不能出现在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">unsafe</code> 块或 lambda 中。想过滤异常，把 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">try/catch</code> 放到迭代器方法外层，或者用一个普通方法先生成数据再 yield。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield return</code> 与 Go 1.23 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">iter.Seq[V]</code> 思路最接近：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func(yield func(V) bool)</code> 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield(v)</code> 返回 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">bool</code>，调用方 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">break</code> 时返回 false —— 对应 C# 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">foreach</code> 提前 break 触发 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Dispose</code>，让迭代器里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">finally</code> 执行。早期 Go 习惯用「goroutine + channel」模拟生成器，但那样有协程和 channel 开销、还要小心泄露；<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">iter.Seq</code> 就是更轻量的官方答案——就像 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield</code> 不用起线程一样。
          </p>
        </aside>
      </section>

      <!-- 4. 状态机与延迟执行 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          状态机与延迟执行
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「延迟执行（deferred execution）」是理解 LINQ 与迭代器的钥匙：<strong>迭代器方法的代码不在调用时运行，而在枚举时运行；每次枚举都会重新运行一遍。</strong>看下面的时间线，注意哪些日志在「还没开始 foreach」时就已经出现。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="stateMachineCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="stateMachineOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">状态机执行流程</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>调用 Steps()</strong>：只 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 一个状态机实例，字段 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">state = 0</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Current = default</code>。方法体里的 Console.WriteLine 一次都没执行。</li>
          <li><strong>第一次 foreach → GetEnumerator()</strong>：返回状态机自身（首次时 state 仍为 0）。</li>
          <li><strong>MoveNext() #1</strong>：state 为 0，进入方法开头，打印「开始执行」，执行到第一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return "第一步"</code>：设置 Current，state = 1，返回 true。</li>
          <li><strong>调用方读取 Current</strong>，打印「收到: 第一步」。</li>
          <li><strong>MoveNext() #2</strong>：switch 看 state = 1，直接跳到第一个 yield 的下一行，打印「从 yield 处恢复」，到第二个 yield：Current = "第二步"，state = 2，返回 true。</li>
          <li><strong>MoveNext() #3</strong>：state = 2，跳到第二个 yield 之后，打印「再次恢复」，方法自然结束，state = -1，返回 false，循环结束。</li>
          <li><strong>第二次 foreach</strong>：如果再调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">steps.GetEnumerator()</code>，C# 的迭代器对象在「已完成」之后会返回一个<strong>新的状态机</strong>（或重新初始化），于是一切从头再来——这就是为什么同一个查询可以被遍历多次、也为什么副作用会被执行多次。</li>
        </ol>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          延迟执行像<strong>自动售货机</strong>：按下选品（调用方法 / 构造查询）时，机器只是确认「这个能出货」，并没有把货掉出来；你真正伸手去取（开始 foreach / MoveNext），它才一瓶一瓶往外吐。而每次你重新选一次，它都会重新执行一遍出货流程。<br/>
          也可以把迭代器想成<strong>流水线传送带</strong>：上游只在你需要下一个零件时（MoveNext 被调用）才加工一个，绝不提前把成千上万个零件全堆在仓库里——这就是它能处理「无限序列」的原因。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>异常也会被延迟！迭代器方法里抛出的异常，<strong>在调用方法时不会发生</strong>，而是在 foreach 枚举到那一行时才抛出，栈跟踪里看到的是调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">MoveNext()</code> 的位置，排查起来很反直觉。如果参数校验失败必须<strong>立刻</strong>报错（fail-fast），就把迭代器拆成两层：外层普通方法校验参数，内层私有迭代器方法写 yield；或者在方法开头先做校验（注意校验代码同样会延迟到首次 MoveNext 执行，需要真正即时校验时用非迭代器包装方法）。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>因为延迟执行，<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 适合表达「待遍历的计算流」（大数据量、流式过滤、无限序列、分页读取），<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 适合表达「已经算好的快照」（需要多次访问、随机索引或 Count）。选择时先问：这份数据会被枚举几次？会不会在枚举前被修改？</p>
        </aside>
      </section>

      <!-- 5. 自定义可枚举类型 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          自定义可枚举类型：环形缓冲区 RingBuffer
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          想让自己写的类型支持 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 和 LINQ，只需实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>。泛型接口继承自非泛型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable</code>，所以<strong>两个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator</code> 都要实现</strong>；标准写法是用 yield 写泛型版，再显式实现非泛型版转发过去。下面这个环形缓冲区按「从最旧到最新」的逻辑顺序产出元素，不受内部数组下标绕回的影响。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="ringBufferCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ringBufferOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么必须显式实现非泛型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator IEnumerable.GetEnumerator()</code>？</strong>接口 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt; : IEnumerable</code> 继承了它；显式实现可以避免调用方写出非泛型的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator()</code> 而拿到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code>，也避免两个同名方法冲突。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt;</code> 时可以直接用 yield？</strong>C# 迭代器方法允许返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt;</code>（以及非泛型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator</code>）。此时每次调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator()</code> 都会得到新的状态机实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>逻辑顺序 vs 存储顺序</strong>：遍历时每次调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 都从 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_start</code> 开始按 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count</code> 取模前进，不暴露内部数组真实布局。封装的价值就在这里。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>日常开发中，<strong>优先写「返回 IEnumerable 的 yield 方法」而不是手写集合类</strong>——过滤、分页、读取大文件、生成序列，一个 yield 方法十行就搞定了。只有当你确实要定义一个新的容器类型（像 RingBuffer 这样自己管理存储）时，才需要实现 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code>。实现时记得：泛型 + 非泛型两个 GetEnumerator 都提供、用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">yield</code> 生成枚举器、不要在枚举期间修改内部数据（否则行为未定义）。</p>
        </aside>
      </section>

      <!-- 6. 继承体系 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          ICollection / IList / IReadOnlyList 继承体系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          除了「能遍历」的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，BCL 还按「能力」逐层叠加了多个集合接口。搞清它们谁继承谁、各自暴露什么能力，就能写出更通用、也更安全的 API 签名。
        </p>
        <div class="mb-4">
          <Code language="text" :code="hierarchyDiagram" :hiddenToolbar="true" title="集合接口继承关系" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">新增能力</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型实现</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IEnumerable&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">GetEnumerator，只读遍历</td>
                <td class="px-4 py-2 border border-slate-200">所有集合、yield 方法、LINQ 查询</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">ICollection&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">Count、Add、Remove、Contains、Clear、CopyTo、IsReadOnly</td>
                <td class="px-4 py-2 border border-slate-200">List、HashSet、LinkedList、Queue（部分只读语义）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IList&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">索引器 this[int]、IndexOf、Insert、RemoveAt</td>
                <td class="px-4 py-2 border border-slate-200">List、数组（修改方法抛异常）</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IReadOnlyCollection&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">Count（只读）</td>
                <td class="px-4 py-2 border border-slate-200">List、HashSet、Queue、Stack、ReadOnlyCollection</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IReadOnlyList&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">只读索引器 this[int]</td>
                <td class="px-4 py-2 border border-slate-200">List、数组、ReadOnlyCollection</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IReadOnlyDictionary&lt;TKey, TValue&gt;</td>
                <td class="px-4 py-2 border border-slate-200">只读索引器、ContainsKey、TryGetValue、Keys、Values</td>
                <td class="px-4 py-2 border border-slate-200">Dictionary、ReadOnlyDictionary</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="hierarchyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="hierarchyOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个容易踩的坑——<br/>
          ① <strong>数组也实现 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IList&lt;T&gt;</code></strong>，但它是固定长度的：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Add</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Insert</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">RemoveAt</code> 都会在运行时抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">NotSupportedException</code>，所以 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IList&lt;T&gt;</code> 的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IsReadOnly</code> 对数组返回 true。<br/>
          ② <strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code> 只是「接口没暴露修改方法」，不是不可变快照</strong>：如上例，底层 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List</code> 被别的代码改了，只读视图看到的内容也会变。真正的数据不可变要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ImmutableList&lt;T&gt;</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ImmutableArray&lt;T&gt;</code>（System.Collections.Immutable 包）。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>设计 API 时遵循「<strong>输入要宽，输出要窄</strong>」：<br/>
          ① 参数只遍历一遍 → 收 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code>；<br/>
          ② 参数要多次遍历或取 Count / 索引 → 收 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IReadOnlyList&lt;T&gt;</code> 或 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IReadOnlyCollection&lt;T&gt;</code>；<br/>
          ③ 不要收 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">List&lt;T&gt;</code>，更不要轻易收 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IList&lt;T&gt;</code>（除非你确实要修改调用方的集合）；<br/>
          ④ 返回数据优先 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IReadOnlyList&lt;T&gt;</code>，避免把内部可变集合直接暴露出去被外部改坏。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这套继承体系很像 TypeScript 里的类型分层：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Iterable&lt;number&gt;</code>（能遍历）≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code>；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">readonly number[]</code>（只读数组）≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IReadOnlyList&lt;T&gt;</code>；而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">number[]</code> 在 TS 里可写，类似 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IList&lt;T&gt;</code>。区别是：TS 接口是编译期结构类型、运行时被擦除；C# 接口是运行时真实类型，数组也能被 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">is</code> 检查为 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IList&lt;T&gt;</code> 却在 Add 时抛异常（TS 不会给你这种运行时惊喜，因为类型在运行时不存在）。
          </p>
        </aside>
      </section>

      <!-- 7. 延迟执行的坑 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          延迟执行的坑：多次枚举与资源释放
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          延迟执行很强大，但也是实际项目里 bug 的高发区。最常见的三类问题：<strong>多次枚举</strong>导致重复计算 / 重复查库；<strong>源数据变化</strong>导致结果和预期不一致；<strong>忘记释放</strong>导致文件句柄或数据库连接泄露。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="pitfallCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="pitfallOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          再看资源释放：迭代器里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/finally</code> 打开文件或数据库游标时，必须在枚举结束（包括 break 提前退出）时调用枚举器的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 才会执行 finally。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 会自动帮你调用；但如果你手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator()</code>，就必须自己 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="resourceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="resourceOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 1 · 多次枚举</strong>：一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 在方法里被遍历两次（比如先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count()</code> 再 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code>，或先 Any 再遍历），每次都会重新执行查询。如果它是 EF Core 查询，就是两次数据库往返；如果是复杂计算，CPU 白白翻倍。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 2 · 可变数据源</strong>：查询对象只保存「怎么算」，不保存结果。定义查询后修改源集合，枚举时看到的是修改后的内容。需要一致结果时要在固定时间点物化。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 3 · 闭包捕获变量</strong>：LINQ 查询里引用的局部变量是<strong>延迟读取</strong>的。循环中构造多个查询并共享同一个循环变量时，所有查询在最后枚举时都会看到变量的最终值（需要用局部副本固定，或每个查询立即 ToList）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 4 · 资源释放</strong>：迭代器内有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> 时，只能靠枚举器的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose</code> 清理；手动枚举不 Dispose 就会泄漏。永远用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 包住手动枚举器。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>如果一个 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 被返回给调用方、又会被多次枚举，<strong>要么在方法内部先 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ToList()</code> 物化一次</strong>，<strong>要么把返回类型改成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code></strong> 明确告诉调用方「这是算好的快照」。尤其不要在同一个方法里先 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">if (!query.Any()) return;</code> 再 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach (var x in query)</code>——两次查询、两次 IO。同理，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Count() &gt; 0</code> 和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Any()</code> 在延迟序列上都可能触发枚举，后者找到第一个就停、更划算。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">for range</code> 遍历 slice 时拿到的是长度固定的快照副本，循环里改 slice 不会让迭代器行为错乱（但元素本身是共享底层数组的，仍可能被改）；而遍历 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">chan</code> 只能消费<strong>一次</strong>，元素被取走就没了，且必须有人 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">close</code> 才会结束，提前 break 时不会自动关闭 channel——这类似 C# 手动枚举忘了 Dispose 的「资源没收尾」。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">iter.Seq</code> 则和 C# 迭代器一样是「每次调用重新生成」，需要多次使用时可重复 range；如果在 Seq 里开了文件，靠 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer f.Close()</code> + 调用方 break 时 yield 返回 false 让函数提前返回，效果等同 C# 的 finally + Dispose。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Visual Studio / ReSharper / .NET 分析器都有「Possible multiple enumeration of IEnumerable」检查，看到这个警告要认真处理：确认是否需要物化、是否应改签名。写公开 API 时，用精确的返回类型（<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code> 表快照、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 表流式）本身就是最好的文档。</p>
        </aside>
      </section>

      <!-- 8. 与 Go range / 通道的对比 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          与 Go range / 通道的对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「逐个处理一串元素」是后端最常见的模式之一。C# 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code>（拉模式：调用方主动要下一个），Go 传统上靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">range</code> 遍历内置容器或 channel（推模式 / 阻塞同步）。两者看问题的角度不同，理解差异能帮你跨语言迁移。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# IEnumerable&lt;T&gt; / yield</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go range（slice / map）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go channel</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 1.23 iter.Seq</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">驱动方式</td>
                <td class="px-4 py-2 border border-slate-200">拉（调用方 MoveNext）</td>
                <td class="px-4 py-2 border border-slate-200">编译器内建遍历</td>
                <td class="px-4 py-2 border border-slate-200">收发阻塞同步</td>
                <td class="px-4 py-2 border border-slate-200">推（yield 回调）</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可否多次遍历</td>
                <td class="px-4 py-2 border border-slate-200">可以，每次重新执行</td>
                <td class="px-4 py-2 border border-slate-200">可以（重新 range）</td>
                <td class="px-4 py-2 border border-slate-200">不可以，元素出队即消失</td>
                <td class="px-4 py-2 border border-slate-200">视实现，工厂函数通常可重复</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">提前停止</td>
                <td class="px-4 py-2 border border-slate-200">break → Dispose → finally</td>
                <td class="px-4 py-2 border border-slate-200">break 直接跳出</td>
                <td class="px-4 py-2 border border-slate-200">break 后需自行 close/取消</td>
                <td class="px-4 py-2 border border-slate-200">yield 返回 false，生成方 return</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误处理</td>
                <td class="px-4 py-2 border border-slate-200">抛异常（延迟到枚举时）</td>
                <td class="px-4 py-2 border border-slate-200">手动检查，无异常机制</td>
                <td class="px-4 py-2 border border-slate-200">通过额外 channel/errgroup 传递</td>
                <td class="px-4 py-2 border border-slate-200">迭代器可返回 (T, error) 元组</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">惰性 / 无限流</td>
                <td class="px-4 py-2 border border-slate-200">容易（yield + Take）</td>
                <td class="px-4 py-2 border border-slate-200">需要已有容器</td>
                <td class="px-4 py-2 border border-slate-200">容易（生产者 goroutine）</td>
                <td class="px-4 py-2 border border-slate-200">容易（yield）</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">并发语义</td>
                <td class="px-4 py-2 border border-slate-200">本身无线程安全语义</td>
                <td class="px-4 py-2 border border-slate-200">无</td>
                <td class="px-4 py-2 border border-slate-200">天生并发安全、可做 worker 池</td>
                <td class="px-4 py-2 border border-slate-200">无（需自己同步）</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 1.23 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">iter.Seq[V]</code> 是语言官方对「自定义可遍历序列」的回应：它就是一个函数类型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">func(yield func(V) bool)</code>，调用方用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">for v := range seq</code> 遍历。看这段 Go 代码，你会立刻想到 C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code>：
        </p>
        <div class="mb-4">
          <Code language="go" :code="goSeqCode" title="main.go" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="goSeqOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拉 vs 推</strong>：C# 的迭代器是拉模式——调用方每调一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code>，迭代器才往前走一步；Go 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">iter.Seq</code> 是推模式——生成方主动调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield(v)</code>，调用方用返回值 false 表达「我不要了」。两者对外表现几乎一样：都是按需生成、都能提前停止、都不需要把全部元素放进内存。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>协程模型差异</strong>：C# 迭代器的暂停/恢复由编译器生成的状态机模拟，一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 通常只分配一个状态机对象，没有线程开销；如果用 Go 的 goroutine + channel 实现生成器，每次迭代都涉及协程调度与 channel 通信，量大时开销明显。Go 1.23 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">iter.Seq</code> 正是为了避免为「写个迭代器」就动用协程和 channel。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与 channel 的适用场景</strong>：需要<strong>并发生产者/消费者、背压、流水线并行</strong>时，Go 用 channel，C# 对应 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Threading.Channels.Channel&lt;T&gt;</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await foreach</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadAllAsync()</code>；只是<strong>同步地按需生成序列</strong>时，C# 用 yield / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，Go 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">iter.Seq</code>——杀鸡不用牛刀。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          把两张表对应起来：<br/>
          <strong>Go slice range</strong> ≈ C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">List&lt;T&gt;</code> / 数组的 foreach（已有全部元素，零成本顺序访问）；<br/>
          <strong>Go map range</strong> ≈ C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Dictionary&lt;TKey, TValue&gt;</code> 的 foreach（顺序不保证，Go 还故意随机化起始位置，C# 也不应依赖顺序）；<br/>
          <strong>Go channel range</strong> ≈ C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Channel&lt;T&gt;.ReadAllAsync()</code>（阻塞式、一次性、close/Complete 才结束）；<br/>
          <strong>Go 1.23 iter.Seq</strong> ≈ C# <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code> + yield（惰性、可提前终止、无并发开销）。<br/>
          所以看到 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">for v := range seq</code>，脑子里可以自动翻译成 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">foreach (var v in seq)</code>；看到 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield return</code>，可以想成 Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">yield(v)</code> 后检查返回值。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>拉模式（IEnumerable）</strong>像你去图书馆按需取书：你走到书架前（MoveNext），拿到一本（Current），不来拿书架就不动。<br/>
          <strong>推模式（channel / iter.Seq）</strong>像快递员送货：货物到了就往你手里塞（yield / channel send），你不接（返回 false / 不读）他就得停下等你或把包裹退回去（close / context cancel）。<br/>
          两者的共同点是「不用一次性把整座图书馆搬回家」——这就是流式处理省内存的本质。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>IEnumerable&lt;T&gt; 是遍历契约</strong>：提供 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator()</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt;</code> 是游标，靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MoveNext()</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Current</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose()</code> 工作；LINQ、foreach、集合表达式都建立在这个协议上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>foreach 展开</strong>：GetEnumerator → try { while (MoveNext) 读 Current } → finally Dispose；遍历中改集合会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>yield</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code> 产出并暂停，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield break</code> 提前结束；编译器生成状态机类，局部变量变字段、state 记录暂停点；调用方法不执行方法体，首次 MoveNext 才开始。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>延迟执行</strong>：每次枚举重新执行查询；需要快照 / 要多次使用时先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToList()</code>；注意数据源变化、闭包变量、异常延迟、资源释放（手动枚举要 using）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>接口体系</strong>：IEnumerable → ICollection → IList；只读侧 IReadOnlyCollection → IReadOnlyList。输入参数尽量宽（IEnumerable / IReadOnlyList），输出尽量暴露只读接口；数组 implement IList 但修改抛异常；IReadOnlyList 是只读视图不是不可变快照。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自定义可枚举</strong>：实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 时泛型 + 非泛型 GetEnumerator 都要写；日常优先用 yield 迭代器方法而不是手写集合类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Go 对照</strong>：slice/map range ≈ 遍历现成集合；channel ≈ 并发队列（一次性 + 阻塞）；iter.Seq ≈ yield 的官方等价物（推模式、yield 返回 bool 对应提前 break）。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节 <strong>LINQ 基础（Where / Select / OrderBy）</strong>就是建立在本篇之上的：每一个 LINQ 扩展方法接收并返回 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，内部用延迟执行和迭代器串联，所以才能拼出「不产生中间集合」的查询管道。再往后，C# 8+ 的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code> + <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">await foreach</code> 把同样的思路搬到了异步流（第 6 阶段会讲）。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-4-3-queue-stack'" text="← 上一节：Queue / Stack / LinkedList" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-5-linq-basics'" text="下一节：LINQ 基础（Where / Select / OrderBy） →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 IEnumerable" },
  { id: "sec-2", name: "foreach 的底层展开" },
  { id: "sec-3", name: "yield return / yield break" },
  { id: "sec-4", name: "状态机与延迟执行" },
  { id: "sec-5", name: "自定义可枚举 RingBuffer" },
  { id: "sec-6", name: "ICollection / IList / IReadOnlyList" },
  { id: "sec-7", name: "延迟执行的坑" },
  { id: "sec-8", name: "与 Go range / 通道对比" },
  { id: "sec-9", name: "小结" },
]

const commonInterfaceCode = `using System;
using System.Collections.Generic;
using System.Linq;

int[] arr = { 1, 2, 3 };
List<string> names = new() { "Alice", "Bob", "Carol" };
var dict = new Dictionary<string, int> { ["a"] = 1 };
Queue<int> queue = new();
queue.Enqueue(9);

// 类型完全不同，但都能 foreach：因为它们都实现了 IEnumerable<T>
foreach (int x in arr) Console.Write(x + " ");
Console.WriteLine();
foreach (string n in names) Console.Write(n + " ");
Console.WriteLine();
foreach (KeyValuePair<string, int> kv in dict) Console.Write($"{kv.Key}={kv.Value} ");
Console.WriteLine();
foreach (int q in queue) Console.Write(q + " ");
Console.WriteLine();

// LINQ 也只认这个接口：任何 IEnumerable<T> 都能 Where / Select
var longNames = names.Where(n => n.Length > 3);
Console.WriteLine("长度大于3的名字: " + string.Join(",", longNames));

// 协变：IEnumerable<string> 可以赋给 IEnumerable<object>
IEnumerable<object> asObjects = names;
Console.WriteLine("协变后第一个: " + asObjects.First());`

const commonInterfaceOutput = `$ dotnet run
1 2 3
Alice Bob Carol
a=1
9
长度大于3的名字: Alice,Carol
协变后第一个: Alice`

const foreachExpandCode = `using System;
using System.Collections.Generic;

var fruits = new List<string> { "Apple", "Banana", "Cherry" };

// foreach 的等价展开：编译器生成类似的 while + try/finally
IEnumerator<string> e = fruits.GetEnumerator();
try
{
    while (e.MoveNext())
    {
        string fruit = e.Current;
        Console.WriteLine("吃到: " + fruit);
        if (fruit == "Banana")
            break;   // break 也会进入 finally，调用 Dispose
    }
}
finally
{
    e.Dispose();
}

// 在 foreach 里修改正在遍历的集合
var nums = new List<int> { 1, 2, 3 };
try
{
    foreach (int n in nums)
    {
        Console.WriteLine("遍历: " + n);
        if (n == 1)
            nums.Add(99);   // 下一次 MoveNext 时检测到版本变化
    }
}
catch (InvalidOperationException)
{
    Console.WriteLine("捕获到 InvalidOperationException：遍历期间不要修改集合");
}`

const foreachExpandOutput = `$ dotnet run
吃到: Apple
吃到: Banana
遍历: 1
捕获到 InvalidOperationException：遍历期间不要修改集合`

const yieldCode = `using System;
using System.Collections.Generic;

static IEnumerable<int> Countdown(int from)
{
    for (int i = from; i >= 1; i--)
    {
        if (i == 1)
        {
            Console.WriteLine("  到达底部：yield break");
            yield break;                    // 提前结束迭代
        }
        Console.WriteLine($"  生成 {i}");
        yield return i;                     // 产出一个值并暂停
    }
}

Console.WriteLine("1) 调用迭代器方法");
IEnumerable<int> seq = Countdown(4);
Console.WriteLine("2) 拿到 IEnumerable，但方法体还没执行");

Console.WriteLine("3) 开始 foreach");
foreach (int n in seq)
{
    Console.WriteLine($"消费 {n}");
}
Console.WriteLine("4) foreach 结束");`

const yieldOutput = `$ dotnet run
1) 调用迭代器方法
2) 拿到 IEnumerable，但方法体还没执行
3) 开始 foreach
  生成 4
消费 4
  生成 3
消费 3
  生成 2
消费 2
  到达底部：yield break
4) foreach 结束`

const stateMachinePseudoCode = `// 编译器把 Countdown 变成类似这样的状态机（示意）
sealed class CountdownStateMachine : IEnumerable<int>, IEnumerator<int>
{
    private int _state;        // 0 = Before, 1 = 暂停在第一个 yield, -1 = After
    private int _from;         // 原来的参数，提升为字段
    private int _i;            // 原来的局部变量，提升为字段
    private int _current;      // Current 返回的值

    public int Current => _current;

    public bool MoveNext()
    {
        switch (_state)
        {
            case 0:
                _from = 4;
                _i = _from;
                _state = 1;
                goto case 1;
            case 1:
                if (_i >= 1)
                {
                    if (_i == 1) { _state = -1; return false; }
                    _current = _i;
                    _state = 2;            // 记住：下次从 yield 后面继续
                    return true;           // 相当于 yield return _i
                }
                _state = -1;
                return false;
            case 2:
                _i--;                      // yield return 返回后继续循环
                _state = 1;
                goto case 1;
            default:
                return false;              // After：再也不会产出元素
        }
    }

    public IEnumerator<int> GetEnumerator() => new CountdownStateMachine();
    public void Dispose() { /* 若有 finally，在这里执行 */ }
}`

const stateMachineCode = `using System;
using System.Collections.Generic;

static IEnumerable<string> Steps()
{
    Console.WriteLine("  [状态机] 开始执行方法体");
    yield return "第一步";
    Console.WriteLine("  [状态机] 从 yield 处恢复");
    yield return "第二步";
    Console.WriteLine("  [状态机] 再次恢复，方法即将结束");
}

Console.WriteLine("A. 先只调用方法，不遍历");
var steps = Steps();
Console.WriteLine("B. 返回了 IEnumerable，此时 state = Before(0)");

Console.WriteLine("C. 第一次遍历");
foreach (string s in steps)
    Console.WriteLine("  收到: " + s);

Console.WriteLine("D. 第二次遍历（会从头再执行一遍！）");
foreach (string s in steps)
    Console.WriteLine("  收到: " + s);`

const stateMachineOutput = `$ dotnet run
A. 先只调用方法，不遍历
B. 返回了 IEnumerable，此时 state = Before(0)
C. 第一次遍历
  [状态机] 开始执行方法体
  收到: 第一步
  [状态机] 从 yield 处恢复
  收到: 第二步
  [状态机] 再次恢复，方法即将结束
D. 第二次遍历（会从头再执行一遍！）
  [状态机] 开始执行方法体
  收到: 第一步
  [状态机] 从 yield 处恢复
  收到: 第二步
  [状态机] 再次恢复，方法即将结束`

const ringBufferCode = `using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;

// 使用自定义的环形缓冲区：容量 3
var buffer = new RingBuffer<int>(3);
buffer.Enqueue(1);
buffer.Enqueue(2);
buffer.Enqueue(3);
buffer.Enqueue(4);   // 写满后覆盖最旧的 1

foreach (int x in buffer)
    Console.Write(x + " ");
Console.WriteLine();

// LINQ 扩展方法直接作用于任何 IEnumerable<T>
Console.WriteLine("最大值: " + buffer.Max());
Console.WriteLine("元素个数: " + buffer.Count);

// ===== 定义：实现 IEnumerable<T> 的环形缓冲区 =====
class RingBuffer<T> : IEnumerable<T>
{
    private readonly T[] _items;
    private int _start;                 // 当前最旧元素所在下标
    public int Count { get; private set; }

    public RingBuffer(int capacity) => _items = new T[capacity];

    public void Enqueue(T item)
    {
        int index = (_start + Count) % _items.Length;
        _items[index] = item;
        if (Count < _items.Length)
        {
            Count++;
        }
        else
        {
            _start = (_start + 1) % _items.Length;   // 扔掉最旧的，头指针后移
        }
    }

    // 迭代器方法：按从旧到新的逻辑顺序产出元素
    public IEnumerator<T> GetEnumerator()
    {
        for (int i = 0; i < Count; i++)
            yield return _items[(_start + i) % _items.Length];
    }

    // 非泛型 IEnumerable.GetEnumerator：显式实现，转发到泛型版本
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}`

const ringBufferOutput = `$ dotnet run
2 3 4
最大值: 4
元素个数: 3`

const hierarchyDiagram = `IEnumerable<T>                        只读体系
├── ICollection<T>                    IReadOnlyCollection<T>
│   │                                 └── IReadOnlyList<T>
│   └── IList<T>  ────────────────────────┘ (List<T> 同时实现两边)
│
└── 提供 GetEnumerator 方法

常用实现：
  T[]          → IList<T>, IReadOnlyList<T>（长度固定，Add/Remove 抛 NotSupportedException）
  List<T>      → 几乎全部接口
  HashSet<T>   → ICollection<T>, IReadOnlyCollection<T>（不实现 IList）
  Queue<T>     → IEnumerable<T>, IReadOnlyCollection<T>（不实现 ICollection<T>/IList）
  Dictionary   → ICollection<KeyValuePair<TKey,TValue>>, IReadOnlyDictionary<TKey,TValue>
  ReadOnlyCollection<T> → IList<T>, IReadOnlyList<T>（修改通过接口调用会抛异常）`

const hierarchyCode = `using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;

List<int> list = new() { 3, 1, 2 };

// 同一个 List，可用不同接口视角看待
IEnumerable<int> asEnumerable = list;         // 只能遍历
ICollection<int> asCollection = list;         // Count / Add / Remove / Contains
IList<int> asList = list;                     // 索引器 / Insert / RemoveAt
IReadOnlyList<int> asReadOnlyList = list;     // 只读索引器
IReadOnlyCollection<int> asReadOnlyCol = list;

Console.WriteLine($"IEnumerable 遍历: {string.Join(",", asEnumerable)}");
Console.WriteLine($"ICollection Count: {asCollection.Count}");
Console.WriteLine($"IList 索引[0]: {asList[0]}");
Console.WriteLine($"IReadOnlyList 索引[1]: {asReadOnlyList[1]}");

asList.Insert(1, 99);                         // 通过 IList 修改
Console.WriteLine($"插入后: {string.Join(",", list)}");

// 只读包装：接口不提供修改方法，但底层 list 变更会反映到视图
ReadOnlyCollection<int> wrapper = list.AsReadOnly();
list.Add(7);
Console.WriteLine($"只读包装看到底层变化: {string.Join(",", wrapper)}");
// wrapper.Add(8);                            // ❌ 编译错误：ReadOnlyCollection 没有 Add

// 数组实现 IList<T>，但大小固定，修改方法运行时抛异常
IList<int> arrayAsList = new[] { 1, 2, 3 };
Console.WriteLine($"数组 Count: {arrayAsList.Count}");
try
{
    arrayAsList.Add(4);
}
catch (NotSupportedException)
{
    Console.WriteLine("数组的 IList.Add 抛出 NotSupportedException");
}`

const hierarchyOutput = `$ dotnet run
IEnumerable 遍历: 3,1,2
ICollection Count: 3
IList 索引[0]: 3
IReadOnlyList 索引[1]: 1
插入后: 3,99,1,2
只读包装看到底层变化: 3,99,1,2,7
数组 Count: 3
数组的 IList.Add 抛出 NotSupportedException`

const pitfallCode = `using System;
using System.Collections.Generic;
using System.Linq;

var numbers = new List<int> { 1, 2, 3, 4 };

// 坑 1：LINQ 查询延迟执行，数据源变了，结果也跟着变
IEnumerable<int> evenQuery = numbers.Where(n => n % 2 == 0);
numbers.Add(6);
Console.WriteLine("延迟查询: " + string.Join(",", evenQuery));   // 2,4,6

// ✅ 需要固定快照时立刻 ToList() 物化
var snapshot = evenQuery.ToList();
numbers.Add(8);
Console.WriteLine("快照: " + string.Join(",", snapshot));        // 2,4,6

// 坑 2：重复枚举 = 整个查询重新执行
int executions = 0;
IEnumerable<int> doubled = numbers.Select(n =>
{
    executions++;
    return n * 2;
});
Console.WriteLine("第一次: " + string.Join(",", doubled));
Console.WriteLine("第二次: " + string.Join(",", doubled));
Console.WriteLine($"Select 实际执行了 {executions} 次");          // 6 个元素 × 2 遍 = 12`

const pitfallOutput = `$ dotnet run
延迟查询: 2,4,6
快照: 2,4,6
第一次: 2,4,6,8,12,16
第二次: 2,4,6,8,12,16
Select 实际执行了 12 次`

const resourceCode = `using System;
using System.Collections.Generic;

static IEnumerable<string> ReadLogs(string[] lines)
{
    try
    {
        foreach (string line in lines)
        {
            if (line.StartsWith("DEBUG")) continue;   // 过滤调试日志
            if (line == "END") yield break;           // 遇到结束标记提前终止
            yield return line;
        }
    }
    finally
    {
        // 真实场景这里是关闭文件 / 释放数据库游标
        Console.WriteLine("  [finally] 释放资源");
    }
}

var logs = new[]
{
    "INFO 服务启动",
    "DEBUG 连接池=10",
    "WARN 慢查询",
    "INFO 请求完成",
    "END",
    "INFO 不会读到",
};

Console.WriteLine("开始消费日志（只取到 WARN 就停）");
foreach (string line in ReadLogs(logs))
{
    Console.WriteLine("读到: " + line);
    if (line.StartsWith("WARN"))
    {
        Console.WriteLine("  调用方 break");
        break;   // foreach 退出时调用 Dispose，从而触发迭代器的 finally
    }
}
Console.WriteLine("消费结束");`

const resourceOutput = `$ dotnet run
开始消费日志（只取到 WARN 就停）
读到: INFO 服务启动
读到: WARN 慢查询
  调用方 break
  [finally] 释放资源
消费结束`

const goSeqCode = `package main

import (
	"fmt"
	"iter"
)

// Countdown 返回一个可遍历的序列：yield 返回 false 表示调用方 break 了
func Countdown(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := n; i >= 1; i-- {
			if !yield(i) {
				return // 调用方提前退出，立刻停止并清理
			}
		}
	}
}

func main() {
	for n := range Countdown(3) {
		fmt.Println(n)
	}
}`

const goSeqOutput = `$ go run main.go
3
2
1`
</script>

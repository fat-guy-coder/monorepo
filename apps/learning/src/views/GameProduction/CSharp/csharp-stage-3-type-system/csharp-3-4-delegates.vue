<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">📡 委托与事件</h1>
          <p class="text-sm text-slate-500 mt-1">delegate 声明与调用 · 多播委托 · Action/Func/Predicate · 事件 event 与发布订阅 · EventHandler/EventArgs · 观察者模式 · 内存泄漏防范</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段3 · 第4节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要委托 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要委托
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们让「类型」变成了参数，这一节要让<strong>「方法」也变成参数</strong>：把一段行为像 int、string 一样传来传去、存进变量、留到以后再执行。C# 里表示「方法的类型」的就是<strong>委托（delegate）</strong>——它规定方法长什么样（参数与返回值），任何符合这个长相的方法都能被装进去。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看没有委托时典型的「写死」写法：所有分支都挤在一个方法里，每新增一种行为（比如「学生 9 折」「满 200 减 30」），都得回来改这个方法本身，还很难单独测试某条规则：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="whyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="whyOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果能把「折扣计算」当成一个<strong>值</strong>传进去，调用方就可以在运行时任意组合、替换规则，而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ApplyDiscount</code> 本身一行都不用改。这和上一节泛型的思路一脉相承：<strong>把变化的部分参数化</strong>。委托也是后面 Lambda、LINQ、事件、依赖注入回调、异步编程的基础。</p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          委托像一张<strong>任务单</strong>：上面只写清楚「需要两个数字，返回一个数字」这种要求（签名），谁拿着单子都能填上自己会做的事（Add 或 Multiply）。<strong>多播委托</strong>像一份通知名单——你只要触发一次，名单上所有人从头到尾依次收到通知；<strong>事件</strong>像公众号订阅——读者只能关注或取关（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">+=</code> / <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">-=</code>），只有作者自己能发推送。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住一条主线：<strong>委托 = 方法的类型（签名契约）</strong>。你在 C# 里见到的回调、策略模式、LINQ 的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Where/Select</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">List.ForEach</code>、ASP.NET Core 的中间件与依赖注入工厂、事件处理，底层都是委托。日常 99% 的情况直接用内置的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Action</code> / <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Func</code> / <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Predicate</code>，只有在需要清晰的自定义名称、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">ref/out</code> 参数或事件签名时才自定义 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">delegate</code>。
          </p>
        </aside>
      </section>

      <!-- 2. delegate 声明与实例化 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          delegate 声明与实例化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delegate</code> 关键字声明一个委托类型，它看起来像一个没有方法体的方法签名：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delegate int BinaryOp(int a, int b);</code>。声明之后，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BinaryOp</code> 就是一个<strong>真正的类型</strong>——它继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MulticastDelegate</code>，而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MulticastDelegate</code> 又继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Delegate</code>。创建委托实例最常见的方式是<strong>方法组转换</strong>：直接把方法名赋给委托变量（C# 2+），编译器自动生成包装；也可以写老式的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new BinaryOp(Add)</code>，两者完全等价。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="delegateCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="delegateOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>声明类型</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delegate int BinaryOp(int a, int b);</code> 编译后生成一个继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MulticastDelegate</code> 的密封类，并规定 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Invoke(int, int)</code> 的签名。</li>
          <li><strong>绑定方法</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BinaryOp op = Add;</code> 检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add</code> 的签名是否匹配，然后创建一个委托对象，内部保存方法指针和可选的目标对象（实例方法时是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code>，静态方法时为 null）。</li>
          <li><strong>调用</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">op(3, 4)</code> 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">op.Invoke(3, 4)</code> 的简写，运行时跳转到绑定的方法执行。</li>
          <li><strong>重新绑定</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">op = Multiply;</code> 只是让变量指向新的委托对象，原 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add</code> 不受影响。</li>
          <li><strong>作为参数传递</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Execute(3, 4, Add)</code> 把方法当作值传进另一个方法，实现「行为可插拔」。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          TS 里写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">type BinaryOp = (a: number, b: number) =&gt; number</code>，然后 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const op: BinaryOp = add;</code>——概念和 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">delegate int BinaryOp(int a, int b)</code> 一样，都是「函数类型的变量」。区别在于：<strong>JS/TS 的函数是普通值，没有“多播”语义，也不能用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">+=</code> 组合</strong>（想要多个监听者得自己用数组或 EventEmitter）；C# 委托是专门设计的对象，天生支持调用列表、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">+=</code>/<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">-=</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Invoke</code>，还能被反射和序列化系统识别。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type BinaryOp func(a, b int) int</code> 和 C# 的 delegate 声明几乎一一对应；标准库里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sort.Slice(x, less func(i, j int) bool)</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">http.HandlerFunc</code> 都是「把函数当参数/类型」的典型。差别：Go 的 func 值同一时间只能指向一个函数，<strong>没有多播、没有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">+=</code></strong>，要维护一组监听者得自己写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">[]func(...)</code> 加 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.Mutex</code>；另外 Go 的 func 可以为 nil，调用前要判空，这倒和 C# 的委托判空很像。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>两个高频坑：① <strong>签名必须严丝合缝</strong>——参数类型/个数、返回值类型（以及 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ref/out</code> 修饰）不匹配会报编译错误 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CS0123</code>；② 委托变量可能为 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">null</code>，未赋值就调用会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">NullReferenceException</code>，声明时用可空类型 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">BinaryOp?</code> 并在调用前判空或使用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">op?.Invoke(...)</code>。还有个细节：委托对象是<strong>不可变</strong>的——每次 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">+=</code>/<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">-=</code> 都会创建一个新委托对象，所以多线程同时修改事件订阅需要额外同步。</p>
        </aside>
      </section>

      <!-- 3. 多播委托与内置委托 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          多播委托与 Action / Func / Predicate
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          多播委托（multicast delegate）内部维护一个<strong>调用列表</strong>（invocation list）。用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">+=</code> 把方法追加到列表末尾（底层是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Delegate.Combine</code>），用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-=</code> 从列表中移除（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Delegate.Remove</code>）。调用委托时，列表里的方法<strong>按添加顺序依次执行</strong>。两个关键语义要记牢：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回值只保留最后一个</strong>：如果委托有返回值，前面方法的结果会被丢弃，最终只拿到最后一个方法的结果；需要收集每个结果时必须用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetInvocationList()</code> 逐个调用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异常会中断后续订阅者</strong>：某个方法抛异常，后面的方法不会再执行，异常直接抛给调用方。所以订阅者内部应自行处理异常，或发布者显式遍历调用列表逐个 try/catch。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>移除要认「同一个实例」</strong>：把 lambda 存到变量里再加减没问题；如果两次写「长得一样」的 lambda，它们是两个不同的委托对象，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-=</code> 移不掉。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="multicastCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="multicastOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          大多数场景其实不需要自己声明 delegate——.NET 提供了三个泛型内置委托，覆盖了几乎所有签名：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内置委托</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">签名</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Action</td>
                <td class="px-4 py-2 border border-slate-200">() =&gt; void</td>
                <td class="px-4 py-2 border border-slate-200">无参无返回回调</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Action&lt;T1, ..., T16&gt;</td>
                <td class="px-4 py-2 border border-slate-200">(T1, ..., T16) =&gt; void</td>
                <td class="px-4 py-2 border border-slate-200">有参无返回：日志、事件处理、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">List.ForEach</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Func&lt;TResult&gt;</td>
                <td class="px-4 py-2 border border-slate-200">() =&gt; TResult</td>
                <td class="px-4 py-2 border border-slate-200">无参有返回：工厂、延迟值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Func&lt;T1, ..., T16, TResult&gt;</td>
                <td class="px-4 py-2 border border-slate-200">(T1, ..., T16) =&gt; TResult</td>
                <td class="px-4 py-2 border border-slate-200">有参有返回：LINQ 的 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Where/Select</code>、转换器</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Predicate&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">(T) =&gt; bool</td>
                <td class="px-4 py-2 border border-slate-200">判断条件：<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">List.Find</code>、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Exists</code>、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">RemoveAll</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Comparison&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">(T, T) =&gt; int</td>
                <td class="px-4 py-2 border border-slate-200">自定义排序：<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">List.Sort(cmp)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">EventHandler / EventHandler&lt;TEventArgs&gt;</td>
                <td class="px-4 py-2 border border-slate-200">(object? sender, TEventArgs e) =&gt; void</td>
                <td class="px-4 py-2 border border-slate-200">事件的标准签名（第 4 节细讲）</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Lambda 出现之前（C# 2.0），写内联行为用的是<strong>匿名方法</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delegate (string s) { return s.Length == 0; }</code>。它不需要单独起方法名，但语法啰嗦；C# 3.0 的 Lambda（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">s =&gt; s.Length == 0</code>）只是更简洁的写法，编译后本质相同，下一节专门讲。无论匿名方法还是 Lambda，只要捕获了外部局部变量，编译器都会生成一个<strong>闭包类</strong>保存这些变量。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Action&lt;string&gt; log</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">+=</code> 很像 Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">emitter.on('event', fn)</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">-=</code> 像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">emitter.off('event', fn)</code>：注册多个监听器、按顺序触发。JS 数组的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">forEach</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">map</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">filter</code> 接收的回调，就对应 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Action&lt;T&gt;</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Func&lt;T, TResult&gt;</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Predicate&lt;T&gt;</code>。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Func</code> 的<strong>最后一个类型参数永远是返回值</strong>，前面才是入参：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Func&lt;int, string&gt;</code> 是「收一个 int，返回 string」，不是「收 string 返回 int」；需要两个入参就写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Func&lt;int, int, string&gt;</code>。另外多播委托调用时若某个订阅者抛异常，<strong>后面的人收不到通知</strong>——第 2 个订阅者炸了，第 3 个就不会被执行，日志/通知场景务必考虑这一点（示例见第 9 节）。</p>
        </aside>
      </section>

      <!-- 4. 事件 event 与发布订阅 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          事件 event 与发布订阅
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了多播委托，就能在一个对象上挂一组回调实现<strong>发布-订阅</strong>（发布者只管发通知，订阅者各自响应，两者互不认识）。但如果直接暴露一个 public 委托字段，会有三个问题：① 类外部任何人可以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">= null</code> 把别人的订阅全清掉；② 外部可以随便伪造触发；③ IDE 自动补全里字段和方法混在一起。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">event</code> 关键字</strong>就是给委托加一层封装：在<strong>类内部</strong>，事件就像一个委托字段，可赋值、可触发；在<strong>类外部</strong>，编译器只允许 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">+=</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-=</code>，赋值和调用都会报 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CS0070</code>。于是「谁能发通知」被类型系统牢牢限制在发布者自己手里。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="eventCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="eventOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>订阅</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">orderService.OrderPaid += email.OnOrderPaid;</code>——方法组直接转成事件委托。订阅者方法签名需要匹配 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(object? sender, OrderPaidEventArgs e)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>触发</strong>：发布者在状态变化时调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderPaid?.Invoke(this, e)</code>。没有订阅者时事件为 null，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.Invoke</code> 安全跳过。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>退订</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-=</code> 同一个方法组即可。新手最常忘的就是这一步，代价见第 8 节「内存泄漏」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>解耦</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderService</code> 完全不知道 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EmailNotifier</code> 的存在，只依赖 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventHandler&lt;OrderPaidEventArgs&gt;</code> 这个签名；加短信、积分、埋点订阅者都不用改发布者代码。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">event</code> 非常像 DOM 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">button.addEventListener('click', handler)</code> / 自定义 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">EventTarget</code>，或 Node 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">EventEmitter</code>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">+=</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">on</code>，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">-=</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">off/removeEventListener</code>。关键差异：<strong>C# 事件是强类型、编译期检查的，而且只有发布者能触发</strong>；JS 的 EventEmitter 用字符串事件名，谁拿到 emitter 都能 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">emit</code>，类型错了要到运行时才发现。Vue 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">emit('order-paid', payload)</code> 则是组件树内的订阅/发布模型。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>① <strong>不要暴露 public 委托字段当事件</strong>，永远用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">public event ...</code>，否则外部代码可以 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">= null</code> 抹掉所有订阅者或随意触发；② 触发前必须判空（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OrderPaid?.Invoke(...)</code>），因为「一个订阅者都没有」时事件就是 null；③ 不要在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dispose</code>/析构里依赖「事件一定有人订阅」——析构函数里根本不该触发事件（对象正在被回收，其他对象可能已经不可达）。</p>
        </aside>
      </section>

      <!-- 5. EventHandler 与 EventArgs 规范 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          EventHandler / EventArgs 与 OnXxx 模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          按 .NET 惯例，事件不应该用随便签名的自定义 delegate，而应统一用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventHandler</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventHandler&lt;TEventArgs&gt;</code>。它们的约定只有两条：第一个参数 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object? sender</code> 永远指向<strong>发布者</strong>（多个对象共用同一个处理器时能区分来源），第二个参数 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TEventArgs e</code> 携带<strong>事件数据</strong>，且 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TEventArgs</code> 必须继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventArgs</code>（泛型约束）。没有数据要传就用非泛型的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventHandler</code>，它的事件参数就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventArgs.Empty</code>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件命名</strong>：用「已发生的事」的过去式/现在式，如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderPaid</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Clicked</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PropertyChanged</code>；对应的触发方法叫 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OnOrderPaid</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>protected virtual OnXxx</strong>：触发逻辑放在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected virtual void OnOrderPaid(OrderPaidEventArgs e)</code> 里，派生类可以重写它来拦截/扩展事件（比如在触发前后加日志），也可以调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base.OnOrderPaid(e)</code>。例子见上一节的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderService</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>EventArgs 继承链</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventArgs</code> 是所有事件参数的基类，常用子类有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancelEventArgs</code>（带可取消的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Cancel</code> 布尔属性）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PropertyChangedEventArgs</code> 等；自定义事件参数优先用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">init</code> / 只读属性，避免多个订阅者共享同一个可变对象造成串改。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自定义 add/remove（进阶）</strong>：事件不一定只是字段，也可以显式写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">event EventHandler? X { add { ... } remove { ... } }</code>，用来做日志、线程安全锁或弱引用事件（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WeakEventManager</code>）。平时用字段式事件就够了。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>为什么一定要用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">EventHandler&lt;TEventArgs&gt;</code> 而不是自己造一个 delegate？① 所有 .NET 开发者一眼就能看懂签名；② 发布/订阅双方都按 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">(sender, e)</code> 约定写，工具链（可视化设计器、事件文档、弱事件管理器）也能识别；③ 将来事件需要加数据时，只给 EventArgs 加属性，订阅者的方法签名不用改（参数类型还是那个 EventArgs 子类）。只有在非事件的普通回调、需要 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">ref/out</code> 参数、或者自定义签名可读性更好时，才声明自己的 delegate。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">EventHandler&lt;TEventArgs&gt;</code> 对 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TEventArgs</code> 有约束 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">where TEventArgs : EventArgs</code>——如果你写一个 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">record OrderPaidEvent(int Id)</code> 却不继承 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">EventArgs</code>，会编译报错（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CS0311</code>）。另外事件处理器抛出的异常会<strong>原样传回发布者</strong>，发布者若没捕获，整个业务流程（比如订单支付事务）可能因此失败——订阅者要对自己抛出的异常负责。</p>
        </aside>
      </section>

      <!-- 6. 事件 vs 传统观察者模式 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          事件 vs 传统观察者模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          事件本质上是<strong>语言内置的观察者模式</strong>，但经典的 GoF 观察者模式是用接口手工搭的：主题（Subject）维护一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;IObserver&gt;</code>，观察者实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IObserver.OnPaid(...)</code> 接口，发布时遍历列表挨个调用。.NET BCL 里也有这套的正式版本：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IObservable&lt;T&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IObserver&lt;T&gt;</code>。下面先看手工版：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="observerCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="observerOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件（event）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口观察者（IObserver）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">订阅方式</td>
                <td class="px-4 py-2 border border-slate-200">任何签名匹配的方法都能 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">+=</code></td>
                <td class="px-4 py-2 border border-slate-200">必须实现接口，或写适配器类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">多播</td>
                <td class="px-4 py-2 border border-slate-200">语言内置，按添加顺序调用</td>
                <td class="px-4 py-2 border border-slate-200">手动遍历 List</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">封装</td>
                <td class="px-4 py-2 border border-slate-200">外部只能 += / -=</td>
                <td class="px-4 py-2 border border-slate-200">由 Subscribe 方法自行控制</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">可测试性 / 扩展</td>
                <td class="px-4 py-2 border border-slate-200">较松；难以强制监听器幂等或异步</td>
                <td class="px-4 py-2 border border-slate-200">契约清晰；可返回 IDisposable 订阅令牌、支持优先级/异步/过滤</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">UI 事件、领域对象内部通知、组件间简单解耦</td>
                <td class="px-4 py-2 border border-slate-200">跨模块事件总线、消息中间件抽象、需要生命周期管理的订阅</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">event</code> 关键字，做观察者通常二选一：① <strong>接口观察者</strong>——就是上面 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IOrderObserver</code> 的翻版，定义 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type Observer interface { OnPaid(orderID int, amount float64) }</code>；② <strong>函数切片</strong>——<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">subscribers []func(Event)</code>，配 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sync.RWMutex</code> 读写。更常见的是用 <strong>channel 广播</strong>：发布者把事件塞进 channel，多个 worker goroutine 消费，天然异步和解耦（代价是要处理关闭、背压和顺序）。C# 的 event 是同步顺序调用所有订阅者，需要异步时得换 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Channel&lt;T&gt;</code> / 消息总线，这点和 Go 的取舍是相通的。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>类内部、同一进程、简单「状态变了通知一声」→ 用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">event</code> + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">EventHandler&lt;T&gt;</code>；跨模块/跨服务、需要优先级、重试、持久化、异步投递 → 升级为接口观察者或事件总线（.NET 里常见 MediatR、MassTransit、Channel）。<strong>不要用事件实现跨进程通信</strong>，事件只活在内存里。</p>
        </aside>
      </section>

      <!-- 7. 委托 vs Go 接口与函数类型 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          委托对比 Go 接口与函数类型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          从「把行为参数化」这个角度看，C# 委托和 Go 的函数类型目标是相同的；从「多播 + 生命周期」看，C# 事件则更接近 Go 里手写的观察者/事件总线。把它们放在一张表里会更容易迁移已有 Go 后端经验：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 委托 / 事件</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go 函数类型 / 接口</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">单个回调</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Action&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Func&lt;T, R&gt;</code> / 自定义 delegate</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">func(T) R</code> / 命名类型 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">type HandlerFunc func(...)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">多播（一对多）</td>
                <td class="px-4 py-2 border border-slate-200">委托原生支持 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">+=</code> / <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">GetInvocationList()</code></td>
                <td class="px-4 py-2 border border-slate-200">没有；手写 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">[]func</code> + 锁，或接口切片</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">事件封装</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">event</code> 只允许外部 += / -=</td>
                <td class="px-4 py-2 border border-slate-200">暴露 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Subscribe(o) (unsubscribe func())</code> 方法控制</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">接口关系</td>
                <td class="px-4 py-2 border border-slate-200">接口描述对象能力；委托描述单个方法</td>
                <td class="px-4 py-2 border border-slate-200">接口描述方法集；函数类型也可以通过适配器满足接口</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">内存泄漏风险</td>
                <td class="px-4 py-2 border border-slate-200">长生命周期发布者持有短生命周期订阅者</td>
                <td class="px-4 py-2 border border-slate-200">长生命周期寄存器的切片/map 持有闭包或对象引用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">异步</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">async void</code> 事件处理器要特别小心</td>
                <td class="px-4 py-2 border border-slate-200">goroutine + channel，错误通过 channel/errgroup 回传</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个有趣的桥梁是 Go 标准库的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http.HandlerFunc</code>：它把「函数类型」定义为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">func(http.ResponseWriter, *http.Request)</code>，同时给它实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ServeHTTP</code> 方法，于是函数就能当 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http.Handler</code> 接口用。C# 里对应的是「<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action&lt;HttpContext&gt;</code> 加一层适配器实现接口」，或者 ASP.NET Core 中直接把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;HttpContext, Task&gt;</code> 注册为终端中间件（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">app.Run(ctx =&gt; ...)</code>）。看懂这一点，Go 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HandlerFunc</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sort.Slice</code> 与 C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action/Func</code> 就是同一套思想的不同语法包装。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Go 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">http.HandlerFunc</code> 有点像 TS 里「函数也是对象，可以挂属性」——比如 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const fn = Object.assign((req: Request) =&gt; ..., { __interface: true })</code>；而 C# 的委托本身就是一个对象（继承 MulticastDelegate），所以它天然能拥有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Target</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Method</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetInvocationList()</code> 这些属性，调试时也能看到它绑定了谁。
          </p>
        </aside>
      </section>

      <!-- 8. 内存泄漏 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          内存泄漏：事件订阅了却忘了取消
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          事件是 C# 里最隐蔽的内存泄漏来源之一。关键在于：<strong>发布者的事件委托链持有每个订阅者方法的引用</strong>（委托的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Target</code> 指向订阅者实例；如果订阅用的是 lambda 并且捕获了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code> 或局部变量，闭包对象也会被一起攥住）。只要发布者还活着（单例服务、静态类、长生命周期的缓存/定时器、全局 EventBus），GC 就把这些订阅者当成「可达对象」，永远回收不了——哪怕页面已经关闭、请求已经结束、服务作用域已经释放。
        </p>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">泄漏是怎么发生的</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>订阅者执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">publisher.NewsPublished += popup.HandleNews;</code>，委托对象记下 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Target = popup</code>。</li>
          <li>发布者（可能是静态的 / DI 单例）被 GC 根引用，一直存活。</li>
          <li>发布者的委托链 → 委托对象 → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Target</code> → 订阅者，形成一条从 GC 根出发的可达路径。</li>
          <li>订阅者不再被业务代码使用，但仍「可达」→ GC 不回收它的内存，也不会调用它的终结器。</li>
          <li>更糟的是事件下次触发时，还会去调用这个本该已经关闭的对象里的处理器；如果它引用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code> 的资源，还会连带抛异常。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="leakCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="leakOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GC.Collect()</code> 只是为了演示可回收性（生产代码<strong>不要</strong>这么干）；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WeakReference.IsAlive</code> 能看到忘记退订的弹窗在强制 GC 后依然活着，而正确退订的弹窗已经被回收。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>三个真实项目里最常见的泄漏姿势：① <strong>静态事件</strong>（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">public static event Action&lt;int&gt;? OnTick;</code>）——发布者永不死亡，任何忘了退订的订阅者都会永久泄漏；② <strong>ASP.NET Core 作用域错配</strong>——把 Scoped 服务（如 DbContext、请求上下文）订阅到 Singleton 服务的事件上，请求结束时 Scoped 对象本该释放，却被 Singleton 攥着，后续触发还可能用到已释放的 DbContext；③ <strong>lambda 捕获 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">this</code></strong>——即使你只写了个看起来很轻的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">publisher.X += (s, e) =&gt; Handle(e);</code>，生成的闭包也会持有当前页面/控制器实例。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① <strong>成对法则</strong>：谁订阅谁负责退订，订阅写在 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Initialize/Start</code>，退订必须写在对应的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Dispose/Stop</code>（实现 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>）；② 给订阅 API 返回一个<strong>订阅令牌</strong> <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code>，让调用方用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">using var sub = publisher.Subscribe(...)</code> 自动退订；③ WPF/WinForms 用弱事件（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">WeakEventManager</code>）；④ 架构层面用作用域生命周期匹配的对象互相订阅；⑤ 排查时用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">dotnet-dump</code> + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">gcroot</code> 或 Visual Studio/PerfView 找「谁在引用这个对象」。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>为什么 .NET 事件不像 Go channel 那样「关掉就自动清理」？因为委托链是普通的强引用，GC 本身并没有「弱引用回调」的语义；这也是为什么 BCL 提供了 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">WeakEventManager</code>、为什么 ORM/日志/消息总线这类框架都强调「订阅时要返回 IDisposable」。写库或写公共组件时，<strong>把退订做成可自动化的 API</strong>，比在文档里喊一百遍「记得 -=」有效得多。</p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把高频编译错误、运行时错误和异步陷阱集中列出来（示例仅作对照，不要直接整段运行）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="CommonErrors.cs（仅示意）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>async void 事件处理器</strong>：事件委托签名是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">void</code>，你只能写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void OnEvent(...)</code>；其中未捕获的异常会直接抛到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SynchronizationContext</code> 之外，<strong>进程可能直接崩溃</strong>，且调用方无法 await。事件处理器里要写 async 时，务必在内部 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try/catch</code> 包住；需要真正可等待的异步事件，改用事件总线 / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Channel&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>闭包捕获的是变量而不是值</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">for (int i = 0; i &lt; 3; i++) actions.Add(() =&gt; Console.WriteLine(i));</code> 三个 lambda 共用同一个 i，最后都打印 3（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 在 C# 5+ 中每次迭代有独立变量，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">for</code> 没有）；修复方法是在循环体内拷贝一份 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int local = i;</code> 再捕获。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件触发顺序与重入</strong>：多播委托按添加顺序同步执行；如果某个处理器又触发了同一个事件，可能造成递归/重入。UI 或领域事件里注意加防重入保护，或者把触发改为「收集快照后再分批通知」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨线程更新 UI</strong>：事件在后台线程触发时，WPF/WinForms 处理器需要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispatcher.Invoke / Control.Invoke</code> 切回 UI 线程；ASP.NET Core 里也要注意事件处理器不要访问已释放的请求作用域对象。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 优先用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Action</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Func</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Predicate</code>，只有事件或需要语义化名称时才自定义 delegate；② 事件统一用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">event EventHandler&lt;TEventArgs&gt;</code> + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">protected virtual OnXxx</code>；③ 发布者始终 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">?.Invoke</code>；④ 订阅必须配套退订（优先用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code> 令牌）；⑤ 事件处理器保持短小、无阻塞、自己处理异常，耗时/IO 操作交给队列或后台任务。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          委托让「行为」成为可传递、可组合、可延迟执行的值；事件则在委托之上加了封装与发布-订阅语义，是 C# 代码解耦的基础设施。下一节会把本节里反复出现的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">x =&gt; ...</code> 单独拆开讲透——Lambda 表达式、表达式树与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func/Action</code> 的配合、闭包的原理与陷阱。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>delegate</strong>：方法的类型，声明签名 → 方法组 / 匿名方法 / Lambda 实例化 → <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">op(args)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">op.Invoke(args)</code>；本质是继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MulticastDelegate</code> 的对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多播</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">+=</code> 追加、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-=</code> 按实例移除；按序同步执行；返回值只取最后一个；异常中断后续；委托不可变，修改即生成新委托。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内置委托</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action&lt;...&gt;</code>（无返回）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;..., TResult&gt;</code>（最后一个是返回值）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Predicate&lt;T&gt;</code>（返回 bool）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Comparison&lt;T&gt;</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action</code>/<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func</code>/<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Predicate</code> 的型变正好对应上一节的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">in T</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">out T</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public event EventHandler&lt;TEventArgs&gt;? Xxx;</code>，类外只能 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">+=/-=</code>，类内 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.Invoke(this, e)</code>；用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected virtual OnXxx</code> 触发，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventArgs</code> 承载不可变数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内存泄漏</strong>：长生命周期发布者持有订阅者引用 → 订阅者无法回收；对策是成对订阅/退订、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 订阅令牌、避免 Scoped 服务订阅 Singleton 事件、慎用静态事件；对比 Go 的函数切片/接口观察者/chan，泄漏根因完全一致。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 自测清单：</strong>① 能写出一个自定义 delegate 并用方法组和 Lambda 分别赋值吗？② <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Func&lt;int, string, bool&gt;</code> 的参数和返回值分别是什么？③ 多播委托的返回值取哪个？某个订阅者抛异常会怎样？④ 为什么事件要用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">event</code> 而不是 public 委托字段？⑤ 画出「静态事件导致短生命周期对象泄漏」的引用链，并说出至少两种修复方式。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-3-3-generics'" text="← 上一节：泛型基础与约束" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-5-lambdas'" text="下一节：Lambda 表达式与 Func/Action →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要委托" },
  { id: "sec-2", name: "delegate 声明与实例化" },
  { id: "sec-3", name: "多播委托与内置委托" },
  { id: "sec-4", name: "事件 event 与发布订阅" },
  { id: "sec-5", name: "EventHandler 与 EventArgs" },
  { id: "sec-6", name: "事件 vs 传统观察者模式" },
  { id: "sec-7", name: "委托对比 Go 接口/函数类型" },
  { id: "sec-8", name: "内存泄漏防范" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const whyCode = `// 需求：按不同策略给订单打折
// 没有委托/函数值：只能在方法里写 switch，每加一种策略都要改这里的代码
static decimal ApplyDiscount(decimal amount, string strategy)
{
    switch (strategy)
    {
        case "none": return amount;
        case "vip": return amount * 0.9m;
        case "double11": return amount * 0.8m;
        default: throw new ArgumentException($"未知策略: {strategy}");
    }
}

Console.WriteLine($"普通用户应付: ¥{ApplyDiscount(100m, "none")}");
Console.WriteLine($"VIP 用户应付: ¥{ApplyDiscount(100m, "vip")}");
Console.WriteLine($"双十一应付: ¥{ApplyDiscount(100m, "double11")}");`

const whyOutput = `$ dotnet run
普通用户应付: ¥100
VIP 用户应付: ¥90.0
双十一应付: ¥80.0`

const delegateCode = `// 使用自定义委托 BinaryOp
BinaryOp op = Add;                          // 方法组转换：方法名直接赋给委托
Console.WriteLine($"Add(3, 4) = {op(3, 4)}");
Console.WriteLine($"Invoke(3, 4) = {op.Invoke(3, 4)}");

op = Multiply;                              // 委托变量可以指向另一个同签名方法
Console.WriteLine($"Multiply(3, 4) = {op(3, 4)}");

// 委托作为参数：Execute 不知道也不关心具体做什么运算，行为由调用方注入
Console.WriteLine($"Execute(3, 4, Add) = {Execute(3, 4, Add)}");
Console.WriteLine($"Execute(3, 4, Multiply) = {Execute(3, 4, Multiply)}");

// 老式显式实例化（C# 1.0 写法，等价于上面的方法组转换）
BinaryOp oldStyle = new BinaryOp(Add);
Console.WriteLine($"oldStyle(10, 20) = {oldStyle(10, 20)}");

// 委托本质上是一个类：继承自 MulticastDelegate
Console.WriteLine($"BinaryOp 的基类: {typeof(BinaryOp).BaseType!.Name}");

// ===== 局部函数 =====
static int Add(int a, int b) => a + b;
static int Multiply(int a, int b) => a * b;
static int Execute(int x, int y, BinaryOp action) => action(x, y);

// ===== 委托类型声明：规定「接收两个 int，返回 int」的方法签名 =====
delegate int BinaryOp(int a, int b);`

const delegateOutput = `$ dotnet run
Add(3, 4) = 7
Invoke(3, 4) = 7
Multiply(3, 4) = 12
Execute(3, 4, Add) = 7
Execute(3, 4, Multiply) = 12
oldStyle(10, 20) = 30
BinaryOp 的基类: MulticastDelegate`

const multicastCode = `// ===== 多播委托：一个委托变量挂多个方法（调用列表 invocation list）=====
// 声明为可空 Action<string>?：-= 之后可能变成 null，用 ?.Invoke 更安全
Action<string>? log = msg => Console.WriteLine($"[控制台] {msg}");
Action<string> alert = msg => Console.WriteLine($"[告警] {msg}");
log += alert;
log += WriteFile;                    // 方法组也能 +=

Console.WriteLine("--- 触发全部订阅者 ---");
log?.Invoke("订单创建");
Console.WriteLine($"当前订阅者数量: {log?.GetInvocationList().Length ?? 0}");

log -= alert;                        // 移除订阅者
log -= WriteFile;
Console.WriteLine("--- 移除额外订阅者后 ---");
log?.Invoke("订单支付");
Console.WriteLine($"当前订阅者数量: {log?.GetInvocationList().Length ?? 0}");

// ===== 返回值：多播委托只返回最后一个方法的结果 =====
// 两个方法都收到同一个输入 5：x + 1 得到 6，x * 10 得到 50，最终只保留 50
Func<int, int> pipeline = x => x + 1;
pipeline += x => x * 10;
Console.WriteLine($"pipeline(5) = {pipeline(5)}");

// ===== 内置委托：Action / Func / Predicate =====
Predicate<int> isEven = n => n % 2 == 0;
Func<int, int, int> max = (a, b) => a > b ? a : b;
Action noArg = () => Console.WriteLine("Action 无参数无返回值");
Console.WriteLine($"isEven(4) = {isEven(4)}, max(3, 9) = {max(3, 9)}");
noArg();

// ===== 匿名方法（C# 2.0 写法，lambda 的前身）=====
Predicate<string> isEmpty = delegate (string s) { return s.Length == 0; };
Console.WriteLine($"isEmpty(空字符串) = {isEmpty("")}");

// ===== 局部函数 =====
static void WriteFile(string msg) => Console.WriteLine($"[文件] 写入日志: {msg}");`

const multicastOutput = `$ dotnet run
--- 触发全部订阅者 ---
[控制台] 订单创建
[告警] 订单创建
[文件] 写入日志: 订单创建
当前订阅者数量: 3
--- 移除额外订阅者后 ---
[控制台] 订单支付
当前订阅者数量: 1
pipeline(5) = 50
isEven(4) = True, max(3, 9) = 9
Action 无参数无返回值
isEmpty(空字符串) = True`

const eventCode = `var orderService = new OrderService();
var email = new EmailNotifier();

// 订阅：方法组 + lambda 都可以挂到同一个事件上
orderService.OrderPaid += email.OnOrderPaid;
orderService.OrderPaid += (sender, e) =>
    Console.WriteLine($"[Inventory] 扣减订单 #{e.OrderId} 对应库存，金额 ¥{e.Amount}");
orderService.OrderPaid += (sender, e) =>
    Console.WriteLine($"[Analytics] 累计销售额 += {e.Amount}");

orderService.Pay(1001, 299m, "张三");

// 退订：EmailNotifier 不再收到通知
orderService.OrderPaid -= email.OnOrderPaid;
Console.WriteLine("--- 邮件订阅已取消 ---");
orderService.Pay(1002, 199m, "李四");

// ❌ 以下两行在类外部编译报错（CS0070）：
// orderService.OrderPaid = null;             // 事件只能 += / -=
// orderService.OrderPaid?.Invoke(this, e);   // 类外部不能直接触发事件

// ===== 类型定义 =====
class OrderService
{
    // 事件：类外部只能 += / -=，不能直接赋值或触发
    public event EventHandler<OrderPaidEventArgs>? OrderPaid;

    public void Pay(int orderId, decimal amount, string customer)
    {
        Console.WriteLine($"[OrderService] 订单 #{orderId} 支付成功，金额 ¥{amount}");
        OnOrderPaid(new OrderPaidEventArgs(orderId, amount, customer));
    }

    // 标准模式：protected virtual OnXxx 负责触发，派生类可重写
    protected virtual void OnOrderPaid(OrderPaidEventArgs e)
        => OrderPaid?.Invoke(this, e);
}

class OrderPaidEventArgs : EventArgs
{
    public int OrderId { get; }
    public decimal Amount { get; }
    public string Customer { get; }

    public OrderPaidEventArgs(int orderId, decimal amount, string customer)
        => (OrderId, Amount, Customer) = (orderId, amount, customer);
}

class EmailNotifier
{
    public void OnOrderPaid(object? sender, OrderPaidEventArgs e)
        => Console.WriteLine($"[Email] 给 {e.Customer} 发送收据，订单 #{e.OrderId}");
}`

const eventOutput = `$ dotnet run
[OrderService] 订单 #1001 支付成功，金额 ¥299
[Email] 给 张三 发送收据，订单 #1001
[Inventory] 扣减订单 #1001 对应库存，金额 ¥299
[Analytics] 累计销售额 += 299
--- 邮件订阅已取消 ---
[OrderService] 订单 #1002 支付成功，金额 ¥199
[Inventory] 扣减订单 #1002 对应库存，金额 ¥199
[Analytics] 累计销售额 += 199`

const observerCode = `// 传统观察者模式：发布者持有一组「观察者接口」
var manager = new OrderManager();
var invoice = new InvoiceObserver();
var sms = new SmsObserver();

manager.Subscribe(invoice);
manager.Subscribe(sms);

manager.Pay(1, 99m);          // 两位观察者都收到通知

manager.Unsubscribe(invoice); // 退订发票观察者
Console.WriteLine("--- 发票观察者已退订 ---");
manager.Pay(2, 88m);          // 只有短信观察者收到通知

// ===== 类型定义 =====
interface IOrderObserver
{
    void OnPaid(int orderId, decimal amount);
}

class InvoiceObserver : IOrderObserver
{
    public void OnPaid(int orderId, decimal amount)
        => Console.WriteLine($"[发票] 订单 #{orderId} 开票 ¥{amount}");
}

class SmsObserver : IOrderObserver
{
    public void OnPaid(int orderId, decimal amount)
        => Console.WriteLine($"[短信] 通知用户订单 #{orderId} 已支付 ¥{amount}");
}

class OrderManager
{
    private readonly List<IOrderObserver> _observers = new();

    public void Subscribe(IOrderObserver observer) => _observers.Add(observer);
    public void Unsubscribe(IOrderObserver observer) => _observers.Remove(observer);

    public void Pay(int orderId, decimal amount)
    {
        Console.WriteLine($"[OrderManager] 订单 #{orderId} 已支付");
        foreach (var observer in _observers)
            observer.OnPaid(orderId, amount);
    }
}`

const observerOutput = `$ dotnet run
[OrderManager] 订单 #1 已支付
[发票] 订单 #1 开票 ¥99
[短信] 通知用户订单 #1 已支付 ¥99
--- 发票观察者已退订 ---
[OrderManager] 订单 #2 已支付
[短信] 通知用户订单 #2 已支付 ¥88`

const leakCode = `var publisher = new NewsPublisher();

// ===== 局部函数 =====
static WeakReference CreatePopup(NewsPublisher pub, bool unsubscribe)
{
    var popup = new NewsPopup(pub);
    if (unsubscribe) popup.Close();   // 模拟窗口关闭时退订
    return new WeakReference(popup);
}

// 场景 1：正确退订 —— 1000 个弹窗用完即关，发布者不留引用
for (int i = 0; i < 1000; i++)
{
    CreatePopup(publisher, unsubscribe: true);
}
GC.Collect();
GC.WaitForPendingFinalizers();
GC.Collect();
Console.WriteLine($"正确退订后订阅者数量: {publisher.SubscriptionCount()}");   // 0

var closedRef = CreatePopup(publisher, unsubscribe: true);
GC.Collect();
Console.WriteLine($"正确退订的弹窗还被回收吗: {closedRef.IsAlive}");        // False

// 场景 2：忘记退订 —— 发布者委托链持有弹窗引用，GC 回收不了
var leakedRef = CreatePopup(publisher, unsubscribe: false);
GC.Collect();
GC.WaitForPendingFinalizers();
GC.Collect();
Console.WriteLine($"忘记退订时订阅者数量: {publisher.SubscriptionCount()}");   // 1
Console.WriteLine($"忘记退订的弹窗还被回收吗: {leakedRef.IsAlive}");        // True —— 泄漏！
publisher.Publish("C# 委托与事件");

// ===== 类型定义 =====
class NewsPublisher
{
    public event Action<string>? NewsPublished;
    public void Publish(string news) => NewsPublished?.Invoke(news);

    // 诊断用：事件字段本身外部不可读，所以包一个方法统计订阅者数量
    public int SubscriptionCount()
        => NewsPublished?.GetInvocationList().Length ?? 0;
}

class NewsPopup
{
    private readonly NewsPublisher _publisher;

    public NewsPopup(NewsPublisher publisher)
    {
        _publisher = publisher;
        _publisher.NewsPublished += HandleNews;   // 订阅：发布者持有 this 的引用
    }

    public void Close() => _publisher.NewsPublished -= HandleNews;   // 退订
    private void HandleNews(string news) => Console.WriteLine($"[Popup] 收到: {news}");
}`

const leakOutput = `$ dotnet run
正确退订后订阅者数量: 0
正确退订的弹窗还被回收吗: False
忘记退订时订阅者数量: 1
忘记退订的弹窗还被回收吗: True
[Popup] 收到: C# 委托与事件`

const errorCode = `// ❌ 错误 1：签名不匹配（参数个数/类型/返回值必须一致）
// CS0123: No overload for 'AddLong' matches delegate 'BinaryOp'
static int AddLong(int a) => a;
BinaryOp bad = AddLong;

// ✅ 修复：用 lambda 适配
BinaryOp good = (a, b) => AddLong(a) + b;

// ❌ 错误 2：事件在类外部不能赋值 / 直接调用（CS0070）
orderService.OrderPaid = null;
orderService.OrderPaid?.Invoke(orderService, e);

// ❌ 错误 3：委托变量未赋值就调用（运行时 NullReferenceException）
BinaryOp? op = null;
op(1, 2);

// ✅ 修复：空条件运算符
op?.Invoke(1, 2);

// ❌ 错误 4：用「长得一样的新 lambda」退订，移除不掉
Action<string> log = msg => Console.WriteLine(msg);
log += msg => Console.WriteLine(msg);
log -= msg => Console.WriteLine(msg);   // 这是第三个 lambda 实例，-= 无效

// ✅ 修复：把要退订的委托存进变量，用同一个实例加减
Action<string> fileLog = msg => Console.WriteLine($"[文件] {msg}");
log += fileLog;
log -= fileLog;                         // 移除成功

// ===== 委托类型声明（顶级语句之后）=====
delegate int BinaryOp(int a, int b);`
</script>

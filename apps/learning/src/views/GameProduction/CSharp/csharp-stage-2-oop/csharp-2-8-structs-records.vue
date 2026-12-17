<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧬 结构体与记录类型 (record)</h1>
          <p class="text-sm text-slate-500 mt-1">struct 值类型语义 · 栈分配与复制 · 可变 struct 的坑 · readonly struct / ref struct · record class 与 record struct · with 表达式 · 不可变数据建模</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段2 · 第8节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要 struct -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          值类型 vs 引用类型：为什么需要 struct
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          到此为止，我们写的类（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class</code>）几乎都是<strong>引用类型</strong>：变量里存的是指向堆对象的引用，赋值只是复制「地址」，两个变量共享同一个对象。可有些东西天生就是「一个小数值」——坐标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(x, y)</code>、颜色 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RGBA</code>、金额、时间间隔。如果它们也走引用类型：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>每个小点都要在堆上单独分配对象、带对象头、等 GC 回收，内存和性能都浪费；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>两个坐标「相等」时你没法直接 <code class="bg-slate-100 px-1 rounded font-mono text-xs">a == b</code>，还得自己写比较逻辑；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>数组里存的是一堆分散的指针，缓存不友好。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 用 <strong>struct（结构体）</strong>定义自定义<strong>值类型</strong>：赋值、传参、返回时复制的是<strong>整个值本身</strong>，而不是引用；数据通常直接放在使用它的地方（栈帧、数组连续内存里），没有额外对象头，也不给 GC 添负担。<strong>record</strong> 则是在 class/struct 之上加了一层「数据模型」语法糖：自动值相等、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">with</code> 复制修改、自动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code> 等，专门用来写<strong>不可变数据</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">值类型（struct）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">引用类型（class）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">变量里存什么</td><td class="px-4 py-2 border border-slate-200">数据本身</td><td class="px-4 py-2 border border-slate-200">指向堆对象的引用（地址）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">赋值 / 传参</td><td class="px-4 py-2 border border-slate-200">复制整个值，两份互相独立</td><td class="px-4 py-2 border border-slate-200">只复制引用，两份指向同一对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">内存位置</td><td class="px-4 py-2 border border-slate-200">通常在栈上 / 数组连续内存 / 所属对象内</td><td class="px-4 py-2 border border-slate-200">实例总在托管堆上</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">GC 压力</td><td class="px-4 py-2 border border-slate-200">无（除非被装箱）</td><td class="px-4 py-2 border border-slate-200">有，需要跟踪回收</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">继承</td><td class="px-4 py-2 border border-slate-200">❌ 不能继承（可实现的接口）</td><td class="px-4 py-2 border border-slate-200">✅ 支持单继承</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">null 语义</td><td class="px-4 py-2 border border-slate-200">本身不能为 null，可用 <code class="bg-slate-100 px-1 rounded font-mono text-xs">Point?</code></td><td class="px-4 py-2 border border-slate-200">本身可为 null（可空引用类型）</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>struct 像复印一份纸质文件</strong>：你拿到的是独立副本，在上面涂改，原件纹丝不动；把副本递给同事（传参），同事改的也是他那份副本。<br/>
          <strong>class 像共享一份在线云文档</strong>：你复制给同事的只是链接（引用），双方打开链接看到的是<strong>同一份内容</strong>，谁改了下一个人都看得见。想共享实时状态就用 class，想独立携带小份数据就用 struct。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>「值类型 = 一定在栈上」是常见误解！只有<strong>局部变量 / 方法参数</strong>里的 struct 通常在栈上；如果 struct 是<strong>某个 class 的字段</strong>、<strong>数组的元素</strong>、或者被<strong>装箱成 object/接口</strong>，它就在堆上。准确的说法是<strong>「按值语义复制」而不是「栈分配」</strong>。另外 struct 适合<strong>小而不可变</strong>的数据；又大又会频繁复制的 struct 反而会拖慢性能。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>什么时候用 struct？四个条件同时满足最理想：① 数据小（经验法则：总大小尽量 ≤ 16~24 字节，通常 2~4 个简单字段）；② 语义上像一个值（坐标、金额、颜色、范围、枚举式标识）；③ <strong>不可变</strong>或极少变；④ 不需要继承和引用共享。系统自带的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">int</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">DateTime</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Guid</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">TimeSpan</code> 都是 struct。</p>
        </aside>
      </section>

      <!-- 2. struct 基本语法与值语义 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          struct 的基本语法与值语义
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          声明 struct 和 class 几乎一样，只是把关键字换成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">struct</code>。下面把「值复制」和「引用复制」放在同一个程序里对比——注意观察 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">b = a</code> 与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">cb = ca</code> 之后修改字段的结果。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="valueSemanticsCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="valueSemanticsOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          逐条看结果：① <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">b = a</code> 复制了值，改 <code class="bg-slate-100 px-1 rounded font-mono text-xs">b.X</code> 不影响 <code class="bg-slate-100 px-1 rounded font-mono text-xs">a</code>（<code class="bg-slate-100 px-1 rounded font-mono text-xs">a</code> 仍是 <code class="bg-slate-100 px-1 rounded font-mono text-xs">(1, 2)</code>）；② <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">cb = ca</code> 只复制了引用，改 <code class="bg-slate-100 px-1 rounded font-mono text-xs">cb.X</code> 两个变量都变成 <code class="bg-slate-100 px-1 rounded font-mono text-xs">(100, 2)</code>；③ 把 struct 传给方法，方法拿到的是副本，里面改不到外面；④ 数组元素是「变量」，所以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">path[0].X = 9</code> 可以合法直接修改。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 的原始值 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">number / string / boolean</code> 就是「值语义」：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">let b = a; b++;</code> 不会影响 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">a</code>；而对象 / 数组是引用语义：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const b = a; b.x = 100;</code> 两个变量指向同一个对象。<br/>
          C# 的 struct 让你可以<strong>自定义新的「原始值类型」</strong>（像 TS 里用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">type Point = { readonly x: number; readonly y: number }</code> 表达的不可变值对象），并且是真正的值语义，而不是 TS 编译后剩下的普通对象。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>示例里给 struct 写了 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">public int X;</code> 这样公开可变字段，只是为了演示值复制。真实项目里<strong>不要这么写</strong>——请用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">readonly struct</code> + 只读属性（第 5 节），从根源上避免第 4 节的所有坑。</p>
        </aside>
      </section>

      <!-- 3. 栈分配与复制：执行流程 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          栈分配与复制：执行流程拆解
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把上面的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">struct Point</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class PointClass</code> 在内存里的行为一步步跑一遍，你就不会再把它们搞混了：
        </p>
        <h3 class="text-slate-800 font-semibold mb-2">struct：值在变量里直接复制</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Point a = new Point(1, 2);</code> → 在栈上给 <code class="bg-slate-100 px-1 rounded font-mono text-xs">a</code> 划出 8 字节（两个 int），写入 <code class="bg-slate-100 px-1 rounded font-mono text-xs">1, 2</code>。注意 <code class="bg-slate-100 px-1 rounded font-mono text-xs">new</code> 对 struct 不意味着「堆分配」，只是调用构造函数。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Point b = a;</code> → 把 <code class="bg-slate-100 px-1 rounded font-mono text-xs">a</code> 的 8 字节<strong>逐位拷贝</strong>到 <code class="bg-slate-100 px-1 rounded font-mono text-xs">b</code> 的栈空间；此时 <code class="bg-slate-100 px-1 rounded font-mono text-xs">a</code> 与 <code class="bg-slate-100 px-1 rounded font-mono text-xs">b</code> 是两个独立变量。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">b.X = 100;</code> → 直接改写 <code class="bg-slate-100 px-1 rounded font-mono text-xs">b</code> 的栈内存，<code class="bg-slate-100 px-1 rounded font-mono text-xs">a</code> 完全不受影响。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryMove(c)</code> → 调用时把 <code class="bg-slate-100 px-1 rounded font-mono text-xs">c</code> 拷贝给形参 <code class="bg-slate-100 px-1 rounded font-mono text-xs">p</code>，方法内改的是形参副本，返回后销毁。</li>
          <li>方法结束 → 栈帧弹出，struct 随栈帧自动消失，<strong>不需要 GC</strong>。</li>
        </ol>
        <h3 class="text-slate-800 font-semibold mb-2">class：变量只存地址，对象在堆上</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PointClass ca = new PointClass(1, 2);</code> → 在堆上分配对象（含对象头、类型指针、字段），栈上的 <code class="bg-slate-100 px-1 rounded font-mono text-xs">ca</code> 只存指向它的引用。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PointClass cb = ca;</code> → 只复制引用，<code class="bg-slate-100 px-1 rounded font-mono text-xs">ca</code> 和 <code class="bg-slate-100 px-1 rounded font-mono text-xs">cb</code> 指向同一个堆对象。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">cb.X = 100;</code> → 顺着引用找到堆对象并修改，<code class="bg-slate-100 px-1 rounded font-mono text-xs">ca.X</code> 一起变。</li>
          <li>方法结束 → 只销毁栈上的引用；堆对象变成垃圾，等 GC 回收。</li>
        </ol>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数组的情况也值得单独记：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Point[] path</code> 在堆上分配一整块<strong>连续的 3 个 Point</strong>（而非 3 个指针指向 3 个对象），CPU 缓存命中率高，遍历很快；但 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">path[0]</code> 作为属性/索引器返回值时是「表达式结果」而不是变量，只能读取、不能直接改字段（第 4 节细讲）。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">struct</code> 也是值类型：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">b := a</code> 整块复制，函数传参默认复制；想改到调用方，必须传指针 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func move(p *Point)</code>，方法也要区分值接收者 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func (p Point) Add(...)</code> 和指针接收者 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func (p *Point) Move(...)</code>。<br/>
          C# 里默认传值，需要「按引用传参」时用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ref</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">in</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">out</code>（下一节），但更推荐<strong>不可变 struct + 返回新值</strong>，就像 Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func (p Point) Add(q Point) Point</code> 返回新值一样清晰。</p>
        </aside>
      </section>

      <!-- 4. 可变 struct 的坑 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          可变 struct 的坑
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          值语义最大的陷阱在于：<strong>很多你以为「就是那个对象」的地方，其实拿到的是副本</strong>。最阴险的是——下面这些修改代码<strong>能编译通过，运行也不报错，但结果就是没生效</strong>（因为改的是临时副本）。跑一下这个例子：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="mutablePitfallCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="mutablePitfallOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 1 · List 索引器</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">list[0]</code> 返回的是元素的<strong>副本值</strong>，调用 <code class="bg-slate-100 px-1 rounded font-mono text-xs">Increment()</code> 改的是副本，原元素仍是 0。想直接写 <code class="bg-slate-100 px-1 rounded font-mono text-xs">list[0].Value = 10</code> 则会编译报错 <code class="bg-slate-100 px-1 rounded font-mono text-xs">CS1612</code>「无法修改返回值，因为它不是变量」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 2 · 属性 getter</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">holder.Counter</code> 同样是 getter 返回的副本，<code class="bg-slate-100 px-1 rounded font-mono text-xs">holder.Counter.Increment()</code> 静默无效。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>坑 3 · foreach 迭代变量</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">foreach (Counter c in list)</code> 每次迭代都复制一个 <code class="bg-slate-100 px-1 rounded font-mono text-xs">c</code>，改它不会写回集合（集合元素仍是 1）。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          正确姿势有两种：① 如果必须用可变 struct，就遵循「取出 → 修改 → 放回」三步（例子里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">temp</code>）；② <strong>更好的办法</strong>——把 struct 设计成<strong>不可变</strong>的：不提供修改自身的成员，而是提供返回新实例的方法（例子里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ImmutableCounter.Increment()</code>），并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly struct</code> 让编译器帮你把「不小心修改」变成编译错误。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          想象你让助理「把会议室白板上的名单加上张三」。如果助理拿到的是你<strong>复印的一份名单</strong>（副本），他在复印件上写完交差，会议室的原始名单自然没变；<code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs">list[0].Increment()</code> 就是「在复印件上改了字」——操作成功，但白板没变。要更新名单，必须「把名单取出来改完，再贴回白板上」（取出 → 修改 → 放回）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要写带 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">public</code> 可变字段或可变属性的 struct（包括「只有内部用所以没事」的侥幸心理）。struct 一旦可被修改，它就可能在属性、索引器、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async</code> 状态机、lambda 捕获等场景里悄悄产生副本，导致非常难查的 bug。另外 struct 不能继承类，也不能被继承，语义上更适合承载简单、独立的值，而不是复杂状态。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>自定义 struct 的第一原则：<strong>优先做成不可变类型</strong>——字段全部 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">readonly struct</code> + <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">get</code>-only 属性，构造时一次性赋值；「修改」操作一律返回新实例（如 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">with</code> 或 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Add()</code> 方法）。这样副本再多也不会出错，因为根本没人能改它。</p>
        </aside>
      </section>

      <!-- 5. readonly struct 与 in 参数 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          readonly struct 与 in 参数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          给 struct 加上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly</code> 修饰符后，编译器强制<strong>所有实例字段和自动属性都只读</strong>（只能在构造函数里赋值）。这带来两个好处：① 从语言层面杜绝可变 struct 的坑；② 编译器知道它不可变，调用成员时不需要生成「防御性副本」，性能更好。再配合 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">in</code> 参数（按引用传入只读值），大一点的 struct 也能避免传参时的整块复制。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="readonlyStructCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="readonlyStructOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数修饰符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">传参方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法内能否改</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">默认（无修饰）</td><td class="px-4 py-2 border border-slate-200">按值复制</td><td class="px-4 py-2 border border-slate-200">能改，但改的是副本</td><td class="px-4 py-2 border border-slate-200">小 struct、引用类型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">in</code></td><td class="px-4 py-2 border border-slate-200">按只读引用传入</td><td class="px-4 py-2 border border-slate-200">❌ 禁止修改</td><td class="px-4 py-2 border border-slate-200">较大只读 struct（如 <code class="bg-slate-100 px-1 rounded font-mono text-xs">in Vector2</code>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">ref</code></td><td class="px-4 py-2 border border-slate-200">按可写引用传入</td><td class="px-4 py-2 border border-slate-200">✅ 改的就是原变量</td><td class="px-4 py-2 border border-slate-200">确实需要原地修改时（慎用）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">out</code></td><td class="px-4 py-2 border border-slate-200">按输出引用传入</td><td class="px-4 py-2 border border-slate-200">必须在方法内赋值</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">TryParse(string, out int)</code></td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">in T</code> 很像 Go 里「传指针但约定只读」<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func f(p *Point)</code>——省掉复制，但 Go 的约定靠自觉，C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">in</code> 由编译器强制不可写。<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ref T</code> 则对应 Go 的可写指针参数。<br/>
          不过 Go 社区常建议：小 struct 直接按值传（跟 C# 默认一样），不要过度用指针；C# 也是同理——<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Vector2</code> 只有 16 字节，用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">in</code> 主要是语义表达「只读借用」，不必为所有 struct 都加 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">in</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>对 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">readonly struct</code>，所有实例成员自动就是 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">readonly</code>，不需要在每个方法上加 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">readonly</code> 修饰符（非 readonly struct 也可以给单个方法加 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">readonly</code> 来承诺不改字段）。另外 C# 10 起，record struct 也可以直接写 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">readonly record struct Point(int X, int Y);</code>——这通常是写不可变小值对象最省事的方式。</p>
        </aside>
      </section>

      <!-- 6. ref struct 与 Span -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          ref struct 与 Span&lt;T&gt; 简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ref struct</code> 是一种<strong>只能在栈上存在</strong>的特殊结构体（C# 7.2+）。它最重要的用途是封装 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;T&gt;</code>：一个指向<strong>连续内存片段</strong>的「零拷贝视图」（指针 + 长度）。你可以用它切片数组、字符串、栈内存而<strong>不分配新对象</strong>，是高性能解析、网络协议、游戏循环里的常用工具。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="refStructCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="refStructOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          例子中 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">numbers.AsSpan(1, 2)</code> 没有创建新数组，只是生成了一个「从下标 1 开始、长度 2」的窗口；改 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">middle[0]</code> 直接改到原数组 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">numbers[1]</code>。配套的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReadOnlySpan&lt;char&gt;</code> 是解析字符串（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">text.AsSpan()</code>）不产生子串分配的利器。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Span&lt;T&gt;</code> 非常像 Go 的 <strong>slice</strong>：都是「指向底层数组的视图」，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">span := arr[1:3]</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">arr.AsSpan(1, 2)</code> 一样共享底层存储、改视图就是改原数组、切片零分配。区别是 Go 的 slice 可以自由逃逸到堆上长期存活，而 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ref struct</code> 被编译器限制只能活在栈上（下一段的警告框），以此换取绝对的内存安全。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ref struct</code> 的限制很多（都是编译期检查）：不能装箱成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">object</code> / 接口；不能作为 class 或普通 struct 的字段、不能被数组元素持有；不能用于 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">async</code> / 迭代器方法（因为可能跨 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">await</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">yield</code> 存活）；不能作为泛型类型参数（除非该泛型支持 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">allows ref struct</code>）。写业务服务时一般不需要自己定义 ref struct，直接用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 就好。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>什么时候想到 Span？① 解析大字符串 / 文本协议时想避免 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Substring</code> 反复分配；② 处理网络缓冲区 / 文件字节块；③ 游戏里遍历顶点数据。日常业务代码（CRUD、Web API）用普通数组和集合就够了，不必强行上 Span——可读性优先。</p>
        </aside>
      </section>

      <!-- 7. record class 与 record struct -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          record class 与 record struct：值相等、with、主构造函数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          普通 class 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">==</code> 默认比较引用，两个内容一模一样的对象也不相等；想要「按字段值比较」得手写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Equals</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetHashCode</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString</code> 和复制逻辑——非常啰嗦。<strong>record</strong>（C# 9 引入 record class，C# 10 引入 record struct）把这一套全部自动生成：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>值相等</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">==</code> / <code class="bg-slate-100 px-1 rounded font-mono text-xs">!=</code> / <code class="bg-slate-100 px-1 rounded font-mono text-xs">Equals</code> 按所有字段/属性逐个比较；<code class="bg-slate-100 px-1 rounded font-mono text-xs">GetHashCode</code> 也按值生成。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>with 表达式</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">var p3 = p1 with { Price = 349m };</code> 复制一份并只改指定属性，原对象不变。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可读 ToString</strong>：自动输出 <code class="bg-slate-100 px-1 rounded font-mono text-xs">Product { Sku = SKU-001, Name = 机械键盘, Price = 399 }</code>，调试时一眼看清内容。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>主构造函数（positional record）</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">record Product(string Sku, string Name, decimal Price);</code> 一行声明全部字段，参数自动生成同名公开属性（record class 为 init-only，record struct 默认可读写，加 readonly 变只读），还会生成解构方法 <code class="bg-slate-100 px-1 rounded font-mono text-xs">Deconstruct</code>。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="recordBasicsCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="recordBasicsOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          再看主构造函数：<strong>positional record</strong> 本质就是「主构造函数 + 自动属性」。C# 12 起普通 class/struct 也能写主构造函数，但语义不同——参数只用于捕获到字段或方法里，<strong>不会自动生成公开属性</strong>。对比一下：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="primaryConstructorCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="primaryConstructorOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          record 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">with</code> 表达式 ≈ JS 的对象展开 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const p3 = { ...p1, price: 349 }</code>（返回新对象，不改原对象）；<br/>
          值相等 ≈ 深比较 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">lodash.isEqual(p1, p2)</code>，区别是 C# 把它内置成了类型行为；<br/>
          positional record ≈ TS 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">type Product = { readonly sku: string; readonly name: string; readonly price: number }</code> + 构造函数 + 自动 equals + 自动 toString 打包成一个 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">readonly</code> 对象，和 Immutable.js / Immer 的「不可变数据」理念如出一辙。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>record 的三个易错点：① <strong>record struct 的 positional 属性默认是可读写的</strong>（除非声明成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">readonly record struct</code>），需要不可变请显式加 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">readonly</code>；② <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">with</code> 是<strong>浅拷贝</strong>——如果属性是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>，新旧对象会共享同一个列表引用；③ record class 的引用字段参与值比较时用的也是该字段的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Equals</code>：两个内容相同但不同实例的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List</code> 会被判为不相等（比较的是列表引用），所以做值相等模型时优先用不可变集合或值类型字段。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>用 record 做<strong>数据传输对象（DTO）、API 请求/响应模型、领域事件、配置快照、状态枚举式对象</strong>——它们天然适合不可变 + 值相等。需要大量可变状态、继承层次复杂、有身份标识的实体（如带 Id 的数据库实体）仍然用普通 class。</p>
        </aside>
      </section>

      <!-- 8. 不可变数据建模实战 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          不可变数据建模实战：订单状态流转
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          实际业务里，record + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">with</code> 最适合表达<strong>「状态流转」</strong>：每次操作产生一个新版本的不可变对象，旧的版本原封不动地留下来（方便审计、回滚、对比、并发安全）。下面模拟一笔订单从创建 → 支付 → 发货的流转：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="orderImmutableCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="orderImmutableOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意例子里的细节：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">paid</code> 是用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">created with { Status = "Paid" }</code> 得到的<strong>新对象</strong>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">created</code> 的状态和行数都没变；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">shipped</code> 加了新商品行时用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Append(...).ToList()</code> 构造了<strong>新的列表</strong>，而不是修改旧列表。计算属性 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Subtotal</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Total</code> 只依赖只读数据，永远不会出现「改了行项目却忘了重算总价」的不一致。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这就是 React / Redux 的状态更新模式：reducer 不能改旧 state，而是返回一个新对象 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">return { ...state, status: 'Paid' }</code>；C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">created with { Status = "Paid" }</code> 是同样的思想，同时还能让 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">created</code> 这个「历史快照」继续安全地被引用。Vue 的 Pinia 里直接改 state 虽然方便，但一旦出现多版本对比 / 时间旅行调试，就会怀念不可变更新。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里表达同样的模型，通常是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type Order struct { ID string; Lines []OrderLine; Status string }</code>，但要自己注意切片共享问题：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">o2 := o1; o2.Status = "Paid"</code> 虽然是值复制，但 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Lines</code> 这个切片头仍指向同一个底层数组；要新增行得 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">append(append([]OrderLine{}, o1.Lines...), line)</code> 才是独立副本。C# 的 record <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">with</code> 帮你省掉手写复制，但同样要注意「浅拷贝」——<strong>集合字段要自己新建</strong>，两端道理一样。Go 里比较两个模型常用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">reflect.DeepEqual</code> 或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">github.com/google/go-cmp/cmp.Equal</code>，C# 的 record 则内置了值相等（集合字段除外）。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不可变建模有个「假不可变」陷阱：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;OrderLine&gt;</code> 只是<strong>编译期接口</strong>，调用方拿到后仍可以强转回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List&lt;OrderLine&gt;</code> 并 Add；而且 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">with</code> 后新旧 Order 会共享同一个列表对象。真要严格不可变，请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ImmutableArray&lt;T&gt;</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ImmutableList&lt;T&gt;</code>（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">System.Collections.Immutable</code>），或像示例那样每次显式创建新集合并对外只暴露只读视图。</p>
        </aside>
      </section>

      <!-- 9. 对比与选型 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          class / struct / record 对比与选型
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">class</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">struct</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">record class</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">record struct</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">类型类别</td><td class="px-4 py-2 border border-slate-200">引用</td><td class="px-4 py-2 border border-slate-200">值</td><td class="px-4 py-2 border border-slate-200">引用</td><td class="px-4 py-2 border border-slate-200">值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">赋值 / 传参</td><td class="px-4 py-2 border border-slate-200">复制引用</td><td class="px-4 py-2 border border-slate-200">复制整个值</td><td class="px-4 py-2 border border-slate-200">复制引用</td><td class="px-4 py-2 border border-slate-200">复制整个值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">默认相等语义</td><td class="px-4 py-2 border border-slate-200">引用相等</td><td class="px-4 py-2 border border-slate-200">逐字段 Equals，但无内置 <code class="bg-slate-100 px-1 rounded font-mono text-xs">==</code></td><td class="px-4 py-2 border border-slate-200">逐字段值相等（含 <code class="bg-slate-100 px-1 rounded font-mono text-xs">==</code>）</td><td class="px-4 py-2 border border-slate-200">逐字段值相等（含 <code class="bg-slate-100 px-1 rounded font-mono text-xs">==</code>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">with 表达式</td><td class="px-4 py-2 border border-slate-200">❌ 需手写复制</td><td class="px-4 py-2 border border-slate-200">❌ 需手写复制</td><td class="px-4 py-2 border border-slate-200">✅</td><td class="px-4 py-2 border border-slate-200">✅</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">ToString</td><td class="px-4 py-2 border border-slate-200">类型全名</td><td class="px-4 py-2 border border-slate-200">类型全名</td><td class="px-4 py-2 border border-slate-200">自动打印字段</td><td class="px-4 py-2 border border-slate-200">自动打印字段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">positional 属性</td><td class="px-4 py-2 border border-slate-200">需自己写</td><td class="px-4 py-2 border border-slate-200">需自己写</td><td class="px-4 py-2 border border-slate-200">init-only</td><td class="px-4 py-2 border border-slate-200">读写；<code class="bg-slate-100 px-1 rounded font-mono text-xs">readonly</code> 后 init-only</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">继承</td><td class="px-4 py-2 border border-slate-200">✅ 单继承</td><td class="px-4 py-2 border border-slate-200">❌</td><td class="px-4 py-2 border border-slate-200">✅ 可继承 record</td><td class="px-4 py-2 border border-slate-200">❌</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">典型用途</td><td class="px-4 py-2 border border-slate-200">实体、服务、可变状态、大对象</td><td class="px-4 py-2 border border-slate-200">坐标、颜色、小值（须不可变设计）</td><td class="px-4 py-2 border border-slate-200">DTO、事件、配置、领域模型</td><td class="px-4 py-2 border border-slate-200">小型不可变值对象</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-slate-800 font-semibold mb-2">选型速查</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>小型值对象</strong>（点、尺寸、颜色、金额、ID、时间范围）→ <code class="bg-slate-100 px-1 rounded font-mono text-xs">readonly record struct</code> 或 <code class="bg-slate-100 px-1 rounded font-mono text-xs">readonly struct</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据传输 / 不可变模型 / 快照</strong>（API DTO、事件、配置、订单流转）→ <code class="bg-slate-100 px-1 rounded font-mono text-xs">record</code>（record class）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>需要身份、可变状态、共享引用、继承或体积较大</strong>（Service、Repository、游戏实体、UI 组件状态）→ 普通 <code class="bg-slate-100 px-1 rounded font-mono text-xs">class</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>零分配切片 / 高性能解析</strong> → <code class="bg-slate-100 px-1 rounded font-mono text-xs">ref struct</code> + <code class="bg-slate-100 px-1 rounded font-mono text-xs">Span&lt;T&gt;</code>，日常业务不必用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拿不准</strong> → 默认写 <code class="bg-slate-100 px-1 rounded font-mono text-xs">class</code>；如果发现自己手写了 Equals / ToString / 复制构造函数，就该换成 <code class="bg-slate-100 px-1 rounded font-mono text-xs">record</code>。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          选型可以对照前端：<strong>class ≈ 组件实例 / 单例 store</strong>（有身份、有可变状态、被多处共享）；<strong>struct ≈ 原始值或不可变 tuple</strong>（谁拿到都是独立一份）；<strong>record ≈ 不可变的 Props / Redux state 切片</strong>（按内容比较、更新靠产生新对象）。Node.js 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Buffer</code> 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">subarray()</code> 零拷贝共享底层内存，则很像 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Span&lt;T&gt;</code> 的切片。</p>
        </aside>
      </section>

      <!-- 10. 常见错误与最佳实践 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与最佳实践
        </h2>
        <h3 class="text-slate-800 font-semibold mb-2">错误 1：在属性 / 索引器返回的 struct 上直接改字段</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">list[0].Value = 10;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">holder.Counter.Value = 10;</code> 都会触发 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CS1612</code> 编译错误——因为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">list[0]</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">holder.Counter</code> 是值不是变量。解决办法：要么按第 4 节「取出 → 修改 → 放回」，要么直接把 struct 做成不可变，用返回新值的方法/属性替换。
        </p>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">错误 2：以为 record struct 也是不可变的</h3>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="Program.cs" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">错误 3：把 struct 当成「更快的 class」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>struct 一旦变大（字段多、含数组/字符串引用），每次赋值、传参、返回都会整块复制，反而更慢；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>把 struct 装进 <code class="bg-slate-100 px-1 rounded font-mono text-xs">List&lt;T&gt;</code> 以外的非泛型集合（如 <code class="bg-slate-100 px-1 rounded font-mono text-xs">ArrayList</code> / <code class="bg-slate-100 px-1 rounded font-mono text-xs">object</code>）会<strong>装箱</strong>，每次读写都产生堆分配与拆箱，性能反而倒退；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>需要继承、虚方法分派、引用共享、可空对象语义时，本来就该用 class。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把规则浓缩成三句话：① <strong>自定义 struct 默认不可变</strong>（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">readonly struct</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">readonly record struct</code>），修改一律返回新值；② <strong>数据模型优先 record</strong>（值相等 + with + 可读 ToString），带身份和行为的实体用 class；③ <strong>不可变模型的集合字段要在 with 里新建</strong>，别共享可变 List。做到这三点，值类型和记录类型的好处你都能吃满，坑基本都能绕开。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想确认编译器到底给 record 生成了什么？用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">ildasm</code>、ILSpy 或 sharplab.io 反编译看一眼 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Product</code>，你会看到 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Equals</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">GetHashCode</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">ToString</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">&lt;Clone&gt;$</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">PrintMembers</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Deconstruct</code> 这些自动成员——它们不是魔法，只是省了你手写。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>struct 是值类型</strong>：赋值 / 传参 / 返回都复制整个值；class 复制引用、共享对象。值类型通常局部在栈上，但作为字段、数组元素、装箱后会在堆上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可变 struct 的坑</strong>：List 索引器、属性 getter、foreach 迭代变量拿到的都是副本，调用修改方法会静默无效（字段赋值为 CS1612 编译错误），必须「取出 → 修改 → 放回」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>readonly struct</strong>：编译器保证字段只读，杜绝副作用；<code class="bg-slate-100 px-1 rounded font-mono text-xs">in</code> 参数按只读引用传参避免复制，<code class="bg-slate-100 px-1 rounded font-mono text-xs">ref</code> 才是可写引用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ref struct</strong>：只能活在栈上，<code class="bg-slate-100 px-1 rounded font-mono text-xs">Span&lt;T&gt;</code> 是零拷贝内存视图（类似 Go slice），不能装箱、不能当字段、不能跨 await。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>record</strong>：自动生成值相等（<code class="bg-slate-100 px-1 rounded font-mono text-xs">Equals</code> / <code class="bg-slate-100 px-1 rounded font-mono text-xs">GetHashCode</code> / <code class="bg-slate-100 px-1 rounded font-mono text-xs">==</code>）、可读 <code class="bg-slate-100 px-1 rounded font-mono text-xs">ToString</code>、<code class="bg-slate-100 px-1 rounded font-mono text-xs">with</code> 复制修改和 <code class="bg-slate-100 px-1 rounded font-mono text-xs">Deconstruct</code>；positional record 用主构造函数一行声明字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>record class vs record struct</strong>：前者引用类型、positional 属性 init-only；后者值类型、positional 属性默认可写，加 <code class="bg-slate-100 px-1 rounded font-mono text-xs">readonly</code> 才真正不可变。<code class="bg-slate-100 px-1 rounded font-mono text-xs">with</code> 是浅拷贝，集合字段要新建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不可变数据建模</strong>：用 record + <code class="bg-slate-100 px-1 rounded font-mono text-xs">with</code> 表达状态流转与快照，旧版本天然保留，适合 DTO、事件、配置、订单等场景。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 一句话记住：</strong><strong>要「独立的小数值」用不可变 struct，要「按内容相等、复制改一点」用 record，要「身份、共享、可变行为」用 class。</strong>下一节进入阶段 3 类型系统，从枚举与位标志开始。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-2-7-interfaces'" text="← 上一节：接口与抽象类" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-1-enums'" text="下一节：枚举与位标志 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 struct" },
  { id: "sec-2", name: "struct 基本语法与值语义" },
  { id: "sec-3", name: "栈分配与复制：执行流程" },
  { id: "sec-4", name: "可变 struct 的坑" },
  { id: "sec-5", name: "readonly struct 与 in 参数" },
  { id: "sec-6", name: "ref struct 与 Span<T>" },
  { id: "sec-7", name: "record class 与 record struct" },
  { id: "sec-8", name: "不可变数据建模实战" },
  { id: "sec-9", name: "class / struct / record 对比与选型" },
  { id: "sec-10", name: "常见错误与最佳实践" },
  { id: "sec-11", name: "小结" },
]

const valueSemanticsCode = `using System;

Point a = new Point(1, 2);
Point b = a;          // 值复制：b 是独立的一份
b.X = 100;            // 只改 b，不影响 a
Console.WriteLine($"struct: a = {a}, b = {b}");

PointClass ca = new PointClass(1, 2);
PointClass cb = ca;   // 引用复制：ca 和 cb 指向同一个对象
cb.X = 100;
Console.WriteLine($"class:  ca = {ca}, cb = {cb}");

// 传参同样是复制：方法内部改不到外面的 struct
Point c = new Point(5, 5);
TryMove(c);
Console.WriteLine($"传参后 c = {c}");

// 数组里的 struct 连续存储；数组元素是变量，可以直接改字段
Point[] path = { new Point(0, 0), new Point(1, 1), new Point(2, 2) };
path[0].X = 9;
Console.WriteLine($"path[0] = {path[0]}");

static void TryMove(Point p)
{
    p.X = 999;        // 修改的是形参（副本）
}

// ===== struct：值类型，按值复制 =====
struct Point
{
    public int X;
    public int Y;

    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }

    public override string ToString() => $"({X}, {Y})";
}

// ===== class：引用类型，按引用复制 =====
class PointClass
{
    public int X;
    public int Y;

    public PointClass(int x, int y)
    {
        X = x;
        Y = y;
    }

    public override string ToString() => $"({X}, {Y})";
}`

const valueSemanticsOutput = `$ dotnet run
struct: a = (1, 2), b = (100, 2)
class:  ca = (100, 2), cb = (100, 2)
传参后 c = (5, 5)
path[0] = (9, 0)`

const mutablePitfallCode = `using System;
using System.Collections.Generic;

// ⚠️ 坑 1：List 索引器返回的是副本，修改方法「看起来改了」，其实改的是副本
var list = new List<Counter> { new Counter() };
list[0].Increment();                    // 能编译，但改的是临时副本
Console.WriteLine($"list[0].Value = {list[0].Value}");   // 0（没生效）
// list[0].Value = 10;                  // ❌ 编译错误 CS1612：索引器返回的不是变量

// ✅ 正确做法：取出副本 → 修改 → 放回
Counter temp = list[0];
temp.Increment();
list[0] = temp;
Console.WriteLine($"修正后 list[0].Value = {list[0].Value}"); // 1

// ⚠️ 坑 2：属性 getter 同样返回副本
var holder = new CounterHolder { Counter = new Counter() };
holder.Counter.Increment();             // 能编译，但改的是临时副本
Console.WriteLine($"holder.Counter.Value = {holder.Counter.Value}"); // 0

// ⚠️ 坑 3：foreach 迭代变量是副本，修改不会写回集合
foreach (Counter c in list)
{
    c.Increment();                      // 合法，但只改了局部副本
    Console.WriteLine($"foreach 副本 = {c.Value}"); // 2
}
Console.WriteLine($"集合元素仍是 = {list[0].Value}"); // 1

// ✅ 推荐的不可变 struct：修改时返回新值，语义清晰、没有隐形副本
var counter = new ImmutableCounter(0);
counter = counter.Increment();
Console.WriteLine($"不可变 struct: {counter.Value}"); // 1

// ===== 可变 struct（仅用于演示坑） =====
struct Counter
{
    public int Value;

    public void Increment() => Value++;
}

class CounterHolder
{
    public Counter Counter { get; set; }
}

// ===== 推荐的不可变 readonly struct =====
readonly struct ImmutableCounter
{
    public int Value { get; }

    public ImmutableCounter(int value) => Value = value;

    public ImmutableCounter Increment() => new(Value + 1);
}`

const mutablePitfallOutput = `$ dotnet run
list[0].Value = 0
修正后 list[0].Value = 1
holder.Counter.Value = 0
foreach 副本 = 2
集合元素仍是 = 1
不可变 struct: 1`

const readonlyStructCode = `using System;

var origin = new Vector2(0, 0);
var velocity = new Vector2(3, 4);
var next = origin.Add(velocity);
Console.WriteLine($"next = {next}，长度 = {next.Length:F2}");

Console.WriteLine($"next 离原点超过 4 吗？{next.IsFarFrom(origin, 4)}");
Console.WriteLine($"next 离原点超过 5 吗？{next.IsFarFrom(origin, 5)}");
Console.WriteLine($"原点到 next 的距离平方 = {origin.DistanceSquaredTo(next)}");
Console.WriteLine($"origin 没被改变：{origin}");

// readonly struct：所有字段 / 属性只能在构造函数里赋值
readonly struct Vector2
{
    public double X { get; }
    public double Y { get; }

    public Vector2(double x, double y)
    {
        X = x;
        Y = y;
    }

    public double Length => Math.Sqrt(X * X + Y * Y);

    // 修改操作返回新实例，不碰自身
    public Vector2 Add(Vector2 other) => new(X + other.X, Y + other.Y);

    // in 参数：按只读引用传入，避免复制；方法内不能用 other.X = ...
    public bool IsFarFrom(in Vector2 other, double threshold)
    {
        double dx = X - other.X;
        double dy = Y - other.Y;
        return dx * dx + dy * dy > threshold * threshold;
    }

    public double DistanceSquaredTo(in Vector2 other)
    {
        double dx = X - other.X;
        double dy = Y - other.Y;
        return dx * dx + dy * dy;
    }

    public override string ToString() => $"({X}, {Y})";
}`

const readonlyStructOutput = `$ dotnet run
next = (3, 4)，长度 = 5.00
next 离原点超过 4 吗？True
next 离原点超过 5 吗？False
原点到 next 的距离平方 = 25
origin 没被改变：(0, 0)`

const refStructCode = `using System;

int[] numbers = { 1, 2, 3, 4 };
var view = new ArrayWindow(numbers);    // int[] 隐式转 Span<int>，不复制数据
Console.WriteLine($"总和 = {view.Sum()}");

// Span<T> 切片：零分配地取子区间
Span<int> middle = numbers.AsSpan(1, 2);   // 元素 2, 3
middle[0] = 20;                            // 改切片 = 改原数组
Console.WriteLine($"numbers = [{string.Join(", ", numbers)}]");

int sliceSum = 0;
foreach (int n in middle) sliceSum += n;
Console.WriteLine($"切片总和 = {sliceSum}");

// ref struct 的限制（取消注释会编译失败）：
// object boxed = new ArrayWindow(numbers);     // ❌ ref struct 不能装箱
// class Holder { public ArrayWindow Window; }  // ❌ 不能作为 class 字段
// async Task ReadAsync() { var w = new ArrayWindow(numbers); await Task.Yield(); } // ❌ 不能跨 await

ref struct ArrayWindow
{
    private readonly Span<int> _span;

    public ArrayWindow(Span<int> span) => _span = span;

    public int Sum()
    {
        int sum = 0;
        foreach (int n in _span) sum += n;
        return sum;
    }
}`

const refStructOutput = `$ dotnet run
总和 = 10
numbers = [1, 20, 3, 4]
切片总和 = 23`

const recordBasicsCode = `using System;

// ===== record class：引用类型 + 值相等 + with =====
var p1 = new Product("SKU-001", "机械键盘", 399m);
var p2 = new Product("SKU-001", "机械键盘", 399m);
var p3 = p1 with { Price = 349m };   // 复制一份并改一个属性（p1 不变）

Console.WriteLine($"p1 == p2 : {p1 == p2}");                              // True：逐字段值相等
Console.WriteLine($"ReferenceEquals(p1, p2) : {ReferenceEquals(p1, p2)}"); // False：两个不同对象
Console.WriteLine(p1);
Console.WriteLine(p3);
Console.WriteLine($"p1.Price 仍是 {p1.Price}");

// ===== record struct：值类型 + 值相等 + with =====
var m1 = new Money(12.5m, "CNY");
var m2 = new Money(12.5m, "CNY");
var m3 = m1 with { Amount = 20m };

Console.WriteLine($"m1 == m2 : {m1 == m2}");   // True
Console.WriteLine($"{m1.Currency} {m1.Amount:F2}");
Console.WriteLine($"{m3.Currency} {m3.Amount:F2}");

// 非 positional 写法：自己定义 init-only 属性
var config = new AppConfig { Name = "blitz", Port = 8080 };
var debugConfig = config with { Port = 5000 };
Console.WriteLine($"config.Port = {config.Port}, debugConfig.Port = {debugConfig.Port}");

// positional record：主构造函数参数自动生成同名属性（init-only）
record Product(string Sku, string Name, decimal Price);

// record struct：positional 属性默认可读写（想要不可变请写 readonly record struct）
record struct Money(decimal Amount, string Currency);

record AppConfig
{
    public string Name { get; init; } = "";
    public int Port { get; init; } = 80;
}`

const recordBasicsOutput = `$ dotnet run
p1 == p2 : True
ReferenceEquals(p1, p2) : False
Product { Sku = SKU-001, Name = 机械键盘, Price = 399 }
Product { Sku = SKU-001, Name = 机械键盘, Price = 349 }
p1.Price 仍是 399
m1 == m2 : True
CNY 12.50
CNY 20.00
config.Port = 8080, debugConfig.Port = 5000`

const primaryConstructorCode = `using System;

var svc = new GreetingService("Hello");
svc.Say("World");

var greeting = new Greeting("Hi", "C#");
Console.WriteLine(greeting.Message);
Console.WriteLine(greeting);

// C# 12 主构造函数：普通类也能写，
// 但参数只用于捕获，不会自动变成公开属性
class GreetingService(string prefix)
{
    private readonly string _prefix = prefix;

    public void Say(string name) => Console.WriteLine($"{_prefix}, {name}!");
}

// positional record：主构造函数的参数自动生成 init-only 公开属性
record Greeting(string Prefix, string Name)
{
    public string Message => $"{Prefix}, {Name}!";
}`

const primaryConstructorOutput = `$ dotnet run
Hello, World!
Hi, C#!
Greeting { Prefix = Hi, Name = C#, Message = Hi, C#! }`

const orderImmutableCode = `using System;
using System.Collections.Generic;
using System.Linq;

var lines = new List<OrderLine>
{
    new("SKU-001", 2, 199.5m),
    new("SKU-007", 1, 89m),
};

// 每次状态变化都产生一个新对象，旧版本保持原样
var created = new Order("ORD-1001", "Alice", lines, "Created");
var paid = created with { Status = "Paid" };
var shipped = created with
{
    Status = "Shipped",
    // 新增行：新建列表，而不是往旧列表里 Add
    Lines = lines.Append(new OrderLine("SKU-010", 1, 29.9m)).ToList(),
};

Console.WriteLine($"created: {created.Id} {created.Status} 总价 {created.Total:F2}");
Console.WriteLine($"paid:    {paid.Id} {paid.Status} 总价 {paid.Total:F2}");
Console.WriteLine($"shipped: {shipped.Id} {shipped.Status} 总价 {shipped.Total:F2}");
Console.WriteLine($"created 未受影响: 状态 {created.Status}，行数 {created.Lines.Count}");

// ===== 不可变领域模型 =====
record OrderLine(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal Subtotal => Quantity * UnitPrice;
}

record Order(string Id, string Customer, IReadOnlyList<OrderLine> Lines, string Status)
{
    public decimal Total => Lines.Sum(line => line.Subtotal);
}`

const orderImmutableOutput = `$ dotnet run
created: ORD-1001 Created 总价 488.00
paid:    ORD-1001 Paid 总价 488.00
shipped: ORD-1001 Shipped 总价 517.90
created 未受影响: 状态 Created，行数 2`

const errorCode = `using System;

// ❌ record struct 的 positional 属性默认是可读写的
var p = new Point(1, 2);
p.X = 100;                // 能编译！p 被修改了
Console.WriteLine(p.X);   // 100

// ✅ 想要不可变：加 readonly（属性变成 init-only）
var sp = new SafePoint(1, 2);
// sp.X = 100;            // ❌ 编译错误：init-only 属性只能在初始化时赋值

// ✅ 或者用 with 产生新值（readonly record struct 也支持 with）
var moved = sp with { X = 100 };
Console.WriteLine($"{sp} -> {moved}"); // SafePoint { X = 1, Y = 2 } -> SafePoint { X = 100, Y = 2 }

// ===== 类型声明（顶级语句之后） =====
record struct Point(int X, int Y);

readonly record struct SafePoint(int X, int Y);`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">⏳ 延迟执行与表达式树</h1>
          <p class="text-sm text-slate-500 mt-1">LINQ 查询为什么“定义时不执行”？IEnumerable 流水线、yield 迭代器、Expression 表达式树与 EF Core SQL 翻译</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段4 · 第7节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          延迟执行（Deferred Execution）：查询只是一份“说明书”
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前两节的 LINQ 都有一个共同点：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Select</code> 这些方法返回的是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，而不是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>。
          它们<strong>不会立刻遍历数据</strong>，只是把你写的 lambda 和上游数据源“串”成一个管道对象。
          真正开始计算，发生在<strong>枚举</strong>的那一刻——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToList()</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count()</code> 等消费方“拉取”元素时。
        </p>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🧠 执行流程拆解</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
            <li><strong>定义阶段</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">numbers.Where(...)</code> 返回一个迭代器对象，内部只存了“源集合”和“判断 lambda”，<strong>0 次</strong>元素访问。</li>
            <li><strong>链式组合</strong>：继续 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.Select(...).Take(3)</code> 也只是再包一层迭代器，形成一条<strong>流水线</strong>。</li>
            <li><strong>触发阶段</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetEnumerator()</code>，最外层迭代器开始向上游“拉”第一个元素。</li>
            <li><strong>逐元素流动</strong>：元素从源集合出发，依次穿过 Where 的过滤、Select 的投影，满足条件才被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield</code> 给 foreach；<strong>一个元素走完全部管道，才处理下一个</strong>（不是每层各自跑完一遍）。</li>
            <li><strong>结束</strong>：源集合耗尽（或下游 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Take</code> 达到数量），枚举器被 Dispose。</li>
            <li><strong>再次枚举</strong>：整个流水线<strong>从头再跑一遍</strong>，读取到的是数据源的<strong>最新状态</strong>。</li>
          </ol>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeDeferred" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputDeferred" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          定义 <code>var query = numbers.Where(...)</code> 时，lambda 里的 <code>Console.WriteLine</code> <strong>一次都不会输出</strong>。
          只有 foreach / ToList / Count 等消费操作才会触发执行。而且第二次 foreach 会<strong>重新执行整个查询</strong>，也会看到定义之后源集合新增的元素（示例里新加的 8 也被查出来了）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          注意：JS 的 <code>arr.filter().map()</code> 是<strong>立即执行</strong>的，每次都返回新数组；C# LINQ 的延迟执行更像
          <strong>JS 生成器函数 <code>function*</code></strong> 或 RxJS 的 <code>Observable.pipe()</code>——定义时只是把操作符挂上去，
          订阅/调用 <code>next()</code>（C# 里是 <code>foreach</code> / <code>ToList()</code>）才真正跑。另一个类比是 Node 里的
          <strong>Readable Stream 管道</strong>：<code>src.pipe(filter).pipe(map)</code> 建好管道后，数据是一段一段流过去的。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          在 Go 里，<code>for _, v := range slice</code> 是立刻把切片走一遍的（类似 <code>foreach</code> 直接写在 List 上）；
          C# 的查询对象更像是 Go 里返回一个<strong>迭代函数</strong> <code>func(yield func(T) bool)</code>（Go 1.23 的 <code>iter.Seq[T]</code>），
          或者一个还没被 <code>range</code> 的 channel：你建好管道的时候什么也没算，<code>range</code> / 消费时才开始拉数据。
          区别是 C# 的 LINQ 操作符由标准库提供、可无限链式拼接，Go 需要自己写迭代函数或手写循环。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          延迟查询就像<strong>点外卖时收藏的“菜单组合”</strong>：你写下“麻辣烫 + 不要香菜 + 加宽粉”，只是记下了规则，还没开始做；
          真正下单（枚举）时厨房才按当时的价格、当时的库存来做。如果中途换了菜单上的价格（源集合/捕获变量变了），下次下单就按新价格算。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          立即执行：ToList / ToArray / Count / First 等操作符
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          LINQ 操作符可以分成两类：<strong>延迟操作符</strong>（返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，只组装管道）
          和<strong>立即操作符</strong>（触发枚举并返回一个具体结果：集合、数字、单个元素或 bool）。
          只要结果不再是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，查询就一定已经被执行了。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类别</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型操作符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明 / 是否短路</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>延迟</strong>（返回序列）</td>
                <td class="px-4 py-2 border border-slate-200">Where / Select / SelectMany / OrderBy / ThenBy / GroupBy / Join / Distinct / Skip / Take / Reverse / Concat / Union</td>
                <td class="px-4 py-2 border border-slate-200">只建管道，枚举时才执行</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>物化</strong>（把序列落袋）</td>
                <td class="px-4 py-2 border border-slate-200">ToList / ToArray / ToDictionary / ToHashSet / ToLookup / CopyTo</td>
                <td class="px-4 py-2 border border-slate-200">完整枚举一次，结果固定下来</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>聚合</strong></td>
                <td class="px-4 py-2 border border-slate-200">Count / LongCount / Sum / Min / Max / Average / Aggregate</td>
                <td class="px-4 py-2 border border-slate-200">完整枚举（Count(predicate) 也是）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>判定</strong>（可短路）</td>
                <td class="px-4 py-2 border border-slate-200">Any / All / Contains / SequenceEqual</td>
                <td class="px-4 py-2 border border-slate-200">Any 找到第一个就停；All 找到反例就停</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>取元素</strong>（可短路）</td>
                <td class="px-4 py-2 border border-slate-200">First / FirstOrDefault / Last / Single / ElementAt / Any</td>
                <td class="px-4 py-2 border border-slate-200">First 拿到第一个就停，不读完整个序列</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeImmediate" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputImmediate" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          从输出里能看到几个关键事实：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count()</code> 完整跑了 10 个元素；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">First()</code> 只检查了 2 个元素就短路返回；
          接下来 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Any()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Max()</code>
          又重新从 1 开始跑，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">checks</code> 一路飙升到 32。
          而一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToList()</code> 物化之后，再对结果做 Count / First，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">checks</code> 就不动了。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          需要<strong>多个结果</strong>（长度、遍历、多次访问）时，先 <code>ToList()</code> 物化一次；
          只需要<strong>一个答案</strong>（存不存在、第一个、最大值）时，直接用延迟管道 + 短路操作符（Any / First / Max），避免无谓地把全部元素算完。
          注意 <code>Count() &gt; 0</code> 不如 <code>Any()</code>——前者要读完整个序列，后者找到第一个就停。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>ToList()</code> 就像 JS 里的 <code>[...iterable]</code> 或 <code>Array.from(iterable)</code>——把惰性迭代器一次性展开成数组快照；
          <code>First()</code> 像 <code>iterator.next().value</code>（只取第一个），<code>Any()</code> 像 <code>arr.some(pred)</code> 的短路语义。
          在 JS 中数组方法天然急切执行，所以不存在“我定义了一个 filter 但结果会自己变”的坑；在 C# 里要主动意识到查询对象是“活的”。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          物化一次再复用，相当于 Go 里先把 map/slice 查出来存成 <code>result := make([]User, 0)</code>，后面反复读的都是那份内存数据；
          而把 <code>query</code> 直接在多个函数里 foreach，就像把“每次重新查数据库的闭包”传来传去——Go 里如果每次都调用 <code>db.Query(...)</code>，
          每次拿到的自然也是最新数据。C# 的陷阱在于<strong>看起来像普通集合变量，实际却是个每次都重新执行的查询</strong>。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          延迟执行的坑：重复枚举与捕获变量变化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          延迟执行带来两个高频 bug：
          <strong>（1）重复枚举</strong>——同一个查询被多次消费（甚至在一次调用链里隐式多次），耗时操作（查库、序列化、远程调用）会重复执行，结果也可能每次不同；
          <strong>（2）闭包捕获变量</strong>——lambda 捕获的是<strong>变量（或字段）</strong>，不是定义查询时那一刻的值，枚举时读到的是变量的<strong>当前值</strong>。
          第二个坑和 LINQ 的延迟特性叠加后特别隐蔽：查询定义得好好的，中间改了一下变量，foreach 出来的结果就“变了”。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCapture" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCapture" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          逐条看输出：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">high</code> 定义时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">threshold</code> 是 3，
          但枚举前改成了 6，所以结果是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">8</code>；
          再改成 0，同一份查询又返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1,2,5,8</code>。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">for</code> 循环里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">i</code>
          在整个循环中只有<strong>一个变量</strong>，三次 <code>Where</code> 捕获的都是它，循环结束时 <code>i == 3</code>，于是三个查询都变成 <code>v &gt; 15</code>，全部只产出 20。
          在循环体内写 <code>int captured = i;</code> 复制一份局部变量后，每个查询才有各自的副本。
          而 <code>foreach</code> 的迭代变量从 C# 5 起就是<strong>每次迭代独立</strong>的，所以直接用 <code>factor</code> 反而没坑。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <code>for</code> 循环里的循环变量是<strong>共享的</strong>，<code>foreach</code> 的是<strong>每次迭代独立的</strong>——这是 C# 5 的语义修正，老代码里两类写法都常见。
          另外，即使你在循环里写了 <code>int captured = i;</code>，只要查询<strong>在循环外</strong>才被枚举，而 <code>captured</code> 在循环内不再被改，
          就是安全的；真正危险的是<strong>捕获了会被后续修改的变量/字段</strong>（如配置对象、累加器、共享计数）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          把“查询定义”和“结果快照”分清：<br/>
          • 需要固定结果、多处复用、或跨异步/计时器/线程使用时：定义查询后立刻 <code>ToList()</code> / <code>ToArray()</code>，把必要参数先赋值给局部变量；<br/>
          • lambda 里尽量只引用<strong>不会被后续修改</strong>的局部变量；如果必须用可变配置，先在定义前 <code>var limit = _config.Limit;</code> 固定下来；<br/>
          • 不要在下游重复写同一个查询（如 <code>list.Where(p).Count()</code> 和 <code>foreach (var x in list.Where(p))</code>），物化一次或改用 <code>Any()</code>；<br/>
          • 循环里创建延迟查询时，用<code>局部复制</code>或直接<code>ToList()</code>收藏结果，避免所有查询指向同一个循环变量。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          捕获变量就像你写了张便签：“去 3 号窗口取货”。这里的“3 号窗口”不是数字 3，而是一个写着 <strong>“3 号窗口”的指示牌</strong>。
          如果中途有人把牌子换成了“6 号窗口”，等你真的去取货时读到的就是 6。想固定下来，要么当场取货（物化），要么把“3”抄成不会再改变的私人记录（局部副本）。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          yield return：LINQ 延迟执行的底层引擎
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么 LINQ 能延迟执行？因为 .NET 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 模型天然支持“按需生产”：
          只要方法体里出现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield return</code>，C# 编译器就会把它改写成一个小型<strong>状态机类</strong>，
          实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerator&lt;T&gt;</code> 的 <code>MoveNext()</code> / <code>Current</code>。
          LINQ 的 <code>Where</code>、<code>Select</code> 等标准库方法，本质上就是“内部包了一个带 <code>yield</code> 的迭代器”，所以它们天然延迟。
        </p>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🧠 编译器帮你生成的“状态机”大概做了什么</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
            <li>调用<strong>迭代器方法</strong> <code>EvenNumbers(8)</code> 时，不执行方法体，只 new 一个状态机对象并保存参数 <code>max = 8</code>，此时状态 = 0（未开始）。</li>
            <li>调用 <code>GetEnumerator()</code> 返回状态机自身（首次枚举开始）。</li>
            <li>第一次 <code>MoveNext()</code>：状态机“跳转”到方法体开头，执行到第一个 <code>yield return</code>，保存当前局部变量（循环变量 <code>i</code> 等），挂起并返回 true。</li>
            <li>消费方读取 <code>Current</code> 拿到 0；下次 <code>MoveNext()</code> 从挂起点接着跑，恢复局部变量，继续到下一个 <code>yield</code>。</li>
            <li>循环结束执行到方法尾 / <code>yield break</code>：返回 false，枚举结束；若下游提前停止（如 <code>Take(3)</code>），则调用 <code>Dispose()</code>，<strong>不会执行挂起点之后的剩余代码</strong>，但会执行 <code>finally</code> 块。</li>
          </ol>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeYield" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputYield" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          从输出可以看到：
          <strong>①</strong> 只有 foreach 开始后才出现 <code>[迭代器启动]</code>、<code>[产出 0]</code>，而且“产出一个、消费一个”交替进行；
          <strong>②</strong> <code>Take(3)</code> 在拿到 0、2、4 后立刻停止，<code>[迭代器结束]</code> 没有打印——枚举器被提前 Dispose 了；
          <strong>③</strong> <code>Fibonacci()</code> 里是 <code>while (true)</code> 无限循环，但没有 Take 就不会死循环——延迟序列可以安全表示无限数据流。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeValidator" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputValidator" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          迭代器方法里<strong>哪怕只有一句 <code>if (max &lt; 0) throw ...</code>，也要等到第一次 <code>MoveNext()</code> 才执行</strong>！
          调用 <code>LazyValidationBad(-1)</code> 时不会抛异常，只有 foreach 时才炸，调用方以为“构造成功”了却在中途收到异常。
          正确做法是<strong>拆成两层</strong>：外层普通方法立刻校验参数并 <code>return</code> 迭代器方法，内层才是 <code>yield</code> 核心逻辑。所有 LINQ 标准操作符（如 <code>Enumerable.Range</code>、<code>Chunk</code>）都是这样做的。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code>yield return</code> 几乎就是 JS 的 <code>function*</code> + <code>yield</code> 的同款：
          <code>function* fib() { let a = 0, b = 1; while (true) { yield a; [a, b] = [b, a + b]; } }</code>
          完全对应文中的 <code>Fibonacci()</code>。区别是 C# 迭代器返回 <code>IEnumerable&lt;T&gt;</code>，可以直接被 LINQ 操作符消费；
          JS 生成器得到的是迭代器对象，通常配合 <code>for...of</code> 或手写 <code>.next()</code> 使用。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里没有 <code>yield</code> 关键字，但可以用“<strong>goroutine 生产 + channel 消费</strong>”达到同样效果：生产者 goroutine 往 channel 里塞一个值就阻塞，
          消费者读走再继续；也可以用 Go 1.23 的 <code>iter.Seq[T]</code>（<code>func(yield func(T) bool)</code>）写惰性序列。
          要注意 C# 的迭代器是<strong>单线程按需拉取</strong>（同步、无 goroutine），实现简单得多；
          Go 的 channel 版本多了并发调度与关闭语义（<code>close(ch)</code> ≈ <code>CompleteAdding</code> / 迭代器结束）。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          表达式树 Expression：把 lambda 变成可检查的数据
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          普通 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;T, TResult&gt;</code> 是<strong>编译后的委托</strong>——对调用方来说是个黑盒，只能执行它，不能问它“你刚才干了什么”。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Expression&lt;Func&lt;T, bool&gt;&gt;</code> 则是<strong>表达式树</strong>——
          编译器把 lambda 语法解析成一棵由 <code>BinaryExpression</code>、<code>MemberExpression</code>、<code>ConstantExpression</code> 等节点构成的树，
          运行时可以<strong>遍历、改写、生成 SQL、再把它编译成委托</strong>。EF Core / Dapper 等 ORM 能把 C# lambda 翻译成 SQL，靠的就是表达式树。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Func&lt;T, bool&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Expression&lt;Func&lt;T, bool&gt;&gt;</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">本质</td>
                <td class="px-4 py-2 border border-slate-200">可执行的委托（IL 代码指针）</td>
                <td class="px-4 py-2 border border-slate-200">一棵对象树（数据结构的 AST）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">能否检查内部逻辑</td>
                <td class="px-4 py-2 border border-slate-200">不能（黑盒）</td>
                <td class="px-4 py-2 border border-slate-200">可以（遍历节点拿到字段名、比较符、常量）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">能否直接调用</td>
                <td class="px-4 py-2 border border-slate-200">可以（<code>f(x)</code>）</td>
                <td class="px-4 py-2 border border-slate-200">不能，要 <code>expr.Compile()</code> 后才可调用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">写法限制</td>
                <td class="px-4 py-2 border border-slate-200">任意 lambda（语句块、async 等）</td>
                <td class="px-4 py-2 border border-slate-200">只能写表达式（不能有语句块、赋值、循环）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">典型用途</td>
                <td class="px-4 py-2 border border-slate-200">内存中的 LINQ to Objects</td>
                <td class="px-4 py-2 border border-slate-200">EF Core 翻译 SQL、动态查询、规则引擎、Mock 框架</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeExpression" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputExpression" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例里先把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">x =&gt; x &gt; 5 &amp;&amp; x % 2 == 0</code>
          解析成树：根节点是 <code>AndAlso</code>（逻辑与），左子节点 <code>(x &gt; 5)</code>，右子节点 <code>((x % 2) == 0)</code>。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">expr.Compile()</code> 把树重新编译成可执行委托。
          之后又用 <code>Expression.Parameter</code> / <code>Expression.GreaterThan</code> / <code>Expression.Lambda</code>
          在<strong>运行时</strong>手工拼了一棵树——这在“用户在前端选了筛选条件，后端动态拼查询”的场景特别有用。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code>expr.Body.GetType().Name</code> 输出的 <code>LogicalBinaryExpression</code> 是 .NET 内部对 <code>BinaryExpression</code> 的子类优化，
          属于实现细节；写通用代码时请用 <code>expr.Body is BinaryExpression b</code> 或 <code>expr.NodeType</code> / <code>expr.Body.NodeType</code> 判断，
          不要依赖具体内部类型名。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>Func</code> ≈ 直接写好的 JS 函数；<code>Expression</code> ≈ <strong>AST（抽象语法树）</strong>，就像 Babel / ESLint 拿到的
          <code>node.type === 'BinaryExpression'</code> 那种树。TypeScript 编译器、Vue 模板编译器把模板解析成 AST 后做静态分析/代码生成，
          和 EF Core 遍历表达式树生成 SQL 是同一套思路。动态拼查询则像用 Babel 的 <code>@babel/types</code> 手工构造 AST 节点（<code>t.binaryExpression(...)</code>）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有内置的表达式树，最接近的是 <code>reflect</code> + <code>reflect.StructTag</code>：ORM（如 GORM、ent、sqlx）通过反射读取结构体字段名/标签，
          再配合链式 API 拼出 SQL。区别是 Go 的反射拿到的是“类型元数据 + 运行时值”，你写的 <code>db.Where("age &gt; ?", 18)</code> 里条件本身是字符串而非可分析的代码；
          C# 的表达式树连 <code>u.Age &gt;= 18</code> 这段<strong>代码结构</strong>都能拿到，类型安全（字段改名编译期就报错）也更好。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code>Func</code> 像一盘<strong>已经做好的菜</strong>，端上来只能吃，看不出配方；<code>Expression</code> 像一张<strong>菜谱</strong>，
          上面写着“食材：鸡蛋 2 个 → 步骤：打散 → 下锅 → 加盐”，厨师（数据库提供程序）可以读着菜谱换成自己的做法（SQL），
          也可以照着做出一份菜（Compile 成委托）。
          </p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          IQueryable 与 EF Core：表达式树如何变成 SQL
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IQueryable&lt;T&gt;</code> 继承自
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，但关键在于它的
          <code>Where</code> / <code>Select</code> 等扩展方法（<code>Queryable</code> 类）接收的是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Expression&lt;Func&lt;T, bool&gt;&gt;</code> 而不是 <code>Func</code>。
          每次调用都在拼装一棵更大的表达式树并返回新的 <code>IQueryable</code>——<strong>和延迟执行一样，这时连数据库都没连</strong>。
          当查询被枚举（<code>ToList</code> / <code>foreach</code> / <code>First</code> / <code>Count</code>）时，查询提供程序（如 EF Core）遍历表达式树，
          把它翻译成 SQL 发给数据库，再把结果行物化成对象。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">IEnumerable&lt;T&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">IQueryable&lt;T&gt;</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">Where 参数</td>
                <td class="px-4 py-2 border border-slate-200"><code>Func&lt;T, bool&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Expression&lt;Func&lt;T, bool&gt;&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">执行位置</td>
                <td class="px-4 py-2 border border-slate-200">内存中（LINQ to Objects）</td>
                <td class="px-4 py-2 border border-slate-200">交给提供程序：数据库 / 远程服务</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">组合后的产物</td>
                <td class="px-4 py-2 border border-slate-200">委托链（迭代器套迭代器）</td>
                <td class="px-4 py-2 border border-slate-200">表达式树（可继续翻译）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">常见提供程序</td>
                <td class="px-4 py-2 border border-slate-200">List / Array / LINQ to XML</td>
                <td class="px-4 py-2 border border-slate-200">EF Core、LINQ to SQL、MongoDB 驱动等</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">写错逻辑的后果</td>
                <td class="px-4 py-2 border border-slate-200">算得慢、结果错</td>
                <td class="px-4 py-2 border border-slate-200">可能直接抛“无法翻译”异常，或退化成拉全表</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面不依赖 EF Core，先手写一个<strong>迷你翻译器</strong>：递归遍历表达式树，把
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">u =&gt; u.Age &gt;= 18 &amp;&amp; u.City == "Beijing"</code>
          翻译成 SQL 的 WHERE 片段。看懂它，你就理解了 EF Core 翻译器最核心的工作方式。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeTranslator" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputTranslator" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          递归规则非常直观：二元节点翻译成 <code>(左 运算符 右)</code>，成员访问 <code>u.Age</code> 翻译成列名 <code>Age</code>（只接受表达式自己的参数），
          字符串常量加单引号。真实的 EF Core 翻译器还要处理表名、参数化、空值语义、类型映射、JOIN、子查询等，但基本骨架就是这个
          <code>ExpressionVisitor</code> / 递归模式匹配。下面是实际项目中 EF Core 的典型写法：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeEfCore" title="Program.cs（EF Core 片段，需引用 Microsoft.EntityFrameworkCore）" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="outputEfCore" title="📟 Terminal（EF Core 日志中生成的 SQL 大致形状）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          在 <code>IQueryable</code> 上调用 <code>AsEnumerable()</code>、传入 <code>Func</code> 而不是 <code>Expression</code>，
          或者调用 EF Core 无法翻译的自定义方法/语句 lambda，结果往往是：<strong>先把整张表读进内存</strong>再在客户端过滤（也可能直接抛
          <code>InvalidOperationException: ... could not be translated</code>）。典型事故：<code>db.Users.AsEnumerable().Where(u =&gt; u.Age &gt; 18)</code>
          把百万行数据搬到内存里才过滤。检查日志或 <code>query.ToQueryString()</code> 确认生成的 SQL 符合预期。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          在数据库能完成的过滤/排序/分页/投影尽量留给 <code>IQueryable</code>：先 <code>Where</code>、<code>OrderBy</code>、<code>Skip/Take</code>、
          <code>Select</code> 成需要的字段，最后才 <code>ToListAsync()</code>；需要内存计算的逻辑放到物化之后（<code>var list = await q.ToListAsync(); var result = list.Where(ComplexFunc);</code>）；
          用 <code>Select</code> 投影 DTO 减少传输列数，避免 <code>SELECT *</code>；警惕 N+1（循环里访问导航属性懒加载）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这很像 TypeScript 的 <strong>Prisma / Drizzle / TypeORM QueryBuilder</strong>：你写 <code>prisma.user.findMany({ where: { age: { gte: 18 } } })</code>，
          框架把它翻译成 SQL；而 C# 的 <code>db.Users.Where(u =&gt; u.Age &gt;= 18)</code> 是直接用强类型 C# 表达式描述条件，再由提供程序转成 SQL。
          就像在 JS 里把过滤写成函数传给 <code>Array.filter</code> 之前，先检查这个函数是不是“简单纯表达式”，如果是，就改写成数据库 WHERE 发出去——复杂函数就只能拉回来在 JS 里跑。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          在 Go 里用 GORM 写 <code>db.Where("age &gt;= ?", 18).Order("age").Limit(20).Find(&amp;users)</code>，
          或手写 <code>database/sql</code> 拼 SQL + 参数占位符，条件在调用链里逐步累积，最后执行时才发查询。C# 的 <code>IQueryable</code> 也同样是“到枚举才发 SQL”，
          区别是 C# 条件是表达式树（可验证、可组合、有类型检查），Go 的 GORM 条件多为字符串/结构体，拼错列名要到运行时才发现（除非用 sqlc 这类生成代码工具）。两者共同原则：<strong>过滤分页尽量下推给数据库，别把全表拉进应用内存</strong>。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          编译表达式：动态过滤条件与 Compile 缓存
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          表达式树不能直接调用，必须 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Compile()</code> 成委托；
          而 <code>Compile()</code> 本身有成本（IL 生成 + JIT），<strong>每次请求都编译一次</strong>可能比直接写 lambda 还慢。
          所以最佳实践是：<strong>能静态写死就写死</strong>；确实需要运行时动态拼装（例如前端传 <code>field=Age&amp;op=&gt;=&amp;value=25</code>）时，
          按“字段 + 运算符”缓存编译结果。下面示例先用 Expression 动态构造
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">u =&gt; u.Age &gt;= 25</code>，再演示编译缓存。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCompile" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCompile" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BuildFilter("Age", "&gt;=", "25")</code>
          把字符串参数转成强类型表达式树 <code>u =&gt; (u.Age &gt;= 25)</code>，再 <code>Compile()</code> 执行过滤。
          这比拼接字符串反射调用安全得多（字段名用 <code>Expression.Property</code> 可以在编译期/构造期校验），也比动态拼接 SQL 更不容易 SQL 注入。
          缓存后第二次相同条件直接复用委托，输出里能看到 <code>[命中缓存]</code>。
          如果同一个表达式树会用于 EF Core，则可以<strong>不 Compile</strong>，直接把表达式交给 <code>IQueryable.Where(expr)</code> 让它翻译成 SQL。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code>Compile()</code> 适合“同一形状、反复调用”的场景（如排序键、过滤器、映射）。如果只是执行一两次，直接写 lambda 委托更快；
          如果表达式里包含大量常量（例如每次 value 都不同），缓存 key 只按“字段+运算符”而不含 value 会更有效——可以用 <code>Expression.Parameter</code>
          把 value 也变成参数，一次编译、传参复用。也可以考虑 <code>Compile(preferInterpretation: true)</code> 在某些场景降低编译启动成本（.NET 提供了解释执行模式），
          但通常先用普通 Compile + 缓存即可。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里如果前端要动态筛选，通常用 <code>map[string]any</code> 拼出 <code>WHERE</code> 子句 + 白名单校验字段名（防注入），没有“编译表达式”的等价物；
          最接近的替代是<strong>代码生成（sqlc / ent codegen）</strong>：把查询结构编译成类型安全的 Go 函数，提前生成而非运行期反射。
          C# 的 <code>Expression</code>+<code>Compile</code> 则是在运行期把表达式树即时编译成委托，属于更灵活的“运行期代码生成”，但没有 Go 代码生成那样的编译期可见性。
          </p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与速查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把本页最容易踩的坑集中列出来，建议逐条对照自己的代码检查：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeMistakes" title="反例片段（对照检查）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">定义了查询，但结果比预期“多/少”了元素</td>
                <td class="px-4 py-2 border border-slate-200">延迟执行 + 源集合或捕获变量在枚举前被修改</td>
                <td class="px-4 py-2 border border-slate-200">需要快照就立刻 <code>ToList()</code>；参数先固定到局部变量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">同一个查询跑了 2~3 遍，日志重复输出</td>
                <td class="px-4 py-2 border border-slate-200">在多个消费方（Count/Any/foreach）里重复枚举</td>
                <td class="px-4 py-2 border border-slate-200">物化一次复用，或用 <code>Any()</code> 替代 <code>Count() &gt; 0</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">循环里创建的查询全返回最后一个结果</td>
                <td class="px-4 py-2 border border-slate-200">捕获了 <code>for</code> 的共享循环变量</td>
                <td class="px-4 py-2 border border-slate-200">循环内复制局部变量，或直接 <code>ToList()</code> 收藏结果</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">参数非法时没有立刻报错，跑到一半才异常</td>
                <td class="px-4 py-2 border border-slate-200"><code>yield</code> 迭代器方法体延迟到枚举才执行</td>
                <td class="px-4 py-2 border border-slate-200">拆成“外层校验方法 + 内层 yield 方法”</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">EF Core 查询把整张表拉进内存</td>
                <td class="px-4 py-2 border border-slate-200">过早 <code>AsEnumerable()</code> / 传 <code>Func</code> / 不可翻译方法</td>
                <td class="px-4 py-2 border border-slate-200">保持 <code>IQueryable</code> 到最后一刻，复杂逻辑放到物化后，查看生成的 SQL</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">表达式树编译报 CS0834</td>
                <td class="px-4 py-2 border border-slate-200">给 <code>Expression</code> 传了语句块 lambda</td>
                <td class="px-4 py-2 border border-slate-200">改成表达式 lambda（三元/方法调用），或改用 <code>Func</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <code>OrderBy</code>、<code>GroupBy</code>、<code>Join</code>、<code>Distinct</code>、<code>Skip/Take</code>、<code>Reverse</code> 这些看起来“像会立刻出结果”的操作，
          <strong>其实全都是延迟的</strong>——它们返回的还是 <code>IEnumerable&lt;T&gt;</code>。唯一可靠的判断标准是：<strong>看返回类型</strong>，
          返回序列就是延迟，返回集合/标量/单元素就是立即。
          </p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>延迟执行</strong>：LINQ 查询方法只是组装 <code>IEnumerable&lt;T&gt;</code> 流水线，直到 <code>foreach</code>、<code>ToList()</code>、<code>Count()</code>、<code>First()</code> 等消费时才真正运行；每次枚举都会重跑并读取最新数据源。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>立即操作符</strong>：物化类（ToList/ToArray/ToDictionary）、聚合类（Count/Sum/Max）、判定与取元素类（Any/First/All）会立刻触发枚举；Any/First/All 可短路，返回类型不是序列就是立即。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>两大坑</strong>：重复枚举（性能与一致性问题）应通过物化或短路操作符解决；闭包捕获变量（尤其 <code>for</code> 循环变量与后续修改的配置变量）应通过局部固定值或 <code>ToList()</code> 规避。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>yield return</strong>：编译器把含 yield 的方法改写成状态机迭代器，这是 LINQ 延迟执行的底层原理；注意参数校验要放在外层普通方法里，否则参数错误要等到枚举时才暴露。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>表达式树</strong>：<code>Expression&lt;Func&lt;T, bool&gt;&gt;</code> 把 lambda 存成可遍历/改写的数据树（AST），与可执行委托 <code>Func</code> 形成对照；<code>Compile()</code> 把树编译回委托，重复使用时务必缓存。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>IQueryable 与 EF Core</strong>：<code>IQueryable</code> 的 Where 接收表达式树，枚举时由提供程序翻译为 SQL；避免 <code>AsEnumerable()</code> / <code>Func</code> / 不可翻译方法导致全表加载，过滤分页投影尽量下推数据库。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          一句话记住：C# 的 <code>IEnumerable</code> 查询像 JS 的 <code>function*</code> 生成器（惰性、可重复消费），<code>Expression</code> 像 Babel AST（代码即数据），<code>IQueryable</code> 像 Prisma QueryBuilder（表达式交给数据库执行）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的惰性迭代（<code>iter.Seq</code> / goroutine+channel）、GORM 的链式查询、sqlc 的代码生成，
          分别对应 C# 的 <code>yield</code>、<code>IQueryable</code>、<code>Expression.Compile</code>——三者都在解决同一个问题：<strong>什么时候计算、在哪里计算、如何把查询下推给数据库</strong>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          写 LINQ 时先问自己三件事：<strong>①</strong> 这个查询会被消费几次？多于一次就 <code>ToList()</code>；<strong>②</strong> 我有没有在 lambda 里引用会被修改的外部变量？有就提前复制；<strong>③</strong> 数据源是内存集合还是 <code>IQueryable</code>？是数据库就一直保持 <code>IQueryable</code> 到 <code>ToListAsync()</code> 那一刻，并检查生成的 SQL。
          </p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-4-6-linq-advanced'" text="← 上一节：LINQ 分组、连接与聚合" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-8-concurrent-collections'" text="下一节：并发集合与只读集合 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "延迟执行原理" },
  { id: "sec-2", name: "立即执行操作符" },
  { id: "sec-3", name: "重复枚举与变量捕获" },
  { id: "sec-4", name: "yield 与迭代器" },
  { id: "sec-5", name: "表达式树 Expression" },
  { id: "sec-6", name: "IQueryable 与 SQL 翻译" },
  { id: "sec-7", name: "编译表达式与缓存" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

const codeDeferred = `using System;
using System.Collections.Generic;
using System.Linq;

var numbers = new List<int> { 1, 2, 3, 4, 5, 6 };

// 定义查询：只是把「怎么算」记下来，并没有遍历 numbers
var query = numbers.Where(n =>
{
    Console.WriteLine($"  检查 {n}");
    return n % 2 == 0;
});

Console.WriteLine("查询已定义，还没有任何元素被检查");
Console.WriteLine("--- 第一次枚举 ---");
foreach (var n in query)
{
    Console.WriteLine($"命中: {n}");
}

numbers.Add(8);
Console.WriteLine("--- 添加 8 后第二次枚举 ---");
foreach (var n in query)
{
    Console.WriteLine($"命中: {n}");
}`

const outputDeferred = `查询已定义，还没有任何元素被检查
--- 第一次枚举 ---
  检查 1
  检查 2
命中: 2
  检查 3
  检查 4
命中: 4
  检查 5
  检查 6
命中: 6
--- 添加 8 后第二次枚举 ---
  检查 1
  检查 2
命中: 2
  检查 3
  检查 4
命中: 4
  检查 5
  检查 6
命中: 6
  检查 8
命中: 8`

const codeImmediate = `using System;
using System.Collections.Generic;
using System.Linq;

var logs = Enumerable.Range(1, 10).ToList();
int checks = 0;

// 每次枚举都会重新跑一遍 Where 里的 lambda，checks 是观察窗口
var query = logs.Where(x =>
{
    checks++;
    return x % 2 == 0;
});

// Count() 是立即执行：把 1..10 完整跑一遍
Console.WriteLine($"Count = {query.Count()}, checks = {checks}");

// First() 是立即执行且「短路」：拿到第一个偶数就停
Console.WriteLine($"First = {query.First()}, checks = {checks}");

// Any(predicate) 同样是立即执行，这里会一直枚举到 10 才满足 x > 8
Console.WriteLine($"Any(x > 8) = {query.Any(x => x > 8)}, checks = {checks}");

// Max() 是聚合（立即执行）：又完整跑一遍
Console.WriteLine($"Max = {query.Max()}, checks = {checks}");

// 物化快照：ToList 立即执行一次并缓存结果
int before = checks;
var snapshot = query.ToList();
Console.WriteLine($"ToList 后 checks 增加 {checks - before}，得到 [{string.Join(",", snapshot)}]");

// 后续对快照的访问不再触发查询
Console.WriteLine($"快照 Count = {snapshot.Count}（checks 仍为 {checks}）");
Console.WriteLine($"快照 First = {snapshot.First()}（checks 仍为 {checks}）");

// 只想要第一个偶数时，让 First 直接消费延迟管道，只检查 2 个元素
int checks2 = 0;
int firstEven = logs.Where(x => { checks2++; return x % 2 == 0; }).First();
Console.WriteLine($"First 短路：firstEven={firstEven}, checks2={checks2}");

// 空集合上的 All 返回 true（真空真），别被直觉骗了
var empty = Enumerable.Empty<int>();
Console.WriteLine($"空集合 All(x > 0) = {empty.All(x => x > 0)}");`

const outputImmediate = `Count = 5, checks = 10
First = 2, checks = 12
Any(x > 8) = True, checks = 22
Max = 10, checks = 32
ToList 后 checks 增加 10，得到 [2,4,6,8,10]
快照 Count = 5（checks 仍为 42）
快照 First = 2（checks 仍为 42）
First 短路：firstEven=2, checks2=2
空集合 All(x > 0) = True`

const codeCapture = `using System;
using System.Collections.Generic;
using System.Linq;

// 坑 1：延迟查询捕获的是变量本身，不是定义时的值
int threshold = 3;
var high = new[] { 1, 2, 5, 8 }.Where(x => x > threshold);

threshold = 6;                                  // 枚举前改了阈值
Console.WriteLine(string.Join(",", high));      // 8（不是 5,8！）

threshold = 0;
Console.WriteLine(string.Join(",", high));      // 1,2,5,8

// 修复：定义查询时把值固定下来（物化）
int limit = 4;
var highFixed = new[] { 1, 2, 5, 8 }.Where(x => x > limit).ToList();
limit = 0;                                      // 改 limit 不影响已物化的结果
Console.WriteLine(string.Join(",", highFixed)); // 5,8

// 坑 2：for 循环变量在所有迭代中共享同一个变量
var values = new[] { 0, 10, 20 };
var queries = new List<IEnumerable<int>>();
for (int i = 0; i < values.Length; i++)
{
    queries.Add(values.Where(v => v > i * 5));   // 捕获同一个 i
}
foreach (var q in queries)
{
    Console.Write(string.Join(",", q) + " | ");
}
Console.WriteLine();   // 20 | 20 | 20 |

// 修复：每次迭代复制一份局部变量
var fixedQueries = new List<IEnumerable<int>>();
for (int i = 0; i < values.Length; i++)
{
    int captured = i;
    fixedQueries.Add(values.Where(v => v > captured * 5));
}
foreach (var q in fixedQueries)
{
    Console.Write(string.Join(",", q) + " | ");
}
Console.WriteLine();   // 10,20 | 10,20 | 20 |

// 对比：foreach 的迭代变量在 C# 5+ 是「每次迭代一个副本」
var foreachQueries = new List<IEnumerable<int>>();
foreach (var factor in new[] { 0, 1, 2 })
{
    foreachQueries.Add(values.Where(v => v > factor * 5));
}
foreach (var q in foreachQueries)
{
    Console.Write(string.Join(",", q) + " | ");
}
Console.WriteLine();   // 10,20 | 10,20 | 20 |（结果正确）`

const outputCapture = `8
1,2,5,8
5,8
20 | 20 | 20 |
10,20 | 10,20 | 20 |
10,20 | 10,20 | 20 |`

const codeYield = `using System;
using System.Collections.Generic;
using System.Linq;

Console.WriteLine("--- 1) 普通有限序列 ---");
foreach (var n in EvenNumbers(8))
{
    Console.WriteLine($"外部收到 {n}");
}

Console.WriteLine("--- 2) Take 提前停止 ---");
var firstThree = EvenNumbers(10).Take(3).ToList();
Console.WriteLine($"拿到 [{string.Join(",", firstThree)}]");

Console.WriteLine("--- 3) 无限序列 + Take ---");
foreach (var f in Fibonacci().Take(6))
{
    Console.Write(f + " ");
}
Console.WriteLine();

static IEnumerable<int> EvenNumbers(int max)
{
    Console.WriteLine("  [迭代器启动]");
    for (int i = 0; i <= max; i += 2)
    {
        Console.WriteLine($"  [产出 {i}]");
        yield return i;
    }
    Console.WriteLine("  [迭代器结束]");
}

static IEnumerable<int> Fibonacci()
{
    int a = 0, b = 1;
    while (true)
    {
        yield return a;
        (a, b) = (b, a + b);
    }
}`

const outputYield = `--- 1) 普通有限序列 ---
  [迭代器启动]
  [产出 0]
外部收到 0
  [产出 2]
外部收到 2
  [产出 4]
外部收到 4
  [产出 6]
外部收到 6
  [产出 8]
外部收到 8
  [迭代器结束]
--- 2) Take 提前停止 ---
  [迭代器启动]
  [产出 0]
  [产出 2]
  [产出 4]
拿到 [0,2,4]
--- 3) 无限序列 + Take ---
0 1 1 2 3 5 `

const codeValidator = `using System;
using System.Collections.Generic;

// ❌ 反模式：校验写在带 yield 的方法里，整个方法体都会延迟
IEnumerable<int> bad = LazyValidationBad(-1);
Console.WriteLine("已经拿到序列（没有抛异常）");
try
{
    foreach (var _ in bad) { }
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("枚举时才抛异常");
}

// ✅ 正确做法：外层普通方法立刻校验，内层迭代器只负责产出
try
{
    var good = PositiveOrThrowFixed(-1);   // 调用时就抛
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("调用时立刻抛异常 ✅");
}

static IEnumerable<int> LazyValidationBad(int max)
{
    if (max < 0) throw new ArgumentOutOfRangeException(nameof(max));
    yield return max;
    for (int i = 0; i < max; i++) yield return i;
}

static IEnumerable<int> PositiveOrThrowFixed(int max)
{
    if (max < 0) throw new ArgumentOutOfRangeException(nameof(max));
    return PositiveCore(max);              // 注意：普通 return，不是 yield
}

static IEnumerable<int> PositiveCore(int max)
{
    for (int i = 1; i <= max; i++)
    {
        if (i % 2 == 0) yield return i;
    }
}`

const outputValidator = `已经拿到序列（没有抛异常）
枚举时才抛异常
调用时立刻抛异常 ✅`

const codeExpression = `using System;
using System.Linq.Expressions;

// 1) 表达式树：lambda 被存成树，而不是直接编译成委托
Expression<Func<int, bool>> expr = x => x > 5 && x % 2 == 0;

Console.WriteLine(expr);                    // x => ((x > 5) AndAlso ((x % 2) == 0))
Console.WriteLine(expr.Body.GetType().Name); // LogicalBinaryExpression（BinaryExpression 的内部子类）
Console.WriteLine(expr.Body.NodeType);      // AndAlso
var andAlso = (BinaryExpression)expr.Body;
Console.WriteLine(andAlso.Left);            // (x > 5)
Console.WriteLine(andAlso.Right);           // ((x % 2) == 0)

// 2) 编译成可执行委托
Func<int, bool> compiled = expr.Compile();
Console.WriteLine(compiled(6));             // True
Console.WriteLine(compiled(7));             // False

// 3) 运行时手工拼装一棵表达式树：x > 3
ParameterExpression p = Expression.Parameter(typeof(int), "x");
Expression body = Expression.GreaterThan(p, Expression.Constant(3));
Expression<Func<int, bool>> dynamic = Expression.Lambda<Func<int, bool>>(body, p);
Console.WriteLine(dynamic);                 // x => (x > 3)
Console.WriteLine(dynamic.Compile()(5));    // True`

const outputExpression = `x => ((x > 5) AndAlso ((x % 2) == 0))
LogicalBinaryExpression
AndAlso
(x > 5)
((x % 2) == 0)
True
False
x => (x > 3)
True`

const codeTranslator = `using System;
using System.Linq.Expressions;

// 模拟 EF Core：把 u => u.Age >= 18 && u.City == "Beijing" 翻译成 WHERE 片段
Expression<Func<User, bool>> filter = u => u.Age >= 18 && u.City == "Beijing";
string sql = $"SELECT * FROM Users WHERE {ToSql(filter.Body, filter.Parameters[0])}";
Console.WriteLine(sql);

static string ToSql(Expression expr, ParameterExpression param) => expr switch
{
    BinaryExpression b =>
        $"({ToSql(b.Left, param)} {Op(b.NodeType)} {ToSql(b.Right, param)})",
    MemberExpression m when m.Expression == param => m.Member.Name,           // u.Age -> Age
    ConstantExpression c => c.Value is string s ? $"'{s}'" : c.Value?.ToString() ?? "NULL",
    UnaryExpression u when u.NodeType == ExpressionType.Convert => ToSql(u.Operand, param),
    _ => throw new NotSupportedException($"不支持的节点: {expr.NodeType}")
};

static string Op(ExpressionType t) => t switch
{
    ExpressionType.GreaterThan => ">",
    ExpressionType.GreaterThanOrEqual => ">=",
    ExpressionType.LessThan => "<",
    ExpressionType.LessThanOrEqual => "<=",
    ExpressionType.Equal => "=",
    ExpressionType.NotEqual => "<>",
    ExpressionType.AndAlso => "AND",
    ExpressionType.OrElse => "OR",
    _ => throw new NotSupportedException(t.ToString())
};

record User(string Name, int Age, string City);`

const outputTranslator = `SELECT * FROM Users WHERE ((Age >= 18) AND (City = 'Beijing'))`

const codeEfCore = `using Microsoft.EntityFrameworkCore;

// 假设：db 是 EF Core 的 DbContext，Users 是 DbSet<User>
Expression<Func<User, bool>> filter = u => u.Age >= 18 && u.City == "Beijing";

// 1) 拼装 IQueryable：此时还没有任何 SQL 发出
var query = db.Users
    .Where(filter)
    .OrderBy(u => u.Age)
    .Skip(0)
    .Take(20);

// 调试时可以直接看将生成的 SQL（EF Core 5+）
// Console.WriteLine(query.ToQueryString());

// 2) 枚举/异步物化时才发送 SQL
var list = await query.ToListAsync();

// 3) 只投影需要的列，减少数据传输
var names = await db.Users
    .Where(filter)
    .Select(u => new { u.Name, u.Age })
    .ToListAsync();

// ❌ 反例：AsEnumerable 后过滤都在内存里做，整表被拉回来
var bad1 = db.Users.AsEnumerable().Where(u => u.Age >= 18).ToList();

// ❌ 反例：传 Func 而不是 Expression，Where 绑定到 Enumerable.Where
Func<User, bool> func = u => u.Age >= 18;
var bad2 = db.Users.Where(func).ToList();

// ❌ 反例：EF Core 无法翻译的自定义方法出现在 Where 条件里
var bad3 = db.Users.Where(u => IsAdult(u)).ToList();
static bool IsAdult(User u) => u.Age >= 18;

// ✅ 需要内存计算的逻辑放到 ToListAsync 之后
var good = (await db.Users.Where(u => u.Age >= 18).ToListAsync())
    .Where(u => IsAdult(u) && u.Name.Length > 1)
    .ToList();`

const outputEfCore = `-- query.ToListAsync() 生成的 SQL 形状大致如下：
SELECT u."Id", u."Name", u."Age", u."City"
FROM "Users" AS u
WHERE (u."Age" >= 18) AND (u."City" = 'Beijing')
ORDER BY u."Age"
LIMIT 20;

-- names 只查两列：
SELECT u."Name", u."Age"
FROM "Users" AS u
WHERE (u."Age" >= 18) AND (u."City" = 'Beijing');`

const codeCompile = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;

var users = new List<User>
{
    new("阿离", 22, "Beijing"),
    new("白起", 17, "Beijing"),
    new("澜", 25, "Shanghai"),
    new("镜", 30, "Beijing"),
};

// 根据「前端传来的条件」动态构造表达式树：Age >= 25
var dynamicFilter = BuildFilter("Age", ">=", "25");
Console.WriteLine($"表达式: {dynamicFilter}");
Console.WriteLine($"结果: {string.Join(",", users.Where(dynamicFilter.Compile()).Select(u => u.Name))}");

// 编译缓存：同一形状的表达式只 Compile 一次
var cache = new Dictionary<string, Func<User, bool>>();
Func<User, bool> GetFilter(string key, Expression<Func<User, bool>> expr)
{
    if (!cache.TryGetValue(key, out var fn))
    {
        fn = expr.Compile();
        cache[key] = fn;
        Console.WriteLine($"  [编译并缓存] {key}");
    }
    else
    {
        Console.WriteLine($"  [命中缓存] {key}");
    }
    return fn;
}

for (int i = 0; i < 2; i++)
{
    var f = GetFilter("age>=25", u => u.Age >= 25);
    Console.WriteLine($"  第 {i + 1} 次调用: {string.Join(",", users.Where(f).Select(u => u.Name))}");
}

static Expression<Func<User, bool>> BuildFilter(string field, string op, string value)
{
    var p = Expression.Parameter(typeof(User), "u");
    MemberExpression prop = Expression.Property(p, field);   // u.Age
    Expression right = prop.Type == typeof(int)
        ? Expression.Constant(int.Parse(value))
        : Expression.Constant(value);

    Expression body = op switch
    {
        ">=" => Expression.GreaterThanOrEqual(prop, right),
        ">" => Expression.GreaterThan(prop, right),
        "==" => Expression.Equal(prop, right),
        _ => throw new ArgumentException($"不支持的运算符: {op}")
    };
    return Expression.Lambda<Func<User, bool>>(body, p);
}

record User(string Name, int Age, string City);`

const outputCompile = `表达式: u => (u.Age >= 25)
结果: 澜,镜
  [编译并缓存] age>=25
  第 1 次调用: 澜,镜
  [命中缓存] age>=25
  第 2 次调用: 澜,镜`

const codeMistakes = `// ❌ 1. 把延迟查询当快照：之后改源集合，结果跟着变
var names = new List<string> { "Alice", "Bob" };
var longNames = names.Where(n => n.Length > 2);
names.Add("Charlie");
Console.WriteLine(longNames.Count());   // 2（包含后加的 Charlie）

// ❌ 2. 查询里修改外部状态：枚举几次就统计几次
int checks = 0;
var bad = scores.Where(s => { checks++; return s < 60; });
_ = bad.Count();   // checks += 3
_ = bad.Any();     // checks 又 += 3
Console.WriteLine(checks);   // 6，而不是 3

// ❌ 3. 对同一个昂贵查询反复 Count / foreach
if (reports.Where(r => r.IsUrgent).Count() > 0)             // 完整枚举一次
{
    foreach (var r in reports.Where(r => r.IsUrgent))       // 又重新枚举一次
    {
        // ...
    }
}
// ✅ 改为：物化一次，或用 Any() 短路
var urgent = reports.Where(r => r.IsUrgent).ToList();
if (urgent.Count > 0)
{
    foreach (var r in urgent) { /* ... */ }
}

// ❌ 4. 给 Expression 传语句块 lambda（编译错误 CS0834）
// Expression<Func<int, bool>> e = x => { return x > 0; };

// ❌ 5. 在 IQueryable 上过早 AsEnumerable / 传 Func
// var all = db.Users.AsEnumerable().Where(u => u.Age >= 18).ToList(); // 全表拉进内存

// ❌ 6. 在 yield 迭代器里做参数校验
// 调用时不报错，foreach 时才抛 ArgumentOutOfRangeException`
</script>
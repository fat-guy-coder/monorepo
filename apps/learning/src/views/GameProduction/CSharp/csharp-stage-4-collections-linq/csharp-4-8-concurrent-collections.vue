<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🔒 并发集合与只读集合</h1>
          <p class="text-sm text-slate-500 mt-1">为什么普通 Dictionary 多线程会崩？Concurrent 系列、BlockingCollection、Immutable 集合与 IReadOnly 只读视图</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段4 · 第8节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要并发集合？普通集合的多线程灾难
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;TKey, TValue&gt;</code> 这些普通集合<strong>不是线程安全的</strong>。
          它们内部有数组扩容（<code>Capacity</code> 翻倍 + <code>Array.Copy</code>）、哈希桶链表、版本号 <code>_version</code> 等状态，
          多个线程同时读写时，这些内部状态会发生数据竞争：轻则<strong>丢更新</strong>（两次自增只生效一次），重则<strong>直接抛异常</strong>
          （如 <code>InvalidOperationException: Operations that change non-concurrent collections must have exclusive access...</code>、
          <code>IndexOutOfRangeException</code>），甚至破坏内部结构导致查询永远返回错误结果
          （.NET 8 起 Dictionary 检测到并发修改会主动抛 <code>InvalidOperationException</code>，但此前版本可能静默损坏）。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意：<strong>只读并发是安全的</strong>——只要所有线程都只读取、没有任何线程写入，普通 <code>Dictionary</code> 可以放心共享；
          一旦出现<strong>写入</strong>（增删改）或“读-改-写”组合操作，就必须用锁或者线程安全集合。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Collections.Concurrent</code> 命名空间下的 Concurrent 系列集合，就是为此设计的：
          它们把关键操作做成<strong>原子操作</strong>，内部用细粒度锁 / 无锁算法（CAS、Interlocked）保护状态。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePlainConcurrency" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPlainConcurrency" title="📟 Terminal（并发场景每次运行结果可能不同）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例输出说明：
          <strong>①</strong> <code>counter++</code> 本质是“读 → 加 1 → 写回”三步，不是原子操作，在 <code>Parallel.For</code> 下大量更新被覆盖，所以结果远小于 100000；
          <strong>②</strong> 普通 <code>Dictionary</code> 的读改写同样会丢更新，某些运行中还会在内部分支/扩容处直接抛异常（代码里用 <code>try/catch (AggregateException)</code> 接住了，因为 <code>Parallel.For</code> 会把工作线程异常包成 <code>AggregateException</code>）；
          <strong>③</strong> <code>ConcurrentDictionary.AddOrUpdate</code> 和 <code>Interlocked.Increment</code> 全程原子，每次都是精确的 100000。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <code>List&lt;T&gt;.Add</code> 并发时可能抛 <code>ArgumentException</code> / <code>IndexOutOfRangeException</code>，也可能不抛异常但列表长度悄悄变少（示例中一次运行得到 90068 而不是 100000）。
          <strong>没有异常不代表没出 bug</strong>——这种静默丢数据在生产中更危险。另外，<code>Parallel.For</code> 中工作线程的异常会被聚合为 <code>AggregateException</code>，
          真正原因要看 <code>ex.InnerException</code>（或多个 <code>InnerExceptions</code>）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 是<strong>单线程事件循环</strong>，数组方法天然不会在两个线程间同时跑，所以你几乎不用考虑 <code>Array</code> 的线程安全问题（浏览器 Worker 之间数据是拷贝传递的）。
          到 Node.js 里一旦用 <code>worker_threads</code> 共享 <code>SharedArrayBuffer</code>，或者多个 async 回调交错读写同一个缓存对象时，
          就会遇到和 C# 一样的竞态。C# 的 <code>List&lt;T&gt;</code> 类似 JS 普通数组，而 <code>ConcurrentDictionary</code> 更像 Node 里用
          <code>cluster</code> + 共享存储或 <code>Atomics</code> 保护的状态——单次操作安全，但多条操作组合仍需你自己保证原子性。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code>map</code> 同样<strong>不是并发安全</strong>的，并发读写会触发运行时 <code>fatal error: concurrent map writes</code>（直接崩进程，不能 recover），
          而 <code>slice</code> 并发 append 也会丢数据或破坏底层数组。C# 里 <code>List&lt;T&gt;</code> / <code>Dictionary</code> 是 Go <code>slice</code> / <code>map</code> 的近亲。
          Go 的解法通常是 <code>sync.Mutex</code> / <code>sync.RWMutex</code> 包住 map、<code>sync.Map</code>、或 channel 串行化；
          C# 则提供了更丰富的 <code>Concurrent</code> 系列，把常见并发模式直接内置进集合里。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          普通集合像<strong>一本没有借阅规则的公共账本</strong>：两个会计同时翻到第 3 页，各记一笔“+1”，最后账本上只多了一行。
          <code>counter++</code> 就是“两人都看到余额 100，都写回 101”。并发集合则像<strong>银行柜台叫号 + 窗口一次只办一人</strong>：
          每个原子操作都保证“看到旧值、算新值、写回去”这一整套不会被别人插队（或者通过 CAS 冲突重试保证结果正确）。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          ConcurrentDictionary：线程安全字典与原子 update
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentDictionary&lt;TKey, TValue&gt;</code>
          是最常用的并发集合。它的读操作（<code>TryGetValue</code>、<code>ContainsKey</code>、索引器读）基本无锁（依赖 volatile 读与不可变条目）；
          写操作按桶分段加锁（锁条带），所以不同 key 的写入通常可以并行。
          但要注意：它保证的是<strong>单次方法调用</strong>的原子性，像你要做的“读取旧值 → 计算 → 写回”复合逻辑，
          必须使用它提供的原子方法（<code>AddOrUpdate</code>、<code>GetOrAdd</code>、<code>TryUpdate</code>），而不是自己用索引器拼两步。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>TryAdd(key, value)</code></td>
                <td class="px-4 py-2 border border-slate-200">不存在才添加</td>
                <td class="px-4 py-2 border border-slate-200">返回 bool；已存在返回 false，不覆盖</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>AddOrUpdate(key, addValue, updateFactory)</code></td>
                <td class="px-4 py-2 border border-slate-200">不存在则加，存在则更新</td>
                <td class="px-4 py-2 border border-slate-200">原子完成“取旧值 → 算新值 → 写回”；updateFactory 是 <code>(key, oldValue) =&gt; newValue</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>GetOrAdd(key, valueFactory)</code></td>
                <td class="px-4 py-2 border border-slate-200">不存在则计算并添加，返回最终值</td>
                <td class="px-4 py-2 border border-slate-200">valueFactory 在竞争下可能被执行多次，但只有一个值被存进去</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>TryUpdate(key, newValue, oldValue)</code></td>
                <td class="px-4 py-2 border border-slate-200">CAS：仅当当前值等于 oldValue 时才改为 newValue</td>
                <td class="px-4 py-2 border border-slate-200">适合乐观并发；返回值是否更新成功</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>TryRemove(key, out value)</code></td>
                <td class="px-4 py-2 border border-slate-200">存在才移除并返回旧值</td>
                <td class="px-4 py-2 border border-slate-200">返回 bool；不存在时 false 且 value = default</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>dict[key] = value</code></td>
                <td class="px-4 py-2 border border-slate-200">新增或覆盖（最后写入者赢）</td>
                <td class="px-4 py-2 border border-slate-200">单次赋值是原子的，但“读 + 改 + 赋值”不是！</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeConcurrentDict" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputConcurrentDict" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对照输出：<code>TryAdd("apple", 99)</code> 返回 <code>False</code> 且原值保持 1；
          <code>GetOrAdd("banana", k =&gt; k.Length)</code> 返回 6；
          5 次 <code>AddOrUpdate</code> 把 <code>apple</code> 从 1 累加到 6；
          <code>TryUpdate(..., 100, 6)</code> 因旧值匹配成功改为 100，下一次仍传旧值 6 则失败、值保持 100；
          <code>TryRemove</code> 原子地移除并拿到被移除的值 6。遍历时用 <code>OrderBy</code> 只是为了输出稳定——
          <code>ConcurrentDictionary</code> 的<strong>枚举顺序本身不保证</strong>，且枚举得到的是弱一致快照（遍历期间其他线程的修改可能看到、也可能看不到）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          两个高频坑：<br/>
          <strong>①</strong> <code>var v = dict.GetOrAdd(key, 0); dict[key] = v + 1;</code> 是<strong>两步非原子操作</strong>，
          高并发下大量更新会互相覆盖（第 9 节有复现）。累加请用 <code>AddOrUpdate</code>，或 <code>GetOrAdd</code> 放<strong>不可变值</strong>再整体替换。<br/>
          <strong>②</strong> <code>GetOrAdd</code> 的 valueFactory 和 <code>AddOrUpdate</code> 的 updateFactory 在竞争下<strong>可能被执行多次</strong>（重试或抢锁失败时），
          所以工厂里不要写“发请求 / 写数据库 / 递增外部计数器”等有副作用的操作；如果值构造很昂贵，可以先 <code>TryGetValue</code> 快路径再 <code>GetOrAdd</code>，
          或者用 <code>Lazy&lt;T&gt;</code> 作为值类型。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code>ConcurrentDictionary</code> 不允许 null 键（<code>ArgumentNullException</code>）；对引用类型 value 也不允许存 null（需用占位值或 <code>Nullable</code> 包装）。
          另外 <code>Count</code>、<code>Keys</code>、<code>Values</code>、<code>foreach</code> 在并发写入下都是<strong>某一瞬间的近似快照</strong>，
          不保证强一致；对一致性要求高的统计，请改用 <code>AddOrUpdate</code> 维护计数，或统计前先停止写入 / 做一次快照。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>GetOrAdd</code> 很像 JS 的 <code>map.get(k) ?? (map.set(k, compute(k)), map.get(k))</code>，区别是 C# 版本在并发下只保留一个最终值（但 compute 仍可能跑多次）；
          <code>TryUpdate</code> 是 CAS，像 JS 的 <code>Atomics.compareExchange(typedArray, index, expected, replacement)</code>——
          只有当前值还是我看到的那个旧值，才允许替换；<code>AddOrUpdate</code> 则像 Redux reducer：给你 <code>oldState</code> 和 <code>action</code>，返回 <code>newState</code>，
          保证状态更新是一次原子事务。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code>sync.Map</code> 只有 <code>Load</code> / <code>Store</code> / <code>LoadOrStore</code> / <code>Delete</code> / <code>Range</code>（Go 1.20+ 还有 <code>Swap</code>、<code>CompareAndSwap</code>、<code>CompareAndDelete</code>），
          没有内置的 <code>AddOrUpdate</code> 累加器，通常要自己写 CAS 循环。而 <code>ConcurrentDictionary</code> 的 <code>AddOrUpdate</code> 直接封装了“读-算-写-冲突重试”。
          Go 官方也更推荐“<code>map</code> + <code>sync.RWMutex</code>”用于通用读写场景，<code>sync.Map</code> 更适合“写一次读多次”或 key 集合固定的缓存；
          C# 里 <code>ConcurrentDictionary</code> 是通用首选（读多写少、写多都能扛）。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          ConcurrentQueue / ConcurrentStack / ConcurrentBag
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这三种集合都是<strong>非阻塞</strong>的线程安全容器：操作失败（队列空 / 栈空 / 包空）时立刻返回 <code>false</code>，不会等待。
          它们全部提供 <code>TryXxx</code> 形式的方法（<code>TryDequeue</code> / <code>TryPop</code> / <code>TryTake</code>），
          适合“多个线程并发生产、多个线程轮询消费”或者做任务池、对象池。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">集合</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">顺序</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentQueue&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">FIFO 先进先出</td>
                <td class="px-4 py-2 border border-slate-200"><code>Enqueue</code> / <code>TryDequeue</code> / <code>TryPeek</code></td>
                <td class="px-4 py-2 border border-slate-200">消息队列、任务排队、日志缓冲</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentStack&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">LIFO 后进先出</td>
                <td class="px-4 py-2 border border-slate-200"><code>Push</code> / <code>PushRange</code> / <code>TryPop</code> / <code>TryPeek</code></td>
                <td class="px-4 py-2 border border-slate-200">撤销栈、最近任务优先、对象池</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentBag&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">无序（同线程常呈 LIFO，不可依赖）</td>
                <td class="px-4 py-2 border border-slate-200"><code>Add</code> / <code>TryTake</code> / <code>TryPeek</code></td>
                <td class="px-4 py-2 border border-slate-200">对象池、不关心顺序的并行中间结果收集</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeQueuesStacks" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputQueuesStacks" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出解读：队列按 1→5 入队，<code>TryDequeue</code> 拿到队首 <code>任务-1</code>，<code>TryPeek</code> 预览下一个 <code>任务-2</code> 但不出队；
          栈依次压入 1、2、3，<code>TryPop</code> 弹出栈顶 3，剩余枚举顺序为 2,1；
          <code>ConcurrentBag</code> 被 10 个并行任务塞入 0..9，<code>TryTake</code> 取光后求和仍是 45——<strong>顺序不确定但元素不丢不重</strong>。
          注意：<code>ConcurrentQueue</code> / <code>ConcurrentStack</code> 的<strong>批量操作</strong>（<code>EnqueueRange</code>、<code>PushRange</code>、<code>TryDequeueIf</code> 等）只是“更高效的非阻塞批处理”，
          不保证整批对其他线程原子可见。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          不要写 <code>while (queue.Count &gt; 0) { queue.TryDequeue(out var x); ... }</code> 来消费！<code>Count</code> 检查和 <code>TryDequeue</code> 之间存在竞态窗口：
          多个消费者同时看到 <code>Count == 1</code>，只有一个能取到，另一个拿到 <code>false</code>（<code>x</code> 为 <code>default</code>），
          如果没检查返回值就拿去用，会拿到 <code>null</code> 或 0。正确写法是直接 <code>while (queue.TryDequeue(out var item))</code>，
          以 <code>TryDequeue</code> 的返回值作为循环条件；需要阻塞等待时用下一节的 <code>BlockingCollection</code> 或 <code>System.Threading.Channels</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>ConcurrentQueue</code> 像一个<strong>多生产者多消费者的 async 队列</strong>（类似 JS 里自己用数组 + 游标实现的队列，或者 <code>p-queue</code> 的底层队列）；
          <code>ConcurrentStack</code> 类似浏览器历史/撤销栈（LIFO）；<code>ConcurrentBag</code> 类似 <code>Promise.all</code> 汇总结果时的无序集合——
          只要最后把所有结果收齐，顺序无关。区别是 JS 单线程下队列操作本身不会互相打断，C# 版本则保证多线程同时 Enqueue/TryDequeue 时内部结构不损坏。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code>ConcurrentQueue</code> 很像 Go 的<strong>无界缓冲 channel</strong>，但 Go channel 是有容量上限且发送/接收会阻塞的；
          C# 的 <code>ConcurrentQueue</code> 动态扩容、操作永不阻塞（空时返回 false）。
          <code>ConcurrentBag</code> 则像 Go 的 <code>sync.Pool</code>（取放无序、按 P 本地缓存，适合复用对象），
          而 <code>ConcurrentStack</code> 在 Go 标准库里没有直接对应，需要自己用切片 + mutex 封装（或用 channel 模拟 LIFO，但会阻塞）。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          BlockingCollection：有界缓冲与生产者-消费者
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BlockingCollection&lt;T&gt;</code>
          是一个<strong>阻塞式</strong>包装器，默认内部封装 <code>ConcurrentQueue&lt;T&gt;</code>（也可以传 <code>ConcurrentStack</code> / <code>ConcurrentBag</code> / 自定义
          <code>IProducerConsumerCollection&lt;T&gt;</code>）。它补上了 Concurrent 集合没有的两件事：
          <strong>① 容量上限（boundedCapacity）</strong>——队列满时 <code>Add</code> 会阻塞，形成“背压”（backpressure），防止生产者把内存撑爆；
          <strong>② 阻塞等待</strong>——<code>Take</code> / <code>GetConsumingEnumerable()</code> 在空队列时会等待，直到有新元素或生产者调用 <code>CompleteAdding()</code>。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CompleteAdding()</code> 是生产者发出的“不会再有新元素了”信号，
          消费者据此正常结束（对应 Go 的 <code>close(ch)</code>）。
        </p>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🧠 生产者-消费者执行流程</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
            <li>创建 <code>BlockingCollection&lt;int&gt;(boundedCapacity: 3)</code>，内部是一个最多存 3 项的并发队列。</li>
            <li>生产者线程循环 <code>Add(10)</code>、<code>Add(20)</code>、<code>Add(30)</code>：队列未满，直接放入。</li>
            <li>生产者调用 <code>Add(40)</code>：队列已满 3/3，生产者线程<strong>被阻塞挂起</strong>，等待消费者腾位置（这就是背压）。</li>
            <li>消费者 <code>foreach (var item in buffer.GetConsumingEnumerable())</code>：取出 10，队列变 2/3，生产者被唤醒放入 40；消费完再阻塞等待下一个。</li>
            <li>生产者放完 60 后调用 <code>CompleteAdding()</code>：标记完成。消费者把剩余元素取光后，<code>GetConsumingEnumerable()</code> 自动结束。</li>
            <li>两个任务都完成，<code>Task.WaitAll</code> 返回；<code>using</code> 释放 BlockingCollection 内部资源。</li>
          </ol>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeBlocking" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBlocking" title="📟 Terminal（以下是一种可能的调度顺序）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          生产/消费的<strong>具体交错顺序不固定</strong>（取决于线程调度），但能确定的是：<code>生产 30</code> 之后一定会出现消费，之后生产者才能继续放 40——
          因为容量只有 3。最终 60 个值全部被消费，<code>GetConsumingEnumerable</code> 收到完成信号后正常退出。
          除了 <code>GetConsumingEnumerable</code>，也可以手动 <code>buffer.TryTake(out var item, timeout: 100)</code> 控制超时，
          或者用 <code>buffer.GetConsumingPartitioner()</code> / <code>Parallel.ForEach</code> 做并行消费。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          最常见的 bug 是<strong>忘记调用 <code>CompleteAdding()</code></strong>：消费者 <code>GetConsumingEnumerable()</code> 会一直阻塞等待新元素，程序永不退出（死锁/挂起）。
          其次是 <code>CompleteAdding()</code> 之后再 <code>Add</code> 会抛 <code>InvalidOperationException</code>。
          另外，BlockingCollection 只负责“搬运”，<strong>不负责异常传播</strong>——消费者或生产者任务里抛出的异常需要你自己 <code>await</code>/<code>Wait</code> 或捕获处理；
          使用 <code>using var</code> 确保 <code>Dispose</code> 时调用了 CompleteAdding，但更好的做法是显式在 <code>finally</code> 中完成。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          现代 .NET 中处理异步生产者-消费者，优先考虑 <code>System.Threading.Channels</code>（<code>Channel.CreateBounded&lt;T&gt;(capacity)</code>）：
          它原生支持 <code>async/await</code>（<code>WriteAsync</code> / <code>ReadAsync</code> / <code>ReadAllAsync</code>），不会像 BlockingCollection 那样阻塞线程池线程。
          BlockingCollection 仍然适合同步代码、或者需要兼容老代码 / 不引入新 API 的场景。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>BlockingCollection</code> 像 JS 里的<strong>有界异步队列 + 消费者循环</strong>：生产者 <code>await queue.push(x)</code> 在队列满时等待，
          消费者 <code>for await (const x of queue)</code> 在队列空时等待；<code>CompleteAdding()</code> 相当于 <code>queue.close()</code>，让 <code>for await</code> 正常结束。
          背压概念也对应 Node Stream 的 <code>highWaterMark</code>——生产者写太快会被 <code>write()</code> 返回 false 来减速，避免内存无限增长。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code>BlockingCollection&lt;T&gt;(boundedCapacity: 3)</code> 几乎就是 Go 的 <code>ch := make(chan int, 3)</code>：<code>Add</code> ≈ <code>ch &lt;- v</code>，
          <code>Take</code> / <code>GetConsumingEnumerable</code> ≈ <code>&lt;-ch</code> / <code>for v := range ch</code>，
          <code>CompleteAdding()</code> ≈ <code>close(ch)</code>。区别是 C# 的 BlockingCollection 默认 FIFO 队列、可中途指定超时和 CancellationToken，
          而 Go 的 channel 在语言层面支持 <code>select</code> 多路复用（C# 中需要 <code>Task.WhenAny</code> 或 Channel 组合实现）。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          锁 vs 并发集合：到底怎么选
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          并发集合不是“万能替换”。它只保证<strong>单次原子操作</strong>不破坏内部结构；业务上的复合操作（先检查库存再扣减、同时更新两个集合、转账式的一增一减）
          依然需要锁或不可变状态方案。选择原则可以用一句话概括：
          <strong>“单点更新用并发集合的内置原子方法，复合不变量用锁（或不可变快照 + CAS）”</strong>。
          另外注意：<code>lock</code> 语句内部不能 <code>await</code>（编译错误 CS1996），异步代码里的互斥要用 <code>SemaphoreSlim(1, 1)</code>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">多线程计数 / 排行榜 / 缓存单 key 更新</td>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentDictionary</code> + <code>AddOrUpdate</code></td>
                <td class="px-4 py-2 border border-slate-200">内置原子更新，无需自己加锁</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">生产者-消费者、任务队列</td>
                <td class="px-4 py-2 border border-slate-200"><code>Channel</code> / <code>BlockingCollection</code></td>
                <td class="px-4 py-2 border border-slate-200">天然有背压与阻塞语义</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">“检查余额 &gt; 0 再扣款”这类复合不变量</td>
                <td class="px-4 py-2 border border-slate-200"><code>lock</code> / <code>SemaphoreSlim</code> / 数据库事务</td>
                <td class="px-4 py-2 border border-slate-200">多步操作需要整体互斥，单次原子方法不管用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">普通 <code>Dictionary</code> / <code>List</code> 已有大量代码，读写都加锁</td>
                <td class="px-4 py-2 border border-slate-200">继续 <code>lock</code>（或 <code>ReaderWriterLockSlim</code>）</td>
                <td class="px-4 py-2 border border-slate-200">改造成本低，读多写少时 RWMutex 效果更好</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">多线程共享配置、需要无锁读取快照</td>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableDictionary</code> + <code>Interlocked.Exchange</code></td>
                <td class="px-4 py-2 border border-slate-200">读方永远看到完整一致的旧/新快照，完全无锁</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">单线程 / 低并发简单脚本</td>
                <td class="px-4 py-2 border border-slate-200">普通 <code>List</code> / <code>Dictionary</code></td>
                <td class="px-4 py-2 border border-slate-200">并发集合有额外开销，没必要过度设计</td>
              </tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁对象要私有且唯一</strong>：用 <code>private readonly object _gate = new();</code>，不要锁 <code>this</code>、<code>typeof(MyClass)</code>、字符串字面量或公开字段（外部代码也能锁同一个对象，容易死锁）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>临界区尽量短</strong>：不要在锁内做 IO、调用回调、等待任务；需要等待时改用 <code>SemaphoreSlim.WaitAsync</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>只读共享无需同步</strong>：集合在启动阶段构建完成后不再修改，就可以安全地被多个线程并发读取（若要传给外部，见第 7 节 <code>IReadOnly</code> / Immutable）。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeLockVsConcurrent" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputLockVsConcurrent" title="📟 Terminal（扣库存部分每次结果可能不同）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出里 <code>lock + Dictionary</code> 与 <code>ConcurrentDictionary</code> 都得到精确的 100000；
          而“无锁扣库存”先用 <code>GetValueOrDefault</code> 读、休眠 1ms、再赋值，50 次扣减后库存从 10 只降到了 5 左右（大量并发线程读到同一个旧值、互相覆盖）。
          改用 <code>AddOrUpdate</code>，把“检查 &gt; 0 并扣减”放进 <code>updateValueFactory</code>，借助内部 CAS 重试，最终库存正确归 0、不会超卖为负数。
          要注意：如果业务逻辑更复杂（例如扣库存的同时还要扣金币、写订单），应当用一把锁或数据库事务把整个不变量包起来。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          <strong>优先用最简单的正确方案</strong>：能用 <code>Interlocked</code> 解决的计数器就别上锁；能用 <code>ConcurrentDictionary</code> 原子方法解决的键值更新就别自己写锁循环；
          必须加锁时，把不变量的校验和修改放在<strong>同一把锁</strong>里，并写注释标明哪些字段由该锁保护；高并发读多写少时，考虑 <code>Immutable</code> 快照 + 无锁读取，
          读路径零争用。不要为了“看起来酷”把简单单线程代码全换成并发集合——额外复杂度与开销往往得不偿失。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这与 Go 的选型思路完全一致：<code>sync/atomic</code> ≈ <code>Interlocked</code>；<code>sync.Mutex</code> / <code>sync.RWMutex</code> ≈ <code>lock</code> / <code>ReaderWriterLockSlim</code>；
          用 channel 串行化状态修改 ≈ <code>BlockingCollection</code> / <code>Channel</code> + 单个消费者。Go 社区还有个经典建议：
          “不要通过共享内存来通信，而要通过通信来共享内存”——把可变状态交给一个 goroutine 独占，其他 goroutine 通过 channel 发消息修改；
          C# 中对应的是把状态放在 <code>Channel</code> 的单一消费者循环里处理，避免多线程直接竞争同一份数据。
          </p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Immutable 集合：真正的不可变
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面说的并发集合是“<strong>可变但加锁保护</strong>”；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Collections.Immutable</code>
          提供的是另一条路：<strong>不可变集合</strong>——任何修改方法（<code>Add</code>、<code>SetItem</code>、<code>Remove</code>）都不修改原集合，而是返回一个<strong>新集合</strong>。
          因为集合创建后永远不会变，所以<strong>天然线程安全</strong>：多个线程同时读取同一个不可变集合，不需要任何锁；
          要更新共享引用，只需用 <code>Interlocked.Exchange</code> / <code>Volatile.Write</code> 原子替换引用（或 <code>ImmutableInterlocked</code> 辅助方法）。
          底层使用 AVL 树 / rope 等持久化数据结构，修改一小部分时会<strong>结构共享</strong>（复用大部分旧节点），不是每次全量复制。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不可变类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应可变类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">更新方法（返回新实例）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableList&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>List&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Add</code> / <code>Remove</code> / <code>SetItem</code> / <code>Insert</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableArray&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>T[]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>SetItem</code> / <code>Add</code>（struct 包装，适合高性能快照）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableDictionary&lt;TKey, TValue&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Dictionary&lt;TKey, TValue&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>SetItem</code> / <code>Remove</code> / <code>Add</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableHashSet&lt;T&gt;</code> / <code>ImmutableSortedSet&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>HashSet&lt;T&gt;</code> / <code>SortedSet&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Add</code> / <code>Remove</code> / <code>Union</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableQueue&lt;T&gt;</code> / <code>ImmutableStack&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Queue&lt;T&gt;</code> / <code>Stack&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Enqueue</code> / <code>Dequeue</code> / <code>Push</code> / <code>Pop</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeImmutable" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputImmutable" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出显示：<code>original</code> 与 <code>added</code> 是两个不同实例（<code>ReferenceEquals</code> 为 False），原列表不受影响；
          对 <code>ImmutableDictionary</code> 连续 <code>SetItem</code>，每一步都得到新字典，旧字典保持原样；
          从 1000 个元素的列表中 <code>SetItem(500, -1)</code> 只复用了大部分节点，旧列表第 500 项仍是 500。
          <code>ImmutableArray</code> 是 struct 包装，适合做只读快照字段（但要注意默认值陷阱，见下方警告）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <code>ImmutableArray&lt;T&gt;</code> 是<strong>值类型</strong>：<code>default(ImmutableArray&lt;int&gt;)</code> 是未初始化的，访问 <code>Length</code> / 枚举会抛
          <code>NullReferenceException</code>，<code>IsDefault</code> 为 <code>true</code>。务必用 <code>ImmutableArray.Create(...)</code>、
          <code>ToImmutableArray()</code> 或 <code>ImmutableArray&lt;T&gt;.Empty</code> 初始化，并避免 <code>new ImmutableArray&lt;T&gt;()</code>（无此公共构造）。
          其他不可变集合（<code>ImmutableList</code> 等）是引用类型，<code>Empty</code> 可安全使用。<br/>
          另外，<strong>不可变集合不是同步容器</strong>：如果你持有共享引用 <code>_config = _config.SetItem(...)</code> 却没有原子替换 / 同步，
          两个写线程仍可能互相覆盖更新。多写者更新共享不可变引用时，要用 <code>ImmutableInterlocked.Update(ref location, update)</code> 或自己写 CAS 循环。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          不可变集合非常适合<strong>“读极多、写极少”</strong>的场景：配置快照、路由表、白名单、服务发现列表、事件重放快照。
          写入方构造新集合，再用 <code>Volatile.Write(ref field, newSet)</code> 替换引用；读取方 <code>var snapshot = Volatile.Read(ref field);</code> 后随便遍历，
          永远看到完整一致的一代数据，且零锁争用。注意不要在高频写路径上大量使用 ImmutableList（每次 Add 都产生新对象，写多场景应改用可变集合 + 锁或并发集合）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          不可变集合就像 <strong>Redux / Vuex 的不可变状态更新</strong>、或 Immer / Immutable.js：<code>state.SetItem(...)</code> 相当于
          <code>return { ...state, [key]: value }</code>——不修改旧快照，而是产出一个新对象；配合 <code>Object.freeze</code> 防止意外修改。
          结构共享类似 React 的虚拟 DOM diff / 持久化数据结构：新版本尽量复用旧节点，所以更新 1000 项里的 1 项并不会复制 1000 份。
          在 JS 里如果多个回调共享同一个可变对象，可能出现“改着改着前面的渲染也变了”；不可变集合从根源消除了这种别名（aliasing）问题。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 标准库没有持久化不可变集合。常见近似做法是<strong>“copy-on-write + <code>atomic.Pointer</code>”</strong>：写时复制一份 map，构建完成后用
          <code>atomic.Pointer[map[string]int].Store(&newMap)</code> 换引用，读方 <code>Load()</code> 后只读；或者用 <code>sync.RWMutex</code> 读锁保护。
          区别是 Go 的 map 本身仍可变且没有结构共享，全量复制成本更高；C# 的 <code>ImmutableDictionary</code> 在修改少量键时会复用大部分树节点，写放大更小。
          不可变思想在 Go 里也常见于值类型与函数式风格（不修改传入的切片，而是返回新切片）。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          不可变集合就像<strong>已发布版本的电子书 / Git 提交</strong>：第 7 版发布后，谁都不能偷偷改第 7 版的内容；
          想修订就发布第 8 版（新对象），旧版本仍可被所有读者安心引用。因为是“印好的书页”，几万人同时读也不需要加锁。
          而 <code>IReadOnlyList</code> 更像<strong>图书馆的“请勿在书上写字”告示牌</strong>——靠自觉和规则拦住你，但书本体还是那本可以被人改的活页本（见下一节）。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          IReadOnlyList / IReadOnlyDictionary：只读视图不是不可变
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IReadOnlyCollection&lt;T&gt;</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IReadOnlyDictionary&lt;TKey, TValue&gt;</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IReadOnlySet&lt;T&gt;</code>（.NET 5+）
          是只读接口：只暴露 <code>Count</code>、索访问、遍历等读操作，没有 <code>Add</code>/<code>Remove</code>/索引 setter。
          <code>List&lt;T&gt;</code>、<code>Dictionary&lt;TKey, TValue&gt;</code>、数组本身都实现了这些接口，所以方法参数写成
          <code>IReadOnlyList&lt;int&gt; scores</code> 就能在<strong>编译期</strong>阻止调用方误加元素。
          但一定要记住：<strong>接口只是“看”的约定，不是运行时隔离</strong>——如果调用方拿到的底层仍是同一个 <code>List&lt;T&gt;</code>，
          他可以强转回 <code>List&lt;T&gt;</code> 继续修改，而且返回的是<strong>实时视图</strong>，底层一改，这边立刻看见。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能否阻止写入</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否快照</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">并发读安全？</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>IReadOnlyList&lt;T&gt;</code> 接口</td>
                <td class="px-4 py-2 border border-slate-200">仅编译期（可强转回 <code>List&lt;T&gt;</code>）</td>
                <td class="px-4 py-2 border border-slate-200">否，实时视图</td>
                <td class="px-4 py-2 border border-slate-200">只要无人写就安全；有人写则不安全</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>AsReadOnly()</code> / <code>ReadOnlyDictionary</code></td>
                <td class="px-4 py-2 border border-slate-200">是（运行时抛 <code>NotSupportedException</code>）</td>
                <td class="px-4 py-2 border border-slate-200">否，仍是底层集合的包装视图</td>
                <td class="px-4 py-2 border border-slate-200">同上；底层被改，视图跟着变</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Immutable*</code> 集合</td>
                <td class="px-4 py-2 border border-slate-200">是（根本没有修改方法）</td>
                <td class="px-4 py-2 border border-slate-200">是，某一版本永不变化</td>
                <td class="px-4 py-2 border border-slate-200">安全</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">复制一份 <code>new List&lt;T&gt;(source)</code></td>
                <td class="px-4 py-2 border border-slate-200">否（拿到的是可写副本）</td>
                <td class="px-4 py-2 border border-slate-200">是，独立副本</td>
                <td class="px-4 py-2 border border-slate-200">只读共享安全，写入需自己同步</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeReadOnly" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputReadOnly" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出里 <code>scores[0] = 100</code> 之后，通过 <code>AsReadOnly()</code> 拿到的 <code>view</code> 第一项立刻变成 100——
          说明 <code>ReadOnlyCollection&lt;T&gt;</code> 是<strong>包装器 / 实时窗口</strong>，不是拷贝；<code>view</code> 不能强转回 <code>List&lt;int&gt;</code>（其运行时类型是
          <code>ReadOnlyCollection&lt;int&gt;</code>），但 <code>direct</code>（直接赋值 <code>IReadOnlyList&lt;int&gt; direct = scores;</code>）可以——
          这就是“接口只读”与“包装器只读”的区别；<code>ReadOnlyDictionary</code> 同理，原字典改了 <code>hp</code> 变 50，只读视图看到的就是 50。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          API 设计建议：公共方法的<strong>入参</strong>尽量用 <code>IEnumerable&lt;T&gt;</code> / <code>IReadOnlyList&lt;T&gt;</code> / <code>IReadOnlyDictionary&lt;TKey, TValue&gt;</code> 表达“我只需要读”；
          如果返回值想防止调用方修改内部状态，又不希望拷贝，返回 <code>AsReadOnly()</code> 包装器或 <code>IReadOnlyList&lt;T&gt;</code> 接口；
          如果返回值可能被多线程共享、或在后续会被内部修改，想保证调用方看到的是一致快照，就用 <code>ToImmutableList()</code> / <code>ToList()</code> 或不可变集合。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          不要把 <code>IReadOnlyList&lt;T&gt;</code> 当成线程安全保证！如果底层 <code>List&lt;T&gt;</code> 正在被另一个线程修改，你这边遍历这个“只读视图”仍会抛
          <code>InvalidOperationException: Collection was modified</code>，甚至读到不一致的中间状态。需要并发读取时请用 Immutable 集合（或读多写少时加读写锁 / 做快照拷贝）。
          另外，<code>AsReadOnly()</code> 每次调用都会 new 一个包装器对象；在热路径上频繁调用可以先缓存包装器，或直接返回 <code>IReadOnlyList&lt;T&gt;</code> 接口。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>IReadOnlyList&lt;T&gt;</code> 类似 TypeScript 的 <code>ReadonlyArray&lt;T&gt;</code>——只是类型层面的约束，运行时仍是那个数组，用 <code>as</code> 或绕过类型系统就能改；
          <code>AsReadOnly()</code> 类似 <code>Object.freeze(arr)</code> 包装（运行时改会报错，但如果原数组引用还在，仍可通过原引用修改，且冻结的只是浅层）；
          <code>ImmutableList</code> 则类似地 <code>Object.freeze</code> 一个全新对象且永远返回新对象（深不可变 + 持久化）。Vue 的 <code>readonly()</code> 也像 <code>AsReadOnly</code>：实时响应原对象变化，但会警告/阻止写入。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的切片是引用类型并共享底层数组：把 <code>[]int</code> 传给函数，函数虽然改不了切片头长度，却能直接改 <code>s[0] = 100</code> 影响调用方——
          很像 C# 的 <code>IReadOnlyList&lt;T&gt;</code> 接口只是“约定不改”，挡不住真正的修改。Go 也没有 <code>readonly</code> 关键字；
          想真正保护数据，要么在构造函数里拷贝一份、要么不导出字段只暴露方法、要么返回新切片（copy）或采用不可变约定。
          并发读方面，Go 和 C# 一样：只有保证没有写者时，共享读取才无需同步。
          </p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          与 Go 的 sync.Map / channel 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把这一节的 C# 工具和 Go 后端常用原语放在一起，方便你已经熟悉的 Go 后端知识迁移过来：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">差异要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">并发键值缓存</td>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentDictionary</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>sync.Map</code> 或 <code>map</code> + <code>sync.RWMutex</code></td>
                <td class="px-4 py-2 border border-slate-200">C# 有 <code>AddOrUpdate</code> 原子累加；Go 需自己 CAS 或加锁</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">并发队列 / 任务分发</td>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentQueue</code> / <code>Channel</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>chan T</code></td>
                <td class="px-4 py-2 border border-slate-200">channel 全链路阻塞且支持 <code>select</code>；ConcurrentQueue 非阻塞无界</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">有界生产者-消费者</td>
                <td class="px-4 py-2 border border-slate-200"><code>BlockingCollection</code> / <code>Bounded Channel</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>make(chan T, cap)</code> + <code>close</code></td>
                <td class="px-4 py-2 border border-slate-200">概念一一对应；C# 同步/异步两套 API</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">对象复用池</td>
                <td class="px-4 py-2 border border-slate-200"><code>ConcurrentBag</code> / <code>ArrayPool</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>sync.Pool</code></td>
                <td class="px-4 py-2 border border-slate-200">都是无序、线程本地缓存导向</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">互斥与原子</td>
                <td class="px-4 py-2 border border-slate-200"><code>lock</code> / <code>Interlocked</code> / <code>SemaphoreSlim</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>sync.Mutex</code> / <code>sync/atomic</code></td>
                <td class="px-4 py-2 border border-slate-200">C# 的 <code>lock</code> 是语法糖 Monitor；<code>lock</code> 内不能 await</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">不可变快照</td>
                <td class="px-4 py-2 border border-slate-200"><code>Immutable*</code> + <code>Interlocked.Exchange</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>atomic.Pointer</code> 指向拷贝的 map / 手写 COW</td>
                <td class="px-4 py-2 border border-slate-200">C# 有结构共享的持久化集合；Go 需全量复制</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">只读视图</td>
                <td class="px-4 py-2 border border-slate-200"><code>IReadOnlyList</code> / <code>AsReadOnly</code></td>
                <td class="px-4 py-2 border border-slate-200">无直接对应（靠拷贝/不导出/约定）</td>
                <td class="px-4 py-2 border border-slate-200">Go 切片共享底层数组，传参不能阻止修改</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="go" :code="codeGoCompare" title="main.go（Go 侧对照写法）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          语法和 API 名称不同，但思路是相通的：<code>sync.Map</code> 的 <code>LoadOrStore</code> 对应 <code>ConcurrentDictionary.GetOrAdd</code>；
          channel 的“发送阻塞直到有缓冲位”对应 <code>BlockingCollection</code> 的 <code>Add</code>；<code>close(ch)</code> 让 <code>range</code> 结束，
          对应 <code>CompleteAdding()</code> 让 <code>GetConsumingEnumerable()</code> 结束。差异主要在：Go 偏重“通过 channel 传递所有权，单个 goroutine 独占可变状态”，
          因此 channel 和 <code>select</code> 是语言级一等公民；C# 同时提供共享内存并发集合（Concurrent 系列）、不可变数据结构（Immutable）、
          异步通道（<code>System.Threading.Channels</code>）和传统锁，需要根据场景组合选择。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          如果你写过 Go 的 worker pool（<code>jobs := make(chan Job, 100)</code> + <code>close(jobs)</code> + <code>for job := range jobs</code>），
          那 C# 的 <code>BlockingCollection&lt;Job&gt;(boundedCapacity: 100)</code> + <code>CompleteAdding()</code> + <code>GetConsumingEnumerable()</code> 就是同一个套路的 C# 版；
          如果你在 Go 里用 <code> sync.RWMutex</code> 保护配置 map 并替换整份 <code>map</code>，C# 的等价升级版是 <code>ImmutableDictionary</code> + <code>Volatile/Interlocked</code> 无锁快照。
          </p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg text-center flex items-center justify-center text-sm">9</span>
          常见错误与避坑清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些反例在并发代码评审里非常常见，建议逐条检查：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeMistakes" title="反例片段（对照检查）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">根因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">计数比预期少，无明显异常</td>
                <td class="px-4 py-2 border border-slate-200"><code>++</code> 或普通集合“读-改-写”非原子</td>
                <td class="px-4 py-2 border border-slate-200"><code>Interlocked</code> / <code>ConcurrentDictionary.AddOrUpdate</code> / <code>lock</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">随机抛 <code>InvalidOperationException</code> / <code>IndexOutOfRangeException</code></td>
                <td class="px-4 py-2 border border-slate-200">多线程同时写普通 <code>Dictionary</code> / <code>List</code></td>
                <td class="px-4 py-2 border border-slate-200">换并发集合，或所有访问统一加锁</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Key 的工厂方法重复执行、日志打了两遍</td>
                <td class="px-4 py-2 border border-slate-200"><code>GetOrAdd</code>/<code>AddOrUpdate</code> 的工厂可能被调用多次</td>
                <td class="px-4 py-2 border border-slate-200">工厂保持纯函数无副作用；昂贵初始化用 <code>Lazy&lt;T&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">消费者不退出、程序卡住</td>
                <td class="px-4 py-2 border border-slate-200">生产者没调用 <code>CompleteAdding()</code></td>
                <td class="px-4 py-2 border border-slate-200">在 <code>finally</code> 中调用，或改用 <code>Channel.Writer.Complete()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">消费者拿到 null / default 后崩溃</td>
                <td class="px-4 py-2 border border-slate-200"><code>while (q.Count &gt; 0) q.TryDequeue(...)</code> 竞态</td>
                <td class="px-4 py-2 border border-slate-200">直接用 <code>while (q.TryDequeue(out var item))</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">传给方法的“只读集合”内容变了 / 遍历抛异常</td>
                <td class="px-4 py-2 border border-slate-200"><code>IReadOnlyList</code> / <code>AsReadOnly</code> 是实时视图，非快照</td>
                <td class="px-4 py-2 border border-slate-200">需要稳定快照用 <code>ToImmutableList()</code> 或拷贝</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ImmutableArray</code> 报 <code>NullReferenceException</code></td>
                <td class="px-4 py-2 border border-slate-200">使用了未初始化的 <code>default(ImmutableArray&lt;T&gt;)</code></td>
                <td class="px-4 py-2 border border-slate-200">用 <code>ImmutableArray.Create(...)</code> / <code>ToImmutableArray()</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <strong>并发集合的遍历不是事务</strong>：在 <code>foreach</code> 遍历 <code>ConcurrentDictionary</code> / <code>ConcurrentQueue</code> 时，其他线程仍可插入/删除，
          你的遍历看到的是弱一致快照，不会抛“集合已修改”异常（这是和有锁普通集合的区别），但也不代表你拿到了某一刻的完整精确数据。
          如果需要精确统计（如排行榜结算），请先停止写入，或使用不可变快照 / 在锁内做拷贝；不要指望一边并发写一边遍历能得到严格一致的结果。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          异步代码里禁止在 <code>lock</code> 内 <code>await</code>（编译器报错 CS1996），因为 <code>lock</code> 绑定线程，而 <code>await</code> 后的续体可能跑到别的线程上，导致解锁失败/死锁。
          需要“异步互斥”时用 <code>await semaphore.WaitAsync(); try { ... } finally { semaphore.Release(); }</code>（<code>SemaphoreSlim(1, 1)</code>）；
          同时注意 <code>lock</code> 的锁对象必须是同一个引用（通常是只读私有字段），不同锁对象等于没锁。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          编写并发代码的四条底线：<strong>①</strong> 先判断是否真的需要并发（单线程能解决就别引入并发集合）；
          <strong>②</strong> 共享可变状态要么全部经由同一把锁访问，要么换成并发集合 / 不可变对象；
          <strong>③</strong> 复合操作（检查+修改、跨多个集合更新）用锁或事务包起来，单点操作才用 Concurrent 集合的原子 API；
          <strong>④</strong> 为并发代码写压力测试或使用 <code>Parallel.For</code> 反复验证总数/和不变量，别只靠肉眼检查。
          </p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>普通集合非线程安全</strong>：<code>List&lt;T&gt;</code> / <code>Dictionary</code> 多线程写入会丢数据或抛异常；只有“无写入的并发只读”才是安全的。共享的可变状态必须同步。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>ConcurrentDictionary</strong>：<code>TryAdd</code> / <code>AddOrUpdate</code> / <code>GetOrAdd</code> / <code>TryUpdate</code> / <code>TryRemove</code> 单次调用原子；<code>GetOrAdd</code> + 索引器赋值不是原子操作；工厂函数可能被多次调用，需保持无副作用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>ConcurrentQueue / Stack / Bag</strong>：非阻塞、<code>TryXxx</code> 模式；Queue=FIFO（消息队列）、Stack=LIFO（撤销/栈）、Bag=无序（对象池）；循环消费直接用 <code>while (TryDequeue(out var x))</code>，不要先判断 Count。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>BlockingCollection</strong>：有界容量 + 阻塞等待 + <code>CompleteAdding()</code>；满时阻塞形成背压，完成信号让 <code>GetConsumingEnumerable()</code> 结束；异步场景首选 <code>System.Threading.Channels</code>；永远记得处理完成信号。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>锁 vs 并发集合</strong>：单点更新用内置原子方法；复合不变量、跨对象一致性用 <code>lock</code> / <code>SemaphoreSlim</code> / 事务；锁对象要私有唯一，锁内不做 IO、不 await；高并发只读场景可用不可变快照 + 原子替换引用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Immutable 集合</strong>（<code>System.Collections.Immutable</code>）：修改返回新实例、结构共享、天然线程安全；适合读多写少的配置/路由/白名单快照；<code>ImmutableArray&lt;T&gt;</code> 是 struct，注意 <code>default</code> 未初始化陷阱；共享引用更新要配合 <code>ImmutableInterlocked</code>/CAS。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>IReadOnlyList / IReadOnlyDictionary</strong>：只读接口是编译期约定，<code>AsReadOnly()</code> 是阻止写入的实时包装视图，两者都不是快照也不保证并发安全；需要稳定一致的数据请用 Immutable 集合或拷贝。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Go 对照</strong>：<code>ConcurrentDictionary</code> ≈ <code>sync.Map</code> + 原子更新；<code>ConcurrentQueue</code> ≈ 无界非阻塞 channel；<code>BlockingCollection</code> ≈ 有界 channel + <code>close</code>；<code>lock/Interlocked</code> ≈ <code>sync.Mutex/atomic</code>；不可变集合 ≈ <code>atomic.Pointer</code> + COW/快照拷贝。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          用前端经验记：并发集合 ≈ Node worker 间共享的原子队列/Atomic 操作；Immutable 集合 ≈ Redux 不可变状态 + 结构共享；<code>IReadOnlyList</code> ≈ <code>ReadonlyArray&lt;T&gt;</code>（仅类型约束），<code>AsReadOnly()</code> ≈ <code>Object.freeze</code> 实时包装；<code>BlockingCollection</code> ≈ 带背压的异步队列 + <code>queue.close()</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          你已经在 Go 里掌握的并发直觉可以全部复用：<code>sync.Map</code>、<code>chan</code>（有界/无界 + close）、<code>sync.Mutex</code>、<code>sync/atomic</code>、<code>sync.Pool</code>、<code>atomic.Pointer</code> 快照——C# 只是给了你更多封装好原子操作的集合类，但“共享可变状态要同步、复合操作要整体互斥、优先设计无共享或不可变”这些原则完全一致。
          </p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-4-7-linq-deferred'" text="← 上一节：延迟执行与表达式树" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-5-1-exceptions'" text="下一节：异常处理 try / catch / finally →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要并发集合" },
  { id: "sec-2", name: "ConcurrentDictionary" },
  { id: "sec-3", name: "Queue / Stack / Bag" },
  { id: "sec-4", name: "BlockingCollection" },
  { id: "sec-5", name: "锁 vs 并发集合" },
  { id: "sec-6", name: "Immutable 集合" },
  { id: "sec-7", name: "只读集合与只读视图" },
  { id: "sec-8", name: "与 Go 对比" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const codePlainConcurrency = `using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

// 1) 共享 int 自增：不会抛异常，但会丢更新
int counter = 0;
Parallel.For(0, 100_000, _ => counter++);
Console.WriteLine($"counter++ => {counter}（期望 100000，通常偏小）");

// 2) 普通 Dictionary 并发读改写：可能丢更新，也可能直接抛异常
var dict = new Dictionary<int, int>();
try
{
    Parallel.For(0, 100_000, i =>
    {
        int key = i % 100;
        dict[key] = dict.GetValueOrDefault(key) + 1;
    });
    Console.WriteLine($"Dictionary 总数 => {dict.Values.Sum()}（期望 100000）");
}
catch (AggregateException ex)
{
    Console.WriteLine($"Dictionary 并发异常 => {ex.InnerException?.GetType().Name}");
}

// 3) ConcurrentDictionary：线程安全的原子累加
var safe = new ConcurrentDictionary<int, int>();
Parallel.For(0, 100_000, i =>
{
    int key = i % 100;
    safe.AddOrUpdate(key, 1, (_, old) => old + 1);
});
Console.WriteLine($"ConcurrentDictionary 总数 => {safe.Values.Sum()}（期望 100000）");

// 4) 简单计数器也可以不用并发集合，用原子操作
int atomic = 0;
Parallel.For(0, 100_000, _ => Interlocked.Increment(ref atomic));
Console.WriteLine($"Interlocked => {atomic}（期望 100000）");`

const outputPlainConcurrency = `counter++ => 74905（期望 100000，通常偏小）
Dictionary 总数 => 99915（期望 100000）
ConcurrentDictionary 总数 => 100000（期望 100000）
Interlocked => 100000（期望 100000）

// 说明：并发场景每次运行结果不同。
// Dictionary 那一行也可能走 catch 分支输出：
// Dictionary 并发异常 => InvalidOperationException`

const codeConcurrentDict = `using System;
using System.Collections.Concurrent;
using System.Linq;

var cache = new ConcurrentDictionary<string, int>();

// TryAdd：不存在才添加
Console.WriteLine(cache.TryAdd("apple", 1));    // True
Console.WriteLine(cache.TryAdd("apple", 99));   // False（已存在）
Console.WriteLine(cache["apple"]);              // 1

// GetOrAdd：取或原子添加
int len = cache.GetOrAdd("banana", k => k.Length);
Console.WriteLine($"banana => {len}");          // 6

// AddOrUpdate：原子累加（5 次）
foreach (var _ in Enumerable.Range(0, 5))
{
    cache.AddOrUpdate("apple", 1, (key, oldValue) => oldValue + 1);
}
Console.WriteLine($"apple => {cache["apple"]}"); // 6

// TryUpdate：CAS，仅当旧值等于 6 时才更新为 100
bool updated = cache.TryUpdate("apple", 100, 6);
Console.WriteLine($"CAS 成功? {updated}, apple => {cache["apple"]}");   // True, 100
bool updated2 = cache.TryUpdate("apple", 200, 6); // 旧值不匹配
Console.WriteLine($"CAS 再试? {updated2}, apple => {cache["apple"]}");  // False, 100

// TryRemove：存在才移除，并返回被移除的值
bool removed = cache.TryRemove("banana", out int removedVal);
Console.WriteLine($"移除 banana: {removed}, 值={removedVal}"); // True, 6

// 索引器赋值：单次写入原子，但「读改写」不是原子的
cache["cherry"] = 1;
Console.WriteLine($"是否包含 cherry: {cache.ContainsKey("cherry")}"); // True

// 枚举是弱一致快照；排序只为输出稳定
foreach (var kv in cache.OrderBy(k => k.Key))
{
    Console.WriteLine($"  {kv.Key} = {kv.Value}");
}`

const outputConcurrentDict = `True
False
1
banana => 6
apple => 6
CAS 成功? True, apple => 100
CAS 再试? False, apple => 100
移除 banana: True, 值=6
是否包含 cherry: True
  apple = 100
  cherry = 1`

const codeQueuesStacks = `using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading.Tasks;

// ConcurrentQueue：FIFO
var queue = new ConcurrentQueue<string>();
for (int i = 1; i <= 5; i++)
{
    queue.Enqueue($"任务-{i}");
}
Console.WriteLine($"Queue 数量: {queue.Count}");                // 5

if (queue.TryDequeue(out var first))
{
    Console.WriteLine($"出队: {first}");                        // 任务-1
}
if (queue.TryPeek(out var peek))
{
    Console.WriteLine($"队首预览: {peek}");                     // 任务-2（不出队）
}

var consumed = new List<string>();
while (queue.TryDequeue(out var item))   // 正确：以 TryDequeue 为循环条件
{
    consumed.Add(item);
}
Console.WriteLine($"剩余消费: {string.Join(",", consumed)}, 剩余数量: {queue.Count}");

// ConcurrentStack：LIFO
var stack = new ConcurrentStack<int>();
stack.PushRange(new[] { 1, 2, 3 });
if (stack.TryPop(out var top))
{
    Console.WriteLine($"Stack 弹出: {top}");                     // 3
}
Console.WriteLine($"Stack 剩余: {string.Join(",", stack)}");    // 2,1

// ConcurrentBag：无序，适合收集并行结果
var bag = new ConcurrentBag<int>();
Parallel.For(0, 10, i => bag.Add(i));
int sum = 0;
while (bag.TryTake(out var x))
{
    sum += x;
}
Console.WriteLine($"Bag 总和: {sum}");                          // 45`

const outputQueuesStacks = `Queue 数量: 5
出队: 任务-1
队首预览: 任务-2
剩余消费: 任务-2,任务-3,任务-4,任务-5, 剩余数量: 0
Stack 弹出: 3
Stack 剩余: 2,1
Bag 总和: 45`

const codeBlocking = `using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

// 有界队列：容量 3，满了生产者会阻塞
using var buffer = new BlockingCollection<int>(boundedCapacity: 3);

var producer = Task.Run(() =>
{
    for (int i = 1; i <= 6; i++)
    {
        buffer.Add(i * 10);
        Console.WriteLine($"生产 {i * 10}");
    }
    buffer.CompleteAdding();   // 生产结束，通知消费者
});

var consumer = Task.Run(() =>
{
    foreach (var item in buffer.GetConsumingEnumerable())
    {
        Console.WriteLine($"  消费 {item}");
        Thread.Sleep(30);      // 模拟处理耗时
    }
});

Task.WaitAll(producer, consumer);
Console.WriteLine("全部完成");`

const outputBlocking = `生产 10
生产 20
生产 30
  消费 10
生产 40
  消费 20
生产 50
  消费 30
生产 60
  消费 40
  消费 50
  消费 60
全部完成

// 说明：生产/消费的交错顺序取决于线程调度，
// 每次运行可能不同，但 6 个值都会被消费完。`

const codeLockVsConcurrent = `using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

// 方式 A：lock + 普通 Dictionary —— 正确且直观
var lockedDict = new Dictionary<int, int>();
object gate = new();
Parallel.For(0, 100_000, i =>
{
    int key = i % 100;
    lock (gate)
    {
        lockedDict[key] = lockedDict.GetValueOrDefault(key) + 1;
    }
});
Console.WriteLine($"lock + Dictionary: {lockedDict.Values.Sum()}");       // 100000

// 方式 B：ConcurrentDictionary 的原子操作 —— 不用自己加锁
var concurrentDict = new ConcurrentDictionary<int, int>();
Parallel.For(0, 100_000, i =>
{
    int key = i % 100;
    concurrentDict.AddOrUpdate(key, 1, (_, oldValue) => oldValue + 1);
});
Console.WriteLine($"ConcurrentDictionary: {concurrentDict.Values.Sum()}"); // 100000

// ⚠️ 复合操作：先检查库存再扣减，两步不是原子的
var stock = new ConcurrentDictionary<string, int>();
stock["药水"] = 10;
Parallel.For(0, 50, _ =>
{
    int left = stock.GetValueOrDefault("药水");
    if (left > 0)
    {
        Thread.Sleep(1);
        stock["药水"] = left - 1;   // 多个线程读到同一个 left，互相覆盖
    }
});
Console.WriteLine($"无锁扣库存后: {stock["药水"]}");

// 正确：把「检查 + 扣减」放进 AddOrUpdate 的更新委托，CAS 重试保证不超卖
stock["药水"] = 10;
Parallel.For(0, 50, _ =>
{
    stock.AddOrUpdate(
        "药水",
        addValue: 0,
        updateValueFactory: (_, oldValue) => oldValue > 0 ? oldValue - 1 : oldValue);
});
Console.WriteLine($"AddOrUpdate 条件扣减后: {stock["药水"]}");`

const outputLockVsConcurrent = `lock + Dictionary: 100000
ConcurrentDictionary: 100000
无锁扣库存后: 5
AddOrUpdate 条件扣减后: 0

// 说明：“无锁扣库存后”每次运行可能是 5、7、9 等大于 0 的数，
// 取决于线程调度；正是丢失更新的表现。`

const codeImmutable = `using System;
using System.Collections.Immutable;
using System.Linq;

// ImmutableList：Add 返回新实例，原列表不变
var original = ImmutableList.Create(1, 2, 3);
var added = original.Add(4);
Console.WriteLine($"original: {string.Join(",", original)}");            // 1,2,3
Console.WriteLine($"added:    {string.Join(",", added)}");               // 1,2,3,4
Console.WriteLine($"同一实例? {ReferenceEquals(original, added)}");      // False

// ImmutableDictionary：每一步都产生新字典
var m1 = ImmutableDictionary<string, int>.Empty.Add("a", 1);
var m2 = m1.SetItem("b", 2);
var m3 = m2.SetItem("a", 100);
Console.WriteLine($"m1[a]={m1.GetValueOrDefault("a")}, m1[b]={m1.GetValueOrDefault("b")}"); // m1[a]=1, m1[b]=0
Console.WriteLine($"m2[a]={m2["a"]}, m2[b]={m2["b"]}");                  // m2[a]=1, m2[b]=2
Console.WriteLine($"m3[a]={m3["a"]}, m3[b]={m3["b"]}");                  // m3[a]=100, m3[b]=2

// 结构共享：1000 项里改 1 项，不是全量复制
var big = ImmutableList.CreateRange(Enumerable.Range(0, 1000));
var big2 = big.SetItem(500, -1);
Console.WriteLine($"big[500]={big[500]}, big2[500]={big2[500]}");        // big[500]=500, big2[500]=-1

// ImmutableArray<T>：struct 包装，适合做只读快照
var arr = ImmutableArray.Create(1, 2, 3);
Console.WriteLine($"ImmutableArray: {string.Join(",", arr)}");           // 1,2,3

// ImmutableHashSet：Add 也返回新集合
var set = ImmutableHashSet.Create("a", "b");
var set2 = set.Add("c");
Console.WriteLine($"set 含 c: {set.Contains("c")}, set2 含 c: {set2.Contains("c")}"); // False, True`

const outputImmutable = `original: 1,2,3
added:    1,2,3,4
同一实例? False
m1[a]=1, m1[b]=0
m2[a]=1, m2[b]=2
m3[a]=100, m3[b]=2
big[500]=500, big2[500]=-1
ImmutableArray: 1,2,3
set 含 c: False, set2 含 c: True`

const codeReadOnly = `using System;
using System.Collections.Generic;
using System.Collections.Immutable;
using System.Collections.ObjectModel;

var scores = new List<int> { 90, 85, 77 };
IReadOnlyList<int> view = scores.AsReadOnly();   // 只读包装器：运行时阻止写入
Console.WriteLine($"数量: {view.Count}, 第一项: {view[0]}");   // 3, 90

scores[0] = 100;                                 // 原列表仍在被修改
Console.WriteLine($"视图第一项: {view[0]}");                 // 100：视图是实时窗口

// 编译期阻止：view.Add(60)、view[0] = 60 都无法通过编译
// 但「接口」本身不是运行时保护：
IReadOnlyList<int> direct = scores;              // 直接把 List 当只读接口传出去
Console.WriteLine($"direct is List<int>: {direct is List<int>}");   // True
Console.WriteLine($"view   is List<int>: {view is List<int>}");     // False

// 字典：ReadOnlyDictionary 包装
var dict = new Dictionary<string, int> { ["hp"] = 100 };
IReadOnlyDictionary<string, int> roDict = new ReadOnlyDictionary<string, int>(dict);
dict["hp"] = 50;                                 // 原字典修改
Console.WriteLine($"hp = {roDict["hp"]}");                   // 50：视图同步变化

// 若需要快照而非视图：复制或转不可变
var snapshot = scores.ToImmutableList();
scores[0] = 0;
Console.WriteLine($"snapshot[0]={snapshot[0]}, scores[0]={scores[0]}"); // snapshot[0]=100, scores[0]=0`

const outputReadOnly = `数量: 3, 第一项: 90
视图第一项: 100
direct is List<int>: True
view   is List<int>: False
hp = 50
snapshot[0]=100, scores[0]=0`

const codeGoCompare = `package main

import (
	"fmt"
	"sync"
)

func main() {
	// sync.Map 对比 ConcurrentDictionary
	var visits sync.Map
	visits.Store("home", 1)
	if actual, loaded := visits.LoadOrStore("home", 2); loaded {
		fmt.Println("已存在:", actual) // 已存在: 1
	}

	// 有界 channel 对比 BlockingCollection + CompleteAdding
	jobs := make(chan int, 3)
	go func() {
		for i := 1; i <= 6; i++ {
			jobs <- i * 10 // 缓冲满时阻塞，形成背压
		}
		close(jobs) // 对比 buffer.CompleteAdding()
	}()
	for job := range jobs { // 对比 GetConsumingEnumerable()
		fmt.Println("消费", job)
	}
}`

const codeMistakes = `// ❌ 1. 先看 Count 再 TryDequeue：检查与出队之间有竞态
while (queue.Count > 0)
{
    queue.TryDequeue(out var item);
    Process(item);   // 可能 item == null / default，且别的消费者已抢走
}
// ✅ 直接用 TryDequeue 的返回值控制循环
while (queue.TryDequeue(out var item))
{
    Process(item);
}

// ❌ 2. ConcurrentDictionary 读改写拆成两步：不是原子的
int v = dict.GetOrAdd(key, 0);
dict[key] = v + 1;                      // 并发下大量更新互相覆盖
// ✅ AddOrUpdate 原子累加
dict.AddOrUpdate(key, 1, (_, oldValue) => oldValue + 1);

// ❌ 3. 在 GetOrAdd / AddOrUpdate 的工厂里做有副作用的操作
var value = dict.GetOrAdd(key, _ => {
    auditLog.Add("cache miss");         // 竞争下可能重复执行多次！
    return LoadFromDb(key);
});
// ✅ 工厂保持纯函数；昂贵对象可用 Lazy<T> 包装
var lazy = dict.GetOrAdd(key, k => new Lazy<Config>(() => LoadFromDb(k)));
var config = lazy.Value;

// ❌ 4. 生产者忘记 CompleteAdding：消费者永久阻塞
var producer = Task.Run(() => {
    for (int i = 0; i < 10; i++) buffer.Add(i);
    // 忘了 buffer.CompleteAdding();
});
// ✅ 放在 finally，或者改用 Channel.Writer.Complete()
try
{
    for (int i = 0; i < 10; i++) buffer.Add(i);
}
finally
{
    buffer.CompleteAdding();
}

// ❌ 5. 把 IReadOnlyList 当快照 / 当线程安全保证
IReadOnlyList<int> view = internalList;
internalList.Add(4);                    // 其他人仍可通过原引用修改
// 另一个线程同时在遍历 view，可能抛：Collection was modified
// ✅ 要稳定数据：ToList() / ToImmutableList() 出一份快照

// ❌ 6. 锁对象选错：锁 this / typeof / 字符串
lock (this) { /* 外部代码也能锁同一个对象 */ }
// ✅ 私有只读对象
private readonly object _gate = new();

// ❌ 7. lock 里 await（编译错误 CS1996）
// lock (_gate) { await Task.Delay(10); }
// ✅ 异步互斥用 SemaphoreSlim(1, 1)
await semaphore.WaitAsync();
try { await Task.Delay(10); }
finally { semaphore.Release(); }`

</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">📚 Queue / Stack / LinkedList</h1>
          <p class="text-sm text-slate-500 mt-1">FIFO 队列 · LIFO 栈 · 双向链表 · PriorityQueue 优先队列 · 复杂度对比与线程安全</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段4 · 第3节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么 List 不够用 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么 List 不够用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;TKey, TValue&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet&lt;T&gt;</code> 解决「按键查找」。但很多场景的访问顺序是有规矩的：<strong>先进先出</strong>、<strong>后进先出</strong>、或者<strong>频繁在中间插入删除</strong>。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 底层是<strong>连续数组</strong>，头尾之外的增删都要搬移元素——于是 BCL 为这些高频需求准备了专门的数据结构。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Queue&lt;T&gt;</strong>：先进先出（FIFO）。只让你在队尾加、队头取，天然表达「排队」语义。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Stack&lt;T&gt;</strong>：后进先出（LIFO）。只在同一端压入/弹出，天然表达「撤销 / 回溯 / 调用栈」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>LinkedList&lt;T&gt;</strong>：双向链表。每个节点记着前驱和后继，已知节点时插入删除是 O(1)，代价是内存更大、不能随机访问。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>PriorityQueue&lt;TElement, TPriority&gt;</strong>（.NET 6+）：不是按进来顺序取，而是按优先级取——二叉最小堆实现。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>Queue</strong> 像奶茶店排队：先来先点单，新顾客只能站到队尾，店员只从队头叫号。<br/>
          <strong>Stack</strong> 像一摞盘子：洗完的盘子摞在最上面，拿的时候也只从最上面拿，最下面的盘子要等上面的全拿完才轮到。<br/>
          <strong>LinkedList</strong> 像火车车厢：每节车厢只连着前后两节，想在第 5 节和第 6 节之间加一节，只要解开连接扣上即可（O(1)）；但想直接跳到第 6 节，只能从头一节一节数过去（O(n)）。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JavaScript 数组是「万金油」：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">arr.push()</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">arr.pop()</code> 就是栈；而队列用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">arr.push()</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">arr.shift()</code>，但 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">shift()</code> 会让整个数组前移，是 O(n) 的——元素一多就慢。C# 里则直接用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Queue&lt;T&gt;</code> 的环形数组把出队做成 O(1)。Node 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Buffer</code> 缓冲队列、浏览器历史记录的「后退栈」也是同样的结构。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里有现成的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">container/list</code>（双向链表）和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">container/heap</code>（堆接口），但 Queue/Stack 没有单独的容器类型：惯用法是拿 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">slice</code> 当栈（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">append</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">s[:len(s)-1]</code>），或用带缓冲的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">chan</code> 做 FIFO 任务队列。区别是：Go 的 channel 是<strong>并发原语</strong>，空时读会阻塞、满时写会阻塞，自带同步；C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Queue&lt;T&gt;</code> 只是普通容器，不阻塞也<strong>不线程安全</strong>，并发要用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">ConcurrentQueue&lt;T&gt;</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Channel&lt;T&gt;</code>。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选择数据结构先问「你只在哪一端操作？」——只在队尾加、队头取 → Queue；只在一端加和取 → Stack；要按优先级取 → PriorityQueue；已知节点要频繁摘除 → LinkedList；其余多数情况 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 就够了。</p>
        </aside>
      </section>

      <!-- 2. Queue<T> -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Queue&lt;T&gt;：FIFO 先进先出
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Queue&lt;T&gt;</code> 的核心 API 只有四个：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enqueue</code>（入队尾）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dequeue</code>（出队头并返回）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Peek</code>（只看队头不出队）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count</code>（元素个数）。另有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Clear</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Contains</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryDequeue</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryPeek</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToArray</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="queueCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="queueOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">内部结构：环形数组</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>Queue 内部维护一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T[]</code> 数组和两个游标：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_head</code>（队头下标）与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_tail</code>（下一个可写位置）。</li>
          <li><strong>Enqueue</strong>：写入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_tail</code> 位置，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_tail = (_tail + 1) % capacity</code>，元素个数加一；满了就翻倍扩容（均摊 O(1)）。</li>
          <li><strong>Dequeue</strong>：取 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_head</code> 位置的元素，把槽位清零（避免仍持有引用让 GC 无法回收），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_head</code> 后移一位对容量取模。</li>
          <li>取出后的空间会被后续 Enqueue 循环利用，<strong>不需要搬移整个数组</strong>——这就是它比 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List.RemoveAt(0)</code> 快的原因。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>空队列调用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dequeue()</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Peek()</code> 会直接抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>（"Queue empty."），不会返回 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">default</code>。消费循环前先判 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Count &gt; 0</code>，或直接用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">while (queue.TryDequeue(out var item))</code>。同理，栈要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryPop</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryPeek</code>。</p>
        </aside>
      </section>

      <!-- 3. Stack<T> -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Stack&lt;T&gt;：LIFO 后进先出
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stack&lt;T&gt;</code> 同样基于数组，不过只在<strong>数组尾部</strong>操作：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Push</code>（压入栈顶）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Pop</code>（弹出栈顶并返回）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Peek</code>（只看栈顶）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count</code>。因为操作都在末尾，连环形下标都不用，代码比 Queue 更简单。下面用「撤销栈」展示一个完整可运行的小编辑器。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="stackCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="stackOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">为什么 LIFO 是合理的</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          撤销的语义是「把最近一次操作反着做一遍」。用户先输入 Hello、再输入 World、再删掉 World，那么撤销的第一步应该恢复 World，第二步才轮到撤回 World 的输入。操作历史天然是<strong>时间顺序</strong>的，倒序回放就是 LIFO。同理：浏览器的后退历史、编译器的函数调用栈、表达式求值、深度优先搜索、括号匹配，都是「最后发生的最先处理」。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>别用 Stack 实现「公平排队」：如果你把新任务 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Push</code> 进去再用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Pop</code> 取，取出来的顺序是<strong>反的</strong>（后进先出），先到的任务会被饿死。想要 FIFO 就老实用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Queue&lt;T&gt;</code>；非要用两个栈模拟队列，也得在出队时把输入栈整体倒进输出栈，而不是直接 Pop。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Stack 的 LIFO 就是 Go <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer</code> 的执行顺序——同一个函数里多个 defer，<strong>后注册的先执行</strong>，像把收尾动作依次压栈，函数返回时逐个弹出。Go 里手写栈用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">s = append(s, x)</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">s = s[:len(s)-1]</code>，比 C# 多一行但零额外抽象；C# 的 Stack 帮你处理了扩容和空栈检查（抛出异常 vs 你得自己判 len）。
          </p>
        </aside>
      </section>

      <!-- 4. LinkedList<T> -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          LinkedList&lt;T&gt;：双向链表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LinkedList&lt;T&gt;</code> 的每个元素不是存在数组里，而是包在一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LinkedListNode&lt;T&gt;</code> 对象中，节点里有四个关键字段：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Next</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Previous</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List</code>。增删节点只需要改相邻节点的指针，不搬移元素；但访问第 n 个元素必须从头（或尾）一个个走。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          常用方法：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddFirst</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddLast</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddBefore</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddAfter</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Find</code>（返回节点引用，找不到返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Remove(node)</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveFirst</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveLast</code>，以及 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">First</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Last</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="linkedListCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="linkedListOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">LinkedList&lt;T&gt;</code> <strong>没有索引器</strong>！它只实现 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ICollection&lt;T&gt;</code> 和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，<strong>不实现</strong> <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IList&lt;T&gt;</code>。写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">list[0]</code> 会编译失败；想按位置取节点得写扩展方法或改成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ElementAt(i)</code>（LINQ，内部仍然是 O(n) 遍历）。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Find</code> 是 O(n) 线性查找——如果你需要「按值快速定位」，应配一个 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dictionary&lt;T, LinkedListNode&lt;T&gt;&gt;</code>，这也是实现 LRU 缓存的标准做法（链表管顺序 + 字典管定位）。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          前端手写 LRU 缓存时，链表的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">node = map.get(key)</code> 之后直接 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">node.prev.next = node.next</code> 摘除，和这里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">LinkedList.Find</code> 拿到节点后 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Remove(node)</code> 是同一套思路。C# 把「节点引用」直接用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">LinkedListNode&lt;T&gt;</code> 暴露给你，省掉了自己定义 Node 类和 prev/next 指针字段。
          </p>
        </aside>
      </section>

      <!-- 5. 复杂度与内存对比 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          复杂度与内存对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把五大线性容器放在一起看，选型就清楚了。注意复杂度里的「均摊」——动态数组扩容偶尔要 O(n) 复制，但平摊到每次操作仍是 O(1)。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">容器</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">底层结构</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">头尾增删</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">中间增删</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机访问</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查找</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存开销</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">List&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">动态数组</td>
                <td class="px-4 py-2 border border-slate-200">尾部 O(1) 均摊<br/>头部 O(n)</td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">O(1)</td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">紧凑：连续数组</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Queue&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">环形数组</td>
                <td class="px-4 py-2 border border-slate-200">入队尾 / 出队头<br/>均摊 O(1)</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">O(n) Contains</td>
                <td class="px-4 py-2 border border-slate-200">紧凑：连续数组</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Stack&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">数组尾部</td>
                <td class="px-4 py-2 border border-slate-200">Push / Pop O(1) 均摊</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">O(n) Contains</td>
                <td class="px-4 py-2 border border-slate-200">紧凑：连续数组</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LinkedList&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">双向链表</td>
                <td class="px-4 py-2 border border-slate-200">AddFirst/Last<br/>RemoveFirst/Last O(1)</td>
                <td class="px-4 py-2 border border-slate-200">已有节点 O(1)<br/>查找节点 O(n)</td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">O(n) Find</td>
                <td class="px-4 py-2 border border-slate-200">大：每节点一个对象<br/>+ 三个引用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">PriorityQueue</td>
                <td class="px-4 py-2 border border-slate-200">二叉最小堆</td>
                <td class="px-4 py-2 border border-slate-200">入队 / 出队 O(log n)</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">不支持（Peek 最小 O(1)）</td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">两个并行数组</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          内存这一点常被忽视：一个 64 位进程中，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 里每个引用元素只占 8 字节（数组槽位）；而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LinkedList&lt;T&gt;</code> 的每个节点都是独立堆对象，要带对象头、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Next</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Previous</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List</code>，轻松超过 40 字节/元素，且节点在内存中<strong>不连续</strong>，CPU 缓存命中率差。所以除非真的需要「已知节点 O(1) 摘除」或「头尾高频增删」，否则优先 List / Queue / Stack。GO 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">container/list</code> 也是同样的取舍：接口用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">any</code> 会有装箱，Go 社区更常用自定义 slice。
        </p>
      </section>

      <!-- 6. PriorityQueue -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          PriorityQueue&lt;TElement, TPriority&gt;（.NET 6+）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现实中任务并不总是「先来先做」：告警要优先于普通日志、紧急订单要插队。优先队列每次出队的都是<strong>优先级最高</strong>的元素。它内部用<strong>二叉最小堆</strong>实现：入队和出队都是 O(log n)，查看堆顶（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Peek</code>）是 O(1)。注意它有两个泛型参数：元素类型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TElement</code> 和优先级类型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TPriority</code>。默认用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Comparer&lt;TPriority&gt;.Default</code>，也就是<strong>数值小的先出</strong>（最小堆）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="priorityQueueCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="priorityQueueOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          优先队列就像医院急诊分诊台：病人按到达顺序<strong>登记</strong>，但医生叫号是按病情严重程度<strong>出诊</strong>——心梗（优先级 0）永远排在轻度感冒（优先级 5）前面。同一优先级的人谁先出？BCL 不保证稳定顺序，别依赖它。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>PriorityQueue <strong>不是稳定排序</strong>：优先级相同的元素出队顺序未定义，不要依赖插入顺序。另外它<strong>不支持删除任意元素</strong>（只能出堆顶），也不支持修改优先级——需要「减权/更新」时应把新条目重新入队，或改用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">SortedSet</code> / 自定义堆。它<strong>也不是线程安全的</strong>，并发场景需自己加锁或封装。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 标准库没有直接可用的优先队列类型，而是提供 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">container/heap</code> 接口——你实现 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Len/Less/Swap/Push/Pop</code> 五个方法就得到一个堆，常见写法是定义一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">[]Task</code> 切片并实现接口。这比 C# 直接 new 一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">PriorityQueue&lt;TElement, TPriority&gt;</code> 啰嗦，但灵活（可以自定比较逻辑、复用底层切片）。Dijkstra 最短路、定时任务调度、合并 K 个有序链表都会用到它。
          </p>
        </aside>
      </section>

      <!-- 7. 实战：BFS 与 DFS -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：用 Queue / Stack 实现 BFS 与 DFS
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          图遍历是 Queue 与 Stack 最经典的对比现场：把「待访问节点」放进哪种容器，决定了搜索的「性格」。<strong>BFS</strong>（广度优先）用 <strong>Queue</strong>，按层扩散，第一次到达某节点时走过的边数一定最少（无权图最短路径）；<strong>DFS</strong>（深度优先）用 <strong>Stack</strong>，一条路走到底再回溯。下面用同一个邻接表跑两遍。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="graphCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="graphOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解（BFS 部分）</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>起点 A 入队，打上「已访问」标记（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet&lt;string&gt;</code>）。</li>
          <li>从队头取出 A，把它的邻居 B、C 依次入队（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">visited.Add(next)</code> 返回 true 表示首次访问）。</li>
          <li>取出 B，把 B 的邻居 D、E 入队；取出 C，把 C 的邻居 F 入队。此时队列里是 [D, E, F]，正好是下一层。</li>
          <li>继续按队列顺序取出，直到队列为空。遍历顺序 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">A B C D E F G</code>——严格按距离起点的层数递增。</li>
          <li>DFS 只把 Queue 换成 Stack，<strong>新节点压栈后马上成为下一个弹出的节点</strong>，于是从 A 一路冲向 C → F → G 的分支，最后才回溯去 B 分支。</li>
        </ol>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两个算法的时间复杂度都是 O(V + E)（每个顶点进出容器一次、每条边检查一次），空间复杂度 O(V)。区别在于：BFS 的队列最多同时装一整层节点，<strong>宽度大时占内存</strong>；DFS 的栈深度是图的高度，<strong>深度大时有栈溢出风险</strong>（递归写法尤甚，迭代 + 显式 Stack 更安全）。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          前端做「树形菜单逐层展开」「DOM 节点广度遍历」时用队列；做「无限级联查找某路径」时用栈或递归。Node 端的 BFS 典型场景是依赖解析：把入口文件入队，解析到 import 就把依赖入队，一层层找出所有需要打包的模块——esbuild / webpack 的模块图遍历就是这个思路。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 里 BFS 常把队列换成 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">chan string</code>：启动 N 个 worker goroutine 从 channel 取任务，主协程往 channel 发送待处理节点，天然就是并发版队列。C# 的等价物是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">System.Threading.Channels.Channel&lt;T&gt;</code> 或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">BlockingCollection&lt;T&gt;</code>（详见第 8 节线程安全）。区别：channel 有背压和阻塞语义，普通 Queue 只是内存里的数组，需要你自己处理并发和空队列。
          </p>
        </aside>
      </section>

      <!-- 8. 线程安全与常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          线程安全与常见错误
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Queue&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stack&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LinkedList&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PriorityQueue&lt;TElement, TPriority&gt;</code> <strong>全都不是线程安全的</strong>。多个线程同时读写可能发生内部游标错乱（例如 Queue 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_head</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_size</code> 不同步）、丢数据，甚至数组越界。并发队列请用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Collections.Concurrent</code> 里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentQueue&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentStack&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentBag&lt;T&gt;</code>。
        </p>
        <h3 class="text-slate-800 font-semibold mb-2">常见错误速查</h3>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="CommonErrors.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="concurrentCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="concurrentOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多生产者并行入队</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parallel.For</code> 让多个线程同时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enqueue</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConcurrentQueue&lt;T&gt;</code> 内部用无锁 CAS 保证安全。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多消费者并行出队</strong>：4 个 Task 循环 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryDequeue</code>，每个元素只会被一个消费者拿到。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结果累加要原子操作</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">totalProcessed++</code> 不是原子操作，这里用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Interlocked.Increment</code> 防止竞态覆盖。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ConcurrentQueue&lt;T&gt;</code> 也不是「全程快照」——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Count</code> 在并发修改时只是近似值；<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">foreach</code> 遍历它拿到的是弱一致快照，可能看到遍历期间的修改。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">PriorityQueue&lt;TElement, TPriority&gt;</code> <strong>没有</strong>对应的 Concurrent 版本，多线程使用要加锁。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先选对结构，再谈并发——<br/>
          ① 普通列表遍历 / 索引访问 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">List&lt;T&gt;</code>；<br/>
          ② 任务排队 / 消息缓冲 / BFS → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">Queue&lt;T&gt;</code>；<br/>
          ③ 撤销 / 回溯 / 括号匹配 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">Stack&lt;T&gt;</code>；<br/>
          ④ 按优先级调度 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">PriorityQueue&lt;TElement, TPriority&gt;</code>；<br/>
          ⑤ 需要「按节点引用 O(1) 摘除」→ <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">LinkedList&lt;T&gt;</code>（一般配合 Dictionary 定位节点）；<br/>
          ⑥ 多线程共享 → <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">ConcurrentQueue/ConcurrentStack/ConcurrentBag</code> 或 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">Channel&lt;T&gt;</code>；出队永远优先用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">TryDequeue</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">TryPop</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">TryPeek</code> 处理空容器。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Queue / Stack 都实现了 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code>，所以可以直接 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">foreach</code> 或接 LINQ；但遍历顺序分别是「队头到队尾」和「栈顶到栈底」。想转成数组快照用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ToArray()</code>，它<strong>不会</strong>改变容器内元素。下一节我们就来彻底拆解 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 到底是怎么工作的。</p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Queue&lt;T&gt;</strong>：FIFO，环形数组实现，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enqueue</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dequeue</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Peek</code> 均摊 O(1)，空队列操作会抛异常。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Stack&lt;T&gt;</strong>：LIFO，数组尾部实现，撤销栈、回溯、括号匹配的首选；别拿它做公平排队。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>LinkedList&lt;T&gt;</strong>：双向链表，已知节点增删 O(1)，查找与索引 O(n)，内存开销大，不是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IList&lt;T&gt;</code>、没有索引器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>PriorityQueue&lt;TElement, TPriority&gt;</strong>：.NET 6+ 的二叉最小堆，默认优先级数值小者先出，可按需传入自定义 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IComparer&lt;TPriority&gt;</code>，相同优先级顺序不稳定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型口诀</strong>：默认用 List；只在两端按规矩操作就用 Queue / Stack；按优先级取用 PriorityQueue；要节点级摘除才上 LinkedList；多线程换 Concurrent 系列或 Channel。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>场景对照</strong>：BFS 用队列按层扩散找无权最短路，DFS 用栈一路深入再回溯；两者复杂度都是 O(V+E)，内存特性不同。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          到这里，常用的线性容器就齐了：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;TKey, TValue&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Queue&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stack&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LinkedList&lt;T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PriorityQueue&lt;TElement, TPriority&gt;</code>。下一节我们深入它们共同的抽象层：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> 与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">yield</code>——那是后面 LINQ 懒加载的地基。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-4-2-dictionary'" text="← 上一节：Dictionary 与 HashSet" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-4-ienumerable'" text="下一节：IEnumerable 与 yield →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么 List 不够用" },
  { id: "sec-2", name: "Queue<T>：FIFO 队列" },
  { id: "sec-3", name: "Stack<T>：LIFO 栈" },
  { id: "sec-4", name: "LinkedList<T>：双向链表" },
  { id: "sec-5", name: "复杂度与内存对比" },
  { id: "sec-6", name: "PriorityQueue 优先队列" },
  { id: "sec-7", name: "实战：BFS 与 DFS" },
  { id: "sec-8", name: "线程安全与常见错误" },
  { id: "sec-9", name: "小结" },
]

const queueCode = `using System;
using System.Collections.Generic;

var tasks = new Queue<string>();
tasks.Enqueue("发送欢迎邮件");
tasks.Enqueue("生成订单报表");
tasks.Enqueue("清理过期缓存");

Console.WriteLine($"队列长度: {tasks.Count}");
Console.WriteLine($"队首预览(Peek): {tasks.Peek()}");   // 只看不取

while (tasks.Count > 0)
{
    string task = tasks.Dequeue();                    // 从队头取出并移除
    Console.WriteLine($"执行: {task}，剩余: {tasks.Count}");
}

Console.WriteLine($"清空后 Count = {tasks.Count}");

// 更安全的写法：空队列时 TryDequeue 返回 false，不抛异常
var orders = new Queue<int>();
orders.Enqueue(101);
orders.Enqueue(102);

while (orders.TryDequeue(out int orderId))
{
    Console.WriteLine($"处理订单 #{orderId}");
}
Console.WriteLine($"TryDequeue 之后 Count = {orders.Count}");`

const queueOutput = `$ dotnet run
队列长度: 3
队首预览(Peek): 发送欢迎邮件
执行: 发送欢迎邮件，剩余: 2
执行: 生成订单报表，剩余: 1
执行: 清理过期缓存，剩余: 0
清空后 Count = 0
处理订单 #101
处理订单 #102
TryDequeue 之后 Count = 0`

const stackCode = `using System;
using System.Collections.Generic;

var history = new Stack<string>();   // 操作历史栈
var document = new List<string>();   // 当前文档内容

void Append(string word)
{
    document.Add(word);
    history.Push("ADD:" + word);
}

void DeleteLast()
{
    if (document.Count == 0) return;
    string removed = document[^1];   // ^1 表示最后一个元素
    document.RemoveAt(document.Count - 1);
    history.Push("DEL:" + removed);
}

void Undo()
{
    if (history.Count == 0)
    {
        Console.WriteLine("没有可撤销的操作");
        return;
    }
    string action = history.Pop();   // 弹出最近一次操作
    var parts = action.Split(':');
    if (parts[0] == "ADD")
        document.RemoveAt(document.Count - 1);
    else
        document.Add(parts[1]);
}

Append("Hello");
Append("World");
DeleteLast();
Console.WriteLine("当前文档: " + string.Join(" ", document));   // Hello

Undo();
Console.WriteLine("撤销一次: " + string.Join(" ", document));   // Hello World
Undo();
Console.WriteLine("撤销两次: " + string.Join(" ", document));   // Hello

if (history.Count > 0)
    Console.WriteLine("下一个将被撤销: " + history.Peek());       // 只看不弹`

const stackOutput = `$ dotnet run
当前文档: Hello
撤销一次: Hello World
撤销两次: Hello
下一个将被撤销: ADD:Hello`

const linkedListCode = `using System;
using System.Collections.Generic;

var playlist = new LinkedList<string>();
playlist.AddLast("Nocturne");
playlist.AddLast("Aurora");
playlist.AddLast("Cyberpunk");

// 找到指定节点，在它前面插入新节点（O(1) 改指针，无需搬移数组）
LinkedListNode<string>? aurora = playlist.Find("Aurora");
if (aurora is not null)
    playlist.AddBefore(aurora, "Boot");

Console.WriteLine("播放顺序: " + string.Join(" -> ", playlist));

// 已知节点引用：删除是 O(1)
LinkedListNode<string>? node = playlist.Find("Aurora");
if (node is not null)
    playlist.Remove(node);

Console.WriteLine("删除 Aurora 后: " + string.Join(" -> ", playlist));

// 通过 First / Last 和节点的 Next / Previous 访问双向链接
Console.WriteLine($"头: {playlist.First?.Value}, 尾: {playlist.Last?.Value}");
Console.WriteLine($"头节点的下一个: {playlist.First?.Next?.Value}");

// 注意：LinkedList<T> 不实现 IList<T>，没有索引器
// Console.WriteLine(playlist[0]);   // ❌ 编译错误 CS0021`

const linkedListOutput = `$ dotnet run
播放顺序: Nocturne -> Boot -> Aurora -> Cyberpunk
删除 Aurora 后: Nocturne -> Boot -> Cyberpunk
头: Nocturne, 尾: Cyberpunk
头节点的下一个: Boot`

const priorityQueueCode = `using System;
using System.Collections.Generic;

// 默认最小堆：优先级数值越小越先出队
var pq = new PriorityQueue<string, int>();
pq.Enqueue("普通查询", 5);
pq.Enqueue("支付回调", 1);
pq.Enqueue("健康检查", 3);
pq.Enqueue("紧急告警", 0);

Console.WriteLine($"Count = {pq.Count}");
Console.WriteLine($"Peek 堆顶: {pq.Peek()}");   // O(1) 查看最高优先级

while (pq.TryDequeue(out string? task, out int priority))
{
    Console.WriteLine($"[优先级 {priority}] {task}");
}

// 想要「数值大的先出」：传自定义比较器，把比较方向反过来
var maxHeap = new PriorityQueue<string, int>(
    Comparer<int>.Create((a, b) => b.CompareTo(a)));

maxHeap.Enqueue("低", 1);
maxHeap.Enqueue("高", 10);
maxHeap.Enqueue("中", 5);

while (maxHeap.TryDequeue(out string? item, out int p))
    Console.WriteLine($"{item}({p})");`

const priorityQueueOutput = `$ dotnet run
Count = 4
Peek 堆顶: 紧急告警
[优先级 0] 紧急告警
[优先级 1] 支付回调
[优先级 3] 健康检查
[优先级 5] 普通查询
高(10)
中(5)
低(1)`

const graphCode = `using System;
using System.Collections.Generic;

// 邻接表：记录每个节点能直接到达的邻居
var graph = new Dictionary<string, string[]>
{
    ["A"] = new[] { "B", "C" },
    ["B"] = new[] { "D", "E" },
    ["C"] = new[] { "F" },
    ["D"] = new[] { "G" },
    ["E"] = Array.Empty<string>(),
    ["F"] = new[] { "G" },
    ["G"] = Array.Empty<string>(),
};

// ===== BFS：队列 FIFO，一层一层向外扩散 =====
var bfsOrder = new List<string>();
var visited = new HashSet<string> { "A" };
var queue = new Queue<string>();
queue.Enqueue("A");

while (queue.Count > 0)
{
    string cur = queue.Dequeue();
    bfsOrder.Add(cur);
    foreach (string next in graph[cur])
    {
        if (visited.Add(next))   // 首次访问才入队，避免重复和死循环
            queue.Enqueue(next);
    }
}
Console.WriteLine("BFS: " + string.Join(" ", bfsOrder));

// ===== DFS：栈 LIFO，一条路走到底再回溯 =====
var dfsOrder = new List<string>();
var seen = new HashSet<string> { "A" };
var stack = new Stack<string>();
stack.Push("A");

while (stack.Count > 0)
{
    string cur = stack.Pop();
    dfsOrder.Add(cur);
    foreach (string next in graph[cur])
    {
        if (seen.Add(next))
            stack.Push(next);
    }
}
Console.WriteLine("DFS: " + string.Join(" ", dfsOrder));

// 验证：在无权图中，BFS 首次到达某节点时的层数就是最短距离
Console.WriteLine($"BFS 中 G 的位置: {bfsOrder.IndexOf("G") + 1}（第 7 个访问，距离 A 为 3）");`

const graphOutput = `$ dotnet run
BFS: A B C D E F G
DFS: A C F G B E D
BFS 中 G 的位置: 7（第 7 个访问，距离 A 为 3）`

const concurrentCode = `using System;
using System.Collections.Concurrent;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

var queue = new ConcurrentQueue<int>();
int totalProcessed = 0;

// 生产者：多个线程并行入队 300 个任务
Parallel.For(0, 300, i => queue.Enqueue(i));

// 消费者：4 个线程并行出队，谁抢到算谁的
Task[] consumers = Enumerable.Range(0, 4).Select(_ => Task.Run(() =>
{
    while (queue.TryDequeue(out int item))
    {
        Interlocked.Increment(ref totalProcessed);   // 原子自增，避免竞态
        _ = item;
    }
})).ToArray();

Task.WaitAll(consumers);
Console.WriteLine($"处理总数: {totalProcessed}，剩余: {queue.Count}");`

const concurrentOutput = `$ dotnet run
处理总数: 300，剩余: 0`

const errorCode = `using System;
using System.Collections.Generic;

// ❌ 对空队列直接 Dequeue / Peek：抛 InvalidOperationException
var q = new Queue<string>();
// q.Dequeue();   // 运行时异常：Queue empty.

// ✅ 方式一：先判断 Count
if (q.Count > 0)
    Console.WriteLine(q.Dequeue());

// ✅ 方式二：Try 系列，返回 bool 不抛异常
if (q.TryPeek(out string? head))
    Console.WriteLine("队首: " + head);
else
    Console.WriteLine("队列为空");

// ❌ 用 Stack 做 FIFO 队列：顺序会反过来
var wrong = new Stack<int>();
wrong.Push(1);
wrong.Push(2);
wrong.Push(3);
Console.WriteLine("用 Stack 取: " + string.Join(",", wrong));   // 3,2,1

// ✅ 正确：FIFO 用 Queue
var right = new Queue<int>();
right.Enqueue(1);
right.Enqueue(2);
right.Enqueue(3);
Console.WriteLine("用 Queue 取: " + string.Join(",", right));   // 1,2,3

// ❌ LinkedList<T> 没有索引器
var list = new LinkedList<int>();
list.AddLast(10);
// list[0]   // 编译错误 CS0021：无法将带 [] 的索引应用于 LinkedList<int>
Console.WriteLine("LinkedList 第一个元素: " + list.First?.Value);`
</script>

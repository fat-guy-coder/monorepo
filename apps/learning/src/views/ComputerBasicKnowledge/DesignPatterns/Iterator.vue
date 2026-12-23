<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">迭代器模式 Iterator</h1>
          <p class="text-sm text-slate-500 mt-1">提供统一遍历接口，不暴露集合内部结构——同一套 next() 走遍数组、链表与树</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">行为型模式</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>迭代器模式</strong>提供一种方法<strong>顺序访问</strong>聚合对象中的各个元素，
          而又<strong>不暴露该对象的内部表示</strong>。它把「遍历逻辑」从「集合存储」里拆出来：
          集合只负责存数据，迭代器只负责记录当前位置和怎么走到下一个元素。
        </p>

        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🧭 迭代器结构草图" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">它解决的核心问题是<strong>「集合结构多种多样，但客户端只想逐个处理元素」</strong>：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>暴露内部结构</strong>：客户端若直接访问数组下标 / 链表 next 指针 / 树节点，集合一换实现，调用方全要改。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>遍历逻辑重复</strong>：每种数据结构都要写一套 for 循环，树还要自己维护栈或递归。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>难以多次遍历</strong>：遍历状态（走到哪了）如果塞在集合里，两个循环同时遍历就会互相干扰。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>扩展新遍历方式</strong>：正序、逆序、广度优先、过滤后遍历，希望不修改集合本体就能新增。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            你每天写的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">for (const item of list)</code> 就是迭代器模式：
            数组、<code class="bg-purple-100 px-1 rounded text-xs font-mono">Set</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">Map</code>、字符串、甚至自己写的类，
            只要实现了 <code class="bg-purple-100 px-1 rounded text-xs font-mono">[Symbol.iterator]()</code>，就能用同一套 <code class="bg-purple-100 px-1 rounded text-xs font-mono">for...of</code> 遍历。
            更典型的是生成器函数 <code class="bg-purple-100 px-1 rounded text-xs font-mono">function*</code>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">yield</code> 一次产出一个值，调用方完全不用知道内部是数组还是递归树。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里最常见的迭代器是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">for range</code>（slice / map / channel），
            以及把结果通过 channel 吐出的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func walk() &lt;-chan T</code>：调用方只管 <code class="bg-teal-100 px-1 rounded text-xs font-mono">for v := range ch</code>，
            不需要知道数据来自切片、数据库游标还是二叉树。Go 1.23 起还有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">iter.Seq[T]</code>，
            用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">yield</code> 回调实现零 goroutine 开销的惰性遍历。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            看电视换台：你手里只有一个遥控器（迭代器），按「下一个」就能换到下一个频道，
            不需要知道信号是来自卫星、有线还是网络机顶盒（内部结构）。
            而且家里每个人各自拿一个遥控器（多个迭代器），可以从不同频道开始看，互不影响。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>迭代器模式的关键词是<strong>「解耦」</strong>与<strong>「状态」</strong>：
            集合负责数据，迭代器负责「当前走到哪」的状态。把状态从集合里抽出来放到独立迭代器对象中，
            就天然支持「同一个集合同时被多个游标遍历」。</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：集合与游标各司其职
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          经典迭代器模式包含四个角色：<strong>聚合对象</strong>负责存储并提供创建迭代器的方法，
          <strong>迭代器</strong>负责记录当前位置并提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasNext()</code>，
          <strong>具体实现</strong>分别落地数据结构和遍历算法。客户端只面对两个抽象接口。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">Iterator（迭代器接口）</td>
                <td class="px-4 py-2 border border-slate-200">定义统一遍历协议</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">hasNext()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">next()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">reset()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IIterator&lt;T&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">ConcreteIterator（具体迭代器）</td>
                <td class="px-4 py-2 border border-slate-200">记录游标位置，决定下一个元素是谁</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">index++</code> / 树用栈 / 链表用指针</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PlaylistIterator</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">Aggregate（聚合接口）</td>
                <td class="px-4 py-2 border border-slate-200">定义集合的统一入口，对外隐藏存储</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">createIterator()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IIterable&lt;T&gt;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">ConcreteAggregate（具体聚合）</td>
                <td class="px-4 py-2 border border-slate-200">内部用数组 / 链表 / 树 / 哈希表存数据</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">add()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">size()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Playlist</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">SkillTree</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">Client（客户端）</td>
                <td class="px-4 py-2 border border-slate-200">只依赖 Iterator / Aggregate 接口</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">while (it.hasNext()) it.next()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">for...of</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">foreach</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">一次遍历的完整流程</h3>
        <ol class="space-y-2 mb-4 text-sm">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600">客户端调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">aggregate.createIterator()</code>，得到一个全新的迭代器（游标在起点）。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600">循环检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasNext()</code>（或 JS 协议里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">done</code>），为 <code>false</code> 时结束。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600">调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code>，具体迭代器按自己的规则取出下一个元素并推进游标。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600">客户端处理元素；集合内部是数组、链表还是树，客户端毫不知情。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600">需要重新遍历时，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reset()</code> 或再创建新迭代器；多个迭代器互不干扰。</div></li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：遍历过程中不要随意修改集合结构</strong><br/>
            一边 <code class="bg-amber-100 px-1 rounded text-xs font-mono">next()</code> 一边 <code class="bg-amber-100 px-1 rounded text-xs font-mono">add()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">remove()</code>，数组长度变了、链表指针断了，
            游标位置就可能错乱。Java 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ConcurrentModificationException</code>、
            C# 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InvalidOperationException</code> 都是在拦这件事。
            需要边遍历边改时：先收集到临时列表，或者用明确的「只读快照迭代器」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>每次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">createIterator()</code> 都返回一个<strong>全新的迭代器实例</strong>，
            游标状态存在迭代器对象里而不是集合里。这是「同一集合可并行多处遍历」的前提，也避免了嵌套遍历时状态互相踩踏。</p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          迭代器最强烈的信号是：<strong>「集合的内部结构会变 / 有多种，但外部希望用同一套方式逐个处理元素」</strong>。
          当数据结构不是简单数组（树、图、链表、分页游标）时，它的价值尤其明显。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-5">
          <div class="bg-purple-50 border border-purple-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-purple-800 mb-1">🖥️ 前端：for...of 与生成器</p>
            <p class="text-xs text-purple-700 leading-relaxed">自定义集合（如 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Range</code>、链表、树、虚拟列表）实现 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Symbol.iterator</code> 或生成器 <code class="bg-purple-100 px-1 rounded text-xs font-mono">*[Symbol.iterator]()</code>，即可接入 <code class="bg-purple-100 px-1 rounded text-xs font-mono">for...of</code>、展开运算符、<code class="bg-purple-100 px-1 rounded text-xs font-mono">Array.from</code>。异步数据流用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">for await...of</code> 顺序消费分页接口 / 流。</p>
          </div>
          <div class="bg-teal-50 border border-teal-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-teal-800 mb-1">⚙️ 后端·Go：channel 与 iter.Seq</p>
            <p class="text-xs text-teal-700 leading-relaxed">把查询结果 / 树节点 / 文件行通过 channel 或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">iter.Seq[T]</code> 暴露给上层，隐藏底层是 slice、SQL 游标还是 Redis SCAN。<strong>惰性遍历</strong>让调用方可以边读边处理，不必一次性把所有数据加载进内存；提前结束遍历时通过 context 取消。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🎮 游戏 Godot+C#：背包 / 技能树 / 关卡列表</p>
            <p class="text-xs text-emerald-700 leading-relaxed">背包内部可能是 Dictionary（槽位 → 物品），对外实现 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">IEnumerable&lt;Item&gt;</code>，UI 层只管 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">foreach</code>；技能树用栈/队列迭代器提供前序、层序两种遍历；关卡列表、成就列表、Buff 列表同理，客户端代码与存储容器彻底解耦。</p>
          </div>
          <div class="bg-orange-50 border border-orange-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-orange-800 mb-1">🧰 日常工程：文件系统 / 分页 / 数据管道</p>
            <p class="text-xs text-orange-700 leading-relaxed">递归遍历目录（深度优先）、按游标分页拉取大数据集（每次拿一页、返回 nextCursor）、数据库结果集逐行读取、ETL 流式转换——这些场景里「遍历状态」比「数据本身」更复杂，抽象成迭代器后上层只写一个循环。</p>
          </div>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">何时用 / 何时别用 / 常见误用</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">🚫 何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">⚠️ 常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">前端</td>
                <td class="px-4 py-2 border border-slate-200">自定义结构要接入 <code class="bg-slate-100 px-1 rounded text-xs font-mono">for...of</code>；异步分页 / 流式数据</td>
                <td class="px-4 py-2 border border-slate-200">只是普通数组遍历，直接用内建方法即可</td>
                <td class="px-4 py-2 border border-slate-200">生成器里忘记处理提前 <code class="bg-slate-100 px-1 rounded text-xs font-mono">break</code> 的清理（<code class="bg-slate-100 px-1 rounded text-xs font-mono">try/finally</code>）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">后端·Go</td>
                <td class="px-4 py-2 border border-slate-200">大数据集流式处理、数据库游标、语义上「逐个产出」</td>
                <td class="px-4 py-2 border border-slate-200">数据量很小且已在内存 slice 里，直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">for range</code> 更简单</td>
                <td class="px-4 py-2 border border-slate-200">channel 迭代器提前 return 不取消上游，导致 goroutine 泄漏</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">游戏 Godot+C#</td>
                <td class="px-4 py-2 border border-slate-200">背包 / 技能树 / 任务列表对外只读遍历，隐藏内部容器</td>
                <td class="px-4 py-2 border border-slate-200">热路径每帧高频遍历且对象简单，手写 for 减少接口开销</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">foreach</code> 时删除/新增背包物品</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">日常工程</td>
                <td class="px-4 py-2 border border-slate-200">目录树遍历、分页 API、流式 ETL</td>
                <td class="px-4 py-2 border border-slate-200">一次性拉全量更省事的脚本</td>
                <td class="px-4 py-2 border border-slate-200">迭代器里混入业务副作用（发请求/改全局状态）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">与直接循环、forEach 回调、策略模式的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">客户端依赖什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">遍历状态存哪</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能否多次 / 并行遍历</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">直接 for 下标</td>
                <td class="px-4 py-2 border border-slate-200">集合的内部结构（数组/长度/下标）</td>
                <td class="px-4 py-2 border border-slate-200">调用处的局部变量 i</td>
                <td class="px-4 py-2 border border-slate-200">可以，但集合换结构就要改代码</td>
                <td class="px-4 py-2 border border-slate-200">简单数组、性能极致要求的内部代码</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">forEach 回调</td>
                <td class="px-4 py-2 border border-slate-200">集合必须提供 forEach 方法</td>
                <td class="px-4 py-2 border border-slate-200">集合内部实现持有</td>
                <td class="px-4 py-2 border border-slate-200">通常不能中途 break（除 some/every/find）</td>
                <td class="px-4 py-2 border border-slate-200">遍历完就结束、不关心遍历过程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">迭代器模式</td>
                <td class="px-4 py-2 border border-slate-200">抽象 Iterator / Aggregate 接口</td>
                <td class="px-4 py-2 border border-slate-200">独立迭代器对象，可按需创建多个</td>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">支持多次、并行、惰性、提前停止</td>
                <td class="px-4 py-2 border border-slate-200">结构多样、遍历方式多样、需隐藏内部</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">策略模式 Strategy</td>
                <td class="px-4 py-2 border border-slate-200">一个算法接口</td>
                <td class="px-4 py-2 border border-slate-200">策略对象通常无状态</td>
                <td class="px-4 py-2 border border-slate-200">取决于策略实现</td>
                <td class="px-4 py-2 border border-slate-200">整个算法可替换（如排序/计费），不是「逐个取出元素」</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：遍历算法本身就是策略时，可组合使用</strong><br/>
            例如「树的遍历顺序」是可替换的算法（前序 / 中序 / 层序），可以用策略模式封装遍历算法，
            再通过迭代器模式把结果「逐个产出」。两者不冲突：迭代器管「接口与状态」，策略管「算法怎么走」。
            但别为了一个简单数组硬造 Iterator + Aggregate 两套接口，那属于过度设计。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断要不要自研迭代器，问三个问题：
            ① 结构是否会在未来替换（数组 ↔ 链表 ↔ 树）？② 是否需要多种遍历顺序？③ 是否需要惰性/分页/提前停止？
            任何一个回答「是」，就值得抽出统一迭代器接口。</p>
        </aside>
      </section>

      <!-- 4. 动画演示一 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          动画演示一：统一游标遍历（数组 / 链表 / 树）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          客户端只调用同一套 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasNext()</code>。
          点击 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> 或「自动遍历」，游标箭头会滑向下一个位置，已遍历元素变色，
          右上方实时显示 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">index</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasNext</code> 和返回值。
          切换数组 / 链表 / 树后，<strong>内部存储完全不同，但游标行为完全一致</strong>。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-4">
          <button @click="switchShape('array')" :class="shape === 'array' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">数组</button>
          <button @click="switchShape('linked')" :class="shape === 'linked' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">链表</button>
          <button @click="switchShape('tree')" :class="shape === 'tree' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">树</button>
          <span class="bg-slate-100 text-slate-600 px-2 py-1 rounded-full text-xs font-mono">index: {{ cursor }}</span>
          <span :class="hasNext ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'" class="px-2 py-1 rounded-full text-xs font-mono">hasNext: {{ hasNext }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full text-xs font-mono">返回值: {{ lastValue ?? '—' }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button @click="playIter" class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150">▶ 自动遍历</button>
          <button @click="nextIter" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">next()</button>
          <button @click="resetIter" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">↺ 重置</button>
          <span :class="iterAuto ? 'bg-emerald-50 text-emerald-700' : 'bg-slate-100 text-slate-500'" class="px-2 py-1 rounded-full text-xs font-mono self-center">{{ iterAuto ? '▶ 自动播放中' : hasNext ? '⏸ 等待调用' : '✓ 遍历结束' }}</span>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <p class="text-xs font-semibold text-slate-500 mb-1">集合形态：{{ shapeDef.label }} · {{ shapeDef.note }}</p>
          <div class="relative pt-9 pb-1">
            <!-- 游标箭头 -->
            <div class="absolute top-0 h-8 transition-all duration-500" :style="{ left: cursorLeft }">
              <div class="-translate-x-1/2 flex flex-col items-center">
                <span class="text-[10px] font-bold text-cyan-700 bg-cyan-100 px-1.5 py-0.5 rounded-full whitespace-nowrap">{{ hasNext ? 'cursor (next)' : 'cursor (end)' }}</span>
                <span class="text-cyan-600 text-sm leading-none">⬇</span>
              </div>
            </div>
            <div class="grid" :style="{ gridTemplateColumns: 'repeat(' + items.length + ', minmax(0, 1fr))' }">
              <div v-for="(item, i) in items" :key="item + i" class="px-1">
                <div
                  :class="[
                    'h-16 rounded-xl border-2 flex flex-col items-center justify-center transition-all duration-500',
                    i === cursor - 1
                      ? 'border-cyan-500 bg-cyan-50 shadow-md scale-105 text-cyan-800'
                      : i < cursor
                        ? 'border-emerald-300 bg-emerald-50 text-emerald-700'
                        : 'border-slate-200 bg-slate-50 text-slate-500'
                  ]"
                >
                  <span class="text-[10px] font-mono opacity-60">[{{ i }}]</span>
                  <span class="text-sm font-semibold">{{ item }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs mb-3">
          <p class="text-slate-400 mb-1">// 客户端代码（无论哪种集合形态都不变）</p>
          <p class="text-slate-300">const iter = bag.createIterator();</p>
          <p class="text-slate-300">while (iter.hasNext()) &#123;&#123; consume(iter.next()); &#125;&#125;</p>
          <p class="text-cyan-300 mt-2">{{ iterMsg }}</p>
        </div>

        <div class="rounded-xl bg-white border border-dashed border-slate-300 p-3 text-xs text-slate-500 mb-2">
          <p class="font-semibold text-slate-600 mb-1">🔒 内部存储（客户端不可见）</p>
          <p class="font-mono whitespace-pre-line leading-relaxed">{{ shapeDef.preview }}</p>
        </div>

        <p class="text-xs text-slate-500 leading-relaxed">
          观察要点：切换形态时「内部预览」从数组变成箭头链表、再变成缩进树，
          但上面的游标依然一格一格向右走，<strong>index / hasNext / 返回值</strong> 的含义完全一致。
          这就是迭代器封装内部结构、提供统一遍历接口的价值。
        </p>
      </section>

      <!-- 5. 动画演示二 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          动画演示二：多遍历器独立 + 内部实现切换
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个集合同时创建<strong>两个独立迭代器</strong>：青色游标 A 从头正向遍历，紫色游标 B 从尾反向遍历。
          两个游标各自拥有位置状态，互不干扰。你还可以切换集合的内部实现（数组 ↔ 链表），
          客户端使用的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for...of</code> 调用完全不变。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-4">
          <span class="bg-slate-100 text-slate-600 px-2 py-1 rounded-full text-xs font-mono">内部实现: {{ impl === 'array' ? '数组' : '链表' }}</span>
          <button @click="setImpl('array')" :class="impl === 'array' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">切到数组</button>
          <button @click="setImpl('linked')" :class="impl === 'linked' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">切到链表</button>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full text-xs font-mono">A: index={{ aIdx }} hasNext={{ hasA }}</span>
          <span class="bg-purple-50 text-purple-700 px-2 py-1 rounded-full text-xs font-mono">B: index={{ bIdx }} hasNext={{ hasB }}</span>
          <span :class="dualAuto ? 'bg-emerald-50 text-emerald-700' : 'bg-slate-100 text-slate-500'" class="px-2 py-1 rounded-full text-xs font-mono">{{ dualAuto ? '▶ 双游标运行中' : (!hasA && !hasB ? '✓ 两个游标都结束' : '⏸ 等待调用') }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button @click="nextA" class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150">A.next()</button>
          <button @click="nextB" class="px-4 py-2 rounded-lg bg-purple-600 text-white text-sm font-medium active:scale-95 transition-all duration-150">B.next()</button>
          <button @click="nextBoth" class="px-4 py-2 rounded-lg bg-slate-700 text-white text-sm font-medium active:scale-95 transition-all duration-150">两者都 next</button>
          <button @click="playDual" class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150">▶ 自动双遍历</button>
          <button @click="resetDual" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <p class="text-xs font-semibold text-slate-500 mb-1">A（青色 · 正向）从 0 开始，B（紫色 · 反向）从末尾开始，两者只共享同一份数据</p>
          <div class="relative pt-9 pb-9">
            <!-- A 游标（顶部） -->
            <div class="absolute top-0 h-8 transition-all duration-500" :style="{ left: aArrowLeft }">
              <div class="-translate-x-1/2 flex flex-col items-center">
                <span class="text-[10px] font-bold text-cyan-700 bg-cyan-100 px-1.5 py-0.5 rounded-full whitespace-nowrap">A · {{ hasA ? '下一个' : '已结束' }}</span>
                <span class="text-cyan-600 text-sm leading-none">⬇</span>
              </div>
            </div>
            <!-- B 游标（底部） -->
            <div class="absolute bottom-0 h-8 transition-all duration-500" :style="{ left: bArrowLeft }">
              <div class="-translate-x-1/2 flex flex-col items-center">
                <span class="text-purple-600 text-sm leading-none">⬆</span>
                <span class="text-[10px] font-bold text-purple-700 bg-purple-100 px-1.5 py-0.5 rounded-full whitespace-nowrap">B · {{ hasB ? '下一个' : '已结束' }}</span>
              </div>
            </div>
            <div class="grid" :style="{ gridTemplateColumns: 'repeat(' + dualItems.length + ', minmax(0, 1fr))' }">
              <div v-for="(item, i) in dualItems" :key="item + i" class="px-1">
                <div :class="['h-16 rounded-xl border-2 flex flex-col items-center justify-center transition-all duration-500', dualCellClass(i)]">
                  <span class="text-[10px] font-mono opacity-60">[{{ i }}]</span>
                  <span class="text-sm font-semibold">{{ item }}</span>
                </div>
              </div>
            </div>
          </div>
          <div class="flex flex-wrap gap-3 text-[11px] text-slate-500 mt-2">
            <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-cyan-100 border border-cyan-400 inline-block"></span>A 刚访问 / 已访问</span>
            <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-purple-100 border border-purple-400 inline-block"></span>B 刚访问 / 已访问</span>
            <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded bg-fuchsia-100 border border-fuchsia-400 inline-block"></span>两者都访问过</span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
          <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs">
            <p class="text-slate-400 mb-1">// 客户端调用（内部实现怎么换都不变）</p>
            <p class="text-slate-300">for (const item of inventory) &#123;&#123;</p>
            <p class="text-slate-300">&nbsp;&nbsp;console.log(item);</p>
            <p class="text-slate-300">&#125;&#125;</p>
            <p class="text-cyan-300 mt-2">A 返回值: {{ aIdx >= 0 ? dualItems[aIdx] : '—' }} · B 返回值: {{ bIdx < dualItems.length ? dualItems[bIdx] : '—' }}</p>
          </div>
          <div class="rounded-xl bg-white border border-dashed border-slate-300 p-3 text-xs text-slate-500">
            <p class="font-semibold text-slate-600 mb-1">🔒 内部存储（{{ impl === 'array' ? '数组' : '链表' }}）</p>
            <p v-if="impl === 'array'" class="font-mono whitespace-pre-line leading-relaxed">items: string[] = ["木剑", "皮甲", "药水", "钥匙", "卷轴"]
下标 0..4，O(1) 随机访问</p>
            <p v-else class="font-mono whitespace-pre-line leading-relaxed">head → [木剑 | next] → [皮甲 | next] → [药水 | next] → [钥匙 | next] → [卷轴 | null]
只能顺着 next 指针逐个走，但 for...of 照样能遍历</p>
          </div>
        </div>

        <p class="text-xs text-slate-500 leading-relaxed">
          观察要点：A 从左边出发、B 从右边出发，各自高亮各自的进度，互不覆盖；
          已经都被访问的格子变成粉紫色。切换数组/链表只改变「内部存储」面板，
          上面的遍历状态与客户端代码完全不受影响——客户端永远只依赖抽象接口。
        </p>
      </section>

      <!-- 6. 实现代码 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：经典接口与 JS 原生协议
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">1）经典 GoF 写法：Iterator + Aggregate</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先手动实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IIterator&lt;T&gt;</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IIterable&lt;T&gt;</code>，
          一个歌单集合同时提供正序和逆序两种迭代器，内部数组完全不暴露给客户端。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="iteratorClassicCode" title="PlaylistIterator.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="iteratorClassicOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>抽象接口只暴露必要方法</strong>：客户端只看到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasNext / next</code>，不需要知道歌单里是数组还是链表。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同一集合提供不同迭代器</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createIterator()</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createReverseIterator()</code> 各自维护状态，新增遍历方式不用改集合的存储逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每次创建新实例</strong>：两个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">while</code> 循环即使嵌套或并行，游标也互不影响。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2）现代 TS：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Symbol.iterator</code> 与生成器</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 JS/TS 里不必每次都手写状态类：实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Symbol.iterator]()</code> 方法返回一个迭代器，
          或用生成器函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*[Symbol.iterator]()</code> 配合 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">yield</code>。
          这样自定义集合就自动支持 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for...of</code>、展开运算符与解构。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="iteratorProtocolCode" title="SymbolIterator.ts" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 原生迭代器协议只要求 <code class="bg-purple-100 px-1 rounded text-xs font-mono">next()</code> 返回
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ done: boolean, value: T }</code>。
            生成器函数会自动替你生成这个状态机：每次 <code class="bg-purple-100 px-1 rounded text-xs font-mono">yield</code> 暂停并记住局部变量，
            下次 <code class="bg-purple-100 px-1 rounded text-xs font-mono">next()</code> 从暂停处继续。
            这比手写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">index++</code> 更不容易写错，尤其适合树和链表的递归遍历。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在 TypeScript 里，让集合实现 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Iterable&lt;T&gt;</code> 接口，
            并用生成器写 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">*[Symbol.iterator]()</code>。这样 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">for...of</code>、
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[...list]</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Array.from(list)</code> 都能直接工作，
            也方便与 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">map / filter</code> 等生态互操作。需要多种顺序时，再额外提供 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">reverse()</code> 等返回生成器的方法。</p>
        </aside>
      </section>

      <!-- 7. 实战：树 / 分页 / Go / 游戏 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：技能树 / 分页迭代 / Go / Godot 背包
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">1）树结构迭代器：游戏技能树前序遍历</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          树的节点分散在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">children</code> 数组里，客户端不该自己维护递归栈。
          迭代器内部用一个栈记录待访问节点，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> 每次弹出一个节点并把子节点逆序压栈，实现深度优先前序遍历。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="iteratorTreeCode" title="SkillTreeIterator.ts" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2）异步分页迭代器：把分页 API 藏进 for await...of</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端接口每页最多返回 100 条并附带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">nextCursor</code>。
          用异步生成器把「翻页」细节封装起来，客户端只需一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for await...of</code>，
          完全不用关心游标参数和何时停止。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="iteratorAsyncCode" title="PagedIterator.ts" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">3）后端·Go：channel 迭代与迭代器抽象</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 没有类和继承，但迭代器的本质「逐个产出 + 隐藏来源」完全可以靠 channel 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">iter.Seq</code> 表达。
          下面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Iter()</code> 返回只读 channel，客户端只做 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for v := range</code>。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goIteratorCode" title="inventory.go" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这里有两种实现思路：<strong>channel 版本</strong>背后起一个 goroutine，适合数据源本身是异步/流式的（消息队列、数据库游标、网络流），
            但调用方如果<strong>提前 break</strong> 必须配合 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context</code> 或 done channel 让上游退出，否则 goroutine 会阻塞在发送上造成泄漏；
            <strong>Go 1.23 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">iter.Seq[T]</code></strong> 用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">yield</code> 回调实现同步惰性遍历，没有额外 goroutine，
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">for v := range seq</code> 提前 break 会自然通知 <code class="bg-teal-100 px-1 rounded text-xs font-mono">yield</code> 返回 false，现代 Go 项目优先用它。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">4）游戏 Godot+C#：背包迭代器（隐藏 Dictionary）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          背包通常用「槽位 ID → 物品」的字典存储，但 UI 只想按顺序展示所有物品。
          让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Inventory</code> 实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IEnumerable&lt;Item&gt;</code>，
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">yield return</code> 暴露遍历，集合内部换成数组或链表时，UI 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">foreach</code> 无需修改。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotInventoryCode" title="Inventory.cs（Godot 4 .NET）" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            背包迭代器像图书馆的「索书号目录系统」：书架上的书按什么规则摆放（字典、链表、树）是馆内的事，
            读者只需要按「下一本」依次拿到书。目录系统还能提供「按借阅量排序」这种另一种遍历方式，
            而不必重排整个书库。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 里遍历时别改集合</strong><br/>
            在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">foreach (var item in bag)</code> 里直接调用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">bag.Add()</code> 或从 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_slots</code> 删除元素，
            会触发 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InvalidOperationException</code> 或跳过物品。
            销毁 / 使用物品时先收集到临时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List&lt;Item&gt;</code>，循环结束后再统一修改。</p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与反模式
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把游标状态存在集合里</strong>：同一个集合只能有一个「当前位置」，嵌套遍历或两个循环同时跑时状态互相污染。游标必须放在独立迭代器实例中。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>遍历时修改集合结构</strong>：一边 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> 一边删元素，数组下标错位、链表断链、Dictionary 版本检查抛异常。先收集再修改。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> 越过末尾不报错</strong>：有的实现返回最后一个元素、有的返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">undefined</code> 导致死循环。明确约定：越界返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code>（或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ done: true }</code>）并保证 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasNext()</code> 准确。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忘记 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reset()</code> 或重新创建</strong>：逆序迭代器的游标在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">length - 1</code>，复用同一实例直接再遍历会从末尾开始甚至越界。约定每次遍历都 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createIterator()</code> 获取新实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>迭代器里塞业务逻辑</strong>：迭代器只负责「按顺序给出元素」。如果在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">next()</code> 里发请求、改全局状态、弹 UI，会把遍历变成难以测试的副作用容器。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>普通数组也硬套两套接口</strong>：TypeScript 项目里若集合就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">T[]</code>，直接用内建迭代即可；加一层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Iterator</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Aggregate</code> 只会增加样板代码。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Go 的 channel 迭代器可能泄漏 goroutine</strong><br/>
            若 <code class="bg-amber-100 px-1 rounded text-xs font-mono">for range</code> 中途 <code class="bg-amber-100 px-1 rounded text-xs font-mono">break</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">return</code>，生产者 goroutine 可能永远卡在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">out &lt;- item</code>。
            正确做法是传入 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ctx context.Context</code>，在发送和循环里用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">select</code> 监听 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ctx.Done()</code>；
            或者直接用 Go 1.23 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">iter.Seq</code> 避开并发。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：生成器提前结束时不会自动跑完</strong><br/>
            生成器里若打开了文件、数据库连接或锁，调用方 <code class="bg-amber-100 px-1 rounded text-xs font-mono">break</code> 后生成器停在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">yield</code> 处，
            后续清理代码不会执行。把清理放进 <code class="bg-amber-100 px-1 rounded text-xs font-mono">try { ... } finally { 释放资源 }</code>，
            这样生成器被 <code class="bg-amber-100 px-1 rounded text-xs font-mono">return()</code> 或垃圾回收时也会执行 finally。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>定义一个清晰的一致性契约：<code class="bg-blue-100 px-1 rounded text-xs font-mono">next()</code> 返回当前元素并推进游标；
            遍历完成后再调 <code class="bg-blue-100 px-1 rounded text-xs font-mono">next()</code> 返回 <code class="bg-blue-100 px-1 rounded text-xs font-mono">null</code>（或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">{ done: true, value: undefined }</code>），且之后保持完成状态。
            客户端只需按 <code class="bg-blue-100 px-1 rounded text-xs font-mono">while (hasNext())</code> 使用，不用猜边界行为。</p>
        </aside>
      </section>

      <!-- 9. 最佳实践与相关模式 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          最佳实践与相关模式
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">六条落地准则</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-5 text-xs">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">1. 优先使用语言内置迭代</p><p class="text-slate-600 leading-relaxed">JS 用 <code class="bg-slate-100 px-1 rounded font-mono">Symbol.iterator</code> / 生成器，C# 用 <code class="bg-slate-100 px-1 rounded font-mono">IEnumerable</code> + <code class="bg-slate-100 px-1 rounded font-mono">yield return</code>，Go 用 <code class="bg-slate-100 px-1 rounded font-mono">iter.Seq</code>，生态兼容性最好。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">2. 集合实现可迭代接口</p><p class="text-slate-600 leading-relaxed">让集合实现 <code class="bg-slate-100 px-1 rounded font-mono">Iterable&lt;T&gt;</code> / <code class="bg-slate-100 px-1 rounded font-mono">IEnumerable&lt;T&gt;</code>，把「可遍历」变成类型系统能检查的能力。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">3. 提供多种遍历器</p><p class="text-slate-600 leading-relaxed">正序、逆序、过滤、DFS/BFS 分别做成独立方法或迭代器类，遍历算法不污染集合存储。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">4. 检测并发修改</p><p class="text-slate-600 leading-relaxed">需要时给集合加版本号 <code class="bg-slate-100 px-1 rounded font-mono">modCount</code>，迭代器发现版本变化就抛错，避免静默错乱。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">5. 惰性求值与提前停止</p><p class="text-slate-600 leading-relaxed">生成器 / <code class="bg-slate-100 px-1 rounded font-mono">yield</code> 按需产出，不一次性构造大数组；提前停止时确保资源释放（try/finally）。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">6. 组合迭代器</p><p class="text-slate-600 leading-relaxed">把多个迭代器串联（先遍历背包再遍历仓库）、扁平化嵌套集合时，可以组合而非修改原有迭代器。</p></div>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">常见变体与相关模式</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式 / 变体</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关系</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">组合模式 Composite</td>
                <td class="px-4 py-2 border border-slate-200">迭代器常遍历组合树</td>
                <td class="px-4 py-2 border border-slate-200">遍历 UI 节点树 / 技能树 / 文件目录</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">工厂方法 + 迭代器</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">createIterator()</code> 本身是工厂方法</td>
                <td class="px-4 py-2 border border-slate-200">集合子类决定返回哪种具体迭代器</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">策略 + 迭代器</td>
                <td class="px-4 py-2 border border-slate-200">策略决定遍历顺序，迭代器暴露逐个元素</td>
                <td class="px-4 py-2 border border-slate-200">DFS / BFS / 逆序可配置切换</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">访问者 Visitor</td>
                <td class="px-4 py-2 border border-slate-200">迭代器负责走，访问者负责对每个元素做操作</td>
                <td class="px-4 py-2 border border-slate-200">遍历 AST 做类型检查 / 代码生成</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">异步迭代器 AsyncIterator</td>
                <td class="px-4 py-2 border border-slate-200">把 <code class="bg-slate-100 px-1 rounded text-xs font-mono">next()</code> 变成 Promise</td>
                <td class="px-4 py-2 border border-slate-200">分页接口、流式响应、逐行读大文件</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在集合的公开 API 设计上，优先暴露「可迭代接口」而不是「内部容器字段」。
            一旦客户端能访问 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">collection.items</code>，它就会依赖数组方法、下标和长度，
            你以后把内部换成树或数据库游标时，所有调用方都得改。用迭代器当边界，内部演进才能自由。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把迭代器记成「<strong>遥控器模型</strong>」：集合是电视台（内容 + 内部传输方式），迭代器是你手里的遥控器（当前频道 + 下一个键）。
            每个遥控器各自记着自己的频道，所以客厅和卧室可以同时看不同频道；
            电视台从有线换成网络直播，遥控器按键（<code class="bg-purple-100 px-1 rounded text-xs font-mono">next()</code>）的用法依然不变。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：为集合提供统一遍历接口，把「游标状态」从集合剥离到迭代器对象，隐藏内部存储结构。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个角色</strong>：Iterator / ConcreteIterator（状态与下一步）/ Aggregate / ConcreteAggregate（数据与创建迭代器）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两大收益</strong>：客户端与内部结构解耦；同一集合可创建多个独立迭代器，多次、并行、惰性遍历互不干扰。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>现代写法</strong>：TS 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Symbol.iterator</code> / 生成器；C# 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IEnumerable</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">yield return</code>；Go 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">iter.Seq</code> / channel。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>避坑</strong>：游标状态别放集合里、遍历时别改结构、越界行为要一致、生成器清理放 finally、channel 迭代器要能取消。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇是<strong>组合模式</strong>：当集合变成「树」时，组合模式负责让「单个对象」和「对象容器」拥有同样的接口，
          而迭代器模式恰好负责把这个树结构一层层遍历出来——两者经常一起出现。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            回到 Go 后端：<code class="bg-teal-100 px-1 rounded text-xs font-mono">for v := range seq</code> 背后就是迭代器协议。
            写中台工具时，把「数据从哪来」（切片、数据库、RPC）藏进返回 <code class="bg-teal-100 px-1 rounded text-xs font-mono">iter.Seq</code> 的函数里，
            上层业务只写一个循环；将来数据源从内存切片换成 SQL 游标，只要迭代函数签名不变，调用方一行都不用改。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'TemplateMethod'" text="← 上一节：模板方法模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
        <Link :route="'Composite'" text="下一节：组合模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: "sec-1", name: "概念与问题" },
  { id: "sec-2", name: "结构与角色" },
  { id: "sec-3", name: "详细适用场景" },
  { id: "sec-4", name: "动画一：统一游标遍历" },
  { id: "sec-5", name: "动画二：多遍历器独立" },
  { id: "sec-6", name: "实现代码" },
  { id: "sec-7", name: "实战：树/分页/Go/游戏" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "最佳实践" },
  { id: "sec-10", name: "小结" },
]

const structureDiagram = `┌──────────────────────┐        ┌──────────────────────┐
│  Aggregate<T>         │        │  Iterator<T>          │
│  createIterator() ────┼───────▶│  hasNext(): boolean   │
└──────────△───────────┘        │  next(): T | null     │
           │                     │  reset(): void        │
┌──────────┴───────────┐        └──────────△───────────┘
│ ConcreteAggregate<T> │                   │
│ 内部：数组/链表/树     │        ┌──────────┴───────────┐
│ createIterator() ────┼───────▶│ ConcreteIterator<T>   │
└──────────────────────┘        │ 游标：index / 栈 / 指针│
                                └──────────────────────┘
客户端：while (it.hasNext()) { const x = it.next(); ... }
只依赖两个抽象接口，完全不知道集合内部长什么样`

const iteratorClassicCode = `// 迭代器接口：客户端只认识这三个方法
interface IIterator<T> {
  hasNext(): boolean;
  next(): T | null;
  reset(): void;
}

// 聚合接口：负责创建迭代器，不暴露内部存储
interface IIterable<T> {
  createIterator(): IIterator<T>;
}

class Playlist implements IIterable<string> {
  private songs: string[] = [];

  add(song: string): void { this.songs.push(song); }
  size(): number { return this.songs.length; }
  getAt(index: number): string { return this.songs[index]; }

  createIterator(): IIterator<string> {
    return new PlaylistIterator(this);
  }

  createReverseIterator(): IIterator<string> {
    return new ReversePlaylistIterator(this);
  }
}

class PlaylistIterator implements IIterator<string> {
  private index = 0;
  constructor(private playlist: Playlist) {}

  hasNext(): boolean {
    return this.index < this.playlist.size();
  }

  next(): string | null {
    if (!this.hasNext()) return null;
    return this.playlist.getAt(this.index++);
  }

  reset(): void { this.index = 0; }
}

class ReversePlaylistIterator implements IIterator<string> {
  private index: number;
  constructor(private playlist: Playlist) {
    this.index = playlist.size() - 1;
  }

  hasNext(): boolean { return this.index >= 0; }

  next(): string | null {
    if (!this.hasNext()) return null;
    return this.playlist.getAt(this.index--);
  }

  reset(): void {
    this.index = this.playlist.size() - 1;
  }
}

const playlist = new Playlist();
playlist.add("夜曲");
playlist.add("星尘");
playlist.add("远航");

const it = playlist.createIterator();
while (it.hasNext()) console.log("正序:", it.next());

const rev = playlist.createReverseIterator();
while (rev.hasNext()) console.log("逆序:", rev.next());`

const iteratorClassicOutput = `正序: 夜曲
正序: 星尘
正序: 远航
逆序: 远航
逆序: 星尘
逆序: 夜曲`

const iteratorProtocolCode = `// 1) 生成器实现 Symbol.iterator：Range
class Range {
  constructor(private start: number, private end: number) {}

  *[Symbol.iterator](): Generator<number> {
    for (let i = this.start; i <= this.end; i++) {
      yield i;
    }
  }
}

// 2) 链表：内部是节点指针，外部用 for...of 遍历
class ListNode<T> {
  constructor(public value: T, public next: ListNode<T> | null = null) {}
}

class LinkedList<T> implements Iterable<T> {
  private head: ListNode<T> | null = null;
  private count = 0;

  push(value: T): void {
    const node = new ListNode(value);
    if (!this.head) {
      this.head = node;
    } else {
      let cur = this.head;
      while (cur.next) cur = cur.next;
      cur.next = node;
    }
    this.count++;
  }

  get size(): number { return this.count; }

  *[Symbol.iterator](): Generator<T> {
    let cur = this.head;
    while (cur) {
      yield cur.value;
      cur = cur.next;
    }
  }

  // 同一个集合再提供一种遍历方式：反向
  *reverse(): Generator<T> {
    const values: T[] = [];
    let cur = this.head;
    while (cur) {
      values.push(cur.value);
      cur = cur.next;
    }
    for (let i = values.length - 1; i >= 0; i--) {
      yield values[i];
    }
  }
}

console.log([...new Range(1, 5)]); // [1, 2, 3, 4, 5]

const list = new LinkedList<string>();
list.push("A");
list.push("B");
list.push("C");
for (const item of list) {
  console.log("链表遍历:", item); // A B C
}
console.log([...list.reverse()]); // ["C", "B", "A"]`

const iteratorTreeCode = `// 技能树：用迭代器隐藏树结构，对外只暴露 DFS 前序顺序
class SkillNode {
  children: SkillNode[] = [];
  constructor(public name: string, public cost: number) {}

  add(child: SkillNode): SkillNode {
    this.children.push(child);
    return this;
  }
}

class PreorderIterator implements IIterator<SkillNode> {
  private stack: SkillNode[] = [];
  private root: SkillNode;

  constructor(root: SkillNode) {
    this.root = root;
    this.reset();
  }

  hasNext(): boolean {
    return this.stack.length > 0;
  }

  next(): SkillNode | null {
    if (this.stack.length === 0) return null;
    const node = this.stack.pop()!;
    // 逆序压栈，保证先访问第一个子节点
    for (let i = node.children.length - 1; i >= 0; i--) {
      this.stack.push(node.children[i]);
    }
    return node;
  }

  reset(): void {
    this.stack = [this.root];
  }
}

class SkillTree {
  constructor(private root: SkillNode) {}

  // 每次调用都返回全新的独立迭代器
  createPreorderIterator(): IIterator<SkillNode> {
    return new PreorderIterator(this.root);
  }
}

const root = new SkillNode("火焰掌握", 0)
  .add(new SkillNode("火球术", 5)
    .add(new SkillNode("连珠火球", 10))
    .add(new SkillNode("灼烧", 8)))
  .add(new SkillNode("冰霜掌握", 0)
    .add(new SkillNode("冰锥", 6)));

const tree = new SkillTree(root);
const iter = tree.createPreorderIterator();
while (iter.hasNext()) {
  const node = iter.next()!;
  console.log("技能:", node.name, "消耗:", node.cost);
}`

const iteratorAsyncCode = `// 分页拉取 + for await...of：把游标细节藏进异步生成器
interface User {
  id: number;
  name: string;
}

interface Page {
  items: User[];
  nextCursor: string | null;
}

declare function fetchPage(url: string, cursor: string | null): Promise<Page>;

async function* fetchUsers(
  baseUrl: string,
  pageSize: number
): AsyncGenerator<User> {
  let cursor: string | null = null;
  while (true) {
    const url = baseUrl + "?limit=" + pageSize + (cursor ? "&cursor=" + cursor : "");
    const page = await fetchPage(url, cursor);
    for (const row of page.items) {
      yield row;
    }
    if (!page.nextCursor) break;
    cursor = page.nextCursor;
  }
}

async function main() {
  // 调用方只关心「拿到用户」，不关心翻了多少页
  for await (const user of fetchUsers("/api/users", 100)) {
    console.log(user.id, user.name);
  }
}

// main();`

const goIteratorCode = `package main

import "fmt"

// 方案 A：channel 隐藏内部存储
func walk(items []string) <-chan string {
	out := make(chan string)
	go func() {
		defer close(out)
		for _, item := range items {
			out <- item
		}
	}()
	return out
}

// 方案 B（Go 1.23+）：iter.Seq 同步惰性遍历，无 goroutine 开销
// func Walk(items []string) iter.Seq[string] {
// 	return func(yield func(string) bool) {
// 		for _, item := range items {
// 			if !yield(item) {
// 				return
// 			}
// 		}
// 	}
// }

type Inventory struct {
	items []string
}

func (inv *Inventory) Iter() <-chan string {
	return walk(inv.items)
}

func main() {
	bag := &Inventory{
		items: []string{"木剑", "皮甲", "药水", "钥匙"},
	}
	for item := range bag.Iter() {
		fmt.Println("获得:", item)
	}
}

// 输出：
// 获得: 木剑
// 获得: 皮甲
// 获得: 药水
// 获得: 钥匙`

const godotInventoryCode = `using Godot;
using System.Collections;
using System.Collections.Generic;

public class Item
{
    public string Name { get; set; } = "";
    public int Count { get; set; }
}

// 背包：内部用 Dictionary 按槽位存储，对外暴露 IEnumerable
public class Inventory : IEnumerable<Item>
{
    private readonly Dictionary<int, Item> _slots = new();

    public void Add(int slotId, Item item)
    {
        _slots[slotId] = item;
    }

    // yield return 自动生成迭代器状态机
    public IEnumerator<Item> GetEnumerator()
    {
        foreach (var kv in _slots)
        {
            yield return kv.Value;
        }
    }

    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();

    // 另一种遍历方式：按数量从多到少
    public IEnumerable<Item> ByCountDesc()
    {
        var list = new List<Item>(_slots.Values);
        list.Sort((a, b) => b.Count.CompareTo(a.Count));
        foreach (var item in list)
        {
            yield return item;
        }
    }
}

public partial class InventoryNode : Node
{
    public override void _Ready()
    {
        var bag = new Inventory();
        bag.Add(0, new Item { Name = "生命药水", Count = 3 });
        bag.Add(1, new Item { Name = "法力药水", Count = 8 });
        bag.Add(2, new Item { Name = "回城卷轴", Count = 1 });

        // 客户端只依赖 IEnumerable，不关心内部是 Dictionary
        foreach (var item in bag)
        {
            GD.Print(item.Name + " x" + item.Count);
        }

        GD.Print("--- 按数量从多到少 ---");
        foreach (var item in bag.ByCountDesc())
        {
            GD.Print(item.Name + " x" + item.Count);
        }
    }
}`

const summaryCard = `┌────────────────── 迭代器模式 ──────────────────┐
│ 定义：统一顺序访问集合元素，不暴露内部结构          │
│ 核心：集合存数据，迭代器存「游标状态」              │
│                                                  │
│ 角色：Iterator / ConcreteIterator                 │
│       Aggregate / ConcreteAggregate              │
│                                                  │
│ 客户端：while (it.hasNext()) { it.next() }        │
│ JS 协议：{ next() { return { value, done } } }     │
│                                                  │
│ 收益：隐藏内部结构、多种遍历、可并行多次遍历、惰性    │
│ 现代写法：Symbol.iterator / 生成器 / IEnumerable / │
│          iter.Seq / channel 迭代                  │
│ 避坑：遍历时别改集合、游标别放集合里、清理放 finally │
└──────────────────────────────────────────────────┘`

// ---------------- 动画一：统一游标遍历 ----------------
type ShapeKind = 'array' | 'linked' | 'tree'

interface ShapeDef {
  label: string
  note: string
  items: string[]
  preview: string
}

const shapes: Record<ShapeKind, ShapeDef> = {
  array: {
    label: '数组 Array',
    note: '内部按下标连续存储',
    items: ['木剑', '皮甲', '药水', '钥匙', '卷轴'],
    preview: '[ 木剑 | 皮甲 | 药水 | 钥匙 | 卷轴 ]\n下标 0..4 连续存储，可 O(1) 随机访问',
  },
  linked: {
    label: '链表 Linked List',
    note: '内部靠 next 指针串联节点',
    items: ['木剑', '皮甲', '药水', '钥匙', '卷轴'],
    preview: 'head → [木剑] → [皮甲] → [药水] → [钥匙] → [卷轴] → null\n只能顺着 next 指针逐个前进',
  },
  tree: {
    label: '树 Tree（DFS 前序）',
    note: '内部用栈实现深度优先遍历',
    items: ['根', '左', '左左', '左右', '右'],
    preview: '根\n├─ 左\n│  ├─ 左左\n│  └─ 左右\n└─ 右\n迭代器内部维护栈，对外仍是逐个 next()',
  },
}

const shape = ref<ShapeKind>('array')
const shapeDef = computed(() => shapes[shape.value])
const items = computed(() => shapeDef.value.items)
const cursor = ref(0)
const lastValue = ref<string | null>(null)
const iterMsg = ref('等待调用 next()')
const iterAuto = ref(false)
let iterTimer: number | null = null

const hasNext = computed(() => cursor.value < items.value.length)
const cursorLeft = computed(() => {
  const len = items.value.length
  if (cursor.value >= len) return '100%'
  return (((cursor.value + 0.5) / len) * 100) + '%'
})

const stopIterAuto = () => {
  if (iterTimer !== null) { window.clearInterval(iterTimer); iterTimer = null }
  iterAuto.value = false
}

const nextIter = () => {
  if (!hasNext.value) {
    iterMsg.value = 'hasNext() = false，遍历结束'
    return
  }
  lastValue.value = items.value[cursor.value]
  cursor.value++
  iterMsg.value = 'next() 返回 "' + lastValue.value + '"'
}

const playIter = () => {
  stopIterAuto()
  cursor.value = 0
  lastValue.value = null
  iterMsg.value = '自动遍历开始…'
  iterAuto.value = true
  iterTimer = window.setInterval(() => {
    if (!hasNext.value) { stopIterAuto(); return }
    nextIter()
  }, 700)
}

const resetIter = () => {
  stopIterAuto()
  cursor.value = 0
  lastValue.value = null
  iterMsg.value = '已重置，游标回到起点'
}

const switchShape = (k: ShapeKind) => {
  shape.value = k
  resetIter()
}

// ---------------- 动画二：多遍历器独立 + 内部实现切换 ----------------
type ImplKind = 'array' | 'linked'

const impl = ref<ImplKind>('array')
const dualItems = ['木剑', '皮甲', '药水', '钥匙', '卷轴']
const aIdx = ref(-1) // A 最近返回的下标，初始 -1 表示还没开始
const bIdx = ref(dualItems.length) // B 最近返回的下标，初始 len 表示还没开始
const dualAuto = ref(false)
let dualTimer: number | null = null

const hasA = computed(() => aIdx.value < dualItems.length - 1)
const hasB = computed(() => bIdx.value > 0)
const aArrowLeft = computed(() => {
  const len = dualItems.length
  const target = Math.min(aIdx.value + 1, len - 1)
  return (((target + 0.5) / len) * 100) + '%'
})
const bArrowLeft = computed(() => {
  const len = dualItems.length
  const target = Math.max(bIdx.value - 1, 0)
  return (((target + 0.5) / len) * 100) + '%'
})

const nextA = () => {
  if (hasA.value) aIdx.value++
}

const nextB = () => {
  if (hasB.value) bIdx.value--
}

const nextBoth = () => {
  nextA()
  nextB()
}

const stopDual = () => {
  if (dualTimer !== null) { window.clearInterval(dualTimer); dualTimer = null }
  dualAuto.value = false
}

const resetDual = () => {
  stopDual()
  aIdx.value = -1
  bIdx.value = dualItems.length
}

const playDual = () => {
  resetDual()
  dualAuto.value = true
  dualTimer = window.setInterval(() => {
    if (!hasA.value && !hasB.value) { stopDual(); return }
    nextBoth()
  }, 700)
}

const setImpl = (k: ImplKind) => {
  impl.value = k
}

const dualCellClass = (i: number): string => {
  const curA = i === aIdx.value
  const curB = i === bIdx.value
  const visA = i <= aIdx.value
  const visB = i >= bIdx.value && bIdx.value < dualItems.length
  if (curA && curB) return 'border-fuchsia-500 bg-fuchsia-100 text-fuchsia-800 shadow-md scale-105'
  if (curA) return 'border-cyan-500 bg-cyan-50 text-cyan-800 shadow-md scale-105'
  if (curB) return 'border-purple-500 bg-purple-50 text-purple-800 shadow-md scale-105'
  if (visA && visB) return 'border-fuchsia-200 bg-fuchsia-50/60 text-slate-600'
  if (visA) return 'border-cyan-200 bg-cyan-50/60 text-slate-600'
  if (visB) return 'border-purple-200 bg-purple-50/60 text-slate-600'
  return 'border-slate-200 bg-slate-50 text-slate-500'
}

onUnmounted(() => {
  stopIterAuto()
  stopDual()
})
</script>

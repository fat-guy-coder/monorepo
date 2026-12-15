<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">事件队列与消息系统（Event Queue / Command Queue）</h1>
          <p class="text-sm text-slate-500 mt-1">把「立刻做」改成「安全时机再做」：延迟处理、环形队列、每帧预算与 C# 实战</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 解耦与通信 · 2/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要事件队列 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要事件队列：同步回调的三个隐患
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节的<strong>观察者 / 事件总线</strong>解决的是「谁通知谁」——发送者不认识接收者。
          但同步的观察者模式有个隐含前提：<strong>通知发生时，立刻执行所有监听者</strong>。
          在游戏里这个前提经常不成立：通知往往发生在<strong>引擎正在遍历某个数据结构</strong>的时刻
          （物理碰撞列表、场景树子节点列表、信号分发链），此时监听者如果反过来修改这个结构，轻则顺序错乱，重则直接崩溃。
          <strong>事件队列（Event Queue）</strong>的做法是：把「发生了什么」写成一个事件对象，先放进队列，
          等引擎走到安全时机（例如每帧的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>）再统一取出来处理。
        </p>

        <div class="mb-4">
          <Code language="text" :code="syncVsQueueDiagram" title="🧭 同步调用 vs 事件队列" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          把同步通知改成队列后，一次「受伤」被拆成了两步：<strong>记录事实</strong>（入队）和<strong>结算结果</strong>（消费）。
          这带来三个直接好处：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生命周期安全</strong>：不在物理回调里删节点、改碰撞层、切换场景；所有结构性修改集中到队列消费阶段完成。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>顺序可控</strong>：同一帧里 3 个玩家同时命中同一只怪，按队列顺序依次结算、触发死亡只触发一次，而不是三个回调互相插队。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可控负载</strong>：一帧最多处理 N 个事件，剩下的排队到下一帧——用「延迟」换「不卡顿」。</span> </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">同步回调（直接调用）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件队列（延迟处理）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">执行时机</td> <td class="px-4 py-2 border border-slate-200">通知瞬间，调用栈最深时</td> <td class="px-4 py-2 border border-slate-200">下一帧 / 帧末消费队列时</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修改场景树</td> <td class="px-4 py-2 border border-slate-200">危险：可能正在遍历中</td> <td class="px-4 py-2 border border-slate-200">安全：遍历早就结束了</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">顺序控制</td> <td class="px-4 py-2 border border-slate-200">由订阅顺序 / 调用嵌套决定</td> <td class="px-4 py-2 border border-slate-200">由入队顺序 / 优先级决定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">瞬时峰值</td> <td class="px-4 py-2 border border-slate-200">全在同一帧做完，可能卡顿</td> <td class="px-4 py-2 border border-slate-200">可按每帧预算摊薄到多帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实时反馈</td> <td class="px-4 py-2 border border-slate-200">零延迟，逻辑最简单</td> <td class="px-4 py-2 border border-slate-200">至少延后一帧（通常 16ms 内无感）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调试难度</td> <td class="px-4 py-2 border border-slate-200">调用栈直观</td> <td class="px-4 py-2 border border-slate-200">需要记录事件日志才好看</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            事件队列就像 <strong>Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">nextTick</code> / React 的状态批处理 / 浏览器的事件循环</strong>：
            你在事件回调里修改数据，框架不会立刻重排 DOM，而是把「需要更新」攒起来，等当前回调栈清空后统一执行。
            游戏里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Enqueue(event)</code> ≈ 把任务 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setTimeout(fn, 0)</code> 或推进微任务队列，
            而「每帧消费上限」≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code> 里按时间切片（time slicing）渲染，避免一帧干太多活。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            事件队列 ≈ Go 里<strong>带缓冲的 channel + 单个消费 goroutine</strong>：生产者 <code class="bg-teal-100 px-1 rounded text-xs font-mono">events &lt;- evt</code>，消费循环在固定节奏里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">select</code> 取出并处理。
            区别是：Go 的 channel 是并发安全的、可以多生产者；Godot 的主线程事件队列是<strong>单线程</strong>的，重点是「推迟到安全时机」和「控制每帧预算」，
            所以不需要锁，反而要防止<strong>消费过程中无限入队</strong>把主循环卡死——类似后端里 worker 消费时又往同一个 channel 发消息导致队列爆炸。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            同步回调像在餐厅后厨直接冲进仓库搬货——仓库管理员（物理引擎）正推着货架盘点，你硬闯可能撞翻货架。
            事件队列像<strong>点单小票架</strong>：服务员把订单写好挂上去（入队），后厨按顺序一张张取（消费），
            高峰期规定「每轮最多出 10 单」（每帧预算），出不完的下一轮继续，后厨永远不会因为一次涌入 500 单而瘫痪。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>事件队列<strong>不替代</strong>观察者，两者经常配合使用：
            观察者负责「把事件送到总线」，队列负责「把事件放到安全时机处理」。很多引擎把两者合成一个系统：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">Emit(event)</code> 实际就是往队列里 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Enqueue</code>，下一帧再分发给监听者。</p>
        </aside>
      </section>

      <!-- 2. 不能立刻执行的时刻 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          什么时候不能立刻执行：物理回调、遍历与 Godot 的延迟 API
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里，有几个时刻是「引擎正忙、别乱动场景树」的。最常见的三个：<strong>物理回调</strong>期间、
          <strong>信号发射 / 遍历节点</strong>期间、以及<strong>节点自己的回调正在执行</strong>期间。此时如果直接调用
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveChild</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Free</code>、改碰撞状态，就会踩到引擎的禁区。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>物理回调期间</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BodyEntered</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AreaEntered</code> 等由物理服务器触发。Godot 此时正处在「物理查询刷新」流程里，直接改碰撞层、关闭 monitoring、删除刚碰到的节点，会得到引擎的红色报错甚至漏掉后续碰撞。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>信号发射期间</strong>：发出信号时，引擎按订阅顺序依次调用回调。若某个回调把另一个订阅者节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Free()</code> 掉，后面的回调就会作用在已释放对象上。Godot 的信号连接默认用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CONNECT_ONE_SHOT</code> 之类的保护也挡不住「同一次发射中删自己」。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>遍历集合期间</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">foreach (Node child in GetChildren())</code> 时删子节点，或者在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().GetNodesInGroup(...)</code> 的循环里增删节点，会触发「集合已修改」或引擎内部数组越界。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">
          Godot 自己就内置了一套延迟队列：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MessageQueue</code>。
          下面三个常用 API 都是它的入口：<strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code></strong>（帧末调用方法）、
          <strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code></strong>（帧末设置属性）、
          <strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code></strong>（帧末删除并释放节点）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="deferredBasicsCode" title="DeferredBasics.cs（三种内置延迟调用）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">在物理回调里直接改状态，引擎会给出非常明确的报错：</p>
        <div class="mb-4">
          <Code language="text" :code="physicsErrorOutput" title="📟 运行时错误（节选）" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本质</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意事项</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">CallDeferred("Method", args)</td> <td class="px-4 py-2 border border-slate-200">把一次方法调用压进 MessageQueue，当前帧末尾 flush</td> <td class="px-4 py-2 border border-slate-200">碰撞回调里触发后续逻辑；绑定 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Callable.From(...)</code> 更类型安全</td> <td class="px-4 py-2 border border-slate-200">委托持有目标节点；节点已被删时调用会失效/报错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">SetDeferred("prop", value)</td> <td class="px-4 py-2 border border-slate-200">把属性赋值压进 MessageQueue</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">"disabled"</code></td> <td class="px-4 py-2 border border-slate-200">属性名是引擎属性名（snake_case 字符串）；写错不会编译报错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">QueueFree()</td> <td class="px-4 py-2 border border-slate-200">标记删除，帧末真正 <code class="bg-slate-100 px-1 rounded text-xs font-mono">free</code></td> <td class="px-4 py-2 border border-slate-200">所有运行期删除节点的场景</td> <td class="px-4 py-2 border border-slate-200">重复调用安全；标记后 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsQueuedForDeletion()</code> 为 true，但仍可被同帧其他代码访问</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Free()</td> <td class="px-4 py-2 border border-slate-200">立即释放（不在延迟队列里）</td> <td class="px-4 py-2 border border-slate-200">几乎不用；只在确定没人正在用这个节点时用</td> <td class="px-4 py-2 border border-slate-200">在回调/遍历中调用 ⇢ 崩溃或状态错乱</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：看见这句红字，别再硬改状态</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Can't change this state while flushing queries. Use call_deferred() or set_deferred() to change monitoring state instead.</code><br/>
            这不是「偶发 bug」，而是 Godot 在提醒你：<strong>当前处于物理查询刷新期</strong>。把修改改成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetDeferred</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code>，或者统一丢进你自己的事件队列，让它在下一帧的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 里结算。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在自己的游戏代码里建立一条<strong>默认规则</strong>：
            「物理回调只做检测和入队，不做结算和结构修改」。回调里只写 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Enqueue(...)</code>，
            真正扣血、死亡动画、销毁节点、切场景都留给队列消费函数。这样引擎内置延迟调用只在少量工具代码里出现，逻辑集中、好排查。
          </p>
        </aside>
      </section>

      <!-- 3. 事件队列的核心设计 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          事件队列的核心设计：数据结构、消费时机与每帧预算
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          一个事件队列系统只需要回答四个问题：<strong>事件怎么存</strong>、<strong>什么时候消费</strong>、
          <strong>一次消费多少</strong>、<strong>消费时新来的事件怎么办</strong>。把这四个问题想清楚，实现就非常短。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">① 数据结构：环形队列 vs 列表 + Cursor</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>环形队列（Ring Buffer）</strong>：预先分配固定长度数组 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">T[]</code>，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">head</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">tail</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">count</code> 维护；入队出队都是 O(1)、零分配。代价是容量固定，满了要决定丢弃还是扩容。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>列表 + Cursor</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;T&gt;</code> 加一个游标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_cursor</code>，每次从游标处取；取完一批后清理前缀或整体 Clear。实现最简单、容量自动增长，适合原型期或事件量不确定的场景。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">② 消费时机：在主线程的哪个阶段取事件</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>玩法结算放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code></strong>（固定步长）：需要确定性、回放、联机同步的伤害数值计算，放在固定物理帧里消费，保证相同输入得到相同结果。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>表现层 / UI 放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code></strong>（可变步长）：飘字、特效、音效、界面刷新，和渲染节奏对齐即可。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>原型期统一放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code></strong>：物理碰撞回调发生在物理帧，下一帧的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 一定在所有物理回调之后，天然安全。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">③ 每帧预算：给消费量加一个上限</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果不限数量，一帧入队 10000 个事件就会在消费阶段一次做完，帧时间直接爆炸（典型「事件风暴」）。
          做法是设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxEventsPerFrame</code>（比如 64 或 128），
          每帧最多处理这么多，处理不完的留在队列里下一帧继续。搭配一个<strong>队列长度告警</strong>，就能尽早发现生产者过量。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">④ 消费中入队：用快照隔离本帧</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          消费一个伤害事件时，结算逻辑可能又入队一个「播放死亡音效」事件。如果不加控制，最坏情况是
          A 事件的处理器每次都入队一个 A 事件——<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">while</code> 循环永远停不下来。
          两个工程手段：① 每帧开始先记下 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">budget = Math.Min(queue.Count, MaxEventsPerFrame)</code>，
          只消费这么多，新入队的事件<strong>下一帧再处理</strong>；② 队列满时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryEnqueue</code> 返回 false 并记录告警。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            「每帧预算」非常像浏览器/React 的 <strong>时间切片</strong>：一帧 16.6ms，渲染框架把长任务切成小块，超时就让出主线程。
            而「消费中入队留到下一帧」≈ 事件循环里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setTimeout(fn, 0)</code> 不会在同一个宏任务里立刻执行，而是排到下一轮队列。
            「环形队列」则像 Node.js 里手写的固定大小 buffer / 循环日志。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            每帧预算 ≈ Go worker 用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">time.NewTicker</code> 定时批量消费，每 tick 最多处理 N 条，剩余留在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">buffered channel</code> 里；
            队列满 <code class="bg-teal-100 px-1 rounded text-xs font-mono">TryEnqueue</code> 失败 ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">select { case ch &lt;- evt: default: drop() }</code> 的非阻塞发送。
            「消费中入队」≈ 消费者往自己的输入 channel 回写消息——必须限制单轮消费量，否则就是活锁。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            像快递驿站分拣：包裹（事件）先上货架（队列），分拣员每轮只取固定数量（预算），
            这轮新到的包裹不能插队到本轮里，只能等下一轮（快照隔离）——否则「刚放上架就被取走」的循环会让分拣员永远停不下来。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>队列长度和「每帧丢弃数」是最值得监控的两个指标。
            开发期可以在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Process</code> 里每 60 帧打一次日志：<code class="bg-blue-100 px-1 rounded text-xs font-mono">GD.Print($"queue={_queue.Count}")</code>；
            如果数值持续上涨，说明生产者速度长期大于消费者，不是调大预算就能解决的，要从源头做合并或限流。</p>
        </aside>
      </section>

      <!-- 4. 环形队列与优先级队列实现 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          环形队列实现（数组 + Head/Tail）与优先级队列
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先看最核心的两个数据定义：<strong>事件种类用枚举</strong>（编译期可检查、可 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch</code>），
          <strong>事件本体用结构体</strong>（值类型，直接塞进数组，不触发 GC）。下面是完整的 C# 实现，可以直接放进 Godot 项目任意位置（非 Node 脚本，不需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="ringQueueCode" title="Core/EventQueue.cs（枚举 + 结构体 + 环形队列）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>为什么环形队列不用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue&lt;T&gt;</code>？</strong>
          当然可以用——.NET 自带的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue&lt;T&gt;</code> 本身就是环形数组实现。
          手写的好处是能明确控制容量上限（满了明确返回 false 而不是无限扩容）、暴露 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsFull</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Capacity</code> 做监控，
          也能按需换成「满时丢弃最旧事件」之类的策略。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果事件量不确定、原型期想写得更快，可以用<strong>列表 + Cursor</strong>版本，逻辑少、能自动扩容：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="cursorQueueCode" title="Core/ListEventQueue.cs（List + Cursor）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          有些事件比其他事件更重要：<strong>切场景、暂停、结算</strong>必须最先处理；<strong>音效、飘字、粒子</strong>晚几帧无所谓。
          最简单的优先级队列是「分桶」：内部挂几个环形队列，出队时从高到低依次尝试：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="priorityQueueCode" title="Core/PriorityEventQueue.cs（三档优先级分桶）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          优先级档位很多时（几十种以上），分桶会变成多个空队列轮询；这时可以换成<strong>二叉堆</strong>。
          .NET 8 已自带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Collections.Generic.PriorityQueue&lt;TElement, TPriority&gt;</code>，
          可以直接拿来用（注意它默认小顶堆，需要自定义比较器；且遍历/清空不如环形数组直观）：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="heapPrioritySnippet" title="Core/HeapQueue.cs（.NET 内置 PriorityQueue）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">入队 / 出队</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分配</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">环形队列</td> <td class="px-4 py-2 border border-slate-200">O(1) / O(1)</td> <td class="px-4 py-2 border border-slate-200">一次预分配，运行期零 GC</td> <td class="px-4 py-2 border border-slate-200">绝大多数游戏事件（FIFO）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">List + Cursor</td> <td class="px-4 py-2 border border-slate-200">均摊 O(1) / O(1)</td> <td class="px-4 py-2 border border-slate-200">扩容时有分配</td> <td class="px-4 py-2 border border-slate-200">原型期、事件量不可预期</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分桶优先级队列</td> <td class="px-4 py-2 border border-slate-200">O(1) / O(档位数)</td> <td class="px-4 py-2 border border-slate-200">零 GC</td> <td class="px-4 py-2 border border-slate-200">少量优先级档（2~5 档）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">二叉堆（PriorityQueue）</td> <td class="px-4 py-2 border border-slate-200">O(log n) / O(log n)</td> <td class="px-4 py-2 border border-slate-200">数组扩容时有分配</td> <td class="px-4 py-2 border border-slate-200">大量不同优先级 / 按时间戳排序</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：优先级队列可能饿死低优先级事件</strong><br/>
            如果高优先级事件持续不断（例如每帧都入队一堆结算事件），低优先级的音效事件可能永远排不上队。
            解决办法：给高优先级设置每帧上限（例如高优先级最多占预算的一半），或者在连续 N 帧后强制提升低优先级事件的档位。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>事件队列容量按「正常峰值的 2~4 倍」预设（比如 256），
            再通过 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">MaxEventsPerFrame = 64</code> 控制每帧处理量。
            容量太小会频繁丢事件，容量太大又浪费；上线前用真实战斗场景压测，观察 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">queue.Count</code> 峰值再定。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            环形队列很接近 Go 里手写的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ring buffer</code>（或用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">container/ring</code>）；
            优先级分桶 ≈ 用多个 channel 分别承载高/中/低优先级任务，worker 用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">select</code> 的多个 case 加随机权重来消费；
            二叉堆 ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">container/heap</code> 实现定时任务 / 延迟队列。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            优先级队列像浏览器里的<strong>任务队列分层</strong>：用户输入事件优先于定时器，定时器优先于后台计算。
            React 调度器（Scheduler）也是把不同优先级的更新放进多个队列，先清高优先级再处理低优先级——区别是游戏里通常还要给低优先级设「最长等待时间」。
          </p>
        </aside>
      </section>

      <!-- 5. 事件对象设计 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          事件对象设计：枚举 + 结构体、对象池，以及 Event 与 Command 之分
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          事件队列的性能瓶颈往往不在队列本身，而在<strong>事件对象</strong>。如果每次受伤都
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new DamageEvent(10, target, source)</code>，战斗中每秒几百次分配就会给 GC 制造压力，表现为周期性掉帧。
          游戏里的事件设计遵循三个原则：
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>用枚举区分种类，用一块扁平结构体承载数据</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameEvent</code> 里放几个通用字段（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Type</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TargetId</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Value</code>），比「每种事件一个 class + 继承」省掉虚函数分发和堆分配，也更好做对象池。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>负载大时用对象池 / 可复用数组</strong>：如果事件要带字符串、坐标数组、目标列表，结构体里不能直接放可变长数据；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">事件池</code>（取出时复用、消费完归还并清空）或者 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ArrayPool</code>，核心是「不再 new」。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>事件里不要长期持有 Node 引用</strong>：延迟处理意味着对象可能已被删除。存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int Id</code>，消费时用注册表查节点，或存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeakRef</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InstanceId</code> 并检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsInstanceValid</code>。</span> </li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Event（事件） vs Command（命令）</strong>：两者都用队列，但语义不同。
          <strong>事件</strong>是「已经发生的事实」——<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageDealt</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyDied</code>，通常不可撤销；
          <strong>命令</strong>是「请求做某件事」——<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveUnit</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UseSkill</code>，有明确的执行者，可以排队、延迟执行、撤销（Undo）甚至回放。
          回合制游戏、RTS 的指令系统、录像回放常用 <strong>Command Queue</strong>。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个轻量对象池思路的示例：事件不 new，直接从池里取、用完归还；池满再动态创建，池空就新建——
          既避免每帧分配，也不会因池里没对象而丢事件：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="eventPoolCode" title="Core/EventPool.cs（对象池复用事件对象）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果事件需要携带数组（例如一次 AoE 命中 20 个目标），可以给结构体加一个固定上限的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int[20]</code> 或
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Span&lt;int&gt;</code> / 池化的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;int&gt;</code>。
          原则是：<strong>事件里不出现「生命周期比事件短」的引用</strong>；一切 node 都用 id 查表。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            「枚举 + 结构体」的事件 ≈ Redux 里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ type: 'damage', payload: {...} }</code> 纯对象 action；
            Command ≈ Redux 的 thunk / saga 指令，或者前端项目里的「操作日志」。
            「事件里不持有 Node」≈ Vue 组件里不往全局状态塞 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref&lt;HTMLElement&gt;</code>——组件卸载后那个 DOM 引用就悬空了。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            对象池像餐厅的<strong>托盘循环</strong>：托盘用完洗干净放回架子上，下一单直接拿，不是每单都去超市买新托盘（new 就是买新托盘，GC 是扔旧托盘时的清运成本）。
            事件 vs 命令像「账单记录」（已经吃了什么）与「点菜单」（请你做什么）——前者是事实，后者是请求。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：结构体进队列 = 值拷贝</strong><br/>
            结构体默认是拷贝语义：修改一个已经入队的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GameEvent</code> 局部变量不会影响队列里的那份。
            这通常是好事（避免外部篡改），但如果你把结构体放进 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List&lt;GameEvent&gt;</code> 后又期待引用语义，就会踩坑——需要共享数据时，字段放对象池里的引用，或把目标列表放进独立的引用类型。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>行为树 / 状态机 / UI 刷新的「延迟」需求，多数都可以复用同一个事件队列：
            比如 UI 用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">UpdateHud</code> 事件而不是每帧轮询；音效系统用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">PlaySfx</code> 事件；存档用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">RequestSave</code> 命令。
            事件种类保持少而通用，系统之间才真正解耦。</p>
        </aside>
      </section>

      <!-- 6. 输入事件与游戏内事件分流 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          输入事件与游戏内事件分流：翻译层，不是一锅炖
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InputEvent</code>（按键、鼠标、手柄）和游戏自己的
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameEvent</code>（伤害、生成、切场景）是<strong>两类东西</strong>：
          前者由引擎的输入系统产生，和具体设备/键位强相关；后者是玩法语义，和键盘鼠标无关。
          把它们混在同一个队列里，会导致：改键位要改玩法代码、输入事件数量爆炸冲垮玩法队列、测试玩法时还得模拟硬件输入。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          正确做法是分成两层：<strong>输入层</strong>只做一件事——把 InputEvent 翻译成游戏事件（或命令）再入队；
          <strong>玩法层</strong>只消费游戏事件，完全不认识键盘。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.IsActionPressed</code> 这类轮询适合「持续状态」（移动方向），
          而点击/技能释放这类「离散动作」走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> + 入队。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="inputLayerCode" title="Input/BattleInput.cs（输入翻译层）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">InputEvent（引擎输入）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GameEvent（游戏事件）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">来源</td> <td class="px-4 py-2 border border-slate-200">Input 系统 / 窗口事件</td> <td class="px-4 py-2 border border-slate-200">玩法逻辑、AI、物理回调</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字段</td> <td class="px-4 py-2 border border-slate-200">按键码、鼠标位置、设备类型</td> <td class="px-4 py-2 border border-slate-200">目标 Id、伤害值、技能 Id</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">变化频率</td> <td class="px-4 py-2 border border-slate-200">鼠标移动可能每帧几十次</td> <td class="px-4 py-2 border border-slate-200">按玩法节奏产生</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁消费</td> <td class="px-4 py-2 border border-slate-200">输入翻译层 / UI</td> <td class="px-4 py-2 border border-slate-200">战斗、音效、UI、存档等系统</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">处理时机</td> <td class="px-4 py-2 border border-slate-200">立刻响应（或引擎自带的输入缓冲）</td> <td class="px-4 py-2 border border-slate-200">入队，帧内安全时机处理</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            输入翻译层就像前端里的<strong>适配层 / 快捷键映射</strong>：组件不直接判断 <code class="bg-purple-100 px-1 rounded text-xs font-mono">e.key === 'Enter'</code>，
            而是把按键映射成语义事件 <code class="bg-purple-100 px-1 rounded text-xs font-mono">submit()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">openCommandPalette()</code>。
            这样改快捷键只改映射表，业务逻辑和测试都不用动；也像 Vue 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">@keydown.enter</code> 只负责触发业务方法，方法本身不关心是哪个键。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 Go Web 服务里的<strong>传输层解码 vs 业务层</strong>：HTTP handler 把 JSON/Query 解析成领域命令 <code class="bg-teal-100 px-1 rounded text-xs font-mono">CreateOrderCmd</code>，
            再交给业务层处理；业务层从不 import <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 的 Request。
            输入层就是那个 handler，GameEvent 就是领域命令，换个客户端（键鼠/手柄/触屏）只是在换「解码器」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：连续输入别每帧都塞队列</strong><br/>
            按住攻击键每帧产生一个事件，一秒就是 60 个伤害事件——这就是事件风暴的常见来源。
            正确做法：离散动作在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_UnhandledInput</code> 里用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IsActionPressed</code>（只触发一次）入队；
            持续动作（移动、蓄力）在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里读 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Input.GetVector</code> 直接写速度，不经过队列。需要「按住连发」时用独立计时器限频（例如每秒 8 发），不要跟渲染帧绑定。
          </p>
        </aside>
      </section>

      <!-- 7. 完整示例：C# 事件队列 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          完整示例：C# 事件系统（延迟销毁 + 伤害结算 + 每帧批量消费）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的零件拼成一个小型战斗场景：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventSystem</code> 是全局事件队列节点，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet</code> 在物理回调里只负责入队（伤害 + 延迟销毁），
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BattleMain</code> 负责初始化并演示一帧内连发多个事件。先看 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventQueue.cs</code>：使用第 4 节的环形队列与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameEvent</code>。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>① EventSystem.cs</strong>——队列的拥有者、每帧预算的消费者、伤害结算的权威来源：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="eventSystemCode" title="Game/EventSystem.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>② Bullet.cs</strong>——物理回调中只做三件事：关闭自身碰撞（延迟）、把伤害事件入队、标记自己延迟销毁：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletCode" title="Game/Bullet.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>③ BattleMain.cs</strong>——组装场景并演示：一帧内入队 3 个伤害事件（第 3 个打死史莱姆）和 1 个音效事件：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="battleMainCode" title="Game/BattleMain.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行场景，Output 面板输出（注意第 3 次伤害触发的音效 id=7 被推迟到下一帧，排在下一帧的队列里）：</p>
        <div class="mb-4">
          <Code language="bash" :code="battleMainOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察输出里的顺序：<strong>4 个帧初事件在同一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里消费完</strong>；
          第 3 个伤害结算时触发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyDied</code> 并入了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlaySfx id=7</code>，
          但由于「帧初快照预算」的限制，它<strong>没有在本次循环里被消费</strong>，而是留到了下一帧。这样即使某个处理器不小心自我入队，也不会卡死本帧。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventSystem</code> 很像前端一个全局的<strong>事件调度中心 + 批处理</strong>：
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Enqueue</code> 相当于把 action 丢进队列，<code class="bg-purple-100 px-1 rounded text-xs font-mono">_Process</code> 里的循环相当于一次 <code class="bg-purple-100 px-1 rounded text-xs font-mono">flush</code>（类似 Vue 的 scheduler flushJobs / React 的 flushSync 批次），
            而「帧初快照」≈ React 的批处理：同一批次里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setState</code> 不会立刻触发递归渲染，而是合并到下一轮。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">EventSystem</code> ≈ Go 服务里的 <strong>单个 worker goroutine 消费事件 channel</strong>：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Enqueue</code> 是非阻塞发送，<code class="bg-teal-100 px-1 rounded text-xs font-mono">_Process</code> 是 ticker 驱动的批量消费循环；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">DamageResolved</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">EnemyDied</code> 事件 ≈ 消费完后向订阅者广播的回调（或再往上层 channel 发结果）。
            区别是 Go 里跨 goroutine 要加锁或用 channel 传结果，Godot 主线程单线程执行不需要锁。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「状态修改的权威逻辑」（扣血、判死、销毁）集中在这个消费函数里，
            其他系统只发事件、只订阅结果，不直接改血条/不直接删节点。
            这样「为什么这只怪死了两次」「为什么节点被删了还收到回调」这类 bug 会大幅减少；
            上线后要查异常事件，也只需在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Handle</code> 入口加一行日志即可追踪全部事件流。
          </p>
        </aside>
      </section>

      <!-- 8. CallDeferred vs EventQueue -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot CallDeferred 与自定义 EventQueue 对比：各管一段
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 自带的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code>
          本质就是「引擎内置的延迟队列」——把要执行的动作压进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MessageQueue</code>，帧末统一 flush。
          它和自定义 EventQueue 不是二选一，而是分工不同：
          <strong>CallDeferred 解决「这个节点此刻不能动」</strong>，<strong>EventQueue 解决「多个系统之间怎么有序、有预算地通信」</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="deferredCompareCode" title="DeferredDemo.cs（三种内置延迟 + 自定义队列）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后大致输出（具体先后取决于节点顺序与引擎 flush 时机，关键是它们都在当前处理结束后才执行）：</p>
        <div class="mb-4">
          <Code language="bash" :code="deferredCompareOutput" title="📟 Output（示意）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CallDeferred / SetDeferred / QueueFree</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">自定义 EventQueue</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">执行时机</td> <td class="px-4 py-2 border border-slate-200">当前帧末尾由引擎 flush MessageQueue</td> <td class="px-4 py-2 border border-slate-200">你在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里显式消费</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表达内容</td> <td class="px-4 py-2 border border-slate-200">「调用某节点的方法 / 改某属性 / 删某节点」</td> <td class="px-4 py-2 border border-slate-200">「发生了什么游戏事件」（数据驱动的结构体）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数量控制</td> <td class="px-4 py-2 border border-slate-200">没有，全部在帧末执行</td> <td class="px-4 py-2 border border-slate-200">有：每帧预算、优先级、满了可丢弃</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解耦程度</td> <td class="px-4 py-2 border border-slate-200">调用方必须知道目标节点与方法</td> <td class="px-4 py-2 border border-slate-200">发送方只认识事件类型，不知道谁处理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可测试性</td> <td class="px-4 py-2 border border-slate-200">依赖引擎帧循环，单测麻烦</td> <td class="px-4 py-2 border border-slate-200">队列与结算可纯 C# 单测（喂事件、断言结果）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</td> <td class="px-4 py-2 border border-slate-200">关闭碰撞、更新 UI、删除子弹、切场景</td> <td class="px-4 py-2 border border-slate-200">伤害结算、事件广播、连锁反应、输入翻译</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="whenToUseDiagram" title="🧭 选型速查" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：CallDeferred 不是「万能排队」</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code> 是一次性的、和具体节点绑定的、没有优先级也没有预算。
            如果在物理回调里对 200 个子弹都 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred("Explode")</code>，它们仍会在帧末同一时间全部执行造成尖峰；
            而且目标节点如果在 flush 前已经被 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code>，延迟调用会落空甚至报错。需要「批量、可控、解耦」时，自定义队列更合适。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>大多数小项目可以<strong>先只用自定义 EventQueue</strong>，把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">CallDeferred</code> 留给极少数「确实必须依赖引擎延迟」的地方
            （如物理回调中立刻关闭 <code class="bg-blue-100 px-1 rounded text-xs font-mono">monitoring</code> 用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">SetDeferred</code>，删除节点用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">QueueFree</code>）。
            两条延迟通道并存时，大脑要清楚：前者由引擎在帧末 flush，后者由你在下一帧 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Process</code> 里消费。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          事件队列的坑几乎都能归到四类：<strong>消费中入队死循环</strong>、<strong>队列无限积压</strong>、
          <strong>延迟事件引用已释放对象</strong>、<strong>事件风暴导致卡顿</strong>。逐个看现象、原因和修法。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 1：消费中入队，同一帧无限循环</h3>
        <div class="mb-4">
          <Code language="csharp" :code="infiniteLoopCode" title="❌ 错误：处理事件时无条件地再次入队同类事件" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">while (!_queue.IsEmpty)</code> 没有预算、没有快照：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Damage</code> 处理器每次入队一个新的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Damage</code>，
          队列永远不空，游戏直接卡死在这一帧。修法：<strong>帧初快照 + 每帧预算</strong>（第 7 节 EventSystem 的写法），
          并且让「入队新事件」有明确的状态条件（例如只在 hp 从大于 0 变为 0 时发一次死亡事件）。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-4">错误 2：队列无限积压，内存上涨或事件严重延迟</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          生产者每帧产生 200 个事件，消费者每帧只处理 64 个，差值就是净积压。表现是：音效/伤害反馈越来越滞后、内存持续上涨、最后队列满开始悄悄丢事件。
          排查方法：每 60 帧打印 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_queue.Count</code> 和丢弃次数；如果是「鼠标移动 / 粒子碰撞」这类高频源，在入队前做<strong>合并</strong>（同类型事件只保留最新值）或<strong>限频</strong>。
          如果只是瞬时峰值，适当提高 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxEventsPerFrame</code>；如果是长期失衡，必须减少生产者。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 3：延迟事件引用已释放对象</h3>
        <div class="mb-4">
          <Code language="csharp" :code="staleReferenceCode" title="❌ 错误：事件里存 Node 引用，消费时节点早已被删" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的 Node 被 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 后，C# 包装对象还在，但底层引擎对象已释放；
          再访问它的属性会报 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Object was deleted</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectDisposedException</code>。
          修法：事件里存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ulong InstanceId</code>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">node.GetInstanceId()</code>），
          消费时先查注册表，并且总能加一道 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsInstanceValid(node) &amp;&amp; !node.IsQueuedForDeletion()</code> 防御。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 4：事件风暴导致卡顿</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个「Boss 死亡」事件连锁触发：掉落 50 件物品 → 每件触发拾取事件 → 每件再触发 UI 刷新和音效……瞬间几百个事件在一帧涌入并处理，帧时间从 4ms 飙到 40ms。
          常见诱因：① 每个伤害数字都发一个完整事件，而不是合并；② 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 每帧轮询并重复入队；③ 信号回调里无条件广播。
          修法：<strong>合批</strong>（同一目标同一帧的多次伤害合成一个结算事件）、<strong>降优先级</strong>（音效/飘字放低优先级分桶）、<strong>限预算</strong>（每帧最多消费 N 个高优先级事件），必要时把非关键表现事件延迟到后续帧。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可疑原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">处理</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">游戏卡死在一帧</td> <td class="px-4 py-2 border border-slate-200">消费中无条件入队同类事件，无预算</td> <td class="px-4 py-2 border border-slate-200">加帧初快照 + MaxEventsPerFrame；检查入队条件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">音效/伤害反馈越来越慢</td> <td class="px-4 py-2 border border-slate-200">队列积压，生产快于消费</td> <td class="px-4 py-2 border border-slate-200">打印 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Count</code>，合并/限频高频事件源</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">报 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Object was deleted</code></td> <td class="px-4 py-2 border border-slate-200">事件持有已释放 Node，或订阅未取消</td> <td class="px-4 py-2 border border-slate-200">存 id 不存 Node；消费时校验 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsInstanceValid</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">周期性掉帧</td> <td class="px-4 py-2 border border-slate-200">每帧大量 new 事件 class，GC 压力</td> <td class="px-4 py-2 border border-slate-200">改 struct + 环形队列；大负载用对象池</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">引擎报 <code class="bg-slate-100 px-1 rounded text-xs font-mono">flushing queries</code></td> <td class="px-4 py-2 border border-slate-200">物理回调里直接改碰撞/删节点</td> <td class="px-4 py-2 border border-slate-200">改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred</code> / 入队后处理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">事件丢失无感知</td> <td class="px-4 py-2 border border-slate-200">队列满 <code class="bg-slate-100 px-1 rounded text-xs font-mono">TryEnqueue</code> 返回 false 被忽略</td> <td class="px-4 py-2 border border-slate-200">失败时至少 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.PushWarning</code> + 计数，开发期开断言</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">同一帧事件顺序随机</td> <td class="px-4 py-2 border border-slate-200">多个生产者/多队列无优先级约定</td> <td class="px-4 py-2 border border-slate-200">明确入队顺序或用优先级分桶</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：队列不是垃圾场</strong><br/>
            不是所有「想延迟一下」的东西都应该塞进事件队列。瞬时的表现调整（比如关闭碰撞用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetDeferred</code>）、
            节点自身清理（<code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code>）直接用引擎内置延迟 API 更简单；<strong>只有需要跨系统通知或参与业务顺序的事件</strong>才进自定义队列。
            队列里堆满一次性节点操作，会让消费函数变成第二个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code>，失去解耦意义。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>队列系统最好自带两个调试开关：<code class="bg-blue-100 px-1 rounded text-xs font-mono">LogEvents</code>（打印「第几帧 消费了什么事件」）
            和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">MaxQueueCountThisFrame</code>（记录历史峰值）。
            排查「为什么顺序不对 / 事件丢了」时，事件日志比断点还好用，因为断点会打乱帧时序。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>核心思想</strong>：把「立即执行」拆成「记录事实 → 安全时机消费」，让结构性修改（删节点、切场景、改碰撞）永远发生在物理回调/遍历结束之后。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 内置延迟队列</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code>（调用）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code>（改属性）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code>（删除）都压在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MessageQueue</code> 帧末 flush；不要用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Free()</code>，也不要在物理回调里直接改碰撞。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>队列实现</strong>：环形队列（数组 + head/tail，O(1)、零 GC）、List + Cursor（简单可扩容）、优先级分桶 / 二叉堆（高优先先处理，小心饿死低优先）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每帧预算与快照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">budget = Min(queue.Count, MaxEventsPerFrame)</code>，帧初快照隔离本帧新入队事件，防止消费中入队死循环与单帧卡顿。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>事件对象</strong>：枚举 + 结构体，避免每帧 new；大负载用对象池；事件里不长期持有 Node，存 id / 校验 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsInstanceValid</code>。事件是事实，命令是请求（可撤销/回放）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>输入分流</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InputEvent</code> 在输入层翻译成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameEvent</code> 再入队；持续状态轮询 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.GetVector</code>，离散动作走事件，连发要限频。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>四大坑</strong>：消费中入队死循环、队列无限积压、延迟事件引用已释放对象、事件风暴导致卡顿——分别用快照+预算、监控+合并限频、存 id+校验、分优先级+合批解决。</span> </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">碰撞回调里关闭自身碰撞 / 删除子弹</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false)</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">伤害结算、死亡连锁、掉落</td> <td class="px-4 py-2 border border-slate-200">自定义 EventQueue，<code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里批量消费</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">按键触发技能 / 菜单</td> <td class="px-4 py-2 border border-slate-200">输入翻译层 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_UnhandledInput</code> → 入队 Command / Event</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">音效 / 飘字等非关键表现</td> <td class="px-4 py-2 border border-slate-200">低优先级事件，可与同帧同类合并</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">回合制 / 需要 Undo 的指令</td> <td class="px-4 py-2 border border-slate-200">Command Queue（命令对象 + 队列 + 执行历史）</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          下一节我们换个方向：当系统越来越多，除了「用事件通信」，还有另一种管理依赖的思路——<strong>服务定位器与依赖注入</strong>，
          看看怎样把「谁 new 谁、谁找谁」从代码里显式地组织起来。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-decouple-1-observer'" text="← 上一节：观察者与事件总线" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-decouple-3-di-locator'" text="下一节：服务定位器与依赖注入 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要事件队列" },
  { id: "sec-2", name: "不能立刻执行的时刻" },
  { id: "sec-3", name: "事件队列的核心设计" },
  { id: "sec-4", name: "环形队列与优先级队列" },
  { id: "sec-5", name: "事件对象设计" },
  { id: "sec-6", name: "输入事件与游戏内事件分流" },
  { id: "sec-7", name: "完整示例：C# 事件系统" },
  { id: "sec-8", name: "CallDeferred vs EventQueue" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const syncVsQueueDiagram = `同步回调（直接调用）
物理回调 OnBodyEntered ──► 立刻 ApplyDamage ──► 立刻 QueueFree()
                              ▲ 危险：物理服务器还在遍历碰撞列表，场景树正被访问

事件队列（延迟处理）
物理回调 OnBodyEntered ──► Enqueue(DamageEvent) ──► [ 队 列 ]
                                                       │
帧内安全时机 _Process ──► 按预算取出 ──► ApplyDamage ──► QueueFree（安全）
                            （帧初事件先处理，消费中新入队的留到下一帧）`

const deferredBasicsCode = `using Godot;

public partial class DeferredBasics : Area2D
{
    public override void _Ready()
    {
        BodyEntered += OnBodyEntered;
    }

    // 物理回调：物理服务器正在刷新查询，此时别直接改碰撞/删节点
    private void OnBodyEntered(Node2D body)
    {
        // ✅ 延迟设置属性：帧末才把 monitoring 改成 false
        SetDeferred("monitoring", false);

        // ✅ 延迟调用方法：Callable 比字符串方法名更类型安全
        Callable.From(() => GD.Print($"帧末处理命中：{body.Name}")).CallDeferred();

        // ✅ 延迟销毁：标记删除，帧末真正 free
        QueueFree();

        // ❌ 不要这样做：
        // Monitoring = false;             // 触发 "flushing queries" 报错
        // GetParent().RemoveChild(body);  // 回调中直接改树
        // Free();                         // 立即释放更危险
    }
}`

const physicsErrorOutput = `# 在物理回调里直接修改碰撞状态
ERROR: Can't change this state while flushing queries. Use call_deferred() or set_deferred()
       to change monitoring state instead.
   at: set_monitoring (scene/2d/collision_object_2d.cpp:...)

# 在回调里 Free 掉正在参与碰撞的节点，随后继续遍历时
ERROR: Parameter "p_child" is null.
   at: remove_child (scene/main/node.cpp:...)
ERROR: Object was deleted while awaiting a callback.`

const ringQueueCode = `using System;

// 1. 事件种类：用枚举而不是字符串，防拼错、可 switch 穷举
public enum GameEventType
{
    Damage,     // 伤害结算
    Heal,       // 治疗
    EnemyDied,  // 敌人死亡
    PlaySfx,    // 播放音效
    ClearScene, // 请求清场（配合延迟销毁）
}

// 2. 事件本体：struct 值类型，直接拷进队列数组，零 GC 分配
public struct GameEvent
{
    public GameEventType Type;
    public int TargetId;
    public int SourceId;
    public int Value;
}

// 3. 固定容量环形队列：数组 + head/tail/count，O(1) 入队出队、无扩容无 GC
public sealed class EventQueue<T> where T : struct
{
    private readonly T[] _buffer;
    private int _head;   // 下一个出队下标
    private int _tail;   // 下一个入队下标
    private int _count;

    public EventQueue(int capacity)
    {
        if (capacity <= 0) throw new ArgumentOutOfRangeException(nameof(capacity));
        _buffer = new T[capacity];
    }

    public int Capacity => _buffer.Length;
    public int Count => _count;
    public bool IsEmpty => _count == 0;
    public bool IsFull => _count == _buffer.Length;

    public bool TryEnqueue(in T item)
    {
        if (IsFull) return false;              // 满了明确返回 false，由调用方决定丢弃/告警
        _buffer[_tail] = item;
        _tail = (_tail + 1) % _buffer.Length;  // 到尾部绕回 0
        _count++;
        return true;
    }

    public bool TryDequeue(out T item)
    {
        if (IsEmpty)
        {
            item = default;
            return false;
        }
        item = _buffer[_head];
        _head = (_head + 1) % _buffer.Length;
        _count--;
        return true;
    }

    public void Clear()
    {
        _head = 0;
        _tail = 0;
        _count = 0;
    }
}`

const cursorQueueCode = `using System.Collections.Generic;

// 列表 + Cursor：容量可增长，适合事件数量不确定的原型期
public sealed class ListEventQueue<T>
{
    private readonly List<T> _items = new();
    private int _cursor; // 下一个待消费的下标

    public int Count => _items.Count - _cursor;

    public void Enqueue(T item) => _items.Add(item);

    public bool TryDequeue(out T item)
    {
        if (_cursor >= _items.Count)
        {
            item = default!;
            return false;
        }
        item = _items[_cursor];
        _cursor++;

        // 全部消费完：清空列表并把游标归零，避免列表无限增长
        if (_cursor >= _items.Count)
        {
            _items.Clear();
            _cursor = 0;
        }
        return true;
    }
}`

const priorityQueueCode = `// 三档优先级队列：内部用三个环形队列，出队总是先高后低
public enum EventPriority
{
    High = 0,   // 切场景、暂停、结算
    Normal = 1, // 伤害、生成
    Low = 2,    // 音效、飘字、特效
}

public struct PrioritizedEvent
{
    public GameEvent Event;
    public EventPriority Priority;
}

public sealed class PriorityEventQueue
{
    private readonly EventQueue<GameEvent> _high = new(64);
    private readonly EventQueue<GameEvent> _normal = new(256);
    private readonly EventQueue<GameEvent> _low = new(512);

    public int Count => _high.Count + _normal.Count + _low.Count;

    public bool Enqueue(in PrioritizedEvent item)
    {
        return item.Priority switch
        {
            EventPriority.High => _high.TryEnqueue(item.Event),
            EventPriority.Normal => _normal.TryEnqueue(item.Event),
            _ => _low.TryEnqueue(item.Event),
        };
    }

    public bool TryDequeue(out GameEvent evt)
    {
        if (_high.TryDequeue(out evt)) return true;
        if (_normal.TryDequeue(out evt)) return true;
        return _low.TryDequeue(out evt);
    }
}`

const heapPrioritySnippet = `using System.Collections.Generic;

// .NET 8 自带二叉堆：PriorityQueue<TElement, TPriority>
// 默认是小顶堆；想「数字越大优先级越高」就传一个反向比较器
public sealed class HeapEventQueue
{
    private readonly PriorityQueue<GameEvent, int> _pq =
        new(Comparer<int>.Create((a, b) => b.CompareTo(a)));

    public int Count => _pq.Count;

    public void Enqueue(in GameEvent evt, int priority) => _pq.Enqueue(evt, priority);

    public bool TryDequeue(out GameEvent evt)
    {
        if (_pq.TryDequeue(out evt, out _))
        {
            return true;
        }
        evt = default;
        return false;
    }
}

// 用法：同样的队列长度下，priority=100 的事件一定先于 priority=1 出队
// 注意：PriorityQueue 不是线程安全的；只在主线程用，别再套锁`

const eventPoolCode = `using System.Collections.Generic;

// 事件对象（引用类型版本）：负载较大或字段多时，用池复用避免每帧 new
public sealed class DamageEvent
{
    public int TargetId;
    public int SourceId;
    public int Amount;

    public void Reset()
    {
        TargetId = 0;
        SourceId = 0;
        Amount = 0;
    }
}

// 简易对象池：Get 时优先复用，没货才 new；Release 时清空字段再归还
public sealed class EventPool<T> where T : class, new()
{
    private readonly Stack<T> _pool = new();
    private readonly int _maxPoolSize;

    public EventPool(int maxPoolSize = 256)
    {
        _maxPoolSize = maxPoolSize;
    }

    public T Get()
    {
        if (_pool.Count > 0)
        {
            return _pool.Pop();
        }
        return new T();
    }

    public void Release(T item)
    {
        if (_pool.Count >= _maxPoolSize)
        {
            return; // 池满了就交给 GC，不无限囤积
        }
        if (item is DamageEvent de)
        {
            de.Reset(); // 关键：归还前清空，防止下一轮读到旧数据
        }
        _pool.Push(item);
    }
}

// 用法：
// private readonly EventPool<DamageEvent> _damagePool = new();
// var evt = _damagePool.Get();
// evt.TargetId = 2; evt.Amount = 12;
// queue.Enqueue(evt);         // 消费完在 Handle 末尾 Release(evt)
// ⚠️ 同一事件对象只能归还在彻底消费之后，不要多处引用同一个池化对象`

const inputLayerCode = `using Godot;

// 输入层：把硬件 InputEvent 翻译成游戏事件 / 命令，玩法逻辑不关心按键
public partial class BattleInput : Node
{
    [Export] public int PlayerId { get; set; } = 1;
    [Export] public int CurrentTargetId { get; set; } = 2;
    [Export] public int AttackDamage { get; set; } = 12;

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed("attack"))
        {
            // 离散动作：按一次 → 入队一个伤害事件
            EventSystem.Instance.Enqueue(new GameEvent
            {
                Type = GameEventType.Damage,
                SourceId = PlayerId,
                TargetId = CurrentTargetId,
                Value = AttackDamage,
            });
            GetViewport().SetInputAsHandled(); // 防止同一次按键传给其他节点
        }
        else if (@event.IsActionPressed("menu"))
        {
            EventSystem.Instance.Enqueue(new GameEvent
            {
                Type = GameEventType.ClearScene,
            });
            GetViewport().SetInputAsHandled();
        }
    }

    // 持续状态：移动方向直接从 Input 轮询，不经过事件队列
    public override void _PhysicsProcess(double delta)
    {
        Vector2 dir = Input.GetVector("move_left", "move_right", "move_up", "move_down");
        if (dir != Vector2.Zero)
        {
            // 实际项目里把 dir 交给角色控制器（或直接写 velocity）
            // player.Velocity = dir * Speed;
        }
    }
}`

const eventSystemCode = `using System;
using System.Collections.Generic;
using Godot;

// 全局事件系统：队列拥有者 + 每帧消费者 + 伤害结算的权威来源
public partial class EventSystem : Node
{
    public static EventSystem Instance { get; private set; } = null!;

    // 结算结果通过 C# 事件广播给关心的系统（UI、音效、成就……）
    public event Action<int, int>? DamageResolved; // (targetId, 剩余HP)
    public event Action<int>? EnemyDied;

    [Export] public int MaxEventsPerFrame { get; set; } = 64;

    private readonly EventQueue<GameEvent> _queue = new(256);
    private readonly Dictionary<int, int> _hp = new();
    private readonly Dictionary<int, Node> _nodes = new();

    public override void _EnterTree()
    {
        Instance = this;
    }

    public override void _Ready()
    {
        _hp[1] = 100; // 玩家
        _hp[2] = 30;  // 史莱姆
    }

    public void RegisterNode(int id, Node node) => _nodes[id] = node;

    public void Enqueue(in GameEvent evt)
    {
        if (!_queue.TryEnqueue(evt))
        {
            GD.PushWarning($"[EventSystem] 队列已满，丢弃事件 {evt.Type}");
        }
    }

    // 安全时机：物理回调 / 信号回调都结束后，主线程统一消费
    public override void _Process(double delta)
    {
        // 帧初快照：只消费本帧开始前已在队列中的事件
        // 消费过程中新入队的事件留到下一帧，天然防止「自我入队死循环」
        int budget = Math.Min(_queue.Count, MaxEventsPerFrame);
        while (budget-- > 0 && _queue.TryDequeue(out GameEvent evt))
        {
            Handle(evt);
        }
    }

    private void Handle(in GameEvent evt)
    {
        switch (evt.Type)
        {
            case GameEventType.Damage:
                ApplyDamage(evt.TargetId, evt.Value);
                break;

            case GameEventType.Heal:
                if (_hp.TryGetValue(evt.TargetId, out int hp))
                {
                    _hp[evt.TargetId] = Math.Min(100, hp + evt.Value);
                }
                break;

            case GameEventType.PlaySfx:
                GD.Print($"[SFX] 播放音效 id={evt.Value}");
                break;

            case GameEventType.ClearScene:
                // 延迟销毁：统一在队列消费阶段 QueueFree，不在物理/信号回调里删节点
                foreach (Node node in _nodes.Values)
                {
                    if (IsInstanceValid(node) && !node.IsQueuedForDeletion())
                    {
                        node.QueueFree();
                    }
                }
                _nodes.Clear();
                break;
        }
    }

    private void ApplyDamage(int targetId, int amount)
    {
        if (!_hp.TryGetValue(targetId, out int hp) || hp <= 0)
        {
            return; // 已死目标重复受击：直接忽略，防止重复触发死亡
        }

        hp = Math.Max(0, hp - amount);
        _hp[targetId] = hp;

        GD.Print($"[结算] 目标 {targetId} 受到 {amount} 伤害，剩余 HP={hp}");
        DamageResolved?.Invoke(targetId, hp);

        if (hp == 0)
        {
            EnemyDied?.Invoke(targetId);
            // 结算中继续入队（音效）：本帧快照保证它下一帧才被消费
            Enqueue(new GameEvent { Type = GameEventType.PlaySfx, Value = 7 });
        }
    }
}`

const bulletCode = `using Godot;

// 子弹：物理回调里只检测 + 入队，不直接结算、不直接改场景树
public partial class Bullet : Area2D
{
    [Export] public int Damage { get; set; } = 12;
    [Export] public int OwnerId { get; set; } = 1;
    [Export] public int TargetId { get; set; } = 2;

    public override void _Ready()
    {
        BodyEntered += OnBodyEntered;
    }

    private void OnBodyEntered(Node2D body)
    {
        // 1) 延迟关闭碰撞：避免同一帧反复触发 BodyEntered
        SetDeferred("monitoring", false);

        // 2) 伤害事件入队：真正的扣血/判死交给 EventSystem 在安全时机结算
        EventSystem.Instance.Enqueue(new GameEvent
        {
            Type = GameEventType.Damage,
            SourceId = OwnerId,
            TargetId = TargetId,
            Value = Damage,
        });

        // 3) QueueFree 本身就是延迟删除：标记后帧末统一释放
        QueueFree();

        // ❌ 不要在这里直接：
        // ApplyDamageAndDestroy(body);  // 物理查询刷新期间改状态
        // body.QueueFree();            // 虽然 QueueFree 安全，但结算顺序不可控
        // GetTree().ReloadCurrentScene(); // 切场景会中断物理回调流程
    }
}`

const battleMainCode = `using Godot;

// 组装演示：运行时创建 EventSystem，一帧内连发 4 个事件
public partial class BattleMain : Node
{
    public override void _Ready()
    {
        // 演示方便：直接挂成子节点；正式项目可在 Project Settings 注册为 Autoload
        AddChild(new EventSystem());

        EventSystem.Instance.DamageResolved += (id, hp) =>
            GD.Print($"[Main] 收到结算回调 target={id} hp={hp}");
        EventSystem.Instance.EnemyDied += id =>
            GD.Print($"[Main] 收到死亡回调 target={id}");

        // 一帧内连发：3 次 12 点伤害（史莱姆 30 HP → 第 3 下死亡）+ 1 个音效
        for (int i = 0; i < 3; i++)
        {
            EventSystem.Instance.Enqueue(new GameEvent
            {
                Type = GameEventType.Damage,
                SourceId = 1,
                TargetId = 2,
                Value = 12,
            });
        }
        EventSystem.Instance.Enqueue(new GameEvent
        {
            Type = GameEventType.PlaySfx,
            Value = 3,
        });
    }
}`

const battleMainOutput = `[结算] 目标 2 受到 12 伤害，剩余 HP=18
[Main] 收到结算回调 target=2 hp=18
[结算] 目标 2 受到 12 伤害，剩余 HP=6
[Main] 收到结算回调 target=2 hp=6
[结算] 目标 2 受到 12 伤害，剩余 HP=0
[Main] 收到结算回调 target=2 hp=0
[Main] 收到死亡回调 target=2
[SFX] 播放音效 id=3
# 下一帧（第 3 次伤害结算时入队的 id=7 才被消费）
[SFX] 播放音效 id=7`

const deferredCompareCode = `using Godot;

// 对比演示：同样面对「现在不能立刻改场景」的问题，两种延迟通道的写法
public partial class DeferredDemo : Node2D
{
    public override void _Ready()
    {
        GD.Print("[DeferredDemo] _Ready：开始排入延迟操作");

        // ---- 通道 1：Godot 内置延迟（MessageQueue，帧末 flush）----

        // 删除节点：QueueFree，标记后帧末释放
        Node2D bullet = GetNode<Node2D>("Bullet");
        bullet.QueueFree();

        // 延迟调用：Callable.From 包住 lambda，帧末执行
        Callable.From(() => GD.Print("[延迟调用] 帧末执行：安全地修改场景")).CallDeferred();

        // 延迟改属性：帧末再把 monitoring 设为 false
        Area2D area = GetNode<Area2D>("Area");
        area.SetDeferred("monitoring", false);

        // ---- 通道 2：自定义事件队列（数据驱动，下一帧 _Process 消费）----
        EventSystem.Instance.Enqueue(new GameEvent
        {
            Type = GameEventType.PlaySfx,
            Value = 3,
        });

        GD.Print("[DeferredDemo] _Ready：全部只是「排进去」，尚未执行");
    }

    public override void _Process(double delta)
    {
        // 自定义队列由 EventSystem 自己的 _Process 消费（此处略）
    }
}

// 两个通道的本质相同：都不在当前调用栈里立刻执行，而是放进一个队列等安全时机
// 区别：内置延迟是「动作」（调谁的方法/改谁的属性），自定义队列是「事件数据」`

const deferredCompareOutput = `[DeferredDemo] _Ready：开始排入延迟操作
[DeferredDemo] _Ready：全部只是「排进去」，尚未执行
[EventSystem] 消费事件：PlaySfx id=3
[延迟调用] 帧末执行：安全地修改场景
[SceneTree] 帧末处理 QueueFree：Bullet 移出场景树并释放`

const whenToUseDiagram = `需要延迟执行一件事
        │
        ├─ 只是「这个节点此刻不能动」？
        │    ├─ 改属性（monitoring / disabled / visible） ──► SetDeferred
        │    ├─ 调用某节点方法（一次性）                  ──► CallDeferred / Callable.From(...).CallDeferred()
        │    └─ 删除节点                                  ──► QueueFree()
        │
        └─ 需要「多个系统解耦 + 顺序可控 + 限流」？
             └─ 把结果写成事件数据 ──► 自定义 EventQueue
                  ├─ 伤害/死亡/掉落结算
                  ├─ 音效/飘字等表现层通知
                  └─ 输入层翻译出来的游戏事件/命令`

const infiniteLoopCode = `// ❌ 错误写法：没有预算、没有帧初快照，处理时又无条件入队同类事件
public override void _Process(double delta)
{
    while (!_queue.IsEmpty)              // 只要队列不空就一直消费
    {
        _queue.TryDequeue(out GameEvent evt);
        if (evt.Type == GameEventType.Damage)
        {
            // 每次处理都再入队一个 Damage：队列永远不空 → 卡死在这一帧
            _queue.TryEnqueue(new GameEvent
            {
                Type = GameEventType.Damage,
                TargetId = evt.TargetId,
                Value = 1,
            });
        }
    }
}

// ✅ 正确写法：帧初快照 + 预算（EventSystem._Process 的核心两行）
// int budget = Math.Min(_queue.Count, MaxEventsPerFrame);
// while (budget-- > 0 && _queue.TryDequeue(out GameEvent evt)) { Handle(evt); }`

const staleReferenceCode = `// ❌ 错误：事件直接持有 Node 引用
public struct BadEvent
{
    public Node Target;   // 入队后目标可能已被 QueueFree
    public int Value;
}

// 消费时：
// if (evt.Target is Enemy enemy) enemy.TakeDamage(evt.Value);
// → 目标先被 QueueFree，这里访问就报 "Object was deleted" / ObjectDisposedException

// ✅ 正确：事件只存 ID，节点通过注册表查找并校验有效性
public struct GoodEvent
{
    public int TargetId;
    public int Value;
}

// 消费时：
// if (_nodes.TryGetValue(evt.TargetId, out Node? node)
//     && IsInstanceValid(node)
//     && !node.IsQueuedForDeletion())
// {
//     ((Enemy)node).TakeDamage(evt.Value);
// }

// 补充：如果确实需要存引用，可存 WeakRef 或 ulong InstanceId：
// ulong id = node.GetInstanceId();
// GodotObject? obj = GodotObject.InstanceFromId(id); // 对象已释放时返回 null`
</script>

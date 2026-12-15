<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">对象池与内存优化：GC、缓存与按需加载</h1>
          <p class="text-sm text-slate-500 mt-1">少 new、少 GC 尖刺、少重复加载——把高频创建销毁的对象借还复用起来</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 5/8</span>
        </div>
      </div>
    </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要对象池 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要对象池：高频创建销毁与掉帧
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          射击游戏每秒钟会创建、销毁几十上百颗子弹、命中特效、伤害飘字；割草游戏每秒几百个掉落物与血条。
          如果你每次都 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate()</code> 一个节点、用完 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>，
          玩法逻辑可能只占 0.2ms，但内存分配和垃圾回收会让帧时间周期性飙升：
        </p>
        <div class="mb-4">
          <Code language="text" :code="gcHitchChart" title="📉 没有对象池时的帧时间抖动（示意）" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>对象池（Object Pool）</strong>的核心思想只有一句话：<strong>用完不销毁，清理状态后放回池子；下次要用直接取。</strong>
          高频对象只创建一次，之后在「活跃 ↔ 空闲」之间循环，既省掉创建/销毁成本，也让每帧分配趋近于 0。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适用</strong>：生命周期短、创建频繁、结构相似——子弹、特效、飘字、敌人投射物、掉落物、临时查询容器。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不适用</strong>：数量少且长期存在的对象（玩家、主摄像机、UI 根节点）、状态复杂且很难干净重置的对象——池化反而增加 bug。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先问瓶颈</strong>：不是所有卡顿都来自 GC。先看 Profiler，再决定有没有必要池化。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像虚拟列表的<b>节点复用</b>：滚动时不在 DOM 里不停 <code class="bg-purple-100 px-1 rounded text-xs font-mono">createElement</code>/<code class="bg-purple-100 px-1 rounded text-xs font-mono">remove</code>，而是把滑出屏幕的行节点回收，绑定新数据再放进来。
            也像 Node.js 连接池：建立 TCP 连接很贵，复用连接才快。</p>
        </aside>
      </section>

      <!-- 2. GC 与卡顿源 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          GC 与卡顿源：托管堆分配都在哪里发生
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 4 的 C# 运行在 .NET 运行时上。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">class</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 出来的引用类型对象都在<strong>托管堆</strong>上；
          当堆内存增长到阈值，GC 会触发回收，<strong>Stop-the-world 的 Gen0/Gen1 回收或大对象堆（LOH）回收会造成毫秒级卡顿</strong>。游戏最怕的不是平均耗时高，而是这种周期性尖刺。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分配来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么会分配</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">替代方案</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧 <code class="bg-slate-100 px-1 rounded text-xs font-mono">new</code> 对象</td><td class="px-4 py-2 border border-slate-200">每帧新建 <code class="bg-slate-100 px-1 rounded text-xs font-mono">List</code>/数组/事件参数/Vector 类对象</td><td class="px-4 py-2 border border-slate-200">字段复用缓冲；热路径用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">struct</code> 或池化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">装箱（Boxing）</td><td class="px-4 py-2 border border-slate-200">值类型转 <code class="bg-slate-100 px-1 rounded text-xs font-mono">object</code>/非泛型接口；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Dictionary&lt;int, int&gt;</code> 用非泛型 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IDictionary</code> 枚举</td><td class="px-4 py-2 border border-slate-200">泛型集合与泛型约束；避免 <code class="bg-slate-100 px-1 rounded text-xs font-mono">object</code> 中转</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LINQ / 闭包</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Where/Select/OrderBy/Any</code> 分配迭代器、委托、闭包类；<code class="bg-slate-100 px-1 rounded text-xs font-mono">FindAll</code> 等也分配列表</td><td class="px-4 py-2 border border-slate-200">热路径写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">for</code> 循环；委托缓存为字段/静态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字符串拼接 / 格式化</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">a + b</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">$"{x}"</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">ToString()</code> 每次生成新 string；数值 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ToString</code> 还伴随分配</td><td class="px-4 py-2 border border-slate-100 font-mono">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">StringBuilder</code> 复用；调试打印放在非热路径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点/场景实例化</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code> 创建原生节点 + C# 包装对象</td><td class="px-4 py-2 border border-slate-200">场景池 / 节点池复用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">资源重复加载</td><td class="px-4 py-2 border border-slate-200">每次生成子弹都 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.Load&lt;Texture2D&gt;()</code></td><td class="px-4 py-2 border border-slate-200">资源缓存字典；按需后台加载</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="allocSources" title="🔍 一眼看出哪行代码在分配" :hiddenToolbar="true" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            开派对时如果每来一波客人就买一批新杯子、用完立刻扔，家里垃圾袋（堆）很快堆满，你得停下来打包倒垃圾（GC 卡顿）。
            对象池就像把塑料杯洗干净循环用：垃圾少了，打扫频率自然低。但如果是<strong>一次性、用完就丢且不会再用的东西</strong>，硬留着洗干净反而是浪费——所以不是所有对象都值得池化。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不是所有分配都要消灭</strong><br/>
            加载关卡、打开菜单、切场景时分配几百 KB 完全没问题；真正伤帧率的是<strong>每帧都在发生的热路径分配</strong>。优化前先用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GC.GetTotalAllocatedBytes(precise: true)</code> 或 Godot Profiler 确认哪段代码在持续分配、是否真的触发了 GC 尖刺。</p>
        </aside>
      </section>

      <!-- 3. Godot Node 创建销毁与 QueueFree -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Godot Node 的创建销毁成本与 QueueFree 延迟
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里创建一个节点远不止 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 一个 C# 对象：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code> 要反序列化场景树、分配 C# 包装对象；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild()</code> 会触发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>、注册物理体、通知渲染与物理服务器。
          节点越复杂（带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CollisionShape2D</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code>、粒子、动画），创建和销毁越贵。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>QueueFree 是延迟删除</strong>：它只是把节点标记为「本帧结束后释放」，节点仍然留在场景树里，当帧还会收到回调；下一帧才真正摘除并销毁。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsQueuedForDeletion()</code> 可判断。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Free 是立即删除</strong>：在信号回调/物理回调里直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Free()</code> 可能让正在遍历它的引擎崩溃；除非明确知道安全，否则统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>已销毁节点的 C# 引用会抛异常</strong>：保存着已 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code> 节点的引用再访问字段/方法，会得到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectDisposedException</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NativeInstance</code> 失效——这也是池化「对象不能提前销毁」的原因。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>销毁也有成本</strong>：离开场景树、释放原生实例、解绑信号、C# 包装对象等待 GC 回收，量大时同样会造成尖刺。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="text" :code="queueFreeFlow" title="⏱️ 一帧内的创建 / 销毁时间线（示意）" :hiddenToolbar="true" />
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>子弹 / 飘字这类高频节点，<strong>创建一次、反复显隐</strong>：池化的节点始终留在场景树里，用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Visible</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetPhysicsProcess</code>、碰撞层开关控制启用，不要 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">AddChild</code>/<code class="bg-emerald-100 px-1 rounded text-xs font-mono">RemoveChild</code> 来回搬。</p>
        </aside>
      </section>

      <!-- 4. 对象池设计 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          对象池设计：预热 / 借还 / 容量 / Reset / 防重
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">一个能上线用的对象池，至少要考虑下面这些决策，而不是只准备一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue</code>：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">设计点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">预热（Prewarm）</td><td class="px-4 py-2 border border-slate-200">开局按预期峰值创建 N 个放入空闲栈</td><td class="px-4 py-2 border border-slate-200">避免战斗第一秒集中创建造成掉帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">借出 / 归还</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Borrow()</code> 取空闲或新建；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Return()</code> 重置后放回</td><td class="px-4 py-2 border border-slate-200">池子对调用方隐藏「新建还是复用」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">容量上限</td><td class="px-4 py-2 border border-slate-200">设置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">maxSize</code>，空闲栈最多保留上限数量</td><td class="px-4 py-2 border border-slate-200">防止泄漏 / 极端波次导致池子无限膨胀</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">拒绝还是扩容</td><td class="px-4 py-2 border border-slate-200">达上限时 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Borrow</code> 返回 null（拒绝），或允许少量临时扩容并计数告警</td><td class="px-4 py-2 border border-slate-200">子弹属于「可拒绝」：少发一颗比掉帧好；关键对象可扩容</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Reset 协议</td><td class="px-4 py-2 border border-slate-200">归还时（或借出时）统一清空速度、计时器、颜色、事件监听等状态</td><td class="px-4 py-2 border border-slate-200">池化最大 bug 来源：上次状态残留</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防重复归还</td><td class="px-4 py-2 border border-slate-200">记录对象是否在空闲集合里（<code class="bg-slate-100 px-1 rounded text-xs font-mono">HashSet&lt;T&gt;</code>），重复归还直接忽略</td><td class="px-4 py-2 border border-slate-200">同一个对象被归还两次 → 同一实例被借给两个玩法 → 灵异 bug</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生命周期 / 清空</td><td class="px-4 py-2 border border-slate-200">切关卡时释放池内节点；C# 纯对象池随场景对象一起丢弃</td><td class="px-4 py-2 border border-slate-200">防跨关卡残留引用与内存泄漏</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="poolDesignFlow" title="🔁 对象池的借还生命周期" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Reset 放在归还时还是借出时？</strong> 两边都行，但要固定一种协议。归还时重置更容易排查「忘清理」；借出时重置更能兜底防止「拿到脏对象」。
          关键不是时机，而是<strong>所有状态都必须被重置</strong>：位置、速度、伤害、寿命、可见性、碰撞开关、计时器、颜色、粒子是否在播放、Tween 是否结束、信号是否还连着。
        </p>
      </section>

      <!-- 5. 通用对象池 vs Godot 场景池 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          通用对象池 vs Godot 场景池
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同样是「池」，池子里装的东西不同，实现细节差别很大：一个装纯 C# 对象（伤害飘字数据、弹道数据），一个装场景树里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">泛型 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ObjectPool&lt;T&gt;</code></th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 场景 / 节点池</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">池内对象</td><td class="px-4 py-2 border border-slate-200">纯 C# 类（数据、结算上下文）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Node</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">Area2D</code> 等场景节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">创建方式</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Func&lt;T&gt;</code> 工厂委托 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">new T()</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate&lt;T&gt;()</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddChild</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">「激活」</td><td class="px-4 py-2 border border-slate-200">赋值字段即可，调用方持有引用</td><td class="px-4 py-2 border border-slate-200">位置、显隐、物理处理、碰撞层开关、加入「活跃列表」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">「回收」</td><td class="px-4 py-2 border border-slate-200">重置字段、放回栈</td><td class="px-4 py-2 border border-slate-200">隐藏、关闭碰撞与物理处理，<strong>留在场景树里</strong></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">信号 / 事件</td><td class="px-4 py-2 border border-slate-200">普通 C# event，注意解绑</td><td class="px-4 py-2 border border-slate-200"><strong>只在创建时连接一次</strong>（<code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code>），不能在每次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Spawn</code> 里重复 <code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">释放</td><td class="px-4 py-2 border border-slate-200">交给 GC，池清空即释放引用</td><td class="px-4 py-2 border border-slate-200">退出关卡/池销毁时对每个节点 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code></td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>信号重复连接是场景池的头号坑。</strong> 如果写成「每次 Spawn 时把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AreaEntered += OnHit</code>」：
          同一个子弹节点借还 5 次后，信号被连了 5 次，一次命中会触发 5 次回调（伤害 ×5，或者回收 5 次）。
          Godot 的 C# 信号用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code> 不会自动去重；正确做法是在节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里连接一次，节点复用期间不再连接。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 也是对象池：<code class="bg-teal-100 px-1 rounded text-xs font-mono">Get()</code>/<code class="bg-teal-100 px-1 rounded text-xs font-mono">Put()</code> 复用临时缓冲区，减少堆分配与 GC 压力；
            但它会被 GC 清空、不保证保留，所以<strong>只能当缓存，不能当有状态依赖的池</strong>。Godot 节点池同理：跨场景不保证存活，池的生命周期要跟着玩法对象走，并且每次取用都必须处于干净初始状态。</p>
        </aside>
      </section>

      <!-- 6. 缓存与按需加载 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          缓存与按需加载：资源复用、后台加载与场景流式加载
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>资源缓存</strong>：每个弹道/特效配置、贴图、音效只加载一次，放进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;string, Resource&gt;</code>（或按枚举键）按路径取用。注意 Godot 自带资源缓存，但 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> 仍有查找、类型转换与包装成本，热路径不要反复调。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>配置 / 数据复用</strong>：敌人属性表、技能配置、掉落表加载一次后共享只读实例；不要每个敌人都深拷贝一份配置，也不要每帧重建查询字典。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后台异步加载</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceLoader.LoadThreadedRequest(path)</code> 发起后台加载，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LoadThreadedGetStatus(path, progress)</code> 轮询状态（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InProgress</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Loaded</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Failed</code>），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Loaded</code> 后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LoadThreadedGet(path)</code> 取回资源。用于进关卡加载、Boss 出场预读、大贴图/音频。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>按需 / 流式加载</strong>：只加载玩家附近区块的场景或资源，远离后卸载并释放引用；小游戏可以用「需要时加载 + 缓存」代替一次性全载，减少启动时间和内存峰值。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>热路径零分配</strong>：复用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;T&gt;</code> 缓冲、数组、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StringBuilder</code>；数值计算用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">struct</code> 避免堆分配；排序比较器缓存为字段或静态委托；不在循环里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code>。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常用小资源</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Get&lt;T&gt;(path)</code> 同步加载并缓存</td><td class="px-4 py-2 border border-slate-200">不要在每帧 Spawn 里调用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">大资源 / 进入关卡</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">LoadThreadedRequest</code> + 轮询 + 进度条</td><td class="px-4 py-2 border border-slate-200">状态机要处理 Failed；加载路径不要重复发起</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">开放世界 / 大场景</td><td class="px-4 py-2 border border-slate-200">按区块流式加载与卸载</td><td class="px-4 py-2 border border-slate-200">防抖动：给加载/卸载留滞回距离</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配置表</td><td class="px-4 py-2 border border-slate-200">启动加载一次、全局只读共享</td><td class="px-4 py-2 border border-slate-200">运行时不要修改共享配置实例</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「资源缓存」和「对象池」分开：缓存解决「资源不重复加载」，对象池解决「实例不重复创建」。<strong>场景里模板节点被释放时，池要同步清空</strong>；切场景时清掉静态缓存中的场景资源引用，避免旧场景一直被静态字典拽着不放。</p>
        </aside>
      </section>

      <!-- 7. 热路径零分配 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          热路径零分配：复用容器、struct 与 StringBuilder
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          即使节点都池化了，只要每帧在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里继续 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List</code>、跑 LINQ、拼字符串，GC 尖刺仍然存在。热路径写法对照：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">会分配的写法 ❌</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">零分配写法 ✅</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">收集目标</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">var list = new List&lt;Enemy&gt;();</code></td><td class="px-4 py-2 border border-slate-200">字段缓冲区 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_hits.Clear()</code> 复用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">过滤 / 排序</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">enemies.Where(...).OrderByDescending(...)</code></td><td class="px-4 py-2 border border-slate-200">手写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">for</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">Sort(静态委托)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">委托 / 回调</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">list.Sort((a, b) =&gt; ...)</code> 在热点里写 lambda</td><td class="px-4 py-2 border border-slate-200">字段/静态 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Comparison&lt;T&gt;</code> 缓存一次</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">拼接日志</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">text += "-" + damage;</code></td><td class="px-4 py-2 border border-slate-200">复用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">StringBuilder</code>，<code class="bg-slate-100 px-1 rounded text-xs font-mono">Clear()</code> 再用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">临时事件数据</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">class HitInfo</code> 每次命中 new</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">readonly struct HitEvent</code> 存进 <code class="bg-slate-100 px-1 rounded text-xs font-mono">List&lt;HitEvent&gt;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">大数组临时用</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new float[1024]</code> 每帧</td><td class="px-4 py-2 border border-slate-200">字段数组；或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ArrayPool&lt;float&gt;.Shared.Rent</code> 用完还</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="zeroAllocMeasure" title="📏 量化验证：一帧分配了多少字节" :hiddenToolbar="true" />
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>测分配用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GC.GetTotalAllocatedBytes(precise: true)</code> 前后相减即可；稳定游戏循环里目标接近 0。注意 <strong>Debug 构建、编辑器调试器、首次 JIT</strong> 都可能额外分配，要拿 Release 版本在目标设备上测，并多跑几帧看稳定值。</p>
        </aside>
      </section>

      <!-- 8. 实战 1：泛型 ObjectPool -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot 实战 1：泛型 ObjectPool&lt;T&gt;（预热 / 容量 / 防重）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          完整可运行的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectPool.cs</code>：泛型约束 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">where T : class, IPoolable</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prewarm</code> 预热、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxSize</code> 容量上限、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashSet&lt;T&gt;</code> 防重复归还、归还时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForReuse()</code>。
          演示用「伤害飘字」数据对象，可直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code>，也可直接把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IPoolable</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectPool</code> 放进 Godot 项目。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="objectPoolCode" title="ObjectPool.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="objectPoolOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>前 3 次借出命中预热对象</strong>，第 4、5 次动态新建，第 6 次达到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxSize</code> 返回 null 并累计 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RejectCount</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重复归还被忽略</strong>：第二次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Return(a)</code> 因 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_idleSet.Contains(a)</code> 直接返回 false，不会再次重置或改变计数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>归还即重置</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a.Text</code> 被清空，下次借出的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">g</code> 是同一实例但处于干净状态。</span></li>
        </ul>
      </section>

      <!-- 9. 实战 2：Godot 子弹节点池 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          Godot 实战 2：PackedScene 子弹节点池
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          场景结构：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet.tscn</code> 根节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code>（脚本 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet.cs</code>，配 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CollisionShape2D</code>）；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletPool.tscn</code> 根节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>（脚本 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletPool.cs</code>，导出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletScene</code> 指向 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet.tscn</code>）。
          池里节点常驻场景树；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 只执行一次，所以信号只在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 连一次；回收用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code> 关碰撞，避免在物理回调里直接改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitoring</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletPoolCode" title="Bullet.cs + BulletPool.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>节点永不离开场景树</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 只触发一次，信号只连一次；池化节点靠 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Visible</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPhysicsProcess</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitoring</code> 开关控制，不反复 AddChild/RemoveChild。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>物理回调里延迟改状态</strong>：命中时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Deactivate()</code>，通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false)</code> 关闭碰撞；Godot 报「Can't change this state while flushing queries」就是忘了这步。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Expired 事件只连一次</strong>：创建节点时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">b.Expired += OnBulletExpired</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Deactivate</code> 里有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (!_active) return</code>，多重命中也不会重复回收。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>池满怎么处理</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Spawn</code> 返回 null，调用方跳过本次发射或降低射速；也可以设个更高的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxBullets</code> 并日志告警。</span></li>
        </ul>
      </section>

      <!-- 10. 实战 3：伤害结算零分配 + 资源缓存 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          Godot 实战 3：伤害结算零分配与资源按需加载
        </h2>
        <h3 class="text-md font-semibold text-slate-700 mb-2">① 伤害结算：复用事件缓冲、struct、静态比较器与 StringBuilder</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          每帧可能产生几百条伤害事件。下面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CombatSystem.cs</code> 把所有临时数据都放在字段容器里：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_events</code> 复用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;HitEvent&gt;</code>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HitEvent</code> 是值类型 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">struct</code>（存在 List 内部数组里不单独堆分配），排序委托是字段缓存，文本汇总用复用的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StringBuilder</code>。脚本挂在任意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 上即可运行，输出里的托管分配应为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0 B</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="combatSystemCode" title="CombatSystem.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="combatSystemOutput" title="📟 Output" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">② 资源缓存与后台按需加载</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceCache.cs</code> 是普通 C# 类（不是 Node），在游戏管理器里持有一个实例即可：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Get&lt;T&gt;(path)</code> 同步加载并缓存，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RequestAsync(path)</code> 发起后台加载，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里轮询 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryGetWhenReady&lt;T&gt;(path)</code>；就绪后调用方再用取到的贴图/场景/配置，加载期间主线程不卡。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="resourceCacheCode" title="ResourceCache.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>进度数组复用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_progress</code> 是字段，每次轮询传入同一个 Godot <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Array</code>，避免轮询本身制造垃圾。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>防重复请求</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_loading</code> 集合记录进行中的请求，同一路径不会反复发起；完成或失败后移除。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>失败处理</strong>：状态既不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InProgress</code> 也不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Loaded</code>（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Failed</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InvalidResource</code>）时返回 null 并移除记录，调用方走占位资源兜底。</span></li>
        </ul>
      </section>

      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与排查清单
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">归还时没重置状态</td><td class="px-4 py-2 border border-slate-200">新子弹继承旧速度/旧伤害，或旧特效还在播放、血条颜色不对</td><td class="px-4 py-2 border border-slate-200">Reset 覆盖全部字段并在归还/借出时固定调用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">归还后继续持有引用</td><td class="px-4 py-2 border border-slate-200">调用方拿着已归还对象继续改位置/血量，它已被借给别的玩法</td><td class="px-4 py-2 border border-slate-200">归还后立即把引用置 null；明确对象所有权</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">重复归还 / 重复回收</td><td class="px-4 py-2 border border-slate-200">同一对象在池里出现两次，被同时借给两个子弹</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_idleSet</code> 去重 + 回收前检查活跃标记</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">池无上限 / 泄漏</td><td class="px-4 py-2 border border-slate-200">只借不还或池无 maxSize，长时间游玩内存只增不减</td><td class="px-4 py-2 border border-slate-200">设 <code class="bg-slate-100 px-1 rounded text-xs font-mono">maxSize</code>；打印 idle/active/created 监控；切关卡清池</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">只在 Spawn 连信号</td><td class="px-4 py-2 border border-slate-200">节点第 2 次复用时信号重复连接，一次命中触发多次伤害</td><td class="px-4 py-2 border border-slate-200">在节点 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 里只连一次</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点池化了，数据还在分配</td><td class="px-4 py-2 border border-slate-200">子弹节点复用，但每帧 LINQ、new List、拼字符串，GC 尖刺照旧</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GC.GetTotalAllocatedBytes</code> 验证热路径分配≈0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">物理回调里直接关碰撞/删除</td><td class="px-4 py-2 border border-slate-200">Godot 报错 flush queries 期间不能修改物理状态</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">池化节点来回 Add/RemoveChild</td><td class="px-4 py-2 border border-slate-200">每次出队入树都触发 _EnterTree/_Ready 与物理注册，等于没池化</td><td class="px-4 py-2 border border-slate-200">节点常驻树中，用显隐和 process 开关控制</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不测量就全面池化</td><td class="px-4 py-2 border border-slate-200">代码复杂度上升，状态残留 bug 变多，帧率却没变</td><td class="px-4 py-2 border border-slate-200">先 Profiler 定位热点，再只优化真正高频的对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缓存了场景资源却不清理</td><td class="px-4 py-2 border border-slate-200">静态字典持有旧关卡贴图/场景，切关后内存不释放</td><td class="px-4 py-2 border border-slate-200">切换关卡/退出时清空对应缓存条目</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：优化顺序别搞反</strong><br/>
            先用 Profiler 找到「真正掉帧的那一帧」和「分配最多的函数」，再决定池化、缓存还是改算法。对象池会引入<strong>状态管理复杂度</strong>：每个可池化对象都要问清楚「它有哪些状态、谁负责重置、归还后谁还可能访问它」。如果对象数量本来就很少，池化收益可能不如一个 for 循环。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给池加统计面板（idle / active / created / rejected），给可池化对象写单元测试：归还→重置→再次借出后字段必须等于初始值；重复归还必须无效；超过 maxSize 必须拒绝。这几条能挡掉 90% 的池化 bug。</p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>卡顿来源</strong>：托管堆频繁分配触发 GC 尖刺；Godot 节点创建/销毁还包含反序列化、入树、物理注册与原生释放成本。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>QueueFree 是延迟的</strong>：当帧节点仍存在，下一帧才真正移除；已销毁节点不能继续访问。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象池核心</strong>：预热、借还、容量上限与拒绝策略、统一 Reset、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashSet</code> 防重复归还、生命周期结束时清池。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>场景池</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate</code> 节点常驻场景树；信号在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 只连一次；物理回调里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code> 关碰撞。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>缓存与按需加载</strong>：资源缓存字典避免重复 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LoadThreadedRequest</code> 后台加载 + 轮询状态；大场景按区块流式加载与卸载。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>热路径零分配</strong>：复用 List/数组/StringBuilder、struct、字段缓存的 Comparison；远离 LINQ、闭包、字符串拼接、每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用数据说话</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GC.GetTotalAllocatedBytes</code> 验证稳定帧分配≈0，Profiler 验证帧时间尖刺消失；不要凭感觉优化。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="text" :code="poolCheat" title="📋 对象池与内存优化速查表" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节进入渲染优化：同样要「少分配、少重建、只画该画的」，把批量绘制、裁剪、图集与渲染状态复用串起来看。
        </p>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-4-flocking'" text="← 上一节：群体行为" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-6-rendering'" text="下一节：渲染优化 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要对象池" },
  { id: "sec-2", name: "GC 与卡顿源" },
  { id: "sec-3", name: "Godot Node 创建销毁成本" },
  { id: "sec-4", name: "对象池设计" },
  { id: "sec-5", name: "通用对象池 vs 场景池" },
  { id: "sec-6", name: "缓存与按需加载" },
  { id: "sec-7", name: "热路径零分配" },
  { id: "sec-8", name: "Godot 实战：ObjectPool<T>" },
  { id: "sec-9", name: "Godot 实战：子弹节点池" },
  { id: "sec-10", name: "Godot 实战：伤害结算与资源缓存" },
  { id: "sec-11", name: "常见错误" },
  { id: "sec-12", name: "小结" },
]

const gcHitchChart = `没有对象池（每帧大量 new / Instantiate / QueueFree）：
帧时间
  33ms ┤                          ██
  16ms ┤ ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄ ██ ▄▄▄▄▄▄▄▄▄▄▄▄▄
   8ms ┤▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
       └──────────────────────────────────────────→ 时间
                              ↑ GC 触发（每几百帧一次），表现为周期性掉帧

有对象池 + 零分配热路径：
  16ms ┤▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
   8ms ┤
       └──────────────────────────────────────────→ 时间
       GC 几乎不触发，帧时间平稳`

const allocSources = `// ❌ 下面这些写法在每帧执行时都会产生托管堆分配：
var nearby = enemies.Where(e => e.IsAlive).ToList();  // 闭包 + 迭代器 + 新 List
nearby.Sort((a, b) => b.Hp.CompareTo(a.Hp));         // 每次调用新建 Comparison 委托
string label = "伤害 -" + damage;                      // 拼接生成新 string
object boxed = enemyId;                               // int -> object 装箱
var ctx = new HitContext { Target = e, Dmg = d };     // 引用类型对象每次 new
foreach (object x in (System.Collections.IEnumerable)myList) { } // 非泛型枚举装箱

// ✅ 等价的热路径写法：
_hits.Clear();                                        // 复用字段 List，不 new
for (int i = 0; i < enemies.Count; i++) if (enemies[i].IsAlive) _hits.Add(enemies[i]);
_hits.Sort(_byHpDesc);                                // Comparison 字段缓存一次
_sb.Clear().Append("伤害 -").Append(damage);          // 复用 StringBuilder
// int 直接传参/存 struct 字段，不转 object`

const queueFreeFlow = `假设第 N 帧发射一颗子弹并命中敌人：

[帧 N 开始]
  ├─ Instantiate(Bullet.tscn)   反序列化场景 + 创建 Area2D/CollisionShape2D + C# 包装
  ├─ AddChild(bullet)           触发 _EnterTree、_Ready；向物理服务器注册 Area2D
  ├─ 子弹飞行、进入敌人 Area2D → 命中信号
  ├─ QueueFree(bullet)          只打「待删除」标记；节点本帧仍在树中
  ├─ （命中回调结束后）其他逻辑仍可能访问它 → 必须检查 IsQueuedForDeletion()
[帧 N 结束]
  └─ 场景树 flush：真正移出树、释放原生节点与形状、C# 包装对象等待 GC
[后续某一帧]
  └─ GC 回收包装对象 / 堆上临时对象；若累积分配多，触发 GC → 帧时间尖刺

对象池版本：
  ├─ _Ready 时创建 64 颗子弹并隐藏，节点常驻场景树（一次性成本）
  ├─ 发射：从空闲栈取节点，设位置/速度，开 Monitoring，可见
  ├─ 命中：SetDeferred 关 Monitoring，隐藏，放回空闲栈
  └─ 全程无 Instantiate、无 AddChild/QueueFree、无新节点 → 无尖刺`

const poolDesignFlow = `                ┌──────────── 容量上限 maxSize ────────────┐
                ▼                                          │
   [ 空闲栈 idle ] ── Borrow() ──▶ [ 活跃 active ] ── Return() ─┤
        ▲   ▲                       (调用方持有引用)             │
        │   └──── 达到上限时拒绝：Borrow() 返回 null ◀──────────┘
        │
        └── 归还流程：
             1. 空对象？忽略
             2. 已在 idleSet 中（重复归还）？忽略
             3. 调用 ResetForReuse() 清空全部状态
             4. 放入 idle 栈与 idleSet，ActiveCount--
             5. 空闲数超过容量：不再保留（丢弃或留在池内不超 maxSize）
        预暖 Prewarm：开局创建 N 个对象直接放入空闲栈
        释放 Dispose/Clear：切关卡时清空栈、销毁节点、清 idleSet`

const zeroAllocMeasure = `// 在稳定循环里测一帧/一段逻辑的托管分配
long before = GC.GetTotalAllocatedBytes(precise: true);

RunOneFrame();   // 被测逻辑：伤害结算 / 邻近查询 / 弹幕更新

long after = GC.GetTotalAllocatedBytes(precise: true);
Console.WriteLine($"本次分配 = {after - before} B");

// 判读：
//   几百字节 ~ 几 KB：多半是 LINQ / 闭包 / 字符串 / 新 List
//   0 B：热路径已经做到零分配（注意排除首次 JIT 和日志打印本身）
// 建议在 Release 构建、目标设备上多次采样，看稳定态的数值`

const objectPoolCode = `using System;
using System.Collections.Generic;

public interface IPoolable
{
    void ResetForReuse();
}

public sealed class ObjectPool<T> where T : class, IPoolable
{
    private readonly Func<T> _factory;
    private readonly Stack<T> _idle = new();
    private readonly HashSet<T> _idleSet = new(); // 防重复归还
    private readonly int _maxSize;
    public int IdleCount => _idle.Count;
    public int ActiveCount { get; private set; }
    public int TotalCreated { get; private set; }
    public int RejectCount { get; private set; }

    public ObjectPool(Func<T> factory, int prewarm = 0, int maxSize = 128)
    {
        _factory = factory ?? throw new ArgumentNullException(nameof(factory));
        _maxSize = maxSize;
        for (int i = 0; i < prewarm; i++)
        {
            T item = _factory();
            TotalCreated++;
            _idle.Push(item);
            _idleSet.Add(item);
        }
    }

    public T Borrow()
    {
        T item;
        if (_idle.Count > 0)
        {
            item = _idle.Pop();
            _idleSet.Remove(item);
        }
        else
        {
            if (TotalCreated >= _maxSize) { RejectCount++; return null; } // 容量上限：拒绝
            item = _factory();
            TotalCreated++;
        }
        ActiveCount++;
        return item;
    }

    public bool Return(T item)
    {
        if (item == null) return false;
        if (_idleSet.Contains(item)) return false; // 重复归还：忽略
        item.ResetForReuse();
        _idle.Push(item);
        _idleSet.Add(item);
        ActiveCount--;
        return true;
    }
}

// ---------- 演示：伤害飘字数据对象（可直接 dotnet run） ----------
public sealed class DamagePopup : IPoolable
{
    public string Text = "";
    public float Life;
    public int ResetCount;
    public void ResetForReuse() { Text = ""; Life = 0f; ResetCount++; }
}

public static class PoolDemo
{
    public static void Main()
    {
        var pool = new ObjectPool<DamagePopup>(() => new DamagePopup(), prewarm: 3, maxSize: 5);
        Console.WriteLine($"预热后: 空闲={pool.IdleCount} 创建={pool.TotalCreated}");
        var a = pool.Borrow(); a.Text = "暴击 -120"; a.Life = 1.0f;
        var b = pool.Borrow(); b.Text = "中毒 -8"; b.Life = 2.0f;
        var c = pool.Borrow(); c.Text = "-15"; c.Life = 0.8f;
        var d = pool.Borrow(); d.Text = "-20"; d.Life = 0.5f; // 空闲耗尽，新建
        var e = pool.Borrow(); e.Text = "-30"; e.Life = 0.4f;
        var f = pool.Borrow(); // 达到 maxSize=5，拒绝
        Console.WriteLine($"借 6 次: 第 6 次={(f == null ? "null(拒绝)" : "对象")} 活跃={pool.ActiveCount} 创建={pool.TotalCreated} 拒绝={pool.RejectCount}");
        pool.Return(a);
        pool.Return(a); // 重复归还，忽略
        Console.WriteLine($"归还 a 两次后: 空闲={pool.IdleCount} 活跃={pool.ActiveCount} a.Text=\\"{a.Text}\\" 已Reset次数={a.ResetCount}");
        var g = pool.Borrow();
        Console.WriteLine($"再借一次复用 a: 同实例={ReferenceEquals(a, g)} Text=\\"{g.Text}\\" 活跃={pool.ActiveCount}");
        pool.Return(b); pool.Return(c); pool.Return(d); pool.Return(e); pool.Return(g);
        Console.WriteLine($"全部归还: 空闲={pool.IdleCount} 活跃={pool.ActiveCount} 总创建={pool.TotalCreated}");
    }
}`

const objectPoolOutput = `预热后: 空闲=3 创建=3
借 6 次: 第 6 次=null(拒绝) 活跃=5 创建=5 拒绝=1
归还 a 两次后: 空闲=1 活跃=4 a.Text="" 已Reset次数=1
再借一次复用 a: 同实例=True Text="" 活跃=5
全部归还: 空闲=5 活跃=0 总创建=5`

const bulletPoolCode = `using System;
using System.Collections.Generic;
using Godot;

public partial class Bullet : Area2D
{
    public event Action<Bullet> Expired; // 由池在创建时连接一次
    public Vector2 Velocity;
    public float Damage, Life;
    private bool _active;

    public override void _Ready()
    {
        // 节点只 _Ready 一次：信号在这里连一次，绝不在 Spawn 里重复 +=
        BodyEntered += OnBodyEntered;
        AreaEntered += OnAreaEntered;
    }

    private void OnBodyEntered(Node2D body) { if (_active) Deactivate(); }
    private void OnAreaEntered(Area2D area) { if (_active) Deactivate(); }

    public void Activate(Vector2 pos, Vector2 velocity, float damage, float life)
    {
        GlobalPosition = pos; Velocity = velocity; Damage = damage; Life = life;
        _active = true; Visible = true;
        SetDeferred("monitoring", true);
    }

    public override void _PhysicsProcess(double delta)
    {
        if (!_active) return;
        float dt = (float)delta;
        GlobalPosition += Velocity * dt;
        Life -= dt;
        if (Life <= 0f) Deactivate();
    }

    public void Deactivate()
    {
        if (!_active) return;
        _active = false; Visible = false;
        // 物理回调中不能直接改 Monitoring，必须延迟
        SetDeferred("monitoring", false);
        Expired?.Invoke(this);
    }
}

public partial class BulletPool : Node2D
{
    [Export] public PackedScene BulletScene;
    [Export] public int Prewarm = 64;
    [Export] public int MaxBullets = 300;
    private readonly Stack<Bullet> _idle = new();
    private readonly HashSet<Bullet> _idleSet = new();
    private int _total;

    public override void _Ready()
    {
        for (int i = 0; i < Prewarm; i++)
        {
            Bullet b = CreateBullet();
            b.Visible = false;
            b.SetPhysicsProcess(false);
            b.Monitoring = false;
            _idle.Push(b); _idleSet.Add(b); // 预热节点留在场景树里
        }
    }

    private Bullet CreateBullet()
    {
        Bullet b = BulletScene.Instantiate<Bullet>();
        AddChild(b);
        b.Expired += OnBulletExpired; // 每个节点只连一次
        _total++;
        return b;
    }

    private void OnBulletExpired(Bullet b)
    {
        if (!_idleSet.Add(b)) return; // 已在空闲池中：忽略重复回收
        b.SetPhysicsProcess(false);
        _idle.Push(b);
    }

    public Bullet Spawn(Vector2 pos, Vector2 velocity, float damage, float life)
    {
        Bullet b;
        if (_idle.Count > 0)
        {
            b = _idle.Pop();
            _idleSet.Remove(b);
        }
        else if (_total < MaxBullets) b = CreateBullet(); // 未达上限：扩容新建
        else return null; // 达上限：拒绝本次发射（调用方跳过或降频）
        b.Activate(pos, velocity, damage, life);
        b.SetPhysicsProcess(true);
        return b;
    }
}`

const combatSystemCode = `using System;
using System.Collections.Generic;
using System.Text;
using Godot;

public partial class CombatSystem : Node
{
    private struct HitEvent { public int TargetId; public float Damage; public bool Crit; }
    private readonly List<HitEvent> _events = new(256);
    private readonly StringBuilder _sb = new(512);
    private readonly Comparison<HitEvent> _byDamageDesc = (a, b) => b.Damage.CompareTo(a.Damage);
    private readonly Random _rng = new(1234);
    private static readonly string[] TypeNames = { "物理", "火焰", "冰霜", "毒素" };

    public override void _Ready()
    {
        _events.Capacity = 512; // 容量一次到位，避免运行中扩容拷贝
        RunFrameDemo();
    }

    // 模拟一帧伤害结算：全部复用字段容器，不 new、不 LINQ
    public void RunFrameDemo()
    {
        long before = GC.GetTotalAllocatedBytes(precise: true);
        _events.Clear();
        for (int i = 0; i < 256; i++)
        {
            _events.Add(new HitEvent
            {
                TargetId = _rng.Next(0, 40),
                Damage = _rng.Next(10, 200),
                Crit = _rng.Next(0, 5) == 0,
            });
        }
        _events.Sort(_byDamageDesc); // 字段委托：不捕获变量、不分配
        _sb.Clear();
        for (int i = 0; i < _events.Count; i++)
        {
            HitEvent e = _events[i];
            if (e.Crit) e.Damage *= 2f;
            string type = TypeNames[Mathf.Abs(e.TargetId) % TypeNames.Length];
            _sb.Append(type).Append("命中#").Append(e.TargetId)
               .Append(" -").Append((int)e.Damage).Append('\\n');
        }
        long after = GC.GetTotalAllocatedBytes(precise: true);
        GD.Print($"[Combat] 事件 {_events.Count} | 文本摘要 {_sb.Length} 字符 | 托管分配 {after - before} B");
    }
}`

const combatSystemOutput = `[Combat] 事件 256 | 文本摘要 3156 字符 | 托管分配 0 B`

const resourceCacheCode = `using System.Collections.Generic;
using Godot;

public sealed class ResourceCache
{
    private readonly Dictionary<string, Resource> _cache = new();
    private readonly HashSet<string> _loading = new();
    private readonly Godot.Collections.Array _progress = new(); // 轮询复用，不每次 new

    // 同步加载：同一路径只加载一次
    public T Get<T>(string path) where T : Resource
    {
        if (_cache.TryGetValue(path, out Resource cached)) return (T)cached;
        T res = GD.Load<T>(path);
        if (res != null) _cache[path] = res;
        return res;
    }

    // 发起后台加载：不阻塞主线程；加载中不会重复发起
    public bool RequestAsync(string path)
    {
        if (_cache.ContainsKey(path) || _loading.Contains(path)) return false;
        if (ResourceLoader.LoadThreadedRequest(path, "", useSubThreads: true) != Error.Ok) return false;
        _loading.Add(path);
        return true;
    }

    // 在 _Process 里轮询：Loaded 后取回并缓存，InProgress 返回 null
    public T TryGetWhenReady<T>(string path) where T : Resource
    {
        if (_cache.TryGetValue(path, out Resource cached)) return (T)cached;
        if (!_loading.Contains(path)) return null;
        ResourceLoader.ThreadLoadStatus status = ResourceLoader.LoadThreadedGetStatus(path, _progress);
        if (status == ResourceLoader.ThreadLoadStatus.InProgress) return null;
        _loading.Remove(path);
        if (status != ResourceLoader.ThreadLoadStatus.Loaded) return null; // Failed / InvalidResource
        Resource res = ResourceLoader.LoadThreadedGet(path);
        if (res == null) return null;
        _cache[path] = res;
        return res as T;
    }

    public void Clear() { _cache.Clear(); _loading.Clear(); }
}`

const poolCheat = `┌────────────────────┬────────────────────────────────────────────────────┐
│ 问题                │ 做法                                               │
├────────────────────┼────────────────────────────────────────────────────┤
│ 高频创建/销毁节点    │ 场景池：常驻场景树，显隐 + Monitoring + 物理开关    │
│ 高频纯数据对象       │ 泛型 ObjectPool<T> + IPoolable 重置协议             │
│ 容量与超额           │ 预热 prewarm、上限 maxSize、拒绝计数 / 告警         │
│ 重复归还 / 重复回收  │ HashSet 记录空闲对象；活跃标记防重复 Deactivate     │
│ 信号重复触发         │ 节点 _Ready 里只连一次，不在 Spawn 里 +=            │
│ 物理回调里改碰撞     │ SetDeferred("monitoring", false)         │
│ 每帧 List/LINQ/字符串│ 复用字段缓冲、struct、静态比较器、StringBuilder     │
│ 资源重复加载         │ Dictionary 缓存；大资源 LoadThreadedRequest + 轮询  │
│ 大世界一次性加载     │ 按区块流式加载与卸载，留滞回距离防抖动              │
│ 验证是否有效         │ GC.GetTotalAllocatedBytes ≈ 0；Profiler 看尖刺消失   │
└────────────────────┴────────────────────────────────────────────────────┘`
</script>

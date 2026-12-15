<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">状态模式与状态机（State / FSM / HFSM）</h1>
          <p class="text-sm text-slate-500 mt-1">把角色的「现在在干嘛」从满地 if/switch 里解放出来——状态、事件、转移、动作与完整生命周期</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 架构与组织 · 3/4</span>
        </div>
      </div>
    </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />
      <!-- 1. 状态机是什么 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span> 状态机是什么：状态、事件、转移、动作</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">游戏角色几乎每时每刻都处在某个<strong>有限状态</strong>里：站立、奔跑、跳跃、下落、冲刺、受击、死亡。 同一套按键在不同状态下做完全不同的事——按「跳」在站立时起跳，在空中无效，在受击时被锁死。 <strong>有限状态机（FSM, Finite State Machine）</strong>就是描述这组规则的模型，它由四个要素组成：</p>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要素</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">平台跳跃例子</th> </tr> </thead> <tbody class="text-slate-600"> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态 State</td> <td class="px-4 py-2 border border-slate-200">当前所处的一种模式，同一时刻只有一个</td> <td class="px-4 py-2 border border-slate-200">Idle / Run / Jump / Fall / Dash</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件 Event</td> <td class="px-4 py-2 border border-slate-200">触发变化的外部输入或内部条件</td> <td class="px-4 py-2 border border-slate-200">按跳跃键、离地、落地、按冲刺、计时结束</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">转移 Transition</td> <td class="px-4 py-2 border border-slate-200">「在 A 状态遇到事件 E 就切到 B」的规则</td> <td class="px-4 py-2 border border-slate-200">Idle + 按下跳跃 → Jump</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">动作 Action</td> <td class="px-4 py-2 border border-slate-200">进入、停留、离开状态时做的事</td> <td class="px-4 py-2 border border-slate-200">Enter 播动画；Update 施加重力；Exit 清速度</td></tr> </tbody> </table> </div>
        <div class="mb-4"><Code language="text" :code="fsmDiagram" title="🧭 玩家平台状态机（简化）" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">严格的状态机还有两条性质：<strong>确定性</strong>（同一状态 + 同一事件只走向唯一确定的下一状态）和 <strong>排他性</strong>（同一时刻只有一个当前状态；后文 HFSM 允许「父状态 + 子状态」同时生效）。</p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> FSM 像前端的<strong>有限状态组件</strong>：播放器有 <code class="bg-purple-100 px-1 rounded text-xs font-mono">idle / loading / playing / error</code>； <code class="bg-purple-100 px-1 rounded text-xs font-mono">useReducer</code> 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(state, event) =&gt; nextState</code> 就是转移表； <code class="bg-purple-100 px-1 rounded text-xs font-mono">onEnter / onExit</code> 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">watch</code> 在切换时清理旧监听、挂新监听。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 订单状态机（待支付 → 已支付 → 已发货 → 已完成 / 已取消）是同一模型：<code class="bg-teal-100 px-1 rounded text-xs font-mono">map[State]map[Event]State</code> 校验合法流转。 后端由请求驱动，游戏由每帧输入 + 物理条件驱动，本质都是「状态 × 事件 → 下一状态」。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 状态机像<strong>自动售货机</strong>：投币（事件）从「待机」进入「已投币」，按选择键进入「出货」，取货后回「待机」。 在「待机」时按选择键没反应——不是 bug，而是当前状态不接受该事件。角色在受击硬直里按跳跃没反应同理。</p></aside>
      </section>
      <!-- 2. if/switch 状态爆炸 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span> if/switch 状态爆炸：为什么简单写法会失控</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">最常见的起手式是「一个枚举 + 一个 switch + 一堆 if」。2~3 个状态时很直观，但每增加一个状态， 分支之间就会<strong>两两相乘</strong>，维护成本指数级上升：</p>
        <div class="mb-4"><Code language="csharp" :code="switchSpaghetti" title="❌ Player.cs（switch 写法）" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>条件散落</strong>：同一个「冷却好了才能冲刺」在 Idle / Run / Jump 各抄一遍，改漏一处就是隐蔽 bug。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>进入/退出粘在判断里</strong>：换状态、播动画、重置计时器、回滚速度全靠人肉记得写全。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>同一状态逻辑被撕成三块</strong>：初始化、每帧判断、退出清理分散在 switch 不同位置，读代码要在脑中拼图。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>违反开闭原则</strong>：加一个状态要改枚举、加分支、再回头改旧状态的切换条件，越改越不敢动。</span> </li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 注意：不要用一堆 bool 凑状态</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">isJumping / isDashing / isHurt</code> 可以同时为 true，出现「冲刺中又跳又受击」的非法组合，只能再加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (!isHurt &amp;&amp; !isDashing)</code> 补救。状态机用<strong>单一当前状态</strong>从结构上消灭非法组合。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>只有 2~3 个状态、没有 Enter/Exit 逻辑的小物件（门、开关），bool 或 switch 完全够用。 当状态开始互相纠缠、需要成对的进入/退出清理时，再上状态机，避免过度设计。</p></aside>
      </section>
      <!-- 3. State 模式与表驱动状态机 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span> 两种主流落法：State 模式 vs 表驱动状态机</h2>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">State 模式（面向对象）</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表驱动状态机（数据驱动）</th> </tr> </thead> <tbody class="text-slate-600"> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心载体</td> <td class="px-4 py-2 border border-slate-200">每个状态一个类，实现 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Enter/Update/Exit</code></td> <td class="px-4 py-2 border border-slate-200">枚举 + 转移表（字典 / 二维表）</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">逻辑位置</td> <td class="px-4 py-2 border border-slate-200">分散在各状态类的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Update</code>，天然内聚</td> <td class="px-4 py-2 border border-slate-200">转移规则在表里，行为集中在一个 switch 或处理器表</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合场景</td> <td class="px-4 py-2 border border-slate-200">行为差异大、Enter/Exit 复杂（玩家角色、Boss）</td> <td class="px-4 py-2 border border-slate-200">状态多但行为短、规则要一眼看全（小怪 AI、机关）</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">扩展状态</td> <td class="px-4 py-2 border border-slate-200">新增一个类 + 在相应位置登记</td> <td class="px-4 py-2 border border-slate-200">加枚举值 + 加表项；漏登记需默认拒绝并警告</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态局部数据</td> <td class="px-4 py-2 border border-slate-200">状态类自己的字段，Enter 里重置</td> <td class="px-4 py-2 border border-slate-200">需额外计时器字段或状态上下文</td></tr> </tbody> </table> </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">State 模式：每个状态一个类</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">抽象基类定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enter() / Update(dt) / Exit()</code>，每个状态一个子类； 实体只持有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CurrentState</code>，每帧转发 Update，由状态机统一执行「Exit 旧 → 换引用 → Enter 新」。</p>
        <div class="mb-4"><Code language="csharp" :code="statePatternSkeleton" title="✅ State 模式骨架" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">表驱动状态机：枚举 + 转移表</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">行是当前状态、列是事件、格子里是下一状态。逻辑只写一次「查表 → 切换」，新增规则就是加一行，整张状态图一眼可见：</p>
        <div class="mb-4"><Code language="text" :code="transitionTableDiagram" title="🧾 转移表（敌人 AI 示例）" :hiddenToolbar="true" /></div>
        <div class="mb-4"><Code language="csharp" :code="tableDrivenSketch" title="✅ 表驱动核心" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>两种写法常混用：<strong>转移规则用表集中管理，状态行为用类内聚</strong>。 用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Dictionary&lt;(State, Event), State&gt;</code> 管「谁能切到哪」，每个状态每帧做的事仍写在各自 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Update()</code> 里——既不散落，也保留内聚。</p></aside>
      </section>
      <!-- 4. HFSM 分层状态机 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span> 分层状态机 HFSM：地面 / 空中 / 受击</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">状态变多后，很多状态共享同一批行为：Idle、Run、Dash 都「在地面上」，Jump、Fall 都「在空中」； <strong>受击 Hurt</strong> 无论地面还是空中都应能打断当前动作。把共同行为抽成<strong>父状态</strong>、下面挂<strong>子状态</strong>，就是<strong>分层状态机（HFSM）</strong>：</p>
        <div class="mb-4"><Code language="text" :code="hfsmDiagram" title="🌳 玩家 HFSM 分层结构" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">规则有两条：① <strong>事件冒泡</strong>——先给最内层子状态处理，处理不了就上报父状态； ② <strong>最近公共祖先（LCA）</strong>——切换时只退出「当前到 LCA 以下」的路径、只进入「LCA 以下到目标」的路径，共享父状态不重复 Enter/Exit。 例如 Run → Jump 要 Exit Run、Exit Ground、Enter Air、Enter Jump；Jump → Fall 都在 Air 下，只 Exit Jump、Enter Fall。</p>
        <div class="mb-4"><Code language="csharp" :code="hfsmPseudo" title="✅ 父状态承载共享行为（示意）" /></div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> HFSM 像公司的<strong>组织架构</strong>：CEO 下分技术部、市场部（父状态），部门下是小组（子状态）。 「发工资」通知由部门统一处理（父状态公共逻辑）；「申请电脑」先找小组，处理不了逐级上报（事件冒泡）。 跨组调动只办离开/加入手续，共用的部门流程不用重走（LCA）。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 注意：层级不是越深越好</strong><br/> 2~3 层（根 → 地面/空中/受击 → 具体状态）已覆盖大多数角色控制。层级过深会让「事件冒泡给谁」「公共祖先怎么算」难以追踪。 若出现「一个状态需要两个父状态」，说明你需要<strong>多个状态机并行组合</strong>（移动状态机 + 动画状态机），而不是无限加深的树。</p></aside>
      </section>
      <!-- 5. 生命周期与动画同步 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span> 状态切换生命周期：Enter / Update / Exit 与动画同步</h2>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>切换时</strong>：Exit 旧状态（停计时器、关无敌帧、清速度、退订事件）→ 换状态引用 → Enter 新状态（播动画、重置计数器）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>每帧</strong>：只调用当前状态的 Update(dt)；满足条件时向状态机<strong>请求</strong>切换，而不是直接改引用。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>切完立刻 return</strong>：旧状态 Update 的后半段不能再按旧假设执行；推荐把切换放进待切换队列并在帧末统一应用。</span> </li>
        </ol>
        <div class="mb-4"><Code language="text" :code="lifecycleDiagram" title="⏱️ 一次状态切换的时间线" :hiddenToolbar="true" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">动画与逻辑状态如何同步</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>逻辑推着动画走</strong>：状态 Enter 时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayAnim("jump")</code>，动画只做表现；适合状态与动画一一对应。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>动画播完通知逻辑</strong>：攻击/受击这类时长由动画决定的状态，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer.AnimationFinished</code> 或 CallMethod 轨道发事件，状态机收到再切走，避免逻辑提前打断动画。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>只让一个源头决定动画</strong>：要么状态切动画，要么动画切状态；两处都写结束条件，必现「动画没播完就切走」或「逻辑迟迟不切换」。</span> </li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 像 store 状态与 CSS transition：<code class="bg-purple-100 px-1 rounded text-xs font-mono">isLoading = true</code> 时启动 spinner，切回 false 必须在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onUnmounted</code> / cleanup 里取消定时器与监听。 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Enter</code> ≈ 启动副作用，<code class="bg-purple-100 px-1 rounded text-xs font-mono">Exit</code> ≈ cleanup，<code class="bg-purple-100 px-1 rounded text-xs font-mono">Update</code> ≈ 每帧回调。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Enter/Exit 像 Go 里成对的资源管理：进入时 <code class="bg-teal-100 px-1 rounded text-xs font-mono">time.NewTicker</code>，离开必须 <code class="bg-teal-100 px-1 rounded text-xs font-mono">timer.Stop()</code>，否则泄漏。 事件冒泡则像中间件链：处理不了就 <code class="bg-teal-100 px-1 rounded text-xs font-mono">return false</code> 交给上层。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>待切换队列 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_pending</code> 还能顺便解决「信号回调里重入切换」：Update 里只写队列，帧末物理逻辑末尾统一 Exit/Enter，天然保证一帧最多一次完整切换。</p></aside>
      </section>
      <!-- 6. Godot C# 实现要点 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span> Godot C# 实现要点：_PhysicsProcess 驱动与 [Signal] 状态变化</h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>驱动放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess(double delta)</code></strong>：涉及碰撞体、移动、AI 追击的逻辑应在固定 60Hz 物理帧执行；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(float)delta</code> 传给状态机 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Update(dt)</code>，统一按秒计时。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>初始化放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code></strong>：此时能 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> 取到 AnimationPlayer / Sprite2D，预建状态实例，再进入初始状态。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>状态变化用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 广播</strong>：委托名必须以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventHandler</code> 结尾，源生成器产出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalName.StateChanged</code>；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal(SignalName.StateChanged, name)</code> 发出，UI、音效、调试面板用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code> 订阅。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>信号参数用基础类型</strong>：传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string</code> 状态名或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code>，跨 GDScript 互操作最稳妥。</span> </li>
        </ul>
        <div class="mb-4"><Code language="csharp" :code="godotSignalDemo" title="✅ Godot C# 状态变化信号（最小示例）" /></div>
        <div class="mb-4"><Code language="bash" :code="godotSignalOutput" title="📟 Output" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 注意：信号回调里不要直接改状态</strong><br/> 订阅者若在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">StateChanged</code> 回调里调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ChangeState</code>，会在旧状态 Exit 尚未完成时重入切换，顺序彻底错乱。 订阅者只做<strong>表现层反应</strong>（HUD、音效、颜色）；需要联动逻辑时用标记或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code> 延迟。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> <code class="bg-teal-100 px-1 rounded text-xs font-mono">[Signal]</code> 像 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context</code> 取消通知或 channel 广播：通过明确接口发布事实，而不是让外部每帧轮询。 区别是 Godot 信号<strong>同步</strong>调用所有订阅者，所以要像对待回调重入一样小心。</p></aside>
      </section>
      <!-- 7. 完整示例：玩家平台状态机 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span> 完整示例 1：玩家平台状态机（Idle / Run / Jump / Fall / Dash）</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">挂到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code> 上的完整实现；子节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer</code>， 动画名与状态同名（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">idle / run / jump / fall / dash</code>）。 状态机使用<strong>延迟切换队列</strong>，所有状态在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里预创建复用，状态变化通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 广播（带打印方便观察）。</p>
        <div class="mb-4"><Code language="csharp" :code="playerFsmCode" title="Player.cs（状态基类 + 状态机 + 5 个状态 + Player）" /></div>
        <div class="mb-4"><Code language="bash" :code="playerFsmOutput" title="📟 Output（跑 → 跳 → 落 → 冲刺）" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Idle</strong>：Enter 清零水平速度并播 idle；Update 施加垂直重力，检测踩空、冲刺、跳跃、移动输入。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Run / Jump / Fall</strong>：Run 按输入给水平速度；Jump 在 Enter 设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">JumpVelocity</code>，竖直速度 ≥ 0 时切 Fall；Fall 落地后按是否有输入切 Run 或 Idle。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Dash</strong>：Enter 重置计时器、忽略重力按朝向冲刺；计时结束按是否在地面切 Fall / Run / Idle；Exit 让残余速度衰减。</span> </li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>状态对象会被复用，所以所有局部状态（计时器、阶段计数）必须在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Enter()</code> 里重置，不能在构造函数里赋值； 被本状态改过的全局量（如重力、碰撞层、速度倍率）在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Exit()</code> 里恢复，成对管理最不容易漏。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>冲刺这类一次性动作，结束条件只选一处：要么在状态 Update 里用计时器，要么监听 <code class="bg-blue-100 px-1 rounded text-xs font-mono">AnimationFinished</code>。 计时器响应更可控，事件驱动更贴美术时长；两处都写就会出现「动画没播完就切走」或「计时到了迟迟不切」。</p></aside>
      </section>
      <!-- 8. 完整示例：敌人 AI 状态机 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span> 完整示例 2：敌人 AI 状态机（巡逻 / 追击 / 攻击 / 受击 / 死亡）</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">AI 状态机的输入不是按键，而是<strong>感知结果</strong>（玩家距离、可见性）和<strong>计时器</strong>。 此例重点演示两个细节：<strong>全局打断状态</strong>（Hurt / Dead 可从任意状态进入）与<strong>终态锁死</strong>（Dead 后拒绝一切切换）。 子节点：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AttackArea (Area2D)</code>；场景里需有名为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code> 的节点。</p>
        <div class="mb-4"><Code language="text" :code="enemyAiDiagram" title="🧭 敌人 AI 状态图" :hiddenToolbar="true" /></div>
        <div class="mb-4"><Code language="csharp" :code="enemyAiCode" title="Enemy.cs（状态基类 + 状态机 + 5 个状态 + Enemy）" /></div>
        <div class="mb-4"><Code language="bash" :code="enemyAiOutput" title="📟 Output" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Hurt 是打断状态</strong>：外部 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code> 不管当前在 Patrol 还是 Attack 都切 Hurt，效果等价于 HFSM 中挂在根下的顶层状态。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不记「上一状态」</strong>：Hurt 结束后按当前感知重新决定去 Chase 或 Patrol，避免恢复到一个已失效的旧上下文。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Dead 是终态</strong>：Enter 停物理处理、关攻击判定区、播放死亡动画；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Lock()</code> 后状态机拒绝任何切换。</span> </li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 注意：受击打断要防「无限硬直」</strong><br/> 每次受击都切回 Hurt 并重置计时器，玩家高攻速连击会让敌人永远动不了。常见做法：Hurt 期间短暂无敌，或只在一段时间内允许再次打断； 另外要明确「硬直中再次受击是否刷新时间」，并在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Enter()</code> 里重置计时器。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 像前端的<strong>表单提交状态机</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">pristine → validating → error / submitting → success</code>。 「用户离开页面」是类似 Hurt 的全局打断；<code class="bg-purple-100 px-1 rounded text-xs font-mono">success</code> 是终态，不能再回到 <code class="bg-purple-100 px-1 rounded text-xs font-mono">submitting</code>。 XState 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">after</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">onDone</code> 对应这里的计时器与结束事件。</p></aside>
      </section>
      <!-- 9. 完整示例：轻量状态机接口与表驱动 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span> 完整示例 3：轻量通用状态机接口 + 表驱动实现</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">项目里有很多小对象（小怪、炮塔、机关、门、宝箱）时，抽一个通用内核更划算： <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IState</code> 接口 + 泛型 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StateMachine&lt;TState&gt;</code>， 转移规则用<strong>枚举 + 转移表</strong>声明。前半部分是可复用内核与一个炮塔状态示例：</p>
        <div class="mb-4"><Code language="csharp" :code="lightweightMachineCode" title="StateMachine.cs（接口 + 泛型内核 + 炮塔状态）" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">后半部分是表驱动控制器：转移表 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;(BotState, BotEvent), BotState&gt;</code> 定义整张图， <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Fire(event)</code> 查不到就说明该事件在当前状态不合法，忽略并警告；事件在帧末统一消费，避免行为代码中重入切换。</p>
        <div class="mb-4"><Code language="csharp" :code="tableControllerCode" title="Bot.cs（表驱动使用示例）" /></div>
        <div class="mb-4"><Code language="bash" :code="tableDrivenOutput" title="📟 Output" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>对外发 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[Signal]</code> 时传 <code class="bg-blue-100 px-1 rounded text-xs font-mono">state.ToString()</code> 或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">(int)state</code> 最稳妥。 以后若想做成数据驱动（JSON / Resource 配置表），把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">(State, Event)</code> 换成字符串键即可，逻辑层几乎不用改。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选型口诀——行为复杂、Enter/Exit 多 → <strong>状态类</strong>；状态多但行为短、规则要一眼看全 → <strong>表驱动</strong>； 两者都想要 → <strong>状态类 + 转移表混合</strong>。不要为了统一把简单的门/开关也套上 5 个类。</p></aside>
      </section>
      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span> 常见错误：框架对了，却败在细节</h2>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th> </tr> </thead> <tbody class="text-slate-600"> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">转移条件多处散落</td> <td class="px-4 py-2 border border-slate-200">同一条件在多个状态各写一遍，出现「奔跑能冲刺、站立不能」</td> <td class="px-4 py-2 border border-slate-200">共享转移放父状态，或统一查转移表</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">忘记清理旧状态</td> <td class="px-4 py-2 border border-slate-200">冲刺速度残留、无敌帧不消、攻击判定区一直开着</td> <td class="px-4 py-2 border border-slate-200">成对写 Enter/Exit，Exit 恢复被改动的全局量</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态类每帧 new</td> <td class="px-4 py-2 border border-slate-200">频繁托管分配，GC 尖峰、帧率抖动，移动端明显</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 预创建复用，Enter 重置数据</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件重入</td> <td class="px-4 py-2 border border-slate-200">Update/信号回调里再次切状态，Exit 未完成又 Enter</td> <td class="px-4 py-2 border border-slate-200">延迟切换队列、回调只做表现层、同状态忽略</td></tr> <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">动画与逻辑不同步</td> <td class="px-4 py-2 border border-slate-200">逻辑已落地动画还在空中；攻击动画被提前切断</td> <td class="px-4 py-2 border border-slate-200">单一源头决定动画，或用动画结束事件驱动切换</td></tr> </tbody> </table> </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 注意：new 状态与重入是隐形杀手</strong><br/> 60 个敌人每帧切一次状态就是每秒 3600 次小对象分配，GC 停顿会让帧率锯齿；正确做法是在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready()</code> 预建全部状态。 重入事故链也很典型：<code class="bg-amber-100 px-1 rounded text-xs font-mono">TakeDamage</code> → 切 Hurt → <code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal(StateChanged)</code> → HUD 回调又调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">TakeDamage</code>。 硬纪律：<strong>ChangeState 只允许在 Update 或明确输入入口调用，信号回调里禁止切换状态</strong>。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 事件重入在前端同样常见：Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">watch</code> 里又改被监听的数据，或异步回调在组件卸载前后继续改状态。 解法一致：把状态切换收敛到单一入口（像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">nextTick</code> / 队列调度），不在副作用回调里直接改状态。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 「条件散落」像每个 handler 各自写一遍校验而不是统一中间件；「忘记清理」像 request 内的 timer / goroutine 没在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">defer</code> 里停止。 后端强调单一事实来源与明确清理，状态机同理：<strong>转移规则只写一份，生命周期只走一处</strong>。</p></aside>
      </section>
      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span> 小结：状态机选型清单</h2>
        <div class="overflow-x-auto mb-4"> <table class="w-full text-sm border-collapse"> <thead> <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐方案</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th> </tr> </thead> <tbody class="text-slate-600"> <tr><td class="px-4 py-2 border border-slate-200">2~3 个状态的小机关</td> <td class="px-4 py-2 border border-slate-200">bool / enum + switch</td> <td class="px-4 py-2 border border-slate-200">避免过度设计</td></tr> <tr><td class="px-4 py-2 border border-slate-200">玩家角色（多状态、手感要求高）</td> <td class="px-4 py-2 border border-slate-200">State 模式 + 延迟切换队列</td> <td class="px-4 py-2 border border-slate-200">Enter/Exit 清理多，状态数据隔离清晰</td></tr> <tr><td class="px-4 py-2 border border-slate-200">地面/空中/受击共享行为</td> <td class="px-4 py-2 border border-slate-200">HFSM（父状态 + 事件冒泡）</td> <td class="px-4 py-2 border border-slate-200">共同规则上提，减少重复判断</td></tr> <tr><td class="px-4 py-2 border border-slate-200">大量小怪 / AI / UI 流程</td> <td class="px-4 py-2 border border-slate-200">枚举 + 转移表</td> <td class="px-4 py-2 border border-slate-200">规则一眼看全，行为短小，易数据驱动</td></tr> <tr><td class="px-4 py-2 border border-slate-200">移动与攻击需并行</td> <td class="px-4 py-2 border border-slate-200">组合多个状态机 / 行为树 / ECS</td> <td class="px-4 py-2 border border-slate-200">拆分关注点，别硬塞进一个巨大状态机</td></tr> </tbody> </table> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>四要素</strong>：状态、事件、转移、动作；同一时刻只有一个当前状态。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生命周期三拍</strong>：Exit 旧 → 换引用 → Enter 新；每帧只 Update 当前；切换后立刻 return。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot C# 惯例</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 驱动、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 预建状态、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal] StateChanged</code> 广播、动画单一源头同步。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>三条纪律</strong>：转移条件集中、Enter/Exit 成对、回调里不切换状态。</span> </li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先画状态图再写代码——列出每个状态的「进入做什么、离开清什么、什么事件切到哪」。 图上想清楚的问题，代码只是翻译；图上都纠缠不清，任何模式都救不了。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 状态机把「行为」收束为状态图，下一节命令模式把「一次操作」收束为对象——就像前端的 reducer 与 action：状态机决定能接受哪些事件，命令对象负责怎么执行、能不能撤销。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 订单流转的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[State]map[Event]State</code>、资源收束的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">defer</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">[Signal]</code> 式发布订阅——这些架构直觉在游戏和后端之间是通用的。</p></aside>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-arch-2-component-ecs'" text="← 上一节：组件模式与 ECS" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-arch-4-command'" text="下一节：命令模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div></template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "状态机是什么" },
  { id: "sec-2", name: "if/switch 状态爆炸" },
  { id: "sec-3", name: "State 模式 vs 表驱动" },
  { id: "sec-4", name: "HFSM 分层状态机" },
  { id: "sec-5", name: "生命周期与动画同步" },
  { id: "sec-6", name: "Godot C# 实现要点" },
  { id: "sec-7", name: "示例1：玩家平台状态机" },
  { id: "sec-8", name: "示例2：敌人 AI 状态机" },
  { id: "sec-9", name: "示例3：轻量状态机/表驱动" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

const fsmDiagram = `              按下跳跃 & 在地面
    ┌────────┐ ─────────────────▶ ┌────────┐
    │  Idle  │                    │  Jump  │
    └────────┘ ◀───────────────┐  └────────┘
       │  ▲                    │       │ vy >= 0
  移动 │  │ 松手               │落地   ▼
       ▼  │                    │  ┌────────┐
    ┌────────┐                 │  │  Fall  │
    │  Run   │ ── 跳跃/冲刺 ────┘  └────────┘
    └────────┘ ◀──── 落地 ────────────┘
    任意地面状态 ── 按冲刺键 ──▶ Dash ── 计时结束 ──▶ Idle / Fall`

const switchSpaghetti = `using Godot;
// ❌ 反面教材：switch + 一堆 if，状态一多就互相纠缠
public partial class Player : CharacterBody2D
{
    private enum State { Idle, Run, Jump, Dash }
    private State _state = State.Idle;
    private float _dashTimer, _dashCooldown;
    [Export] public float Speed = 260f;
    [Export] public float JumpVelocity = -420f;
    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        float inputX = Input.GetAxis("move_left", "move_right");
        if (_dashCooldown > 0f) _dashCooldown -= dt; // 冷却判断在各分支重复
        switch (_state)
        {
            case State.Idle:
                Velocity.X = 0f;
                if (!IsOnFloor()) Velocity.Y += 1200f * dt;
                if (Input.IsActionJustPressed("dash") && _dashCooldown <= 0f)
                { _state = State.Dash; _dashTimer = 0.16f; _dashCooldown = 0.5f; PlayAnim("dash"); break; }
                if (inputX != 0f) { _state = State.Run; PlayAnim("run"); }
                if (Input.IsActionJustPressed("jump") && IsOnFloor())
                { _state = State.Jump; Velocity.Y = JumpVelocity; PlayAnim("jump"); }
                break;
            case State.Run:
                Velocity.X = inputX * Speed;
                Velocity.Y += 1200f * dt;
                if (Input.IsActionJustPressed("dash") && _dashCooldown <= 0f)
                { _state = State.Dash; _dashTimer = 0.16f; PlayAnim("dash"); break; } // 条件已和 Idle 不一致
                if (inputX == 0f) { _state = State.Idle; PlayAnim("idle"); }
                if (Input.IsActionJustPressed("jump") && IsOnFloor()) { _state = State.Jump; Velocity.Y = JumpVelocity; PlayAnim("jump"); }
                break;
            case State.Jump:
                Velocity.X = inputX * Speed;
                Velocity.Y += 1200f * dt;
                if (Velocity.Y >= 0f) { _state = State.Run; /* 错：落地后可能没输入 */ }
                break;
            case State.Dash:
                _dashTimer -= dt;
                Velocity.X = 620f; // 朝向没记录
                Velocity.Y = 0f;
                if (_dashTimer <= 0f) { _state = State.Idle; PlayAnim("idle"); }
                break;
        }
        MoveAndSlide();
    }
    private void PlayAnim(string name)
    {
        var anim = GetNode<AnimationPlayer>("AnimationPlayer");
        if (anim.CurrentAnimation != name) anim.Play(name);
    }
}`

const statePatternSkeleton = `// 1) 抽象状态：定义生命周期三拍
public abstract class PlayerState
{
    protected readonly PlayerStateMachine Machine;
    protected readonly Player Player;
    protected PlayerState(PlayerStateMachine m, Player p) { Machine = m; Player = p; }
    public virtual void Enter() { }            // 进入：播动画、重置计时器
    public virtual void Update(float dt) { }   // 每帧：处理输入、请求转移
    public virtual void Exit() { }             // 离开：清理本状态改过的东西
}
// 2) 状态机：唯一负责“Exit 旧 → 换引用 → Enter 新”
public sealed class PlayerStateMachine
{
    private PlayerState _current;
    public void ChangeState(PlayerState next)
    {
        if (next == _current) return;
        _current?.Exit();
        _current = next;
        _current.Enter();
    }
    public void Update(float dt) => _current?.Update(dt);
}
// 3) 具体状态：只关心“我在这个状态下做什么”
public sealed class PlayerIdleState : PlayerState
{
    public PlayerIdleState(PlayerStateMachine m, Player p) : base(m, p) { }
    public override void Enter()
    {
        Player.Velocity = new Vector2(0f, Player.Velocity.Y);
        Player.PlayAnimation("idle");
    }
    public override void Update(float dt)
    {
        Player.ApplyGravity(dt);
        if (Player.DashPressed) { Machine.ChangeState(Player.DashState); return; }
        if (Player.JumpPressed && Player.IsOnFloor()) { Machine.ChangeState(Player.JumpState); return; }
        if (Mathf.Abs(Player.InputX) > 0.01f) Machine.ChangeState(Player.RunState);
    }
}`

const transitionTableDiagram = `当前状态 \\ 事件     看见玩家    看到玩家  进入攻击距  受到伤害  血量 = 0
────────────────────────────────────────────────────────────────────────
Patrol                  → Chase     → Chase    —          → Hurt    → Dead
Chase                   —           —          → Attack   → Hurt    → Dead
Attack                  —           → Chase    —          → Hurt    → Dead
Hurt                    → Chase / Patrol（按重新感知决定）       → Dead
Dead                    —           —          —          —         终态`

const tableDrivenSketch = `public enum EnemyState { Patrol, Chase, Attack, Hurt, Dead }
public enum EnemyEvent { SeePlayer, InAttackRange, PlayerClose, Damaged, Died }
// 转移表：键 (当前状态, 事件) → 下一状态
private static readonly Dictionary<(EnemyState, EnemyEvent), EnemyState> Table = new()
{
    [(EnemyState.Patrol, EnemyEvent.SeePlayer)]    = EnemyState.Chase,
    [(EnemyState.Patrol, EnemyEvent.Damaged)]      = EnemyState.Hurt,
    [(EnemyState.Patrol, EnemyEvent.Died)]         = EnemyState.Dead,
    [(EnemyState.Chase, EnemyEvent.InAttackRange)] = EnemyState.Attack,
    [(EnemyState.Chase, EnemyEvent.Damaged)]       = EnemyState.Hurt,
    [(EnemyState.Chase, EnemyEvent.Died)]          = EnemyState.Dead,
    [(EnemyState.Attack, EnemyEvent.PlayerClose)]  = EnemyState.Chase,
    [(EnemyState.Attack, EnemyEvent.Damaged)]      = EnemyState.Hurt,
    [(EnemyState.Attack, EnemyEvent.Died)]         = EnemyState.Dead,
};
// 统一入口：查表，查不到说明当前状态不接受该事件
public bool Fire(EnemyEvent evt)
{
    if (!Table.TryGetValue((_state, evt), out EnemyState next)) return false;
    _state = next;
    return true;
}`

const hfsmDiagram = `Player (root)
├── Ground                       ← 父状态：统一处理 冲刺、行走水平速度
│   ├── Idle
│   ├── Run
│   └── Dash
├── Air                          ← 父状态：统一处理 重力、可变跳跃高度、落地检测
│   ├── Jump
│   └── Fall
└── Hurt                         ← 顶层打断状态：任何状态收到“受伤”事件都能进入
    └── (硬直计时结束 → 回到 Ground/Air 对应子状态)
事件冒泡：Idle 不处理“冲刺” → 冒泡给 Ground → Ground 处理并切到 Dash
LCA 计算：
  Run  → Jump ：公共祖先 Player → Exit Run, Exit Ground, Enter Air, Enter Jump
  Jump → Fall ：公共祖先 Air    → Exit Jump, Enter Fall（Air 不重复 Enter）`

const hfsmPseudo = `public abstract class PlayerState
{
    // 子状态先处理，返回 false 表示“我不关心”，交回父状态
    public virtual bool HandleEvent(PlayerEvent evt) => false;
    public virtual void Enter() { }
    public virtual void Update(float dt) { }
    public virtual void Exit() { }
}
public sealed class GroundState : PlayerState
{
    public override bool HandleEvent(PlayerEvent evt)
    {
        if (evt == PlayerEvent.DashPressed) { Machine.ChangeState(Machine.Dash); return true; }
        return false;
    }
    public override void Update(float dt) => Player.ApplyGravity(dt);
}
public sealed class AirState : PlayerState
{
    public override void Enter() => Player.Sprite.Modulate = Colors.LightSkyBlue;
    public override void Exit() => Player.Sprite.Modulate = Colors.White;
    public override void Update(float dt)
    {
        Player.ApplyGravity(dt);
        if (Player.IsOnFloor()) Machine.ChangeState(Machine.GroundIdle);
    }
}
// Hurt 挂在根下：TakeDamage 直接 ChangeState(Hurt)，
// 状态机自动 Exit 当前子状态与父状态（A → root），再 Enter Hurt。`

const lifecycleDiagram = `帧 N（物理帧 16.67ms）
┌───────────────────────────────────────────────────────────────┐
│ Player._PhysicsProcess(delta)                                  │
│  1. 采集输入：InputX = Input.GetAxis(...)                       │
│  2. _fsm.Update(dt)                                            │
│       └─ CurrentState.Update(dt)                               │
│            检测到“按下跳跃”                                      │
│            _fsm.ChangeState(JumpState) → 写入 _pending 队列     │
│            return;              （本帧旧状态逻辑立刻停止）       │
│  3. 帧末应用切换（同一次 Update 末尾）                           │
│       if (_pending != null):                                   │
│         ├─ Idle.Exit()         （清理）                          │
│         ├─ _current = JumpState                                │
│         ├─ JumpState.Enter()   （vy = JumpVelocity,           │
│         │                        PlayAnim("jump")）             │
│         └─ EmitSignal(StateChanged, "Jump")  （通知 HUD/音效）  │
│  4. MoveAndSlide()              （使用新状态算出的 Velocity）    │
└───────────────────────────────────────────────────────────────┘`

const godotSignalDemo = `using Godot;
public partial class SignalDemo : Node2D
{
    // 委托名必须以 EventHandler 结尾；生成 SignalName.StateChanged
    [Signal] public delegate void StateChangedEventHandler(string stateName);
    private string _state = "Idle";
    private float _cooldown;
    public override void _Ready()
    {
        StateChanged += OnStateChanged; // C# 事件语法订阅
        ChangeState("Run");
    }
    public override void _Process(double delta)
    {
        if (_cooldown > 0f) _cooldown -= (float)delta;
        if (Input.IsActionJustPressed("dash") && _cooldown <= 0f)
        { _cooldown = 0.5f; ChangeState("Dash"); }
    }
    public void ChangeState(string next)
    {
        if (next == _state) return; // 同状态不重复触发
        _state = next;
        EmitSignal(SignalName.StateChanged, _state);
    }
    // 订阅者只做表现层反应：更新 HUD、播音效、改颜色
    private void OnStateChanged(string stateName) => GD.Print($"[HUD] 当前状态: {stateName}");
}`

const godotSignalOutput = `[HUD] 当前状态: Run
[帧 37] 按下 dash
[HUD] 当前状态: Dash`

const playerFsmCode = `using Godot;
// ── 状态基类 / 状态机（延迟切换，帧末统一 Exit → Enter）──
public abstract class PlayerState
{
    protected readonly PlayerStateMachine M;
    protected readonly Player P;
    protected PlayerState(PlayerStateMachine m, Player p) { M = m; P = p; }
    public virtual void Enter() { }
    public virtual void Update(float dt) { }
    public virtual void Exit() { }
}
public sealed class PlayerStateMachine
{
    private readonly Player _p;
    private PlayerState _cur, _next;
    public PlayerState Current => _cur;
    public PlayerStateMachine(Player p) { _p = p; }
    public void ChangeState(PlayerState s)
    {
        if (s != null && s != _cur && s != _next) _next = s;
    }
    public void Update(float dt)
    {
        _cur?.Update(dt);
        if (_next == null) return;
        var s = _next; _next = null;
        _cur?.Exit(); _cur = s; _cur.Enter();
        _p.EmitStateChanged();
    }
}
// ── 5 个具体状态 ──
public sealed class IdleState : PlayerState
{
    public IdleState(PlayerStateMachine m, Player p) : base(m, p) { }
    public override void Enter() { P.Velocity = new Vector2(0f, P.Velocity.Y); P.PlayAnim("idle"); }
    public override void Update(float dt)
    {
        P.ApplyGravity(dt);
        if (!P.IsOnFloor()) { M.ChangeState(P.Fall); return; }
        if (P.DashPressed) { M.ChangeState(P.Dash); return; }
        if (P.JumpPressed) { M.ChangeState(P.Jump); return; }
        if (Mathf.Abs(P.InputX) > 0.01f) M.ChangeState(P.Run);
    }
}
public sealed class RunState : PlayerState
{
    public RunState(PlayerStateMachine m, Player p) : base(m, p) { }
    public override void Enter() => P.PlayAnim("run");
    public override void Update(float dt)
    {
        P.ApplyGravity(dt); P.MoveHorizontal(P.InputX);
        if (!P.IsOnFloor()) { M.ChangeState(P.Fall); return; }
        if (P.DashPressed) { M.ChangeState(P.Dash); return; }
        if (P.JumpPressed) { M.ChangeState(P.Jump); return; }
        if (Mathf.Abs(P.InputX) <= 0.01f) M.ChangeState(P.Idle);
    }
}
public sealed class JumpState : PlayerState
{
    public JumpState(PlayerStateMachine m, Player p) : base(m, p) { }
    public override void Enter() { P.Velocity = new Vector2(P.Velocity.X, P.JumpVelocity); P.PlayAnim("jump"); }
    public override void Update(float dt)
    {
        P.ApplyGravity(dt); P.MoveHorizontal(P.InputX);
        if (P.Velocity.Y >= 0f) M.ChangeState(P.Fall);
    }
}
public sealed class FallState : PlayerState
{
    public FallState(PlayerStateMachine m, Player p) : base(m, p) { }
    public override void Enter() => P.PlayAnim("fall");
    public override void Update(float dt)
    {
        P.ApplyGravity(dt); P.MoveHorizontal(P.InputX);
        if (P.IsOnFloor()) M.ChangeState(Mathf.Abs(P.InputX) > 0.01f ? P.Run : P.Idle);
    }
}
public sealed class DashState : PlayerState
{
    private const float Duration = 0.16f, Speed = 620f;
    private float _timer;
    public DashState(PlayerStateMachine m, Player p) : base(m, p) { }
    public override void Enter()
    {
        _timer = Duration;                // 复用实例，必须在 Enter 重置
        P.Velocity = new Vector2(P.Facing * Speed, 0f);
        P.PlayAnim("dash");
    }
    public override void Update(float dt)
    {
        _timer -= dt;
        P.Velocity = new Vector2(P.Facing * Speed, 0f); // 冲刺期间无重力
        if (_timer > 0f) return;
        M.ChangeState(!P.IsOnFloor() ? P.Fall : Mathf.Abs(P.InputX) > 0.01f ? P.Run : P.Idle);
    }
    public override void Exit() => P.Velocity = new Vector2(P.Velocity.X * 0.5f, 0f); // 残余速度衰减
}
// ── 宿主玩家 ──
public partial class Player : CharacterBody2D
{
    [Signal] public delegate void StateChangedEventHandler(string stateName);
    [Signal] public delegate void FacingChangedEventHandler(int facing);
    [Export] public float MoveSpeed = 260f;
    [Export] public float JumpVelocity = -430f;
    [Export] public float Gravity = 1250f;
    public float InputX { get; private set; }
    public bool JumpPressed { get; private set; }
    public bool DashPressed { get; private set; }
    public int Facing { get; private set; } = 1;
    public IdleState Idle { get; private set; }
    public RunState Run { get; private set; }
    public JumpState Jump { get; private set; }
    public FallState Fall { get; private set; }
    public DashState Dash { get; private set; }
    private PlayerStateMachine _fsm;
    private AnimationPlayer _anim;
    private Sprite2D _sprite;
    public override void _Ready()
    {
        _anim = GetNode<AnimationPlayer>("AnimationPlayer");
        _sprite = GetNode<Sprite2D>("Sprite2D");
        _fsm = new PlayerStateMachine(this);
        // 一次创建、反复复用，避免每帧 new 造成 GC 压力
        Idle = new IdleState(_fsm, this);
        Run = new RunState(_fsm, this);
        Jump = new JumpState(_fsm, this);
        Fall = new FallState(_fsm, this);
        Dash = new DashState(_fsm, this);
        _fsm.ChangeState(Idle);
        _fsm.Update(0f); // 应用初始状态，触发 Idle.Enter()
    }
    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        InputX = Input.GetAxis("move_left", "move_right");
        JumpPressed = Input.IsActionJustPressed("jump");
        DashPressed = Input.IsActionJustPressed("dash");
        if (InputX != 0f && Mathf.Sign(InputX) != Facing)
        {
            Facing = InputX > 0f ? 1 : -1;
            _sprite.FlipH = Facing < 0;
            EmitSignal(SignalName.FacingChanged, Facing);
        }
        _fsm.Update(dt);
        MoveAndSlide();
    }
    public void ApplyGravity(float dt)
    {
        if (!IsOnFloor()) Velocity = new Vector2(Velocity.X, Velocity.Y + Gravity * dt);
    }
    public void MoveHorizontal(float input) => Velocity = new Vector2(input * MoveSpeed, Velocity.Y);
    public void PlayAnim(string name) { if (_anim.CurrentAnimation != name) _anim.Play(name); }
    public void EmitStateChanged()
    {
        string name = _fsm.Current?.GetType().Name.Replace("State", "") ?? "None";
        GD.Print($"[Player] 状态切换: {name}");
        EmitSignal(SignalName.StateChanged, name);
    }
}`

const playerFsmOutput = `[Player] 状态切换: Idle
[Player] 状态切换: Run
[Player] 状态切换: Jump
[Player] 状态切换: Fall
[Player] 状态切换: Run
[Player] 状态切换: Dash
[Player] 状态切换: Idle`

const enemyAiDiagram = `                     看见玩家
   ┌────────┐ ────────────────▶ ┌────────┐
   │ Patrol │                   │ Chase  │
   └────────┘ ◀──────────────── │        │
       ▲      失去目标(超时)      └────────┘
       │                            │ ▲
   受击/死亡                        │ │ 玩家拉开距离
       ▼                  进入攻击距离 │
   ┌────────┐                  ┌──────▼───┐
   │  Hurt  │ ── 硬直结束 ──▶  │ Attack   │
   └────────┘   (重新感知)      └──────────┘
       │ 血量归零
       ▼
   ┌────────┐
   │  Dead  │ （终态，状态机锁死）
   └────────┘`

const enemyAiCode = `using Godot;
public abstract class EnemyState
{
    protected readonly EnemyStateMachine M;
    protected readonly Enemy E;
    protected EnemyState(EnemyStateMachine m, Enemy e) { M = m; E = e; }
    public virtual void Enter() { }
    public virtual void Update(float dt) { }
    public virtual void Exit() { }
}
public sealed class EnemyStateMachine
{
    private EnemyState _cur, _next;
    private bool _locked; // Dead 后锁死
    public EnemyState Current => _cur;
    public void ChangeState(EnemyState s)
    {
        if (_locked || s == null || s == _cur || s == _next) return;
        _next = s;
    }
    public void Lock() => _locked = true;
    public void Update(float dt)
    {
        _cur?.Update(dt);
        if (_next == null) return;
        var s = _next; _next = null;
        _cur?.Exit(); _cur = s; _cur.Enter();
        E.EmitStateChanged(_cur.GetType().Name.Replace("State", ""));
    }
}
public sealed class PatrolState : EnemyState
{
    private float _dir = 1f, _wait;
    public PatrolState(EnemyStateMachine m, Enemy e) : base(m, e) { }
    public override void Enter() { _wait = 0f; E.PlayAnim("walk"); }
    public override void Update(float dt)
    {
        if (E.CanSeePlayer || E.PlayerDistance < E.DetectionRadius)
        { M.ChangeState(E.Chase); return; }
        var v = E.Velocity;
        v.X = _dir * E.PatrolSpeed;
        v.Y += E.Gravity * dt;
        E.Velocity = v;
        if (E.IsOnWall() || !E.IsOnFloor())
        {
            _wait += dt;
            if (_wait > 0.4f) { _dir = -_dir; E.Facing = _dir > 0f ? 1 : -1; _wait = 0f; }
        }
    }
}
public sealed class ChaseState : EnemyState
{
    public ChaseState(EnemyStateMachine m, Enemy e) : base(m, e) { }
    public override void Enter() => E.PlayAnim("run");
    public override void Update(float dt)
    {
        if (E.PlayerDistance <= E.AttackRange) { M.ChangeState(E.Attack); return; }
        if (E.PlayerDistance > E.LoseRadius && !E.CanSeePlayer) { M.ChangeState(E.Patrol); return; }
        float dir = Mathf.Sign(E.ToPlayerX);
        E.Facing = dir >= 0f ? 1 : -1;
        var v = E.Velocity;
        v.X = dir * E.ChaseSpeed;
        v.Y += E.Gravity * dt;
        E.Velocity = v;
    }
}
public sealed class AttackState : EnemyState
{
    private float _cooldown;
    public AttackState(EnemyStateMachine m, Enemy e) : base(m, e) { }
    public override void Enter()
    {
        _cooldown = E.AttackInterval;
        E.PlayAnim("attack");
        E.Velocity = new Vector2(0f, E.Velocity.Y);
        E.AttackArea.Monitoring = true;
        E.AttackArea.BodyEntered += OnBodyEntered;
    }
    public override void Update(float dt)
    {
        _cooldown -= dt;
        if (_cooldown > 0f) return;
        if (E.PlayerDistance <= E.AttackRange) _cooldown = E.AttackInterval; // 连续攻击
        else M.ChangeState(E.Chase);
    }
    public override void Exit()
    {
        E.AttackArea.Monitoring = false;
        E.AttackArea.BodyEntered -= OnBodyEntered; // 成对清理，离开后不再造成伤害
    }
    private void OnBodyEntered(Node2D body)
    {
        if (E.AttackArea.Monitoring && body.Name == "Player") E.HitPlayer(body);
    }
}
public sealed class HurtState : EnemyState
{
    private float _stun;
    public HurtState(EnemyStateMachine m, Enemy e) : base(m, e) { }
    public override void Enter()
    {
        _stun = E.HurtStunTime;
        E.PlayAnim("hurt");
        E.Velocity = new Vector2(-E.Facing * E.KnockbackSpeed, -120f);
    }
    public override void Update(float dt)
    {
        _stun -= dt;
        if (_stun > 0f) return;
        // 不记“上一状态”，按当前感知重新决定，更可预测
        bool aware = E.CanSeePlayer || E.PlayerDistance < E.LoseRadius;
        M.ChangeState(aware ? E.Chase : E.Patrol);
    }
}
public sealed class DeadState : EnemyState
{
    public DeadState(EnemyStateMachine m, Enemy e) : base(m, e) { }
    public override void Enter()
    {
        E.PlayAnim("death");
        E.Velocity = Vector2.Zero;
        E.SetPhysicsProcess(false);
        E.AttackArea.SetDeferred("monitoring", false);
        E.EmitSignal(Enemy.SignalName.Died);
    }
}
public partial class Enemy : CharacterBody2D
{
    [Signal] public delegate void StateChangedEventHandler(string stateName);
    [Signal] public delegate void DiedEventHandler();
    [Export] public float PatrolSpeed = 70f;
    [Export] public float ChaseSpeed = 150f;
    [Export] public float Gravity = 1200f;
    [Export] public float DetectionRadius = 220f;
    [Export] public float LoseRadius = 320f;
    [Export] public float AttackRange = 48f;
    [Export] public float AttackInterval = 0.9f;
    [Export] public float HurtStunTime = 0.35f;
    [Export] public float KnockbackSpeed = 180f;
    public int MaxHealth = 40;
    public int Health { get; private set; }
    public int Facing { get; set; } = 1;
    public bool CanSeePlayer { get; private set; }
    public EnemyStateMachine Machine { get; private set; }
    public PatrolState Patrol { get; private set; }
    public ChaseState Chase { get; private set; }
    public AttackState Attack { get; private set; }
    public HurtState Hurt { get; private set; }
    public DeadState Dead { get; private set; }
    public Area2D AttackArea { get; private set; }
    private AnimationPlayer _anim;
    private Node2D _player;
    public float ToPlayerX => _player != null ? _player.GlobalPosition.X - GlobalPosition.X : 0f;
    public float PlayerDistance => _player != null ? GlobalPosition.DistanceTo(_player.GlobalPosition) : float.MaxValue;
    public override void _Ready()
    {
        Health = MaxHealth;
        _anim = GetNode<AnimationPlayer>("AnimationPlayer");
        AttackArea = GetNode<Area2D>("AttackArea");
        _player = GetTree().CurrentScene.GetNodeOrNull<Node2D>("Player");
        Machine = new EnemyStateMachine();
        Patrol = new PatrolState(Machine, this);
        Chase = new ChaseState(Machine, this);
        Attack = new AttackState(Machine, this);
        Hurt = new HurtState(Machine, this);
        Dead = new DeadState(Machine, this);
        Machine.ChangeState(Patrol);
        Machine.Update(0f);
    }
    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        CanSeePlayer = _player != null && PlayerDistance < DetectionRadius;
        Machine.Update(dt);
        MoveAndSlide();
    }
    public void TakeDamage(int amount)
    {
        if (Machine.Current is DeadState) return;
        Health = Mathf.Max(0, Health - amount);
        if (Health == 0) { Machine.ChangeState(Dead); Machine.Lock(); } // 终态：拒绝一切切换
        else Machine.ChangeState(Hurt);
    }
    public void HitPlayer(Node2D body)
    {
        if (body.HasMethod("TakeDamage")) body.Call("TakeDamage", 8);
    }
    public void PlayAnim(string name) { if (_anim.CurrentAnimation != name) _anim.Play(name); }
    public void EmitStateChanged(string name)
    {
        GD.Print($"[Enemy] 状态切换: {name}");
        EmitSignal(SignalName.StateChanged, name);
    }
}`

const enemyAiOutput = `[Enemy] 状态切换: Patrol
[Enemy] 状态切换: Chase
[Enemy] 状态切换: Attack
[Enemy] 状态切换: Hurt
[Enemy] 状态切换: Chase
[Enemy] 状态切换: Hurt
[Enemy] 状态切换: Dead`

const lightweightMachineCode = `using System;
// 1) 状态接口：Enter / Update / Exit 三拍
public interface IState
{
    void Enter();
    void Update(float dt);
    void Exit();
}
// 2) 通用状态机内核：持有当前状态、延迟切换、广播变化
public sealed class StateMachine<TState> where TState : class, IState
{
    private TState _cur, _next;
    public TState Current => _cur;
    public event Action<TState> OnStateChanged;
    public void ChangeState(TState next)
    {
        if (next != null && !ReferenceEquals(next, _cur)) _next = next;
    }
    public void Update(float dt)
    {
        _cur?.Update(dt);
        if (_next == null) return;
        var s = _next; _next = null;
        _cur?.Exit(); _cur = s; _cur.Enter();
        OnStateChanged?.Invoke(_cur);
    }
    public void ForceState(TState next) // _Ready 中立刻进入初始状态
    {
        _cur?.Exit(); _cur = next; _cur.Enter();
        OnStateChanged?.Invoke(_cur);
    }
}
// 3) 使用方：炮塔（只演示接口与表状态机如何配合）
public partial class Turret : Node2D
{
    public StateMachine<IState> Machine { get; private set; }
    public TurretIdleState Idle { get; private set; }
    public TurretFireState Fire { get; private set; }
    public Node2D Target { get; set; }
    [Export] public float FireInterval = 0.4f;
    public override void _Ready()
    {
        Machine = new StateMachine<IState>();
        Machine.OnStateChanged += s => GD.Print($"[Turret] {s.GetType().Name}");
        Idle = new TurretIdleState(this);
        Fire = new TurretFireState(this);
        Machine.ForceState(Idle);
    }
    public override void _Process(double delta) => Machine.Update((float)delta);
    public void PlayAnim(string name) { }
    public void FireBullet() { }
}
public sealed class TurretIdleState : IState
{
    private readonly Turret _t;
    public TurretIdleState(Turret t) => _t = t;
    public void Enter() => _t.PlayAnim("idle");
    public void Update(float dt) { if (_t.Target != null) _t.Machine.ChangeState(_t.Fire); }
    public void Exit() { }
}
public sealed class TurretFireState : IState
{
    private readonly Turret _t;
    private float _cooldown;
    public TurretFireState(Turret t) => _t = t;
    public void Enter() { _cooldown = 0f; _t.PlayAnim("fire"); } // 复用实例：Enter 重置
    public void Update(float dt)
    {
        if (_t.Target == null) { _t.Machine.ChangeState(_t.Idle); return; }
        _cooldown -= dt;
        if (_cooldown <= 0f) { _t.FireBullet(); _cooldown = _t.FireInterval; }
    }
    public void Exit() { }
}`

const tableControllerCode = `using System.Collections.Generic;
public enum BotState { Patrol, Alert, Chase, Attack, Dead }
public enum BotEvent { SeePlayer, LosePlayer, InRange, OutOfRange, Damaged, Died }
public partial class Bot : CharacterBody2D
{
    [Signal] public delegate void StateChangedEventHandler(string stateName);
    // ── 转移表：整张状态图一眼可见，新增规则只加一行 ──
    private static readonly Dictionary<(BotState, BotEvent), BotState> Transitions = new()
    {
        { (BotState.Patrol, BotEvent.SeePlayer),  BotState.Alert },
        { (BotState.Patrol, BotEvent.Damaged),    BotState.Chase },
        { (BotState.Patrol, BotEvent.Died),       BotState.Dead },
        { (BotState.Alert,  BotEvent.InRange),    BotState.Attack },
        { (BotState.Alert,  BotEvent.SeePlayer),  BotState.Chase },
        { (BotState.Alert,  BotEvent.LosePlayer), BotState.Patrol },
        { (BotState.Alert,  BotEvent.Damaged),    BotState.Chase },
        { (BotState.Alert,  BotEvent.Died),       BotState.Dead },
        { (BotState.Chase,  BotEvent.InRange),    BotState.Attack },
        { (BotState.Chase,  BotEvent.LosePlayer), BotState.Patrol },
        { (BotState.Chase,  BotEvent.Damaged),    BotState.Chase },
        { (BotState.Chase,  BotEvent.Died),       BotState.Dead },
        { (BotState.Attack, BotEvent.OutOfRange), BotState.Chase },
        { (BotState.Attack, BotEvent.LosePlayer), BotState.Patrol },
        { (BotState.Attack, BotEvent.Damaged),    BotState.Chase },
        { (BotState.Attack, BotEvent.Died),       BotState.Dead },
    };
    private BotState _state = BotState.Patrol;
    private BotEvent? _pendingEvent;
    private bool _dead;
    public BotState State => _state;
    public override void _PhysicsProcess(double delta)
    {
        // 1) 每帧把检测结果转成事件
        if (PlayerInSight() && (_state == BotState.Patrol || _state == BotState.Alert))
            Queue(BotEvent.SeePlayer);
        if (_state == BotState.Chase && !PlayerInSight()) Queue(BotEvent.LosePlayer);
        if (_state == BotState.Attack && PlayerOutOfRange()) Queue(BotEvent.OutOfRange);
        // 2) 帧末统一处理事件，避免在行为代码中重入切换
        if (_pendingEvent.HasValue)
        {
            BotEvent evt = _pendingEvent.Value;
            _pendingEvent = null;
            Fire(evt);
        }
        MoveByCurrentState((float)delta);
        MoveAndSlide();
    }
    // 统一的「事件 → 查表 → 切换」入口
    public bool Fire(BotEvent evt)
    {
        if (_dead) return false; // Dead 是终态
        if (!Transitions.TryGetValue((_state, evt), out BotState next))
        {
            GD.PushWarning($"[Bot] 状态 {_state} 不接受事件 {evt}，已忽略");
            return false;
        }
        if (next == _state) return true; // 自转移：刷新但不重进状态
        BotState prev = _state;
        _state = next;
        GD.Print($"[Bot] {prev} --{evt}--> {next}");
        EmitSignal(SignalName.StateChanged, _state.ToString());
        if (_state == BotState.Dead) _dead = true;
        return true;
    }
    private void Queue(BotEvent evt) => _pendingEvent = evt;
    private bool PlayerInSight() => false;     // 占位：射线 / 距离检测
    private bool PlayerOutOfRange() => false;  // 占位
    private void MoveByCurrentState(float dt)
    {
        switch (_state) // 只写“做什么”，不写“何时切换”
        {
            case BotState.Patrol: Velocity.X = 60f; break;
            case BotState.Alert:  Velocity.X = 0f; break;
            case BotState.Chase:  Velocity.X = 140f; break;
            case BotState.Attack: Velocity.X = 0f; break;
            case BotState.Dead:   Velocity = Vector2.Zero; break;
        }
        if (_state != BotState.Dead) Velocity.Y += 1200f * dt;
    }
}`

const tableDrivenOutput = `[Bot] 初始状态: Patrol
[Bot] Patrol --SeePlayer--> Alert
[Bot] Alert --InRange--> Attack
[Bot] Attack --Damaged--> Chase
[Bot] Chase --LosePlayer--> Patrol
[Bot] Patrol --Died--> Dead
[Bot] 状态 Dead 不接受事件 SeePlayer，已忽略
# 事件在帧末统一消费；非法事件不会让状态机崩溃，只会被忽略并提示。`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">游戏循环与 Update 模式（Game Loop / Update Method）</h1>
          <p class="text-sm text-slate-500 mt-1">每帧推进世界的发动机：可变/固定时间步、delta、物理与渲染分离，以及把更新分发到每个对象的 Update Method</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 架构与组织 · 1/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要游戏循环 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么游戏需要一个循环
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          普通应用是<strong>事件驱动</strong>的：用户点一下按钮、发一个请求，代码才跑一段；没人操作时程序可以一直闲着。
          游戏不是这样——哪怕玩家一动不动，世界里的冷却在走、弹道在飞、敌人 AI 在追、动画在播、物理在积分。
          所以游戏程序的核心是一台<strong>永远转着的实时机器</strong>：只要游戏还在运行，每一帧都必须把整个模拟世界往前推一小步。
          这个「每帧推进一次世界」的骨架，就是 <strong>Game Loop（游戏循环）</strong>。
        </p>
        <div class="mb-4">
          <Code language="text" :code="frameLoopDiagram" title="🧭 一帧里的骨架与两个模式" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          本模块前两篇其实在拆同一台机器的两个问题：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Game Loop（游戏循环）</strong>：回答「<strong>什么时候</strong>更新、每次更新多长时间」。它负责量出时间差、决定逻辑跑多快、把输入 → 模拟 → 渲染串成节拍。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Update Method（更新方法）</strong>：回答「<strong>谁来</strong>更新」。它让每个对象实现自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Update(dt)</code>，主循环只负责按顺序挨个调用，从而不认识任何具体对象类型。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里，这两件事<strong>引擎都已经替你写好了</strong>：主循环在引擎 C++ 层，Update Method 通过场景树调用每个节点的
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess(delta)</code> 与
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process(delta)</code> 实现。
          那为什么还要学、甚至要能手写？三个理由：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>理解回调时序</strong>：为什么物理要放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>、为什么 144Hz 屏幕上逻辑不能跟着跑、为什么卡顿时物理会连调多次——答案都在循环里。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>写非 Node 的模拟</strong>：纯 C# 控制台原型、无头服务器、录像回放、战斗结算器里没有场景树，你需要自己实现固定步长循环和对象调度。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>排查性能与手感问题</strong>：帧率波动、移动速度不一致、卡顿雪崩、暂停后菜单点不动，根因几乎都能追溯到循环与时间步。</span> </li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 浏览器的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame(cb)</code> 就是游戏循环的迷你版：浏览器每次要刷新屏幕前调一次 <code class="bg-purple-100 px-1 rounded text-xs font-mono">cb(timestamp)</code>， 你把动画元素位置按「上一帧到这一帧的时间差」推进。区别是网页只在有可见动画/交互时才转，而游戏循环 <strong>不管有没有输入，每帧都要把整个游戏世界推进一次</strong>；游戏中每个对象的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Update(dt)</code> 就像你在 rAF 里手动遍历的粒子数组或 Canvas 精灵列表。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Game Loop 很像 Go 里的固定节拍循环 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ticker := time.NewTicker(16 * time.Millisecond)</code>， 在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">for { select { case &lt;-ticker.C: world.Tick(dt) } }</code> 中推进世界。 Update Method 则像定义一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type Updater interface { Update(dt float64) }</code>，循环里遍历 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Updater</code> 逐个调用。区别在于：Go 后端追求吞吐量与并发安全，抖几十毫秒无所谓； 游戏循环追求<strong>每帧在预算内确定性完成</strong>，错过一帧玩家立刻能感觉到卡顿。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 游戏循环像<strong>电影放映机</strong>：不管观众看没看屏幕，胶片都以每秒 24 格的速度往前走；每一格（帧）里所有角色都往前挪一点。 Update Method 则像<strong>每格胶片上的演员各演各的</strong>——放映机不需要知道谁是主角谁是配角，只负责按顺序把每一格放出来。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本文默认你熟悉 Godot 的节点生命周期（<code class="bg-blue-100 px-1 rounded text-xs font-mono">_Ready</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>）， 基础细节可回看 <Link :route="'csharp-8-2-godot-node-script'" text="C# 阶段 8-2 节点脚本" animation="none" size="small" class="p-0! text-xs! font-normal! text-blue-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />。 文中示例使用 Godot 4.4+ C#，控制台示例可直接用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet run</code> 验证。</p>
        </aside>
      </section>

      <!-- 2. 可变时间步与 delta -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          可变时间步与 delta：让运动脱离帧率
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最直接的循环写法是「每帧把位置加一点」。但每帧到底是多长？在 60Hz 屏幕上约 <strong>16.67ms</strong>，在 144Hz 屏幕上约 <strong>6.94ms</strong>，
          掉帧时可能变成 33ms 甚至 100ms。如果在代码里写死「每帧 +5 像素」，同一段逻辑在 144Hz 机器上会跑得比 60Hz 机器快 2.4 倍。
          解法是让每帧都拿到一个<strong>时间差</strong>，也就是 <strong>delta</strong>（单位：秒）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="badDeltaCode" title="❌ Bullet.cs / BulletFixed.cs（帧率绑定速度 vs 帧率无关）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          换算规则只有一条：<strong>凡是「每单位时间发生多少」的速率，都要乘以 delta；凡是「瞬时设置」的值，不要乘 delta</strong>。
          单位对上了，帧率自然就无关了：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">物理量</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单位</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧更新写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">位置</td><td class="px-4 py-2 border border-slate-200">像素</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">pos += vel * delta</code></td><td class="px-4 py-2 border border-slate-200">速度单位是 px/s，乘秒得 px</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">速度</td><td class="px-4 py-2 border border-slate-200">px/s</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">vel += accel * delta</code></td><td class="px-4 py-2 border border-slate-200">加速度单位是 px/s²，乘秒得 px/s</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">计时器</td><td class="px-4 py-2 border border-slate-200">秒</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">timeLeft -= delta</code></td><td class="px-4 py-2 border border-slate-200">冷却、无敌、眩晕全用秒，不用帧数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跳跃 / 冲刺初速度</td><td class="px-4 py-2 border border-slate-200">px/s</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">vel.Y = -420f</code></td><td class="px-4 py-2 border border-slate-200">瞬时赋值，不乘 delta；位移由 pos += vel * delta 完成</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">指数平滑</td><td class="px-4 py-2 border border-slate-200">比例</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">t = 1 - Mathf.Exp(-k * delta)</code></td><td class="px-4 py-2 border border-slate-200">相机/数值跟随：直接 Lerp 恒定 t 会随帧率变快变慢</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">周期动画</td><td class="px-4 py-2 border border-slate-200">弧度</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">phase += speed * delta</code></td><td class="px-4 py-2 border border-slate-200">先累积 phase，再 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Sin(phase)</code>，不要用屏幕时间直接驱动</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">以「每秒走 300 像素」为例，用不用 delta 在一秒后的差距非常直观：</p>
        <div class="mb-4">
          <Code language="text" :code="frameRateOutput" title="📟 1 秒后位移对比（伪输出）" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 中，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">delta</code> 的类型是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">double</code>（单位秒）。
          需要传给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector2</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float</code> API 时再显式转成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(float)delta</code>。
          另外注意 delta 是<strong>这一帧真实经过的游戏时间</strong>，不是固定常数：切后台、首次加载、断点调试回来时它可能非常大；开启 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 后它还会跟着缩放。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：把 delta 当常量是最常见的帧率 Bug</strong><br/> 写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Position.X += 5</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">timer -= 1</code>、甚至在注释里假设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">delta == 0.0167</code> 都是同一类错误。开发机上 60 FPS 看着正常，玩家 144Hz 屏上子弹飞快 2.4 倍、高刷手机冷却瞬间转好； 反过来 30 FPS 的低端机又会慢一半，而且和画面刷新混在一起很难定位。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：先写单位，再写代码</strong><br/> 给每个运动变量起名时带上单位含义（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Speed</code> 是 px/s、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Gravity</code> 是 px/s²、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Cooldown</code> 是秒）， 每写一行乘 delta 的代码先问「这个量的单位是不是每秒多少？」。测试时把 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Engine.MaxFps</code> 临时设成 30 和 144 各跑一次，速度应该完全一致。</p>
        </aside>
      </section>

      <!-- 3. 固定时间步 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          固定时间步：物理模拟与渲染分离
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「速度 × delta」解决了匀速运动，但物理模拟还有更深的问题：<strong>每次积分的步长不一样</strong>。
          如果一帧 16ms、下一帧 50ms，碰撞检测可能在 50ms 那步直接跨过薄墙（隧道效应），弹簧/绳索数值积分会抖动甚至发散，
          同一次输入的录像回放也会因为时间步不同而结果不一致（无法做回放、锁步同步、服务器校验）。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          解决方案来自经典架构：<strong>逻辑按固定步长推进（Fixed Timestep），渲染按屏幕刷新率显示</strong>，中间用一个<strong>时间累加器（accumulator）</strong>衔接。
          逻辑永远只看到同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FixedDelta</code>（例如 1/60 秒），无论渲染帧是 16ms 还是 80ms。
        </p>
        <div class="mb-4">
          <Code language="text" :code="accumulatorDiagram" title="🧭 累加器如何把可变帧时间喂给固定逻辑" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">一轮循环的标准步骤：</p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">量出本帧真实耗时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">frameTime</code>，并用上限（如 0.25s）限幅。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">frameTime</code> 加进累加器：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">accumulator += frameTime</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">只要累加器够一步（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">accumulator &gt;= FixedDelta</code>），就执行一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Update(FixedDelta)</code> 并从累加器扣掉一步；这帧可能执行 0 次、1 次或多次。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">步数达到单帧上限仍追不上时，丢弃剩余积压（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">accumulator = 0</code>），防止「螺旋死亡」。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600">渲染时用剩余比例 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">alpha = accumulator / FixedDelta</code> 在上一步与当前步之间插值，让画面丝滑而不是一顿一顿。</span> </li>
        </ol>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点 / 场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可变时间步</td><td class="px-4 py-2 border border-slate-200">每帧 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Update(delta)</code>，delta 随帧变</td><td class="px-4 py-2 border border-slate-200">简单，帧率低时逻辑不补步、不会追帧</td><td class="px-4 py-2 border border-slate-200">物理结果随帧率变；不适合碰撞/回放；轻量非物理逻辑可用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">固定时间步</td><td class="px-4 py-2 border border-slate-200">累加器 + 固定 dt 逻辑 + 插值渲染</td><td class="px-4 py-2 border border-slate-200">物理稳定、可复现、行为与帧率无关</td><td class="px-4 py-2 border border-slate-200">多一层累加器/插值；卡顿帧要补步，需要限幅</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">半固定（Godot 默认）</td><td class="px-4 py-2 border border-slate-200">物理 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 固定 60Hz + 表现 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 可变帧率</td><td class="px-4 py-2 border border-slate-200">引擎托管累加器/上限，脚本只写回调</td><td class="px-4 py-2 border border-slate-200">想自定义逻辑步长或插值要另想办法；投影/2D 视觉可能略微领先物理</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="spiralDiagram" title="💀 螺旋死亡（Spiral of Death）" :hiddenToolbar="true" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：固定步长必须配「限幅 + 步数上限」</strong><br/> 如果手写循环只写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">while (accumulator &gt;= FixedDelta)</code> 而不限制，一次 2 秒的暂停会导致要补 120 步， 补步本身又耗掉大量时间，下一帧真实耗时更大、要补更多步——这就是<strong>螺旋死亡</strong>（Spiral of Death）。 两个保险缺一不可：单帧时间限幅（如 0.25s）和单帧最大补步数（Godot 默认 8 步）。如果频繁撞上限，说明模拟本身超预算了，该去优化性能而不是继续加保险丝。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 固定步长像<strong>拍电影的动作戏</strong>：演员按固定节拍一格一格拍（每秒 24 格，每格动作幅度可复现）， 而观众电视可能是 60Hz、120Hz、144Hz——播放器负责按屏幕刷新率把拍好的格子平滑呈现（插值）。 如果为了追观众的刷新率临时把动作拍快拍乱，整段戏就会变形。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：逻辑吃固定 dt，画面吃渲染时间</strong><br/> 物理、碰撞、伤害结算、AI 决策用固定步长；相机平滑、UI 动画、粒子、插值显示用渲染帧率。两者通过只读的状态数据衔接，不要让物理去「等」画面， 也不要让画面去修改物理状态。手写固定循环时渲染位置用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">renderPos = prev + (curr - prev) * alpha</code>，不要在渲染里再次推进模拟。</p>
        </aside>
      </section>

      <!-- 4. Godot 的两种回调 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Godot C#：_Process 与 _PhysicsProcess 怎么选
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 已经按照上一节的「半固定」方案跑好了主循环：固定步长的物理步和可变帧率的渲染步分别调度，所有节点都通过两个虚方法接入 Update Method。
          在代码里你不需要写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">while</code> 循环，只需要决定逻辑挂在哪一个回调上。
        </p>
        <div class="mb-4">
          <Code language="text" :code="godotFrameFlow" title="🧭 Godot 主循环一轮在做什么" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_PhysicsProcess(double delta)</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_Process(double delta)</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发节奏</td><td class="px-4 py-2 border border-slate-200">固定物理步，默认 60 次/秒（<code class="bg-slate-100 px-1 rounded text-xs font-mono">physics_ticks_per_second</code>）</td><td class="px-4 py-2 border border-slate-200">每个渲染帧一次，受 V-Sync / 帧率影响，144Hz 屏就是 144 次/秒</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">delta 特征</td><td class="px-4 py-2 border border-slate-200">固定为约 0.01667s；掉帧时同一渲染帧内会被调用多次（最多 8 次）</td><td class="px-4 py-2 border border-slate-200">每帧不同，可能很小（高刷）也可能很大（卡顿/切后台）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合做什么</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CharacterBody2D</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">RigidBody2D</code> 移动、碰撞/射线查询、与物理同步的计时和状态</td><td class="px-4 py-2 border border-slate-200">相机平滑、UI 动画、血条缓动、视觉特效、非物理的时间显示</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用错的后果</td><td class="px-4 py-2 border border-slate-200">纯视觉动画在 60Hz 更新，高刷屏看起来发涩（可用插值缓解）</td><td class="px-4 py-2 border border-slate-200">在可变 delta 下移动物理体：速度不一致、穿墙、抖动</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          相关 API 与设置：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>项目设置</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">physics/common/physics_ticks_per_second</code>（默认 60）控制固定步频率；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">physics/common/max_physics_steps_per_frame</code>（默认 8）就是单帧补步上限，也就是防螺旋死亡的保险丝。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>开关回调</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code> 可以关掉对应回调；对象池里休眠的对象、已结束的 UI 面板都应该关掉，省去每帧桥接调用。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>执行顺序</strong>：同一类回调按场景树顺序执行，可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProcessPriority</code>（数值小的先执行）调整；Godot 4 默认先跑完这一帧需要的物理步，再跑一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>输入回调</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 是事件驱动、一帧可能触发多次；持续按住的方向用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.GetVector</code> 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里采样，暂停菜单这类一次性操作用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 处理。</span> </li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Process</code> 就像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code>：跟着屏幕刷新走，适合动画与视觉； <code class="bg-purple-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 就像业务侧的固定节拍定时器 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setInterval(tick, 16.67)</code>： 无论界面卡不卡，都按固定节奏推进逻辑。一句话：<strong>画面走 _Process，物理走 _PhysicsProcess</strong>。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别在 _Process 里做物理移动</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">CharacterBody2D.Velocity</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">RigidBody2D</code> 受力、射线检测都属于物理系统， 放到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 会变成可变步长：高帧率时每步位移小但碰撞查询次数暴增，低帧率时单步位移过大可能直接穿墙， 还会和引擎内部 60Hz 物理步打架产生抖动。物理逻辑统一放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：_Ready 里取节点，回调里只算逻辑</strong><br/> <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> 放 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code> 缓存成字段，别在每帧回调里反复查树； 不用逐帧跑的节点主动 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code>； 担心帧率问题先用 Godot 的 Debugger → Monitors 看 FPS / Process Time / Physics Time，再决定优化哪里。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>临时限制帧率做测试：<code class="bg-blue-100 px-1 rounded text-xs font-mono">Engine.MaxFps = 30</code> 或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">144</code>（0 表示不限制，仍受 V-Sync 影响）。用 Debugger → Monitors 观察 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Physics Frames</code>：卡顿帧会让渲染帧变少，但物理步仍会尽量补到 60 次/秒——这就是固定时间步在起作用。</p>
        </aside>
      </section>

      <!-- 5. 完整示例 1：手写固定时间步循环 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          完整示例 1：手写一个固定时间步游戏循环
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用纯 .NET 控制台程序模拟主循环：用一个固定的「真实帧耗时」数组代替时钟，输出完全确定，方便你观察累加器在正常帧、卡顿帧、超长卡顿帧下分别补了多少步。
          这正是回放系统、无头战斗服务器、纯逻辑单元测试会用的循环骨架。
        </p>
        <div class="mb-4">
          <Code language="bash" :code="fixedLoopCommand" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="fixedLoopCode" title="FixedLoopDemo/Program.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="text" :code="fixedLoopOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          对照输出看几个关键帧：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>帧 0（16ms）</strong>：不够一个固定步，逻辑不动（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x = 0</code>），但渲染拿到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">alpha = 0.96</code>，可以在上一步与下一步之间插值——画面不会因为这帧没逻辑更新就停住。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>帧 1~3</strong>：累计帧时间不断凑步，分别走 1、2、1 步；无论帧时间怎么抖，每步模拟永远使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FixedDelta = 1/60</code>，位置按 2px/步确定推进。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>帧 4（80ms 卡顿）</strong>：一次补了 5 步，把落下的逻辑追回来，但剩余 0.012s 仍不足一步，所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">alpha = 0.72</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>帧 5（500ms 超长卡顿）</strong>：单帧先被限幅到 0.25s，接着最多走 8 步就到顶；此时累加器里还剩 0.1287s，继续追只会雪崩，于是清零丢弃并打上 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[丢弃积压]</code>。</span> </li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 Godot 项目里<strong>不要</strong>自己写这个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">while</code> 循环——引擎已经跑好了固定物理步和累加器， 你只要把逻辑放进 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 即可。手写循环的用武之地是脱离引擎的纯逻辑部分： 战斗模拟、录像回放、服务器权威校验、单元测试，以及想彻底理解固定步长时。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：限幅与步数上限是「保险丝」，不是「修复」</strong><br/> 这个示例故意把 500ms 卡顿限幅并丢弃积压，游戏是「变慢了一点」而不是「死机」。真实项目里如果日志经常出现丢弃积压， 说明某一帧的渲染或某项模拟持续超预算（GC、大量实例化、死循环、海量寻路），应该定位热点；把限幅调大只会让卡顿更明显。</p>
        </aside>
      </section>

      <!-- 6. Update Method 模式 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Update Method 模式：把循环分发给每个对象
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了循环，接下来要解决「谁来更新」。如果主循环里写死所有对象类型，每加一种敌人或子弹都要改主循环，主循环会变成最容易冲突的巨型 if/switch。
          <strong>Update Method（更新方法）模式</strong>的做法是：定义统一的更新接口，<strong>每个对象实现自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Update(dt)</code></strong>，
          主循环只持有一组抽象对象并逐个调用。主循环只依赖抽象，不认识具体类型——这就是「解耦主循环与对象」。
        </p>
        <div class="mb-4">
          <Code language="text" :code="updateMethodDiagram" title="🧭 Update Method 结构" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">一次调度按固定顺序执行：</p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">主循环算出本步的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dt</code>（固定或可变）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">遍历所有活跃对象，调用它们的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Update(dt)</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">对象自己更新内部状态：读输入、改速度、扣冷却、跑 AI、推进动画。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">对象只<strong>标记</strong>自己死亡或请求生成新对象，不直接改动正在遍历的列表。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600">遍历结束后统一清理死亡对象、加入新对象（延迟增删）。</span> </li>
        </ol>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">主循环直接更新具体类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Update Method</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">新增对象类型</td><td class="px-4 py-2 border border-slate-200">改主循环，加字段、加 if/switch</td><td class="px-4 py-2 border border-slate-200">新增一个实现类并注册，主循环一行不改</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态归属</td><td class="px-4 py-2 border border-slate-200">散落在主循环和对象两处，容易不同步</td><td class="px-4 py-2 border border-slate-200">状态与行为都封装在对象内部</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">执行顺序</td><td class="px-4 py-2 border border-slate-200">代码顺序显式可见</td><td class="px-4 py-2 border border-slate-200">由列表顺序/场景树顺序决定，跨对象依赖要专门设计阶段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调试</td><td class="px-4 py-2 border border-slate-200">逻辑集中，单步直观</td><td class="px-4 py-2 border border-slate-200">一帧横跨多个对象，需要日志/断点/可视化辅助</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">大量对象</td><td class="px-4 py-2 border border-slate-200">数组循环其实很快</td><td class="px-4 py-2 border border-slate-200">每个对象一次虚调用；上千纯数据实体可考虑 ECS / SoA（后续篇目）</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          在 Godot 里，<strong>SceneTree 就是现成的 Update Method 调度器</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>节点实现回调</strong>：节点覆写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process(delta)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess(delta)</code>，就等价于实现了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Update(dt)</code>；引擎每帧按场景树顺序调用所有已启用回调的节点。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生命周期天然延迟</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 不会立刻把节点从树里拔掉，而是等当前帧结束统一删除，正好避免遍历中改集合；新增节点用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code> 或直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild</code> 在安全时机加入。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>按需启停</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProcessMode = Disabled</code> 就是「让某个对象休眠」；这比每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (!active) return;</code> 更省。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>何时自己写调度器</strong>：模拟对象不是 Node（纯 C# 战斗/网格/预测系统）、需要 Deterministic 排序、要批量数据布局、或不想承担节点开销时；Godot 自身场景逻辑仍优先用节点回调，别重复造轮子。</span> </li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Update Method 在 Go 里就是接口多态：<code class="bg-teal-100 px-1 rounded text-xs font-mono">type Updater interface { Update(dt float64) }</code>， 调度器持有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Updater</code> 并在 ticker 每响一次时遍历调用。注意不要把它写成「每个实体一个 goroutine」—— 游戏逻辑通常要求<strong>确定的更新顺序</strong>与可复现的结果，并发反而会带来竞态和不确定性；Go 后端里 worker 并发是为了吞吐，游戏里单线程按序更新是为了确定性。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 导演（主循环）不需要亲自演每个角色，也不关心每个演员的性格；他只需要按场次顺序喊「下一拍，各就各位」（调用 Update）， 每个演员按照自己的剧本动一下。演员想中途退场或叫新演员上场，要先举手报告（标记死亡/请求生成），等这一幕排完再由场务统一调整——这就是延迟增删。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：遍历中增删对象会踩坑</strong><br/> 在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">foreach (var e in entities)</code> 里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">entities.Remove(e)</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Add</code>， 轻则跳过元素、重则抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InvalidOperationException</code>（集合已修改）。统一规则：<strong>遍历只读 + 标记状态，遍历后统一处理增删</strong>； Godot 里删除节点用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code>，不要直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Free()</code>。</p>
        </aside>
      </section>

      <!-- 7. 完整示例 2：对象 Update 调度器 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          完整示例 2：对象 Update 调度器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这个控制台程序把 Update Method 模式完整落地：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UpdateScheduler</code> 就是微型主循环，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IUpdatable</code> 是统一更新接口；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code> 在更新中「请求生成子弹」，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet</code> 到期自己标记死亡。注意增删如何被延迟到遍历结束后统一处理。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="updateSchedulerCode" title="UpdateSchedulerDemo/Program.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（每帧固定 1/60 秒，敲 58 帧）：</p>
        <div class="mb-4">
          <Code language="text" :code="updateSchedulerOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>tick 10：2 个对象</strong>——Player 在 tick 1 生成第一颗子弹；子弹寿命 0.25s（约 15 次更新），所以 tick 10 时玩家与子弹都还在。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>tick 25：1 个对象</strong>——第一颗子弹在 tick 16 左右标记死亡，在遍历结束后被 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveAll</code> 清掉；第二颗还没生成（冷却 0.5s，约 tick 30/31 才开火）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>tick 40：2 个对象</strong>——第二颗子弹已在 tick 30/31 生成并加入列表，正在飞行。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>tick 50 / 58：1 个对象</strong>——第二颗子弹到期移除；下一发要到 tick 60/61 才生成，因此只剩 Player。</span> </li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：延迟生成不是「懒生成」</strong><br/> <code class="bg-amber-100 px-1 rounded text-xs font-mono">Spawn(() =&gt; new Bullet(X, 160.0))</code> 在调用时就构造了子弹对象（因此拿到了当时的玩家坐标），只是<strong>加入更新列表</strong>被推迟到本帧末尾； 如果你希望「到下一帧才真正创建」，就存工厂委托而不是对象。另外千万别在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Update</code> 里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_entities.Add/Remove</code>，那会破坏本次遍历。</p>
        </aside>
      </section>

      <!-- 8. 完整示例 3：Godot C# 玩家移动与计时器 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          完整示例 3：Godot C# 玩家移动与计时器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          回到 Godot 项目：下面的 <strong>Player.cs</strong> 把「固定步长移动」和「冷却计时」放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>，
          把「缓动/闪烁/进度条」放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>，是 2D 动作游戏里最常用的分工。
          场景结构如下（Input Map 里配置好 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">move_left/right/up/down</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dash</code>）：
        </p>
        <div class="mb-4">
          <Code language="text" :code="playerSceneTree" title="📁 场景结构" :hiddenToolbar="true" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="playerCode" title="Player.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行表现：</p>
        <div class="mb-4">
          <Code language="text" :code="playerBehavior" title="📟 预期表现" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>帧率无关移动</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Speed</code> 以 px/s 计，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D.Velocity</code> 乘上物理 delta 后交给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide()</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.GetVector</code> 已经处理死区与斜向归一化，不用再手动 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Normalized()</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>计时都用 delta</strong>：冲刺剩余时间、冷却时间都是以秒为单位的 float，每步减 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dt</code>，并用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.Max(0f, ...)</code> 防止减成负数；绝对没有「每帧减 1」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>表现层只读状态</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 只拿物理算好的冷却值去刷新 Label / ProgressBar，并用累积的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_uiTime</code> 做脉冲透明度——不断言物理状态、不反向改逻辑。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>节点引用缓存</strong>：两个 UI 节点都在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里取好存成字段，每帧回调零查找。</span> </li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">计时器：手写 delta 倒计时 vs Timer 节点</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          冷却/冷却条适合手写 delta 字段（要和角色状态同步、要能随时重置/叠加）；如果是「每 3 秒刷一波怪」「5 秒后自动关门」这种独立的一次性计时，
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Timer</code> 节点或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SceneTreeTimer</code> 更省事。下面是一个可复用的手写冷却组件：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="skillCooldownCode" title="SkillCooldown.cs（_Process 驱动的帧率无关冷却）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          使用方式（挂在任意节点上，场景里给它一个名字 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillCooldown</code>）：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">var cooldown = GetNode&lt;SkillCooldown&gt;("SkillCooldown"); cooldown.Finished += OnSkillReady; cooldown.StartCooldown(2.5f);</code>
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合场景与注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手写 delta 字段 / 组件</td><td class="px-4 py-2 border border-slate-200">在回调里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">timeLeft -= (float)delta</code></td><td class="px-4 py-2 border border-slate-200">逻辑与角色/技能状态强绑定、需要随时重置或显示进度；放在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里与移动同步最稳</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Timer 节点</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">WaitTime</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">Start()</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">Timeout</code> 信号</td><td class="px-4 py-2 border border-slate-200">刷怪、机关周期、可配置延迟；支持 OneShot、Autostart；可设 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ProcessCallback = Physics</code> 与物理步对齐；默认随 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SceneTree.Paused</code> 停止，并受 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 影响</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SceneTreeTimer</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetTree().CreateTimer(1.5)</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">Timeout</code></td><td class="px-4 py-2 border border-slate-200">一次性延迟（爆炸前摇、弹窗自动关闭），不用在场景里放节点；销毁时注意回调目标是否还活着</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：冷却 UI 也要「帧率无关」</strong><br/> 进度条如果写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">progressBar.Value -= 1</code>，144Hz 下冷却条会瞬间见底（虽然技能还没好）。 进度条应该直接映射逻辑层的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_dashCooldownLeft</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Cooldown.Progress</code>， 而逻辑层的冷却本身是用 delta 倒计时算出来的；不要在表现层再维护第二套时间。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>手写冷却组件在计时结束后调用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">SetProcess(false)</code>，空闲时不再每帧进入回调； 而 Timer 节点本身也是基于引擎的 delta 累加器，默认受暂停和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 影响。 想「暂停时冷却继续走」就给那个节点设 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ProcessMode = Always</code>，但大多数战斗冷却应该跟着世界一起暂停。</p>
        </aside>
      </section>

      <!-- 9. 暂停与时间缩放 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          暂停与时间缩放：SceneTree.Paused 与 Engine.TimeScale
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了循环之后，「怎么让循环停下来」和「怎么让循环变慢」是两种不同需求，Godot 也给了两套机制：
          <strong>暂停</strong>是停止世界推进但 UI 继续响应（暂停菜单）；<strong>时间缩放</strong>是改变游戏时间的流速（慢动作、子弹时间、快进），世界仍在推进。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">机制</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">暂停：GetTree().Paused</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">时间缩放：Engine.TimeScale</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">效果</td><td class="px-4 py-2 border border-slate-200">暂停的节点不再收到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> / 输入回调</td><td class="px-4 py-2 border border-slate-200">delta 按倍率缩放，游戏时间变慢/变快；节点回调仍然执行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</td><td class="px-4 py-2 border border-slate-200">暂停菜单、切后台、过场等待</td><td class="px-4 py-2 border border-slate-200">慢动作（0.2~0.5）、命中顿帧（短时间 0.05）、快进/回放（2.0+）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">UI 怎么办</td><td class="px-4 py-2 border border-slate-200">暂停菜单根节点设 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ProcessMode = Always</code>，其余默认 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Inherit</code></td><td class="px-4 py-2 border border-slate-200">所有用 delta 的 UI 动画也会变慢；需要真实时间感就用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Time.GetTicksMsec()</code> 等真实时钟</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不要混用</td><td class="px-4 py-2 border border-slate-200">别用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Engine.TimeScale = 0</code> 代替暂停：UI/输入/忽略 delta 的代码仍在跑，状态很乱</td><td class="px-4 py-2 border border-slate-200">别把 TimeScale 当暂停用；退出场景/回主菜单时务必恢复为 1.0</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>ProcessMode 速查：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Inherit</code>（默认，跟随父节点，根节点等价 Pausable）/
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Pausable</code>（树暂停时停止回调，玩家/敌人）/
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WhenPaused</code>（只在暂停时运行）/
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Always</code>（暂停时仍运行，暂停控制器与菜单 UI）/
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Disabled</code>（完全不处理，比 SetProcess(false) 更彻底）。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个 <strong>PauseController.cs</strong> 挂在主场景根节点，Inspector 里把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PauseMenu</code> 指向暂停菜单 CanvasLayer；
          按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ui_cancel</code>（Esc）切换暂停，同时演示了时间缩放的设置与恢复：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="pauseControllerCode" title="PauseController.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么控制器要 Always</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().Paused = true</code> 后，默认 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Inherit</code> 节点全部停回调；控制器自己是 Always 才能继续接收 Esc 输入和保持状态，暂停菜单 CanvasLayer 也设 Always，它的子按钮才能点击。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么在 _UnhandledInput 里切换</strong>：这是事件回调而不是物理回调，修改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().Paused</code> 是安全的；如果要在碰撞/物理回调里暂停（例如受击顿帧或死亡触发暂停），用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code> 延后到本帧末执行更稳妥。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>TimeScale 如何作用</strong>：固定物理步的步长本身不变，但单位真实时间内推进的物理步数随倍率增减；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 拿到的 delta 直接乘以倍率，所有基于 delta 的移动/计时/补间都会同步变慢。调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetSlowMotion(0.25)</code> 立刻进入四分之一速；恢复时传 1.0。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>退出清理</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 恢复 1.0、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().Paused</code> 恢复 false，防止切到主菜单后全世界还是慢动作或停住的。</span> </li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 暂停 ≈ 把整个动画时间线 <code class="bg-purple-100 px-1 rounded text-xs font-mono">pause()</code>，但弹窗 UI 仍要能点击（所以弹窗所在的「进程」设成 Always）； 时间缩放 ≈ 视频播放器的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">playbackRate = 0.25</code>，画面还在动只是变慢，并不是暂停。 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ProcessMode</code> 则像给不同类型的组件分别设置「是否跟随全局暂停」。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 暂停很像 Go 里一个游戏世界 ticker 循环监听 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ctx.Done()</code> 后停止推进世界，但管理后台（暂停菜单）仍在另一个 goroutine 里正常提供 HTTP 服务； 时间缩放则像按倍率调整 ticker 的节拍（或把 <code class="bg-teal-100 px-1 rounded text-xs font-mono">dt</code> 乘以倍率）。区别是 Go 的 goroutine 并发不保证执行顺序，而游戏通过单线程的场景树遍历与暂停标记保证确定性。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：暂停/时间缩放的三个经典坑</strong><br/> 1. <strong>暂停菜单点不动</strong>：控制器或菜单没设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ProcessModeEnum.Always</code>，树暂停后按钮也不处理输入了。<br/> 2. <strong>下一关还在慢动作</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 是全局状态，退出场景没有恢复成 1.0，主菜单和后续关卡全遭殃。<br/> 3. <strong>用 TimeScale = 0 当暂停</strong>：节点仍在被调用（只是 delta 为 0），输入、忽略 delta 的位移、忽略时间缩放的计时器照常跑，暂停逻辑很容易漏。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：暂停用树，慢动用倍率，单对象暂停用开关</strong><br/> 整局暂停统一用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GetTree().Paused</code> + UI 的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ProcessMode = Always</code>； 顿帧/慢动用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Engine.TimeScale</code>，并在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_ExitTree</code> 或场景管理器里恢复； 单个对象（昏迷的敌人、展开的技能面板）临时不更新，用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code> 或 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ProcessMode = Disabled</code>。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏循环相关的问题往往「在开发机上看起来正常」，换台机器或换个帧率才暴露。下面这些坑建议在写第一行逻辑前就避开：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误 / 现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">根因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">把 delta 当常量</td><td class="px-4 py-2 border border-slate-200">写死 0.0167 或每帧固定加位移，高刷屏幕速度翻倍</td><td class="px-4 py-2 border border-slate-200">所有速率 × 当前 delta；速度用 px/s 表示</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在 _Process 做物理</td><td class="px-4 py-2 border border-slate-200">可变步长下位移不稳定、穿墙、与物理引擎打架</td><td class="px-4 py-2 border border-slate-200">移动/碰撞/受力放 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>，配合 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">帧率绑定速度 / 计时</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">timer -= 1</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">for (i &lt; 60)</code> 当成一秒</td><td class="px-4 py-2 border border-slate-200">按秒倒计时 <code class="bg-slate-100 px-1 rounded text-xs font-mono">timer -= delta</code>，或使用 Timer / 时间戳</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">固定循环不设上限</td><td class="px-4 py-2 border border-slate-200">卡顿后疯狂补步，陷入螺旋死亡</td><td class="px-4 py-2 border border-slate-200">单帧时间限幅 + 每帧最大步数 + 追不上丢积压</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用 TimeScale = 0 暂停</td><td class="px-4 py-2 border border-slate-200">节点仍在跑，输入/忽略 delta 的逻辑不受控</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetTree().Paused</code> + 暂停 UI 设 Always</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">暂停后菜单无法点击</td><td class="px-4 py-2 border border-slate-200">菜单根节点继承默认 Pausable，暂停后输入回调停了</td><td class="px-4 py-2 border border-slate-200">暂停菜单/控制器 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ProcessMode = Always</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">遍历中增删对象</td><td class="px-4 py-2 border border-slate-200">跳过元素或抛集合已修改异常；直接 Free 节点更危险</td><td class="px-4 py-2 border border-slate-200">先标记死亡、遍历后 RemoveAll；Godot 用 QueueFree / 延迟 AddChild</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">切场景后状态残留</td><td class="px-4 py-2 border border-slate-200">TimeScale、Paused 或全局标志没恢复</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code> / 场景管理器统一复位</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="commonMistakesCode" title="❌ / ✅ 五个高频错误对照" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：四个最隐蔽的坑</strong><br/> 1. <strong>第一帧 / 切后台 delta 很大</strong>：加载完场景的第一帧或从后台切回来，delta 可能飙升；直接拿去乘速度会瞬移，固定循环要靠限幅，可变逻辑的位移也要注意上限或重置。<br/> 2. <strong>把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Input.IsActionJustPressed</code> 和渲染帧混用</strong>：低帧率时一帧可能补多个物理步，一次性输入应放在物理回调或输入事件里处理，并注意别被重复消费。<br/> 3. <strong>在每帧回调里 GetNode / 分配内存</strong>：60×几百个节点就是每秒数万次查找和 GC 压力，节点引用和临时对象该缓存就缓存（后续对象池篇会讲）。<br/> 4. <strong>忘记恢复 Engine.TimeScale</strong>：慢动作通常只持续几十毫秒，要用真实时钟或计时器恢复，别依赖被自己缩放的 delta 来倒计时，否则会永远恢复不了。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：提交前跑一遍「帧率三测」</strong><br/> 把 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Engine.MaxFps</code> 分别设为 30、60、144 各玩 30 秒：移动距离、冷却时长、跳跃高度应该一致；再故意在循环里制造一次 300ms 卡顿， 确认画面恢复后不会疯狂快进或卡死；最后暂停→继续→切场景，确认 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 与暂停状态都干净。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <div class="mb-4">
          <Code language="text" :code="summaryDecision" title="🧭 选型速查" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Game Loop 决定时间</strong>：游戏每帧都要推进世界；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">delta</code> 是主循环给你的「本帧经过的秒数」，所有速率都要乘它。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>固定时间步保证确定性</strong>：逻辑用固定 dt（默认 1/60s）推进，渲染按屏幕刷新率显示；累加器衔接两者，必须配单帧时间限幅和单帧最大步数来防螺旋死亡。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 的分工</strong>：物理/角色移动/碰撞放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>（固定 60Hz），相机/UI/表现放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>（渲染帧），两者都通过 delta 做到帧率无关。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Update Method 解耦调度</strong>：主循环只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IUpdatable</code> / 节点回调，每个对象自己管一帧的行为；SceneTree 就是引擎内置的调度器，遍历只读、增删延迟处理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>暂停与时间缩放分开</strong>：整局暂停用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().Paused</code> + UI 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProcessMode = Always</code>；慢动作/快进用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Engine.TimeScale</code>，退出前恢复。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了「每帧怎么推进、谁来更新」的骨架，下一个问题是：<strong>对象本身该怎么组织</strong>？
          如果每加一种能力就多一层继承，角色类的继承树很快会爆炸——下一节进入<strong>组件模式与 ECS</strong>，
          看看 Godot 的节点树如何用组合取代继承，以及 ECS 怎样把数据与逻辑进一步拆开。
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 一句话记住本篇：</strong>循环定节拍，固定步长保物理，delta 让运动与帧率脱钩，Update Method 让对象各自更新，暂停用场景树、慢动用时间倍率。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 下一步：</strong>推荐按顺序读 <Link :route="'game-dp-arch-2-component-ecs'" text="组件模式与 ECS" animation="none" size="small" class="p-0! text-xs! font-normal! text-blue-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />， 然后把本篇的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Player</code> 与冷却组件放进你的 Blitz 项目里实测 30/60/144 帧率表现。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-overview'" text="← 上一节：设计模式总览与选型" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-arch-2-component-ecs'" text="下一节：组件模式与 ECS →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div></template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要游戏循环" },
  { id: "sec-2", name: "可变时间步与 delta" },
  { id: "sec-3", name: "固定时间步：物理与渲染分离" },
  { id: "sec-4", name: "_Process 与 _PhysicsProcess" },
  { id: "sec-5", name: "示例：手写固定时间步循环" },
  { id: "sec-6", name: "Update Method 模式" },
  { id: "sec-7", name: "示例：对象 Update 调度器" },
  { id: "sec-8", name: "示例：玩家移动与计时器" },
  { id: "sec-9", name: "暂停与时间缩放" },
  { id: "sec-10", name: "常见错误清单" },
  { id: "sec-11", name: "小结" },
]

const frameLoopDiagram = `游戏运行的每一帧（60 FPS ≈ 每帧 16.67ms 预算）
┌─────────────────────────────────────────────────────────────┐
│  Game Loop（引擎主循环）                                     │
│    1. 量出这一帧经过的真实时间 frameTime                     │
│    2. 按固定步长推进模拟（可能补 0~N 步）  ← Update Method   │
│       遍历对象 → 调每个对象的 Update(dt)                     │
│    3. 渲染当前世界状态 → 提交屏幕                            │
│    4. 继续下一帧（永不停止，直到退出游戏）                   │
└─────────────────────────────────────────────────────────────┘

两个模式各管一件事：
  Game Loop     = 什么时候更新？每次更新多长？  （时间骨架）
  Update Method = 谁来更新？主循环怎么不认识具体对象？（分发方式）`

const badDeltaCode = `using Godot;

public partial class Bullet : Node2D
{
    // ❌ 每帧固定移动 5 像素：60 FPS 下是 300 px/s，144 FPS 下变成 720 px/s
    public override void _Process(double delta)
        => Position = new Vector2(Position.X + 5f, Position.Y);
}

public partial class BulletFixed : Node2D
{
    [Export] public float Speed { get; set; } = 300f; // 单位：像素/秒
    // ✅ 速度 × 经过的秒数：任何帧率下 1 秒都走 300 像素
    public override void _Process(double delta)
        => Position = new Vector2(Position.X + Speed * (float)delta, Position.Y);
}`

const frameRateOutput = `目标：1 秒内向右移动 300 像素
帧率     不用 delta（每帧 +5px）     用 delta（300 px/s × delta）
30 FPS        150 px                     300 px
60 FPS        300 px                     300 px
144 FPS       720 px                     300 px
240 FPS      1200 px                     300 px`

const accumulatorDiagram = `固定步长 FixedDelta = 1/60s ≈ 0.01667s

真实帧 0: 16ms ──▶ 累加器 0.0160 ──▶ 不足 1 步：不推进逻辑，alpha ≈ 0.96
真实帧 1: 17ms ──▶ 累加器 0.0330 ──▶ 走 1 步，剩 0.0163s，alpha ≈ 0.98
真实帧 2: 33ms ──▶ 累加器 0.0493 ──▶ 走 2 步，剩 0.0160s，alpha ≈ 0.96
真实帧 3: 16ms ──▶ 累加器 0.0320 ──▶ 走 1 步，剩 0.0153s，alpha ≈ 0.92
真实帧 4: 80ms ──▶ 累加器 0.0953 ──▶ 走 5 步，剩 0.0120s，alpha ≈ 0.72

为什么有 alpha？
  逻辑位置每 16.67ms 才跳一次，144Hz 屏幕每 6.94ms 就要画一帧。
  用剩余比例在「上一步位置」和「当前逻辑位置」之间插值：
  renderPos = previousPos + (currentPos - previousPos) * alpha`

const spiralDiagram = `一次大卡顿（加载资源 / GC / 断点 / 切后台）
  → 本帧真实耗时 0.80s
  → 需要补 0.80 / (1/60) = 48 个固定步
  → 补步本身又耗掉 0.70s，渲染耗掉 0.20s
  → 下一帧真实耗时 0.90s，需要补 54 步
  → 越补越慢，永远追不上真实时间（Spiral of Death）

三道保险：
  1) 单帧时间限幅：frameTime = min(frameTime, 0.25s)
  2) 每帧最多补 N 步：maxSteps = 8（Godot 默认）
  3) 仍追不上就丢积压：accumulator = 0（宁可慢一点，也不要卡死）`

const godotFrameFlow = `Godot 主循环的一轮（简化）：
  计算真实 frame time
  ├─ 物理累加器凑满 1/60s → 调用所有节点的 _PhysicsProcess(≈0.0167)
  │   （掉帧时一帧最多补 max_physics_steps_per_frame 次，默认 8）
  ├─ 调用所有节点的 _Process(delta)（delta = 本渲染帧经过的游戏时间）
  └─ 渲染 → 提交屏幕 → 等 V-Sync / 下一帧`



const fixedLoopCommand = `dotnet new console -n FixedLoopDemo
cd FixedLoopDemo
# 用下面的代码替换 Program.cs，然后：
dotnet run`

const fixedLoopCode = `using System;

// 简化固定步长游戏循环（dotnet run 可直接运行）
// 固定帧耗时数组代替时钟，输出确定，便于观察累加器
const double FixedDelta = 1.0 / 60.0; // 固定逻辑步长（秒）
const double MaxFrameTime = 0.25;     // 单帧时间上限：防螺旋死亡
const int MaxStepsPerFrame = 8;       // 每帧最多补几步（Godot 默认 8）
const double Speed = 120.0;           // 模拟对象速度：px/s

double[] frameTimes = { 0.016, 0.017, 0.033, 0.016, 0.080, 0.500 };
double accumulator = 0.0;
double x = 0.0;

for (int frame = 0; frame < frameTimes.Length; frame++)
{
    double realFrameTime = frameTimes[frame];
    // 1) 单帧时间限幅，再累加
    double frameTime = Math.Min(realFrameTime, MaxFrameTime);
    accumulator += frameTime;

    // 2) 尽可能多推进固定步；每步只用 FixedDelta
    int steps = 0;
    while (accumulator >= FixedDelta && steps < MaxStepsPerFrame)
    {
        x += Speed * FixedDelta; // 120px/s × 1/60s = 每步 2px
        accumulator -= FixedDelta;
        steps++;
    }

    // 3) 到顶仍追不上：丢弃积压，避免下帧继续滚雪球
    bool dropped = steps == MaxStepsPerFrame && accumulator >= FixedDelta;
    if (dropped) accumulator = 0.0;

    // 4) 渲染用剩余比例 alpha 做插值（此处仅打印）
    double alpha = accumulator / FixedDelta;
    Console.WriteLine(
        $"帧 {frame,2}: 真实={realFrameTime,5:F3}s  限幅={frameTime,5:F3}s  " +
        $"固定步={steps}  剩余={accumulator:F4}s  alpha={alpha:F2}  x={x:F2}" +
        (dropped ? "  [丢弃积压]" : ""));
}`

const fixedLoopOutput = `帧  0: 真实=0.016s  限幅=0.016s  固定步=0  剩余=0.0160s  alpha=0.96  x=0.00
帧  1: 真实=0.017s  限幅=0.017s  固定步=1  剩余=0.0163s  alpha=0.98  x=2.00
帧  2: 真实=0.033s  限幅=0.033s  固定步=2  剩余=0.0160s  alpha=0.96  x=6.00
帧  3: 真实=0.016s  限幅=0.016s  固定步=1  剩余=0.0153s  alpha=0.92  x=8.00
帧  4: 真实=0.080s  限幅=0.080s  固定步=5  剩余=0.0120s  alpha=0.72  x=18.00
帧  5: 真实=0.500s  限幅=0.250s  固定步=8  剩余=0.0000s  alpha=0.00  x=34.00  [丢弃积压]`

const updateMethodDiagram = `             持有并遍历
UpdateScheduler ───────────────▶ IUpdatable / Entity
┌──────────────────────┐         ┌────────────────────┐
│ while (running)      │         │ + Update(dt)       │
│   foreach entity:    │         ├────────────────────┤
│     entity.Update(dt)│         │ Player             │
│                      │         │ Bullet             │
│                      │         │ Enemy              │
└──────────────────────┘         └────────────────────┘
主循环只认识接口，不认识 Player / Bullet / Enemy；
新增一种对象 = 新增一个实现类，主循环一行不改。`

const updateSchedulerCode = `using System;
using System.Collections.Generic;

// 统一更新接口：调度器只依赖它
public interface IUpdatable { bool IsAlive { get; } void Update(double dt); }

public abstract class Entity : IUpdatable
{
    public double X { get; protected set; }
    public bool IsAlive { get; protected set; } = true;
    public abstract void Update(double dt);
}

public sealed class Bullet : Entity
{
    private readonly double _speed;
    private double _life = 0.25;
    public Bullet(double x, double speed) { X = x; _speed = speed; }
    public override void Update(double dt)
    {
        X += _speed * dt;
        _life -= dt;
        if (_life <= 0.0) IsAlive = false; // 只标记，不直接改调度器列表
    }
}

public sealed class Player : Entity
{
    private readonly UpdateScheduler _scheduler;
    private double _shootCooldown = 0.0;
    public Player(UpdateScheduler scheduler) { _scheduler = scheduler; }
    public override void Update(double dt)
    {
        _shootCooldown -= dt;
        if (_shootCooldown <= 0.0)
        {
            _shootCooldown += 0.5; // 每 0.5 秒开一枪
            _scheduler.Spawn(() => new Bullet(X, 160.0));
        }
        X += 40.0 * dt; // 玩家自己以 40 px/s 前进
    }
}

public sealed class UpdateScheduler
{
    private readonly List<IUpdatable> _entities = new();
    private readonly List<IUpdatable> _pendingAdds = new();
    public int ActiveCount => _entities.Count;
    public void Add(IUpdatable entity) => _pendingAdds.Add(entity);
    // Update 期间调用：对象立刻创建，但加入列表延迟到本帧遍历结束
    public void Spawn(Func<IUpdatable> factory) => _pendingAdds.Add(factory());

    public void Update(double dt)
    {
        foreach (IUpdatable entity in _entities)
            if (entity.IsAlive) entity.Update(dt);
        // 遍历结束后统一清理死亡对象、接入新对象
        _entities.RemoveAll(e => !e.IsAlive);
        if (_pendingAdds.Count > 0)
        {
            _entities.AddRange(_pendingAdds);
            _pendingAdds.Clear();
        }
    }
}

public static class Program
{
    private const double FixedDelta = 1.0 / 60.0;
    public static void Main()
    {
        var scheduler = new UpdateScheduler();
        scheduler.Add(new Player(scheduler));
        for (int tick = 1; tick <= 58; tick++)
        {
            scheduler.Update(FixedDelta);
            if (tick == 10 || tick == 25 || tick == 40 || tick == 50 || tick == 58)
                Console.WriteLine($"tick {tick,2} (t={tick * FixedDelta:F2}s): 存活 {scheduler.ActiveCount} 个对象");
        }
    }
}`

const updateSchedulerOutput = `tick 10 (t=0.17s): 存活 2 个对象
tick 25 (t=0.42s): 存活 1 个对象
tick 40 (t=0.67s): 存活 2 个对象
tick 50 (t=0.83s): 存活 1 个对象
tick 58 (t=0.97s): 存活 1 个对象`

const playerSceneTree = `Main
└── Player (CharacterBody2D, Player.cs)
    ├── Sprite2D
    ├── CollisionShape2D
    └── HUD
        ├── DashBar (ProgressBar)
        └── StateLabel (Label)

Input Map 需要的动作：
  move_left / move_right / move_up / move_down / dash`

const playerCode = `using Godot;

public partial class Player : CharacterBody2D
{
    [Export] public float Speed { get; set; } = 300f;          // px/s
    [Export] public float DashSpeed { get; set; } = 850f;      // px/s
    [Export] public float DashDuration { get; set; } = 0.18f;  // 秒
    [Export] public float DashCooldown { get; set; } = 1.0f;   // 秒

    private float _dashTimeLeft, _dashCooldownLeft, _uiTime;
    private Vector2 _dashDirection = Vector2.Zero;
    private ProgressBar _dashBar = null!;
    private Label _stateLabel = null!;

    public override void _Ready()
    {
        // 一次性取节点并缓存，避免在每帧回调里反复 GetNode
        _dashBar = GetNode<ProgressBar>("HUD/DashBar");
        _stateLabel = GetNode<Label>("HUD/StateLabel");
        _dashBar.MaxValue = DashCooldown;
        _dashBar.Value = 0.0;
    }

    // 物理回调：默认固定 60Hz，移动、碰撞和游戏计时都在这里
    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        _dashCooldownLeft = Mathf.Max(0f, _dashCooldownLeft - dt);
        // GetVector 已处理死区和斜向归一化：斜着走不会更快
        Vector2 input = Input.GetVector("move_left", "move_right", "move_up", "move_down");

        if (_dashTimeLeft > 0f)
        {
            _dashTimeLeft -= dt;
            Velocity = _dashDirection * DashSpeed;
        }
        else if (Input.IsActionJustPressed("dash") && _dashCooldownLeft <= 0f && input != Vector2.Zero)
        {
            _dashDirection = input.Normalized();
            _dashTimeLeft = DashDuration;
            _dashCooldownLeft = DashCooldown;
            Velocity = _dashDirection * DashSpeed;
        }
        else Velocity = input * Speed;

        MoveAndSlide(); // 按 Velocity 移动并处理碰撞/斜坡
    }

    // 渲染回调：跟随渲染帧，只做表现层更新，不修改物理状态
    public override void _Process(double delta)
    {
        _uiTime += (float)delta; // 纯视觉用的累积时间，帧率无关
        bool ready = _dashCooldownLeft <= 0f;
        _stateLabel.Text = _dashTimeLeft > 0f ? "冲刺中" : ready ? "可冲刺" : $"冷却 {_dashCooldownLeft:F2}s";
        _dashBar.Value = ready ? 0.0 : _dashCooldownLeft; // 0 = 冷却完毕，满值 = 刚放完
        // 可用冲刺时让文字轻微呼吸
        float alpha = ready ? 0.65f + 0.35f * Mathf.Sin(_uiTime * 6f) : 1f;
        _stateLabel.Modulate = new Color(1f, 1f, 1f, alpha);
    }
}`

const playerBehavior = `不按方向键：玩家静止，StateLabel 显示「可冲刺」
按住 D     ：Velocity = (300, 0)，MoveAndSlide() 以 300 px/s 向右移动
按冲刺     ：0.18s 内以 850 px/s 冲出去；HUD 显示「冷却 1.00s → 0.00s」
冷却中再按 ：输入被忽略，直到 _dashCooldownLeft 归零
144Hz 屏幕 ：每秒渲染 144 次，但物理仍 60 步/秒，移动距离不变
Engine.TimeScale = 0.5：移动、冲刺、冷却全部按游戏时间慢一半`

const skillCooldownCode = `using Godot;

// 挂在任意节点上：用 delta 驱动、帧率无关的冷却计时器
public partial class SkillCooldown : Node
{
    [Signal] public delegate void FinishedEventHandler();
    [Export] public float Duration { get; set; } = 3.0f;

    public float TimeLeft { get; private set; }
    public bool IsReady => TimeLeft <= 0f;
    public float Progress => Duration <= 0f ? 1f : 1f - Mathf.Clamp(TimeLeft / Duration, 0f, 1f);

    public override void _Ready() => SetProcess(false); // 没在冷却时不调用 _Process

    public void StartCooldown(float? duration = null)
    {
        if (duration.HasValue) Duration = duration.Value;
        TimeLeft = Duration;
        SetProcess(true);
    }

    public override void _Process(double delta)
    {
        TimeLeft = Mathf.Max(0f, TimeLeft - (float)delta);
        if (TimeLeft > 0f) return;
        SetProcess(false); // 计时结束就关掉回调，避免空转
        EmitSignal(SignalName.Finished);
    }
}`


const pauseControllerCode = `using Godot;

// 挂在主场景根节点，Inspector 里把 PauseMenu 指到暂停菜单 CanvasLayer
public partial class PauseController : Node
{
    [Export] public CanvasLayer PauseMenu { get; set; } = null!;
    private bool _isPaused;

    public override void _Ready()
    {
        // 场景树暂停时，本节点仍要接收输入才能恢复游戏
        ProcessMode = ProcessModeEnum.Always;
        if (PauseMenu != null)
        {
            PauseMenu.ProcessMode = ProcessModeEnum.Always; // 子节点 Inherit，按钮也能点
            PauseMenu.Visible = false;
        }
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        if (!@event.IsActionPressed("ui_cancel")) return;
        TogglePause();
        GetViewport().SetInputAsHandled();
    }

    public void TogglePause()
    {
        _isPaused = !_isPaused;
        GetTree().Paused = _isPaused;
        if (PauseMenu != null) PauseMenu.Visible = _isPaused;
    }

    // 仅用于慢动作/快进（0.05 ~ 4.0），不要用 0 代替暂停
    public void SetSlowMotion(double scale)
        => Engine.TimeScale = System.Math.Clamp(scale, 0.05, 4.0);

    // 切场景/退出时复位，避免下一个场景继承暂停或慢动作
    public override void _ExitTree() { Engine.TimeScale = 1.0; GetTree().Paused = false; }
}`

const commonMistakesCode = `// ❌ 错误 1：把 delta 当常量，速度随帧率变化
Position.X += 5f;
// ✅ 正确：速度(px/s) × delta(s)
Position.X += Speed * (float)delta;

// ❌ 错误 2：在 _Process 里做物理移动（可变步长 + 可能穿墙）
public override void _Process(double delta) { Velocity = input * Speed; MoveAndSlide(); }
// ✅ 正确：物理移动放 _PhysicsProcess（固定 60Hz）
public override void _PhysicsProcess(double delta) { Velocity = input * Speed; MoveAndSlide(); }

// ❌ 错误 3：用「每帧减 1」当 1 秒冷却（144Hz 下约 0.4 秒就好）
_cooldownFrames--;
// ✅ 正确：按秒计时的 delta 倒计时
_cooldown -= (float)delta;

// ❌ 错误 4：只写一个暂停标志位，物理/计时器/输入照常跑
_isPaused = true;
// ✅ 正确：暂停整棵场景树，暂停菜单设 Always
GetTree().Paused = true;

// ❌ 错误 5：在 foreach 里直接删除/生成对象
foreach (var e in _enemies) { if (e.IsDead) _enemies.Remove(e); }
// ✅ 正确：遍历只读，结束后统一清理（Godot 里用 QueueFree()）
_enemies.RemoveAll(e => !e.IsAlive);`

const summaryDecision = `需要逐帧推进的逻辑放哪？
├─ 物理/碰撞/角色移动/与物理同步的计时
│    → _PhysicsProcess（固定 60Hz，_Process 做物理是错的）
├─ 相机平滑/UI 动画/纯视觉特效/非物理显示
│    → _Process（跟随渲染帧率，所有变化乘 delta）
├─ 同一类对象数量很多、需要自定义统一调度
│    → Update Method（接口 + 调度器；非 Node 模拟自己写）
├─ 整局暂停、但暂停菜单还要响应
│    → GetTree().Paused = true + 菜单/控制器 ProcessMode = Always
├─ 慢动作 / 顿帧 / 快进
│    → Engine.TimeScale（别用 0 代替暂停，退出时恢复 1.0）
└─ 只想让某个对象休眠（不跟随全局暂停）
     → SetProcess(false) / SetPhysicsProcess(false) / ProcessMode = Disabled`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">行为树与 AI 决策（BT / Utility AI / GOAP）</h1>
          <p class="text-sm text-slate-500 mt-1">从三态节点到黑板、中断与效用评分，在 Godot C# 里搭一棵能扩展、能调试的敌人 AI</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 玩法与内容 · 4/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要行为树 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要行为树：状态机之后的下一个台阶
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们用<strong>有限状态机（FSM）</strong>管理敌人：几个枚举状态 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch</code> 跳转，写起来直观又便宜。
          但敌人一旦有「巡逻 / 追击 / 攻击 / 逃跑 / 受击 / 呼叫支援」等复合行为，状态机就会暴露出三个硬伤：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>转移爆炸</strong>：每个状态都要考虑能跳到哪些状态，N 个状态最多 N×N 条边，新增一个「眩晕」状态要改一堆 switch。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>无法复用</strong>：「靠近目标」「播放攻击」这样的行为片段，在追击状态和 Boss 状态里各写一遍。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>优先级难表达</strong>：「血量低于 25% 时不管在干嘛都先逃跑」这种全局抢占，在状态机里要么加全局转移，要么每个状态都判断一次。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>行为树（Behavior Tree，BT）</strong>把「状态」换成「可组合的节点树」：控制流靠 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sequence</code>（顺序）和
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Selector</code>（选择）两种复合节点表达，叶子节点只做「判断」或「动作」。
          每帧从根节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Tick</code> 一次，节点返回 <strong>Success / Failure / Running</strong> 三态。
          它最早在 Halo 的 AI 里流行，后来《饥荒》《模拟人生》以及大多数现代引擎的 AI 工具都采用它。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">有限状态机 FSM</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">行为树 BT</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组合性</td><td class="px-4 py-2 border border-slate-200">状态之间靠跳转耦合，子行为难复用</td><td class="px-4 py-2 border border-slate-200">子树是普通节点，可整体复制/嵌套/复用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可读性</td><td class="px-4 py-2 border border-slate-200">状态少时最直观；状态多时变成蜘蛛网</td><td class="px-4 py-2 border border-slate-200">自顶向下按优先级阅读，像一段带缩进的规则</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优先级/抢占</td><td class="px-4 py-2 border border-slate-200">要在每条边或每个状态里写条件</td><td class="px-4 py-2 border border-slate-200">Selector 从左到右即优先级 + 反应式选择器可中断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调试</td><td class="px-4 py-2 border border-slate-200">看当前状态和转移表</td><td class="px-4 py-2 border border-slate-200">高亮「正在 Running 的节点路径」，问题定位到具体分支</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">最适用</td><td class="px-4 py-2 border border-slate-200">玩家、门、机关等 2~5 个状态的简单对象</td><td class="px-4 py-2 border border-slate-200">敌人 AI、Boss、NPC 日程等多层次行为</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            状态机像手写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">if (state === 'chase') ... else if ...</code> 的嵌套路由守卫；
            行为树更像<strong>路由中间件 / 策略组合</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">Selector</code> 就是「依次尝试，命中即停」的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Array.some</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Sequence</code> 就是「全部通过才继续」的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Array.every</code>；
            叶子节点像一个个可复用的小函数，拼起来就是整棵决策树。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            行为树像 Go 里的<strong>中间件链 + 责任链模式</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">Selector</code> 类似 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handle</code> 的多个路由/中间件，前一个处理成功（Success）就短路不再往后；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Sequence</code> 像一串都必须成功的校验步骤，任一步失败就提前返回错误。
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Running</code> 则对应异步处理中的「还要继续等待下一次轮询」——Go 用 channel/状态字段表达，BT 直接返回第三态。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            行为树像医院急诊的<strong>分诊流程</strong>：护士按优先级从高到低检查（Selector）——心跳骤停？直接抢救；大出血？立刻止血；发烧？按流程化验后再开药（Sequence）。
            每个步骤只回答「成功 / 失败 / 正在进行中（Running）」，做完的步骤回到分诊起点重新评估，于是新的高优先级状况能随时插队。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>行为树不是「比状态机高级」的替代品，而是不同的表达工具。玩家控制、机关开关用状态机更简单；
            需要优先级、复用、频繁增删行为的敌人/NPC 才值得上行为树。后面两节还会看到 Utility AI 和 GOAP 各自解决 BT 不擅长的问题。</p>
        </aside>
      </section>

      <!-- 2. 行为树核心 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          行为树核心：节点类型与三态语义
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一棵行为树只有四种角色：<strong>组合节点（Composite）</strong>、<strong>装饰节点（Decorator）</strong>、<strong>叶子节点（Leaf）</strong>，
          以及连接用的<strong>黑板（Blackboard）</strong>。每个节点每次 Tick 必须返回三态之一：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁应该返回它</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Success</td><td class="px-4 py-2 border border-slate-200">这一步已完成、目标达成</td><td class="px-4 py-2 border border-slate-200">条件为真；动作完成（如已发起一次攻击）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Failure</td><td class="px-4 py-2 border border-slate-200">做不了 / 条件不满足 / 目标未达成</td><td class="px-4 py-2 border border-slate-200">条件为假；动作无法执行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Running</td><td class="px-4 py-2 border border-slate-200">还没做完，下一帧继续从这里 Tick</td><td class="px-4 py-2 border border-slate-200">持续动作（移动、蓄力、等待冷却）</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"><strong>四种节点类型：</strong></p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Sequence（顺序）</strong>：从左到右执行子节点。遇到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Running</code> 立即返回 Running 并记住位置；遇到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Failure</code> 立即返回 Failure；全部 Success 才返回 Success。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Selector（选择 / 优先级）</strong>：从左到右尝试。遇到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Running</code> 立即返回 Running；遇到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Success</code> 立即返回 Success；全部 Failure 才返回 Failure。排在前面的分支优先级更高。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Decorator（装饰）</strong>：只包一个子节点，用来改写结果或加条件。常见有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Inverter</code>（反转 Success/Failure）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ConditionGuard</code>（守卫条件）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Repeat</code>（重复 N 次）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Leaf（叶子）</strong>：真正的业务。分两类——<strong>条件叶子</strong>（只读黑板，返回 Success/Failure，永远不 Running）和<strong>动作叶子</strong>（执行移动/攻击，可返回三态）。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="treeDiagram" title="🌳 敌人 AI 行为树结构" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          以这棵树为例：根 Selector 从左到右检查。假设「逃跑」条件成立且动作返回 Running，根节点就停在「逃跑」分支；
          动作完成后返回 Success，整棵树复位。下一帧再从根开始，于是「攻击」「追击」优先级随时可能接管。
          注意 Sequence / Selector 必须记录<strong>正在执行的子节点下标</strong>，否则 Running 的节点每帧都会从第一个子节点重来。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Sequence</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">for (const step of steps) { const r = await step(); if (!r.ok) return r; }</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Selector</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">for (const handler of handlers) { const r = handler(); if (r !== FAIL) return r; }</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Running</code> ≈ 返回 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Promise</code> 还没 resolve——下一帧再接着 <code class="bg-purple-100 px-1 rounded text-xs font-mono">await</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「条件」和「动作」拆成不同的叶子。条件叶子保持纯粹、无副作用、开销小（只读黑板）；
            动作叶子才修改世界状态。这样同一套条件能复用于多个分支，也方便在调试器里一眼看出是「条件不满足」还是「动作没做完」。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Running 需要「记住进度」</strong><br/>
            不少新手把 Sequence 写成每次 Tick 都从 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Children[0]</code> 重新开始，结果带 Running 的序列永远卡在第一、二步循环。
            正确做法是在组合节点里保存 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CurrentIndex</code>，并在成功/失败/复位时清零；动作自身也要准备好被 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Reset()</code> 打断。</p>
        </aside>
      </section>

      <!-- 3. Godot C# 实现基础 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Godot C# 实现：节点类层次、三态 Tick 与基础组合节点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个可直接放进 Godot C# 项目的<strong>最小完整内核</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BtCore.cs</code>）：
          抽象基类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BtNode</code> 定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Tick</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Reset</code>，
          组合节点用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CurrentIndex</code> 保存进度，装饰节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Inverter</code> 反转结果，
          叶子用委托注入，方便复用。还附带了第 4 节要用的<strong>反应式选择器</strong>与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Blackboard</code> 黑板。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="btCoreCode" title="BtCore.cs（节点基类 + Sequence/Selector + 叶子 + Blackboard）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          几个设计点值得解释：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>三态用 enum 而不是 bool</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Running</code> 是核心，少了它就退化成一次性规则求值，无法执行持续动作。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Sequence/Selector 返回时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Reset()</code></strong>：结束意味着这次「遍历」完成，下次 Tick 要从第一个子节点重新评估条件。Running 时不 Reset，保留进度。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>ReactiveSelector（反应式选择器）</strong>：每帧从左到右重新评估所有分支，高优先级分支一旦 Running/Success 就 Reset 掉之前正在 Running 的低优先级分支；普通 Selector 则停在当前 Running 的子节点上，直到它完成才重新看优先级。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Blackboard 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;string, object?&gt;</code></strong>：节点之间不互相引用，只读写共享数据。键名建议集中成常量，避免拼错字符串。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="tickFlow" title="🔁 一次 Tick 的执行流程（以根 Selector 为例）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这棵树的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Tick</code> 很像 Go 的 <strong>context + 责任链</strong>：黑板是请求上下文（<code class="bg-teal-100 px-1 rounded text-xs font-mono">context.Context</code> 里塞值），
            每个节点是链路中的一环，返回「继续 / 短路成功 / 短路失败 / 挂起等待」。区别是 Go 的中间件通常是一次性调用，而 BT 的 Running 让同一节点可以跨多帧被反复 Tick。
            想要并发的持续动作，可以把动作叶子做成 Go 里的 goroutine + 结果 channel，Tick 时做非阻塞检查。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：树结构只构建一次</strong><br/>
            行为树的节点是<strong>长期对象</strong>，在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready()</code> 里搭好即可，千万别在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code>/<code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new</code> 节点。
            C# 里每帧 new 会产生大量垃圾对象，触发 GC 卡顿；更糟的是每次新节点都会丢掉 Running 进度（<code class="bg-amber-100 px-1 rounded text-xs font-mono">CurrentIndex</code> 归零），逻辑会「每帧从头开始」。</p>
        </aside>
      </section>

      <!-- 4. 敌人 AI 树实战 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战：敌人 AI 树（巡逻 / 追击 / 攻击 / 逃跑）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把第 3 节的内核拼成一棵真实的敌人 AI：<strong>根节点用 ReactiveSelector</strong>，分支按优先级从左到右排列——
          <strong>逃跑 &gt; 攻击 &gt; 追击 &gt; 巡逻</strong>。每个动作或条件都只通过黑板（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Blackboard</code>）读取本帧数据，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 负责把位置、血量、冷却写进黑板，再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_root.Tick</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="enemyAiCode" title="EnemyAi.cs（挂在 CharacterBody2D 上，依赖 BtCore.cs）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          运行后的决策轨迹（简化示意）：
        </p>
        <div class="mb-4">
          <Code language="bash" :code="enemyTraceOutput" title="📟 Output（行为切换轨迹）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          逐条看这棵树的设计：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>逃跑</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sequence</code> = 「血量低于 25%」条件 + 「远离玩家」动作。动作返回 Running，只要血量没恢复就一直跑；恢复后动作里的守卫返回 Success 结束分支。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>攻击</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sequence</code> = 「距离 ≤ 攻击距离 且冷却结束」条件 + 「攻击」动作。动作一次性出招后返回 Success，下一帧重新评估，冷却期间自动落到追击或巡逻。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>追击</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sequence</code> = 「距离 ≤ 侦测范围」+ 「朝玩家移动」。追到攻击距离内停下等冷却；目标跑出侦测范围时动作守卫返回 Failure，让序列复位。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>巡逻</strong>：兜底动作叶子，永远 Running。没有更高优先级条件成立时，「原地走过去 → 停 1.2 秒 → 掉头」循环。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            ReactiveSelector 的优先级和 React/Vue 里的<strong>条件渲染优先级</strong>神似：
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">isFleeing ? &lt;Flee/&gt; : inRange ? &lt;Attack/&gt; : inSight ? &lt;Chase/&gt; : &lt;Patrol/&gt;</code>。
            区别是行为树每帧重新判断条件并「延续上一帧的 Running 动作」，你不用为每种状态切换手写 transition。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            这棵树像游戏里敌人的「生存本能排序」：先看自己是不是快死了（逃跑），再看眼前有没有落单的猎物（攻击），
            然后才考虑要不要追过去，最后没事干就按固定路线巡逻。每帧都从第一优先级重新确认，所以战场变化能立刻打断手头动作。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Sequence 里的条件不会自动重检</strong><br/>
            上面的逃跑和追击动作里各写了一句「守卫」判断，因为 Sequence 在子节点 Running 时只从 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CurrentIndex</code> 继续 Tick，
            <strong>不会再回头检查它的第一个条件子节点</strong>。如果血量恢复到阈值以上或玩家跑出范围，条件不会自己把动作叫停。
            第 5 节用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ConditionGuard</code> 装饰器和观察者事件把这件事做干净。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「条件」当纯函数写，把「动作」做成尽量短小、可打断的步骤；
            热更数值（速度、侦测范围、逃跑阈值）全部用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Export]</code> 暴露给 Inspector，
            策划调平衡时不用改代码。每个敌人共享节点类，但各自持有独立的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Blackboard</code> 和树实例。</p>
        </aside>
      </section>

      <!-- 5. 黑板与中断/观察者条件 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          黑板 Blackboard 与中断 / 观察者条件
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>黑板（Blackboard）</strong>是行为树的「共享内存」：世界状态（玩家位置、血量）、本树局部状态（追击目标、上次动作、计时器）都放进去。
          它的好处是解耦——条件/动作叶子只依赖黑板键，不直接持有别的节点引用，子树可以原样复制给另一个敌人用。
          但黑板也带来一个核心问题：<strong>当 Running 中的动作依赖的条件变了，谁来通知树中断？</strong>
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">两种中断机制</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">机制</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优缺点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">轮询式（并发/反应）</td><td class="px-4 py-2 border border-slate-200">每帧重新评估高优先级分支和守卫条件</td><td class="px-4 py-2 border border-slate-200">实现简单、结果可预测；条件多时有开销，且需要守好子树状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">观察者式（事件驱动）</td><td class="px-4 py-2 border border-slate-200">值变化时发事件/信号（如 Godot <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code>），黑板置「需要重评估」</td><td class="px-4 py-2 border border-slate-200">开销低、响应即时；异步与事件顺序更难调试，容易漏事件</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>① 守卫装饰器 ConditionGuard</strong>：给子树加一个「每次 Tick 前必须成立」的条件，不成立就重置子树并返回 Failure。
          把它套在逃跑/追击分支上，就不必在动作里手写守卫：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="conditionGuardCode" title="BtGuards.cs（条件守卫装饰器）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          用装饰器重写逃跑分支后，条件与动作彻底解耦，动作专注「怎么逃」，条件专注「要不要逃」：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="guardUsageCode" title="用法：把条件包在动作外面" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>② 观察者黑板</strong>：让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code> 只有在值真正变化时才发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Changed</code> 事件。
          敌人受伤时只需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code> 改一次血量；订阅者可以把标记置位，下一帧强制整棵树复位重评估（相当于「立刻打断当前 Running 分支」）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="observableBlackboardCode" title="ObservableBlackboard.cs（事件驱动置位）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里也可以直接使用引擎信号（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal] public delegate void InterruptedEventHandler(string reason);</code>），
          伤害/受击/发现玩家时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code>，AI 订阅后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_root.Reset()</code> 即可打断当前 Running 动作。
          中断不是「取消」动作的副作用，所以动作被 Reset 时记得清理自己的持续状态（速度归零、停止音效、关掉蓄力特效）。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            黑板 ≈ 请求作用域的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context.Value</code>；观察者黑板 ≈ 发布订阅（<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Cond</code> 与 channel 广播）；
            「Running 被中断」很像 Go 服务里用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ctx.Done()</code> 取消一个正在跑的长任务——<strong>取消信号到了，任务自己要在下一个检查点优雅退出</strong>，而不是被强行杀掉。
            行为树的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Reset()</code> 就是那个检查点约定。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>不要把所有值都做成观察者。高频变化的数值（位置、距离）放普通黑板，每帧刷新；
            低频但会改变决策的事件（受伤、死亡、发现/丢失玩家、进入/离开区域）才用事件中断。这样既省性能，也避免「事件风暴」把树频繁重置。</p>
        </aside>
      </section>

      <!-- 6. Utility AI -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Utility AI：用效用评分选择行为
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          行为树用「优先级 + 条件」做离散决策，擅长「先做 A，不行再做 B」；但遇到<strong>多个候选行为都合理、该选哪个</strong>时，优先级就太生硬了。
          例如敌人既残血、玩家又贴脸、旁边还有血包：是逃、是打、还是吃药？<strong>Utility AI（效用 AI）</strong>给每个行为算一个 0~1 的分数，选最高分执行。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Consideration（考量因素）</strong>：输入黑板里的数值（距离、血量比、弹药数），经过一条<strong>响应曲线</strong>映射到 0~1。曲线决定了「多远算近」：线性、反比例、指数、S 型（Sigmoid）各有手感。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Action（行为）</strong>：每个行为由若干考量组合成分数（通常相乘，再乘权重），分数最高者被执行；执行可以复用行为树的动作叶子思路。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>迟滞（Hysteresis）与最短保持时间</strong>：两个行为分数很接近时容易每帧来回切换（抖动）。常见做法是给当前行为加一点分、或要求切换候选持续领先一小段时间。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="utilitySelectorCode" title="UtilitySelector.cs（效用评分选择器）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">把它用在敌人身上：五个行为各自有评分函数，分数最高的胜出，行动逻辑和普通动作节点一样返回三态。</p>
        <div class="mb-4">
          <Code language="csharp" :code="utilityEnemyCode" title="EnemyUtilityAi.cs（效用 AI 决策示例）" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="utilityOutput" title="📟 Output（不同局势下的评分与选择）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见响应曲线</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">公式（输入 x 归一化到 0~1）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">线性</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">score = x</td><td class="px-4 py-2 border border-slate-200">距离越近越想攻击、血量越低越想逃</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反比例</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">score = 1 - x</td><td class="px-4 py-2 border border-slate-200">侦测范围内越近越兴奋</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">S 型</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">score = x*x*(3 - 2*x)</td><td class="px-4 py-2 border border-slate-200">阈值附近平滑过渡，避免突变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">门控</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">x &lt; t ? 0 : 1</td><td class="px-4 py-2 border border-slate-200">没药就不能治疗、没弹药就不能开枪</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Utility AI 很像前端/后端的<strong>加权打分排序</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">items.map(item =&gt; ({ ...item, score: score(item) })).sort((a, b) =&gt; b.score - a.score)[0]</code>。
            响应曲线就像对原始信号做 normalize 的公式；迟滞相当于「当前选中的 tab 加一点权重，避免临界值附近频繁切换」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            像 Go 的<strong>调度/负载均衡打分器</strong>：每个候选节点根据自己的负载、延迟、权重算一个分数，挑最高的处理请求；
            也像推荐系统里的加权排序。区别是游戏效用评分要每帧或每隔一小段时间重算，且要专门处理切换抖动（迟滞、冷却、最小保持时间）。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            你饿的时候会同时考虑「外卖多贵」「家里有没有菜」「现在多晚」：每个因素各自打 0~10 分，乘起来决定今晚吃什么。
            某个因素接近 0（冰箱空了）时，即使再想吃也不能做——这就是「考量相乘 + 门控」的直觉。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>Utility AI 可以和行为树混用：用 <strong>Selector 在 BT 里选大方向</strong>，用 <strong>Utility 决定多个并列行为的优先级</strong>（比如把 UtilitySelector 当一个节点挂在树里）；
            评分函数保持纯函数，输入只来自黑板，方便策划调权重和曲线而不用碰逻辑。永远给「兜底行为」留一个非零分（如巡逻/待机）。</p>
        </aside>
      </section>

      <!-- 7. GOAP -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          GOAP：目标—动作—前置条件的规划
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Utility AI 解决「选哪个」，<strong>GOAP（Goal-Oriented Action Planning，目标导向动作规划）</strong>解决「为了达成目标，我该按什么顺序做哪些事」。
          它不把步骤写死，而是告诉 AI：<strong>当前世界状态</strong>（有哪些事实为真）、<strong>目标</strong>（希望哪些事实为真）、以及一堆<strong>动作</strong>（各自的前置条件和效果、代价）。
          规划器搜索出一条从当前状态到目标状态的低价动作序列，AI 再逐个执行。最早用于《F.E.A.R.》的士兵 AI，后来《模拟人生》《杀出重围》等都有变体。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>WorldState（世界状态）</strong>：一组布尔/枚举事实，例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasOre</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hasWeapon</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">enemyDead</code>。真实项目常用位掩码（bitmask）表示，快且省内存。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Action（动作）</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Preconditions</code>（满足才能执行）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Effects</code>（执行后世界变成什么样）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cost</code>（代价）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Planner（规划器）</strong>：在状态空间里搜索，找一条总代价最小的动作序列。可以用带优先队列的 Dijkstra/A*（按代价）或 BFS（按步数），状态少时很简单。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>执行与重规划</strong>：执行计划中的当前动作；世界变化或动作失败时重新规划。执行层可以直接复用行为树的动作叶子。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="goapDiagram" title="🧭 GOAP 最小示例：从「两手空空」到「敌人死亡」" :hiddenToolbar="true" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="goapCode" title="GoapPlanner.cs（世界状态 + 动作 + 最小代价规划）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">在 Godot 里跑一个演示节点，打印规划结果：</p>
        <div class="mb-4">
          <Code language="csharp" :code="goapDemoCode" title="GoapDemo.cs（挂在 Node 上，运行 _Ready 即可看到计划）" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="goapOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          规划器没有选「空手攻击」（1 步但代价 5），而是选了「采集矿石 → 锻造武器 → 持剑攻击」（3 步总代价 4）。
          如果策划把锻造武器改成代价 10，规划器会自动改选空手攻击——<strong>不改一行 AI 逻辑，只改数据</strong>，这就是 GOAP 的价值：
          开发者只定义「动作的规则」，具体怎么组合由规划器现场搜索。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">决策方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代价 / 风险</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FSM</td><td class="px-4 py-2 border border-slate-200">枚举状态 + 手写跳转</td><td class="px-4 py-2 border border-slate-200">状态少、行为固定（玩家、机关、门）</td><td class="px-4 py-2 border border-slate-200">低；状态一多难维护</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">行为树 BT</td><td class="px-4 py-2 border border-slate-200">优先级树 + Running 三态</td><td class="px-4 py-2 border border-slate-200">敌人/NPC 的固定行为体系与优先级抢占</td><td class="px-4 py-2 border border-slate-200">中；树深了难读，需要设计工具</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Utility AI</td><td class="px-4 py-2 border border-slate-200">数值评分选最高分行为</td><td class="px-4 py-2 border border-slate-200">多个并列行为需要连续权衡（该逃还是该打）</td><td class="px-4 py-2 border border-slate-200">中；要调曲线和迟滞，行为不可预测性高</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GOAP</td><td class="px-4 py-2 border border-slate-200">动作前置/效果 + 搜索规划</td><td class="px-4 py-2 border border-slate-200">需要多步组合、环境多变、行为可涌现（潜入/生存）</td><td class="px-4 py-2 border border-slate-200">高；状态空间爆炸、计划不稳定，需要调试工具</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            GOAP 像<strong>导航地图 App</strong>：你只告诉它「我要到公司」（目标）和当前所在位置（世界状态），它按各路段的通行条件和耗时（动作的前置条件、效果和代价）现场算出一条最优路线。
            新修了一条路或者堵车（世界变了），它重新规划，而不是提前把所有路线都写死。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            GOAP 的规划器很像 Go 服务里的<strong>DAG 任务编排 / 工作流调度</strong>：每个动作有前置依赖（preconditions）和产出（effects），调度器找一条从当前依赖状态到目标的可执行路径。
            区别是后端任务图通常是人工定义好的 DAG，而 GOAP 的状态由运行时事实动态组合，搜索空间可能指数增长——所以生产里要限制事实数量、加规划预算（如限制展开节点数、规划间隔）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：GOAP 不是银弹</strong><br/>
            世界状态和动作一多，组合状态会爆炸；上面的 BFS/Dijkstra 只适合几十个以内的事实。真实项目常见做法：用位掩码/枚举压缩状态、限制每次规划最多展开 N 个节点、
            动作执行失败时立刻重规划、给计划加上超时。若你的敌人行为其实很简单，行为树/Utility 会更省心也更可控。</p>
        </aside>
      </section>

      <!-- 8. 调试与可视化 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          行为树调试与可视化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          行为树的问题往往不是「报错」，而是「AI 怎么突然不动了 / 为什么一直不攻击」。因为决策是树状、跨帧的，单纯打日志很难看清。
          调试的核心目标是回答两个问题：<strong>这一帧走了哪些节点？</strong> 和 <strong>每个节点返回了什么状态、读取了什么黑板值？</strong>
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>给节点起名字</strong>：每个节点（或子树）持有可读的名称，调试路径输出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Root/Selector/Attack/Sequence</code>，比「第 3 个孩子」好懂一百倍。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>只在状态变化时打印</strong>：记录上一帧动作名（黑板里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">action</code> 键），变化时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Print</code> 一次，避免刷屏。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>游戏内可视化</strong>：用 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw()</code> 画攻击/侦测范围，再在每个敌人头顶显示当前动作与关键分数；开 <strong>Debug → Visible Collision Shapes</strong> 检查物理范围。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>断点/编辑器工具</strong>：用 VS Code / Rider 附加进程在动作叶子上打断点；树再复杂时，给编辑器写一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EditorPlugin</code> 或运行时面板，高亮 Running 路径（很多商业引擎的行为树编辑器就是这个原理）。</span> </li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">下面是一个挂在敌人节点下的轻量调试视图（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code> 子节点），用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw</code> 实时画出范围圈和当前动作：</p>
        <div class="mb-4">
          <Code language="csharp" :code="enemyDebugCode" title="EnemyAiDebug.cs（挂在 EnemyAi 下的子节点）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          需要给第 4 节的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyAi</code> 补一行只读属性：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public string DebugActionText =&gt; _bb.Get("action", "Idle");</code>。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">更复杂的树可以加一层「轨迹记录」：在黑板里写进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lastAction</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chosenScore</code>，把每帧变化追加到环形缓冲区，卡死时导出最近 120 帧：</p>
        <div class="mb-4">
          <Code language="text" :code="debugTrace" title="🧾 动作切换轨迹示例（导出最近若干帧）" :hiddenToolbar="true" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="debugChecklist" title="🔍 排查树不工作的顺序" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            给节点起名 + 高亮 Running 路径，就像 Vue DevTools 里的<strong>组件树</strong>：你能看到哪一层在渲染、props 是什么；
            动作切换轨迹像 Redux DevTools 的 <strong>action log</strong>，事后回放就能知道「为什么跳到了这个状态」。
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Draw</code> 可视化则像在页面上叠一层 debug 边框。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>开发构建里打开调试绘制和轨迹记录，发布构建关闭（用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">OS.IsDebugBuild()</code> 或导出开关控制）；
            节点名字用统一命名（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Flee</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Attack</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Chase</code>），日志与可视化共用一套名字，排查时能一一对上。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果一个动作看起来「每帧都在重新决定」，先检查它是不是返回了 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Success</code> 而不是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Running</code>；
            如果「卡住不动」，先看黑板值是否真的在刷新（比如忘记在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里同步距离），再检查动作是否返回了 Running 但什么都没做。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与反模式
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧 new 节点/黑板</td><td class="px-4 py-2 border border-slate-200">GC 压力 + Running 进度丢失，行为每帧重启</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 建树，复用节点与黑板字典</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">动作返回 Success 而不是 Running</td><td class="px-4 py-2 border border-slate-200">持续动作每帧被当成「做完」，优先级反复重选、动画抖动</td><td class="px-4 py-2 border border-slate-200">只有真的完成（攻击出招、到达目标）才返回 Success；未完成返回 Running</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Running 时丢状态/不处理 Reset</td><td class="px-4 py-2 border border-slate-200">被中断后速度/计时器/特效残留</td><td class="px-4 py-2 border border-slate-200">动作自身保存状态并实现清理，组合节点失败时调用 Reset</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">条件与动作耦合</td><td class="px-4 py-2 border border-slate-200">一个叶子里既判断又执行，无法复用、调试时分不清失败原因</td><td class="px-4 py-2 border border-slate-200">条件叶子只读黑板；动作叶子只执行；需要自动中断用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ConditionGuard</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">条件写在 Sequence 里却指望自动重检</td><td class="px-4 py-2 border border-slate-200">动作 Running 期间条件失效但动作继续</td><td class="px-4 py-2 border border-slate-200">用反应式选择器处理跨分支抢占；分支内用守卫装饰器/观察者事件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">树太深、职责杂糅</td><td class="px-4 py-2 border border-slate-200">十几层嵌套后没人敢改；一个动作做三件事</td><td class="px-4 py-2 border border-slate-200">用子树（SubTree）拆分复合行为，单个动作只做一件事，给子树命名</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Utility 无迟滞/无兜底行为</td><td class="px-4 py-2 border border-slate-200">临界值附近每帧切换行为抖动，或所有分数为 0 时原地发呆</td><td class="px-4 py-2 border border-slate-200">当前行为加分/最短保持时间；巡逻或待机永远有非零分</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GOAP 状态/动作无限制膨胀</td><td class="px-4 py-2 border border-slate-200">规划搜索卡帧、计划频繁失效</td><td class="px-4 py-2 border border-slate-200">压缩状态（位掩码）、限展开节点数、限制规划频率与重规划条件</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：共享静态状态是多人 AI 的隐形炸弹</strong><br/>
            不要用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">static</code> 字段保存「当前目标/冷却计时器」，也不要在 lambda 里捕获外部可变变量当作共享黑板。
            两个敌人共用一个静态值，会出现「A 攻击导致 B 也进冷却」「A 逃跑让 B 也逃跑」的灵异现象。每个 AI 实例各自持有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Blackboard</code>、树和状态。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把行为树当状态机写</strong><br/>
            如果每个动作叶子都在里面对另一个动作喊「你该开始了」，或者用全局 flag 让别的分支停下，那其实是把状态机硬塞进树里。
            保持「父节点控流向、叶子只读写黑板、条件只判断」的单一职责；分支间需要抢占就靠 Selector 顺序 + 中断机制。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>行为树 = 组合节点（Sequence/Selector）+ 装饰节点（Inverter/ConditionGuard）+ 叶子（条件/动作），每帧 Tick 返回 Success / Failure / Running 三态。</strong></span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Running 是灵魂</strong>：组合节点记住 CurrentIndex，动作记住自己的持续状态，被 Reset 时负责清理；节点在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 构建一次，不要每帧 new。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>黑板解耦节点</strong>：数据只走黑板；跨分支高优先级抢占用 ReactiveSelector，分支内条件失效用 ConditionGuard 或观察者事件中断。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Utility AI 用评分做连续权衡</strong>：考量曲线 + 权重 + 迟滞，适合「多个行为都合理时选最优」；记得留兜底行为。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>GOAP 用搜索做多步规划</strong>：世界状态 + 动作前置/效果/代价，找最小代价计划；适合环境多变、需要组合涌现的 AI，注意状态空间预算。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>选型口诀</strong>：状态少 → FSM；固定行为 + 优先级抢占 → 行为树；连续权衡选行为 → Utility；多步组合规划 → GOAP。它们可以混用，行为树里常直接嵌入 UtilitySelector。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可调试性决定寿命</strong>：节点命名、动作变化日志、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Draw</code> 范围可视化、轨迹记录，缺一不可。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="summaryChecklist" title="✅ 落地检查清单" :hiddenToolbar="true" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一篇进入<strong>优化与数据</strong>模块：从「脏标记与数据局部性」开始，
            你会看到同一套「只在需要时计算、让内存访问更连续」的思想如何用在 UI 更新、碰撞体同步和大量子弹模拟上。
            行为树本身也可以受益于这些优化——比如 Utility 评分不必每帧算，按脏标记或固定间隔重算即可。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-gameplay-3-strategy-balance'" text="← 上一节：策略与数值平衡" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-opt-1-dirty-flag'" text="下一节：脏标记与数据局部性 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要行为树" },
  { id: "sec-2", name: "节点类型与三态" },
  { id: "sec-3", name: "Godot C# 实现基础" },
  { id: "sec-4", name: "敌人 AI 树实战" },
  { id: "sec-5", name: "黑板与中断/观察者" },
  { id: "sec-6", name: "Utility AI" },
  { id: "sec-7", name: "GOAP 规划" },
  { id: "sec-8", name: "调试与可视化" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 行为树结构图
const treeDiagram = `ReactiveSelector (根：从左到右优先级)
├─ [1] Sequence 逃跑
│   ├─ Condition: 血量比例 < 0.25
│   └─ Action:   远离玩家 (Running)
├─ [2] Sequence 攻击
│   ├─ Condition: 距离 <= 攻击距离 且 冷却结束
│   └─ Action:   出招一次 (Success)
├─ [3] Sequence 追击
│   ├─ Condition: 距离 <= 侦测范围
│   └─ Action:   朝玩家移动 (Running，到达攻击距离后停下)
└─ [4] Action 巡逻 (兜底，永远 Running)
    往返巡逻点 -> 等待 1.2s -> 掉头`

// 一次 Tick 流程
const tickFlow = `Tick(root, bb, delta)
 1. _PhysicsProcess 把 dynamic 数据写入黑板（距离、血量、冷却）
 2. 根节点 ReactiveSelector 从左到右依次 Tick 子节点
 3. 子节点 Sequence 先 Tick 条件叶子：
      条件为 false -> Sequence 复位并返回 Failure -> 尝试下一个分支
 4. 条件为 true -> Tick 动作叶子：
      返回 Success -> 分支完成，Selector 返回 Success 并复位之前 Running 的分支
      返回 Running -> Selector 记住该分支，直接返回 Running（保留进度）
      返回 Failure -> 复位该 Sequence，继续下一个分支
 5. 所有分支都 Failure -> 根返回 Failure（本帧无动作）
 6. 下一帧重复 1-4：高优先级条件重新检查，可抢占低优先级 Running 分支`

// 第 3 节：行为树核心内核
const btCoreCode = `using System;
using System.Collections.Generic;

namespace GameAi;

public enum BtStatus
{
    Success,
    Failure,
    Running
}

// 所有行为树节点的基类
public abstract class BtNode
{
    protected BtNode? Parent;

    public void SetParent(BtNode parent) => Parent = parent;

    // 被中断或遍历结束时清理自身进度（动作叶子可重写来做清理）
    public virtual void Reset() { }

    public abstract BtStatus Tick(Blackboard bb, float delta);
}

// 组合节点基类：持有子节点，并记住正在 Running 的子节点下标
public abstract class BtComposite : BtNode
{
    protected readonly List<BtNode> Children = new();
    protected int CurrentIndex;

    public BtComposite Add(BtNode child)
    {
        child.SetParent(this);
        Children.Add(child);
        return this;
    }

    public override void Reset()
    {
        CurrentIndex = 0;
        foreach (var child in Children)
            child.Reset();
    }
}

// Sequence：从左到右依次执行；任一 Failure 立即失败；全部 Success 才成功
public sealed class Sequence : BtComposite
{
    public override BtStatus Tick(Blackboard bb, float delta)
    {
        while (CurrentIndex < Children.Count)
        {
            var status = Children[CurrentIndex].Tick(bb, delta);
            if (status == BtStatus.Running)
                return BtStatus.Running;   // 保留 CurrentIndex，下一帧从这里继续

            if (status == BtStatus.Failure)
            {
                Reset();                   // 本次遍历结束，下次从头评估
                return BtStatus.Failure;
            }

            CurrentIndex++;                // 当前子节点成功，推进到下一个
        }

        Reset();
        return BtStatus.Success;
    }
}

// Selector：从左到右尝试；任一 Success 立即成功；全部 Failure 才失败
public sealed class Selector : BtComposite
{
    public override BtStatus Tick(Blackboard bb, float delta)
    {
        while (CurrentIndex < Children.Count)
        {
            var status = Children[CurrentIndex].Tick(bb, delta);
            if (status == BtStatus.Running)
                return BtStatus.Running;

            if (status == BtStatus.Success)
            {
                Reset();
                return BtStatus.Success;
            }

            CurrentIndex++;                // 当前分支失败，尝试下一个
        }

        Reset();
        return BtStatus.Failure;
    }
}

// 反应式选择器：每帧从第一个分支重新评估；高优先级分支 Running/Success 时
// 中断并 Reset 之前正在 Running 的低优先级分支
public sealed class ReactiveSelector : BtComposite
{
    private BtNode? _running;

    public override BtStatus Tick(Blackboard bb, float delta)
    {
        for (int i = 0; i < Children.Count; i++)
        {
            var status = Children[i].Tick(bb, delta);
            if (status == BtStatus.Running)
            {
                if (_running != null && _running != Children[i])
                    _running.Reset();      // 低于当前分支的旧 Running 分支被抢占
                _running = Children[i];
                return BtStatus.Running;
            }

            if (status == BtStatus.Success)
            {
                if (_running != null)
                {
                    _running.Reset();
                    _running = null;
                }
                return BtStatus.Success;
            }
        }

        if (_running != null)
        {
            _running.Reset();
            _running = null;
        }
        return BtStatus.Failure;
    }
}

// 装饰节点基类：只包一个子节点
public abstract class BtDecorator : BtNode
{
    protected readonly BtNode Child;

    protected BtDecorator(BtNode child)
    {
        Child = child;
        child.SetParent(this);
    }

    public override void Reset() => Child.Reset();
}

// Inverter：反转 Success 与 Failure，Running 原样透传
public sealed class Inverter : BtDecorator
{
    public Inverter(BtNode child) : base(child) { }

    public override BtStatus Tick(Blackboard bb, float delta)
    {
        return Child.Tick(bb, delta) switch
        {
            BtStatus.Success => BtStatus.Failure,
            BtStatus.Failure => BtStatus.Success,
            _ => BtStatus.Running
        };
    }
}

// 条件叶子：只读黑板，永远不返回 Running
public sealed class ConditionLeaf : BtNode
{
    private readonly Func<Blackboard, bool> _predicate;

    public ConditionLeaf(Func<Blackboard, bool> predicate) => _predicate = predicate;

    public override BtStatus Tick(Blackboard bb, float delta)
        => _predicate(bb) ? BtStatus.Success : BtStatus.Failure;
}

// 动作叶子：执行行为，可返回三态
public sealed class ActionLeaf : BtNode
{
    private readonly Func<Blackboard, float, BtStatus> _action;

    public ActionLeaf(Func<Blackboard, float, BtStatus> action) => _action = action;

    public override BtStatus Tick(Blackboard bb, float delta) => _action(bb, delta);
}

// 黑板：节点间共享数据，不在节点之间互相持有引用
public sealed class Blackboard
{
    private readonly Dictionary<string, object?> _data = new();

    public void Set<T>(string key, T value) => _data[key] = value;

    public T Get<T>(string key, T fallback = default!)
        => _data.TryGetValue(key, out var value) && value is T typed ? typed : fallback;

    public bool Has(string key) => _data.ContainsKey(key);
}`

// 第 4 节：敌人 AI 树
const enemyAiCode = `using Godot;

namespace GameAi;

public partial class EnemyAi : CharacterBody2D
{
    [Export] public float MoveSpeed = 140f;
    [Export] public float AttackRange = 48f;
    [Export] public float DetectRange = 220f;
    [Export] public float FleeHealthRatio = 0.25f;
    [Export] public NodePath PlayerPath = "../Player";

    private Node2D _player = null!;
    private BtNode _root = null!;
    private readonly Blackboard _bb = new();
    private Vector2 _patrolOrigin;
    private float _health = 100f;
    private float _maxHealth = 100f;
    private float _attackCooldown;

    // 供调试视图读取当前动作
    public string DebugActionText => _bb.Get("action", "Idle");

    public override void _Ready()
    {
        _player = GetNode<Node2D>(PlayerPath);
        _patrolOrigin = GlobalPosition;

        // 黑板初值：只初始化一次，之后每帧更新动态值
        _bb.Set("healthRatio", 1f);
        _bb.Set("distance", 9999f);
        _bb.Set("attackCooldown", 0f);
        _bb.Set("patrolDir", 1);
        _bb.Set("patrolWait", 0f);
        _bb.Set("action", "Idle");

        // 根 ReactiveSelector：分支从左到右即优先级 逃跑 > 攻击 > 追击 > 巡逻
        _root = new ReactiveSelector()
            .Add(new Sequence()
                .Add(new ConditionLeaf(bb => bb.Get<float>("healthRatio") < FleeHealthRatio))
                .Add(new ActionLeaf(Flee)))
            .Add(new Sequence()
                .Add(new ConditionLeaf(bb =>
                    bb.Get<float>("distance") <= AttackRange &&
                    bb.Get<float>("attackCooldown") <= 0f))
                .Add(new ActionLeaf(Attack)))
            .Add(new Sequence()
                .Add(new ConditionLeaf(bb => bb.Get<float>("distance") <= DetectRange))
                .Add(new ActionLeaf(Chase)))
            .Add(new ActionLeaf(Patrol));
    }

    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        if (_attackCooldown > 0f)
            _attackCooldown -= dt;

        // 每帧刷新黑板中的动态事实
        _bb.Set("healthRatio", _health / _maxHealth);
        _bb.Set("distance", GlobalPosition.DistanceTo(_player.GlobalPosition));
        _bb.Set("attackCooldown", _attackCooldown);

        _root.Tick(_bb, dt);
    }

    // ---- 动作叶子 ----

    private BtStatus Flee(Blackboard bb, float delta)
    {
        bb.Set("action", "Flee");
        // 守卫：血量恢复到阈值以上就结束逃跑（第 5 节的 ConditionGuard 可自动接管）
        if (bb.Get<float>("healthRatio") >= FleeHealthRatio)
            return BtStatus.Success;

        Vector2 away = (GlobalPosition - _player.GlobalPosition).Normalized();
        Velocity = away * MoveSpeed * 1.15f;
        MoveAndSlide();
        return BtStatus.Running;
    }

    private BtStatus Attack(Blackboard bb, float delta)
    {
        bb.Set("action", "Attack");
        Velocity = Vector2.Zero;
        MoveAndSlide();

        _attackCooldown = 1.0f;   // 一次出招耗时 1 秒冷却
        GD.Print($"[Enemy] 攻击玩家！HP = {_health:0}/{_maxHealth:0}");
        return BtStatus.Success;  // 出招是一次性动作
    }

    private BtStatus Chase(Blackboard bb, float delta)
    {
        bb.Set("action", "Chase");

        float distance = bb.Get<float>("distance");
        if (distance > DetectRange)
            return BtStatus.Failure;  // 目标丢失：让父 Sequence 复位

        if (distance <= AttackRange)
        {
            // 已经进入攻击距离但还在冷却：原地等待，等冷却结束后被攻击分支抢占
            Velocity = Vector2.Zero;
            MoveAndSlide();
            return BtStatus.Running;
        }

        Vector2 toPlayer = (_player.GlobalPosition - GlobalPosition).Normalized();
        Velocity = toPlayer * MoveSpeed;
        MoveAndSlide();
        return BtStatus.Running;
    }

    private BtStatus Patrol(Blackboard bb, float delta)
    {
        bb.Set("action", "Patrol");

        float wait = bb.Get("patrolWait", 0f);
        if (wait > 0f)
        {
            bb.Set("patrolWait", wait - delta);
            Velocity = Vector2.Zero;
            MoveAndSlide();
            return BtStatus.Running;
        }

        int dir = bb.Get("patrolDir", 1);
        Vector2 target = _patrolOrigin + new Vector2(dir * 120f, 0f);
        if (GlobalPosition.DistanceTo(target) < 4f)
        {
            bb.Set("patrolWait", 1.2f);
            bb.Set("patrolDir", -dir);
            return BtStatus.Running;
        }

        Velocity = (target - GlobalPosition).Normalized() * MoveSpeed * 0.5f;
        MoveAndSlide();
        return BtStatus.Running;
    }

    public void TakeDamage(float amount)
    {
        _health = Mathf.Max(0f, _health - amount);
    }
}`

// 敌人 AI 运行轨迹
const enemyTraceOutput = `[Enemy] 攻击玩家！HP = 100/100
[t=0.0s] Patrol  Running  (distance=310)
[t=1.3s] Chase   Running  (distance=180)
[t=2.1s] Attack  Success  (distance=42, cooldown=0)
[Enemy] 攻击玩家！HP = 100/100
[t=2.2s] Chase   Running  (distance=40, cooldown=0.9 -> 原地等待)
[t=3.2s] Attack  Success  (distance=44, cooldown=0)
[Enemy] 攻击玩家！HP = 100/100
[t=4.0s] Flee    Running  (healthRatio=0.20)
[t=6.5s] Patrol  Running  (玩家已远离)`

// 条件守卫装饰器
const conditionGuardCode = `using System;

namespace GameAi;

// 条件守卫：每次 Tick 子节点前先检查条件；
// 条件不成立时，若子树之前是 Running，则打断并复位它
public sealed class ConditionGuard : BtDecorator
{
    private readonly Func<Blackboard, bool> _condition;
    private bool _wasRunning;

    public ConditionGuard(Func<Blackboard, bool> condition, BtNode child)
        : base(child)
    {
        _condition = condition;
    }

    public override BtStatus Tick(Blackboard bb, float delta)
    {
        if (!_condition(bb))
        {
            if (_wasRunning)
            {
                Child.Reset();       // 打断正在进行的动作，让它清理状态
                _wasRunning = false;
            }
            return BtStatus.Failure;
        }

        var status = Child.Tick(bb, delta);
        _wasRunning = status == BtStatus.Running;
        return status;
    }

    public override void Reset()
    {
        _wasRunning = false;
        base.Reset();
    }
}`

// 守卫用法
const guardUsageCode = `// 场景：敌人只要残血就逃跑，回血到阈值以上立刻停止逃跑
// 条件写在 Guard 上，动作不用再关心"什么时候不该逃"
BtNode fleeBranch = new ConditionGuard(
    bb => bb.Get<float>("healthRatio") < 0.25f,
    new ActionLeaf(Flee));

// 追击分支同理：玩家离开侦测范围自动中断追击
BtNode chaseBranch = new ConditionGuard(
    bb => bb.Get<float>("distance") <= DetectRange,
    new ActionLeaf(Chase));

// 根节点装配（条件不再需要单独作为 Sequence 的第一个孩子）
BtNode root = new ReactiveSelector()
    .Add(fleeBranch)
    .Add(new Sequence()
        .Add(new ConditionLeaf(bb => bb.Get<float>("distance") <= AttackRange &&
                                     bb.Get<float>("attackCooldown") <= 0f))
        .Add(new ActionLeaf(Attack)))
    .Add(chaseBranch)
    .Add(new ActionLeaf(Patrol));`

// 观察者黑板
const observableBlackboardCode = `using System;
using System.Collections.Generic;

namespace GameAi;

// 事件版黑板：只有值真正变化时才通知订阅者
public sealed class ObservableBlackboard
{
    public event Action<string>? Changed;

    private readonly Dictionary<string, object?> _data = new();

    public void Set<T>(string key, T value)
    {
        if (_data.TryGetValue(key, out var old) && Equals(old, value))
            return;                       // 值没变，不打扰任何人

        _data[key] = value;
        Changed?.Invoke(key);             // 通知：某事实变了
    }

    public T Get<T>(string key, T fallback = default!)
        => _data.TryGetValue(key, out var v) && v is T typed ? typed : fallback;

    public bool Has(string key) => _data.ContainsKey(key);
}

// 使用方：低频关键事件触发"整树复位重评估"
public sealed class EnemyBrain
{
    private readonly ObservableBlackboard _bb = new();
    private readonly BtNode _root;
    private bool _interruptRequested;

    public EnemyBrain(BtNode root)
    {
        _root = root;
        // 受伤、发现/丢失玩家这类关键事实变化 -> 请求中断
        _bb.Changed += key =>
        {
            if (key is "hurt" or "playerSpotted" or "playerLost")
                _interruptRequested = true;
        };
    }

    public void Tick(float delta)
    {
        if (_interruptRequested)
        {
            _root.Reset();                // 下一次 Tick 从根重新开始
            _interruptRequested = false;
        }
        _root.Tick(_bb, delta);
    }
}`

// Utility 选择器
const utilitySelectorCode = `using System;
using System.Collections.Generic;
using Godot;

namespace GameAi;

public sealed class UtilityAction
{
    public string Name = "";
    public Func<Blackboard, float> Score = _ => 0f;
    public Func<Blackboard, float, BtStatus> Execute = (_, _) => BtStatus.Failure;
    public Action? OnExit;
}

// 效用选择器：给每个行为打分，选最高分执行；带最小保持时间与迟滞，避免抖动
public sealed class UtilitySelector : BtNode
{
    private readonly List<UtilityAction> _actions = new();
    private UtilityAction? _current;
    private float _holdTimer;

    public float MinHold = 0.3f;        // 切换行为后的最短保持时间（秒）
    public float CurrentBonus = 0.08f;  // 迟滞奖励：给当前行为一点加分

    public UtilitySelector Add(
        string name,
        Func<Blackboard, float> score,
        Func<Blackboard, float, BtStatus> execute,
        Action? onExit = null)
    {
        _actions.Add(new UtilityAction
        {
            Name = name,
            Score = score,
            Execute = execute,
            OnExit = onExit
        });
        return this;
    }

    public override BtStatus Tick(Blackboard bb, float delta)
    {
        if (_actions.Count == 0)
            return BtStatus.Failure;

        // 只在没有当前行为、或保持时间结束时重新评分
        if (_current == null || _holdTimer <= 0f)
        {
            UtilityAction best = _actions[0];
            float bestScore = float.NegativeInfinity;

            foreach (var action in _actions)
            {
                float score = Mathf.Clamp(action.Score(bb), 0f, 1f);
                if (action == _current)
                    score += CurrentBonus;   // 迟滞：当前行为略微占优

                if (score > bestScore)
                {
                    bestScore = score;
                    best = action;
                }
            }

            if (best != _current)
            {
                _current?.OnExit?.Invoke();  // 让旧行为清理持续状态
                _current = best;
                _holdTimer = MinHold;
                bb.Set("chosenAction", _current.Name);
                bb.Set("chosenScore", bestScore);
            }
        }

        _holdTimer -= delta;
        return _current!.Execute(bb, delta);
    }

    public override void Reset()
    {
        _current?.OnExit?.Invoke();
        _current = null;
        _holdTimer = 0f;
        foreach (var action in _actions)
            action.OnExit = action.OnExit; // 占位：动作自身状态由 OnExit/Execute 管理
    }
}`

// Utility 敌人示例
const utilityEnemyCode = `using Godot;

namespace GameAi;

public partial class EnemyUtilityAi : CharacterBody2D
{
    [Export] public float MoveSpeed = 140f;
    [Export] public float AttackRange = 48f;
    [Export] public float DetectRange = 240f;
    [Export] public NodePath PlayerPath = "../Player";

    private Node2D _player = null!;
    private UtilitySelector _brain = null!;
    private readonly Blackboard _bb = new();
    private Vector2 _patrolOrigin;
    private float _health = 100f;
    private float _attackCooldown;
    private string _lastChosen = "";

    public override void _Ready()
    {
        _player = GetNode<Node2D>(PlayerPath);
        _patrolOrigin = GlobalPosition;

        _brain = new UtilitySelector { MinHold = 0.4f }
            .Add("Heal",   ScoreHeal,   DoHeal)
            .Add("Attack", ScoreAttack, DoAttack)
            .Add("Chase",  ScoreChase,  DoChase)
            .Add("Flee",   ScoreFlee,   DoFlee)
            .Add("Patrol", ScorePatrol, DoPatrol);
    }

    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        if (_attackCooldown > 0f)
            _attackCooldown -= dt;

        _bb.Set("healthRatio", _health / 100f);
        _bb.Set("distance", GlobalPosition.DistanceTo(_player.GlobalPosition));
        _bb.Set("attackCooldown", _attackCooldown);
        _bb.Set("hasPotion", true);   // 示例：固定有药

        _brain.Tick(_bb, dt);

        string chosen = _bb.Get("chosenAction", "");
        if (chosen != _lastChosen)
        {
            _lastChosen = chosen;
            GD.Print($"[Utility] 选择 {chosen} (score={_bb.Get<float>("chosenScore"):0.00}, " +
                     $"hp={_bb.Get<float>("healthRatio"):0.00}, dist={_bb.Get<float>("distance"):0})");
        }
    }

    // ---- 效用评分：每个返回 0~1 ----

    private float ScoreHeal(Blackboard bb)
    {
        // 门控：没药就 0 分；有药且缺血时线性升高
        if (!bb.Get("hasPotion", false))
            return 0f;

        float missing = 1f - bb.Get<float>("healthRatio");
        return Mathf.Clamp(missing * 1.4f, 0f, 1f);
    }

    private float ScoreAttack(Blackboard bb)
    {
        // 冷却中不能攻击
        if (bb.Get<float>("attackCooldown") > 0f)
            return 0f;

        float dist = bb.Get<float>("distance");
        if (dist > AttackRange)
            return 0f;

        // 线性曲线：距离越近越想打
        return 1f - Mathf.Clamp(dist / AttackRange, 0f, 1f);
    }

    private float ScoreChase(Blackboard bb)
    {
        float dist = bb.Get<float>("distance");
        if (dist > DetectRange)
            return 0f;

        // 反比例曲线：越近越有动力追，上限 0.8 让攻击在贴脸时能压过追击
        return Mathf.Clamp(1f - dist / DetectRange, 0f, 1f) * 0.8f;
    }

    private float ScoreFlee(Blackboard bb)
    {
        float missing = 1f - bb.Get<float>("healthRatio");
        // 门控 + 高权重：血量掉到 30% 以下才想跑
        return missing > 0.7f ? 0.95f : 0f;
    }

    private float ScorePatrol(Blackboard bb)
    {
        // 兜底行为永远有分数，避免所有候选为 0 时发呆
        float dist = bb.Get<float>("distance");
        return dist > DetectRange ? 0.45f : 0.05f;
    }

    // ---- 动作实现 ----

    private BtStatus DoHeal(Blackboard bb, float delta)
    {
        _health = Mathf.Min(100f, _health + 40f * delta);
        Velocity = Vector2.Zero;
        MoveAndSlide();
        return _health < 100f ? BtStatus.Running : BtStatus.Success;
    }

    private BtStatus DoAttack(Blackboard bb, float delta)
    {
        Velocity = Vector2.Zero;
        MoveAndSlide();
        _attackCooldown = 1.0f;
        return BtStatus.Success;
    }

    private BtStatus DoChase(Blackboard bb, float delta)
    {
        if (bb.Get<float>("distance") <= AttackRange)
        {
            Velocity = Vector2.Zero;
            MoveAndSlide();
            return BtStatus.Running;
        }

        Vector2 dir = (_player.GlobalPosition - GlobalPosition).Normalized();
        Velocity = dir * MoveSpeed;
        MoveAndSlide();
        return BtStatus.Running;
    }

    private BtStatus DoFlee(Blackboard bb, float delta)
    {
        Vector2 dir = (GlobalPosition - _player.GlobalPosition).Normalized();
        Velocity = dir * MoveSpeed * 1.15f;
        MoveAndSlide();
        return BtStatus.Running;
    }

    private BtStatus DoPatrol(Blackboard bb, float delta)
    {
        // 简化巡逻：左右缓慢移动
        Velocity = new Vector2(Mathf.Sin(Time.GetTicksMsec() / 1000f) * 60f, 0f);
        MoveAndSlide();
        return BtStatus.Running;
    }
}`

const utilityOutput = `[Utility] 选择 Patrol (score=0.45, hp=1.00, dist=320)
[Utility] 选择 Chase  (score=0.55, hp=1.00, dist=75)
[Utility] 选择 Attack (score=0.43, hp=1.00, dist=20)
[Utility] 选择 Chase  (score=0.36, hp=1.00, dist=28)
[Utility] 选择 Heal   (score=0.84, hp=0.40, dist=28)
[Utility] 选择 Flee   (score=0.95, hp=0.20, dist=30)`

// GOAP 示意图
const goapDiagram = `世界状态事实（WorldState）：
  当前: {}（两手空空）
  目标: {"enemyDead"}

动作表：
  采集矿石   前置: []          效果: +hasOre      代价 1
  锻造武器   前置: [hasOre]    效果: +hasWeapon   代价 2
  空手攻击   前置: []          效果: +enemyDead   代价 5
  持剑攻击   前置: [hasWeapon] 效果: +enemyDead   代价 1

规划搜索（按总代价取最小）：
  {} --采集矿石(1)--> {hasOre}
     --锻造武器(2)--> {hasOre, hasWeapon}
     --持剑攻击(1)--> {hasOre, hasWeapon, enemyDead}   ✓ 总代价 4
  对比：{} --空手攻击(5)--> {enemyDead}                总代价 5（更贵，不选）`

// GOAP 规划器
const goapCode = `using System;
using System.Collections.Generic;

namespace GameAi;

// 世界状态：用一组事实表示。生产项目可替换为位掩码/枚举以提速
public sealed class WorldState
{
    public readonly HashSet<string> Facts = new();

    public WorldState(params string[] facts)
    {
        foreach (var fact in facts)
            Facts.Add(fact);
    }

    public bool Has(string fact) => Facts.Contains(fact);

    public WorldState Clone()
    {
        var copy = new WorldState();
        foreach (var fact in Facts)
            copy.Facts.Add(fact);
        return copy;
    }

    public override string ToString()
        => "{" + string.Join(", ", Facts) + "}";
}

public sealed class GoapAction
{
    public string Name = "";
    public float Cost = 1f;
    public string[] Preconditions = Array.Empty<string>();
    public string[] Effects = Array.Empty<string>();

    public bool CanRun(WorldState state)
    {
        foreach (var p in Preconditions)
        {
            if (!state.Has(p))
                return false;
        }
        return true;
    }

    public WorldState Apply(WorldState state)
    {
        var next = state.Clone();
        foreach (var effect in Effects)
            next.Facts.Add(effect);
        return next;
    }
}

public static class GoapPlanner
{
    // 按总代价最小搜索（Dijkstra + 优先队列）。
    // 小状态空间可以直接全量搜索；状态多时限制展开节点数或换启发式 A*
    public static (List<GoapAction> plan, float cost)? Plan(
        WorldState start,
        string[] goal,
        List<GoapAction> actions)
    {
        var open = new PriorityQueue<(WorldState state, List<GoapAction> path), float>();
        var bestCost = new Dictionary<string, float>
        {
            [Key(start)] = 0f
        };
        open.Enqueue((start, new List<GoapAction>()), 0f);

        while (open.Count > 0)
        {
            open.TryDequeue(out var node, out float cost);
            var (state, path) = node;
            string stateKey = Key(state);

            // 已有更便宜的路径到同一状态，跳过
            if (cost > bestCost[stateKey])
                continue;

            if (GoalMet(state, goal))
                return (path, cost);

            foreach (var action in actions)
            {
                if (!action.CanRun(state))
                    continue;

                var next = action.Apply(state);
                string nextKey = Key(next);
                float nextCost = cost + action.Cost;

                if (bestCost.TryGetValue(nextKey, out float old) && old <= nextCost)
                    continue;

                bestCost[nextKey] = nextCost;
                var nextPath = new List<GoapAction>(path) { action };
                open.Enqueue((next, nextPath), nextCost);
            }
        }

        return null; // 无解
    }

    private static bool GoalMet(WorldState state, string[] goal)
    {
        foreach (var g in goal)
        {
            if (!state.Has(g))
                return false;
        }
        return true;
    }

    // 把事实集合规范化成字符串键，用于去重
    private static string Key(WorldState state)
    {
        var list = new List<string>(state.Facts);
        list.Sort();
        return string.Join("|", list);
    }
}`

// GOAP 演示
const goapDemoCode = `using Godot;
using System.Collections.Generic;

namespace GameAi;

public partial class GoapDemo : Node
{
    public override void _Ready()
    {
        var actions = new List<GoapAction>
        {
            new()
            {
                Name = "采集矿石",
                Cost = 1f,
                Effects = new[] { "hasOre" }
            },
            new()
            {
                Name = "锻造武器",
                Cost = 2f,
                Preconditions = new[] { "hasOre" },
                Effects = new[] { "hasWeapon" }
            },
            new()
            {
                Name = "空手攻击",
                Cost = 5f,
                Effects = new[] { "enemyDead" }
            },
            new()
            {
                Name = "持剑攻击",
                Cost = 1f,
                Preconditions = new[] { "hasWeapon" },
                Effects = new[] { "enemyDead" }
            },
        };

        var start = new WorldState();           // 初始：什么事实都没有
        string[] goal = { "enemyDead" };        // 目标：敌人死亡

        var result = GoapPlanner.Plan(start, goal, actions);
        if (result == null)
        {
            GD.Print("找不到可行计划");
            return;
        }

        var (plan, cost) = result.Value;
        GD.Print($"总代价 {cost}，共 {plan.Count} 步：");
        foreach (var action in plan)
            GD.Print($"  -> {action.Name} (cost {action.Cost})");
    }
}`

const goapOutput = `总代价 4，共 3 步：
  -> 采集矿石 (cost 1)
  -> 锻造武器 (cost 2)
  -> 持剑攻击 (cost 1)`

// 调试视图
const enemyDebugCode = `using Godot;

namespace GameAi;

// 挂在 EnemyAi 下面的子 Node2D：负责画范围圈 + 当前动作文本
public partial class EnemyAiDebug : Node2D
{
    private EnemyAi _target = null!;

    public override void _Ready()
    {
        _target = GetParent<EnemyAi>();
    }

    public override void _Process(double delta)
    {
        if (_target == null)
            return;
        QueueRedraw();                     // 每帧重绘，保证文本/位置同步
    }

    public override void _Draw()
    {
        if (_target == null)
            return;

        // 攻击范围（红）与侦测范围（蓝）
        DrawArc(Vector2.Zero, _target.AttackRange, 0f, Mathf.Tau, 32,
            new Color(1f, 0.3f, 0.3f, 0.45f), 2f);
        DrawArc(Vector2.Zero, _target.DetectRange, 0f, Mathf.Tau, 64,
            new Color(0.3f, 0.6f, 1f, 0.3f), 1.5f);

        // 头顶显示当前动作
        DrawString(ThemeDB.FallbackFont, new Vector2(-40f, -12f),
            _target.DebugActionText, HorizontalAlignment.Left, -1, 14, Colors.White);
    }
}`

// 调试轨迹
const debugTrace = `[t=12.40] action=Patrol  status=Running  dist=310  hp=1.00
[t=12.95] action=Chase   status=Running  dist=238  hp=1.00  (Selector 切到 [3])
[t=13.60] action=Chase   status=Running  dist=160  hp=1.00
[t=14.20] action=Attack  status=Success  dist=44   hp=1.00  (Condition 通过 -> 出招)
[t=15.20] action=Chase   status=Running  dist=28   hp=1.00  (冷却结束前等待)
[t=16.10] action=Flee    status=Running  dist=52   hp=0.20  (ConditionGuard 抢占)
[t=19.80] action=Patrol  status=Running  dist=402  hp=0.20  (逃跑结束，玩家走远)
--- 若某动作一直 Running 且位置不变：核对黑板 dist/hp 是否每帧刷新 ---`

const debugChecklist = `排查顺序：
1. 树是否真的在 Tick？在 _PhysicsProcess 里打印 root tick 次数或看动作文本
2. 黑板字段是否每帧刷新？距离/血量/冷却是不是全是 0 或陈旧值
3. 条件叶子返回了什么？临时在条件 lambda 里打印 key 与比较结果
4. 动作是否返回 Running 但没移动？检查 Velocity + MoveAndSlide() 是否都被调用
5. 优先级是否被高分支挡住？在 ReactiveSelector 里打印命中的分支下标
6. 是否有分支状态没复位？检查 Sequence/动作的 Reset() 是否清理干净
7. 是否每帧 new 树/黑板导致 CurrentIndex 归零？搜索 _Process 里的 new`

const summaryChecklist = `□ 节点在 _Ready 构建一次，_PhysicsProcess 只 Tick，不在热路径 new
□ 所有节点返回三态：持续动作返回 Running，一次性动作才返回 Success
□ Sequence/Selector 维护 CurrentIndex；Reset() 清理进度
□ 条件叶子只读黑板、无副作用；动作只通过黑板与外部交互
□ 分支内需要自动中断的条件用 ConditionGuard / 观察者事件
□ 跨分支抢占用 ReactiveSelector，优先级从高到低排好
□ Utility 评分有门控、兜底行为和迟滞；GOAP 限制状态空间和规划频率
□ 开发构建开启命名、轨迹日志、范围绘制；发布构建关闭
□ 没有任何 static 共享的 AI 状态`
</script>

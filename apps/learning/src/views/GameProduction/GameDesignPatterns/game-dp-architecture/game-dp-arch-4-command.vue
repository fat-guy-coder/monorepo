<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">命令模式：输入缓冲、撤销与回放</h1>
          <p class="text-sm text-slate-500 mt-1">把一次操作封装成对象——按键不再直接改状态，而是变成可排队、可撤销、可录制、可重放的命令</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 架构与组织 · 4/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要命令模式 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要命令模式：把「操作」变成一等公民
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最直观的玩家输入写法长这样：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里判断
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.IsActionPressed("attack")</code>，然后直接调用
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player.Attack()</code>。
          小 demo 没问题，但一旦需求变成<strong>改键、连招输入缓冲、回放录像、撤销一步操作、联网同步</strong>，这种「按键直接改状态」的结构就会处处漏风：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>按键与行为写死</strong>：支持改键时，要把散落各处的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"attack"</code> 映射逻辑全部翻一遍。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>无法撤销</strong>：调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Attack()</code> 只留下「已经发生」的结果，没人记得改之前的血量、位置、法力值。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>输入稍纵即逝</strong>：玩家在攻击前摇里按了「冲刺」，这一帧没读到就永远丢了，连招手感必然发涩。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>录像 / 联机无从下手</strong>：你录下了 60 帧的按键和状态，却没法告诉另一台机器「玩家在第 137 帧做了什么」。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>命令模式（Command Pattern）</strong>的解法非常直接：<strong>把「一次操作请求」封装成一个对象</strong>。
          这个对象保存执行这次操作所需的全部信息，并提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute()</code>（执行）和
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Undo()</code>（撤销）两个方法。
          这样一来，游戏循环只和「命令对象」打交道，不关心它是哪个键、由谁触发、来自本地输入还是网络包。
        </p>

        <div class="mb-4">
          <Code language="text" :code="architectureDiagram" title="🧭 命令模式数据流" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            就像 Redux 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">dispatch({ type: 'ATTACK', payload: ... })</code>：组件不直接改 store，而是派发一个描述「发生了什么」的 action 对象，由 reducer 统一处理；
            又像浏览器的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.execCommand</code> 与富文本编辑器的 History 栈——每一步编辑都是一个可执行 / 可回滚的命令对象。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 Go 后端的 <strong>请求结构体 + 处理器</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">type MoveRequest struct { PlayerID int; DX, DY float64 }</code> 配一个
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Execute() error</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">Undo() error</code> 接口。
            放进 <code class="bg-teal-100 px-1 rounded text-xs font-mono">chan Command</code> 交给 worker 消费，就是游戏里的命令队列；<code class="bg-teal-100 px-1 rounded text-xs font-mono">Undo</code> 则类似分布式事务里的补偿操作（Saga）。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            命令对象像<strong>餐厅点单小票</strong>：服务员不会冲进厨房自己炒菜，而是把「桌号 3、宫保鸡丁、微辣」写在一张纸上递进传菜口。
            厨师按顺序处理小票；想取消（Undo）就看小票恢复原状；想复盘（Replay）就把一沓小票重新念一遍——小票本身就是完整、可传递的操作记录。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>命令模式不是「所有按钮都要包一层命令」。只有当你需要<strong>延迟执行、排队、撤销重做、录制回放、多人同步、改键重映射</strong>中的任意一项时，它带来的解耦才划算；
            只想把按键映射到函数，直接在 Input Map 里配动作再写回调就够了。</p>
        </aside>
      </section>

      <!-- 2. 命令接口 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          命令接口：Execute 与 Undo
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          命令模式的骨架只有两个角色：<strong>命令接口</strong>与<strong>具体命令类</strong>。接口通常只有一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute()</code>，
          需要撤销时再加一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Undo()</code>；需要序列化回放时再加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToRecord()</code> 之类的导出方法。
          下面是最小可用的 C# 版本：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="commandInterfaceCode" title="Commands/ICommand.cs 与具体命令" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          看代码里两个容易忽略的细节：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>命令里存的是「值」而不是「会变的东西」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveCommand</code> 只保存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector2 _delta</code>，不保存「玩家当前朝向」。即使玩家后来转了身、被击退，撤销时回退的仍是当初那一步的位移。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>撤销要回放「实际造成的变化」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AttackCommand</code> 里记录 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_appliedDamage</code>，而不是直接按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_damage</code> 回血——目标可能本来只剩 5 点血，扣了 12 点实际只掉 5 点，多退就出 bug 了。</span> </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口风格</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">签名</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Execute + Undo</td> <td class="px-4 py-2 border border-slate-200 font-mono text-xs">void Execute(); void Undo();</td> <td class="px-4 py-2 border border-slate-200">回合制、编辑器、解谜游戏：每一步都要能撤回</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Execute + 参数</td> <td class="px-4 py-2 border border-slate-200 font-mono text-xs">void Execute(GameWorld world);</td> <td class="px-4 py-2 border border-slate-200">只回放 / 联机同步：命令只携带意图与数据，执行时由 world 提供上下文</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Execute + CanExecute</td> <td class="px-4 py-2 border border-slate-200 font-mono text-xs">bool CanExecute();</td> <td class="px-4 py-2 border border-slate-200">UI 按钮启用态、回合制合法性检查（消耗法力够不够）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：命令对象保存可变引用是头号大坑</strong><br/>
            如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MoveCommand</code> 保存的是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Input.GetVector(...)</code> 返回的共享对象，或保存了一个随时会被其他系统修改的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List&lt;Vector2&gt;</code> 路径，
            等到真正执行或撤销时数据早变了。命令应当<strong>在创建那一刻把参数快照下来</strong>（值类型、copy 后的集合、不可变结构），之后不再修改。</p>
        </aside>
      </section>

      <!-- 3. 输入映射为命令 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          输入映射为命令：按键与行为解耦
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了命令接口，输入层就只做两件事：<strong>把物理按键翻译成 Input Map 的动作名</strong>，再<strong>把动作名翻译成命令对象</strong>。
          按键绑定留在 Godot 的 <strong>Project Settings → Input Map</strong> 里，代码里只出现动作名（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"dash"</code>）。
          玩家改键时改的是 Input Map，一行游戏逻辑都不用动——这就是解耦带来的改键红利。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="inputMappingCode" title="InputToCommand.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意这里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code> 而不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input</code>：
          前者在 Control 节点消费 UI 事件之后才收到，能避免「点菜单按钮时角色也跟着跳」。
          处理完调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetInputAsHandled()</code>，防止事件继续冒泡。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">在终端里可以用无头模式跑一遍场景，确认映射触发的动作和命令一致：</p>
        <div class="mb-4">
          <Code language="bash" :code="inputMapTerminal" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">层级</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">负责什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">改键时要不要改</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">物理按键 → 动作名</td> <td class="px-4 py-2 border border-slate-200">Input Map（<code class="bg-slate-100 px-1 rounded text-xs font-mono">move_left</code> ↔ A / 左方向键）</td> <td class="px-4 py-2 border border-slate-200">是，玩家自己改，可存进存档</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">动作名 → 命令对象</td> <td class="px-4 py-2 border border-slate-200">输入层（<code class="bg-slate-100 px-1 rounded text-xs font-mono">_bindings["dash"] = new DashCommand(...)</code>）</td> <td class="px-4 py-2 border border-slate-200">否</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">命令对象 → 状态变化</td> <td class="px-4 py-2 border border-slate-200">具体命令类的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Execute()</code></td> <td class="px-4 py-2 border border-slate-200">否</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>代码里永远只引用 Input Map 的<strong>动作名</strong>，不要出现 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Key.A</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Key.Space</code> 这类物理键判断。
            如果确实需要运行时改键，用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">InputMap.ActionEraseEvents()</code> + <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ActionAddEvent()</code> 修改，并把映射存进 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ConfigFile</code>。</p>
        </aside>
      </section>

      <!-- 4. 输入缓冲与命令队列 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          输入缓冲与命令队列：连招、延迟执行、逐帧消费
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          命令一旦变成对象，就可以谈「什么时候执行」了。游戏里最常见的两种容器：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>输入缓冲（Input Buffer）</strong>：记录「玩家在最近 N 帧按过什么动作」。当前动作正在前摇 / 冷却 / 不可打断时，把按键暂存下来；条件一满足就取出执行。它解决的是「按早了被吞」的手感问题，是连招与跳跃缓冲的核心。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>命令队列（Command Queue）</strong>：FIFO 队列，游戏循环每帧按预算消费若干条命令。它解决的是「同时到达、顺序执行、限制每帧工作量」的问题——联网收到一批包、回放要按帧执行、AI 一次规划多步动作时都靠它。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="bufferTimeline" title="🧭 输入缓冲时间线示意" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          一个足够好用的输入缓冲只需要：入队（带帧号）、清理过期项、按动作名消费一次。下面用帧号而不是毫秒计时，配合固定物理帧更稳定，也方便回放：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="inputBufferCode" title="Core/InputBuffer.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          消费端放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 中，每帧最多执行固定条数的命令，防止一次尖峰卡帧：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="queueConsumerCode" title="Core/CommandQueue.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>延迟执行</strong>也是同一套机制：命令记录目标帧号，队列在每帧只取出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ExecuteAtFrame &lt;= currentFrame</code> 的命令。
          <strong>回放录制</strong>更简单：不再由输入层生成命令，而是从录像文件按帧号逐条取出命令塞进同一个队列——游戏逻辑完全不知道命令来自玩家还是录像。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：队列无限增长是隐蔽的内存 / 延迟炸弹</strong><br/>
            如果每帧用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IsActionPressed</code>（而不是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">JustPressed</code>）往队列里塞命令，按住按键 5 秒就能塞进 300 条同样的移动命令，之后即使松手角色还在自己走；长时间不消费的延迟命令也会让响应越来越滞后。
            给队列设<strong>上限</strong>（满了丢弃最旧或合并同类），输入事件只记 <code class="bg-amber-100 px-1 rounded text-xs font-mono">JustPressed</code>。</p>
        </aside>
      </section>

      <!-- 5. 撤销与重做 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          撤销与重做：UndoStack 的两根栈
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          回合制战棋、卡牌、解谜、关卡编辑器都需要「悔棋 / 撤销」。实现只需<strong>两根栈</strong>：
          已经执行过的命令进 <strong>undo 栈</strong>；被撤销的命令挪到 <strong>redo 栈</strong>。执行新命令时必须清空 redo 栈——历史已经分叉，旧的「未来」作废。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="undoStackCode" title="Core/UndoStack.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在游戏里把它挂到回合管理器上：玩家每确认一步就 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute</code> 一条命令，点「悔棋」就 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Undo</code>。
          一次「移动 + 攻击」想当成一步撤掉，就再写一个 <strong>复合命令（MacroCommand）</strong>：内部存一个命令列表，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute</code> 正序执行，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Undo</code> <strong>倒序</strong>撤销。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="macroCommandCode" title="Commands/MacroCommand.cs（复合命令）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">一次回合操作的撤销 / 重做输出示意：</p>
        <div class="mb-4">
          <Code language="text" :code="undoOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：撤销顺序必须与执行顺序相反（LIFO）</strong><br/>
            复合命令里如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Undo</code> 也正序遍历，先撤「攻击」再撤「移动」可能出问题——比如攻击依赖移动后的位置 / 朝向、或攻击消耗了移动获得的资源。
            命令执行 A→B→C，撤销就必须 C→B→A，和栈的弹出顺序天然一致，不要为了省事用 foreach 正序。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">UndoStack</code> 就是编辑器 / 浏览器里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Ctrl+Z</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">Ctrl+Y</code> 背后的 history 栈；
            VS Code 的 undo 与 redo 同样遵循「新操作清空 redo 分支」的规则——你在撤销几步后输入了新内容，之前的「重做」就不可用了。</p>
        </aside>
      </section>

      <!-- 6. 联网与回放确定性 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          联网与回放确定性：命令流 + 帧号
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          命令模式的终极杀招是<strong>把「输入」而不是「结果」同步出去</strong>。一局游戏从同一个初始状态出发，只要每个客户端在<strong>相同的帧号</strong>喂入<strong>相同的命令流</strong>，
          并且游戏逻辑完全<strong>确定性（deterministic）</strong>，最终状态就一模一样——录像回放只需要存「初始种子 + 命令列表」，文件小到几百 KB。
        </p>

        <div class="mb-4">
          <Code language="text" :code="determinismDiagram" title="🧭 帧同步 / 回放确定性结构" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>固定时间步</strong>：逻辑只在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 中推进，每帧推进量固定；不要用渲染帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">delta</code> 累加游戏时间做判定。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>所有随机走同一个种子</strong>：暴击、掉落、AI 抖动用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 并设置固定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Seed</code>，调用顺序固定。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>命令带帧号</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(frame, action, payload)</code>。同一帧多条命令按录制 / 发送顺序排列，各端按相同顺序执行。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>命令执行只依赖自身数据 + 确定性世界</strong>：不要在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute()</code> 里读当前系统时间、物理引擎随机回调、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Randf()</code> 或未同步的 UI 状态。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个精简的录制 / 回放器：录下每帧命令与随机种子，回放时按帧号顺序重新应用。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="replayRecorderCode" title="Replay/ReplayRecorder.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">命令行里用 Godot 无头模式跑回放校验，把日志打到终端检查逐帧一致：</p>
        <div class="mb-4">
          <Code language="bash" :code="replayTerminal" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          联机帧同步（lockstep）也复用同一个结构：每个客户端发的是<strong>带帧号的输入命令</strong>，服务器 / 各端在「所有玩家该帧命令到齐」后一起推进。
          延迟高的玩家会让全场等一等，因此还需要输入延迟（input delay）与预测回滚，但<strong>基础单元始终是命令流</strong>。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：回放依赖非确定性随机 = 回放必然分叉</strong><br/>
            如果你在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Execute()</code> 里直接调用全局 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Randf()</code>、使用浮点 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Time.GetTicksMsec()</code>，或者依赖 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 的变长 delta，
            直播回放看起来「差不多」，实际暴击、走位、碰撞早就不同了。把随机数生成器<strong>收进游戏世界状态</strong>，录种子、固定调用顺序；命令只携带输入意图，别把随机结果提前写进命令。</p>
        </aside>
      </section>

      <!-- 7. Godot C# 完整实战 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Godot C# 实战：带输入缓冲连招的命令队列角色
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面所有零件拼起来：<strong>Input Map 动作 → 输入缓冲 → 按条件生成命令 → 命令队列在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 消费 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 通知表现层</strong>。
          规则：按下冲刺后 <strong>18 个物理帧内</strong>再按攻击，触发的不是普通轻击而是连招重击；攻击冷却期间的按键会被缓冲最多 8 帧，冷却结束立即补发。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="comboPlayerCode" title="Player/ComboPlayer.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          同文件（或独立文件）里的具体命令与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ICommand</code> 定义如下——它们只负责调用玩家暴露的受控方法，不直接改私有字段：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="comboCommandsCode" title="Commands/CombatCommands.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">HUD 订阅玩家信号刷新连招提示，播放一次「冲刺 → 等待 5 帧 → 攻击」的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="comboOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code></strong>：物理帧频率固定（默认 60Hz），缓冲窗口按帧号计数才稳定，回放也才能逐帧一致；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 帧率随设备波动，不适合做逻辑判定。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么命令里调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayAttack</code> 而不是直接写动画 / 扣血</strong>：表现（动画、粒子、音效）可能被替换或延迟，状态修改要走受控入口；将来做回放时只在「表现层」开关静音即可。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 的定位</strong>：命令队列是「输入 → 逻辑」的单向流，信号则是「逻辑 → 表现 / UI」的广播出口，两者方向相反、互不耦合（下一篇会深入观察者与事件总线）。</span> </li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这个角色类似 Go 里的<strong>事件循环 + 有序任务处理</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">select</code> 的 ticker 分支，
            输入缓冲像带 TTL 的 ring buffer，命令队列像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">chan ICommand</code>，每帧的消费预算像 worker 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">batch size</code>；
            最后的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">EmitSignal</code> 像发布领域事件，让 UI / 音效等消费者异步响应。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>游戏循环的「输入 → 缓冲 → 命令队列入队 → 每帧限量消费 → 执行」是一条单向流水线。
            命令对象创建时快照参数，执行时不读外部可变状态；表现层通过信号被动刷新。调试时给每条命令带上帧号和来源（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">local</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">replay</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">net:peerId</code>），排查回放分叉会轻松十倍。</p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与排查
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">命令保存 <code class="bg-slate-100 px-1 rounded text-xs font-mono">List</code> / 节点字段引用，执行时再读</td> <td class="px-4 py-2 border border-slate-200">撤销或重放时数据已被后续逻辑改掉，状态漂移</td> <td class="px-4 py-2 border border-slate-200">构造时快照为值类型 / 拷贝 / 只读结构</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Undo 按正序撤销复合命令</td> <td class="px-4 py-2 border border-slate-200">依赖前一步结果的命令撤销失败或出现负数 / 越界</td> <td class="px-4 py-2 border border-slate-200">倒序遍历（与执行顺序相反）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IsActionPressed</code> 每帧入队 / 队列不设上限</td> <td class="px-4 py-2 border border-slate-200">松手后角色继续走、内存与响应延迟持续增长</td> <td class="px-4 py-2 border border-slate-200">只记 <code class="bg-slate-100 px-1 rounded text-xs font-mono">JustPressed</code>；队列设容量与帧预算</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Execute 里调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.Randf()</code> / 系统时间</td> <td class="px-4 py-2 border border-slate-200">回放与联机两端结果分叉，录像对不上</td> <td class="px-4 py-2 border border-slate-200">固定种子 RNG 随世界状态推进；命令只存意图</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">直接在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Undo()</code> 里写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree()</code></td> <td class="px-4 py-2 border border-slate-200">无法重做（节点已销毁），撤销立即报空引用</td> <td class="px-4 py-2 border border-slate-200">用可见性 / 禁用态 / 数据层恢复代替销毁</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：新命令清空 redo 栈这一步不能漏</strong><br/>
            很多手写 UndoStack 只做了 undo / redo 两个操作，忘了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Execute</code> 时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_redo.Clear()</code>。
            结果「撤销两步 → 做新操作 → 点重做」，会把被撤销的旧分支又执行一遍，直接覆盖新状态。这和编辑器 / 浏览器的历史行为必须一致。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要让命令对象持有关键节点的强引用跨场景</strong><br/>
            命令里存了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Enemy</code> 节点引用，敌人被 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> 后，撤销队列里残留的命令再执行就会访问已释放对象。
            长生命周期的命令历史应存<strong>实体 ID</strong>，执行时通过实体表 / get_node 解析，并先检查 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IsInstanceValid()</code>。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试命令系统时，给每个命令类覆写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ToString()</code> 打印关键参数，再配合帧号输出，就能在 Output 面板还原出一条可读的操作时间线；
            回放出现不一致时，先对比同一帧号下两端的命令列表是否完全相同，再查随机数与浮点逻辑。</p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          本篇把「一次玩家操作」封装成对象，围绕它搭起四条能力：<strong>改键</strong>（Input Map → 动作名 → 命令）、<strong>手感</strong>（输入缓冲 + 命令队列）、<strong>容错</strong>（UndoStack 撤销重做）、<strong>确定性</strong>（帧号命令流 + 固定种子回放）。
          记住一句话：<strong>命令对象只描述「做什么」和「改动多少」，不依赖「此刻的世界长什么样」</strong>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>命令接口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Undo</code>，参数在构造时快照。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>输入解耦</strong>：物理键 → Input Map 动作 → 命令对象，改键只动 Input Map。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>缓冲与队列</strong>：按帧号记录输入、限时消费；队列设上限与每帧预算；在固定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 中消费。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>撤销与回放</strong>：双栈 UndoStack、复合命令倒序 Undo；回放只存「种子 + 带帧号的命令流」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>与信号分工</strong>：命令队列处理「输入 → 逻辑」，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 负责「逻辑 → 表现 / UI」的单向通知。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇进入「解耦与通信」，从<strong>观察者模式与事件总线</strong>开始，看看游戏对象之间如何在不互相持有引用的情况下传递消息。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            整套组合像前端的状态流：Input Map ≈ 键盘事件绑定表，输入缓冲 ≈ 防抖 / 短期 event queue，命令对象 ≈ Redux action，命令队列 ≈ middleware / scheduler，
            UndoStack ≈ 编辑器历史栈，回放日志 ≈ 事件溯源（Event Sourcing）里的操作日志。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            命令对象 ≈ 带 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Apply</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">Revert</code> 方法的请求 struct；UndoStack ≈ 内存中可回滚的事务栈；
            Undo 操作 ≈ Saga 补偿；命令流回放 ≈ 靠 WAL / 事件日志重放恢复状态（Event Sourcing + 固定随机种子）。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            命令系统像棋谱记录：每一步只写「红炮二平五」，而不是把整盘棋拍照存下来；想悔棋就擦掉最后一手，想复盘就从开局按棋谱重摆，想联机比赛就把棋谱发给对手各自摆一遍。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先只用命令模式解决<strong>一个</strong>真实痛点（比如连招输入缓冲或战棋悔棋），别一上来给所有输入都套命令体系；
            等你发现「同一条 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Execute()</code> 既能被按键调用、也能被回放调用」时，这套架构就已经在为你创造价值了。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-arch-3-state'" text="← 上一节：状态模式与状态机" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-decouple-1-observer'" text="下一节：观察者与事件总线 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要命令模式" },
  { id: "sec-2", name: "命令接口" },
  { id: "sec-3", name: "输入映射为命令" },
  { id: "sec-4", name: "输入缓冲与命令队列" },
  { id: "sec-5", name: "撤销与重做" },
  { id: "sec-6", name: "联网与回放确定性" },
  { id: "sec-7", name: "Godot C# 实战" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

// 命令模式数据流
const architectureDiagram = `玩家按键 / 网络包 / 录像文件 / AI 决策
              │
              ▼
        ┌───────────────┐
        │  输入层/映射器  │  Input Map 动作名 → new XxxCommand(...)
        └───────┬───────┘
                │ 命令对象（值快照）
        ┌───────▼───────┐        ┌──────────────┐
        │ 输入缓冲 / 队列 │ ─────▶ │  UndoStack    │
        │ (frame, cmd)  │        │ undo / redo   │
        └───────┬───────┘        └──────┬───────┘
                │ 每帧限量消费            │
        ┌───────▼────────────────────────▼───────┐
        │            游戏世界状态                  │
        │   Player.Position / Enemy.HP / ...     │
        └───────┬────────────────────────────────┘
                │ [Signal] 通知（逻辑 → 表现）
                ▼
        动画 / 音效 / HUD / 回放录制器`

// 输入缓冲时间线
const bufferTimeline = `帧:   100  101  102  103  104  105  106  107  108  109  110
按键:  冲刺 ─────────────────────────────────────────────
攻击:                    ┌─ 按下 attack（冷却中，不进队列）
缓冲:                    │  _buffer = [(attack, 104)]
冷却结束:                                       108 ★
消费:                                           └─▶ 生成 ComboAttackCommand
                                                      （104 距 108 仅 4 帧 ≤ 8 帧窗口）
                                                      下一帧 109 执行 → 连招收尾成立`

// 输入映射示例
const inputMappingCode = `using Godot;
using System.Collections.Generic;

// 挂在角色（或输入控制器）上：只把 Input Map 动作翻译成命令
public partial class InputToCommand : Node2D
{
    public string CustomAction = "play_emote"; // 预留：也可从设置读
    [Export] public int Step = 32;

    // 动作名 → 命令对象。改键不会影响这里
    private readonly Dictionary<StringName, ICommand> _bindings = new();

    public override void _Ready()
    {
        // 方向键 / WASD 的具体绑定都在 Project Settings → Input Map
        _bindings["move_left"]  = new MoveCommand(this, new Vector2(-Step, 0));
        _bindings["move_right"] = new MoveCommand(this, new Vector2( Step, 0));
        _bindings["move_up"]    = new MoveCommand(this, new Vector2(0, -Step));
        _bindings["move_down"]  = new MoveCommand(this, new Vector2(0,  Step));
        // 攻击目标通常由瞄准系统决定，这里示例用自身作为执行者
        _bindings["attack"]     = new LogCommand("attack");
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        foreach (var (action, command) in _bindings)
        {
            if (@event.IsActionPressed(action))
            {
                // 命令对象此刻生成并立即执行；若要缓冲则先入队
                command.Execute();
                GetViewport().SetInputAsHandled();
                return;
            }
        }
    }
}

// 演示用简单命令：真实项目替换为 MoveCommand / AttackCommand
public sealed class LogCommand : ICommand
{
    private readonly string _name;
    public LogCommand(string name) => _name = name;
    public void Execute() => GD.Print($"[Input] 执行命令 {_name}");
    public void Undo() => GD.Print($"[Input] 撤销命令 {_name}");
}`

// 输入映射终端输出
const inputMapTerminal = `$ godot --headless --path . --quit-after 30
[Input] 执行命令 attack
[Input] 执行命令 attack
[Input] 执行命令 attack
# 说明：终端每行对应一次 InputEvent.IsActionPressed("attack")，
# 无论攻击键绑在鼠标左键还是 J 键，输出都一样——改键零代码改动。`

// 输入缓冲实现
const inputBufferCode = `using Godot;
using System.Collections.Generic;

// 按「物理帧号」记录最近 N 帧内按下的动作
public sealed class InputBuffer
{
    private readonly int _windowFrames;
    private readonly List<(StringName Action, int Frame)> _entries = new();

    public InputBuffer(int windowFrames)
    {
        _windowFrames = windowFrames;
    }

    public int Count => _entries.Count;

    public void Push(StringName action, int frame)
    {
        _entries.Add((action, frame));
    }

    // 丢弃超过时间窗口的过期输入
    public void Prune(int currentFrame)
    {
        _entries.RemoveAll(e => currentFrame - e.Frame > _windowFrames);
    }

    // 尝试消费某个动作；命中返回 true 并带出当初按下的帧号
    public bool TryConsume(StringName action, int currentFrame, out int pressedFrame)
    {
        Prune(currentFrame);
        int index = _entries.FindIndex(e => e.Action == action);
        if (index < 0)
        {
            pressedFrame = -1;
            return false;
        }
        pressedFrame = _entries[index].Frame;
        _entries.RemoveAt(index);
        return true;
    }

    public void Clear() => _entries.Clear();
}`

// 命令队列消费端
const queueConsumerCode = `using Godot;
using System.Collections.Generic;

public partial class CommandQueue : Node
{
    [Export] public int MaxPerFrame = 4;      // 每帧执行预算，避免卡帧
    [Export] public int MaxPending = 64;      // 队列上限，防止无限增长

    private readonly Queue<ICommand> _queue = new();
    private int _frame;

    public int Pending => _queue.Count;

    public void Enqueue(ICommand command)
    {
        if (_queue.Count >= MaxPending)
        {
            // 满了：丢弃最旧的一条，或按业务合并同类命令
            _queue.Dequeue();
            GD.PushWarning($"[CommandQueue] 队列已满 {MaxPending}，丢弃最旧命令");
        }
        _queue.Enqueue(command);
    }

    public override void _PhysicsProcess(double delta)
    {
        _frame++;
        int budget = MaxPerFrame;
        while (_queue.Count > 0 && budget-- > 0)
        {
            ICommand cmd = _queue.Dequeue();
            cmd.Execute();
        }
    }

    public void Clear() => _queue.Clear();
}`

// UndoStack
const undoStackCode = `using System.Collections.Generic;

public sealed class UndoStack
{
    private readonly Stack<ICommand> _undo = new();
    private readonly Stack<ICommand> _redo = new();

    public int UndoCount => _undo.Count;
    public int RedoCount => _redo.Count;

    public void Execute(ICommand command)
    {
        command.Execute();
        _undo.Push(command);
        _redo.Clear(); // 产生新分支，旧的重做历史作废
    }

    public bool Undo()
    {
        if (_undo.Count == 0)
        {
            return false;
        }
        ICommand command = _undo.Pop();
        command.Undo();
        _redo.Push(command);
        return true;
    }

    public bool Redo()
    {
        if (_redo.Count == 0)
        {
            return false;
        }
        ICommand command = _redo.Pop();
        command.Execute();
        _undo.Push(command);
        return true;
    }

    public void Clear()
    {
        _undo.Clear();
        _redo.Clear();
    }
}`

// 复合命令
const macroCommandCode = `using System.Collections.Generic;

// 把多个命令打包成一步：执行正序，撤销倒序
public sealed class MacroCommand : ICommand
{
    private readonly List<ICommand> _children = new();

    public MacroCommand(params ICommand[] commands)
    {
        _children.AddRange(commands);
    }

    public void Add(ICommand command) => _children.Add(command);

    public void Execute()
    {
        foreach (ICommand command in _children)
        {
            command.Execute();
        }
    }

    public void Undo()
    {
        // 必须倒序：后执行的先撤销
        for (int i = _children.Count - 1; i >= 0; i--)
        {
            _children[i].Undo();
        }
    }
}`

// 撤销输出
const undoOutput = `[Turn] 执行 MacroCommand: MoveCommand → AttackCommand
[Turn] 玩家移动到 (2, 0)
[State] 敌人 HP 30 → 18
[Turn] Undo()
[Undo] AttackCommand 回滚：敌人 HP 18 → 30
[Undo] MoveCommand 回滚：玩家位置 (2, 0) → (1, 0)
[Turn] Redo()
[Turn] 玩家移动到 (2, 0)
[State] 敌人 HP 30 → 18`

// 确定性示意
const determinismDiagram = `初始状态（同一份存档 / 同一 seed）
   │
   ├── 帧 100: cmd(dash, dir=(1,0))        ┐
   ├── 帧 105: cmd(attack, dir=(1,0))      │ 命令流（带帧号）
   ├── 帧 140: cmd(move, dir=(0,-1))       │ 存进录像文件 / 发给各客户端
   └── 帧 200: cmd(attack, dir=(0,-1))     ┘
   │
   ▼ 每个客户端 / 每次回放：固定物理帧 + 同种子 RNG + 相同执行顺序
最终状态（两端 / 录像完全一致）

录像文件 = Header(seed, 初始快照) + [frame, action, payload]...`

// 回放录制器
const replayRecorderCode = `using Godot;
using System.Collections.Generic;

public readonly struct CommandRecord
{
    public readonly int Frame;
    public readonly string Action;
    public readonly Vector2 Vector;

    public CommandRecord(int frame, string action, Vector2 vector)
    {
        Frame = frame;
        Action = action;
        Vector = vector;
    }
}

public partial class ReplayRecorder : Node
{
    private readonly List<CommandRecord> _records = new();
    private int _frame;
    private ulong _seed;

    // 开始录制：把世界随机种子一起记下来
    public void StartRecording(ulong seed)
    {
        _records.Clear();
        _frame = 0;
        _seed = seed;
        GD.Print($"[Replay] start seed={seed}");
    }

    public void Tick() => _frame++;

    public void Record(string action, Vector2 vector)
    {
        // 命令只记录输入意图，不记录随机结果、不记录节点引用
        _records.Add(new CommandRecord(_frame, action, vector));
        GD.Print($"[Replay] record frame={_frame} action={action}");
    }

    public void Rewind()
    {
        _frame = 0;
        GD.Print("[Replay] rewind to frame 0");
    }

    // 逐帧重放：同一帧可能有多条命令，按录制顺序应用
    public void Playback(System.Action<CommandRecord> apply, int totalFrames)
    {
        Rewind();
        int cursor = 0;
        for (int f = 0; f < totalFrames; f++)
        {
            _frame = f;
            while (cursor < _records.Count && _records[cursor].Frame == f)
            {
                apply(_records[cursor]);
                cursor++;
            }
        }
        GD.Print($"[Replay] playback done, {cursor} commands applied");
    }

    public string Serialize()
    {
        var lines = new List<string>();
        foreach (CommandRecord r in _records)
        {
            lines.Add($"seed={_seed} frame={r.Frame} action={r.Action} vec={r.Vector.X},{r.Vector.Y}");
        }
        return string.Join("\\n", lines);
    }
}`

// 回放终端
const replayTerminal = `$ godot --headless --path . -- --replay=res://replays/run42.log
[Replay] start seed=1337
[Replay] record frame=12 action=dash
[Replay] record frame=17 action=attack
[Replay] rewind to frame 0
[Replay] playback done, 2 commands applied
$ diff expected_hash.txt runtime_hash.txt && echo "回放一致"`

// 完整实战：连招角色
const comboPlayerCode = `using Godot;
using System.Collections.Generic;

public partial class ComboPlayer : CharacterBody2D
{
    // 逻辑 → 表现：命令执行后发信号，HUD / 动画监听
    [Signal]
    public delegate void CommandExecutedEventHandler(string commandName, int frame);

    [Export] public float MoveSpeed = 180f;
    [Export] public int BufferFrames = 8;       // 输入缓冲窗口（物理帧）
    [Export] public int ComboFrames = 18;       // 冲刺后多久内攻击可接连招
    [Export] public int AttackCooldownFrames = 20;

    private readonly Queue<ICommand> _queue = new();
    private readonly List<(StringName Action, int Frame)> _buffer = new();
    private int _frame;
    private int _lastDashFrame = -999;
    private int _attackCooldownUntil;

    public override void _PhysicsProcess(double delta)
    {
        _frame++;

        // 1. 采样：只记录 JustPressed，附带当前帧号
        foreach (StringName action in new StringName[] { "move_left", "move_right", "attack", "dash" })
        {
            if (Input.IsActionJustPressed(action))
            {
                _buffer.Add((action, _frame));
            }
        }

        // 2. 清理超过缓冲窗口的输入
        _buffer.RemoveAll(e => _frame - e.Frame > BufferFrames);

        // 3. 根据缓冲生成命令（冷却中先保留，下帧再看）
        BuildCommandsFromBuffer();

        // 4. 每帧消费队列（预算 1 条），并广播信号
        ConsumeQueue();
    }

    private void BuildCommandsFromBuffer()
    {
        for (int i = 0; i < _buffer.Count; i++)
        {
            var (action, pressedFrame) = _buffer[i];
            ICommand? cmd = null;
            int age = _frame - pressedFrame;

            if (action == "dash")
            {
                // 走位方向：默认朝右；真正的延迟/方向判定留给命令快照
                Vector2 dir = Vector2.Right;
                cmd = new DashCommand(this, dir);
            }
            else if (action == "attack")
            {
                if (_frame < _attackCooldownUntil)
                {
                    continue; // 冷却中：留在缓冲里等
                }
                bool canCombo = _frame - _lastDashFrame <= ComboFrames;
                cmd = canCombo
                    ? new ComboAttackCommand(this)
                    : new LightAttackCommand(this);
                _attackCooldownUntil = _frame + AttackCooldownFrames;
                GD.Print($"[Buffer] 消费 attack（按下于 {pressedFrame}，延迟 {age} 帧）");
            }

            if (cmd != null)
            {
                _queue.Enqueue(cmd);
                _buffer.RemoveAt(i);
                i--;
            }
        }
    }

    private void ConsumeQueue()
    {
        if (_queue.Count == 0)
        {
            return;
        }
        ICommand cmd = _queue.Dequeue();
        cmd.Execute();
        // 通知表现层：命令名 + 当前帧号
        EmitSignal(SignalName.CommandExecuted, cmd.GetType().Name, _frame);
    }

    // ---- 供命令调用的受控入口 ----
    public void PerformAttack(bool heavy)
    {
        GD.Print(heavy ? "[ComboPlayer] 重击！连招收尾" : "[ComboPlayer] 轻击");
    }

    public void StartDash(Vector2 dir)
    {
        Velocity = dir * 600f;
        _lastDashFrame = _frame;
        GD.Print($"[ComboPlayer] 冲刺 dir={dir} frame={_frame}");
    }
}`

// 连招命令定义
const comboCommandsCode = `using Godot;

// 轻击：执行 / 撤销都走玩家的受控入口
public sealed class LightAttackCommand : ICommand
{
    private readonly ComboPlayer _player;
    public LightAttackCommand(ComboPlayer player) => _player = player;
    public void Execute() => _player.PerformAttack(false);
    public void Undo() => GD.Print("[Undo] 取消轻击（示意：回滚动画状态）");
}

// 连招重击
public sealed class ComboAttackCommand : ICommand
{
    private readonly ComboPlayer _player;
    public ComboAttackCommand(ComboPlayer player) => _player = player;
    public void Execute() => _player.PerformAttack(true);
    public void Undo() => GD.Print("[Undo] 取消连招（示意：回滚动画状态）");
}

// 冲刺：位移快照保存在命令里
public sealed class DashCommand : ICommand
{
    private readonly ComboPlayer _player;
    private readonly Vector2 _dir;

    public DashCommand(ComboPlayer player, Vector2 dir)
    {
        _player = player;
        _dir = dir; // 值类型快照
    }

    public void Execute() => _player.StartDash(_dir);
    public void Undo() => _player.Velocity = Vector2.Zero;
}`

// 连招输出
const comboOutput = `$ godot --headless --path . --quit-after 40
[ComboPlayer] 冲刺 dir=(1, 0) frame=101
[Buffer] 消费 attack（按下于 106，延迟 0 帧）
[ComboPlayer] 重击！连招收尾
# 若玩家在 106 帧按下攻击时角色仍在冷却（如 105 帧刚攻击过），
# 该输入会在缓冲里最多等 8 帧，冷却一结束即补发，不会被吞掉。`

// 命令接口与具体命令
const commandInterfaceCode = `using Godot;

// 命令接口：一次操作的统一契约
public interface ICommand
{
    void Execute();
    void Undo();
}

// 移动命令：值快照（位移量），不依赖执行时的玩家朝向
public sealed class MoveCommand : ICommand
{
    private readonly Node2D _target;
    private readonly Vector2 _delta;

    public MoveCommand(Node2D target, Vector2 delta)
    {
        _target = target;
        _delta = delta;
    }

    public void Execute() => _target.Position += _delta;

    public void Undo() => _target.Position -= _delta;
}

// 攻击命令：记录“实际造成的伤害”，撤销时只回滚真实生效的部分
public sealed class AttackCommand : ICommand
{
    private readonly Player _attacker;
    private readonly Enemy _target;
    private readonly int _damage;
    private int _appliedDamage;   // 执行后才有值，用于 Undo

    public AttackCommand(Player attacker, Enemy target, int damage)
    {
        _attacker = attacker;
        _target = target;
        _damage = damage;
    }

    public void Execute()
    {
        _appliedDamage = _target.ApplyDamage(_damage);
        _attacker.SpendMana(10);
    }

    public void Undo()
    {
        _target.Heal(_appliedDamage);
        _attacker.RestoreMana(10);
    }
}`
</script>

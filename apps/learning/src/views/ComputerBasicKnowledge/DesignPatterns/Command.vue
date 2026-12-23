<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">命令模式 Command</h1>
          <p class="text-sm text-slate-500 mt-1">把一次请求封装成对象：调用者不认识接收者，却能撤销、排队、组合与回放</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">行为型模式</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span> 概念与解决的问题：请求为什么需要变成对象？</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          最常见的写法是：界面上有「开灯」「开风扇」「回家模式」三个按钮，每个按钮的回调里直接调用设备方法。功能很快做完了，但产品接着说：<strong>要支持撤销、快捷键重绑定、操作历史、宏命令、排队异步执行</strong>。这时你会发现，请求只是「散落的一次函数调用」，一旦调用发生，参数、接收者、历史全都拿不回来。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>命令模式（Command Pattern）</strong>把「接收者 + 动作 + 参数」封装成一个独立对象，对象提供统一的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">execute()</code>（通常还有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">undo()</code>）。调用者只持有命令对象并调用接口，<strong>不需要知道请求最终由谁、以什么方式完成</strong>。请求从「即时的调用语句」变成「可保存、可传递、可排队、可撤销的一等公民」。
        </p>
        <div class="mb-4"><Code language="text" :code="conceptDiagram" title="🧭 命令模式一句话结构" :hiddenToolbar="true" /></div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">📦 请求对象化</p>
            <p class="text-xs text-cyan-700 leading-relaxed">把「谁做什么、带什么参数」封装进对象；请求成为可传递、可存储的数据。</p>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">🔌 双方解耦</p>
            <p class="text-xs text-violet-700 leading-relaxed">Invoker（按钮）只认识 Command 接口，不认识 Receiver（灯/风扇/服务）。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🧰 高级能力</p>
            <p class="text-xs text-emerald-700 leading-relaxed">撤销/重做、队列、宏命令、操作日志、回放、按键重绑定都建立在「请求是对象」之上。</p>
          </div>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">一次命令调用的执行流程</h3>
        <ol class="space-y-2 mb-4 text-slate-600">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span><strong>Client 组装</strong>：创建 Receiver（灯）和 ConcreteCommand（开灯命令），把 Receiver 注入命令对象。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span><strong>绑定 Invoker</strong>：把命令对象交给按钮/遥控器，Invoker 只保存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Command</code> 类型引用。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span><strong>触发</strong>：用户点击，Invoker 调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">command.execute()</code>，并把命令放进历史/队列。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span><strong>执行/撤销</strong>：ConcreteCommand 转调 Receiver 的真正方法；需要撤销时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">command.undo()</code> 逆向恢复。</span></li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>Redux 的 action + reducer、Vue 里把一次操作封成对象再 dispatch，都是命令思想；编辑器的 UndoManager 保存的是一排 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EditCommand</code> 对象。而 <code class="bg-purple-100 px-1 rounded text-xs font-mono">button.onclick = () =&gt; light.turnOn()</code> 是反面：按钮与灯写死，既不能撤销也不能换绑。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>Go 后端的命令常是带 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Execute(ctx) error</code> 的 struct，配 <code class="bg-teal-100 px-1 rounded text-xs font-mono">chan Command</code> 做任务队列、worker pool 异步消费。它比 <code class="bg-teal-100 px-1 rounded text-xs font-mono">chan func()</code> 强在：命令能携带类型名、业务参数、幂等键与重试策略，因此可写入日志、落库、跨进程投递与回放。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>餐厅点餐——顾客（Client）写下<strong>订单（Command）</strong>，服务员（Invoker）只负责把订单递进厨房，厨师（Receiver）按单做菜。订单这张纸让「点菜」和「做菜」分开：可以排队、加菜（宏命令）、退单（undo）、留底复查（日志）。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断是否需要命令模式只问一句：<strong>「这个请求以后需不需要被保存、排队、重放、组合或撤回？」</strong>若全是「不需要」，一次普通函数调用就够了。</p></aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span> 结构与角色：五类参与者各管什么</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          命令模式由五个角色组成，主线是：<strong>Client 组装，Invoker 触发，Command 封装，Receiver 干活</strong>。箭头始终是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Invoker → Command → Receiver</code>，Invoker 与 Receiver 之间<strong>不允许直接引用</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">角色</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">职责</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">遥控器例子</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">前端/后端例子</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">Command 接口</td><td class="px-3 py-2 border border-slate-200">统一请求入口：execute()，可选 undo()</td><td class="px-3 py-2 border border-slate-200">按钮槽位只存 Command</td><td class="px-3 py-2 border border-slate-200">EditCommand / TaskCommand</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">ConcreteCommand</td><td class="px-3 py-2 border border-slate-200">持 Receiver 与参数；execute 转调，undo 逆向</td><td class="px-3 py-2 border border-slate-200">LightOnCommand、FanStartCommand</td><td class="px-3 py-2 border border-slate-200">InsertTextCommand、ChargeCardCommand</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">Invoker</td><td class="px-3 py-2 border border-slate-200">触发命令；可维护历史/重做栈、队列、宏列表</td><td class="px-3 py-2 border border-slate-200">遥控器、按钮、快捷键处理器</td><td class="px-3 py-2 border border-slate-200">工具栏、UndoManager、Worker Pool</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">Receiver</td><td class="px-3 py-2 border border-slate-200">真正实现业务动作，不含命令模式逻辑</td><td class="px-3 py-2 border border-slate-200">Light、Fan、Thermostat</td><td class="px-3 py-2 border border-slate-200">Document、Player、邮件服务</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">Client</td><td class="px-3 py-2 border border-slate-200">创建 Receiver + ConcreteCommand，注入 Invoker</td><td class="px-3 py-2 border border-slate-200">遥控器初始化代码</td><td class="px-3 py-2 border border-slate-200">Vue setup、后端装配层</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4"><Code language="text" :code="umlDiagram" title="🏗️ 命令模式类图（文本版）" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          最小骨架如下。注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Invoker</code> 的字段类型只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Command</code>，它完全不知道 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Light</code> 的存在；只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LightOnCommand</code> 同时认识两者并在内部转调。
        </p>
        <div class="mb-4"><Code language="ts" :code="skeletonCode" title="✅ 最小骨架（TypeScript）" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">设计时的四条约束</h3>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命令自带全部参数</strong>：不要在 execute() 里读全局/可变界面状态，否则排队延迟执行或回放时行为漂移。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>undo 与 execute 成对</strong>：execute 前记录旧值（旧灯状态、旧档位），undo 精确恢复，而不是「反着再调一次」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Invoker 不越权</strong>：不能让 Invoker 既持有命令又持有 Receiver 去做「要不要执行」的业务判断。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>有状态命令注意复用</strong>：若同一命令实例反复执行，撤销快照必须在 execute() 时更新；推荐每次触发新建命令对象。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 不要在命令的构造函数里执行副作用：</strong><code class="bg-amber-100 px-1 rounded text-xs font-mono">new SendEmailCommand(mailer, msg)</code> 只是<strong>描述</strong>要发一封邮件，真正发送必须在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">execute()</code>。构造时就发邮件/改状态，命令就无法安全排队、撤销或丢弃，「对象化」的意义立即被破坏。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>命令接口可按需扩展：队列加 <code class="bg-blue-100 px-1 rounded text-xs font-mono">serialize()</code> 用于落盘，重试加 <code class="bg-blue-100 px-1 rounded text-xs font-mono">idempotencyKey</code>，撤销栈加 <code class="bg-blue-100 px-1 rounded text-xs font-mono">canUndo()</code>。接口越贴合业务，模式越有用。</p></aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span> 详细适用场景（一）：前端工程</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">前端是命令模式最自然的土壤：界面本身就是一堆「按钮 → 行为」的映射，用户还默认期待撤销、重做、批量操作和快捷键。典型落点有四类：</p>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>编辑器 Undo / Redo</strong>：输入、删除、加粗、拖拽节点各封一个带 undo() 的命令，维护撤销/重做两个栈，Ctrl+Z / Ctrl+Y 直接操作栈顶。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多按钮工具栏 / 菜单</strong>：按钮绑定命令对象而不是直接写业务调用，可统一禁用（canExecute）、打点与快捷键映射。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>操作历史与宏录制</strong>：按顺序记录用户命令，做审计、演示录制或批处理脚本生成。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>异步任务队列</strong>：上传、保存、导出先入队按序执行，失败可重试、取消可 abort；命令携带参数与状态，比匿名回调可观测。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">需要撤销/重做、操作日志、快捷键与按钮共享行为、批量或延迟执行、宏录制。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">一次性表单提交、无需撤销的简单按钮、纯展示组件——直接调 API 或 emit 事件更清晰。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">命令里保存整棵 DOM/组件实例导致无法序列化；用「反向调用接口」冒充 undo（删除用新增抵消，导致 ID 全变）；命令持有可变响应式对象，延迟执行时读到新值。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>Vue 里可以写成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">const actions = { bold: new ToggleBoldCommand(editor), undo: new UndoCommand(history) }</code>，按钮用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">@click="actions.bold.execute()"</code>。按钮不再知道编辑器内部结构，换主题、加埋点、加撤销只改命令层。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 命令对象不是「组件引用垃圾桶」：</strong>把 Vue 实例、ref 或闭包塞进命令，单机也许能跑，但需要日志、序列化、Worker 执行或服务端回放时立刻不可用。命令应只依赖最小 Receiver 接口，参数保持纯数据。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>撤销栈与重做栈成对维护：执行新命令时清空重做栈；撤销时弹出并压入重做栈；重做时反向移动。给历史栈设上限（如 100 步），避免长时间编辑内存持续增长。</p></aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span> 详细适用场景（二）：后端 · Go</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          后端里的命令模式通常不叫 Command，而叫 <strong>Task / Job / Command Bus / Handler</strong>。目的从「撤销」转向「<strong>解耦触发与执行、削峰填谷、可重试、可审计、可回放</strong>」。在 Go 中，命令就是实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Execute(ctx context.Context) error</code> 的 struct，Invoker 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chan Command</code> 加 worker goroutine。
        </p>
        <div class="mb-4"><Code language="go" :code="goCode" title="main.go（Command 接口 + 宏命令 + worker 队列）" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">示例中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MacroCommand</code> 顺序执行子命令、失败即停；worker 从 channel 取命令执行，main 只负责「构造命令 → 投递」。输出：</p>
        <div class="mb-4"><Code language="bash" :code="goOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命令 vs 函数闭包</strong>：闭包无法序列化、难以记录类型、不能跨进程投递；命令 struct 可存类型名、参数 JSON、幂等键、重试次数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志与回放</strong>：把「类型 + 参数 + 结果」写进 journal / outbox 表，故障恢复按序重放；关键操作要求幂等（相同 idempotencyKey 结果一致）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>补偿而非 undo</strong>：分布式系统几乎无法真正撤销，用 Saga 补偿命令（退款、释放库存、发撤销通知）代替；补偿命令本身也是命令对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>上下文传递</strong>：Execute 接收 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">context.Context</code>，支持超时、取消与链路追踪。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">异步任务（发邮件、生成报表、扣款）、审计/重放、把触发行与执行逻辑拆开、批处理与定时宏任务。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">同步且无副作用的小请求、只有一条执行路径的 CRUD——直接调 service 方法，别把每个 handler 都包成命令类。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">命令不幂等导致重试重复扣款；goroutine 内不处理 error/panic 使任务静默丢失；把数据库事务对象/连接塞进命令跨 goroutine 使用；队列无界导致内存爆炸。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 本身就是一个命令对象：<code class="bg-teal-100 px-1 rounded text-xs font-mono">ServeHTTP(w, r)</code>；中间件链是装饰器，路由表是 Invoker 的绑定表。业务命令则能进一步把多个操作组合成宏命令并统一排队。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 重试的前提是幂等：</strong>队列一定会重试（超时、重启、抖动）。没有幂等键的扣款命令会被重复执行。常见做法是命令携带 <code class="bg-amber-100 px-1 rounded text-xs font-mono">idempotencyKey</code>，下游用唯一索引/去重表保证同一命令最多生效一次，或在 Execute 里先检查「已支付则直接成功」。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>队列建议有界（带缓冲 channel）并设计背压：满了返回 503 或延迟落库。每个任务用 recover() 兜底记日志，避免一个坏任务拖垮整个 worker。</p></aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span> 详细适用场景（三）：游戏开发 Godot + C#</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          游戏里命令模式几乎是标配：玩家输入、回放、撤销、联网同步有一个共同需求——<strong>把「做了什么」从「什么时候做、按了什么键」里抽离出来</strong>。常见落点：
        </p>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>输入重绑定</strong>：动作绑定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ICommand</code>（跳跃、冲刺、交互），按键只是入口；换键位只改 InputMap，玩法逻辑不动，且一个命令可绑多个键。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>回放 / 录制 / 幽灵车</strong>：按 tick 记录「执行了哪些命令 + 参数」，回放时按顺序喂给执行器。比记录原始按键更省空间，也不受改键影响。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>撤销 / 战术回退</strong>：回合制、解谜、建造类游戏撤销一步操作，命令天然携带 undo 信息。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>技能宏 / 连招</strong>：MacroCommand 按顺序检查冷却并执行；断招时逆序撤销已生效的增益。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>网络同步</strong>：客户端发送「意图命令」而不是直接改状态，服务器校验合法性后广播，便于防作弊与序列化。</span></li>
        </ul>
        <div class="mb-4"><Code language="csharp" :code="csharpCode" title="InputCommands.cs（Godot 4 .NET：绑定 + 录制 + 回放）" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命令里放实体 ID 而非节点引用</strong>：回放/存档需要序列化，节点引用存不下来；回放时按 ID 或路径重新解析。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>录制对齐固定 tick</strong>：命令连同 tick 序号记录，回放逐 tick 对齐，才能复现物理与 AI 时序；涉及随机时一并记录随机种子。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>逻辑与动画解耦</strong>：命令只改逻辑状态，播放什么动画交给状态机/表现层；回放可用不同倍速而不影响结果。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">按键重绑定、录制回放、撤销、连招宏、联网发送操作意图、AI 行为队列。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">实时性极高的每帧移动/射击（直接读 Input 更简单）、无回放需求的单机小玩法；热路径上每帧 new 命令会增加 GC 压力。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">命令里存 Node 引用导致无法序列化/回放崩溃；录制原始 InputEvent 导致换键后回放错乱；在 _UnhandledInput 里直接改场景状态；回放不对齐物理 tick，每次结果都不同。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>很像键盘快捷键系统 <code class="bg-purple-100 px-1 rounded text-xs font-mono">keymap['Ctrl+B'] = toggleBoldCommand</code>。改快捷键只改「按键 → 命令」这张映射表，命令本身不需要知道自己是哪个键触发的；游戏改键位同理。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4 mb-3"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>回放四件套：<strong>初始快照 + 命令日志 + 随机种子 + 逻辑 tick</strong>。命令模式负责命令日志这一环；逻辑里任何依赖真实时间、全局随机、遍历顺序的代码都会破坏回放。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"><p class="text-sm text-amber-800"><strong>⚠️ 不要在 _UnhandledInput 里直接改状态：</strong>输入处理只做「按键翻译成命令并交给执行器」。否则回放时没有对应输入事件，状态追不回来；输入回调期间修改场景树也可能引入时序问题。</p></aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span> 详细适用场景（四）：日常工程与模式关系</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          离开框架，日常工程里也到处是命令：Git 的每次提交是不可变命令记录；Kubernetes 的声明式对象 + Operator reconcile 循环是「期望命令 → 执行 → 记录」；CI/CD 流水线每一步是一个命令，可重试、可回滚；数据库迁移脚本按序执行并用版本表记录进度。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">脚本工具需要 dry-run / 撤销 / 批处理；运维操作需要审计与回放；智能家居或 CLI 需要宏命令与参数化。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">只有一步、不会重放也不会撤销的脚本；命令对象只会凭空增加理解成本。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">执行结果写进命令状态却不更新，导致重复执行/重放出错；日志只记命令名不记参数与版本；所有操作都套命令，最后得到没人看得懂的 DSL。</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">与策略模式、备忘录模式的关系</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">命令 Command</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">策略 Strategy</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">备忘录 Memento</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">封装物</td><td class="px-3 py-2 border border-slate-200">一个请求/动作（Receiver + 参数 + 生命周期）</td><td class="px-3 py-2 border border-slate-200">一种可互换的算法/做法</td><td class="px-3 py-2 border border-slate-200">对象某一时刻的内部状态快照</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">核心目的</td><td class="px-3 py-2 border border-slate-200">解耦调用者与接收者，支持撤销/队列/宏</td><td class="px-3 py-2 border border-slate-200">让算法可替换，消除大量条件分支</td><td class="px-3 py-2 border border-slate-200">不破坏封装地保存与恢复状态（撤销/存档）</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">触发/切换者</td><td class="px-3 py-2 border border-slate-200">Invoker 触发；命令自己决定怎么转调</td><td class="px-3 py-2 border border-slate-200">客户端/上下文选择策略</td><td class="px-3 py-2 border border-slate-200">外部（历史管理器）存取快照</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">是否保存状态</td><td class="px-3 py-2 border border-slate-200">可能保存执行前状态用于 undo</td><td class="px-3 py-2 border border-slate-200">通常无状态，可复用</td><td class="px-3 py-2 border border-slate-200">本身就是状态数据</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">协作</td><td class="px-3 py-2 border border-slate-200">可组成宏命令；可内部用策略选算法；可触发观察者</td><td class="px-3 py-2 border border-slate-200">形态相似但目的不同：策略是「怎么做」，命令是「让谁做、做了能撤回」</td><td class="px-3 py-2 border border-slate-200">常与命令搭配：execute 前存备忘录，undo 时恢复</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed"><strong>和策略模式一句话区别</strong>：策略替换的是「同一任务的<strong>算法</strong>」（排序用快排还是插入）；命令封装的是「一个<strong>动作本身</strong>」（开灯、撤销、宏命令），动作有接收者、可排队和撤销。两者接口可能都长成 execute()，但策略不记历史、不互相转调、不需要 Invoker 管队列。</p>
        <p class="text-slate-600 mb-3 leading-relaxed"><strong>和备忘录模式一句话区别</strong>：备忘录负责「<strong>拍快照</strong>」，命令负责「<strong>描述操作</strong>」。最小 undo 可以让命令自己保存旧值；当对象内部状态复杂时，命令执行前向 Receiver 申请一个 Memento，撤销时交还恢复，命令无需了解内部字段——这是命令 + 备忘录的经典组合。</p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">其他相关模式速览</h3>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>组合 Composite → 宏命令</strong>：MacroCommand 包含一组 Command，execute 逐个转发，undo 逆序撤销。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>责任链 → 命令分发</strong>：多个处理器链式尝试处理命令，都不处理则交给默认处理器；节点决定「谁来执行」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>观察者 → 命令通知</strong>：命令执行后通知监听者刷新 UI/写日志；通知属于观察者职责，不要在命令内硬编码回调。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态 State → 合法命令集合</strong>：不同状态下可执行的命令不同；把「当前状态允许哪些命令」交给状态模式或转移表，Invoker 只负责触发尝试（下一节详讲）。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选型先问三个问题：换算法 → 策略；要保存/恢复状态 → 备忘录；要把一次动作变成对象以便排队/撤销/组合 → 命令。三者经常同时出现，但不要让一个类承担全部职责。</p></aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span> 动画演示一：遥控器如何「不认识」接收者也能执行请求</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">点击按钮观察四步：<strong>① Invoker 按钮高亮</strong> → <strong>② 取出对应 Command 对象</strong> → <strong>③ 请求包沿 Invoker → Command → Receiver 移动</strong> → <strong>④ Receiver 改变设备状态</strong>。遥控器只显示 Command 引用，中间命令卡片才持有 Receiver，右侧设备区真正干活。</p>
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📌 阶段: {{ remotePhaseLabel }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">{{ remoteCommandPill }}</span>
          <span class="bg-amber-50 text-amber-700 px-2 py-1 rounded-full">💡 灯: {{ remoteDevices.light ? '开' : '关' }}</span>
          <span class="bg-emerald-50 text-emerald-700 px-2 py-1 rounded-full">🌀 风扇: {{ remoteDevices.fan ? ('开 · ' + remoteDevices.fanSpeed + ' 档') : '关' }}</span>
          <span class="bg-rose-50 text-rose-700 px-2 py-1 rounded-full">🌡️ 温度: {{ remoteDevices.temp }}°C</span>
        </div>
        <div class="flex flex-wrap gap-2 mb-3">
          <button v-for="cmd in remoteCommands" :key="cmd.id" class="px-3 py-1.5 rounded-lg text-sm font-medium border transition-all duration-150 active:scale-95" :class="remoteActiveBtn === cmd.id ? 'bg-cyan-500 text-white border-cyan-500 shadow-md' : 'bg-white text-slate-700 border-slate-200 hover:border-cyan-400 hover:text-cyan-700'" :disabled="remoteRunning || remoteAutoRunning" @click="runRemote(cmd.id)">{{ cmd.icon }} {{ cmd.button }}</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-white hover:bg-slate-700 active:scale-95 transition-all duration-150 disabled:opacity-40" :disabled="remoteAutoRunning" @click="autoRemote">▶ 自动演示</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 active:scale-95 transition-all duration-150" @click="resetRemote">↺ 重置</button>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-4"><p class="text-sm text-slate-700 leading-relaxed">{{ remoteStatus }}</p></div>
        <div class="relative h-16 bg-linear-to-r from-amber-50 via-violet-50 to-rose-50 border border-slate-200 rounded-xl mb-4 overflow-hidden">
          <div class="absolute inset-0 flex items-center justify-between px-4 text-[11px] font-mono text-slate-400 pointer-events-none"><span class="w-1/3">Invoker</span><span class="w-1/3 text-center">Command 对象</span><span class="w-1/3 text-right">Receiver</span></div>
          <div class="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 transition-all duration-500 ease-out" :style="{ left: remoteTokenLeft + '%' }">
            <div class="px-2 py-1 rounded-lg text-xs font-semibold shadow-md whitespace-nowrap transition-all duration-500" :class="remotePhase === 0 ? 'bg-slate-200 text-slate-500' : remotePhase === 4 ? 'bg-emerald-500 text-white' : 'bg-cyan-500 text-white'">{{ remoteTokenText }}</div>
          </div>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="rounded-xl border-2 p-4 transition-all duration-500" :class="remotePhase >= 1 && remotePhase <= 3 ? 'border-amber-400 bg-amber-50' : 'border-slate-200 bg-white'">
            <div class="flex items-center justify-between mb-2"><p class="text-sm font-semibold text-slate-700">🎮 Invoker · 遥控器</p><span class="text-[10px] bg-amber-100 text-amber-700 px-2 py-0.5 rounded-full">触发者</span></div>
            <p class="text-xs text-slate-500 mb-3">只持有 <code class="bg-slate-100 px-1 rounded font-mono">Command</code> 引用，<strong>不认识任何设备</strong>。</p>
            <div class="space-y-1.5">
              <div v-for="cmd in remoteCommands" :key="'btn-' + cmd.id" class="text-xs px-2 py-1 rounded border transition-all duration-150" :class="remoteActiveBtn === cmd.id ? 'bg-amber-200 border-amber-400 text-amber-900 font-semibold' : 'bg-white border-slate-200 text-slate-600'">{{ cmd.icon }} {{ cmd.button }} <span class="text-slate-400">→ {{ cmd.commandName }}</span></div>
            </div>
            <p class="text-[11px] text-amber-700 mt-3">调用的是 <code class="bg-amber-100 px-1 rounded font-mono">slot.command.execute()</code></p>
          </div>
          <div class="rounded-xl border-2 p-4 transition-all duration-500" :class="remotePhase === 2 || remotePhase === 3 ? 'border-violet-400 bg-violet-50' : 'border-slate-200 bg-white'">
            <div class="flex items-center justify-between mb-2"><p class="text-sm font-semibold text-slate-700">📦 Command 对象</p><span class="text-[10px] bg-violet-100 text-violet-700 px-2 py-0.5 rounded-full">封装请求</span></div>
            <p class="text-xs text-slate-500 mb-3">Client 预先注入：<code class="bg-slate-100 px-1 rounded font-mono">button.command = new XXXCommand(receiver)</code>。</p>
            <div class="space-y-1.5">
              <div v-for="cmd in remoteCommands" :key="'cmd-' + cmd.id" class="text-xs px-2 py-1.5 rounded border transition-all duration-500" :class="remoteActiveCmd === cmd.id ? 'bg-violet-200 border-violet-400 text-violet-900 font-semibold scale-[1.02]' : 'bg-white border-slate-200 text-slate-600'">
                <div class="flex items-center justify-between"><span>{{ cmd.commandName }}</span><span class="text-[10px] text-slate-400">receiver: {{ cmd.receiver }}</span></div>
                <div v-if="remoteActiveCmd === cmd.id && cmd.children" class="mt-1 text-[10px] text-violet-700">子命令: {{ cmd.children.join(' · ') }}</div>
              </div>
            </div>
            <p class="text-[11px] text-violet-700 mt-3">接口: <code class="bg-violet-100 px-1 rounded font-mono">execute()</code> / <code class="bg-violet-100 px-1 rounded font-mono">undo()</code></p>
          </div>
          <div class="rounded-xl border-2 p-4 transition-all duration-500" :class="remotePhase === 4 ? 'border-emerald-400 bg-emerald-50' : 'border-slate-200 bg-white'">
            <div class="flex items-center justify-between mb-2"><p class="text-sm font-semibold text-slate-700">⚙️ Receiver · 设备</p><span class="text-[10px] bg-emerald-100 text-emerald-700 px-2 py-0.5 rounded-full">执行者</span></div>
            <p class="text-xs text-slate-500 mb-3">真正改状态的地方；它<strong>不知道 Invoker 存在</strong>，只暴露业务方法。</p>
            <div class="space-y-2 text-xs">
              <div class="flex items-center justify-between px-2 py-2 rounded-lg border transition-all duration-500" :class="remoteDevices.light ? 'bg-yellow-100 border-yellow-300 text-yellow-900' : 'bg-white border-slate-200 text-slate-500'"><span>💡 Light（灯）</span><span class="font-semibold">{{ remoteDevices.light ? 'ON' : 'OFF' }}</span></div>
              <div class="flex items-center justify-between px-2 py-2 rounded-lg border transition-all duration-500" :class="remoteDevices.fan ? 'bg-emerald-100 border-emerald-300 text-emerald-900' : 'bg-white border-slate-200 text-slate-500'"><span><span :class="remoteDevices.fan ? 'inline-block animate-spin' : 'inline-block'">🌀</span> Fan（风扇）</span><span class="font-semibold">{{ remoteDevices.fan ? remoteDevices.fanSpeed + ' 档' : 'OFF' }}</span></div>
              <div class="flex items-center justify-between px-2 py-2 rounded-lg border transition-all duration-500" :class="remoteDevices.temp !== 22 ? 'bg-rose-100 border-rose-300 text-rose-900' : 'bg-white border-slate-200 text-slate-500'"><span>🌡️ Thermostat（恒温器）</span><span class="font-semibold">{{ remoteDevices.temp }}°C</span></div>
            </div>
          </div>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-4">
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3 text-xs text-emerald-800"><p class="font-semibold mb-1">✅ 真实依赖路径</p><p class="font-mono">Invoker ──execute()──▶ Command ──receiver.turnOn()──▶ Receiver</p></div>
          <div class="bg-rose-50 border border-rose-200 rounded-xl p-3 text-xs text-rose-800"><p class="font-semibold mb-1">❌ 不存在的依赖</p><p class="font-mono">Invoker ✕─── 直接调用 ───▶ Receiver（零引用）</p></div>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-3">
          <p class="text-xs font-semibold text-slate-600 mb-1">📜 最近执行的命令</p>
          <div v-if="remoteLog.length === 0" class="text-xs text-slate-400">还没有执行记录，点上面的按钮试试</div>
          <ul v-else class="space-y-1"><li v-for="(item, i) in remoteLog" :key="i" class="text-xs text-slate-600 font-mono">{{ item }}</li></ul>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 观察点：</strong>宏命令展开出三个子命令，但对外<strong>仍然只是一个 execute()</strong>——这是组合模式参与命令模式：Invoker 不必为宏单写逻辑，Receiver 也感知不到自己被组合。</p></aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span> 动画演示二：Undo / Redo 历史栈——命令卡片的迁移</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">依次执行 A（输入 "Hello"）、B（追加 " World"）、C（转大写）：每张命令卡片压入<strong>撤销栈</strong>。点击「撤销」时，栈顶卡片弹出并<strong>飞往重做栈</strong>，同时执行 undo() 把文档回滚；点击「重做」时反向飞回并再次 execute()。注意栈内数量、栈顶高亮与文档内容同步变化。</p>
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📚 撤销栈: {{ undoStack.length }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">📚 重做栈: {{ redoStack.length }}</span>
          <span class="bg-violet-50 text-violet-700 px-2 py-1 rounded-full">📝 文档长度: {{ docText.length }}</span>
          <span class="bg-amber-50 text-amber-700 px-2 py-1 rounded-full">{{ undoBusy ? '⏳ 卡片飞行中…' : '✅ 就绪' }}</span>
        </div>
        <div class="flex flex-wrap gap-2 mb-3">
          <button v-for="cmd in editCatalog" :key="cmd.id" class="px-3 py-1.5 rounded-lg text-sm font-medium border transition-all duration-150 active:scale-95" :class="docText === cmd.before && !undoBusy && !undoAuto ? 'bg-white text-slate-700 border-slate-200 hover:border-cyan-400 hover:text-cyan-700' : 'bg-slate-100 text-slate-400 border-slate-200'" :disabled="undoBusy || undoAuto || docText !== cmd.before" @click="execEdit(cmd.id)">{{ cmd.label }}</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium border transition-all duration-150 active:scale-95" :class="canUndo ? 'bg-cyan-500 text-white border-cyan-500 hover:bg-cyan-600' : 'bg-slate-100 text-slate-400 border-slate-200'" :disabled="!canUndo" @click="undoOne">↶ 撤销</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium border transition-all duration-150 active:scale-95" :class="canRedo ? 'bg-violet-500 text-white border-violet-500 hover:bg-violet-600' : 'bg-slate-100 text-slate-400 border-slate-200'" :disabled="!canRedo" @click="redoOne">↷ 重做</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-white hover:bg-slate-700 active:scale-95 transition-all duration-150 disabled:opacity-40" :disabled="undoAuto || undoBusy" @click="autoUndoDemo">▶ 自动演示</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 active:scale-95 transition-all duration-150" @click="resetUndoDemo">↺ 重置</button>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-4"><p class="text-sm text-slate-700 leading-relaxed">{{ undoStatus }}</p></div>
        <div class="relative bg-linear-to-br from-slate-50 to-blue-50 border border-slate-200 rounded-xl p-4 mb-4 min-h-72">
          <div v-if="movingEntry" class="absolute top-14 z-20 w-[28%] px-3 py-2 rounded-xl bg-cyan-500 text-white shadow-lg text-xs transition-all duration-500 ease-out" :style="{ left: ghostSide === 'undo' ? '4%' : '69%' }">
            <p class="font-semibold">{{ movingEntry.id }} · {{ movingEntry.desc }}</p>
            <p class="text-[10px] text-cyan-100 mt-0.5">{{ ghostSide === 'undo' ? 'undo() 回滚，飞往重做栈 →' : '← execute() 恢复，飞回撤销栈' }}</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
            <div class="bg-white/70 rounded-xl border border-slate-200 p-3">
              <div class="flex items-center justify-between mb-2"><p class="text-xs font-semibold text-cyan-700">↶ 撤销栈 Undo Stack</p><span class="text-[10px] bg-cyan-50 text-cyan-700 px-1.5 py-0.5 rounded-full">{{ undoStack.length }} 张</span></div>
              <p class="text-[10px] text-slate-400 mb-2">栈顶在上 · undo() 逆向执行</p>
              <div v-if="undoReversed.length === 0" class="text-xs text-slate-400 border border-dashed border-slate-200 rounded-lg p-3 text-center">空栈</div>
              <div class="space-y-1.5">
                <div v-for="(cmd, i) in undoReversed" :key="'u-' + cmd.id" class="px-2 py-1.5 rounded-lg border text-xs transition-all duration-500" :class="i === 0 ? 'bg-cyan-50 border-cyan-400 text-cyan-900 ring-1 ring-cyan-300' : 'bg-white border-slate-200 text-slate-600'">
                  <div class="flex items-center justify-between"><span class="font-semibold">{{ cmd.id }} · {{ cmd.desc }}</span><span v-if="i === 0" class="text-[9px] bg-cyan-500 text-white px-1 rounded">TOP</span></div><p class="text-[10px] text-slate-500 mt-0.5">{{ cmd.before || '(空)' }} → {{ cmd.after }}</p></div>
              </div>
            </div>
            <div class="bg-white rounded-xl border-2 border-violet-200 p-3">
              <div class="flex items-center justify-between mb-2"><p class="text-xs font-semibold text-violet-700">📝 当前文档</p><span class="text-[10px] bg-violet-50 text-violet-700 px-1.5 py-0.5 rounded-full">Receiver</span></div>
              <div class="rounded-lg border border-slate-200 bg-slate-50 p-3 min-h-20 font-mono text-sm text-slate-800 transition-all duration-500" :class="flashId ? 'ring-2 ring-cyan-300' : ''">{{ docText || '（空文档）' }}</div>
              <p class="text-[10px] text-slate-400 mt-2">每次命令 execute / undo 都只改这里，界面无需关心中间过程。</p>
              <div class="mt-2 text-[10px] text-slate-500 space-y-1"><p>A → 插入 "Hello"</p><p>B → 追加 " World"</p><p>C → 转为大写</p></div>
            </div>
            <div class="bg-white/70 rounded-xl border border-slate-200 p-3">
              <div class="flex items-center justify-between mb-2"><p class="text-xs font-semibold text-violet-700">↷ 重做栈 Redo Stack</p><span class="text-[10px] bg-violet-50 text-violet-700 px-1.5 py-0.5 rounded-full">{{ redoStack.length }} 张</span></div>
              <p class="text-[10px] text-slate-400 mb-2">栈顶在上 · redo() 重新执行</p>
              <div v-if="redoReversed.length === 0" class="text-xs text-slate-400 border border-dashed border-slate-200 rounded-lg p-3 text-center">空栈</div>
              <div class="space-y-1.5">
                <div v-for="(cmd, i) in redoReversed" :key="'r-' + cmd.id" class="px-2 py-1.5 rounded-lg border text-xs transition-all duration-500" :class="i === 0 ? 'bg-violet-50 border-violet-400 text-violet-900 ring-1 ring-violet-300' : 'bg-white border-slate-200 text-slate-600'">
                  <div class="flex items-center justify-between"><span class="font-semibold">{{ cmd.id }} · {{ cmd.desc }}</span><span v-if="i === 0" class="text-[9px] bg-violet-500 text-white px-1 rounded">TOP</span></div><p class="text-[10px] text-slate-500 mt-0.5">{{ cmd.before || '(空)' }} → {{ cmd.after }}</p></div>
              </div>
            </div>
          </div>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-3">
          <p class="text-xs font-semibold text-slate-600 mb-1">🗂️ 操作日志</p>
          <div v-if="undoLog.length === 0" class="text-xs text-slate-400">还没有操作记录</div>
          <ul v-else class="space-y-1"><li v-for="(item, i) in undoLog" :key="i" class="text-xs text-slate-600 font-mono">{{ item }}</li></ul>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>这就是 VS Code / 笔记应用里 Ctrl+Z、Ctrl+Y 的底层模型：<strong>两个栈 + 每个命令自己的 undo/execute</strong>。关键是「新命令清空重做栈」——试试：执行 A → B → 撤销 B → 重新执行 B，重做栈被清空，因为历史已分叉，旧的 redo 不再成立。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"><p class="text-sm text-amber-800"><strong>⚠️ undo() 必须精确逆向，而不是「再调一次反向接口」：</strong>把「风扇开到 2 档」的 undo 写成「停止风扇」，在之前是 1 档时就会撤错。正确做法是 execute 前记录 <code class="bg-amber-100 px-1 rounded text-xs font-mono">prevSpeed</code>，undo 时恢复；动画里的 A/B/C 也是保存 before 文本并恢复，而不是猜着删字符。</p></aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span> 实现代码一：从遥控器到可撤销宏命令</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">完整可运行的 TypeScript 程序（用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">npx tsx demo.ts</code> 或 TS Playground 运行）：Command 接口、Light / Fan 两个 Receiver、具体命令、支持逆序撤销的 MacroCommand，以及带撤销/重做栈的 RemoteControl。</p>
        <div class="mb-3"><Code language="ts" :code="remoteCode" title="RemoteControl.ts（完整可运行）" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-3"><Code language="bash" :code="remoteOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>MacroCommand 逆序撤销</strong>：execute 按 [开灯, 风扇] 顺序，undo 必须按 [风扇, 开灯] 逆序；子命令有先后依赖时，逆序才不把状态撤乱。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>FanStartCommand 记录旧档位</strong>：undo 不是简单 stop()，而是恢复 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prevSpeed</code>——体现了「undo 是恢复执行前，而非语义反操作」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>新命令清空重做栈</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">this.redoStack = []</code> 是最容易漏的一行；漏了会出现「撤销后执行新操作，按重做又把旧未来覆盖回来」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命令对象 = 参数快照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FanStartCommand(fan, 3)</code> 的档位 3 在构造时固定；撤销时恢复的是它执行前那一刻的旧值。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给历史栈设容量上限并裁剪（如只留最近 100 条），提供 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">clearHistory()</code> 在切换文档/进入只读时清空；光标移动等无需撤销的操作不记录。</p></aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span> 实现代码二：文本编辑器 Undo/Redo（命令 + 备忘录思路）</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">前端最常见的真实案例是文本编辑器撤销/重做。这里把编辑器文本当作 Receiver（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TextEditor</code>），命令在 execute 前把受影响的旧文本存成快照（类似 Memento），undo 恢复快照，redo 重新应用。</p>
        <div class="mb-3"><Code language="ts" :code="editorCode" title="EditorHistory.ts（完整可运行）" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-3"><Code language="bash" :code="editorOutput" title="📟 Output" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">两个值得注意的取舍：</p>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>InsertTextCommand 记录整段旧文本</strong>：实现最简单、最不易错；代价是文档大时内存占用高。优化为只存差异（范围 + 被替换文本），或接入 OT / CRDT 做协同编辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>UpperCaseCommand 记录 before 与 after</strong>：它改变的范围不固定（整段文本），所以同时存 before/after，undo 回 before，redo 恢复 after，避免对当前文本重复转大写的歧义。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Receiver 不保存历史</strong>：TextEditor 只负责改文本，历史栈属于 HistoryManager（Invoker）；同一个 Receiver 可被多个历史管理器管理。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>真实编辑器还需要「命令合并」：连续输入 10 个字符不应产生 10 步撤销。在管理器里判断新命令与栈顶是否同类型、时间间隔短且位置连续，若是则合并（把新字符追加到栈顶 InsertTextCommand 的 after）。合并策略放管理器，不散落到各命令类。</p></aside>
      </section>

      <!-- 11 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span> 实现代码三：异步命令队列、日志与回放</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">异步任务里 Invoker 从「一个按钮」变成「一个队列 + 消费循环」：调用方只 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">enqueue(command)</code>，队列按序执行并把成功的命令记入 journal；恢复或回放时根据类型与参数通过工厂重建命令。下面完整程序包含队列、三个具体命令（其中一条故意失败）、工厂与回放。</p>
        <div class="mb-3"><Code language="ts" :code="queueCode" title="CommandQueue.ts（完整可运行）" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（顺序执行、失败隔离、日志重放）：</p>
        <div class="mb-3"><Code language="bash" :code="queueOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么需要工厂</strong>：journal 只能存可序列化的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ type, payload }</code>，回放时用工厂把类型名映射回命令类。这与 Go 后端的命令注册表、前端 action type → reducer 映射同思路。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>失败隔离</strong>：单条命令失败不卡死队列，catch 后记录失败原因；重试次数、死信队列等策略由队列决定，不写死在命令里。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>执行顺序</strong>：FIFO 保证有依赖的命令按入队顺序生效；需要优先级/延迟可换优先队列并给命令加字段，但不要破坏回放确定性。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 回放不是「重新随便跑一遍」：</strong>命令若依赖执行时刻的时间、随机数、当前用户或外部状态，回放结果会漂移。把影响结果的输入写进 payload（时间戳、随机种子、用户 ID），让命令成为「纯输入 → 确定行为」的可重放单元；外部副作用命令要有幂等键，回放前先查是否已处理。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>等价于「<code class="bg-teal-100 px-1 rounded text-xs font-mono">chan Command</code> + 固定 worker + journal 表」。生产版还要加有界队列与背压、context 超时取消、指数退避重试、幂等去重表，以及把 journal 写入 outbox 与业务数据同事务提交（避免业务成功但命令记录丢失）。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>浏览器里的「批量上传」「离线操作同步」「导出任务」常用这类队列：用户操作触发命令入队，界面显示进度；刷新后从 IndexedDB 的 journal 恢复。注意页面关闭时 beforeunload 不会等 Promise 完成，重要任务应落盘或交给 Service Worker / 后端执行。</p></aside>
      </section>

      <!-- 12 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span> 常见错误：命令模式也会写歪</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">命令模式看起来简单，但落到项目里，问题往往出在「边界」和「生命周期」上。常见坑：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>Invoker 偷偷持有 Receiver</strong>：遥控器里既存 Command 又存 Light，执行前自己判断 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (light.on)</code>，解耦已失效，Invoker 还变成了业务判断层。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>构造函数执行副作用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new SaveFileCommand()</code> 时就把文件存了，后续入队、撤销、丢弃都危险，也无法 dry-run。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>undo() 写成「反着再调一次」</strong>：用「删除」抵消「插入」、用「停止」抵消「调到 3 档」，中间状态不确定时必然撤错。undo 应恢复执行前快照。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>执行新命令不清空重做栈</strong>：用户撤销后做了新操作再点重做，旧分支命令又冒出来，文档变成「两个未来拼接」。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>命令塞入不可序列化的东西</strong>：DOM 节点、闭包、数据库连接、组件实例全塞进去，需要日志/回放/跨进程时只能重写。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>宏命令部分失败无处理</strong>：第 2 个子命令失败，第 1 个已生效却既不回滚也不记录，状态不一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>无限历史 / 无限队列</strong>：撤销栈无上限导致长时间编辑内存持续增长；队列无界在流量高峰 OOM。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>为了模式而模式</strong>：每个简单按钮都建命令类，代码翻倍、调用链绕三圈，却没有撤销/队列需求；这是最贵的错误。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 命令对象的状态被复用污染：</strong>同一命令实例被多次执行（固定绑定按钮、反复点击）时，内部保存的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">prevValue</code> 会被第二次 execute 覆盖；历史栈里的旧引用仍指向它，撤销就用错快照。最稳做法：<strong>每次触发新建命令实例</strong>；必须复用时，在 execute 时压栈不可变记录/快照副本。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 异步命令的错误不会被自动捕获：</strong>队列里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">await command.execute()</code> 没包 try/catch，失败会中断消费循环、后续命令全卡住；Go 里 goroutine 忘记检查 error、没 recover panic，任务会静默丢失且 worker 数量减少。执行器必须统一捕获、记录、决定重试或转死信，然后继续下一条。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-3"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>为命令层写三层测试：① 每个 ConcreteCommand 的 execute / undo 成对测试（执行后再撤销，状态必须完全恢复）；② Invoker 历史栈测试（新命令清 redo、容量上限、重复触发不重复入栈）；③ 序列化/回放测试（转 journal 再重建执行，结果与直接执行一致）。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>若发现命令里越来越多 <code class="bg-blue-100 px-1 rounded text-xs font-mono">if (state === ...)</code>，说明「当前状态允许哪些命令」被塞进了命令对象。把它剥离出来交给状态模式或状态转移表（下一篇《状态模式》细讲）：命令只描述动作，状态决定动作是否被接受。</p></aside>
      </section>

      <!-- 13 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span> 小结：命令模式速查卡</h2>
        <div class="mb-4"><Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：把请求封装成对象（Receiver + 参数 + execute/undo），调用者只依赖 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Command</code> 接口。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>五角色</strong>：Command 接口、ConcreteCommand（持 Receiver）、Invoker（触发/历史/队列）、Receiver（干活）、Client（组装注入）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个价值</strong>：解耦调用者与接收者；撤销/重做（两栈）；宏命令（组合）与队列（异步/重试）；日志与回放（可序列化命令）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三条纪律</strong>：构造不产生副作用；undo 恢复执行前的精确快照；新命令清空重做栈、历史有上限。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>邻居关系</strong>：策略换算法、备忘录存快照、命令管动作；组合实现宏命令，责任链分发命令，观察者监听结果。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>场景落地</strong>：前端编辑器 Undo/Redo 与工具栏；Go 后端任务队列与 Saga 补偿；Godot 输入重绑定与录制回放；运维脚本与 CI 流水线。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">命令模式和下一篇<Link :route="'State'" text="状态模式 State" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />经常成对出现：命令负责「把一次动作变成对象」，状态负责「判断此刻哪些动作合法并能改变行为」。在游戏输入、订单流转、UI 流程里，两者组合成完整、可回放、可撤销的行为系统。</p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>把命令模式记成「<strong>可打印的点击事件</strong>」：普通 <code class="bg-purple-100 px-1 rounded text-xs font-mono">@click</code> 是喊完就散的指令；命令对象是一张有抬头、有正文、能盖章、能撤销、能复印的工单。需要留痕、批处理、撤销时，就该写工单。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>记住三个关键词：<code class="bg-teal-100 px-1 rounded text-xs font-mono">interface { Execute(context.Context) error }</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">chan Command</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">idempotencyKey</code>，分别对应「命令契约」「队列与 worker」「可安全重试」；再配 journal/outbox，就得到可审计、可恢复的任务系统。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>命令模式像把口头的「帮我拿一下那个」变成写清物品、位置、经手人的<strong>取件单</strong>：谁递单子（Invoker）、单子写什么（Command）、谁去拿（Receiver）互不打扰；拿错可凭底单退回（undo），多张单子订在一起是宏命令，单据编号归档就是日志回放。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 下一步：</strong>回到<Link :route="'ChainOfResponsibility'" text="责任链模式" animation="none" size="small" class="p-0! text-emerald-700! font-normal! bg-transparent! border-none! inline! hover:text-emerald-800!" />复习「请求如何沿链传递」，或继续下一节<Link :route="'State'" text="状态模式" animation="none" size="small" class="p-0! text-emerald-700! font-normal! bg-transparent! border-none! inline! hover:text-emerald-800!" />，看看对象如何根据当前状态接受或拒绝命令。</p></aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'ChainOfResponsibility'" text="← 上一节：责任链模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'State'" text="下一节：状态模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, reactive, computed, onUnmounted } from 'vue'

const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '适用场景 · 前端' },
  { id: 'sec-4', name: '适用场景 · 后端 Go' },
  { id: 'sec-5', name: '适用场景 · 游戏 Godot+C#' },
  { id: 'sec-6', name: '适用场景 · 日常工程与关系' },
  { id: 'sec-7', name: '动画一：遥控器调用' },
  { id: 'sec-8', name: '动画二：Undo/Redo 栈' },
  { id: 'sec-9', name: '实现代码一：遥控器与撤销' },
  { id: 'sec-10', name: '实现代码二：编辑器撤销栈' },
  { id: 'sec-11', name: '实现代码三：队列与日志回放' },
  { id: 'sec-12', name: '常见错误' },
  { id: 'sec-13', name: '小结' },
]

// ===================== 概念与结构文本 =====================
const conceptDiagram = `          Client（组装者：new LightOnCommand(light)）
              │  把命令注入按钮槽位
              ▼
   ┌──────────────────┐   execute()   ┌────────────────────┐   turnOn()   ┌────────────┐
   │  Invoker 调用者  │ ────────────▶ │ Command 命令对象   │ ───────────▶ │ Receiver   │
   │  遥控器 / 按钮    │               │ LightOnCommand     │              │ Light 灯   │
   └──────────────────┘               └────────────────────┘              └────────────┘
       只认识 Command 接口              封装 Receiver + 参数 + undo 信息      真正执行动作
   一句话：Invoker ──(调用)──▶ Command ──(转调)──▶ Receiver
   Invoker 不认识 Receiver；请求本身成了一个可传递、可保存、可撤销的对象。`

const umlDiagram = `┌──────────┐        ┌────────────────────┐        ┌──────────────┐
│  Client  │─创建──▶ │  ConcreteCommand   │─持有──▶ │   Receiver   │
└──────────┘        │  - receiver        │        │  turnOn()    │
                    │  - prevState       │        │  turnOff()   │
                    │  + execute()       │        └──────────────┘
                    │  + undo()          │               ▲
                    └────────────────────┘               │ 真正执行
                              ▲ 实现                      │
                    ┌────────────────────┐                │
                    │   Command 接口     │                │
                    │  + execute()       │                │
                    │  + undo()          │                │
                    └────────────────────┘                │
                              ▲ 持有(仅此而已)             │
                    ┌────────────────────┐        (不存在直接引用)
                    │     Invoker        │ ─ ─ ─ ─ ─ ─ ─ ─┘
                    │  按钮 / 历史栈      │         Invoker 不认识 Receiver
                    └────────────────────┘`

const skeletonCode = `interface Command {
  readonly name: string
  execute(): void
  undo(): void
}
class Light {
  on = false
  turnOn() { this.on = true; console.log('灯开') }
  turnOff() { this.on = false; console.log('灯关') }
}
class LightOnCommand implements Command {
  readonly name = '开灯'
  constructor(private readonly light: Light) {}
  execute() { this.light.turnOn() }
  undo() { this.light.turnOff() }
}
// Invoker：只认识 Command 接口，不认识 Light
class Invoker {
  private history: Command[] = []
  run(command: Command) {
    command.execute()
    this.history.push(command)
  }
  undoLast() {
    const cmd = this.history.pop()
    if (cmd) cmd.undo()
  }
}
const light = new Light()
const button = new Invoker()
button.run(new LightOnCommand(light)) // 灯开
button.undoLast()                    // 灯关`

const goCode = `package main
import (
	"context"
	"fmt"
)
type Command interface {
	Name() string
	Execute(ctx context.Context) error
}
type Light struct{ On bool }
func (l *Light) TurnOn() { l.On = true }
type LightOnCommand struct{ Light *Light }
func (c LightOnCommand) Name() string { return "LightOn" }
func (c LightOnCommand) Execute(ctx context.Context) error {
	if err := ctx.Err(); err != nil {
		return err
	}
	c.Light.TurnOn()
	fmt.Println("light on")
	return nil
}
type SayCommand struct{ Msg string }
func (c SayCommand) Name() string { return "Say" }
func (c SayCommand) Execute(ctx context.Context) error {
	fmt.Println("say:", c.Msg)
	return nil
}
type MacroCommand struct {
	Label string
	Steps []Command
}
func (m MacroCommand) Name() string { return "Macro:" + m.Label }
func (m MacroCommand) Execute(ctx context.Context) error {
	for _, step := range m.Steps {
		if err := step.Execute(ctx); err != nil {
			return fmt.Errorf("%s failed at %s: %w", m.Label, step.Name(), err)
		}
	}
	return nil
}
func main() {
	light := &Light{}
	jobs := make(chan Command, 4)
	done := make(chan struct{})
	go func() {
		defer close(done)
		for cmd := range jobs {
			if err := cmd.Execute(context.Background()); err != nil {
				fmt.Println("job failed:", cmd.Name(), err)
			}
		}
	}()
	jobs <- MacroCommand{Label: "Home", Steps: []Command{LightOnCommand{Light: light}, SayCommand{Msg: "welcome"}}}
	close(jobs)
	<-done
	fmt.Println("light.On =", light.On)
}
// 预期输出：
// light on
// say: welcome
// light.On = true`

const goOutput = `light on
say: welcome
light.On = true`

const csharpCode = `using Godot;
using System.Collections.Generic;
public interface ICommand
{
    string Name { get; }
    void Execute(Player player);
}
public sealed class JumpCommand : ICommand
{
    public string Name => "jump";
    public float PowerScale { get; }
    public JumpCommand(float powerScale = 1f) => PowerScale = powerScale;
    public void Execute(Player player) => player.Jump(PowerScale);
}
public sealed class MacroCommand : ICommand
{
    public string Name { get; }
    private readonly ICommand[] _steps;
    public MacroCommand(string name, params ICommand[] steps) { Name = name; _steps = steps; }
    public void Execute(Player player) { foreach (var step in _steps) step.Execute(player); }
}
// 录制帧：回放只需要 tick + 命令名 + 参数，不保存原始按键
public readonly record struct RecordedInput(int Tick, string CommandName, float Param);
public partial class InputHandler : Node
{
    private readonly Dictionary<string, ICommand> _bindings = new();
    private readonly List<RecordedInput> _recording = new();
    private Player _player = null!;
    private int _tick;
    public override void _Ready()
    {
        _player = GetNode<Player>("../Player");
        _bindings["jump"] = new JumpCommand();
        _bindings["dash"] = new MacroCommand("dash-combo", new JumpCommand(1.2f));
        // 改键只改 InputMap；key 到 Command 的映射无需任何改动
    }
    public override void _PhysicsProcess(double delta) => _tick++;
    public override void _UnhandledInput(InputEvent @event)
    {
        foreach (var pair in _bindings)
        {
            if (@event.IsActionPressed(pair.Key))
            {
                pair.Value.Execute(_player); // 只触发，不直接改场景状态
                _recording.Add(new RecordedInput(_tick, pair.Value.Name, 0f));
            }
        }
    }
    // 回放：恢复初始快照后，按 tick 顺序重新执行命令
    public void Replay()
    {
        foreach (var item in _recording)
            if (_bindings.TryGetValue(item.CommandName, out var cmd)) cmd.Execute(_player);
    }
}
public partial class Player : CharacterBody2D
{
    public void Jump(float powerScale) => GD.Print("Jump x" + powerScale);
    public void Dash() => GD.Print("Dash");
}`

const remoteCode = `// ===== 命令模式完整示例：遥控器 + 撤销/重做 + 宏命令 =====
interface Command {
  readonly name: string
  execute(): void
  undo(): void
}
class Light {
  on = false
  turnOn()  { this.on = true;  console.log('Light: ON') }
  turnOff() { this.on = false; console.log('Light: OFF') }
}
class Fan {
  speed = 0
  setSpeed(speed: number) {
    const from = this.speed; this.speed = speed
    console.log('Fan: ' + from + ' -> ' + speed)
  }
}
class LightOnCommand implements Command {
  readonly name = 'LightOnCommand'
  constructor(private readonly light: Light) {}
  execute() { this.light.turnOn() }
  undo()    { this.light.turnOff() }
}
class FanStartCommand implements Command {
  readonly name = 'FanStartCommand'
  private prevSpeed = 0 // 执行前档位快照
  constructor(private readonly fan: Fan, private readonly speed: number) {}
  execute() { this.prevSpeed = this.fan.speed; this.fan.setSpeed(this.speed) }
  undo() { this.fan.setSpeed(this.prevSpeed) } // 精确恢复，而不是简单 stop
}
class MacroCommand implements Command {
  readonly name: string
  constructor(private readonly label: string, private readonly commands: Command[]) {
    this.name = 'MacroCommand(' + label + ')'
  }
  execute() {
    console.log('macro start: ' + this.label)
    for (const cmd of this.commands) cmd.execute()
  }
  undo() {
    console.log('macro undo: ' + this.label)
    for (let i = this.commands.length - 1; i >= 0; i--) this.commands[i].undo()
  }
}
// Invoker：只依赖 Command 接口
class RemoteControl {
  private undoStack: Command[] = []
  private redoStack: Command[] = []
  press(command: Command) {
    command.execute()
    this.undoStack.push(command)
    this.redoStack = [] // 新命令让旧的重做分支失效
  }
  undo() {
    const command = this.undoStack.pop()
    if (!command) { console.log('nothing to undo'); return }
    command.undo()
    this.redoStack.push(command)
  }
  redo() {
    const command = this.redoStack.pop()
    if (!command) { console.log('nothing to redo'); return }
    command.execute()
    this.undoStack.push(command)
  }
}
// Client：组装并注入
const light = new Light()
const fan = new Fan()
const remote = new RemoteControl()
const home = new MacroCommand('home', [
  new LightOnCommand(light),
  new FanStartCommand(fan, 2),
])
remote.press(home)
remote.press(new FanStartCommand(fan, 3)) // prevSpeed = 2
console.log('--- undo x2 ---')
remote.undo() // 风扇回到 2 档
remote.undo() // 宏命令逆序撤销：风扇 0 档、灯 OFF
console.log('--- redo x1 ---')
remote.redo() // 重新执行宏命令
console.log('final:', { light: light.on, fanSpeed: fan.speed })`

const remoteOutput = `macro start: home
Light: ON
Fan: 0 -> 2
Fan: 2 -> 3
--- undo x2 ---
Fan: 3 -> 2
macro undo: home
Fan: 2 -> 0
Light: OFF
--- redo x1 ---
macro start: home
Light: ON
Fan: 0 -> 2
final: { light: true, fanSpeed: 2 }`

const editorCode = `// ===== 文本编辑器 Undo/Redo：命令 + 文本快照 =====
interface EditorCommand {
  readonly label: string
  execute(editor: TextEditor): void
  undo(editor: TextEditor): void
}
class TextEditor {
  text = ''
  run(command: EditorCommand, history: HistoryManager) { history.execute(this, command) }
}
class HistoryManager {
  private undoStack: EditorCommand[] = []
  private redoStack: EditorCommand[] = []
  constructor(private readonly limit = 100) {}
  execute(editor: TextEditor, command: EditorCommand) {
    command.execute(editor)
    this.undoStack.push(command)
    this.redoStack = [] // 新操作清空重做栈
    if (this.undoStack.length > this.limit) this.undoStack.shift()
  }
  undo(editor: TextEditor): boolean {
    const command = this.undoStack.pop()
    if (!command) return false
    command.undo(editor); this.redoStack.push(command); return true
  }
  redo(editor: TextEditor): boolean {
    const command = this.redoStack.pop()
    if (!command) return false
    command.execute(editor); this.undoStack.push(command); return true
  }
  get canUndo() { return this.undoStack.length > 0 }
  get canRedo() { return this.redoStack.length > 0 }
}
class InsertTextCommand implements EditorCommand {
  readonly label: string
  private before = ''
  constructor(private readonly pos: number, private readonly value: string) {
    this.label = 'Insert "' + value + '" @' + pos
  }
  execute(editor: TextEditor) {
    this.before = editor.text
    editor.text = editor.text.slice(0, this.pos) + this.value + editor.text.slice(this.pos)
  }
  undo(editor: TextEditor) { editor.text = this.before }
}
class UpperCaseCommand implements EditorCommand {
  readonly label = 'UpperCase'
  private before = ''
  private after = ''
  execute(editor: TextEditor) {
    this.before = editor.text; this.after = editor.text.toUpperCase(); editor.text = this.after
  }
  undo(editor: TextEditor) { editor.text = this.before }
}
// --- 使用示例 ---
const editor = new TextEditor()
const history = new HistoryManager()
editor.run(new InsertTextCommand(0, 'Hello'), history)
editor.run(new InsertTextCommand(5, ' World'), history)
editor.run(new UpperCaseCommand(), history)
console.log('1) ops      :', editor.text) // HELLO WORLD
history.undo(editor)
console.log('2) undo cap :', editor.text) // Hello World
history.redo(editor)
console.log('3) redo cap :', editor.text) // HELLO WORLD
history.undo(editor); history.undo(editor)
console.log('4) undo x2  :', editor.text) // Hello
editor.run(new InsertTextCommand(5, ' Command'), history)
console.log('5) branch   :', editor.text, '| canRedo =', history.canRedo)
// Hello Command | canRedo = false`

const editorOutput = `1) ops      : HELLO WORLD
2) undo cap : Hello World
3) redo cap : HELLO WORLD
4) undo x2  : Hello
5) branch   : Hello Command | canRedo = false`

const queueCode = `// ===== 异步命令队列 + journal + 回放 =====
type Payload = Record<string, unknown>
interface AsyncCommand {
  readonly type: string
  readonly payload: Payload
  execute(): Promise<void>
}
// --- 模拟外部副作用 ---
const sentEmails: string[] = []
const chargedOrders: Array<{ orderId: string; amount: number }> = []
class SendEmailCommand implements AsyncCommand {
  readonly type = 'send_email'
  constructor(readonly payload: Payload) {}
  async execute(): Promise<void> {
    const to = String(this.payload.to)
    if (String(this.payload.fail) === 'true') throw new Error('mail server unavailable: ' + to)
    await new Promise<void>(resolve => setTimeout(resolve, 20))
    sentEmails.push(to)
  }
}
class ChargeCardCommand implements AsyncCommand {
  readonly type = 'charge_card'
  constructor(readonly payload: Payload) {}
  async execute(): Promise<void> {
    await new Promise<void>(resolve => setTimeout(resolve, 10))
    chargedOrders.push({ orderId: String(this.payload.orderId), amount: Number(this.payload.amount) })
  }
}
class CommandQueue {
  private queue: AsyncCommand[] = []
  private journal: Array<{ type: string; payload: Payload }> = []
  private running = false
  enqueue(command: AsyncCommand) { this.queue.push(command) }
  async drain(): Promise<void> {
    if (this.running) return
    this.running = true
    while (this.queue.length > 0) {
      const command = this.queue.shift()!
      try {
        await command.execute()
        this.journal.push({ type: command.type, payload: command.payload })
        console.log('done   :', command.type)
      } catch (err) {
        console.log('failed :', command.type, '-', (err as Error).message)
      }
    }
    this.running = false
  }
  exportJournal() { return this.journal.map(e => ({ type: e.type, payload: { ...e.payload } })) }
}
// 工厂：journal 只能存类型 + 参数，回放时重建命令对象
const factory: Record<string, (p: Payload) => AsyncCommand> = {
  send_email: p => new SendEmailCommand(p),
  charge_card: p => new ChargeCardCommand(p),
}
async function replay(entries: Array<{ type: string; payload: Payload }>) {
  for (const entry of entries) {
    const create = factory[entry.type]
    if (!create) { console.log('unknown command:', entry.type); continue }
    await create(entry.payload).execute()
  }
}
async function main() {
  const queue = new CommandQueue()
  queue.enqueue(new ChargeCardCommand({ orderId: 'ORD-1', amount: 9900 }))
  queue.enqueue(new SendEmailCommand({ to: 'owner@example.com' }))
  queue.enqueue(new SendEmailCommand({ to: 'bad@example.com', fail: 'true' }))
  queue.enqueue(new ChargeCardCommand({ orderId: 'ORD-2', amount: 1990 }))
  await queue.drain()
  const journal = queue.exportJournal()
  console.log('journal entries:', journal.length)
  console.log('sentEmails     :', sentEmails)
  // 模拟故障恢复：清空副作用后按 journal 回放
  sentEmails.length = 0; chargedOrders.length = 0
  await replay(journal)
  console.log('after replay   :', sentEmails, chargedOrders)
}
main()`

const queueOutput = `done   : charge_card
done   : send_email
failed : send_email - mail server unavailable: bad@example.com
done   : charge_card
journal entries: 3
sentEmails     : [ 'owner@example.com' ]
after replay   : [ 'owner@example.com' ] [
  { orderId: 'ORD-1', amount: 9900 },
  { orderId: 'ORD-2', amount: 1990 }
]`

const summaryCard = `┌─────────────────────── 命令模式 Command ───────────────────────┐
│ 意图：把请求封装成对象，解耦调用者与接收者，支持撤销/队列/宏/回放  │
│ 角色：Client 组装 → Invoker 触发 → Command 封装 → Receiver 执行   │
│ 契约：interface Command { execute(); undo?() }                 │
│ 依赖：Invoker ──▶ Command ──▶ Receiver（Invoker 与 Receiver 零引用）│
├───────────────────────────────────────────────────────────────┤
│ 能力：撤销/重做（两栈，新命令清 redo）；宏命令（组合，逆序 undo）；  │
│       队列（失败隔离、幂等重试）；日志回放（type + payload + 工厂）  │
├───────────────────────────────────────────────────────────────┤
│ 铁律：① 构造无副作用 ② undo 恢复执行前快照 ③ 新命令清 redo          │
│       ④ 参数快照化、可序列化 ⑤ 历史/队列有上限 ⑥ 别为模式而模式     │
├───────────────────────────────────────────────────────────────┤
│ 邻居：策略=换算法；备忘录=拍快照；组合=宏命令；责任链=分发命令；     │
│       观察者=监听结果；状态=决定此刻允许哪些命令                  │
└───────────────────────────────────────────────────────────────┘`

// ===================== 动画一：遥控器调用 =====================
type DeviceState = { light: boolean; fan: boolean; fanSpeed: number; temp: number }

const remoteDevices = reactive<DeviceState>({ light: false, fan: false, fanSpeed: 0, temp: 22 })

interface DemoCommand {
  id: string
  button: string
  commandName: string
  receiver: string
  icon: string
  detail: string
  children?: string[]
  run: () => void
}

const remoteCommands: DemoCommand[] = [
  { id: 'lightOn', button: '开灯', commandName: 'LightOnCommand', receiver: 'Light', icon: '💡', detail: 'light.turnOn()', run: () => { remoteDevices.light = true } },
  { id: 'lightOff', button: '关灯', commandName: 'LightOffCommand', receiver: 'Light', icon: '🌑', detail: 'light.turnOff()', run: () => { remoteDevices.light = false } },
  { id: 'fanOn', button: '开风扇', commandName: 'FanStartCommand', receiver: 'Fan', icon: '🌀', detail: 'fan.start(2)', run: () => { remoteDevices.fan = true; remoteDevices.fanSpeed = 2 } },
  {
    id: 'macro', button: '宏命令', commandName: 'MacroCommand', receiver: 'Composite', icon: '🧩',
    detail: 'for cmd of [开灯, 开风扇, 升温] cmd.execute()',
    children: ['LightOnCommand', 'FanStartCommand', 'TempUpCommand'],
    run: () => { remoteDevices.light = true; remoteDevices.fan = true; remoteDevices.fanSpeed = 2; remoteDevices.temp += 1 },
  },
]

const remotePhase = ref(0)
const remoteActiveBtn = ref<string | null>(null)
const remoteActiveCmd = ref<string | null>(null)
const remoteTokenStep = ref(0)
const remoteRunning = ref(false)
const remoteAutoRunning = ref(false)
const remoteLog = ref<string[]>([])
let remoteTimers: ReturnType<typeof setTimeout>[] = []
let remoteAutoTimers: ReturnType<typeof setTimeout>[] = []

const remotePhaseLabel = computed(() => ['待机', '① 按钮触发', '② 取出命令', '③ 发送请求', '④ 执行完成'][remotePhase.value] || '待机')
const remoteActiveCommand = computed(() => remoteCommands.find(c => c.id === remoteActiveCmd.value) || null)
const remoteCommandPill = computed(() => remoteActiveCommand.value ? '📦 ' + remoteActiveCommand.value.commandName : '📦 尚未选中命令')
const remoteTokenLeft = computed(() => [6, 47, 86][remoteTokenStep.value])
const remoteTokenText = computed(() => ['按下按钮', '持有命令对象', 'execute() 抵达'][remoteTokenStep.value])

const remoteStatus = computed(() => {
  const cmd = remoteActiveCommand.value
  if (remotePhase.value === 0) return '待机：Invoker 只认识 Command 接口，不认识任何设备。点一个按钮，观察请求包如何经过 Command 抵达 Receiver。'
  if (remotePhase.value === 1) return '① Invoker 按钮被按下：按钮槽位保存的是 Command 对象，不是设备方法。'
  if (remotePhase.value === 2) return '② 取出命令对象 ' + (cmd ? cmd.commandName : '') + '：它封装了 receiver（' + (cmd ? cmd.receiver : '') + '）与动作参数，这些是 Client 在初始化时注入的。'
  if (remotePhase.value === 3) return '③ Invoker 只调用 command.execute()，请求包飞向 Receiver；它完全不知道对方是灯还是风扇。'
  if (remotePhase.value === 4) return '④ Receiver 执行 ' + (cmd ? cmd.detail : '') + '，设备状态发生变化；Command 对象同时保留撤销所需信息，可压入历史栈。'
  return ''
})

const clearRemoteTimers = () => { remoteTimers.forEach(id => clearTimeout(id)); remoteTimers = [] }
const clearRemoteAutoTimers = () => { remoteAutoTimers.forEach(id => clearTimeout(id)); remoteAutoTimers = [] }
const remoteLater = (fn: () => void, ms: number) => { remoteTimers.push(setTimeout(fn, ms)) }
const remoteAutoLater = (fn: () => void, ms: number) => { remoteAutoTimers.push(setTimeout(fn, ms)) }

const runRemote = (cmdId: string) => {
  if (remoteRunning.value || remoteAutoRunning.value) return
  const cmd = remoteCommands.find(c => c.id === cmdId)
  if (!cmd) return
  clearRemoteTimers()
  remoteRunning.value = true
  remoteActiveBtn.value = cmdId
  remoteActiveCmd.value = null
  remoteTokenStep.value = 0
  remotePhase.value = 1
  remoteLater(() => { remoteActiveCmd.value = cmdId; remoteTokenStep.value = 1; remotePhase.value = 2 }, 450)
  remoteLater(() => { remoteTokenStep.value = 2; remotePhase.value = 3 }, 950)
  remoteLater(() => {
    cmd.run()
    remotePhase.value = 4
    remoteLog.value.unshift(cmd.commandName + ' → ' + cmd.detail)
    if (remoteLog.value.length > 6) remoteLog.value.pop()
    remoteRunning.value = false
  }, 1450)
  remoteLater(() => {
    if (remotePhase.value === 4) {
      remotePhase.value = 0
      remoteActiveBtn.value = null
      remoteActiveCmd.value = null
      remoteTokenStep.value = 0
    }
  }, 2700)
}

const autoRemote = () => {
  if (remoteAutoRunning.value) return
  clearRemoteTimers()
  clearRemoteAutoTimers()
  remoteAutoRunning.value = true
  remoteDevices.light = false
  remoteDevices.fan = false
  remoteDevices.fanSpeed = 0
  remoteDevices.temp = 22
  remoteLog.value = []
  remotePhase.value = 0
  remoteActiveBtn.value = null
  remoteActiveCmd.value = null
  remoteTokenStep.value = 0
  remoteRunning.value = false
  remoteAutoLater(() => runRemote('lightOn'), 250)
  remoteAutoLater(() => runRemote('fanOn'), 1900)
  remoteAutoLater(() => runRemote('macro'), 3550)
  remoteAutoLater(() => { remoteAutoRunning.value = false }, 5300)
}

const resetRemote = () => {
  clearRemoteTimers()
  clearRemoteAutoTimers()
  remoteRunning.value = false
  remoteAutoRunning.value = false
  remotePhase.value = 0
  remoteActiveBtn.value = null
  remoteActiveCmd.value = null
  remoteTokenStep.value = 0
  remoteDevices.light = false
  remoteDevices.fan = false
  remoteDevices.fanSpeed = 0
  remoteDevices.temp = 22
  remoteLog.value = []
}

// ===================== 动画二：Undo / Redo 历史栈 =====================
interface EditCommand {
  id: string
  label: string
  desc: string
  before: string
  after: string
}

const editCatalog: EditCommand[] = [
  { id: 'A', label: '执行 A · 输入 "Hello"', desc: 'InsertCommand', before: '', after: 'Hello' },
  { id: 'B', label: '执行 B · 追加 " World"', desc: 'AppendCommand', before: 'Hello', after: 'Hello World' },
  { id: 'C', label: '执行 C · 转大写', desc: 'UpperCaseCommand', before: 'Hello World', after: 'HELLO WORLD' },
]

const docText = ref('')
const undoStack = ref<EditCommand[]>([])
const redoStack = ref<EditCommand[]>([])
const undoBusy = ref(false)
const undoAuto = ref(false)
const undoStatus = ref('就绪：依次执行 A / B / C，或点击「自动演示」观察命令卡片在撤销栈与重做栈之间迁移。')
const flashId = ref<string | null>(null)
const movingEntry = ref<EditCommand | null>(null)
const ghostSide = ref<'undo' | 'redo'>('undo')
const undoLog = ref<string[]>([])
let undoTimers: ReturnType<typeof setTimeout>[] = []
let autoTimers: ReturnType<typeof setTimeout>[] = []

const undoReversed = computed(() => undoStack.value.slice().reverse())
const redoReversed = computed(() => redoStack.value.slice().reverse())
const canUndo = computed(() => undoStack.value.length > 0 && !undoBusy.value && !undoAuto.value)
const canRedo = computed(() => redoStack.value.length > 0 && !undoBusy.value && !undoAuto.value)

const clearUndoTimers = () => { undoTimers.forEach(id => clearTimeout(id)); undoTimers = [] }
const clearUndoAutoTimers = () => { autoTimers.forEach(id => clearTimeout(id)); autoTimers = [] }
const undoLater = (fn: () => void, ms: number) => { undoTimers.push(setTimeout(fn, ms)) }
const undoAutoLater = (fn: () => void, ms: number) => { autoTimers.push(setTimeout(fn, ms)) }
const pushUndoLog = (msg: string) => { undoLog.value.unshift(msg); if (undoLog.value.length > 8) undoLog.value.pop() }

const execEdit = (id: string) => {
  if (undoBusy.value) return
  const cmd = editCatalog.find(c => c.id === id)
  if (!cmd) return
  if (docText.value !== cmd.before) {
    undoStatus.value = '⚠️ 当前文档内容与命令前置条件不匹配：请按 A → B → C 顺序执行，或先重置。'
    return
  }
  docText.value = cmd.after
  undoStack.value.push(cmd)
  redoStack.value = []
  flashId.value = cmd.id
  undoStatus.value = '执行 ' + cmd.label + '：execute() 更新文档并清空重做栈；命令卡片压入撤销栈顶。'
  pushUndoLog('▶ 执行 ' + cmd.id + ' · ' + cmd.desc)
  undoLater(() => { if (flashId.value === cmd.id) flashId.value = null }, 700)
}

const undoOne = () => {
  if (undoBusy.value) return
  const top = undoStack.value[undoStack.value.length - 1]
  if (!top) { undoStatus.value = '撤销栈为空：没有可撤销的命令。'; return }
  clearUndoTimers()
  undoBusy.value = true
  undoStack.value.pop()
  movingEntry.value = top
  ghostSide.value = 'undo'
  undoStatus.value = '① 弹出撤销栈顶 ' + top.id + '（' + top.desc + '）：调用 undo() 逆向执行，卡片即将飞往重做栈。'
  pushUndoLog('↶ 撤销 ' + top.id + ' · ' + top.desc)
  undoLater(() => {
    docText.value = top.before
    ghostSide.value = 'redo'
    undoStatus.value = '② ' + top.id + '.undo() 把文档回滚为 "' + (top.before || '（空）') + '"；卡片飞往重做栈，可随时 redo() 恢复。'
  }, 500)
  undoLater(() => {
    redoStack.value.push(top)
    movingEntry.value = null
    undoBusy.value = false
    undoStatus.value = '③ 撤销完成：撤销栈 ' + undoStack.value.length + ' 张，重做栈 ' + redoStack.value.length + ' 张。'
  }, 1000)
}

const redoOne = () => {
  if (undoBusy.value) return
  const top = redoStack.value[redoStack.value.length - 1]
  if (!top) { undoStatus.value = '重做栈为空：没有可重做的命令。'; return }
  clearUndoTimers()
  undoBusy.value = true
  redoStack.value.pop()
  movingEntry.value = top
  ghostSide.value = 'redo'
  undoStatus.value = '① 弹出重做栈顶 ' + top.id + '（' + top.desc + '）：调用 execute() 重新执行，卡片飞回撤销栈。'
  pushUndoLog('↷ 重做 ' + top.id + ' · ' + top.desc)
  undoLater(() => {
    docText.value = top.after
    ghostSide.value = 'undo'
    undoStatus.value = '② ' + top.id + '.execute() 把文档恢复为 "' + top.after + '"，卡片飞回撤销栈。'
  }, 500)
  undoLater(() => {
    undoStack.value.push(top)
    movingEntry.value = null
    undoBusy.value = false
    undoStatus.value = '③ 重做完成：撤销栈 ' + undoStack.value.length + ' 张，重做栈 ' + redoStack.value.length + ' 张。'
  }, 1000)
}

const resetUndoDemo = () => {
  clearUndoTimers()
  clearUndoAutoTimers()
  undoBusy.value = false
  undoAuto.value = false
  docText.value = ''
  undoStack.value = []
  redoStack.value = []
  movingEntry.value = null
  flashId.value = null
  undoLog.value = []
  undoStatus.value = '已重置：撤销栈 0 张、重做栈 0 张，文档为空。'
}

const autoUndoDemo = () => {
  if (undoBusy.value || undoAuto.value) return
  resetUndoDemo()
  undoAuto.value = true
  undoStatus.value = '自动演示：依次执行 A → B → C，然后撤销两次、重做一次，观察卡片在两个栈之间迁移。'
  undoAutoLater(() => execEdit('A'), 450)
  undoAutoLater(() => execEdit('B'), 1150)
  undoAutoLater(() => execEdit('C'), 1850)
  undoAutoLater(() => undoOne(), 2750)
  undoAutoLater(() => undoOne(), 3950)
  undoAutoLater(() => redoOne(), 5150)
  undoAutoLater(() => {
    undoAuto.value = false
    undoStatus.value = '自动演示结束：撤销栈 ' + undoStack.value.length + ' 张，重做栈 ' + redoStack.value.length + ' 张。'
  }, 6350)
}

onUnmounted(() => {
  clearRemoteTimers()
  clearRemoteAutoTimers()
  clearUndoTimers()
  clearUndoAutoTimers()
})
</script>

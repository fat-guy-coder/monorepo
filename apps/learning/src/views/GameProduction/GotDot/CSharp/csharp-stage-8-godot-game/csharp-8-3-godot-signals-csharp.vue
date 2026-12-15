<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">信号与事件：Godot Signal × C# event / EventBus</h1>
          <p class="text-sm text-slate-500 mt-1">用信号解耦节点：声明、订阅、生命周期、内置信号与全局 EventBus</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第3节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要信号 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要信号：把「直接调用」换成「发布 / 订阅」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          玩家扣血后，HUD 要刷新血条、音效要播受伤声、成就系统要统计「无伤通关」。最直接的写法是在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Player.TakeDamage()</code> 里依次寻找 HUD、AudioPlayer、AchievementManager 并调用它们——能跑，但有三个问题：<strong>强耦合</strong>（Player 必须知道 HUD 路径和方法名）、<strong>难扩展</strong>（每加一个关心血量的系统都要改 Player）、<strong>难复用</strong>（把 Player 放进测试场景会因找不到 HUD 而报错）。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          信号（Signal）就是 Godot 的解耦方案：<strong>发出者只负责「喊一声」，不关心谁在听；关心的人自己订阅。</strong> Player 只调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EmitSignal(HealthChanged)</code>，HUD 订阅后收到通知，音效系统也订阅同一信号——两者互不知晓。
        </p>
        <div class="grid md:grid-cols-2 gap-4 mb-4">
          <div class="bg-red-50 border border-red-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-red-700 mb-2">❌ 直接调用（硬编码依赖）</p>
            <div class="text-xs text-red-700 font-mono leading-relaxed space-y-1">
              <div>Player.TakeDamage()</div>
              <div class="pl-3">├─ GetNode&lt;Hud&gt;().UpdateHp()</div>
              <div class="pl-3">├─ GetNode&lt;Sfx&gt;().PlayHurt()</div>
              <div class="pl-3">└─ GetNode&lt;Achievement&gt;().Check()</div>
            </div>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-700 mb-2">✅ 信号（发布 / 订阅）</p>
            <div class="text-xs text-emerald-700 font-mono leading-relaxed space-y-1">
              <div>Player.EmitSignal(HealthChanged)</div>
              <div class="pl-3">├─ Hud.OnHealthChanged()（自己订阅）</div>
              <div class="pl-3">├─ Sfx.OnPlayerHurt()（自己订阅）</div>
              <div class="pl-3">└─ Achievement.OnHealthChanged()（自己订阅）</div>
            </div>
          </div>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Godot 的 Signal 就像浏览器的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener('click', handler)</code> 或 Node.js 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventEmitter</code>：按钮只管「我按下了」，点击后是弹窗还是发请求由监听者决定。区别在于 Godot 信号是<strong>类型安全</strong>的——参数列表写死在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">delegate</code> 里，编辑器里还能看到信号并连线。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库没有内置事件总线，常见两种等价写法：把事件放进带缓冲的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">channel</code> 由 goroutine 分发，或用一份回调注册表（<code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string][]func(any)</code> 的观察者模式）。Godot 信号更接近后者：<strong>同步派发、注册者自己管理注销</strong>；channel 则是异步排队、需要消费者持续读取。共同点是生产者与消费者互不直接引用。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            信号就像餐厅的<strong>取餐叫号</strong>：后厨（Player）做好菜只按一下叫号器广播「18 号取餐」，至于客人是亲自去拿还是让同伴代拿，后厨完全不管。新来了一个跑腿员，只要他也盯着叫号屏就能自动加入工作——后厨一行代码都不用改。
          </p>
        </aside>
        <p class="text-slate-600 mb-2 leading-relaxed">一次信号从发出到响应的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>节点进入场景树，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree()</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里把自己订阅到目标信号上。</li>
          <li>运行时某段逻辑改变状态，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal(SignalName.HealthChanged, 75, 100)</code>。</li>
          <li>Godot 遍历该信号的所有订阅者，<strong>同步</strong>调用回调并把参数原样传过去。</li>
          <li>所有回调执行完 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code> 才返回；节点销毁前在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree()</code> 里退订。</li>
        </ol>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">EmitSignal</code> 是<strong>同步</strong>调用——回调里若执行很耗时的逻辑会卡住发出者这一帧。真正需要「下一帧再处理」时，用第 7 节的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">CallDeferred</code>。</p>
        </aside>
      </section>

      <!-- 2. 声明与发射 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          C# 声明信号：[Signal] + EventHandler 委托 + EmitSignal
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 脚本里自定义信号分两步：<strong>声明委托</strong>（带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Signal]</code> 特性）和<strong>发射信号</strong>（调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EmitSignal</code>）。声明有 4 条硬性规则，少一条源生成器就会报错。
        </p>
        <div class="mb-4">
          <Code language="text" :code="signalRuleTree" title="📐 声明规则拆解" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>委托名必须以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventHandler</code> 结尾</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChangedEventHandler</code> 会被识别为信号名 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>委托必须是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public delegate void</code></strong>，所在类必须是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code> 并继承 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GodotObject</code>（Node、Node2D、CharacterBody2D 等自然满足）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>参数类型必须与 Variant 兼容</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int / float / double / bool / string / Vector2 / GodotObject 子类 / 数组</code> 等；普通 C# 自定义类、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">decimal</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Action</code>、可空值类型都不行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命名用过去式描述已发生的事</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Died</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ItemPicked</code>；回调方法则以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">On</code> 开头。</span></li>
        </ul>
        <p class="text-slate-600 mb-2 leading-relaxed">最小可运行示例 —— <strong>Player.cs</strong>：</p>
        <div class="mb-4">
          <Code language="csharp" :code="signalDeclCode" title="Player.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Signal]</code> 背后的 <strong>源生成器（Source Generator）</strong>会为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial class Player</code> 自动补出：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生成的成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">形态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">SignalName.HealthChanged</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">StringName</code> 常量</td>
                <td class="px-4 py-2 border border-slate-200">给 <code class="bg-slate-100 px-1 rounded text-xs font-mono">EmitSignal / Connect / IsConnected</code> 用，避免手写字符串拼错</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">event HealthChanged</td>
                <td class="px-4 py-2 border border-slate-200">C# event（类型为 <code class="bg-slate-100 px-1 rounded text-xs font-mono">HealthChangedEventHandler</code>）</td>
                <td class="px-4 py-2 border border-slate-200">订阅方可直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">player.HealthChanged += Handler;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">编辑器 Signals 面板</td>
                <td class="px-4 py-2 border border-slate-200">出现 <code class="bg-slate-100 px-1 rounded text-xs font-mono">HealthChanged(int current, int max)</code></td>
                <td class="px-4 py-2 border border-slate-200">可在编辑器里可视化连线；GDScript 侧名字自动转 snake_case：<code class="bg-slate-100 px-1 rounded text-xs font-mono">health_changed</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">发射信号时<strong>第一个参数</strong>是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalName.XXX</code>，后面按声明顺序传参数：</p>
        <div class="mb-4">
          <Code language="csharp" :code="emitVariantsCode" title="发射方式对照" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：委托名漏掉 EventHandler 后缀 / 类没写 partial</strong><br/>
            写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">public delegate void HealthChanged(...)</code> 会触发源生成器错误（类似 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD0003</code>：delegate name must end with 'EventHandler'），且 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SignalName.HealthChanged</code> 根本不会生成。类忘了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">partial</code> 时，生成的成员无法合并进你的类，编译器满屏「找不到 HealthChanged」。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：参数类型不兼容 Variant</strong><br/>
            若写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">public delegate void HitEventHandler(DamageInfo info);</code> 而 <code class="bg-amber-100 px-1 rounded text-xs font-mono">DamageInfo</code> 是普通 C# 类，编译会报参数类型必须与 Variant 兼容。解决办法：改用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Resource</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RefCounted</code> 子类，或把参数拆成基础类型（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">int amount, string source</code>）。
          </p>
        </aside>
      </section>

      <!-- 3. 两种订阅方式 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          两种订阅方式：C# event（推荐）与 Connect + Callable.From
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          声明好信号后，订阅端有两种写法。日常 C# 代码<strong>优先用第一种（C# event）</strong>：和普通 C# 事件一样有智能提示、退订简单。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Connect</code> 是 Godot 原生 API，需要精细控制（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConnectFlags.OneShot</code>、动态信号名）时再用。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">方式一：C# event（推荐）</h3>
        <p class="text-slate-600 mb-2 leading-relaxed"><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 自动生成同名 C# event，可直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+=</code> 订阅、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-=</code> 退订。回调签名必须和声明完全一致，写错编译直接报错：</p>
        <div class="mb-4">
          <Code language="csharp" :code="eventSubscribeCode" title="HealthBar.cs（方式一）" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">方式二：Connect + Callable.From</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Connect</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GodotObject</code> 的原生方法，第二个参数是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable</code>（Godot 对「可调用目标」的抽象：可指向 C# 方法、lambda，甚至 GDScript 函数）。C# 方法不能直接传，需要用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable.From</code> 包一层。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="connectSubscribeCode" title="HealthBarConnect.cs（方式二）" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Connect(signal, callable, flags)</td><td class="px-4 py-2 border border-slate-200">连接信号；<code class="bg-slate-100 px-1 rounded text-xs font-mono">flags</code> 可传 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ConnectFlags.OneShot</code>（触发一次后自动断开）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Disconnect(signal, callable)</td><td class="px-4 py-2 border border-slate-200">断开连接；未连接时调用会报错，先用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsConnected</code> 判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">IsConnected(signal, callable)</td><td class="px-4 py-2 border border-slate-200">查询是否已连接，防止重复订阅</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">HasConnections(signal)</td><td class="px-4 py-2 border border-slate-200">该信号上是否有任何订阅者</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable.From</code> 按参数个数与类型区分重载：无参用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable.From(OnTimeout)</code>，两个 int 参数用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable.From&lt;int, int&gt;(OnHealthChanged)</code>，最多支持 6 个泛型参数。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# event（+= / -=）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Connect + Callable.From</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">写法与检查</td><td class="px-4 py-2 border border-slate-200">简洁，签名不匹配编译报错</td><td class="px-4 py-2 border border-slate-200">略长，泛型参数 + 运行时校验</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Lambda 订阅</td><td class="px-4 py-2 border border-slate-200">支持，但无法精确退订同一个 lambda</td><td class="px-4 py-2 border border-slate-200">支持，需要保存 Callable 才能退订</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">特殊能力</td><td class="px-4 py-2 border border-slate-200">不支持 OneShot、动态信号</td><td class="px-4 py-2 border border-slate-200">支持 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ConnectFlags.OneShot</code> 与动态 StringName</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>项目里统一风格——<strong>业务信号用 C# event（+= / -=）</strong>，需要 OneShot、动态信号名或 GDScript 互通时才用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Connect</code>。若选择 Connect，把 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Callable</code> 存进字段，退订时用<strong>同一个字段</strong>——不要现场再 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Callable.From(...)</code> 新建，否则 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">IsConnected</code> 可能判断失败。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">player.HealthChanged += OnHealthChanged</code> 就像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">emitter.on('healthChanged', handler)</code>；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Connect(SignalName.HealthChanged, Callable.From&lt;int, int&gt;(...))</code> 更像原生 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventTarget.addEventListener</code>——底层更通用但更啰嗦。退订同理：<code class="bg-purple-100 px-1 rounded text-xs font-mono">-=</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">removeEventListener</code>，引用不一致就删不掉。
          </p>
        </aside>
      </section>

      <!-- 4. 生命周期 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          订阅与退订的生命周期：_EnterTree / _Ready / _ExitTree
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">「订阅了却忘记退订」是最常见的 bug 来源之一。先看懂节点生命周期函数的顺序，再选订阅时机、配对退订。</p>
        <div class="mb-4">
          <Code language="text" :code="lifecycleOrder" title="📐 节点生命周期与信号的关系" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>_EnterTree()</strong>：节点进入场景树时调用，早于 _Ready。适合订阅外部节点 / Autoload（此时兄弟节点都已在树里，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 能找到）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>_Ready()</strong>：自己和所有子节点都进树后调用（子节点先于父节点）。适合订阅子节点信号、缓存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 引用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>_ExitTree()</strong>：节点离开场景树（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code>、切场景、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveChild</code>）时调用，是<strong>退订的统一位置</strong>。</span></li>
        </ul>
        <p class="text-slate-600 mb-2 leading-relaxed">推荐写法：<strong>在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code> 订阅、在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 退订</strong>，成对出现，一眼能看出是否配平：</p>
        <div class="mb-4">
          <Code language="csharp" :code="lifecycleSubscribeCode" title="EnemyHealthBar.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          若在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里订阅（例如要等子节点就绪），退订仍放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree()</code>，不要放高频函数里反复检查。注意节点可能「离开树后再回来」（对象池复用），此时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree / _Ready</code> 会再次执行，所以订阅代码要幂等或配平。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对策</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">订阅者被 QueueFree 但没退订</td><td class="px-4 py-2 border border-slate-200">发布者常驻时委托仍持有已释放节点的引用，下次发射报 ObjectDisposedException 或幽灵执行</td><td class="px-4 py-2 border border-slate-200">在 _ExitTree 退订</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">_Ready 订阅 + 对象池重进树</td><td class="px-4 py-2 border border-slate-200">_Ready 再次执行导致订阅两次，回调跑两遍</td><td class="px-4 py-2 border border-slate-200">_EnterTree 订阅 + _ExitTree 退订，天然配平</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">用 lambda 订阅后无法退订</td><td class="px-4 py-2 border border-slate-200">每次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">+= () =&gt; ...</code> 都是新委托，<code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code> 删不掉旧的</td><td class="px-4 py-2 border border-slate-200">改用具名方法，或把 lambda 存进字段再退订</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">先发射、后订阅</td><td class="px-4 py-2 border border-slate-200">Player._Ready 早于 HUD._Ready，首次 HealthChanged 没人听见</td><td class="px-4 py-2 border border-slate-200">HUD 订阅后主动读一次初始值</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别迷信「Godot 会自动断开」</strong><br/>
            Godot 原生信号连接在<strong>目标对象被销毁</strong>时会自动清理；但 C# event 的委托若捕获 lambda / 闭包，目标就变成一个普通托管对象，Godot 根本不知道它存在。尤其订阅 <strong>Autoload（常驻节点）</strong>信号时发布者永不销毁，泄漏会持续累积。养成习惯：<strong>只要写了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">+=</code>，就要能写出配对的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-=</code></strong>。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>退订前先判断对象是否有效：<code class="bg-blue-100 px-1 rounded text-xs font-mono">if (GodotObject.IsInstanceValid(_player)) _player.HealthChanged -= OnHealthChanged;</code>。整场景销毁触发 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_ExitTree</code> 时，兄弟节点可能已经释放，直接访问会抛异常，判空能安全跳过。</p>
        </aside>
      </section>

      <!-- 5. 内置信号 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          内置信号速查：Button / Timer / Area2D / AnimationPlayer
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 所有内置节点都带信号，源生成器同样为它们生成了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SignalName</code> 和 C# event。所以订阅内置信号和自定义信号写法完全一致：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">button.Pressed += OnPressed;</code>。最常用的如下：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点 · 信号</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 回调签名</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Button.Pressed</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnPressed()</td><td class="px-4 py-2 border border-slate-200">点击「开始 / 重开」按钮</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Timer.Timeout</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnTimeout()</td><td class="px-4 py-2 border border-slate-200">倒计时、刷怪间隔、无敌帧结束</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Area2D.BodyEntered</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnBodyEntered(Node2D body)</td><td class="px-4 py-2 border border-slate-200">拾取道具、踩陷阱、进入攻击区</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Area2D.BodyExited</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnBodyExited(Node2D body)</td><td class="px-4 py-2 border border-slate-200">离开范围停止扣血 / 关闭提示</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Area2D.AreaEntered</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnAreaEntered(Area2D area)</td><td class="px-4 py-2 border border-slate-200">子弹命中 hurtbox（Area2D 对 Area2D）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AnimationPlayer.AnimationFinished</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnAnimationFinished(StringName animName)</td><td class="px-4 py-2 border border-slate-200">攻击动画结束接连段、死亡动画后销毁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Tween.Finished</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnTweenFinished()</td><td class="px-4 py-2 border border-slate-200">UI 弹出 / 淡出动画完成后清理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Node.TreeExiting</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnTreeExiting()</td><td class="px-4 py-2 border border-slate-200">节点离开场景树前收尾</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">LineEdit.TextSubmitted</td><td class="px-4 py-2 border border-slate-200 font-mono">void OnTextSubmitted(string newText)</td><td class="px-4 py-2 border border-slate-200">玩家输入名字回车确认</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>完整示例：关卡 UI</strong>，把 Button、Timer、AnimationPlayer 三个内置信号串起来，注意各自回调签名：</p>
        <div class="mb-4">
          <Code language="csharp" :code="builtinSignalsCode" title="LevelUi.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">物理区域最常见的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D.BodyEntered</code>，回调参数是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>，进入区域的所有物理体都会触发，所以要自己按类型过滤：</p>
        <div class="mb-4">
          <Code language="csharp" :code="areaSignalCode" title="HealthPickup.cs" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Area2D 信号不触发？</strong><br/>
            依次检查：① <code class="bg-amber-100 px-1 rounded text-xs font-mono">Monitoring</code> 是否为 <code class="bg-amber-100 px-1 rounded text-xs font-mono">true</code>（默认是）；② 双方的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CollisionLayer</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CollisionMask</code> 是否相交；③ 对方是不是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CharacterBody2D / RigidBody2D / StaticBody2D</code>——<code class="bg-amber-100 px-1 rounded text-xs font-mono">BodyEntered</code> 只认 <code class="bg-amber-100 px-1 rounded text-xs font-mono">PhysicsBody2D</code>，如果对方也是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Area2D</code>，应该监听 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AreaEntered</code>。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            内置信号就像 DOM 事件：<code class="bg-purple-100 px-1 rounded text-xs font-mono">button.Pressed +=</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener('click', ...)</code>；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Timer.Timeout</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">setTimeout / setInterval</code> 回调；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Area2D.BodyEntered</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">IntersectionObserver</code> 或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mouseenter</code>。不同的是 Godot 信号在编辑器里也能看见和连线。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Timer.Timeout</code> 类似 Go 里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">time.Ticker</code> 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">C</code> 通道收到时间戳，但 Godot 的 Timer 回调跑在<strong>主线程</strong>，直接改节点状态是安全的；Go 的 goroutine 则要自己处理并发同步。<code class="bg-teal-100 px-1 rounded text-xs font-mono">Button.Pressed</code> 像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 的 Handler：事件来了就调你的回调，只是 Godot 按节点 + 信号名注册。
          </p>
        </aside>
      </section>

      <!-- 6. C# event vs Godot Signal -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          本质区别：C# event 与 Godot Signal 不是一回事
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多 C# 新手会问：「直接写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public event Action&lt;int, int&gt; HealthChanged;</code> 不也能用吗？」能，但那是<strong>纯 C# 事件</strong>，不是 Godot 信号。两者在引擎层面是两套机制，选错了会在「编辑器连线、GDScript 互通、场景序列化」时立刻翻车。
        </p>
        <div class="grid md:grid-cols-2 gap-4 mb-4">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-700 mb-2">纯 C# event</p>
            <div class="mb-2">
              <Code language="csharp" :code="plainEventCode" title="Player.cs（纯 C#）" :hiddenToolbar="true" />
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">只有 C# 代码能用 <code class="bg-slate-100 px-1 rounded font-mono">+=</code> 订阅；Godot 引擎、编辑器、GDScript 完全不知道它的存在。</p>
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-700 mb-2">Godot [Signal]（推荐对外暴露）</p>
            <div class="mb-2">
              <Code language="csharp" :code="godotSignalCode" title="Player.cs（Godot 信号）" :hiddenToolbar="true" />
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">编辑器 Signals 面板可见、可拖线连接；GDScript 能 connect / emit；连接关系可存进 .tscn。</p>
          </div>
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯 C# event</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot [Signal]</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">声明方式</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">event Action&lt;int&gt; X;</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal] public delegate void XEventHandler(int x);</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">编辑器节点面板 / 场景连线</td><td class="px-4 py-2 border border-slate-200">❌ 看不到，无法序列化到 .tscn</td><td class="px-4 py-2 border border-slate-200">✅ 可见、可连线、存入 .tscn</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">GDScript 可订阅 / 发射</td><td class="px-4 py-2 border border-slate-200">❌ 不可见</td><td class="px-4 py-2 border border-slate-200">✅ <code class="bg-slate-100 px-1 rounded text-xs font-mono">health_changed.connect / emit</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">参数类型限制</td><td class="px-4 py-2 border border-slate-200">任意 C# 类型，无限制</td><td class="px-4 py-2 border border-slate-200">必须 Variant 兼容</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">性能</td><td class="px-4 py-2 border border-slate-200">直接委托调用，略快</td><td class="px-4 py-2 border border-slate-200">经 Godot 信号系统 + Variant 封箱，略慢但可忽略</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">自动清理</td><td class="px-4 py-2 border border-slate-200">无，全靠手动 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code></td><td class="px-4 py-2 border border-slate-200">目标节点销毁时引擎自动断开（lambda 闭包除外）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">C# 内订阅体验</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code>，最自然</td><td class="px-4 py-2 border border-slate-200">同样生成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code>，一样自然</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对外暴露给其他节点 / 编辑器 / GDScript 的信号 → 必须用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code></strong>，如 Player 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Died</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>纯 C# 内部回调 / 高频数据流 → 可用普通 C# event 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Action</code></strong>，不经过引擎层，性能更好、可用任意类型。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拿不准就选 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code></strong>：Variant 开销在游戏逻辑信号频率下几乎测不出来，却换来编辑器可视化、跨语言互通和引擎生命周期管理。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：GDScript 看不到 C# 的普通 event</strong><br/>
            团队里若有 GDScript 脚本想订阅 C# 节点事件，用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">public event Action&lt;int&gt; HealthChanged;</code> 会让对方写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">player.health_changed.connect(...)</code> 时报错「Invalid access to property or key 'health_changed'」，编辑器 Signals 面板里也找不到它。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Signal]</code> 命名当成事件名规范：用<strong>过去式</strong>描述已发生的事（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">HealthChanged</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">AnimationFinished</code>），不要用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">OnHealthChanged</code> 当信号名——那是回调方法的前缀。回调统一以 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">On</code> 开头。</p>
        </aside>
      </section>

      <!-- 7. Callable / CallDeferred / ToSignal -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Callable.From、lambda、CallDeferred 与 ToSignal + async
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          信号还有三个高频配套工具：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Callable.From</code> 包 lambda、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CallDeferred</code> 延后一帧调用、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToSignal</code> 把信号变成可 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 的异步等待。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">① Callable.From 与 lambda 订阅</h3>
        <div class="mb-4">
          <Code language="csharp" :code="callableLambdaCode" title="lambda 订阅的两种写法" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：lambda 订阅会「退订不掉」</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">+= () =&gt; DoSomething()</code> 每次执行都会创建一个<strong>新的委托实例</strong>，之后 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-= () =&gt; DoSomething()</code> 是另一个对象，删不掉。若订阅对象生命周期和自己一样长（自身子节点）影响不大；但凡订阅常驻对象（Autoload）或可能重进树的节点，请用具名方法，或把 lambda / Callable 先存进字段。
          </p>
        </aside>
        <h3 class="text-md font-semibold text-slate-700 mb-2">② CallDeferred：把调用推迟到本帧空闲</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">
          在物理碰撞回调（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BodyEntered</code>）或信号回调里立刻 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>、禁用碰撞体、移除节点，容易遇到 <em>Can't change this state while flushing queries</em> 之类的警告或崩溃。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred(nameof(方法名), 参数...)</code> 会把调用排进当前帧末尾的队列，等物理查询结束后再执行。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="callDeferredCode" title="在物理回调中安全修改状态" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred(nameof(ResetHitbox))</code> 延迟调用本类无参方法；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred(nameof(ApplyDamage), amount)</code> 带参数，参数必须 Variant 兼容。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>也可用属性自带的延迟设置，如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred(Area2D.PropertyName.Monitoring, false)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">nameof</code> 拼错编译期就报错，比字符串安全；它只支持本类方法，跨对象可先拿节点再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">node.CallDeferred(...)</code>。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">③ ToSignal + async：把信号当「可等待的事件」</h3>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToSignal(源对象, 信号名)</code> 返回可 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await</code> 的对象：它自动订阅该信号一次，信号触发时让 await 继续往下走。适合写「播完动画再执行下一步」「等 0.25 秒再刷新」等顺序逻辑，避免回调套回调。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="toSignalCode" title="MeleeCombo.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="toSignalSnippets" title="ToSignal 常用片段" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工具</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Callable.From</td><td class="px-4 py-2 border border-slate-200">把方法 / lambda 变成 Godot 可调用的 Callable</td><td class="px-4 py-2 border border-slate-200">lambda 无法退订；需要时存字段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">CallDeferred</td><td class="px-4 py-2 border border-slate-200">推迟到当前帧末尾（物理查询刷新后）</td><td class="px-4 py-2 border border-slate-200">参数必须 Variant 兼容</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ToSignal</td><td class="px-4 py-2 border border-slate-200">把信号变成可 await 的一次性等待</td><td class="px-4 py-2 border border-slate-200">await 期间节点可能被释放，回来先检查 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsInstanceValid(this)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ConnectFlags.OneShot</td><td class="px-4 py-2 border border-slate-200">信号只触发一次就自动断开</td><td class="px-4 py-2 border border-slate-200">只能通过 Connect，不能用 event +=</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">async void</code> 方法（如覆写的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Ready</code>）里抛出的异常不会被调用方捕获，只在 Godot 日志输出。需要错误处理时改写成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">async Task</code> 由普通方法调用并 <code class="bg-blue-100 px-1 rounded text-xs font-mono">try/catch</code> 包住，或至少在关键步骤后检查节点有效性。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">CallDeferred</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">queueMicrotask</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">setTimeout(fn, 0)</code> 的「下一轮事件循环再处理」；<code class="bg-purple-100 px-1 rounded text-xs font-mono">await ToSignal(timer, Timer.SignalName.Timeout)</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">await new Promise(resolve =&gt; setTimeout(resolve, ms))</code>——把事件回调「Promise 化」后就能用 async/await 顺写流程。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">await ToSignal(...)</code> 类似 Go 从 channel 里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">&lt;-ch</code> 阻塞等待一个事件到达后继续执行；区别是 C# 的 await 不阻塞线程（协程式挂起），由 Godot 主循环驱动恢复，而 Go 的 channel 阻塞会挂起 goroutine 由调度器切换。
          </p>
        </aside>
      </section>

      <!-- 8. EventBus Autoload -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          全局 EventBus：Autoload + 静态 Instance 模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          节点之间的信号需要「发布者引用」：HUD 得先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetNode&lt;Player&gt;(...)</code> 才能订阅。若两个节点隔着好几层、甚至不在同一场景（敌人和计分器分属不同场景），找一个共享的<strong>全局事件中心</strong>更清晰——这就是 EventBus。
        </p>
        <p class="text-slate-600 mb-2 leading-relaxed">标准做法：写一个只包含信号的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Node</code> 脚本，注册为 <strong>Autoload（全局单例）</strong>，再用静态 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Instance</code> 属性方便 C# 访问：</p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600">新建脚本 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">res://autoload/EventBus.cs</code>，<strong>类名必须与文件名一致</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public partial class EventBus : Node</code>。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600">菜单 <strong>项目 → 项目设置 → 全局 → 自动加载（Autoload）</strong>，路径选 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">res://autoload/EventBus.cs</code>，节点名填 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventBus</code>，勾选「启用」。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600">构建一次 C# 工程，让 Autoload 里的脚本被识别；运行时它位于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/root/EventBus</code>，先于主场景进入树。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600">其他脚本用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventBus.Instance</code> 订阅或发射；订阅者在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_ExitTree</code> 退订。</span></li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="eventBusCode" title="res://autoload/EventBus.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">使用三件套（订阅、退订、发射），以及按路径取单例的备用方式：</p>
        <div class="mb-4">
          <Code language="csharp" :code="eventBusUsageCode" title="EventBus 使用示例" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">EventBus 用的是标准 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code>，GDScript 也能直接订阅同一个总线（信号名自动转 snake_case）：</p>
        <div class="mb-4">
          <Code language="text" :code="eventBusGdscriptCode" title="res://ui/hud.gd（GDScript 订阅 C# EventBus）" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Instance 赋值 / 清空时机</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_EnterTree()</code> 赋值（Autoload 最先入树，任何节点 _Ready / _EnterTree 都能安全访问）；<code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree()</code> 中 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if (Instance == this) Instance = null;</code> 防悬空引用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">只放信号，不放业务</td><td class="px-4 py-2 border border-slate-200">总线只做事件转发，不要把分数、状态等数据塞进去，避免变成难追踪的全局变量仓库</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">信号要少而精</td><td class="px-4 py-2 border border-slate-200">按业务域命名（<code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyDied / ScoreChanged / GameOver</code>）；同场景强相关节点之间直接订阅更直观</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">订阅者必须退订</td><td class="px-4 py-2 border border-slate-200">总线常驻不销毁，<code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code> 若不在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code> 里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code>，节点销毁后回调仍会被调用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调试技巧</td><td class="px-4 py-2 border border-slate-200">发射时在 EventBus 里打一条 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.Print</code>（可仅调试构建开启），事件流向一目了然</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：EventBus.Instance 为 null 的两种典型原因</strong><br/>
            ① 忘了在「项目设置 → 全局 → 自动加载」里注册脚本；② Autoload 节点名 / 路径拼错，或没在运行前构建 C# 工程。若访问时出现 <em>ObjectDisposedException</em>，多半是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_ExitTree</code> 没清空 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Instance</code>，或静态引用跨越了重载场景。访问前加保护：<code class="bg-amber-100 px-1 rounded text-xs font-mono">if (EventBus.Instance == null) return;</code>。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            EventBus 就像公司里的<strong>公告栏</strong>：各部门（敌人、玩家、UI）不用互相认识，有事往公告栏贴通知（EmitSignal），想知道的同事自己去看（订阅）。公告栏由公司（Autoload）统一管理、一直挂着；但如果某位同事离职（节点销毁）还在订阅名单上，前台每次贴通知都还会去通知他——所以离职前必须「取消订阅」。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            EventBus 对应后端里的<strong>进程内事件分发器</strong>（in-process event bus / domain event bus）：单例持有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[EventType][]Handler</code>，发布时遍历调用。常见坑也一致：<strong>必须显式注销 handler</strong>，否则内存泄漏 + 收到不该收到的事件；事件用于解耦「已经发生的事实」，不适合替代同步函数调用（别拿它做请求-响应）。
          </p>
        </aside>
      </section>

      <!-- 9. 完整示例 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          完整实战：Player 掉血 → HUD 更新 → EventBus 广播得分
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面知识点串成一个能跑的小场景：<strong>Player（局部信号）</strong>血量变化时 HUD 刷新；<strong>Enemy（全局广播）</strong>死亡时通过 EventBus 通知 GameManager；GameManager 累加分数后再广播给 HUD；Player 死亡时 GameManager 广播 GameOver。注意区分哪些走局部订阅、哪些走全局总线。
        </p>
        <div class="mb-4">
          <Code language="text" :code="completeSceneTree" title="📁 main.tscn 场景结构" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>第 1 步：EventBus.cs</strong>——与第 8 节相同，只需在 EventBus 类中补上一行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal] public delegate void GameOverEventHandler(int finalScore);</code>（其余 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ScoreChanged / EnemyDied</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance</code> 维护代码照旧）。
        </p>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>第 2 步：Player.cs</strong>——只对外发出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Died</code>，不碰 HUD、不碰分数：</p>
        <div class="mb-4">
          <Code language="csharp" :code="fullPlayerCode" title="Player.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>第 3 步：Enemy.cs</strong>——死亡时只做一件事：通过 EventBus 广播「我死了 + 类型 + 位置」，然后销毁自己：</p>
        <div class="mb-4">
          <Code language="csharp" :code="fullEnemyCode" title="Enemy.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>第 4 步：GameManager.cs</strong>——监听全局敌人死亡事件负责计分，监听玩家死亡广播 GameOver：</p>
        <div class="mb-4">
          <Code language="csharp" :code="fullGameManagerCode" title="GameManager.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>第 5 步：Hud.cs</strong>——同时订阅 Player 局部信号与 EventBus 全局信号，并在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 主动同步初始血量，避免错过 Player 的首次发射：</p>
        <div class="mb-4">
          <Code language="csharp" :code="fullHudCode" title="Hud.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行场景，依次触发「敌人碰到玩家（扣 25 血、敌人死亡）」「玩家再被扣 50 血」「玩家再被扣 25 血」，控制台输出：</p>
        <div class="mb-4">
          <Code language="text" :code="completeOutput" title="📟 控制台输出" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">把整个调用链再走一遍，确认事件流向：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>Enemy 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BodyEntered</code> 触发 → 调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">player.TakeDamage(25)</code>。</li>
          <li>Player 更新血量 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal(SignalName.HealthChanged, 75, 100)</code> → HUD 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnHealthChanged</code> 被同步调用，更新 Label。</li>
          <li>Enemy 调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Die()</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventBus.Instance.EmitSignal(EnemyDied, "Slime", pos)</code>。</li>
          <li>GameManager 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnEnemyDied</code> 收到通知，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_score += 10</code> → 发射 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ScoreChanged(10)</code> → HUD 更新得分。</li>
          <li>Player 血量归零 → 发射 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Died</code> → GameManager 广播 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameOver(score)</code> → HUD 显示结算。全程没有一处硬编码的节点路径调用。</li>
        </ol>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：局部优先，全局兜底。</strong>同场景、能直接拿到引用的节点（Player ↔ HUD）用<strong>局部信号</strong>，关系一看就懂、不影响全局；跨场景、发布者不固定（任意敌人死亡、任意道具拾取）才走 <strong>EventBus</strong>。不要图省事把所有信号都扔进 EventBus——那样调试时很难定位「谁发的、谁在听」。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本例中 GameManager 在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_ExitTree</code> 同时退订了 EventBus 和 Player 两处信号。若在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Ready</code> 里写了新的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">+=</code>，记得回 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_ExitTree</code> 补一行对应 <code class="bg-blue-100 px-1 rounded text-xs font-mono">-=</code>；搜索 <code class="bg-blue-100 px-1 rounded text-xs font-mono">+=</code> 可以作为检查是否配平的清单。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">信号相关的报错往往不是「语法错」，而是「没反应」「触发两次」「释放后还在回调」。按现象对照下表逐条排查：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 报错</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决办法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">delegate name must end with 'EventHandler'（GD0003 类）</td><td class="px-4 py-2 border border-slate-200">委托名没以 <code class="bg-slate-100 px-1 rounded text-xs font-mono">EventHandler</code> 结尾，源生成器无法识别</td><td class="px-4 py-2 border border-slate-200">改成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public delegate void XxxEventHandler(...)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">找不到 SignalName / 生成的 event</td><td class="px-4 py-2 border border-slate-200">类没写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code>，或委托不是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public</code></td><td class="px-4 py-2 border border-slate-200">类改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public partial class Player : CharacterBody2D</code>，委托写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public delegate void</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">参数类型必须与 Variant 兼容</td><td class="px-4 py-2 border border-slate-200">信号参数用了普通 C# 类 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">decimal</code> / 可空值类型</td><td class="px-4 py-2 border border-slate-200">换基础类型或 Godot 内置类型，或继承 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource / RefCounted</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">信号发出去了，回调没执行</td><td class="px-4 py-2 border border-slate-200">没订阅；订阅晚于发射（_Ready 顺序）；对象已释放；发射参数个数不对</td><td class="px-4 py-2 border border-slate-200">回调里加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.Print</code> 定位；订阅后主动读初始值；核对信号名与参数个数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">回调执行了两次</td><td class="px-4 py-2 border border-slate-200">重复订阅：_Ready 多次执行（对象池重进树），或订阅退订不配对</td><td class="px-4 py-2 border border-slate-200">_EnterTree 订阅 + _ExitTree 退订；Connect 前先用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsConnected</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">ObjectDisposedException / 已释放节点仍在收到回调</td><td class="px-4 py-2 border border-slate-200">订阅方被 QueueFree 后没退订；发布者是 Autoload</td><td class="px-4 py-2 border border-slate-200">在 _ExitTree 里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code>；退订前用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GodotObject.IsInstanceValid</code> 判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">lambda 订阅后退订无效</td><td class="px-4 py-2 border border-slate-200">每次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code> 都是新委托，<code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code> 时构造的是另一个</td><td class="px-4 py-2 border border-slate-200">改成具名方法，或把 lambda / Callable 存入字段再退订</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Can't change this state while flushing queries</td><td class="px-4 py-2 border border-slate-200">在 BodyEntered 等物理回调里直接改碰撞 / Monitoring / 移除节点</td><td class="px-4 py-2 border border-slate-200">改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">CallDeferred(nameof(...))</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">EventBus.Instance 为 null</td><td class="px-4 py-2 border border-slate-200">没注册 Autoload；节点名不一致；C# 工程没构建；已在 _ExitTree 清空</td><td class="px-4 py-2 border border-slate-200">检查 Autoload 列表与节点名，确认在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_EnterTree</code> 中赋值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">GDScript 找不到信号 / 编辑器看不到</td><td class="px-4 py-2 border border-slate-200">用了普通 C# event 而不是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code></td><td class="px-4 py-2 border border-slate-200">改成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal] public delegate void ...EventHandler</code>；GDScript 用 snake_case</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">await ToSignal 后访问节点崩溃</td><td class="px-4 py-2 border border-slate-200">等待期间节点已被释放（切场景 / QueueFree），恢复执行时访问已销毁对象</td><td class="px-4 py-2 border border-slate-200">await 后先检查 <code class="bg-slate-100 px-1 rounded text-xs font-mono">if (!IsInstanceValid(this)) return;</code></td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：发射参数必须「数量和类型都对上」</strong><br/>
            信号声明了两个 int 参数，<code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal(SignalName.HealthChanged, 75, 100)</code> 就必须传两个；多传、少传、把 string 传给 int 都可能<strong>编译能过但运行时出错或参数错位</strong>（<code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal</code> 接收的是变长 Variant 参数）。建议在信号回调第一行打印参数做一次冒烟验证。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查「信号没触发」的万能三步：① 在发射处 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GD.Print</code> 确认真的发出了；② 在订阅处打印「已订阅」确认订阅代码执行了；③ 在回调第一行打印确认回调被调用。三步一打，问题必然暴露在某个环节。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：订阅与退订写在同一屏内。</strong>把 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_EnterTree / _ExitTree</code>（或 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready / _ExitTree</code>）相邻放置，每个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">+=</code> 紧跟着在下面写对应的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">-=</code>；复杂项目可用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Callable</code> 字段统一管理，但本阶段坚持「成对出现」就能消灭 90% 的信号 bug。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>信号 = 发布 / 订阅</strong>：发出者只 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code>，不关心谁在听，节点因此解耦。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自定义信号</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal] + public delegate void XxxEventHandler(...)</code>，类必须 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>，参数必须 Variant 兼容；源生成器产出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalName.Xxx</code> 与同名 C# event。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两种订阅</strong>：优先 C# event 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">+= / -=</code>；需要 OneShot、动态信号名或 GDScript 互通时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Connect(SignalName.Xxx, Callable.From(...))</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Disconnect</code>，并用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsConnected</code> 防重连。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生命周期配平</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>（或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>）订阅，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 退订；注意 lambda 无法退订、初值可能早于订阅，订阅后主动同步一次初始状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内置信号</strong>直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Button.Pressed +=</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Timer.Timeout +=</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D.BodyEntered +=</code>（参数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer.AnimationFinished +=</code>（参数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StringName</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>纯 C# event ≠ Godot Signal</strong>：只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 对编辑器、GDScript 和场景序列化可见；需要跨语言或编辑器连线必须用它。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个配套工具</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code> 推迟到帧末避开物理查询期；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await ToSignal(node, SignalName.Timeout)</code> 把信号变成顺序流程，await 后检查节点有效性。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>EventBus Autoload</strong>：只放少量全局信号，静态 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance</code> 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code> 赋值、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 清空；订阅者离树务必退订；<strong>局部信号优先，全局总线兜底</strong>。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          信号是 Godot 节点通信的「普通话」。下一节我们学习 <strong>Resource、场景实例化与输入</strong>：如何把敌人、子弹、道具做成可复用的场景（PackedScene），用自定义 Resource 存储配置数据，并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Input</code> 管理键盘 / 手柄输入。
        </p>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-2-godot-node-script'" text="← 上一节：C# 节点脚本基础" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-4-godot-resources-input'" text="下一节：Resource、场景实例化与输入 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要信号" },
  { id: "sec-2", name: "声明与发射" },
  { id: "sec-3", name: "两种订阅方式" },
  { id: "sec-4", name: "订阅与退订生命周期" },
  { id: "sec-5", name: "内置信号速查" },
  { id: "sec-6", name: "C# event vs Godot Signal" },
  { id: "sec-7", name: "Callable / CallDeferred / ToSignal" },
  { id: "sec-8", name: "全局 EventBus" },
  { id: "sec-9", name: "完整实战示例" },
  { id: "sec-10", name: "常见错误与排查" },
  { id: "sec-11", name: "小结" },
]

// 第 2 节：声明规则拆解
const signalRuleTree = `[Signal] public delegate void HealthChangedEventHandler(int current, int max);
        │                                    │
        │                                    └─ 去掉 EventHandler 后缀 = 信号名 "HealthChanged"
        └─ 源生成器自动生成：
             • SignalName.HealthChanged      (StringName 常量)
             • event HealthChanged           (C# event，可直接 += / -=)
             • 编辑器 Signals 面板条目       HealthChanged(int current, int max)
             • GDScript 侧信号名             health_changed（自动转 snake_case）`

// 第 2 节：Player 最小示例
const signalDeclCode = `using Godot;

public partial class Player : CharacterBody2D
{
    // ① 声明信号：委托名必须以 EventHandler 结尾
    [Signal] public delegate void HealthChangedEventHandler(int current, int max);
    [Signal] public delegate void DiedEventHandler();

    [Export] public int MaxHealth { get; set; } = 100;
    public int Health { get; private set; }

    public override void _Ready()
    {
        Health = MaxHealth;
        // ② 发射信号：第一个参数是生成的 SignalName 常量，后面按顺序传参
        EmitSignal(SignalName.HealthChanged, Health, MaxHealth);
    }

    public void TakeDamage(int amount)
    {
        if (Health <= 0) return;
        Health = Mathf.Max(Health - amount, 0);
        EmitSignal(SignalName.HealthChanged, Health, MaxHealth);
        if (Health == 0) EmitSignal(SignalName.Died);
    }
}`

// 第 2 节：发射方式对照
const emitVariantsCode = `// 写法 A：逐个传参（推荐，最直观）
EmitSignal(SignalName.HealthChanged, Health, MaxHealth);

// 写法 B：显式传 Variant[] 数组（参数很多或动态拼装时用）
EmitSignal(SignalName.HealthChanged, new Variant[] { Health, MaxHealth });

// 无参信号：只传信号名
EmitSignal(SignalName.Died);

// 用字符串旧写法（不推荐，拼错只能运行时才发现）
EmitSignal("HealthChanged", Health, MaxHealth);`

// 第 3 节：方式一 C# event
const eventSubscribeCode = `using Godot;

public partial class HealthBar : ProgressBar
{
    private Player _player;

    public override void _EnterTree()
    {
        // 兄弟节点此刻都已在场景树中，可以拿到 Player 引用
        _player = GetNode<Player>("../Player");
        _player.HealthChanged += OnHealthChanged;   // 订阅（C# event）
    }

    public override void _ExitTree()
    {
        // 成对退订，避免节点销毁后被回调
        if (GodotObject.IsInstanceValid(_player))
            _player.HealthChanged -= OnHealthChanged;
    }

    // 签名必须与 [Signal] 声明完全一致：(int current, int max)
    private void OnHealthChanged(int current, int max)
    {
        MaxValue = max;
        Value = current;
    }
}`

// 第 3 节：方式二 Connect
const connectSubscribeCode = `using Godot;

public partial class HealthBarConnect : ProgressBar
{
    private Player _player;
    private Callable _healthCallable;   // 存成字段，退订时复用同一个实例

    public override void _Ready()
    {
        _player = GetNode<Player>("../Player");
        // 把 C# 方法包装成 Callable：泛型参数要和方法签名一致
        _healthCallable = Callable.From<int, int>(OnHealthChanged);
        Error err = _player.Connect(Player.SignalName.HealthChanged, _healthCallable);
        GD.Print(err);   // 输出: 0（Error.Ok）

        // 只触发一次的连接（只能走 Connect，不能用 event +=）
        // _player.Connect(Player.SignalName.Died, _onDiedCallable,
        //     (uint)GodotObject.ConnectFlags.OneShot);
    }

    public override void _ExitTree()
    {
        if (GodotObject.IsInstanceValid(_player)
            && _player.IsConnected(Player.SignalName.HealthChanged, _healthCallable))
        {
            _player.Disconnect(Player.SignalName.HealthChanged, _healthCallable);
        }
    }

    private void OnHealthChanged(int current, int max)
    {
        MaxValue = max;
        Value = current;
    }
}`

// 第 4 节：生命周期顺序
const lifecycleOrder = `节点进入场景：
  1. _EnterTree()        ← 入树，适合建立对外部节点的订阅（GetNode 可找到兄弟节点）
  2. 子节点依次 _EnterTree / _Ready
  3. _Ready()            ← 子树全部就绪，适合订阅子节点信号、缓存节点引用
  --- 运行期间 ---
  4. 发射信号 EmitSignal → 同步调用所有订阅者的回调
  --- 节点离开场景 ---
  5. _ExitTree()         ← 退订统一放这里（-= 或 Disconnect）
  6. 节点从场景树移除（可能被释放，也可能进对象池等待复用）`

// 第 4 节：生命周期订阅示例
const lifecycleSubscribeCode = `using Godot;

public partial class EnemyHealthBar : ProgressBar
{
    private Enemy _enemy;

    public override void _EnterTree()
    {
        _enemy = GetNode<Enemy>("../Enemy");
        _enemy.HealthChanged += OnHealthChanged;   // 订阅，和 _ExitTree 成对出现
    }

    public override void _ExitTree()
    {
        // 对象池复用重进树时会重新 _EnterTree，这里删干净才不会被订阅两次
        if (GodotObject.IsInstanceValid(_enemy))
            _enemy.HealthChanged -= OnHealthChanged;
    }

    private void OnHealthChanged(int current, int max)
    {
        MaxValue = max;
        Value = current;
    }
}`

// 第 5 节：内置信号综合示例
const builtinSignalsCode = `using Godot;

public partial class LevelUi : Control
{
    private Button _restartButton;
    private Timer _countdown;
    private AnimationPlayer _introAnim;

    public override void _Ready()
    {
        _restartButton = GetNode<Button>("%RestartButton");
        _countdown = GetNode<Timer>("Countdown");
        _introAnim = GetNode<AnimationPlayer>("%IntroAnimation");

        // 内置信号在 C# 里同样是生成好的 event，直接 +=
        _restartButton.Pressed += OnRestartPressed;
        _countdown.Timeout += OnCountdownTimeout;
        _introAnim.AnimationFinished += OnAnimationFinished;
    }

    public override void _ExitTree()
    {
        if (GodotObject.IsInstanceValid(_restartButton))
            _restartButton.Pressed -= OnRestartPressed;
        if (GodotObject.IsInstanceValid(_countdown))
            _countdown.Timeout -= OnCountdownTimeout;
        if (GodotObject.IsInstanceValid(_introAnim))
            _introAnim.AnimationFinished -= OnAnimationFinished;
    }

    private void OnRestartPressed() => CallDeferred(nameof(ReloadScene));

    private void ReloadScene() => GetTree().ReloadCurrentScene();

    private void OnCountdownTimeout()
    {
        GD.Print("倒计时结束！");
        _countdown.Stop();
    }

    private void OnAnimationFinished(StringName animName)
    {
        // 参数是 StringName，不是 string
        if (animName == "intro") _restartButton.Show();
    }
}`

// 第 5 节：Area2D 示例
const areaSignalCode = `using Godot;

public partial class HealthPickup : Area2D
{
    [Export] public int HealAmount { get; set; } = 20;

    public override void _Ready()
    {
        BodyEntered += OnBodyEntered;   // 回调参数类型固定是 Node2D
    }

    public override void _ExitTree()
    {
        BodyEntered -= OnBodyEntered;
    }

    private void OnBodyEntered(Node2D body)
    {
        // 进入区域的可能是玩家、敌人、箱子……用模式匹配只处理 Player
        if (body is not Player player) return;

        player.Heal(HealAmount);
        GD.Print("玩家拾取了医疗包");

        // 在物理回调里改区域状态，稳妥做法是延迟到帧末
        SetDeferred(Area2D.PropertyName.Monitoring, false);
        QueueFree();
    }
}`

// 第 6 节：纯 C# event
const plainEventCode = `using Godot;
using System;

public partial class Player : CharacterBody2D
{
    // 纯 C# 事件：Godot 引擎完全不知道它
    public event Action<int, int> HealthChanged;

    private int _health = 100;
    public void TakeDamage(int amount)
    {
        _health = Math.Max(0, _health - amount);
        HealthChanged?.Invoke(_health, 100); // 直接调用委托
    }
}`

// 第 6 节：Godot 信号
const godotSignalCode = `using Godot;

public partial class Player : CharacterBody2D
{
    // Godot 信号：编辑器可见、GDScript 可订阅、可存进 .tscn
    [Signal] public delegate void HealthChangedEventHandler(int current, int max);

    private int _health = 100;
    public void TakeDamage(int amount)
    {
        _health = Mathf.Max(0, _health - amount);
        EmitSignal(SignalName.HealthChanged, _health, 100);
    }
}`

// 第 7 节：lambda 订阅
const callableLambdaCode = `// 方式 A：C# event + lambda（写法短，但无法退订）
button.Pressed += () => GD.Print("点击了");
player.HealthChanged += (current, max) => UpdateBar(current, max);

// 方式 B：Connect + lambda 包成 Callable（需要退订时保存为字段）
private Callable _onPressed;

public override void _Ready()
{
    _onPressed = Callable.From(() => GD.Print("点击了"));
    button.Connect(Button.SignalName.Pressed, _onPressed);
}

public override void _ExitTree()
{
    if (GodotObject.IsInstanceValid(button)
        && button.IsConnected(Button.SignalName.Pressed, _onPressed))
    {
        button.Disconnect(Button.SignalName.Pressed, _onPressed);
    }
}`

// 第 7 节：CallDeferred
const callDeferredCode = `using Godot;

public partial class Projectile : Area2D
{
    [Export] public int Damage { get; set; } = 10;

    public override void _Ready() => BodyEntered += OnBodyEntered;

    public override void _ExitTree() => BodyEntered -= OnBodyEntered;

    private void OnBodyEntered(Node2D body)
    {
        // 此刻还在物理查询刷新期内，不要直接改碰撞状态或移除节点
        // 把「结算伤害 + 销毁子弹」推迟到本帧末尾执行
        CallDeferred(nameof(ResolveHit), body);
    }

    private void ResolveHit(Node2D body)
    {
        if (!GodotObject.IsInstanceValid(body)) return;
        if (body is Player player) player.TakeDamage(Damage);
        QueueFree();
    }
}`

// 第 7 节：ToSignal 完整示例
const toSignalCode = `using Godot;

public partial class MeleeCombo : Node2D
{
    private AnimationPlayer _anim;

    public override void _Ready() => _anim = GetNode<AnimationPlayer>("AnimationPlayer");

    // 用 async void 写流程很常见，注意异常不会抛给调用方
    public async void StartCombo()
    {
        // 播放第一段攻击动画，await 等它播完
        _anim.Play("attack_1");
        await ToSignal(_anim, AnimationPlayer.SignalName.AnimationFinished);
        GD.Print("第一段动画完成");

        // 等 0.25 秒（用 SceneTreeTimer，不需要场景里放 Timer 节点）
        await ToSignal(GetTree().CreateTimer(0.25), SceneTreeTimer.SignalName.Timeout);

        // await 期间节点可能已被销毁（玩家死亡 / 切场景），回来先检查
        if (!IsInstanceValid(this) || !IsInsideTree()) return;

        GD.Print("第二段动画开始");
        _anim.Play("attack_2");
        await ToSignal(_anim, AnimationPlayer.SignalName.AnimationFinished);
        GD.Print("连段结束");
    }
}`

// 第 7 节：ToSignal 片段
const toSignalSnippets = `// 1. 等 Timer 节点超时一次
await ToSignal(timer, Timer.SignalName.Timeout);

// 2. 等 SceneTreeTimer 到点（不需要场景里有 Timer 节点）
await ToSignal(GetTree().CreateTimer(1.0), SceneTreeTimer.SignalName.Timeout);

// 3. 等自定义信号（在节点自己身上）
await ToSignal(player, Player.SignalName.Died);

// 4. 取出信号参数（返回 Variant[]）
Variant[] args = await ToSignal(animPlayer, AnimationPlayer.SignalName.AnimationFinished);
StringName animName = args[0].AsStringName();`

// 第 8 节：EventBus 完整实现
const eventBusCode = `// res://autoload/EventBus.cs
// 项目设置 → 全局 → 自动加载中注册，节点名填 EventBus
using Godot;

public partial class EventBus : Node
{
    public static EventBus Instance { get; private set; }

    // 全局广播信号：只放跨场景、多订阅者关心的事件
    [Signal] public delegate void ScoreChangedEventHandler(int totalScore);
    [Signal] public delegate void EnemyDiedEventHandler(string enemyType, Vector2 position);
    [Signal] public delegate void GameOverEventHandler(int finalScore);

    public override void _EnterTree()
    {
        // Autoload 最先进入场景树，此处暴露单例引用
        Instance = this;
    }

    public override void _ExitTree()
    {
        // 清空静态引用，避免场景重载 / 退出后留下悬空对象
        if (Instance == this) Instance = null;
    }
}`

// 第 8 节：EventBus 使用
const eventBusUsageCode = `// —— 订阅方（比如 Hud.cs）——
public override void _Ready()
{
    EventBus.Instance.ScoreChanged += OnScoreChanged;
}

public override void _ExitTree()
{
    if (EventBus.Instance != null)
        EventBus.Instance.ScoreChanged -= OnScoreChanged;
}

private void OnScoreChanged(int totalScore) => GD.Print($"总分: {totalScore}");

// —— 发射方（比如 Enemy.cs / GameManager.cs）——
if (EventBus.Instance == null) return;   // 防御性检查
EventBus.Instance.EmitSignal(EventBus.SignalName.EnemyDied, "Slime", GlobalPosition);

// —— 备用：不通过静态 Instance，直接按路径取 ——
var bus = GetNode<EventBus>("/root/EventBus");
bus.ScoreChanged += OnScoreChanged;`

// 第 8 节：GDScript 订阅
const eventBusGdscriptCode = `# res://ui/hud.gd —— GDScript 订阅同一个 C# EventBus
extends CanvasLayer

@onready var score_label: Label = $%ScoreLabel

func _ready() -> void:
    # C# 的 ScoreChanged 在 GDScript 中自动变成 snake_case: score_changed
    EventBus.score_changed.connect(_on_score_changed)

func _exit_tree() -> void:
    if EventBus.score_changed.is_connected(_on_score_changed):
        EventBus.score_changed.disconnect(_on_score_changed)

func _on_score_changed(total_score: int) -> void:
    score_label.text = "SCORE %d" % total_score`

// 第 9 节：场景树
const completeSceneTree = `Main (Node2D)                      ← main.tscn 根节点
├── Player (CharacterBody2D)       ← Player.cs（局部信号：HealthChanged / Died）
├── Enemy (Area2D)                 ← Enemy.cs（死亡时广播 EventBus.EnemyDied）
├── GameManager (Node)             ← GameManager.cs（计分，广播 ScoreChanged / GameOver）
└── HUD (CanvasLayer)              ← Hud.cs（订阅 Player 局部信号 + EventBus 全局信号）
    ├── %HealthLabel (Label)
    └── %ScoreLabel (Label)

/root/EventBus (Node, Autoload)    ← res://autoload/EventBus.cs（全局信号总线）`

// 第 9 节：Player.cs
const fullPlayerCode = `using Godot;

public partial class Player : CharacterBody2D
{
    [Signal] public delegate void HealthChangedEventHandler(int current, int max);
    [Signal] public delegate void DiedEventHandler();

    [Export] public int MaxHealth { get; set; } = 100;
    public int Health { get; private set; }

    public override void _Ready()
    {
        Health = MaxHealth;
        // 注意：此时 HUD 可能还没 _Ready 订阅，所以 HUD 那边要主动同步初始值
    }

    public void TakeDamage(int amount)
    {
        if (Health <= 0) return;

        Health = Mathf.Max(Health - amount, 0);
        GD.Print($"[Player 受到 {amount} 伤害]");

        // 局部信号：同场景的 HUD / GameManager 直接订阅
        EmitSignal(SignalName.HealthChanged, Health, MaxHealth);

        if (Health == 0) EmitSignal(SignalName.Died);
    }

    public void Heal(int amount)
    {
        if (Health <= 0) return;
        Health = Mathf.Min(Health + amount, MaxHealth);
        EmitSignal(SignalName.HealthChanged, Health, MaxHealth);
    }
}`

// 第 9 节：Enemy.cs
const fullEnemyCode = `using Godot;

public partial class Enemy : Area2D
{
    [Export] public string EnemyType { get; set; } = "Slime";
    private bool _isDead;

    public override void _Ready() => BodyEntered += OnBodyEntered;

    public override void _ExitTree() => BodyEntered -= OnBodyEntered;

    private void OnBodyEntered(Node2D body)
    {
        if (_isDead || body is not Player player) return;

        // 撞到玩家：玩家扣血，敌人死亡
        player.TakeDamage(25);
        Die();
    }

    public void Die()
    {
        if (_isDead) return;
        _isDead = true;

        // 全局广播：任意关心「敌人死亡」的系统（计分、成就、刷怪器）都能收到
        EventBus.Instance.EmitSignal(
            EventBus.SignalName.EnemyDied, EnemyType, GlobalPosition);

        QueueFree();
    }
}`

// 第 9 节：GameManager.cs
const fullGameManagerCode = `using Godot;

public partial class GameManager : Node
{
    private Player _player;
    private int _score;

    public override void _Ready()
    {
        _player = GetNode<Player>("../Player");

        // 订阅全局事件：敌人死亡 → 计分
        EventBus.Instance.EnemyDied += OnEnemyDied;
        // 订阅局部事件：玩家死亡 → 广播 GameOver
        _player.Died += OnPlayerDied;
    }

    public override void _ExitTree()
    {
        if (EventBus.Instance != null)
            EventBus.Instance.EnemyDied -= OnEnemyDied;
        if (GodotObject.IsInstanceValid(_player))
            _player.Died -= OnPlayerDied;
    }

    private void OnEnemyDied(string enemyType, Vector2 position)
    {
        _score += enemyType == "Boss" ? 100 : 10;
        GD.Print($"敌人 {enemyType} 在 {position} 死亡，当前得分 {_score}");

        // 计分结果再通过 EventBus 广播给 HUD / 存档系统等
        EventBus.Instance.EmitSignal(EventBus.SignalName.ScoreChanged, _score);
    }

    private void OnPlayerDied()
    {
        EventBus.Instance.EmitSignal(EventBus.SignalName.GameOver, _score);
    }
}`

// 第 9 节：Hud.cs
const fullHudCode = `using Godot;

public partial class Hud : CanvasLayer
{
    private Label _healthLabel;
    private Label _scoreLabel;
    private Player _player;

    public override void _Ready()
    {
        _healthLabel = GetNode<Label>("%HealthLabel");
        _scoreLabel = GetNode<Label>("%ScoreLabel");
        _player = GetNode<Player>("../Player");

        // 局部信号：来自 Player
        _player.HealthChanged += OnHealthChanged;
        _player.Died += OnPlayerDied;

        // 全局信号：来自 EventBus
        EventBus.Instance.ScoreChanged += OnScoreChanged;
        EventBus.Instance.GameOver += OnGameOver;

        // 关键：HUD 的 _Ready 晚于 Player._Ready，可能错过首次发射，主动同步一次初始状态
        OnHealthChanged(_player.Health, _player.MaxHealth);
        OnScoreChanged(0);
    }

    public override void _ExitTree()
    {
        if (GodotObject.IsInstanceValid(_player))
        {
            _player.HealthChanged -= OnHealthChanged;
            _player.Died -= OnPlayerDied;
        }
        if (EventBus.Instance != null)
        {
            EventBus.Instance.ScoreChanged -= OnScoreChanged;
            EventBus.Instance.GameOver -= OnGameOver;
        }
    }

    private void OnHealthChanged(int current, int max)
    {
        _healthLabel.Text = $"HP {current}/{max}";
        GD.Print($"HUD 更新血量: {current}/{max}");
    }

    private void OnPlayerDied()
    {
        _healthLabel.Text = "YOU DIED";
        GD.Print("HUD: 游戏结束");
    }

    private void OnScoreChanged(int totalScore)
    {
        _scoreLabel.Text = $"SCORE {totalScore}";
        GD.Print($"HUD 更新得分: {totalScore}");
    }

    private void OnGameOver(int finalScore)
    {
        _scoreLabel.Text = $"GAME OVER · SCORE {finalScore}";
        GD.Print($"HUD 显示结算: 最终得分 {finalScore}");
    }
}`

// 第 9 节：预期输出
const completeOutput = `[Player 受到 25 伤害]
HUD 更新血量: 75/100
敌人 Slime 在 (320, 180) 死亡，当前得分 10
HUD 更新得分: 10
[Player 受到 50 伤害]
HUD 更新血量: 25/100
[Player 受到 25 伤害]
HUD 更新血量: 0/100
HUD: 游戏结束
HUD 显示结算: 最终得分 10`
</script>

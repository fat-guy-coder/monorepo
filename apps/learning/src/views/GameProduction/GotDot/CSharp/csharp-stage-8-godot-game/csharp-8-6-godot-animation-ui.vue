<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">动画与 UI：Tween、AnimationPlayer、HUD 与场景切换</h1>
          <p class="text-sm text-slate-500 mt-1">用 C# 驱动补间动画、帧动画与界面反馈，做出受击闪白、平滑血条、暂停菜单和淡入淡出过场</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第6节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 知识地图 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          本节目标与知识地图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">前几节解决了「角色能不能动、攻击打不打得到」；这一节解决「好不好玩」的另一半——<strong>表现层</strong>：受击有没有反馈？血条掉得舒不舒服？暂停时按钮能不能点？切到结算画面会不会一闪而过？下面把 Godot 4 表现层的四件工具和 C# 用法串起来：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么问题</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心 C# API</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话类比</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Tween</td><td class="px-4 py-2 border border-slate-200">代码临时生成的补间：受击弹跳、血条滑动、过场淡入淡出</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">CreateTween / TweenProperty / TweenCallback / TweenMethod</td><td class="px-4 py-2 border border-slate-200">CSS transition / GSAP</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AnimationPlayer</td><td class="px-4 py-2 border border-slate-200">播放编辑器里 K 好的关键帧动画：跑步、跳跃、攻击</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Play / AnimationFinished / SpeedScale / Seek</td><td class="px-4 py-2 border border-slate-200">@keyframes + 状态切换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Control + CanvasLayer</td><td class="px-4 py-2 border border-slate-200">HUD、血条、按钮、暂停菜单，不随镜头缩放移动</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Pressed += / Text / Value / ProcessMode</td><td class="px-4 py-2 border border-slate-200">DOM 控件 + fixed 浮层</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SceneTree 场景切换</td><td class="px-4 py-2 border border-slate-200">进入游戏、失败结算、重开一局、带过场换场景</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">ChangeSceneToFile / ChangeSceneToPacked / ReloadCurrentScene</td><td class="px-4 py-2 border border-slate-200">router.replace 整页切换</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">本章示例约定同一棵主场景树。节点标为<strong>唯一名称（% 前缀）</strong>后，代码可用<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetNode&lt;T&gt;("%Name")</code>直接获取（场景停靠栏右键节点 →「以唯一名称访问」），改名/换层级都不怕：</p>
        <div class="mb-4">
          <Code language="text" :code="sceneTreeText" title="📁 本章示例场景树" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>一次受击的完整链路（本章反复出现）：</strong></p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600">怪物/碰撞回调调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">player.TakeDamage(15, dir)</code></span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600">玩家扣血，通过信号 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HpChanged</code> 通知 HUD</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600">玩家用 Tween 播放闪白、弹跳、受击偏移，并进入无敌闪烁</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600">HUD 数字立刻更新，血条用 Tween 在 0.25 秒内滑到新值；低于 30% 时红色脉动</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600">血量归零 → 黑幕 ColorRect 淡出 → 回调切结算场景 → 再淡入</span></li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/><code class="bg-purple-100 px-1 rounded text-xs font-mono">Tween</code> ≈ CSS transition / <code class="bg-purple-100 px-1 rounded text-xs font-mono">gsap.to()</code>（命令式、一次性、随时 kill）；<code class="bg-purple-100 px-1 rounded text-xs font-mono">AnimationPlayer</code> ≈ 写好的 @keyframes，代码只负责切 class（这里是 Play）；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Button.Pressed +=</code> ≈ @click；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Label.Text = ...</code> ≈ 响应式绑定赋值；<code class="bg-purple-100 px-1 rounded text-xs font-mono">CanvasLayer</code> ≈ position: fixed 的 HUD 浮层；场景切换 ≈ router.replace，但全局单例（Autoload ≈ 全局 store）会保留。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>Tween 像「起一个 goroutine + <code class="bg-teal-100 px-1 rounded text-xs font-mono">time.Ticker</code> 每帧推进数值」，只是引擎帮你管好了 60fps 插值、缓动与目标生命周期，<code class="bg-teal-100 px-1 rounded text-xs font-mono">Kill()</code> ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">cancel()</code>；AnimationPlayer 像预定义的<strong>状态迁移表</strong>，<code class="bg-teal-100 px-1 rounded text-xs font-mono">Play("run")</code> 就是触发一次迁移；<code class="bg-teal-100 px-1 rounded text-xs font-mono">GetTree().Paused</code> 像服务入口的全局闸门，默认所有 handler 挂起，只有标了 Always / WhenPaused 的「暂停菜单」还能处理请求（可恢复，不像 context cancel 一次性作废）。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>把游戏想成一场舞台剧：<strong>Tween</strong> 是导演临时喊的即兴动作指令；<strong>AnimationPlayer</strong> 是演员排练好的动作库；<strong>Control UI</strong> 是字幕牌和遥控器；<strong>CanvasLayer</strong> 是永远挂在镜头前的提词板；<strong>场景切换</strong> 是拉幕布换布景——而幕布（过场层）是唯一不换的东西。</p>
        </aside>
      </section>

      <!-- 2. Tween 基础 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Tween 基础：让属性自己动起来
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">在 Godot 4 中，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Tween</code> 是节点通过<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateTween()</code> 创建的「短命补间对象」：你告诉它「在多久内把某节点的某属性变成目标值」，它每帧帮你插值。四个关键特性：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>属性路径是字符串</strong>，必须和 Inspector 属性名一致（snake_case）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认串行</strong>：连续多个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TweenProperty</code> 排队播；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetParallel(true)</code> 后同时播。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自动绑定创建者节点</strong>：节点释放时 Tween 失效；不要跨目标长期复用，每次需要新动画就 CreateTween 一条。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>必须保存引用并在重启前 Kill</strong>：否则连续触发时多条 Tween 抢同一属性，画面会抽搐。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">备注</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">CreateTween()</td><td class="px-4 py-2 border border-slate-200">在当前节点上创建一条 Tween</td><td class="px-4 py-2 border border-slate-200">只有 Node 能调用，绑定到该节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">TweenProperty(target, path, value, duration)</td><td class="px-4 py-2 border border-slate-200">把 target 的 path 插值到 value</td><td class="px-4 py-2 border border-slate-200">path 为 snake_case；返回 Tweener 可链式调 SetTrans / SetEase</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">SetTrans(...) / SetEase(...)</td><td class="px-4 py-2 border border-slate-200">设置缓动曲线类型与方向</td><td class="px-4 py-2 border border-slate-200">对之后添加的 Tweener 生效，也可单步覆盖</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">SetParallel(true) / Chain()</td><td class="px-4 py-2 border border-slate-200">后续 Tweener 并行 / 切回串行</td><td class="px-4 py-2 border border-slate-200">同时做一个对象的多个属性时用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">SetLoops(n) / SetLoops()</td><td class="px-4 py-2 border border-slate-200">循环 n 遍 / 无限循环</td><td class="px-4 py-2 border border-slate-200">不传参即 0 = 无限</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Kill() / IsValid()</td><td class="px-4 py-2 border border-slate-200">终止 Tween / 检查是否仍有效</td><td class="px-4 py-2 border border-slate-200">重启动画前的标准动作，Kill 后不要复用</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">C# 写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">node.Position</code> 是 PascalCase，但 Tween 的属性路径是<strong>snake_case</strong>；用冒号可只改复合属性的子通道（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"modulate:a"</code>）：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">想改什么</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 属性</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Tween 路径</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">目标值类型</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">位置 / 缩放</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Position / Scale</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">"position" / "scale"</td><td class="px-4 py-2 border border-slate-200">Vector2</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">整体染色 / 透明度</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Modulate</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">"modulate" / "modulate:a"</td><td class="px-4 py-2 border border-slate-200">Color / float</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">ColorRect / 进度条</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Color / Value</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">"color:a" / "value"</td><td class="px-4 py-2 border border-slate-200">float / double</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可见性</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Visible</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">"visible"</td><td class="px-4 py-2 border border-slate-200">bool 不可插值，改用 TweenCallback</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">缓动选择速记：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sine/Quad</code> 柔和（UI 淡入淡出、弹窗）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cubic/Quart</code> 有分量（血条、位移）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Back</code> 过冲回弹（受击弹跳、按钮弹入，配 EaseType.Out）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Linear</code> 匀速（转圈）；入场常用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Out</code>，离场常用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">In</code>。</p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：TweenBasics.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">挂在带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Icon (Sprite2D)</code> 子节点的 Node2D 上，按空格（ui_accept）触发：保存引用、Kill、串行、单步曲线覆盖、子通道透明度、结束回调一次演示完。</p>
        <div class="mb-4">
          <Code language="csharp" :code="tweenBasicsCode" title="TweenBasics.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">执行流程：① 检查旧 Tween 是否有效，有就 Kill → ② CreateTween → ③ SetTrans(Cubic) + SetEase(Out) 设默认缓动 →④ 串行两步：0.3 秒移动到 (400, 200)、0.15 秒放大 1.2 倍 → ⑤ 第三段只改 "modulate:a"，单独覆盖为 Sine/InOut →⑥ TweenCallback 在时间线末尾打印日志。</p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：属性路径写错不会有效果</strong><br/>不能写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"Position"</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"Modulate:A"</code>，必须写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"position"</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">"modulate:a"</code>；目标节点上必须真的存在该属性。对 Sprite2D tween <code class="bg-amber-100 px-1 rounded text-xs font-mono">"value"</code> 无效。没动就先看输出面板有没有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Invalid tween property</code> 提示。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要用 Tween 改 CharacterBody2D 的 Position 做位移</strong><br/>角色移动由 Velocity + MoveAndSlide 驱动，再用 Tween 直接写 Position 做击退会两边每帧抢位置，导致抖动甚至穿墙。正确分层：<strong>物理逻辑留在父节点，Tween 只改视觉子节点</strong>（Sprite2D 的 position/scale/modulate），或用修改 Velocity 做击退。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>单个 Tweener 可用<code class="bg-blue-100 px-1 rounded text-xs font-mono">.From(value)</code> 指定起点；<code class="bg-blue-100 px-1 rounded text-xs font-mono">tween.SetSpeedScale(0.5f)</code> 做慢动作；<code class="bg-blue-100 px-1 rounded text-xs font-mono">tween.SetProcessMode(Tween.TweenProcessMode.Physics)</code> 跟随物理帧；C# 中可 <code class="bg-blue-100 px-1 rounded text-xs font-mono">await ToSignal(tween, Tween.SignalName.Finished)</code> 等整条时间线播完（await 后节点可能已释放）。</p>
        </aside>
      </section>

      <!-- 3. Tween 进阶 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Tween 进阶：回调、方法插值、并行、循环与暂停
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">TweenProperty 只能改现成属性。一旦需要「按进度 t 自定义计算」「播完切场景」「多属性同时动」「反复脉动」，就用下面这些能力：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TweenCallback(Callable.From(() =&gt; ...))</strong>：时间线走到该点时执行一次回调，耗时 0。它本身是序列的一环，若整条 Tween 设了 SetLoops(3)，回调也会跑 3 次。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TweenMethod(Callable.From&lt;float&gt;(t =&gt; ...), 0f, 1f, 时长)</strong>：每帧调用你的方法并传入 0→1 的插值进度，适合倒计时文字、打字机、自定义数值。泛型 T 必须与方法参数类型一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>SetParallel(true)</strong>：后续 Tweener 并行；<strong>SetLoops(n)</strong>：整段序列共播 n 遍，<strong>SetLoops()</strong> 不传参 = 无限循环。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Finished 事件</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">tween.Finished += OnDone;</code> 只在整个 Tween（含所有循环）播完时触发一次，是循环动画收尾的正确位置。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>暂停联动</strong>：Tween 默认绑定创建它的节点（PauseMode = Bound）。节点是 Pausable 则游戏暂停时 Tween 停；节点是 Always 则暂停时 Tween 继续跑。可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().Paused</code> 观察这一行为。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：倒计时弹窗 CountdownPopup.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">场景：CanvasLayer 下有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%CountLabel</code>（Label）和铺满屏幕的<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%FlashRect</code>（ColorRect，MouseFilter = Ignore）。脚本设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProcessMode = Always</code>，演示暂停时动画照跑；TweenMethod 做倒计时、TweenCallback 收尾闪屏、SetParallel 同时闪红+放大、SetLoops(3) 做脉动：</p>
        <div class="mb-4">
          <Code language="csharp" :code="countdownCode" title="CountdownPopup.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：循环的收尾别塞进 TweenCallback</strong><br/><code class="bg-amber-100 px-1 rounded text-xs font-mono">SetLoops(4)</code> 会让序列里的每个 TweenCallback 每轮都执行一次。「所有循环播完后恢复状态 / 隐藏节点」应该用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">tween.Finished += OnDone;</code> 无参事件，或者用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Callable.From(MyMethod)</code> 传无参方法组做普通回调。另外，<code class="bg-amber-100 px-1 rounded text-xs font-mono">Callable.From&lt;float&gt;</code> 的参数类型和方法签名对不上会编译失败或运行时报错，统一用 float 最省心。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想按顺序写动画，可以用 async + await：<code class="bg-blue-100 px-1 rounded text-xs font-mono">await ToSignal(tween, Tween.SignalName.Finished);</code>之后再执行下一步，可读性比多层回调好。注意 await 期间节点可能被切场景释放，恢复后先检查<code class="bg-blue-100 px-1 rounded text-xs font-mono">IsInstanceValid(this) &amp;&amp; IsInsideTree()</code>。较新的 Godot 4.x 还提供 <code class="bg-blue-100 px-1 rounded text-xs font-mono">tween.SetPauseMode(Tween.TweenPauseMode.Process)</code> 显式覆盖暂停行为，使用前确认版本支持；本章示例用 ProcessMode = Always 的节点达到同样效果。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>一个视觉属性同一时间只让一条 Tween 负责：闪白用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_flashTween</code> 管颜色、弹跳用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_bounceTween</code> 管缩放、血条用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_barTween</code> 管 value。若两个效果必须改同一属性，就串成时间线或分通道（RGB vs alpha）。把「Kill 旧引用再新建」封装成 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">KillTween(ref Tween? tween)</code> 小工具，所有开动画的地方统一调用。</p>
        </aside>
      </section>

      <!-- 4. 受击闪白与弹跳 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战：受击闪白与弹跳
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">受击反馈短、频繁、要组合多个效果，还不能和物理移动打架。拆成四层，由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerFeedback.cs</code> 管理：<strong>闪白</strong>（把 Sprite2D.Modulate 的 RGB 拉到 6，过曝成白，再 0.18 秒缓动回白色）、<strong>弹跳</strong>（scale 1 → 1.25 → 1，第二段 Back/Out）、<strong>受击偏移</strong>（只动视觉子节点 Sprite2D 的 position，沿击退方向弹 8px 再回 0）、<strong>无敌闪烁</strong>（闪白结束后 alpha 在 0.35 与 1 间循环 4 轮，由 Finished 事件恢复无敌状态与颜色）。</p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>像拳击手挨了一拳：身体后仰、表情皱一下（视觉），但站位和移动逻辑（物理）并没有被打飞。让 Tween 改 CharacterBody2D 的 position，等于把「表情」写进「脚步指令」，下一帧移动脚本又写回位置，两边打架。记住：<strong>父节点负责走位碰撞，Sprite2D 子节点负责「演」</strong>。</p>
        </aside>
        <p class="text-slate-600 mb-4 leading-relaxed">脚本挂在带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code> 子节点的 CharacterBody2D 上，同时定义<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HpChanged</code> 信号供下一节 HUD 订阅；末尾的 _UnhandledInput 是临时测试入口（按空格模拟受击并朝鼠标方向击退）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="playerFeedbackCode" title="PlayerFeedback.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed"><strong>为什么 RGB 大于 1 会闪白？</strong>Sprite2D 最终颜色 ≈ 贴图颜色 × Modulate。RGB 设 6 时绝大多数像素乘完被钳制到 1（纯白），整张图「过曝」成白色剪影；缓动回 Colors.White 就自然褪回原色。零资源零着色器，适合瞬时受击；想要描边/流光等更精细效果，下一节用 Shader 接管。</p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别让闪白和无敌闪烁同时写 modulate</strong><br/>闪白 Tween 写整个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"modulate"</code>（含 alpha = 1），闪烁写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"modulate:a"</code>；同时跑会每帧互相覆盖导致抖动。示例用「闪白 Tween 末尾挂 TweenCallback 再启动闪烁」排成先后，并在受击瞬间就设<code class="bg-amber-100 px-1 rounded text-xs font-mono">_invincible = true</code>，防止重复受击。</p>
        </aside>
      </section>

      <!-- 5. AnimationPlayer -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          AnimationPlayer 与动画状态切换
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">Tween 适合代码里临时起意的补间；<strong>角色动作</strong>（待机、跑步循环、跳跃、攻击前摇/命中/后摇）通常是在编辑器用<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer</code> 的动画面板 K 出来的关键帧动画。C# 的职责是决定<strong>此刻播哪一段、播多快、播完怎么办</strong>，而不是画关键帧。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Tween</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AnimationPlayer</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据在哪</td><td class="px-4 py-2 border border-slate-200">C# 代码（属性 + 时长 + 缓动）</td><td class="px-4 py-2 border border-slate-200">编辑器 Animation 资源（多轨道关键帧）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</td><td class="px-4 py-2 border border-slate-200">一次性反馈：闪白、弹跳、血条、弹窗、过场</td><td class="px-4 py-2 border border-slate-200">反复使用的角色/对象动作，美术可直接改</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">并发</td><td class="px-4 py-2 border border-slate-200">自己保证多条不冲突</td><td class="px-4 py-2 border border-slate-200">同一时间只播一段，切换由 Play / 状态机管理</td></tr>
            </tbody>
          </table>
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Play("run")</td><td class="px-4 py-2 border border-slate-200">播放指定名字动画</td><td class="px-4 py-2 border border-slate-200">完整签名为 Play(name, customBlend = -1, customSpeed = 1, fromEnd = false)，入门先用安全单参数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Stop() / IsPlaying()</td><td class="px-4 py-2 border border-slate-200">停止 / 是否正在播放</td><td class="px-4 py-2 border border-slate-200">配合 CurrentAnimation 可避免重复 Play</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">CurrentAnimation / SpeedScale</td><td class="px-4 py-2 border border-slate-200">当前动画名（StringName）/ 速度倍率</td><td class="px-4 py-2 border border-slate-200">SpeedScale 默认 1.0，2.0 加快，0.5 放慢；不要拿它当暂停开关</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Seek(seconds, update)</td><td class="px-4 py-2 border border-slate-200">跳到指定时间点</td><td class="px-4 py-2 border border-slate-200">Seek(0.0, true) 重置到第 0 帧并立刻应用属性</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">HasAnimation("jump")</td><td class="px-4 py-2 border border-slate-200">动画是否存在</td><td class="px-4 py-2 border border-slate-200">防止动画改名后 Play 直接报错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">AnimationFinished += Handler</td><td class="px-4 py-2 border border-slate-200">非循环动画播完触发</td><td class="px-4 py-2 border border-slate-200">参数为 StringName animName；循环动画不触发，改用 AnimationLooped</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：PlayerAnimator.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">挂在角色下的 Node（或角色本身，场景里放好名为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer</code> 的子节点）上。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_isLocked</code> 表示「正在播不可打断的一次性动作」，用 AnimationFinished 解锁回到移动动画；动画名用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">static readonly StringName</code> 常量，避免拼写错误与重复分配：</p>
        <div class="mb-4">
          <Code language="csharp" :code="playerAnimatorCode" title="PlayerAnimator.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>动画名统一小写：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">idle / run / jump / attack</code>，与 C# 常量一一对应。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>循环动画（idle / run）在 Animation 属性里把 <strong>Loop Mode</strong> 设为 Linear；一次性动画（jump / attack）保持 None，才会触发 AnimationFinished。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>更丝滑的切换可在 AnimationPlayer 里设置动画间 blend time；状态多到（待机/跑/跳/下落/受击/攻击/死亡）if 判断变意大利面时，升级到 <strong>AnimationTree</strong>：用 AnimationNodeStateMachine 管理状态与混合，C# 通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_tree.Active = true</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(AnimationNodeStateMachinePlayback)_tree.Get("parameters/playback")</code> 拿到播放器后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Travel("run")</code>，或用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_tree.Set("parameters/conditions/run", true)</code> 设置迁移条件。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：AnimationFinished 不会对循环动画或被打断的动画触发</strong><br/>idle / run 这类 Loop Mode = Linear 的动画永远播不完，被中途切走的一次性动画也不会发信号。如果靠它解锁 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_isLocked</code>，动画名拼错或误设循环就会让角色永久卡死。排查先打印 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_anim.CurrentAnimation</code> 和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_anim.IsPlaying()</code>，所有 Play 前用 HasAnimation 兜底。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>角色动画遵循「逻辑状态机 → 表现层」单向驱动：玩法脚本只抛状态/事件，PlayerAnimator 再决定播哪段，不要把 Play 散落在每个物理回调里。动画名与状态名统一用 StringName 常量或 enum 映射。需要「打到这一帧才结算伤害」时，在 Animation 里加一条 Call Method 轨道调用 C# 的 public 方法（如 OnAttackHitFrame），比用计时器猜帧数准得多。</p>
        </aside>
      </section>

      <!-- 6. UI 与 HUD -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          UI（Control）C# 控制：CanvasLayer 与 HUD
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">UI 节点都继承自 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Control</code>，有自己的锚点、容器与鼠标过滤逻辑。布局在编辑器里摆好，C# 负责<strong>改数据、响应交互</strong>。HUD 一定要放在<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanvasLayer</code> 下，否则会跟着 Camera2D 移动缩放跑出屏幕；Layer 数值越大越靠上（HUD 10、暂停菜单 50、过场 128）。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 常用成员</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CanvasLayer</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Layer / ProcessMode</td><td class="px-4 py-2 border border-slate-200">独立于 2D 相机渲染的 UI 层</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Label</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Text / Modulate / Visible</td><td class="px-4 py-2 border border-slate-200">直接赋值 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Text = $"HP: {current} / {max}"</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Button</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Pressed += / Disabled / Text</td><td class="px-4 py-2 border border-slate-200">C# 事件，不需要手动 Connect</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ProgressBar</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Value / MaxValue / ShowPercentage</td><td class="px-4 py-2 border border-slate-200">Value 是 double，可被 TweenProperty("value") 插值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ColorRect</td><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Color / MouseFilter</td><td class="px-4 py-2 border border-slate-200">屏幕闪红、黑幕过场；装饰用途设 MouseFilter = Ignore</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>CanvasLayer ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">position: fixed; z-index: 10</code> 的全屏 HUD 层；Label / Button / ProgressBar ≈ span / button / progress；<code class="bg-purple-100 px-1 rounded text-xs font-mono">button.Pressed += OnPressed</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">@click="onPressed"</code>；<code class="bg-purple-100 px-1 rounded text-xs font-mono">_hpLabel.Text = ...</code> ≈ 给 ref 的 textContent 赋值。区别是没有虚拟 DOM，改了就是直接改引擎节点。</p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：Hud.cs（平滑血条 + 低血量脉动）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">挂在 HUD 的 CanvasLayer 上，包含 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%HpLabel</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%HpBar</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%PauseButton</code>。自动找到同级 Player 并订阅 HpChanged：收到信号后<strong>数字立刻变，血条在 0.25 秒内用 Cubic/Out 滑过去</strong>；血量 ≤ 30% 时血条用无限循环 Tween 脉动变红：</p>
        <div class="mb-4">
          <Code language="csharp" :code="hudCode" title="Hud.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可重入平滑</strong>：每次 SetHp 先 Kill 旧 _hpTween 再新建；TweenProperty 的起点默认取属性<strong>当前值</strong>，连续受击时血条从当前位置继续滑向新目标。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>无限循环只建一次</strong>：低血量脉动用 SetLoops()（无限），靠 _lowHpTween 是否有效避免重复创建；血量恢复后 Kill 并重置 Modulate 为白色。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>暂停按钮解耦</strong>：不直接引用 PauseMenu 节点，而是用分组 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"pause_menu"</code> 找到它；没有时退化为直接设置 Paused。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：全屏装饰 Control 会挡住按钮点击</strong><br/>闪红 ColorRect、压暗背景 Panel 这类只负责显示的节点，记得把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MouseFilter</code> 设为<code class="bg-amber-100 px-1 rounded text-xs font-mono">Control.MouseFilterEnum.Ignore</code>，否则它会吃掉鼠标事件，下面的按钮点不动。HUD 也不要挂在 Camera2D 或会移动的 Node2D 下。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>格斗游戏常见的「掉血残影条」可以在 HUD 里再放一条 %DamageBar：一条立刻到新值，另一条延迟 0.3 秒用 Tween 追上来形成红色缓冲。也可以把数字变化做成 TweenMethod 逐步跳动，但每秒改十几次 Text 就够，不要每帧拼接长字符串。</p>
        </aside>
      </section>

      <!-- 7. 暂停菜单 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          暂停菜单：GetTree().Paused 与 ProcessMode
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">暂停只需 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().Paused = true</code>，它会让整棵场景树里<strong>ProcessMode 为 Pausable（或从父节点继承到 Pausable）的节点</strong>停止 _Process、_PhysicsProcess、输入处理，绑定在它们身上的 Tween 也停。那暂停菜单自己怎么办？答案是每个 Node 都有的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProcessMode</code>：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ProcessMode</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">未暂停</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">暂停时</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Inherit</td><td class="px-4 py-2 border border-slate-200">跟随父节点</td><td class="px-4 py-2 border border-slate-200">跟随父节点</td><td class="px-4 py-2 border border-slate-200">默认值；根节点默认 Pausable，所以默认全暂停</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Pausable</td><td class="px-4 py-2 border border-slate-200">运行</td><td class="px-4 py-2 border border-slate-200">停止</td><td class="px-4 py-2 border border-slate-200">关卡角色、子弹、AI、动画</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">WhenPaused</td><td class="px-4 py-2 border border-slate-200">停止</td><td class="px-4 py-2 border border-slate-200">运行</td><td class="px-4 py-2 border border-slate-200">暂停菜单面板</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Always</td><td class="px-4 py-2 border border-slate-200">运行</td><td class="px-4 py-2 border border-slate-200">运行</td><td class="px-4 py-2 border border-slate-200">暂停控制器、过场层、全局 UI、音频管理器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">Disabled</td><td class="px-4 py-2 border border-slate-200">停止</td><td class="px-4 py-2 border border-slate-200">停止</td><td class="px-4 py-2 border border-slate-200">彻底休眠的节点</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">推荐结构：<strong>PauseMenu（CanvasLayer，Always）收输入并控制暂停状态；PausePanel（Control，WhenPaused）只负责显示按钮</strong>。这样 ESC 在运行/暂停两种状态都能被 _UnhandledInput 收到；面板显示后按钮在暂停期间可正常点击，暂停期间弹出的 Tween 也能播。</p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：PauseMenu.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">场景结构：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PauseMenu (CanvasLayer)</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%PausePanel (Control)</code> →<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%ResumeButton / %RestartButton / %QuitButton</code>：</p>
        <div class="mb-4">
          <Code language="csharp" :code="pauseMenuCode" title="PauseMenu.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">流程：ESC 或 HUD 暂停按钮 → Paused = true → 世界冻结，Always 的 PauseMenu 继续处理输入与 Tween，WhenPaused 的面板显示并播并行「淡入 + 0.9→1 倍放大的 Back/Out 弹入」→点继续则 Paused = false 并隐藏面板 → 点重启则<strong>先解除暂停</strong>再 ReloadCurrentScene()。</p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：暂停后按钮点不动，多半是 ProcessMode 没设对</strong><br/>如果 PauseMenu 的 CanvasLayer 和 PausePanel 都是默认 Inherit → Pausable，Paused = true 后按钮既不处理输入也不发 Pressed，看起来就是「菜单卡死」。口诀：<strong>控制器 Always，面板 WhenPaused（或 Always）</strong>。希望暂停时还能播的 UI Tween，创建它的节点也必须是 Always / WhenPaused。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：重开 / 切场景前忘了解除暂停</strong><br/><code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree().Paused</code> 是挂在 SceneTree 上的全局状态，切换场景不会自动清零。点「重新开始 / 返回主菜单」时一定先执行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree().Paused = false</code>，否则新场景里如果没有 Always 节点，整个画面会像卡死一样一动不动。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>SceneTree.Paused 像服务入口的全局「暂停闸门」：平时所有 handler（Pausable）正常跑；闸门关闭后它们在入口挂起，只有显式标记 Always / WhenPaused 的特殊 handler（暂停菜单）还能处理请求。它不像 context.CancelFunc 那样彻底取消任务——只是冻结，解除后节点从原进度继续。真正需要计时的东西（过场动画、UI 过渡）要像后台任务一样显式声明不受闸门影响。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>暂停游戏像看电影按下暂停键：银幕里的演员、爆炸、子弹全部定格（Pausable 节点停住），但遥控器（Always 的 PauseMenu）和屏幕菜单浮层（WhenPaused 面板）依然听你指挥。如果连遥控器也被冻结，那就只能拔电源重启了。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>全项目只让一个「暂停管理器」（PauseMenu 或 GameManager）负责写 GetTree().Paused，其它节点只调用它的方法或发信号。同时想清楚哪些东西要在暂停时继续跑：菜单 UI、过场、全局音频、回放计时器（Timer 也遵循 ProcessMode，需要暂停时计时就设 Always）——给它们显式设好 ProcessMode。</p>
        </aside>
      </section>

      <!-- 8. 场景切换与过场 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          场景切换与淡入淡出过场
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">Godot 用场景树的不同分支代表不同「页面」：主菜单、关卡、结算界面各是一个 .tscn。切换入口都在 SceneTree 上，三个最常用的方法（都返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Error</code>）：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">GetTree().ChangeSceneToFile(path)</td><td class="px-4 py-2 border border-slate-200">按 res:// 路径加载并替换当前场景</td><td class="px-4 py-2 border border-slate-200">最直接，日常最常用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">GetTree().ChangeSceneToPacked(packed)</td><td class="px-4 py-2 border border-slate-200">用已加载的 PackedScene 替换场景</td><td class="px-4 py-2 border border-slate-200">适合预加载 / 复用场景资源</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700 text-xs">GetTree().ReloadCurrentScene()</td><td class="px-4 py-2 border border-slate-200">重新加载当前场景（重开本关）</td><td class="px-4 py-2 border border-slate-200">Restart 按钮标配</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="sceneSwitchBasicsCode" title="SceneSwitchBasics.cs（片段）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>生命周期要点：</strong></p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>切换时旧场景被移出场景树并释放（触发旧节点 _ExitTree()）；跨场景数据要在此时写入 Autoload 或文件。</li>
          <li>新场景在本帧末尾实例化并挂到 root，随后执行 _Ready()；在此之前 CurrentScene 可能为 null。</li>
          <li>Autoload（项目设置里注册的全局节点）不随场景切换销毁，背景音乐、过场层、暂停管理器通常放这里。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>ChangeSceneToFile ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">router.replace()</code> 整页替换（旧页面卸载、新页面挂载）；ReloadCurrentScene ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">location.reload()</code> 但只重载当前页面、不动全局单例；PackedScene ≈ 提前 import() 好的组件模块；Autoload ≈ 挂在 root 上的全局 Store / 根 Layout，路由切换时一直在。</p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">淡入淡出过场：SceneFade.cs（建议做成 Autoload）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">直接切场景会「啪」地跳过去。标准做法是在最上层放一个铺满屏幕的 ColorRect 当幕布：先 Tween 它的 alpha 0→1 渐黑，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TweenCallback</code> 里真正切换场景，新场景挂载后再把 alpha 1→0 渐亮。制作：新建场景 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">scene_fade.tscn</code>，根节点选 CanvasLayer（挂下面的脚本），子节点加 ColorRect 并设为唯一名称 %FadeRect、锚点铺满屏幕；然后在<strong>项目设置 → 全局 → Autoload</strong> 里添加该场景并命名 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SceneFade</code>：</p>
        <div class="mb-4">
          <Code language="csharp" :code="sceneFadeCode" title="SceneFade.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Layer = 128 + ProcessMode = Always</strong>：盖在所有 UI 之上，游戏暂停时也能完成过场。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>_transitioning 防重入</strong>：淡出期间连点按钮，第二次直接 return，避免两条 Tween 抢同一个 ColorRect。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>MouseFilter</strong>：过渡期间设为 Stop 拦截点击，淡入结束回调里设回 Ignore 并隐藏节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TweenCallback 切场景</strong>：黑幕全黑后调用 ChangeSceneToPacked，把当前 Tween 字段置空并开始淡入，视觉上就是黑幕 → 新场景 → 渐亮。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">结算界面按钮：GameOverMenu.cs</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">结算场景通常有「重试」（ReloadCurrentScene）与「返回标题」（带过场切回标题场景）。结算时若全局仍处于暂停状态，切场景前要先解除：</p>
        <div class="mb-4">
          <Code language="csharp" :code="gameOverCode" title="GameOverMenu.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：切换场景后不要继续访问旧节点</strong><br/>调用 ChangeSceneToFile / ChangeSceneToPacked 的瞬间，当前场景会被移出场景树并销毁，旧场景里的按钮、角色、变量引用全部失效。别在调用切换后紧接着访问旧节点或 GetTree().CurrentScene（会得到 null 或报错）：把「切换」放在方法最后一步；需要延迟调用时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree().CallDeferred(SceneTree.MethodName.ChangeSceneToFile, path)</code>。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>过场层做成 Autoload，在黑屏渐入结束前禁止玩家操作（示例用 MouseFilter 拦截）。所有切场景统一走 SceneFade 的 FadeOutAndChange（先 GD.Load&lt;PackedScene&gt; 校验路径），不要每个按钮各写一套 Tween。每次检查返回的 Error，失败用 GD.PushError 打印路径。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>场景路径区分大小写，必须 <code class="bg-blue-100 px-1 rounded text-xs font-mono">res://</code> 开头并带 .tscn 后缀；导出项目时若场景没被静态引用，可能要在导出设置里显式包含。只想重开本关优先 ReloadCurrentScene()，不用硬编码当前路径；超大场景需要加载进度条时再研究 ResourceLoader.LoadThreadedRequest。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">动画和 UI 的问题往往「没有报错但就是不对」。按现象倒查原因：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 报错</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th><th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决办法</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">连续触发时动画抽搐 / 越跑越快</td><td class="px-4 py-2 border border-slate-200">每次新建 Tween 没 Kill 旧的，多条同时写同一属性；或在 _Process 里无条件 CreateTween</td><td class="px-4 py-2 border border-slate-200">保存引用，创建前 IsValid() + Kill()；不在每帧回调里创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">TweenProperty 不动或提示属性不存在</td><td class="px-4 py-2 border border-slate-200">属性路径写成 PascalCase（"Position"），或目标节点没有该属性</td><td class="px-4 py-2 border border-slate-200">用 snake_case："position"、"modulate:a"；确认目标节点类型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">暂停后按钮点不动、菜单卡死</td><td class="px-4 py-2 border border-slate-200">PauseMenu / PausePanel 的 ProcessMode 是默认 Inherit → Pausable</td><td class="px-4 py-2 border border-slate-200">控制器 CanvasLayer 设 Always，面板设 WhenPaused（或 Always）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">暂停时过场 / 菜单弹入动画不走</td><td class="px-4 py-2 border border-slate-200">Tween 绑定在 Pausable 节点上，暂停时被冻结（默认 Bound）</td><td class="px-4 py-2 border border-slate-200">在 Always 的节点（过场层 / 暂停菜单 CanvasLayer）上 CreateTween</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">重开 / 切场景后画面完全不动</td><td class="px-4 py-2 border border-slate-200">切场景前没把 GetTree().Paused 还原为 false</td><td class="px-4 py-2 border border-slate-200">所有切场景处先解除暂停，或由 GameManager 统一处理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">动作播完永远不回 idle</td><td class="px-4 py-2 border border-slate-200">动画是循环的 / 名字拼错 / 中途被切走，AnimationFinished 没触发；锁定标志没清</td><td class="px-4 py-2 border border-slate-200">一次性动画 LoopMode = None；HasAnimation + StringName 常量；打印 CurrentAnimation 排查</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">角色移动抖动、穿墙</td><td class="px-4 py-2 border border-slate-200">Tween 直接改 CharacterBody2D.Position，与 Velocity / MoveAndSlide 抢位置</td><td class="px-4 py-2 border border-slate-200">物理留父节点；Tween 只改视觉子节点 Sprite2D 的 position / scale / modulate</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">按钮被透明层挡住点不到</td><td class="px-4 py-2 border border-slate-200">上层全屏 ColorRect / Panel 的 MouseFilter 默认 Stop</td><td class="px-4 py-2 border border-slate-200">装饰/闪屏层设 MouseFilter = Ignore；检查按钮 Visible 和 Disabled</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">HUD 跟着镜头乱跑 / 跑出屏幕</td><td class="px-4 py-2 border border-slate-200">UI 挂在 Camera2D 或会移动的 Node2D 下，没用 CanvasLayer</td><td class="px-4 py-2 border border-slate-200">HUD 放进 CanvasLayer，用 Layer 数值控制层级</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">切场景后访问旧节点报 null</td><td class="px-4 py-2 border border-slate-200">旧场景已移除并销毁，仍在用旧引用</td><td class="px-4 py-2 border border-slate-200">切换放最后一步；跨场景数据写 Autoload / 文件；延迟用 CallDeferred</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">切场景返回错误 / 黑屏</td><td class="px-4 py-2 border border-slate-200">路径大小写、漏 .tscn、场景未保存；或 ColorRect alpha 卡在 1 没淡回来</td><td class="px-4 py-2 border border-slate-200">检查 Error 与 GD.PushError 输出；确认淡入回调执行且 _rect.Visible 最终为 false</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">TweenMethod 回调不执行或参数异常</td><td class="px-4 py-2 border border-slate-200">Callable.From&lt;T&gt; 的 T 与方法参数类型不一致，或方法组签名不匹配</td><td class="px-4 py-2 border border-slate-200">统一用 Callable.From&lt;float&gt;(t =&gt; ...)，from/to 传 0f、1f</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别在回调里 Kill「正在执行自己的」那条 Tween</strong><br/>在 TweenCallback 里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_tween.Kill()</code> 或调用会 Kill 当前 Tween 的公用方法立刻开下一段，容易弄乱时间线收尾。示例里切换前先把字段置空（<code class="bg-amber-100 px-1 rounded text-xs font-mono">_tween = null;</code>）再开新 Tween；或者回调里只更新状态，把新动画放到 Finished 事件 / CallDeferred 中启动。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>排查按固定顺序：① 节点在不在（路径 / 唯一名 / 是否被释放）→ ② 属性名对不对（snake_case）→ ③ 有没有别的 Tween 抢同一属性 → ④ ProcessMode / Paused 是否影响它 → ⑤ 信号有没有连上（GD.Print 或断点）。调效果时先把参数设夸张（时长 1 秒、缩放 2 倍、颜色全红），确认能看见再改回正常值。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试时在 Remote 场景树里选中 HUD 节点，盯住 Inspector 中的 Visible、ProcessMode、Value、Modulate 实时值；关键回调加 GD.Print 比盯着画面猜快得多。发布前删掉或收进调试开关。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Tween 写一次性补间</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateTween()</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TweenProperty(节点, "snake_case属性", 目标值, 时长)</code>，用 SetTrans / SetEase 调手感；属性路径必须 snake_case。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>保存 Tween 引用，重启前 Kill</strong>；TweenCallback 只跑一次但会跟着循环重复；循环收尾用 Finished 事件；TweenMethod 把 0→1 进度交给 C# 方法。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>表现与物理分层</strong>：父节点负责走位碰撞，Sprite2D 子节点负责闪白（Modulate RGB &gt; 1）、缩放弹跳、受击偏移与无敌闪烁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>AnimationPlayer 管编辑器动画</strong>：Play("jump")、SpeedScale、Seek、AnimationFinished（只对非循环动画触发）；状态多时用 AnimationTree 状态机 Travel。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>UI 放在 CanvasLayer 下</strong>：Button.Pressed +=、Label.Text、ProgressBar.Value/MaxValue；血条用 Kill 后重建的 TweenProperty("value") 平滑，低血量 SetLoops() 脉动；装饰 ColorRect 设 MouseFilter = Ignore。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>暂停靠 Paused + ProcessMode</strong>：控制器 Always、面板 WhenPaused；切场景 / 重开前先把 Paused 设回 false；全局 Paused 只让一个管理器写。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>场景切换</strong>：ChangeSceneToFile / ChangeSceneToPacked / ReloadCurrentScene 都返回 Error，切换放最后一步；淡入淡出用 Autoload 的 ColorRect + Tween("color:a") + TweenCallback，配防重入锁和 MouseFilter 拦截。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">动手练习</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600">给 HUD 加一条「延迟残影血条」：主血条立刻变化，残影条延迟 0.3 秒用 Tween 追上来，低血量时两条都变红。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600">给暂停菜单加「设置」子面板：点击后用 Tween 从右侧滑入，返回按钮滑出并在结束后隐藏。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600">把血量归零接到 SceneFade：死亡先播 0.6 秒倒地缓动，再淡出切到结算场景，并在新场景 _Ready 里调用 FadeIn。</span></li>
        </ol>
        <p class="text-slate-600 leading-relaxed">现在角色能打、能挨打、有反馈，HUD 和暂停菜单也能用了。但受击闪白目前是「整张图过曝」的偷懒做法，想要更干净的高光、溶解、描边或全屏后处理，就得请出着色器。下一节学习<strong>Shader 与 C# 的配合</strong>，把闪白换成受控的 Shader 材质参数驱动。</p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-5-godot-2d-gameplay'" text="← 上一节：2D 游戏实战" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-7-shaders-with-csharp'" text="下一节：着色器与 C# →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
const navList = [
  { id: "sec-1", name: "知识地图" },
  { id: "sec-2", name: "Tween 基础" },
  { id: "sec-3", name: "Tween 进阶" },
  { id: "sec-4", name: "受击闪白与弹跳" },
  { id: "sec-5", name: "AnimationPlayer" },
  { id: "sec-6", name: "UI 与 HUD" },
  { id: "sec-7", name: "暂停菜单" },
  { id: "sec-8", name: "场景切换与过场" },
  { id: "sec-9", name: "常见错误排查" },
  { id: "sec-10", name: "小结" },
]
// 本章主场景节点树
const sceneTreeText = `Main (Node2D)                 ← 挂 Main.cs（可选：组装与初始数据）
├── Player (CharacterBody2D)  ← 挂 PlayerFeedback.cs
│   ├── Sprite2D              ← 视觉节点：Tween 改 scale / position / modulate
│   └── AnimationPlayer       ← 播放 idle / run / jump / attack
├── Hud (CanvasLayer)         ← 挂 Hud.cs
│   ├── HpLabel (Label)       ← 唯一名称 %HpLabel
│   ├── HpBar (ProgressBar)   ← 唯一名称 %HpBar
│   └── PauseButton (Button)  ← 唯一名称 %PauseButton
├── PauseMenu (CanvasLayer)   ← 挂 PauseMenu.cs
│   └── PausePanel (Control)  ← 唯一名称 %PausePanel，ProcessMode = WhenPaused
│       ├── ResumeButton (%ResumeButton)
│       ├── RestartButton (%RestartButton)
│       └── QuitButton (%QuitButton)
└── SceneFade (CanvasLayer)   ← 挂 SceneFade.cs（正式项目建议做成 Autoload）
    └── FadeRect (ColorRect)  ← 唯一名称 %FadeRect，锚点铺满屏幕`
// 示例 1：Tween 基础
const tweenBasicsCode = `using Godot;
public partial class TweenBasics : Node2D
{
    private Sprite2D _icon;
    private Tween? _moveTween;
    public override void _Ready()
    {
        _icon = GetNode<Sprite2D>("Icon");
    }
    public void PlayIntro()
    {
        // 1. 旧动画可能还在跑：先 Kill，避免两条 Tween 抢同一批属性
        if (_moveTween != null && _moveTween.IsValid())
            _moveTween.Kill();
        // 2. 创建新时间线，自动绑定到当前节点
        _moveTween = CreateTween();
        // 3. 整条时间线默认缓动：三次方 / 缓出（先快后慢）
        _moveTween.SetTrans(Tween.TransitionType.Cubic);
        _moveTween.SetEase(Tween.EaseType.Out);
        // 4. 默认串行：先移动，再放大
        _moveTween.TweenProperty(_icon, "position", new Vector2(400, 200), 0.3);
        _moveTween.TweenProperty(_icon, "scale", new Vector2(1.2f, 1.2f), 0.15);
        // 5. 单步覆盖缓动；"modulate:a" 只改 alpha，不动 RGB
        _moveTween.TweenProperty(_icon, "modulate:a", 0.5f, 0.2)
            .SetTrans(Tween.TransitionType.Sine)
            .SetEase(Tween.EaseType.InOut);
        // 6. 时间线末尾执行回调
        _moveTween.TweenCallback(Callable.From(() => GD.Print("入场动画结束")));
    }
    // 临时测试：按空格（ui_accept）触发
    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed("ui_accept"))
            PlayIntro();
    }
}`
// 示例 2：Tween 进阶（倒计时弹窗）
const countdownCode = `using Godot;
public partial class CountdownPopup : CanvasLayer
{
    private Label _countLabel;
    private ColorRect _flashRect;
    private Tween? _countTween;
    private Tween? _pulseTween;
    private Tween? _flashTween;
    public override void _Ready()
    {
        // Always：即使游戏暂停，倒计时和弹窗动画也能继续跑
        ProcessMode = Node.ProcessModeEnum.Always;
        _countLabel = GetNode<Label>("%CountLabel");
        _flashRect = GetNode<ColorRect>("%FlashRect");
        _flashRect.Modulate = new Color(1f, 0.15f, 0.15f, 0f);
        _flashRect.MouseFilter = Control.MouseFilterEnum.Ignore;
        // 文字尺寸变化时重算缩放中心，避免缩放向左上角偏移
        _countLabel.Resized += () => _countLabel.PivotOffset = _countLabel.Size / 2f;
        StartCountdown(3);
    }
    public void StartCountdown(int from)
    {
        StopTween(ref _countTween);
        StopTween(ref _pulseTween);
        StopTween(ref _flashTween);
        _countLabel.Text = from.ToString();
        _countLabel.Modulate = Colors.White;
        _countLabel.Scale = Vector2.One;
        // 主时间线：TweenMethod 每帧传入进度 t（0 → 1），自己算出当前数字
        _countTween = CreateTween();
        _countTween.TweenMethod(
            Callable.From<float>(t =>
            {
                int value = Mathf.Max(1, Mathf.CeilToInt(from * (1f - t)));
                _countLabel.Text = value.ToString();
            }),
            0f, 1f, from);
        _countTween.TweenCallback(Callable.From(() =>
        {
            _countLabel.Text = "GO!";
            FlashScreen();
        }));
        // 另一条时间线：透明度脉动，总共循环 3 次
        _pulseTween = CreateTween();
        _pulseTween.SetLoops(3);
        _pulseTween.TweenProperty(_countLabel, "modulate:a", 0.35f, 0.2)
            .SetTrans(Tween.TransitionType.Sine);
        _pulseTween.TweenProperty(_countLabel, "modulate:a", 1.0f, 0.2)
            .SetTrans(Tween.TransitionType.Sine);
    }
    private void FlashScreen()
    {
        StopTween(ref _flashTween);
        _flashRect.Modulate = new Color(1f, 0.15f, 0.15f, 0.55f);
        // 并行：屏幕闪红淡出 与 文字放大 同时进行
        _flashTween = CreateTween();
        _flashTween.SetParallel(true);
        _flashTween.TweenProperty(_flashRect, "modulate:a", 0.0f, 0.35)
            .SetTrans(Tween.TransitionType.Quad)
            .SetEase(Tween.EaseType.Out);
        _flashTween.TweenProperty(_countLabel, "scale", new Vector2(1.5f, 1.5f), 0.35)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.Out);
    }
    private static void StopTween(ref Tween? tween)
    {
        if (tween != null && tween.IsValid())
            tween.Kill();
        tween = null;
    }
}`
// 示例 3：受击反馈
const playerFeedbackCode = `using Godot;
public partial class PlayerFeedback : CharacterBody2D
{
    [Signal]
    public delegate void HpChangedEventHandler(int current, int max);
    [Export] public int MaxHp = 100;
    [Export] public float FlashBoost = 6.0f;
    [Export] public float BounceMultiplier = 1.25f;
    [Export] public float InvincibleTime = 0.8f;
    private Sprite2D _sprite;
    private Tween? _flashTween;
    private Tween? _bounceTween;
    private Tween? _knockTween;
    private Tween? _blinkTween;
    private int _hp;
    private bool _invincible;
    public int CurrentHp => _hp;
    public override void _Ready()
    {
        _sprite = GetNode<Sprite2D>("Sprite2D");
        _hp = MaxHp;
        EmitSignal(SignalName.HpChanged, _hp, MaxHp);
    }
    public void TakeDamage(int amount, Vector2 knockDirection = default)
    {
        if (_invincible || _hp <= 0)
            return;
        _hp = Mathf.Max(0, _hp - amount);
        EmitSignal(SignalName.HpChanged, _hp, MaxHp);
        _invincible = true; // 立刻无敌，防止同一帧连击多次
        PlayFlash();
        PlayBounce();
        PlayKnockback(knockDirection);
    }
    // 闪白：Modulate RGB 拉高到 > 1（过曝成白），再缓动回白色
    private void PlayFlash()
    {
        KillTween(ref _flashTween);
        _sprite.Modulate = new Color(FlashBoost, FlashBoost, FlashBoost, 1f);
        _flashTween = CreateTween();
        _flashTween.TweenProperty(_sprite, "modulate", Colors.White, 0.18)
            .SetTrans(Tween.TransitionType.Quad)
            .SetEase(Tween.EaseType.Out);
        // 闪白结束后再开始无敌闪烁，避免同时写 modulate 的 alpha
        _flashTween.TweenCallback(Callable.From(PlayBlink));
    }
    // 无敌闪烁：modulate:a 循环 4 轮，全部播完由 Finished 收尾
    private void PlayBlink()
    {
        KillTween(ref _blinkTween);
        _blinkTween = CreateTween();
        _blinkTween.SetLoops(4);
        _blinkTween.TweenProperty(_sprite, "modulate:a", 0.35f, InvincibleTime / 8.0f);
        _blinkTween.TweenProperty(_sprite, "modulate:a", 1.0f, InvincibleTime / 8.0f);
        _blinkTween.Finished += OnBlinkFinished;
    }
    private void OnBlinkFinished()
    {
        _sprite.Modulate = Colors.White;
        _invincible = false;
    }
    // 弹跳：瞬间压大 -> 带回弹地缩回
    private void PlayBounce()
    {
        KillTween(ref _bounceTween);
        _sprite.Scale = Vector2.One;
        _bounceTween = CreateTween();
        _bounceTween.TweenProperty(_sprite, "scale", Vector2.One * BounceMultiplier, 0.06)
            .SetTrans(Tween.TransitionType.Quad)
            .SetEase(Tween.EaseType.Out);
        _bounceTween.TweenProperty(_sprite, "scale", Vector2.One, 0.16)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.Out);
    }
    // 受击偏移：只动视觉子节点 Sprite2D，不碰物理位置
    private void PlayKnockback(Vector2 direction)
    {
        KillTween(ref _knockTween);
        _sprite.Position = Vector2.Zero;
        if (direction == Vector2.Zero)
            return;
        _knockTween = CreateTween();
        _knockTween.TweenProperty(_sprite, "position", direction.Normalized() * 8f, 0.05)
            .SetTrans(Tween.TransitionType.Quad)
            .SetEase(Tween.EaseType.Out);
        _knockTween.TweenProperty(_sprite, "position", Vector2.Zero, 0.12)
            .SetTrans(Tween.TransitionType.Quad)
            .SetEase(Tween.EaseType.InOut);
    }
    private static void KillTween(ref Tween? tween)
    {
        if (tween != null && tween.IsValid())
            tween.Kill();
        tween = null;
    }
    // 临时测试：按空格模拟受击（正式项目由怪物 / 碰撞回调调用）
    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed("ui_accept"))
        {
            Vector2 dir = GlobalPosition.DirectionTo(GetGlobalMousePosition());
            TakeDamage(15, dir);
        }
    }
}`
// 示例 4：AnimationPlayer 控制
const playerAnimatorCode = `using Godot;
public partial class PlayerAnimator : Node
{
    // 统一用 StringName 常量，避免拼写错误与重复分配
    private static readonly StringName Idle = "idle";
    private static readonly StringName Run = "run";
    private static readonly StringName Jump = "jump";
    private static readonly StringName Attack = "attack";
    private AnimationPlayer _anim;
    private bool _isLocked; // 正在播放不可打断的一次性动作
    public override void _Ready()
    {
        _anim = GetNode<AnimationPlayer>("AnimationPlayer");
        _anim.AnimationFinished += OnAnimationFinished; // 回调参数为 StringName
        PlaySafe(Idle);
    }
    // 由角色移动逻辑每帧调用：根据速度切换 idle / run
    public void UpdateMovement(Vector2 velocity)
    {
        if (_isLocked)
            return;
        PlaySafe(velocity.LengthSquared() > 1f ? Run : Idle);
    }
    public void Jump()
    {
        if (_isLocked || !_anim.HasAnimation(Jump))
            return;
        _isLocked = true;
        _anim.SpeedScale = 1.0f;
        _anim.Play(Jump); // 入门阶段先用安全单参数
    }
    public void Attack()
    {
        if (_isLocked || !_anim.HasAnimation(Attack))
            return;
        _isLocked = true;
        _anim.SpeedScale = 1.0f;
        _anim.Play(Attack);
        _anim.Seek(0.0, true); // 重置到第 0 秒并立刻应用属性
    }
    // 非循环动画播完触发：解锁并回到移动动画
    private void OnAnimationFinished(StringName animName)
    {
        if (animName != Jump && animName != Attack)
            return;
        _isLocked = false;
        if (_anim.CurrentAnimation != Run)
            PlaySafe(Idle);
    }
    // 安全播放：动画存在且不在播同一段时才切换
    private void PlaySafe(StringName name)
    {
        if (_anim.CurrentAnimation == name && _anim.IsPlaying())
            return;
        if (_anim.HasAnimation(name))
            _anim.Play(name);
    }
}`
// 示例 5：HUD
const hudCode = `using Godot;
public partial class Hud : CanvasLayer
{
    private Label _hpLabel;
    private ProgressBar _hpBar;
    private Button _pauseButton;
    private PlayerFeedback? _player;
    private Tween? _hpTween;
    private Tween? _lowHpTween;
    public override void _Ready()
    {
        _hpLabel = GetNode<Label>("%HpLabel");
        _hpBar = GetNode<ProgressBar>("%HpBar");
        _pauseButton = GetNode<Button>("%PauseButton");
        _hpBar.ShowPercentage = false;
        _hpBar.MaxValue = 100;
        _hpBar.Value = 100;
        _pauseButton.Pressed += OnPausePressed;
        // 找到同级 Player 订阅血量信号；订阅后同步一次当前血量作为初始值
        _player = GetNodeOrNull<PlayerFeedback>("../Player");
        if (_player != null)
        {
            _player.HpChanged += OnPlayerHpChanged;
            SetHp(_player.CurrentHp, _player.MaxHp);
        }
    }
    public void OnPlayerHpChanged(int current, int max)
    {
        SetHp(current, max);
    }
    // 数字立刻更新；血条 Tween 平滑滑动；低血量开启脉动
    public void SetHp(int current, int max)
    {
        max = Mathf.Max(1, max);
        current = Mathf.Clamp(current, 0, max);
        _hpLabel.Text = $"HP: {current} / {max}";
        _hpBar.MaxValue = max;
        // 先 Kill 再新建：新 TweenProperty 从 Value 的当前值出发
        KillTween(ref _hpTween);
        _hpTween = CreateTween();
        _hpTween.TweenProperty(_hpBar, "value", (double)current, 0.25)
            .SetTrans(Tween.TransitionType.Cubic)
            .SetEase(Tween.EaseType.Out);
        if (current > 0 && current <= max * 0.3f)
            StartLowHpPulse();
        else
            StopLowHpPulse();
    }
    private void StartLowHpPulse()
    {
        if (_lowHpTween != null && _lowHpTween.IsValid())
            return;
        _hpBar.Modulate = Colors.White;
        _lowHpTween = CreateTween();
        _lowHpTween.SetLoops(); // 不传参 = 无限循环
        _lowHpTween.TweenProperty(_hpBar, "modulate", new Color(1f, 0.35f, 0.35f, 1f), 0.35)
            .SetTrans(Tween.TransitionType.Sine);
        _lowHpTween.TweenProperty(_hpBar, "modulate", Colors.White, 0.35)
            .SetTrans(Tween.TransitionType.Sine);
    }
    private void StopLowHpPulse()
    {
        KillTween(ref _lowHpTween);
        _hpBar.Modulate = Colors.White;
    }
    private void OnPausePressed()
    {
        // 通过分组找到暂停菜单，不直接耦合节点路径
        if (GetTree().GetFirstNodeInGroup("pause_menu") is PauseMenu pauseMenu)
            pauseMenu.PauseGame();
        else
            GetTree().Paused = true;
    }
    private static void KillTween(ref Tween? tween)
    {
        if (tween != null && tween.IsValid())
            tween.Kill();
        tween = null;
    }
}`
// 示例 6：暂停菜单
const pauseMenuCode = `using Godot;
public partial class PauseMenu : CanvasLayer
{
    private Control _panel;
    private Button _resumeButton;
    private Button _restartButton;
    private Button _quitButton;
    private Tween? _popTween;
    public override void _Ready()
    {
        AddToGroup("pause_menu"); // 让 HUD 等通过分组找到自己
        Layer = 50;
        ProcessMode = Node.ProcessModeEnum.Always; // 暂停时也能收输入、播 Tween
        _panel = GetNode<Control>("%PausePanel");
        _resumeButton = GetNode<Button>("%ResumeButton");
        _restartButton = GetNode<Button>("%RestartButton");
        _quitButton = GetNode<Button>("%QuitButton");
        // 面板只在暂停期间处理输入
        _panel.ProcessMode = Node.ProcessModeEnum.WhenPaused;
        _panel.Visible = false;
        _resumeButton.Pressed += OnResumePressed;
        _restartButton.Pressed += OnRestartPressed;
        _quitButton.Pressed += OnQuitPressed;
    }
    // ESC（ui_cancel）切换暂停；本节点 Always，运行/暂停都能收到
    public override void _UnhandledInput(InputEvent @event)
    {
        if (!@event.IsActionPressed("ui_cancel"))
            return;
        if (GetTree().Paused)
            OnResumePressed();
        else
            PauseGame();
        GetViewport().SetInputAsHandled();
    }
    public override void _Process(double delta)
    {
        // 兜底：别的脚本直接把 Paused 设为 true 时也显示面板
        if (GetTree().Paused && !_panel.Visible)
            ShowPanel();
    }
    public void PauseGame()
    {
        GetTree().Paused = true;
        ShowPanel();
    }
    private void ShowPanel()
    {
        _panel.Visible = true;
        _panel.Modulate = new Color(1f, 1f, 1f, 0f);
        _panel.Scale = new Vector2(0.9f, 0.9f);
        _panel.PivotOffset = _panel.Size / 2f; // 布局完成后尺寸才正确
        KillTween(ref _popTween);
        _popTween = CreateTween();
        _popTween.SetParallel(true);
        _popTween.TweenProperty(_panel, "modulate:a", 1.0f, 0.18)
            .SetTrans(Tween.TransitionType.Sine)
            .SetEase(Tween.EaseType.Out);
        _popTween.TweenProperty(_panel, "scale", Vector2.One, 0.18)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.Out);
    }
    private void OnResumePressed()
    {
        GetTree().Paused = false;
        KillTween(ref _popTween);
        _panel.Visible = false;
    }
    private void OnRestartPressed()
    {
        // 先解除暂停，否则新场景一加载出来就是冻结状态
        GetTree().Paused = false;
        KillTween(ref _popTween);
        Error err = GetTree().ReloadCurrentScene();
        if (err != Error.Ok)
            GD.PushError($"重新加载场景失败: {err}");
    }
    private void OnQuitPressed()
    {
        GetTree().Quit();
    }
    private static void KillTween(ref Tween? tween)
    {
        if (tween != null && tween.IsValid())
            tween.Kill();
        tween = null;
    }
}`
// 场景切换最小用法
const sceneSwitchBasicsCode = `// 1) 按路径切换（最直接，日常最常用）
Error err1 = GetTree().ChangeSceneToFile("res://scenes/game_over.tscn");
if (err1 != Error.Ok) GD.PushError($"切换场景失败: {err1}");
// 2) 用已加载的 PackedScene 切换（适合预加载 / 校验资源）
PackedScene? packed = GD.Load<PackedScene>("res://scenes/game_over.tscn");
if (packed != null)
{
    Error err2 = GetTree().ChangeSceneToPacked(packed);
    if (err2 != Error.Ok) GD.PushError($"切换场景失败: {err2}");
}
// 3) 重开当前场景（Restart 按钮标配）
Error err3 = GetTree().ReloadCurrentScene();
if (err3 != Error.Ok) GD.PushError($"重新加载场景失败: {err3}");`
// 示例 7：淡入淡出过场（Autoload）
const sceneFadeCode = `using Godot;
// 建议做成 Autoload（注册名 SceneFade），切场景时它不会被一起销毁
public partial class SceneFade : CanvasLayer
{
    private ColorRect _rect;
    private Tween? _tween;
    private bool _transitioning;
    public override void _Ready()
    {
        Layer = 128; // 盖在所有 UI 之上
        ProcessMode = Node.ProcessModeEnum.Always; // 暂停时也能完成过场
        _rect = GetNode<ColorRect>("%FadeRect");
        _rect.SetAnchorsPreset(Control.LayoutPreset.FullRect);
        _rect.Color = new Color(0.03f, 0.03f, 0.05f, 1f);
        _rect.MouseFilter = Control.MouseFilterEnum.Ignore;
        FadeIn(0.4); // 启动游戏时从黑屏渐入
    }
    // 从黑幕渐亮到透明
    public void FadeIn(double duration = 0.4)
    {
        _transitioning = true;
        KillTween(ref _tween);
        _rect.Visible = true;
        _rect.MouseFilter = Control.MouseFilterEnum.Stop; // 渐入期间挡住点击
        _tween = CreateTween();
        _tween.TweenProperty(_rect, "color:a", 0.0f, duration)
            .SetTrans(Tween.TransitionType.Sine)
            .SetEase(Tween.EaseType.Out);
        _tween.TweenCallback(Callable.From(() =>
        {
            _rect.Visible = false;
            _rect.MouseFilter = Control.MouseFilterEnum.Ignore;
            _transitioning = false;
        }));
    }
    // 先渐黑，黑幕完全盖住后切换场景，再渐亮
    public void FadeOutAndChange(PackedScene nextScene, double duration = 0.35)
    {
        if (_transitioning)
            return; // 防重入：淡出过程中重复调用直接忽略
        _transitioning = true;
        KillTween(ref _tween);
        _rect.Visible = true;
        _rect.MouseFilter = Control.MouseFilterEnum.Stop;
        _tween = CreateTween();
        _tween.TweenProperty(_rect, "color:a", 1.0f, duration)
            .SetTrans(Tween.TransitionType.Sine)
            .SetEase(Tween.EaseType.In);
        _tween.TweenCallback(Callable.From(() =>
        {
            Error err = GetTree().ChangeSceneToPacked(nextScene);
            if (err != Error.Ok)
            {
                GD.PushError($"切换场景失败: {err}");
                _rect.MouseFilter = Control.MouseFilterEnum.Ignore;
                _transitioning = false;
                return;
            }
            // 不要在「当前 Tween 的回调」里 Kill 自己：先置空，再开一段淡入
            _tween = null;
            FadeIn(0.4);
        }));
    }
    private static void KillTween(ref Tween? tween)
    {
        if (tween != null && tween.IsValid())
            tween.Kill();
        tween = null;
    }
}`
// 示例 8：结算界面按钮
const gameOverCode = `using Godot;
public partial class GameOverMenu : CanvasLayer
{
    private SceneFade _fade;
    public override void _Ready()
    {
        ProcessMode = Node.ProcessModeEnum.Always;
        Layer = 60;
        // Autoload 注册名为 SceneFade，路径固定为 /root/SceneFade
        _fade = GetNode<SceneFade>("/root/SceneFade");
        GetNode<Button>("%RetryButton").Pressed += OnRetryPressed;
        GetNode<Button>("%TitleButton").Pressed += OnTitlePressed;
    }
    private void OnRetryPressed()
    {
        GetTree().Paused = false; // 兜底：确保没有残留的全局暂停
        Error err = GetTree().ReloadCurrentScene();
        if (err != Error.Ok)
            GD.PushError($"重新加载场景失败: {err}");
    }
    private void OnTitlePressed()
    {
        GetTree().Paused = false;
        PackedScene? titleScene = GD.Load<PackedScene>("res://scenes/title.tscn");
        if (titleScene == null)
        {
            GD.PushError("找不到 res://scenes/title.tscn");
            return;
        }
        // 带淡入淡出过场切回标题场景
        _fade.FadeOutAndChange(titleScene);
    }
}`
</script>

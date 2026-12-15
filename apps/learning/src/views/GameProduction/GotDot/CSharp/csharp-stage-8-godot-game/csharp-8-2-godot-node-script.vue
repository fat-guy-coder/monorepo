<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">C# 节点脚本基础：partial、生命周期与节点查找</h1>
          <p class="text-sm text-slate-500 mt-1">搞懂 Godot 的 C# 脚本模型、生命周期回调顺序，以及节点查找、创建与销毁的正确姿势</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第2节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 节点脚本模型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          节点脚本模型：partial、类名与源生成器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里，<strong>脚本就是挂在节点上的一个 C# 类</strong>。引擎通过这个类的实例驱动节点的生命周期、属性和信号。
          和普通控制台程序不同，Godot 的 C# 脚本有三条硬规矩，少一条就挂不上或编译不过：
        </p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>必须写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial</code></strong>：Godot 的源生成器会在编译时生成「另一半」类代码。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>类名 = 文件名</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Player.cs</code> 里就得是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class Player</code>，编辑器靠文件名识别并绑定脚本。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>继承节点类型</strong>：如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Node</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Node2D</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CharacterBody2D</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Control</code>，否则它只是普通 C# 类，挂不到节点上。</span></li>
        </ol>
        <div class="mb-4"><Code language="csharp" :code="playerModelCode" title="Player.cs" /></div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">元素</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不遵守的后果</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">public partial class</td>
                <td class="px-4 py-2 border border-slate-200">与源生成器生成的半类合并；引擎通过生成代码注册脚本路径、方法派发表、信号事件</td>
                <td class="px-4 py-2 border border-slate-200">编译报错 CS0260 / CS0751（Missing partial modifier）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">类名 = 文件名</td>
                <td class="px-4 py-2 border border-slate-200">编辑器挂载脚本时按文件名找类；生成器也以类名生成绑定信息</td>
                <td class="px-4 py-2 border border-slate-200">脚本挂不上节点，或提示找不到脚本类</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">: CharacterBody2D</td>
                <td class="px-4 py-2 border border-slate-200">决定能挂到哪类节点、能用哪些 API 和生命周期回调</td>
                <td class="px-4 py-2 border border-slate-200">类型不匹配时无法挂到目标节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">namespace（可选）</td>
                <td class="px-4 py-2 border border-slate-200">组织代码、避免同名类冲突；Godot 绑定脚本<strong>不依赖</strong>命名空间</td>
                <td class="px-4 py-2 border border-slate-200">不写也能跑；大项目不写容易类名冲突</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">[Export]</td>
                <td class="px-4 py-2 border border-slate-200">把属性暴露到 Inspector，策划/美术直接调数值，不用改代码</td>
                <td class="px-4 py-2 border border-slate-200">数值写死在代码里，每调一次都要重新编译</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">[GlobalClass]（可选）</td>
                <td class="px-4 py-2 border border-slate-200">注册为全局类，可在「添加节点」对话框里直接搜索到</td>
                <td class="px-4 py-2 border border-slate-200">只能在已有节点上手动挂脚本</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>为什么非要 partial？</strong>Godot 项目引用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Godot.SourceGenerators</code>（随 Godot 一起提供）。
          构建时，源生成器会为每个继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GodotObject</code> 的 partial 类生成补充代码：
          脚本路径标记 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[ScriptPath("res://...")]</code>（引擎靠它识别 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.cs</code> 为可挂载脚本）、
          虚方法派发表（把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 等登记给引擎）、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 委托生成的事件包装，以及 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 属性的默认值信息。
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">namespace</code> 是可选的：写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">namespace MyGame.Actors;</code> 再加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public partial class Player</code> 同样能挂到节点上，团队统一风格即可。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这套机制很像 <strong>Vue 单文件组件 / TypeScript 装饰器</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">partial class</code> 相当于把你的组件代码和编译器生成的辅助代码「拼在一起」；
            Godot 源生成器 ≈ Vue 编译器在编译期生成的渲染与更新代码，你看不到但没有它组件跑不起来；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">[Export]</code> 则像 Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">defineProps&lt;{ speed: number }&gt;()</code>——把外部可配置的参数显式声明出来，而不是写死在代码里。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里你常常手写业务 struct，再用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">//go:generate</code> 或 Protobuf / Wire 生成绑定、序列化代码，二者在编译期合并；
            Godot 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">partial class</code> + 源生成器就是同一思路的「语言内建版」：
            你只写业务逻辑，<code class="bg-teal-100 px-1 rounded text-xs font-mono">ScriptMethods</code> 派发表、信号事件、导出元数据全由生成器补全。
            区别是 Go 生成独立的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">_gen.go</code> 文件，而 C# 用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">partial</code> 把两部分直接合成一个类型。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：改了类名一定要同步改文件名</strong><br/>
            把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Player.cs</code> 重命名成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Hero.cs</code> 后，如果类还叫 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Player</code>，编辑器就无法把脚本和类对应起来，节点会报脚本加载失败；反过来也一样。
            重命名请用 IDE 的 Rename（会同步改文件名和类名），或在 Godot 文件系统面板里改，让两边保持一致。
          </p>
        </aside>
      </section>

      <!-- 2. Node 生命周期 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Node 生命周期：从进入场景树到离开
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的所有节点都是场景树（SceneTree）上的结点。节点生命周期就是<strong>进入场景树 → 在树中逐帧运行 → 离开场景树</strong>。
          引擎在关键时间点调用你重写的虚方法，这就是「生命周期回调」：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">回调</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发时机</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调用次数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_EnterTree()</td>
                <td class="px-4 py-2 border border-slate-200">节点进入场景树时（父节点先于子节点）</td>
                <td class="px-4 py-2 border border-slate-200">每次进树</td>
                <td class="px-4 py-2 border border-slate-200">加入节点组、连接 autoload 全局信号、初始化与树相关的状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_Ready()</td>
                <td class="px-4 py-2 border border-slate-200">节点及<strong>所有子节点</strong>都已进树后（子节点先于父节点）</td>
                <td class="px-4 py-2 border border-slate-200">每次进树（可用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RequestReady()</code> 手动重触发）</td>
                <td class="px-4 py-2 border border-slate-200">缓存节点引用、初始化 UI、播放初始动画、读取导出属性</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_Process(double delta)</td>
                <td class="px-4 py-2 border border-slate-200">每个渲染帧（帧率不固定）</td>
                <td class="px-4 py-2 border border-slate-200">每帧</td>
                <td class="px-4 py-2 border border-slate-200">视觉表现、UI 更新、计时、非物理逻辑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_PhysicsProcess(double delta)</td>
                <td class="px-4 py-2 border border-slate-200">每个物理帧（默认固定 60 次/秒，可由 <code class="bg-slate-100 px-1 rounded text-xs font-mono">physics_ticks_per_second</code> 调整）</td>
                <td class="px-4 py-2 border border-slate-200">每物理帧</td>
                <td class="px-4 py-2 border border-slate-200">角色/物理体移动、碰撞检测、射线、需要稳定步长的逻辑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_Input(InputEvent)</td>
                <td class="px-4 py-2 border border-slate-200">有输入事件时（键盘、鼠标、手柄、触摸）</td>
                <td class="px-4 py-2 border border-slate-200">每个输入事件</td>
                <td class="px-4 py-2 border border-slate-200">全局快捷键、暂停切换、相机切换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_ExitTree()</td>
                <td class="px-4 py-2 border border-slate-200">节点即将离开场景树时（<code class="bg-slate-100 px-1 rounded text-xs font-mono">RemoveChild</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code> / 切场景 / 退出）</td>
                <td class="px-4 py-2 border border-slate-200">每次离树</td>
                <td class="px-4 py-2 border border-slate-200">清理外部引用、断开手动连接的信号、保存状态</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          假设场景树里有一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Root</code>，下面挂了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Child</code>。
          运行场景时，引擎先按 <strong>自顶向下</strong> 发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>；整棵子树进树后，再按 <strong>自底向上</strong> 调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>；
          离开时反过来，先子后父调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code>：
        </p>
        <ol class="space-y-1 mb-4 text-slate-600 text-sm leading-relaxed">
          <li>1. Root 进入场景树 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Root._EnterTree()</code></li>
          <li>2. Child 进入场景树 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Child._EnterTree()</code></li>
          <li>3. 整棵子树都在树里了 → 先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Child._Ready()</code>，再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Root._Ready()</code></li>
          <li>4. 每帧交替调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>（固定步长）与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>（渲染帧）</li>
          <li>5. 被 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 或移出树 → 先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Child._ExitTree()</code>，再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Root._ExitTree()</code></li>
        </ol>
        <div class="mb-4"><Code language="text" :code="lifecycleSceneText" title="场景树结构" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">用两个小脚本打印时序（Root 只打印前 2 帧，观察完自行关闭 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>）：</p>
        <div class="mb-4"><Code language="csharp" :code="lifecycleRootCode" title="LifecycleRoot.cs" /></div>
        <div class="mb-4"><Code language="csharp" :code="lifecycleChildCode" title="LifecycleChild.cs" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行场景后的输出（运行中手动调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Root.QueueFree()</code> 或切换场景观察退出顺序）：</p>
        <div class="mb-4"><Code language="text" :code="lifecycleOutput" title="📟 输出" /></div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把节点生命周期想成一场舞台剧：<code class="bg-orange-100 px-1 rounded text-xs font-mono">_EnterTree</code> 是演员从后台走上舞台；
            <code class="bg-orange-100 px-1 rounded text-xs font-mono">_Ready</code> 是等所有道具、布景、配角全部就位后，主角才能说第一句台词——所以 <strong>子节点的 _Ready 先于父节点</strong>（道具先摆好，主角才登场）；
            <code class="bg-orange-100 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-orange-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 是每一幕的表演；<code class="bg-orange-100 px-1 rounded text-xs font-mono">_ExitTree</code> 则是下台前收拾自己带来的东西（道具先撤，主角后撤）。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 Go 服务里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main()</code> 的启动编排：<code class="bg-teal-100 px-1 rounded text-xs font-mono">_EnterTree</code> 像把依赖注册进容器/路由表（构造阶段）；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">_Ready</code> 像所有依赖就绪后开始监听端口/启动 consumer（可以对外服务了）；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">_Process</code> 像事件循环每轮 tick；<code class="bg-teal-100 px-1 rounded text-xs font-mono">_ExitTree</code> 像优雅停机 <code class="bg-teal-100 px-1 rounded text-xs font-mono">defer shutdown()</code>——先让子模块收尾，再关主服务。
            区别是 Godot 的顺序由<strong>场景树结构</strong>决定（子节点先 Ready / 先 Exit），Go 的 defer 是 LIFO。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要以为父节点的 _Ready 一定比所有节点都早</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 是自底向上的：父节点 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 执行时子节点已经 Ready，但<strong>同级兄弟节点</strong>不一定按你想的顺序 Ready。
            如果 A 在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 里就要调用 B 的初始化方法，把 B 的初始化放 B 自己的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code>，或用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code> 推迟到帧尾，或调整成父子层级。
          </p>
        </aside>
      </section>

      <!-- 3. 逐帧回调与开关 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          逐帧回调：_Process 与 _PhysicsProcess 怎么选
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者都每帧被调用，都传入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">double delta</code>（单位秒，距上次调用的间隔），但触发节奏完全不同：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_Process(double delta)</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_PhysicsProcess(double delta)</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调用频率</td>
                <td class="px-4 py-2 border border-slate-200">跟随渲染帧率（144Hz 屏可能 144 次/秒，卡顿帧会跳）</td>
                <td class="px-4 py-2 border border-slate-200">固定步长，默认 60 次/秒（项目设置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">physics/common/physics_ticks_per_second</code>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">delta 值</td>
                <td class="px-4 py-2 border border-slate-200">每帧都不一样，波动大</td>
                <td class="px-4 py-2 border border-slate-200">基本恒定（默认约 0.0167），偶尔掉帧会连调多次</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合做什么</td>
                <td class="px-4 py-2 border border-slate-200">相机平滑跟随、UI 动画、计时器显示、非物理的视觉表现</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CharacterBody2D</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">RigidBody2D</code> 移动、碰撞相关、射线、需要可复现的物理逻辑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">混用的后果</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里改物理体位置/速度 → 速度随帧率变化、高速穿透、抖动</td>
                <td class="px-4 py-2 border border-slate-200">把纯视觉逻辑放这里，高刷屏用户会看到「卡」的动画（60 次更新/秒）</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Process</code> ≈ 浏览器 <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame(cb)</code>：跟着屏幕刷新走，参数是上一帧到这一帧的时间差，适合视觉动画；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> ≈ 游戏里固定步长的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setInterval(tick, 16.67)</code> 逻辑循环：不管渲染卡不卡，物理世界都按固定节奏推进，保证碰撞判定稳定。
            一句话：<strong>画面走渲染帧，物理走固定帧</strong>。
          </p>
        </aside>
        <p class="text-slate-600 mb-4 leading-relaxed">
          另外还有输入回调：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_Input(InputEvent @event)</code> 在所有输入事件到达时触发
          （参数名写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@event</code> 是因为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">event</code> 是 C# 关键字）；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_UnhandledInput(InputEvent @event)</code> 只在事件<strong>没有被 UI 等处理</strong>后才触发——
          做游戏操作（射击、跳跃触发）优先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code>，避免点按钮时角色也跟着跳。下面的 <strong>Turret.cs</strong> 把几种回调与开关串在一起：
        </p>
        <div class="mb-4"><Code language="csharp" :code="turretCode" title="Turret.cs" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcess(false/true)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPhysicsProcess(false/true)</code>：开关对应的每帧回调。不用逐帧跑的节点关掉它，连 C# 到引擎的桥接调用开销都省了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcessInput(false/true)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcessUnhandledInput(false/true)</code>：对应开关 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Input</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_UnhandledInput</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>关闭后节点仍在场景树里，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 等其他回调不受影响，重新打开即可恢复。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>大量「不需要每帧跑」的节点（已死的敌人、暂停的炮塔、收起的面板）应主动调用
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code>，这比到处写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">if (!active) return;</code> 更干净。
            游戏暂停时，可把需要继续响应的管理节点的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ProcessMode</code> 设为 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ProcessModeEnum.Always</code>。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：一次性 UI/节奏操作别在 _PhysicsProcess 里轮询</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Input.IsActionJustPressed</code> 在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里可用于跳跃这类判定；
            但暂停菜单、技能选择等与界面/节奏相关的操作，放到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_UnhandledInput</code> 里用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">@event.IsActionPressed("pause")</code> 处理更可靠，避免低帧率时同一次按键被多个物理帧重复消费。
          </p>
        </aside>
      </section>

      <!-- 4. 节点获取与缓存 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          节点获取与缓存：GetNode、唯一名称与导出 NodePath
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          脚本常常要访问同场景里的其他节点（玩家拿到自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimatedSprite2D</code>、HUD 拿到血条 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProgressBar</code>）。先看几条获取路径的对比：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">找不到节点时</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetNode&lt;T&gt;(path)</td>
                <td class="px-4 py-2 border border-slate-200">打印错误日志并返回 null（继续使用会空引用崩溃）</td>
                <td class="px-4 py-2 border border-slate-200">结构固定、必须存在的子节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetNode&lt;T&gt;("%Name")</td>
                <td class="px-4 py-2 border border-slate-200">同上</td>
                <td class="px-4 py-2 border border-slate-200">频繁使用的关键节点，用唯一名称脱离层级路径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetNodeOrNull&lt;T&gt;(path)</td>
                <td class="px-4 py-2 border border-slate-200">安静返回 null，不打印错误</td>
                <td class="px-4 py-2 border border-slate-200">可选节点（某些角色才有的耐力条、二段跳组件）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">HasNode(path)</td>
                <td class="px-4 py-2 border border-slate-200">返回 false</td>
                <td class="px-4 py-2 border border-slate-200">先探测再决定是否获取，做防御式编程</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">[Export] NodePath</td>
                <td class="px-4 py-2 border border-slate-200">路径在编辑器里由人拖入，运行时再 GetNode 解析</td>
                <td class="px-4 py-2 border border-slate-200">会被重构/挪动位置的跨模块引用，避免写死字符串</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>相对路径</strong>：从当前节点出发。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"AnimatedSprite2D"</code> 是直接子节点，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"Visual/Sprite2D"</code> 是子节点的子节点，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"../Camera2D"</code> 是兄弟节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>绝对路径</strong>：以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/root/</code> 开头，如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"/root/Main/Player"</code>。适合访问 autoload 单例，但场景结构一改就断，能不用就不用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>唯一名称 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%Name</code></strong>：场景树里右键节点 →「访问为唯一名称（Access as Unique Name）」，节点名旁出现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%</code> 标记。之后在<strong>同一场景</strong>的任意脚本里都能用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;("%Name")</code> 找到它，节点怎么挪层级都不受影响。</span></li>
        </ul>
        <div class="mb-4"><Code language="csharp" :code="hudLookupCode" title="PlayerHud.cs" /></div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetNode</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.querySelector()</code>（按路径找 DOM）；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">%Name</code> 唯一名称 ≈ Vue 模板的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref="hpBar"</code> / React 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useRef</code>——名字唯一，不用关心模板层级；
            「在 _Ready 里缓存一次」≈ 不要在每次渲染/事件里重新 querySelector，而是拿到元素引用后复用。区别是 DOM 查询返回 null 很温和，Godot 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetNode</code> 找不到会往控制台打红色错误，开发期很显眼。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">_Ready</code> 里集中查找并缓存节点引用，像 Go 服务启动时做依赖注入：在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main()</code> 里一次性初始化 DB、Redis、logger，塞进 handler 字段复用；
            而「每帧 <code class="bg-teal-100 px-1 rounded text-xs font-mono">GetNode</code>」相当于每个 HTTP 请求都重新 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sql.Open()</code> 一次。
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">[Export] NodePath</code> 则很像通过配置/构造参数注入依赖，而不是硬编码全局路径。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：在 _Ready 里查找一次，存成私有字段，之后直接使用</strong><br/>
            不要在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里反复调 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GetNode</code>——每一步都要解析路径、遍历子节点、检查类型，60 次/秒 × 几百个节点就是可观的浪费。
            标准模板：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">private Sprite2D _sprite = null!;</code> 在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready()</code> 里赋值，之后全程用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_sprite</code>。
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">= null!</code> 告诉可空检查器「放心，_Ready 会赋值」。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：GetNode 只能在节点已经进入场景树后调用</strong><br/>
            在构造函数、字段初始化或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_EnterTree</code> 之前调 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode</code> 会报 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Condition "!is_inside_tree()" is true</code>。
            即使节点在树里，<strong>子节点</strong>也要等整棵子树初始化完成才可安全访问——统一放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 最稳。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">%Name</code> 只对<strong>同一场景（同一 owner）</strong>内设置了唯一名称的节点生效，跨场景或代码 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new</code> 出来且未设 Owner 的节点找不到。
          </p>
        </aside>
      </section>

      <!-- 5. 动态创建与销毁 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          动态创建、删除与重挂节点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          预摆好的节点是静态的；子弹、掉落物、敌人、飘字、特效通常在运行时由代码创建和销毁。先记牢这组 API：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">new Sprite2D()</td>
                <td class="px-4 py-2 border border-slate-200">创建纯代码节点（没有场景文件）</td>
                <td class="px-4 py-2 border border-slate-200">适合简单一次性对象；复杂对象优先用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AddChild(node)</td>
                <td class="px-4 py-2 border border-slate-200">挂到当前节点下，进入场景树</td>
                <td class="px-4 py-2 border border-slate-200">父节点已在树中时立即触发 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_EnterTree</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">RemoveChild(node)</td>
                <td class="px-4 py-2 border border-slate-200">把节点摘下，但对象仍在内存里</td>
                <td class="px-4 py-2 border border-slate-200">触发 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code>；不释放，可再次 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddChild</code> 复用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">QueueFree()</td>
                <td class="px-4 py-2 border border-slate-200">请求在当前帧结束时安全销毁节点</td>
                <td class="px-4 py-2 border border-slate-200"><strong>销毁节点的标准方式</strong>；触发 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ExitTree</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Free()</td>
                <td class="px-4 py-2 border border-slate-200">立即销毁节点</td>
                <td class="px-4 py-2 border border-slate-200">很少直接用；在信号/物理回调里调用容易崩溃</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Reparent(newParent, true)</td>
                <td class="px-4 py-2 border border-slate-200">重挂到另一个父节点下</td>
                <td class="px-4 py-2 border border-slate-200">第二参 <code class="bg-slate-100 px-1 rounded text-xs font-mono">keepGlobalTransform</code> 为 true 时保持世界坐标不变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetParent&lt;T&gt;()</td>
                <td class="px-4 py-2 border border-slate-200">取父节点并转成类型 T</td>
                <td class="px-4 py-2 border border-slate-200">找不到或类型不符会报错/返回 null</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetChildren()</td>
                <td class="px-4 py-2 border border-slate-200">获取所有子节点列表</td>
                <td class="px-4 py-2 border border-slate-200">返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Godot.Collections.Array&lt;Node&gt;</code>；配合 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetChildCount()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetChild(i)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">IsInstanceValid(node)</td>
                <td class="px-4 py-2 border border-slate-200">判断 Godot 对象是否还活着</td>
                <td class="px-4 py-2 border border-slate-200">外部引用可能已被销毁，访问前先检查</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">下面用一个示例把创建、摘除、销毁、重挂、遍历子节点串起来：</p>
        <div class="mb-4"><Code language="csharp" :code="dynamicNodeCode" title="Spawner.cs" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>AddChild 的时机</strong>：父节点已在树里时，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild</code> 会立刻触发新节点的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>；所以要提前设好 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Direction</code>，或在 AddChild 之后再设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GlobalPosition</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>QueueFree 是延迟的</strong>：调用当帧节点还在，帧末才真正释放并触发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code>；可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsQueuedForDeletion()</code> 防止重复排队。RemoveChild 只是摘下不释放，不再需要时必须用 QueueFree，否则内存泄漏。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>IsInstanceValid 防悬空引用</strong>：节点销毁后，手里的 C# 引用指向失效的 Godot 对象，直接访问会抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectDisposedException</code> / dangling pointer。对外部传入的节点引用先检查再使用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Owner 与 % 唯一名称</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild</code> 不设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Owner</code>；只有属于某个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code> 实例的节点才按场景 owner 支持 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%</code> 查找，纯代码 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 的节点不要指望用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%</code>。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            <code class="bg-orange-100 px-1 rounded text-xs font-mono">AddChild</code> 像把新员工领进部门（进部门后立刻参加晨会）；<code class="bg-orange-100 px-1 rounded text-xs font-mono">RemoveChild</code> 像暂时借调出去——人还在公司，只是不在这个部门干活，随时可以调回来；
            <code class="bg-orange-100 px-1 rounded text-xs font-mono">QueueFree</code> 像正式办理离职——当天还在交接，下班时离开且不再回来；<code class="bg-orange-100 px-1 rounded text-xs font-mono">Free</code> 则是当场开除，正在开的会（物理回调）里直接走人，桌面全乱。
            <code class="bg-orange-100 px-1 rounded text-xs font-mono">Reparent</code> 就是跨部门调岗，<code class="bg-orange-100 px-1 rounded text-xs font-mono">keepGlobalTransform</code> 表示「工位不变，只换汇报关系」。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：遍历子节点时不要一边删一边改容器</strong><br/>
            在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">foreach (Node child in GetChildren())</code> 里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RemoveChild(child)</code> 会修改迭代中的数组，导致漏删甚至报错；在物理/信号回调里调 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Free()</code> 更是直接崩溃。
            正确做法：用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code>（延迟到帧尾），或先复制到列表再操作，必要时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code> 推迟到帧尾执行。
          </p>
        </aside>
      </section>

      <!-- 6. 节点组 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          节点组：AddToGroup 与 GetNodesInGroup
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          节点组（Group）是 Godot 给节点打的「标签」。敌人加入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"enemies"</code> 组后，炸弹爆炸时不需要知道场景里有哪些敌人、它们在哪，
          直接向场景树要「所有在 enemies 组里的节点」即可。这是<strong>解耦</strong>的重要工具：生产者只管登记，消费者只管查询，双方互不依赖具体路径。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AddToGroup("enemies")</td>
                <td class="px-4 py-2 border border-slate-200">把节点加入组，通常在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_EnterTree</code> 里调用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">RemoveFromGroup("enemies")</td>
                <td class="px-4 py-2 border border-slate-200">移出组；也可以在编辑器 Node → Groups 面板配置静态组</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">IsInGroup("enemies")</td>
                <td class="px-4 py-2 border border-slate-200">判断节点是否在组里，常用于碰撞回调判断「撞到的是不是敌人」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetTree().GetNodesInGroup("enemies")</td>
                <td class="px-4 py-2 border border-slate-200">返回<strong>当前在场景树中</strong>且属于该组的全部节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetTree().GetFirstNodeInGroup("player")</td>
                <td class="px-4 py-2 border border-slate-200">只取第一个匹配节点，适合查找唯一的玩家/管理器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetGroups()</td>
                <td class="px-4 py-2 border border-slate-200">返回该节点所属的所有组名，调试时很有用</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">下面两个脚本演示典型用法：敌人进树自动登记，炸弹爆炸时批量结算伤害（<strong>Enemy.cs 与 Bomb.cs 是两个文件</strong>）：</p>
        <div class="mb-4"><Code language="csharp" :code="groupCode" title="Enemy.cs / Bomb.cs" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>组关系保存在节点上</strong>：节点离开场景树后不会出现在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNodesInGroup</code> 结果里，重新进树后又会自动出现，不需要手动重新加入。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>组名建议用常量</strong>：避免拼错字符串导致查不到，例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public const string GroupEnemies = "enemies";</code> 统一引用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>批量操作注意树结构变化</strong>：遍历 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNodesInGroup</code> 时若被调用方法会立刻 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveChild</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Free</code>，应先复制列表或只用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>组 ≠ 信号</strong>：组适合「一次性查询一批节点」；节点状态变化要通知别人，用下一节的信号（Signal）或 C# 事件更合适。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            节点组就像 Go 微服务里的<strong>服务注册表</strong>（如用 etcd / Consul / 内存 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string][]Service</code> 维护的注册表）：
            每个实例启动时把自己注册进 <code class="bg-teal-100 px-1 rounded text-xs font-mono">"enemies"</code> 这个服务名（<code class="bg-teal-100 px-1 rounded text-xs font-mono">AddToGroup</code>），下线时注销；
            调用方不关心实例地址，直接向注册表要「所有健康的 enemies 实例」（<code class="bg-teal-100 px-1 rounded text-xs font-mono">GetNodesInGroup</code>）然后广播调用。
            注意 Godot 的组只是「标签 + 遍历查询」，不提供权重、健康检查、负载均衡，适合游戏内小规模场景。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>编辑器里也能配置组：选中节点 → 右侧 Node 标签 → Groups → 输入组名点 Add，节点一进场景就自带组。
            适合「敌人」「可收集物」这类由美术/策划在场景里摆好的节点；代码动态生成的节点仍在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Ready</code> 里调 <code class="bg-blue-100 px-1 rounded text-xs font-mono">AddToGroup</code>。
          </p>
        </aside>
      </section>

      <!-- 7. 完整示例：玩家控制器 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          完整示例①：玩家控制器 Player.cs（移动 + 动画朝向翻转）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面几节拼起来：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 属性、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 缓存节点、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 做重力/移动、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimatedSprite2D.FlipH</code> 控制朝向，以及 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddToGroup("player")</code> 便于其他节点找到玩家。
        </p>
        <div class="mb-4"><Code language="text" :code="playerSceneText" title="Player 场景结构" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          需要先在 <strong>项目设置 → 输入映射（Input Map）</strong> 添加三个动作：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">move_left</code>（A / 左方向键）、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">move_right</code>（D / 右方向键）、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">jump</code>（空格）。
        </p>
        <div class="mb-4"><Code language="csharp" :code="playerControllerCode" title="Player.cs" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行后动画与朝向的状态切换逻辑：</p>
        <div class="mb-4"><Code language="text" :code="playerStateText" title="📟 状态切换规则" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>重力只在空中累加</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (!IsOnFloor())</code> 避免站地面时速度无限向下累积。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>朝向翻转</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FlipH</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimatedSprite2D</code> 的水平翻转属性，向左走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">direction &lt; 0</code> 时为 true，向右为 false；纯视觉表现，不影响碰撞体。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>收尾必须是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Velocity = velocity; MoveAndSlide();</code></strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code> 靠 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide</code> 应用速度并处理碰撞，漏写角色就原地不动。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>delta 是 double</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Gravity * (float)delta</code> 显式转 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float</code>，因为 2D 向量分量是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float</code>。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：所有 GetNode 集中放 _Ready，所有物理移动集中放 _PhysicsProcess</strong><br/>
            这是标准模板：成员变量只声明私有字段；<code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code> 只做「查找 + 初始化」；<code class="bg-emerald-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 只做「读输入 → 算速度 → 移动 → 更新表现」。
            拆出 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">UpdateVisual</code> 这类私有方法，后面接入状态机（idle / run / jump / attack）时只需替换状态分支。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：AnimatedSprite2D 必须配好 SpriteFrames 动画名</strong><br/>
            代码里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Play("idle")</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Play("run")</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Play("jump")</code> 要求 SpriteFrames 里确实存在同名动画，否则会持续警告 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Animation 'idle' doesn't exist</code>，角色看起来静止不动。
            只有一张静态图时，换成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Sprite2D</code> 并用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_sprite.FlipH = direction &lt; 0f;</code> 即可。
          </p>
        </aside>
      </section>

      <!-- 8. 完整示例：生成子弹与敌人 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          完整示例②：生成子弹与敌人（场景实例化 + 自动清理）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          实战里动态对象几乎都来自<strong>场景文件</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tscn</code>）而不是纯代码 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code>：场景文件里已配好贴图、碰撞形状、脚本、动画。
          代码只负责 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate</code>、设位置、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild</code>。这节把「GameWorld 生成者」和「Bullet 自销毁」配成一对：
        </p>
        <div class="mb-4"><Code language="text" :code="worldSceneText" title="主场景与子弹/敌人场景结构" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          子弹脚本 <strong>Bullet.cs</strong>：进树时登记 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"projectiles"</code> 组，接上碰撞信号，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SceneTreeTimer</code> 到期自动销毁，撞到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"enemies"</code> 组的节点也销毁自己：
        </p>
        <div class="mb-4"><Code language="csharp" :code="bulletCode" title="Bullet.cs" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          生成者 <strong>GameWorld.cs</strong>：持有两个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] PackedScene</code>（在 Inspector 里把 Bullet.tscn / Enemy.tscn 拖进去），
          鼠标按下对应动作时实例化并挂到容器节点下：
        </p>
        <div class="mb-4"><Code language="csharp" :code="gameWorldCode" title="GameWorld.cs" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>用容器节点收纳动态对象</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullets</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemies</code> 两个空 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code> 让场景树保持整齐，清场时遍历容器 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren()</code> 即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>先 AddChild 再设 GlobalPosition</strong>：节点进树后才与场景树建立全局变换关系，位置更直观，也不怕容器有偏移；普通属性（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Direction</code>）可在 AddChild 前设好。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>对象自己负责清理自己</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet</code> 超时或命中敌人时自己 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>，调用方不需要记着「谁生成的谁回收」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span><strong>用组做碰撞判定</strong>：子弹碰撞回调里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">body.IsInGroup("enemies")</code> 判断对方类型，比写死名字或路径灵活得多。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：定时生成敌人可以这样做</strong><br/>
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">GetTree().CreateTimer(2.0).Timeout += SpawnRandomEnemy;</code> 只会在 2 秒后触发一次；
            想持续刷怪，在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里维护倒计时字段，到 0 就生成并重置；或者给场景放一个勾选 Autostart 的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Timer</code> 节点并连接它的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Timeout</code> 信号。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Export 的 PackedScene 忘了拖就空引用</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export] public PackedScene BulletScene { get; set; } = null!;</code> 只是告诉 C#「我会在 Inspector 里赋值」；
            忘记把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Bullet.tscn</code> 拖进去时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">BulletScene.Instantiate&lt;Bullet&gt;()</code> 会直接 NullReferenceException。
            稳妥写法：在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 里检查 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (BulletScene == null) GD.PushError(...)</code>，或打开场景逐个核对导出字段。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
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
              <tr><td class="px-4 py-2 border border-slate-200">CS0260 / CS0751：缺少 partial 修饰符</td>
                <td class="px-4 py-2 border border-slate-200">类声明忘了写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code>，与源生成器生成的半类冲突</td>
                <td class="px-4 py-2 border border-slate-200">改成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public partial class Xxx : Node...</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">编辑器里脚本挂不上 / 找不到类</td>
                <td class="px-4 py-2 border border-slate-200">类名与文件名不一致，或没继承 Godot 节点类型</td>
                <td class="px-4 py-2 border border-slate-200">统一类名=文件名（不含 .cs），继承对应节点类型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Node not found: "Sprite2D" (relative to "/root/Main/Player")</td>
                <td class="px-4 py-2 border border-slate-200">路径拼错、大小写不符、层级改了，或节点名自动加了后缀（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Sprite2D2</code>）</td>
                <td class="px-4 py-2 border border-slate-200">核对真实节点名；关键节点改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">%</code> 唯一名称</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Condition "!is_inside_tree()" is true</td>
                <td class="px-4 py-2 border border-slate-200">在构造函数、字段初始化或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_EnterTree</code> 之前调 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode</code></td>
                <td class="px-4 py-2 border border-slate-200">把节点查找统一移到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 里</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">移动抖动、速度随帧率变化、高速穿墙</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里修改物理体速度并 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide</code></td>
                <td class="px-4 py-2 border border-slate-200">物理移动全部移到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">崩溃：Object was freed while in use</td>
                <td class="px-4 py-2 border border-slate-200">在信号、碰撞或物理回调里直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Free()</code> 节点</td>
                <td class="px-4 py-2 border border-slate-200">一律改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree()</code>，让引擎在帧尾安全释放</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">ObjectDisposedException / dangling pointer</td>
                <td class="px-4 py-2 border border-slate-200">手里缓存的节点已被销毁，之后又访问了它</td>
                <td class="px-4 py-2 border border-slate-200">访问前先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsInstanceValid(node)</code>；销毁后及时置 null</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">% 唯一名称找不到节点</td>
                <td class="px-4 py-2 border border-slate-200">节点没勾选「访问为唯一名称」，或不是同一场景 owner（跨场景/代码 new）</td>
                <td class="px-4 py-2 border border-slate-200">右键节点勾选 Access as Unique Name；跨场景用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export] NodePath</code> 或组</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">点 UI 按钮时角色也跟着跳/射击</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Input</code> 里处理游戏操作，没区分事件是否已被 UI 消费</td>
                <td class="px-4 py-2 border border-slate-200">游戏操作改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_UnhandledInput</code>，或处理后 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetInputAsHandled()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">子弹/敌人永远不消失</td>
                <td class="px-4 py-2 border border-slate-200">只 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddChild</code> 不销毁，或只 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RemoveChild</code> 没 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code></td>
                <td class="px-4 py-2 border border-slate-200">加超时销毁（Timer 或倒计时），命中后 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree()</code></td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：改了 C# 代码后 Godot 编辑器要重新构建</strong><br/>
            在编辑器里跑场景时，如果代码改了没重新编译，运行的是旧程序集。点编辑器右上角「构建（Build）」，或命令行执行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet build</code>；
            新增/删除 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export]</code> 属性后 Inspector 可能要重新加载场景才刷新。排查诡异问题时，先看「输出（Output）」面板里的第一行红色错误，通常直接指出缺失的节点路径或编译错误。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：控件的 _Ready 在隐藏时也会执行</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">visible = false</code> 隐藏的界面节点依然在场景树里，<code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 照常调用。
            想让隐藏面板不再逐帧跑逻辑，切换显隐时手动 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetProcess(visible)</code>，或者把界面做成独立场景、需要时再 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Instantiate</code> + <code class="bg-amber-100 px-1 rounded text-xs font-mono">AddChild</code>，关闭时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code>。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：给每个脚本写清「节点契约」注释</strong><br/>
            脚本顶部用注释写明：挂在什么类型的节点上、场景里必须有哪些子节点、哪些 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Export]</code> 字段必须在 Inspector 赋值。
            例如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">// 挂在 CharacterBody2D；需要子节点 AnimatedSprite2D；输入动作 move_left/move_right/jump</code>。
            换人接手或把场景复制到新关卡时，照着契约核对就不会漏节点、漏导出字段。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>Godot C# 脚本必须 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public partial class 类名 : 节点类型</code>，<strong>类名 = 文件名</strong>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code> 是为了配合源生成器生成脚本绑定代码。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>生命周期顺序：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>（父先）→ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>（子先）→ <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code>（子先）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>物理移动放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>（固定步长），视觉/UI 放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code>（可变帧率）；不需要逐帧逻辑就 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>节点查找用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">%</code> 唯一名称 / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] NodePath</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNodeOrNull&lt;T&gt;</code>，并且<strong>在 _Ready 里查一次缓存下来</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>动态节点：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate&lt;T&gt;()</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild</code> 创建，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code> 销毁（别用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Free</code>），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveChild</code> 保留对象，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsInstanceValid</code> 防悬空引用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span>
            <span>节点组 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddToGroup</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().GetNodesInGroup</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsInGroup</code> 用于按「类别」批量查找和碰撞判定，避免写死路径。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          现在你已经能让节点自己「活起来」了：进树初始化、每帧行动、离开时清理。
          下一节学习节点之间最常用的通信方式——<strong>信号与事件</strong>（Signal / C# event / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Signal]</code> 委托），
          让按钮、血量、死亡、得分这些变化不再靠轮询或全局查找，而是由源头发起通知。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-1-godot-csharp-setup'" text="← 上一节：在 Godot 中启用 C#" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-3-godot-signals-csharp'" text="下一节：信号与事件 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "节点脚本模型：partial 与源生成器" },
  { id: "sec-2", name: "Node 生命周期" },
  { id: "sec-3", name: "_Process 与 _PhysicsProcess" },
  { id: "sec-4", name: "节点获取与缓存" },
  { id: "sec-5", name: "动态创建、删除与重挂" },
  { id: "sec-6", name: "节点组" },
  { id: "sec-7", name: "完整示例：玩家控制器" },
  { id: "sec-8", name: "完整示例：生成子弹与敌人" },
  { id: "sec-9", name: "常见错误排查" },
  { id: "sec-10", name: "小结" },
]

// 1. 节点脚本模型
const playerModelCode = `// 文件：Player.cs
// 1) 类名必须与文件名一致：Player.cs → class Player
// 2) 必须继承 Godot 的节点类型（这里是 CharacterBody2D）
// 3) 必须写 partial：Godot 源生成器会生成另一半
using Godot;

public partial class Player : CharacterBody2D
{
    // 导出属性：在编辑器 Inspector 里可调
    [Export] public float Speed { get; set; } = 300.0f;

    public override void _Ready()
    {
        GD.Print($"Player 已进入场景，速度 = {Speed}");
    }
}`

// 2. 生命周期
const lifecycleSceneText = `Main (Node, 挂 LifecycleRoot.cs)
└── Child (Node, 挂 LifecycleChild.cs)`

const lifecycleRootCode = `using Godot;

public partial class LifecycleRoot : Node
{
    private int _frames;

    public override void _EnterTree()
    {
        GD.Print("[Root] _EnterTree：节点刚进入场景树");
    }

    public override void _Ready()
    {
        GD.Print("[Root] _Ready：所有子节点都准备好了");
    }

    public override void _Process(double delta)
    {
        _frames++;
        GD.Print($"[Root] _Process 第 {_frames} 帧，delta = {delta:F4}");
        if (_frames >= 2)
            SetProcess(false); // 只观察前 2 帧，然后关掉，避免刷屏
    }

    public override void _ExitTree()
    {
        GD.Print("[Root] _ExitTree：节点即将离开场景树");
    }
}`

const lifecycleChildCode = `using Godot;

public partial class LifecycleChild : Node
{
    public override void _EnterTree() => GD.Print("[Child] _EnterTree");

    public override void _Ready() => GD.Print("[Child] _Ready");

    public override void _ExitTree() => GD.Print("[Child] _ExitTree");
}`

const lifecycleOutput = `[Root] _EnterTree：节点刚进入场景树
[Child] _EnterTree
[Child] _Ready
[Root] _Ready：所有子节点都准备好了
[Root] _Process 第 1 帧，delta = 0.0167
[Root] _Process 第 2 帧，delta = 0.0165
--- 运行中手动调用 Root.QueueFree() ---
[Child] _ExitTree
[Root] _ExitTree：节点即将离开场景树`

// 3. 逐帧回调与开关
const turretCode = `using Godot;

public partial class Turret : Node2D
{
    [Export] public float FireInterval { get; set; } = 0.5f;
    [Export] public float Range { get; set; } = 400f;

    private float _cooldown;
    private bool _playerInRange;

    public override void _Ready()
    {
        // 没有逐帧视觉逻辑：直接关掉 _Process，省 CPU
        SetProcess(false);
        SetPhysicsProcess(true);
    }

    public override void _PhysicsProcess(double delta)
    {
        _cooldown -= (float)delta;
        if (_playerInRange && _cooldown <= 0f)
        {
            _cooldown = FireInterval;
            GD.Print("炮塔开火！");
        }
    }

    public override void _Input(InputEvent @event)
    {
        if (@event.IsActionPressed("toggle_turret"))
        {
            _playerInRange = !_playerInRange;
            GD.Print($"炮塔启用：{_playerInRange}");
            // 标记事件已处理，避免继续传给其他节点
            GetViewport().SetInputAsHandled();
        }
    }

    // 外部（比如信号回调）调用：切换处理开关
    public void SetActive(bool active)
    {
        _playerInRange = active;
        SetPhysicsProcess(active); // 关闭后 _PhysicsProcess 不再被调用
    }

    public override void _ExitTree()
    {
        GD.Print("Turret 离开场景，停止一切逐帧逻辑");
    }
}`

// 4. 节点获取与缓存
const hudLookupCode = `using Godot;

public partial class PlayerHud : Control
{
    // 编辑器里拖一个 NodePath 进来，比写死字符串更不容易改路径后崩
    [Export] public NodePath HpBarPath { get; set; } = "%HpBar";

    private Label _hpLabel = null!;
    private ProgressBar _hpBar = null!;
    private TextureProgressBar? _staminaBar;

    public override void _Ready()
    {
        // 1) 普通相对路径：从当前节点出发，逐级往下找
        _hpLabel = GetNode<Label>("Panel/HpLabel");

        // 2) 唯一名称：场景里右键节点勾选「访问为唯一名称」后，用 % 开头
        _hpBar = GetNode<ProgressBar>(HpBarPath);

        // 3) 可选节点：先用 HasNode 探测，再用 GetNodeOrNull 安静获取
        if (HasNode("%StaminaBar"))
        {
            _staminaBar = GetNodeOrNull<TextureProgressBar>("%StaminaBar");
        }
        else
        {
            GD.PushWarning("HUD 缺少 %StaminaBar，跳过耐力条更新");
        }

        UpdateHp(100, 100);
    }

    public void UpdateHp(int current, int max)
    {
        // 缓存过的引用直接用，每帧调用也不怕
        _hpLabel.Text = $"HP {current}/{max}";
        _hpBar.MaxValue = max;
        _hpBar.Value = current;

        if (_staminaBar != null)
        {
            _staminaBar.MaxValue = max;
            _staminaBar.Value = current;
        }
    }
}`

// 5. 动态创建/删除/重挂
const dynamicNodeCode = `using Godot;

public partial class Spawner : Node2D
{
    private Sprite2D? _spawned;
    private Node2D _container = null!;

    public override void _Ready()
    {
        _container = GetNode<Node2D>("Items");
    }

    public void SpawnSprite()
    {
        // 纯代码创建一个节点（没有场景文件）
        var sprite = new Sprite2D();
        sprite.Texture = GD.Load<Texture2D>("res://icon.svg");
        sprite.Position = new Vector2(200, 120);
        sprite.Name = "TempIcon";
        sprite.AddToGroup("items");

        // 挂到已在树中的父节点下，立刻触发 _EnterTree / _Ready
        _container.AddChild(sprite);
        _spawned = sprite;
    }

    public void RemoveSprite()
    {
        if (_spawned == null || !IsInstanceValid(_spawned))
            return;

        // 推荐：QueueFree 在当前帧结尾安全释放（会触发 _ExitTree）
        _spawned.QueueFree();
        _spawned = null;
    }

    public void DetachSprite()
    {
        if (_spawned != null && IsInstanceValid(_spawned))
        {
            // 只摘下来，不销毁：对象还在内存里，之后可以再 AddChild 回去
            RemoveChild(_spawned);
        }
    }

    public void MoveToOtherParent()
    {
        if (_spawned != null && IsInstanceValid(_spawned))
        {
            Node2D newParent = GetParent<Node2D>(); // 泛型取父节点
            // keepGlobalTransform: true → 世界坐标保持不变
            _spawned.Reparent(newParent, true);
        }
    }

    public void PrintChildren()
    {
        GD.Print($"容器中共有 {_container.GetChildCount()} 个子节点");
        foreach (Node child in _container.GetChildren())
            GD.Print($"子节点：{child.Name}（{child.GetType().Name}）");
    }
}`

// 6. 节点组
const groupCode = `// ================= Enemy.cs =================
using Godot;

public partial class Enemy : CharacterBody2D
{
    [Export] public int Hp { get; set; } = 50;

    public override void _Ready()
    {
        AddToGroup("enemies"); // 进树时登记到 enemies 组
    }

    public void TakeDamage(int amount)
    {
        Hp -= amount;
        GD.Print($"{Name} 受到 {amount} 伤害，剩余 HP = {Hp}");
        if (Hp <= 0)
            QueueFree();
    }
}

// ================= Bomb.cs =================
using Godot;

public partial class Bomb : Area2D
{
    [Export] public int Damage { get; set; } = 25;

    public void Explode()
    {
        // 向场景树要「当前在树中、属于 enemies 组」的全部节点
        foreach (Node node in GetTree().GetNodesInGroup("enemies"))
        {
            if (IsInstanceValid(node) && node is Enemy enemy)
                enemy.TakeDamage(Damage);
        }
    }

    public Enemy? FindNearestEnemy()
    {
        Enemy? nearest = null;
        float bestDistance = float.MaxValue;

        foreach (Node node in GetTree().GetNodesInGroup("enemies"))
        {
            if (node is not Enemy enemy || !IsInstanceValid(enemy))
                continue;

            float distance = GlobalPosition.DistanceSquaredTo(enemy.GlobalPosition);
            if (distance < bestDistance)
            {
                bestDistance = distance;
                nearest = enemy;
            }
        }
        return nearest;
    }
}`

// 7. 玩家控制器
const playerSceneText = `Player (CharacterBody2D, 挂 Player.cs)
├── AnimatedSprite2D (SpriteFrames 中包含 idle / run / jump 动画)
├── CollisionShape2D (胶囊形或矩形碰撞体)
└── Camera2D（可选，跟随镜头）`

const playerControllerCode = `// Player.cs —— 挂在 CharacterBody2D 上
// 场景要求：子节点 AnimatedSprite2D；输入动作 move_left / move_right / jump
using Godot;

public partial class Player : CharacterBody2D
{
    [Export] public float Speed { get; set; } = 280f;
    [Export] public float JumpVelocity { get; set; } = -420f;
    [Export] public float Gravity { get; set; } = 1200f;

    // 在 _Ready 里缓存一次，之后每帧直接用字段
    private AnimatedSprite2D _sprite = null!;

    public override void _Ready()
    {
        _sprite = GetNode<AnimatedSprite2D>("AnimatedSprite2D");
        _sprite.Play("idle");
        AddToGroup("player");
    }

    public override void _PhysicsProcess(double delta)
    {
        Vector2 velocity = Velocity;

        // 重力：只有离地时才累加，避免站地面时速度无限向下累积
        if (!IsOnFloor())
            velocity.Y += Gravity * (float)delta;

        // 跳跃：在地面且刚按下跳跃键时给一个向上的瞬时速度
        if (Input.IsActionJustPressed("jump") && IsOnFloor())
            velocity.Y = JumpVelocity;

        // 水平移动：同时按左右时 GetAxis 会抵消为 0
        float direction = Input.GetAxis("move_left", "move_right");
        velocity.X = direction * Speed;

        UpdateVisual(direction);

        // CharacterBody2D 的标准收尾：写回速度并移动
        Velocity = velocity;
        MoveAndSlide();
    }

    private void UpdateVisual(float direction)
    {
        if (direction != 0f)
        {
            // 向左走翻转贴图，向右走恢复
            _sprite.FlipH = direction < 0f;
            _sprite.Play("run");
        }
        else if (IsOnFloor())
        {
            _sprite.Play("idle");
        }
        else
        {
            _sprite.Play("jump");
        }
    }

    public override void _ExitTree()
    {
        GD.Print("Player 离开场景树");
    }
}`

const playerStateText = `direction < 0  → FlipH = true，Play("run")   // 向左侧跑
direction > 0  → FlipH = false，Play("run")  // 向右侧跑
direction == 0 且 IsOnFloor() → Play("idle")  // 站立待机
direction == 0 且在空中      → Play("jump")  // 跳跃/下落`

// 8. 生成子弹与敌人
const worldSceneText = `Main (Node2D, 挂 GameWorld.cs)
├── Bullets (Node2D)      ← 子弹容器：动态生成的子弹都挂这里
├── Enemies (Node2D)      ← 敌人容器
└── Player (CharacterBody2D, 挂 Player.cs)

Bullet.tscn:
Bullet (Area2D, 挂 Bullet.cs; 碰撞层/掩码要能检测到敌人)
└── CollisionShape2D

Enemy.tscn:
Enemy (CharacterBody2D, 挂 Enemy.cs; 在 _Ready 里加入 enemies 组)
├── CollisionShape2D
└── AnimatedSprite2D`

const bulletCode = `// Bullet.cs —— 挂在 Area2D 上
// 场景：Bullet (Area2D) + CollisionShape2D
using Godot;

public partial class Bullet : Area2D
{
    [Export] public float Speed { get; set; } = 640f;
    [Export] public float Lifetime { get; set; } = 2.0f;

    public Vector2 Direction { get; set; } = Vector2.Right;

    public override void _Ready()
    {
        AddToGroup("projectiles");

        // BodyEntered 是 Area2D 内置信号，C# 里直接 += 订阅
        BodyEntered += OnBodyEntered;

        // 用场景树定时器：到达 Lifetime 秒后自动销毁自己
        GetTree().CreateTimer(Lifetime).Timeout += QueueFree;
    }

    public override void _PhysicsProcess(double delta)
    {
        GlobalPosition += Direction * Speed * (float)delta;
    }

    private void OnBodyEntered(Node2D body)
    {
        if (body.IsInGroup("enemies"))
        {
            // 延迟到帧尾释放，避免在物理回调里直接 Free
            QueueFree();
        }
    }
}`

const gameWorldCode = `// GameWorld.cs —— 挂在 Node2D 上，负责生成与清理
// Inspector 里把 Bullet.tscn / Enemy.tscn 拖到两个 PackedScene 字段
using Godot;

public partial class GameWorld : Node2D
{
    [Export] public PackedScene BulletScene { get; set; } = null!;
    [Export] public PackedScene EnemyScene { get; set; } = null!;

    // 容器节点：把动态生成的节点挂到专门容器下，场景树更整洁
    private Node2D _bullets = null!;
    private Node2D _enemies = null!;

    public override void _Ready()
    {
        _bullets = GetNode<Node2D>("Bullets");
        _enemies = GetNode<Node2D>("Enemies");

        if (BulletScene == null)
            GD.PushError("GameWorld：未在 Inspector 配置 BulletScene");
        if (EnemyScene == null)
            GD.PushError("GameWorld：未在 Inspector 配置 EnemyScene");
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed("shoot"))
        {
            Vector2 origin = GetGlobalMousePosition();
            Vector2 dir = origin - GlobalPosition;
            if (dir.LengthSquared() < 0.001f)
                dir = Vector2.Right;

            SpawnBullet(origin, dir.Normalized());
            GetViewport().SetInputAsHandled();
        }

        if (@event.IsActionPressed("spawn_enemy"))
        {
            SpawnEnemy(GetGlobalMousePosition());
            GetViewport().SetInputAsHandled();
        }
    }

    public Bullet SpawnBullet(Vector2 position, Vector2 direction)
    {
        // PackedScene.Instantiate<T>() 返回强类型的场景根节点
        var bullet = BulletScene.Instantiate<Bullet>();
        bullet.Direction = direction;        // AddChild 之前先设好普通属性
        _bullets.AddChild(bullet);           // 先进树
        bullet.GlobalPosition = position;    // 再设置全局坐标
        return bullet;
    }

    public Enemy SpawnEnemy(Vector2 position)
    {
        var enemy = EnemyScene.Instantiate<Enemy>();
        _enemies.AddChild(enemy);
        enemy.GlobalPosition = position;
        return enemy;
    }

    public void ClearAllBullets()
    {
        // 先取快照再销毁，不在遍历时直接改容器
        foreach (Node child in _bullets.GetChildren())
        {
            if (IsInstanceValid(child))
                child.QueueFree();
        }
    }
}`
</script>

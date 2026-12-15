<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">组件模式与 ECS（Component / ECS 架构）</h1>
          <p class="text-sm text-slate-500 mt-1">从继承爆炸到组合优于继承：Godot 节点树天然是组件组合，ECS 则是把数据与逻辑彻底拆开的数据驱动架构</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 架构与组织 · 2/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 继承爆炸 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          继承爆炸：为什么需要组件
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          做游戏时用 OOP 描述角色很自然：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player : Character</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy : Character</code>。
          但玩法能力是<strong>正交组合</strong>的——"会飞""会射箭""有护甲""会冲刺"可以任意叠加。一旦把能力做成继承层级，每多一种组合就要多一个子类：
        </p>

        <div class="mb-4">
          <Code language="text" :code="inheritanceTree" title="🧭 继承层级膨胀" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          很多人的第一反应是"把公共能力塞进基类"：基类越长越胖，塞进一堆用不到的字段和分支：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="badInheritanceCode" title="❌ Character.cs（上帝基类）" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">这套写法会带来四个连锁问题：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>组合爆炸</strong>：能力有 5 种，两两组合就可能有几十个子类，命名都变成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ArmoredFlyingRangedEnemy</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>改一处炸一片</strong>：基类改一个字段或补一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if</code>，所有子类都要重新回归测试。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>运行时不能变</strong>：玩家捡到"飞行靴"后要会飞，继承关系在编译期就定死了，只能靠一堆布尔开关硬切。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>基类被能力污染</strong>：不飞的 Enemy 也带着 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FlySpeed</code>，不射箭的也带着弹药字段，Inspector 里全是噪音。</span> </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断标准很简单：如果两个对象之间是 <strong>"是一种"（is-a）</strong> 关系，用继承；如果是 <strong>"有一个 / 会一种"（has-a / can-do）</strong> 关系，用组合。游戏里的能力（生命、移动、受击、拾取、开火）几乎清一色是 can-do。</p>
        </aside>
      </section>

      <!-- 2. 组件模式：组合优于继承 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          组件模式：组合优于继承
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>组件模式（Component Pattern）</strong>把"对象会什么"拆成一个个独立的小部件，对象本体只做容器，把这些部件组合起来。
          "玩家 = 移动体 + 生命 + 外观 + HUD"而不是"玩家是移动体的一个子类"。想给敌人加生命，把同一个生命组件挂上去即可，一行继承关系都不用改。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">继承（is-a）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组件组合（has-a）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力扩展</td><td class="px-4 py-2 border border-slate-200">加子类 / 改基类</td><td class="px-4 py-2 border border-slate-200">挂一个新组件节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运行时增减</td><td class="px-4 py-2 border border-slate-200">做不到（类型编译期固定）</td><td class="px-4 py-2 border border-slate-200">可以：AddChild / RemoveChild</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复用粒度</td><td class="px-4 py-2 border border-slate-200">整棵继承树</td><td class="px-4 py-2 border border-slate-200">单个能力，玩家/敌人/箱子共用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">依赖方向</td><td class="px-4 py-2 border border-slate-200">子类强依赖父类内部细节</td><td class="px-4 py-2 border border-slate-200">组件只依赖自己的接口与信号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 支持</td><td class="px-4 py-2 border border-slate-200">C# 单继承，只能挂一条继承链</td><td class="px-4 py-2 border border-slate-200"><strong>节点树天然就是组合</strong></td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          在 Godot 里你其实一直在用组件模式：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code> 负责画图、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CollisionShape2D</code> 负责碰撞形状、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationPlayer</code> 负责动画、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioStreamPlayer</code> 负责音效，
          挂上哪个节点，就获得哪个能力。**脚本只是把节点组合起来的胶水**：
        </p>

        <div class="mb-4">
          <Code language="text" :code="compositionTree" title="🧭 节点组合 = 组件组合" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          下面的完整示例把"生命"抽成一个独立节点组件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthComponent</code>，同时用接口 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IHealth</code> 对外承诺能力。
          玩家脚本只负责组合与表现，不关心生命值怎么扣：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="componentExampleCode" title="HealthComponent.cs + Player.cs（组件与组合）" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          这个结构带来几个直接好处：想给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy</code> 加生命？把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthComponent</code> 挂到 Enemy 下，订阅它的信号即可；
          想把生命值改成"护盾优先"？只改组件内部，Player 和 Enemy 完全不受影响；想加一个"毒伤每秒掉血"？再挂一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PoisonComponent</code>，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code>。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            组件组合就像把 Vue 的 mixins 换成了 <strong>composables</strong>（<code class="bg-purple-100 px-1 rounded text-xs font-mono">useHealth()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">useMovement()</code>）：
            父组件通过 props 注入配置、通过 emit 上报事件，自己不关心子组件内部怎么实现。<br/>
            Godot 节点 ≈ Vue 子组件，<code class="bg-purple-100 px-1 rounded text-xs font-mono">[Export]</code> ≈ props，<code class="bg-purple-100 px-1 rounded text-xs font-mono">[Signal]</code> ≈ emits，<code class="bg-purple-100 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> ≈ 父组件拿子组件 ref。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有类继承，天然走组合路线：<code class="bg-teal-100 px-1 rounded text-xs font-mono">type Player struct { Mover; Health }</code> 就是组件组合，能力靠小接口 <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Reader</code> 那样"只承诺方法"。
            Godot 节点组合比 Go 的 struct 嵌入更"重"一点：每个组件节点都有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">_Ready</code> / 信号 / 场景树位置，可以独立在 Inspector 里配置，也能挂在场景里被编辑器看见。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            继承像买"一体成型的玩具套装"——买了"会飞的小熊"，它就不能再变成"会游泳的小熊"；
            组件组合像<strong>乐高积木</strong>：同一个人仔，今天装翅膀、明天装钓竿，积木块本身还能拆下来给别人用。
          </p>
        </aside>
      </section>

      <!-- 3. 组件通信 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          组件通信：信号与接口，而不是 GetParent&lt;Player&gt;()
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          组件拆出来之后，最常见的新问题就是<strong>组件偷偷往回抓宿主</strong>。为了让"受击闪红、更新血条、死亡重开"，很多人在生命组件里直接写：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="badComponentCommCode" title="❌ BadHealthComponent.cs（组件反向依赖宿主）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>只能给 Player 用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetParent&lt;Player&gt;()</code> 遇到 Enemy 直接返回 null，轻则空引用崩溃，重则悄悄失效。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>节点层级一动就碎</strong>：把生命组件挪到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Components/Health</code> 子节点下，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetParent</code> 就不再是 Player，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode("HUD/HealthLabel")</code> 路径也全要找着改。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>数据、规则、表现糊成一团</strong>：扣血、闪红、HUD、重开场景全在一个类里，没法单独测试"扣血规则"，也没法复用视觉效果。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>隐形耦合网</strong>：A 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 抓 B，B 又抓 C 改属性，改一处时你很难知道谁在暗地里读它。</span> </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed">组件通信的四条实用规则：</p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>向下获取依赖</strong>：宿主在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> 拿到自己的子组件并缓存，不要每帧查找。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>向上 / 横向用信号</strong>：组件只 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal</code> 汇报"发生了什么"，谁关心谁自己订阅（HUD 订阅血条、特效订阅闪白）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>跨对象调用抽接口</strong>：攻击盒不需要认识 Player/Enemy，只认 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDamageable</code> 这个"能挨打"的小接口。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>路径靠注入</strong>：组件之间的引用用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] NodePath</code> 在 Inspector 里拖，不把节点路径写死在代码里。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">
          下面是一个能直接复用的受击链路：攻击盒 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hitbox</code> 只认接口，受击盒 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hurtbox</code> 把伤害转发给同级的伤害组件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageReceiver</code>，
          伤害组件只发信号、不碰任何表现：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="damageComponentCode" title="DamageReceiver.cs + Hurtbox.cs + Hitbox.cs（接口与信号通信）" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          注意示例里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageReceiver</code> 的初始化放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree()</code> 而不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code>：
          Godot 进树时先自上而下调用整棵树的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>，再自下而上调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>。
          如果兄弟节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hurtbox</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 先跑，而 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageReceiver._Ready</code> 还没把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Health</code> 初始化成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxHealth</code>，第一次伤害判断就会看到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Health == 0</code> 而被吞掉。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：组件里出现这些代码就是耦合信号</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetParent&lt;Player&gt;()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode("../../HUD/...")</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree().ReloadCurrentScene()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Owner.Get("health")</code> 这类"按字符串找宿主"的写法，都会把组件绑死在一棵特定场景树上。
            组件只该认识：自己的子节点、自己的信号、注入的接口/路径。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Godot 的信号 ≈ Go 里一个只暴露给订阅方的小回调接口（类似 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type Subscriber interface { OnDamage(n int) }</code>），而不是让 service 直接去查全局 <code class="bg-teal-100 px-1 rounded text-xs font-mono">db</code>、改 <code class="bg-teal-100 px-1 rounded text-xs font-mono">gin.Context</code>。
            接口小而专（<code class="bg-teal-100 px-1 rounded text-xs font-mono">IDamageable</code> 只有一个方法），调用方和实现方就能各自独立演化——这就是依赖倒置在游戏组件里的样子。
          </p>
        </aside>
      </section>

      <!-- 4. 数据与行为分离 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          数据与行为分离：为 ECS 铺路
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          组件模式往前走一步，会遇到一个关键问题：<strong>数据、规则、表现到底该不该放在同一个类里？</strong>
          在上面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthComponent</code> 里其实混了三件事：当前血量（数据）、扣血与无敌帧（规则）、发信号让表现层刷新（表现）。
          把三者拆开，组件更纯粹，也为 ECS 打好了地基：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分层</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">放什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 里的承载物</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据</td><td class="px-4 py-2 border border-slate-200">纯状态与配置，可序列化、可复制</td><td class="px-4 py-2 border border-slate-200">plain C# struct / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource</code> / 组件字段</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Health { Current, Max }</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">WeaponData</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">规则（行为）</td><td class="px-4 py-2 border border-slate-200">读数据 → 算结果 → 写数据</td><td class="px-4 py-2 border border-slate-200">System / 静态纯函数 / 组件方法</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DamageRule.Compute</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">MovementSystem</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表现（视图）</td><td class="px-4 py-2 border border-slate-200">把状态变化画出来、播出来</td><td class="px-4 py-2 border border-slate-200">节点 + 信号订阅</td><td class="px-4 py-2 border border-slate-200">闪白、血条、音效、粒子、动画</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="dataBehaviorCode" title="WeaponData.cs + DamageRule.cs（数据与规则分离）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeaponData</code> 继承 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 并标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code> 后，可以在文件系统里右键新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 武器资源，策划直接改数值、多个敌人共享同一份配置；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageRule.Compute</code> 是纯函数，不依赖任何节点，写单元测试时不需要启动 Godot 场景树。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这就是前端的<strong>数据层 / 纯函数 / 视图层</strong>分离：<code class="bg-purple-100 px-1 rounded text-xs font-mono">WeaponData</code> ≈ 一个 JSON / Pinia state，<code class="bg-purple-100 px-1 rounded text-xs font-mono">DamageRule</code> ≈ 可单测的纯函数 selector，节点订阅信号刷新 UI ≈ 响应式渲染。<br/>
            如果扣血公式和 <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.querySelector</code> 写在一起，你也会觉得很难测——游戏里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetNode</code> 同理。
          </p>
        </aside>
      </section>

      <!-- 5. ECS 三要素 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          ECS 三要素：Entity / Component / System 与数据局部性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>ECS（Entity-Component-System）</strong>是把"数据与行为分离"推到极致的架构。它只有三个概念，每个都只做一件事：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要素</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">有数据吗</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">有行为吗</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Entity</td><td class="px-4 py-2 border border-slate-200">只是一个 ID，用来把组件挂在一起</td><td class="px-4 py-2 border border-slate-200">无（只有 Id）</td><td class="px-4 py-2 border border-slate-200">无</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Entity(7)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Component</td><td class="px-4 py-2 border border-slate-200">纯数据结构（通常 struct），只有字段没有方法</td><td class="px-4 py-2 border border-slate-200"><strong>只有数据</strong></td><td class="px-4 py-2 border border-slate-200">无</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Position { X, Y }</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">System</td><td class="px-4 py-2 border border-slate-200">每帧遍历"拥有某组组件"的实体并更新它们</td><td class="px-4 py-2 border border-slate-200">不存实体数据</td><td class="px-4 py-2 border border-slate-200"><strong>只有行为</strong></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MovementSystem</code></td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="ecsDiagram" title="🧭 实体 = 组件组合，系统 = 查询 + 更新" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">Archetype 与数据局部性：ECS 为什么快</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          OOP 对象通常把字段散落在堆上：遍历 10000 个子弹时，CPU 每读一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position</code> 都可能跳到另一块内存，缓存命中率低。
          ECS 把<strong>组件按类型连续存放</strong>（Struct of Arrays / 紧凑数组），同一组组件组合称为一个 <strong>Archetype（原型）</strong>：比如所有"有 Position + Velocity"的实体放在一起，所有"有 Position + Sprite"的实体放在另一组。
          系统查询 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Query&lt;Position, Velocity&gt;</code> 时只需要顺序扫一段连续内存，CPU 缓存行一次读进几十个组件，这就是<strong>数据局部性（Data Locality）</strong>。
        </p>

        <div class="mb-4">
          <Code language="text" :code="archetypeLayout" title="🧭 Archetype 内存布局（简化示意）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          代价也随之而来：给实体<strong>增删组件会改变归属的 Archetype</strong>，需要搬移数据，属于结构性变更，通常要延迟到帧末统一处理（command buffer）；
          组件之间不能直接互相调用方法，只能由 System 统一编排；调试时看一个"角色"要同时看好几个数组，不如一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player.cs</code> 直观。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            "结构体数组（AoS）vs 数组结构体（SoA）"在 Go 里也成立：<code class="bg-teal-100 px-1 rounded text-xs font-mono">[]struct{ X, Y float64 }</code> 连续存坐标，遍历比 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]*Bullet</code> 指针跳转友好得多。
            ECS 的 System 也像 Go 里的 <strong>worker 循环</strong>：拿到一批数据、纯计算、写回，不持有额外状态；不同 System 的执行顺序就是一条显式的处理流水线。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Godot 的原生节点<strong>不是</strong> ECS：<code class="bg-blue-100 px-1 rounded text-xs font-mono">Node2D</code> 同时包含位置、层级、变换、脚本与引擎 C++ 侧数据，并带有对象身份和信号。
            你可以在 Godot 里用节点实现"组件模式"，也可以自己写一套纯 C# 的 ECS 负责模拟，两种思路并不冲突——关键是想清楚哪一层需要什么。</p>
        </aside>
      </section>

      <!-- 6. 简化 ECS 实现 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          动手实现：简化 ECS 的 World / System / Query
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          概念不必停留在纸上，一百多行代码就能搭一个能跑的迷你 ECS：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">World</code> 管实体与组件仓库，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ComponentStore&lt;T&gt;</code> 按类型存组件，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Query&lt;T1, T2&gt;</code> 筛出同时拥有两种组件的实体，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System</code> 只负责"遍历 + 计算 + 写回"。
          示例挂在 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node._Ready</code> 里演示 3 帧：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="miniEcsCode" title="MiniEcs.cs（World / ComponentStore / Query / System / Demo）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">Build 后运行，Output 输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="miniEcsOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Entity 只是 Id</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Tree</code> 实体只挂了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position</code>，所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MovementSystem</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Query&lt;Position, Velocity&gt;</code> 不会碰它。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>struct 是值类型</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">world.Get&lt;Position&gt;()</code> 拿到的是拷贝，改完必须 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">world.Set(e, p)</code> 写回；这是新手写 ECS 最常见的"改了没生效"。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>System 无状态</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MovementSystem</code> 不保存任何实体引用，给它哪个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">World</code> 就处理哪个 World，方便暂停、回放、单测。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Query 可以再优化</strong>：示例为了可读性用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-semibold">Dictionary</code> 存储并逐实体检查；生产级 ECS 会按 Archetype 紧凑存储、用位掩码筛选、用最小仓库驱动遍历。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写 ECS 时牢记三条约定：<br/>
            1. <strong>组件只放数据</strong>，不要给组件加 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Update()</code> 或 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">TakeDamage()</code> 之类的行为方法；<br/>
            2. <strong>System 顺序显式化</strong>：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Input → AI → Movement → Collision → Damage → Regen → Cleanup</code> 写成一条明确的列表，每帧按顺序执行；<br/>
            3. <strong>增删组件延迟处理</strong>：遍历中不要直接改组件集合，先记录到待处理列表，帧末统一应用。
          </p>
        </aside>
      </section>

      <!-- 7. Godot 原生节点 vs 自建 ECS -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Godot 原生节点 vs 自建 ECS：什么时候不需要 ECS
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          学会 ECS 后很容易手痒：想把所有东西都做成 Entity 和 System。但对绝大多数 Godot 项目来说，<strong>原生节点组合才是默认答案</strong>。
          引擎的物理、动画、UI、场景实例化、序列化、编辑器工具全都围绕节点构建；自己造一套 ECS，意味着这些能力要么用不上、要么手动桥接。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 节点 + 组件脚本</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">自建 ECS（纯 C#）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">开发速度</td><td class="px-4 py-2 border border-slate-200">快：编辑器可视化、场景实例化、信号连线</td><td class="px-4 py-2 border border-slate-200">慢：要自己写存储、查询、调度、调试工具</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">物理 / 动画 / UI</td><td class="px-4 py-2 border border-slate-200">直接可用（Area2D、AnimationPlayer、Control）</td><td class="px-4 py-2 border border-slate-200">用不上，或要手动把 Transform 同步到节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">万级同构实体</td><td class="px-4 py-2 border border-slate-200">节点开销大，逐个脚本回调慢</td><td class="px-4 py-2 border border-slate-200">紧凑数据 + 批量遍历，优势明显</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调试与可读性</td><td class="px-4 py-2 border border-slate-200">Inspector 看字段，Remote 场景树看实例</td><td class="px-4 py-2 border border-slate-200">要看内存里的组件表，需要额外工具</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合规模</td><td class="px-4 py-2 border border-slate-200">几十 ~ 几千个实体：平台、动作、RPG、解谜</td><td class="px-4 py-2 border border-slate-200">上万同质实体：弹幕、模拟、RTS、群体 AI</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">判断清单：你大概率不需要 ECS</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>实体数量在一千以内，没有性能瓶颈的量化证据（先开 Profiler，别凭感觉）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>玩法高度依赖场景树、物理体、动画状态机、Control UI——这些本来就是节点生态的主场。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>实体差异大（Boss、机关、剧情触发器），难以抽象成少量同质组件。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span>团队里没人写过 ECS，维护成本会吃掉性能收益。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>什么时候值得考虑</strong>：弹幕射击的几千发子弹、RimWorld / Factorio 式大量同类单位、RTS 大规模寻路与战斗、需要确定性模拟或回放的玩法。
          即使如此，也推荐<strong>混合架构</strong>：ECS 只跑纯数据模拟层（位置、速度、血量、AI 计时器），Godot 节点只做表现层（同步位置、播动画、显示血条）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：ECS 滥用的典型症状</strong><br/>
            把 UI 按钮、场景切换、信号、物理碰撞、音频播放全都硬塞进 System，结果既要维护 ECS 又要在两边同步状态；
            为了"架构统一"给每个小道具建 Entity，代码量翻倍、调试反而更难。ECS 是<strong>性能与批量同质化的工具</strong>，不是"更高级的架构"。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>默认用「节点 + 小接口 + 信号」的组件模式；只有 Profiler 证明大量同质实体的逐节点更新是瓶颈时，再把那一层模拟抽成纯 C# 数据 + System。
            估算一下：如果写 ECS 花的时间比优化前后的帧耗时收益还大，就不值得。</p>
        </aside>
      </section>

      <!-- 8. 实战：组装伤害组件 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实战：用 Godot 节点组装一套伤害组件
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的零件组装进一个玩家场景：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageReceiver</code> 管生命与无敌帧、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hurtbox</code> 管挨打范围、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hitbox</code> 管攻击范围，
          玩家脚本只负责把"数据变化"接到"表现变化"上。敌人只需复制这套结构，换一个根脚本即可。
        </p>

        <div class="mb-4">
          <Code language="text" :code="playerSceneTree" title="🧭 Player.tscn 场景结构" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          Inspector 配置：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hurtbox.ReceiverPath = NodePath("../DamageReceiver")</code> 或固定路径 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"../DamageReceiver"</code>（示例场景里 Hurtbox 与 DamageReceiver 是同级）。
          层级需勾选 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitoring</code>，碰撞层/掩码让攻击盒能扫到受击盒。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="playerWiringCode" title="Player.cs（把信号接到表现）" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">一次命中事件在组件间的完整流转顺序：</p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">玩家按攻击键 → 开启 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AttackHitbox</code> 的监测。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">敌方 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hurtbox</code> 进入区域 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hitbox.AreaEntered</code> 触发 → 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">area is IDamageable</code> 判断并调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">敌方 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageReceiver</code> 扣血、进入无敌帧、发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Damaged / InvulnerabilityChanged / Died</code> 信号。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">敌方根脚本订阅信号 → 刷血条、闪红、死亡时播放消散；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hitbox</code> 发出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HitLanded</code> 信号让攻击方播命中音效。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">运行并命中几次后 Output 示例：</p>
        <div class="mb-4">
          <Code language="bash" :code="damageFlowOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          整个链路里没有一处 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetParent&lt;Player&gt;()</code>，也没有一个组件知道对方是玩家、敌人还是可破坏木箱。
          想加一个新单位，只需要搭同样的节点结构并订阅同样的信号——组件复用率直接拉满。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            这套结构像一台<strong>模块化相机</strong>：镜头（Hurtbox 接收范围）、感光元件（DamageReceiver 存数据）、快门按钮（Hitbox 触发）、显示屏（Player 脚本表现）。
            换机身时每个模块照样能装上去，谁也不要求"你必须先是一台某型号相机"。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">组件硬编码父节点</td><td class="px-4 py-2 border border-slate-200">换个宿主就空引用；改层级后失效</td><td class="px-4 py-2 border border-slate-200">只发信号 / 只依赖接口 / 路径用 Export 注入</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">ECS 滥用</td><td class="px-4 py-2 border border-slate-200">每个小东西都建 Entity，UI/信号/物理全要桥接</td><td class="px-4 py-2 border border-slate-200">节点组合优先；ECS 只用于瓶颈处的同质模拟</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">更新顺序混乱</td><td class="px-4 py-2 border border-slate-200">有时先扣血后回血、有时反过来；结果依赖节点顺序</td><td class="px-4 py-2 border border-slate-200">显式系统流水线 / 单一调度入口固定顺序</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">组件数据不一致</td><td class="px-4 py-2 border border-slate-200">血条显示 30，实际扣血按 100 算；两份 Health 不同步</td><td class="px-4 py-2 border border-slate-200">单一数据源；表现层只读组件；struct 改完写回</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：更新顺序不要靠"节点在场景树里的先后"</strong><br/>
            节点树顺序在编辑器里很容易被拖动改变，依赖它等于埋雷。组件的更新要么由宿主脚本在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里显式调用（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_damage.Tick(delta)</code>），要么在 ECS 里由 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SystemPipeline</code> 列出固定顺序。
            特别是"回血 / 无敌帧 / 伤害"之间，顺序不同结果可能完全不同。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：警惕"两份真相"</strong><br/>
            常见反例：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Player.Health</code> 一份、<code class="bg-amber-100 px-1 rounded text-xs font-mono">HealthComponent.Current</code> 又一份，各自被不同代码修改。
            正确做法是只有组件持有权威数据，<code class="bg-amber-100 px-1 rounded text-xs font-mono">Player</code> 需要时读 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_health.Current</code>，UI 通过信号更新，永远不要手动同步两份数字。
            在 ECS 里同理：组件状态只在 World 里存一份，System 通过 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Get</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Set</code> 读写。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>拆分组件的粒度以<strong>"能否独立复用 + 是否符合单一职责"</strong>为准，不是越碎越好。
            把"扣血、无敌帧、死亡判定"放在同一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">DamageReceiver</code> 里很合理；但如果把"血条更新"也塞进去，它就同时承担了数据和表现，换 UI 时会被迫改组件。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结与下一节
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>继承爆炸</strong>：能力是正交的，用继承表达"会什么"会导致子类组合爆炸、基类膨胀。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>组件模式</strong>：has-a 代替 is-a；Godot 的节点树就是天然的组合容器，脚本只做胶水。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>组件通信</strong>：向下用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 缓存依赖，向上/横向用信号，跨对象抽小接口，路径靠 Export 注入；杜绝 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetParent&lt;Player&gt;()</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>ECS</strong>：Entity 是 Id、Component 是纯数据 struct、System 是查询与更新；Archetype 与数据局部性带来批量性能，代价是结构变更成本与调试复杂度。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>取舍</strong>：Godot 项目默认用节点组合；只有大量同质实体且 Profiler 证实瓶颈时，才把模拟层抽成 ECS。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="decisionChecklist" title="🧭 架构选择速查" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 leading-relaxed">
          组件解决了"对象由什么组成"，但角色随时间<strong>在不同行为之间来回切换</strong>——站立、奔跑、跳跃、受击，每种行为的进入/退出逻辑和转移条件又该怎么组织？
          下一节进入<strong>状态模式与状态机</strong>，看看如何用状态、事件、转移把 if/switch 地狱变成清晰可维护的结构。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-arch-1-game-loop'" text="← 上一节：游戏循环与 Update 模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-arch-3-state'" text="下一节：状态模式与状态机 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "继承爆炸" },
  { id: "sec-2", name: "组件模式：组合优于继承" },
  { id: "sec-3", name: "组件通信：信号与接口" },
  { id: "sec-4", name: "数据与行为分离" },
  { id: "sec-5", name: "ECS 三要素与数据局部性" },
  { id: "sec-6", name: "实现简化 ECS" },
  { id: "sec-7", name: "节点 vs ECS 的取舍" },
  { id: "sec-8", name: "实战：组装伤害组件" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 继承爆炸示意图
const inheritanceTree = `Character
├── Player
│   ├── ArmoredPlayer             （会受伤）
│   ├── MagePlayer                （会施法）
│   ├── DashPlayer                （会冲刺）
│   └── ArmoredMageDashPlayer     （会受伤 + 施法 + 冲刺）
├── Enemy
│   ├── FlyingEnemy               （会飞）
│   ├── RangedEnemy               （会射箭）
│   ├── FlyingRangedEnemy         （会飞 + 射箭）
│   └── ArmoredFlyingRangedEnemy  （会受伤 + 飞 + 射箭）
└── NPC ... 每加一种组合就多一个子类`

// 错误示例：上帝基类
const badInheritanceCode = `using Godot;

// ❌ 把所有能力都塞进基类
public partial class Character : CharacterBody2D
{
    [Export] public int MaxHealth { get; set; } = 100;
    [Export] public float FlySpeed { get; set; } = 0f;
    [Export] public bool CanShoot { get; set; }
    [Export] public bool HasArmor { get; set; }
    [Export] public bool CanDash { get; set; }

    public override void _PhysicsProcess(double delta)
    {
        // 每个子类都在为用不到的能力交税
        if (FlySpeed > 0f) { /* 飞行逻辑 —— 只会飞的子类才该执行 */ }
        if (CanDash && Input.IsActionJustPressed("dash")) { /* 冲刺 */ }
        if (CanShoot && Input.IsActionJustPressed("shoot")) { /* 射击 */ }
        if (HasArmor) { /* 减伤 */ }
    }
}

public partial class ArmoredMagePlayer : Player { /* 只想要"护甲 + 施法"，却必须再开子类 */ }`

// 节点组合示意
const compositionTree = `Player (CharacterBody2D)
├── Sprite2D                ← 外观组件
├── CollisionShape2D        ← 碰撞组件
├── AnimationPlayer         ← 动画组件
├── HealthComponent (Node)  ← 生命组件（自定义）
└── HUD
    └── HealthLabel         ← 显示组件

想做成敌人？复制结构，换根脚本即可：
Enemy (CharacterBody2D)
├── Sprite2D
├── CollisionShape2D
└── HealthComponent         ← 同一个组件，一行不改`

// 组件接口与组合完整示例
const componentExampleCode = `using Godot;

// 1) 能力接口：调用方只依赖接口，不依赖具体节点类型
public interface IHealth
{
    int Current { get; }
    int Max { get; }
    bool IsDead { get; }
    void TakeDamage(int amount);
}

// 2) 生命组件：挂在子节点上的普通 Node，只做生命值这一件事
public partial class HealthComponent : Node, IHealth
{
    [Signal] public delegate void HealthChangedEventHandler(int current, int max);
    [Signal] public delegate void DiedEventHandler();

    [Export] public int MaxHealth { get; set; } = 100;

    public int Current { get; private set; }
    public int Max => MaxHealth;
    public bool IsDead => Current <= 0;

    public override void _Ready() => Current = MaxHealth;

    public void TakeDamage(int amount)
    {
        if (IsDead || amount <= 0) return;
        Current = Mathf.Max(0, Current - amount);
        EmitSignal(SignalName.HealthChanged, Current, Max);
        if (IsDead) EmitSignal(SignalName.Died);
    }

    public void Heal(int amount)
    {
        if (IsDead || amount <= 0) return;
        Current = Mathf.Min(Max, Current + amount);
        EmitSignal(SignalName.HealthChanged, Current, Max);
    }
}

// 3) 玩家 = 节点组合 + 表现层：不关心血量怎么扣
public partial class Player : CharacterBody2D
{
    [Export] public float Speed { get; set; } = 300f;

    private HealthComponent _health = null!;
    private Label _healthLabel = null!;

    public override void _Ready()
    {
        // 向下获取依赖，并在 _Ready 缓存
        _health = GetNode<HealthComponent>("HealthComponent");
        _healthLabel = GetNode<Label>("HUD/HealthLabel");

        // 向上通信靠信号：组件不知道宿主是谁
        _health.HealthChanged += OnHealthChanged;
        _health.Died += OnPlayerDied;

        OnHealthChanged(_health.Current, _health.Max);
    }

    public override void _ExitTree()
    {
        _health.HealthChanged -= OnHealthChanged;
        _health.Died -= OnPlayerDied;
    }

    public override void _PhysicsProcess(double delta)
    {
        Vector2 input = Input.GetVector("move_left", "move_right", "move_up", "move_down");
        Velocity = input * Speed;
        MoveAndSlide();
    }

    private void OnHealthChanged(int current, int max)
    {
        _healthLabel.Text = $"HP {current}/{max}";
    }

    private void OnPlayerDied()
    {
        GD.Print("玩家死亡");
        SetPhysicsProcess(false);
    }
}`

// 错误通信示例
const badComponentCommCode = `using Godot;

// ❌ 生命组件反向依赖宿主的具体类型与场景路径
public partial class BadHealthComponent : Node
{
    public void TakeDamage(int amount)
    {
        var player = GetParent<Player>();                                   // 写死父节点必须是 Player
        player.CurrentHealth -= amount;
        player.GetNode<Sprite2D>("Sprite2D").Modulate = Colors.Red;          // 直接改表现
        player.GetNode<Label>("HUD/HealthLabel").Text =
            player.CurrentHealth.ToString();                                // 写死 UI 路径
        if (player.CurrentHealth <= 0)
            GetTree().ReloadCurrentScene();                                 // 自己决定整个游戏流程
    }
}`

// 伤害组件系统完整示例
const damageComponentCode = `using Godot;

// 受击方只需要承诺这一件事：挨打，并返回是否真的受到伤害
public interface IDamageable
{
    bool TakeDamage(int amount, Node? source);
}

// 伤害组件：纯数据 + 规则，不碰任何表现，也不知道宿主是谁
public partial class DamageReceiver : Node
{
    [Signal] public delegate void DamagedEventHandler(int amount, int remaining);
    [Signal] public delegate void DiedEventHandler();
    [Signal] public delegate void InvulnerabilityChangedEventHandler(bool active);

    [Export] public int MaxHealth { get; set; } = 100;
    [Export] public float InvulnerabilityTime { get; set; } = 0.4f;

    public int Health { get; private set; }
    private float _invulnerableLeft;

    // 用 _EnterTree 而不是 _Ready：保证兄弟节点 _Ready 时数据已就绪
    public override void _EnterTree() => Health = MaxHealth;

    public override void _PhysicsProcess(double delta)
    {
        if (_invulnerableLeft <= 0f) return;

        _invulnerableLeft = Mathf.Max(0f, _invulnerableLeft - (float)delta);
        if (_invulnerableLeft == 0f)
            EmitSignal(SignalName.InvulnerabilityChanged, false);
    }

    public bool TakeDamage(int amount, Node? source)
    {
        if (amount <= 0 || Health <= 0 || _invulnerableLeft > 0f) return false;

        Health = Mathf.Max(0, Health - amount);
        EmitSignal(SignalName.Damaged, amount, Health);

        if (Health == 0)
        {
            EmitSignal(SignalName.Died);
            return true;
        }

        _invulnerableLeft = InvulnerabilityTime;
        EmitSignal(SignalName.InvulnerabilityChanged, true);
        return true;
    }
}

// 受击盒：Area2D 只负责"被碰到"，伤害转发给同级的 DamageReceiver
public partial class Hurtbox : Area2D, IDamageable
{
    // Inspector 里填 "../DamageReceiver"
    [Export] public NodePath ReceiverPath { get; set; } = "";

    private DamageReceiver? _receiver;

    public override void _Ready()
    {
        if (!string.IsNullOrEmpty(ReceiverPath) && HasNode(ReceiverPath))
            _receiver = GetNode<DamageReceiver>(ReceiverPath);
    }

    public bool TakeDamage(int amount, Node? source)
        => _receiver != null && _receiver.TakeDamage(amount, source);
}

// 攻击盒：只发出命中信号，不关心打中的是玩家还是敌人
public partial class Hitbox : Area2D
{
    [Signal] public delegate void HitLandedEventHandler(Area2D target, int damage);

    [Export] public int Damage { get; set; } = 10;

    public override void _Ready() => AreaEntered += OnAreaEntered;

    private void OnAreaEntered(Area2D area)
    {
        if (area is not IDamageable target) return;
        if (target.TakeDamage(Damage, Owner))
            EmitSignal(SignalName.HitLanded, area, Damage);
    }
}`

// 数据与规则分离示例
const dataBehaviorCode = `using Godot;

// 数据：可配置、可序列化，策划能在 Inspector 里直接改
[GlobalClass]
public partial class WeaponData : Resource
{
    [Export] public int Damage { get; set; } = 10;
    [Export] public float Cooldown { get; set; } = 0.3f;
    [Export] public float Range { get; set; } = 64f;
}

// 规则：纯函数，不依赖节点树，方便写单元测试
public static class DamageRule
{
    public static int Compute(int baseDamage, int armor, float critMultiplier)
    {
        int reduced = Mathf.Max(1, baseDamage - armor);
        return Mathf.RoundToInt(reduced * critMultiplier);
    }
}

// 表现层：只负责消费数据变化，不参与计算
public partial class WeaponLabel : Label
{
    [Export] public WeaponData? Data { get; set; }

    public override void _Ready()
    {
        if (Data != null)
            Text = $"伤害 {Data.Damage} / 冷却 {Data.Cooldown:F1}s";
    }
}`

// ECS 示意图
const ecsDiagram = `Entity #7 ──▶ [ Position { x, y } ] [ Velocity { vx, vy } ] [ Health { hp } ]
Entity #8 ──▶ [ Position { x, y } ] [ Sprite { texture } ]
Entity #9 ──▶ [ Position { x, y } ] [ Velocity { vx, vy } ] [ AI { target } ]

MovementSystem :  Query<Position, Velocity>  ──▶  遍历 #7、#9（#8 没速度，跳过）
RegenSystem    :  Query<Health, Position>    ──▶  只遍历 #7
RenderSystem   :  Query<Position, Sprite>    ──▶  只遍历 #8`

// Archetype 布局示意
const archetypeLayout = `Archetype A："位置 + 速度"
  Position[] : [ (0,0)  (10,5)  (20,1) ... ]   ← 连续内存
  Velocity[] : [ (1,0)  (-2,3) (0,5)  ... ]   ← 连续内存
  EntityId[] : [ 7, 9, 12, ... ]

Archetype B："位置 + 外观"
  Position[] : [ (100,50) ... ]
  Sprite[]   : [ bullets.png ... ]
  EntityId[] : [ 8, ... ]

System 查询"位置 + 速度" = 只扫描 Archetype A 的两段数组`

// 简化 ECS 完整代码
const miniEcsCode = `using System;
using System.Collections.Generic;
using Godot;

// ---------- 基础类型 ----------
public readonly struct Entity : IEquatable<Entity>
{
    public readonly int Id;
    public Entity(int id) => Id = id;
    public bool Equals(Entity other) => Id == other.Id;
    public override bool Equals(object? obj) => obj is Entity e && Equals(e);
    public override int GetHashCode() => Id;
    public static bool operator ==(Entity a, Entity b) => a.Id == b.Id;
    public static bool operator !=(Entity a, Entity b) => a.Id != b.Id;
}

public interface IComponent { }

// 组件只是数据（struct），没有行为
public struct Position : IComponent { public float X; public float Y; }
public struct Velocity : IComponent { public float X; public float Y; }
public struct Health : IComponent { public int Current; public int Max; }

// ---------- 存储 ----------
public interface IComponentStore
{
    void Remove(int entityId);
}

public sealed class ComponentStore<T> : IComponentStore where T : struct, IComponent
{
    private readonly Dictionary<int, T> _data = new();

    public void Add(int id, T value) => _data[id] = value;
    public bool Has(int id) => _data.ContainsKey(id);
    public bool TryGet(int id, out T value) => _data.TryGetValue(id, out value);
    public void Remove(int id) => _data.Remove(id);
}

// ---------- World ----------
public sealed class World
{
    private int _nextId = 1;
    private readonly List<Entity> _entities = new();
    private readonly Dictionary<Type, IComponentStore> _stores = new();

    public Entity CreateEntity()
    {
        var e = new Entity(_nextId++);
        _entities.Add(e);
        return e;
    }

    public void DestroyEntity(Entity e)
    {
        _entities.Remove(e);
        foreach (var store in _stores.Values)
            store.Remove(e.Id);
    }

    public void Set<T>(Entity e, T component) where T : struct, IComponent
    {
        if (!_entities.Contains(e)) return;
        GetStore<T>().Add(e.Id, component);
    }

    public bool Has<T>(Entity e) where T : struct, IComponent
        => GetStore<T>().Has(e.Id);

    public T Get<T>(Entity e) where T : struct, IComponent
    {
        if (GetStore<T>().TryGet(e.Id, out var value)) return value;
        throw new InvalidOperationException($"Entity {e.Id} 没有组件 {typeof(T).Name}");
    }

    // 教学版查询：遍历所有实体，检查组件是否存在
    public IEnumerable<Entity> Query<T1, T2>()
        where T1 : struct, IComponent
        where T2 : struct, IComponent
    {
        foreach (var e in _entities)
            if (Has<T1>(e) && Has<T2>(e))
                yield return e;
    }

    private ComponentStore<T> GetStore<T>() where T : struct, IComponent
    {
        if (_stores.TryGetValue(typeof(T), out var existing))
            return (ComponentStore<T>)existing;

        var created = new ComponentStore<T>();
        _stores[typeof(T)] = created;
        return created;
    }
}

// ---------- System ----------
public sealed class MovementSystem
{
    public void Update(World world, float delta)
    {
        foreach (var e in world.Query<Position, Velocity>())
        {
            var p = world.Get<Position>(e);
            var v = world.Get<Velocity>(e);
            p.X += v.X * delta;
            p.Y += v.Y * delta;
            world.Set(e, p);   // struct 是值类型：改完必须写回
        }
    }
}

public sealed class RegenSystem
{
    public void Update(World world, float delta)
    {
        foreach (var e in world.Query<Health, Position>())
        {
            var h = world.Get<Health>(e);
            if (h.Current >= h.Max) continue;

            h.Current = Math.Min(h.Max, h.Current + (int)MathF.Ceiling(10f * delta));
            world.Set(e, h);
        }
    }
}

// ---------- 演示 ----------
public partial class EcsDemo : Node
{
    public override void _Ready()
    {
        var world = new World();

        var player = world.CreateEntity();
        world.Set(player, new Position { X = 0f, Y = 0f });
        world.Set(player, new Velocity { X = 60f, Y = 0f });
        world.Set(player, new Health { Current = 80, Max = 100 });

        var tree = world.CreateEntity();
        world.Set(tree, new Position { X = 100f, Y = 50f });

        var movement = new MovementSystem();
        var regen = new RegenSystem();

        for (int frame = 0; frame < 3; frame++)
        {
            const float dt = 1f / 60f;
            movement.Update(world, dt);
            regen.Update(world, dt);
        }

        var pos = world.Get<Position>(player);
        var hp = world.Get<Health>(player);
        GD.Print($"玩家位置=({pos.X:F1},{pos.Y:F1}) 生命={hp.Current}");
        GD.Print($"树有 Velocity 组件: {world.Has<Velocity>(tree)}");
    }
}`

const miniEcsOutput = `玩家位置=(3.0,0.0) 生命=83
树有 Velocity 组件: False`

// Player 场景结构
const playerSceneTree = `Player (CharacterBody2D, Player.cs)
├── Sprite2D
├── CollisionShape2D
├── DamageReceiver (Node, DamageReceiver.cs)     ← 生命数据 + 无敌帧 + 信号
├── Hurtbox (Area2D, Hurtbox.cs)                 ← ReceiverPath = "../DamageReceiver"
│   └── CollisionShape2D
├── AttackHitbox (Area2D, Hitbox.cs)             ← Damage = 15
│   └── CollisionShape2D
└── HUD
    └── HealthLabel (Label)`

// Player 信号接线完整示例
const playerWiringCode = `using Godot;

public partial class Player : CharacterBody2D
{
    [Export] public float Speed { get; set; } = 280f;
    [Export] public Color FlashColor { get; set; } = new Color(1f, 0.35f, 0.35f, 1f);

    private DamageReceiver _receiver = null!;
    private Hitbox _attackHitbox = null!;
    private Sprite2D _sprite = null!;
    private Label _healthLabel = null!;

    public override void _Ready()
    {
        _receiver = GetNode<DamageReceiver>("DamageReceiver");
        _attackHitbox = GetNode<Hitbox>("AttackHitbox");
        _sprite = GetNode<Sprite2D>("Sprite2D");
        _healthLabel = GetNode<Label>("HUD/HealthLabel");

        // 数据组件只发信号，表现与流程由宿主决定
        _receiver.Damaged += OnDamaged;
        _receiver.Died += OnDied;
        _receiver.InvulnerabilityChanged += OnInvulnerabilityChanged;
        _attackHitbox.HitLanded += OnHitLanded;

        _healthLabel.Text = $"HP {_receiver.Health}/{_receiver.MaxHealth}";
    }

    public override void _ExitTree()
    {
        _receiver.Damaged -= OnDamaged;
        _receiver.Died -= OnDied;
        _receiver.InvulnerabilityChanged -= OnInvulnerabilityChanged;
        _attackHitbox.HitLanded -= OnHitLanded;
    }

    public override void _PhysicsProcess(double delta)
    {
        var input = Input.GetVector("move_left", "move_right", "move_up", "move_down");
        Velocity = input * Speed;
        MoveAndSlide();

        if (Input.IsActionJustPressed("attack"))
            _attackHitbox.Monitoring = true;
    }

    private void OnDamaged(int amount, int remaining)
    {
        _healthLabel.Text = $"HP {remaining}/{_receiver.MaxHealth}";
        GD.Print($"玩家受到 {amount} 伤害，剩余 {remaining}");
    }

    private void OnInvulnerabilityChanged(bool active)
    {
        _sprite.Modulate = active ? FlashColor : Colors.White;
    }

    private void OnDied()
    {
        GD.Print("玩家死亡 —— 禁用移动与输入");
        SetPhysicsProcess(false);
    }

    private void OnHitLanded(Area2D target, int damage)
    {
        GD.Print($"命中 {target.GetParent().Name}，造成 {damage} 伤害");
    }
}`

const damageFlowOutput = `玩家按攻击键攻击敌人
命中 Enemy，造成 15 伤害
敌人受到 15 伤害，剩余 85 （Hurtbox -> DamageReceiver）
敌人受到 15 伤害，剩余 70 （无敌帧结束后再次命中）
敌人受到 15 伤害，剩余 55
玩家受到 15 伤害，剩余 85 （敌人反击）
玩家死亡 —— 禁用移动与输入`

// 架构选择速查
const decisionChecklist = `想给对象加一种能力？
  ├─ 只是换外观/碰撞/音效 ─────────▶ 直接挂 Godot 原生节点
  ├─ 需要可复用的游戏能力 ─────────▶ 写组件节点 Node + 接口 + 信号
  ├─ 需要运行时动态增删能力 ───────▶ AddChild / RemoveChild 组件节点
  └─ 上万个同质实体且 Profiler 证实瓶颈 ─▶ 模拟层用纯 C# ECS，表现层仍用节点

永远先问：这个复杂度是当前项目真的需要的吗？`
</script>

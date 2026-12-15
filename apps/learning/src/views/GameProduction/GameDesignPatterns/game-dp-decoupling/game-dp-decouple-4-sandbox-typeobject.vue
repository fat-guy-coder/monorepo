<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">子类沙箱与类型对象（Subclass Sandbox / Type Object）</h1>
          <p class="text-sm text-slate-500 mt-1">子类沙箱划出行为边界，类型对象把「种类」变成数据——两条路线，让新怪物不必靠堆子类</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 解耦与通信 · 4/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          问题：两种「变多」把继承撑爆
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是「解耦与通信」系列的最后一篇。前面几节讨论的是<strong>对象之间怎么少知道对方</strong>；这一节讨论另一个方向：
          <strong>当内容越来越多时，「一种东西 = 一个子类」为什么撑不住</strong>。以敌人为例，需求几乎总是沿着两条轴增长：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>行为轴（代码）</strong>：会追、会远程射击、会近战、会召唤、会逃跑、会分阶段变招……每种新能力往往需要新逻辑。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>数据轴（配置）</strong>：血量、速度、伤害、技能列表、贴图、掉落表……同样的逻辑，数值和组合千变万化。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果两条轴都靠「新增子类」来满足，类数量会像笛卡尔积一样爆炸，而且大量代码是复制粘贴的。最常见的坏味道是
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (Kind == "...")</code> 散落在每个方法里：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="beforeCode" title="❌ Enemy.cs：分支判断散落一地" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="legacyTree" title="🌳 继承树失控示意" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          本页介绍的两个模式，正好各自解决一条轴上的问题，而且经常<strong>配合使用</strong>：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决的轴</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话概括</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">子类沙箱</td> <td class="px-4 py-2 border border-slate-200">行为轴</td> <td class="px-4 py-2 border border-slate-200">基类提供一组 <code class="bg-slate-100 px-1 rounded text-xs font-mono">protected</code> 原语，子类只负责「组合调用」，不直接碰外部系统</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型对象</td> <td class="px-4 py-2 border border-slate-200">数据轴</td> <td class="px-4 py-2 border border-slate-200">把「种类」的属性抽成一个数据对象（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Breed</code>），一个类 + N 份数据代替 N 个子类</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            想象一家连锁饮品店：「一种饮品 = 一个店员」显然荒唐——新品上市就要招一个新人，而且每个新人都要重新学一遍收银、封口、贴标签。
            合理做法是：<strong>所有店员共用同一套标准操作（子类沙箱的原语）</strong>，而<strong>不同饮品的差异写在一张配方表里（类型对象）</strong>，
            出新品时只需加一行配方，店员还是那批店员。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断该不该上这两个模式，先问：
            「新增内容时，变的是<strong>代码步骤</strong>，还是<strong>数值与组合</strong>？」
            前者往子类沙箱想，后者往类型对象想。两者都不是"越多越好"的银弹——后面会讲各自的边界。</p>
        </aside>
      </section>

      <!-- 2. 子类沙箱概念 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          子类沙箱：基类给原语，子类做组合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>子类沙箱（Subclass Sandbox）</strong>的核心只有一句话：
          <strong>基类提供一组受保护的「基础操作原语」（protected primitives），子类只通过调用这些原语来实现自己的行为，不允许直接访问外部系统。</strong>
          子类因此像在一个沙箱里玩——能用的工具都摆在基类里，不会一脚踩到场景树、物理、资源加载等复杂细节上。
        </p>

        <div class="mb-4">
          <Code language="text" :code="sandboxDiagram" title="🧭 沙箱结构：只有基类触碰外部世界" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">它带来的四个直接好处：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>消除重复</strong>：追踪玩家、播放动画、生成子弹、找节点……这些调用细节只在基类写一次。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>改动一处生效</strong>：子弹场景路径、动画节点名、伤害结算方式变了，只改基类原语，所有子类自动跟着变。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可读性高</strong>：子类里写的是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ShootAt(player, 5)</code> 这种领域语言，而不是一堆 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Call</code> 混在一起。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>统一约束</strong>：基类可以在原语里统一加空值检查、日志、冷却、上限保护，子类想绕过都难。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            子类沙箱像给业务组件提供的一套<strong>组合式函数（composables / hooks）</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">useAnimation()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">useAudio()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">useToast()</code>。
            页面组件只调用这些 hooks 来编排业务，不去直接操作 <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.querySelector</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">AudioContext</code>。
            好处完全一样：页面代码干净、底层实现可替换、约束统一收口。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程：子类的一次 Tick 发生了什么</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">引擎调用基类的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess(delta)</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">基类调用子类实现的抽象钩子 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TickBehavior(delta)</code>——此时子类的决策代码运行。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">子类在钩子里调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveToward()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ShootAt()</code> 等原语，原语内部再去动 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Velocity</code>、动画、场景树。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">回到基类，统一调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide()</code> 执行移动——子类从不直接写物理。</span> </li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：沙箱是「白名单」，子类里不能开后门</strong><br/>
            只要子类里出现 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Load()</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Call()</code> 这类对场景/引擎的裸调用，
            沙箱就已经被绕过了：以后改动画节点名或子弹路径时，你还得满项目去搜。缺什么原语就<strong>往基类加一个</strong>，不要在子类里就地解决。
          </p>
        </aside>
      </section>

      <!-- 3. 实战：敌人基类沙箱 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          实战：Godot C# 敌人基类沙箱
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用 Godot 4 的 C#（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code>）实现一个敌人沙箱。
          基类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyBase</code> 负责生命周期、受伤与<strong>全部原语</strong>；
          子类只实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnSpawn()</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TickBehavior()</code> 两个钩子。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="enemyBaseCode" title="EnemyBase.cs：沙箱基类" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意三个细节：<strong>①</strong> 子类不能写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide()</code>——移动统一由基类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 执行；
          <strong>②</strong> 原语内部封装了节点路径、场景加载与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Call</code> 这类引擎细节；
          <strong>③</strong> 钩子方法用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">abstract</code> 强制子类实现，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">protected</code> 限制原语只对子类开放。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">现在写两个行为完全不同的子类，看看「组合原语」是什么手感：</p>
        <div class="mb-4">
          <Code language="csharp" :code="goblinOrcCode" title="GoblinEnemy.cs / OrcEnemy.cs：只做决策与组合" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="sandboxOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对比一下：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GoblinEnemy</code> 不知道子弹场景在哪个路径、如何实例化、挂到谁下面；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OrcEnemy</code> 不知道玩家有没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code> 方法，也不知道伤害是怎么施加的。
          如果哪天策划要求「子弹改成对象池、特效改成屏幕震动」，只动 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyBase</code> 里的原语即可。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原语</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">封装了什么外部细节</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">子类用法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">MoveToward</td> <td class="px-4 py-2 border border-slate-200">方向向量归一化、Velocity 赋值、走路动画</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveToward(player.GlobalPosition, delta)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">PlayAnimation</td> <td class="px-4 py-2 border border-slate-200">查找 AnimatedSprite2D、判断动画是否存在、播放</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PlayAnimation("attack")</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ShootAt</td> <td class="px-4 py-2 border border-slate-200">加载子弹场景、实例化、挂到当前场景、传方向与伤害</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ShootAt(target, 5)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">DealDamageTo</td> <td class="px-4 py-2 border border-slate-200">HasMethod 检查、Call("TakeDamage")、日志</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DealDamageTo(player, 12)</code></td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 生命周期别放错位置</strong><br/>
            原语依赖子节点（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AnimatedSprite2D</code>）时，初始化要放在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready()</code> 之后调用，不要写构造函数；
            样本里通过 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNodeOrNull</code> 容错，实际项目也可以在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 缓存子节点引用。
            另外 C# 脚本类必须写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">partial</code>，且类名与文件名一致。
          </p>
        </aside>
      </section>

      <!-- 4. 沙箱设计原则 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          沙箱设计原则与边界
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          子类沙箱最容易走偏的地方，是把「原语」越加越多，最后基类变成什么都管的<strong>上帝基类</strong>。
          选原语时抓住一个标准：<strong>它是不是子类在表达「一个完整意图」时反复用到的动作？</strong>
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 适合做成原语</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ 不该做成原语</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">领域动词 + 领域名词：<code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveToward</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">ShootAt</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">PlayAnimation</code></td> <td class="px-4 py-2 border border-slate-200">万能透传：<code class="bg-slate-100 px-1 rounded text-xs font-mono">GetAnyNode(path)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">CallAny(name, args)</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">LoadAny(path)</code>——等于没设边界</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">重复 ≥ 2 次、且调用细节容易变（节点路径、动画名、场景路径）</td> <td class="px-4 py-2 border border-slate-200">只在一个子类用一次、且与领域无关的纯工具（如字符串格式化）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">需要统一加约束的动作（冷却检查、伤害上限、日志埋点）</td> <td class="px-4 py-2 border border-slate-200">把整个 AI 决策都塞进基类——子类只剩一个空壳</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">与「敌人」这个领域强相关的动作</td> <td class="px-4 py-2 border border-slate-200">跨领域杂烩（背包、成就、UI、存档同时出现在一个敌人基类里）</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">下面这个「伪沙箱」看起来提供了原语，实际上把边界完全拆掉了：</p>
        <div class="mb-4">
          <Code language="csharp" :code="badBaseCode" title="❌ EnemyBase.cs：伪沙箱（万能透传）" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>宁可多写 5 个语义化的小原语，也不要暴露 1 个通用万能原语。
            经验值：沙箱基类保持 <strong>5~15 个原语</strong>；原语命名用业务语言（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">ShootAt</code> 而不是 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SpawnBulletScene</code>）。
            原语超过 20 个、或者开始出现「移动相关 / 战斗相关 / UI 相关」三个主题时，说明该拆成组件了。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>原语里要顺手做<strong>安全收口</strong>：<code class="bg-blue-100 px-1 rounded text-xs font-mono">PlayAnimation</code> 要处理节点不存在或动画不存在，
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">DealDamageTo</code> 要对目标没有该方法的情况容错（<code class="bg-blue-100 px-1 rounded text-xs font-mono">HasMethod</code>），
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">ShootAt</code> 最好在敌方已死亡时直接 return。收口做一次，所有子类受益。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          当原语真的多起来时，替代方案是<strong>组合</strong>：把血量、移动、武器、掉落拆成独立组件节点（例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthComponent</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeaponComponent</code>），
          子类通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;WeaponComponent&gt;()</code> 使用——这其实就是游戏设计模式里另一个常见模式「组件模式」的思路，两者并不冲突。
        </p>
      </section>

      <!-- 5. 类型对象概念 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          类型对象：用数据描述「类型」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>类型对象（Type Object）</strong>换了一个思路：既然「一种怪物」的差异大多只是数值和技能列表，那就别为每种怪物建子类，
          而是<strong>建一个数据对象（例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code>）来描述这种怪物</strong>，
          运行时让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy</code> 持有这个数据对象的引用，按数据决定血量、速度、攻击方式、技能。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          听起来有点像「把类变成配置」——正是如此。区别在于：<strong>C# 的 class 是编译期结构，而类型对象是运行期数据</strong>。
          新增一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code> 实例，不需要重新编译代码。
        </p>

        <div class="mb-4">
          <Code language="text" :code="typeObjectDiagram" title="🧭 子类爆炸 vs 类型对象" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这就像后台管理系统里不写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">UserCard.vue</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">AdminCard.vue</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">GuestCard.vue</code>，
            而是只写一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Card.vue</code>，用一条 JSON / props 数据描述每种角色的标题、颜色、按钮、权限。
            新增角色 = 新增一条配置，而不是新增一个组件文件。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            类型对象像<strong>奶茶店的配方表</strong>：店员（<code class="bg-orange-100 px-1 rounded text-xs font-mono">Enemy</code> 类）是同一个，配方表（<code class="bg-orange-100 px-1 rounded text-xs font-mono">Breed</code> 数据）决定每杯饮品的茶底、糖度、小料和价格。
            新品「杨枝甘露」上市，加一行配方即可；配方写错（引用不存在的原料）则要有人在开业前检查——这就是后面要讲的「配置校验」。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">运行时怎么用：五步执行流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">启动时从 JSON / Res 文件（或配表导出）加载全部 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef</code> 到内存表。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">加载时立即校验：ID 非空且不重复、血量 &gt; 0、技能引用存在、场景路径存在。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">生成敌人时按 ID 查表得到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code>，实例化通用场景并把它注入给敌人实例。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">敌人的生命周期逻辑读取 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code> 的只读数据；<strong>运行期状态（冷却、血量）存在敌人自己身上</strong>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600">策划改数值 / 加新怪：只改数据文件，程序无需改动（前提：行为模板已覆盖）。</span> </li>
        </ol>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有继承，写业务时天然就是类型对象：定义 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type Breed struct { MaxHP int; Speed float64; SkillIDs []string }</code>，
            再让通用的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Enemy</code> 结构体持有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Breed</code> 字段，数据来自数据库表或 YAML/JSON 配置。
            区别是：Go 里若真的需要完全不同的<strong>行为</strong>，还会配合 <code class="bg-teal-100 px-1 rounded text-xs font-mono">interface</code>（策略对象）来做多态；
            C# 里我们则用「子类沙箱」来承担行为差异的部分。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：类型对象描述的是「数据差异」，不是「行为差异」</strong><br/>
            如果新怪物不是数值不同，而是逻辑完全不同（比如 Boss 会转阶段、会切换弹幕、会召唤小怪），硬把所有行为塞成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if</code> 分支会让类型对象变成新的"字符串枚举地狱"。
            这时应当保留少量行为子类（沙箱），让类型对象只负责数值与技能组合。<strong>两者是队友，不是对手。</strong>
          </p>
        </aside>
      </section>

      <!-- 6. 实战：Breed -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战：Breed 数据驱动的怪物与技能
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          我们来写一个最小但完整的类型对象体系：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef</code>（技能数据）、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code>（怪物种类数据）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BreedDatabase</code>（加载 + 校验 + 按 ID 查找）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="breedTypesCode" title="Data/BreedDatabase.cs：类型对象与加载器" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">对应的数据文件（实际项目可由 Excel 导出或直接手写）：</p>
        <div class="mb-4">
          <Code language="json" :code="breedJson" title="res://data/breeds.json（节选）" />
        </div>
        <div class="mb-4">
          <Code language="json" :code="skillJson" title="res://data/skills.json（节选）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          接下来是使用这些数据的敌人。它只有一个类，不同「种类」的差异完全来自注入的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code>：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="breedEnemyCode" title="BreedEnemy.cs：一个类，N 种怪" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          生成端只需要「按 ID 查表 → 实例化场景 → 注入数据」这三步。注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Configure</code> 必须在加入场景树之前调用（或者至少早于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里的第一个物理帧），
          这样 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 开始时数据一定就绪：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="breedSpawnerCode" title="EnemySpawner.cs：按 BreedId 生成" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="breedOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这段代码里最值得学的是<strong>静态数据与运行期状态的分离</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_cooldownLeft</code> 是每个敌人实例自己的字典，而 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef.Cooldown</code> 只是只读的配置值。
          把冷却写回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef</code> 会让所有同类怪共享冷却——这是下一节「常见错误」的重点。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">BreedDatabase.LoadFromJson</code> 很像 Go 服务启动时加载配置表到 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]Breed</code> 并做校验的过程；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">GetBreed(id)</code> 找不到时直接抛异常，对应 Go 里返回 <code class="bg-teal-100 px-1 rounded text-xs font-mono">error</code> 的写法。
            差异在于 C# 这里用了异常做「配置即代码资产」的快速失败；Go 服务若配置错误通常更倾向于启动阶段 log.Fatal 干掉进程。目标相同：<strong>别带着坏配置上线。</strong>
          </p>
        </aside>
      </section>

      <!-- 7. 与 Resource / 配表结合 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          与 Godot Resource / 配表结合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Godot 里，类型对象的载体不止 JSON 一种。最常见的是 <strong>Resource</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.res</code>）：
          它能在 Editor 的 Inspector 里可视化编辑、被版本管理、支持拖拽资源引用（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code>）。
          一个怪物种类就是一份 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 文件。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="breedResourceCode" title="Data/BreedData.cs：Resource 版类型对象" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot Resource (.tres)</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JSON / 配表导出</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">编辑方式</td> <td class="px-4 py-2 border border-slate-200">Godot 编辑器 Inspector 可视化编辑，可拖拽场景/贴图引用</td> <td class="px-4 py-2 border border-slate-200">文本编辑器 / Excel 导出，适合批量生成</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型安全</td> <td class="px-4 py-2 border border-slate-200">C# 强类型，需要 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[GlobalClass]</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code></td> <td class="px-4 py-2 border border-slate-200">加载后需要反序列化与校验，字段拼错运行时才发现</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">版本管理 diff</td> <td class="px-4 py-2 border border-slate-200">.tres 是文本但带 UID，diff 不如纯 JSON 直观</td> <td class="px-4 py-2 border border-slate-200">纯文本，diff 清晰，适合多人协作</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合场景</td> <td class="px-4 py-2 border border-slate-200">Godot 原生工作流、单机/独立游戏的策划直接编辑</td> <td class="px-4 py-2 border border-slate-200">已有配表流水线、需要导出工具、Mod 支持、或数据来自后端</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          两者可以共存：用 JSON 作为<strong>唯一数据源</strong>，在工具里校验后导出为 Resource（或者反过来，从 Resource 导出 JSON 给工具用）。
          关键是<strong>不要让同一份「类型数据」同时手写在两边</strong>，否则改了一边忘了另一边。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Resource 是「共享单例」般的存在</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Load&lt;BreedData&gt;("res://...")</code> 读出来的通常是<strong>同一个缓存实例</strong>。
            如果你在战斗中执行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">breed.MaxHealth -= 1</code> 或清空 <code class="bg-amber-100 px-1 rounded text-xs font-mono">breed.SkillIds</code>，所有使用它的敌人和下一次运行都会受影响。
            需要独立副本时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">breed.Duplicate(true)</code>（第二个参数 <code class="bg-amber-100 px-1 rounded text-xs font-mono">true</code> 才会把子资源一起深拷贝；默认 <code class="bg-amber-100 px-1 rounded text-xs font-mono">false</code> 仍是浅拷贝）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">BreedData.tres</code> 像项目里的<strong>配置文件 + DevTools 表单编辑</strong>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">[Export]</code> 像给配置字段加上了 schema；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">GD.Load&lt;BreedData&gt;</code> 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">import config from './config.json'</code>（模块级单例对象，别再原地改它）。
            JSON 配表则更像前端从接口拿到的数据。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>自定义 Resource 想出现在「新建资源」菜单并被 Inspector 正确序列化，需要同时满足：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">[GlobalClass]</code> 标记 + <code class="bg-blue-100 px-1 rounded text-xs font-mono">public partial class</code> + 继承 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Resource</code> + 无参构造（C# 默认有）。
            改完字段后记得重新 Build，Inspector 才会刷新。</p>
        </aside>
      </section>

      <!-- 8. 对比与选型 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          子类沙箱 vs 类型对象：对比与选型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两个模式经常被放在同一章讲，因为它们都用来对付「类型太多」，但出发点完全不同。下面这张表可以当成选型清单：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">子类沙箱</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型对象</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">主要解决的问题</td> <td class="px-4 py-2 border border-slate-200">多个子类重复调用外部系统、重复实现同类动作</td> <td class="px-4 py-2 border border-slate-200">「种类」多到需要成百上千个子类或分支</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">变化来自哪里</td> <td class="px-4 py-2 border border-slate-200"><strong>代码步骤 / 行为组合</strong>不同</td> <td class="px-4 py-2 border border-slate-200"><strong>数值 / 技能列表 / 贴图 / 掉落</strong>不同</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁来扩展</td> <td class="px-4 py-2 border border-slate-200">程序员：新增子类，实现钩子，组合原语</td> <td class="px-4 py-2 border border-slate-200">策划 / 内容作者：新增或修改数据，通常不改代码</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运行时结构</td> <td class="px-4 py-2 border border-slate-200">继承 + 虚方法分派（1 个子类 = 1 种行为模板）</td> <td class="px-4 py-2 border border-slate-200">组合 + 数据查表（1 个类 + N 份数据实例）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot C# 实现</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">abstract partial class</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">protected</code> 原语 + 子类覆写钩子</td> <td class="px-4 py-2 border border-slate-200">Resource / JSON → 数据类 + 通用节点注入数据</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型风险</td> <td class="px-4 py-2 border border-slate-200">上帝基类；原语太多；子类开后门绕过边界</td> <td class="px-4 py-2 border border-slate-200">共享可变实例；配置缺校验；数据错误到运行时才炸</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型例子</td> <td class="px-4 py-2 border border-slate-200">哥布林（远程）/ 兽人（近战）/ 法师（召唤）</td> <td class="px-4 py-2 border border-slate-200">史莱姆 / 火史莱姆 / 冰史莱姆 / 精英史莱姆</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">实际项目里最常见、也最推荐的形态是<strong>两者组合</strong>：用沙箱定义少量行为原型（远程型 / 近战型 / 召唤型），用类型对象描述每个具体怪物的数值与技能：</p>
        <div class="mb-4">
          <Code language="csharp" :code="hybridCode" title="混合用法（示意）：行为原型子类 + 数据配置" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：先分轴，再选模式</strong><br/>
            把需求拆成两列：「这部分变的是逻辑还是数值？」逻辑差异 → 沙箱子类（控制在 3~6 个行为原型）；数值与技能组合 → 类型对象。
            如果一个新需求两边都要动，先问「能不能用数据表达？」能就只加数据；不能再加行为子类。
            这样扩展成本从「每加一种怪改代码」降到「大多数情况只加数据」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>新手常纠结「该用哪个模式」——其实可以先看数据规模：
            只有 3 种怪物且行为各异时，手写 3 个类、不引入任何模式完全合理；
            当种类数量开始按策划排期增长、且多数只是数值差异时，再引入类型对象。
            <strong>模式是为变化准备的，不是为「显得专业」准备的。</strong>
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面四类问题几乎出现在每个第一次使用这两个模式的项目里，提前了解能少踩很多坑。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 1：沙箱原语过多，变成上帝基类</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          症状：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyBase.cs</code> 超过 800 行，原语 30+ 个，包含背包、掉落、UI 血条、音效、成就统计、存档序列化……
          结果是每个子类都「继承了一切」，改基类怕影响所有敌人，测试也无法单独构造。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godBaseSigns" title="❌ 上帝基类的典型症状" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          修复方向：按职责拆成组件（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthComponent</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LootComponent</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioComponent</code>），
          基类只保留真正与「敌人行为」相关的少量原语（移动、动画、攻击目标、日志）。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 2：类型对象之间共享可变实例</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          症状：两只同种史莱姆共用同一个冷却、或者击杀一只后全局类型数据被「污染」；根源是把<strong>运行期状态</strong>写进了<strong>全局唯一的数据对象</strong>里。
          注意列表字段最容易被忽视——<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveAt</code> 改的是共享的 List。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="sharedMutableCode" title="❌ 共享可变实例 vs ✅ 只读数据 + 实例状态" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 3：配置缺校验，错误拖到运行时才炸</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          常见坏配置：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id</code> 为空或重复（后者悄悄覆盖前者）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxHealth</code> 为 0 或负数、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">skillIds</code> 引用了不存在的技能、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prefabPath</code> 拼错、技能范围大于攻击距离导致永远放不出来。
          没有校验时，往往在战斗中途抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">KeyNotFoundException</code> 或静默变成 0 伤害。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="validateCode" title="✅ 加载即校验：失败就尽早、明确地报出来" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 4：子类里开后门 / 用数据硬编码行为</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>绕过沙箱</strong>：子类直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().CurrentScene.GetNode("...")</code>、直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> 场景，看似快，改一次路径全项目搜。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>用数据硬编码全新行为</strong>：例如给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code> 加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">isBoss</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">phase2Skill</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">canTeleport</code> 等一堆布尔开关，最后仍然变成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if</code> 嵌套——行为差异应当交给行为原型子类。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>双重定义</strong>：同一种怪既写子类又写 Breed，两边都填一遍数值，改一边就不同步。坚持「行为模板在类，数值在数据」的单一定义。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：排查清单</strong><br/>
            1. 搜索子类里是否出现 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode(</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTree(</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Load(</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Call(</code>——出现即说明绕过了沙箱。<br/>
            2. 搜索对 Breed / Resource 字段的赋值——除加载与校验阶段外，任何写入都可疑。<br/>
            3. 给数据加载入口加一条启动自检日志：打印加载了多少条 Breed / Skill、是否有重复 ID。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：把「静态数据」和「运行期状态」当成两条铁律</strong><br/>
            类型对象（Breed / SkillDef / Resource）在加载后视为<strong>只读</strong>，字段能用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">get; init;</code> 就用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">init</code>；
            敌人实例自己的状态（当前血量、冷却剩余、buff 层数）一律存在敌人实例或其组件上。
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">TakeDamage</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">TickCooldowns</code> 之类的逻辑只读 Breed，不写 Breed。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>写一个最小 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ValidateAll()</code> 并在游戏启动时调用，比上线后靠玩家报错定位成本低得多。
            JSON 场景还可以把校验做成编辑器工具或 CI 脚本：数据改动后自动跑一遍，坏配置直接让 CI 失败。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结与自测
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这一节的两个模式分别给「继承」和「数据」上了规矩。记住下面几条就够用了：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>子类沙箱 = 行为边界</strong>：基类给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">protected</code> 原语，子类只组合调用；原语是白名单，不是万能透传；原语控制在 5~15 个。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>类型对象 = 数据的类</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef</code> 这类数据对象描述种类，一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy</code> 类 + N 份数据代替 N 个子类。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>载体</strong>：Godot Resource（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code>）或 JSON 配表；二者可共存，但数据源只能有一个。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>静态只读、状态归实例</strong>：冷却、当前血量、buff 存在敌人身上；Breed / Resource 加载后不改；克隆用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 并明确是否需要深拷贝。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>组合使用</strong>：行为原型子类（远程 / 近战 / 召唤）+ 类型对象（数值 / 技能 / 贴图）是实战里最稳妥的形态。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">自测：你能回答吗？</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">子类里直接写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;AnimatedSprite2D&gt;("AnimatedSprite2D").Play("run")</code>，为什么破坏了沙箱？应该怎么改？</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">策划要加「冰史莱姆」：血更多、移动慢、带减速技能。应该加子类还是加数据？如果它还会「分裂成两只小史莱姆」呢？</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">为什么冷却时间不能存在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef.Cooldown</code> 里？如果一定要克隆一份配置来修改，Resource 的哪个调用点最容易出错？</span> </li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          到这里，「解耦与通信」四篇就结束了。接下来进入「玩法与内容」：<strong>工厂与原型</strong>——当敌人、技能、子弹需要频繁按数据生成时，
          怎样把「创建」这件事本身也解耦出去。下一节会大量用到本节的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Breed</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillDef</code>。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 一句话记住：</strong>
            行为多变靠沙箱<strong>划边界</strong>，数据多变靠类型对象<strong>变数据</strong>；
            先分轴，再选型，多数时候<strong>两者一起用</strong>。
          </p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-decouple-3-di-locator'" text="← 上一节：服务定位器与依赖注入" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-gameplay-1-factory-prototype'" text="下一节：工厂与原型 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "问题：两种「变多」" },
  { id: "sec-2", name: "子类沙箱：基类给原语" },
  { id: "sec-3", name: "实战：敌人基类沙箱" },
  { id: "sec-4", name: "沙箱设计原则与边界" },
  { id: "sec-5", name: "类型对象：用数据描述类型" },
  { id: "sec-6", name: "实战：Breed 数据驱动" },
  { id: "sec-7", name: "与 Resource / 配表结合" },
  { id: "sec-8", name: "对比与选型" },
  { id: "sec-9", name: "常见错误与排查" },
  { id: "sec-10", name: "小结与自测" },
]

// 1. 坏味道代码
const beforeCode = `using Godot;

// ❌ 经典写法：类型判断散落在每个方法里
public partial class Enemy : CharacterBody2D
{
    [Export] public string Kind { get; set; } = "slime";

    public override void _PhysicsProcess(double delta)
    {
        if (Kind == "slime") { /* 接触伤害 */ }
        else if (Kind == "goblin") { /* 投掷 */ }
        else if (Kind == "fire_slime") { /* 接触 + 灼烧 */ }
        // 加"冰史莱姆"时，这里、攻击逻辑、掉落逻辑……都要再补一个分支
    }
}`

// 继承树示意
const legacyTree = `如果「一种怪 = 一个子类」：
Enemy
├── SlimeEnemy          血量 12  速度 55   接触
├── FireSlimeEnemy      血量 16  速度 70   接触 + 灼烧
├── IceSlimeEnemy       血量 16  速度 55   接触 + 减速
├── GoblinEnemy         血量 25  速度 90   投掷
├── EliteGoblinEnemy    血量 50  速度 90   投掷(双倍伤害)
└── BossGoblinEnemy     血量 400 速度 70   投掷 + 三阶段

行为重复：每个子类复制一份「追踪玩家 / 播放动画 / 发射子弹 / 受击」
数据重复：血量、速度、伤害散落在类里，策划改数值要改代码`

// 2. 沙箱结构图
const sandboxDiagram = `        ┌──────── 外部世界（场景树 / 物理 / 动画 / 信号 / 资源）────────┐
        │  GetTree()  GetNode()  GD.Load()  Call()  MoveAndSlide()  ... │
        └──────────────────────────▲───────────────────────────────────┘
                                   │ 只有基类允许触碰
                        ┌──────────┴───────────┐
                        │   EnemyBase（沙箱）   │
                        │  protected 原语：      │
                        │   MoveToward()        │
                        │   StopMoving()        │
                        │   PlayAnimation()     │
                        │   ShootAt()           │
                        │   DealDamageTo()      │
                        │   Log()               │
                        └──────────▲───────────┘
                                   │ 子类只能组合调用这些原语
                  ┌────────────────┴─────────────────┐
                  │                                  │
           ┌──────┴──────┐                    ┌──────┴──────┐
           │ GoblinEnemy │                    │  OrcEnemy   │
           │ TickBehavior│                    │ TickBehavior│
           └─────────────┘                    └─────────────┘`

// 3. 沙箱基类
const enemyBaseCode = `using Godot;

// 敌人行为沙箱：子类只能通过下面的 protected 原语影响世界
public abstract partial class EnemyBase : CharacterBody2D
{
    [Export] public float MoveSpeed { get; set; } = 120f;
    [Export] public int MaxHealth { get; set; } = 30;

    public int Health { get; private set; }

    public override void _Ready()
    {
        Health = MaxHealth;
        OnSpawn();
    }

    public override void _PhysicsProcess(double delta)
    {
        TickBehavior((float)delta);
        MoveAndSlide(); // 物理移动统一由基类执行
    }

    public virtual void TakeDamage(int amount)
    {
        if (Health <= 0) return;
        Health = Mathf.Max(0, Health - amount);
        PlayAnimation("hit");
        Log($"受到 {amount} 点伤害，剩余 {Health}");
        if (Health == 0) OnDeath();
    }

    // ---- 子类必须实现的钩子 ----
    protected abstract void OnSpawn();
    protected abstract void TickBehavior(float delta);

    protected virtual void OnDeath()
    {
        Log("被击败");
        QueueFree();
    }

    // ---- 沙箱原语：protected、语义清晰、每条约一件事 ----
    protected void MoveToward(Vector2 target, float delta)
    {
        Vector2 dir = GlobalPosition.DirectionTo(target);
        Velocity = dir * MoveSpeed;
        if (dir != Vector2.Zero)
        {
            PlayAnimation("walk");
        }
    }

    protected void StopMoving()
    {
        Velocity = Vector2.Zero;
    }

    protected void PlayAnimation(string animName)
    {
        var sprite = GetNodeOrNull<AnimatedSprite2D>("AnimatedSprite2D");
        if (sprite != null && sprite.SpriteFrames.HasAnimation(animName))
        {
            sprite.Play(animName);
        }
    }

    protected void ShootAt(Vector2 target, int damage)
    {
        if (Health <= 0) return;
        Vector2 dir = GlobalPosition.DirectionTo(target);
        var bulletScene = GD.Load<PackedScene>("res://scenes/bullet.tscn");
        var bullet = bulletScene.Instantiate<Bullet>();
        bullet.Setup(GlobalPosition, dir, damage);
        GetTree().CurrentScene.AddChild(bullet);
        Log($"向 {target} 发射子弹，伤害 {damage}");
    }

    protected void DealDamageTo(Node2D target, int amount)
    {
        if (Health <= 0) return;
        if (target.HasMethod("TakeDamage"))
        {
            target.Call("TakeDamage", amount);
            Log($"对 {target.Name} 造成 {amount} 点伤害");
        }
    }

    protected void Log(string message)
    {
        GD.Print($"[{Name}] {message}");
    }
}`

// 3. 子类
const goblinOrcCode = `using Godot;

// 哥布林：远了追击，近了抛射
public partial class GoblinEnemy : EnemyBase
{
    [Export] public float AttackRange { get; set; } = 160f;

    protected override void OnSpawn()
    {
        PlayAnimation("appear");
        Log("哥布林登场");
    }

    protected override void TickBehavior(float delta)
    {
        Node2D? player = GetTree().GetFirstNodeInGroup("player") as Node2D;
        if (player == null)
        {
            StopMoving();
            return;
        }

        float dist = GlobalPosition.DistanceTo(player.GlobalPosition);
        if (dist <= AttackRange)
        {
            StopMoving();
            PlayAnimation("throw");
            ShootAt(player.GlobalPosition, 5);
        }
        else
        {
            MoveToward(player.GlobalPosition, delta);
        }
    }
}

// 兽人：只会近战，受伤后会硬直
public partial class OrcEnemy : EnemyBase
{
    [Export] public int MeleeDamage { get; set; } = 12;
    [Export] public float MeleeRange { get; set; } = 70f;

    protected override void OnSpawn()
    {
        PlayAnimation("roar");
        Log("兽人登场");
    }

    protected override void TickBehavior(float delta)
    {
        Node2D? player = GetTree().GetFirstNodeInGroup("player") as Node2D;
        if (player == null)
        {
            StopMoving();
            return;
        }

        if (GlobalPosition.DistanceTo(player.GlobalPosition) <= MeleeRange)
        {
            StopMoving();
            PlayAnimation("attack");
            DealDamageTo(player, MeleeDamage);
        }
        else
        {
            MoveToward(player.GlobalPosition, delta);
        }
    }

    public override void TakeDamage(int amount)
    {
        base.TakeDamage(amount);
        if (Health > 0)
        {
            PlayAnimation("stagger");
        }
    }
}

// 说明：GetTree().GetFirstNodeInGroup("player") 是唯一"越界"的引擎调用，
// 实际项目里可以把它也收进基类原语 FindPlayer()，让子类做到零裸调用。`

const sandboxOutput = `[Goblin] 哥布林登场
[Goblin] 向 (120, 0) 发射子弹，伤害 5
[Orc] 兽人登场
[Orc] 对 Player 造成 12 点伤害
[Goblin] 受到 5 点伤害，剩余 20
[Goblin] 被击败`

// 4. 伪沙箱
const badBaseCode = `using Godot;

// ❌ 伪沙箱：原语太通用，等于把外部系统直接暴露给子类
public abstract partial class EnemyBase : Node2D
{
    protected Node GetAnyNode(string path) => GetTree().CurrentScene.GetNode(path);

    protected Variant CallAny(string method, params Variant[] args)
        => GetTree().CurrentScene.Call(method, args);

    protected PackedScene LoadAny(string path) => GD.Load<PackedScene>(path);

    protected void AnyLog(string msg) => GD.Print(msg);
}

// 子类很快又写成：
// var player = GetAnyNode("Level/Player");
// CallAny("TakeDamage", 5);
// ↑ 和没有沙箱一模一样，还多了一层"假封装"`

// 9. 上帝基类症状
const godBaseSigns = `// ❌ 典型症状：一个基类什么都管
public abstract partial class EnemyBase : CharacterBody2D
{
    protected void MoveToward(Vector2 target, float delta) { }
    protected void ShootAt(Vector2 target, int damage) { }
    protected void OpenInventory() { }
    protected void AddAchievement(string id) { }
    protected void UpdateHealthBarUi() { }
    protected void SaveToSlot(int slot) { }
    protected void PlayMusic(string track) { }
    // ... 30+ 个原语，800+ 行，改一处怕炸全部敌人
}`

// 5. 类型对象示意
const typeObjectDiagram = `子类爆炸（每种类型一个类）          类型对象（一个类 + N 份数据）
Enemy                              Enemy ──has-a──▶ Breed("slime")
 ├── SlimeEnemy                     │               Breed("fire_slime")
 ├── FireSlimeEnemy                 │               Breed("ice_slime")
 ├── IceSlimeEnemy                  │               Breed("elite_slime")
 └── GoblinEnemy                    └── 行为代码只写一份，差异全在数据里

新增「冰史莱姆」：                   新增「冰史莱姆」：
  新建 IceSlimeEnemy.cs 子类          在 breeds.json / .tres 里加一条数据
  复制代码、改数值、改技能             不改一行 C# 代码，重新运行即可`

// 6. 类型对象数据类与加载器
const breedTypesCode = `using Godot;
using System;
using System.Collections.Generic;
using System.Text.Json;

// 一条技能定义：纯数据
public sealed class SkillDef
{
    public string Id { get; set; } = "";
    public string Name { get; set; } = "";
    public int Damage { get; set; }
    public float Cooldown { get; set; } = 1f;
    public float Range { get; set; } = 100f;
}

// 类型对象：描述「一种怪物」的全部静态数据
public sealed class Breed
{
    public string Id { get; set; } = "";
    public string DisplayName { get; set; } = "";
    public int MaxHealth { get; set; } = 10;
    public float MoveSpeed { get; set; } = 80f;
    public int AttackDamage { get; set; } = 4;
    public float AttackRange { get; set; } = 60f;
    public string PrefabPath { get; set; } = "res://scenes/enemies/enemy.tscn";
    public List<string> SkillIds { get; set; } = new();
    public List<string> Tags { get; set; } = new();
}

// 加载 + 校验 + 按 ID 查找
public sealed class BreedDatabase
{
    private readonly Dictionary<string, Breed> _breeds = new();
    private readonly Dictionary<string, SkillDef> _skills = new();

    public IReadOnlyDictionary<string, Breed> Breeds => _breeds;

    public static BreedDatabase LoadFromJson(string breedPath, string skillPath)
    {
        var db = new BreedDatabase();
        var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };

        var skills = JsonSerializer.Deserialize<List<SkillDef>>(
            FileAccess.GetFileAsString(skillPath), options) ?? new List<SkillDef>();
        foreach (var skill in skills)
        {
            if (string.IsNullOrWhiteSpace(skill.Id))
                throw new InvalidOperationException("技能 Id 不能为空");
            if (!db._skills.TryAdd(skill.Id, skill))
                throw new InvalidOperationException($"技能 Id 重复: {skill.Id}");
        }

        var breeds = JsonSerializer.Deserialize<List<Breed>>(
            FileAccess.GetFileAsString(breedPath), options) ?? new List<Breed>();
        foreach (var breed in breeds)
        {
            db.Validate(breed);
            if (!db._breeds.TryAdd(breed.Id, breed))
                throw new InvalidOperationException($"怪物 Id 重复: {breed.Id}");
        }

        GD.Print($"[BreedDatabase] 已加载 {db._breeds.Count} 种怪物、{db._skills.Count} 个技能");
        return db;
    }

    public Breed GetBreed(string id)
    {
        if (!_breeds.TryGetValue(id, out var breed))
            throw new KeyNotFoundException($"未定义的怪物类型: {id}");
        return breed;
    }

    public SkillDef GetSkill(string id)
    {
        if (!_skills.TryGetValue(id, out var skill))
            throw new KeyNotFoundException($"未定义的技能: {id}");
        return skill;
    }

    private void Validate(Breed breed)
    {
        if (string.IsNullOrWhiteSpace(breed.Id))
            throw new InvalidOperationException("Breed.Id 不能为空");
        if (breed.MaxHealth <= 0)
            throw new InvalidOperationException($"Breed {breed.Id}: MaxHealth 必须大于 0");
        if (breed.MoveSpeed < 0)
            throw new InvalidOperationException($"Breed {breed.Id}: MoveSpeed 不能为负");
        if (!FileAccess.FileExists(breed.PrefabPath))
            throw new InvalidOperationException($"Breed {breed.Id}: 场景不存在 {breed.PrefabPath}");

        foreach (string skillId in breed.SkillIds)
        {
            if (!_skills.ContainsKey(skillId))
                throw new InvalidOperationException($"Breed {breed.Id} 引用了不存在的技能 {skillId}");
        }
    }
}`

const breedJson = `[
  {
    "id": "slime",
    "displayName": "史莱姆",
    "maxHealth": 12,
    "moveSpeed": 55,
    "attackDamage": 4,
    "attackRange": 50,
    "prefabPath": "res://scenes/enemies/slime.tscn",
    "skillIds": ["touch"],
    "tags": ["melee"]
  },
  {
    "id": "fire_slime",
    "displayName": "火史莱姆",
    "maxHealth": 16,
    "moveSpeed": 70,
    "attackDamage": 4,
    "attackRange": 60,
    "prefabPath": "res://scenes/enemies/slime.tscn",
    "skillIds": ["touch", "burn_aura"],
    "tags": ["melee", "fire"]
  }
]`

const skillJson = `[
  { "id": "touch", "name": "接触", "damage": 4, "cooldown": 1.0, "range": 50 },
  { "id": "burn_aura", "name": "灼烧光环", "damage": 2, "cooldown": 2.0, "range": 80 }
]`

// 6. 通用敌人
const breedEnemyCode = `using Godot;
using System.Collections.Generic;

// 只有一个 Enemy 类；不同「种类」完全来自注入的 Breed 数据
public partial class BreedEnemy : CharacterBody2D
{
    private Breed _breed = null!;
    private readonly List<SkillDef> _skills = new();

    // 运行期状态放在实例上，绝不写回 Breed / SkillDef
    private readonly Dictionary<string, float> _cooldownLeft = new();

    public string BreedId => _breed?.Id ?? "";

    public void Configure(Breed breed, BreedDatabase db)
    {
        _breed = breed;
        _skills.Clear();
        _cooldownLeft.Clear();
        foreach (string skillId in breed.SkillIds)
        {
            _skills.Add(db.GetSkill(skillId));
            _cooldownLeft[skillId] = 0f;
        }
        GD.Print($"生成 {breed.DisplayName}：HP={breed.MaxHealth} 速度={breed.MoveSpeed} 技能={string.Join(",", breed.SkillIds)}");
    }

    public override void _PhysicsProcess(double delta)
    {
        if (_breed == null) return;
        float dt = (float)delta;
        TickCooldowns(dt);

        Node2D? player = GetTree().GetFirstNodeInGroup("player") as Node2D;
        if (player == null)
        {
            Velocity = Vector2.Zero;
            return;
        }

        float dist = GlobalPosition.DistanceTo(player.GlobalPosition);
        if (dist > _breed.AttackRange)
        {
            Velocity = GlobalPosition.DirectionTo(player.GlobalPosition) * _breed.MoveSpeed;
        }
        else
        {
            Velocity = Vector2.Zero;
            TryUseSkill(player);
        }
        MoveAndSlide();
    }

    private void TickCooldowns(float dt)
    {
        foreach (SkillDef skill in _skills)
        {
            _cooldownLeft[skill.Id] = Mathf.Max(0f, _cooldownLeft[skill.Id] - dt);
        }
    }

    private void TryUseSkill(Node2D player)
    {
        foreach (SkillDef skill in _skills)
        {
            if (GlobalPosition.DistanceTo(player.GlobalPosition) > skill.Range) continue;
            if (_cooldownLeft[skill.Id] > 0f) continue;

            _cooldownLeft[skill.Id] = skill.Cooldown;
            GD.Print($"{_breed.DisplayName} 使用「{skill.Name}」，造成 {skill.Damage} 点伤害");
            if (player.HasMethod("TakeDamage"))
            {
                player.Call("TakeDamage", skill.Damage);
            }
            return; // 每帧最多放一个技能
        }
    }
}`

const breedSpawnerCode = `using Godot;

public partial class EnemySpawner : Node
{
    [Export] public string BreedId { get; set; } = "slime";

    public override void _Ready()
    {
        BreedDatabase db = BreedDatabase.LoadFromJson(
            "res://data/breeds.json", "res://data/skills.json");

        Breed breed = db.GetBreed(BreedId);
        var scene = GD.Load<PackedScene>(breed.PrefabPath);
        var enemy = scene.Instantiate<BreedEnemy>();

        // 先注入数据，再加入场景树
        enemy.Configure(breed, db);
        AddChild(enemy);
    }
}`

const breedOutput = `[BreedDatabase] 已加载 2 种怪物、2 个技能
生成 史莱姆：HP=12 速度=55 技能=touch
史莱姆 使用「接触」，造成 4 点伤害
生成 火史莱姆：HP=16 速度=70 技能=touch,burn_aura
火史莱姆 使用「接触」，造成 4 点伤害`

// 7. Resource 版
const breedResourceCode = `using Godot;

// 在 Inspector 里直接配置的类型对象 → 保存为 res://data/breeds/fire_slime.tres
[GlobalClass]
public partial class BreedData : Resource
{
    [Export] public string Id { get; set; } = "";
    [Export] public string DisplayName { get; set; } = "";
    [Export] public int MaxHealth { get; set; } = 10;
    [Export] public float MoveSpeed { get; set; } = 80f;
    [Export] public int AttackDamage { get; set; } = 4;
    [Export] public PackedScene? Prefab { get; set; }
    [Export] public Godot.Collections.Array<string> SkillIds { get; set; } = new();

    public void Validate()
    {
        if (string.IsNullOrWhiteSpace(Id))
            GD.PushError("BreedData：Id 不能为空");
        if (MaxHealth <= 0)
            GD.PushError($"BreedData {Id}：MaxHealth 必须大于 0");
        if (MoveSpeed < 0)
            GD.PushError($"BreedData {Id}：MoveSpeed 不能为负");
        if (Prefab == null)
            GD.PushError($"BreedData {Id}：没有配置 Prefab");
    }
}

// 一张总表：把散落的 .tres 收集起来，方便统一加载与校验
[GlobalClass]
public partial class BreedTable : Resource
{
    [Export] public Godot.Collections.Array<BreedData> Breeds { get; set; } = new();

    public void ValidateAll()
    {
        var seen = new System.Collections.Generic.HashSet<string>();
        foreach (BreedData breed in Breeds)
        {
            if (breed == null) continue;
            breed.Validate();
            if (!seen.Add(breed.Id))
                GD.PushError($"BreedTable：Id 重复 {breed.Id}");
        }
    }
}

// 读取示例（注意：拿到的是共享缓存实例，只读使用）
var table = GD.Load<BreedTable>("res://data/breeds/breed_table.tres");
table.ValidateAll();
BreedData fireSlime = table.Breeds[1];`

// 8. 混合用法
const hybridCode = `// 行为原型：只保留少数几个沙箱子类
public abstract partial class EnemyBase : CharacterBody2D
{
    protected BreedData Data { get; private set; } = null!;
    public void Bind(BreedData data) => Data = data;
    protected abstract void TickBehavior(float delta);
    // 原语略：MoveToward / PlayAnimation / ShootAt / DealDamageTo ...
}

public partial class RangedArchetype : EnemyBase
{
    protected override void TickBehavior(float delta)
    {
        // 走位用 Data.MoveSpeed；按 Data.SkillIds 选择技能
        // 行为模板只写一次，史莱姆 / 火史莱姆 / 精英史莱姆共用
    }
}

public partial class MeleeArchetype : EnemyBase
{
    protected override void TickBehavior(float delta) { /* 追击 + 近战 */ }
}

// 具体怪物全部是数据：ranged_elite.tres / melee_fire.tres ...
// 新增普通变种 = 新数据；新增一种全新打法 = 才加沙箱子类`

// 9. 共享可变
const sharedMutableCode = `// ❌ 把运行期状态写进共享的类型对象
breed.SkillIds.Remove("burn_aura");     // 改的是全局唯一那份 List
skill.Cooldown = 0.2f;                 // 史莱姆 A 写入，所有史莱姆一起变

// ✅ 静态数据只读，运行期状态放实例
private readonly Dictionary<string, float> _cooldownLeft = new();

void UseSkill(SkillDef skill)
{
    _cooldownLeft[skill.Id] = skill.Cooldown; // 只读 skill.Cooldown
}

// ✅ 必须克隆 Resource 时，明确要深拷贝
var copy = (BreedData)template.Duplicate(true); // true：子资源一起复制
// Duplicate(false)（默认）只复制本层属性，数组/子资源仍是共享引用`

// 9. 校验
const validateCode = `// ✅ 启动时跑一遍，坏配置立即失败并指出具体字段
public static void ValidateOrThrow(Breed breed, BreedDatabase db)
{
    var errors = new List<string>();

    if (string.IsNullOrWhiteSpace(breed.Id))
        errors.Add("Id 为空");
    if (breed.MaxHealth <= 0)
        errors.Add($"MaxHealth 非法: {breed.MaxHealth}");
    if (breed.AttackRange <= 0f)
        errors.Add($"AttackRange 非法: {breed.AttackRange}");
    if (!FileAccess.FileExists(breed.PrefabPath))
        errors.Add($"PrefabPath 不存在: {breed.PrefabPath}");

    foreach (string skillId in breed.SkillIds)
    {
        if (!db.HasSkill(skillId))
            errors.Add($"引用了不存在的技能: {skillId}");
    }

    if (errors.Count > 0)
    {
        string detail = string.Join("；", errors);
        throw new InvalidOperationException($"怪物配置 {breed.Id} 校验失败：{detail}");
    }
}`
</script>

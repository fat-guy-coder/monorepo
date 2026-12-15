<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">设计模式总览与选型</h1>
          <p class="text-sm text-slate-500 mt-1">面向游戏开发的设计模式地图——先识别变化点，再选模式；四大类 16 篇速览与 Godot 落地</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 总览</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么游戏需要设计模式 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么游戏需要一套自己的设计模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          你已经在 Go / Python / C# 和前端里见过「设计模式」：单例、观察者、工厂、策略……它们回答的是<strong>「代码怎么组织更好改」</strong>。
          游戏开发同样需要这个答案，但游戏多了一个普通应用没有的核心约束——<strong>它是一台每秒要转 60 次的实时机器</strong>。
          所有逻辑不是被「请求」触发的，而是被一个 <strong>Game Loop</strong> 每帧推进的；对象会高频创建/销毁；一帧只有约 16.6ms 的预算。
        </p>

        <div class="mb-4">
          <Code language="text" :code="frameDiagram" title="🧭 一帧里发生的事（简化）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          于是游戏设计模式要同时处理三件事：<strong>时间</strong>（循环、固定步长、暂停）、<strong>组织</strong>（对象怎么拼、状态怎么切）、
          <strong>成本</strong>（每帧分配、遍历、渲染的预算）。本模块 16 篇就是围绕这三件事展开的一张地图：
          先看全景（本篇），再按需钻进某一篇，最后回到项目里用 Godot C# 落地。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>架构与组织</strong>：游戏循环、Update Method、组件与 ECS、状态机、服务定位——决定「代码骨架长什么样」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>解耦与通信</strong>：观察者/信号、事件队列、命令、中介者/黑板——决定「模块之间怎么说话，而不互相认识」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>玩法与内容</strong>：工厂、策略、行为树、类型对象——决定「策划改一个数值/加一种敌人，要不要改代码」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>优化与数据</strong>：对象池、空间分割、脏标记、数据局部性——决定「同屏 500 个子弹为什么还不卡」。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            浏览器页面是<strong>事件驱动</strong>的：用户点了按钮，事件循环才把回调丢进队列执行，没事件时页面上什么都不发生。
            游戏则是一个<strong>永不停止的 rAF 循环</strong>：每 16ms 不管有没有输入，都要把世界里的角色、子弹、AI 全部推进一次。
            所以游戏里的「观察者」≈ DOM 事件监听，游戏里的「Update」≈ 每帧都执行的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code> 回调，
            而「对象池」≈ 虚拟列表复用 DOM 节点避免频繁创建销毁。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Game Loop 很像 Go 里一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">time.NewTicker(16 * time.Millisecond)</code> 驱动的固定节拍循环：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">for { select { case &lt;-ticker.C: world.Tick(dt) } }</code>。
            Update Method 类似统一接口的 worker：所有实体实现 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Update(dt)</code>，循环里挨个调用。
            区别是：游戏循环对延迟极其敏感（错过一帧玩家就感到卡顿），而 Go 后端的 ticker 可以容忍几十毫秒抖动，但要求并发安全、可优雅退出。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            游戏循环像<strong>交响乐团指挥</strong>：不管乐手准备好了没有，指挥棒都按节拍挥下去（60 拍/秒），
            小提琴（玩家）、鼓（物理）、小号（特效）都在同一个拍子上行动。设计模式则是乐团的<strong>编制与排练规则</strong>——
            谁负责哪一段、怎么听指挥的提示（信号）、临时加一位乐手怎么不弄乱全场（对象池/数据驱动）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本模块默认你已经学过 <strong>C# 阶段 1~8</strong>（尤其 <code class="bg-blue-100 px-1 rounded text-xs font-mono">csharp-8-1-godot-csharp-setup</code> 里的节点、信号、Autoload、Resource）。
            示例统一使用 <strong>Godot 4.4+ C#</strong> 或可直接 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet run</code> 的控制台程序；前者贴近真实项目，后者方便你脱离引擎单独验证模式本身。</p>
        </aside>
      </section>

      <!-- 2. 设计模式不是银弹 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          设计模式不是银弹：先识别变化点，再选模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          GoF 那本书里有一句最重要、也最容易被忽略的话：<strong>「设计模式是对反复出现的问题的解决方案，而不是拿来套用的模板。」</strong>
          模式的价值来自它<strong>隔离了一个变化点</strong>。如果那个东西不会变，套上模式只会多出一层间接调用、多几个文件、多几倍理解成本。
          所以正确的顺序是：<strong>先找出「什么会变」，再看哪种模式让这个变化只影响一处</strong>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">识别变化点的 4 个问题</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>这东西在策划表 / 平衡补丁里会变吗？</strong>（伤害公式、敌人属性、技能冷却）→ 倾向<strong>数据驱动 / 类型对象 / 策略</strong>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>会不断新增「种类」吗？</strong>（新武器、新敌人、新关卡机关）→ 倾向<strong>组件 / 工厂 / 行为树</strong>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>现在有几个地方互相直接 new / 直接调用？</strong>（UI 直接改玩家血量、音效写死在伤害函数里）→ 倾向<strong>观察者 / 事件队列 / 命令</strong>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>性能热点在哪？</strong>（每帧 new 对象、上千个碰撞检测、频繁重算网格）→ 倾向<strong>对象池 / 空间分割 / 脏标记 / 数据局部性</strong>。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">
          看一个最常见的例子：武器伤害公式。最直接的写法是在攻击函数里写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch (weaponType)</code>；
          每加一种伤害类型就改一次核心战斗代码。下面的控制台示例把「伤害公式」识别为变化点，用<strong>策略模式</strong>隔离它：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="strategyExample" title="DamageDemo/Program.cs（dotnet run 可直接运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="strategyOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意里面的「收益边界」：如果游戏永远只有一种物理伤害，那这个接口就是浪费；一旦有「火球无视一半护甲」「暴击加成」「元素克制」，
          新增公式只需新增一个类，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Weapon</code> 和战斗流程一行都不用改。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两种反向错误</strong><br/>
            1. <strong>过早抽象</strong>：原型期只有一把剑，却先写抽象工厂 + 策略 + 访问者 + 事件总线。每帧逻辑被拆成 10 个文件，改一个数字要跳 5 层——这是负收益。<br/>
            2. <strong>永不重构</strong>：等 <code class="bg-amber-100 px-1 rounded text-xs font-mono">switch</code> 长到 300 行、第三个人不敢改战斗代码时才想起来抽模式，此时迁移成本已经翻了几倍。
            经验法则：<strong>同一处变化出现第 2~3 次，或新人已经踩坑，就是抽模式的信号</strong>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：用「三次法则」筛选模式</strong><br/>
            需求 / 变体第 1 次出现：直接写最直白的代码；第 2 次：抽个函数或小类；第 3 次：才考虑引入模式。
            游戏原型阶段优先<strong>可玩性</strong>，进入内容量产阶段再向模式要扩展性。每个模式引入前问自己三句：
            「它隔离的变化点真的存在吗？」「不加它，三个月后会痛吗？」「加它，团队今天能看懂吗？」
          </p>
        </aside>
      </section>

      <!-- 3. 模式地图 16 篇 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          本模块 16 篇地图：四大类与「何时查」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的表就是整个模块的目录。每篇文档都遵循同一个结构：<strong>问题场景 → 模式原理 → 完整 C# 示例 → Godot 落地 → 常见错误 → 小结</strong>。
          你不用按顺序读，按「我现在遇到了什么」查表即可；但<strong>第 1 篇游戏循环建议先读</strong>，因为后面的 Update / 组件 / 对象池都建立在它之上。
        </p>

        <div class="mb-4">
          <Code language="text" :code="mapDiagram" title="🗺️ 16 篇知识地图" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">A. 架构与组织（4 篇）—— 决定程序骨架</h3>
        <div class="overflow-x-auto mb-6">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">篇目 / 菜单 name</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时查</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">
                  <Link :route="'game-dp-arch-1-game-loop'" text="game-dp-arch-1-game-loop" animation="none" size="small"
                    class="p-0! text-xs! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />
                </td>
                <td class="px-4 py-2 border border-slate-200">Game Loop / Update Method</td>
                <td class="px-4 py-2 border border-slate-200">固定时间步、delta、物理与渲染分离、每帧推进对象</td>
                <td class="px-4 py-2 border border-slate-200">移动帧率不一致、物理穿墙、暂停/时间缩放、想自己写循环</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">
                  <Link :route="'game-dp-arch-2-component-ecs'" text="game-dp-arch-2-component-ecs" animation="none" size="small"
                    class="p-0! text-xs! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />
                </td>
                <td class="px-4 py-2 border border-slate-200">Component / ECS</td>
                <td class="px-4 py-2 border border-slate-200">用组合代替继承，把数据与行为拆成可拼装模块</td>
                <td class="px-4 py-2 border border-slate-200">继承树越写越深、想给敌人加「会飞 + 会回血」、同屏实体很多</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-arch-3-state-machine</td>
                <td class="px-4 py-2 border border-slate-200">State / 分层状态机</td>
                <td class="px-4 py-2 border border-slate-200">把 if-else 状态切换收拢成状态对象，管理跳跃/受击/眩晕</td>
                <td class="px-4 py-2 border border-slate-200">角色状态一多就出现布尔标志地狱、状态切换漏清理</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-arch-4-service-locator</td>
                <td class="px-4 py-2 border border-slate-200">Service Locator / DI</td>
                <td class="px-4 py-2 border border-slate-200">统一提供音频、存档、时间等服务，避免到处 GetNode 全局单例</td>
                <td class="px-4 py-2 border border-slate-200">节点间找服务写死路径、测试时想替换假实现、Autoload 互相依赖</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">B. 解耦与通信（4 篇）—— 决定模块怎么说话</h3>
        <div class="overflow-x-auto mb-6">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">篇目 / 菜单 name</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时查</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-decouple-1-observer</td>
                <td class="px-4 py-2 border border-slate-200">Observer / 信号系统</td>
                <td class="px-4 py-2 border border-slate-200">一个事件通知多个关心者，发送方不认识接收方</td>
                <td class="px-4 py-2 border border-slate-200">UI 要跟着血量/分数刷新、成就/音效要监听事件</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-decouple-2-event-queue</td>
                <td class="px-4 py-2 border border-slate-200">Event Queue / 事件总线</td>
                <td class="px-4 py-2 border border-slate-200">把事件排到队列里延后统一处理，切断同步调用链</td>
                <td class="px-4 py-2 border border-slate-200">回调里又触发回调导致连锁崩坏、伤害/死亡/掉落要统一结算</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-decouple-3-command</td>
                <td class="px-4 py-2 border border-slate-200">Command + 撤销/重放</td>
                <td class="px-4 py-2 border border-slate-200">把「动作」封装成对象，支持排队、回放、撤销</td>
                <td class="px-4 py-2 border border-slate-200">输入缓冲、技能队列、录像回放、编辑器的撤销重做</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-decouple-4-mediator</td>
                <td class="px-4 py-2 border border-slate-200">Mediator / 黑板</td>
                <td class="px-4 py-2 border border-slate-200">用一个中间人协调多方交互，共享局部知识黑板</td>
                <td class="px-4 py-2 border border-slate-200">UI 面板互相联动、AI 小队共享目标、N×N 对象互相引用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">C. 玩法与内容（4 篇）—— 决定策划改东西要不要动代码</h3>
        <div class="overflow-x-auto mb-6">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">篇目 / 菜单 name</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时查</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-gameplay-1-factory</td>
                <td class="px-4 py-2 border border-slate-200">Factory / Prototype / 注册表</td>
                <td class="px-4 py-2 border border-slate-200">按 id/配置表创建对象，业务不直接 new 具体类</td>
                <td class="px-4 py-2 border border-slate-200">掉落表、关卡刷怪、技能创建、对象池取用统一入口</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-gameplay-2-strategy</td>
                <td class="px-4 py-2 border border-slate-200">Strategy / 可插拔行为</td>
                <td class="px-4 py-2 border border-slate-200">同一接口不同算法，运行时切换或从数据选择</td>
                <td class="px-4 py-2 border border-slate-200">不同武器/技能的伤害与瞄准、不同难度曲线、AI 移动方式</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-gameplay-3-behavior-tree</td>
                <td class="px-4 py-2 border border-slate-200">Behavior Tree / 黑板</td>
                <td class="px-4 py-2 border border-slate-200">用可组合节点描述「条件 → 动作 → 回退」的 AI 决策</td>
                <td class="px-4 py-2 border border-slate-200">敌人 AI 复杂到状态机画不下、策划要自己调行为树</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-gameplay-4-type-object</td>
                <td class="px-4 py-2 border border-slate-200">Type Object（Godot Resource）</td>
                <td class="px-4 py-2 border border-slate-200">把「一类东西」的属性与共享行为抽成数据对象</td>
                <td class="px-4 py-2 border border-slate-200">史莱姆/哥布林只是数值和行为不同、想用 .tres 配置敌人/道具</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">D. 优化与数据（4 篇）—— 决定性能预算怎么花</h3>
        <div class="overflow-x-auto mb-6">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">篇目 / 菜单 name</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时查</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-opt-1-object-pool</td>
                <td class="px-4 py-2 border border-slate-200">Object Pool</td>
                <td class="px-4 py-2 border border-slate-200">重复使用子弹/特效/飘字，避免频繁创建销毁与 GC 卡顿</td>
                <td class="px-4 py-2 border border-slate-200">大量短命对象、弹幕/粒子/伤害数字、帧率周期性掉帧</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-opt-2-spatial-partition</td>
                <td class="px-4 py-2 border border-slate-200">Spatial Partition（网格/四叉树）</td>
                <td class="px-4 py-2 border border-slate-200">只查附近格子里的对象，把 O(n²) 邻域查询降下来</td>
                <td class="px-4 py-2 border border-slate-200">同屏大量单位互相索敌、范围伤害、避免子弹逐个碰撞检测</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-opt-3-dirty-flag</td>
                <td class="px-4 py-2 border border-slate-200">Dirty Flag / 增量更新</td>
                <td class="px-4 py-2 border border-slate-200">只在数据真的变了才重算/重传，缓存结果</td>
                <td class="px-4 py-2 border border-slate-200">小地图、寻路网格、属性面板、每帧重算却很少变化的数据</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs text-cyan-700">game-dp-opt-4-data-locality</td>
                <td class="px-4 py-2 border border-slate-200">Data Locality（SoA / 连续数组）</td>
                <td class="px-4 py-2 border border-slate-200">按批处理组织数据，提升 CPU 缓存命中与向量化机会</td>
                <td class="px-4 py-2 border border-slate-200">上千单位模拟卡在内存访问、想用 ECS 式连续存储</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>表里的菜单 name 就是学习网站里的路由名，后续文档陆续补齐后可以直接点击跳转。
            现在可以先记住分组规律：<code class="bg-blue-100 px-1 rounded text-xs font-mono">game-dp-arch-*</code>（架构）、
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">game-dp-decouple-*</code>（解耦）、
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">game-dp-gameplay-*</code>（玩法）、
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">game-dp-opt-*</code>（优化）。</p>
        </aside>
      </section>

      <!-- 4. 与 GoF 23 模式的关系 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          与 GoF 23 种设计模式的关系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          GoF（《设计模式：可复用面向对象软件的基础》）的 23 种模式按<strong>创建型、结构型、行为型</strong>分类，面向的是通用 OO 软件。
          游戏设计模式大部分<strong>并不是新的发明</strong>——它们要么是 GoF 模式在游戏约束下的变体，要么是 GoF 完全没覆盖的「游戏专属」模式
          （尤其是<strong>时间与数据布局</strong>相关的）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GoF 分类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GoF 模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏里的对应 / 变体</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键差异</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">创建型</td>
                <td class="px-4 py-2 border border-slate-200">Factory / Abstract Factory / Prototype / Builder / Singleton</td>
                <td class="px-4 py-2 border border-slate-200">工厂注册表、PackedScene 实例化、Resource 复制、类型对象、Autoload / 服务定位</td>
                <td class="px-4 py-2 border border-slate-200">游戏同时创建成百上千实例，工厂常与<strong>对象池</strong>配对；单例在游戏里被信号/服务定位稀释</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结构型</td>
                <td class="px-4 py-2 border border-slate-200">Adapter / Bridge / Composite / Decorator / Facade / Flyweight / Proxy</td>
                <td class="px-4 py-2 border border-slate-200">组件模式（组合）、ECS、外观（GameFacade）、享元 + Resource、对象池</td>
                <td class="px-4 py-2 border border-slate-200">游戏的「组合」更强调<strong>数据与更新调度</strong>，不只是树形 UI；享元追求的是内存与缓存</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">行为型</td>
                <td class="px-4 py-2 border border-slate-200">Observer / Command / State / Strategy / Template Method / Mediator / Chain of Responsibility / Visitor 等</td>
                <td class="px-4 py-2 border border-slate-200">信号系统、事件队列、命令回放、状态机、行为树（State + Strategy + Chain 的混合体）、黑板（Mediator）</td>
                <td class="px-4 py-2 border border-slate-200">行为树把多种 GoF 模式组合成可编辑的树；事件系统要考虑<strong>同一帧内的延迟/顺序</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          另一类模式在 GoF 里<strong>找不到对应</strong>，因为 GoF 假设「程序由事件驱动」，而游戏由「循环驱动」：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏专属模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GoF 没有覆盖的原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Game Loop / Fixed Timestep / Update Method</td><td class="px-4 py-2 border border-slate-200">通用软件没有「每帧推进整个模拟」的需求，时间由 OS 事件或请求驱动。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Component / ECS / Type Object</td><td class="px-4 py-2 border border-slate-200">游戏实体需要极致组合与批量数据布局，GoF 的组合模式侧重对象树而非运行期拼装。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Object Pool / Spatial Partition / Dirty Flag / Data Locality</td><td class="px-4 py-2 border border-slate-200">这些是实时性能优化模式，只在 16ms 帧预算与大规模实体下才成为「模式」。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            GoF 23 种模式 ≈ 你在前端设计模式文档里看到的「单例（Store）、观察者（EventBus）、策略（表单校验）、命令（撤销重做）、外观（API 封装）」；
            游戏模式额外多出来的部分 ≈ 前端的<strong>渲染管线与性能优化</strong>：rAF 帧调度、虚拟列表复用、Web Worker 数据布局。
            两者共享 OO 思想，但游戏的「时间」是一等公民。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            后端也有 GoF 对应物：中间件链 ≈ Chain of Responsibility / Decorator，<code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> ≈ Strategy/Command，
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> ≈ 对象池，事件总线 ≈ Observer/Mediator。
            但后端没有「帧」的概念：Go 的 worker pool 追求吞吐量，游戏循环追求<strong>每帧确定性完成</strong>——这正是定时器、固定步长与性能预算存在的理由。</p>
        </aside>
      </section>

      <!-- 5. Godot 如何天然支持 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Godot 的节点 / 信号 / Resource / Autoload 如何天然支持或替代模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          学模式最容易犯的错，是把其他引擎的套路硬搬进 Godot。Godot 的架构本身就内置了不少模式：
          <strong>场景树就是组合模式</strong>，<strong>信号就是观察者</strong>，<strong>Resource 就是类型对象/享元</strong>，
          <strong>_Process/_PhysicsProcess 就是 Update Method</strong>。先了解引擎给了什么，再决定哪些模式需要自己补。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用法与边界</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点树 / 场景继承</td><td class="px-4 py-2 border border-slate-200">Composite、Component（轻量版）</td><td class="px-4 py-2 border border-slate-200">用子节点拼装坦克（Sprite2D + CollisionShape2D + Timer + 脚本），优先组合而非深继承。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">信号 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code></td><td class="px-4 py-2 border border-slate-200">Observer</td><td class="px-4 py-2 border border-slate-200">节点间 1 对 N 通知的首选；同步调用，注意顺序与生命周期；跨场景级广播可配合事件总线。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Resource（<code class="bg-slate-100 px-1 rounded text-xs font-mono">.tres</code>）</td><td class="px-4 py-2 border border-slate-200">Type Object、Flyweight、Prototype</td><td class="px-4 py-2 border border-slate-200">把配置数据做成自定义 Resource 在 Inspector 里编辑；多个实例共享只读数据，改状态前要 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Duplicate()</code>。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Autoload</td><td class="px-4 py-2 border border-slate-200">Singleton、Service Locator</td><td class="px-4 py-2 border border-slate-200">跨场景全局状态/服务（GameManager、AudioManager）；别把所有逻辑都塞进去，避免变成全局垃圾桶。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">_Process / _PhysicsProcess</td><td class="px-4 py-2 border border-slate-200">Game Loop + Update Method</td><td class="px-4 py-2 border border-slate-200">引擎已替你跑好主循环并调度所有节点；普通脚本无需自己写 while 循环。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">PackedScene / 实例化</td><td class="px-4 py-2 border border-slate-200">Factory、Prototype</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code> 是引擎级工厂；按 id 查表创建可再包一层注册表。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分组 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddToGroup</code></td><td class="px-4 py-2 border border-slate-200">轻量广播 / 注册表</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CallGroup</code> 可批量通知一组节点；适合「所有可暂停对象」「所有敌人」这类集合操作。</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          示例：用 Godot C# 信号实现观察者。场景结构为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main</code>，
          子节点分别是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code>（CharacterBody2D）和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HUD/HealthHud</code>（Control）。
          玩家只管发信号，HUD 自己订阅——玩家不认识 HUD。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="signalPlayerCode" title="Player.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="signalHudCode" title="HUD/HealthHud.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后依次造成 30、50 点伤害，Output 输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="signalOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          再来看 Resource 如何天然充当<strong>类型对象</strong>：策划在 Inspector 里建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">slime.tres</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">goblin.tres</code>，
          代码里同一份 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy</code> 脚本按不同数据运行，加一种敌人不需要新建子类：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="resourceEnemyCode" title="EnemyStats.cs + Enemy.cs（数据驱动）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：引擎内置 ≠ 永远够用</strong><br/>
            信号是<strong>同步</strong>的：发射信号时所有监听者立刻执行，监听者里再发信号会形成深度调用链，排查顺序困难——复杂跨系统事件改用事件队列。
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 挂在每个节点上，但<strong>节点被释放后引擎会自动停止调度</strong>，这省掉了对象生命周期管理；
            如果自己实现对象池，记得 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> 而不是直接删除再重建。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：先问引擎给没给，再问要不要封装</strong><br/>
            节点通信优先用<strong>信号</strong>；配置数据优先用 <strong>Resource + [Export]</strong>；跨场景服务才用 <strong>Autoload</strong>；
            每帧逻辑优先用 <strong>_PhysicsProcess / _Process</strong>。只有当引擎能力不够（例如需要撤销、事件排队、复杂 AI 决策、上千实体优化）时，才引入本模块的自定义模式。</p>
        </aside>
      </section>

      <!-- 6. 与前端设计模式文档的区别 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          和前端设计模式文档相比，游戏多了哪四个约束？
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前端设计模式（单例 Store、观察者 EventBus、策略、命令、工厂、装饰器）和游戏设计模式有大量重叠，
          但<strong>同一个模式在游戏里的实现侧重点常常完全不同</strong>。差异来自四个游戏独有的约束：
          <strong>游戏循环、实时性、对象生命周期、性能</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端应用 / 设计模式文档</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发方式</td><td class="px-4 py-2 border border-slate-200">事件驱动：点击、输入、请求到达才执行</td><td class="px-4 py-2 border border-slate-200">循环驱动：每帧无条件推进全部对象，输入只是其中一种信号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">时间模型</td><td class="px-4 py-2 border border-slate-200">setTimeout / Date.now，时间精度容忍度高</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">delta</code>、固定时间步、物理插值、暂停与时间缩放必须显式设计</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象生命周期</td><td class="px-4 py-2 border border-slate-200">GC 自动回收，组件卸载由框架托管</td><td class="px-4 py-2 border border-slate-200">子弹/特效高频创建销毁；Godot 节点需显式 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree()</code>；对象池是常见解法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">性能预算</td><td class="px-4 py-2 border border-slate-200">首屏加载 + 交互响应，通常按秒/百毫秒算</td><td class="px-4 py-2 border border-slate-200">硬预算约 16.6ms/帧（60FPS）或 8.3ms（120FPS），一帧内要完成逻辑 + 物理 + 渲染</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存与缓存</td><td class="px-4 py-2 border border-slate-200">关注内存占用与包体积，JS 对象访问成本平均</td><td class="px-4 py-2 border border-slate-200">关注 GC 停顿、数据局部性、连续数组与 SoA、缓存未命中</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">并发</td><td class="px-4 py-2 border border-slate-200">主线程 + Web Worker，DOM 只能在主线程</td><td class="px-4 py-2 border border-slate-200">主线程跑模拟与渲染；C# 可多线程算逻辑但需与场景树谨慎同步（多改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">CallDeferred</code>）</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>游戏循环</strong>：前端是「有事才做」，游戏是「没事也要把所有东西推进一帧」。这直接催生了 Game Loop、Update Method、Fixed Timestep 这些 GoF 之外的模式。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>实时性</strong>：一次请求慢 200ms 用户可能没感觉，一帧慢 20ms 玩家就会感觉操作发黏。所有模式都要服从帧预算，异步/延迟逻辑必须想清楚在哪一帧发生。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>对象生命周期</strong>：前端组件由框架 mount/unmount；游戏对象由场景树或对象池管理，销毁时机、信号断开、子节点引用都要自己管，不然会报 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ObjectDisposedException</code> 或读到已释放节点。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>性能</strong>：前端模式文档很少把「每帧分配 0 字节」「按连续数组遍历」当回事；在游戏里，一个每帧 new 的 List 就足以制造可见的卡顿尖刺。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            React 的组件生命周期（mount → update → unmount）对应不上游戏的「每帧 update」：游戏里一个敌人可以存活 10 分钟，<strong>每一帧都会被 update 一次</strong>，
            而它可能只被渲染一次或每帧都渲染。可以把它想成「一个永远在跑的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code> 循环里，
            所有组件的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useEffect</code> 都每帧执行」——所以性能与状态管理必须按帧来设计。
          </p>
        </aside>
      </section>

      <!-- 7. 选型决策树 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          选型决策树与速查表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          遇到具体问题时，从下面这棵决策树从上往下问。注意每个分支都先给<strong>最轻的解法</strong>，只有「热点 / 复杂度确实存在」时才升级到重模式：
        </p>

        <div class="mb-4">
          <Code language="text" :code="decisionTree" title="🌳 模式选型决策树" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">症状 → 先查哪篇</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">你遇到的现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优先考虑</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">先别急着上</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">高刷屏上角色跑得更快 / 物理穿墙</td><td class="px-4 py-2 border border-slate-200">Game Loop、固定时间步、<code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code></td><td class="px-4 py-2 border border-slate-200">不要在每帧手动乘固定 0.016</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">各种敌人共享部分能力，继承越来越深</td><td class="px-4 py-2 border border-slate-200">组件模式 / ECS、类型对象</td><td class="px-4 py-2 border border-slate-200">先别写整套 ECS 框架</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">角色状态越多越乱，bool 标志满天飞</td><td class="px-4 py-2 border border-slate-200">状态模式 / 分层状态机</td><td class="px-4 py-2 border border-slate-200">别用十几个嵌套 if</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">UI / 音效 / 成就都想知道「敌人死了」</td><td class="px-4 py-2 border border-slate-200">信号 / 观察者；复杂时事件队列</td><td class="px-4 py-2 border border-slate-200">别让战斗代码直接调用所有 UI</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">同一数据每帧重算但几乎不变</td><td class="px-4 py-2 border border-slate-200">脏标记 / 缓存</td><td class="px-4 py-2 border border-slate-200">先 profile，别猜</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">弹幕/特效多时偶发掉帧</td><td class="px-4 py-2 border border-slate-200">对象池、避免每帧分配</td><td class="px-4 py-2 border border-slate-200">先确认是 GC 还是渲染瓶颈</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">同屏单位互相索敌卡成 PPT</td><td class="px-4 py-2 border border-slate-200">空间分割（网格 / 四叉树）</td><td class="px-4 py-2 border border-slate-200">O(n²) 数量小的时候别过度优化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">策划想自己调敌人 AI / 技能组合</td><td class="px-4 py-2 border border-slate-200">行为树、类型对象、数据驱动</td><td class="px-4 py-2 border border-slate-200">别把规则硬编码进 C#</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">需要回放 / 撤销 / 输入缓冲</td><td class="px-4 py-2 border border-slate-200">命令模式</td><td class="px-4 py-2 border border-slate-200">别直接改全局状态再反推</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">选型的四步流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>写出变化点</strong>：用一句话描述「什么以后会经常改/加」——例如「新增武器伤害计算方式」。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>检查约束</strong>：会不会落在每帧热路径上？会不会产生 GC？是否要支持 Inspector 编辑或存档？团队是否熟悉该模式？</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>选最小模式</strong>：能用一个接口 + 几个类解决的，不上完整框架；能用 Godot 内置信号/Resource 的，不自己造轮子。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>度量后再升级</strong>：先跑起来，用 profiler / 帧时间 / 改动成本验证；不够再换更重的模式（如从组件升级到 ECS）。</span> </li>
        </ol>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            选模式像装修时选收纳方案：先弄清楚「什么东西会越来越多」（变化点），再决定是买几个抽屉（接口/策略）、做整面墙柜（ECS），
            还是先叠在桌上等真的放不下再说（先写直白代码）。一上来就把全屋做成复杂机关，住进去只会找不到开关。
          </p>
        </aside>
      </section>

      <!-- 8. 常见反模式预告 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见反模式预告：后面每篇会反复回来的坑
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些反模式在独立游戏和 Godot 项目里极其常见。先在这里混个脸熟，后面 16 篇遇到对应场景时会展开讲「怎么改」：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型表现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应解法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">上帝类 GameManager</td><td class="px-4 py-2 border border-slate-200">一个 2000 行脚本管分数、刷怪、UI、音效、存档</td><td class="px-4 py-2 border border-slate-200">所有人都依赖它，改一处崩一片，无法并行开发</td><td class="px-4 py-2 border border-slate-200">拆分服务 + 事件/信号解耦（解耦篇）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">继承地狱</td><td class="px-4 py-2 border border-slate-200">Item → Weapon → RangedWeapon → FireRangedWeapon → LegendaryFireRangedWeapon</td><td class="px-4 py-2 border border-slate-200">加一个「会飞的近战武器」就要重排继承树</td><td class="px-4 py-2 border border-slate-200">组件 / 类型对象（架构与玩法篇）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧 GetNode / 字符串查找</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里每帧 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode("A/B/C")</code>、按字符串比较状态</td><td class="px-4 py-2 border border-slate-200">路径查找与分配产生开销，拼错路径运行时才炸</td><td class="px-4 py-2 border border-slate-200">_Ready 缓存引用、枚举 / StringName（优化篇）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Autoload 当全局垃圾桶</td><td class="px-4 py-2 border border-slate-200">什么都往 /root 下挂，Autoload 之间互相 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode("/root/...")</code></td><td class="px-4 py-2 border border-slate-200">初始化顺序脆弱，测试困难，场景间隐式耦合</td><td class="px-4 py-2 border border-slate-200">服务定位 / 依赖注入（架构篇）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为模式而模式</td><td class="px-4 py-2 border border-slate-200">一个只有 2 种敌人的原型，写了抽象工厂 + 访问者 + 事件总线</td><td class="px-4 py-2 border border-slate-200">代码量翻倍、调试链路变长、KPI 只剩「架构好看」</td><td class="px-4 py-2 border border-slate-200">回到第 2 节：先确认变化点再上模式</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">信号回调黑洞</td><td class="px-4 py-2 border border-slate-200">A 发信号 → B 改状态 → 发信号 → C 销毁节点 → 触发更多回调</td><td class="px-4 py-2 border border-slate-200">调用栈深不可测，偶发顺序 bug、引用了已释放节点</td><td class="px-4 py-2 border border-slate-200">事件队列、明确事件顺序（解耦篇）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧 new / LINQ 分配</td><td class="px-4 py-2 border border-slate-200">每帧 <code class="bg-slate-100 px-1 rounded text-xs font-mono">new List&lt;Enemy&gt;()</code>、LINQ 链、字符串拼接</td><td class="px-4 py-2 border border-slate-200">GC 周期性停顿，形成卡顿尖刺</td><td class="px-4 py-2 border border-slate-200">复用集合、对象池、缓存（优化篇）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要一上来就做优化，也不要一上来就做抽象</strong><br/>
            游戏开发的两大陷阱方向相反：<strong>性能上「凭感觉优化」</strong>（还没 profile 就上 ECS / 池化）和<strong>架构上「凭感觉抽象」</strong>（还没变化点就上模式）。
            正确姿势都是先有可运行、可度量的简单版本，再针对真实瓶颈和真实改动点出手。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：给每个模式留一条「逃生通道」</strong><br/>
            引入模式时保持接口小而少（例如只暴露 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Update(double dt)</code> 或一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Calculate()</code>），
            这样如果发现模式不划算，可以低成本拆回去。永远不要让「模式框架」比游戏玩法本身更大——游戏的最终目标是好玩，不是架构图漂亮。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住一句话：<strong>模式是名词，但好的设计是动词</strong>——先「识别变化」，再「隔离变化」，最后「验证收益」。
            如果你在项目里发现某个模块改起来越来越痛，回头查本模块的对应篇目，通常都能找到现成的药方。</p>
        </aside>
      </section>

      <!-- 9. 学习路线与小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          学习路线与小结
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">推荐阅读顺序</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>必读地基</strong>：<Link :route="'game-dp-arch-1-game-loop'" text="游戏循环与 Update 模式" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> ——所有即时逻辑的时间基础，先搞懂固定步长、delta、_PhysicsProcess。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>组织实体</strong>：<Link :route="'game-dp-arch-2-component-ecs'" text="组件模式与 ECS" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> ——放弃深继承，学会用组合和节点拼装能力。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>解耦通信</strong>：观察者 / 信号 → 事件队列 → 命令 → 中介者。先让模块敢独立存在，再谈复杂玩法。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>玩法扩展</strong>：工厂 / 策略 / 行为树 / 类型对象，配合 Godot Resource 让策划能自己配内容。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600"><strong>性能收口</strong>：<strong>最后</strong>再学对象池、空间分割、脏标记、数据局部性——带着 profiler 数据学，效果最好。</span> </li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">一页纸总结</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>模式不是银弹</strong>：先识别变化点（会改什么 / 会加什么 / 哪里痛 / 哪里慢），再选模式；三次法则做门槛。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>16 篇分四类</strong>：架构与组织（骨架）、解耦与通信（连接）、玩法与内容（配置）、优化与数据（成本）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>GoF 是基础不是全部</strong>：观察者/策略/命令/状态都能在 GoF 找到根；Game Loop、Update、ECS、对象池、空间分割、数据局部性是游戏专属增量。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 天然支持很多模式</strong>：节点树=组合、信号=观察者、Resource=类型对象、Autoload=单例/服务、_Process=Update Method——先问引擎有没有，再决定要不要手写。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>游戏和前端设计模式差在四个约束</strong>：游戏循环（循环驱动）、实时性（帧预算）、对象生命周期（显式销毁/池化）、性能（GC 与缓存）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>反模式比模式更值得记</strong>：上帝类、继承地狱、每帧 GetNode/分配、Autoload 垃圾桶、为模式而模式、信号回调黑洞。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇我们从最底层、也最容易踩坑的<strong>游戏循环</strong>开始：为什么 Godot 已经帮你写好了循环，你仍然必须理解固定时间步、delta 与 Update Method——
          因为后面所有模式（移动、状态机、对象池、ECS）的正确性都建立在「每一帧的时间是怎么推进的」之上。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <span></span>
        <Link :route="'game-dp-arch-1-game-loop'" text="下一节：游戏循环与 Update 模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么游戏需要设计模式" },
  { id: "sec-2", name: "不是银弹：先找变化点" },
  { id: "sec-3", name: "16 篇模式地图" },
  { id: "sec-4", name: "与 GoF 23 模式" },
  { id: "sec-5", name: "Godot 如何天然支持" },
  { id: "sec-6", name: "与前端设计模式的区别" },
  { id: "sec-7", name: "选型决策树与速查表" },
  { id: "sec-8", name: "常见反模式预告" },
  { id: "sec-9", name: "学习路线与小结" },
]

// 一帧示意图
const frameDiagram = `一帧（目标 16.6ms / 60FPS）
┌──────────────────────────────────────────────────────────┐
│ 1. 处理输入（Input）      ← 键盘/鼠标/手柄采样            │
│ 2. 游戏逻辑更新          ← 玩家、敌人、子弹、AI：update(dt)│
│ 3. 物理步进（固定步长）  ← 碰撞检测、刚体积分              │
│ 4. 处理事件队列          ← 伤害结算、死亡、掉落            │
│ 5. 渲染（渲染与逻辑分离）← 插值后画到屏幕                  │
└──────────────────────────────────────────────────────────┘
一帧超时 → 下一帧 dt 变大 → 模拟可能失真 / 更慢 → 恶性循环`

// 16 篇地图示意
const mapDiagram = `游戏设计模式（16 篇）
│
├── A. 架构与组织（骨架）
│   ├─ 1. 游戏循环与 Update 模式
│   ├─ 2. 组件模式与 ECS
│   ├─ 3. 状态模式与分层状态机
│   └─ 4. 服务定位器与依赖注入
│
├── B. 解耦与通信（连接）
│   ├─ 1. 观察者模式与信号系统
│   ├─ 2. 事件队列与事件总线
│   ├─ 3. 命令模式与撤销/重放
│   └─ 4. 中介者与黑板模式
│
├── C. 玩法与内容（配置）
│   ├─ 1. 工厂模式与对象创建
│   ├─ 2. 策略模式与技能切换
│   ├─ 3. 行为树与 AI 决策
│   └─ 4. 类型对象与数据驱动
│
└── D. 优化与数据（成本）
    ├─ 1. 对象池
    ├─ 2. 空间分割与碰撞查询
    ├─ 3. 脏标记与增量更新
    └─ 4. 数据局部性与 SoA`

// 示例 1：策略模式隔离伤害公式变化点
const strategyExample = `using System;
using System.Collections.Generic;

// 变化点：伤害计算公式会随武器 / 流派 / 平衡补丁不断变化
public interface IDamageStrategy
{
    int Calculate(int baseDamage, int armor);
}

public class PhysicalDamage : IDamageStrategy
{
    public int Calculate(int baseDamage, int armor)
        => Math.Max(1, baseDamage - armor);          // 物理：直接扣护甲
}

public class MagicDamage : IDamageStrategy
{
    public int Calculate(int baseDamage, int armor)
        => Math.Max(1, baseDamage - armor / 2);      // 法术：无视一半护甲
}

public class Weapon
{
    private readonly IDamageStrategy _strategy;

    public string Name { get; }
    public int BaseDamage { get; }

    public Weapon(string name, int baseDamage, IDamageStrategy strategy)
    {
        Name = name;
        BaseDamage = baseDamage;
        _strategy = strategy;
    }

    public int Hit(int armor) => _strategy.Calculate(BaseDamage, armor);
}

public static class Program
{
    public static void Main()
    {
        var weapons = new List<Weapon>
        {
            new Weapon("铁剑", 20, new PhysicalDamage()),
            new Weapon("火球杖", 18, new MagicDamage()),
        };

        foreach (var w in weapons)
        {
            // 战斗流程只依赖接口，不关心具体公式
            Console.WriteLine($"{w.Name} 打 10 护甲: {w.Hit(10)} 伤害");
        }
    }
}`

const strategyOutput = `$ dotnet run
铁剑 打 10 护甲: 10 伤害
火球杖 打 10 护甲: 13 伤害`

// Godot C# 信号：Player 发信号
const signalPlayerCode = `using Godot;

// 挂在 Player（CharacterBody2D）上：只负责维护血量并广播变化
public partial class Player : CharacterBody2D
{
    // 委托名以 EventHandler 结尾，注册出的信号名是 "HealthChanged"
    [Signal]
    public delegate void HealthChangedEventHandler(int currentHealth, int maxHealth);

    [Export] public int MaxHealth { get; set; } = 100;

    private int _health;

    public override void _Ready()
    {
        _health = MaxHealth;
        EmitSignal(SignalName.HealthChanged, _health, MaxHealth);
    }

    public void TakeDamage(int amount)
    {
        if (_health <= 0)
            return;

        _health = Mathf.Max(0, _health - amount);
        GD.Print($"[Player] 受到 {amount} 伤害，剩余 {_health}");
        EmitSignal(SignalName.HealthChanged, _health, MaxHealth);
    }
}`

// Godot C# 信号：HUD 订阅
const signalHudCode = `using Godot;

// 挂在 HUD/HealthHud（Control）上：只关心如何显示，不负责修改血量
public partial class HealthHud : Control
{
    private ProgressBar _bar = null!;
    private Label _label = null!;

    public override void _Ready()
    {
        _bar = GetNode<ProgressBar>("Bar");
        _label = GetNode<Label>("Label");

        // 路径 ../Player 指向 Main/Player；拿到强类型节点后直接订阅 C# 事件
        var player = GetNode<Player>("../Player");
        player.HealthChanged += OnHealthChanged;

        // 主动渲染一次初始状态（不依赖信号发射顺序）
        OnHealthChanged(player.MaxHealth, player.MaxHealth);
    }

    private void OnHealthChanged(int current, int max)
    {
        _bar.MaxValue = max;
        _bar.Value = current;
        _label.Text = $"HP {current}/{max}";
        GD.Print($"[HUD] 刷新血条: {_label.Text}");
    }
}`

const signalOutput = `[HUD] 刷新血条: HP 100/100
[Player] 受到 30 伤害，剩余 70
[HUD] 刷新血条: HP 70/100
[Player] 受到 50 伤害，剩余 20
[HUD] 刷新血条: HP 20/100`

// Godot C# Resource：类型对象 / 数据驱动
const resourceEnemyCode = `using Godot;

// ① 数据定义：可在编辑器里右键 New Resource 创建 slime.tres / goblin.tres
[GlobalClass]
public partial class EnemyStats : Resource
{
    [Export] public string DisplayName { get; set; } = "史莱姆";
    [Export] public int MaxHp { get; set; } = 30;
    [Export] public float MoveSpeed { get; set; } = 80f;
    [Export] public float AttackCooldown { get; set; } = 1.5f;
}

// ② 行为实现：所有敌人共用这一个脚本，差异全部来自 Stats 资源
public partial class Enemy : Node2D
{
    [Export] public EnemyStats Stats { get; set; } = null!;

    private int _hp;
    private float _cooldown;

    public override void _Ready()
    {
        if (Stats == null)
        {
            GD.PushError("Enemy 没有在 Inspector 里配置 Stats 资源");
            return;
        }
        _hp = Stats.MaxHp;
        GD.Print($"{Stats.DisplayName} 登场 HP={_hp} 速度={Stats.MoveSpeed}");
    }

    public override void _PhysicsProcess(double delta)
    {
        if (_cooldown > 0f)
            _cooldown -= (float)delta;

        Position += Vector2.Right * Stats.MoveSpeed * (float)delta;
    }

    public bool TryAttack()
    {
        if (_cooldown > 0f)
            return false;

        _cooldown = Stats.AttackCooldown;
        GD.Print($"{Stats.DisplayName} 发起攻击，进入 {Stats.AttackCooldown}s 冷却");
        return true;
    }
}`

// 选型决策树
const decisionTree = `遇到一个"代码难改 / 难扩展 / 卡"的问题
│
├─ ① 和"每帧怎么推进"有关吗？
│   ├─ 是 → 游戏循环 / Update Method / 固定时间步  [arch-1]
│   └─ 否 ↓
│
├─ ② 和"对象种类/能力越来越多"有关吗？
│   ├─ 是 → 只是数值/配置不同？ → 类型对象（Resource） [gameplay-4]
│   │        需要自由拼装能力？ → 组件模式 / ECS      [arch-2]
│   │        需要在运行时切换行为？→ 策略 / 状态机      [gameplay-2 / arch-3]
│   └─ 否 ↓
│
├─ ③ 和"模块之间互相调用/不知道谁关心事件"有关吗？
│   ├─ 是 → 一对多通知？       → 信号 / 观察者        [decouple-1]
│   │        同步调用链太长？   → 事件队列 / 事件总线  [decouple-2]
│   │        要把动作存起来？   → 命令模式            [decouple-3]
│   │        多方互相依赖？     → 中介者 / 黑板        [decouple-4]
│   └─ 否 ↓
│
├─ ④ 和"AI 决策逻辑太复杂"有关吗？
│   ├─ 是 → 状态少 → 状态机；需要条件回退/组合 → 行为树 [gameplay-3]
│   └─ 否 ↓
│
├─ ⑤ 和"服务获取/全局依赖"有关吗？
│   ├─ 是 → 服务定位 / 依赖注入，谨慎用 Autoload [arch-4]
│   └─ 否 ↓
│
└─ ⑥ 和"性能/内存"有关吗？
    ├─ 频繁创建销毁短命对象 → 对象池            [opt-1]
    ├─ 大量对象两两查询     → 空间分割          [opt-2]
    ├─ 数据没变却一直重算   → 脏标记            [opt-3]
    └─ 遍历慢 / 缓存不友好  → 数据局部性 / SoA  [opt-4]
         ↑ 先 profile 再动手！`
</script>

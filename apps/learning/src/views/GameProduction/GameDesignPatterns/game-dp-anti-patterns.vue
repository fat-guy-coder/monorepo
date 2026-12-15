<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">反模式与实战选型</h1>
          <p class="text-sm text-slate-500 mt-1">认识游戏开发最常见的 9 种反模式，用「症状 → 模式」决策树选型，并在 2D 动作游戏里把模式组合起来</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 实战选型</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 反模式的本质 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          反模式的本质：模式救不了坏结构
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前 17 篇讲「怎么做更好」，最后一篇反过来：先认清<strong>哪些写法会把项目拖进泥潭</strong>，再谈模式怎么选、怎么组合、怎么安全重构。
          <strong>反模式（Anti-Pattern）</strong>是那些「短期省事、长期每加一个需求就更难改更卡」的惯用解法——它们常常穿着「最佳实践」的外衣出现。
        </p>
        <div class="mb-4">
          <Code language="text" :code="antipatternLoop" title="🧭 反模式的恶性循环" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">识别反模式只需问三个问题：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>变化恐惧症</strong>：改一个小需求要动 5 个文件、读懂 800 行类，还不敢改——职责没切开。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>追踪恐惧症</strong>：不知道谁调用了谁、一个事件会触发什么——耦合太隐蔽。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>性能无感症</strong>：没有 profile 数据就凭感觉加缓存、加池、加并发——在过早优化。</span> </li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            上帝类 ≈ 一个 2000 行的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">service.go</code> 同时管订单、库存、支付、短信；单例滥用 ≈ 到处是包级全局变量 <code class="bg-teal-100 px-1 rounded text-xs font-mono">var DB *sql.DB</code>，测试换不了实现、并发还会数据竞争；
            事件总线滥用 ≈ 所有业务都发到同一个进程内 <code class="bg-teal-100 px-1 rounded text-xs font-mono">EventBus</code>，调用链从静态代码变成运行时黑盒。正解同样是小接口 + 显式依赖 + 局部通信优先。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            反模式像餐馆的「万能大厨」：一人同时切菜、炒菜、收银、接外卖、修水管。刚开业省人工、上菜快；客流一大他请假一天全店停摆，新帮厨也插不上手。设计模式不是给他配头衔，而是把<strong>灶台、收银台、水管各自拆开</strong>。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>反对的是「反模式」不是「简单代码」。100 行但职责清晰、可读可测的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Player.cs</code> 是好代码；强行拆成 10 个接口 5 层抽象，是另一种反模式（过度设计）。<strong>简单不等于简陋，抽象不等于专业。</strong></p>
        </aside>
      </section>

      <!-- 2. 九大高频反模式 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          游戏开发九大高频反模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">先在表里对号入座，再看后面的重构示例。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">长期后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对症模式</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">1. 上帝类 / 万能 Manager</td><td class="px-4 py-2 border border-slate-200">几千行 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GameManager</code> 管输入、战斗、UI、音频、存档</td><td class="px-4 py-2 border border-slate-200">合并冲突、改一处崩三处</td><td class="px-4 py-2 border border-slate-200">组件、观察者、事件队列、职责拆分</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2. 继承爆炸</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FlyingRangedBossEnemy</code> 式组合类名</td><td class="px-4 py-2 border border-slate-200">改基类影响全部子类；能力组合要写 N 个子类</td><td class="px-4 py-2 border border-slate-200">组件 / ECS、策略、类型对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">3. 单例滥用 / 全局状态</td><td class="px-4 py-2 border border-slate-200">到处 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GameManager.Instance.Score</code>、Autoload 变垃圾桶</td><td class="px-4 py-2 border border-slate-200">隐式依赖、初始化顺序玄学、无法测试</td><td class="px-4 py-2 border border-slate-200">依赖注入 / 服务定位、显式参数、信号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">4. 过早优化</td><td class="px-4 py-2 border border-slate-200">没 profile 就上对象池、空间分割、手写 SoA</td><td class="px-4 py-2 border border-slate-200">复杂度暴涨、真瓶颈没解决、bug 变多</td><td class="px-4 py-2 border border-slate-200">先测量再优化（池、脏标记、空间分割）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">5. 字符串魔法值</td><td class="px-4 py-2 border border-slate-200">道具 <code class="bg-slate-100 px-1 rounded text-xs font-mono">"sword_01"</code>、事件 <code class="bg-slate-100 px-1 rounded text-xs font-mono">"enemy_die"</code>、数值 12.5 散落各处</td><td class="px-4 py-2 border border-slate-200">拼错运行时才炸、数值改不全、靠全局搜索重构</td><td class="px-4 py-2 border border-slate-200">常量 / 枚举 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">StringName</code>、类型对象、数据驱动</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">6. 事件总线滥用</td><td class="px-4 py-2 border border-slate-200">什么通信都发事件，不知道谁处理、顺序靠猜</td><td class="px-4 py-2 border border-slate-200">隐式耦合、回调地狱、监听泄漏</td><td class="px-4 py-2 border border-slate-200">直接调用优先；观察者 / 事件队列 / 中介者</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">7. 每帧 GetNode / new / LINQ 分配</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">new List</code>、LINQ、<code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.Load</code></td><td class="px-4 py-2 border border-slate-200">帧时间抖动、GC 尖刺、对象一多就掉帧</td><td class="px-4 py-2 border border-slate-200">缓存引用、对象池、预加载、脏标记</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">8. SDK 式过度架构</td><td class="px-4 py-2 border border-slate-200">3 人小团队先写插件系统、事件总线、ECS 框架</td><td class="px-4 py-2 border border-slate-200">玩法没做出来，先维护自己的「引擎」</td><td class="px-4 py-2 border border-slate-200">三次法则、先硬编码再抽象、按需引入</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">9. 复制粘贴数值公式</td><td class="px-4 py-2 border border-slate-200">暴击公式在 7 个脚本各写一遍、速度血量散落各处</td><td class="px-4 py-2 border border-slate-200">改平衡改 7 处、漏一处数值不一致</td><td class="px-4 py-2 border border-slate-200">策略、数据驱动 Resource、配置表</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>万能 Manager 的变体</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameManager</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WorldSystem</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CoreService</code>……改名字不改变它是上帝类。判断标准：<strong>它能描述的业务职责超过一句话，就太大了</strong>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>单例滥用</strong>：单例本身不是罪，<strong>把可变业务状态塞进全局单例才是</strong>。Autoload 适合音频总线、场景切换、时间控制；血量、敌列表、关卡进度应留在场景节点，通过显式接口传递。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>事件总线滥用</strong>：它把「谁调用谁」从代码里抹掉，调试时变成「这个伤害是谁发的？」。规则：发送方知道接收方 → 直接调用；一对多广播 → 信号；需排队延后 → 事件队列；跨模块乱炖 → 先考虑中介者。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每帧分配</strong>：C# 在 Godot 里跑在托管堆，每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List</code> 或 LINQ 闭包，60 帧就是每秒 60 次小分配；同屏对象一多，GC 尖刺足以吃掉 16.6ms 整帧预算。最廉价的优化往往是<strong>别在循环里分配</strong>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>SDK 式过度架构</strong>：为「将来有 100 种武器」先写注册表、脚本虚拟机，结果武器只有 3 把、框架 3000 行。先写出第 3 把武器，重复足够明显再抽象。</span> </li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：反模式会「换皮」复发</strong><br/>
            把上帝类拆成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InputManager</code> + <code class="bg-amber-100 px-1 rounded text-xs font-mono">CombatManager</code> + <code class="bg-amber-100 px-1 rounded text-xs font-mono">UIManager</code>，但三者仍互相直接持有引用、共享同一坨全局状态，本质还是上帝类换马甲。
            另一种换皮是<strong>为模式而模式</strong>：每个动作都发事件、每个类都套接口，改个数值追 6 个文件。模式是<strong>消除痛点的手段</strong>，不是打卡清单。
          </p>
        </aside>
      </section>

      <!-- 3. 重构示例 1：上帝类 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          实战示例 1：上帝类 Manager → 职责拆分与组合根
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameManager</code> 是典型早期产物：输入、移动、追敌、碰撞、扣血、加分、刷 UI、播音效全塞在一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里。它能跑，但每加一个 UI 或音效都要继续改它。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godBeforeCode" title="❌ 重构前：GameManager.cs（上帝类）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          拆解思路是「<strong>按变化原因分家</strong>」：血量与扣血规则 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Health</code> 组件；输入与移动 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerController</code>；关心血量变化的人（UI、成就、音效）各自订阅信号；场景根节点只做<strong>组合根（Composition Root）</strong>，把组件接起来。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godHealthCode" title="✅ 重构后：Health.cs（可复用组件）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="godSceneCode" title="✅ 重构后：GameScene.cs（组合根）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="godOutput" title="📟 Output" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现在新增「受击音效」或「成就系统」，不用改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Health</code>——新写一个节点订阅 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Damaged</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Died</code> 即可；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Health</code> 也能直接挂到 Boss、木箱、护盾上复用。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            God Component 拆成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useHealth()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">useInput()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">ScoreHud.vue</code> 等 composable + 展示组件；组合根就像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">App.vue</code> 只负责把组件挂起来，本身不写业务逻辑。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别为了拆而拆</strong><br/>
            如果项目只有「玩家一条血条、没有敌人道具」，60 行的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GameManager</code> 完全可以接受。触发信号是：<strong>同一文件里出现两个以上不相关的「为什么改它」</strong>，或测试时无法单独验证某个行为。
            拆分后组件之间也<strong>别互相直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode</code></strong>，否则只是把耦合搬到了场景路径里。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>组合根是整个游戏唯一知道「谁连着谁」的地方：它负责取节点、连信号、注入导出依赖；组件本身只暴露能力与信号，不回头找场景里的其他节点。</p>
        </aside>
      </section>

      <!-- 4. 重构示例 2：每帧分配 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战示例 2：每帧 GetNode / new / LINQ 分配 → 缓存 + 对象池
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 游戏的<strong>帧时间尖刺</strong>往往不是「算得太多」，而是「<strong>每帧在堆上造垃圾</strong>」。下面这段子弹发射器把四个坏习惯凑齐了：每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 字符串查找、每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren</code> + LINQ、每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code>、每次射击 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="allocBeforeCode" title="❌ 重构前：BulletSpawner.cs（每帧分配）" />
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed">按成本从低到高分三层重构：</p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>缓存引用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode</code> 一次存字段；场景用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] PackedScene</code> 在 Inspector 拖好，热路径不碰 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>去掉每帧分配</strong>：维护自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;Bullet&gt;</code> 活跃表，不用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren()</code> + LINQ；UI 文本只在数量变化时更新。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>对象池</strong>：启动时预创建固定数量子弹，射击复用、超时回收，战斗中几乎零分配。</span> </li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="allocSpawnerCode" title="✅ 重构后：BulletSpawner.cs（缓存 + 池 + 脏检查）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="allocBulletCode" title="✅ 配套：Bullet.cs（回收时重置状态）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="allocOutput" title="📟 帧时间与 GC 对比（示意）" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：对象池不是越早越好，回收必须重置</strong><br/>
            同屏只有 5 颗子弹时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">Instantiate</code> 只要几微秒，池化反而添乱。池适合<strong>高频生灭、状态简单、可重置</strong>的对象（子弹、粒子、飘字、命中特效）。
            回收时务必彻底覆盖速度、生命周期、回调、可见性、物理处理开关，否则「上一个敌人的追踪子弹」会带着旧目标复活，这种 bug 极难查。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Godot 里先看 <strong>Monitor 面板</strong>（帧时间、对象数、静态内存）和 <strong>Profiler</strong>（脚本热点）。
            确认瓶颈是 CPU 逻辑、GC、渲染还是物理后再动手；很多项目只做「缓存 GetNode + 去 LINQ」就解决了 80% 问题，根本不需要池。</p>
        </aside>
      </section>

      <!-- 5. 重构示例 3：魔法值与事件总线滥用 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战示例 3：字符串魔法值 + 事件总线滥用 → 类型化事件 + 数据驱动
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这两个反模式经常同时出现：全局 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventBus</code> 用字符串事件名、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">object[]</code> 打包参数，数值写死在订阅方。看着解耦，实际拼错不报错、改参数静默出错、谁发谁收看不出、数值改一处漏三处。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="magicBeforeCode" title="❌ 重构前：字符串事件 + 魔法数值" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          重构三步：<strong>事件结构体化</strong>（编译期检查类型与字段）、<strong>数值资源化</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass] Resource</code> 在 Inspector 配，策划不用改代码）、<strong>订阅生命周期显式化</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 订阅、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 退订）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="eventBusCode" title="✅ 重构后：EventBus.cs + GameEvents.cs（类型化事件）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="statsCode" title="✅ 重构后：EnemyStats.cs（数据驱动）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="enemyHudCode" title="✅ 重构后：Enemy.cs + Hud.cs（发送方 / 接收方）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="magicOutput" title="📟 Output" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现在事件名、参数顺序、字段名写错都会<strong>编译期报错</strong>；敌人血量、速度、分值都在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyStats.tres</code> 里配；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hud</code> 不再主动找 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player</code> 调方法，而是被动接收关心的事件。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：事件总线滥用的四个信号</strong><br/>
            1. <strong>一对一也发总线</strong>：同场景的玩家和 HUD 直接信号连接比全局总线好追踪。<br/>
            2. <strong>顺序成隐式契约</strong>：A 必须在 B 前执行却依赖订阅顺序——需要顺序就用显式事件队列分批处理。<br/>
            3. <strong>订阅从不退订</strong>：静态总线上残留已释放节点的回调 → 报错或泄漏，务必在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_ExitTree</code> 里退订。<br/>
            4. <strong>用事件改状态</strong>：事件只描述「已发生的事实」（<code class="bg-amber-100 px-1 rounded text-xs font-mono">EnemyDiedEvent</code>），不要变成「请做某事」的远程命令大杂烩——那该用命令模式或直接调用。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            字符串事件 ≈ Go 里到处 <code class="bg-teal-100 px-1 rounded text-xs font-mono">bus.Publish("order.paid", map[string]any{...})</code>，key 写错运行时才发现；类型化事件 ≈ 为每种事件定义带字段的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">struct</code>。数据驱动 Resource ≈ 把硬编码挪到 YAML / DB 表，改平衡发配置不发版。<code class="bg-teal-100 px-1 rounded text-xs font-mono">_ExitTree</code> 退订 ≈ 关闭 channel、取消注册监听，防止 goroutine 泄漏。
          </p>
        </aside>
      </section>

      <!-- 6. 模式选型决策树 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          模式选型决策树：从症状出发，而不是从模式出发
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          常见错误是「先翻目录找模式，再硬套问题」。正确顺序相反：先说清<strong>症状</strong>——要扩展行为、要解耦通信、要管理大量同类对象、要理顺复杂状态，还是要解决性能瓶颈？症状决定候选模式。
        </p>
        <div class="mb-4">
          <Code language="text" :code="decisionTree" title="🧭 症状 → 模式 决策树" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">慎用 / 何时别用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><strong>扩展行为</strong>：加一种武器/技能就改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">switch</code></td><td class="px-4 py-2 border border-slate-200">策略（算法）、组件（能力）、类型对象（只差数据）</td><td class="px-4 py-2 border border-slate-200">只有 1~2 个变体直接写分支，别为每个 if 造接口</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><strong>解耦通信</strong>：A 改一下，B/C/D 跟着改</td><td class="px-4 py-2 border border-slate-200">观察者 / Godot 信号（一对多）、中介者（多方）、事件队列（延后结算）</td><td class="px-4 py-2 border border-slate-200">一对一直接调用；需要严格顺序别用无序广播</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><strong>大量同类对象</strong>：成百上千子弹/敌人/粒子频繁生灭</td><td class="px-4 py-2 border border-slate-200">对象池、空间分割（邻近查询）、ECS（数据局部性）</td><td class="px-4 py-2 border border-slate-200">对象少、寿命长别池化；上 ECS 前先确认性能确有瓶颈</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><strong>复杂状态</strong>：一堆 <code class="bg-slate-100 px-1 rounded text-xs font-mono">isJumping/isStunned/isDead</code> 互相打架</td><td class="px-4 py-2 border border-slate-200">有限/分层状态机、命令模式（输入队列/回放）、行为树（AI）</td><td class="px-4 py-2 border border-slate-200">状态 2~3 个且转换极少时 enum + switch 足够</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><strong>性能瓶颈</strong>：profiler 显示 GC 尖刺 / O(n²) / 重复计算</td><td class="px-4 py-2 border border-slate-200">对象池（分配）、空间分割（查询）、脏标记（重算）、数据局部性 / 数据驱动</td><td class="px-4 py-2 border border-slate-200">没 profile 前别动；先算法后架构，先缓存引用后池化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><strong>全局依赖混乱</strong>：到处 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode("/root/...")</code>、测试换不了实现</td><td class="px-4 py-2 border border-slate-200">依赖注入 / 服务定位、工厂 / 原型（统一创建入口）</td><td class="px-4 py-2 border border-slate-200">服务定位器本身会变隐蔽全局状态，优先导出字段/构造注入</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><strong>撤销 / 回放 / 输入缓冲</strong>：技能排队、编辑器撤销、录像</td><td class="px-4 py-2 border border-slate-200">命令模式 + 备忘录（存档/撤销快照）</td><td class="px-4 py-2 border border-slate-200">没有撤销/回放需求的普通按钮别包命令对象</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：选型的「最小充分原则」</strong><br/>
            在能解决当前症状的模式里，<strong>选改动最小、概念最少的</strong>。敌人有不同攻击方式先试策略；还会飞、回血、分裂再考虑组件；同屏 3000 敌人且 profiler 显示更新是热点才考虑 ECS。一个模式如果让 3 个月后的自己看不懂，它就不是好选型。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            和前端选状态管理一样：页面局部状态用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref</code> 就够，跨组件共享才上 Pinia；不是一上来把所有数据塞进全局 store。模式选型也是从「痛在哪」倒推，而不是从「我会什么」正推。</p>
        </aside>
      </section>

      <!-- 7. 模式组合实战 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          模式组合实战：一个 2D 动作游戏的五种模式协作
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实项目不会「一个模块一种模式」，而是<strong>多个小模式各管一段、边界清晰</strong>。以 2D 动作游戏的普通挥砍为例：对象池、组件、事件总线、脏标记、数据驱动各司其职，下面也标出每一环「何时别用」。
        </p>
        <div class="mb-4">
          <Code language="text" :code="comboFlow" title="🧭 一次挥砍的数据流" :hiddenToolbar="true" />
        </div>
        <ol class="space-y-2 mb-4 text-sm">
          <li class="text-slate-600"><strong>1. 数据驱动</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeaponData</code>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code>）保存伤害、冷却、范围、击退；换武器只换资源。</li>
          <li class="text-slate-600"><strong>2. 组件</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AttackController</code> 只管输入与冷却，不直接改敌人血量，不碰 UI。</li>
          <li class="text-slate-600"><strong>3. 对象池</strong>：命中特效 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HitFx</code> 高频生灭，由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HitFxPool</code> 预创建复用；池空直接丢弃。</li>
          <li class="text-slate-600"><strong>4. 事件总线</strong>：攻击只发布 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HitEvent</code>；伤害数字、音效、连击、HUD 各自订阅，互不知情。</li>
          <li class="text-slate-600"><strong>5. 脏标记</strong>：HUD 收到事件只累加数据并置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_dirty = true</code>，真正改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Label.Text</code> 每帧最多一次。</li>
        </ol>
        <div class="mb-4">
          <Code language="csharp" :code="comboPoolCode" title="HitFxPool.cs + HitFx.cs（对象池）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="comboAttackCode" title="AttackController.cs（组件 + 数据驱动 + 事件发布）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="comboHudCode" title="DamageHud.cs（订阅事件 + 脏标记）" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">环节</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合用的信号</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用 / 替代方案</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象池</td><td class="px-4 py-2 border border-slate-200">高频生灭、状态简单可重置的子弹/特效/飘字</td><td class="px-4 py-2 border border-slate-200">对象少或状态复杂难重置 → 直接 Instantiate / QueueFree</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组件</td><td class="px-4 py-2 border border-slate-200">能力自由拼装、多实体复用同一段逻辑</td><td class="px-4 py-2 border border-slate-200">只有一种实体、逻辑不到 50 行 → 单类更直观；组件多到几百个考虑 ECS</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件总线</td><td class="px-4 py-2 border border-slate-200">一对多通知、发送方不该认识接收方</td><td class="px-4 py-2 border border-slate-200">一对一要返回值/顺序 → 信号或直接调用；结算顺序敏感 → 事件队列</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">脏标记</td><td class="px-4 py-2 border border-slate-200">数据变化慢于渲染、重算/刷新开销大（UI 文本、寻路、网格）</td><td class="px-4 py-2 border border-slate-200">数据每帧必变（位置、动画）→ 直接更新；忘置 dirty 会导致 UI 不刷新</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据驱动</td><td class="px-4 py-2 border border-slate-200">数值/内容频繁调整、策划自助、同逻辑多套配置</td><td class="px-4 py-2 border border-slate-200">只有一套固定数值或规则无法参数化 → 先硬编码，出现第 2~3 套再抽 Resource</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            这五种模式像餐厅协作：<strong>菜单</strong>（数据驱动）写清配料；<strong>厨师</strong>（组件）按菜单做菜不管客人坐哪；<strong>餐盘</strong>（对象池）循环使用；<strong>传菜铃</strong>（事件总线）通知各岗位；<strong>出餐台小黑板</strong>（脏标记）只有新菜出来才改一次字。各做一件事，忙起来才不互相踩脚。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：组合模式的边界要「窄而明确」</strong><br/>
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">AttackController</code> 只发事件不关心谁听；<code class="bg-emerald-100 px-1 rounded text-xs font-mono">DamageHud</code> 只订阅不去找玩家节点；<code class="bg-emerald-100 px-1 rounded text-xs font-mono">HitFxPool</code> 只管生命周期不碰伤害计算。若出现「A 要改 B 的内部字段」「C 要等 D 执行完才能跑」，说明边界画错了——先调整数据流，而不是继续加模式。</p>
        </aside>
      </section>

      <!-- 8. 重构步骤 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          重构步骤：小步走，先测后优
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          反模式不可怕，怕的是「憋大招一次重写」。重构的核心是<strong>每一步都保持可运行</strong>，让行为变化可验证、性能变化可量化。
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>固定基线</strong>：记录当前行为（录屏、关键日志、固定随机种子的输出）和性能数据（帧时间、GC、对象数）。没有基线无法判断改好还是改坏。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>先建安全网</strong>：核心逻辑（数值公式、伤害结算、状态转换）能写单元测试就写；场景至少准备可重复运行的测试场景。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>一次只处理一个痛点</strong>：先解决每帧 GetNode，别同时拆上帝类又引入 ECS。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>从叶子依赖开始改</strong>：先抽不依赖别人的小类（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Health</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyStats</code>），再改中层，最后改组合根。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600"><strong>小步提交，每步可运行</strong>：一个提交只做一次等价替换，每步 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet build</code> 并跑一遍场景。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span> <span class="text-slate-600"><strong>性能改动先量后做</strong>：改前跑基准，改后跑基准，用数字说话；不要在同一提交里既重构结构又顺手优化。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">7</span> <span class="text-slate-600"><strong>对照验收</strong>：行为与基线一致（除预期性能提升）；新需求可以只加新文件而不改老文件。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">8</span> <span class="text-slate-600"><strong>清理与文档化</strong>：删旧路径、临时开关、重复公式；PR 描述写明「为什么引入这个模式 / 何时考虑移除」。</span> </li>
        </ol>
        <div class="mb-4">
          <Code language="bash" :code="refactorCommands" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="baselineBenchCode" title="SpawnBench.cs（最小性能基线）" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">第一步小动作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">目标模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">验收标准</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">上帝类 Manager</td><td class="px-4 py-2 border border-slate-200">先把「血量/分数」搬成独立类</td><td class="px-4 py-2 border border-slate-200">组件 + 信号 + 组合根</td><td class="px-4 py-2 border border-slate-200">新增 UI 不改血量类；Manager 行数显著下降</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">继承爆炸</td><td class="px-4 py-2 border border-slate-200">把「会飞」抽成可挂载节点/类</td><td class="px-4 py-2 border border-slate-200">组件 / 策略</td><td class="px-4 py-2 border border-slate-200">新敌人靠组合而非加继承层级</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">单例滥用</td><td class="px-4 py-2 border border-slate-200">最常访问的字段改成导出属性/参数</td><td class="px-4 py-2 border border-slate-200">依赖注入 / 服务定位</td><td class="px-4 py-2 border border-slate-200">测试能替换实现；全局变量减少</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">过早优化</td><td class="px-4 py-2 border border-slate-200">先跑 profiler 记热点与基线</td><td class="px-4 py-2 border border-slate-200">按数据选池 / 脏标记 / 空间分割</td><td class="px-4 py-2 border border-slate-200">帧时间/GC 可测改善且无新 bug</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">字符串魔法值</td><td class="px-4 py-2 border border-slate-200">事件名换成常量或结构体</td><td class="px-4 py-2 border border-slate-200">枚举 / 类型化事件 / Resource</td><td class="px-4 py-2 border border-slate-200">拼错编译期报错；数值集中可改</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">事件总线滥用</td><td class="px-4 py-2 border border-slate-200">一对一通信改回直接信号/调用</td><td class="px-4 py-2 border border-slate-200">最小化事件面 + 显式退订</td><td class="px-4 py-2 border border-slate-200">关键事件流可追踪；无泄漏警告</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">每帧分配</td><td class="px-4 py-2 border border-slate-200">缓存 GetNode、删热路径 LINQ</td><td class="px-4 py-2 border border-slate-200">缓存 + 对象池 + 脏检查</td><td class="px-4 py-2 border border-slate-200">profiler 中 GC 分配与尖刺下降</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">SDK 式过度架构</td><td class="px-4 py-2 border border-slate-200">删没人用的抽象层，留最小实现</td><td class="px-4 py-2 border border-slate-200">三次法则、按需抽象</td><td class="px-4 py-2 border border-slate-200">新增同类功能所需文件数不增加</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">复制粘贴数值公式</td><td class="px-4 py-2 border border-slate-200">找出重复公式合并为一处</td><td class="px-4 py-2 border border-slate-200">策略 + 数据驱动</td><td class="px-4 py-2 border border-slate-200">全项目只留一处公式，改平衡只改配置</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：重构不是改需求的好时机</strong><br/>
            别把「重构伤害系统」和「加强 3 个新技能」塞进同一提交——出问题时你分不清是重构破坏行为还是新需求有 bug。先做<strong>行为等价的纯重构</strong>并提交，再在新结构上加功能。Godot C# 改类名/移动文件后记得更新场景引用，一次别移动太多文件让 diff 无法审查。</p>
        </aside>
      </section>

      <!-- 9. 本模块回顾与查阅索引 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          本模块回顾：18 篇查阅索引
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          设计模式模块到这里完结。下面按问题领域列出全部篇目，点击标题即可跳转（自动打开标签页并展开菜单）。遇到具体问题按症状查表即可，不必从头读。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分组</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">篇目</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心内容 / 何时查</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 text-xs">入口</td><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-overview'" text="总览：游戏设计模式地图与选型" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">模块地图、与 GoF 关系、Godot 原生支持、学习路线</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 text-xs" rowspan="4">A 架构</td><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-arch-1-game-loop'" text="游戏循环与 Update 模式" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">固定时间步、delta、<code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>——帧率不一致、穿墙、暂停/时间缩放</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-arch-2-component-ecs'" text="组件模式与 ECS" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">组合代替继承、能力拼装、数据局部性——继承树过深、同屏实体多</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-arch-3-state'" text="状态模式" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">FSM、状态对象、分层状态机——布尔标志地狱、状态切换漏清理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-arch-4-command'" text="命令模式" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">动作对象化、输入缓冲、撤销/回放——技能队列、连招、录像</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 text-xs" rowspan="4">B 解耦</td><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-decouple-1-observer'" text="观察者与 Godot 信号" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">一对多通知、<code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code> 委托、订阅退订——UI/成就/音效监听事件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-decouple-2-event-queue'" text="事件队列与事件总线" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">切断同步调用链、延后统一结算——伤害/死亡/掉落连锁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-decouple-3-di-locator'" text="依赖注入与服务定位" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">显式依赖、服务容器、Autoload 取舍——到处 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode("/root/...")</code>、测试替换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-decouple-4-sandbox-typeobject'" text="沙盒与类型对象" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">用数据定义实体种类、沙盒式内容扩展——怪物/道具只差数据</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 text-xs" rowspan="4">C 玩法</td><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-gameplay-1-factory-prototype'" text="工厂与原型" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">按 id/配置创建、注册表、原型克隆——掉落表、刷怪、技能创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-gameplay-2-object-pool'" text="对象池" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">预创建复用、回收重置、池耗尽策略——高频生灭导致 GC 尖刺</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-gameplay-3-strategy-balance'" text="策略与数值平衡" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">可插拔算法、伤害公式抽象、平衡配置——公式散落多处</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-gameplay-4-behavior-tree'" text="行为树" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">选择/序列/装饰节点、条件抽象——AI 决策 if-else 爆炸</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 text-xs" rowspan="4">D 优化</td><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-opt-1-dirty-flag'" text="脏标记" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">变更标记、延迟重算、批量刷新——数据没变却每帧重算/重刷文本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-opt-2-spatial-partition'" text="空间分割" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">网格、四叉树、邻近查询——大量对象两两距离判断 O(n²)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-opt-3-data-driven'" text="数据驱动" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">配置与逻辑分离、Resource 载体、缓存友好——内容频繁调整</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><Link :route="'game-dp-opt-4-save-memento'" text="备忘录与存档快照" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /></td><td class="px-4 py-2 border border-slate-200">状态快照、存档序列化、撤销/恢复——存档、检查点、回滚</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>刚接手项目</strong>：本篇第 2 节自检表 → 再进对应模式篇。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>做新玩法/新内容</strong>：<Link :route="'game-dp-arch-2-component-ecs'" text="组件与 ECS" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> → <Link :route="'game-dp-gameplay-3-strategy-balance'" text="策略与数值平衡" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> → <Link :route="'game-dp-opt-3-data-driven'" text="数据驱动" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>项目卡顿</strong>：先 profile → 按结论查 <Link :route="'game-dp-gameplay-2-object-pool'" text="对象池" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> / <Link :route="'game-dp-opt-1-dirty-flag'" text="脏标记" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> / <Link :route="'game-dp-opt-2-spatial-partition'" text="空间分割" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>模块耦合太乱</strong>：<Link :route="'game-dp-decouple-1-observer'" text="观察者与信号" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> → <Link :route="'game-dp-decouple-2-event-queue'" text="事件队列" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> → <Link :route="'game-dp-decouple-3-di-locator'" text="依赖注入与服务定位" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />。</span> </li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本模块篇目都可独立查阅，但所有模式最终服务于同一套判断：<strong>「这里的变化点值得隔离吗？隔离后的收益大于理解成本吗？」</strong>答不上来就先不引入模式。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误：选型、组合与重构阶段的坑
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么错</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">开局就上 ECS + 事件总线 + 插件系统</td><td class="px-4 py-2 border border-slate-200">玩法没验证，先背上框架维护成本</td><td class="px-4 py-2 border border-slate-200">原型期用最直白的节点 + 脚本；痛点出现再逐项抽象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">把所有通信都改成事件</td><td class="px-4 py-2 border border-slate-200">一对一也绕总线，调用链隐式化，调试困难</td><td class="px-4 py-2 border border-slate-200">直接调用优先；仅跨模块一对多广播才用事件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">对象池回收时不重置状态</td><td class="px-4 py-2 border border-slate-200">旧速度/旧回调/旧目标从池里「复活」</td><td class="px-4 py-2 border border-slate-200">Activate 覆盖全部可变字段；Deactivate 清引用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">脏标记只在构造时置 true</td><td class="px-4 py-2 border border-slate-200">数据变了 UI 不刷新，出现「数值对但显示旧」</td><td class="px-4 py-2 border border-slate-200">所有修改走 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetXxx()</code>，内部自动置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_dirty = true</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">数据驱动里写逻辑代码/表达式</td><td class="px-4 py-2 border border-slate-200">配置变成另一种编程语言，无法校验难调试</td><td class="px-4 py-2 border border-slate-200">数据只描述参数和枚举；行为差异交给策略/组件</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">把重构和优化混在一个提交</td><td class="px-4 py-2 border border-slate-200">回归时分不清结构问题还是优化引入的 bug</td><td class="px-4 py-2 border border-slate-200">先等价重构并验证，再单独优化并对比基准</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">照抄教程模式，不 profile 也不写测试</td><td class="px-4 py-2 border border-slate-200">优化了不痛的地方，还引入隐蔽回归</td><td class="px-4 py-2 border border-slate-200">先量症状、建安全网，再按第 6 节决策树选型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">上帝类改名 Manager/Service 但保留全部依赖</td><td class="px-4 py-2 border border-slate-200">换皮不换本质，耦合与冲突照旧</td><td class="px-4 py-2 border border-slate-200">按变化原因拆职责，组件间显式依赖或信号通信</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：模式引入后的「退出条件」也要想好</strong><br/>
            模式会过期：为 60 个敌人写的空间分割，新关卡只剩 3 个敌人时变成纯开销；为 20 种武器写的策略接口，最后只剩 2 种。给每个模式记下它解决的问题与数据门槛，条件不成立时敢于删掉——<strong>能删掉的设计才是好设计</strong>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>评审时问三个问题比争论风格有用：「这个改动想隔离什么变化？」「新增同类需求要改几个文件？」「怎么证明它没变慢或变坏？」作者能答出来，结构大概率健康。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>先认症状，再选模式</strong>：扩展行为、解耦通信、大量同类对象、复杂状态、性能瓶颈——症状决定候选，不从模式目录倒推。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>九大反模式记心里</strong>：上帝类、继承爆炸、单例滥用、过早优化、字符串魔法值、事件总线滥用、每帧分配、SDK 式过度架构、复制粘贴公式。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>模式要组合，边界要窄</strong>：对象池管生命周期、组件管能力、事件总线管通知、脏标记管渲染成本、数据驱动管内容——每环只管自己。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>重构小步走</strong>：固定基线 → 安全网 → 一次一个痛点 → 叶子先改 → 小提交 → 性能先量后做 → 验收 → 清理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>最小充分原则</strong>：能解决问题的最简单方案就是当前最佳方案；等重复出现、痛点明确再升级抽象，也敢于删除过期模式。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 先问引擎</strong>：节点树=组合、信号=观察者、Resource=类型对象、Autoload=服务、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>=Update——引擎已给的能力不必手写一套。</span> </li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：把本篇当作「体检表」而不是「教科书」</strong><br/>
            每完成一个里程碑（可玩 Demo、新增大系统、准备上线），花 15 分钟对照第 2 节九大反模式与第 10 节常见错误：有没有超过 500 行的类？有没有字符串事件？有没有每帧分配？有没有没 profile 就上的优化？<strong>定期体检比推倒重写便宜得多。</strong>
          </p>
        </aside>
        <p class="text-slate-600 mb-4 leading-relaxed">
          至此，「游戏设计模式」模块 18 篇全部完结。从游戏循环到反模式与实战选型，希望你带走的不是 18 个名词，而是一套<strong>看症状、选最小模式、小步重构、用数据验证</strong>的工作方法。下一站，我们进入游戏算法模块，继续为做出自己的游戏铺路。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-opt-4-save-memento'" text="← 上一节：备忘录与存档快照" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <span></span>
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "反模式的本质" },
  { id: "sec-2", name: "九大高频反模式" },
  { id: "sec-3", name: "示例1：上帝类拆分" },
  { id: "sec-4", name: "示例2：每帧分配与对象池" },
  { id: "sec-5", name: "示例3：魔法值与事件总线" },
  { id: "sec-6", name: "模式选型决策树" },
  { id: "sec-7", name: "模式组合实战" },
  { id: "sec-8", name: "重构步骤" },
  { id: "sec-9", name: "本模块查阅索引" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

// 反模式恶性循环
const antipatternLoop = `症状出现（改不动 / 卡 / 难查）
  → 用"最快能跑"的补丁止血（上帝类再加一个 if、再发一个字符串事件）
  → 耦合与职责继续膨胀
  → 下次修改成本更高、更不敢动 → 症状加重
  → 最终：重写 or 带着烂摊子上线`

// 示例 1：上帝类
const godBeforeCode = `using Godot;
using System.Collections.Generic;
// ❌ 反模式：万能 GameManager —— 输入、移动、战斗、计分、UI、音效全塞在一起
public partial class GameManager : Node
{
    public int Score = 0;
    public float PlayerSpeed = 300f;
    public int PlayerHp = 100;
    public Label ScoreLabel = null!;
    public AudioStreamPlayer Sfx = null!;
    public List<Node2D> Enemies = new();
    public override void _Process(double delta)
    {
        // 1) 读输入 + 移动玩家（直接按路径找节点）
        var player = GetNode<Node2D>("../Player");
        float dir = Input.GetAxis("ui_left", "ui_right");
        player.Position += new Vector2(dir * PlayerSpeed * (float)delta, 0);
        // 2) 敌人追踪 + 碰撞 + 扣血 + 加分 + 刷 UI + 播音效
        for (int i = Enemies.Count - 1; i >= 0; i--)
        {
            var enemy = Enemies[i];
            enemy.Position += player.Position.DirectionTo(enemy.Position) * 80f * (float)delta;
            if (enemy.Position.DistanceTo(player.Position) < 30f)
            {
                PlayerHp -= 10;
                Score += 5;
                ScoreLabel.Text = "HP " + PlayerHp + " / Score " + Score;
                Sfx.Play();
                enemy.QueueFree();
                Enemies.RemoveAt(i);
            }
        }
    }
}`

const godHealthCode = `using Godot;
// ✅ 职责单一：只负责「血量」，不关心分数 / UI / 音效
public partial class Health : Node
{
    [Signal] public delegate void DamagedEventHandler(int current, int amount);
    [Signal] public delegate void DiedEventHandler();
    [Export] public int MaxHp { get; set; } = 100;
    public int Current { get; private set; }
    public override void _Ready() => Current = MaxHp;
    public void TakeDamage(int amount)
    {
        if (Current <= 0) return;
        Current = Mathf.Max(0, Current - amount);
        EmitSignal(SignalName.Damaged, Current, amount);
        if (Current == 0) EmitSignal(SignalName.Died);
    }
}`

const godSceneCode = `using Godot;
// ✅ 组合根（Composition Root）：只负责把组件接起来，不写具体玩法
public partial class GameScene : Node2D
{
    [Export] public NodePath PlayerPath { get; set; } = null!;
    [Export] public Label ScoreLabel { get; set; } = null!;
    private Health _playerHealth = null!;
    private int _score;
    public override void _Ready()
    {
        _playerHealth = GetNode<Health>(PlayerPath + "/Health");
        // 组合根决定「谁关心谁」；血量完全不知道 UI 存在
        _playerHealth.Damaged += OnPlayerDamaged;
        _playerHealth.Died += OnPlayerDied;
        RefreshLabel(_playerHealth.Current);
    }
    private void OnPlayerDamaged(int current, int amount)
    {
        GD.Print("玩家受到 " + amount + " 点伤害，剩余 " + current);
        RefreshLabel(current);
    }
    private void OnPlayerDied()
    {
        GD.Print("游戏结束，最终分数 " + _score);
    }
    public void AddScore(int delta)
    {
        _score += delta;
        RefreshLabel(_playerHealth.Current);
    }
    private void RefreshLabel(int hp)
    {
        ScoreLabel.Text = "HP " + hp + " / Score " + _score;
    }
}`

const godOutput = `[Health] 初始血量 100
[Health] 受到 10 点伤害 -> 剩余 90
[GameScene] 玩家受到 10 点伤害，剩余 90
[GameScene] UI 更新: HP 90 / Score 0
[GameScene] 游戏结束，最终分数 0`

// 示例 2：每帧分配
const allocBeforeCode = `using Godot;
using System.Collections.Generic;
using System.Linq;
public partial class BulletSpawner : Node2D
{
    public override void _Process(double delta)
    {
        // ❌ 每帧 GetNode：字符串路径查找 + 类型检查
        var container = GetNode<Node2D>("Bullets");
        var hud = GetNode<Label>("../HUD/CountLabel");
        // ❌ 每帧 GetChildren + LINQ + 闭包 + 分配 List / 迭代器
        var alive = container.GetChildren().OfType<Bullet>()
            .Where(b => b.IsInsideTree()).ToList();
        hud.Text = "子弹: " + alive.Count;
        // ❌ 每次射击都 GD.Load 场景并 Instantiate 新节点
        if (Input.IsActionJustPressed("shoot"))
        {
            var scene = GD.Load<PackedScene>("res://Bullet.tscn");
            var bullet = scene.Instantiate<Bullet>();
            container.AddChild(bullet);
        }
    }
}`

const allocSpawnerCode = `using Godot;
using System.Collections.Generic;
public partial class BulletSpawner : Node2D
{
    [Export] public PackedScene BulletScene { get; set; } = null!;
    [Export] public int PoolSize { get; set; } = 64;
    private readonly Stack<Bullet> _pool = new();
    private readonly List<Bullet> _active = new();
    private Label _countLabel = null!;
    private int _lastShownCount = -1;
    public override void _Ready()
    {
        // ✅ 引用只查一次；场景通过 [Export] 注入，热路径不碰 GD.Load
        _countLabel = GetNode<Label>("../HUD/CountLabel");
        for (int i = 0; i < PoolSize; i++)
        {
            var b = BulletScene.Instantiate<Bullet>();
            b.Visible = false;
            b.SetPhysicsProcess(false);
            AddChild(b);
            _pool.Push(b);
        }
    }
    public override void _Process(double delta)
    {
        if (Input.IsActionJustPressed("shoot"))
            Spawn(GlobalPosition, Vector2.Right);
        // ✅ 脏检查：数量没变就不碰 Label，也不遍历子节点
        if (_active.Count != _lastShownCount)
        {
            _lastShownCount = _active.Count;
            _countLabel.Text = "子弹: " + _lastShownCount;
        }
    }
    public void Spawn(Vector2 pos, Vector2 dir)
    {
        if (_pool.Count == 0) return; // 池空直接丢弃，不在战斗中分配
        var b = _pool.Pop();
        b.Activate(pos, dir, OnBulletDespawn);
        _active.Add(b);
    }
    private void OnBulletDespawn(Bullet b)
    {
        _active.Remove(b);
        _pool.Push(b);
    }
}`

const allocBulletCode = `using Godot;
using System;
public partial class Bullet : Node2D
{
    [Export] public float Speed { get; set; } = 800f;
    [Export] public float LifeTime { get; set; } = 1.5f;
    private Vector2 _dir;
    private float _life;
    private Action<Bullet> _onDespawn = null!;
    // ✅ 每次从池里取出都完整覆盖状态，避免「上一颗子弹」的残留
    public void Activate(Vector2 pos, Vector2 dir, Action<Bullet> onDespawn)
    {
        Position = pos;
        _dir = dir;
        _life = LifeTime;
        _onDespawn = onDespawn;
        Visible = true;
        SetPhysicsProcess(true);
    }
    public override void _PhysicsProcess(double delta)
    {
        Position += _dir * Speed * (float)delta;
        _life -= (float)delta;
        if (_life > 0f) return;
        // ✅ 回收：隐藏 + 停更新 + 清回调，节点本身留在池里
        Visible = false;
        SetPhysicsProcess(false);
        var cb = _onDespawn;
        _onDespawn = null!;
        cb?.Invoke(this);
    }
}`

const allocOutput = `# 改前（100 个子弹同屏，每帧 GetChildren + LINQ + new）
帧时间: 8.2 ms → 偶发 22 ms GC 尖刺
Gen0 GC: 每 2~3 秒若干次
射击时 Instantiate: 约 0.3~0.8 ms / 发

# 改后（缓存引用 + 活跃表 + 对象池 + 脏检查）
帧时间: 2.4 ms，稳定无尖刺
Gen0 GC: 战斗中接近 0 次
射击时: 直接取池，约 0.01 ms 级
说明：数字因机器与场景而异，以自己 profiler 的基线为准`

// 示例 3：魔法值与事件总线
const magicBeforeCode = `using Godot;
// ❌ 魔法字符串事件 + object[] 打包 + 魔法数值散落
public partial class Hud : Node
{
    public override void _Ready()
    {
        GetNode<Label>("Hp").Text = "90"; // 90 是上限还是当前值？
    }
    public void BindPlayer()
    {
        // ❌ 字符串事件名拼错不会报错；参数靠约定顺序
        EventBus.Subscribe("on_enemy_die", OnEnemyDie);
        // ❌ 直接调对方方法，改参数类型/名字时这里静默失效
        var player = GetNode<Node>("../Player");
        player.Call("take_dmg", 12.5f);
    }
    private void OnEnemyDie(params object[] args)
    {
        int score = (int)args[0];
        // ❌ 5、1.2f、0.05f 这些数字的含义只有作者知道
        GetNode<Label>("Score").Text = "得分 " + (score * 1);
        var enemy = GetNode<Node>("../Enemy");
        if ((float)enemy.Get("hp") <= 0.05f)
            GetNode<AudioStreamPlayer>("Sfx").Play();
    }
}`

const eventBusCode = `using Godot;
using System;
using System.Collections.Generic;
// ✅ 类型化事件：字段有意义，拼错编译期报错
public readonly record struct EnemyDiedEvent(string EnemyId, int Score, Vector2 Position);
public readonly record struct HitEvent(string WeaponId, float Damage, Vector2 Position, float Knockback);
// ✅ 类型化事件总线：泛型订阅，参数类型与顺序由编译器保证
public static class EventBus
{
    private static readonly Dictionary<Type, Delegate> Handlers = new();
    public static void Subscribe<T>(Action<T> handler) where T : struct
    {
        var t = typeof(T);
        Handlers[t] = Handlers.TryGetValue(t, out var d)
            ? Delegate.Combine(d, handler) : handler;
    }
    public static void Unsubscribe<T>(Action<T> handler) where T : struct
    {
        var t = typeof(T);
        if (Handlers.TryGetValue(t, out var d))
            Handlers[t] = Delegate.Remove(d, handler)!;
    }
    public static void Publish<T>(T evt) where T : struct
    {
        if (Handlers.TryGetValue(typeof(T), out var d))
            (d as Action<T>)?.Invoke(evt);
    }
}`

const statsCode = `using Godot;
// ✅ 数据驱动：数值放进 Inspector / .tres，策划可改，代码不动
[GlobalClass]
public partial class EnemyStats : Resource
{
    [Export] public string Id { get; set; } = "slime";
    [Export] public int MaxHp { get; set; } = 30;
    [Export] public float MoveSpeed { get; set; } = 80f;
    [Export] public int ScoreValue { get; set; } = 10;
}`

const enemyHudCode = `using Godot;
// ✅ 发送方：只描述「发生了什么」，不关心谁在听
public partial class Enemy : CharacterBody2D
{
    [Export] public EnemyStats Stats { get; set; } = null!;
    private int _hp;
    public override void _Ready() => _hp = Stats.MaxHp;
    public void TakeDamage(int amount)
    {
        _hp -= amount;
        if (_hp > 0) return;
        EventBus.Publish(new EnemyDiedEvent(Stats.Id, Stats.ScoreValue, GlobalPosition));
        QueueFree();
    }
}
// ===== 另一个文件：Hud.cs =====
// ✅ 接收方：_Ready 订阅、_ExitTree 退订，不直接找 Enemy / Player
public partial class Hud : Label
{
    private int _score;
    public override void _Ready() => EventBus.Subscribe<EnemyDiedEvent>(OnEnemyDied);
    public override void _ExitTree() => EventBus.Unsubscribe<EnemyDiedEvent>(OnEnemyDied);
    private void OnEnemyDied(EnemyDiedEvent e)
    {
        _score += e.Score;
        Text = "得分 " + _score;
        GD.Print("[Hud] 击败 " + e.EnemyId + "，本次 +" + e.Score + "，总分 " + _score);
    }
}`

const magicOutput = `[Enemy] 史莱姆受到 30 点伤害 -> 死亡
[Hud] 击败 slime，本次 +10，总分 10
[Enemy] 史莱姆受到 30 点伤害 -> 死亡
[Hud] 击败 slime，本次 +10，总分 20

# 事件名/字段写错时编译期直接报错：
# error CS0117: 'EventBus' does not contain a definition for 'Publish2'`

// 决策树
const decisionTree = `我现在遇到的症状是什么？
│
├─ ① 需要扩展行为（加一种就改 switch / 加一个子类）？
│   ├─ 只差数值/配置        → 类型对象 / 数据驱动（Resource）  [gameplay-1 / opt-3]
│   ├─ 需要自由拼装能力     → 组件模式 / ECS                   [arch-2]
│   ├─ 运行时切换算法/公式  → 策略 / 状态                      [gameplay-3 / arch-3]
│   └─ 创建复杂、按 id 管理 → 工厂 / 原型                      [gameplay-1]
│
├─ ② 解耦通信（A 改，B/C/D 跟着改）？
│   ├─ 一对多通知           → 观察者 / Godot 信号              [decouple-1]
│   ├─ 同步链太长 / 要延后  → 事件队列 / 事件总线              [decouple-2]
│   ├─ 跨系统规则打架       → 中介者 / 黑板
│   └─ 到处 GetNode 找服务  → 依赖注入 / 服务定位              [decouple-3]
│
├─ ③ 大量同类对象（子弹/敌人/粒子）？
│   ├─ 高频生灭、实例化/GC  → 对象池                           [gameplay-2]
│   ├─ 两两距离查询 O(n²)   → 空间分割                         [opt-2]
│   └─ 上万实体 + 数据热点  → 数据局部性 / ECS                 [arch-2]
│
├─ ④ 复杂状态 / 决策逻辑？
│   ├─ 状态互斥、标志地狱   → 有限 / 分层状态机                [arch-3]
│   ├─ 输入队列 / 连招      → 命令 + 缓冲                      [arch-4]
│   ├─ AI 条件多、需组合    → 行为树                           [gameplay-4]
│   └─ 存档 / 撤销 / 检查点 → 备忘录快照                       [opt-4]
│
└─ ⑤ 性能瓶颈（已有 profiler 数据）？
    ├─ 重复计算 / 刷新开销  → 脏标记                           [opt-1]
    ├─ 分配多 / GC 尖刺     → 缓存引用 + 对象池                [gameplay-2]
    ├─ 遍历查询多           → 空间分割 / 数据局部性            [opt-2]
    └─ 数值硬编码难调难缓存 → 数据驱动                         [opt-3]
          ↑ 优化前置条件：先 profile，先基线，先测试！`

// 组合实战
const comboFlow = `WeaponData (Resource, 数据驱动)
        │ 伤害/冷却/范围/击退
        ▼
AttackController (组件) ──► HitFxPool.Play(pos) (对象池复用 HitFx)
        │
        │ EventBus.Publish(HitEvent)
        ▼
   ┌──────────────┬─────────────────┬──────────────┬──────────────┐
   ▼              ▼                 ▼              ▼
DamageHud     DamageNumber      HitSfx       ComboTracker
(脏标记刷UI)   (飘字监听)        (音效监听)     (连击监听)

边界：攻击者不知道谁在听；HUD 不找玩家节点；池不管伤害计算；资源不写逻辑`

const comboPoolCode = `using Godot;
using System.Collections.Generic;
// ===== 文件 1：HitFxPool.cs =====
public partial class HitFxPool : Node2D
{
    [Export] public PackedScene FxScene { get; set; } = null!;
    [Export] public int InitialSize { get; set; } = 24;
    private readonly Stack<HitFx> _idle = new();
    public override void _Ready()
    {
        for (int i = 0; i < InitialSize; i++)
        {
            var fx = FxScene.Instantiate<HitFx>();
            fx.Visible = false;
            fx.SetProcess(false);
            fx.Finished += () => ReturnFx(fx); // 只建一次委托，战斗中不分配
            AddChild(fx);
            _idle.Push(fx);
        }
    }
    public void Play(Vector2 worldPos)
    {
        if (_idle.Count == 0) return; // 池空直接丢弃
        _idle.Pop().Activate(worldPos);
    }
    private void ReturnFx(HitFx fx)
    {
        fx.Visible = false;
        _idle.Push(fx);
    }
}
// ===== 文件 2：HitFx.cs =====
// ✅ 纯生命周期：播放一小段时间后通知池回收
public partial class HitFx : Node2D
{
    [Signal] public delegate void FinishedEventHandler();
    [Export] public float LifeTime { get; set; } = 0.15f;
    private float _left;
    public void Activate(Vector2 worldPos)
    {
        Position = worldPos;
        _left = LifeTime;
        Visible = true;
        SetProcess(true);
    }
    public override void _Process(double delta)
    {
        _left -= (float)delta;
        if (_left > 0f) return;
        Visible = false;
        SetProcess(false);
        EmitSignal(SignalName.Finished);
    }
}`

const comboAttackCode = `using Godot;
// ✅ 数据驱动：武器参数是资源，换武器只换数据
[GlobalClass]
public partial class WeaponData : Resource
{
    [Export] public string Id { get; set; } = "slash";
    [Export] public float Damage { get; set; } = 12f;
    [Export] public float Cooldown { get; set; } = 0.35f;
    [Export] public float Range { get; set; } = 48f;
    [Export] public float Knockback { get; set; } = 180f;
}
// ✅ 组件：只管输入与冷却，不直接改敌人/UI/音效
public partial class AttackController : Node
{
    [Export] public WeaponData Weapon { get; set; } = null!;
    [Export] public HitFxPool FxPool { get; set; } = null!;
    [Export] public NodePath OwnerNodePath { get; set; } = "..";
    private Node2D _owner = null!;
    private float _cooldownLeft;
    public override void _Ready() => _owner = GetNode<Node2D>(OwnerNodePath);
    public override void _PhysicsProcess(double delta)
    {
        _cooldownLeft = Mathf.Max(0f, _cooldownLeft - (float)delta);
        if (Input.IsActionJustPressed("attack") && _cooldownLeft <= 0f)
            PerformAttack();
    }
    private void PerformAttack()
    {
        _cooldownLeft = Weapon.Cooldown;
        Vector2 hitPos = _owner.GlobalPosition + Vector2.Right * Weapon.Range;
        FxPool.Play(hitPos);
        // 只广播「发生了一次命中」，谁关心谁订阅
        EventBus.Publish(new HitEvent(Weapon.Id, Weapon.Damage, hitPos, Weapon.Knockback));
    }
}`

const comboHudCode = `using Godot;
// ✅ 订阅事件 + 脏标记：事件里只改数据，渲染最多每帧刷新一次
public partial class DamageHud : Label
{
    private float _totalDamage;
    private int _hitCount;
    private bool _dirty = true;
    public override void _Ready() => EventBus.Subscribe<HitEvent>(OnHit);
    public override void _ExitTree() => EventBus.Unsubscribe<HitEvent>(OnHit);
    private void OnHit(HitEvent e)
    {
        _totalDamage += e.Damage;
        _hitCount++;
        _dirty = true; // 只打标记，不碰 Text
    }
    public override void _Process(double delta)
    {
        if (!_dirty) return;
        _dirty = false;
        Text = "命中 " + _hitCount + " 次 / 总伤害 " + _totalDamage;
    }
}`

// 重构命令与基准
const refactorCommands = `# 1) 编译，确保 0 error 0 warning
dotnet build

# 2) 无头跑固定帧数，确认重构后行为没有回归（固定随机种子）
Godot_v4.4-stable_mono_win64_console.exe --headless --path . --quit-after 300

# 3) 编辑器里打开 Monitor 面板，对比帧时间 / 对象数 / 静态内存
# 4) 用 Profiler 确认热点是否消失，再决定是否引入对象池等优化`

const baselineBenchCode = `using Godot;
using System;
using System.Diagnostics;
// ✅ 最小基准：改动前后各跑一次，记录耗时与 Gen0 GC 次数
public partial class SpawnBench : Node
{
    [Export] public int Count { get; set; } = 100_000;
    public override void _Ready()
    {
        int gcBefore = GC.CollectionCount(0);
        var sw = Stopwatch.StartNew();
        for (int i = 0; i < Count; i++)
            SpawnOnce();
        sw.Stop();
        int gcDelta = GC.CollectionCount(0) - gcBefore;
        GD.Print("spawn x" + Count + ": " + sw.ElapsedMilliseconds + " ms, Gen0 GC: " + gcDelta);
    }
    private void SpawnOnce()
    {
        // 基线：每次 new + AddChild + QueueFree；改后换成池取用再测
        var node = new Node2D();
        AddChild(node);
        node.QueueFree();
    }
}`
</script>

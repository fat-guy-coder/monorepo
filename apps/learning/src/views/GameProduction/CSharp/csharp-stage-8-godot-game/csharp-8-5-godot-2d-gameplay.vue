<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">2D 游戏实战：CharacterBody2D、战斗判定与对象池</h1>
          <p class="text-sm text-slate-500 mt-1">用 C# 写出可玩的横版动作原型：平台移动、挥击判定、敌人状态机与对象池</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第5节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 整体架构 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          本节目标与游戏骨架
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">上一节我们学会了场景（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.tscn</code>）的实例化与输入映射。从这一节开始，我们把零件组装成一个<strong>真正能玩的小型 2D 动作游戏</strong>：玩家左右移动、跳跃、近战挥击、发射子弹；敌人巡逻、追击、攻击、掉血死亡；屏幕外的子弹还会回收进对象池复用。先把整个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Main</code> 场景的节点树画出来，后面所有代码都围绕它展开：</p>
        <div class="mb-4"><Code language="text" :code="sceneTreeText" title="📁 Main.tscn 节点树" :hiddenToolbar="true" /></div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">脚本 / 节点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">父节点类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Player.cs</td><td class="px-4 py-2 border border-slate-200">CharacterBody2D</td><td class="px-4 py-2 border border-slate-200">移动、跳跃、手感参数、触发挥击与射击、承受伤害（无敌帧）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AttackArea.cs</td><td class="px-4 py-2 border border-slate-200">Area2D</td><td class="px-4 py-2 border border-slate-200">近战判定框：收集被击中的目标、去重、调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">TakeDamage</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Bullet.cs</td><td class="px-4 py-2 border border-slate-200">Area2D</td><td class="px-4 py-2 border border-slate-200">匀速飞行、命中伤害、生命周期结束或命中后回收到对象池</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Enemy.cs</td><td class="px-4 py-2 border border-slate-200">CharacterBody2D</td><td class="px-4 py-2 border border-slate-200">有限状态机（Idle / Chase / Attack / Dead）、血量、受击、死亡信号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">BulletPool.cs</td><td class="px-4 py-2 border border-slate-200">Node</td><td class="px-4 py-2 border border-slate-200">预热并复用子弹节点，避免频繁 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Instantiate</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Game.cs</td><td class="px-4 py-2 border border-slate-200">Node2D</td><td class="px-4 py-2 border border-slate-200">组装各节点：注入对象池、定时刷怪、连接死亡信号、统计分数</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>整个游戏结构就像一家小餐馆：<strong>Player</strong> 是前台接单员（响应按键、决定做什么），<strong>AttackArea</strong> 是后厨出菜窗口（只负责「这道菜递给谁」），<strong>Enemy</strong> 是按固定流程干活的员工（空闲→接单→制作→下班），<strong>BulletPool</strong> 是提前摞好的一叠餐盘，用完洗一下放回原处，而不是每来一桌都去买新盘子。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>动手前先在 Godot 编辑器里打开 <strong>项目设置 → 输入映射（Input Map）</strong>，新建 5 个动作：<code class="bg-blue-100 px-1 rounded text-xs font-mono">move_left</code>（A / 左方向键）、<code class="bg-blue-100 px-1 rounded text-xs font-mono">move_right</code>（D / 右方向键）、<code class="bg-blue-100 px-1 rounded text-xs font-mono">jump</code>（空格）、<code class="bg-blue-100 px-1 rounded text-xs font-mono">attack</code>（J）、<code class="bg-blue-100 px-1 rounded text-xs font-mono">shoot</code>（K）。代码里只通过动作名读取输入，绝不写死具体按键——以后改键位不需要动一行代码。</p>
        </aside>
      </section>

      <!-- 2. CharacterBody2D -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          CharacterBody2D：手写平台控制器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">2D 平台游戏有<strong>两种</strong>常用物理节点：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RigidBody2D</code> 完全交给物理引擎模拟（适合木箱、碎块、弹球），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CharacterBody2D</code> 则由你<strong>自己计算速度</strong>，引擎只负责把「速度 + 碰撞形状」变成正确的位移并告诉你撞到了什么。玩家、敌人、NPC 基本都用后者——因为手感完全可控。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键细节</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Velocity</td><td class="px-4 py-2 border border-slate-200">当前速度向量（像素/秒）</td><td class="px-4 py-2 border border-slate-200">只是写给引擎的「意图」，不会自己生效，必须调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">MoveAndSlide()</td><td class="px-4 py-2 border border-slate-200">按 Velocity×delta 移动并处理碰撞滑动</td><td class="px-4 py-2 border border-slate-200">每个物理帧调用一次；会自动沿墙/坡滑动，并更新地板状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">IsOnFloor()</td><td class="px-4 py-2 border border-slate-200">上一次移动是否踩在地板上</td><td class="px-4 py-2 border border-slate-200">必须在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code> 之后读取才有意义</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">IsOnWall() / IsOnCeiling()</td><td class="px-4 py-2 border border-slate-200">上一次移动是否贴墙 / 顶到天花板</td><td class="px-4 py-2 border border-slate-200">可用于播放撞墙音效、禁止贴墙时继续加速</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">UpDirection</td><td class="px-4 py-2 border border-slate-200">默认 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Vector2.Up</code> 即 (0, -1)</td><td class="px-4 py-2 border border-slate-200">决定哪一侧算「地板」，2D 横版保持默认即可</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">FloorSnapLength</td><td class="px-4 py-2 border border-slate-200">下台阶时自动吸附的最大距离</td><td class="px-4 py-2 border border-slate-200">默认 1 像素，适当调大（如 4～8）可避免下坡时一蹦一跳</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Mathf.MoveToward(from, to, delta)</td><td class="px-4 py-2 border border-slate-200">把数值以固定步长逼近目标，不会越过</td><td class="px-4 py-2 border border-slate-200">用来做加速/减速，比 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Lerp</code> 更好控制实际加减速度</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Input.GetAxis(neg, pos)</td><td class="px-4 py-2 border border-slate-200">把两个动作合成 -1～1 的轴输入</td><td class="px-4 py-2 border border-slate-200">同时按左右会互相抵消为 0，天然支持手柄摇杆</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">先写一个最小可运行的平台移动脚本，理解每一步在做什么：</p>
        <div class="mb-4"><Code language="csharp" :code="minimalPlayerCode" title="PlayerMovement.cs" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">每个物理帧的执行流程</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>读取上一帧的碰撞结果：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsOnFloor()</code> 为 false 时施加重力。</li>
          <li>读取输入轴，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.MoveToward</code> 平滑逼近目标水平速度；松手时用更大的摩擦减到 0。</li>
          <li>检测跳跃输入，仅在着地时把竖直速度设为负值（2D 中 Y 轴向下为正，向上为负）。</li>
          <li>把算好的局部变量写回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Velocity</code>，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide()</code>——移动节点、处理碰撞并刷新 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsOnFloor/IsOnWall/IsOnCeiling</code>。</li>
          <li>在移动<strong>之后</strong>根据新的碰撞状态处理撞墙、顶头等反馈。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><code class="bg-purple-100 px-1 rounded text-xs font-mono">CharacterBody2D</code> 就像你在 Canvas 或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code> 里手写的游戏循环：「读输入 → 算速度 → 更新坐标 → 处理碰撞」。区别在于：DOM 元素加 CSS <code class="bg-purple-100 px-1 rounded text-xs font-mono">transition</code> 是让浏览器替你插值，而 <code class="bg-purple-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code> 是引擎以固定物理步长（默认每秒 60 次）替你做<strong>带碰撞求解的位移</strong>；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Velocity</code> 只相当于一帧位移意图，不调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code> 什么都不会发生。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：三个新手必踩的坑</strong><br/>① <strong>不要用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Position += ...</code></strong> 直接挪 CharacterBody2D——会瞬移穿过墙壁，必须走 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Velocity</code> + <code class="bg-amber-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code>。<br/>② <strong>不要在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 里调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code></strong>——物理体必须在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 中驱动，否则不同帧率下速度不一致。<br/>③ 给节点改完 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Velocity.X</code> 不乘 <code class="bg-amber-100 px-1 rounded text-xs font-mono">delta</code> 是正常的（<code class="bg-amber-100 px-1 rounded text-xs font-mono">MoveAndSlide</code> 内部会乘），但<strong>重力必须乘 <code class="bg-amber-100 px-1 rounded text-xs font-mono">delta</code></strong>，否则帧率越高掉得越快。</p>
        </aside>
      </section>

      <!-- 3. Coyote time / Jump buffer -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          进阶手感：土狼时间与跳跃缓冲
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">基础跳跃跑起来「能玩」，但总觉得发木。平台游戏的<strong>手感</strong>很大程度来自几个容错窗口：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Coyote Time（土狼时间）</strong>：角色已经走出平台边缘、但仍在下落的最初几帧内，依然允许起跳。名字来自《乐一通》里土狼跑出悬崖后才想起自己会掉下去的桥段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Jump Buffer（跳跃缓冲）</strong>：玩家在落地前几帧就按了跳，落地瞬间自动补上这一跳，而不是要求「必须精确到落地那一帧按下」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Jump Cut（可变跳跃高度）</strong>：上升途中松开跳跃键，立刻把向上的速度乘以系数（如 0.45），实现「轻点小跳、长按大跳」。</span></li>
        </ul>
        <p class="text-slate-600 mb-2 leading-relaxed">在上一节控制器基础上加入这三个窗口，核心就是两个逐帧递减的倒计时变量：</p>
        <div class="mb-4"><Code language="csharp" :code="feelSnippet" title="Player.cs（手感增强节选）" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">把整个过程按时间线拆开看（假设 CoyoteTime = 0.10s，JumpBufferTime = 0.12s）：</p>
        <div class="mb-4"><Code language="text" :code="feelTimeline" title="🕒 输入时间线（60fps ≈ 每帧 16.7ms）" :hiddenToolbar="true" /></div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>Coyote Time / Jump Buffer 本质上就是两个<strong>防抖窗口（debounce）</strong>：像 Go 里用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">time.AfterFunc(100*time.Millisecond, ...)</code> 延迟触发，或限流器里「事件发生在窗口内就合并」。不同点是：游戏里的倒计时<strong>逐帧递减</strong>（<code class="bg-teal-100 px-1 rounded text-xs font-mono">timer -= delta</code>）而不是依赖系统定时器，这样才能跟着 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Engine.TimeScale</code> 一起暂停、慢放，也与物理步长严格同步。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>这三个 [Export] 参数就是调手感时最常改的旋钮。经验起点：<code class="bg-blue-100 px-1 rounded text-xs font-mono">CoyoteTime = 0.08~0.12</code>、<code class="bg-blue-100 px-1 rounded text-xs font-mono">JumpBufferTime = 0.10~0.15</code>、<code class="bg-blue-100 px-1 rounded text-xs font-mono">JumpCutMultiplier = 0.4~0.6</code>。运行中可以在「远程」面板实时拖动，边玩边调，满意后再回填默认值。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把 Coyote Time 写成「离地后一直刷新」</strong><br/>如果判断写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (!IsOnFloor()) _coyoteTimer = CoyoteTime;</code>，角色掉下悬崖后永远都能跳。正确逻辑是「<strong>着地时充满、离地时递减、起跳后清零</strong>」，并在起跳那一帧把两个窗口都清零，防止连跳。</p>
        </aside>
      </section>

      <!-- 4. 战斗判定 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          战斗判定：Area2D、IDamageable 与 AttackArea
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">2D 动作游戏的「打到了」通常靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Area2D</code> 实现。它是一块只做<strong>重叠检测</strong>、不阻挡移动的区域。把攻击判定框放在玩家身前，开启后任何进入该区域的物理体都会触发 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BodyEntered</code> 信号。关键在于：<strong>判定框不认识敌人类型</strong>，只认统一接口 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDamageable</code>，谁实现它谁就能被打——玩家的剑能打敌人，陷阱也能用同一套代码打玩家。</p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">① 统一伤害接口</h3>
        <div class="mb-4"><Code language="csharp" :code="damageableCode" title="IDamageable.cs" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">C# 接口不需要继承 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Node</code>，任何实现它的脚本（Player、Enemy、木箱）都能被同一个判定框处理。判定时用模式匹配 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">body is IDamageable target</code> 即可过滤掉墙、地板等不可受伤物体。</p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">② AttackArea：一次挥击只打每个目标一次</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">重要信号：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BodyEntered(Node2D body)</code> 只在 <strong>PhysicsBody2D / TileMap</strong> 等物理体进入时触发；如果敌人的受击框是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Area2D</code>，对应的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AreaEntered(Area2D area)</code>。本文的 Enemy 是 CharacterBody2D，所以用 BodyEntered。下面是一个完整可用的近战判定组件：</p>
        <div class="mb-4"><Code language="csharp" :code="attackAreaCode" title="AttackArea.cs" /></div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性 / 方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实战怎么用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Monitoring</td><td class="px-4 py-2 border border-slate-200">是否检测重叠并发射信号</td><td class="px-4 py-2 border border-slate-200">平时关闭，挥击那几帧打开——既不误伤，也省性能</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Monitorable</td><td class="px-4 py-2 border border-slate-200">是否<strong>被别人</strong>的 Area 检测到</td><td class="px-4 py-2 border border-slate-200">当这块 Area 本身是「受击框」时才需要开</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">BodyEntered</td><td class="px-4 py-2 border border-slate-200">物理体进入时触发</td><td class="px-4 py-2 border border-slate-200">C# 连接：<code class="bg-slate-100 px-1 rounded text-xs font-mono">BodyEntered += OnBodyEntered;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">AreaEntered</td><td class="px-4 py-2 border border-slate-200">另一个 Area2D 进入时触发</td><td class="px-4 py-2 border border-slate-200">子弹（Area2D）撞敌人受击框（Area2D）时使用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetOverlappingBodies()</td><td class="px-4 py-2 border border-slate-200">返回当前与区域重叠的所有物理体</td><td class="px-4 py-2 border border-slate-200">开启瞬间补查，防止敌人已站在刀口上却不触发进入事件</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：在信号回调里改 Monitoring 会报错</strong><br/>Godot 正在派发碰撞信号（物理空间锁定）时，若回调里直接写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Monitoring = false;</code>，常见报错是「Can't change this state while flushing queries」。解决办法是延迟到本帧末尾再改：<code class="bg-amber-100 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false);</code>。另外，刚打开 Monitoring 的那一帧 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetOverlappingBodies()</code> 可能还是空的（重叠列表要等下一次物理同步），所以判定框至少持续开启 1～2 个物理帧。</p>
        </aside>
      </section>

      <!-- 5. 命中去重与无敌帧 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          命中去重与无敌帧：两个不同层次的问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">新手最常遇到的战斗 bug 是「一刀砍掉敌人半管血」：挥击判定框持续 0.14 秒，期间敌人被击退又滑回、或一次挥击连到两个碰撞形状，都会<strong>反复进入</strong>判定框。先分清两个概念：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命中去重（per-swing）</strong>：对<strong>一次攻击</strong>而言，同一个目标最多结算一次。解决「同一刀多次触发」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>无敌帧（i-frames，per-target）</strong>：对<strong>一个受击者</strong>而言，受伤后的 N 秒内免疫所有伤害。解决「两个敌人叠在一起瞬间秒杀我」或「多颗子弹同一帧命中」。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">① 命中去重：HashSet + GetInstanceId</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">第 4 节的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_hitIds</code> 存的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ulong</code> 实例 ID（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetInstanceId()</code>），而不是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet&lt;Enemy&gt;</code> 对象引用。两者都能用，但存 ID 更安全：目标被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">QueueFree()</code> 释放后，对象引用会变成已释放的「幽灵」，而 ID 只是普通数字。每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BeginSwing()</code> 先 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Clear()</code> 再开始记录。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点 / 缺点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">HashSet 去重</td><td class="px-4 py-2 border border-slate-200">每次挥击清空集合，命中前 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_hitIds.Add(id)</code> 返回 false 则跳过</td><td class="px-4 py-2 border border-slate-200">判定框可持续多帧，稳定可靠，推荐</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">命中后关 Monitoring，延迟再开</td><td class="px-4 py-2 border border-slate-200">打中后 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false)</code>，过几帧再打开</td><td class="px-4 py-2 border border-slate-200">能防连击，但会误伤「多目标 AOE」且依赖魔术时间</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">封装开关方法</td><td class="px-4 py-2 border border-slate-200">调用 EnableArea / DisableArea 之类方法</td><td class="px-4 py-2 border border-slate-200">本质同上，代码清晰但仍是「打中就关」思路</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">② 无敌帧：用倒计时而非 Timer 节点</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">一个实体每秒可能受到多次伤害检测，无敌帧放在<strong>受击者</strong>内部最合理——无论伤害来自近战、子弹还是陷阱，都统一经过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TakeDamage</code> 这一个入口：</p>
        <div class="mb-4"><Code language="csharp" :code="iframeSnippet" title="Enemy.cs（受击无敌帧节选）" /></div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>命中去重像<strong>检票员在票上打孔</strong>——同一张票（同一次挥击）对同一个乘客（同一个敌人）只打一次孔，后面再怎么晃都不重复放行；无敌帧像<strong>拳击比赛中被击倒后的读秒</strong>——不管对手这期间挥多少拳，先数满 8 秒，伤害全部无效。一个管「这次攻击」的范围，一个管「这段时间」的范围，互不替代。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>攻击侧做<strong>单次挥击去重</strong>（HashSet），受击侧做<strong>短无敌帧</strong>（0.1～0.3 秒），两者都从同一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">TakeDamage(int amount, Vector2 knockback)</code> 入口检查；死亡判断放在扣血之后统一处理，并在开头写 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">if (!IsAlive) return;</code>，避免「已经死了还继续扣血、连续发两次 Died 信号」。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：对象池与实例 ID 的交互</strong><br/>如果<strong>复用</strong>敌人节点，同一个 Enemy 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetInstanceId()</code> 永远不变。按「每次挥击 Clear 集合」的写法没问题；但若把 ID 存进跨攻击的集合（如全局击杀记录），复用的敌人会被误判为「已经打过」。需要区分「同一个敌人存活期间」时，改用递增的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SpawnId</code> 字段。</p>
        </aside>
      </section>

      <!-- 6. 敌人有限状态机 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          敌人：四状态有限状态机与死亡信号
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">敌人的行为可概括成 4 个互斥状态。有限状态机（FSM）的核心只有两件事：<strong>每个状态只做自己的事</strong>，以及<strong>满足条件时切换到下一个状态</strong>。用一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">enum State</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">switch</code> 写出来，比一堆 bool 标志位清晰得多：</p>
        <div class="mb-4"><Code language="text" :code="stateFlowText" title="🔀 敌人状态流转" :hiddenToolbar="true" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">下面是完整的 <strong>Enemy.cs</strong>，实现了血量、受击硬直、无敌帧、状态机与死亡信号：</p>
        <div class="mb-4"><Code language="csharp" :code="enemyCode" title="Enemy.cs" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">几个设计要点：<strong>（1）</strong>受击时写 <code class="bg-slate-100 text-cyan-700 px-1.5 rounded text-xs font-mono">_hitStun</code>，硬直期间跳过 AI 但照常施加重力和摩擦，击退才不会被下一帧的追击逻辑立刻覆盖；<strong>（2）</strong>Attack 状态用 <code class="bg-slate-100 text-cyan-700 px-1.5 rounded text-xs font-mono">_stateTimer</code> 控制前摇与总时长，<code class="bg-slate-100 text-cyan-700 px-1.5 rounded text-xs font-mono">_hasAttacked</code> 保证一次挥砍只判定一次伤害；<strong>（3）</strong>死亡信号 <code class="bg-slate-100 text-cyan-700 px-1.5 rounded text-xs font-mono">DiedEventHandler(Vector2 position, int score)</code> 不直接操作 UI 或分数——那是 Game 的职责，敌人只负责「广播我死了」。</p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>这个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">enum State</code> + <code class="bg-purple-100 px-1 rounded text-xs font-mono">switch</code> 就像 React 里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useReducer</code>：状态枚举是 state，每次 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ChangeState()</code> 相当于 <code class="bg-purple-100 px-1 rounded text-xs font-mono">dispatch({ type: 'CHASE' })</code>，而 <code class="bg-purple-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 就是每帧执行一次的副作用。<code class="bg-purple-100 px-1 rounded text-xs font-mono">[Signal]</code> 事件对应 <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventEmitter.emit('died', payload)</code>，区别是信号由 Godot 对象系统派发，可跨场景连接、也能在编辑器里可视化连线。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两处最容易写错</strong><br/>① <strong>类声明必须带 <code class="bg-amber-100 px-1 rounded text-xs font-mono">partial</code></strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">public partial class Enemy : CharacterBody2D, IDamageable</code>，漏掉 <code class="bg-amber-100 px-1 rounded text-xs font-mono">partial</code> 时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Signal]</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export]</code> 的源码会编译报错。<br/>② 信号回调签名必须与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">delegate</code> 参数完全一致：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Enemy.Died</code> 的参数是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(Vector2, int)</code>，连接的方法也必须接收这两个参数；另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Die()</code> 发完信号就 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code>，别处想监听时要确保在释放前处理完。</p>
        </aside>
      </section>

      <!-- 7. 子弹与生命周期 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          子弹：匀速直线运动与生命周期
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">子弹不需要真实物理模拟——用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Area2D</code> 自己每帧移动即可，既轻量又好预测。核心公式只有一行：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Position += Direction * Speed * delta;</code>（严格来说也可写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GlobalPosition</code>；只要子弹是池节点的直接子级、父节点不在原点外，两者等价）。搭配「命中即回收」与「寿命到期即回收」，就是完整的生命周期。下面是配合对象池使用的完整 <strong>Bullet.cs</strong>：</p>
        <div class="mb-4"><Code language="csharp" :code="bulletCode" title="Bullet.cs" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">生命周期计时的三种写法</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">倒计时字段（推荐）</td><td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_lifeLeft -= dt</code></td><td class="px-4 py-2 border border-slate-200">对象池复用、需要随时重置寿命的对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SceneTreeTimer（一次性）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">await ToSignal(GetTree().CreateTimer(t), Timeout)</code></td><td class="px-4 py-2 border border-slate-200">一次性特效、延迟回调，不适合复用对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Timer 节点</td><td class="px-4 py-2 border border-slate-200">场景里挂一个 Timer，连接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Timeout</code> 信号</td><td class="px-4 py-2 border border-slate-200">冷却、刷怪间隔、需要编辑器调参或显示倒计时的场景</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4"><Code language="csharp" :code="lifetimeAltCode" title="Bullet.cs（另外两种生命周期写法节选）" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">CreateTimer</code> 时注意「发射后立刻被回收」的竞态：如果子弹 0.2 秒就命中回池，而 1.5 秒的定时器还在走，下次从池里取出来时旧定时器可能突然把新子弹关掉。这也是为什么<strong>对象池化的子弹更适合用倒计时字段</strong>——<code class="bg-blue-100 px-1 rounded text-xs font-mono">Fire()</code> 时重置 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_lifeLeft = Lifetime</code>，天然没有悬挂定时器的问题。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别在信号回调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> 后继续访问节点</strong><br/><code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> 只是「本帧结束时删除」，节点此时仍存在但即将失效；若同一回调里继续改它的属性、或同帧还有别的子弹命中它，容易出现对已释放对象的访问错误。改用<strong>状态标志 + 对象池</strong>（<code class="bg-amber-100 px-1 rounded text-xs font-mono">IsActive</code> 判断）既能避免悬空引用，也能避免频繁分配带来的 GC 抖动。</p>
        </aside>
      </section>

      <!-- 8. 对象池 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          对象池：用 Queue 复用子弹与敌人
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">动作游戏里子弹、伤害数字、粒子、敌人刷得很快。如果每颗子弹都 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Instantiate()</code> 再 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">QueueFree()</code>，会产生大量节点创建/销毁开销和托管堆对象分配，在 C# 里尤其容易引发<strong>GC 抖动</strong>：每隔几秒卡一下，表现为「走路突然一顿」。对象池的思路是：<strong>开局一次性预生成一批节点，用的时候从池里取，用完不销毁而是放回池里，下次接着用</strong>。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">直接 Instantiate / QueueFree</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象池复用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分配时机</td><td class="px-4 py-2 border border-slate-200">每次发射/刷怪时</td><td class="px-4 py-2 border border-slate-200">开局预热带；池耗尽时才兜底新建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">峰值内存</td><td class="px-4 py-2 border border-slate-200">随场上数量波动</td><td class="px-4 py-2 border border-slate-200">固定上限（池容量），可预测</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">帧时间</td><td class="px-4 py-2 border border-slate-200">集中发射时容易尖峰，GC 时偶发卡顿</td><td class="px-4 py-2 border border-slate-200">稳定，几乎没有分配</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代价</td><td class="px-4 py-2 border border-slate-200">代码简单</td><td class="px-4 py-2 border border-slate-200">必须手动重置状态，注意防重复回收</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">用队列 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Queue&lt;Bullet&gt;</code> 存放空闲子弹：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dequeue()</code> 取出一颗发射，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enqueue()</code> 把用完的放回队尾。完整实现如下：</p>
        <div class="mb-4"><Code language="csharp" :code="poolCode" title="BulletPool.cs" /></div>
        <p class="text-slate-600 mb-2 leading-relaxed">池的生命周期可以概括成 5 步：</p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>_Ready 预热</strong>：循环 Instantiate <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PrewarmCount</code> 个子弹，隐藏、关物理、关检测，全部入队。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>Acquire 取用</strong>：优先从 Queue 弹出；队列空时兜底新建，并增加活跃计数。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>Fire 激活</strong>：重置位置、方向、寿命，显示节点、开启物理处理与重叠检测。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>Deactivate 失活</strong>：命中或寿命到期后自己关显示、关物理、关监测，并调用池子的 Release。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><span class="text-slate-600"><strong>Release 回收</strong>：池子检查防重复后入队，活跃计数减一，等待下一次 Acquire。</span></li>
        </ol>
        <h3 class="text-md font-semibold text-slate-700 mb-2">敌人也能池化：别忘了重置状态</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">高频刷怪时敌人也可以放进池子。但敌人比子弹多了血量、状态、计时器、信号等运行时数据，<strong>每次取用前必须全部重置</strong>，否则会出现「新刷的敌人一出来就残血」或「刚出生就保持上次的死亡状态」：</p>
        <div class="mb-4"><Code language="csharp" :code="enemyPoolResetCode" title="Enemy.cs（对象池复用重置节选）" /></div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>对象池在 Go 里你其实很熟悉：<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 就是标准库自带的通用对象池（<code class="bg-teal-100 px-1 rounded text-xs font-mono">Get()</code> 取、<code class="bg-teal-100 px-1 rounded text-xs font-mono">Put()</code> 放回，GC 时可能被清空）；<code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql</code> 连接池、<code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 的 request 复用、worker 协程池也是同一思想。区别是：Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 允许对象被 GC 随时丢弃，丢了下次再 New；而游戏对象池通常<strong>期望节点一直活着</strong>，并且<strong>必须显式重置业务状态</strong>（血量、位置、计时器），Go 里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Request</code> 复用前的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Reset()</code> 是同样的严谨。</p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>对象池就像<strong>快餐店叠好的餐盘</strong>：客人多时从摞好的盘子里抽一个用（Dequeue），吃完把盘子冲一下放回最底下（Enqueue）；而不是每来一桌客人就现烧一个陶瓷盘、用完砸碎（Instantiate + QueueFree）。盘子必须冲干净再放回去——对应游戏里「取用前重置状态」；也要防止同一个盘子被两位服务员同时放回（防重复 Release）。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>对象池三板斧——<strong>预热</strong>（按峰值预估 PrewarmCount）、<strong>上限兜底</strong>（池空时新建，而不是让子弹凭空消失）、<strong>防重复回收</strong>（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">if (_available.Contains(bullet)) return;</code>）。另外池对象的一切状态切换都通过 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">IsActive</code> 之类的显式标志保护，避免「失活的子弹还在响应 BodyEntered」。</p>
        </aside>
      </section>

      <!-- 9. 完整示例 Player.cs + Game.cs -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          完整示例：Player.cs 与 Game.cs 接线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">把前面所有零件合起来。先是完整的 <strong>Player.cs</strong>：移动与跳跃（含 coyote time、jump buffer、可变跳跃高度）、朝向翻转（同时镜像攻击判定框）、近战挥击、用对象池发射子弹、承受伤害与无敌帧闪烁。它同时实现了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDamageable</code>，所以敌人的攻击能通过同一个接口打到玩家。</p>
        <div class="mb-4"><Code language="csharp" :code="playerCode" title="Player.cs" /></div>
        <p class="text-slate-600 mb-4 leading-relaxed">最后是 <strong>Game.cs</strong>：挂在 Main 根节点上，负责给玩家注入子弹池、连接刷怪计时器、生成敌人并连接死亡信号更新分数。这样「游戏规则」集中于一处，Player 和 Enemy 都不需要知道场景长什么样：</p>
        <div class="mb-4"><Code language="csharp" :code="gameCode" title="Game.cs" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">碰撞层设置（项目设置 → 物理 → 2D）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">判定能不能触发，一半靠代码，一半靠<strong>碰撞层与掩码</strong>。约定每层的用途后，各节点的设置如下：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Layer（我在哪层）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Mask（我要检测谁）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">World（StaticBody2D）</td><td class="px-4 py-2 border border-slate-200">1</td><td class="px-4 py-2 border border-slate-200">—</td><td class="px-4 py-2 border border-slate-200">地板、墙壁</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Player（CharacterBody2D）</td><td class="px-4 py-2 border border-slate-200">2</td><td class="px-4 py-2 border border-slate-200">1</td><td class="px-4 py-2 border border-slate-200">只与场景碰撞；<code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide</code> 只受 Layer/Mask 匹配的物理体阻挡</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">AttackArea（Area2D）</td><td class="px-4 py-2 border border-slate-200">4</td><td class="px-4 py-2 border border-slate-200">3</td><td class="px-4 py-2 border border-slate-200">只检测敌人层（Layer 3）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Enemy（CharacterBody2D）</td><td class="px-4 py-2 border border-slate-200">3</td><td class="px-4 py-2 border border-slate-200">1</td><td class="px-4 py-2 border border-slate-200">与地板碰撞；被 AttackArea 的 Mask 检测到</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Bullet（Area2D）</td><td class="px-4 py-2 border border-slate-200">5</td><td class="px-4 py-2 border border-slate-200">1 + 3</td><td class="px-4 py-2 border border-slate-200">撞墙（Layer 1）或敌人（Layer 3）都触发 <code class="bg-slate-100 px-1 rounded text-xs font-mono">BodyEntered</code></td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">搭场景与运行步骤</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600">新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main.tscn</code>（根节点 Node2D，挂 Game.cs），添加 Player、Bullets（挂 BulletPool.cs）、Enemies、SpawnTimer（Timer）、HUD/ScoreLabel、StaticBody2D 地板。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600">建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player.tscn</code>：CharacterBody2D + AnimatedSprite2D + CollisionShape2D（胶囊）+ AttackArea（Area2D，位于玩家中心，子级 CollisionShape2D 的 Position.X 偏移到身前 28 像素）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600">建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet.tscn</code>（Area2D + Sprite2D + CollisionShape2D，挂 Bullet.cs）和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy.tscn</code>（CharacterBody2D + Sprite2D + CollisionShape2D，挂 Enemy.cs），在 Bullets、Game 的导出属性里指定 PackedScene。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600">在编辑器菜单 <strong>调试 → 可见碰撞形状</strong> 打开碰撞框可视化，运行后调整 AttackArea 与子弹形状大小。</span></li>
        </ol>
        <div class="mb-4"><Code language="bash" :code="runTerminal" title="📟 Terminal（在 Godot 项目根目录）" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>场景搭好后可以先只放 Player 和地板，在 Player 的导出参数里调好 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Speed</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">JumpVelocity</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">Gravity</code> 的比值，再开启刷怪。很多「跳不上去」不是代码错，而是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">JumpVelocity^2 / (2*Gravity)</code> 算出的最大跳跃高度（例如 500² / (2×1400) ≈ 89 像素）小于平台间距。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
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
              <tr><td class="px-4 py-2 border border-slate-200">角色完全不动，但输入有响应</td><td class="px-4 py-2 border border-slate-200">改完 Velocity 没调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code>，或改的是局部变量没写回 Velocity</td><td class="px-4 py-2 border border-slate-200">检查「Velocity = velocity; MoveAndSlide();」两行是否都有</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IsOnFloor()</code> 永远返回 false</td><td class="px-4 py-2 border border-slate-200">CollisionShape2D 没设置形状；在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里驱动；碰撞层不匹配；在 MoveAndSlide 之前读取</td><td class="px-4 py-2 border border-slate-200">打开「可见碰撞形状」；确保在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 中且读在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide()</code> 之后</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">角色帧率越高掉得越快 / 跳得越高</td><td class="px-4 py-2 border border-slate-200">重力或速度增量没乘 <code class="bg-slate-100 px-1 rounded text-xs font-mono">delta</code></td><td class="px-4 py-2 border border-slate-200">所有「每秒变化量」都要 × delta；只有 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MoveAndSlide</code> 内部的位移由引擎乘 delta</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">BodyEntered</code> 完全不触发</td><td class="px-4 py-2 border border-slate-200">Monitoring 为 false；Mask 没包含目标层；目标不是 PhysicsBody2D（而是 Area2D）；信号没连接</td><td class="px-4 py-2 border border-slate-200">核对 Layer/Mask 表；Area 对 Area 改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">AreaEntered</code>；在 _Ready 里连接信号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">一刀打出多次伤害</td><td class="px-4 py-2 border border-slate-200">判定框持续多帧，目标反复进入；没有命中去重</td><td class="px-4 py-2 border border-slate-200">每次挥击清空 <code class="bg-slate-100 px-1 rounded text-xs font-mono">HashSet</code>，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Add(GetInstanceId())</code> 去重</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">报错 Can't change this state while flushing queries</td><td class="px-4 py-2 border border-slate-200">在碰撞信号回调里直接改 Monitoring / Disabled</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetDeferred("monitoring", false)</code>，并给节点加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsActive</code> 判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">子弹/敌人飞出去永不消失</td><td class="px-4 py-2 border border-slate-200">寿命倒计时没在物理帧递减；或 _PhysicsProcess 被意外关闭后没重新打开</td><td class="px-4 py-2 border border-slate-200">在 Fire 里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SetPhysicsProcess(true)</code> 并重置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_lifeLeft</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">复用后子弹伤害翻倍 / 同一对象被回收两次</td><td class="px-4 py-2 border border-slate-200">一次命中触发多个回收路径；Release 没有防重复</td><td class="px-4 py-2 border border-slate-200">Bullet 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsActive</code> 守卫；Pool 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_available.Contains</code> 防重</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">[Signal] 编译报错或信号不触发</td><td class="px-4 py-2 border border-slate-200">类漏写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code>；事件参数类型不兼容 Variant</td><td class="px-4 py-2 border border-slate-200">确保 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public partial class</code>；信号参数用 Vector2、int、string 等基础类型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">敌人死后分数没增加 / 报 NullReference</td><td class="px-4 py-2 border border-slate-200">Died 信号没连接；Game 里节点路径写错、<code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNode</code> 返回 null</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">%UniqueName</code> 引用节点；在 SpawnEnemy 里先连接再 AddChild</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：<code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode</code> 路径是硬编码的，改名即崩</strong><br/><code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode&lt;Area2D&gt;("AttackArea")</code> 会在节点名不匹配时<strong>运行时报错</strong>（而不是编译期）。重构场景后如果看到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Node not found</code>，先检查节点树里的名字和大小写；更稳妥的做法是用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export] private Area2D _attackArea;</code> 在编辑器里拖引用，重命名也不会断。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>调试战斗问题时按固定顺序排查：<strong>先看「可见碰撞形状」</strong>确认判定框位置对不对 → <strong>再看碰撞层/掩码</strong>确认双方能互相看见 → <strong>再打日志</strong>（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">GD.Print($"hit: {body.Name}")</code>）确认信号有没有触发 → <strong>最后查去重与无敌帧</strong>。另外 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GD.Print</code> 调完记得删掉，高频日志本身也会拖慢帧率。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CharacterBody2D</strong> 是「自己算速度」的物理体：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 里设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Velocity</code>，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide()</code>，再读 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsOnFloor/IsOnWall/IsOnCeiling</code>；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.MoveToward</code> 做平滑加减速。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>手感三件套</strong>：coyote time、jump buffer、jump cut，本质都是逐帧递减的倒计时窗口，起跳后记得清零。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>战斗判定</strong>用 Area2D 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BodyEntered</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDamageable</code> 解耦；命中后不要在信号回调里直接改 Monitoring，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命中去重</strong>（每次挥击的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashSet</code>）和<strong>无敌帧</strong>（每个受击者的倒计时）解决不同问题，最好都做。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>敌人 FSM</strong>：enum + switch 管四状态，受击硬直跳过 AI，死亡通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code> 广播给 Game；类必须声明 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>子弹</strong>用匀速 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position += Direction * Speed * delta</code>，靠寿命倒计时或命中回收。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象池</strong>用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Queue&lt;Bullet&gt;</code> 预热复用，Active/Inactive 切换节点状态；复用前务必重置全部运行时数据，回收时防重复。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">到这里，一个具备移动、跳跃、近战、射击、敌人 AI 与对象池的 2D 动作原型已经能跑起来了。不过现在的画面还是静态色块：下一节我们给角色和敌人接上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AnimatedSprite2D</code> 动画，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AnimationTree</code> 做状态切换，再把分数、血条等 UI 接进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CanvasLayer</code> 中。</p>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-4-godot-resources-input'" text="← 上一节：Resource、场景实例化与输入" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-6-godot-animation-ui'" text="下一节：动画与 UI →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "游戏骨架" },
  { id: "sec-2", name: "CharacterBody2D" },
  { id: "sec-3", name: "土狼时间与跳跃缓冲" },
  { id: "sec-4", name: "战斗判定 Area2D" },
  { id: "sec-5", name: "命中去重与无敌帧" },
  { id: "sec-6", name: "敌人状态机" },
  { id: "sec-7", name: "子弹与生命周期" },
  { id: "sec-8", name: "对象池" },
  { id: "sec-9", name: "完整示例与接线" },
  { id: "sec-10", name: "常见错误排查" },
  { id: "sec-11", name: "小结" },
]

const sceneTreeText = `Main (Node2D, Game.cs)
├── World (StaticBody2D)                ← 地板/墙壁，Layer 1
├── Player (CharacterBody2D, Player.cs)
│   ├── AnimatedSprite2D                ← 朝向翻转 / 无敌闪烁
│   ├── CollisionShape2D                ← 胶囊碰撞体
│   └── AttackArea (Area2D, AttackArea.cs)
│       └── CollisionShape2D            ← 身前挥击判定框
├── Bullets (Node, BulletPool.cs)
│   └── (运行时挂载的 Bullet 节点)
├── Enemies (Node2D)
│   └── (运行时生成的 Enemy 实例)
├── SpawnTimer (Timer)
└── HUD (CanvasLayer)
    └── ScoreLabel (Label)`

const minimalPlayerCode = `using Godot;
public partial class PlayerMovement : CharacterBody2D
{
    [Export] public float Speed { get; set; } = 280f;
    [Export] public float JumpVelocity { get; set; } = -470f;
    [Export] public float Gravity { get; set; } = 1300f;
    [Export] public float Accel { get; set; } = 2000f;
    [Export] public float Friction { get; set; } = 2400f;
    private Sprite2D _sprite = null!;
    public override void _Ready()
    {
        _sprite = GetNode<Sprite2D>("Sprite2D");
    }
    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        Vector2 velocity = Velocity;
        // ① 重力：离地时持续向下加速（2D 中 Y 向下为正）
        if (!IsOnFloor())
        {
            velocity.Y += Gravity * dt;
        }
        // ② 水平输入：-1 / 0 / 1
        float direction = Input.GetAxis("move_left", "move_right");
        if (direction != 0f)
        {
            velocity.X = Mathf.MoveToward(velocity.X, direction * Speed, Accel * dt);
            _sprite.FlipH = direction < 0f;
        }
        else
        {
            velocity.X = Mathf.MoveToward(velocity.X, 0f, Friction * dt);
        }
        // ③ 跳跃：只有站在地面上才允许
        if (Input.IsActionJustPressed("jump") && IsOnFloor())
        {
            velocity.Y = JumpVelocity;
        }
        // ④ 写回并交给物理引擎处理碰撞
        Velocity = velocity;
        MoveAndSlide();
        // ⑤ 碰撞结果查询（必须在 MoveAndSlide 之后）
        if (IsOnWall())
        {
            GD.Print("撞墙了");
        }
        if (IsOnCeiling() && Velocity.Y < 0f)
        {
            Velocity = new Vector2(Velocity.X, 0f);
        }
    }
}`

const feelSnippet = `// Player.cs 中与手感相关的字段与逻辑（节选）
[Export] public float CoyoteTime { get; set; } = 0.10f;
[Export] public float JumpBufferTime { get; set; } = 0.12f;
[Export] public float JumpCutMultiplier { get; set; } = 0.45f;
private float _coyoteTimer;
private float _jumpBufferTimer;
private bool _jumpConsumed;
public override void _PhysicsProcess(double delta)
{
    float dt = (float)delta;
    // 1. 着地时把土狼时间充满；离地后倒计时
    if (IsOnFloor()) _coyoteTimer = CoyoteTime;
    else _coyoteTimer -= dt;
    // 2. 按跳的瞬间写入缓冲；窗口内有效
    if (Input.IsActionJustPressed("jump")) _jumpBufferTimer = JumpBufferTime;
    else _jumpBufferTimer -= dt;
    // 3. 两个窗口都有值才真正起跳
    if (_jumpBufferTimer > 0f && _coyoteTimer > 0f)
    {
        Velocity = new Vector2(Velocity.X, JumpVelocity);
        _jumpBufferTimer = 0f;
        _coyoteTimer = 0f;
        _jumpConsumed = true;
    }
    // 4. 上升途中松手 → 截断速度，形成「短按小跳、长按大跳」
    if (Input.IsActionJustReleased("jump") && Velocity.Y < 0f && _jumpConsumed)
    {
        Velocity = new Vector2(Velocity.X, Velocity.Y * JumpCutMultiplier);
        _jumpConsumed = false;
    }
    // …… 其余水平移动、重力与 MoveAndSlide 逻辑
}`

const feelTimeline = `t = 0ms    角色跑出平台边缘，IsOnFloor() 变 false
           _coyoteTimer 从 0.10s 开始递减
t = 50ms   玩家按下跳跃键
           _jumpBufferTimer = 0.12s（此刻 _coyoteTimer ≈ 0.05s > 0）
t = 51ms   条件成立 → 起跳！两个计时器清零
           ✅ 玩家感觉「我明明踩到边了，居然跳起来了」
若 t = 200ms 才按跳：_coyoteTimer 已耗尽 → 不触发（正常下落）
若 t = -30ms 提前按跳（还在空中）：_jumpBufferTimer 开始倒计时
   落地那一帧 IsOnFloor() 为 true，_coyoteTimer 刚充满
   → 下一帧条件成立，自动补跳 ✅ 不会感觉「按早了没反应」`

const damageableCode = `using Godot;
// 所有能受伤的实体都实现这个接口：玩家、敌人、可破坏木箱……
public interface IDamageable
{
    bool IsAlive { get; }
    void TakeDamage(int amount, Vector2 knockback);
}`

const attackAreaCode = `using System.Collections.Generic;
using Godot;
public partial class AttackArea : Area2D
{
    [Export] public int Damage { get; set; } = 10;
    [Export] public float KnockbackForce { get; set; } = 300f;
    // 本次挥击已经打过的目标实例 ID，防止「一刀多次命中」
    private readonly HashSet<ulong> _hitIds = new();

    public override void _Ready()
    {
        // C# 里信号用 += 连接，方法签名需为 (Node2D body)
        BodyEntered += OnBodyEntered;
    }

    // 由 Player 在挥击开始时调用
    public void BeginSwing()
    {
        _hitIds.Clear();
        Monitoring = true;

        // 开启瞬间补查一次：敌人可能早已站在判定框里
        foreach (Node2D body in GetOverlappingBodies())
        {
            TryHit(body);
        }
    }

    // 由 Player 在挥击结束时调用
    public void EndSwing()
    {
        Monitoring = false;
    }

    private void OnBodyEntered(Node2D body)
    {
        TryHit(body);
    }

    private void TryHit(Node2D body)
    {
        // 只处理实现了 IDamageable 且仍存活的目标
        if (body is not IDamageable target || !target.IsAlive) return;

        // Add 返回 false 说明这个 ID 已经打过 → 跳过
        if (!_hitIds.Add(body.GetInstanceId())) return;

        Vector2 direction = (body.GlobalPosition - GlobalPosition).Normalized();
        target.TakeDamage(Damage, direction * KnockbackForce);
    }
}`

const iframeSnippet = `// Enemy.cs 中与受击相关的部分（节选）
[Export] public float InvincibleTime { get; set; } = 0.12f;
private float _invincibleTimer;
private float _hitStun;

public override void _PhysicsProcess(double delta)
{
    float dt = (float)delta;
    if (_invincibleTimer > 0f) _invincibleTimer -= dt;
    // …… 状态机与移动逻辑
}

public void TakeDamage(int amount, Vector2 knockback)
{
    // 双重门槛：已经死亡 或 处于受击无敌窗口 → 直接忽略
    if (!IsAlive || _invincibleTimer > 0f) return;

    Health = Mathf.Max(0, Health - amount);
    _invincibleTimer = InvincibleTime;
    _hitStun = 0.18f;
    Velocity = new Vector2(knockback.X, -120f);

    if (Health == 0)
    {
        ChangeState(State.Dead);
    }
}`

const stateFlowText = `          ┌──────────────────────────────┐
          │            Idle              │  原地待机（水平速度减速到 0）
          └──────────────┬───────────────┘
                         │ 目标距离 <= ChaseRange
                         ▼
          ┌──────────────────────────────┐
          │            Chase             │  朝目标移动，更新朝向
          └──────┬───────────────┬───────┘
   距离<=AttackRange   │               │ 目标丢失/被释放
    且攻击冷却结束     │               ▼
                         │           回到 Idle
                         ▼
          ┌──────────────────────────────┐
          │           Attack             │  前摇 0.18s → 判定伤害 → 0.50s 结束
          └──────────────┬───────────────┘
                         │ 状态计时器归零
                         ▼
                        Chase

  任意状态下 Health <= 0 ──────────────► Dead
                                         广播 Died 信号 → QueueFree`

const enemyCode = `using Godot;

public partial class Enemy : CharacterBody2D, IDamageable
{
    public enum State { Idle, Chase, Attack, Dead }

    // Godot 信号：参数类型需兼容 Variant（Vector2 / int / string 等）
    [Signal]
    public delegate void DiedEventHandler(Vector2 position, int score);

    [Export] public int MaxHealth { get; set; } = 30;
    [Export] public int ScoreValue { get; set; } = 10;
    [Export] public int AttackDamage { get; set; } = 8;
    [Export] public float MoveSpeed { get; set; } = 90f;
    [Export] public float Gravity { get; set; } = 1300f;
    [Export] public float ChaseRange { get; set; } = 240f;
    [Export] public float AttackRange { get; set; } = 46f;
    [Export] public float AttackCooldown { get; set; } = 1.1f;
    [Export] public float InvincibleTime { get; set; } = 0.12f;

    public int Health { get; private set; }
    public bool IsAlive => Health > 0;
    public State CurrentState { get; private set; } = State.Idle;

    private Node2D? _target;
    private Sprite2D _sprite = null!;
    private float _stateTimer;
    private float _attackCooldown;
    private float _invincibleTimer;
    private float _hitStun;
    private float _flashTimer;
    private bool _hasAttacked;

    public override void _Ready()
    {
        Health = MaxHealth;
        _sprite = GetNode<Sprite2D>("Sprite2D");
    }

    public void SetTarget(Node2D target)
    {
        _target = target;
    }

    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;

        if (_attackCooldown > 0f) _attackCooldown -= dt;
        if (_invincibleTimer > 0f) _invincibleTimer -= dt;
        if (_hitStun > 0f) _hitStun -= dt;

        // 受击闪红 0.1 秒
        if (_flashTimer > 0f)
        {
            _flashTimer -= dt;
            if (_flashTimer <= 0f) Modulate = Colors.White;
        }

        Vector2 velocity = Velocity;

        // 与玩家相同的重力处理
        if (!IsOnFloor())
        {
            velocity.Y += Gravity * dt;
        }

        if (_hitStun > 0f)
        {
            // 受击硬直：只减速，不执行 AI（保留击退效果）
            velocity.X = Mathf.MoveToward(velocity.X, 0f, 1400f * dt);
        }
        else
        {
            switch (CurrentState)
            {
                case State.Idle:
                    velocity.X = Mathf.MoveToward(velocity.X, 0f, 900f * dt);
                    if (TargetInRange(ChaseRange)) ChangeState(State.Chase);
                    break;

                case State.Chase:
                    if (_target == null || !IsInstanceValid(_target))
                    {
                        ChangeState(State.Idle);
                        break;
                    }

                    float dx = _target.GlobalPosition.X - GlobalPosition.X;
                    float distance = GlobalPosition.DistanceTo(_target.GlobalPosition);

                    if (distance <= AttackRange && _attackCooldown <= 0f)
                    {
                        ChangeState(State.Attack);
                        break;
                    }

                    velocity.X = Mathf.Sign(dx) * MoveSpeed;
                    _sprite.FlipH = dx < 0f;
                    break;

                case State.Attack:
                    velocity.X = Mathf.MoveToward(velocity.X, 0f, 1600f * dt);
                    _stateTimer -= dt;

                    // 前摇 0.18 秒后判定一次伤害
                    if (!_hasAttacked && _stateTimer <= 0.18f)
                    {
                        _hasAttacked = true;
                        _attackCooldown = AttackCooldown;
                        DealDamage();
                    }

                    if (_stateTimer <= 0f) ChangeState(State.Chase);
                    break;

                case State.Dead:
                    velocity.X = Mathf.MoveToward(velocity.X, 0f, 900f * dt);
                    break;
            }
        }

        Velocity = velocity;
        MoveAndSlide();
    }

    private bool TargetInRange(float range)
    {
        return _target != null
            && IsInstanceValid(_target)
            && GlobalPosition.DistanceTo(_target.GlobalPosition) <= range;
    }

    private void DealDamage()
    {
        if (_target == null || !IsInstanceValid(_target)) return;

        if (_target is IDamageable victim)
        {
            Vector2 direction = (_target.GlobalPosition - GlobalPosition).Normalized();
            victim.TakeDamage(AttackDamage, direction * 220f);
        }
    }

    private void ChangeState(State next)
    {
        if (CurrentState == State.Dead || CurrentState == next) return;
        CurrentState = next;

        if (next == State.Attack)
        {
            _stateTimer = 0.5f;      // 整个攻击动作 0.5 秒
            _hasAttacked = false;    // 重置「本次攻击是否已判定」
        }
    }

    public void TakeDamage(int amount, Vector2 knockback)
    {
        if (!IsAlive || _invincibleTimer > 0f) return;

        Health = Mathf.Max(0, Health - amount);
        _invincibleTimer = InvincibleTime;
        _hitStun = 0.18f;
        _flashTimer = 0.1f;
        Modulate = new Color(1f, 0.45f, 0.45f, 1f);
        Velocity = new Vector2(knockback.X, -120f);

        if (Health == 0)
        {
            Die();
        }
    }

    private void Die()
    {
        ChangeState(State.Dead);
        EmitSignal(SignalName.Died, GlobalPosition, ScoreValue);
        SetPhysicsProcess(false);
        QueueFree();
    }
}`

const bulletCode = `using Godot;

public partial class Bullet : Area2D
{
    [Export] public float Speed { get; set; } = 540f;
    [Export] public float Lifetime { get; set; } = 1.5f;
    [Export] public int Damage { get; set; } = 12;

    public Vector2 Direction { get; private set; } = Vector2.Right;
    public bool IsActive { get; private set; }

    private BulletPool? _pool;
    private int _ownerId;
    private float _lifeLeft;

    public override void _Ready()
    {
        BodyEntered += OnBodyEntered;
    }

    // 由对象池在创建时调用一次，建立「子弹 → 池」的回引
    public void Init(BulletPool pool)
    {
        _pool = pool;
    }

    // 由对象池在取用时调用：重置所有运行时状态
    public void Fire(Vector2 spawnPosition, Vector2 direction, int ownerId)
    {
        GlobalPosition = spawnPosition;
        Direction = direction.Normalized();
        Rotation = Direction.Angle();   // 让精灵图朝向飞行方向
        _ownerId = ownerId;
        _lifeLeft = Lifetime;
        IsActive = true;

        Visible = true;
        SetPhysicsProcess(true);
        // 延迟开启监测，避免与同一帧的延迟关闭互相覆盖
        SetDeferred("monitoring", true);
    }

    public override void _PhysicsProcess(double delta)
    {
        if (!IsActive) return;

        float dt = (float)delta;

        // 核心：匀速直线运动（不依赖物理引擎）
        Position += Direction * Speed * dt;

        // 寿命倒计时
        _lifeLeft -= dt;
        if (_lifeLeft <= 0f)
        {
            Deactivate();
        }
    }

    private void OnBodyEntered(Node2D body)
    {
        if (!IsActive) return;

        // 不伤害发射者自己
        if (body.GetInstanceId() == _ownerId) return;

        if (body is IDamageable target && target.IsAlive)
        {
            target.TakeDamage(Damage, Direction * 180f);
        }

        // 命中任何非发射者物体（敌人或墙壁）都回收
        Deactivate();
    }

    private void Deactivate()
    {
        if (!IsActive) return;
        IsActive = false;

        Visible = false;
        SetPhysicsProcess(false);
        // 在碰撞信号回调里直接改 Monitoring 会报错，必须延迟
        SetDeferred("monitoring", false);

        _pool?.Release(this);
    }
}`

const lifetimeAltCode = `// 写法 B：一次性 SceneTreeTimer（适合不可复用的对象）
private async void StartLifetime()
{
    await ToSignal(GetTree().CreateTimer(Lifetime), SceneTreeTimer.SignalName.Timeout);

    // 等待期间节点可能已被 QueueFree，先检查有效性
    if (!IsInstanceValid(this)) return;

    Deactivate();
}

// 写法 C：场景里挂 Timer 节点（编辑器可视化调参）
// 在 _Ready 中连接：_timer.Timeout += OnLifetimeTimeout;
private void OnLifetimeTimeout()
{
    Deactivate();
}

// 注意：写法 B 的 async void 在节点被释放后仍会恢复执行，
// 因此对象池场景优先使用写法 A（倒计时字段）。`

const poolCode = `using System.Collections.Generic;
using Godot;

public partial class BulletPool : Node
{
    [Export] public PackedScene BulletScene { get; set; } = null!;
    [Export] public int PrewarmCount { get; set; } = 24;

    // Queue：先进先出，先回收的旧子弹先被复用
    private readonly Queue<Bullet> _available = new();
    private int _activeCount;

    public int PooledCount => _available.Count;
    public int ActiveCount => _activeCount;

    public override void _Ready()
    {
        // 预热：一次性创建并全部置为失活状态
        for (int i = 0; i < PrewarmCount; i++)
        {
            Bullet bullet = CreateBullet();
            bullet.Visible = false;
            bullet.SetPhysicsProcess(false);
            bullet.SetDeferred("monitoring", false);
            _available.Enqueue(bullet);
        }
    }

    // 取一颗子弹并发射
    public Bullet Acquire(Vector2 position, Vector2 direction, int ownerId)
    {
        Bullet bullet;

        if (_available.Count > 0)
        {
            bullet = _available.Dequeue();
        }
        else
        {
            // 池耗尽时兜底新建，避免「子弹凭空消失」
            bullet = CreateBullet();
        }

        _activeCount++;
        bullet.Fire(position, direction, ownerId);
        return bullet;
    }

    // 由 Bullet.Deactivate 回调：放回池中
    public void Release(Bullet bullet)
    {
        // 防重复回收：已在队列里就直接忽略
        if (_available.Contains(bullet)) return;

        bullet.Visible = false;
        bullet.SetPhysicsProcess(false);
        _available.Enqueue(bullet);
        _activeCount--;
    }

    private Bullet CreateBullet()
    {
        Bullet bullet = BulletScene.Instantiate<Bullet>();
        bullet.Init(this);
        AddChild(bullet);
        return bullet;
    }
}`

const enemyPoolResetCode = `// Enemy.cs 新增：从对象池取用时，必须把所有运行时状态归零
public void ResetForSpawn(Vector2 position)
{
    GlobalPosition = position;
    Health = MaxHealth;
    CurrentState = State.Idle;
    Velocity = Vector2.Zero;

    _stateTimer = 0f;
    _attackCooldown = 0f;
    _invincibleTimer = 0f;
    _hitStun = 0f;
    _flashTimer = 0f;
    _hasAttacked = false;

    Modulate = Colors.White;
    Visible = true;
    SetPhysicsProcess(true);
    SetDeferred("monitoring", false);
}`

const playerCode = `using Godot;

public partial class Player : CharacterBody2D, IDamageable
{
    [Export] public int MaxHealth { get; set; } = 100;
    [Export] public float Speed { get; set; } = 300f;
    [Export] public float Acceleration { get; set; } = 2200f;
    [Export] public float Friction { get; set; } = 2600f;
    [Export] public float JumpVelocity { get; set; } = -500f;
    [Export] public float Gravity { get; set; } = 1400f;
    [Export] public float CoyoteTime { get; set; } = 0.10f;
    [Export] public float JumpBufferTime { get; set; } = 0.12f;
    [Export] public float JumpCutMultiplier { get; set; } = 0.45f;
    [Export] public float AttackCooldown { get; set; } = 0.28f;
    [Export] public float SwingDuration { get; set; } = 0.14f;
    [Export] public float ShootCooldown { get; set; } = 0.22f;
    [Export] public float InvincibleTime { get; set; } = 0.8f;
    [Export] public float KnockbackUp { get; set; } = -240f;

    public int Health { get; private set; }
    public bool IsAlive => Health > 0;
    public bool IsInvincible => _invincibleTimer > 0f;

    private AnimatedSprite2D _sprite = null!;
    private AttackArea _attackArea = null!;
    private BulletPool? _bulletPool;

    private int _facing = 1;
    private float _coyoteTimer;
    private float _jumpBufferTimer;
    private float _attackTimer;
    private float _swingTimer;
    private float _shootTimer;
    private float _invincibleTimer;
    private bool _jumpConsumed;

    public override void _Ready()
    {
        Health = MaxHealth;
        _sprite = GetNode<AnimatedSprite2D>("AnimatedSprite2D");
        _attackArea = GetNode<AttackArea>("AttackArea");
    }

    // 由 Game 注入子弹池，避免硬编码节点路径
    public void SetBulletPool(BulletPool pool)
    {
        _bulletPool = pool;
    }

    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;

        TickTimers(dt);

        Vector2 velocity = Velocity;

        // ① 重力
        if (!IsOnFloor())
        {
            velocity.Y += Gravity * dt;
        }

        // ② 水平输入 + 平滑加减速
        float direction = Input.GetAxis("move_left", "move_right");
        if (direction != 0f)
        {
            velocity.X = Mathf.MoveToward(velocity.X, direction * Speed, Acceleration * dt);
            UpdateFacing(direction);
        }
        else
        {
            velocity.X = Mathf.MoveToward(velocity.X, 0f, Friction * dt);
        }

        // ③ 土狼时间 + 跳跃缓冲：两个窗口同时有效才起跳
        if (_jumpBufferTimer > 0f && _coyoteTimer > 0f)
        {
            velocity.Y = JumpVelocity;
            _jumpBufferTimer = 0f;
            _coyoteTimer = 0f;
            _jumpConsumed = true;
        }

        // ④ 上升途中松开跳跃键：截断上升速度（可变跳跃高度）
        if (Input.IsActionJustReleased("jump") && velocity.Y < 0f && _jumpConsumed)
        {
            velocity.Y *= JumpCutMultiplier;
            _jumpConsumed = false;
        }

        // ⑤ 近战挥击：开启判定框，持续 SwingDuration 秒
        if (Input.IsActionJustPressed("attack") && _attackTimer <= 0f)
        {
            _attackTimer = AttackCooldown;
            _swingTimer = SwingDuration;
            _attackArea.BeginSwing();
        }

        // ⑥ 远程射击：从对象池取子弹
        if (Input.IsActionJustPressed("shoot") && _shootTimer <= 0f && _bulletPool != null)
        {
            _shootTimer = ShootCooldown;
            Vector2 spawn = GlobalPosition + new Vector2(_facing * 28f, -8f);
            _bulletPool.Acquire(spawn, new Vector2(_facing, 0f), GetInstanceId());
        }

        // ⑦ 写回速度并移动
        Velocity = velocity;
        MoveAndSlide();

        // ⑧ 在地面上稳定站立后，才允许下一次跳跃
        if (IsOnFloor() && Velocity.Y >= 0f)
        {
            _jumpConsumed = false;
        }
    }

    public override void _Process(double delta)
    {
        // 无敌帧视觉提示：半透明闪烁
        if (_invincibleTimer > 0f)
        {
            _sprite.Modulate = new Color(1f, 1f, 1f, 0.45f);
        }
        else
        {
            _sprite.Modulate = Colors.White;
        }
    }

    private void TickTimers(float dt)
    {
        // 着地时充满土狼时间，离地后逐帧递减
        if (IsOnFloor()) _coyoteTimer = CoyoteTime;
        else _coyoteTimer -= dt;

        // 按下跳跃的瞬间写入缓冲
        if (Input.IsActionJustPressed("jump")) _jumpBufferTimer = JumpBufferTime;
        else _jumpBufferTimer -= dt;

        if (_attackTimer > 0f) _attackTimer -= dt;
        if (_shootTimer > 0f) _shootTimer -= dt;

        // 挥击判定持续时间
        if (_swingTimer > 0f)
        {
            _swingTimer -= dt;
            if (_swingTimer <= 0f)
            {
                _attackArea.EndSwing();
            }
        }

        if (_invincibleTimer > 0f) _invincibleTimer -= dt;
    }

    private void UpdateFacing(float direction)
    {
        int newFacing = direction < 0f ? -1 : 1;
        if (newFacing == _facing) return;

        _facing = newFacing;
        _sprite.FlipH = _facing < 0;

        // AttackArea 位于玩家中心，判定形状在子节点里向右偏移；
        // 用 Scale.X = -1 直接把判定框镜像到另一侧
        _attackArea.Scale = new Vector2(_facing, 1f);
    }

    public void TakeDamage(int amount, Vector2 knockback)
    {
        if (!IsAlive || _invincibleTimer > 0f) return;

        Health = Mathf.Max(0, Health - amount);
        _invincibleTimer = InvincibleTime;
        Velocity = new Vector2(knockback.X, KnockbackUp);
    }
}`

const gameCode = `using Godot;

public partial class Game : Node2D
{
    [Export] public PackedScene EnemyScene { get; set; } = null!;
    [Export] public float SpawnInterval { get; set; } = 1.5f;
    [Export] public int MaxEnemies { get; set; } = 8;

    private Player _player = null!;
    private BulletPool _bulletPool = null!;
    private Node2D _enemyContainer = null!;
    private Label _scoreLabel = null!;
    private Timer _spawnTimer = null!;

    private int _score;
    private int _enemyCount;

    public override void _Ready()
    {
        _player = GetNode<Player>("Player");
        _bulletPool = GetNode<BulletPool>("Bullets");
        _enemyContainer = GetNode<Node2D>("Enemies");
        _scoreLabel = GetNode<Label>("HUD/ScoreLabel");
        _spawnTimer = GetNode<Timer>("SpawnTimer");

        // 接线：让玩家拿到子弹池
        _player.SetBulletPool(_bulletPool);

        // 刷怪计时器
        _spawnTimer.WaitTime = SpawnInterval;
        _spawnTimer.Timeout += SpawnEnemy;
        _spawnTimer.Start();
    }

    private void SpawnEnemy()
    {
        if (_enemyCount >= MaxEnemies || EnemyScene == null) return;

        Enemy enemy = EnemyScene.Instantiate<Enemy>();
        enemy.Position = new Vector2(960f, 520f - GD.Randf() * 120f);
        enemy.SetTarget(_player);

        // 先连接信号，再 AddChild，避免极端情况下漏接
        enemy.Died += OnEnemyDied;
        enemy.TreeExited += OnEnemyExited;

        _enemyContainer.AddChild(enemy);
        _enemyCount++;
    }

    private void OnEnemyDied(Vector2 position, int score)
    {
        _score += score;
        _scoreLabel.Text = $"Score: {_score}";
    }

    private void OnEnemyExited()
    {
        _enemyCount--;
    }
}`

const runTerminal = `# 1. 编译 C# 项目（Godot 4 会自动调用 dotnet build）
dotnet build

# 2. 用 Godot 编辑器打开项目后按 F5 运行主场景
#    也可以用命令行指定主场景（路径按实际项目名调整）
godot --path . --main-scene res://scenes/Main.tscn

# 3. 排查 C# 编译问题：单独编译 csproj
dotnet build --nologo -v minimal`
</script>

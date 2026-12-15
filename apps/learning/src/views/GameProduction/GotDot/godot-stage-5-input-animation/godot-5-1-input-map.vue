<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🎮 InputMap：输入映射配置</h1>
          <p class="text-sm text-slate-500 mt-1">把「哪个键」翻译成「要做什么」——一个动作可以挂多个键，改键不用改代码</p>
        </div>
        <div class="flex items-center gap-3">
          <EditorLink file-path="apps/game/blitz/project.godot" label="📝 project.godot" :is-admin="userStore.isAdmin" />
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 5-1</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 InputMap
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          初学者最容易写成这样：<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">if Input.is_key_pressed(KEY_W)</code>。
          能跑，但马上会遇到三个问题：<strong>① 玩家想改键怎么办？② 手柄 / 鼠标也要触发同一个行为怎么办？③ 满屏
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">KEY_*</code> 常量散落在十几个脚本里，怎么查「跳跃到底绑了什么」？</strong>
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          InputMap 把「物理输入」和「游戏意图」拆成两层：键盘 / 鼠标 / 手柄只负责产生事件，
          游戏代码只问语义动作——<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">"jump"</code>、
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">"attack_light"</code>。
          一个动作可以同时绑 <strong>WASD 和方向键</strong>，也可以同时绑 <strong>键盘和鼠标左键</strong>；
          将来做改键界面，只需要改 InputMap，业务代码一行不动。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          InputMap ≈ 前端的<strong>快捷键注册表</strong>（VS Code 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">keybindings.json</code>）。
          业务代码监听的不是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">e.key === "w"</code>，而是
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">command: "editor.action.save"</code>。
          按键换了，命令名不变；一个命令也能挂多个组合键。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          InputMap 很像 Go 里的 <strong>路由表 / 命令注册表</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">http.HandleFunc("/save", handler)</code>
          把「URL 字符串」映射到「处理函数」，代码不关心请求从哪来；InputMap 把「动作名」映射到「按键事件」，
          游戏逻辑不关心玩家用的是键盘还是手柄。两者都在做同一件事：<strong>让调用方依赖稳定的名字，而不是易变的物理细节。</strong></p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          InputMap 像餐厅的<strong>菜单编号</strong>。后厨不关心客人说的是「三号」还是「那个面」，只认编号；
          前台换了菜单，只要编号对应的菜不变，后厨流程完全不用改。物理按键就是「客人怎么念」，动作名就是「编号」。</p>
        </aside>
      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>
          在项目设置里配置动作
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          打开 <strong>项目 → 项目设置 → 输入映射</strong>，新增动作名（建议全小写、下划线分隔），
          再给动作挂事件。保存后写入 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">project.godot</code> 的
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">[input]</code> 段。Blitz 的
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">map</code>（M 键）就是这样一条：
        </p>
        <div class="mb-4">
          <Code language="gdscript" :code="projectMapCode" title="project.godot — [input] 片段" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键字段只有三个：<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">physical_keycode</code>
          是<strong>物理键位</strong>（键盘上那个位置），<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">unicode</code>
          是<strong>布局相关</strong>的字符值，<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">deadzone</code>
          对键盘没意义、对摇杆有意义。<strong>做游戏优先用物理键位</strong>：AZERTY 键盘的 W 位置是 Z，
          用物理键位才能保证「左边那个键永远是向前」。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">physical_keycode</td><td class="px-4 py-2 border border-slate-200">键盘上的物理位置（与布局无关）</td><td class="px-4 py-2 border border-slate-200">WASD / 动作键一律用它</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">keycode</td><td class="px-4 py-2 border border-slate-200">当前布局下的字符键位</td><td class="px-4 py-2 border border-slate-200">只在「按字母」有意义的场景用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">unicode</td><td class="px-4 py-2 border border-slate-200">字符值，主要给文本输入</td><td class="px-4 py-2 border border-slate-200">动作键可以留 0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">deadzone</td><td class="px-4 py-2 border border-slate-200">模拟量死区（0~1）</td><td class="px-4 py-2 border border-slate-200">摇杆 0.2~0.5；键鼠无所谓</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 一个动作可以挂多条事件。</strong>Blitz 的
          <code class="bg-blue-100 px-1 rounded text-xs font-mono">move_left</code> 同时绑了 A 和 ←，
          <code class="bg-blue-100 px-1 rounded text-xs font-mono">attack_light</code> 同时绑了 J 和鼠标左键。
          游戏代码只写一次 <code class="bg-blue-100 px-1 rounded text-xs font-mono">is_action_pressed("move_left")</code>，就同时支持两套输入。</p>
        </aside>
      </section>

      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>
          在代码里读取动作
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三个最常用的 API，区别只在<strong>「问的是持续状态还是这一帧的边沿」</strong>：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">Input.is_action_pressed</td><td class="px-4 py-2 border border-slate-200">按住期间一直为真</td><td class="px-4 py-2 border border-slate-200">移动、蓄力、格挡</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Input.is_action_just_pressed</td><td class="px-4 py-2 border border-slate-200">按下的那一帧为真</td><td class="px-4 py-2 border border-slate-200">跳跃、施法、开面板</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">event.is_action_pressed</td><td class="px-4 py-2 border border-slate-200">事件本身是不是「按下」这个动作</td><td class="px-4 py-2 border border-slate-200">_input / _unhandled_input</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="gdscript" :code="readCode" title="player.gd — 逐帧移动 + 边沿跳跃（精简）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">get_vector()</code>：
          它把左右 / 上下两个动作合成一个归一化向量，斜向移动不会比直线快——手写
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">Vector2(ix, iy)</code>
          再做长度限制也能实现，但 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">get_vector()</code>
          顺带处理了死区和对称性，少一处自己维护的数学。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 键盘长按会「重复触发」。</strong>
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">InputEventKey.echo</code> 为真表示这是系统自动重复的按下事件。
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">is_action_pressed()</code> 默认会过滤 echo；
          若你直接比较 <code class="bg-amber-100 px-1 rounded text-xs font-mono">event.pressed</code>，长按就会每 30ms 触发一次
          ——「按住 J 连砍 20 刀」通常就是这么来的。</p>
        </aside>
      </section>

      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">4</span>
          运行时注册 / 改键
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          动作不必都写死在 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">project.godot</code>：
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">InputMap</code> 单例可以在启动时注册、
          也可以用来做改键界面。<strong>改键的本质就是「删掉旧事件，加上新事件」</strong>：
        </p>
        <div class="mb-4">
          <Code language="gdscript" :code="registerCode" title="rebind.gd — 代码注册 & 改键" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">action_erase_events()</code>
          只删事件、不删动作名，所以后面还能继续加；<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">action_add_event()</code>
          传的是一条 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">InputEvent</code>，
          键盘用 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">InputEventKey</code>，
          鼠标用 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">InputEventMouseButton</code>。
          <strong>运行时改动不写回 project.godot</strong>，需要自己存 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">ConfigFile</code> 或 JSON。
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 什么时候该代码注册？</strong>① 动作由关卡 / 武器动态生成；
          ② 内置一组「默认值 + 玩家覆盖」的改键系统；③ 测试里要临时模拟一个不存在的动作。
          其余情况优先用项目设置——<strong>配置能看到全集，代码注册散在运行时，三个月后没人记得有哪些动作。</strong></p>
        </aside>
      </section>

      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>
          实战：Blitz 的动作表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Blitz 把所有输入都收了动作名，一共 23 个：移动 4 个、战斗 8 个、面板 / 快捷 6 个、轮盘 3 个、调试 2 个
          （下表是常用项节选）。
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">main.gd</code> 只处理「打开界面」类动作，
          战斗动作由 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">player.gd</code> 在
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_physics_process</code> 里按帧读——
          两处都不出现任何 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">KEY_*</code> 常量。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">动作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">默认键</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">读取位置</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">move_left / right / up / down</td><td class="px-4 py-2 border border-slate-200">A D W S + 方向键</td><td class="px-4 py-2 border border-slate-200">player.gd 逐帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">attack_light / attack_heavy</td><td class="px-4 py-2 border border-slate-200">J / K + 鼠标左右键</td><td class="px-4 py-2 border border-slate-200">player.gd 逐帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">attack_skill / aura / sword_array</td><td class="px-4 py-2 border border-slate-200">U / I / O</td><td class="px-4 py-2 border border-slate-200">player.gd 逐帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">dash / block / jump</td><td class="px-4 py-2 border border-slate-200">空格 / Shift+L / C</td><td class="px-4 py-2 border border-slate-200">player.gd 逐帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">interact / loot_all</td><td class="px-4 py-2 border border-slate-200">E / F</td><td class="px-4 py-2 border border-slate-200">main.gd / 宝箱面板</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">bag / map</td><td class="px-4 py-2 border border-slate-200">B / <strong>M</strong></td><td class="px-4 py-2 border border-slate-200">main.gd _unhandled_input</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">wheel_skills / formations / items</td><td class="px-4 py-2 border border-slate-200">X / Z / V</td><td class="px-4 py-2 border border-slate-200">main.gd（按住 → 松开）</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-base font-semibold text-slate-700 mb-3 mt-5">案例：M 键舆图（v1.10）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          舆图是「按一下开 / 再按一下关」的开关，最稳的写法是：<strong>打开时由 main 的
          <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_unhandled_input</code> 管，
          关闭时由面板自己的 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_input</code> 管</strong>。
          面板的 CanvasLayer 设了 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">PROCESS_MODE_ALWAYS</code>，
          所以场景树暂停后它仍然收得到 M / Esc。
        </p>
        <div class="mb-4">
          <Code language="gdscript" :code="blitzMapCode" title="main.gd + map_panel.gd — 一键开关的模态面板" />
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 两个容易忽略的细节：</strong><br/>
          ① 面板打开时要把事件「吃掉」（<code class="bg-blue-100 px-1 rounded text-xs font-mono">set_input_as_handled()</code>），
          否则同一次按键会继续冒泡到 <code class="bg-blue-100 px-1 rounded text-xs font-mono">main._unhandled_input</code>，
          刚打开就被自己关掉；<br/>
          ② 开关类动作要<strong>在打开和关闭时读同一套守卫</strong>——舆图打开时禁止再开宝箱 / 储物袋 / 轮盘，
          否则两个模态面板叠在一起，输入谁先收到就变成运气问题。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>这等价于一个
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">useEffect</code> 里注册
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">keydown</code>、清理函数里
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">removeEventListener</code> 的 Modal。
          差别是 Godot 用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">set_input_as_handled()</code>
          代替 <code class="bg-purple-100 px-1 rounded text-xs font-mono">stopPropagation()</code>。</p>
        </aside>
      </section>

      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>
          常见错误
        </h2>
        <div class="mb-4">
          <Code language="gdscript" :code="pitfallsCode" title="input_map_pitfalls.gd" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>动作名拼错不会报错——<code class="bg-slate-100 px-1 rounded text-xs">is_action_pressed("jump")</code> 写成了 <code class="bg-slate-100 px-1 rounded text-xs">"jumo"</code>，只是永远为 false。用常量或自检列一遍动作名。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>在 <code class="bg-slate-100 px-1 rounded text-xs">_input</code> 里既处理又忘记 <code class="bg-slate-100 px-1 rounded text-xs">get_viewport().set_input_as_handled()</code>，导致「开面板那一下同时触发攻击」。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>用 <code class="bg-slate-100 px-1 rounded text-xs">Input.is_action_just_pressed()</code> 做「按住蓄力」——它只有一帧为真，蓄力值永远归零。持续状态要用 <code class="bg-slate-100 px-1 rounded text-xs">is_action_pressed()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>暂停后 UI 收不到键——检查 CanvasLayer 的 <code class="bg-slate-100 px-1 rounded text-xs">process_mode</code> 是不是 <code class="bg-slate-100 px-1 rounded text-xs">PROCESS_MODE_ALWAYS</code>。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 输入优先级要心里有数：</strong>
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">_input</code> → GUI（Control 的
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">gui_input</code>）→ <code class="bg-amber-100 px-1 rounded text-xs font-mono">_shortcut_input</code> →
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">_unhandled_key_input</code> →
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">_unhandled_input</code>。
          游戏操作放最后两级，才不会被 UI 抢走；UI 面板放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_input</code> 或
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">gui_input</code>，才能优先关闭自己。</p>
        </aside>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>InputMap 是「物理输入 → 语义动作」的映射表；业务代码只认动作名。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>游戏键位优先 <code class="bg-slate-100 px-1 rounded text-xs">physical_keycode</code>，一个动作可以挂多个键 / 鼠标。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>持续状态用 <code class="bg-slate-100 px-1 rounded text-xs">is_action_pressed</code>，一次性触发用 <code class="bg-slate-100 px-1 rounded text-xs">is_action_just_pressed</code> / 事件版 <code class="bg-slate-100 px-1 rounded text-xs">event.is_action_pressed</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>改键 = <code class="bg-slate-100 px-1 rounded text-xs">action_erase_events</code> + <code class="bg-slate-100 px-1 rounded text-xs">action_add_event</code>；运行时改动要自己持久化。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>模态面板：打开交给游戏层，关闭交给面板自己，并 <code class="bg-slate-100 px-1 rounded text-xs">set_input_as_handled()</code>。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 下一步：</strong>动作配好之后，真正的「怎么处理事件、怎么区分
          <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_input</code> 与 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_unhandled_input</code>」
          见下一节 <Link route="godot-5-2-input-handling" text="5-2 Input 单例与输入处理" animation="none" size="small" class="p-0! text-emerald-700! underline! font-normal! bg-transparent! border-none! inline!" />。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <RouterLink to="/GameProduction/GotDot/godot-stage-4-scenes-management/godot-4-9-file-access" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：文件读写</RouterLink>
        <RouterLink to="/GameProduction/GotDot/godot-stage-5-input-animation/godot-5-2-input-handling" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：Input 单例与输入处理 →</RouterLink>
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, EditorLink, Link, Nav } from 'components'
import { RouterLink } from 'vue-router'
import { useUserStore } from '@/stores/userProfle'

const userStore = useUserStore()

const navList = [
  { id: "sec-1", name: "为什么需要" },
  { id: "sec-2", name: "项目设置" },
  { id: "sec-3", name: "代码读取" },
  { id: "sec-4", name: "运行时注册" },
  { id: "sec-5", name: "🕹️ Blitz 实战" },
  { id: "sec-6", name: "常见错误" },
  { id: "sec-7", name: "小结" },
]

const projectMapCode = `; project.godot — [input] 段
; physical_keycode = 77 就是 M 键的物理位置
[input]

map={
"deadzone": 0.5,
"events": [Object(InputEventKey,"resource_local_to_scene":false,
"resource_name":"","device":-1,"window_id":0,
"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,
"meta_pressed":false,"pressed":false,
"keycode":0,"physical_keycode":77,"key_label":0,
"unicode":109,"location":0,"echo":false,"script":null)
]
}`

const readCode = `extends CharacterBody2D
class_name BlitzPlayer

const SPEED: float = 260.0
const JUMP_VELOCITY: float = -420.0

# ── 逐帧状态：按住多久就为真多久 ──
func _physics_process(delta: float) -> void:
    var input: Vector2 = Input.get_vector(
        "move_left", "move_right", "move_up", "move_down")
    velocity.x = input.x * SPEED

    # 一次性触发：只在按下的那一帧为真，长按不会连跳
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY

    move_and_slide()

# ── 事件层：这条事件是不是我要的动作 ──
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("interact"):
        try_open_chest()
        get_viewport().set_input_as_handled()   # 吃掉，别再冒泡`

const registerCode = `# === 1) 启动时注册一个动作 ===
func _ready() -> void:
    if not InputMap.has_action("screenshot"):
        InputMap.add_action("screenshot")
    var ev: InputEventKey = InputEventKey.new()
    ev.physical_keycode = KEY_F12
    InputMap.action_add_event("screenshot", ev)

# === 2) 改键：先清事件，再加新事件 ===
func rebind(action: StringName, key: Key) -> void:
    if not InputMap.has_action(action):
        return
    InputMap.action_erase_events(action)
    var ev: InputEventKey = InputEventKey.new()
    ev.physical_keycode = key
    InputMap.action_add_event(action, ev)

# === 3) 别忘了持久化 —— 运行时改动不会写回 project.godot ===
func save_bindings(path: String) -> void:
    var cfg: ConfigFile = ConfigFile.new()
    for action: StringName in InputMap.get_actions():
        var keys: Array = []
        for ev: InputEvent in InputMap.action_get_events(action):
            if ev is InputEventKey:
                keys.append((ev as InputEventKey).physical_keycode)
        cfg.set_value("keys", String(action), keys)
    cfg.save(path)`

const blitzMapCode = `# ── main.gd：打开由游戏层管 ──
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("map"):
        _toggle_map()

func _toggle_map() -> bool:
    if map_panel.is_open():
        map_panel.close()               # 关闭也走这里：M 是开关
        return true
    if loot_panel.is_open() or bag_panel.is_open() or wheel_panel.is_open():
        return false                    # 同一时间只允许一个模态
    map_panel.open(room_manager.discovered_rooms(), room_manager.current_id)
    _cancel_enemy_attacks()
    return true

# ── map_panel.gd：关闭由面板自己管 ──
func _ready() -> void:
    layer = 118
    process_mode = Node.PROCESS_MODE_ALWAYS   # 暂停后仍收键
    visible = false

func open(ids: Array[StringName], current_id: StringName) -> void:
    _discovered = ids.duplicate()
    _current_id = current_id
    visible = true
    _refresh()
    get_tree().paused = true

func close() -> void:
    visible = false
    get_tree().paused = false

func _input(event: InputEvent) -> void:
    if not _open:
        return
    if event.is_action_pressed("map") or event.is_action_pressed("ui_cancel"):
        close()
        get_viewport().set_input_as_handled()`

const pitfallsCode = `# ⚠️ 1. 动作名写错 → 静默失效，不报错
if Input.is_action_pressed("jumo"):    # ❌ 永远为假
    pass

# ⚠️ 2. 把「按下那一帧」当成「按住」
if Input.is_action_just_pressed("block"):   # ❌ 只触发一帧，格挡立刻松掉
    _start_block()

# ⚠️ 3. 直接用 event.pressed 比较 → 长按每 30ms 触发一次
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventKey and event.pressed:   # ❌ 没过滤 echo
        cast_skill()
    # ✅ 用动作版：内部会过滤 echo
    if event.is_action_pressed("attack_skill"):
        cast_skill()

# ⚠️ 4. 面板打开了但没吃事件 → 同一下按键又触发游戏动作
if event.is_action_pressed("map"):
    open_map()
    get_viewport().set_input_as_handled()   # ✅ 必须

# ⚠️ 5. 暂停后 UI 收不到输入 → 检查 process_mode
func _ready() -> void:
    process_mode = Node.PROCESS_MODE_ALWAYS`
</script>

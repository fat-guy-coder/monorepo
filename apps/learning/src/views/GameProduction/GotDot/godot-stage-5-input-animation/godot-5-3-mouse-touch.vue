<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🖱️ 鼠标事件与触屏手势</h1>
          <p class="text-sm text-slate-500 mt-1">InputEventMouseMotion / Button / ScreenTouch / Drag —— 从事件到扇区命中</p>
        </div>
        <div class="flex items-center gap-3">
          <EditorLink file-path="apps/game/blitz/scripts/ui/wheel_panel.gd" label="📝 wheel_panel.gd" :is-admin="userStore.isAdmin" />
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 5-3</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <section id="sec-flow" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📐</span>
          结构总览：一次点击经过哪些层
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          鼠标/触屏事件和键盘事件走的是<strong>同一条派发链</strong>，只是多了一层 GUI 命中测试。
          理解顺序，才能决定该在 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_input</code>
          还是 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_gui_input</code> 里接。
        </p>
        <svg viewBox="0 0 860 220" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <marker id="mt-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
              <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8" />
            </marker>
          </defs>
          <rect x="20" y="80" width="130" height="52" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="85" y="100" text-anchor="middle" font-size="13" font-family="monospace" fill="#ffffff">OS 事件</text>
          <text x="85" y="118" text-anchor="middle" font-size="11" font-family="monospace" fill="#cffafe">鼠标 / 触屏</text>

          <rect x="190" y="80" width="130" height="52" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="255" y="100" text-anchor="middle" font-size="13" font-family="monospace" fill="#ffffff">Viewport</text>
          <text x="255" y="118" text-anchor="middle" font-size="11" font-family="monospace" fill="#cffafe">换算成视口坐标</text>

          <rect x="360" y="30" width="150" height="52" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="435" y="50" text-anchor="middle" font-size="13" font-family="monospace" fill="#ffffff">_input()</text>
          <text x="435" y="68" text-anchor="middle" font-size="11" font-family="monospace" fill="#cffafe">所有节点，最先到</text>

          <rect x="360" y="130" width="150" height="52" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="435" y="150" text-anchor="middle" font-size="13" font-family="monospace" fill="#ffffff">GUI 命中测试</text>
          <text x="435" y="168" text-anchor="middle" font-size="11" font-family="monospace" fill="#cffafe">_gui_input / 信号</text>

          <rect x="560" y="80" width="150" height="52" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="635" y="100" text-anchor="middle" font-size="13" font-family="monospace" fill="#ffffff">_unhandled_input</text>
          <text x="635" y="118" text-anchor="middle" font-size="11" font-family="monospace" fill="#cffafe">没人处理才到这里</text>

          <rect x="750" y="80" width="90" height="52" rx="8" fill="#e2e8f0" stroke="#94a3b8" stroke-width="2" />
          <text x="795" y="100" text-anchor="middle" font-size="12" font-family="monospace" fill="#334155">丢弃</text>
          <text x="795" y="118" text-anchor="middle" font-size="10" font-family="monospace" fill="#64748b">或物理拾取</text>

          <line x1="150" y1="106" x2="188" y2="106" stroke="#94a3b8" stroke-width="2" marker-end="url(#mt-arr)" />
          <line x1="320" y1="106" x2="358" y2="70" stroke="#94a3b8" stroke-width="2" marker-end="url(#mt-arr)" />
          <line x1="435" y1="82" x2="435" y2="128" stroke="#94a3b8" stroke-width="2" marker-end="url(#mt-arr)" />
          <line x1="510" y1="106" x2="558" y2="106" stroke="#94a3b8" stroke-width="2" marker-end="url(#mt-arr)" />
          <line x1="710" y1="106" x2="748" y2="106" stroke="#94a3b8" stroke-width="2" marker-end="url(#mt-arr)" />
          <text x="445" y="112" font-size="10" font-family="monospace" fill="#64748b">未消化</text>
        </svg>
        <p class="text-xs text-slate-400 mt-2">关键规则：任何一层调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">set_input_as_handled()</code> 之后，后面所有层都不再收到这个事件。</p>
      </section>

      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>
          四类鼠标 / 触屏事件
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border font-semibold text-slate-700">事件类</th>
                <th class="px-4 py-2 border font-semibold text-slate-700">什么时候来</th>
                <th class="px-4 py-2 border font-semibold text-slate-700">常用字段</th>
                <th class="px-4 py-2 border font-semibold text-slate-700">前端对应</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">InputEventMouseMotion</td>
                <td class="px-4 py-2 border">指针移动（每帧一次）</td>
                <td class="px-4 py-2 border font-mono text-xs">position / relative</td>
                <td class="px-4 py-2 border font-mono text-xs">mousemove</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">InputEventMouseButton</td>
                <td class="px-4 py-2 border">按下 / 松开 / 滚轮</td>
                <td class="px-4 py-2 border font-mono text-xs">button_index / pressed</td>
                <td class="px-4 py-2 border font-mono text-xs">mousedown / mouseup / wheel</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">InputEventScreenTouch</td>
                <td class="px-4 py-2 border">手指按下 / 抬起</td>
                <td class="px-4 py-2 border font-mono text-xs">index / position / pressed</td>
                <td class="px-4 py-2 border font-mono text-xs">touchstart / touchend</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">InputEventScreenDrag</td>
                <td class="px-4 py-2 border">手指滑动</td>
                <td class="px-4 py-2 border font-mono text-xs">index / position / relative</td>
                <td class="px-4 py-2 border font-mono text-xs">touchmove</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4"><Code language="gdscript" :code="mouseCode" title="鼠标三种事件（单文件可直接跑）" /></div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br />
          Godot 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">_input(event)</code> 就像给 <code class="bg-purple-100 px-1 rounded text-xs font-mono">window</code>
          挂了一个<strong>捕获阶段的 pointer 监听器</strong>：所有事件都先经过它。区别是前端一个事件冒泡完就结束，Godot 是
          <strong>每个节点各调一次 _input</strong>，谁先调 <code class="bg-purple-100 px-1 rounded text-xs font-mono">set_input_as_handled()</code>
          谁终止派发。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br />
          事件派发链很像 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.ServeMux</code> 中间件：
          请求（事件）依次经过全局中间件（_input）、路由匹配（GUI 命中）、最终 handler（按钮信号）。
          调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">set_input_as_handled()</code> 相当于中间件直接写了响应、
          不再 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Next()</code> —— 后面的 handler 根本不会被调用。</p>
        </aside>
      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>
          三个入口怎么选：_input / _gui_input / _unhandled_input
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border font-semibold text-slate-700">入口</th>
                <th class="px-4 py-2 border font-semibold text-slate-700">适合</th>
                <th class="px-4 py-2 border font-semibold text-slate-700">Blitz 用例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">_input(event)</td>
                <td class="px-4 py-2 border">全局快捷键、模态面板、暂停时仍要收的事件</td>
                <td class="px-4 py-2 border">轮盘 X/Z/V 呼出、鼠标悬停扇区</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">_gui_input(event)</td>
                <td class="px-4 py-2 border">单个 Control 自己的点击 / 拖拽</td>
                <td class="px-4 py-2 border">将来做可拖拽的技能槽</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border font-mono text-xs">_unhandled_input(event)</td>
                <td class="px-4 py-2 border">UI 没吃掉的游戏输入</td>
                <td class="px-4 py-2 border">走位 / 攻击 / 跳跃</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Control 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">mouse_filter</code>
          默认是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">STOP</code>（只有 Label 默认 IGNORE）。
          一块看不见的 ColorRect 铺在屏幕上，鼠标划过时就会把事件吃掉，导致下层按钮点不到 ——
          纯装饰控件记得设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MOUSE_FILTER_IGNORE</code>。</p>
        </aside>
      </section>

      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>
          坐标三连：event.position → local → 扇区
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          鼠标事件里的 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">position</code>
          是<strong>视口坐标</strong>（左上角原点），不是你某个 Control 的局部坐标。做命中检测时必须先减掉控件的
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">global_position</code>，
          再相对控件中心算极坐标。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="coordCode" title="视口坐标 → 控件局部坐标" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_gui_input</code>
          和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Control._draw()</code> 里，坐标<strong>已经是局部的</strong>；
          在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_input</code> 里才是视口坐标。同一个事件在两处的 position 含义不同，这是最常见的混淆点。</p>
        </aside>
      </section>

      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战 ①：鼠标位置 → 轮盘扇区（Blitz v1.4）
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          圆环轮盘的命中检测只有两步：<strong>半径判断</strong>（在不在环上）+ <strong>角度量化</strong>
          （落在第几个等分扇区）。不需要任何 Area2D，也不需要给每个扇区建节点。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="hitTestCode" title="wheel_panel.gd — _index_at()" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          两个细节值得记：<code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">atan2(d.y, d.x)</code>
          返回的是「右方向为 0、逆时针为正」，而轮盘第 0 格在<strong>正上方</strong>，所以要
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">+ PI/2</code>；
          角度除步长后要 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">round()</code> 再
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">posmod()</code>，因为负角度会算出负数下标。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>自助餐拿菜时你说「三点钟方向那盘」，
          服务员不需要知道盘子坐标，只要知道<strong>方向 + 距离</strong>。轮盘的扇区就是「钟表方向」的量化版本：
          先看距离是不是在环宽内，再看方向落在哪个 60° 扇区。</p>
        </aside>
        <p class="text-slate-600 mb-3 leading-relaxed">
          绘制端也全部是数学：扇区 = 内弧采样点 + 外弧反向采样点组成的多边形，最后交给
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">draw_colored_polygon()</code>。
          详见 <Link route="godot-2-3-node2d-basics" text="2-3 的轮盘扇区实战" animation="none" size="small" class="p-0! text-blue-700! underline! font-normal! bg-transparent! border-none! inline!" />。
        </p>
      </section>

      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战 ②：按住呼出 → 松开施放（PUBG / 大表哥式）
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          要点不是「按下就放」，而是<strong>松开时才结算</strong>。程序要做三件事：
          打开时记下热键是否还按着（<code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">_hold_mode</code>）、
          记录打开时刻、每帧检查热键是否已松开。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="holdReleaseCode" title="wheel_panel.gd — 长按松开即施放" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>快速点按（&lt;220ms）</strong>：当作「打开轮盘」，不关，留给鼠标左键 / 数字键 / E 确认。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>长按后松开</strong>：有选中扇区就施放并关闭；没选（指在中心）就当作取消。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>key echo 必须吞掉</strong>：按住热键时系统会以重复频率发 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">echo</code> 事件，不拦会把轮盘反复开合。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 暂停中的输入：</strong>如果面板会
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">get_tree().paused = true</code>（如宝箱 / 储物袋），
          普通节点的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_process</code> 会停，所以面板所在的
          CanvasLayer 必须设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">process_mode = PROCESS_MODE_ALWAYS</code>，
          否则松开热键的那一下永远检测不到 —— 轮盘会卡在屏幕上。
          <br/><strong>Blitz v1.6 起轮盘不暂停</strong>（开轮也是博弈），但这条约定仍适用于宝箱/储物袋，
          也是面板类 UI 的通用保险。</p>
        </aside>
      </section>

      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">6</span>
          触屏：ScreenTouch / ScreenDrag
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          触屏事件<strong>不会</strong>自动变成鼠标事件。要做手机版，轮盘可以直接复用同一套扇区命中逻辑，
          只是把「悬停」换成「手指拖动」——手指当前位置就是指针位置。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="touchCode" title="触屏驱动同一个轮盘" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 手势说明：</strong>Godot 没有内置 pinch / rotate 手势识别器；
          多指手势要自己用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">InputEventScreenTouch.index</code>
          同时跟踪两根手指的距离与夹角。单指拖动直接用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">InputEventScreenDrag</code> 就够。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>触屏的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">index</code>
          很像 Go 里每个连接独有的 goroutine 上下文 —— 多指同时操作时，每个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">index</code>
          是一条独立的事件流，不能把两根手指的位置混在同一个变量里。</p>
        </aside>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>
          常见错误
        </h2>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 在 _input 里直接用 position 当控件坐标：</strong>它是视口坐标。
          控件不在原点时，命中会整体偏移一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">global_position</code>。
          先减位置再算。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 忘了 set_input_as_handled()：</strong>轮盘开着时鼠标点击会同时打到下层
          游戏世界（攻击、拾取）。模态面板必须吃掉自己的事件。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 用 angle 直接除却不 posmod：</strong>左边半圈的角度是负数，
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">int(round(a / step))</code> 会得到负下标，数组访问直接崩。
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">posmod()</code> 把它转回 0..n-1。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 暂停 + 忘了 PROCESS_MODE_ALWAYS：</strong>面板的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_process</code>
          不跑，松开检测失效，轮盘永远关不掉 —— 玩家会以为游戏卡死。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 以为 <code class="bg-amber-100 px-1 rounded text-xs font-mono">paused = true</code> 就安全了：</strong>
          暂停只冻结<strong>时间</strong>，不会取消敌人已经起手的招。敌人的刀冻在半空，一关面板时间恢复，
          那半刀立刻落下来。打开<strong>会暂停的</strong>面板（宝箱 / 储物袋）时要主动把进行中的敌人动作收回
          （先把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AttackArea.monitoring</code> 关掉，
          再 <code class="bg-amber-100 px-1 rounded text-xs font-mono">queue_free()</code>），并给一小段冷却让敌人重新起手。
          见 <code class="bg-amber-100 px-1 rounded text-xs font-mono">enemy.cancel_attack_for_pause()</code>。
          <br/><strong>另一条路是干脆不暂停：</strong>Blitz v1.6 的轮盘就选了这条 —— 风险留给玩家，
          但也因此<strong>不能</strong>收回敌人的招（那就等于白送免伤）。两种做法二选一，不要混。</p>
        </aside>
      </section>

      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>鼠标 / 触屏事件走「_input → GUI 命中 → _unhandled_input」，谁 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">set_input_as_handled()</code> 谁终止派发。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">_input</code> 里是视口坐标，<code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">_gui_input</code> / <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">_draw()</code> 里是局部坐标。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>圆环命中 = <strong>半径区间</strong> + <strong>角度量化</strong>（atan2 → round → posmod），不需要 Area2D。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>按住-松开交互要分开处理「快速点按」和「长按松开」，并吞掉 key echo。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>模态面板：<code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">PROCESS_MODE_ALWAYS</code> + 单一 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">close()</code> 解暂停出口。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>暂停只冻结时间，<strong>不会</strong>取消敌人已起手的招 —— 会暂停的面板（宝箱/储物袋）要主动收招 + 短冷却；不暂停的轮盘（Blitz v1.6）则把这份风险留给玩家。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>触屏不会自动变鼠标事件；多指按 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">index</code> 分开跟踪。</span></li>
        </ul>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <RouterLink to="/GameProduction/GotDot/godot-stage-5-input-animation/godot-5-2-input-handling" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：Input 与输入处理</RouterLink>
        <RouterLink to="/GameProduction/GotDot/godot-stage-5-input-animation/godot-5-4-keyboard-shortcuts" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：键盘快捷键 →</RouterLink>
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, EditorLink, Link } from 'components'
import { RouterLink } from 'vue-router'
import { useUserStore } from '@/stores/userProfle'

const userStore = useUserStore()

const navList = [
  { id: "sec-flow", name: "事件派发链" },
  { id: "sec-1", name: "四类事件" },
  { id: "sec-2", name: "三个入口" },
  { id: "sec-3", name: "坐标三连" },
  { id: "sec-4", name: "轮盘扇区命中" },
  { id: "sec-5", name: "按住-松开" },
  { id: "sec-6", name: "触屏" },
  { id: "sec-7", name: "常见错误" },
  { id: "sec-8", name: "小结" },
]

const mouseCode = `extends Node2D

func _input(event: InputEvent) -> void:
    # 1. 指针移动: 每帧一次, relative 是这一帧的位移量
    if event is InputEventMouseMotion:
        var motion: InputEventMouseMotion = event
        print("移到 ", motion.position, " 位移 ", motion.relative)

    # 2. 按键: pressed 区分按下/松开, button_index 区分左/右/中/滚轮
    if event is InputEventMouseButton and event.pressed:
        var btn: InputEventMouseButton = event
        match btn.button_index:
            MOUSE_BUTTON_LEFT:
                print("左键按下 @", btn.position)
            MOUSE_BUTTON_WHEEL_UP:
                print("滚轮上滚")

    # 3. 触屏: 和鼠标是两套事件, 不会互相转换
    if event is InputEventScreenTouch and event.pressed:
        print("手指 ", event.index, " 按下")

# 输出 (点一下左键):
# 移到 (640, 360) 位移 (0, 1)
# 左键按下 @(640, 360)`

const coordCode = `# ⚠️ _input 里的 position 是**视口坐标** (屏幕左上角为原点)
func _input(event: InputEvent) -> void:
    if event is InputEventMouseMotion and _open:
        # ① 减掉控件的 global_position → 控件局部坐标
        var local: Vector2 = event.position - _view.global_position
        # ② 再减掉控件中心 → 以控件中心为原点的向量
        var d: Vector2 = local - _view.size * 0.5
        # ③ 现在 d 的极坐标就是「鼠标在轮盘的哪个方向、多远」
        var r: float = d.length()
        var a: float = atan2(d.y, d.x)`

const hitTestCode = `# wheel_panel.gd — 鼠标位置 → 扇区下标
func _index_at(viewport_pos: Vector2) -> int:
    if _slots.is_empty() or _view == null:
        return -1

    var local: Vector2 = viewport_pos - _view.global_position
    var d: Vector2 = local - _view.size * 0.5
    var r: float = d.length()

    # ① 半径: 环宽之外返回 -1 (不抢事件, 中心详情区不算点击)
    if r < RING_INNER - 12.0 or r > RING_OUTER + 26.0:
        return -1

    # ② 角度量化: 6 格时每格 60°
    var step: float = TAU / float(_slots.size())
    var a: float = atan2(d.y, d.x) + PI * 0.5   # 0 = 正上方
    var idx: int = int(round(a / step))
    return posmod(idx, _slots.size())            # 负角度 → 0..n-1

# 自检 (6 格轮盘, step = 60°):
# 正上方 (0,-1) → a=0     → idx=0
# 正右方 (1, 0) → a=PI/2  → idx=2 (正好落在 1/2 扇区边界, round 取后者)
# 正下方 (0, 1) → a=PI    → idx=3`

const holdReleaseCode = `# wheel_panel.gd — 按住热键呼出, 松开施放
var _selected: int = -1      # -1 = 还没选任何扇区
var _hold_mode: bool = false # 打开时热键是否还按着
var _opened_ms: int = 0
const TAP_MS: int = 220      # 短于它算「点开轮盘」

func open(mode: int, entries: Array, toggle_action: String) -> void:
    _selected = -1
    _hold_mode = toggle_action != "" and Input.is_action_pressed(toggle_action)
    _opened_ms = Time.get_ticks_msec()
    # v1.6: 轮盘不暂停场景树 —— 开轮挨刀是玩家要的博弈。
    # 只有宝箱/储物袋这类「读列表」的面板才 paused = true。

func _process(_delta: float) -> void:
    if not _open or not _hold_mode or _toggle_action == "":
        return
    if Input.is_action_pressed(_toggle_action):
        return                      # 还按着, 继续等

    var held_ms: int = Time.get_ticks_msec() - _opened_ms
    var has_target: bool = _selected >= 0 and String(_slots[_selected].get("id", &"")) != ""

    if has_target:                  # 长按 + 选中 → 松开即施放
        _hold_mode = false
        if not activate_selected():
            close()
        return
    if held_ms >= TAP_MS:           # 长按但没选 → 取消
        _hold_mode = false
        close()
        return
    _hold_mode = false              # 快速点按 → 留在屏幕上等鼠标/键盘

func _input(event: InputEvent) -> void:
    # ⚠️ 按住热键会持续产生 echo, 必须吞掉, 否则轮盘反复开合
    if event is InputEventKey and (event as InputEventKey).echo:
        if _toggle_action != "" and event.is_action_pressed(_toggle_action):
            get_viewport().set_input_as_handled()
        return`

const touchCode = `# 触屏直接复用同一套扇区命中: 手指位置就是指针位置
func _input(event: InputEvent) -> void:
    if not _open:
        return

    if event is InputEventScreenTouch and event.pressed:
        var idx: int = _index_at(event.position)   # 同一份数学
        if idx >= 0:
            select(idx)
            activate_selected()
        get_viewport().set_input_as_handled()
        return

    if event is InputEventScreenDrag:
        var idx: int = _index_at(event.position)
        if idx >= 0 and idx != _selected:
            select(idx)                            # 手指滑到哪高亮哪
        get_viewport().set_input_as_handled()

# 多指: index 是每根手指的编号, 0 / 1 / 2...
# 不要用单个变量记「手指位置」, 要按 index 分开存`
</script>

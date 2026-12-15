<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200"><div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between"><div><h1 class="text-2xl font-bold text-slate-800">Control 基类</h1><p class="text-sm text-slate-500 mt-1">锚点与边距——Godot UI 的布局基石</p></div><div class="flex items-center gap-3"><EditorLink file-path="apps/game/blitz/scripts/main.gd" label="📝 main.gd (HUD)" :is-admin="userStore.isAdmin" /><span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 3-1</span></div></div></header>
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6"><Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <section id="sec-overview" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📐</span>结构总览：Control 继承树</h2>
        <p class="text-slate-600 mb-4 leading-relaxed">Godot 的 <strong>所有 UI 节点</strong>都最终继承自 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">Control</code>。学会 Control，就拿到了整棵 UI 树的"公共 API"——位置、大小、锚点、信号、样式覆盖。</p>
        <svg viewBox="0 0 860 300" class="w-full h-auto" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <marker id="ctl-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
              <path d="M 0 0 L 10 5 L 0 10 z" fill="#94a3b8" />
            </marker>
          </defs>

          <!-- 连线：Control → 大类 -->
          <line x1="430" y1="82" x2="165" y2="140" stroke="#94a3b8" stroke-width="2" marker-end="url(#ctl-arr)" />
          <line x1="430" y1="82" x2="425" y2="140" stroke="#94a3b8" stroke-width="2" marker-end="url(#ctl-arr)" />
          <line x1="430" y1="82" x2="625" y2="140" stroke="#94a3b8" stroke-width="2" marker-end="url(#ctl-arr)" />
          <line x1="430" y1="82" x2="765" y2="140" stroke="#94a3b8" stroke-width="2" marker-end="url(#ctl-arr)" />

          <!-- 根节点 Control -->
          <rect x="340" y="36" width="180" height="46" rx="8" fill="#06b6d4" stroke="#0891b2" stroke-width="2" />
          <text x="430" y="52" text-anchor="middle" dominant-baseline="central" font-size="16" font-family="monospace" font-weight="bold" fill="#ffffff">Control 基类</text>
          <text x="430" y="70" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#cffafe">锚点 · 偏移 · 信号 · 样式</text>

          <!-- 四大类 -->
          <rect x="100" y="150" width="130" height="40" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="165" y="170" text-anchor="middle" dominant-baseline="central" font-size="13" font-family="monospace" fill="#ffffff">Container 布局</text>
          <rect x="360" y="150" width="130" height="40" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="425" y="170" text-anchor="middle" dominant-baseline="central" font-size="13" font-family="monospace" fill="#ffffff">BaseButton 按钮</text>
          <rect x="560" y="150" width="130" height="40" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="625" y="170" text-anchor="middle" dominant-baseline="central" font-size="13" font-family="monospace" fill="#ffffff">Label 文本</text>
          <rect x="700" y="150" width="130" height="40" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="765" y="170" text-anchor="middle" dominant-baseline="central" font-size="13" font-family="monospace" fill="#ffffff">Panel 面板</text>

          <!-- 连线：大类 → 具体控件 -->
          <line x1="165" y1="190" x2="105" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="165" y1="190" x2="165" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="165" y1="190" x2="225" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="425" y1="190" x2="385" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="425" y1="190" x2="445" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="425" y1="190" x2="505" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="625" y1="190" x2="585" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="625" y1="190" x2="645" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="765" y1="190" x2="745" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />
          <line x1="765" y1="190" x2="805" y2="238" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#ctl-arr)" />

          <!-- 具体控件（叶子） -->
          <rect x="65" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="105" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">HBox</text>
          <rect x="125" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="165" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">VBox</text>
          <rect x="185" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="225" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">Grid</text>
          <rect x="345" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="385" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">Button</text>
          <rect x="405" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="445" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">CheckBox</text>
          <rect x="465" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="505" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">MenuBtn</text>
          <rect x="545" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="585" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">Label</text>
          <rect x="605" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="645" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">RichText</text>
          <rect x="705" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="745" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">Panel</text>
          <rect x="765" y="244" width="80" height="32" rx="6" fill="#06b6d4" stroke="#0891b2" stroke-width="1.5" />
          <text x="805" y="260" text-anchor="middle" dominant-baseline="central" font-size="11" font-family="monospace" fill="#ffffff">ColorRect</text>
        </svg>
        <p class="text-xs text-slate-400 mt-2">所有 UI 节点都继承自 Control——共享 position/size、锚点、mouse 信号、主题覆盖等基础能力。</p>
      </section>

      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🖼️</span>Control = UI 节点的基类</h2>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>Control ≈ <strong>CSS 的 div</strong>——所有 UI 元素的根。它有<strong>锚点（Anchor）≈ top/left/right/bottom</strong>、<strong>边距（Margin / Offset）≈ margin/padding</strong>、<strong>大小标志 ≈ width/height</strong>。如果你会 CSS Flexbox，Control 的锚点系统就是同一套思维。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 语法类比：TS / Python / GDScript 三语对照</strong><br/>
        <strong>TS:</strong> <code class="bg-purple-100 px-1 rounded text-xs font-mono">el.style.left = '50%' // CSS 定位</code><br/>
        <strong>Python:</strong> <code class="bg-purple-100 px-1 rounded text-xs font-mono">widget.place(relx=0.5, y=0) # tkinter 相对定位</code><br/>
        <strong>GDScript:</strong> <code class="bg-purple-100 px-1 rounded text-xs font-mono">anchor_left = 0.5 # 相对父容器 50%</code><br/>
        关键差异：CSS 定位基于<strong>文档流 + 像素</strong>，Godot 锚点基于<strong>父容器百分比 + 像素偏移</strong>，容器会按锚点自动重排。</p></aside>
        <p class="text-slate-600 leading-relaxed">Godot 的所有 UI 节点（Button、Label、Panel、ScrollContainer 等）都继承自 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-sm font-mono">Control</code>。Control 的布局系统基于<strong>锚点 + 偏移</strong>——理解了这个就等于理解了整个 UI 系统。</p>
      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>锚点（Anchor）——控制元素如何跟随父容器</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">锚点定义了 Control 的<strong>四条边到父容器四条边的"绑定关系"</strong>。四个锚点值（left/top/right/bottom）范围 0~1，表示距离父容器对应边的百分比。</p>
        <div class="overflow-x-auto mb-4"><table class="w-full text-sm border-collapse"><thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border font-semibold text-slate-700">锚点设置</th><th class="px-4 py-2 border font-semibold text-slate-700">效果</th><th class="px-4 py-2 border font-semibold text-slate-700">前端类比</th></tr></thead><tbody class="text-slate-600"><tr><td class="px-4 py-2 border font-mono text-xs">(0,0)-(0,0)</td><td class="px-4 py-2 border">固定在左上角，大小不变</td><td class="px-4 py-2 border font-mono text-xs">position:absolute; left:0; top:0</td></tr><tr><td class="px-4 py-2 border font-mono text-xs">(0,0)-(1,1)</td><td class="px-4 py-2 border"><strong>铺满整个父容器</strong>（全屏）</td><td class="px-4 py-2 border font-mono text-xs">width:100%; height:100%</td></tr><tr><td class="px-4 py-2 border font-mono text-xs">(0.5,0)-(0.5,1)</td><td class="px-4 py-2 border">固定在水平中央，高度拉伸</td><td class="px-4 py-2 border font-mono text-xs">left:50%; width:auto</td></tr><tr><td class="px-4 py-2 border font-mono text-xs">(1,0)-(1,1)</td><td class="px-4 py-2 border">固定在右侧，高度拉伸</td><td class="px-4 py-2 border font-mono text-xs">position:fixed; right:0</td></tr></tbody></table></div>
        <div class="mb-4"><Code language="gdscript" :code="presetCode" title="set_anchors_preset.gd" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"><p class="text-sm text-blue-800"><strong>💡 可视化操作：</strong>在编辑器中选中 Control → Inspector → Layout 菜单 → 选择预设锚点（如"Full Rect"全屏、"Center Top"顶部居中）。也可以手动拖拽锚点——编辑器左上角的绿色小点。</p></aside>
      </section>

      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>边距（Offset/Margin）——from 锚点到实际位置</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">锚点定义了"理论上在哪里"，<strong>偏移量</strong>定义了"实际在哪里"。四个偏移（offset_left/top/right/bottom）是从<strong>对应锚点</strong>到实际边的像素距离。正值向中心缩小，负值向外扩大。</p>
        <div class="mb-4"><Code language="gdscript" :code="anchorCode" title="control_anchor.gd" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"><p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>只有当四条锚点值<strong>全部相等</strong>时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">position/size</code> 属性才是"可写"的。一旦锚点被拉成两两不同（如 (0,0)-(1,1) 全屏），位置就由锚点+偏移决定，直接设 position 不会生效——改 offset 才对。</p></aside>
      </section>

      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>Size Flags——控制大小行为</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">当 Control 放在 <strong>Container</strong> 里时，size/position 会被容器接管，改由 <strong>size_flags_horizontal / size_flags_vertical</strong> 决定如何分配空间。≈ CSS flex 的 grow/shrink。</p>
        <div class="overflow-x-auto mb-4"><table class="w-full text-sm border-collapse"><thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border font-semibold text-slate-700">标志</th><th class="px-4 py-2 border font-semibold text-slate-700">效果</th><th class="px-4 py-2 border font-semibold text-slate-700">CSS 类比</th></tr></thead><tbody class="text-slate-600"><tr><td class="px-4 py-2 border font-mono text-xs">SIZE_FILL</td><td class="px-4 py-2 border">填充父容器剩余空间</td><td class="px-4 py-2 border font-mono text-xs">flex-grow: 1</td></tr><tr><td class="px-4 py-2 border font-mono text-xs">SIZE_EXPAND</td><td class="px-4 py-2 border">扩展父容器大小（推动父容器变大）</td><td class="px-4 py-2 border font-mono text-xs">flex: 1 1 auto</td></tr><tr><td class="px-4 py-2 border font-mono text-xs">SIZE_SHRINK_CENTER</td><td class="px-4 py-2 border">收缩到内容大小并居中</td><td class="px-4 py-2 border font-mono text-xs">justify-content: center</td></tr><tr><td class="px-4 py-2 border font-mono text-xs">SIZE_SHRINK_END</td><td class="px-4 py-2 border">收缩到内容大小并靠右/底部</td><td class="px-4 py-2 border font-mono text-xs">justify-content: flex-end</td></tr></tbody></table></div>
        <div class="mb-4"><Code language="gdscript" :code="sizeCode" title="control_size.gd" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"><p class="text-sm text-blue-800"><strong>💡 经验：</strong>不想被容器压缩太小就用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">custom_minimum_size</code>（等价于 CSS 的 min-width）。</p></aside>
      </section>

      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>实战：Blitz HUD——代码里摆 UI</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">Blitz 的 HUD（100 血条 / 精力条 / 行囊 / 快捷栏 / 技能与阵法冷却条）全部用代码创建。核心是 <strong>CanvasLayer + Control</strong>：CanvasLayer 让 UI 永远渲染在最上层（不随相机移动），Control 的 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">position/size</code> 直接给出绝对坐标。因为 HUD 不需要缩放适配，直接用像素坐标最简单。</p>
        <div class="mb-4"><Code language="gdscript" :code="blitzCode" title="main.gd — _create_ui() (精简)" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 什么时候用锚点，什么时候直接写像素？</strong>HUD 想铺满全屏或跟随窗口缩放→用锚点；固定大小的小元素（分数、血条、冷却条）→直接 position/size 更直观。Blitz 是固定 1280×720，所以两种都行。</p></aside>
        <h3 class="text-base font-semibold text-slate-700 mb-3 mt-5">v1.4 补充：100 血条与模态轮盘</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">同一套 Control 知识在 v1.4 又用了两次：<strong>血条</strong>是一块固定位置的 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">Control</code>，在 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">_draw()</code> 里画底槽 / 填充 / 刻度 / 残影；<strong>轮盘</strong>则是一个铺满全屏的 CanvasLayer，里面放一个 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">560×560</code> 的居中 Control（四个锚点全 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">0.5</code> + <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">offset = ±280</code>）。</p>
        <div class="mb-4"><Code language="gdscript" :code="wheelModalCode" title="wheel_panel.gd — 模态面板的 Control 写法（精简）" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-blue-800"><strong>💡 三条硬约定：</strong>① 面板的 CanvasLayer 用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">PROCESS_MODE_ALWAYS</code> —— 暂停类面板（宝箱/储物袋）还要继续收键；不暂停的轮盘留着它是「不依赖场景树状态」的保险；② 居中面板别「先 set_size 再 PRESET_CENTER」，直接写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">anchor_* = 0.5</code> + <code class="bg-blue-100 px-1 rounded text-xs font-mono">offset_* = ±size/2</code>，否则会变成 0×0（子节点溢出可见、底板消失）；③ <code class="bg-blue-100 px-1 rounded text-xs font-mono">get_tree().paused = true</code> 只冻结时间，<strong>不会</strong>取消敌人已经举起的招 —— <strong>会暂停的</strong>面板打开时还要把进行中的敌人动作收回（见 <code class="bg-blue-100 px-1 rounded text-xs font-mono">enemy.cancel_attack_for_pause()</code>），不然关面板那一帧半刀就落下来。<br/><strong>v1.6 的设计反转：</strong>Blitz 的轮盘改成<strong>不暂停</strong>（用户要「这点难度给玩家博弈」），因此也<strong>不收回</strong>敌人的招 —— 暂停 / 收招是一套的，不暂停却收招等于白送免伤。鼠标如何命中扇区见 <Link route="godot-5-3-mouse-touch" text="5-3 鼠标与触屏" animation="none" size="small" class="p-0! text-blue-700! underline! font-normal! bg-transparent! border-none! inline!" />，扇区怎么画见 <Link route="godot-2-3-node2d-basics" text="2-3 轮盘扇区" animation="none" size="small" class="p-0! text-blue-700! underline! font-normal! bg-transparent! border-none! inline!" />。</p></aside>
        <h3 class="text-base font-semibold text-slate-700 mb-3 mt-5">v1.10 补充：舆图——同一套配方，换一种内容</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">按 <strong>M</strong> 打开的舆图（<code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">map_panel.gd</code>）没有发明新布局：还是 CanvasLayer + 全屏压暗 + 居中 Panel 三件套。区别只在<strong>面板里装什么</strong>——它没有格子控件，而是一个铺满面板的 Control，在 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">_draw()</code> 里按 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">map_pos</code> 画卡片和连线。这也是「UI 的布局归 Control，内容归 CanvasItem」的典型分工。</p>
        <div class="mb-4"><Code language="gdscript" :code="mapPanelCode" title="map_panel.gd — 舆图面板骨架（精简）" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 三个可直接复用的结论：</strong>① 面板尺寸变了，配方不变——只改 <code class="bg-slate-100 text-emerald-700 px-1 rounded text-xs font-mono">PANEL_SIZE</code> 和四个 offset；② 内容层铺满面板后，<code class="bg-slate-100 text-emerald-700 px-1 rounded text-xs font-mono">_draw()</code> 的坐标原点就是面板左上角，不用再减标题高度；③ 面板打开时暂停、关闭时解暂停，和宝箱 / 储物袋一致——「看信息」不该被怪打断。</p></aside>
      </section>

      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>常见错误</h2>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 改了 position/size 但没生效：</strong>节点在 <strong>Container</strong> 里，布局被容器接管。解决：用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">custom_minimum_size</code> 保底，或调 size_flags，别在容器内硬设 size。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 锚点拉成非全等后，position 属性变灰：</strong>编辑器里锚点一旦变成"拉伸模式"（如 Full Rect），position/size 就不可写，必须改 offset 四边。新手最常犯：想做一个贴底部的条，却去设 position.y。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 子节点溢出父容器没有裁剪：</strong>Control 默认 <code class="bg-amber-100 px-1 rounded text-xs font-mono">clip_contents = false</code>，子元素画到外面照样显示。想遮罩就手动开 clip_contents（等价于 CSS overflow: hidden）。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"><p class="text-sm text-amber-800"><strong>⚠️ size 与 set_anchors_and_offsets_preset(PRESET_CENTER) 混用会把面板重置成 0×0：</strong>子节点仍会溢出显示（同上一条 clip_contents），所以文字、格子都在，唯独面板底板和描边不画——Blitz 储物袋 v1.3 踩过。居中面板要显式写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">anchor_* = 0.5</code> + <code class="bg-amber-100 px-1 rounded text-xs font-mono">offset_* = ±size/2</code>，别先设 size 再套预设。详见 <Link route="godot-3-3-container-nodes" text="3-3 储物袋实战" animation="none" size="small" class="p-0! text-amber-900! underline! font-normal! bg-transparent! border-none! inline!" />。</p></aside>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>小结</h2>
        <ul class="space-y-2 text-slate-600"><li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>所有 UI 节点都继承 Control</strong>——位置/大小/锚点/信号是公共能力</span></li><li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>锚点 ≈ CSS position</strong>——4 个值控制元素跟随父容器的哪条边</span></li><li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>偏移量 ≈ CSS margin</strong>——从锚点位置向内或向外偏移像素</span></li><li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>Size Flags ≈ CSS flex</strong>——FILL 填充、EXPAND 扩展、SHRINK 收缩对齐</span></li><li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>在 Container 里时 size 被接管，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">custom_minimum_size</code> 保底</span></li><li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>游戏 HUD 常用 CanvasLayer + 绝对坐标</strong>——固定 1280×720 下最省事</span></li></ul>
      </section>
    </main>
    <footer class="max-w-4xl mx-auto px-6 py-8"><nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm"><RouterLink to="/GameProduction/GotDot/godot-stage-2-node-system/godot-2-12-particle2d" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：粒子效果</RouterLink><RouterLink to="/GameProduction/GotDot/godot-stage-3-controls-ui/godot-3-2-theme-system" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：Theme 主题系统 →</RouterLink></nav></footer>
  </div>
</template>
<script setup lang="ts">
import { Code, EditorLink, Link, Nav } from 'components'; import { RouterLink } from 'vue-router'
import { useUserStore } from '@/stores/userProfle'
const userStore = useUserStore()
const navList = [{id:"sec-overview",name:"📐 继承结构"},{id:"sec-1",name:"Control基类"},{id:"sec-2",name:"锚点"},{id:"sec-3",name:"边距/偏移"},{id:"sec-4",name:"SizeFlags"},{id:"sec-5",name:"🕹️ Blitz实战"},{id:"sec-6",name:"⚠️ 常见错误"},{id:"sec-7",name:"📋 小结"}]
const anchorCode = `# 铺满父容器（全屏 UI）
anchor_left = 0.0; anchor_top = 0.0
anchor_right = 1.0; anchor_bottom = 1.0
# 偏移为 0——紧贴四边
offset_left = 0; offset_top = 0
offset_right = 0; offset_bottom = 0

# 居中 200x100 的按钮
anchor_left = 0.5; anchor_top = 0.5
anchor_right = 0.5; anchor_bottom = 0.5
offset_left = -100; offset_top = -50   # 向左上偏移一半宽高
offset_right = 100; offset_bottom = 50  # 向右下偏移一半宽高`
const presetCode = `# 代码设置锚点预设（等价于编辑器 Layout 菜单）
func setup_anchors(root: Control) -> void:
    # 全屏拉伸——填满父容器
    root.set_anchors_preset(Control.PRESET_FULL_RECT)
    # 顶部居中（可配 set_offsets_preset 调整边距）
    root.set_anchors_preset(Control.PRESET_CENTER_TOP)
    root.set_offsets_preset(Control.PRESET_CENTER_TOP, Control.PRESET_MODE_MINSIZE, 8)

# 常用预设常量：
#   PRESET_TOP_LEFT / TOP_RIGHT / BOTTOM_LEFT / BOTTOM_RIGHT  # 四角
#   PRESET_CENTER  / CENTER_TOP / CENTER_BOTTOM               # 居中
#   PRESET_FULL_RECT                                          # 全屏`
const sizeCode = `# Control 的坐标系统: position = 左上角, size = 宽高
@onready var hp_bar: ColorRect = $UI/HPBar

func setup() -> void:
    # position/size 直接设置（仅当锚点全等时有效）
    hp_bar.position = Vector2(24, 54)
    hp_bar.size = Vector2(100, 6)

    # 读回"结算后"的矩形（含锚点+偏移），不是简单 position+size
    var rect: Rect2 = hp_bar.get_rect()
    print("最终位置: ", rect.position, " 尺寸: ", rect.size)

    # 最小尺寸——防止被容器压缩到看不见
    hp_bar.custom_minimum_size = Vector2(80, 6)`
const blitzCode = `# hud.gd — v1.4 HUD 结构 (CanvasLayer 里全是 Control)
extends CanvasLayer
class_name Hud

func _ready() -> void:
    layer = 100
    process_mode = Node.PROCESS_MODE_ALWAYS

    # 左上: 100 血条 (固定位置 + 固定尺寸, 直接白盒坐标)
    _health_bar = HealthBar.new()
    _health_bar.position = Vector2(16, 12)
    _health_bar.size = Vector2(200, 18)
    add_child(_health_bar)

    # 右下: 两条冷却条, 用「右下锚点 + 负 offset」往左上推
    _formation_bar = SkillBar.new()
    _formation_bar.setup("阵法冷却 · Z 呼出轮盘", SkillBook.FORMATION_ORDER.size())
    _formation_bar.set_anchors_preset(Control.PRESET_BOTTOM_RIGHT)
    _formation_bar.position = Vector2(
        -_formation_bar.width() - 16.0,
        -_formation_bar.height() - 76.0)
    add_child(_formation_bar)`
const wheelModalCode = `# wheel_panel.gd — 模态轮盘: CanvasLayer + 居中的 560x560 Control
extends CanvasLayer
class_name WheelPanel

const VIEW_SIZE: float = 560.0

func _ready() -> void:
    layer = 118
    process_mode = Node.PROCESS_MODE_ALWAYS   # 暂停中仍要收键
    visible = false
    _build()

func _build() -> void:
    var root: Control = Control.new()
    root.set_anchors_preset(Control.PRESET_FULL_RECT)
    add_child(root)

    var dim: ColorRect = ColorRect.new()      # 背后压暗, 告诉玩家「现在是模态」
    dim.color = Color(0.0, 0.0, 0.0, 0.55)
    dim.set_anchors_preset(Control.PRESET_FULL_RECT)
    dim.mouse_filter = Control.MOUSE_FILTER_IGNORE   # 只装饰, 不吃事件
    root.add_child(dim)

    var view: Control = Control.new()
    view.set_anchors_preset(Control.PRESET_CENTER)   # 四个锚点 = 0.5
    view.offset_left = -VIEW_SIZE * 0.5              # 只写 offset, 别先设 size
    view.offset_top = -VIEW_SIZE * 0.5
    view.offset_right = VIEW_SIZE * 0.5
    view.offset_bottom = VIEW_SIZE * 0.5
    root.add_child(view)

func open(entries: Array) -> void:
    visible = true
    # v1.6: 轮盘**不**暂停场景树 —— 开轮期间敌人照常出招 (玩家要的博弈)。
    # 会暂停的是宝箱 / 储物袋这类「读列表」面板, 它们才写 paused = true。`
const mapPanelCode = `# map_panel.gd — 舆图 (v1.10): 同一套「CanvasLayer + 居中 Panel」配方
extends CanvasLayer
class_name MapPanel

const PANEL_SIZE: Vector2 = Vector2(940.0, 600.0)

func _ready() -> void:
    layer = 118
    process_mode = Node.PROCESS_MODE_ALWAYS
    visible = false
    _build()

func _build() -> void:
    var root: Control = Control.new()
    root.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    add_child(root)

    var dim: ColorRect = ColorRect.new()
    dim.color = Color(0.0, 0.0, 0.0, 0.66)
    dim.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    root.add_child(dim)

    # ⚠️ 居中面板: 四个锚点显式写 0.5, 再写对称 offset (不要只 PRESET_CENTER)
    var panel: Panel = Panel.new()
    panel.anchor_left = 0.5
    panel.anchor_top = 0.5
    panel.anchor_right = 0.5
    panel.anchor_bottom = 0.5
    panel.offset_left = -PANEL_SIZE.x * 0.5
    panel.offset_top = -PANEL_SIZE.y * 0.5
    panel.offset_right = PANEL_SIZE.x * 0.5
    panel.offset_bottom = PANEL_SIZE.y * 0.5
    root.add_child(panel)

    # 内容层铺满面板; 卡片 / 连线 / 文字全部在 _draw() 里画
    var canvas: MapCanvas = MapCanvas.new()
    canvas.panel = self
    canvas.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    canvas.mouse_filter = Control.MOUSE_FILTER_IGNORE
    panel.add_child(canvas)

# 内部类: 只负责把 _draw() 转发给面板
class MapCanvas extends Control:
    var panel: MapPanel = null
    func _draw() -> void:
        if panel != null:
            panel.draw_map(self)

func open(ids: Array[StringName], current_id: StringName) -> void:
    _discovered = ids.duplicate()
    _current_id = current_id
    visible = true
    _refresh()
    get_tree().paused = true            # 读地图时冻结世界

func close() -> void:
    visible = false
    get_tree().paused = false`
</script>

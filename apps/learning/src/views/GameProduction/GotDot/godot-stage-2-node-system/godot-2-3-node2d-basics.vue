<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200"><div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between"><div><h1 class="text-2xl font-bold text-slate-800">Node2D：2D 节点基类</h1><p class="text-sm text-slate-500 mt-1">所有 2D 节点的根——position、rotation、scale、transform</p></div><div class="flex items-center gap-3"><EditorLink file-path="apps/game/blitz/scripts/world/loot_drop.gd" label="📝 loot_drop.gd" :is-admin="userStore.isAdmin" /><EditorLink file-path="apps/game/blitz/scripts/player.gd" label="📝 player.gd" :is-admin="userStore.isAdmin" /><span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 2-3</span></div></div></header>
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6"><Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📍</span>Node2D = 2D 空间中的位置</h2>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>Node2D ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">div { position: absolute; left: X; top: Y; transform: rotate(R) scale(S) }</code>——它在 2D 空间中有位置、旋转和缩放。<strong>子节点的 position 相对于父节点</strong>（≈ CSS 的 position: relative + absolute 组合）。</p></aside>
        <div class="mb-4"><Code language="gdscript" :code="node2dCode" title="node2d.gd" /></div>
      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>全局坐标 vs 局部坐标</h2>
        <div class="mb-4"><Code language="gdscript" :code="coordCode" title="coordinates.gd" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4"><p class="text-sm text-amber-800"><strong>⚠️ 常见坑：</strong>读位置用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">global_position</code> 一定是世界坐标；但<strong>设置</strong> <code class="bg-amber-100 px-1 rounded text-xs font-mono">global_position = x</code> 会把 x 当作世界坐标再反算回局部坐标。想相对父节点摆放就用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">position</code>——两者别混用。</p></aside>
      </section>

      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>核心属性速查</h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border font-semibold text-slate-700">属性</th><th class="px-4 py-2 border font-semibold text-slate-700">类型</th><th class="px-4 py-2 border font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border font-mono text-xs">position</td><td class="px-4 py-2 border font-mono text-xs">Vector2</td><td class="px-4 py-2 border">相对于父节点的位置（像素）</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">global_position</td><td class="px-4 py-2 border font-mono text-xs">Vector2</td><td class="px-4 py-2 border">世界坐标（只读，用 global_position= 设置）</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">rotation</td><td class="px-4 py-2 border font-mono text-xs">float</td><td class="px-4 py-2 border">旋转（弧度，非角度！）</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">scale</td><td class="px-4 py-2 border font-mono text-xs">Vector2</td><td class="px-4 py-2 border">缩放（1.0=原始大小）</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">z_index</td><td class="px-4 py-2 border font-mono text-xs">int</td><td class="px-4 py-2 border">渲染层级（≈ z-index，越大越前面）</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">visible</td><td class="px-4 py-2 border font-mono text-xs">bool</td><td class="px-4 py-2 border">是否可见（≈ display:none vs block）</td></tr>
            </tbody>
          </table>
        </div>
      </section>

      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🧭</span>draw_set_transform：一次变换画整个身体</h2>
        <p class="text-slate-600 mb-3 leading-relaxed"><code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_draw()</code> 里所有绘制函数都吃<strong>节点局部坐标</strong>。如果身体由几十段线段拼成，逐个给每个点加偏移/乘镜像/加旋转，迟早会漏一处。正确做法是<strong>整层变换一次</strong>：之后画的所有内容都自动跟着变，漏传在结构上不可能发生。</p>
        <div class="mb-4"><Code language="gdscript" :code="transformCode" title="一次变换：抬高 + 左右镜像" /></div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-4 py-2 border font-semibold text-slate-700">参数</th><th class="px-4 py-2 border font-semibold text-slate-700">含义</th><th class="px-4 py-2 border font-semibold text-slate-700">Blitz 里的值</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border font-mono text-xs">position</td><td class="px-4 py-2 border">整个坐标系的平移</td><td class="px-4 py-2 border"><code class="text-xs">Vector2(0, -height)</code>：跳跃时抬身</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">rotation</td><td class="px-4 py-2 border">绕<strong>平移后的原点</strong>旋转（弧度）</td><td class="px-4 py-2 border"><code class="text-xs">TAU * roll</code>：翻滚整圈</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">scale</td><td class="px-4 py-2 border">缩放；x 为负 = 镜像</td><td class="px-4 py-2 border"><code class="text-xs">Vector2(f, squash)</code>：f = ±1 翻面，squash 落地压扁</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>它等价于 CSS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform: translate(...) rotate(...) scale(...)</code>。<strong>顺序不可交换</strong>：Godot 固定先缩放、再旋转、最后平移（等价 CSS 从右往左读）。CSS 有 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform-origin</code> 帮你定轴心，Godot 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">draw_set_transform</code> <strong>没有</strong>——轴心要自己算（见下一节）。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>像 Go 图像库里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">golang.org/x/image/math/f64.Aff3</code>——一个 2×3 仿射矩阵，交给 <code class="bg-teal-100 px-1 rounded text-xs font-mono">draw.Transformer</code> 后，<strong>之后每一次绘制都自动套用</strong>。你不会在一个循环里逐像素手算坐标，而是先把矩阵设好；<code class="bg-teal-100 px-1 rounded text-xs font-mono">draw_set_transform</code> 就是同一个思路的 2D 版本。</p></aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-amber-800"><strong>⚠️ 两个坑：</strong><br/>① 变换<strong>不是作用域</strong>，它会一直生效到下一次调用。画完身体一定要 <code class="bg-amber-100 px-1 rounded text-xs font-mono">draw_set_transform(Vector2.ZERO, 0.0, Vector2.ONE)</code> 复位，否则后面的影子、特效会莫名其妙跟着飘。Blitz 在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_draw()</code> 末尾专门复位。<br/>② 缩放和旋转<strong>顺序固定</strong>：非等比缩放（压扁 squash）之后再旋转，和先旋转再压扁结果不同。要压扁一个「已经转过的身体」，得先把轴心也按 squash 缩放。</p></aside>
      </section>

      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚖️</span>轴心补偿：让角色绕腰转，而不是绕脚底</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">Node2D 的原点在<strong>脚底</strong>（Blitz 的设计）。直接调用 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">draw_set_transform(feet, angle, scale)</code>，整个身体会绕脚底甩一圈——像风车，不像翻滚。要让旋转轴落在腰胯，必须把坐标系<strong>先平移到轴心、转完再移回来</strong>。Godot 没提供「设置变换轴心」的参数，只能自己补：</p>
        <div class="mb-4"><Code language="gdscript" :code="pivotCode" title="翻滚：绕腰转一整圈（轴心补偿）" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">推导只有一行。设变换为 <code class="bg-slate-100 px-1 rounded text-xs font-mono">out(p) = origin + R·(S·p)</code>，希望轴心 <code class="bg-slate-100 px-1 rounded text-xs font-mono">P</code> 原地不动：</p>
        <div class="mb-4"><Code language="text" :code="pivotMath" title="轴心补偿推导" :hiddenToolbar="true" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-blue-800"><strong>💡 为什么不用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">rotation</code> 属性：</strong>旋转 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Node2D.rotation</code> 会连<strong>节点自身坐标系</strong>一起转——判定框、子节点、甚至它在父节点里的朝向都会变。翻滚只是「画出来像在滚」，玩法上的位置/碰撞/朝向不该动。所以只旋转<strong>绘制层</strong>。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>把一张照片钉在墙上转，钉子在哪，照片就绕哪转。Godot 默认把钉子钉在脚底；想绕腰转，得先把钉子（坐标系原点）挪到腰上，转完再把整张照片挪回去。</p></aside>
      </section>

      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100 border-l-4 border-l-blue-400">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>实战：Blitz 里的 Node2D</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">Blitz v1.1 的地面掉落物 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">loot_drop.gd</code> 是一个很典型的 Node2D：<strong>没有贴图、没有物理体</strong>，靠 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_draw()</code> 画一圈贴地光斑 + 一颗上下浮动的菱形 + 物品名标签；拾取判定不归它管，由 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">RoomManager</code> 每帧算距离。</p>
        <div class="mb-4"><Code language="gdscript" :code="blitzCode" title="loot_drop.gd — 纯 Node2D 绘制 + 浮动动画（精简）" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"><p class="text-sm text-blue-800"><strong>💡 关键：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">_draw()</code> 里的坐标是<strong>节点局部坐标</strong>，原点就是物品落地点。<code class="bg-blue-100 px-1 rounded text-xs font-mono">_process</code> 只推进 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_clock</code> 并 <code class="bg-blue-100 px-1 rounded text-xs font-mono">queue_redraw()</code>，浮动靠 <code class="bg-blue-100 px-1 rounded text-xs font-mono">sin()</code>，不碰物理引擎。拾取半径 <code class="bg-blue-100 px-1 rounded text-xs font-mono">PICKUP_RADIUS</code> 故意不写进节点——「能不能捡」是房间规则，不是物品自己的事。</p></aside>
      </section>

      <section id="sec-wheel" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100 border-l-4 border-l-blue-400">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>实战 2：轮盘扇区——用 _draw 画一块「披萨」</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">v1.4 的环形轮盘（<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">wheel_panel.gd</code>）里<strong>没有一个子节点是扇区</strong>：所有扇区、文字、中心详情都是同一个 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">Control</code> 在 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">_draw()</code> 里算出来的。一块扇区 = 内弧采样点 + 外弧反向采样点组成的多边形：</p>
        <div class="mb-4"><Code language="gdscript" :code="wheelCode" title="wheel_panel.gd — 扇区多边形 + 高亮" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">三个设计点：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>角度从正上方开始</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">-PI * 0.5 + step * i</code>。第 0 格在 12 点钟方向，后面的顺时针排。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>留 0.012 弧度的缝</strong>：相邻两块之间有一道细缝，扇区才不会糊成一整块圆饼。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>先填色再描边</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">draw_colored_polygon</code> 铺底色，再把多边形首尾相连用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">draw_polyline</code> 描边；选中的那块描白边。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4"><p class="text-sm text-blue-800"><strong>💡 文字为什么单独画：</strong>扇区名不能跟着多边形旋转——中文横排更易读。所以只在<strong>扇区中心方向</strong>放一个点（<code class="bg-blue-100 px-1 rounded text-xs font-mono">mid_a</code>），用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">draw_string</code> 水平写上去。注意 <code class="bg-blue-100 px-1 rounded text-xs font-mono">draw_string</code> 的 y 是<strong>基线</strong>不是中心，要自己补半个字高。鼠标命中只需把同样的角度公式反着用，见 <Link route="godot-5-3-mouse-touch" text="5-3 的扇区命中" animation="none" size="small" class="p-0! text-blue-700! underline! font-normal! bg-transparent! border-none! inline!" />。</p></aside>
      </section>

      <section id="sec-map" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100 border-l-4 border-l-blue-400">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>实战 3：舆图卡片——_draw 画「有圆角的矩形」</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">v1.10 的舆图（<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">map_panel.gd</code>）同样是一层 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">Control</code> 全部自绘：每个房间是一张 168×104 的圆角卡片，房间之间是直线。这里新增了一个上一节没用到的 API——<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">draw_style_box()</code>：它把 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">StyleBoxFlat</code> 的底色、圆角、描边一次性画进指定 <code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded text-xs font-mono">Rect2</code>，比自己拼多边形省事得多。</p>
        <div class="mb-4"><Code language="gdscript" :code="mapDrawCode" title="map_panel.gd — 卡片与连线 (精简)" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>绘制顺序就是图层顺序</strong>：先画所有连线，再画所有卡片——卡片自然盖住线头，不需要额外的 z_index。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>按需重绘</strong>：舆图只在打开 / 探索变化时 <code class="bg-slate-100 px-1 rounded text-xs font-mono">queue_redraw()</code>，不像角色那样每帧重画。静态 UI 不该占满 CPU。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>canonical 坐标来自数据表</strong>：卡片位置由 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RoomCatalog.map_pos</code> 决定，不是把世界坐标除以某个数——「这张图在舆图上画哪」和「这张图多大」是两套比例。</span></li>
        </ul>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>小结</h2>
        <ul class="space-y-2 text-slate-600">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>Node2D = 2D 空间锚点</strong>——所有 2D 节点（Sprite2D/物理体/Area2D）都是它的子类</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>position 是局部坐标</strong>（相对父节点），global_position 是世界坐标</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>移动物体改 position（每帧或每物理帧），rotation 用<strong>弧度</strong>，用 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">deg_to_rad()</code> 换算</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>z_index 控制渲染层级</strong>，visible 控制显示</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>无贴图也能显示——继承 Node2D 重写 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">_draw()</code> + <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">queue_redraw()</code>（Blitz 全部角色都这么画）</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">draw_set_transform</code> 让<strong>整层绘制</strong>共享一次平移/旋转/缩放；用完必须复位，否则后续绘制全部跟着变</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>想绕身体某个点转，要自己补轴心：<code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">origin = feet + P - R·(S·P)</code>——Godot 没有 CSS 的 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">transform-origin</code></span></li>
        </ul>
      </section>

    </main>
    <footer class="max-w-4xl mx-auto px-6 py-8"><nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm"><RouterLink to="/GameProduction/GotDot/godot-stage-2-node-system/godot-2-2-node-communication" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：节点间通信</RouterLink><RouterLink to="/GameProduction/GotDot/godot-stage-2-node-system/godot-2-4-sprite2d-animated" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：Sprite2D →</RouterLink></nav></footer>
  </div>
</template>
<script setup lang="ts">import { Code, Nav, EditorLink, Link } from 'components'; import { RouterLink } from 'vue-router'; import { useUserStore } from '@/stores/userProfle'
const userStore = useUserStore()
const navList = [{id:"sec-1",name:"Node2D 基础"},{id:"sec-2",name:"全局vs局部坐标"},{id:"sec-3",name:"属性速查"},{id:"sec-4",name:"draw_set_transform"},{id:"sec-5",name:"轴心补偿"},{id:"sec-6",name:"🕹️ Blitz 实战"},{id:"sec-wheel",name:"🕹️ 轮盘扇区"},{id:"sec-map",name:"🕹️ 舆图卡片"},{id:"sec-7",name:"小结"}]
const node2dCode = `extends Node2D
func _ready() -> void:
    position = Vector2(100, 200)       # 相对于父节点的位置
    rotation = deg_to_rad(45.0)        # 旋转 45°（弧度！）
    scale = Vector2(2.0, 2.0)          # 放大 2 倍
    z_index = 10                        # 渲染层级（越大越在上层）
    visible = false                     # 隐藏节点`
const coordCode = `# position ——相对父节点的局部坐标
$Child.position = Vector2(50, 0)    # 在父节点右方 50px
# global_position ——世界坐标（所有 Transform 叠加后）
var world_pos: Vector2 = $Child.global_position
$Child.global_position = Vector2(500, 300)
# 弧度 vs 角度
var rad: float = deg_to_rad(90.0)    # 1.5708
var deg: float = rad_to_deg(PI)      # 180.0`
const blitzCode = `# === loot_drop.gd — 纯 Node2D，无贴图、无物理体 ===
class_name LootDrop extends Node2D

const PICKUP_RADIUS: float = 30.0   # 由 RoomManager 用，不在本节点判定
const BOB_AMP: float = 3.0
const BOB_SPEED: float = 2.6

var item_id: StringName = &""
var drop_uid: int = 0
var _clock: float = 0.0

func setup(p_uid: int, p_item_id: StringName) -> void:
    drop_uid = p_uid                 # 跨房间唯一身份：删持久化条目用
    item_id = p_item_id
    _clock = float(p_uid % 17) * 0.37  # 错开相位，两件掉落不同步上下

    var l: Label = Label.new()       # 名字标签是子节点，用 Control 坐标
    l.text = ItemDB.name_of(item_id)
    l.mouse_filter = Control.MOUSE_FILTER_IGNORE
    l.position = Vector2(-18.0, -34.0)
    add_child(l)

func _process(delta: float) -> void:
    _clock += delta
    queue_redraw()                   # 只重绘本节点

func _draw() -> void:
    var c: Color = ItemDB.color_of(item_id)
    var bob: float = sin(_clock * BOB_SPEED) * BOB_AMP
    var pulse: float = 0.5 + 0.5 * sin(_clock * 2.0)

    # ① 贴地光斑：2:1 压扁的圆（地面语言统一）
    draw_colored_polygon(BeltSpace.ground_circle(22.0),
        Color(c.r, c.g, c.b, 0.10 + 0.06 * pulse))

    # ② 菱形本体：画在「落地点上方 13px + 浮动」
    var center: Vector2 = Vector2(0.0, -13.0 + bob)
    var pts: PackedVector2Array = PackedVector2Array([
        Vector2(center.x, center.y - 8.0),
        Vector2(center.x + 6.0, center.y),
        Vector2(center.x, center.y + 8.0),
        Vector2(center.x - 6.0, center.y),
    ])
    draw_colored_polygon(pts, c)

    # ③ 呼吸光环：提示「能捡」
    draw_arc(center, 11.0 + pulse * 2.0, 0.0, TAU, 20,
        Color(c.r, c.g, c.b, 0.20 + 0.20 * pulse), 1.5)`
const transformCode = `# === player.gd — 整层变换只写一次 ===
# 身体骨架永远只产出「朝右」的坐标；朝左靠 scale.x = -1 整体翻过来。
# 跳跃抬高靠 position.y —— 影子画在这一层**之前**，所以留在原地当参照。
var squash: float = 1.0                      # 落地硬直时 < 1，压扁身体
var f: float = _side_facing()                # +1 朝右 / -1 朝左

draw_set_transform(
    Vector2(0.0, -height),                   # 平移：抬高跳跃高度
    0.0,                                     # 旋转：静止时 0
    Vector2(f, squash)                       # 缩放 + 镜像
)
_draw_rig(body_color, flash, view)           # 里面所有坐标自动套用上面的变换
_draw_sword()

# ⚠️ 变换不是作用域，必须手动复位
draw_set_transform(Vector2.ZERO, 0.0, Vector2.ONE)`
const pivotCode = `# === player.gd — 翻滚：绕腰胯转一圈 ===
const ROLL_PIVOT: Vector2 = Vector2(0.0, -22.0)   # 身体局部坐标，原点在脚底

var body_origin: Vector2 = Vector2(0.0, -height)
var body_rotation: float = 0.0

if state == State.DASHING:
    # 缓出曲线：起手快、收尾慢，和速度曲线同向
    var roll: float = 1.0 - pow(1.0 - roll_progress(), 2.0)
    var roll_sign: float = signf(_dash_dir.x)     # 往右滚 = 顺时针
    if is_zero_approx(roll_sign):
        roll_sign = _side_facing()                # 纯纵向闪避按朝向转

    body_rotation = TAU * roll * roll_sign

    # ⚠️ 缩放先生效，所以轴心也要先缩放（x 还要乘镜像 f）
    var pivot: Vector2 = Vector2(ROLL_PIVOT.x * f, ROLL_PIVOT.y * squash)
    body_origin += pivot - pivot.rotated(body_rotation)   # 轴心补偿

draw_set_transform(body_origin, body_rotation, Vector2(f, squash))`
const pivotMath = `目标：轴心 P 在变换后仍是 P（原地不动）

  out(p) = origin + R · (S · p)

代入 p = P：

  P = origin + R · (S · P)
  origin = P - R · (S · P)

Blitz 里 S 只有 y 方向的 squash，所以 S·P = (0, -22 * squash)，
代码就是 pivot - pivot.rotated(body_rotation)。`
const wheelCode = `# wheel_panel.gd — WheelView._draw() 的核心 (精简)
const INNER: float = 86.0    # 内圆半径
const OUTER: float = 228.0   # 外圆半径
const SEG: int = 16          # 每段弧采样点数 (16 段已足够顺滑)

func _draw() -> void:
    var c: Vector2 = size * 0.5
    var step: float = TAU / float(entries.size())

    for i: int in range(entries.size()):
        # 第 i 块: 从「正上方 - 半格」到「正上方 + 半格」
        var a0: float = -PI * 0.5 + step * (float(i) - 0.5) + 0.012
        var a1: float = -PI * 0.5 + step * (float(i) + 0.5) - 0.012
        var pts: PackedVector2Array = _wedge(c, a0, a1)

        # ① 填色: 选中 0.44 / 可用 0.24 / 灰掉 0.09
        var fill_a: float = 0.44 if i == selected else 0.24
        draw_colored_polygon(pts, Color(0.35, 0.75, 0.95, fill_a))

        # ② 描边: 多边形首尾相连
        var loop: PackedVector2Array = pts.duplicate()
        loop.append(pts[0])
        draw_polyline(loop, Color(1, 1, 1, 0.9), 1.0)

        # ③ 文字: 只放在扇区中心方向上, 不旋转
        var mid_a: float = -PI * 0.5 + step * float(i)
        var name_at: Vector2 = c + Vector2(cos(mid_a), sin(mid_a)) * (INNER + OUTER) * 0.5
        draw_string(ThemeDB.fallback_font, name_at, "落雷",
            HORIZONTAL_ALIGNMENT_CENTER, 190.0, 18, Color.WHITE)

## 内弧 → 外弧, 围成一块扇形多边形
func _wedge(c: Vector2, a0: float, a1: float) -> PackedVector2Array:
    var pts: PackedVector2Array = PackedVector2Array()
    for k: int in range(SEG + 1):          # 内弧: a0 → a1
        var a: float = lerpf(a0, a1, float(k) / float(SEG))
        pts.append(c + Vector2(cos(a), sin(a)) * INNER)
    for k: int in range(SEG + 1):          # 外弧: a1 → a0 (反向闭合)
        var a: float = lerpf(a1, a0, float(k) / float(SEG))
        pts.append(c + Vector2(cos(a), sin(a)) * OUTER)
    return pts`
const mapDrawCode = `# map_panel.gd — 舆图卡片: StyleBoxFlat + draw_string (精简)
func _draw_card(ci: CanvasItem, rect: Rect2, id: StringName, current: bool) -> void:
    # 圆角卡片: 底色 / 描边 / 圆角一次画进 Rect2
    var style: StyleBoxFlat = StyleBoxFlat.new()
    style.bg_color = Color(0.10, 0.18, 0.26) if current else Color(0.08, 0.11, 0.17)
    style.border_color = Color(0.35, 0.90, 1.0) if current else Color(0.25, 0.35, 0.48)
    style.set_border_width_all(2 if current else 1)
    style.set_corner_radius_all(6)
    ci.draw_style_box(style, rect)

    # 文字: draw_string 的 y 是基线; 水平居中靠对齐方式 + 可用宽度
    var font: Font = ThemeDB.fallback_font
    ci.draw_string(font, Vector2(rect.position.x + 8.0, rect.position.y + 32.0),
        RoomCatalog.display_of(id), HORIZONTAL_ALIGNMENT_CENTER,
        rect.size.x - 16.0, 19, Color(0.90, 0.94, 1.0))

# 连线先画 (后画的卡片会盖住线头)
func _draw_links(ci: CanvasItem, rects: Dictionary, from_id: StringName,
        to_id: StringName) -> void:
    var a: Rect2 = rects[from_id]
    var b: Rect2 = rects[to_id]
    ci.draw_line(a.get_center(), b.get_center(),
        Color(0.28, 0.62, 0.72, 0.50), 2.0)
`
</script>

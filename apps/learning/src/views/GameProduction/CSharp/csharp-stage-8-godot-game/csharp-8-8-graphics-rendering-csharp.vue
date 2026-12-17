<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">图形与渲染进阶：CanvasItem、Viewport、Light2D、RenderingServer 与性能</h1>
          <p class="text-sm text-slate-500 mt-1">2D 坐标数学、画布与光照、子视口、底层渲染接口、粒子，以及 C# 性能调优与发布</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第8节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 2D 图形数学 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          2D 图形数学：Vector2、Color、Mathf 与坐标系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          2D 游戏的大部分「手感」问题都是数学问题：角色朝哪转、子弹往哪飞、鼠标点中了哪里。
          Godot 的 2D 数学工具箱很集中：<strong>Vector2</strong> 管位置/方向，<strong>Color</strong> 管颜色，
          <strong>Mathf</strong> 管标量与角度，<strong>Node2D</strong> 的变换把局部坐标和全局坐标串起来。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Vector2 成员（C#）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用与备注</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Normalized()</td><td class="px-4 py-2 border border-slate-200">单位化保留方向；零向量返回零向量，先判长度更稳</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Length() / LengthSquared()</td><td class="px-4 py-2 border border-slate-200">长度 / 长度平方；只比大小用平方，省一次开方</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">DistanceTo(other)</td><td class="px-4 py-2 border border-slate-200">两点距离，等价于 (other - this).Length()</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Dot(other) / Angle()</td><td class="px-4 py-2 border border-slate-200">点积判朝向（大于 0 同向）；Angle 是与 X 轴夹角（弧度）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Rotated(angle)</td><td class="px-4 py-2 border border-slate-200">返回旋转后的新向量；Vector2 是结构体，原值不变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">MoveToward(to, delta)</td><td class="px-4 py-2 border border-slate-200">朝目标最多移动 delta，不会冲过头</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Lerp(to, weight)</td><td class="px-4 py-2 border border-slate-200">线性插值；weight 0 原值、1 目标值</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Color</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Color.FromHtml("#ff8800")</code> 解析十六进制；
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Color.FromHsv(h, s, v)</code> 生成彩虹循环；
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a.Lerp(b, t)</code> 做受击染色、昼夜过渡。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Mathf</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clamp</code> 限幅、
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Lerp</code> 标量插值、
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveToward</code> 匀速逼近、
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DegToRad</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RadToDeg</code> 角度换算。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>局部 vs 全局</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position / Rotation（弧度）/ Scale / Transform</code> 都相对<strong>父节点</strong>，子节点继承父变换；
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GlobalPosition / GlobalTransform</code> 是世界坐标；
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToLocal(globalPoint)</code> 世界→本地，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToGlobal(localPoint)</code> 本地→世界。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="mathDemoCode" title="MathDemo.cs（挂在 Node2D 上，场景里拖一个 Target）" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            局部坐标就像 CSS <code class="bg-purple-100 px-1 rounded text-xs font-mono">position: relative</code>：子元素相对父容器定位，父元素一
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform</code>，子元素跟着动；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">GlobalPosition</code> 则类似
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">getBoundingClientRect()</code> 的绝对坐标。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Vector2 / Color 是<strong>值类型 struct</strong>（类似 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">image.Point</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">image/color.RGBA</code>），
            运算返回新值、几乎不产生 GC；<code class="bg-teal-100 px-1 rounded text-xs font-mono">ToLocal / ToGlobal</code> 像
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">filepath.Rel / filepath.Abs</code>，是同一对象在相对/绝对视角间的换算。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            局部坐标是「从我家出门左转 200 米」，全局坐标是「地图上的经纬度」。你搬家（移动父节点），
            同一条「出门左转」指向的绝对位置就变了——这就是子节点继承父变换。指路时必须说清「相对哪里」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Rotation 的单位是弧度</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Rotation = 90</code> 不是转 90°，而是约 14 圈多！请用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">RotationDegrees = 90</code> 或
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Rotation = Mathf.DegToRad(90f)</code>。
            另外，跨父子节点比较位置时别用局部的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Position</code>，统一用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">GlobalPosition</code>。
          </p>
        </aside>
      </section>

      <!-- 2. CanvasItem -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          CanvasItem 渲染属性与 CanvasLayer
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Node2D 与 Control 的共同父类是 <strong>CanvasItem</strong>，所有「画到屏幕上」的属性和材质都在它身上。
          掌握下面几个属性，就能做出受击闪白、叠加发光、UI 盖在场景之上不被相机带走等效果。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Modulate</td><td class="px-4 py-2 border border-slate-200">自身和<strong>所有子节点</strong>一起乘颜色（含透明度），逐级相乘</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">SelfModulate</td><td class="px-4 py-2 border border-slate-200">只给自己乘颜色，不影响子节点；受击闪红首选</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Visible</td><td class="px-4 py-2 border border-slate-200">隐藏绘制，但<strong>不停脚本、不停物理、碰撞照常</strong></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ZIndex</td><td class="px-4 py-2 border border-slate-200">同一画布内的绘制顺序，越大越靠前；受 ZAsRelative 影响</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Material</td><td class="px-4 py-2 border border-slate-200">CanvasItemMaterial 或 ShaderMaterial；相同材质更易合批</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ClipChildren</td><td class="px-4 py-2 border border-slate-200">把子节点裁剪在自身矩形内：Disabled / Only / AndDraw</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>CanvasLayer</strong> 是独立画布层，<strong>不随 Camera2D 移动或缩放</strong>，用整数
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Layer</code> 决定叠放顺序：HUD 放 Layer 10，过场黑幕/闪白放 Layer 100+；
          子节点坐标原点就是屏幕左上角。<br/>
          <strong>CanvasItemMaterial</strong> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BlendMode</code>：
          Mix（默认）、<strong>Add</strong>（加法，越叠越亮，适合发光/能量盾）、Sub（减法）、Mul（正片叠底，压暗阴影）；
          配 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LightMode = Unshaded</code> 让发光层不受 2D 光照影响。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="hurtFlashCode" title="HurtFlash.cs（Body + 同为 Sprite2D 的 GlowOverlay 子节点）" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Modulate 像给父元素设 <code class="bg-purple-100 px-1 rounded text-xs font-mono">opacity</code>，子元素一起受影响；SelfModulate 只改自己。
            CanvasLayer 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">position: fixed</code> 的 Toast 层；Add 混合近似 CSS
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">mix-blend-mode: screen</code>；ClipChildren 就是 2D 版
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">overflow: hidden</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Modulate 的逐级相乘像带值的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context</code> 往下传递，每层都能叠加影响；
            CanvasLayer 则像各自独立的中间件链/响应通道，互不串扰；BlendMode 类似
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">image/draw</code> 的合成算子（Over/Add/Multiply），只是由 GPU 逐像素完成。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>多个节点需要同一种发光效果时，<strong>共享同一个 CanvasItemMaterial 实例</strong>，
            而不是每个节点 new 一份；既便于合批也方便统一调参。UI 一律放进独立 CanvasLayer，避免被场景节点的 Modulate 染暗或染色。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Visible = false 不是「停用」</strong><br/>
            隐藏后 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>、
            碰撞与 Area2D 检测仍在运行，照样耗性能甚至触发伤害。要真正停用请配合
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code> 或关闭碰撞。
            另外 ZIndex 只在同一画布内有效，跨 CanvasLayer 请用 Layer 排序。
          </p>
        </aside>
      </section>

      <!-- 3. Camera2D -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Camera2D：跟随、缩放、边界与屏幕震动
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Camera2D 决定「世界从哪里看」。同一视口可以有多个 Camera2D，但同一时刻只有一个是 <strong>current</strong>。
          动作游戏最常调的是跟随平滑、镜头边界、缩放与屏幕震动。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性 / 方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用与注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Enabled / MakeCurrent()</td><td class="px-4 py-2 border border-slate-200">启用相机 / 设为当前相机；切换机位时调用，可用 IsCurrent() 判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">PositionSmoothingEnabled / Speed</td><td class="px-4 py-2 border border-slate-200">内置跟随平滑；瞬移后调用 ResetSmoothing() 防止镜头「飞」过来</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Zoom</td><td class="px-4 py-2 border border-slate-200">Vector2，<strong>大于 1 是放大画面</strong>（看得更近），小于 1 是缩小</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Offset</td><td class="px-4 py-2 border border-slate-200">相机额外偏移，用于屏幕震动、向前看；别用它做持续跟随</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">LimitLeft/Right/Top/Bottom</td><td class="px-4 py-2 border border-slate-200">限制的是「画面边缘」的世界坐标，不是相机中心</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetViewportRect()</td><td class="px-4 py-2 border border-slate-200">视口矩形（屏幕像素尺寸）；除以 Zoom 才是可见世界范围</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GetGlobalMousePosition()</td><td class="px-4 py-2 border border-slate-200">鼠标对应的<strong>世界坐标</strong>（已过相机变换），瞄准/选格必用</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="cameraRigCode" title="CameraRig.cs（[Export] Target 拖入玩家节点）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector2 worldSize = GetViewportRect().Size / Zoom;</code> 可算出当前能看到的世界范围；
              屏幕坐标用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetViewport().GetMousePosition()</code>，世界坐标用
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetGlobalMousePosition()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>震动用「trauma 值」方案：外部只累加强度，相机每帧按平方衰减随机 Offset，比固定抖动自然；也可用 Tween 串几个短位移把 Offset 归零，但记得保存 Tween 引用并在再次震动前 Kill 旧的。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Camera2D 像地图应用的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform: translate() scale()</code> 视口变换；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetGlobalMousePosition()</code> 则是把
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">clientX/clientY</code> 通过逆变换还原成画布世界坐标。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：震动不要改 GlobalPosition</strong><br/>
            如果每帧把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GlobalPosition</code> 设成玩家位置再叠加随机数，相机会被污染、边界判断会抖。
            正确做法是<strong>位置归位置、震动归 Offset</strong>，震完把 Offset 归零。
            多个 Camera2D 同时 Enabled 时只有当前生效，切机位务必 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MakeCurrent()</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>开启平滑后，传送角色（传送门、复活点）记得调用
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">ResetSmoothing()</code>，否则镜头会从旧位置滑过来。像素风游戏把 Zoom 设为整数倍并关闭平滑，画面更锐利。</p>
        </aside>
      </section>

      <!-- 4. 2D 光照 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          2D 光照：PointLight2D、CanvasModulate 与遮挡阴影
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 4 的 2D 光照由四块拼成：<strong>CanvasModulate</strong> 压整张画布的环境色（夜晚氛围），
          <strong>PointLight2D</strong> 在某个点加亮（篝火、路灯、法术），<strong>LightOccluder2D</strong> 定义挡光轮廓，
          <strong>DirectionalLight2D</strong>（4.3+）做太阳/月光这类平行光。默认所有 CanvasItem 都受光影响，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LightMask</code> 决定节点接受哪些层的光。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>CanvasModulate.Color</strong>：整张画布统一相乘（如深蓝夜色）；只影响所在画布，独立 CanvasLayer 的 UI 不受影响。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>PointLight2D</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Texture</code>（<strong>必须有</strong>，径向渐变图：中心白边缘黑）、
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Energy</code>（强度）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Color</code>、
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TextureScale</code>（缩放贴图，决定光照半径）；
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ShadowEnabled = true</code> 配合遮挡物出阴影。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>LightOccluder2D</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Occluder</code> 指向 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OccluderPolygon2D</code>（局部坐标点集，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Closed = true</code> 闭合）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>DirectionalLight2D（点到为止）</strong>：用于太阳/月光这类平行光，节点方向决定照射方向，配合
              <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Height / MaxDistance</code> 控制光线长度；普通夜晚/洞穴用 PointLight2D 就够了。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="nightSceneCode" title="NightScene.cs（代码生成径向渐变光照贴图）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          不想被照亮的东西（UI、天空、发光特效）：给节点换 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanvasItemMaterial</code> 并设
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LightMode = Unshaded</code>，或把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LightMask</code> 设为 0。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            CanvasModulate 相当于给页面套一层 <code class="bg-purple-100 px-1 rounded text-xs font-mono">filter: brightness(0.4)</code>；
            PointLight2D 是在暗幕上挖出加法混合的亮斑（径向渐变 + <code class="bg-purple-100 px-1 rounded text-xs font-mono">mix-blend-mode: screen</code>）；
            LightOccluder2D 类似给光源做 2D 阴影遮罩。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            CanvasModulate 像全局中间件给响应统一加基调，PointLight2D 像局部 override，LightMask 则像 per-resource 的访问控制位掩码；
            把这些统一放进渲染链路，就像在网关层处理 header/权限，而不是每个 handler 各写一遍。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：光照不显示先查三件事</strong><br/>
            1）PointLight2D 的 <strong>Texture 为空</strong>——光是靠贴图画出来的；
            2）没开 <strong>ShadowEnabled</strong>，或遮挡物没设 Occluder / 多边形未闭合；
            3）<strong>CanvasModulate 压得太黑</strong>——环境色建议保留 0.2 以上明度。
            另外自定义 canvas_item 着色器若无光照函数，可能表现为不受光或异常，按需补 light() 或改用 unshaded 材质。
          </p>
        </aside>
      </section>

      <!-- 5. Viewport / SubViewport -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Viewport 与 SubViewport：小地图与角色头像
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>SubViewport</strong> 是一块离屏画布，把内容渲染到纹理后再贴到 UI 或 Sprite 上。两个高频用例：<strong>小地图</strong>与<strong>角色头像</strong>。
          核心只有三点：子视口里要有<strong>自己的相机</strong>、<strong>世界共享还是独立</strong>、<strong>什么时候更新</strong>。
        </p>

        <div class="mb-4">
          <Code language="text" :code="subViewportTrees" title="📁 两种典型布局" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性 / 方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Size</td><td class="px-4 py-2 border border-slate-200">子视口分辨率（Vector2I）；太小会糊、太大会浪费性能</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">World2D</td><td class="px-4 py-2 border border-slate-200">默认独立世界；设为 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetViewport().World2D</code> 即共享主世界（小地图）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">RenderTargetUpdateMode</td><td class="px-4 py-2 border border-slate-200">Disabled / Once / WhenVisible / WhenParentVisible / Always（默认 WhenVisible）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">TransparentBg / GetTexture()</td><td class="px-4 py-2 border border-slate-200">透明背景（头像预览用）；GetTexture() 返回 ViewportTexture 可赋给 TextureRect.Texture</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">SubViewportContainer.Stretch</td><td class="px-4 py-2 border border-slate-200">容器自动撑满子视口并显示；也可不用容器，直接取纹理贴给 TextureRect</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="minimapRigCode" title="MinimapRig.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed"><strong>窗口拉伸（项目设置 → 显示 → 窗口 → 拉伸）</strong>：基准分辨率 + 缩放模式，让不同屏幕比例下画面不变形。</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>disabled</strong> 不缩放；<strong>canvas_items</strong> 按比例缩放 2D 元素、文字仍按高分辨率绘制（<strong>多数 2D 游戏首选</strong>）；
              <strong>viewport</strong> 先按基准分辨率渲染整帧再整体放大（复古像素风）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>宽高比 Aspect 常选 <strong>keep</strong>（完整显示、可能留黑边）或 <strong>expand</strong>（扩展视野不裁剪）；
              横版动作常用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">canvas_items + keep</code>。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            SubViewport 类似浏览器里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">OffscreenCanvas</code> 或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">iframe</code>：
            有自己的渲染区域和视口，结果可当纹理塞进 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;img&gt;</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;canvas&gt;</code>；
            UpdateMode 则像按需重绘 canvas，不用时别每帧重画。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            World2D 共享或独立，像多个服务共用同一个数据库还是各用各的：共享时大家看到同一份状态，
            但各自相机是独立的数据视图；UpdateMode 像定时任务策略——Always 每次请求都算、Once 触发一次、Disabled 关停，
            选错要么数据过期、要么白烧资源。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：SubViewport 黑屏排查</strong><br/>
            Size 忘了设；子视口里没有 Camera2D；小地图没共享 World2D 且内部没有任何节点；
            头像纹理在节点入树前就赋值；多个大尺寸 SubViewport 全设 Always 拖垮 GPU。
            按需把更新模式在 Once / Disabled 之间切换，例如小地图每 4 帧渲染一次。
          </p>
        </aside>
      </section>

      <!-- 6. RenderingServer -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          RenderingServer：清屏色与全局 Shader Uniform
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 把「编辑器/节点」和「底层服务」分开：DisplayServer、PhysicsServer2D、AudioServer、<strong>RenderingServer</strong>……
          节点只是底层服务器的可视化封装。日常优先用节点；但<strong>全局的、不属于某个节点</strong>的需求——默认清屏色、所有着色器共享的参数——直接找 RenderingServer 最省事。
          在 C# 里它的成员基本都是<strong>静态方法</strong>，直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RenderingServer.Xxx(...)</code> 调用。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RenderingServer.SetDefaultClearColor(Color)</code>：设置全局清屏色（没有任何内容覆盖时显示的颜色）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RenderingServer.GlobalShaderParameterSet(name, value)</code>：修改已注册的全局 uniform。
              先在「项目设置 → 着色器全局变量（Shader Globals）」注册（运行时也可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GlobalShaderParameterAdd</code>），
              再在 GDShader 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">global uniform</code> 声明，C# 里即可一处改、全场景生效。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="globalMoodCode" title="GlobalMood.cs" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="globalShaderCode" title="global_tint.gdshader（GDShader）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>何时直接碰底层 API？</strong>适合：全局清屏色、全局 shader 参数、编辑器工具/插件、批量创建大量绘制实例、极端的性能敏感场景。
          不适合：常规节点属性/材质/动画（用节点、资源、Tween 更安全可保存）。
          直接调用不会进入场景树、不会随场景销毁，状态跨场景持久，记得在合适时机重置。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            全局 shader uniform 就像 CSS 根变量 <code class="bg-purple-100 px-1 rounded text-xs font-mono">:root { --theme-tint }</code>，
            调用 RenderingServer 相当于 <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.documentElement.style.setProperty(...)</code>，
            所有用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">var(--theme-tint)</code> 的组件一次性变色；SetDefaultClearColor 类似设置 <code class="bg-purple-100 px-1 rounded text-xs font-mono">body background</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            节点 ≈ 业务 handler，RenderingServer ≈ 底层驱动/syscall 接口，平时用高层封装即可；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">GlobalShaderParameterSet</code> 像
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">atomic.Value</code> 或全局配置中心：所有 worker（着色器）读同一份值，改一次全体生效，
            但也因此要像全局变量一样管理生命周期。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：全局参数必须先注册</strong><br/>
            GDShader 里写了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">global uniform</code>，但项目设置里没有对应 Shader Global、
            或名字大小写不一致时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">GlobalShaderParameterSet</code> 会静默不生效且不报错。
            建议用常量统一注册名、shader 名与 C# 调用名。另外若场景用了会绘制背景的环境节点，清屏色可能被覆盖，排查时先排除它。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>只在值真正变化时调用 GlobalShaderParameterSet（缓存上次的值做比较），
            不要每帧无脑设同一个值；全局状态在场景切换或 _ExitTree 时恢复默认，避免上一关的「危险红光」带到下一关。</p>
        </aside>
      </section>

      <!-- 7. 粒子 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          粒子系统：GpuParticles2D 基本用法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          火花、尘土、血雾、治疗光点都用 <strong>GpuParticles2D</strong>（Godot 4 C# 写法）。节点本身控制<strong>数量、生命周期、发射开关</strong>；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ProcessMaterial</code>（<strong>ParticleProcessMaterial</strong>）控制每个粒子的
          <strong>初速度、方向、重力、缩放、颜色</strong>。模拟在 GPU 上批量完成，CPU 只负责节点参数与位置。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性 / 方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Amount / Lifetime</td><td class="px-4 py-2 border border-slate-200">粒子总数（越大越耗填充率）/ 单个粒子存活秒数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">OneShot / Explosiveness</td><td class="px-4 py-2 border border-slate-200">只播一轮（受击/爆炸）/ 0 均匀发射、1 瞬间爆发</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Emitting / Restart()</td><td class="px-4 py-2 border border-slate-200">发射开关 / OneShot 播完必须 Restart() 才会再发射</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ProcessMaterial</td><td class="px-4 py-2 border border-slate-200">ParticleProcessMaterial：Direction / Spread / InitialVelocityMin-Max / Gravity / ScaleMin-Max / ColorRamp</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Texture / LocalCoords</td><td class="px-4 py-2 border border-slate-200">每个粒子绘制的贴图 / false 时粒子留在世界空间，不跟着节点拖尾</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>2D 坐标注意：</strong>ParticleProcessMaterial 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Direction</code> 和
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Gravity</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector3</code>，
          但 2D 只用 X/Y，<strong>Z 被忽略</strong>：向上是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(0, -1, 0)</code>，
          向下重力是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(0, 400, 0)</code>；
          发射形状（EmissionShape）里的 Sphere / Box 在 2D 中退化为圆 / 矩形。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="hitSparksCode" title="HitSparks.cs（受击时调用 BurstAt(GlobalPosition)）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          环境氛围类粒子（萤火虫、雨滴、落叶）：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OneShot = false</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Emitting = true</code>，必要时加 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Preprocess</code> 预跑几秒，让一进场景就满屏。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把 GpuParticles2D 想成批量生成的小精灵：<code class="bg-purple-100 px-1 rounded text-xs font-mono">Amount</code> 是实例数量，
            ParticleProcessMaterial 是每个实例每帧执行的更新函数（方向、重力、淡出），ColorRamp 是生命周期颜色渐变；
            区别是这些更新在 GPU 上并行执行，不需要在 JS 里 for 循环逐粒子更新。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            它很像固定大小的 worker pool：<code class="bg-teal-100 px-1 rounded text-xs font-mono">Amount</code> 是预先开好的槽位数量，
            ProcessMaterial 是每个 worker 统一执行的逻辑，<code class="bg-teal-100 px-1 rounded text-xs font-mono">Emitting</code> 是任务开关，
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Restart()</code> 等于重置一批任务重跑；池子开太大（Amount 过高）就会挤占资源。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：一次性粒子只播一次</strong><br/>
            OneShot 播完后不会自动重播，每次触发必须调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Restart()</code>；
            如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Emitting</code> 仍是 false，什么都不会发射。
            另外注意控制 Amount 与贴图尺寸——大量半透明粒子叠加是 2D 游戏最容易吃光填充率的性能点之一。
          </p>
        </aside>
      </section>

      <!-- 8. C# 性能与 GC -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          C# 性能与 GC：热路径优化与对象池
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的 C# 运行在 .NET 上，自带垃圾回收（GC）。游戏里最怕的不是「慢」，而是<strong>周期性卡顿</strong>：
          每帧在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code>
          里 new 对象、拼字符串、用 LINQ、建闭包，堆分配越积越多，触发 GC 就掉帧。
          经验法则：<strong>每帧都会跑的代码（热路径）里尽量零分配</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">热路径反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">替代方案</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">每帧 GetNode / 按路径查节点</td><td class="px-4 py-2 border border-slate-200">_Ready 缓存到字段，或用 [Export] 节点引用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">每帧字符串插值 / 拼接 / GD.Print</td><td class="px-4 py-2 border border-slate-200">低频更新 HUD、值不变不更新、必要时 StringBuilder</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">LINQ（Where / OrderBy / ToList）</td><td class="px-4 py-2 border border-slate-200">for 循环 + List，冷路径再用 LINQ；比较距离用 DistanceSquaredTo</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Lambda / 闭包、每帧 Callable.From</td><td class="px-4 py-2 border border-slate-200">信号在 _Ready 连接一次；热路径用方法组或缓存 Callable</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">GetNodesInGroup 每帧遍历</td><td class="px-4 py-2 border border-slate-200">进出组时维护自己的 List</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">频繁 Instantiate / QueueFree</td><td class="px-4 py-2 border border-slate-200">高频短命对象用对象池；停用逻辑用 SetProcess(false)</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          反例：每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetTree().GetNodesInGroup("enemies").Cast&lt;Node2D&gt;().Where(...).OrderBy(...).ToList()</code>
          + 字符串插值 + 重新 GetNode，全是 GC 垃圾。正例改为：缓存清单、for 循环、平方距离比较，只在最近敌人变化时才拼字符串：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="goodHotPathCode" title="EnemyTracker.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Vector2 / Color 是 struct</strong>，临时变量在栈上不进 GC；要小心的是 class、数组、string、delegate、LINQ 枚举器，以及把值类型塞进 object / Variant 的装箱。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>私有数据优先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Collections.Generic</code> 的 List / Dictionary，减少与 Godot 集合之间的 Variant 转换。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>信号连接一次就够（_Ready 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Pressed += OnPressed;</code>），不要每帧连接；
              不用的逻辑用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetProcess(false)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetPhysicsProcess(false)</code> 关掉，或用 VisibleOnScreenNotifier2D 处理离屏节点。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed">
          对象池：子弹、飘字、命中特效这类高频短命对象，不要反复 Instantiate / QueueFree，而是用完藏起来放回池中：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletPoolCode" title="Bullet.cs / BulletPool.cs" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            GC 压力就像 Go 服务频繁分配小对象导致 GC 抖动；这里的对象池就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 的思路——复用临时对象减少分配。
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> 类似停掉空转的 goroutine；缓存节点引用像启动时注入依赖，而不是每个请求都全局查找。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：优化排序</strong>
            1）先测量再优化；2）先做结构性优化（缓存引用、减少遍历、关闭无用 Process）；3）再做分配优化（去字符串、去 LINQ、去闭包）；
            4）最后才上对象池与底层 API。过早到处建池只会让代码变复杂——只为真正高频的对象建池。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：对象池的坑</strong><br/>
            1）取出时必须重置全部状态：位置、速度、计时器、颜色、是否已命中；
            2）<code class="bg-amber-100 px-1 rounded text-xs font-mono">SetProcess(false)</code> 不会停 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_PhysicsProcess</code>；
            3）Area2D / 物理体的池对象回收时还要关掉碰撞与监测（物理回调里修改监测属性要用 SetDeferred），否则「已死亡」的池对象还会触发伤害；
            4）放回池里的节点不要再调用 QueueFree()。
          </p>
        </aside>
      </section>

      <!-- 9. 调试分析与发布导出 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          调试分析、监视器与发布导出
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          优化不能靠猜。编辑器「调试器」面板里有 <strong>分析器（Profiler）</strong>看每个函数耗时，
          <strong>监视器（Monitors）</strong>看 FPS、帧耗时、Draw Calls、节点数与内存曲线。先看哪条曲线不对，再定位原因。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">监视器指标</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异常意味着什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">FPS / 帧时间</td><td class="px-4 py-2 border border-slate-200">60 FPS 约 16.6ms 预算；忽高忽低多为 GC 或一次性加载</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Process / Physics</td><td class="px-4 py-2 border border-slate-200">逻辑帧耗时；逼近 16ms 说明热路径太重或节点太多</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Draw Calls / Primitives</td><td class="px-4 py-2 border border-slate-200">绘制调用过高：材质切换多、透明叠加多，考虑共享材质/图集/减特效</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Objects / Nodes</td><td class="px-4 py-2 border border-slate-200">持续上涨且战斗后不回落 → 泄漏（未 QueueFree / 信号未断开）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Memory</td><td class="px-4 py-2 border border-slate-200">只涨不跌通常是资源未释放，或缓存/对象池无上限增长</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          也可以在游戏里挂一个低频刷新的性能浮层（每 0.5 秒才拼一次字符串，自身不制造热路径垃圾），并用 GC 计数确认热路径是否在分配：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="perfOverlayCode" title="PerfOverlay.cs（挂在 Label 上）" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>发布导出</strong>：先确认使用 <strong>Godot .NET 版编辑器</strong>，并在「编辑器 → 管理导出模板」安装<strong>与编辑器版本完全一致的 .NET 导出模板</strong>；
          然后在「项目 → 导出」添加桌面平台预设（Windows / Linux / macOS）。导出时引擎会调用 .NET 工具发布 C# 程序集，
          所以导出报错多半来自 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet</code> 构建，先看 Output 面板的错误详情。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">导出方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">Export Debug</td><td class="px-4 py-2 border border-slate-200">带调试符号，支持远程调试/断点，性能略低</td><td class="px-4 py-2 border border-slate-200">测试试玩、定位导出环境问题</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">Export Release</td><td class="px-4 py-2 border border-slate-200">优化构建、去除调试符号、关闭远程调试</td><td class="px-4 py-2 border border-slate-200"><strong>最终交付</strong>；性能数据以它为准</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="bash" :code="exportCommands" title="📟 Terminal（命令行导出）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>桌面平台优先</strong>：Windows / Linux / macOS 的 .NET 导出最成熟；Web 对 C# 的支持在 Godot 4 中一直受限，阶段 8 先把桌面端跑稳。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>把导出目录拷到一台<strong>没装 Godot / .NET SDK 的干净机器</strong>运行一次，确认运行时依赖完整、资源路径大小写无误；编辑器里是 Debug 构建，性能结论以 Release 为准。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>导出前检查：资源统一用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://</code> 引用、不依赖本地文件系统扫描、调试打印不刷屏、user:// 目录首次启动可自动创建。</span>
          </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            性能优化就像给赛车减重：Profiler 是称重台和圈速计时器，Monitors 是仪表盘（转速、油耗、水温）。
            不能靠「感觉车重」就拆座椅——先看数据，确定是发动机（脚本逻辑）、轮胎（Draw Calls）还是油箱（内存/GC）拖后腿，
            改完再在 Release 构建下复测一圈。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：最常见的导出失败</strong><br/>
            「No export template found」或版本不匹配：去「管理导出模板」安装与编辑器一致的模板；
            导出后 C# 脚本完全不执行：先确认编辑器与模板都是 .NET 版（非 .NET 版 Godot 读不了 C# 脚本）；
            命令行导出时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">godot</code> 要指向 .NET 版可执行文件，预设名要与导出窗口里填写的完全一致。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：Profiler 用法</strong>：调试器面板切到「分析器」→ 开始录制 → 运行到要分析的场景 → 暂停 →
            选一帧 → 按 Self Time 排序。先看是不是某个 _Process / _PhysicsProcess 占大头，再决定是优化算法还是减少调用次数。</p>
        </aside>
      </section>

      <!-- 10. 常见错误与排查 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">渲染问题大多逃不出「坐标 / 层级 / 材质 / 更新时机」四类，按表定位大类再逐项排除：</p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">旋转后方向不对</td><td class="px-4 py-2 border border-slate-200">把角度当弧度；父节点带旋转/缩放</td><td class="px-4 py-2 border border-slate-200">用 RotationDegrees 或 DegToRad；统一用 GlobalTransform</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">改父节点颜色，UI 也变色</td><td class="px-4 py-2 border border-slate-200">Modulate 会继承给子节点</td><td class="px-4 py-2 border border-slate-200">用 SelfModulate；UI 放进独立 CanvasLayer</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">隐藏的敌人还能撞人</td><td class="px-4 py-2 border border-slate-200">Visible 不停止物理与脚本</td><td class="px-4 py-2 border border-slate-200">SetPhysicsProcess(false) + 关闭碰撞/监测</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">相机不跟随或不动</td><td class="px-4 py-2 border border-slate-200">多个 Camera2D 抢 current；Target 为空；Limit 设反</td><td class="px-4 py-2 border border-slate-200">确认 MakeCurrent/Enabled；检查 LimitLeft 小于 LimitRight</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">瞬移后镜头缓慢滑过去</td><td class="px-4 py-2 border border-slate-200">PositionSmoothing 的平滑位置停在旧处</td><td class="px-4 py-2 border border-slate-200">瞬移后调用 ResetSmoothing()</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">PointLight2D 看不到光</td><td class="px-4 py-2 border border-slate-200">Texture 未设；环境色太黑；LightMask 为 0</td><td class="px-4 py-2 border border-slate-200">设径向渐变贴图；环境色保留 0.2 以上明度</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">有光但没阴影</td><td class="px-4 py-2 border border-slate-200">没开 ShadowEnabled；Occluder 为空或未闭合</td><td class="px-4 py-2 border border-slate-200">勾选 ShadowEnabled；赋 OccluderPolygon2D 且 Closed = true</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">SubViewport 黑屏/纯色</td><td class="px-4 py-2 border border-slate-200">Size 为 0；无相机；未共享 World2D 且内部无节点；纹理赋值过早</td><td class="px-4 py-2 border border-slate-200">设 Size；确认子视口相机；入树后再赋纹理</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">一次性粒子只播一次</td><td class="px-4 py-2 border border-slate-200">OneShot 播完后 Emitting 变 false</td><td class="px-4 py-2 border border-slate-200">每次触发 Restart() 并置 Emitting = true</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">全局 uniform 改了没反应</td><td class="px-4 py-2 border border-slate-200">未注册 Shader Global；名字大小写不一致；shader 未声明</td><td class="px-4 py-2 border border-slate-200">项目设置注册；统一常量名；确认材质用该着色器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">战斗时周期掉帧</td><td class="px-4 py-2 border border-slate-200">热路径 GC 分配或大量 Instantiate</td><td class="px-4 py-2 border border-slate-200">Monitors/Profiler 定位；缓存、去分配、对象池</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">导出后 C# 不运行</td><td class="px-4 py-2 border border-slate-200">非 .NET 版编辑器/模板；版本不一致；dotnet 构建报错被忽略</td><td class="px-4 py-2 border border-slate-200">安装对应版本 .NET 模板；查看 Output 报错；先用 Debug 导出验证</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：固定排查顺序</strong><br/>
            1）节点树层级与 CanvasLayer 是否正确；2）Visible / Modulate / ZIndex / Material；
            3）Camera2D 是否 current、Zoom/Limit 是否合理；4）贴图与资源路径；
            5）最后用 Profiler / Monitors 判断是逻辑问题还是性能问题。按顺序排查比随机改属性快得多。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结与阶段 8 收官
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>2D 数学</strong>：Vector2 是值类型，熟记 Normalized / Length / Dot / Angle / MoveToward / Lerp；Rotation 用弧度；跨父子用 GlobalPosition，鼠标世界坐标用 GetGlobalMousePosition。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>CanvasItem</strong>：Modulate 会传给子节点，SelfModulate 只影响自己；Visible 不停物理；CanvasLayer 做独立 UI/过场层；CanvasItemMaterial 的 Add 混合做叠加发光。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Camera2D</strong>：Enabled + MakeCurrent、PositionSmoothing、Zoom（大于 1 放大）、Limit 边界；位置归位置、震动归 Offset，瞬移后 ResetSmoothing。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>2D 光照</strong>：CanvasModulate 压夜色、PointLight2D 必须有 Texture、TextureScale 调半径、ShadowEnabled + LightOccluder2D 出阴影；DirectionalLight2D 做平行光。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>SubViewport</strong>：自带相机；共享 World2D 做小地图，独立世界 + TransparentBg 做头像；用 RenderTargetUpdateMode 控制更新频率，GetTexture() 贴到 UI。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>RenderingServer</strong>：SetDefaultClearColor 设清屏色；GlobalShaderParameterSet + GDShader global uniform 做全局色调/闪白；常规逻辑优先用节点。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>粒子与性能</strong>：GpuParticles2D 管数量/生命周期，ParticleProcessMaterial 管运动/颜色，2D 下只用 XY；热路径零分配，高频对象用对象池，先测再优化。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>发布</strong>：确认 .NET 版编辑器与同版本 .NET 导出模板；Debug 导出用于调试，Release 导出用于交付；桌面平台优先。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 阶段 8 收官：</strong>
            走到这里，你已经完成了从「在 Godot 中启用 C#」到「用 C# 掌控 2D 画面的每一层」的主线：脚本与节点生命周期、信号与场景组织、
            输入与物理、着色器与渲染、性能分析与桌面导出。下一步建议把这些知识落到一个完整玩法循环上（移动、攻击、受击反馈、UI、发布包）——
            能独立做出一款可运行的 2D 小游戏，这一阶段就算真正毕业了。
          </p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          渲染技巧最终服务于两件事：<strong>让画面表达正确的信息</strong>（谁在前、谁在光里、谁受伤了），以及<strong>稳定地跑满目标帧率</strong>。
          先保证清晰可读，再谈华丽特效；先测量，再优化。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-7-shaders-with-csharp'" text="← 上一节：着色器与 C#" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <span></span>
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "2D 图形数学与坐标系" },
  { id: "sec-2", name: "CanvasItem 渲染属性" },
  { id: "sec-3", name: "Camera2D" },
  { id: "sec-4", name: "2D 光照" },
  { id: "sec-5", name: "Viewport 与 SubViewport" },
  { id: "sec-6", name: "RenderingServer" },
  { id: "sec-7", name: "GpuParticles2D 粒子" },
  { id: "sec-8", name: "C# 性能与 GC" },
  { id: "sec-9", name: "调试分析与发布导出" },
  { id: "sec-10", name: "常见错误与排查" },
  { id: "sec-11", name: "小结与阶段收官" },
]

// 1. 2D 数学与坐标系
const mathDemoCode = `using Godot;
public partial class MathDemo : Node2D
{
    [Export] public Node2D Target;
    private float _hueDeg = 0f;
    public override void _Process(double delta)
    {
        float dt = (float)delta;
        if (Target == null)
            return;
        // 1) 向量：方向、长度、距离
        Vector2 toTarget = Target.GlobalPosition - GlobalPosition;
        float distance = toTarget.Length();
        Vector2 direction = distance > 0.001f ? toTarget / distance : Vector2.Zero;
        // 2) MoveToward：每秒最多靠近 120 像素，不会冲过头
        GlobalPosition = GlobalPosition.MoveToward(Target.GlobalPosition, 120f * dt);
        // 3) 朝向目标：Angle 得到弧度，再平滑旋转（Rotation 单位是弧度！）
        float targetAngle = direction.Angle();
        Rotation = Mathf.LerpAngle(Rotation, targetAngle, 1f - Mathf.Exp(-10f * dt));
        // 4) Color：HSV 循环色相，再 Lerp 回一点白色
        _hueDeg = Mathf.PosMod(_hueDeg + 90f * dt, 360f);
        Color rainbow = Color.FromHsv(_hueDeg / 360f, 0.75f, 1f);
        Modulate = rainbow.Lerp(Colors.White, 0.2f);
        // 5) 全局 <-> 局部：鼠标全局坐标转成本节点的局部坐标
        Vector2 localMouse = ToLocal(GetGlobalMousePosition());
        bool mouseOnLeft = localMouse.X < 0f;
        // 6) 点积：判断目标在正面还是背面（> 0 为正面）
        Vector2 facing = Vector2.Right.Rotated(Rotation);
        bool targetInFront = facing.Dot(direction) > 0f;
        // 7) 平方距离：只比较大小，避免每帧开方
        float sqrDistance = GlobalPosition.DistanceSquaredTo(Target.GlobalPosition);
        if (sqrDistance < 100f * 100f && targetInFront && mouseOnLeft)
        {
            // 进入 100px 正面朝向左半区：可在此触发交互
        }
    }
}`

// 2. CanvasItem 受击闪红 + 叠加发光
const hurtFlashCode = `using Godot;
public partial class HurtFlash : Node2D
{
    [Export] public Sprite2D Body;
    [Export] public Sprite2D GlowOverlay;
    private CanvasItemMaterial _addMaterial;
    public override void _Ready()
    {
        // 叠加发光材质：Add 加法混合，不受 2D 光照影响
        _addMaterial = new CanvasItemMaterial
        {
            BlendMode = CanvasItemMaterial.BlendModeEnum.Add,
            LightMode = CanvasItemMaterial.LightModeEnum.Unshaded
        };
        GlowOverlay.Material = _addMaterial;                       // GlowOverlay 为同贴图 Sprite2D
        GlowOverlay.SelfModulate = new Color(0.4f, 0.8f, 1f, 0f); // 平时完全透明
        GlowOverlay.ZIndex = 1;
    }
    public void PlayHurtFlash()
    {
        // 只闪本体，不影响子节点：用 SelfModulate
        Body.SelfModulate = new Color(1f, 0.35f, 0.35f);
        var tween = CreateTween();
        tween.TweenProperty(GlowOverlay, "self_modulate", new Color(0.4f, 0.8f, 1f, 0.9f), 0.05);
        tween.TweenProperty(GlowOverlay, "self_modulate", new Color(0.4f, 0.8f, 1f, 0f), 0.25);
        tween.TweenCallback(Callable.From(() => Body.SelfModulate = Colors.White));
    }
}`

// 3. Camera2D
const cameraRigCode = `using Godot;
public partial class CameraRig : Camera2D
{
    [Export] public Node2D Target;
    [Export] public float ShakeDecay = 2.5f;
    [Export] public float MaxShakeOffset = 14f;
    private readonly RandomNumberGenerator _rng = new();
    private float _trauma; // 0 ~ 1，越大震得越狠
    public override void _Ready()
    {
        _rng.Randomize();
        Enabled = true;
        MakeCurrent();
        // 内置跟随平滑：每帧只需把 GlobalPosition 设成目标位置
        PositionSmoothingEnabled = true;
        PositionSmoothingSpeed = 6f;
        // 地图边界（世界坐标，像素）
        LimitLeft = 0;
        LimitTop = 0;
        LimitRight = 6400;
        LimitBottom = 1080;
        if (Target != null)
            GlobalPosition = Target.GlobalPosition;
    }
    public override void _Process(double delta)
    {
        float dt = (float)delta;
        if (Target != null)
            GlobalPosition = Target.GlobalPosition;
        // 屏幕震动：只写 Offset，不动 GlobalPosition
        if (_trauma > 0f)
        {
            _trauma = Mathf.MoveToward(_trauma, 0f, ShakeDecay * dt);
            float amount = _trauma * _trauma; // 平方衰减，手感更自然
            Offset = new Vector2(
                _rng.RandfRange(-1f, 1f),
                _rng.RandfRange(-1f, 1f)) * MaxShakeOffset * amount;
        }
        else
        {
            Offset = Vector2.Zero;
        }
    }
    public void Shake(float strength)
    {
        _trauma = Mathf.Clamp(_trauma + strength, 0f, 1f);
    }
    public void TeleportTo(Vector2 worldPosition)
    {
        GlobalPosition = worldPosition;
        ResetSmoothing(); // 防止相机从旧位置「飞」过来
    }
}`

// 4. 2D 光照
const nightSceneCode = `using Godot;
public partial class NightScene : Node2D
{
    public override void _Ready()
    {
        // 1) 夜晚底色：整张画布统一相乘（别压到纯黑）
        var nightTint = new CanvasModulate
        {
            Color = new Color(0.22f, 0.27f, 0.45f)
        };
        AddChild(nightTint);
        // 2) 篝火点光源：用代码生成径向渐变贴图，无需美术资源
        var fireLight = new PointLight2D
        {
            Texture = MakeRadialLightTexture(),
            Color = new Color(1.0f, 0.65f, 0.3f),
            Energy = 1.6f,
            TextureScale = 3.0f,   // 256px 贴图 × 3，光照半径约 768px
            Position = new Vector2(420f, 300f),
            ShadowEnabled = true   // 开阴影，配合下方遮挡物
        };
        AddChild(fireLight);
        // 3) 遮挡物：一堵墙，光打过去被挡住并投下阴影
        var wallOccluder = new LightOccluder2D
        {
            Position = new Vector2(600f, 200f),
            Occluder = new OccluderPolygon2D
            {
                Closed = true,
                Polygon = new Vector2[]
                {
                    new Vector2(0f, 0f), new Vector2(160f, 20f),
                    new Vector2(160f, 220f), new Vector2(0f, 200f)
                }
            }
        };
        AddChild(wallOccluder);
    }
    // 生成一张「中心白、边缘黑」的径向渐变光照贴图
    private static GradientTexture2D MakeRadialLightTexture()
    {
        var gradient = new Gradient();
        gradient.SetColor(0, Colors.White);
        gradient.SetColor(1, Colors.Black);
        return new GradientTexture2D
        {
            Gradient = gradient,
            Width = 256,
            Height = 256,
            Fill = GradientTexture2D.FillEnum.Radial,
            FillFrom = new Vector2(0.5f, 0.5f),
            FillTo = new Vector2(1.0f, 0.5f)
        };
    }
}`

// 5. SubViewport
const subViewportTrees = `【小地图：共享主世界】                     【角色头像：独立世界】
HUD (CanvasLayer)                          HUD (CanvasLayer)
├── MinimapContainer (SubViewportContainer) ├── PortraitRect (TextureRect)
│   └── MinimapViewport (SubViewport)       └── PortraitViewport (SubViewport)
│       └── MinimapCamera (Camera2D)            ├── Camera2D
└── ...                                         └── CharacterPreview (Sprite2D)
小地图：World2D = 主视口.World2D，更新模式 Always
头像：  独立 World2D，TransparentBg = true，更新模式 Once / Always`

const minimapRigCode = `using Godot;
public partial class MinimapRig : Node2D
{
    [Export] public SubViewport MinimapViewport;
    [Export] public Camera2D MinimapCamera;
    [Export] public SubViewport PortraitViewport;
    [Export] public TextureRect PortraitRect;
    [Export] public Node2D Player;
    public override void _Ready()
    {
        // ===== 1) 小地图：共享主场景的世界 =====
        // 共享 World2D 后子视口能看到主场景节点，只需放一台自己的相机
        MinimapViewport.World2D = GetViewport().World2D;
        MinimapViewport.RenderTargetUpdateMode = SubViewport.UpdateMode.Always;
        // ===== 2) 角色头像：独立世界、透明背景 =====
        PortraitViewport.TransparentBg = true;
        PortraitViewport.Size = new Vector2I(256, 256);
        PortraitViewport.RenderTargetUpdateMode = SubViewport.UpdateMode.Once; // 要实时动作改 Always
        // 把子视口画面作为纹理显示到 UI 上（需在节点入树后赋值）
        PortraitRect.Texture = PortraitViewport.GetTexture();
    }
    public override void _Process(double delta)
    {
        if (Player != null && MinimapCamera != null)
            MinimapCamera.GlobalPosition = Player.GlobalPosition;
    }
}`

// 6. RenderingServer
const globalMoodCode = `using Godot;
public partial class GlobalMood : Node
{
    private Color _lastTint = Colors.White;
    public override void _Ready()
    {
        // 全局清屏色：没有任何画面覆盖时显示的颜色
        RenderingServer.SetDefaultClearColor(Color.FromHtml("#0a0a12"));
    }
    // 0 = 正常，1 = 危险：全场景略偏红
    public void SetDangerMood(float intensity)
    {
        Color tint = Colors.White.Lerp(new Color(1f, 0.45f, 0.45f), Mathf.Clamp(intensity, 0f, 1f));
        if (tint == _lastTint) // 值没变就不调用
            return;
        _lastTint = tint;
        // 名字必须和「项目设置 → 着色器全局变量」里注册的名字一致
        RenderingServer.GlobalShaderParameterSet("global_tint", tint);
    }
    // 全屏受击闪白强度：0 ~ 1
    public void SetHitFlash(float strength)
    {
        RenderingServer.GlobalShaderParameterSet("hit_flash", Mathf.Clamp(strength, 0f, 1f));
    }
}`

const globalShaderCode = `shader_type canvas_item;
// 这两个全局变量需先在「项目设置 → 着色器全局变量」注册
global uniform vec4 global_tint : source_color = vec4(1.0, 1.0, 1.0, 1.0);
global uniform float hit_flash : hint_range(0.0, 1.0) = 0.0;
void fragment() {
    vec4 tex = texture(TEXTURE, UV);
    vec3 col = tex.rgb * global_tint.rgb;
    col = mix(col, vec3(1.0), hit_flash);
    COLOR = vec4(col, tex.a * global_tint.a);
}`

// 7. 粒子
const hitSparksCode = `using Godot;
public partial class HitSparks : Node2D
{
    private GpuParticles2D _particles;
    public override void _Ready()
    {
        // 生命周期颜色渐变：亮黄 → 橙红 → 透明
        var ramp = new Gradient();
        ramp.SetColor(0, new Color(1f, 0.95f, 0.6f, 1f));
        ramp.SetColor(1, new Color(1f, 0.3f, 0.1f, 0f));
        // 2D 中 Vector3 只用 X/Y，Z 被忽略：向上 = (0, -1, 0)
        var material = new ParticleProcessMaterial
        {
            Direction = new Vector3(0f, -1f, 0f),
            Spread = 180f,
            InitialVelocityMin = 90f,
            InitialVelocityMax = 240f,
            Gravity = new Vector3(0f, 420f, 0f),
            ScaleMin = 0.4f,
            ScaleMax = 0.9f,
            ColorRamp = ramp
        };
        _particles = new GpuParticles2D
        {
            Amount = 28,
            Lifetime = 0.55f,
            OneShot = true,
            Explosiveness = 0.9f,
            Emitting = false,
            LocalCoords = false,   // 粒子留在世界空间，不跟着节点拖尾
            ProcessMaterial = material,
            Texture = GD.Load<Texture2D>("res://art/fx/spark.png")
        };
        AddChild(_particles);
    }
    public void BurstAt(Vector2 globalPosition)
    {
        _particles.GlobalPosition = globalPosition;
        _particles.Restart();
        _particles.Emitting = true;
    }
}`

// 8. 性能与 GC
const goodHotPathCode = `using Godot;
using System.Collections.Generic;
public partial class EnemyTracker : Node2D
{
    [Export] public Label NearestLabel;
    [Export] public NodePath EnemiesRootPath;
    private readonly List<Node2D> _enemies = new(); // 初始化时构建一次，之后不再分配
    private Node2D _nearest;
    public override void _Ready()
    {
        foreach (Node child in GetNode(EnemiesRootPath).GetChildren())
        {
            if (child is Node2D enemy)
                _enemies.Add(enemy);
        }
    }
    public override void _Process(double delta)
    {
        Node2D best = null;
        float bestSqr = 300f * 300f; // 用平方距离比较，省去开方
        Vector2 myPos = GlobalPosition;
        for (int i = 0; i < _enemies.Count; i++)
        {
            Node2D enemy = _enemies[i];
            if (!GodotObject.IsInstanceValid(enemy))
                continue;
            float sqr = myPos.DistanceSquaredTo(enemy.GlobalPosition);
            if (sqr < bestSqr)
            {
                bestSqr = sqr;
                best = enemy;
            }
        }
        if (best == _nearest) // 只有最近敌人变化时才更新文本
            return;
        _nearest = best;
        NearestLabel.Text = best == null ? "最近敌人：无" : $"最近敌人：{best.Name}";
    }
}`

const bulletPoolCode = `using Godot;
using System.Collections.Generic;
// 子弹本体：简单直线飞行，实际游戏可加碰撞检测
public partial class Bullet : Node2D
{
    public float Speed { get; set; } = 600f;
    public Vector2 Direction { get; set; } = Vector2.Up;
    public override void _Process(double delta)
    {
        Position += Direction * Speed * (float)delta;
    }
}
// 对象池：用 Stack 管理空闲子弹，用完放回而不是 QueueFree
public partial class BulletPool : Node2D
{
    [Export] public PackedScene BulletScene;
    private const int MaxPoolSize = 64;
    private readonly Stack<Bullet> _pool = new();
    public Bullet Spawn(Vector2 position, Vector2 direction)
    {
        Bullet bullet;
        if (_pool.Count > 0)
        {
            bullet = _pool.Pop();
            bullet.Visible = true;
            bullet.SetProcess(true);
        }
        else
        {
            bullet = BulletScene.Instantiate<Bullet>();
            AddChild(bullet);
        }
        // 复用前重置全部状态
        bullet.Position = position;
        bullet.Direction = direction;
        bullet.Rotation = direction.Angle();
        return bullet;
    }
    public void Despawn(Bullet bullet)
    {
        bullet.Visible = false;
        bullet.SetProcess(false);
        if (_pool.Count < MaxPoolSize)
            _pool.Push(bullet);
        else
            bullet.QueueFree(); // 池满则真正释放
    }
}`

// 9. 调试与导出
const perfOverlayCode = `using Godot;
using System;
public partial class PerfOverlay : Label
{
    private double _timer;
    private const double RefreshInterval = 0.5;
    public override void _Process(double delta)
    {
        _timer += delta;
        if (_timer < RefreshInterval)
            return;
        _timer = 0;
        double fps = Engine.GetFramesPerSecond();
        double drawCalls = Performance.GetMonitor(Performance.Monitor.RenderTotalDrawCallsInFrame);
        double nodes = Performance.GetMonitor(Performance.Monitor.ObjectNodeCount);
        long managedMb = GC.GetTotalMemory(false) / (1024 * 1024);
        int gen0 = GC.CollectionCount(0);
        // 每 0.5 秒才拼一次字符串，自身不制造热路径垃圾
        Text = $"FPS {fps:0} | Draw {drawCalls:0} | Nodes {nodes:0} | Managed {managedMb} MB | GC0 {gen0}";
    }
}`

const exportCommands = `# 查看编辑器版本，确认导出模板版本一致
godot --version
# Release 导出（预设名需与「项目 → 导出」中填写的名称完全一致）
godot --headless --path . --export-release "Windows Desktop" build/MyGame.exe
# Debug 导出：包含调试符号，方便远程调试 / 查看日志
godot --headless --path . --export-debug "Windows Desktop" build/MyGame-debug.exe
# 提示：命令行里的 godot 要指向 .NET 版编辑器可执行文件`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">着色器与 C#：GDShader 语法、受击闪白、溶解与后处理</h1>
          <p class="text-sm text-slate-500 mt-1">搞清 GDShader 与 C# 的分工，写出受击闪白、溶解消失和全屏后处理</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第7节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 分工与渲染管线 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          先分清：GDShader 不是 C#，C# 只管「拧旋钮」
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          很多同学第一次用 C# 写 Godot 特效，会去找「C# 的着色器语法」——结果发现找不到。
          原因是：<strong>Godot 的着色器语言叫 GDShader</strong>，文件后缀是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.gdshader</code>，
          它是一门类 GLSL 的独立语言，<strong>和 C# 没有语法关系</strong>。GPU 不认识 C#，也不运行 .NET CLR。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          正确的分工是：<strong>GDShader 负责「每个像素/顶点怎么算」</strong>，
          <strong>C# 负责「加载、创建、挂载、调参数」</strong>。两者通过
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ShaderMaterial</code>
          和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">uniform</code> 变量握手。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在哪运行</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">负责什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对应文件</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GDShader</td>
                <td class="px-4 py-2 border border-slate-200">GPU（显卡）</td>
                <td class="px-4 py-2 border border-slate-200">顶点位置变换、逐像素颜色计算、丢弃像素、屏幕采样</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">res://shaders/*.gdshader</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</td>
                <td class="px-4 py-2 border border-slate-200">CPU（.NET CLR）</td>
                <td class="px-4 py-2 border border-slate-200">加载 Shader、创建 ShaderMaterial、赋给 CanvasItem、设置/读取 uniform、用 Tween 动画参数</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">scripts/*.cs</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ShaderMaterial</td>
                <td class="px-4 py-2 border border-slate-200">CPU 资源，提交给渲染器</td>
                <td class="px-4 py-2 border border-slate-200">「Shader + 一组 uniform 当前值」的打包体</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">运行时 new / .tres 材质文件</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">一个 2D 节点的像素从场景数据到屏幕，大致经过下面这条管线：</p>

        <div class="mb-4">
          <Code language="text" :code="pipelineDiagram" title="🗺️ 2D 渲染管线（简化）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对每帧的每个绘制对象，GPU 先对<strong>每个顶点</strong>跑一次
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">vertex()</code>，
          再把图元光栅化成像素，对<strong>每个像素</strong>跑一次
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">fragment()</code>。
          如果你写了 2D 光照 shader，每个光源还会对每个像素再跑一次
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">light()</code>。
          C# 在 CPU 侧准备 uniform，GPU 侧每帧读取这些值参与计算。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 驱动 GDShader，就像你在 Vue 里写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref</code> 状态去驱动 CSS
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">filter: brightness(2)</code>：
            样式规则（CSS）本身不是 JS，但 JS 可以改类名/自定义属性让样式生效。
            更贴近 GPU 的类比是 <strong>WebGL + GLSL</strong>：GLSL 就是浏览器世界的「GDShader」，
            JS 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">uniform</code> + <code class="bg-purple-100 px-1 rounded text-xs font-mono">drawArrays</code>
            就相当于 C# 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">SetShaderParameter</code> + 赋值
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Material</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这里的类比可以放到「驱动 + 被驱动」的分工上：C# 像 Go 里的
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql</code> 调用层，GDShader 像数据库里的
            存储过程/SQL 模板——你改的是参数（<code class="bg-teal-100 px-1 rounded text-xs font-mono">? placeholders</code> / uniform），
            真正执行计算的是引擎（数据库）。也像 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">text/template</code>：
            模板文件本身不是 Go 代码，但 Go 往模板里塞数据渲染结果——只不过着色器模板是<strong>每帧每像素</strong>跑一次。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            GDShader 像一台「全自动调色机」，C# 像站在旁边的「操作员」。
            操作员不会亲自给每个像素上色，但他能按下旋钮（uniform）把「闪白强度」从 0 拧到 1，再慢慢拧回 0。
            机器内部对百万像素同时执行同一套指令，这就是 GPU 的工作方式。
          </p>
        </aside>
      </section>

      <!-- 2. GDShader 基础语法 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          GDShader 基础语法：shader_type / uniform / vertex() / fragment()
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          一个 GDShader 文件的结构非常固定，从上到下通常是这样几块：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语法元素</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法示例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">着色器类型</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">shader_type canvas_item;</td>
                <td class="px-4 py-2 border border-slate-200">2D 节点用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">canvas_item</code>；3D 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">spatial</code>。必须是第一条有效语句</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">渲染模式</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">render_mode unshaded;</td>
                <td class="px-4 py-2 border border-slate-200">可选的渲染开关；2D 常用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">unshaded</code>（不受 Light2D 影响）、<code class="bg-slate-100 px-1 rounded text-xs font-mono">blend_add</code>（加色混合）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">uniform 参数</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uniform float flash_amount : hint_range(0.0, 1.0) = 0.0;</td>
                <td class="px-4 py-2 border border-slate-200">CPU 侧可通过 C# 修改的参数，相当于「暴露给外部的旋钮」</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">顶点函数</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">void vertex() { ... }</td>
                <td class="px-4 py-2 border border-slate-200">可选；对每个顶点执行，可改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">VERTEX</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">UV</code>，做波浪、挤压等变形</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">片元函数</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">void fragment() { ... }</td>
                <td class="px-4 py-2 border border-slate-200">对每个像素执行，计算最终写入屏幕的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">COLOR</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">varying 变量</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">varying float wave;</td>
                <td class="px-4 py-2 border border-slate-200">可选；把 <code class="bg-slate-100 px-1 rounded text-xs font-mono">vertex()</code> 算出的插值数据传给 <code class="bg-slate-100 px-1 rounded text-xs font-mono">fragment()</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2.1 第一个着色器：整体染色</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          新建文件夹 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">res://shaders/</code>，
          创建 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">basic_tint.gdshader</code>：
        </p>
        <div class="mb-4">
          <Code language="text" :code="basicTintShader" title="basic_tint.gdshader" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意写法上的几个关键点：类型写在变量名前面（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uniform vec4 tint_color</code>），
          向量是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">vec2 / vec3 / vec4</code>，
          颜色通常是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">vec4</code>，分量是
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.r .g .b .a</code>（也可以用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.x .y .z .w</code>）。
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">source_color</code> 提示引擎这个颜色参数需要按颜色空间正确处理，
          勾选编辑器取色器时颜色才一致。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2.2 uniform 的常用类型与 hint</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">声明</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 传什么值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uniform float x = 0.0;</td>
                <td class="px-4 py-2 border border-slate-200">float（C# 侧写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">1.0f</code>）</td>
                <td class="px-4 py-2 border border-slate-200">强度、进度、阈值等标量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uniform float x : hint_range(0.0, 1.0) = 0.5;</td>
                <td class="px-4 py-2 border border-slate-200">float</td>
                <td class="px-4 py-2 border border-slate-200">带范围限制，编辑器里显示为滑条，防止乱填</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uniform vec4 c : source_color = vec4(1.0);</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Color</code></td>
                <td class="px-4 py-2 border border-slate-200">颜色参数；<code class="bg-slate-100 px-1 rounded text-xs font-mono">source_color</code> 告诉引擎这是 sRGB 颜色</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uniform sampler2D noise_texture : hint_default_white;</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Texture2D</code></td>
                <td class="px-4 py-2 border border-slate-200">贴图参数；<code class="bg-slate-100 px-1 rounded text-xs font-mono">hint_default_white</code> 表示没赋值时返回白色</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uniform sampler2D screen_texture : hint_screen_texture;</td>
                <td class="px-4 py-2 border border-slate-200">不用传值</td>
                <td class="px-4 py-2 border border-slate-200">引擎自动填入当前屏幕画面，用于全屏后处理</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2.3 内置变量速查</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内置变量</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">UV</td>
                <td class="px-4 py-2 border border-slate-200">vec2</td>
                <td class="px-4 py-2 border border-slate-200">贴图坐标，左下角 (0,0) 到右上角 (1,1)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">TEXTURE</td>
                <td class="px-4 py-2 border border-slate-200">sampler2D</td>
                <td class="px-4 py-2 border border-slate-200">节点当前使用的贴图，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">texture(TEXTURE, UV)</code> 取样</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">COLOR</td>
                <td class="px-4 py-2 border border-slate-200">vec4</td>
                <td class="px-4 py-2 border border-slate-200">fragment 中进入时 = 顶点色(modulate) × 贴图色；写出它决定最终像素</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">TIME</td>
                <td class="px-4 py-2 border border-slate-200">float</td>
                <td class="px-4 py-2 border border-slate-200">引擎启动以来的秒数，持续增长，用来做波动/流动效果</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">SCREEN_UV</td>
                <td class="px-4 py-2 border border-slate-200">vec2</td>
                <td class="px-4 py-2 border border-slate-200">当前片元在屏幕上的 UV（0~1），采样屏幕纹理用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">FRAGCOORD</td>
                <td class="px-4 py-2 border border-slate-200">vec4</td>
                <td class="px-4 py-2 border border-slate-200">片元的屏幕像素坐标（xy 为像素，z 为深度）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">VERTEX</td>
                <td class="px-4 py-2 border border-slate-200">vec2</td>
                <td class="px-4 py-2 border border-slate-200">仅 vertex()：顶点在节点本地坐标系中的位置（像素单位）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2.4 vertex() 实战：让贴图上下波浪抖动</h3>
        <div class="mb-4">
          <Code language="text" :code="waveShader" title="uv_wave.gdshader" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UV.x</code> 从左到右是 0~1，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sin()</code> 根据 x 和 TIME 产生周期波动；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">VERTEX.y</code> 单位是像素，
          所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">wave_amplitude = 4.0</code> 就是上下抖动 4 像素。
          注意这个 shader 只写了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">vertex()</code>，
          不写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fragment()</code> 时引擎会走默认的贴图绘制流程，效果照样生效。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给 uniform 加上
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">hint_range</code> 和默认值，既方便在 Inspector 里调参，
            又能防止 C# 传入越界值导致画面炸掉；颜色统一加
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">source_color</code>。
            每个 uniform 的名字用 snake_case（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">flash_amount</code>），
            C# 侧字符串要和它<strong>逐字符一致</strong>。
          </p>
        </aside>

      </section>

      <!-- 3. 常用函数 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          常用函数与 texture() / mix / smoothstep / step / discard
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          写特效 90% 的逻辑都围绕这几个内置函数。先把它们的行为记牢，后面三个实战全靠它们组合：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">函数 / 关键字</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">texture(sampler, uv)</td>
                <td class="px-4 py-2 border border-slate-200">从贴图按 uv 取颜色，返回 vec4</td>
                <td class="px-4 py-2 border border-slate-200">读取节点贴图 <code class="bg-slate-100 px-1 rounded text-xs font-mono">TEXTURE</code>、噪声图、屏幕纹理</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">mix(a, b, t)</td>
                <td class="px-4 py-2 border border-slate-200">线性插值：a*(1-t) + b*t</td>
                <td class="px-4 py-2 border border-slate-200">闪白混合、边缘发光、红屏叠加</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">smoothstep(e0, e1, x)</td>
                <td class="px-4 py-2 border border-slate-200">x ≤ e0 得 0，x ≥ e1 得 1，中间平滑过渡（要求 e0 &lt; e1）</td>
                <td class="px-4 py-2 border border-slate-200">柔边遮罩、暗角渐变、溶解发光边缘</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">step(edge, x)</td>
                <td class="px-4 py-2 border border-slate-200">x &lt; edge 得 0，否则得 1（硬切换）</td>
                <td class="px-4 py-2 border border-slate-200">像素级硬阈值、条纹、马赛克分块</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">discard</td>
                <td class="px-4 py-2 border border-slate-200">丢弃当前片元，不写入颜色/深度</td>
                <td class="px-4 py-2 border border-slate-200">溶解消失的关键——被丢弃的像素直接变透明</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">length(v) / distance(a, b)</td>
                <td class="px-4 py-2 border border-slate-200">向量长度 / 两点距离</td>
                <td class="px-4 py-2 border border-slate-200">暗角（到屏幕中心的距离）、圆形光圈</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          下面这个 <strong>function_tour.gdshader</strong> 把五个函数都串了一遍，可以直接挂到任意 Sprite2D 上拖参数看效果：
        </p>
        <div class="mb-4">
          <Code language="text" :code="functionTourShader" title="function_tour.gdshader" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          逐行解释几个容易晕的点：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>discard 写在改 COLOR 之前最省算力</strong>——被丢掉的像素根本不会输出。把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cutoff_y</code> 从 0 调到 1，贴图会从上往下逐渐被裁掉。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>smoothstep 与 step 的区别</strong>：前者在边界内平滑渐变（适合做光晕、柔边），后者只有 0/1 两个值（适合做硬边）。做像素风硬边就用 step，做发光过渡就用 smoothstep；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dot(col, vec3(0.299, 0.587, 0.114))</code> 是经典亮度公式。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>COLOR 的入口值已经乘过贴图和 modulate</strong>：fragment 里读取到的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR</code> 不是「空白」，而是「顶点色(modulate) × texture」。如果用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">texture(TEXTURE, UV)</code> 重新算出颜色再赋给 COLOR，会丢掉 modulate 的 RGB 部分；想保留就基于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR.rgb</code> 算。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：smoothstep 参数顺序不能反</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">smoothstep(edge0, edge1, x)</code> 要求 <code class="bg-amber-100 px-1 rounded text-xs font-mono">edge0 &lt; edge1</code>。
            如果写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">smoothstep(0.8, 0.2, dist)</code> 想「越大越暗」，在 GLSL 里属于未定义行为，不同显卡可能表现不一致。
            正确写法是先用正常的升序算 <code class="bg-amber-100 px-1 rounded text-xs font-mono">smoothstep(0.2, 0.8, dist)</code>，再用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">1.0 - 结果</code> 取反。
          </p>
        </aside>

      </section>

      <!-- 4. C# 驱动 ShaderMaterial -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          C# 驱动 ShaderMaterial：加载、赋值、传参、Duplicate 与 Tween
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 侧的操作永远是「四步走」：<strong>加载 Shader → 创建 ShaderMaterial → 赋给 CanvasItem.Material → 用 SetShaderParameter 调 uniform</strong>。
          写成代码只有几行：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="materialDemoCs" title="MaterialDemo.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          几个 API 需要记牢：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load&lt;Shader&gt;("res://shaders/xxx.gdshader")</code>：从资源路径加载 Shader 资源，等价于 GDScript 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">load()</code>。路径必须以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://</code> 开头，扩展名 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.gdshader</code> 不能省。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new ShaderMaterial { Shader = shader }</code>：C# 的对象初始化器写法，等于先 new 再赋属性。ShaderMaterial 还有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Shader</code> 属性，必须设上 shader 才会生效。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sprite.Material = material</code>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Material</code> 定义在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanvasItem</code> 上，所以 Sprite2D、AnimatedSprite2D、TextureRect、Polygon2D 都能挂。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetShaderParameter("名字", 值)</code>：名字要和 GDShader 里的 uniform 完全一致。返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetShaderParameter("名字")</code> 的类型是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Variant</code>，转为 float 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(float)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.AsSingle()</code>。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">4.1 共享材质陷阱与 Duplicate()</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          如果在 Inspector 里给一个场景（比如敌人场景 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">enemy.tscn</code>）预设了 ShaderMaterial，
          那么实例化出来的 10 个敌人<strong>共享同一个材质对象</strong>。你打中其中一个把
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">flash_amount</code> 设成 1，10 个敌人会同时闪白。
          正确做法是每个实例先复制一份自己的材质再改参数：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code> 返回的是
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code>，需要强转成
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ShaderMaterial</code>。
          复制后共享同一个 Shader 和贴图（不可变资源），但 uniform 参数各自独立；如果节点原本没有材质，直接 new 一个即可。
          完整写法见下方 HitFlash.cs 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">4.2 用 TweenMethod 把参数从 1 补间到 0</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了「设置 uniform」的能力，下一步就是让它动起来。Godot 4 推荐用
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Tween.TweenMethod</code> 补间一个方法调用：
          每帧把 0~1 之间的插值值传进回调，回调里再写 uniform。
          这比在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里手写计时器干净得多，还能直接享受缓动曲线：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="tweenMethodSnippet" title="TweenMethod 最小用法（片段）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Callable.From&lt;float&gt;(...)</code>：把 C# 的 lambda/方法包装成 Godot 的 Callable，TweenMethod 只能调 Callable。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>三个参数依次是 <strong>from、to、duration（秒）</strong>。如果要反过来「从 0 淡入到 1」，对调 from 和 to 即可。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateTween()</code> 是 Node 的方法，返回的 Tween 绑定在当前节点上；节点退出场景树或释放时，Tween 会自动停止，不会内存泄漏。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>如果同一时间可能连续触发多次闪白，<strong>先把旧 Tween Kill 掉</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_tween?.Kill()</code>），否则两个 Tween 同时改同一个参数会打架、闪烁。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：一个 CanvasItem 只有一个 Material</strong><br/>
            如果同一个敌人既要闪白又要溶解，不要试图挂两个 ShaderMaterial——后赋值的会覆盖前一个。
            正确做法是<strong>把闪白和溶解合并进同一个 .gdshader</strong>，用两个独立 uniform（<code class="bg-amber-100 px-1 rounded text-xs font-mono">flash_amount</code> 和
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">dissolve</code>）分别控制；或者把其中一个效果做成子节点/额外图层。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果某个 Shader 用到所有节点都一样的资源（例如同一个
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">.gdshader</code>），可以用
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">private static readonly Shader s_shader = GD.Load&lt;Shader&gt;(...);</code>
            缓存，避免每个敌人在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Ready</code> 里重复加载。
            注意缓存的是不可变的 <strong>Shader</strong>，而不是可变的 ShaderMaterial。
          </p>
        </aside>
      </section>

      <!-- 5. 实战 1：受击闪白 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战 1：受击闪白（hit_flash.gdshader + HitFlash.cs）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          受击闪白是动作游戏反馈的标配：敌人/玩家被打中时全身瞬间变白（或红），然后在 0.1~0.2 秒内迅速恢复到正常颜色。
          用着色器实现不仅代码少，而且<strong>不依赖额外贴图资源</strong>，对动画帧（AnimatedSprite2D）同样生效。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">5.1 着色器：hit_flash.gdshader</h3>
        <div class="mb-4">
          <Code language="text" :code="hitFlashShader" title="hit_flash.gdshader" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这份 shader 只有三行核心代码，但每个细节都有讲究：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">render_mode unshaded;</code>：即使场景里有 Light2D/CanvasModulate 把画面压暗，受击闪白依然要清楚可见。如果你希望闪白也受光照影响，可以删掉这一行。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">flash_amount</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hint_range(0.0, 1.0)</code> 限定范围，0 = 原色，1 = 完全闪白。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>直接改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR.rgb</code></strong> 而不是重新 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">texture()</code> 赋值：COLOR 进入 fragment 时已经是「贴图色 × modulate」，所以既保留了动画帧的透明边缘，也保留了节点的 modulate 颜色；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR.a</code> 不动，透明区域仍然是透明的。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>想让受击闪红，只需在 C# 里把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">flash_color</code> 设为红色即可。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">5.2 控制器：HitFlash.cs</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          把控制器写成一个通用子节点挂到角色下：在 Inspector 里把要闪的 Sprite 拖给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Target</code>，
          角色受击信号触发时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayFlash()</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="hitFlashCs" title="HitFlash.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Target.Material</code>：如果已经挂了 ShaderMaterial 就 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code> 一份；否则新建一个材质。这样无论场景里有没有预配材质都能工作。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 属性在 Inspector 中可见；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot.Color</code> 导出为取色器，直接选白色/红色。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_tween?.Kill()</code> 处理连续受击，每次闪白都从 1 重新开始；持续时间建议 0.08~0.2 秒，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EaseType.Out + TransitionType.Quad</code> 开头最亮、快速衰减。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">5.3 在角色脚本里调用</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在敌人脚本里拿到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HitFlash</code> 节点，
          受击（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code>）时调用
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_hitFlash.PlayFlash()</code> 即可。
          运行效果：攻击命中时敌人身体瞬间全白，约 0.12 秒内白色退去恢复原色；
          多个敌人各自 Duplicate 了材质，所以只有被打中的那一个会闪。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把闪白做成独立子节点（如
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">HitFlash</code>）而不是写死在敌人脚本里：
            玩家、Boss、可破坏木箱都能复用同一个节点和两份文件。触发逻辑用信号解耦——
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Health</code> 节点发
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Damaged</code> 信号，<code class="bg-emerald-100 px-1 rounded text-xs font-mono">HitFlash</code> 订阅它并
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">PlayFlash()</code>，职责清晰。
          </p>
        </aside>
      </section>

      <!-- 6. 实战 2：溶解消失 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战 2：溶解消失（noise 贴图 + 阈值 + 边缘发光）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          角色死亡时直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 会「啪」地消失，很生硬；
          溶解效果让角色从零散的区域开始被「烧掉」，边缘带一圈发光，然后彻底消失。
          原理是用一张噪声贴图的灰度值作为每个像素的「消失顺序」，再和 C# 控制的
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dissolve</code> 进度比较：
        </p>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>取噪声纹理在 UV 处的红色通道值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">noise</code>（范围 0~1）；暗的地方先消失，亮的地方后消失。</li>
          <li>计算当前阈值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cutoff</code>。当 dissolve 从 0 增到 1，cutoff 从「略小于 0」增到「略大于 1」，保证首尾两端画面对应完整显示和完全消失。</li>
          <li>如果 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">noise &lt; cutoff</code>，执行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">discard</code> 丢弃该像素。</li>
          <li>剩余像素中，靠近 cutoff 的一圈（宽度为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">edge_width</code>）用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">smoothstep</code> 算出边缘强度，与发光色 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mix</code>。</li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">6.1 着色器：dissolve.gdshader</h3>
        <div class="mb-4">
          <Code language="text" :code="dissolveShader" title="dissolve.gdshader" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么阈值写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mix(-edge_width, 1.0 + edge_width, dissolve)</code>
          而不是简单地 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dissolve</code>？
          这是一个常见细节坑：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>dissolve = 0 时不能有发光边</strong>：如果 cutoff 从 0 开始，噪声值刚好为 0 的像素会被判定为「边缘」，在未溶解时就平白无故染上发光色。把起点设为负值（-edge_width）后，所有像素的 edge 都是 1，显示正常原色。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>dissolve = 1 时必须完全消失</strong>：噪声最大值为 1，如果 cutoff 只到 1.0，刚好 noise=1 的像素可能残留。把终点设为 1.0 + edge_width，所有像素都会被 discard，节点会彻底不可见（即使还没 QueueFree）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>噪声贴图怎么准备</strong>：任意灰度图都行，最方便是在 Godot 里新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NoiseTexture2D</code> 资源（内置 FastNoiseLite）并导出为 PNG 放到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://textures/</code>。也可以直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NoiseTexture2D</code> 资源作为 uniform 传入。像素风项目记得在导入设置里把噪声图设为 Nearest 过滤。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">6.2 死亡流程：DissolveOnDeath.cs</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          溶解不是「播完动画再消失」这么简单——死亡瞬间还要<strong>关碰撞、关受击判定、禁用 AI、停止物理移动</strong>，
          否则尸体还能被打、还能撞人。下面脚本把完整死亡流程串起来：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="dissolveCs" title="DissolveOnDeath.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">典型的调用顺序与时间线：</p>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600">血量归零 → 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Die()</code>（或由 Health 信号触发）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600">立刻禁用碰撞体、受击检测、状态机，防止「尸体」继续参与游戏逻辑。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600">Tween 把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dissolve</code> 从 0 补间到 1，时长 0.5~0.8 秒，缓动用 EaseIn（越烧越快）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await ToSignal(tween, Tween.SignalName.Finished)</code> 等待动画结束，再 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">QueueFree()</code> 释放节点。</span>
          </li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：async + QueueFree 的节点失效问题</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Die()</code> 是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">async void</code>，await 之后当前节点可能已经被别处
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code>（比如切换关卡/场景）。在 await 之后访问节点成员前先判断
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (!IsInstanceValid(this)) return;</code>，
            否则会抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ObjectDisposedException</code>。另外
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">_dead</code> 防重入标记不能省，避免同一帧多个伤害源都触发 Die。
          </p>
        </aside>
      </section>

      <!-- 7. 实战 3：全屏后处理 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战 3：全屏后处理（ColorRect + CanvasLayer + screen_texture）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          前两个实战作用在单个角色上；后处理作用在<strong>整张画面</strong>上：暗角（四角压暗）、受击红屏、色差（边缘 RGB 错位）等。
          Godot 4 的 2D 后处理套路很固定：
          <strong>在较高层的 CanvasLayer 里放一个铺满屏幕的 ColorRect，给它挂上使用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">hint_screen_texture</code> 的 ShaderMaterial</strong>。
          引擎会自动把「已经画好的画面」作为纹理交给 shader 重新处理一遍。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">7.1 场景结构</h3>
        <div class="mb-4">
          <Code language="text" :code="postProcessSceneTree" title="📁 场景树" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>PostProcess（CanvasLayer）</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">layer = 10</code>，高于默认游戏的 layer 0，所以先画完游戏世界，再对这一层做后处理。脚本 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PostProcessController.cs</code> 挂在这一层上。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>PostProcessRect（ColorRect）</strong>：锚点铺满全屏（Full Rect），颜色随便（shader 会完全覆盖输出），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mouse_filter = Ignore</code>，避免挡住 UI 点击。Material 由脚本在 _Ready 里设置。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>HUD（CanvasLayer，layer = 20）</strong>：血条、小地图等 UI 放在后处理层之上，这样 UI 不会被暗角/红屏/色差弄糊。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">7.2 后处理着色器：post_process.gdshader</h3>
        <div class="mb-4">
          <Code language="text" :code="postProcessShader" title="post_process.gdshader" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          逐项拆解三个效果：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>屏幕采样</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uniform sampler2D screen_texture : hint_screen_texture, filter_linear_mipmap, repeat_disable;</code>。有了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hint_screen_texture</code>，不用从 C# 传贴图，引擎会自动绑定当前屏幕内容；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SCREEN_UV</code> 去采样。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>色差</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uv - 0.5</code> 作为从屏幕中心向外的方向，R 通道往一个方向偏、B 通道往反方向偏，中心偏移为 0、越靠边缘错位越大。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">aberration</code> 为 0 时三个通道采样同一位置，画面不变。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>暗角</strong>：中心到四角的距离大约 0.707。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1.0 - smoothstep(0.30, 0.75, dist)</code> 得到「中心 1、边缘 0」的遮罩，再用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">vignette_strength</code> 控制压暗程度：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">col *= mix(1.0, vignette, vignette_strength)</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>受击红屏</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hit_flash</code> 从 1 补间到 0；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">edge_factor</code> 保证屏幕边缘比中心更红，视觉冲击更强，也不会遮住正中间的角色。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">7.3 C# 控制器：PostProcessController.cs</h3>
        <div class="mb-4">
          <Code language="csharp" :code="postProcessCs" title="PostProcessController.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          使用方式：玩家受伤时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayHitFlash()</code>，红屏在 0.35 秒内淡出；
          血量变化时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetLowHealth(hp / maxHp)</code>，暗角随血量降低而加深；
          冲刺/闪避时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlaySpeedLines()</code> 拉高色差再回落，做出速度感。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：屏幕纹理拍的是「它自己之前」的画面</strong><br/>
            屏幕纹理并不是当前帧的最终画面，而是<strong>绘制这个 ColorRect 之前、同一/较低 CanvasLayer 已经画好的内容</strong>。
            所以：① 后处理 ColorRect 必须位于游戏画面之后（更高 layer 或在同一 CanvasLayer 中排在后面），否则采到的是黑屏/上一帧；
            ② 不要试图在一个 shader 里递归采样自己；③ 如果背景是透明的（比如没有背景的测试场景），屏幕纹理里可能只有透明背景，
            暗角/色差看起来会不明显——先铺一张背景图再测试。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>全屏后处理只用一个
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ColorRect</code> + 一个 shader 搞定所有效果（暗角、红屏、色差、未来的胶片颗粒都塞进同一个 shader），
            避免叠加多个全屏 pass 造成带宽浪费。所有效果由 C# 通过 uniform 独立控制强度，默认值设成「无效果」
            （暗角 0、色差 0、红屏 0），方便按关卡/状态开关。另外把
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">mouse_filter</code> 设为 Ignore，别让全屏遮罩拦截鼠标事件。
          </p>
        </aside>

      </section>

      <!-- 8. 2D 光照 shader 简述 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          2D 光照 shader 简述：light() 函数是什么
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          前面所有 shader 都是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">shader_type canvas_item;</code>。
          只要场景里有 <strong>Light2D 系列节点</strong>（PointLight2D / DirectionalLight2D）并启用了光照，Godot 会为每个受光像素额外执行一次
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">light()</code> 函数——<strong>每个光源执行一次</strong>，
          把结果累加到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DIFFUSE_LIGHT</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SPECULAR_LIGHT</code> 上。
          不写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">light()</code> 时引擎使用默认光照模型；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">render_mode unshaded;</code> 则完全跳过光照。
        </p>

        <div class="mb-4">
          <Code language="text" :code="lightShader" title="soft_light.gdshader" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>DIFFUSE_LIGHT</strong>：最终加到像素颜色上的漫反射光。默认是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">vec3(0)</code>，可以理解为「光源贡献累加器」。上面的例子让整块贴图受光均匀，适合「环境提亮」或简单灯笼光圈。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>LIGHT_COLOR</strong>：光源颜色 × 光强（energy）；<strong>ATTENUATION</strong>：按光源 falloff 算出的衰减系数，离光源越远越小。做硬边/像素风光照时可以用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">step(0.5, ATTENUATION) * LIGHT_COLOR.rgb</code> 得到卡通硬光。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>常见场景与 fragment 的关系</strong>：点光源照亮黑暗地牢、角色手持火把、受击短暂自发光都能在 light() 里处理；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fragment()</code> 算出的是「材质底色」，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">light()</code> 算的是「光照贡献」，两者最后合成。受击闪白如果放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">light()</code> 里加光，在黑暗场景里容易显不出来；所以前面我们直接用了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">render_mode unshaded</code> 的 fragment 方案，更可控。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想让 2D 光照可见，场景里通常还需要一个
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">CanvasModulate</code> 节点把环境光压暗（例如深蓝灰色），再放
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">PointLight2D</code> 提供亮区。PointLight2D 的 Texture 属性要放一张带渐变的光照贴图。
            如果没有任何 Light2D 节点，<code class="bg-blue-100 px-1 rounded text-xs font-mono">light()</code> 根本不会被调用，你会以为 shader 没生效。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误与排查表 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查表
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          着色器出问题时通常没有 C# 异常，只是「画面不对」或「什么都没发生」。按现象对照下表排查：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可能原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决办法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">调参数完全没变化，但 shader 编译正常</td>
                <td class="px-4 py-2 border border-slate-200">uniform 名字拼错、大小写不一致（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">flash_amount</code> 写成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">flashAmount</code>）；或材质没真正赋给节点</td>
                <td class="px-4 py-2 border border-slate-200">C# 和 .gdshader 两边复制粘贴同一个名字；检查 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Target.Material == material</code>；用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetShaderParameter</code> 确认值确实写进去了</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">打一个敌人，全场敌人一起闪白/溶解</td>
                <td class="px-4 py-2 border border-slate-200">场景里共享同一个 ShaderMaterial，没做 Duplicate</td>
                <td class="px-4 py-2 border border-slate-200">在 _Ready 里 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(ShaderMaterial)Target.Material.Duplicate()</code> 后再赋回去并修改</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">后处理画面全黑 / 什么都没有</td>
                <td class="px-4 py-2 border border-slate-200">ColorRect 所在 CanvasLayer 层级不对，或采到的是绘制自己之前的空画面；或忘了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">hint_screen_texture</code></td>
                <td class="px-4 py-2 border border-slate-200">确认 PostProcess 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">layer</code> 高于游戏层；uniform 写法必须是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">sampler2D screen_texture : hint_screen_texture;</code>；先铺背景再测</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">颜色在编辑器里选的和实际显示不一致（偏亮/偏灰）</td>
                <td class="px-4 py-2 border border-slate-200">颜色 uniform 忘了加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">source_color</code>，导致 sRGB/线性空间转换不一致</td>
                <td class="px-4 py-2 border border-slate-200">所有颜色 uniform 写成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">uniform vec4 xxx : source_color = ...;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">闪白后角色边缘发黑、透明区域变白块，或 modulate 颜色失效</td>
                <td class="px-4 py-2 border border-slate-200">重新采样 <code class="bg-slate-100 px-1 rounded text-xs font-mono">texture(TEXTURE, UV)</code> 赋给 COLOR，丢了顶点色/alpha；或把 alpha 写死成 1.0</td>
                <td class="px-4 py-2 border border-slate-200">在 fragment 里基于进入时的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR.rgb</code> 修改，保留 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR.a</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">溶解开始时角色身上就有一圈发光边，或结束时残留几个像素</td>
                <td class="px-4 py-2 border border-slate-200">cutoff 范围设成 0~1，没给 edge_width 留余量</td>
                <td class="px-4 py-2 border border-slate-200">使用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">mix(-edge_width, 1.0 + edge_width, dissolve)</code> 作为阈值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">发光/暗角方向整个反了或效果不对</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">smoothstep(edge0, edge1, x)</code> 传反了（edge0 &gt; edge1）</td>
                <td class="px-4 py-2 border border-slate-200">保持 edge0 &lt; edge1，需要反向就用 1.0 - 结果</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「参数名」集中管理，例如在 C# 里用
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">private const string FlashAmountParam = "flash_amount";</code>，
            或者写一个小工具方法 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetParam(string name, Variant value)</code>。
            每个 shader 的 uniform 默认值都设成「无效果/正常状态」（flash 0、dissolve 0、aberration 0），这样即使 C# 还没初始化，
            画面也是正常的。逻辑代码与 shader 解耦后，美术改效果不需要动 C#。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>GDShader 不是 C#</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.gdshader</code> 文件在 GPU 上跑，C# 负责加载 Shader、创建 ShaderMaterial、赋给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanvasItem.Material</code>、调 uniform。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>GDShader 基本骨架：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">shader_type canvas_item;</code> + 可选 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">render_mode</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uniform</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">vertex()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fragment()</code>；记住 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UV</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TEXTURE</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TIME</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SCREEN_UV</code> 和函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">texture / mix / smoothstep / step / discard</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>C# 侧四步走：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load&lt;Shader&gt;</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new ShaderMaterial</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Material = ...</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetShaderParameter</code>；共享材质必须 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code>；参数动画用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TweenMethod</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>受击闪白</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">render_mode unshaded</code> + 对 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">COLOR.rgb</code> 做 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mix</code>，保留 alpha；C# 把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">flash_amount</code> 从 1 补间到 0。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>溶解消失</strong>：噪声贴图灰度与 cutoff 比较，小于阈值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">discard</code>；边缘用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">smoothstep + mix</code> 发光；阈值范围为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-edge_width ~ 1+edge_width</code>；C# 先关碰撞再补间 dissolve，结束后 QueueFree。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>全屏后处理</strong>：高 layer 的 CanvasLayer + 全屏 ColorRect + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hint_screen_texture</code>；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SCREEN_UV</code> 采样，实现暗角、受击红屏、色差；全屏层 mouse_filter 设 Ignore，HUD 放在更上层。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>2D 光照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">light()</code> 每个光源每像素执行一次，把贡献累加到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DIFFUSE_LIGHT</code>；没有 Light2D 节点时不会触发。</span>
          </li>
        </ul>

        <p class="text-slate-600 leading-relaxed">
          到这里你已经能用 C# + GDShader 做出游戏里最常用的三类视觉反馈：<strong>受击闪白、溶解消失、全屏后处理</strong>。
          下一节我们会继续深入图形与渲染进阶，看看多图层、相机、视差背景、2D 光照与性能优化如何组合起来，
          把整个画面的质感再往上提一档。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-8-6-godot-animation-ui'" text="← 上一节：动画与 UI" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-8-graphics-rendering-csharp'" text="下一节：图形与渲染进阶 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
const navList = [
  { id: "sec-1", name: "分工与渲染管线" },
  { id: "sec-2", name: "GDShader 基础语法" },
  { id: "sec-3", name: "常用函数" },
  { id: "sec-4", name: "C# 驱动 ShaderMaterial" },
  { id: "sec-5", name: "实战1：受击闪白" },
  { id: "sec-6", name: "实战2：溶解消失" },
  { id: "sec-7", name: "实战3：全屏后处理" },
  { id: "sec-8", name: "2D 光照 shader 简述" },
  { id: "sec-9", name: "常见错误与排查" },
  { id: "sec-10", name: "小结" },
]

// 渲染管线示意图
const pipelineDiagram = `场景中的 CanvasItem（Sprite2D / AnimatedSprite2D / ColorRect ...）
  │  C# 设置 Material（ShaderMaterial）与 uniform 值
  ▼
① vertex()   每个顶点一次：读 VERTEX/UV/COLOR，可做变形、波浪、挤压
  │  光栅化：把三角形变成像素
  ▼
② fragment() 每个像素一次：读 UV/TEXTURE/COLOR/TIME，写 COLOR，可 discard
  │
  ▼
③ light()    每个光源对每个像素一次：累加 DIFFUSE_LIGHT / SPECULAR_LIGHT
  │
  ▼
合成到视口（CanvasLayer 按 layer 从小到大叠加）
  │
  ▼
全屏后处理：读 screen_texture → 重新算颜色 → 输出`

// 2.1 第一个着色器
const basicTintShader = `shader_type canvas_item;
render_mode unshaded;

uniform vec4 tint_color : source_color = vec4(0.6, 0.9, 1.0, 1.0);
uniform float tint_amount : hint_range(0.0, 1.0) = 0.5;

void fragment() {
    // COLOR 输入 = 顶点色(modulate) × 贴图颜色
    // 只替换 rgb，alpha 保持不变，透明边缘不会被破坏
    COLOR.rgb = mix(COLOR.rgb, tint_color.rgb, tint_amount);
}`

// 2.4 vertex 波浪
const waveShader = `shader_type canvas_item;
render_mode unshaded;

uniform float wave_amplitude : hint_range(0.0, 16.0) = 4.0;
uniform float wave_speed : hint_range(0.0, 20.0) = 4.0;
uniform float wave_frequency : hint_range(0.0, 50.0) = 12.0;

void vertex() {
    // UV.x 从 0 到 1；sin 产生周期波动；VERTEX 单位是像素
    VERTEX.y += sin(UV.x * wave_frequency + TIME * wave_speed) * wave_amplitude;
}`

// 3 常用函数巡礼
const functionTourShader = `shader_type canvas_item;

uniform float cutoff_y : hint_range(0.0, 1.0) = 0.0;
uniform vec4 tint_color : source_color = vec4(0.2, 0.6, 1.0, 1.0);

void fragment() {
    // 1) texture(TEXTURE, UV)：取贴图原始颜色（不含 modulate）
    vec4 tex = texture(TEXTURE, UV);

    // 2) discard：直接丢弃 UV.y > cutoff_y 的像素
    if (UV.y > cutoff_y) {
        discard;
    }

    // 3) mix(a, b, t)：a*(1-t) + b*t，t=0.35 时 65% 原色 + 35% 染色
    vec3 col = mix(tex.rgb, tint_color.rgb, 0.35);

    // 4) smoothstep(edge0, edge1, x)：0~1 之间柔和过渡
    float gray = dot(col, vec3(0.299, 0.587, 0.114));
    float soft = smoothstep(0.2, 0.8, gray);
    col = mix(vec3(gray), col, soft);

    // 5) step(edge, x)：x < edge 得 0，否则得 1（硬切换）
    //    这里让 UV.x 右半边的亮度压低 25%
    col *= 1.0 - 0.25 * step(0.5, UV.x);

    // 输出：alpha 沿用贴图 alpha；
    // 注意：重赋 COLOR 会忽略节点的 modulate RGB，想保留就用 COLOR.rgb 计算
    COLOR = vec4(col, tex.a);
}`

// 4 C# 创建材质基础
const materialDemoCs = `using Godot;

public partial class MaterialDemo : Node2D
{
    public override void _Ready()
    {
        // 1) 加载 Shader 资源（路径必须是 res:// 开头，扩展名 .gdshader 不能省）
        Shader shader = GD.Load<Shader>("res://shaders/function_tour.gdshader");

        // 2) 创建 ShaderMaterial 并绑定 Shader
        var material = new ShaderMaterial { Shader = shader };

        // 3) 设置 uniform（名字与 .gdshader 中的完全一致）
        material.SetShaderParameter("cutoff_y", 0.0f);
        material.SetShaderParameter("tint_color", new Color(0.2f, 0.6f, 1.0f));

        // 4) 赋给任意 CanvasItem（Sprite2D / AnimatedSprite2D / TextureRect 都继承自 CanvasItem）
        var sprite = GetNode<Sprite2D>("Sprite2D");
        sprite.Material = material;

        // 读取当前参数：GetShaderParameter 返回 Variant，转为 float
        float cutoff = (float)material.GetShaderParameter("cutoff_y");
        GD.Print($"cutoff_y = {cutoff}");   // 输出: cutoff_y = 0
    }
}`

// 4.2 TweenMethod 最小用法
const tweenMethodSnippet = `// 把 uniform 从 1 平滑变到 0，持续 0.15 秒
Tween tween = CreateTween();
tween.TweenMethod(
    Callable.From<float>(v => material.SetShaderParameter("flash_amount", v)),
    1.0f,    // from
    0.0f,    // to
    0.15f)   // duration（秒）
    .SetEase(Tween.EaseType.Out)
    .SetTrans(Tween.TransitionType.Quad);`

// 5.1 受击闪白 shader
const hitFlashShader = `shader_type canvas_item;
// 不受 Light2D / CanvasModulate 影响，暗场景里闪白也清晰可见
render_mode unshaded;

uniform float flash_amount : hint_range(0.0, 1.0) = 0.0;
uniform vec4 flash_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);

void fragment() {
    // COLOR 进入 fragment 时已是「贴图颜色 × 顶点色(modulate)」
    // 只改 rgb，alpha 保持不变，动画帧的透明边缘不会被破坏
    COLOR.rgb = mix(COLOR.rgb, flash_color.rgb, flash_amount);
}`

// 5.2 HitFlash.cs
const hitFlashCs = `using Godot;

/// <summary>
/// 通用受击闪白组件：挂在角色下，指定目标 Sprite，受击时调用 PlayFlash()。
/// </summary>
public partial class HitFlash : Node
{
    [Export] public CanvasItem? Target { get; set; }
    [Export] public float Duration { get; set; } = 0.12f;
    [Export] public Color FlashColor { get; set; } = Colors.White;

    private ShaderMaterial? _material;
    private Tween? _tween;

    public override void _Ready()
    {
        if (Target == null)
        {
            GD.PushError("HitFlash: 请在 Inspector 中设置 Target（Sprite2D / AnimatedSprite2D）");
            SetProcess(false);
            return;
        }

        // 场景里可能已经预设了共享材质，先复制一份保证每个实例独立
        if (Target.Material is ShaderMaterial shared)
        {
            _material = (ShaderMaterial)shared.Duplicate();
        }
        else
        {
            var shader = GD.Load<Shader>("res://shaders/hit_flash.gdshader");
            _material = new ShaderMaterial { Shader = shader };
        }

        Target.Material = _material;
        _material.SetShaderParameter("flash_color", FlashColor);
        _material.SetShaderParameter("flash_amount", 0.0f);
    }

    /// <summary>触发一次闪白：瞬间全白，然后在 Duration 内淡回原色。</summary>
    public void PlayFlash()
    {
        if (_material == null)
            return;

        // 连续受击时重置动画，避免多个 Tween 同时改参数
        _tween?.Kill();
        _material.SetShaderParameter("flash_amount", 1.0f);

        _tween = CreateTween();
        _tween.TweenMethod(
            Callable.From<float>(v => _material.SetShaderParameter("flash_amount", v)),
            1.0f,
            0.0f,
            Duration)
            .SetEase(Tween.EaseType.Out)
            .SetTrans(Tween.TransitionType.Quad);
    }
}`

// 6.1 溶解 shader
const dissolveShader = `shader_type canvas_item;
render_mode unshaded;

// 噪声贴图：灰度值决定每个像素的「消失先后顺序」
uniform sampler2D noise_texture : hint_default_white;
// 溶解进度：0 = 完整显示，1 = 完全消失
uniform float dissolve : hint_range(0.0, 1.0) = 0.0;
// 边缘发光颜色与宽度
uniform vec4 edge_color : source_color = vec4(1.0, 0.55, 0.1, 1.0);
uniform float edge_width : hint_range(0.001, 0.2) = 0.05;

void fragment() {
    // 噪声图 r 通道，范围 0~1；暗处先消失，亮处后消失
    float noise = texture(noise_texture, UV).r;

    // 阈值从 -edge_width 走到 1 + edge_width：
    //   起点的负值保证 dissolve=0 时没有假发光
    //   终点的超出值保证 dissolve=1 时所有像素都被 discard
    float cutoff = mix(-edge_width, 1.0 + edge_width, dissolve);

    // 噪声小于阈值 → 丢弃像素，直接透出后面的背景
    if (noise < cutoff) {
        discard;
    }

    // 距离切边越近 edge 越接近 0（显示发光色），越远越接近 1（正常颜色）
    float edge = smoothstep(cutoff, cutoff + edge_width, noise);

    // COLOR.rgb 已包含贴图颜色 × modulate，直接混合即可保留 alpha
    COLOR.rgb = mix(edge_color.rgb, COLOR.rgb, edge);
}`

// 6.2 DissolveOnDeath.cs
const dissolveCs = `using Godot;

/// <summary>
/// 死亡溶解组件：挂在敌人根节点，负责禁用逻辑 + 播放溶解 + 释放节点。
/// </summary>
public partial class DissolveOnDeath : Node2D
{
    [Export] public Sprite2D? Sprite { get; set; }
    [Export] public Texture2D? NoiseTexture { get; set; }
    [Export] public Color EdgeColor { get; set; } = new Color(1.0f, 0.55f, 0.1f);
    [Export] public float EdgeWidth { get; set; } = 0.05f;
    [Export] public float DissolveDuration { get; set; } = 0.6f;

    private static readonly Shader DissolveShader =
        GD.Load<Shader>("res://shaders/dissolve.gdshader");

    private ShaderMaterial? _material;
    private bool _dead;

    public override void _Ready()
    {
        Sprite ??= GetNodeOrNull<Sprite2D>("Sprite2D");
        if (Sprite == null)
        {
            GD.PushError("DissolveOnDeath: 未找到 Sprite2D，请在 Inspector 中设置 Sprite");
            return;
        }

        _material = new ShaderMaterial { Shader = DissolveShader };
        _material.SetShaderParameter("noise_texture", NoiseTexture);
        _material.SetShaderParameter("edge_color", EdgeColor);
        _material.SetShaderParameter("edge_width", EdgeWidth);
        _material.SetShaderParameter("dissolve", 0.0f);

        Sprite.Material = _material;
    }

    public async void Die()
    {
        // 防重入：同一帧多个伤害源可能都触发 Die
        if (_dead)
            return;
        _dead = true;

        // 1) 先禁用游戏逻辑，避免尸体继续碰撞/受击/AI 行动
        DisableGameplay();

        if (_material == null)
        {
            QueueFree();
            return;
        }

        // 2) 把 dissolve 从 0 补间到 1（EaseIn：越烧越快）
        Tween tween = CreateTween();
        tween.TweenMethod(
            Callable.From<float>(v => _material.SetShaderParameter("dissolve", v)),
            0.0f,
            1.0f,
            DissolveDuration)
            .SetEase(Tween.EaseType.In)
            .SetTrans(Tween.TransitionType.Quad);

        // 3) 等待补间完成，再释放节点
        await ToSignal(tween, Tween.SignalName.Finished);

        // await 期间节点可能已被场景切换释放，访问前先确认有效
        if (!IsInstanceValid(this))
            return;

        QueueFree();
    }

    private void DisableGameplay()
    {
        // 关闭碰撞层与物理处理
        SetPhysicsProcess(false);
        foreach (Node child in GetChildren())
        {
            if (child is CollisionObject2D body)
            {
                body.SetDeferred(CollisionObject2D.PropertyName.CollisionLayer, 0);
                body.SetDeferred(CollisionObject2D.PropertyName.CollisionMask, 0);
            }
        }
    }
}`

// 7.1 后处理场景树
const postProcessSceneTree = `Main (Node)
├── World (Node2D)                       ← 游戏本体（默认 CanvasLayer 0）
│   ├── Player
│   └── Enemies
├── PostProcess (CanvasLayer, layer = 10)  ← 脚本：PostProcessController.cs
│   └── PostProcessRect (ColorRect)
│       • Anchors Preset = Full Rect（铺满全屏）
│       • mouse_filter = Ignore
│       • Material = 运行时由 C# 赋值
└── HUD (CanvasLayer, layer = 20)         ← 血条/小地图等 UI，不受后处理影响`

// 7.2 后处理 shader
const postProcessShader = `shader_type canvas_item;

// hint_screen_texture：引擎自动把当前屏幕画面绑定进这个 sampler
uniform sampler2D screen_texture : hint_screen_texture, filter_linear_mipmap, repeat_disable;

uniform float vignette_strength : hint_range(0.0, 1.0) = 0.45;
uniform vec4 hit_color : source_color = vec4(1.0, 0.15, 0.10, 1.0);
uniform float hit_flash : hint_range(0.0, 1.0) = 0.0;
uniform float aberration : hint_range(0.0, 0.03) = 0.0;

void fragment() {
    vec2 uv = SCREEN_UV;
    vec2 centered = uv - vec2(0.5);

    // 1) 色差：以屏幕中心为原点，R/B 通道沿径向反向错位
    //    aberration = 0 时 offset 为 0，等于正常采样
    vec2 offset = centered * aberration;
    float r = texture(screen_texture, uv + offset).r;
    float g = texture(screen_texture, uv).g;
    float b = texture(screen_texture, uv - offset).b;
    vec3 col = vec3(r, g, b);

    // 2) 暗角：中心 dist=0，四角 dist≈0.707
    //    smoothstep 升序（0.30 → 0.75），再用 1.0 减去取反
    float dist = length(centered);
    float vignette = 1.0 - smoothstep(0.30, 0.75, dist);
    col *= mix(1.0, vignette, vignette_strength);

    // 3) 受击红屏：越靠屏幕边缘越红，中心保留角色清晰度
    float edge_factor = 0.35 + 0.65 * smoothstep(0.20, 0.70, dist);
    col = mix(col, hit_color.rgb, hit_flash * edge_factor);

    COLOR = vec4(col, 1.0);
}`

// 7.3 PostProcess.cs
const postProcessCs = `using Godot;

/// <summary>
/// 全屏后处理控制器：挂在 CanvasLayer(layer = 10) 根节点上。
/// 负责创建材质、初始化 uniform，并对外暴露受击红屏 / 低血量暗角接口。
/// </summary>
public partial class PostProcessController : CanvasLayer
{
    [Export] public Color HitColor { get; set; } = new Color(1.0f, 0.15f, 0.1f);
    [Export] public float HitFlashDuration { get; set; } = 0.35f;

    private ShaderMaterial? _material;
    private Tween? _hitTween;

    public override void _Ready()
    {
        ColorRect rect = GetNode<ColorRect>("PostProcessRect");

        // 兜底：确保全屏且不拦截鼠标
        rect.SetAnchorsAndOffsetsPreset(Control.LayoutPreset.FullRect);
        rect.MouseFilter = Control.MouseFilterEnum.Ignore;

        var shader = GD.Load<Shader>("res://shaders/post_process.gdshader");
        _material = new ShaderMaterial { Shader = shader };

        // 默认值 = 无效果（暗角可保留轻度常驻）
        _material.SetShaderParameter("hit_color", HitColor);
        _material.SetShaderParameter("vignette_strength", 0.45f);
        _material.SetShaderParameter("hit_flash", 0.0f);
        _material.SetShaderParameter("aberration", 0.0f);

        rect.Material = _material;
    }

    /// <summary>玩家受伤时调用：红屏从 1 快速淡出到 0。</summary>
    public void PlayHitFlash()
    {
        if (_material == null)
            return;

        _hitTween?.Kill();
        _material.SetShaderParameter("hit_flash", 1.0f);

        _hitTween = CreateTween();
        _hitTween.TweenMethod(
            Callable.From<float>(v => _material.SetShaderParameter("hit_flash", v)),
            1.0f,
            0.0f,
            HitFlashDuration)
            .SetEase(Tween.EaseType.Out)
            .SetTrans(Tween.TransitionType.Cubic);
    }

    /// <summary>血量变化时调用：ratio = hp / maxHp（0~1），越低暗角越重。</summary>
    public void SetLowHealth(float ratio)
    {
        if (_material == null)
            return;

        float strength = Mathf.Lerp(0.9f, 0.45f, Mathf.Clamp(ratio, 0.0f, 1.0f));
        _material.SetShaderParameter("vignette_strength", strength);
    }

    /// <summary>冲刺/闪避时调用：短暂拉高色差再回落，制造速度感。</summary>
    public void PlaySpeedLines(float peak = 0.015f)
    {
        if (_material == null)
            return;

        Tween tween = CreateTween();
        tween.TweenMethod(
            Callable.From<float>(v => _material.SetShaderParameter("aberration", v)),
            0.0f, peak, 0.06f);
        tween.TweenMethod(
            Callable.From<float>(v => _material.SetShaderParameter("aberration", v)),
            peak, 0.0f, 0.20f)
            .SetEase(Tween.EaseType.Out);
    }
}`

// 8 2D 光照 shader
const lightShader = `shader_type canvas_item;

void fragment() {
    // 2D 默认绘制：复用进入 fragment 时的贴图 × modulate 颜色
    // （不写 fragment 也会走默认流程，这里保留是为了一目了然）
}

void light() {
    // 每个 Light2D 光源对每个受光像素调用一次 light()
    // LIGHT_COLOR 已包含光源颜色 × 能量；ATTENUATION 是距离衰减
    // 结果累加到 DIFFUSE_LIGHT，由引擎叠加到最终像素上
    DIFFUSE_LIGHT += LIGHT_COLOR.rgb * ATTENUATION;
}`
</script>

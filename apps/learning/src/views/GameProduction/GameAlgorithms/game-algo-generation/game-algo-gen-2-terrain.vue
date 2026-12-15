<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">程序化地形：高度图与分形噪声</h1>
          <p class="text-sm text-slate-500 mt-1">用高度图描述地表，叠加 fBm 与 domain warping，再按海拔/温度/湿度切出地形与生物群系，最后落进网格与 Godot TileMap</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 2/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 高度图 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          高度图：把整片地形压成一张数值表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          程序化地形的第一性原理非常朴素：<strong>地形 = 一张二维数值表</strong>。每个格子保存一个高度值（通常是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float</code>），
          这个二维数组就叫<strong>高度图（height map）</strong>。2D 游戏拿它查表选瓦片，3D 游戏拿它当顶点位移（顶点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">y = height * maxHeight</code>），策略游戏拿它算通行消耗。
          它和上一节讲的噪声是「原料 → 成品」的关系：噪声函数给你一个连续的随机场，高度图则是把它采样成固定尺寸、固定范围、可复用的数据。
        </p>

        <div class="mb-4">
          <Code language="text" :code="heightmapDiagram" title="🧭 高度图在生成管线中的位置" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">术语</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见取值 / 注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Width / Height</td><td class="px-4 py-2 border border-slate-200">高度图的格子数（不是像素数）</td><td class="px-4 py-2 border border-slate-200">小地图 64×40，大世界按 chunk 切块</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Resolution</td><td class="px-4 py-2 border border-slate-200">每个格子代表多少世界单位</td><td class="px-4 py-2 border border-slate-200">1 格 = 1 瓦片（16px / 32px）；3D 可 1 格 = 1~4 米</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Range</td><td class="px-4 py-2 border border-slate-200">高度值的取值范围</td><td class="px-4 py-2 border border-slate-200">强烈建议先生成再归一化到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">0..1</code>，阈值才好写</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SeaLevel</td><td class="px-4 py-2 border border-slate-200">海平面阈值</td><td class="px-4 py-2 border border-slate-200">高度 &lt; SeaLevel 的格子是水；调它就能改陆地比例</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据与渲染分离</strong>：高度图只是<strong>数据层</strong>；渲染层（TileMap、网格）和逻辑层（寻路、碰撞、生成怪物）都从它派生，换渲染方式不用重算地形。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>二维索引顺序</strong>：C# 里用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[,]</code>，统一约定下标为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map[x, y]</code>，x 向右、y 向下（和屏幕 / TileMap 坐标一致），后面所有阈值判断都用同一套坐标。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>归一化</strong>：噪声各层叠加后实际范围往往只有 0.2~0.8，直接拿 0.7 当雪山阈值可能永远没山——先统计 min/max 再线性拉伸到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0..1</code>。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            高度图就像一张 <strong>灰度图片的位图数据</strong>（<code class="bg-purple-100 px-1 rounded text-xs font-mono">ImageData.data</code> 里的像素亮度）：Canvas 里像素越亮表示海拔越高，再用阈值或调色板（LUT）把亮度映射成颜色。
            TileMap 落地则像用 <strong>CSS Grid + 雪碧图 background-position</strong> 铺满屏幕：数据是二维数组，渲染只是「查表 → 选图 → 摆到第 x 行第 y 列」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            高度图在 Go 里就是 <strong>一维扁平切片 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]float32</code> 配 <code class="bg-teal-100 px-1 rounded text-xs font-mono">y*w + x</code> 寻址</strong>（或 <code class="bg-teal-100 px-1 rounded text-xs font-mono">image.Gray</code> 像素缓冲）：
            生成一次、缓存复用，请求时查表输出。场景分层（高度图 / 生物群系图 / 瓦片图）很像后端把「原始数据 → 业务实体 → 视图 DTO」分层——同一份噪声原料，派生出不同用途的成品。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            高度图像一张<strong>等高线地图</strong>：图上没有真的山，只有一片片数字告诉你可以怎么把平面「捏」成立体。海平面就是给这张表画的一条水位线——水位一升，低处全被淹成海；温度、湿度层则像地形图上叠印的气候分区，海拔、气温、降水共同决定这片地长草、长树还是长仙人掌。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>不要边渲染边现算噪声——地形数据应该「生成一次，到处查表」。把高度图、生物群系表、瓦片索引保存成成员字段，寻路、刷怪、小地图、存档都复用同一份，既快又不会出现「同一位置两次算出不同地形」的诡异 bug。</p>
        </aside>
      </section>

      <!-- 2. fBm 与 domain warping -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          分形合成：fBm、ridged 与 domain warping
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          单个八度的噪声太规律、太「团块」。真实地形有大山脉也有小碎石，是多个频率叠加出来的——这种把不同频率、不同振幅的噪声层层相加的做法叫
          <strong>分形布朗运动（fBm, fractal Brownian motion）</strong>。噪声函数的原理上一节已经讲过，这里直接复用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Noise2D.Value(x, y, seed)</code>（返回 0..1），只讲配方：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="fbmSnippet" title="TerrainNoise.cs（片段，Noise2D 见上一节）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐起始值</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">调大会怎样</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">octaves</td><td class="px-4 py-2 border border-slate-200">叠加几层频率</td><td class="px-4 py-2 border border-slate-200 font-mono">5</td><td class="px-4 py-2 border border-slate-200">细节更多，但计算量线性上升</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">lacunarity</td><td class="px-4 py-2 border border-slate-200">频率倍率</td><td class="px-4 py-2 border border-slate-200 font-mono">2.0</td><td class="px-4 py-2 border border-slate-200">细节更碎、更密</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">gain</td><td class="px-4 py-2 border border-slate-200">振幅衰减（persistence）</td><td class="px-4 py-2 border border-slate-200 font-mono">0.5</td><td class="px-4 py-2 border border-slate-200">高频细节更明显，地形更粗糙</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">scale</td><td class="px-4 py-2 border border-slate-200">每格采样的世界坐标步长</td><td class="px-4 py-2 border border-slate-200 font-mono">0.035</td><td class="px-4 py-2 border border-slate-200">地形特征的尺度变小（山更密）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">warpAmp</td><td class="px-4 py-2 border border-slate-200">坐标扭曲强度</td><td class="px-4 py-2 border border-slate-200 font-mono">0.6 ~ 0.8</td><td class="px-4 py-2 border border-slate-200">海岸线更蜿蜒；过大就成一团糊</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Domain warping（域扭曲）</strong>是给地形「整容」的低成本技巧：不直接采样 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(x, y)</code>，而是用另一张低频噪声算出偏移量 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(warpX, warpY)</code>，再采样 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(x + warpX * amp, y + warpY * amp)</code>。
          这样等高线会被柔和地拉扯，海岸线和山脊线不再像规则的圆斑；如果再套一层 warping（warp 的 warp），还能做出更戏剧性的褶皱。
          想要锋利山脉则用 <strong>ridged noise</strong>：对噪声取绝对值再取反，峰顶从圆包变成折线山脊。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：fBm 的三个常见坑</strong><br/>
            1. <strong>每层用同一个种子</strong>：各八度的地性格局完全重合，会出现规则网格纹。至少写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">seed + i * 1013</code>，让各层独立。<br/>
            2. <strong>忘记归一化</strong>：每层噪声平均相加后范围收窄，直接写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (h &gt; 0.7)</code> 可能一个雪山都生成不出来。<br/>
            3. <strong>domain warping 强度过大</strong>：把坐标扭到比特征尺度还远，相邻格子的采样点跳来跳去，地形会碎成噪声噪点，失去山体结构。
          </p>
        </aside>
      </section>

      <!-- 3. 完整示例 1 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          完整示例 1：生成一张高度图（控制台）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个可直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code> 的完整程序，把本节所有积木串起来：
          采样 fBm → 叠加 domain warping → 岛屿衰减（越靠边越沉入海里）→ 全局归一化 → 按阈值印成 ASCII 地形图并输出统计。
          噪声函数用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash + 平滑插值</code> 实现，自带种子、跨平台可复现（原理见上一节，可整段复制到自己的项目当工具类）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="heightmapCode" title="HeightmapDemo.cs（dotnet run）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          某次运行输出（56 列 × 24 行，中间行省略；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">~</code> 水、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.</code> 沙滩、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">:</code> 平原、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">^</code> 丘陵、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">#</code> 山地、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">@</code> 雪峰）：
        </p>
        <div class="mb-4">
          <Code language="text" :code="heightmapOutput" title="📟 Output（示意）" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>岛屿衰减</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">falloff</code> 在距离中心 0.35 以内为 1，往外线性降到 0，再乘到高度上——保证地图边缘是海，玩家不会看到「地图边界突然切断陆地」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先衰减再归一化</strong>：归一化放在最后，这样无论衰减系数怎么改，输出始终铺满 0..1，后续阈值表不用跟着改。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>种子只在一处</strong>：主 fBm 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed</code>，warp 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed + 91 / + 92</code>，八度用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed + i * 1013</code>，全部由同一个种子派生，改种子即换整张图。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把高度图生成封装成「纯函数」——输入 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">(width, height, seed, scale)</code>，输出 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">float[,]</code>，内部不读时间、不碰引擎 API。这样既能在控制台里单独调试、写单元测试，也能在 Godot 里放心塞进后台线程跑。</p>
        </aside>
      </section>

      <!-- 4. 阈值与海平面 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          海拔 → 地形类型：阈值与海平面
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了归一化高度图，下一步是把连续的高度切成离散的<strong>地形类型</strong>。这就是一组从低到高排列的<strong>阈值</strong>，其中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SeaLevel</code> 是划分水与陆的那一刀。
          阈值不是拍脑袋写的：先用「面积配比」反推——比如你希望地图 30% 是水、10% 是山地，就把所有高度排序后看对应分位数，再把阈值填进表里。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">高度区间（0..1）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">地形类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ASCII</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">玩法含义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">&lt; 0.30</td><td class="px-4 py-2 border border-slate-200">深海</td><td class="px-4 py-2 border border-slate-200 font-mono">~</td><td class="px-4 py-2 border border-slate-200">不可通行 / 不可建造</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">0.30 ~ 0.38</td><td class="px-4 py-2 border border-slate-200">浅海（海平面 = 0.38 以下）</td><td class="px-4 py-2 border border-slate-200 font-mono">~</td><td class="px-4 py-2 border border-slate-200">可钓鱼 / 渡海有风险</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">0.38 ~ 0.43</td><td class="px-4 py-2 border border-slate-200">沙滩</td><td class="px-4 py-2 border border-slate-200 font-mono">.</td><td class="px-4 py-2 border border-slate-200">可通行，移速略慢，登陆点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">0.43 ~ 0.58</td><td class="px-4 py-2 border border-slate-200">平原</td><td class="px-4 py-2 border border-slate-200 font-mono">:</td><td class="px-4 py-2 border border-slate-200">默认陆地，适合城镇/农田</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">0.58 ~ 0.72</td><td class="px-4 py-2 border border-slate-200">丘陵</td><td class="px-4 py-2 border border-slate-200 font-mono">^</td><td class="px-4 py-2 border border-slate-200">移动消耗 +，视野好</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">0.72 ~ 0.84</td><td class="px-4 py-2 border border-slate-200">山地</td><td class="px-4 py-2 border border-slate-200 font-mono">#</td><td class="px-4 py-2 border border-slate-200">阻挡 / 需要攀爬，矿脉</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">&gt; 0.84</td><td class="px-4 py-2 border border-slate-200">雪峰</td><td class="px-4 py-2 border border-slate-200 font-mono">@</td><td class="px-4 py-2 border border-slate-200">极端天气 / 稀有资源</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          把阈值放进有序数组，分类函数就能写得既短又不容易写错：下标即枚举值，顺序天然从低到高。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="classifySnippet" title="TerrainType.cs（阈值分类片段）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>海平面是单独的旋钮</strong>：想多陆地就调低 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SeaLevel</code>，想变群岛就调高或加强岛屿衰减——不需要改噪声参数，也不必重排阈值表（其余阈值只需保证仍大于 SeaLevel）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>阈值必须单调递增</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for</code> 顺序比较，数组写反了会静默把高山判成平原。可以在初始化时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Debug.Assert</code> 检查单调性。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>边界值处理</strong>：统一用「小于阈值落入低档」，并用同一套比较规则决定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SeaLevel</code> 到底算水还是算滩，避免水陆判断与瓦片选择两处逻辑打架。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果希望「海陆比例」任何种子都稳定（比如固定 30% 水），可以用分位数海平面：把整张高度图复制成一维数组排序，取 <code class="bg-blue-100 px-1 rounded text-xs font-mono">sorted[(int)(len * 0.3f)]</code> 当海平面，再用它去分类。这样换种子也不会出现整张图全淹或全是山。</p>
        </aside>
      </section>

      <!-- 5. 温度湿度与生物群系 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          第二层噪声：温度、湿度 → 生物群系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          只按海拔分类，世界会只有「海、滩、草、山、雪」五种颜色，缺少生态感。真实的地理分区靠三张图叠加：<strong>海拔 + 温度 + 湿度</strong>。
          做法很直接，为气候各生成一张<strong>独立的低频噪声图</strong>，再用几条规则把它们映射成生物群系：
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>温度图</strong> = 纬度梯度（决定赤道暖、两极冷的大格局，噪声很难自己做出这种趋势）+ 低频噪声扰动（打破直线）+ 海拔递减（每升高一段，温度下降）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>湿度图</strong> = 另一张独立种子的低频 fBm（想更真实还可以叠加「离海越近越湿」或「山脉背面雨影效应」，入门阶段先省略）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>查表 / 规则</strong>：先处理水与海岸，再按「温度 × 湿度」的简化 Whittaker 表决定群系，最后用高海拔覆盖成雪山。</span></li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">温度 ↓ \ 湿度 →</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">低湿（&lt; 0.32 ~ 0.35）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">中湿（0.35 ~ 0.66）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">高湿（&gt; 0.62 ~ 0.66）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">炎热（&gt; 0.66）</td><td class="px-4 py-2 border border-slate-200">沙漠</td><td class="px-4 py-2 border border-slate-200">稀树草原</td><td class="px-4 py-2 border border-slate-200">雨林</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">温和（0.42 ~ 0.66）</td><td class="px-4 py-2 border border-slate-200">草原</td><td class="px-4 py-2 border border-slate-200">温带森林</td><td class="px-4 py-2 border border-slate-200">沼泽</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">温凉（0.25 ~ 0.42）</td><td class="px-4 py-2 border border-slate-200">苔原</td><td class="px-4 py-2 border border-slate-200">针叶林</td><td class="px-4 py-2 border border-slate-200">针叶林</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">寒冷（&lt; 0.25）</td><td class="px-4 py-2 border border-slate-200">雪原</td><td class="px-4 py-2 border border-slate-200">雪原</td><td class="px-4 py-2 border border-slate-200">针叶林</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是完整可运行的第二层示例：生成海拔、温度、湿度三张图，按规则映射到 12 种群系并打印字符地图与面积占比。注意<strong>温度图、湿度图与海拔图使用互相独立的派生种子</strong>，避免三种图层出现同样的纹路。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="biomeCode" title="BiomeDemo.cs（dotnet run）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出示意（上半部分为寒带/海，中部偏热带；字符对应群系见代码中的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chars</code> 字典）：</p>
        <div class="mb-4">
          <Code language="text" :code="biomeOutput" title="📟 Output（示意）" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>倾斜的纬度梯度</strong>：想要「北冷南暖」或更自然的大陆，可把纬度项从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">|y|</code> 改成沿某个方向投影的平面坐标，再叠加噪声。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>规则表驱动</strong>：不要把一长串 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if</code> 硬编码进渲染代码；群系分类是纯函数，单独放一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BiomeRules</code> 类或 JSON 表，策划改数值不用重新编译逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>群系决定玩法</strong>：雨林出草药、雪原刷新冰系怪、沙漠有沙虫、沼泽减慢移速——生成阶段产出的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">biome[x, y]</code> 会被刷怪、采集、音效等多个系统查询。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把地图拆成<strong>独立的图层缓存</strong>：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">height[,]</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">temperature[,]</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">moisture[,]</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">biome[,]</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">tile[,]</code> 各存一份。调试时可以直接把任意一层印成 ASCII 或渲染成调试图，问题一眼就能定位到是哪一层。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            分层数据很像<strong>地图应用的图层</strong>（底图 + 路网 + 天气）：高度图是底图，温度/湿度是叠加图层，生物群系是「按规则合成后的专题图层」。而规则表驱动的分类，就像把一堆 <code class="bg-purple-100 px-1 rounded text-xs font-mono">if/else</code> 换成查表对象 <code class="bg-purple-100 px-1 rounded text-xs font-mono">lookup[tempBand][moistBand]</code>，改配置不改代码。
          </p>
        </aside>
      </section>

      <!-- 6. TileMap 落地 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          完整示例 3：网格 / 瓦片 / TileMapLayer 落地
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数据层完成后，落地 2D 画面通常走 <strong>TileMap</strong>：把高度图每个格子的地形类型映射为图集（atlas）里的一个瓦片编号，再写入格子坐标。
          Godot 4.3 起旧的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMap</code> 节点已标记废弃，推荐直接用 <strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code></strong>；每层放一类东西（地面层、装饰层、碰撞层分开），渲染和排序都更清晰。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600">准备一张横向排列的图集：7 个地形瓦片（深海/浅海/沙/草/森林/岩石/雪），每个 16×16，放在同一行。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600">新建 TileSet：Source 选 <strong>TileSetAtlasSource</strong>，指定图集纹理，设置 Tile Size 16×16，在「Create Tiles in Non-Transparent Texture」里生成 7 个瓦片；Source ID 默认是 0。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600">场景里加一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer</code> 节点（命名 Terrain），把 TileSet 拖进去，挂上下面的 C# 脚本，运行。</span></li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          核心调用只有一句：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetCell(格子坐标, SourceId, 图集坐标)</code>。注意<strong>格子坐标是 Vector2I（格数）</strong>，不是像素坐标；图集坐标是瓦片在图集里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(列, 行)</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="tilemapCode" title="TerrainTileMap.cs（挂在 TileMapLayer 上）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          运行后可在 Output 面板看到类似日志，地图自动铺满 64×40 个瓦片：
        </p>
        <div class="mb-4">
          <Code language="text" :code="tilemapOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么缓存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_tiles</code></strong>：生成时顺手把每个格子的瓦片编号存进数组，之后做碰撞、寻路、鼠标点选（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LocalToMap</code>）都能 O(1) 查表，不用再算一次噪声。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>装饰层与碰撞层</strong>：地面 TileMapLayer 只负责视觉；树、石头等装饰可以在第二个 TileMapLayer 用同一张 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_tiles</code> 随机点缀；碰撞可以用 TileSet 里的物理层给水/山/岩瓦片加碰撞形状，也可以直接按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PickTile</code> 结果查询。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自动过渡（autotile）</strong>：想让沙滩与水/草之间有过渡边，可按「四邻是否同类」算 4 位掩码选变体瓦片（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bitmask</code>），或用 Godot 的地形（Terrain）绘制功能预先做过渡规则。入门先平铺纯色瓦片即可。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>世界坐标换算</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MapToLocal(new Vector2I(x, y))</code> 把格子坐标转成节点本地像素坐标，刷玩家/宝箱/怪物时用得上；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LocalToMap</code> 则相反。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：TileMap 落地的四类坑</strong><br/>
            1. <strong>SourceId / 图集坐标填错</strong>：画面一片空白或全是第一个瓦片；先确认 TileSet 的 Source ID 和瓦片在图集中的行列。<br/>
            2. <strong>把像素坐标传进 SetCell</strong>：格子坐标是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Vector2I(格列, 格行)</code>；需要像素位置先用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">MapToLocal</code>。<br/>
            3. <strong>在 _Process 里每帧 Generate</strong>：每帧重算整张高度图并重设所有格子，帧率断崖式下跌；只在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 或参数变化时生成。<br/>
            4. <strong>照抄旧教程的 TileMap.SetCell(layer, ...)</strong>：4.3+ 请使用 TileMapLayer，少一个 layer 参数，语义更直接。
          </p>
        </aside>
      </section>

      <!-- 7. 种子确定性与接缝 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          种子确定性、边界与区块接缝
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「同一个种子，永远生成同一张地图」是程序化生成最重要的契约：玩家分享种子、联机双方生成一致的世界、测试复现 bug 都靠它。
          确定性来自三件事：<strong>种子固定</strong>、<strong>算法与调用顺序固定</strong>、<strong>不依赖时间 / 系统随机数</strong>。另外，当地图按区块（chunk）分块生成时，区块之间的接缝是最容易翻车的地方。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">种子约定</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一个主种子，派生成百个子种子</strong>：高度用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed</code>，warp 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed + 91</code>，温度用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed + 300</code>，湿度用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed + 700</code>——每个通道互不相关，又能从主种子完整还原。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Random()</code> 无参构造或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random.Shared</code> 参与地形</strong>：它们由系统时钟 / 全局状态播种，每次运行结果不同，种子就失去意义了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>随机序列的顺序也是算法的一部分</strong>：同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random(seed)</code> 逐格调用时结果才可复现；如果中途根据帧率多抽了一次随机数，整张图就变了。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">边界与区块接缝</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果世界分成多个 32×32 的 chunk 动态加载，每个 chunk 必须只依赖「<strong>世界坐标 + 全局种子</strong>」来采样，不能依赖自己在局部数组里的下标，也不能各自做归一化——否则相邻区块的高度不连续、海边出现直线切口，或者归一化亮度不一致导致阈值跳变。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="seamSnippet" title="ChunkSampling.cs（接缝正确写法）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>固定归一化范围</strong>：按 chunk 各自 min-max 归一化是接缝头号元凶。要么用 fBm 输出本就接近的 0..1 区间配合固定阈值，要么用整个世界的预计算 min/max（或把 fBm 理论值域写死）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>边缘留一圈冗余采样</strong>：3D 网格若要在 chunk 边界计算法线 / 平滑过渡，生成时多采样一圈外扩数据（padding），不要拿 chunk 边界直接当世界边界。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>无缝环绕（toroidal）</strong>：少数游戏要求地图左右 / 上下相连。简单做法是对采样坐标做周期映射，或用周期函数混叠；更通用的是在 4D 噪声的高维环面上采样，这里不展开，记住「周期 = 地图尺寸」即可。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：接缝 bug 通常长这样</strong><br/>
            · 相邻 chunk 交界处地形高度突然跳一截 → 采样用了局部坐标或每块单独归一化。<br/>
            · 每一块都长得几乎一样 → 所有 chunk 都从 0 开始采样，正确做法是加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">originX = chunkX * chunkSize</code>。<br/>
            · 内陆边缘出现一条笔直的「海岸线」→ 对 chunk 边缘硬编码了 falloff，岛屿衰减应基于<strong>世界坐标</strong>只在整个世界的外圈生效。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            确定性种子就像 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand.New(rand.NewSource(seed))</code>——单独持有一个带种子的随机源，固定调用顺序就能复现；千万不要在业务里混用包级全局 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Intn</code>。
            chunk 接缝则像<strong>分页接口的游标</strong>：每页数据必须按全局排序键切分，不能每页各自「从 0 开始重新排序编号」，否则页与页之间对不上。
          </p>
        </aside>
      </section>

      <!-- 8. 性能 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          性能：预计算、缓存与分块
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          地形生成天然适合「离线算好、在线查表」。fBm 每格要算 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">octaves</code> 次噪声插值，再加 domain warping 和三张气候图——按 64×40 地图、5 层八度粗算就要做上百万次浮点运算，每帧重算绝对吃不消。
          优化优先级从高到低：<strong>生成一次缓存</strong> → <strong>分块懒加载</strong> → <strong>按需降低八度数</strong> → <strong>多线程并行算数据</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">地图规模</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">格子数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">高度图内存（float）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生成策略建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">64 × 40</td><td class="px-4 py-2 border border-slate-200 font-mono">2,560</td><td class="px-4 py-2 border border-slate-200 font-mono">~10 KB</td><td class="px-4 py-2 border border-slate-200">加载时一次生成，整张常驻缓存</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">256 × 256</td><td class="px-4 py-2 border border-slate-200 font-mono">65,536</td><td class="px-4 py-2 border border-slate-200 font-mono">~256 KB</td><td class="px-4 py-2 border border-slate-200">一次生成；若卡加载界面，放进后台任务</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">1024 × 1024</td><td class="px-4 py-2 border border-slate-200 font-mono">1,048,576</td><td class="px-4 py-2 border border-slate-200 font-mono">~4 MB</td><td class="px-4 py-2 border border-slate-200">只存 <code class="bg-slate-100 px-1 rounded text-xs font-mono">byte[,]</code> 群系/瓦片索引，高度图按 chunk 按需生成</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          最基本的缓存骨架：以区块坐标为 key，生成过的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TerrainChunk</code> 直接复用；三个数组各司其职，瓦片/群系用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">byte</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 就够，不必全程 float。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="cachingSnippet" title="TerrainChunkCache.cs（缓存骨架）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>参数变了才重算</strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed/scale/seaLevel</code> 与上一次生成时对比（或在 Inspector setter 里设脏标记），相同就直接返回缓存；不要每次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> / 切换可见性都重建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后台线程算数据，主线程写节点</strong>：Godot 节点 API（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetCell</code>）只能在主线程调用；可以先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WorkerThreadPool.AddTask</code> 或 C# <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.Run</code> 生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[,]</code> 数据，回到主线程后一次性铺瓦片。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>远离屏幕的 chunk 降八度</strong>：远景不需要 6 层细节，LOD 降成 3 层八度 + 更大 scale 也能保持大致轮廓；或者干脆不生成，等玩家靠近再补。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>别在 _Process 里遍历重算</strong>：即使是「实时预览」的编辑器工具，也只在参数改动时生成；确认用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Stopwatch</code> 量一下单次生成耗时，再决定要不要拆成帧内分片。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先用性能分析器 / Stopwatch 量「生成一次」的真实耗时，再决定优化方向。对 95% 的小型游戏，把生成结果缓存起来就足以把帧时间从几十毫秒降到近似 0；真正需要分块 + 多线程的，是开放世界级大地图。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这就是<strong>「启动时预计算 + 进程内缓存」</strong>：像 Go 服务启动时把字典/规则表加载进内存，请求到来只读不改；多线程生成 chunk 类似 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.WaitGroup</code> 并行处理一批任务，C# 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Task.WhenAll</code> 与 <code class="bg-teal-100 px-1 rounded text-xs font-mono">errgroup</code> 是同一个思路。区别是游戏还多一条铁律：<strong>节点树只能在主线程碰</strong>（像 UIKit / 数据库连接不能跨协程随意操作一样）。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          地形生成的 bug 往往表现为「看起来怪怪的」，而不是编译错误。下面按「现象 → 原因 → 修复」整理高频问题：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">根因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">整张图全是海 / 全是山</td><td class="px-4 py-2 border border-slate-200">高度未归一化，实际值域与阈值不匹配</td><td class="px-4 py-2 border border-slate-200">生成后统计 min/max 并线性拉伸到 0..1，或用分位数海平面</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">地形像规则网格 / 棋盘</td><td class="px-4 py-2 border border-slate-200">fBm 每层用了同一个 seed，或噪声坐标取整</td><td class="px-4 py-2 border border-slate-200">每层 <code class="bg-slate-100 px-1 rounded text-xs font-mono">seed + i * 1013</code>，采样用 float 坐标</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">群系分布违背直觉</td><td class="px-4 py-2 border border-slate-200">温度没做纬度梯度，或没做海拔递减；湿度与温度共用了种子</td><td class="px-4 py-2 border border-slate-200">温度 = 纬度 + 噪声 - 海拔；温/湿通道用独立派生种子</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">换种子结果不变</td><td class="px-4 py-2 border border-slate-200">噪声函数内部用了固定常量种子，或忘了把 seed 传进某个八度</td><td class="px-4 py-2 border border-slate-200">全链路只从一个主种子派生；删除所有 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Random.Shared</code> / 时间种子</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">同种子两次运行结果不同</td><td class="px-4 py-2 border border-slate-200">混用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">new Random()</code> / 字典遍历顺序影响随机调用</td><td class="px-4 py-2 border border-slate-200">生成阶段避免遍历 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Dictionary</code> 决定顺序；需要随机时显式 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Random(seed)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">区块接缝</td><td class="px-4 py-2 border border-slate-200">用局部坐标采样或逐块归一化</td><td class="px-4 py-2 border border-slate-200">采样坐标 = 世界坐标 × scale；归一化范围全局统一</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">TileMap 全空 / 全同瓦片</td><td class="px-4 py-2 border border-slate-200">SourceId、图集坐标或 TileSet 未配置</td><td class="px-4 py-2 border border-slate-200">确认 Source ID 与瓦片行列；先用一个固定坐标测试 SetCell</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">运行时越来越卡</td><td class="px-4 py-2 border border-slate-200">在 _Process 重复生成或重复 SetCell</td><td class="px-4 py-2 border border-slate-200">只在 _Ready 或参数变化时生成，缓存数组结果</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：阈值顺序与类型边界</strong><br/>
            阈值数组一旦不单调（例如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">{ 0.3f, 0.6f, 0.43f, ... }</code>），顺序比较会把 0.5 判成沙滩而不是平原，且不会报错。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">float</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">double</code> 混用会产生隐式转换，噪声工具类统一用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">float</code>（MathF）最省心。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：归一化与固定阈值的关系</strong><br/>
            只要对整张高度图做 min-max 归一化，<strong>海平面占比会随种子漂移</strong>（因为归一化会让极值永远落在 0 和 1）。想要稳定的海陆比例，用分位数选海平面，或固定噪声值域后再套阈值并接受比例浮动——两个方案二选一，不要混着来回改。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结：一条地形生成管线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          回头把整篇串成一条流水线，你会发现程序化地形其实是四层数据的接力：<strong>噪声（原料）→ 高度图（第一层数据）→ 地形/群系分类（第二层数据）→ TileMap / 网格（表现层）</strong>。
          每一层都应该是纯数据、可缓存、可从种子复现的。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>种子</strong>：一个主 seed，派生 warp / 温度 / 湿度等子种子。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>高度图</strong>：fBm + domain warping + 岛屿衰减 → 归一化到 0..1。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>分类</strong>：按海拔阈值切地形（海平面单独控制）；叠加温度/湿度噪声按 Whittaker 表切生物群系。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>落地</strong>：类型 → 瓦片编号 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TileMapLayer.SetCell</code>；结果数组缓存供碰撞、刷怪、寻路查询。</span></li>
        </ol>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节会换一种生成方式——不再依赖连续噪声场，而是在离散网格上用图算法「挖」出结构化空间：迷宫生成（DFS 回溯 / Prim / Kruskal）。你会发现「网格 + 种子 + 纯函数生成器」的工程套路完全通用，只是从噪声变成了随机化图算法。</p>
        </aside>

        <div class="overflow-x-auto">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本页收获</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能做什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">高度图 + fBm + warping</td><td class="px-4 py-2 border border-slate-200">生成自然的海岸线、山脉与岛屿轮廓</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">阈值分类与海平面</td><td class="px-4 py-2 border border-slate-200">把连续高度切成可玩的地形类型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">温度 / 湿度双层噪声</td><td class="px-4 py-2 border border-slate-200">生成有生态分布的生物群系</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">TileMapLayer 与缓存</td><td class="px-4 py-2 border border-slate-200">把数据铺成画面，并保证帧率与确定性</td></tr>
            </tbody>
          </table>
        </div>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-1-noise'" text="← 上一节：噪声基础" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-3-maze'" text="下一节：迷宫生成 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "高度图是什么" },
  { id: "sec-2", name: "fBm 与域扭曲" },
  { id: "sec-3", name: "示例1：高度图" },
  { id: "sec-4", name: "阈值与海平面" },
  { id: "sec-5", name: "生物群系映射" },
  { id: "sec-6", name: "示例3：TileMap" },
  { id: "sec-7", name: "种子与接缝" },
  { id: "sec-8", name: "性能与缓存" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 高度图管线示意图
const heightmapDiagram = `世界地图（64 × 40 格）
        │  每个格子采样一次噪声
        ▼
float[,] height = {
  { 0.12, 0.18, 0.34, 0.51, ... },   ← y = 0，x 向右
  { 0.15, 0.22, 0.41, 0.58, ... },   ← y = 1
  ...
}
        │
        ├── 阈值分类 ──▶ 地形类型（深海/浅海/沙滩/平原/丘陵/山地/雪峰）
        │                        │
        │                        └──▶ TileMapLayer 贴图（表现层）
        ├── 世界高度 ──▶ y = height * maxHeight ──▶ 3D 网格顶点
        └── 温度 / 湿度第二层噪声 ──▶ 生物群系 ──▶ 植被 / 怪物 / 资源表`

// fBm / ridged / domain warping 片段
const fbmSnippet = `// 复用上一节的 Noise2D.Value(x, y, seed)，返回 0..1
public static float Fbm(float x, float y, int seed, int octaves = 5, float lacunarity = 2f, float gain = 0.5f)
{
    float amp = 1f, freq = 1f, sum = 0f, norm = 0f;
    for (int i = 0; i < octaves; i++)
    {
        // 必须给每层不同 seed，否则各层纹路重合出现网格感
        sum += amp * Noise2D.Value(x * freq, y * freq, seed + i * 1013);
        norm += amp;
        amp *= gain;        // 每层振幅减半
        freq *= lacunarity; // 每层频率翻倍
    }
    return sum / norm; // 归一化到 0..1
}

// Ridged 噪声：把圆包折成尖锐山脊，适合山脉
float ridge = 1f - MathF.Abs(2f * Fbm(x, y, seed, 5) - 1f);

// Domain warping：先用低频噪声算坐标偏移，再用偏移后的坐标采样主噪声
float warpX = Fbm(x * 0.5f, y * 0.5f, seed + 91, 3) * 2f - 1f;
float warpY = Fbm(x * 0.5f, y * 0.5f, seed + 92, 3) * 2f - 1f;
float h = Fbm(x + warpX * 0.8f, y + warpY * 0.8f, seed, 5);`

// 完整示例 1：高度图生成
const heightmapCode = `using System;
using System.Text;

public static class Program
{
    private const int W = 56;
    private const int H = 24;
    private const int Seed = 1337;
    private const float Scale = 0.035f;   // 越大特征越碎
    private const float SeaLevel = 0.38f;

    public static void Main()
    {
        float[,] height = GenerateHeightMap(W, H, Seed, Scale);
        Normalize(height);

        float min = float.MaxValue, max = float.MinValue, sum = 0f;
        int water = 0;
        var sb = new StringBuilder();

        for (int y = 0; y < H; y++)
        {
            for (int x = 0; x < W; x++)
            {
                float h = height[x, y];
                min = MathF.Min(min, h);
                max = MathF.Max(max, h);
                sum += h;
                if (h < SeaLevel) water++;
                sb.Append(Symbol(h));
            }
            sb.AppendLine();
        }

        Console.Write(sb.ToString());
        Console.WriteLine($"min={min:F3} max={max:F3} mean={sum / (W * H):F3} water={(100f * water / (W * H)):F1}%");
    }

    private static float[,] GenerateHeightMap(int w, int h, int seed, float scale)
    {
        var map = new float[w, h];
        for (int y = 0; y < h; y++)
        {
            for (int x = 0; x < w; x++)
            {
                float nx = x * scale;
                float ny = y * scale;

                // domain warping：用低频噪声扭曲采样坐标
                float warpX = Fbm(nx * 0.5f + 11.3f, ny * 0.5f + 4.7f, seed + 91, 3) * 2f - 1f;
                float warpY = Fbm(nx * 0.5f + 31.9f, ny * 0.5f + 17.1f, seed + 92, 3) * 2f - 1f;
                float f = Fbm(nx + warpX * 0.8f, ny + warpY * 0.8f, seed, 5);

                // 岛屿衰减：靠边沉入海里，避免地图边缘被硬切断
                float dx = x / (float)(w - 1) * 2f - 1f;
                float dy = y / (float)(h - 1) * 2f - 1f;
                float d = MathF.Sqrt(dx * dx + dy * dy);
                float falloff = MathF.Max(0f, 1f - MathF.Max(0f, d - 0.35f) / 0.65f);
                map[x, y] = f * MathF.Pow(falloff, 1.2f);
            }
        }
        return map;
    }

    // min-max 归一化到 0..1
    private static void Normalize(float[,] map)
    {
        float min = float.MaxValue, max = float.MinValue;
        for (int y = 0; y < map.GetLength(1); y++)
            for (int x = 0; x < map.GetLength(0); x++)
            {
                if (map[x, y] < min) min = map[x, y];
                if (map[x, y] > max) max = map[x, y];
            }
        float inv = 1f / MathF.Max(1e-6f, max - min);
        for (int y = 0; y < map.GetLength(1); y++)
            for (int x = 0; x < map.GetLength(0); x++)
                map[x, y] = (map[x, y] - min) * inv;
    }

    private static char Symbol(float h)
    {
        if (h < SeaLevel) return '~';   // 深海 / 浅海
        if (h < 0.43f) return '.';      // 沙滩
        if (h < 0.58f) return ':';      // 平原
        if (h < 0.72f) return '^';      // 丘陵
        if (h < 0.84f) return '#';      // 山地
        return '@';                     // 雪峰
    }

    // ---- 以下为可复用的确定性噪声工具（原理见上一节）----

    private static float Hash(int x, int y, int seed)
    {
        unchecked
        {
            uint h = (uint)(x * 374761393 + y * 668265263 + seed * 1442695041);
            h = (h ^ (h >> 13)) * 1274126177u;
            h ^= h >> 16;
            return (h & 0xFFFFFFu) / 16777215f; // 0..1
        }
    }

    private static float Value(float x, float y, int seed)
    {
        int xi = (int)MathF.Floor(x);
        int yi = (int)MathF.Floor(y);
        float fx = x - xi, fy = y - yi;
        float u = fx * fx * fx * (fx * (fx * 6f - 15f) + 10f);
        float v = fy * fy * fy * (fy * (fy * 6f - 15f) + 10f);
        float a = Hash(xi, yi, seed);
        float b = Hash(xi + 1, yi, seed);
        float c = Hash(xi, yi + 1, seed);
        float d = Hash(xi + 1, yi + 1, seed);
        float top = a + (b - a) * u;
        float bottom = c + (d - c) * u;
        return top + (bottom - top) * v;
    }

    private static float Fbm(float x, float y, int seed, int octaves)
    {
        float amp = 1f, freq = 1f, sum = 0f, norm = 0f;
        for (int i = 0; i < octaves; i++)
        {
            sum += amp * Value(x * freq, y * freq, seed + i * 1013);
            norm += amp;
            amp *= 0.5f;
            freq *= 2f;
        }
        return sum / norm;
    }
}`

// 示例 1 输出示意
const heightmapOutput = `~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~..::::::::::::::...............~~~~~
~~~~~~~~~~..::::^^^^^:::::::.....::.........~~~~
~~~~~~~..:::^^^@@@@^^^::::::..::^^^^^^::....~~~~~
~~~~~~..::^^^^@@@@@@^^^:::::..::^^^##^^::...~~~~~
~~~~~~..:::^^^@@@@^^^:::::::...:::^^^^^::...~~~~~
~~~~~~~...:::^^^@@^^:::::.....:::::::......~~~~~~
~~~~~~~~...:::^^^^^::::.....::::^^^^^::...~~~~~~~
~~~~~~~~~...:::::......:::::^^^^^^^^::..~~~~~~~~
~~~~~~~~~~........:::::^^^@@@@@^^^::...~~~~~~~~~~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
（……中间若干行省略……）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
min=0.000 max=1.000 mean=0.468 water=30.4%`

// 阈值分类片段
const classifySnippet = `public enum TerrainType { DeepWater, Water, Beach, Plain, Hill, Mountain, Snow }

// 阈值从低到高排列，下标与枚举顺序一一对应
private static readonly float[] UpperBounds = { 0.30f, 0.38f, 0.43f, 0.58f, 0.72f, 0.84f };

public static TerrainType Classify(float h)
{
    for (int i = 0; i < UpperBounds.Length; i++)
        if (h < UpperBounds[i]) return (TerrainType)i;
    return TerrainType.Snow;
}

// 海平面 = Water 的上界：h < 0.38 即水域
public const float SeaLevel = 0.38f;`

// 完整示例 2：生物群系映射
const biomeCode = `using System;
using System.Collections.Generic;
using System.Text;

public static class Program
{
    private const int W = 56;
    private const int H = 16;
    private const int Seed = 2026;
    private const float SeaLevel = 0.36f;

    public static void Main()
    {
        float[,] height = BuildHeight(W, H, Seed);

        var chars = new Dictionary<string, char>
        {
            ["海洋"] = '~', ["沙滩"] = '.', ["雪山"] = 'A', ["雪原"] = '*',
            ["苔原"] = 't', ["针叶林"] = 'T', ["草原"] = 'g', ["温带森林"] = 'f',
            ["沼泽"] = 'm', ["沙漠"] = 'd', ["稀树草原"] = 's', ["雨林"] = 'R',
        };
        var counts = new Dictionary<string, int>();
        var sb = new StringBuilder();

        for (int y = 0; y < H; y++)
        {
            for (int x = 0; x < W; x++)
            {
                // 温度 = 纬度梯度（赤道暖、两极冷）+ 低频噪声 - 海拔递减
                float lat = MathF.Abs(y / (float)(H - 1) * 2f - 1f); // 0=赤道, 1=极地
                float temp = 0.92f - lat * 0.78f;
                temp += (Fbm(x * 0.045f, y * 0.045f, Seed + 300, 3) - 0.5f) * 0.40f;
                temp -= MathF.Max(0f, height[x, y] - 0.55f) * 0.9f;
                temp = MathF.Max(0f, MathF.Min(1f, temp));

                // 湿度：独立派生种子的低频 fBm
                float moist = Fbm(x * 0.06f + 17.3f, y * 0.06f + 9.1f, Seed + 700, 4);
                moist = MathF.Max(0f, MathF.Min(1f, moist * 1.15f - 0.08f));

                string biome = Classify(height[x, y], temp, moist);
                if (counts.ContainsKey(biome)) counts[biome]++;
                else counts[biome] = 1;
                sb.Append(chars[biome]);
            }
            sb.AppendLine();
        }
        Console.Write(sb.ToString());

        var names = new List<string>(counts.Keys);
        names.Sort(StringComparer.Ordinal);
        foreach (string name in names)
        {
            float pct = 100f * counts[name] / (W * H);
            Console.Write($"{name}:{pct:F1}%  ");
        }
        Console.WriteLine();
    }

    // 规则顺序：先水与海岸，再高海拔雪山，最后温度 × 湿度查表
    private static string Classify(float h, float temp, float moist)
    {
        if (h < SeaLevel) return "海洋";
        if (h < SeaLevel + 0.05f) return "沙滩";
        if (h > 0.86f) return "雪山";
        if (temp < 0.25f) return "雪原";
        if (temp < 0.42f) return moist > 0.50f ? "针叶林" : "苔原";
        if (temp < 0.66f) return moist < 0.35f ? "草原" : moist < 0.66f ? "温带森林" : "沼泽";
        return moist < 0.32f ? "沙漠" : moist < 0.62f ? "稀树草原" : "雨林";
    }

    // 海拔层：与示例 1 相同的 fBm + warping + 岛屿衰减 + 全局归一化
    private static float[,] BuildHeight(int w, int h, int seed)
    {
        float[,] map = new float[w, h];
        float min = float.MaxValue, max = float.MinValue;
        for (int y = 0; y < h; y++)
        {
            for (int x = 0; x < w; x++)
            {
                float nx = x * 0.035f;
                float ny = y * 0.035f;
                float wx = Fbm(nx * 0.5f + 11.3f, ny * 0.5f + 4.7f, seed + 91, 3) * 2f - 1f;
                float wy = Fbm(nx * 0.5f + 31.9f, ny * 0.5f + 17.1f, seed + 92, 3) * 2f - 1f;
                float f = Fbm(nx + wx * 0.7f, ny + wy * 0.7f, seed, 5);

                float dx = x / (float)(w - 1) * 2f - 1f;
                float dy = y / (float)(h - 1) * 2f - 1f;
                float d = MathF.Sqrt(dx * dx + dy * dy);
                float fall = MathF.Max(0f, 1f - MathF.Max(0f, d - 0.35f) / 0.65f);
                float v = f * MathF.Pow(fall, 1.2f);

                map[x, y] = v;
                if (v < min) min = v;
                if (v > max) max = v;
            }
        }
        float inv = 1f / MathF.Max(1e-6f, max - min);
        for (int y = 0; y < h; y++)
            for (int x = 0; x < w; x++)
                map[x, y] = (map[x, y] - min) * inv;
        return map;
    }

    private static float Hash(int x, int y, int seed)
    {
        unchecked
        {
            uint h = (uint)(x * 374761393 + y * 668265263 + seed * 1442695041);
            h = (h ^ (h >> 13)) * 1274126177u;
            h ^= h >> 16;
            return (h & 0xFFFFFFu) / 16777215f;
        }
    }

    private static float Value(float x, float y, int seed)
    {
        int xi = (int)MathF.Floor(x);
        int yi = (int)MathF.Floor(y);
        float fx = x - xi, fy = y - yi;
        float u = fx * fx * fx * (fx * (fx * 6f - 15f) + 10f);
        float v = fy * fy * fy * (fy * (fy * 6f - 15f) + 10f);
        float a = Hash(xi, yi, seed);
        float b = Hash(xi + 1, yi, seed);
        float c = Hash(xi, yi + 1, seed);
        float d = Hash(xi + 1, yi + 1, seed);
        float top = a + (b - a) * u;
        float bottom = c + (d - c) * u;
        return top + (bottom - top) * v;
    }

    private static float Fbm(float x, float y, int seed, int octaves)
    {
        float amp = 1f, freq = 1f, sum = 0f, norm = 0f;
        for (int i = 0; i < octaves; i++)
        {
            sum += amp * Value(x * freq, y * freq, seed + i * 1013);
            norm += amp;
            amp *= 0.5f;
            freq *= 2f;
        }
        return sum / norm;
    }
}`

// 示例 2 输出示意
const biomeOutput = `~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~~~~~~~~~~~~~....ttttttTTTTTTTtttt................~~~~~~~~
~~~~~~~~~~...ttTTTTTTTTTTTTTTTTTtt....gggffffgg...~~~~~~~
~~~~~~...ttTTTTTTTTTTTTTTTTTTTTTtt..ggffffffffgg....~~~~~
~~~~~...tTTTTTTTTTTTTTTTffffffttt..gfffffffffffggg...~~~~
~~~~...ttTTTTTTTTTTTTTfffffffgg...gfffffffffffffggg..~~~~
~~~...tttTTTTTTTTTTTfffffgggg...ggffffffffffffffffgg...~~~
~~...ttttTTTTTTTfffffggg...gggggffffffffffffffffffffg...~~
~~...ttttttTTTffffgg.....ggggggffffffffffffffffffffffg...~
~~...tttttttffggg....ggggggggfffffffffffffffffffffffffg...~
... 已省略部分行  ...
沙漠:2.1%  温带森林:18.3%  沼泽:1.6%  沙滩:4.5%  海洋:31.2%  稀树草原:5.4%  草原:6.8%  苔原:2.2%  针叶林:12.1%  雨林:9.5%  雪原:1.1%  雪山:5.2%`

// 完整示例 3：Godot TileMapLayer 地形渲染
const tilemapCode = `using Godot;
using System;

public partial class TerrainTileMap : TileMapLayer
{
    [Export] public int Seed { get; set; } = 2026;
    [Export] public int MapWidth { get; set; } = 64;
    [Export] public int MapHeight { get; set; } = 40;
    [Export] public float NoiseScale { get; set; } = 0.04f;
    [Export] public float SeaLevel { get; set; } = 0.36f;
    // TileSet 里图集 Source 的 ID（默认第一个 source 为 0）
    [Export] public int AtlasSourceId { get; set; } = 0;

    private const int DeepWater = 0;
    private const int ShallowWater = 1;
    private const int Sand = 2;
    private const int Grass = 3;
    private const int Forest = 4;
    private const int Rock = 5;
    private const int Snow = 6;

    private float[,] _height = new float[0, 0];
    private int[,] _tiles = new int[0, 0];

    public override void _Ready()
    {
        Generate(); // 只在进入场景树时生成一次
    }

    public void Generate()
    {
        _height = BuildHeightMap(MapWidth, MapHeight, NoiseScale, Seed);
        _tiles = new int[MapWidth, MapHeight];

        for (int y = 0; y < MapHeight; y++)
        {
            for (int x = 0; x < MapWidth; x++)
            {
                int tile = PickTile(x, y);
                _tiles[x, y] = tile;
                // SetCell：格子坐标(Vector2I) + SourceId + 图集坐标(列, 行)
                SetCell(new Vector2I(x, y), AtlasSourceId, new Vector2I(tile, 0));
            }
        }
        GD.Print($"[Terrain] {MapWidth}x{MapHeight} 完成, seed={Seed}, 水面占比≈{WaterRatio():P0}");
    }

    // O(1) 查询：供寻路、刷怪、鼠标点选复用
    public int GetTile(int x, int y)
    {
        if (x < 0 || y < 0 || x >= MapWidth || y >= MapHeight) return DeepWater;
        return _tiles[x, y];
    }

    private int PickTile(int x, int y)
    {
        float h = _height[x, y];
        if (h < SeaLevel) return h < SeaLevel - 0.08f ? DeepWater : ShallowWater;
        if (h < SeaLevel + 0.06f) return Sand;

        // 第二层噪声：湿度决定低地是草地还是森林
        float moist = Fbm(x * NoiseScale * 1.3f + 40.1f, y * NoiseScale * 1.3f + 8.7f, Seed + 501, 3);
        if (h < 0.70f) return moist > 0.55f ? Forest : Grass;
        if (h < 0.84f) return Rock;
        return Snow;
    }

    private float WaterRatio()
    {
        int water = 0;
        for (int y = 0; y < MapHeight; y++)
            for (int x = 0; x < MapWidth; x++)
                if (_height[x, y] < SeaLevel) water++;
        return water / (float)(MapWidth * MapHeight);
    }

    private static float[,] BuildHeightMap(int w, int h, float scale, int seed)
    {
        float[,] map = new float[w, h];
        float min = float.MaxValue, max = float.MinValue;

        for (int y = 0; y < h; y++)
        {
            for (int x = 0; x < w; x++)
            {
                // 采样坐标 = 全局格坐标 * scale，保证与大世界/区块一致
                float nx = x * scale;
                float ny = y * scale;

                float wx = Fbm(nx * 0.5f + 11.3f, ny * 0.5f + 4.7f, seed + 91, 3) * 2f - 1f;
                float wy = Fbm(nx * 0.5f + 31.9f, ny * 0.5f + 17.1f, seed + 92, 3) * 2f - 1f;
                float f = Fbm(nx + wx * 0.6f, ny + wy * 0.6f, seed, 5);

                float dx = x / (float)(w - 1) * 2f - 1f;
                float dy = y / (float)(h - 1) * 2f - 1f;
                float d = MathF.Sqrt(dx * dx + dy * dy);
                float fall = MathF.Max(0f, MathF.Min(1f, 1f - MathF.Max(0f, d - 0.45f) / 0.55f));
                float v = f * fall;

                map[x, y] = v;
                if (v < min) min = v;
                if (v > max) max = v;
            }
        }

        float inv = 1f / MathF.Max(1e-6f, max - min);
        for (int y = 0; y < h; y++)
            for (int x = 0; x < w; x++)
                map[x, y] = (map[x, y] - min) * inv;
        return map;
    }

    private static float Hash(int x, int y, int seed)
    {
        unchecked
        {
            uint h = (uint)(x * 374761393 + y * 668265263 + seed * 1442695041);
            h = (h ^ (h >> 13)) * 1274126177u;
            h ^= h >> 16;
            return (h & 0xFFFFFFu) / 16777215f;
        }
    }

    private static float Value(float x, float y, int seed)
    {
        int xi = (int)MathF.Floor(x);
        int yi = (int)MathF.Floor(y);
        float fx = x - xi, fy = y - yi;
        float u = fx * fx * fx * (fx * (fx * 6f - 15f) + 10f);
        float v = fy * fy * fy * (fy * (fy * 6f - 15f) + 10f);
        float a = Hash(xi, yi, seed);
        float b = Hash(xi + 1, yi, seed);
        float c = Hash(xi, yi + 1, seed);
        float d = Hash(xi + 1, yi + 1, seed);
        float top = a + (b - a) * u;
        float bottom = c + (d - c) * u;
        return top + (bottom - top) * v;
    }

    private static float Fbm(float x, float y, int seed, int octaves)
    {
        float amp = 1f, freq = 1f, sum = 0f, norm = 0f;
        for (int i = 0; i < octaves; i++)
        {
            sum += amp * Value(x * freq, y * freq, seed + i * 1013);
            norm += amp;
            amp *= 0.5f;
            freq *= 2f;
        }
        return sum / norm;
    }
}`

// TileMap 输出
const tilemapOutput = `[Terrain] 64x40 完成, seed=2026, 水面占比≈28%`

// 接缝正确写法
const seamSnippet = `// ✅ 正确：区块内局部坐标先换算成“世界格坐标”，再乘 scale
int worldX = chunkOriginX + localX;
int worldY = chunkOriginY + localY;
float h = Fbm(worldX * noiseScale, worldY * noiseScale, worldSeed, 5);

// ✅ 正确：阈值使用固定的全局标准（或全局预计算的 min/max）
int tile = h < SeaLevel ? DeepWater : PickLandTile(h);

// ❌ 错误 1：每个区块都从 0 开始采样 —— 每块长得一模一样
// float h = Fbm(localX * noiseScale, localY * noiseScale, worldSeed, 5);

// ❌ 错误 2：每个区块各自 min-max 归一化 —— 交界处高度/阈值跳变
// NormalizeChunk(chunk);

// ❌ 错误 3：对 chunk 边缘统一乘 falloff —— 区块交界处出现直线“海岸线”
// float falloff = EdgeFalloff(chunkWidth, chunkHeight, localX, localY);`

// 缓存骨架
const cachingSnippet = `public sealed class TerrainChunk
{
    public float[,] Height = new float[0, 0]; // 只在调试/3D 时保留
    public byte[,] Biome = new byte[0, 0];    // 群系索引就够
    public byte[,] Tile = new byte[0, 0];     // 瓦片索引
}

public sealed class TerrainChunkCache
{
    private readonly Dictionary<(int X, int Y), TerrainChunk> _chunks = new();

    public TerrainChunk GetChunk(int chunkX, int chunkY)
    {
        var key = (chunkX, chunkY);
        if (_chunks.TryGetValue(key, out TerrainChunk cached))
            return cached; // 命中缓存，不跑噪声

        TerrainChunk chunk = BuildChunk(chunkX, chunkY); // 只在这里算噪声
        _chunks[key] = chunk;
        return chunk;
    }

    private static TerrainChunk BuildChunk(int chunkX, int chunkY)
    {
        // 生成逻辑：用世界坐标采样 -> 写入 Height / Biome / Tile
        return new TerrainChunk();
    }
}`
</script>

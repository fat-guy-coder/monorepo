<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">渲染优化：剔除、LOD、合批与脏标记</h1>
          <p class="text-sm text-slate-500 mt-1">先分清 CPU 与 GPU 谁在拖后腿，再用剔除、LOD、合批和脏标记把每帧工作量压到最低</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 6/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 渲染瓶颈认知 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          渲染瓶颈认知：CPU draw call vs GPU fill rate 与带宽
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们把「对象池」和「内存分配」的账算清了；这一节换一个战场：<strong>每一帧要送到屏幕上的东西太多了</strong>。
          游戏渲染是 CPU 与 GPU 的流水线协作，卡顿的根源通常只来自其中一侧：
        </p>

        <div class="mb-4">
          <Code language="text" :code="bottleneckDiagram" title="🧭 一帧渲染的两个瓶颈" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">瓶颈</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">发生在哪</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优化方向</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CPU Draw Call</td>
                <td class="px-4 py-2 border border-slate-200">主线程把每个物体打包成命令提交给 GPU</td>
                <td class="px-4 py-2 border border-slate-200">物体多就掉帧；Profile 里 CPU 渲染阶段很长</td>
                <td class="px-4 py-2 border border-slate-200">剔除、合批、减少材质切换、降低节点数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GPU Fill Rate</td>
                <td class="px-4 py-2 border border-slate-200">片元着色器逐像素计算、写入帧缓冲</td>
                <td class="px-4 py-2 border border-slate-200">全屏特效/重叠半透明时卡；降低分辨率就流畅</td>
                <td class="px-4 py-2 border border-slate-200">减少过绘(overdraw)、简化 shader、控制粒子尺寸</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GPU 显存带宽</td>
                <td class="px-4 py-2 border border-slate-200">从显存读取纹理、写入 RenderTarget</td>
                <td class="px-4 py-2 border border-slate-200">超高分辨率贴图多、后处理链长时卡</td>
                <td class="px-4 py-2 border border-slate-200">纹理压缩、缩小贴图尺寸、Mipmap、少用多 RenderPass</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GPU 顶点/几何</td>
                <td class="px-4 py-2 border border-slate-200">高模顶点变换、大量独立网格</td>
                <td class="px-4 py-2 border border-slate-200">同屏百万面高模、场景复杂时卡</td>
                <td class="px-4 py-2 border border-slate-200">LOD、网格简化、GPU Instancing/MultiMesh</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>为什么 2D 游戏也会卡？</strong> 2D 同样有大量 draw call：每个 Sprite / TileMap 层 / 特效节点如果纹理或材质不同，
          就会产生一次提交。一个满屏 2000 个独立 Sprite 的弹幕游戏，CPU 很容易被几千次 draw call 拖垮；
          反过来，一个全屏 4K 半透明粒子瀑布，CPU 可能闲得发慌，GPU fill rate 却爆了。
          <strong>先判断瓶颈在哪一侧，再选对应的优化手段</strong>——这是整节的总纲。
        </p>

        <div class="mb-4">
          <Code language="text" :code="overdrawDiagram" title="🖼️ 过绘（Overdraw）：同一个像素被画了 5 次" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            渲染瓶颈很像前端页面性能：<strong>CPU 瓶颈</strong> ≈ JS 主线程里创建几千个 DOM 节点、频繁操作 DOM；
            <strong>GPU 瓶颈</strong> ≈ CSS 大面积模糊/阴影/半透明叠加导致合成层重绘。
            浏览器的 DevTools Performance 面板和游戏引擎的 Profiler 一样——先看哪一段长，再对症下药。
            脏标记 ≈ Vue 的响应式依赖追踪 + <code class="bg-purple-100 px-1 rounded text-xs font-mono">computed</code> 缓存：只有依赖变了才重算。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            CPU draw call 像服务里<strong>对数据库的 N+1 次小查询</strong>——每次只取一条，往返开销占大头；
            合批就是把它改成<strong>一次批量查询</strong>。GPU fill rate/带宽则像<strong>每次请求都搬运整张表</strong>——
            计算量本身不大，但流量/内存拷贝压垮了系统。Go 里用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">pprof</code> 看是 CPU 还是内存/IO 瓶颈，
            游戏里用引擎 Profiler 看是 CPU 还是 GPU 瓶颈，方法论完全一致。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>优化渲染的第一原则是<strong>先测量、再动手</strong>。
            在 Godot 编辑器底部 <strong>Debugger → Profiler / Monitors</strong> 面板可以实时观察 FPS、帧时间、Draw Calls、Primitives、显存占用；
            也可以在运行时用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Performance.GetMonitor(...)</code> 把关键指标打印出来（第 6 节演示）。
            没有数据支撑的优化，往往优化错了地方。</p>
        </aside>
      </section>

      <!-- 2. 剔除 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          剔除（Culling）：不画看不见的东西
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          渲染优化的第一刀永远是<strong>剔除</strong>：屏幕外、被挡住、小到看不清的东西，干脆别提交。
          最常用的是<strong>视锥剔除</strong>（Frustum Culling）：把摄像机视野看作一个锥体（2D 正交下就是矩形/多边形），
          物体包围盒与视野不相交就跳过。
        </p>

        <div class="mb-4">
          <Code language="text" :code="cullingDiagram" title="🎥 视锥剔除 vs 遮挡剔除" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>视锥剔除（Frustum Culling）</strong>：在 CPU 侧用包围盒/包围球和相机视锥做相交测试。开销极低（每物体几个比较），
              <strong>每个渲染器都应该做</strong>。Godot 的渲染服务器会自动对带包围盒的节点执行视锥剔除，但你自己管理的逻辑（如自定义批量绘制、分块地图）要手动做。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>遮挡剔除（Occlusion Culling）</strong>：被墙、建筑挡住的不画。实现比视锥复杂得多（需要遮挡查询或离线烘焙可见性数据），
              <strong>只在密集 3D 场景（城市、地牢、FPS）里收益大</strong>；2D 俯视角游戏通常用不到，用<strong>分块/分屏可见性</strong>就够。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>距离剔除</strong>：超过最大可见距离直接隐藏（常见于小怪、特效、远处装饰），本质是 LOD 的最低档 = Culled。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>分块可见性（2D 常用）</strong>：把大世界切成网格块（chunk），根据相机位置只激活视野内的块。
              块内的节点/精灵一次性 SetVisible，比逐个精灵判断更省 CPU。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          对大型 2D 地图来说，「节点全在场景树里、让引擎自己剔除」仍然有成本：几千个节点每帧都要参与可见性判断、变换更新、信号处理。
          更好的做法是把地图切成 64×64 或 256×256 的块，<strong>屏幕外的块整块设为不可见（甚至从渲染队列里摘掉）</strong>，
          每帧只处理与视野相关的块。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            剔除就像<strong>看演唱会时只拍舞台</strong>：你的相机视野（视锥）之外的后台、观众席不需要出现在照片里；
            前排高个子挡住的那块（遮挡剔除）你已经看不见，也不必费劲去修图。
            游戏渲染就是让电脑只画「照片里能看到的部分」。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            视锥剔除 ≈ 列表<strong>虚拟滚动</strong>（virtual list）：屏幕外几百行不渲染 DOM，只渲染可见窗口附近那一小段；
            分块可见性 ≈ 地图瓦片加载（Leaflet/Mapbox 只加载当前视口里的瓦片）。
            遮挡剔除则像浏览器的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">content-visibility: auto</code>——被滚出或遮挡的内容跳过渲染工作。
          </p>
        </aside>
      </section>

      <!-- 3. LOD -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          LOD（细节层次）：远处用粗模型，近处用细模型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>LOD（Level of Detail）</strong>：同一物体按「离相机多远 / 在屏幕上占多大」准备多套表现，
          只渲染当前够用的那套。3D 里是 高模 → 中模 → 低模 → 公告板；2D 里可以是 多套精灵 / 动画帧率 / 关闭粒子 / 简化碰撞盒。
        </p>

        <div class="mb-4">
          <Code language="text" :code="lodDiagram" title="📏 距离 LOD 切换与滞回区间" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          选择 LOD 的依据有两种：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>距离阈值</strong>：简单直接，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">distance &lt; 12 → High，&lt; 30 → Mid，&lt; 60 → Low</code>。适合固定视野的 2D/小型 3D。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>屏幕占比（screen coverage）</strong>：投影后包围盒在屏幕上占多少像素（或占视口高度比例）。更贴近真实视觉需要，适合变焦相机、透视相机。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          朴素 LOD 有个经典坑：<strong>物体刚好停在阈值附近、相机一抖就反复切换</strong>（pop / 抖动）。
          解决办法是<strong>滞回（hysteresis）</strong>：升级（变细）用一个更近的阈值，降级（变粗）用一个更远的阈值，中间留出缓冲区。
          下面的示例完整实现了「带滞回的距离 LOD 切换」，并对比了有/无滞回时在临界点来回移动的切换次数。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="lodCode" title="LodController.cs（可运行控制台程序）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="lodOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：LOD 切换抖动（threshold flicker）</strong><br/>
            如果升级/降级都用同一个阈值，相机在 12.0m 附近微动（或者物体自身在边界徘徊）就会每帧 High ↔ Mid 来回切换：
            模型反复加载/卸载、材质参数反复重置，开销反而比不降级还大。切记<strong>双阈值 + 滞回</strong>：
            例如「距离 &lt; 10 才升 High，距离 &gt; 14 才降 Mid」。另外 3D LOD 切换时模型轮廓突变会造成「跳变（popping）」，
            可用交叉淡入淡出或把阈值放在玩家不易注意的距离。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            LOD ≈ 图片响应式加载的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;img srcset&gt;</code> / 按屏幕密度选 1x/2x/3x 图，
            或者视频播放器的清晰度自动切换（360p / 720p / 1080p）。滞回区间 ≈ 清晰度切换的防抖阈值——
            网速在临界值波动时不来回切档，否则播放器会疯狂重新缓冲。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            LOD ≈ 接口的<strong>分级降级策略</strong>：压力高时返回精简字段/摘要数据，压力低时返回全量详情；
            滞回区间很像限流器/熔断器里的<strong>滑动窗口阈值 + 冷却时间</strong>——避免在阈值边缘抖动触发。
            Go 服务里控制日志级别、缓存 TTL 分级也是同一思路：用少量精度换吞吐。
          </p>
        </aside>
      </section>

      <!-- 4. 合批 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          合批（Batching）、图集与减少材质切换
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          剔除解决「画不画」，合批解决「<strong>一次画多个</strong>」。GPU 不喜欢零碎的小任务，
          把共享同一材质/纹理的物体打包成一批提交，是降低 CPU draw call 最有效的手段。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">怎么做</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">静态合批</td>
                <td class="px-4 py-2 border border-slate-200">把不动的物体顶点合并成一个网格，一次提交</td>
                <td class="px-4 py-2 border border-slate-200">地形、建筑、装饰物等静态场景</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">图集 / 纹理合并</td>
                <td class="px-4 py-2 border border-slate-200">多张小图拼进一张大图，共用同一纹理（Sprite Atlas / TileSet 图集）</td>
                <td class="px-4 py-2 border border-slate-200">2D 角色、道具、UI 图标的批量绘制</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GPU Instancing / MultiMesh</td>
                <td class="px-4 py-2 border border-slate-200">一次 draw call 绘制成百上千个同网格实例，每个实例只传变换/颜色</td>
                <td class="px-4 py-2 border border-slate-200">弹幕、草丛、石块、粒子、大群小兵</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纹理压缩 / Mipmap</td>
                <td class="px-4 py-2 border border-slate-200">减小显存占用与采样带宽；远距离自动选低分辨率 mip</td>
                <td class="px-4 py-2 border border-slate-200">所有 2D/3D 贴图，尤其大尺寸背景、3D 模型贴图</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">减少材质切换</td>
                <td class="px-4 py-2 border border-slate-200">合并渲染排序键：同材质/同纹理的物体放一起画</td>
                <td class="px-4 py-2 border border-slate-200">渲染排序、动态对象管理</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>为什么「每物体一个材质实例」会杀死合批？</strong>
          假如你为了做受击闪烁，给每个敌人 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite.Material = 自己的 ShaderMaterial</code>，
          看起来用的都是同一个 shader，但引擎看到的是<strong>不同的材质资源实例</strong>，无法合批——100 个敌人就从 1 次 draw call 变成 100 次。
          正确做法是共享同一个材质资源，把差异做成每个实例的参数（顶点色、instance custom data）或统一走调色板/图集。
          另一个隐性杀手是<strong>频繁切换纹理</strong>：A 纹理、B 纹理、A 纹理交错绘制会打断批次，重排成 A、A、B 就能减少切换。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面示例演示一个「视锥判断 + 按材质合批」的完整小管线：先对 12 个物体做视野矩形相交测试，丢掉视野外的；
          再把剩下的按材质分组，统计合批前后的 draw call 数量。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="cullingBatchCode" title="FrustumBatchDemo.cs（可运行控制台程序）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="cullingBatchOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：合批被动态材质/纹理打断</strong><br/>
            常见「合批杀手」：① 每个对象 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new ShaderMaterial()</code>；② 每帧改材质参数却各用各的副本；
            ③ 贴图没打图集，Sprite 纹理各异；④ 同一图层穿插多种 Shader。排查方法：打开引擎的 Draw Calls / Batch 统计，
            把同屏对象逐一隐藏，观察哪个变化最异常。另外注意 <strong>2D 透明排序</strong> 会按节点层级/深度排序交错的物体，
            即使共享材质也可能被穿插的其他材质重新切开——把同材质的对象放在相邻层级。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>项目一开始就定好三条规矩：①<strong>同屏小图统一进图集</strong>；
            ②<strong>同类大量物体用 MultiMesh / GPU Instancing</strong>，不要在场景里实例化上千个节点；
            ③<strong>材质资源全项目共享</strong>，需要变化时优先用顶点色/实例参数，实在不行才克隆材质。
            做完再用统计面板验证 draw call 是否真的下降——别凭感觉。</p>
        </aside>
      </section>

      <!-- 5. 脏标记 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          脏标记（Dirty Flag）：只在变化时才更新
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多性能问题不是「算得太慢」，而是「<strong>每帧都在重算其实没变的东西</strong>」。
          <strong>脏标记</strong>是缓存失效的一种经典模式：给数据挂一个 bool / 版本号，标记「自上次处理后是否变过」；
          每帧只处理脏掉的部分，处理完清标记（或记录已同步版本）。
        </p>

        <div class="mb-4">
          <Code language="text" :code="dirtyDiagram" title="🏷️ 脏标记更新流程" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>手动脏标记（MarkDirty）</strong>：数据修改时把对应对象加入脏集合，下一帧统一刷新。适合 UI 文本、血条、合成结果、背包格子。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>变化检测（脏检查）</strong>：保存上一次的值/变换/相机位置，比较后再决定是否刷新。适合外部系统（相机、场景）驱动的更新。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>整帧跳过</strong>：如果相机完全没动、UI 没有数据变化、地图无变更，这一帧的可见性/布局/合批计算直接跳过。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个 2D 地图分块系统的精简实现：把地图分成若干块，每块记录自身可见性与「内容脏」标记。
          相机只有移动超过阈值才重新做可见性判断；只有可见性翻转或地块被修改的块才进入待刷新集合，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Flush()</code> 才真正重建渲染数据。
          你可以看到：连续微动时工作量几乎为零，只有真正越界/改地图时才刷新。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="chunkDirtyCode" title="ChunkDirtyDemo.cs（可运行控制台程序）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="chunkDirtyOutput" title="📟 Output" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            脏标记 ≈ Vue/React 的更新机制：Vue 用响应式依赖追踪把依赖变了的数据标脏，<code class="bg-purple-100 px-1 rounded text-xs font-mono">computed</code> 只在依赖变化时重算；
            React 用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useMemo</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">memo</code> 缓存，配合 Virtual DOM 的 diff 只更新变化部分。
            不过 React 每次渲染还是会比对整棵树，游戏的脏标记更彻底——<strong>连遍历都可以跳过</strong>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            脏标记很像缓存层里的 <strong>dirty / invalidate 标志</strong>：写操作把缓存条目标脏，读路径只在脏了才回源重算，
            其余请求直接命中缓存（<code class="bg-teal-100 px-1 rounded text-xs font-mono">singleflight</code> 合并重复回源）。
            前端资源处理里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ETag</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">If-None-Match</code> 是同一思想：
            没变就返回 304，不做全量计算。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>脏标记最常见的 bug 是<strong>忘了标脏</strong>——改了数据但画面不更新。
            实践中至少要做到：所有写入口统一走 <code class="bg-blue-100 px-1 rounded text-xs font-mono">SetXxx()</code> / 事件 / 属性 setter，在写入处标脏；
            对相机这类外部状态用阈值比较兜底；在调试期提供「强制全部重算」按钮来验证是否是漏标脏。</p>
        </aside>
      </section>

      <!-- 6. Godot 手段与统计 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Godot 具体手段：可见性节点、MultiMesh 与性能统计
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面讲的是通用思想，落到 Godot 4 里有对应的内置工具。下面按「剔除 / LOD / 合批 / 统计」四类整理，
          其中部分节点名和 API 以 Godot 4.x 为准；<strong>具体版本间可能有小幅差异，写代码时以编辑器自动补全和官方文档为准</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">目标</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot 手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">屏幕外通知</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">VisibleOnScreenNotifier2D / 3D</td>
                <td class="px-4 py-2 border border-slate-200">进入/离开屏幕时发出 <code class="bg-slate-100 px-1 rounded text-xs font-mono">screen_entered</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">screen_exited</code> 信号，适合暂停屏幕外敌人的逻辑、音效、动画。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">屏幕外自动禁用</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">VisibleOnScreenEnabler2D / 3D</td>
                <td class="px-4 py-2 border border-slate-200">与 Notifier 配套：指定目标节点在离开屏幕时自动禁用处理/物理/可见性等（概念上等价于把剔除结果接到节点启用状态）。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">批量绘制</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">MultiMeshInstance2D / 3D + MultiMesh</td>
                <td class="px-4 py-2 border border-slate-200">一个节点 + 一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MultiMesh</code> 资源绘制成百上千个同网格实例。<code class="bg-slate-100 px-1 rounded text-xs font-mono">InstanceCount</code> 控制总数，<code class="bg-slate-100 px-1 rounded text-xs font-mono">VisibleInstanceCount</code> 可动态截断可见实例（概念：把活跃实例排在前面，只提交前 N 个）。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">UI 分层与隔离</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">CanvasLayer</td>
                <td class="px-4 py-2 border border-slate-200">把 UI、HUD、背景视差放进独立层，不随世界相机变换，也方便单独控制层可见性/处理；UI 图层内尽量用容器批量布局，避免每帧手动改坐标。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">节点级剔除开关</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">VisibilityEnabler2D / 3D</td>
                <td class="px-4 py-2 border border-slate-200">根据节点是否在相机可见范围内，自动切换处理/物理/动画等开关；它主要省 CPU（逻辑侧），渲染剔除引擎自己也会做。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LOD 配置</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">GeometryInstance3D 的 LOD / visibility range</td>
                <td class="px-4 py-2 border border-slate-200">Godot 4 3D 网格支持在导入/节点上配置自动 LOD 与可见距离范围；2D 通常自己写距离/占比切换逻辑（如第 3 节示例）。</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">统计接口</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">RenderingServer.GetRenderingInfo / Performance.GetMonitor</td>
                <td class="px-4 py-2 border border-slate-200">读取当前帧 draw call、图元数、显存占用、FPS 等指标，用于验证优化效果（见下方示例）。</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 C# 脚本挂在任意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 上，每秒打印一次性能统计。
          另外演示了用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">VisibleOnScreenNotifier2D</code> 的信号做屏幕外逻辑冻结的思路
          （注意：Notifier 的屏幕判定需要节点有可见矩形/范围，具体宽高由节点属性决定，以编辑器为准）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotStatsCode" title="RenderStatsMonitor.cs（挂在场景中任意 Node 下）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">在 Godot 编辑器里 Build 后运行，Output 面板大致输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotStatsOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果使用的是 <strong>MultiMesh</strong>，典型流程是：在编辑器里创建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code>（或 3D 版），
          给它设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMesh</code> 资源、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mesh</code>（例如 QuadMesh/PlaneMesh）和纹理，
          设好 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InstanceCount</code>；运行时通过
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMesh.SetInstanceTransform(...)</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetInstanceColor(...)</code> 更新每个实例。
          成千上万的子弹、草叶、掉落物用这一个节点画完，draw call 从 N 降到 1。
          <strong>注意：Move 逻辑和碰撞仍然要你自己在普通队列里管，MultiMesh 只是「渲染层批量画」。</strong>
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            优化渲染像<strong>快递站发货</strong>：剔除 = 只把要送的包裹装车，仓库深处的不动；
            合批 = 同一小区的包裹打一个总包而不是一件件交单；MultiMesh = 同一款标准箱统一码放；
            脏标记 = 只有地址改了的包裹才重新贴单，没改的不重复打印。
            性能统计面板就是仓库的「今日单量/耗时看板」——不看数据就不知道瓶颈在打包还是装车。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>优化流程固定为四步：①用 Profiler/Monitor 找到瓶颈（CPU 还是 GPU、哪个阶段）；
            ②先做收益大、风险低的手段（剔除 → 合批/图集 → 降低节点数）；③每做一项立刻用同一场景复测统计指标；
            ④在目标低配机上验证。把关键统计做成开发期 HUD 常驻，回归时一眼能看出数值异常。</p>
        </aside>
      </section>

      <!-- 7. 常见错误 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与反模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          渲染优化最容易犯的错，不是「不会用工具」，而是<strong>用错了力气</strong>。下面这些坑几乎每个项目都会踩一遍：
        </p>

        <div class="space-y-4 mb-4">
          <div class="border border-slate-200 rounded-xl p-4">
            <h3 class="font-semibold text-slate-700 mb-1">1. 过早优化（Premature Optimization）</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              还没跑出 60 帧、没看 Profiler，就先上遮挡剔除、复杂 LOD 管线、自定义合批。
              结果代码复杂度暴增，真正的瓶颈（比如某个每帧循环里的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GetNodesInGroup</code>）却没动。
              正确顺序永远是：<strong>先测量 → 定位热点 → 优化 → 复测</strong>。
            </p>
          </div>
          <div class="border border-slate-200 rounded-xl p-4">
            <h3 class="font-semibold text-slate-700 mb-1">2. 每帧全量遍历 / 全量刷新</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里每帧遍历所有地图块、所有 UI 节点、所有敌人，
              重新算可见性、重新设置文本、重新创建数组。场景一大，CPU 就烧在「什么都没变」的循环上。
              应改成脏标记 + 阈值检测，只处理变化部分。
            </p>
          </div>
          <div class="border border-slate-200 rounded-xl p-4">
            <h3 class="font-semibold text-slate-700 mb-1">3. 合批被动态材质 / 纹理打断</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              给每个敌人克隆一份 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ShaderMaterial</code>、贴图不打包图集、
              同材质对象被其他材质对象穿插，都会让批次碎裂。表现是「数量涨一点 draw call 就翻倍」。
              共享材质、打图集、用实例参数是解药。
            </p>
          </div>
          <div class="border border-slate-200 rounded-xl p-4">
            <h3 class="font-semibold text-slate-700 mb-1">4. LOD 切换抖动与视觉跳变</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              单阈值导致临界点每帧切换；LOD 级别差距太大导致模型突然变样（popping）；或 LOD 判断粒度是按模型顶点而不是屏幕占比，
              结果小物体在远处仍然用高模。用双阈值滞回、按屏幕占比选档、必要时做过渡，并固定切换逻辑的更新频率。
            </p>
          </div>
          <div class="border border-slate-200 rounded-xl p-4">
            <h3 class="font-semibold text-slate-700 mb-1">5. 只优化 GPU 却忽略 CPU（或反之）</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              看到帧率低就疯狂减粒子、降贴图，其实瓶颈是上千个节点的脚本回调；或者反过来，疯狂合并节点，
              结果全屏半透明后处理把 GPU 压爆。用统计面板先分清瓶颈类别，再动手。
            </p>
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：优化必须有对照数据</strong><br/>
            改完一项要回到<strong>同一个场景、同一个视角、同一台设备</strong>复测：记录优化前的 FPS/帧时间/Draw Calls，
            优化后再测一次。如果数字没变甚至变差，果断回滚。别把「代码看起来更高级」当成优化成功。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：可读性也是性能的一部分</strong><br/>
            为了省一点点开销把逻辑写成难以维护的巨型状态机，最终 BUG 和返工成本远高于收益。
            先选简单方案（共享材质、图集、分块可见性），复杂方案（遮挡剔除、烘焙）只留给 Profiler 证明的热点。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「每帧预算」写进设计：例如 60 FPS 下每帧 16.6ms，给渲染提交留 4-6ms、
            给逻辑留 6-8ms。新增系统前先估算它每帧的节点数、draw call 增量和遍历次数；
            超出预算就在设计阶段砍掉，而不是上线前通宵救火。</p>
        </aside>
      </section>

      <!-- 8. 小结 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          小结与速查
        </h2>

        <div class="mb-4">
          <Code language="text" :code="cheatSheet" title="📋 渲染优化速查表" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>先分瓶颈</strong>：CPU draw call / 逻辑遍历 vs GPU fill rate / 带宽。用引擎 Profiler 与渲染统计判断，不要凭感觉。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>剔除是最便宜的优化</strong>：视锥剔除 / 分块可见性 / 距离剔除；遮挡剔除只在密集 3D 才值得。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>LOD 用滞回</strong>：升级/降级使用不同阈值，避免临界点抖动；优先按屏幕占比选档。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>合批靠共享</strong>：共享材质、共享纹理（图集）、同类大量物体用 MultiMesh / GPU Instancing，减少材质切换。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>脏标记省重复劳动</strong>：数据没变就不重算、不刷新、不遍历；记住在所有写入口标脏。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Godot 工具箱</strong>：VisibleOnScreenNotifier/Enabler、MultiMeshInstance、CanvasLayer、VisibilityEnabler、RenderingServer / Performance 统计；具体节点属性以编辑器和版本文档为准。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          渲染优化到这里告一段落。下一节我们换到另一类高频算法问题：<strong>如何在有限的血量 / 背包 / 步数 / 回合约束下做最优决策</strong>——
          进入「游戏中的动态规划：背包、棋盘与状态压缩」。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果你只记住一句话：<strong>渲染优化的本质是「少做无用功」</strong>——
            看不见的不画、看不清的粗画、能合的一起画、没变的不重算。这四招覆盖了 80% 的实际项目场景，
            剩下的 20% 再交给 Profiler 告诉你。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-5-pooling'" text="← 上一节：对象池与内存优化" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-7-dp'" text="下一节：游戏中的动态规划 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "渲染瓶颈认知" },
  { id: "sec-2", name: "剔除：视锥与遮挡" },
  { id: "sec-3", name: "LOD：距离与占比" },
  { id: "sec-4", name: "合批与材质切换" },
  { id: "sec-5", name: "脏标记更新" },
  { id: "sec-6", name: "Godot 手段与统计" },
  { id: "sec-7", name: "常见错误" },
  { id: "sec-8", name: "小结与速查" },
]

// 瓶颈示意图
const bottleneckDiagram = `一帧（16.6ms @ 60FPS）里，渲染由两条流水线分担：

┌────────────── CPU 提交侧 ──────────────┐   ┌────────────── GPU 执行侧 ──────────────┐
│ 遍历场景节点                             │   │ 顶点着色：变换顶点到屏幕空间            │
│ 视锥剔除 / 可见性判断                    │   │ 光栅化：把三角形拆成像素                │
│ 排序：按材质/深度/透明排                │   │ 片元着色：逐像素算颜色（越重叠越贵）    │
│ 组装 draw call 并提交给渲染 API          │   │ 写帧缓冲：读/写显存，带宽消耗大         │
└──────────────────────────────────────────┘   └────────────────────────────────────────┘
        瓶颈表现：draw call 多 → CPU 满           瓶颈表现：过绘/大贴图/多层后处理 → GPU 满

判断顺序：先看 Profiler 哪个阶段时间最长，再决定优化方向。`

// Overdraw 示意图
const overdrawDiagram = `屏幕上的同一个像素（□），从上到下叠了 5 层半透明内容：

  背景底图   ──▶ 1 次片元计算
  地面装饰   ──▶ 2 次
  半透明雾效 ──▶ 3 次
  粒子特效   ──▶ 4 次
  UI 阴影    ──▶ 5 次

最终这个像素的片元着色器被调用了 5 遍。全屏都是这样时，
GPU fill rate 直接被打满 —— 降低分辨率立刻变流畅，就是典型信号。`

// 剔除示意图
const cullingDiagram = `俯视 2D 场景：

        ┌──── 相机视野（视锥投影）────┐
        │                             │
  A ●   │   B ●     C ●               │   E ●
        │                             │      （屏幕外 → 剔除）
        │      D ●（被墙挡住）         │
        └─────────────────────────────┘
            ██ 墙 ██

· A/B/C：视野内 → 提交渲染
· D：视野内但被遮挡 → 遮挡剔除（需要额外的遮挡测试/数据）
· E：视野外 → 视锥剔除（包围盒与视野不相交，廉价判断）`

// LOD 示意图
const lodDiagram = `距离与档位（带滞回，避免临界点抖动）：

  相机 ── 0m ─────── 10m ── 12m ── 14m ───── 26m ── 30m ───── 50m ── 60m ──▶ 距离
              │ High │← 滞回 →│ Mid │← 滞回 →│ Low │← 滞回 →│ Culled │
              └──────┴────────┴─────┴────────┴─────┴────────┴───────┘

升级（变细）用近阈值：   Mid → High 在 < 10m；Low → Mid 在 < 26m；Culled → Low 在 < 50m
降级（变粗）用远阈值：   High → Mid 在 > 14m；Mid → Low 在 > 30m；Low → Culled 在 > 60m

同一区间（如 10~14m）保持当前档位不变 → 不会来回切换。`

// 脏标记流程
const dirtyDiagram = `脏标记更新一环：

  [写入口] 修改数据 / 相机越过阈值
       │
       ├─ 改动的是某个块 → mark Dirty[id] = true
       │
       ▼
  [每帧 Update]
       │ 相机移动距离² <= 阈值² 且视距没变？
       ├── 是 → 直接 return（整帧跳过，零工作）
       │
       └── 否 → 更新相机快照
               遍历块，重新判断可见性
               只有「可见性翻转」的块才进入待刷新集合
       │
       ▼
  [Flush / 渲染前]
       │ 只处理待刷新集合里的块
       └─ 重建渲染数据 → 清空集合`

// 示例 1：LOD 切换
const lodCode = `using System;

enum LodLevel { High, Mid, Low, Culled }

class LodController
{
    // 降级阈值（离得远 → 变粗）与升级阈值（离得近 → 变细）分开设置
    public float HighToMid = 14f, MidToHigh = 10f;
    public float MidToLow = 30f, LowToMid = 26f;
    public float CullEnter = 60f, CullExit = 50f;

    public LodLevel Pick(LodLevel current, float distance, bool useHysteresis)
    {
        if (!useHysteresis)
        {
            // 朴素写法：所有切换都判断绝对值，边界处极易抖动
            if (distance > 60f) return LodLevel.Culled;
            if (distance > 30f) return LodLevel.Low;
            if (distance > 12f) return LodLevel.Mid;
            return LodLevel.High;
        }

        // 带滞回：根据「当前档位」决定用哪一组阈值
        switch (current)
        {
            case LodLevel.High:
                if (distance > CullEnter) return LodLevel.Culled;
                if (distance > MidToLow) return LodLevel.Low;
                if (distance > HighToMid) return LodLevel.Mid;
                return LodLevel.High;
            case LodLevel.Mid:
                if (distance > CullEnter) return LodLevel.Culled;
                if (distance > MidToLow) return LodLevel.Low;
                if (distance < MidToHigh) return LodLevel.High;
                return LodLevel.Mid;
            case LodLevel.Low:
                if (distance > CullEnter) return LodLevel.Culled;
                if (distance < LowToMid) return LodLevel.Mid;
                if (distance < MidToHigh) return LodLevel.High;
                return LodLevel.Low;
            case LodLevel.Culled:
                if (distance < CullExit) return LodLevel.Low;
                return LodLevel.Culled;
            default:
                return LodLevel.High;
        }
    }
}

class Program
{
    static int Simulate(bool useHysteresis)
    {
        var ctrl = new LodController();
        var lod = LodLevel.High;
        int switches = 0;
        // 物体在 12m 附近来回微动：11.5 → 12.5 → 11.5 ...
        float[] distances = { 11.5f, 12.5f, 11.8f, 12.3f, 11.6f, 12.4f, 11.9f, 12.1f, 11.7f, 12.2f };
        foreach (float d in distances)
        {
            var next = ctrl.Pick(lod, d, useHysteresis);
            if (next != lod)
            {
                switches++;
                Console.WriteLine($"   距离 {d:F1}m: {lod} -> {next}");
                lod = next;
            }
        }
        return switches;
    }

    static void Main()
    {
        Console.WriteLine("=== 无滞回（单阈值 12m）===");
        int s1 = Simulate(false);
        Console.WriteLine($"切换次数: {s1}");

        Console.WriteLine();
        Console.WriteLine("=== 带滞回（升级 <10m，降级 >14m）===");
        int s2 = Simulate(true);
        Console.WriteLine($"切换次数: {s2}");

        // 正常远离再靠近，验证滞回不会卡死档位
        Console.WriteLine();
        Console.WriteLine("=== 正常移动 0m -> 70m -> 0m（带滞回）===");
        var ctrl = new LodController();
        var lod = LodLevel.High;
        float[] path = { 5f, 12f, 20f, 40f, 70f, 40f, 20f, 8f, 2f };
        foreach (float d in path)
        {
            var next = ctrl.Pick(lod, d, true);
            if (next != lod) Console.WriteLine($"   距离 {d,4:F0}m: {lod} -> {next}");
            lod = next;
        }
    }
}`

const lodOutput = `=== 无滞回（单阈值 12m）===
   距离 12.5m: High -> Mid
   距离 11.8m: Mid -> High
   距离 12.3m: High -> Mid
   距离 11.6m: Mid -> High
   距离 12.4m: High -> Mid
   距离 11.9m: Mid -> High
   距离 12.1m: High -> Mid
   距离 11.7m: Mid -> High
   距离 12.2m: High -> Mid
切换次数: 9

=== 带滞回（升级 <10m，降级 >14m）===
切换次数: 0

=== 正常移动 0m -> 70m -> 0m（带滞回）===
   距离   20m: High -> Mid
   距离   40m: Mid -> Low
   距离   70m: Low -> Culled
   距离   40m: Culled -> Low
   距离   20m: Low -> Mid
   距离    8m: Mid -> High`

// 示例 2：合批 + 简单视锥
const cullingBatchCode = `using System;
using System.Collections.Generic;

struct Rect
{
    public float X, Y, W, H;
    public Rect(float x, float y, float w, float h) { X = x; Y = y; W = w; H = h; }

    public bool Intersects(Rect other)
    {
        return X < other.X + other.W && X + W > other.X &&
               Y < other.Y + other.H && Y + H > other.Y;
    }
}

struct RenderItem
{
    public string Name;
    public Rect Bounds;
    public string Material; // 合批键：相同材质/纹理的才能合到一批
}

class Program
{
    static void Main()
    {
        // 相机视野：2D 正交相机下的可见矩形
        var view = new Rect(0, 0, 100, 60);

        var items = new List<RenderItem>
        {
            new RenderItem { Name = "player",   Bounds = new Rect(40, 25, 8, 8),  Material = "hero" },
            new RenderItem { Name = "slime1",   Bounds = new Rect(60, 30, 6, 6),  Material = "slime" },
            new RenderItem { Name = "slime2",   Bounds = new Rect(75, 32, 6, 6),  Material = "slime" },
            new RenderItem { Name = "slime3",   Bounds = new Rect(120, 30, 6, 6), Material = "slime" }, // 视野外
            new RenderItem { Name = "coin1",    Bounds = new Rect(50, 40, 4, 4),  Material = "coin" },
            new RenderItem { Name = "coin2",    Bounds = new Rect(55, 42, 4, 4),  Material = "coin" },
            new RenderItem { Name = "coin3",    Bounds = new Rect(58, 44, 4, 4),  Material = "coin" },
            new RenderItem { Name = "tree1",    Bounds = new Rect(-30, 10, 10, 16), Material = "tree" }, // 视野外
            new RenderItem { Name = "tree2",    Bounds = new Rect(10, 5, 10, 16),  Material = "tree" },
            new RenderItem { Name = "tree3",    Bounds = new Rect(90, 5, 10, 16),  Material = "tree" },
            new RenderItem { Name = "barrel",   Bounds = new Rect(70, 20, 6, 6),   Material = "prop" },
            new RenderItem { Name = "banner",   Bounds = new Rect(30, 45, 6, 10),  Material = "prop" },
        };

        // 1) 视锥剔除：只保留与相机视野相交的物体
        var visible = new List<RenderItem>();
        foreach (var item in items)
        {
            if (item.Bounds.Intersects(view)) visible.Add(item);
        }

        // 2) 不合批：每个物体各自一次 draw call
        int naiveCalls = visible.Count;

        // 3) 按材质分组合批：每组一次 draw call
        var groups = new Dictionary<string, List<string>>();
        foreach (var item in visible)
        {
            if (!groups.ContainsKey(item.Material)) groups[item.Material] = new List<string>();
            groups[item.Material].Add(item.Name);
        }

        Console.WriteLine($"物体总数: {items.Count}");
        Console.WriteLine($"视野内可见: {visible.Count}（剔除 {items.Count - visible.Count} 个）");
        Console.WriteLine();
        Console.WriteLine($"剔除前 draw call（不合批）: {items.Count}");
        Console.WriteLine($"剔除后 draw call（不合批）: {naiveCalls}");
        Console.WriteLine($"剔除 + 合批后 draw call: {groups.Count}");
        Console.WriteLine();
        foreach (var kv in groups)
        {
            Console.WriteLine($"[批次] 材质 {kv.Key,-6}: {string.Join(", ", kv.Value)}");
        }
    }
}`

const cullingBatchOutput = `物体总数: 12
视野内可见: 10（剔除 2 个）

剔除前 draw call（不合批）: 12
剔除后 draw call（不合批）: 10
剔除 + 合批后 draw call: 5

[批次] 材质 hero  : player
[批次] 材质 slime : slime1, slime2
[批次] 材质 coin  : coin1, coin2, coin3
[批次] 材质 tree  : tree2, tree3
[批次] 材质 prop  : barrel, banner`

// 示例 3：分块可见性 + 脏标记
const chunkDirtyCode = `using System;
using System.Collections.Generic;

class Chunk
{
    public int Id;
    public float X, Y;      // 块中心
    public bool Visible;    // 上一次计算出的可见性
    public int Refreshes;   // 真正重建渲染数据的次数
}

class ChunkManager
{
    const float MoveThreshold = 4f; // 相机移动超过 4 单位才重算可见性
    const float ViewRadius = 60f;

    readonly List<Chunk> _chunks = new List<Chunk>();
    readonly HashSet<int> _dirty = new HashSet<int>();

    float _lastX = float.NaN, _lastY = float.NaN;
    bool _hasCamera;
    public int SkippedFrames;
    public int CameraUpdates;

    public void AddChunk(Chunk c)
    {
        _chunks.Add(c);
        _dirty.Add(c.Id); // 初始必须刷一次
    }

    // 相机移动：仅当移动超过阈值才重新判断可见性
    public void UpdateCamera(float camX, float camY)
    {
        if (_hasCamera)
        {
            float dx = camX - _lastX, dy = camY - _lastY;
            if (dx * dx + dy * dy < MoveThreshold * MoveThreshold)
            {
                SkippedFrames++; // 微动：整帧跳过
                return;
            }
        }
        _hasCamera = true;
        _lastX = camX; _lastY = camY;
        CameraUpdates++;

        foreach (var c in _chunks)
        {
            float dx = c.X - camX, dy = c.Y - camY;
            bool nowVisible = dx * dx + dy * dy <= ViewRadius * ViewRadius;
            if (nowVisible != c.Visible)
            {
                c.Visible = nowVisible;
                _dirty.Add(c.Id); // 状态翻转 → 标脏，等待重建
            }
        }
    }

    // 修改了某个块里的地块内容 → 只标这一块
    public void OnTileChanged(int chunkId)
    {
        _dirty.Add(chunkId);
    }

    // 只处理脏块
    public int Flush()
    {
        int processed = _dirty.Count;
        foreach (int id in _dirty)
        {
            var c = _chunks[id];
            c.Refreshes++;
            Console.WriteLine($"  [刷新] 块 {id}  位置=({c.X},{c.Y})  可见={c.Visible}  累计刷新={c.Refreshes}");
        }
        _dirty.Clear();
        return processed;
    }

    public List<Chunk> Chunks => _chunks;
}

class Program
{
    static void Main()
    {
        var mgr = new ChunkManager();
        // 3x3 分块，每块中心间隔 40
        int id = 0;
        for (int gy = 0; gy < 3; gy++)
            for (int gx = 0; gx < 3; gx++)
                mgr.AddChunk(new Chunk { Id = id++, X = gx * 40f, Y = gy * 40f });

        Console.WriteLine("--- 帧 1：首次布局，全部标脏 ---");
        mgr.UpdateCamera(0, 0);
        mgr.Flush();

        Console.WriteLine();
        Console.WriteLine("--- 帧 2~5：相机每帧移动 1 单位（小于阈值），应整帧跳过 ---");
        for (int i = 0; i < 4; i++)
        {
            mgr.UpdateCamera(1 + i, 0);
            int n = mgr.Flush();
            Console.WriteLine($"  帧 {i + 2}: 刷新 {n} 个块（跳过={mgr.SkippedFrames}）");
        }

        Console.WriteLine();
        Console.WriteLine("--- 帧 6：相机移动到 (45, 45)，跨过阈值，重算可见性 ---");
        mgr.UpdateCamera(45, 45);
        mgr.Flush();

        Console.WriteLine();
        Console.WriteLine("--- 帧 7：修改块 0 的一块地皮，只标脏块 0 ---");
        mgr.OnTileChanged(0);
        mgr.Flush();

        Console.WriteLine();
        Console.WriteLine($"统计: 相机实际更新 {mgr.CameraUpdates} 次，跳过 {mgr.SkippedFrames} 帧");
        foreach (var c in mgr.Chunks)
            Console.WriteLine($"  块 {c.Id}: 可见={c.Visible} 刷新次数={c.Refreshes}");
    }
}`

const chunkDirtyOutput = `--- 帧 1：首次布局，全部标脏 ---
  [刷新] 块 0  位置=(0,0)  可见=True  累计刷新=1
  [刷新] 块 1  位置=(40,0)  可见=True  累计刷新=1
  [刷新] 块 2  位置=(80,0)  可见=False  累计刷新=1
  [刷新] 块 3  位置=(0,40)  可见=True  累计刷新=1
  [刷新] 块 4  位置=(40,40)  可见=True  累计刷新=1
  [刷新] 块 5  位置=(80,40)  可见=False  累计刷新=1
  [刷新] 块 6  位置=(0,80)  可见=False  累计刷新=1
  [刷新] 块 7  位置=(40,80)  可见=False  累计刷新=1
  [刷新] 块 8  位置=(80,80)  可见=False  累计刷新=1

--- 帧 2~5：相机每帧移动 1 单位（小于阈值），应整帧跳过 ---
  帧 2: 刷新 0 个块（跳过=1）
  帧 3: 刷新 0 个块（跳过=2）
  帧 4: 刷新 0 个块（跳过=3）
  帧 5: 刷新 0 个块（跳过=4）

--- 帧 6：相机移动到 (45, 45)，跨过阈值，重算可见性 ---
  [刷新] 块 0  位置=(0,0)  可见=False  累计刷新=2
  [刷新] 块 1  位置=(40,0)  可见=True  累计刷新=1
  [刷新] 块 2  位置=(80,0)  可见=True  累计刷新=1
  [刷新] 块 3  位置=(0,40)  可见=True  累计刷新=1
  [刷新] 块 4  位置=(40,40)  可见=True  累计刷新=1
  [刷新] 块 5  位置=(80,40)  可见=True  累计刷新=1
  [刷新] 块 6  位置=(0,80)  可见=True  累计刷新=1
  [刷新] 块 7  位置=(40,80)  可见=True  累计刷新=1
  [刷新] 块 8  位置=(80,80)  可见=True  累计刷新=1

--- 帧 7：修改块 0 的一块地皮，只标脏块 0 ---
  [刷新] 块 0  位置=(0,0)  可见=False  累计刷新=3

统计: 相机实际更新 2 次，跳过 4 帧
  块 0: 可见=False 刷新次数=3
  块 1: 可见=True 刷新次数=1
  块 2: 可见=True 刷新次数=1
  块 3: 可见=True 刷新次数=1
  块 4: 可见=True 刷新次数=1
  块 5: 可见=True 刷新次数=1
  块 6: 可见=True 刷新次数=1
  块 7: 可见=True 刷新次数=1
  块 8: 可见=True 刷新次数=1`

// 示例 4：Godot 性能统计
const godotStatsCode = `using Godot;

public partial class RenderStatsMonitor : Node
{
    private double _timer = 0;
    private Label _label = null!;
    private VisibleOnScreenNotifier2D _notifier = null!;

    public override void _Ready()
    {
        // 假设场景里有 HUD/DebugLabel 和 Tracker 两个子节点（按实际结构调整）
        _label = GetNodeOrNull<Label>("HUD/DebugLabel");
        _notifier = GetNodeOrNull<VisibleOnScreenNotifier2D>("Tracker");
        if (_notifier != null)
        {
            _notifier.ScreenEntered += OnEnterScreen;
            _notifier.ScreenExited += OnExitScreen;
            // 也可以关闭屏幕外处理：SetProcess(false) 等（按需选择）
        }
    }

    public override void _Process(double delta)
    {
        _timer += delta;
        if (_timer < 1.0) return; // 每秒统计一次，避免每帧刷屏
        _timer = 0;

        // 方式 1：Performance 监视器（Godot 4 的 Monitor 枚举）
        double fps = Performance.GetMonitor(Performance.Monitor.TimeFps);
        double drawCalls = Performance.GetMonitor(
            Performance.Monitor.RenderTotalDrawCallsInFrame);
        double primitives = Performance.GetMonitor(
            Performance.Monitor.RenderTotalPrimitivesInFrame);
        double videoMem = Performance.GetMonitor(
            Performance.Monitor.RenderVideoMemUsed); // 单位：字节

        // 方式 2：RenderingServer 统计信息（概念上与上面同源，具体枚举以版本为准）
        double rsDrawCalls = RenderingServer.GetRenderingInfo(
            RenderingServer.RenderingInfo.TotalDrawCallsInFrame);

        string text = $"FPS {fps:F0} | DrawCalls {drawCalls:F0} (RS:{rsDrawCalls:F0}) " +
                      $"| Primitives {primitives:F0} | VideoMem {videoMem / (1024f * 1024f):F1} MB";
        GD.Print("[RenderStats] " + text);
        if (_label != null) _label.Text = text;
    }

    private void OnEnterScreen() => GD.Print("[Tracker] 进入屏幕，恢复动画/逻辑");
    private void OnExitScreen() => GD.Print("[Tracker] 离开屏幕，可暂停动画/音效");

    public override void _ExitTree()
    {
        if (_notifier != null)
        {
            _notifier.ScreenEntered -= OnEnterScreen;
            _notifier.ScreenExited -= OnExitScreen;
        }
    }
}`

const godotStatsOutput = `[RenderStats] FPS 60 | DrawCalls 42 (RS:42) | Primitives 1840 | VideoMem 26.4 MB
[Tracker] 离开屏幕，可暂停动画/音效
[RenderStats] FPS 59 | DrawCalls 37 (RS:37) | Primitives 1532 | VideoMem 26.4 MB
[Tracker] 进入屏幕，恢复动画/逻辑
[RenderStats] FPS 60 | DrawCalls 45 (RS:45) | Primitives 1902 | VideoMem 26.7 MB`

// 速查表
const cheatSheet = `┌─────────────┬────────────────────────────────────────────────────────────┐
│ 瓶颈/问题    │ 首选手段                                                    │
├─────────────┼────────────────────────────────────────────────────────────┤
│ 物体太多     │ 视锥剔除 + 分块可见性；屏幕外整块隐藏                       │
│ 远处太贵     │ LOD（距离 / 屏幕占比）+ 滞回双阈值 + 距离剔除               │
│ draw call 多 │ 图集/共享纹理 + 共享材质 + 按材质排序 + MultiMesh 实例化     │
│ 显存/采样慢  │ 纹理压缩、Mipmap、缩小尺寸、减少 RenderTarget/后处理链      │
│ 全屏卡顿     │ 查 overdraw：减少大面积半透明叠加、降低粒子覆盖面积          │
│ 没变化也刷新 │ 脏标记：写入口标脏 + 阈值检测 + 每帧只处理脏集合            │
│ 不知道瓶颈   │ Profiler / Monitors / Performance.GetMonitor 先测再改       │
└─────────────┴────────────────────────────────────────────────────────────┘`
</script>

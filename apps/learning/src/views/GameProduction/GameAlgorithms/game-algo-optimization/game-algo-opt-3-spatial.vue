<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">空间划分：网格哈希 / 四叉树 / BVH</h1>
          <p class="text-sm text-slate-500 mt-1">把「所有人问所有人」的 O(n²) 邻近查询，变成「只问身边几格」的近似 O(n)</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 3/8</span>
        </div>
      </div>
    </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要空间划分 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要空间划分：O(n²) 的邻近查询与碰撞检测
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里大量逻辑都是同一句话：<strong>「谁在谁的附近？」</strong>——子弹是否命中、AI 追哪个目标、爆炸波及谁、单位之间要不要推开。
          最直接的写法是<strong>两两检查</strong>：每个对象遍历其余所有对象算距离。数量变大后计算量按平方爆炸：
        </p>
        <div class="mb-4">
          <Code language="text" :code="complexityChart" title="🧭 两两检查的代价（每帧）" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          300 颗子弹查 400 个敌人是 12 万对，敌人互相查邻居又是 8 万对——每秒上千万次距离计算。
          <strong>关键是绝大多数对象根本不靠近，比较它们纯属浪费。</strong>
          空间划分先按位置给对象分桶，查询时只访问覆盖目标范围的桶，把全局扫描降成局部查询：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结构</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话原理</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">最适合</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">均匀网格哈希</td><td class="px-4 py-2 border border-slate-200">空间切等大格子，格键 → 列表</td><td class="px-4 py-2 border border-slate-200">密度均匀、大量小对象高速移动</td><td class="px-4 py-2 border border-slate-200">弹幕子弹、小兵群、附近敌人查询</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">四叉树 / 八叉树</td><td class="px-4 py-2 border border-slate-200">空间递归对半分四块，自适应疏密</td><td class="px-4 py-2 border border-slate-200">2D 稀疏大地图、静态/慢速对象</td><td class="px-4 py-2 border border-slate-200">小地图可见性、地形建筑、AOI 区域</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">BVH 包围盒层次树</td><td class="px-4 py-2 border border-slate-200">按包围盒二分建二叉树</td><td class="px-4 py-2 border border-slate-200">任意几何、射线查询、3D</td><td class="px-4 py-2 border border-slate-200">射线检测、视锥剔除、物理广相</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像长列表的<strong>虚拟滚动</strong>：不比对全部 DOM，只处理「当前屏幕落在哪几行」。
            也像按首字母建索引的通讯录 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Map&lt;string, User[]&gt;</code>：找姓张的人只查一个桶，而不是遍历整个数组。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            游戏服务器的 <strong>AOI（兴趣区域）同步</strong>就是这套东西：用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[CellID][]Player</code> 分桶，玩家只同步周围 3×3 格的实体。
            数据库 R-Tree、Redis GEO 也是同一思路：先用空间结构剪枝，再对少量候选做精确判断。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            找人不靠一排排问遍全馆（O(n²)），而是按「楼层—区域—书架」划分后只看目标区域。
            四叉树像不断把地图对半细分到街区，BVH 像快递按「省 → 市 → 区 → 站点」层层分包，只拆可能有货的包裹。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本文 C# 示例分纯 .NET 控制台（<code class="bg-blue-100 px-1 rounded text-xs font-mono">using System;</code>，可直接 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet run</code>）与 Godot 脚本（<code class="bg-blue-100 px-1 rounded text-xs font-mono">using Godot;</code>）。<code class="bg-blue-100 px-1 rounded text-xs font-mono">SpatialHash&lt;T&gt;</code> 是纯数据类，可直接放进 Godot 项目使用。</p>
        </aside>
      </section>

      <!-- 2. 均匀网格哈希 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          均匀网格哈希：格子、键打包、查询与移动
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>均匀网格哈希（Uniform Spatial Hash）</strong>把世界切成边长 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cellSize</code> 的正方形格子：
          坐标除以边长再向下取整得到格坐标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(cx, cy)</code>，打包成一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">long</code> 作键，
          值是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;long, List&lt;T&gt;&gt;</code>。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">① 格子大小怎么选</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>经验起点：格子边长 ≈ 最大查询半径</strong>。感知半径 120 就设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cellSize=120</code>，一次圆查询只需 3×3 = 9 格。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>格子太小</strong>：查询要扫 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(2R/cell + 1)²</code> 个格子，对象频繁跨格、移动更新更频繁。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>格子太大</strong>：每格塞太多对象，候选集变大，退化成「格内 O(k²)」，最坏情况全挤一格和暴力无异。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>目标：平均每格 2~8 个对象</strong>。密度不均时调参、多级网格或改用四叉树。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">② 两个整数怎么打包成 long</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          也可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;(int,int), List&lt;T&gt;&gt;</code>，但手动打包成 64 位整数更省：高 32 位存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cx</code>，低 32 位存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cy</code>。
          两个细节必须记住：<strong>取格坐标一定用 Floor</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(int)-0.3f</code> 是 0，会串格）；<strong>低 32 位转 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uint</code> 再按位或</strong>（负数直接转 long 会符号扩展污染高位）。
        </p>
        <div class="mb-4">
          <Code language="text" :code="keyPackNote" title="🔑 键打包的正确写法与负数陷阱" :hiddenToolbar="true" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">③ 查询与移动</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>范围查询</strong>：把查询范围 AABB 换算成格子闭区间 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[minX..maxX] × [minY..maxY]</code>，遍历格内候选再做精确距离判断。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>移动更新</strong>：记录对象当前格；新格键 == 旧格键直接返回（绝大多数帧都在同一格），跨格才从旧格删、往新格加。删除用 swap-remove 达到 O(1)，空格从字典移除防膨胀。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨格大对象</strong>：比格子大的 Boss 只登记中心格会被漏查。正确做法：插入覆盖的所有格子 + 查询去重；或按「点 + 半径」处理，查询半径加上对象最大半径。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：格子调参不是一劳永逸</strong><br/>
            查询半径 100 时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">cell=100</code> 查 9 格、<code class="bg-amber-100 px-1 rounded text-xs font-mono">cell=50</code> 查 25 格、<code class="bg-amber-100 px-1 rounded text-xs font-mono">cell=300</code> 只查 1~4 格但每格候选多几十倍。移动端和 PC 的最优值可能不同，暴露成可调参数。</p>
        </aside>
      </section>

      <!-- 3. 四叉树 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          四叉树：节点分裂 / 合并、增删与 AABB 查询
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          均匀网格怕<strong>密度不均</strong>：一角挤 500 个单位、另一角只有 2 个。<strong>四叉树（Quadtree）</strong>让网格自适应疏密：
          节点对象数超过容量（capacity）且深度未到上限时，切成 4 个象限（NW/NE/SW/SE）并下推对象。稀疏区保持大格子，密集区自动细分。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">插入</td><td class="px-4 py-2 border border-slate-200">从根向下找象限；叶子未满直接放；满了且未到最大深度就分裂再下推</td><td class="px-4 py-2 border border-slate-200">O(log n) 均摊；出根范围直接拒绝</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分裂</td><td class="px-4 py-2 border border-slate-200">生成 4 个子节点各占父区 1/4，原对象分到子节点，父节点清空</td><td class="px-4 py-2 border border-slate-200"><strong>必须设最大深度</strong>，否则同坐标点无限分裂</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">删除</td><td class="px-4 py-2 border border-slate-200">沿坐标找到叶子删除对象，可选向上尝试合并</td><td class="px-4 py-2 border border-slate-200">不合并会残留大量空节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">合并</td><td class="px-4 py-2 border border-slate-200">4 个子节点都是叶子且对象总数 ≤ 容量时收回到父节点</td><td class="px-4 py-2 border border-slate-200">频繁增删时可加滞回阈值防抖动</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AABB 查询</td><td class="px-4 py-2 border border-slate-200">节点框与查询框不相交直接剪枝；相交检查自身对象并递归 4 子节点</td><td class="px-4 py-2 border border-slate-200">平均 O(log n + k)</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">动态对象为什么难：四叉树的软肋</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>移动要「删旧 + 插新」</strong>：重新走树，密集区在边界可能反复触发分裂/合并，比网格哈希换格贵得多。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分裂/合并会分配与丢弃节点</strong>：频繁进行会产生 GC 压力；可初始化时预分配节点数组缓解。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>大对象横跨象限</strong>：常见做法是重复存入多个象限 + 查询去重，或存父节点并在查询时多做精确判断。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>根范围固定</strong>：对象出界会被漏掉，地图边界要留裕量或重建根。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          结论：四叉树适合<strong>相对静态或慢速移动的 2D 大场景</strong>（地形、建筑、AOI 区域、静态碰撞体）；
          几百颗子弹/小兵每帧乱飞，<strong>均匀网格哈希更简单也更快</strong>。3D 场景对应八叉树，很多引擎广相/渲染结构内部用的是 BVH。
        </p>
      </section>

      <!-- 4. BVH -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          BVH：包围盒层次树、构建、射线与范围查询
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>BVH（Bounding Volume Hierarchy）</strong>不按空间等分，而是<strong>按对象分组</strong>：把对象分成两堆各用一个包围盒包住，递归二分直到叶子只剩少量对象。
          每个节点存「包含所有后代的最小 AABB」；查询时盒子不相交就整棵子树剪掉。
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>计算根包围盒</strong>，包住全部对象。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>选切分轴</strong>：常见取中心点分布更长的轴，或按 SAH（表面积启发式）选代价最小的轴与位置。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>分成两堆</strong>：按中心点排序取中位数平分（median split，O(n log n)、稳定）；少于阈值（4~8 个）成为叶子。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>递归构建左右子树</strong>，父 AABB = 左右 AABB 并集。也可自底向上按邻近合并，各有取舍。</span></li>
        </ol>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">遍历方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">剪枝条件</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AABB 范围</td><td class="px-4 py-2 border border-slate-200">根递归；叶子内逐个精确测试</td><td class="px-4 py-2 border border-slate-200">节点 AABB 与查询框不重叠</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">射线</td><td class="px-4 py-2 border border-slate-200">slab 测试穿过节点；维护最近命中距离 best</td><td class="px-4 py-2 border border-slate-200">射线不穿过 AABB 或交点远于 best</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">最近邻</td><td class="px-4 py-2 border border-slate-200">先遍历离查询点更近的子节点</td><td class="px-4 py-2 border border-slate-200">查询点到 AABB 最小距离 ≥ best</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>射线查询的老本行</strong>：子弹射线、视线遮挡、鼠标拾取、GPU 光追里说的 BVH 就是它。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>静态场景建一次反复用</strong>：地形建筑不动；引擎的物理广相、渲染剔除常用 BVH 类结构（具体更新策略由引擎内部决定）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>小范围移动用 Refit</strong>：拓扑不变，自底向上只更新沿途 AABB，O(log n)；动得远或整体变化大就重建，O(n log n)。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与四叉树对比</strong>：BVH 按对象二分，对非均匀尺寸/形状更友好，支持射线更自然。</span></li>
        </ul>
      </section>

      <!-- 5. 三者对比与选型 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          三者对比与选型速查
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">均匀网格哈希</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">四叉树</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">BVH</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">构建</td><td class="px-4 py-2 border border-slate-200">O(n)，边插边建</td><td class="px-4 py-2 border border-slate-200">O(n log n) 或逐点插入</td><td class="px-4 py-2 border border-slate-200">O(n log n)（SAH 更慢）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">范围查询</td><td class="px-4 py-2 border border-slate-200">近似 O(k)</td><td class="px-4 py-2 border border-slate-200">O(log n + k)</td><td class="px-4 py-2 border border-slate-200">O(log n + k)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">移动更新</td><td class="px-4 py-2 border border-slate-200">O(1)（仅跨格改字典）</td><td class="px-4 py-2 border border-slate-200">O(log n) + 可能分裂/合并</td><td class="px-4 py-2 border border-slate-200">refit O(log n) 或重建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">密度不均</td><td class="px-4 py-2 border border-slate-200">怕热点格 / 空格</td><td class="px-4 py-2 border border-slate-200">自适应，较好</td><td class="px-4 py-2 border border-slate-200">按对象分组，较好</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">射线查询</td><td class="px-4 py-2 border border-slate-200">沿射线走格子（DDA），较繁</td><td class="px-4 py-2 border border-slate-200">可做但不自然</td><td class="px-4 py-2 border border-slate-200">最擅长</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度扩展</td><td class="px-4 py-2 border border-slate-200">3D 加第三个键即可</td><td class="px-4 py-2 border border-slate-200">3D 用八叉树</td><td class="px-4 py-2 border border-slate-200">天然支持 2D/3D</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="text" :code="chooseFlow" title="🧭 选型决策树" :hiddenToolbar="true" />
        </div>
      </section>

      <!-- 6. 空间划分 vs 引擎物理 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          自建空间划分 vs Godot 引擎物理：什么时候别重复造轮子
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">Godot 物理引擎内部本来就有广相和碰撞检测，这些需求不需要自己写：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">引擎自带方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">碰到触发区 / 拾取物</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Area2D</code> 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">BodyEntered</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">AreaEntered</code></td><td class="px-4 py-2 border border-slate-200">节点少时最省心，配好碰撞层掩码</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">瞬间查周围有什么</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PhysicsDirectSpaceState2D.IntersectShape</code></td><td class="px-4 py-2 border border-slate-200">不建节点/信号，直接查物理服务器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">射线 / 视线</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IntersectRay</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">RayCast2D</code></td><td class="px-4 py-2 border border-slate-200">精度由物理引擎保证</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">碰撞推挤/弹开</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CharacterBody2D</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">RigidBody2D</code></td><td class="px-4 py-2 border border-slate-200">物理服务器统一解算</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="godotPhysicsQuery" title="HitQueryDemo.cs（引擎物理查询）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>海量轻量实体</strong>：几百上千颗子弹、虫群、弹幕。每个挂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> 意味着几千个节点、信号与形状，开销远大于数组里做一次网格查询。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不需要物理响应、只要「找附近」</strong>：AI 感知、光环治疗、仇恨列表、群体分离——纯数据查询，放网格更直接。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>服务器端/确定性模拟</strong>：纯代码的空间划分可跑在无引擎环境（比如 Go 游戏服务器做 AOI）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象没有物理体</strong>：程序化敌人数据、地图资源点本来就只有坐标，用网格/四叉树管理更简单。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>几十个对象直接用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Area2D</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">PhysicsDirectSpaceState2D</code>；上千个纯数据实体用网格哈希。自建空间划分是把物理广相按玩法裁剪成最轻版本，而不是替代物理引擎做碰撞解算。</p>
        </aside>
      </section>

      <!-- 7. Godot 实战：SpatialHash -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Godot 实战 1：SpatialHash&lt;T&gt; 完整实现与邻近查询
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          完整可运行的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SpatialHash.cs</code>：支持任意半径对象跨格插入（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">halfExtent</code>）、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Insert</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Move</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Remove</code>、圆与矩形查询、跨格去重、复用结果缓冲不分配。
          末尾带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main</code> 演示可直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code>（放进 Godot 项目时删掉 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SpatialHashDemo</code> 类）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="spatialHashCode" title="SpatialHash.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="spatialHashOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结果缓冲由调用方传入</strong>：函数内部先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">results.Clear()</code> 再填充，调用方复用字段列表即可零分配。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨格去重</strong>：大物体在多个格子出现，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashSet&lt;T&gt;</code> 标记本次查询已见过，精确过滤通过后才加入结果。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>移动只在换格时改字典</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Move</code> 对比锚点格，没换格只更新坐标值；空格及时从字典移除。</span></li>
        </ul>
      </section>

      <!-- 8. Godot 实战：QuadTree 与 BVH -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot 实战 2：简化 QuadTree 与 BVH 完整实现
        </h2>
        <h3 class="text-md font-semibold text-slate-700 mb-2">QuadTree：插入 / 分裂 / 删除 / 合并 / AABB 查询</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          完整可运行的 2D 四叉树（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QuadTree.cs</code>）：中心点存储 + 整数 id；容量 2、最大深度 5；删除时自动尝试把 4 个叶子合回父节点。放进 Godot 项目时把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector2</code> 换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot.Vector2</code> 即可。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="quadTreeCode" title="QuadTree.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="quadTreeOutput" title="📟 Output" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">BVH：构建、AABB 范围查询与射线查询</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          完整可运行的 2D BVH（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bvh.cs</code>）：对象用「圆（中心 + 半径）」表示；按中心点沿最长轴排序取中点分割，叶子最多 4 个；提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Query</code> 与最近命中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Raycast</code>（射线方向需归一化）。构建期排序分配是一次性的，查询期零分配。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bvhCode" title="Bvh.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="bvhOutput" title="📟 Output" />
        </div>
      </section>

      <!-- 9. Godot 实战：子弹命中与附近敌人查询 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          Godot 实战 3：用空间划分做子弹命中与附近敌人查询
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SpatialHash&lt;EnemyData&gt;</code> 接到真实玩法：400 个敌人登记在网格；每帧 300 颗纯数据子弹只查附近格子判断命中；每个敌人再查一次 SeekRadius 内邻居；敌人缓慢移动时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Move</code>。全程不创建子弹节点、没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code>。脚本挂在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>，并先把上一节的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SpatialHash.cs</code> 放进项目。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletManagerCode" title="BulletManager.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">Output 每秒打印一次统计：</p>
        <div class="mb-4">
          <Code language="bash" :code="bulletManagerOutput" title="📟 Output" />
        </div>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600"><strong>子弹用纯数据类</strong>：位置、速度、伤害、寿命在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;Bullet&gt;</code> 里，一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueryCircle</code> 判命中，比每颗子弹一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> 轻得多。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600"><strong>查询半径加上对象半径</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletRadius + MaxEnemyRadius</code> 保证贴边也能覆盖，再做精确圆相交判断。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600"><strong>复用查询缓冲</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_queryBuffer</code> 是字段，内部 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clear()</code> 后复用，不会每帧产生大量临时 List。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600"><strong>死亡对象从网格移除</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hp &lt;= 0</code> 时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_grid.Remove(e)</code>，否则子弹还会命中尸体、AI 还会把尸体当邻居。</div></li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：查询返回后不要边遍历边改网格</strong><br/>
            遍历 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_queryBuffer</code> 时改网格是安全的（改的是网格不是缓冲列表）；但如果查询函数直接返回网格内部的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List&lt;T&gt;</code> 引用并在遍历时增删对象，就会抛「集合已修改」或漏元素。统一约定：<strong>查询只写入调用方缓冲，修改网格放在查询循环结束后统一处理。</strong></p>
        </aside>
      </section>

      <!-- 10. 性能调优与基准 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          性能调优：参数、数据结构与基准测试
        </h2>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600"><strong>先测量再优化</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Stopwatch</code> 或 Godot Profiler 看物理/脚本耗时，打印实体数、查询次数、候选数，确认瓶颈真是邻近查询。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600"><strong>扫一遍格子边长</strong>：在真实数量下试查询半径的 0.5× / 1× / 2×，记录平均候选数与耗时；经验值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cellSize ≈ 查询半径</code>，平均每格 2~8 个对象。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600"><strong>减少查询次数</strong>：AI/感知/群体分离每隔 2~4 帧交错更新；远处单位降到 5~10Hz；子弹按距离剔除。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600"><strong>零分配热路径</strong>：复用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;T&gt;</code> 缓冲；不每帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List</code>；不用 LINQ 做过滤/排序；用平方距离避免 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sqrt</code>。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600"><strong>增量维护而不是每帧重建</strong>：插入/移动/删除时更新；只有切关卡、刷新波次等大规模变化才清空重建。</div></li>
        </ol>
        <p class="text-slate-600 mb-2 leading-relaxed"><strong>示意性</strong>耗时对比（开发机、查询半径 120、每帧查询全部对象；真实数值以 Profiler 为准）：</p>
        <div class="mb-4">
          <Code language="text" :code="benchmarkTable" title="📊 性能对比（示意数据）" :hiddenToolbar="true" />
        </div>
      </section>

      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">空间划分的 bug 大多不崩溃，而是「偶尔漏查 / 偶尔打不中 / 帧率周期性抖动」，逐条对照：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">格子太小 / 太大</td><td class="px-4 py-2 border border-slate-200">太小扫几十格；太大单格候选上百导致局部 O(n²)</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">cell ≈ 查询半径</code>，每格 2~8 个，实测调参</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跨格对象只放一个格</td><td class="px-4 py-2 border border-slate-200">大体型 Boss 贴格边，查询扫旁边一格就漏掉</td><td class="px-4 py-2 border border-slate-200">插入覆盖的所有格子 + 去重，或查询半径加对象最大半径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">负数坐标用 (int) 截断</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">(int)(-0.3f) == 0</code>，负半轴对象分到第 0 格</td><td class="px-4 py-2 border border-slate-200">统一 <code class="bg-slate-100 px-1 rounded text-xs font-mono">MathF.Floor(v / cellSize)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">键打包符号扩展</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">| cy</code> 在 cy &lt; 0 时污染高位 x</td><td class="px-4 py-2 border border-slate-200">低位转 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(uint)cy</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧重建结构</td><td class="px-4 py-2 border border-slate-200">每帧清空重新插入，大量分配与 GC 尖刺</td><td class="px-4 py-2 border border-slate-200">持久维护，移动走 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Move</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询返回时修改集合</td><td class="px-4 py-2 border border-slate-200">遍历内部 List 时增删，异常或跳过元素</td><td class="px-4 py-2 border border-slate-200">结果写入外部缓冲，遍历后再统一增删</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">移动时忘清旧格</td><td class="px-4 py-2 border border-slate-200">旧格子留下幽灵副本，一次命中算两次</td><td class="px-4 py-2 border border-slate-200">所有位置变化统一走 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Move</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">坐标 NaN / 极大值</td><td class="px-4 py-2 border border-slate-200">除零或错误冲量让坐标变 NaN，落入异常格键</td><td class="px-4 py-2 border border-slate-200">写入前校验 <code class="bg-slate-100 px-1 rounded text-xs font-mono">float.IsFinite</code> 并夹边界</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询半径漏对象半径</td><td class="px-4 py-2 border border-slate-200">只按子弹半径 4 查格，贴边命中却查不到 20 半径的敌人</td><td class="px-4 py-2 border border-slate-200">查询半径 = 子弹半径 + 目标最大半径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">四叉树对象出界</td><td class="px-4 py-2 border border-slate-200">根 AABB 覆盖不全，<code class="bg-slate-100 px-1 rounded text-xs font-mono">Insert</code> 静默返回 false</td><td class="px-4 py-2 border border-slate-200">根留裕量、检查返回值，必要时扩容重建</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>调试模式下随机抽几个对象，用「暴力遍历全部对象」算期望结果，与空间查询结果对比（顺序无关）做自检，发现漏查能立刻定位是格子/坐标/更新哪一环出错；上线构建用条件编译关掉。</p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心问题</strong>：两两检查 O(n²) 浪费在「根本不靠近」的对象上；空间划分只查附近格子/子树。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>均匀网格哈希</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;long, List&lt;T&gt;&gt;</code> + 64 位键；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Floor</code> 处理负数、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(uint)cy</code> 防符号扩展；移动只在换格时更新；大对象跨格 + 去重。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四叉树</strong>：自适应疏密，适合静态/慢速 2D 场景与 AABB 查询；动态对象要删插与合并，限制深度与容量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>BVH</strong>：按对象分组的层次包围盒，射线与范围查询最好；静态一次建，小幅移动 refit，大改重建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>引擎物理 vs 自建</strong>：少量物理交互用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PhysicsDirectSpaceState2D</code>；上千纯数据实体用自建网格，别两套各管一半。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工程纪律</strong>：增量维护、复用缓冲零分配、平方距离代替开方、先测 Profiler 再调参、调试期暴力对拍自检。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          本节里的「复用结果缓冲」「不要每帧 new」正是下一节的主线：子弹、特效、伤害飘字这些高频创建销毁的对象，如何避免 GC 造成的周期性掉帧。
        </p>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-2-flowfield'" text="← 上一节：流场与进阶寻路" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-4-flocking'" text="下一节：群体行为：Boids / 转向 / 局部避让 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要空间划分" },
  { id: "sec-2", name: "均匀网格哈希" },
  { id: "sec-3", name: "四叉树" },
  { id: "sec-4", name: "BVH 包围盒层次树" },
  { id: "sec-5", name: "三者对比与选型" },
  { id: "sec-6", name: "与 Godot 引擎物理的取舍" },
  { id: "sec-7", name: "Godot 实战：SpatialHash" },
  { id: "sec-8", name: "Godot 实战：QuadTree 与 BVH" },
  { id: "sec-9", name: "Godot 实战：子弹命中查询" },
  { id: "sec-10", name: "性能调优与基准" },
  { id: "sec-11", name: "常见错误" },
  { id: "sec-12", name: "小结" },
]

const complexityChart = `对象数 n | 两两比较对数 n(n-1)/2 | 60fps 下每秒比较次数
---------|------------------------|----------------------
   100   |           4,950        |      ~30 万
   500   |         124,750        |      ~750 万
  1000   |         499,500        |     ~3000 万
  5000   |      12,497,500        |      ~7.5 亿 ← 单帧 20ms+，直接掉帧

空间划分不是为了省一点点，而是让 n 到几千几万时仍能稳定 60fps。`

const keyPackNote = `// ✅ 正确：高 32 位 x，低 32 位 y；低位转 uint 防止负数符号扩展
static long PackKey(int cx, int cy) => ((long)cx << 32) | (uint)cy;
static int UnpackX(long key) => (int)(key >> 32);
static int UnpackY(long key) => (int)(uint)key;

// ✅ 取格坐标：向下取整 Floor，不是向零截断
int cellX = (int)MathF.Floor(x / cellSize);

// ❌ 错误 1：x=-0.2f, cellSize=10 时 (int)(-0.02f) == 0，被分到第 0 格；
//            MathF.Floor(-0.02f) == -1 才是正确的第 -1 格
// ❌ 错误 2：cy=-1 时 (long)cy 符号扩展成高位全 1，
//            ((long)cx << 32) | (long)cy 会污染高位的 cx`

const chooseFlow = `我需要频繁查「附近有什么」
├─ 物理碰撞/触发/推挤？ → 引擎：Area2D 信号 或 PhysicsDirectSpaceState2D
├─ 上千个纯逻辑数据实体？
│    ├─ 射线/3D/任意形状包围盒 → BVH（静态建一次，小幅移动 refit）
│    ├─ 大量高速移动、密度均匀 → 均匀网格哈希（首选，更新 O(1)）
│    └─ 2D 稀疏大地图、静态/慢速 → 四叉树（设容量与最大深度）
└─ 只有几十个？ → 直接两两检查或引擎物理，别过度设计`

const godotPhysicsQuery = `using Godot;
public partial class HitQueryDemo : Node2D
{
    [Export] public float Radius = 120f;
    [Export] public uint Mask = 1u << 1; // 只查第 2 层（敌人）
    public void QueryNearby()
    {
        PhysicsDirectSpaceState2D space = GetWorld2D().DirectSpaceState;
        var query = new PhysicsShapeQueryParameters2D
        {
            Shape = new CircleShape2D { Radius = Radius },
            Transform = new Transform2D(0f, GlobalPosition),
            CollisionMask = Mask, CollideWithBodies = true, CollideWithAreas = false,
        };
        var hits = space.IntersectShape(query, 32); // 最多返回 32 个
        for (int i = 0; i < hits.Count; i++)
            GD.Print($"附近：{((Node2D)hits[i]["collider"]).Name}");
    }
    public bool CastRay(Vector2 to)
    {
        var q = PhysicsRayQueryParameters2D.Create(GlobalPosition, to, 1u << 0);
        return GetWorld2D().DirectSpaceState.IntersectRay(q).Count > 0;
    }
}`

const spatialHashCode = `using System;
using System.Collections.Generic;
public sealed class SpatialHash<T> where T : class
{
    private struct Entry { public float X, Y, HalfExtent; public long Anchor; }
    private readonly float _inv;
    private readonly Dictionary<long, List<T>> _cells = new();
    private readonly Dictionary<T, Entry> _items = new();
    private readonly HashSet<T> _seen = new(); // 跨格对象去重
    public int CellCount => _cells.Count;
    public int ItemCount => _items.Count;
    public SpatialHash(float cellSize)
    {
        if (cellSize <= 0f) throw new ArgumentOutOfRangeException(nameof(cellSize));
        _inv = 1f / cellSize;
    }
    public static long PackKey(int cx, int cy) => ((long)cx << 32) | (uint)cy;
    public static int UnpackX(long key) => (int)(key >> 32);
    public static int UnpackY(long key) => (int)(uint)key;
    // Floor 而不是 (int) 截断，负数区域才不会串格
    private int CellCoord(float v) => (int)MathF.Floor(v * _inv);
    private void CellRange(float x, float y, float h, out int minX, out int minY, out int maxX, out int maxY)
    { minX = CellCoord(x - h); maxX = CellCoord(x + h); minY = CellCoord(y - h); maxY = CellCoord(y + h); }
    private long AnchorOf(float x, float y, float h)
    { CellRange(x, y, h, out int minX, out int minY, out _, out _); return PackKey(minX, minY); }
    private void AddToCells(T item, float x, float y, float h)
    {
        CellRange(x, y, h, out int minX, out int minY, out int maxX, out int maxY);
        for (int cy = minY; cy <= maxY; cy++)
        for (int cx = minX; cx <= maxX; cx++)
        {
            long key = PackKey(cx, cy);
            if (!_cells.TryGetValue(key, out List<T> list)) _cells[key] = list = new List<T>(4);
            list.Add(item);
        }
    }
    private void RemoveFromCells(T item, Entry e)
    {
        CellRange(e.X, e.Y, e.HalfExtent, out int minX, out int minY, out int maxX, out int maxY);
        for (int cy = minY; cy <= maxY; cy++)
        for (int cx = minX; cx <= maxX; cx++)
        {
            long key = PackKey(cx, cy);
            if (!_cells.TryGetValue(key, out List<T> list)) continue;
            int idx = list.IndexOf(item);
            if (idx < 0) continue;
            int last = list.Count - 1;
            list[idx] = list[last]; // swap-remove：O(1) 删除
            list.RemoveAt(last);
            if (list.Count == 0) _cells.Remove(key); // 空格删除，防字典膨胀
        }
    }
    // halfExtent > 0 时自动登记覆盖的所有格子
    public void Insert(T item, float x, float y, float halfExtent = 0f)
    {
        long anchor = AnchorOf(x, y, halfExtent);
        if (_items.TryGetValue(item, out Entry old))
        {
            if (old.Anchor != anchor) { RemoveFromCells(item, old); AddToCells(item, x, y, halfExtent); }
        }
        else AddToCells(item, x, y, halfExtent);
        _items[item] = new Entry { X = x, Y = y, HalfExtent = halfExtent, Anchor = anchor };
    }
    public bool Remove(T item)
    {
        if (!_items.TryGetValue(item, out Entry e)) return false;
        RemoveFromCells(item, e);
        _items.Remove(item);
        return true;
    }
    // 同格内只更新坐标，跨格才动字典
    public bool Move(T item, float x, float y)
    {
        if (!_items.TryGetValue(item, out Entry e)) { Insert(item, x, y); return true; }
        long anchor = AnchorOf(x, y, e.HalfExtent);
        if (anchor == e.Anchor) { e.X = x; e.Y = y; _items[item] = e; return false; }
        RemoveFromCells(item, e);
        AddToCells(item, x, y, e.HalfExtent);
        _items[item] = new Entry { X = x, Y = y, HalfExtent = e.HalfExtent, Anchor = anchor };
        return true;
    }
    public void QueryCircle(float x, float y, float radius, List<T> results)
    {
        results.Clear(); _seen.Clear();
        int minX = CellCoord(x - radius), maxX = CellCoord(x + radius);
        int minY = CellCoord(y - radius), maxY = CellCoord(y + radius);
        for (int cy = minY; cy <= maxY; cy++)
        for (int cx = minX; cx <= maxX; cx++)
        {
            if (!_cells.TryGetValue(PackKey(cx, cy), out List<T> list)) continue;
            for (int i = 0; i < list.Count; i++)
            {
                T item = list[i];
                if (!_seen.Add(item) || !_items.TryGetValue(item, out Entry e)) continue;
                float dx = e.X - x, dy = e.Y - y, reach = radius + e.HalfExtent;
                if (dx * dx + dy * dy <= reach * reach) results.Add(item);
            }
        }
    }
    public void QueryRect(float minX, float minY, float maxX, float maxY, List<T> results)
    {
        results.Clear(); _seen.Clear();
        int cMinX = CellCoord(minX), cMaxX = CellCoord(maxX);
        int cMinY = CellCoord(minY), cMaxY = CellCoord(maxY);
        for (int cy = cMinY; cy <= cMaxY; cy++)
        for (int cx = cMinX; cx <= cMaxX; cx++)
        {
            if (!_cells.TryGetValue(PackKey(cx, cy), out List<T> list)) continue;
            for (int i = 0; i < list.Count; i++)
            {
                T item = list[i];
                if (!_seen.Add(item) || !_items.TryGetValue(item, out Entry e)) continue;
                if (e.X + e.HalfExtent < minX || e.X - e.HalfExtent > maxX) continue;
                if (e.Y + e.HalfExtent < minY || e.Y - e.HalfExtent > maxY) continue;
                results.Add(item);
            }
        }
    }
}
// ---------- 控制台演示（放进 Godot 项目时可删掉这个类） ----------
public static class SpatialHashDemo
{
    public static void Main()
    {
        var grid = new SpatialHash<string>(cellSize: 10f);
        grid.Insert("Enemy-A", 12f, 8f);
        grid.Insert("Enemy-B", 18f, 15f);
        grid.Insert("BigBoss", 5f, 5f, halfExtent: 12f); // 半径 12，跨多格
        var hits = new List<string>();
        grid.QueryCircle(10f, 10f, 6f, hits);
        Console.WriteLine("圆查询: " + string.Join(", ", hits));
        grid.Move("Enemy-A", 50f, 50f);
        grid.QueryCircle(10f, 10f, 6f, hits);
        Console.WriteLine("移走 A 后: " + string.Join(", ", hits));
        grid.Remove("BigBoss");
        grid.QueryCircle(10f, 10f, 6f, hits);
        Console.WriteLine($"移除 Boss 后: {(hits.Count == 0 ? "(空)" : string.Join(", ", hits))} | 格子数={grid.CellCount} 对象数={grid.ItemCount}");
        long key = SpatialHash<string>.PackKey(-3, 7);
        Console.WriteLine($"PackKey(-3,7) 解包 = ({SpatialHash<string>.UnpackX(key)}, {SpatialHash<string>.UnpackY(key)})");
    }
}`

const spatialHashOutput = `圆查询: BigBoss, Enemy-A
移走 A 后: BigBoss
移除 Boss 后: (空) | 格子数=2 对象数=2
PackKey(-3,7) 解包 = (-3, 7)`

const quadTreeCode = `using System;
using System.Collections.Generic;
using System.Numerics;
public readonly struct Aabb
{
    public readonly float MinX, MinY, MaxX, MaxY;
    public Aabb(float minX, float minY, float maxX, float maxY)
    { MinX = minX; MinY = minY; MaxX = maxX; MaxY = maxY; }
    public bool Contains(Vector2 p) => p.X >= MinX && p.X <= MaxX && p.Y >= MinY && p.Y <= MaxY;
    public bool Intersects(in Aabb o)
        => !(MaxX < o.MinX || o.MaxX < MinX || MaxY < o.MinY || o.MaxY < MinY);
    public Aabb Half(int qx, int qy)
    {
        float mx = (MinX + MaxX) * 0.5f, my = (MinY + MaxY) * 0.5f;
        return new Aabb(qx == 0 ? MinX : mx, qy == 0 ? MinY : my,
                        qx == 0 ? mx : MaxX, qy == 0 ? my : MaxY);
    }
}
public sealed class QuadTree
{
    private sealed class Node
    {
        public Aabb Bounds;
        public int Depth;
        public readonly List<(Vector2 pos, int id)> Items = new();
        public Node[] Children; // null = 叶子
    }
    private readonly int _capacity, _maxDepth;
    private readonly Node _root;
    public QuadTree(Aabb bounds, int capacity = 8, int maxDepth = 6)
    { _capacity = capacity; _maxDepth = maxDepth; _root = new Node { Bounds = bounds }; }
    private static int QuadrantOf(Node node, Vector2 p)
    {
        float mx = (node.Bounds.MinX + node.Bounds.MaxX) * 0.5f;
        float my = (node.Bounds.MinY + node.Bounds.MaxY) * 0.5f;
        return (p.Y >= my ? 2 : 0) + (p.X >= mx ? 1 : 0);
    }
    private void Subdivide(Node node)
    {
        node.Children = new Node[4];
        for (int q = 0; q < 4; q++)
            node.Children[q] = new Node { Bounds = node.Bounds.Half(q & 1, q >> 1), Depth = node.Depth + 1 };
    }
    public bool Insert(Vector2 pos, int id)
    {
        Node node = _root;
        while (true)
        {
            if (!node.Bounds.Contains(pos)) return false; // 出界：拒绝
            if (node.Children == null)
            {
                if (node.Items.Count < _capacity || node.Depth >= _maxDepth)
                { node.Items.Add((pos, id)); return true; }
                Subdivide(node);
                for (int i = 0; i < node.Items.Count; i++)
                    node.Children[QuadrantOf(node, node.Items[i].pos)].Items.Add(node.Items[i]);
                node.Items.Clear();
            }
            node = node.Children[QuadrantOf(node, pos)];
        }
    }
    public bool Remove(Vector2 pos, int id) => RemoveNode(_root, pos, id);
    private bool RemoveNode(Node node, Vector2 pos, int id)
    {
        if (!node.Bounds.Contains(pos)) return false;
        if (node.Children == null)
        {
            for (int i = 0; i < node.Items.Count; i++)
            {
                if (node.Items[i].id != id) continue;
                node.Items[i] = node.Items[^1];
                node.Items.RemoveAt(node.Items.Count - 1);
                return true;
            }
            return false;
        }
        bool removed = RemoveNode(node.Children[QuadrantOf(node, pos)], pos, id);
        if (removed) TryCollapse(node);
        return removed;
    }
    // 4 个子节点都是叶子且对象总数 <= 容量，就坍缩回父节点
    private void TryCollapse(Node node)
    {
        if (node.Children == null) return;
        int total = 0;
        for (int c = 0; c < 4; c++)
        {
            if (node.Children[c].Children != null) return;
            total += node.Children[c].Items.Count;
        }
        if (total > _capacity) return;
        for (int c = 0; c < 4; c++) node.Items.AddRange(node.Children[c].Items);
        node.Children = null;
    }
    public void Query(in Aabb area, List<int> results)
    { results.Clear(); QueryNode(_root, in area, results); }
    private void QueryNode(Node node, in Aabb area, List<int> results)
    {
        if (!node.Bounds.Intersects(in area)) return; // 不相交：整棵子树剪掉
        for (int i = 0; i < node.Items.Count; i++)
            if (area.Contains(node.Items[i].pos)) results.Add(node.Items[i].id);
        if (node.Children == null) return;
        for (int c = 0; c < 4; c++) QueryNode(node.Children[c], in area, results);
    }
}
public static class QuadTreeDemo
{
    public static void Main()
    {
        var tree = new QuadTree(new Aabb(0f, 0f, 100f, 100f), capacity: 2, maxDepth: 5);
        var hits = new List<int>();
        for (int i = 1; i <= 4; i++) // 左上角连续塞 4 个点，超过容量 2 触发分裂
            tree.Insert(new Vector2(8 + i * 2, 8 + i * 2), i);
        tree.Insert(new Vector2(80, 80), 5);
        tree.Insert(new Vector2(85, 20), 6);
        tree.Query(new Aabb(0, 0, 20, 20), hits); hits.Sort();
        Console.WriteLine("左上查询: " + string.Join(",", hits));
        tree.Query(new Aabb(75, 15, 90, 85), hits); hits.Sort();
        Console.WriteLine("右侧查询: " + string.Join(",", hits));
        for (int i = 1; i <= 3; i++) tree.Remove(new Vector2(8 + i * 2, 8 + i * 2), i);
        tree.Query(new Aabb(0, 0, 20, 20), hits); hits.Sort();
        Console.WriteLine("删除 1/2/3 后: " + string.Join(",", hits));
        Console.WriteLine("越界插入 (150,150): " + tree.Insert(new Vector2(150, 150), 7));
    }
}`

const quadTreeOutput = `左上查询: 2,3,4
右侧查询: 5,6
删除 1/2/3 后: 4
越界插入 (150,150): False`

const bvhCode = `using System;
using System.Collections.Generic;
using System.Numerics;
public readonly struct Box2
{
    public readonly Vector2 Min, Max;
    public Box2(Vector2 min, Vector2 max) { Min = min; Max = max; }
    public static Box2 FromCircle(Vector2 c, float r) => new Box2(c - new Vector2(r), c + new Vector2(r));
    public static Box2 Union(in Box2 a, in Box2 b) => new Box2(Vector2.Min(a.Min, b.Min), Vector2.Max(a.Max, b.Max));
    public bool Intersects(in Box2 o) => !(Max.X < o.Min.X || o.Max.X < Min.X || Max.Y < o.Min.Y || o.Max.Y < Min.Y);
}
public sealed class Bvh
{
    private const int LeafSize = 4;
    private struct Prim { public Vector2 Pos; public float Radius; public int Id; }
    private sealed class Node { public Box2 Bounds; public int Left = -1, Right = -1, Start, Count; }
    private readonly List<Node> _nodes = new();
    private Prim[] _prims = Array.Empty<Prim>();
    // 构建：按中心点沿最长轴排序取中点分割
    public void Build(List<(Vector2 pos, float radius, int id)> items)
    {
        _prims = new Prim[items.Count];
        for (int i = 0; i < items.Count; i++)
            _prims[i] = new Prim { Pos = items[i].pos, Radius = items[i].radius, Id = items[i].id };
        _nodes.Clear();
        if (_prims.Length > 0) BuildNode(0, _prims.Length);
    }
    private int BuildNode(int start, int count)
    {
        int index = _nodes.Count;
        _nodes.Add(new Node());
        Vector2 pos0 = _prims[start].Pos;
        Box2 bounds = Box2.FromCircle(pos0, _prims[start].Radius);
        Box2 centers = new Box2(pos0, pos0);
        for (int i = start + 1; i < start + count; i++)
        {
            bounds = Box2.Union(bounds, Box2.FromCircle(_prims[i].Pos, _prims[i].Radius));
            centers = Box2.Union(centers, new Box2(_prims[i].Pos, _prims[i].Pos));
        }
        Node node = _nodes[index];
        node.Bounds = bounds;
        if (count <= LeafSize) { node.Start = start; node.Count = count; return index; }
        int axis = (centers.Max.X - centers.Min.X) >= (centers.Max.Y - centers.Min.Y) ? 0 : 1;
        // 构建期一次性排序（分配可接受）；查询期零分配才是重点
        Array.Sort(_prims, start, count, Comparer<Prim>.Create((a, b) =>
            axis == 0 ? a.Pos.X.CompareTo(b.Pos.X) : a.Pos.Y.CompareTo(b.Pos.Y)));
        int mid = start + count / 2;
        node.Left = BuildNode(start, mid - start);
        node.Right = BuildNode(mid, start + count - mid);
        return index;
    }
    public void Query(Box2 area, List<int> results)
    { results.Clear(); if (_nodes.Count > 0) QueryNode(0, in area, results); }
    private void QueryNode(int index, in Box2 area, List<int> results)
    {
        Node node = _nodes[index];
        if (!node.Bounds.Intersects(in area)) return; // 不相交则剪枝
        if (node.Left < 0)
        {
            for (int i = node.Start; i < node.Start + node.Count; i++)
                if (Box2.FromCircle(_prims[i].Pos, _prims[i].Radius).Intersects(in area))
                    results.Add(_prims[i].Id);
            return;
        }
        QueryNode(node.Left, in area, results);
        QueryNode(node.Right, in area, results);
    }
    // 射线查询：dir 需归一化，返回最近命中的 id
    public bool Raycast(Vector2 origin, Vector2 dir, float maxDist, out int hitId)
    {
        hitId = -1;
        float best = maxDist;
        return _nodes.Count > 0 && RayNode(0, origin, dir, ref best, ref hitId);
    }
    private bool RayNode(int index, Vector2 o, Vector2 d, ref float best, ref int hitId)
    {
        Node node = _nodes[index];
        if (!RayBox(node.Bounds, o, d, best)) return false; // 射线不过盒，整棵子树剪掉
        if (node.Left < 0)
        {
            bool found = false;
            for (int i = node.Start; i < node.Start + node.Count; i++)
            {
                Vector2 oc = _prims[i].Pos - o;
                float t = Vector2.Dot(oc, d);
                if (t < 0f || t > best) continue;
                if (oc.LengthSquared() - t * t <= _prims[i].Radius * _prims[i].Radius)
                { best = t; hitId = _prims[i].Id; found = true; }
            }
            return found;
        }
        bool hitL = RayNode(node.Left, o, d, ref best, ref hitId);
        return RayNode(node.Right, o, d, ref best, ref hitId) || hitL;
    }
    // 射线与 AABB 的 slab 测试
    private static bool RayBox(in Box2 b, Vector2 o, Vector2 d, float maxDist)
    {
        float tmin = 0f, tmax = maxDist;
        for (int axis = 0; axis < 2; axis++)
        {
            float origin = axis == 0 ? o.X : o.Y, dir = axis == 0 ? d.X : d.Y;
            float min = axis == 0 ? b.Min.X : b.Min.Y, max = axis == 0 ? b.Max.X : b.Max.Y;
            if (MathF.Abs(dir) < 1e-6f) { if (origin < min || origin > max) return false; continue; }
            float t1 = (min - origin) / dir, t2 = (max - origin) / dir;
            if (t1 > t2) (t1, t2) = (t2, t1);
            tmin = MathF.Max(tmin, t1);
            tmax = MathF.Min(tmax, t2);
            if (tmin > tmax) return false;
        }
        return true;
    }
}
public static class BvhDemo
{
    public static void Main()
    {
        var items = new List<(Vector2, float, int)>
        {
            (new Vector2(10, 10), 2f, 1), (new Vector2(12, 11), 2f, 2), (new Vector2(80, 80), 3f, 3),
            (new Vector2(82, 78), 2f, 4), (new Vector2(50, 50), 2f, 5), (new Vector2(20, 70), 2f, 6),
            (new Vector2(85, 20), 2f, 7), (new Vector2(55, 55), 2f, 8),
        };
        var bvh = new Bvh();
        bvh.Build(items);
        var hits = new List<int>();
        bvh.Query(new Box2(new Vector2(0, 0), new Vector2(25, 25)), hits); hits.Sort();
        Console.WriteLine("范围查询: " + string.Join(",", hits));
        bool hit = bvh.Raycast(new Vector2(0, 10), Vector2.UnitX, 100f, out int id);
        Console.WriteLine("射线命中: " + (hit ? id.ToString() : "无"));
    }
}`

const bvhOutput = `范围查询: 1,2
射线命中: 1`

const bulletManagerCode = `using System.Collections.Generic;
using Godot;
public sealed class EnemyData
{
    public int Id;
    public Vector2 Position;
    public float Radius = 12f;
    public float Hp = 30f;
}
public partial class BulletManager : Node2D
{
    private sealed class Bullet
    {
        public Vector2 Position, Velocity;
        public float Damage, Life;
        public bool Alive;
    }
    private const float MaxEnemyRadius = 12f;
    [Export] public float CellSize = 96f;
    [Export] public float BulletRadius = 4f;
    [Export] public float SeekRadius = 160f;
    [Export] public int BulletCount = 300;
    [Export] public int EnemyCount = 400;
    private readonly List<EnemyData> _enemies = new();
    private readonly List<Bullet> _bullets = new();
    private readonly List<EnemyData> _queryBuffer = new(64); // 复用缓冲：不每帧 new
    private SpatialHash<EnemyData> _grid; // 来自 SpatialHash.cs
    private float _statTimer;
    public override void _Ready()
    {
        _grid = new SpatialHash<EnemyData>(CellSize);
        var rng = new RandomNumberGenerator();
        rng.Randomize();
        Vector2 area = GetViewportRect().Size;
        for (int i = 0; i < EnemyCount; i++)
        {
            var e = new EnemyData
            {
                Id = i,
                Position = new Vector2(rng.RandfRange(20f, area.X - 20f), rng.RandfRange(20f, area.Y - 20f)),
            };
            _enemies.Add(e);
            _grid.Insert(e, e.Position.X, e.Position.Y, e.Radius); // 跨格登记
        }
        for (int i = 0; i < BulletCount; i++)
        {
            float angle = rng.RandfRange(0f, Mathf.Tau);
            _bullets.Add(new Bullet
            {
                Position = area * 0.5f, Damage = 10f, Life = 2.5f, Alive = true,
                Velocity = new Vector2(Mathf.Cos(angle), Mathf.Sin(angle)) * rng.RandfRange(180f, 320f),
            });
        }
    }
    public override void _PhysicsProcess(double delta)
    {
        float dt = (float)delta;
        // 1) 子弹：只查自身附近的格子，不再遍历全部敌人
        float bulletQueryR = BulletRadius + MaxEnemyRadius;
        for (int i = 0; i < _bullets.Count; i++)
        {
            Bullet b = _bullets[i];
            if (!b.Alive) continue;
            b.Position += b.Velocity * dt;
            b.Life -= dt;
            if (b.Life <= 0f) { b.Alive = false; continue; }
            _grid.QueryCircle(b.Position.X, b.Position.Y, bulletQueryR, _queryBuffer);
            for (int k = 0; k < _queryBuffer.Count; k++)
            {
                EnemyData e = _queryBuffer[k];
                float dx = e.Position.X - b.Position.X, dy = e.Position.Y - b.Position.Y;
                float rr = BulletRadius + e.Radius;
                if (dx * dx + dy * dy <= rr * rr)
                {
                    e.Hp -= b.Damage;
                    b.Alive = false;
                    if (e.Hp <= 0f) _grid.Remove(e); // 尸体移出网格
                    break;
                }
            }
        }
        // 2) AI：每个敌人查询 SeekRadius 内的邻居（可做追击/分离）
        for (int i = 0; i < _enemies.Count; i++)
        {
            EnemyData e = _enemies[i];
            if (e.Hp > 0f) _grid.QueryCircle(e.Position.X, e.Position.Y, SeekRadius, _queryBuffer);
        }
        // 3) 敌人缓慢移动并更新网格
        float t = Time.GetTicksMsec() * 0.001f;
        for (int i = 0; i < _enemies.Count; i++)
        {
            EnemyData e = _enemies[i];
            if (e.Hp <= 0f) continue;
            e.Position += new Vector2(Mathf.Cos(t + e.Id), Mathf.Sin(t + e.Id * 1.7f) * 0.6f) * 4f * dt;
            _grid.Move(e, e.Position.X, e.Position.Y);
        }
        // 4) 每秒打印统计
        _statTimer += dt;
        if (_statTimer >= 1f)
        {
            _statTimer = 0f;
            int aliveEnemies = 0, aliveBullets = 0;
            for (int i = 0; i < _enemies.Count; i++) if (_enemies[i].Hp > 0f) aliveEnemies++;
            for (int i = 0; i < _bullets.Count; i++) if (_bullets[i].Alive) aliveBullets++;
            GD.Print($"[BulletManager] 敌人 {aliveEnemies}/{_enemies.Count} | 存活子弹 {aliveBullets}/{_bullets.Count} | 网格格数 {_grid.CellCount}");
        }
    }
}`

const bulletManagerOutput = `[BulletManager] 敌人 368/400 | 存活子弹 212/300 | 网格格数 47
[BulletManager] 敌人 355/400 | 存活子弹 0/300 | 网格格数 45`

const benchmarkTable = `2D 邻近查询，每帧对全部对象做一次半径查询，示意性结果：

对象数 n | 暴力两两检查 | 网格哈希(cell≈R) | 四叉树(静态)
---------|--------------|------------------|---------------
   500   |    ~1.2 ms   |      ~0.04 ms    |     ~0.06 ms
  1000   |    ~4.8 ms   |      ~0.07 ms    |     ~0.12 ms
  2000   |   ~19.0 ms   |      ~0.15 ms    |     ~0.25 ms
  5000   |   ~120  ms   |      ~0.40 ms    |     ~0.65 ms

网格哈希 / 四叉树优势在「只访问局部格子」；所有对象挤在同一格
或查询半径很大时优势缩小；网格哈希更新最便宜，四叉树/BVH 更新要重走树。`

</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">流场与进阶寻路：Flow Field / JPS / D* Lite</h1>
          <p class="text-sm text-slate-500 mt-1">几百个单位追同一个目标时，别再每个单位跑一遍 A*——让地图只算一次、全员共享方向；再加上 JPS 与 D* Lite 两把进阶武器</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 2/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 群战寻路的性能瓶颈 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          群战寻路的性能瓶颈
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节的 A* 用来给<strong>单个单位</strong>算路径非常合适。但当 RTS 里 300 个士兵同时冲向玩家、塔防里 200 个敌人沿同一条路线进攻时，
          如果每个单位都独立跑一遍 A*：300 次搜索、每次可能展开几千个格子，一帧就要做上百万次堆操作与邻居检查——
          CPU 直接吃满，帧时间抖动，还会因为频繁分配数组触发 GC。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键在于：这 300 个单位<strong>目的相同或高度重叠</strong>，它们各自算出来的路径其实大同小异。
          <strong>流场（Flow Field）</strong>换了个思路：以目标为中心，对整张地图（或分块）做<strong>一次</strong>反向寻路，算出每格「离目标多远」与「下一步该往哪走」；
          之后所有单位每帧只需要做 O(1) 的「查表」——读自己所在格子的方向向量即可。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">少量单位、目标各不相同</td><td class="px-4 py-2 border border-slate-200">A*</td><td class="px-4 py-2 border border-slate-200">按需搜索，不为没人去的地方买单</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">大量单位追同一目标</td><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Flow Field 流场</td><td class="px-4 py-2 border border-slate-200">一张方向表全员共享，单位成本 O(1)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">均匀代价大网格、追求更快 A*</td><td class="px-4 py-2 border border-slate-200">JPS 跳点搜索</td><td class="px-4 py-2 border border-slate-200">压缩直线与对称路径，只展开跳点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">地形频繁变化、未知地形</td><td class="px-4 py-2 border border-slate-200">D* Lite</td><td class="px-4 py-2 border border-slate-200">从目标反向维护，局部增量重规划</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">复杂多边形地形、需要避让</td><td class="px-4 py-2 border border-slate-200">NavMesh + NavigationAgent</td><td class="px-4 py-2 border border-slate-200">烘焙可走区域，内置路径优化与局部避让</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            给 300 个单位逐个跑 A*，就像 300 个组件各自在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">computed</code> 里遍历同一份大数组算同一张映射表；
            流场则像把结果放进一个<strong>共享的 Pinia store / 预计算查找表</strong>，一个地方算一次，所有组件只读缓存。
            A* 是「按需计算」，流场是「一次预计算、全员共享」。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            流场就像商场里的<strong>疏散指示牌</strong>：物业不需要给每位顾客单独画一条逃生路线，只要在每块地砖上标一个箭头「往这边走」；
            失火时不管顾客站在哪，看一眼脚下的箭头就能一步步走到出口。A* 则像给每个人单独发一张手绘路线图。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本篇的三种进阶手段不是互相替代关系：<strong>流场</strong>解决「多单位共享目标」，<strong>JPS</strong> 解决「单次搜索在均匀网格上太慢」，
            <strong>D* Lite</strong> 解决「地形会变、需要增量重规划」。学习时抓住各自要优化的瓶颈，选型就不会乱。</p>
        </aside>
      </section>

      <!-- 2. 流场原理 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          流场原理：距离场 + 方向场
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个完整的流场由两张表组成：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>积分场 / 距离场（Distance Field）</strong>：每个格子记录「从这里走到目标的最小累计代价」。它从目标出发，用带权 <strong>Dijkstra</strong> 反向扩散得到（多源 Dijkstra：多个目标/多个入口同时以距离 0 入队）。如果所有地形代价相同，退化成多源 BFS 也可以。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>方向场（Direction Field）</strong>：每个格子记录一个指向「下一步该去的邻居」的<strong>单位向量</strong>。对每格遍历相邻格，选「步进代价 + 邻居距离」最小的那个邻居，方向 = 指向该邻居的方向归一化（8 方向或更平滑的连续方向）。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          因为所有格子共享同一张表，单位移动时只要把世界坐标换算成格子坐标，取方向向量，再乘速度即可——完全不用知道起点和终点在哪。
          流场的目标是「让每个格子知道下一步」，而不是「给每个单位一条完整路径」。
        </p>
        <div class="mb-4">
          <Code language="text" :code="flowFieldDiagram" title="🧭 距离场与方向场示意（目标 T 在右侧）" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          复杂度：一次流场构建就是一次图搜索，约 <strong>O((V + E) log V)</strong>（用二叉堆/优先队列；均匀代价可用桶队列降到线性），V 是格数；
          之后每个单位每帧只做一次数组访问 O(1)。所以 1 个单位用流场比 A* 慢，但 100 个单位共享同一张流场时，总成本被摊薄成「一次搜索 + 100 次查表」。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            流场很像后端里的<strong>共享缓存 + 定时刷新</strong>：与其 500 个请求各自查一次数据库跑一次最短路，不如由一个后台 goroutine 周期性算好一份「路由表」放进共享内存（或 Redis），
            所有请求直接读；<code class="bg-teal-100 px-1 rounded text-xs font-mono">singleflight</code> 避免重复计算，多源 Dijkstra 则像从目的地<strong>反向建图</strong>一次性求所有起点到目标的最短距离。
            区别是游戏流场要求每帧/每几帧内完成，对延迟更敏感。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>方向场是按<strong>格子中心到格子中心</strong>的方向算的，单位沿箭头走时容易在格子边界抖动或贴墙蹭。
            实战通常在方向向量上叠加「向当前格中心的轻微吸引力」、路径平滑/局部避让（分离力），并对不可达格（距离无穷大）返回零向量，让单位原地等待或重新选点。</p>
        </aside>
      </section>

      <!-- 3. 成本场 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          成本场：地形、危险区与动态障碍
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          流场的「距离」不是步数，而是<strong>进入每格的地形代价</strong>。把所有会影响行军代价的因素叠加进成本场（Cost Field），路径就会自然绕开泥地、雷区和炮火覆盖区：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成本来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例代价</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">基础地形</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">道路 0.6 / 草地 1 / 泥地 3 / 深水 6</td><td class="px-4 py-2 border border-slate-200">静态成本，地图加载时确定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">不可通行</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">+∞</td><td class="px-4 py-2 border border-slate-200">墙、悬崖、关闭的门；斜走需检查两个正交邻格</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">危险区 / 热度</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">+2 ~ +8</td><td class="px-4 py-2 border border-slate-200">炮塔射界、爆炸残留、毒圈；随阵营/时间变化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">临时障碍</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">临时设为 +∞</td><td class="px-4 py-2 border border-slate-200">路障、停放的载具、被摧毁的桥</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>动态障碍的更新策略</strong>是流场实战的核心难点：不能每次障碍变化都全图重算，也不能永远不更新。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>脏标记 + 分块重算</strong>：把地图切成块（如 16×16 格），障碍/成本变化只标记所在块及其影响半径内的块为 dirty；下一次刷新只重建 dirty 块（必要时连邻居边界一起重算，避免跨块距离不一致）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>目标移动阈值</strong>：目标偏离上次建场格子超过 N 格（或超过阈值时间）才重建；目标小幅晃动时沿用旧场。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>降频与分帧</strong>：流场不需要 60 FPS 更新，每 0.2~0.5 秒刷新一次，或每帧只重算若干块；用双缓冲（写完再 swap）避免单位读到半成品。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>临时危险区衰减</strong>：爆炸/毒圈等热度值可以按时间衰减回基础地形，或到期直接恢复快照。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>更新一块流场时，只清空并重算该块内部会出问题：
            距离场是全局连通的，块的边界格可能要通过相邻块的最优路径才能得到正确距离。常见做法是把重算区域的边界扩大一圈（读取邻居块的静止距离作为初始边界条件），
            或者对 dirty 块连同其四邻/八邻一起重建；否则单位走到块边界会出现「进了新块又掉头」的锯齿。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>成本场数值不要随手拍。道路 0.6、草地 1、泥地 3 这种比例决定了「宁可绕 2 格走草地，也不穿 1 格泥地」；
            让策划用表格配置并支持热更新，比写死在代码里灵活得多。危险区最好作为独立层叠加到基础地形上，方便按阵营切换（敌方炮火对己方是危险，对己方炮塔自己则不是）。</p>
        </aside>
      </section>

      <!-- 4. 分块与分层流场 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          分块与分层流场（更新策略）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当地图很大（如 256×256）而单位只在一小块区域活动时，全图重算流场是浪费。工程上常用两种空间优化：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>分块（Chunked Flow Field）</strong>：按区域切块，只维护「有单位活跃」或「脏了」的块；目标移动时，只对目标附近和路径可能经过的块重算。块的边界要处理连通性（见上一节注意事项）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>分层（Layered / Hierarchical）</strong>：远处用一个粗粒度流场（如每 4×4 格合成一格）指引大方向，单位靠近目标或进入局部精细区域后切换到细粒度流场；或者粗层只算「到哪个区块」，细层在区块内指路。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>多目标分组</strong>：每个阵营/每个目标一张流场。同一目标但不同阵营若危险区不同，也要分开算；单位按所属组采样对应流场。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>与局部避让组合</strong>：流场负责全局方向，单位之间用分离力（Separation）或 RVO/ORCA 做局部避让；否则 100 个单位会挤成一条线甚至重叠。</span> </li>
        </ul>
        <div class="mb-4">
          <Code language="text" :code="fieldUpdateFlow" title="🔄 流场刷新节奏（伪代码）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            分块流场就像后端的<strong>分片（sharding）</strong>：数据按 key 落到不同分片，更新只碰相关分片，但跨分片查询要合并结果；
            分层流场像两级缓存（L1 局部、L2 全局）+ 采样降频；脏标记 + 定时刷新则对应缓存失效策略（TTL / 主动失效）。
            注意「边界一致性」也像分片再平衡时的数据迁移，处理不好就会出现裂缝。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给流场更新设一个明确的<strong>帧预算</strong>（例如每帧最多 1 毫秒或最多重算 1 个块）；</p>
            <ul class="list-disc list-inside text-sm text-emerald-800 space-y-1">
              <li>目标移动不超过 1 格且超过 0.25 秒才重建全图；</li>
              <li>静态地形只在加载时建一次，动态障碍只标记 dirty 块；</li>
              <li>单位数量 &lt; 10 或目标分散时直接退回 A*，别为了用而用；</li>
              <li>用 Profiler 观察流场构建与单位读取耗时，分别优化。</li>
            </ul>
        </aside>
      </section>

      <!-- 5. 流场生成器 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Godot C# 示例：流场生成器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FlowField</code> 类实现核心逻辑：
          用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PriorityQueue</code> 做反向 Dijkstra 生成距离场，再扫描一遍生成方向场。
          它支持八方向、地形代价，并在对角移动时检查墙角；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Build</code> 可以从任意目标格开始（多目标版本把多个目标以距离 0 入队即可）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="flowFieldCode" title="FlowField.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          构建后的距离场与方向场示例（目标在 (20, 6)，地形平坦）：
        </p>
        <div class="mb-4">
          <Code language="text" :code="flowFieldOutput" title="📟 检查输出" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>反向松弛</strong>：从目标弹出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">u</code>，遍历邻居 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v</code>，边权取「从 v 走进 u 的代价」（进入 u 的地形代价 × 对角系数），因此 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dist[v] = dist[u] + StepCost(v, u)</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>方向场第二遍生成</strong>：对每个可走格，选择 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StepCost(当前, 邻居) + dist[邻居]</code> 最小的邻居，写入归一化方向；不可达或墙格保持零向量。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>斜走禁切角</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StepCost</code> 对角时要求两个正交邻格可走，避免流场箭头指进墙角或让单位穿栅栏。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>性能提示</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PriorityQueue</code> 的惰性删除配合 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">d &gt; _distance[id]</code> 过滤过期条目；若要复用该对象，把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Build</code> 里 Repeat 的临时分配也去掉（本示例已复用成员数组）。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 px-1 rounded text-xs font-mono">PriorityQueue</code> 每次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Build</code> 前要 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Clear()</code>，
            否则上一张图的旧条目会被新图弹出；目标格本身不可走时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Build</code> 直接返回 <code class="bg-amber-100 px-1 rounded text-xs font-mono">false</code>，调用方要处理这种情况（例如把目标吸附到最近可走格）。
            另外，<code class="bg-amber-100 px-1 rounded text-xs font-mono">SetBlocked</code> 之后必须重新 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Build</code>，否则方向场还是旧地图的。</p>
        </aside>
      </section>

      <!-- 6. 单位沿流场移动 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Godot C# 示例：单位沿流场移动
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          单位的脚本非常轻：每帧把自身位置换算成格子坐标，读取该格方向向量，朝它移动；到达目标格附近就停下。
          加上一点「向格中心」的牵引可以减少贴边抖动，实战中再叠加与其他单位/障碍的避让力即可。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="flowFieldAgentCode" title="FlowFieldAgent.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">场景管理脚本创建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FlowField</code>、设置地形与墙、调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Build</code>，再把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Field</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TargetCell</code> 分配给场景中所有单位。运行时开销分布（120 个单位、目标静止）：</p>
        <div class="mb-4">
          <Code language="bash" :code="flowFieldAgentOutput" title="📟 逻辑输出示例" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每帧成本</strong>：单位只做一次除法取格 + 一次数组读取 + 一次向量归一化，O(1)；120 个单位与 1 个单位的每帧查询开销基本相同。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>避免单位重叠</strong>：真实项目里在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">steer</code> 上再叠加邻居分离力（参考上一阶段 Boids），或使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationObstacle2D</code> / 引擎避让接口。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>目标移动</strong>：如果玩家在跑，不要每帧重建整张流场；按上一节的阈值/降频策略刷新，单位脚下方向稍微滞后一点通常完全可以接受。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>坐标换算</strong>：示例假设流场格 (0,0) 对齐世界原点、格子大小固定；如果你的地图有偏移，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(Position - Origin) / CellSize</code>。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让<strong>流场构建</strong>与<strong>单位移动</strong>彻底解耦——单位不调用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Build</code>，只通过只读接口读取方向；由一个管理器统一决定何时重建、重建哪些块。
            这样以后把流场改为分块、双缓冲或换成本地避让都只改管理器，单位代码无需变动。</p>
        </aside>
      </section>

      <!-- 7. JPS -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          JPS：Jump Point Search（跳点搜索）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          A* 在开阔的均匀网格上有个尴尬：大量<strong>等价的对称路径</strong>会被重复展开——从起点斜着走向终点时，先「横一步再斜一步」和「斜一步再横一步」代价相同，
          A* 可能把整片扇形的格子都塞进堆里。JPS 的思路是<strong>跳过这些不可能改变最优路径的中间格</strong>，只在「跳跃点」上做 A* 决策：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>剪枝规则</strong>：从父节点沿方向 (dx, dy) 到达当前格时，只考虑<strong>自然邻居</strong>（直线方向继续走、对角方向拆成两个轴向）以及因障碍而出现的<strong>被迫邻居</strong>（forced neighbor），其余邻居都可以证明不需要展开。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>跳跃（Jump）</strong>：沿某方向一直走，直到遇到「终点 / 有被迫邻居的格子 / 对角方向在任一轴向上找到了跳点」，该格就是跳点；找不到就整条射线返回空。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>结果</strong>：搜索过程仍用 A*（f = g + h，Octile 距离），但闭集里只有跳点；回溯得到的是一条「跳点序列」，再沿相邻跳点之间直线/对角插值即可还原格子路径。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>适用前提</strong>：JPS 的剪枝正确性依赖<strong>均匀代价网格</strong>（每步直走代价相同、斜走代价相同、没有地形权重）。
          如果地图有泥地、危险区、不同单位类型的高低差，简单套用 JPS 会剪掉真正的最优路径。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="jpsCode" title="JpsPathfinder.cs（简化版）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出（空地图上只保留必要的跳点）：</p>
        <div class="mb-4">
          <Code language="bash" :code="jpsOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：JPS 不支持非均匀代价，别硬套。</strong><br/>
            在泥地 3 倍代价、八方向带权重或危险区的游戏里直接套用标准 JPS，会出现「路径明明穿过泥地更短，JPS 却绕远」或「剪枝后漏掉唯一通路」的 bug。
            需要带权加速时，要么用普通 A*/weighted A*，要么用支持权重的 JPS 变体（如 JPS+ / weighted JPS，实现复杂且约束多），不要直接改两个代价常量就上线。
            另外简化版代码递归跳跃在超大开阔地图上可能较深，生产实现通常改为循环 + 边界限制。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            在空旷广场上找路，你不需要在每个地砖上都做决定——只要在<strong>拐角、障碍物旁边、需要转向的路口</strong>设路标就够了；
            两点之间一大段直路或 45° 斜线可以「一口气跳过」。但如果广场上有些地砖是泥沼（代价不同），
            只看拐角就靠不住了——因为可能从泥沼中间斜穿反而更划算，这就是 JPS 要求均匀代价的原因。
          </p>
        </aside>
      </section>

      <!-- 8. D* Lite -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          D* Lite：动态环境下的增量重规划
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          普通 A* 假设地图在搜索期间不变；但战争迷雾揭开、桥被炸断、临时路障出现、门被打开时，地图会变。
          如果每变一次就从头重算 A*，单位越多越浪费。<strong>D* Lite</strong> 是 D* 的简化高效版本，核心思想是<strong>从目标反向搜索</strong>，
          并<strong>保留上次搜索的状态</strong>，地图局部变化时只修复受影响的那一小片：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>g 与 rhs</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">g(u)</code> 是当前已知的 u 到目标代价（与 A* 类似），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">rhs(u)</code> 是「朝目标走一步再取 g」的一步前瞻值：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">rhs(u) = min_v (w(u,v) + g(v))</code>（目标格 rhs = 0）。当 g 与 rhs 相等时节点一致（consistent）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>从目标出发</strong>：目标是搜索源（g=0），单位当前位置才是查询点；这样一次搜索就能得到整片地图到目标的代价信息，地图变化时从受影响格向外传播即可更新。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>优先队列键</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">key(u) = (min(g(u), rhs(u)) + h(u, start) + km, min(g(u), rhs(u)))</code>。第一项类似 A* 的 f 值，第二项用于打破平局并保证按代价层次处理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>km 与起点移动</strong>：单位每走一步，起点变了，所有 key 里的启发距离都会变。D* Lite 用累计偏移 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">km += h(oldStart, newStart)</code> 来避免全堆改键；旧键只当作下界，仍然有效。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>障碍更新</strong>：某格变墙/变通时，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UpdateVertex</code> 重算它和邻居的 rhs，再运行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ComputeShortestPath</code> 只处理不一致的节点。适合未知地图探索、可破坏地形、单个或少量单位。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="dstarLiteCode" title="DStarLite.cs（教学简化版）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（均匀 4 向代价即最少步数；初始缺口在 y=3，堵上后绕到 y=4）：</p>
        <div class="mb-4">
          <Code language="bash" :code="dstarLiteOutput" title="📟 Output" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            D* Lite 像前端的<strong>增量更新 / HMR</strong>：改一个组件不需要重启整个开发服务器，只替换受影响的模块并沿着依赖图更新；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">g / rhs</code> 像「已渲染结果」和「根据子节点算出的期望值」，
            地图变化像一次局部 state 变更，<code class="bg-purple-100 px-1 rounded text-xs font-mono">ComputeShortestPath</code> 只把不一致的那几个组件重新计算，而不是整棵树重建。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>上面的代码是<strong>教学简化版</strong>（4 方向均匀代价、惰性重复条目 + 版本号过滤）。生产环境使用 D* Lite 要注意：
            1) 起点移动后必须同步更新 <code class="bg-amber-100 px-1 rounded text-xs font-mono">km</code> 或重新计算 key，否则堆序失效；
            2) 障碍变化后要同时更新<strong>该格与其邻居</strong>的 rhs/一致性状态；
            3) 若地图改动很大（比如 30% 格子变化），局部修复的成本可能接近重算，直接重跑 A* 更简单；
            4) 确认启发函数一致，否则会多出大量节点反复进入/离开开集。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>什么时候值得用 D* Lite？地图会持续变化（可破坏地形、战争迷雾、门/桥状态）、单位数量少且需要频繁重规划时。
            如果只是 200 个单位追一个会移动的 Boss，流场 + 降频重建通常更简单；如果是静态迷宫单次查路，A* 已经够用。先把问题归类，再选工具。</p>
        </aside>
      </section>

      <!-- 9. NavMesh + 状态机 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          NavMesh + 寻路状态机组合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实游戏很少只有「算一条路径然后走到底」这么简单：敌人要巡逻、发现玩家追击、丢失目标后搜索、进入攻击距离后停下。
          这部分通常由<strong>寻路层 + 行为状态机</strong>共同完成：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>NavMesh 层</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationRegion2D</code> 烘焙可走区域，角色挂 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationAgent2D</code>，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TargetPosition = goal</code> 后每帧沿 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNextPathPosition()</code> 移动；引擎负责路径与局部避让。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>状态机层</strong>：单位只关心「当前处于什么状态」，由状态决定目标点与移动方式；状态切换时按需重新设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TargetPosition</code>，而不是每帧重设。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>再路径条件</strong>：目标移动超过阈值、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NavigationAgent2D</code> 报路径被阻挡/到达失败、或状态切换时重设目标；避免每帧重复请求寻路。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>混合方案</strong>：英雄/小队伍用 NavMesh + NavigationAgent（精确、支持复杂地形与避让）；大规模小兵用流场（便宜、可共享）+ 局部避让。两者可以通过同一个状态机封装不同的移动后端。</span> </li>
        </ul>
        <div class="mb-4">
          <Code language="text" :code="stateMachineText" title="🔁 敌人状态机与寻路调用时机" :hiddenToolbar="true" />
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>「状态机决定<strong>去哪</strong>，寻路/流场决定<strong>怎么走</strong>」。
            状态切换只发生一次，寻路请求也就只在切换或目标明显移动时发出；把寻路结果缓存到状态里复用。
            对大量同类敌人，寻路后端可直接替换成共享流场，状态机代码不需要重写。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误
        </h2>
        <ol class="space-y-4 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <div class="text-slate-600"><strong>目标移动就每帧全量重算流场。</strong> 玩家奔跑时每帧对 128×128 地图跑一次 Dijkstra，流场本身反而成了性能瓶颈，帧时间剧烈波动。<br/><span class="text-slate-500">修复：目标位移超过阈值（如 2 格）或按 0.2~0.5 秒降频重建；必要时只重算目标附近的 dirty 分块；用双缓冲避免读到半成品。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <div class="text-slate-600"><strong>流场没做分块 / 降频，大地图直接全图重算。</strong> 256×256 地图每次变化重算 6.5 万格，障碍一多就卡；或者为每个阵营/每个小目标都全图建场，内存与 CPU 翻倍。<br/><span class="text-slate-500">修复：静态地形只建一次；动态障碍用脏块重算；大地图用分块或粗细两层；单位少且目标分散时直接退回 A*。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <div class="text-slate-600"><strong>方向场在角落指向墙内。</strong> 斜向移动没有检查角落两个正交邻格，方向箭头从 (x,y) 直接指向对角墙缝，单位沿箭头卡进墙里、抖动或穿墙；或者方向场按旧地图生成，新障碍出现后箭头仍指向被堵的格子。<br/><span class="text-slate-500">修复：对角移动要求两个正交邻格可走；方向场只在可走邻居中选最小代价；障碍更新后同步重建方向场；单位读取到零向量时等待/寻路。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <div class="text-slate-600"><strong>JPS 不支持非均匀代价仍硬套。</strong> 地图有泥地 3 倍代价、危险区或不同地形权重，却直接拿标准 JPS 剪枝，结果绕过更便宜的泥地，或因为被剪掉的格子其实是唯一通路而返回空路径。<br/><span class="text-slate-500">修复：JPS 只用于均匀代价网格；带权地图用 A*/weighted A*，或改用流场（成本场天然支持权重）；若用 JPS 变体需完整实现并测试。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <div class="text-slate-600"><strong>流场没有局部避让。</strong> 只按方向场走，几十个单位会挤在同一格中心、互相穿透或排队卡死。<br/><span class="text-slate-500">修复：叠加邻居分离力（Separation）或使用引擎避让 / RVO/ORCA；单位到目标附近时加到达减速（Arrive），避免在目标点来回抖动。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span>
            <div class="text-slate-600"><strong>D* Lite 忘记更新 km / rhs 或不做版本过滤。</strong> 单位移动后不更新 km 会导致 key 过期、路径非最优；障碍变化后只改格子本身不更新邻居 rhs，会返回穿过墙的路径；堆里新旧条目混淆会把已一致的节点再次置为无穷。<br/><span class="text-slate-500">修复：严格按「修改地形 → 更新自身与邻居 → ComputeShortestPath」流程；用版本号或开放标记过滤堆中旧条目；教学代码别直接上生产，最好用经过验证的实现并写单测。</span></div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">7</span>
            <div class="text-slate-600"><strong>一张流场服务所有目标。</strong> 玩家、不同路点、不同阵营全部共用一张流场，单位走到中途方向乱掉。<br/><span class="text-slate-500">修复：按目标/阵营分组维护多张流场，单位查询所属组；目标切换时重建对应组或分块更新。</span></div>
          </li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：排查流场问题的三板斧。</strong>
            先把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_distance</code> 用颜色画出来（越蓝越近），看是否出现跨块断层；再把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_direction</code> 用线段画出来，重点看墙角、门洞、障碍边缘是否指向墙内；
            最后检查单位所在格是否可走、目标是否可走。多数「单位原地转圈」都能在这三步里定位。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把所有寻路问题都交给流场。</strong>
            单位只有 5 个、目标各不相同、地图很大时，流场建一次的开销远高于 5 次 A*；静态小地图也用不上 D* Lite。
            先统计「同一目标的单位数」「地图变化频率」「地形是否有权重」，再对照第 1 节的选型表决定方案。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>流场（Flow Field）</strong>：多源 Dijkstra 从目标反向生成距离场，再生成每格的方向场；所有单位共享方向场，查询 O(1)，适合大量单位追同一目标。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>成本场与更新</strong>：地形/危险区/动态障碍叠加进成本；用目标移动阈值、脏块重算、降频、双缓冲控制更新成本；分块与分层应对大地图。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>JPS</strong>：均匀代价网格上剪掉对称路径，只在跳点做 A* 决策；开阔地图加速明显；非均匀代价不要硬套。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>D* Lite</strong>：从目标反向搜索，维护 g/rhs 与优先队列键，地图局部变化时增量修复；适合动态/未知地形与少量单位。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>工程组合</strong>：NavMesh/NavigationAgent 负责复杂地形的精确移动与避让，状态机决定目标与何时重新寻路；流场负责大规模同目标单位，局部避让另有专门算法。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>常见坑</strong>：每帧全量重算、不做分块降频、方向场指向墙内、JPS 硬套带权地图、忘记局部避让、D* Lite 忘记 km/rhs 更新、一张流场服务多目标。</span> </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          寻路算法的下一步优化通常不再是「更短的路径」，而是「更少的重复计算」：空间划分加速邻居查询、对象池减少 GC、分帧保持稳定帧率。
          下一节从空间划分开始，把「找附近的东西」这件事也变成 O(1) 级别。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-1-pathfinding'" text="← 上一节：寻路基础" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-opt-3-spatial'" text="下一节：空间划分 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "群战寻路瓶颈" },
  { id: "sec-2", name: "流场原理" },
  { id: "sec-3", name: "成本场与动态障碍" },
  { id: "sec-4", name: "分块与分层" },
  { id: "sec-5", name: "流场生成器实现" },
  { id: "sec-6", name: "单位沿流场移动" },
  { id: "sec-7", name: "JPS 跳点搜索" },
  { id: "sec-8", name: "D* Lite 动态重规划" },
  { id: "sec-9", name: "NavMesh + 状态机" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

const flowFieldDiagram = `目标 T 在右侧；格子里写「到目标的累计代价」：

距离场（积分场）              方向场（每格指向代价更低的邻居）
9  8  7  6  5  4  3  2  1  [T]      →  →  →  →  →  →  →  →  →  ·
9  8  7  6  5  4  3  2  1  1        →  →  →  →  →  →  →  →  →  ↑
9  8  7  6  5  4  3  2  1  2        →  →  →  →  →  →  →  →  ↗  ↑
9  8  7  6  5  4  3  2  1  2        →  →  →  →  →  →  →  →  ↗  ↑

地形代价不同时（泥地 3），泥地格子的距离会变大，箭头自动绕开它；
斜向箭头必须检查两个正交邻格，否则会在墙角指向墙内。`

const fieldUpdateFlow = `每帧 / 每隔 N 帧：
  1. 检查目标位置：距上次建场格 > MoveThreshold 或距上次刷新 > RefreshInterval？
       是 -> 标记目标所在块及其邻域为 dirty（或整图 dirty）
  2. 检查障碍/成本变化事件：标记受影响格所在块为 dirty
  3. 对每个 dirty 块（受帧预算限制，每帧最多 k 块）：
       a. 读取周围块的边界距离作为初值（或把重算范围扩一圈）
       b. 在块内运行 Dijkstra/BFS 更新距离场
       c. 重新计算该块的方向场
       d. 清除 dirty 标记
  4. swap 双缓冲（若使用），让所有单位下一帧读取新场
  5. 单位每帧：cell = floor(pos / cellSize) -> dir = field[cell] -> 移动 + 局部避让`

const flowFieldCode = `using System;
using System.Collections.Generic;
using Godot;
// 流场：一次带权 Dijkstra 生成距离场 + 方向场，所有单位共享读取
public sealed class FlowField
{
    public readonly int Width;
    public readonly int Height;
    private readonly float[] _moveCost;    // 进入该格的代价；PositiveInfinity = 不可走
    private readonly float[] _distance;    // 到目标的累计代价（积分场）
    private readonly Vector2[] _direction; // 每格指向代价更低邻居的单位向量
    private readonly PriorityQueue<int, float> _open = new();
    private static readonly Vector2I[] Dirs =
    {
        new(1, 0), new(-1, 0), new(0, 1), new(0, -1),
        new(1, 1), new(1, -1), new(-1, 1), new(-1, -1),
    };
    public FlowField(int width, int height)
    {
        Width = width;
        Height = height;
        int n = width * height;
        _moveCost = new float[n];
        _distance = new float[n];
        _direction = new Vector2[n];
        Array.Fill(_moveCost, 1f);                  // 默认平地代价 1
        Array.Fill(_distance, float.PositiveInfinity);
    }
    public bool IsInside(int x, int y) => x >= 0 && y >= 0 && x < Width && y < Height;
    public bool IsWalkable(int x, int y) =>
        IsInside(x, y) && !float.IsPositiveInfinity(_moveCost[y * Width + x]);
    public void SetCost(int x, int y, float cost)
    {
        if (IsInside(x, y)) _moveCost[y * Width + x] = cost;
    }
    public void SetBlocked(int x, int y) => SetCost(x, y, float.PositiveInfinity);
    public Vector2 GetDirection(int x, int y) =>
        IsInside(x, y) ? _direction[y * Width + x] : Vector2.Zero;
    public float GetDistance(int x, int y) =>
        IsInside(x, y) ? _distance[y * Width + x] : float.PositiveInfinity;
    // 从 (fx,fy) 走到 (tx,ty) 的代价：进入目标格的地形代价 x 对角系数
    private float StepCost(int fx, int fy, int tx, int ty)
    {
        bool diagonal = fx != tx && fy != ty;
        if (diagonal && (!IsWalkable(fx, ty) || !IsWalkable(tx, fy)))
            return float.PositiveInfinity;          // 禁止斜穿墙角
        float enter = _moveCost[ty * Width + tx];
        return diagonal ? enter * 1.41421356f : enter;
    }
    // 从目标格反向生成距离场，再生成方向场
    public bool Build(int targetX, int targetY)
    {
        Array.Fill(_distance, float.PositiveInfinity);
        Array.Fill(_direction, Vector2.Zero);
        _open.Clear();
        if (!IsWalkable(targetX, targetY)) return false;
        int target = targetY * Width + targetX;
        _distance[target] = 0f;
        _open.Enqueue(target, 0f);
        while (_open.TryDequeue(out int id, out float d))
        {
            if (d > _distance[id] + 1e-4f) continue; // 过期条目
            int x = id % Width, y = id / Width;
            for (int k = 0; k < Dirs.Length; k++)
            {
                int nx = x + Dirs[k].X, ny = y + Dirs[k].Y;
                if (!IsWalkable(nx, ny)) continue;
                // 反向扩展：从 v=(nx,ny) 走进 u=(x,y)，边权是进入 u 的代价
                float cost = StepCost(nx, ny, x, y);
                if (float.IsPositiveInfinity(cost)) continue;
                int nid = ny * Width + nx;
                float nd = d + cost;
                if (nd + 1e-4f < _distance[nid])
                {
                    _distance[nid] = nd;
                    _open.Enqueue(nid, nd);
                }
            }
        }
        BuildDirectionField();
        return true;
    }
    private void BuildDirectionField()
    {
        for (int y = 0; y < Height; y++)
        {
            for (int x = 0; x < Width; x++)
            {
                int id = y * Width + x;
                if (!IsWalkable(x, y) || float.IsPositiveInfinity(_distance[id])) continue;
                float best = float.PositiveInfinity;
                int bx = -1, by = -1;
                for (int k = 0; k < Dirs.Length; k++)
                {
                    int nx = x + Dirs[k].X, ny = y + Dirs[k].Y;
                    if (!IsWalkable(nx, ny)) continue;
                    float cost = StepCost(x, y, nx, ny);
                    if (float.IsPositiveInfinity(cost)) continue;
                    float cand = cost + _distance[ny * Width + nx];
                    if (cand < best) { best = cand; bx = nx; by = ny; }
                }
                if (bx >= 0 && best <= _distance[id] + 1e-3f)
                    _direction[id] = new Vector2(bx - x, by - y).Normalized();
            }
        }
    }
}`
const flowFieldOutput = `FlowField 构建完成：32 x 16
目标 (20, 6)：
  dist[(20, 6)] = 0     dir[(20, 6)] = (0, 0)
  dist[(19, 6)] = 1     dir[(19, 6)] = (1, 0)
  dist[(20, 7)] = 1     dir[(20, 7)] = (0, -1)
  dist[(20, 5)] = 3     dir[(20, 5)] = (0, 1)   // 泥地行代价 3`

const flowFieldAgentCode = `using Godot;

public partial class FlowFieldAgent : Node2D
{
    [Export] public float Speed { get; set; } = 140f;
    [Export] public float CellSize { get; set; } = 32f;

    public FlowField Field { get; set; }
    public Vector2I TargetCell { get; set; }

    public override void _PhysicsProcess(double delta)
    {
        if (Field == null) return;

        int cx = Mathf.FloorToInt(Position.X / CellSize);
        int cy = Mathf.FloorToInt(Position.Y / CellSize);
        if (!Field.IsInside(cx, cy)) return;
        if (new Vector2I(cx, cy) == TargetCell) return;

        Vector2 dir = Field.GetDirection(cx, cy);
        if (dir == Vector2.Zero) return;            // 不可达 / 尚未生成，等下一帧

        // 轻微拉向当前格中心，减少贴墙和锯齿抖动
        Vector2 center = new Vector2((cx + 0.5f) * CellSize, (cy + 0.5f) * CellSize);
        Vector2 pull = (center - Position).LimitLength(CellSize * 0.2f);
        Vector2 steer = (dir + pull.Normalized() * 0.15f).Normalized();

        Position += steer * Speed * (float)delta;
        // 实战可在此叠加 Separation 避让力，避免单位重叠
    }
}`

const flowFieldAgentOutput = `单位数量：120
每帧 A* 查询次数：0
每帧流场构建次数：0（目标未移动，沿用缓存）
每帧读表次数：120（每个单位 1 次，数组下标访问）`

const jpsCode = `using System;
using System.Collections.Generic;
// 简化版 JPS：八方向、均匀代价（直走 1，斜走 sqrt(2)）
// 地图约定：1 = 可走，0 = 墙；map[x, y]，第一维是 x
public sealed class JpsPathfinder
{
    private const float Diagonal = 1.41421356f;
    private static readonly int[] Dx = { 1, -1, 0, 0, 1, 1, -1, -1 };
    private static readonly int[] Dy = { 0, 0, 1, -1, 1, -1, 1, -1 };
    private readonly int _w, _h;
    private readonly int[,] _map;
    public JpsPathfinder(int[,] map)
    {
        _map = map;
        _w = map.GetLength(0);
        _h = map.GetLength(1);
    }
    private bool Walkable(int x, int y) =>
        x >= 0 && y >= 0 && x < _w && y < _h && _map[x, y] == 1;
    private int Id(int x, int y) => y * _w + x;
    private int X(int id) => id % _w;
    private int Y(int id) => id / _w;
    private static float Octile(int x1, int y1, int x2, int y2)
    {
        int dx = Math.Abs(x1 - x2), dy = Math.Abs(y1 - y2);
        int min = Math.Min(dx, dy), max = Math.Max(dx, dy);
        return (max - min) + min * Diagonal;
    }
    // 当前格 (x,y) 沿 (dx,dy) 前进时，是否存在「被迫邻居」
    private bool HasForcedNeighbor(int x, int y, int dx, int dy)
    {
        if (dx != 0 && dy != 0) // 对角
        {
            return (Walkable(x - dx, y + dy) && !Walkable(x - dx, y)) ||
                   (Walkable(x + dx, y - dy) && !Walkable(x, y - dy));
        }
        if (dy == 0) // 水平
        {
            return (Walkable(x + dx, y + 1) && !Walkable(x, y + 1)) ||
                   (Walkable(x + dx, y - 1) && !Walkable(x, y - 1));
        }
        // 垂直
        return (Walkable(x + 1, y + dy) && !Walkable(x + 1, y)) ||
               (Walkable(x - 1, y + dy) && !Walkable(x - 1, y));
    }
    // 沿方向一直走，找到下一个跳点（或终点）就返回
    private (int x, int y)? Jump(int x, int y, int dx, int dy, int gx, int gy)
    {
        int nx = x + dx, ny = y + dy;
        while (Walkable(nx, ny))
        {
            if (nx == gx && ny == gy) return (nx, ny);
            if (dx != 0 && dy != 0)
            {
                if (HasForcedNeighbor(nx, ny, dx, dy)) return (nx, ny);
                // 对角跳跃：任一轴向子跳跃找到跳点，当前格也是跳点
                if (Jump(nx, ny, dx, 0, gx, gy) != null ||
                    Jump(nx, ny, 0, dy, gx, gy) != null)
                    return (nx, ny);
            }
            else if (HasForcedNeighbor(nx, ny, dx, dy))
            {
                return (nx, ny);
            }
            nx += dx;
            ny += dy;
        }
        return null;
    }
    // 父方向约束下的候选方向：自然邻居 + 被迫邻居
    private bool DirectionAllowed(int x, int y, int pdx, int pdy, int dx, int dy)
    {
        if (pdx != 0 && pdy != 0)
        {
            if ((dx == pdx && dy == 0) || (dx == 0 && dy == pdy) || (dx == pdx && dy == pdy))
                return true;
            if (dx == -pdx && dy == pdy)
                return !Walkable(x - pdx, y) && Walkable(x - pdx, y + pdy);
            if (dx == pdx && dy == -pdy)
                return !Walkable(x, y - pdy) && Walkable(x + pdx, y - pdy);
            return false;
        }
        if (pdy == 0)
        {
            if (dx == pdx && dy == 0) return true;
            if (dx == pdx && dy == 1)
                return !Walkable(x, y + 1) && Walkable(x + pdx, y + 1);
            if (dx == pdx && dy == -1)
                return !Walkable(x, y - 1) && Walkable(x + pdx, y - 1);
            return false;
        }
        if (dx == 0 && dy == pdy) return true;
        if (dx == 1 && dy == pdy)
            return !Walkable(x + 1, y) && Walkable(x + 1, y + pdy);
        if (dx == -1 && dy == pdy)
            return !Walkable(x - 1, y) && Walkable(x - 1, y + pdy);
        return false;
    }
    public List<(int x, int y)> FindPath((int x, int y) start, (int x, int y) goal)
    {
        if (!Walkable(start.x, start.y) || !Walkable(goal.x, goal.y)) return null;
        int total = _w * _h;
        var g = new float[total];
        Array.Fill(g, float.PositiveInfinity);
        var cameFrom = new int[total];
        Array.Fill(cameFrom, -1);
        var closed = new bool[total];
        var open = new PriorityQueue<int, float>();
        int sid = Id(start.x, start.y);
        int gid = Id(goal.x, goal.y);
        g[sid] = 0f;
        open.Enqueue(sid, Octile(start.x, start.y, goal.x, goal.y));
        while (open.TryDequeue(out int cur, out _))
        {
            if (closed[cur]) continue;
            closed[cur] = true;
            if (cur == gid) break;
            int cx = X(cur), cy = Y(cur);
            int pdx = 0, pdy = 0;
            if (cameFrom[cur] != -1)
            {
                int px = X(cameFrom[cur]), py = Y(cameFrom[cur]);
                pdx = Math.Sign(cx - px);
                pdy = Math.Sign(cy - py);
            }
            for (int k = 0; k < 8; k++)
            {
                int dx = Dx[k], dy = Dy[k];
                if (cameFrom[cur] != -1 && !DirectionAllowed(cx, cy, pdx, pdy, dx, dy))
                    continue;
                var jp = Jump(cx, cy, dx, dy, goal.x, goal.y);
                if (jp == null) continue;
                var (jx, jy) = jp.Value;
                int jid = Id(jx, jy);
                if (closed[jid]) continue;
                float ng = g[cur] + Octile(cx, cy, jx, jy);
                if (ng + 1e-4f < g[jid])
                {
                    g[jid] = ng;
                    cameFrom[jid] = cur;
                    open.Enqueue(jid, ng + Octile(jx, jy, goal.x, goal.y));
                }
            }
        }
        if (cameFrom[gid] == -1 && gid != sid) return null;
        var path = new List<(int x, int y)>();
        for (int cur = gid; cur != -1; cur = cameFrom[cur])
            path.Add((X(cur), Y(cur)));
        path.Reverse();
        return path;
    }
}
public static class Program
{
    public static void Main()
    {
        // 8 x 5 空地图：x 范围 0..7，y 范围 0..4
        int[,] map = new int[8, 5];
        for (int x = 0; x < 8; x++) for (int y = 0; y < 5; y++) map[x, y] = 1;
        var path = new JpsPathfinder(map).FindPath((0, 0), (7, 4));
        if (path == null) { Console.WriteLine("没有可行路径"); return; }
        Console.WriteLine($"跳点数量：{path.Count}");
        Console.WriteLine(string.Join(" -> ", path));
    }
}`
const jpsOutput = `跳点数量：3
(0, 0) -> (4, 4) -> (7, 4)`

const dstarLiteCode = `using System;
using System.Collections.Generic;
// 教学简化版 D* Lite（4 方向、均匀代价 1）
// 从目标反向搜索；维护 g（已知代价）与 rhs（一步前瞻代价）；
// 地形变化时只重算受影响顶点，再增量修复开集
public sealed class DStarLite
{
    private const float Inf = float.PositiveInfinity;
    private static readonly int[] Dx = { 1, -1, 0, 0 };
    private static readonly int[] Dy = { 0, 0, 1, -1 };
    private readonly int _w, _h;
    private readonly bool[] _blocked;
    private readonly float[] _g;
    private readonly float[] _rhs;
    private readonly PriorityQueue<int, (float k1, float k2)> _open = new();
    private readonly bool[] _inOpen;
    private readonly float[] _openK1, _openK2;
    private int _goal, _start;
    private float _km;
    private bool _ready;
    public DStarLite(int width, int height)
    {
        _w = width;
        _h = height;
        int n = width * height;
        _blocked = new bool[n];
        _g = new float[n];
        _rhs = new float[n];
        _inOpen = new bool[n];
        _openK1 = new float[n];
        _openK2 = new float[n];
        Array.Fill(_g, Inf);
        Array.Fill(_rhs, Inf);
    }
    private int Id(int x, int y) => y * _w + x;
    private int X(int id) => id % _w;
    private int Y(int id) => id / _w;
    private bool Inside(int x, int y) => x >= 0 && y >= 0 && x < _w && y < _h;
    private float H(int a, int b) => Math.Abs(X(a) - X(b)) + Math.Abs(Y(a) - Y(b));
    private (float k1, float k2) Key(int u)
    {
        float m = Math.Min(_g[u], _rhs[u]);
        return (m + H(u, _start) + _km, m);
    }
    private static int CompareKey((float k1, float k2) a, (float k1, float k2) b)
    {
        int c = a.k1.CompareTo(b.k1);
        return c != 0 ? c : a.k2.CompareTo(b.k2);
    }
    private void UpdateVertex(int u)
    {
        if (_blocked[u])
        {
            _g[u] = Inf;
            _rhs[u] = Inf;
            _inOpen[u] = false;
            return;
        }
        if (u == _goal)
        {
            _rhs[u] = 0f;
        }
        else
        {
            float best = Inf;
            int ux = X(u), uy = Y(u);
            for (int k = 0; k < 4; k++)
            {
                int nx = ux + Dx[k], ny = uy + Dy[k];
                if (!Inside(nx, ny)) continue;
                int v = Id(nx, ny);
                if (_blocked[v]) continue;
                best = Math.Min(best, 1f + _g[v]);
            }
            _rhs[u] = best;
        }
        if (_g[u] != _rhs[u])
        {
            var key = Key(u);
            _openK1[u] = key.k1;
            _openK2[u] = key.k2;
            _inOpen[u] = true;
            _open.Enqueue(u, key);          // 惰性重复条目，用版本号过滤
        }
        else
        {
            _inOpen[u] = false;
        }
    }
    private void UpdateNeighborsOf(int u)
    {
        int ux = X(u), uy = Y(u);
        for (int k = 0; k < 4; k++)
        {
            int nx = ux + Dx[k], ny = uy + Dy[k];
            if (Inside(nx, ny)) UpdateVertex(Id(nx, ny));
        }
    }
    private void ComputeShortestPath()
    {
        while (_open.TryDequeue(out int u, out var key))
        {
            // 过期或已一致的条目直接丢
            if (!_inOpen[u] || key.k1 != _openK1[u] || key.k2 != _openK2[u]) continue;
            if (_g[u] == _rhs[u]) { _inOpen[u] = false; continue; }
            if (CompareKey(key, Key(_start)) >= 0 && _rhs[_start] == _g[_start])
            {
                _open.Enqueue(u, key);      // 已满足终止条件，放回
                break;
            }
            _inOpen[u] = false;
            if (_g[u] > _rhs[u])
            {
                _g[u] = _rhs[u];
            }
            else
            {
                _g[u] = Inf;
                UpdateVertex(u);
            }
            UpdateNeighborsOf(u);
        }
    }
    public bool Initialize(int goalX, int goalY, int startX, int startY)
    {
        if (!Inside(goalX, goalY) || !Inside(startX, startY)) return false;
        _goal = Id(goalX, goalY);
        _start = Id(startX, startY);
        if (_blocked[_goal] || _blocked[_start]) return false;
        _km = 0f;
        Array.Fill(_g, Inf);
        Array.Fill(_rhs, Inf);
        Array.Fill(_inOpen, false);
        _open.Clear();
        _ready = true;
        UpdateVertex(_goal);        // rhs[goal] = 0，入开集
        ComputeShortestPath();
        return _g[_start] < Inf;
    }
    public void SetBlocked(int x, int y, bool blocked)
    {
        if (!Inside(x, y)) return;
        int id = Id(x, y);
        if (_blocked[id] == blocked) return;
        _blocked[id] = blocked;
        if (!_ready) return;
        if (blocked)
        {
            _g[id] = Inf;
            _rhs[id] = Inf;
            _inOpen[id] = false;
        }
        else
        {
            UpdateVertex(id);
        }
        UpdateNeighborsOf(id);
    }
    public void SetStart(int x, int y)
    {
        if (!Inside(x, y)) return;
        int next = Id(x, y);
        _km += H(_start, next);     // 起点移动后累加启发偏移
        _start = next;
    }
    public bool Replan()
    {
        if (!_ready || _blocked[_start] || _blocked[_goal]) return false;
        ComputeShortestPath();
        return _g[_start] < Inf;
    }
    public float StartCost => _g[_start]; // 起点到目标的最优代价（均匀 4 向即步数）
}
public static class Program
{
    public static void Main()
    {
        var dstar = new DStarLite(7, 5);
        // 初始竖墙：x = 3 的 y = 0..2 被堵，缺口在 y = 3、4
        for (int y = 0; y <= 2; y++) dstar.SetBlocked(3, y, true);
        dstar.Initialize(5, 3, 1, 1);
        Console.WriteLine($"初始起点代价：{dstar.StartCost}");
        // 地图变化：缺口 (3,3) 被堵上，只需局部重规划
        dstar.SetBlocked(3, 3, true);
        if (!dstar.Replan()) { Console.WriteLine("已无路可走"); return; }
        Console.WriteLine($"封路重规划后起点代价：{dstar.StartCost}");
    }
}`
const dstarLiteOutput = `初始起点代价：6
封路重规划后起点代价：8`

const stateMachineText = `状态切换时（只做一次）：
  Patrol --发现玩家--> Chase：NavigationAgent.TargetPosition = 玩家位置
  Chase  --玩家移动超过 2 格--> 刷新 TargetPosition（不是每帧）
  Chase  --进入攻击距离--> Attack：停止寻路
  Chase  --丢失目标--> Search：TargetPosition = 最后目击位置
  Search --到达且等待超时--> Patrol：TargetPosition = 下一个巡逻点

每帧（所有状态通用）：
  if state == Attack: 转向/攻击，不移动
  else if !agent.IsNavigationFinished():
      next = agent.GetNextPathPosition()
      velocity = (next - global_position).Normalized() * speed
      move_and_slide()

移动后端可替换：
  Hero / 精英敌人 -> NavigationAgent2D（NavMesh，精确）
  小兵 / 虫群     -> 查 FlowField 方向 + 分离力（便宜，共享）`

</script>

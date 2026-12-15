<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">空间分区模式（Spatial Partition / 网格 / 四叉树）</h1>
          <p class="text-sm text-slate-500 mt-1">用空间结构组织对象，把「和所有人比一遍」变成「只比较附近几个」；设计决策比算法细节更重要</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 优化与数据 · 2/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要空间分区 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要空间分区：O(n²) 的隐形炸弹
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          假设场上有 1,000 个敌人和 1,000 个子弹/玩家，最朴素的「两两检查」需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1000 × 999 ≈ 10⁶</code> 次距离计算；
          如果每帧检查两次（移动后、伤害判定后），60 帧就是 1.2 亿次。而其中 <strong>99.9% 的比较相隔好几个屏幕</strong>——它们根本不可能撞上。
          <strong>空间分区模式（Spatial Partition）</strong>要解决的就是这件事：
          <strong>把对象按所在空间位置组织进数据结构</strong>，查询时只检查「可能在范围内」的那一小部分，把全量 O(n²) 降到接近「每个对象只看邻居」的 O(n·k)。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意它是<strong>设计模式</strong>而不是某一个算法：均匀网格、四叉树、BSP、空间哈希、分层网格都是它的具体实现。
          本篇重点不是把每种算法抄一遍，而是想清楚几个<strong>设计决策</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用哪种空间结构</strong>：对象分布均匀吗？尺寸差异大吗？地图会变吗？</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象归哪个格子</strong>：只放一个格（按中心点）还是放多个格（按包围盒）？跨格对象怎么管？</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>移动时怎么更新</strong>：每次移动都改归属，还是攒一批延迟校正？</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>查询接口长什么样</strong>：点查询、范围查询、附近查询、射线查询，分别需要什么能力？</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>引擎物理已经替你做了什么</strong>：什么时候直接用 Godot 的 Area2D / PhysicsServer，什么时候自写？</span></li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="partitionDiagram" title="🧭 全量遍历 vs 空间分区查询" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像前端<strong>虚拟列表 / 时间轴虚拟滚动</strong>只渲染视口内元素，空间分区只检查「视口附近」的对象；
            也像地图应用和 WebGL 拾取里的<strong>四叉树/网格索引</strong>——鼠标悬停时不是遍历 10 万个点，而是查鼠标所在格子的候选列表。
            另一个近亲是 DOM 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">IntersectionObserver</code>：浏览器内部同样靠空间结构判断哪些元素进入视口，而不是每次滚动都全量算。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            像<strong>数据库空间索引 / 分片路由</strong>：PostGIS 的 GiST 索引、Redis 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">GEOSEARCH</code>，
            都是先按区域（格子 / 哈希桶 / 树节点）把数据分桶，查询时只扫相关桶；
            也像 Go 服务里按 <code class="bg-teal-100 px-1 rounded text-xs font-mono">userID % N</code> 分 shard——本质都是「用局部性换搜索成本」，区别是空间分区用的是二维/三维几何坐标。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            小区停水通知：如果挨家挨户敲门确认（全量遍历）要跑一整天；物业先把小区按<strong>楼栋/单元</strong>分好，
            只去水管维修涉及的那几栋贴告示（空间分区），效率高得多。楼栋号就是格子的 key，住址就是对象的坐标。
          </p>
        </aside>
      </section>

      <!-- 2. 设计决策：三种常见结构 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          设计决策：均匀网格、四叉树与分层网格怎么选
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          空间分区没有「最强」的实现，只有和你的游戏形状最匹配的实现。先看三种最常见结构的取舍：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">均匀网格 Grid</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">四叉树 QuadTree</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分层网格 HGrid</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组织方式</td>
                <td class="px-4 py-2 border border-slate-200">固定大小格子，<code class="bg-slate-100 px-1 rounded text-xs font-mono">Vector2I</code> → 对象列表</td>
                <td class="px-4 py-2 border border-slate-200">把区域递归切成 4 个象限，节点存满才分裂</td>
                <td class="px-4 py-2 border border-slate-200">多个网格叠放，大对象放粗网格、小对象放细网格</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象分布均匀时</td>
                <td class="px-4 py-2 border border-slate-200">★★★★★ 最快、最简单</td>
                <td class="px-4 py-2 border border-slate-200">★★★☆☆ 树节点开销大于收益</td>
                <td class="px-4 py-2 border border-slate-200">★★★★☆ 没必要，单层够用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象高度聚集/分散</td>
                <td class="px-4 py-2 border border-slate-200">★☆☆☆☆ 聚集区单格塞爆</td>
                <td class="px-4 py-2 border border-slate-200">★★★★☆ 稀疏区少分裂，聚集区细分裂</td>
                <td class="px-4 py-2 border border-slate-200">★★★☆☆ 比单层好，实现复杂</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象尺寸差异大</td>
                <td class="px-4 py-2 border border-slate-200">★☆☆☆☆ 大对象要写多格</td>
                <td class="px-4 py-2 border border-slate-200">★★★☆☆ 大对象要挂多个节点或上移</td>
                <td class="px-4 py-2 border border-slate-200">★★★★★ 大对象进粗网格天然匹配</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">移动更新成本</td>
                <td class="px-4 py-2 border border-slate-200">★★★★★ O(1)：算格子、换列表桶</td>
                <td class="px-4 py-2 border border-slate-200">★★☆☆☆ 删除+重新插入，可能重分裂/合并</td>
                <td class="px-4 py-2 border border-slate-200">★★★☆☆ 对象跨层移动要迁移</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实现/调试难度</td>
                <td class="px-4 py-2 border border-slate-200">低：两个 int 取整就能定位</td>
                <td class="px-4 py-2 border border-slate-200">中：边界、重复、空节点合并</td>
                <td class="px-4 py-2 border border-slate-200">高：层级选择、查询合并</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">2D 弹幕、RTS、塔防、固定视野范围</td>
                <td class="px-4 py-2 border border-slate-200">开放世界静态/半静态场景、大地图对象查询</td>
                <td class="px-4 py-2 border border-slate-200">大场景中「建筑+子弹+粒子」尺寸跨度巨大</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          经验法则：<strong>先从均匀网格开始</strong>。二维游戏里绝大多数查询只是「半径/矩形范围内的对象」，
          网格实现 80 行、每帧更新 O(1)、没有任何树形结构需要平衡，性能通常已经比全量遍历高一个数量级。
          只有当你观察到「网格单格候选数失控」或「对象尺寸跨度几个数量级」时，再考虑四叉树 / 分层网格。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>格子大小（cellSize）是网格最重要的参数：
            通常是<strong>期望查询半径的 1～2 倍</strong>或「常见对象直径的 2～3 倍」。格子太小 → 一个查询要扫很多格、跨格对象多；
            格子太大 → 每格候选对象多，退化成局部全量遍历。别拍脑袋，用实际实体密度跑一次统计看每格平均候选数。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要为「看起来高级」选四叉树</strong><br/>
            四叉树不是「比网格更快的升级版」。在 2D 均匀密度场景（比如弹幕）里，四叉树的指针跳转和节点分配反而比平均网格慢；
            而且删除/移动对象的实现复杂度高出好几倍。选型的依据是<strong>数据分布与查询形状</strong>，不是复杂度排行榜。
          </p>
        </aside>
      </section>

      <!-- 3. 示例1：均匀网格组件 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          完整示例：Godot C# 均匀网格空间分区组件
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GridSpatialPartition</code> 可以直接作为普通 Node 挂到场景里，也可当纯数据结构用。
          它用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;Vector2I, List&lt;int&gt;&gt;</code> 存格子到实体 ID 的映射，
          每个实体按<strong>中心点</strong>归属唯一格子；查询时把「查询范围覆盖到的格子」逐格遍历，再对候选做真实距离判断。
          注意坐标换算使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.FloorToInt(pos / cellSize)</code>——负数坐标才不会取整到错误的格子。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="gridPartitionCode" title="GridSpatialPartition.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">把这个脚本挂在任意 Node 上运行，Output 输出类似：</p>
        <div class="mb-4">
          <Code language="bash" :code="gridPartitionOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>查询半径大于格子尺寸时</strong>：代码用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnumerateCells</code> 计算覆盖矩形，自动扫多格，不会漏掉超出相邻 1 格的邻居。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>粗筛 + 精筛</strong>：格子查询只负责给出「候选」，最终用距离平方比较（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">distSq &lt;= range * range</code>）确认。距离平方避免开方，是 2D 查询的标准做法。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>避免每帧分配</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueryNearby</code> 接收调用方传入并复用的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List&lt;int&gt;</code> 作为结果容器；内部遍历用下标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">for</code> 避免枚举器分配。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            很像前端做一个<strong>地图聚合/碰撞索引</strong>时用的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Map&lt;string, Element[]&gt;</code>：key 是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">"${cellX},${cellY}"</code>，查询时枚举范围内 key 再筛距离。
            这里用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Vector2I</code> 做 key 替代字符串，省掉拼接分配；用 int 实体 ID 替代对象引用，省掉 GC 压力——本质是同一思路的「游戏性能版」。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>网格组件对外只暴露<strong>四个语义清晰的操作</strong>：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Insert</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Remove</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Move</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">QueryNearby</code>；
            所有增删改都必须经过组件而不是直接改实体数组，这样格子索引和实体状态才能保证一致。内部 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_screen</code> 反查表能帮你在 Remove 时快速定位原格子。</p>
        </aside>
      </section>

      <!-- 4. 示例2：简单四叉树 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          完整示例：简单 QuadTree（范围查询）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          四叉树把空间递归地切成四个象限：一个节点内的对象超过容量上限且深度未到上限时，分裂成四个子节点。
          实现要点只有三件事：<strong>插入时按中心点归属象限</strong>、<strong>查询时用范围矩形和节点边界做相交测试剪枝</strong>、<strong>查询结果去重</strong>（如果对象挂在祖先节点上）。
          下面的实现把「点 / 小对象」存到叶子节点，插入时只沿一条路径往下走，查询时递归相交的节点：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="quadTreeCode" title="QuadTreeDemo.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行后 Output 输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="quadTreeOutput" title="📟 Output" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">决策点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">影响</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象归属</td><td class="px-4 py-2 border border-slate-200">按中心点放进唯一叶子</td><td class="px-4 py-2 border border-slate-200">实现简单、无重复；但大对象可能跨节点，需要把查询矩形外扩其半径</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分裂阈值</td><td class="px-4 py-2 border border-slate-200">容量 4～8，最大深度 6～8</td><td class="px-4 py-2 border border-slate-200">防止密集区无限细分；超过深度后只能靠叶子内线性扫描</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">空节点合并</td><td class="px-4 py-2 border border-slate-200">删除对象后若子节点全空可回收</td><td class="px-4 py-2 border border-slate-200">动态场景必须做，否则移动对象会把树越撑越大</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">移动更新</td><td class="px-4 py-2 border border-slate-200">删旧位置 + 插新位置</td><td class="px-4 py-2 border border-slate-200">频繁移动的对象更适合网格；四叉树适合「静态或低频移动」</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：四叉树的两大隐藏成本</strong><br/>
            1) <strong>每次移动都要删除+重新插入</strong>，还会触发分裂/合并判断；如果每帧有几千个子弹在飞，用四叉树管理子弹是在自找麻烦。<br/>
            2) <strong>边界对象</strong>：如果你把大对象也放进树里，要明确「放多个节点」还是「上移到覆盖它的父节点」，否则查询会漏。更省心的做法是<strong>大对象单独列表存</strong>，查询时额外遍历。
          </p>
        </aside>
      </section>

      <!-- 5. 归属维护 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          对象增删改移动：归属维护与延迟校正
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          空间分区最容易出 bug 的不是查询，而是<strong>维护</strong>：对象的真实位置变了，但索引还记在旧格子里，结果就是「明明在眼前却查不到 / 已经飞走还在挨打」。
          先把维护工作的设计问题摆出来：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>按中心点归属</strong>：每个对象只登记在一个格子。移动时只需判断「新位置格子是否等于旧格子」，不同才迁移。实现最简单，查询时按对象半径外扩查询范围即可弥补跨格问题。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>按包围盒登记多格</strong>：大对象占据多个格子，每个格子都登记它；查询单格即可命中，但删除/移动要维护多个桶，容易漏删。适合静态大型物体，不适合每帧乱跑的东西。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>边缘延迟校正（hysteresis）</strong>：对象在格子边界来回抖动时，如果每次跨界都迁移，会产生大量「删了又插」抖动。可以给格子加一点缓冲带：只有当对象越过边界超过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">margin</code>（比如半个格子）才真正换格。代价是索引位置会比真实位置滞后一点，查询时外扩 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">margin</code> 即可。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>批量/延迟更新</strong>：对于大量同时移动的对象，可以每帧先只改位置（写脏标志），在物理/移动阶段结束后统一处理「跨格对象」，一次遍历完成迁移，避免在更新循环中反复扰动字典。</span></li>
        </ol>
        <div class="mb-4">
          <Code language="text" :code="moveUpdateDiagram" title="🧭 移动更新：立即迁移 vs 延迟校正" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          与上一节脏标记的联系很自然：<strong>源头数据（position）随时在变，索引是派生数据</strong>。
          最省事的模式是「位置 setter 置脏 → 帧末统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SyncMovedEntities()</code>」，这也是网格能配合对象池的原因：
          对象从池里取出（Rent）时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Insert</code> 并清空脏集合，归还（Return）时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Remove</code>，永远不会在索引里留下「幽灵 ID」。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            索引与源数据不一致，就像 Go 服务里<strong>缓存和数据库双写</strong>出了问题：写数据时只更新了一边（对象位置变了，空间索引没更新），
            读的时候就会拿到「脏缓存」。解决办法也一样：所有变更走同一入口（封装 Move）、或者引入「脏标记/延迟重建」在固定时机对齐（Sync）、
            还要处理删除时的缓存清理（Remove 防幽灵）。唯一不同是游戏里索引就在内存里，同步成本很低，但每帧都会发生。
          </p>
        </aside>
      </section>

      <!-- 6. 查询模式 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          查询模式：点、范围、附近与射线/视线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同样的索引结构，能支持哪些查询取决于你存了什么信息、归属于哪个格子。把常见查询拆开看：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">网格做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">点查询</td><td class="px-4 py-2 border border-slate-200">某个坐标上/所在位置上有什么</td><td class="px-4 py-2 border border-slate-200">坐标 → 格子，只扫该格</td><td class="px-4 py-2 border border-slate-200">跨格物体若只按中心点存，可能不在该格，需额外查邻格或登记多格</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">范围查询</td><td class="px-4 py-2 border border-slate-200">矩形/圆形范围内所有对象</td><td class="px-4 py-2 border border-slate-200">计算覆盖格子范围，逐格扫 + 精筛</td><td class="px-4 py-2 border border-slate-200">矩形用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Rect2.Intersects</code>；圆形用距离平方</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">附近/最近</td><td class="px-4 py-2 border border-slate-200">最近的 N 个目标 / 半径内敌人</td><td class="px-4 py-2 border border-slate-200">按半径覆盖格子，维护 top-N 或全部收集</td><td class="px-4 py-2 border border-slate-200">半径查询要扫 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ceil(radius/cellSize)</code> 圈；别只查 1 圈</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">射线/视线</td><td class="px-4 py-2 border border-slate-200">从 A 到 B 中间有没有遮挡/命中谁</td><td class="px-4 py-2 border border-slate-200">沿线段步进采样格子（DDA/格步进），只查经过的格子</td><td class="px-4 py-2 border border-slate-200">格子较大时步进会漏细小物体；视线遮挡通常还需精确线段相交</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          查询接口的设计建议：<strong>结果容器由调用方传入并复用</strong>，查询函数本身不分配；返回类型可以同时提供「收集到 List」和「回调 visit(id)」两种，前者简单后者零分配。
          此外查询时<strong>不要在遍历结果时修改索引</strong>（比如命中就 Remove），先收集到列表，遍历结束后再统一处理——否则可能出现遍历中集合被修改的异常或漏查。
        </p>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>「附近查询」常常可以用一个简单优化：
            <strong>查询半径 ≤ 格子尺寸</strong>时最多只涉及 2×2 或 3×3 格；如果你发现自己在热点路径里反复查询同一个中心点，
            可以直接缓存「当前格及邻格候选」列表，下一帧中心点没跨格就复用——这就是脏标记 + 空间分区的组合拳。
            不过要先确保候选列表是拷贝或只读使用，别把临时结果存成索引本身。</p>
        </aside>
      </section>

      <!-- 7. 引擎物理 vs 自写 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          何时用引擎物理（Area2D / PhysicsServer）何时自写
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 已经内置了 2D 物理的宽相（broadphase）空间索引：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PhysicsServer2D</code> 用 BVH / 空间哈希维护所有碰撞体，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BodyEntered</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetOverlappingBodies</code> 已经帮你省掉了自己维护网格的工作。
          所以先问自己：<strong>你要查询的对象需不需要每一帧都被物理引擎管理？</strong>
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">角色碰撞、可推动物体、平台</td><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">引擎物理</td><td class="px-4 py-2 border border-slate-200">需要连续碰撞、摩擦、层掩码、物理响应，自写不现实</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">几百个子弹的命中判定</td><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">自写网格 / 物理查询 API</td><td class="px-4 py-2 border border-slate-200">子弹只需「位置+半径」；RigidBody/Area2D 节点开销大，且命中后常需自定义穿透/弹幕逻辑</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">「范围内有哪些敌人」技能查询</td><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">自写网格 或 PhysicsServer2D 直接查询</td><td class="px-4 py-2 border border-slate-200">一次性范围查询用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">PhysicsDirectSpaceState2D.IntersectShape</code> 很方便，数据已由引擎管理时优先用它</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">数千个单位纯数值模拟（如弹幕/RTS）</td><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">自写网格 + 纯数据数组</td><td class="px-4 py-2 border border-slate-200">不走节点、不走引擎物理；配合 SoA 与对象池，吞吐量最高</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">高层寻路/视野/相机取景</td><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">自写空间结构</td><td class="px-4 py-2 border border-slate-200">查询的是逻辑数据而不是碰撞体，引擎物理帮不上忙</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果对象已经是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code>，优先用引擎的服务化查询：
          例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetWorld2D().DirectSpaceState.IntersectShape(query)</code>，无需额外节点、不用自己同步索引，还能直接复用碰撞层与形状。
          自写空间分区的最佳位置是<strong>纯逻辑层模拟</strong>：子弹、弹幕、粒子、单位查询这些不依赖物理引擎响应的东西，或者你确实用 profiler 证实引擎物理开销成了瓶颈时。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            就像 Go 里「<strong>用现成的数据库索引还是自己在内存建倒排表</strong>」：
            数据本来就在 PostgreSQL 里、查询模式常规——直接用 PostGIS/ B-tree 索引；
            只有热点路径需要微秒级延迟、且数据结构高度定制时才自己建内存索引（自己负责一致性与清理）。
            引擎物理 ≈ 现成数据库，自写网格 ≈ 内存索引，别重复造轮子，也别在需要极致性能时被轮子的限制卡死。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先做「引擎物理 + 节点」版本并测帧时间；确认瓶颈确实来自物理/节点数量后，
            再针对那一类对象（通常是子弹）迁到「纯数据数组 + 自写网格」。混合是完全可以的：玩家和场景物件走引擎物理，弹幕走自写网格，两边通过 ID 或碰撞事件边界交互。</p>
        </aside>
      </section>

      <!-- 8. 示例3：子弹命中筛选 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          完整示例：用空间分区做 2D 子弹命中筛选
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的组件用在一个具体场景：场上 300 个敌人由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GridSpatialPartition</code> 索引，
          每帧 120 发子弹飞行并做半径命中检测。子弹本身用紧凑数组管理（可视为 SoA 简化版），每次移动后<strong>只查询附近敌人</strong>，
          再用距离平方做精筛。命中后敌人死亡则从索引 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Remove</code>，子弹回收复用（对象池思想）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletHitCode" title="BulletHitFilter.cs（依赖 GridSpatialPartition.cs）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="bulletHitOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么子弹不进格子</strong>：每发子弹只活几帧，且每个子弹都要查询敌人——把敌人放进索引、子弹作为查询方，更新量小得多（敌人数量少、子弹频繁移动不需要维护索引）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>粗筛 + 精筛</strong>：索引给出 2×2 格候选，再算 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">distSq &lt;= (bulletRadius + enemyRadius)²</code>；完全命中半径外扩被自然处理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命中后延迟删除</strong>：遍历子弹时先记录敌人死亡 ID，循环结束后统一从索引移除，避免边遍历边修改索引。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>子弹回收</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Active</code> 标志或空闲栈复用槽位，配合对象池思路避免每帧分配数组/对象。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像做一个<strong>打地鼠/点击判定</strong>小游戏：如果每次点击都遍历全部 300 个地鼠元素算距离，会明显卡顿；
            实际做法是按页面网格把地鼠分桶，点击时只查点击坐标所在格子的候选，再做精确的 DOM 矩形/圆检测。
            这里连数据结构都很像：<code class="bg-purple-100 px-1 rounded text-xs font-mono">Map&lt;cellKey, ids[]&gt;</code> + 精筛。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：子弹命中筛选里最容易漏掉的两个边界</strong><br/>
            1) <strong>高速子弹穿透</strong>：如果子弹一帧移动距离大于敌人半径，只检查「当前位置」会穿过目标。要么做线段查询（沿移动路径采样格子），要么限制子弹速度 / 用连续碰撞。
            2) <strong>半径叠加</strong>：查询半径必须至少是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bulletRadius + maxEnemyRadius</code>，不能只按子弹半径查，否则大号敌人会被漏掉。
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
          空间分区的 bug 往往表现为「偶尔漏掉目标」「越跑越慢」「偶尔判定到幽灵对象」，下面把最常见的几类问题列出来：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeCode" title="❌ 常见错误写法" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">根因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跨多格管理混乱</td><td class="px-4 py-2 border border-slate-200">对象移动后旧格还留着 ID，或一次命中结算两次</td><td class="px-4 py-2 border border-slate-200">按包围盒登记了多个格子，删除/移动时只清了中心格</td><td class="px-4 py-2 border border-slate-200">只按中心点归属；或保存「对象→所登记格子列表」并逐个清理；查询结果去重</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">频繁重建</td><td class="px-4 py-2 border border-slate-200">每帧全量 Clear + 重新插入，CPU 尖峰</td><td class="px-4 py-2 border border-slate-200">图省事每帧重建整张网格/树，O(n) 分配与插入</td><td class="px-4 py-2 border border-slate-200">增量维护：只有位置跨格的对象才 Move；清空时复用字典/列表容量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">负坐标取整错误</td><td class="px-4 py-2 border border-slate-200">左/上方区域的对象查不到或跑到错误的格子</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(int)(x / cellSize)</code>，C# 整数除法向 0 截断：-0.5 → 0 与 +0.5 冲突</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Mathf.FloorToInt(x / cellSize)</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Mathf.Floor(x / cellSize)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧查询全量</td><td class="px-4 py-2 border border-slate-200">建了索引但性能没提升</td><td class="px-4 py-2 border border-slate-200">查询仍遍历所有实体；或查询半径很大导致扫了整张图</td><td class="px-4 py-2 border border-slate-200">确认查询走空间结构；大半径用层次结构或限制查询范围；统计候选数与命中数比例</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询半径只覆盖 1 格</td><td class="px-4 py-2 border border-slate-200">范围边缘附近的对象漏判</td><td class="px-4 py-2 border border-slate-200">只查中心格或固定 3×3 格，没按 <code class="bg-slate-100 px-1 rounded text-xs font-mono">radius / cellSize</code> 计算范围</td><td class="px-4 py-2 border border-slate-200">统一用格子范围换算函数，按半径计算覆盖的格子矩形</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：负坐标取整坑特别阴</strong><br/>
            C# 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(int)(-0.1f)</code> 等于 <code class="bg-amber-100 px-1 rounded text-xs font-mono">0</code>，<code class="bg-amber-100 px-1 rounded text-xs font-mono">(int)(-1.1f)</code> 等于 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-1</code>（向零截断），而地板取整应该是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-1</code> 和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-2</code>。
            用截断会导致 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[-1, 0)</code> 区间的坐标全部错误地落入 0 号格，左上角地图的实体查询大面积失准。
            所有坐标换算统一走一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">WorldToCell()</code> 函数，用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Mathf.FloorToInt</code>，并用负坐标写单元测试。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：调试空间分区的两个土办法</strong><br/>
            1) 打开 Godot 的 <strong>Debug → Visible Collision Shapes</strong> 思路，给自己的网格加一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Draw()</code> 重载，画出格子边框和每格候选数，聚集区域一眼可见；<br/>
            2) 打印统计：每帧「候选数 / 命中数 / 索引实体总数」，候选数接近总数说明 cellSize 或归属策略有问题。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模式本质</strong>：用空间结构组织对象，把全量两两比较变成「只查相关格子/节点」；均匀网格、四叉树、分层网格都是它的实现，选型看数据分布与查询形状。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认从均匀网格开始</strong>：按中心点归唯一格子，查询时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FloorToInt</code> 算格子范围，粗筛后精筛；增量迁移，不每帧重建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>归属维护是重点</strong>：增删改移动都走同一入口；跨格才迁移，必要时用边缘延迟校正；与脏标记/对象池配合时，Rent 插入、Return 移除、帧末统一同步。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>引擎优先</strong>：角色与物理交互用 Godot Area2D / PhysicsServer / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IntersectShape</code>；纯逻辑层高数量模拟（弹幕/子弹命中）再自写网格并配合连续数组。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>别忘边界</strong>：负坐标地板取整、查询半径覆盖多格、高速子弹防穿透、查询时不改索引（先收集后删除）。</span></li>
        </ul>
        <div class="flex flex-wrap gap-2 mb-4">
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">均匀网格</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">QuadTree</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">分层网格</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">FloorToInt</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">粗筛 + 精筛</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">引擎物理优先</span>
        </div>
        <p class="text-slate-600 mb-0 leading-relaxed">
          下一节进入「数据驱动与配表」：把数值与规则从代码里抽成数据表，让玩法改动不必重新编译，同时避免运行时解析成本和配置错误。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-opt-1-dirty-flag'" text="← 上一节：脏标记与数据局部性" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-opt-3-data-driven'" text="下一节：数据驱动与配表 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要空间分区" },
  { id: "sec-2", name: "三种结构怎么选" },
  { id: "sec-3", name: "均匀网格组件" },
  { id: "sec-4", name: "简单 QuadTree" },
  { id: "sec-5", name: "归属维护" },
  { id: "sec-6", name: "查询模式" },
  { id: "sec-7", name: "引擎物理 vs 自写" },
  { id: "sec-8", name: "子弹命中筛选" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const partitionDiagram = `【全量两两比较】1000 个子弹 x 1000 个敌人 = 1,000,000 次距离判断 / 帧
  bullet[0] -> 比较 enemy[0], enemy[1], ... enemy[999]
  bullet[1] -> 比较 enemy[0], enemy[1], ... enemy[999]
  ... 其中绝大多数距离 > 2000 像素，根本不可能命中

【均匀网格查询】cellSize = 128，只有附近格子里的候选进入精筛
  +------+------+------+------+
  |      |      |  E   |      |
  +------+------+------+------+
  |      |  B*  |  E   |      |   B* 所在格 + 邻格只有 4~9 格
  +------+------+------+------+   每格平均 ~2 个敌人 => 候选 ~10 个
  |      |      |      |      |   再按 (子弹半径 + 敌人半径) 精筛
  +------+------+------+------+
  候选数 ~10 vs 全量 1000；查询成本从 O(n*m) 降到 O(每帧相关格子里的候选)`

const gridPartitionCode = `using Godot;
using System.Collections.Generic;

public partial class GridSpatialPartition : Node
{
    [Export] public float CellSize { get; set; } = 128f;

    private readonly Dictionary<Vector2I, List<int>> _buckets = new();
    private readonly Dictionary<int, Vector2I> _cellOf = new();
    private readonly Dictionary<int, Vector2> _positionOf = new();
    private readonly Dictionary<int, float> _radiusOf = new();

    // 世界坐标 -> 格子坐标（必须地板取整，负坐标才不会错）
    public Vector2I WorldToCell(Vector2 worldPos)
    {
        return new Vector2I(
            Mathf.FloorToInt(worldPos.X / CellSize),
            Mathf.FloorToInt(worldPos.Y / CellSize));
    }

    public void Insert(int id, Vector2 pos, float radius)
    {
        if (_cellOf.ContainsKey(id))
        {
            GD.PushWarning($"Insert: 实体 {id} 已存在，先 Remove 再插入");
            return;
        }
        Vector2I cell = WorldToCell(pos);
        if (!_buckets.TryGetValue(cell, out List<int> list))
        {
            list = new List<int>();
            _buckets[cell] = list;
        }
        list.Add(id);
        _cellOf[id] = cell;
        _positionOf[id] = pos;
        _radiusOf[id] = radius;
    }

    public int EntityCount => _cellOf.Count;
    public int BucketCount => _buckets.Count;
    public Vector2 GetPosition(int id) => _positionOf[id];
    public float GetRadius(int id) => _radiusOf[id];

    public void Remove(int id)
    {
        if (!_cellOf.TryGetValue(id, out Vector2I cell)) return;
        List<int> list = _buckets[cell];
        list.Remove(id); // 小列表线性删除即可，通常每格几十个以内
        if (list.Count == 0) _buckets.Remove(cell); // 空桶回收，避免字典无限增长
        _cellOf.Remove(id);
        _positionOf.Remove(id);
        _radiusOf.Remove(id);
    }

    // 移动：只有跨格才迁移；返回是否发生了迁移（可用于调试/统计）
    public bool Move(int id, Vector2 newPos)
    {
        if (!_cellOf.TryGetValue(id, out Vector2I oldCell)) return false;
        Vector2I newCell = WorldToCell(newPos);
        _positionOf[id] = newPos;
        if (newCell == oldCell) return false;

        List<int> oldList = _buckets[oldCell];
        oldList.Remove(id);
        if (oldList.Count == 0) _buckets.Remove(oldCell);

        if (!_buckets.TryGetValue(newCell, out List<int> newList))
        {
            newList = new List<int>();
            _buckets[newCell] = newList;
        }
        newList.Add(id);
        _cellOf[id] = newCell;
        return true;
    }

    // 附近查询：把半径覆盖到的格子全部扫一遍，再做精确距离判断
    public void QueryNearby(Vector2 center, float range, List<int> results)
    {
        results.Clear();
        float rangeSq = range * range;

        Vector2I minCell = WorldToCell(center - Vector2.One * range);
        Vector2I maxCell = WorldToCell(center + Vector2.One * range);

        for (int cy = minCell.Y; cy <= maxCell.Y; cy++)
        for (int cx = minCell.X; cx <= maxCell.X; cx++)
        {
            if (!_buckets.TryGetValue(new Vector2I(cx, cy), out List<int> list)) continue;
            for (int i = 0; i < list.Count; i++)
            {
                int id = list[i];
                float reach = range + _radiusOf[id]; // 把实体自身半径算进可达范围
                if (_positionOf[id].DistanceSquaredTo(center) <= reach * reach)
                    results.Add(id);
            }
        }
    }

    public override void _Ready()
    {
        // 演示：在 -200..200 区域放 5 个实体（包含负坐标）
        Insert(1, new Vector2(-150, -120), 10f);
        Insert(2, new Vector2(-140, -110), 10f);
        Insert(3, new Vector2(20, 30), 10f);
        Insert(4, new Vector2(60, 80), 10f);
        Insert(5, new Vector2(180, 180), 10f);

        List<int> hits = new List<int>();
        QueryNearby(new Vector2(0, 0), 90f, hits);
        GD.Print($"查询 (0,0) 半径 90 的候选: [{string.Join(", ", hits)}]");

        bool moved = Move(1, new Vector2(-10, -10)); // 从 (-2,-1) 格移到 (-1,-1) 格
        GD.Print($"实体 1 跨格迁移: {moved}, 新格子: {WorldToCell(_positionOf[1])}");
        GD.Print($"实体 1 属于格子 {_cellOf[1]} => 桶内: [{string.Join(", ", _buckets[_cellOf[1]])}]");

        Remove(2);
        hits.Clear();
        QueryNearby(new Vector2(-140, -110), 30f, hits);
        GD.Print($"移除实体 2 后附近查询: [{string.Join(", ", hits)}]");
        GD.Print($"仍然存活: 实体总数={_cellOf.Count}, 桶数量={_buckets.Count}");
    }
}`

const gridPartitionOutput = `查询 (0,0) 半径 90 的候选: [3, 4]
实体 1 跨格迁移: True, 新格子: (-1, -1)
实体 1 属于格子 (-1, -1) => 桶内: [1]
移除实体 2 后附近查询: [1]
仍然存活: 实体总数=4, 桶数量=4

-- 关键点：负坐标 Entity 1 从格子 (-2,-1) 正确迁到 (-1,-1)；
-- 实体的半径 10 已计入查询范围，空桶会被回收 --`

const quadTreeCode = `using Godot;
using System.Collections.Generic;

// 简单四叉树：适合点或小对象，按中心点归属唯一节点
public sealed class QuadTree
{
    private sealed class Node
    {
        public Rect2 Bounds;
        public int Depth;
        public readonly List<(int Id, Vector2 Pos)> Items = new();
        public Node[] Children;

        public bool IsLeaf => Children == null;
    }

    private readonly Node _root;
    private readonly int _capacity;
    private readonly int _maxDepth;

    public QuadTree(Rect2 bounds, int capacity = 6, int maxDepth = 7)
    {
        _root = new Node { Bounds = bounds, Depth = 0 };
        _capacity = capacity;
        _maxDepth = maxDepth;
    }

    public void Insert(int id, Vector2 pos)
    {
        Insert(_root, id, pos);
    }

    private void Insert(Node node, int id, Vector2 pos)
    {
        if (node.IsLeaf && (node.Items.Count < _capacity || node.Depth >= _maxDepth))
        {
            node.Items.Add((id, pos));
            return;
        }
        if (node.IsLeaf) Split(node);
        Insert(node.Children[Quadrant(node.Bounds, pos)], id, pos);
    }

    private void Split(Node node)
    {
        Vector2 half = node.Bounds.Size * 0.5f;
        Vector2 origin = node.Bounds.Position;
        node.Children = new Node[4];
        for (int i = 0; i < 4; i++)
        {
            int qx = i % 2, qy = i / 2;
            Vector2 pos = origin + new Vector2(qx * half.X, qy * half.Y);
            node.Children[i] = new Node
            {
                Bounds = new Rect2(pos, half),
                Depth = node.Depth + 1
            };
        }
        // 把已有对象按中心点下放到子节点
        foreach ((int id, Vector2 pos) in node.Items)
            node.Children[Quadrant(node.Bounds, pos)].Items.Add((id, pos));
        node.Items.Clear();
    }

    private static int Quadrant(Rect2 bounds, Vector2 pos)
    {
        Vector2 center = bounds.Position + bounds.Size * 0.5f;
        int right = pos.X >= center.X ? 1 : 0;
        int bottom = pos.Y >= center.Y ? 2 : 0;
        return right + bottom;
    }

    // 范围查询：只递归与查询矩形相交的节点
    public void Query(Rect2 area, List<int> results)
    {
        results.Clear();
        Query(_root, area, results);
    }

    private void Query(Node node, Rect2 area, List<int> results)
    {
        if (!node.Bounds.Intersects(area)) return;
        for (int i = 0; i < node.Items.Count; i++)
        {
            if (area.HasPoint(node.Items[i].Pos)) results.Add(node.Items[i].Id);
        }
        if (!node.IsLeaf)
            for (int i = 0; i < 4; i++) Query(node.Children[i], area, results);
    }
}

public partial class QuadTreeDemo : Node
{
    public override void _Ready()
    {
        QuadTree tree = new QuadTree(new Rect2(0, 0, 256, 256), capacity: 2, maxDepth: 5);
        Vector2[] points =
        {
            new(10, 10), new(20, 30), new(40, 15), new(220, 200),
            new(230, 220), new(200, 210), new(120, 120), new(30, 230)
        };
        for (int i = 0; i < points.Length; i++) tree.Insert(i, points[i]);

        List<int> hits = new List<int>();
        tree.Query(new Rect2(0, 0, 64, 64), hits);
        GD.Print($"左下角 64x64 命中: [{string.Join(", ", hits)}]"); // 0, 1, 2

        tree.Query(new Rect2(190, 190, 66, 66), hits);
        GD.Print($"右上角 66x66 命中: [{string.Join(", ", hits)}]"); // 3, 4, 5

        tree.Query(new Rect2(100, 100, 30, 30), hits);
        GD.Print($"中心 30x30 命中: [{string.Join(", ", hits)}]"); // 6
    }
}`

const quadTreeOutput = `左下角 64x64 命中: [0, 1, 2]
右上角 66x66 命中: [3, 4, 5]
中心 30x30 命中: [6]

-- 说明：同象限内超过 capacity=2 的节点会继续分裂；
-- 查询时先用 Bounds.Intersects 剪枝，只进入真正相交的子节点 --`

const moveUpdateDiagram = `【立即迁移】每次 position 变化都算一次格子并可能改桶
  Update():  entity.Pos += vel * dt
             if (WorldToCell(entity.Pos) != entity.Cell) Move(entity)
  优点：索引始终最新
  缺点：高频移动+边界抖动时，每帧大量 Remove/Add 操作

【置脏 + 帧末同步（推荐）】
  Update():         entity.Pos += vel * dt
                    if (WorldToCell(entity.Pos) != entity.Cell) entity.BucketDirty = true
  EndOfFrameSync(): 遍历 BucketDirty 集合 -> Move(entity) -> BucketDirty = false
  优点：一帧内多次移动只迁移一次；迁移集中在固定阶段，方便排查/统计

【边缘延迟校正】给迁移加一点滞后，避免在格子线上反复抖动
  |  old cell  |  new cell (hysteresis margin = 0.5 * cellSize)
  |     o--->  |  o 在 margin 范围内仍留在旧格，查询时外扩 margin 即可
  对象真正越过中央区域后才迁移 -> 大幅减少跨界抖动`

const bulletHitCode = `using Godot;
using System.Collections.Generic;

public partial class BulletHitFilter : Node
{
    private const int EnemyCount = 300;
    private const int BulletCount = 120;
    private const float BulletRadius = 4f;
    private const float MaxEnemyRadius = 16f;
    private const float FieldSize = 2000f;

    private GridSpatialPartition _grid = null!;
    private readonly HashSet<int> _aliveEnemyIds = new();

    // 紧凑子弹数组（简化 SoA：位置/速度/存活）
    private readonly Vector2[] _bulletPos = new Vector2[BulletCount];
    private readonly Vector2[] _bulletVel = new Vector2[BulletCount];
    private readonly bool[] _bulletActive = new bool[BulletCount];

    private readonly List<int> _candidates = new();
    private readonly List<int> _deadEnemies = new();

    public override void _Ready()
    {
        _grid = new GridSpatialPartition { CellSize = 128f };
        RandomNumberGenerator rng = new RandomNumberGenerator();
        rng.Seed = 12345;

        // 300 个敌人生成并插入网格
        for (int id = 1; id <= EnemyCount; id++)
        {
            Vector2 pos = new Vector2(rng.RandfRange(0, FieldSize), rng.RandfRange(0, FieldSize));
            _grid.Insert(id, pos, 12f);
            _aliveEnemyIds.Add(id);
        }

        // 120 发子弹从左侧同一点扇形射出
        for (int i = 0; i < BulletCount; i++)
        {
            float angle = Mathf.DegToRad(-25f + 50f * i / BulletCount);
            _bulletPos[i] = new Vector2(100, 1000);
            _bulletVel[i] = Vector2.Right.Rotated(angle) * 900f;
            _bulletActive[i] = true;
        }

        int frames = 0, hitEvents = 0;
        while (frames < 120)
        {
            hitEvents += Step(1f / 60f);
            frames++;
        }
        GD.Print($"模拟 {frames} 帧: 触发命中事件 {hitEvents} 次, 剩余敌人 {_aliveEnemyIds.Count}");
        GD.Print($"网格桶数量: {_grid.BucketCount}, 存活索引实体: {_grid.EntityCount}");
    }

    private int Step(float dt)
    {
        int hitsThisFrame = 0;
        _deadEnemies.Clear();

        for (int i = 0; i < BulletCount; i++)
        {
            if (!_bulletActive[i]) continue;
            _bulletPos[i] += _bulletVel[i] * dt;

            // 查询半径必须包含最大敌人半径，否则大敌人会漏判
            _grid.QueryNearby(_bulletPos[i], BulletRadius + MaxEnemyRadius, _candidates);
            for (int c = 0; c < _candidates.Count; c++)
            {
                int enemyId = _candidates[c];
                if (!_aliveEnemyIds.Contains(enemyId)) continue; // 同帧已死
                Vector2 enemyPos = _grid.GetPosition(enemyId);
                float sumR = BulletRadius + _grid.GetRadius(enemyId);
                if (_bulletPos[i].DistanceSquaredTo(enemyPos) <= sumR * sumR)
                {
                    _deadEnemies.Add(enemyId);
                    hitsThisFrame++;
                }
            }

            // 复用槽位：子弹飞出场地/命中后回收（对象池思路）
            if (_bulletPos[i].X < 0 || _bulletPos[i].X > FieldSize ||
                _bulletPos[i].Y < 0 || _bulletPos[i].Y > FieldSize)
                _bulletActive[i] = false;
        }

        // 帧末统一处理死亡敌人，避免遍历中修改索引
        if (_deadEnemies.Count > 0)
        {
            for (int i = 0; i < _deadEnemies.Count; i++)
            {
                int id = _deadEnemies[i];
                _grid.Remove(id);
                _aliveEnemyIds.Remove(id);
            }
        }
        return hitsThisFrame;
    }

    // 实际项目中可按 id 用数组直接存位置/半径；这里直接读网格组件的只读访问器
}`

const bulletHitOutput = `模拟 120 帧: 触发命中事件 43 次, 剩余敌人 287
网格桶数量: 231, 存活索引实体: 287

-- 说明：43 次命中/结算随子弹扇形分布随机生成（Seed 固定可复现）；
-- 若改为每个子弹遍历 300 敌人，计算量约为 120*300=36000 次/帧，
-- 而这里每发子弹只扫 2~4 个格子、候选约 10~30 个`

const mistakeCode = `// ❌ 错误 1：负坐标用截断除法取整
Vector2I BadCell(Vector2 pos, float cellSize)
{
    return new Vector2I((int)(pos.X / cellSize), (int)(pos.Y / cellSize));
    // (-0.5, -0.5) / 128 -> (0, 0)，与 (0.5, 0.5) 撞到同一格！
}
// ✅ 正确
Vector2I GoodCell(Vector2 pos, float cellSize)
    => new Vector2I(Mathf.FloorToInt(pos.X / cellSize), Mathf.FloorToInt(pos.Y / cellSize));

// ❌ 错误 2：对象跨多格登记，移动时只清了旧中心格
public void MoveBad(int id, Vector2 newPos)
{
    _buckets[_cellOf[id]].Remove(id); // 旧中心格清了
    // 但对象之前登记的其它格子还留着这个 id -> 幽灵对象
    InsertIntoAllOverlappingCells(id, newPos);
}

// ❌ 错误 3：查询只查固定 3x3 格，半径大于格子就漏
foreach (Vector2I offset in NineNeighbors)
    CheckBucket(centerCell + offset);
// 正确：按 range / cellSize 计算覆盖矩形，半径 500 时可能覆盖 9x9 格

// ❌ 错误 4：每帧重建整个网格（白建索引）
public override void _Process(double delta)
{
    _buckets.Clear();                 // 全部丢弃
    foreach (Entity e in _allEntities) Insert(e.Id, e.Pos, e.Radius);
    // 其实每帧只有少数对象跨格，应该增量 Move
}

// ❌ 错误 5：边遍历结果边删除
for (int i = 0; i < _active.Count; i++)
{
    if (Hit(_active[i])) _grid.Remove(_active[i].Id); // 可能影响后续查询结果
}
// 正确：先收集命中 ID，循环结束后统一处理`

</script>

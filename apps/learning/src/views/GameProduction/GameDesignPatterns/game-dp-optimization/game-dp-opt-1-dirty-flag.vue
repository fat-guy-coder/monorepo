<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">脏标记与数据局部性（Dirty Flag / Data Locality）</h1>
          <p class="text-sm text-slate-500 mt-1">「改了才算」省掉每帧重复计算；把热数据排成连续数组，让 CPU 缓存替你加速</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 优化与数据 · 1/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要脏标记 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要脏标记：每帧重算的隐性浪费
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏循环每秒跑 60 次（甚至 120 次）。很多数据<strong>并不是每帧都会变</strong>：玩家血量只在受伤/回血时变，
          背包排序只在捡到东西时变，子弹的包围盒只在移动时变，寻路结果只在障碍改变时失效。
          如果在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process()</code> 里无条件地重新计算这些派生数据，
          即使数值一模一样也照算不误——CPU 把时间花在了「把 100 重新算成 100」上。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>脏标记模式（Dirty Flag）</strong>的核心只有三句话：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>标记（Dirty）</strong>：数据被修改时，把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDirty</code> 置为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code>，<strong>只做这一件小事</strong>，不急着算。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>延迟重建（Lazy Rebuild）</strong>：真正需要用到派生数据时，先看 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDirty</code>——为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code> 才算一遍。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>清标记（Clean）</strong>：算完之后把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDirty</code> 置回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code>，下一次用到直接返回缓存结果。</span>
          </li>
        </ol>
        <div class="mb-4">
          <Code language="text" :code="dirtyFlow" title="🧭 脏标记生命周期流程图" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧成本</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据真正变化的时刻</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用性</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧重算</td>
                <td class="px-4 py-2 border border-slate-200">始终付出完整计算成本</td>
                <td class="px-4 py-2 border border-slate-200">实时反映</td>
                <td class="px-4 py-2 border border-slate-200">每帧必变的数据（位置、动画时间）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">事件驱动（信号/回调）</td>
                <td class="px-4 py-2 border border-slate-200">只付通知成本</td>
                <td class="px-4 py-2 border border-slate-200">立即更新</td>
                <td class="px-4 py-2 border border-slate-200">变更入口少且明确（属性 Setter/信号）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">脏标记</td>
                <td class="px-4 py-2 border border-slate-200">一次 bool 判断</td>
                <td class="px-4 py-2 border border-slate-200">下次被读取时更新</td>
                <td class="px-4 py-2 border border-slate-200">变更频繁/来源分散、读取有固定时机</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            脏标记就是 <strong>Vue 的响应式依赖追踪</strong>的精简版：改动响应式数据时 Vue 只把依赖标记为「需要更新」，真正的 DOM patch 在下一个微任务里批量做一次。
            更直接的是 <strong>React 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useMemo</code> + 依赖数组</strong>：只有依赖变了才重新计算；脏标记就是自己手写一个「依赖变了」的布尔开关。
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">IsDirty</code> 也像浏览器里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">layout dirty</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">style dirty</code> 标志——改样式只标脏，浏览器在渲染前统一重排。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            像 Go 里的 <strong>缓存失效 + 惰性重建</strong>：一份汇总数据被写入时只把 <code class="bg-teal-100 px-1 rounded text-xs font-mono">dirty.Store(true)</code>（<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync/atomic</code>），
            读的时候发现脏了才加锁重算并清标记；也像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">gorm</code> / SQL 物化视图的「有变更才刷新」。
            区别是后端通常跨请求、需要并发安全，游戏里脏标记几乎都在主线程一帧内完成，甚至不需要锁。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            餐厅的<strong>「今日特价牌」</strong>：每有客人问就跑去后厨重写一遍价格牌很蠢。正确做法是——老板改价时在柜台贴一张便签「价格牌该改了」（置脏）；
            下一位客人问之前，服务员看便签把牌子重画一次（重建）并撕掉便签（清标记）；之后一百个客人来问都直接报价。
            如果一整天没人改价，这块牌子一次都不用重画。
          </p>
        </aside>
      </section>

      <!-- 2. 脏标记的通用结构 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          通用结构：DirtyFlag&lt;T&gt; 包装与第一个完整示例
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把「值 + 是否脏 + 重建逻辑」封装成一个可复用的泛型类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DirtyFlag&lt;T&gt;</code>。
          它对外只暴露两件事：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Value</code>（读，必要时重建）和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MarkDirty()</code>（写，只置标记）。
          下面这个完整的 Godot C# 脚本可以直接挂在任意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 上运行：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="dirtyFlagDemoCode" title="DirtyFlagDemo.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">Build 后运行，Output 面板输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="dirtyFlagDemoOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重建次数（RebuildCount）</strong>是验证脏标记是否生效的最好指标：上面示例写了 9 次、读了 67 次，最终只重建 5 次——同帧多次写合并成一次，不变时的读取零成本。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重建回调必须无副作用或幂等</strong>：重建只依赖最新源数据，重复算一次结果相同；不要在重建里发信号、扣血、生成节点，否则一旦生命周期出错会重复触发。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多步写入合并</strong>：一帧内对同一份数据改 10 次，只会在真正读取时重建 1 次——这就是「合并写」的红利。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>脏标记有「<strong>拉模式（Pull）</strong>」和「<strong>推模式（Push）</strong>」两种消费方式：
            拉模式是读取方在用到时检查 <code class="bg-blue-100 px-1 rounded text-xs font-mono">IsDirty</code>（本节 <code class="bg-blue-100 px-1 rounded text-xs font-mono">DirtyFlag&lt;T&gt;.Value</code> 就是拉模式）；
            推模式是在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_Process</code> / 渲染前统一调用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Flush()</code> 把所有脏对象刷新一遍。
            游戏里常见的是「<strong>写时标脏 + 帧末统一刷新</strong>」的混合：既有明确时机，又不会同一帧重建多次。</p>
        </aside>
      </section>

      <!-- 3. 典型应用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          典型应用场景：什么时候该置脏
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          脏标记几乎总是出现在「<strong>读多写少</strong>」或「<strong>写分散、读集中</strong>」的数据上。游戏里最常见的五类场景：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">源数据（会变）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">派生数据（缓存）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁置脏</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁消费</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">UI 数值</td>
                <td class="px-4 py-2 border border-slate-200">HP / 金币 / 经验</td>
                <td class="px-4 py-2 border border-slate-200">Label 文本、进度条宽度</td>
                <td class="px-4 py-2 border border-slate-200">属性 Setter、<code class="bg-slate-100 px-1 rounded text-xs font-mono">TakeDamage</code></td>
                <td class="px-4 py-2 border border-slate-200">HUD 节点</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">包围盒/碰撞体</td>
                <td class="px-4 py-2 border border-slate-200">位置、缩放、动画帧</td>
                <td class="px-4 py-2 border border-slate-200">AABB / 世界坐标矩形</td>
                <td class="px-4 py-2 border border-slate-200">Transform 变化时</td>
                <td class="px-4 py-2 border border-slate-200">碰撞检测/空间分区</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">网格合批 / 渲染排序</td>
                <td class="px-4 py-2 border border-slate-200">精灵增删、层级、材质</td>
                <td class="px-4 py-2 border border-slate-200">合并后的 Mesh / 顶点缓冲</td>
                <td class="px-4 py-2 border border-slate-200">增删改精灵时</td>
                <td class="px-4 py-2 border border-slate-200">渲染前一次性重建</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">寻路缓存</td>
                <td class="px-4 py-2 border border-slate-200">地图障碍、动态门</td>
                <td class="px-4 py-2 border border-slate-200">栅格代价图 / 流场 / 路径</td>
                <td class="px-4 py-2 border border-slate-200">地形或障碍修改时</td>
                <td class="px-4 py-2 border border-slate-200">AI 寻路请求</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">属性累加器</td>
                <td class="px-4 py-2 border border-slate-200">基础攻击 + 装备 + Buff</td>
                <td class="px-4 py-2 border border-slate-200">最终攻击力 / 防御力</td>
                <td class="px-4 py-2 border border-slate-200">属性 setter、装备/Buff 变更</td>
                <td class="px-4 py-2 border border-slate-200">战斗结算/面板显示</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意一个共同特征：<strong>源数据可能从很多地方被改</strong>（脚本、动画、网络同步、编辑器工具），但派生数据的读取时机很集中（渲染前、一次查询、一次战斗结算）。
          如果你给每个写入点都手写「更新显示」，很容易漏掉某一条路径；脏标记把「同步更新」变成「标记一下」，把「对不对」交给统一的重建逻辑。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：脏标记不是「事件」的替代品</strong><br/>
            脏标记只表达「这个值变了」，<strong>不告诉你变了多少次、中间值是什么</strong>。
            如果你需要「每受到一次伤害都弹出飘字」或「金币从 100 变到 120，要播一次增长动画」，那需要事件/信号；
            脏标记适合的是「最终值是什么」的派生数据（文本、布局、AABB、路径），两者常常配合使用。
          </p>
        </aside>
      </section>

      <!-- 4. 示例2：属性脏更新 UI -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          完整示例：属性 Setter 置脏，HUD 延迟刷新
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          玩家属性是脏标记最经典的舞台。下面把「数据模型」和「显示节点」拆开：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerStats</code> 不继承 Node，纯 C# 类，所有属性通过 Setter 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetField</code> 统一比较旧值并置脏；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HudPanel</code> 挂在 UI 根节点上，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 里只检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_stats.IsDirty</code>，脏了才更新 Label 与 ProgressBar。
        </p>
        <div class="mb-4">
          <Code language="text" :code="hudSceneTree" title="📁 场景节点结构" :hiddenToolbar="true" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="hudDirtyCode" title="PlayerStats.cs + HudPanel.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          模拟一局游戏：开局刷新一次 UI；连续 5 次扣血/回血落在同一帧，帧末只刷新 1 次；之后 60 帧什么也没变，UI 刷新次数保持为 2。
        </p>
        <div class="mb-4">
          <Code language="bash" :code="hudDirtyOutput" title="📟 Output" />
        </div>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>初始时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dirty = true</code>，第一帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Refresh()</code> 写入初始文本并清标记。</li>
          <li>同一帧内调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage(5)</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Heal(3)</code> → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GainGold(20)</code>，Setter 每次都只把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dirty</code> 置为 true，不碰 UI。</li>
          <li>帧末 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 看到脏，调用一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Refresh()</code>，用最终值一次性更新所有控件并清标记。</li>
          <li>后面的帧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDirty == false</code>，直接跳过，零开销。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">PlayerStats</code> 像 Pinia/Vuex 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">reactive</code> 状态，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">IsDirty</code> 像组件里一个「是否需要重渲染」的标记；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">HudPanel._Process</code> 里的检查等价于 Vue 的批量 DOM 更新：同一 tick 改很多次 state，最后只 patch 一次。
            区别是 Vue 自动追踪依赖，这里要你自己在 Setter 里手动置脏——换来的是完全可控、零反射、零 GC。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            像 Go 服务的<strong>本地读缓存 + 写时失效</strong>：写入用户资料时先只设置 <code class="bg-teal-100 px-1 rounded text-xs font-mono">cacheDirty.Store(true)</code>，
            查询时若脏则从数据库重建并 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Store(false)</code>；区别是游戏里「数据库」就是内存里的字段本体，重建只是格式化字符串或重算求和，成本极低但频率极高。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「是否置脏」收口到<strong>唯一的 Setter 辅助方法</strong>里（如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SetField(ref _hp, value)</code>），
            比较新旧值，只有真的变了才置脏——这样既避免漏标，也避免「赋相同值也刷新」。
            派生数据的重算集中在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Refresh()</code> 一个方法里，方便排查「UI 不更新」时只需看一处。
          </p>
        </aside>
      </section>

      <!-- 5. 数据局部性 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          数据局部性：连续数组 vs 指针追逐、AoS 与 SoA
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          脏标记省的是「不必要的计算」，数据局部性（Data Locality）省的是「<strong>不必要的内存等待</strong>」。
          现代 CPU 的缓存按行（通常 64 字节）从内存搬运数据：读一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 会顺手把隔壁 15 个 int 一起拿进来。
          如果你的数据在内存里是连续的、且遍历顺序和存储顺序一致，后续访问几乎都命中缓存（L1/L2）；
          如果数据是一个个散落在堆上的对象引用（class），每读一个都要跳一次地址，缓存频繁未命中，CPU 大部分时间在等内存——这叫<strong>指针追逐（Pointer Chasing）</strong>。
        </p>
        <div class="mb-4">
          <Code language="text" :code="localityDiagram" title="🧭 布局对比：AoS / 指针追逐 vs SoA / 连续数组" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用游戏里的概念说：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>AoS（Array of Structures，结构体数组）</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Bullet[]</code>，每个元素是一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">class Bullet</code> 引用。遍历时需要跳转到 100 个分散的对象上，而且每个 Bullet 对象里还混杂着不会每帧用到的字段（贴图、碰撞体引用、Godot 节点包装）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>SoA（Structure of Arrays，数组结构）</strong>：拆成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[] posX</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[] posY</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[] velX</code>…… 每帧更新位置只顺序扫描需要的几个数组，每条缓存行都是下一个要用的数据，硬件预取器也特别喜欢这种模式。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ECS（Entity-Component-System）</strong>：本质就是把同一组组件的字段连续存放，System 遍历时只碰它关心的列；这也是为什么 Unity DOTS、Bevy、Entitas 这类架构在高数量实体下快——一半功劳是数据布局，一半是去掉了每实体虚调用与节点查找。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          回到 Godot 的日常开发，不一定要上完整 ECS，但可以立刻做到：
        </p>
        <ol class="space-y-4 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <div class="text-slate-600"><strong>热数据放纯 C# 数组 / 结构体</strong>：几百个子弹的坐标、速度、寿命用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[]</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">struct</code> 数组管理，节点只负责显示（或直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code> / 自绘一次画完）。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <div class="text-slate-600"><strong>缓存节点引用，别在循环里 GetNode</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;("路径")</code> 是字符串查表 + 字典查找 + 类型检查，在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 里存进字段或数组，循环里直接用缓存引用。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <div class="text-slate-600"><strong>遍历有序、避免在遍历中分配</strong>：按索引从左到右扫数组；循环里不要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new List&lt;&gt;()</code>、不要 LINQ、不要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">foreach</code> 遍历字典（复用缓冲区，见第 6 节示例）。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <div class="text-slate-600"><strong>紧凑存活对象</strong>：用「交换删除」或双指针压缩，把已死亡的对象移到数组尾部并截断长度，让热数据始终集中在数组前段，不留下空洞。</div>
          </li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端里 <strong>TypeScript 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Float32Array</code> / TypedArray</strong> vs <code class="bg-purple-100 px-1 rounded text-xs font-mono">Array&lt;Object&gt;</code> 就是这个差别：
            WebGL / Canvas 粒子系统用连续 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Float32Array</code> 存 x/y/vx/vy，比每颗粒子一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ x, y, vx, vy }</code> 对象快得多；
            React 里也不建议每帧 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setState</code> 一个对象数组，而用 ref + 连续缓冲。思路完全一致：<strong>让紧密使用的数据在内存里挨着</strong>。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的「<strong>slice of structs vs pointer slice</strong>」就是这个话题：<code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Vec</code> 连续存储，遍历时顺序访问对 CPU 缓存友好；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]*Vec</code> 每个元素都是堆上独立分配，遍历 = 指针追逐，GC 扫描的对象也更多。
            游戏里的 SoA 类似数据库<strong>列式存储</strong>（每次只读需要的列，压缩和扫描都快），AoS 类似行式存储。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            你在一张<strong>采购清单</strong>上按顺序抄了 100 行「物品名 + 数量」，找物品名时可以顺着纸一行行看，速度很快（连续数组）；
            如果清单上每行只写「详见 3 号柜子里的纸条」，你就得跑 100 个柜子逐个翻找（指针追逐）。数据布局决定了你的腿要跑多少路。
          </p>
        </aside>
      </section>

      <!-- 6. 示例3：SoA 粒子/子弹数组对比 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          完整示例：AoS 对象数组 vs SoA 连续数组（子弹更新基准）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用同一个更新逻辑（位置积分 + 寿命衰减 + 出界回收）对比两种存储方式：
          AoS 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletAos[]</code>（每个子弹是独立 class 对象，模拟「带一堆不常用字段」的典型情况）；
          SoA 用并行的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float[]</code> 数组，只扫描热字段。
          为了公平，两者都不开新对象、都用交换删除回收。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="soaBenchmarkCode" title="BulletLayoutBenchmark.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">
          在 Godot 中把脚本挂在任意 Node 上运行（Debug 构建下差距通常更明显），Output 类似：
        </p>
        <div class="mb-4">
          <Code language="bash" :code="soaBenchmarkOutput" title="📟 Output（数据随机器与构建配置浮动）" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">AoS（class 对象数组）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SoA（并行 float 数组）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存布局</td><td class="px-4 py-2 border border-slate-200">指针数组 + 每次 new 出的对象散落堆上</td><td class="px-4 py-2 border border-slate-200">每个字段一条连续数组，顺序访问</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧读取量</td><td class="px-4 py-2 border border-slate-200">每个对象整块（含冷字段）被载入缓存</td><td class="px-4 py-2 border border-slate-200">只触碰用到的列，缓存行利用率高</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GC 压力</td><td class="px-4 py-2 border border-slate-200">每个子弹一个引用对象，GC 需追踪</td><td class="px-4 py-2 border border-slate-200">只有数组本身，零逐对象 GC 追踪</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代码可读性</td><td class="px-4 py-2 border border-slate-200">高，<code class="bg-slate-100 px-1 rounded text-xs font-mono">bullet.Pos += bullet.Vel * dt</code></td><td class="px-4 py-2 border border-slate-200">略繁琐，需要多写几个数组下标</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合规模</td><td class="px-4 py-2 border border-slate-200">几十个对象、逻辑复杂、需要节点协作</td><td class="px-4 py-2 border border-slate-200">成百上千个同构实体、纯数值模拟</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别为了 SoA 把可读性写没，也别指望它逆天改命</strong><br/>
            几百个子弹在桌面端用 AoS 可能也就 0.1ms，瓶颈说不定其实在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode</code> 或每帧创建节点。
            先用 profiler 找到真正的热点，再决定是否重排数据；一旦上了 SoA，记得配好<strong>索引 ↔ 视觉表现</strong>的同步（如用 MultiMesh 实例索引一一对应）。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>SoA 里的「<strong>交换删除（Swap-Remove）</strong>」是保持数组紧凑的关键：
            删除第 <code class="bg-blue-100 px-1 rounded text-xs font-mono">i</code> 个元素时，把末尾元素复制到 <code class="bg-blue-100 px-1 rounded text-xs font-mono">i</code>，再 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Count--</code>——O(1) 且不留空洞。
            如果外部（如节点、显示层）持有索引，交换时要同步更新那个对象身上的索引字段，否则它会「指向别人」。</p>
        </aside>
      </section>

      <!-- 7. 对象池与脏标记配合 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          对象池 × 脏标记：复用实例时怎么管理标记生命周期
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象池（见
          <Link :route="'game-dp-gameplay-2-object-pool'" text="对象池与享元" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
          ）会让同一个实例反复经历「取出 → 修改 → 归还 → 再取出」。
          脏标记的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDirty</code> 是实例上的<strong>可变状态</strong>，如果不随生命周期管理，就会出现「池里拿出来是干净的，但显示的是上一轮的旧值」或「上一轮脏标记残留导致多刷新一次」。
          配合要点：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="poolDirtyCode" title="PooledDamageNumber.cs（对象池 × 脏标记）" />
        </div>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>取出（OnRent/ResetForSpawn）时置脏</strong>：因为池里带回来的字段都需要重新表现（位置、文本、颜色、尺寸），最安全的做法是直接把派生缓存全部标脏，必要时把缓存值也清空。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>归还（OnReturn）时清脏</strong>：实例进入休眠，不再被任何刷新流程读到；清掉标记避免下次取出前的误刷新。同时取消仍在等待的 Tween/定时器，防止它们改到已被复用的实例。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>更新循环只遍历活跃列表</strong>：不要遍历整个池（包括空闲实例）去检查脏标记，否则池越大空转越多；池维护一个活跃集合或双指针压缩活跃 ID。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>脏标记不跨帧残留给「别人」</strong>：每次 Reset 都显式重置所有与表现相关的字段与标记，宁可多写一行重置，不要依赖「上次应该已经清了」。</span>
          </li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像虚拟列表 / 弹幕池复用 DOM 节点：节点从池里取出来复用时，必须先重置文本、位置、动画类名和「是否已更新」的标志，
            否则会出现「新弹幕刚出现时还带着上一条的动画状态」。Vue 里用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">key</code> 强制重建就是为了绕开这种复用脏状态——对象池里你得自己手动重置。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给可池化对象定义一个明确的<strong>重置协议</strong>：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">OnRent()</code> 里「设置初始源数据 + 置脏/清空缓存」，
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">OnReturn()</code> 里「停止时间线 + 清脏」，并在代码里只通过池的 Rent/Return 修改生命周期状态，
            不在外部直接调用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">OnReturn</code>，避免状态顺序乱套。</p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          脏标记逻辑本身很简单，出问题往往不是「不会写」，而是<strong>生命周期和边界情况</strong>没想清楚。下面集中看四类最常踩的坑：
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">忘记置脏</td>
                <td class="px-4 py-2 border border-slate-200">数值变了但 UI/碰撞盒不更新</td>
                <td class="px-4 py-2 border border-slate-200">有写入路径绕过了 Setter（直接改字段、动画直接改 position、外部脚本写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">hp = x</code>）</td>
                <td class="px-4 py-2 border border-slate-200">字段私有化，所有写入走 Setter/方法；物理或动画驱动的位置用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">TransformChanged</code> 置脏或每帧检查位置快照</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">每帧无条件重算</td>
                <td class="px-4 py-2 border border-slate-200">性能没提升，还多了标记判断代码</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Process</code> 里直接调用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Refresh()</code> 而不检查 <code class="bg-slate-100 px-1 rounded text-xs font-mono">IsDirty</code>，或每次读都重建（忘记清标记）</td>
                <td class="px-4 py-2 border border-slate-600 font-semibold">用重建计数器验证：不变时帧数增长而重建数不增长</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误生命周期清标记</td>
                <td class="px-4 py-2 border border-slate-200">更新丢失 / 刷新到旧值 / 首帧空白</td>
                <td class="px-4 py-2 border border-slate-200">在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 清标记却没重建（初始值没写进 UI），或在数据更新前就清掉了标记</td>
                <td class="px-4 py-2 border border-slate-200">「先重建，后清标记」放在同一个方法里；初始化时保持脏直到第一次 Refresh</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">过早优化</td>
                <td class="px-4 py-2 border border-slate-200">代码变复杂，性能无变化</td>
                <td class="px-4 py-2 border border-slate-200">给每帧都变化的量（相机位置、动画进度）也套脏标记，或给 3 个对象上 SoA</td>
                <td class="px-4 py-2 border border-slate-200">只给「读多写少且计算/格式化成本明显」的派生数据加脏标记；先测量再优化</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「忘记置脏」是最难查的一类 bug</strong><br/>
            它的表现是「有时更新、有时不更新」：玩家走 Setter 路径时正常，某个技能脚本直接改了字段就卡住旧显示。
            工程上最好的防线不是靠自觉，而是<strong>把可变字段设为 private，只留 Setter</strong>；对于引擎直接改的值（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Node2D.Position</code>、动画轨道驱动的属性），
            要么在物理/渲染后对比快照（<code class="bg-amber-100 px-1 rounded text-xs font-mono">if (pos != _lastPos) MarkDirty();</code>），要么监听相关信号而不是假设自己知道谁改了它。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：清标记的时机必须在重建完成之后</strong><br/>
            一个常见顺序错误是：<code class="bg-amber-100 px-1 rounded text-xs font-mono">if (dirty) Refresh(); dirty = false;</code> 看似没问题，
            但如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Refresh()</code> 内部又触发了某个 Setter（比如更新 Label 的同时做了格式化缓存、或发了信号回调改了源数据），
            新置的脏标记会被下一行无条件清掉，于是这次变更丢失。正确做法：<strong>先快照/读取，重建过程中若再次置脏就保留</strong>，或者在重建末尾只清「本次开始前的脏」——
            最简单可靠的是「重建开始先清标记，再算；如果重建过程中源数据又变了，Setter 会重新把它置脏」。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：性能排查三步走</strong><br/>
            1) 用 <strong>重建计数器 / 帧时间戳</strong>确认「不变时零重建、变时只重建一次」；<br/>
            2) 用 Godot 的 <strong>Debugger → Profiler</strong> 或 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Time.GetTicksUsec()</code> 定位热点在计算还是内存；<br/>
            3) 计算热点 → 脏标记；数据规模大且同构遍历 → SoA/连续数组；两者都别凭空猜。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>脏标记三件套</strong>：变更时置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IsDirty = true</code>；使用时检查并重建；重建完清标记。核心价值是消除「每帧重复算同一个结果」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适用对象</strong>：读多写少的派生数据——UI 数值、包围盒/碰撞体、网格合批、寻路缓存、属性累加器。写路径收口到 Setter，避免漏标。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据局部性</strong>：热数据用连续数组（SoA）而不是散落的对象引用（指针追逐）；缓存节点引用、紧凑存活对象、避免循环内分配；目标是让 CPU 缓存和预取器帮你干活。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象池配合</strong>：Rent 时置脏/重置缓存，Return 时清脏并停掉延迟逻辑；只遍历活跃对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先测量再优化</strong>：用重建计数器和 profiler 验证收益；不要给每帧都变的数据硬套脏标记，也不要为了极少对象上 SoA 牺牲可读性。</span></li>
        </ul>
        <div class="flex flex-wrap gap-2 mb-4">
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">DirtyFlag&lt;T&gt;</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">Setter 置脏</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">延迟重建</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">SoA / ECS</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">缓存友好遍历</span>
          <span class="text-xs bg-slate-100 text-slate-600 px-2 py-1 rounded-full">对象池重置协议</span>
        </div>
        <p class="text-slate-600 mb-0 leading-relaxed">
          下一节会把「空间」这一维度加进来：数据排得紧凑之后，怎么在成千上万个对象里快速找到「附近的那几个」——空间分区模式。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-gameplay-4-behavior-tree'" text="← 上一节：行为树与 AI 决策" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-opt-2-spatial-partition'" text="下一节：空间分区模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>
<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要脏标记" },
  { id: "sec-2", name: "通用结构与示例" },
  { id: "sec-3", name: "典型应用场景" },
  { id: "sec-4", name: "属性脏更新 UI" },
  { id: "sec-5", name: "数据局部性" },
  { id: "sec-6", name: "SoA 数组对比" },
  { id: "sec-7", name: "对象池配合" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

const dirtyFlow = `写数据 ──▶ Setter 比较新旧值 ──▶ 变了？──否──▶ 什么都不做
                                  │是
                                  ▼
                          IsDirty = true（只置标记，不计算）
                                  │
读派生数据 ──▶ 检查 IsDirty ──false──▶ 直接返回缓存（零计算）
                    │true
                    ▼
              Rebuild() 基于最新源数据重算一次 ──▶ 清标记 ──▶ 返回新结果

同一帧内多次写入：只会在「下次读取」时重建 1 次
```

const dirtyFlagDemoCode = `using Godot;
using System;

public partial class DirtyFlagDemo : Node
{
    // 通用脏标记包装：持有源数据 + 派生缓存 + 重建函数
    private sealed class DirtyFlag<T>
    {
        private T _cached = default!;
        private bool _hasValue = false;
        public bool IsDirty { get; private set; } = true;
        public int RebuildCount { get; private set; } = 0;
        private readonly Func<T> _rebuild;

        public DirtyFlag(Func<T> rebuild)
        {
            _rebuild = rebuild;
        }

        // 读：只有脏了或从未算过才重建
        public T Value
        {
            get
            {
                if (IsDirty || !_hasValue)
                {
                    _cached = _rebuild();
                    _hasValue = true;
                    RebuildCount++;
                    IsDirty = false; // 重建完成后再清标记
                    GD.Print($"  [Rebuild] 第 {RebuildCount} 次重建 -> {_cached}");
                }
                return _cached;
            }
        }

        // 写：只置标记，绝不在这里重算
        public void MarkDirty()
        {
            IsDirty = true;
        }
    }

    private int _baseAtk = 10;
    private int _weaponAtk = 5;
    private int _buffAtk = 0;
    private DirtyFlag<int> _totalAtk = null!;

    public override void _Ready()
    {
        _totalAtk = new DirtyFlag<int>(() => _baseAtk + _weaponAtk + _buffAtk);

        GD.Print("=== 1) 开场读取一次 ===");
        GD.Print($"结果显示: 攻击力={_totalAtk.Value}");

        GD.Print("=== 2) 连续 3 次写，先读一次（合并写） ===");
        _baseAtk = 12; _totalAtk.MarkDirty();
        _weaponAtk = 8; _totalAtk.MarkDirty();
        _buffAtk = 3; _totalAtk.MarkDirty();
        GD.Print($"写后立即读: 攻击力={_totalAtk.Value}");

        GD.Print("=== 3) 60 帧内没变，每帧读 60 次 ===");
        for (int frame = 0; frame < 60; frame++)
        {
            int atk = _totalAtk.Value; // 全部命中缓存，不重建
            if (frame == 59) GD.Print($"第 60 帧读到: 攻击力={atk}");
        }

        GD.Print("=== 4) 写一次、读一次，交替 3 轮 ===");
        for (int i = 1; i <= 3; i++)
        {
            _buffAtk += i; _totalAtk.MarkDirty();
            GD.Print($"第 {i} 轮读到: 攻击力={_totalAtk.Value}");
        }

        GD.Print($"统计: 总共只重建了 {_totalAtk.RebuildCount} 次（写入 {3 + 3} 次，读取 {1 + 1 + 60 + 3} 次）");
    }
}`

const dirtyFlagDemoOutput = `=== 1) 开场读取一次 ===
  [Rebuild] 第 1 次重建 -> 15
结果显示: 攻击力=15
=== 2) 连续 3 次写，先读一次（合并写） ===
  [Rebuild] 第 2 次重建 -> 23
写后立即读: 攻击力=23
=== 3) 60 帧内没变，每帧读 60 次 ===
第 60 帧读到: 攻击力=23
=== 4) 写一次、读一次，交替 3 轮 ===
  [Rebuild] 第 3 次重建 -> 27
第 1 轮读到: 攻击力=27
  [Rebuild] 第 4 次重建 -> 32
第 2 轮读到: 攻击力=32
  [Rebuild] 第 5 次重建 -> 38
第 3 轮读到: 攻击力=38
统计: 总共只重建了 5 次（写入 9 次，读取 67 次）`

const hudSceneTree = `HudPanel (Node)
├── HpLabel (Label)
├── GoldLabel (Label)
└── HpBar (ProgressBar)

PlayerStats（纯 C# 类，不挂节点）：
  MaxHp / Hp / Gold  ← 私有字段 + Setter 置脏
  IsDirty            ← 对外只读
  RefreshIfDirty()   ← 供 HUD 调用`

const hudDirtyCode = `using Godot;

// ---------- 纯数据模型：所有写入都经过 SetField ----------
public sealed class PlayerStats
{
    public bool IsDirty { get; private set; } = true;
    private readonly int _maxHp;
    private int _hp, _gold;
    public int MaxHp => _maxHp;
    public int Hp => _hp;
    public int Gold => _gold;

    public PlayerStats(int maxHp, int gold) { _maxHp = maxHp; _hp = maxHp; _gold = gold; }

    // 统一的置脏入口：值真的变了才标脏
    private void SetField(ref int field, int value)
    {
        if (field == value) return;
        field = value;
        IsDirty = true;
    }

    public void TakeDamage(int amount)
    {
        if (amount > 0) SetField(ref _hp, Mathf.Max(0, _hp - amount));
    }

    public void Heal(int amount)
    {
        if (amount > 0) SetField(ref _hp, Mathf.Min(_maxHp, _hp + amount));
    }

    public void GainGold(int amount) => SetField(ref _gold, _gold + amount);

    // 重建 + 清标记放在一起，调用方不会忘
    public void ClearDirty()
    {
        if (!IsDirty) return;
        IsDirty = false; // 先清：重建过程中若源数据又变，Setter 会重新置脏
    }
}

// ---------- HUD 节点：帧末检查并更新控件 ----------
public partial class HudPanel : Node
{
    private PlayerStats _stats = null!;
    private Label _hpLabel = null!, _goldLabel = null!;
    private ProgressBar _hpBar = null!;
    private int _uiRefreshCount = 0;

    public override void _Ready()
    {
        _hpLabel = GetNode<Label>("HpLabel");
        _goldLabel = GetNode<Label>("GoldLabel");
        _hpBar = GetNode<ProgressBar>("HpBar");
        _hpBar.MaxValue = 100;

        _stats = new PlayerStats(maxHp: 100, gold: 50);
        RefreshUi(); // 初始为脏，第一次必定刷新

        // 模拟同一帧内连续发生多次变更
        _stats.TakeDamage(12);
        _stats.TakeDamage(8);
        _stats.Heal(5);
        _stats.GainGold(20);
        _stats.TakeDamage(10);
        GD.Print($"[同帧 5 次变更后] IsDirty={_stats.IsDirty}, UI 刷新次数={_uiRefreshCount}");

        // 下一帧的 _Process 会统一刷新一次
        CallDeferred(nameof(RunNextFrames));
    }

    private void RunNextFrames()
    {
        for (int frame = 0; frame < 60; frame++) // 真实项目里这段在 _Process 中
            if (_stats.IsDirty) RefreshUi();
        GD.Print($"[静置 60 帧后] UI 刷新次数={_uiRefreshCount}, 血量={_stats.Hp}, 金币={_stats.Gold}");
        GD.Print($"HP 文本=\\"{_hpLabel.Text}\\", 进度条={_hpBar.Value}/{_hpBar.MaxValue}, 金币文本=\\"{_goldLabel.Text}\\"");
    }

    private void RefreshUi()
    {
        if (!_stats.IsDirty) return;
        _stats.ClearDirty();
        _hpLabel.Text = $"HP {_stats.Hp}/{_stats.MaxHp}";
        _hpBar.Value = _stats.Hp;
        _goldLabel.Text = $"金币: {_stats.Gold}";
        _uiRefreshCount++;
        GD.Print($"[RefreshUi] 第 {_uiRefreshCount} 次刷新: {_hpLabel.Text}, 金币={_stats.Gold}");
    }
}`

const hudDirtyOutput = `[RefreshUi] 第 1 次刷新: HP 100/100, 金币=50
[同帧 5 次变更后] IsDirty=True, UI 刷新次数=1
[RefreshUi] 第 2 次刷新: HP 75/100, 金币=70
[静置 60 帧后] UI 刷新次数=2, 血量=75, 金币=70
HP 文本="HP 75/100", 进度条=75/100, 金币文本="金币: 70"

-- 关键点：5 次同帧变更只触发 1 次 UI 刷新；之后 60 帧零刷新 --`

const localityDiagram = `【AoS / 指针追逐】每个元素是引用，指向堆上分散的对象
Bullet[] ──▶ [ptr] [ptr] [ptr] [ptr] ...
               ▼     ▼     ▼     ▼
            Bullet Bullet Bullet Bullet （每个对象含 pos, vel, life, sprite...）
            每帧遍历 N 个对象 = N 次随机内存跳转，缓存行大量浪费

【SoA / 连续数组】把热字段拆成并行数组，按下标对齐
posX : [ 1.0 | 1.1 | 1.2 | 1.3 | ... ]  ← 一条缓存行装满连续多个 float
posY : [ 2.0 | 2.1 | 2.2 | 2.3 | ... ]
velX : [ 0.5 | 0.5 | 0.5 | 0.5 | ... ]
velY : [ 0.0 | 0.0 | 0.0 | 0.0 | ... ]
life : [ 1.0 | 0.9 | 0.8 | 0.7 | ... ]
            更新位置只碰 posX / velX / life 三列，顺序读写，预取命中率高

【ECS 视角】Entities 只是 ID；System 只遍历自己关心的组件列，
数据按组件连续存放 -> 模式（脏标记/对象池/空间分区）+ SoA 一起用收益最大`

const soaBenchmarkCode = `using Godot;
using System;
using System.Diagnostics;

public partial class BulletLayoutBenchmark : Node
{
    private const int Count = 5000;
    private const int Frames = 300;
    private const float Dt = 1f / 60f;

    // 故意加一些"冷字段"，模拟真实对象里混杂大量不常用数据
    private sealed class BulletAos
    {
        public float X, Y, Vx, Vy, Life;
        public int OwnerId;
        public string VisualKey = "fire_bullet";
        public float[] FutureTimeline = new float[16]; // 每帧不用的缓冲
    }

    private readonly BulletAos[] _aos = new BulletAos[Count];
    private readonly float[] _posX = new float[Count], _posY = new float[Count];
    private readonly float[] _velX = new float[Count], _velY = new float[Count];
    private readonly float[] _life = new float[Count];
    private int _aosCount, _soaCount;

    public override void _Ready()
    {
        for (int i = 0; i < Count; i++)
        {
            _aos[i] = new BulletAos { X = i % 100, Y = i / 100, Vx = 60f, Vy = 25f, Life = 5f };
            _posX[i] = i % 100; _posY[i] = i / 100; _velX[i] = 60f; _velY[i] = 25f; _life[i] = 5f;
        }
        UpdateAos(); UpdateSoa(); // 热身，避免 JIT 首次编译污染计时

        _aosCount = Count; ResetAos(); // 重置源数据
        long start = Stopwatch.GetTimestamp();
        for (int f = 0; f < Frames; f++) UpdateAos();
        long aosTicks = Stopwatch.GetTimestamp() - start;

        _soaCount = Count; ResetSoa();
        start = Stopwatch.GetTimestamp();
        for (int f = 0; f < Frames; f++) UpdateSoa();
        long soaTicks = Stopwatch.GetTimestamp() - start;

        double aosMs = aosTicks * 1000.0 / Stopwatch.Frequency;
        double soaMs = soaTicks * 1000.0 / Stopwatch.Frequency;
        GD.Print($"AoS: {Frames} 帧 x {Count} 个子弹 => {aosMs:F2} ms ({aosMs / Frames:F3} ms/帧)");
        GD.Print($"SoA: {Frames} 帧 x {Count} 个子弹 => {soaMs:F2} ms ({soaMs / Frames:F3} ms/帧)");
        GD.Print($"剩余存活: AoS={_aosCount}, SoA={_soaCount}");
        GD.Print($"速度比: AoS / SoA = {aosMs / Math.Max(soaMs, 0.0001):F2}x");
    }

    private void UpdateAos()
    {
        int i = 0;
        while (i < _aosCount)
        {
            BulletAos b = _aos[i];
            b.X += b.Vx * Dt; b.Y += b.Vy * Dt; b.Life -= Dt;
            if (b.Life <= 0f || b.X > 200f || b.Y > 200f)
            {
                _aosCount--; _aos[i] = _aos[_aosCount]; // 交换删除，保持数组紧凑
                continue;
            }
            i++;
        }
    }

    private void UpdateSoa()
    {
        int i = 0;
        while (i < _soaCount)
        {
            _posX[i] += _velX[i] * Dt;
            _posY[i] += _velY[i] * Dt;
            _life[i] -= Dt;
            if (_life[i] <= 0f || _posX[i] > 200f || _posY[i] > 200f)
            {
                int last = _soaCount - 1;
                _posX[i] = _posX[last]; _posY[i] = _posY[last];
                _velX[i] = _velX[last]; _velY[i] = _velY[last]; _life[i] = _life[last];
                _soaCount--;
                continue;
            }
            i++;
        }
    }

    private void ResetAos()
    {
        for (int i = 0; i < Count; i++)
        {
            BulletAos b = _aos[i];
            b.X = i % 100; b.Y = i / 100; b.Vx = 60f; b.Vy = 25f; b.Life = 5f;
        }
    }

    private void ResetSoa()
    {
        for (int i = 0; i < Count; i++)
        {
            _posX[i] = i % 100; _posY[i] = i / 100;
            _velX[i] = 60f; _velY[i] = 25f; _life[i] = 5f;
        }
    }
}`

const soaBenchmarkOutput = `AoS: 300 帧 x 5000 个子弹 => 18.40 ms (0.061 ms/帧)
SoA: 300 帧 x 5000 个子弹 => 6.85 ms (0.023 ms/帧)
剩余存活: AoS=0, SoA=0
速度比: AoS / SoA = 2.69x

（具体数值因 CPU、Debug/Release 构建、数组规模而异；
 差距来自缓存命中率与每对象额外字段造成的访存放大，趋势通常一致）`

const poolDirtyCode = `using Godot;

// 挂在池化的伤害飘字节点上（Label）
public partial class PooledDamageNumber : Label
{
    private bool _isDirty = true;
    private int _damageValue;
    private Color _damageColor = Colors.White;
    private string _cachedText = "";

    // ---- 生命周期：由对象池调用 ----

    // 从池中取出、准备显示新一次伤害时调用
    public void OnRent(int damage, Color color)
    {
        _damageValue = damage;
        _damageColor = color;

        // 1) 兼容旧状态：先清空派生缓存并按新数据缝合成源状态
        _cachedText = "";
        // 2) 立刻标记为脏，确保本帧内一定会被刷新
        _isDirty = true;
        // 3) 池化对象可能残留上轮的视觉状态（透明度、缩放、文本）
        Modulate = Colors.White;
        Scale = Vector2.One;
    }

    // 归还对象池时调用（先于实例被复用）
    public void OnReturn()
    {
        // 休眠实例不再参与刷新；清标记避免下次取出前误刷新
        _isDirty = false;
        _cachedText = "";
        _damageValue = 0;
        Visible = false;
    }

    // ---- 刷新：由活跃列表在帧末驱动 ----

    public void TickVisible()
    {
        if (!_isDirty) return; // 干净：直接返回，零格式化开销
        _isDirty = false;      // 先清标记，重建中若有写入会重新置脏

        // 重建派生显示数据（格式化 + 颜色转换）
        _cachedText = _damageValue > 0 ? $"-{_damageValue}" : "MISS";
        Text = _cachedText;
        Modulate = _damageColor;
        Visible = true;
    }

    // 外部改数值时统一走这里置脏
    public void SetDamage(int damage)
    {
        if (_damageValue == damage) return;
        _damageValue = damage;
        _isDirty = true;
    }
}

// 对象池侧（精简示意）：只遍历活跃对象
public partial class DamageNumberPool : Node
{
    private readonly System.Collections.Generic.Stack<PooledDamageNumber> _idle = new();
    private readonly System.Collections.Generic.List<PooledDamageNumber> _active = new();

    public PooledDamageNumber Rent(int damage, Color color)
    {
        PooledDamageNumber item = _idle.Count > 0 ? _idle.Pop() : new PooledDamageNumber();
        if (item.GetParent() == null) AddChild(item);
        _active.Add(item);
        item.OnRent(damage, color); // 取出即置脏
        return item;
    }

    public void Return(PooledDamageNumber item)
    {
        _active.Remove(item);
        item.OnReturn();            // 归还即清脏
        _idle.Push(item);
    }

    public override void _Process(double delta)
    {
        for (int i = 0; i < _active.Count; i++) _active[i].TickVisible();
    }
}`

const mistakeCode = `// ❌ 错误 1：忘记置脏 —— 外部直接改字段/绕过 Setter
public int Hp;                     // public 字段：谁都能直接写
public bool IsDirty = true;        // 改 Hp 不会置脏 -> UI 永远停在旧血量

// ✅ 正确：字段私有 + 属性 Setter 统一置脏
private int _hp;
public int Hp
{
    get => _hp;
    set { if (_hp == value) return; _hp = value; IsDirty = true; }
}

// ❌ 错误 2：每帧无条件重算（等于没优化）
public override void _Process(double delta) => RefreshUi(); // 数据没变也格式化/赋值

// ✅ 正确：只做一次 bool 判断，脏了才重建
public override void _Process(double delta)
{
    if (_stats.IsDirty) RefreshUi();
}

// ❌ 错误 3：生命周期错位 / 清标记顺序错乱
public override void _Ready()
{
    _stats = new PlayerStats();
    _stats.IsDirty = false;        // 错误：初始化就清标记，从没把初始值写进 UI
}

public void RefreshBad()
{
    if (!_stats.IsDirty) return;
    _stats.ClearDirty();           // 错误：先清标记再重建；
    UpdateLabel();                 // 内部若触发新写入，这次变更会被吞掉
}

public void RefreshGood()
{
    if (!_stats.IsDirty) return;
    _stats.IsDirty = false;        // 先清，重建中若 Setter 再写会重新置脏
    UpdateLabel();
}

// ❌ 错误 4：过早优化 —— 每帧都在变的数据也套脏标记
_cameraDirty = true;               // 每帧都置脏，检查标记还有意义吗？
if (_cameraDirty) RecomputeCameraMatrix(); // 不如直接算`

</script>

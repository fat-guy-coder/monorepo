<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">享元模式 Flyweight</h1>
          <p class="text-sm text-slate-500 mt-1">对象太多装不下？把「共享的内在状态」抽出来复用，外部状态交给客户端保存</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-cyan-700 bg-cyan-50 px-3 py-1 rounded-full border border-cyan-200">结构型模式</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题：一千棵树，为什么内存炸了？
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>享元模式（Flyweight）</strong>是一种结构型设计模式，它用<strong>共享</strong>来避免在大量相似对象上重复存储相同的数据。
          核心做法只有两步：把对象的状态拆成<strong>内在状态（Intrinsic State）</strong>和<strong>外部状态（Extrinsic State）</strong>；
          只把可以共享、创建后不再变化的内在状态保存在享元对象里，由工厂缓存复用；而每份数据独有的外部状态由客户端保存，在调用时作为参数传入。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          它解决的是<strong>「对象数量巨大 + 对象之间大量数据重复」导致的内存问题</strong>。假设森林里有 1000 棵树，
          每棵树都各自保存一份 96KB 的贴图/类型数据，那就是约 <strong>93.75MB</strong>；但森林里可能只有 4 种树（松树、橡树、棕榈、竹子）。
          用享元模式后，4 种树类型只创建 4 个共享实例（约 384KB），每棵树只额外存坐标、血量等轻量外部状态（约 62.5KB），
          总内存降到 <strong>约 0.44MB</strong>，节省超过 99%。代价是：每次操作要从工厂按 key 查一次，调用时多传几个参数，代码结构也更复杂一点。
        </p>

        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧊 享元模式：共享不变的部分，外置变化的部分" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例（树）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">存放位置</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">内在状态 Intrinsic</td>
                <td class="px-4 py-2 border border-slate-200">可共享、与实例位置无关、创建后<strong>不可变</strong></td>
                <td class="px-4 py-2 border border-slate-200">树种名称、贴图、颜色、碰撞半径、最大血量上限</td>
                <td class="px-4 py-2 border border-slate-200">享元对象内部，由 <strong>FlyweightFactory</strong> 缓存，全程序一份</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">外部状态 Extrinsic</td>
                <td class="px-4 py-2 border border-slate-200">每个实例独有、随场景/时间变化</td>
                <td class="px-4 py-2 border border-slate-200">坐标 (x, y)、当前血量、缩放、朝向、所属玩家</td>
                <td class="px-4 py-2 border border-slate-200">Context（树实例）或客户端持有，调用享元方法时传入</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4 text-sm text-slate-600 leading-relaxed">
          <strong>算一笔账：</strong>N 个对象、K 种共享类型、每份类型数据 S 字节、每个实例外部状态 E 字节。<br/>
          不用享元：内存 ≈ <code class="bg-slate-200 px-1 rounded text-xs font-mono">N × S</code>；
          使用享元：内存 ≈ <code class="bg-slate-200 px-1 rounded text-xs font-mono">K × S + N × E</code>。
          当 <code class="bg-slate-200 px-1 rounded text-xs font-mono">N ≫ K</code> 且 <code class="bg-slate-200 px-1 rounded text-xs font-mono">S ≫ E</code> 时收益巨大；
          反之（每个对象都独一无二，或 S 本来就和 E 差不多大），享元只会增加查找和拆分成本。
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            浏览器渲染一个 10000 行的列表时，并不是为每行创建独立的样式和图标数据：图标的 SVG 路径、CSS 类定义、字体字形都只加载一份，
            每行只保存「用哪个图标 + 位置 + 文本」这些外部状态。<code class="bg-purple-100 px-1 rounded text-xs font-mono">Intl.DateTimeFormat</code> 也是典型的共享重对象——
            构造一个实例很贵，按 locale/options 缓存后反复使用；React/Vue 中重复创建完全相同的传入对象（如每行一个相同的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">style</code> 对象或配置对象），
            本质也是在浪费本可以共享的内在数据。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql</code> 连接池、<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 临时对象池、字符串驻留（相同 key 在内存中只存一份）、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">reflect.Type</code>（每种类型只创建一份描述对象）都体现「复用/共享」思想。
            但要注意区分：<strong>享元</strong>共享的是<strong>不可变内在状态</strong>，同一时刻可被多个调用方同时读取；
            <strong>对象池/连接池</strong>共享的是<strong>可复用的可变实例</strong>，取出来后独占使用、用完归还。两者目标不同，实现时别混为一谈。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            连锁咖啡店的配方与杯型设计是<strong>共享的</strong>：浓缩配方、杯套印刷、菜单样式，所有门店通用，不会每卖一杯就重新设计一次（内在状态）。
            而每一杯的<strong>外部状态</strong>都不同：哪家门店、第几号订单、冰的还是热的、有没有加糖——这些记在小票上，随每杯单独存在，制作时把「共享配方 + 本杯参数」交给店员即可。
            如果每种组合都单独存一份「配方 + 门店 + 订单号」，总部手册会厚得离谱——这正是不用享元时的内存爆炸。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：享元不是「看到重复对象就上」</strong><br/>
            工厂缓存 + 状态拆分 + 调用时传参都会增加复杂度，还会引入「共享对象被误改」的风险。
            只有同时满足<strong>对象数量很大</strong>、<strong>大量状态可共享且不变</strong>、<strong>内存确实是瓶颈（或有明确上限）</strong>时才值得使用。
            如果只有几十个对象，或者每个对象的数据几乎都不同，直接创建普通对象更清晰、更快。
            在浏览器里还要看 DevTools 的 Memory 面板 / 堆快照；在 Go 里看 heap profile；在 Godot 里看 Monitor 的 Object/Orphan Nodes 与内存占用，用数据说话。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>一句话记住享元模式：<strong>把「大家一样的」抽出来只存一份并共享，把「每个不一样的」外置成参数由客户端持有。</strong>
            享元工厂不是单例——它会创建<strong>多个</strong>享元（按类型 key 区分），只是相同 key 永远返回同一个实例。
            区分「享元」「对象池」「缓存」时，问一句：共享的是<strong>只读的内在数据</strong>，还是<strong>独占借还的对象</strong>，还是<strong>计算结果</strong>？</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：Flyweight / Factory / Context
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          享元模式有四个参与者：<strong>Flyweight（抽象享元）</strong>声明接收外部状态的操作接口；
          <strong>ConcreteFlyweight（具体享元）</strong>保存不可变的内在状态；
          <strong>FlyweightFactory（享元工厂）</strong>按 key 管理并复用享元，不存在时才创建；
          <strong>Context / Client</strong>持有外部状态，并在调用享元方法时把它传进去。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🧊 Flyweight（抽象享元）</p>
            <p class="text-xs text-cyan-700 leading-relaxed">定义享元对外的方法，典型签名会把外部状态作为参数：<code class="bg-cyan-100 px-1 rounded font-mono">render(x, y, hp)</code> / <code class="bg-cyan-100 px-1 rounded font-mono">draw(row, col, style)</code>。
              接口里<strong>不应该出现 setter</strong> 去修改内在状态。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🌲 ConcreteFlyweight（具体享元）</p>
            <p class="text-xs text-emerald-700 leading-relaxed">实际共享的对象，字段全部 <code class="bg-emerald-100 px-1 rounded font-mono">readonly</code>：树类型名、贴图、颜色、字形位图等。
              能被复用是它存在的全部意义。</p>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">🏭 FlyweightFactory（享元工厂）</p>
            <p class="text-xs text-violet-700 leading-relaxed">内部是 <code class="bg-violet-100 px-1 rounded font-mono">Map&lt;key, Flyweight&gt;</code>：命中直接返回，未命中创建并缓存。
              负责保证「相同内在状态 → 同一个实例」，同时提供命中/缓存数量等指标与清理策略。</p>
          </div>
          <div class="bg-orange-50 border border-orange-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-orange-800 mb-1">📍 Context（外部状态 / 客户端）</p>
            <p class="text-xs text-orange-700 leading-relaxed">每份实例独有的数据（坐标、血量、字号、颜色、位置）和「指向共享享元的引用」。
              它才是数量很多的那个轻量对象；重的数据都在共享的享元里。</p>
          </div>
        </div>

        <!-- 静态结构图 -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 mb-4">
          <p class="text-xs font-semibold text-slate-500 mb-3">🧬 结构示意：N 个轻量 Context → 少量共享享元</p>
          <div class="flex flex-col md:flex-row items-stretch justify-center gap-4">
            <div class="flex-1 bg-orange-50 border-2 border-orange-300 rounded-xl p-3">
              <p class="text-xs font-semibold text-orange-800 mb-2 text-center">Context（数量 N，很多）</p>
              <div class="space-y-2 text-[11px] font-mono text-orange-700">
                <div class="bg-white rounded-lg border border-orange-200 px-2 py-1">树 A · (120, 240) · hp 100 ──┐</div>
                <div class="bg-white rounded-lg border border-orange-200 px-2 py-1">树 B · (340, 180) · hp 80 &nbsp;──┤</div>
                <div class="bg-white rounded-lg border border-orange-200 px-2 py-1">树 C · (60, 90) &nbsp;· hp 120 ──┤</div>
                <div class="text-center text-orange-500">… 还有 997 棵</div>
              </div>
            </div>
            <div class="flex items-center justify-center text-slate-400 text-xs">
              <div class="text-center">
                <div class="text-2xl leading-none">→</div>
                <div class="mt-1">引用同一个</div>
                <div>享元实例</div>
              </div>
            </div>
            <div class="flex-1 bg-emerald-50 border-2 border-emerald-400 rounded-xl p-3">
              <p class="text-xs font-semibold text-emerald-800 mb-2 text-center">FlyweightFactory（key → 享元）</p>
              <div class="space-y-2 text-[11px] font-mono">
                <div class="bg-emerald-500 text-white rounded-lg px-2 py-1.5">🌲 TreeType("松树|深绿|pine.png")</div>
                <div class="bg-white border border-emerald-300 text-emerald-700 rounded-lg px-2 py-1.5">🌳 TreeType("橡树|绿色|oak.png")</div>
                <div class="bg-white border border-emerald-300 text-emerald-700 rounded-lg px-2 py-1.5">🌴 TreeType("棕榈|黄绿|palm.png")</div>
                <div class="bg-white border border-emerald-300 text-emerald-700 rounded-lg px-2 py-1.5">🎋 TreeType("竹子|青绿|bamboo.png")</div>
              </div>
              <p class="text-[11px] text-emerald-600 mt-2 text-center">只创建 4 份 · 每份含只读贴图/颜色等内在状态</p>
            </div>
          </div>
        </div>

        <table class="w-full text-sm border-collapse mb-4">
          <thead>
            <tr class="bg-slate-100 text-left">
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
              <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键约束</th>
            </tr>
          </thead>
          <tbody class="text-slate-600">
            <tr>
              <td class="px-4 py-2 border border-slate-200 font-semibold">Flyweight</td>
              <td class="px-4 py-2 border border-slate-200">接收外部状态并完成操作</td>
              <td class="px-4 py-2 border border-slate-200">方法参数承载外部状态，不存修改</td>
            </tr>
            <tr>
              <td class="px-4 py-2 border border-slate-200 font-semibold">ConcreteFlyweight</td>
              <td class="px-4 py-2 border border-slate-200">保存可共享的内在状态</td>
              <td class="px-4 py-2 border border-slate-200">字段只读；不持有任何 Context 专属数据</td>
            </tr>
            <tr>
              <td class="px-4 py-2 border border-slate-200 font-semibold">FlyweightFactory</td>
              <td class="px-4 py-2 border border-slate-200">按 key 查找、创建、缓存享元</td>
              <td class="px-4 py-2 border border-slate-200">key 必须无歧义；缓存边界与清理策略要明确</td>
            </tr>
            <tr>
              <td class="px-4 py-2 border border-slate-200 font-semibold">Context / Client</td>
              <td class="px-4 py-2 border border-slate-200">保存每实例外部状态，调用时传入享元</td>
              <td class="px-4 py-2 border border-slate-200">Context 要足够轻，否则省不下内存</td>
            </tr>
          </tbody>
        </table>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 注意：内在状态必须真正不可变，key 必须真正唯一</strong><br/>
              ① 如果代码里对享元字段写了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">type.color = 'red'</code>，所有引用它的树会一起变色——而且问题很难排查。
              用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">readonly</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Object.freeze</code> 保护；确需变化就把它放进外部状态。<br/>
              ② 用字符串拼接做 key（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">name + '|' + color</code>）时，只要字段值里可能出现分隔符，就可能把两种不同类型拼成同一个 key。
              稳妥做法是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">JSON.stringify([name, color, texture])</code> 或用嵌套 Map / 定长元组作为 key。
            </p>
          </div>
          <div class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
            <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：工厂的生命周期要管起来</strong><br/>
              享元工厂的缓存通常长期存在，但若 key 来自用户输入（如动态上传的图标、临时生成的样式），无上限的 Map 会变成内存泄漏。
              可以：① 用 LRU 限制容量；② 图标/字体等天然有界的类型集合保持常驻；③ 前端以 DOM 节点/对象为 key 时用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">WeakMap</code> 自动回收；
              ④ 提供 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">stats()</code>（命中次数、缓存条目数）便于在开发面板里观测。
            </p>
          </div>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>享元模式不要求「所有状态都非黑即白」。实际项目里常常是「部分共享」：
            比如子弹的贴图、音效、伤害类型共享，而位置/速度/生命周期每颗独立；表格的单元格样式共享，而值每格独立。
            只要把<strong>占内存的大头</strong>（贴图、长字符串、大数组）变成共享内在状态，把<strong>小而会变</strong>的字段外置，就已经拿到了收益。</p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏开发 / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          判断是否该用享元，先量化三件事：<strong>对象数量 N 有多大？</strong>、<strong>每个对象有多少可共享的只读数据 S？</strong>、
          <strong>每个实例独有的状态 E 有多小？</strong>当 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">N × S</code> 带来真实的内存压力，且拆分后外部状态不会让 Context 本身变得臃肿时，
          收益才成立。下面按领域展开，并给出「何时用 / 何时别用 / 常见误用」对照表。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">领域</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">前端</td>
                <td class="px-4 py-2 border border-slate-200">虚拟列表大量行、重复图标/emoji、颜色/格式化器缓存、重复样式对象、地图点位</td>
                <td class="px-4 py-2 border border-slate-200">上万行同构数据、同一图标/列配置被多行引用、重对象（Intl/Canvas/解析结果）被反复创建</td>
                <td class="px-4 py-2 border border-slate-200">行数少、每行内容高度不同（真正独特）、内存不是瓶颈；或 DOM 节点本身只能用复用池而非享元</td>
                <td class="px-4 py-2 border border-slate-200">把可变对象（如每行独立的状态）塞进共享缓存；缓存无限增长；在渲染热路径里反复查缓存却没做引用稳定</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-teal-700">后端·Go</td>
                <td class="px-4 py-2 border border-slate-200">DB 连接池、<code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.Pool</code> 缓冲复用、字符串驻留、只读配置/字典共享、<code class="bg-slate-100 px-1 rounded text-xs font-mono">reflect.Type</code></td>
                <td class="px-4 py-2 border border-slate-200">高并发下反复分配相同大对象、字典/枚举值高度重复、连接建立昂贵</td>
                <td class="px-4 py-2 border border-slate-200">共享对象携带可变状态（并发写会竞态）、对象生命周期短到 GC 足以处理、请求间隔离要求高</td>
                <td class="px-4 py-2 border border-slate-200">把连接池当享元共享连接本身（同一连接不能并发用）；<code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.Pool</code> 里放未重置的脏数据；用全局 map 缓存无界字符串</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">游戏 Godot+C#</td>
                <td class="px-4 py-2 border border-slate-200">成片树木/子弹/粒子共享贴图与类型数据、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource</code> 共享、<code class="bg-slate-100 px-1 rounded text-xs font-mono">MultiMesh</code> 批量绘制、图块地图数据</td>
                <td class="px-4 py-2 border border-slate-200">同屏成百上千个同类实体、贴图/材质占大头、类型数量远小于实例数量</td>
                <td class="px-4 py-2 border border-slate-200">实体数量少、每只怪都有独特的贴图/动画资源、逻辑状态本身就很重</td>
                <td class="px-4 py-2 border border-slate-200">把血量/位置写进共享 Resource 导致「改一只全变」；忘记 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Duplicate()</code> 的用途；用节点数硬扛上万粒子而不是 MultiMesh</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">日常工程</td>
                <td class="px-4 py-2 border border-slate-200">文本编辑器字形/格式、棋盘棋子、森林/地图瓦片、文档样式表、图标库</td>
                <td class="px-4 py-2 border border-slate-200">同一字符/图标/样式被反复使用成千上万次，且其位图/描述数据较大</td>
                <td class="px-4 py-2 border border-slate-200">不同字符/图标占比高、每个实例属性都不同、系统已有成熟字形/图标缓存</td>
                <td class="px-4 py-2 border border-slate-200">把样式（字号/颜色）当成字形的一部分，导致每种样式都重新缓存字形；重复造轮子忽略系统缓存</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-purple-50 border border-purple-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-purple-800 mb-1">🔗 前端里的享元</p>
            <ul class="text-xs text-purple-700 leading-relaxed space-y-1">
              <li>▸ <strong>虚拟列表</strong>：行数据只存「值 + 对共享列/图标/样式的引用」，不重复塞入整份配置</li>
              <li>▸ <strong>图标缓存</strong>：同一 <code class="bg-purple-100 px-1 rounded font-mono">name</code> 只加载一次 SVG 路径，多行共享</li>
              <li>▸ <strong>颜色/样式对象缓存</strong>：避免重复创建相同的 <code class="bg-purple-100 px-1 rounded font-mono">{ color, bg }</code> 对象</li>
              <li>▸ <strong>Intl / 日期格式化器</strong>：按 locale 缓存，避免每格 new 一次</li>
              <li>▸ <strong>DOM/Canvas 复用</strong>：注意 DOM 节点是可变对象，适合用「复用池」而非享元共享</li>
            </ul>
          </div>
          <div class="bg-teal-50 border border-teal-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-teal-800 mb-1">⚙️ 后端·Go 里的享元</p>
            <ul class="text-xs text-teal-700 leading-relaxed space-y-1">
              <li>▸ <strong>连接池</strong>（<code class="bg-teal-100 px-1 rounded font-mono">database/sql</code>）：复用昂贵的连接，但每次独占借出</li>
              <li>▸ <strong><code class="bg-teal-100 px-1 rounded font-mono">sync.Pool</code></strong>：复用大 buffer / 临时对象；GC 可能清空，适合可重建对象</li>
              <li>▸ <strong>字符串驻留</strong>：重复的枚举/字典字符串只保留一份（注意无界风险）</li>
              <li>▸ <strong>只读字典/配置快照</strong>：进程启动时加载一份，请求间共享读取</li>
              <li>▸ <strong>反射类型信息</strong>：<code class="bg-teal-100 px-1 rounded font-mono">reflect.Type</code> 由运行时缓存共享</li>
            </ul>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🎮 游戏里的享元</p>
            <ul class="text-xs text-emerald-700 leading-relaxed space-y-1">
              <li>▸ <strong>树木/敌人类型</strong>：同种树共享 <code class="bg-emerald-100 px-1 rounded font-mono">TreeType</code>，实例只存 Transform 和血量</li>
              <li>▸ <strong>子弹/粒子</strong>：弹种数据（贴图、速度、伤害）共享；高数量用 MultiMesh</li>
              <li>▸ <strong>Godot Resource</strong>：<code class="bg-emerald-100 px-1 rounded font-mono">Texture2D</code> / 自定义 <code class="bg-emerald-100 px-1 rounded font-mono">Resource</code> 被多个节点引用时天然共享同一份</li>
              <li>▸ <strong>瓦片地图</strong>：图块类型数据共享，地图格子只存 index + 坐标</li>
              <li>▸ <strong>动画/骨骼数据</strong>：同种怪物共享动画资源，独立播放位置</li>
            </ul>
          </div>
          <div class="bg-orange-50 border border-orange-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-orange-800 mb-1">🌍 日常工程里的享元</p>
            <ul class="text-xs text-orange-700 leading-relaxed space-y-1">
              <li>▸ <strong>文本编辑器</strong>：字符字形共享，字号/颜色/位置是外部状态</li>
              <li>▸ <strong>棋盘游戏</strong>：棋子类型（外观/走法）共享，每个棋子存坐标与归属</li>
              <li>▸ <strong>地图/图标库</strong>：同一图标资源多次引用</li>
              <li>▸ <strong>打印/报表</strong>：样式与字体对象共享，每个单元格只存值</li>
              <li>▸ <strong>游戏「森林」</strong>：经典示例——几千棵树，几种 TreeType</li>
            </ul>
          </div>
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">容易混淆的模式/技术对比</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式 / 技术</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心意图</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象状态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">与本篇的边界</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">享元 Flyweight</td>
                <td class="px-4 py-2 border border-slate-200">共享只读内在状态，减少大量相似对象的<strong>内存</strong></td>
                <td class="px-4 py-2 border border-slate-200">内在状态只读共享 + 外部状态每实例独立</td>
                <td class="px-4 py-2 border border-slate-200">—（本篇）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-blue-700">组合 Composite</td>
                <td class="px-4 py-2 border border-slate-200">把部分-整体组织成树，统一操作叶子与容器</td>
                <td class="px-4 py-2 border border-slate-200">容器递归持有子 Component</td>
                <td class="px-4 py-2 border border-slate-200">组合解决<strong>层次结构</strong>，享元解决<strong>对象数量</strong>。可以结合：树的叶子共享享元类型数据，但树的结构本身不是享元</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">装饰者 Decorator</td>
                <td class="px-4 py-2 border border-slate-200">动态给对象叠加职责，不改变原类</td>
                <td class="px-4 py-2 border border-slate-200">包装器持有被包装对象，逐层增强行为</td>
                <td class="px-4 py-2 border border-slate-200">装饰者改变<strong>行为/职责</strong>，享元改变<strong>内存占用</strong>；装饰链通常每个实例有独立包装层，不追求跨实例共享</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单例 Singleton</td>
                <td class="px-4 py-2 border border-slate-200">保证一个类全进程只有一个实例</td>
                <td class="px-4 py-2 border border-slate-200">一个全局唯一的可变/不可变对象</td>
                <td class="px-4 py-2 border border-slate-200">享元工厂会产生<strong>多个</strong>享元（每种类型一个），只是相同 key 返回同一个；享元也常由工厂/容器管理而不是全局静态变量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">对象池 / 连接池</td>
                <td class="px-4 py-2 border border-slate-200">复用创建/销毁昂贵的可变对象，降低分配与建立连接的<strong>时间成本</strong></td>
                <td class="px-4 py-2 border border-slate-200">对象可变，取出期间<strong>独占</strong>，用完归还并重置</td>
                <td class="px-4 py-2 border border-slate-200">享元：多个调用方<strong>同时共享</strong>只读内在状态；对象池：同一时间只有一个借用方使用可变对象。目标（内存 vs 分配/连接成本）和并发模型都不同</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">普通缓存（Memoization）</td>
                <td class="px-4 py-2 border border-slate-200">缓存函数计算结果避免重复计算</td>
                <td class="px-4 py-2 border border-slate-200">key → 计算结果/资源</td>
                <td class="px-4 py-2 border border-slate-200">技术上共享的是「对象/结果」，但缓存关注加速重复调用；享元强调把对象拆成内在/外部状态以压缩<strong>对象内存</strong>。实现上常互相借用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>享元和组合模式在游戏里是黄金搭档：
            <strong>组合模式</strong>负责「场景/技能/UI 的树形组织与统一操作」，<strong>享元模式</strong>负责「让树里成千上万个同类型叶子只占一份重数据」。
            例如一棵技能树里 200 个技能节点共享 5 种 <code class="bg-blue-100 px-1 rounded text-xs font-mono">SkillIcon</code> / 动画资源；
            一片森林由场景树组织，每棵树共享 <code class="bg-blue-100 px-1 rounded text-xs font-mono">TreeType</code>。先把结构用组合模式理清，再对「数量爆炸的重对象」局部应用享元，别反过来用享元去做树的层级。</p>
        </aside>
      </section>

      <!-- 4. 动画演示一：内存对比 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：渲染 1000 棵树——未用享元 vs 使用享元
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          选择模式后点击「渲染 1000 棵树」：<strong>未用享元</strong>时，每棵树都会独立创建一份 96KB 的类型/贴图数据，内存条迅速冲到 93.75MB，右侧对象墙全部变红；
          <strong>使用享元</strong>时，工厂只创建 4 个共享的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType</code>（384KB），
          其余 1000 个只是轻量的外部状态记录（每个约 64B），内存条几乎不动，对象墙只出现 4 种颜色循环。注意观察「TreeType 实例数」与「内存」两个指标的差距。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3">
          <div class="inline-flex rounded-xl bg-slate-100 p-1">
            <button @click="setFwMode('naive')"
              :class="fwMode === 'naive' ? 'bg-white text-red-600 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
              class="px-3 py-1.5 rounded-lg text-xs font-semibold active:scale-95 transition-all duration-150">
              ❌ 未用享元
            </button>
            <button @click="setFwMode('flyweight')"
              :class="fwMode === 'flyweight' ? 'bg-white text-emerald-600 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
              class="px-3 py-1.5 rounded-lg text-xs font-semibold active:scale-95 transition-all duration-150">
              ✅ 使用享元
            </button>
          </div>
          <button @click="startFwMemory" :disabled="fwRunning"
            class="px-4 py-2 rounded-xl bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            ▶ 渲染 1000 棵树
          </button>
          <button @click="resetFwMemory"
            class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150">
            🔄 重置
          </button>
        </div>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">🌳 已渲染: {{ fwRendered }} / {{ FW_TOTAL }}</span>
          <span :class="fwMode === 'naive' ? 'bg-red-50 text-red-600' : 'bg-emerald-50 text-emerald-700'" class="px-2 py-1 rounded-full">
            🧬 TreeType 实例: {{ fwTypesCreated }}
          </span>
          <span :class="fwMemKB > 1000 ? 'bg-red-50 text-red-600' : 'bg-cyan-50 text-cyan-700'" class="px-2 py-1 rounded-full">
            💾 内存: {{ fwMemText }}
          </span>
          <span class="bg-purple-50 text-purple-700 px-2 py-1 rounded-full font-mono">{{ fwStatusText }}</span>
        </div>

        <!-- 内存增长条 -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 mb-4">
          <div class="flex items-center justify-between text-xs text-slate-500 mb-2">
            <span class="font-semibold">📈 实时内存占用（线性刻度 0 ~ 93.75 MB）</span>
            <span class="font-mono">{{ fwMemText }} / 93.75 MB</span>
          </div>
          <div class="h-4 bg-slate-200 rounded-full overflow-hidden">
            <div
              :class="fwMode === 'naive' ? 'bg-linear-to-r from-red-400 to-red-600' : 'bg-linear-to-r from-emerald-400 to-teal-500'"
              class="h-full rounded-full transition-all duration-200"
              :style="{ width: fwBarPct + '%' }"></div>
          </div>
          <p class="text-[11px] text-slate-400 mt-2">
            使用享元时内存仅约 0.44MB，在 0~93.75MB 的线性刻度上只有一条细线——这正是它节省 99% 以上的直观体现（下面「对比总结」用对数刻度放大展示）。
          </p>
        </div>

        <!-- 对象墙 -->
        <div class="flex items-center justify-between text-xs text-slate-500 mb-2">
          <span class="font-semibold">🧱 对象墙（每格代表约 10 棵树）</span>
          <span v-if="fwMode === 'naive'" class="text-red-500">每格 = 1 个独立 Tree 对象（含整份贴图/类型数据）</span>
          <span v-else class="text-emerald-600">每格 = 1 个轻量实例，颜色表示它引用的 4 种共享 TreeType 之一</span>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3 mb-4">
          <div class="grid grid-cols-12 gap-1">
            <div v-for="(cell, idx) in fwCells" :key="idx"
              :class="cell.cls"
              class="h-4 rounded transition-all duration-300"
              :title="cell.title"></div>
          </div>
          <div class="flex flex-wrap items-center gap-3 mt-3 text-[11px] text-slate-500">
            <template v-if="fwMode === 'naive'">
              <span><span class="inline-block w-3 h-3 rounded bg-red-400 mr-1 align-middle"></span>独立对象（各占 96KB）</span>
              <span><span class="inline-block w-3 h-3 rounded bg-slate-100 border border-slate-200 mr-1 align-middle"></span>尚未渲染</span>
            </template>
            <template v-else>
              <span v-for="t in FW_TYPES" :key="t.key">
                <span class="inline-block w-3 h-3 rounded mr-1 align-middle" :class="t.dot"></span>{{ t.name }}
              </span>
              <span><span class="inline-block w-3 h-3 rounded bg-slate-100 border border-slate-200 mr-1 align-middle"></span>尚未渲染</span>
            </template>
          </div>
        </div>

        <!-- 对比总结 -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="rounded-2xl border-2 p-4 transition-all duration-300"
            :class="fwMode === 'naive' && fwDone ? 'border-red-400 bg-red-50 shadow-md' : 'border-slate-200 bg-slate-50'">
            <p class="text-sm font-semibold text-red-700 mb-1">❌ 未用享元（每个对象各自保存全部数据）</p>
            <p class="text-2xl font-bold text-red-600 mb-1">93.75 MB</p>
            <p class="text-xs text-red-600 leading-relaxed mb-2">1000 个独立 Tree 对象 × 96KB 贴图/类型数据；对象数量多时，贴图被复制了 1000 份，GC 与加载都会变慢。</p>
            <div class="h-2 bg-red-100 rounded-full overflow-hidden">
              <div class="h-full bg-red-500 rounded-full transition-all duration-500"
                :style="{ width: fwMode === 'naive' ? fwLogPct + '%' : '100%' }"></div>
            </div>
          </div>
          <div class="rounded-2xl border-2 p-4 transition-all duration-300"
            :class="fwMode === 'flyweight' && fwDone ? 'border-emerald-400 bg-emerald-50 shadow-md' : 'border-slate-200 bg-slate-50'">
            <p class="text-sm font-semibold text-emerald-700 mb-1">✅ 使用享元（4 个共享 TreeType + 1000 条外部状态）</p>
            <p class="text-2xl font-bold text-emerald-600 mb-1">0.44 MB</p>
            <p class="text-xs text-emerald-700 leading-relaxed mb-2">4 × 96KB 共享类型 = 384KB，1000 × 64B 外部状态 ≈ 62.5KB，合计约 446.5KB；节省约 <strong>99.5%</strong>。</p>
            <div class="h-2 bg-emerald-100 rounded-full overflow-hidden">
              <div class="h-full bg-emerald-500 rounded-full transition-all duration-500"
                :style="{ width: fwMode === 'flyweight' ? fwLogPct + '%' : '4%' }"></div>
            </div>
          </div>
        </div>
        <p class="text-[11px] text-slate-400 mb-4 text-center">对比条使用对数刻度，便于在同一张图里看清 93.75MB 与 0.44MB 的差距。</p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>动画里的「内存」是简化模型：把贴图/类型数据的字节数按类型大小估算，外部状态按每个 Context 64B 估算。
            真实游戏引擎里贴图通常由引擎资源系统按路径去重（加载一次后多个节点引用同一 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Texture2D</code>），
            但如果你在数据层为每棵树 <code class="bg-blue-100 px-1 rounded text-xs font-mono">new</code> 了「名称/颜色/贴图配置/动画参数」的大对象，或者动态生成/复制资源（<code class="bg-blue-100 px-1 rounded text-xs font-mono">Duplicate()</code>），
            这部分内存仍然会被复制 1000 份——享元的意义就是避免这类重复。要看真实数据请用引擎 profiler 或浏览器 heap snapshot，而不是凭感觉。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>享元也不是「零成本」：工厂查找（哈希 Map 约 O(1)）、上下文对象分配、调用时多传参数都要花时间。
            但在「贴图/大字符串占内存大头、类型数很少」的场景里，收益通常是数量级的。落地时用<strong>单一职责的工厂 + 只读享元 + 极简 Context</strong>：
            Context 里只放手头必需的外部状态和享元引用；如果发现 Context 又变重了（例如把大数组塞进去），说明拆分对象没选对，应该把大数组也变成共享内在状态。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            浏览器里的虚拟列表与此完全同构：<strong>列配置/图标路径/单元格样式</strong>是共享内在状态（只存一份），
            <strong>每行的值、位置、选中状态</strong>是外部状态。如果你给 10000 行每行都创建一个独立的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ iconSvg, color, fontSize, width, height, ... }</code> 配置副本，
            内存会像「未用享元」一样膨胀；改成行只存 <code class="bg-purple-100 px-1 rounded text-xs font-mono">iconId + value</code>，再通过缓存表取图标数据，就等价于动画里的「使用享元」。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            想象一家书店：如果每卖一本书就重新印刷一份「书的内容 + 封面设计」，库存和印刷成本会爆炸；
            正常做法是<strong>内容与封面设计只印一次</strong>（共享内在状态），每本书需要区分的只是<strong>售价标签、摆放位置、库存数量</strong>（外部状态）。
            1000 棵树共享 4 种树种数据，就是 1000 本不同的书共享 4 种书的内容——你买的是其中一本，而不是把整套印刷模板搬回家。</p>
        </aside>
      </section>

      <!-- 5. 动画演示二：内在/外部状态拆解 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：把一棵树的属性拆成「共享部分」和「外部部分」
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          左边是一棵树的 7 个属性。点击「① 拆解状态」，其中 4 个<strong>内在状态</strong>（类型、贴图、颜色、碰撞半径）会滑到中间上方的共享享元里，
          3 个<strong>外部状态</strong>（坐标、血量、缩放）滑到中间下方；
          再点「② 创建共享享元并复用」，右侧出现 3 棵树实例，它们都<strong>指向同一个 TreeType 享元</strong>。
          最后点击「移动树 A」改变外部坐标：实例 A 移动、坐标数字变化，但共享享元纹丝不动——这就是「外部状态传给享元，不存进享元」的直观含义。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">阶段: {{ fwPhase + 1 }} / 3</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">共享贴图: 1 份 × 48KB</span>
          <span class="bg-orange-50 text-orange-700 px-2 py-1 rounded-full">实例数: {{ fwPhase >= 2 ? 3 : 0 }}</span>
          <span class="bg-purple-50 text-purple-700 px-2 py-1 rounded-full font-mono">{{ fwSplitStatus }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-4">
          <button @click="splitFwState" :disabled="fwPhase >= 1"
            class="px-4 py-2 rounded-xl bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            ① 拆解内在 / 外部状态
          </button>
          <button @click="shareFwState" :disabled="fwPhase !== 1"
            class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-sm font-medium hover:bg-emerald-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            ② 创建共享享元并复用
          </button>
          <button @click="moveFwTreeA" :disabled="fwPhase < 2"
            class="px-4 py-2 rounded-xl bg-orange-500 text-white text-sm font-medium hover:bg-orange-600 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            🏃 移动树 A（改变外部坐标）
          </button>
          <button @click="resetFwSplit"
            class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150">
            🔄 重置
          </button>
        </div>

        <div class="overflow-x-auto bg-linear-to-br from-slate-50 to-emerald-50 rounded-2xl border border-slate-200">
          <div class="relative mx-auto" style="width: 760px; height: 470px;">

            <!-- 左侧：拆解前的原始属性卡 -->
            <div class="absolute rounded-2xl border-2 border-dashed transition-all duration-500"
              :class="fwPhase >= 1 ? 'bg-slate-50 border-slate-300 opacity-60' : 'bg-white border-slate-200 opacity-100'"
              style="left: 8px; top: 24px; width: 184px; height: 400px;">
              <p class="text-xs font-semibold text-slate-600 px-3 pt-3">🌲 一棵树的 7 个属性</p>
              <p class="text-[11px] text-slate-400 px-3 mt-1">拆解前全部混在一起</p>
              <div v-if="fwPhase >= 1" class="absolute inset-x-0 top-1/2 -translate-y-1/2 text-center transition-all duration-500">
                <p class="text-2xl">✅</p>
                <p class="text-xs text-slate-500 mt-1">已拆解完成</p>
                <p class="text-[11px] text-slate-400 mt-1">共享部分 → 享元<br/>外部部分 → Context</p>
              </div>
            </div>

            <!-- 中间上：共享享元 -->
            <div class="absolute rounded-2xl border-2 transition-all duration-500"
              :class="[
                fwPhase >= 1 ? 'bg-emerald-50 border-emerald-400 opacity-100' : 'bg-slate-50 border-dashed border-slate-300 opacity-50',
                fwSharedFlash ? 'ring-4 ring-emerald-300' : ''
              ]"
              style="left: 236px; top: 24px; width: 234px; height: 224px;">
              <div class="px-3 pt-3">
                <p class="text-xs font-semibold text-emerald-800">🔒 共享享元 TreeType</p>
                <p class="text-[11px] text-emerald-600 mt-0.5">只创建 1 份 · 内在状态不可变</p>
              </div>
              <div v-if="fwPhase === 0" class="absolute inset-x-0 top-1/2 -translate-y-1/2 text-center text-[11px] text-slate-400 px-4">
                等待拆解内在状态…
              </div>
              <div v-if="fwPhase >= 2" class="absolute bottom-2 left-0 right-0 text-center">
                <span class="text-[10px] bg-emerald-600 text-white px-2 py-0.5 rounded-full">被 3 个树实例共享</span>
              </div>
            </div>

            <!-- 中间下：外部状态 -->
            <div class="absolute rounded-2xl border-2 transition-all duration-500"
              :class="fwPhase >= 1 ? 'bg-orange-50 border-orange-400 opacity-100' : 'bg-slate-50 border-dashed border-slate-300 opacity-50'"
              style="left: 236px; top: 262px; width: 234px; height: 190px;">
              <div class="px-3 pt-3">
                <p class="text-xs font-semibold text-orange-800">🧍 外部状态 Context</p>
                <p class="text-[11px] text-orange-600 mt-0.5">每棵树单独保存 · 调用时传入</p>
              </div>
              <div v-if="fwPhase === 0" class="absolute inset-x-0 top-1/2 -translate-y-1/2 text-center text-[11px] text-slate-400 px-4">
                等待拆解外部状态…
              </div>
            </div>

            <!-- 属性 chips（绝对定位，拆解时平滑移动到对应面板） -->
            <div v-for="chip in fwChips" :key="chip.id"
              :class="fwChipClass(chip)"
              :style="fwChipStyle(chip)">
              <span class="font-semibold">{{ chip.label }}:</span>
              <span> {{ chip.value }}</span>
              <span v-if="fwPhase >= 1" class="ml-1">{{ chip.intrinsic ? '🔒' : '🧍' }}</span>
            </div>

            <!-- 右侧：实例提示（未到阶段 2 时） -->
            <div v-if="fwPhase < 2" class="absolute text-center transition-all duration-500"
              style="left: 520px; top: 190px; width: 222px;">
              <p class="text-3xl mb-2">🌲 🌳 🌴</p>
              <p class="text-xs text-slate-400 leading-relaxed">先完成 ① 拆解状态<br/>再点 ② 创建共享享元并复用<br/>右侧会出现多棵共享同一 TreeType 的树</p>
            </div>

            <!-- 指向共享享元的连线 -->
            <svg class="absolute inset-0 pointer-events-none" width="760" height="470" viewBox="0 0 760 470">
              <path v-for="a in fwArrows" :key="a.key"
                :d="a.d" fill="none"
                :stroke="fwSharedFlash ? '#059669' : '#34d399'"
                stroke-width="2" stroke-dasharray="5 4"
                :class="fwPhase >= 2 ? 'opacity-100' : 'opacity-0'"
                class="transition-all duration-500" />
            </svg>

            <!-- 右侧：3 个树实例（外部状态 + 指向享元的引用） -->
            <div v-for="inst in fwInstances" :key="inst.key"
              class="absolute rounded-xl border-2 bg-white px-3 py-2 transition-all duration-500"
              :class="[
                fwPhase >= 2 ? 'opacity-100 border-emerald-300 shadow-sm' : 'opacity-0 border-slate-200',
                inst.key === 'A' && fwMoved > 0 ? 'border-orange-400 shadow-md' : ''
              ]"
              :style="{
                left: '520px',
                top: inst.top + 'px',
                width: '222px',
                height: '110px',
                transform: 'translate(' + inst.tx + 'px, ' + inst.ty + 'px)'
              }">
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs font-semibold text-slate-700">{{ inst.emoji }} {{ inst.name }}</span>
                <span class="text-[10px] bg-emerald-50 text-emerald-700 px-1.5 py-0.5 rounded-full border border-emerald-200">→ 共享 TreeType</span>
              </div>
              <div class="text-[11px] font-mono text-slate-600 space-y-0.5">
                <div>x = {{ inst.x }}, y = {{ inst.y }}</div>
                <div>hp = {{ inst.hp }}</div>
                <div class="text-slate-400">其余数据来自共享享元</div>
              </div>
            </div>

            <!-- 共享未变提示 -->
            <div v-if="fwPhase >= 2 && fwMoved > 0"
              class="absolute transition-all duration-500"
              style="left: 236px; top: 0px; width: 234px;">
              <div class="flex justify-center">
                <span class="text-[10px] bg-emerald-600 text-white px-2 py-0.5 rounded-full">✓ 内在状态未改变（移动的只是外部坐标）</span>
              </div>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3 mt-3 text-xs text-slate-500">
          <span><span class="inline-block w-3 h-3 rounded bg-emerald-100 border border-emerald-400 mr-1 align-middle"></span>内在状态（共享、只读）</span>
          <span><span class="inline-block w-3 h-3 rounded bg-orange-100 border border-orange-400 mr-1 align-middle"></span>外部状态（每实例独立）</span>
          <span><span class="inline-block w-6 h-0.5 border-t-2 border-dashed border-emerald-400 mr-1 align-middle"></span>实例引用同一个享元</span>
          <span v-if="fwPhase >= 2">本阶段共享贴图 1 份 48KB；若 3 棵树各自持有则 144KB，节省 96KB（66%）</span>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mt-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：把状态判定反了，比不用享元更糟</strong><br/>
            最容易犯的错是把<strong>每棵树都不同的坐标、血量</strong>错放进共享享元，结果「移动树 A」时树 B、树 C 也跟着跑，
            或者把<strong>贴图/类型</strong>这种明明可共享的数据放在每个实例上，享元白用。判定标准很简单：
            <strong>这个字段在同类对象之间是否永远相同、是否需要按对象修改？</strong>
            相同且不需要按对象改 → 内在状态，放享元；每个对象可能不同或会随时间变化 → 外部状态，放 Context 并由客户端在调用时传入。
            还有一个中间地带（如「当前血量」）：享元里可以存「最大血量上限/基础数值」作为内在状态，运行时剩余血量作为外部状态。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mt-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给享元的方法设计成「纯函数式」：
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">render(canvas, x, y, hp)</code> 只读取自身内在状态与传入的外部状态，不修改任何一方，也不保存调用方引用。
            这样天然线程安全/并发安全，也容易测试：同一享元实例可以用不同参数调用成千上万次，结果只取决于参数。
            如果某个操作需要返回/更新状态，让 Context 负责保存结果，享元只提供计算逻辑。</p>
        </aside>
      </section>

      <!-- 6. 实现代码 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：TypeScript 森林与文本编辑器
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是森林示例的完整实现：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType</code> 是共享享元（内含只读的树种、颜色、贴图名字与字节数），
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeFactory</code> 按 key 缓存，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeContext</code> 只保存坐标/血量/享元引用，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Forest</code> 作为客户端统一管理和渲染。
          关注 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">stats</code>：1000 棵树只创建 4 个享元。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="flyweightFullCode" title="forest.ts（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="flyweightOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          第二个例子是经典<strong>文本编辑器</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Glyph</code> 表示字形（字符 + 字体族 + 位图），被工厂缓存共享；
          字号、颜色、加粗、行列位置是<strong>外部状态</strong>，由每段文字（或每个字符运行）保存。注意区分：<strong>字形只按字符+字体共享，不按字号/颜色缓存</strong>——
          否则同一字符的每种样式都会重新创建一份位图，享元收益大打折扣。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="characterEditorCode" title="editor.ts（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="editorOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内在状态放进享元</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType</code> 的字段全部 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">readonly</code>；文本编辑器的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Glyph</code> 只存字符、字体族和位图。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>key 由内在状态决定</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">name + '|' + color + '|' + texture</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fontFamily + '::' + char</code>，相同 key 永远返回同一实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>外部状态不存入享元</strong>：坐标、血量、字号、颜色都留在 Context / 调用参数里；享元的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">render / draw</code> 只是读取内在状态 + 使用传入参数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Context 要足够轻</strong>：每棵树只保留 3 个数字 + 1 个引用；如果 Context 里也塞了大对象，就要重新审视哪些字段其实该共享。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：工厂 key 的设计是享元正确性的核心</strong><br/>
            错误的 key 会导致<strong>两种不同外观共用同一个享元</strong>（例如只按 <code class="bg-amber-100 px-1 rounded text-xs font-mono">name</code> 缓存树类型而忽略颜色/贴图），
            此时改一种树的贴图会影响所有同名树——这类 bug 在视觉上表现为「贴图串了/颜色错了」，而且很难定位。
            反之 key 过细（例如把坐标、血量也算进 key），则每次都会创建新享元，缓存退化。
            原则：<strong>key 必须恰好覆盖所有内在状态字段，不多不少</strong>。字段多时建议用不可变元组 / <code class="bg-amber-100 px-1 rounded text-xs font-mono">JSON.stringify([...])</code> 而不是手工拼分隔符字符串。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把享元做成<strong>不可变值对象</strong>：TypeScript 用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">readonly</code> + 私有构造 + 工厂统一创建；
            Java/C# 可加 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">sealed</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">final</code>；Go 用未导出字段 + 只提供读方法。
            如果外部状态在「不同操作里反复变化」（例如树的位置每帧都在变），Context 可以在实例内部自行更新字段，享元完全不受影响。
            还可以给 Context 加一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">type</code> 快捷别名，避免每次写 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ctx.type.render(...)</code> 时链太长。</p>
        </aside>
      </section>

      <!-- 7. 前端实战 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          前端实战：虚拟列表、图标缓存与重对象复用
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          前端最常见的享元场景是「<strong>大量同构 UI 行 + 少量共享资源</strong>」。下面用一个 10000 行的虚拟列表为例：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IconRegistry</code> 按图标名缓存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IconData</code>（路径 + SVG 字符串）；
          每一行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RowContext</code> 只保存行号、坐标、宽度以及对共享图标的引用。
          10000 行只产生 4 个图标对象，缓存命中 9996 次。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="iconCacheCode" title="iconRegistry.ts（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="iconCacheOutput" title="📟 Output" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-purple-50 border border-purple-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-purple-800 mb-1">🔗 前端常见享元清单</p>
            <ul class="text-xs text-purple-700 leading-relaxed space-y-1">
              <li>▸ <strong>虚拟列表/表格</strong>：行只存数据；列定义、图标、格式化器共享</li>
              <li>▸ <strong>图标库</strong>：按 name 缓存 SVG 路径或图标组件</li>
              <li>▸ <strong>颜色/主题</strong>：预先构造好的色板与样式对象缓存（注意避免每行 new）</li>
              <li>▸ <strong>格式化器</strong>：<code class="bg-purple-100 px-1 rounded font-mono">Intl.NumberFormat</code> / <code class="bg-purple-100 px-1 rounded font-mono">Intl.DateTimeFormat</code> 按 locale + options 缓存</li>
              <li>▸ <strong>正则 / 解析器</strong>：编译后的正则/模板只创建一份</li>
              <li>▸ <strong>地图点位/图表</strong>：大量坐标点共享样式与标记定义</li>
            </ul>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">⚠️ 前端注意：别让「享元」变成内存泄漏</p>
            <ul class="text-xs text-amber-700 leading-relaxed space-y-1">
              <li>▸ key 来自用户输入/远程数据时，给缓存加容量上限（LRU）或及时清理</li>
              <li>▸ 以 DOM 节点/对象为 key 时用 <code class="bg-amber-100 px-1 rounded font-mono">WeakMap</code>，避免阻止垃圾回收</li>
              <li>▸ Vue 中共享的大对象用 <code class="bg-amber-100 px-1 rounded font-mono">markRaw</code> / <code class="bg-amber-100 px-1 rounded font-mono">shallowRef</code> 避免被深度响应式代理拖慢甚至报错</li>
              <li>▸ React 中模块级缓存要注意 SSR 请求隔离（别把用户数据缓存成全局共享）</li>
              <li>▸ DOM 节点本身是可变对象：不要用享元「共享同一个 DOM 节点」，应使用虚拟列表的节点复用池</li>
            </ul>
          </div>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>前端做性能优化时要区分两个不同的问题：
            <strong>渲染性能</strong>（DOM 太多、重排重绘）和<strong>内存占用</strong>（JS 堆里的重复对象）。
            虚拟列表同时解决两者：DOM 只保留可视区域那十几行（复用 DOM 节点），数据层则通过享元思想共享列配置、图标、格式化器等重对象。
            在 Chrome DevTools → Memory 里做堆快照（Heap Snapshot），对比「每行独立持有完整配置」与「行只持有引用」的保留大小（Retained Size），
            效果通常立竿见影。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">computed</code> 缓存计算结果、模块级常量对象、CSS 样式表本身，都是「共享不可变/只读数据」的体现。
            当你发现自己在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">v-for</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">map</code> 回调里为每一项创建完全相同的对象字面量（例如相同的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">style</code>、相同的选项数组、相同的 tooltip 配置），
            把它提到循环外或放进按 key 缓存的工厂，就是一次小型享元改造——既省内存，也避免子组件因引用每次变化而无效重渲染。</p>
        </aside>
      </section>

      <!-- 8. 后端·Go 实战 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          后端·Go：连接池、sync.Pool 与字符串驻留
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          后端里「对象太重、创建太贵、重复太多」的问题随处可见。享元思想在 Go 中的体现主要有三类：
          <strong>共享只读内在状态</strong>（如字形/字典/类型描述缓存）、<strong>复用可变对象</strong>（连接池、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Pool</code>，严格说是对象池）、以及<strong>字符串驻留</strong>（相同字符串只保留一份）。
          下面的示例用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GlyphCache</code> 展示一个并发安全的享元工厂，
          并顺带对比 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Pool</code> 的「借用-归还」模式。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goPoolCode" title="glyphcache.go（go run glyphcache.go）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="goPoolOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">享元（如字形缓存 / 只读字典）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象池（sync.Pool / 连接池）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">共享方式</td>
                <td class="px-4 py-2 border border-slate-200">多个调用方<strong>同时读取</strong>同一个不可变实例</td>
                <td class="px-4 py-2 border border-slate-200">同一时刻只有<strong>一个借用方</strong>独占使用，用完归还</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">状态</td>
                <td class="px-4 py-2 border border-slate-200">只读内在状态；调用方传入外部参数</td>
                <td class="px-4 py-2 border border-slate-200">可变状态；归还前需重置（Reset）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">主要收益</td>
                <td class="px-4 py-2 border border-slate-200">省<strong>内存</strong>（减少重复大对象）</td>
                <td class="px-4 py-2 border border-slate-200">省<strong>分配/初始化时间</strong>（复用昂贵对象）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">生命周期</td>
                <td class="px-4 py-2 border border-slate-200">通常长期存在于工厂/缓存中（需考虑上限与淘汰）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.Pool</code> 可能被 GC 清空；连接池按超时/最大空闲回收</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">并发要求</td>
                <td class="px-4 py-2 border border-slate-200">必须保证不可变或读锁保护；不要让调用方改内部字段</td>
                <td class="px-4 py-2 border border-slate-200">池自身并发安全，但借出的对象被独占，归还前必须重置干净</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-teal-50 border border-teal-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-teal-800 mb-1">⚙️ Go 中的享元/池化实践</p>
            <ul class="text-xs text-teal-700 leading-relaxed space-y-1">
              <li>▸ <code class="bg-teal-100 px-1 rounded font-mono">database/sql</code>：连接池复用 TCP 连接；用 <code class="bg-teal-100 px-1 rounded font-mono">SetMaxOpenConns</code> 等控制规模</li>
              <li>▸ <code class="bg-teal-100 px-1 rounded font-mono">sync.Pool</code>：<code class="bg-teal-100 px-1 rounded font-mono">bytes.Buffer</code>、编码器、大切片复用；注意 <code class="bg-teal-100 px-1 rounded font-mono">Reset()</code></li>
              <li>▸ <strong>字符串驻留</strong>：高重复枚举值可映射到固定常量；动态字符串驻留的 map 需设上限</li>
              <li>▸ <strong>只读快照</strong>：配置、权限字典在启动时构建，请求只读共享</li>
              <li>▸ <strong>sync.Map</strong>：适合读多写少的共享缓存；写多场景先测性能</li>
            </ul>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">⚠️ Go 常见坑</p>
            <ul class="text-xs text-amber-700 leading-relaxed space-y-1">
              <li>▸ <strong>共享可变结构体导致数据竞争</strong>：用 <code class="bg-amber-100 px-1 rounded font-mono">go test -race</code> 检查；享元字段必须只读</li>
              <li>▸ <strong>sync.Pool 的脏数据</strong>：取出后假设为上次使用后的状态（如 slice 长度不为 0），必须先 Reset</li>
              <li>▸ <strong>缓存无上限</strong>：用户输入驱动的 key 必须 LRU 或定期清理</li>
              <li>▸ <strong>把连接本身当享元共享</strong>：连接不能同时被两个 goroutine 写；连接池借出的是独占使用权</li>
              <li>▸ <strong>过早优化</strong>：先用 pprof 看 heap/alloc，再决定是否引入缓存与池</li>
            </ul>
          </div>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">GlyphCache.Get</code> 用读写锁做双重检查：读锁命中直接返回，未命中再升级写锁创建，避免重复创建同一享元。
            生产环境的享元工厂还要考虑：<strong>数量上限、淘汰策略、并发创建时的去重、以及指标观测</strong>（命中率、条目数、近似内存）。
            而 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 解决的是「频繁分配/回收临时对象」的压力，别拿它来做需要长期共享并跨请求读取的不可变数据缓存——
            因为 GC 随时可能把 Pool 清空，导致缓存频繁失效甚至重建。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Go 标准库还有一个「隐藏的享元」：<code class="bg-blue-100 px-1 rounded text-xs font-mono">reflect.Type</code>。
            每种类型只对应一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">reflect.Type</code> 描述对象，所有反射调用共享它；这就是把「类型元数据」当作内在状态缓存起来的典型。
            另一个是字符串字面量在编译期被驻留。理解这些例子后你会更容易判断：<strong>哪些数据天生适合只存一份</strong>——
            通常是元数据、模板、贴图/字形、字典、解析后的不可变结构，而不是业务实体上随时变化的状态。</p>
        </aside>
      </section>

      <!-- 9. 游戏开发 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          游戏开发：Godot+C# 的 Resource 共享、MultiMesh 与实体数据
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏是享元模式最经典的应用领域之一：一片森林有几千棵树、一场弹幕有上万颗子弹、一片草地有几十万粒子，
          它们的外观、贴图、伤害类型高度重复，而位置/速度/血量等外部状态各不相同。
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 天然是共享引用：
          多个节点引用同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Texture2D</code> 或自定义 Resource 时，内存里只有一份。
          下面用 C# 实现「共享 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType : Resource</code> + 每棵树 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeInstance : Node2D</code>」。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotTreeFlyweightCode" title="TreeType.cs / TreeFactory.cs / ForestDemo.cs（Godot 4 .NET）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Resource 是共享引用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType</code> 作为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 在内存里只有一份，1000 个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeInstance</code> 只是持有它的引用；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DrawTexture</code> 时从共享 Resource 读贴图和颜色。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>外部状态在节点上</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hp</code> 等每棵树独有的数据放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeInstance</code> 上，不放进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>节点很多时升级为批量绘制</strong>：1000 个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code> 还能接受，但上万棵树/粒子时节点本身的开销会超过贴图内存。此时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMeshInstance2D</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MultiMeshInstance3D</code>：共享同一个 Mesh + 材质（内在状态），每个实例只在 MultiMesh 里存 Transform / CustomData（外部状态），GPU 一次 draw call 画完。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>子弹/粒子同理</strong>：弹种（贴图、速度、伤害、音效）共享为只读数据，每颗子弹只存位置、方向、剩余生命周期；粒子由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GPUParticles</code> 统一处理，避免为每颗粒子创建节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数据驱动</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TreeType</code> 可以从资源文件/配置表加载，程序里按 key 缓存；关卡里放的是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">typeKey + position</code>，运行时映射到共享 Resource。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Resource 的「共享」既是特性也是陷阱</strong><br/>
            Godot 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Resource</code> 默认是引用共享的：如果你在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">TreeInstance._Ready()</code> 里写了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Type.Hp = 100</code> 或修改 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Type.Tint</code>，
            所有引用这个 TreeType 的树都会一起改变！规则：<strong>Resource / 享元只放只读配置，运行期状态放节点或 Context</strong>。
            确实需要「每个实例一份可修改副本」时，用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">resource.Duplicate()</code> 或开启 <code class="bg-amber-100 px-1 rounded text-xs font-mono">resource_local_to_scene</code>——但那已经放弃了共享（也就放弃了享元的内存收益），
            只在确实需要独立修改的少数对象上这样做。另外，场景里大量节点使用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export] Resource</code> 时，注意导出的是引用还是复制，避免误改全局资源。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在 Godot 里按数量级选择实现层级：
            ① 数量少（几十个）→ 直接节点 + 共享 Resource，简单直观；
            ② 数量多（几百~几千）→ 轻量数据对象 + 共享 Resource，必要时把显示节点换成 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">MultiMesh</code> 或 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GPUParticles</code>；
            ③ 数量极大（数万+）→ 数据驱动 + MultiMesh + 空间分区/实例化。
            无论哪一层，都坚持「<strong>类型数据只读共享、实例状态外置</strong>」，并用 Godot 的 Debugger → Monitors（Object Count、Orphan Nodes、Memory）与 Profiler 验证收益。
            对于逻辑（如每棵树被砍伐），不要在共享 Resource 上改状态，而是在管理器中用字典/数组保存每个实例的 ID → 血量，或给实例节点挂状态。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            游戏里的贴图共享像剧场舞台的<strong>布景模板</strong>：同一款「松树布景」只做一份模板，舞台上摆 100 棵树时并不是做 100 棵一模一样的实体树，而是把模板摆在不同的位置；
            每棵树的位置、是否被砍倒、血量是现场标记（外部状态），模板本身不会被某棵树改写。
            如果每棵树都单独做一份模板，仓库立刻被塞满——这就是为什么「未用享元」的森林会爆内存。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与反模式
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>共享对象被修改</strong>：把「当前血量 / 当前颜色 / 选中状态」写进共享享元，一个实例的改动瞬间传染给所有共享者。内在状态必须只读；会变的东西一律外部化。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把外部状态也塞进 key</strong>：例如用「树种 + 坐标」作为缓存 key，结果每棵树都创建新享元，缓存命中率 0，还多了 Map 开销。key 只能由内在状态组成。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>key 粒度太粗或拼接有歧义</strong>：只按树种缓存却忽略贴图/颜色，导致贴图串用；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a + '|' + b</code> 而字段里可能含 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">|</code>，导致不同组合撞 key。用结构化 key 或 JSON 序列化。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>工厂/缓存无上限增长</strong>：key 来自用户输入（上传的图标名、动态样式、搜索词、临时字符串），Map 只增不减，最终内存泄漏。用 LRU、WeakMap 或定期清理；给缓存设置容量上限并监控条目数。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把对象池当享元</strong>：连接池/对象池里的对象是可变的、被借出后独占；如果多个请求同时「共享」同一个连接或可变 buffer，会产生数据竞争。两者概念不能混用。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>Context 本身过重</strong>：为了「拆分」把大数组、重复字符串等仍然放在每个 Context 里，内存没省下来；或者把享元引用、外部状态之外又拷贝了一份内在数据。Context 应该只保留每实例独有且轻量的字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>过早引入享元</strong>：对象只有几十个、每份数据只有几十字节、GC 完全能处理，却为了「用模式」搭工厂 + 拆分状态，可读性下降而收益为零。先 profile，有内存/分配压力再重构。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忽略并发与不可变性</strong>：Go 中多 goroutine 读共享享元一般安全，但只要有人调用了一个「看起来无害」的修改方法（或享元里持有 map/slice 并返回出去），就会数据竞争。享元应不可变；返回数组/Map 时给副本或只读封装。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把享元和「缓存计算结果」混为一谈</strong>：缓存是为了加速重复计算，享元是为了共享对象本身以省内存。两者可以结合，但设计时先想清楚共享的是对象的状态还是计算结果，否则容易做出一个既不省内存又难维护的全局字典。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>没测收益就上线</strong>：没有用 heap snapshot / pprof / Godot Monitor 对比改造前后的内存与分配，凭直觉认为「用了享元就更快」。享元增加了间接寻址与工厂查找，某些高频热路径上反而更慢。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：检查「享元真的在共享吗」</strong><br/>
            见过不少「写了工厂但没生效」的代码：① 每次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new</code> 的是 Context 里的大字段（比如贴图对象）而不是共享享元；
            ② 在循环里每次重新解析配置、重新创建默认值数组；③ 缓存 key 每次都带上时间戳/随机值导致永不命中；
            ④ 框架把共享对象做了深拷贝（如 Vue 的响应式代理、序列化再反序列化）导致实例不是同一个引用。
            验证方式很简单：打印 <code class="bg-amber-100 px-1 rounded text-xs font-mono">factory.createdCount</code>，或在调试器里比较两个实例的享元引用是否 <code class="bg-amber-100 px-1 rounded text-xs font-mono">===</code>（C# 用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ReferenceEquals</code>）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>落地享元的四步检查清单：
            ① 画出对象的状态表，标出「同类必相同且只读」的字段 vs「每实例不同」的字段；
            ② 先实现朴素版本作为基线，用内存剖析工具量出真实占用与热点；
            ③ 只把占用最大的共享字段做成享元，确认工厂命中率与对象数量符合预期；
            ④ 写测试断言「相同 key 返回同一引用、修改外部状态不影响享元其他使用者」，并对缓存加上限与清理。
            如果第 ② 步发现内存并不是问题，就坦然地不引入享元——这也是一种正确的工程决策。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>享元与「池」的选型口诀：
            <strong>要同时被多方读取的只读数据 → 享元工厂</strong>（贴图类型、字形、图标、字典、配置）；
            <strong>借出后独占、用完归还的可变对象 → 对象池</strong>（数据库连接、缓冲、DOM 节点、粒子槽位）；
            <strong>相同输入反复求值的结果 → 缓存</strong>（记忆化、计算结果）。
            三者可以叠加，例如连接池里每个连接使用共享的协议描述符（享元），同时缓存 DNS 解析结果（缓存）。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：享元模式把对象状态拆成「可共享的不可变内在状态」与「每实例独立的外部状态」，前者由工厂缓存只存一份，后者由客户端保存并在调用时传入。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个角色</strong>：Flyweight（接收外部状态的接口）、ConcreteFlyweight（只读内在状态）、FlyweightFactory（key → 实例的缓存工厂）、Context/Client（保存外部状态并传入）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>收益公式</strong>：内存从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">N × S</code> 降到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">K × S + N × E</code>，当 N 远大于 K 且 S 远大于 E 时收益显著；代价是工厂查找、状态拆分与调用时传参。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个领域</strong>：前端虚拟列表/图标缓存/重对象复用；后端 Go 的连接池、sync.Pool、字符串驻留、只读快照；游戏 Godot+C# 的共享 Resource、MultiMesh、树/子弹/粒子类型数据；日常的文本编辑器字形、棋子、瓦片、图标库。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>划清界限</strong>：组合模式解决树形层次与统一操作；装饰者解决动态叠加职责；单例保证一个全局实例；对象池/连接池复用可变实例降低创建成本；享元解决大量相似对象的内存占用。它们目标不同，可以搭配使用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工程底线</strong>：内在状态真的只读；key 仅由内在状态组成且无歧义；Context 要轻；缓存有上限/清理策略；并发场景保证不可变或用锁；用 profiler 验证收益。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇是<Link :route="'Memento'" text="备忘录模式 Memento" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />——
          享元关注「共享不变的内在数据」，而备忘录关注「保存对象某个时刻的状态以便恢复」。两者在游戏存档里也会相遇：
          共享的静态类型数据（享元）不需要进存档，真正要保存的是每棵树的外部状态（坐标/血量），而存档快照的管理正是备忘录模式擅长的领域。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把享元记成「<strong>样式表 + 内联数据</strong>」：CSS 里的颜色/字体/图标定义只写一次、被成千上万个元素共享；
            每个元素只保存自己的位置、文本、选中状态。虚拟列表里，列配置与图标就是那份「共享样式」，每行数据是「外部状态」。
            看到成排对象里反复出现相同的大对象时，先问：它能不能变成只读共享的享元？</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            记住 Go 里的分界线：<strong>享元 = 只读共享数据（反射类型、字典、字形表、配置快照）；对象池 = 独占借还实例（连接池、sync.Pool 缓冲）</strong>。
            <code class="bg-cyan-100 px-1 rounded text-xs font-mono">GlyphCache.Get</code> 用读写锁双重检查保证并发下也只创建一份；
            写缓存时永远问自己：条目数有上限吗？返回给调用方的对象会不会被改？把这两个问题答清楚，享元实现就稳了。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Composite'" text="← 上一节：组合模式" animation="none" size="small"
          class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Memento'" text="下一节：备忘录模式 →" animation="none" size="small"
          class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, reactive, computed, onUnmounted } from 'vue'

const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '🎬 动画一：1000 棵树内存对比' },
  { id: 'sec-5', name: '🎬 动画二：状态拆解与共享' },
  { id: 'sec-6', name: '实现代码：森林与文本编辑器' },
  { id: 'sec-7', name: '前端实战：虚拟列表与图标缓存' },
  { id: 'sec-8', name: '后端·Go：连接池与对象复用' },
  { id: 'sec-9', name: '游戏开发：Godot+C# Resource 共享' },
  { id: 'sec-10', name: '常见错误' },
  { id: 'sec-11', name: '小结' },
]

/* ------------------------------ 代码常量 ------------------------------ */

const conceptDiagram = `              不用享元（N 个对象各存一份大状态）
     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
     │ Tree #1      │  │ Tree #2      │  │ Tree #3      │  … × 1000
     │ 贴图 96KB    │  │ 贴图 96KB    │  │ 贴图 96KB    │
     │ 颜色 / 名称  │  │ 颜色 / 名称  │  │ 颜色 / 名称  │
     │ x, y, hp     │  │ x, y, hp     │  │ x, y, hp     │
     └──────────────┘  └──────────────┘  └──────────────┘
              总内存 ≈ 1000 × 96KB ≈ 93.75MB

              使用享元（共享内在状态 + 外置外部状态）
     FlyweightFactory（只创建 4 份）
     ┌─────────────────────────────────────────────────┐
     │ key = "松树|深绿|pine.png"   → TreeType（贴图/颜色/名称 只读） │
     │ key = "橡树|绿色|oak.png"    → TreeType                     │
     │ key = "棕榈|黄绿|palm.png"   → TreeType                     │
     │ key = "竹子|青绿|bamboo.png" → TreeType                     │
     └─────────────────────────────────────────────────┘
             ▲                       ▲                     ▲
             │ 引用                  │ 引用                │ 引用
     ┌───────┴───────┐       ┌───────┴───────┐     ┌───────┴───────┐
     │ 树 A 外部状态 │       │ 树 B 外部状态 │     │ 树 C 外部状态 │ … × 1000
     │ (x=120,y=240) │       │ (x=340,y=180) │     │ (x=60,y=90)   │
     │ hp=100        │       │ hp=80         │     │ hp=120        │
     └───────────────┘       └───────────────┘     └───────────────┘
              总内存 ≈ 4 × 96KB + 1000 × 64B ≈ 0.44MB（节省 99.5%）`

const flyweightFullCode = `// 1. 享元：只保存「内在状态」，创建后不可修改
class TreeType {
  constructor(
    public readonly name: string,
    public readonly color: string,
    public readonly texture: string,
    public readonly textureBytes: number
  ) {}

  // 外部状态（坐标、血量）由客户端传入，不存储在享元里
  render(canvas: string[], x: number, y: number, hp: number): void {
    canvas.push(this.name + '@(' + x + ',' + y + ') hp=' + hp);
  }
}

// 2. 享元工厂：用 Map 缓存，key 相同永远返回同一个实例
class TreeFactory {
  private pool = new Map<string, TreeType>();
  createdCount = 0;

  getTreeType(name: string, color: string, texture: string, textureBytes: number): TreeType {
    const key = name + '|' + color + '|' + texture;
    const cached = this.pool.get(key);
    if (cached) return cached;

    const type = new TreeType(name, color, texture, textureBytes);
    this.pool.set(key, type);
    this.createdCount++;
    return type;
  }

  get totalSharedBytes(): number {
    let sum = 0;
    for (const t of this.pool.values()) sum += t.textureBytes;
    return sum;
  }
}

// 3. Context：每棵树只保存「外部状态 + 指向共享享元的引用」
interface TreeContext {
  x: number;
  y: number;
  hp: number;
  type: TreeType;
}

// 4. 客户端：森林管理所有树
class Forest {
  private trees: TreeContext[] = [];
  private factory = new TreeFactory();

  plantTree(
    x: number,
    y: number,
    hp: number,
    name: string,
    color: string,
    texture: string,
    bytes: number
  ): void {
    const type = this.factory.getTreeType(name, color, texture, bytes);
    this.trees.push({ x, y, hp, type });
  }

  renderAll(): string[] {
    const canvas: string[] = [];
    for (const tree of this.trees) {
      tree.type.render(canvas, tree.x, tree.y, tree.hp);
    }
    return canvas;
  }

  get stats() {
    return {
      instances: this.trees.length,
      sharedTypes: this.factory.createdCount,
      sharedBytes: this.factory.totalSharedBytes,
      // 每个 Context 仅存 x/y/hp 三个数字 + 1 个引用，按 64 字节粗估
      contextBytes: this.trees.length * 64,
    };
  }
}

const forest = new Forest();
for (let i = 0; i < 1000; i++) {
  const kind = i % 4;
  if (kind === 0) forest.plantTree(i, i * 2, 100, '松树', '深绿', 'pine.png', 96 * 1024);
  if (kind === 1) forest.plantTree(i, i * 2, 100, '橡树', '绿色', 'oak.png', 96 * 1024);
  if (kind === 2) forest.plantTree(i, i * 2, 100, '棕榈', '黄绿', 'palm.png', 96 * 1024);
  if (kind === 3) forest.plantTree(i, i * 2, 100, '竹子', '青绿', 'bamboo.png', 96 * 1024);
}

const lines = forest.renderAll();
console.log('绘制树数量 =', lines.length);                 // 1000
console.log('创建享元类型 =', forest.stats.sharedTypes);  // 4
console.log('共享贴图内存 =', forest.stats.sharedBytes, 'bytes'); // 393216
console.log('实例外部状态 =', forest.stats.contextBytes, 'bytes'); // 64000
console.log('总内存 ≈', forest.stats.sharedBytes + forest.stats.contextBytes, 'bytes ≈ 446.5 KB');
// 对比：不用享元约 1000 × 96KB = 96000KB = 93.75MB`

const flyweightOutput = `绘制树数量 = 1000
创建享元类型 = 4
共享贴图内存 = 393216 bytes
实例外部状态 = 64000 bytes
总内存 ≈ 457216 bytes ≈ 446.5 KB`

const characterEditorCode = `// 享元：字形本身（字符 + 字体族 + 位图），只读共享
interface GlyphStyle {
  fontSize: number;
  color: string;
  bold: boolean;
}

class Glyph {
  constructor(
    public readonly char: string,
    public readonly fontFamily: string,
    private readonly bitmapBytes: number
  ) {}

  draw(style: GlyphStyle, row: number, col: number): string {
    return '[' + this.char + '] ' + style.fontSize + 'px ' + style.color +
      (style.bold ? ' bold' : '') + ' @(' + row + ',' + col + ')';
  }

  get bytes(): number {
    return this.bitmapBytes;
  }
}

class GlyphFactory {
  private cache = new Map<string, Glyph>();

  getGlyph(char: string, fontFamily: string): Glyph {
    const key = fontFamily + '::' + char;
    let glyph = this.cache.get(key);
    if (!glyph) {
      glyph = new Glyph(char, fontFamily, 2048);
      this.cache.set(key, glyph);
    }
    return glyph;
  }

  get uniqueCount(): number {
    return this.cache.size;
  }

  get totalBytes(): number {
    let sum = 0;
    for (const g of this.cache.values()) sum += g.bytes;
    return sum;
  }
}

// 客户端：每段文字保存「位置 + 样式（外部状态）」和共享字形引用
class TextDocument {
  private factory = new GlyphFactory();
  private runs: { glyph: Glyph; style: GlyphStyle; row: number; col: number }[] = [];

  write(text: string, row: number, startCol: number, style: GlyphStyle): void {
    let col = startCol;
    for (const char of text) {
      if (char === ' ') {
        col++;
        continue;
      }
      const glyph = this.factory.getGlyph(char, 'PingFang SC');
      this.runs.push({ glyph, style, row, col });
      col++;
    }
  }

  render(): string[] {
    return this.runs.map((r) => r.glyph.draw(r.style, r.row, r.col));
  }

  summary() {
    const styles = new Set(this.runs.map((r) => r.style.fontSize + '/' + r.style.color + '/' + r.style.bold));
    return {
      visibleGlyphs: this.runs.length,
      uniqueGlyphs: this.factory.uniqueCount,
      uniqueStyles: styles.size,
      sharedBytes: this.factory.totalBytes,
    };
  }
}

const doc = new TextDocument();
const normal: GlyphStyle = { fontSize: 14, color: '#334155', bold: false };
const warn: GlyphStyle = { fontSize: 14, color: '#dc2626', bold: true };

doc.write('享元模式享元模式', 0, 0, normal);
doc.write('享元模式享元模式', 1, 0, warn);
doc.write('共享共享', 2, 0, normal);

console.log('渲染项 =', doc.render().length); // 20
console.log(doc.summary());
// { visibleGlyphs: 20, uniqueGlyphs: 5, uniqueStyles: 2, sharedBytes: 10240 }
console.log(doc.render()[0]); // 抽看第一项
// 注意：字号/颜色/加粗是外部状态，不参与字形缓存 key`

const editorOutput = `渲染项 = 20
{ visibleGlyphs: 20, uniqueGlyphs: 5, uniqueStyles: 2, sharedBytes: 10240 }
[享] 14px #334155 @(0,0)`

const iconCacheCode = `interface IconData {
  readonly name: string;
  readonly path: string;
  readonly svg: string;
}

// 享元工厂：按图标名缓存只读的图标资源
class IconRegistry {
  private cache = new Map<string, IconData>();
  hits = 0;
  misses = 0;

  load(name: string): IconData {
    const cached = this.cache.get(name);
    if (cached) {
      this.hits++;
      return cached;
    }
    this.misses++;
    const data: IconData = {
      name,
      path: 'icons/' + name + '.svg',
      svg: '<svg data-icon="' + name + '"></svg>',
    };
    this.cache.set(name, data);
    return data;
  }

  get size(): number {
    return this.cache.size;
  }
}

// 虚拟列表：10000 行，每行只保存外部状态 + 共享图标引用
interface RowContext {
  rowIndex: number;
  icon: IconData;
  x: number;
  y: number;
  width: number;
}

function buildRows(registry: IconRegistry, total: number): RowContext[] {
  const iconNames = ['folder', 'file', 'star', 'lock'];
  const rows: RowContext[] = [];
  for (let i = 0; i < total; i++) {
    const icon = registry.load(iconNames[i % iconNames.length]);
    rows.push({ rowIndex: i, icon, x: 24, y: i * 36, width: 240 });
  }
  return rows;
}

const registry = new IconRegistry();
const rows = buildRows(registry, 10000);

console.log('行数 =', rows.length);                              // 10000
console.log('图标缓存条目 =', registry.size);                     // 4
console.log('命中 / 未命中 =', registry.hits, '/', registry.misses); // 9996 / 4
console.log('第 0 行图标 === 第 4 行图标:', rows[0].icon === rows[4].icon); // true`

const iconCacheOutput = `行数 = 10000
图标缓存条目 = 4
命中 / 未命中 = 9996 / 4
第 0 行图标 === 第 4 行图标: true`

const goPoolCode = `package main

import (
	"fmt"
	"sync"
)

// 字形享元：只读的内部状态，可被所有调用方共享
type Glyph struct {
	Char string
	Mask []byte
}

// 享元工厂（并发安全）：读多写少用 RWMutex + 双重检查
type GlyphCache struct {
	mu    sync.RWMutex
	items map[string]*Glyph
}

func NewGlyphCache() *GlyphCache {
	return &GlyphCache{items: make(map[string]*Glyph)}
}

func (c *GlyphCache) Get(ch string) *Glyph {
	c.mu.RLock()
	if g, ok := c.items[ch]; ok {
		c.mu.RUnlock()
		return g
	}
	c.mu.RUnlock()

	c.mu.Lock()
	defer c.mu.Unlock()
	if g, ok := c.items[ch]; ok { // 双重检查：避免并发重复创建
		return g
	}
	g := &Glyph{Char: ch, Mask: make([]byte, 2048)}
	c.items[ch] = g
	return g
}

func (c *GlyphCache) Count() int {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return len(c.items)
}

func main() {
	cache := NewGlyphCache()

	g1 := cache.Get("e")
	g2 := cache.Get("e")
	fmt.Println("共享实例:", g1 == g2) // 输出: 共享实例: true

	texts := []string{"hello", "world", "hello", "golang", "world"}
	for _, s := range texts {
		for _, r := range s {
			cache.Get(string(r))
		}
	}
	fmt.Println("不同字形数:", cache.Count()) // 输出: 不同字形数: 10
	fmt.Println("26 次取字形，只分配 10 份 2KB 位图（约 20KB，而非 52KB）")

	// 对比：sync.Pool 是「对象池」，不是享元
	var pool = sync.Pool{New: func() any { return make([]byte, 4096) }}
	buf := pool.Get().([]byte)
	_ = buf
	pool.Put(buf) // 用完归还；下次可能被别人拿走
}`

const goPoolOutput = `共享实例: true
不同字形数: 10
26 次取字形，只分配 10 份 2KB 位图（约 20KB，而非 52KB）`

const godotTreeFlyweightCode = `using Godot;
using System.Collections.Generic;

// 享元：共享的「树类型」，只保存内在状态（贴图、颜色、名称）
[GlobalClass]
public partial class TreeType : Resource
{
    [Export] public string DisplayName { get; set; } = "松树";
    [Export] public Texture2D Sprite { get; set; }
    [Export] public Color Tint { get; set; } = Colors.Green;
    [Export] public float ShadowRadius { get; set; } = 12f;
}

// Context：每棵树只保存外部状态 + 对共享 Resource 的引用
public partial class TreeInstance : Node2D
{
    public TreeType Type;
    public int Hp = 100;

    public override void _Draw()
    {
        if (Type?.Sprite == null) return;
        // 外部状态 Position 来自节点本身，内在状态来自共享 Resource
        var size = Type.Sprite.GetSize();
        DrawTexture(Type.Sprite, new Vector2(-size.X / 2f, -size.Y / 2f), Type.Tint);
    }
}

// 享元工厂：按 (名称, 颜色) 缓存 Resource，避免重复加载贴图
public partial class TreeFactory : Node
{
    private readonly Dictionary<string, TreeType> _cache = new();

    public TreeType Get(string key, string displayName, Texture2D sprite, Color tint)
    {
        if (_cache.TryGetValue(key, out TreeType cached))
            return cached;

        var type = new TreeType
        {
            DisplayName = displayName,
            Sprite = sprite,
            Tint = tint,
        };
        _cache[key] = type;
        return type;
    }

    public int CacheCount => _cache.Count;
}

// 使用：1000 棵树共享 4 份 TreeType
public partial class ForestDemo : Node2D
{
    public override void _Ready()
    {
        var factory = new TreeFactory();
        var sprite = GD.Load<Texture2D>("res://art/tree.png");
        string[] names = { "松树", "橡树", "棕榈", "竹子" };
        Color[] tints = { Colors.DarkGreen, Colors.Green, Colors.YellowGreen, Colors.Teal };

        for (int i = 0; i < 1000; i++)
        {
            int kind = i % 4;
            TreeType type = factory.Get(names[kind], names[kind], sprite, tints[kind]);
            var tree = new TreeInstance
            {
                Type = type,
                Position = new Vector2(i * 12 % 1000, i / 4 * 18),
                Hp = 100,
            };
            AddChild(tree);
        }

        GD.Print("树实例数: ", GetChildCount());            // 1000
        GD.Print("共享 TreeType 数: ", factory.CacheCount); // 4
        // 注意：Hp 在 TreeInstance 上，改一棵树不会影响其他树或共享 Resource
    }
}`

const summaryCard = `┌──────────────────────── 享元模式 Flyweight ────────────────────────┐
│ 意图：大量相似对象时，共享不可变的内在状态，外部状态由客户端保存并传入          │
│                                                                    │
│ 内在状态 Intrinsic：可共享、只读、与实例无关（贴图/颜色/类型/字形位图）        │
│ 外部状态 Extrinsic：每实例独有、会变化（坐标/血量/字号/选中状态）             │
│                                                                    │
│ 角色：Flyweight（接收外部状态的方法接口）                                   │
│       ├─ ConcreteFlyweight（只读内在状态）                               │
│       ├─ FlyweightFactory（key → 享元缓存，命中即复用）                   │
│       └─ Context / Client（保存外部状态 + 引用享元）                      │
│                                                                    │
│ 收益：N×S → K×S + N×E（N≫K 且 S≫E 时大幅省内存）                        │
│ 代价：工厂查找、状态拆分、调用传参、缓存管理、共享可变风险                    │
│                                                                    │
│ 与组合：组合管树形层次，享元管对象数量；常搭配使用                           │
│ 与对象池：享元=共享只读；对象池=独占借还的可变对象                          │
│ 与缓存：享元=共享对象本身；缓存=复用计算结果                               │
│                                                                    │
│ 陷阱：改共享对象、key 太粗/太细、缓存无上限、Context 过重、过早优化           │
└────────────────────────────────────────────────────────────────────┘`

/* ------------------------------ 动画一：内存对比 ------------------------------ */

const FW_TOTAL = 1000
const FW_TREE_KB = 96
const FW_CTX_KB = 0.0625

const FW_TYPES = [
  { key: 'pine', name: '松树', emoji: '🌲', dot: 'bg-emerald-500' },
  { key: 'oak', name: '橡树', emoji: '🌳', dot: 'bg-lime-500' },
  { key: 'palm', name: '棕榈', emoji: '🌴', dot: 'bg-teal-500' },
  { key: 'bamboo', name: '竹子', emoji: '🎋', dot: 'bg-amber-500' },
]

const fwMode = ref<'naive' | 'flyweight'>('naive')
const fwRendered = ref(0)
const fwMemKB = ref(0)
const fwTypesCreated = ref(0)
const fwRunning = ref(false)
const fwDone = ref(false)
let fwTimer: number | null = null

const fwMemText = computed(() => {
  if (fwMemKB.value >= 1024) {
    return (fwMemKB.value / 1024).toFixed(2) + ' MB'
  }
  return fwMemKB.value.toFixed(1) + ' KB'
})

const fwBarPct = computed(() => {
  const pct = (fwMemKB.value / (FW_TOTAL * FW_TREE_KB)) * 100
  if (pct > 0 && pct < 0.4) return 0.4
  return Math.min(100, pct)
})

const fwLogPct = computed(() => {
  const mb = fwMemKB.value / 1024
  const maxMb = (FW_TOTAL * FW_TREE_KB) / 1024
  if (mb <= 0) return 0
  return Math.min(100, (Math.log10(mb + 1) / Math.log10(maxMb + 1)) * 100)
})

const fwStatusText = computed(() => {
  if (fwRunning.value) return '正在渲染 ' + fwRendered.value + ' / ' + FW_TOTAL + '…'
  if (fwDone.value) return fwMode.value === 'naive' ? '⚠️ 内存吃紧：对象各自复制数据' : '✅ 共享生效：仅 4 个 TreeType'
  return fwMode.value === 'naive' ? '当前：未用享元' : '当前：使用享元'
})

const fwCells = computed(() => {
  const filled = Math.ceil((fwRendered.value / FW_TOTAL) * 96)
  return Array.from({ length: 96 }, (_, i) => {
    if (i >= filled) {
      return { cls: 'bg-slate-100', title: '尚未渲染' }
    }
    if (fwMode.value === 'naive') {
      return { cls: 'bg-red-400', title: '独立 Tree 对象（含 96KB 数据）' }
    }
    const t = FW_TYPES[i % FW_TYPES.length]
    return { cls: t.dot, title: '轻量实例 → 引用共享 ' + t.name + ' TreeType' }
  })
})

function stopFwTimer() {
  if (fwTimer !== null) {
    clearTimeout(fwTimer)
    fwTimer = null
  }
}

function resetFwMemory() {
  stopFwTimer()
  fwRunning.value = false
  fwDone.value = false
  fwRendered.value = 0
  fwMemKB.value = 0
  fwTypesCreated.value = 0
}

function setFwMode(mode: 'naive' | 'flyweight') {
  if (fwMode.value === mode) return
  fwMode.value = mode
  resetFwMemory()
}

function startFwMemory() {
  resetFwMemory()
  const mode = fwMode.value
  fwRunning.value = true
  const chunk = 20

  const tick = () => {
    const next = Math.min(FW_TOTAL, fwRendered.value + chunk)
    fwRendered.value = next
    const types = mode === 'naive' ? next : Math.min(next, FW_TYPES.length)
    fwTypesCreated.value = types
    fwMemKB.value = mode === 'naive'
      ? next * FW_TREE_KB
      : types * FW_TREE_KB + next * FW_CTX_KB
    if (next < FW_TOTAL) {
      fwTimer = window.setTimeout(tick, 32)
    } else {
      fwRunning.value = false
      fwDone.value = true
      fwTimer = null
    }
  }

  tick()
}

/* ------------------------------ 动画二：状态拆分 ------------------------------ */

interface FwChip {
  id: string
  label: string
  value: string
  intrinsic: boolean
  startX: number
  startY: number
  targetX: number
  targetY: number
}

const fwChips: FwChip[] = [
  { id: 'name', label: '类型', value: '松树', intrinsic: true, startX: 20, startY: 78, targetX: 256, targetY: 72 },
  { id: 'tex', label: '贴图', value: 'pine.png · 48KB', intrinsic: true, startX: 20, startY: 122, targetX: 256, targetY: 112 },
  { id: 'color', label: '颜色', value: '深绿 #166534', intrinsic: true, startX: 20, startY: 166, targetX: 256, targetY: 152 },
  { id: 'radius', label: '碰撞半径', value: '12 px', intrinsic: true, startX: 20, startY: 210, targetX: 256, targetY: 192 },
  { id: 'pos', label: '坐标 x / y', value: '每棵树不同', intrinsic: false, startX: 20, startY: 254, targetX: 256, targetY: 322 },
  { id: 'hp', label: '血量', value: '每棵独立变化', intrinsic: false, startX: 20, startY: 298, targetX: 256, targetY: 366 },
  { id: 'scale', label: '缩放', value: '每棵可不同', intrinsic: false, startX: 20, startY: 342, targetX: 256, targetY: 410 },
]

const fwPhase = ref(0)
const fwSharedFlash = ref(false)
const fwMoved = ref(0)
const fwTreeA = reactive({ x: 120, y: 240, hp: 100 })
const fwMoveIdx = ref(0)
let fwFlashTimer: number | null = null

const FW_POSITIONS = [
  { x: 120, y: 240 },
  { x: 180, y: 200 },
  { x: 90, y: 300 },
]

const fwInstances = computed(() => [
  {
    key: 'A',
    emoji: '🌲',
    name: '树 A',
    x: fwTreeA.x,
    y: fwTreeA.y,
    hp: fwTreeA.hp,
    tx: (fwTreeA.x - 120) * 0.25,
    ty: (fwTreeA.y - 240) * 0.25,
    top: 40,
  },
  { key: 'B', emoji: '🌳', name: '树 B', x: 340, y: 180, hp: 80, tx: 0, ty: 0, top: 175 },
  { key: 'C', emoji: '🌴', name: '树 C', x: 60, y: 90, hp: 120, tx: 0, ty: 0, top: 310 },
])

const fwArrows = computed(() => [
  { key: 'A', d: 'M 520 95 C 496 95 494 136 470 136' },
  { key: 'B', d: 'M 520 230 C 496 230 494 136 470 136' },
  { key: 'C', d: 'M 520 365 C 496 365 494 136 470 136' },
])

const fwSplitStatus = computed(() => {
  if (fwPhase.value === 0) return '待拆解：一棵树有 7 个属性'
  if (fwPhase.value === 1) return '已拆解：4 个内在（共享）+ 3 个外部（每实例）'
  if (fwMoved.value > 0) return '树 A 外部状态已变，共享享元保持不变 ✓'
  return '已复用：3 个实例 → 1 个共享 TreeType'
})

function fwChipStyle(chip: FwChip) {
  const split = fwPhase.value >= 1
  return {
    left: (split ? chip.targetX : chip.startX) + 'px',
    top: (split ? chip.targetY : chip.startY) + 'px',
    width: (split ? 198 : 160) + 'px',
  }
}

function fwChipClass(chip: FwChip) {
  const base = 'absolute z-10 rounded-lg border px-2 py-1.5 text-[11px] leading-tight transition-all duration-700 ease-out select-none '
  if (fwPhase.value === 0) {
    return base + 'bg-white border-slate-200 text-slate-600 shadow-sm'
  }
  return chip.intrinsic
    ? base + 'bg-emerald-100 border-emerald-400 text-emerald-800 shadow-sm'
    : base + 'bg-orange-100 border-orange-400 text-orange-800 shadow-sm'
}

function clearFwFlashTimer() {
  if (fwFlashTimer !== null) {
    clearTimeout(fwFlashTimer)
    fwFlashTimer = null
  }
}

function flashFwShared() {
  clearFwFlashTimer()
  fwSharedFlash.value = true
  fwFlashTimer = window.setTimeout(() => {
    fwSharedFlash.value = false
    fwFlashTimer = null
  }, 700)
}

function splitFwState() {
  if (fwPhase.value >= 1) return
  fwPhase.value = 1
}

function shareFwState() {
  if (fwPhase.value !== 1) return
  fwPhase.value = 2
  flashFwShared()
}

function moveFwTreeA() {
  if (fwPhase.value < 2) return
  fwMoveIdx.value = (fwMoveIdx.value + 1) % FW_POSITIONS.length
  const p = FW_POSITIONS[fwMoveIdx.value]
  fwTreeA.x = p.x
  fwTreeA.y = p.y
  fwMoved.value++
  flashFwShared()
}

function resetFwSplit() {
  clearFwFlashTimer()
  fwSharedFlash.value = false
  fwPhase.value = 0
  fwMoved.value = 0
  fwMoveIdx.value = 0
  fwTreeA.x = 120
  fwTreeA.y = 240
  fwTreeA.hp = 100
}

onUnmounted(() => {
  stopFwTimer()
  clearFwFlashTimer()
})
</script>

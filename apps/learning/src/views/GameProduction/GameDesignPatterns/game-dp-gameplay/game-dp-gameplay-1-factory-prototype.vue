<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">工厂与原型：敌人 / 技能 / 子弹生成</h1>
          <p class="text-sm text-slate-500 mt-1">把「创建什么」和「怎么创建」分开：简单工厂 / 工厂方法 / 抽象工厂、原型克隆与场景模板，让生成器可扩展、可配置、可池化</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 玩法与内容 · 1/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要工厂与原型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要工厂与原型：创建与配置分离
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 游戏里绝大多数对象都不是在「编辑期」准备好，而是在<strong>运行时不断冒出来</strong>的：刷怪器按波次生成敌人、武器每 0.1 秒打出一发子弹、技能书解锁新技能、Boss 死亡掉落装备。 如果每个调用点都自己写一遍「加载场景 → 实例化 → 找子节点 → 填数值 → 设置位置 → 加入场景树」，很快会出现三类问题： </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>创建逻辑散落</strong>：加一个「精英史莱姆」要改刷怪器、Boss 召唤、训练场、存档恢复等好几处代码，漏一处就是 bug。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>创建与数据耦合</strong>：数值写死在生成代码里，策划想调血量/速度就必须改代码、重新构建。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>难以复用与优化</strong>：每次都是新的节点，后续想接对象池、做预热、做单元测试都被打散在各个调用点。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed"> 这一篇讲的两个模式，正好对应创建问题的两个方向：<strong>工厂（Factory）</strong>负责「<em>怎么造</em>」——选择类型、实例化场景、装配依赖、注入参数； <strong>原型（Prototype）</strong>负责「<em>照着一个现成模板复制</em>」——跳过昂贵的初始化，只改差异字段。 二者共同的核心原则是<strong>把「创建/配置」从使用方剥离出去</strong>： </p>

        <div class="mb-4">
          <Code language="text" :code="createSeparationDiagram" title="🧭 创建与使用分离" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 调用方只需要说「给我一个<strong>史莱姆</strong>，放在坐标 (120, 0)」，不需要知道它用哪个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code>、 脚本挂在哪个节点、血量初始值是多少、要不要先加载配置表。这些细节全部收进工厂或模板里。 </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 工厂就像<strong>餐厅点餐</strong>：你只说「来一份宫保鸡丁」，不需要进厨房告诉厨师先切鸡丁还是先热油，也不用关心配方表放在哪——厨房（工厂）负责按菜单（配置）做出来。 原型就像<strong>连锁店的招牌菜模板</strong>：总店把标准做法定好，分店要「加辣版」时不是从零研发，而是复制标准配方再改一项，模板本身不被改动。 </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 工厂就像前端的<strong>组件工厂函数</strong>或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">h(Component, props)</code>：调用方只传「要什么 + 参数」，不关心内部怎么挂载 DOM、怎么绑事件； <code class="bg-purple-100 px-1 rounded text-xs font-mono">document.createElement("div")</code> 的标签名分发也是简单工厂。 原型则像 JS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone(obj)</code>（深拷贝）对比 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&#123; ...obj &#125;</code>（浅拷贝）——一眼能看出「引用共享」的坑。 </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 工厂在 Go 里随处可见：<code class="bg-teal-100 px-1 rounded text-xs font-mono">http.NewRequest</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">sql.Open</code>、以及各种 <code class="bg-teal-100 px-1 rounded text-xs font-mono">NewUserService(deps...)</code> 构造函数——把装配依赖集中到一处。 Go 的「函数式选项」<code class="bg-teal-100 px-1 rounded text-xs font-mono">NewXxx(WithTimeout(...), WithLogger(...))</code> 就是<strong>带参数工厂</strong>的典型。 原型在 Go 里相当于结构体值拷贝：<code class="bg-teal-100 px-1 rounded text-xs font-mono">b := a</code> 会复制字段，但 <code class="bg-teal-100 px-1 rounded text-xs font-mono">slice</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">map</code> 底层仍然共享，深拷贝必须手写——和 C# 浅拷贝的坑一模一样。 </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>什么时候该抽工厂？看两个信号：① 同一个「加载 + 实例化 + 配置」序列在项目里出现<strong>两次以上</strong>；② 新增一种敌人/子弹/技能时，你需要在<strong>多个 if-else 或 switch</strong> 里同步加分支。满足任意一条，就值得把创建过程收口。 </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：工厂不是上帝类</strong><br/> 工厂只负责「创建与装配」，不要顺手把 AI 更新、掉落结算、音效播放也塞进来。若只有一两种对象、创建过程只有一行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">scene.Instantiate()</code>，直接调用反而更清晰；模式是用来的消除重复与变化点，不是拿来炫技的。 </p>
        </aside>
      </section>

      <!-- 2. 三种工厂 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          简单工厂 / 工厂方法 / 抽象工厂：游戏里到底用哪个
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 「工厂」有三种常见形态，复杂度依次上升。游戏里它们不是互相替代，而是<strong>按变化维度选型</strong>：是按种类分发（简单工厂）、按上下文决定造什么（工厂方法），还是按主题成套生产（抽象工厂）。 </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">形态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结构</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏中的典型场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代价</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">简单工厂</td>
                <td class="px-4 py-2 border border-slate-200">一个工厂类集中决定返回哪种产品（switch / 字典 / 数据表）</td>
                <td class="px-4 py-2 border border-slate-200">按 <code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyKind</code> 生成敌人；按武器 id 生成子弹；按技能 id 生成技能配置</td>
                <td class="px-4 py-2 border border-slate-200">新增种类要改工厂（违反开闭）；适合种类稳定或配合注册表</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂方法</td>
                <td class="px-4 py-2 border border-slate-200">基类声明 <code class="bg-slate-100 px-1 rounded text-xs font-mono">CreateEnemy()</code>，由子类决定具体产品</td>
                <td class="px-4 py-2 border border-slate-200">不同关卡/模式的刷怪器：<code class="bg-slate-100 px-1 rounded text-xs font-mono">ForestSpawner</code> 生成森林怪，<code class="bg-slate-100 px-1 rounded text-xs font-mono">BossSpawner</code> 生成 Boss 与小怪组合</td>
                <td class="px-4 py-2 border border-slate-200">每多一种上下文就多一个子类，容易类爆炸</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">抽象工厂</td>
                <td class="px-4 py-2 border border-slate-200">一个接口生产<strong>一整套相关产品</strong>（敌人 + 子弹 + 掉落 + 特效）</td>
                <td class="px-4 py-2 border border-slate-200">主题/生物群系切换：雪原套件（冰敌、冰弹、冰晶掉落）、火山套件（火敌、火箭、熔岩掉落）</td>
                <td class="px-4 py-2 border border-slate-200">接口重、样板多；小项目容易过度设计</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 在 Godot C# 里，<strong>「产品」常常已经由场景（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code>）承载了一部分</strong>：节点的层级、碰撞体、动画、脚本都在编辑器里搭好了。 因此工厂往往不需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 具体类，而是「选对场景 + 注入配置 + 入树」。这让简单工厂 + 注册表/数据表成为最实用的默认选择。 </p>

        <div class="mb-4">
          <Code language="text" :code="factoryMethodDiagram" title="🧭 工厂方法 vs 抽象工厂（示意）" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>简单工厂</strong>：产品种类少、创建步骤集中——一个静态类或实例类就够；配合字典把「种类 → 创建函数 / 配置」表驱动化，扩展性立刻上一个台阶。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工厂方法</strong>：当「造什么」随<strong>子类/关卡</strong>变化，且创建过程还有模板步骤（先选点、再生成、再播特效）时，把变化点留给子类重写。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>抽象工厂</strong>：当多类产品必须<strong>成套搭配</strong>（冰系敌人配冰系子弹配冰系掉落）时，用它保证风格一致、切换主题只需换一个工厂实例。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：先问「变化的是种类还是主题」</strong><br/> 如果只是不断新增敌人种类，别急着上抽象工厂——用「数据表 + 简单工厂/注册表」通常更轻。 反过来，如果每种主题都要把敌人、子弹、UI 皮肤成套替换，却用一堆 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (theme == ...)</code> 分散判断，就值得抽象工厂。 </p>
        </aside>
      </section>

      <!-- 3. 示例1 敌人工厂 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          示例 1：Godot C# 敌人工厂（按枚举 + 数据生成）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 目标：关卡脚本只调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyFactory.Spawn(EnemyKind.Golem, pos, this)</code>， 就能得到一只完成了场景实例化、数值注入、加入场景树的敌人。我们把职责拆成三层：<strong>配置数据</strong>（是什么）、<strong>敌人脚本</strong>（怎么表现）、<strong>工厂</strong>（怎么创建并装配）。 </p>

        <p class="text-slate-600 mb-2 leading-relaxed">第一层：纯数据 + 枚举，未来可轻松替换成策划可编辑的 Resource / JSON。</p>
        <div class="mb-4">
          <Code language="csharp" :code="enemyConfigCode" title="EnemyConfig.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">第二层：敌人节点脚本。它只接收配置并做自己的事，<strong>不负责创建别的对象</strong>。</p>
        <div class="mb-4">
          <Code language="csharp" :code="enemyCode" title="Enemy.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">第三层：工厂。用一张「枚举 → 配置」表把分支消掉，生成时实例化场景、注入数据、入树、设置位置。</p>
        <div class="mb-4">
          <Code language="csharp" :code="enemyFactoryCode" title="EnemyFactory.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">关卡脚本里的调用就变得非常干净：</p>
        <div class="mb-4">
          <Code language="csharp" :code="enemyFactoryUsageCode" title="LevelSpawner.cs（调用方）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后 Output 输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="enemyFactoryOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 这个例子值得注意的设计点： </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>表驱动替代 if-else</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;EnemyKind, EnemyConfig&gt;</code> 让「新增敌人」变成加一条数据；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Spawn</code> 一行都不用改。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>配置注入而非硬编码</strong>：血量、速度、伤害来自 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyConfig</code>，敌人脚本不认识任何具体种类，同一个脚本可以复用给所有敌人。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>先 AddChild 再设 GlobalPosition</strong>：节点进树后才有完整的全局变换；若先设位置再挂到带缩放的父节点下，容易出现偏移。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>未注册立即报错</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TryGetValue</code> 失败抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ArgumentException</code>，比生成一个空节点或默默消失更容易定位问题。</span></li>
        </ol>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>工厂里尽量<strong>不保存运行时状态</strong>（用静态只读表即可）；如果配置表来自资源加载，提供显式的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Configure(...)</code> 初始化入口并校验重复/缺失 id，让加载失败在启动阶段暴露，而不是在战斗中途才炸。 </p>
        </aside>
      </section>

      <!-- 4. 原型模式 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          原型模式：克隆模板对象，跳过重复初始化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 工厂解决了「选类型 + 装配」，但有两类场景工厂也会显得沉重：<strong>初始化成本高</strong>（要读配置、解析曲线、建子节点、连信号、校验数据）或<strong>实例之间 90% 相同</strong>（只差等级、皮肤、少量数值）。 这时更自然的做法是：<strong>先做一个模板对象，之后都从它克隆</strong>——这就是原型模式。克隆的是对象本身，不再走一遍完整构造流程。 </p>

        <p class="text-slate-600 mb-4 leading-relaxed"> 在 Godot C# 里，「原型」有三种常见载体，分别对应不同层次的克隆： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">克隆什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意事项</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景模板（预制体）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code></td>
                <td class="px-4 py-2 border border-slate-200">整个节点树 + 脚本 + 序列化属性</td>
                <td class="px-4 py-2 border border-slate-200">编辑器里可视化搭建；实例化后脚本 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 才执行；适合子弹、敌人、特效</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运行时节点克隆</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">node.Duplicate(flags)</code></td>
                <td class="px-4 py-2 border border-slate-200">已有运行时节点的子树（含当前状态）</td>
                <td class="px-4 py-2 border border-slate-200">默认只做浅拷贝式复制；新节点不在场景树中，需手动改名/加回树；信号连接默认不复制</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据/配置对象克隆</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource.Duplicate(true)</code> / 自定义 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Clone()</code></td>
                <td class="px-4 py-2 border border-slate-200">数值、数组、内嵌子资源</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Duplicate(false)</code>（默认）不复制子资源；C# 普通容器可能仍需手动深拷贝</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 原型模式最典型的用法是配一个<strong>原型注册表</strong>：启动时加载模板并注册，运行时按 id 请求——注册表永远返回克隆，<strong>模板本身只读</strong>。 </p>

        <div class="mb-4">
          <Code language="text" :code="prototypeFlow" title="🧭 原型克隆流程" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 原型克隆就像前端<strong>把一份默认配置对象当模板</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">const preset = &#123; theme: "dark", plugins: ["a"] &#125;</code>。 直接 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Object.assign(&#123;&#125;, preset)</code> 或展开运算符是<strong>浅拷贝</strong>，两个对象的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">plugins</code> 指向同一个数组，改一个全遭殃；要用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone(preset)</code> 才是深拷贝。 另外，编辑器里的「预设模板」也像前端的组件模板/脚手架。 </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 原型 ≈ Go 里「从一份初始化好的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Config</code> 结构体复制出一份再改几项」。值赋值 <code class="bg-teal-100 px-1 rounded text-xs font-mono">cfg2 := cfg1</code> 会复制整块结构，但结构体里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">slice</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">map</code>、指针字段依然指向同一份底层数据； 想彻底隔离必须手动 <code class="bg-teal-100 px-1 rounded text-xs font-mono">append([]T(nil), s...)</code>、重新 <code class="bg-teal-100 px-1 rounded text-xs font-mono">make(map)</code>。这和 Godot <code class="bg-teal-100 px-1 rounded text-xs font-mono">Duplicate()</code> 的深浅拷贝语义正好对应。 </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：模板必须是「只读」的</strong><br/> 原型模式最大的风险不是克隆本身，而是<strong>有人拿到了模板引用并直接修改它</strong>。一旦模板被污染，之后所有克隆都会带上脏数据，而且问题往往在很久以后才暴露。 所以注册表只对外暴露 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Create()</code>，不提供 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetTemplate()</code>；或者在模板加载后做只读标记/深拷贝存库。 </p>
        </aside>
      </section>

      <!-- 5. 示例2 技能配置克隆 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          示例 2：原型克隆技能配置（Resource + 深拷贝 + 防污染）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 技能配置是原型模式的经典场景：一个技能有基础伤害、每级成长、冷却、标签、解锁条件、可能还内嵌伤害曲线等子资源。玩家升级时不需要重新读 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 并解析一遍，只需要从模板克隆后套用等级公式即可。 </p>

        <p class="text-slate-600 mb-2 leading-relaxed">第一份代码：可克隆的技能资源。</p>
        <div class="mb-4">
          <Code language="csharp" :code="skillConfigCode" title="SkillConfig.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">第二份代码：原型注册表 + 使用方。注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Create</code> 返回的永远是克隆，且等级差异只作用在副本上。</p>
        <div class="mb-4">
          <Code language="csharp" :code="skillPrototypeCode" title="SkillPrototypeRegistry.cs" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="skillPrototypeUsageCode" title="SkillBook.cs（使用方）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">假设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fireball.tres</code> 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseDamage=12</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamagePerLevel=6</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Tags=["fire"]</code>，运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="skillPrototypeOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code></strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource.Duplicate()</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">subresources</code> 参数默认是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">false</code>，内嵌的曲线、材质等子资源仍然共享；传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code> 才会递归复制。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么还要手动复制 Tags</strong>：内嵌资源与 C# 侧导出容器的复制行为容易随类型/版本产生差异，对可变容器显式再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 一次，成本极低，语义最稳。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>等级公式放在工厂/注册表</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseDamage + DamagePerLevel * (level - 1)</code> 是「从模板生成实例」时的差异计算；若以后改成曲线表，只改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Create</code>，技能配置本身不关心等级。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果原型配置来自 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.tres</code> 且运行时<strong>完全只读</strong>，其实可以不用克隆——直接共享只读数据（类似享元）。只有在需要「每个实例拥有不同的可变配置」时才克隆，避免无意义的拷贝开销。 </p>
        </aside>
      </section>

      <!-- 6. 示例3 FactoryRegistry -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          示例 3：简单 FactoryRegistry（注册表替代 if-else）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 当种类会持续增长（步枪、激光、霰弹、追踪弹、Boss 弹幕……），一个集中的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if/switch</code> 工厂迟早要频繁修改。更可扩展的做法是<strong>注册表工厂</strong>： 把「id → 创建函数」放进字典，各系统启动时自行注册；新增一种武器只需要注册一行，中央工厂的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Create</code> 永远不用改。这就是「<strong>带参数工厂</strong> + 函数委托」的组合。 </p>

        <p class="text-slate-600 mb-2 leading-relaxed">子弹节点（被创建的产品）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="registryBulletCode" title="Bullet.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">注册表：内部是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id → Func&lt;Vector2, Vector2, float, Node2D&gt;</code>，创建参数全部显式传入，不依赖任何全局状态。</p>
        <div class="mb-4">
          <Code language="csharp" :code="projectileRegistryCode" title="ProjectileRegistry.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">使用方：启动时注册场景型与代码生成型工厂；发射时按 id 调用。</p>
        <div class="mb-4">
          <Code language="csharp" :code="playerGunCode" title="PlayerGun.cs（使用方）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行并依次发射两发不同武器，Output：</p>
        <div class="mb-4">
          <Code language="bash" :code="registryOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注册方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">PackedScene 包装</td><td class="px-4 py-2 border border-slate-200">美术/策划要在编辑器里调的场景对象</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RegisterScene("rifle", BulletScene)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">委托 / 闭包</td><td class="px-4 py-2 border border-slate-200">纯代码生成、变体多但结构简单</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Register("laser", (pos, dir, dmg) =&gt; ...)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原型克隆</td><td class="px-4 py-2 border border-slate-200">初始化昂贵、彼此只差少量配置</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Register("fireball", template)</code></td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给注册表加一个「启动自检」：启动时由各模块注册，随后调用一次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Validate(requiredIds)</code> 确认关键 id 都存在；重复注册时选择「报错」或「显式覆盖并打日志」，别让静默覆盖埋雷。 </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 注册表工厂很像前端<strong>路由/组件注册表</strong>：<code class="bg-purple-100 px-1 rounded text-xs font-mono">const map = &#123; alert: AlertModal, confirm: ConfirmModal &#125;</code>， 或者策略映射 <code class="bg-purple-100 px-1 rounded text-xs font-mono">handlers[event.type](payload)</code>——把「分支」变成「查表」，新增只要注册。 </p>
        </aside>
      </section>

      <!-- 7. 预制体与对象池衔接 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          场景预制体 + 工厂 + 对象池：三者如何衔接
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 在 Godot 里，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code> 就是「预制体」：它像前端的组件模板、Unity 的 Prefab，把节点树、脚本、资源引用打包成一个可反复实例化的模板对象。 工厂和它并不是竞争关系——<strong>PackedScene 是工厂手里的「产品蓝图」，也是原型模式在场景层的体现</strong>。三者协作关系可以记成一句话： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">回答的问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在代码中的位置</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">PackedScene / 原型模板</td><td class="px-4 py-2 border border-slate-200">「长什么样、挂什么脚本、有哪些子节点」</td><td class="px-4 py-2 border border-slate-200">编辑器里搭建的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.tscn</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">.tres</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Factory / 注册表</td><td class="px-4 py-2 border border-slate-200">「按 id 选哪个模板、带什么参数、怎么注入」</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ProjectileRegistry</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyFactory</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Object Pool</td><td class="px-4 py-2 border border-slate-200">「什么时候新建、什么时候复用、怎么重置」</td><td class="px-4 py-2 border border-slate-200">下一节 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ObjectPool&lt;T&gt;</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">BulletPool</code></td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 当高频对象接入对象池后，调用链会变成「工厂决定要不要创建，池决定复用哪一个」： </p>

        <div class="mb-4">
          <Code language="text" :code="factoryPoolFlow" title="🧭 工厂 + 对象池协作流程" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 要让工厂和对象池顺畅衔接，关键是<strong>区分「创建期参数」和「复用期参数」</strong>：对象池里的实例不应该靠构造函数/new 传参，而是统一用重置协议（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Init</code>）接收本轮参数。 工厂对外暴露的「带参数」接口可以统一成一个参数对象： </p>

        <div class="mb-4">
          <Code language="csharp" :code="spawnParamsCode" title="SpawnParams.cs（参数对象示意）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工厂签名显式化</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Spawn(string id, in SpawnParams p, Node parent)</code> 比无参 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Spawn()</code> 更可控；位置、方向、伤害、变体全部写进参数对象，方便日志与测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>池优先，工厂兜底</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (pool.TryRent(out var obj))</code> 命中就复用；未命中再由工厂的创建函数实例化。工厂仍掌握「怎么造」，池掌握「造不造」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重置与注入同一处完成</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn(in SpawnParams)</code> 必须覆盖<strong>所有可变字段</strong>（速度、颜色、穿透次数、计时器、信号订阅…），否则复用时会带上上一发的残留。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要按种类开多个池</strong>：一个子弹池搭配不同配置/原型即可；用参数对象或共享只读配置（享元）驱动差异，池的利用率更高。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 这个「工厂 + 池」组合对应 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">Get()</code> 命中就复用，没命中调用你提供的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">New</code>（这就是工厂函数）， 用完 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Put()</code> 归还但<strong>不会自动清空字段</strong>——游戏里同样必须显式 Reset。区别是 Go 的池可被 GC 清空，游戏池通常由关卡/场景显式管理生命周期。 </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>对象池的完整实现、三段式协议（取 / 用 / 还）、预热与上限会在<Link :route="'game-dp-gameplay-2-object-pool'" text="下一节：对象池与享元" animation="none" size="small" class="p-0! text-blue-700! font-medium! underline! bg-transparent! border-none! inline!" />里展开。本节只需要记住：<strong>工厂管创建与装配，池管复用与生命周期</strong>，两者通过显式的参数对象与重置协议解耦。 </p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误：工厂与原型最容易踩的四个坑
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 1：工厂里写死 if-else 链，新增类型就要改工厂</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 一小段 switch 并不可怕，可怕的是它在多个工厂里重复、并且每加一种敌人/子弹就要改一遍所有分支，分支之间还容易复制粘贴漏改。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeIfElseCode" title="❌ 写死分支的工厂" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed"> 改法：用字典表驱动或注册表工厂（示例 1 / 示例 3），新增只需加数据或注册一行；分支的「差异」变成「数据/函数引用的差异」。 </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 2：共享 Resource 被原地修改（模板污染）</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 直接改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load&lt;SkillConfig&gt;()</code> 或注册表里的模板对象，会污染后续所有克隆；更隐蔽的是：编辑器里加载的 Resource 缓存在 Godot 中是共享实例，别处也可能拿到同一个对象。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeSharedResourceCode" title="❌ 原地修改模板 vs ✅ 先克隆" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 3：克隆做成浅拷贝，可变容器仍然共享</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 无论是手写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code> 时直接赋值引用，还是调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource.Duplicate()</code> 忘了传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code>，都会出现「改了副本，模板/另一个副本也变了」的幽灵 bug。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeShallowCopyCode" title="❌ 浅拷贝 vs ✅ 深拷贝" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：深浅拷贝要逐字段检查</strong><br/> C# 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">class</code> 赋值永远是引用拷贝；<code class="bg-amber-100 px-1 rounded text-xs font-mono">record</code> 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">with</code> 也是浅拷贝（List、数组、其他对象引用仍然共享）； <code class="bg-amber-100 px-1 rounded text-xs font-mono">MemberwiseClone()</code> 同理。只要字段里有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Array</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Dictionary</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Resource</code>、事件订阅，就要逐个确认是否需要新建一份。 </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 4：工厂隐藏依赖全局状态</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 工厂内部偷偷读单例（当前关卡、当前波次、玩家等级）、系统时间、全局随机数，调用方看起来只传了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">kind</code>，实际结果却取决于「现在是什么时候」。 这会让生成结果不可复现、测试困难，还会在存档恢复/回放/联机时出大问题。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeGlobalStateCode" title="❌ 隐式依赖全局状态 vs ✅ 显式传参" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：什么该由工厂决定，什么该由调用方传</strong><br/> 模板自带的数据（血量、贴图、场景路径）由工厂从配置表读取；<strong>随上下文变化的参数</strong>（生成位置、朝向、等级、伤害加成、随机种子、父节点）必须由调用方显式传入。 如果工厂需要随机，就传入 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 或种子，便于回放与测试复现。 </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 工厂读全局状态就像前端组件内部偷偷读 <code class="bg-purple-100 px-1 rounded text-xs font-mono">window.location</code> 或全局 store——单看 props 完全猜不出渲染结果，测试时还得 mock 一堆全局对象。 显式传参则像把依赖作为 props / 参数注入，纯函数式的创建逻辑最稳。 </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结：什么时候用工厂，什么时候用原型
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">理由</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">按种类生成少量对象</td><td class="px-4 py-2 border border-slate-200">简单工厂 + 数据表</td><td class="px-4 py-2 border border-slate-200">集中、直观，改表即可扩展</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">种类持续增多、多系统各自注册</td><td class="px-4 py-2 border border-slate-200">FactoryRegistry（字典/委托）</td><td class="px-4 py-2 border border-slate-200">中央工厂不改动，符合开闭</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">创建逻辑随关卡/模式变化</td><td class="px-4 py-2 border border-slate-200">工厂方法（子类重写）</td><td class="px-4 py-2 border border-slate-200">把变化点留给子类，模板步骤复用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">多类产品成套搭配/切换主题</td><td class="px-4 py-2 border border-slate-200">抽象工厂</td><td class="px-4 py-2 border border-slate-200">保证产品家族风格一致</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">初始化昂贵、实例只差少量字段</td><td class="px-4 py-2 border border-slate-200">原型克隆（Duplicate / Clone）</td><td class="px-4 py-2 border border-slate-200">跳过重复初始化，模板只读</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">编辑器搭好的节点树要反复生成</td><td class="px-4 py-2 border border-slate-200">PackedScene + 工厂注入参数</td><td class="px-4 py-2 border border-slate-200">场景即原型，代码管配置与参数</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>创建与配置分离</strong>：调用方只说「要什么 + 参数」；工厂/模板负责「怎么造 + 默认值是什么」。这是所有工厂与原型技巧的共同底层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用查表代替分支</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;K, Config&gt;</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary&lt;K, Func&lt;...&gt;&gt;</code> 让新增类型变成加数据/注册，而不是改控制流。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模板只读、克隆返回</strong>：注册表不暴露模板引用；克隆时确认深拷贝边界（子资源、集合、事件）；每次生成结束检查模板是否被意外修改。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>参数显式、随机可复现</strong>：上下文相关的值都走参数对象；随机数由调用方传入或记录种子；工厂本身不读全局单例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为池化留好接口</strong>：创建与重置分离；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn</code> 覆盖全部可变字段，为下一节对象池与享元铺路。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给每个工厂/原型注册表写一条「新增一种对象需要改哪些地方」的检查清单——理想答案是「只加一行配置/注册」。如果答案是「改三个文件」，说明抽象还不到位；如果新增只需要加数据，就已经达到数据驱动的内容生产状态。 </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节 <Link :route="'game-dp-gameplay-2-object-pool'" text="对象池与享元" animation="none" size="small" class="p-0! text-blue-700! font-medium! underline! bg-transparent! border-none! inline!" /> 会深入讲「什么时候不该创建」和「同类型数据如何共享」：本篇的工厂负责造，下一篇负责复用与去重，两者组合就是高性能生成器的完整拼图。 </p>
        </aside>

        <p class="text-slate-600 leading-relaxed"> 下一节我们把视角从「创建」转到「复用」：高频生成的子弹/敌人如何通过对象池避免反复实例化与 GC 尖刺，以及共享不可变数据时享元模式的分工。 </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-decouple-4-sandbox-typeobject'" text="← 上一节：子类沙箱与类型对象" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-gameplay-2-object-pool'" text="下一节：对象池与享元 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: 'sec-1', name: '为什么需要工厂与原型' },
  { id: 'sec-2', name: '简单 / 方法 / 抽象工厂' },
  { id: 'sec-3', name: '示例：Godot 敌人工厂' },
  { id: 'sec-4', name: '原型模式：克隆模板' },
  { id: 'sec-5', name: '示例：技能配置克隆' },
  { id: 'sec-6', name: '示例：FactoryRegistry' },
  { id: 'sec-7', name: '预制体与对象池衔接' },
  { id: 'sec-8', name: '常见错误' },
  { id: 'sec-9', name: '小结' },
]

// 1. 创建与配置分离示意
const createSeparationDiagram = `调用方（关卡 / 武器 / 技能书）
  │  只表达意图：Spawn(EnemyKind.Golem, pos) / Fire("rifle", dir)
  ▼
┌───────────────────────────── 工厂 / 原型注册表 ─────────────────────────────┐
│  选模板：PackedScene / SkillConfig / 配置表条目                              │
│  实例化：scene.Instantiate() / Duplicate(true) / 自定义构造                   │
│  注入配置：Init(config) / ResetForSpawn(params)                              │
│  入树与定位：parent.AddChild(node); node.GlobalPosition = pos                │
└────────────────────────────────────────────────────────────────────────────┘
  ▼
得到「可直接使用」的对象（敌人 / 子弹 / 技能实例）

分离前：调用方 = 选类型 + 加载场景 + 设属性 + 入树 + 定位（重复且易漏）
分离后：调用方 = 意图 + 参数；工厂 = 装配；配置/原型 = 数据与默认值`

// 2. 工厂方法 / 抽象工厂示意
const factoryMethodDiagram = `【工厂方法】变化点在「子类重写创建哪一类产品」
EnemySpawner (abstract)
  ├─ CreateEnemy() : Enemy           ← 子类只重写这一处
  └─ SpawnWave(count)                ← 模板步骤：选点 → CreateEnemy → 入树
        ├─ ForestSpawner.CreateEnemy() → Slime / Bat
        └─ BossSpawner.CreateEnemy()   → Golem + 精英小怪

【抽象工厂】变化点在「整套产品家族」
IWorldFactory
  ├─ CreateEnemy()  : Enemy
  ├─ CreateBullet() : Bullet
  └─ CreateDrop()   : Pickup
SnowWorldFactory   → IceEnemy  + IceBullet  + IceCrystal
VolcanoWorldFactory→ FireEnemy + FireBullet + MagmaShard`

// 3. 示例 1：EnemyConfig.cs
const enemyConfigCode = `using Godot;

public enum EnemyKind
{
    Slime,
    Bat,
    Golem,
}

// 纯数据配置：描述「敌人长什么样、数值是多少」，不包含创建逻辑
public sealed class EnemyConfig
{
    public EnemyKind Kind { get; init; }
    public string DisplayName { get; init; } = "";
    public PackedScene Scene { get; init; } = null!;
    public float MaxHp { get; init; }
    public float MoveSpeed { get; init; }
    public float Damage { get; init; }
}`

// 3. 示例 1：Enemy.cs
const enemyCode = `using Godot;

public partial class Enemy : CharacterBody2D
{
    public EnemyConfig Config { get; private set; } = null!;
    public float Hp { get; private set; }

    // 只接收配置并应用；创建其他对象交给工厂，AI 交给后续章节
    public void Init(EnemyConfig config)
    {
        Config = config;
        Hp = config.MaxHp;
    }

    public override void _PhysicsProcess(double delta)
    {
        var player = GetTree().GetFirstNodeInGroup("player") as Node2D;
        if (player == null)
            return;

        Vector2 dir = (player.GlobalPosition - GlobalPosition).Normalized();
        Velocity = dir * Config.MoveSpeed;
        MoveAndSlide();
    }
}`

// 3. 示例 1：EnemyFactory.cs
const enemyFactoryCode = `using Godot;
using System;
using System.Collections.Generic;

public static class EnemyFactory
{
    // 枚举 → 配置表：新增敌人只需加一行，Spawn 本身永远不用改
    private static readonly Dictionary<EnemyKind, EnemyConfig> Table = new()
    {
        [EnemyKind.Slime] = new EnemyConfig
        {
            Kind = EnemyKind.Slime,
            DisplayName = "史莱姆",
            Scene = GD.Load<PackedScene>("res://scenes/enemies/slime.tscn"),
            MaxHp = 30f,
            MoveSpeed = 60f,
            Damage = 5f,
        },
        [EnemyKind.Bat] = new EnemyConfig
        {
            Kind = EnemyKind.Bat,
            DisplayName = "蝙蝠",
            Scene = GD.Load<PackedScene>("res://scenes/enemies/bat.tscn"),
            MaxHp = 20f,
            MoveSpeed = 140f,
            Damage = 4f,
        },
        [EnemyKind.Golem] = new EnemyConfig
        {
            Kind = EnemyKind.Golem,
            DisplayName = "石魔像",
            Scene = GD.Load<PackedScene>("res://scenes/enemies/golem.tscn"),
            MaxHp = 300f,
            MoveSpeed = 25f,
            Damage = 18f,
        },
    };

    public static Enemy Spawn(EnemyKind kind, Vector2 position, Node parent)
    {
        if (!Table.TryGetValue(kind, out EnemyConfig? config))
            throw new ArgumentException($"未注册的敌人类型: {kind}", nameof(kind));

        // 1) 按配置里的场景模板实例化（场景 = 预制体/原型）
        Enemy enemy = config.Scene.Instantiate<Enemy>();
        // 2) 注入配置数据
        enemy.Init(config);
        // 3) 入树后再设置全局位置，避免受父节点变换影响
        parent.AddChild(enemy);
        enemy.GlobalPosition = position;

        GD.Print($"[EnemyFactory] 生成 {config.DisplayName} hp={config.MaxHp:F0} speed={config.MoveSpeed:F0} pos={position}");
        return enemy;
    }
}`

// 3. 示例 1：调用方
const enemyFactoryUsageCode = `using Godot;

public partial class LevelSpawner : Node2D
{
    public override void _Ready()
    {
        // 调用方只需要知道「要什么 + 在哪」
        EnemyFactory.Spawn(EnemyKind.Slime, new Vector2(120f, 0f), this);
        EnemyFactory.Spawn(EnemyKind.Golem, new Vector2(480f, 0f), this);
    }
}`

// 3. 示例 1：输出
const enemyFactoryOutput = `[EnemyFactory] 生成 史莱姆 hp=30 speed=60 pos=(120, 0)
[EnemyFactory] 生成 石魔像 hp=300 speed=25 pos=(480, 0)`

// 4. 原型流程
const prototypeFlow = `启动阶段（一次性）
  加载模板：GD.Load<SkillConfig>("res://data/skills/fireball.tres")
  注册模板：registry.Register(template)      ← 模板只读保存

运行阶段（每次请求）
  registry.Create("fireball", level=5)
    ├─ 1. 查表找到 template
    ├─ 2. template.Clone()  → Duplicate(true) + 手动深拷贝集合
    ├─ 3. 按 level 只改副本的差异字段（伤害成长等）
    └─ 4. 返回 clone；template 从未被修改`

// 5. 示例 2：SkillConfig.cs
const skillConfigCode = `using Godot;

public partial class SkillConfig : Resource
{
    [Export] public string Id { get; set; } = "";
    [Export] public string DisplayName { get; set; } = "";
    [Export] public float BaseDamage { get; set; } = 10f;
    [Export] public float DamagePerLevel { get; set; } = 4f;
    [Export] public float Cooldown { get; set; } = 1.0f;
    [Export] public Godot.Collections.Array<string> Tags { get; set; } = new();

    // 原型克隆：从当前对象复制一份，模板本身保持不变
    public SkillConfig Clone()
    {
        // 参数 true = 递归复制内嵌的子资源（如 Curve、材质、子 Resource）
        var copy = (SkillConfig)Duplicate(true);

        // 可变容器显式再复制一次，避免任何隐式共享
        copy.Tags = (Godot.Collections.Array<string>)Tags.Duplicate(true);
        return copy;
    }
}`

// 5. 示例 2：SkillPrototypeRegistry.cs
const skillPrototypeCode = `using Godot;
using System;
using System.Collections.Generic;

// 原型注册表：只保管模板，对外永远返回克隆
public sealed class SkillPrototypeRegistry
{
    private readonly Dictionary<string, SkillConfig> _templates = new();

    public void Register(SkillConfig template)
    {
        if (string.IsNullOrWhiteSpace(template.Id))
            throw new ArgumentException("模板必须设置 Id", nameof(template));

        _templates[template.Id] = template;
    }

    public SkillConfig Create(string id, int level)
    {
        if (!_templates.TryGetValue(id, out SkillConfig? template))
            throw new KeyNotFoundException($"未注册的技能模板: {id}");

        SkillConfig clone = template.Clone();

        // 等级成长只作用在副本上，模板保持原样
        clone.BaseDamage = template.BaseDamage + template.DamagePerLevel * (level - 1);
        return clone;
    }
}`

// 5. 示例 2：使用方
const skillPrototypeUsageCode = `using Godot;

public partial class SkillBook : Node
{
    private readonly SkillPrototypeRegistry _registry = new();

    public override void _Ready()
    {
        // fireball.tres: BaseDamage=12, DamagePerLevel=6, Tags=["fire"]
        var fireball = GD.Load<SkillConfig>("res://data/skills/fireball.tres");
        _registry.Register(fireball);

        SkillConfig lv1 = _registry.Create("fireball", 1);
        SkillConfig lv5 = _registry.Create("fireball", 5);
        lv5.Tags.Add("burn"); // 只改 Lv5 副本

        GD.Print($"火球 Lv1: damage={lv1.BaseDamage:F0} tags={string.Join(",", lv1.Tags)}");
        GD.Print($"火球 Lv5: damage={lv5.BaseDamage:F0} tags={string.Join(",", lv5.Tags)}");
        GD.Print($"模板未被污染: tags={string.Join(",", fireball.Tags)}");
    }
}`

// 5. 示例 2：输出
const skillPrototypeOutput = `火球 Lv1: damage=12 tags=fire
火球 Lv5: damage=36 tags=fire,burn
模板未被污染: tags=fire`

// 6. 示例 3：Bullet.cs
const registryBulletCode = `using Godot;

public partial class Bullet : Area2D
{
    public float Speed { get; set; } = 600f;
    public Vector2 Direction { get; private set; } = Vector2.Right;
    public float Damage { get; private set; }

    // 创建参数的注入入口：不管是新实例还是池里取出的，都走这里
    public void Setup(Vector2 direction, float damage)
    {
        Direction = direction.Normalized();
        Damage = damage;
    }

    public override void _PhysicsProcess(double delta)
    {
        GlobalPosition += Direction * Speed * (float)delta;
    }
}`

// 6. 示例 3：ProjectileRegistry.cs
const projectileRegistryCode = `using Godot;
using System;
using System.Collections.Generic;

public sealed class ProjectileRegistry
{
    // key → 带参数的创建函数：位置、方向、伤害都在调用时显式传入
    private readonly Dictionary<string, Func<Vector2, Vector2, float, Node2D>> _factories = new();

    public void Register(string id, Func<Vector2, Vector2, float, Node2D> creator)
    {
        if (string.IsNullOrWhiteSpace(id))
            throw new ArgumentException("id 不能为空", nameof(id));

        _factories[id] = creator;
    }

    public bool Has(string id) => _factories.ContainsKey(id);

    // 便捷方法：把 PackedScene 包装成一个工厂
    public void RegisterScene(string id, PackedScene scene)
    {
        Register(id, (position, direction, damage) =>
        {
            var bullet = scene.Instantiate<Bullet>();
            bullet.GlobalPosition = position;
            bullet.Setup(direction, damage);
            return bullet;
        });
    }

    public Node2D Create(string id, Vector2 position, Vector2 direction, float damage)
    {
        if (!_factories.TryGetValue(id, out var creator))
            throw new KeyNotFoundException($"未注册的投射物: {id}");

        return creator(position, direction, damage);
    }
}`

// 6. 示例 3：PlayerGun.cs
const playerGunCode = `using Godot;

public partial class PlayerGun : Node2D
{
    [Export] public PackedScene BulletScene { get; set; } = null!;
    private readonly ProjectileRegistry _registry = new();

    public override void _Ready()
    {
        // 场景型工厂：美术/策划在编辑器里搭好的子弹场景
        _registry.RegisterScene("rifle", BulletScene);

        // 代码生成型工厂：不用单独做场景，也能注册进同一张表
        _registry.Register("laser", (position, direction, damage) =>
        {
            var bullet = new Bullet { Speed = 1200f };
            bullet.GlobalPosition = position;
            bullet.Setup(direction, damage);
            return bullet;
        });

        GD.Print("[PlayerGun] 注册武器: rifle, laser");
    }

    public void Fire(string weaponId, Vector2 direction, float damage)
    {
        Node2D projectile = _registry.Create(weaponId, GlobalPosition, direction, damage);
        AddChild(projectile);
        GD.Print($"[PlayerGun] 发射 {weaponId} -> {projectile.GetType().Name} 位置={projectile.GlobalPosition}");
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed("fire"))
            Fire("rifle", Vector2.Right, 10f);
    }
}`

// 6. 示例 3：输出
const registryOutput = `[PlayerGun] 注册武器: rifle, laser
[PlayerGun] 发射 rifle -> Bullet 位置=(100, 50)
[PlayerGun] 发射 laser -> Bullet 位置=(100, 50)`

// 7. 工厂 + 对象池流程
const factoryPoolFlow = `调用方（武器 / 刷怪器 / 技能）
  │  factory.Spawn("fireball", new SpawnParams(pos, dir, dmg), parent)
  ▼
Factory / Registry
  ├─ 1. 查表：找到 PackedScene 或原型模板（决定「怎么造」）
  ├─ 2. 若启用对象池：pool.TryRent(out obj)（决定「要不要造」）
  │       ├─ 命中 → 复用 obj
  │       └─ 未命中 → Instantiate() / Clone() 新建一个
  ├─ 3. obj.ResetForSpawn(in params)  ← 清零上一轮残留 + 写入本轮参数
  ├─ 4. parent.AddChild(obj)
  └─ 5. 交给玩法系统；结束后统一 pool.Return(obj)

核心分工：
  原型/场景 → 定义模板        工厂 → 选模板 + 注入参数
  对象池   → 管理生命周期（取 / 用 / 还）`

// 7. 参数对象
const spawnParamsCode = `using Godot;

// 一切「随调用变化」的创建参数都收进参数对象，工厂只从模板读静态配置
public readonly record struct SpawnParams(
    Vector2 Position,
    Vector2 Direction,
    float Damage,
    string Variant = "default");

// 工厂/生成服务可以围绕它设计统一接口（示意）
public interface ISpawner<out T> where T : Node2D
{
    T Spawn(string id, in SpawnParams p, Node parent);
}`

// 8. 错误 1：if-else 链
const mistakeIfElseCode = `// ❌ 每加一种类型都要改工厂，分支越长越容易漏改
public static Enemy Spawn(EnemyKind kind, Vector2 pos, Node parent)
{
    Enemy enemy;
    if (kind == EnemyKind.Slime)
        enemy = GD.Load<PackedScene>("res://slime.tscn").Instantiate<Slime>();
    else if (kind == EnemyKind.Bat)
        enemy = GD.Load<PackedScene>("res://bat.tscn").Instantiate<Bat>();
    else if (kind == EnemyKind.Golem)
        enemy = GD.Load<PackedScene>("res://golem.tscn").Instantiate<Golem>();
    else
        throw new ArgumentException($"未知类型: {kind}");

    parent.AddChild(enemy);
    enemy.GlobalPosition = pos;
    return enemy;
}

// ✅ 表驱动：新增 = 在字典/注册表里加一条
// [EnemyKind.Spider] = new EnemyConfig { ... }`

// 8. 错误 2：共享 Resource 被原地修改
const mistakeSharedResourceCode = `// ❌ 把模板对象当实例直接改：后续所有克隆都会带上脏数据
SkillConfig template = _registry.GetTemplate("fireball");
template.BaseDamage += 5f;                   // 模板被污染！
SkillConfig clone = template.Clone();        // 克隆出来的也已经是 17 伤害

// ✅ 先克隆，再修改副本
SkillConfig skill = template.Clone();
skill.BaseDamage += 5f;                      // 只影响这一个实例`

// 8. 错误 3：浅拷贝
const mistakeShallowCopyCode = `// ❌ 浅拷贝：两个 SkillConfig 共用同一个 Tags
public SkillConfig BadClone() => new SkillConfig
{
    Id = Id,
    DisplayName = DisplayName,
    BaseDamage = BaseDamage,
    Tags = Tags,                             // 同一个引用！
};

// ✅ 深拷贝可变容器（Resource 场景用 Duplicate(true) 递归复制子资源）
public SkillConfig GoodClone()
{
    var copy = (SkillConfig)Duplicate(true);
    copy.Tags = (Godot.Collections.Array<string>)Tags.Duplicate(true);
    return copy;
}`

// 8. 错误 4：隐藏依赖全局状态
const mistakeGlobalStateCode = `// ❌ 工厂内部偷读单例 / 随机 / 时间：结果不可复现，测试和回放都很难做
public static Enemy Spawn(EnemyKind kind, Vector2 pos, Node parent)
{
    int wave = GameManager.Instance.CurrentWave;     // 隐式依赖全局单例
    float hpScale = 1f + wave * 0.1f;                // 调用方完全看不出会变强
    bool elite = GD.Randf() < 0.05f;                 // 隐式随机，无法复现
    // ...
}

// ✅ 把上下文参数显式传进来；随机由调用方提供种子/生成器
public static Enemy Spawn(
    EnemyKind kind,
    Vector2 pos,
    Node parent,
    float hpScale,
    bool elite)
{
    // 只依赖入参 + 只读配置表，结果可预测、可测试
}`
</script>

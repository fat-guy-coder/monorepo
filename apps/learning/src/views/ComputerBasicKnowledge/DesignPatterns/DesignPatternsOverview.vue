<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">设计模式总览与选型</h1>
          <p class="text-sm text-slate-500 mt-1">23 种 GoF 模式全景地图：先看「它解决什么问题」，再决定「什么时候不该用」</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">设计模式 · 总览</span>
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
          概念与要解决的问题：设计模式到底是什么
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>设计模式（Design Pattern）</strong>是软件设计中反复出现的问题的<strong>可复用解决方案模板</strong>。
          它描述的是一套<strong>结构、角色与协作方式</strong>，而不是一段可以直接复制的代码。
          1994 年 GoF（Gang of Four，四人组）在《Design Patterns》里整理了 <strong>23 种经典模式</strong>，
          按「解决哪一类变化」分为创建型、结构型、行为型三大类。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🏗️ 创建型（5 种）</p>
            <p class="text-xs text-emerald-700 leading-relaxed">对象「怎么来」：把创建逻辑从使用方剥离，让实例化方式可替换、创建过程可控。</p>
          </div>
          <div class="bg-blue-50 border border-blue-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-blue-800 mb-1">🧩 结构型（7 种）</p>
            <p class="text-xs text-blue-700 leading-relaxed">对象「怎么拼」：通过继承、组合、包装，把对象组织成更大、更灵活的结构。</p>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">🤝 行为型（11 种）</p>
            <p class="text-xs text-amber-700 leading-relaxed">对象「怎么协作」：把算法、职责、状态、通信和流程分派出去，减少对象间的硬耦合。</p>
          </div>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">设计模式要缓解的四类「痛」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>创建和使用绑死</strong>：业务代码里到处 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 具体类，换个实现要改十几个文件 —— 创建型模式解耦「造」和「用」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>继承链爆炸</strong>：想给对象加日志、缓存、权限、重试，靠子类组合会 2 的 N 次方膨胀 —— 结构型模式用组合与包装替代继承。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>条件分支失控</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if / else / switch</code> 随状态、算法、角色类型不断变长 —— 行为型模式把分支变成对象或函数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象间网状依赖</strong>：A 改一下 B、B 改一下 C，牵一发动全身 —— 观察者、中介者、责任链等把通信路径显式化。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            设计模式就像前端工程里你早就在用的套路：Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">provide / inject</code> 和 Pinia 是「共享上下文/单例」，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">EventEmitter</code> 或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt</code> 是观察者，
            Vite/Express 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">use()</code> 中间件是装饰器/责任链，
            组件的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">v-model</code> 适配不同输入组件是适配器。名称不同，解决的问题是同一套。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有继承，却天天在用设计模式：<code class="bg-teal-100 px-1 rounded text-xs font-mono">NewXxx(opts ...Option)</code> 是建造者/函数式选项，
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">interface</code> + 组合是策略/装饰器/适配器，
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 中间件是装饰器链，
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once</code> 是单例，
            channel 扇出/扇入是观察者与发布订阅的底层骨架。Go 的设计模式更「轻」：用接口和函数值，而不是类层次。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            设计模式像餐厅后厨的标准工序：备菜、出餐、传菜各有分工（角色），高峰期怎么协作有固定流程（协作）。
            但菜谱不是让你每道菜都按满汉全席做 —— 一份简单蛋炒饭不需要 8 个工位。模式也一样：<strong>先看病，再开药</strong>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：模式不是算法，也不等于「高级」</strong><br/>
            算法是「怎么算出结果」，模式是「代码怎么组织更好改」。不要为了用模式而用模式：一个方法能解决的，不要拆成 3 个类；
            一个团队都没听说过的「模式」，可能是过度设计。模式的价值在于<strong>给「变化点」命名</strong>，让团队沟通成本降低。
          </p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：三类模式的分工地图
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          每个模式都有一组<strong>固定角色</strong>，以及「客户端 → 抽象接口 → 具体实现」这条基本链路。
          先看全景地图，知道每类模式在系统的哪一层发力：
        </p>

        <div class="mb-4">
          <Code language="text" :code="mapDiagram" title="🧭 GoF 23 种模式全景地图" :hiddenToolbar="true" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">通用角色：几乎所有模式都绕不开</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">客户端 Client</td><td class="px-4 py-2 border border-slate-200">只依赖抽象接口，不直接碰具体类；决定「用什么」但不关心「怎么造」</td><td class="px-4 py-2 border border-slate-200">业务 Handler、Vue 组件、Godot 关卡脚本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">抽象 Abstraction</td><td class="px-4 py-2 border border-slate-200">定义稳定契约（接口 / 抽象基类），是变化的边界</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DamageStrategy</code>、Go <code class="bg-slate-100 px-1 rounded text-xs font-mono">Notifier</code> 接口</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">具体实现 Concrete</td><td class="px-4 py-2 border border-slate-200">承载真正逻辑，可被替换、包装或组合</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CritDamage</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">SmsNotifier</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">上下文 / 协调者</td><td class="px-4 py-2 border border-slate-200">持有抽象引用，负责调度、转发、通知或状态迁移</td><td class="px-4 py-2 border border-slate-200">Context、Subject、Invoker、Mediator、Facade</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">三大类各自关注什么</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="rounded-xl border border-emerald-200 bg-emerald-50/60 p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-2">创建型 · 管「生」</p>
            <p class="text-xs text-emerald-700 leading-relaxed mb-2">Client 不想知道对象怎么造、造哪一个、能不能重复造。</p>
            <p class="text-xs text-emerald-700 leading-relaxed"><strong>关键词：</strong>封装 new、实例化策略、生命周期、复用实例。</p>
          </div>
          <div class="rounded-xl border border-blue-200 bg-blue-50/60 p-4">
            <p class="text-sm font-semibold text-blue-800 mb-2">结构型 · 管「组」</p>
            <p class="text-xs text-blue-700 leading-relaxed mb-2">把类和对象拼成更大的结构，同时保持接口稳定、职责清晰。</p>
            <p class="text-xs text-blue-700 leading-relaxed"><strong>关键词：</strong>组合代替继承、接口转换、透明代理、共享状态。</p>
          </div>
          <div class="rounded-xl border border-amber-200 bg-amber-50/60 p-4">
            <p class="text-sm font-semibold text-amber-800 mb-2">行为型 · 管「动」</p>
            <p class="text-xs text-amber-700 leading-relaxed mb-2">对象之间怎么分工、怎么通信、状态变了谁负责响应。</p>
            <p class="text-xs text-amber-700 leading-relaxed"><strong>关键词：</strong>算法可替换、状态可迁移、通知解耦、请求对象化。</p>
          </div>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">四条贯穿始终的设计原则</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>封装变化点</strong>：找出代码里最常变的那一部分，把它隔离到独立角色后面。模式不是目的，隔离变化才是。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>面向接口编程</strong>：Client 依赖抽象而不是具体类，才能替换实现、方便测试、隔离平台差异。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>组合优于继承</strong>：继承是编译期绑定、层级僵化；组合/委托可以在运行时装配和叠加职责（装饰器、策略、桥接都靠它）。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>单一职责与开闭原则</strong>：一个类只因为一个原因变化；对扩展开放、对修改关闭 —— 新需求优先「加一个实现」，而不是改老代码里的 if。</span></li>
        </ol>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>读模式时先遮住名字，只看「它试图隔离什么变化、付出了什么代价」。名字好记但会骗人：
            比如「单例」听起来只是「只有一个对象」，但它真正的代价是<strong>全局可变状态与测试隔离困难</strong>；「装饰器」听起来是加功能，但它必须保持接口完全一致。</p>
        </aside>
      </section>

      <!-- 3. 23 种 GoF 模式完整清单 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          23 种 GoF 模式完整清单与适用场景速查
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面按创建型 / 结构型 / 行为型列出全部 23 种模式（同组按常用度从高到低排序）。
          「常用度」用 ★ 表示行业经验里的主观估计，<strong>不是官方标准</strong>；
          「一句话说明」帮你快速回忆意图；「典型场景」是选型时的切入点。有对应文档的模式可直接点开深读。
        </p>

        <div v-for="c in catalogCats" :key="c.type" class="mb-6">
          <div class="flex items-center gap-2 mb-2">
            <span class="text-xs px-2 py-0.5 rounded-full border font-semibold" :class="c.badge">{{ c.name }} · {{ c.en }}</span>
            <span class="text-xs text-slate-400">{{ c.desc }}（{{ getPatterns(c.type).length }} 种）</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm border-collapse">
              <thead>
                <tr class="bg-slate-100 text-left">
                  <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700 w-40">模式</th>
                  <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700 w-24">常用度</th>
                  <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">一句话说明</th>
                  <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">典型适用场景</th>
                </tr>
              </thead>
              <tbody class="text-slate-600">
                <tr v-for="p in getPatterns(c.type)" :key="p.name" class="hover:bg-slate-50 transition-colors duration-150">
                  <td class="px-3 py-2 border border-slate-200 align-top">
                    <div class="font-semibold text-slate-700">
                      <Link v-if="p.route" :route="p.route" :text="p.name" animation="none" size="small"
                        class="p-0! text-sm! font-semibold! text-cyan-700! hover:text-cyan-600! bg-transparent! border-none! inline!" />
                      <span v-else>{{ p.name }}</span>
                    </div>
                    <div class="text-[11px] text-slate-400 mt-0.5">{{ p.en }}<span v-if="p.alias"> · 别名「{{ p.alias }}」</span></div>
                  </td>
                  <td class="px-3 py-2 border border-slate-200 align-top whitespace-nowrap">
                    <div class="text-amber-500 text-xs tracking-tight">{{ stars(p.freq) }}</div>
                    <div class="text-[11px] text-slate-400">{{ freqLabel(p.freq) }}</div>
                  </td>
                  <td class="px-3 py-2 border border-slate-200 align-top text-xs leading-relaxed">{{ p.desc }}</td>
                  <td class="px-3 py-2 border border-slate-200 align-top text-xs leading-relaxed">{{ p.scene }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把「常用」当「必用」，别把「冷门」当「没用」</strong><br/>
            ★★★ 的模式（工厂、单例、适配器、观察者、策略）之所以常见，是因为它们对应最常见的需求，但也是最容易被滥用的重灾区；
            访问者、解释器、备忘录这类低频模式，在特定领域（编译器、表达式规则、编辑器撤销栈）反而不可替代。
            选型看的是<strong>当前变化点与约束</strong>，不是星级排行榜。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这份 23 项清单可以当成前端常用实践的另一套名字：
            组件库的多主题皮肤 ≈ 抽象工厂；<code class="bg-purple-100 px-1 rounded text-xs font-mono">axios</code> 拦截器 ≈ 装饰器/责任链；
            前端路由守卫 ≈ 责任链；<code class="bg-purple-100 px-1 rounded text-xs font-mono">Map</code> 缓存接口响应 ≈ 代理；
            撤销/重做编辑器（如画板、表格）≈ 命令 + 备忘录；虚拟列表复用 DOM 节点 ≈ 享元。
          </p>
        </aside>
      </section>

      <!-- 4. 详细适用场景 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          详细适用场景：前端 / 后端·Go / 游戏开发 / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          同一种模式在不同领域的<strong>落地形态</strong>差别很大：前端更多是函数与组合，Go 更多是接口与函数值，游戏开发更关注每帧预算与生命周期。
          先按领域看「什么问题值得上模式」，再看模式级的「何时用 / 何时别用 / 常见误用」。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">按领域看落地形态</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700 w-28">领域</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">典型问题</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">常用模式</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">落地要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr v-for="d in domainScenarios" :key="d.domain"><td class="px-3 py-2 border border-slate-200 font-semibold align-top" :class="d.color">{{ d.domain }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ d.problem }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ d.patterns }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ d.tip }}</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">何时用 / 何时别用 / 常见误用</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700 w-32">模式</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">✅ 何时用</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">🚫 何时别用</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-red-700">❌ 常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr v-for="u in usageRows" :key="u.pattern"><td class="px-3 py-2 border border-slate-200 font-semibold align-top">{{ u.pattern }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ u.when }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ u.avoid }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ u.misuse }}</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ Go 后端示例：策略 + 装饰器用函数和接口就够了</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          Go 里不需要为策略建一棵类树：<strong>函数类型本身就是策略</strong>；HTTP 中间件就是典型的装饰器链。
        </p>
        <div class="mb-4">
          <Code language="go" :code="goPatternsCode" title="main.go（Go 风格的策略与装饰器）" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 项目里，模式往往「隐形」存在：<code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 中间件是装饰器/责任链；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Reader</code> 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">bufio.NewReader</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">gzip.NewReader</code> 是装饰器；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql</code> 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">driver.Driver</code> 是抽象工厂；
            日志库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">slog.Handler</code> 是策略 + 责任链。写 Go 时优先问「接口该怎么小」，而不是「该套哪个类图」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：先写「变化点清单」，再选模式</strong><br/>
            动手前写下两列：左边是「未来 3 个月可能变化的东西」（算法？平台？状态？通知对象？），右边是「现在最简单的写法」。
            只有当某个变化点确实会反复改、并且已经让修改面失控时，才引入模式。模式应该让<strong>新增需求的改动范围变小</strong>，
            如果引入后改一行代码反而要动五个文件，那大概率选错了模式或过度设计。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本模块另有 <Link :route="'PublishSubscribe'" text="发布订阅模式" animation="none" size="small" class="p-0! text-blue-700! font-normal! underline! bg-transparent! border-none! inline!" /> 与
            <Link :route="'PublishSubscribeAndObserverDifference'" text="发布订阅 vs 观察者" animation="none" size="small" class="p-0! text-blue-700! font-normal! underline! bg-transparent! border-none! inline!" /> 两篇扩展文档，
            以及 <Link :route="'InterceptorFilter'" text="拦截器与过滤器" animation="none" size="small" class="p-0! text-blue-700! font-normal! underline! bg-transparent! border-none! inline!" />、<Link :route="'MVC'" text="MVC 架构" animation="none" size="small" class="p-0! text-blue-700! font-normal! underline! bg-transparent! border-none! inline!" /> 等架构模式文档 ——
            它们不属于 GoF 23 种核心模式，但在前后端工程里非常高频，建议一并了解。</p>
        </aside>
      </section>

      <!-- 5. 与游戏专用模式的区别 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          与游戏专用模式的区分：GoF 23 种 ≠ 游戏设计模式
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          学习网站里还有一整套 <strong><Link :route="'game-dp-overview'" text="游戏设计模式" animation="none" size="small" class="p-0! text-cyan-700! font-normal! underline! bg-transparent! border-none! inline!" /></strong> 模块（路径 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/GameProduction/GameDesignPatterns</code>）。
          两套内容很容易混：<strong>GoF 模式</strong>是通用面向对象设计词汇，回答「代码怎么组织更好改」；
          <strong>游戏专用模式</strong>是游戏工程里的经验集合，除了代码组织，还处理<strong>实时帧预算、对象生命周期、对象间组合、引擎架构</strong>等游戏特有问题。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700 w-28">对比维度</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">GoF 23 种（本模块）</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">游戏设计模式（GameDesignPatterns）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr v-for="r in gofVsGame" :key="r.dim"><td class="px-3 py-2 border border-slate-200 font-semibold align-top">{{ r.dim }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ r.gof }}</td><td class="px-3 py-2 border border-slate-200 text-xs align-top">{{ r.game }}</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">GoF 模式 → 游戏开发中的常见对应</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">GoF 模式</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">在游戏里怎么用</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">更贴近游戏的专门模式 / 注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">命令 Command</td><td class="px-3 py-2 border border-slate-200 text-xs">输入绑定、撤销/重做、回放录制、宏技能</td><td class="px-3 py-2 border border-slate-200 text-xs">命令缓冲（Command Buffer）用于解耦 AI 决策与执行时序；回放要注意确定性</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">观察者 Observer</td><td class="px-3 py-2 border border-slate-200 text-xs">成就触发、血条 UI 联动、音效事件、Godot Signal</td><td class="px-3 py-2 border border-slate-200 text-xs">游戏里常做成全局事件总线；注意退订、同步重入与事件风暴</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">状态 State</td><td class="px-3 py-2 border border-slate-200 text-xs">玩家 Idle/Run/Jump/Attack/Hurt、敌人 AI、UI 流程</td><td class="px-3 py-2 border border-slate-200 text-xs">常升级为分层状态机/行为树；状态迁移要与动画、物理帧对齐</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">享元 Flyweight</td><td class="px-3 py-2 border border-slate-200 text-xs">子弹/粒子共享贴图与配置，只存位置速度</td><td class="px-3 py-2 border border-slate-200 text-xs">对象池（Object Pool）管生命周期，享元管共享数据，二者经常配合</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">工厂 Factory</td><td class="px-3 py-2 border border-slate-200 text-xs">按配置表生成敌人、武器、掉落物</td><td class="px-3 py-2 border border-slate-200 text-xs">数据驱动（配置表/Resource）优先；预制体场景常由引擎实例化</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">单例 Singleton</td><td class="px-3 py-2 border border-slate-200 text-xs">GameManager、AudioManager、EventBus</td><td class="px-3 py-2 border border-slate-200 text-xs">Godot 用 Autoload 实现，但要警惕全局状态耦合与场景切换残留</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">代理 Proxy</td><td class="px-3 py-2 border border-slate-200 text-xs">大资源延迟加载、远程玩家状态代理</td><td class="px-3 py-2 border border-slate-200 text-xs">异步加载要配合帧预算与取消逻辑；Godot 用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ResourceLoader</code> 线程加载</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">策略 Strategy</td><td class="px-3 py-2 border border-slate-200 text-xs">伤害公式、掉落规则、AI 评分、难度参数</td><td class="px-3 py-2 border border-slate-200 text-xs">可用数据配置 + 少量纯函数实现，避免每帧虚调用过多</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">C# 小例子：同一个「命令」概念在 Godot 里的样子</h3>
        <div class="mb-4">
          <Code language="csharp" :code="godotCommandCode" title="MoveCommand.cs（Godot C# 思路示意）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要把游戏模式生搬硬套成 GoF 类图</strong><br/>
            游戏专用模式更强调「组件与数据」而非「深继承」：例如 ECS/组件模式用组合替代继承，对象池直接管理数组和状态标记，
            事件总线可能只是静态类型化类。学习 GoF 是为了获得<strong>识别变化点与命名习惯</strong>的能力，不是为了在 Godot 里造 20 个 Manager 类。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            两套模式的关系像前端里的「React 设计模式」与「Web 性能优化」：前者教你组件怎么拆分、状态怎么提升（对应 GoF 的结构/行为模式），
            后者专讲渲染帧预算、虚拟列表、防抖节流（对应游戏专用模式的性能视角）。两者都重要，但不能互相替代。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            GoF 像「通用管理学」：沟通、授权、流程；游戏专用模式像「急诊科操作手册」：除了管理，还必须按心跳监测仪（帧预算）抢时间。
            在急诊室，光会开管理会议没用，还要懂设备怎么读、黄金 5 分钟怎么分配。
          </p>
        </aside>
      </section>

      <!-- 6. 动画一：三大类模式地图 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          🎬 动画一：三大类模式地图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          点击「自动播放」或「下一步」，三大类会依次展开并高亮。每一类先记一句话——<strong>它关心什么</strong>，
          再把里面的模式装进抽屉。顶部状态胶囊和底部进度条会同步显示当前步骤。
        </p>

        <div class="flex flex-wrap items-center gap-3 mb-4">
          <button @click="toggleMapPlay" class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150">{{ mapPlaying ? '⏸ 暂停' : '▶ 自动播放' }}</button>
          <button @click="nextMapStep" class="px-4 py-2 rounded-lg bg-white border border-slate-300 text-slate-600 text-sm hover:border-cyan-400 hover:text-cyan-700 active:scale-95 transition-all duration-150">下一步 →</button>
          <button @click="resetMap" class="px-4 py-2 rounded-lg bg-white border border-slate-300 text-slate-600 text-sm hover:border-cyan-400 hover:text-cyan-700 active:scale-95 transition-all duration-150">↺ 重置</button>
          <span class="bg-cyan-50 text-cyan-700 px-3 py-1 rounded-full text-xs font-mono">步骤 {{ mapStep }}/{{ mapSteps.length - 1 }} · {{ mapSteps[mapStep].title }}</span>
        </div>

        <div class="rounded-2xl border border-slate-200 bg-linear-to-br from-slate-50 to-cyan-50 p-5 mb-4">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div v-for="c in mapCategories" :key="c.key" class="rounded-2xl border-2 bg-white p-4 transition-all duration-500"
              :class="[expandedCats.includes(c.key) ? 'opacity-100 translate-y-0 shadow-lg' : 'opacity-55 translate-y-1', activeCat === c.key ? 'scale-[1.03]' : 'scale-100']"
              :style="{ borderColor: expandedCats.includes(c.key) ? c.color : '#e2e8f0' }">
              <div class="flex items-center justify-between mb-2">
                <span class="text-sm font-semibold" :style="{ color: c.color }">{{ c.icon }} {{ c.name }}</span>
                <span class="text-xs text-slate-400 bg-slate-100 px-2 py-0.5 rounded-full">{{ c.items.length }} 种</span>
              </div>
              <p class="text-xs text-slate-500 mb-1">{{ c.en }} · {{ c.question }}</p>
              <div class="overflow-hidden transition-all duration-500" :style="{ maxHeight: expandedCats.includes(c.key) ? '260px' : '0px', opacity: expandedCats.includes(c.key) ? 1 : 0 }">
                <div class="flex flex-wrap gap-1.5 mt-3">
                  <span v-for="it in c.items" :key="it" class="text-[11px] px-2 py-0.5 rounded-full border" :class="c.chip">{{ it }}</span>
                </div>
              </div>
            </div>
          </div>
          <div class="mt-4 rounded-xl bg-white/80 border px-4 py-3 text-sm text-slate-600 transition-all duration-500"
            :class="mapStep === mapSteps.length - 1 ? 'border-cyan-300 bg-cyan-50' : 'border-slate-200'">
            <strong class="text-slate-700">当前说明：</strong>{{ mapSteps[mapStep].desc }}
          </div>
        </div>

        <div class="flex gap-1.5 mb-4">
          <span v-for="(s, i) in mapSteps" :key="s.key" class="flex-1 h-1.5 rounded-full transition-all duration-500" :class="mapStep >= i ? 'bg-cyan-500' : 'bg-slate-200'"></span>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 记忆口诀：</strong>创建型记「<strong>怎么生</strong>」——单例、工厂方法、抽象工厂、建造者、原型；结构型记「<strong>怎么组</strong>」——适配器、装饰器、代理、外观、桥接、组合、享元；行为型记「<strong>怎么动</strong>」——观察者、策略、命令、状态、责任链、模板方法、迭代器、中介者、备忘录、访问者、解释器。</p>
        </aside>
      </section>

      <!-- 7. 动画二：场景选型交互器 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          🎬 动画二：场景选型交互器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面都是真实开发里常听到的一句话需求。<strong>点击任意问题</strong>（或自动演示），右侧会滑入对应的推荐模式与理由，
          下方的模式条会高亮命中的模式。注意看「别这样用」一栏——它往往比推荐本身更重要。
        </p>

        <div class="flex flex-wrap items-center gap-3 mb-4">
          <button @click="toggleSelPlay"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150">
            {{ selPlaying ? '⏸ 暂停演示' : '▶ 自动演示' }}
          </button>
          <button @click="nextScenario"
            class="px-4 py-2 rounded-lg bg-white border border-slate-300 text-slate-600 text-sm hover:border-cyan-400 hover:text-cyan-700 active:scale-95 transition-all duration-150">
            下一个场景 →
          </button>
          <button @click="resetScenario"
            class="px-4 py-2 rounded-lg bg-white border border-slate-300 text-slate-600 text-sm hover:border-cyan-400 hover:text-cyan-700 active:scale-95 transition-all duration-150">
            ↺ 重置
          </button>
          <span class="bg-cyan-50 text-cyan-700 px-3 py-1 rounded-full text-xs font-mono">
            🎯 推荐模式：{{ currentScenario.pattern }}（{{ currentScenario.categoryLabel }}）
          </span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-2 mb-4">
          <button v-for="(s, i) in scenarios" :key="s.id" @click="selectScenario(i)"
            class="text-left rounded-xl border-2 px-4 py-3 text-sm transition-all duration-300 active:scale-95"
            :class="selectedScenario === i
              ? 'border-cyan-400 bg-cyan-50 text-cyan-800 shadow-md translate-x-1'
              : 'border-slate-200 bg-white text-slate-600 hover:border-cyan-200 hover:bg-slate-50'">
            <span class="text-[11px] font-mono opacity-60 mr-1">{{ String(i + 1).padStart(2, '0') }}</span>
            {{ s.problem }}
          </button>
        </div>

        <div class="rounded-2xl border-2 bg-white p-5 mb-4 transition-all duration-500"
          :style="{
            borderColor: currentScenario.color,
            transform: selPulse ? 'translateX(22px) scale(0.98)' : 'translateX(0) scale(1)',
            opacity: selPulse ? 0.35 : 1
          }">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <span class="text-lg font-bold text-slate-800">{{ currentScenario.pattern }}</span>
            <span class="text-xs text-slate-400 font-mono">{{ currentScenario.en }}</span>
            <span class="text-xs px-2 py-0.5 rounded-full bg-slate-100 text-slate-500" :style="{ color: currentScenario.color }">
              {{ currentScenario.categoryLabel }}
            </span>
          </div>
          <p class="text-sm text-slate-600 leading-relaxed mb-3">
            <strong class="text-slate-700">💡 为什么选它：</strong>{{ currentScenario.reason }}
          </p>
          <p class="text-sm text-amber-800 bg-amber-50 border border-amber-200 rounded-xl px-3 py-2 leading-relaxed mb-3">
            <strong>⚠️ 别这样用：</strong>{{ currentScenario.avoid }}
          </p>
          <div class="flex flex-wrap items-center gap-2 text-xs text-slate-500">
            <span>相关模式：</span>
            <span v-for="r in currentScenario.related" :key="r"
              class="px-2 py-0.5 rounded-full bg-slate-100 text-slate-600">{{ r }}</span>
          </div>
        </div>

        <div class="flex flex-wrap gap-1.5 mb-4">
          <span v-for="p in allPatternNames" :key="p"
            class="text-xs px-2.5 py-1 rounded-full transition-all duration-500"
            :class="p === currentScenario.pattern
              ? 'bg-cyan-500 text-white ring-2 ring-cyan-200 scale-105'
              : 'bg-slate-100 text-slate-500'">
            {{ p }}
          </span>
        </div>

        <div class="flex gap-1.5">
          <span v-for="(s, i) in scenarios" :key="s.id"
            class="flex-1 h-1.5 rounded-full transition-all duration-300"
            :class="selectedScenario >= i ? 'bg-cyan-500' : 'bg-slate-200'"></span>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-xl p-4 mt-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：推荐的是「第一候选」，不是唯一答案</strong><br/>
            同一个需求可以从不同角度拆成多个模式组合。例如「状态越来越多」不仅可以用状态模式，也可以先用<strong>策略 + 查表</strong>简化，
            或者用状态机引擎/行为树。真实选型时请结合团队熟悉度、性能预算和测试成本——能用一个清晰的数据结构解决的，别急着上模式。
          </p>
        </aside>
      </section>

      <!-- 8. 动画三：相近模式辨析 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          🎬 动画三：最常混淆的相近模式辨析
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          面试和代码评审里最常见的追问：<strong>「这两个不是差不多吗？」</strong> 下面逐组对比它们的意图差异与一句话判别法。
          点击「播放」自动轮播，也可以直接点下面的组名跳转。
        </p>

        <div class="flex flex-wrap items-center gap-3 mb-4">
          <button @click="togglePairPlay"
            class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150">
            {{ pairPlaying ? '⏸ 暂停' : '▶ 自动播放' }}
          </button>
          <button @click="nextPairStep"
            class="px-4 py-2 rounded-lg bg-white border border-slate-300 text-slate-600 text-sm hover:border-cyan-400 hover:text-cyan-700 active:scale-95 transition-all duration-150">
            下一组 →
          </button>
          <button @click="resetPair"
            class="px-4 py-2 rounded-lg bg-white border border-slate-300 text-slate-600 text-sm hover:border-cyan-400 hover:text-cyan-700 active:scale-95 transition-all duration-150">
            ↺ 重置
          </button>
          <span class="bg-cyan-50 text-cyan-700 px-3 py-1 rounded-full text-xs font-mono">
            第 {{ pairStep + 1 }}/{{ pairSteps.length }} 组 · {{ currentPair.a }} vs {{ currentPair.b }}
          </span>
        </div>

        <div class="flex flex-wrap gap-1.5 mb-4">
          <button v-for="(p, i) in pairSteps" :key="p.a" @click="selectPair(i)"
            class="text-xs px-2.5 py-1 rounded-full border transition-all duration-300 active:scale-95"
            :class="pairStep === i
              ? 'bg-cyan-500 text-white border-cyan-500'
              : 'bg-white text-slate-500 border-slate-200 hover:border-cyan-300'">
            {{ p.a.split(' ')[0] }} ↔ {{ p.b.split(' ')[0] }}
          </button>
        </div>

        <div class="rounded-2xl border border-slate-200 bg-linear-to-br from-slate-50 to-blue-50 p-5 mb-4">
          <p class="text-center text-sm font-semibold text-slate-700 mb-4">🤔 {{ currentPair.q }}</p>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4 transition-all duration-500"
            :style="{ opacity: pairPulse ? 0.3 : 1, transform: pairPulse ? 'translateY(12px)' : 'translateY(0)' }">
            <div class="rounded-xl border-2 border-blue-200 bg-white p-4 transition-all duration-500"
              :class="pairFocus === 'a' || pairFocus === 'both' ? 'shadow-lg scale-[1.02]' : ''">
              <p class="text-sm font-bold text-blue-700 mb-2">{{ currentPair.a }}</p>
              <p class="text-xs text-slate-600 leading-relaxed">{{ currentPair.aKey }}</p>
            </div>
            <div class="rounded-xl border-2 border-amber-200 bg-white p-4 transition-all duration-500"
              :class="pairFocus === 'b' || pairFocus === 'both' ? 'shadow-lg scale-[1.02]' : ''">
              <p class="text-sm font-bold text-amber-700 mb-2">{{ currentPair.b }}</p>
              <p class="text-xs text-slate-600 leading-relaxed">{{ currentPair.bKey }}</p>
            </div>
          </div>
          <div class="mt-4 rounded-xl bg-white border border-cyan-200 px-4 py-3 text-sm text-cyan-800 transition-all duration-500">
            <strong>🔑 一句话判别：</strong>{{ currentPair.pick }}
          </div>
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">易混组合</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">核心区别</th>
                <th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">判别问题</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr v-for="p in pairSteps" :key="'t' + p.a">
                <td class="px-3 py-2 border border-slate-200 font-medium text-slate-700 text-xs whitespace-nowrap">{{ p.a }} ↔ {{ p.b }}</td>
                <td class="px-3 py-2 border border-slate-200 text-xs">{{ p.aKey }}；{{ p.bKey }}</td>
                <td class="px-3 py-2 border border-slate-200 text-xs">{{ p.pick }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端里也常混：<strong>装饰器 vs 高阶函数</strong>——前者保持接口并叠加职责，后者是通用变换工具；
            <strong>策略 vs 状态</strong>——前端表单校验器（策略，外部选规则）vs 订单状态流转（状态，内部迁移）；
            <strong>观察者 vs 发布订阅</strong>——前者是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener</code> 直接绑目标，
            后者是通过 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mitt()</code> 这样的中心事件总线转发。</p>
        </aside>
      </section>

      <!-- 9. 实现代码 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实现代码：3 个最小 TypeScript 示例
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面 3 个示例尽量短而完整，每个都能直接复制到 TS Playground / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">tsx</code> 运行。
          注意它们共同的特点：<strong>先定义抽象接口，再让具体实现可替换</strong>；模式感来自结构，而不是类名后缀。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">示例 1：策略模式——可替换的伤害公式</h3>
        <div class="mb-4">
          <Code language="ts" :code="strategyCode" title="strategy.ts" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">示例 2：适配器 / 装饰器 / 代理——三个「包装器」放在一起看</h3>
        <p class="text-slate-600 mb-3 text-sm leading-relaxed">
          三者都实现同一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UserService</code> 接口，但意图完全不同：
          适配器转换旧接口、装饰器叠加缓存、代理控制权限。放一起对比最能体会「意图比结构重要」。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="wrapperCode" title="wrappers.ts" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">示例 3：观察者——带取消订阅的类型安全事件总线</h3>
        <div class="mb-4">
          <Code language="ts" :code="observerCode" title="event-bus.ts" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：先写「不用模式」的版本，再重构</strong><br/>
            例如示例 1 的策略模式，最初可能只是一个 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">calcDamage(type, base, crit)</code> 函数里的三行 if。
            等你发现要新增第四种公式、且每个分支都带着不同参数时，再抽出 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">DamageStrategy</code> 接口。
            这样每一次引入模式都有清晰的动机和可验证的重构前后等价性。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>上面的示例都刻意避免「抽象工厂 + 桥接 + 访问者」这种重套路。
            初学阶段先把 <strong>策略、适配器、装饰器、观察者、工厂</strong> 五个高频模式用熟，
            它们覆盖了 80% 的日常解耦需求；剩下的模式等遇到真实痛点再学，效果更好。</p>
        </aside>
      </section>

      <!-- 10. 常见错误与误区 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与误区
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>为了用模式而用模式</strong>：一个 30 行的脚本引入工厂 + 策略 + 观察者 + 依赖注入容器，结果改一个字段要跳 6 个文件。模式是降低变化成本，不是增加文件数量。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>只背类图不理解意图</strong>：把「适配器」当成「随便包一层」，把「代理」和「装饰器」混用——类图长得像，但目的完全不同，评审时说不清「为什么需要它」。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>机械照搬 Java 风格</strong>：在 TS/Go/Python 里给每个模式都造抽象基类和实现类。TS 的函数、联合类型、对象字面量，Go 的接口和函数值，已经能更轻量地表达策略、装饰器与工厂。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忽略并发与生命周期</strong>：单例在并发下重复创建；观察者只订阅不退订造成泄漏；状态对象在多角色之间共享导致串状态；命令撤销栈无限增长。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>过早抽象</strong>：需求还只有一个实现、一个平台、一种算法时就设计「未来扩展点」，结果抽象被现实打脸，反而更难改。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>抽象泄漏</strong>：本来想用「外观」隐藏子系统，结果把内部类型全暴露在接口签名里；想用「适配器」统一接口，却在适配器里塞满业务规则。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>忽视团队认知成本</strong>：如果团队里没人维护过一个「访问者模式」，引入它就要配上文档和培训。有时候清晰的 switch + 枚举比巧妙的模式更可维护。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把模式当作性能优化</strong>：模式解决的是结构问题，不是性能问题。多层装饰器/代理/观察者通知在热路径上反而会增加虚调用、分配与延迟，游戏里尤其要注意。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：这三个信号说明你该停下重新评估</strong><br/>
            1. <strong>改一个小需求要动很多类</strong>：说明抽象层级错了，或者模式没有隔离正确变化点。<br/>
            2. <strong>调试时要跳 5 层以上才能找到实际逻辑</strong>：说明包装/转发过度，考虑合并或简化。<br/>
            3. <strong>说不出「去掉这个模式会怎样」</strong>：如果答不上来，说明它可能只是装饰性代码。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要混淆「设计模式」与「架构模式」</strong><br/>
            GoF 23 种主要在类/对象级别；MVC、MVVM、分层架构、微服务、事件驱动、CQRS 属于架构模式，作用域更大。
            它们可以组合使用（例如 MVC 的 Controller 里用策略选择业务规则、用观察者刷新 View），但不要用 GoF 的概念去解释整个系统的架构决策。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>评审模式使用是否合理，可以问三个问题：
            「这里未来最可能变的是什么？」「这个模式是否让新增变化只改一处？」「新人看代码 5 分钟能不能说出数据流？」
            三个问题都答得上来，才算真的用对了。</p>
        </aside>
      </section>

      <!-- 11. 小结与学习路线 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结与学习路线
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三类定位</strong>：创建型管「怎么生」（5 种）、结构型管「怎么组」（7 种）、行为型管「怎么动」（11 种），共 23 种 GoF 模式。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型三段式</strong>：识别变化点 → 找最轻的抽象（函数/接口/配置/模式）→ 验证引入后改动能收敛到一处。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>高频五件套</strong>：策略（算法可换）、适配器（接口打通）、装饰器（职责叠加）、观察者（联动通知）、工厂（创建隔离），先吃透这五个。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨领域落地</strong>：前端重函数组合、Go 重小接口与函数值、游戏重帧预算与生命周期，「游戏专用模式」进一步处理实时性与对象管理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与游戏专用模块区分</strong>：GoF 提供通用设计词汇，<Link :route="'game-dp-overview'" text="游戏设计模式总览" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" /> 处理 Game Loop、对象池、空间分区、行为树等游戏特有问题。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">推荐学习顺序</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600">先读上面的选型动画与示例，知道「问题 → 模式」大致怎么对应，不急着背全套 23 种。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600">接着读 <Link :route="'Singleton'" text="单例模式 Singleton" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" /> —— 最常见的创建型模式，也是线程安全与生命周期问题最集中的一篇。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600">再读 <Link :route="'Factory'" text="工厂模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />、策略、适配器、装饰器、观察者等高频模式，每篇都动手敲一遍示例。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600">最后结合自己的项目做一次「重构练习」：挑一处 if 爆炸或创建混乱的代码，只用一种模式改小它，再对比改动前后。</span></li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把本页带回前端：你的组件库需要多主题（抽象工厂）、请求需要拦截与缓存（装饰器 + 代理）、表单校验规则可配置（策略）、
            全局事件用捏合总线（观察者）、复杂交互要撤销（命令）。真正要记住的不是 23 个名词，而是遇到变化时问一句：
            <strong>「这里该封装哪个变化点？」</strong>
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            写 Go 服务时，把模式压缩成三个动作：<strong>定义小接口</strong>（策略/适配器/观察者）、<strong>写中间件或函数包装</strong>（装饰器/责任链）、
            <strong>把创建收敛到 New/Once/DI</strong>（工厂/单例）。如果还能让逻辑保持纯函数、可单测，你就已经用 Go 的方式掌握了设计模式。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            学完总览，你手里应该有了一张「点菜菜单」：知道前菜、主菜、甜点各自负责什么。
            真正点餐时（写代码时）按人数和口味选一两道即可，不必每顿都点满整桌。下一站我们进厨房，先看最常被点、也最容易做砸的那道——单例。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <span></span>
        <Link :route="'Singleton'" text="下一节：单例模式 →" animation="none" size="small"
          class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '23 种模式全表' },
  { id: 'sec-4', name: '详细适用场景' },
  { id: 'sec-5', name: '与游戏专用模式的区别' },
  { id: 'sec-6', name: '动画一：三大类地图' },
  { id: 'sec-7', name: '动画二：场景选型' },
  { id: 'sec-8', name: '动画三：相近模式辨析' },
  { id: 'sec-9', name: '实现代码' },
  { id: 'sec-10', name: '常见错误与误区' },
  { id: 'sec-11', name: '小结与学习路线' },
]

/* ======================== 数据：23 种模式目录 ======================== */

interface GoFPattern {
  name: string
  en: string
  alias: string
  type: 'creational' | 'structural' | 'behavioral'
  freq: number
  desc: string
  scene: string
  route?: string
}

const catalogCats = [
  { type: 'creational', name: '创建型模式', en: 'Creational', desc: '对象怎么创建', badge: 'bg-emerald-50 text-emerald-700 border-emerald-200' },
  { type: 'structural', name: '结构型模式', en: 'Structural', desc: '对象怎么组合', badge: 'bg-blue-50 text-blue-700 border-blue-200' },
  { type: 'behavioral', name: '行为型模式', en: 'Behavioral', desc: '对象怎么协作', badge: 'bg-amber-50 text-amber-700 border-amber-200' },
]

const gofPatterns: GoFPattern[] = [
  // 创建型（5）
  { name: '工厂方法', en: 'Factory Method', alias: '虚构造器', type: 'creational', freq: 5, route: 'Factory', desc: '定义创建接口，让子类决定实例化哪个具体类', scene: '创建逻辑集中、按配置/平台产生不同对象' },
  { name: '抽象工厂', en: 'Abstract Factory', alias: '', type: 'creational', freq: 4, route: 'AbstractFactory', desc: '创建一系列相关或相互依赖的对象族', scene: '多套主题/平台 SDK 需要成套替换' },
  { name: '单例', en: 'Singleton', alias: '', type: 'creational', freq: 5, route: 'Singleton', desc: '保证一个类只有一个实例，并提供全局访问点', scene: '全局配置、日志器、进程级资源管理器（慎用）' },
  { name: '建造者', en: 'Builder', alias: '生成器', type: 'creational', freq: 3, desc: '把复杂对象的构建过程与表示分离，可分步构造', scene: '多参数构造、关卡/请求/配置等复杂对象组装' },
  { name: '原型', en: 'Prototype', alias: '', type: 'creational', freq: 2, route: 'Prototype', desc: '通过拷贝既有实例来创建新对象', scene: '复制敌人模板、子弹配置，避免重复初始化' },

  // 结构型（7）
  { name: '适配器', en: 'Adapter', alias: '包装器', type: 'structural', freq: 5, route: 'Adapter', desc: '把不兼容的接口转换成客户端期望的接口', scene: '接入第三方库、旧接口、不同格式的数据源' },
  { name: '装饰器', en: 'Decorator', alias: '包装', type: 'structural', freq: 4, route: 'Decorator', desc: '不改变接口，动态给对象叠加职责', scene: '中间件、缓存/日志/权限叠加、组件扩展' },
  { name: '代理', en: 'Proxy', alias: '', type: 'structural', freq: 4, route: 'Proxy', desc: '提供替身以控制对目标对象的访问', scene: '懒加载、权限校验、远程调用、访问缓存' },
  { name: '外观', en: 'Facade', alias: '门面', type: 'structural', freq: 4, desc: '为子系统提供统一简化的入口', scene: '封装复杂 SDK、引擎子系统、启动流程' },
  { name: '桥接', en: 'Bridge', alias: '', type: 'structural', freq: 3, desc: '把抽象部分与实现部分分离，使两者独立变化', scene: '两个维度独立扩展（形状×颜色、平台×能力）' },
  { name: '组合', en: 'Composite', alias: '', type: 'structural', freq: 3, route: 'Composite', desc: '用树形结构表示部分-整体层次，统一处理单个与容器', scene: 'UI 树、场景图、菜单/技能树递归处理' },
  { name: '享元', en: 'Flyweight', alias: '', type: 'structural', freq: 2, route: 'Flyweight', desc: '共享内在状态，用少量对象支持大量细粒度对象', scene: '子弹/粒子/树/字符等大量重复对象省内存' },

  // 行为型（11）
  { name: '观察者', en: 'Observer', alias: '发布-订阅（狭义）', type: 'behavioral', freq: 5, route: 'Observer', desc: '定义一对多依赖，状态变化时自动通知所有观察者', scene: '事件总线、信号、数据变化联动 UI' },
  { name: '策略', en: 'Strategy', alias: '', type: 'behavioral', freq: 5, route: 'Strategy', desc: '把一组可互换的算法封装起来，支持运行时切换', scene: '伤害公式、排序/计费/匹配策略可替换' },
  { name: '命令', en: 'Command', alias: '', type: 'behavioral', freq: 4, route: 'Command', desc: '把请求封装成对象，支持参数化、排队与撤销', scene: '输入重放、撤销/重做、宏命令、任务队列' },
  { name: '状态', en: 'State', alias: '', type: 'behavioral', freq: 4, route: 'State', desc: '状态改变时改变对象行为，把迁移逻辑分散到状态类', scene: '角色/敌人/UI 流程的显式状态机' },
  { name: '责任链', en: 'Chain of Responsibility', alias: '', type: 'behavioral', freq: 3, route: 'ChainOfResponsibility', desc: '多个处理者依次尝试处理请求，解耦发送者与接收者', scene: '审批流、中间件、输入拦截、伤害减免链' },
  { name: '模板方法', en: 'Template Method', alias: '', type: 'behavioral', freq: 4, route: 'TemplateMethod', desc: '定义算法骨架，把可变步骤延迟到子类实现', scene: '导出/构建/初始化流程骨架固定、个别步骤可定制' },
  { name: '迭代器', en: 'Iterator', alias: '', type: 'behavioral', freq: 4, route: 'Iterator', desc: '顺序访问聚合对象中的元素而不暴露内部结构', scene: '自定义容器、技能栏/背包/地图块遍历' },
  { name: '中介者', en: 'Mediator', alias: '', type: 'behavioral', freq: 3, desc: '用中介对象封装一组对象的复杂交互，减少网状依赖', scene: '聊天室、UI 控件联动、多系统协调中心' },
  { name: '备忘录', en: 'Memento', alias: '快照', type: 'behavioral', freq: 2, route: 'Memento', desc: '不破坏封装地捕获并恢复对象的内部状态', scene: '撤销、存档、关卡重开的快照恢复' },
  { name: '访问者', en: 'Visitor', alias: '', type: 'behavioral', freq: 2, desc: '在不修改元素类的前提下定义作用于元素的新操作', scene: '对 AST/场景对象集做多种统计、导出或校验' },
  { name: '解释器', en: 'Interpreter', alias: '', type: 'behavioral', freq: 1, desc: '为语言定义文法表示，并给出解释器来求值', scene: '简单规则表达式、技能脚本、查询 DSL 解析' },
]

function getPatterns(type: string): GoFPattern[] {
  return [...gofPatterns].filter((p) => p.type === type).sort((a, b) => b.freq - a.freq)
}

function stars(n: number): string {
  const full = '★'.repeat(Math.max(0, Math.min(5, n)))
  return full + '☆'.repeat(5 - Math.max(0, Math.min(5, n)))
}

function freqLabel(n: number): string {
  return ['极少使用', '较少使用', '一般使用', '经常使用', '最常用'][n - 1] || ''
}

/* ======================== 数据：领域场景与用法对比表 ======================== */

const domainScenarios = [
  { domain: '前端 · 浏览器 / 框架', color: 'text-purple-700', problem: '组件复用与扩展、接口适配、状态联动、请求包装、多端差异', patterns: '策略（校验/格式化）、适配器（payload 转换）、装饰器（请求拦截器）、代理（缓存/鉴权）、观察者（事件总线）、外观（SDK 封装）', tip: '优先组合函数与 hooks，别硬写类层次；注意监听器泄漏与 SSR 下的模块级单例污染' },
  { domain: '后端 · Go 服务', color: 'text-teal-700', problem: '依赖替换、横切关注点、创建复杂客户端、事件分发、错误包装', patterns: '函数式选项（建造者）、中间件（装饰器/责任链）、接口适配（适配器）、sync.Once（单例）、channel 扇出（观察者）、策略接口/函数值', tip: '小接口 + 组合 + 显式依赖注入；不要用单例当全局数据库连接；并发靠 once/channel/锁保证正确性' },
  { domain: '游戏 · Godot + C#', color: 'text-emerald-700', problem: '角色状态切换、输入重放/撤销、对象高频创建、子系统解耦、资源加载', patterns: '状态模式（角色状态机）、命令（输入/回放/撤销）、观察者（信号/EventBus）、享元/对象池（子弹粒子）、工厂（敌人/掉落）、代理（延迟加载）、建造者（关卡配置）', tip: '区分「设计模式」与「游戏专用模式」；热路径避免分配；Autoload 单例慎用，避免变成全局变量黑洞' },
  { domain: '日常工程 · CLI / SDK', color: 'text-orange-700', problem: '命令参数组装、插件扩展、第三方 API 封装、日志与配置、可撤销操作', patterns: '建造者（CLI 命令/请求构造）、外观（SDK 门面）、适配器（多云/多存储）、责任链（校验管道）、观察者（进度通知）、模板方法（构建管线）', tip: '可测试优先：把随机、时间、IO 作为参数注入；别为一次性脚本搭框架' },
]

const usageRows = [
  { pattern: '工厂方法 / 抽象工厂', when: '创建逻辑会按配置、平台、环境切换；构造需要集中校验；产品有「一族」需要成套替换', avoid: '只有一个实现且短期不变；只是简单对象字面量；一两个 if 就够用', misuse: '每个类都配一个 Factory；工厂里塞业务逻辑；抽象工厂被当万能工厂，接口越来越胖' },
  { pattern: '建造者 Builder', when: '构造函数参数多、可选参数多、需要分步校验、需要产出不可变对象', avoid: '参数少（≤4 个）且必填明确；对象本身很简单', misuse: '把 builder 做成可变全局状态；build() 不校验必填项；链式调用忘了返回 this' },
  { pattern: '单例 Singleton', when: '真正意义上全局唯一、生命周期贯穿应用：配置、日志器、进程级连接池/资源注册表', avoid: '只是不想传参数；需要多个隔离环境做测试；业务状态可以放进依赖注入容器', misuse: '把单例当全局变量垃圾桶；并发下懒汉创建出多个实例；多进程/多副本时误以为还是唯一' },
  { pattern: '适配器 Adapter', when: '接第三方库/旧接口/异构数据，对方代码不能改；需要统一多个实现给上层用', avoid: '能直接改对方接口；只是一次性数据转换，不需要长期共存', misuse: '适配器里偷偷加业务逻辑；一层套一层适配器变成套娃；不定义统一接口，到处见招拆招' },
  { pattern: '装饰器 / 代理', when: '装饰：职责需灵活叠加（日志/缓存/重试）；代理：控制访问（鉴权/懒加载/远程/限流）', avoid: '职责固定且只有一两个，直接改实现更直白；性能敏感热路径上叠加多层包装', misuse: '混淆装饰器与代理（增强 vs 控制）；包装器改变原接口导致层层解包；忽略调用顺序' },
  { pattern: '观察者 / 发布订阅', when: '一处状态变化需要通知多个互不认识的模块；事件驱动、UI 联动、游戏信号', avoid: '调用关系固定且只有 1~2 个；需要严格同步顺序与返回值；调试链路必须一眼看清', misuse: '事件满天飞查不到谁触发；忘记取消订阅造成内存泄漏；同步通知里做重活或抛异常打断其他监听者' },
  { pattern: '策略 / 状态', when: '策略：同契约算法可互换、运行时选择；状态：状态增多、行为与迁移耦合、需要显式状态机', avoid: '算法只有一个实现或逻辑很短；状态只有两三个且转移很少，switch 更清晰', misuse: '把策略写成只有一行 switch 的类；状态自己 new 下一个状态导致强耦合；忘记处理非法迁移' },
  { pattern: '命令 / 备忘录', when: '命令：请求对象化、排队、撤销/重做、回放、宏；备忘录：需要快照恢复且不破坏封装', avoid: '操作简单且不需要撤销/重放；快照体积巨大且频率极高（要另想增量方案）', misuse: '每个按钮都包一个 Command 类；备忘录直接暴露内部字段；撤销栈无限增长不设上限' },
  { pattern: '游戏：状态机 / 对象池 / 事件总线', when: '状态机：角色/敌人/UI 流程明确分状态；对象池：子弹/粒子/掉落高频生灭；事件总线：跨系统解耦通知', avoid: '对象量少且生命周期长；几行调用就能完成，不需要广播；状态机只有两态', misuse: '用节点树堆出「上帝对象」；对象池取出的对象没重置残留状态；事件总线变成隐式全局依赖' },
]

const gofVsGame = [
  { dim: '源头', gof: '1994 GoF《Design Patterns》，面向对象通用软件', game: '《Game Programming Patterns》等游戏工程实践，结合 Godot/Unity 引擎特性' },
  { dim: '核心约束', gof: '可维护、可扩展、可复用、解耦', game: '在上面基础上 + 每帧 16.6ms 预算、GC、对象数量、确定性与可回放' },
  { dim: '典型成员', gof: '单例、工厂、适配器、装饰器、代理、观察者、策略、状态、命令、责任链、组合、享元……', game: '游戏循环、固定时间步、组件/ECS、对象池、空间分区、脏标记、双缓冲、行为树、服务定位器、事件总线、命令缓冲、反模式' },
  { dim: '关注点', gof: '类与对象之间的职责/关系（静态结构为主）', game: '运行时性能与每帧数据流（时间驱动、动态行为为主）' },
  { dim: '落地形态', gof: '接口 + 类/函数 + 组合；语言特性越强，代码越短', game: 'Godot 节点/场景、Resource、Signal、Autoload、C# 脚本、数据驱动配置' },
  { dim: '学习顺序建议', gof: '先学本模块（词汇量与判断力）→ 再看游戏模式如何按场景改造', game: '先读游戏模式总览建立帧预算与架构观 → 遇到具体解耦问题时回查 GoF 模式' },
]

/* ======================== 文本图示与代码常量 ======================== */

const mapDiagram = `                      ┌──────────────────────────────┐
                      │       GoF 23 种设计模式       │
                      │   先问「变化点在哪」再选模式    │
                      └──────────────────────────────┘
            ┌───────────────────┼───────────────────┐
        创建型 (5)           结构型 (7)           行为型 (11)
      「对象怎么来」         「对象怎么拼」         「对象怎么协作」
      ────────────          ───────────           ───────────
      工厂方法 / 抽象工厂    适配器 / 装饰器        观察者 / 策略 / 命令
      建造者 / 原型          代理 / 外观 / 桥接     状态 / 责任链 / 模板方法
      单例                  组合 / 享元            迭代器 / 中介者 / 备忘录
                                                  访问者 / 解释器
            └───────────────────┴───────────────────┘
          共同底层：封装变化点 · 组合优于继承 · 面向接口编程`

const goPatternsCode = `package main

import "fmt"

// 策略模式：函数类型就是策略，不需要类层级
type DamageFunc func(base int, crit bool) int

func normalDamage(base int, _ bool) int { return base }
func critDamage(base int, crit bool) int {
	if crit {
		return base * 5 / 2
	}
	return base
}

// 装饰器模式：中间件就是 HTTP Handler 的装饰器
type Handler func(req string) string

func withLog(next Handler) Handler {
	return func(req string) string {
		fmt.Println("[log] req:", req)
		return next(req)
	}
}

func main() {
	dmg := normalDamage
	fmt.Println(dmg(100, true)) // 100
	dmg = critDamage
	fmt.Println(dmg(100, true)) // 250
	h := withLog(func(req string) string { return "ok:" + req })
	fmt.Println(h("GET /users")) // 先打印 log 行，再输出 ok:GET /users
}`

const godotCommandCode = `using Godot;

// 命令模式：把「移动」封装成可执行、可撤销的对象
public interface ICommand { void Execute(); void Undo(); }

public sealed class MoveCommand : ICommand
{
    private readonly Node2D _target;
    private readonly Vector2 _delta;
    public MoveCommand(Node2D target, Vector2 delta) { _target = target; _delta = delta; }
    public void Execute() => _target.Position += _delta;
    public void Undo() => _target.Position -= _delta;
}
// 输入/回放/撤销栈都只认 ICommand，不直接操作节点`

const strategyCode = `// 策略模式：把「伤害公式」变成可替换的对象
interface DamageStrategy {
  readonly name: string
  calc(base: number, crit: boolean): number
}

class NormalDamage implements DamageStrategy {
  readonly name = 'normal'
  calc(base: number, _crit: boolean): number { return base }
}

class CritDamage implements DamageStrategy {
  readonly name = 'crit'
  calc(base: number, crit: boolean): number { return crit ? base * 2.5 : base }
}

class DamageSystem {
  constructor(private strategy: DamageStrategy) {}
  setStrategy(next: DamageStrategy): void { this.strategy = next }
  hit(base: number, crit: boolean): number { return this.strategy.calc(base, crit) }
}

const system = new DamageSystem(new NormalDamage())
console.log(system.hit(100, true)) // 100
system.setStrategy(new CritDamage())
console.log(system.hit(100, true)) // 250`

const wrapperCode = `// 三者都叫「包装器」，但意图不同：适配 / 增强 / 控制
interface UserService {
  getUser(id: string): Promise<{ id: string; name: string }>
}

// 1) 适配器：旧接口签名不同，转成统一接口
class LegacyUserApi {
  fetchUserById(id: number) { return { id: String(id), nickname: 'old-user' } }
}
class LegacyUserAdapter implements UserService {
  private legacy = new LegacyUserApi()
  async getUser(id: string) {
    const raw = this.legacy.fetchUserById(Number(id))
    return { id: raw.id, name: raw.nickname }
  }
}

// 2) 装饰器：接口不变，叠加缓存职责
class CachedUserService implements UserService {
  private cache = new Map<string, { id: string; name: string }>()
  constructor(private inner: UserService) {}
  async getUser(id: string) {
    const hit = this.cache.get(id)
    if (hit) return hit
    const user = await this.inner.getUser(id)
    this.cache.set(id, user)
    return user
  }
}

// 3) 代理：控制访问权限，接口同样不变
class GuardedUserService implements UserService {
  constructor(private inner: UserService, private isAdmin: boolean) {}
  async getUser(id: string) {
    if (!this.isAdmin) throw new Error('forbidden')
    return this.inner.getUser(id)
  }
}

async function main() {
  const base = new LegacyUserAdapter()
  const guarded = new GuardedUserService(new CachedUserService(base), true)
  console.log(await guarded.getUser('7')) // { id: '7', name: 'old-user' }
  console.log(await guarded.getUser('7')) // 命中缓存，不再调用 Legacy
}

main()`

const observerCode = `// 观察者模式：带取消订阅的类型安全事件总线
type Listener<T> = (payload: T) => void

class EventBus<Events extends Record<string, unknown>> {
  private map = new Map<keyof Events, Set<Listener<any>>>()
  on<K extends keyof Events>(key: K, fn: Listener<Events[K]>): () => void {
    const set = this.map.get(key) ?? new Set<Listener<any>>()
    set.add(fn)
    this.map.set(key, set)
    return () => set.delete(fn)
  }
  emit<K extends keyof Events>(key: K, payload: Events[K]): void {
    this.map.get(key)?.forEach((fn) => fn(payload))
  }
}

interface GameEvents {
  playerDied: { hp: number }
  levelUp: { level: number }
}

const bus = new EventBus<GameEvents>()
const off = bus.on('playerDied', (e) => console.log('UI 弹窗，hp=', e.hp))
bus.on('playerDied', (e) => console.log('存档记录，hp=', e.hp))
bus.emit('playerDied', { hp: 0 }) // 两条监听都触发
off() // 取消第一个监听
bus.emit('playerDied', { hp: 0 }) // 只剩存档记录`

const summaryCard = `┌──────────────── 设计模式总览速查 ────────────────┐
│ 三大类：创建型 5（怎么生）结构型 7（怎么组）行为型 11（怎么动）│
│ 高频五件套：策略 / 适配器 / 装饰器 / 观察者 / 工厂          │
│ 选型三步：识别变化点 → 选最轻抽象 → 验证改动收敛到一处      │
│ 跨领域：前端重组合 · Go 重小接口 · 游戏重帧预算与生命周期    │
│ 与游戏模式：GoF 是通用词汇；GameDesignPatterns 管帧与对象    │
│ 反模式：为模式而模式 / 机械照搬 / 过早抽象 / 忽视生命周期    │
└──────────────────────────────────────────────────┘`

/* ======================== 动画一：三大类模式地图 ======================== */

const mapSteps = [
  { key: 'idle', title: '准备就绪', desc: '先看整体：23 种 GoF 模式按「要解决什么问题」分成三大类。点击「自动播放」或「下一步」逐类展开。' },
  { key: 'creational', title: '创建型 · 5 种', desc: '关心「对象怎么来」：把创建逻辑从使用方剥离，让创建方式可替换、实例生命周期可控。' },
  { key: 'structural', title: '结构型 · 7 种', desc: '关心「对象怎么拼」：通过组合与包装组织类/对象，形成更大的结构而不破坏接口。' },
  { key: 'behavioral', title: '行为型 · 11 种', desc: '关心「对象怎么协作」：把算法、职责、状态、通信和流程分派出去，减少硬编码分支。' },
  { key: 'done', title: '全景展开', desc: '三类不是孤岛：真实需求常常组合出现，例如工厂造对象 → 代理包一层 → 观察者通知变化 → 命令支持撤销。' },
]

const mapCategories = [
  {
    key: 'creational', name: '创建型', en: 'Creational', icon: '🏗️', color: '#059669',
    question: '对象怎么来', chip: 'bg-emerald-50 text-emerald-700 border-emerald-200',
    items: ['单例 Singleton', '工厂方法 Factory Method', '抽象工厂 Abstract Factory', '建造者 Builder', '原型 Prototype'],
  },
  {
    key: 'structural', name: '结构型', en: 'Structural', icon: '🧩', color: '#2563eb',
    question: '对象怎么拼', chip: 'bg-blue-50 text-blue-700 border-blue-200',
    items: ['适配器 Adapter', '装饰器 Decorator', '代理 Proxy', '外观 Facade', '桥接 Bridge', '组合 Composite', '享元 Flyweight'],
  },
  {
    key: 'behavioral', name: '行为型', en: 'Behavioral', icon: '🤝', color: '#d97706',
    question: '对象怎么协作', chip: 'bg-amber-50 text-amber-700 border-amber-200',
    items: ['观察者 Observer', '策略 Strategy', '命令 Command', '状态 State', '责任链 Chain', '模板方法', '迭代器', '中介者', '备忘录', '访问者', '解释器'],
  },
]

const mapStep = ref(0)
const mapPlaying = ref(false)
let mapTimer: ReturnType<typeof setInterval> | null = null

const expandedCats = computed<string[]>(() => {
  const order = ['creational', 'structural', 'behavioral']
  if (mapStep.value === 0) return []
  if (mapStep.value >= 4) return order
  return order.slice(0, mapStep.value)
})

const activeCat = computed<string>(() => {
  const order = ['creational', 'structural', 'behavioral']
  if (mapStep.value >= 1 && mapStep.value <= 3) return order[mapStep.value - 1]
  return ''
})

function stopMapPlay() {
  if (mapTimer) {
    clearInterval(mapTimer)
    mapTimer = null
  }
  mapPlaying.value = false
}

function toggleMapPlay() {
  if (mapPlaying.value) {
    stopMapPlay()
    return
  }
  if (mapStep.value >= mapSteps.length - 1) mapStep.value = 0
  mapPlaying.value = true
  mapTimer = setInterval(() => {
    if (mapStep.value >= mapSteps.length - 1) {
      stopMapPlay()
      return
    }
    mapStep.value += 1
    if (mapStep.value >= mapSteps.length - 1) stopMapPlay()
  }, 1200)
}

function nextMapStep() {
  stopMapPlay()
  mapStep.value = mapStep.value >= mapSteps.length - 1 ? 0 : mapStep.value + 1
}

function resetMap() {
  stopMapPlay()
  mapStep.value = 0
}

/* ======================== 动画二：场景选型交互器 ======================== */

interface ScenarioItem {
  id: number
  problem: string
  pattern: string
  en: string
  categoryLabel: string
  color: string
  reason: string
  avoid: string
  related: string[]
}

const scenarios: ScenarioItem[] = [
  { id: 1, problem: '全局只有一个配置对象，所有模块都要读', pattern: '单例 Singleton', en: 'Singleton', categoryLabel: '创建型', color: '#059669',
    reason: '需要严格唯一且全局可达的实例时，用私有构造 + 静态访问点控制唯一性，避免各处 new 出互不一致的副本。', avoid: '不要因为「不想传参」就上单例；优先依赖注入只暴露只读接口，避免单例变成全局变量垃圾桶，也别忽略并发初始化。', related: ['工厂方法', '享元', '依赖注入'] },
  { id: 2, problem: '对象创建步骤多、可选参数多（关卡/请求/配置）', pattern: '建造者 Builder', en: 'Builder', categoryLabel: '创建型', color: '#059669',
    reason: '把构造拆成可读的步骤（链式或 Director），集中校验必填项，最后产出一个不可变对象，避免超长构造参数列表。', avoid: '参数只有两三个且必填明确时，直接构造函数/对象字面量更清晰；Builder 不要持有跨调用的可变全局状态。', related: ['工厂方法', '原型', '函数式选项'] },
  { id: 3, problem: '同一套产品要成族替换（多主题 UI / 多平台 SDK）', pattern: '抽象工厂 Abstract Factory', en: 'Abstract Factory', categoryLabel: '创建型', color: '#059669',
    reason: '当产品以「一族」出现且必须成套搭配（按钮 + 输入框 + 弹窗同一主题），抽象工厂保证同一工厂产出的产品风格一致。', avoid: '只创建单一产品时用工厂方法或简单工厂即可；产品族接口一旦变胖会带来大量空实现，扩展新品类也较痛苦。', related: ['工厂方法', '桥接', '外观'] },
  { id: 4, problem: '想给对象动态加功能，又不想改原类、不想继承爆炸', pattern: '装饰器 Decorator', en: 'Decorator', categoryLabel: '结构型', color: '#2563eb',
    reason: '保持原接口不变，用包装器层层叠加职责（缓存、日志、重试、压缩），可以按需组合且顺序可控。', avoid: '职责固定且只有一种组合时直接改实现；包装层数过多会让调试链路变长，也要区分「增强」与代理的「控制访问」。', related: ['代理', '适配器', '责任链', '组合'] },
  { id: 5, problem: '访问对象前要鉴权/缓存/懒加载，接口保持不变', pattern: '代理 Proxy', en: 'Proxy', categoryLabel: '结构型', color: '#2563eb',
    reason: '用替身控制对真实对象的访问：客户端无感知，代理可在转发前后做鉴权、缓存、延迟初始化、限流或远程调用。', avoid: '如果需求是「叠加新功能」而非「控制访问」，应选装饰器；代理不要偷偷改变语义或吞掉异常，远程代理要处理超时重试。', related: ['装饰器', '适配器', '外观'] },
  { id: 6, problem: '外部库/旧接口与我们不兼容，且不能改对方源码', pattern: '适配器 Adapter', en: 'Adapter', categoryLabel: '结构型', color: '#2563eb',
    reason: '在中间加一层转换，把旧接口/第三方 SDK 的签名与数据格式映射成系统内部统一接口，保护业务代码不被外部变化污染。', avoid: '能直接统一接口就别套适配器；适配器只做转换不做业务决策；不要为了适配而适配出多层套娃。', related: ['外观', '装饰器', '桥接'] },
  { id: 7, problem: '状态越来越多，if-else / switch 越改越乱', pattern: '状态 State', en: 'State', categoryLabel: '行为型', color: '#d97706',
    reason: '把每个状态的行为和迁移规则封装到独立状态类，上下文只委托当前状态，新增状态不必修改老分支逻辑。', avoid: '只有两三个状态且迁移很少时 switch 更直观；状态类不要自己到处 new 下一个状态，尽量由上下文或状态表统一管理迁移。', related: ['策略', '状态机', '命令', '备忘录'] },
  { id: 8, problem: '同一算法有多套可互换实现（排序/计费/伤害公式）', pattern: '策略 Strategy', en: 'Strategy', categoryLabel: '行为型', color: '#d97706',
    reason: '定义统一策略接口，把每个算法封装为可替换实现；上下文只依赖接口，运行时可切换、测试时可注入替身。', avoid: '只有一个实现或每个实现只有一两行时不必抽接口；策略的切换由外部决定，与状态模式「内部自动迁移」不同。', related: ['状态', '工厂方法', '模板方法'] },
  { id: 9, problem: '一处数据变化，多处 UI / 系统要联动更新', pattern: '观察者 Observer', en: 'Observer', categoryLabel: '行为型', color: '#d97706',
    reason: '主题维护观察者列表，状态变化时广播通知，让 UI、音效、存档、成就等模块彼此不认识也能联动。', avoid: '调用关系固定且只有一两个接收者时直接调用即可；务必提供取消订阅，避免事件风暴、同步重入和隐式依赖难追踪。', related: ['发布订阅', '中介者', '命令'] },
  { id: 10, problem: '多个处理器依次尝试，谁也说不准谁能处理', pattern: '责任链 Chain of Responsibility', en: 'Chain of Responsibility', categoryLabel: '行为型', color: '#d97706',
    reason: '把处理者串成链，请求沿链传递直到被处理或到达末尾，发送者无需知道具体由谁处理，新增处理者只需插链。', avoid: '处理顺序固定且逻辑简单时直接顺序调用；注意链太长导致性能与调试困难，以及「无人处理」时的兜底与循环引用。', related: ['装饰器', '命令', '策略'] },
  { id: 11, problem: '操作要支持撤销 / 重做 / 回放 / 宏命令', pattern: '命令 Command', en: 'Command', categoryLabel: '行为型', color: '#d97706',
    reason: '把请求封装为对象，记录参数与执行/撤销逻辑；Invoker 只认命令接口，因此可以排队、记录日志、撤销重做和回放。', avoid: '不需要撤销/排队时直接调用函数更简单；注意撤销栈上限、命令对象的内存开销，以及组合命令的原子性。', related: ['备忘录', '责任链', '状态'] },
  { id: 12, problem: '大量相似对象吃内存（子弹/粒子/树/字符）', pattern: '享元 Flyweight', en: 'Flyweight', categoryLabel: '结构型', color: '#2563eb',
    reason: '把可共享的内在状态（贴图、配置、字形）抽到 flyweight 池中共享，对象只保存位置、速度等外在状态，大幅降低内存。', avoid: '对象数量少或状态几乎都不同时没必要；享元池的生命周期与多线程访问要设计清楚，游戏里通常与对象池配合使用。', related: ['单例', '原型', '对象池'] },
  { id: 13, problem: '子系统很复杂，想给外部一个简单入口', pattern: '外观 Facade', en: 'Facade', categoryLabel: '结构型', color: '#2563eb',
    reason: '把多个子系统的调用序列收拢到一个高层接口，降低调用方认知成本，也方便未来替换内部实现。', avoid: '不要用外观把整个系统包成「上帝类」；它不阻止高级用户直接访问子系统，也别把业务规则藏进外观造成职责混乱。', related: ['适配器', '中介者', '代理'] },
]

const selectedScenario = ref(0)
const selPlaying = ref(false)
const selPulse = ref(false)
let selTimer: ReturnType<typeof setInterval> | null = null
let selPulseTimer: ReturnType<typeof setTimeout> | null = null

const currentScenario = computed<ScenarioItem>(() => scenarios[selectedScenario.value])
const allPatternNames = computed<string[]>(() => {
  const list: string[] = []
  scenarios.forEach((s) => {
    if (!list.includes(s.pattern)) list.push(s.pattern)
  })
  return list
})

function pulseSel() {
  selPulse.value = true
  if (selPulseTimer) clearTimeout(selPulseTimer)
  selPulseTimer = setTimeout(() => {
    selPulse.value = false
  }, 80)
}

function selectScenario(i: number) {
  stopSelPlay()
  selectedScenario.value = i
  pulseSel()
}

function stopSelPlay() {
  if (selTimer) {
    clearInterval(selTimer)
    selTimer = null
  }
  selPlaying.value = false
}

function toggleSelPlay() {
  if (selPlaying.value) {
    stopSelPlay()
    return
  }
  selPlaying.value = true
  selTimer = setInterval(() => {
    selectedScenario.value = (selectedScenario.value + 1) % scenarios.length
    pulseSel()
  }, 2200)
}

function nextScenario() {
  stopSelPlay()
  selectedScenario.value = (selectedScenario.value + 1) % scenarios.length
  pulseSel()
}

function resetScenario() {
  stopSelPlay()
  selectedScenario.value = 0
  pulseSel()
}

/* ======================== 动画三：相近模式辨析 ======================== */

interface PairItem {
  a: string
  b: string
  q: string
  aKey: string
  bKey: string
  pick: string
}

const pairSteps: PairItem[] = [
  { a: '适配器 Adapter', b: '装饰器 Decorator', q: '都在「包一层对象」，到底有什么区别？',
    aKey: '目的是转换接口：让原本不兼容的 A 接口能按 B 接口被调用。', bKey: '目的是增强职责：保持原接口不变，在其前后叠加缓存、日志、重试等能力。', pick: '是为了「能用」（接口转换）还是为了「更强」（功能叠加）？' },
  { a: '装饰器 Decorator', b: '代理 Proxy', q: '结构几乎一模一样，意图差在哪？',
    aKey: '客户端主动层层包装，叠加多种可组合职责，强调「增强」。', bKey: '替身控制对真实对象的访问（权限、懒加载、远程、限流），强调「控制」。', pick: '新增的是功能，还是对访问过程的控制？' },
  { a: '策略 Strategy', b: '状态 State', q: '都把行为分到不同类里，切换方式有何不同？',
    aKey: '由客户端/上下文显式选择并设置算法，各策略之间彼此独立、极少互相切换。', bKey: '由状态对象内部决定下一步迁移到哪个状态，状态与迁移规则紧密绑定。', pick: '谁决定切换：外部选择（策略）还是状态自身迁移（状态）？' },
  { a: '工厂方法 Factory Method', b: '抽象工厂 Abstract Factory', q: '都负责创建对象，产品范围差在哪？',
    aKey: '创建「一个」产品，由子类决定具体实例化哪一个类。', bKey: '创建「一族」相关产品，换工厂等于整套产品线一起换。', pick: '只造一种产品，还是要保证一组产品成套搭配？' },
  { a: '观察者 Observer', b: '发布订阅 Pub/Sub', q: '都做通知，耦合程度有什么不同？',
    aKey: '观察者直接注册到 Subject，Subject 直接同步调用观察者列表。', bKey: '通过 Broker/事件总线中转，发布者与订阅者互不知道对方，可异步、可多通道。', pick: '通知是直接连接，还是通过中间人转发？' },
  { a: '外观 Facade', b: '中介者 Mediator', q: '都在中间协调，方向和对象数量有何不同？',
    aKey: '单向：外部只调用外观，外观把请求委派给若干子系统，子系统之间不必互相认识。', bKey: '多向：同事对象彼此不直接通信，而是通过中介者双向转发与协调。', pick: '简化是对外入口，还是内部对象间的通信枢纽？' },
  { a: '组合 Composite', b: '装饰器 Decorator', q: '都持有「同接口的子对象」，目的有什么不同？',
    aKey: '构建树形「部分-整体」结构，容器与叶子统一递归处理。', bKey: '链式包装单个对象，逐层叠加行为，不做树形聚合。', pick: '要处理「一棵树」，还是给「一个对象」叠功能？' },
]

const pairStep = ref(0)
const pairPlaying = ref(false)
const pairPulse = ref(false)
const pairFocus = ref<'a' | 'b' | 'both'>('both')
let pairTimer: ReturnType<typeof setInterval> | null = null
let pairPulseTimer: ReturnType<typeof setTimeout> | null = null

const currentPair = computed<PairItem>(() => pairSteps[pairStep.value])

function pulsePair(focus: 'a' | 'b' | 'both' = 'both') {
  pairFocus.value = focus
  pairPulse.value = true
  if (pairPulseTimer) clearTimeout(pairPulseTimer)
  pairPulseTimer = setTimeout(() => {
    pairPulse.value = false
  }, 80)
}

function selectPair(i: number) {
  stopPairPlay()
  pairStep.value = i
  pulsePair('both')
}

function stopPairPlay() {
  if (pairTimer) {
    clearInterval(pairTimer)
    pairTimer = null
  }
  pairPlaying.value = false
}

function togglePairPlay() {
  if (pairPlaying.value) {
    stopPairPlay()
    return
  }
  if (pairStep.value >= pairSteps.length - 1) pairStep.value = 0
  pairPlaying.value = true
  pairTimer = setInterval(() => {
    if (pairStep.value >= pairSteps.length - 1) {
      stopPairPlay()
      return
    }
    pairStep.value += 1
    pulsePair(pairStep.value % 2 === 0 ? 'a' : 'b')
    if (pairStep.value >= pairSteps.length - 1) stopPairPlay()
  }, 1600)
}

function nextPairStep() {
  stopPairPlay()
  pairStep.value = pairStep.value >= pairSteps.length - 1 ? 0 : pairStep.value + 1
  pulsePair('both')
}

function resetPair() {
  stopPairPlay()
  pairStep.value = 0
  pulsePair('both')
}

/* ======================== 清理所有定时器 ======================== */

onUnmounted(() => {
  stopMapPlay()
  stopSelPlay()
  stopPairPlay()
  if (selPulseTimer) clearTimeout(selPulseTimer)
  if (pairPulseTimer) clearTimeout(pairPulseTimer)
})
</script>

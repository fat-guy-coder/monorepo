<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">原型模式 Prototype</h1>
          <p class="text-sm text-slate-500 mt-1">通过克隆已有对象来创建新对象：绕过昂贵初始化，警惕浅拷贝的共享引用陷阱</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">创建型模式</span>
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
          概念与解决的问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>原型模式（Prototype Pattern）</strong>是一种创建型设计模式：不通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 重新走一遍构造与初始化流程，而是让一个<strong>已经创建好的对象（原型）克隆自己</strong>，产出一个状态相同的新对象。
          调用方只需要知道「原型提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code>」，不必知道具体类，也不必重复昂贵的加载、解析、计算过程。
        </p>
        <div class="mb-4">
          <Code language="text" :code="prototypeOverviewDiagram" title="🧭 原型模式一图看懂" :hiddenToolbar="true" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">它解决的核心问题</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>创建成本太高</strong>：加载纹理、解析大配置、远程拉数据、复杂计算才能得到一个就绪对象；如果原型已经存在，克隆内存里的它比重新初始化便宜几个数量级。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象类型在运行时才知道</strong>：客户端只拿到一个「符合接口的原型」，克隆出的对象自动拥有正确的具体类型与子类状态，不需要写一堆 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if type === ...</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>配置/模板需要大量相似实例</strong>：游戏里 100 个哥布林、表单里的 10 个相似输入框、消息系统的多种通知模板——从一个样板复制再微调，比逐个从零构造更清晰。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>需要独立副本用于后续修改</strong>：撤销历史、并发请求各自修改参数、AI 预测分支——拿到独立副本后随便改，不会互相影响。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>绕开构造函数约束</strong>：某些对象的字段是私有的、构造参数复杂，或者创建流程依赖外部上下文，克隆能直接得到同状态新对象。</span></li>
        </ul>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            原型模式就像<strong>用「已经填好的样表」复印一份新表</strong>：不用重新回忆每一项该填什么，直接拿去复印，再在复印件上改几个字段。但要注意——如果样表背面贴着一张<strong>共用的便签</strong>（嵌套对象），浅拷贝只复印了正面，复印件改便签会连带改掉原件（浅拷贝陷阱）；要彻底独立，就得连同背面便签一起复印（深拷贝）。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端最熟悉的两件事就是原型模式的「一半」：对象展开 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{ ...obj }</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">Object.assign({}, obj)</code> 是<strong>浅拷贝</strong>——顶层改起来互不影响，但嵌套对象共享引用；<code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone()</code>、lodash <code class="bg-purple-100 px-1 rounded text-xs font-mono">cloneDeep</code> 或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">JSON.parse(JSON.stringify())</code> 是<strong>深拷贝</strong>。React/Vue 的不可变更新（<code class="bg-purple-100 px-1 rounded text-xs font-mono">const next = { ...state, user: { ...state.user, name } }</code>）本质上也是「克隆后修改」。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有内置深拷贝，结构体是值语义、复制起来便宜，但只要带<strong>切片 / map / 指针字段</strong>，直接赋值就只是浅拷贝——两个对象共享底层数组或 map。Go 后端通常显式写 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func (e *Enemy) Clone() *Enemy</code>，用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">append([]string(nil), e.Skills...)</code> 和重建 map 来深拷贝；Protobuf 生成的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">proto.Clone(msg)</code> 就是现成的深拷贝。注册表通常写成 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]*Enemy</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>原型模式最容易踩的坑不在「怎么克隆」，而在<strong>「克隆得够不够深」</strong>。判断标准很简单：<strong>副本和原型之间，任何一个可变字段（对象、数组、Map、Set）是否还共享引用？</strong>只要共享，后续修改就可能互相污染。先确认数据有几层，再选拷贝方式——不要默认 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ ...obj }</code> 就万事大吉。</p>
        </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          原型模式的结构可以极简（一个类自己实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code>），也可以扩展出<strong>原型注册表</strong>来统一管理多种原型。关键角色是「原型接口」与「具体原型」：客户端依赖原型接口，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code> 得到新对象，不需要直接 new 具体类。
        </p>
        <div class="mb-4">
          <Code language="text" :code="prototypeStructureDiagram" title="🏛️ 类图（文字版）" :hiddenToolbar="true" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本页例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Prototype（原型接口）</td><td class="px-4 py-2 border border-slate-200">声明克隆方法 <code class="bg-slate-100 px-1 rounded text-xs font-mono">clone()</code>，规定克隆后的类型与行为</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Unit.clone()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyTemplate.CloneTemplate()</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">ConcretePrototype（具体原型）</td><td class="px-4 py-2 border border-slate-200">实现 clone()：正确复制自身状态（含嵌套成员），可多态返回子类</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Boss.clone()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">BulletTemplate.Duplicate(true)</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">PrototypeRegistry（原型注册表）</td><td class="px-4 py-2 border border-slate-200">可用性：按 key 保存已初始化好的原型，提供 create(key) 产出克隆体</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyPrototypeRegistry</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Registry map[string]*Enemy</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Client（客户端）</td><td class="px-4 py-2 border border-slate-200">通过注册表或原型引用调用 clone()，再对副本做个性化修改</td><td class="px-4 py-2 border border-slate-200">关卡生成器 / 表单工厂 / 消息服务</td></tr>
            </tbody>
          </table>
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">拷贝方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复制了什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">嵌套对象/数组</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修改副本嵌套字段</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">浅拷贝 Shallow</td><td class="px-4 py-2 border border-slate-200">只复制第一层属性值</td><td class="px-4 py-2 border border-slate-200">与原对象<strong>共享引用</strong></td><td class="px-4 py-2 border border-slate-200 text-red-600">原型也会跟着变（⚠️）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">深拷贝 Deep</td><td class="px-4 py-2 border border-slate-200">递归复制每一层对象/数组</td><td class="px-4 py-2 border border-slate-200">各自拥有<strong>独立副本</strong></td><td class="px-4 py-2 border border-slate-200 text-emerald-600">原型不受影响（✅）</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：JS 的「原型」≠ 原型模式</strong><br/>
            JavaScript 里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Object.create(proto)</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">__proto__</code> 说的是<strong>对象继承（原型链）</strong>：子对象没有自己的属性，读取时沿着原型链往上找，修改原型会影响所有子对象。设计模式里的「原型模式」是<strong>复制对象状态</strong>：克隆体有自己的属性和值。二者名字相同但语义完全不同——这是面试/代码评审中常见的混淆点。</p>
        </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">原型模式最适合「<strong>造一个已经存在的好对象太贵 / 太麻烦</strong>」的场景：模板复用、批量生成相似实例、隔离修改。先看四领域速查表，注明<strong>何时用、何时别用、常见误用</strong>，再分别展开。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景域</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">🔗 前端</td><td class="px-4 py-2 border border-slate-200">表单/组件模板克隆、不可变更新、草稿副本、撤销历史快照、默认请求配置</td><td class="px-4 py-2 border border-slate-200">从预设配置批量生成可编辑对象；state 修改需要保持旧引用不变</td><td class="px-4 py-2 border border-slate-200">只有 2~3 个字段的简单对象，直接字面量构造更清晰</td><td class="px-4 py-2 border border-slate-200">展开运算符浅拷嵌套对象导致模板被污染；<code class="bg-slate-100 px-1 rounded text-xs font-mono">JSON</code> 克隆丢掉 Date/undefined；对 reactive 代理直接 structuredClone 报错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-teal-700">⚙️ 后端·Go</td><td class="px-4 py-2 border border-slate-200">敌人/商品/消息模板注册表、Protobuf 消息克隆、并发任务参数副本、缓存结果保护</td><td class="px-4 py-2 border border-slate-200">同一套复杂配置要实例化很多次；避免调用方改坏共享原型</td><td class="px-4 py-2 border border-slate-200">纯值类型小结构体直接赋值即可；没有可变共享成员的简单结构</td><td class="px-4 py-2 border border-slate-200">只复制切片头/ map 引用导致并发写竞争；注册表直接保存调用方传入的指针；忘记防御性拷贝</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">🎮 游戏 Godot+C#</td><td class="px-4 py-2 border border-slate-200">敌人/子弹/技能/道具模板、波次配置克隆、掉落物属性变体、AI 参数预设</td><td class="px-4 py-2 border border-slate-200">同类单位大量生成、需要基于模板微调（精英怪血量 2 倍、箭矢伤害不同）</td><td class="px-4 py-2 border border-slate-200">每个实例都要独立脚本运行逻辑时，用 PackedScene 实例化节点即可；纯数据模板才用 Resource.clone</td><td class="px-4 py-2 border border-slate-200">直接改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Resource</code> 导出配置导致所有实例一起变；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Duplicate()</code> 不带 true 时子资源仍共享</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">🛠️ 日常工程</td><td class="px-4 py-2 border border-slate-200">公文/合同模板、服装样板、工厂样件、考试卷模板、邮件模板</td><td class="px-4 py-2 border border-slate-200">先有一个成熟样品，批量复制后只改少量字段；不希望重新走审批/设计流程</td><td class="px-4 py-2 border border-slate-200">每次都需要根据规则全新生成、样品本身没有复用价值</td><td class="px-4 py-2 border border-slate-200">把「模板引用」直接交给下游，下游改一个字把母版改坏；没有版本/权限保护</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端：模板复用与不可变更新</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>配置/表单模板</strong>：后台可配置的「表单模板」「列表筛选模板」「默认请求参数」，每次打开页面克隆一份再改，模板本身保持只读。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone</code> 或手写工厂做深拷贝。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>状态管理中的不可变更新</strong>：React 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setState(prev =&gt; ({...prev, list: [...prev.list, item]}))</code>、Redux reducer、Pinia 中替换整个对象，都是「克隆上层 + 修改副本」的思路；只改数组里的对象还要继续展开那一层。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>撤销/重做快照</strong>：编辑器保存历史时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone(doc)</code> 存快照，恢复时再克隆一份，避免「恢复后继续编辑把历史也改了」。</span></li>
          <li class="flex items-start gap-2"><span class="text-purple-500 mt-1">▸</span><span><strong>DOM / 节点克隆</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">node.cloneNode(true)</code> 是浏览器自带的深拷贝；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cloneNode(false)</code> 是浅拷贝（不复制子节点与事件）。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端·Go：原型注册表与防御性拷贝</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>模板注册表</strong>：服务启动时加载一次敌人/商品/通知模板，放进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map[string]*T</code>；每次请求 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code> 产出独立副本再填写本次字段。相比每次读 JSON/查库，省掉了重复解析。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>防御性拷贝</strong>：如果对外暴露内部缓存对象（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetConfig()</code>），要么返回只读视图，要么返回深拷贝——一个调用方偷偷改字段，可能污染所有后续请求。同理，注册表 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Register</code> 时克隆一份入参。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>现成实现</strong>：Protobuf 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">proto.Clone</code>、gob 编解码往返、以及各类 copier 库都能做深拷贝；但最清晰的仍是显式 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code> 方法——编译期检查泄漏字段，新增字段时也会被迫同步更新。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>并发注意</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">map</code> 和切片本身不是并发安全的；共享切片/ map 的原型在并发修改下会触发 data race。要么克隆后再改，要么给原型加只读约定 + 只暴露 clone 结果。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 Godot + C#：敌人 / 子弹模板复制</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>Resource 模板</strong>：用自定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass] partial class EnemyTemplate : Resource</code> 存 Name/Hp/Attack/Sprite 等可导出配置，在 Inspector 里做成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 模板；生成时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 深拷贝一份，改副本不影响模板。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>节点 vs 数据</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code> 负责创建节点树（每个实例独立）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource.Duplicate(true)</code> 负责复制数据配置。常见组合是：克隆模板数据 → 实例化场景节点 → 把配置 Apply 给节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>变体制作</strong>：精英怪 = 哥布林模板克隆后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hp *= 2</code>；火焰箭 = 箭矢模板克隆后换属性/特效。模板留在注册表里，实例只改自己的副本。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>子资源陷阱</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code>（默认参数 false）只复制顶层 Resource，内嵌的 SkillTemplate 等子资源仍共享；传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 才递归复制。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🛠️ 日常工程：样件与模板</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>合同/公文模板</strong>：母版固定条款，每次复制一份后填写当事人、金额；母版本身永不被直接编辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>服装样板/工厂样件</strong>：有一件标准样衣后，每个尺码从样板放码复制，而不是从零打版。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>邮件模板系统</strong>：营销邮件、通知邮件模板存在模板表里，发信时取模板克隆并替换变量。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔍 和工厂、构建器、备忘录的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原型 Prototype</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂 Factory</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">构建器 Builder</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">备忘录 Memento</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">核心问题</td><td class="px-4 py-2 border border-slate-200">如何克隆已有对象</td><td class="px-4 py-2 border border-slate-200">如何创建一种/一族对象</td><td class="px-4 py-2 border border-slate-200">如何一步步装配复杂对象</td><td class="px-4 py-2 border border-slate-200">如何保存/恢复内部状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">初始化来源</td><td class="px-4 py-2 border border-slate-200">已有实例的内存状态</td><td class="px-4 py-2 border border-slate-200">构造参数 / 配置</td><td class="px-4 py-2 border border-slate-200">各步 setter 拼装</td><td class="px-4 py-2 border border-slate-200">捕获当前快照</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">是否产生新对象</td><td class="px-4 py-2 border border-slate-200">是（克隆体）</td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200">主要为了恢复，不强调创建</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">关键区别</td><td class="px-4 py-2 border border-slate-200">跳过构造，复制状态；需处理深浅拷贝</td><td class="px-4 py-2 border border-slate-200">强调「创建什么类型」，每次可能全新初始化</td><td class="px-4 py-2 border border-slate-200">强调分步构造与不可变成品</td><td class="px-4 py-2 border border-slate-200">强调封装状态、不破坏原对象封装</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先问「<strong>原型是不是已经有一份配置完整、可以直接复制的对象？</strong>」是的话，克隆往往比重新 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">new</code> + 读配置 + 加载资源更快也更一致。如果每次创建都依赖不同的构造参数（例如用户自定义表单），用工厂/构建器更清晰；如果主要是为了保存历史，用备忘录模式语义更准确——虽然实现上备忘录内部也可能用克隆。</p>
        </aside>
      </section>
      <!-- 4. 浅拷贝 vs 深拷贝 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          浅拷贝 vs 深拷贝：引用陷阱
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          原型模式在 JS/TS 里最核心的实践问题就是：<strong>你复制的到底是值，还是内存地址？</strong>顶层原始类型（string / number / boolean）重新赋值互不影响；但嵌套对象与数组保存的是<strong>引用</strong>，浅拷贝只会复制引用本身，两个对象仍然指向同一块数据。下面的例子把结果直接打在注释里，方便对照。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="shallowDeepCode" title="shallow-vs-deep.ts — 一次浅拷贝引发的联动修改" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">浅拷贝（展开 / Object.assign）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">深拷贝（structuredClone / 手写）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">改顶层原始值 <code class="bg-slate-100 px-1 rounded text-xs font-mono">clone.name</code></td><td class="px-4 py-2 border border-slate-200 text-emerald-600">互不影响</td><td class="px-4 py-2 border border-slate-200 text-emerald-600">互不影响</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">改嵌套对象 <code class="bg-slate-100 px-1 rounded text-xs font-mono">clone.stats.hp</code></td><td class="px-4 py-2 border border-slate-200 text-red-600">原型一起变</td><td class="px-4 py-2 border border-slate-200 text-emerald-600">互不影响</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">push 嵌套数组</td><td class="px-4 py-2 border border-slate-200 text-red-600">原型数组一起变长</td><td class="px-4 py-2 border border-slate-200 text-emerald-600">互不影响</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">性能</td><td class="px-4 py-2 border border-slate-200 text-emerald-600">快、只复制一层</td><td class="px-4 py-2 border border-slate-200 text-amber-600">慢、递归复制所有层</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">适用数据</td><td class="px-4 py-2 border border-slate-200">扁平对象 / 只读嵌套</td><td class="px-4 py-2 border border-slate-200">多层可变结构</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>浅拷贝的「隐形共享」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ ...obj }</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Object.assign({}, obj)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">arr.slice()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[...arr]</code> 都只复制第一层；数组里装的是对象时，改数组元素属性仍会影响原数组。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>JSON 克隆的坑</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">JSON.parse(JSON.stringify(obj))</code> 能深拷贝普通对象/数组，但会：丢掉 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">undefined</code>、函数、Symbol；把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Date</code> 变成字符串；把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code>/<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Set</code> 变成空对象；遇到循环引用直接抛错。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>structuredClone 的限制</strong>：支持 Date / Map / Set / RegExp / ArrayBuffer / 循环引用，但<strong>不保留类原型</strong>（类实例克隆后变成普通对象、方法丢失）、不能克隆函数 / DOM 节点 / Promise / Vue reactive 代理对象（会抛 DataCloneError）。对类实例需要手写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Cls(...)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>该浅就浅</strong>：如果嵌套字段确定是只读共享（如不可变的国际化文案对象、预加载的只读配置），浅拷贝更快，没必要深拷贝。关键是<strong>明确哪些字段可变</strong>，并在类型上把只读字段标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">readonly</code>。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：浅拷贝的 bug 往往「延迟爆发」</strong><br/>
            刚 clone 完时两个对象看起来一模一样，测试也过；直到某个不常见的操作路径修改了副本的嵌套字段，原型（甚至其他副本）被悄悄改掉。这类 bug 很难复现定位。对策：<strong>克隆后立刻修改嵌套字段、断言原型未变</strong>的单元测试；对模板对象做 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Object.freeze</code>（开发期）作为警报器——一旦有代码想改原型会直接抛错。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：深拷贝不是「越深越好」</strong><br/>
            有些对象含有「不该被复制」的东西：数据库连接、文件句柄、WebSocket、定时器、事件监听器、函数回调、缓存单例。机械地递归复制它们，要么出错，要么产生两个指向同一底层资源的假对象。这类对象要么在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">clone()</code> 里显式排除（如把连接置为 null、把回调重新绑定），要么根本不该用原型模式克隆——此时请改用工厂或依赖注入。</p>
        </aside>
      </section>
      <!-- 5. 克隆工具箱 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          克隆工具箱：structuredClone / 手写 clone / 多态 clone
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不同的克隆手段适用不同数据形态。最常见的选择是：普通数据用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone</code>；有方法/私有状态的类实现自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code>，并让子类覆写以保留具体类型；需要循环引用或特殊类型时手写递归 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeakMap</code>。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="cloneToolboxCode" title="clone-toolbox.ts — structuredClone / 多态 clone / Object.create" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">深度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">保留类/方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">主要坑</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">{ ...obj } / Object.assign</td><td class="px-4 py-2 border border-slate-200">浅</td><td class="px-4 py-2 border border-slate-200">纯对象无方法</td><td class="px-4 py-2 border border-slate-200">扁平配置、不可变更新的一层</td><td class="px-4 py-2 border border-slate-200">嵌套共享引用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">JSON 序列化往返</td><td class="px-4 py-2 border border-slate-200">深</td><td class="px-4 py-2 border border-slate-200">❌ 丢失</td><td class="px-4 py-2 border border-slate-200">纯 JSON 数据（接口返回值）</td><td class="px-4 py-2 border border-slate-200">丢 Date/undefined/Map/Set，循环引用报错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">structuredClone</td><td class="px-4 py-2 border border-slate-200">深</td><td class="px-4 py-2 border border-slate-200">❌ 类实例变普通对象</td><td class="px-4 py-2 border border-slate-200">配置对象、状态快照（含 Date/Map/Set/循环）</td><td class="px-4 py-2 border border-slate-200">函数/DOM/Proxy 抛错；不保留原型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">手写 clone() 方法</td><td class="px-4 py-2 border border-slate-200">按需深</td><td class="px-4 py-2 border border-slate-200">✅ 保留（含子类）</td><td class="px-4 py-2 border border-slate-200">领域对象、带方法/子类的类实例</td><td class="px-4 py-2 border border-slate-200">新增字段忘记复制；子类忘记覆写</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Object.create(proto)</td><td class="px-4 py-2 border border-slate-200">不复制</td><td class="px-4 py-2 border border-slate-200">继承原型链</td><td class="px-4 py-2 border border-slate-200">JS 原型继承、创建无构造对象</td><td class="px-4 py-2 border border-slate-200">不是克隆！修改原型影响所有子对象</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多态克隆</strong>：父类引用调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code>，返回的应是<strong>真实子类</strong>的实例。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone</code> 会丢失子类原型，因此带继承体系的领域对象要在每个子类覆写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>循环引用</strong>：父子节点互相引用（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parent.children</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">child.parent</code>）时，递归深拷贝需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeakMap</code> 记录「原对象 → 副本」以便复用，否则要么死循环，要么克隆出两份不同副本破坏引用关系。structuredClone 原生支持循环引用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在 clone 里重置运行时字段</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">createdAt</code>、运行时缓存、「是否被选中」这类字段通常不应被原样复制；在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code> 中显式重置，比克隆后再清干净更不容易漏。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>原型注册表</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">register(key, proto)</code> 存深拷贝、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">create(key, overrides)</code> 返回深拷贝并覆盖少量字段，是游戏配置、商品模板、表单模板最常用的结构。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Object.create 不是克隆</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">const child = Object.create(parent)</code> 创建的是一个<strong>空对象</strong>，它把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">parent</code> 当作自己的原型。读取 <code class="bg-amber-100 px-1 rounded text-xs font-mono">child.hp</code> 时沿原型链找到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">parent.hp</code>，但 <code class="bg-amber-100 px-1 rounded text-xs font-mono">child</code> 自己并没有 hp 属性；给 <code class="bg-amber-100 px-1 rounded text-xs font-mono">parent.hp</code> 赋值会影响所有子对象。这属于 JS 继承机制，不是「复制一个对象」——真正复制请用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">structuredClone</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Object.assign(Object.create(Object.getPrototypeOf(obj)), obj)</code>（后者仍只是浅拷贝）。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果项目用 TypeScript，给原型接口显式声明：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">interface Prototype&lt;T&gt; { clone(): T }</code>；类实现时把返回类型写成具体类，可以避免调用方拿到宽泛类型后到处 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">as</code>。另外，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code> 的注释里写清楚「深拷贝 / 哪些字段是共享只读」，比任何文档都可靠。</p>
        </aside>
      </section>
      <!-- 6. 前端：模板配置与不可变更新 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          前端实战：模板配置复制与不可变更新
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前端里原型模式最常见的落点是「<strong>模板</strong>」与「<strong>快照</strong>」：后台配置好的表单/组件模板，每次打开编辑器克隆一份；状态管理里每次更新基于旧值克隆出新对象。下面示例把「模板注册表 + 克隆微调」和「不可变更新」放在一起，模板与旧状态始终不被修改。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="frontendTemplateCode" title="template-clone.ts — 配置模板克隆 + 不可变更新" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模板保持只读，副本随便改</strong>：把模板放在模块级常量或接口返回里，克隆之后再绑定表单；不要直接把接口返回的模板对象塞进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">v-model</code>，否则用户一输入就把「模板」改了，下一个打开页面的人会看到上次的输入。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不可变更新的粒度</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ ...state, user: { ...state.user, name } }</code> 只展开了需要改的那一层；如果对象有 3 层嵌套，就要展开 3 层，否则中间层仍共享引用。这也是 Immer（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">produce</code>）存在的原因——让你写「可变」的修改代码，内部帮你生成不可变的新对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>深拷贝的成本</strong>：列表页有 1000 条数据时，每次编辑都 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone</code> 整份状态会很慢。按需克隆：只克隆要改的那条记录，再拼装新数组；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">list.map(item =&gt; item.id === id ? { ...item, name } : item)</code> 只复制受影响的对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Vue 的响应式代理</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">reactive()</code> 返回 Proxy，直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone(reactiveObj)</code> 会抛 DataCloneError。先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">toRaw(obj)</code> 再克隆（注意只解开第一层代理，嵌套可能仍有代理），或者用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">JSON</code> / 手写递归；复杂状态优先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">shallowRef</code> + 不可变替换。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把前端的状态更新想象成<strong>「在复印件上改字，然后把复印件放回档案袋」</strong>：React/Vue 的不可变更新并不是去改原来那张纸，而是复制一份新纸、改新纸、再用新纸替换旧纸。好处是旧纸（旧 state）仍然完整，方便对比差异、回滚、撤销、触发 Diff——这和原型模式「克隆后修改」是同一个思路。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要把带响应式代理的对象直接 structuredClone</strong><br/>
            Vue 3 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">reactive</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">ref</code> 包装后的对象是 Proxy，<code class="bg-amber-100 px-1 rounded text-xs font-mono">structuredClone</code> 无法克隆 Proxy（浏览器会抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">DataCloneError: could not be cloned</code>）。常见报错位置就在「点保存时存草稿」这类操作里。解决方案：<code class="bg-amber-100 px-1 rounded text-xs font-mono">JSON.parse(JSON.stringify(toRaw(state)))</code>（简单数据）、递归解包后手写深拷贝，或用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">toRaw</code> 并确保没有嵌套代理。</p>
        </aside>
      </section>
      <!-- 7. 后端 Go -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          后端视角·Go：原型注册表与防御性拷贝
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 的结构体赋值是值拷贝，但<strong>切片、map、指针字段只是浅拷贝</strong>：复制后的两个结构体共享底层数组或同一个 map。因此 Go 里的原型实现几乎总是一个显式的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone() *T</code> 方法，内部对每个可变引用字段重新分配。下面示例把原型存进注册表，注册时做防御性拷贝，创建时返回独立副本。
        </p>
        <div class="mb-4">
          <Code language="go" :code="goPrototypeCode" title="main.go — Enemy.Clone + 原型注册表" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>哪些字段要手动复制</strong>：切片用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">append([]T(nil), src...)</code>（nil 安全且不共享底层数组）；map 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">make + for range</code>；嵌套指针递归调用其 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code>。只对顶层结构体做 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone := *proto</code> 是不够的。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>注册时也拷贝</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Register</code> 接收外部传入的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*Enemy</code> 时先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">proto.Clone()</code> 再存，避免调用方后续改动切片/ map 影响注册表里的原型。原型的生命周期通常与进程一致，可以被多个 goroutine 并发读取——<strong>前提是它只读</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>大对象才值得</strong>：Go 的结构体值拷贝非常快，如果 Enemy 只是几个 int/string，直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy{...}</code> 更直白。原型模式在 Go 里最有价值的是「加载/解析成本高的配置」或「结构复杂、字段众多、不想重复写构造」的场景。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>现成的深拷贝</strong>：Protobuf 消息直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">proto.Clone(msg)</code>；也可以考虑 gob 编码解码往返（慢、会丢未导出字段）；第三方 copier 库要确认是否真的深拷贝切片/map/指针。无论如何，手写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code> 最容易审查和测试。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把 Go 的切片想成<strong>「一串钥匙的地址簿」</strong>：结构体赋值复制的是地址簿，而不是里面的房间。两个 Enemy 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Skills</code> 字段指向同一个底层数组，一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">append</code> 或改元素就可能影响另一个。<code class="bg-teal-100 px-1 rounded text-xs font-mono">Clone()</code> 的意义就是「给每个副本重新配一套房间」；<code class="bg-teal-100 px-1 rounded text-xs font-mono">proto.Clone</code> 之于 Go 后端，等价于前端的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">structuredClone</code>。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：append 复用底层数组的隐藏共享</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">s2 := s1[:len(s1):len(s1)]</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">append(s1[:0], ...)</code> 这类技巧会复用底层数组；只有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">append([]T(nil), s1...)</code> 才保证分配新数组（容量恰好等于长度）。另外，若结构体里有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">sync.Mutex</code>，千万不要按值复制（<code class="bg-amber-100 px-1 rounded text-xs font-mono">go vet</code> 会报警），这种对象应通过指针共享而非克隆。</p>
        </aside>
      </section>
      <!-- 8. 游戏 Godot+C# -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          游戏开发 Godot + C#：敌人 / 子弹模板复制
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 里「模板数据」通常做成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 子类（可在 Inspector 里编辑并保存为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code>），「可运行实体」则是场景节点（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code>）。原型模式负责<strong>数据模板的克隆</strong>：敌人模板、子弹模板、技能模板都从同一份资源深拷贝变体出来。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godotCloneCode" title="Templates.cs — Resource.Duplicate(true) 深拷贝模板" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>Duplicate(true) vs Duplicate()</strong>：不带参数的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code> 等价于浅拷贝，只复制当前 Resource 的属性，属性里引用的子资源（技能列表里的 SkillTemplate、Texture2D 等）仍然共享；传 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">true</code> 递归复制子资源。只读的贴图/音频通常不需要复制，可以保持共享以省内存。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>模板与实例分离</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] EnemyTemplate GoblinPrototype</code> 是只读模板；每次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Spawn</code> 先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CloneTemplate()</code> 再实例化 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene</code>，把克隆后的配置交给节点。这样精英怪、波次变体只改自己的副本，模板永远是基准。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>子弹/投射物</strong>：常见玩法是同一套「箭矢」模板产生不同伤害/元素版本（火焰箭、冰冻箭）。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 复制后改 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Damage</code> / 特效参数，比在运行时给每个子弹开一个独立 Resource 更省配置成本。</span></li>
          <li class="flex items-start gap-2"><span class="text-emerald-500 mt-1">▸</span><span><strong>C# 特有点</strong>：Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code> 走引擎的序列化复制机制，只复制 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 暴露的存储属性；非导出字段、运行时状态不会被复制。需要额外字段时，自行编写普通 C# 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code> 按需赋值。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别在运行时直接改模板 Resource</strong><br/>
            Godot 的 Resource 默认在多个引用之间共享同一份数据（除非开启 Local to Scene）。如果你在敌人节点里直接写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_template.MaxHp += 10</code>，所有引用同一模板的敌人都变强了，而且这个修改可能被保存回磁盘。正确姿势：<code class="bg-amber-100 px-1 rounded text-xs font-mono">var cfg = _template.CloneTemplate()</code>，之后只改 <code class="bg-amber-100 px-1 rounded text-xs font-mono">cfg</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果只是「大量相同敌人」，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PackedScene.Instantiate()</code> 已经会为每个节点创建独立实例，不需要再手工克隆 Resource。原型模式真正施力的地方是「<strong>同类实体需要数据变体</strong>」：不同颜色/伤害/技能的子弹，不同血量的精英怪，不同掉落表的宝箱——克隆模板后改少量字段，比维护 N 份几乎相同的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 干净得多。</p>
        </aside>
      </section>
      <!-- 9. 动画演示 A -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          🎬 动画演示 A：浅拷贝 vs 深拷贝 —— 嵌套对象引用对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          原型 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hero</code> 有一个嵌套的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">stats</code> 子对象（#A）。点击「浅拷贝」时，副本的 stats 连线指向同一个 #A；点击「深拷贝」时，副本拥有独立的 #B。接着点「修改副本 stats.hp +10」观察：<strong>浅拷贝会红色联动原型，深拷贝则绿色通过</strong>。
        </p>
        <div class="border border-slate-200 rounded-xl p-4 bg-white">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="paShallow"
              class="px-4 py-1.5 rounded-lg bg-purple-600 text-white text-sm font-medium hover:bg-purple-700 active:scale-95 transition-all duration-150">🔗 浅拷贝 clone()</button>
            <button @click="paDeep"
              class="px-4 py-1.5 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150">🧬 深拷贝 clone()</button>
            <button @click="paModifyHp" :disabled="!cloneHero"
              class="px-4 py-1.5 rounded-lg bg-amber-500 text-white text-sm font-medium hover:bg-amber-600 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">修改副本 stats.hp +10</button>
            <button @click="paModifyName" :disabled="!cloneHero"
              class="px-4 py-1.5 rounded-lg bg-sky-100 text-sky-700 text-sm hover:bg-sky-200 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">修改副本 name</button>
            <button @click="paReset"
              class="px-4 py-1.5 rounded-lg bg-slate-200 text-slate-700 text-sm hover:bg-slate-300 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span :class="['text-xs px-2.5 py-1 rounded-full font-mono transition-all duration-300', paStageClass]">{{ paStageText }}</span>
          </div>
          <div class="bg-slate-50 rounded-xl p-3">
            <svg viewBox="0 0 640 280" class="w-full h-auto">
              <!-- 连线：原型 → #A -->
              <line x1="135" y1="126" x2="135" y2="190" :stroke="paWarn ? '#ef4444' : '#06b6d4'" stroke-width="3" class="transition-all duration-500" />
              <!-- 连线：副本 → 嵌套对象 -->
              <line v-if="cloneHero && cloneMode === 'shallow'" x1="505" y1="126" x2="190" y2="190"
                :stroke="paWarn ? '#ef4444' : '#a855f7'" stroke-width="3" stroke-dasharray="7 5" class="transition-all duration-500" />
              <line v-if="cloneHero && cloneMode === 'deep'" x1="505" y1="126" x2="505" y2="190"
                :stroke="paOk ? '#10b981' : '#94a3b8'" stroke-width="3" class="transition-all duration-500" />
              <!-- 连线说明 -->
              <text v-if="cloneHero && cloneMode === 'shallow'" x="320" y="152" text-anchor="middle" font-size="12" :fill="paWarn ? '#dc2626' : '#7e22ce'" font-weight="700">共享同一个 #A</text>
              <text v-if="cloneHero && cloneMode === 'deep'" x="518" y="160" font-size="12" fill="#047857" font-weight="700">独立 #B</text>
              <!-- 原型卡片 -->
              <rect x="30" y="16" width="210" height="110" rx="14"
                :fill="paWarn ? '#fef2f2' : '#f0f9ff'" :stroke="paWarn ? '#ef4444' : '#06b6d4'" stroke-width="2.5" class="transition-all duration-500" />
              <text x="45" y="40" font-size="13" font-weight="700" :fill="paWarn ? '#b91c1c' : '#0e7490'">原型 hero</text>
              <text x="45" y="64" font-size="12" fill="#334155">name: {{ protoHero.name }}</text>
              <text x="45" y="86" font-size="12" :fill="paWarn ? '#dc2626' : '#334155'">stats.hp: {{ protoHero.stats.hp }}</text>
              <text x="45" y="106" font-size="12" fill="#334155">stats.atk: {{ protoHero.stats.atk }}</text>
              <!-- 副本占位 -->
              <rect v-if="!cloneHero" x="400" y="16" width="210" height="110" rx="14" fill="#f8fafc" stroke="#cbd5e1" stroke-width="2" stroke-dasharray="6 5" />
              <text v-if="!cloneHero" x="505" y="70" text-anchor="middle" font-size="12" fill="#94a3b8">副本（尚未 clone）</text>
              <text v-if="!cloneHero" x="505" y="90" text-anchor="middle" font-size="11" fill="#94a3b8">点击上方按钮创建</text>
              <!-- 副本卡片 -->
              <rect v-if="cloneHero" x="400" y="16" width="210" height="110" rx="14"
                :fill="cloneMode === 'shallow' ? (paWarn ? '#fef2f2' : '#faf5ff') : (paOk ? '#ecfdf5' : '#f0fdf4')"
                :stroke="cloneMode === 'shallow' ? (paWarn ? '#ef4444' : '#a855f7') : (paOk ? '#10b981' : '#34d399')"
                stroke-width="2.5" class="transition-all duration-500" />
              <text v-if="cloneHero" x="415" y="40" font-size="13" font-weight="700" :fill="cloneMode === 'shallow' ? '#7e22ce' : '#047857'">
                {{ cloneMode === 'shallow' ? '副本 clone（浅）' : '副本 clone（深）' }}
              </text>
              <text v-if="cloneHero" x="415" y="64" font-size="12" fill="#334155">name: {{ cloneHero.name }}</text>
              <text v-if="cloneHero" x="415" y="86" font-size="12" :fill="paWarn ? '#dc2626' : '#334155'">stats.hp: {{ cloneHero.stats.hp }}</text>
              <text v-if="cloneHero" x="415" y="106" font-size="12" fill="#334155">stats.atk: {{ cloneHero.stats.atk }}</text>
              <!-- 嵌套对象 #A -->
              <rect x="30" y="190" width="210" height="72" rx="14"
                :fill="paWarn ? '#fee2e2' : '#f0fdfa'" :stroke="paWarn ? '#ef4444' : '#14b8a6'" stroke-width="2.5" class="transition-all duration-500" />
              <text x="45" y="214" font-size="12" font-weight="700" :fill="paWarn ? '#b91c1c' : '#0f766e'">嵌套对象 stats #A</text>
              <text x="45" y="236" font-size="12" :fill="paWarn ? '#dc2626' : '#334155'">hp: {{ protoHero.stats.hp }}</text>
              <text x="45" y="254" font-size="12" fill="#334155">atk: {{ protoHero.stats.atk }}</text>
              <!-- 嵌套对象 #B（仅深拷贝） -->
              <template v-if="cloneHero && cloneMode === 'deep'">
                <rect x="400" y="190" width="210" height="72" rx="14" fill="#ecfdf5" stroke="#10b981" stroke-width="2.5" class="transition-all duration-500" />
                <text x="415" y="214" font-size="12" font-weight="700" fill="#047857">嵌套对象 stats #B</text>
                <text x="415" y="236" font-size="12" fill="#334155">hp: {{ cloneHero.stats.hp }}</text>
                <text x="415" y="254" font-size="12" fill="#334155">atk: {{ cloneHero.stats.atk }}</text>
              </template>
            </svg>
          </div>
          <div v-if="paWarn" class="mt-3 rounded-lg px-3 py-2 text-xs font-medium bg-red-50 text-red-700 border border-red-200 transition-all duration-300">
            ⚠️ 浅拷贝共享 #A：修改副本 stats.hp，原型的 hp 也被联动改成了 {{ protoHero.stats.hp }}！
          </div>
          <div v-else-if="paOk" class="mt-3 rounded-lg px-3 py-2 text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200 transition-all duration-300">
            ✅ 深拷贝使用独立 #B：副本 hp={{ cloneHero ? cloneHero.stats.hp : '-' }}，原型仍是 {{ protoHero.stats.hp }}，互不影响。
          </div>
          <div v-if="paLog.length" class="mt-3 bg-slate-900 rounded-xl p-3 max-h-32 overflow-y-auto">
            <p v-for="(line, i) in paLog" :key="i" class="text-xs font-mono text-cyan-300 leading-relaxed">▸ {{ line }}</p>
          </div>
          <p v-else class="mt-3 text-xs text-slate-400">先点「浅拷贝 clone()」，再点「修改副本 stats.hp +10」观察红色联动；重置后试「深拷贝 clone()」对比绿色结果。</p>
        </div>
      </section>
      <!-- 10. 动画演示 B -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          🎬 动画演示 B：克隆创建流程 —— 注册表 clone() vs new() 重新初始化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          原型注册表里已经常驻一个完整初始化的「哥布林」原型。左侧走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Enemy()</code>：读取配置 → 解析字段 → 加载纹理 → 初始化 AI → 注册碰撞体，耗时约 1200ms 才得到 1 个实例；右侧走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prototype.clone()</code>：直接复制内存中的原型，耗时约 8ms 就得到 3 个配置完整的实例。
        </p>
        <div class="border border-slate-200 rounded-xl p-4 bg-white">
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <span class="text-xs font-medium text-slate-500">原型注册表：</span>
            <button v-for="p in protoList" :key="p.kind" @click="selectPbKind(p.kind)"
              :class="['text-xs px-3 py-1.5 rounded-lg border transition-all duration-150 active:scale-95', pbKind === p.kind ? 'bg-cyan-500 text-white border-cyan-500 shadow-sm' : 'bg-white text-slate-600 border-slate-200 hover:border-cyan-300']">
              {{ p.icon }} {{ p.name }}
            </button>
          </div>
          <div class="flex flex-wrap items-center gap-2 mb-3">
            <button @click="pbRunAll" :disabled="pbBusy"
              class="px-4 py-1.5 rounded-lg bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">▶ 对比播放</button>
            <button @click="pbCloneNow" :disabled="pbBusy"
              class="px-4 py-1.5 rounded-lg bg-emerald-100 text-emerald-700 text-sm hover:bg-emerald-200 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">⚡ 仅 clone()</button>
            <button @click="pbNewOnly" :disabled="pbBusy"
              class="px-4 py-1.5 rounded-lg bg-amber-100 text-amber-700 text-sm hover:bg-amber-200 disabled:opacity-50 disabled:cursor-not-allowed active:scale-95 transition-all duration-150">🏗️ 仅 new()</button>
            <button @click="pbReset"
              class="px-4 py-1.5 rounded-lg bg-slate-200 text-slate-700 text-sm hover:bg-slate-300 active:scale-95 transition-all duration-150">↺ 重置</button>
            <span :class="['text-xs px-2.5 py-1 rounded-full font-mono transition-all duration-300', pbStageClass]">{{ pbStageText }}</span>
          </div>
          <!-- 注册表项 -->
          <div class="bg-slate-50 rounded-xl p-3 mb-3 flex flex-wrap items-center gap-4">
            <div class="text-3xl">{{ pbProto.icon }}</div>
            <div class="flex-1 min-w-[200px]">
              <div class="text-sm font-semibold text-slate-700">注册表原型：{{ pbProto.name }}</div>
              <div class="text-xs text-slate-500 mt-1">hp={{ pbProto.hp }} · atk={{ pbProto.atk }} · speed={{ pbProto.speed }} · skills={{ pbProto.skills.join(' / ') }}</div>
            </div>
            <span class="text-xs bg-cyan-100 text-cyan-700 px-2.5 py-1 rounded-full">配置/纹理已常驻内存</span>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            <!-- new 路径 -->
            <div :class="['rounded-xl border-2 p-3 transition-all duration-300', pbNewDone ? 'border-amber-300 bg-amber-50' : pbNewBusy ? 'border-amber-400 bg-white' : 'border-slate-200 bg-white']">
              <div class="flex items-center justify-between mb-2">
                <span class="text-sm font-semibold text-slate-700">🏗️ new() 从零初始化</span>
                <span class="text-xs font-mono text-amber-700">⏱ {{ pbNewElapsed }} ms</span>
              </div>
              <div class="h-1.5 bg-slate-100 rounded-full overflow-hidden mb-2">
                <div class="h-full bg-amber-400 rounded-full transition-all duration-500" :style="{ width: pbNewProgress + '%' }"></div>
              </div>
              <ul class="space-y-1">
                <li v-for="step in pbNewStepDefs" :key="step"
                  class="flex items-center gap-2 text-xs transition-all duration-300"
                  :class="pbNewSteps.includes(step) ? 'text-emerald-700 font-medium' : 'text-slate-400'">
                  <span>{{ pbNewSteps.includes(step) ? '✓' : '○' }}</span><span>{{ step }}</span>
                </li>
              </ul>
              <div class="mt-2 text-[11px] text-slate-500">每个新实例都要重复：读配置 → 解析 → 加载纹理 → 初始化 AI → 注册碰撞体</div>
            </div>
            <!-- clone 路径 -->
            <div :class="['rounded-xl border-2 p-3 transition-all duration-300', pbCloneDone ? 'border-emerald-400 bg-emerald-50' : pbCloneBusy ? 'border-cyan-400 bg-cyan-50' : 'border-slate-200 bg-white']">
              <div class="flex items-center justify-between mb-2">
                <span class="text-sm font-semibold text-slate-700">⚡ prototype.clone()</span>
                <span class="text-xs font-mono text-emerald-700">⏱ {{ pbCloneElapsed }} ms</span>
              </div>
              <div v-if="pbClones.length === 0" class="text-xs text-slate-400 py-6 text-center transition-all duration-300">
                {{ pbCloneBusy ? '正在复制内存中的原型…' : '点击「仅 clone()」或「对比播放」快速生成实例' }}
              </div>
              <div v-else class="space-y-2">
                <div v-for="c in pbClones" :key="c.id"
                  class="rounded-lg bg-white border border-emerald-200 px-2.5 py-1.5 transition-all duration-500">
                  <div class="flex items-center justify-between text-xs">
                    <span class="font-semibold text-emerald-700">{{ pbProto.icon }} {{ c.name }}</span>
                    <span class="font-mono text-emerald-600">8 ms / 批</span>
                  </div>
                  <div class="text-[11px] text-slate-500 mt-0.5">hp={{ c.hp }} · atk={{ c.atk }} · speed={{ c.speed }} · 技能={{ pbProto.skills.join(' / ') }}</div>
                </div>
              </div>
              <div class="mt-2 text-[11px] text-slate-500">只分配内存并复制字段：不读盘、不解析、不重新初始化</div>
            </div>
          </div>
          <div v-if="pbLog.length" class="mt-3 bg-slate-900 rounded-xl p-3 max-h-40 overflow-y-auto">
            <p v-for="(line, i) in pbLog" :key="i" class="text-xs font-mono text-emerald-300 leading-relaxed">▸ {{ line }}</p>
          </div>
          <p v-else class="mt-3 text-xs text-slate-400">点击「对比播放」：先看 new() 逐步初始化的慢路径，再看 clone() 从原型瞬间复制 3 个实例。</p>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4 mt-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>注意克隆出的实例保留了完整的配置（hp / atk / speed / skills），但它们<strong>不共享同一份运行时状态</strong>——每个副本可以单独改属性、单独受伤、单独升级。这才是原型模式相对「直接复用同一个对象」的关键区别：<strong>复制的是状态，而不是共享引用</strong>。</p>
        </aside>
      </section>
      <!-- 11. 完整实现 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          完整实现：原型注册表 + 防御性深拷贝 + 覆盖参数
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的知识合成一个可用的实现：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">register</code> 时做防御性深拷贝并拒绝重复注册；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">create</code> 时先深拷贝原型、自动分配新 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id</code>，再应用少量覆盖参数（名字、血量等）；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">snapshot</code> 返回原型的只读副本用于排查/展示，外部怎么改都污染不到注册表。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="prototypeRegistryCode" title="enemy-registry.ts — 原型注册表（深拷贝 + 覆盖 + 保护）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="prototypeRegistryOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>克隆 + 覆盖的力量</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">create('goblin', { name: '哥布林精英', hp: 60 })</code> 不需要再写一个「精英哥布林」配置，也不需要在外部手动逐字段拼接；少量差异用覆盖参数表达，其余全部继承原型。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>id 由注册表分配</strong>：克隆体不应带着原型里的旧 id（如果有）；把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id</code> 在 clone 之后重置并递增分配，避免多个实例撞 id。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>防御性拷贝两头都要做</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">register</code> 拷贝传入对象（防止将来调用方修改它）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">snapshot</code> 拷贝返回对象（防止外部通过返回值改注册表）。否则注册表的「唯一数据源」身份会被慢慢腐蚀。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>扩展：异步预加载</strong>：真实游戏/后端里原型初始化往往需要异步加载资源。常见做法是启动阶段并行加载所有模板并调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">register</code>，运行时就只剩同步的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">create</code>，热路径零等待。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>原型注册表是「<strong>只读模板 + 工厂式克隆</strong>」的结合：把模板当作不可变数据，任何创建都通过 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">create(kind, overrides)</code> 返回全新副本；配合单元测试断言「修改任意克隆体不会影响原型和其他克隆体」。当模板数量变多时，注册表还可以按类别分组（敌人/道具/技能）或按环境覆盖（开发/线上配置）。</p>
        </aside>
      </section>
      <!-- 12. 常见错误 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          常见错误与避坑指南
        </h2>
        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>以为展开运算符是深拷贝</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">{ ...obj }</code> 只复制第一层；嵌套的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">stats</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">skills</code> 仍然共享。改副本嵌套字段会连带改原型——先判断数据结构层次，需要独立就深拷贝。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用 JSON 克隆处理特殊类型</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Date</code> 变字符串、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Map</code>/<code class="bg-slate-100 px-1 rounded text-xs font-mono">Set</code> 变空对象、<code class="bg-slate-100 px-1 rounded text-xs font-mono">undefined</code> 字段消失、循环引用抛错。数据里出现这些类型时改用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">structuredClone</code> 或手写深拷贝。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用 structuredClone 克隆类实例</strong>：原型链与类方法全部丢失，方法调用时报 <code class="bg-slate-100 px-1 rounded text-xs font-mono">xxx is not a function</code>；而且克隆出的对象 <code class="bg-slate-100 px-1 rounded text-xs font-mono">instanceof</code> 判断会失败。类实例请实现自己的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">clone()</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用 Object.create 当克隆</strong>：它只是建立了原型链继承关系，子对象共享原型属性，修改原型会波及所有子对象。这和「复制一份独立状态」完全相反。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>注册表存了外部引用</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">registry.set(kind, proto)</code> 直接存调用方传入的对象，之后调用方改了这个对象（哪怕只是 push 一个技能），注册表里的模板就悄悄变了。注册时必须克隆。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>克隆后忘记重置运行时字段</strong>：原型上带着 <code class="bg-slate-100 px-1 rounded text-xs font-mono">id</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">selected</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">isDead</code> 或事件监听器，克隆体继承了这些状态，导致两个实例撞 id、幽灵回调重复触发。clone() 里显式重置/清空运行时字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>给不可克隆的对象套原型模式</strong>：数据库连接、WebSocket、DOM 事件监听器、文件句柄、闭包引用的外部状态——机械深拷贝要么报错，要么复制出两个假对象共享同一个底层资源。识别出「共享资源字段」，要么不复制（置空后重新注入），要么根本不用原型模式。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>对 Vue reactive 代理直接 structuredClone</strong>：会抛出 DataCloneError。先 <code class="bg-slate-100 px-1 rounded text-xs font-mono">toRaw</code> 或换用 JSON/手写拷贝；复杂状态尽量用纯对象 + 不可变替换。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>所有创建都硬套原型</strong>：如果对象只有几个简单字段、每次创建都依赖不同的参数，直接构造/工厂更清晰。原型模式是为了复用「已有状态/昂贵初始化」，不是替代所有构造函数。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：校验「修改副本不影响原型」要写进测试</strong><br/>
            深拷贝最容易在「新增嵌套字段」后失效：原来的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">clone()</code> 只复制了旧字段，新加的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">buffs</code> 数组被漏掉，测试不覆盖就上线了。为每个原型类写一个测试：克隆 → 修改每一层可变的嵌套字段 → 断言原型与克隆体都不受影响；或者把 clone 写成结构化复制（structuredClone/手写通用深拷贝），减少漏字段的可能。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot Resource 的默认共享行为</strong><br/>
            Godot 中 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Resource</code> 是有引用缓存的，多个节点通过 Inspector 拖同一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">.tres</code> 默认拿到的是同一份实例。不 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Duplicate(true)</code> 就直接改模板字段，会同时影响所有使用者，甚至写回资源文件。养成「模板只读、克隆后再改」的纪律。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断该用哪种拷贝，可以看这张小抄：<strong>扁平配置/不可变更新的一层 → 展开运算符；纯 JSON 数据 → JSON 克隆（接受丢失特殊类型）；含 Date/Map/Set/循环的普通对象 → structuredClone；带方法/继承的类实例 → 手写 clone() 并在子类覆写；带外部资源的对象 → 不该整对象克隆，拆分数据与资源。</strong></p>
        </aside>
      </section>
      <!-- 13. 小结 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span>
          小结
        </h2>
        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话定义</strong>：原型模式通过克隆已有对象来创建新对象，跳过重复的构造与初始化，同时让调用方不依赖具体类。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结构</strong>：Prototype（声明 clone）、ConcretePrototype（实现复制、保留子类）、PrototypeRegistry（按 key 存原型并产出克隆体）、Client（拿到副本再微调）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心难点</strong>：浅拷贝 vs 深拷贝——嵌套对象/数组/Map/Set 是否共享；类实例要手写 clone 保留原型链，普通数据可用 structuredClone。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>前端</strong>：模板配置克隆、不可变更新、撤销历史快照、DOM cloneNode；注意 reactive 代理不能直接 structuredClone。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>后端·Go</strong>：显式 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Clone()</code> 重分配切片与 map；注册表注册/返回都要防御性拷贝；protobuf 可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">proto.Clone</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>游戏 Godot+C#</strong>：Resource 模板 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate(true)</code> 深拷贝；模板只读、克隆后再改；节点实例化用 PackedScene。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与工厂/构建器/备忘录</strong>：原型强调「从已有状态复制」；工厂强调「按类型创建」；构建器强调「分步装配」；备忘录强调「保存与恢复状态」。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          原型模式的核心价值是<strong>把「创建对象」变成「复制一个已经就绪的对象」</strong>：配置解析、资源加载、复杂计算只做一次，之后通过克隆快速产出独立实例。只要守住「<strong>模板只读、拷贝够深、运行时字段重置</strong>」三条纪律，它就能在游戏生成、模板系统、状态快照中稳定发挥作用。下一节进入<strong>拦截过滤器模式</strong>——从「创建型」回到「处理请求的管道」，看过滤器链如何统一处理请求与响应。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把原型模式想成前端的「模板克隆 + 不可变更新」：从一份配置模板深拷贝出可编辑副本，或者在 state 更新时「复制上层、改副本、整体替换」。记住最关键的直觉：<strong>浅拷贝复制的是地址，深拷贝复制的是内容</strong>——先看清你的数据有几层、哪些是可变的，再决定复制到哪一层。</p>
        </aside>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Memento'" text="← 上一节：备忘录模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'InterceptorFilter'" text="下一节：拦截过滤器模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, reactive, computed, onUnmounted } from 'vue'

// ============ 目录 ============
const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '浅拷贝 vs 深拷贝' },
  { id: 'sec-5', name: '克隆工具箱' },
  { id: 'sec-6', name: '前端：模板与不可变更新' },
  { id: 'sec-7', name: '后端·Go：原型注册表' },
  { id: 'sec-8', name: '游戏：敌人/子弹模板' },
  { id: 'sec-9', name: '🎬 动画演示 A' },
  { id: 'sec-10', name: '🎬 动画演示 B' },
  { id: 'sec-11', name: '完整实现' },
  { id: 'sec-12', name: '常见错误' },
  { id: 'sec-13', name: '小结' },
]

// ============ 文本图示 ============
const prototypeOverviewDiagram = `原型模式解决的核心问题：不重新走「构造 + 初始化」，直接复制已就绪对象

  ┌─────────────┐   clone()   ┌─────────────┐
  │  Prototype  │ ──────────▶ │  Clone #1   │
  │ name=剑士    │             │ name=剑士    │
  │ stats ──────┼──共享? ────▶ │ stats       │
  └─────────────┘             └─────────────┘

  浅拷贝：只复制第一层，嵌套对象/数组仍指向同一块内存（⚠ 联动修改）
  深拷贝：递归复制每一层，副本与原型完全独立（✅ 互不影响）
  原型注册表：Map<kind, prototype>，clone(kind) 按类型快速产出新实例

  判断口诀：已有好对象 + 克隆比新建便宜 + 副本要独立`

const prototypeStructureDiagram = `<<interface>> Prototype
        + clone(): Prototype
        ▲
        │ implements
  ┌─────┴──────────────┐
ConcretePrototype   PrototypeRegistry
- name / stats      - map: Map<string, Prototype>
+ clone()           + register(key, proto)
                    + create(key, overrides)
                          │
Client ──▶ registry.create('goblin') ──▶ 克隆出的新对象
                                         （无需知道具体类）`

const summaryCard = `┌──────────────────────────────────────────────────────────┐
│                   原型模式 Prototype                      │
├──────────────────────────────────────────────────────────┤
│ 本质：克隆已有对象来创建新对象，跳过重复初始化             │
│ 结构：Prototype / ConcretePrototype / Registry / Client   │
│ 口诀：模板只读 + 拷贝够深 + 运行时字段重置                │
├──────────────────────────────────────────────────────────┤
│ 浅拷贝 vs 深拷贝                                           │
│  浅拷贝：展开 {...obj} / Object.assign / slice → 共享嵌套 │
│  深拷贝：structuredClone / 手写 clone / JSON（有损）      │
│  类实例：手写 clone() 保留原型链与子类类型                │
│  structuredClone：丢原型、不能克隆函数/DOM/Proxy          │
├──────────────────────────────────────────────────────────┤
│ 场景落点                                                   │
│  前端 : 模板配置克隆 / 不可变更新 / 撤销快照 / cloneNode  │
│  后端 : Go 显式 Clone 重分配切片·map / 注册表 / proto.Clone│
│  游戏 : Godot Resource.Duplicate(true) 敌人·子弹模板      │
│  工程 : 合同模板 / 服装样板 / 邮件模板                     │
├──────────────────────────────────────────────────────────┤
│ vs 工厂  ：工厂按类型新建；原型从已有状态复制             │
│ vs 构建器：构建器分步装配；原型一步克隆                   │
│ vs 备忘录：备忘录重状态恢复；原型重创建独立副本           │
└──────────────────────────────────────────────────────────┘`

// ============ 代码示例 ============
const shallowDeepCode = `interface EnemyConfig {
  name: string
  stats: { hp: number; atk: number }
  skills: string[]
}
const prototype: EnemyConfig = {
  name: '哥布林',
  stats: { hp: 30, atk: 5 },
  skills: ['挥砍'],
}
// ---------- 浅拷贝：展开运算符 ----------
const shallow: EnemyConfig = { ...prototype }
shallow.name = '哥布林弓箭手'      // 顶层原始值独立：原型 name 不变
shallow.stats.hp = 50              // 嵌套对象共享：原型 stats.hp 也变 50!
shallow.skills.push('射箭')         // 数组共享：原型 skills 也多了 '射箭'!
console.log(prototype.name, prototype.stats.hp, prototype.skills)
// 哥布林 50 [ '挥砍', '射箭' ]   ← 原型被意外修改了
// ---------- 深拷贝：structuredClone ----------
const deep: EnemyConfig = structuredClone(prototype)
deep.stats.hp = 99
deep.skills.push('投石')
deep.name = '哥布林法师'
console.log(prototype.stats.hp, prototype.skills)
// 50 [ '挥砍', '射箭' ]   ← 原型完全不受影响
console.log(deep.stats.hp, deep.skills)
// 99 [ '挥砍', '射箭', '投石' ]
// ---------- 手动逐层深拷贝（不依赖 API） ----------
const manual: EnemyConfig = {
  name: prototype.name,
  stats: { ...prototype.stats },
  skills: [...prototype.skills],
}
manual.stats.atk = 999
console.log(prototype.stats.atk) // 5（独立副本）
// 注意：JSON.parse(JSON.stringify(prototype)) 也能深拷贝普通数据，
// 但会丢失 Date / Map / Set / undefined，并会在循环引用时抛错。`
const cloneToolboxCode = `// 1) structuredClone：现代浏览器 / Node 17+ 内置深拷贝
const original = { name: '剑士', stats: { hp: 100 }, tags: ['近战'] }
const copy = structuredClone(original)
copy.stats.hp = 1
console.log(original.stats.hp) // 100
// 坑：structuredClone 会丢失原型链（类实例变成普通对象）
class Hero {
  constructor(public name: string, public hp: number) {}
  greet(): string { return 'hi ' + this.name }
}
const h = new Hero('剑士', 100)
const hCopy = structuredClone(h)
console.log(hCopy instanceof Hero) // false
// 想调用 hCopy.greet() 会运行时报错：greet is not a function
// 2) 类上实现多态 clone()：保留子类类型与子类字段
abstract class Unit {
  constructor(public name: string, public hp: number) {}
  abstract clone(): Unit
}
class Soldier extends Unit {
  constructor(name: string, hp: number, public atk: number) {
    super(name, hp)
  }
  clone(): Soldier {
    return new Soldier(this.name, this.hp, this.atk)
  }
}
class Boss extends Soldier {
  constructor(name: string, hp: number, atk: number, public phase: number) {
    super(name, hp, atk)
  }
  clone(): Boss {
    return new Boss(this.name, this.hp, this.atk, this.phase)
  }
}
const b: Unit = new Boss('魔王', 500, 40, 2)
const b2 = b.clone()
console.log(b2 instanceof Boss, (b2 as Boss).phase) // true 2
// 3) Object.create(proto)：这是「原型继承」不是「复制对象」
const base = { hp: 100 }
const child = Object.create(base)
child.atk = 10
console.log(child.hp, base.atk) // 100 undefined（hp 沿原型链查找）
base.hp = 50
console.log(child.hp) // 50（修改原型会影响所有子对象！）
// 4) 带循环引用的手写深拷贝（用 WeakMap 记录已复制对象）
function deepClone<T>(value: T, seen = new WeakMap<object, unknown>()): T {
  if (value === null || typeof value !== 'object') return value
  if (value instanceof Date) return new Date(value.getTime()) as unknown as T
  if (value instanceof Map) {
    const out = new Map()
    seen.set(value, out)
    value.forEach((v, k) => out.set(k, deepClone(v, seen)))
    return out as unknown as T
  }
  if (seen.has(value)) return seen.get(value) as T
  const out: Record<string, unknown> = Array.isArray(value) ? [] : {}
  seen.set(value, out)
  for (const key of Object.keys(value as Record<string, unknown>)) {
    out[key] = deepClone((value as Record<string, unknown>)[key], seen)
  }
  return out as T
}`
const frontendTemplateCode = `interface WidgetTemplate {
  type: string
  label: string
  style: { color: string; size: number }
  props: { placeholder: string }
  options: string[]
}
// 后台配置的模板：只读样板，页面只从这里克隆
const widgetTemplates: Record<string, WidgetTemplate> = {
  search: {
    type: 'search',
    label: '搜索框',
    style: { color: '#0ea5e9', size: 14 },
    props: { placeholder: '请输入关键词' },
    options: ['按名称', '按标签'],
  },
  select: {
    type: 'select',
    label: '下拉选择',
    style: { color: '#8b5cf6', size: 14 },
    props: { placeholder: '请选择' },
    options: ['选项A', '选项B'],
  },
}
// 从模板克隆出可编辑配置：深拷贝避免污染模板
function createWidget(name: string, overrides: Partial<WidgetTemplate> = {}): WidgetTemplate {
  const template = widgetTemplates[name]
  if (!template) throw new Error('模板不存在: ' + name)
  // 注意：先深拷贝模板，再合并覆盖字段
  return Object.assign(structuredClone(template), overrides)
}
const widget = createWidget('search', { label: '订单搜索' })
widget.style.color = '#ef4444'         // 改副本的嵌套字段
widget.options.push('按金额')            // 改副本的数组
console.log(widgetTemplates.search.label)   // '搜索框'（模板没变）
console.log(widgetTemplates.search.options) // ['按名称', '按标签']（模板没被 push 污染）
console.log(widget.label, widget.options)   // 订单搜索 ['按名称', '按标签', '按金额']
// ---------- 不可变更新：克隆旧状态再整体替换 ----------
interface EditorState {
  widgets: WidgetTemplate[]
  selectedIndex: number
}
function updateLabel(state: EditorState, index: number, label: string): EditorState {
  const next = structuredClone(state) // 历史快照 / 旧 state 保持不变
  next.widgets[index].label = label
  return next
}
const s1: EditorState = { widgets: [widget], selectedIndex: 0 }
const s2 = updateLabel(s1, 0, '新标签')
console.log(s1.widgets[0].label, s2.widgets[0].label) // 订单搜索 新标签（旧 state 未被修改）
// 若只改数组里某一条：按需克隆，避免整份状态深拷贝
const list = [widget]
const updated = list.map((item, i) =>
  i === 0 ? { ...item, label: '按需克隆' } : item,
)
console.log(list[0].label, updated[0].label) // 订单搜索 按需克隆`
const goPrototypeCode = `package main
import "fmt"
type Enemy struct {
	Name   string
	Hp     int
	Atk    int
	Skills []string
	Meta   map[string]int
}
// Clone 深拷贝：切片与 map 都必须重新分配
func (e *Enemy) Clone() *Enemy {
	return &Enemy{
		Name:   e.Name,
		Hp:     e.Hp,
		Atk:    e.Atk,
		Skills: append([]string(nil), e.Skills...),
		Meta:   cloneMap(e.Meta),
	}
}
func cloneMap(src map[string]int) map[string]int {
	dst := make(map[string]int, len(src))
	for k, v := range src {
		dst[k] = v
	}
	return dst
}
type Registry map[string]*Enemy
func (r Registry) Register(kind string, proto *Enemy) {
	// 注册时存一份防御性副本，避免外部修改污染原型
	r[kind] = proto.Clone()
}
func (r Registry) Create(kind string) *Enemy {
	proto, ok := r[kind]
	if !ok {
		panic("prototype not found: " + kind)
	}
	return proto.Clone()
}
func main() {
	registry := Registry{}
	registry.Register("goblin", &Enemy{
		Name:   "哥布林",
		Hp:     30,
		Atk:    5,
		Skills: []string{"挥砍", "投石"},
		Meta:   map[string]int{"armor": 1},
	})
	g1 := registry.Create("goblin")
	g2 := registry.Create("goblin")
	g1.Hp = 60
	g1.Skills[0] = "火球"
	g1.Meta["armor"] = 9
	fmt.Println("g2:", g2.Hp, g2.Skills, g2.Meta)
	// g2: 30 [挥砍 投石] map[armor:1]   ← 副本互不影响
	fmt.Println("g1:", g1.Hp, g1.Skills, g1.Meta)
	// g1: 60 [火球 投石] map[armor:9]
}`
const godotCloneCode = `using Godot;
// 原型 A：敌人模板（可在 Inspector 中配置并保存为 .tres）
[GlobalClass]
public partial class EnemyTemplate : Resource
{
    [Export] public string DisplayName { get; set; } = "哥布林";
    [Export] public int MaxHp { get; set; } = 30;
    [Export] public int Attack { get; set; } = 5;
    [Export] public float MoveSpeed { get; set; } = 120f;
    [Export] public Godot.Collections.Array<string> Skills { get; set; } = new();
    [Export] public Texture2D? Sprite { get; set; }
    // true = 连同子资源一起深拷贝
    public EnemyTemplate CloneTemplate()
    {
        return (EnemyTemplate)Duplicate(true);
    }
}
// 原型 B：子弹模板
[GlobalClass]
public partial class BulletTemplate : Resource
{
    [Export] public float Speed { get; set; } = 600f;
    [Export] public int Damage { get; set; } = 10;
    [Export] public Color Tint { get; set; } = Colors.White;
}
// 使用示例：从模板克隆，只改副本
public partial class EnemySpawner : Node2D
{
    [Export] public EnemyTemplate GoblinPrototype = new();
    [Export] public PackedScene EnemyScene = null!;
    [Export] public BulletTemplate ArrowPrototype = new();
    public EnemyTemplate MakeEliteGoblin()
    {
        var cfg = GoblinPrototype.CloneTemplate(); // 深拷贝，不改模板
        cfg.DisplayName = "哥布林精英";
        cfg.MaxHp = GoblinPrototype.MaxHp * 2;
        cfg.Attack = GoblinPrototype.Attack + 3;
        cfg.Skills.Add("狂暴");
        // 之后可交给 PackedScene.Instantiate 出来的节点使用：
        // var node = EnemyScene.Instantiate<EnemyNode>();
        // AddChild(node); node.ApplyTemplate(cfg);
        return cfg;
    }
    public void FireArrow(int damage)
    {
        var cfg = (BulletTemplate)ArrowPrototype.Duplicate(true); // 独立副本
        cfg.Damage = damage;        // 只改这个子弹
        cfg.Tint = new Color(1, 0.4f, 0.1f);
        GD.Print("发射伤害 " + cfg.Damage + " 的火焰箭；箭矢原型伤害仍为 " + ArrowPrototype.Damage);
    }
}`
const prototypeRegistryCode = `interface Modifier {
  name: string
  value: number
}
interface Enemy {
  id: number
  kind: string
  name: string
  hp: number
  atk: number
  speed: number
  modifiers: Modifier[]
}
type EnemyOverrides = Partial<Pick<Enemy, 'name' | 'hp' | 'atk'>>
class EnemyPrototypeRegistry {
  private prototypes = new Map<string, Enemy>()
  private nextId = 0
  register(kind: string, proto: Omit<Enemy, 'id'>): void {
    if (this.prototypes.has(kind)) {
      throw new Error('原型已注册: ' + kind)
    }
    // 防御性深拷贝：之后外部修改传入对象不会污染注册表
    this.prototypes.set(kind, structuredClone({ ...proto, id: 0 }))
  }
  create(kind: string, overrides: EnemyOverrides = {}): Enemy {
    const proto = this.prototypes.get(kind)
    if (!proto) throw new Error('未知原型: ' + kind)
    const clone = structuredClone(proto) // 深拷贝：modifiers 数组也是独立的
    clone.id = ++this.nextId            // 运行时字段：重新分配 id
    if (overrides.name !== undefined) clone.name = overrides.name
    if (overrides.hp !== undefined) clone.hp = overrides.hp
    if (overrides.atk !== undefined) clone.atk = overrides.atk
    return clone
  }
  snapshot(kind: string): Enemy | undefined {
    const proto = this.prototypes.get(kind)
    return proto ? structuredClone(proto) : undefined // 返回副本，保护注册表
  }
}
const registry = new EnemyPrototypeRegistry()
registry.register('goblin', {
  kind: 'goblin',
  name: '哥布林',
  hp: 30,
  atk: 5,
  speed: 120,
  modifiers: [{ name: '脆皮', value: 1 }],
})
registry.register('orc', {
  kind: 'orc',
  name: '兽人',
  hp: 80,
  atk: 12,
  speed: 80,
  modifiers: [{ name: '重甲', value: 3 }],
})
const g1 = registry.create('goblin')
const g2 = registry.create('goblin', { name: '哥布林精英', hp: 60 })
const o1 = registry.create('orc')
// 修改副本不会影响原型，也不会影响其他副本
g1.modifiers.push({ name: '狂暴', value: 2 })
g1.hp = 10
console.log('g1:', g1.id, g1.name, g1.hp, g1.modifiers.length)
console.log('g2:', g2.id, g2.name, g2.hp, g2.modifiers.length)
console.log('o1:', o1.id, o1.name, o1.hp, o1.modifiers.length)
console.log('goblin 原型 hp / modifiers:', registry.snapshot('goblin')?.hp, registry.snapshot('goblin')?.modifiers.length)
console.log('已注册原型数:', 2)`
const prototypeRegistryOutput = `g1: 1 哥布林 10 2
g2: 2 哥布林精英 60 1
o1: 3 兽人 80 1
goblin 原型 hp / modifiers: 30 1
已注册原型数: 2`
// ============ 动画 A：浅拷贝 vs 深拷贝 ============
interface HeroStats {
  hp: number
  atk: number
}
interface HeroProto {
  name: string
  stats: HeroStats
}

const protoHero = reactive<HeroProto>({ name: '剑士', stats: { hp: 100, atk: 20 } })
const cloneHero = ref<HeroProto | null>(null)
const cloneMode = ref<'none' | 'shallow' | 'deep'>('none')
const paWarn = ref(false)
const paOk = ref(false)
const paLog = ref<string[]>([])

const paStageText = computed(() => {
  if (paWarn.value) return '⚠️ 浅拷贝：原型被联动修改'
  if (paOk.value) return '✅ 深拷贝：原型不受影响'
  if (cloneMode.value === 'shallow') return '🔗 浅拷贝完成：共享 #A'
  if (cloneMode.value === 'deep') return '🧬 深拷贝完成：独立 #B'
  return '⚪ 待机'
})

const paStageClass = computed(() => {
  if (paWarn.value) return 'bg-red-100 text-red-700'
  if (paOk.value) return 'bg-emerald-100 text-emerald-700'
  if (cloneMode.value === 'shallow') return 'bg-purple-100 text-purple-700'
  if (cloneMode.value === 'deep') return 'bg-emerald-100 text-emerald-700'
  return 'bg-slate-100 text-slate-500'
})

const paReset = () => {
  protoHero.name = '剑士'
  protoHero.stats.hp = 100
  protoHero.stats.atk = 20
  cloneHero.value = null
  cloneMode.value = 'none'
  paWarn.value = false
  paOk.value = false
  paLog.value = []
}

const paShallow = () => {
  paReset()
  cloneMode.value = 'shallow'
  // 浅拷贝：stats 直接共享同一个对象引用
  cloneHero.value = { name: protoHero.name, stats: protoHero.stats }
  paLog.value.push('浅拷贝：clone = { ...hero } —— 顶层字段复制，stats 仍指向同一个对象 #A')
}

const paDeep = () => {
  paReset()
  cloneMode.value = 'deep'
  // 深拷贝：stats 重新创建独立对象
  cloneHero.value = { name: protoHero.name, stats: { ...protoHero.stats } }
  paLog.value.push('深拷贝：cloneHero.stats = { ...hero.stats } —— 生成了独立对象 #B')
}

const paModifyHp = () => {
  if (!cloneHero.value) return
  cloneHero.value.stats.hp += 10
  if (cloneMode.value === 'shallow') {
    paWarn.value = true
    paOk.value = false
    paLog.value.push('⚠️ 修改 clone.stats.hp += 10 → 原型 stats.hp 也变成 ' + protoHero.stats.hp + '（共享 #A）')
  } else {
    paOk.value = true
    paWarn.value = false
    paLog.value.push('✅ 修改 clone.stats.hp += 10 → 原型仍是 ' + protoHero.stats.hp + '（副本使用独立 #B）')
  }
}

const paModifyName = () => {
  if (!cloneHero.value) return
  cloneHero.value.name = cloneHero.value.name === '剑士' ? '法师' : '剑士'
  paLog.value.push('修改 clone.name → 原型 name 仍为 ' + protoHero.name + '（顶层原始值永远独立复制）')
}

// ============ 动画 B：克隆创建流程 vs new 初始化 ============
type ProtoKind = 'goblin' | 'orc' | 'slime'

interface ProtoConfig {
  kind: ProtoKind
  name: string
  icon: string
  hp: number
  atk: number
  speed: number
  skills: string[]
}

const protoList: ProtoConfig[] = [
  { kind: 'goblin', name: '哥布林', icon: '👺', hp: 30, atk: 5, speed: 120, skills: ['挥砍', '投石'] },
  { kind: 'orc', name: '兽人', icon: '👹', hp: 80, atk: 12, speed: 80, skills: ['重击', '战吼'] },
  { kind: 'slime', name: '史莱姆', icon: '🟢', hp: 20, atk: 3, speed: 60, skills: ['分裂', '酸液'] },
]

const pbKind = ref<ProtoKind>('goblin')
const pbProto = computed(() => protoList.find((p) => p.kind === pbKind.value) ?? protoList[0])

const pbNewStepDefs = ['读取 JSON 配置', '解析 12 个字段', '加载纹理资源', '初始化 AI 状态机', '注册碰撞体']

const pbNewSteps = ref<string[]>([])
const pbNewElapsed = ref(0)
const pbNewBusy = ref(false)
const pbNewDone = ref(false)

const pbCloneBusy = ref(false)
const pbCloneElapsed = ref(0)
const pbCloneDone = ref(false)
const pbCloneCount = ref(0)
const pbClones = ref<{ id: number; name: string; hp: number; atk: number; speed: number }[]>([])

const pbPhase = ref<'idle' | 'new' | 'clone' | 'done'>('idle')
const pbLog = ref<string[]>([])

let pbTimers: number[] = []
const pbLater = (fn: () => void, ms: number) => {
  pbTimers.push(window.setTimeout(fn, ms))
}
const clearPbTimers = () => {
  pbTimers.forEach((id) => window.clearTimeout(id))
  pbTimers = []
}

const pbBusy = computed(() => pbNewBusy.value || pbCloneBusy.value)
const pbNewProgress = computed(() =>
  Math.round((pbNewSteps.value.length / pbNewStepDefs.length) * 100),
)

const pbStageText = computed(() => {
  if (pbPhase.value === 'idle') return '⚪ 待机'
  if (pbPhase.value === 'new') {
    return pbNewDone.value ? '🏗️ new 完成（1200ms）' : '🏗️ new 重新初始化中…'
  }
  if (pbPhase.value === 'clone') return '⚡ clone() 复制中…'
  return '✅ 对比完成'
})

const pbStageClass = computed(() => {
  if (pbPhase.value === 'idle') return 'bg-slate-100 text-slate-500'
  if (pbPhase.value === 'new') return 'bg-amber-100 text-amber-700'
  if (pbPhase.value === 'clone') return 'bg-cyan-100 text-cyan-700'
  return 'bg-emerald-100 text-emerald-700'
})

const pbReset = () => {
  clearPbTimers()
  pbNewSteps.value = []
  pbNewElapsed.value = 0
  pbNewBusy.value = false
  pbNewDone.value = false
  pbCloneBusy.value = false
  pbCloneElapsed.value = 0
  pbCloneDone.value = false
  pbCloneCount.value = 0
  pbClones.value = []
  pbPhase.value = 'idle'
  pbLog.value = []
}

const selectPbKind = (kind: ProtoKind) => {
  pbKind.value = kind
  pbReset()
}

const pbRunNew = (after?: () => void) => {
  clearPbTimers()
  pbPhase.value = 'new'
  pbNewBusy.value = true
  pbNewSteps.value = []
  pbNewElapsed.value = 0
  pbNewDone.value = false
  pbLog.value.push('🏗️ new ' + pbProto.value.name + '()：从零初始化（模拟 1200ms）')

  pbNewStepDefs.forEach((step, i) => {
    pbLater(() => {
      pbNewSteps.value.push(step)
      pbNewElapsed.value = Math.round(((i + 1) / pbNewStepDefs.length) * 1200)
      pbLog.value.push('  [new] ' + step + ' … 累计 ' + pbNewElapsed.value + 'ms')
      if (i === pbNewStepDefs.length - 1) {
        pbNewBusy.value = false
        pbNewDone.value = true
        pbNewElapsed.value = 1200
        pbLog.value.push('🏗️ 新实例初始化完成，总耗时 1200ms（才得到 1 个实例）')
        if (after) pbLater(after, 400)
      }
    }, 420 * (i + 1))
  })
}

const pbRunClone = () => {
  const proto = pbProto.value
  pbPhase.value = 'clone'
  pbCloneBusy.value = true
  pbLog.value.push('⚡ prototype.clone()：直接复制常驻内存的原型 ' + proto.name)

  pbLater(() => {
    pbCloneElapsed.value = 8
    pbCloneBusy.value = false
    pbCloneDone.value = true
    pbPhase.value = 'done'
    const next: { id: number; name: string; hp: number; atk: number; speed: number }[] = []
    for (let i = 0; i < 3; i++) {
      pbCloneCount.value += 1
      next.push({
        id: pbCloneCount.value,
        name: proto.name + ' #' + pbCloneCount.value,
        hp: proto.hp,
        atk: proto.atk,
        speed: proto.speed,
      })
    }
    pbClones.value = next
    pbLog.value.push('⚡ 8ms 复制出 3 个实例，hp/atk/speed/技能全部继承自原型，无需重新读盘或初始化')
  }, 450)
}

const pbRunAll = () => {
  pbReset()
  pbRunNew(() => {
    pbRunClone()
  })
}

const pbCloneNow = () => {
  pbReset()
  pbRunClone()
}

const pbNewOnly = () => {
  pbReset()
  pbRunNew()
}

onUnmounted(() => {
  clearPbTimers()
})
</script>

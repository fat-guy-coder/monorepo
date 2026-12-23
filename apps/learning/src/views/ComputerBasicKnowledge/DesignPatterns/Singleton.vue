<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">单例模式 Singleton</h1>
          <p class="text-sm text-slate-500 mt-1">确保一个类只有一个实例，并提供全局访问点：从懒汉 / 饿汉 / 双检锁 / 静态内部类 / 枚举，到 TS 模块单例、Go sync.Once、Godot Autoload</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">创建型模式</span>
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
          <strong>单例模式（Singleton Pattern）</strong>是一种创建型设计模式：它保证一个类<strong>只有一个实例</strong>，
          并提供一个<strong>全局访问点</strong>来获取这个实例。关键词有两个——「<strong>唯一</strong>」和「<strong>受控访问</strong>」。
          它不是「随手把对象挂到全局」，而是把「创建」这件事锁进类内部，外部只能通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">getInstance()</code> 拿。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          它解决的问题很具体：系统里某些资源<strong>本质上只应该有一份</strong>，例如全局配置、日志器、连接池、缓存、事件总线、音频管理器。
          如果每个调用方都各自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 一份，就会出现三件麻烦事：
          ① 资源重复创建（连接池变成「连接散池」、内存翻倍）；
          ② 状态不一致（A 改了配置，B 读到的还是旧值）；
          ③ 生命周期失控（不知道该在什么时候销毁、销毁几次）。
        </p>
        <div class="mb-4"> <Code language="text" :code="problemDiagram" title="🧭 没有单例 vs 有单例" :hiddenToolbar="true" /> </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">💎 唯一实例</p>
            <p class="text-xs text-cyan-700 leading-relaxed">私有构造函数挡住外部 <code class="font-mono">new</code>，类内部只创建一次，之后永远复用同一个对象。</p>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">🚪 全局访问点</p>
            <p class="text-xs text-violet-700 leading-relaxed"><code class="font-mono">getInstance()</code> 是唯一的入口：延迟创建、线程安全、访问控制都收敛到这里。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🛡️ 共享状态一致</p>
            <p class="text-xs text-emerald-700 leading-relaxed">所有模块看到的是同一份配置、同一套缓存、同一个事件总线，不会出现「各说各话」。</p>
          </div>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 单例就像前端的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Pinia</code> store：同一个应用里，任何组件调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useUserStore()</code> 拿到的都是同一份 state， 而不是各组件自己复制一份用户信息。再比如 <code class="bg-purple-100 px-1 rounded text-xs font-mono">export const router = createRouter(...)</code> 所在的模块只执行一次， 所有 <code class="bg-purple-100 px-1 rounded text-xs font-mono">import router from "@/router"</code> 拿到的都是同一个路由器实例——这就是 ES Module 的天然单例。 </p> </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Go 没有类的概念，但单例思想无处不在：<code class="bg-teal-100 px-1 rounded text-xs font-mono">var db *sql.DB</code> 包级变量 + <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once</code> 就是最地道的单例； <code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql.DB</code> 本身就是一个并发安全的连接池单例，<code class="bg-teal-100 px-1 rounded text-xs font-mono">http.DefaultClient</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">flag.CommandLine</code> 也是同一思路。 区别在于：Go 更倾向于「包级变量 + 显式初始化」，而不是让业务代码到处调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">GetInstance()</code>。 </p> </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 单图像公司里的<strong>前台总机</strong>：全公司只有一个总机号码，谁找人都打这个号；客户不需要知道内部有多少分机，总机永远返回同一个转接入口。 再像一栋楼只有<strong>一个总电闸</strong>：所有房间共用同一个开关状态，不能你房间一个闸、我房间另一个闸——否则跳闸时谁都说不清到底断了哪个。 代价也很真实：总机只有一个人，一旦她请假（单例成瓶颈），全公司都打不通——这正是滥用单例的后果。 </p> </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>先记住一个判断标准：<strong>「这个对象的生命周期是不是整个应用？」</strong> 是，而且真的只能有一份（连接池、全局配置、日志器），才考虑单例。如果只是「懒得传参数」或者「很多地方都要用」， 那更可能是<strong>依赖注入</strong>要解决的问题，而不是单例。</p> </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：3 个要素 + 5 种写法
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          单例的结构是所有设计模式里最简单的：客户端不直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code>，
          而是通过类的静态方法拿到内部保存的唯一实例。结构简单，但<strong>「怎么保证唯一」</strong>在不同语言、不同并发模型下有很多写法。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色 / 要素</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端 / TS</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Singleton 单例类</td> <td class="px-4 py-2 border border-slate-200">保存唯一实例、控制创建、提供业务方法</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">class AppConfig</code></td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">type Config struct</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">private constructor</td> <td class="px-4 py-2 border border-slate-200">禁止外部直接实例化</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">private constructor()</code></td> <td class="px-4 py-2 border border-slate-200">未导出的 struct / 构造函数不导出</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">static instance</td> <td class="px-4 py-2 border border-slate-200">在类内部保存唯一实例的引用</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">private static instance</code></td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">var configInst *Config</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">getInstance() 访问点</td> <td class="px-4 py-2 border border-slate-200">懒加载 + 判空 + 返回实例，全系统唯一入口</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">static getInstance()</code></td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GetConfig() + sync.Once</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">Client 客户端</td> <td class="px-4 py-2 border border-slate-200">只通过访问点使用实例，不关心创建细节</td> <td class="px-4 py-2 border border-slate-200">组件 / store / API 封装</td> <td class="px-4 py-2 border border-slate-200">handler / service / repository</td> </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4"> <Code language="text" :code="structureDiagram" title="🏗️ 单例结构" :hiddenToolbar="true" /> </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">五种经典实现方式对比</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">创建时机</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">线程安全</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">延迟加载</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr class="bg-cyan-50/40"> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">懒汉式（Lazy）</td> <td class="px-4 py-2 border border-slate-200">第一次 getInstance()</td> <td class="px-4 py-2 border border-slate-200 text-red-600">❌ 不加锁不安全</td> <td class="px-4 py-2 border border-slate-200">✅ 是</td> <td class="px-4 py-2 border border-slate-200">最简单，但多线程可能 new 出两个</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">饿汉式（Eager）</td> <td class="px-4 py-2 border border-slate-200">类加载 / 模块导入时</td> <td class="px-4 py-2 border border-slate-200 text-emerald-600">✅ 天然安全</td> <td class="px-4 py-2 border border-slate-200">❌ 否</td> <td class="px-4 py-2 border border-slate-200">实现最稳，代价是启动时就占用资源</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">双检锁（DCL）</td> <td class="px-4 py-2 border border-slate-200">第一次 getInstance()</td> <td class="px-4 py-2 border border-slate-200 text-emerald-600">✅ 需配合 volatile / 内存屏障</td> <td class="px-4 py-2 border border-slate-200">✅ 是</td> <td class="px-4 py-2 border border-slate-200">两次判空 + 一次加锁；写错极易翻车</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">静态内部类 / 持有者</td> <td class="px-4 py-2 border border-slate-200">首次访问持有者时</td> <td class="px-4 py-2 border border-slate-200 text-emerald-600">✅ 由类加载机制保证</td> <td class="px-4 py-2 border border-slate-200">✅ 是</td> <td class="px-4 py-2 border border-slate-200">Java 最推荐；TS 可用闭包 / lazy holder 模拟</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-fuchsia-700">枚举（Enum）</td> <td class="px-4 py-2 border border-slate-200">枚举类加载时</td> <td class="px-4 py-2 border border-slate-200 text-emerald-600">✅ 且防反射 / 序列化</td> <td class="px-4 py-2 border border-slate-200">❌ 否</td> <td class="px-4 py-2 border border-slate-200">Java 里「最安全的单例」；TS 可用冻结对象近似</td> </tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">一次 getInstance() 的完整流程</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>客户端发起调用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Singleton.getInstance()</code>，不直接接触构造函数。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>判空</strong>：检查内部静态引用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">instance</code> 是否为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code>。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>首次创建</strong>：为 null 时调用私有构造函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Singleton()</code> 并赋给静态引用（并发场景需加锁或使用同步原语）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>返回引用</strong>：后续所有调用跳过创建，直接返回同一个对象，因此 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a === b</code> 永远为 true。</span>
          </li>
        </ol>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>实现单例的<strong>第一优先级不是技巧，而是「唯一性在哪一层保证」</strong>： TS/前端靠<strong>模块只执行一次</strong>；Go 靠<strong>包级变量 + sync.Once</strong>；C# 靠 <strong>Lazy&lt;T&gt;</strong>；Java 靠<strong>类加载 / 枚举</strong>。 只有在这些「语言级保证」不够用时，才需要自己手写双检锁。</p> </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 Godot+C# / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          判断该不该用单例，先问一句：<strong>「这个对象是不是整个应用生命周期里只该有一份，并且多个模块都要访问？」</strong>
          如果是，并且你无法自然地把它通过参数一路传下去，单例才成立。下面按四个领域拆开看。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🔗 前端开发</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>应用级配置</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">config.ts</code> 导出唯一配置对象，API base、超时、功能开关统一读取，避免各页面从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">import.meta.env</code> 各自拼字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>HTTP 客户端 / 请求封装</strong>：全局只创建一个带拦截器的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">axios</code> 实例或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">fetch</code> 封装，统一 token、重试、错误处理。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>全局状态容器</strong>：Pinia / Vuex 的 store 本质上是「容器级单例」——同一个 Pinia 实例下，各组件拿到的 store 是同一个；但<strong>每个测试应创建新的 Pinia</strong>，不要跨用例共享。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>事件总线 / 日志上报 / WebSocket 连接</strong>：一个连接、一个队列、一个上报器即可，多实例反而会出现「消息发到了另一个连接」的 bug。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>浏览器能力封装</strong>：IndexedDB 连接、音频播放器、缓存字典（LRU）在 SPA 里通常只保留一份；封装成模块单例后调用方无需管理生命周期。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ 后端开发 · Go</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>数据库连接池</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sql.Open</code> 返回的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*sql.DB</code> 本身就是并发安全的连接池，<strong>进程内通常只保留一个</strong>，并在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">main</code> 启动时初始化。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>配置加载（sync.Once）</strong>：读取 YAML / 环境变量并解析成结构体，只希望执行一次；用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Once</code> 包住初始化，天然并发安全、不会重复解析。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>全局日志器 / 指标 registry / 信号注册</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">zap.Logger</code>、Prometheus Registry 等设施适合在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">main</code> 创建一次，再通过依赖注入传给各组件。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>别忘了「服务端多实例」</strong>：进程内单例不等于系统级单例。多副本部署时每台机器各有一个单例，需要分布式锁 / 数据库唯一约束 / Redis 去重来保证全局唯一。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>避免包级可变状态</strong>：Go 社区更推荐 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NewXxx()</code> 构造函数 + 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">main</code> 里组装依赖，再通过接口传给 handler；包级单例只留给真正的基础设施。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 游戏开发 · Godot + C#</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>Autoload 全局节点</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioManager</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveManager</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SceneRouter</code> 常注册为 Autoload，在场景切换时依然存活——这是 Godot 里最标准的单例形态。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>输入映射 / 音频总线配置</strong>：整个游戏一份配置，各场景共享；避免每个关卡自己再初始化一套按键映射。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>事件总线（EventBus）</strong>：Autoload 信号中心让「关卡 → UI」「敌人 → 成就」解耦通信；但事件太多会变成隐式依赖，要配文档与命名规范。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>滥用高发区</strong>：把玩家血量、金币、当前关卡进度也塞进 Autoload，结果「重开一局忘清空」「测试互相污染」「编辑器里运行两个场景就串数据」；这些<strong>应属于场景树里的 Controller / 存档对象</strong>。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🌍 日常工程与生活</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>打印机后台服务（Print Spooler）</strong>：操作系统里只跑一个打印队列服务，所有应用的打印任务都排进同一个队列——多实例会抢同一台打印机。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>公司前台总机 / 唯一工单系统</strong>：信息只有一个权威来源，外部只认入口，不关心内部如何实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-orange-500 mt-1">▸</span><span><strong>共享工具库</strong>：一个团队共用一份 ESLint 配置、一套设计 token；如果每个子项目各自复制，「同一套规范」名存实亡。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">📋 何时用 / 何时别用 / 常见误用</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-28">判断维度</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">具体说明</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">✅ 何时用</td> <td class="px-4 py-2 border border-slate-200"> ① 资源必须全局唯一（连接池、配置、日志器、缓存、事件总线、音频服务）；<br/> ② 创建成本高、需要复用（如解析大型配置、初始化 SDK）；<br/> ③ 需要受控的全局访问点，而非任意 <code class="bg-slate-100 px-1 rounded text-xs font-mono">global</code> 变量；<br/> ④ 跨场景 / 跨模块共享同一份生命周期（游戏 Autoload、SPA 全局服务）；<br/> ⑤ 需要延迟初始化（第一次用到时才创建）。 </td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-red-700">❌ 何时别用</td> <td class="px-4 py-2 border border-slate-200"> ① 只是为了「少传一个参数」→ 用依赖注入 / props / context；<br/> ② 对象需要多个独立实例（不同用户、不同请求、不同关卡）→ 单例会串数据；<br/> ③ 需要 mock 替换、并行测试 → 单例的全局状态会污染用例；<br/> ④ 服务端多租户 / 多副本场景把「进程内唯一」误当「系统唯一」；<br/> ⑤ 为了封装一个无状态工具函数而造单例 → 直接写纯函数 / 模块导出即可；<br/> ⑥ 对象有大量可变状态且没有明确重置机制 → 它其实是「全局变量」，不是单例。 </td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">⚠️ 常见误用</td> <td class="px-4 py-2 border border-slate-200"> ① 把所有业务状态塞进单例，变成「全局垃圾桶」；<br/> ② 懒汉式多线程不加锁，或双检锁漏了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">volatile</code> / 内存屏障；<br/> ③ 测试里不重置单例状态，导致用例顺序相关、偶发失败；<br/> ④ 以为 TS 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">private constructor</code> 是运行时安全边界（编译后并不存在）；<br/> ⑤ 用单例隐藏依赖关系，调用链变成「谁都能悄悄读全局」；<br/> ⑥ 初始化失败后不提供重试 / 重置，单例长期卡在坏状态。 </td> </tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🧭 与相近概念的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心目的</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实例数量</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">与单例的关键差别</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr class="bg-cyan-50/40"> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">单例 Singleton</td> <td class="px-4 py-2 border border-slate-200">控制创建过程，保证唯一并给出访问点</td> <td class="px-4 py-2 border border-slate-200">严格 1 个</td> <td class="px-4 py-2 border border-slate-200">封装了「只能创建一次」的约束，可延迟创建</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">全局变量</td> <td class="px-4 py-2 border border-slate-200">随处可读写</td> <td class="px-4 py-2 border border-slate-200">1 份数据</td> <td class="px-4 py-2 border border-slate-200">无封装、无访问控制；谁都能替换或修改，难追踪、难测试</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">静态工具类</td> <td class="px-4 py-2 border border-slate-200">提供无状态函数</td> <td class="px-4 py-2 border border-slate-200">无实例</td> <td class="px-4 py-2 border border-slate-200">不保存实例状态；需要多态替换 / 依赖注入时无能为力</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂模式</td> <td class="px-4 py-2 border border-slate-200">把对象创建与使用分离</td> <td class="px-4 py-2 border border-slate-200">0 ~ N 个</td> <td class="px-4 py-2 border border-slate-200">工厂负责「怎么造」，可以造很多个；单例负责「只能有一个」</td> </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一句话记忆：<strong>全局变量是「谁都能改的公告板」，静态类只是「工具箱」，工厂是「生产车间」，单例是「唯一合法门口」</strong>。
          它们不互斥：工厂经常被实现成单例（工厂本身全局唯一），但那并不意味着它生产出来的产品也必须唯一。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：单例不是「测试友好」的同义词</strong><br/> 单元测试里最容易踩的坑就是单例的全局状态跨用例泄漏：用例 A 改了配置，用例 B 拿到的是被改过的值。 正确做法是：① 把单例改成可注入的依赖（接口 + 默认实现）；② 提供 <code class="bg-amber-100 px-1 rounded text-xs font-mono">reset()</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">setInstanceForTest()</code> 仅在测试使用； ③ 每个用例创建独立容器（如 Pinia）。</p> </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4"> <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把单例限制在「基础设施边界」——配置、日志、连接池、事件总线、平台服务。 业务对象（订单、玩家、关卡状态）不要做成单例。如果确实需要全局访问，优先通过<strong>依赖注入</strong>在启动时组装一次， 让依赖关系显式地出现在构造函数签名里；单例只作为「默认实现 / 兜底入口」。</p> </aside>
              </section>
      <!-- 4. 实现代码：TS 经典写法 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实现代码：懒汉 / 饿汉 / 模块单例（TypeScript）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看最基础的三种写法。它们都满足同一个契约——<strong>多次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getInstance()</code> 返回同一引用</strong>，
          区别在「实例什么时候被创建」以及「唯一性由谁保证」。注意 TS / JS 是单线程事件循环，普通懒汉式在浏览器里<strong>不会像 Java 多线程那样</strong>瞬间出现竞态，
          但一旦涉及异步初始化（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await</code>），问题就会回来——下一节会演示。
        </p>
        <div class="mb-4"> <Code language="ts" :code="tsBasicSingletonCode" title="singleton-basic.ts（懒汉 + 饿汉 + 模块单例）" /> </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行结果：</p>
        <div class="mb-4"> <Code language="bash" :code="tsBasicSingletonOutput" title="📟 Output" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>懒汉式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (instance === null)</code> 才创建。首次调用会打印「创建实例」，第二次就不会——这是延迟加载最直观的观察点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>饿汉式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">private static readonly instance = new EagerLogger()</code> 在模块加载时创建，实现最短、无需判空；代价是模块一被导入就占用资源，且构造函数不能抛可恢复的错误。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TS / 前端最常用的是第三种</strong>：不写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getInstance()</code>，直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">export const moduleStore = new ModuleStore()</code>。ES Module 规范保证同一个模块只执行一次，所有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">import</code> 共享同一实例，既简洁又天然懒加载（首次 import 时求值）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三种写法的语义完全一致</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a === b</code> 都是 true。选哪种主要看是否需要延迟创建、是否要隐藏构造函数、以及测试时是否要替换实现。</span></li>
        </ul>
                <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：模块单例在 SSR 与热更新里会「变成多个」</strong><br/> Next.js / Nuxt 的 SSR 场景里，服务端一个 Node 进程会反复处理不同用户请求，模块级单例会<strong>跨请求共享</strong>，可能把 A 用户的数据泄漏给 B 用户； Vite 热更新（HMR）时模块可能被重新执行，旧的单例和新的单例并存。解决方式：服务端把请求级数据放进 <code class="bg-amber-100 px-1 rounded text-xs font-mono">request</code> context； 需要 HMR 保持状态的调试工具则显式挂到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">globalThis</code>（明确知道自己在做什么）。</p> </aside>
      </section>
      <!-- 5. 动画一：getInstance 请求动画 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示一：getInstance() 如何保证只创建一个实例
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          左边三个客户端（页面入口、弹窗组件、请求封装）依次调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Singleton.getInstance()</code>。
          第一个请求发现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">instance === null</code>，于是创建一个实例（<strong>实例计数变为 1</strong>）；
          后面的请求全部命中「已存在」分支，<strong>直接复用同一个实例 #1</strong>，计数始终是 1。注意观察右侧实例面板和计数 pill 的变化。
        </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <div class="flex flex-wrap items-center gap-2 mb-4 text-xs">
            <span class="bg-cyan-100 text-cyan-700 px-2.5 py-1 rounded-full">🔢 实例计数：{{ reqInstanceCount }}</span>
            <span :class="[
              'px-2.5 py-1 rounded-full font-mono transition-all duration-500',
              reqPillClass
            ]">{{ reqStatusText }}</span>
            <span class="bg-white text-slate-500 px-2.5 py-1 rounded-full border border-slate-200">
              当前请求：{{ reqCurrent ? reqClients[reqCurrent.client].name : '—' }}
            </span>
          </div>
          <div class="grid grid-cols-[104px_1fr_124px] sm:grid-cols-[124px_1fr_150px] gap-2 mb-4">
            <!-- 左侧客户端 -->
            <div class="flex flex-col gap-2">
              <div
                v-for="(c, i) in reqClients"
                :key="c.name"
                :class="[
                  'h-16 rounded-xl border-2 px-2 py-1.5 flex items-center gap-2 transition-all duration-500',
                  reqClientState(i) === 'requesting' ? 'border-cyan-400 bg-cyan-50 shadow-lg scale-105' :
                  reqClientState(i) === 'served' ? 'border-emerald-300 bg-emerald-50' :
                  'border-slate-200 bg-white'
                ]"
              >
                <span class="text-xl">{{ c.icon }}</span>
                <div class="min-w-0">
                  <p class="text-[11px] font-semibold text-slate-800 truncate">{{ c.name }}</p>
                  <p class="text-[10px] text-slate-500 truncate">{{ c.role }}</p>
                  <p class="text-[10px] font-mono" :class="reqClientState(i) === 'served' ? 'text-emerald-600' : reqClientState(i) === 'requesting' ? 'text-cyan-600' : 'text-slate-400'">
                    {{ reqClientLabel(i) }}
                  </p>
                </div>
              </div>
            </div>
            <!-- 中间请求轨道 -->
            <div class="flex flex-col gap-2">
              <div
                v-for="(c, i) in reqClients"
                :key="'track-' + i"
                class="relative h-16 rounded-xl bg-white border border-slate-200 overflow-hidden"
              >
                <span class="absolute left-2 top-1 text-[9px] font-mono text-slate-400">getInstance() →</span>
                <span
                  v-if="reqClientState(i) === 'served'"
                  class="absolute right-2 top-1/2 -translate-y-1/2 text-[10px] font-mono text-emerald-600 bg-emerald-50 border border-emerald-200 px-1.5 py-0.5 rounded-full"
                >✓ 持有实例 #1</span>
                <div
                  v-if="reqCurrent && reqCurrent.client === i && reqCurrent.phase !== 'done'"
                  :class="[
                    'absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-8 h-8 rounded-full flex items-center justify-center text-base shadow-lg transition-all duration-500 ease-out',
                    reqCurrent.phase === 'reuse' ? 'bg-amber-400 text-white shadow-amber-300' :
                    reqCurrent.phase === 'created' ? 'bg-emerald-500 text-white shadow-emerald-300' :
                    'bg-cyan-500 text-white shadow-cyan-300'
                  ]"
                  :style="{ left: reqCurrent.pos + '%' }"
                >
                  {{ reqCurrent.phase === 'reuse' ? '↩️' : reqCurrent.phase === 'created' ? '💎' : '📨' }}
                </div>
              </div>
            </div>
            <!-- 右侧单例面板 -->
            <div class="rounded-xl border-2 border-cyan-200 bg-white p-2 flex flex-col gap-2">
              <div
                :class="[
                  'rounded-lg border px-2 py-1 text-center text-[11px] font-semibold transition-all duration-500',
                  reqActiveClient ? 'bg-cyan-500 text-white border-cyan-400 shadow' : 'bg-cyan-50 text-cyan-700 border-cyan-200'
                ]"
              >🚪 getInstance()</div>
              <div
                :class="[
                  'flex-1 rounded-lg border-2 border-dashed flex flex-col items-center justify-center text-center transition-all duration-500',
                  reqCreated ? 'border-emerald-400 bg-emerald-50 opacity-100 scale-100' : 'border-slate-200 bg-slate-50 opacity-60 scale-95'
                ]"
              >
                <span class="text-2xl">{{ reqCreated ? '💎' : '∅' }}</span>
                <p class="text-[10px] font-mono text-slate-600 mt-1">{{ reqCreated ? 'instance #1' : 'instance = null' }}</p>
                <p class="text-[9px] text-slate-400 mt-0.5">{{ reqCreated ? '唯一实例' : '等待首次创建' }}</p>
              </div>
            </div>
          </div>
          <!-- 控制按钮 -->
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <button @click="playReq" class="px-4 py-1.5 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150" >{{ reqPlaying ? '⏸ 暂停' : '▶ 自动播放' }}</button>
            <button @click="reqNextStep" :disabled="reqStep >= reqSteps.length - 1" class="px-4 py-1.5 rounded-lg bg-white border border-cyan-300 text-cyan-700 text-xs font-medium hover:bg-cyan-50 disabled:opacity-40 active:scale-95 transition-all duration-150" >⏭ 下一步</button>
            <button @click="resetReq" class="px-4 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150" >↺ 重置</button>
            <span class="text-[11px] text-slate-400 ml-auto">实例 #1 一旦创建，后续所有请求只复用、不再 new</span>
          </div>
          <!-- 调用日志 -->
          <div class="bg-slate-900 rounded-xl p-3 min-h-[92px]">
            <p class="text-[10px] text-slate-400 mb-1 font-mono">// getInstance 调用轨迹</p>
            <p v-if="reqLog.length === 0" class="text-xs text-slate-500 font-mono">点击「下一步」或「自动播放」开始演示……</p>
            <p
              v-for="(line, i) in reqLog"
              :key="line + i"
              :class="[
                'text-xs font-mono leading-relaxed transition-all duration-300',
                line.startsWith('✅') ? 'text-emerald-400' :
                line.startsWith('⏭') ? 'text-amber-300' :
                line.startsWith('Client') ? 'text-cyan-300' : 'text-slate-300'
              ]"
            >{{ line }}</p>
          </div>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 这个动画里的「判空 + 首次创建 + 后续复用」，在 Go 里就是一行 <code class="bg-teal-100 px-1 rounded text-xs font-mono">once.Do(init)</code>： 十个 goroutine 同时调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">GetConfig()</code>，<code class="bg-teal-100 px-1 rounded text-xs font-mono">init</code> 里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">new</code> 仍然只会执行一次， 其余九个在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Do</code> 返回后直接拿同一指针——这正是动画里 Client B / C 的「复用」分支，只不过由标准库保证。</p> </aside>
      </section>
      <!-- 6. 动画二：并发竞争与加锁 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          🎬 动画演示二：并发竞争 vs 加锁（双检锁）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          单例最容易翻车的地方是<strong>多线程 / 并发</strong>。先在「无锁」模式下播放：T1 检查 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">instance == null</code> 为 true 后还没来得及赋值，
          CPU 切到了 T2，T2 同样看到 null，于是两个线程各 new 了一个实例——<strong class="text-red-600">两个实例同时存在，单例被破坏</strong>。
          再切到「双检锁」模式：锁把临界区串行化，T2 在门口等待，T1 创建完并释放锁后，T2 第二次检查发现实例已存在，直接复用。注意观察锁标记、当前持有锁的线程和实例计数。
        </p>
        <div class="bg-slate-50 rounded-xl p-5 border border-slate-200 mb-4">
          <!-- 状态栏 -->
          <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
            <span class="bg-slate-200 text-slate-700 px-2.5 py-1 rounded-full">
              模式：{{ concMode === 'unlocked' ? '无锁懒汉' : '双检锁加锁' }}
            </span>
            <span :class="[
              'px-2.5 py-1 rounded-full font-mono transition-all duration-500',
              concCurrent?.conflict ? 'bg-red-100 text-red-700' :
              concCurrent ? 'bg-cyan-100 text-cyan-700' : 'bg-slate-100 text-slate-500'
            ]">{{ concCurrent?.title ?? '待机：选择模式后点击播放' }}</span>
            <span class="bg-white border border-slate-200 text-slate-500 px-2.5 py-1 rounded-full">
              🔢 实例数：{{ concCurrent?.instances.length ?? 0 }}
            </span>
            <span v-if="concMode === 'locked'" class="bg-indigo-50 text-indigo-700 px-2.5 py-1 rounded-full">
              🔐 锁：{{ concCurrent?.holder ? concCurrent.holder + ' 持有' : '空闲' }}
            </span>
            <span v-else class="bg-red-50 text-red-600 px-2.5 py-1 rounded-full">
              🚫 无锁：任意线程可同时进入
            </span>
          </div>
          <!-- 模式切换 -->
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <div class="flex rounded-lg overflow-hidden border border-slate-200 bg-white">
              <button @click="setConcMode('unlocked')" :class="[ 'px-3 py-1.5 text-xs font-medium transition-all duration-150 active:scale-95', concMode === 'unlocked' ? 'bg-red-500 text-white' : 'text-slate-600 hover:bg-slate-50' ]" >❌ 无锁（有竞态）</button>
              <button @click="setConcMode('locked')" :class="[ 'px-3 py-1.5 text-xs font-medium transition-all duration-150 active:scale-95', concMode === 'locked' ? 'bg-indigo-500 text-white' : 'text-slate-600 hover:bg-slate-50' ]" >🔒 双检锁（加锁）</button>
            </div>
            <span class="text-[11px] text-slate-400">切换模式会自动重置</span>
          </div>
          <!-- 两条线程通道 -->
          <div class="space-y-3 mb-4">
            <div
              v-for="t in ['T1', 'T2']"
              :key="t"
              class="relative h-16 rounded-xl bg-white border border-slate-200 overflow-hidden"
            >
              <div class="absolute inset-y-0 left-[34%] border-l-2 border-dashed border-slate-300"></div>
              <span class="absolute left-[36%] top-1 text-[10px] text-slate-400 font-mono">临界区</span>
              <span
                v-if="concMode === 'locked'"
                class="absolute left-[30%] top-1/2 -translate-y-1/2 w-6 h-6 rounded-full bg-white border border-indigo-200 flex items-center justify-center text-xs"
              >{{ concCurrent?.holder === t ? '🔒' : '🔓' }}</span>
              <span
                v-else
                class="absolute left-[32%] top-1/2 -translate-y-1/2 text-[9px] bg-red-50 text-red-500 border border-red-200 rounded px-1"
              >无锁</span>
              <span class="absolute left-2 top-1 text-[9px] font-mono text-slate-400">{{ t === 'T1' ? '线程 1' : '线程 2' }}</span>
              <div
                v-if="concCurrent"
                :class="[
                  'absolute top-1/2 -translate-y-1/2 -translate-x-1/2 px-2.5 py-1.5 rounded-lg text-[11px] font-semibold shadow-lg transition-all duration-500 ease-out whitespace-nowrap',
                  concTokenClass(t === 'T1' ? concCurrent.t1.state : concCurrent.t2.state)
                ]"
                :style="{ left: (t === 'T1' ? concCurrent.t1.pos : concCurrent.t2.pos) + '%' }"
              >
                🧵 {{ t }} · {{ concStateLabel(t === 'T1' ? concCurrent.t1.state : concCurrent.t2.state) }}
              </div>
            </div>
          </div>
          <!-- 实例结果 -->
          <div
            :class="[
              'rounded-xl border-2 p-3 mb-3 transition-all duration-500',
              concCurrent?.conflict ? 'border-red-300 bg-red-50' :
              concCurrent && concCurrent.instances.length > 0 ? 'border-emerald-300 bg-emerald-50' :
              'border-slate-200 bg-white'
            ]"
          >
            <div class="flex flex-wrap items-center gap-2 text-xs">
              <span class="font-semibold text-slate-600">创建出的实例：</span>
              <span v-if="!concCurrent || concCurrent.instances.length === 0" class="text-slate-400 font-mono">尚无</span>
              <span
                v-for="inst in (concCurrent?.instances ?? [])"
                :key="inst"
                :class="[
                  'px-2 py-0.5 rounded-full font-mono transition-all duration-500',
                  concCurrent?.conflict ? 'bg-red-100 text-red-700' : 'bg-emerald-100 text-emerald-700'
                ]"
              >💎 {{ inst }}</span>
              <span v-if="concCurrent?.conflict" class="ml-auto text-red-600 font-semibold">❌ 两个实例不是同一个对象，单例被破坏</span>
              <span v-else-if="concCurrent && concCurrent.instances.length === 1" class="ml-auto text-emerald-600 font-semibold">✅ 全局只指向 #1</span>
            </div>
            <p v-if="concCurrent" class="text-[11px] text-slate-500 mt-2">{{ concCurrent.desc }}</p>
            <p v-else class="text-[11px] text-slate-400 mt-2">点击「下一步」或「自动播放」观察两个线程如何进入临界区。</p>
          </div>
          <!-- 当前步骤说明 -->
          <div class="bg-white rounded-lg border border-slate-200 px-3 py-2 mb-3 text-[11px] text-slate-600 min-h-[34px] flex items-center">
            <span v-if="concCurrent">{{ concCurrent.title }}：{{ concCurrent.desc }}</span>
            <span v-else class="text-slate-400">等待开始……</span>
          </div>
          <!-- 控制按钮 -->
          <div class="flex flex-wrap items-center gap-2 mb-4">
            <button @click="playConc" class="px-4 py-1.5 rounded-lg bg-cyan-500 text-white text-xs font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150" >{{ concPlaying ? '⏸ 暂停' : '▶ 播放' }}</button>
            <button @click="concNext" :disabled="concIndex >= concList.length - 1" class="px-4 py-1.5 rounded-lg bg-white border border-cyan-300 text-cyan-700 text-xs font-medium hover:bg-cyan-50 disabled:opacity-40 active:scale-95 transition-all duration-150" >⏭ 下一步</button>
            <button @click="resetConc" class="px-4 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-600 text-xs font-medium hover:bg-slate-100 active:scale-95 transition-all duration-150" >↺ 重置</button>
            <span class="text-[11px] text-slate-400 ml-auto">
              {{ concMode === 'unlocked' ? '无锁：T1 / T2 同时通过判空 → 创建 2 个实例' : '双检锁：锁 + 二次判空 → 只创建 1 个实例' }}
            </span>
          </div>
          <!-- 并发日志 -->
          <div class="bg-slate-900 rounded-xl p-3 min-h-[92px]">
            <p class="text-[10px] text-slate-400 mb-1 font-mono">// 并发执行轨迹</p>
            <p v-if="concLog.length === 0" class="text-xs text-slate-500 font-mono">点击「播放」查看两个线程的时序……</p>
            <p
              v-for="(line, i) in concLog"
              :key="line + i"
              :class="[
                'text-xs font-mono leading-relaxed',
                line.startsWith('❌') || line.includes('阻塞') || line.includes('等待') ? 'text-red-400' :
                line.startsWith('✅') ? 'text-emerald-400' :
                line.includes('🔒') || line.includes('🔓') ? 'text-indigo-300' :
                line.startsWith('T2') ? 'text-fuchsia-300' : 'text-cyan-300'
              ]"
            >{{ line }}</p>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：双检锁不是「写了就安全」</strong><br/> 经典错误是只写两次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (instance == null)</code> + 一次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">synchronized</code>， 却忘了给 <code class="bg-amber-100 px-1 rounded text-xs font-mono">instance</code> 加 <code class="bg-amber-100 px-1 rounded text-xs font-mono">volatile</code>（Java）或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Volatile.Read</code>（C#）。 由于指令重排，另一个线程可能拿到「已赋值但尚未构造完成」的半成品对象——看起来拿到了实例，字段却全是默认值。 能用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">sync.Once</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Lazy&lt;T&gt;</code> / 静态初始化，就<strong>不要手写双检锁</strong>。</p> </aside>
                <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"> <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住这张动画的因果链：<strong>「检查」和「创建」不是原子操作</strong> → 中间可能被切换 → 两个线程都以为自己是第一个。 所有线程安全的单例写法（加锁、<code class="bg-blue-100 px-1 rounded text-xs font-mono">sync.Once</code>、<code class="bg-blue-100 px-1 rounded text-xs font-mono">Lazy&lt;T&gt;</code>、类加载初始化）本质上都在做同一件事： 把「检查 + 创建」合并成一个不可分割的动作，或者保证它只执行一次。</p> </aside>
      </section>
      <!-- 7. 线程安全与并发：TS / C# / Go -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          线程安全与并发：异步 Promise 单例 / C# 双检锁 / Lazy&lt;T&gt;
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不同运行时对「并发」的定义不同：浏览器是<strong>单线程 + 事件循环</strong>，竞争发生在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await</code> 让出之后；
          C# / Java 是<strong>真正的多线程</strong>，需要锁与内存可见性；Go 是<strong>goroutine + 抢占式调度</strong>，需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Once</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Mutex</code>。
          不管哪种环境，原则都一样：<strong>别让两个调用方同时执行「创建」</strong>。
        </p>
        <h3 class="text-md font-semibold text-slate-700 mb-2">TS / 前端：并发异步 getInstance() 共享同一个 Promise</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          假设客户端初始化需要异步拉取 token 或加载配置。如果直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (!instance) instance = await create()</code>，
          三个并发调用会在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await</code> 处同时看到 null，从而创建三次。
          正确做法是把<strong>创建中的 Promise</strong> 也缓存起来，所有并发调用共享它——这相当于 JS 版的「双检锁」。
        </p>
        <div class="mb-4"> <Code language="ts" :code="tsAsyncSingletonCode" title="async-singleton.ts（并发安全）" /> </div>
        <div class="mb-4"> <Code language="bash" :code="tsAsyncSingletonOutput" title="📟 Output" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>第一次检查</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (ApiClient.instance) return it</code>，已初始化时零开销直接返回。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>创建中标记</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">creating</code> 保存的是 Promise 本身，不是布尔值；并发调用者拿到同一个 Promise，因此只 new 一次。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>完成后清理</strong>：成功后写入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">instance</code> 并清空 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">creating</code>；如果失败，也应该清空 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">creating</code> 以允许重试（否则会一直返回失败的 Promise）。</span></li>
        </ul>
        <h3 class="text-md font-semibold text-slate-700 mb-2">C#：用 Lazy&lt;T&gt; 代替手写双检锁</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 里最省心的线程安全单例是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Lazy&lt;T&gt;</code>：默认 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LazyThreadSafetyMode.ExecutionAndPublication</code>，
          内部已经处理好双检锁与内存屏障。只有在你需要「每次访问都走自定义逻辑」时才考虑手写锁，并且务必使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Volatile.Read</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">volatile</code> 字段。
        </p>
        <div class="mb-4"> <Code language="csharp" :code="csharpSingletonCode" title="Singleton.cs（Lazy&lt;T&gt; 推荐写法）" /> </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语言 / 运行时</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐的并发安全单例</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">TypeScript / 浏览器</td> <td class="px-4 py-2 border border-slate-200">模块单例 / 缓存 Promise（异步时）</td> <td class="px-4 py-2 border border-slate-200">单个事件循环，同步代码天然原子；异步初始化需共享 Promise</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-violet-700">C# / .NET</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Lazy&lt;T&gt;</code> 或静态只读字段</td> <td class="px-4 py-2 border border-slate-200">框架封装了锁与内存模型，不需要手写双检锁</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-teal-700">Go</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.Once</code> / 包级变量 + init</td> <td class="px-4 py-2 border border-slate-200">Once 内部有原子操作与内存屏障；包级变量在 init 阶段单线程初始化</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-amber-700">Java / JVM</td> <td class="px-4 py-2 border border-slate-200">枚举单例 / 静态内部类</td> <td class="px-4 py-2 border border-slate-200">类加载机制保证线程安全，枚举还防反射与序列化</td> </tr>
            </tbody>
          </table>
        </div>
                              </section>
      <!-- 8. 破坏单例与防御 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          破坏单例的常见手段与防御：反射 / 序列化 / 克隆
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          写出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getInstance()</code> 并不等于「绝对只有一个实例」。在支持反射、序列化、克隆的语言里，
          攻击者或粗心的代码可以绕过私有构造函数制造第二个实例。经典的四条破坏路径：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>反射 / 强转绕过私有构造</strong>：Java 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setAccessible(true)</code>，TS 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new (X as any)()</code>——<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">private</code> 只是编译期检查，运行时并不存在。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>序列化 / 反序列化</strong>：把单例写进磁盘再读出来，得到的是一个<strong>全新的对象</strong>；Java 需要实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">readResolve()</code> 返回已有实例，TS 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">JSON.parse(JSON.stringify())</code> 同样会复制出副本。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>clone()</strong>：实现了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cloneable</code> 但没在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">clone()</code> 里返回 this，克隆体就会多出一个实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多个类加载器 / 多模块副本</strong>：同一个类被不同 ClassLoader 加载，静态字段各有一份（前端打包重复依赖也会出现多份模块；Node 里不同路径解析成不同模块实例）。</span></li>
        </ul>
        <div class="mb-4"> <Code language="ts" :code="tsBreakAndDefendCode" title="singleton-break-defense.ts（破坏与防御）" /> </div>
        <div class="mb-4"> <Code language="bash" :code="tsBreakDefendOutput" title="📟 Output" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>运行时守卫</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">private static created</code> 标记在构造函数里检查，第二次构造直接抛错。它无法阻止反射修改静态字段，但能挡住绝大多数「不小心绕过」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>序列化副本不是单例</strong>：演示中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">JSON.parse(JSON.stringify(original))</code> 得到的对象与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">=== original</code> 为 false。有状态的单例<strong>不要</strong>走通用序列化恢复流程；如果必须序列化，只序列化数据、恢复时写回同一实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>最强的防御是「不给类」</strong>：闭包只导出实例，或模块只 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">export const</code> 一个实例、不导出类；外部连构造函数都拿不到，反射也就无从谈起。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Java 的终极答案：枚举</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">enum Singleton { INSTANCE; ... }</code> 由 JVM 保证唯一，同时天然抵抗反射、序列化和克隆——Effective Java 推荐写法。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：「防破坏」的收益要和复杂度成正比</strong><br/> 大多数 Web / 前端 / 游戏项目里，单例的威胁模型不是「有人恶意反射」，而是「自己人写代码时不小心 new 了第二个」。 为防反射把构造函数写得像保险柜，反而提高了阅读成本。实践建议：<strong>模块只导出实例</strong>（从根上不暴露类）+ 必要时加一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">created</code> 守卫即可；不要为了理论安全引入一堆隐藏机制。</p> </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 前端里「复制出一个假单例」最常发生在<strong>状态快照</strong>上：<code class="bg-purple-100 px-1 rounded text-xs font-mono">const snapshot = JSON.parse(JSON.stringify(userStore.$state))</code> 之后改 snapshot， 可能会以为在改 store，其实改的是副本。同理，把单例状态传到组件前用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone()</code> 深拷贝，也会切断引用关系。 单例共享的是<strong>引用</strong>，不是「数据长得一样」——判断单例要看 <code class="bg-purple-100 px-1 rounded text-xs font-mono">===</code>，不是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">toEqual</code>。</p> </aside>
              </section>
      <!-- 9. 前端实战 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          前端实战：TS 模块单例、可替换客户端与 Pinia
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在真实 Vue / React 项目里，你几乎不会写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">class Singleton { static getInstance() }</code> 这种教科书形态，
          而是使用<strong>模块单例</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">export const xxx = new Xxx()</code>）或 <strong>Pinia store</strong>。
          真正需要花心思的是<strong>可测试性</strong>：如何让测试用例替换掉全局单例，而不污染下一个用例。
        </p>
        <div class="mb-4"> <Code language="ts" :code="tsFrontendSingletonCode" title="src/services/singletons.ts（配置 + 可替换 HTTP 客户端）" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>配置单例用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Object.freeze</code></strong>：防止某个模块运行时偷偷改掉 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">apiBase</code>，导致一半请求打到测试环境、一半打到线上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>客户端单例通过 getter 暴露</strong>：业务只调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getHttpClient()</code>，不直接 import 具体对象，这样测试才能通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setHttpClientForTest(mock)</code> 替换实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>更推荐「依赖注入」而不是「测试时改全局」</strong>：组件 / composable 接收 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">http</code> 参数（默认值是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getHttpClient()</code>），测试直接传 mock，完全不需要动全局状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Pinia 是容器级单例</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">useUserStore()</code> 在同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pinia</code> 实例中返回同一 store；测试里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">setActivePinia(createPinia())</code> 每个用例新建容器，就能得到干净的状态。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端单例落点</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐写法</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">测试时怎么隔离</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">全局配置</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">export const config = Object.freeze({...})</code></td> <td class="px-4 py-2 border border-slate-200">通过 <code class="bg-slate-100 px-1 rounded text-xs font-mono">vi.mock</code> 替换模块或用工厂函数注入</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">HTTP 客户端</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">getHttpClient()</code> + 可选 reset</td> <td class="px-4 py-2 border border-slate-200">注入 mock 实例 / 替换模块</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">全局状态</td> <td class="px-4 py-2 border border-slate-200">Pinia store / React Context</td> <td class="px-4 py-2 border border-slate-200">每用例新建 Pinia / 包裹新的 Provider</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">WebSocket / 事件总线</td> <td class="px-4 py-2 border border-slate-200">模块单例 + <code class="bg-slate-100 px-1 rounded text-xs font-mono">dispose()</code></td> <td class="px-4 py-2 border border-slate-200">测试中显式关闭连接 / 清空监听器</td> </tr>
            </tbody>
          </table>
        </div>
                <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：模块单例在 SSR 里是「跨请求共享」的</strong><br/> Nuxt / Next.js 服务端渲染时，Node 进程长期存活，模块级 <code class="bg-amber-100 px-1 rounded text-xs font-mono">const cache = new Map()</code> 会把 A 用户请求的数据带给 B 用户。 判断法则：<strong>「这段状态是不是属于某一个用户 / 某一次请求？」</strong>是的话，绝不能用模块单例，应放在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">useRequestEvent()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">cookies()</code> 等请求级上下文里。 前端单例只适合「全局配置、连接池、与用户无关的工具」。</p> </aside>
      </section>
      <!-- 10. 后端实战·Go -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          后端实战·Go：包级变量、sync.Once 与连接池
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 社区不流行「Singleton 类」，更地道的是<strong>包级变量 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Once</code></strong>，
          或者干脆在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">main</code> 里组装好依赖并注入。下面用一个「配置单例 + 计数器单例」演示并发安全初始化的标准写法：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Once.Do</code> 里的初始化函数在 10 个 goroutine 并发调用下也只会执行一次。
        </p>
        <div class="mb-4"> <Code language="go" :code="goSingletonOnceCode" title="singleton_once.go（完整可运行）" /> </div>
        <div class="mb-4"> <Code language="bash" :code="goSingletonOnceOutput" title="📟 Output" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>包级变量天然「进程内单例」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">var counter = &amp;Counter{}</code> 在包初始化阶段只执行一次，同包代码直接引用即可；但只要它<strong>可变</strong>，就必须用锁保护。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>sync.Once 解决「只初始化一次」而不是「保护状态」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">once.Do</code> 只保证初始化函数执行一次；单例内部的读写仍要靠 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Mutex</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RWMutex</code> 或不可变设计。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>连接池不是「普通单例」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*sql.DB</code> 是多连接池，不是单个连接；它抽象了并发访问，但你仍然应该<strong>在进程内只打开一次</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">main</code> 中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sql.Open</code> 一次，然后传给 repository）。</span></li>
          <li class="flex items-start gap-2"><span class="text-teal-500 mt-1">▸</span><span><strong>怎么发现竞态</strong>：运行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">go test -race ./...</code>，Go 的竞态检测器会在测试时报告两个 goroutine 同时读写同一变量；上面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetBad</code> 在并发测试下会被抓出来（不过它只在第一次判空时有问题，需要高并发才能稳定触发）。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 把这一节的单例对照到本文前面的结构图：<code class="bg-teal-100 px-1 rounded text-xs font-mono">GetConfig()</code> 就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">getInstance()</code>， <code class="bg-teal-100 px-1 rounded text-xs font-mono">configInst</code> 就是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">static instance</code>，<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once</code> 就是「线程安全创建」的保证。 但 Go 还多一层工程习惯：<strong>能注入就别用全局</strong>。很多 Go 项目只在 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main</code> 里做一次 <code class="bg-teal-100 px-1 rounded text-xs font-mono">GetConfig()</code>，随后把 <code class="bg-teal-100 px-1 rounded text-xs font-mono">*Config</code> 作为参数传给 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Server</code>，测试时直接构造 <code class="bg-teal-100 px-1 rounded text-xs font-mono">&amp;Config{...}</code>。</p> </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：进程内单例 ≠ 分布式唯一</strong><br/> 线上服务通常有多副本，每个副本里各有一个「单例」。如果你以为 <code class="bg-amber-100 px-1 rounded text-xs font-mono">var scheduler = &amp;Scheduler{}</code> 就能保证任务只执行一次， 那三台机器就会执行三次。分布式唯一要靠<strong>数据库唯一约束、Redis 分布式锁、Lease / 选主</strong>等机制，进程内单例只解决「同一进程里不要重复初始化」。 做定时任务、库存扣减、幂等发券时尤其要分清这两层。</p> </aside>
      </section>
      <!-- 11. 游戏开发：Godot Autoload -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          游戏开发（Godot + C#）：Autoload 单例与滥用后果
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的单例通常是<strong>Autoload 节点</strong>：在项目设置里注册后，节点会被挂到场景树根部，跨场景切换时一直存在。
          脚本里用静态属性 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance</code> 让其他节点访问它，这是整个 Godot 项目里最标准的单例形态。
          但这把双刃剑的代价也很明显：一旦把「一局游戏的状态」塞进 Autoload，重开一局、单元测试、编辑器多实例运行都会互相串数据。
        </p>
        <div class="mb-4"> <Code language="csharp" :code="csharpGodotAutoloadCode" title="AudioManager.cs / GameManager.cs（Godot 4 C#）" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>Autoload 适合「跨场景的基础设施」</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioManager</code>（音效播放）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SceneRouter</code>（转场）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveManager</code>（读写存档）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventBus</code>（信号中心）。它们生命周期确实等于游戏进程。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>重挂载守卫</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code> 里判断 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance != null &amp;&amp; Instance != this</code> 时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>，避免误把节点双击挂两份导致「音效播两遍」；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 里清空静态引用，防止场景重载后持有已释放节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>初始化顺序</strong>：Autoload 按项目设置里的顺序依次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>，后面的服务可以依赖前面的；如果 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AudioManager</code> 在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里访问另一个 Autoload，要确认顺序或延迟到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CallDeferred</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>不要放「局内状态」</strong>：金币、血量、当前关卡、背包属于一局游戏的数据，应放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameSession</code> 节点或场景 Controller 中，换场景 / 重开一局时随场景销毁重建；Autoload 只保存「跨局也需要」的进度存档。</span></li>
          <li class="flex items-start gap-2"><span class="text-violet-500 mt-1">▸</span><span><strong>替代方案</strong>：需要可测试 / 可替换时，Autoload 只负责把服务注册进一个简单的 Service Locator 或场景导出属性；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] public NodePath</code> / 构造注入，测试场景就能塞入 mock 音频服务。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：Autoload 之所以危险，是因为「所有脚本都能悄悄依赖它」</strong><br/> 当 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GameManager.Instance.Gold += 10</code> 出现在十个脚本里，你就很难回答「金币到底被谁改过」； 单元测试也没法只运行一个场景（Autoload 会一起加载，状态互相影响）；编辑器里同时运行两个场景实例还会共享同一份静态数据。 经验法则：<strong>Autoload 的数量控制在 3~5 个以内</strong>，且只放无业务规则的基础设施。</p> </aside>
                      </section>
      <!-- 12. 常见错误 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          常见错误与规避方式
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left"> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700 w-44">错误</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th> <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th> </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">把单例当全局变量垃圾桶</td> <td class="px-4 py-2 border border-slate-200">所有业务状态都往里塞，依赖关系隐形，改一处影响全局，难测试</td> <td class="px-4 py-2 border border-slate-200">单例只放基础设施；业务状态放场景 Controller / 请求上下文 / Pinia 模块</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">多线程懒汉式不加锁</td> <td class="px-4 py-2 border border-slate-200">两个线程同时通过判空，创建出两个实例，状态各自为政</td> <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">sync.Once</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Lazy&lt;T&gt;</code> / 饿汉式，别裸写判空</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">双检锁漏了内存可见性</td> <td class="px-4 py-2 border border-slate-200">另一个线程可能拿到未初始化完成的对象（指令重排）</td> <td class="px-4 py-2 border border-slate-200">用语言提供的同步原语；必须手写时加 <code class="bg-slate-100 px-1 rounded text-xs font-mono">volatile</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Volatile.Read</code></td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">测试间共享单例状态</td> <td class="px-4 py-2 border border-slate-200">用例顺序相关、偶发失败、本地过了 CI 挂</td> <td class="px-4 py-2 border border-slate-200">每用例新建容器 / 提供 reset / 依赖注入 mock</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">以为 private 构造能防一切</td> <td class="px-4 py-2 border border-slate-200">反射、强转、序列化、克隆都能造出副本，甚至悄悄绕过</td> <td class="px-4 py-2 border border-slate-200">模块只导出实例 + 运行时 created 守卫；Java 用枚举</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">懒加载异常后状态卡死</td> <td class="px-4 py-2 border border-slate-200">初始化抛错后，后续调用拿到半成品或一直失败，没有重试机会</td> <td class="px-4 py-2 border border-slate-200">失败时回滚状态 / 清空创建中标记；或启动阶段 fail fast</td> </tr>
              <tr> <td class="px-4 py-2 border border-slate-200 font-semibold">SSR / 多副本误用进程单例</td> <td class="px-4 py-2 border border-slate-200">服务端跨请求数据泄漏；分布式任务被每个副本各执行一次</td> <td class="px-4 py-2 border border-slate-200">请求级数据放请求上下文；跨进程唯一用数据库约束 / 分布式锁</td> </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-amber-800"><strong>⚠️ 注意：「我用了单例，所以不用担心初始化」是错觉</strong><br/> 单例只保证「只创建一次」，不保证「创建成功」。如果构造时读取配置文件失败、连接数据库超时， 你得决定：是抛出异常让进程起不来（启动阶段），还是记录状态允许重试（运行中）。 尤其是 Go 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">sync.Once</code>：初始化函数 panic 后再次调用不会重试， 所以 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Do</code> 里的逻辑应尽量只做不会失败的纯内存初始化，外部 IO 考虑在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">main</code> 里提前完成。</p> </aside>
                      </section>
      <!-- 13. 小结 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span>
          小结
        </h2>
        <div class="mb-4"> <Code language="text" :code="singletonSummaryCard" title="📋 一页纸速查" :hiddenToolbar="true" /> </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>定位</strong>：单例解决的是「<strong>全局唯一 + 受控访问</strong>」——私有构造挡住外部 new，静态访问点返回同一实例。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>五种写法</strong>：懒汉（简单但不安全）/ 饿汉（稳但占资源）/ 双检锁（快但要内存屏障）/ 静态内部类（推荐）/ 枚举（最安全）；TS 前端优先用<strong>模块单例</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并发本质</strong>：「检查 + 创建」必须原子化；Go 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">sync.Once</code>，C# 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Lazy&lt;T&gt;</code>，TS 异步场景缓存 Promise。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>破坏与防御</strong>：反射 / 序列化 / 克隆 / 多类加载器都能造出副本；模块只导出实例最稳，Java 枚举是终极答案。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>游戏开发</strong>：Godot Autoload 是标准形态，只放跨场景基础设施，别把局内业务状态塞进去。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>纪律</strong>：单例只服务基础设施；能注入就注入；记得 reset / dispose；测试隔离；分布式唯一另算。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节是 <Link :route="'Factory'" text="工厂模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />：
          单例解决「一个类只造一个」，工厂解决「如何造、造哪一种、造出来交给谁」。当系统里出现多个产品、多套实现时，
          就该把「创建」这件事从单例的「唯一性约束」升级为工厂的「创建策略」——一个负责控制数量，一个负责组织结构。
        </p>
                <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4"> <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 在 Go 里，单例就是「<strong>包级变量 + sync.Once + 在 main 里组装</strong>」三件套。 记住 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once.Do</code> 负责只初始化一次，<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Mutex</code> 负责保护之后的读写， 而多副本之间的唯一性要靠数据库 / 分布式锁——把这三层分清，后端单例就不会翻车。</p> </aside>
              </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'DesignPatternsOverview'" text="← 上一节：设计模式总览" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Factory'" text="下一节：工厂模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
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
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '实现：懒汉 / 饿汉 / 模块单例' },
  { id: 'sec-5', name: '🎬 动画一：getInstance 请求' },
  { id: 'sec-6', name: '🎬 动画二：并发竞争与加锁' },
  { id: 'sec-7', name: '线程安全与并发' },
  { id: 'sec-8', name: '破坏单例与防御' },
  { id: 'sec-9', name: '前端实战：模块单例 / Pinia' },
  { id: 'sec-10', name: '后端实战·Go：sync.Once' },
  { id: 'sec-11', name: '游戏：Godot Autoload' },
  { id: 'sec-12', name: '常见错误' },
  { id: 'sec-13', name: '小结' },
]
/* ==================== 动画一：getInstance 请求 ==================== */
type ReqPhase = 'fly' | 'create' | 'created' | 'served' | 'reuse' | 'done'
interface ReqStep {
  title: string
  desc: string
  client: number
  pos: number
  phase: ReqPhase
  created: boolean
  count: number
  log: string
}
const reqClients = [
  { name: 'Client A', icon: '🧑‍💻', role: '页面入口' },
  { name: 'Client B', icon: '🧩', role: '弹窗组件' },
  { name: 'Client C', icon: '🔌', role: '请求封装' },
]
const reqSteps: ReqStep[] = [
  { title: 'Client A 调用 getInstance()', desc: '请求飞向统一入口，此时 instance 还是 null', client: 0, pos: 12, phase: 'fly', created: false, count: 0, log: 'Client A → Singleton.getInstance()' },
  { title: '首次调用：准备创建实例', desc: '检查 instance === null → 进入 new 分支', client: 0, pos: 50, phase: 'create', created: false, count: 0, log: 'if (instance === null) → 准备 new Singleton()' },
  { title: '唯一实例 #1 创建完成', desc: 'instance = new Singleton()', client: 0, pos: 82, phase: 'created', created: true, count: 1, log: '✅ new Singleton() → 实例 #1，instanceCount = 1' },
  { title: 'Client A 拿到实例 #1', desc: '引用被返回给调用方', client: 0, pos: 12, phase: 'served', created: true, count: 1, log: 'Client A ← 实例 #1（引用）' },
  { title: 'Client B 调用 getInstance()', desc: '第二次请求到达入口', client: 1, pos: 46, phase: 'fly', created: true, count: 1, log: 'Client B → Singleton.getInstance()' },
  { title: '发现已存在 → 跳过 new', desc: 'instance !== null，直接复用', client: 1, pos: 82, phase: 'reuse', created: true, count: 1, log: '⏭ instance 已存在，跳过 new，复用实例 #1' },
  { title: 'Client B 拿到同一个实例 #1', desc: 'A 拿到的对象 === B 拿到的对象', client: 1, pos: 12, phase: 'served', created: true, count: 1, log: 'Client B ← 实例 #1（同一引用）' },
  { title: 'Client C 调用 getInstance()', desc: '第三次请求到达入口', client: 2, pos: 46, phase: 'fly', created: true, count: 1, log: 'Client C → Singleton.getInstance()' },
  { title: '再次复用实例 #1', desc: '无论调用多少次，都不会再 new', client: 2, pos: 82, phase: 'reuse', created: true, count: 1, log: '⏭ 复用实例 #1，instanceCount 仍为 1' },
  { title: '完成：3 个客户端，1 个实例', desc: 'getInstance() 永远返回同一引用', client: 2, pos: 12, phase: 'done', created: true, count: 1, log: '✅ instanceCount = 1，所有客户端共享同一实例' },
]
const reqStep = ref(-1)
const reqPlaying = ref(false)
const reqLog = ref<string[]>([])
let reqTimer: ReturnType<typeof setInterval> | null = null
const reqCurrent = computed<ReqStep | null>(() => reqSteps[reqStep.value] ?? null)
const reqInstanceCount = computed(() => reqCurrent.value?.count ?? 0)
const reqCreated = computed(() => reqCurrent.value?.created ?? false)
const reqActiveClient = computed(() => reqCurrent.value !== null && reqCurrent.value.phase !== 'done')
const reqStatusText = computed(() => {
  if (!reqCurrent.value) return '待机：点击「下一步」或「自动播放」'
  return reqCurrent.value.title
})
const reqPillClass = computed(() => {
  const s = reqCurrent.value
  if (!s) return 'bg-slate-100 text-slate-500'
  if (s.phase === 'created' || s.phase === 'done') return 'bg-emerald-100 text-emerald-700'
  if (s.phase === 'reuse') return 'bg-amber-100 text-amber-700'
  return 'bg-cyan-100 text-cyan-700'
})
function reqClientState(i: number): 'idle' | 'requesting' | 'served' {
  const s = reqCurrent.value
  if (!s) return 'idle'
  if (s.phase === 'done') return 'served'
  if (i < s.client) return 'served'
  if (i > s.client) return 'idle'
  if (s.phase === 'fly' || s.phase === 'create') return 'requesting'
  return 'served'
}
function reqClientLabel(i: number): string {
  const st = reqClientState(i)
  if (st === 'requesting') return '调用中…'
  if (st === 'served') return '已持有 #1'
  return '待机'
}
function stopReqTimer() {
  if (reqTimer !== null) {
    clearInterval(reqTimer)
    reqTimer = null
  }
  reqPlaying.value = false
}
function reqNextStep() {
  if (reqStep.value < reqSteps.length - 1) {
    reqStep.value++
    reqLog.value.push(reqSteps[reqStep.value].log)
  }
}
function resetReq() {
  stopReqTimer()
  reqStep.value = -1
  reqLog.value = []
}
function playReq() {
  if (reqPlaying.value) {
    stopReqTimer()
    return
  }
  if (reqStep.value >= reqSteps.length - 1) {
    reqStep.value = -1
    reqLog.value = []
  }
  reqPlaying.value = true
  reqStep.value++
  reqLog.value.push(reqSteps[reqStep.value].log)
  reqTimer = setInterval(() => {
    if (reqStep.value >= reqSteps.length - 1) {
      stopReqTimer()
      return
    }
    reqStep.value++
    reqLog.value.push(reqSteps[reqStep.value].log)
  }, 900)
}
/* ==================== 动画二：并发竞争与加锁 ==================== */
type ConcMode = 'unlocked' | 'locked'
type ThreadState = 'idle' | 'check' | 'new' | 'blocked' | 'done' | 'reuse' | 'lock'
interface ThreadSnap {
  pos: number
  state: ThreadState
}
interface ConcStep {
  title: string
  desc: string
  t1: ThreadSnap
  t2: ThreadSnap
  instances: string[]
  conflict: boolean
  holder: 'T1' | 'T2' | null
  log: string
}
const concUnlockedSteps: ConcStep[] = [
  { title: 'T1 检查 instance', desc: 'instance == null → true，准备进入 new 分支', t1: { pos: 22, state: 'check' }, t2: { pos: 8, state: 'idle' }, instances: [], conflict: false, holder: null, log: 'T1: if (instance == null) → true' },
  { title: 'T1 被切换，尚未 new', desc: '检查与创建不是原子操作，T1 在赋值前让出了 CPU', t1: { pos: 36, state: 'check' }, t2: { pos: 8, state: 'idle' }, instances: [], conflict: false, holder: null, log: 'T1 检查通过后发生线程切换（时间片用完）' },
  { title: 'T2 也通过检查', desc: 'T2 看到的 instance 仍然是 null', t1: { pos: 36, state: 'check' }, t2: { pos: 22, state: 'check' }, instances: [], conflict: false, holder: null, log: 'T2: if (instance == null) → true（T1 还没赋值）' },
  { title: 'T1 执行 new → 实例 #A', desc: 'T1 创建并写入 instance = #A', t1: { pos: 62, state: 'new' }, t2: { pos: 36, state: 'check' }, instances: ['#A'], conflict: false, holder: null, log: 'T1: new Singleton() → #A，instance = #A' },
  { title: 'T2 也执行 new → 实例 #B', desc: 'T2 覆盖了 instance 字段，两个实例同时存在', t1: { pos: 84, state: 'done' }, t2: { pos: 62, state: 'new' }, instances: ['#A', '#B'], conflict: true, holder: null, log: '❌ T2: new Singleton() → #B，instance 被覆盖为 #B' },
  { title: '❌ 单例被破坏：2 个实例', desc: 'T1 持有 #A，全局却只指向 #B，二者不是同一对象', t1: { pos: 84, state: 'done' }, t2: { pos: 84, state: 'done' }, instances: ['#A', '#B'], conflict: true, holder: null, log: '❌ 两个实例同时存在：T1 用 #A，后续调用用 #B' },
]
const concLockedSteps: ConcStep[] = [
  { title: 'T1 获取锁', desc: '同一时刻只允许一个线程进入临界区', t1: { pos: 26, state: 'lock' }, t2: { pos: 8, state: 'idle' }, instances: [], conflict: false, holder: 'T1', log: 'T1: acquire lock 🔒 进入临界区' },
  { title: 'T1 第二次检查 instance', desc: '双检锁：拿到锁之后再判空一次', t1: { pos: 42, state: 'check' }, t2: { pos: 8, state: 'idle' }, instances: [], conflict: false, holder: 'T1', log: 'T1: 第二次检查 instance == null → true' },
  { title: 'T2 尝试获取锁 → 阻塞', desc: 'T2 被挡在临界区外，等待 T1 释放锁', t1: { pos: 58, state: 'new' }, t2: { pos: 26, state: 'blocked' }, instances: [], conflict: false, holder: 'T1', log: 'T2: acquire lock → 等待 T1 释放…' },
  { title: 'T1 创建并写入实例 #1', desc: 'new 只发生一次，instance = #1', t1: { pos: 72, state: 'done' }, t2: { pos: 26, state: 'blocked' }, instances: ['#1'], conflict: false, holder: 'T1', log: 'T1: new Singleton() → #1，instance = #1' },
  { title: 'T1 释放锁，T2 获得锁', desc: 'T2 进入临界区后再次检查', t1: { pos: 84, state: 'done' }, t2: { pos: 42, state: 'check' }, instances: ['#1'], conflict: false, holder: 'T2', log: 'T1: release lock 🔓 → T2 acquire 🔒，再次检查' },
  { title: 'T2 发现实例已存在', desc: '跳过 new，直接返回 #1', t1: { pos: 84, state: 'done' }, t2: { pos: 68, state: 'reuse' }, instances: ['#1'], conflict: false, holder: 'T2', log: 'T2: instance != null → 跳过 new，返回 #1' },
  { title: '✅ 完成：只有一个实例 #1', desc: 'T1 与 T2 拿到同一引用，锁已释放', t1: { pos: 84, state: 'done' }, t2: { pos: 84, state: 'done' }, instances: ['#1'], conflict: false, holder: null, log: '✅ instanceCount = 1：T1 与 T2 拿到同一实例' },
]
const concMode = ref<ConcMode>('unlocked')
const concIndex = ref(-1)
const concPlaying = ref(false)
const concLog = ref<string[]>([])
let concTimer: ReturnType<typeof setInterval> | null = null
const concList = computed<ConcStep[]>(() =>
  concMode.value === 'unlocked' ? concUnlockedSteps : concLockedSteps
)
const concCurrent = computed<ConcStep | null>(() => concList.value[concIndex.value] ?? null)
function concTokenClass(state: ThreadState): string {
  switch (state) {
    case 'check': return 'bg-cyan-500 text-white shadow-cyan-300'
    case 'new': return 'bg-amber-500 text-white shadow-amber-300'
    case 'blocked': return 'bg-red-500 text-white shadow-red-300'
    case 'done': return 'bg-emerald-500 text-white shadow-emerald-300'
    case 'reuse': return 'bg-fuchsia-500 text-white shadow-fuchsia-300'
    case 'lock': return 'bg-indigo-500 text-white shadow-indigo-300'
    default: return 'bg-slate-300 text-slate-600 shadow-slate-200'
  }
}
function concStateLabel(state: ThreadState): string {
  switch (state) {
    case 'check': return '检查 null'
    case 'new': return '执行 new'
    case 'blocked': return '⏳ 等锁'
    case 'done': return '完成'
    case 'reuse': return '复用 #1'
    case 'lock': return '抢锁'
    default: return '等待调度'
  }
}
function stopConcTimer() {
  if (concTimer !== null) {
    clearInterval(concTimer)
    concTimer = null
  }
  concPlaying.value = false
}
function concNext() {
  if (concIndex.value < concList.value.length - 1) {
    concIndex.value++
    concLog.value.push(concList.value[concIndex.value].log)
  }
}
function resetConc() {
  stopConcTimer()
  concIndex.value = -1
  concLog.value = []
}
function setConcMode(mode: ConcMode) {
  concMode.value = mode
  resetConc()
}
function playConc() {
  if (concPlaying.value) {
    stopConcTimer()
    return
  }
  if (concIndex.value >= concList.value.length - 1) {
    concIndex.value = -1
    concLog.value = []
  }
  concPlaying.value = true
  concIndex.value++
  concLog.value.push(concList.value[concIndex.value].log)
  concTimer = setInterval(() => {
    if (concIndex.value >= concList.value.length - 1) {
      stopConcTimer()
      return
    }
    concIndex.value++
    concLog.value.push(concList.value[concIndex.value].log)
  }, 1100)
}
onUnmounted(() => {
  stopReqTimer()
  stopConcTimer()
})
/* ==================== 代码常量 ==================== */
const problemDiagram = `没有单例：每个调用方各自 new
┌──────────┐   new Config()   ┌──────────────┐
│ Client A │ ───────────────▶ │ Config #1    │  ← 只改了自己那份
└──────────┘                  └──────────────┘
┌──────────┐   new Config()   ┌──────────────┐
│ Client B │ ───────────────▶ │ Config #2    │  ← 数据不一致
└──────────┘                  └──────────────┘
单例模式：全局唯一入口，永远返回同一个实例
┌──────────┐  getInstance()   ┌────────────────────┐   return   ┌─────────────┐
│ Client A │ ───────────────▶ │ Singleton          │ ─────────▶ │ instance #1 │
│ Client B │ ───────────────▶ │ 私有构造 + 静态方法  │            │  唯一实例    │
│ Client C │ ───────────────▶ │ 只创建一次           │            └─────────────┘
└──────────┘                  └────────────────────┘`
const structureDiagram = `          ┌──────────────┐
          │    Client    │
          └──────┬───────┘
                 │ Singleton.getInstance()
                 ▼
┌──────────────────────────────────┐
│ Singleton                        │
│ - static instance: Singleton     │
│ - constructor()  ← private       │
│ + static getInstance()           │
│ + businessMethod()               │
└─────────────────┬────────────────┘
                  │ 首次调用时 new（之后直接返回）
                  ▼
          ┌───────────────┐
          │ 唯一 instance │
          └───────────────┘
关键：外部无法 new，只能通过 getInstance() 拿到同一个引用。`
const tsBasicSingletonCode = `// ===== 懒汉式：第一次 getInstance() 时才创建 =====
class LazyConfig {
  private static instance: LazyConfig | null = null;
  private constructor(private readonly values: Record<string, string> = {}) {}
  static getInstance(): LazyConfig {
    if (LazyConfig.instance === null) {
      console.log("[Lazy] 首次调用，创建实例");
      LazyConfig.instance = new LazyConfig({ appName: "Monorepo" });
    }
    return LazyConfig.instance;
  }
  get(key: string): string | undefined { return this.values[key]; }
}
// ===== 饿汉式：模块加载时就创建 =====
class EagerLogger {
  private static readonly instance = new EagerLogger();
  private constructor() {}
  static getInstance(): EagerLogger { return EagerLogger.instance; }
  log(msg: string): void { console.log("[EagerLogger] " + msg); }
}
// ===== 前端最常用：模块级单例（ES Module 只执行一次） =====
class ModuleStore {
  private count = 0;
  increment(): number { return ++this.count; }
}
export const moduleStore = new ModuleStore();
const a = LazyConfig.getInstance();
const b = LazyConfig.getInstance();
console.log("懒汉同一实例:", a === b); // true
console.log("饿汉同一实例:", EagerLogger.getInstance() === EagerLogger.getInstance()); // true
moduleStore.increment();
moduleStore.increment();
console.log("模块单例计数:", moduleStore.increment()); // 3`
const tsBasicSingletonOutput = `[Lazy] 首次调用，创建实例
懒汉同一实例: true
饿汉同一实例: true
模块单例计数: 3`
const tsAsyncSingletonCode = `// 并发 getInstance()：缓存创建中的 Promise，避免重复初始化
class ApiClient {
  private static instance: ApiClient | null = null;
  private static creating: Promise<ApiClient> | null = null;
  private constructor(private readonly token: string) {}
  static async getInstance(): Promise<ApiClient> {
    if (ApiClient.instance) return ApiClient.instance; // 第一次检查
    if (!ApiClient.creating) {
      ApiClient.creating = new Promise<ApiClient>((resolve, reject) => {
        setTimeout(() => {
          try {
            console.log("[ApiClient] 真正执行初始化（只应出现一次）");
            const client = new ApiClient("token-" + Date.now());
            ApiClient.instance = client;
            ApiClient.creating = null;
            resolve(client);
          } catch (err) {
            ApiClient.creating = null; // 失败也清理，允许重试
            reject(err);
          }
        }, 50);
      });
    }
    return ApiClient.creating; // 并发调用共享同一个 Promise
  }
  getToken(): string { return this.token; }
}
async function main() {
  const [x, y, z] = await Promise.all([
    ApiClient.getInstance(),
    ApiClient.getInstance(),
    ApiClient.getInstance(),
  ]);
  console.log("x === y:", x === y, "y === z:", y === z);
  console.log("x === z:", x === z);
}
main();`
const tsAsyncSingletonOutput = `[ApiClient] 真正执行初始化（只应出现一次）
x === y: true y === z: true
x === z: true`
const csharpSingletonCode = `using System;

// ===== ✅ 推荐：Lazy<T>（默认线程安全 + 延迟初始化） =====
public sealed class GameConfig
{
    private static readonly Lazy<GameConfig> _lazy =
        new Lazy<GameConfig>(() => new GameConfig());
    public static GameConfig Instance => _lazy.Value;
    public int MaxFps { get; } = 60;
    private GameConfig() { Console.WriteLine("[GameConfig] 初始化一次"); }
}

public static class Program
{
    public static void Main()
    {
        var a = GameConfig.Instance;
        var b = GameConfig.Instance;
        Console.WriteLine("a == b: " + ReferenceEquals(a, b)); // True
        Console.WriteLine("FPS: " + b.MaxFps);                 // 60
    }
}`
const tsBreakAndDefendCode = `class AppConfig {
  private static instance: AppConfig | null = null;
  private static created = false;
  readonly createdAt = Date.now();
  private constructor() {
    // 运行时守卫：即使用 any 绕过 TS 的 private 也会被拦下
    if (AppConfig.created) throw new Error("AppConfig 是单例，禁止重复实例化");
    AppConfig.created = true;
  }
  static getInstance(): AppConfig {
    if (!AppConfig.instance) AppConfig.instance = new AppConfig();
    return AppConfig.instance;
  }
}
// ❌ 1) 强转绕过 private constructor（反射式破坏）
try {
  new (AppConfig as unknown as new () => AppConfig)();
} catch (e) {
  console.log("拦截反射式构造:", (e as Error).message);
}
// ❌ 2) 序列化再反序列化得到的是新对象，不是同一个实例
const original = AppConfig.getInstance();
const copy = JSON.parse(JSON.stringify(original));
console.log("序列化副本 === 原实例:", copy === original); // false
// ✅ 3) 模块单例：不导出类，只导出实例，外部无从 new
class InternalCache {
  private data = new Map<string, string>();
  set(k: string, v: string) { this.data.set(k, v); }
  get(k: string) { return this.data.get(k); }
}
export const appCache = Object.freeze(new InternalCache());
console.log("模块单例同一引用:", appCache === appCache); // true`
const tsBreakDefendOutput = `拦截反射式构造: AppConfig 是单例，禁止重复实例化
序列化副本 === 原实例: false
模块单例同一引用: true`
const tsFrontendSingletonCode = `// ===== 1. 模块单例：ES Module 保证模块只执行一次 =====
interface AppConfig { apiBase: string; timeout: number; }
const config: AppConfig = {
  apiBase: import.meta.env?.VITE_API_BASE ?? "http://localhost:3000",
  timeout: 8000,
};
export function getConfig(): Readonly<AppConfig> {
  return Object.freeze(config);
}
// ===== 2. 可替换的客户端单例（测试友好） =====
interface HttpClient { get(path: string): Promise<unknown>; }
class FetchHttpClient implements HttpClient {
  async get(path: string): Promise<unknown> {
    const res = await fetch(getConfig().apiBase + path);
    return res.json();
  }
}
let httpClient: HttpClient = new FetchHttpClient();
export function getHttpClient(): HttpClient { return httpClient; }
// 仅测试环境使用：注入 mock，避免请求真实后端
export function setHttpClientForTest(mock: HttpClient): void {
  httpClient = mock;
}
// ===== 3. Pinia store 是「容器级单例」 =====
// 同一个 pinia 实例下，useUserStore() 返回同一个 store；
// 测试里 setActivePinia(createPinia()) 即可得到干净的新容器。
export async function loadProfile(id: number): Promise<unknown> {
  return getHttpClient().get("/api/user/" + id);
}`
const goSingletonOnceCode = `package main
import (
	"fmt"
	"sync"
)
type Config struct {
	AppName string
	DSN     string
}
// 包级变量 + sync.Once：进程内唯一、并发安全、延迟初始化
var (
	configOnce sync.Once
	configInst *Config
)
func GetConfig() *Config {
	configOnce.Do(func() {
		fmt.Println("初始化配置（只执行一次）")
		configInst = &Config{
			AppName: "monorepo",
			DSN:     "postgres://localhost/app",
		}
	})
	return configInst
}
// 单例内部的可变状态仍需自己加锁保护
type Counter struct {
	mu sync.Mutex
	n  int
}
func (c *Counter) Inc() int {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.n++
	return c.n
}
var counter = &Counter{} // 包级变量：进程内单例
func main() {
	var wg sync.WaitGroup
	results := make([]*Config, 10)
	for i := range results {
		wg.Add(1)
		go func(idx int) {
			defer wg.Done()
			results[idx] = GetConfig()
		}(i)
	}
	wg.Wait()
	same := true
	for i := 1; i < len(results); i++ {
		if results[i] != results[0] {
			same = false
		}
	}
	fmt.Println("所有 goroutine 拿到同一实例:", same)
	fmt.Println(GetConfig().AppName)
	var cwg sync.WaitGroup
	for i := 0; i < 5; i++ {
		cwg.Add(1)
		go func() {
			defer cwg.Done()
			counter.Inc()
		}()
	}
	cwg.Wait()
	fmt.Println("并发计数结果:", counter.n)
}`
const goSingletonOnceOutput = `初始化配置（只执行一次）
所有 goroutine 拿到同一实例: true
monorepo
并发计数结果: 5`
const csharpGodotAutoloadCode = `using Godot;
// ===== ✅ Autoload 单例：全局音频服务 =====
public partial class AudioManager : Node
{
    public static AudioManager Instance { get; private set; } = null!;
    public override void _EnterTree()
    {
        if (Instance != null && Instance != this)
        {
            GD.PushWarning("AudioManager 重复挂载，已忽略");
            QueueFree();
            return;
        }
        Instance = this;
    }
    public override void _ExitTree()
    {
        if (Instance == this) Instance = null!;
    }
    public void PlaySfx(string name)
    {
        GD.Print("[Audio] 播放音效: " + name);
    }
}
// ===== ✅ 只保留真正跨场景需要的基础设施 =====
public partial class SaveManager : Node
{
    public static SaveManager Instance { get; private set; } = null!;
    private readonly string _slotPath = "user://slot1.json";
    public override void _EnterTree()
    {
        if (Instance != null && Instance != this) { QueueFree(); return; }
        Instance = this;
    }
    public void Save(int level, int hp)
    {
        GD.Print("[Save] level=" + level + " hp=" + hp + " -> " + _slotPath);
    }
}
// ===== ❌ 滥用：把一局游戏的业务状态塞进 Autoload =====
public partial class GameManager : Node
{
    public static GameManager Instance { get; private set; } = null!;
    public int Gold { get; set; }   // 重开一局忘记清零 → 数据串档
    public int Level { get; set; }  // 测试之间互相污染
    public override void _EnterTree() => Instance = this;
}`
const singletonSummaryCard = `单例模式 Singleton 一页纸
──────────────────────────────────────────────
目的：保证一个类只有一个实例，并提供全局访问点
三要素：私有构造 + 静态实例 + 静态 getInstance()
写法：懒汉 / 饿汉 / 双检锁 / 静态内部类 / 枚举
TS 前端首选：模块单例 export const xxx = new Xxx()
线程安全：检查 + 创建必须原子化
  Go → sync.Once；C# → Lazy<T>；TS → 缓存 Promise
破坏手段：反射强转 / 序列化 / 克隆 / 多类加载器
防御：模块只导出实例、created 守卫；Java 用枚举
Go 后端：包级变量 + sync.Once，状态读写用 Mutex
Godot：Autoload 只放跨场景基础设施，别放局内状态
纪律：能注入就注入；提供 reset / dispose；测试隔离；
     进程内单例 ≠ 分布式唯一`
</script>

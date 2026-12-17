<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🔌 接口与抽象类</h1>
          <p class="text-sm text-slate-500 mt-1">interface 定义与实现 · 多接口实现 · 接口继承 · 默认接口实现 · abstract class 对比 · 依赖倒置与 IoC 伏笔</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段2 · 第7节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要接口 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要接口
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们靠 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">virtual</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">override</code> 让「子类改写父类行为」，实现了运行时多态。但继承有两个天然的局限：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>单继承限制</strong>：C# 的类只能继承<strong>一个</strong>基类，可现实业务一个对象往往身兼多职——既可以「打印」，又可以「序列化」，还可以「比较大小」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>继承是 is-a 关系</strong>：强行让「订单」继承「打印器」在语义上讲不通，而且会背上一堆无关的字段和实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨层解耦</strong>：Controller 想调用 Service、Service 想调用 Repository，但又不希望上层写死下层具体类——这就需要一层「契约」，而不是「父子继承」。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>接口（interface）</strong>就是这份契约：它只规定「能做什么」（方法、属性、事件的签名），完全不关心「怎么做」，也不占任何实例状态。任何类（甚至 struct）只要声明实现它，就承诺提供这些成员。调用方只面向接口编程，于是「换实现」不需要改调用方——这正是后面依赖注入 / IoC 的地基。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          接口像<strong>岗位说明书</strong>：「会计岗位要求：会做账、会报税」——它不规定你用什么软件、在哪个办公室干活（不关心实现与状态）。任何满足这两条的人都能上岗；公司换个会计，业务部门也不用改变工作方式。<br/>
          抽象类则像<strong>半成品模板</strong>：一份公司统一的「报销单」，已经印好了表头、编号规则、审批流程（共享代码与状态），只留「明细金额」几栏给不同部门填空（抽象方法）。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住一句话：<strong>抽象类回答「它是什么」（is-a），接口回答「它能做什么」（can-do）</strong>。本篇先讲透接口，再拿抽象类和它正面 PK。</p>
        </aside>
      </section>

      <!-- 2. interface 定义与实现 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          interface 定义与实现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          语法很简单：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">interface</code> 声明，成员只写签名不写实现（C# 8+ 的默认实现下一节再讲），成员<strong>隐式为 public abstract</strong>；类用冒号 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">:</code> 声明实现，并<strong>显式写 public</strong>。命名惯例是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">I</code> 开头。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="basicInterfaceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="basicOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>编译期检查</strong>：编译器检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConsoleLogger</code> 是否完整实现了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ILogger</code> 的每个成员，缺一个或不是 public 都直接报错。</li>
          <li><strong>创建对象</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new ConsoleLogger()</code> 在堆上创建实例，对象头里记录了它的类型。</li>
          <li><strong>接口引用</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ILogger logger</code> 只是指向该对象的一个「接口视角」引用，不复制对象。</li>
          <li><strong>虚派发</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">logger.Log(...)</code> 运行时根据对象真实类型查到对应方法表，执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConsoleLogger.Log</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileLogger.Log</code>。</li>
          <li><strong>替换实现</strong>：把变量指向另一个实现类，调用方代码一行不用改。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">interface ILogger</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class ConsoleLogger : ILogger</code> 几乎就是 TypeScript 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">interface ILogger</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class ConsoleLogger implements ILogger</code>——但有关键区别：<strong>TS 的接口只在编译期做结构检查，编译完就被擦除</strong>；C# 的接口是运行时真实存在的类型，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">is</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">as</code>、反射、ASP.NET Core 的 DI 容器、Unity 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetComponent&lt;IInteractable&gt;()</code> 都能按接口找实现。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>接口里的成员默认就是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">public abstract</code>，<strong>不能写访问修饰符</strong>，也<strong>不能有实例字段和构造函数</strong>；而实现类里的对应成员<strong>必须显式写 public</strong>，否则编译器报「not public / does not implement interface member」。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 也有 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">interface</code>，但它玩的是<strong>隐式实现（鸭子类型）</strong>：只要方法签名对上了，就自动满足接口，无需声明；C# 必须显式写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">: ILogger</code>。<br/>
          代价与收益正好互换：Go 的接口可以定义在使用方（甚至事后抽），解耦更灵活；C# 显式声明则让「谁实现了什么」一眼可查、IDE 重构更安全、DI 容器注册也明确。Go 标准库的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Reader / io.Writer</code> 和 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IComparable / IEnumerable / IDisposable</code> 一样，都是「小接口 + 多实现」的典范。
          </p>
        </aside>
      </section>

      <!-- 3. 多接口实现与接口继承 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          多接口实现与接口继承
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个类可以<strong>同时实现多个接口</strong>（用逗号分隔），这弥补了 C# 单继承的不足：基类只能有一个，但「能力证书」可以拿很多张。接口本身也可以<strong>继承接口</strong>（同样支持多个）——子接口拥有父接口的全部成员，实现子接口就必须把父子成员全部实现。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="multiInterfaceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="multiOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的「接口继承」<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">interface IRichDocument : IPrintable, ISerializable</code> ≈ Go 的<strong>接口嵌入（embedding）</strong>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type ReadWriter interface { Reader; Writer }</code> 把 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Reader</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Writer</code> 组合成更大的能力。区别是 Go 靠<strong>组合小接口</strong>，天然鼓励「小接口」；C# 的接口继承也应该是组合而非层层加码——看到 8 个方法的巨型接口，就该拆了。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>接口继承 ≠ 类继承。子接口<strong>不提供</strong>父接口成员的实现，它只是把要求变多；另外「实现子接口」和「实现父接口」是两回事——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs">Invoice</code> 实现了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs">IPrintable</code>，并不会自动变成 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs">IRichDocument</code>（上面输出里的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs">False</code>）。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>遵循<strong>接口隔离原则（ISP）</strong>——把接口拆成「能力单一」的小接口（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">IPrintable</code>、<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">ISerializable</code>），需要组合时再用接口继承拼起来。这样每个实现类只承担它真正会做的事，写测试替身也更省事。</p>
        </aside>
      </section>

      <!-- 4. 显式接口实现 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          显式接口实现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果有两个接口声明了<strong>同名同签名</strong>的成员，一个类同时实现它们时就会冲突（不能写两个同签名的 public 方法）。C# 的解法是<strong>显式接口实现</strong>：在成员名前写上「接口名.」（例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IChineseSpeaker.Speak</code>）。这个成员不写访问修饰符，隐式为私有，<strong>只能通过对应的接口引用访问</strong>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="explicitInterfaceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="explicitOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>显式消歧要求两个接口<strong>各自声明</strong>同名成员。如果它们都继承同一个父接口、共享父接口里的那一个 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Speak()</code>，那在类里其实只有一个槽位，强行写 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">IChineseSpeaker.Speak</code> 会报 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">CS0539</code>——它们本来就是同一个成员。显式实现还有两个实用场景：① 想让某个成员<strong>只通过接口暴露</strong>，避免污染类的公开 API；② 对不需要的接口成员提供一份「降级实现」（比如抛 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">NotSupportedException</code> 或写成空方法），同时类上仍有其他更友好的公开方法。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          TS 里两个接口同名成员冲突时，实现类只能提供<strong>一个</strong>合并的方法，没法分别实现；C# 的显式实现像给每个接口方法加了「命名空间前缀」——<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">(zh as IChineseSpeaker).speak()</code> 和 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">(en as IEnglishSpeaker).speak()</code> 各走各的，互不干扰，而且必须转型成对应接口才看得见。</p>
        </aside>
      </section>

      <!-- 5. 默认接口实现 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          默认接口实现（C# 8+）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 8 之前，接口成员只能是抽象签名；一旦给接口加方法，所有实现类都会编译失败。C# 8 引入<strong>默认接口成员（Default Interface Implementation, DIM）</strong>：接口里可以给方法/属性写默认实现，也可以有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static</code> 方法。实现类<strong>可以</strong>（而非必须）提供自己的版本来覆盖默认行为——非常适合给已有接口「平滑加功能」。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="defaultInterfaceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="defaultOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>默认实现是<strong>接口的成员，不是类的成员</strong>。如果 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Circle</code> 自己没写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Describe()</code>，那么 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new Circle(2).Describe()</code> <strong>编译不过</strong>，必须先赋给 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IShape</code> 变量再调用。另外别把 DIM 当「普通基类」用——接口仍不能存实例状态，复杂共享逻辑应该放抽象类或辅助类里。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的接口嵌入只能「合并方法集」，<strong>不能提供默认实现</strong>——想复用代码通常得组合一个结构体嵌入进去。C# 的 DIM 更接近 Java 8 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">default</code> 方法，目的很务实：比如 .NET 后来给 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IEnumerable</code> 生态加新成员时，靠默认实现避免把全世界的实现类炸掉。写业务代码时，它更多是「版本兼容兜底」，而不是首选的代码复用手段。
          </p>
        </aside>
      </section>

      <!-- 6. 抽象类 vs 接口 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          抽象类 vs 接口：对比与选型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          抽象类用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">abstract class</code> 声明：不能 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code>，可以包含抽象成员（子类必须用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">override</code> 实现）和普通成员（共享代码、字段、构造函数）。它和接口最本质的区别是：<strong>抽象类承载「状态 + 实现」，接口定义「契约」</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">abstract class 抽象类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">interface 接口</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">实例字段 / 状态</td><td class="px-4 py-2 border border-slate-200">✅ 可以有字段和构造函数</td><td class="px-4 py-2 border border-slate-200">❌ 不能有实例字段；C# 8+ 可有静态成员</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">成员实现</td><td class="px-4 py-2 border border-slate-200">抽象方法 + 具体方法混合</td><td class="px-4 py-2 border border-slate-200">默认是抽象签名；C# 8+ 支持默认实现</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">一个类能用几个</td><td class="px-4 py-2 border border-slate-200">只能继承 <strong>1 个</strong>基类</td><td class="px-4 py-2 border border-slate-200">可实现<strong>任意多个</strong>接口</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">成员访问级别</td><td class="px-4 py-2 border border-slate-200">public / protected / private 随意</td><td class="px-4 py-2 border border-slate-200">默认 public；实现类成员必须 public</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">构造与初始化</td><td class="px-4 py-2 border border-slate-200">构造函数初始化共享状态</td><td class="px-4 py-2 border border-slate-200">无构造函数，不能直接 new</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">设计语义</td><td class="px-4 py-2 border border-slate-200">is-a：是一种（共享骨架）</td><td class="px-4 py-2 border border-slate-200">can-do：能做（能力契约）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">值类型能用吗</td><td class="px-4 py-2 border border-slate-200">❌ struct 不能继承类</td><td class="px-4 py-2 border border-slate-200">✅ struct 可实现接口（如 <code class="bg-slate-100 px-1 rounded font-mono text-xs">IComparable</code>）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">典型用途</td><td class="px-4 py-2 border border-slate-200">模板方法、公共逻辑、领域基类</td><td class="px-4 py-2 border border-slate-200">依赖注入契约、多态能力、跨层边界</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者还能<strong>组合使用</strong>：抽象类实现接口并提供公共实现，子类继承抽象类、按需 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">override</code> 抽象方法——这就是经典的「接口定契约 + 抽象类做骨架」模式。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="abstractVsInterfaceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="abstractOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">选型经验法则</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>需要共享字段 / 状态、构造函数、模板流程</strong> → 选<strong>抽象类</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>只定义能力、多个不相关的类都要具备、要注入替换</strong> → 选<strong>接口</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>需要多继承语义</strong>（既要有 A 能力又要有 B 能力）→ 只能靠<strong>多个接口</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>struct 要多态</strong> → 只能用<strong>接口</strong>（struct 不能继承类）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拿不准</strong> → 先定义<strong>接口</strong>；当多个实现出现重复代码、且确实是同一家族时，再抽一层抽象基类。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>三层架构里的依赖方向永远是「上层依赖抽象」：<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Controller → IService → IRepository</code>。接口名用「I + 名词/能力」描述角色（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">ILogger</code>、<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IUserRepository</code>），抽象类名用「Base」或领域名词（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">ShapeBase</code>、<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Entity</code>）。</p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>别犯两个极端错误：① <strong>为每个类都配一个接口</strong>（尤其只有唯一实现、没有测试需求的 DTO/工具类），纯属样板代码；② 在抽象类里写了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">public virtual void Foo()</code> 却让子类误用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new</code> 隐藏——正确做法是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">override</code>，且抽象方法不能用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">virtual</code> 修饰（本身就是隐式虚方法）。</p>
        </aside>
      </section>

      <!-- 7. 依赖倒置与 IoC 伏笔 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          依赖倒置与 IoC 伏笔
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          接口真正改变代码结构的地方，是<strong>依赖倒置原则（DIP）</strong>：高层业务模块不应该依赖低层具体实现，两者都应该依赖抽象（接口）。放到一个最熟悉的场景里——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UserService</code> 需要读写用户数据：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>❌ 反面写法</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">UserService</code> 内部直接 <code class="bg-slate-100 px-1 rounded font-mono text-xs">new SqlUserRepository()</code> → 绑死具体实现，换数据库/写单元测试都很难。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>✅ 正确写法</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">UserService</code> 的构造函数接收 <code class="bg-slate-100 px-1 rounded font-mono text-xs">IUserRepository</code>，具体用内存版、SQL 版还是测试替身，由外部决定——这就是<strong>依赖注入（DI）</strong>。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="diCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="diOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当项目里实现类变多，手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 会很繁琐，于是出现 <strong>IoC 容器（控制反转容器）</strong>：你在启动时登记「接口 → 实现」的映射，容器负责创建对象并自动把依赖塞进构造函数。ASP.NET Core 内置了同一套机制：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="diRegistrationCode" title="Program.cs（ASP.NET Core，示意）" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意：容器能工作的<strong>唯一前提</strong>就是这里——所有服务都靠接口解耦。等到阶段 6 / 阶段 7 学 ASP.NET Core 时，你会天天和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Services.AddScoped&lt;IUserRepository, SqlUserRepository&gt;()</code> 打交道，现在只要记住这个伏笔即可。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这就是 Go 后端最常见的 <strong>repository 模式</strong>：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type UserRepository interface { FindByID(id int) (*User, error); Save(u *User) error }</code>，业务层 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">UserService</code> 持有一个接口字段，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">main</code> 里再把 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">NewMySQLRepository(db)</code> 塞进去；测试时换成内存 fake。Go 标准库的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">database/sql</code> 驱动、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">http.Handler</code> 以及 wire / fx 等 DI 工具，背后都是同一条原则——<strong>依赖接口，不依赖实现</strong>。区别只是 C# 有语言级 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">: IRepo</code> 声明和官方 DI 容器，Go 靠约定与构造函数手工装配。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          如果你写过 Vue / React 的依赖注入或 Hook 测试：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">provide('api', mockApi)</code> 替换真实请求、组件只依赖 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">useApi()</code> 返回的接口，本质就是这里的「构造函数注入接口」。Node.js 里 NestJS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">@Injectable()</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">constructor(private repo: UserRepository)</code> 几乎和 C# 的 ASP.NET Core DI 一模一样。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>依赖倒置像「公司不自己养厨师，而是和餐饮公司签合同」</strong>：公司（高层模块）规定「每天 12 点供应 100 份午餐」（接口），具体由哪家餐饮公司做（低层实现）不写死在公司制度里，换供应商（换实现 / 测试替身）不用重写公司流程。如果公司自己雇厨师、自己买菜、自己定菜谱（直接 new 具体类），想换口味就得大动干戈。</p>
        </aside>
      </section>

      <!-- 8. 常见 BCL 接口 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见 BCL 接口：IComparable / IEnumerable / IDisposable
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          接口思想在 .NET 基础类库（BCL）里无处不在。下面三个是最高频的「官方接口」，它们分别解决三类问题：<strong>能比较大小</strong>、<strong>能被遍历</strong>、<strong>能被释放</strong>。理解了它们，你就明白为什么 C# 语言和框架都围着接口转。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要求实现的成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁在用它</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">IComparable&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">int CompareTo(T other)</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">List&lt;T&gt;.Sort()</code>、<code class="bg-slate-100 px-1 rounded font-mono text-xs">Array.Sort</code>、LINQ <code class="bg-slate-100 px-1 rounded font-mono text-xs">OrderBy</code> 默认比较器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">IEnumerable&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">IEnumerator&lt;T&gt; GetEnumerator()</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">foreach</code>、LINQ（<code class="bg-slate-100 px-1 rounded font-mono text-xs">Where / Select / Sum</code>…）、集合的集合</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">IDisposable</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">void Dispose()</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded font-mono text-xs">using</code> 语句、数据库连接、文件流、HttpClient</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个综合示例一次演示三个接口：自定义 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Player</code> 实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IComparable&lt;Player&gt;</code> 后可被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sort()</code> 排序；自定义 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Team</code> 实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;Player&gt;</code> 后可被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach</code> 遍历；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CsvExporter</code> 实现 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code> 后交给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 自动释放。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bclInterfacesCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="bclOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          ① <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IComparable&lt;T&gt;</code> ≈ 给 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Array.prototype.sort((a, b) =&gt; a.score - b.score)</code> 提供固定比较逻辑（返回值语义也一样：负/零/正）；<br/>
          ② <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Symbol.iterator</code>——实现后 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">for...of</code> 和展开运算符就能用，C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">foreach</code> 会去找 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetEnumerator()</code> 这个「约定方法」；<br/>
          ③ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IDisposable</code> ≈ Node/TS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[Symbol.dispose]()</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">using</code> 声明，或旧式的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try { ... } finally { conn.close() }</code>——确定性地在离开作用域时释放资源。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>实现 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IDisposable</code> 后，调用方<strong>必须</strong>用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">using</code> 或手动 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code>，否则文件句柄、数据库连接会泄露（GC 只能回收托管内存，不知道「及时关连接」）。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Dispose()</code> 要写成<strong>幂等</strong>的（重复调用无害），并在释放后让后续操作抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ObjectDisposedException</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>现代 C# 更常用「using 声明」：<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">using var exporter = new CsvExporter();</code>，不加花括号，在<strong>当前作用域结束时</strong>自动 Dispose。三个接口都还有泛型/异步扩展版本（<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;T&gt;</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">IAsyncDisposable</code>），阶段 6 学异步流时会再见到。</p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>
        <h3 class="text-slate-800 font-semibold mb-2">错误 1：实现接口的成员忘了写 public</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          接口成员默认是 public，实现时也必须 public。下面写法会报 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CS0535: 'ConsoleLogger' does not implement interface member 'ILogger.Log(string)'</code>：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="Program.cs（错误示例，编译失败）" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">错误 2：混淆「接口实现」和「抽象类重写」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>实现接口</strong>：写普通 public 方法（无需 <code class="bg-slate-100 px-1 rounded font-mono text-xs">override</code>，除非基类已提供了虚实现）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>继承抽象类</strong>：实现抽象方法必须写 <code class="bg-slate-100 px-1 rounded font-mono text-xs">override</code>；不写会报错，写成 <code class="bg-slate-100 px-1 rounded font-mono text-xs">new</code> 会隐藏而不是多态重写。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>如果一个类<strong>同时</strong>继承基类、实现接口，且基类里已有同名 <code class="bg-slate-100 px-1 rounded font-mono text-xs">virtual</code> 成员，这时子类要用 <code class="bg-slate-100 px-1 rounded font-mono text-xs">override</code> 才能同时覆盖两者。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把接口当<strong>调用方与实现方的合同</strong>来设计：① 先问「调用方真正需要什么能力」，只把用得到的成员放进接口（ISP）；② 接口定义在<strong>使用方所在层</strong>或领域层，而不是实现方；③ 构造函数注入接口、字段声明为接口类型（<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">private readonly ILogger _logger;</code>）；④ 写测试时用 Fake / Mock 替换实现——正如第 7 节的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">FakeUserRepository</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断「是否需要接口」的一个实用检验：<strong>是否存在替换实现的需求</strong>（多实现、跨层解耦、单元测试替身）？有就抽接口；没有、只有一个内部实现、也不会被外部注入的纯数据或工具类，直接用具体类型反而更清晰——<strong>过度抽象比不抽象更难维护</strong>。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>interface = 能力契约</strong>：只有成员签名，没有实例状态；成员默认 public abstract，实现类的成员必须写 public。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多接口 + 接口继承</strong>：一个类可实现任意多个接口；接口可以多继承其他接口，用于组合小契约。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>显式接口实现</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">接口名.成员</code> 解决同名冲突，只有转成对应接口引用才能访问。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认接口实现（C# 8+）</strong>：接口可带默认方法体和静态方法，用于接口演进；仍不能持有实例状态，默认方法只能通过接口引用调用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型</strong>：共享状态与公共骨架 → 抽象类（单继承）；定义能力与跨层解耦 → 接口（可多实现，struct 也能用）。两者可组合：<code class="bg-slate-100 px-1 rounded font-mono text-xs">抽象基类 : 接口</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>依赖倒置 / IoC 伏笔</strong>：高层模块构造函数注入接口，低层实现可替换；ASP.NET Core 的 DI 容器就建立在这之上。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>BCL 三剑客</strong>：<code class="bg-slate-100 px-1 rounded font-mono text-xs">IComparable&lt;T&gt;</code>（排序）、<code class="bg-slate-100 px-1 rounded font-mono text-xs">IEnumerable&lt;T&gt;</code>（foreach / LINQ）、<code class="bg-slate-100 px-1 rounded font-mono text-xs">IDisposable</code>（using 释放资源）。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 一句话记住：</strong><strong>接口定「能做什么」且可多实现，抽象类给「是什么」并共享状态</strong>；面向接口编程 + 构造函数注入，是 C# 工程化和 ASP.NET Core 生态的起点。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-2-6-polymorphism'" text="← 上一节：多态、virtual 与 override" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-2-8-structs-records'" text="下一节：结构体与记录类型 (record) →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要接口" },
  { id: "sec-2", name: "interface 定义与实现" },
  { id: "sec-3", name: "多接口实现与接口继承" },
  { id: "sec-4", name: "显式接口实现" },
  { id: "sec-5", name: "默认接口实现（C# 8+）" },
  { id: "sec-6", name: "抽象类 vs 接口：对比与选型" },
  { id: "sec-7", name: "依赖倒置与 IoC 伏笔" },
  { id: "sec-8", name: "常见 BCL 接口" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const basicInterfaceCode = `using System;

// ① 面向接口编程：调用方只依赖 ILogger，不关心背后是哪种实现
ILogger logger = new ConsoleLogger();
logger.Log("程序启动");

WriteLog(new FileLogger(), "用户登录成功");

logger = new FileLogger();     // 运行期换成另一个实现
logger.Log("程序退出");

// ❌ logger = new object();   // 编译错误：object 没有实现 ILogger

static void WriteLog(ILogger target, string message)
{
    target.Log(message);
}

// ===== 接口与实现类（顶级语句必须写在类型声明之前） =====

// 接口：只规定「能做什么」，不规定「怎么做」；成员隐式为 public abstract
interface ILogger
{
    void Log(string message);
}

// 实现类：冒号表示实现接口，方法必须显式写 public
class ConsoleLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine($"[控制台] {message}");
    }
}

class FileLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine($"[文件] {message} -> app.log");
    }
}`

const basicOutput = `$ dotnet run
[控制台] 程序启动
[文件] 用户登录成功 -> app.log
[文件] 程序退出 -> app.log`

const multiInterfaceCode = `using System;

IRichDocument doc = new Report("2026 年度报告");
Console.WriteLine(doc.Title);          // 子接口新增的属性
Console.WriteLine(doc.Print());        // 来自父接口 IPrintable
Console.WriteLine(doc.ToJson());       // 来自父接口 ISerializable

// 同一个对象，可以按不同接口视角使用
IPrintable asPrintable = doc;
ISerializable asSerializable = doc;
Console.WriteLine(asPrintable is Report);   // True：底层对象仍是 Report
Console.WriteLine(asSerializable.ToJson());

// 一个类可以实现多个互不相关的接口
var invoice = new Invoice();
Console.WriteLine(invoice is IPrintable);     // True
Console.WriteLine(invoice is IRichDocument);  // False：没实现子接口
Console.WriteLine(invoice is ISerializable);  // True

// ===== 接口声明 =====
interface IPrintable
{
    string Print();
}

interface ISerializable
{
    string ToJson();
}

// 接口继承：把多个小接口组合成更大的契约
interface IRichDocument : IPrintable, ISerializable
{
    string Title { get; }
}

// ===== 实现类 =====
class Report : IRichDocument
{
    public string Title { get; }

    public Report(string title) => Title = title;

    public string Print() => $"打印文档：{Title}";
    public string ToJson() => $"{{ title: '{Title}' }}";
}

class Invoice : IPrintable, ISerializable
{
    public string Print() => "打印发票";
    public string ToJson() => "{ kind: 'invoice' }";
}`

const multiOutput = `$ dotnet run
2026 年度报告
打印文档：2026 年度报告
{ title: '2026 年度报告' }
True
{ title: '2026 年度报告' }
True
False
True`

const explicitInterfaceCode = `using System;

var speaker = new Bilingual();
// speaker.Speak();  // ❌ 编译错误：Speak 被显式实现，Bilingual 上没有公开的 Speak

// 必须转成对应接口才能调用
IChineseSpeaker zh = speaker;
IEnglishSpeaker en = speaker;
Console.WriteLine(zh.Speak());
Console.WriteLine(en.Speak());

// 通过接口类型传参，依然是多态调用
ShowZh(zh);
ShowEn(en);

// 类内部显式转型后调用
Console.WriteLine(speaker.SpeakBoth());

static void ShowZh(IChineseSpeaker s) => Console.WriteLine($"[中文] {s.Speak()}");
static void ShowEn(IEnglishSpeaker s) => Console.WriteLine($"[英文] {s.Speak()}");

// ===== 接口声明：两个接口都各自声明同名成员 Speak =====
interface IChineseSpeaker
{
    string Speak();
}

interface IEnglishSpeaker
{
    string Speak();
}

// ===== 实现类 =====
class Bilingual : IChineseSpeaker, IEnglishSpeaker
{
    // 显式接口实现：写「接口名.方法名」，不能加访问修饰符，隐式为 private
    string IChineseSpeaker.Speak() => "你好，世界！";
    string IEnglishSpeaker.Speak() => "Hello, world!";

    public string SpeakBoth()
        => $"{((IChineseSpeaker)this).Speak()} / {((IEnglishSpeaker)this).Speak()}";
}`

const explicitOutput = `$ dotnet run
你好，世界！
Hello, world!
[中文] 你好，世界！
[英文] Hello, world!
你好，世界！ / Hello, world!`

const defaultInterfaceCode = `using System;

IShape[] shapes = { new Circle(2), new Square(3) };
foreach (IShape shape in shapes)
{
    Console.WriteLine($"{shape.GetType().Name}: {shape.Describe()}");
}

// ⚠️ 默认实现属于「接口」而不是「类」：
// var circle = new Circle(2);
// circle.Describe();   // ❌ 编译错误：Circle 上没有 Describe 方法

// Circle 自己实现的成员可以直接在类上调用
Console.WriteLine($"半径 1 的圆面积：{new Circle(1).Area():F2}");

// 接口里的静态方法（C# 8+）
IShape unit = IShape.Unit();
Console.WriteLine(unit.Describe());

// ===== 接口：定义契约 + 少量默认实现 =====
interface IShape
{
    double Area();

    // 默认实现：实现类不写 Describe 也能用
    string Describe() => $"面积 = {Area():F2}";

    // 静态方法也可以有方法体，常用于工厂方法
    static IShape Unit() => new Square(1);
}

class Circle : IShape
{
    private readonly double _radius;

    public Circle(double radius) => _radius = radius;

    public double Area() => Math.PI * _radius * _radius;
    // 没写 Describe()，自动使用接口默认实现
}

class Square : IShape
{
    private readonly double _side;

    public Square(double side) => _side = side;

    public double Area() => _side * _side;

    // 自己提供同名方法，覆盖默认实现
    public string Describe() => $"正方形，面积 = {Area():F2}";
}`

const defaultOutput = `$ dotnet run
Circle: 面积 = 12.57
Square: 正方形，面积 = 9.00
半径 1 的圆面积：3.14
正方形，面积 = 1.00`

const abstractVsInterfaceCode = `using System;
using System.Collections.Generic;

// 调用方面向接口编程，不关心背后是继承链的哪一层
var shapes = new List<IShape> { new Circle("红", 2), new Rect("蓝", 3, 4) };
foreach (IShape s in shapes)
{
    Console.WriteLine(s.Describe());
}

// ===== 接口：只定义契约 =====
interface IShape
{
    string Color { get; }
    double Area();
    string Describe();
}

// ===== 抽象类：实现接口，并把公共代码集中一次 =====
abstract class ShapeBase : IShape
{
    public string Color { get; }

    protected ShapeBase(string color) => Color = color;

    // 抽象方法：子类必须用 override 实现
    public abstract double Area();

    // 模板方法：公共逻辑只写一遍，子类不用重复
    public string Describe() => $"{GetType().Name}({Color}) 面积 = {Area():F2}";
}

class Circle : ShapeBase
{
    private readonly double _r;

    public Circle(string color, double r) : base(color) => _r = r;

    public override double Area() => Math.PI * _r * _r;
}

class Rect : ShapeBase
{
    private readonly double _w;
    private readonly double _h;

    public Rect(string color, double w, double h) : base(color)
    {
        _w = w;
        _h = h;
    }

    public override double Area() => _w * _h;
}`

const abstractOutput = `$ dotnet run
Circle(红) 面积 = 12.57
Rect(蓝) 面积 = 12.00`

const diCode = `using System;
using System.Collections.Generic;

// ① 业务只依赖抽象 IUserRepository，运行时才决定注入哪个实现
var service = new UserService(new InMemoryUserRepository());
service.Register(1, "Alice");
service.Greet(1);
service.Greet(2);

// ② 测试时注入假实现（Fake），UserService 一行不改
var testService = new UserService(new FakeUserRepository());
testService.Greet(1);

// ===== 抽象（接口）：高层与低层共同依赖的契约 =====
interface IUserRepository
{
    User? FindById(int id);
    void Save(User user);
}

// ===== 实现 A：内存版（本地开发 / 演示） =====
class InMemoryUserRepository : IUserRepository
{
    private readonly Dictionary<int, User> _store = new();

    public User? FindById(int id)
        => _store.TryGetValue(id, out User? user) ? user : null;

    public void Save(User user) => _store[user.Id] = user;
}

// ===== 实现 B：测试替身（Fake） =====
class FakeUserRepository : IUserRepository
{
    private readonly Dictionary<int, User> _store = new()
    {
        [1] = new User(1, "测试用户 Bob"),
    };

    public User? FindById(int id)
        => _store.TryGetValue(id, out User? user) ? user : null;

    public void Save(User user) => _store[user.Id] = user;
}

// ===== 高层模块：构造函数注入接口（依赖倒置） =====
class UserService
{
    private readonly IUserRepository _repo;

    public UserService(IUserRepository repo) => _repo = repo;

    public void Register(int id, string name)
    {
        _repo.Save(new User(id, name));
        Console.WriteLine($"已注册：{name} (id={id})");
    }

    public void Greet(int id)
    {
        User? user = _repo.FindById(id);
        Console.WriteLine(user is null ? $"用户 {id} 不存在" : $"欢迎回来，{user.Name}！");
    }
}

class User
{
    public int Id { get; }
    public string Name { get; }

    public User(int id, string name)
    {
        Id = id;
        Name = name;
    }
}`

const diOutput = `$ dotnet run
已注册：Alice (id=1)
欢迎回来，Alice！
用户 2 不存在
欢迎回来，测试用户 Bob！`

const diRegistrationCode = `// ASP.NET Core 内置 DI 容器（Microsoft.Extensions.DependencyInjection）
// 需在 Web 项目模板中，引用 Microsoft.AspNetCore.App 即可
var builder = WebApplication.CreateBuilder(args);

// 登记「接口 → 实现」的映射：Scoped 表示每个 HTTP 请求创建一个实例
builder.Services.AddScoped<IUserRepository, SqlUserRepository>();
builder.Services.AddScoped<UserService>();

var app = builder.Build();

// 控制器 / 最小 API 的构造函数只要声明 IUserRepository，
// 容器会自动解析并注入 SqlUserRepository 实例
app.MapGet("/users/{id:int}", (int id, UserService svc) =>
{
    svc.Greet(id);
    return Results.Ok();
});

app.Run();`

const bclInterfacesCode = `using System;
using System.Collections;
using System.Collections.Generic;

// ① IComparable<T>：让 Player 可以被 List.Sort / Array.Sort 排序
var team = new Team();
team.Add(new Player("Alice", 120));
team.Add(new Player("Bob", 95));
team.Add(new Player("Carol", 140));

var sorted = new List<Player>(team);   // Team 实现了 IEnumerable<Player>，可直接拷贝
sorted.Sort();                         // 逐元素调用 CompareTo
foreach (Player p in sorted)
{
    Console.WriteLine($"{p.Name}: {p.Score}");
}

// ② IEnumerable<T>：Team 可以被 foreach 遍历
Console.WriteLine($"最高分: {team.GetTopScore()}");

// ③ IDisposable：using 块结束时自动调用 Dispose（即使中途抛异常）
using (var exporter = new CsvExporter())
{
    exporter.Write("Alice,120");
}
Console.WriteLine("using 块已结束");

// ===== IComparable<Player>：按分数升序比较 =====
class Player : IComparable<Player>
{
    public string Name { get; }
    public int Score { get; }

    public Player(string name, int score)
    {
        Name = name;
        Score = score;
    }

    public int CompareTo(Player? other)
    {
        if (other is null) return 1;          // null 排在自己前面
        return Score.CompareTo(other.Score);  // 负数=我小，0=相等，正数=我大
    }
}

// ===== IEnumerable<Player>：自定义可遍历集合 =====
class Team : IEnumerable<Player>
{
    private readonly List<Player> _players = new();

    public void Add(Player p) => _players.Add(p);

    // foreach 真正调用的方法
    public IEnumerator<Player> GetEnumerator() => _players.GetEnumerator();

    // 非泛型版本：显式实现，转交给泛型版本即可
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();

    public int GetTopScore()
    {
        int max = 0;
        foreach (Player p in _players)
        {
            if (p.Score > max) max = p.Score;
        }
        return max;
    }
}

// ===== IDisposable：管理文件句柄等非托管资源 =====
class CsvExporter : IDisposable
{
    private bool _disposed;

    public CsvExporter() => Console.WriteLine("打开文件句柄");

    public void Write(string line)
    {
        if (_disposed) throw new ObjectDisposedException(nameof(CsvExporter));
        Console.WriteLine($"写入: {line}");
    }

    public void Dispose()
    {
        if (_disposed) return;   // 幂等：重复 Dispose 安全
        _disposed = true;
        Console.WriteLine("关闭文件句柄");
    }
}`

const bclOutput = `$ dotnet run
Bob: 95
Alice: 120
Carol: 140
最高分: 140
打开文件句柄
写入: Alice,120
关闭文件句柄
using 块已结束`

const errorCode = `using System;

interface ILogger
{
    void Log(string message);
}

class ConsoleLogger : ILogger
{
    // ❌ 编译错误 CS0535：少了 public，接口成员默认是 public
    void Log(string message)
    {
        Console.WriteLine(message);
    }
}

// ✅ 正确写法
class CorrectLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine(message);
    }
}`
</script>

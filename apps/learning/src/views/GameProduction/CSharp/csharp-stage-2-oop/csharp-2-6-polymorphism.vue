<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🎭 多态、virtual 与 override</h1>
          <p class="text-sm text-slate-500 mt-1">
            同一个调用、不同实现：编译时类型与运行时类型、virtual/override、抽象成员、new 隐藏对比、is/as 与插件架构
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段2 · 第6节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 编译时类型 vs 运行时类型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          编译时类型 vs 运行时类型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>多态（Polymorphism）</strong>的核心是：<strong>同一段调用代码，根据对象的实际类型执行不同的实现</strong>。
          在 C# 中理解多态，必须先分清两个概念：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">由什么决定</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">编译时类型（声明类型）</td>
                <td class="px-4 py-2 border border-slate-200">变量声明时的类型，编译期就确定</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Unit unit = new Mage("法师");</code> 中的 <code>Unit</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">运行时类型（实际类型）</td>
                <td class="px-4 py-2 border border-slate-200">new 出来的是哪个类的对象，运行期才确定</td>
                <td class="px-4 py-2 border border-slate-200">上面对象的实际类型是 <code>Mage</code>；<code>unit.GetType()</code> 返回 <code>typeof(Mage)</code></td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键规则：<strong>调用普通成员时按编译时类型绑定</strong>（只能调用声明类型上存在的成员）；
          <strong>调用 virtual 成员时按运行时类型分派</strong>——这就是多态生效的地方。
          子类对象赋值给父类变量是完全合法的（is-a 关系），这叫<strong>向上转型</strong>，而且是隐式的。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeTypeSnippet" title="类型观察.cs" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            就像商场里的“播放”按钮：按钮上只写着“播放”（编译时类型），你并不知道背后接的是电视、音响还是投影仪（运行时类型）。
            按下按钮这个动作是同一个，具体播放什么由真正连接的设备决定。
            如果按钮是“隐藏成员”（非虚方法），那它就只按按钮面板上的说明执行，不会问设备实际是什么。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TypeScript 里写 <code>const unit: Unit = new Mage("法师")</code>，<code>Unit</code> 是编译期类型注解、运行时会被擦除；真正决定行为的是对象的原型链。
            JS 的方法调用几乎都是“动态查找”的，所以天然有多态；而 C# 默认采用静态绑定，必须用 <code>virtual</code> / <code>override</code> 显式声明“这里要动态分派”。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            调用方只需要依赖父类（或抽象类）类型，就能统一处理一整组子类对象。以后新增子类时，调用方的循环代码一行都不用改——
            这就是设计原则中的<strong>开闭原则</strong>（对扩展开放，对修改关闭）。
          </p>
        </aside>
      </section>

      <!-- 2. virtual 与 override -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          virtual 与 override 基础
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 C# 中，父类成员默认<strong>不允许</strong>子类重写。想要开放扩展点，必须分两步：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>父类用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">virtual</code> 标记方法/属性：表示“我提供默认实现，子类可以重写”。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>子类用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">override</code> 重写：签名必须与父类虚成员一致，访问级别也不能改变。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>子类<strong>可以不重写</strong>，此时沿用父类默认实现；<code>virtual</code> 不是必须被重写的。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeVirtualBasics" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputVirtualBasics" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程拆解（以 <code>foreach</code> 中的 <code>unit.Attack()</code> 为例）：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译期：变量 <code>unit</code> 的声明类型是 <code>Unit</code>，编译器检查 <code>Unit</code> 上是否存在可访问的 <code>Attack</code> 方法，并把它标记为虚调用槽位。</li>
          <li>运行期：取出 <code>unit</code> 实际指向的对象，读取该对象类型的方法表（vtable / method table）。</li>
          <li>在方法表中找到 <code>Attack</code> 槽位对应的最派生实现：如果是 <code>Soldier</code> 就调用 <code>Soldier.Attack</code>，是 <code>Archer</code> 就调用 <code>Archer.Attack</code>。</li>
          <li>执行完毕返回结果，调用方代码完全不关心具体是哪个子类。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            两个最常见的编译错误：<br/>
            1) 父类方法没写 <code>virtual</code>，子类却写 <code>override</code> → CS0506（无法重写继承成员，因为它未标记为 virtual/abstract/override）。<br/>
            2) 子类写了 <code>override</code> 但方法名/参数/返回类型与父类不一致 → CS0115（找不到适合的方法来重写）。
            记住：签名必须完全匹配，包括参数类型和个数。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            不是所有成员都能标 <code>virtual</code>：<code>static</code>、<code>private</code>、构造函数不能是虚成员；
            字段也不能单独标 <code>virtual</code>（需要把字段包装成 <code>virtual</code> 属性）。<code>virtual</code> 和 <code>override</code> 只适用于实例方法、属性、索引器和事件。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有继承和 <code>override</code> 关键字，多态通过<strong>接口</strong>实现：比如定义 <code>type Attacker interface { Attack() }</code>，
            把不同的类型放进同一个切片，循环里调用 <code>a.Attack()</code> 就会动态分派到各自的实现。
            C# 的 <code>virtual</code>/<code>override</code> 额外允许“父类先给一份默认实现，子类按需覆盖”，这是 Go 的结构体嵌入做不到的层级扩展方式。
          </p>
        </aside>
      </section>

      <!-- 3. 抽象成员 abstract -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          抽象成员：abstract
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果父类根本给不出一个有意义的默认实现（比如“技能”的施放细节），可以用
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">abstract</code> 声明抽象成员：
          它只有签名、没有方法体，强制每个具体子类实现。规则如下：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>抽象类</strong>用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">abstract class</code> 声明，不能 <code>new</code> 出来，只能作为基类。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>抽象成员</strong>只能出现在抽象类里（<code>abstract</code> 方法、属性、索引器、事件），没有方法体，不能是 <code>private</code>、<code>static</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>非抽象子类必须用 <code>override</code> 实现所有抽象成员；如果子类也不实现，那它自己也得声明为 <code>abstract</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>抽象类<strong>可以</strong>有构造函数、字段、普通方法和已经实现的虚方法——它是“半成品基类”，比接口能承载更多共享代码。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的例子同时演示了经典的<strong>模板方法模式</strong>：基类 <code>Skill.Cast</code> 规定固定流程（打印开始、执行效果、打印结果），
          把真正变化的一步 <code>Execute</code> 声明为抽象方法，交给子类填写。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeAbstractSkill" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputAbstractSkill" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            抽象类像一张“岗位流程表”：公司规定所有岗位都按“签到 → 做本职工作 → 提交日报”的流程走（<code>Cast</code> 模板流程），
            但“做本职工作”这一栏只写了占位符（<code>abstract Execute</code>），由每个岗位入职时自己填写具体内容。
            流程表本身不能直接当成一个员工来用（不能 <code>new</code> 抽象类）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            对抽象类实例化（<code>new Skill()</code>）会编译报错 CS0144；在非抽象类里写抽象成员会报 CS0513。
            另外，抽象方法虽然隐含“可被重写”，但子类实现时仍然必须写 <code>override</code> 关键字，不能省略。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TS 的 <code>abstract class Skill { abstract execute(target: Character): void }</code> 几乎一一对应；
            而 React/Vue 里的“基类组件 + 模板方法（生命周期钩子）”也是同样思路：框架负责调用顺序，业务只填钩子。
            区别在于 JS/TS 的 <code>abstract</code> 只在编译期检查，C# 由运行时和编译器共同保证。
          </p>
        </aside>
      </section>

      <!-- 4. base 调用与 sealed override -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          base 调用与 sealed override
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在重写方法里，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base.Method()</code>
          可以调用<strong>父类的原始实现</strong>。这不会自动发生：如果你重写了方法但没调用 <code>base</code>，父类逻辑就完全不执行了。
          常见用法是“在父类行为基础上追加/增强”，例如先执行父类的初始化，再增加自己的日志。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>sealed override</strong>：给重写方法加上 <code>sealed</code>，表示“我重写了它，并禁止更下层再重写”。
          它把多态链在这里封口，常用于某个子类已经给出最终行为的情况。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSealedOverride" title="sealed-override.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          代码中 <code>SuperBoss</code> 试图再次重写 <code>Die</code> 会直接编译失败（CS0239：无法重写继承成员，因为它已被密封）。
          <code>sealed override</code> 与继承那一节学的 <code>sealed class</code> 是一对：一个封住整体派生，一个封住单个成员的进一步重写。
          注意 <code>sealed</code> 只能和 <code>override</code> 一起用在成员上，不能单独封印一个非重写的普通方法（那种情况本来就没人能重写它）。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>base</code> 只指向<strong>直接父类</strong>。在多层继承中，每一层都调用 <code>base.Method()</code>，调用会沿着继承链逐层向上传递；
            如果中间某一层没调用 <code>base</code>，更上层的行为就会在这一层被截断。写重写方法时，先想清楚“父类逻辑要不要保留”。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            不要在父类构造函数里调用 <code>virtual</code> 方法。因为父类构造时，子类字段还没初始化，动态分派却会执行子类的重写版本，
            于是重写方法读到的是默认值（<code>0</code>/<code>null</code>），轻则逻辑错误，重则 <code>NullReferenceException</code>。
            需要初始化扩展点时，用构造参数传入，或把初始化放到对象构造完成后的显式方法中。
          </p>
        </aside>
      </section>

      <!-- 5. new 隐藏 vs override -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          new 隐藏 vs override 重写
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节已经见过 <code>new</code> 成员隐藏，这里把它和 <code>override</code> 放在同一段代码里对比：
          两种写法都能让子类出现一个同名方法，但调用结果<strong>完全不同</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeNewVsOverride" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputNewVsOverride" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">virtual + override</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">new 隐藏</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">绑定时机</td>
                <td class="px-4 py-2 border border-slate-200">运行时按对象实际类型分派</td>
                <td class="px-4 py-2 border border-slate-200">编译时按变量声明类型决定</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">父类引用调用</td>
                <td class="px-4 py-2 border border-slate-200">执行子类实现</td>
                <td class="px-4 py-2 border border-slate-200">执行父类实现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">子类引用调用</td>
                <td class="px-4 py-2 border border-slate-200">执行子类实现</td>
                <td class="px-4 py-2 border border-slate-200">执行子类实现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">是否形成多态</td>
                <td class="px-4 py-2 border border-slate-200">✅ 是</td>
                <td class="px-4 py-2 border border-slate-200">❌ 否</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">编译器提示</td>
                <td class="px-4 py-2 border border-slate-200">父类需 virtual，否则 CS0506</td>
                <td class="px-4 py-2 border border-slate-200">省略 new 会有警告 CS0108</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">适用场景</td>
                <td class="px-4 py-2 border border-slate-200">设计扩展点，子类改变行为</td>
                <td class="px-4 py-2 border border-slate-200">极少；一般是版本演进中意外同名，应改方法名</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            在游戏战斗系统里，如果 <code>Attack</code> 被 <code>new</code> 隐藏，然后把所有角色放进实体列表统一更新，
            你会震惊地发现特种兵打出的全是“普通攻击”。记住口诀：<strong>要改变行为用 override，不要用 new</strong>。
            如果编译器报 CS0108 警告，先停下来确认意图，不要随手加个 <code>new</code> 消警告。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TypeScript 4.3 也引入了 <code>override</code> 关键字，但它只是<strong>编译期检查</strong>（帮你确认父类确实有这个方法），不改变 JS 运行时行为；
            JS 原型链上子类同名方法本来就会覆盖父类，且通过实例调用总是走子类。
            C# 则把“覆盖”拆成了两种显式机制：<code>override</code>（多态）和 <code>new</code>（静态隐藏）。
          </p>
        </aside>
      </section>

      <!-- 6. is / as 类型检查 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          is / as 类型检查与安全转型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          多态让我们用父类类型统一处理子类对象，但有时确实需要知道对象“具体是什么”，或把它转回子类类型调用子类特有成员。
          C# 提供三种方式，安全性递增：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">失败时行为</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj is Type</code></td>
                <td class="px-4 py-2 border border-slate-200">返回 <code>false</code>，不抛异常</td>
                <td class="px-4 py-2 border border-slate-200">只判断不转换，常配合模式匹配使用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj is Type t</code></td>
                <td class="px-4 py-2 border border-slate-200">返回 <code>false</code>，<code>t</code> 不生效</td>
                <td class="px-4 py-2 border border-slate-200"><strong>模式匹配</strong>：判断成功并同时声明变量 <code>t</code>，最推荐</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj as Type</code></td>
                <td class="px-4 py-2 border border-slate-200">返回 <code>null</code>，不抛异常</td>
                <td class="px-4 py-2 border border-slate-200">失败后必须判空；不能用于不可空值类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(Type)obj</code></td>
                <td class="px-4 py-2 border border-slate-200">抛 <code>InvalidCastException</code></td>
                <td class="px-4 py-2 border border-slate-200">强制转型，类型不匹配直接炸，谨慎使用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeIsAsEntities" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputIsAsEntities" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          例子中 <code>is Goblin goblin</code> 先判断类型，成功后才把变量 <code>goblin</code> 绑定为 <code>Goblin</code> 类型（模式匹配，C# 7+）；
          <code>entity as Player</code> 失败会返回 <code>null</code>，必须用 <code>is not null</code> 判断后再访问成员。
          另外还要知道 <code>GetType()</code> 与 <code>is</code> 的区别：<code>entity.GetType() == typeof(Entity)</code> 检查的是<strong>精确类型</strong>，
          而 <code>is</code> 会考虑继承关系。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            两个常见坑：<br/>
            1) <code>as</code> 转换失败返回 <code>null</code>，如果你直接 <code>var p = entity as Player; p.Hp = 0;</code> 会抛 <code>NullReferenceException</code>，务必判空。<br/>
            2) <code>as</code> 只能用于引用类型或可空值类型；写 <code>obj as int</code> 编译报错，应使用 <code>obj is int n</code> 或 <code>obj as int?</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            频繁写一堆 <code>is Type</code> 做分支，往往说明多态设计还有改进空间：能在基类定义虚方法统一处理的，就不要在调用方按子类类型判断。
            <code>is</code>/<code>as</code> 更适合处理少量真正的“特例补充逻辑”。
          </p>
        </aside>
      </section>

      <!-- 7. 实战：游戏实体与插件架构 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：游戏实体与插件架构
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          多态在实际工程里最典型的形态，是“<strong>基类/抽象类定义生命周期接口，调用方只遍历基类列表</strong>”。
          游戏引擎的主循环、后端服务的中间件/插件系统、支付渠道适配器，都是同一个套路：
          新增具体实现只需要新增一个子类，并注册到列表里。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePluginArchitecture" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPluginArchitecture" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 <code>MetricsPlugin</code> 重写 <code>Initialize</code> 时先调用了 <code>base.Initialize()</code>，保留父类默认日志，再追加自己的采集逻辑；
          而 <code>LogPlugin</code> 没有重写 <code>Initialize</code> 和 <code>Dispose</code>，直接复用父类默认实现。
          <code>Execute</code> 是抽象成员，两个插件都必须提供实现——这就是“可选扩展 + 强制契约”的组合。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">基类/抽象类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">多态带来的好处</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">游戏实体</td>
                <td class="px-4 py-2 border border-slate-200"><code>Entity</code> + <code>abstract void Update()</code></td>
                <td class="px-4 py-2 border border-slate-200">主循环遍历实体列表，不必写一堆类型判断</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">技能系统</td>
                <td class="px-4 py-2 border border-slate-200"><code>Skill</code> 模板流程 + <code>abstract Execute</code></td>
                <td class="px-4 py-2 border border-slate-200">施法前后公共逻辑统一，效果由子类决定</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">插件/钩子系统</td>
                <td class="px-4 py-2 border border-slate-200"><code>Plugin</code> 生命周期方法</td>
                <td class="px-4 py-2 border border-slate-200">宿主只认基类，插件可插拔、可选重写钩子</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">支付/存储适配器</td>
                <td class="px-4 py-2 border border-slate-200"><code>PaymentProvider</code> 抽象类</td>
                <td class="px-4 py-2 border border-slate-200">业务层调用 <code>Pay()</code>，渠道差异封装在子类</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这个插件列表在 Go 里通常写成 <code>type Plugin interface { Initialize() error; Execute(payload string) error }</code>，
            宿主 <code>for _, p := range plugins { p.Execute(payload) }</code> 同样依赖接口动态分派。
            Go 的中间件链（<code>func(http.Handler) http.Handler</code>）也是“统一契约 + 可组合实现”。
            区别是 C# 的抽象基类可以直接提供默认 <code>Initialize</code>/<code>Dispose</code> 和共享字段，更适合带状态的插件生命周期。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            设计多态扩展点时遵循三条：<br/>
            1) 调用方只依赖基类/抽象类，不要向下强制转换；<br/>
            2) 必须实现的用 <code>abstract</code>，有合理默认实现的用 <code>virtual</code>；<br/>
            3) 基类只开放真正需要被扩展的成员，并写清每个虚方法的契约（何时可以调用 <code>base</code>、需要保留哪些不变量）。
          </p>
        </aside>
      </section>

      <!-- 8. 常见错误与最佳实践 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与最佳实践
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：用 new 隐藏却期望多态</strong><br/>
            子类方法写了 <code>new</code>，通过父类引用调用时仍然走父类实现。要改变行为必须用 <code>virtual</code> + <code>override</code>。
            编译器给出 CS0108 警告时不要盲目加 <code>new</code> 压掉。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：构造函数中调用可重写方法</strong><br/>
            父类构造期间子类字段尚未初始化，虚方法却已分派到子类版本，极易读到 <code>null</code> 或 <code>0</code>。
            解决办法：把初始化逻辑改为显式方法，或通过构造参数传递所需数据。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：重写时忘记调用 base，意外丢弃父类逻辑</strong><br/>
            例如 <code>MetricsPlugin.Initialize</code> 如果不写 <code>base.Initialize()</code>，父类的默认初始化就不会执行。
            如果父类逻辑是必须保留的，可以在基类里把它拆成“模板方法 + 钩子”，或用注释/文档约定清楚。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：as 之后不判空，或滥用强制转型</strong><br/>
            <code>var p = e as Player;</code> 后直接访问 <code>p.Hp</code> 可能触发 <code>NullReferenceException</code>；
            而 <code>(Player)e</code> 类型不匹配会抛 <code>InvalidCastException</code>。优先使用 <code>if (e is Player p)</code> 模式匹配。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：把不该开放的方法标成 virtual，或让子类随意破坏契约</strong><br/>
            虚方法是一份“子类可以改变行为”的公开承诺。无脑给所有方法加 <code>virtual</code> 会让基类行为难以推理。
            只对确实需要扩展的成员开放，并在基类文档/注释中说明调用时机与约束。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            默认把方法写成非虚（不可重写）；识别出扩展点后再改 <code>virtual</code>；必须由子类实现的契约用 <code>abstract</code>。
            在重写中只在确实需要父类行为时调用 <code>base</code>，并考虑用 <code>sealed override</code> 阻止进一步重写，把多态链封在清晰的边界上。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            虚方法调用相比普通方法有极小的间接寻址开销。在绝大多数业务与工具代码中可以忽略；
            只有在性能极敏感的引擎内循环里，才需要考虑用 <code>sealed</code>、泛型约束或值类型优化。不要为了微优化提前牺牲可读性。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键字/写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">virtual</code></td>
                <td class="px-4 py-2 border border-slate-200">开放可重写成员（带默认实现）</td>
                <td class="px-4 py-2 border border-slate-200">按运行时类型分派；不能用在 static/private/构造</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">override</code></td>
                <td class="px-4 py-2 border border-slate-200">重写父类虚成员/抽象成员</td>
                <td class="px-4 py-2 border border-slate-200">签名必须完全一致；可继续被更下层重写</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">abstract</code></td>
                <td class="px-4 py-2 border border-slate-200">抽象类/抽象成员，强制子类实现</td>
                <td class="px-4 py-2 border border-slate-200">抽象类不能实例化；可包含构造器和已实现成员</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base.Member()</code></td>
                <td class="px-4 py-2 border border-slate-200">调用父类原始实现</td>
                <td class="px-4 py-2 border border-slate-200">不会自动调用；只能指向直接父类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sealed override</code></td>
                <td class="px-4 py-2 border border-slate-200">重写并禁止更下层继续重写</td>
                <td class="px-4 py-2 border border-slate-200">只能与 override 配合使用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code></td>
                <td class="px-4 py-2 border border-slate-200">隐藏父类同名成员</td>
                <td class="px-4 py-2 border border-slate-200">静态绑定，不是多态；省略会警告 CS0108</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is / is Type t</code></td>
                <td class="px-4 py-2 border border-slate-200">类型判断；模式匹配同时完成转换</td>
                <td class="px-4 py-2 border border-slate-200">失败返回 false，不抛异常</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">as</code></td>
                <td class="px-4 py-2 border border-slate-200">尝试转换，失败返回 null</td>
                <td class="px-4 py-2 border border-slate-200">必须判空；不能用于不可空值类型</td>
              </tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>编译时类型决定“能调用什么”，运行时类型 + <code>virtual</code>/<code>override</code> 决定“实际执行什么”。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>override</code> 是多态，<code>new</code> 是隐藏；两者不要混用。要改行为就 <code>override</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>abstract</code> 表达必须实现的契约，<code>virtual</code> 表达可选扩展点，<code>sealed override</code> 表达终点。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>多态让调用方只依赖基类，是游戏实体主循环、技能系统和插件架构的共同基石。</span>
          </li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            整页知识对应到前端就是：JS 原型链的“方法覆盖” ≈ <code>override</code>；TS 的 <code>abstract class</code> ≈ C# 抽象类；
            <code>instanceof</code> ≈ <code>is</code>；而 C# 额外多了 <code>virtual</code> 显式开关和 <code>new</code> 静态隐藏，这是它和 JS 最大的差异。
            下一节会把抽象类和接口放在一起比较，帮你决定什么时候用哪个。
          </p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between items-center text-sm">
      <Link :route="'csharp-2-5-inheritance'" text="← 上一节：继承与 base 关键字" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-2-7-interfaces'" text="下一节：接口与抽象类 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "编译时类型 vs 运行时类型" },
  { id: "sec-2", name: "virtual 与 override" },
  { id: "sec-3", name: "抽象成员 abstract" },
  { id: "sec-4", name: "base 与 sealed override" },
  { id: "sec-5", name: "new 隐藏 vs override" },
  { id: "sec-6", name: "is / as 类型检查" },
  { id: "sec-7", name: "实战：实体与插件架构" },
  { id: "sec-8", name: "常见错误与最佳实践" },
  { id: "sec-9", name: "小结" },
]

const codeTypeSnippet = `using System;

Animal animal = new Dog("旺财");   // 编译时类型 Animal，运行时类型 Dog
Console.WriteLine($"编译时类型：Animal");
Console.WriteLine($"运行时类型：{animal.GetType().Name}");
animal.Speak();                    // 若 Speak 是 virtual，这里执行 Dog.Speak()

class Animal
{
    public string Name { get; }
    public Animal(string name) => Name = name;
    public virtual void Speak() => Console.WriteLine($"{Name}：发出动物叫声");
}

class Dog : Animal
{
    public Dog(string name) : base(name) { }
    public override void Speak() => Console.WriteLine($"{Name}：汪汪汪！");
}`

const codeVirtualBasics = `using System;

var units = new Unit[]
{
    new Soldier("步兵"),
    new Archer("弓箭手"),
    new Mage("法师"),
};

foreach (var unit in units)
{
    unit.Attack();   // 同一个调用，运行时决定执行谁的实现
}

class Unit
{
    public string Name { get; }
    public Unit(string name) => Name = name;

    // 虚方法：子类可以重写，也可以沿用默认实现
    public virtual void Attack() =>
        Console.WriteLine($"{Name} 发起普通攻击");
}

class Soldier : Unit
{
    public Soldier(string name) : base(name) { }
    public override void Attack() =>
        Console.WriteLine($"{Name} 挥剑斩击！");
}

class Archer : Unit
{
    public Archer(string name) : base(name) { }
    public override void Attack() =>
        Console.WriteLine($"{Name} 射出箭矢！");
}

class Mage : Unit
{
    public Mage(string name) : base(name) { }
    public override void Attack() =>
        Console.WriteLine($"{Name} 释放火球！");
}`

const outputVirtualBasics = `步兵 挥剑斩击！
弓箭手 射出箭矢！
法师 释放火球！`

const codeAbstractSkill = `using System;

var hero = new Character("亚瑟", 100);
hero.TakeDamage(20);   // HP 变成 80

Skill[] skills = { new Fireball(60), new Heal(35) };
foreach (var skill in skills)
{
    skill.Cast(hero);  // 模板方法：统一流程 + 子类实现细节
}

class Character
{
    public string Name { get; }
    public int Hp { get; private set; }

    public Character(string name, int hp)
    {
        Name = name;
        Hp = hp;
    }

    public void TakeDamage(int amount) => Hp = Math.Max(0, Hp - amount);
    public void Heal(int amount) => Hp = Math.Min(100, Hp + amount);

    public override string ToString() => $"{Name}(HP={Hp})";
}

// 抽象类：不能 new，只能被继承
abstract class Skill
{
    public abstract string Name { get; }
    protected abstract void Execute(Character target);

    // 模板方法：固定流程，把变化步骤委托给子类
    public void Cast(Character target)
    {
        Console.WriteLine($"--- 施放【{Name}】 ---");
        Execute(target);
        Console.WriteLine($"目标状态：{target}");
    }
}

class Fireball : Skill
{
    private readonly int _damage;

    public Fireball(int damage) => _damage = damage;

    public override string Name => "火球术";

    protected override void Execute(Character target)
    {
        Console.WriteLine($"{target.Name} 受到 {_damage} 点火焰伤害");
        target.TakeDamage(_damage);
    }
}

class Heal : Skill
{
    private readonly int _amount;

    public Heal(int amount) => _amount = amount;

    public override string Name => "治疗术";

    protected override void Execute(Character target)
    {
        Console.WriteLine($"{target.Name} 恢复 {_amount} 点生命");
        target.Heal(_amount);
    }
}`

const outputAbstractSkill = `--- 施放【火球术】 ---
亚瑟 受到 60 点火焰伤害
目标状态：亚瑟(HP=20)
--- 施放【治疗术】 ---
亚瑟 恢复 35 点生命
目标状态：亚瑟(HP=55)`

const codeSealedOverride = `using System;

Boss boss = new Boss();
Unit unit = boss;
unit.Die();

class Unit
{
    public virtual void Die() =>
        Console.WriteLine("单位倒下");
}

class Boss : Unit
{
    // sealed override：完成重写，并禁止更下层再重写
    public sealed override void Die() =>
        Console.WriteLine("Boss 倒下，触发剧情演出");
}

// 下面这行会导致编译错误 CS0239：
// class SuperBoss : Boss
// {
//     public override void Die() { }
// }`

const codeNewVsOverride = `using System;

Unit baseRef = new ShadowKnight("暗影骑士");
Console.WriteLine("--- 通过父类引用调用 ---");
baseRef.Attack();   // override：运行时分派到子类
baseRef.Sneak();    // new 隐藏：按编译时类型 Unit 调用父类版本

Console.WriteLine("--- 通过子类引用调用 ---");
var derivedRef = new ShadowKnight("暗影骑士");
derivedRef.Attack();
derivedRef.Sneak();

class Unit
{
    public string Name { get; }
    public Unit(string name) => Name = name;

    public virtual void Attack() => Console.WriteLine($"{Name}：普通攻击");
    public virtual void Sneak() => Console.WriteLine($"{Name}：潜行");
}

class ShadowKnight : Unit
{
    public ShadowKnight(string name) : base(name) { }

    public override void Attack() =>
        Console.WriteLine($"{Name}：暗影斩击！");

    // 隐藏父类成员：不是多态
    public new void Sneak() =>
        Console.WriteLine($"{Name}：遁入阴影（子类隐藏方法）");
}`

const outputNewVsOverride = `--- 通过父类引用调用 ---
暗影骑士：暗影斩击！
暗影骑士：潜行
--- 通过子类引用调用 ---
暗影骑士：暗影斩击！
暗影骑士：遁入阴影（子类隐藏方法）`

const codeIsAsEntities = `using System;
using System.Collections.Generic;

var entities = new List<Entity>
{
    new Player("亚瑟", 120),
    new Goblin("哥布林", 0),
    new TreasureChest("华丽宝箱", 50),
};

foreach (var entity in entities)
{
    entity.Update();   // 多态调用

    // 模式匹配：判断成功的同时拿到强类型变量
    if (entity is Goblin goblin && goblin.Hp <= 0)
        Console.WriteLine($"  → {goblin.Name} 已倒下，经验 +{goblin.ExpReward}");

    if (entity is TreasureChest chest)
        Console.WriteLine($"  → 开启宝箱，获得 {chest.Gold} 金币");

    // as 安全转型：失败返回 null
    var player = entity as Player;
    if (player is not null)
        Console.WriteLine($"  → 玩家当前 HP：{player.Hp}");
}

abstract class Entity
{
    public string Name { get; }
    protected Entity(string name) => Name = name;

    public abstract void Update();
}

class Player : Entity
{
    public int Hp { get; private set; }
    public Player(string name, int hp) : base(name) => Hp = hp;
    public override void Update() =>
        Console.WriteLine($"[玩家] {Name} 站立不动，HP={Hp}");
}

class Goblin : Entity
{
    public int Hp { get; }
    public int ExpReward => 25;
    public Goblin(string name, int hp) : base(name) => Hp = hp;
    public override void Update() =>
        Console.WriteLine($"[敌人] {Name} 巡逻中，HP={Hp}");
}

class TreasureChest : Entity
{
    public int Gold { get; }
    public TreasureChest(string name, int gold) : base(name) => Gold = gold;
    public override void Update() =>
        Console.WriteLine($"[场景物] {Name} 发光闪烁");
}`

const outputIsAsEntities = `[玩家] 亚瑟 站立不动，HP=120
  → 玩家当前 HP：120
[敌人] 哥布林 巡逻中，HP=0
  → 哥布林 已倒下，经验 +25
[场景物] 华丽宝箱 发光闪烁
  → 开启宝箱，获得 50 金币`

const codePluginArchitecture = `using System;
using System.Collections.Generic;

var plugins = new List<Plugin>
{
    new LogPlugin(),
    new MetricsPlugin("http-requests"),
};

foreach (var plugin in plugins)
{
    plugin.Initialize();
    plugin.Execute("GET /api/users");
    plugin.Dispose();
    Console.WriteLine();
}

abstract class Plugin
{
    public abstract string Name { get; }

    // 可选重写：默认实现
    public virtual void Initialize() =>
        Console.WriteLine($"[{Name}] 默认初始化完成");

    // 必须实现：强制契约
    public abstract void Execute(string payload);

    public virtual void Dispose() =>
        Console.WriteLine($"[{Name}] 已释放");
}

class LogPlugin : Plugin
{
    public override string Name => "日志插件";

    public override void Execute(string payload) =>
        Console.WriteLine($"[日志插件] 记录：{payload}");
}

class MetricsPlugin : Plugin
{
    public MetricsPlugin(string scope) => Scope = scope;

    public string Scope { get; }
    public override string Name => "指标插件";

    public override void Initialize()
    {
        base.Initialize();   // 保留父类默认逻辑
        Console.WriteLine($"[指标插件] 开始采集：{Scope}");
    }

    public override void Execute(string payload) =>
        Console.WriteLine($"[指标插件] 统计 {Scope} 耗时：{payload}");
}`

const outputPluginArchitecture = `[日志插件] 默认初始化完成
[日志插件] 记录：GET /api/users
[日志插件] 已释放

[指标插件] 默认初始化完成
[指标插件] 开始采集：http-requests
[指标插件] 统计 http-requests 耗时：GET /api/users
[指标插件] 已释放`
</script>

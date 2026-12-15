<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧬 继承与 base 关键字</h1>
          <p class="text-sm text-slate-500 mt-1">
            用 is-a 关系复用代码：单继承语法、构造顺序、base 调用、protected、sealed、成员隐藏 new 与组合优先
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段2 · 第5节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要继承 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要继承：is-a 关系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          继承（Inheritance）让一个类（<strong>子类 / 派生类</strong>）复用另一个类（<strong>父类 / 基类</strong>）的成员，
          并在此基础上扩展或修改行为。判断该不该用继承，只需要回答一个问题：
          <strong>“子类是不是一种父类？”（is-a）</strong>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>is-a</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Warrior</code> 是一种 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Character</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Boss</code> 是一种 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enemy</code> —— 适合继承。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>has-a</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Warrior</code> 拥有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Weapon</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Hero</code> 拥有一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Shield</code> —— 适合<strong>组合</strong>（把对象作为字段持有），不要硬套继承。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>单继承</strong>：C# 的类只能有一个直接父类（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class Dog : Animal</code>），但一个类可以实现多个接口（第 7 节细讲）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>终极基类 object</strong>：所有类型最终都隐式继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Object</code>（关键字别名 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code>），天生拥有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Equals()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetHashCode()</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetType()</code>。</span>
          </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            继承很像生物分类：动物 → 哺乳动物 → 猫。猫自动具备“动物”的呼吸、进食能力，再补充“猫”的特有行为。
            C# 的单继承意味着每只猫只有一个直接上级分类；但“会游泳”这种额外能力更适合用接口（能力标签）描述，而不是再造一套分类。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 语言<strong>没有类继承</strong>。它用 struct 嵌入（embedding）把字段和方法“提升”到外层结构体，本质是<strong>组合</strong>而不是 is-a；
            接口则是隐式实现。而 C# 的 <code>:</code> 是真正的继承层级，还带有虚方法表和动态分发（下一节）。在 Go 后端里你写的是小接口 + 组合，在 C# 里要时刻分清“继承表达 is-a、组合表达 has-a”。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>object</code> 是所有类的根。写 <code>class Foo : object</code> 完全多余；而 <code>Console.WriteLine(obj)</code> 之所以能打印任意对象，
            是因为它在需要时自动调用 <code>obj.ToString()</code>。你可以用 <code>override string ToString()</code> 定制输出（第 6 节实战会用到）。
          </p>
        </aside>
      </section>

      <!-- 2. 继承语法与构造顺序 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          继承语法与构造顺序
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 用冒号 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">:</code> 表示继承：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class 子类 : 父类</code>。
          子类自动拥有父类的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code> 和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected</code> 成员，
          <strong>private</strong> 成员无法直接访问。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最关键的规则是<strong>构造顺序</strong>：创建子类对象时，父类构造函数一定先于子类构造函数体执行。
          可以把它理解为“先盖地基，再盖二楼”。
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>为对象分配内存，所有字段先置为默认值（0 / null / false）。</li>
          <li>从最顶层基类开始：执行它的字段初始化器，再执行它的构造函数体。</li>
          <li>逐层向下，直到直接父类构造函数执行完毕。</li>
          <li>最后执行子类构造函数体，此时父类的字段和属性都已经就绪。</li>
          <li>构造函数返回，得到子类类型的对象引用。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeInheritanceBasics" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputInheritanceBasics" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意输出顺序：先打印 <code>[1] Character 构造</code>，再打印 <code>[2] Warrior 构造</code>。
          如果父类只定义了带参数的构造函数，子类没有显式写 <code>: base(...)</code>，编译器就会报错（找不到无参构造函数）。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            对应 JavaScript / TypeScript 的 <code>class Warrior extends Character</code> + <code>super(name, health)</code>。
            JS 里在调用 <code>super()</code> 之前不能访问 <code>this</code>，C# 里则是在子类构造函数体开始前父类构造已自动完成。
            另一个重要区别：JS 的类方法天然可以被重写；C# 默认<strong>不允许</strong>重写父类方法——必须显式标 <code>virtual</code>（下一节）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            父类构造执行时子类还没完成初始化。因此不要在父类构造函数里调用“打算被子类重写的方法”或依赖子类字段——那时子类字段还是默认值。
            例子：父类构造函数里调用 <code>Describe()</code>，子类重写的 <code>Describe()</code> 读取了子类字段，结果拿到 <code>0</code> 或 <code>null</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            子类构造函数默认隐式调用父类的<strong>无参构造函数</strong> <code>base()</code>。如果父类只写了 <code>Character(string name)</code> 而没有无参版本，
            子类必须显式写 <code>: base(name)</code>，否则编译报错 CS7036（没有为所需形参提供实参）。
          </p>
        </aside>
      </section>

      <!-- 3. base 关键字 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          base 关键字：调用父类构造与成员
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base</code>
          是对<strong>直接父类</strong>的引用，只有两种用法：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: base(args)</code></td>
                <td class="px-4 py-2 border border-slate-200">构造函数初始化器中，把参数传给父类构造函数</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public Warrior(...) : base(name, hp)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base.Member</code></td>
                <td class="px-4 py-2 border border-slate-200">在子类方法/属性中调用父类的成员（方法、属性、索引器）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base.PrintBasic();</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base(...)</code> 长得像的还有
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this(...)</code>：它用于<strong>同一个类内部</strong>的构造函数重载链，
          把工作委托给另一个构造函数：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeBaseAndThis" title="Character.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上面代码里，<code>Character(string name)</code> 用 <code>: this(name, 100)</code> 复用带两个参数的构造函数；
          创建 <code>new Character("亚瑟")</code> 时只会执行一次真正的初始化逻辑，不会重复赋值。
          <code>this(...)</code> 和 <code>base(...)</code> 不能同时出现在同一个构造函数初始化器里。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>base</code> 只能指向<strong>直接父类</strong>，不能直接写 <code>base.base</code> 或跳过中间层去调“爷爷类”的方法。
            想跨层调用，中间层应该提供一个 <code>public</code> / <code>protected</code> 的桥接方法。
            另外 <code>base</code> 是实例关键字，不能出现在 <code>static</code> 方法里。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code>base(...)</code> 对应 TS/JS 的 <code>super(...)</code>；<code>base.Member()</code> 对应 <code>super.member()</code>；
            C# 的构造函数重载链 <code>: this(...)</code> 则像把初始化逻辑拆成一个“真正的 init 函数”，其他重载都委托给它——JS 里常常用默认参数达到同样效果。
          </p>
        </aside>
      </section>

      <!-- 4. protected 与访问控制 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          protected 与继承中的访问控制
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          继承引入了新的访问级别 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected</code>：
          成员既可以被<strong>派生类</strong>访问，也可以被同一个类内部访问，但不对外公开。下表把常见修饰符放在一起对比：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修饰符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">本类内部</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">子类内部</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">同程序集非子类</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">外部调用方</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">private</code></td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">❌</td>
                <td class="px-4 py-2 border border-slate-200">❌</td>
                <td class="px-4 py-2 border border-slate-200">❌</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected</code></td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">❌</td>
                <td class="px-4 py-2 border border-slate-200">❌</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">internal</code></td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">❌（跨程序集时）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected internal</code></td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">仅子类可（跨程序集）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code></td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
                <td class="px-4 py-2 border border-slate-200">✅</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeProtectedDemo" title="protected-demo.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>protected</code> 的设计意图是“留给子类扩展的内部状态/工具方法”，例如生命值、护甲、扣血逻辑。
          如果外部调用方也需要使用，就另外提供一个 <code>public</code> 方法（如 <code>TakeHit(int)</code>）作为受控入口。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <code>private</code> 成员不会被子类继承可见。很多新手在父类里把字段标成 <code>private</code>，然后在子类里直接写 <code>_health</code>，
            结果编译报错 CS0122（不可访问，因为它具有一定的保护级别）。此时应改用 <code>protected</code>，或通过父类的 <code>public</code>/<code>protected</code> 属性访问。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 用包级别的首字母大小写控制可见性（大写导出、小写包内私有），没有 <code>protected</code> 这种“对某个继承层级可见”的概念。
            所以 Go 后端更依赖接口把小范围能力暴露出去；C# 则用 <code>protected</code> 在继承链内部共享实现细节。跨项目/跨模块时，C# 里 <code>internal</code> 更接近 Go 的“包内可见”。
          </p>
        </aside>
      </section>

      <!-- 5. sealed 与成员隐藏 new -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          sealed 与成员隐藏 new
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>sealed（密封）</strong>用在类上表示“不允许再被继承”。它可以防止层级被继续扩展，也明确表达“这是最终实现”。
          <code>sealed</code> 类本身依然可以实例化、可以有 <code>public</code> 成员，只是不能有子类。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>new 成员隐藏</strong>：子类里定义了与父类<strong>同名同签名</strong>的成员时，如果加上 <code>new</code> 修饰符，
          表示“我知道这会隐藏父类成员，是有意为之”。注意：隐藏的解析结果取决于变量的<strong>编译时类型</strong>，
          而不是运行时类型——这和下一节的 <code>override</code> 完全不同。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSealedAndNew" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSealedAndNew" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出里最关键的是这两行对比：
          <code>bossAsEnemy.Tag</code> 打印的是 <code>Enemy</code>，而 <code>boss.Tag</code> 打印的是 <code>Boss</code>；
          同理 <code>bossAsEnemy.Roar()</code> 调的是父类版本。这就是“成员按引用类型静态绑定”的表现。
          如果希望同一个调用根据对象真实类型走不同逻辑，就需要下一节的 <code>virtual</code> / <code>override</code>。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            用 <code>new</code> 隐藏父类成员<strong>不是多态</strong>。如果你的代码里把子类对象赋给父类变量（比如放进数组或参数传递），
            调用被隐藏的方法时执行的仍然是父类版本，极易造成“明明重写了却不生效”的迷惑。
            省略 <code>new</code> 关键字时编译器会给出 CS0108 警告，不要直接忽略——先问自己是要“隐藏”还是“重写”。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            .NET 基础类库里不少类型是 <code>sealed</code> 的，例如 <code>string</code>。当你确定某个业务类就是继承树的叶子（例如 <code>Boss</code>、<code>EliteGuard</code>），
            标上 <code>sealed</code> 可以让设计意图一目了然，也方便编译器/JIT 做优化。
          </p>
        </aside>
      </section>

      <!-- 6. 实战：游戏实体继承链 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战：游戏实体继承链
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用一条三层继承链 <code>Entity → Character → Warrior / Mage</code> 串起本节全部知识点：
          单继承语法、<code>: base(...)</code> 构造链、<code>base.Method()</code> 复用、三层构造顺序，以及 <code>is</code> 判断 is-a 关系。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeGameEntities" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputGameEntities" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察终端输出：先完整打印基类 <code>Entity</code> 构造、再 <code>Character</code>、最后 <code>Warrior</code>；
          创建第二个对象 <code>mage</code> 时同样从上到下走一遍。
          <code>base.PrintBasic()</code> 让子类无需重复打印基础信息，只补充自己的职业特性。
          <code>Warrior is Entity</code> 为 <code>True</code>，因为继承具有传递性：子类也是祖先类型的一种。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这就像前端项目里的 <code>BaseComponent → CharacterComponent → WarriorComponent</code>：公共字段和生命周期放在基类，具体角色只写差异。
            不过前端更常见的是“钩子函数 + 组合”（如 Vue 的 composables），因为组件继承往往会让层级越来越复杂。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            继承链不是越长越好。把 <code>Id</code>、<code>Name</code> 这种所有实体都有的东西放在 <code>Entity</code>，把“角色”共有的生命值放在 <code>Character</code>，
            职业差异放在叶子类——这样的分层清晰且职责单一。通常继承层级控制在 2~3 层比较健康。
          </p>
        </aside>
      </section>

      <!-- 7. 组合优于继承 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          组合优于继承
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          继承是强耦合：父类的任何改动都会影响所有子类，而且类型在编译期就固定下来。
          如果目的只是“复用能力”而不是表达 is-a，应该用<strong>组合</strong>（has-a）：把对象作为字段持有，在需要时调用它的方法，
          还可以在运行时自由替换。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeComposition" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputComposition" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">继承（is-a）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组合（has-a）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">语义</td>
                <td class="px-4 py-2 border border-slate-200">子类是一种父类</td>
                <td class="px-4 py-2 border border-slate-200">对象拥有另一个对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">耦合度</td>
                <td class="px-4 py-2 border border-slate-200">高：父类改动波及子类</td>
                <td class="px-4 py-2 border border-slate-200">低：只依赖被持有对象的公开接口</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">运行时可替换</td>
                <td class="px-4 py-2 border border-slate-200">否，对象类型创建后固定</td>
                <td class="px-4 py-2 border border-slate-200">可以，换一个 Weapon 实现即可</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">稳定的层级：Character → Warrior</td>
                <td class="px-4 py-2 border border-slate-200">能力拼装：装备、策略、插件、日志器</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            默认优先考虑组合；只有当“子类确实是一种父类”且共享行为稳定时，才使用继承。需要把“能力”做成可替换模块（武器、技能、AI 行为、存储策略）时，
            用组合 + 接口，而不是给每个组合都建一个子类（否则会出现 <code>FireWarriorWithShield</code> 这种类爆炸）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这就是 Vue 从 <code>mixins</code> 转向组合式 API（composables）的原因：继承/mixin 让逻辑来源难以追踪，而 <code>useXxx()</code> 组合可以明确看到依赖、按需复用。
            React 也从 class 继承转向 Hooks 组合。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 struct 嵌入正是组合：<code>type Hero struct { weapon Weapon }</code> 或匿名嵌入 <code>type Hero struct { Weapon }</code>，
            方法被“提升”后可以像自己的方法一样调用。Go 标准库 <code>io.Reader</code> / <code>io.Writer</code> + 小接口组合的哲学，
            和这里“优先组合、按需抽象”的思路一脉相承。
          </p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误清单
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：父类没有无参构造，子类也没写 base(...)</strong><br/>
            编译器会尝试隐式调用 <code>base()</code>，找不到就报 CS7036。修复：在子类构造函数后写 <code>: base(name, hp)</code>，
            或者给父类补一个无参构造函数（如果那在业务上合理）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：用 new 隐藏冒充重写</strong><br/>
            父类 <code>virtual void Attack()</code> 的情况下，子类写了 <code>new void Attack()</code>，通过父类引用调用时仍执行父类版本。
            需要动态分发请用 <code>override</code>，不需要就换个方法名，避免隐藏。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：在父类构造函数里调用子类重写的方法</strong><br/>
            此时子类构造函数体还没执行，子类字段处于默认值（<code>0</code> / <code>null</code>），
            重写方法读到空数据甚至抛 <code>NullReferenceException</code>。初始化逻辑尽量放在子类构造完成后，或通过参数显式传入。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：继承层级过深 & 为复用个别方法而继承</strong><br/>
            出现 <code>Entity → Character → Player → PremiumPlayer → VIPPlayer</code> 时，改一次基类要回归整条链。
            如果只是“想复用两三个工具方法”，把方法抽成独立类（组合）或静态工具类，而不是拉进继承树。</p>
        </aside>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>子类不能访问父类 <code>private</code> 成员：改用 <code>protected</code>，或通过父类暴露的属性/方法。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>sealed</code> 类不能作为父类；尝试继承会直接编译失败（CS0509 / CS0701 相关错误）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>不要把 <code>object</code> 写进基类列表：所有类本来就隐式继承它。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            需要判断一个对象是不是某类时，用 <code>is</code>（如 <code>warrior is Character</code>）或 <code>is null</code> 模式匹配，比强制转换后捕获异常更清晰、更安全。
            下一节会详细拆解 <code>is</code>、<code>as</code> 和多态。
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class B : A</code></td>
                <td class="px-4 py-2 border border-slate-200">声明继承</td>
                <td class="px-4 py-2 border border-slate-200">C# 类只能单继承；表达 is-a 关系</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">: base(args)</code></td>
                <td class="px-4 py-2 border border-slate-200">调用父类构造函数</td>
                <td class="px-4 py-2 border border-slate-200">父类构造总是先执行；与 <code>: this(...)</code> 区分</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">base.Member()</code></td>
                <td class="px-4 py-2 border border-slate-200">调用父类成员</td>
                <td class="px-4 py-2 border border-slate-200">只能访问直接父类的可访问成员</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected</code></td>
                <td class="px-4 py-2 border border-slate-200">对子类可见的成员</td>
                <td class="px-4 py-2 border border-slate-200">对外部调用方不可见</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sealed</code></td>
                <td class="px-4 py-2 border border-slate-200">禁止该类被继承</td>
                <td class="px-4 py-2 border border-slate-200">仍可实例化，适合层级叶子类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code></td>
                <td class="px-4 py-2 border border-slate-200">隐藏父类同名成员</td>
                <td class="px-4 py-2 border border-slate-200">按编译时类型绑定，不是多态</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code></td>
                <td class="px-4 py-2 border border-slate-200">所有类型的根</td>
                <td class="px-4 py-2 border border-slate-200">自带 ToString / Equals / GetHashCode / GetType</td>
              </tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>继承解决的是<strong>复用 + 类型层级</strong>；组合解决的是<strong>能力拼装</strong>。拿不准时先问“是不是 is-a”。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>构造顺序永远是从基类到子类，所以父类构造阶段拿不到子类的初始化结果。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>本节出现的 <code>new</code> 隐藏只是语法层面的遮蔽；真正的“同一接口、不同实现”要靠下一节的 <code>virtual</code> / <code>override</code> 多态。</span>
          </li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            设计类层级时先画 is-a 关系，确认稳定后再建立继承；对叶子类标 <code>sealed</code>，对内部共享状态用 <code>protected</code>，
            对“能力”用组合。做到这几点，继承会成为清晰的地基，而不是难以维护的耦合网。
          </p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between items-center text-sm">
      <Link :route="'csharp-2-4-access-modifiers'" text="← 上一节：访问修饰符与封装" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-2-6-polymorphism'" text="下一节：多态、virtual 与 override →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要继承" },
  { id: "sec-2", name: "继承语法与构造顺序" },
  { id: "sec-3", name: "base 关键字" },
  { id: "sec-4", name: "protected 与访问控制" },
  { id: "sec-5", name: "sealed 与成员隐藏 new" },
  { id: "sec-6", name: "实战：游戏实体继承链" },
  { id: "sec-7", name: "组合优于继承" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

const codeInheritanceBasics = `using System;

var warrior = new Warrior("亚瑟", 120, 15);
warrior.Introduce();

class Character
{
    public string Name { get; }
    public int Health { get; protected set; }

    public Character(string name, int health)
    {
        Name = name;
        Health = health;
        Console.WriteLine($"[1] Character 构造：{Name}, HP={Health}");
    }

    public void PrintBasic()
    {
        Console.WriteLine($"我是 {Name}，生命值 {Health}");
    }
}

class Warrior : Character
{
    private readonly int _attackPower;

    public Warrior(string name, int health, int attackPower)
        : base(name, health)   // 显式调用父类带参构造
    {
        _attackPower = attackPower;
        Console.WriteLine($"[2] Warrior 构造：攻击力={_attackPower}");
    }

    public void Introduce()
    {
        base.PrintBasic();     // 复用父类的介绍逻辑
        Console.WriteLine($"我是一名战士，攻击力 {_attackPower}");
    }
}`

const outputInheritanceBasics = `[1] Character 构造：亚瑟, HP=120
[2] Warrior 构造：攻击力=15
我是 亚瑟，生命值 120
我是一名战士，攻击力 15`

const codeBaseAndThis = `class Character
{
    public string Name { get; }
    public int Health { get; }

    // 单参数构造：委托给双参数构造，默认生命值 100
    public Character(string name) : this(name, 100)
    {
    }

    public Character(string name, int health)
    {
        Name = name;
        Health = health;
    }
}

class Enemy : Character
{
    public int Armor { get; }

    public Enemy(string name, int armor)
        : base(name, 100)
    {
        Armor = armor;
    }
}

// 使用示例：
// var hero = new Character("亚瑟");          // 走 this(name, 100)
// var boss = new Enemy("深渊领主", 20);      // 走 base(name, 100)`

const codeProtectedDemo = `using System;

class Character
{
    protected int Health { get; set; } = 100;

    protected void TakeDamage(int amount)
    {
        Health -= amount;
    }
}

class Warrior : Character
{
    public void HitByTrap()
    {
        TakeDamage(10);                       // 子类内部可以调用 protected 方法
        Console.WriteLine($"陷阱造成伤害，剩余 HP={Health}");
    }
}

class Outsider
{
    public void TryAccess()
    {
        var c = new Character();
        // c.TakeDamage(10);                  // 编译错误 CS0122：protected 对外部不可见
        // Console.WriteLine(c.Health);       // 编译错误 CS0122
    }
}`

const codeSealedAndNew = `using System;

var enemyRef = new Enemy("骷髅兵");
var boss = new Boss("深渊领主", 500);
Enemy bossAsEnemy = boss;   // 同一个对象，用父类引用指向它

Console.WriteLine("--- 隐藏成员：结果取决于变量的编译时类型 ---");
Console.WriteLine($"bossAsEnemy.Tag = {bossAsEnemy.Tag}");
Console.WriteLine($"boss.Tag        = {boss.Tag}");
bossAsEnemy.Roar();
boss.Roar();

Console.WriteLine("--- 子类访问 protected 成员 ---");
boss.ShowStatus();

class Enemy
{
    public string Name { get; }
    protected int Armor { get; set; }

    public Enemy(string name, int armor = 0)
    {
        Name = name;
        Armor = armor;
    }

    public string Tag => "Enemy";

    public void Roar() => Console.WriteLine($"{Name}：敌人怒吼！");
}

class Boss : Enemy
{
    public int MaxHp { get; }

    public Boss(string name, int maxHp) : base(name, armor: 20)
    {
        MaxHp = maxHp;
    }

    // new 表示有意隐藏父类同名成员
    public new string Tag => "Boss";

    public new void Roar() =>
        Console.WriteLine($"{Name}：Boss 怒吼，震碎地面！");

    public void ShowStatus()
    {
        // protected 成员 Armor 在子类中可直接访问
        Console.WriteLine($"[{Tag}] {Name} HP={MaxHp} 护甲={Armor}");
    }
}

sealed class EliteGuard : Enemy
{
    public EliteGuard(string name) : base(name, armor: 10) { }
    // class SuperGuard : EliteGuard { }   // ❌ 编译错误：无法从 sealed 类继承
}`

const outputSealedAndNew = `--- 隐藏成员：结果取决于变量的编译时类型 ---
bossAsEnemy.Tag = Enemy
boss.Tag        = Boss
骷髅兵：敌人怒吼！
深渊领主：Boss 怒吼，震碎地面！
--- 子类访问 protected 成员 ---
[Boss] 深渊领主 HP=500 护甲=20`

const codeGameEntities = `using System;

var warrior = new Warrior("亚瑟", 120, 14);
var mage = new Mage("梅林", 80, 25);

Console.WriteLine("=== 初始化完成 ===");
warrior.Spawn();
mage.Spawn();
warrior.Describe();
mage.Describe();

Console.WriteLine($"Warrior is Entity: {warrior is Entity}");
Console.WriteLine($"Mage is Character: {mage is Character}");

class Entity
{
    private static int _nextId = 1;
    public int Id { get; }

    public Entity()
    {
        Id = _nextId++;
        Console.WriteLine($"[构造] Entity 基类初始化，分配 Id={Id}");
    }

    public void Spawn() => Console.WriteLine($"实体 #{Id} 进入场景");
}

class Character : Entity
{
    public string Name { get; }
    public int MaxHp { get; protected set; }

    public Character(string name, int maxHp)
    {
        Name = name;
        MaxHp = maxHp;
        Console.WriteLine($"[构造] Character 初始化：{Name} HP={MaxHp}");
    }

    public void PrintBasic() =>
        Console.WriteLine($"基础信息：{Name}，HP={MaxHp}");
}

class Warrior : Character
{
    public int AttackPower { get; }

    public Warrior(string name, int maxHp, int attackPower)
        : base(name, maxHp)
    {
        AttackPower = attackPower;
        Console.WriteLine($"[构造] Warrior 初始化：攻击力={AttackPower}");
    }

    public void Describe()
    {
        base.PrintBasic();
        Console.WriteLine($"  职业：战士，攻击力 {AttackPower}");
    }
}

class Mage : Character
{
    public int Mana { get; }

    public Mage(string name, int maxHp, int mana)
        : base(name, maxHp)
    {
        Mana = mana;
        Console.WriteLine($"[构造] Mage 初始化：法力={Mana}");
    }

    public void Describe()
    {
        base.PrintBasic();
        Console.WriteLine($"  职业：法师，法力 {Mana}");
    }
}`

const outputGameEntities = `[构造] Entity 基类初始化，分配 Id=1
[构造] Character 初始化：亚瑟 HP=120
[构造] Warrior 初始化：攻击力=14
[构造] Entity 基类初始化，分配 Id=2
[构造] Character 初始化：梅林 HP=80
[构造] Mage 初始化：法力=25
=== 初始化完成 ===
实体 #1 进入场景
实体 #2 进入场景
基础信息：亚瑟，HP=120
  职业：战士，攻击力 14
基础信息：梅林，HP=80
  职业：法师，法力 25
Warrior is Entity: True
Mage is Character: True`

const codeComposition = `using System;

// 组合：Hero 持有 Weapon 和 Shield，而不是继承它们
var hero = new Hero(new Weapon("长剑", 12), new Shield("圆盾", 5));
hero.Attack();
hero.Block();

// 运行时替换装备，行为立刻改变
hero.EquipWeapon(new Weapon("火焰法杖", 20));
hero.Attack();

class Weapon
{
    public string Name { get; }
    public int Damage { get; }

    public Weapon(string name, int damage)
    {
        Name = name;
        Damage = damage;
    }

    public void Strike() => Console.WriteLine($"挥舞{Name}，造成 {Damage} 点伤害");
}

class Shield
{
    public string Name { get; }
    public int BlockValue { get; }

    public Shield(string name, int blockValue)
    {
        Name = name;
        BlockValue = blockValue;
    }

    public void Guard() => Console.WriteLine($"举起{Name}，抵挡 {BlockValue} 点伤害");
}

class Hero
{
    public string Name { get; }
    private Weapon _weapon;
    private readonly Shield _shield;

    public Hero(Weapon weapon, Shield shield)
    {
        Name = "亚瑟";
        _weapon = weapon;
        _shield = shield;
    }

    public void EquipWeapon(Weapon weapon) => _weapon = weapon;

    public void Attack()
    {
        Console.Write($"{Name}：");
        _weapon.Strike();
    }

    public void Block()
    {
        Console.Write($"{Name}：");
        _shield.Guard();
    }
}`

const outputComposition = `亚瑟：挥舞长剑，造成 12 点伤害
亚瑟：举起圆盾，抵挡 5 点伤害
亚瑟：挥舞火焰法杖，造成 20 点伤害`
</script>

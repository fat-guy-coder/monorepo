<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">访问修饰符与封装</h1>
          <p class="text-sm text-slate-500 mt-1">六种可见性 + 最小权限原则：把类的实现藏好，只露出稳定的 API</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段2 · 第4节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- ========== 1. 六种访问修饰符 ========== -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          六种访问修饰符一览
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们反复用到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">private</code> 字段和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code> 属性，这一节把所有访问级别一次讲清。
          C# 有 <strong>6 种访问修饰符</strong>，它们控制“谁能看到这个类型或成员”：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修饰符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可见范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public</td><td class="px-4 py-2 border border-slate-200">任何程序集、任何代码</td><td class="px-4 py-2 border border-slate-200">对外 API、公共属性与业务方法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private</td><td class="px-4 py-2 border border-slate-200">仅当前类型内部（含嵌套类型）</td><td class="px-4 py-2 border border-slate-200">后备字段、内部辅助方法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected</td><td class="px-4 py-2 border border-slate-200">当前类型 + 派生类（可跨程序集）</td><td class="px-4 py-2 border border-slate-200">继承扩展点（虚方法、受保护的辅助方法）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">internal</td><td class="px-4 py-2 border border-slate-200">当前程序集内所有代码</td><td class="px-4 py-2 border border-slate-200">模块内部协作、不对外公开的实现类</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected internal</td><td class="px-4 py-2 border border-slate-200">并集：当前程序集 <strong>或</strong> 派生类</td><td class="px-4 py-2 border border-slate-200">程序集内部可自由访问、外部仅派生类可用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private protected</td><td class="px-4 py-2 border border-slate-200">交集：当前程序集中的派生类</td><td class="px-4 py-2 border border-slate-200">只允许“自家子类”访问的内部扩展点</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意最后两个最容易混淆：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected internal</code> 是 <strong>OR（并集）</strong>，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">private protected</code> 是 <strong>AND（交集）</strong>，绝不是同一个意思。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TypeScript 的 <code>public / private / protected</code> 只存在于编译期，编译成 JS 后会被擦除，运行时照样能读；
            JS 原生 <code>#field</code> 才是真正的硬私有。
            C# 的访问控制在<strong>编译期 + CLR 运行时元数据</strong>双重生效。
            <code>internal</code> 有点像“只在当前模块/包内可见”（接近 Java 的 package-private，或 Node 里不 export 的内部函数）；
            TypeScript 没有 <code>internal</code> 关键字，也没有 <code>protected internal</code> / <code>private protected</code> 对应的概念。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 只有两档：首字母大写 = 导出（≈ public），首字母小写 = 包内可见（≈ internal + private 的混合体），
            Go 没有按类型划分的 private，也没有 protected 和继承。
            Go 的 <code>internal/</code> 目录限制只有父目录树内的包能 import，是对“程序集内部”的另一种模拟。
            封装上，Go 习惯用私有字段 + 构造函数 <code>NewXxx()</code> + 方法暴露行为；
            C# 则用属性 + 访问修饰符，并且多了 <code>protected</code> 这一层继承契约。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把程序集想成一栋公司大楼：<code>public</code> 是一楼大厅，谁都能进；<code>internal</code> 是本公司员工工牌，整栋楼的员工都能进；
            <code>private</code> 是你自己的办公抽屉，只有你能开；<code>protected</code> 是家族企业里“继承人才能进”的房间；
            <code>protected internal</code> 是“员工或继承人”都能进；<code>private protected</code> 则是“本公司的继承人”才进得去。
            命名空间只是办公室门牌（如“财务部”），它不限制谁能进。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的示例把 6 种级别放进同一个文件（同一个程序集）里，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Library</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SpecialLibrary</code>（派生类）和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Member</code>（非派生类）验证可见性边界。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="libraryCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="libraryOutput" title="📟 Terminal" />
        </div>
      </section>

      <!-- ========== 2. 默认访问级别、程序集与命名空间 ========== -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          默认访问级别、程序集与命名空间
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不写修饰符时，C# 不会报错，而是套用默认值。默认值因成员种类而异，这是新手最容易踩的坑之一：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">声明位置</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">省略修饰符时的默认值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">顶层 class / struct / record / interface / enum / delegate</td><td class="px-4 py-2 border border-slate-200"><code>internal</code>（顶层类型只能是 public 或 internal）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">类 / 结构体的字段、属性、方法、嵌套类型</td><td class="px-4 py-2 border border-slate-200"><code>private</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">接口成员</td><td class="px-4 py-2 border border-slate-200"><code>public</code>（C# 8+ 显式声明默认实现时才可写其他修饰符）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">枚举成员</td><td class="px-4 py-2 border border-slate-200">总是 public（不允许写访问修饰符）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">显式声明的构造函数</td><td class="px-4 py-2 border border-slate-200"><code>private</code>（一旦写了构造函数，就必须显式写 public 才能 new）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">完全未声明任何构造函数的类</td><td class="px-4 py-2 border border-slate-200">编译器生成的无参构造函数为 <code>public</code>（抽象类为 protected）</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="defaultAccessCode" title="Models/Book.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>程序集（Assembly）</strong>是一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.csproj</code>
          项目编译后的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.dll</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.exe</code>，
          是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">internal</code> 的作用边界。
          而 <strong>命名空间（Namespace）</strong>只是给类型起“逻辑目录名”，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using MyApp.Models;</code>
          <strong>不会</strong>让你突破 internal 或 private 的限制；同一个命名空间也可以横跨多个程序集，同一个程序集也可以包含多个命名空间。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>跨程序集访问 internal</strong>：编译报错 CS0122（inaccessible due to its protection level）。测试项目想访问被测程序集的 internal 成员，可在被测程序集加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[assembly: InternalsVisibleTo("MyApp.Tests")]</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>file-scoped namespace</strong>（C# 10）：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">namespace MyApp.Models;</code> 只是少一层花括号，不改变任何访问规则。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>public 类可以有 internal 成员</strong>：一个公共类对外暴露多少，完全由你成员上的修饰符决定。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            不要依赖默认访问级别“碰运气”。省略修饰符的顶层类默认是 internal、成员默认是 private，
            读代码的人必须去背规则才能判断可见性。<strong>所有类型和成员都显式写出访问修饰符</strong>，
            既是文档也是意图声明。另外，<code>internal</code> 也不是安全边界——反射依然能读私有成员，它约束的是编译期 API 契约，不是加密。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            看到 CS0122 错误时先查三件事：① 成员是否没写修饰符（默认 private）；② 是否在另一个程序集里访问 <code>internal</code>；③ 派生类是否误访问了 <code>private protected</code> 之外的私有成员。<code>dotnet build</code> 会给出完整的符号和所在程序集信息。
          </p>
        </aside>
      </section>

      <!-- ========== 3. 封装与 readonly ========== -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          封装的意义：readonly 与只读暴露设计
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>封装（Encapsulation）</strong>不是“把字段改成 private”这么简单，而是三件事：
          <strong>保护不变量</strong>（不让非法状态出现）、<strong>隐藏实现细节</strong>（以后能自由重构）、
          <strong>最小权限</strong>（只暴露调用方真正需要的东西）。访问修饰符是手段，属性与方法暴露设计是结果。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ 不推荐</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 推荐</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">创建后不变的数据</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public string Id { get; set; }</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">{ get; init; } 或 { get; }</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">受控状态（余额、库存）</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public decimal Balance { get; set; }</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">{ get; private set; } + Deposit() 方法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">内部集合</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public List&lt;CartItem&gt; Items { get; }</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">IReadOnlyList&lt;CartItem&gt; Items =&gt; _items.AsReadOnly()</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">程序集内共享实现</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public 辅助方法</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">internal 辅助方法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">继承扩展点</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected 字段 / public virtual 方法</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected virtual 方法（最小受保护面）</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>只读字段 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly</code></strong>是封装的好帮手：
          它只能在<strong>声明处或当前类型的构造函数</strong>中赋值，之后不能重新赋值。
          它常用于“构造时注入、之后不变”的依赖和标识（如购物车 ID、内部集合引用）。
          注意区分 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly</code> 与
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">const</code>：
          前者是运行期只读字段（任意类型），后者是编译期常量（只能是基元类型、string、enum、null）。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 的 <code>readonly</code> 字段类似 TS 的 <code>readonly</code> 属性，但 C# 是运行时也阻止重新赋值；
            返回 <code>IReadOnlyList&lt;T&gt;</code> 类似 TS 返回 <code>ReadonlyArray&lt;T&gt;</code>（或 <code>Object.freeze</code> 后的数组），
            调用方拿不到 <code>push / splice</code>；<code>private set</code> 类似只暴露 getter、修改逻辑收进类的 <code>deposit()</code> 方法。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有 <code>readonly</code> 字段（<code>const</code> 只能修饰编译期常量），封装靠小写字段 + <code>NewXxx()</code> 构造函数 + 方法；
            返回切片时要小心调用方通过 <code>append</code> / 下标修改底层数组，C# 的 <code>AsReadOnly()</code> 对应“返回防御性拷贝/只读视图”的 Go 做法。
            Go 的接口 + 组合鼓励“少暴露行为”，这也是 C# 封装设计的同一原则。
          </p>
        </aside>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ShoppingCart</code> 示例演示：
          私有 <code>readonly</code> 字段保存内部集合与 ID，对外只给只读属性与只读集合视图，所有修改都必须经过带校验的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddItem</code> 方法。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="cartCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="cartOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>readonly List&lt;CartItem&gt; _items</code> 只锁住“引用不能被替换”，并<strong>不阻止</strong>外部通过
            <code>_items.Add()</code>、<code>Clear()</code> 修改内容。如果直接写
            <code>public List&lt;CartItem&gt; Items =&gt; _items;</code>，封装就被打穿了。
            正确做法是返回 <code>_items.AsReadOnly()</code> 或 <code>IReadOnlyList&lt;T&gt;</code>，必要时返回副本。
          </p>
        </aside>
      </section>

      <!-- ========== 4. 实战：protected / internal ========== -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战：protected / internal 在支付系统中的应用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实后端里，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">protected</code> 最适合实现<strong>模板方法模式</strong>：
          基类把公开流程（<code>Pay</code>）定死，把可变步骤（<code>Validate</code>）留给子类覆写，同时用
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">private</code> 字段守住密钥不泄露。
          示例中：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修饰符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么这样设计</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Pay(decimal)</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public</td><td class="px-4 py-2 border border-slate-200">唯一对外入口，统一校验金额与组装结果</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">_secretKey</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private</td><td class="px-4 py-2 border border-slate-200">密钥绝不能被外部或子类直接读取</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Validate(decimal)</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected virtual</td><td class="px-4 py-2 border border-slate-200">子类可覆写的钩子方法，基类默认放行</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Sign() / ChannelName</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected</td><td class="px-4 py-2 border border-slate-200">子类需要的辅助能力，但非子类无需知道</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">AuditTag</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private protected</td><td class="px-4 py-2 border border-slate-200">仅同一程序集内的子类可用于内部审计</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">AlipayProcessor</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">sealed</td><td class="px-4 py-2 border border-slate-200">不打算再被继承的类显式封死，防止 API 被意外扩展</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed font-medium">调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">processor.Pay(100m)</code> 的执行流程：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>外部只能调用 public 的 <code>Pay</code>，金额校验统一发生在基类。</li>
          <li>基类调用 <code>Validate(amount)</code>，动态分派到子类覆写版本（支付宝检查单笔限额）。</li>
          <li>子类方法内部可以读取 protected 的 <code>ChannelName</code> 和 private protected 的 <code>AuditTag</code>。</li>
          <li>基类调用 protected 的 <code>Sign()</code>，但 <code>_secretKey</code> 始终留在基类私有字段里。</li>
          <li>返回格式化结果；任何一步抛出异常都不会返回“成功”字符串。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="paymentCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="paymentOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：protected internal 是并集，不是交集！</strong>
            这是最常见的误解：<code>protected internal</code> ≠ “只有本程序集内的派生类可见”。
            它的真实含义是 <strong>protected OR internal</strong>：同程序集的所有代码都能访问，外部程序集的派生类也能访问。
            要表达“仅本程序集内的派生类”，必须用 <code>private protected</code>（protected AND internal）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有继承，也没有 protected；类似“模板方法”的模式通常用<strong>接口 + 组合</strong>实现：
            定义 <code>PaymentProcessor</code> 接口，各渠道实现 <code>Pay()</code>，公共校验逻辑抽成可复用函数或内嵌结构体方法。
            另外 <code>private protected</code> 的“同包内子类可见”在 Go 里没有直接对应，只能靠 <code>internal/</code> 包边界 + 不导出方法约定模拟。
          </p>
        </aside>
      </section>

      <!-- ========== 5. 常见错误与最佳实践 ========== -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          常见错误与最佳实践
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：字段误公开（包括 protected 字段）。</strong>
            <code>public decimal Balance;</code> 绕过了所有不变量，也无法在不破坏调用方的情况下改成属性；
            <code>protected</code> 字段同样糟糕——子类会直接依赖你的内部存储布局，基类一改就全崩。
            正确做法：字段永远 <code>private</code>，需要给子类就用 <code>protected</code> 属性或方法暴露“行为”，而不是数据。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：internal 滥用。</strong>
            很多人以为把类标成 <code>internal</code> 就“对外不可见了”，但同一程序集里的任何代码都能访问它，
            边界形同虚设；跨程序集做单元测试时又不得不加 <code>InternalsVisibleTo</code>，把内部实现暴露给测试项目。
            正确思路：成员默认 <code>private</code>，只有确实被同程序集多个类共享时才升到 <code>internal</code>，
            真正给外部用的才升到 <code>public</code>；一个类型上的修饰符越少越可控。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：过度使用 protected 与可变集合暴露。</strong>
            <code>protected</code> 成员是给所有（包括第三方）子类的公开契约，改动成本很高；能用组合（注入接口）解决就不要开继承，
            不打算被继承的类尽量写 <code>sealed</code>。另外，公开属性直接返回内部 <code>List&lt;T&gt;</code>，
            等于把 <code>Add / Remove / Clear</code> 权限全部送出去，外部随手就能破坏不变量——请返回只读视图或副本。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：最小权限 + 显式声明 + 面向行为暴露。</strong><br/>
            1）所有成员显式写访问修饰符，从 <code>private</code> 起步，按需逐级放宽；<br/>
            2）数据用只读属性暴露（<code>{ get; init; }</code> 或 <code>{ get; private set; }</code>），修改走有校验的方法；<br/>
            3）集合返回 <code>IReadOnlyList&lt;T&gt;</code> / <code>IReadOnlyDictionary&lt;TKey, TValue&gt;</code>，不返回具体可变集合；<br/>
            4）依赖用构造注入 + <code>readonly</code> 字段保存，生命周期内不替换；<br/>
            5）类默认 <code>internal</code> 或 <code>sealed</code>，确认要作为公共 API 或继承基类时再放开。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            测试项目若确实需要访问 internal 成员，在 <code>.csproj</code> 里加
            <code>&lt;ItemGroup&gt;&lt;InternalsVisibleTo Include="MyApp.Tests" /&gt;&lt;/ItemGroup&gt;</code>（.NET SDK 5+），
            或在被测项目任意 .cs 文件顶部加
            <code>[assembly: InternalsVisibleTo("MyApp.Tests")]</code>（需 <code>using System.Runtime.CompilerServices;</code>）。
            合并前记得检查是否把不该暴露的内部类型塞给了测试。
          </p>
        </aside>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public 字段</td><td class="px-4 py-2 border border-slate-200">无法校验、序列化丢失、破坏兼容</td><td class="px-4 py-2 border border-slate-200">私有字段 + 属性（封装字段重构）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public 可变集合</td><td class="px-4 py-2 border border-slate-200">外部可增删元素，不变量失效</td><td class="px-4 py-2 border border-slate-200">IReadOnlyList + AsReadOnly() / 副本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">protected 字段</td><td class="px-4 py-2 border border-slate-200">子类绑定内部存储，基类难重构</td><td class="px-4 py-2 border border-slate-200">protected 方法 / 属性 + 私有字段</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">全类标 internal</td><td class="px-4 py-2 border border-slate-200">程序集内无边界，测试需 InternalsVisibleTo</td><td class="px-4 py-2 border border-slate-200">private 默认，按需 internal / public</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">省略修饰符</td><td class="px-4 py-2 border border-slate-200">默认值隐蔽，代码意图不清晰</td><td class="px-4 py-2 border border-slate-200">所有成员显式声明访问级别</td></tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- ========== 6. 小结 ========== -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>六种访问修饰符</strong>：public / private / protected / internal / protected internal（OR）/ private protected（AND）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>默认值要背熟</strong>：顶层类型默认 internal，类成员默认 private，接口成员默认 public，显式构造函数默认 private。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>程序集是 internal 的边界，命名空间不是</strong>；using 不会绕过任何访问控制。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>封装 = 保护不变量 + 隐藏实现 + 最小权限</strong>：字段 private，集合返回只读视图，修改走方法。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>readonly 锁引用不锁内容</strong>：依赖与标识用 readonly 字段，配合只读属性对外暴露。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>protected 是继承契约</strong>：用 protected virtual 方法做扩展点，避免 protected 字段；不打算继承就 sealed。</span>
          </li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节进入 <strong>继承与 base 关键字</strong>，看看子类如何复用父类、调用父类构造函数，以及为什么“组合优于继承”。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'csharp-2-3-properties'" text="← 上一节：属性与自动属性" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-2-5-inheritance'" text="下一节：继承与 base 关键字 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "六种访问修饰符" },
  { id: "sec-2", name: "默认级别与程序集" },
  { id: "sec-3", name: "封装与 readonly" },
  { id: "sec-4", name: "实战：protected / internal" },
  { id: "sec-5", name: "常见错误与最佳实践" },
  { id: "sec-6", name: "小结" },
]

const libraryCode = `using System;
using System.Collections.Generic;

var library = new Library("City Library");
library.AddBook("C# in Depth");
library.AddBook("CLR via C#");
library.RunMaintenance();

Console.WriteLine($"图书馆: {library.Name}, 藏书: {library.BookCount} 本");

var member = new Member("小明");
member.Borrow(library);

var special = new SpecialLibrary("特藏馆");
special.PrintCatalog();
special.Audit();

public class Library
{
    // private：只有 Library 自己能访问
    private readonly List<string> _books = new();

    // public：任何地方可读
    public string Name { get; }
    public int BookCount => _books.Count;

    // protected internal：同程序集 OR 派生类可访问（并集）
    protected internal string CatalogCode { get; } = "CAT-2026";

    // private protected：仅同程序集内的派生类可访问（交集）
    private protected string InternalAuditCode { get; } = "AUDIT-01";

    public Library(string name)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("名称不能为空", nameof(name));
        Name = name;
    }

    public void AddBook(string title)
    {
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("书名不能为空", nameof(title));
        _books.Add(title);
    }

    public void RunMaintenance()
    {
        ResetCache();   // 类内部可以访问自己的 protected 成员
        RunAudit();     // 类内部可以访问自己的 private protected 成员
    }

    // protected：派生类可访问
    protected void ResetCache()
    {
        Console.WriteLine($"[{Name}] 缓存已重置");
    }

    // private protected：只有同程序集的派生类可访问
    private protected void RunAudit()
    {
        Console.WriteLine($"[{Name}] 审计完成: {InternalAuditCode}");
    }
}

public class SpecialLibrary : Library
{
    public SpecialLibrary(string name) : base(name) { }

    public void PrintCatalog()
    {
        Console.WriteLine($"馆藏编号: {CatalogCode}");      // 派生类可访问 protected internal
    }

    public void Audit()
    {
        Console.WriteLine($"审计码: {InternalAuditCode}"); // 同程序集的派生类可访问 private protected
        RunAudit();
    }
}

public class Member
{
    public string Name { get; }

    public Member(string name) => Name = name;

    public void Borrow(Library library)
    {
        // 同程序集、非派生类：可见 public 和 protected internal
        Console.WriteLine($"{Name} 在 {library.Name} 借书，馆藏编号 {library.CatalogCode}，共 {library.BookCount} 本");

        // library.ResetCache();   // 编译错误 CS0122：protected，非派生类不可访问
        // library.RunAudit();     // 编译错误 CS0122：private protected，非派生类不可访问
        // Console.WriteLine(library._books.Count); // 编译错误 CS0122：private
    }
}`

const libraryOutput = `[City Library] 缓存已重置
[City Library] 审计完成: AUDIT-01
图书馆: City Library, 藏书: 2 本
小明 在 City Library 借书，馆藏编号 CAT-2026，共 2 本
馆藏编号: CAT-2026
审计码: AUDIT-01
[特藏馆] 审计完成: AUDIT-01`

const defaultAccessCode = `using System;

namespace MyApp.Models;   // 仅逻辑分组，不改变访问级别

class Book                // 省略修饰符 → 默认 internal（仅当前程序集可见）
{
    string _title = "";   // 省略修饰符 → 默认 private
    int Pages;            // 默认 private

    public string Title { get; init; } = "";  // 显式 public 属性

    public Book(string title)   // 显式 public 构造函数
    {
        _title = title;
        Title = title;
    }

    void NormalizeTitle()       // 省略修饰符 → 默认 private
    {
        _title = _title.Trim();
    }
}

// 另一个程序集里的代码：
// using MyApp.Models;
// var b = new Book("C#");    // 编译错误 CS0122：Book 是 internal，跨程序集不可见
// b.Title = "x";             // init 初始化后也不可改`

const cartCode = `using System;
using System.Collections.Generic;

var cart = new ShoppingCart("U001", 3);
cart.AddItem("机械键盘", 399m, 1);
cart.AddItem("鼠标", 129m, 2);
cart.AddItem("显示器", 1299m, 1);

Console.WriteLine($"购物车 {cart.CartId}: {cart.ItemCount} 件, 合计 {cart.Total:F2} 元");
cart.PrintSummary();

// cart.Total = 0m;        // 编译错误 CS0200：Total 只有 get
// cart._cartId = "U002";  // 编译错误 CS0122：private 字段
// cart.Items.Add(null!);  // 编译错误 CS1061：IReadOnlyList 没有 Add
// cart._items.Clear();    // 编译错误 CS0122：private 字段

public sealed class ShoppingCart
{
    // readonly 字段：引用只能在声明处或构造函数赋值
    private readonly List<CartItem> _items = new();
    private readonly string _cartId;

    // 只读属性：对外只暴露 get
    public string CartId => _cartId;

    // 只读集合视图：外部只能遍历，不能 Add / Clear
    public IReadOnlyList<CartItem> Items => _items.AsReadOnly();

    // 计算属性：每次都从内部集合实时汇总
    public int ItemCount
    {
        get
        {
            int count = 0;
            foreach (var item in _items)
                count += item.Quantity;
            return count;
        }
    }

    public decimal Total
    {
        get
        {
            decimal total = 0m;
            foreach (var item in _items)
                total += item.Subtotal;
            return total;
        }
    }

    public ShoppingCart(string cartId, int capacity)
    {
        if (string.IsNullOrWhiteSpace(cartId))
            throw new ArgumentException("购物车 ID 不能为空", nameof(cartId));
        if (capacity < 0)
            throw new ArgumentOutOfRangeException(nameof(capacity));

        _cartId = cartId;            // 构造函数是 readonly 字段唯一可赋值处
        _items.Capacity = capacity;  // readonly 锁引用，不锁集合内容
    }

    // 唯一修改入口：所有不变量校验集中在这里
    public void AddItem(string name, decimal unitPrice, int quantity)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException("商品名不能为空", nameof(name));
        if (unitPrice < 0)
            throw new ArgumentOutOfRangeException(nameof(unitPrice), "单价不能为负");
        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity), "数量必须大于 0");

        _items.Add(new CartItem { Name = name, UnitPrice = unitPrice, Quantity = quantity });
    }

    public void PrintSummary()
    {
        foreach (var item in _items)
            Console.WriteLine($"  - {item.Name} x{item.Quantity} = {item.Subtotal:F2} 元");
    }
}

public sealed class CartItem
{
    public required string Name { get; init; }
    public decimal UnitPrice { get; init; }
    public int Quantity { get; init; }
    public decimal Subtotal => UnitPrice * Quantity;
}`

const cartOutput = `购物车 U001: 4 件, 合计 1956.00 元
  - 机械键盘 x1 = 399.00 元
  - 鼠标 x2 = 258.00 元
  - 显示器 x1 = 1299.00 元`

const paymentCode = `using System;

var processors = new PaymentProcessor[]
{
    new AlipayProcessor(),
    new WechatProcessor()
};

foreach (var processor in processors)
{
    Console.WriteLine(processor.Pay(100m));
}

try
{
    processors[0].Pay(80000m);
}
catch (InvalidOperationException e)
{
    Console.WriteLine($"风控拦截: {e.Message}");
}

public abstract class PaymentProcessor
{
    // private：子类和外部都无法直接读取密钥
    private readonly string _secretKey;

    // protected：子类可以使用渠道名，外部不可见
    protected string ChannelName { get; }

    protected PaymentProcessor(string channelName, string secretKey)
    {
        ChannelName = channelName;
        _secretKey = secretKey;
    }

    // 唯一公开入口：模板方法固定支付流程
    public string Pay(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "金额必须大于 0");

        Validate(amount);   // 交给子类覆写的钩子
        return $"[{ChannelName}] 支付 {amount:F2} 元成功（签名 {Sign()}）";
    }

    // protected virtual：子类按渠道规则覆写
    protected virtual void Validate(decimal amount) { }

    // protected：子类可复用的签名辅助方法
    protected string Sign() => _secretKey[..2] + "****";

    // private protected：仅本程序集内的子类可访问
    private protected string AuditTag => $"{ChannelName}-AUDIT";
}

public sealed class AlipayProcessor : PaymentProcessor
{
    public AlipayProcessor() : base("支付宝", "ali_secret_123") { }

    protected override void Validate(decimal amount)
    {
        if (amount > 50000m)
            throw new InvalidOperationException("支付宝单笔限额 50000");

        Console.WriteLine($"[{ChannelName}] 校验通过, 审计标签: {AuditTag}");
    }
}

public sealed class WechatProcessor : PaymentProcessor
{
    public WechatProcessor() : base("微信支付", "wx_secret_456") { }

    // 不覆写 Validate：使用基类默认的放行行为
}

// processor._secretKey;  // 编译错误 CS0122：private，子类也不可访问
// processor.AuditTag;    // 编译错误 CS0122：private protected，非派生类不可访问`

const paymentOutput = `[支付宝] 校验通过, 审计标签: 支付宝-AUDIT
[支付宝] 支付 100.00 元成功（签名 ali****）
[微信支付] 支付 100.00 元成功（签名 wx****）
风控拦截: 支付宝单笔限额 50000`
</script>

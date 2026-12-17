<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 类与对象</h1>
          <p class="text-sm text-slate-500 mt-1">面向对象的起点——用 class 把数据和行为封装在一起</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段2 · 第1节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要类：类与对象的关系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          阶段 1 里我们用数组存数据，但当一组数据有很多字段、还要配套行为时，平行数组会迅速失控：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">names[i]</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">hps[i]</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">atk[i]</code> 必须靠下标对齐，
          加一个字段就要改一堆地方。<strong>类（class）</strong>就是为了解决这个问题：
          把「一个角色有什么数据（字段）」和「一个角色能做什么（方法）」打包成一个新的类型。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeWhyClass" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outWhyClass" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          核心关系只有一句话：<strong>类（class）是图纸，对象（object / instance）是按图纸造出来的实物</strong>。
          一个类可以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 出任意多个对象，
          每个对象都有自己独立的字段副本，但共用同一份方法代码。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          类就像<strong>房屋设计图纸</strong>（只存在于纸面，不能住人），对象就像<strong>照图纸盖出来的一栋栋房子</strong>——
          户型相同（同一份类定义），但每栋房子的门牌号、住户、家具（字段值）各不相同。
          <code class="bg-orange-100 text-orange-700 px-1 py-0.5 rounded text-xs">new House()</code> 就是「按图纸盖一栋新房子」。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class</code> 和 TS/ES6 的
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class</code> 几乎一一对应：
          字段 ≈ 实例属性（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">this.hp = 100</code>），
          方法 ≈ 类方法，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Hero()</code> 写法完全一样。<br/>
          区别：C# 的字段/方法默认是 <strong>private</strong>（必须显式写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">public</code> 才对外可见），
          而且类型在编译期就固定，不能在对象上随手挂一个新属性。</p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          定义类：字段、方法与 this
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class 类名 { ... }</code> 定义类型，
          类体里可以放 <strong>字段（field）</strong> 保存状态、放 <strong>方法（method）</strong> 定义行为。
          字段在每次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 时各有一份；
          方法是所有对象共享的代码，通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code>
          找到「当前正在被调用的那个对象」。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeHero" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outHero" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          关于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code> 记住三点：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code> 是当前实例的引用，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">hero.TakeDamage(35)</code> 执行时，方法里的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code> 就是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">hero</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>参数名和字段名冲突时（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Name = name</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this.Name = Name</code>），用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this.</code> 明确区分「字段」和「参数」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static</code> 方法属于类本身、不属于某个对象，里面<strong>不能</strong>使用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code>，也不能直接访问实例字段。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>访问修饰符</strong>决定成员谁能看见。新手最容易踩的坑是：<strong>类里的成员默认是 private</strong>，
          不加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code> 外部就访问不到。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修饰符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁能访问</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">public</td>
                <td class="px-4 py-2 border border-slate-200">任何代码</td>
                <td class="px-4 py-2 border border-slate-200">对外暴露的字段/方法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">private</td>
                <td class="px-4 py-2 border border-slate-200">只有本类内部（成员默认）</td>
                <td class="px-4 py-2 border border-slate-200">内部状态，如 _hp 的实现细节</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">protected</td>
                <td class="px-4 py-2 border border-slate-200">本类及其子类</td>
                <td class="px-4 py-2 border border-slate-200">继承体系里复用（阶段 3 展开）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">internal</td>
                <td class="px-4 py-2 border border-slate-200">同一个程序集/项目内（类型默认）</td>
                <td class="px-4 py-2 border border-slate-200">模块内部共享的类</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          命名约定：<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">public</code> 成员用 PascalCase（<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Name</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">TakeDamage</code>），
          <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">private</code> 字段用下划线前缀 camelCase（<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">_hp</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">_items</code>）。
          这个约定在 C# 社区和官方框架里高度统一，别用 JS 的 camelCase 写公开成员。</p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          用 new 创建对象与引用语义
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new 类名()</code> 做两件事：
          <strong>① 在托管堆上分配内存并初始化字段默认值；② 调用构造函数初始化对象；③ 把对象的「引用」返回给变量。</strong>
          类（以及数组、字符串、委托、接口等）都是<strong>引用类型</strong>：变量里存的不是对象本身，而是对象在堆上的地址。
          所以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var p2 = p1;</code> 只是复制了地址，
          p1 和 p2 指向<strong>同一个对象</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeReference" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outReference" title="📟 Terminal" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var p1 = new Player("Alice")</code>：堆上创建 Player 对象，栈上 p1 保存它的引用。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var p2 = p1</code>：只复制引用，不创建新对象，p1 与 p2 指向同一块堆内存。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">p2.Hp = 50</code>：顺着 p2 的引用找到对象并修改字段，p1 读到的自然也是 50。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var p3 = new Player("Alice")</code>：再 new 一次，堆上是另一个对象，内容相同但引用不同。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">p1 == p3</code>：默认比较引用地址 → False；要比较内容需自己写方法（或后续用 record）。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这和 JS 的引用类型完全一致：
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const p1 = new Player('Alice'); const p2 = p1;</code>
          改 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">p2.hp</code> 会影响 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">p1.hp</code>；
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">p1 === p3</code> 比较的是引用（内容相同的两个新对象为 false）。
          值类型则像按值比较的原始类型。C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ReferenceEquals</code> 就是 JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Object.is</code> 引用比较。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">u := &User{Name: "Alice"}</code> 拿到指针来共享修改；
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">class</code> 变量<strong>天生就是引用/指针语义</strong>，
          不需要也不允许手写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">&amp;</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*</code>，由 GC 保证对象存活。
          对比 Go：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func (u *User) Heal()</code> 指针接收者 ≈ C# 实例方法默认能改对象状态；
          Go 的 struct 值传递 ≈ C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">struct</code> / 值类型。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          引用变量未赋值时是 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">null</code>。
          对 null 调用成员会抛 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">NullReferenceException</code>（和 JS 的 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">Cannot read properties of null</code> 同源）。
          开启可空引用类型后，编译器会用 CS8602 警告提醒你；用 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">obj?.Method()</code>、
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">obj ?? 默认值</code> 安全处理。</p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          值类型 vs 引用类型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的类型分为两大阵营：<strong>值类型</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">double</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bool</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">char</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">decimal</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DateTime</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">struct</code>、枚举）
          和<strong>引用类型</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code>、数组、接口、委托、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code> 等）。
          它们的差别决定了赋值、传参、比较、默认值的全部行为。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">值类型（struct / int / bool ...）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">引用类型（class / string / 数组 ...）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">存储位置</td>
                <td class="px-4 py-2 border border-slate-200">变量所在位置直接存数据（局部变量在栈上，作为类的字段时嵌在对象里）</td>
                <td class="px-4 py-2 border border-slate-200">变量存引用，对象本体在托管堆上</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">赋值 <code class="bg-slate-100 px-1 rounded text-xs">b = a</code></td>
                <td class="px-4 py-2 border border-slate-200">复制整份数据，互不影响</td>
                <td class="px-4 py-2 border border-slate-200">只复制引用，两个变量指向同一对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">默认值</td>
                <td class="px-4 py-2 border border-slate-200">0 / false / 全零结构</td>
                <td class="px-4 py-2 border border-slate-200">null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">相等比较 ==</td>
                <td class="px-4 py-2 border border-slate-200">比较值本身</td>
                <td class="px-4 py-2 border border-slate-200">默认比较引用地址（string 重载为比较内容）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">可否为 null</td>
                <td class="px-4 py-2 border border-slate-200">需要 <code class="bg-slate-100 px-1 rounded text-xs">int?</code> / <code class="bg-slate-100 px-1 rounded text-xs">Nullable&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">可以，但可空引用类型会检查</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">定义方式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs">struct</code> / <code class="bg-slate-100 px-1 rounded text-xs">record struct</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs">class</code> / <code class="bg-slate-100 px-1 rounded text-xs">record</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeValueVsRef" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outValueVsRef" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">string</code> 很特殊：它是引用类型，但<strong>不可变</strong>且 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">==</code> 比较的是内容，
          用起来像值类型；每次拼接都会产生新对象（大量拼接用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">StringBuilder</code>）。
          另外 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">int</code> 等值类型被装进 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">object</code> 时会「装箱」到堆上，热路径里避免不必要装箱。</p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          对象生命周期与 GC 简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          与 C/C++ 需要手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">free</code>/<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">delete</code> 不同，
          C# 的对象由 <strong>垃圾回收器（GC, Garbage Collector）</strong>自动回收。你只需要「丢掉引用」，运行时会在合适的时机清理不可达的对象。
        </p>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>一个对象的完整生命周期：</strong></p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>分配</strong>：执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code>，GC 在托管堆（小对象在 S0 段）划出内存，字段清零为默认值。</li>
          <li><strong>构造</strong>：执行字段初始化器与构造函数，对象进入可用状态（下一节详解）。</li>
          <li><strong>使用</strong>：通过一个或多个引用变量访问它；零个引用指向它时仍存活。</li>
          <li><strong>不可达</strong>：所有引用都被覆盖、置 null 或随栈帧销毁 → 对象无法再从 GC Roots（局部变量、静态字段、寄存器等）到达。</li>
          <li><strong>回收</strong>：GC 触发时标记不可达对象；带析构器的先入终结队列；随后压缩/复用内存。对象分 0/1/2 代，存活越久检查越少，效率越高。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeGc" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outGc" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 GC 就像浏览器的垃圾回收：你只管写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const obj = {}</code>，
          不用手动释放；只要还有引用（变量、闭包、事件监听、缓存）指向它，它就不会被回收。
          忘记解绑事件监听导致内存泄漏，和后端把对象塞进静态字典导致一直可达是同一种事故。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 同样是带 GC 的语言（C# 用分代 + 压缩式 GC，Go 用并发三色标记清除），写 Go 服务时你也很少手动管理内存。
          区别：C# 有<strong>析构函数（finalizer）和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IDisposable</code>/<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">using</code></strong>
          处理非托管资源（文件句柄、数据库连接、socket），对应 Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer db.Close()</code>、
          <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">io.Closer</code> 和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">runtime.SetFinalizer</code> 的思路。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          不要依赖 GC 及时释放资源！GC 只管理<strong>托管内存</strong>，什么时候跑由运行时决定，甚至可能程序退出都不跑。
          数据库连接、文件流、<code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">HttpClient</code> 这类实现了 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">IDisposable</code> 的资源，
          必须用 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">using</code> 主动释放（下一节展开）。
          另外不要写 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">GC.Collect()</code> 来「优化」——它会打断正常回收节奏，通常越调越慢。</p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          类成员概览与嵌套类
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个类里远不止「字段 + 方法」。先建立全局地图，后续各节会逐个深入：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法示例</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">字段 field</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private int _hp;</td><td class="px-4 py-2 border border-slate-200">保存对象状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">常量 const</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public const int MaxLevel = 99;</td><td class="px-4 py-2 border border-slate-200">编译期固定值（隐式 static）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">只读字段 readonly</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private readonly string _id;</td><td class="px-4 py-2 border border-slate-200">只能在声明或构造函数里赋值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">属性 property</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public int Hp { get; set; }</td><td class="px-4 py-2 border border-slate-200">受控的字段访问入口（2-3 节）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">方法 method</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public void Attack()</td><td class="px-4 py-2 border border-slate-200">对象行为</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">构造函数 ctor</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public Hero(string name)</td><td class="px-4 py-2 border border-slate-200">new 时初始化对象（2-2 节）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">静态成员 static</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public static int Count;</td><td class="px-4 py-2 border border-slate-200">属于类本身，所有实例共享</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">索引器 indexer</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public Item this[int i]</td><td class="px-4 py-2 border border-slate-200">让对象支持 obj[i] 访问</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">事件 event</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">public event Action? Died;</td><td class="px-4 py-2 border border-slate-200">发布/订阅通知（后续章节）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">嵌套类型 nested</td><td class="px-4 py-2 border border-slate-200 font-mono text-xs">private class Room</td><td class="px-4 py-2 border border-slate-200">只服务于外部类的小类型</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>嵌套类（nested class）</strong>是定义在另一个类内部的类。当某个小类型只被外层类使用（比如副本里的房间、订单里的明细行），
          把它嵌进去可以限制作用域（设为 private 后外部完全不可见），也让代码归属更清晰。嵌套类不是「内部对象」——
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Dungeon.Room(...)</code>
          并不需要先有 Dungeon 实例；它和普通类一样是独立类型。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeNested" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outNested" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          一个类只负责一件事（单一职责）。字段保持 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">private</code>，
          通过 public 方法或属性暴露必要操作；只在确实被多个外部类共享时才提升为顶层类型，
          仅内部用的小类型优先做成 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">private</code> 嵌套类。</p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：订单系统（类 + 对象 + 嵌套类）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把本节概念串起来：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Order</code> 类封装订单状态和计算逻辑，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Order.Item</code> 是嵌套类表示一行商品明细。
          注意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_items</code> 用 private 隐藏，外部只能通过 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddItem</code> 修改，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly</code> 保证列表引用本身不被替换。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="codeOrder" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outOrder" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这个例子展示了类组织的几个要点：<strong>数据用 private 字段藏好、行为用 public 方法暴露、计算逻辑放进对象自己身上</strong>。
          如果把 Total 里那套循环散落在调用方，任何地方改折扣规则都要改多处；封装进类之后只有一处真相。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          就像 Vue 项目里把订单逻辑从组件搬到 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">useOrder()</code> 或 Pinia store：
          组件只调用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">addItem</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">total()</code>，
          内部 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">items</code> 用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">ref([])</code> 藏起来。
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">private</code> 是在编译期强制执行的「模块私有字段」。</p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与避坑
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：类成员忘了写 public，外部访问报错</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">class Hero { int Hp = 100; }</code> 里的 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">Hp</code> 是 private！
          外部写 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">hero.Hp</code> 会编译失败 CS0122。要么补 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">public</code>，
          要么提供 public 方法访问（更好）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：把引用赋值当成拷贝</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">var copy = hero; copy.Hp = 0;</code> 改的是<strong>同一个对象</strong>，<code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">hero.Hp</code> 也变 0。
          需要独立副本时，要么 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">new</code> 一个新对象并逐字段复制（后续可用 record / Clone）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：在 static 方法里用 this / 实例成员</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">public static void Reset() { Hp = 100; }</code> 编译报 CS0120：
          静态方法没有「当前对象」。同理，实例字段不能直接在静态成员里访问，必须通过对象或改成静态字段。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：以为两个内容相同的对象 == 为 true</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">new Hero("A") == new Hero("A")</code> 是 <strong>false</strong>（比较地址）。
          想按内容比较，可以自己实现 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">Equals</code>，
          或把纯数据类改成 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">record</code>（阶段 3 讲）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：对可能为 null 的引用直接点出来</strong><br/>
          <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">Hero? target = FindHero(id); target.TakeDamage(10);</code>
          在 FindHero 返回 null 时运行时崩溃。先用 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">if (target is null) return;</code>
          或 <code class="bg-amber-100 text-amber-700 px-1 py-0.5 rounded text-xs">target?.TakeDamage(10)</code>。</p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>类是图纸，对象是实例</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new</code> 在堆上创建对象并调用构造函数，返回引用给变量。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>字段存状态、方法存行为</strong>：字段每个对象各一份，方法代码共享；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">this</code> 指向当前对象，静态成员不属于实例。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>类成员默认 private</strong>：公开接口要显式写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code>，内部状态尽量藏起来。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>引用语义</strong>：赋值与传参复制的是引用，多个变量可指向同一对象；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">==</code> 默认比地址，null 解引用会抛异常。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>值类型 vs 引用类型</strong>：值类型赋值拷贝数据、默认零值；引用类型存引用、默认 null。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>GC 管托管内存，不管非托管资源</strong>：对象不可达后由 GC 回收，时机不确定；文件、连接等资源用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable + using</code> 主动释放。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>嵌套类</strong>用于只服务于外层类的内部小类型；一个类保持单一职责。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 下一步：</strong>
          本节示例里的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">new Hero()</code> 用的是编译器自动生成的无参构造函数。
          下一节深入 <strong>构造函数与对象初始化器</strong>：怎么在 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">new</code> 时一次把对象初始化到位、如何重载与链式复用、对象初始化器 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">{ }</code> 到底何时执行。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-1-8-arrays'" text="← 上一节：数组与多维数组" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-2-2-constructors'" text="下一节：构造函数与对象初始化器 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要类" },
  { id: "sec-2", name: "定义类：字段、方法与 this" },
  { id: "sec-3", name: "new 与引用语义" },
  { id: "sec-4", name: "值类型 vs 引用类型" },
  { id: "sec-5", name: "对象生命周期与 GC" },
  { id: "sec-6", name: "类成员概览与嵌套类" },
  { id: "sec-7", name: "实战：订单系统" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

const codeWhyClass = `using System;

// 用平行数组保存 3 个角色的数据——字段越多越难维护
string[] names = { "小骑士", "法师", "游侠" };
int[] hps = { 120, 70, 90 };

void Damage(int index, int value) => hps[index] -= value;
void PrintAll()
{
    for (int i = 0; i < names.Length; i++)
        Console.WriteLine($"{names[i]}: HP {hps[i]}");
}

Damage(0, 30);
PrintAll();
// 新需求：再加攻击力、等级、背包……
// 就要再加 3 个数组，而且每个函数的参数列表都会膨胀`

const outWhyClass = `小骑士: HP 90
法师: HP 70
游侠: HP 90`

const codeHero = `using System;

// 类只是图纸；new 才真正在堆上造出一个对象
var hero = new Hero();
hero.Name = "小骑士";

Console.WriteLine($"角色: {hero.Name}, 血量: {hero.Hp}");
hero.TakeDamage(35);
Console.WriteLine($"攻击后血量: {hero.Hp}, 存活: {hero.IsAlive}");
hero.ShowStatus();

class Hero
{
    // 字段：对象的状态（每个对象各有一份独立副本）
    public string Name = "无名";
    public int Hp = 100;
    public int MaxHp = 100;
    public int AttackPower = 20;

    // 表达式属性：每次读取时实时计算（属性在下一节详解）
    public bool IsAlive => Hp > 0;

    // 方法：对象的行为（代码共享，但通过 this 操作各自的数据）
    public void TakeDamage(int damage)
    {
        // 这里的 Hp 等价于 this.Hp
        Hp = Math.Max(0, Hp - damage);
        Console.WriteLine($"{Name} 受到 {damage} 点伤害，剩余 {Hp} HP");
    }

    public void ShowStatus()
    {
        Console.WriteLine($"[{Name}] HP {Hp}/{MaxHp} 攻击力 {AttackPower}");
    }
}`

const outHero = `角色: 小骑士, 血量: 100
小骑士 受到 35 点伤害，剩余 65 HP
攻击后血量: 65, 存活: True
[小骑士] HP 65/100 攻击力 20`

const codeReference = `using System;

// 值类型：赋值时复制整个值
int a = 10;
int b = a;
b = 99;
Console.WriteLine($"值类型: a={a}, b={b}");

// 引用类型：赋值时复制的是引用，p1 和 p2 指向同一个对象
var p1 = new Player("Alice");
var p2 = p1;              // 注意：这里没有 new
p2.Hp = 50;               // 通过 p2 修改对象，p1 看到的也变了
Console.WriteLine($"引用类型: p1.Hp={p1.Hp}, p2.Hp={p2.Hp}");
Console.WriteLine($"同一个对象? {ReferenceEquals(p1, p2)}");
Console.WriteLine($"== 比较引用: {p1 == p2}");

var p3 = new Player("Alice");
Console.WriteLine($"内容相同但不是同一对象: {p1 == p3}");

// 引用可以为 null；解引用前要判空（可空引用类型会给出编译警告）
Player? ghost = null;
Console.WriteLine($"ghost 是 null? {ghost is null}");
// Console.WriteLine(ghost.Hp); // 运行时会抛 NullReferenceException

// 把引用传给方法：复制的仍是引用，方法里改的是同一个对象
void Heal(Player target, int amount) => target.Hp += amount;
Heal(p1, 30);
Console.WriteLine($"Heal 后 p1.Hp={p1.Hp}");

// 安全判空写法：?. 和 ??
Console.WriteLine($"ghost 的血量: {ghost?.Hp ?? -1}");

class Player
{
    public string Name;
    public int Hp = 100;

    public Player(string name)
    {
        Name = name;
    }
}`

const outReference = `值类型: a=10, b=99
引用类型: p1.Hp=50, p2.Hp=50
同一个对象? True
== 比较引用: True
内容相同但不是同一对象: False
ghost 是 null? True
Heal 后 p1.Hp=80
ghost 的血量: -1`

const codeValueVsRef = `using System;

// struct 是值类型
var s1 = new Point(1, 2);
var s2 = s1;        // 复制整个结构体
s2.X = 99;          // 只改 s2 自己的副本
Console.WriteLine($"struct: s1=({s1.X},{s1.Y}), s2=({s2.X},{s2.Y})");
// 自定义 struct 默认没有 == 运算符，用 Equals 按字段值比较
Console.WriteLine($"struct Equals 比较值: {s1.Equals(s2)}");

// class 是引用类型
var c1 = new PointClass(1, 2);
var c2 = c1;        // 复制引用，仍指向同一对象
c2.X = 99;
Console.WriteLine($"class:  c1=({c1.X},{c1.Y}), c2=({c2.X},{c2.Y})");
Console.WriteLine($"class == 比较引用: {c1 == c2}");
Console.WriteLine($"class 内容其实也相同? {c1.X == c2.X && c1.Y == c2.Y}");

// string 是引用类型，但 == 被重载为比较内容
string x = "hello";
string z = new string(new[] { 'h', 'e', 'l', 'l', 'o' });
Console.WriteLine($"string 内容比较: x==z {x == z}, ReferenceEquals(x,z) {ReferenceEquals(x, z)}");

struct Point
{
    public int X;
    public int Y;
    public Point(int x, int y) { X = x; Y = y; }
}

class PointClass
{
    public int X;
    public int Y;
    public PointClass(int x, int y) { X = x; Y = y; }
}`

const outValueVsRef = `struct: s1=(1,2), s2=(99,2)
struct Equals 比较值: False
class:  c1=(99,2), c2=(99,2)
class == 比较引用: True
class 内容其实也相同? True
string 内容比较: x==z True, ReferenceEquals(x,z) False`

const codeGc = `using System;

// 创建对象后不保留强引用，只留一个弱引用用于观察它是否被回收
WeakReference<Hero> weak = CreateTemp();

GC.Collect();                  // 主动触发一次回收（仅演示用，生产代码不要这样写）
GC.WaitForPendingFinalizers();
GC.Collect();

// 泛型 WeakReference<T> 没有 IsAlive，用 TryGetTarget 判断对象是否还存活
bool alive = weak.TryGetTarget(out var hero);
Console.WriteLine($"对象还活着吗? {alive}");
if (alive && hero is not null)
    Console.WriteLine($"还能拿到: {hero.Name}");
else
    Console.WriteLine("对象已被 GC 回收");

WeakReference<Hero> CreateTemp()
{
    var h = new Hero("一次性角色");
    // 方法返回时局部变量 h 销毁，对象不再被任何强引用指向
    return new WeakReference<Hero>(h);
}

class Hero
{
    public string Name { get; }
    public Hero(string name) => Name = name;
}`

const outGc = `对象还活着吗? False
对象已被 GC 回收`

const codeNested = `using System;
using System.Collections.Generic;

var dungeon = new Dungeon("幽暗地牢");
dungeon.Enter();

class Dungeon
{
    public string Name { get; }
    private readonly List<Room> _rooms = new();

    public Dungeon(string name)
    {
        Name = name;
        _rooms.Add(new Room("入口大厅", 1));
        _rooms.Add(new Room("Boss 房", 10));
    }

    public void Enter()
    {
        Console.WriteLine($"进入副本: {Name}");
        foreach (var room in _rooms)
            Console.WriteLine($"  - {room.Name}（危险度 {room.Danger}）");
    }

    // 嵌套类：只在 Dungeon 内部使用，外部无法直接访问
    private class Room
    {
        public string Name { get; }
        public int Danger { get; }
        public Room(string name, int danger)
        {
            Name = name;
            Danger = danger;
        }
    }
}`

const outNested = `进入副本: 幽暗地牢
  - 入口大厅（危险度 1）
  - Boss 房（危险度 10）`

const codeOrder = `using System;
using System.Collections.Generic;

var order = new Order("ORD-2026-001", "玩家小明");
order.AddItem(new Order.Item("铁剑", 120m, 1));
order.AddItem(new Order.Item("生命药水", 15.5m, 3));
order.AddItem(new Order.Item("回城卷轴", 8m, 2));
order.ApplyDiscount(0.9m);
order.PrintReceipt();
Console.WriteLine($"订单总价: {order.Total():F2} 元");

class Order
{
    // 嵌套类：订单里的一行商品明细
    public class Item
    {
        public string Name { get; }
        public decimal Price { get; }
        public int Quantity { get; }
        public decimal Subtotal => Price * Quantity;

        public Item(string name, decimal price, int quantity)
        {
            Name = name;
            Price = price;
            Quantity = quantity;
        }
    }

    // private 字段：实现细节不对外暴露
    private readonly List<Item> _items = new();
    private decimal _discount = 1m;

    public string OrderId { get; }
    public string Customer { get; }

    public Order(string orderId, string customer)
    {
        OrderId = orderId;
        Customer = customer;
    }

    // public 行为：外部只能通过方法修改订单
    public void AddItem(Item item) => _items.Add(item);
    public void ApplyDiscount(decimal rate) => _discount = rate;

    public decimal Total()
    {
        decimal sum = 0m;
        foreach (var item in _items)
            sum += item.Subtotal;
        return sum * _discount;
    }

    public void PrintReceipt()
    {
        Console.WriteLine($"=== 订单 {OrderId} | 客户: {Customer} ===");
        foreach (var item in _items)
            Console.WriteLine($"  {item.Name} x{item.Quantity}  {item.Subtotal:F2} 元");
        Console.WriteLine($"--- 折扣系数 {_discount:F1}，实付 {Total():F2} 元 ---");
    }
}`

const outOrder = `=== 订单 ORD-2026-001 | 客户: 玩家小明 ===
  铁剑 x1  120.00 元
  生命药水 x3  46.50 元
  回城卷轴 x2  16.00 元
--- 折扣系数 0.9，实付 164.25 元 ---
订单总价: 164.25 元`
</script>

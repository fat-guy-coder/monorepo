<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 泛型基础与约束</h1>
          <p class="text-sm text-slate-500 mt-1">为什么需要泛型 · 泛型类/方法/接口 · where 约束 · 协变与逆变 out/in · 泛型集合底层 · 类型擦除 vs 具体化</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段3 · 第3节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要泛型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要泛型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节讲的可空类型，是让编译器帮你在编译期挡住 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>。这一节再把类型系统往前推进一步：<strong>把「类型本身」变成参数</strong>——写一份 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;T&gt;</code>，用的时候再告诉它 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T</code> 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> 还是你自己的业务类。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 C# 1.0 还没有泛型时，想写一个「什么都能装的容器」，只能拿 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code> 当万能类型（所有类型都继承自 object）。这会带来三个致命问题：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类型不安全</strong>：任何类型都能塞进去，取出来要<strong>强制转换</strong>，转错了编译器不管，运行时才抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvalidCastException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>装箱拆箱开销</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code> 存进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code> 要在堆上装箱，取出再拆箱，高频操作又慢又产生 GC 垃圾。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>代码重复</strong>：为 int、string、Player 各写一个桶，逻辑完全一样，只是类型名不同。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="whyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="whyOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          泛型就像一个<strong>万能模具</strong>：模具本身不决定用什么材料（类型参数 T），塑料、金属、木头都能灌进去。同一套模具换上不同材料（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">List&lt;int&gt;</code>、<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">List&lt;string&gt;</code>）就能造出不同产品；而且每件产品都<strong>保留自己材料的特性</strong>（类型安全），不用像用 object 那样「造完再硬撬、撬坏了才发现」。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住泛型的三重收益：<strong>① 类型安全</strong>（错误从运行时提前到编译期）、<strong>② 性能</strong>（值类型不装箱）、<strong>③ 复用</strong>（算法只写一遍）。你每天都在用的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">List&lt;T&gt;</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Dictionary&lt;K,V&gt;</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">Task&lt;T&gt;</code>、<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs">IEnumerable&lt;T&gt;</code> 全都是泛型。</p>
        </aside>
      </section>

      <!-- 2. 泛型类与类型参数 T -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          泛型类与类型参数 T
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          语法是在类名后面加一对尖括号，里面写<strong>类型参数</strong>（占位符），惯例用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T</code>（Type）。类内部可以把 T 当成一个普通类型来用：字段、属性、参数、返回值都可以。用到时写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;int&gt;</code>，称为<strong>构造泛型类型</strong>（closed constructed type）；而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;&gt;</code> 是<strong>开放泛型定义</strong>，还不是一个能实例化的完整类型。多个类型参数用逗号分隔，如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Pair&lt;TKey, TValue&gt;</code>。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="boxCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="boxOutput" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">编译器与运行时做了什么</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>声明阶段</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;T&gt;</code> 里的 T 只是占位符，编译器检查语法时不关心它具体是谁。</li>
          <li><strong>使用阶段</strong>：写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new Box&lt;int&gt;(42)</code> 时，编译器把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Value</code> 属性按 int 检查，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">intBox.Value</code> 的类型就是 int，想赋给 string 编译直接报错。</li>
          <li><strong>运行时阶段</strong>：CLR 为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;int&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;string&gt;</code> 视为两个真实存在、互不相同的类型（下一节「具体化」细讲）。</li>
          <li><strong>零转换</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">intBox.Value</code> 直接就是 int，没有装箱、拆箱、强制转换。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class Box&lt;T&gt;</code> 写法几乎就是 TypeScript 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">class Box&lt;T&gt; { value: T }</code>，Vue 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">defineProps&lt;{ items: T[] }&gt;()</code> 也是同一个思路。但关键区别：<strong>TS 泛型只存在于编译期，编译后类型参数被擦除</strong>；C# 泛型会保留到运行时，所以 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">typeof(T)</code>、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">typeof(List&lt;int&gt;)</code>、依赖注入容器按 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">IRepository&lt;Order&gt;</code> 解析服务，都是真实可用的。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Box&lt;&gt;</code> 是开放泛型定义，不能直接 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new</code>；另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">var b = new Box(42)</code> <strong>编译不过</strong>——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">var</code> 不会从构造函数的实参反推类型参数。要写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new Box&lt;int&gt;(42)</code>，或者用 C# 9 的目标类型 new：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Box&lt;int&gt; b = new(42);</code>。
          </p>
        </aside>
      </section>

      <!-- 3. 泛型方法与泛型接口 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          泛型方法与泛型接口
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>泛型方法</strong>可以定义在普通类里，也可以定义在泛型类里：在方法名后写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;T&gt;</code>。调用时通常<strong>不用显式写类型实参</strong>——编译器会根据传入的参数自动推断 T（类型推断）。<strong>泛型接口</strong>则把「契约」也参数化，例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IRepository&lt;Order&gt;</code> 表示「订单仓库」，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IRepository&lt;Product&gt;</code> 表示「商品仓库」，而实现代码只写一份。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="genericMethodCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="genericMethodOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类型推断</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Max(3, 9)</code> 推断出 T=int，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Max("apple", "banana")</code> 推断出 T=string；推断不出来时才需要手写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Max&lt;int&gt;(3, 9)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么 Max 要加约束</strong>：无约束的 T 在编译器眼里只有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code> 的成员，调用不了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CompareTo</code>；加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">where T : IComparable&lt;T&gt;</code> 才获得「可比较」能力（下一节细讲）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>泛型接口 + DI</strong>：在 ASP.NET Core 中可以注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">services.AddScoped(typeof(IRepository&lt;&gt;), typeof(EfRepository&lt;&gt;))</code>，然后构造函数注入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IRepository&lt;Order&gt;</code> 即可拿到专门处理订单的仓库。</span></li>
        </ul>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 1.18+ 也有泛型，写法是方括号：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func Max[T cmp.Ordered](a, b T) T</code>，和 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">static T Max&lt;T&gt;(T a, T b) where T : IComparable&lt;T&gt;</code> 思路一致；Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type Repository[T any] interface { ... }</code> 也对应 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">IRepository&lt;T&gt;</code>。<br/>
          差别：Go 没有运算符重载，所以 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">a + b</code> 必须靠类型集约束（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">~int | ~float64</code>）或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">cmp.Ordered</code>；Go 的方法不能再额外声明自己的类型参数（C# 的泛型方法可以）；Go 也<strong>没有声明处变型</strong>（下一节 out/in 在 Go 里不存在）。
          </p>
        </aside>
      </section>

      <!-- 4. 泛型约束 where -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          泛型约束 where
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          没有约束时，编译器对 T 几乎「一无所知」：不能 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new T()</code>，不能调用任何自定义方法，也不能做算术。约束（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">where T : ...</code>）有两个作用：<strong>告诉编译器「T 一定能做什么」</strong>（从而允许调用），同时<strong>限制调用方只能传满足条件的类型</strong>（保护你的实现）。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">约束</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : class</td>
                <td class="px-4 py-2 border border-slate-200">必须是引用类型</td>
                <td class="px-4 py-2 border border-slate-200">可返回 null、可用 is null 判空</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : class?</td>
                <td class="px-4 py-2 border border-slate-200">可空引用类型（C# 8+）</td>
                <td class="px-4 py-2 border border-slate-200">允许 T 本身是可空标注类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : struct</td>
                <td class="px-4 py-2 border border-slate-200">非空值类型（不含 Nullable&lt;T&gt;）</td>
                <td class="px-4 py-2 border border-slate-200">默认值不是 null、栈上结构体</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : new()</td>
                <td class="px-4 py-2 border border-slate-200">必须有 public 无参构造函数</td>
                <td class="px-4 py-2 border border-slate-200">允许 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">new T()</code>，如工厂、仓储</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : notnull</td>
                <td class="px-4 py-2 border border-slate-200">不可为 null（C# 8+）</td>
                <td class="px-4 py-2 border border-slate-200">字典键等不允许 null 的场景</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : 基类</td>
                <td class="px-4 py-2 border border-slate-200">必须是该基类或其派生类</td>
                <td class="px-4 py-2 border border-slate-200">限制在业务实体体系内</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : 接口</td>
                <td class="px-4 py-2 border border-slate-200">必须实现该接口（可多个）</td>
                <td class="px-4 py-2 border border-slate-200">获得接口能力，如 IEntity、IComparable&lt;T&gt;</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : U</td>
                <td class="px-4 py-2 border border-slate-200">T 必须是另一个类型参数 U 的派生类</td>
                <td class="px-4 py-2 border border-slate-200">家族继承关系约束</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">where T : unmanaged</td>
                <td class="px-4 py-2 border border-slate-200">非托管值类型（只含值类型字段）</td>
                <td class="px-4 py-2 border border-slate-200">指针、互操作、性能敏感代码</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="constraintCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="constraintOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          多个约束可以叠加，写法是逗号分隔：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">where T : class, IEntity, new()</code>。顺序是有硬性规定的：<strong>class / struct / unmanaged / notnull</strong> 这类「类型分类」约束放最前，接着是<strong>基类或接口</strong>，最后才是 <strong>new()</strong>（和 default）。写反会报 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CS0401</code>。
        </p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>三个高频编译错误：① 无约束时写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new T()</code> → <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CS0304</code>，必须加 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new()</code>；② 无约束时对 T 做 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">a + b</code>（哪怕 T 最终是 int）→ <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CS0019</code>，因为编译器只看约束；③ <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new()</code> 没放最后 → <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">CS0401</code>。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">class</code> 和 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">struct</code> 不能同时写。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>约束<strong>按需最小化</strong>——只需要能比较就约束 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IComparable&lt;T&gt;</code>，不要为了省事乱加 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">new()</code>；需要算术运算时，.NET 7+ 可以用<strong>静态抽象接口</strong>约束，例如 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">where T : INumber&lt;T&gt;</code>（或更细的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IAdditionOperators&lt;T, T, T&gt;</code>），这比按类型写多个重载优雅得多。</p>
        </aside>
      </section>

      <!-- 5. 协变与逆变 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          协变与逆变 out / in
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          有了继承，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code> 是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code> 的子类型。那 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;string&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;object&gt;</code> 之间有没有子类型关系？C# 的答案是：<strong>看 T 只进还是只出</strong>。在泛型接口/委托的类型参数上标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">out</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">in</code> 来声明变型：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>协变 covariant（out T）</strong>：T 只出现在<strong>输出位置</strong>（返回值、只读枚举）。子类型关系<strong>同向</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;string&gt;</code> 可以当 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;object&gt;</code> 用（「一串苹果」当然也是「一串水果」）。代表：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;out T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;out T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;out TResult&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IAsyncEnumerable&lt;out T&gt;</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>逆变 contravariant（in T）</strong>：T 只出现在<strong>输入位置</strong>（方法参数）。子类型关系<strong>反向</strong>——<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IComparer&lt;object&gt;</code> 可以当 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IComparer&lt;string&gt;</code> 用（「任何水果都能比较」的机器，拿来比较苹果当然也行）。代表：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IComparer&lt;in T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEqualityComparer&lt;in T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action&lt;in T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Predicate&lt;in T&gt;</code>。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="varianceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="varianceOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">变型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方向</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IEnumerable&lt;out T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">协变</td>
                <td class="px-4 py-2 border border-slate-200">子 → 父</td>
                <td class="px-4 py-2 border border-slate-200">只读出 T，不会写入错误类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IComparer&lt;in T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">逆变</td>
                <td class="px-4 py-2 border border-slate-200">父 → 子</td>
                <td class="px-4 py-2 border border-slate-200">只传入 T，能处理更宽泛类型就能处理更具体类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">List&lt;T&gt; / IList&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">不变 invariant</td>
                <td class="px-4 py-2 border border-slate-200">无</td>
                <td class="px-4 py-2 border border-slate-200">既读又写，写入会破坏类型安全</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">IReadOnlyList&lt;out T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">协变</td>
                <td class="px-4 py-2 border border-slate-200">子 → 父</td>
                <td class="px-4 py-2 border border-slate-200">只读视图，没有 Add 方法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Action&lt;in T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">逆变</td>
                <td class="px-4 py-2 border border-slate-200">父 → 子</td>
                <td class="px-4 py-2 border border-slate-200">T 只作为参数传入</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Func&lt;out TResult&gt;</td>
                <td class="px-4 py-2 border border-slate-200">协变</td>
                <td class="px-4 py-2 border border-slate-200">子 → 父</td>
                <td class="px-4 py-2 border border-slate-200">TResult 只作为返回值</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><strong>List&lt;T&gt; 是不变的</strong>：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">List&lt;object&gt; list = new List&lt;string&gt;();</code> 直接编译报错。否则接着写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">list.Add(123)</code> 就绕过了类型检查。顺便一提，<strong>数组</strong>在 C# 中历史性地支持协变（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">object[] arr = new string[1]; arr[0] = 123;</code> 能编译），但运行时会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ArrayTypeMismatchException</code>——这是个著名的历史漏洞，新代码优先用泛型集合。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">out</code> / <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">in</code> 只能标在接口和委托的类型参数上，不能标在类上（<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">class Box&lt;out T&gt;</code> 是语法错误）；编译器会按位置严格校验——标了 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">out</code> 的 T 不能出现在参数位置，标了 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">in</code> 的不能出现在返回值。API 设计上，<strong>只读返回值尽量声明成 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code> 或 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code></strong>，调用方就能享受协变的便利。</p>
        </aside>
      </section>

      <!-- 6. 泛型集合底层 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          泛型集合底层
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么泛型集合又快又省内存？打开 BCL 源码看看：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 本质上就是<strong>一个会自动扩容的数组</strong>——字段是一个真正的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T[] _items</code>、一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int _size</code>，以及用于检测并发修改的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_version</code>。因为数组元素类型就是 T，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;int&gt;</code> 的底层就是一个连续的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[]</code>，<strong>完全没有装箱</strong>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Count 与 Capacity</strong>：Count 是实际元素个数；Capacity 是底层数组长度。Add 时若 Count == Capacity，就申请一个<strong>翻倍</strong>的新数组并把旧数据拷过去——所以 Add 的平均复杂度是 O(1)，但偶尔会有一次 O(n) 扩容。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>索引 O(1)</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">list[i]</code> 就是数组下标；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Insert/RemoveAt</code> 要挪动后面所有元素，是 O(n)。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Dictionary&lt;K,V&gt; 的骨架</strong>：内部是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[] _buckets</code>（桶）加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Entry[] _entries</code>（条目，存 hashCode、next 链、key、value）。查找时先算 key 的哈希 → 定位桶 → 沿着冲突链比较 key，平均 O(1)。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="collectionCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="collectionOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ArrayList（旧·非泛型）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">List&lt;T&gt;（泛型）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">元素存储</td>
                <td class="px-4 py-2 border border-slate-200">object[]，值类型全部装箱</td>
                <td class="px-4 py-2 border border-slate-200">T[]，值类型原地存储</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">类型检查</td>
                <td class="px-4 py-2 border border-slate-200">运行时强转才发现错误</td>
                <td class="px-4 py-2 border border-slate-200">编译期就报错</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">内存与 GC</td>
                <td class="px-4 py-2 border border-slate-200">每个 int 额外一个堆对象</td>
                <td class="px-4 py-2 border border-slate-200">连续内存，无额外对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">遍历速度</td>
                <td class="px-4 py-2 border border-slate-200">每步拆箱</td>
                <td class="px-4 py-2 border border-slate-200">直接读数组</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>Dictionary 有两个坑：① key <strong>不能为 null</strong>（会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ArgumentNullException</code>）；② 用索引器 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">dict[key]</code> 读不存在的 key 会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">KeyNotFoundException</code>，不确定存在时请用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TryGetValue</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">GetValueOrDefault</code>，一次查找同时得到结果与状态，也避免「先 ContainsKey 再索引」查两遍。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>已知数量时用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">new List&lt;T&gt;(capacity)</code> 预分配，能省掉多次扩容与数组拷贝；去重场景用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">HashSet&lt;T&gt;</code>（平均 O(1) 的 Contains），键值映射用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Dictionary&lt;K,V&gt;</code>，别再手写线性查找。</p>
        </aside>
      </section>

      <!-- 7. 类型擦除 vs 具体化 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          类型擦除 vs 具体化：C# / Java / Go 对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同样叫「泛型」，各语言的实现策略完全不同，这直接决定了运行时能做什么：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Java：类型擦除（Type Erasure）</strong>。编译后 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;String&gt;</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;Integer&gt;</code> 都变成同一个原始类型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List</code>，类型参数被擦掉了。所以 Java 里不能 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new T[]</code>、不能 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">instanceof List&lt;String&gt;</code>、不能按泛型类型重载。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>C#：具体化（Reification）</strong>。CLR 在运行时真实保留类型实参：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof(List&lt;int&gt;)</code> 与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof(List&lt;string&gt;)</code> 是两个不同的 Type 对象；可以用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof(T)</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new T[n]</code>、反射、泛型静态字段。JIT 对值类型生成专门代码，对引用类型共享代码。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Go：GC shape stenciling + 字典</strong>（1.18+，部分具体化）。同一个 GC 形状的类型实参共享一份编译后代码，通过隐藏的字典（dictionary）传递类型相关的操作；运行时反射能看到泛型实例的类型实参。<strong>比 Java 强，但不像 C# 那样为每个封闭类型生成独立的运行时类型标识。</strong></span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="reificationCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="reificationOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力 / 特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#（CLR）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Java（JVM）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">运行时类型信息</td>
                <td class="px-4 py-2 border border-slate-200">完整保留（具体化）</td>
                <td class="px-4 py-2 border border-slate-200">被擦除</td>
                <td class="px-4 py-2 border border-slate-200">部分保留（GC shape + 字典）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">typeof(T) / 反射</td>
                <td class="px-4 py-2 border border-slate-200">可以</td>
                <td class="px-4 py-2 border border-slate-200">只能拿到原始类型</td>
                <td class="px-4 py-2 border border-slate-200">可以（reflect 看到实参）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">值类型性能</td>
                <td class="px-4 py-2 border border-slate-200">不装箱，JIT 特化</td>
                <td class="px-4 py-2 border border-slate-200">必须装箱（List&lt;Integer&gt;）</td>
                <td class="px-4 py-2 border border-slate-200">部分特化，无装箱依赖</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">泛型静态成员</td>
                <td class="px-4 py-2 border border-slate-200">每个封闭类型各一份</td>
                <td class="px-4 py-2 border border-slate-200">不存在</td>
                <td class="px-4 py-2 border border-slate-200">泛型类型不能有静态字段</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">型变（协变/逆变）</td>
                <td class="px-4 py-2 border border-slate-200">支持 out/in</td>
                <td class="px-4 py-2 border border-slate-200">支持通配符 ? extends / ? super</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">运算符 / 方法重载</td>
                <td class="px-4 py-2 border border-slate-200">泛型方法可带类型参数</td>
                <td class="px-4 py-2 border border-slate-200">泛型方法可带类型参数</td>
                <td class="px-4 py-2 border border-slate-200">方法不能额外声明类型参数</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          写 Go 后端时，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">generics</code> 主要用在容器与工具函数：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">slices.Map[T, U]</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">maps.Keys[K, V]</code>、自己封装的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Cache[K comparable, V any]</code>。但 Go 的约束是「接口类型集」，没有 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">where T : class, new()</code> 这种「可 new、可 null」的运行时约束；Go 也不能给泛型类型写静态方法/静态字段。C# 的泛型则深度融入了运行时（反射、序列化、DI、EF Core 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">DbSet&lt;Order&gt;</code>），这是两者生态差异的根源。
          </p>
        </aside>
      </section>

      <!-- 8. 泛型默认值 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          泛型默认值 default(T)
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在泛型代码里，<strong>不能直接把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code> 赋给无约束的 T</strong>（编译器报 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CS0403</code>），因为 T 可能被替换成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code> 这样的值类型。C# 的通用写法是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">default(T)</code>（C# 7.1+ 可简写为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">default</code>）：引用类型得到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>，值类型得到「全零」默认值（int 是 0，bool 是 false，struct 的所有字段都是各自默认值）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="defaultValueCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="defaultValueOutput" title="📟 Terminal" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">default 的值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">default(T) / default</td>
                <td class="px-4 py-2 border border-slate-200">任意类型 T 的零值</td>
                <td class="px-4 py-2 border border-slate-200">值类型零值 / 引用类型 null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">T? with where T : struct</td>
                <td class="px-4 py-2 border border-slate-200">可空值类型 Nullable&lt;T&gt;</td>
                <td class="px-4 py-2 border border-slate-200">null（可以区分「没有值」）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">T? with where T : class</td>
                <td class="px-4 py-2 border border-slate-200">可空引用类型标注</td>
                <td class="px-4 py-2 border border-slate-200">null，编译器会提醒判空</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">T? without constraint</td>
                <td class="px-4 py-2 border border-slate-200">可空标注（不是 Nullable&lt;T&gt;）</td>
                <td class="px-4 py-2 border border-slate-200">C# 9+ 只影响 null 分析，运行时仍是 T</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">default(T)</code> 是「兜底值」，容易和合法数据混淆：上面的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">FindOrDefault</code> 返回 0 时，你分不清是「找到了值为 0 的元素」还是「根本没找到」。API 设计时优先用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">bool TryGetXxx(out T value)</code>、可空返回（引用类型用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">T?</code>，值类型加 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">where T : struct</code> 后用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">T?</code>），或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Result&lt;T&gt;</code> 这类显式结果类型。还要注意：无约束的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">T?</code> <strong>不等于</strong> <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Nullable&lt;T&gt;</code>，别指望用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">hasValue</code> 判断。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>无约束泛型里也可以用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">EqualityComparer&lt;T&gt;.Default</code> 来比较两个 T（它会自动对值类型用值相等、对引用类型用 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Equals</code>），这比直接写 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">a == b</code> 靠谱得多——无约束的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">==</code> 编译不过，<code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">where T : class</code> 下的 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">==</code> 则只是引用比较。</p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面几节容易踩的编译错误集中列一遍，下面这段<strong>只展示错误写法与修正，不要直接运行</strong>（每一行注释都标了编译器会报的错误码）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="CompileErrors.cs（仅示意）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>无约束 T 不能直接比较</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (a == b)</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a.Equals(b)</code> 看似能写，前者在无约束下编译失败，后者可能陷入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">==</code> 的引用语义；统一用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EqualityComparer&lt;T&gt;.Default.Equals(a, b)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>泛型静态字段按封闭类型隔离</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Counter&lt;int&gt;.Count</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Counter&lt;string&gt;.Count</code> 是两份独立变量（第 7 节示例可见）。如果想缓存「每个类型一份」的元数据，这反而是特性（如序列化器缓存、泛型单例）；如果以为所有 T 共享一份，就会出 bug。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>别把泛型当万能参数</strong>：一个方法既需要 T 又有 4 个类型参数、约束写满三行，往往说明抽象层次不对——考虑拆成接口或基类，让类型参数只出现在真正需要「同一类型进出」的地方。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>公共 API 用接口约束而非具体类</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">where T : IComparable&lt;T&gt;</code> 比 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">where T : SomeBaseClass</code> 更灵活，注入测试替身也更容易。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 数值泛型用 .NET 7+ 的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">INumber&lt;T&gt;</code> / 运算符接口，不再复制粘贴 int、double 重载；② 集合参数尽量声明为 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;T&gt;</code> / <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code> 而不是具体 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>；③ 命名参数用有意义的名字：<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TKey</code>、<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TValue</code>、<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TResult</code>、<code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">TEntity</code>，而不是一堆 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">T1, T2</code>。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          泛型是 C# 类型系统的核心拼图：它把「类型」也变成可复用的参数，让同一份容器/算法/接口在编译期就获得完整类型检查，同时避免装箱并把类型信息保留到运行时。下一节的<strong>委托与事件</strong>会继续使用泛型——你会看到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Action&lt;in T&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Func&lt;out TResult&gt;</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EventHandler&lt;TEventArgs&gt;</code> 全都是泛型 + 型变的实战应用。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>泛型三件套</strong>：泛型类 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Box&lt;T&gt;</code>、泛型方法 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Max&lt;T&gt;()</code>、泛型接口 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IRepository&lt;T&gt;</code>；类型实参由编译器推断，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var</code> 不能替构造函数推断。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>约束是能力声明</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class / struct / new() / 基类 / 接口 / notnull / unmanaged</code>；分类约束在前，接口居中，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new()</code> 最后；约束要最小化。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>型变看进出</strong>：只出用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">out</code>（协变：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;out T&gt;</code>），只进用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">in</code>（逆变：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IComparer&lt;in T&gt;</code>），又进又出不变（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>底层</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> = 翻倍扩容的数组；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;K,V&gt;</code> = 哈希桶 + 条目链；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryGetValue</code> 一次查找更安全。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>运行时</strong>：C# 泛型<strong>具体化</strong>（typeof、反射、静态字段独立、JIT 特化），Java <strong>类型擦除</strong>，Go 介于两者之间（GC shape + 字典，无 out/in 型变）；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">default(T)</code> 给零值/ null，但慎用兜底值表达「没找到」。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 自测清单：</strong>① 能说清 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">object</code> 容器相比 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">Box&lt;T&gt;</code> 的 3 个劣势吗？② 能写出一个带 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">where T : class, IEntity, new()</code> 的仓储并说明每个约束的作用吗？③ 能解释为什么 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">IEnumerable&lt;out T&gt;</code> 可以协变而 <code class="bg-blue-100 text-blue-700 px-1 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 不行吗？④ 能说出 C# 和 Java 泛型在运行时的一个关键差异吗？全部答上来，这一节就过关了。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-3-2-nullable'" text="← 上一节：可空类型与 null 安全" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-4-delegates'" text="下一节：委托与事件 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要泛型" },
  { id: "sec-2", name: "泛型类与类型参数 T" },
  { id: "sec-3", name: "泛型方法与泛型接口" },
  { id: "sec-4", name: "泛型约束 where" },
  { id: "sec-5", name: "协变与逆变 out/in" },
  { id: "sec-6", name: "泛型集合底层" },
  { id: "sec-7", name: "类型擦除 vs 具体化" },
  { id: "sec-8", name: "泛型默认值 default(T)" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const whyCode = `// 没有泛型的世界：所有东西都装进 object
object legacy = 42;
try
{
    string s = (string)legacy;   // 编译通过：object 可以强转为任何类型
    Console.WriteLine(s);
}
catch (InvalidCastException)
{
    Console.WriteLine("❌ 运行时才报错：InvalidCastException");
}

// 非泛型集合 ArrayList 存的都是 object：值类型被装箱，取出要拆箱 + 强转
var scores = new System.Collections.ArrayList { 90, 85, 77 };
int total = 0;
foreach (object item in scores)
{
    total += (int)item;   // 如果某天有人塞进 "缺考"，这里运行时才炸
}
Console.WriteLine($"总分: {total}");`

const whyOutput = `$ dotnet run
❌ 运行时才报错：InvalidCastException
总分: 252`

const boxCode = `var intBox = new Box<int>(42);
var strBox = new Box<string>("hello");
Console.WriteLine(intBox);
Console.WriteLine(strBox);

var price = new Pair<string, decimal>("苹果", 3.5m);
Console.WriteLine(price);
Console.WriteLine($"价格 + 1.5 = {price.Value + 1.5m}");

// ===== 类型定义（顶级语句必须写在类型声明之前）=====
class Box<T>
{
    public T Value { get; set; }
    public Box(T value) => Value = value;
    public override string ToString() => $"Box<{typeof(T).Name}>({Value})";
}

class Pair<TKey, TValue>
{
    public TKey Key { get; }
    public TValue Value { get; }
    public Pair(TKey key, TValue value) => (Key, Value) = (key, value);
    public override string ToString() => $"[{Key}] = {Value}";
}`

const boxOutput = `$ dotnet run
Box<Int32>(42)
Box<String>(hello)
[苹果] = 3.5
价格 + 1.5 = 5.0`

const genericMethodCode = `// ===== 局部函数 =====
static T Max<T>(T a, T b) where T : IComparable<T>
    => a.CompareTo(b) >= 0 ? a : b;

static void Swap<T>(ref T a, ref T b)
    => (a, b) = (b, a);

// 泛型方法：编译器根据实参推断 T，无需显式写 <int>
Console.WriteLine($"Max(3, 9) = {Max(3, 9)}");
var bigger = Max("apple", "banana");
Console.WriteLine($"Max(apple, banana) = {bigger}");

string x = "A", y = "B";
Console.WriteLine($"交换前: x={x}, y={y}");
Swap(ref x, ref y);
Console.WriteLine($"交换后: x={x}, y={y}");

// 泛型接口：同一份仓储代码适配任意元素类型
IRepository<string> fruits = new MemoryRepository<string>();
fruits.Add("苹果");
fruits.Add("香蕉");
Console.WriteLine($"仓库里有 {fruits.Count} 个: {string.Join(", ", fruits.GetAll())}");

IRepository<int> numbers = new MemoryRepository<int>();
numbers.Add(10);
numbers.Add(20);
numbers.Add(30);
Console.WriteLine($"整数仓库求和: {numbers.GetAll().Sum()}");

// ===== 泛型接口与实现 =====
interface IRepository<T>
{
    void Add(T item);
    IReadOnlyList<T> GetAll();
    int Count { get; }
}

class MemoryRepository<T> : IRepository<T>
{
    private readonly List<T> _items = new();
    public int Count => _items.Count;
    public void Add(T item) => _items.Add(item);
    public IReadOnlyList<T> GetAll() => _items;
}`

const genericMethodOutput = `$ dotnet run
Max(3, 9) = 9
Max(apple, banana) = banana
交换前: x=A, y=B
交换后: x=B, y=A
仓库里有 2 个: 苹果, 香蕉
整数仓库求和: 60`

const constraintCode = `var products = new Repository<Product>();
var p = products.Create(1, x => { x.Name = "机械键盘"; x.Price = 399m; });
Console.WriteLine($"商品 #{p.Id}: {p.Name} ¥{p.Price}");

var orders = new Repository<Order>();
var o = orders.Create(7, x => { x.Customer = "张三"; });
Console.WriteLine($"订单 #{o.Id}: {o.Customer}");

var missing = products.GetById(999);
Console.WriteLine($"查询不存在商品: {(missing is null ? "null" : missing.Name)}");

// 对比：值类型不满足 class 约束，下面这行编译报错 CS0452
// var wrong = new Repository<int>();

// ===== 类型定义 =====
interface IEntity
{
    int Id { get; set; }
}

class Product : IEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
}

class Order : IEntity
{
    public int Id { get; set; }
    public string Customer { get; set; } = "";
}

// 多个约束叠加：class（引用类型）+ IEntity + new()（可无参构造）
class Repository<T> where T : class, IEntity, new()
{
    private readonly Dictionary<int, T> _store = new();

    // Action<T> 是内置委托，下一节会详细讲；这里先当成「配置回调」
    public T Create(int id, Action<T> configure)
    {
        var entity = new T { Id = id };   // 没有 new() 约束就写不了 new T()
        configure(entity);
        _store[id] = entity;
        return entity;
    }

    public T? GetById(int id)
        => _store.TryGetValue(id, out var entity) ? entity : null;
}`

const constraintOutput = `$ dotnet run
商品 #1: 机械键盘 ¥399
订单 #7: 张三
查询不存在商品: null`

const varianceCode = `// 协变 out T：只「产出」T 的接口，可以把 IEnumerable<string> 当 IEnumerable<object> 用
IEnumerable<object> objects = new List<string> { "a", "b" };
Console.WriteLine($"协变: 遍历 IEnumerable<object> 得到 {objects.Count()} 个元素");

// 逆变 in T：只「消费」T 的接口，可以把 IComparer<object> 当 IComparer<string> 用
IComparer<object> objectComparer = Comparer<object>.Default;
IComparer<string> stringComparer = objectComparer;
Console.WriteLine($"逆变: 比较 apple 与 apple = {stringComparer.Compare("apple", "apple")}");

// Action<in T> 逆变：能处理 object 的方法，当然也能处理 string
Action<object> printAny = o => Console.WriteLine($"收到: {o}");
Action<string> printString = printAny;
printString("逆变成功");

// Func<out T> 协变：返回 string 的方法，可以当返回 object 的方法用
Func<string> getString = () => "hello";
Func<object> getObject = getString;
Console.WriteLine($"协变返回值: {getObject()}");

// 为什么 List<T> 不能协变？如果可以，下面两行就能写：
// List<object> list = new List<string>();
// list.Add(123);          // 往 List<string> 里塞了 int —— 类型安全崩了`

const varianceOutput = `$ dotnet run
协变: 遍历 IEnumerable<object> 得到 2 个元素
逆变: 比较 apple 与 apple = 0
收到: 逆变成功
协变返回值: hello`

const collectionCode = `// List<T>：内部就是一个会自动扩容的 T[] 数组
var list = new List<int>(2);
Console.WriteLine($"初始 Count={list.Count}, Capacity={list.Capacity}");        // 0, 2
list.Add(10);
list.Add(20);
Console.WriteLine($"加 2 个 Count={list.Count}, Capacity={list.Capacity}");      // 2, 2
list.Add(30);   // 第 3 个元素超出容量 → 申请翻倍的新数组，把旧元素拷过去
Console.WriteLine($"加第 3 个后 Count={list.Count}, Capacity={list.Capacity}"); // 3, 4

// Dictionary<TKey, TValue>：哈希桶 + 条目数组，平均 O(1) 查找
var stock = new Dictionary<string, int>();
stock["apple"] = 3;
stock["banana"] = 5;
Console.WriteLine($"字典 Count={stock.Count}, banana={stock["banana"]}");

// 推荐写法：TryGetValue 一次查找同时拿到「是否存在」和「值」
if (stock.TryGetValue("orange", out int orangeCount))
    Console.WriteLine($"orange 有 {orangeCount} 个");
else
    Console.WriteLine("orange 不在字典里（没有抛异常）");

// 对比 ArrayList：同样的数据，List<int> 不会装箱
var generic = new List<int> { 90, 85, 77 };
Console.WriteLine($"List<int> 求和: {generic.Sum()}");`

const collectionOutput = `$ dotnet run
初始 Count=0, Capacity=2
加 2 个 Count=2, Capacity=2
加第 3 个后 Count=3, Capacity=4
字典 Count=2, banana=5
orange 不在字典里（没有抛异常）
List<int> 求和: 252`

const reificationCode = `// C# 泛型是「具体化」的：运行时会为不同的类型实参生成不同的真实类型
Console.WriteLine($"List<int> 与 List<string> 是同一类型吗: {typeof(List<int>) == typeof(List<string>)}");
Console.WriteLine($"List<> 是开放泛型定义吗: {typeof(List<>).IsGenericTypeDefinition}");
Console.WriteLine($"List<int> 是已构造的封闭类型吗: {typeof(List<int>).IsConstructedGenericType}");
Console.WriteLine($"typeof(T) 在运行时可用: {typeof(Dictionary<string, int>).GetGenericArguments()[1].Name}");

// 每个封闭泛型类型的静态字段互相独立
Counter<int>.Count++;
Counter<int>.Count++;
Counter<string>.Count++;
Console.WriteLine($"Counter<int>.Count = {Counter<int>.Count}");       // 2
Console.WriteLine($"Counter<string>.Count = {Counter<string>.Count}"); // 1

// 泛型类型作为运行时类型，可用于反射 / DI / 序列化
var type = typeof(List<int>);
Console.WriteLine($"元素类型: {type.GetGenericArguments()[0].Name}, 是否值类型元素: {type.GetGenericArguments()[0].IsValueType}");

class Counter<T>
{
    public static int Count;   // 每个封闭类型各有一份，互不共享
}`

const reificationOutput = `$ dotnet run
List<int> 与 List<string> 是同一类型吗: False
List<> 是开放泛型定义吗: True
List<int> 是已构造的封闭类型吗: True
typeof(T) 在运行时可用: Int32
Counter<int>.Count = 2
Counter<string>.Count = 1
元素类型: Int32, 是否值类型元素: True`

const defaultValueCode = `// ===== 局部函数 =====
static T FindOrDefault<T>(T[] items, Func<T, bool> match)
{
    foreach (var item in items)
    {
        if (match(item)) return item;
    }
    return default!;   // default(T)：引用类型 = null，值类型 = 零值
}

static void ShowDefault<T>() where T : struct
    => Console.WriteLine($"结构体 {typeof(T).Name} 的默认值 = {default(T)}");

// 值类型默认值
ShowDefault<int>();      // 0
ShowDefault<bool>();     // False
ShowDefault<double>();   // 0

// 引用类型默认值：null
string? s = default(string);
Console.WriteLine($"string 默认值 is null: {s is null}");

// 泛型方法里的默认值：找不到返回 0 / null
int[] nums = { 3, 8, 5 };
int found = FindOrDefault(nums, n => n > 10);
Console.WriteLine($"没找到 int 时得到: {found}");   // 0

string[] names = { "Tom", "Jerry" };
string? missing = FindOrDefault(names, n => n == "Spike");
Console.WriteLine($"没找到 string 时得到: {(missing is null ? "null" : missing)}");

// 数组元素也是默认值初始化
int[] empty = new int[3];
Console.WriteLine($"int[3] 的元素默认值: {empty[0]}, {empty[1]}, {empty[2]}");`

const defaultValueOutput = `$ dotnet run
结构体 Int32 的默认值 = 0
结构体 Boolean 的默认值 = False
结构体 Double 的默认值 = 0
string 默认值 is null: True
没找到 int 时得到: 0
没找到 string 时得到: null
int[3] 的元素默认值: 0, 0, 0`

const errorCode = `// ❌ 错误 1：无约束的 T 不能做算术
// CS0019: Operator '+' cannot be applied to operands of type 'T' and 'T'
static T Add<T>(T a, T b) => a + b;

// ✅ 修复：用静态抽象接口约束（.NET 7+）
static T Add2<T>(T a, T b) where T : System.Numerics.IAdditionOperators<T, T, T>
    => a + b;

// ❌ 错误 2：没有 new() 约束不能 new T()
// CS0304: Cannot create an instance of the variable type 'T'
static T Create<T>() => new T();

// ✅ 修复
static T Create2<T>() where T : new() => new T();

// ❌ 错误 3：null 不能赋给无约束的 T（T 可能是值类型）
// CS0403: Cannot convert null to type parameter 'T'
static T Empty<T>() => null;

// ✅ 修复
static T Empty2<T>() => default!;

// ❌ 错误 4：List<T> 不变，string 不能直接赋给 object 的 List
// CS0029: Cannot implicitly convert type 'List<string>' to 'List<object>'
// List<object> bad = new List<string>();

// ✅ 修复：只读场景用协变的 IReadOnlyList<out T>
IReadOnlyList<object> good = new List<string>();

// ❌ 错误 5：约束顺序错误，new() 必须放在最后
// CS0401: The new() constraint must be the last constraint specified
class Repo<T> where T : new(), class { }

// ✅ 修复：分类约束在前，接口居中，new() 最后
class Repo2<T> where T : class, new() { }`
</script>

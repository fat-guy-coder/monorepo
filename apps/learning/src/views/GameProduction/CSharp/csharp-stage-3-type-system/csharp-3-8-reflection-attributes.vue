<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🏷️ 特性与反射</h1>
          <p class="text-sm text-slate-500 mt-1">
            Attribute 声明元数据，Reflection 运行时读取与调用：理解 DI、JSON 序列化、Web 框架与 ORM 的自动装配原理
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段3 · 第8节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 特性与反射是什么 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          特性与反射：一对搭档
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          你在现代框架里已经见过无数「贴标签就能生效」的写法：给控制器方法贴 <code>[HttpGet("/users")]</code> 就变成路由，
          给属性贴 <code>[Required]</code> 就参与校验，给类贴 <code>[Service]</code> 就自动注册进容器。
          这背后是 C# 的两个基础能力：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">什么时候起作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>特性（Attribute）</strong></td>
                <td class="px-4 py-2 border border-slate-200">贴在类型、成员、程序集上的<strong>声明式元数据</strong>，本质是一个继承 <code>Attribute</code> 的类</td>
                <td class="px-4 py-2 border border-slate-200">编译期写入程序集元数据；<strong>本身不会执行任何逻辑</strong></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>反射（Reflection）</strong></td>
                <td class="px-4 py-2 border border-slate-200">运行期检查程序集、类型、成员的 API：读取元数据、读特性、创建对象、调用方法</td>
                <td class="px-4 py-2 border border-slate-200">程序运行时由你的代码或框架主动调用</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一句话总结：<strong>特性负责「贴标签」，反射负责「读标签并采取行动」</strong>。
          只贴特性不写读取逻辑，它不会产生任何效果；反过来，反射也可以在没有特性的情况下按名字查找成员、动态调用方法。
          两者组合起来，就构成了 C# 框架「自动发现 + 自动装配」的地基。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TypeScript / NestJS 的装饰器（<code>@Controller()</code>、<code>@Injectable()</code>、<code>@Get(':id')</code>）配合 <code>reflect-metadata</code> 做的事情几乎一样：
            <code>@Expose({ name: 'id' })</code>（class-transformer）对应 C# 的 <code>[JsonPropertyName("id")]</code>；
            class-validator 的 <code>@IsEmail()</code> 对应 DataAnnotations 的 <code>[EmailAddress]</code>。
            区别是 C# 的特性是语言与运行时的一等公民，编译期就写进元数据，不依赖实验性装饰器或额外 polyfill。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里最接近的组合是 <strong>struct tag + <code>reflect</code> 包</strong>：<code>type User struct { Name string `json:"name" validate:"required"` }</code>，
            <code>encoding/json</code> 在序列化时通过 <code>reflect.TypeOf</code> / <code>Field.Tag.Get("json")</code> 读取标签。
            区别在于 Go 的 tag 只是字符串，拼错了运行期才知道；C# 的特性是<strong>强类型类</strong>，构造参数类型在编译期就会检查。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            特性像行李箱上的标签（「易碎」「加急」「北京」），贴标签本身不会让行李移动；
            反射像机场分拣系统里的扫描仪——它读取标签、识别箱子形状（类型/属性），然后决定把箱子送上传送带、交给哪个航班（创建对象、调用方法）。
            没有扫描仪，标签只是装饰；没有标签，扫描仪只能靠人工规则分拣。
          </p>
        </aside>
      </section>

      <!-- 2. 内置特性与使用 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          内置特性与使用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 自带大量特性，覆盖编译提示、JSON 序列化、数据校验、调试器显示、测试框架等场景。
          使用特性时用方括号包裹，名字末尾的 <code>Attribute</code> 后缀<strong>可以省略</strong>（<code>[Obsolete]</code> 就是 <code>ObsoleteAttribute</code>），
          参数可以是位置参数（对应构造函数）或命名参数（对应可写属性）：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">所在命名空间 / 包</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Obsolete("请改用 NewMethod")]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>System</code>（内置）</td>
                <td class="px-4 py-2 border border-slate-200">标记过时成员，调用处产生编译警告 CS0618；<code>error: true</code> 时变成编译错误 CS0619</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[JsonPropertyName("id")]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>System.Text.Json.Serialization</code></td>
                <td class="px-4 py-2 border border-slate-200">指定 JSON 序列化/反序列化时使用的字段名；配套 <code>[JsonIgnore]</code> 忽略字段</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Required]</code> / <code>[Range(1,120)]</code> / <code>[MaxLength(20)]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>System.ComponentModel.DataAnnotations</code></td>
                <td class="px-4 py-2 border border-slate-200">声明校验规则，由 ASP.NET Core 模型绑定或 <code>Validator</code> 读取执行</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Flags]</code> / <code>[Serializable]</code> / <code>[DebuggerDisplay]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>System</code> / <code>System.Diagnostics</code></td>
                <td class="px-4 py-2 border border-slate-200">枚举位标志、可序列化标记、调试器展示格式</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[ApiController]</code> / <code>[HttpGet]</code> / <code>[Route]</code> / <code>[Authorize]</code></td>
                <td class="px-4 py-2 border border-slate-200">ASP.NET Core</td>
                <td class="px-4 py-2 border border-slate-200">Web 框架据此发现控制器、生成路由、执行鉴权</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Fact]</code> / <code>[Theory]</code></td>
                <td class="px-4 py-2 border border-slate-200">xUnit</td>
                <td class="px-4 py-2 border border-slate-200">测试框架扫描程序集，把所有带该特性的方法当成测试用例执行</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的例子同时使用 <code>[JsonPropertyName]</code>、<code>[Required]</code>、<code>[Range]</code>、<code>[Obsolete]</code>，
          然后用反射读出每个属性上的特性信息：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeBuiltInAttributes" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBuiltInAttributes" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          可以看到：<code>JsonSerializer.Serialize</code> 读取了 <code>[JsonPropertyName]</code> 并忽略了 <code>[JsonIgnore]</code> 的属性；
          而我们的反射循环读出了 <code>id</code> / <code>name</code> / <code>age</code> 这些元数据。
          <code>[Required]</code> 在这里<strong>不会自动校验</strong>——它只是被读出来了，只有交给校验器（如 <code>Validator.TryValidateObject</code> 或 ASP.NET Core 模型绑定）时才会真正执行检查。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            特性是<strong>被动元数据</strong>，贴上去不等于会执行。<code>[Required]</code> 不会拦截你的赋值，<code>[Obsolete]</code> 也不会阻止运行期调用它
            （编译警告只在直接写代码调用时出现，反射调用完全绕开警告）。想让特性生效，必须有对应框架/校验器去读取它。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            方括号里可以叠放多个特性（<code>[JsonPropertyName("id")][Required]</code>），也可以用带目标前缀的写法指定贴在哪里：
            <code>[return: NotNull]</code> 作用于返回值，<code>[assembly: InternalsVisibleTo("Tests")]</code> 作用于整个程序集。
            特性类即使叫 <code>ExportColumnAttribute</code>，使用时写 <code>[ExportColumn]</code> 即可。
          </p>
        </aside>
      </section>

      <!-- 3. 自定义特性 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          自定义特性：构造函数参数与 AttributeTargets
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          自定义特性就是一个继承 <code>System.Attribute</code> 的类，约定类名以 <code>Attribute</code> 结尾。
          通常还会用 <code>[AttributeUsage]</code> 声明它<strong>能贴在哪里</strong>、<strong>能否重复贴</strong>、<strong>是否可被继承</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>构造函数参数</strong>：在特性用法的括号里按位置传入，如 <code>[ExportColumn("订单号")]</code>。参数必须是<strong>编译期常量</strong>：基本类型、<code>string</code>、<code>Type</code>、<code>enum</code> 及它们的数组（不支持 <code>decimal</code>、可空类型或任意对象）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>命名参数</strong>：在方括号里用 <code>属性名 = 值</code> 给特性的可写属性赋值，如 <code>[ExportColumn("订单号", Order = 1)]</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>AttributeTargets</strong>：枚举位标志，指定可应用目标，如 <code>Property | Field</code>、<code>Class</code>、<code>Method</code>、<code>Parameter</code>、<code>Assembly</code>、<code>All</code>。贴错位置会在编译期报错 CS0592。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>AllowMultiple</strong>：是否可以同一目标贴多个；<strong>Inherited</strong>：派生类/重写成员是否继承该特性。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实战一个「导出报表列」特性：给订单属性标注标题和顺序，再用反射按顺序拼出导出文本：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCustomAttribute" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCustomAttribute" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程拆解：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译期：编译器把 <code>[ExportColumn("订单号", Order = 1)]</code> 序列化为程序集元数据中的一条自定义特性记录（此时不运行特性构造函数）。</li>
          <li>运行期：<code>typeof(Order).GetProperties()</code> 获取 <code>Id / Amount / IsVip / InternalNote</code> 四个属性。</li>
          <li>对每个属性调用 <code>GetCustomAttribute&lt;ExportColumnAttribute&gt;()</code>，反射按元数据<strong>实例化</strong>一个特性对象并返回（没有则返回 <code>null</code>）。</li>
          <li>过滤掉没有特性的属性，按 <code>Order</code> 属性排序，再用 <code>PropertyInfo.GetValue</code> 读出运行期值。</li>
          <li>拼成 <code>标题: 值 | 标题: 值</code> 的字符串返回。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <strong>每次调用 <code>GetCustomAttribute</code> 都会 new 一个新的特性实例</strong>（构造函数会再次执行），所以不要在特性的构造函数里做有副作用的初始化，
            也不要把特性对象当成共享单例来保存状态。<code>AllowMultiple = true</code> 时，对同一目标调用 <code>GetCustomAttribute&lt;T&gt;()</code>
            会抛 <code>AmbiguousMatchException</code>，应改用 <code>GetCustomAttributes&lt;T&gt;()</code> 拿到数组。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            自定义特性类名如果不以 <code>Attribute</code> 结尾（比如直接叫 <code>ExportColumn</code>），编译器会找不到 <code>[ExportColumn]</code>（CS0246）；
            反之类名 <code>ExportColumnAttribute</code> 时，<code>[ExportColumn]</code> 和 <code>[ExportColumnAttribute]</code> 都能识别。
            另外 <code>AttributeTargets.Property</code> 的特性贴到字段（field）上会编译报错 CS0592——属性和字段是不同目标。
          </p>
        </aside>
      </section>

      <!-- 4. 反射基础：Type 与 Assembly -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          反射基础：Type 与 Assembly
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          反射的入口是 <code>System.Type</code>——它代表一个类型的运行时元数据对象（属性、方法、构造函数、特性都在它上面）。
          获取 <code>Type</code> 的常见方式：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof(T)</code>：编译期就知道类型名，类型安全、不会为 null。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj.GetType()</code>：运行期对象的<strong>精确</strong>实际类型；注意 <code>is</code> 会考虑继承，<code>GetType() == typeof(...)</code> 不会。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Type.GetType("Namespace.TypeName")</code>：按字符串查找类型，找不到返回 <code>null</code>；跨程序集时需写程序集限定名，或直接用 <code>Assembly.GetType</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Assembly.GetTypes()</code>：枚举程序集里的所有类型，是插件扫描、测试发现的基础。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>Assembly</code>（程序集）是编译产物（.dll / .exe）在运行时的表示，也是类型的容器：
          <code>typeof(X).Assembly</code> 拿到所在程序集，<code>Assembly.Load("名字")</code> 动态加载程序集，
          <code>Assembly.GetExecutingAssembly()</code> 拿到当前代码所在程序集。拿到 <code>Type</code> 后，
          <code>Activator.CreateInstance(type)</code> 可以在不知道具体类型的情况下创建一个实例：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeTypeBasics" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputTypeBasics" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <code>Activator.CreateInstance(type)</code> 要求类型有<strong>公开无参构造函数</strong>且不是抽象类：
            没有无参构造函数会抛 <code>MissingMethodException</code>，抽象类会抛 <code>MemberAccessException</code>。
            需要带参数构造时，应使用 <code>ctor.Invoke(args)</code>（<code>ConstructorInfo</code>）或
            <code>Activator.CreateInstance(type, args)</code>。另外对值类型它会创建默认值实例（如 int 的 0），不会报错。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>Type.GetType("MyApp.Order")</code> 只在<strong>调用方程序集</strong>和核心库 <code>System.Private.CoreLib</code> 里查找；
            如果类型在另一个 dll 里，要么写程序集限定名 <code>"MyApp.Order, MyApp"</code>，要么先通过
            <code>typeof(SomeTypeInThatAssembly).Assembly.GetType("MyApp.Order")</code> 拿到目标程序集再查。字符串拼错了不会报错，只会返回 <code>null</code>，务必判空。
          </p>
        </aside>
      </section>

      <!-- 5. 成员访问与动态调用 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          成员访问：GetMethods / GetProperties / Invoke
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          拿到 <code>Type</code> 后，常用成员 API 如下：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetMethods()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MethodInfo[]</code></td>
                <td class="px-4 py-2 border border-slate-200">默认返回公开实例 + 静态方法（含继承的）；<code>GetMethod("Name")</code> 按名查找，找不到返回 null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetProperties()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PropertyInfo[]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>GetValue(obj)</code> / <code>SetValue(obj, value)</code> 读取或写入属性</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetFields()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FieldInfo[]</code></td>
                <td class="px-4 py-2 border border-slate-200">字段与属性是两套 API，走的是不同元数据表</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetConstructors()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConstructorInfo[]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Invoke(args)</code> 调用构造函数创建实例（依赖注入容器的核心）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MethodInfo.Invoke(obj, args)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>object?</code></td>
                <td class="px-4 py-2 border border-slate-200">动态调用方法；实例方法传对象，静态方法传 <code>null</code>；void 返回 null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BindingFlags</code></td>
                <td class="px-4 py-2 border border-slate-200">枚举</td>
                <td class="px-4 py-2 border border-slate-200">控制查找范围：<code>Public</code> / <code>NonPublic</code> / <code>Instance</code> / <code>Static</code> / <code>DeclaredOnly</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeReflectionInvoke" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputReflectionInvoke" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行流程（以 <code>add.Invoke(calc, new object[] { 3, 4 })</code> 为例）：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译期：<code>calcType.GetMethod("Add")</code> 只是普通方法调用，参数是字符串，编译器无法检查目标类型是否真的有这个方法。</li>
          <li>运行期：反射在当前类型的方法表中按名字 + 签名查找，返回 <code>MethodInfo</code> 对象（找不到则返回 null）。</li>
          <li><code>Invoke</code> 检查传入的参数个数与类型是否匹配；把 <code>object[]</code> 里的 3 和 4 传给 <code>Add</code>。</li>
          <li>方法内部如果抛出异常，反射<strong>不会直接抛出原异常</strong>，而是包装成 <code>TargetInvocationException</code> 抛出，原异常在 <code>InnerException</code> 里。</li>
          <li>返回值再装箱成 <code>object</code> 返回给调用方（这里打印出 7）。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            两个高频坑：<br/>
            1) <code>Invoke</code> 内部抛出的异常总是被 <code>TargetInvocationException</code> 包裹，只 catch 原始异常类型（如 <code>DivideByZeroException</code>）是抓不到的，
            需要 catch <code>TargetInvocationException</code> 后查看 <code>ex.InnerException</code>；<br/>
            2) <code>GetMethod("Foo")</code> 在存在多个同名重载时可能抛 <code>AmbiguousMatchException</code>，应传参类型数组
            <code>GetMethod("Foo", new[] { typeof(int) })</code>，或 <code>GetMethods().First(...)</code> 自行筛选。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            默认的 <code>GetMethods()</code> / <code>GetProperties()</code> 只返回 <strong>public</strong> 成员；
            访问 private/protected 必须显式组合 <code>BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance</code>。
            另外自动属性背后的编译器生成字段（如 <code>&lt;Name&gt;k__BackingField</code>）不是普通字段，反射业务代码应优先操作 <code>PropertyInfo</code> 而不是字段。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            动态调用时用 <code>nameof(Calculator.Add)</code> 代替手写字符串 <code>"Add"</code>，重构改名时编译期就能发现；
            并且总是给 <code>GetMethod</code> / <code>GetProperty</code> / <code>GetCustomAttribute</code> 的返回值做判空，
            因为反射查找失败返回 <code>null</code> 而不是抛异常，直接访问会得到难以排查的 <code>NullReferenceException</code>。
          </p>
        </aside>
      </section>

      <!-- 6. 实战：迷你 DI 容器 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战：用特性 + 反射实现迷你 DI 容器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现代后端框架的核心能力之一是<strong>依赖注入（Dependency Injection）</strong>：类不在内部 <code>new</code> 依赖，而是在构造函数里声明需要什么，
          容器负责创建并传入。实现一个迷你容器只需要三步：
        </p>
        <ol class="list-decimal list-inside space-y-2 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>注册</strong>：扫描程序集里所有带 <code>[Service(typeof(ILogger))]</code> 的类，建立「服务类型 → 实现类型」的字典。</li>
          <li><strong>解析</strong>：调用 <code>Resolve&lt;T&gt;()</code> 时，查字典找到实现类型；若没注册则抛异常。</li>
          <li><strong>构造注入</strong>：取实现类型的构造函数，用 <code>GetParameters()</code> 拿到每个参数类型，<strong>递归解析</strong>每个依赖，最后 <code>ctor.Invoke(args)</code> 创建实例。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeMiniDI" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputMiniDI" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这就是 ASP.NET Core 内置 DI、Autofac 等容器最核心的工作原理（真实容器还额外处理生命周期 Singleton/Scoped/Transient、
          工厂委托、开放泛型、循环依赖检测、作用域释放等）。理解这三步之后，再看框架文档里的「构造函数注入」「服务注册」就不再神秘。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            这个迷你容器没有做循环依赖检测：如果 <code>A</code> 依赖 <code>B</code>、<code>B</code> 又依赖 <code>A</code>，
            <code>Resolve</code> 会无限递归直到 <code>StackOverflowException</code>（这个异常在 .NET 里通常无法 catch，进程直接退出）。
            真实容器会在解析栈里记录正在构造的类型，发现环就抛 <code>InvalidOperationException</code>。
            此外 <code>GetConstructors().First()</code> 在多个构造函数时可能选错，应像示例那样明确选择「参数最多的构造函数」或加 <code>[ActivatorUtilitiesConstructor]</code> 之类约定。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            NestJS 的 <code>@Injectable()</code> + 构造函数参数类型元数据（<code>design:paramtypes</code>）自动注入依赖，
            Angular 也是同样思路；Vue 的 <code>provide/inject</code> 则是按 key 注入，没有反射自动构造。
            这个迷你容器就相当于一个 60 行代码的 NestJS IoC 容器简化版。
          </p>
        </aside>
      </section>

      <!-- 7. 框架如何用反射与特性 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          框架如何用反射与特性：常见模式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          几乎所有「写声明就生效」的框架都在做同一件事：<strong>启动时扫描程序集/类型 → 读取特性 → 建立执行计划并缓存 → 请求时按计划执行</strong>。
          下表是几个最常见的对应关系：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反射/元数据用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">ASP.NET Core Web API</td>
                <td class="px-4 py-2 border border-slate-200"><code>[ApiController]</code>、<code>[HttpGet]</code>、<code>[Route]</code>、<code>[FromBody]</code>、<code>[Authorize]</code></td>
                <td class="px-4 py-2 border border-slate-200">扫描控制器类，读取路由/HTTP 方法特性注册端点；按参数特性决定从 body/query/route 绑定</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">JSON 序列化</td>
                <td class="px-4 py-2 border border-slate-200"><code>[JsonPropertyName]</code>、<code>[JsonIgnore]</code>、<code>[JsonConverter]</code>、<code>[JsonConstructor]</code></td>
                <td class="px-4 py-2 border border-slate-200">遍历属性，读特性决定字段名、忽略、转换器；用 <code>GetValue</code>/<code>SetValue</code> 读写值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">EF Core / ORM</td>
                <td class="px-4 py-2 border border-slate-200"><code>[Table]</code>、<code>[Column]</code>、<code>[Key]</code>、<code>[NotMapped]</code>、<code>[MaxLength]</code></td>
                <td class="px-4 py-2 border border-slate-200">把实体类与数据库表、列、主键、外键映射；构建 SQL 与物化对象的计划</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">模型校验</td>
                <td class="px-4 py-2 border border-slate-200"><code>[Required]</code>、<code>[Range]</code>、<code>[StringLength]</code>、<code>[EmailAddress]</code></td>
                <td class="px-4 py-2 border border-slate-200">读取属性上的校验特性并逐条执行，汇总错误列表</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">测试框架</td>
                <td class="px-4 py-2 border border-slate-200"><code>[Fact]</code>、<code>[Theory]</code>、<code>[InlineData]</code>、<code>[Test]</code></td>
                <td class="px-4 py-2 border border-slate-200">扫描测试程序集，发现带特性的方法并逐个调用，收集断言结果</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">依赖注入</td>
                <td class="px-4 py-2 border border-slate-200">通常靠构造函数 + 注册表，可选特性做标记/生命周期</td>
                <td class="px-4 py-2 border border-slate-200">读取构造函数参数类型，递归解析并 <code>Invoke</code> 创建对象</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          以 <code>System.Text.Json</code> 为例，序列化一个对象大致经历：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>获取目标类型的 <code>Type</code> 元数据（首次使用时）；</li>
          <li>遍历所有公开可读属性，读取 <code>[JsonPropertyName]</code> / <code>[JsonIgnore]</code> / <code>[JsonConverter]</code> 等特性；</li>
          <li>生成/缓存「属性读写计划」——现代 .NET 会为类型生成序列化元数据与读写委托，而不是每次请求都慢速反射；</li>
          <li>序列化时按计划 <code>GetValue</code>（或直接调用委托）取出值，转换成 JSON 文本；反序列化时 <code>SetValue</code> 写回对象。</li>
        </ol>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>encoding/json</code> 也走「反射扫描 + 缓存」路线：首次序列化某结构体时读取字段的 <code>json</code> tag 建立缓存，后续复用；
            <code>go-playground/validator</code> 读 <code>validate</code> tag，<code>sqlx</code> 读 <code>db</code> tag。
            C# 生态的演进方向和 Go 类似：为了性能和 AOT，越来越多框架从「运行期全反射」转向<strong>编译期代码生成</strong>
            （C# 的 Source Generator / <code>System.Text.Json</code> 源生成，对应 Go 的 <code>go generate</code>、<code>sqlc</code>、<code>wire</code>）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            框架通常只在<strong>启动/首次使用时</strong>做一次重量级反射扫描，然后缓存结果（甚至编译成委托/表达式树）。
            所以「反射很慢」通常指的是在热路径（每次请求、每帧循环）里反复查找 <code>Type.GetMethod</code> 并 <code>Invoke</code>，
            而不是框架启动时扫描一次控制器。
          </p>
        </aside>
      </section>

      <!-- 8. 性能与 AOT / 裁剪 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          性能与裁剪（Trimming / AOT）注意事项
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          反射是强大的工具，但有两个工程代价必须知道：<strong>运行性能</strong>和<strong>发布裁剪 / AOT 兼容性</strong>。
        </p>

        <h3 class="text-base font-semibold text-slate-700 mb-2">8.1 性能：缓存元数据，热路径转委托</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>慢在哪</strong>：按字符串查找成员、构造 <code>object[]</code> 参数数组、值类型装箱/拆箱、检查参数类型、动态调用（无法内联）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>第一层优化：缓存</strong>把 <code>Type</code>、<code>MethodInfo</code>、<code>PropertyInfo</code>、特性读取结果缓存在静态字典里，避免重复查找。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>第二层优化：委托</strong>通过 <code>Delegate.CreateDelegate</code> 把 <code>MethodInfo</code> 转成强类型委托，或者用表达式树编出读写器，调用开销接近直接调用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>第三层优化：源码生成</strong>在编译期生成序列化/映射代码，运行期零反射（如 <code>System.Text.Json</code> 源生成、EF Core 编译模型）。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeReflectionPerf" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputReflectionPerf" title="📟 Terminal" />
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2 mt-6">8.2 裁剪与 NativeAOT</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          发布时启用裁剪（<code>PublishTrimmed=true</code>）或 NativeAOT（<code>PublishAot=true</code>）后，链接器会删除「静态分析认为没人直接使用」的类型和成员。
          反射是按字符串在运行期找成员的，链接器看不出来，于是可能把你的 DTO 属性、特性构造函数甚至整个类型删掉，
          运行期抛 <code>MissingMethodException</code> / <code>NullReferenceException</code>，发布体积虽小但线上炸了。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>开启裁剪后，编译器会产生 <strong>IL2026 / IL2070 / IL2075</strong> 等裁剪警告，提醒你某处反射可能被裁掉；不要忽略这些警告。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>用 <code>[DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicProperties | DynamicallyAccessedMemberTypes.PublicConstructors)]</code> 标注泛型/参数，告诉裁剪器「这些成员要保留」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>NativeAOT 下通常<strong>不支持</strong>运行期动态加载程序集（<code>Assembly.Load</code>）、<code>Reflection.Emit</code>、动态编译表达式树等动态代码能力；先检查 <code>RuntimeFeature.IsDynamicCodeSupported</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>序列化场景优先用 <code>System.Text.Json</code> 源生成：给上下文类加 <code>[JsonSerializable(typeof(UserDto))]</code>，编译期生成读写器，对裁剪与 AOT 友好。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            如果项目要发布 NativeAOT / 单文件裁剪版，第三方库里的反射（旧版 JSON 库、依赖 <code>Assembly.Load</code> 的插件系统、动态代理）很可能直接失效。
            选型时先确认库是否标注 trim-compatible / AOT-compatible；自己写的反射代码用 <code>[DynamicallyAccessedMembers]</code> 或改成源生成。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            不要在每帧渲染、每个 HTTP 请求或每个元素的循环里调用 <code>typeof(X).GetMethod("...")</code> + <code>Invoke</code>：
            虽然单次调用只是微秒级差别，但高频调用下会放大成明显性能瓶颈，还会产生大量 <code>object[]</code> 临时分配增加 GC 压力。
            先把元数据缓存到 <code>static readonly</code> 字段或 <code>ConcurrentDictionary</code> 里。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误与最佳实践 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 1：以为贴了特性就自动生效</strong><br/>
            写了 <code>[Required]</code> 却没调用校验器、写了 <code>[Route]</code> 却没注册 MVC 中间件——特性只是元数据，必须有读取方。
            排查「为什么没生效」时，先问：谁负责读取这个特性？有没有调用对应的注册/扫描代码？</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 2：反射查找结果不判空</strong><br/>
            <code>GetMethod("Add")</code>、<code>GetProperty("Name")</code>、<code>GetCustomAttribute&lt;T&gt;()</code> 找不到时都返回 <code>null</code>，
            直接使用就抛 <code>NullReferenceException</code>。要么判空给出明确错误信息，要么用 <code>!</code> 前先确认成员确实存在（并写测试覆盖）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 3：GetCustomAttribute 遇到 AllowMultiple 抛异常</strong><br/>
            当特性声明了 <code>AllowMultiple = true</code> 且目标上贴了多个时，<code>GetCustomAttribute&lt;T&gt;()</code> 会抛 <code>AmbiguousMatchException</code>。
            这种场景应使用 <code>GetCustomAttributes&lt;T&gt;()</code> 返回数组；同样，重载方法用 <code>GetMethod("名字")</code> 也可能因为歧义抛异常。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 4：只会用 GetMethods，不懂 BindingFlags</strong><br/>
            需要访问私有成员时忘了加 <code>BindingFlags.NonPublic</code>；或者把字段当属性去 <code>GetProperty</code>（字段要用 <code>GetField</code>）。
            默认 <code>GetMethods()</code> 会包含继承来的 Object 方法和重载，经常需要 <code>DeclaredOnly</code> 过滤或用 LINQ 按名称/参数筛选。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 错误 5：Invoke 异常没解包，或遗漏 Activator 的构造要求</strong><br/>
            <code>MethodInfo.Invoke</code> 把目标方法异常包在 <code>TargetInvocationException.InnerException</code> 里；
            <code>Activator.CreateInstance</code> 遇到没有公开无参构造或抽象类型会直接抛异常。需要带参构造时用 <code>ConstructorInfo.Invoke(args)</code>。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            1) 自定义特性只承载<strong>不可变元数据</strong>（标题、顺序、路由、角色名等），不要在构造函数里做业务逻辑；<br/>
            2) 用 <code>[AttributeUsage]</code> 明确写出目标与是否允许多个，避免误用；<br/>
            3) 反射查找结果缓存到静态字段，热路径改用 <code>CreateDelegate</code> 或源生成；<br/>
            4) 依赖注入/插件优先用<strong>构造函数注入 + 显式注册</strong>，特性扫描作为便利层，不要把关键逻辑藏在隐式约定里；<br/>
            5) 为反射代码写单元测试，并为裁剪/AOT 发布做冒烟测试；<br/>
            6) 用 <code>nameof()</code> 代替手写成员名字符串，用泛型 API（如 <code>GetCustomAttribute&lt;T&gt;()</code>）代替字符串类型名。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            如果只需要判断某个特性是否存在，用 <code>member.IsDefined(typeof(MyAttribute), inherit: false)</code> 比
            <code>GetCustomAttribute</code> 更轻量，因为它不会实例化特性对象。需要读取数据时才调用 <code>GetCustomAttribute&lt;T&gt;()</code>。
            另外 <code>CustomAttributeExtensions.GetCustomAttribute&lt;T&gt;()</code> 是 <code>System.Reflection</code> 下的扩展方法，记得加 using。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API / 概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Attribute</code></td>
                <td class="px-4 py-2 border border-slate-200">所有自定义特性的基类</td>
                <td class="px-4 py-2 border border-slate-200">类名以 Attribute 结尾；实例惰性创建、每次读取都新建</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[AttributeUsage]</code></td>
                <td class="px-4 py-2 border border-slate-200">声明特性可用目标/重复/继承</td>
                <td class="px-4 py-2 border border-slate-200">贴错目标编译报错 CS0592</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof(T) / GetType()</code></td>
                <td class="px-4 py-2 border border-slate-200">获取 Type 元数据对象</td>
                <td class="px-4 py-2 border border-slate-200">typeof 编译期已知；GetType 精确运行时类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Assembly</code></td>
                <td class="px-4 py-2 border border-slate-200">程序集（dll/exe）及类型容器</td>
                <td class="px-4 py-2 border border-slate-200"><code>GetTypes()</code> 用于扫描发现；AOT 下慎用动态加载</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Activator.CreateInstance</code></td>
                <td class="px-4 py-2 border border-slate-200">按 Type 动态创建实例</td>
                <td class="px-4 py-2 border border-slate-200">需公开无参构造；否则用 ConstructorInfo.Invoke</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetMethods / GetProperties</code></td>
                <td class="px-4 py-2 border border-slate-200">枚举成员元数据</td>
                <td class="px-4 py-2 border border-slate-200">默认只含 public；BindingFlags 控制范围</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Invoke / GetValue / SetValue</code></td>
                <td class="px-4 py-2 border border-slate-200">动态调用方法/读写属性</td>
                <td class="px-4 py-2 border border-slate-200">异常被包装为 TargetInvocationException；热路径要缓存</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetCustomAttribute&lt;T&gt;()</code></td>
                <td class="px-4 py-2 border border-slate-200">读取成员上的特性实例</td>
                <td class="px-4 py-2 border border-slate-200">无特性返回 null；AllowMultiple 用 GetCustomAttributes</td>
              </tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>特性是声明式元数据，反射是运行时读取和执行；两者组合撑起了 DI、序列化、路由、ORM、测试框架。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>反射的核心套路固定：<code>Type</code> → 枚举成员 <code>GetProperties/GetMethods</code> → 读特性/判空 →<code>CreateInstance</code> / <code>Invoke</code> / <code>GetValue</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>生产环境注意缓存元数据、解包 <code>TargetInvocationException</code>、为裁剪/AOT 使用源生成或 <code>[DynamicallyAccessedMembers]</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>下一阶段进入集合框架：从 <code>List&lt;T&gt;</code> 与集合初始化器开始，看到泛型如何与标准库配合。</span>
          </li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把这一页映射回前端：<code>[JsonPropertyName]</code> ≈ class-transformer 的 <code>@Expose({ name })</code>，
            <code>[Required]</code> ≈ class-validator 的 <code>@IsNotEmpty()</code>，<code>[HttpGet]</code> ≈ NestJS 的 <code>@Get()</code>，
            <code>GetProperties()</code> ≈ <code>Object.getOwnPropertyNames(obj)</code>，<code>Invoke</code> ≈ <code>obj[methodName](...args)</code>。
            不同的是 C# 在编译期就写入强类型元数据，并能用裁剪标注和源生成来控制反射成本。
          </p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between items-center text-sm">
      <Link :route="'csharp-3-7-pattern-matching'" text="← 上一节：模式匹配" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-1-list'" text="下一节：List&lt;T&gt; 与集合初始化 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "特性与反射：一对搭档" },
  { id: "sec-2", name: "内置特性与使用" },
  { id: "sec-3", name: "自定义特性" },
  { id: "sec-4", name: "反射基础：Type 与 Assembly" },
  { id: "sec-5", name: "成员访问与动态调用" },
  { id: "sec-6", name: "实战：迷你 DI 容器" },
  { id: "sec-7", name: "框架如何使用反射" },
  { id: "sec-8", name: "性能与 AOT 裁剪" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const codeBuiltInAttributes = `using System;
using System.ComponentModel.DataAnnotations;
using System.Reflection;
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;

var user = new UserDto { Id = 1, Name = "亚瑟", Age = 18 };

// 不转义中文，方便观察输出
var options = new JsonSerializerOptions
{
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
};
string json = JsonSerializer.Serialize(user, options);
Console.WriteLine($"JSON: {json}");

// 反射读取每个属性上的特性
foreach (PropertyInfo prop in typeof(UserDto).GetProperties())
{
    var jsonAttr = prop.GetCustomAttribute<JsonPropertyNameAttribute>();
    var required = prop.GetCustomAttribute<RequiredAttribute>() is not null;
    Console.WriteLine($"{prop.Name}: JSON 键={jsonAttr?.Name ?? prop.Name}, 必填={required}");
}

// 直接访问会触发编译警告 CS0618（Obsolete）
// Console.WriteLine(user.LegacyCode);

class UserDto
{
    [JsonPropertyName("id")]
    [Required]
    public int Id { get; set; }

    [JsonPropertyName("name")]
    [Required]
    [MaxLength(20)]
    public string Name { get; set; } = "";

    [JsonPropertyName("age")]
    [Range(1, 120)]
    public int Age { get; set; }

    [JsonPropertyName("legacy")]
    [JsonIgnore]
    [Obsolete("请改用 Name 字段")]
    public string LegacyCode { get; set; } = "";
}`

const outputBuiltInAttributes = `JSON: {"id":1,"name":"亚瑟","age":18}
Id: JSON 键=id, 必填=True
Name: JSON 键=name, 必填=True
Age: JSON 键=age, 必填=False
LegacyCode: JSON 键=legacy, 必填=False`

const codeCustomAttribute = `using System;
using System.Linq;
using System.Reflection;

var order = new Order { Id = "A1001", Amount = 299.00m, IsVip = true };
Console.WriteLine(ReportGenerator.Generate(order));

// 自定义特性：只能贴在属性上，不能重复，可被派生类继承
[AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = true)]
sealed class ExportColumnAttribute : Attribute
{
    public string Title { get; }
    public int Order { get; set; }

    public ExportColumnAttribute(string title) => Title = title;
}

class Order
{
    [ExportColumn("订单号", Order = 1)]
    public string Id { get; set; } = "";

    [ExportColumn("金额", Order = 2)]
    public decimal Amount { get; set; }

    [ExportColumn("VIP", Order = 3)]
    public bool IsVip { get; set; }

    // 没有特性：不参与导出
    public string InternalNote { get; set; } = "内部备注";
}

static class ReportGenerator
{
    public static string Generate(object obj)
    {
        Type type = obj.GetType();

        var columns = type.GetProperties()
            .Select(p => (Prop: p, Attr: p.GetCustomAttribute<ExportColumnAttribute>()))
            .Where(x => x.Attr is not null)
            .OrderBy(x => x.Attr!.Order)
            .Select(x => $"{x.Attr!.Title}: {x.Prop.GetValue(obj)}");

        return string.Join(" | ", columns);
    }
}`

const outputCustomAttribute = `订单号: A1001 | 金额: 299.00 | VIP: True`

const codeTypeBasics = `using System;
using System.Reflection;

// typeof：编译期已知的类型
Type stringType = typeof(string);

// GetType：运行期对象的实际类型
object value = "hello";
Type valueType = value.GetType();

Console.WriteLine($"typeof(string) == value.GetType(): {stringType == valueType}");
Console.WriteLine($"名称: {valueType.Name}, 全名: {valueType.FullName}");
Console.WriteLine($"密封: {valueType.IsSealed}, 值类型: {valueType.IsValueType}");

// Assembly：程序集是类型的容器
Assembly coreLib = typeof(string).Assembly;
Console.WriteLine($"CoreLib 包含 System.String: {coreLib.GetType("System.String") is not null}");
Console.WriteLine($"当前程序集包含 Demo: {typeof(Demo).Assembly.GetType("Demo") is not null}");

// Activator：按 Type 动态创建实例（需要公开无参构造函数）
object demo = Activator.CreateInstance(typeof(Demo))!;
Demo typedDemo = (Demo)demo;
Console.WriteLine($"Activator 创建: {demo.GetType().Name}, Tag={typedDemo.Tag}");

class Demo
{
    public string Tag => "demo";
}`

const outputTypeBasics = `typeof(string) == value.GetType(): True
名称: String, 全名: System.String
密封: True, 值类型: False
CoreLib 包含 System.String: True
当前程序集包含 Demo: True
Activator 创建: Demo, Tag=demo`

const codeReflectionInvoke = `using System;
using System.Linq;
using System.Reflection;

Type calcType = typeof(Calculator);
Console.WriteLine($"类型: {calcType.FullName}");

// 只看 Calculator 自己声明的公开实例方法
MethodInfo[] methods = calcType
    .GetMethods(BindingFlags.Public | BindingFlags.Instance | BindingFlags.DeclaredOnly)
    .OrderBy(m => m.Name)
    .ToArray();
Console.WriteLine("公开方法: " + string.Join(", ", methods.Select(m => m.Name)));

// 创建实例并动态调用方法
object calc = Activator.CreateInstance(calcType)!;
MethodInfo add = calcType.GetMethod(nameof(Calculator.Add))!;
object? sum = add.Invoke(calc, new object[] { 3, 4 });
Console.WriteLine($"Add(3, 4) = {sum}");

// 调用会抛异常的方法：异常被 TargetInvocationException 包裹
try
{
    MethodInfo divide = calcType.GetMethod(nameof(Calculator.Divide))!;
    divide.Invoke(calc, new object[] { 10, 0 });
}
catch (TargetInvocationException ex)
{
    Console.WriteLine($"Divide 内部抛出: {ex.InnerException?.GetType().Name}");
}

// 按名字查找不存在的方法：返回 null
MethodInfo? missing = calcType.GetMethod("Missing");
Console.WriteLine(missing is null ? "Missing: 找不到方法" : "Found");

// 读写属性
Person person = new Person();
PropertyInfo nameProp = typeof(Person).GetProperty(nameof(Person.Name))!;
nameProp.SetValue(person, "亚瑟");
Console.WriteLine($"{nameProp.Name} = {nameProp.GetValue(person)}");

class Calculator
{
    public int Add(int a, int b) => a + b;
    public int Multiply(int a, int b) => a * b;
    public int Divide(int a, int b) => a / b;
}

class Person
{
    public string Name { get; set; } = "";
    public int Age { get; set; }
}`

const outputReflectionInvoke = `类型: Calculator
公开方法: Add, Divide, Multiply
Add(3, 4) = 7
Divide 内部抛出: DivideByZeroException
Missing: 找不到方法
Name = 亚瑟`

const codeMiniDI = `using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection;

// 1. 扫描当前程序集里标了 [Service] 的类，建立 "服务类型 -> 实现类型" 映射
var registry = new Dictionary<Type, Type>();
Assembly assembly = typeof(OrderService).Assembly;

foreach (Type type in assembly.GetTypes())
{
    var attr = type.GetCustomAttribute<ServiceAttribute>();
    if (attr is not null)
        registry[attr.ServiceType] = type;
}

Console.WriteLine($"已注册服务数: {registry.Count}");

// 2. 从容器解析服务（递归解析构造函数参数）
var container = new MiniContainer(registry);
OrderService orderService = container.Resolve<OrderService>();
orderService.Create("A1001");

sealed class MiniContainer
{
    private readonly Dictionary<Type, Type> _registry;

    public MiniContainer(Dictionary<Type, Type> registry) => _registry = registry;

    public T Resolve<T>() => (T)Resolve(typeof(T));

    private object Resolve(Type serviceType)
    {
        if (!_registry.TryGetValue(serviceType, out Type? implType))
            throw new InvalidOperationException($"服务未注册: {serviceType.Name}");

        // 选参数最多的公开构造函数
        ConstructorInfo ctor = implType.GetConstructors()
            .OrderByDescending(c => c.GetParameters().Length)
            .First();

        object?[] args = ctor.GetParameters()
            .Select(p => Resolve(p.ParameterType))
            .ToArray();

        return ctor.Invoke(args);
    }
}

[AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
sealed class ServiceAttribute : Attribute
{
    public Type ServiceType { get; }
    public ServiceAttribute(Type serviceType) => ServiceType = serviceType;
}

interface ILogger
{
    void Info(string message);
}

interface IRepository
{
    void Save(string id);
}

[Service(typeof(ILogger))]
sealed class ConsoleLogger : ILogger
{
    public ConsoleLogger() { }
    public void Info(string message) => Console.WriteLine($"[LOG] {message}");
}

[Service(typeof(IRepository))]
sealed class MemoryRepository : IRepository
{
    public MemoryRepository() { }
    public void Save(string id) => Console.WriteLine($"[DB] 保存订单 {id}");
}

[Service(typeof(OrderService))]
sealed class OrderService
{
    private readonly ILogger _logger;
    private readonly IRepository _repository;

    public OrderService(ILogger logger, IRepository repository)
    {
        _logger = logger;
        _repository = repository;
    }

    public void Create(string id)
    {
        _logger.Info($"创建订单 {id}");
        _repository.Save(id);
    }
}`

const outputMiniDI = `已注册服务数: 3
[LOG] 创建订单 A1001
[DB] 保存订单 A1001`

const codeReflectionPerf = `using System;
using System.Reflection;

MethodInfo method = typeof(MathUtil).GetMethod(nameof(MathUtil.Add))!;

// 方案 1：缓存 MethodInfo，避免重复按名字查找
object? result = method.Invoke(null, new object[] { 2, 3 });
Console.WriteLine($"MethodInfo.Invoke: {result}");

// 方案 2：编译成强类型委托，热路径调用接近直接调用
var fastAdd = (Func<int, int, int>)method.CreateDelegate(typeof(Func<int, int, int>));
Console.WriteLine($"CreateDelegate: {fastAdd(2, 3)}");

static class MathUtil
{
    public static int Add(int a, int b) => a + b;
}`

const outputReflectionPerf = `MethodInfo.Invoke: 5
CreateDelegate: 5`
</script>

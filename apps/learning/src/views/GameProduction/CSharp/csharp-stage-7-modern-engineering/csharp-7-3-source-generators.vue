<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">⚙️ 源生成器与编译期代码生成</h1>
          <p class="text-sm text-slate-500 mt-1">Roslyn IIncrementalGenerator · System.Text.Json 源生成 · [GeneratedRegex] · AddSource · 用编译期取代反射</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第3节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要源生成器 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要源生成器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>反射（Reflection）</strong>让程序在运行时「看自己」：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof(User).GetProperties()</code> 枚举属性、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Activator.CreateInstance</code> 创建对象、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MethodInfo.Invoke</code> 调方法。很多库（老版本 JSON 序列化、AutoMapper、部分 ORM）靠反射在运行时算「类型 → 元数据」。问题是：这些信息<strong>编译器一无所知</strong>——启动慢、分配多、Trimming/Native AOT 下大量反射 API 被裁剪或直接失败，属性名拼错也要等到运行期才炸。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>源生成器（Source Generator）</strong>把这份工作提前到<strong>编译期</strong>：它是一段跑在 Roslyn 编译器里的程序，能读取你的源码与引用程序集，在内存中<strong>生成新的 C# 源文件</strong>并加入本次编译。于是「反射在运行时算的东西」变成了「编译好的强类型代码」：零反射、JIT 友好、对 AOT/Trim 友好，错误在编译期就暴露。你在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.NET</code> 里天天用的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[GeneratedRegex]</code>、System.Text.Json 源生成，背后都是它。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反射（运行时）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">源生成（编译期）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">执行时机</td>
                <td class="px-4 py-2 border border-slate-200">程序运行时，首次碰到类型时计算</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet build</code> 期间由 Roslyn 运行</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">性能</td>
                <td class="px-4 py-2 border border-slate-200">启动有反射扫描开销，缓存后仍走委托/包装</td>
                <td class="px-4 py-2 border border-slate-200">直接执行生成的普通代码，接近手写性能</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Trim / AOT</td>
                <td class="px-4 py-2 border border-slate-200">动态访问可能被裁掉，需要额外注解 / 配置</td>
                <td class="px-4 py-2 border border-slate-200">静态强类型代码，天然对裁剪和 Native AOT 友好</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">出错时机</td>
                <td class="px-4 py-2 border border-slate-200">运行期（属性名拼错、类型不支持）</td>
                <td class="px-4 py-2 border border-slate-200">编译期，和用户代码一起参与编译检查</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">可调试性</td>
                <td class="px-4 py-2 border border-slate-200">反射调用栈难读、难单步</td>
                <td class="px-4 py-2 border border-slate-200">生成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.g.cs</code> 可打开查看、单步调试</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">灵活性</td>
                <td class="px-4 py-2 border border-slate-200">能处理运行时动态类型、插件程序集</td>
                <td class="px-4 py-2 border border-slate-200">只能依据编译期可见信息，读不到运行时配置/数据库</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          反射像顾客进餐厅才临时问服务员「今天有什么菜、每个菜什么配料」，服务员得现翻菜单、现解释，遇到没准备的就抓瞎。<br/>
          源生成器像<strong>后厨在开门前就把菜单和配菜表全部打印好</strong>：顾客点什么，直接按打印好的流程做，快且不会临时出错。代价是「菜单表只能在开门前定」——编译期看不到运行时才出现的新菜（动态类型）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          源生成器很像前端的<strong>构建期代码生成</strong>：GraphQL Code Generator 在构建时根据 schema 生成 TS 类型和 hooks；Prisma 生成类型安全的 Client；Babel 宏（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">babel-plugin-macros</code>）在编译时把调用展开成普通代码；Vue 的 SFC 编译也会把模板编译成 render 函数。区别是 C# 源生成器直接<strong>内嵌在编译器（Roslyn）里</strong>，不需要单独跑一个 CLI，生成的文件也默认只在内存里、不落到源码目录。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 标准库的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">encoding/json</code> 正是运行时反射的典型（靠 struct tag 在运行期读字段），所以生态里出现了 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">easyjson</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sonic</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">stringer</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">sqlc</code> 这类「编译前先生成代码」的工具：用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">//go:generate</code> 触发，生成 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">*_gen.go</code> 再一起编译。区别在于：Go 是<strong>外部命令 + 两步</strong>（生成的文件要落盘、通常提交进仓库），C# 是<strong>编译器内置</strong>——Roslyn 在内存里直接注入源码树，而且有增量管线做缓存。
          </p>
        </aside>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">一次编译里发生了什么</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet build</code> 启动 Roslyn 编译器（C# 编译器宿主进程）。</li>
          <li>编译器加载项目引用的 analyzer 程序集（csproj 里 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OutputItemType="Analyzer"</code> 才会被当成分析器），找到标了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Generator]</code> 的类。</li>
          <li>调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Initialize()</code>，生成器通过「管道」注册：收集哪些语法 → 转成什么模型 → 输出什么源码。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegisterPostInitializationOutput</code> 先注入特性定义（例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AutoToStringAttribute</code>）。</li>
          <li>增量管线匹配目标语法节点、把符号信息 transform 成模型，再交给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegisterSourceOutput</code> 调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddSource</code>。</li>
          <li>生成的语法树与用户源码一起编译成 IL；默认不落盘，只有开启 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EmitCompilerGeneratedFiles</code> 才会写进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj/Generated/</code>。</li>
        </ol>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>源生成器<strong>不是运行时插件</strong>，也不是 MSBuild 任务。它是被编译器加载的 Roslyn 分析器程序集，运行在编译进程里（netstandard2.0），只能看到编译期源码与元数据；读不了环境变量、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> 或数据库。需要「运行时数据」的地方（动态插件、用户自定义表达式）该用反射还是得用反射。</p>
        </aside>
      </section>

      <!-- 2. 内置源生成器：JSON 与正则 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          内置源生成器：System.Text.Json 与 [GeneratedRegex]
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          不必自己写生成器，.NET 已经有几个高质量的内置生成器，日常项目开启它们就能立刻获得编译期收益：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>System.Text.Json 源生成</strong>（.NET 6+）：写一个继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">JsonSerializerContext</code> 的 partial 类，标上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[JsonSerializable(typeof(Product))]</code>，编译器会为每个类型生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">JsonTypeInfo&lt;T&gt;</code>，序列化不再走运行时反射。可用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[JsonSourceGenerationOptions]</code> 指定命名策略、缩进等。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>正则源生成</strong>（.NET 7+）：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[GeneratedRegex("\\d+")]</code> 标在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static partial Regex</code> 方法上，编译期把正则编译成 C# 引擎代码，免去运行时解析正则、JIT 编译的开销，启动更快，支持 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegexOptions</code> 和超时参数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>其它常见内置/官方生成器：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[LoggerMessage]</code>（高性能日志，.NET 6+）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[LibraryImport]</code>（P/Invoke 源生成，.NET 7+）、ASP.NET Core 的 RequestDelegate / minimal API 路由生成、Razor 组件编译等。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="ex1JsonRegex" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ex1Output" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面这段代码不需要安装任何 NuGet 包，.NET 8 的 BCL 自带两个生成器。注意示例末尾：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AppJsonContext</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Patterns</code> 都必须标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Email()</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Phone()</code> 也必须标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial</code>——因为它们的实现由生成器补上。编译后可打开 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj/Generated/</code>（见第 4 节）查看生成内容。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>JSON 源生成「开了就必须用对入口」。写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">JsonSerializer.Serialize(product)</code>（不传 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">JsonTypeInfo</code> 或带 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">TypeInfoResolver</code> 的 options）仍会走反射路径，AOT 下照样失败；正确用法是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AppJsonContext.Default.Product</code>，或像示例那样用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">new JsonSerializerOptions(AppJsonContext.Default.Options)</code> 复用元数据。另外 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[GeneratedRegex]</code> 的 pattern 必须是编译期常量，不能拼字符串变量；方法不能带参数（选项通过特性参数传）。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">[GeneratedRegex]</code> 很像 JS 里把正则字面量 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">/\\d+/</code> 交给引擎在加载时编译——不过 C# 做得更彻底：连正则的有限状态机都提前编译成 C# 代码。JSON 源生成则像前端用 GraphQL Codegen 生成 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">DocumentNode</code> 类型：同样是「类型信息已经在编译期知道了，别再运行时猜」。
          </p>
        </aside>
      </section>

      <!-- 3. 编写第一个源生成器 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          编写第一个源生成器：AutoToString
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          我们手写一个最小但完整的生成器：给类加上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[AutoToString]</code>，编译期自动为它生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code> 重写，把所有 public 属性打印出来。需要两个项目：<strong>生成器库</strong>（给编译器加载）和<strong>消费端控制台程序</strong>（使用特性）。
        </p>

        <div class="mb-4">
          <Code language="text" :code="projectLayout" title="项目结构" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="setupCommands" title="📟 Terminal" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">① 生成器项目：netstandard2.0 + Roslyn</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          生成器会被编译器进程加载，所以必须面向 <strong>netstandard2.0</strong>（兼容各版本编译器宿主），并引用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.CodeAnalysis.CSharp</code>。版本要和 SDK 对齐（.NET 8 SDK 对应 Roslyn 4.8，.NET 9 对应 4.11+），并加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PrivateAssets="all"</code> 避免把编译器 API 传递到消费端。
        </p>
        <div class="mb-4">
          <Code language="text" :code="genCsproj" title="MyGenerators.csproj" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="genCode" title="AutoToStringGenerator.cs" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">② 消费端：把生成器当 Analyzer 引用</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;ProjectReference&gt;</code> 上的两个属性：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OutputItemType="Analyzer"</code> 告诉 MSBuild「这是分析器，交给编译器加载」；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReferenceOutputAssembly="false"</code> 表示「不把生成器 DLL 当普通引用」。少了前者，生成器只会被当普通库编译进去，<strong>永远不会被执行</strong>。
        </p>
        <div class="mb-4">
          <Code language="text" :code="consumerCsproj" title="Consumer.csproj" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="consumerProgram" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ex2Output" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          生成出来的文件长这样（开启 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EmitCompilerGeneratedFiles</code> 后可在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj/Generated/</code> 看到）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="generatedToString" title="User.g.cs（生成产物）" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code> 触发 Consumer 编译，MSBuild 把 MyGenerators.dll 以 Analyzer 身份传给 Roslyn。</li>
          <li>Roslyn 实例化 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AutoToStringGenerator</code> 并调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Initialize</code>：这一段只是<strong>搭管道、注册回调</strong>，还没生成任何东西。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegisterPostInitializationOutput</code> 先执行，往编译里注入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">MyApp.AutoToStringAttribute</code> 的定义——所以消费端只需要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using MyApp;</code>，不用引用生成器程序集。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ForAttributeWithMetadataName</code> 在语法树里精准找到带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[AutoToString]</code> 的类 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">User</code>，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">transform</code> 从符号（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">INamedTypeSymbol</code>）里读出类名、命名空间、public 属性名。</li>
          <li>管道把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ClassInfo</code> 传给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegisterSourceOutput</code>，回调里拼出 C# 字符串并 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddSource("User.g.cs", ...)</code>。</li>
          <li>编译器把生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial class User</code> 与用户写的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial class User</code> 合并编译，运行输出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">User { Name = Alice, Age = 30 }</code>。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>三个最常见的翻车点：① 消费端 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ProjectReference</code> 忘了 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">OutputItemType="Analyzer"</code>，生成器完全不运行；② 用户类没写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">partial</code>，和生成代码合并时报 CS0260（缺少 partial 修饰符）；③ 同一个生成器里多次 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">AddSource</code> 用了相同 hintName，会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ArgumentException</code>——hintName 要按类型名/文件唯一。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这段生成器 ≈ Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go generate</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">stringer -type=State</code>：读取类型定义，生成 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">state_string.go</code> 里手写般的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">String()</code> 方法。差别是 Go 的生成器是独立进程、通过命令行拿包路径；C# 的生成器跑在编译器内部，拿到的已经是<strong>语义符号（ISymbol）</strong>——不用自己解析 AST，也不用担心生成文件过期（每次编译都按当前源码重新算）。另外 C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">RegisterPostInitializationOutput</code> 自动注入特性定义，相当于 Go 里 generator 把标注用的接口/类型也一并生成出来。
          </p>
        </aside>
      </section>

      <!-- 4. 增量管线、调试与性能 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          增量管线、调试与性能
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Roslyn 有两代生成器接口：老的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ISourceGenerator</code>（Roslyn 3.8）和现在的 <strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IIncrementalGenerator</code></strong>（Roslyn 4.0）。新项目应当只写后者——它在 IDE 里每次按键、每次增量编译时都只重跑「输入真正变化」的那一小段，而不是全量重算。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ISourceGenerator</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">IIncrementalGenerator</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">核心方法</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Execute(GeneratorExecutionContext)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Initialize(IncrementalGeneratorInitializationContext)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">执行模型</td>
                <td class="px-4 py-2 border border-slate-200">一次性全量扫描</td>
                <td class="px-4 py-2 border border-slate-200">声明式管道：SyntaxProvider → transform → 输出</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">缓存</td>
                <td class="px-4 py-2 border border-slate-200">无，每次编译全跑</td>
                <td class="px-4 py-2 border border-slate-200">按值相等比较，未变化节点跳过下游</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">按特性筛选</td>
                <td class="px-4 py-2 border border-slate-200">手写遍历所有语法节点</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ForAttributeWithMetadataName</code>（4.3+）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">推荐度</td>
                <td class="px-4 py-2 border border-slate-200">仅维护老代码</td>
                <td class="px-4 py-2 border border-slate-200"><strong>新项目的唯一选择</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">让缓存真正生效：模型要「值相等」</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          增量生成器的性能来自「输入模型和上次相等，就不重新生成」。因此管道里传递的模型必须实现<strong>结构化相等</strong>：两个不同实例只要内容一样，就应判定相等。用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code>（全部字段是 string/值类型时）或手写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEquatable&lt;T&gt;</code> 的结构体都可以。注意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ImmutableArray&lt;T&gt;</code> 默认比较的是底层数组引用，直接塞进模型会让缓存频繁失效。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="incrementalModelCode" title="值相等的模型（片段）" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">调试与查看生成物</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          生成器跑在编译进程里，看不到输出？两个开关就能解决：在<strong>消费端</strong> csproj 打开 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EmitCompilerGeneratedFiles</code>，生成文件会落到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj/Generated/&lt;生成器程序集&gt;/&lt;生成器全名&gt;/&lt;hintName&gt;</code>（例如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj/Generated/MyGenerators/MyGenerators.AutoToStringGenerator/User.g.cs</code>），可直接打开对照；想下断点，就在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Initialize</code> 开头加 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Debugger.Launch()</code>，并把编译改成非共享进程。
        </p>
        <div class="mb-4">
          <Code language="text" :code="debugCsproj" title="Consumer.csproj（调试配置片段）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="debugSnippet" title="调试点与诊断上报（片段）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="debugCommands" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Visual Studio / Rider 的解决方案资源管理器里「Dependencies → Analyzers → 你的生成器」也能直接展开看生成文件，不用改 csproj。构建时加 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet build -bl</code> 生成 MSBuild 二进制日志，用 MSBuild Structured Log Viewer 可以看到每个 analyzer/generator 的耗时，定位「是不是我的生成器拖慢了编译」。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>生成器<strong>必须是确定性的</strong>：同一份输入，每次构建生成完全相同的代码。不要在生成器里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">DateTime.Now</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Guid.NewGuid()</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Random</code> 或遍历无序集合来拼输出；否则不仅破坏增量缓存（永远判定变化），还会破坏可复现构建（同一提交每次生成的 DLL 不一样）。另外生成器里不要做耗时 IO、不要扫描整棵语法树，也不要引用只有运行时才存在的包（analyzer 依赖需随包一起分发）。</p>
        </aside>
      </section>

      <!-- 5. 实战：DTO 映射生成器 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战：DTO 映射生成器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「实体转 DTO」是源生成器最典型的生产场景。手写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToDto()</code> 又臭又长，用 AutoMapper 这类反射映射库又有运行时开销与 AOT 问题（新版本虽支持源生成，但思路一样）。下面我们把上一节升级成实用版：给实体类标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[AutoDto]</code>，编译期自动生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UserEntityDto</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToDto()</code> 扩展方法。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="dtoGeneratorCode" title="AutoDtoGenerator.cs（放在 MyGenerators 项目）" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="dtoConsumerProgram" title="Program.cs（消费端）" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="dtoOutput" title="📟 Terminal" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          编译后生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">UserEntityDto.g.cs</code>：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="dtoGenerated" title="UserEntityDto.g.cs（生成产物）" />
        </div>

        <h3 class="text-slate-800 font-semibold mb-2 mt-6">典型应用场景</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>序列化</strong>：System.Text.Json 源生成、MessagePack / protobuf 的代码生成，避免反射、支持 AOT。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DTO / 对象映射</strong>：Mapperly、Mapster 源生成、本文的 AutoDto——编译期生成强类型映射。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DI 自动注册</strong>：给服务标 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Inject]</code>，生成器生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">services.AddScoped&lt;IFoo, Foo&gt;()</code> 注册代码（Injectio 等），下一节 DI 正好会用到容器注册。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志与验证</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[LoggerMessage]</code> 生成零装箱日志方法；基于特性的校验、通知、命令绑定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>互操作与路由</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[LibraryImport]</code> 生成 P/Invoke 封送代码；ASP.NET Core minimal API / Razor 组件生成请求处理代码。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>源生成器的能力边界要想清楚：它能「<strong>新增</strong>代码」，不能改写已有方法体（那是 Rewriter/代码修复的事）；它只能看到<strong>编译期符号</strong>，拿不到运行时值（若要「按数据库表生成 DTO」，得先用另一个工具/构建步骤生成模型，再让源生成器处理模型）。另外生成类型名、扩展方法类名都可能与手写代码冲突（如已存在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">UserEntityDto</code> 会报 CS0101），生产生成器应支持命名后缀配置与 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">[AutoDtoIgnore]</code>、嵌套类型等扩展点；不要提交或手改 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">obj/Generated/</code> 下的文件，构建时会重新生成覆盖。</p>
        </aside>
      </section>

      <!-- 6. 分析器与代码修复 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          分析器与代码修复简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          源生成器只是 Roslyn 分析器家族的一员。另外两个常见成员是 <strong>DiagnosticAnalyzer</strong>（编译期静态检查，报 warning/error）和 <strong>CodeFixProvider</strong>（在 IDE 里给诊断提供「一键修复」灯泡）。它们和生成器一样，都以 analyzer 程序集形式通过 NuGet 或 ProjectReference 接入，在开发者写代码时实时运行。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DiagnosticAnalyzer</strong>：继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DiagnosticAnalyzer</code>，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DiagnosticDescriptor</code> 定义规则，在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Initialize</code> 里注册语法节点/符号/操作回调，发现问题时 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ReportDiagnostic</code>。运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet build</code> 时它会出现在构建输出里，IDE 里显示波浪线。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CodeFixProvider</strong>：继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CodeFixProvider</code>，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FixableDiagnosticIds</code> 声明能修哪些规则，在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RegisterCodeFixesAsync</code> 里注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CodeAction</code>（替换语法节点 / 改写文档）。实现它需要额外引用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Microsoft.CodeAnalysis.CSharp.Workspaces</code>。批量修复可交给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FixAllProvider</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>CLI 侧可用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet format analyzers</code> 自动应用可修复项，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--verify-no-changes</code> 可在 CI 里卡住未修复的告警。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="analyzerCode" title="NoConsoleWriteAnalyzer.cs（示例）" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          DiagnosticAnalyzer ≈ ESLint / TypeScript 类型检查规则；CodeFixProvider ≈ 编辑器的 Quick Fix（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">eslint --fix</code> 或 VS Code 灯泡「Add missing import」）；源生成器 ≈ 构建期代码生成插件。三者都跑在「写代码 / 构建」阶段，都不进入最终运行时。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          DiagnosticAnalyzer 对应 Go 生态的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go vet</code>（编译器自带的静态检查）和 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">staticcheck</code>；CodeFixProvider 对应 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">gopls</code> 的 quick fix（比如「Add missing return」「Simplify range」）。差别在于 C# 的分析器和代码修复以同一个 Roslyn 插件模型分发、可随项目引用启停，还能配合规则级别配置（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">.editorconfig</code> 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">dotnet_diagnostic.DEMO001.severity</code>）。
          </p>
        </aside>
      </section>

      <!-- 7. 常见错误与最佳实践 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与最佳实践
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生成器没生效</strong>：先查消费端 csproj 有没有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OutputItemType="Analyzer"</code>，再查生成器类有没有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Generator]</code> 且 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public</code>、是否继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IIncrementalGenerator</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用旧接口 + 每次全量扫描</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ISourceGenerator</code> 没有缓存，项目一大、IDE 每次输入都重跑；新项目一律 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IIncrementalGenerator</code>，并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ForAttributeWithMetadataName</code> 精准筛选。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模型不满足值相等</strong>：管道里传的对象若默认引用相等（或含 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ImmutableArray&lt;T&gt;</code>），每次都被视为变化，增量缓存形同虚设。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>输出不确定</strong>：用时间戳、随机数、并行遍历顺序拼源码，导致生成文件每次不同，增量缓存和可复现构建一起翻车。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生成代码缺 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">// &lt;auto-generated/&gt;</code> 与 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">#nullable</code> 控制</strong>：工具和后续分析器可能对该文件报一堆噪声警告；建议固定头部注释并按需 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">#nullable enable</code>（本例为简单起见在 DTO 里用了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">#nullable disable</code>，生产应根据属性可空性生成对应标注）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘记 partial</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">JsonSerializerContext</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[GeneratedRegex]</code> 所在类与方法、以及被生成器扩展的类都必须是 partial。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>把生成器当运行时反射用</strong>：试图在生成器里读取环境、配置、程序集动态类型——这些在编译期都不可见，方向就错了。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeCode" title="反模式对照（片段）" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>① 能用内置生成器（JSON、正则、日志、Interop）就不自己写；② 自写生成器优先 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">IIncrementalGenerator</code> + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ForAttributeWithMetadataName</code>，管道里传值相等的小模型，只取需要的字段；③ 特性定义用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">RegisterPostInitializationOutput</code> 注入；④ 生成文件统一开头 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">// &lt;auto-generated/&gt;</code>，输出确定、命名带唯一后缀可配置；⑤ 打开 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">EmitCompilerGeneratedFiles</code> 方便排查，但不要提交生成物；⑥ 在 CI / 发布中同时验证裁剪与 AOT 发布（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">dotnet publish -p:PublishAot=true</code> 或 trim 模式）。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选型口诀——<strong>类型在编译期已知、调用在热路径、需要 AOT/Trim 友好</strong> → 源生成；<strong>运行时动态加载类型、用户可配置映射、一次性脚本</strong> → 反射。很多现代库会「两条路都留」：默认反射，开启源生成/AOT 时切换到生成代码（System.Text.Json 正是如此）。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">easyjson</code> 生成器也踩过同样的坑：输出不确定、模型比较靠字符串、生成文件提交进仓库但偶尔忘了重新生成。C# 源生成器用「编译器内执行 + 增量缓存」缓解了「忘了重新生成」的问题，但「确定性与值相等模型」这两条设计原则和 Go 代码生成工具是一模一样的。另外下节要讲的 DI 注册，在 Go 里常靠 Wire 编译期生成装配代码，思路也与源生成器相通。
          </p>
        </aside>
      </section>

      <!-- 8. 小结 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API / 概念</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Generator]</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">IIncrementalGenerator</code></td><td class="px-4 py-2 border border-slate-200">源生成器入口，<code class="bg-slate-100 px-1 rounded text-xs font-mono">Initialize</code> 里搭建增量管道</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RegisterPostInitializationOutput</code></td><td class="px-4 py-2 border border-slate-200">无条件注入源码（通常用来提供特性定义）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ForAttributeWithMetadataName</code></td><td class="px-4 py-2 border border-slate-200">按特性精准筛选目标符号，transform 成模型</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RegisterSourceOutput</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">AddSource</code></td><td class="px-4 py-2 border border-slate-200">输出生成的源码文件（hintName 唯一）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">JsonSerializerContext</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">[JsonSerializable]</code></td><td class="px-4 py-2 border border-slate-200">System.Text.Json 源生成，替代反射序列化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[GeneratedRegex]</code></td><td class="px-4 py-2 border border-slate-200">编译期生成正则引擎代码（partial 方法）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">OutputItemType="Analyzer"</code></td><td class="px-4 py-2 border border-slate-200">让 MSBuild 把项目引用当分析器交给编译器</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EmitCompilerGeneratedFiles</code></td><td class="px-4 py-2 border border-slate-200">把生成文件写到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">obj/Generated/</code>，便于调试排查</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DiagnosticAnalyzer</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">CodeFixProvider</code></td><td class="px-4 py-2 border border-slate-200">编译期静态检查 + IDE 一键修复</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话记住</strong>：源生成器 = 「在编译器里运行、把反射要做的事提前成强类型代码」的 Roslyn 插件。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>核心价值</strong>：启动快、零反射、对 Trimming / Native AOT 友好、错误提前到编译期、生成物可见可调试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个必踩点</strong>：netstandard2.0 + Roslyn 版本对齐；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OutputItemType="Analyzer"</code> 别漏；模型值相等 + 输出确定性才有真增量。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 下节预告：</strong>很多现代库（如 Injectio）用源生成器自动生成依赖注入注册代码。下一节进入 <strong>依赖注入与 IoC 容器</strong>：构造函数注入、<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ServiceCollection</code> 的三大生命周期、Scoped 被 Singleton 捕获的经典陷阱，以及 Options 模式——为后面的 ASP.NET Core Web API 打地基。</p>
        </aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-7-2-span-memory'" text="← 上一节：Span&lt;T&gt; 与 Memory&lt;T&gt;" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-7-4-di-ioc'" text="下一节：依赖注入与 IoC 容器 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要源生成器" },
  { id: "sec-2", name: "内置源生成器：JSON 与正则" },
  { id: "sec-3", name: "编写第一个源生成器" },
  { id: "sec-4", name: "增量管线、调试与性能" },
  { id: "sec-5", name: "实战：DTO 映射生成器" },
  { id: "sec-6", name: "分析器与代码修复" },
  { id: "sec-7", name: "常见错误与最佳实践" },
  { id: "sec-8", name: "小结" },
]

const ex1JsonRegex = `using System;
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Text.RegularExpressions;

var product = new Product(1, "机械键盘", 399.00m);

// 复用源生成上下文的元数据，同时让中文不转义，输出更好读
var options = new JsonSerializerOptions(AppJsonContext.Default.Options)
{
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,
};

string json = JsonSerializer.Serialize(product, options);
Console.WriteLine(json);

var restored = JsonSerializer.Deserialize<Product>(json, options);
Console.WriteLine($"反序列化: {restored}");

Console.WriteLine("邮箱校验: " + Patterns.Email().IsMatch("dev@example.com"));
Console.WriteLine("手机号匹配: " + Patterns.Phone().Match("电话 138-1234").Value);

[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
[JsonSerializable(typeof(Product))]
internal partial class AppJsonContext : JsonSerializerContext { }

internal static partial class Patterns
{
    [GeneratedRegex(@"^[a-z0-9._%+-]+@[a-z0-9.-]+\\.[a-z]{2,}$", RegexOptions.IgnoreCase)]
    public static partial Regex Email();

    [GeneratedRegex(@"\\d{3}-\\d{4}")]
    public static partial Regex Phone();
}

internal sealed record Product(int Id, string Name, decimal Price);`

const ex1Output = `$ dotnet run
{"id":1,"name":"机械键盘","price":399.00}
反序列化: Product { Id = 1, Name = 机械键盘, Price = 399.00 }
邮箱校验: True
手机号匹配: 138-1234`

const projectLayout = `MySolution/
├── MyGenerators/               # 生成器库（netstandard2.0）
│   ├── MyGenerators.csproj
│   └── AutoToStringGenerator.cs
└── Consumer/                   # 消费端控制台（net8.0）
    ├── Consumer.csproj
    └── Program.cs`

const setupCommands = `$ dotnet new classlib -n MyGenerators -f netstandard2.0
$ dotnet new console -n Consumer
$ dotnet add MyGenerators/MyGenerators.csproj package Microsoft.CodeAnalysis.CSharp --version 4.8.0`

const genCsproj = `<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <EnforceExtendedAnalyzerRules>true</EnforceExtendedAnalyzerRules>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="4.8.0" PrivateAssets="all" />
  </ItemGroup>
</Project>`

const genCode = `using System.Collections.Immutable;
using System.Linq;
using System.Text;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp.Syntax;

namespace MyGenerators;

[Generator]
public sealed class AutoToStringGenerator : IIncrementalGenerator
{
    private const string AttributeSource = """
        // <auto-generated/>
        namespace MyApp;
        [System.AttributeUsage(System.AttributeTargets.Class)]
        public sealed class AutoToStringAttribute : System.Attribute { }
        """;

    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        // 1) 无条件追加：把特性源码直接注入编译
        context.RegisterPostInitializationOutput(ctx =>
            ctx.AddSource("AutoToStringAttribute.g.cs", AttributeSource));

        // 2) 找到标了 [AutoToString] 的类
        var classProvider = context.SyntaxProvider
            .ForAttributeWithMetadataName(
                "MyApp.AutoToStringAttribute",
                predicate: static (node, _) => node is ClassDeclarationSyntax,
                transform: static (ctx, _) => GetClassInfo(ctx))
            .Where(static info => info is not null);

        // 3) 每个类生成一个 partial 文件
        context.RegisterSourceOutput(classProvider, static (spc, info) =>
            spc.AddSource($"{info!.Name}.g.cs", Generate(info)));
    }

    private static ClassInfo? GetClassInfo(GeneratorAttributeSyntaxContext ctx)
    {
        if (ctx.TargetSymbol is not INamedTypeSymbol type)
            return null;

        var props = type.GetMembers()
            .OfType<IPropertySymbol>()
            .Where(p => p.DeclaredAccessibility == Accessibility.Public && !p.IsStatic)
            .Select(p => p.Name)
            .ToImmutableArray();

        var ns = type.ContainingNamespace.IsGlobalNamespace
            ? ""
            : type.ContainingNamespace.ToDisplayString();

        return new ClassInfo(type.Name, ns, props);
    }

    private static string Generate(ClassInfo info)
    {
        var sb = new StringBuilder();
        sb.AppendLine("// <auto-generated/>");
        sb.AppendLine("#nullable enable");

        bool hasNs = info.Namespace.Length > 0;
        if (hasNs)
        {
            sb.AppendLine($"namespace {info.Namespace}");
            sb.AppendLine("{");
        }

        sb.AppendLine($"partial class {info.Name}");
        sb.AppendLine("{");
        sb.AppendLine("    public override string ToString() =>");
        var parts = info.Properties.Select(p => $"{p} = {{{p}}}");
        sb.AppendLine("        $\\"" + info.Name + " {{ " + string.Join(", ", parts) + " }}\\";");
        sb.AppendLine("}");

        if (hasNs)
            sb.AppendLine("}");

        return sb.ToString();
    }

    private sealed class ClassInfo
    {
        public ClassInfo(string name, string ns, ImmutableArray<string> properties)
        {
            Name = name;
            Namespace = ns;
            Properties = properties;
        }

        public string Name { get; }
        public string Namespace { get; }
        public ImmutableArray<string> Properties { get; }
    }
}`

const consumerCsproj = `<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
    <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../MyGenerators/MyGenerators.csproj"
                      OutputItemType="Analyzer"
                      ReferenceOutputAssembly="false" />
  </ItemGroup>
</Project>`

const consumerProgram = `using System;
using MyApp;

var user = new User("Alice", 30);
Console.WriteLine(user);

[AutoToString]
public partial class User
{
    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }

    public string Name { get; }
    public int Age { get; }
}`

const ex2Output = `$ dotnet run
User { Name = Alice, Age = 30 }`

const generatedToString = `// <auto-generated/>
#nullable enable
partial class User
{
    public override string ToString() =>
        $"User {{ Name = {Name}, Age = {Age} }}";
}`

const incrementalModelCode = `// 管道里传递的模型：手写值相等（netstandard2.0 没有 record 的 init 支持，用 struct 更省心）
private readonly struct ClassInfo : IEquatable<ClassInfo>
{
    public ClassInfo(string name, string signature)
    {
        Name = name;
        Signature = signature;   // 例如 "Name;Age"，把属性列表压成签名
    }

    public string Name { get; }
    public string Signature { get; }

    public bool Equals(ClassInfo other) =>
        Name == other.Name && Signature == other.Signature;

    public override bool Equals(object? obj) =>
        obj is ClassInfo other && Equals(other);

    public override int GetHashCode() =>
        (Name.GetHashCode() * 397) ^ Signature.GetHashCode();
}`

const debugCsproj = `<!-- 放在消费端 csproj 的 PropertyGroup 里 -->
<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
<CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
<!-- 关闭编译服务器，让生成器跑在当前构建进程，便于附加调试器 -->
<UseSharedCompilation>false</UseSharedCompilation>`

const debugSnippet = `// 生成器 Initialize 开头：弹窗选择调试器（仅调试时使用，发布前删掉）
#if DEBUG
if (!System.Diagnostics.Debugger.IsAttached)
    System.Diagnostics.Debugger.Launch();
#endif

// 生成器里上报诊断：构建输出 / IDE 错误列表可见
spc.ReportDiagnostic(Diagnostic.Create(
    new DiagnosticDescriptor(
        id: "GEN001",
        title: "类没有可生成的属性",
        messageFormat: "类 {0} 没有任何 public 实例属性",
        category: "Generator",
        defaultSeverity: DiagnosticSeverity.Warning,
        isEnabledByDefault: true),
    Location.None,
    info.Name));`

const debugCommands = `$ dotnet build --no-incremental     # 强制全量重编译，避免旧缓存干扰
$ ls obj/Generated/MyGenerators/MyGenerators.AutoToStringGenerator/
User.g.cs
$ dotnet build -bl                  # 生成 msbuild.binlog，可查看各 analyzer 耗时`

const dtoGeneratorCode = `using System.Collections.Immutable;
using System.Linq;
using System.Text;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp.Syntax;

namespace MyGenerators;

[Generator]
public sealed class AutoDtoGenerator : IIncrementalGenerator
{
    private const string AttributeSource = """
        // <auto-generated/>
        namespace MyApp;
        [System.AttributeUsage(System.AttributeTargets.Class)]
        public sealed class AutoDtoAttribute : System.Attribute { }
        """;

    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        context.RegisterPostInitializationOutput(ctx =>
            ctx.AddSource("AutoDtoAttribute.g.cs", AttributeSource));

        var entityProvider = context.SyntaxProvider
            .ForAttributeWithMetadataName(
                "MyApp.AutoDtoAttribute",
                predicate: static (node, _) => node is ClassDeclarationSyntax,
                transform: static (ctx, _) => GetEntity(ctx))
            .Where(static info => info is not null);

        context.RegisterSourceOutput(entityProvider, static (spc, info) =>
            spc.AddSource($"{info!.Name}Dto.g.cs", Generate(info)));
    }

    private static EntityInfo? GetEntity(GeneratorAttributeSyntaxContext ctx)
    {
        if (ctx.TargetSymbol is not INamedTypeSymbol type)
            return null;

        var props = type.GetMembers()
            .OfType<IPropertySymbol>()
            .Where(p => p.DeclaredAccessibility == Accessibility.Public
                        && !p.IsStatic
                        && !p.IsIndexer)
            .Select(p => new PropInfo(
                p.Name,
                p.Type.ToDisplayString(SymbolDisplayFormat.FullyQualifiedFormat)))
            .ToImmutableArray();

        var ns = type.ContainingNamespace.IsGlobalNamespace
            ? ""
            : type.ContainingNamespace.ToDisplayString();

        return new EntityInfo(type.Name, ns, props);
    }

    private static string Generate(EntityInfo info)
    {
        var sb = new StringBuilder();
        sb.AppendLine("// <auto-generated/>");
        sb.AppendLine("#nullable disable");

        bool hasNs = info.Namespace.Length > 0;
        if (hasNs)
        {
            sb.AppendLine($"namespace {info.Namespace}");
            sb.AppendLine("{");
        }

        sb.AppendLine($"public sealed class {info.Name}Dto");
        sb.AppendLine("{");
        foreach (var p in info.Properties)
            sb.AppendLine($"    public {p.Type} {p.Name} {{ get; set; }}");
        sb.AppendLine("}");
        sb.AppendLine();
        sb.AppendLine("public static partial class AutoDtoExtensions");
        sb.AppendLine("{");
        sb.AppendLine($"    public static {info.Name}Dto ToDto(this {info.Name} source) => new {info.Name}Dto");
        sb.AppendLine("    {");
        foreach (var p in info.Properties)
            sb.AppendLine($"        {p.Name} = source.{p.Name},");
        sb.AppendLine("    };");
        sb.AppendLine("}");

        if (hasNs)
            sb.AppendLine("}");

        return sb.ToString();
    }

    private sealed class PropInfo
    {
        public PropInfo(string name, string type) { Name = name; Type = type; }
        public string Name { get; }
        public string Type { get; }
    }

    private sealed class EntityInfo
    {
        public EntityInfo(string name, string ns, ImmutableArray<PropInfo> properties)
        {
            Name = name;
            Namespace = ns;
            Properties = properties;
        }
        public string Name { get; }
        public string Namespace { get; }
        public ImmutableArray<PropInfo> Properties { get; }
    }
}`

const dtoConsumerProgram = `using System;
using MyApp;

var entity = new UserEntity { Id = 7, Name = "Alice", Balance = 128.50m };
var dto = entity.ToDto();
Console.WriteLine($"DTO: {dto.Id} / {dto.Name} / {dto.Balance}");

[AutoDto]
public partial class UserEntity
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Balance { get; set; }
}`

const dtoOutput = `$ dotnet run
DTO: 7 / Alice / 128.50`

const dtoGenerated = `// <auto-generated/>
#nullable disable
public sealed class UserEntityDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Balance { get; set; }
}

public static partial class AutoDtoExtensions
{
    public static UserEntityDto ToDto(this UserEntity source) => new UserEntityDto
    {
        Id = source.Id,
        Name = source.Name,
        Balance = source.Balance,
    };
}`

const analyzerCode = `using System.Collections.Immutable;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;
using Microsoft.CodeAnalysis.Diagnostics;

[DiagnosticAnalyzer(LanguageNames.CSharp)]
public sealed class NoConsoleWriteAnalyzer : DiagnosticAnalyzer
{
    private static readonly DiagnosticDescriptor Rule = new(
        id: "DEMO001",
        title: "避免直接使用 Console.WriteLine",
        messageFormat: "方法 '{0}' 应改用 ILogger",
        category: "Design",
        defaultSeverity: DiagnosticSeverity.Warning,
        isEnabledByDefault: true);

    public override ImmutableArray<DiagnosticDescriptor> SupportedDiagnostics =>
        ImmutableArray.Create(Rule);

    public override void Initialize(AnalysisContext context)
    {
        context.ConfigureGeneratedCodeAnalysis(GeneratedCodeAnalysisFlags.None);
        context.EnableConcurrentExecution();
        context.RegisterSyntaxNodeAction(AnalyzeInvocation, SyntaxKind.InvocationExpression);
    }

    private static void AnalyzeInvocation(SyntaxNodeAnalysisContext ctx)
    {
        var invocation = (InvocationExpressionSyntax)ctx.Node;
        if (invocation.Expression is MemberAccessExpressionSyntax access &&
            access.ToString() == "Console.WriteLine")
        {
            ctx.ReportDiagnostic(
                Diagnostic.Create(Rule, invocation.GetLocation(), "Console.WriteLine"));
        }
    }
}

// 配套代码修复（需引用 Microsoft.CodeAnalysis.CSharp.Workspaces）：
// [ExportCodeFixProvider(LanguageNames.CSharp, Name = nameof(NoConsoleWriteCodeFix)), Shared]
// public sealed class NoConsoleWriteCodeFix : CodeFixProvider
// {
//     public override ImmutableArray<string> FixableDiagnosticIds =>
//         ImmutableArray.Create("DEMO001");
//     public override FixAllProvider GetFixAllProvider() =>
//         WellKnownFixAllProviders.BatchFixer;
//     public override Task RegisterCodeFixesAsync(CodeFixContext context)
//         => Task.CompletedTask;   // 实际项目：找到节点，替换为 logger.LogInformation(...)
// }`

const mistakeCode = `// ❌ 每次构建输出都可能不同 → 破坏增量缓存和可复现构建
string badClassName = "Generated_" + DateTime.Now.Ticks;

// ✅ 输出只由输入符号决定
string goodClassName = $"{info.Name}Extensions";

// ❌ 重活：扫描全部语法节点自己找目标（大项目编译变慢）
var slow = context.SyntaxProvider.CreateSyntaxProvider(
    predicate: static (node, _) => node is ClassDeclarationSyntax,
    transform: static (ctx, _) => ctx.SemanticModel.GetDeclaredSymbol(ctx.Node));

// ✅ 精准按特性筛选（Roslyn 4.3+），只触及相关类型
var fast = context.SyntaxProvider.ForAttributeWithMetadataName(
    "MyApp.AutoDtoAttribute",
    predicate: static (node, _) => node is ClassDeclarationSyntax,
    transform: static (ctx, _) => GetEntity(ctx));

// ❌ 传 ImmutableArray 且没做值相等包装 → 每次都被判定为变化
private sealed class BadInfo
{
    public ImmutableArray<string> Props { get; set; }
}

// ✅ 传压缩后的签名或实现 IEquatable 的模型
private readonly struct GoodInfo : IEquatable<GoodInfo>
{
    public string Signature { get; }   // "Name;Age"
    public bool Equals(GoodInfo other) => Signature == other.Signature;
    public override bool Equals(object? obj) => obj is GoodInfo o && Equals(o);
    public override int GetHashCode() => Signature.GetHashCode();
}`
</script>

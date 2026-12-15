<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">C# 介绍</h1>
          <p class="text-sm text-slate-500 mt-1">由 Anders Hejlsberg 设计 · 跑在 .NET 上的现代多范式语言 · 游戏与后端通吃</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段0 · 概览</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概览 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          欢迎来到 C# 的世界
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>C#</strong>（读作 “C Sharp”，中文常写作 “C 井”）是微软推出的一门
          <strong>强类型、静态类型、面向对象且融合函数式特性</strong>的通用编程语言。
          它的语法血统来自 C 家族（C / C++ / Java），但吸收了 Delphi、F#、TypeScript 等语言的现代设计，
          在「开发效率」与「运行性能」之间取得了很好的平衡。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多人会把 C# 和 <strong>.NET</strong> 混为一谈。记住这句话就够了：
          <strong>C# 是语言，.NET 是平台</strong>。你写的 C# 源代码由 Roslyn 编译器编译成中间语言（IL），
          再交给 .NET 运行时（CLR）执行；.NET 同时提供庞大的基础类库、SDK 与工具链。
          同一门 C# 语言可以写控制台工具、Web API、桌面应用、云服务，也能写 Unity / Godot 游戏。
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
          <div class="bg-slate-50 rounded-xl p-4 border border-slate-100">
            <p class="font-semibold text-slate-700 mb-1">🛡️ 安全（Safe）</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              默认运行在托管环境中，由运行时负责内存边界检查与类型校验，
              配合可空引用类型（Nullable Reference Types）在编译期拦截空指针这类高频错误。
            </p>
          </div>
          <div class="bg-slate-50 rounded-xl p-4 border border-slate-100">
            <p class="font-semibold text-slate-700 mb-1">⚡ 高效（Productive &amp; Fast）</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              高级语法写起来行云流水（LINQ、模式匹配、记录类型），
              同时 JIT 与 Native AOT 能把热路径优化到接近原生代码的性能。
            </p>
          </div>
          <div class="bg-slate-50 rounded-xl p-4 border border-slate-100">
            <p class="font-semibold text-slate-700 mb-1">🧬 现代（Modern）</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              每年持续演进：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async/await</code>、
              <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code>、
              模式匹配、集合表达式等特性被吸收进语言，而不是靠第三方库拼凑。
            </p>
          </div>
          <div class="bg-slate-50 rounded-xl p-4 border border-slate-100">
            <p class="font-semibold text-slate-700 mb-1">🌍 跨平台（Cross-platform）</p>
            <p class="text-sm text-slate-600 leading-relaxed">
              现代 .NET 原生支持 Windows、Linux、macOS，代码写一次即可在容器与云服务器上运行，
              早已不是「只能写 Windows 软件」的旧印象。
            </p>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 与 .NET 的关系，就像 <strong>TypeScript 与 Node.js + V8</strong> 的关系——TS 负责语言层面（语法、类型、编译成 JS），
          运行时负责把编译产物跑起来。有趣的是，C# 和 TypeScript 的设计者都是 <strong>Anders Hejlsberg</strong>，
          两者在语法上也有大量相似之处（类、接口、泛型、async/await、lambda、可选参数）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          学习 C# <strong>不需要</strong>先成为 Windows 或 Visual Studio 专家。在 Linux、macOS、Windows 上装好 .NET SDK 后，
          用 <code class="bg-blue-100 px-1 py-0.5 rounded text-xs font-mono">dotnet new console</code> 就能开始写代码；
          VS Code + C# Dev Kit 或 JetBrains Rider 都是非常好的跨平台选择。
          </p>
        </aside>
      </section>

      <!-- 2. 来历与发展史 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          📜 语言来历与发展史
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 由丹麦计算机科学家 <strong>Anders Hejlsberg</strong>（这位传奇人物此前还主导了 Turbo Pascal 与 Delphi）在微软带队设计。
          它的诞生背景是 1990 年代末的 Java 浪潮：微软需要一个面向 .NET 平台的现代面向对象语言，
          于是 <strong>2000 年</strong> .NET 平台首次公开，<strong>2002 年</strong> C# 1.0 随 .NET Framework 1.0 正式发布。
          最初的 C# 吸收了 Java 的 GC、单继承与接口体系，又加入了属性（property）、委托（delegate）与值类型（struct）等改进。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">年份 / 版本</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">里程碑特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">为什么重要</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2002 · C# 1.0</td>
                <td class="px-4 py-2 border border-slate-200">托管代码、GC、类与接口、委托、属性</td>
                <td class="px-4 py-2 border border-slate-200">随 .NET Framework 1.0 发布，奠定安全高效的企业开发基础</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2005 · C# 2.0</td>
                <td class="px-4 py-2 border border-slate-200">泛型、可空值类型、匿名方法、分部类</td>
                <td class="px-4 py-2 border border-slate-200">泛型是<strong>运行时真泛型</strong>，泛型集合既安全又高性能</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2007 · C# 3.0</td>
                <td class="px-4 py-2 border border-slate-200">LINQ、Lambda、扩展方法、var、匿名类型</td>
                <td class="px-4 py-2 border border-slate-200">把查询能力直接做进语言，集合处理体验质变</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2012 · C# 5.0</td>
                <td class="px-4 py-2 border border-slate-200">async / await</td>
                <td class="px-4 py-2 border border-slate-200">异步代码写得像同步一样直观，大量被其他语言借鉴</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2019 · C# 8.0</td>
                <td class="px-4 py-2 border border-slate-200">可空引用类型、async 流、using 声明、范围与索引</td>
                <td class="px-4 py-2 border border-slate-200">在编译期暴露可能的 null 解引用，显著减少线上崩溃</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2020 · C# 9.0</td>
                <td class="px-4 py-2 border border-slate-200">record、init 属性、顶级语句、模式匹配增强</td>
                <td class="px-4 py-2 border border-slate-200">写不可变数据模型与脚本式小工具更轻松</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">2021–2025 · C# 10–14</td>
                <td class="px-4 py-2 border border-slate-200">文件作用域命名空间、全局 using、记录结构体、原始字符串、required、主构造函数、集合表达式</td>
                <td class="px-4 py-2 border border-slate-200">持续提纯语法，减少样板代码，保持每年一版的演进节奏</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>平台层面的演进同样关键：</strong>早期的 .NET Framework 只运行在 Windows 上。
          微软在 2016 年推出跨平台开源的 <strong>.NET Core</strong>，并在 <strong>2020 年 .NET 5</strong> 将两条线正式合并，
          从此统一称为 <strong>.NET</strong>（按年号命名：.NET 5 / 6 / 7 / 8 / 9 / 10……）。
          .NET 6、.NET 8 是长期支持版（LTS），.NET 7、.NET 9 是标准支持版（STS）。
          在这一框架下，同一套 C# 代码可以跑在 Windows、Linux、macOS、容器、浏览器（Blazor WebAssembly）乃至移动端（.NET MAUI）。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>在游戏开发领域</strong>，C# 是当之无愧的主流脚本语言：<strong>Unity</strong> 几乎所有游戏逻辑都用 C# 编写
          （由 Unity 自带的 Mono / IL2CPP 运行时执行）；开源引擎 <strong>Godot</strong> 也提供官方 .NET 版本，
          支持用 C# 写节点脚本并调用完整的 .NET 生态。对于独立游戏开发者来说，C# 是「做游戏 + 写后端/工具」的双料选手。
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-4 text-sm">
          <div class="bg-cyan-50 rounded-xl p-3 border border-cyan-100">
            <p class="font-semibold text-cyan-800 mb-1">2002 · .NET Framework</p>
            <p class="text-slate-600">Windows 专属，C# 1.0 登场</p>
          </div>
          <div class="bg-cyan-50 rounded-xl p-3 border border-cyan-100">
            <p class="font-semibold text-cyan-800 mb-1">2016 · .NET Core</p>
            <p class="text-slate-600">开源 + 跨平台，Linux 也能跑</p>
          </div>
          <div class="bg-cyan-50 rounded-xl p-3 border border-cyan-100">
            <p class="font-semibold text-cyan-800 mb-1">2020– · 统一 .NET</p>
            <p class="text-slate-600">.NET 5 起一条主线，每年 11 月发版</p>
          </div>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 与 Go 的「出生时间」很接近：Go 在 2009 年开源，C# 在 2002 年发布，两者都在云原生时代找到了自己的位置。
          区别在于路线：Go 刻意做减法（语法极少、编译成单一静态二进制、goroutine 轻量并发），
          而 C# 走「语言持续进化」路线（每年新特性、运行时 + 庞大标准库、泛型/异步/反射一应俱全）。
          Go 的 <code>go fmt</code> 与 C# 的 <code>dotnet format</code> 都有统一风格的工具，但 C# 的生态更偏向一体化 IDE 体验。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          <strong>Unity 中的 C# ≠ 最新版 C#</strong>。Unity 为了跨平台与兼容性会锁定较旧的 C# 语言版本与 API 兼容级别
          （比如 Unity 2022 LTS 大致停留在 C# 9 附近），很多新语法（主构造函数、集合表达式等）在 Unity 里可能直接报错。
          如果目标是做 Unity 游戏，请以 Unity 官方文档支持的语言版本为准，不要盲目照搬最新特性。
          </p>
        </aside>
      </section>

      <!-- 3. 语言类型与核心特点 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          ⚙️ 语言类型与核心特点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 通常被归类为 <strong>托管（managed）、静态强类型、多范式、编译型</strong>语言。
          下面挑出它最关键的几个特征，建立整体心智模型。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>托管代码与 CLR：</strong>编译器把 C# 编成 IL（中间语言），运行时 CLR 负责加载、类型安全检查、垃圾回收。
            默认靠 <strong>JIT</strong>（即时编译）在运行时把 IL 编成本机码；对启动速度/体积敏感的场景可用 <strong>Native AOT</strong> 提前编译成原生可执行文件。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>静态强类型：</strong>所有变量在编译期就有确定类型，类型不匹配直接编译失败；
            <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var</code> 只是类型推断（编译期推断），不是动态类型。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>面向对象 + 函数式：</strong>类、接口、继承、多态是基本盘；同时支持 lambda、委托、扩展方法、不可变 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code>、模式匹配，写法可以很「函数式」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>垃圾回收（GC）：</strong>对象内存自动管理，分代回收减轻停顿；但文件句柄、数据库连接、网络流等非托管资源要显式释放（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IDisposable</code>）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>async/await：</strong>基于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 的异步模型，把回调地狱变成线性代码，I/O 等待时不阻塞线程。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>LINQ：</strong>语言集成查询，用统一语法在数组、List、XML、数据库（EF Core）上做过滤、映射、排序、分组。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>泛型：</strong>运行时真泛型（reified），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;int&gt;</code> 不会装箱，性能与类型安全兼得，且支持泛型约束。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>跨平台：</strong>一份源码、一个项目文件即可编译到多个操作系统；还能通过 Blazor / MAUI 延伸到浏览器与移动端。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-2 leading-relaxed"><strong>编译与运行流程拆解：</strong></p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>你写下的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.cs</code> 源文件被 Roslyn 编译器解析、类型检查，生成 IL 与元数据（打包为 DLL）。</li>
          <li>执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code> 时，.NET 主机加载程序集并启动 CLR。</li>
          <li>CLR 验证类型安全，JIT 编译器按需把热点方法编译为当前 CPU 的本机指令。</li>
          <li>托管堆上的对象由 GC 自动回收；非托管资源由你在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dispose</code> 中释放。</li>
          <li>若使用 Native AOT，第 1 步直接产出原生机器码，跳过启动时的 JIT（代价是反射等动态特性受限）。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="linqExample" title="Program.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上面这段代码同时展示了：<strong>不可变记录</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">record</code>）、
          <strong>集合表达式</strong>与<strong>LINQ 链式查询</strong>。查询是延迟执行的——只有遍历结果时才会真正计算，
          这也是 C# 函数式风格的一个典型特征。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="asyncExample" title="AsyncDemo.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">await</code> 等待网络响应期间，
          当前线程会被释放回线程池去处理别的任务，因此 ASP.NET Core 用少量线程即可扛住大量并发请求。
          注意：<strong>不要把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">async void</code> 当作普通异步方法的返回值</strong>，
          它只适合事件处理器，普通方法应返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Task&lt;T&gt;</code>。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <strong>CLR + JIT</strong> 就像一家同时做「中央厨房 + 现点现炒」的餐厅：Roslyn 把菜谱统一成标准半成品（IL），
          顾客点单后（程序启动），厨师按当前口味现场加工（JIT 编译成对应 CPU 指令）；
          而 <strong>GC</strong> 像自动收拾餐桌的服务员——你只管吃（分配对象），不用自己收盘子（free 内存），
          但借来的餐具（文件句柄、连接）仍要记得主动归还。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">async/await</code> 和 JS 几乎一模一样，
          底层都是状态机 + Promise/Task；<code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">LINQ</code> 就像
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">array.filter().map().sort()</code>，
          但能作用于任何可枚举序列，还带延迟执行；可空引用类型（<code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">string?</code>）
          则像 TypeScript 的 <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">strictNullChecks</code>，
          只是 C# 把它做成了编译器内置的检查。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code>Task</code> + <code>async/await</code> 大致对应 Go 的 goroutine + channel 解决的同一类问题（高并发 I/O），
          但模型不同：Go 用「同步写法 + 轻量协程」，C# 用「显式 async/await + 线程池调度」。
          资源释放上，C# 的 <code>using</code>（try/finally 语法糖）对应 Go 的 <code>defer</code>；
          异常处理上，C# 的 <code>try/catch</code> 对应 Go 的 <code>error</code> 返回值，前者适合真正的异常情况，后者鼓励显式处理每个错误。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          在新项目里从一开始就开启可空引用类型（<code class="bg-emerald-100 px-1 py-0.5 rounded text-xs font-mono">&lt;Nullable&gt;enable&lt;/Nullable&gt;</code>，
          新模板默认已开启），让编译器帮你发现潜在空引用；异步方法一律加 <code>Async</code> 后缀并返回 <code>Task</code>；
          能用 <code>record</code> 表达的不可变数据就不要手写一堆样板类。
          </p>
        </aside>
      </section>

      <!-- 4. 应用领域 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎯 应用领域
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的覆盖面非常广：从你手机上玩的游戏，到企业后台的 API，再到 Windows 桌面软件与云原生工具，都有它的身影。
          对于独立游戏开发者来说，最值得关注的是 <strong>游戏</strong>、<strong>后端/工具</strong>与<strong>桌面工具链</strong>三条线。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">领域</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代表技术</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景 / 项目</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">🎮 游戏开发</td>
                <td class="px-4 py-2 border border-slate-200">Unity、Godot .NET、MonoGame、Stride</td>
                <td class="px-4 py-2 border border-slate-200">Unity 大量商业手游/独立游戏；Godot 的 C# 脚本；2D/3D 原型与工具链</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">🌐 后端服务</td>
                <td class="px-4 py-2 border border-slate-200">ASP.NET Core、Minimal API、EF Core、SignalR、gRPC</td>
                <td class="px-4 py-2 border border-slate-200">高并发 Web API、实时通信、微服务、游戏服务器（如 MagicOnion 等 gRPC 框架）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">🖥️ 桌面应用</td>
                <td class="px-4 py-2 border border-slate-200">WPF、WinUI 3、WinForms、Avalonia、.NET MAUI</td>
                <td class="px-4 py-2 border border-slate-200">Windows 企业软件、跨平台桌面工具、游戏编辑器/启动器/配表工具</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">☁️ 云原生与工具</td>
                <td class="px-4 py-2 border border-slate-200">.NET Aspire、Azure SDK、PowerShell、Source Generator</td>
                <td class="px-4 py-2 border border-slate-200">云服务 SDK、CLI 工具、构建脚本、DevOps 自动化、桌面端工具软件</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">🧩 前端 / 全栈</td>
                <td class="px-4 py-2 border border-slate-200">Blazor WebAssembly、Blazor Server、Blazor Hybrid</td>
                <td class="px-4 py-2 border border-slate-200">用 C# 而不是 JS 写交互式 Web 界面，适合 .NET 团队快速做管理后台</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <strong>Blazor</strong> 可以理解为「用 C# 写 Vue/React 组件」：WebAssembly 模式下代码直接跑在浏览器里，
          Server 模式下通过 SignalR 实时通道与后端保持状态同步。不过前端生态目前仍以 JS/TS 为主，
          Blazor 更适合已有 .NET 后端、想要前后端统一语言的团队；做独立游戏则通常不需要它。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          如果把 Go  backend 和 ASP.NET Core 放在一起看：Go 的 <code>net/http</code> + Gin/Echo 像 ASP.NET Core 的
          Minimal API；Go 的 <code>encoding/json</code> 像 <code>System.Text.Json</code>；Go 的
          <code>database/sql</code> / GORM 像 ADO.NET / EF Core；Go 的 <code>context.Context</code> 取消传播，
          在 C# 里对应的是 <code>CancellationToken</code>。两者都能写高性能 API，差别更多在团队熟悉度与生态库存。
          </p>
        </aside>
      </section>

      <!-- 5. 与其他语言对比 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🆕 C# 与其他语言对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          你已经学过 TypeScript / Go，可能也接触过 Python。把它们放在同一张表里横向对比，能快速定位 C# 的坐标。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">TypeScript</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Python</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型系统</td>
                <td class="px-4 py-2 border border-slate-200">静态强类型（可空引用类型）</td>
                <td class="px-4 py-2 border border-slate-200">静态强类型</td>
                <td class="px-4 py-2 border border-slate-200">静态类型（编译为 JS 后类型擦除）</td>
                <td class="px-4 py-2 border border-slate-200">动态类型（可加类型注解）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运行方式</td>
                <td class="px-4 py-2 border border-slate-200">IL + CLR（JIT / AOT）</td>
                <td class="px-4 py-2 border border-slate-200">编译为原生单二进制</td>
                <td class="px-4 py-2 border border-slate-200">编译为 JS，跑在 Node/Bun/浏览器</td>
                <td class="px-4 py-2 border border-slate-200">解释执行（CPython）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存管理</td>
                <td class="px-4 py-2 border border-slate-200">分代 GC + using 释放非托管资源</td>
                <td class="px-4 py-2 border border-slate-200">并发 GC</td>
                <td class="px-4 py-2 border border-slate-200">GC（V8 等）</td>
                <td class="px-4 py-2 border border-slate-200">引用计数 + 循环 GC</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">并发模型</td>
                <td class="px-4 py-2 border border-slate-200">async/await + Task + 线程</td>
                <td class="px-4 py-2 border border-slate-200">goroutine + channel</td>
                <td class="px-4 py-2 border border-slate-200">事件循环 + Promise + Worker</td>
                <td class="px-4 py-2 border border-slate-200">GIL + asyncio / 多进程</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">编程范式</td>
                <td class="px-4 py-2 border border-slate-200">OOP + 函数式 + 泛型 + 模式匹配</td>
                <td class="px-4 py-2 border border-slate-200">简洁 OOP + 组合接口</td>
                <td class="px-4 py-2 border border-slate-200">多范式（偏函数式）</td>
                <td class="px-4 py-2 border border-slate-200">多范式、脚本优先</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">Unity/Godot 游戏、企业后端、桌面</td>
                <td class="px-4 py-2 border border-slate-200">云原生后端、CLI、网络基础设施</td>
                <td class="px-4 py-2 border border-slate-200">前端、全栈、Node/Bun 工具</td>
                <td class="px-4 py-2 border border-slate-200">脚本、AI/数据、快速原型</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>同类项目对比：C# vs Java</strong>（两者同属「托管语言 + 静态面向对象」，常被拿来比较）：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# / .NET</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Java / JVM</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">诞生与设计者</td>
                <td class="px-4 py-2 border border-slate-200">2002 年，Anders Hejlsberg 设计</td>
                <td class="px-4 py-2 border border-slate-200">1995 年，James Gosling 设计</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跨平台实现</td>
                <td class="px-4 py-2 border border-slate-200">.NET CLR，Windows 起源但现全面跨平台</td>
                <td class="px-4 py-2 border border-slate-200">JVM，从设计之初就跨平台</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">泛型</td>
                <td class="px-4 py-2 border border-slate-200">运行时真泛型，值类型不装箱</td>
                <td class="px-4 py-2 border border-slate-200">类型擦除（编译后视为 Object）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语法体验</td>
                <td class="px-4 py-2 border border-slate-200">属性、LINQ、record、模式匹配、async/await</td>
                <td class="px-4 py-2 border border-slate-200">近年加入 record、switch 模式、虚拟线程（Java 21）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">空安全</td>
                <td class="px-4 py-2 border border-slate-200">可空引用类型为内置可配置特性</td>
                <td class="px-4 py-2 border border-slate-200">靠 Optional 与注解，非语言级默认</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">王牌领域</td>
                <td class="px-4 py-2 border border-slate-200">Unity 游戏、Windows 桌面、ASP.NET Core</td>
                <td class="px-4 py-2 border border-slate-200">Android、大型企业 JavaEE/Spring 生态</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"><strong>怎么选？各自适合的场景：</strong></p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>选 C#：</strong>做 Unity/Godot 游戏；做 Windows 或跨平台桌面工具；想要类型安全 + 开发效率兼顾的企业后端；团队已用 .NET。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>选 Go：</strong>追求极简部署（单二进制）、大量网络并发、云原生基础设施、团队想让所有人都能快速读懂代码。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>选 TypeScript：</strong>浏览器交互与前端生态、需要一套语言全栈（前后端都 TS）、快速迭代产品界面。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>选 Python：</strong>数据/AI/爬虫/自动化脚本、追求最快写出可运行原型，对极致性能与静态类型要求不高时。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          对比表是为了理解设计取舍，<strong>不是「语言鄙视链」</strong>。C# 和 Go 都能写高并发后端，
          Python 和 C# 都能做游戏（pygame / Godot C#），关键看项目约束与团队能力。
          另外，搜索 C# 资料时请留意时效：<strong>看到 .NET Framework 4.x 的教程要区分开</strong>，
          现代项目应使用 .NET 6/8/9/10 与对应的 SDK 式项目文件，而不是老的 <code class="bg-amber-100 px-1 py-0.5 rounded text-xs font-mono">packages.config</code> 时代写法。
          </p>
        </aside>
      </section>

      <!-- 6. 学习路线图 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          🚀 C# 学习路线图
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          整个 C# 学习路径分为 <strong>8 个阶段</strong>，从零基础语法一路走到现代工程实践与 Godot 游戏开发。
          建议按顺序推进；每个阶段都以「能写出可运行代码并解释原理」为目标，而不是只背语法。
          点击卡片底部的链接即可进入对应阶段的文档目录。
        </p>

        <div class="space-y-3 mb-4">
          <div
            v-for="stage in stages"
            :key="stage.route"
            class="flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-4 bg-slate-50 rounded-xl p-4 border border-slate-100"
          >
            <div class="flex-shrink-0 w-10 h-10 bg-cyan-500 text-white rounded-xl flex items-center justify-center font-bold">
              {{ stage.num }}
            </div>
            <div class="flex-1">
              <p class="font-semibold text-slate-800">{{ stage.title }}</p>
              <p class="text-sm text-slate-600 mt-1"><strong>内容：</strong>{{ stage.content }}</p>
              <p class="text-sm text-slate-500 mt-1"><strong>目标：</strong>{{ stage.goal }}</p>
            </div>
            <div class="flex-shrink-0">
              <Link
                :route="stage.route"
                text="进入阶段 →"
                animation="none"
                size="small"
                class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!"
              />
            </div>
          </div>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          这 8 个阶段像学开车：<strong>阶段1</strong> 认识方向盘、油门、刹车（语法）；
          <strong>阶段2–3</strong> 理解发动机与传动结构（OOP 与类型系统）；
          <strong>阶段4–5</strong> 学会看导航、走复杂路况（集合与异常/IO）；
          <strong>阶段6</strong> 上高速并线（并发与异步）；
          <strong>阶段7</strong> 则是考驾照 + 车检 + 保险（工程化与发布上线）；
          <strong>阶段8</strong> 就是开着自己的车进赛道——用 C# 在 Godot 里做真正的游戏。
          跳着学也能开动，但遇到复杂路况容易熄火。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          阶段1–2 对应 JS 基础 + ES6 类；阶段3 的类型系统类似深入理解 TS 的类型演算；
          阶段4 的 LINQ 对应数组高阶函数；阶段6 的 async/await 基本可以直接复用你的 JS 经验；
          阶段7 的依赖注入 / 单元测试 / NuGet 对应 npm + Jest + 项目工程化；
          阶段8 则把语言能力接到 Godot 引擎上，像用 TypeScript 写 Canvas/Web 游戏，只是渲染、场景树和物理都交给引擎。已有 TS 基础的同学，
          阶段1 会非常快，把精力留给类型系统、泛型与异步细节即可。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          学完 Go 再来学 C#，可以这样映射：阶段1–2 是 Go 结构体/方法/接口的「加强版」；
          阶段3 的泛型与接口约束比 Go 泛型更复杂但更强；阶段4 的 LINQ 对应 Go 里手写循环 + <code>slices</code> 包；
          阶段5 的异常体系对照 Go 的 error 返回；阶段6 的 async/await 对照 goroutine + channel + context；
          阶段7 的 NuGet/DI/测试对应 <code>go mod</code> / 手写依赖注入 / <code>go test</code>；
          阶段8 则转向游戏客户端：节点就像可控的 goroutine 实体，信号像 channel/回调，只是调度从运行时换成了 Godot 的 SceneTree。
          </p>
        </aside>
      </section>

      <!-- 7. 第一个 C# 程序 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          💻 第一个 C# 程序
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先不急着装 IDE，用 <strong>dotnet CLI</strong> 创建一个控制台项目并运行。
          下面的命令在任何安装了 .NET SDK 的操作系统上都一样。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="helloCommands" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet new console</code>
          会生成一个最小项目：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HelloCSharp.csproj</code>
          （项目配置文件）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code>（入口代码）等。
          新模板默认使用 C# 9 引入的<strong>顶级语句（top-level statements）</strong>，入口代码就是一行：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="topLevelCode" title="Program.cs（模板默认）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          如果你更喜欢传统、结构完整、和教程/Unity 代码风格一致的写法，可以写成显式的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class Program</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Main</code>。
          这两种写法都能运行，顶级语句本质上是编译器帮你补全了 Main 方法：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="classicHello" title="Program.cs（经典写法）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed"><strong>逐行拆解经典写法：</strong></p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using System;</code>：引入命名空间，才能直接使用 <code>Console</code> 等类型。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">namespace HelloApp;</code>：文件作用域命名空间（C# 10+），给类型加上组织命名空间，避免命名冲突。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class Program</code>：C# 代码必须放在类型里，入口类通常叫 Program。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static void Main(string[] args)</code>：程序入口方法，由运行时自动调用；<code>static</code> 表示无需创建实例。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Console.WriteLine(...)</code>：向标准输出打印一行文字，和 Go 的 <code>fmt.Println</code> 类似。</li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          修改输出内容后，再次执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code>，
          终端就会打印新的文本。运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet build</code>
          只编译不运行，可以提前检查语法错误；产物位于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bin/Debug/&lt;目标框架&gt;/</code>。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          报错时先读第一条错误信息，并核对两个东西：① 是否在项目目录（有 <code>.csproj</code> 的目录）下执行命令；
          ② 语句末尾是否有分号 <code>;</code>、括号是否成对。C# 编译器 Roslyn 的错误提示通常非常具体，
          会直接告诉你第几行第几列、期望什么。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          同一个项目里<strong>不能同时存在</strong>顶级语句文件和显式 <code>Main</code> 方法的文件（会报「多个入口点」）。
          改造模板时，把默认的顶级语句整体替换成 <code>class Program</code> 版本，而不是两个文件并存。
          另外，<code>dotnet run</code> 必须在项目目录内执行，否则会提示找不到项目。
          </p>
        </aside>
      </section>

      <!-- 8. 生态与工具 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          🌐 生态与工具
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          现代 C# 开发的体验由一个核心 CLI、一个包管理器、一组 IDE 和清晰的 SDK 版本策略组成。
          这一节先建立全局印象，具体安装步骤在下一节「环境搭建与工具链」里展开。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工具</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明 / 类比</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">dotnet CLI</td>
                <td class="px-4 py-2 border border-slate-200">创建项目、构建、运行、测试、发布、管理包</td>
                <td class="px-4 py-2 border border-slate-200">≈ Node 的 npm/npx + Go 的 go 命令合集</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">NuGet</td>
                <td class="px-4 py-2 border border-slate-200">.NET 官方包仓库与包管理器</td>
                <td class="px-4 py-2 border border-slate-200">≈ npm registry；包引用写在 <code>.csproj</code> 里</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Visual Studio</td>
                <td class="px-4 py-2 border border-slate-200">全功能 IDE（Windows 为主），调试/重构/设计器齐全</td>
                <td class="px-4 py-2 border border-slate-200">重、全家桶，适合大型 .NET 交付与 Windows 开发</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JetBrains Rider</td>
                <td class="px-4 py-2 border border-slate-200">跨平台商业 IDE，对 Unity/Godot C# 支持优秀</td>
                <td class="px-4 py-2 border border-slate-200">≈ IntelliJ IDEA（同厂），冷启动与内存占用中等</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">VS Code + C# Dev Kit</td>
                <td class="px-4 py-2 border border-slate-200">轻量跨平台编辑器 + 微软官方 C# 扩展包</td>
                <td class="px-4 py-2 border border-slate-200">≈ 前端开发常见的 VS Code 体验，配合 dotnet CLI 很顺</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">.NET SDK</td>
                <td class="px-4 py-2 border border-slate-200">包含运行时、编译器与 CLI 的开发套件</td>
                <td class="px-4 py-2 border border-slate-200">版本命名如 <code>8.0.x</code>（LTS）/ <code>9.0.x</code>（STS）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="bash" :code="cliCommands" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>SDK 版本怎么选：</strong>.NET 采用「年度发版」策略，每年 11 月发布新主版本。
          <strong>LTS（长期支持，如 .NET 8、.NET 10）</strong>提供约 3 年支持，适合生产环境与新项目起步；
          <strong>STS（标准支持，如 .NET 9）</strong>支持约 18 个月，适合提前体验新特性。
          项目的目标框架写在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.csproj</code> 的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;TargetFramework&gt;net8.0&lt;/TargetFramework&gt;</code> 中；
          一个项目可以同时安装多个 SDK，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">global.json</code> 固定团队使用的 SDK 版本。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">dotnet new console</code> ≈
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">npm create vite</code>；
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">.csproj</code> ≈
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">package.json</code>（依赖 + 构建配置合二为一）；
          NuGet ≈ npm；<code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">dotnet run</code> ≈
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">npm run dev</code>；
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">dotnet publish</code> ≈
          <code class="bg-purple-100 px-1 py-0.5 rounded text-xs font-mono">npm run build</code> + 产物打包。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">dotnet build</code> ≈
          <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">go build</code>；
          <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">dotnet run</code> ≈
          <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">go run .</code>；
          <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">dotnet test</code> ≈
          <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">go test ./...</code>；
          NuGet 包引用则像 <code class="bg-teal-100 px-1 py-0.5 rounded text-xs font-mono">go get</code> + <code>go.mod</code>，
          区别是 C# 的依赖与构建配置都写在 <code>.csproj</code>（或集中式 <code>Directory.Packages.props</code>）里。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          新项目优先选择 <strong>LTS 版 .NET SDK</strong>，团队内用 <code>global.json</code> 锁定 SDK 主版本避免「我电脑上能跑」；
          游戏项目另外要核对引擎支持的 C# 版本（Unity / Godot 各自有兼容上限）。
          依赖尽量选官方或维护活跃的 NuGet 包，并提交 <code>.csproj</code> 而非 <code>bin/</code>、<code>obj/</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          不要安装「.NET Framework Developer Pack」来学现代 C#，也不要混用 .NET Framework 与 .NET 的文章步骤；
          另一个常见坑是全局装了一堆预览版 SDK，导致 <code>dotnet --version</code> 指向 preview 版本、项目行为异常。
          遇到怪问题先跑 <code>dotnet --info</code> 确认当前 SDK、运行时与目标框架是否匹配。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结：带着目标去学 C#
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 是一门「上限很高、下限也很友好」的语言：你可以先写出几行就能运行的控制台程序，
          也可以逐步深入到泛型、异步状态机、依赖注入、Native AOT 与游戏引擎集成。
          作为独立游戏开发者，C# 还能直接服务于你的游戏脚本、编辑器工具，甚至后端联机服务。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>先跑起来，再抠语法：</strong>第一天就把 <code>dotnet new console</code> 跑通，后面每学一个概念都用小项目验证。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>抓住三条主线：</strong>类型系统（值/引用、可空、泛型）→ 面向对象与接口 → 异步与 LINQ。这三条线打通，C# 就通了一大半。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>带着 TS / Go 的经验迁移：</strong>语法可以类比，但要警惕差异——比如 C# 有真正的 struct 值类型、运行时泛型、属性与方法、显式 <code>using</code> 资源释放。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>以项目驱动：</strong>学完阶段1–3 就写一个「配表校验 CLI」；学完阶段4–6 写一个「并发下载器」或「小型 HTTP API」；学完阶段7 把项目拆层、加测试、打包发布；学完阶段8 用 Godot + C# 做一个可玩的 2D 小游戏并加上着色器效果。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>面向游戏场景取舍：</strong>如果目标是 Unity/Godot，尽早确认引擎支持的 C# 版本与 .NET API 兼容级别，优先练习引擎实际用得到的语法（协程/async、组件模式、集合、事件）。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          保持「先动手、再看报错、再查原理」的节奏，别陷入语法细节的完美主义。
          现在，打开终端执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet --version</code>，
          或者直接进入下一节，把环境搭起来吧。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <span></span>
      <Link
        :route="'csharp-1-1-env-tools'"
        text="下一节：环境搭建与工具链 →"
        animation="none"
        size="small"
        class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!"
      />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "概览与欢迎" },
  { id: "sec-2", name: "📜 语言来历与发展史" },
  { id: "sec-3", name: "⚙️ 语言类型与核心特点" },
  { id: "sec-4", name: "🎯 应用领域" },
  { id: "sec-5", name: "🆕 与其他语言对比" },
  { id: "sec-6", name: "🚀 学习路线图" },
  { id: "sec-7", name: "💻 第一个 C# 程序" },
  { id: "sec-8", name: "🌐 生态与工具" },
  { id: "sec-9", name: "小结" },
]

const stages = [
  {
    num: "1",
    route: "csharp-stage-1-basics",
    title: "阶段 1 · 基础语法",
    content: "变量与类型、运算符、字符串、流程控制、方法、数组",
    goal: "能独立写出控制台小程序，看懂编译报错与运行时异常",
  },
  {
    num: "2",
    route: "csharp-stage-2-oop",
    title: "阶段 2 · 面向对象编程",
    content: "类与对象、封装、继承、抽象类、接口、多态、record",
    goal: "用类与接口为游戏实体和业务领域建模，理解组合优于继承",
  },
  {
    num: "3",
    route: "csharp-stage-3-type-system",
    title: "阶段 3 · 类型系统进阶",
    content: "值类型与引用类型、struct、enum、可空类型、泛型、委托与事件、扩展方法",
    goal: "理解内存与类型本质，能写泛型工具和可复用组件",
  },
  {
    num: "4",
    route: "csharp-stage-4-collections-linq",
    title: "阶段 4 · 集合与 LINQ",
    content: "List、Dictionary、HashSet、IEnumerable、Lambda、LINQ 查询与延迟执行",
    goal: "熟练处理数据集合，用 LINQ 写出清晰的数据管线",
  },
  {
    num: "5",
    route: "csharp-stage-5-exceptions-io",
    title: "阶段 5 · 异常、资源管理与 IO",
    content: "try/catch/finally、异常设计、using 与 IDisposable、文件读写、JSON 序列化",
    goal: "写出健壮的程序，正确释放资源并处理外部输入",
  },
  {
    num: "6",
    route: "csharp-stage-6-async-concurrency",
    title: "阶段 6 · 异步与并发",
    content: "Task、async/await、CancellationToken、锁与线程安全、Channel、Parallel",
    goal: "掌握异步 I/O 与并发模型，能写高响应的网络/工具程序",
  },
  {
    num: "7",
    route: "csharp-stage-7-modern-engineering",
    title: "阶段 7 · 现代工程实践",
    content: "可空引用类型、模式匹配、依赖注入、单元测试、NuGet、项目结构与发布",
    goal: "按生产标准组织项目，能测试、打包并交付可执行产物",
  },
  {
    num: "8",
    route: "csharp-stage-8-godot-game",
    title: "阶段 8 · Godot × C# 游戏实战",
    content: "Godot .NET 环境与构建、节点生命周期、信号与事件、Resource 与输入、2D 战斗、动画与 UI、GDShader 着色器、图形渲染与性能",
    goal: "能用 C# 在 Godot 4 中独立开发 2D 游戏原型，并用着色器与引擎 API 完成视觉效果",
  },
]

const linqExample = `using System;
using System.Collections.Generic;
using System.Linq;

record Player(string Name, int Level);

class Program
{
    static void Main()
    {
        List<Player> players =
        [
            new("Alice", 12),
            new("Bob", 7),
            new("Cara", 15),
        ];

        var highLevel = players
            .Where(p => p.Level >= 10)
            .OrderByDescending(p => p.Level)
            .Select(p => p.Name);

        Console.WriteLine(string.Join(", ", highLevel));
        // 输出: Cara, Alice
    }
}`

const asyncExample = `using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static readonly HttpClient http = new HttpClient();

    static async Task Main()
    {
        string html = await http.GetStringAsync("https://example.com");
        Console.WriteLine($"收到 {html.Length} 个字符");
    }
}`

const helloCommands = `# 1. 创建控制台项目
dotnet new console -n HelloCSharp

# 2. 进入项目目录
cd HelloCSharp

# 3. 编译并运行
dotnet run

# 输出:
# Hello, World!`

const topLevelCode = `// C# 9+ 顶级语句：不需要写 class 和 Main
Console.WriteLine("Hello, World!");`

const classicHello = `using System;

namespace HelloApp;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello, C#!");
    }
}`

const cliCommands = `# 查看已安装的 SDK 与运行时
dotnet --list-sdks
dotnet --info

# 创建项目 / 运行 / 编译
dotnet new console -n MyApp
dotnet run
dotnet build

# 添加 NuGet 包（写入 .csproj）
dotnet add package System.Text.Json

# 运行测试 / 发布 Release
dotnet test
dotnet publish -c Release`
</script>

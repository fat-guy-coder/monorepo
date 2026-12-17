<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">在 Godot 中启用 C#：环境、构建与互操作</h1>
          <p class="text-sm text-slate-500 mt-1">装对 Godot .NET 版，跑通第一个 C# 脚本，搞懂 partial、构建、调试与 GDScript 互操作</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段8 · 第1节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么是 Godot .NET -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么是 Godot .NET：C# 在引擎里如何工作
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前 7 个阶段写的 C# 都跑在 .NET 控制台 / ASP.NET Core 里；阶段 8 的宿主换成了 <strong>Godot 游戏引擎</strong>。
          语言、语法、类型系统完全不变，需要重新理解的是：<strong>你的 C# 代码不再自己启动进程，而是被引擎加载、在引擎规定的时间点被回调</strong>。
          Godot 引擎本体用 C++ 写成，C# 支持通过「.NET 版编辑器 + 编译好的 DLL」接入：
        </p>

        <div class="mb-4">
          <Code language="text" :code="architectureDiagram" title="🧭 Godot .NET 运行架构" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot.NET.Sdk</strong>：MSBuild SDK，负责引用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GodotSharp</code> 绑定库、运行源生成器、把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.cs</code> 编译成 DLL。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生命周期回调</strong>：运行项目时引擎加载 DLL，按场景里挂的脚本路径实例化你的类，并像 GDScript 一样调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process(delta)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess(delta)</code> 等回调。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>C# 与 GDScript 可共存</strong>：同一项目、甚至同一场景里，一部分节点挂 GDScript、另一部分挂 C#，通过统一的节点 API 和信号通信（第 9 节）。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Godot + C# 就像<strong>浏览器 + TypeScript 编译出的 JS</strong>：浏览器引擎（渲染、事件循环、DOM）是原生 C++ 写的，你用 TS 写逻辑再编译执行；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Ready()</code> ≈ Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted()</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Process(delta)</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">requestAnimationFrame</code> 回调，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref</code> 拿子组件实例。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            引擎像<strong>宿主程序</strong>，C# 脚本像用另一语言写的<strong>插件</strong>——类似 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go build -buildmode=plugin</code>：
            宿主定义生命周期，插件编译成动态库由宿主加载并回调。区别是 Godot 通过 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> 源生成器自动生成全部绑定代码，几乎零样板。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Godot 引擎像装备齐全的厨房（灶台、烤箱都是 C++ 造的），脚本像菜谱。菜谱可以用中文写（GDScript）也可以用英文写（C#），
            但厨房必须备好对应语言的翻译系统——这就是为什么必须下载 <strong>.NET 版 Godot</strong> 并安装 .NET SDK。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本阶段面向 <strong>Godot 4.3 及以上</strong>（示例按 Godot 4.4 / .NET 8 编写）。
            Godot 4 的 C# API 与 Godot 3 有大量破坏性差异（PascalCase 属性、<code class="bg-blue-100 px-1 rounded text-xs font-mono">[Signal]</code> 委托、<code class="bg-blue-100 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code> 等），网上 Godot 3 的 C# 教程不要照抄。</p>
        </aside>
      </section>

      <!-- 2. 环境准备 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          环境准备：Godot .NET 版 + .NET SDK 8+
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">在 Godot 里写 C# 需要<strong>两个独立的东西</strong>，缺一不可：</p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>Godot .NET 版编辑器</strong>：官网下载页标注 <strong>.NET</strong> 的版本（文件名/版本号带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mono</code>）。普通版<strong>完全不含</strong> C# 支持。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>.NET SDK 8.0 或更高</strong>：Godot 4.3+ 的 C# 目标框架是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">net8.0</code>，编辑器靠 .NET SDK 编译脚本。装 SDK 8 / 9 / 10 都可以（高版本 SDK 能编译 net8.0 目标）。</span> </li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">普通版（Standard）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">.NET 版</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可用脚本语言</td> <td class="px-4 py-2 border border-slate-200">仅 GDScript</td> <td class="px-4 py-2 border border-slate-200">GDScript + C#</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">附加脚本 / 构建入口</td> <td class="px-4 py-2 border border-slate-200">没有 C# 选项，没有 Build 按钮</td> <td class="px-4 py-2 border border-slate-200">语言下拉有 C#，顶部有 Build 按钮</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">版本号标识</td> <td class="px-4 py-2 border border-slate-200 font-mono text-xs">4.4.stable.official</td> <td class="px-4 py-2 border border-slate-200 font-mono text-xs">4.4.stable.mono.official</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下载入口：<a href="https://godotengine.org/download" target="_blank" class="text-cyan-600 hover:text-cyan-700 underline">godotengine.org/download</a>。
          Windows 包名类似 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot_v4.4-stable_mono_win64.zip</code>，Linux / macOS 同样认准 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">mono</code> 字样；解压即可运行，无需安装。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="sdkCheckTerminal" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出里至少要有 <strong>8.0.x</strong> 或更高版本的 SDK 条目。若只看到运行时（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Microsoft.NETCore.App</code> 等）而没有 SDK，
          请安装 SDK 并重启编辑器。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两个最常见的环境坑</strong><br/>
            1. <strong>下载了普通版 Godot</strong>：能打开项目，但附加脚本找不到 C# 选项、也没有 Build 按钮——只能换 .NET 版。<br/>
            2. <strong>只装了 Runtime 或 SDK 版本低于 8</strong>：编辑器或 MSBuild 报「找不到 .NET SDK」/ <code class="bg-amber-100 px-1 rounded text-xs font-mono">NETSDK1045</code>。用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet --list-sdks</code> 确认。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>打开 Godot 菜单 <strong>Help → About Godot</strong>，版本字符串里出现 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.mono.</code> 就是 .NET 版。
            另外只有<strong>编辑机</strong>需要 SDK，导出的游戏自带运行时，玩家机器无需安装 .NET。</p>
        </aside>
      </section>

      <!-- 3. 创建 C# 项目 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          创建第一个 C# 项目：编辑器流程与项目文件
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 没有单独的「C# 项目模板」——所有项目都基于同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">project.godot</code>，
          只有在项目里<strong>第一次创建 C# 脚本</strong>时，编辑器才会自动生成 C# 解决方案。流程如下：
        </p>

        <ol class="space-y-4 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <div class="text-slate-600"><strong>New Project</strong>：项目管理器里新建项目 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloCSharp</code>，选空目录，渲染器默认即可。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <div class="text-slate-600"><strong>建主场景</strong>：Scene → New Scene → <strong>2D Scene</strong>（根节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>），保存为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://scenes/main.tscn</code>；在 Project Settings → Application → Run 把 Main Scene 设为它。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <div class="text-slate-600"><strong>挂第一个 C# 脚本</strong>：选中根节点 → 右键 <strong>Attach Script</strong> → Language 选 <strong>C#</strong> → 路径填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://HelloGodot.cs</code> → Create。（节点名可继续叫 Main，脚本文件名必须与类名一致。）</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <div class="text-slate-600"><strong>生成工程文件</strong>：首次创建 C# 脚本时，根目录自动出现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloCSharp.csproj</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloCSharp.sln</code>；若没生成，用菜单 <strong>Project → Tools → C# → Create C# solution</strong>。</div> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <div class="text-slate-600"><strong>构建并运行</strong>：点右上角 <strong>Build</strong>（锤子图标），MSBuild 面板出现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Build succeeded</code> 后按 F5，Output 面板看到输出即成功。</div> </li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="projectTree" title="📁 项目目录结构" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">自动生成的 <strong>HelloCSharp.csproj</strong> 非常精简：</p>
        <div class="mb-4">
          <Code language="html" :code="csprojCode" title="HelloCSharp.csproj" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配置项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Sdk="Godot.NET.Sdk/4.4.0"</td> <td class="px-4 py-2 border border-slate-200">Godot 专用 SDK：引入 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GodotSharp</code>、运行源生成器。版本号与编辑器主.次版本保持一致。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">TargetFramework</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">net8.0</code>，Godot 4.3+ 的目标框架，也是要求 .NET SDK 8+ 的原因。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">EnableDynamicLoading</td> <td class="px-4 py-2 border border-slate-200">生成适合宿主动态加载的程序集（含 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.deps.json</code>），引擎才能加载 DLL 并支持脚本重载。不要删。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Nullable</td> <td class="px-4 py-2 border border-slate-200">可选，建议开启（阶段 3 的可空引用检查），能提前发现空节点引用问题。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">.csproj</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">package.json</code> + <code class="bg-purple-100 px-1 rounded text-xs font-mono">vite.config.ts</code>（依赖 + 构建规则）；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">.sln</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">pnpm-workspace.yaml</code>（给 IDE 聚合项目用，Godot 构建不强依赖它）；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">project.godot</code> ≈ 整个项目的框架配置。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要手建控制台项目，也不要改错 Sdk</strong><br/>
            如果手动 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet new console</code>，或把 csproj 的 Sdk 改成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Microsoft.NET.Sdk</code>，
            编译会报 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CS0246: 找不到 Godot 命名空间</code>。csproj 交给 Godot 生成与维护，也不要删掉 <code class="bg-amber-100 px-1 rounded text-xs font-mono">EnableDynamicLoading</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">.csproj</code> 对应 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go.mod</code> + 构建配置；<code class="bg-teal-100 px-1 rounded text-xs font-mono">Godot.NET.Sdk/4.4.0</code> 类似
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">go.mod</code> 里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">toolchain</code>，必须与引擎版本对齐。不同的是 Go 用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go build</code> 独立编译，
            Godot 把编译集成进编辑器，Build 按钮等价于 <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet build</code>。
          </p>
        </aside>
      </section>

      <!-- 4. 第一个 C# 脚本 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          第一个 C# 脚本：HelloGodot.cs
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloGodot.cs</code> 替换成下面的最小完整脚本，它包含了
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">using Godot;</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>、类名匹配、生命周期回调与日志输出：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="helloCode" title="HelloGodot.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">Build 后按 F5 运行，<strong>Output</strong> 面板输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="helloOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">代码</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用与规则</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">using Godot;</td> <td class="px-4 py-2 border border-slate-200">引入 Godot 命名空间：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Node2D</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">GD</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">Engine</code> 都在这里。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">public partial class HelloGodot : Node2D</td> <td class="px-4 py-2 border border-slate-200"><strong>三要素缺一不可</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">public</code>（引擎可见）、<code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code>（源生成器要求）、类名 = 文件名。基类必须与挂载节点的类型兼容。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">public override void _Ready()</td> <td class="px-4 py-2 border border-slate-200">对应 GDScript 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_ready()</code>：节点及其子节点全部进入场景树后调用一次，适合初始化（拿子节点、连信号、设初值）。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">GD.Print(...)</td> <td class="px-4 py-2 border border-slate-200">Godot 的日志输出，同时写到编辑器 Output 和终端；另有 <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.PushWarning</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">GD.PushError</code>。不要用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Console.WriteLine</code> 替代。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Name / GetPath()</td> <td class="px-4 py-2 border border-slate-200">节点自带属性/方法：节点名、在场景树里的绝对路径。</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>脚本类名与文件名</strong>：场景文件保存的是脚本路径（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://HelloGodot.cs</code>），
          引擎加载时通过源生成器写入的路径标记，找到该文件里<strong>与文件名同名的类</strong>并实例化。所以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloGodot.cs</code> 里必须叫
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloGodot</code>；类名、文件名统一用 PascalCase，一个文件一个脚本类。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            挂载了 C# 脚本的节点 ≈ 被挂载的 Vue 组件：节点本身负责渲染/尺寸（像 DOM 元素），脚本是组件逻辑
            （<code class="bg-purple-100 px-1 rounded text-xs font-mono">_Ready</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">_ExitTree</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">onUnmounted</code>）。
            <strong>类名=文件名</strong>像 SFC 文件名即组件名，框架靠它注册。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：三个必踩的坑</strong><br/>
            1. <strong>文件名和类名不一致</strong>：运行时找不到类 / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Cannot instantiate script</code>，重命名脚本时类名要同步改。<br/>
            2. <strong>漏写 partial</strong>：编译报 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD0001: Missing partial modifier</code>。<br/>
            3. <strong>继承类型与节点不匹配</strong>：脚本写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">: Control</code> 却挂到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Node2D</code>，编辑器会拒绝挂载。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>所有 Godot 脚本类统一以
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">public partial class Xxx : 节点基类</code> 开头；
            私有字段用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_camelCase</code>，属性/方法用 PascalCase；
            初始化写在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready()</code>，清理写在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_ExitTree()</code>；
            <strong>不要写构造函数</strong>——构造时节点还没进场景树，访问不到子节点。
          </p>
        </aside>
      </section>

      <!-- 5. partial 与源生成器 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          为什么必须写 partial：Godot 源生成器揭秘
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          前 7 阶段里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code> 只是「把类拆到多个文件」的可选特性；在 Godot 里它是<strong>强制要求</strong>。
          原因是 Godot 用 <strong>C# 源生成器（Source Generator）</strong>在编译期往你的类里注入绑定代码，而 C# 编译器只允许把同一个类分散到多个文件——前提是每一处都标了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="badPartialCode" title="❌ Enemy.cs（错误写法）" />
        </div>
        <div class="mb-4">
          <Code language="text" :code="partialErrorOutput" title="📟 MSBuild 输出" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的源生成器随 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> 运行，编译前扫描你的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code> 类，
          生成配套的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.g.cs</code> 文件（位于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.godot/mono/temp/obj/</code> 下），主要补 5 类内容：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">生成内容</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用 / 你看到的用法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ScriptPath 标记</td> <td class="px-4 py-2 border border-slate-200">记录「<code class="bg-slate-100 px-1 rounded text-xs font-mono">res://Player.cs</code> ↔ 类」的对应关系，引擎加载脚本时靠它找类：<code class="bg-slate-100 px-1 rounded text-xs font-mono">[ScriptPath("res://Player.cs")]</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">SignalName</td> <td class="px-4 py-2 border border-slate-200">为每个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Signal]</code> 委托生成信号名常量，防拼错：<code class="bg-slate-100 px-1 rounded text-xs font-mono">SignalName.HealthChanged</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">PropertyName</td> <td class="px-4 py-2 border border-slate-200">为每个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 属性生成属性名常量：<code class="bg-slate-100 px-1 rounded text-xs font-mono">PropertyName.Speed</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">事件包装</td> <td class="px-4 py-2 border border-slate-200">把引擎信号包装成 C# 事件，可用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">+=</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code> 订阅：<code class="bg-slate-100 px-1 rounded text-xs font-mono">HealthChanged += OnHealthChanged;</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">属性访问器 + 方法分派表</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 属性接入 Inspector 与场景序列化；<code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 等虚方法桥接到引擎回调</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          完整示例 <strong>Player.cs</strong>：挂在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code> 上，子节点结构与
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HUD/HealthLabel</code>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Label</code>）。同时用到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Input.GetVector</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide()</code>：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="playerCode" title="Player.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">这些写法背后就是源生成器补全的代码（简化示意，真实文件构建后生成）：</p>
        <div class="mb-4">
          <Code language="text" :code="generatedCode" title="🔧 源生成器补全内容（简化示意）" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>信号委托必须以 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EventHandler</code> 结尾</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChangedEventHandler</code> 注册出的信号名是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HealthChanged</code>；发送用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EmitSignal(SignalName.HealthChanged, 值)</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>导出必须是 public 属性或字段</strong>：推荐属性 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export] public float Speed { get; set; } = 300f;</code>，类型需为 Godot 支持的类型；改导出属性或信号后要重新 Build，Inspector 才会刷新。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>初始化放 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code></strong>：引擎实例化脚本要求无参构造，构造函数里节点还没进树，拿不到子节点；别忘了在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;Label&gt;("HUD/HealthLabel")</code> 取子节点。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            源生成器就像 <strong>Vue 单文件组件编译器</strong>：你在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;script setup&gt;</code> 里写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">defineProps</code>，
            编译器在构建时自动生成 props 校验、事件转发等样板代码，你从不手写。而 <code class="bg-purple-100 px-1 rounded text-xs font-mono">partial</code> 类似 TypeScript 的声明合并，允许把生成的部分拼到你的类上。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go generate</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">stringer</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">cgo</code>：
            根据注解或编译规则生成胶水代码。区别是 Go 生成的是另一个文件里的独立代码（要手动调用），C# 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">partial</code> 让生成代码和你的代码直接合并成同一个类，用起来像自己写的。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：静默失效比报错更坑</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">[Export]</code> 写在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">private</code> 成员上不会报错，也不会出现在 Inspector；
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">SignalName</code> 找不到成员多半是<strong>没重新构建</strong>；委托名漏掉 <code class="bg-amber-100 px-1 rounded text-xs font-mono">EventHandler</code> 后缀则会报 GD 系列诊断错误。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>执行 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet build</code> 后，打开 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.godot/mono/temp/obj/</code> 就能看到生成的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">*.g.cs</code>。它们每次构建都会重写，<strong>不要手动修改，也不要提交 Git</strong>。</p>
        </aside>
      </section>

      <!-- 6. 构建与热重载 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          构建、热重载与编辑器内工作流
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          和 GDScript「保存即生效」不同，C# 项目多了一道<strong>编译</strong>环节。三种构建入口最终都调用 MSBuild 走同一条流水线：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">入口</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">怎么用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">编辑器 Build 按钮</td> <td class="px-4 py-2 border border-slate-200">右上角锤子图标 / MSBuild 面板，结果显示在 MSBuild 面板</td> <td class="px-4 py-2 border border-slate-200">日常开发、快速看语法错误</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">dotnet build</td> <td class="px-4 py-2 border border-slate-200">在含 .csproj 的项目根目录执行</td> <td class="px-4 py-2 border border-slate-200">排查构建问题、CI、编辑器外验证</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">IDE 构建</td> <td class="px-4 py-2 border border-slate-200">VS Code / Rider 的 Build 任务（本质也是 dotnet build）</td> <td class="px-4 py-2 border border-slate-200">配合断点调试</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          一次构建的流程：NuGet 还原（确保 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GodotSharp</code> 就位）→
          运行源生成器（生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*.g.cs</code>）→ Roslyn 编译成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloCSharp.dll</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.pdb</code> →
          输出到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.godot/mono/temp/bin/Debug/</code> → 运行场景时引擎加载该 DLL。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="buildTerminal" title="📟 Terminal（项目根目录）" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">热重载：能热，但别全信</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>通常能热重载</strong>：游戏运行时修改已有方法内部的实现（计算、日志、局部逻辑）并重新 Build，较新的 Godot 4.x 会把新程序集重载进运行中的游戏。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>大概率要重跑</strong>：新增/删除类、改类名或基类、增删信号、增删 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 属性或改类型、改变字段布局（节点状态会丢）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>最稳的工作流</strong>：停止运行 → Build → 看 MSBuild 面板确认成功 → 重新运行。行为像"旧代码"时先照这个走一遍。</span> </li>
        </ul>

        <p class="text-slate-600 mb-2 leading-relaxed">
          构建产物和引擎缓存都在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.godot/</code> 下；该提交的是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.csproj</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.sln</code> 和源码：
        </p>
        <div class="mb-4">
          <Code language="text" :code="gitignoreContent" title=".gitignore" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「我改了代码但没生效」九成是没构建</strong><br/>
            C# 不是解释执行的，编辑器运行的永远是<strong>上一次成功构建的 DLL</strong>。改完不点 Build 直接 F5，跑的还是旧逻辑。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> 版本与编辑器不一致时 NuGet 还原可能报找不到包，让 Godot 重新生成 csproj 或把 SDK 版本对齐编辑器即可。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Godot 的 Build 按钮 ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">go build</code>；编辑器热重载 ≈ 开发时的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">air</code> 热重载（局部改动热更新，但全局状态易重置）；
            MSBuild 面板 ≈ Go 编译器的错误输出。遇到缓存怪问题，两边的招数一样：清中间产物重新构建。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>养成「<strong>保存 → Build → 看面板无红字 → 运行</strong>」的肌肉记忆；每完成一个小功能跑一次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet build</code> 确保零错误零警告；
            遇到诡异构建问题，先关闭编辑器，删除 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">.godot/mono/temp</code>（不要删整个 .godot，免得重新导入资源）再重开构建。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>命令行批量构建可用无头模式：
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">Godot_v4.4-stable_mono_win64_console.exe --headless --path . --build-solutions --quit</code>
            （Linux/macOS 换成对应可执行文件），它会像编辑器一样构建解决方案后退出，适合提交前检查。</p>
        </aside>
      </section>

      <!-- 7. IDE 调试 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          VS Code / Rider 调试配置与断点
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先明确：<strong>Godot 编辑器本身不提供 C# 源码级断点调试</strong>。编辑器 Debugger 面板能看 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Print</code> 日志、报错和性能分析，
          但单步执行、查看局部变量要靠外部 IDE 的 .NET 调试器（VS Code / Rider / Visual Studio）。原理一致：把 .NET 调试器<strong>附加</strong>到正在运行游戏的 Godot 进程上。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">VS Code：附加到游戏进程（最通用）</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">安装 <strong>C# Dev Kit</strong>（或 C# 扩展），打开项目根目录（含 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.sln</code>）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player.cs</code> 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage</code> 行号左侧点出红点断点。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">在 Godot 编辑器按 F5 运行项目，再在 VS Code 按 F5 选「附加」配置，从进程列表选<strong>刚启动的游戏进程</strong>（不是编辑器进程）。断点命中后可看局部变量、调用堆栈、单步执行。</span> </li>
        </ol>

        <p class="text-slate-600 mb-2 leading-relaxed">VS Code 配置放在项目根目录 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.vscode/</code> 下：</p>
        <div class="mb-4">
          <Code language="json" :code="launchJson" title=".vscode/launch.json" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「启动并调试」配置直接拉起 Godot 可执行文件，需要把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">program</code> 改成本机 Godot .NET 可执行文件路径
          （Windows 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot_v4.4-stable_mono_win64.exe</code>；macOS 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot_mono.app/Contents/MacOS/Godot</code> 这类应用内二进制路径）；
          「附加」配置更不挑环境。使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">preLaunchTask</code> 时还需要构建任务：
        </p>
        <div class="mb-4">
          <Code language="json" :code="tasksJson" title=".vscode/tasks.json" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">Rider / Visual Studio</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Rider</strong>：打开 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.sln</code>，对 C# 和 Godot 支持成熟；可用运行配置启动 Godot，也可 <strong>Run → Attach to Process</strong> 附加到游戏进程，断点体验与普通 .NET 程序一致。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Visual Studio 2022</strong>：打开 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.sln</code>，<strong>Debug → Attach to Process</strong> 选择 Godot 游戏进程，类型选 .NET Core / 自动，即可下断点。</span> </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因与处理</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200">断点空心，提示未加载符号</td> <td class="px-4 py-2 border border-slate-200">没构建，或附到了编辑器进程。先 Build，再确认选的是游戏进程。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">断点命中但变量不刷新</td> <td class="px-4 py-2 border border-slate-200">热重载残留旧程序集；停止游戏，重新 Build 后再运行附加。</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">launch 启动即退出</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">program</code> 路径写错（注意空格与 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_console.exe</code> 后缀），或 args 项目路径不对。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            调试 Godot C# 就像用 Chrome DevTools 调页面 JS：都是把调试器连到<strong>已运行起来的宿主进程</strong>再断点、单步、看变量。
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">GD.Print</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">console.log</code>，coreclr 附加 ≈ DevTools 的 Attach to Node Process。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            VS Code 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">"request": "launch"</code> ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">dlv debug</code>（启动并调试），
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">"request": "attach"</code> ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">dlv attach &lt;pid&gt;</code>（附加到运行中进程）；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">.pdb</code> 对应 Go 的 DWARF 调试信息。连"选错进程断点不命中"的坑都一样。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别连到僵尸进程</strong><br/>
            调试中途停止后确认游戏进程已退出，否则下次附加可能连到旧进程，断点永远不触发。调试时用 Debug 构建（Release 优化会影响断点与变量查看）。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GD.Print</code> 把范围缩到一两个函数，再用断点精查；
            在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">TakeDamage</code> 等入口设断点，配合条件断点（如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_health == 0</code>）效率最高。</p>
        </aside>
      </section>

      <!-- 8. Autoload 单例 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Autoload 单例（C# 版）：跨场景共享状态
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          切换场景时场景树整体替换，场景内节点数据随之销毁；但分数、存档、音频、场景切换器需要<strong>跨场景存活</strong>。
          Godot 的 <strong>Autoload</strong> 在启动时把登记脚本作为节点挂到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/root</code> 下，全局唯一、不随场景销毁。C# 脚本同样可注册。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">第一步：新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">autoload/GameManager.cs</code>（类名与文件名一致）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="gameManagerCode" title="autoload/GameManager.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">第二步：在 <strong>Project → Project Settings → Globals → Autoload</strong> 中，Path 选 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://autoload/GameManager.cs</code>，Node Name 填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameManager</code>，点击 Add / Enable，Build 后运行。</p>
        <p class="text-slate-600 mb-2 leading-relaxed">第三步：任何节点都可以访问它。推荐标准写法 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;GameManager&gt;("/root/GameManager")</code>（所有语言通用）；静态 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance</code> 更短，靠 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code> 赋值。使用方示例：</p>
        <div class="mb-4">
          <Code language="csharp" :code="scoreLabelCode" title="UI/ScoreLabel.cs（使用方）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行并触发加分后 Output 大致如下：</p>
        <div class="mb-4">
          <Code language="bash" :code="gameManagerOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">GDScript 访问同一个单例（跨语言共享同一节点实例）：</p>
        <div class="mb-4">
          <Code language="gdscript" :code="autoloadGdscript" title="ui/gd_score_hud.gd（GDScript 使用方）" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Autoload 像公司的<strong>前台总机</strong>：不管你换到哪间办公室（切换场景），内线号码 <code class="bg-orange-100 px-1 rounded text-xs font-mono">/root/GameManager</code> 永远不变；
            所有部门有事拨同一个号，总机再用广播（信号）通知关心的部门。总机只有一座，开机时最先就位。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 Go 的<strong>包级全局变量 + <code class="bg-teal-100 px-1 rounded text-xs font-mono">init()</code> 注册</strong>，或手写的进程内单例服务（<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Once</code> 初始化）。
            区别是 Go 全局变量进程唯一、随 main 结束；Godot Autoload 是<strong>挂在场景树上的真实节点</strong>，有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">_Ready</code>、信号和路径，GDScript 也能 <code class="bg-teal-100 px-1 rounded text-xs font-mono">get_node("/root/GameManager")</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Autoload 的四个常见坑</strong><br/>
            1. <strong>忘了注册</strong>：只写脚本没在 Project Settings 添加，运行时报找不到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">/root/GameManager</code>。<br/>
            2. <strong>Node Name 与访问路径不一致</strong>：路径是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">/root/&lt;Node Name&gt;</code>；脚本文件名仍须与类名一致。<br/>
            3. <strong>多个 Autoload 依赖顺序</strong>：按列表从上到下初始化，A 在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Ready</code> 里找 B 时，B 必须排在 A 上面。<br/>
            4. <strong>改完没构建</strong>：和普通脚本一样，先 Build 才生效。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>静态 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Instance</code> 适合频繁访问处少写查找代码，但它依赖 <code class="bg-blue-100 px-1 rounded text-xs font-mono">_EnterTree</code> 已执行；
            在 Autoload 自身或更早的初始化代码里请用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GetNode&lt;GameManager&gt;("/root/GameManager")</code>。
            Autoload 不是垃圾桶：只放真正全局的状态与服务，玩法逻辑留在场景节点上。</p>
        </aside>
      </section>

      <!-- 9. C# 与 GDScript 互操作 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          C# ↔ GDScript 互操作：同一场景混用两种语言
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 允许同一个项目、甚至同一个场景里给节点 A 挂 GDScript、给节点 B 挂 C#。两种脚本都是引擎节点，通信统一走节点 API——<strong>方法调用、属性读写、信号</strong>。
          难点不在能力，而在<strong>命名风格差异</strong>与<strong>类型边界</strong>：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200">生命周期覆写</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">C#: _Ready / _Process / _PhysicsProcess<br/>GDScript: _ready / _process / _physics_process</td> <td class="px-4 py-2 border border-slate-200">C# 用 PascalCase 覆写，引擎自动映射到 snake_case 回调</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">C# 调 GDScript 方法</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_enemy.Call("take_damage", 12)</td> <td class="px-4 py-2 border border-slate-200">保持 snake_case；返回 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Variant</code>，需显式转型</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">GDScript 调 C# 方法</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">node.TakeDamage(10)<br/>node.call("TakeDamage", 10)</td> <td class="px-4 py-2 border border-slate-200">保持 C# 的 PascalCase，且必须是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">C# 读写 GDScript 属性</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">(int)_enemy.Get("max_hp")<br/>_enemy.Set("hp", 5)</td> <td class="px-4 py-2 border border-slate-200">属性名保持 snake_case，Get 返回 Variant</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">GDScript 读写 C# 属性</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">node.Health / node.Speed</td> <td class="px-4 py-2 border border-slate-200">属性名保持 PascalCase（含 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export]</code> 属性）</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">C# 发信号 → GDScript 收</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">[Signal] HealthChangedEventHandler<br/>player.connect("HealthChanged", ...)</td> <td class="px-4 py-2 border border-slate-200">信号名不转 snake_case：去掉 <code class="bg-slate-100 px-1 rounded text-xs font-mono">EventHandler</code> 后的 PascalCase</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">GDScript 发信号 → C# 收</td> <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">_enemy.Connect("died",<br/>&nbsp;&nbsp;Callable.From&lt;string&gt;(OnEnemyDied))</td> <td class="px-4 py-2 border border-slate-200">GDScript 信号名保持 snake_case；C# 用字符串名 + Callable 订阅</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          完整示例：根节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CombatBridge</code>（C#）下有一个子节点 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Enemy</code>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node2D</code>，挂 GDScript）。先看 GDScript 敌人：
        </p>
        <div class="mb-4">
          <Code language="gdscript" :code="enemyGdscript" title="Enemy.gd（节点 Enemy 上）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">再看根节点上的 C# 桥接脚本——读 GDScript 属性、调用其方法、监听其信号：</p>
        <div class="mb-4">
          <Code language="csharp" :code="combatBridgeCode" title="CombatBridge.cs（根节点上）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行场景，Output 输出（子节点 _Ready 先于父节点执行）：</p>
        <div class="mb-4">
          <Code language="bash" :code="interopOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">反过来，让 GDScript 调用 C# 节点（第 5 节的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Player.cs</code>）同样直接：</p>
        <div class="mb-4">
          <Code language="gdscript" :code="gdscriptCallerCode" title="Scripts/PlayerWatcher.gd（GDScript 调用 C#）" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">什么时候用哪种语言？</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GDScript</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">迭代速度</td> <td class="px-4 py-2 border border-slate-200">保存即生效，原型最快</td> <td class="px-4 py-2 border border-slate-200">需 Build，但 IDE 智能提示与重构强</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型与工程化</td> <td class="px-4 py-2 border border-slate-200">强类型可选，大型工程易松散</td> <td class="px-4 py-2 border border-slate-200">静态强类型、泛型、LINQ、单元测试齐备</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">性能与生态</td> <td class="px-4 py-2 border border-slate-200">多数场景够用；与编辑器/工具脚本结合紧密，社区示例多</td> <td class="px-4 py-2 border border-slate-200">CPU 密集逻辑更有优势；可复用 NuGet 生态</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">平台导出</td> <td class="px-4 py-2 border border-slate-200">全平台（含 Web）</td> <td class="px-4 py-2 border border-slate-200">桌面 / 移动 / 主机；Web 导出长期受限（多以 GDScript 为主）</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实用策略：<strong>新项目尽量统一主语言</strong>（本阶段以 C# 为主）；确需混用时，GDScript 负责编辑器工具、快速原型和少量胶水，C# 负责核心玩法与复杂系统，
          并把跨语言调用<strong>收敛在少数边界节点或 Autoload 上</strong>——彼此只传内置类型（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Vector2</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Array</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code>）和信号。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            同一场景混用 C# / GDScript，就像同一网页里 <strong>JS 与 Rust→WASM 模块互调</strong>：各写各的模块，通过统一的 Web API（DOM、事件）交互。
            跨语言边界像 FFI：能传基础类型和对象引用，但命名约定、类型转换要自己对齐。<code class="bg-purple-100 px-1 rounded text-xs font-mono">[Signal]</code> ≈ <code class="bg-purple-100 px-1 rounded text-xs font-mono">CustomEvent</code>，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Call("take_damage")</code> 像按字符串约定调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">postMessage</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 Go 服务里 <strong>Go 调 C（cgo）</strong> 或 Go 调 Python 子进程：两边都能跑，但边界处的类型转换、命名约定和错误处理必须显式处理。
            Godot 把互操作做成统一的引擎对象模型（<code class="bg-teal-100 px-1 rounded text-xs font-mono">Call</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">Get</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">Set</code>），
            省掉了序列化协议，但 GDScript 的 snake_case 与 C# 的 PascalCase 不会自动互转——要像写接口契约一样记住两侧命名。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：跨语言边界的四个坑</strong><br/>
            1. <strong>命名风格混淆</strong>：C# 里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Call("TakeDamage")</code> 调不到 GDScript（应为 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"take_damage"</code>）；GDScript 连 C# 信号写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"health_changed"</code> 也连不上（应为 <code class="bg-amber-100 px-1 rounded text-xs font-mono">"HealthChanged"</code>）。<br/>
            2. <strong>别跨语言传自定义 C# 类实例</strong>：普通 <code class="bg-amber-100 px-1 rounded text-xs font-mono">class</code> 不是 Godot 对象，GDScript 拿不到；用内置类型、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Dictionary</code> 或继承 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Resource</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">RefCounted</code> 的 Godot 类型。<br/>
            3. <strong>全局类名冲突</strong>：GDScript 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">class_name Enemy</code> 与 C# 脚本类同名会冲突，跨语言项目注意区分命名。<br/>
            4. <strong>Variant 转型</strong>：<code class="bg-amber-100 px-1 rounded text-xs font-mono">Call</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Get</code> 返回 Variant，属性名拼错可能拿到 null，转型前先确认拼写。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>跨语言通信优先走<strong>信号</strong>（解耦、任何语言可连），而不是到处 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Call</code> 具体方法。
            GDScript 侧用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">@onready</code> 缓存节点引用，C# 侧用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">GetNode&lt;Node&gt;("路径")</code> 缓存引用，避免每帧查树。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查清单
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 报错</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决办法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
                            <tr><td class="px-4 py-2 border border-slate-200">附加脚本没有 C# 选项 / 没有 Build 按钮</td> <td class="px-4 py-2 border border-slate-200">下载了普通版 Godot</td> <td class="px-4 py-2 border border-slate-200">换 .NET 版，About 里确认版本号含 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.mono.</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">提示找不到 .NET SDK / 构建失败</td> <td class="px-4 py-2 border border-slate-200">未装 SDK 8+、PATH 未生效或只装了 Runtime</td> <td class="px-4 py-2 border border-slate-200">安装 SDK 8+，重开终端与编辑器，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet --list-sdks</code> 验证</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">NETSDK1045</code>：SDK 不支持 net8.0</td> <td class="px-4 py-2 border border-slate-200">本机 SDK 低于 8.0</td> <td class="px-4 py-2 border border-slate-200">安装 .NET 8 LTS 或更新版本</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">找不到 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Godot.NET.Sdk/4.x.y</code> / 还原失败</td> <td class="px-4 py-2 border border-slate-200">csproj 的 SDK 版本与编辑器不匹配，或 NuGet 缓存/网络问题</td> <td class="px-4 py-2 border border-slate-200">让 Godot 重新生成 csproj / 对齐版本；执行 <code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet restore</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CS0246</code>：找不到 Godot 命名空间</td> <td class="px-4 py-2 border border-slate-200">csproj 的 Sdk 写成了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Microsoft.NET.Sdk</code></td> <td class="px-4 py-2 border border-slate-200">改用 Godot 生成的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> 工程文件</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">GD0001: Missing partial modifier</code></td> <td class="px-4 py-2 border border-slate-200">脚本类没写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">partial</code></td> <td class="px-4 py-2 border border-slate-200">改为 <code class="bg-slate-100 px-1 rounded text-xs font-mono">public partial class Xxx : Node2D</code></td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">运行时报找不到脚本类 / 节点没生效</td> <td class="px-4 py-2 border border-slate-200">类名与文件名不一致，或继承类型与节点不匹配</td> <td class="px-4 py-2 border border-slate-200">保证文件名 = 类名、基类兼容，重新 Build</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">改了 C# 代码运行时还是旧逻辑</td> <td class="px-4 py-2 border border-slate-200">忘记 Build / 热重载失败 / 跑的旧 DLL</td> <td class="px-4 py-2 border border-slate-200">停止 → Build → 重跑；必要时删 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.godot/mono/temp</code> 重建</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">[Export] 变量不出现在 Inspector</td> <td class="px-4 py-2 border border-slate-200">不是 public 属性/字段、类型不支持，或没重新 Build</td> <td class="px-4 py-2 border border-slate-200">写成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">[Export] public int Hp { get; set; } = 100;</code> 并 Build</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">信号报错 / <code class="bg-slate-100 px-1 rounded text-xs font-mono">SignalName</code> 找不到成员</td> <td class="px-4 py-2 border border-slate-200">委托名没以 <code class="bg-slate-100 px-1 rounded text-xs font-mono">EventHandler</code> 结尾，或没构建</td> <td class="px-4 py-2 border border-slate-200">委托命名为 <code class="bg-slate-100 px-1 rounded text-xs font-mono">XxxEventHandler</code>，用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">SignalName.Xxx</code>，重新 Build</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">GDScript 调 C# 方法 / 信号失败</td> <td class="px-4 py-2 border border-slate-200">方法不是 public，或用错命名风格 / 大小写</td> <td class="px-4 py-2 border border-slate-200">C# 方法 public + PascalCase；信号名 PascalCase；C# 调 GDScript 用 snake_case</td></tr>
                            <tr><td class="px-4 py-2 border border-slate-200">Autoload 路径找不到节点</td> <td class="px-4 py-2 border border-slate-200">未注册 Autoload，或 Node Name 与访问路径不一致</td> <td class="px-4 py-2 border border-slate-200">在 Project Settings → Globals → Autoload 注册并核对 Node Name</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">几条典型报错原文（看到别慌，对照上表）：</p>
        <div class="mb-4">
          <Code language="text" :code="errorSamples" title="📟 MSBuild / 运行时错误示例" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：固定排查顺序「编辑器版本 → SDK → 工程文件 → 构建 → 运行」</strong><br/>
            1) 是 .NET 版 Godot；2) <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet --list-sdks</code> 有 8+；3) csproj 用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> 且版本匹配；
            4) 最近一次构建是否成功；5) 运行时是否用上新构建产物。90% 的问题前四步就能定位。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>「干净基线 + 最小复现」：新建只挂 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">HelloGodot.cs</code> 的最小场景验证环境；
            遇到怪问题先剥离无关节点；看构建面板的<strong>第一条</strong>错误（后面的多是连锁反应）；修复后跑一次 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet build</code> 确认 0 Error 0 Warning。
          </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结与阶段 8 预告
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>两个前提</strong>：Godot <strong>.NET 版</strong>（版本号带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.mono.</code>）+ <strong>.NET SDK 8+</strong>，缺一不可。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>项目文件</strong>：首次创建 C# 脚本时自动生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.csproj</code>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Godot.NET.Sdk</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">net8.0</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnableDynamicLoading</code>）与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.sln</code>；别手改成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Microsoft.NET.Sdk</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>脚本三要素</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">using Godot;</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public partial class 文件名 : 节点基类</code>、类名 = 文件名；初始化在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code>，日志用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Print</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">partial</code> 不是可选项</strong>：源生成器要在编译期补脚本路径、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SignalName</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PropertyName</code>、事件包装与属性访问器。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>构建先于运行</strong>：改完 C# 必须 Build（编辑器按钮 / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet build</code> / IDE）；热重载只适合小改方法体，改结构请重跑。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>调试靠外部 IDE</strong>：VS Code / Rider / VS 附加到游戏进程（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">coreclr</code> launch 或 attach）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Autoload 单例</strong>：在 Project Settings → Globals → Autoload 注册，用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;GameManager&gt;("/root/GameManager")</code> 或静态 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instance</code> 访问。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>跨语言互操作</strong>：同一场景可混用；C# 调 GDScript 用 snake_case 字符串（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Call("take_damage")</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Connect("died", ...)</code>），GDScript 调 C# 用 PascalCase（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TakeDamage()</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"HealthChanged"</code>）。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">接下来 8 篇会学什么</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">本篇解决了「能不能跑起来」；接下来 8 篇把阶段 1–7 的 C# 能力逐项映射到 Godot 游戏开发（标题暂定，以菜单为准）：</p>
        <ol class="space-y-2 text-slate-600 mb-4 text-sm">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-2 节点脚本基础</strong>：节点树、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_PhysicsProcess</code> 生命周期、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;</code> 与场景切换。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-3 信号与事件</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Signal]</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code>、C# 事件与 Godot 信号的配合。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-4 输入与角色控制</strong>：Input Map、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CharacterBody2D</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MoveAndSlide</code>、状态机。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-5 物理与碰撞</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Area2D</code>、碰撞层与掩码、射线与受击判定。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-6 动画与场景组织</strong>：AnimationPlayer / AnimatedSprite2D、场景实例化与切换。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-7 UI 与资源系统</strong>：Control 节点、自定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-8 音频、存档与数据持久化</strong>：AudioStreamPlayer、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FileAccess</code> / JSON 存档（呼应阶段 5 的 IO）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>8-9 导出与发布</strong>：导出预设、各平台打包与 .NET 游戏发布注意事项。</span> </li>
        </ol>

        <p class="text-slate-600 leading-relaxed">
          现在就动手把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloGodot.cs</code> 跑起来吧——下一节进入 C# 节点脚本的世界，把节点树、生命周期和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetNode&lt;T&gt;</code> 用到熟练。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-7-8-deploy-docker'" text="← 上一节：发布与 Docker 部署" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-8-2-godot-node-script'" text="下一节：C# 节点脚本基础 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么是 Godot .NET" },
  { id: "sec-2", name: "环境准备" },
  { id: "sec-3", name: "创建 C# 项目与文件" },
  { id: "sec-4", name: "第一个 C# 脚本" },
  { id: "sec-5", name: "partial 与源生成器" },
  { id: "sec-6", name: "构建与热重载" },
  { id: "sec-7", name: "IDE 调试与断点" },
  { id: "sec-8", name: "Autoload 单例" },
  { id: "sec-9", name: "C# ↔ GDScript 互操作" },
  { id: "sec-10", name: "常见错误排查" },
  { id: "sec-11", name: "小结与预告" },
]

// 架构示意图
const architectureDiagram = `你的 C# 脚本 (*.cs)
      │
      │  dotnet build（编辑器 Build 按钮 / CLI / IDE）
      │  Godot.NET.Sdk 驱动：NuGet 还原 → 源生成器 → Roslyn 编译
      ▼
HelloCSharp.dll  ── 引擎加载 ──▶  Godot 引擎（C++ 原生：场景树 / 渲染 / 物理 / 输入）
      ▲                                     │
      └──── 生命周期回调与节点 API ◀────────┘
            _Ready() / _Process(delta) / _PhysicsProcess(delta)
            GetNode<T>() / EmitSignal() / Call() / Get() / Set()

同一场景树里还可以同时挂着 GDScript 节点，两者通过节点 API 与信号通信。`

// 检查 SDK 的终端输出
const sdkCheckTerminal = `# 1. 查看本机所有 .NET SDK（重点：是否有 8.0.x 或更高）
$ dotnet --list-sdks
8.0.404 [C:\\Program Files\\dotnet\\sdk]
10.0.100 [C:\\Program Files\\dotnet\\sdk]

# 2. 查看默认生效版本（可选）
$ dotnet --version
10.0.100

# 3. 确认 Godot 是 .NET 版
# 打开 Godot → Help → About Godot，版本字符串应包含 .mono.
# 例如：4.4.stable.mono.official`

// 项目目录结构
const projectTree = `HelloCSharp/
├── project.godot              ← Godot 项目配置（引擎生成）
├── HelloCSharp.csproj         ← C# 项目文件（Godot 自动生成，Godot.NET.Sdk）
├── HelloCSharp.sln            ← 解决方案文件（给 IDE 用）
├── HelloGodot.cs              ← 第一个 C# 脚本（类名必须叫 HelloGodot）
├── scenes/
│   └── main.tscn              ← 主场景（根节点 Main 挂载 HelloGodot.cs）
└── .godot/                    ← 引擎缓存（不提交 Git）
    └── mono/temp/
        ├── bin/Debug/         ← 编译产物 HelloCSharp.dll / .pdb
        └── obj/               ← 中间产物 + 源生成器生成的 *.g.cs`

// csproj 内容
const csprojCode = `<Project Sdk="Godot.NET.Sdk/4.4.0">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>`

// 第一个 C# 脚本
const helloCode = `using Godot; // Node2D、GD、Engine 都来自 Godot 命名空间
public partial class HelloGodot : Node2D
{
    // 对应 GDScript 的 _ready()：节点及其子节点进入场景树后调用一次
    public override void _Ready()
    {
        GD.Print("Hello, Godot from C#!");
        GD.Print($"当前节点: {Name}，路径: {GetPath()}");
        GD.Print($"引擎版本: {(string)Engine.GetVersionInfo()["string"]}");
    }
}`

// 第一个脚本的输出
const helloOutput = `Hello, Godot from C#!
当前节点: Main
路径: /root/Main
引擎版本: 4.4.stable.mono.official`

// 缺少 partial 的错误示例
const badPartialCode = `using Godot;
// ❌ 少了 partial：源生成器无法把自动生成的绑定代码合并进这个类
public class Enemy : Node2D
{
    public override void _Ready()
    {
        GD.Print("Enemy ready");
    }
}`

// 缺少 partial 的编译输出
const partialErrorOutput = `$ dotnet build
Enemy.cs(4,14): error GD0001: Missing partial modifier on declaration of type 'Enemy';
source generator requires it.
Build FAILED.
    1 Warning(s)
    1 Error(s)`

// Player.cs 完整示例
const playerCode = `using Godot;
public partial class Player : CharacterBody2D
{
    // 导出到 Inspector，可在编辑器里调整并随场景保存
    [Export] public float Speed { get; set; } = 300.0f;
    [Export] public int MaxHealth { get; set; } = 100;
    // 信号委托必须以 EventHandler 结尾，注册出的信号名是 "HealthChanged"
    [Signal]
    public delegate void HealthChangedEventHandler(int currentHealth);
    private int _health;
    private Label _healthLabel = null!;
    public override void _Ready()
    {
        _health = MaxHealth;
        // GetNode<T>：按相对路径取子节点，泛型指定类型
        _healthLabel = GetNode<Label>("HUD/HealthLabel");
        _healthLabel.Text = $"HP: {_health}/{MaxHealth}";
        GD.Print($"[Player] 就绪：速度={Speed}，最大生命={MaxHealth}");
        EmitSignal(SignalName.HealthChanged, _health);
    }
    public override void _PhysicsProcess(double delta)
    {
        // 内置输入动作 ui_left / ui_right / ui_up / ui_down 返回归一化方向向量
        Vector2 direction = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
        Velocity = direction * Speed;
        MoveAndSlide();
    }
    public void TakeDamage(int amount)
    {
        if (_health <= 0)
        {
            return;
        }
        _health = Mathf.Max(0, _health - amount);
        _healthLabel.Text = $"HP: {_health}/{MaxHealth}";
        EmitSignal(SignalName.HealthChanged, _health);
        GD.Print($"[Player] 受到 {amount} 点伤害，剩余 {_health}");
        if (_health == 0)
        {
            GD.Print("[Player] 生命归零！");
        }
    }
}`

// 源生成器补全示意
const generatedCode = `// 下面内容由 Godot 源生成器自动生成（简化示意，你不需要手写）
[ScriptPath("res://Player.cs")]
public partial class Player
{
    public new static class SignalName {
        public static readonly StringName HealthChanged = "HealthChanged";
    }
    public new static class PropertyName {
        public static readonly StringName Speed = "Speed";
        public static readonly StringName MaxHealth = "MaxHealth";
    }
    // 引擎信号包装成 C# 事件
    public event HealthChangedEventHandler HealthChanged {
        add { /* Connect(SignalName.HealthChanged, ...) */ }
        remove { /* Disconnect(SignalName.HealthChanged, ...) */ }
    }
    // [Export] 属性的 getter/setter 接到引擎属性表 + 场景序列化
    // 方法分派表：_Ready / _PhysicsProcess 等虚方法桥接到引擎回调
}`

// 构建终端输出
const buildTerminal = `$ cd HelloCSharp

$ dotnet build
MSBuild version 17.8.3+195e7f5a3 for .NET
  Determining projects to restore...
  Restored C:\\dev\\HelloCSharp\\HelloCSharp.csproj (in 1.2 sec).
  HelloCSharp -> C:\\dev\\HelloCSharp\\.godot\\mono\\temp\\bin\\Debug\\HelloCSharp.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:03.21`

// gitignore
const gitignoreContent = `# Godot 4 引擎缓存（含 C# 构建产物 .godot/mono/temp/）
.godot/

# 如果工程目录里出现了独立的 C# 输出目录，也一并忽略
bin/
obj/`

// VS Code launch.json
const launchJson = `{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Godot: 启动并调试项目",
      "type": "coreclr",
      "request": "launch",
      "preLaunchTask": "build",
      "program": "C:/Tools/Godot/Godot_v4.4-stable_mono_win64.exe",
      "args": ["--path", "\${workspaceFolder}"],
      "cwd": "\${workspaceFolder}",
      "console": "internalConsole",
      "stopAtEntry": false
    },
    {
      "name": "Godot: 附加到正在运行的游戏",
      "type": "coreclr",
      "request": "attach",
      "processId": "\${command:pickProcess}"
    }
  ]
}`

// VS Code tasks.json
const tasksJson = `{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "command": "dotnet",
      "type": "process",
      "args": ["build", "\${workspaceFolder}/HelloCSharp.sln", "/property:GenerateFullPaths=true"],
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": "$msCompile"
    }
  ]
}`

// Autoload 单例
const gameManagerCode = `using Godot;
public partial class GameManager : Node
{
    // 静态快捷访问；_EnterTree 时赋值，场景切换不会销毁本节点
    public static GameManager Instance { get; private set; } = null!;
    public int Score { get; private set; }
    public int HighScore { get; private set; }
    [Signal]
    public delegate void ScoreChangedEventHandler(int newScore);
    public override void _EnterTree()
    {
        Instance = this;
    }
    public override void _ExitTree()
    {
        if (Instance == this)
        {
            Instance = null!;
        }
    }
    public override void _Ready()
    {
        GD.Print($"[GameManager] 全局单例已就绪，路径: {GetPath()}");
    }
    public void AddScore(int amount)
    {
        Score += amount;
        HighScore = Mathf.Max(HighScore, Score);
        EmitSignal(SignalName.ScoreChanged, Score);
        GD.Print($"[GameManager] 加分 {amount}，当前分数 {Score}");
    }
}`

// 使用 Autoload 的 C# 节点
const scoreLabelCode = `using Godot;
public partial class ScoreLabel : Label
{
    private GameManager _gameManager = null!;
    public override void _Ready()
    {
        // 标准访问方式：任何语言、任何节点都通用
        _gameManager = GetNode<GameManager>("/root/GameManager");
        // 订阅 Autoload 发出的信号（C# 事件写法）
        _gameManager.ScoreChanged += OnScoreChanged;
        // 初始化显示
        OnScoreChanged(_gameManager.Score);
    }
    public override void _ExitTree()
    {
        if (_gameManager != null)
        {
            _gameManager.ScoreChanged -= OnScoreChanged;
        }
    }
    private void OnScoreChanged(int newScore)
    {
        Text = $"分数: {newScore}";
        GD.Print($"[ScoreLabel] 界面刷新为: {Text}");
    }
}`

// Autoload 运行输出
const gameManagerOutput = `[GameManager] 全局单例已就绪，路径: /root/GameManager
[ScoreLabel] 界面刷新为: 分数: 0
[GameManager] 加分 10，当前分数 10
[ScoreLabel] 界面刷新为: 分数: 10
[GameManager] 加分 25，当前分数 35
[ScoreLabel] 界面刷新为: 分数: 35`

// GDScript 访问 Autoload
const autoloadGdscript = `extends Node

func _ready() -> void:
    var gm = get_node("/root/GameManager")
    # 调用 C# 公共方法：名称保持 PascalCase；也可以用 call("AddScore", 10)
    gm.call("AddScore", 10)
    # C# 信号名同样是 PascalCase："ScoreChanged"
    gm.connect("ScoreChanged", _on_score_changed)

func _on_score_changed(new_score: int) -> void:
    print("[GDScript HUD] 收到分数变化: %d" % new_score)`

// GDScript 敌人
const enemyGdscript = `extends Node2D
class_name Enemy

signal died(enemy_name: String)

@export var enemy_name: String = "史莱姆"
@export var max_hp: int = 30

var hp: int

func _ready() -> void:
    hp = max_hp
    print("[GDScript] %s 登场，HP=%d" % [enemy_name, hp])

func take_damage(amount: int) -> void:
    if hp <= 0:
        return
    hp = max(0, hp - amount)
    print("[GDScript] %s 受到 %d 点伤害，剩余 %d" % [enemy_name, amount, hp])
    if hp == 0:
        died.emit(enemy_name)

func get_hp() -> int:
    return hp`

// C# 跨语言桥接
const combatBridgeCode = `using Godot;
public partial class CombatBridge : Node
{
    private Node _enemy = null!;
    public override void _Ready()
    {
        _enemy = GetNode<Node>("Enemy");
        // GDScript 信号名保持 snake_case，用字符串 + Callable 订阅
        _enemy.Connect("died", Callable.From<string>(OnEnemyDied));
        // 读取 GDScript 导出属性（snake_case），Get 返回 Variant
        string enemyName = (string)_enemy.Get("enemy_name");
        int maxHp = (int)_enemy.Get("max_hp");
        GD.Print($"[C#] 敌人 {enemyName} 登场，最大生命 {maxHp}");
        // 调用 GDScript 方法（snake_case），返回值显式转型
        _enemy.Call("take_damage", 12);
        int hpAfterFirstHit = (int)_enemy.Call("get_hp");
        GD.Print($"[C#] 读回 HP = {hpAfterFirstHit}");
        // 再打一次，触发 died 信号
        _enemy.Call("take_damage", 20);
    }
    private void OnEnemyDied(string enemyName)
    {
        GD.Print($"[C#] 收到 GDScript 信号 died：{enemyName} 被击败！");
        // 回写 GDScript 属性（snake_case）
        _enemy.Set("enemy_name", enemyName + "（已击败）");
        GD.Print($"[C#] 回写后 enemy_name = {(string)_enemy.Get("enemy_name")}");
    }
}`

// 互操作运行输出
const interopOutput = `[GDScript] 史莱姆 登场，HP=30
[C#] 敌人 史莱姆 登场，最大生命 30
[GDScript] 史莱姆 受到 12 点伤害，剩余 18
[C#] 读回 HP = 18
[GDScript] 史莱姆 受到 20 点伤害，剩余 0
[C#] 收到 GDScript 信号 died：史莱姆 被击败！
[C#] 回写后 enemy_name = 史莱姆（已击败）`

// GDScript 调用 C#
const gdscriptCallerCode = `extends Node

var player: Node

func _ready() -> void:
    player = get_node("../Player")
    # C# 信号名保持 PascalCase
    player.connect("HealthChanged", _on_player_health_changed)
    # C# public 方法名保持 PascalCase（也可用 player.call("TakeDamage", 15)）
    player.call("TakeDamage", 15)

func _on_player_health_changed(current_health: int) -> void:
    print("[GDScript] 玩家血量变化: %d" % current_health)`

// 典型错误输出
const errorSamples = `# 1. 忘了构建 / 类名与文件名不一致（运行时）
ERROR: Cannot instantiate script 'res://Hello.cs': Could not find class 'Hello'.
# 2. 缺少 partial（编译时）
Enemy.cs(4,14): error GD0001: Missing partial modifier on declaration of type 'Enemy';
source generator requires it.
# 3. csproj 用错 SDK（编译时）
HelloCSharp.cs(1,12): error CS0246: The type or namespace name 'Godot' could not be found
# 4. SDK 版本过旧（编译时）
error NETSDK1045: The current .NET SDK does not support targeting .NET 8.0.`
</script>

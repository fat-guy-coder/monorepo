<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">环境搭建与工具链 (.NET SDK / dotnet CLI)</h1>
          <p class="text-sm text-slate-500 mt-1">安装 .NET SDK，掌握 dotnet 命令，跑通你的第一个 C# 程序</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第1节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 认识 .NET SDK -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          先分清：C#、.NET、SDK、Runtime
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多初学者第一反应是「我要学 C#，那到底该装什么？」——答案不是装一个叫「C#」的软件，
          而是安装 <strong>.NET SDK</strong>。先把四个容易混淆的名字理清楚：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">名称</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类比</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C#</td>
                <td class="px-4 py-2 border border-slate-200">一门编程语言（语法、类型、关键字）</td>
                <td class="px-4 py-2 border border-slate-200">菜谱上的语法规则</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">.NET</td>
                <td class="px-4 py-2 border border-slate-200">运行时 + 类库组成的平台，C# 程序跑在它上面</td>
                <td class="px-4 py-2 border border-slate-200">厨房与厨具</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">.NET Runtime</td>
                <td class="px-4 py-2 border border-slate-200">只负责「把编好的程序跑起来」（CLR + 基础类库）</td>
                <td class="px-4 py-2 border border-slate-200">微波炉（只能加热成品）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">.NET SDK</td>
                <td class="px-4 py-2 border border-slate-200">Runtime + 编译器 + CLI 工具 + 模板，开发必装</td>
                <td class="px-4 py-2 border border-slate-200">整套厨房设备 + 厨师工具包</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            SDK 和 Runtime 就像「整套厨房」和「一台微波炉」的关系——你自己要<strong>做饭（写代码）</strong>，
            必须装 SDK（有刀有锅有灶）；而别人只负责<strong>吃（运行你的程序）</strong>，装个 Runtime 就够了。
            所以开发机永远装 SDK，部署服务器才可能只装 Runtime。
          </p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          一句话结论：<strong>学 C# = 安装 .NET SDK</strong>。SDK 自带 Runtime、Roslyn 编译器、<code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet</code>
          命令行工具，以及控制台 / Web / 类库等项目模板。
        </p>
      </section>

      <!-- 2. 安装 SDK -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          安装 .NET SDK（三平台）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          前往微软官方下载页 <a href="https://dotnet.microsoft.com/download" target="_blank"
            class="text-cyan-600 hover:text-cyan-700 underline">dotnet.microsoft.com/download</a>
          选择最新稳定版 SDK。也可以直接用包管理器一条命令安装，下面是三个平台最常见的方式：
        </p>

        <div class="mb-4">
          <h3 class="text-md font-semibold text-slate-700 mb-2">🪟 Windows</h3>
          <div class="mb-3">
            <Code language="bash" :code="windowsInstall" title="📟 Terminal (PowerShell)" />
          </div>
          <p class="text-slate-600 text-sm leading-relaxed">
            也可以直接下载 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.exe</code>
            安装向导，一路「下一步」即可；安装程序会自动配置好 PATH 环境变量。
          </p>
        </div>

        <div class="mb-4">
          <h3 class="text-md font-semibold text-slate-700 mb-2">🍎 macOS</h3>
          <div class="mb-3">
            <Code language="bash" :code="macosInstall" title="📟 Terminal" />
          </div>
        </div>

        <div class="mb-4">
          <h3 class="text-md font-semibold text-slate-700 mb-2">🐧 Linux</h3>
          <div class="mb-3">
            <Code language="bash" :code="linuxInstall" title="📟 Terminal" />
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别装成 Runtime 了！</strong><br/>
            下载页上同时有 <strong>.NET Runtime</strong>、<strong>ASP.NET Core Runtime</strong> 和 <strong>.NET SDK</strong>。
            只有 <strong>.NET SDK</strong> 带编译器和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet</code>
            工具，装错 Runtime 后运行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet run</code> 会提示找不到命令或无法创建项目。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>安装完成后请<strong>重新打开终端</strong>（或重启 IDE），
            否则当前终端读到的还是旧的环境变量，仍会提示 <code class="bg-blue-100 px-1 rounded text-xs font-mono">'dotnet' 不是内部或外部命令</code>。</p>
        </aside>
      </section>

      <!-- 3. 验证安装 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          验证安装：dotnet --version 与 dotnet --info
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          打开新终端，依次运行下面两个命令。<code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--version</code>
          只告诉你<strong>当前生效</strong>的 SDK 版本；<code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--info</code>
          则会列出本机安装的<strong>全部 SDK / Runtime</strong> 以及运行环境信息，排查问题时更常用。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="verifyOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">输出里重点看这几项：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Version（--version）</strong>：当前目录下最终选用的 SDK 版本。多个 SDK 并存时，默认用最新版。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>.NET SDKs installed</strong>：本机装过的所有 SDK 列表。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>RID</strong>：运行时标识符，例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">win-x64</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">osx-arm64</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">linux-x64</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Base Path</strong>：SDK 的安装位置，通常无需手动干预。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>团队协作时可以在仓库根目录放一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">global.json</code>
            锁定 SDK 版本（例如 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet new globaljson --sdk-version 10.0.100</code>），
            避免「我这里编译通过，你那里报版本不兼容」。入门阶段了解即可。</p>
        </aside>
      </section>

      <!-- 4. dotnet CLI 核心命令 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          dotnet CLI 核心命令：new / run / build / watch
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet</code>
          是 .NET 的统一命令行入口，一条命令搞定创建、构建、运行、测试、发布。先记住最常用的 8 个：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">命令</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端 / Go 对应</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet new console</td>
                <td class="px-4 py-2 border border-slate-200">用模板创建控制台项目</td>
                <td class="px-4 py-2 border border-slate-200">npm create vite / go mod init</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet run</td>
                <td class="px-4 py-2 border border-slate-200">编译并运行（一步到位）</td>
                <td class="px-4 py-2 border border-slate-200">npm run dev / go run .</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet build</td>
                <td class="px-4 py-2 border border-slate-200">只编译，输出到 bin/</td>
                <td class="px-4 py-2 border border-slate-200">npm run build / go build</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet watch run</td>
                <td class="px-4 py-2 border border-slate-200">监视文件变化，自动重新运行（热重载）</td>
                <td class="px-4 py-2 border border-slate-200">vite HMR / air</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet test</td>
                <td class="px-4 py-2 border border-slate-200">运行单元测试</td>
                <td class="px-4 py-2 border border-slate-200">vitest / go test ./...</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet add package</td>
                <td class="px-4 py-2 border border-slate-200">安装 NuGet 包</td>
                <td class="px-4 py-2 border border-slate-200">npm install / go get</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet format</td>
                <td class="px-4 py-2 border border-slate-200">按规范自动格式化代码</td>
                <td class="px-4 py-2 border border-slate-200">prettier / gofmt</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">dotnet publish</td>
                <td class="px-4 py-2 border border-slate-200">发布可部署产物（含依赖）</td>
                <td class="px-4 py-2 border border-slate-200">go build -o / vite build</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">动手：3 条命令跑通第一个项目</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600">创建项目目录并进入：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet new console -n HelloDotnet -o HelloDotnet</code></span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600">打开自动生成的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code>，看看它写了什么</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600">运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code>，看到输出即成功</span>
          </li>
        </ol>

        <div class="mb-4">
          <Code language="bash" :code="newProjectTerminal" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">默认生成的 <strong>Program.cs</strong> 只有一行核心代码（C# 9+ 顶级语句写法）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="helloProgram" title="Program.cs" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="helloOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把 .NET 工具链放进你熟悉的前端世界：<code class="bg-purple-100 px-1 rounded text-xs font-mono">dotnet</code> CLI ≈
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">npm / pnpm</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">.csproj</code> ≈
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">package.json</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Program.cs</code> ≈
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">src/main.ts</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">dotnet run</code> ≈
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">npm run dev</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">bin/</code> ≈
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">dist/</code>。
            最大的区别是：.NET 把这些工具<strong>全部内置在 SDK 里</strong>，不需要在配置文件里写 scripts。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            你写 Go 后端时熟悉的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go mod init</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">go run .</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">go build</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">go test ./...</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">go get</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">gofmt</code>，
            在 C# 里分别对应 <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet new</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet run</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet build</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet test</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet add package</code>、
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet format</code>。
            对应关系几乎一对一，只是 C# 的实现走 MSBuild 工程文件，而 Go 走 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go.mod</code> +
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">go build</code> 的简洁路线。
          </p>
        </aside>
      </section>

      <!-- 5. 项目结构与 csproj -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          项目结构与 csproj 文件
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet new console</code>
          后，目录里只有两个手工维护的文件，其余都是自动生成的：
        </p>

        <div class="mb-4">
          <Code language="text" :code="projectTree" title="📁 项目目录结构" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HelloDotnet.csproj</code>：项目文件（XML），声明目标框架、输出类型、依赖等。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code>：源码文件，编译器默认会把项目目录下所有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.cs</code> 文件纳入编译，无需手动登记。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bin/</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">obj/</code>：构建输出与中间产物，<strong>不应提交到 Git</strong>。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-2 leading-relaxed">打开 <strong>HelloDotnet.csproj</strong>，内容非常精简：</p>
        <div class="mb-4">
          <Code language="html" :code="csprojCode" title="HelloDotnet.csproj" />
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
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Sdk="Microsoft.NET.Sdk"</td>
                <td class="px-4 py-2 border border-slate-200">使用 .NET 通用 SDK 构建规则</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">OutputType</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Exe</code> 生成可执行程序；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Library</code> 生成类库 dll</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">TargetFramework</td>
                <td class="px-4 py-2 border border-slate-200">目标框架，如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">net10.0</code>，决定可用 API 与 C# 版本</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">ImplicitUsings</td>
                <td class="px-4 py-2 border border-slate-200">自动引入常用命名空间（System、System.Linq 等），省去一堆 using</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Nullable</td>
                <td class="px-4 py-2 border border-slate-200">启用可空引用类型检查，编译期提醒可能的 null 风险</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面写一个稍微实用点的<strong>环境自检程序</strong>，把前面学到的命令和内置 API 串起来：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="envReportCode" title="Program.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code>，预期输出类似：</p>
        <div class="mb-4">
          <Code language="bash" :code="envReportOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要手改 bin/ 和 obj/</strong><br/>
            这两个目录是每次构建重新生成的。你在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bin/</code> 里改了东西，
            下次 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet run</code> 就会被覆盖；而且它们体积大、机器相关，
            请在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">.gitignore</code> 里加上 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bin/</code> 和
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">obj/</code>（<code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet new gitignore</code> 可一键生成）。
          </p>
        </aside>
      </section>

      <!-- 6. NuGet -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          NuGet 包管理：给项目装「第三方库」
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          NuGet 是 .NET 的官方包管理器，相当于前端的 npm、Go 的模块代理。包信息会写进
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.csproj</code> 的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&lt;PackageReference&gt;</code> 节点，
          下载的包缓存在用户级目录（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">~/.nuget/packages</code>），
          项目目录里不会出现臃肿的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">node_modules</code>。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="nugetCommands" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实战：新建一个项目，安装 <strong>Newtonsoft.Json</strong>，把一个玩家对象序列化成 JSON 再反序列化回来。
          注意 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet add package</code>
          必须在包含 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.csproj</code>
          的目录下执行。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="nugetDemoTerminal" title="📟 Terminal" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="nugetDemoCode" title="Program.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="nugetDemoOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>.NET 内置了 <code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Text.Json</code>
            （命名空间 <code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Text.Json</code>），日常 JSON 场景不一定非要装
            Newtonsoft.Json。这里用它只是为了演示 NuGet 的安装流程；后续课程里的现代项目优先用内置库。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：包还原失败很常见</strong><br/>
            如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet add package</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet run</code>
            报 NU1301 / 网络超时，先检查 NuGet 源（<code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet nuget list source</code>）和代理设置；
            缓存损坏时可用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet nuget locals all --clear</code> 清空后重试。</p>
        </aside>
      </section>

      <!-- 7. IDE -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          IDE 与编辑器怎么选
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工具</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合人群</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Visual Studio 2022+</td>
                <td class="px-4 py-2 border border-slate-200">微软官方重型 IDE，调试、WinForms/WPF、数据库工具齐全；社区版免费</td>
                <td class="px-4 py-2 border border-slate-200">Windows 新手、桌面应用开发</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JetBrains Rider</td>
                <td class="px-4 py-2 border border-slate-200">跨平台，重构与代码分析极强，对 Unity/Godot 支持好</td>
                <td class="px-4 py-2 border border-slate-200">有 JetBrains 全家桶经验、游戏开发</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">VS Code + C# Dev Kit</td>
                <td class="px-4 py-2 border border-slate-200">轻量跨平台，装微软官方 C# Dev Kit 扩展即可获得智能提示、调试、解决方案视图</td>
                <td class="px-4 py-2 border border-slate-200">前端转后端、习惯 VS Code 的开发者</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          无论选哪个 IDE，都建议<strong>先把命令行玩顺</strong>：IDE 底层调用的就是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet</code> 命令，
          学会 CLI 后排查构建错误、在 CI/服务器上部署都会轻松很多。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">安装 VS Code 扩展后，常用辅助命令：</p>
        <div class="mb-4">
          <Code language="bash" :code="ideCommands" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>入门阶段推荐 <strong>VS Code + C# Dev Kit</strong> 或
            <strong>Rider</strong>，直接「打开项目文件夹」即可。写完代码后习惯性运行 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet format</code>
            和 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet build</code>，保证格式统一、无编译警告；
            不要依赖 IDE 的「隐藏生成文件」功能，知道 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">bin/obj</code> 从哪来、能删。
          </p>
        </aside>
      </section>

      <!-- 8. C# 版本与 LTS -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          C# 版本、.NET 版本与 LTS 怎么选
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          .NET 每年 11 月发布一个新大版本，节奏为「<strong>LTS（长期支持，3 年）</strong>」和「<strong>STS（标准支持，18 个月）</strong>」交替。
          C# 语言版本则<strong>绑定在 .NET 版本上</strong>，不需要单独安装：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">.NET 版本</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">支持类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">配套 C#</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">.NET 8</td>
                <td class="px-4 py-2 border border-slate-200">LTS（至 2026-11）</td>
                <td class="px-4 py-2 border border-slate-200">C# 12</td>
                <td class="px-4 py-2 border border-slate-200">存量项目仍很常见</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">.NET 9</td>
                <td class="px-4 py-2 border border-slate-200">STS</td>
                <td class="px-4 py-2 border border-slate-200">C# 13</td>
                <td class="px-4 py-2 border border-slate-200">过渡版本，新项目不推荐</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">.NET 10</td>
                <td class="px-4 py-2 border border-slate-200">LTS（至 2028-11）</td>
                <td class="px-4 py-2 border border-slate-200">C# 14</td>
                <td class="px-4 py-2 border border-slate-200"><strong>当前首选</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          本教程统一以 <strong>.NET 10 / C# 14</strong> 为基准，语法兼容 C# 10 及以上。如果你安装的是更新的版本也没问题；
          若机器上只有 .NET 8 SDK，创建项目时把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TargetFramework</code>
          改成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">net8.0</code> 即可，
          本阶段用到的顶级语句、可空引用类型、插值字符串在 C# 10+ 都已支持。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：C# ≠ .NET</strong><br/>
            别把 C# 和 .NET 当成一回事，更不要把 .NET Framework（老 Windows 专属）和现代的 .NET 8/9/10 混淆。
            下载或搜教程时看到 <strong>.NET Framework 4.8</strong> 多半是十多年前的旧资料；
            除非维护遗留项目，新开发一律用跨平台的现代 .NET（以前叫 .NET Core）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>创建项目时可指定框架：<code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet new console -f net10.0</code>。
            想查看某台机器上有哪些可用模板，用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet new list</code>。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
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
              <tr>
                <td class="px-4 py-2 border border-slate-200">'dotnet' 不是内部或外部命令</td>
                <td class="px-4 py-2 border border-slate-200">PATH 未生效或装成了 Runtime</td>
                <td class="px-4 py-2 border border-slate-200">重开终端；仍不行则确认安装的是 SDK</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">NETSDK1045: 当前 SDK 不支持 net10.0</td>
                <td class="px-4 py-2 border border-slate-200">SDK 版本低于项目目标框架</td>
                <td class="px-4 py-2 border border-slate-200">升级 SDK，或降低 csproj 里的 TargetFramework</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">找不到要运行的项目 / MSB1003</td>
                <td class="px-4 py-2 border border-slate-200">终端不在含 .csproj 的目录</td>
                <td class="px-4 py-2 border border-slate-200">cd 到项目目录，或用 --project 指定路径</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">NU1301 / 还原包超时</td>
                <td class="px-4 py-2 border border-slate-200">NuGet 源网络不通或被代理拦截</td>
                <td class="px-4 py-2 border border-slate-200">检查 nuget source 与代理；清缓存后重试</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：多个 SDK 并存时版本不一致</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet --version</code> 显示的是当前目录选中的 SDK，
            并不一定等于 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet --info</code> 列表里的最新版（比如存在 global.json 时）。
            排查构建问题请以 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet --info</code> 为准。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>每拿到一个新项目，先跑一遍
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet --info</code> 和
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet build</code>，
            确认环境与构建都正常再开始写代码；遇到构建怪问题，先删掉 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">bin/</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">obj/</code>
            后重新 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet build</code>（俗称 clean build）。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>C# 是语言，.NET 是平台</strong>；开发机安装 <strong>.NET SDK</strong>（自带 Runtime、编译器与 CLI），不要只装 Runtime。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet --version</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet --info</code> 验证安装。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>核心命令：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet new console</code> 建项目，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code> 运行，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet build</code> 编译，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet watch</code> 热重载。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>项目由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.csproj</code> 描述；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bin/</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">obj/</code> 是自动生成目录，记得加进 .gitignore。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>第三方库用 NuGet 管理：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet add package &lt;包名&gt;</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>新项目优先选 <strong>LTS</strong>（当前为 .NET 10 / C# 14）；IDE 推荐 VS Code + C# Dev Kit 或 Rider。</span>
          </li>
        </ul>

        <p class="text-slate-600 leading-relaxed">
          环境就绪！下一节我们把这第一个项目拆开，彻底搞懂
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code> 里的每一行、顶级语句与传统
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Main</code> 方法的关系，
          以及代码从源文件变成可执行程序的完整旅程。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'IntroductionToCSharp'" text="← 上一节：C# 介绍" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-1-2-hello-world'" text="下一节：第一个程序与项目结构 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "认识 .NET SDK" },
  { id: "sec-2", name: "安装 SDK" },
  { id: "sec-3", name: "验证安装" },
  { id: "sec-4", name: "dotnet CLI 核心命令" },
  { id: "sec-5", name: "项目结构与 csproj" },
  { id: "sec-6", name: "NuGet 包管理" },
  { id: "sec-7", name: "IDE 与编辑器" },
  { id: "sec-8", name: "C# 版本与 LTS" },
  { id: "sec-9", name: "常见错误排查" },
  { id: "sec-10", name: "小结" },
]

// Windows 安装命令
const windowsInstall = `# 方式一：winget（Windows 10/11 自带）
winget install Microsoft.DotNet.SDK.10

# 方式二：下载官方 .exe 安装包
# https://dotnet.microsoft.com/download

# 安装后重开终端再验证
dotnet --version`

// macOS 安装命令
const macosInstall = `# 方式一：下载官方 .pkg 安装包（通用，推荐新手）
# https://dotnet.microsoft.com/download

# 方式二：Homebrew
brew install --cask dotnet-sdk

# 验证
dotnet --version`

// Linux 安装命令
const linuxInstall = `# 方式一：微软官方安装脚本（不依赖发行版仓库）
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --channel 10.0

# 把 ~/.dotnet 加入 PATH（写入 ~/.bashrc 或 ~/.zshrc）
export DOTNET_ROOT=$HOME/.dotnet
export PATH=$PATH:$DOTNET_ROOT:$DOTNET_ROOT/tools

# 方式二：Ubuntu / Debian 用 apt
# sudo apt update && sudo apt install -y dotnet-sdk-10.0`

// 验证安装输出
const verifyOutput = `$ dotnet --version
10.0.100

$ dotnet --info
.NET SDK:
 Version:           10.0.100
 Commit:            xxxxxxx
 Workload version:  10.0.100-manifests.xxxx

Runtime Environment:
 OS Name:     Windows
 OS Version:  10.0.26200
 OS Platform: Windows
 RID:         win-x64
 Base Path:   C:\\Program Files\\dotnet\\sdk\\10.0.100\\

.NET workloads installed:
 There are no installed workloads to display.

Host:
  Version:      10.0.0
  Architecture: x64
  Commit:       xxxxxxx

.NET SDKs installed:
  10.0.100 [C:\\Program Files\\dotnet\\sdk]

.NET runtimes installed:
  Microsoft.NETCore.App 10.0.0 [C:\\Program Files\\dotnet\\shared\\Microsoft.NETCore.App]
  Microsoft.AspNetCore.App 10.0.0 [C:\\Program Files\\dotnet\\shared\\Microsoft.AspNetCore.App]`

// 创建项目终端演示
const newProjectTerminal = `$ dotnet new console -n HelloDotnet -o HelloDotnet
The template "Console App" was created successfully.

$ cd HelloDotnet
$ ls
HelloDotnet.csproj  Program.cs  obj/

$ dotnet run
Hello, World!`

// 默认 Program.cs
const helloProgram = `// Program.cs —— dotnet new console 生成的内容（精简注释）
Console.WriteLine("Hello, World!");`

// Hello 输出
const helloOutput = `Hello, World!`

// 项目目录结构
const projectTree = `HelloDotnet/
├── HelloDotnet.csproj   ← 项目配置（手工维护）
├── Program.cs           ← 源码（手工维护）
├── bin/                 ← 构建输出（自动生成，不提交 Git）
│   └── Debug/
│       └── net10.0/
│           ├── HelloDotnet.dll
│           ├── HelloDotnet.exe          (Windows 下的 apphost)
│           ├── HelloDotnet.deps.json
│           └── HelloDotnet.runtimeconfig.json
└── obj/                 ← 中间产物（自动生成，不提交 Git）
    ├── project.assets.json
    └── Debug/
        └── net10.0/`

// csproj 文件内容
const csprojCode = `<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>`

// 环境自检程序
const envReportCode = `using System.Runtime.InteropServices;

Console.WriteLine("===== .NET 环境自检 =====");

// RuntimeInformation 是跨平台判断操作系统/架构的官方 API
Console.WriteLine($"操作系统   : {RuntimeInformation.OSDescription}");
Console.WriteLine($"系统架构   : {RuntimeInformation.OSArchitecture}");
Console.WriteLine($"进程架构   : {RuntimeInformation.ProcessArchitecture}");
Console.WriteLine($"运行时版本 : {Environment.Version}");
Console.WriteLine($"机器名     : {Environment.MachineName}");
Console.WriteLine($"当前目录   : {Environment.CurrentDirectory}");
Console.WriteLine($"CPU 核心数 : {Environment.ProcessorCount}");

// 环境变量可能不存在，所以返回类型是可空的 string?
string? dotnetRoot = Environment.GetEnvironmentVariable("DOTNET_ROOT");
Console.WriteLine(dotnetRoot is null
    ? "DOTNET_ROOT: 未设置（使用默认安装路径）"
    : $"DOTNET_ROOT: {dotnetRoot}");`

// 环境自检输出
const envReportOutput = `$ dotnet run
===== .NET 环境自检 =====
操作系统   : Microsoft Windows 11 Pro for Workstations
系统架构   : X64
进程架构   : X64
运行时版本 : 10.0.0
机器名     : DEV-PC
当前目录   : C:\\dev\\HelloDotnet
CPU 核心数 : 16
DOTNET_ROOT: 未设置（使用默认安装路径）`

// NuGet 常用命令
const nugetCommands = `# 给当前项目添加包（自动写入 .csproj）
dotnet add package Newtonsoft.Json

# 指定精确版本
dotnet add package Newtonsoft.Json --version 13.0.3

# 查看项目引用的包
dotnet list package

# 移除包
dotnet remove package Newtonsoft.Json

# 还原依赖（clone 项目后常用，dotnet run 也会自动还原）
dotnet restore`

// NuGet 实战终端
const nugetDemoTerminal = `$ dotnet new console -n NuGetDemo -o NuGetDemo
$ cd NuGetDemo

$ dotnet add package Newtonsoft.Json
info : PackageReference for package 'Newtonsoft.Json' version '13.0.3'
       added to file 'NuGetDemo.csproj'.

$ dotnet run
===== 序列化后的 JSON =====
{
  "Name": "阿星",
  "Level": 7,
  "Hp": 86.5
}
反序列化: 阿星 等级 7 HP 86.5`

// NuGet 实战代码
const nugetDemoCode = `using Newtonsoft.Json;

var player = new Player { Name = "阿星", Level = 7, Hp = 86.5 };

// 对象 → JSON 字符串
string json = JsonConvert.SerializeObject(player, Formatting.Indented);
Console.WriteLine("===== 序列化后的 JSON =====");
Console.WriteLine(json);

// JSON 字符串 → 对象（返回类型可空，用 ?. 安全访问）
Player? restored = JsonConvert.DeserializeObject<Player>(json);
Console.WriteLine($"反序列化: {restored?.Name} 等级 {restored?.Level} HP {restored?.Hp}");

// 顶级语句之后可以继续声明类型
class Player
{
    public string Name { get; set; } = "";
    public int Level { get; set; }
    public double Hp { get; set; }
}`

// NuGet 实战输出
const nugetDemoOutput = `===== 序列化后的 JSON =====
{
  "Name": "阿星",
  "Level": 7,
  "Hp": 86.5
}
反序列化: 阿星 等级 7 HP 86.5`

// IDE 辅助命令
const ideCommands = `# 新建解决方案文件（多项目时用于聚合）
dotnet new sln -n MySolution

# 把项目加入解决方案
dotnet sln MySolution.sln add HelloDotnet/HelloDotnet.csproj

# 打开项目时自动装好依赖并恢复
dotnet restore

# 统一代码格式
dotnet format`
</script>

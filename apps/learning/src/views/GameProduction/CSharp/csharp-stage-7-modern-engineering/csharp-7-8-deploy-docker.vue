<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🚀 发布、AOT 与 Docker 部署</h1>
          <p class="text-sm text-slate-500 mt-1">dotnet publish · RID · 框架依赖/自包含/单文件 · Native AOT · ReadyToRun · 多阶段 Dockerfile · docker-compose</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段7 · 第8节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 发布概览 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          从源码到可部署产物
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面几节我们写的 C# 代码，最终要给用户或服务器跑起来。C# 是编译到 IL（中间语言）再在运行时由 CLR JIT 成机器码的语言，所以「发布」比 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">go build</code> 多了一层选择：<strong>目标机器上有没有 .NET 运行时？运行在什么系统/CPU 上？要不要把运行时一起打包？</strong> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet publish</code> 就是回答这些问题的统一入口。
        </p>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🧭 一次发布要决定的 4 件事</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
            <li><strong>配置</strong>：<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">-c Release</code> 开启优化、去掉调试符号；Debug 只用于开发。</li>
            <li><strong>目标平台 RID</strong>：<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">linux-x64</code>、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">linux-arm64</code>、<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">win-x64</code> 等，决定原生依赖和启动器。</li>
            <li><strong>运行时携带方式</strong>：框架依赖（目标机装 runtime）/ 自包含（把 runtime 一起打包）/ Native AOT（提前编译成本机原生代码）。</li>
            <li><strong>打包形态</strong>：普通文件夹 / 单文件（<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">PublishSingleFile</code>）/ 容器镜像（Docker）。</li>
          </ol>
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">命令</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">产物</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet build</code></td>
                <td class="px-4 py-2 border border-slate-200">开发期编译，生成 IL + 依赖文件</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">bin/Debug/net9.0/</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet publish</code></td>
                <td class="px-4 py-2 border border-slate-200">按发布配置整理产物：复制内容文件、按 RID 解析原生资产、执行发布目标</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">bin/Release/net9.0/publish/</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-o</code> 指定目录</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet run</code></td>
                <td class="px-4 py-2 border border-slate-200">本地编译并运行（开发用）</td>
                <td class="px-4 py-2 border border-slate-200">不产生可交付物</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">dotnet build</code> 像在厨房里<strong>把菜切好备料</strong>（开发时反复改反复切）；<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">dotnet publish</code> 像<strong>打包外卖</strong>：不仅要装好菜，还要决定「顾客家里有没有灶台（.NET 运行时）」——框架依赖就是只送食材、让顾客自己用家里灶台加热；自包含是把便携炉和食材一起装箱；Native AOT 则是直接送出已经做熟的菜，顾客开盖即食（启动快），但菜品只能按固定做法做（不能用某些需要现场发挥的烹调手法，比如动态反射）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>本地开发永远用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet run</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet watch</code>；交付服务器/镜像、压测、排查性能问题才需要 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">dotnet publish -c Release</code>。Debug 构建包含大量未优化代码和断言，性能和体积都差很多。</p>
        </aside>
      </section>

      <!-- 2. publish 核心参数与 RID -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          dotnet publish 核心参数与 RID
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>RID（Runtime Identifier，运行时标识符）</strong>是「操作系统 + CPU 架构（+ C 运行库）」的组合名，比如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">linux-x64</code>。它会决定下载哪一套原生运行时、包含哪个原生启动器（apphost），以及单文件/AOT 编译的目标平台。查看当前机器：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet --info</code>。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="publishParamsCode" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">等价 csproj 属性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-c Release</code></td>
                <td class="px-4 py-2 border border-slate-200">—（构建配置）</td>
                <td class="px-4 py-2 border border-slate-200">优化代码，发布必带</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-o ./out</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PublishDir</code></td>
                <td class="px-4 py-2 border border-slate-200">指定输出目录</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-r &lt;RID&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RuntimeIdentifier</code></td>
                <td class="px-4 py-2 border border-slate-200">目标平台，如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">linux-x64</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">linux-musl-x64</code>（Alpine）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">--self-contained true/false</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SelfContained</code></td>
                <td class="px-4 py-2 border border-slate-200">是否把 .NET 运行时一起打包（默认：不指定 RID 时为 false）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-p:PublishSingleFile=true</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PublishSingleFile</code></td>
                <td class="px-4 py-2 border border-slate-200">合并为单个可执行文件（需 RID）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-p:EnableCompressionInSingleFile=true</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EnableCompressionInSingleFile</code></td>
                <td class="px-4 py-2 border border-slate-200">压缩单文件，体积更小，首次启动稍慢</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-p:PublishReadyToRun=true</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PublishReadyToRun</code></td>
                <td class="px-4 py-2 border border-slate-200">预编译 IL 为原生代码，降低启动 JIT 开销（需 RID）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-p:PublishAot=true</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">PublishAot</code></td>
                <td class="px-4 py-2 border border-slate-200">Native AOT：发布时直接编译成本机原生可执行文件</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-p:UseAppHost=false</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">UseAppHost</code></td>
                <td class="px-4 py-2 border border-slate-200">不生成原生启动器，容器里用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet App.dll</code> 启动（镜像构建常用）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🗺️ 常见 RID 速查</p>
          <div class="flex flex-wrap gap-2 text-xs font-mono">
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">linux-x64</span>
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">linux-arm64</span>
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">linux-musl-x64（Alpine）</span>
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">win-x64</span>
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">win-arm64</span>
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">osx-arm64</span>
            <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded">osx-x64</span>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">dotnet publish</code> 有点像前端的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">vite build</code> + 打包部署：先决定构建模式（<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">mode=production</code> ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">-c Release</code>），再决定产物怎么跑（SSR/Node 需要目标机器有 Node ≈ 框架依赖；把 Node 一起打进去 ≈ 自包含；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">pkg</code>/<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">bun build --compile</code> 打成可执行文件 ≈ 单文件 / AOT）。RID 则像前端的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">browserslist</code> / <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">process.platform</code>——产物只面向特定的运行环境和架构。
          </p>
        </aside>
      </section>

      <!-- 3. 部署形态实战：FDD / SCD / 单文件 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          部署形态对比与实战（示例 1）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先看三种发布形态的差别，再用一个真实的小命令行程序 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvoiceCli</code>（计算订单税费）亲手发布一遍、对比产物大小。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">框架依赖（FDD）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">自包含（SCD）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">单文件（SingleFile）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Native AOT</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">产物</td>
                <td class="px-4 py-2 border border-slate-200">dll + deps.json + runtimeconfig.json</td>
                <td class="px-4 py-2 border border-slate-200">dll + 整个 .NET 运行时文件夹</td>
                <td class="px-4 py-2 border border-slate-200">一个可执行文件（运行时打进包内）</td>
                <td class="px-4 py-2 border border-slate-200">一个原生 ELF/PE/Mach-O 可执行文件</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">目标机装 runtime</td>
                <td class="px-4 py-2 border border-slate-200">需要（ASP.NET Core 项目还要 ASP.NET Runtime）</td>
                <td class="px-4 py-2 border border-slate-200">不需要</td>
                <td class="px-4 py-2 border border-slate-200">不需要</td>
                <td class="px-4 py-2 border border-slate-200">不需要</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">体积（控制台）</td>
                <td class="px-4 py-2 border border-slate-200">几十 KB ~ 几 MB</td>
                <td class="px-4 py-2 border border-slate-200">约 70 MB</td>
                <td class="px-4 py-2 border border-slate-200">约 70 MB（压缩后约 30 MB）</td>
                <td class="px-4 py-2 border border-slate-200">约 2 ~ 10 MB</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">启动</td>
                <td class="px-4 py-2 border border-slate-200">需要 JIT</td>
                <td class="px-4 py-2 border border-slate-200">需要 JIT</td>
                <td class="px-4 py-2 border border-slate-200">需要 JIT；压缩单文件首次略慢</td>
                <td class="px-4 py-2 border border-slate-200">无 JIT，最快</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">反射 / 动态加载</td>
                <td class="px-4 py-2 border border-slate-200">完整支持</td>
                <td class="px-4 py-2 border border-slate-200">完整支持</td>
                <td class="px-4 py-2 border border-slate-200">完整支持</td>
                <td class="px-4 py-2 border border-slate-200">受限（裁剪 + 静态可分析）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">典型用途</td>
                <td class="px-4 py-2 border border-slate-200">服务器已统一装好 runtime、内网工具</td>
                <td class="px-4 py-2 border border-slate-200">目标机无法装 runtime 的普通服务器发布</td>
                <td class="px-4 py-2 border border-slate-200">给用户分发 CLI / 小工具</td>
                <td class="px-4 py-2 border border-slate-200">Serverless、CLI、对启动/内存敏感的服务</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">先创建示例项目：</p>

        <div class="mb-4">
          <Code language="csharp" :code="invoiceCliCode" title="InvoiceCli/Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="invoiceCsprojCode" title="InvoiceCli/InvoiceCli.csproj" :hiddenToolbar="true" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="publishModesCode" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意最后三行的差别：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">fdd</code> 只有一个小 dll + 清单文件，<strong>离开已安装的 .NET 运行时根本跑不起来</strong>；而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">scd</code> 把运行时全部塞进目录，拷到任何同架构 Linux 都能直接运行；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">single</code> 只是把 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">scd</code> 打成一个文件，体积并没有变小（加压缩才会）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>单文件发布不是「无依赖」——它仍然依赖目标系统的原生 C 运行库（<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">glibc</code> 系 Linux 用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">linux-x64</code>，Alpine 等 musl 系必须用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">linux-musl-x64</code>，否则运行时报「找不到 libc / 无法启动」）。另外单文件里的<strong>内容文件</strong>（如配置文件模板、静态资源）默认不会自动合并，需要在 csproj 里用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">&lt;Content CopyToPublishDirectory="PreserveNewest" /&gt;</code> 显式声明，或用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IncludeAllContentForSelfExtract</code> 一起解包。</p>
        </aside>
      </section>

      <!-- 4. Native AOT -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Native AOT：提前编译成原生机器码（示例 2）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Native AOT（Ahead-Of-Time）</strong>在发布时就用 ILCompiler 把 IL 直接编译成目标平台的原生机器码，<strong>产物里不再包含 IL 和 JIT</strong>。收益：启动时间从几十~几百毫秒降到几毫秒、内存占用更低、单文件体积更小、没有 JIT 预热问题。代价：一切都要在<strong>编译期静态确定</strong>——动态反射、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Assembly.Load</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Reflection.Emit</code> 都不可用，库没有标注裁剪兼容就会报警告甚至运行时崩。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能力 / 场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Native AOT 支持度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">控制台 / 类库 / Worker</td>
                <td class="px-4 py-2 border border-slate-200 text-emerald-600 font-medium">✅ 支持</td>
                <td class="px-4 py-2 border border-slate-200">最成熟的 AOT 场景</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">ASP.NET Core Minimal API</td>
                <td class="px-4 py-2 border border-slate-200 text-emerald-600 font-medium">✅ 支持（.NET 8+）</td>
                <td class="px-4 py-2 border border-slate-200">仅限 Minimal API；MVC / Razor Pages 不支持</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">System.Text.Json</td>
                <td class="px-4 py-2 border border-slate-200 text-amber-600 font-medium">⚠️ 需源生成器</td>
                <td class="px-4 py-2 border border-slate-200">必须用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">JsonSerializerContext</code>，不能走反射序列化</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">EF Core</td>
                <td class="px-4 py-2 border border-slate-200 text-amber-600 font-medium">⚠️ 不推荐 / 有限</td>
                <td class="px-4 py-2 border border-slate-200">大量依赖反射与表达式编译，AOT 支持不完整；数据库服务建议用普通发布或 ReadyToRun</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">反射 / 动态代理 / 插件</td>
                <td class="px-4 py-2 border border-slate-200 text-red-500 font-medium">❌ 不支持 / 受限</td>
                <td class="px-4 py-2 border border-slate-200">Moq、Autofac 动态功能、运行时加载程序集都会出问题</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">目标平台</td>
                <td class="px-4 py-2 border border-slate-200">win-x64、linux-x64/arm64、linux-musl-x64、osx-x64/arm64</td>
                <td class="px-4 py-2 border border-slate-200">跨操作系统编译需要目标平台的链接器（clang/lld），通常直接在 Linux 容器或 CI 里构建</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          实战：一个 AOT 兼容的 JSON 序列化控制台程序。关键是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[JsonSerializable]</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">partial JsonSerializerContext</code>，让源生成器在编译期生成序列化代码，运行时不靠反射。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="aotProgramCode" title="AotDemo/Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="aotCsprojCode" title="AotDemo/AotDemo.csproj" :hiddenToolbar="true" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="aotPublishCode" title="📟 Terminal" />
        </div>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🔍 AOT 发布执行流程</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-600 text-sm leading-relaxed">
            <li>还原依赖，运行源生成器（<code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">System.Text.Json</code> 生成 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">AppJsonContext</code> 的读写方法）。</li>
            <li>IL 链接器从 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">Main</code> / 源生成代码出发做<strong>静态可达性分析</strong>，裁掉没被静态引用的程序集和成员。</li>
            <li>ILCompiler 把保留的 IL 直接编译成目标 RID 的原生机器码，链接成单个可执行文件（+ 可选调试符号）。</li>
            <li>产物不含 CLR/JIT，直接由操作系统加载运行；启动时不需要任何运行时初始化。</li>
          </ol>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>在 Windows 上发布 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">-r linux-x64</code> 的 AOT 程序，需要本机装有 C/C++ 工具链和 Linux 链接器（clang + lld），否则报 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Platform linker not found</code> / <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">clang: command not found</code>。最省心的做法是<strong>在 Linux 容器或 GitHub Actions 的 ubuntu runner 里做 AOT 构建</strong>，和部署环境一致。此外，AOT 编译期间出现 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IL2026 / IL3050</code> 这类裁剪/反射警告<strong>不要忽略</strong>——它们往往就是运行时崩溃的前兆。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选型口诀——<strong>要极致启动速度、内存和单文件体积，且代码路径是静态可分析的（CLI、Worker、Minimal API + 源生成 JSON）→ AOT</strong>；<strong>用到 EF Core、MVC、大量反射/第三方插件，或者只是想让启动快一点 → 普通自包含发布 + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">PublishReadyToRun=true</code></strong>。不要为了追时髦硬上 AOT 把 EF Core 项目改残。</p>
        </aside>
      </section>

      <!-- 5. ReadyToRun 与裁剪 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          ReadyToRun 与裁剪（折中方案）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          既想保留 JIT 的完整能力（反射、EF Core、MVC 都能用），又想改善启动速度，这时用 <strong>ReadyToRun（R2R）</strong>：发布时用 Crossgen2 把热路径 IL 预编译成原生代码放进程序集，运行时直接执行原生代码，没覆盖到的部分仍可回退 JIT。代价是程序集体积变大一些、构建变慢，但功能不受影响。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="r2rCode" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>裁剪（Trimming）</strong>是发布时移除未使用程序集代码的能力（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-p:PublishTrimmed=true</code>，自包含发布默认开启）。裁剪靠静态分析猜「哪些代码会通过反射被调用」，猜错了就会运行时缺少成员。单文件项目默认<strong>不</strong>开启裁剪（避免破坏反射）；如果你想给自包含发布瘦身，可显式开启并仔细检查 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IL2xxx</code> 警告。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方案</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">启动速度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">体积</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">反射/EF Core 兼容</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Framework-dependent</td>
                <td class="px-4 py-2 border border-slate-200">慢（完整 JIT）</td>
                <td class="px-4 py-2 border border-slate-200">最小</td>
                <td class="px-4 py-2 border border-slate-200">✅ 完全兼容</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Self-contained (+R2R)</td>
                <td class="px-4 py-2 border border-slate-200">中（热路径已预编译）</td>
                <td class="px-4 py-2 border border-slate-200">大（约 +10~20%）</td>
                <td class="px-4 py-2 border border-slate-200">✅ 兼容</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Trimming</td>
                <td class="px-4 py-2 border border-slate-200">中</td>
                <td class="px-4 py-2 border border-slate-200">明显变小</td>
                <td class="px-4 py-2 border border-slate-200">⚠️ 需验证反射路径</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">Native AOT</td>
                <td class="px-4 py-2 border border-slate-200">最快（无 JIT）</td>
                <td class="px-4 py-2 border border-slate-200">最小</td>
                <td class="px-4 py-2 border border-slate-200">❌ 受限</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 默认就是「AOT」——<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">go build</code> 直接把整个程序静态编译成机器码，没有 JIT、没有运行时 DLL，所以启动快、单文件小是「免费」的；代价是反射有限（依赖 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">reflect</code> 包的代码同样有静态分析限制）、没有动态代码生成。C# 的普通发布更像 Java 的 JVM：IL + 运行时 JIT，换来强大的反射、动态代理、EF Core 等能力。C# 的 ReadyToRun 类似 JVM 的 AOT/CDS 缓存（预编译热路径又保留 JIT 兜底），Native AOT 则是向 Go 看齐；但 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs font-mono">PublishTrimmed</code> 静态裁剪比 Go 的编译器死代码消除更容易误伤反射，这也是生态里 EF Core/Moq 这类反射大户在 AOT 下不适用的原因。
          </p>
        </aside>
      </section>

      <!-- 6. 配置与环境变量 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          环境变量与配置：一份镜像跑多环境（示例 3）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个 Docker 镜像要在开发、测试、生产环境跑，<strong>配置绝不能写死在代码或镜像里</strong>。ASP.NET Core 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IConfiguration</code> 按固定优先级合并多个来源，高优先级覆盖低优先级：
        </p>
        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-mono text-slate-600 leading-relaxed">
            appsettings.json → appsettings.{Environment}.json → User Secrets（仅开发）→ <span class="text-cyan-700 font-semibold">环境变量</span> → 命令行参数
          </p>
          <p class="text-xs text-slate-500 mt-2">
            环境变量里用 <strong>双下划线 <code class="bg-slate-100 px-1 rounded">__</code></strong> 表示层级分隔符 <code class="bg-slate-100 px-1 rounded">:</code>：<code class="bg-slate-100 px-1 rounded">Payment__FeeRate</code> 对应 <code class="bg-slate-100 px-1 rounded">Payment:FeeRate</code>；<code class="bg-slate-100 px-1 rounded">ConnectionStrings__Default</code> 对应 <code class="bg-slate-100 px-1 rounded">ConnectionStrings:Default</code>。
          </p>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 Minimal API 示例综合了本节会用到的全部部署相关能力：<strong>配置绑定（Options 模式）</strong>、<strong>健康检查端点</strong>、<strong>生产环境 JSON 结构化日志</strong>、以及<strong>从环境变量覆盖配置</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="minimalApiCode" title="OrderApi/Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="json" :code="appSettingsCode" title="OrderApi/appsettings.json" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="minimalApiRunCode" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ASPNETCORE_ENVIRONMENT</code>：决定加载哪个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.{Env}.json</code>；容器默认设为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Production</code>（开发环境的异常详情页和 Swagger 不会暴露出去）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ASPNETCORE_URLS</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">--urls</code>：决定监听地址和端口，容器里必须监听 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http://+:8080</code>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">+</code> 表示所有网卡），不能是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localhost</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConnectionStrings__Default</code>：数据库连接串通过环境变量注入（生产用平台 secrets / K8s Secret），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">builder.Configuration.GetConnectionString("Default")</code> 读取。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>Options 模式：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Configure&lt;PaymentOptions&gt;</code> + 注入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IOptions&lt;T&gt;</code>，未来加校验（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateDataAnnotations</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ValidateOnStart</code>）可以在启动时直接因配置错误崩溃，而不是运行到一半才炸。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          这套机制就像 Vite / Next.js 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">.env</code> + <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">import.meta.env</code>：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> 类似默认配置，<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">.env.production</code> 类似 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">appsettings.Production.json</code>，容器环境变量注入就像在 Vercel/Netlify 控制台填 Environment Variables（优先级最高，覆盖文件里的值）。区别：C# 的配置是分层强类型绑定的（Options 模式），<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">Payment__FeeRate</code> 这种「双下划线嵌套」是 .NET 特有约定，前端一般直接写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">VITE_API_URL</code> 这种平铺变量名。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>环境变量的值永远是<strong>字符串</strong>，但配置系统会尝试转换成目标类型——<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Payment__FeeRate=0,01</code> 或带空格的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">"0.01 "</code> 在绑定 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">decimal</code> 时会抛 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code>（受当前区域文化影响），Compose 里记得加引号写标准格式 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">"0.01"</code>。另外，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> 会被<strong>打进镜像</strong>，密码/密钥不要写在这个文件里，用环境变量或 secrets 注入。</p>
        </aside>
      </section>

      <!-- 7. 多阶段 Dockerfile -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Docker 多阶段构建：Dockerfile 实战
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>多阶段构建（multi-stage build）</strong>的核心思想：<strong>构建阶段用大而全的 SDK 镜像，运行阶段只拷贝发布产物到小的运行时镜像</strong>。这样最终镜像里有完整 .NET SDK（几百 MB）和源码吗？没有——只有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet publish</code> 的结果加上 ASP.NET Core 运行时，体积小得多，攻击面也小。
        </p>

        <div class="bg-slate-50 rounded-xl p-4 mb-4 border border-slate-100">
          <p class="text-sm font-semibold text-slate-700 mb-2">🏗️ 两个阶段各司其职</p>
          <ul class="space-y-1 text-slate-600 text-sm">
            <li class="flex items-start gap-2"><span class="text-cyan-500 mt-0.5">▸</span><span><strong>build 阶段</strong>：<code class="bg-slate-100 px-1 py-0.5 rounded text-xs font-mono">mcr.microsoft.com/dotnet/sdk:9.0</code>（含 SDK + 编译器 + NuGet 客户端）。先只拷 <code class="bg-slate-100 px-1 py-0.5 rounded text-xs font-mono">.csproj</code> 做 <code class="bg-slate-100 px-1 py-0.5 rounded text-xs font-mono">restore</code>，利用 Docker 层缓存——只改业务代码时不必重新下载 NuGet 包。</span></li>
            <li class="flex items-start gap-2"><span class="text-cyan-500 mt-0.5">▸</span><span><strong>final 阶段</strong>：<code class="bg-slate-100 px-1 py-0.5 rounded text-xs font-mono">mcr.microsoft.com/dotnet/aspnet:9.0</code>（只有 ASP.NET Core 运行时，没有 SDK）。用 <code class="bg-slate-100 px-1 py-0.5 rounded text-xs font-mono">COPY --from=build</code> 把发布目录搬过来，用 <code class="bg-slate-100 px-1 py-0.5 rounded text-xs font-mono">dotnet OrderApi.dll</code> 启动。</span></li>
          </ul>
        </div>

        <div class="mb-4">
          <Code language="bash" :code="dockerfileCode" title="Dockerfile（Dockerfile 语法）" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="dockerignoreCode" title=".dockerignore" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">逐行拆解 Dockerfile 关键点：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">COPY OrderApi.csproj ./</code> + <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">dotnet restore</code>：先还原依赖，这一层只在 csproj 变化时失效。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">COPY . ./</code> + <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">dotnet publish -c Release -o /app/publish /p:UseAppHost=false</code>：发布成框架依赖产物（运行时由 final 镜像提供，不用自包含）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">FROM aspnet:9.0 AS final</code>：换小镜像，只保留运行时。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">ENV ASPNETCORE_URLS=http://+:8080</code>：监听所有网卡的 8080；这是 Kestrel 在容器里的标准端口。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">RUN apt-get ... curl</code>：给 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">HEALTHCHECK</code> 准备探测工具（官方 aspnet 镜像不预装 curl）。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">USER $APP_UID</code>：.NET 8+ 官方镜像内置非 root 用户 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">app</code>（UID 由 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">APP_UID</code> 提供），以非 root 运行降低容器逃逸风险。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">ENTRYPOINT ["dotnet", "OrderApi.dll"]</code>：用 exec 形式，PID 1 直接是 dotnet 进程，能正确接收 <code class="bg-slate-100 text-cyan-700 px-1 py-0.5 rounded text-xs font-mono">docker stop</code> 的 SIGTERM 做优雅停机。</li>
        </ol>

        <div class="mb-4">
          <Code language="bash" :code="dockerRunCode" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>想进一步压缩镜像体积和安全面，可以用微软的 <strong>chiseled 镜像</strong>：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">mcr.microsoft.com/dotnet/aspnet:9.0-noble-chiseled</code>（约 110 MB，只有运行必需的库、没有 shell、默认非 root）。代价是镜像里没有 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">curl</code>/<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">sh</code>，<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">HEALTHCHECK</code> 得用应用内置方案（比如 .NET 8+ 的 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">--health-check</code> 扩展）或在编排层做探活。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>官方 aspnet 镜像不包含 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">curl</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">wget</code>，直接写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HEALTHCHECK CMD curl ...</code> 会让容器永远处于 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">unhealthy</code>（命令不存在，返回 127）。要么像上面一样在 final 阶段安装 curl，要么用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">dotnet tool</code> / 自定义健康检查程序，要么改用编排层的健康检查。另外，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">EXPOSE 8080</code> 只是<strong>文档声明</strong>，不会改变程序监听端口——真正决定端口的是 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ASPNETCORE_URLS</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">--urls</code>。</p>
        </aside>
      </section>

      <!-- 8. docker-compose 与健康检查 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          docker-compose：应用 + 数据库一键编排
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          实际后端很少只有 API 一个容器，通常还要配套 PostgreSQL / Redis。docker-compose 用一个 YAML 描述多容器拓扑、网络、卷、环境变量和启动依赖。关键点是<strong>健康检查 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">depends_on: condition: service_healthy</code></strong>：保证数据库真正「可接受连接」后 API 才启动，而不是容器进程刚起就急着连库然后崩溃重启。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="composeCode" title="docker-compose.yml（YAML）" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="composeRunCode" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">易错点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">build / image</code></td>
                <td class="px-4 py-2 border border-slate-200">从 Dockerfile 构建并打标签</td>
                <td class="px-4 py-2 border border-slate-200">改了代码忘了 <code class="bg-slate-100 px-1 rounded text-xs font-mono">--build</code>，跑的是旧镜像</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ports</code></td>
                <td class="px-4 py-2 border border-slate-200">宿主机端口:容器端口</td>
                <td class="px-4 py-2 border border-slate-200">容器内端口必须和 <code class="bg-slate-100 px-1 rounded text-xs font-mono">ASPNETCORE_URLS</code> 一致</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">environment</code></td>
                <td class="px-4 py-2 border border-slate-200">注入环境变量</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">__</code> 才是层级分隔符；YAML 里数值最好加引号</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">depends_on</code></td>
                <td class="px-4 py-2 border border-slate-200">声明启动顺序与依赖条件</td>
                <td class="px-4 py-2 border border-slate-200">不带 <code class="bg-slate-100 px-1 rounded text-xs font-mono">condition: service_healthy</code> 只保证启动顺序，不保证服务就绪</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">healthcheck</code></td>
                <td class="px-4 py-2 border border-slate-200">周期性探活，状态变为 healthy/unhealthy</td>
                <td class="px-4 py-2 border border-slate-200">容器里必须有探测命令（curl/pg_isready）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">volumes</code></td>
                <td class="px-4 py-2 border border-slate-200">持久化数据库数据</td>
                <td class="px-4 py-2 border border-slate-200">命名卷删容器不丢数据；匿名卷容易丢</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium"><code class="bg-slate-100 px-1 rounded text-xs font-mono">restart</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">unless-stopped</code> 异常退出自动拉起</td>
                <td class="px-4 py-2 border border-slate-200">启动脚本有 bug 时会导致无限重启刷日志</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          健康检查像餐厅后厨门口的<strong>「营业中」灯牌</strong>：容器进程启动 ≠ 能接客（就像后厨灯亮了，但大厨还在热锅、食材没摆好，这时放客人进来只会被赶出去）。Docker 通过 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">HEALTHCHECK</code> 定期去敲一下 <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">/healthz</code> 的门，回答了「Healthy」才翻牌营业；<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">depends_on: service_healthy</code> 则让前厅（API）等后厨（数据库）真正准备好再开门。
          </p>
        </aside>
      </section>

      <!-- 9. 日志与 CI -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          日志与发布 CI 简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          容器化部署有一个重要约定：<strong>日志写标准输出（stdout/stderr），不要写本地文件</strong>。Docker 会接住 stdout 交给日志驱动（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">docker logs</code> / Kubernetes / Loki / CloudWatch 都能采集）；写进容器文件反而会随容器销毁丢失、撑爆磁盘。ASP.NET Core 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ILogger</code> 默认就输出到控制台，上面示例在 Production 下切成了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AddJsonConsole()</code>，便于日志平台按字段检索。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>结构化日志</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_logger.LogInformation("订单 {OrderId} 支付成功，金额 {Amount}", orderId, amount)</code>，占位符会被提取成字段而不是字符串拼接。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>日志级别</strong>：可通过环境变量 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Logging__LogLevel__Default=Warning</code> 动态调节，无需改镜像。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>本地 vs 容器</strong>：本地 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">docker compose logs -f api</code>；生产一般再经采集器转发到集中式日志系统，并给每个请求加 TraceId（OpenTelemetry）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>优雅停机</strong>：Kestrel 收到 SIGTERM 后会停止接新请求、等待进行中的请求完成（默认 30 秒），所以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ENTRYPOINT</code> 必须用 exec 形式直接跑 dotnet，不要套 shell 脚本吞掉信号。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          发布 CI 的本质是一条流水线：<strong>测试 → 发布 → 构建镜像 → 推仓库 → 部署</strong>。下面是 GitHub Actions 的最小示例，把本节所有命令串起来（构建 AOT 或普通发布 + Docker 镜像）：
        </p>

        <div class="mb-4">
          <Code language="bash" :code="ciYamlCode" title=".github/workflows/release.yml（YAML）" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>CI 里必须做三件事：① <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">dotnet test</code> 失败就阻断发布（既跑上一节写的单元测试，也保证发布前代码能编译）；② 镜像打<strong>不可变标签</strong>（版本号或 git SHA，别只用 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">latest</code>），方便回滚与追溯；③ 构建和部署用同一份已测试的产物，不要部署时重新编译。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>镜像里配置 Docker 层缓存能显著加快 CI：<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">docker/build-push-action@v6</code> 配合 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">cache-from: type=gha</code> / <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">cache-to: type=gha,mode=max</code>；再加上前文「先拷 csproj 再 restore」的分层，日常改业务代码的构建一般一两分钟内完成。</p>
        </aside>
      </section>

      <!-- 10. 与 Go 交叉编译对比 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          与 Go 交叉编译单文件对比
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果你写过 Go 后端，对「一条命令生成单文件静态二进制」应该很熟悉。它在 Docker 里可以基于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">scratch</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">distroless/static</code> 跑出几 MB 的镜像。C# 想接近这种体验，需要单文件自包含或 Native AOT；但设计取舍完全不同。
        </p>

        <div class="mb-4">
          <Code language="bash" :code="goBuildCode" title="📟 Terminal" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="goDockerfileCode" title="Go 服务的多阶段 Dockerfile" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# / .NET</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">构建命令</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o app .</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-p:PublishAot=true</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">交叉编译</td>
                <td class="px-4 py-2 border border-slate-200">内置，改 GOOS/GOARCH 即可（纯 Go 无 CGO）</td>
                <td class="px-4 py-2 border border-slate-200">普通发布能指定任意 RID；AOT 需要目标平台 C 链接器，跨 OS 通常在容器/CI 里编</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">默认产物形态</td>
                <td class="px-4 py-2 border border-slate-200">单个静态二进制（不依赖 libc）</td>
                <td class="px-4 py-2 border border-slate-200">dll + 运行时清单；单文件仍需系统 C 运行库（glibc/musl）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">体积（Hello World）</td>
                <td class="px-4 py-2 border border-slate-200">约 1.5 ~ 2.5 MB</td>
                <td class="px-4 py-2 border border-slate-200">FDD 几十 KB；SCD/单文件约 70 MB；AOT 约 2 ~ 10 MB</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">运行时机制</td>
                <td class="px-4 py-2 border border-slate-200">无 JIT，编译期确定一切</td>
                <td class="px-4 py-2 border border-slate-200">JIT（FDD/SCD/R2R）；AOT 去 JIT 但反射受限</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">容器基础镜像</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">scratch</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">distroless/static</code>，镜像几 MB</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">aspnet:9.0</code>（约 220 MB）/ chiseled（约 110 MB）/ AOT + <code class="bg-slate-100 px-1 rounded text-xs font-mono">runtime-deps</code> 或 chiseled</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">反射 / ORM</td>
                <td class="px-4 py-2 border border-slate-200">reflect 可用但受限；ORM（GORM 等）正常用</td>
                <td class="px-4 py-2 border border-slate-200">JIT 下完整反射 + EF Core；AOT 下 EF Core 不推荐</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          如果你用过 Node/Bun，可以这样对上号：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">dotnet publish</code>（框架依赖）≈ 只提交 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">dist/</code>，服务器上得先装 Node；自包含 ≈ 把 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">node_modules</code> + 一个 Node 可执行文件一起打包；单文件 ≈ <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs font-mono">bun build --compile</code> 打出的自包含可执行文件（内部仍带 JS 引擎/Bun 运行时）；Native AOT ≈ 把整个程序真正提前编译成机器码（类似 Go 的构建结果）。C# 普通发布还有一个独特点：IL 要等第一次调用才 JIT，所以「冷启动慢热起来快」；AOT 则把 JIT 成本挪到了构建阶段。
          </p>
        </aside>
      </section>

      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与排查清单
        </h2>

        <div class="mb-4">
          <Code language="csharp" :code="pitfallCode" title="发布前自检：两类高频配置错误" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>忘了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-c Release</code></strong>：发布出来仍是 Debug 构建，性能差、带 pdb、依赖调试断言。CI 命令固定写死 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-c Release</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>容器里监听 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">localhost</code></strong>：Kestrel 只绑回环网卡，宿主机端口映射转发不进来，表现为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">curl: (56) Recv failure: Connection reset by peer</code> 或一直挂起。用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http://+:8080</code>（或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0.0.0.0:8080</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>没有 .dockerignore</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">COPY . .</code> 会把本机 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bin/</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">obj/</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.git</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">.env</code> 全部塞进构建上下文，构建变慢、缓存失效，甚至可能把密钥打进镜像。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>单文件找不到内容文件</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Directory.GetCurrentDirectory()</code> 拼相对路径，在容器或双击运行时工作目录不同；统一用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AppContext.BaseDirectory</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>RID 选错</strong>：在 Alpine 镜像里跑 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">linux-x64</code> 自包含/AOT 产物会因缺少 glibc 启动失败，应使用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">linux-musl-x64</code>；或者直接用 Debian 系 aspnet 镜像省心。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>健康检查挂了却查不出原因</strong>：先手动 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">docker exec -it shop-api curl -fsS http://localhost:8080/healthz</code> 验证镜像里有没有 curl、程序是否真在 8080 监听；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">docker inspect --format '&#123;&#123;.State.Health.Status&#125;&#125;' shop-api</code> 看健康状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>数据库启动竞态</strong>：没有 wait-for-db 且没配 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">service_healthy</code>，API 先起、连库失败直接退出。除健康检查外，EF Core 可用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">EnableRetryOnFailure()</code> 做连接重试兜底。</span></li>
          <li class="flex items-start gap-2"><span class="text-amber-500 mt-1">▸</span><span><strong>时区/全球化问题</strong>：AOT 开了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InvariantGlobalization=true</code> 后不支持区域性数据（中文日期格式、部分字符串比较行为不同）；基础镜像默认 UTC，日志时间和数据库时间要显式统一时区（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TZ=Asia/Shanghai</code> 或始终存 UTC）。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要把数据库密码、JWT 密钥、第三方 API Key 写进 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">appsettings.json</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">docker-compose.yml</code> 后提交到 Git——镜像层里能看到文件，Git 历史里也永远删不干净。开发用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">dotnet user-secrets</code>，Compose 本地用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">env_file</code>（加入 .gitignore），生产用平台 Secret / K8s Secret / Vault 注入环境变量。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>交付前按这张清单过一遍——<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">dotnet test -c Release</code> 全绿；<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">dotnet publish -c Release</code> 本地能跑；Dockerfile 是多阶段 + 非 root + <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">.dockerignore</code>；容器监听 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">http://+:8080</code>；<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">/healthz</code> 返回 Healthy；配置全部可由环境变量覆盖；日志走 stdout。做到这些，你写的 C# 服务就和 Go 服务一样，能在任何云平台上一键部署了。</p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          📝 小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>dotnet publish</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-c Release</code> + 决定 RID、是否自包含、是否单文件/裁剪/AOT；产物默认在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bin/Release/net9.0/publish</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">-o</code> 目录。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三种形态</strong>：框架依赖（最小、需目标机装 runtime）、自包含（约 70MB 自带 runtime）、单文件（合一个文件，需 RID，压缩后约一半）；单文件不是无依赖，仍依赖目标平台 libc。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Native AOT</strong>：提前编译成原生机器码，启动最快、体积最小、无 JIT；限制是反射受限、JSON 需源生成器、EF Core/MVC 不支持。适合 CLI/Worker/Minimal API。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>ReadyToRun / 裁剪</strong>：R2R 预编译热路径、保留 JIT，兼容反射；裁剪靠静态分析瘦身，需关注 IL2xxx 警告。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>配置</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">appsettings.json</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">__</code> 环境变量覆盖 + Options 强类型绑定；密钥不进仓库和镜像。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Docker</strong>：多阶段构建（sdk 构建 → aspnet 运行）、先还原再拷贝源码利用缓存、非 root（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">USER $APP_UID</code>）、监听 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">http://+:8080</code>、exec 形式 ENTRYPOINT 保证优雅停机。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>健康检查与 compose</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">/healthz</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HEALTHCHECK</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">depends_on: condition: service_healthy</code>；注意镜像里要有 curl/pg_isready。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>CI 与 Go 对比</strong>：流水线测试→发布→镜像→部署；Go 默认单文件静态二进制，C# 用 AOT/单文件向它靠拢，但仍保留 JIT 与反射的取舍——按项目是否需要 EF Core/动态能力来选方案。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          至此阶段 7「现代工程化」全部结束：我们走过了现代 C# 语法与模式、依赖注入、EF Core 数据库、单元测试，最后把服务打包发布到 Docker。你已经具备用 C# 写一个可测试、可部署的后端服务所需的完整工程链路。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-7-7-unit-testing'" text="← 上一节：单元测试 (xUnit / Moq)" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-8-1-godot-csharp-setup'" text="下一节：在 Godot 中启用 C# →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "从源码到可部署产物" },
  { id: "sec-2", name: "publish 参数与 RID" },
  { id: "sec-3", name: "部署形态与示例 1" },
  { id: "sec-4", name: "Native AOT" },
  { id: "sec-5", name: "ReadyToRun 与裁剪" },
  { id: "sec-6", name: "环境变量与配置" },
  { id: "sec-7", name: "多阶段 Dockerfile" },
  { id: "sec-8", name: "docker-compose" },
  { id: "sec-9", name: "日志与 CI" },
  { id: "sec-10", name: "与 Go 单文件对比" },
  { id: "sec-11", name: "常见错误" },
  { id: "sec-12", name: "小结" },
]

const publishParamsCode = `# 查看本机 SDK / 运行时 / RID
$ dotnet --info
.NET SDK:
 Version:           9.0.100
 RID:               win-x64

# 最常用的发布命令：框架依赖 + Release
$ dotnet publish -c Release -o ./out

# 指定目标平台（RID）+ 自包含 + 单文件
$ dotnet publish -c Release -r linux-x64 --self-contained true \\
    -p:PublishSingleFile=true -o ./out/linux

# 等价写法：直接在 csproj 里写属性，命令行就不必每次带
# <PropertyGroup>
#   <SelfContained>true</SelfContained>
#   <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
#   <PublishSingleFile>true</PublishSingleFile>
# </PropertyGroup>`

const invoiceCliCode = `using System.Globalization;

// 示例：InvoiceCli —— 从命令行参数读取金额，计算 6% 税费后打印
var amount = args.Length > 0
    ? decimal.Parse(args[0], CultureInfo.InvariantCulture)
    : 199.00m;

var taxRate = 0.06m;
var tax = Math.Round(amount * taxRate, 2, MidpointRounding.AwayFromZero);
var total = amount + tax;

Console.WriteLine($"订单金额: {amount:F2}");
Console.WriteLine($"税费(6%): {tax:F2}");
Console.WriteLine($"应付合计: {total:F2}");`

const invoiceCsprojCode = `<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AssemblyName>InvoiceCli</AssemblyName>
  </PropertyGroup>
</Project>`

const publishModesCode = `$ dotnet new console -n InvoiceCli
# 用上面的 Program.cs 覆盖模板文件，再进入目录
$ cd InvoiceCli

$ dotnet run -- 199
订单金额: 199.00
税费(6%): 11.94
应付合计: 210.94

# ① 框架依赖（FDD）：要目标机器装 .NET Runtime
$ dotnet publish -c Release -o out/fdd

# ② 自包含（SCD）：把整个运行时打进文件夹
$ dotnet publish -c Release -r linux-x64 --self-contained true -o out/scd

# ③ 自包含单文件：合并成一个可执行文件
$ dotnet publish -c Release -r linux-x64 --self-contained true \\
    -p:PublishSingleFile=true -o out/single

# ④ 单文件 + 压缩：体积明显减小，首次启动稍慢
$ dotnet publish -c Release -r linux-x64 --self-contained true \\
    -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -o out/single-c

$ ls -lh out/fdd/InvoiceCli.dll
-rw-r--r-- 1 dev dev  15K InvoiceCli.dll

$ du -sh out/scd out/single out/single-c
72M     out/scd
71M     out/single
31M     out/single-c

$ ls out/single-c
InvoiceCli

$ ./out/single-c/InvoiceCli 199
订单金额: 199.00
税费(6%): 11.94
应付合计: 210.94`

const aotProgramCode = `using System.Text.Json;
using System.Text.Json.Serialization;

var order = new Order(1024, "机械键盘", 1, 299.00m);

// 通过源生成的 AppJsonContext 序列化，而不是走反射
var json = JsonSerializer.Serialize(order, AppJsonContext.Default.Order);
Console.WriteLine(json);

var back = JsonSerializer.Deserialize(json, AppJsonContext.Default.Order);
Console.WriteLine($"反序列化回对象: {back?.Name} x{back?.Quantity}");

public sealed record Order(int Id, string Name, int Quantity, decimal Price);

// 关键：告诉源生成器为 Order 生成序列化代码，并统一使用 camelCase 命名
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
[JsonSerializable(typeof(Order))]
internal partial class AppJsonContext : JsonSerializerContext;`

const aotCsprojCode = `<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>

    <!-- 开启 Native AOT -->
    <PublishAot>true</PublishAot>
    <!-- 不加载 ICU 全球化数据，减小体积（注意区域性格式受限） -->
    <InvariantGlobalization>true</InvariantGlobalization>
    <!-- 发布时去掉原生调试符号（保留 .dbg 文件便于排错） -->
    <StripSymbols>true</StripSymbols>
  </PropertyGroup>
</Project>`

const aotPublishCode = `$ dotnet new console -n AotDemo
$ cd AotDemo
# 替换 Program.cs 与 csproj 为上面的内容

# 在 Linux / WSL / Linux 容器中发布 linux-x64 AOT 产物
$ dotnet publish -c Release -r linux-x64

  AotDemo -> /src/AotDemo/bin/Release/net9.0/linux-x64/AotDemo

$ ls -lh bin/Release/net9.0/linux-x64/publish/
total 2.6M
-rwxr-xr-x 1 dev dev 2.6M AotDemo

$ file bin/Release/net9.0/linux-x64/publish/AotDemo
AotDemo: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked

$ ./bin/Release/net9.0/linux-x64/publish/AotDemo
{"id":1024,"name":"机械键盘","quantity":1,"price":299.00}
反序列化回对象: 机械键盘 x1

# 若在 Windows 上直接跑，把 RID 换成 win-x64：
# $ dotnet publish -c Release -r win-x64
# 产物：bin\\Release\\net9.0\\win-x64\\publish\\AotDemo.exe`

const r2rCode = `# 自包含 + ReadyToRun：启动快一些，但保留完整 JIT/反射能力
$ dotnet publish -c Release -r linux-x64 --self-contained true \\
    -p:PublishReadyToRun=true -o out/r2r

# 自包含 + 裁剪：移除未使用的代码，体积变小
# （注意检查 IL2xxx 警告，反射路径可能需要 TrimmerRootAssembly 等配置保留）
$ dotnet publish -c Release -r linux-x64 --self-contained true \\
    -p:PublishTrimmed=true -o out/trimmed

# 如果你在 csproj 里想同时支持多种发布方式，可按条件分组：
# <PropertyGroup Condition="'$(Configuration)' == 'Release'">
#   <PublishReadyToRun>true</PublishReadyToRun>
# </PropertyGroup>`

const minimalApiCode = `using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

// 1. 配置绑定：把 appsettings.json / 环境变量里的 Payment 节点绑定成强类型对象
builder.Services.Configure<PaymentOptions>(builder.Configuration.GetSection("Payment"));

// 2. 健康检查服务
builder.Services.AddHealthChecks();

// 3. 生产环境输出结构化 JSON 日志（容器里方便日志平台采集与检索）
if (builder.Environment.IsProduction())
{
    builder.Logging.ClearProviders();
    builder.Logging.AddJsonConsole();
}

var app = builder.Build();

// 健康检查端点：容器 HEALTHCHECK / K8s livenessProbe 会打这个地址
app.MapHealthChecks("/healthz");

// 业务接口：从环境变量 Payment__FeeRate=0.01 可覆盖费率，无需改镜像
app.MapGet("/api/orders/quote", (decimal amount, IOptions<PaymentOptions> options) =>
{
    if (amount <= 0)
        return Results.BadRequest(new { error = "amount 必须大于 0" });

    var opt = options.Value;
    var fee = Math.Round(amount * opt.FeeRate, 2, MidpointRounding.AwayFromZero);
    return Results.Ok(new Quote(amount, fee, amount + fee));
});

app.MapGet("/api/config", (IOptions<PaymentOptions> options, IHostEnvironment env) =>
    Results.Ok(new
    {
        environment = env.EnvironmentName,
        currency = options.Value.Currency,
        feeRate = options.Value.FeeRate,
    }));

app.Run();

public sealed record Quote(decimal Amount, decimal Fee, decimal Total);

public sealed class PaymentOptions
{
    public string Currency { get; init; } = "CNY";
    public decimal FeeRate { get; init; } = 0.006m;
    public string? ApiKey { get; init; }   // 生产通过环境变量注入，不要写进文件
}`

const appSettingsCode = `{
  "Payment": {
    "Currency": "CNY",
    "FeeRate": 0.006
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}`

const minimalApiRunCode = `$ dotnet new web -n OrderApi
$ cd OrderApi
# 替换 Program.cs 与 appsettings.json 为上面的内容

$ dotnet run --urls http://localhost:5080
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5080
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.

$ curl http://localhost:5080/healthz
Healthy

$ curl "http://localhost:5080/api/orders/quote?amount=200"
{"amount":200,"fee":1.2,"total":201.2}

$ curl http://localhost:5080/api/config
{"environment":"Development","currency":"CNY","feeRate":0.006}

# 用环境变量覆盖配置（双下划线表示层级）：不改一行代码、不重新构建
$ Payment__FeeRate=0.01 Payment__Currency=USD dotnet run --urls http://localhost:5080

$ curl "http://localhost:5080/api/orders/quote?amount=200"
{"amount":200,"fee":2,"total":202}

$ curl http://localhost:5080/api/config
{"environment":"Development","currency":"USD","feeRate":0.01}`

const dockerfileCode = `# syntax=docker/dockerfile:1

# ---------- 阶段 1：构建 ----------
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

# 先只拷贝 csproj 并还原依赖：代码变动时这一层可复用缓存
COPY OrderApi.csproj ./
RUN dotnet restore

# 再拷贝源码并发布（容器内不需要自包含，运行时由 final 镜像提供）
COPY . ./
RUN dotnet publish -c Release -o /app/publish /p:UseAppHost=false

# ---------- 阶段 2：运行 ----------
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app

# 监听所有网卡的 8080，环境切到 Production
ENV ASPNETCORE_URLS=http://+:8080 \\
    ASPNETCORE_ENVIRONMENT=Production

# 官方 aspnet 镜像不带 curl，健康检查需要自己装
RUN apt-get update \\
    && apt-get install -y --no-install-recommends curl \\
    && rm -rf /var/lib/apt/lists/*

# 只拷贝发布产物，不带 SDK 和源码
COPY --from=build /app/publish ./

# .NET 8+ 官方镜像内置非 root 用户 app（UID = APP_UID）
USER $APP_UID

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \\
  CMD curl -fsS http://localhost:8080/healthz || exit 1

# exec 形式：dotnet 进程作为 PID 1，能正确接收 SIGTERM 优雅停机
ENTRYPOINT ["dotnet", "OrderApi.dll"]`

const dockerignoreCode = `**/bin/
**/obj/
**/.vs/
.git/
.gitignore
TestResults/
Dockerfile
docker-compose.yml
*.md
.env
.env.*`

const dockerRunCode = `$ docker build -t shop-api:1.0 .
[+] Building 38.6s (15/15) FINISHED
 => [internal] load build definition from Dockerfile
 => [build 1/4] COPY OrderApi.csproj ./
 => [build 2/4] RUN dotnet restore
 => [build 3/4] COPY . ./
 => [build 4/4] RUN dotnet publish -c Release -o /app/publish /p:UseAppHost=false
 => [final 1/5] FROM mcr.microsoft.com/dotnet/aspnet:9.0
 => [final 4/5] COPY --from=build /app/publish ./
 => => naming to docker.io/library/shop-api:1.0

$ docker image ls shop-api
REPOSITORY   TAG   IMAGE ID       CREATED          SIZE
shop-api     1.0   3a7d91f2c0b4   12 seconds ago   226MB

$ docker run -d --name shop-api -p 8080:8080 -e Payment__FeeRate=0.01 shop-api:1.0
8f3c2a1b7d9e6c4a5f0e2d1b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d

$ curl http://localhost:8080/healthz
Healthy

$ curl "http://localhost:8080/api/orders/quote?amount=200"
{"amount":200,"fee":2,"total":202}

$ docker logs shop-api
{"Timestamp":"2026-01-15T08:00:01.1234567Z","EventId":14,"LogLevel":"Information","Category":"Microsoft.Hosting.Lifetime","Message":"Now listening on: http://[::]:8080"}

$ docker stats --no-stream shop-api
CONTAINER ID   NAME       CPU %    MEM USAGE / LIMIT
8f3c2a1b7d9e   shop-api   0.12%    64MiB / 1GiB

$ docker stop shop-api     # 发送 SIGTERM，Kestrel 优雅停机`

const composeCode = `services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    image: shop-api:1.0
    ports:
      - "8080:8080"
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      Payment__FeeRate: "0.01"
      Payment__ApiKey: "sk_live_xxx"     # 本地演示；生产用 secrets 注入，别提交仓库
    depends_on:
      db:
        condition: service_healthy       # 等数据库真正就绪再启动 API
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8080/healthz"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: shop
      POSTGRES_PASSWORD: shop123
      POSTGRES_DB: shop
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shop -d shop"]
      interval: 5s
      timeout: 3s
      retries: 10
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:`

const composeRunCode = `$ docker compose up -d --build
[+] Running 3/3
 ✔ Network shop_default  Created
 ✔ Container shop-db-1   Healthy
 ✔ Container shop-api-1  Started

$ docker compose ps
NAME          IMAGE          COMMAND                  SERVICE   STATUS                    PORTS
shop-api-1    shop-api:1.0   "dotnet OrderApi.dll"    api       Up 12 seconds (healthy)   0.0.0.0:8080->8080/tcp
shop-db-1     postgres:16    "docker-entrypoint.s…"   db        Up 15 seconds (healthy)   5432/tcp

$ docker compose logs -f api
api-1  | {"LogLevel":"Information","Category":"Microsoft.Hosting.Lifetime","Message":"Now listening on: http://[::]:8080"}

$ curl http://localhost:8080/healthz
Healthy

$ docker compose down          # 停止并删除容器（pgdata 卷保留数据）`

const ciYamlCode = `name: release

on:
  push:
    branches: [main]
    tags: ["v*"]

jobs:
  test-build-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "9.0.x"

      - name: Unit tests
        run: dotnet test -c Release

      - name: Publish artifact
        run: dotnet publish -c Release -r linux-x64 --self-contained false -o out

      - name: Set up Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image (cache enabled)
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: shop-api:\${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      # 后续步骤：docker/login-action 登录仓库 → push 带版本号和 sha 标签
      # → 在服务器上 docker compose pull && docker compose up -d`

const goBuildCode = `$ mkdir goshop && cd goshop
$ go mod init example.com/goshop

# 写入 main.go 后交叉编译 Linux 静态二进制
$ CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -o app .

$ ls -lh app
-rwxr-xr-x 1 dev dev 2.1M app

$ file app
app: ELF 64-bit LSB executable, x86-64, statically linked, Go BuildID=..., stripped

# 没有安装任何 .NET/Go 运行时的 Linux 机器也能直接运行
$ ./app
orders api listening on :8080`

const goDockerfileCode = `# syntax=docker/dockerfile:1
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \\
    go build -ldflags="-s -w" -o /app .

FROM gcr.io/distroless/static-debian12
WORKDIR /app
COPY --from=build /app /app
EXPOSE 8080
ENTRYPOINT ["/app"]

# 最终镜像通常只有 5 ~ 15 MB，因为既没有 Go 工具链，也没有系统运行时`

const pitfallCode = `// ❌ 容器里监听 localhost：宿主机端口映射转发不进来
// builder.WebHost.UseUrls("http://localhost:5000");

// ✅ 监听所有网卡，端口与 Dockerfile 的 EXPOSE / compose 映射一致
builder.WebHost.UseUrls("http://+:8080");

// ❌ 用工作目录拼路径：命令行运行、Docker、双击启动时当前目录各不相同
var badPath = Path.Combine(Directory.GetCurrentDirectory(), "templates", "invoice.html");

// ✅ 用程序集所在目录作为基准（发布目录 / 单文件解包目录都稳定）
var baseDir = AppContext.BaseDirectory;
var safePath = Path.Combine(baseDir, "templates", "invoice.html");

// ❌ 环境变量层级写错：单下划线不会被当成配置层级分隔符
// 设置 Payment_FeeRate=0.01 不会覆盖 Payment:FeeRate

// ✅ 双下划线才是层级分隔符
// 设置 Payment__FeeRate=0.01 才会覆盖 Payment:FeeRate
// 设置 ConnectionStrings__Default=... 才会被 GetConnectionString("Default") 读到`
</script>

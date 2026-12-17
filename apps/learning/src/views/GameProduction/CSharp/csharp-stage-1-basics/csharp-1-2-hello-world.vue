<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">第一个程序与项目结构</h1>
          <p class="text-sm text-slate-500 mt-1">从 Hello World 读懂顶级语句、命名空间、Main 方法与编译流程</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第2节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. Hello World -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          Hello World：第一行 C# 代码
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节我们搭好了环境。现在新建一个控制台项目，打开 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code>，
          把内容改成下面这样，然后运行 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code>：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="helloWorldCode" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="helloWorldOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">逐行拆解这两行代码：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Console</code>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System</code> 命名空间下负责控制台输入输出的类，可以理解为「控制台工具包」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">WriteLine</code>：Console 上的静态方法，把字符串写到标准输出并<strong>换行</strong>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"你好，C#！"</code>：字符串字面量，用英文双引号包起来。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>分号 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">;</code></strong>：C# 语句的结束符，类似 JS/TS 但这里<strong>不可省略</strong>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>没有写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">class</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main</code></strong>：这就是 C# 9 引入的<strong>顶级语句</strong>，编译器会在背后自动补全入口结构。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>C# 的大小写非常敏感：<code class="bg-blue-100 px-1 rounded text-xs font-mono">console</code>（全小写）报错，
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">Console</code> 才对；<code class="bg-blue-100 px-1 rounded text-xs font-mono">writeline</code> 同样报错。
            几乎所有公共类型和方法都采用 <strong>PascalCase</strong>（首字母大写）。</p>
        </aside>
      </section>

      <!-- 2. 顶级语句 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          顶级语句（Top-level statements）原理
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          「顶级语句」是 C# 9（.NET 5）引入的语法糖：允许你<strong>直接写可执行语句</strong>，不必手动包一层
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class</code> 和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Main</code>。
          编译器 Roslyn 会偷偷把顶层代码放进一个自动生成的 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program</code> 类的主方法里：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="compilerViewCode" title="编译器生成的幕后结构（示意）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">顶级语句的几条硬规则，一开始记牢能少踩很多坑：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>整个项目只能有一个文件</strong>使用顶级语句，多个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.cs</code> 都写顶层代码会报 <strong>CS8802</strong>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">using</code> 指令必须在最上面</strong>，<strong>类型 / 命名空间声明必须放在顶级语句之后</strong>，否则报 <strong>CS8803</strong>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>顶级语句内部可以<strong>隐式使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">args</code></strong>（命令行参数数组），也可以直接写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">return;</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">return 0;</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>可以在顶级语句里直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await</code>，编译器会自动生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">async Task Main</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不要既写顶级语句又写显式 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Main</code></strong>：编译器会把顶级语句当作入口，对显式 Main 发出<strong>警告 CS7022</strong> 并忽略它；而两个类都写 Main 则会报 <strong>CS0017</strong>（多个入口点）。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>执行流程：</strong>当你运行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code>，运行时实际发生的是：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译器读取 Program.cs，把顶级语句包进合成方法 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Program.&lt;Main&gt;$</code>。</li>
          <li>检查整个项目确实只有一个入口点（顶级语句或显式 Main）。</li>
          <li>CLR 从入口点开始逐条执行语句。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Console.WriteLine</code> 把文本写入标准输出，进程结束后把控制权交还终端。</li>
        </ol>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            顶级语句就像去快餐店直接说「我要一份汉堡」——你不用先递交一张写着「我是顾客、我要点餐、我要付款」的表单，
            店员（编译器）会自动帮你把流程走完。但如果店里同时有两个人都直接点餐（多个文件的顶级语句），
            店员就不知道该先服务谁了（CS8802）。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            顶级语句非常像你在 Node.js 里直接写一个脚本：<code class="bg-purple-100 px-1 rounded text-xs font-mono">console.log("hi")</code>
            就能跑，不需要包 <code class="bg-purple-100 px-1 rounded text-xs font-mono">function main()</code>。
            而传统 C# 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">class Program { static void Main() }</code> 则像老式 Java/Go
            必须有一个明确的入口函数。编译器「自动补 Main」就相当于 <code class="bg-purple-100 px-1 rounded text-xs font-mono">npm run</code>
            自动找到你的入口脚本。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 里，每个可执行程序都必须有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">package main</code> 和
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">func main()</code>，一个项目可以放很多个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">main</code> 包但构建时只选一个目录。
            C# 的顶级语句相当于把 <code class="bg-teal-100 px-1 rounded text-xs font-mono">package main + func main()</code> 省掉，
            由编译器自动生成入口；但「整个项目只能有一个入口」这条约束，和 Go 每次只构建一个 main 包的思路是一致的。</p>
        </aside>
      </section>

      <!-- 3. 命名空间与 using -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          命名空间与 using 指令
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>命名空间（namespace）</strong>是给类型分组的「姓氏」，避免不同库里的同名类冲突（比如两个库都有
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Utils</code>）。
          <strong>using 指令</strong>则是告诉编译器：「这个文件里写短名字时，请去这些命名空间里找。」
        </p>

        <p class="text-slate-600 mb-3 leading-relaxed">例如 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Console.WriteLine</code>
          的完整名字其实是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Console.WriteLine</code>，
          完整名字也能直接写，只是太啰嗦：</p>
        <div class="mb-4">
          <Code language="csharp" :code="fullNameCode" title="完全限定名写法（可运行）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          新建的控制台项目默认开启了 <strong>ImplicitUsings</strong>（见 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.csproj</code>），
          编译器会自动为你引入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Collections.Generic</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Linq</code>、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Threading.Tasks</code> 等常用命名空间，
          所以 Hello World 里不写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">using System;</code> 也能直接用 Console。
          如果关掉 ImplicitUsings，就需要自己写 using。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">
          实战：把问候逻辑放到单独的命名空间和文件里，再从 Program.cs 用 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 引用进来。
          在项目里新建 <strong>Models/Greeter.cs</strong>（SDK 会自动递归编译所有 .cs 文件）：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="greeterFileCode" title="Models/Greeter.cs" />
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="usingDemoCode" title="Program.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">运行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet run</code>，预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="usingDemoOutput" title="📟 Terminal" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">namespace MyApp.Utils;</code> 是<strong>文件范围命名空间</strong>（C# 10+），等价于传统写法 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">namespace MyApp.Utils { ... }</code>，少一层缩进。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>命名空间惯例使用 <strong>公司/项目.模块</strong> 的点分形式，如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MyApp.Utils</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MyGame.Combat</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">public static class Greeter</code>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public</code> 表示其他命名空间可见；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">static class</code> 表示不能实例化，只能放静态方法。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            命名空间 ≈ ES Module 的「模块作用域 / 包名」，<code class="bg-purple-100 px-1 rounded text-xs font-mono">using MyApp.Utils;</code> ≈
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">import { Greeter } from './utils'</code>。
            区别在于 C# 的 using 只引入<strong>命名空间这个「文件夹」</strong>，具体用哪个类还是要写出来；
            而 ImplicitUsings 就像前端项目里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">unplugin-auto-import</code>，常用 API 自动可用。
            你还可以写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">using static System.Math;</code>，之后直接写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Sqrt(16)</code>。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            C# 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">namespace</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">using</code>
            对应 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">package</code> + <code class="bg-teal-100 px-1 rounded text-xs font-mono">import</code>。
            两个关键差异：① Go 的 import 用<strong>模块路径字符串</strong>（如 <code class="bg-teal-100 px-1 rounded text-xs font-mono">"myapp/internal/service"</code>）指向具体包，
            C# 的 using 只写命名空间名字，不写文件路径；② Go 未使用的 import 会直接<strong>编译报错</strong>，
            C# 未使用的 using 只是 IDE 灰色提示和警告，不会阻止编译。</p>
        </aside>
      </section>

      <!-- 4. Main 方法与 args -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Main 方法与命令行参数 args
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          每个可执行 C# 程序都需要一个入口点——传统写法是名为 <strong>Main</strong> 的静态方法。
          它可以接收一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string[] args</code>
          参数，也就是你在命令行里传给程序的参数。先看顶级语句里怎么用：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="argsDemoCode" title="Program.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行时要记住<strong>两个横杠 <code
            class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">--</code></strong>：它把后面的内容交给你的程序，
          而不是交给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code> 命令本身。</p>
        <div class="mb-4">
          <Code language="bash" :code="argsDemoTerminal" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>Main 方法的合法签名</strong>（入口必须是 static，返回类型只能是 void / int / Task / Task&lt;int&gt;）：</p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">签名</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">static void Main()</td>
                <td class="px-4 py-2 border border-slate-200">最简形式，不接收参数、不返回退出码</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">static int Main()</td>
                <td class="px-4 py-2 border border-slate-200">返回退出码（0 = 成功，非 0 = 失败）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">static void Main(string[] args)</td>
                <td class="px-4 py-2 border border-slate-200">接收命令行参数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">static int Main(string[] args)</td>
                <td class="px-4 py-2 border border-slate-200">参数 + 退出码，后台工具/CLI 最常用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">static async Task Main(string[] args)</td>
                <td class="px-4 py-2 border border-slate-200">异步入口，可在 Main 中 await（后续异步阶段详解）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：忘记写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">--</code> 会拿不到参数</strong><br/>
            直接运行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet run 阿星</code> 时，<code class="bg-amber-100 px-1 rounded text-xs font-mono">阿星</code>
            会被 dotnet CLI 当成自己的选项或项目路径，根本传不到 <code class="bg-amber-100 px-1 rounded text-xs font-mono">args</code> 里。
            正确写法是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet run -- 阿星 7</code>。
            如果运行的是编译好的 dll（<code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet bin/Debug/net10.0/MyApp.dll 阿星</code>），则不需要 <code class="bg-amber-100 px-1 rounded text-xs font-mono">--</code>。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>顶级语句里同样能拿到 <code class="bg-blue-100 px-1 rounded text-xs font-mono">args</code>，
            也能写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">return 1;</code> 返回非零退出码（此时编译器生成的 Main 返回 int）。
            但要注意 <strong>不能有的分支 <code class="bg-blue-100 px-1 rounded text-xs font-mono">return;</code>、有的分支 <code class="bg-blue-100 px-1 rounded text-xs font-mono">return 0;</code></strong>，
            返回类型必须统一。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">args</code> 就是 Node.js 里的
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">process.argv.slice(2)</code>。
            区别在于：Node 的退出码用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">process.exitCode = 1</code> 或
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">process.exit(1)</code> 设置，而 C# 传统写法是让 Main 返回 int，
            顶级语句里则是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">return 1;</code>（或 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Environment.Exit(1)</code>）。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">func main()</code> 既不接收参数，也不能返回值；
            命令行参数要用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">os.Args[1:]</code>，退出码要用
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">os.Exit(1)</code>。
            C# 则把参数直接放进 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Main(string[] args)</code>，还能返回 int 作为退出码。
            写 CLI 工具时两者思路一致：解析参数 → 执行 → 用退出码告诉调用方成败。</p>
        </aside>
      </section>

      <!-- 5. 传统写法 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          传统写法：class Program + Main
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          顶级语句很适合小脚本和入门示例，但你在真实项目和老代码库中一定会大量看到
          <strong>显式的 class + Main</strong> 写法。把上面的逻辑换成传统写法，就是把 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Program.cs</code> 整体替换为：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="classicStyleCode" title="Program.cs（传统写法）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run -- 阿星</code>，预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="classicStyleOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">传统写法的结构从上到下是：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using System;</code>：引入 System 命名空间，让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Console</code> 可直接使用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">namespace HelloClassic;</code>：文件范围命名空间，给这个类安个「姓氏」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class Program</code>：类声明。入口类叫什么名字都行（不一定要叫 Program），关键是里面要有 Main。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">static int Main(string[] args)</code>：<strong>static</strong> 表示不需要 new 对象就能调用；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 返回值就是进程退出码。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">BuildGreeting</code>：同一个类里的静态辅助方法，由 Main 调用。这是最朴素的「函数拆分」。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>两种写法怎么选？</strong></p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">顶级语句</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">class Program + Main</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">代码量</td>
                <td class="px-4 py-2 border border-slate-200">最少，适合小示例/脚本</td>
                <td class="px-4 py-2 border border-slate-200">多写几行样板代码</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">学习价值</td>
                <td class="px-4 py-2 border border-slate-200">先聚焦语法主线</td>
                <td class="px-4 py-2 border border-slate-200">一眼看清 C# 的类/命名空间/入口结构</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">真实项目</td>
                <td class="px-4 py-2 border border-slate-200">迷你工具、单文件演示</td>
                <td class="px-4 py-2 border border-slate-200">老项目、需要显式组织方法/字段时更常见</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">async 支持</td>
                <td class="px-4 py-2 border border-slate-200">直接写 await</td>
                <td class="px-4 py-2 border border-slate-200">写 async Task Main</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两款入口不能同时存在</strong><br/>
            如果你在保留了顶层语句的 Program.cs 里又加了一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">class Program { static void Main() }</code>，
            编译器会自动选择顶级语句作为入口，并对你的显式 Main 发出警告
            <strong>CS7022（The entry point of the program is global code; ignoring 'Program.Main()' entry point）</strong>——
            也就是说你的传统 Main 会被<strong>默默忽略</strong>，这比报错更难排查。
            改用传统写法时，记得把顶层语句删干净；同样，一个项目里也只能有一个类带 Main，否则报 CS0017。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>学习阶段的小例子用顶级语句，篇幅短、重点突出；
            一旦开始写包含多个方法的完整程序，就采用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">class Program</code> 传统写法，
            并给每个类/文件分配清晰的命名空间。一个文件只负责一件事，Main 尽量只做「解析参数 + 调用业务方法」。</p>
        </aside>
      </section>

      <!-- 6. 控制台输出与注释 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          控制台输出与注释
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          控制台是学习阶段最直接的反馈渠道。C# 提供两个核心方法：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Console.WriteLine</code>（输出并换行）和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Console.Write</code>（输出不换行）。
          再配合<strong>插值字符串</strong>与<strong>格式说明符</strong>，足以应付绝大部分调试输出：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="consoleOutputCode" title="Program.cs（输出与注释演示）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="consoleOutputResult" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          常用格式说明符一览：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{price:F2}</code> 保留两位小数、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{price:C}</code> 按当前文化输出货币、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{DateTime.Now:yyyy-MM-dd HH:mm:ss}</code> 自定义日期格式、
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{value,10}</code> 右对齐占 10 列。
        </p>

        <p class="text-slate-600 mb-3 leading-relaxed">C# 有三种注释：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>单行注释</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">// ...</code>：从 // 到行尾，最常用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>多行注释</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/* ... */</code>：可跨行，注意不能嵌套使用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>XML 文档注释</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/// &lt;summary&gt;...&lt;/summary&gt;</code>：写在类/方法上方，IDE 悬浮提示和自动生成文档会读取它（见上一节传统写法里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BuildGreeting</code>）。</span>
          </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>调试时临时打印可用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Console.WriteLine</code>，
            但正式项目更推荐 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Debug.WriteLine</code>（仅 Debug 构建输出）或日志库，
            避免上线后满屏调试信息。另外 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Console.WriteLine()</code>（无参数）可输出一个空行。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Console.WriteLine("Hi")</code> 就是前端里的
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">console.log("Hi")</code>；
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Console.Write</code> 则像
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">process.stdout.write</code>，不追加换行。
            插值字符串 <code class="bg-purple-100 px-1 rounded text-xs font-mono">$"价格: {price:F2}"</code> 相当于模板字符串
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">&#96;价格: &#36;{price.toFixed(2)}&#96;</code>（模板字符串的反引号在 C# 里换成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">$"..."</code>）。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Console.WriteLine</code> ≈
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">fmt.Println</code>（自动换行、自动加空格）；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Console.Write</code> ≈
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">fmt.Print</code>；
            插值字符串 ≈ <code class="bg-teal-100 px-1 rounded text-xs font-mono">fmt.Sprintf("价格: %.2f", price)</code>。
            写后端服务时，用户请求日志一般不该用 Console，而应交给 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ILogger</code>（对应 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">log/slog</code>）。</p>
        </aside>
      </section>

      <!-- 7. 编译运行流程 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          编译运行流程：从 .cs 到可执行程序
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          很多人以为 C# 像 Go 一样直接编译成机器码，其实它走的是<strong>两段式</strong>：先编译成中间语言 IL，
          运行时再由 JIT 编译成机器码。理解这条链路，你就能看懂 <code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bin/</code> 里的文件是什么、
          为什么需要 .NET Runtime：
        </p>

        <div class="mb-4">
          <Code language="text" :code="compileFlowDiagram" title="🔍 编译运行链路" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed"><strong>一步步拆解：</strong></p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <div class="text-slate-600"><strong>读取 csproj + 还原 NuGet 包：</strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet build</code> 先由 MSBuild 解析项目文件，确定目标框架和依赖，还原 NuGet 包（结果缓存在 obj/）。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <div class="text-slate-600"><strong>Roslyn 编译：</strong>把项目里所有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.cs</code> 编译成 <strong>IL（中间语言）+ 元数据</strong>，输出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloApp.dll</code>。此时还没变成特定 CPU 的机器码。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <div class="text-slate-600"><strong>生成运行配置与启动器：</strong>生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloApp.runtimeconfig.json</code>（需要哪个 Runtime）和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HelloApp.exe</code>（Windows apphost，负责拉起对应版本的 Runtime）。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <div class="text-slate-600"><strong>CLR 加载程序集：</strong>运行时找到入口点 Main，加载 DLL 和依赖程序集。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <div class="text-slate-600"><strong>JIT 即时编译：</strong>CLR 的 JIT 编译器在方法<strong>第一次被调用时</strong>把 IL 翻译成当前 CPU 架构的机器码并缓存。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span>
            <div class="text-slate-600"><strong>执行并退出：</strong>程序运行，Console 输出写入终端；Main 返回的 int 成为进程退出码。GC（垃圾回收器）在后台自动回收对象内存。</div>
          </li>
        </ol>

        <div class="mb-4">
          <Code language="bash" :code="buildRunTerminal" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：改了代码但运行结果没变？</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet run --no-build</code> 会直接运行上次编译好的产物，<strong>不会重新编译</strong>。
            改完源码忘了 build 就会看到旧结果；开发时要么不用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">--no-build</code>，
            要么用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet watch run</code> 自动重编译 + 重跑。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这条链路非常像 TypeScript + Node/V8：<code class="bg-purple-100 px-1 rounded text-xs font-mono">tsc</code> 把 TS 编译成 JS（类似 Roslyn 把 C# 编译成 IL），
            然后 V8 在运行时把 JS 热点代码 JIT 编译成机器码（类似 CLR 的 JIT）。所以 <code class="bg-purple-100 px-1 rounded text-xs font-mono">.dll</code>
            并不等于 <code class="bg-purple-100 px-1 rounded text-xs font-mono">.exe</code>，它更像「编译后的 JS 字节码 + 类型元数据」，
            需要运行时宿主（CLR）来执行。发布时 <code class="bg-purple-100 px-1 rounded text-xs font-mono">dotnet publish</code> 则类似
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">vite build</code> 产出最终部署包。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go build</code> 是<strong>AOT（提前编译）</strong>，
            直接产出单文件原生二进制，扔到 Linux 服务器就能跑，不装 Go 也能运行。
            C# 默认是<strong>IL + JIT</strong>：产物 <code class="bg-teal-100 px-1 rounded text-xs font-mono">App.dll</code>
            必须在有对应 .NET Runtime 的机器上跑（部署用 Docker 基础镜像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">mcr.microsoft.com/dotnet/aspnet</code>）。
            想要 Go 那样的单文件二进制，.NET 也提供了 <strong>NativeAOT</strong>（<code class="bg-teal-100 px-1 rounded text-xs font-mono">dotnet publish -p:PublishAot=true</code>），
            不过日常开发和绝大多数 Web 服务用默认 JIT 模式即可。</p>
        </aside>
      </section>

      <!-- 8. csproj 与 bin/obj -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          csproj 与 bin / obj 目录
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          一个完整的控制台项目（含多文件）在构建之后长这样。请分清哪些是<strong>你要维护的</strong>、哪些是<strong>工具生成的</strong>：
        </p>

        <div class="mb-4">
          <Code language="text" :code="fullProjectTree" title="📁 构建后的项目目录" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">文件 / 目录</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">HelloApp.csproj</td>
                <td class="px-4 py-2 border border-slate-200">手工维护</td>
                <td class="px-4 py-2 border border-slate-200">项目清单：目标框架、依赖、编译选项</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">Program.cs / Models/</td>
                <td class="px-4 py-2 border border-slate-200">手工维护</td>
                <td class="px-4 py-2 border border-slate-200">业务源码</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">bin/Debug/net10.0/</td>
                <td class="px-4 py-2 border border-slate-200">build 生成</td>
                <td class="px-4 py-2 border border-slate-200">最终可执行产物（dll、apphost、deps.json、runtimeconfig.json）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">obj/</td>
                <td class="px-4 py-2 border border-slate-200">restore / build 生成</td>
                <td class="px-4 py-2 border border-slate-200">中间文件：NuGet 还原结果、自动生成的 AssemblyInfo、编译缓存</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          <strong>Debug 与 Release：</strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet build</code>
          默认是 Debug 配置（带完整调试符号、不做激进优化）；发布用
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dotnet build -c Release</code>，
          产物在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bin/Release/net10.0/</code>：
        </p>
        <div class="mb-4">
          <Code language="bash" :code="cleanAndReleaseTerminal" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：bin/ 和 obj/ 绝对不要提交到 Git</strong><br/>
            它们是机器相关、每次构建都会重写的临时目录，提交后不仅仓库膨胀，还会让队友拉到别人机器上的旧产物导致诡异问题。
            在项目根目录运行 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dotnet new gitignore</code>
            会生成官方标准 .gitignore，已经包含 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bin/</code> 和
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">obj/</code>。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>遇到莫名其妙的编译错误（比如改了包版本却不生效、找不到生成的类型），
            先执行 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet clean</code> 再删掉 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">bin/</code> 和
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">obj/</code>，然后重新 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">dotnet build</code>。
            这两个目录随时可以安全删除，它们会在下次构建时自动重建。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet build -c Release</code>
            只是编译优化后的产物，部署到另一台机器更适合 <code class="bg-blue-100 px-1 rounded text-xs font-mono">dotnet publish -c Release</code>，
            它会把运行所需的依赖整理到 <code class="bg-blue-100 px-1 rounded text-xs font-mono">publish/</code> 目录。这一点在阶段 7 工程化部署时会详细展开。</p>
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">报错 / 现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决办法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">CS8802：Only one compilation unit can have top-level statements</td>
                <td class="px-4 py-2 border border-slate-200">两个 .cs 文件都写了顶层语句</td>
                <td class="px-4 py-2 border border-slate-200">只保留一个入口文件；其他文件改成传统 class 写法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">CS8803：Top-level statements must precede namespace and type declarations</td>
                <td class="px-4 py-2 border border-slate-200">把 class/namespace 写在了顶层语句前面</td>
                <td class="px-4 py-2 border border-slate-200">using 放最前，类型声明放顶层语句之后</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">CS7022：The entry point ... ignoring 'Program.Main()' entry point</td>
                <td class="px-4 py-2 border border-slate-200">顶层语句与显式 Main 同时存在，显式 Main 被忽略</td>
                <td class="px-4 py-2 border border-slate-200">删掉其中一种入口写法，保留一种即可</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">CS0017：Program has more than one entry point defined</td>
                <td class="px-4 py-2 border border-slate-200">两个类都定义了显式 Main</td>
                <td class="px-4 py-2 border border-slate-200">只保留一个入口类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">CS5001：Program does not contain a static 'Main' method</td>
                <td class="px-4 py-2 border border-slate-200">OutputType=Exe 但既无顶层语句也无 Main</td>
                <td class="px-4 py-2 border border-slate-200">补上入口，或把 OutputType 改为 Library</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">CS0103：当前上下文中不存在名称 'Console'</td>
                <td class="px-4 py-2 border border-slate-200">关闭了 ImplicitUsings 又没有 using System;</td>
                <td class="px-4 py-2 border border-slate-200">文件顶部加 using System; 或在 csproj 开启 ImplicitUsings</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">args 永远是空数组</td>
                <td class="px-4 py-2 border border-slate-200">dotnet run 后没加 --，参数被 CLI 吞掉</td>
                <td class="px-4 py-2 border border-slate-200">使用 dotnet run -- 参数1 参数2</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Main 必须大写且是 static</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">static void main()</code>（小写）或漏掉 <code class="bg-amber-100 px-1 rounded text-xs font-mono">static</code>
            都会报 CS5001，编译器找不到入口。另外 Main 方法所在类不需要 <code class="bg-amber-100 px-1 rounded text-xs font-mono">public</code>，也不要求类名必须叫 Program。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>看到 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CSxxxx</code> 编号先别慌，
            把编号和英文原文贴进搜索引擎，90% 能直接命中官方文档。养成看<strong>行号与报错列</strong>的习惯：
            C# 的编译器错误定位通常比运行时异常还精准。</p>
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
            <span><strong>Hello World 只需一行</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Console.WriteLine("...");</code>，分号不能省，大小写敏感。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>顶级语句</strong>是编译器糖：自动生成 Program 类与 Main；整个项目只能有一个文件用，且不要与显式 Main 共存（CS8802 / CS7022 / CS0017）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>namespace 分组、using 引入</strong>；ImplicitUsings 自动引入常用命名空间；类型声明要放在顶级语句之后（CS8803）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>args 是命令行参数数组</strong>，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run -- 参数</code> 的两个横杠不可漏；传统 Main 可返回 int 作为退出码。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>class Program + static Main</strong> 是传统写法；小示例用顶级语句，完整程序用传统结构。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>三种注释</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">//</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/* */</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">///</code>；输出用 WriteLine / Write + 插值字符串与格式说明符。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>编译链路</strong>：C# →（Roslyn）→ IL + 元数据 .dll →（CLR JIT）→ 机器码运行；部署时需要对应 Runtime 或使用 NativeAOT。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>csproj 是项目核心配置</strong>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">bin/</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">obj/</code> 为自动生成目录，不入库，可随时删除重建。</span>
          </li>
        </ul>

        <p class="text-slate-600 leading-relaxed">
          现在你已经能独立创建、读懂并运行一个 C# 项目了。下一节开始正式进入语言核心：
          <strong>变量、常量与数据类型</strong>——我们会看到 C# 的强类型系统如何工作、<code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">var</code> 与显式类型的取舍，
          以及 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">const</code>、<code
            class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">readonly</code>、整数溢出与浮点精度这些绕不开的基础。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'csharp-1-1-env-tools'" text="← 上一节：环境搭建与工具链" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-1-3-variables-types'" text="下一节：变量、常量与数据类型 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "Hello World" },
  { id: "sec-2", name: "顶级语句" },
  { id: "sec-3", name: "命名空间与 using" },
  { id: "sec-4", name: "Main 方法与 args" },
  { id: "sec-5", name: "传统 class 写法" },
  { id: "sec-6", name: "控制台输出与注释" },
  { id: "sec-7", name: "编译运行流程" },
  { id: "sec-8", name: "csproj 与 bin/obj" },
  { id: "sec-9", name: "常见错误排查" },
  { id: "sec-10", name: "小结" },
]

// Hello World
const helloWorldCode = `Console.WriteLine("你好，C#！");
Console.WriteLine("这是我写的第一个 C# 程序。");`

const helloWorldOutput = `$ dotnet run
你好，C#！
这是我写的第一个 C# 程序。`

// 编译器视角
const compilerViewCode = `// 你写的 Program.cs（顶级语句）
// Console.WriteLine("Hello, World!");

// 编译器在幕后生成的等价结构（简化示意，名字实际为 Program 的合成类）
partial class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello, World!");
    }
}`

// 完全限定名
const fullNameCode = `System.Console.WriteLine("不用 using 也能写，只是比较长。");`

// 自定义命名空间文件
const greeterFileCode = `namespace MyApp.Utils;

// public：其他命名空间可以访问
// static class：不能 new，只能放静态成员
public static class Greeter
{
    public static string MakeGreeting(string name) => $"你好，{name}！";
}`

// using 示例
const usingDemoCode = `using MyApp.Utils;

Console.WriteLine(Greeter.MakeGreeting("阿星"));
Console.WriteLine(Greeter.MakeGreeting("Ruby"));`

const usingDemoOutput = `你好，阿星！
你好，Ruby！`

// args 示例
const argsDemoCode = `if (args.Length == 0)
{
    Console.WriteLine("用法: dotnet run -- <名字> [等级]");
    return;
}

string name = args[0];
int level = 1;

// 第二个参数可选：能解析成整数就采用，否则保持默认等级
if (args.Length >= 2 && int.TryParse(args[1], out int parsed))
{
    level = parsed;
}

Console.WriteLine($"欢迎你，{name}！");
Console.WriteLine($"当前等级: {level}");
Console.WriteLine($"共收到 {args.Length} 个参数");

for (int i = 0; i < args.Length; i++)
{
    Console.WriteLine($"  args[{i}] = {args[i]}");
}`

const argsDemoTerminal = `$ dotnet run -- 阿星 7
欢迎你，阿星！
当前等级: 7
共收到 2 个参数
  args[0] = 阿星
  args[1] = 7

$ dotnet run
用法: dotnet run -- <名字> [等级]`

// 传统写法
const classicStyleCode = `using System;

namespace HelloClassic;

class Program
{
    // 程序入口：方法名 Main 必须大写，且必须是 static
    static int Main(string[] args)
    {
        string user = args.Length > 0 ? args[0] : "C# 学习者";
        string greeting = BuildGreeting(user);
        Console.WriteLine(greeting);

        // 返回 0 表示正常结束，非 0 可表示出错
        return 0;
    }

    /// <summary>生成一句问候语（XML 文档注释，IDE 悬浮提示会显示）。</summary>
    static string BuildGreeting(string name)
    {
        Console.WriteLine("[调试] 正在生成问候语...");
        return $"你好，{name}！欢迎来到 C# 的世界。";
    }
}`

const classicStyleOutput = `$ dotnet run -- 阿星
[调试] 正在生成问候语...
你好，阿星！欢迎来到 C# 的世界。`

// 控制台输出与注释
const consoleOutputCode = `// 单行注释：WriteLine 输出后自动换行
Console.Write("加载中");
Console.Write("...");
Console.WriteLine("完成！");

// 插值字符串 + 格式说明符：F2 表示保留两位小数
double price = 39.5;
Console.WriteLine($"价格: {price:F2} 元");

// 转义字符：\\n 表示换行
Console.WriteLine("第一行\\n第二行");

// 逐字字符串 @：反斜杠不转义，写 Windows 路径很方便
string path = @"C:\\Users\\dev\\notes.txt";
Console.WriteLine(path);

/*
  多行注释：
  可以跨行，常用于临时禁用一段代码
*/
int answer = 42;
Console.WriteLine("答案是 " + answer);

Console.WriteLine(); // 不带参数：输出一个空行
Console.WriteLine("结束");`

const consoleOutputResult = `加载中...完成！
价格: 39.50 元
第一行
第二行
C:\\Users\\dev\\notes.txt
答案是 42

结束`

// 编译流程示意
const compileFlowDiagram = `┌─────────────┐   Roslyn    ┌──────────────────────────┐   CLR / JIT   ┌──────────┐
│ Program.cs  │ ──────────▶ │ HelloApp.dll (IL + 元数据) │ ────────────▶ │ 机器码执行 │
└─────────────┘   编译       └──────────────────────────┘   按需即时编译   └──────────┘
       ▲                                  │                                       │
       │                                  ▼                                       ▼
  csproj + NuGet               .runtimeconfig.json                        Console 输出 / 退出码
       │                        .exe (apphost) 负责拉起 Runtime
       ▼
  obj/ 还原结果`

// 构建运行终端
const buildRunTerminal = `$ dotnet build
MSBuild version 17.14.0 for .NET
  Determining projects to restore...
  All projects are up-to-date for restore.
  HelloApp -> C:\\dev\\HelloApp\\bin\\Debug\\net10.0\\HelloApp.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

$ dotnet run --no-build -- 阿星
[调试] 正在生成问候语...
你好，阿星！欢迎来到 C# 的世界。`

// 完整项目目录
const fullProjectTree = `HelloApp/
├── HelloApp.csproj            ← 手工维护
├── Program.cs                 ← 手工维护（入口）
├── Models/
│   └── Greeter.cs             ← 手工维护（业务代码）
├── bin/                       ← 自动生成：最终产物
│   └── Debug/
│       └── net10.0/
│           ├── HelloApp.dll               (IL + 元数据)
│           ├── HelloApp.exe               (Windows apphost)
│           ├── HelloApp.deps.json         (依赖清单)
│           └── HelloApp.runtimeconfig.json(运行时配置)
└── obj/                       ← 自动生成：中间文件
    ├── Debug/
    │   └── net10.0/
    │       ├── HelloApp.AssemblyInfo.cs   (自动生成)
    │       └── HelloApp.csproj.nuget.g.props
    ├── project.assets.json                (NuGet 还原结果)
    └── project.nuget.cache`

// clean & release 终端
const cleanAndReleaseTerminal = `# 清理构建产物（删除 bin/ 与 obj/ 中的编译结果）
$ dotnet clean

# 以 Release 配置构建（优化 + 无调试开销）
$ dotnet build -c Release
  HelloApp -> C:\\dev\\HelloApp\\bin\\Release\\net10.0\\HelloApp.dll

# 开发时自动重编译并重新运行
$ dotnet watch run`
</script>

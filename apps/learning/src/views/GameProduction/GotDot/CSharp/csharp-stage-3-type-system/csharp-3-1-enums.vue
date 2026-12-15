<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🎯 枚举与位标志</h1>
          <p class="text-sm text-slate-500 mt-1">enum 定义与底层类型 · Enum.Parse / TryParse · GetValues / GetNames · [Flags] 位运算 · switch 模式匹配 · 权限与状态机实战</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段3 · 第1节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要枚举 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要枚举：告别魔法数字
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          没有枚举时，表示「订单状态」这种有限集合只有两种土办法：<strong>魔法数字</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0 / 1 / 2</code>）或 <strong>const 常量</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">const int Paid = 1</code>）。两者都能跑，但都只是「给 int 起别名」——编译器不关心这个 int 是不是合法值，函数签名也看不出该传什么。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">const 常量 / 魔数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">enum 枚举</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">类型安全</td>
                <td class="px-4 py-2 border border-slate-200">任何 int 都能传进来，编译器不拦</td>
                <td class="px-4 py-2 border border-slate-200">签名限定为枚举类型，IDE 自动补全成员</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200">可读性 / 自文档</td>
                <td class="px-4 py-2 border border-slate-200">看到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">status = 2</code> 得回去查定义</td>
                <td class="px-4 py-2 border border-slate-200">看到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderStatus.Shipped</code> 一眼明白</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">遍历全部取值</td>
                <td class="px-4 py-2 border border-slate-200">手动维护一个数组，容易漏改</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.GetValues</code> 自动枚举</td>
              </tr>
              <tr class="bg-slate-50">
                <td class="px-4 py-2 border border-slate-200">字符串 / 数字互转</td>
                <td class="px-4 py-2 border border-slate-200">手写 if-else 或字典，重复劳动</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parse</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code> 开箱即用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">组合多个标志</td>
                <td class="px-4 py-2 border border-slate-200">靠注释约定 1、2、4、8，易出错</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Flags]</code> + 位运算，一等公民</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>枚举（enumeration）</strong>是一种自定义<strong>值类型</strong>，它的每个成员都对应一个固定整数常量，但对外只暴露「名字」。它在编译期提供类型检查、在 IDE 里提供补全、在运行时还能转成名字输出——这就是为什么 .NET 基础库到处是枚举：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DayOfWeek</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConsoleColor</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileMode</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HttpStatusCode</code>。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          枚举就像<strong>交通信号灯的三种灯色</strong>：规定好只有红、黄、绿三档，司机只需要认颜色，不需要背「灯 1 是红、灯 2 是黄」。如果有人硬把灯泡硬塞成「灯 99」，那就是绕过规则的非法状态——对应枚举里危险的强制类型转换。<br/>
          <code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">[Flags]</code> 则像<strong>一张通行证的勾选项</strong>：可读、可写、可删除、可分享各占一个格子，一张证可以同时勾好几个；<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">|</code> 是打勾，<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">&amp; ~</code> 是擦除。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          TypeScript 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">enum OrderStatus { Pending, Paid }</code> 编译后也是一个对象映射；它的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">const enum</code> 甚至会被内联成数字。区别在于：TS 的 enum 本质是对象，值可以是字符串或混合类型；C# 的 enum 是<strong>值类型</strong>（栈上的整数），底层必须是整数类型，且没有「字符串枚举」——想要字符串枚举往往用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">static readonly</code> 常量类或特性来模拟。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的惯用法是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">type OrderStatus int</code> + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">const ( Pending OrderStatus = iota; Paid; ... )</code>，再手写 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">String()</code> 方法（常配合 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">go:generate stringer</code>）。C# 的 enum 把这套能力内置了：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">OrderStatus.Paid.ToString()</code> 直接得到 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">"Paid"</code>，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Enum.Parse</code> 反向解析。Go 里表示状态更常配合 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">switch</code> 做穷尽检查，C# 里可以用 <strong>switch 表达式</strong> + 编译器警告达到同样效果。
          </p>
        </aside>
      </section>

      <!-- 2. 定义枚举与底层类型 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          定义枚举、底层类型与枚举值
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          语法：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">enum 名称 : 底层类型 { 成员1, 成员2 = 值, ... }</code>。<strong>底层类型可省略，默认是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code></strong>，也可以显式写成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">byte</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">sbyte</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">short</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ushort</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">uint</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">long</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ulong</code>。成员的值可以自动递增，也可以手动指定、跳号、重复、为负。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="basicEnumCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="basicEnumOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>编译器把每个枚举成员编译成该枚举类型的<strong>静态常量字段</strong>，值就是底层整数（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Paid</code> 在运行期就是 1）。</li>
          <li>变量 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderStatus status</code> 在栈上只占 4 字节（若底层是 byte 则 1 字节），<strong>没有对象分配</strong>。</li>
          <li>赋值 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderStatus.Paid</code> 等价于把整数 1 写进变量，但编译器记住它「属于 OrderStatus」。</li>
          <li>插值字符串或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code> 输出时，运行时查枚举元数据把数字翻译回名字；显式强转 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(int)status</code> 才能拿到原始整数。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">switch</code> 表达式按枚举成员分支匹配，最后用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_</code> 兜底防止「强转出来的野值」漏网。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>枚举变量的默认值是 <strong>0</strong>——哪怕没有任何成员等于 0，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">default(OrderStatus)</code> 也会得到 0，此时 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">ToString()</code> 直接输出数字 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">"0"</code>！所以工程上习惯给第一个成员显式赋 0（且语义上是「未知 / 无 / 未设置」），如 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">None = 0</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Unknown = 0</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>两个枚举成员可以拥有<strong>相同的值</strong>（别名），但 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ToString()</code> 只会返回先声明的那个名字，容易造成困惑。真需要「多名称一值」时，通常用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">[Flags]</code> 组合成员（见第 4 节）。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>底层类型与值要和外部世界的约定对齐：<strong>数据库 / HTTP 协议 / 前后端 JSON</strong> 里已规定状态码时，显式给枚举赋值（如 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Paid = 1</code>、HTTP 用 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">Ok = 200</code>）；内部纯逻辑枚举不关心数字时，让编译器自动递增即可，<strong>不要依赖成员声明顺序做持久化</strong>。</p>
        </aside>
      </section>

      <!-- 3. 枚举与字符串互转 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          枚举与字符串互转：Parse / TryParse / GetValues / GetNames
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前后端交互、读配置文件、解析命令行参数时，拿到的往往是字符串（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"Admin"</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"2"</code>）。C# 在 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Enum</code> 上提供了一整套工具方法：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.Parse&lt;T&gt;(string)</code>：解析成功返回枚举值，失败<strong>抛异常</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.TryParse&lt;T&gt;(string, out T)</code>：解析失败返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">false</code> 不抛异常；有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ignoreCase</code> 重载。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.GetValues&lt;T&gt;()</code>：返回所有成员值（按底层数值升序），常用来渲染下拉选项 / 做校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.GetNames&lt;T&gt;()</code>：返回所有成员名；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.IsDefined(value)</code>：判断一个值是否是已声明的成员。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="parseEnumCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="parseEnumOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Enum.TryParse</code> 对<strong>数字字符串</strong>极其宽松：<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Enum.TryParse&lt;Role&gt;("99", out var r)</code> 会返回 <strong>true</strong> 并得到 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">(Role)99</code>——一个根本不存在的成员！解析不可信的外部输入时，必须再加一道 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Enum.IsDefined(...)</code> 校验，或者先用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">int.TryParse</code> 排除数字。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Enum.GetValues&lt;Role&gt;()</code> ≈ TS 里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Object.values(Role)</code>（但 C# 只返回数字值，名字要另取 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetNames</code>，且不会像 TS 数字枚举那样同时混进反向映射）；<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Enum.Parse</code> ≈ 手写校验函数 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Object.values(Role).includes(input)</code>。<br/>
          你在 Vue 里给 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">&lt;select&gt;</code> 生成选项时通常要「值 + 中文标签」两份数据——C# 里可以遍历 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">GetValues</code>，再配一个 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">switch</code> 表达式把成员映射成中文描述。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 标准库 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">net/http</code> 里的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">http.StatusOK</code> 就是未命名整型常量，缺少统一解析 API；在 Go 后端里接收前端传来的状态字符串时，通常要写一个 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">map[string]Status</code> 或 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">switch</code> 做白名单。C# 用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">Enum.TryParse + Enum.IsDefined</code> 就能完成同样的「白名单式解析」，还能用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">GetValues</code> 给前端下发合法枚举列表，避免前后端各维护一份。
          </p>
        </aside>
      </section>

      <!-- 4. [Flags] 位标志 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          [Flags] 位标志与位运算
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当一个变量需要<strong>同时携带多个开关</strong>时（例如权限：可读 + 可写；文件属性：只读 + 隐藏），用普通枚举只能选一个值。此时给枚举贴上 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Flags]</code> 特性，并约定每个独立标志占<strong>一个二进制位</strong>（1、2、4、8…，通常写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1 &lt;&lt; n</code> 更直观），就得到一个位掩码（bitmask）类型。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">按位或（加）</td><td class="px-4 py-2 border border-slate-200 font-mono">a | b</td><td class="px-4 py-2 border border-slate-200">只要任一方有该位，结果就有该位——用于<strong>组合 / 添加</strong>标志</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200">按位与（查 / 交）</td><td class="px-4 py-2 border border-slate-200 font-mono">a &amp; b</td><td class="px-4 py-2 border border-slate-200">只有双方都有该位才保留——用于<strong>判断是否包含</strong>某个标志</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">按位异或（切换）</td><td class="px-4 py-2 border border-slate-200 font-mono">a ^ b</td><td class="px-4 py-2 border border-slate-200">相同为 0、不同为 1——用于<strong>翻转（有则删，无则加）</strong>某个标志</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200">按位取反（补集）</td><td class="px-4 py-2 border border-slate-200 font-mono">~b</td><td class="px-4 py-2 border border-slate-200">所有位翻转——常与 &amp; 组合成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a &amp;= ~b</code> 来<strong>移除</strong>标志</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4">
          <Code language="csharp" :code="flagsCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="flagsOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">组合标志的二进制本质</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>每个独立权限只占一位：Read = <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">00000001</code>，Write = <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">00000010</code>，Delete = <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">00000100</code>，Share = <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">00001000</code>。</li>
          <li>用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">|</code> 叠加：Read | Write = <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">00000011</code> = 3，一个整数就装下多个开关。</li>
          <li>判断包含：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(editor &amp; Write) != 0</code> 只检查 Write 那一位是不是 1；要判断「同时拥有多个」则写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(editor &amp; need) == need</code>。</li>
          <li>带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Flags]</code> 时，运行时的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code> 会把组合值拆回名字并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">", "</code> 连接；没贴这个特性则会直接输出数字「3」。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>组合标志<strong>不要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">+</code> 而要用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">|</code></strong>：如果某位已经存在，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">Read + Read = 2 = Write</code>，会悄悄「进位」成另一个权限！另外判断单个标志别用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">editor == Permission.Read</code>——当 editor 同时有 Read 和 Write 时结果是 false，必须用 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">HasFlag</code> 或 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">&amp;</code>。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>位标志枚举<strong>务必定义 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">None = 0</code></strong> 作为「没有任何标志」的默认值（也是枚举默认值 0 的合法语义）；组合成员（如 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">Admin = Read | Write | Delete</code>）方便使用，但遍历 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">GetValues</code> 时会连组合值一起列出，渲染「权限勾选项」时要过滤掉组合成员。</p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 后端里的文件权限 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.FileMode</code>（<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">0644</code>、<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">os.ModeDir</code>）就是典型的位标志：用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">mode &amp; os.ModeDir != 0</code> 判断。C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">[Flags] enum</code> 就是把这套位运算包上类型与名字：开关日志 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">flag.Parse</code> 式的布尔参数组合、RBAC 权限位、gRPC/HTTP 的字段掩码（field mask），在 Go 里常用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">uint32</code> 位掩码，在 C# 里直接用 Flags 枚举，可读性更高。</p>
        </aside>
      </section>

      <!-- 5. 实战 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战：RBAC 权限校验 + 订单状态机
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前两节拼起来做两个真实后端场景：<strong>① 权限系统</strong>——一个用户对应一组权限位，接口层用「所需权限」做一次位运算判断；<strong>② 订单状态机</strong>——用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">switch</code> 表达式把「当前状态 + 动作」映射到下一状态，非法流转直接抛业务异常。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="practiceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="practiceOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          RBAC 权限位就像<strong>公司门禁卡</strong>：一张卡上可开「大厅、办公区、机房、财务室」四扇门（各占一位）。HR 给新员工发「大厅 + 办公区」卡（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs">View | Create</code>），保安系统验证「去机房」时只需看机房门那一位是不是开着。<br/>
          订单状态机像<strong>快递流程</strong>：「未支付」只能「支付」，「已支付」才能「发货」；已经发出去的包裹不能直接取消——强行操作会被流程打回，而不是默默改状态。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>权限判断一律封装成 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">bool Can(userId, required)</code> 这类单一入口，<strong>不要在业务代码里散落原始的 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">&amp;</code> 运算</strong>；要求「拥有全部所需权限」时统一写成 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">(owned &amp; required) == required</code>（或 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">HasFlag</code>，注意组合值时 HasFlag 表示「包含这些全部」）。状态流转则集中在 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs font-mono">switch</code> 表达式里，新增状态时编译器/测试更容易发现遗漏。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          前端权限控制常把角色映射成按钮显隐：<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">v-if="perms.includes('order:delete')"</code>。C# 用位掩码把字符串比较换成了<strong>一次整数按位与</strong>，O(1) 且没有字符串拼接错误；Vue 路由守卫里按状态判断页面可进性，对应这里的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Next(state, action)</code> 状态机——只不过后端负责任把关，前端只是体验优化。
          </p>
        </aside>
      </section>

      <!-- 6. 常见错误 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          常见错误与避坑
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些坑几乎每个 C# 新手都会踩一遍。记住核心事实：<strong>枚举在运行时只是一个整数</strong>，编译器能帮你拦住一部分错误，但强转、解析、序列化这三条路都能制造「合法类型 + 非法值」。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="errorCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="errorOutput" title="📟 Terminal" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>强转任意整数</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">(OrderStatus)99</code> 完全合法，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code> 会输出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"99"</code>；来自数据库/外部接口的值先用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Enum.IsDefined</code> 过一遍。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>switch 缺 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_</code> 兜底</strong>：一旦出现非法值，switch 表达式会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SwitchExpressionException</code>；显式写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_ =&gt; ...</code> 给出可读的错误信息或安全默认值。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>JSON 序列化默认是数字</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Text.Json</code> 默认把枚举写成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1</code>，改成员顺序就会破坏旧数据；对外 API 建议注册 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">JsonStringEnumConverter</code> 输出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">"Paid"</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Flags 成员没按 2 的幂分配</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Read = 1, Write = 2, Delete = 3</code> 是错的——Delete 同时占用了 Read 和 Write 两位，权限判断会互相串台。每个独立标志必须是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1 &lt;&lt; n</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘了 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Flags]</code> 特性</strong>：位运算本身照样能算，但 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code>、日志输出、API 返回都会变成冰冷的数字 3，排查问题很痛苦。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>给枚举成员改名或重排顺序前，先确认有没有<strong>以数字形式持久化</strong>的地方（数据库字段、缓存、前端硬编码的 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">status === 2</code>）。更稳的做法是：持久化和 JSON 一律用<strong>名字</strong>（配 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">JsonStringEnumConverter</code>），并给每个成员显式赋值。</p>
        </aside>
      </section>

      <!-- 7. 最佳实践 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          最佳实践清单
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命名用单数</strong>：类型名 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderStatus</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Permission</code>（Flags 枚举常见复数或单数皆可）；成员用 PascalCase，描述「具体取值」而非序数。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>0 值要有意义</strong>：普通枚举把 0 留给 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Unknown</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">None</code>，方便发现「忘了赋值」；Flags 枚举固定 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">None = 0</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>解析外部输入</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse + IsDefined</code> 封装成一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParseXxx(string)</code> 工具方法，校验失败抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code> 或返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bool</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对外展示文案不写进枚举名</strong>：枚举成员保持英文标识，中文标签用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">switch</code> 表达式或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Description]</code> 特性单独映射，改文案不动契约。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>位标志只装布尔开关</strong>：不要把「状态（互斥）」和「标志（可叠加）」混进同一个枚举；订单状态是单选，权限是叠加，应拆成两个类型。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果想表达「可以没有枚举值」（比如用户还没选支付方式），不要在枚举里硬塞一个 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">NotSet</code> 到处判空——直接把变量声明成 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">OrderStatus?</code>（可空枚举）更贴合语义，下一节 <Link :route="'csharp-3-2-nullable'" text="可空类型与 null 安全" animation="none" size="small" class="p-0! text-blue-600! font-normal! bg-transparent! border-none! hover:text-cyan-600! inline!" /> 会详细讲。</p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">switch</code> 表达式成为枚举的「总览表」：只要在代码里看到枚举型变量的分支，优先写 <code class="bg-emerald-100 text-emerald-700 px-1 py-0.5 rounded text-xs">x switch { A =&gt; ..., B =&gt; ..., _ =&gt; ... }</code>，它既是逻辑又是文档；开启分析器后，新增成员时还能提醒你补分支。</p>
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
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">知识点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">enum 定义</td><td class="px-4 py-2 border border-slate-200">值类型，默认底层 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int</code>，可显式指定；成员可自增、指定、跳号</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200">互转</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToString()</code> 转名；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Parse</code> 抛异常、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code> 安全但需 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsDefined</code> 兜底</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">枚举工具</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValues&lt;T&gt;()</code> 遍历成员，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetNames&lt;T&gt;()</code> 取名字，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetUnderlyingType</code> 查底层类型</td></tr>
              <tr class="bg-slate-50"><td class="px-4 py-2 border border-slate-200">[Flags]</td><td class="px-4 py-2 border border-slate-200">每位 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1 &lt;&lt; n</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">None = 0</code>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">|</code> 加、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&amp;</code> 查、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">&amp;= ~</code> 删、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">^</code> 切换</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">switch 配合</td><td class="px-4 py-2 border border-slate-200">switch 表达式可穷举成员 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_</code> 兜底；状态机、文案映射、权限提示都能用</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 leading-relaxed">
          一句话总结：<strong>枚举把「有限集合的取值」从 int 升级成了有名字、有类型、能遍历、能位组合的真类型</strong>；而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[Flags]</code> 让它顺带解决了「多开关状态」的建模问题。下一节我们看另一类「取值可能不存在」的类型：可空类型与 null 安全。
        </p>
        <p class="text-slate-600 leading-relaxed mt-3">
          延伸阅读：<Link :route="'csharp-3-2-nullable'" text="可空类型与 null 安全" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700! inline!" /> · <Link :route="'csharp-2-8-structs-records'" text="结构体与记录类型 (record)" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700! inline!" />
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-2-8-structs-records'" text="← 上一节：结构体与记录类型 (record)" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-3-2-nullable'" text="下一节：可空类型与 null 安全 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要枚举" },
  { id: "sec-2", name: "定义枚举与底层类型" },
  { id: "sec-3", name: "枚举与字符串互转" },
  { id: "sec-4", name: "[Flags] 位标志" },
  { id: "sec-5", name: "实战：权限与状态机" },
  { id: "sec-6", name: "常见错误" },
  { id: "sec-7", name: "最佳实践" },
  { id: "sec-8", name: "小结" },
]

const basicEnumCode = `using System;

// 注意：顶级语句（可直接执行的代码）必须写在类型声明之前，
// 所以本文件把 enum 定义统一放在文件末尾。

var status = OrderStatus.Paid;
Console.WriteLine($"当前状态: {status}");          // Paid
Console.WriteLine($"转成数字: {(int)status}");      // 1
Console.WriteLine($"字符串: {status.ToString()}");  // Paid

Priority p = Priority.High;
Console.WriteLine($"Priority 底层类型: {Enum.GetUnderlyingType(typeof(Priority))}"); // System.Byte
Console.WriteLine($"p = {(byte)p}"); // 10

// 枚举变量默认值是 0：即使 0 没有命名也会得到 0
OrderStatus unset = default;
Console.WriteLine($"default(OrderStatus) = {unset}"); // Pending

// 声明变量时，值来自「成员」而不是裸数字
OrderStatus s = OrderStatus.Shipped;
Console.WriteLine($"订单状态：{Describe(s)}");

static string Describe(OrderStatus st) => st switch
{
    OrderStatus.Pending   => "等待支付",
    OrderStatus.Paid      => "已支付，等待发货",
    OrderStatus.Shipped   => "运输中",
    OrderStatus.Completed => "已完成",
    OrderStatus.Cancelled => "已取消",
    _ => "未知状态"
};

// ===== 枚举定义 =====

// 1. 最普通的枚举：默认底层类型是 int，值从 0 开始自增
enum OrderStatus
{
    Pending,     // 0
    Paid,        // 1
    Shipped,     // 2
    Completed,   // 3
    Cancelled    // 4
}

// 2. 显式指定底层类型和值：省内存 & 与协议/数据库对齐
enum Priority : byte
{
    Low = 1,
    Normal = 5,
    High = 10,
    Urgent = 255
}

// 3. 值可以不连续、可以为负（只要不超出底层类型范围）
enum HttpStatus
{
    Ok = 200,
    NotFound = 404,
    InternalError = 500
}`

const basicEnumOutput = `$ dotnet run
当前状态: Paid
转成数字: 1
字符串: Paid
Priority 底层类型: System.Byte
p = 10
default(OrderStatus) = Pending
订单状态：运输中`

const parseEnumCode = `using System;

// 前后端 / 数据库交互：字符串 <-> 枚举（Role 定义在文件末尾）

// 1. Parse：能解析就返回，否则抛 ArgumentException
var r1 = Enum.Parse<Role>("Admin");
Console.WriteLine($"Parse(\\"Admin\\") = {r1}"); // Admin

// 2. TryParse：更安全，解析失败返回 false 不抛异常（注意 out 参数）
if (Enum.TryParse<Role>("member", ignoreCase: true, out Role parsed))
{
    Console.WriteLine($"TryParse(\\"member\\") = {parsed}"); // Member
}
else
{
    Console.WriteLine("解析失败");
}

// 3. TryParse 的陷阱：数字字符串「永远能解析成功」，即使不是合法成员！
bool ok = Enum.TryParse("99", out Role ghost);
Console.WriteLine($"TryParse(\\"99\\") -> {ok}, value={ghost}, IsDefined={Enum.IsDefined(ghost)}");
// ok=True, value=99, IsDefined=False

// 4. 因此解析外部输入要「TryParse + IsDefined」双保险
Console.WriteLine($"安全解析 \\"99\\": {(TryParseRole("99", out _) ? "成功" : "拒绝")}");
Console.WriteLine($"安全解析 \\"Admin\\": {(TryParseRole("Admin", out var role) ? role.ToString() : "拒绝")}");

// 5. 遍历所有枚举：GetValues + GetNames 顺序一致（按底层数值排序）
Console.WriteLine("所有角色:");
foreach (Role r in Enum.GetValues<Role>())
{
    Console.WriteLine($"  {(int)r} = {r} ({Enum.GetName(r)})");
}
Console.WriteLine($"Names: {string.Join(", ", Enum.GetNames<Role>())}");

// 6. 枚举作为 switch 的匹配对象，可读性远胜 int 分支
Console.WriteLine($"权限说明: {GetPermissionText(Role.Admin)}");

static bool TryParseRole(string input, out Role role)
{
    return Enum.TryParse(input, ignoreCase: true, out role) && Enum.IsDefined(role);
}

static string GetPermissionText(Role role) => role switch
{
    Role.Guest => "只能浏览",
    Role.Member => "可以下单",
    Role.Admin => "可以管理后台",
    _ => "未知角色"
};

enum Role
{
    Guest = 0,
    Member = 1,
    Admin = 2
}`

const parseEnumOutput = `$ dotnet run
Parse("Admin") = Admin
TryParse("member") = Member
TryParse("99") -> True, value=99, IsDefined=False
安全解析 "99": 拒绝
安全解析 "Admin": Admin
所有角色:
  0 = Guest (Guest)
  1 = Member (Member)
  2 = Admin (Admin)
Names: Guest, Member, Admin
权限说明: 可以管理后台`

const flagsCode = `using System;

// Permission 定义在文件末尾（顶级语句必须写在类型声明之前）
var editor = Permission.Read | Permission.Write;
Console.WriteLine($"editor = {editor}");             // Read, Write
Console.WriteLine($"数值 = {(int)editor}");          // 3

// 判断是否包含某个权限
Console.WriteLine($"能写吗? {editor.HasFlag(Permission.Write)}");       // True
Console.WriteLine($"能删吗? {(editor & Permission.Delete) != 0}");      // False

// 添加权限：用 |
editor |= Permission.Share;
Console.WriteLine($"加分享后 = {editor}");            // Read, Write, Share

// 移除权限：用 &= ~（先取反再与）
editor &= ~Permission.Write;
Console.WriteLine($"去写后 = {editor}");              // Read, Share

// 切换权限：用 ^（有则删，无则加）
editor ^= Permission.Delete;
Console.WriteLine($"切换删除后 = {editor}");           // Read, Delete, Share（按数值升序输出）
editor ^= Permission.Delete;
Console.WriteLine($"再切换 = {editor}");               // Read, Share

// 组合判断：必须同时拥有多个权限
var need = Permission.Read | Permission.Write;
Console.WriteLine($"拥有读+写? {(editor & need) == need}"); // False

// 把枚举值转成二进制看本质
Console.WriteLine($"Read  = {Convert.ToString((int)Permission.Read, 2).PadLeft(8, '0')}");
Console.WriteLine($"Write = {Convert.ToString((int)Permission.Write, 2).PadLeft(8, '0')}");
Console.WriteLine($"Admin = {(int)Permission.Admin}");

// [Flags] 的作用：让 ToString 把组合值拆回成员名，而不是输出纯数字 5
var combo = Permission.Read | Permission.Delete;
Console.WriteLine($"combo = {combo}");                 // Read, Delete

// 如果组合值恰好等于某个命名成员（Admin = 15），ToString 会直接输出那个成员名
Console.WriteLine($"Admin = {Permission.Admin}");      // Admin

[Flags]
enum Permission
{
    None   = 0,           // 0000 0000
    Read   = 1 << 0,      // 0000 0001 = 1
    Write  = 1 << 1,      // 0000 0010 = 2
    Delete = 1 << 2,      // 0000 0100 = 4
    Share  = 1 << 3,      // 0000 1000 = 8
    Admin  = Read | Write | Delete | Share
}`

const flagsOutput = `$ dotnet run
editor = Read, Write
数值 = 3
能写吗? True
能删吗? False
加分享后 = Read, Write, Share
去写后 = Read, Share
切换删除后 = Read, Delete, Share
再切换 = Read, Share
拥有读+写? False
Read  = 00000001
Write = 00000010
Admin = 15
combo = Read, Delete
Admin = Admin`

const practiceCode = `using System;
using System.Collections.Generic;

// ===== 场景 1：RBAC 权限位 =====
var db = new Dictionary<int, Perm>
{
    [1] = Perm.Member,
    [2] = Perm.Manager,
    [3] = Perm.View
};

bool Can(int userId, Perm required)
    => db.TryGetValue(userId, out var owned) && (owned & required) == required;

Console.WriteLine($"用户2 能删除? {Can(2, Perm.Delete)}");                // True
Console.WriteLine($"用户1 能删除? {Can(1, Perm.Delete)}");                // False
Console.WriteLine($"用户1 能查看和创建? {Can(1, Perm.View | Perm.Create)}"); // True
Console.WriteLine($"用户99 能查看? {Can(99, Perm.View)}");                 // False

// 与外部交互：组合值存成整数，读回时还原
int stored = (int)db[1];
Console.WriteLine($"用户1 的权限位: {stored}"); // 7
var restored = (Perm)stored;
Console.WriteLine($"还原: {restored}");         // Member（7 恰好等于命名组合成员 Member）
Console.WriteLine($"含 View? {(restored & Perm.View) != 0}"); // True

// ===== 场景 2：订单状态机 =====
var order = OrderStatus.Pending;
foreach (var action in new[] { "pay", "ship", "ship", "cancel" })
{
    try
    {
        order = Next(order, action);
        Console.WriteLine($"{action,-6} -> {order}");
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine($"{action,-6} -> 拒绝: {ex.Message}");
    }
}

static OrderStatus Next(OrderStatus cur, string action) => (cur, action) switch
{
    (OrderStatus.Pending, "pay") => OrderStatus.Paid,
    (OrderStatus.Paid, "ship") => OrderStatus.Shipped,
    (OrderStatus.Shipped, "complete") => OrderStatus.Completed,
    (OrderStatus.Pending or OrderStatus.Paid, "cancel") => OrderStatus.Cancelled,
    _ => throw new InvalidOperationException($"非法操作: {cur} --{action}-->")
};

[Flags]
enum Perm
{
    None   = 0,
    View   = 1 << 0,
    Create = 1 << 1,
    Edit   = 1 << 2,
    Delete = 1 << 3,
    Export = 1 << 4,
    Member  = View | Create | Edit,
    Manager = Member | Delete | Export
}

enum OrderStatus
{
    Pending,
    Paid,
    Shipped,
    Completed,
    Cancelled
}`

const practiceOutput = `$ dotnet run
用户2 能删除? True
用户1 能删除? False
用户1 能查看和创建? True
用户99 能查看? False
用户1 的权限位: 7
还原: Member
含 View? True
pay    -> Paid
ship   -> Shipped
ship   -> 拒绝: 非法操作: Shipped --ship-->
cancel -> 拒绝: 非法操作: Shipped --cancel-->`

const errorCode = `using System;

// 错误 1：强转任意整数不会报错
var ghost = (OrderStatus)99;
Console.WriteLine($"ghost = {ghost}"); // 99（没有对应名字）
Console.WriteLine($"IsDefined = {Enum.IsDefined(ghost)}"); // False

// 错误 2：switch 没有 _ 分支时遇到野值直接抛异常
try
{
    Console.WriteLine(ghost switch
    {
        OrderStatus.Pending => "等待支付",
        OrderStatus.Paid => "已支付"
    });
}
catch (System.Runtime.CompilerServices.SwitchExpressionException)
{
    Console.WriteLine("switch 表达式没有匹配到任何分支");
}

// 错误 3：用 + 组合标志导致进位（枚举 + 底层 int 是合法运算）
var wrong = BadPerm.Read + 1; // 1 + 1 = 2 = Write !
Console.WriteLine($"Read + 1 = {wrong}"); // Write

// 错误 4：用 == 判断单个标志
var both = BadPerm.Read | BadPerm.Write;
Console.WriteLine($"both == Read ? {both == BadPerm.Read}"); // False
Console.WriteLine($"both 含 Read ? {both.HasFlag(BadPerm.Read)}"); // True

// ✅ 正确写法：先校验再使用 + 用位运算
if (Enum.IsDefined(typeof(OrderStatus), 2))
{
    Console.WriteLine($"2 是合法状态: {(OrderStatus)2}");
}

enum OrderStatus { Pending = 1, Paid = 2 }   // 注意：故意没有 0

[Flags]
enum BadPerm { None = 0, Read = 1, Write = 2, Delete = 3 } // ❌ 3 不是 2 的幂`

const errorOutput = `$ dotnet run
ghost = 99
IsDefined = False
switch 表达式没有匹配到任何分支
Read + 1 = Write
both == Read ? False
both 含 Read ? True
2 是合法状态: Paid`
</script>

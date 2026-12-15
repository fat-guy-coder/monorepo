<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">变量、常量与数据类型</h1>
          <p class="text-sm text-slate-500 mt-1">C# 的类型系统：值类型、引用类型、类型推断与安全转换</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第3节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 变量声明与 var 类型推断 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          变量声明与 var 类型推断
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 是一门<strong>静态强类型语言</strong>：每个变量在编译时就有确定类型，类型不匹配会在编译期直接报错，而不是等到运行时才炸。
          声明变量有两种写法：<strong>显式写类型</strong>（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">int hp = 100;</code>）
          和用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">var</code> 让编译器<strong>推断</strong>类型。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          注意：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">var</code> 不是 JavaScript 里那个可以随便换类型的
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">var</code>。C# 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">var</code>
          只是「省得你手写类型名」，变量一旦推断为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">int</code>，就永远是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">int</code>，不能改存字符串。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="varInferenceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="varInferenceOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          字面量后缀直接决定类型：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">f</code> 是 float、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">d</code> 是 double（默认）、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">m</code> 是 decimal、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">L</code> 是 long。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 的 <code>var hp = 100;</code> 很像 TypeScript 的 <code>let hp = 100;</code>——编译器根据初始值推断出
            <code>hp: number</code>，之后赋值字符串同样会报错。区别在于：TS 的 <code>number</code> 只有一种（IEEE 754 double），
            而 C# 有 <code>int / long / float / double / decimal</code> 一整套数字家族；JS 的 <code>var</code> 是函数作用域变量，和 C# 的 <code>var</code> 完全不是一回事。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            C# 的 <code>var x = 1;</code> 几乎就是 Go 的 <code>x := 1</code>——编译器在编译期静态推断类型，后续不能换类型。
            Go 写 <code>var x int = 1</code> 对应 C# 的 <code>int x = 1;</code>。如果你在 Go 后端写多了「声明即类型固定」的代码，
            到了 C# 会非常顺手。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>团队常用的经验法则是「<strong>右侧类型一目了然时用 var</strong>」——
            例如 <code>var cfg = new AppConfig();</code>、<code>var list = new List&lt;string&gt;();</code>；
            而 <code>var n = 0;</code> 这种看不出业务含义的，显式写 <code>int n = 0;</code> 可读性更好。
          </p>
        </aside>
      </section>

      <!-- 2. 值类型 vs 引用类型 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          值类型 vs 引用类型（栈 / 堆）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是 C# 类型系统里<strong>最重要的一课</strong>。C# 的类型分成两大阵营：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>值类型（Value Type）</strong>：直接保存数据本身。包括所有数字类型（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int / double / decimal</code> 等）、
              <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">bool</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">char</code>、
              <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">struct</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">enum</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>引用类型（Reference Type）</strong>：变量里存的是指向堆上对象的「地址」。包括
              <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">class</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string</code>、
              数组 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[]</code>、
              <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">object</code>、接口、委托。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">值类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">引用类型</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">变量里存什么</td>
                <td class="px-4 py-2 border border-slate-200">数据本身</td>
                <td class="px-4 py-2 border border-slate-200">指向对象的引用（地址）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">常见存放位置</td>
                <td class="px-4 py-2 border border-slate-200">局部变量通常在栈上</td>
                <td class="px-4 py-2 border border-slate-200">对象本体在堆上，变量在栈上存地址</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">赋值时</td>
                <td class="px-4 py-2 border border-slate-200">复制一份完整数据</td>
                <td class="px-4 py-2 border border-slate-200">只复制地址，两个变量指向同一个对象</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">默认值</td>
                <td class="px-4 py-2 border border-slate-200">零值（0 / false / '\0' 等）</td>
                <td class="px-4 py-2 border border-slate-200">null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">典型关键字</td>
                <td class="px-4 py-2 border border-slate-200">struct / enum / int / bool</td>
                <td class="px-4 py-2 border border-slate-200">class / string / array / interface</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="valueRefCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="valueRefOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          看结果：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">b = 20</code> 完全不影响
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">a</code>；但改
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">arr2[0]</code> 后
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">arr1[0]</code> 也变了——因为两个变量指向同一个堆对象。
          想要独立副本，必须用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Clone()</code> 或
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new int[]</code> + 复制。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          补充说明：上面说的「栈 / 堆」是概念模型。<strong>值类型并不永远在栈上</strong>——当它作为类的字段、被装箱、被 lambda 捕获时，
          它也会跟着搬到堆上。你只要记住<strong>语义</strong>：值类型赋值复制值，引用类型赋值复制引用。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            值类型就像<strong>现金</strong>：你把 100 元现金给朋友，是把这张纸币复制/交出去，朋友怎么花都不影响你钱包里的钱。
            引用类型就像<strong>储物柜钥匙</strong>：你配一把钥匙给朋友，你们俩拿钥匙打开的是<strong>同一个柜子</strong>，
            他往柜子里放东西，你再去拿就会看到。想各用各的柜子，必须新租一个（Clone / new）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 里的原始值（<code>number / string / boolean</code>）≈ 值类型，对象 / 数组 ≈ 引用类型。
            <code>const a = { hp: 1 }; const b = a; b.hp = 99;</code> 之后 <code>a.hp</code> 也变成 99，这和 C# 的
            <code>int[] arr2 = arr1;</code> 一模一样。JS 没有 <code>struct</code>，所有自定义对象默认都是引用语义。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的数组 <code>[3]int</code> 是值类型（赋值复制整个数组），切片 <code>[]int</code> 和 map 是「引用语义」（底层共享数据），
            切片的赋值 <code>b := a</code> 会共享底层数组——和 C# 的 <code>int[]</code> 非常像。区别是 Go 用显式的
            <code>&amp;</code> / <code>*</code> 表达指针，而 C# 的 class 引用是自动的托管引用，不需要你手动解引用。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>string</code> 是引用类型，但它<strong>不可变</strong>（immutable），所以看起来又像值类型——
            <code>s2 = s1; s2 += "!";</code> 并不会改到 <code>s1</code>，因为拼接产生了新字符串。别把「string 赋值不互相影响」误当成值类型。
          </p>
        </aside>
      </section>

      <!-- 3. 整型家族 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          整型家族：int 不是唯一选择
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的整数类型按<strong>位数</strong>和<strong>是否带符号</strong>划分。位数决定了取值范围，选小了会溢出，选大了浪费内存（也影响数据库/协议对齐）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">大小</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">byte</td>
                <td class="px-4 py-2 border border-slate-200">1 字节</td>
                <td class="px-4 py-2 border border-slate-200">0 ~ 255</td>
                <td class="px-4 py-2 border border-slate-200">等级、颜色通道、文件字节</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">short</td>
                <td class="px-4 py-2 border border-slate-200">2 字节</td>
                <td class="px-4 py-2 border border-slate-200">-32,768 ~ 32,767</td>
                <td class="px-4 py-2 border border-slate-200">小范围数值、协议字段</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">int</td>
                <td class="px-4 py-2 border border-slate-200">4 字节</td>
                <td class="px-4 py-2 border border-slate-200">-2,147,483,648 ~ 2,147,483,647</td>
                <td class="px-4 py-2 border border-slate-200 font-medium">默认选择：计数、ID、血量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">long</td>
                <td class="px-4 py-2 border border-slate-200">8 字节</td>
                <td class="px-4 py-2 border border-slate-200">约 ±9.22 × 10^18</td>
                <td class="px-4 py-2 border border-slate-200">时间戳（Ticks）、大 ID</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">uint / ulong</td>
                <td class="px-4 py-2 border border-slate-200">4 / 8 字节</td>
                <td class="px-4 py-2 border border-slate-200">无符号版本</td>
                <td class="px-4 py-2 border border-slate-200">位运算、哈希值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">sbyte / ushort</td>
                <td class="px-4 py-2 border border-slate-200">1 / 2 字节</td>
                <td class="px-4 py-2 border border-slate-200">带符号 1 字节 / 无符号 2 字节</td>
                <td class="px-4 py-2 border border-slate-200">少见，多在互操作/二进制协议中</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 还支持多种字面量写法：下划线数字分隔符 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1_000_000</code>、
          十六进制 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0xFF</code>、
          二进制 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0b1010_0101</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="integerCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="integerOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            整数运算<strong>不会自动升位</strong>保命！两个 <code>int</code> 相乘即使结果超过 <code>int.MaxValue</code> 也仍然按 32 位计算（默认回绕成负数）。
            做大数计算前先转成 <code>long</code> 或 <code>decimal</code>；具体的溢出检查（<code>checked</code>）会在下一节详细讲。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>int8 / int16 / int32 / int64 / uint</code> 与 C# 的 <code>sbyte / short / int / long / uint</code> 一一对应，
            但 Go 的 <code>int</code> 在 64 位平台上是 64 位，C# 的 <code>int</code> 永远是 32 位。<strong>数据库和 JSON 接口对齐时</strong>，
            C# 请显式用 <code>long</code> 对应 BIGINT、<code>int</code> 对应 INTEGER，不要指望平台默认值。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>没有特别理由时，整型默认选 <code>int</code>；
            存数据库自增主键或 <code>DateTime.Ticks</code> 这类可能超过 21 亿的值用 <code>long</code>。
            别为了「省内存」把所有循环变量都改成 <code>byte</code>，那只会平添转换麻烦。
          </p>
        </aside>
      </section>

      <!-- 4. 浮点与 decimal -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          浮点类型（float / double）与 decimal
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 有三种「小数」类型，用途完全不同：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">float</code>（4 字节，后缀 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">f</code>）：约 6~9 位有效数字，用于图形/游戏物理等性能敏感场景。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">double</code>（8 字节，默认小数）：约 15~17 位有效数字，科学计算、通用小数。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">decimal</code>（16 字节，后缀 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">m</code>）：<strong>十进制</strong>精确运算，28~29 位有效数字，用于金额、税率、积分等业务计算。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="floatDecimalCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="floatDecimalOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          为什么 <code>0.1 + 0.2 != 0.3</code>？因为 <code>double</code> 用二进制科学计数法存小数，
          <code>0.1</code> 和 <code>0.2</code> 在二进制里是无限循环小数，存进去时就被截断了，相加后误差就露出来了。
          <code>decimal</code> 用十进制定点数表示，<code>0.1m</code> 就是精确的 0.1，所以 <code>0.1m + 0.2m == 0.3m</code> 成立。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            <code>double</code> 像用「科学计算器」算账：精度高、算得快，但考虑的是有效数字，不适合一分钱都不能差的对账。
            <code>decimal</code> 像「财务记账本」：小数点后每一位都写得清清楚楚，速度慢一点、内存大一点，但 0.1 元就是 0.1 元。
            给玩家扣 9.99 元用 <code>decimal</code>，算角色位移和碰撞用 <code>float</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 只有一个 <code>number</code>，本质就是 <code>double</code>，所以你肯定见过浏览器控制台里
            <code>0.1 + 0.2 = 0.30000000000000004</code>——和 C# 的 <code>double</code> 一模一样。
            TS 同样没有内置的 <code>decimal</code>，前端做金额通常会「以分为单位用整数」或引入 <code>decimal.js</code>；
            而 C# 原生就有 <code>decimal</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>float32 / float64</code> 就是 C# 的 <code>float / double</code>，而 Go 标准库<strong>没有 decimal</strong>，
            后端做金额通常用「分」为单位的 <code>int64</code>，或者引入 <code>shopspring/decimal</code> 第三方库。
            C# 的 <code>decimal</code> 是语言内建类型，配合数据库的 <code>DECIMAL(18,2)</code> / PostgreSQL <code>numeric</code> 特别顺手。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <strong>不要用 <code>==</code> 直接比较两个浮点数</strong>，要用
            <code>Math.Abs(a - b) &lt; 1e-9</code> 这样的容差比较。另外 <code>decimal</code> 不是万能的：
            它的范围比 <code>double</code> 小得多，也不适合大量三角函数/物理运算，别拿它写游戏物理引擎。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            钱、税率、折扣、积分、库存单价等业务金额一律用 <code>decimal</code>（字面量带 <code>m</code> 后缀）；
            性能/图形/物理用 <code>float</code> 或 <code>double</code>；展示金额时统一用 <code>ToString("F2")</code> 保留两位小数。
          </p>
        </aside>
      </section>

      <!-- 5. bool 与 char -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          bool 与 char
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">bool</code> 只有
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">true</code> 和
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">false</code> 两个值，
          <strong>不能</strong>用 0/1 或字符串代替。C# 没有 JS 那种 truthy/falsy 隐式转换，<code>if (1)</code> 直接编译失败。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">char</code> 是 16 位 UTF-16 代码单元，
          用<strong>单引号</strong>表示单个字符（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">'A'</code>），
          双引号是字符串。常见转义：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">'\n'</code> 换行、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">'\t'</code> 制表符、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">'\\'</code> 反斜杠、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">'\''</code> 单引号、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">'\0'</code> 空字符。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="boolCharCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="boolCharOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>char</code> 本质上是 16 位无符号整数，可以和 <code>int</code> 互相转换，所以能做
          <code>(char)('A' + 3)</code> 这种小把戏。但中文汉字也是 <code>char</code>（大多数常用汉字在基本多文种平面内），
          而 emoji 这类辅助平面字符会占两个 <code>char</code>——处理复杂 Unicode 时记得用 <code>System.Text.Rune</code>。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 没有真正的 <code>char</code> 类型，<code>'A'</code> 就是长度为 1 的 string；C# 把
            <code>char</code>（单引号）和 <code>string</code>（双引号）分得很严格，写错了编译期就会报错。
            另外 JS 的 <code>if ("")</code>、<code>if (0)</code> 是合法但假的，C# 里这些写法根本过不了编译——这其实帮你省了很多隐式转换 bug。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>bool</code> 同样严格（<code>if 1</code> 编译不过）；Go 用 <code>byte</code>（uint8）表示 UTF-8 字节、
            <code>rune</code>（int32）表示 Unicode 码点，而 C# 的 <code>char</code> 是 UTF-16 代码单元——两者对字符串长度的理解不同：
            Go 的 <code>len("你好")</code> 是 6（字节），C# 的 <code>"你好".Length</code> 是 2（char 数）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>if (someInt == 1)</code> 是布尔表达式，但 <code>if (someInt)</code> 不是——C# 不会把非零整数当真。
            从「后端接口返回 0/1 状态码」到「业务布尔判断」之间，一定显式写 <code>status != 0</code> 或直接解析成 bool。
          </p>
        </aside>
      </section>

      <!-- 6. const 与 readonly -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          const 与 readonly：两种「不可变」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「常量」在 C# 里有两个关键词，它们经常被混淆：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">const</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">readonly</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">确定时机</td>
                <td class="px-4 py-2 border border-slate-200">编译期（必须是编译期常量表达式）</td>
                <td class="px-4 py-2 border border-slate-200">运行期（构造对象时确定）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">能放哪</td>
                <td class="px-4 py-2 border border-slate-200">类 / 结构体 / 局部变量</td>
                <td class="px-4 py-2 border border-slate-200">仅类 / 结构体的字段</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">允许的类型</td>
                <td class="px-4 py-2 border border-slate-200">数字、bool、char、string、enum、null</td>
                <td class="px-4 py-2 border border-slate-200">任意类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">赋值时机</td>
                <td class="px-4 py-2 border border-slate-200">声明时</td>
                <td class="px-4 py-2 border border-slate-200">声明时或构造函数里</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-medium">实例相关？</td>
                <td class="px-4 py-2 border border-slate-200">隐式为 static，全类共享</td>
                <td class="px-4 py-2 border border-slate-200">默认每个实例一份；加 static 后共享</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="constReadonlyCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="constReadonlyOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>readonly</code> 限制的是「字段的引用不能再指向别的对象」，而不是对象内部不可变。
          例如 <code>readonly List&lt;int&gt; Scores = new();</code> 之后你不能写
          <code>Scores = new List&lt;int&gt;()</code>，但仍然可以 <code>Scores.Add(1)</code>——列表内容照样能改。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>const</code> 也是编译期常量（常配合 <code>iota</code> 生成枚举），没有 <code>readonly</code> 关键字。
            在 Go 里实现「运行时确定、创建后不可改」，通常靠构造函数 + 不导出字段，或返回未导出结构体字段的拷贝。
            C# 的 <code>readonly</code> 字段 + 构造函数，就扮演了 Go 里「配置对象创建后只读」的角色。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS / TS 的 <code>const</code> 是「绑定不可重新赋值」（和 C# 的 <code>readonly</code> 有点像，但类型不同）；
            <code>Object.freeze(obj)</code> 才类似「对象属性不可改」。C# 的 <code>const</code> 更严格——必须是编译期就能算出来的值，
            类似 TS 的 <code>const enum</code> 或字面量类型那种「编译期常量」概念。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>const</code> 的值会<strong>内联到调用方的程序集里</strong>。如果 A 库定义了
            <code>public const string Version = "1.0";</code>，B 程序引用后，即使 A 库改成 "2.0" 重新编译，B 不重新编译拿到的仍是旧值。
            跨程序集共享、可能变化的值请用 <code>public static readonly</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            编译期字面量（最大重试次数、税率、默认分页大小）用 <code>const</code>；
            启动时才确定的值（环境名、配置、启动时间）用 <code>readonly</code> 实例字段或
            <code>static readonly</code>；全局可配置项优先从配置系统读取，而不是写死在 <code>const</code> 里。
          </p>
        </aside>
      </section>

      <!-- 7. 默认值 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          默认值：default 表达式与零值
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          每种类型都有一个「零值」：类字段、数组元素、结构体字段如果没显式初始化，会被自动赋予默认值；
          而<strong>局部变量必须显式赋值后才能使用</strong>（编译器会做「明确赋值」检查）。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">默认值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">整数类型（int / long / byte...）</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">float / double</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">decimal</td><td class="px-4 py-2 border border-slate-200">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">bool</td><td class="px-4 py-2 border border-slate-200">false</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">char</td><td class="px-4 py-2 border border-slate-200">'\0'（码点 0）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">枚举 enum</td><td class="px-4 py-2 border border-slate-200">值为 0 的成员（即使没定义 0，底层也是 0）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">struct</td><td class="px-4 py-2 border border-slate-200">每个字段取各自的默认值</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">引用类型（class / string / 数组 / 接口）</td><td class="px-4 py-2 border border-slate-200">null</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可空值类型 int?</td><td class="px-4 py-2 border border-slate-200">null</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="defaultValueCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="defaultValueOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">default</code> 关键字（C# 7.1+ 支持无类型字面量写法）
          会按目标类型生成默认值。在泛型方法里特别有用：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">T GetOrDefault&lt;T&gt;() =&gt; default!;</code>。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            局部变量未赋值直接使用会报编译错误 <strong>CS0165「使用了未赋值的局部变量」</strong>；但
            <strong>引用类型字段/数组元素默认是 null</strong>，编译器不会在运行时自动兜底——访问
            <code>null.Length</code> 会在运行时抛 <code>NullReferenceException</code>。从「默认值」到「安全使用」，要靠第 11 节的可空引用类型。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 的「局部变量必须先赋值」比 JS 严格：JS 的 <code>let x; console.log(x);</code> 得到
            <code>undefined</code>，而 C# 直接编译报错。C# 引用类型的默认值 <code>null</code> 对应 TS 的
            <code>null</code>，但 <code>int</code> 的零值更像「未初始化数字是 0」——不过在 TS strict 模式下未初始化变量同样会报错，
            所以 TypeScript 开发者会觉得很亲切。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的零值机制（<code>int</code> 为 0、<code>string</code> 为 ""、<code>bool</code> 为 false、指针/slice/map 为 nil）与 C# 类字段的默认值很像。
            关键差异：Go 的 <code>string</code> 零值是空字符串 <code>""</code>，永远安全；C# 的 <code>string</code> 默认值是
            <code>null</code>，用之前必须判空——这是 C# 后端最常见 NRE 的来源。
          </p>
        </aside>
      </section>

      <!-- 8. 类型转换 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          类型转换：隐式、显式与解析
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 对类型转换非常谨慎，分成三种常见方式：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>隐式转换（Implicit）</strong>：小范围到大范围，不会丢信息，编译器自动完成。如 <code>int → long → double</code>、<code>int → decimal</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>显式转换（Explicit Cast）</strong>：大范围到小范围，可能丢精度或溢出，必须手写 <code>(目标类型)</code>，如 <code>(int)3.99</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>解析 / 转换方法</strong>：字符串与数字互转，如 <code>int.Parse</code>、<code>int.TryParse</code>、<code>Convert.ToInt32</code>、<code>ToString()</code>。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">转换</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结果</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>int → long / double / decimal</code></td><td class="px-4 py-2 border border-slate-200">隐式（自动）</td><td class="px-4 py-2 border border-slate-200">精确</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>double → int</code></td><td class="px-4 py-2 border border-slate-200">显式 <code>(int)x</code></td><td class="px-4 py-2 border border-slate-200">直接截断小数部分（3.99 → 3）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>double → int</code></td><td class="px-4 py-2 border border-slate-200"><code>Convert.ToInt32(x)</code></td><td class="px-4 py-2 border border-slate-200">四舍五入（银行家舍入：2.5 → 2，3.5 → 4）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>string → int</code></td><td class="px-4 py-2 border border-slate-200"><code>int.Parse</code></td><td class="px-4 py-2 border border-slate-200">失败抛 <code>FormatException</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>string → int</code></td><td class="px-4 py-2 border border-slate-200"><code>int.TryParse</code></td><td class="px-4 py-2 border border-slate-200">返回 bool，不抛异常</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>char → int</code> / <code>int → char</code></td><td class="px-4 py-2 border border-slate-200">隐式 / 显式</td><td class="px-4 py-2 border border-slate-200">取码点 / 按码点构造字符</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="conversionCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="conversionOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          字符串解析还有带区域设置的版本 <code>int.Parse("1,234", NumberStyles.AllowThousands)</code>，
          以及 <code>decimal.Parse</code> / <code>decimal.TryParse</code>。处理用户输入、JSON 字段时，<strong>优先 TryParse</strong>，
          不要用异常来控制正常流程。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 比 C# 还严格：<strong>连 <code>int → int64</code> 都必须显式写 <code>int64(x)</code></strong>；
            C# 则允许安全的隐式扩宽转换，只有收窄才需要强转。字符串转数字方面，Go 的
            <code>strconv.Atoi</code> / <code>strconv.ParseInt</code> 返回 <code>(值, error)</code>，
            对应 C# 的 <code>int.TryParse</code>——都是「不抛异常、用返回值报告失败」的风格。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            TS 的 <code>as</code> 只在编译期安抚类型检查器，运行时不会真的转换；C# 的 <code>(int)3.99</code> 是<strong>真转换</strong>，
            会在 IL 里生成 <code>conv.i4</code> 指令。JS 的 <code>Number("42")</code> 相当于 C# 的 <code>int.Parse</code>（但 JS 解析失败得到
            <code>NaN</code> 而不抛异常），<code>parseInt</code> 遇见 <code>"42abc"</code> 会得到 42，C# 的 <code>int.TryParse("42abc")</code> 直接返回 false——
            更严格，也更不容易埋坑。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            显式强转大数到小类型会<strong>悄悄溢出</strong>：<code>long big = 3_000_000_000L;</code> 强转 <code>(int)</code> 得到
            <code>-1294967296</code>，编译器不会报错（除非包在 <code>checked</code> 里）。另外 <code>double</code> 精度有限，
            <code>(decimal)0.1</code> 得到的是 <code>0.1000000000000000055511...</code>，从 double 转 decimal 请先转字符串或用
            <code>decimal.Parse("0.1")</code>，别直接强转。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            用户输入、配置文件、HTTP 参数一律用 <code>TryParse</code>；只有「按理说绝不可能失败」的内部数据才用 <code>Parse</code>。
            金额相关转换始终走 <code>decimal</code>，不要先转 <code>double</code> 再转回来。
          </p>
        </aside>
      </section>

      <!-- 9. 装箱与拆箱 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          装箱与拆箱（Boxing / Unboxing）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          值类型想放进「以 <code>object</code> 为类型」的变量或非泛型集合时，CLR 会在堆上新建一个对象，把值<strong>复制</strong>进去——这叫<strong>装箱</strong>；
          反过来从 <code>object</code> 还原成值类型叫<strong>拆箱</strong>，而且类型必须完全匹配。
        </p>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>执行 <code>object boxed = 42;</code>：在堆上分配一个能装下 <code>int</code> 的对象，把 42 复制进去。</li>
          <li>变量 <code>boxed</code> 里存的是这个堆对象的引用。</li>
          <li>修改原变量 <code>damage = 99;</code> 只改栈上的值，箱子里仍是 42。</li>
          <li>执行 <code>int back = (int)boxed;</code>：CLR 检查箱子里的真实类型是 <code>int</code>，匹配则复制出来，否则抛 <code>InvalidCastException</code>。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="boxingCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="boxingOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          现代 C# 很少需要装箱：泛型集合 <code>List&lt;int&gt;</code> 会为 <code>int</code> 生成专用代码，全程不装箱；
          而老式 <code>ArrayList</code> 存的是 <code>object</code>，每次 <code>Add</code> 都在装箱。循环里百万次装箱会带来可观的 GC 压力。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把值类型装进 <code>object</code> 有点像 JS 自动装箱：访问 <code>"abc".length</code> 时，原始字符串会被临时包成
            <code>String</code> 对象。区别是 JS 的装箱对开发者几乎透明、由引擎自动优化；C# 的装箱会真实分配堆对象，
            而且拆箱失败会抛异常（<code>(int)(object)42L</code> 直接炸），所以性能敏感代码要刻意避开。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            C# 的「装箱」很接近把值放进 Go 的 <code>any</code>（<code>interface{}</code>）：接口变量里同时保存动态类型和值，
            从 <code>any</code> 取回具体类型要用类型断言 <code>v, ok := x.(int)</code>——这就是「拆箱 + 检查」，和 C# 的
            <code>is int</code> + 强转如出一辙。Go 1.18 的泛型 <code>[]int</code> 对应 C# 的 <code>List&lt;int&gt;</code>，同样避免接口装箱。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            拆箱时类型必须<strong>精确匹配装箱时的类型</strong>（或可空版本）。<code>object x = 42L;</code> 时写
            <code>(int)x</code> 会抛 <code>InvalidCastException</code>，但 <code>x is int</code> 只是返回 false，不会抛异常。
            兼容写法是先 <code>is</code> 检查或直接模式匹配 <code>x is int n</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>看到 <code>ArrayList</code>、<code>Hashtable</code>、<code>object[]</code> 这些老代码时留个心眼；
            新代码一律用泛型 <code>List&lt;T&gt;</code>、<code>Dictionary&lt;TKey, TValue&gt;</code>，既类型安全又避免装箱。
          </p>
        </aside>
      </section>

      <!-- 10. 字符串基础 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          字符串基础：不可变的引用类型
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">string</code> 是
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">System.String</code> 的别名，
          属于引用类型，但它是<strong>不可变</strong>的：所有看似修改字符串的方法（<code>ToUpper</code>、<code>Replace</code>、<code>+</code>）都会返回新字符串，原字符串永远不变。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>插值字符串：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">$"Hello, {name}!"</code>，现代 C# 最常用的拼接方式。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>逐字字符串：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">@"C:\data\save.json"</code>，反斜杠不转义，适合路径和正则。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>比较：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">==</code> 对 <code>string</code> 比较<strong>内容</strong>（重载了运算符），但区分大小写；忽略大小写用 <code>string.Equals(a, b, StringComparison.OrdinalIgnoreCase)</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>常用方法：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Length</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Substring</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Contains</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Split</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Replace</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Trim</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">string.Join</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IsNullOrEmpty / IsNullOrWhiteSpace</code>。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="stringBasicCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="stringBasicOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 10+ 还支持原始字符串字面量（三个双引号），适合嵌入 JSON 或含有引号、反斜杠的大段文本；
          字符串的更多玩法（格式化、StringBuilder、Span）会在下一节「字符串与插值」展开。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            在循环里用 <code>result += item;</code> 拼接字符串，每次都会新建一个字符串对象，循环 10 万次就是 10 万个垃圾对象。
            大量拼接请用 <code>StringBuilder</code>；另外 <code>string s = null;</code> 后访问 <code>s.Length</code> 会抛出
            <code>NullReferenceException</code>，判空请用 <code>string.IsNullOrEmpty(s)</code>（同时处理 null 和空串）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            <code>string.IsNullOrWhiteSpace(s)</code> 比 <code>IsNullOrEmpty</code> 更常用——它能同时挡住
            <code>null</code>、<code>""</code> 和纯空格 <code>"   "</code> 这几种「看起来没填」的输入。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 字符串同样不可变（<code>s.toUpperCase()</code> 不改原串）、同样有模板字符串
            <code>`Hello ${name}`</code>，这和 C# 的 <code>$"Hello {name}"</code> 几乎一一对应——注意 C# 的插值花括号里直接写变量/表达式，
            <strong>没有美元符</strong>。另外 C# 的 <code>string.IsNullOrEmpty(s)</code> 相当于 JS 的
            <code>!s</code> 但更明确（只把 null/"" 当空，不把 0 当空）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>string</code> 也是不可变字节序列，大量拼接用 <code>strings.Builder</code>，对应 C# 的 <code>StringBuilder</code>；
            Go 用反引号写原始字符串，C# 用 <code>@"..."</code> 或 <code>"""..."""</code>；Go 的 <code>fmt.Sprintf</code> 对应 C# 的
            <code>$"..."</code> 插值。差异在于 Go 字符串按 UTF-8 字节计数，C# 按 UTF-16 代码单元计数。
          </p>
        </aside>
      </section>

      <!-- 11. 可空引用类型简介 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          可空引用类型简介（Nullable Reference Types）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 C# 8 之前，引用类型都可以为 null，编译器不提醒，运行时 NRE 满天飞。C# 8 引入了<strong>可空引用类型注解</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">string</code> 表示「不应该为 null」，
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">string?</code> 表示「可能为 null」。
          新项目模板默认在 <code>.csproj</code> 中开启 <code>&lt;Nullable&gt;enable&lt;/Nullable&gt;</code>。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键认知：<strong>这是编译器的静态检查警告，不是运行时强制</strong>。它不会改变变量的实际表示，也不会在运行时自动阻止 null，
          只是把问题提前到写代码时暴露。值类型的可空 <code>int?</code> 则是另一回事——它其实是
          <code>Nullable&lt;int&gt;</code> 结构体，有真实的内存表示。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="nullableCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="nullableOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          四个高频工具：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code> 空条件访问：<code>nickname?.Length</code>，左边为 null 时整个表达式返回 null，不抛异常。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> 空合并：左边为 null 时取右边。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is not null</code> 模式：判断非空，且之后的代码编译器知道它非空。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">!</code> null 宽容运算符：告诉编译器「我保证非空」，<strong>不做任何运行时检查</strong>。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这就是 TypeScript 的 <code>strictNullChecks</code>：<code>string | null</code> 对应 <code>string?</code>，
            而 TS 的非空断言 <code>name!</code> 和 C# 的 <code>name!</code> <strong>写法、含义都一模一样</strong>——都是「我向编译器打包票」，
            两者运行时都仍然是 null。TS 的 <code>a?.b ?? "x"</code> 在 C# 里也是同样的 <code>a?.b ?? "x"</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有可空引用类型检查，nil 指针只能用 <code>if p != nil</code> 自己防；但 Go 的
            <code>string</code> 零值是空串而非 nil，反而比 C# 少一类空指针问题。Go 里表示「可能没有的值」常用
            <code>*string</code> 指针或 <code>sql.NullString</code>，对应 C# 的 <code>string?</code> 和 <code>int?</code>。
            做 C# 后端时，请把「接口返回可能为空」的字段显式标成 <code>T?</code>，别让调用方猜。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>!</code> 不会在运行时生成任何检查：<code>string forced = null!;</code> 后面一旦访问
            <code>forced.Length</code>，照样抛 <code>NullReferenceException</code>。另外小心警告被当成「可忽略的噪声」——
            <code>CS8600 / CS8602</code> 恰恰是 NRE 的提前预警。若从旧代码迁移，可以先用 <code>#nullable disable</code> 局部关闭，但新文件请保持开启。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            在公共方法签名上明确标注可空性（参数和返回值）；能用 <code>is not null</code> / <code>?.</code> / <code>??</code>
            表达意图时就别用 <code>!</code>；开启 <code>&lt;TreatWarningsAsErrors&gt;</code> 或至少把可空警告当必修项，
            这和后端团队把 <code>error</code> 当一等的做法是一致的。
          </p>
        </aside>
      </section>

      <!-- 12. 常见错误 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          常见错误与避坑清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这些坑，几乎每个从 JavaScript / Go 转过来的开发者都会踩一次：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>var x = 1; x = "a";</code></td>
                <td class="px-4 py-2 border border-slate-200">误以为 var 是动态类型</td>
                <td class="px-4 py-2 border border-slate-200"><code>var</code> 推断后类型固定，需要换类型就新建变量</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>int avg = total / count;</code></td>
                <td class="px-4 py-2 border border-slate-200">整数除法直接截断小数</td>
                <td class="px-4 py-2 border border-slate-200"><code>(double)total / count</code> 或 <code>total / (decimal)count</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>if (0.1 + 0.2 == 0.3)</code></td>
                <td class="px-4 py-2 border border-slate-200">double 精度误差导致 false</td>
                <td class="px-4 py-2 border border-slate-200">金额用 <code>decimal</code>，浮点用容差比较</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>double price = 9.99m;</code></td>
                <td class="px-4 py-2 border border-slate-200">编译错误：decimal 不能隐式转 double</td>
                <td class="px-4 py-2 border border-slate-200">明确类型：<code>decimal price = 9.99m;</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>int n = int.Parse(input);</code></td>
                <td class="px-4 py-2 border border-slate-200">非法输入直接抛异常</td>
                <td class="px-4 py-2 border border-slate-200"><code>int.TryParse(input, out var n)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>string s = null; s.Length</code></td>
                <td class="px-4 py-2 border border-slate-200">运行期 NRE；开启可空检查会有警告</td>
                <td class="px-4 py-2 border border-slate-200"><code>if (string.IsNullOrEmpty(s)) ...</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>const DateTime Start = ...</code></td>
                <td class="px-4 py-2 border border-slate-200">编译错误：不是编译期常量</td>
                <td class="px-4 py-2 border border-slate-200"><code>static readonly DateTime Start = ...</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>object o = 42L; int x = (int)o;</code></td>
                <td class="px-4 py-2 border border-slate-200">拆箱类型不匹配，抛异常</td>
                <td class="px-4 py-2 border border-slate-200"><code>if (o is int x) ...</code> 或 <code>o is long l</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>string s = null; s?.Length.ToString()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>?.Length</code> 返回 <code>int?</code>，直接点成员编译错误</td>
                <td class="px-4 py-2 border border-slate-200"><code>s?.Length ?? 0</code> 或再链一个 <code>?.</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            最后一条特别隐蔽：<code>s?.Length</code> 的类型是 <code>int?</code>（因为可能为 null）。
            想继续访问成员必须写成 <code>s?.Length.ToString()</code> 或先 <code>??</code> 兜底；
            另外 <code>if (s?.Length &gt; 0)</code> 在 C# 里也是合法的（可空比较返回 bool），但 <code>if (s?.Length == null)</code> 不等于判空字符串，别搞混。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>遇到不确定的编译错误，优先看两点：<strong>左边类型是什么</strong>、<strong>右边表达式是什么类型</strong>。
            C# 的报错信息通常很具体（如「无法将类型 X 隐式转换为 Y」），把类型写全往往立刻解决。
          </p>
        </aside>
      </section>

      <!-- 13. 小结 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>var 只是编译期类型推断</strong>：静态强类型，不是动态类型。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>值类型复制数据，引用类型复制地址</strong>：<code>int</code>/<code>struct</code> 与 <code>class</code>/数组/<code>string</code> 的赋值行为完全不同。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>数字选型</strong>：整数默认 <code>int</code>，时间戳/大 ID 用 <code>long</code>；金额一律 <code>decimal</code>；图形物理用 <code>float/double</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>const 编译期常量，readonly 运行期只读字段</strong>：跨程序集共享的值别用 <code>const</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>转换要显式、要安全</strong>：收窄用强转（注意截断/溢出），输入解析用 <code>TryParse</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>装箱拆箱是值类型 ↔ object 的桥梁</strong>：泛型集合能避免它，拆箱类型必须精确匹配。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>string 不可变</strong>：拼接返回新串，循环拼接用 <code>StringBuilder</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>可空引用类型是编译期检查</strong>：用 <code>string?</code>、<code>?.</code>、<code>??</code> 表达意图，慎用 <code>!</code>。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">游戏金币、订单金额</td><td class="px-4 py-2 border border-slate-200"><code>decimal gold = 99.99m;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">玩家血量、关卡数</td><td class="px-4 py-2 border border-slate-200"><code>int hp = 100;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">数据库自增 ID / 时间戳</td><td class="px-4 py-2 border border-slate-200"><code>long id = ...;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">可能没有的昵称</td><td class="px-4 py-2 border border-slate-200"><code>string? nickname = null;</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">解析请求参数</td><td class="px-4 py-2 border border-slate-200"><code>if (!int.TryParse(raw, out var n)) ...</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">对象赋值后要独立修改</td><td class="px-4 py-2 border border-slate-200">堆对象用 <code>Clone()</code> / 重新构造，或改成 <code>record</code> / 值类型</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          下一节我们把这些值用起来——学习算术、比较、逻辑、位运算、空合并和 <code>checked</code> 溢出检查等<strong>运算符与表达式</strong>。
        </p>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'csharp-1-2-hello-world'" text="← 上一节：第一个程序与项目结构" animation="none" size="small"
          class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-1-4-operators'" text="下一节：运算符与表达式 →" animation="none" size="small"
          class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "变量声明与 var 类型推断" },
  { id: "sec-2", name: "值类型 vs 引用类型" },
  { id: "sec-3", name: "整型家族" },
  { id: "sec-4", name: "浮点与 decimal" },
  { id: "sec-5", name: "bool 与 char" },
  { id: "sec-6", name: "const 与 readonly" },
  { id: "sec-7", name: "默认值" },
  { id: "sec-8", name: "类型转换" },
  { id: "sec-9", name: "装箱与拆箱" },
  { id: "sec-10", name: "字符串基础" },
  { id: "sec-11", name: "可空引用类型" },
  { id: "sec-12", name: "常见错误" },
  { id: "sec-13", name: "小结" },
]

const varInferenceCode = `// Program.cs — .NET 6+ 顶级语句
int level = 1;
var hp = 100;                 // 编译器推断为 int
var playerName = "Hero";      // 推断为 string
var speed = 3.5f;             // 字面量带 f 后缀 → float
var ratio = 3.5;              // 默认浮点字面量 → double
var price = 9.99m;            // 带 m 后缀 → decimal
var alive = true;             // bool
var tags = new string[] { "RPG", "Action" };

Console.WriteLine($"{playerName}: Lv.{level}, HP={hp}");
Console.WriteLine($"speed={speed} ({speed.GetType().Name})");
Console.WriteLine($"ratio={ratio} ({ratio.GetType().Name})");
Console.WriteLine($"price={price} ({price.GetType().Name})");
Console.WriteLine($"alive={alive}, tags={tags.Length}");

// var 不是动态类型！下面两行都会编译失败：
// hp = "一百";      // CS0029：无法将 string 隐式转换为 int
// var nothing;      // CS0818：隐式类型变量必须初始化`

const varInferenceOutput = `$ dotnet run
Hero: Lv.1, HP=100
speed=3.5 (Single)
ratio=3.5 (Double)
price=9.99 (Decimal)
alive=True, tags=2`

const valueRefCode = `// 值类型：赋值复制数据本身
int a = 10;
int b = a;
b = 20;
Console.WriteLine($"a={a}, b={b}"); // a=10, b=20

// 引用类型：赋值只复制引用（地址）
int[] arr1 = { 1, 2, 3 };
int[] arr2 = arr1;
arr2[0] = 99;
Console.WriteLine($"arr1[0]={arr1[0]}"); // arr1[0]=99
Console.WriteLine(ReferenceEquals(arr1, arr2)); // True（同一个对象）

// 想得到独立副本，必须显式克隆
int[] arr3 = (int[])arr1.Clone();
arr3[0] = 7;
Console.WriteLine($"arr1[0]={arr1[0]}, arr3[0]={arr3[0]}"); // arr1[0]=99, arr3[0]=7`

const valueRefOutput = `$ dotnet run
a=10, b=20
arr1[0]=99
True
arr1[0]=99, arr3[0]=7`

const integerCode = `int enemies = 1_000_000;            // 下划线只是视觉分隔符
uint frameMask = 0b1010_0101;       // 二进制字面量 → 165
int hexColor = 0xFF_AA_00;          // 十六进制字面量 → 16755200
long ticks = 638_000_000_000_000_000L; // L 后缀 → long
byte level = 255;                   // 0 ~ 255

Console.WriteLine(enemies);         // 1000000
Console.WriteLine(frameMask);       // 165
Console.WriteLine(hexColor);        // 16755200
Console.WriteLine(ticks);           // 638000000000000000
Console.WriteLine(level);           // 255
Console.WriteLine(int.MaxValue);    // 2147483647
Console.WriteLine(int.MinValue);    // -2147483648
Console.WriteLine(byte.MaxValue);   // 255`

const integerOutput = `$ dotnet run
1000000
165
16755200
638000000000000000
255
2147483647
-2147483648
255`

const floatDecimalCode = `double d1 = 0.1;
double d2 = 0.2;
Console.WriteLine(d1 + d2 == 0.3);                 // False
Console.WriteLine($"{d1 + d2:F17}");               // 0.30000000000000004
Console.WriteLine(Math.Abs(d1 + d2 - 0.3) < 1e-9); // True（浮点用容差比较）

decimal m1 = 0.1m;
decimal m2 = 0.2m;
Console.WriteLine(m1 + m2 == 0.3m);                // True

decimal price = 19.99m;
decimal tax = price * 0.13m;
Console.WriteLine(tax);                            // 2.5987
Console.WriteLine(tax.ToString("F2"));             // 2.60
Console.WriteLine(Math.Round(tax, 2));             // 2.60`

const floatDecimalOutput = `$ dotnet run
False
0.30000000000000004
True
True
2.5987
2.60
2.60`

const boolCharCode = `bool isOnline = true;
bool isBoss = false;
Console.WriteLine(isOnline && !isBoss); // True
// if (1) { }                          // 编译错误：int 不能隐式转为 bool

char rank = 'S';
char next = (char)(rank + 1);           // char 可参与整数运算
Console.WriteLine(rank);                // S
Console.WriteLine(next);                // T
Console.WriteLine((int)rank);           // 83

char newline = '\\n';
char tab = '\\t';
char nul = '\\0';
Console.WriteLine($"newline={(int)newline}, tab={(int)tab}, nul={(int)nul}");
// newline=10, tab=9, nul=0

Console.WriteLine($"转义示例: \\"引号\\" 和反斜杠 \\\\");
// 输出: 转义示例: "引号" 和反斜杠（末尾是一个反斜杠字符）`

const boolCharOutput = `$ dotnet run
True
S
T
83
newline=10, tab=9, nul=0
转义示例: "引号" 和反斜杠 \\
`

const constReadonlyCode = `const int MaxRetry = 3;              // 编译期常量
const string Prefix = "game";
// const DateTime Start = DateTime.Now; // 编译错误：不是编译期常量

var cfg = new AppConfig("production");
Console.WriteLine(AppConfig.Version); // 1.0.0
Console.WriteLine(cfg.Environment);   // production
Console.WriteLine(MaxRetry);          // 3
Console.WriteLine(Prefix);            // game

// cfg.Environment = "dev";      // 编译错误 CS0191：readonly 字段不可改
// AppConfig.Version = "2.0";    // 编译错误：const 常量不可改

class AppConfig
{
    public const string Version = "1.0.0";   // 隐式 static，通过类名访问
    public readonly string Environment;      // 运行期确定，每个实例一份

    public AppConfig(string env)
    {
        Environment = env;                   // ✅ readonly 可在构造函数赋值
    }
}`

const constReadonlyOutput = `$ dotnet run
1.0.0
production
3
game`

const defaultValueCode = `int count = default;           // 0
double ratio = default;        // 0
bool flag = default;           // false
char ch = default;             // 码点 0
decimal money = default;       // 0
string? title = default;       // null
int[] scores = new int[3];     // 数组元素全部为 0

Console.WriteLine(count);             // 0
Console.WriteLine(ratio);             // 0
Console.WriteLine(flag);              // False
Console.WriteLine((int)ch);           // 0
Console.WriteLine(money);             // 0
Console.WriteLine(title is null);     // True
Console.WriteLine(string.Join(",", scores)); // 0,0,0

// int unassigned;
// Console.WriteLine(unassigned); // 编译错误 CS0165：使用了未赋值的局部变量`

const defaultValueOutput = `$ dotnet run
0
0
False
0
0
True
0,0,0`

const conversionCode = `int i = 10;
long l = i;                   // 隐式：int → long（安全扩宽）
double d = i;                 // 隐式：int → double
Console.WriteLine($"{l}, {d}"); // 10, 10

double pi = 3.99;
int truncated = (int)pi;            // 显式：截断小数部分 → 3
int rounded = Convert.ToInt32(pi);  // 四舍五入 → 4
Console.WriteLine($"{truncated}, {rounded}"); // 3, 4

string input = "42";
int n1 = int.Parse(input);                 // 失败会抛 FormatException
bool ok = int.TryParse("abc", out int n2); // 不抛异常，n2 = 0
Console.WriteLine($"{n1}, {ok}, {n2}");    // 42, False, 0

long big = 3_000_000_000L;
int overflowed = unchecked((int)big);      // 收窄溢出：高位被截掉
Console.WriteLine(overflowed);             // -1294967296

Console.WriteLine((char)('A' + 2));        // C
Console.WriteLine((int)'A');               // 65`

const conversionOutput = `$ dotnet run
10, 10
3, 4
42, False, 0
-1294967296
C
65`

const boxingCode = `int damage = 42;
object boxed = damage;      // 装箱：在堆上复制一份值
damage = 99;                // 修改原变量不影响箱子
Console.WriteLine(boxed);   // 42

int back = (int)boxed;      // 拆箱：把箱子里的值复制出来
Console.WriteLine(back + 1); // 43

object boxedLong = 42L;     // 装箱的是 long
try
{
    int bad = (int)boxedLong;   // 拆箱类型必须完全匹配
    Console.WriteLine(bad);
}
catch (InvalidCastException)
{
    Console.WriteLine("拆箱失败：类型不匹配"); // 会执行
}

if (boxedLong is long value)    // 安全写法：先 is 检查
{
    Console.WriteLine(value + 1); // 43
}

var list = new List<int> { 1, 2, 3 }; // 泛型集合：全程无装箱
Console.WriteLine(list.Sum());        // 6`

const boxingOutput = `$ dotnet run
42
43
拆箱失败：类型不匹配
43
6`

const stringBasicCode = `string name = "Player";
string upper = name.ToUpper();
string path = @"C:\\data\\save.json";   // 逐字字符串：反斜杠不转义
string message = $"Hello, {name}! Path={path}";

Console.WriteLine(name);        // Player（原字符串不变）
Console.WriteLine(upper);       // PLAYER
Console.WriteLine(message);     // Hello, Player! Path=C:\\data\\save.json
Console.WriteLine(name.Length); // 6

string text = "a,b,c";
string[] parts = text.Split(',');
Console.WriteLine(string.Join(" | ", parts)); // a | b | c
Console.WriteLine(name == "Player");         // True：== 比较内容
Console.WriteLine(string.IsNullOrEmpty("")); // True
Console.WriteLine(string.IsNullOrWhiteSpace("   ")); // True

// string s = null;
// Console.WriteLine(s.Length); // NullReferenceException（运行时崩溃）`

const stringBasicOutput = `$ dotnet run
Player
PLAYER
Hello, Player! Path=C:\\data\\save.json
6
a | b | c
True
True
True`

const nullableCode = `string playerName = "Hero";   // 不应为 null
string? nickname = null;      // 可能为 null

Console.WriteLine(playerName.Length);     // 4
Console.WriteLine(nickname?.Length ?? 0); // 0
Console.WriteLine(nickname ?? "无昵称");  // 无昵称

if (nickname is not null)
{
    Console.WriteLine(nickname.Length);   // 此分支内编译器确认非空
}

// 开启 <Nullable>enable</Nullable>（新项目默认）后：
// string title = null;               // 警告 CS8600
// Console.WriteLine(nickname.Length); // 警告 CS8602：可能解引用 null

string forced = null!;  // ! 是我对编译器的保证，运行时依然是 null
Console.WriteLine(forced is null); // True：运行时它确实还是 null
// Console.WriteLine(forced.Length); // 编译不报警，运行时 NRE

int? maybeLevel = null;              // 值类型可空：Nullable<int>
Console.WriteLine(maybeLevel.HasValue); // False
Console.WriteLine(maybeLevel ?? 1);     // 1`

const nullableOutput = `$ dotnet run
4
0
无昵称
True
False
1`
</script>

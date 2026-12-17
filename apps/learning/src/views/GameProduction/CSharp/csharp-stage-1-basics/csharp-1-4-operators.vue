<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">运算符与表达式</h1>
          <p class="text-sm text-slate-500 mt-1">算术、逻辑、位运算、空合并、溢出检查与类型判断的完整地图</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第4节</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 算术运算符 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          算术运算符：整数除法是第一个坑
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          算术运算符有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">+</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">-</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">*</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">/</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">%</code>，
          以及一元正负号 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">+x</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">-x</code>。
          运算符的规则<strong>由操作数类型决定</strong>：两个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">int</code> 相除是整数除法，
          只要有一个是 <code>double</code> / <code>decimal</code> 才得到小数。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          记住三条规则：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>整数除法向零截断</strong>：<code>7 / 2 = 3</code>，<code>-7 / 2 = -3</code>（不是 -4，也不是向下取整）。</li>
          <li><strong>余数符号跟随被除数</strong>：<code>7 % 2 = 1</code>，<code>-7 % 2 = -1</code>。</li>
          <li><strong>类型提升</strong>：<code>int</code> 和 <code>double</code> 运算时，<code>int</code> 先提升为 <code>double</code> 再算。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="arithmeticCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="arithmeticOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>+</code> 还被 <code>string</code> 重载为拼接，被 <code>char</code>/<code>int</code> 用于算术提升：
          <code>'A' + 1</code> 的结果是 <code>int</code> 66，不是 char。想让结果还是字符，必须显式转回
          <code>(char)('A' + 1)</code>。这体现了 C# 的「小整数类型参与运算会先提升为 int」规则。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 只有一种 <code>number</code>（double），所以 <code>7 / 2</code> 直接是 <code>3.5</code>；到了 C# 写
            <code>int / int</code> 很容易忘记截断，得到 3。另外 JS 里 <code>"a" + 1</code> 会隐式把数字变字符串，
            C# 的 <code>"a" + 1</code> 也会拼接，但 <code>1 + "a"</code> 在 JS 是 <code>"1a"</code>、在 C# 同样是 <code>"1a"</code>；
            真正危险的是把 JS 的隐式数值转换习惯带过来——C# 的 <code>"1" + 2</code> 是字符串拼接而不是加法，
            做加法前要先 <code>int.Parse</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的整数除法同样向零截断、余数符号跟随被除数，这块和 C# 完全一致。差别在于：Go
            <strong>不允许不同类型的数值直接运算</strong>（<code>int + int64</code> 编译失败，必须显式转换），
            而 C# 会把 <code>int</code> 隐式提升为 <code>long</code>/<code>double</code>；Go 也不支持运算符重载，
            C# 的自定义类型可以重载 <code>+</code>（比如向量相加）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            计算平均值、百分比、比例时，务必先转成浮点或 decimal：
            <code>int avg = total / count;</code> 会悄悄丢掉小数；正确写法是
            <code>double avg = (double)total / count;</code> 或 <code>decimal avg = (decimal)total / count;</code>。
            另外 <code>x / 0</code> 对整数会抛 <code>DivideByZeroException</code>，对 <code>double</code> 则得到
            <code>Infinity</code>，做除法前先校验除数。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>取模 <code>%</code> 在游戏里非常常用：<code>frame % 60 == 0</code>
            表示每 60 帧触发一次逻辑；<code>index % length</code> 可以让索引循环回绕（轮播图、循环队列）。
            注意负数取模结果是负的，需要循环索引时先保证操作数为正。
          </p>
        </aside>
      </section>

      <!-- 2. 赋值运算符 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          赋值运算符与复合赋值
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          赋值运算符 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">=</code>
          本身就是表达式，它的值是赋进去的值，所以可以链式赋值。复合赋值
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">+=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">-=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">*=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">/=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">%=</code> 以及位运算复合
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&amp;=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">|=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">^=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&lt;&lt;=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&gt;&gt;=</code>
          只是「计算 + 写回左边」的简写。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          复合赋值有两个容易忽略的细节：<strong>右侧整体先求值</strong>（所以 <code>x += 2 * 3</code> 是 <code>x + 6</code>），
          以及<strong>结果会自动转回左侧类型</strong>（<code>byte b = 1; b += 5;</code> 能编译，而
          <code>b = b + 5;</code> 因为 <code>b + 5</code> 是 <code>int</code> 会编译失败）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="assignCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="assignOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          命名参数 / 属性初始化里常见的 <code>count++</code> 也可以写成 <code>count += 1</code>，两者语义等价（在单独成句时）。
          复合赋值还保证左侧表达式<strong>只求值一次</strong>：<code>GetList()[i++] += 1</code> 里的
          <code>i++</code> 只执行一次，而手写 <code>GetList()[i++] = GetList()[i++] + 1</code> 会执行两次。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 也有 <code>+=</code>、<code>*=</code> 等复合赋值，但 JS 不检查类型：<code>let x = "1"; x += 2;</code> 得到
            <code>"12"</code>。C# 的 <code>+=</code> 依然受类型约束，<code>int x = 1; x += "2";</code> 直接编译失败。
            另外 TS 开发者熟悉的 <code>??=</code> 在 C# 里也存在，第 11 节会讲到。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 同样是 <code>x += y</code>，而且也不允许隐式窄化。但在 Go 里没有「复合赋值自动转回左侧类型」这层宽容——
            变量类型必须和运算结果类型一致；在 C# 里要留意 <code>byte += int</code> 虽然能编译，但结果超出 byte 范围时仍会回绕，
            这和直接强转一样危险。
          </p>
        </aside>
      </section>

      <!-- 3. 自增自减 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          自增与自减：++ / -- 的前世今生
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">++x</code>（前缀）先把变量加 1，再返回<strong>加完后的值</strong>；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">x++</code>（后缀）先返回<strong>原来的值</strong>，再把变量加 1。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">--</code> 同理。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">执行流程拆解 <code>int a = i++;</code>：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>把 <code>i</code> 当前的值（比如 5）复制一份作为表达式结果。</li>
          <li>把 <code>i</code> 自增为 6。</li>
          <li>把刚才保存的旧值 5 赋给 <code>a</code>。</li>
          <li>如果写的是 <code>int b = ++i;</code>，则先自增、再用新值，顺序反过来。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="incDecCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="incDecOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          最常见的实战组合是数组下标：<code>arr[idx++] = value</code> 表示「用当前下标写入，然后下标前进一位」；
          解析字符时 <code>while (pos &lt; s.Length) { char c = s[pos++]; ... }</code> 也非常顺手。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            不要在同一个表达式里对同一个变量多次自增，例如 <code>int x = 1; int y = x++ + ++x;</code>——
            C# 的求值顺序虽然比 C 明确，但这种写法可读性极差、评审必被拒。另外 <code>++</code> 不能用于
            <code>const</code>、<code>readonly</code> 字段或字面量（<code>5++</code> 编译错误）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 的 <code>i++</code> / <code>++i</code> 语义和 C# 完全一致，连经典面试题都一样。但 JS 允许
            <code>i++</code> 出现在任意表达式里，C# 虽然也允许，却更鼓励把自增单独成句；前端熟悉的
            <code>for (let i = 0; i &lt; n; i++)</code> 在 C# 里就是 <code>for (int i = 0; i &lt; n; i++)</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 把自增/自减设计成了<strong>语句而不是表达式</strong>：只能写 <code>i++</code>，不能写
            <code>a := i++</code>，也不支持 <code>++i</code>。所以 Go 开发者初到 C# 很容易忘记
            <code>for (int i = 0; i &lt; n; i++)</code> 里 <code>i++</code> 是表达式、以及后缀返回旧值的语义。
            写 Go 风格循环时，可以优先用 C# 的 <code>for (int i = 0; i &lt; arr.Length; i++)</code> 或 <code>foreach</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>现代 C# 遍历集合首选 <code>foreach (var item in list)</code>，
            需要下标时再用 <code>for</code>。自增/自减在 >95% 的场景下单独成句（<code>i++;</code>），
            把前后缀差异藏进复合表达式只会增加阅读成本。
          </p>
        </aside>
      </section>

      <!-- 4. 比较与逻辑运算符 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          比较运算符与逻辑运算符
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          比较运算符 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">==</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">!=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&lt;</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&gt;</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&lt;=</code>、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&gt;=</code>
          的结果永远是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">bool</code>，可以直接放进
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">if</code> / <code>while</code>。
          逻辑运算符有
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">!</code>（非）、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&amp;&amp;</code>（短路与）、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">||</code>（短路或）、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">^</code>（异或）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否短路</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">&amp;&amp;</td><td class="px-4 py-2 border border-slate-200">逻辑与：两边都 true 才 true</td><td class="px-4 py-2 border border-slate-200 font-medium">是</td><td class="px-4 py-2 border border-slate-200">判空后再访问：<code>obj != null &amp;&amp; obj.Ok</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">||</td><td class="px-4 py-2 border border-slate-200">逻辑或：一边 true 就 true</td><td class="px-4 py-2 border border-slate-200 font-medium">是</td><td class="px-4 py-2 border border-slate-200">默认值兜底、命中即返回</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">&amp;</td><td class="px-4 py-2 border border-slate-200">非短路逻辑与</td><td class="px-4 py-2 border border-slate-200">否</td><td class="px-4 py-2 border border-slate-200">极少数需要强制求值两边的场景</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">|</td><td class="px-4 py-2 border border-slate-200">非短路逻辑或</td><td class="px-4 py-2 border border-slate-200">否</td><td class="px-4 py-2 border border-slate-200">同上，业务代码几乎不用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">^</td><td class="px-4 py-2 border border-slate-200">逻辑异或：两边不同才 true</td><td class="px-4 py-2 border border-slate-200">否</td><td class="px-4 py-2 border border-slate-200">互斥条件、「只允许其一」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">!</td><td class="px-4 py-2 border border-slate-200">取反</td><td class="px-4 py-2 border border-slate-200">—</td><td class="px-4 py-2 border border-slate-200">条件取反、<code>!list.Contains(x)</code></td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="logicCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="logicOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意 <code>string</code> 的 <code>==</code> 被重载为<strong>比较内容</strong>，这是 C# 和很多语言不同的贴心设计；
          而普通 <code>class</code> 的 <code>==</code> 默认比较引用，除非类型重载了 <code>operator ==</code>。
          <code>ReferenceEquals(a, b)</code> 则永远比较是不是同一个对象。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            两个坑：① 浮点数别用 <code>==</code>，用容差比较；② 自定义 <code>class</code> 没重载
            <code>==</code> 时，两个内容完全相同的对象 <code>a == b</code> 也可能是 <code>false</code>——业务里判断「值相等」请用
            <code>record</code> 或重写 <code>Equals</code> / <code>==</code>。<code>string</code> 是个例外，它已经重载好了。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 有 <code>==</code>（隐式类型转换）和 <code>===</code>（严格相等），而 C# 的 <code>==</code> 相当于 JS 的
            <code>===</code>：不同类型直接编译不通过，不会把 <code>"1"</code> 和 <code>1</code> 判等。所以 C# 没有
            <code>===</code>，也不需要。不过 C# 的字符串 <code>==</code> 比较内容，JS 的字符串也是比较内容，这点一致。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>==</code> 只允许可比较类型（comparable），且不会隐式转换；不同的是 Go 的 <code>==</code>
            对结构体是逐字段比较，而 C# 的结构体默认 <code>==</code> 需要你自己重载（record struct 例外，自动按值比较）。
            在 Go 后端用 <code>switch</code> / <code>if</code> 判断接口类型的习惯，到 C# 对应的是 <code>is</code> / <code>switch</code> 模式匹配。
          </p>
        </aside>
      </section>

      <!-- 5. 短路求值 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          短路求值：&amp;&amp; 与 || 的执行顺序
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          短路求值是逻辑运算符最重要的行为：<code>a &amp;&amp; b</code> 如果左边是 <code>false</code>，右边<strong>根本不会执行</strong>；
          <code>a || b</code> 如果左边是 <code>true</code>，右边也不会执行。求值顺序<strong>严格从左到右</strong>。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">执行流程：<code>input is not null &amp;&amp; input.Length &gt; 0</code></p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>先算左边 <code>input is not null</code>。</li>
          <li>如果 <code>input</code> 为 null，左边为 false，整个 <code>&amp;&amp;</code> 直接得 false，<strong>跳过</strong> <code>input.Length</code>，避免空引用。</li>
          <li>如果 <code>input</code> 非 null，左边为 true，才继续算右边 <code>input.Length &gt; 0</code>。</li>
          <li>最终结果 = 右边的 bool 结果。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="shortCircuitCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="shortCircuitOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          另外注意：<code>??</code> 也是短路的——左边非 null 时，右边的兜底表达式完全不会被求值。
          <code>?. </code> 同样短路：<code>a?.B?.C</code> 链上任意一环为 null，后面全部跳过并返回 null。
          这些短路的共同价值是：<strong>在安全的前提下避免不必要的计算和副作用</strong>。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            短路求值就像一组串联和并联的电灯开关：<code>&amp;&amp;</code> 是<strong>串联</strong>——只要有一个开关关着，整条电路就不通，
            后面的开关检查了也没意义；<code>||</code> 是<strong>并联</strong>——只要有一个开关是开的，灯就亮了，不必再检查其他支路。
            电路不会因为「结果已经确定」就继续耗电，程序也跳过右侧表达式。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 的 <code>&amp;&amp;</code> / <code>||</code> 短路规则与 C# 完全相同（只是 JS 会返回操作数本身而不是 bool，
            C# 的 <code>&amp;&amp;</code> / <code>||</code> 专门用于 bool 运算）。前端常见的
            <code>user &amp;&amp; user.name</code> 在 C# 里对应 <code>user is not null &amp;&amp; user.Name != ...</code>；
            React 里用 <code>&amp;&amp;</code> 做条件渲染的直觉，在 C# 里就是「先判空再访问」的防御式写法。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>&amp;&amp;</code> / <code>||</code> 同样短路、同样从左到右，所以 <code>if p != nil &amp;&amp; *p &gt; 0</code>
            在 Go 和 C#（<code>p != null &amp;&amp; p.Value &gt; 0</code>）里都是标准防御写法。Go 没有 <code>??</code>，
            遇到可空指针时只能写 <code>if p != nil</code>，C# 的 <code>?.</code> 和 <code>??</code> 相当于把这类样板代码内置成了运算符。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            不要把<strong>有副作用</strong>的表达式放在短路右侧当作「一定会执行」：比如
            <code>ok &amp;&amp; SaveToDatabase()</code>，当 <code>ok</code> 为 false 时保存不会发生；
            反过来 <code>ok || SaveToDatabase()</code> 当 <code>ok</code> 为 true 时也不会保存。逻辑运算符不是流程控制，
            需要「总是执行某动作」请用独立的 <code>if</code> 语句。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            把「更便宜、更能决定结果」的条件放左边（如 <code>is not null</code>、<code>enabled</code> 标记），
            把「依赖左边成立才能安全执行」的条件放右边；避免在逻辑表达式里做赋值/修改状态的操作，让短路行为纯粹且可预测。
          </p>
        </aside>
      </section>

      <!-- 6. 位运算 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          位运算：权限、标志位与二进制技巧
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          整数在内存里是二进制位。位运算符直接操作这些位：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&amp;</code> 按位与、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">|</code> 按位或、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">^</code> 按位异或、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">~</code> 按位取反、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&lt;&lt;</code> 左移、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&gt;&gt;</code> 算术右移、
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">&gt;&gt;&gt;</code> 无符号右移（C# 11 / .NET 7+）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">规则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">a &amp; b</td><td class="px-4 py-2 border border-slate-200">两边都为 1 才为 1</td><td class="px-4 py-2 border border-slate-200">检查某一位是否存在</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">a | b</td><td class="px-4 py-2 border border-slate-200">有一边为 1 就为 1</td><td class="px-4 py-2 border border-slate-200">合并/设置多个标志位</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">a ^ b</td><td class="px-4 py-2 border border-slate-200">两边不同才为 1</td><td class="px-4 py-2 border border-slate-200">切换开关、简单加密/校验</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">~a</td><td class="px-4 py-2 border border-slate-200">0/1 全部反过来</td><td class="px-4 py-2 border border-slate-200">配合 &amp; 清除某一位</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">a &lt;&lt; n</td><td class="px-4 py-2 border border-slate-200">左移 n 位，低位补 0</td><td class="px-4 py-2 border border-slate-200">乘以 2^n、生成标志位常量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">a &gt;&gt; n</td><td class="px-4 py-2 border border-slate-200">右移 n 位，有符号数高位补符号位</td><td class="px-4 py-2 border border-slate-200">除以 2^n（向下取整）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">a &gt;&gt;&gt; n</td><td class="px-4 py-2 border border-slate-200">右移 n 位，高位总是补 0</td><td class="px-4 py-2 border border-slate-200">无符号右移、哈希/编解码</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          最经典的实战是<strong>权限位（bit flags）</strong>：给每种权限分配二进制里的一位，用 <code>|</code> 组合、用
          <code>&amp;</code> 检查、用 <code>&amp; ~</code> 移除。这样 1 个 <code>int</code> 就能表达 32 种权限，比一堆 bool 字段紧凑得多。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="bitwiseCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="bitwiseOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            权限位就像一把<strong>多齿钥匙</strong>：钥匙上有 4 个齿（读 / 写 / 改 / 删），每个齿对应二进制的一位。
            <code>perm | CanDelete</code> 是在钥匙上锉出一个新齿；<code>perm &amp; CanWrite</code> 是拿着当前钥匙去比对「写」那个齿在不在；
            <code>perm &amp; ~CanWrite</code> 是把「写」这个齿锉平。检查权限就是「齿位对齐后看结果是否为 0」。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 也有 <code>&amp; | ^ ~ &lt;&lt; &gt;&gt; &gt;&gt;&gt;</code>，但 JS 位运算会先把操作数转成 <strong>32 位有符号整数</strong>，
            超过 32 位的数会失真；C# 的位运算宽度跟随类型（<code>int</code> 32 位、<code>long</code> 64 位、<code>byte</code> 提升到 <code>int</code>）。
            前端用权限枚举/位掩码的写法（如 <code>props &amp; 1</code>）搬到 C# 完全通用。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的位运算和 C# 几乎一样，但符号不同：Go 的按位取反是一元 <code>^x</code>（没有 <code>~</code>），
            异或也是 <code>^</code>，还有一个清除位运算符 <code>&amp;^</code>（等价于 C# 的 <code>x &amp; ~y</code>）；
            Go 没有 <code>&gt;&gt;&gt;</code>，它用无符号类型 <code>uint</code> 做逻辑右移。权限模型在 Go 后端常见于
            用户角色/权限位、Linux 文件权限（<code>0644</code>），在 C# 里可以直接对照迁移。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            ① 位运算优先级低于 <code>==</code>，检查标志位<strong>必须加括号</strong>：写
            <code>(flags &amp; 2) != 0</code>，不要写 <code>flags &amp; 2 != 0</code>（编译错误或逻辑错）。
            ② <code>&gt;&gt;&gt;</code> 是 C# 11 才引入的，老项目（.NET 6）里不可用，需先转 <code>uint</code> 再右移。
            ③ 负数右移 <code>&gt;&gt;</code> 是算术右移（补 1），别拿它当无符号除法。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            业务里表达一组权限/状态时，优先定义 <code>[Flags] enum</code> 而不是裸 <code>int</code>：
            权限名可读、IDE 有提示、可以用 <code>ToString()</code> 自动拼出权限列表，同时保留位运算的能力。
          </p>
        </aside>
      </section>

      <!-- 7. 三元运算符 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          条件（三元）运算符 ?:
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">条件 ? 真值 : 假值</code>
          是 C# 里唯一的<strong>三目运算符</strong>，结果是一个表达式，可以直接赋给变量、作为参数或嵌在更大的表达式里。
          注意条件必须是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">bool</code>，不会像 JS 那样做 truthy 判断。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三元运算符是<strong>右结合</strong>的：<code>a ? x : b ? y : z</code> 等价于 <code>a ? x : (b ? y : z)</code>，
          所以可以写链式分级，但超过两层就建议改用 <code>if/else</code> 或 <code>switch</code> 表达式了。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="ternaryCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="ternaryOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          三元运算符两个分支的类型要能「统一」：例如 <code>cond ? 1 : 2.5</code> 的结果类型是 <code>double</code>（1 提升为 1.0）；
          C# 9 以后还支持目标类型推导（target-typed conditional），<code>int? x = cond ? null : 1;</code> 也能通过。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            语法和 JS / TS 完全相同，<code>score &gt;= 60 ? "及格" : "不及格"</code> 可以直接照搬。
            唯一区别是 C# 的判断条件必须是 bool，<code>count ? "有" : "无"</code> 在 JS 合法、在 C# 编译失败，
            要写成 <code>count &gt; 0 ? "有" : "无"</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go <strong>没有三元运算符</strong>，只能写 <code>var label string; if cond { label = "A" } else { label = "B" }</code>，
            或者封装一个小函数。这也是 Go 社区「显式优于隐式」的体现。C# 里可以放心用三元，但复杂分支（尤其带副作用/多行逻辑）仍建议用
            <code>if</code> 或 <code>switch</code> 表达式。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            别用三元运算符做副作用或嵌套过深：<code>cond ? DoA() : DoB()</code> 如果两个方法都有副作用，调试和日志会很难追踪；
            三层以上的链式三元可读性断崖下跌，改用 <code>switch</code> 表达式（C# 8+）更清晰：
            <code>level switch { &gt;= 10 =&gt; "高", &gt;= 5 =&gt; "中", _ =&gt; "新" }</code>。
          </p>
        </aside>
      </section>

      <!-- 8. 运算符优先级 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          运算符优先级与结合性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当多个运算符出现在同一个表达式里，C# 按<strong>优先级</strong>决定先算谁，同优先级按<strong>结合性</strong>决定从左还是从右算。
          不需要死记整张表——记住「算术 &gt; 移位 &gt; 比较 &gt; 相等 &gt; 位与 &gt; 异或 &gt; 位或 &gt; 逻辑与 &gt; 逻辑或 &gt; 空合并 &gt; 三元 &gt; 赋值」，
          并在不确定时<strong>加括号</strong>。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优先级（高 → 低）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结合性</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">1</td><td class="px-4 py-2 border border-slate-200 font-mono">x.Member、f()、a[i]、x++、x--、new、typeof、nameof</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">2</td><td class="px-4 py-2 border border-slate-200 font-mono">+x、-x、!x、~x、++x、--x、(T)x、await</td><td class="px-4 py-2 border border-slate-200">右</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">3</td><td class="px-4 py-2 border border-slate-200 font-mono">* / %</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">4</td><td class="px-4 py-2 border border-slate-200 font-mono">+ -</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">5</td><td class="px-4 py-2 border border-slate-200 font-mono">&lt;&lt; &gt;&gt; &gt;&gt;&gt;</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">6</td><td class="px-4 py-2 border border-slate-200 font-mono">&lt; &gt; &lt;= &gt;=、is、as</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">7</td><td class="px-4 py-2 border border-slate-200 font-mono">== !=</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">8</td><td class="px-4 py-2 border border-slate-200 font-mono">&amp;（按位与）</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">9</td><td class="px-4 py-2 border border-slate-200 font-mono">^（按位异或）</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">10</td><td class="px-4 py-2 border border-slate-200 font-mono">|（按位或）</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">11</td><td class="px-4 py-2 border border-slate-200 font-mono">&amp;&amp;</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">12</td><td class="px-4 py-2 border border-slate-200 font-mono">||</td><td class="px-4 py-2 border border-slate-200">左</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">13</td><td class="px-4 py-2 border border-slate-200 font-mono">??</td><td class="px-4 py-2 border border-slate-200">右</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">14</td><td class="px-4 py-2 border border-slate-200 font-mono">条件 ? :</td><td class="px-4 py-2 border border-slate-200">右</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">15</td><td class="px-4 py-2 border border-slate-200 font-mono">= += -= *= /= %= &amp;= |= ^= &lt;&lt;= &gt;&gt;=、=&gt;（lambda）</td><td class="px-4 py-2 border border-slate-200">右</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="precedenceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="precedenceOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            最经典的优先级陷阱：<code>flags &amp; mask == 0</code>。因为 <code>==</code> 优先级高于按位 <code>&amp;</code>，
            它会被解析成 <code>flags &amp; (mask == 0)</code>，于是 <code>int</code> 和 <code>bool</code> 做按位与会直接编译报错。
            正确写法永远是 <code>(flags &amp; mask) == 0</code>。同理位运算参与比较时，<strong>给位运算套括号</strong>是最省心的习惯。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 的运算符优先级表与 C# 大体一致（乘除 &gt; 加减 &gt; 移位 &gt; 比较 &gt; 相等 &gt; 位与 &gt; 异或 &gt; 位或 &gt; &amp;&amp; &gt; || &gt; ?: &gt; 赋值）。
            JS 里让人头疼的 <code>a ?? b || c</code> 混用，在 C# 里同样要加括号避免歧义；JS 的 <code>&amp;&amp;</code>/<code>||</code>
            返回操作数，而 C# 返回 bool，这也让 C# 的表达式类型更可预测。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的优先级只有 5 层，而且把 <code>&amp;</code>、<code>&lt;&lt;</code> 放在乘法同级，把 <code>|</code>、<code>^</code>
            放在加法同级；C# 则更接近 C 传统，<code>&amp;</code> 在比较之后。特别提醒：Go 写 <code>flags &amp; mask == 0</code>
            同样会因优先级踩坑，所以两边团队都建议——位运算比较统一加括号。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>评审代码时看到混合了 <code>&amp;&amp; || ?? ?:</code> 的长表达式，
            第一反应是拆成带名字的 bool 变量（<code>bool hasAccess = ...;</code>）。好的代码<strong>不是靠背优先级</strong>，
            而是让读者一眼看懂求值顺序。
          </p>
        </aside>
      </section>

      <!-- 9. checked/unchecked 与溢出 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          checked / unchecked 与整数溢出
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          整数用固定位数存储（<code>int</code> 32 位）。超过能表示的范围就叫<strong>溢出</strong>。C# 对整型溢出有两种模式：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>unchecked（默认）</strong>：结果按补码<strong>回绕</strong>，比如 <code>int.MaxValue + 1</code> 变成 <code>int.MinValue</code>（-2147483648），不抛异常、静默出错。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>checked</strong>：溢出时抛 <code>OverflowException</code>，把静默错误变成显式异常。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          可以局部使用：<code>checked(a + b)</code> 表达式，或 <code>checked { ... }</code> 代码块；也可以在项目级别把
          <code>&lt;CheckForOverflowUnderflow&gt;true&lt;/CheckForOverflowUnderflow&gt;</code> 写进 <code>.csproj</code> 让整个项目默认开启检查。
          另外，<strong>常量表达式</strong>在编译期就会检查溢出（编译错误），所以下面的运行时演示都用变量而不是字面量直接相加。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">回绕执行流程 <code>unchecked(max + 1)</code>：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>max</code> 的 32 位是 <code>0111...1111</code>（最高位 0，其余全 1）。</li>
          <li>加 1 后变成 <code>1000...0000</code>。</li>
          <li>按补码解释，最高位 1 表示负数，这个位模式正是 <code>int.MinValue</code>。</li>
          <li>unchecked 模式不检查，直接得到 -2147483648；checked 模式在这里抛 <code>OverflowException</code>。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="overflowCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="overflowOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          三种数字类型的溢出行为不同，值得记牢：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>整型</strong>：默认回绕，<code>checked</code> 抛异常。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>decimal</strong>：<strong>总是</strong>检查溢出，不受 checked/unchecked 影响，溢出必抛 <code>OverflowException</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>float / double</strong>：溢出得到 <code>Infinity</code>，下溢得到 0 或次正规数，从不抛异常。</span>
          </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            unchecked 的溢出就像<strong>汽车里程表</strong>走到 999999 后「啪」地跳回 000000——仪表没坏、也不报警，
            但你知道真实的行驶里程早就超过一百万了。checked 则像出纳在记账时发现「金额超过账本上限」立刻停下来喊人核对：
            虽然打断了流程，但避免了账面 silently 变成错误数字。金融/库存/ ID 计算这类不能错的场景，宁可停下来抛异常。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的整数溢出<strong>永远</strong>是静默回绕，没有 checked 模式；Go 也没有内置的溢出异常机制。要防溢出，
            Go 后端通常用 <code>math/bits</code> 做检测、用 <code>int64</code> 扩宽，或 <code>math/big.Int</code> 做任意精度运算。
            C# 至少提供了 <code>checked</code> 和 <code>OverflowException</code>；做订单金额、库存扣减、积分乘法时，别把 C# 的默认回绕当「不会出事」。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>checked</code> 只管整型，<strong>不覆盖</strong> <code>decimal</code>（它自己总会检查）和浮点数（得到 Infinity 而不抛异常）。
            另外，<code>checked</code> 对非整型运算、<code>++</code>/<code>--</code> 是生效的，但需要包裹在包含该运算的语句/表达式上，
            别以为在方法上加一句注释就生效了。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            涉及金钱/库存/经验值/ID 累加的服务开启 <code>&lt;CheckForOverflowUnderflow&gt;true&lt;/CheckForOverflowUnderflow&gt;</code>，
            或在关键计算外用 <code>checked { }</code>；能用更大类型（<code>long</code>、<code>decimal</code>）从源头避免溢出就优先用；
            写 <code>unchecked</code> 时一定是<strong>有意为之</strong>（例如哈希算法依赖回绕），并写注释说明。
          </p>
        </aside>
      </section>

      <!-- 10. is / as / typeof -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          类型运算符：is / as / typeof
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 提供三个用于处理类型的运算符/关键字：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">is</code>：类型测试，返回 bool；还能直接声明模式变量（<code>x is string s</code>），并且支持常量/关系/逻辑模式（<code>x is not null</code>、<code>x is &gt;= 10</code>）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">as</code>：尝试引用转换，成功返回转换后的引用，失败返回 <code>null</code>，<strong>不抛异常</strong>。只能用于引用类型/可空类型，不能用于普通值类型。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">typeof</code>：在编译期取得 <code>System.Type</code> 对象，如 <code>typeof(int)</code>、<code>typeof(List&lt;string&gt;)</code>；与 <code>GetType()</code>（运行期实际类型）配套使用。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="typeOpsCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="typeOpsOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>is</code> 还可以和 <code>switch</code> 表达式配合，写成带 <code>when</code> 条件的分支判断；
          这比一连串 <code>if (x is int) ... else if (x is string) ...</code> 更清晰，也是现代 C# 处理多态数据、消息类型的常用手法。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="typePatternSwitchCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="typePatternSwitchOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            C# 的 <code>is</code> 同时干了 JS 的 <code>typeof</code> + <code>instanceof</code> 的活（<code>x is string</code> 类似
            <code>typeof x === "string"</code>，<code>x is Dog</code> 类似 <code>x instanceof Dog</code>）。特别容易混淆的是
            <code>as</code>：TS 的 <code>value as string</code> 是编译期类型断言，运行时什么都不做；C# 的
            <code>value as string</code> 是<strong>运行时安全转换</strong>，失败返回 null。名字一样，语义完全不同。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            C# 的 <code>x is string s</code> 对应 Go 的类型断言 <code>s, ok := x.(string)</code>——都是「检查 + 取值」一步完成、失败走另一分支；
            C# 的 <code>x as string</code> 则像只取值的 <code>s, _ := x.(string)</code>（失败得到零值 null）。Go 的
            <code>switch v := x.(type)</code> 类型分支对应 C# 的 <code>switch</code> 模式匹配。Go 的 <code>reflect.TypeOf(x)</code>
            对应 C# 的 <code>x.GetType()</code>，但 C# 还能在编译期写 <code>typeof(int)</code>，写错类型名编译就报错。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>as</code> 失败返回 null，如果紧接着就访问成员（<code>(obj as string).Length</code>）会抛 NRE；
            好习惯是 <code>if (obj is string s) { ... }</code>，编译器会自动确认 <code>s</code> 非空。
            另外 <code>is</code> 判断的是「是否兼容」（子类/实现接口都算），而 <code>GetType() == typeof(Base)</code> 要求精确类型——
            做多态判断用 <code>is</code>，需要严格区分具体类型时才用 <code>GetType()</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            优先用模式匹配 <code>if (x is string s)</code>，避免 <code>if (x is string) { var s = (string)x; }</code> 这种「检查 + 强转」的重复；
            <code>as</code> 仅在「转换失败返回 null 是合理分支」时使用（比如可选的能力接口 <code>var canSave = entity as ISavable;</code>），
            并且马上判空。
          </p>
        </aside>
      </section>

      <!-- 11. 空合并 ?? 与 ??= -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          空合并运算符 ?? 与 ??=
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">a ?? b</code>：如果 <code>a</code> 不是
          <code>null</code>，返回 <code>a</code> 的值；否则返回 <code>b</code>。它<strong>只判 null</strong>，空字符串 <code>""</code>、
          数字 <code>0</code>、<code>false</code> 都算「有值」，不会被替换。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-sm font-mono">a ??= b</code>：如果 <code>a</code> 当前是
          <code>null</code>，就把 <code>b</code> 赋给 <code>a</code>，然后返回最终结果；否则什么都不做。它是
          <strong>右结合</strong>且<strong>短路</strong>的。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这两个运算符同时适用于可空值类型（<code>int?</code>）和可空引用类型（<code>string?</code>）。和空条件运算符
          <code>?.</code> 组合，是 C# 里处理「可能没有的值」最地道的方式。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">执行流程 <code>player ??= "Guest";</code>：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>读取 <code>player</code> 的当前值。</li>
          <li>如果是 <code>null</code>，求值右侧 <code>"Guest"</code> 并赋值给 <code>player</code>，表达式结果为 <code>"Guest"</code>。</li>
          <li>如果不是 <code>null</code>，<strong>不评估右侧、不赋值</strong>，表达式结果就是原值。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="coalesceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="coalesceOutput" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS/TS 的 <code>??</code> 和 <code>??=</code> 与 C# 语义完全一致：<code>null ?? "x"</code> 得 "x"，
            <code>"" ?? "x"</code> 得 ""；<code>obj ??= defaultObj</code> 是同一个模式（ES2021 引入）。
            区别是 JS 的 <code>??</code> 还会对 <code>undefined</code> 生效、C# 只有 <code>null</code> 一种「空」；
            C# 里可选链 <code>?.</code>、空合并 <code>??</code>、空合并赋值 <code>??=</code> 是一整套配套工具，和 TS 一脉相承。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 没有 <code>??</code> / <code>??=</code>，只能写 <code>if s == nil { s = &amp;defaultValue }</code> 或封装
            <code>func Or[T any](v *T, def T) T</code> 之类的工具；也因此 Go 后端里「取指针值」经常出现一串 nil 判空。
            C# 的 <code>??</code> 可以直接把「空则取默认」写成表达式，读起来更接近业务语义。注意 Go 的字符串零值 <code>""</code>
            不是 nil，到了 C# 要区分「null」「空串」「空白串」三种状态。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>??</code> <strong>不会</strong>兜底空字符串或 0：接口返回 <code>""</code> 时 <code>name ?? "匿名"</code> 仍然是空串。
            若要「null 或空串都替换」，用 <code>string.IsNullOrEmpty(name) ? "匿名" : name</code>（或
            <code>string.IsNullOrWhiteSpace</code>）。另外 <code>??</code> 优先级低于 <code>||</code>、<code>&amp;&amp;</code>，
            混合使用时加括号。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            读取配置/缓存时用 <code>value ??= LoadDefault();</code> 实现「懒加载默认值」，既简洁又保证只加载一次；
            返回可能缺失的数据时，在方法签名上标明 <code>string?</code> 并在调用方用 <code>??</code> 给出明确兜底，别把 null 往下游传。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>链式兜底可以写 <code>a ?? b ?? c ?? "最终默认"</code>（右结合），
            但链太长说明数据来源不清晰，建议拆成有名字的变量或单独的配置解析函数。
          </p>
        </aside>
      </section>

      <!-- 12. 表达式与语句 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          表达式与语句：C# 程序的两个基本单位
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>表达式（Expression）</strong>会计算出一个值：<code>1 + 2</code>、<code>user.Name</code>、<code>x &gt; 0</code>、
          <code>a ? b : c</code>、<code>list.Where(x =&gt; x &gt; 0)</code> 都是表达式。
          <strong>语句（Statement）</strong>是执行的动作：变量声明、赋值、方法调用、<code>if</code>、<code>for</code>、<code>return</code>、
          <code>using</code> 等。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键规则：<strong>C# 的语句不能随便当表达式用，表达式也不能随便单独成句</strong>。
          单独一行的 <code>total * 2;</code> 会报编译错误 <code>CS0201</code>，因为计算结果没人用也没有副作用。
          只有「赋值、方法调用、<code>++</code>/<code>--</code>、<code>await</code>、<code>new</code> 对象创建」这类表达式可以用作语句。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="expressionStatementCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="expressionStatementOutput" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          现代 C# 越来越鼓励「表达式化」：方法可以用 <code>=&gt;</code> 写成表达式体成员，<code>switch</code> 可以是表达式
          （<code>switch</code> expression），对象初始化器、集合表达式、lambda 都是表达式。这让代码更短、更少临时变量，
          但「语句」依然负责流程控制，两者分工明确。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            JS 里 <code>if</code>、<code>for</code> 是语句，<code>a ? b : c</code>、<code>=&gt;</code> 是表达式，这和 C# 一致；
            不同的是 JS 允许 <code>a &amp;&amp; doSomething()</code> 这种「表达式当语句」的写法，C# 要求方法调用本身就可以是表达式语句，
            所以 <code>doSomething()</code> 直接写即可；此外 C# 的 <code>if (x = 5)</code> 会编译失败（int 不能当 bool），
            JS 的 <code>if (x = 5)</code> 却是合法的（赋值后为 5 是 truthy）——C# 帮你挡住了一个经典 bug。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>if</code> / <code>for</code> 同样是语句，Go 没有三元运算符，也没有 C# 的 <code>switch</code> 表达式；
            但 Go 的 <code>if x := f(); x &gt; 0 { ... }</code> 把初始化语句嵌进 <code>if</code> 里，是 Go 特有的紧凑写法，
            C# 对应的是在 <code>if</code> 前先声明变量或使用模式匹配。另外 Go 的函数体只能是一个个语句，
            而 C# 的表达式体成员 <code>=&gt;</code> 可以让简单方法直接返回一个表达式值。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            把表达式结果忽略掉是编译错误（CS0201），例如 <code>list.Contains(x);</code>、<code>a + b;</code>。
            <code>list.Contains(x)</code> 有副作用吗？没有，所以编译器拦下你。相反，<code>list.Add(x);</code> 返回 void，但它是方法调用，
            所以可以单独成句。如果确实想显式丢弃返回值，用 <code>_ = Compute();</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>区分「表达式」和「语句」的能力，在写 LINQ、lambda、
            表达式树和单元测试断言时会不断用到：凡是能<strong>放在 <code>return</code> 后面、赋给变量</strong>的，就是表达式；
            只负责控制流程的 <code>if</code>、<code>for</code>、<code>try</code> 是语句。
          </p>
        </aside>
      </section>

      <!-- 13. 常见错误 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span>
          常见错误与避坑清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          运算符相关的 bug 往往很隐蔽，因为代码<strong>能编译、也能跑</strong>，只是结果不对。下面是最常踩的几类：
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
                <td class="px-4 py-2 border border-slate-200"><code>int avg = sum / count;</code></td>
                <td class="px-4 py-2 border border-slate-200">整数除法丢小数</td>
                <td class="px-4 py-2 border border-slate-200"><code>(double)sum / count</code> 或 <code>(decimal)sum / count</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>flags &amp; 2 != 0</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>!=</code> 先于 <code>&amp;</code>，编译错误</td>
                <td class="px-4 py-2 border border-slate-200"><code>(flags &amp; 2) != 0</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>if (a == 0.1 + 0.2)</code></td>
                <td class="px-4 py-2 border border-slate-200">浮点精度误差，永远 false</td>
                <td class="px-4 py-2 border border-slate-200">金额用 decimal；浮点用容差比较</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>int x = a * b;</code> 大数相乘</td>
                <td class="px-4 py-2 border border-slate-200">默认 unchecked 静默回绕</td>
                <td class="px-4 py-2 border border-slate-200"><code>checked(a * b)</code> 或先转 <code>long</code> / <code>decimal</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>(obj as string).Length</code></td>
                <td class="px-4 py-2 border border-slate-200">转换失败返回 null，NRE</td>
                <td class="px-4 py-2 border border-slate-200"><code>if (obj is string s) Use(s.Length);</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ok &amp;&amp; Save()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>ok</code> 为 false 时 Save 不执行，副作用被跳过</td>
                <td class="px-4 py-2 border border-slate-200"><code>if (ok) Save();</code> 流程控制用语句</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>name ?? "匿名"</code>（name 为 ""）</td>
                <td class="px-4 py-2 border border-slate-200"><code>??</code> 只判 null，空串仍返回 ""</td>
                <td class="px-4 py-2 border border-slate-200"><code>string.IsNullOrEmpty(name) ? "匿名" : name</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>arr[i++] = arr[i++] * 2</code></td>
                <td class="px-4 py-2 border border-slate-200">同一变量多次自增，结果依赖求值顺序，极难读</td>
                <td class="px-4 py-2 border border-slate-200">拆成多行：先取下标，再计算，再写回</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>bool ok = obj != null &amp; obj.Ready;</code></td>
                <td class="px-4 py-2 border border-slate-200">用了非短路 <code>&amp;</code>，null 时仍访问右边</td>
                <td class="px-4 py-2 border border-slate-200"><code>obj != null &amp;&amp; obj.Ready</code> 或 <code>obj?.Ready == true</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>if (count ? true : false)</code></td>
                <td class="px-4 py-2 border border-slate-200">条件不是 bool，编译错误</td>
                <td class="px-4 py-2 border border-slate-200"><code>if (count &gt; 0)</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            特别提防「看起来对、其实错」的三兄弟：<code>/</code>（整数除法）、<code>&amp;</code> 的优先级、unchecked 溢出。
            它们都不会抛异常、不会给警告，只会在特定数据下算出离谱结果。写测试时专门准备一个「边界数据」用例：
            除不尽、标志位检查、接近 <code>int.MaxValue</code> 的数值。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>读别人的 C# 代码时，如果看到一段复杂的位运算或三目链，
            先把它拆成「逐运算符加括号」的形式，再对照第 8 节的优先级表——绝大多数「玄学 bug」都是优先级/求值顺序造成的。
          </p>
        </aside>
      </section>

      <!-- 14. 小结 -->
      <section id="sec-14" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">14</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>算术</strong>：整数除法向零截断、余数跟随被除数；要小数先转 <code>double</code>/<code>decimal</code>；<code>char</code> 参与运算会提升为 <code>int</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>赋值</strong>：复合赋值自动转回左侧类型、左侧只求值一次；结果仍受类型约束。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>自增自减</strong>：前缀先加后取值，后缀先取值后加；别在同一表达式里对同一变量多次自增。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>比较与逻辑</strong>：<code>bool</code> 严格、没有 truthy；<code>string ==</code> 比较内容，普通 class 默认比较引用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>短路求值</strong>：<code>&amp;&amp;</code> 左边 false 跳过右边，<code>||</code> 左边 true 跳过右边，<code>??</code> 左边非 null 跳过右边；副作用别放短路右侧。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>位运算</strong>：权限位用 <code>|</code> 合并、<code>&amp;</code> 检查、<code>&amp; ~</code> 清除；比较必须加括号；C# 11 有 <code>&gt;&gt;&gt;</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>优先级</strong>：算术 &gt; 移位 &gt; 比较 &gt; 相等 &gt; 位运算 &gt; 逻辑 &gt; 空合并 &gt; 三元 &gt; 赋值；不确定就加括号。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>溢出</strong>：整型默认 unchecked 回绕，<code>checked</code> 抛 <code>OverflowException</code>；<code>decimal</code> 总会检查；浮点得到 Infinity。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>类型判断</strong>：<code>is</code> 安全测试 + 模式变量，<code>as</code> 失败返回 null，<code>typeof</code> 取编译期类型对象；优先模式匹配。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>空合并</strong>：<code>??</code> 提供默认值、<code>??=</code> 空时赋值；只判 null，不判空串/0。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>表达式 vs 语句</strong>：表达式产出值，语句执行动作；无用的纯表达式不能单独成句（CS0201）。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">判断权限位</td><td class="px-4 py-2 border border-slate-200"><code>if ((perm &amp; CanWrite) != 0) ...</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">安全判空后取属性</td><td class="px-4 py-2 border border-slate-200"><code>if (user is not null &amp;&amp; user.IsActive)</code> 或 <code>user?.IsActive == true</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">给默认值</td><td class="px-4 py-2 border border-slate-200"><code>value ??= ComputeDefault();</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">类型分支处理</td><td class="px-4 py-2 border border-slate-200"><code>x switch { string s =&gt; ..., int n =&gt; ..., _ =&gt; ... }</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">关键数值运算防溢出</td><td class="px-4 py-2 border border-slate-200"><code>checked(a * b)</code> 或提前扩宽为 <code>long</code> / <code>decimal</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">简单二选一</td><td class="px-4 py-2 border border-slate-200"><code>cond ? a : b</code>，两层以上改用 <code>switch</code> 表达式或 <code>if</code></td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          下一节我们会专门深入 <code>string</code>：插值字符串、格式化、逐字/原始字符串、<code>StringBuilder</code> 与常用字符串 API。
        </p>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'csharp-1-3-variables-types'" text="← 上一节：变量、常量与数据类型" animation="none" size="small"
          class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-1-5-strings'" text="下一节：字符串与插值 →" animation="none" size="small"
          class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "算术运算符" },
  { id: "sec-2", name: "赋值运算符" },
  { id: "sec-3", name: "自增与自减" },
  { id: "sec-4", name: "比较与逻辑" },
  { id: "sec-5", name: "短路求值" },
  { id: "sec-6", name: "位运算" },
  { id: "sec-7", name: "三元运算符" },
  { id: "sec-8", name: "运算符优先级" },
  { id: "sec-9", name: "checked 与溢出" },
  { id: "sec-10", name: "is / as / typeof" },
  { id: "sec-11", name: "空合并 ?? 与 ??=" },
  { id: "sec-12", name: "表达式与语句" },
  { id: "sec-13", name: "常见错误" },
  { id: "sec-14", name: "小结" },
]

const arithmeticCode = `int items = 7;
int party = 2;
int perPlayer = items / party;          // 整数除法：向零截断
int leftover = items % party;           // 余数
double exact = items / (double)party;   // 先转 double 再除

Console.WriteLine(perPlayer);   // 3
Console.WriteLine(leftover);    // 1
Console.WriteLine(exact);       // 3.5
Console.WriteLine(-7 / 2);      // -3（向零截断，不是 -4）
Console.WriteLine(-7 % 2);      // -1（余数符号跟随被除数）
Console.WriteLine(7 / 2.0);     // 3.5（int 被提升为 double）

int hp = 100;
hp = -hp;                       // 一元负号
Console.WriteLine(hp);          // -100

string job = "Warrior" + " / " + "Tank";
Console.WriteLine(job);         // Warrior / Tank

char c = 'A';
Console.WriteLine(c + 1);       // 66（char 提升为 int）
Console.WriteLine((char)(c + 1)); // B（再显式转回 char）`

const arithmeticOutput = `$ dotnet run
3
1
3.5
-3
-1
3.5
-100
Warrior / Tank
66
B`

const assignCode = `int hp = 100;
hp -= 25;          // 75
hp *= 2;           // 150
hp /= 5;           // 30
hp %= 7;           // 2
Console.WriteLine(hp); // 2

int x = 10;
x += 2 * 3;        // 右侧整体先算：x = x + (2 * 3)
Console.WriteLine(x); // 16

byte step = 1;
step += 5;         // 等价于 step = (byte)(step + 5)，自动转回 byte
Console.WriteLine(step); // 6
// byte bad = step + 1; // 编译错误：int 不能隐式转 byte
byte good = (byte)(step + 1);
Console.WriteLine(good); // 7

string name = "Hero";
name += " Lv.1";   // 字符串复合拼接
Console.WriteLine(name); // Hero Lv.1

int mask = 0b1100;
mask &= 0b1010;    // 1100 & 1010 = 1000
mask |= 0b0001;    // 1000 | 0001 = 1001
mask ^= 0b0011;    // 1001 ^ 0011 = 1010
Console.WriteLine(mask); // 10`

const assignOutput = `$ dotnet run
2
16
6
7
Hero Lv.1
10`

const incDecCode = `int i = 5;
int a = i++;   // 先返回旧值 5，再 i 变 6
int b = ++i;   // 先 i 变 7，再返回新值 7
Console.WriteLine($"i={i}, a={a}, b={b}"); // i=7, a=5, b=7

int j = 10;
int c = j--;
int d = --j;
Console.WriteLine($"j={j}, c={c}, d={d}"); // j=8, c=10, d=8

int[] arr = { 1, 2, 3 };
int idx = 0;
arr[idx++] = 99;   // 先按 idx=0 定位，再 idx 自增为 1
Console.WriteLine($"{string.Join(",", arr)}, idx={idx}"); // 99,2,3, idx=1

for (int k = 0; k < 3; k++)
{
    Console.Write(k);
}
Console.WriteLine(); // 012`

const incDecOutput = `$ dotnet run
i=7, a=5, b=7
j=8, c=10, d=8
99,2,3, idx=1
012`

const logicCode = `string s1 = "abc";
string s2 = new string(new[] { 'a', 'b', 'c' });
Console.WriteLine(s1 == s2);                // True：string 的 == 比较内容
Console.WriteLine(ReferenceEquals(s1, s2)); // False：不是同一个对象

int a = 5, b = 8;
Console.WriteLine(a < b);      // True
Console.WriteLine(a >= b);     // False
Console.WriteLine(a != b);     // True
Console.WriteLine(!(a == b));  // True

bool hasKey = true;
bool hasCard = false;
Console.WriteLine(hasKey && hasCard); // False（逻辑与）
Console.WriteLine(hasKey || hasCard); // True（逻辑或）
Console.WriteLine(hasKey ^ hasCard);  // True（异或：两边不同才为真）

Console.WriteLine(hasKey & hasCard);  // False（非短路与）
Console.WriteLine(hasKey | hasCard);  // True（非短路或）`

const logicOutput = `$ dotnet run
True
False
True
False
True
True
False
True
True
False
True`

const shortCircuitCode = `int calls = 0;

bool AlwaysTrue()
{
    calls++;
    return true;
}

string? input = null;
bool ok = input is not null && input.Length > 0;
Console.WriteLine($"ok={ok}, calls={calls}"); // ok=False, calls=0

bool ok2 = AlwaysTrue() || AlwaysTrue();
Console.WriteLine($"ok2={ok2}, calls={calls}"); // ok2=True, calls=1

bool ok3 = AlwaysTrue() & AlwaysTrue();   // 非短路：左右都会执行
Console.WriteLine($"ok3={ok3}, calls={calls}"); // ok3=True, calls=3

// ?? 也是短路的：左侧非 null 时，右侧不会求值
int fallbackCalls = 0;
string Fallback()
{
    fallbackCalls++;
    return "fallback";
}

string? cached = "hit";
Console.WriteLine(cached ?? Fallback()); // hit
Console.WriteLine(fallbackCalls);        // 0

string? missing = null;
Console.WriteLine(missing ?? Fallback()); // fallback
Console.WriteLine(fallbackCalls);         // 1`

const shortCircuitOutput = `$ dotnet run
ok=False, calls=0
ok2=True, calls=1
ok3=True, calls=3
hit
0
fallback
1`

const bitwiseCode = `const int CanRead = 1 << 0;    // 0001 = 1
const int CanWrite = 1 << 1;   // 0010 = 2
const int CanDelete = 1 << 2;  // 0100 = 4

int perm = CanRead | CanWrite;                 // 合并权限
Console.WriteLine(perm);                       // 3
Console.WriteLine((perm & CanWrite) != 0);     // True（检查某一位）
perm |= CanDelete;                             // 加权限：3 | 4 = 7
Console.WriteLine(perm);                       // 7
perm &= ~CanWrite;                             // 去权限：7 & ~2 = 5
Console.WriteLine(perm);                       // 5
Console.WriteLine(Convert.ToString(perm, 2).PadLeft(3, '0')); // 101

Console.WriteLine(perm << 1);   // 10（左移一位约等于乘 2）
Console.WriteLine(perm >> 1);   // 2（右移一位约等于除 2）

int neg = -8;
Console.WriteLine(neg >> 1);    // -4（有符号右移保留符号位）
Console.WriteLine(neg >>> 1);   // 2147483644（C# 11 无符号右移，高位补 0）

int a = 0b1010;
int b = 0b1100;
Console.WriteLine(Convert.ToString(~a & 0b1111, 2).PadLeft(4, '0')); // 0101
Console.WriteLine(a ^ b);       // 6（异或：不同为 1）`

const bitwiseOutput = `$ dotnet run
3
True
7
5
101
10
2
-4
2147483644
0101
6`

const ternaryCode = `int score = 82;
string grade = score >= 90 ? "A" : score >= 75 ? "B" : "C";
Console.WriteLine(grade); // B

bool isVip = true;
int price = 100;
int finalPrice = isVip ? price - 20 : price;
Console.WriteLine(finalPrice); // 80

int level = 3;
string unlock = level >= 5 ? "解锁终极技能" : "等级不足";
Console.WriteLine(unlock); // 等级不足`

const ternaryOutput = `$ dotnet run
B
80
等级不足`

const precedenceCode = `Console.WriteLine(2 + 3 * 4);          // 14
Console.WriteLine((2 + 3) * 4);        // 20
Console.WriteLine(10 - 4 - 3);         // 3（左结合）
Console.WriteLine(2 * 3 % 4);          // 2（同优先级左结合：6 % 4）

bool inRange = 1 + 2 * 3 == 7 && 4 > 2;
Console.WriteLine(inRange);            // True

int flags = 1 | 2;
// bool bad = flags & 2 != 0;          // 编译错误：解析成 flags & (2 != 0)
bool good = (flags & 2) != 0;          // ✅ 位运算比较必须加括号
Console.WriteLine(good);               // True

int a, b, c;
a = b = c = 5;                         // 赋值右结合：c=5 → b=5 → a=5
Console.WriteLine($"{a},{b},{c}");     // 5,5,5

int x = 10;
x += 2 * 3;                            // x = 10 + (2 * 3)
Console.WriteLine(x);                  // 16

int? maybe = null;
int max = maybe ?? 10 + 5;             // ?? 低于 +：null ?? (10 + 5) → 15
Console.WriteLine(max);                // 15`

const precedenceOutput = `$ dotnet run
14
20
3
2
True
True
5,5,5
16
15`

const overflowCode = `int max = int.MaxValue;
int wrapped = unchecked(max + 1);
Console.WriteLine(wrapped); // -2147483648（二进制回绕）

try
{
    checked
    {
        int boom = max + 1;
        Console.WriteLine(boom); // 不会执行到
    }
}
catch (OverflowException)
{
    Console.WriteLine("checked 捕获到溢出"); // checked 捕获到溢出
}

long bigger = (long)max + 1;   // 先扩宽到 long 再计算，不溢出
Console.WriteLine(bigger);     // 2147483648

int multiplied = unchecked(100_000 * 100_000);
Console.WriteLine(multiplied); // 1410065408

decimal wallet = decimal.MaxValue;
try
{
    decimal over = wallet + 1m;   // decimal 始终检查溢出，与 checked 无关
    Console.WriteLine(over);
}
catch (OverflowException)
{
    Console.WriteLine("decimal 溢出抛异常"); // decimal 溢出抛异常
}

double one = 1.0;
double zero = 0.0;
double inf = one / zero;              // 浮点不抛异常
Console.WriteLine(double.IsInfinity(inf)); // True`

const overflowOutput = `$ dotnet run
-2147483648
checked 捕获到溢出
2147483648
1410065408
decimal 溢出抛异常
True`

const typeOpsCode = `object payload = "score:100";
if (payload is string text && text.StartsWith("score:"))
{
    Console.WriteLine(text[6..]); // 100
}

object? maybeNumber = 42;
if (maybeNumber is int number)
{
    Console.WriteLine(number + 1); // 43
}

int? safeNumber = maybeNumber as int?;
Console.WriteLine(safeNumber ?? -1); // 42

object obj = "hello";
string? asString = obj as string;
Console.WriteLine(asString is not null); // True

object other = 123;
string? failed = other as string;
Console.WriteLine(failed is null); // True（as 失败返回 null，不抛异常）

Console.WriteLine(typeof(int).FullName);           // System.Int32
Console.WriteLine(obj.GetType() == typeof(string)); // True
Console.WriteLine(obj is string);                  // True
Console.WriteLine(obj is null);                    // False

object level = 12;
if (level is int lv and >= 10)
{
    Console.WriteLine($"高段位: {lv}"); // 高段位: 12
}`

const typeOpsOutput = `$ dotnet run
100
43
42
True
True
System.Int32
True
True
False
高段位: 12`

const typePatternSwitchCode = `object?[] events = { 12, "login", 3.5, null };
foreach (object? e in events)
{
    string desc = e switch
    {
        int n when n >= 10 => $"高等级事件 {n}",
        int n => $"普通整数事件 {n}",
        string s => $"文本事件：{s}",
        double d => $"小数事件：{d}",
        null => "空事件",
        _ => "未知事件"
    };
    Console.WriteLine(desc);
}

// 关系模式与逻辑模式
int tickets = 0;
string state = tickets is > 0 ? "可入场" : "无票";
Console.WriteLine(state); // 无票`

const typePatternSwitchOutput = `$ dotnet run
高等级事件 12
文本事件：login
小数事件：3.5
空事件
无票`

const coalesceCode = `// 可空引用类型：?? 提供默认值
string? player = null;
Console.WriteLine(player ?? "匿名玩家"); // 匿名玩家

// ??= 仅在左侧为 null 时赋值
player ??= "Guest";
Console.WriteLine(player); // Guest
player ??= "Other";        // 已经不是 null，不赋值
Console.WriteLine(player); // Guest

// 可空值类型也可以用
int? retry = null;
Console.WriteLine(retry ?? 3); // 3
int? port = 8080;
Console.WriteLine(port ?? 3000); // 8080

// 与 ?. 组合：空条件访问 + 空合并
string? nick = null;
Console.WriteLine(nick?.ToUpper() ?? "GUEST"); // GUEST

// 空字符串不是 null！?? 不会兜底空串
string empty = "";
Console.WriteLine((empty ?? "fallback") == "fallback"); // False

// 短路：左侧非 null 时，右侧表达式不会求值
int fallbackCalls = 0;
string Fallback()
{
    fallbackCalls++;
    return "fallback";
}

string? cached = "hit";
Console.WriteLine(cached ?? Fallback()); // hit
Console.WriteLine(fallbackCalls);        // 0

string? missing = null;
Console.WriteLine(missing ?? Fallback()); // fallback
Console.WriteLine(fallbackCalls);         // 1`

const coalesceOutput = `$ dotnet run
匿名玩家
Guest
Guest
3
8080
GUEST
False
hit
0
fallback
1`

const expressionStatementCode = `int total = 0;                  // 声明语句
total += 5;                     // 表达式语句（赋值也是表达式）
int doubled = total * 2;        // 声明语句：右边 total * 2 是表达式
Console.WriteLine(doubled);     // 10

// total * 2;                  // 编译错误 CS0201：结果没被使用又没有副作用
// total == 5;                 // 编译错误 CS0201：比较结果没被使用

bool ready = total > 3 && total < 10;
string label = ready ? "就绪" : "等待";   // 条件运算符是表达式
Console.WriteLine(label);       // 就绪

Func<int, int> inc = x => x + 1;          // lambda 是表达式
Console.WriteLine(inc(doubled));         // 11

int complex = (2 + 3) * (4 - 1) % 5 + (ready ? 1 : 0);
Console.WriteLine(complex);     // 1`

const expressionStatementOutput = `$ dotnet run
10
就绪
11
1`
</script>

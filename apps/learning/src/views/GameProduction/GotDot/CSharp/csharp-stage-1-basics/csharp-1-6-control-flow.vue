<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🔀 条件与循环</h1>
          <p class="text-sm text-slate-500 mt-1">if/else、switch 语句与 switch 表达式（模式匹配入门）、for/foreach/while/do-while、break/continue/goto</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第6节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 总览 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          控制流：让程序会“做选择”和“重复劳动”
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          到目前为止，代码都是一行接一行顺序执行的。真实后端程序需要根据条件走不同分支（鉴权通过/拒绝、状态码 200/404）、
          对集合做遍历（处理每个订单、每条消息）、在满足条件时提前退出。
          本节覆盖 C# 全部基本控制流语句，并重点介绍现代 C# 推荐的 <strong>switch 表达式</strong>——它把分支判断写成返回值，
          配合模式匹配让代码又短又安全。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语句</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">解决什么问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时选它</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>if / else if / else</code></td><td class="px-4 py-2 border border-slate-200">二选一或多区间判断</td><td class="px-4 py-2 border border-slate-200">条件复杂、含逻辑组合、范围判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>switch</code> 语句</td><td class="px-4 py-2 border border-slate-200">按值分派并执行一段代码</td><td class="px-4 py-2 border border-slate-200">分支里有多个语句、需要共享 case</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>switch</code> 表达式</td><td class="px-4 py-2 border border-slate-200">按值/模式<strong>产出一个结果</strong></td><td class="px-4 py-2 border border-slate-200">每个分支都是表达式（首选）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>for</code></td><td class="px-4 py-2 border border-slate-200">已知次数的计数循环</td><td class="px-4 py-2 border border-slate-200">需要下标、需要自定义步长</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>foreach</code></td><td class="px-4 py-2 border border-slate-200">逐个访问集合元素</td><td class="px-4 py-2 border border-slate-200">遍历数组/List/字典，不需要下标</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>while</code></td><td class="px-4 py-2 border border-slate-200">条件为真就继续</td><td class="px-4 py-2 border border-slate-200">次数未知，如队列消费、二分查找</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>do ... while</code></td><td class="px-4 py-2 border border-slate-200">至少执行一次再判断</td><td class="px-4 py-2 border border-slate-200">菜单循环、重试至少一次</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            控制流就像<strong>工厂流水线上的调度员</strong>：<code>if</code> 是质检口“合格走左边，不合格走右边”；
            <code>switch</code> 是按包裹上贴的标签把货物分拣到不同通道；
            <code>for/foreach</code> 是传送带把每件货依次送过来；
            <code>break</code> 是紧急停车按钮，<code>continue</code> 是“这件跳过，看下一件”。
          </p>
        </aside>
      </section>

      <!-- 2. if / else -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          if / else if / else：条件分支
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 的 <code>if</code> 条件<strong>必须是 <code>bool</code> 类型</strong>，不存在 JS 那种“0、空串、null 自动当 false”的真值转换。
          这看起来啰嗦，但把大量隐式 bug 挡在编译期。逻辑运算符 <code>&amp;&amp;</code>（短路与）、<code>||</code>（短路或）、<code>!</code>（非）都可使用。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeIf" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>顺序敏感</strong>：<code>if / else if</code> 从上到下匹配第一个为真的分支；区间判断要把更严格的条件放前面（先 <code>&gt;= 90</code> 再 <code>&gt;= 80</code>）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>短路求值</strong>：<code>a &amp;&amp; b</code> 中 <code>a</code> 为 false 时不会计算 <code>b</code>；<code>a || b</code> 中 <code>a</code> 为 true 时不会计算 <code>b</code>。用于 <code>obj != null &amp;&amp; obj.Value &gt; 0</code> 这类判空。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>非短路版本</strong> <code>&amp;</code> / <code>|</code> 也存在（操作 bool 时两边都算），日常几乎不用，除非有副作用必须执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三元运算符</strong> <code>cond ? a : b</code> 适合简单的二选一赋值，条件复杂或分支多时用 <code>switch</code> 表达式或 <code>if</code> 更清晰。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code>if/else</code> 和 JS 完全一致；<code>?:</code> 三元运算符也一致；
            区别是 JS 里 <code>if ("")</code>、<code>if (0)</code> 为假，而 C# 写 <code>if (str)</code> 会直接编译报错（CS0029），
            必须明确写 <code>if (!string.IsNullOrEmpty(str))</code>——这帮你避免了 <code>"0"</code> 被当 truthy 一类含糊情况。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>if err != nil { return err }</code> 与 C# 的 <code>if (err != null)</code> 思路相同；
            但 Go 的 <code>if x := f(); x &gt; 0 {}</code> 支持初始化语句 + 条件，C# 没有这种 <code>if</code> 初始化语法（用普通赋值或模式匹配 <code>if (obj is { Count: &gt; 0 })</code> 代替）。
            另外 C# 的 <code>if</code> 必须带花括号风格统一，Go 也强制花括号，二者一致。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>if (x = 1)</code> 在 C# 里是<strong>编译错误</strong>（赋值结果不是 bool），不像 C 语言那样会悄悄变成“永远为真”。
            另外小心没有花括号的 <code>if / else</code> 造成 dangling else 错配——<strong>永远写花括号</strong>，即使只有一行。
          </p>
        </aside>
      </section>

      <!-- 3. switch 语句 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          switch 语句：按值分派
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          当同一个变量要和多个固定值比较时，<code>if / else if</code> 链会显得重复。传统 <code>switch</code> 语句把
          “比较值 → 执行语句”集中在一个结构里，清晰且有利于编译器优化。
          C# 的 <code>switch</code> 与 C/Go/JS 最大的不同：<strong>不允许隐式贯穿（fall-through）</strong>，
          每个非空 case 必须以 <code>break</code> / <code>return</code> / <code>goto case</code> / <code>throw</code> 结束，
          防止忘记写 break 导致的经典 bug。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSwitchStmt" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>多个 case 共享逻辑</strong>：叠放空 case（<code>case 1: case 2: ...</code>）是合法的，也是最常用的“贯穿”写法。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>忘记 break 会编译报错</strong>（CS0163），而不是运行时悄悄执行下一个分支。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong><code>goto case</code> / <code>goto default</code></strong>：显式跳转到同 switch 内另一个 case，适合“某个错误状态复用另一个分支处理”的场景。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>case 标签必须是编译期常量</strong>：变量或运行时计算的值不能写在 case 后（这种需求改用 switch 表达式 + when 或 if）。</span></li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            如果每个分支只是“算出一个值”，优先用下一节的 <strong>switch 表达式</strong>——更短、不会漏写 break、编译器还会检查是否覆盖所有情况。
            传统 <code>switch</code> 语句留给「分支里有多步语句或副作用」的场合。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code>switch</code> 天生<strong>默认不贯穿</strong>（需要贯穿要显式写 <code>fallthrough</code>），这一点 C# 和 Go 完全一致，
            而和 C/Java/JS 不同。Go 还允许 <code>switch x := f();</code> 带初始化与无表达式 switch（相当于 if/else-if 链），
            C# 则用 switch 表达式 + <code>when</code> 守卫来表达。
          </p>
        </aside>
      </section>

      <!-- 4. switch 表达式与模式匹配 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          switch 表达式与模式匹配入门
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 8 引入的 <strong>switch 表达式</strong>把“判断并返回值”写成一个表达式：
          <code>变量 switch { 模式 =&gt; 结果, ... }</code>。每个分支是<strong>模式</strong>而不是简单的等值 case，
          支持关系模式（<code>&gt;= 90</code>）、类型模式（<code>int n</code>）、元组模式（<code>(0, 0)</code>）、守卫条件（<code>when</code>）。
          这是 C# 现代写法里出镜率最高的特性之一，务必掌握。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSwitchExpr" title="Program.cs" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>先对 <code>switch</code> 前面的表达式求值一次，得到待匹配的值。</li>
          <li>从上到下依次尝试每个模式：关系模式比大小、类型模式做类型检查 + 变量绑定、元组模式逐项匹配。</li>
          <li>若某分支带 <code>when</code> 守卫，模式匹配成功后还要守卫条件为真才选中。</li>
          <li>选中第一个匹配分支，整个 <code>switch</code> 表达式的值就是 <code>=&gt;</code> 右侧的结果。</li>
          <li>如果没有任何分支匹配，且没有 <code>_</code> 兜底，运行时抛 <code>SwitchExpressionException</code>（编译器通常会给 CS8509 警告）。</li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">匹配的含义</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">常量模式</td><td class="px-4 py-2 border border-slate-200"><code>"START"</code>、<code>null</code></td><td class="px-4 py-2 border border-slate-200">等于该常量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">关系模式</td><td class="px-4 py-2 border border-slate-200"><code>&gt;= 90</code>、<code>&lt; 0</code></td><td class="px-4 py-2 border border-slate-200">与常量作比较</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">类型模式</td><td class="px-4 py-2 border border-slate-200"><code>int n</code>、<code>string s</code></td><td class="px-4 py-2 border border-slate-200">类型匹配，并绑定变量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">逻辑组合</td><td class="px-4 py-2 border border-slate-200"><code>and / or / not</code></td><td class="px-4 py-2 border border-slate-200">组合多个模式</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">元组模式</td><td class="px-4 py-2 border border-slate-200"><code>(&gt; 0, &lt; 0)</code></td><td class="px-4 py-2 border border-slate-200">分别匹配元组各项</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">丢弃模式</td><td class="px-4 py-2 border border-slate-200"><code>_</code></td><td class="px-4 py-2 border border-slate-200">任意值（兜底）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">守卫</td><td class="px-4 py-2 border border-slate-200"><code>int n when n &gt; 0</code></td><td class="px-4 py-2 border border-slate-200">模式之外再加条件</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            switch 表达式 ≈ JS 里用对象映射表做分派（<code>const map = { START: ..., STOP: ... }; map[cmd] ?? "未知"</code>），
            但 C# 能写范围、类型、元组甚至 <code>when</code> 条件；对 TS 的 <code>switch</code> 语句而言，
            switch 表达式相当于“带返回值的 switch + 穷尽性检查”，漏了分支编译器会提醒你。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            模式是<strong>从上到下按顺序</strong>匹配的：把 <code>_</code> 或宽泛的类型模式写在前面，后续分支就永远不会命中（编译器可能报 CS8510/不可达警告）。
            常见顺序是：<strong>特殊值 → 更窄的条件 → 更宽的条件 → <code>_</code> 兜底</strong>。
            另外类型模式对 <code>null</code> 不匹配（<code>null is int</code> 为 false），有可空值时要显式写 <code>null =&gt; ...</code>。
          </p>
        </aside>
      </section>

      <!-- 5. 四种循环 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          循环四件套：for / foreach / while / do-while
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 没有 Go 那种“只有 for 一种循环”的极简设计，而是保留了四种循环结构，各司其职：
          <code>for</code> 管计数、<code>foreach</code> 管遍历、<code>while</code> 管条件、<code>do-while</code> 管“至少一次”。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLoops" title="Program.cs" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">循环</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">执行次数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">退出条件检查时机</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>for</code></td><td class="px-4 py-2 border border-slate-200">已知或可计算</td><td class="px-4 py-2 border border-slate-200">每轮开始前</td><td class="px-4 py-2 border border-slate-200">0..n-1 遍历数组、九九乘法表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>foreach</code></td><td class="px-4 py-2 border border-slate-200">集合元素个数</td><td class="px-4 py-2 border border-slate-200">每轮开始前</td><td class="px-4 py-2 border border-slate-200">遍历 List/数组/字典</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>while</code></td><td class="px-4 py-2 border border-slate-200">0 次或多次</td><td class="px-4 py-2 border border-slate-200">每轮开始前</td><td class="px-4 py-2 border border-slate-200">队列消费、二分查找、读取流</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>do ... while</code></td><td class="px-4 py-2 border border-slate-200">至少 1 次</td><td class="px-4 py-2 border border-slate-200">每轮结束后</td><td class="px-4 py-2 border border-slate-200">菜单交互、先执行再校验</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>for 的三段式</strong>：<code>for (初始化; 条件; 迭代)</code> —— 初始化只执行一次；每轮先判断条件，为真执行循环体，再执行迭代语句。三段都可以省略（<code>for (;;)</code> 是死循环）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>for 的多个变量</strong>：<code>for (int i = 0, j = 10; i &lt; j; i++, j--)</code> 用逗号分隔，但类型只能写一次。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>foreach 是只读的</strong>：循环变量不能赋值（<code>fruit = "x"</code> 编译错误），也不能在遍历过程中 <code>Add/Remove</code> 集合，否则运行时抛 <code>InvalidOperationException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>do-while 末尾必须有分号</strong>：<code>} while (cond);</code> 漏分号是新手高频编译错误 CS1002。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>foreach 也能解构</strong>：遍历 <code>Dictionary&lt;K,V&gt;</code> 时写 <code>foreach (var (key, value) in dict)</code> 比 <code>KeyValuePair</code> 更清爽。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 只有 <code>for</code> 一种循环，但它有四种形态：<code>for i := 0; i &lt; n; i++</code>（≈ C# for）、
            <code>for i, v := range list</code>（≈ C# foreach，且同时给下标和值）、<code>for cond {}</code>（≈ C# while）、<code>for {}</code>（死循环）。
            Go 没有 do-while，惯用法是 <code>for { ...; if !cond { break } }</code>；C# 保留 do-while 更贴合“先做一次”的语义。
            另外 Go 的 <code>range</code> 遍历字典顺序随机，C# 的 <code>Dictionary</code> 当前实现按插入顺序枚举但同样不保证契约。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>while</code> 循环最常见的死循环原因是忘了推进变量：<code>while (i &lt; 10) { Console.WriteLine(i); }</code> 里 <code>i</code> 永远不变。
            <code>foreach</code> 遍历时删除元素也是经典坑——要删除请先收集到待删列表，遍历结束后再删，或者用 <code>list.RemoveAll(x =&gt; ...)</code> / 反向 <code>for</code>。
          </p>
        </aside>
      </section>

      <!-- 6. break / continue / goto -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          break / continue / goto：改变流程方向
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code>break</code> 立刻结束<strong>当前最内层</strong>循环或 switch；<code>continue</code> 跳过本轮剩余语句直接进入下一轮；
          <code>goto</code> 无条件跳到同一方法内的标签。三者都是“提前干预”工具，用得好能简化代码，滥用则会让流程难以追踪。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeJump" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>break 只跳一层</strong>：嵌套循环里要跳出外层，可用“标志位 + 外层条件”或 <code>goto</code>，或把搜索封装成方法后 <code>return</code>（最推荐）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>continue 在 while 里要小心</strong>：如果推进变量的语句写在循环体末尾，<code>continue</code> 会跳过它导致死循环；应把 <code>i++</code> 放在 <code>for</code> 的迭代段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>goto 的使用边界</strong>：只能跳到同一方法内的标签；不能跳进循环体内部、不能跳出 <code>try/finally</code> 的 finally 块。合理场景主要是「多层循环找到即退出」和「switch 的 goto case」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>更优雅的替代</strong>：搜索逻辑写成独立方法，命中即 <code>return</code>；或者用 LINQ 的 <code>FirstOrDefault</code>。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code>break</code> / <code>continue</code> 与 JS 完全一致，包括“<code>break</code> 只作用于最内层循环”。
            JS 有带标签的 <code>break label;</code> 可以直接跳出外层，C# 没有标签 break，而是用 <code>goto</code> 或标志位达到同样效果；
            另外 JS 的 <code>forEach</code> 回调里 <code>return</code> 只相当于 <code>continue</code>，C# 的 <code>foreach</code> 是语句，<code>return</code> 会真正退出整个方法。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            <code>goto</code> 像商场里的<strong>“直达电梯”</strong>：能瞬间到另一个指定楼层，但如果你在每个路口都靠电梯乱跳，别人根本看不懂你的路线。
            所以它只适合“明确找到目标就离开”这种一眼能看懂的场景；其余时候请走“楼梯”（方法拆分、循环条件）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            「在二维数组/集合里找元素，找到就停」的最佳写法是抽一个小方法用 <code>return</code> 退出，或者直接
            <code>list.FirstOrDefault(x =&gt; x == 5)</code>。标志位和 <code>goto</code> 作为次选，能用 return 就别用 goto。
          </p>
        </aside>
      </section>

      <!-- 7. 循环嵌套与集合遍历 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          循环嵌套与常见集合遍历
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          嵌套循环用于“对每个 A，再遍历所有 B”的笛卡尔积场景（生成矩阵、比对两份清单、枚举组合）。
          外层每走一步，内层都要完整跑一遍，所以总次数是各层次数的<strong>乘积</strong>——两层各 1000 次就是 100 万次，
          三层就可能是性能事故。下图总结常见集合在 C# 中的遍历方式与注意点：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">集合</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">遍历写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能否边遍历边修改</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200"><code>T[]</code> 数组</td><td class="px-4 py-2 border border-slate-200"><code>foreach</code> / <code>for i &lt; arr.Length</code></td><td class="px-4 py-2 border border-slate-200">用 for 可以改元素</td><td class="px-4 py-2 border border-slate-200">长度固定，性能最好</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>List&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code>foreach</code> / <code>for i &lt; list.Count</code></td><td class="px-4 py-2 border border-slate-200">否（抛 InvalidOperationException）</td><td class="px-4 py-2 border border-slate-200">删元素用 <code>RemoveAll</code> 或倒序 for</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>Dictionary&lt;K,V&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code>foreach (var (k, v) in dict)</code></td><td class="px-4 py-2 border border-slate-200">否</td><td class="px-4 py-2 border border-slate-200">枚举顺序非契约，勿依赖</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>HashSet&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code>foreach (var x in set)</code></td><td class="px-4 py-2 border border-slate-200">否</td><td class="px-4 py-2 border border-slate-200">无序，适合去重与存在性判断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200"><code>IEnumerable&lt;T&gt;</code></td><td class="px-4 py-2 border border-slate-200"><code>foreach</code></td><td class="px-4 py-2 border border-slate-200">延迟执行</td><td class="px-4 py-2 border border-slate-200">LINQ 惰性序列可被多次枚举，注意重复计算</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeNested" title="Program.cs" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            需要「遍历时删除」List 元素时，最常用的是 <code>list.RemoveAll(item =&gt; item.IsExpired)</code>（内部一次遍历完成）；
            或者在 <code>for (int i = list.Count - 1; i &gt;= 0; i--)</code> 中倒序删除——倒序删除不会影响尚未访问的下标。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>foreach</code> 遍历时调用 <code>list.Remove(x)</code> 会在下一轮 MoveNext 时抛出
            <code>InvalidOperationException: Collection was modified</code>——这是运行时异常，编译期不报错。
            另外 <code>for (int i = 0; i &lt;= arr.Length; i++)</code> 的 <code>&lt;=</code> 是经典越界错误，应为 <code>&lt;</code>。
          </p>
        </aside>
      </section>

      <!-- 8. 经典练习 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          经典练习：FizzBuzz 与九九乘法表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用两个面试/入门经典题检验循环 + 分支的组合运用。FizzBuzz 用<strong>元组模式 + switch 表达式</strong>写出来几乎没有嵌套 if；
          九九乘法表则展示<strong>嵌套 for</strong> 中内层上界随外层变化。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeFizzBuzz" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="codeFizzBuzzOut" title="📟 Terminal" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeTable" title="Program.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>FizzBuzz 的关键</strong>：先判断“同时被 3 和 5 整除”（15 的倍数）——若先判断 3 的倍数，15 会被错误输出成 Fizz。元组模式 <code>(i % 3, i % 5)</code> 天然把三种情况写成一眼能看懂的分支。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>九九乘法表的对称性</strong>：内层 <code>j &lt;= i</code>，所以第 i 行只有 i 列；<code>Console.Write</code> 不换行、每行结束用 <code>Console.WriteLine()</code> 换行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>格式化对齐</strong>：<code>{i * j,2}</code> 让结果右对齐占 2 列，避免 1 位数和 2 位数导致列错位。</span></li>
        </ul>
      </section>

      <!-- 9. 实战 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：命令分发器（循环 + switch + 集合）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端处理命令/消息时非常常见的模式：拿到一批指令，逐条执行，按动词分派。
          下面用 <code>foreach</code> 驱动、<code>switch</code> 语句分派、<code>Dictionary</code> 存状态，
          模拟一个迷你购物车。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeDispatcher" title="Program.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="codeDispatcherOut" title="📟 Terminal" />
        </div>

        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>foreach</code> 逐条取出指令字符串。</li>
          <li><code>Split(' ')</code> 拆成动词与参数，<code>switch</code> 按动词分派到对应业务分支。</li>
          <li><code>add</code> 分支用 <code>cart[item] = cart.GetValueOrDefault(item) + qty</code> 累加数量。</li>
          <li><code>list</code> 分支用 <code>string.Join</code> 把字典内容拼成一行输出。</li>
          <li><code>default</code> 兜底处理未知指令，保证程序不会因为一条坏指令中断整批处理。</li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这个分发器就像 Node.js 里处理 WebSocket 消息的 <code>switch (msg.type)</code> 或 Redux 的 reducer——
            前端常在 reducer 里用 <code>switch (action.type)</code>，C# 里如果每个 case 只是“返回新状态”，
            用 <code>action.Type switch { ... }</code> 表达式写法会更接近 Redux reducer 的纯函数风格。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            分派逻辑要给未知输入留 <code>default</code>/<code>_</code> 兜底并记录日志，不要静默忽略；
            循环处理批量数据时，单条失败尽量只影响单条（或明确整体回滚策略），避免一个异常打断整批。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误速查
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>switch 语句忘记 break</strong>：编译错误 CS0163，每个非空分支必须以 break/return/throw/goto 结束。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>switch 表达式漏了兜底分支</strong>：编译器给 CS8509 警告，运行时真遇到未覆盖值会抛 <code>SwitchExpressionException</code>。加上 <code>_ =&gt; ...</code> 或确保模式穷尽。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模式顺序写反</strong>：把 <code>int n</code> 写在 <code>int n when n &lt; 0</code> 前面，后面的特殊分支永远无法命中。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>foreach 中修改集合</strong>：抛 <code>InvalidOperationException</code>；用 <code>RemoveAll</code>、倒序 for 或先收集再删除。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>for 越界</strong>：<code>i &lt;= arr.Length</code> 应为 <code>i &lt; arr.Length</code>；空数组时 <code>0 &lt;= 0</code> 也会进循环一次。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>while 忘记推进变量</strong>：循环条件里的变量不变 → 死循环；写完 <code>while</code> 检查一下“条件最终会变假吗”。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>do-while 漏分号</strong>：<code>} while (cond)</code> 编译错误 CS1002。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在 while 里 continue 跳过计数器递增</strong>：<code>while (i &lt; 10) { if (bad) continue; i++; }</code> → 死循环。计数循环用 <code>for</code> 把递增放在迭代段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>以为 break 能跳出所有嵌套循环</strong>：它只结束最内层；需要跳出外层用 return / 标志位 / goto。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>if 条件写成赋值或非 bool</strong>：<code>if (x = 1)</code>、<code>if (str)</code> 都是编译错误；想判空写 <code>if (!string.IsNullOrEmpty(str))</code>。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
            <code>goto</code> 不能用来越过变量初始化进入作用域，也不能跳出 <code>try/finally</code> 的 finally 块；
            写 <code>goto</code> 前先想想能不能用独立的查找方法 + <code>return</code> 表达，后者通常更易测试、更易读。
          </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分支</strong>：条件必须是 bool；<code>if/else</code> 适合范围与逻辑组合；等值分派用 <code>switch</code>；返回值型分派首选 <strong>switch 表达式 + 模式匹配</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模式匹配入门</strong>：常量、关系（<code>&gt;= 90</code>）、类型（<code>int n</code>）、逻辑（<code>and/or/not</code>）、元组（<code>(0, 0)</code>）、丢弃（<code>_</code>）、守卫（<code>when</code>）；顺序从特殊到宽泛。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>循环</strong>：计数用 <code>for</code>，遍历集合用 <code>foreach</code>，条件驱动用 <code>while</code>，至少一次用 <code>do-while</code>；<code>foreach</code> 中不能改集合。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>流程控制</strong>：<code>break</code> 只跳最内层；<code>continue</code> 注意计数变量；<code>goto</code> 仅限同一方法内、谨慎使用，优先用 <code>return</code> 或标志位。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>嵌套</strong>：总执行次数是各层次数之积，留意性能；矩阵/笛卡尔积是典型场景。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>练习</strong>：FizzBuzz（元组模式 + switch 表达式）、九九乘法表（嵌套 for + 格式化对齐）、命令分发器（foreach + switch + Dictionary）。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节进入<strong>方法、参数与重载</strong>：把重复的逻辑封装成可复用函数，学习参数传递（值/引用/out/ref/params）、命名参数、默认值与方法重载。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'csharp-1-5-strings'" text="← 上一节：字符串与插值" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'csharp-1-7-methods'" text="下一节：方法、参数与重载 →" animation="none" size="small" class="p-0! text-cyan-600! font-medium! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "控制流总览" },
  { id: "sec-2", name: "if / else" },
  { id: "sec-3", name: "switch 语句" },
  { id: "sec-4", name: "switch 表达式与模式匹配" },
  { id: "sec-5", name: "循环四件套" },
  { id: "sec-6", name: "break / continue / goto" },
  { id: "sec-7", name: "循环嵌套与集合遍历" },
  { id: "sec-8", name: "经典练习" },
  { id: "sec-9", name: "实战：命令分发器" },
  { id: "sec-10", name: "常见错误" },
  { id: "sec-11", name: "小结" },
]

const codeIf = `// Program.cs
int score = 83;
string grade;

if (score >= 90)
{
    grade = "优秀";
}
else if (score >= 80)
{
    grade = "良好";
}
else if (score >= 60)
{
    grade = "及格";
}
else
{
    grade = "不及格";
}

Console.WriteLine($"分数 {score}：{grade}"); // 分数 83：良好

// 条件必须是 bool：C# 不会把数字/字符串隐式转成真假
// if (score) { }      // 编译错误 CS0029
// if (score = 1) { }  // 编译错误：赋值表达式不是 bool

// 逻辑运算符与短路
bool isVip = true;
int age = 17;
bool canEnter = (isVip || age >= 18) && score >= 60;
Console.WriteLine(canEnter); // True

// 短路：左边已决定结果时，右边不会执行，因此不会 NRE
string? name = null;
bool ok = name != null && name.Length > 3;
Console.WriteLine(ok); // False

// 三元运算符：简单二选一
string label = canEnter ? "允许进入" : "拒绝进入";
Console.WriteLine(label); // 允许进入`

const codeSwitchStmt = `// Program.cs
int day = 6;

// 多个 case 共享同一段逻辑：空 case 可以叠放
switch (day)
{
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        Console.WriteLine("工作日");
        break;
    case 6:
    case 7:
        Console.WriteLine("周末");
        break;
    default:
        Console.WriteLine("非法日期");
        break;
}
// 输出: 周末

// goto case：显式跳到另一个 case
int state = 1;
switch (state)
{
    case 1:
        Console.WriteLine("从 1 跳到 3"); // 输出: 从 1 跳到 3
        goto case 3;
    case 3:
        Console.WriteLine("到达 3");      // 输出: 到达 3
        break;
    default:
        break;
}

// 字符串也可以直接作为 case 标签
string method = "GET";
switch (method)
{
    case "GET":
    case "HEAD":
        Console.WriteLine("读取资源");
        break;
    case "POST":
        Console.WriteLine("创建资源");
        break;
    default:
        Console.WriteLine("不支持的方法");
        break;
}
// 输出: 读取资源`

const codeSwitchExpr = `// Program.cs
// 1) 关系模式：分数 → 等级
int score = 83;
string grade = score switch
{
    >= 90 => "A",
    >= 80 => "B",
    >= 70 => "C",
    >= 60 => "D",
    _ => "F",
};
Console.WriteLine($"分数 {score} → 等级 {grade}"); // 分数 83 → 等级 B

// 2) 常量模式 + 规范化输入
string cmd = "  START  ";
string action = cmd.Trim().ToUpperInvariant() switch
{
    "START" => "启动服务",
    "STOP" => "停止服务",
    "STATUS" => "查看状态",
    _ => "未知命令",
};
Console.WriteLine(action); // 启动服务

// 3) 类型模式 + when 守卫
object? value = 42;
string desc = value switch
{
    null => "空值",
    int n when n < 0 => $"负整数 {n}",
    int n => $"整数 {n}",
    string s when s.Length == 0 => "空字符串",
    string s => $"字符串 {s}",
    bool b => b ? "true" : "false",
    _ => "其他类型",
};
Console.WriteLine(desc); // 整数 42

// 4) 元组模式：判断坐标位置
int x = 3;
int y = -2;
string quadrant = (x, y) switch
{
    (0, 0) => "原点",
    (> 0, > 0) => "第一象限",
    (< 0, > 0) => "第二象限",
    (< 0, < 0) => "第三象限",
    (> 0, < 0) => "第四象限",
    (0, _) => "X 轴上",
    (_, 0) => "Y 轴上",
};
Console.WriteLine(quadrant); // 第四象限

// 5) 逻辑组合模式：字符分类
char c = '7';
string kind = c switch
{
    >= '0' and <= '9' => "数字",
    >= 'a' and <= 'z' or >= 'A' and <= 'Z' => "字母",
    _ => "其他",
};
Console.WriteLine(kind); // 数字`

const codeLoops = `// Program.cs
// 1) for：次数已知
for (int i = 1; i <= 5; i++)
{
    Console.Write(i + " ");
}
Console.WriteLine();
// 输出: 1 2 3 4 5

// 2) while：条件驱动（事先不知道要循环几次）
int low = 1, high = 100, target = 37, turns = 0;
while (low <= high)
{
    turns++;
    int mid = (low + high) / 2;
    if (mid == target) break;
    if (mid < target) low = mid + 1;
    else high = mid - 1;
}
Console.WriteLine($"二分查找命中 {target}，用了 {turns} 次");
// 输出: 二分查找命中 37，用了 3 次

// 3) do-while：先执行一次，再判断条件
int count = 0;
do
{
    count++;
} while (count < 3);
Console.WriteLine(count); // 3

int zero = 0;
do
{
    Console.WriteLine("do-while 至少执行一次"); // 输出: do-while 至少执行一次
} while (zero > 0);

// 4) foreach：遍历集合，不关心下标
string[] fruits = ["apple", "banana", "cherry"];
foreach (string fruit in fruits)
{
    Console.WriteLine(fruit);
}
// 输出:
// apple
// banana
// cherry

// 5) foreach + 解构遍历字典
var scores = new Dictionary<string, int>
{
    ["Alice"] = 90,
    ["Bob"] = 75,
};
foreach (var (name, score) in scores)
{
    Console.WriteLine($"{name}: {score}");
}
// 输出（当前 .NET 实现按插入顺序枚举）:
// Alice: 90
// Bob: 75`

const codeJump = `// Program.cs
using System.Linq;

// continue：跳过本轮，进入下一轮
for (int i = 1; i <= 10; i++)
{
    if (i % 2 == 0) continue;
    Console.Write(i + " ");
}
Console.WriteLine();
// 输出: 1 3 5 7 9

// break：立刻结束整个循环
int k = 1;
while (k * k <= 500) k++;
Console.WriteLine(k); // 23（22*22=484，23*23=529）

// 嵌套循环里 break 只跳出「最内层」循环
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 },
    { 7, 8, 9 },
};

bool found = false;
(int row, int col) pos = (-1, -1);
for (int r = 0; r < matrix.GetLength(0) && !found; r++)
{
    for (int c = 0; c < matrix.GetLength(1); c++)
    {
        if (matrix[r, c] == 5)
        {
            pos = (r, c);
            found = true;
            break;   // 只跳出内层 for，外层靠 !found 退出
        }
    }
}
Console.WriteLine($"5 在 ({pos.row}, {pos.col})"); // 5 在 (1, 1)

// goto：直接跳到指定标签，常见于「找到就跳出多层循环」
foreach (int r in Enumerable.Range(0, 3))
{
    foreach (int c in Enumerable.Range(0, 3))
    {
        if (matrix[r, c] == 5)
        {
            Console.WriteLine($"goto 找到 5 在 ({r}, {c})"); // goto 找到 5 在 (1, 1)
            goto done;
        }
    }
}
done:
Console.WriteLine("搜索结束"); // 搜索结束`

const codeNested = `// Program.cs
// 嵌套循环 + 倒序删除：移除 List 中所有偶数
var numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };

// 反例：foreach 里直接 Remove 会抛 InvalidOperationException
// foreach (int n in numbers)
// {
//     if (n % 2 == 0) numbers.Remove(n);
// }

// 正例 1：倒序 for 删除
for (int i = numbers.Count - 1; i >= 0; i--)
{
    if (numbers[i] % 2 == 0)
    {
        numbers.RemoveAt(i);
    }
}
Console.WriteLine(string.Join(", ", numbers)); // 1, 3, 5, 7

// 正例 2：RemoveAll（内部一次遍历完成）
var nums2 = new List<int> { 1, 2, 3, 4, 5, 6 };
nums2.RemoveAll(n => n % 2 == 0);
Console.WriteLine(string.Join(", ", nums2)); // 1, 3, 5

// 嵌套循环：找出两数之和等于 9 的所有组合
int[] arr = { 2, 4, 5, 7, 9 };
for (int i = 0; i < arr.Length; i++)
{
    for (int j = i + 1; j < arr.Length; j++)
    {
        if (arr[i] + arr[j] == 9)
        {
            Console.WriteLine($"{arr[i]} + {arr[j]} = 9");
        }
    }
}
// 输出:
// 2 + 7 = 9
// 4 + 5 = 9

// 遍历时安全删除字典条目：先收集 key，再统一删
var cache = new Dictionary<string, int> { ["a"] = 1, ["b"] = 0, ["c"] = 2 };
var toRemove = new List<string>();
foreach (var (key, val) in cache)
{
    if (val == 0) toRemove.Add(key);
}
foreach (string key in toRemove)
{
    cache.Remove(key);
}
Console.WriteLine(cache.Count); // 2`

const codeFizzBuzz = `// Program.cs
// FizzBuzz：3 的倍数输出 Fizz，5 的倍数输出 Buzz，15 的倍数输出 FizzBuzz
// 用元组模式一次性判断两个取余结果，顺序天然正确
for (int i = 1; i <= 15; i++)
{
    string result = (i % 3, i % 5) switch
    {
        (0, 0) => "FizzBuzz",
        (0, _) => "Fizz",
        (_, 0) => "Buzz",
        _ => i.ToString(),
    };
    Console.WriteLine(result);
}

// 对比：嵌套 if 写法（注意 15 的倍数必须先判断）
for (int i = 1; i <= 15; i++)
{
    if (i % 3 == 0 && i % 5 == 0)
        Console.WriteLine("FizzBuzz");
    else if (i % 3 == 0)
        Console.WriteLine("Fizz");
    else if (i % 5 == 0)
        Console.WriteLine("Buzz");
    else
        Console.WriteLine(i);
}`

const codeFizzBuzzOut = `$ dotnet run
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
（第二次循环输出相同内容）`

const codeTable = `// Program.cs
// 九九乘法表：第 i 行只有 i 列
for (int i = 1; i <= 9; i++)
{
    for (int j = 1; j <= i; j++)
    {
        Console.Write($"{j}x{i}={i * j,2}  ");
    }
    Console.WriteLine();
}
// 输出:
// 1x1= 1
// 1x2= 2  2x2= 4
// 1x3= 3  2x3= 6  3x3= 9
// 1x4= 4  2x4= 8  3x4=12  4x4=16
// 1x5= 5  2x5=10  3x5=15  4x5=20  5x5=25
// 1x6= 6  2x6=12  3x6=18  4x6=24  5x6=30  6x6=36
// 1x7= 7  2x7=14  3x7=21  4x7=28  5x7=35  6x7=42  7x7=49
// 1x8= 8  2x8=16  3x8=24  4x8=32  5x8=40  6x8=48  7x8=56  8x8=64
// 1x9= 9  2x9=18  3x9=27  4x9=36  5x9=45  6x9=54  7x9=63  8x9=72  9x9=81`

const codeDispatcher = `// Program.cs
using System.Linq;

string[] commands = ["add apple 3", "remove apple", "list", "add banana", "list", "unknown"];
var cart = new Dictionary<string, int>();

foreach (string raw in commands)
{
    string[] parts = raw.Split(' ');
    string verb = parts[0];

    switch (verb)
    {
        case "add":
            string item = parts[1];
            int qty = int.Parse(parts[2]);
            cart[item] = cart.GetValueOrDefault(item) + qty;
            Console.WriteLine($"+ 加入 {item} x{qty}");
            break;

        case "remove":
            cart.Remove(parts[1]);
            Console.WriteLine($"- 移除 {parts[1]}");
            break;

        case "list":
            Console.WriteLine(cart.Count == 0
                ? "购物车为空"
                : "购物车: " + string.Join(", ", cart.Select(kv => $"{kv.Key} x{kv.Value}")));
            break;

        default:
            Console.WriteLine($"未知命令: {verb}");
            break;
    }
}`

const codeDispatcherOut = `$ dotnet run
+ 加入 apple x3
- 移除 apple
购物车为空
+ 加入 banana x1
购物车: banana x1
未知命令: unknown`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🚨 异常处理 try / catch / finally</h1>
          <p class="text-sm text-slate-500 mt-1">Exception 体系 · try/catch/finally · when 过滤 · throw 与 rethrow · InnerException · 异常性能 · 对比 Go error 模式</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段5 · 第1节</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 异常体系概览 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          异常体系概览：所有异常都是 Exception
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前面的章节里，我们一直在用「返回值」表达结果。但当某个方法<strong>无法返回一个有意义的值</strong>时怎么办？比如除数为 0、文件不存在、参数非法、网络超时。C# 的答案是<strong>抛出异常</strong>：用一个对象把「出错了 + 出了什么错 + 在哪里出错 + 原始原因」打包，沿着调用栈向上传播，直到某层用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch</code> 接住它。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>统一基类</strong>：所有可抛出的异常类型都继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Exception</code>。C# 编译器要求 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw</code> 的表达式必须能转换为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code>，所以不能像 JS 那样随便扔一个字符串。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两大分支</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SystemException</code>（运行时/BCL 抛出，如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code>）和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ApplicationException</code>（早期给业务异常预留，<strong>现在不推荐再继承它</strong>，直接继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code> 即可）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个关键属性</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Message</code>（人类可读描述）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StackTrace</code>（出错时的调用链）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code>（原始异常，形成异常链）、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetType().Name</code>（类型名）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>非局部跳转</strong>：一旦抛出，当前方法<strong>立刻停止</strong>，后面的语句一行都不会执行（除非被本层 catch 接住），控制权直接跳到最近匹配的 catch 或 finally。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 异常</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go error 返回值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">错误如何传递</td><td class="px-4 py-2 border border-slate-200">自动沿调用栈向上传播，中间层不写代码也会传播</td><td class="px-4 py-2 border border-slate-200">每层显式 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if err != nil</code> 返回</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">调用方能否忽略</td><td class="px-4 py-2 border border-slate-200">能，「不写 catch 也能编译」</td><td class="px-4 py-2 border border-slate-200">能忽略的只有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">_ = f()</code>，但返回值必须显式处理才能用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">匹配方式</td><td class="px-4 py-2 border border-slate-200">按异常类型匹配 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 过滤</td><td class="px-4 py-2 border border-slate-200">按 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errors.Is</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">errors.As</code> / 类型断言</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">收尾动作</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">defer</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">正常流程开销</td><td class="px-4 py-2 border border-slate-200">不抛出时几乎为零（try 块无运行时成本）</td><td class="px-4 py-2 border border-slate-200">返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">err</code> 有很小的固定成本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">抛出时开销</td><td class="px-4 py-2 border border-slate-200"><strong>昂贵</strong>：分配对象 + 抓取堆栈 + 展开栈帧</td><td class="px-4 py-2 border border-slate-200">返回 error 很便宜（仅接口装箱/分配）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">「真正的崩溃」</td><td class="px-4 py-2 border border-slate-200">未捕获异常 → 进程终止（或全局处理器）</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">panic</code> → 程序崩溃，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">recover</code> 仅兜底</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          「返回值模式」像快递员每次送货都要你在门口签字确认——每层都得停下来看一眼有没有问题；<strong>异常</strong>则像火警报警器：平时大家正常干活，一旦某处着火（抛出异常），警报沿楼层往上响，每层楼都有机会决定「我处理」（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">catch</code>）还是「我不处理，让上面处理」（继续传播），而每层的自动喷淋/断电（<code class="bg-orange-100 text-orange-800 px-1 py-0.5 rounded text-xs font-mono">finally</code>）无论如何都会执行。代价是：没事老拉警报会把整栋楼搞得鸡飞狗跳——所以不能拿异常当日常沟通工具。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          几乎一模一样：JS 也有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try / catch / finally</code> 和 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">throw new Error()</code>。区别主要有四点：① C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">catch</code> 按<strong>异常类型</strong>匹配（类似一排 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">if (e instanceof TypeError)</code>），JS 只有一个 catch 块要自己判断；② C# 有 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">InnerException</code>，对应 JS 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new Error(msg, { cause: err })</code>；③ C# 只能抛 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Exception</code> 派生的类，不能 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">throw "oops"</code>；④ Node 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">fs.readFileSync</code> 失败抛异常、<code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">readFile</code> 回调第一个参数 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">err</code>——就像 C# 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Parse</code> 抛异常 vs <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">TryParse</code> 返回 bool 的两种风格并存。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          你在 Go 后端写的几乎每个函数都是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func Do() (Result, error)</code>，调用方必须 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">if err != nil { return fmt.Errorf("...: %w", err) }</code> 一层层往上带——这就是 C# 的异常传播在「显式版」的样子，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">fmt.Errorf("%w")</code> 相当于 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">new XxxException(message, innerException)</code>。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer</code> 与 C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">finally</code> 职责相同，但执行时机不同：<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">defer</code> 在<strong>本函数</strong>返回前执行，<code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">finally</code> 也是在本层离开 try 时执行。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">panic</code> 更接近 C# 中<strong>没被 catch 的异常</strong>，生产 Go 服务里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">recover</code> 只在 HTTP 中间件兜底（对应 ASP.NET Core 的全局异常中间件），而不是拿来写业务分支。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住一句总纲：<strong>异常是给「意料之外」准备的，不是 if 的替代品</strong>。用户输入格式不对、业务规则不满足，这类「预期内」的情况优先用 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">TryXxx</code> 或返回值；只有真正异常的情况（文件丢了、依赖服务挂了、不变量被破坏）才 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">throw</code>。</p>
        </aside>
      </section>

      <!-- 2. try / catch / finally 基础 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          try / catch / finally 基础与执行流程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          语法极其简单，但<strong>执行顺序</strong>是面试和排错的重点：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try</code>：放可能抛异常的代码。try 必须搭配至少一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch</code> 或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch</code>：接住匹配类型的异常。可以有多个，从具体到宽泛排列。catch 不写类型（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch</code>）等于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (Exception)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code>：<strong>无论如何</strong>都会执行——正常走完执行、抛异常被捕获执行、抛异常没被捕获也执行、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">return</code> 提前退出也执行。用来释放资源、写日志、解锁。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="basicCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="basicOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>进入 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try</code>，执行第一行，输出 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">1. try 块开始</code>。</li>
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int.Parse("0")</code> 成功，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">10 / 0</code> 触发 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DivideByZeroException</code>。</li>
          <li>try 中剩下的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Console.WriteLine("2. ...")</code> 被<strong>跳过</strong>——不会输出第 2 行。</li>
          <li>CLR 沿 catch 列表找类型匹配的处理器，命中 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (DivideByZeroException)</code>，执行它，输出第 3 行。</li>
          <li>离开 try/catch 结构前执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code>，输出第 4 行。</li>
          <li>异常已被处理，控制流继续执行 try 语句<strong>之后</strong>的代码，输出最后一行。</li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> 里写 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">return</code>！<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">finally</code> 中的 return 会<strong>覆盖</strong> try/catch 里已有的 return，还会<strong>吞掉正在传播的异常</strong>——编译器甚至会报错 CS0157（控制不能离开 finally 子句，在 catch 场景下）。同理，也不要在 finally 里 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">throw</code> 新异常，它会替换掉原始异常，让真正的原因消失。</p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">try { return 1 } finally { console.log('cleanup') }</code> 同样会先执行 finally 再返回——C# 行为完全一致。区别是 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">finally</code> 常用于 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">using</code> 语句自动生成的资源释放（下一节 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">using 与 IDisposable</code> 就建立在 finally 之上），写业务代码时你更多是用 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">using</code> 而不是手写 finally。
          </p>
        </aside>
      </section>

      <!-- 3. 多个 catch 与 when 过滤 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          多个 catch、继承匹配与 when 异常过滤
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          异常类型构成一棵继承树：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentOutOfRangeException</code> 都继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentException</code>；后者又继承自 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code>。catch 的匹配规则是 <strong>「是不是这个类型或它的子类」</strong>，按<strong>书写顺序从上到下</strong>第一个匹配的 catch 执行。因此：<strong>具体类型必须写在最前面，基类放最后</strong>，否则编译器直接报错「上一个 catch 已处理该类型」。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="multiCatchCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="multiCatchOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">when 过滤：先判断，再决定要不要接</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (Exception ex) when (条件)</code> 里的条件为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">false</code> 时，<strong>这个 catch 当作不存在</strong>，异常继续向上传播，不会进入 catch 块。它比「进入 catch 后再 if 判断然后 rethrow」更优雅，因为过滤是在 .NET 异常处理器的<strong>第一遍搜索栈</strong>阶段求值的——此时栈还没展开，能拿到完整的现场。典型用途：按错误码/HResult 区分、按自定义属性区分、只处理特定业务码的异常。
        </p>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">catch (XxxException ex) when (...)</code> 很像 Go 里 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">if err != nil &amp;&amp; errors.Is(err, sql.ErrNoRows)</code> / <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.As(err, &amp;customErr)</code>：都是「先认类型/错误码，再决定怎么处理」。Go 里你是在 if 层一层层判断，C# 里是把判断条件写在 catch 头上，框架替你按类型路由。像 Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.As</code> 从错误链里找指定类型，C# 没有内置的「沿 InnerException 查找」，需要手写循环（下一节会讲）。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>不要在 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">when</code> 条件里做有副作用的事（修改状态、写日志、访问共享变量），因为异常过滤器可能在 CLR 的搜索阶段被执行，且<strong>可能重复求值</strong>（不同运行时/调试器行为）。只做纯判断：读异常属性、读不可变配置、比较常量。另外，<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">catch (Exception)</code> 兜底绝不能把异常默默吞掉——至少打日志。</p>
        </aside>
      </section>

      <!-- 4. throw、rethrow 与 InnerException -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          throw、rethrow（throw;）与 InnerException
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          三个最容易混淆的操作：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw new XxxException("消息")</code>：凭空抛出一个新异常（主动报错，或抛出时<strong>没有</strong>保留原始异常）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>：<strong>重新抛出当前 catch 到的异常对象</strong>，保留<strong>原始 StackTrace</strong>。这是「我记录一下/清理一下但还是失败」时应写的代码。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw ex;</code>：重新抛出异常对象但<strong>重置 StackTrace</strong>——当初抛出的那一帧会丢失，堆栈从当前 throw 点开始，排错时等于把「第一现场」擦掉了。除非你有意隐藏内部实现（如 API 边界），否则永远写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>包装（wrap）</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw new AppException("业务化消息", ex)</code> —— 用新异常表达「上下文」（哪个文件、哪条配置），把原始异常放进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code>，两层信息都保留。这是跨层（基础设施层 → 领域层 → API 层）最推荐的做法。</span></li>
        </ul>
        <div class="mb-4">
          <Code language="csharp" :code="propagationCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="propagationOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">异常传播的栈行为</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Inner()</code> 执行 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw new InvalidOperationException("库存不足")</code>，CLR 立即记录抛出点的 StackTrace，停在 Inner 中。</li>
          <li>Inner 没有 catch，异常沿调用栈回流到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Middle()</code>；Middle 也没有，继续到 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Outer()</code>。</li>
          <li>Outer 的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (InvalidOperationException ex)</code> 命中，执行日志语句。</li>
          <li>Outer 写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>，异常对象原样继续往上，StackTrace 仍以 Inner 的抛出点为第一行。</li>
          <li>顶层 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (Exception ex)</code> 接住，打印类型、消息、内部异常（此处为 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code>，因为这是原始异常不是包装）。</li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 里 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">throw e</code> 在 V8/现代引擎中通常保留原堆栈，但习惯上大家也会写 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">throw new Error("...", { cause: e })</code>——这正是 C# 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">new AppException(msg, e)</code>。Promise 的 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">.catch()</code> 链就像 catch 的逐层传播，而 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">finally</code> 对应 <code class="bg-purple-100 text-purple-700 px-1 py-0.5 rounded text-xs">Promise.prototype.finally</code>。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查「异常被吞」时，沿着 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">InnerException</code> 一直往下走，直到它为 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">null</code>，才是根因。日志里只打最外层 <code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ex.Message</code> 常常看到的是「操作失败」这种没信息量的包装消息，真正的原因藏在最里层；<code class="bg-blue-100 text-blue-800 px-1 py-0.5 rounded text-xs font-mono">ex.ToString()</code> 或日志框架的完整异常输出会自动把整条链都打出来。</p>
        </aside>
      </section>

      <!-- 5. 常见异常类型 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          常见异常类型速查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          熟悉这些类型，写 catch 时才知道该抓谁、不该抓谁：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">异常类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">触发场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">处理建议</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ArgumentException</td><td class="px-4 py-2 border border-slate-200">方法参数不合法（基类；子类有 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentOutOfRangeException</code>）</td><td class="px-4 py-2 border border-slate-200">调用方 bug，检查传入值；校验入口参数并抛带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ParamName</code> 的异常</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">InvalidOperationException</td><td class="px-4 py-2 border border-slate-200">对象当前状态不允许该操作（如空集合取首元素、订单已取消再支付）</td><td class="px-4 py-2 border border-slate-200">业务状态守卫；调用前检查状态或使用 Try 方法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">NullReferenceException</td><td class="px-4 py-2 border border-slate-200">对 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">null</code> 引用访问成员</td><td class="px-4 py-2 border border-slate-200"><strong>不要 catch</strong>——这是编程 bug；开启可空引用类型 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">?.</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">??</code> 从源头杜绝</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">FormatException</td><td class="px-4 py-2 border border-slate-200">字符串格式不符合解析要求（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int.Parse("abc")</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Guid.Parse</code>）</td><td class="px-4 py-2 border border-slate-200">用户输入解析用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code>；确实需要抛时捕获并转成校验错误</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">IOException</td><td class="px-4 py-2 border border-slate-200">I/O 失败基类；子类 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FileNotFoundException</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">DirectoryNotFoundException</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">PathTooLongException</code></td><td class="px-4 py-2 border border-slate-200">基础设施层捕获并包装成领域异常，记录路径后向上抛</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">DivideByZeroException</td><td class="px-4 py-2 border border-slate-200">整数除以 0（浮点除 0 得到 Infinity，<strong>不抛</strong>）</td><td class="px-4 py-2 border border-slate-200">运算前判断除数，不要把异常当分支</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">OverflowException</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">checked</code> 上下文中的整数溢出</td><td class="px-4 py-2 border border-slate-200">金额用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">decimal</code>；关键计算启用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">checked</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">KeyNotFoundException</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary[key]</code> 键不存在</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryGetValue</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValueOrDefault</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">ObjectDisposedException</td><td class="px-4 py-2 border border-slate-200">使用已释放（Dispose 后）的对象</td><td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using</code> 管生命周期，别手动提前 Dispose</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">OperationCanceledException</td><td class="px-4 py-2 border border-slate-200">异步操作被 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CancellationToken</code> 取消</td><td class="px-4 py-2 border border-slate-200">应让取消继续传播，不要当普通错误吞掉（第 6 阶段异步重点）</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong><strong>不要捕获 <code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">NullReferenceException</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">IndexOutOfRangeException</code>、<code class="bg-amber-100 text-amber-800 px-1 py-0.5 rounded text-xs font-mono">DivideByZeroException</code> 来「让程序别崩」</strong>。它们代表代码里的逻辑 bug（空引用、越界、没判除数），catch 之后程序处于你不知道的脏状态，掩盖 bug 比崩溃更危险。正确做法是用可空检查、集合边界检查、除数检查从源头避免。全局兜底只该在进程顶层做日志记录。</p>
        </aside>
      </section>

      <!-- 6. 异常性能与何时不用异常 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          异常性能与何时不用异常（实战示例）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          在 .NET 中，<strong>不抛异常的 try 块几乎没有开销</strong>（JIT 编译成异常表，不进 catch 就没有额外指令），真正贵的是<strong>抛出</strong>的那个瞬间：分配异常对象、抓取调用栈（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StackTrace</code> 默认在抛出时生成）、遍历处理器、展开栈帧执行 finally。一次抛出通常是<strong>微秒级</strong>，比普通方法调用贵几个数量级。所以在循环里、在用户正常输入校验里靠异常做分支，性能会断崖式下跌。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是生产里最常见的场景：解析订单输入、验证业务规则、在 API 层把不同异常翻译成不同的 HTTP 状态码。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="serviceCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="serviceOutput" title="📟 Terminal" />
        </div>
        <h3 class="text-slate-800 font-semibold mb-2 mt-6">异常开销实测</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Stopwatch</code> 对比「解析非法字符串靠异常」与「<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code> 返回 bool」：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="perfCode" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="perfOutput" title="📟 Terminal" />
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>选择「异常 vs 返回值」看三层：<br/>
          ① <strong>用户输入 / 可预期失败</strong>（格式错、余额不足、库存不够）→ 优先 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">TryParse</code> / 结果对象 / 显式校验，不要靠抛异常；<br/>
          ② <strong>API / 领域边界</strong>（参数非法、状态不允许）→ 抛出语义清晰的异常（<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">ArgumentException</code>、<code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">InvalidOperationException</code> 或自定义业务异常），由上层统一翻译成响应；<br/>
          ③ <strong>底层基础设施失败</strong>（IO、网络、数据库）→ 捕获后包装 <code class="bg-emerald-100 text-emerald-800 px-1 py-0.5 rounded text-xs font-mono">InnerException</code> 向上抛，由全局异常处理器记录并降级。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          如果你在 Go 里写订单服务，大概率是 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">func PlaceOrder(input string) (decimal, error)</code>，用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">fmt.Errorf("解析失败: %w", err)</code> 包装、用自定义 error 类型区分「参数错误 / 业务拒绝」，HTTP 层用 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">errors.As</code> 取出业务错误映射状态码。C# 的对应物就是：自定义异常类型 + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">catch</code> 按类型分派 + <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">InnerException</code> 链。Go 的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">strconv.Atoi</code> 出错返回 error，C# 对应的 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">int.TryParse</code> 是「零异常」风格，而 <code class="bg-teal-100 text-teal-700 px-1 py-0.5 rounded text-xs">int.Parse</code> 是「异常」风格——两套 API 并存是 BCL 的刻意设计。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          拿「异常」做正常的输入校验，就像每次顾客问「这个商品多少钱」你都拉响火警叫消防车来回答——功能上确实能把答案送到，但整栋楼的成本都花在警报上了。正确做法是：平常问题用嘴答（返回值/TryParse），真着火了（磁盘满了、数据库连不上、代码里引用了 null）才拉火警（throw）。
          </p>
        </aside>
      </section>

      <!-- 7. 常见错误 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          常见错误与反模式
        </h2>
        <div class="mb-4">
          <Code language="csharp" :code="mistakesCode" title="Program.cs" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>空 catch 吞异常</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch { }</code> 让 bug 彻底隐身。至少要记录日志，或明确注释为什么可以忽略。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>catch (Exception) 后不 rethrow 也不处理</strong>：服务层把数据库异常吞掉，返回默认值，上层以为成功——数据一致性直接出问题。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>用 throw ex 丢堆栈</strong>：看日志只看到「在 CatchAndRethrow 第 20 行出错」，看不到真正出错的 DAL 第 8 行。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>catch 顺序写反</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">catch (Exception)</code> 写在前面，后面的具体类型永远轮不到，编译器 CS0160 直接报错。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>在 catch 里抛新异常不传 inner</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw new AppException("保存失败")</code> 把真实原因丢了；应写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw new AppException("保存失败", ex)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>循环里 try/catch 包住整个循环体做正常控制流</strong>：一次失败就中断整个循环或靠异常跳出；改成循环内先校验、或 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code> 把异常留给真正意外的失败。</span></li>
        </ul>
      </section>

      <!-- 8. 小结 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          📝 小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>所有异常继承 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Exception</code>；关键成员：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Message</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">StackTrace</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">try / catch / finally</code>：finally 永远执行（除非进程被杀），不要在 finally 里 return 或 throw。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>多个 catch 从具体到宽泛；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">when</code> 在栈展开前做纯判断过滤。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>只 rethrow 用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">throw;</code>；要补充上下文就包装并把原异常放进 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">InnerException</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>异常有成本：不要用异常控制正常流程；可预期失败用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryParse</code> / 校验；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NullReferenceException</code> 等 bug 类异常不要 catch。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>对照 Go：异常 ≈ 隐式的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">error</code> 逐层返回 + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">%w</code> 包装，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">finally</code> ≈ <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">defer</code>。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节我们进入<strong>自定义异常与异常设计</strong>：什么时候该定义自己的异常类、三个标准构造函数怎么写、业务异常与系统异常怎么分层、以及日志与全局异常处理该怎么配合。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-4-8-concurrent-collections'" text="← 上一节：并发集合与只读集合" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-5-2-custom-exceptions'" text="下一节：自定义异常与异常设计 →" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "异常体系概览" },
  { id: "sec-2", name: "try / catch / finally" },
  { id: "sec-3", name: "多 catch 与 when 过滤" },
  { id: "sec-4", name: "throw 与 InnerException" },
  { id: "sec-5", name: "常见异常类型" },
  { id: "sec-6", name: "异常性能与实战" },
  { id: "sec-7", name: "常见错误" },
  { id: "sec-8", name: "小结" },
]

const basicCode = `using System;

Console.WriteLine("=== 开始执行 ===");

try
{
    Console.WriteLine("1. try 块开始");
    int a = 10;
    int b = int.Parse("0");   // 解析成功，b = 0
    int result = a / b;       // 整数除以 0 -> 抛 DivideByZeroException
    Console.WriteLine($"2. 这行不会执行: {result}");
}
catch (DivideByZeroException ex)
{
    // Message 内容随系统语言不同，这里只打印类型名
    Console.WriteLine($"3. catch 捕获: {ex.GetType().Name}");
}
finally
{
    Console.WriteLine("4. finally 无论如何都会执行");
}

Console.WriteLine("=== 程序继续往下走 ===");`

const basicOutput = `$ dotnet run
=== 开始执行 ===
1. try 块开始
3. catch 捕获: DivideByZeroException
4. finally 无论如何都会执行
=== 程序继续往下走 ===`

const multiCatchCode = `using System;

string[] inputs = { "42", "-5", "3.14", "abc", null! };

foreach (string input in inputs)
{
    try
    {
        int n = int.Parse(input);
        Console.WriteLine($"[OK] '{input}' -> {n}");
    }
    catch (ArgumentNullException)
    {
        Console.WriteLine($"[空参数] input 为 null");
    }
    catch (FormatException ex) when (input.StartsWith("-"))
    {
        // 过滤条件为 true 才接住：只有负数格式错误才在这里处理
        Console.WriteLine($"[负数格式错误] '{input}' -> {ex.Message}");
    }
    catch (FormatException)
    {
        // 过滤器不匹配的 FormatException 落到这里
        Console.WriteLine($"[格式错误] '{input}' 不是整数");
    }
    catch (OverflowException)
    {
        Console.WriteLine($"[溢出] '{input}' 超出 int 范围");
    }
    catch (Exception ex) when (ex is not OutOfMemoryException)
    {
        // 兜底，但排除不该吞的致命异常
        Console.WriteLine($"[未知] {ex.GetType().Name}");
    }
}

// 常见子类关系：子类必须写在父类前面
if (new ArgumentNullException("x") is ArgumentException)
    Console.WriteLine("ArgumentNullException 是 ArgumentException 的子类");`

const multiCatchOutput = `$ dotnet run
[OK] '42' -> 42
[OK] '-5' -> -5
[格式错误] '3.14' 不是整数
[格式错误] 'abc' 不是整数
[空参数] input 为 null
ArgumentNullException 是 ArgumentException 的子类`

const propagationCode = `using System;

try
{
    Outer();
}
catch (Exception ex)
{
    Console.WriteLine($"顶层捕获: {ex.GetType().Name}");
    Console.WriteLine($"Message: {ex.Message}");
    Console.WriteLine($"InnerException: {ex.InnerException?.GetType().Name ?? "null"}");
    Console.WriteLine($"堆栈仍包含 Inner 帧: {ex.StackTrace?.Contains("Inner")}");
}

// 对比包装：保留原始异常作为 InnerException
try
{
    LoadConfig("missing.json");
}
catch (AppException ex)
{
    Console.WriteLine($"包装异常: {ex.Message}");
    Console.WriteLine($"内部原因: {ex.InnerException?.GetType().Name}");
}

static void Outer()
{
    try
    {
        Middle();
    }
    catch (InvalidOperationException)
    {
        // 记录日志后原样重新抛出：保留原始堆栈
        Console.WriteLine("[Outer] 记录日志，然后 throw;");
        throw;
    }
}

static void Middle()
{
    Inner();
}

static void Inner()
{
    throw new InvalidOperationException("库存不足");
}

static void LoadConfig(string path)
{
    try
    {
        System.IO.File.ReadAllText(path);   // 文件不存在 -> FileNotFoundException
    }
    catch (System.IO.FileNotFoundException ex)
    {
        // 补充业务上下文，同时保留根因
        throw new AppException($"配置文件不存在: {path}", ex);
    }
}

class AppException : Exception
{
    public AppException(string message, Exception inner) : base(message, inner) { }
}`

const propagationOutput = `$ dotnet run
[Outer] 记录日志，然后 throw;
顶层捕获: InvalidOperationException
Message: 库存不足
InnerException: null
堆栈仍包含 Inner 帧: True
包装异常: 配置文件不存在: missing.json
内部原因: FileNotFoundException`

const serviceCode = `using System;

var service = new OrderService();
string[] inputs = { "100|2", "abc|1", "50|0", "99999|1" };

foreach (string input in inputs)
{
    try
    {
        decimal total = service.PlaceOrder(input);
        Console.WriteLine($"[OK] {input} -> 下单成功，金额 {total}");
    }
    catch (FormatException ex)
    {
        Console.WriteLine($"[400 格式错误] {input} -> {ex.Message}");
    }
    catch (ArgumentException ex)
    {
        Console.WriteLine($"[400 参数错误] {input} -> {ex.Message} (参数: {ex.ParamName})");
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine($"[409 业务拒绝] {input} -> {ex.Message}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"[500 系统错误] {input} -> {ex.GetType().Name}");
    }
}

class OrderService
{
    private const decimal MaxAmount = 10000m;

    public decimal PlaceOrder(string input)
    {
        string[] parts = input.Split('|');
        // 可预期失败：用 TryParse 检查，失败才抛异常
        if (parts.Length != 2
            || !int.TryParse(parts[0], out int unitPrice)
            || !int.TryParse(parts[1], out int quantity))
        {
            throw new FormatException($"无法解析输入: {input}");
        }

        if (quantity <= 0)
            throw new ArgumentException("数量必须大于 0", nameof(quantity));

        decimal total = unitPrice * quantity;
        if (total > MaxAmount)
            throw new InvalidOperationException($"订单金额 {total} 超过单笔上限 {MaxAmount}");

        return total;
    }
}`

const serviceOutput = `$ dotnet run
[OK] 100|2 -> 下单成功，金额 200
[400 格式错误] abc|1 -> 无法解析输入: abc|1
[400 参数错误] 50|0 -> 数量必须大于 0 (参数: quantity)
[409 业务拒绝] 99999|1 -> 订单金额 99999 超过单笔上限 10000`

const perfCode = `using System;
using System.Diagnostics;

const int N = 10_000;
int ok = 0;

// 方案一：用异常判断解析失败（反模式）
Stopwatch sw = Stopwatch.StartNew();
for (int i = 0; i < N; i++)
{
    try
    {
        ok += int.Parse("abc");
    }
    catch (FormatException)
    {
        // 抛出异常非常昂贵
    }
}
sw.Stop();
long exceptionMs = sw.ElapsedMilliseconds;

// 方案二：TryParse 返回 bool，不抛异常
sw.Restart();
for (int i = 0; i < N; i++)
{
    if (int.TryParse("abc", out int value))
        ok += value;
}
sw.Stop();
long tryParseMs = sw.ElapsedMilliseconds;

Console.WriteLine($"10_000 次失败解析:");
Console.WriteLine($"  靠异常:  {exceptionMs} ms");
Console.WriteLine($"  TryParse: {tryParseMs} ms");
Console.WriteLine($"异常方案比 TryParse 慢得多: {exceptionMs > tryParseMs}");`

const perfOutput = `$ dotnet run
10_000 次失败解析:
  靠异常:  312 ms      (具体数值因机器而异)
  TryParse: 0 ms
异常方案比 TryParse 慢得多: True
# 结论：失败次数越多差距越大，常见可达 100 倍以上`

const mistakesCode = `using System;

// ❌ 1. 吞异常：调用方以为一切正常
static void Swallow()
{
    try { int.Parse("abc"); }
    catch { /* 什么都没做，bug 隐身 */ }
}
Swallow();
Console.WriteLine("1. 吞异常后程序继续，但失败被掩盖");

// ❌ 2. throw ex 丢失原始堆栈
static void BadRethrow()
{
    try { int.Parse("abc"); }
    catch (FormatException ex)
    {
        throw ex;   // 堆栈从这一行重新开始，原始位置被擦掉
    }
}
try { BadRethrow(); }
catch (FormatException ex)
{
    Console.WriteLine($"2. throw ex 后堆栈含 int.Parse: {ex.StackTrace?.Contains("Int32.Parse") ?? false}");
}

// ✅ 3. throw; 保留原始堆栈
static void GoodRethrow()
{
    try { int.Parse("abc"); }
    catch (FormatException)
    {
        throw;      // 堆栈第一行仍然是 int.Parse 内部抛出点
    }
}
try { GoodRethrow(); }
catch (FormatException ex)
{
    Console.WriteLine($"3. throw; 后堆栈含 Parse: {ex.StackTrace?.Contains("Parse")}");
}

// ❌ 4. 不传 inner，根因丢失
try
{
    try { int.Parse("abc"); }
    catch (FormatException)
    {
        throw new InvalidOperationException("解析失败");   // 没有 inner
    }
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"4. 根因是否保留: {ex.InnerException is not null}");
}`

const mistakesOutput = `$ dotnet run
1. 吞异常后程序继续，但失败被掩盖
2. throw ex 后堆栈含 int.Parse: False
3. throw; 后堆栈含 Parse: True
4. 根因是否保留: False`
</script>

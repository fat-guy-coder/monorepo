<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🗃️ 数组与多维数组</h1>
          <p class="text-sm text-slate-500 mt-1">定长连续存储：一维数组、矩形数组 [,]、锯齿数组 [][]、Array 工具类与 Span 零拷贝视图</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段1 · 第8节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          一维数组：声明、初始化与访问
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>数组（Array）</strong>是一组<strong>类型相同</strong>、<strong>长度固定</strong>、在内存中<strong>连续存放</strong>的元素集合。
          创建时必须确定长度（或直接给出元素），之后不能增删元素，只能修改已有位置的值。
          语法是「元素类型 + 方括号」：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[] scores</code>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-1 rounded text-xs font-mono">new int[5]</code>：只给长度，所有元素被初始化为<strong>默认值</strong>（int 为 0，bool 为 false，引用类型为 null）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-1 rounded text-xs font-mono">{ "长剑", "匕首", "法杖" }</code>：声明时直接初始化，最常用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code class="bg-slate-100 text-cyan-700 px-1.5 py-1 rounded text-xs font-mono">arr.Length</code>：元素总数；下标从 <strong>0</strong> 开始，最后一个元素下标是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-1 rounded text-xs font-mono">arr.Length - 1</code>。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeBasic" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputBasic" title="📟 Terminal" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 的 <code>Array</code> 是「动态数组 + 哈希」的混合体，长度可变、元素类型随意；C# 的数组更接近浏览器里的 <strong>TypedArray</strong>（<code>Int32Array</code> / <code>Float64Array</code>）：<strong>长度固定、类型统一、连续内存</strong>。在 JS 里 <code>arr.push()</code> 很常见，C# 数组没有 push，想动态扩容要用下一章的 <code>List&lt;T&gt;</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          C# 的 <code>int[]</code> 其实更像 Go 的<strong>切片</strong> <code>[]int</code>（引用类型、带长度、共享底层数据），而不是 Go 的<strong>数组</strong> <code>[5]int</code>（值类型、长度写进类型、赋值会整体复制）。在 Go 里 <code>a := make([]int, 5)</code> 和 C# <code>var a = new int[5]</code> 初值都是 0；区别是 Go 切片还能 <code>append</code>，C# 数组长度定死，扩容得靠 <code>Array.Resize</code> 或 <code>List&lt;T&gt;</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          写循环时把 <code>arr.Length</code> 作为边界，不要手写魔法数字。数组长度创建后永不改变，所以可以放心在循环条件里读 <code>Length</code>；<code>arr.Length - 1</code> 是最后一个合法下标，记住这个「减一」能避开 90% 的越界错误。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          创建数组的多种方式与 Array.CreateInstance
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          日常开发最常用「集合初始化器」和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new[]</code> 类型推断；
          而 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Array.CreateInstance</code> 是 <strong>System.Array</strong> 基类提供的非泛型工厂方法，在<strong>运行时才知道元素类型</strong>的场景（反射、序列化框架、动态建表）才会用到。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCreate" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCreate" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">成员</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Length</code></td>
                <td class="px-4 py-2 border border-slate-200">int</td>
                <td class="px-4 py-2 border border-slate-200">所有维度元素的总数（多维时是各维长度相乘）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">LongLength</code></td>
                <td class="px-4 py-2 border border-slate-200">long</td>
                <td class="px-4 py-2 border border-slate-200">与 Length 相同，但返回 64 位整数，防止超大数组溢出</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Rank</code></td>
                <td class="px-4 py-2 border border-slate-200">int</td>
                <td class="px-4 py-2 border border-slate-200">维度数：一维是 1，矩形数组 [,] 是 2，[,,] 是 3</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetLength(dim)</code></td>
                <td class="px-4 py-2 border border-slate-200">int</td>
                <td class="px-4 py-2 border border-slate-200">获取第 dim 维的长度（多维数组遍历必用）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">SetValue / GetValue</code></td>
                <td class="px-4 py-2 border border-slate-200">object</td>
                <td class="px-4 py-2 border border-slate-200">非泛型 Array 上的按 object 读写，会有装箱拆箱</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) 数组长度由类型/创建时决定，<strong>没有 Add / Push / Remove</strong> 之类的方法，<code>arr.Length</code> 是只读的。<br/>
          (2) <code>Array.CreateInstance</code> 返回的是非泛型 <code>Array</code>，元素读写经过 <code>object</code>：值类型会<strong>装箱</strong>、<code>GetValue</code> 返回 <code>object</code> 需要强转，性能不如 <code>new int[n]</code>，只在真的需要运行时类型时才用。<br/>
          (3) 空数组推荐 <code>Array.Empty&lt;int&gt;()</code>（所有调用共享同一个实例），不要每次 <code>new int[0]</code>。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          数组就像<strong>一排固定编号的储物柜</strong>：建好时确定有几个柜子（长度），每个柜子只能放同一种东西（类型统一），编号从 0 开始。你可以随时更换某个柜子里的物品，但不能临时加柜子——柜子数量是硬件结构，扩容只能整排换新的。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          数组是引用类型（配合第 7 节的 ref）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数组变量本身只保存一个<strong>地址（引用）</strong>，真正的内容在堆（Heap）上。
          所以 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[] b = a;</code> 只是把地址复制给 <code>b</code>，两个变量<strong>指向同一个数组</strong>；把数组传给方法也一样——方法内改元素会影响外部，但方法内让参数指向新数组不会影响外部变量。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRef" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRef" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-2 font-medium">执行流程拆解：</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>int[] a = { 1, 2, 3 };</code> 在堆上分配 3 个 int 的连续空间，<code>a</code> 存它的地址。</li>
          <li><code>int[] b = a;</code> 只把地址复制给 <code>b</code>，堆上仍然只有一份数据。</li>
          <li><code>b[0] = 999;</code> 通过 <code>b</code> 的地址找到同一块内存，写入 999，<code>a[0]</code> 读到的也是 999。</li>
          <li>方法内 <code>arr = new int[] { 7, 7, 7 };</code> 只是把<strong>形参副本</strong>指向了新的堆对象，外部 <code>a</code> 的地址没变，仍然指向原数组。</li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>arr1 == arr2</code> 比较的是<strong>引用地址</strong>，不是内容！两个内容一样的数组用 <code>==</code> 结果是 <code>False</code>；要比较内容用 <code>Enumerable.SequenceEqual</code>，或 <code>Span</code> 的 <code>SequenceEqual</code>。<br/>
          (2) 复制数组必须显式调用 <code>Clone()</code>、<code>Array.Copy()</code> 或 <code>ToArray()</code>，直接赋值是共享。<br/>
          (3) 嵌套数组（<code>int[][]</code>）做深度复制时，<code>Clone()</code> 只复制外层（浅拷贝），内层子数组仍然共享。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          数组的引用语义在 Go 里对应<strong>切片</strong>：<code>b := a</code> 后改 <code>b[0]</code> 也会影响 <code>a[0]</code>，因为两者共享底层数组。但 Go 的数组 <code>[3]int</code> 是值类型，赋值会拷贝全部元素；C# 没有「值类型数组」特性，<code>int[]</code> 永远是引用。Go 的 <code>copy(dst, src)</code> ≈ C# 的 <code>Array.Copy</code>，都是显式复制数据。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          数组赋值共享引用这点和 JS 完全一致：<code>const b = a; b[0] = 999;</code> 时 <code>a[0]</code> 也是 999，想要副本得写 <code>[...a]</code> 或 <code>a.slice()</code>。C# 对应写法是 <code>(int[])a.Clone()</code> 或 <code>a.ToArray()</code>（需 System.Linq）。区别是 JS 的浅拷贝对嵌套数组同样共享内层，C# 的 <code>Clone()</code> 也一样——都是浅拷贝。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          索引、越界与遍历（for / foreach）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          访问数组元素用方括号 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">arr[i]</code>，合法下标范围是 <strong>0 到 Length - 1</strong>。
          C# 8+ 还支持<strong>从末尾索引</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">^1</code> 表示最后一个）和<strong>区间</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[1..3]</code> 取下标 1、2 不含 3）。
          越界访问会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IndexOutOfRangeException</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLoop" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputLoop" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">遍历方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">拿得到下标？</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能修改元素？</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">for (int i = 0; i &lt; arr.Length; i++)</code></td>
                <td class="px-4 py-2 border border-slate-200">是</td>
                <td class="px-4 py-2 border border-slate-200">可以用 <code>arr[i] = ...</code> 改</td>
                <td class="px-4 py-2 border border-slate-200">需要下标、倒序、跳跃步长、修改元素</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach (int n in arr)</code></td>
                <td class="px-4 py-2 border border-slate-200">否</td>
                <td class="px-4 py-2 border border-slate-200">不能改迭代变量（编译错误）</td>
                <td class="px-4 py-2 border border-slate-200">只读统计、求和、打印（最安全）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) 经典 off-by-one：<code>for (int i = 0; i &lt;= arr.Length; i++)</code> 会访问 <code>arr[Length]</code> 直接越界，条件应该是 <code>&lt;</code> 不是 <code>&lt;=</code>。<br/>
          (2) <code>foreach</code> 里的迭代变量 <code>n</code> 是<strong>只读</strong>的，写 <code>n = 0;</code> 编译报错；要批量改值请用 <code>for</code> 按 <code>arr[i] = ...</code> 改。<br/>
          (3) 从末尾索引 <code>^0</code> 是非法下标（<code>^1</code> 才是最后一个），<code>^0</code> 和 <code>^arr.Length</code> 都会越界。<br/>
          (4) 空数组不能访问 <code>arr[0]</code> 或 <code>arr[^1]</code>，遍历前先判断 <code>arr.Length &gt; 0</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 <code>for i := 0; i &lt; len(arr); i++</code> 与 <code>for _, v := range arr</code> 正好对应这里的 <code>for</code> 和 <code>foreach</code>；Go 的 range 只读副本，改值必须 <code>arr[i] = x</code>，和 C# 一致。Go 的切片表达式 <code>arr[1:3]</code> 对应 C# 的区间 <code>arr[1..3]</code>——注意两者都是「左闭右开」，也同样不会复制数据（C# 数组区间会创建新数组，但 Span 切片不会，见第 7 节）。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          多维数组 [,] 与锯齿数组 [][]
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 有<strong>两种</strong>「多维」结构，区别非常关键：
          <strong>矩形数组</strong> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[,]</code> 每行长度相同、整体一块连续内存，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[r, c]</code> 访问；
          <strong>锯齿数组</strong> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int[][]</code> 是「数组的数组」，每个子数组可以长度不同、独立分配，用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">[i][j]</code> 访问。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">矩形数组 int[,]</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">锯齿数组 int[][]</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">语法</td>
                <td class="px-4 py-2 border border-slate-200"><code>new int[3, 4]</code> / <code>new int[,] { {1,2}, {3,4} }</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>new int[3][]</code> + 逐个 new 子数组</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">内存布局</td>
                <td class="px-4 py-2 border border-slate-200">一整块连续内存</td>
                <td class="px-4 py-2 border border-slate-200">外层数组 + 多个独立子数组</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">每行长度</td>
                <td class="px-4 py-2 border border-slate-200">必须相同</td>
                <td class="px-4 py-2 border border-slate-200">可以各不相同</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">维度信息</td>
                <td class="px-4 py-2 border border-slate-200"><code>Rank=2</code>，<code>GetLength(0)</code>/<code>GetLength(1)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>jagged.Length</code> 是行数，<code>jagged[0].Length</code> 是第 0 行长度</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">访问方式</td>
                <td class="px-4 py-2 border border-slate-200"><code>grid[r, c]</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>jagged[r][c]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">典型场景</td>
                <td class="px-4 py-2 border border-slate-200">棋盘、地图网格、矩阵、图像像素</td>
                <td class="px-4 py-2 border border-slate-200">三角矩阵、不规则地形、每行数量不等的分组数据</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeMulti" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputMulti" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>int[][] jagged = new int[3][];</code> 只分配了外层，三个内层元素默认都是 <code>null</code>！没给 <code>jagged[0]</code> 赋值就访问 <code>jagged[0][0]</code> 会抛 <code>NullReferenceException</code>。<br/>
          (2) 矩形数组 <code>Length</code> 是<strong>总元素数</strong>（3×4=12），不是行数！行数/列数要用 <code>GetLength(0)</code> / <code>GetLength(1)</code>，用 <code>grid.Length</code> 当行循环上限会越界。<br/>
          (3) <code>int[,]</code> 和 <code>int[][]</code> 是<strong>完全不兼容</strong>的两套类型，不能互相赋值；选型时先想清楚「是不是规则网格」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的二维切片 <code>grid := make([][]int, rows)</code> 对应 C# 的<strong>锯齿数组</strong> <code>int[][]</code>：每行还要 <code>grid[i] = make([]int, cols)</code>，忘记初始化就是 nil 切片。C# 的矩形数组 <code>int[,]</code> 在 Go 里没有直接语法，通常用一维切片 <code>make([]int, rows*cols)</code> 加 <code>grid[r*cols+c]</code> 手动索引来模拟——好处是一整块连续内存，缓存友好，游戏地图和矩阵计算常用。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          矩形数组像<strong>标准填字格纸</strong>：每行格子数一样，整张纸一起印刷；锯齿数组像<strong>一摞长短不一的纸条</strong>：每张纸条单独裁剪，长短随意，外面用夹子夹在一起。
          </p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Array 类常用方法：Sort / Reverse / Copy / IndexOf / Resize
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Array</code> 是所有数组的基类，提供一批静态工具方法。
          重点记住两条：<strong>Sort / Reverse / Fill / Clear 都是原地修改</strong>；<strong>Resize 会创建新数组</strong>（所以参数带 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ref</code>）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeArrayMethods" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputArrayMethods" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          1. 只读比较用 <code>SequenceEqual</code>，原地排序会改变调用方数据——对外发布的「查询/排序」类方法如果不希望改原数组，先 <code>Clone()</code> 或 <code>ToArray()</code> 再排序。<br/>
          2. <code>IndexOf</code> / <code>BinarySearch</code> 找不到时返回<strong>负数</strong>，判断要用 <code>&gt;= 0</code>；<code>BinarySearch</code> 要求数组<strong>已排序</strong>。<br/>
          3. 需要频繁 <code>Array.Resize</code> 扩缩容时，说明场景适合 <code>List&lt;T&gt;</code>（内部也是数组加倍扩容），下一章会讲。<br/>
          4. 拷贝时目标区间必须放得下：<code>Array.Copy(src, srcIndex, dst, dstIndex, length)</code> 中 <code>dstIndex + length</code> 不能超过 <code>dst.Length</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>Array.Sort</code> ≈ JS 的 <code>arr.sort()</code>（都会原地修改，但 C# 默认按自然顺序且类型安全，不需要传比较函数；复杂对象排序用 <code>Array.Sort(arr, (a, b) =&gt; ...)</code> 或 <code>OrderBy</code>）；<code>Array.Reverse</code> ≈ <code>arr.reverse()</code>；<code>Array.IndexOf</code> ≈ <code>arr.indexOf()</code>（找不到返回 -1）；<code>Array.Resize(ref arr, n)</code> 没有 JS 对应物——JS 直接改 <code>length</code> 或 <code>push</code>，C# 得整块换新数组。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>Array.Resize(ref nums, 8)</code> <strong>不会修改原数组对象</strong>，而是新建一个长度 8 的数组复制旧数据，再把 <code>nums</code> 指向新数组。如果有另一个变量 <code>var alias = nums;</code>，调用 Resize 后 <code>alias</code> 仍指向旧数组！<br/>
          (2) 忘记写 <code>ref</code>：<code>Array.Resize(nums, 8)</code> 编译报错，因为方法签名要求 <code>ref T[] array</code>。<br/>
          (3) <code>Array.Copy</code> 区间重叠时源和目标不能乱用同一个小缓冲区，需要重叠安全复制请用 <code>Array.Copy</code>（同数组内重叠会自动处理）或 <code>Span.CopyTo</code>。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Span&lt;T&gt; 与 ArraySegment&lt;T&gt; 简介
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          想处理数组中「某一段」而不想复制数据时，可以用两种<strong>零拷贝视图</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArraySegment&lt;T&gt;</code> 是普通的 .NET 类型，保存「原数组 + 起始偏移 + 长度」；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Span&lt;T&gt;</code> 是 .NET Core 2.1+ 引入的<strong>ref struct</strong>，可以指向栈内存、托管内存、非托管内存，支持切片（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">slice = span.Slice(1, 2)</code>），几乎没有分配开销，是高性能后端/游戏循环的利器。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSpan" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSpan" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>Span&lt;T&gt;</code> 是 <code>ref struct</code>：<strong>不能</strong>作为 class 字段、不能装进 <code>object</code>/数组（不能装箱）、<strong>不能跨 <code>await</code></strong> 使用（异步方法里先 ToArray 再 await）。<br/>
          (2) Span 和 ArraySegment 都是<strong>视图</strong>：修改它们的元素就是修改原数组；原数组生命周期必须覆盖视图使用期，不要返回指向局部栈内存（<code>stackalloc</code>）的 Span。<br/>
          (3) 用 Span/ArraySegment 做大量计算后不要保留引用做缓存——原数组一变，视图内容也变。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          <code>Span&lt;T&gt;</code> 的切片操作几乎就是 Go 切片的 C# 版：<code>data.AsSpan(1, 4)</code> ≈ Go 的 <code>data[1:5]</code>，都是共享底层数组、零拷贝、改视图即改原数组。区别是 Go 切片可以直接存进 struct / 跨 goroutine 传递，C# 的 Span 被编译器严格限制在栈上生命周期内（为了安全），需要长期持有视图时用 <code>Memory&lt;T&gt;</code> 或 <code>ArraySegment&lt;T&gt;</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          入门阶段先用普通数组即可；当你开始写解析器、网络协议、游戏物理/渲染循环这类性能敏感代码时，再引入 <code>Span&lt;T&gt;</code> 和 <code>stackalloc</code>。判断标准：工具剖析（profiler）显示分配（GC）是瓶颈，或 API 本身就是基于 Span 的（比如 .NET 的 <code>int.TryParse(ReadOnlySpan&lt;char&gt;, out int)</code>）。
          </p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实战：地牢地图与格子统计
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用矩形数组画一张 5×5 地牢地图：<code>1=墙</code>、<code>2=玩家</code>、<code>3=宝箱</code>、<code>0=空地</code>。
          练习点：二维数组初始化与 <code>GetLength</code> 遍历、边界检查、方向数组技巧、用数组当计数器表。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeMap" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputMap" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          矩形数组就像游戏里的<strong>方格地图</strong>：每个格子用一对坐标 (行, 列) 定位，行号从上到下、列号从左到右。方向数组 <code>dr = {-1,0,1,0}</code> / <code>dc = {0,1,0,-1}</code> 就是「上右下左」四个方向的步长表，游戏开发里非常常见。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这种二维网格在后端对应「表格/矩阵」数据处理（如棋盘状态、热力图、分页坐标）。Go 里通常用 <code>[rows][cols]int</code> 或一维 <code>make([]int, rows*cols)</code> 模拟；C# 的 <code>foreach (int cell in map)</code> 可以<strong>直接线性遍历矩形数组所有元素</strong>（按行优先顺序），这是 C# 的便利之处——Go 的二维切片要写两层 range，或者拍平成一维。
          </p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与最佳实践
        </h2>

        <div class="space-y-4 mb-4">
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 1：循环边界写成 &lt;= Length</p>
            <Code language="csharp" :code="badOffByOne" title="Bad.cs" />
          </div>
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 2：锯齿数组内层没初始化 + 用 == 比较数组内容</p>
            <Code language="csharp" :code="badJagged" title="Bad.cs" />
          </div>
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 3：以为 Resize 会同步更新所有引用 / 混淆 Length 与行数</p>
            <Code language="csharp" :code="badResize" title="Bad.cs" />
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>Array.Sort</code> 对引用类型数组排序时，比较的是默认比较器；自定义对象没实现 <code>IComparable</code> 会运行时抛 <code>InvalidOperationException</code>，需传入比较委托或 <code>Comparison&lt;T&gt;</code>。<br/>
          (2) 用 <code>int[,]</code> 做「数组的数组」时不要混用 <code>map.Length</code> 和 <code>GetLength(0)</code>，前面反复强调过。<br/>
          (3) 数组下标是 <code>int</code>，超过 21 亿长度需要 <code>LongLength</code>/<code>GetLongLength</code>，不过普通应用几乎碰不到；真正超大缓冲区用 Memory/流式处理。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          1. <strong>大小在运行时才知道、且会变化 → 用 <code>List&lt;T&gt;</code></strong>；数量固定（如一周 7 天、RGB 3 通道）→ 用数组。<br/>
          2. 遍历只读用 <code>foreach</code>，需要下标/修改用 <code>for</code>，并缓存 <code>int n = arr.Length;</code>（JIT 通常会自动优化，但语义更清晰）。<br/>
          3. 需要副本时优先 <code>arr.ToArray()</code>（清晰）或 <code>(T[])arr.Clone()</code>（无 LINQ 依赖）；注意浅拷贝。<br/>
          4. 二维网格优先 <code>int[,]</code>（连续内存、遍历快）；不规则数据用 <code>int[][]</code>。<br/>
          5. 给非空数组约定时，用 <code>Array.Empty&lt;T&gt;()</code> 代替 <code>null</code> 表示「没有元素」，避免调用方 <code>NullReferenceException</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          从 JS/TS 切到 C# 最容易晕的三点：① 数组不能 push/pop（长度固定）；② 没有稀疏数组（<code>new int[5]</code> 全是 0，不是 <code>undefined</code>）；③ 越界不是返回 <code>undefined</code> 而是<strong>抛异常</strong>——JS 里 <code>arr[100]</code> 静悄悄地是 undefined，C# 会直接 <code>IndexOutOfRangeException</code> 教你做人。好处是 bug 更早暴露。
          </p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>数组 = 同类型、定长、连续内存；声明 <code>int[] a = { 1, 2, 3 };</code>，下标从 0 到 <code>Length - 1</code>，越界抛 <code>IndexOutOfRangeException</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>Array.CreateInstance</code> 用于运行时动态建数组；<code>Length</code> 总元素数、<code>LongLength</code> 64 位版本、<code>Rank</code> 维度数、<code>GetLength(dim)</code> 各维长度。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>数组是<strong>引用类型</strong>：赋值/传参共享数据；副本要 <code>Clone()</code>/<code>ToArray()</code>；<code>==</code> 比引用，内容比较用 <code>SequenceEqual</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>矩形数组 <code>int[,]</code>（规则网格、连续内存、<code>GetLength</code> 遍历）vs 锯齿数组 <code>int[][]</code>（每行可不等长、内层需手动 new）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>Array 工具：<code>Sort</code>/<code>Reverse</code>/<code>Fill</code>/<code>Clear</code> 原地修改；<code>Copy</code>/<code>IndexOf</code>/<code>BinarySearch</code>；<code>Resize(ref arr, n)</code> 新建数组。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><code>ArraySegment&lt;T&gt;</code> 与 <code>Span&lt;T&gt;</code> 是零拷贝视图，Span 是 ref struct 不能跨 await / 存字段。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>需要动态长度就上 <code>List&lt;T&gt;</code>；固定数量用小数组；空数组用 <code>Array.Empty&lt;T&gt;()</code>。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节进入<strong>阶段2·面向对象</strong>：<strong>类与对象</strong>。数组让我们组织「一组数据」，类让我们把「数据 + 行为」打包成对象——你已经在 <code>static class</code> 和 <code>struct</code> 里见过它们的影子了。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-1-7-methods'" text="← 上一节：方法、参数与重载" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-2-1-classes-objects'" text="下一节：类与对象 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "一维数组：声明、初始化与访问" },
  { id: "sec-2", name: "创建方式与 Array.CreateInstance" },
  { id: "sec-3", name: "数组是引用类型" },
  { id: "sec-4", name: "索引、越界与遍历" },
  { id: "sec-5", name: "多维数组与锯齿数组" },
  { id: "sec-6", name: "Array 类常用方法" },
  { id: "sec-7", name: "Span 与 ArraySegment" },
  { id: "sec-8", name: "实战：地牢地图" },
  { id: "sec-9", name: "常见错误与最佳实践" },
  { id: "sec-10", name: "小结" },
]

const codeBasic = `using System;

// 1) 声明 + 指定长度：元素自动初始化为默认值 0
int[] scores = new int[5];
scores[0] = 90;
scores[1] = 85;
scores[2] = 77;

// 2) 声明时直接初始化（最常用）
string[] weapons = { "长剑", "匕首", "法杖" };
// 等价写法：string[] weapons = new string[] { "长剑", "匕首", "法杖" };
// 或利用类型推断：string[] weapons = new[] { "长剑", "匕首", "法杖" };

// 3) 长度：创建后永远不变
Console.WriteLine($"scores 长度 = {scores.Length}");              // 输出: 5
Console.WriteLine($"weapons 长度 = {weapons.Length}");            // 输出: 3

// 4) 访问元素：下标从 0 开始
Console.WriteLine($"第 1 把武器: {weapons[0]}");                  // 输出: 长剑
Console.WriteLine($"最后一把: {weapons[weapons.Length - 1]}");    // 输出: 法杖

// 5) for 遍历：需要下标时用
for (int i = 0; i < scores.Length; i++)
{
    Console.WriteLine($"scores[{i}] = {scores[i]}");
}

// 6) foreach 遍历：只读、不关心下标时用
foreach (string w in weapons)
{
    Console.WriteLine($"武器: {w}");
}

// 7) 修改已有元素
weapons[1] = "短剑";
Console.WriteLine($"替换后 weapons[1] = {weapons[1]}");          // 输出: 短剑`

const outputBasic = `scores 长度 = 5
weapons 长度 = 3
第 1 把武器: 长剑
最后一把: 法杖
scores[0] = 90
scores[1] = 85
scores[2] = 77
scores[3] = 0
scores[4] = 0
武器: 长剑
武器: 匕首
武器: 法杖
替换后 weapons[1] = 短剑`

const codeCreate = `using System;

// 写法 1：new + 长度（元素全为默认值 0）
int[] a = new int[4];
Console.WriteLine($"a: [{string.Join(", ", a)}]");               // 输出: [0, 0, 0, 0]

// 写法 2：集合初始化器 / 显式 new / 类型推断
int[] b = { 10, 20, 30 };
int[] c = new int[] { 10, 20, 30 };
int[] d = new[] { 10, 20, 30 };       // 推断为 int[]

// 写法 3：统一填充（.NET 6+）
int[] filled = new int[5];
Array.Fill(filled, 7);
Console.WriteLine($"filled: [{string.Join(", ", filled)}]");     // 输出: [7, 7, 7, 7, 7]

// 写法 4：运行时才知道类型/长度（反射、序列化等场景）
int len = 3;
Array runtime = Array.CreateInstance(typeof(int), len);
runtime.SetValue(100, 0);
runtime.SetValue(200, 2);
Console.WriteLine($"runtime: Type={runtime.GetType().Name}, Rank={runtime.Rank}");
Console.WriteLine($"runtime[0]={runtime.GetValue(0)}, runtime[1]={runtime.GetValue(1)}, runtime[2]={runtime.GetValue(2)}");
Console.WriteLine($"Length={runtime.Length}, LongLength={runtime.LongLength}");

// 空数组：共享实例，避免反复 new int[0]
int[] empty = Array.Empty<int>();
Console.WriteLine($"empty.Length = {empty.Length}");             // 输出: 0

Console.WriteLine($"b.Length = {b.Length}, Rank = {b.Rank}");    // 输出: 3, 1`

const outputCreate = `a: [0, 0, 0, 0]
filled: [7, 7, 7, 7, 7]
runtime: Type=Int32[], Rank=1
runtime[0]=100, runtime[1]=0, runtime[2]=200
Length=3, LongLength=3
empty.Length = 0
b.Length = 3, Rank = 1`

const codeRef = `using System;
using System.Linq;

int[] a = { 1, 2, 3 };

// 赋值只复制"地址"，a 和 b 指向同一个数组
int[] b = a;
b[0] = 999;
Console.WriteLine($"a[0] = {a[0]}");                      // 输出: 999

// 方法传参同理：不加 ref 也能改元素内容
void FillZero(int[] arr)
{
    arr[1] = 0;
}
FillZero(a);
Console.WriteLine($"a = [{string.Join(", ", a)}]");       // 输出: [999, 0, 3]

// 但方法内让参数指向新数组，不影响外部
void ReplaceArray(int[] arr)
{
    arr = new int[] { 7, 7, 7 };
}
ReplaceArray(a);
Console.WriteLine($"a = [{string.Join(", ", a)}]");       // 输出: [999, 0, 3]

// 想要独立副本：Clone（浅拷贝）或 ToArray
int[] c = (int[])a.Clone();
c[0] = 1;
Console.WriteLine($"a[0] = {a[0]}, c[0] = {c[0]}");       // 输出: a[0] = 999, c[0] = 1

// == 比较的是引用地址，不是元素内容
int[] x = { 1, 2, 3 };
int[] y = { 1, 2, 3 };
Console.WriteLine($"x == y: {x == y}");                   // 输出: False
Console.WriteLine($"SequenceEqual: {x.SequenceEqual(y)}"); // 输出: True`

const outputRef = `a[0] = 999
a = [999, 0, 3]
a = [999, 0, 3]
a[0] = 999, c[0] = 1
x == y: False
SequenceEqual: True`

const codeLoop = `using System;

string[] items = { "剑", "盾", "药水", "钥匙" };

// for：需要下标时用
for (int i = 0; i < items.Length; i++)
{
    Console.WriteLine($"for -> items[{i}] = {items[i]}");
}

// foreach：只读遍历
int[] nums = { 3, 7, 11 };
int sum = 0;
foreach (int n in nums)
{
    sum += n;                 // n 是只读副本，写 n = 0 会编译报错
}
Console.WriteLine($"sum = {sum}");                        // 输出: 21

// 从末尾索引（.NET 6+）：^1 是最后一个元素
Console.WriteLine($"最后一个: {items[^1]}");              // 输出: 钥匙
Console.WriteLine($"倒数第二个: {items[^2]}");            // 输出: 药水

// 区间（Range）：左闭右开，items[1..3] 取下标 1、2
Console.WriteLine($"前两个: {string.Join(", ", items[..2])}");  // 输出: 剑, 盾
string[] mid = items[1..3];
Console.WriteLine($"mid: {string.Join(", ", mid)}");      // 输出: 盾, 药水
Console.WriteLine($"mid.Length = {mid.Length}");          // 输出: 2

// 越界：运行时抛 IndexOutOfRangeException
int[] data = { 10, 20, 30 };
try
{
    Console.WriteLine(data[3]);   // 合法下标只有 0、1、2
}
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine($"越界了: {ex.GetType().Name}");    // 输出: IndexOutOfRangeException
}

// 安全访问：先判断下标
int idx = 5;
if (idx >= 0 && idx < data.Length)
{
    Console.WriteLine(data[idx]);
}
else
{
    Console.WriteLine($"下标 {idx} 无效，合法范围 0..{data.Length - 1}");
}`

const outputLoop = `for -> items[0] = 剑
for -> items[1] = 盾
for -> items[2] = 药水
for -> items[3] = 钥匙
sum = 21
最后一个: 钥匙
倒数第二个: 药水
前两个: 剑, 盾
mid: 盾, 药水
mid.Length = 2
越界了: IndexOutOfRangeException
下标 5 无效，合法范围 0..2`

const codeMulti = `using System;

// ---------- 矩形数组 [,]：每行长度相同 ----------
int[,] grid = new int[3, 4];          // 3 行 4 列，默认全是 0
grid[0, 0] = 1;
grid[1, 2] = 5;

Console.WriteLine($"grid Rank = {grid.Rank}");          // 输出: 2
Console.WriteLine($"grid Length = {grid.Length}");      // 输出: 12（总元素数）
Console.WriteLine($"行数 = {grid.GetLength(0)}");       // 输出: 3
Console.WriteLine($"列数 = {grid.GetLength(1)}");       // 输出: 4

// 声明时直接初始化
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};

for (int r = 0; r < matrix.GetLength(0); r++)
{
    for (int c = 0; c < matrix.GetLength(1); c++)
    {
        Console.Write($"{matrix[r, c],3}");
    }
    Console.WriteLine();
}
Console.WriteLine($"matrix[1,2] = {matrix[1, 2]}");      // 输出: 6

// 矩形数组可以一个 foreach 线性遍历所有元素
int total = 0;
foreach (int v in matrix)
{
    total += v;
}
Console.WriteLine($"matrix 元素总和 = {total}");         // 输出: 21

// ---------- 锯齿数组 [][]：每行长度可以不同 ----------
int[][] jagged = new int[3][];
jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 3, 4, 5, 6 };
jagged[2] = new int[] { 7 };

foreach (int[] row in jagged)
{
    Console.WriteLine($"行长度 {row.Length}: {string.Join(", ", row)}");
}
Console.WriteLine($"jagged[1][3] = {jagged[1][3]}");    // 输出: 6

// 声明时直接初始化的简写
int[][] triangle =
{
    new[] { 1 },
    new[] { 1, 1 },
    new[] { 1, 2, 1 }
};
Console.WriteLine($"triangle[2][1] = {triangle[2][1]}"); // 输出: 2`

const outputMulti = `grid Rank = 2
grid Length = 12
行数 = 3
列数 = 4
  1  2  3
  4  5  6
matrix[1,2] = 6
matrix 元素总和 = 21
行长度 2: 1, 2
行长度 4: 3, 4, 5, 6
行长度 1: 7
jagged[1][3] = 6
triangle[2][1] = 2`

const codeArrayMethods = `using System;

int[] nums = { 42, 7, 19, 3, 88, 19 };
Console.WriteLine($"原始: {ToStr(nums)}");

// Sort：原地升序排序（会改变原数组）
Array.Sort(nums);
Console.WriteLine($"Sort 后: {ToStr(nums)}");

// Reverse：原地反转
Array.Reverse(nums);
Console.WriteLine($"Reverse 后: {ToStr(nums)}");

// Copy：按区间复制到目标数组
int[] part = new int[3];
Array.Copy(nums, 1, part, 0, 3);    // 从 nums[1] 起复制 3 个到 part[0]
Console.WriteLine($"Copy 区间: {ToStr(part)}");

// IndexOf：查元素下标，找不到返回 -1
Console.WriteLine($"IndexOf(19) = {Array.IndexOf(nums, 19)}");     // 输出: 2
Console.WriteLine($"IndexOf(100) = {Array.IndexOf(nums, 100)}");   // 输出: -1

// Contains / Exists / Find（.NET 内置）
Console.WriteLine($"Contains(88) = {Array.Exists(nums, x => x == 88)}"); // 输出: True
int firstBig = Array.Find(nums, x => x > 50);
Console.WriteLine($"Find(>50) = {firstBig}");                       // 输出: 88

// BinarySearch：要求数组已升序
int[] sorted = { 10, 20, 30, 40, 50 };
Console.WriteLine($"BinarySearch(30) = {Array.BinarySearch(sorted, 30)}"); // 输出: 2
Console.WriteLine($"BinarySearch(35) = {Array.BinarySearch(sorted, 35)}"); // 输出: -4（负数=没找到）

// Resize：新建数组并复制，必须加 ref
Array.Resize(ref nums, 8);
nums[6] = 100;
nums[7] = 200;
Console.WriteLine($"Resize 后: {ToStr(nums)}");

// Fill / Clear（.NET 6+）
int[] slots = new int[5];
Array.Fill(slots, 7);
Console.WriteLine($"Fill 后: {ToStr(slots)}");
Array.Clear(slots, 1, 2);           // 从下标 1 起清空 2 个（int 变 0）
Console.WriteLine($"Clear 后: {ToStr(slots)}");

string ToStr(int[] arr) => "[" + string.Join(", ", arr) + "]";`

const outputArrayMethods = `原始: [42, 7, 19, 3, 88, 19]
Sort 后: [3, 7, 19, 19, 42, 88]
Reverse 后: [88, 42, 19, 19, 7, 3]
Copy 区间: [42, 19, 19]
IndexOf(19) = 2
IndexOf(100) = -1
Contains(88) = True
Find(>50) = 88
BinarySearch(30) = 2
BinarySearch(35) = -4
Resize 后: [88, 42, 19, 19, 7, 3, 100, 200]
Fill 后: [7, 7, 7, 7, 7]
Clear 后: [7, 0, 0, 7, 7]`

const codeSpan = `using System;
using System.Linq;

int[] data = { 10, 20, 30, 40, 50, 60 };

// ArraySegment<T>：数组的"窗口"，零拷贝
ArraySegment<int> seg = new ArraySegment<int>(data, 2, 3);  // 从下标 2 起取 3 个
Console.WriteLine($"seg.Count = {seg.Count}, Offset = {seg.Offset}");
Console.WriteLine($"seg 内容: {string.Join(", ", seg.ToArray())}");

seg[0] = 300;                         // 改的是原数组
Console.WriteLine($"data[2] = {data[2]}");                  // 输出: 300

// Span<T>：栈上的零分配视图，可自由切片
Span<int> slice = data.AsSpan(1, 4);  // 等价于 data[1..5]，即 data[1..^1]
Console.WriteLine($"slice: {string.Join(", ", slice.ToArray())}");

int sum = 0;
foreach (int n in slice)
{
    sum += n;
}
Console.WriteLine($"slice 求和 = {sum}");                  // 输出: 20+300+40+50 = 410

// 修改 Span 元素 = 修改原数组
slice[0] = 200;
Console.WriteLine($"data[1] = {data[1]}");                  // 输出: 200

// Span 还能切片出子视图
Span<int> head = slice.Slice(0, 2);
Console.WriteLine($"head: {string.Join(", ", head.ToArray())}");

// ReadOnlySpan：只读视图，常用于解析字符串
ReadOnlySpan<char> text = "score=95".AsSpan();
int eq = text.IndexOf('=');
ReadOnlySpan<char> valuePart = text[(eq + 1)..];
Console.WriteLine($"值部分: {valuePart.ToString()}");       // 输出: 95

// 高亮：Span 不能作为字段、不能跨 await、不能装箱
Console.WriteLine($"data[0..2] = {string.Join(", ", data.AsSpan(0, 2).ToArray())}");`

const outputSpan = `seg.Count = 3, Offset = 2
seg 内容: 30, 40, 50
data[2] = 300
slice: 20, 300, 40, 50
slice 求和 = 410
data[1] = 200
head: 200, 300
值部分: 95
data[0..2] = 10, 200`

const codeMap = `using System;

// 5x5 地牢地图：0=空地 1=墙 2=玩家 3=宝箱
int[,] map =
{
    { 1, 1, 1, 1, 1 },
    { 1, 2, 0, 0, 1 },
    { 1, 0, 1, 3, 1 },
    { 1, 0, 0, 0, 1 },
    { 1, 1, 1, 1, 1 }
};

PrintMap(map);

// 找到玩家坐标
(int row, int col) = Find(map, 2);
Console.WriteLine($"玩家位置: ({row}, {col})");

// 方向数组：上 / 右 / 下 / 左
int[] dr = { -1, 0, 1, 0 };
int[] dc = { 0, 1, 0, -1 };
string[] dirName = { "上", "右", "下", "左" };

for (int i = 0; i < 4; i++)
{
    int nr = row + dr[i];
    int nc = col + dc[i];

    // 边界检查：防止越界
    if (nr < 0 || nr >= map.GetLength(0) || nc < 0 || nc >= map.GetLength(1))
    {
        Console.WriteLine($"{dirName[i]}: 越界，不能走");
        continue;
    }
    if (map[nr, nc] == 1)
    {
        Console.WriteLine($"{dirName[i]}: 是墙，不能走");
        continue;
    }
    Console.WriteLine($"{dirName[i]}: 可以去 ({nr}, {nc})，格子值={map[nr, nc]}");
}

// 用数组当计数器：下标 = 格子类型
int[] counts = new int[4];
foreach (int cell in map)
{
    counts[cell]++;
}
Console.WriteLine($"墙={counts[1]}, 玩家={counts[2]}, 宝箱={counts[3]}, 空地={counts[0]}");

static void PrintMap(int[,] m)
{
    for (int r = 0; r < m.GetLength(0); r++)
    {
        for (int c = 0; c < m.GetLength(1); c++)
        {
            char ch = m[r, c] switch
            {
                1 => '#',
                2 => '@',
                3 => '$',
                _ => '.'
            };
            Console.Write(ch);
        }
        Console.WriteLine();
    }
}

static (int row, int col) Find(int[,] m, int target)
{
    for (int r = 0; r < m.GetLength(0); r++)
    {
        for (int c = 0; c < m.GetLength(1); c++)
        {
            if (m[r, c] == target) return (r, c);
        }
    }
    return (-1, -1);
}`

const outputMap = `#####
#@..#
#.#$#
#...#
#####
玩家位置: (1, 1)
上: 是墙，不能走
右: 可以去 (1, 2)，格子值=0
下: 可以去 (2, 1)，格子值=0
左: 是墙，不能走
墙=17, 玩家=1, 宝箱=1, 空地=6`

const badOffByOne = `int[] nums = { 1, 2, 3 };

// ❌ i <= nums.Length 会走到 i = 3，抛 IndexOutOfRangeException
for (int i = 0; i <= nums.Length; i++)
{
    Console.WriteLine(nums[i]);
}

// ✅ 正确：< Length
for (int i = 0; i < nums.Length; i++)
{
    Console.WriteLine(nums[i]);
}`

const badJagged = `// ❌ 只 new 了外层，jagged[0] 是 null
int[][] jagged = new int[3][];
jagged[0][0] = 1;          // NullReferenceException!

// ✅ 每行都要单独创建
for (int i = 0; i < jagged.Length; i++)
{
    jagged[i] = new int[i + 1];   // 第 0 行 1 个，第 1 行 2 个...
}

// ❌ 数组比较用 ==，比的是地址
int[] a = { 1, 2, 3 };
int[] b = { 1, 2, 3 };
Console.WriteLine(a == b);              // False

// ✅ 比较内容用 SequenceEqual（using System.Linq;）
Console.WriteLine(a.SequenceEqual(b));  // True`

const badResize = `int[] a = { 1, 2, 3 };
int[] alias = a;                 // alias 和 a 指向同一个数组

Array.Resize(ref a, 5);
a[3] = 4;
a[4] = 5;
Console.WriteLine(a.Length);     // 5
Console.WriteLine(alias.Length); // 3 ← 旧引用还指向旧数组，不是 5！

// ❌ 把 Length 当成行数
int[,] grid = new int[3, 4];
Console.WriteLine(grid.Length);            // 12（总元素数）
for (int r = 0; r < grid.Length; r++)      // 越界！
{
    // grid[r, 0] -> IndexOutOfRangeException
}

// ✅ 用 GetLength(0) 取行数
for (int r = 0; r < grid.GetLength(0); r++)
{
    for (int c = 0; c < grid.GetLength(1); c++)
    {
        grid[r, c] = r + c;
    }
}`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">📚 List&lt;T&gt; 与集合初始化</h1>
          <p class="text-sm text-slate-500 mt-1">动态数组原理、Count 与 Capacity、增删查改、排序比较器与遍历修改陷阱</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段4 · 第1节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 List&lt;T&gt;：动态数组原理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一阶段的<strong>数组</strong>长度在创建时就写死了。可真实程序里，背包会不断捡到新物品、任务列表会动态追加、战斗日志要持续累积——这些场景都需要一个「能自动变长」的容器。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 就是 C# 提供的<strong>泛型动态数组</strong>，位于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Collections.Generic</code> 命名空间，使用时需要 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">using System.Collections.Generic;</code>。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>内部就是数组</strong>：List&lt;T&gt; 里维护着一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">T[] _items</code>（真正存数据）和一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">int _size</code>（已经用了多少格）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Count ≠ Capacity</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Count</code> 是当前元素个数；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Capacity</code> 是内部数组的格子数，Capacity 总是 ≥ Count，预留空位就是为了「下次 Add 不用立刻扩容」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>泛型更安全</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;int&gt;</code> 只能放 int，取出来不需要强转；老的非泛型 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArrayList</code> 存值类型会装箱，已经过时，不要用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不是线程安全的</strong>：多线程同时 Add 可能丢数据或破坏内部数组，并发场景要加锁或换用并发集合。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-2 font-medium">执行流程拆解：调用一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">list.Add(item)</code> 时发生了什么？</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>检查 <code>_size == _items.Length</code>：内部数组还有空位吗？</li>
          <li>如果满了，触发扩容：新容量 = 旧容量为 0 时取 <strong>4</strong>，否则取<strong>旧容量 × 2</strong>。</li>
          <li>分配一块新数组，把旧元素逐个复制过去（<code>Array.Copy</code>），这一步是 <strong>O(n)</strong>。</li>
          <li>把元素写到 <code>_items[_size]</code>，然后 <code>_size++</code>。绝大多数 Add 都不会扩容，所以<strong>均摊复杂度 O(1)</strong>。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeWhy" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputWhy" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">复杂度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Add(item)</code></td>
                <td class="px-4 py-2 border border-slate-200">O(1) 均摊</td>
                <td class="px-4 py-2 border border-slate-200">末尾追加；扩容那次是 O(n)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list[i]</code></td>
                <td class="px-4 py-2 border border-slate-200">O(1)</td>
                <td class="px-4 py-2 border border-slate-200">直接按下标访问内部数组</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Insert(i, item)</code></td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">下标 i 后面的元素全部后移一位</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Remove(item) / RemoveAt(i)</code></td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">先查找或定位，再把后面的元素前移；删末尾 O(1)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Contains / IndexOf / Find</code></td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">从头到尾顺序比较</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Sort()</code></td>
                <td class="px-4 py-2 border border-slate-200">O(n log n)</td>
                <td class="px-4 py-2 border border-slate-200">原地排序（Introsort，不稳定）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          List&lt;T&gt; 就像一间<strong>会自动加座位的教室</strong>：学生人数是 Count，现有桌子数是 Capacity。开学时先摆 4 张桌子，坐满后发现又来人了，就订一批<strong>两倍大</strong>的新桌子，把所有人连同书包一起搬过去——搬家那一刻很累（O(n)），但平摊到每个新来的学生身上就很便宜（均摊 O(1)）。所以如果能提前知道「这学期大概来 1000 人」，直接订 1000 张桌子（预设 Capacity）最省事。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          C# 的 <code>List&lt;T&gt;</code> 几乎就是 JS 的 <code>Array</code>：<code>Add</code> ≈ <code>push</code>，<code>Insert(i, x)</code> ≈ <code>splice(i, 0, x)</code>，<code>RemoveAt(i)</code> ≈ <code>splice(i, 1)</code>，<code>Count</code> ≈ <code>length</code>，<code>Contains</code> ≈ <code>includes</code>，<code>IndexOf</code> ≈ <code>indexOf</code>。区别有三：① C# 列表是<strong>强类型</strong>的，一个 List&lt;int&gt; 里塞不进字符串；② 没有稀疏数组和 undefined，越界不是返回 undefined 而是<strong>抛异常</strong>；③ JS 引擎把扩容藏起来了，C# 把 Capacity 摆到明面上让你能手动优化。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          List&lt;T&gt; 对应 Go 的<strong>切片</strong> <code>[]int</code>，而且连扩容策略都神似：Go 的 <code>append</code> 在容量不够时也会分配更大的底层数组并复制，C# 的 <code>Add</code> 默认是容量翻倍。<code>len(s)</code> ≈ <code>Count</code>，<code>cap(s)</code> ≈ <code>Capacity</code>，<code>make([]int, 0, n)</code> ≈ <code>new List&lt;int&gt;(n)</code>。不同点是：Go 切片是「指针 + 长度 + 容量」的轻量视图，赋值共享底层数组；C# List&lt;T&gt; 是独立的堆对象，赋值共享对象本身（改一个另一个也变），想要副本得显式 <code>new List&lt;T&gt;(原列表)</code>。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          创建与集合初始化器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          List&lt;T&gt; 的创建方式有好几种：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new List&lt;T&gt;()</code> 空列表、<strong>集合初始化器</strong> <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">{ "a", "b" }</code> 直接给初始元素、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new List&lt;T&gt;(已有集合)</code> 复制一份、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new List&lt;T&gt;(容量)</code> 只预留空间。
          C# 9+ 还支持<strong>目标类型 new</strong>：变量类型已经写明时，可写成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;string&gt; xs = new() { "a" };</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCreate" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCreate" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          集合初始化器 <code>new List&lt;int&gt; { 1, 2, 3 }</code> 的本质是编译器帮你依次调用 <code>Add(1)</code>、<code>Add(2)</code>、<code>Add(3)</code>——所以它同样会经历「从容量 0 扩到 4」的过程。如果想一步到位指定初始内容与容量，可以 <code>new List&lt;int&gt;(capacity: 100)</code> 再 <code>AddRange(...)</code>。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>new List&lt;int&gt;(5)</code> 的 <code>5</code> 是<strong>容量</strong>，不是「放 5 个 0」！它的 <code>Count</code> 是 0，直接 <code>list[0]</code> 会越界。要创建填满默认值的列表请用 <code>Enumerable.Repeat(0, 5).ToList()</code>（需 <code>using System.Linq;</code>）。<br/>
          (2) 写成 <code>List&lt;int&gt; list = null;</code> 后再 <code>list.Add(1)</code> 会在运行时抛 <code>NullReferenceException</code>；默认用 <code>new()</code> 初始化，不要留 null。<br/>
          (3) <code>new List&lt;T&gt;(otherList)</code> 是<strong>浅拷贝</strong>：元素若为引用类型，两个列表里存的是同一批对象引用，改对象属性两边都受影响。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          增删改查：Add / Insert / Remove / Find
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          List&lt;T&gt; 的常用方法非常贴合业务直觉。先记住几个「容易混」的点：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Remove(item)</code> 只删<strong>第一个</strong>匹配项并返回 bool；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveAt(i)</code> 按下标删且没有返回值；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Find</code>/<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FindAll</code> 接收的是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Predicate&lt;T&gt;</code> 委托，传 Lambda 即可。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">返回值</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Add(x)</code></td>
                <td class="px-4 py-2 border border-slate-200">末尾追加一个元素</td>
                <td class="px-4 py-2 border border-slate-200">void</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>AddRange(items)</code></td>
                <td class="px-4 py-2 border border-slate-200">末尾追加一批元素（数组/集合）</td>
                <td class="px-4 py-2 border border-slate-200">void</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Insert(i, x)</code></td>
                <td class="px-4 py-2 border border-slate-200">在下标 i 处插入，原元素后移</td>
                <td class="px-4 py-2 border border-slate-200">void</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Remove(x)</code></td>
                <td class="px-4 py-2 border border-slate-200">删除第一个等于 x 的元素</td>
                <td class="px-4 py-2 border border-slate-200">bool（是否删到）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>RemoveAt(i)</code></td>
                <td class="px-4 py-2 border border-slate-200">删除下标 i 的元素</td>
                <td class="px-4 py-2 border border-slate-200">void</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>RemoveAll(match)</code></td>
                <td class="px-4 py-2 border border-slate-200">删除所有满足条件的元素</td>
                <td class="px-4 py-2 border border-slate-200">int（删了几个）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Contains(x) / IndexOf(x)</code></td>
                <td class="px-4 py-2 border border-slate-200">判断是否存在 / 找第一个下标</td>
                <td class="px-4 py-2 border border-slate-200">bool / int（找不到 -1）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Find(match) / FindAll(match)</code></td>
                <td class="px-4 py-2 border border-slate-200">按条件找第一个 / 找全部</td>
                <td class="px-4 py-2 border border-slate-200">T / List&lt;T&gt;</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>FindIndex(match)</code></td>
                <td class="px-4 py-2 border border-slate-200">按条件找第一个下标</td>
                <td class="px-4 py-2 border border-slate-200">int（找不到 -1）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeCrud" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCrud" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>Find</code> 找不到时返回的是 <code>default(T)</code>：引用类型返回 <code>null</code>，<code>int</code> 返回 <code>0</code>，<code>bool</code> 返回 <code>false</code>——<strong>它不会告诉你「没找到」还是「值恰好是 0」</strong>。要区分请用 <code>FindIndex(...) &gt;= 0</code>，或判断引用类型结果是否为 null。<br/>
          (2) <code>Remove(x)</code> 只删第一个匹配项；列表里有重复的 <code>"铁剑"</code> 时，另一把还在。要删光用 <code>RemoveAll(x =&gt; x == "铁剑")</code>。<br/>
          (3) 按下标操作（<code>Insert</code> / <code>RemoveAt</code> / 索引器）越界时，List 抛的是 <code>ArgumentOutOfRangeException</code>，不是数组的 <code>IndexOutOfRangeException</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>AddRange</code> ≈ <code>arr.push(...items)</code>；<code>RemoveAll(fn)</code> ≈ <code>arr = arr.filter(x =&gt; !fn(x))</code>，只不过 C# 是<strong>原地修改</strong>并返回删掉的数量；<code>Find</code> ≈ <code>arr.find(fn)</code>（但找不到是 <code>default(T)</code> 而非 undefined）；<code>FindAll</code> ≈ <code>arr.filter(fn)</code>；<code>FindIndex</code> ≈ <code>arr.findIndex(fn)</code>（同样返回 -1）。注意 JS 里 <code>pick</code> 类工具很多会返回新数组，而 List 的 FindAll 也是返回一个<strong>新 List</strong>（不修改原列表），这点反而和 filter 一样。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有内置的「按值删元素」，删除切片元素要自己拼：<code>s = append(s[:i], s[i+1:]...)</code>——这正好对应 C# 的 <code>RemoveAt(i)</code> 内部「把后面元素前移一位」。Go 里过滤切片通常写 <code>out := s[:0]; for _, v := range s { if keep(v) { out = append(out, v) } }</code>，对应 C# 的 <code>RemoveAll</code>。查找方面 Go 要手写循环，C# 的 List 直接给了 <code>Contains / IndexOf / Find / FindAll</code> 这套便利方法。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Count vs Capacity：扩容机制实战
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的示例把 List 的容量变化打印出来：可以看到空列表的 Capacity 是 0，第一次 Add 直接扩到 4，之后在 <strong>5、9、17…</strong> 这些位置翻倍。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Clear()</code> 只把 Count 置 0，<strong>容量不会自动缩小</strong>；<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveRange</code> 同样保留容量；想让内部数组缩回与 Count 匹配，显式调用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TrimExcess()</code>（会复制一次数组）。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCapacity" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCapacity" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          已知大致数量的场景，直接用「容量构造函数」一步到位：例如批量导入 500 条数据库记录时写 <code>var list = new List&lt;Player&gt;(500);</code>，再逐个 <code>Add</code> 或一次 <code>AddRange</code>。这样内部数组只分配一次，省掉 log₂(500/4) ≈ 7 次扩容与整块复制。反之，List 要<strong>长期复用</strong>（如缓冲区）时，清空用 <code>Clear()</code> 即可——容量会保留，下次填数据不再重新分配。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code>Capacity</code> 是可写属性：<code>list.Capacity = 100;</code> 也能扩容，但设得比 Count 小会抛 <code>ArgumentOutOfRangeException</code>；<code>list.Capacity = list.Count;</code> 等价于手动收缩。日常更推荐用构造函数预设容量，或 <code>TrimExcess()</code> 收缩，语义更清晰。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          转换、映射与只读视图：ToArray / ConvertAll / AsReadOnly
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          和数组、其他集合之间来回转换是日常高频操作。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToArray()</code> 是 List 的实例方法，返回新数组；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToList()</code> 是 LINQ 扩展方法（需 <code>using System.Linq;</code>），主要用在数组/IEnumerable 上；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ConvertAll</code> 相当于「带类型转换的 map」，返回新 List；
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">AsReadOnly()</code> 返回一个<strong>只读包装</strong>（不复制数据），适合在 API 返回值里对外暴露内部列表。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeConvert" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputConvert" title="📟 Terminal" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          对外返回集合时，优先把返回类型声明为 <code>IReadOnlyList&lt;T&gt;</code> 或 <code>IEnumerable&lt;T&gt;</code>，需要强约束时再 <code>AsReadOnly()</code>——注意它只是「包装」，调用方如果还持有原 List 引用仍能修改，包装视图也会跟着变。想要真正不可变的快照，用 <code>System.Collections.Immutable</code> 里的 <code>ImmutableList&lt;T&gt;</code> 或直接 <code>ToArray()</code> 复制一份。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>AsReadOnly()</code> 是<strong>视图</strong>不是副本：原 List 一变，只读视图里的内容立刻跟着变；它只是禁止你通过该视图调用 Add/Remove。<br/>
          (2) <code>ConvertAll</code> 与 <code>Select</code> 不同：<code>ConvertAll</code> 立即执行并返回 <code>List&lt;TResult&gt;</code>，不是延迟执行的 LINQ 序列。<br/>
          (3) <code>List&lt;T&gt;.ToList()</code> 存在但要 <code>using System.Linq;</code>；不写 using 时编译器会提示找不到扩展方法 ToList。
          </p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          排序：Sort 与比较器 / Lambda
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">list.Sort()</code> 是<strong>原地排序</strong>。对 <code>int</code>、<code>string</code> 等实现了 <code>IComparable&lt;T&gt;</code> 的类型可以直接调用；自定义对象要么实现 <code>IComparable&lt;T&gt;</code>，要么调用 <code>Sort(Comparison&lt;T&gt;)</code> 传入比较 Lambda，或者 <code>Sort(IComparer&lt;T&gt;)</code> 传入比较器对象。
          比较 Lambda 的约定是：<strong>返回负数表示 a 排在 b 前面，正数表示 a 排在 b 后面，0 表示相等</strong>，与 JS 的 <code>arr.sort((a, b) =&gt; a - b)</code> 完全一致。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeSort" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSort" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list.Sort()</code></td>
                <td class="px-4 py-2 border border-slate-200">int / string / 实现了 IComparable&lt;T&gt; 的类型，默认升序</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list.Sort((a, b) =&gt; ...)</code></td>
                <td class="px-4 py-2 border border-slate-200">最常用，临时指定排序规则（Comparison&lt;T&gt; 委托）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list.Sort(IComparer&lt;T&gt;)</code></td>
                <td class="px-4 py-2 border border-slate-200">排序规则需要复用/作为参数传递时，写一个比较器类</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>list.Sort((a, b) =&gt; string.Compare(a, b, StringComparer.Ordinal))</code></td>
                <td class="px-4 py-2 border border-slate-200">字符串需要指定文化/大小写规则时（Ordinal / OrdinalIgnoreCase）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>Sort()</code> 会<strong>改变原列表顺序</strong>。如果调用方还需要原顺序，先 <code>new List&lt;T&gt;(list)</code> 复制再排（或用 LINQ 的 <code>OrderBy</code> 生成新序列）。<br/>
          (2) 对没有实现 <code>IComparable</code> 的自定义类型调用无参 <code>Sort()</code>，运行时会抛 <code>InvalidOperationException</code>（Failed to compare two elements in the array）。必须传比较器。<br/>
          (3) 比较 Lambda 必须满足<strong>一致的传递关系</strong>（a&lt;b、b&lt;c 则 a&lt;c）。Comparator 不稳定/结果不一致时，运行时会抛 <code>ArgumentException</code>（IComparer.Compare() method returns inconsistent results）或排序结果错乱。<br/>
          (4) List.Sort 是<strong>不稳定排序</strong>（相等元素相对顺序不保证）。需要稳定排序请用 LINQ 的 <code>OrderBy</code>（稳定）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>list.Sort((a, b) =&gt; ...)</code> 和 JS 的 <code>arr.sort((a, b) =&gt; ...)</code> 用法一模一样——都是原地修改、比较函数返回负数/正数/0。JS 的 <code>sort()</code> 默认会把元素<strong>转成字符串</strong>再比（<code>[10, 2].sort()</code> 得 <code>[10, 2]</code> 的坑），C# 的 <code>Sort()</code> 则按数值正确比较，不会踩这个坑。另外 C# 的 <code>a.CompareTo(b)</code> 比手写 <code>a - b</code> 更安全（不会溢出）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 1.21+ 的标准排序是 <code>slices.SortFunc(items, func(a, b T) int { ... })</code>，返回值约定和 C# 的 <code>Comparison&lt;T&gt;</code> 一模一样：负数表示 a 在前。旧版 Go 用 <code>sort.Slice(items, func(i, j int) bool { ... })</code>，用 <code>less</code> 布尔值表达；C# 虽然也能用 <code>IComparer</code> 三态比较，但日常 Lambda 写法更接近 <code>slices.SortFunc</code>。另外 Go 的 <code>sort.SliceStable</code> 对应 C# 的 <code>OrderBy</code>，<code>sort.Slice</code> / <code>slices.SortFunc</code> 和 C# <code>List.Sort</code> 一样不保证稳定。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          遍历与修改陷阱：foreach 里不能增删
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          List&lt;T&gt; 的枚举器（Enumerator）内部维护一个<strong>版本号</strong>：每次 Add / Insert / Remove / Clear 都会让版本号 +1。枚举器每次 <code>MoveNext</code> 时都会检查版本号是否与开始遍历时一致，不一致就立刻抛 <code>InvalidOperationException</code>（集合已修改；可能无法执行枚举操作）。
        </p>
        <p class="text-slate-600 mb-2 font-medium">执行流程拆解：为什么删掉一个元素后下一次循环就炸？</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>foreach</code> 开始时记录版本号 v1。</li>
          <li>第 1 轮取到元素 <code>1</code>（奇数，不删）。</li>
          <li>第 2 轮取到元素 <code>2</code>，执行 <code>nums.Remove(2)</code> → 列表版本号变为 v2，元素前移。</li>
          <li>下一次 <code>MoveNext</code> 发现 v2 ≠ v1 → 抛 <code>InvalidOperationException</code>，循环中断。此时列表里只删掉了 2，后面的 4、6 还没处理。</li>
        </ol>

        <div class="mb-4">
          <Code language="csharp" :code="codeIterate" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputIterate" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          遍历时想筛选/删除元素，按场景三选一：① 条件删除 → <code>RemoveAll(predicate)</code>，一次遍历、最简洁；② 按下标边遍历边删 → <strong>从后往前</strong> <code>for (int i = list.Count - 1; i &gt;= 0; i--)</code>，倒序删不会让未访问的元素错位；③ 逻辑复杂、需要同时做别的操作 → 先 <code>ToList()</code> 复制一份再遍历副本、修改原列表。千万别「正序 for + RemoveAt」——删完元素后后面整体前移，下一轮会跳过元素。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>foreach (var x in list) { list.Add(...); }</code> 同样抛 <code>InvalidOperationException</code>——<strong>改元素属性</strong>（引用类型）没问题，但增删列表结构不行。<br/>
          (2) 正序 <code>for (int i = 0; i &lt; list.Count; i++) { if (条件) list.RemoveAt(i); }</code> 不会抛异常，但会<strong>漏元素</strong>：删掉 i 后原 i+1 移到位置 i，循环 i++ 直接跳过它。要正序删就手动 <code>i--</code>。<br/>
          (3) 多线程：一个线程遍历时另一个线程 Add/Remove 也可能触发版本号异常或读脏数据，List&lt;T&gt; 不保证线程安全。
          </p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          List&lt;T&gt; vs 数组，与常见性能建议
        </h2>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特性</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">T[] 数组</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">List&lt;T&gt;</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">长度</td>
                <td class="px-4 py-2 border border-slate-200">创建后固定</td>
                <td class="px-4 py-2 border border-slate-200">自动增长（可 TrimExcess 收缩）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">内存</td>
                <td class="px-4 py-2 border border-slate-200">恰好 Length</td>
                <td class="px-4 py-2 border border-slate-200">内部数组 + 可能预留空位</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">增删元素</td>
                <td class="px-4 py-2 border border-slate-200">不支持</td>
                <td class="px-4 py-2 border border-slate-200">Add / Insert / Remove 等齐全</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">索引访问</td>
                <td class="px-4 py-2 border border-slate-200">O(1)，越界抛 IndexOutOfRangeException</td>
                <td class="px-4 py-2 border border-slate-200">O(1)，越界抛 ArgumentOutOfRangeException</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">支持 ^1 与区间</td>
                <td class="px-4 py-2 border border-slate-200">支持</td>
                <td class="px-4 py-2 border border-slate-200">支持</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">内存/性能开销</td>
                <td class="px-4 py-2 border border-slate-200">最小</td>
                <td class="px-4 py-2 border border-slate-200">只多一次委托调用/少量字段，通常可忽略</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">适用场景</td>
                <td class="px-4 py-2 border border-slate-200">数量固定（一周 7 天、RGB 3 通道）、网格、热路径缓冲区</td>
                <td class="px-4 py-2 border border-slate-200">数量会变化、需要频繁增删查的日常集合</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 font-medium">性能建议速查：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>预设容量</strong>：已知元素量级用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new List&lt;T&gt;(n)</code>，避免多次扩容整块复制。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>优先尾部操作</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add</code>、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveAt(Count - 1)</code> 接近 O(1)；尽量别在头部 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Insert(0, x)</code>，那是 O(n)。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>批量追加用 AddRange</strong>：比循环 Add 少一些方法调用与检查；从已有数组初始化更直接 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new List&lt;T&gt;(array)</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>循环内查找是 O(n)</strong>：大集合上反复 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Contains</code>/<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Remove</code> 会变成 O(n²)，下一节用 Dictionary / HashSet 把查找降到 O(1)。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>只读对外暴露</strong>：方法返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IReadOnlyList&lt;T&gt;</code>，别直接返回内部 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">List&lt;T&gt;</code> 让调用方随手改你的内部状态。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>复用缓冲</strong>：长期用的 List 清空用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Clear()</code>，保留容量避免重复分配；只是临时用完就丢的列表不必折腾 TrimExcess。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codePerf" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPerf" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          <strong>默认选 List&lt;T&gt;</strong>，只有「数量编译期/设计期就固定 + 需要极致紧凑内存或作为 Span 数据源」时才选数组。不要为了「省一点内存」把简单代码写成固定长度数组再手动 <code>Array.Resize</code>——那正是 List&lt;T&gt; 已经帮你做好、并且做得更好的事。<br/>
          另外，<code>Add</code> 前调用 <code>EnsureCapacity(n)</code>（.NET 6+）可以一次把容量扩到位：<code>list.EnsureCapacity(list.Count + batch.Length)</code>，比逐次翻倍更精准。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          上面的 Stopwatch 计时在不同机器上会有波动，但 <code>Capacity</code> 的结果是确定的：200000 个元素不预设容量会扩到 <strong>262144</strong>（2 的幂），意味着内部数组被重新分配并复制了十几次。运行时间差了 1~2 ms 看似不大，但在十万级以上的高频请求或游戏帧循环里，这种无谓的 GC 分配就是会被放大的开销。
          </p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：背包系统（筛选 / 排序 / 消耗 / 统计）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本节知识点串起来：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">FindAll</code> 筛选分类、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Sort</code> + 多关键字 Lambda 排序、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">with</code> 表达式更新不可变 record、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveAt</code> / <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">RemoveAll</code> 清理背包。注意这里用了 record 的 <code>with</code> 生成新对象再替换回列表，避免直接改属性带来的共享引用问题。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePractical" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPractical" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          背包相关的 List 操作就像整理行李箱：<code>FindAll</code> 是「把消耗品全拿出来摆一排」，<code>Sort</code> 是「按价格从贵到便宜叠好」，<code>RemoveAt</code> 是「用完了就把这格清空」。而「在 foreach 里删元素会炸」就像你一边从收纳盒里抽东西、一边把盒子换掉——清单和盒子对不上号，系统只能举手报错。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          这个实战在 Go 里等价于一个 <code>[]Item</code> 切片：<code>FindAll</code> ≈ 手动循环收集新切片，<code>Sort</code> ≈ <code>slices.SortFunc(bag, func(a, b Item) int { return b.Price - a.Price })</code>，<code>with</code> 更新 record ≈ 复制结构体改字段再写回 <code>bag[idx] = newItem</code>。<code>record</code> 的不可变 + 值相等特性在 Go 里靠 struct 值语义自然获得；C# 里用 <code>record</code> / <code>init</code> 属性模拟同样的安全风格。
          </p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与最佳实践
        </h2>

        <div class="space-y-4 mb-4">
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 1：下标越界 / 负下标 / 忘记 ^1 取末尾</p>
            <Code language="csharp" :code="badList1" title="Bad.cs" />
          </div>
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 2：容量构造当初始元素、列表赋值当复制、对象排序不传比较器</p>
            <Code language="csharp" :code="badList2" title="Bad.cs" />
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>List&lt;T&gt;</code> 不是线程安全的：多个线程同时 <code>Add</code> 可能导致元素丢失、内部数组长度错乱；并发读写请用 <code>lock</code> 或 <code>System.Collections.Concurrent</code> / <code>System.Collections.Immutable</code>。<br/>
          (2) 别把 List 当队列在头部 <code>Insert(0, x)</code> / <code>RemoveAt(0)</code> 频繁操作：每次都是 O(n) 整体搬移。需要先进先出请用下一节的 <code>Queue&lt;T&gt;</code>，双端操作用 <code>LinkedList&lt;T&gt;</code>。<br/>
          (3) <code>List&lt;T&gt;</code> 里存的是引用类型时，<code>new List&lt;T&gt;(old)</code> / <code>ToArray()</code> 都只做<strong>浅拷贝</strong>——两个集合指向同一批对象。深拷贝需要自己 clone 每个元素（如 <code>old.ConvertAll(e =&gt; e with { })</code> 对 record）或使用序列化。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          1. <strong>初始化就写好类型和容量</strong>：<code>var list = new List&lt;Player&gt;(100);</code>；不需要初始元素就别传元素。<br/>
          2. <strong>查找用 Find/FindIndex 而不是手写 for 循环</strong>，删除用 RemoveAll，排序用带 Lambda 的 Sort——语义清晰且编译器/JIT 可优化。<br/>
          3. <strong>对外暴露 IReadOnlyList&lt;T&gt;</strong>，内部状态不被外部意外修改；确实需要副本再 ToArray()/ToList()。<br/>
          4. <strong>遍历中不增删</strong>：要删就 RemoveAll 或倒序 for；要改属性（引用类型）可直接改。<br/>
          5. <strong>方法内大量重复 Contains/Remove 时停下来想一想</strong>：O(n) × n 次 = O(n²)，换 Dictionary/HashSet 通常是数量级提升。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          从 JS/TS 切过来最容易踩的三个坑：① <strong>越界直接抛异常</strong>，不是 quietly 返回 undefined；② <strong>找不到不是 undefined</strong>——<code>Find</code> 对 int 返回 0、对引用类型返回 null，要靠 FindIndex 判断；③ <strong>没有自动去重/链式方法</strong>——JS 的 <code>filter/map/sort</code> 链在 C# 里有 <code>FindAll/ConvertAll/Sort</code>，但更地道、更强大的写法是下一阶段 LINQ 的 <code>Where/Select/OrderBy</code>。
          </p>
        </aside>
      </section>

      <!-- 11 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>List&lt;T&gt; = 动态数组：内部 <code>T[] _items</code> + <code>int _size</code>；<code>Count</code> 是元素数，<code>Capacity</code> 是内部数组长度；首次 Add 容量 4，满了翻倍。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>创建：<code>new List&lt;T&gt;()</code>、集合初始化器 <code>{ ... }</code>、<code>new List&lt;T&gt;(已有集合)</code>（浅拷贝）、<code>new List&lt;T&gt;(capacity)</code>（只是预留容量，Count 仍为 0）、目标类型 <code>new()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>增删改查：<code>Add / AddRange / Insert / Remove / RemoveAt / RemoveAll / Contains / IndexOf / Find / FindAll / FindIndex</code>；Find 找不到返回 <code>default(T)</code>，用 FindIndex 或判空来区分。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>排序：<code>Sort()</code> 原地、不稳定；自定义规则传 <code>(a, b) =&gt; ...</code>（负数 a 在前）；对未实现 IComparable 的类型必须传比较器；需要稳定排序/不修改原列表用 LINQ <code>OrderBy</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>遍历中增删会因版本号变化抛 <code>InvalidOperationException</code>；用 <code>RemoveAll</code>、倒序 for、或遍历 <code>ToList()</code> 副本解决。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>性能：已知数量预设 Capacity（或 EnsureCapacity）；尾部操作优先；避免头部 Insert/RemoveAt；查找 O(n) 场景换哈希集合；对外返回 <code>IReadOnlyList&lt;T&gt;</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>转换：<code>ToArray()</code>（实例方法）、<code>ToList()</code>（LINQ 扩展，需 using System.Linq）、<code>ConvertAll</code>（映射新列表）、<code>ForEach</code>、<code>AsReadOnly</code>（只读包装，非副本）。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节进入<strong>Dictionary 与 HashSet</strong>：当你要「按 key 查值」而不是「按顺序存一串」时，List 的 O(n) 查找就不够看了。哈希表把平均查找降到 O(1)，HashSet 则负责去重与集合运算——它们和 List 一起，构成了日常 C# 开发最常用的三大集合。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-3-8-reflection-attributes'" text="← 上一节：特性与反射" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-2-dictionary'" text="下一节：Dictionary 与 HashSet →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 List：动态数组原理" },
  { id: "sec-2", name: "创建与集合初始化器" },
  { id: "sec-3", name: "增删改查" },
  { id: "sec-4", name: "Count vs Capacity 扩容机制" },
  { id: "sec-5", name: "转换与只读视图" },
  { id: "sec-6", name: "排序与比较器" },
  { id: "sec-7", name: "遍历与修改陷阱" },
  { id: "sec-8", name: "List vs 数组与性能建议" },
  { id: "sec-9", name: "实战：背包系统" },
  { id: "sec-10", name: "常见错误与最佳实践" },
  { id: "sec-11", name: "小结" },
]

const codeWhy = `using System;
using System.Collections.Generic;

// 数组：长度写死在创建时
int[] arr = { 10, 20 };
// arr[2] = 30;   // 编译不过：数组没有 Add 方法

// List<T>：可以一直追加，内部自动扩容
List<int> list = new List<int> { 10, 20 };
list.Add(30);
list.Add(40);
Console.WriteLine($"list.Count = {list.Count}");                       // 4
Console.WriteLine($"list[2] = {list[2]}, list[^1] = {list[^1]}");    // 30, 40
Console.WriteLine($"包含 20: {list.Contains(20)}");                    // True
Console.WriteLine($"list.Capacity = {list.Capacity}");                // 4
list.Add(50);
Console.WriteLine($"再加一个后 Capacity = {list.Capacity}");          // 8（翻倍）`

const outputWhy = `list.Count = 4
list[2] = 30, list[^1] = 40
包含 20: True
list.Capacity = 4
再加一个后 Capacity = 8`

const codeCreate = `using System;
using System.Collections.Generic;

// 1) 空列表：第一次 Add 时才分配内部数组
List<string> empty = new List<string>();
Console.WriteLine($"empty: Count={empty.Count}, Capacity={empty.Capacity}"); // 0, 0

// 2) 集合初始化器：最常用
List<int> nums = new List<int> { 3, 1, 4, 1, 5 };
Console.WriteLine($"nums: [{string.Join(", ", nums)}]");                  // [3, 1, 4, 1, 5]

// 3) 从已有数组复制一份（浅拷贝）
string[] arr = { "长剑", "盾牌" };
List<string> copied = new List<string>(arr);
copied.Add("药水");
Console.WriteLine($"arr.Length={arr.Length}, copied.Count={copied.Count}"); // 2, 3

// 4) 预设容量：只分配空间，元素个数仍是 0
List<int> reserved = new List<int>(10);
Console.WriteLine($"reserved: Count={reserved.Count}, Capacity={reserved.Capacity}"); // 0, 10

// 5) 目标类型 new（C# 9+）：左边写了类型，右边可省略
List<string> compact = new() { "火球", "冰箭" };
Console.WriteLine($"compact: [{string.Join(", ", compact)}]");            // [火球, 冰箭]`

const outputCreate = `empty: Count=0, Capacity=0
nums: [3, 1, 4, 1, 5]
arr.Length=2, copied.Count=3
reserved: Count=0, Capacity=10
compact: [火球, 冰箭]`

const codeCrud = `using System;
using System.Collections.Generic;

List<string> bag = new List<string> { "铁剑", "治疗药水" };

// --- 增加 ---
bag.Add("火把");                              // 末尾追加一个
bag.AddRange(new[] { "面包", "铁剑" });       // 末尾追加一批
bag.Insert(1, "地图");                        // 下标 1 处插入，后面元素后移

Console.WriteLine($"背包: [{string.Join(", ", bag)}]");
Console.WriteLine($"Count = {bag.Count}");

// --- 查找 ---
Console.WriteLine($"包含火把: {bag.Contains("火把")}");       // True
Console.WriteLine($"第一个铁剑下标: {bag.IndexOf("铁剑")}");  // 0
Console.WriteLine($"钥匙下标: {bag.IndexOf("钥匙")}");        // -1（找不到）

// --- 删除 ---
bool removed = bag.Remove("铁剑");            // 只删第一个匹配项
Console.WriteLine($"Remove 铁剑: {removed}");
Console.WriteLine($"Remove 后: [{string.Join(", ", bag)}]");

bag.RemoveAt(0);                              // 按下标删除
Console.WriteLine($"RemoveAt(0) 后: [{string.Join(", ", bag)}]");

// --- 条件查找：Find / FindAll / FindIndex ---
List<int> prices = new List<int> { 120, 35, 80, 15, 200 };
int firstExpensive = prices.Find(p => p > 70);
List<int> cheap = prices.FindAll(p => p <= 80);
int index80 = prices.FindIndex(p => p == 80);
Console.WriteLine($"第一个 >70 的价格: {firstExpensive}");
Console.WriteLine($"<=80 的价格: [{string.Join(", ", cheap)}]");
Console.WriteLine($"80 所在下标: {index80}");`

const outputCrud = `背包: [铁剑, 地图, 治疗药水, 火把, 面包, 铁剑]
Count = 6
包含火把: True
第一个铁剑下标: 0
钥匙下标: -1
Remove 铁剑: True
Remove 后: [地图, 治疗药水, 火把, 面包, 铁剑]
RemoveAt(0) 后: [治疗药水, 火把, 面包, 铁剑]
第一个 >70 的价格: 120
<=80 的价格: [35, 80, 15]
80 所在下标: 2`

const codeCapacity = `using System;
using System.Collections.Generic;

List<int> list = new List<int>();

for (int i = 0; i < 9; i++)
{
    list.Add(i);
    Console.WriteLine($"Add {i}: Count={list.Count}, Capacity={list.Capacity}");
}

// 删到只剩 2 个：Capacity 不会自动缩小
list.RemoveRange(2, list.Count - 2);
Console.WriteLine($"RemoveRange 后: Count={list.Count}, Capacity={list.Capacity}");

// TrimExcess：把 Capacity 收缩到 Count（复制一次数组）
list.TrimExcess();
Console.WriteLine($"TrimExcess 后: Count={list.Count}, Capacity={list.Capacity}");`

const outputCapacity = `Add 0: Count=1, Capacity=4
Add 1: Count=2, Capacity=4
Add 2: Count=3, Capacity=4
Add 3: Count=4, Capacity=4
Add 4: Count=5, Capacity=8
Add 5: Count=6, Capacity=8
Add 6: Count=7, Capacity=8
Add 7: Count=8, Capacity=8
Add 8: Count=9, Capacity=16
RemoveRange 后: Count=2, Capacity=16
TrimExcess 后: Count=2, Capacity=2`

const codeConvert = `using System;
using System.Collections.Generic;
using System.Linq;

List<int> nums = new List<int> { 5, 2, 9 };

// ToArray：复制成数组，改动互不影响
int[] arr = nums.ToArray();
arr[0] = 100;
Console.WriteLine($"nums[0]={nums[0]}, arr[0]={arr[0]}");              // 5, 100

// new List<T>(原列表)：复制成新列表
List<int> copy = new List<int>(nums);
copy.Add(7);
Console.WriteLine($"nums.Count={nums.Count}, copy.Count={copy.Count}"); // 3, 4

// ConvertAll：把每个元素映射成新值（类似 JS 的 map）
List<string> labels = nums.ConvertAll(n => $"#{n}");
Console.WriteLine($"labels: [{string.Join(", ", labels)}]");          // [#5, #2, #9]

// ForEach：对每个元素执行动作（类似 JS 的 forEach）
nums.ForEach(n => Console.Write($"{n * 10} "));
Console.WriteLine();

// AsReadOnly：只读包装（不复制数据），对外暴露时防止被改
IReadOnlyList<int> readOnly = nums.AsReadOnly();
Console.WriteLine($"只读视图数量: {readOnly.Count}, 第 2 个: {readOnly[1]}");

// 数组 → List：LINQ 扩展方法 ToList（需 using System.Linq）
List<int> fromArr = new[] { 1, 2, 3 }.ToList();
fromArr.Add(4);
Console.WriteLine($"fromArr: [{string.Join(", ", fromArr)}]");        // [1, 2, 3, 4]`

const outputConvert = `nums[0]=5, arr[0]=100
nums.Count=3, copy.Count=4
labels: [#5, #2, #9]
50 20 90
只读视图数量: 3, 第 2 个: 2
fromArr: [1, 2, 3, 4]`

const codeSort = `using System;
using System.Collections.Generic;

// 1) 基础类型默认升序
List<int> scores = new List<int> { 88, 42, 95, 67 };
scores.Sort();
Console.WriteLine($"升序: [{string.Join(", ", scores)}]");          // [42, 67, 88, 95]

// 2) 传入 Comparison<T> Lambda：降序
scores.Sort((a, b) => b.CompareTo(a));
Console.WriteLine($"降序: [{string.Join(", ", scores)}]");          // [95, 88, 67, 42]

// 3) 多关键字：先按长度，再按字母（Ordinal 保证结果稳定）
List<string> names = new List<string> { "Zed", "Amy", "Bob", "Al" };
names.Sort((a, b) =>
{
    int byLength = a.Length.CompareTo(b.Length);
    return byLength != 0 ? byLength : string.Compare(a, b, StringComparison.Ordinal);
});
Console.WriteLine($"按长度+字母: [{string.Join(", ", names)}]");     // [Al, Amy, Bob, Zed]

// 4) 对象列表按属性排序
List<Enemy> enemies = new List<Enemy>
{
    new("史莱姆", 30, 12),
    new("蝙蝠", 15, 25),
    new("哥布林", 50, 8)
};
enemies.Sort((x, y) => x.Hp.CompareTo(y.Hp));   // 按血量升序
foreach (Enemy e in enemies)
{
    Console.WriteLine($"{e.Name}: HP={e.Hp}, 速度={e.Speed}");
}

// 5) 不影响原列表的排序：先复制一份
List<int> sortedCopy = new List<int>(scores);
sortedCopy.Sort();
Console.WriteLine($"原列表仍是降序: {scores[0]} > {scores[1]}, 副本首项: {sortedCopy[0]}");

sealed record Enemy(string Name, int Hp, int Speed);`

const outputSort = `升序: [42, 67, 88, 95]
降序: [95, 88, 67, 42]
按长度+字母: [Al, Amy, Bob, Zed]
蝙蝠: HP=15, 速度=25
史莱姆: HP=30, 速度=12
哥布林: HP=50, 速度=8
原列表仍是降序: 95 > 88, 副本首项: 42`

const codeIterate = `using System;
using System.Collections.Generic;
using System.Linq;

List<int> nums = new List<int> { 1, 2, 3, 4, 5, 6 };

// ❌ 在 foreach 中删元素：枚举器检测到版本号变化，抛异常
try
{
    foreach (int n in nums)
    {
        if (n % 2 == 0) nums.Remove(n);
    }
}
catch (InvalidOperationException)
{
    Console.WriteLine("foreach 中 Remove 失败: InvalidOperationException");
}
Console.WriteLine($"异常后 nums: [{string.Join(", ", nums)}]");

// ✅ 方案 1：RemoveAll 一次遍历删干净（最简单）
int removed = nums.RemoveAll(n => n % 2 == 0);
Console.WriteLine($"RemoveAll 删除 {removed} 个，剩余: [{string.Join(", ", nums)}]");

// ✅ 方案 2：倒序 for 按下标删除（不会错位）
for (int i = nums.Count - 1; i >= 0; i--)
{
    if (nums[i] > 3) nums.RemoveAt(i);
}
Console.WriteLine($"倒序 RemoveAt 后: [{string.Join(", ", nums)}]");

// ✅ 方案 3：遍历副本，修改原列表
List<int> data = new List<int> { 10, 11, 12, 13 };
foreach (int n in data.ToList())
{
    if (n % 2 == 1) data.Remove(n);
}
Console.WriteLine($"遍历副本删除后: [{string.Join(", ", data)}]");`

const outputIterate = `foreach 中 Remove 失败: InvalidOperationException
异常后 nums: [1, 3, 4, 5, 6]
RemoveAll 删除 2 个，剩余: [1, 3, 5]
倒序 RemoveAt 后: [1, 3]
遍历副本删除后: [10, 12]`

const codePerf = `using System;
using System.Collections.Generic;
using System.Diagnostics;

const int N = 200_000;

// 不预设容量：经历多次扩容（4 → 8 → 16 → ... → 262144）
var sw1 = Stopwatch.StartNew();
List<int> noCapacity = new List<int>();
for (int i = 0; i < N; i++) noCapacity.Add(i);
sw1.Stop();

// 预设容量：内部数组一次分配到位
var sw2 = Stopwatch.StartNew();
List<int> withCapacity = new List<int>(N);
for (int i = 0; i < N; i++) withCapacity.Add(i);
sw2.Stop();

Console.WriteLine($"未预设容量: Capacity={noCapacity.Capacity}, 耗时 {sw1.ElapsedMilliseconds} ms");
Console.WriteLine($"预设容量:   Capacity={withCapacity.Capacity}, 耗时 {sw2.ElapsedMilliseconds} ms");`

const outputPerf = `未预设容量: Capacity=262144, 耗时 <约 2 ms>
预设容量:   Capacity=200000, 耗时 <约 1 ms>
（耗时随机器波动；重点看 Capacity：262144 vs 200000，预设容量省掉了多次扩容复制）`

const codePractical = `using System;
using System.Collections.Generic;

// 背包系统：筛选、排序、消耗、统计
List<Item> bag = new List<Item>
{
    new("治疗药水", "消耗品", 30, 2),
    new("铁剑", "武器", 120, 1),
    new("面包", "消耗品", 10, 5),
    new("钢剑", "武器", 300, 1),
    new("解毒剂", "消耗品", 45, 1)
};

// 1) FindAll：挑出所有消耗品
List<Item> consumables = bag.FindAll(item => item.Category == "消耗品");
Console.WriteLine($"消耗品 {consumables.Count} 件: {string.Join(", ", consumables.ConvertAll(i => i.Name))}");

// 2) Sort + 多条件 Lambda：先按价格降序，价格相同按名字
bag.Sort((a, b) =>
{
    int byPrice = b.Price.CompareTo(a.Price);
    return byPrice != 0 ? byPrice : string.Compare(a.Name, b.Name, StringComparison.Ordinal);
});
Console.WriteLine("按价格从高到低:");
foreach (Item item in bag)
{
    Console.WriteLine($"  {item.Name} x{item.Count} ({item.Price} 金币)");
}

// 3) 使用药水：数量减一，用光则移除
string useName = "治疗药水";
int idx = bag.FindIndex(i => i.Name == useName);
if (idx >= 0)
{
    Item target = bag[idx];
    if (target.Count > 1)
    {
        bag[idx] = target with { Count = target.Count - 1 };   // record with 生成新对象
    }
    else
    {
        bag.RemoveAt(idx);
    }
    Item? remaining = bag.Find(i => i.Name == useName);
    Console.WriteLine($"使用 {useName} 后，剩余数量: {remaining?.Count ?? 0}");
}

// 4) RemoveAll：防御性清理数量为 0 的条目
int cleaned = bag.RemoveAll(i => i.Count <= 0);
Console.WriteLine($"清理空条目: {cleaned} 个，背包共 {bag.Count} 种物品");

// 5) 统计总价值
long totalValue = 0;
foreach (Item item in bag) totalValue += (long)item.Price * item.Count;
Console.WriteLine($"背包总价值: {totalValue} 金币");

sealed record Item(string Name, string Category, int Price, int Count);`

const outputPractical = `消耗品 3 件: 治疗药水, 面包, 解毒剂
按价格从高到低:
  钢剑 x1 (300 金币)
  铁剑 x1 (120 金币)
  解毒剂 x1 (45 金币)
  治疗药水 x2 (30 金币)
  面包 x5 (10 金币)
使用 治疗药水 后，剩余数量: 1
清理空条目: 0 个，背包共 5 种物品
背包总价值: 545 金币`

const badList1 = `using System;
using System.Collections.Generic;

List<int> nums = new List<int> { 10, 20, 30 };

// ❌ 下标越界：List 抛 ArgumentOutOfRangeException
try
{
    Console.WriteLine(nums[3]);       // 合法下标只有 0、1、2
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("List 越界: ArgumentOutOfRangeException");
}

// ❌ RemoveAt 负下标同样抛异常
try
{
    nums.RemoveAt(-1);
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("RemoveAt 负下标: ArgumentOutOfRangeException");
}

// ✅ 取最后一个元素用 ^1，删除前先确认下标范围
Console.WriteLine($"最后一个: {nums[^1]}");
Console.WriteLine($"Count = {nums.Count}");`

const badList2 = `using System;
using System.Collections.Generic;

// ❌ 陷阱 1：new List<int>(5) 不是"5 个 0"，而是"容量 5 的空列表"
List<int> a = new List<int>(5);
Console.WriteLine($"a.Count = {a.Count}, a.Capacity = {a.Capacity}");  // 0, 5

// ❌ 陷阱 2：直接赋值是共享同一个列表
List<int> shared = a;
shared.Add(1);
Console.WriteLine($"a.Count = {a.Count}");                             // 1（被连带修改）

// ✅ 想复制要显式 new List<int>(a) 或 a.ToList()
List<int> copy = new List<int>(a);
copy.Add(2);
Console.WriteLine($"a.Count = {a.Count}, copy.Count = {copy.Count}");  // 1, 2

// ❌ 陷阱 3：复杂对象排序不传比较器
List<Enemy> enemies = new List<Enemy> { new("蝙蝠", 15), new("哥布林", 50) };
try
{
    enemies.Sort();    // Enemy 未实现 IComparable → InvalidOperationException
}
catch (InvalidOperationException)
{
    Console.WriteLine("Sort 失败: InvalidOperationException");
}

// ✅ 传入 Lambda 比较器
enemies.Sort((x, y) => x.Hp.CompareTo(y.Hp));
Console.WriteLine($"血量最少: {enemies[0].Name}");

sealed record Enemy(string Name, int Hp);`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🧩 LINQ 分组、连接与聚合</h1>
          <p class="text-sm text-slate-500 mt-1">
            GroupBy / ToLookup 分组、Join / GroupJoin 连接、Aggregate 与数值聚合、Zip 与集合运算、查询语法 join/group/let/into
          </p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full whitespace-nowrap">阶段4 · 第6节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要分组、连接与聚合 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要分组、连接与聚合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节的 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Where / Select / OrderBy</code>
          解决的是「逐条筛选、变形、排序」。但真实业务里更常见的是<strong>汇总型问题</strong>：
          「每个分类各卖了多少单、总金额多少？」「哪些客户下过单但没有匹配到用户表？」「每个接口的平均耗时是多少？」
          这些问题需要三组新武器：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LINQ 运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SQL 对应</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">分组</td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy</code> / <code>ToLookup</code></td>
                <td class="px-4 py-2 border border-slate-200">GROUP BY</td>
                <td class="px-4 py-2 border border-slate-200">按分类/客户/日期分组统计</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">连接</td>
                <td class="px-4 py-2 border border-slate-200"><code>Join</code> / <code>GroupJoin</code></td>
                <td class="px-4 py-2 border border-slate-200">INNER JOIN / LEFT JOIN</td>
                <td class="px-4 py-2 border border-slate-200">订单关联客户、部门关联员工</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">聚合</td>
                <td class="px-4 py-2 border border-slate-200"><code>Aggregate</code> / <code>Sum</code> / <code>Min</code> / <code>Max</code> / <code>Average</code> / <code>Count</code></td>
                <td class="px-4 py-2 border border-slate-200">SUM / MIN / MAX / AVG / COUNT</td>
                <td class="px-4 py-2 border border-slate-200">总额、均值、极值、自定义累积</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">集合运算</td>
                <td class="px-4 py-2 border border-slate-200"><code>Zip</code> / <code>Union</code> / <code>Intersect</code> / <code>Except</code> / <code>Contains</code></td>
                <td class="px-4 py-2 border border-slate-200">UNION / INTERSECT / EXCEPT / IN</td>
                <td class="px-4 py-2 border border-slate-200">权限比对、名单合并去重、双序列配对</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把一张订单明细表交给财务做月报：<strong>分组</strong>是把单据按「商品类别」分别摞成几堆；
            <strong>聚合</strong>是给每一堆算总金额、平均单价、最大单笔；<strong>连接</strong>是拿订单上的客户编号去客户名册里查出客户姓名和城市，
            方便按城市再汇总。LINQ 的 GroupBy / Sum / Join 就是把财务手工做的这几步写成代码。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            前端统计看板里常见写法：<code>orders.reduce((acc, o) =&gt; { (acc[o.category] ??= []).push(o); return acc; }, {})</code> 手动实现分组，
            或用 lodash 的 <code>_.groupBy(orders, 'category')</code>、<code>_.sumBy</code>、<code>_.meanBy</code>，新标准里还有 <code>Object.groupBy</code> 和 <code>Map.groupBy</code>。
            LINQ 的 <code>GroupBy</code> 直接返回一组 <code>IGrouping</code> 对象（自带 Key 又能遍历），<code>Join</code> 则相当于把两份数组按 id 做 merge join——
            不用自己写两层循环或建 Map 索引。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 后端做分组统计的惯用写法是 <code>groups := map[string][]Order{}</code>，循环里 <code>groups[o.Category] = append(groups[o.Category], o)</code>；
            聚合就是遍历组累加 <code>sum += o.Amount</code>；需要按 key 快速查找时建 <code>byID := map[int]Customer{}</code>，避免双层 for 循环。
            C# 的 <code>ToLookup</code> 本质上就是这个 <code>map[TKey][]TElement</code>，<code>GroupBy</code> 则更靠近「流式分组」；
            而在 Go 里更常见的做法是直接交给数据库 <code>GROUP BY</code> 和 <code>JOIN</code>——EF Core 的 LINQ 最终也会翻译成同样的 SQL。
          </p>
        </aside>
      </section>

      <!-- 2. GroupBy -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          GroupBy 分组
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">source.GroupBy(keySelector)</code>
          按「键」把元素分到若干组，返回 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IEnumerable&lt;IGrouping&lt;TKey, TSource&gt;&gt;</code>。
          每个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">IGrouping</code> 既是序列（可以 <code>foreach</code>、<code>Count()</code>、<code>Sum()</code>），
          又带一个 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Key</code> 属性表示这一组的分组键。要点：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>分组顺序</strong>：组的输出顺序是各键<strong>首次出现</strong>的顺序；组内元素保持源序列中的相对顺序。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>延迟执行</strong>：<code>GroupBy</code> 本身不遍历，直到外层被枚举才开始构建分组；同一查询每枚举一次就重新分组一次。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>分组后再过滤 = HAVING</strong>：<code>.GroupBy(...).Where(g =&gt; g.Sum(...) &gt;= 200)</code> 对「整组」做条件过滤，对应 SQL 里对聚合结果过滤的 HAVING。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>重载</strong>：<code>GroupBy(keySelector, elementSelector)</code> 直接取组内元素的指定字段；<code>GroupBy(keySelector, resultSelector)</code> 把每组直接投影成一个结果（常用于「分组 + 统计」一步写）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>复合键</strong>：需要按多个字段分组时用匿名对象 <code>GroupBy(o =&gt; new { o.City, o.Category })</code>，相等性按各字段逐项比较。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeGroupBy" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputGroupBy" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例 1 一共有三个层次的用法：最基础地遍历 <code>IGrouping</code> 打印每组明细；然后 <code>GroupBy + Select</code> 把每组压成汇总对象并排序；
          最后 <code>GroupBy + Where</code> 演示「分组后过滤」（SQL 的 HAVING）。<code>summary</code> 里的 <code>Average</code> 用 <code>:F2</code> 格式化，
          避免 decimal 精度带来的展示差异。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <code>GroupBy</code> 的结果是延迟的，而且<strong>每枚举一次就重新分组</strong>。如果同一个 <code>IGrouping</code> 被反复使用（比如在循环里对同一组多次
            <code>g.Sum()</code>、<code>g.Average()</code>、<code>g.Max()</code>），每次调用都会把组内元素重新遍历一遍，多个聚合加起来就是 N × 组大小。
            常见优化：在 <code>Select</code> 里一次性算出需要的聚合放进匿名对象/记录，或者先 <code>ToList()</code> 物化。
            另外在 EF Core 中，<code>GroupBy</code> 必须能被翻译成 SQL <code>GROUP BY</code>——复杂的分组键或客户端函数可能导致翻译失败，必要时改用「先投影再分组」或数据库视图。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            只需要「分组 + 聚合」时，优先用带 resultSelector 的重载或 <code>GroupBy(...).Select(g =&gt; ...)</code>，让分组与汇总在一个管道里完成；
            不要让原始分组流出方法边界，否则调用方很容易反复枚举。常用聚合没有内置 <code>Median</code>（中位数），需要自己排序后取中间元素或筛选。
          </p>
        </aside>
      </section>

      <!-- 3. ToLookup -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          ToLookup：立即分组查找表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ToLookup(keySelector, elementSelector)</code>
          与 <code>GroupBy</code> 长得像，但行为完全不同：它<strong>立即执行</strong>，把所有元素一次性分组进内存，返回
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ILookup&lt;TKey, TElement&gt;</code>。
          它像「每个 key 对应一个数组」的只读字典，最大的好处是可以直接<strong>按 key 索引</strong>：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">GroupBy</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ToLookup</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">执行时机</td>
                <td class="px-4 py-2 border border-slate-200">延迟，消费时才分组</td>
                <td class="px-4 py-2 border border-slate-200">立即，调用时立刻完成分组</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">返回值</td>
                <td class="px-4 py-2 border border-slate-200"><code>IEnumerable&lt;IGrouping&lt;TKey, T&gt;&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>ILookup&lt;TKey, TElement&gt;</code>：可枚举 + 可索引</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">按 key 取组</td>
                <td class="px-4 py-2 border border-slate-200">要自己 <code>FirstOrDefault(g =&gt; g.Key == k)</code>，O(组数)</td>
                <td class="px-4 py-2 border border-slate-200">直接 <code>lookup[k]</code>，O(1)；不存在返回空序列不抛异常</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">典型用途</td>
                <td class="px-4 py-2 border border-slate-200">一次性遍历所有组做统计</td>
                <td class="px-4 py-2 border border-slate-200">循环里反复按 key 查组（替代嵌套 Where）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">内存</td>
                <td class="px-4 py-2 border border-slate-200">取决于消费方式，构建分组时同样需要缓冲</td>
                <td class="px-4 py-2 border border-slate-200">立即占用全部元素对应的分组结构</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeLookup" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputLookup" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          运行结果里可以看到 <code>lookup["书"]</code> 直接给出该分类下的客户列表，<code>lookup["不存在"]</code> 返回空序列、<code>Count()</code> 为 0——
          不需要先判断 key 是否存在，也不会抛 <code>KeyNotFoundException</code>（这点和普通 <code>Dictionary</code> 的索引器不同）。
          另外 <code>ToLookup</code> 支持第三个参数传入自定义比较器（例如忽略大小写的分类名）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            两个容易忽略的坑：① <code>ToLookup</code> 是<strong>立即执行</strong>的——在 EF Core 里对 <code>IQueryable</code> 调它，会把整张表拉进内存分组，
            大数据量下应先在数据库侧过滤再 <code>ToLookup</code>；② <code>lookup[不存在的key]</code> 返回<strong>空序列</strong>而不是抛异常，
            这和 <code>Dictionary</code> 索引器（找不到抛 <code>KeyNotFoundException</code>）不同——如果业务上「查不到」属于数据错误，
            需要自己用 <code>Contains</code> 或 <code>Any()</code> 判断；另外 <code>null</code> 键会被当成一个独立分组（不会崩溃），
            但分组键为 <code>null</code> 往往是脏数据，建议先用 <code>o.Category ?? "未分类"</code> 归一化。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            当代码出现「在一个循环里对另一个集合反复 <code>Where(x =&gt; x.Key == current.Key)</code>」时，这就是 O(n × m) 的嵌套查找。
            提前把被查找的集合转成 <code>ToLookup</code> 或 <code>ToDictionary</code>，循环内 O(1) 查询，复杂度直接降到 O(n + m)——
            列表带分组、一对多关联用 <code>ToLookup</code>，唯一键查找用 <code>ToDictionary</code>。
          </p>
        </aside>
      </section>

      <!-- 4. Join 与 GroupJoin -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Join 与 GroupJoin 连接
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两张序列按某个键关联起来，是报表类需求的高频操作。LINQ 提供两个连接运算符：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Join = 内连接（INNER JOIN）</strong>：签名 <code>outer.Join(inner, outerKey, innerKey, resultSelector)</code>。
            按 key 相等匹配，<strong>只输出两边都匹配上的组合</strong>；只在一侧存在的元素会被静默丢弃。结果顺序：按 outer 的顺序，每个 outer 下按 inner 中出现顺序输出匹配项。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>GroupJoin = 分组连接</strong>：签名 <code>outer.GroupJoin(inner, outerKey, innerKey, (outerItem, matchingInners) =&gt; ...)</code>。
            外层每个元素只输出一次，第二个参数是它匹配到的<strong>所有 inner 元素组成的序列</strong>（可能为空序列）。适合做「父 + 子列表」或「统计每个父有多少子」。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>左连接（LEFT JOIN）</strong>：LINQ 没有独立的 LeftJoin 运算符，标准写法是
            <code>GroupJoin + SelectMany(matches.DefaultIfEmpty(), (outer, inner) =&gt; ...)</code>——没有匹配时 <code>DefaultIfEmpty</code> 会补一个默认值，保证外层元素仍出现在结果里。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>复合键</strong>：两边都用匿名对象构造键，<code>o =&gt; new { o.CustomerId, o.Region }</code>，匿名对象自动按值比较相等性。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeJoin" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputJoin" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          观察输出中的两个细节：① 员工「孙八」的 <code>DeptId = 99</code> 找不到对应部门，在 <strong>Join</strong> 结果里完全消失——
          这是内连接的预期行为；② 在 <strong>GroupJoin + DefaultIfEmpty</strong> 的左连接结果里，没有员工的「运营」部门仍然保留，
          显示为「（无员工）」。第三个查询用 <code>GroupJoin</code> 一次性算出每个部门的人数和总薪资（0 人时为 0）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            ① 用 <code>Join</code> 前先想清楚：如果数据里存在「孤儿记录」（比如员工引用了不存在的部门、订单引用了已删除的用户），
            <code>Join</code> 会把它们<strong>悄悄丢掉</strong>，导致统计口径偏小——需要完整保留一侧时请用左连接写法。
            ② <code>GroupJoin + SelectMany(DefaultIfEmpty)</code> 只对<strong>引用类型</strong>元素补 <code>null</code>；
            如果 inner 是 <code>struct</code>（值类型），<code>DefaultIfEmpty()</code> 补的是 <code>default(T)</code> 的零值实例而不是 <code>null</code>，
            此时不能用 <code>is null</code> 判断未匹配。解决办法：把 inner 序列投影成可空类型（如 <code>GroupJoin&lt;..., Employee?&gt;</code>），
            或先 <code>Select(e =&gt; (Employee?)e)</code>，或改在 <code>GroupJoin</code> 的结果里用 <code>matches.Any()</code> 判断。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            <strong>Join</strong> 像把两张名单按学号对齐：两边都有学号的学生才能合成一行，一边漏了就直接没有这一行。
            <strong>GroupJoin</strong> 像班主任点名：每个班（外层）只点一次名，后面附上「本班学生名单」（可能为空）；
            再 <code>SelectMany</code> 相当于把名单逐个念出声——空名单也要给个占位（<code>DefaultIfEmpty</code>），这样「运营班：无学生」这类信息才不会从报表里消失。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 里没有 <code>Join</code> 运算符：要么直接在 SQL 里写 <code>SELECT d.name, e.name FROM departments d LEFT JOIN employees e ON d.id = e.dept_id</code> 并 <code>rows.Scan</code>；
            要么在内存里先建 <code>employeesByDept := map[int][]Employee{}</code>，再遍历 <code>departments</code> 查表。
            前者就是 EF Core 把 LINQ <code>Join</code> 翻译后的形态；后者就是 <code>ToLookup + SelectMany</code> 的等价实现。
            注意 Go 的 <code>sql.NullString</code> 处理 LEFT JOIN 的 NULL，和 C# 左连接里「<code>DefaultIfEmpty</code> 补 null」是同一类问题。
          </p>
        </aside>
      </section>

      <!-- 5. 聚合运算符 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          聚合运算符：Aggregate / Sum / Min / Max / Average / Count
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          聚合运算符把一个序列「折叠」成一个值。最常用的四个数值聚合——<strong>Sum、Min、Max、Average</strong>——
          还可以接一个选择器 <code>Sum(o =&gt; o.Amount)</code>，省掉一次 <code>Select</code>。<strong>Count</strong> 上一节已介绍。
          更通用的是 <strong>Aggregate</strong>：自己决定如何把两个值合并，适合乘积、字符串拼接、自定义状态对象。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">空序列时的行为</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Sum()</code></td>
                <td class="px-4 py-2 border border-slate-200">求和</td>
                <td class="px-4 py-2 border border-slate-200">返回 0（decimal/int/long 等）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Min()</code> / <code>Max()</code></td>
                <td class="px-4 py-2 border border-slate-200">最小 / 最大值</td>
                <td class="px-4 py-2 border border-slate-200"><strong>抛 InvalidOperationException</strong>；可空重载返回 null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Average()</code></td>
                <td class="px-4 py-2 border border-slate-200">平均值（int 返回 double，decimal 返回 decimal）</td>
                <td class="px-4 py-2 border border-slate-200"><strong>抛 InvalidOperationException</strong>；可空重载返回 null</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Aggregate(seed, func)</code></td>
                <td class="px-4 py-2 border border-slate-200">以种子开始两两累积</td>
                <td class="px-4 py-2 border border-slate-200">返回种子本身</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Aggregate(func)</code></td>
                <td class="px-4 py-2 border border-slate-200">无种子，第一个元素作为初始累加器</td>
                <td class="px-4 py-2 border border-slate-200"><strong>抛 InvalidOperationException</strong></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Aggregate(seed, func, selector)</code></td>
                <td class="px-4 py-2 border border-slate-200">累积后用 selector 变换最终结果</td>
                <td class="px-4 py-2 border border-slate-200">返回 selector(seed)</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeAggregate" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputAggregate" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例 3 中 <code>Aggregate((acc, x) =&gt; acc * x)</code> 是「无种子」重载：用第一个元素 1 作为初始值，依次乘上 2、3、4、5 得到阶乘 120。
          带种子的 <code>Aggregate(seed, func, resultSelector)</code> 更适合拼接带初始状态的文本或构建不可变状态——
          每帧 <code>acc</code> 都是上一轮的结果，<code>x</code> 是当前元素。注意 <code>Average()</code> 在 <code>int</code> 上返回 <code>double</code>，
          在 <code>decimal</code> 上返回 <code>decimal</code>（金额统计务必用 decimal，避免浮点误差）。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            空集合的聚合是线上事故常客：<code>Array.Empty&lt;int&gt;().Average()</code>、<code>.Min()</code>、<code>.Max()</code> 以及无种子的 <code>Aggregate</code>
            都会抛 <code>InvalidOperationException</code>。后端接口里如果统计区间内没有订单，「平均客单价」不能直接 <code>Average()</code>——
            要么先 <code>Any()</code> / 判断 Count，要么用可空重载 <code>Average(o =&gt; (decimal?)o.Amount) ?? 0m</code>。
            另外 <code>int</code> 的 <code>Sum()</code> 在溢出时会抛 <code>OverflowException</code>，金额/数量聚合请用 <code>long</code> 或 <code>decimal</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            同一组数据需要多个聚合（数量、总额、均值、最大值）时，放进一次 <code>Select</code> 里写全，语义更集中，也便于 EF Core 生成单条带多个聚合函数的 SQL。
            另外 <code>MinBy(x =&gt; x.Score)</code> / <code>MaxBy</code>（.NET 6+）可以直接返回「分数最高/最低的那个对象」，比
            <code>OrderByDescending(...).First()</code> 更高效（O(n) 而不是 O(n log n)）；空序列返回默认值（引用类型为 null，值类型为 default）。
          </p>
        </aside>
      </section>

      <!-- 6. Zip 与集合运算 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          Zip、集合运算与 Contains
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这一类运算符处理「多个序列之间的关系」，常用于名单合并、权限比对、数据对齐：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">语义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否去重 / 顺序</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Zip(second, selector)</code></td>
                <td class="px-4 py-2 border border-slate-200">按位置把两条序列配对，长度取较短者</td>
                <td class="px-4 py-2 border border-slate-200">不去重；保持位置顺序（.NET 6+ 支持三条序列）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Union(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">并集</td>
                <td class="px-4 py-2 border border-slate-200">去重；先第一条、再第二条中未出现的</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Intersect(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">交集（两边都有）</td>
                <td class="px-4 py-2 border border-slate-200">去重；按第一条中的出现顺序</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Except(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">差集（第一条有、第二条没有）</td>
                <td class="px-4 py-2 border border-slate-200">去重；按第一条中的出现顺序</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Concat(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">拼接</td>
                <td class="px-4 py-2 border border-slate-200"><strong>保留重复</strong>；先第一条再第二条</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Contains(value)</code></td>
                <td class="px-4 py-2 border border-slate-200">是否存在某元素（相当于 SQL 的 IN）</td>
                <td class="px-4 py-2 border border-slate-200">找到即返回；复杂度取决于源：<code>HashSet</code> 为 O(1)，<code>List</code> / 数组为 O(n)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>DistinctBy(keySelector)</code></td>
                <td class="px-4 py-2 border border-slate-200">按指定属性去重（.NET 6+）</td>
                <td class="px-4 py-2 border border-slate-200">保留每组 key 首次出现的元素</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeSetOps" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputSetOps" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          运行结果印证了上表：<code>teamA</code> 里「后羿」重复出现，<code>Union</code>、<code>Intersect</code> 的结果都只出现一次；
          <code>zip</code> 按位置把名字与名次配成领奖台；最后用 <code>HashSet</code> 建黑名单，<code>banned.Contains(n)</code> 为 O(1)，
          再配合 <code>Distinct()</code> 得到排除 B 队无关成员后的名单。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <strong>在循环里对 List 调 <code>Contains</code> 是 O(n²)</strong>：<code>list.Where(x =&gt; otherList.Contains(x.Id))</code>
            如果 <code>otherList</code> 是普通 <code>List&lt;T&gt;</code>，每次 <code>Contains</code> 都要线性扫描。
            正确做法是提前 <code>var ids = otherList.Select(x =&gt; x.Id).ToHashSet();</code>，循环里 O(1) 判断；
            或者直接 <code>Intersect</code>（内部用哈希集合，O(n + m)）。
            另外 <code>Union/Intersect/Except</code> 都会<strong>去重</strong>，如果你需要保留重复项请用 <code>Concat</code>；
            自定义相等规则（如忽略大小写、按对象 Id 比较）时传入 <code>IEqualityComparer&lt;T&gt;</code>，或用 <code>DistinctBy</code>。
            EF Core 里 <code>Contains</code> 会翻译成 SQL 的 <code>IN (...)</code>，但列表过大（几万项）时生成的 SQL 可能超出参数上限，需要考虑分批或临时表。
          </p>
        </aside>
      </section>

      <!-- 7. 查询语法 join / group / let / into -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          查询语法：join / group / let / into
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          上一节介绍了方法语法与查询语法等价。分组、连接这类操作用查询语法写，结构会更接近 SQL，层次也更容易看清。
          四个新关键字的作用如下：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">查询语法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法语法等价</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>join x in B on a.Key equals x.Key</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Join(B, a =&gt; a.Key, x =&gt; x.Key, ...)</code></td>
                <td class="px-4 py-2 border border-slate-200">内连接；只能用 <code>equals</code>，不能用 <code>==</code> 或比较符号</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>join x in B ... into matches</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupJoin(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">分组连接：每个外层元素得到一个 <code>matches</code> 序列</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>let v = 表达式</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Select</code> 生成中间匿名对象</td>
                <td class="px-4 py-2 border border-slate-200">为当前元素计算一个可复用的中间值，只算一次</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>group x by key</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy(x =&gt; key)</code></td>
                <td class="px-4 py-2 border border-slate-200">把元素按 key 分组，结果元素是 <code>IGrouping</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>group ... into g</code></td>
                <td class="px-4 py-2 border border-slate-200">续接 <code>.Where/.OrderBy/.Select</code></td>
                <td class="px-4 py-2 border border-slate-200">用 <code>into</code> 把分组结果命名为 <code>g</code>，后续子句继续查询它</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeQuerySyntax" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputQuerySyntax" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          示例里 <code>join</code> 过滤掉了 <code>CustomerId</code> 为 <code>c9</code> 的孤儿订单（内连接丢弃未匹配行）；
          <code>let city = c.City</code> 把关联出来的城市存成中间变量，供后面的 <code>group</code> 直接使用；
          <code>group o by ... into g</code> 把分组结果命名为 <code>g</code>，于是可以在 <code>where</code> 里对整组求 <code>Sum</code>（等价 HAVING），
          再 <code>orderby</code> 排序。下面又用方法语法写了等价版本，并用 <code>SequenceEqual</code> 验证两者结果一致。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            查询语法读起来像 SQL：<code>from ... join ... let ... group ... into ... select</code>，如果你写过 SQL 或 MongoDB 聚合管道会很眼熟；
            方法语法则像 lodash 链式调用或 JS 的 <code>reduce</code> 配合 <code>groupBy</code>。
            <code>into</code> 相当于在 JS 里把 <code>const grouped = groupBy(orders)</code> 的结果存起来接着 <code>Object.entries(grouped).filter(...)</code>——
            只是 C# 在同一个查询表达式里用 <code>into g</code> 完成了「起名 + 继续查询」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            查询语法的 <code>join ... on ... equals ...</code> 只支持等值连接；如果要按 <code>&gt;</code>、<code>&lt;</code> 这类非等值条件连接
            （比如「订单金额落在某个区间」），不能在 <code>join</code> 里直接写，要改用「<code>from</code> 两次 + <code>where</code> 条件」的交叉连接写法，
            或者先处理成等值键。另外 <code>let</code> 计算的中间值在后续每个子句里复用，不会重复计算同一表达式。
          </p>
        </aside>
      </section>

      <!-- 8. 实战：订单统计看板 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          实战：订单统计看板
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本页学到的 GroupBy、Aggregate、多聚合投影组合起来，做一份「管理后台统计看板」：
          先排除退款订单，再按分类汇总单量、营收、均价、最大单；然后为每个客户生成消费摘要；最后取消费 Top 3。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeOrderReport" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputOrderReport" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          逐段拆解：
        </p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><code>Where(o =&gt; !o.Refunded)</code> 先统一过滤退款订单，后面所有统计口径都基于未退款数据，避免每处分组都重复写条件。</li>
          <li>第一个查询 <code>GroupBy(o =&gt; o.Category)</code> 后在 <code>Select</code> 里一次性算出 <code>Count / Sum / Max / Average</code>，按营收降序；
          decimal 的均价用 <code>:F1</code> 展示，保证格式稳定。</li>
          <li>第二个查询按客户分组后，每个 <code>IGrouping</code> 用带种子的 <code>Aggregate</code> 把组内订单拼成一段摘要，最后再用 <code>g.Sum</code> 补上合计。</li>
          <li>第三个查询 <code>GroupBy + Select + OrderByDescending + Take(3)</code>，就是分组的 Top N 套路。</li>
        </ol>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            统计类代码有三条经验：① <strong>先过滤再分组</strong>——把不参与统计的数据（退款、测试账号）在 GroupBy 之前剔除；
            ② <strong>聚合指标集中在同一个 Select 里算完</strong>——不要在后续代码里对同一个 <code>IGrouping</code> 反复调用 Sum/Average；
            ③ 返回给前端的统计结构尽量用匿名对象/记录定型（字段名与数值类型明确），
            不要把 <code>IGrouping</code> 或延迟查询直接暴露出去——否则序列化时可能重复执行查询，或在 EF Core 里触发多次数据库往返。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            注意第二个查询里的 <code>Aggregate</code> 用字符串 <code>+</code> 拼接只是演示写法。
            如果一组有成千上万条订单，反复字符串拼接会产生大量临时字符串（复杂度和分配都偏高）。
            生产代码中文本拼接请用 <code>string.Join(" ", g.Select(o =&gt; $"[{o.Category} ¥{o.Amount}]"))</code> 或 <code>StringBuilder</code>；
            <code>Aggregate</code> 更适合数值累乘、自定义状态对象等场景。
          </p>
        </aside>
      </section>

      <!-- 9. 实战：日志分析 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：日志分析
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          后端服务的日志分析是分组 + 聚合的另一个经典场景：按级别统计条数、按接口统计请求量/平均耗时/慢请求数、按分钟桶查看错误端点、拼出 Top3 最慢请求。
          这组示例会同时用到 <code>GroupBy</code>、<code>ToLookup</code>、<code>OrderByDescending + Take</code>、<code>Aggregate</code>：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeLogAnalysis" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputLogAnalysis" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          结果解读：按级别统计中 <code>OrderByDescending(g =&gt; g.Count())</code> 让出现最多的 INFO 排第一；
          <code>byEndpoint</code> 用一次分组同时算出请求数、平均耗时、最慢耗时、慢请求数，并按平均耗时降序——这是「一次遍历产出多个指标」的示范；
          <code>ToLookup</code> 把错误日志按分钟字符串制成查找表，遍历时直接拿到该分钟的端点列表；
          最后 <code>Aggregate</code> 把 Top3 慢请求拼成一行摘要。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            日志示例为了直观把时间格式化成了 <code>"HH:mm"</code> 字符串再分组，这依赖日志恰好都在同一小时内；真实系统更稳妥的是
            <code>GroupBy(l =&gt; new DateTime(l.Time.Year, l.Time.Month, l.Time.Day, l.Time.Hour, l.Time.Minute, 0))</code>
            以时间对象做键，避免跨天时不同日期的 10:00 被合并成同一个桶。
            另外，日志量很大时不要对全量 <code>List</code> 做 <code>GroupBy</code> + <code>ToLookup</code> 两份物化，优先流式聚合（或交给日志系统/数据库）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 后端里做同款日志统计通常是一个 <code>for _, l := range logs</code> 循环配几张小 map：
            <code>countByLevel[l.Level]++</code>、<code>stat := stats[l.Endpoint]</code> 更新计数和耗时累加；
            按 Minute 分组就是 <code>map[string][]LogEntry</code>。
            Go 写法内存分配更直接、可控；C# 的 LINQ 写法把「分组 → 计算指标 → 排序 → 投影」声明出来，代码更短，
            但数据量到百万级时要注意 <code>GroupBy</code>/<code>ToLookup</code> 会缓冲元素，必要时改用 <code>foreach</code> + <code>Dictionary</code> 的流式统计。
          </p>
        </aside>
      </section>

      <!-- 10. SQL 类比与性能注意点 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          SQL 类比与性能注意点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          LINQ 的很多运算符直接对应 SQL 子句，把两者对照着记，读 EF Core 查询会非常轻松：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SQL</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">LINQ</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">备注</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>GROUP BY</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy</code></td>
                <td class="px-4 py-2 border border-slate-200">EF Core 中分组键与聚合需可翻译</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>HAVING</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy(...).Where(g =&gt; ...)</code></td>
                <td class="px-4 py-2 border border-slate-200">分组之后、Select 之前的 Where</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>INNER JOIN</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Join</code></td>
                <td class="px-4 py-2 border border-slate-200">未匹配行被丢弃</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>LEFT JOIN</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupJoin + SelectMany(DefaultIfEmpty)</code></td>
                <td class="px-4 py-2 border border-slate-200">没有独立 LeftJoin 运算符</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>SUM / AVG / MIN / MAX / COUNT</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Sum / Average / Min / Max / Count</code></td>
                <td class="px-4 py-2 border border-slate-200">SQL 的 COUNT(*) 对应 <code>Count()</code>，COUNT(col) 对应 <code>Count(pred)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>DISTINCT</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Distinct</code> / <code>DistinctBy</code></td>
                <td class="px-4 py-2 border border-slate-200">按值或指定键去重</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>UNION / INTERSECT / EXCEPT</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Union / Intersect / Except</code></td>
                <td class="px-4 py-2 border border-slate-200">SQL 的 UNION ALL ≈ <code>Concat</code>（不去重）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>IN (...)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Contains</code></td>
                <td class="px-4 py-2 border border-slate-200">EF Core 会翻译成参数化 IN 列表</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>LIMIT / OFFSET</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>Take / Skip</code></td>
                <td class="px-4 py-2 border border-slate-200">分页前先 OrderBy</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          性能上记住一个核心模型：<strong>GroupBy、Join、ToLookup、Distinct、Union、Intersect、Except 都依赖哈希表</strong>，
          平均复杂度是 O(n) 或 O(n + m)，但在构建哈希表时需要缓冲/存储元素；Sort/OrderBy 是 O(n log n)，必须缓冲全部元素；
          Where/Select/SelectMany 是流式的 O(n)、几乎不额外占用内存。据此就能判断该选哪个：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>避免嵌套查找</strong>：循环里反复 <code>Where(list.Contains)</code> 是 O(n²)，改成 <code>ToHashSet</code> / <code>ToDictionary</code> / <code>ToLookup</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>避免重复枚举</strong>：同一个分组或查询被多次消费时先物化；多个聚合一次算完。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>投影要早、列要少</strong>：EF Core 里 <code>Join</code> 后立刻 <code>Select</code> 需要的字段，别把整行实体带出来；只读查询加 <code>AsNoTracking()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>能用数据库做就别拉回内存</strong>：过滤、分组、聚合、排序、分页尽量保持 <code>IQueryable</code>；需要分组后取前 N 时注意 EF Core 对 <code>GroupBy + Take</code> 的翻译限制，必要时改写查询或加索引。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>大字符串别用 <code>Aggregate</code> 拼</strong>：O(n²) 分配，改用 <code>string.Join</code> 或 <code>StringBuilder</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>自定义比较器</strong>：字符串分组/去重若涉及大小写或区域性，显式传 <code>StringComparer.OrdinalIgnoreCase</code>，避免依赖当前文化导致行为不一致。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            EF Core 的「分组 + 连接」有一类经典性能坑：在 <code>GroupJoin</code> 或分组后的 <code>Select</code> 里访问导航属性或调用无法翻译的方法，
            可能触发 <strong>N+1 查询</strong>（每个父元素单独发一次 SQL）。排查方式是在日志里观察 SQL 条数；修复方式是把所需字段用 <code>Select</code> 投影进匿名对象，
            或在 <code>GroupJoin</code> 里使用显式子查询被 EF Core 翻译。另注意 EF Core 3.0+ 默认不再静默客户端求值——<code>Where</code>、<code>OrderBy</code>、<code>Join</code> 等子句无法翻译时会直接抛异常
            （顶层 <code>Select</code> 投影仍允许部分客户端求值），
            这比「悄悄把全表拉回内存」友好，但更要求我们理解哪些 LINQ 写法能翻译成 SQL。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
            判断一段 LINQ 是「流式」还是「缓冲式」，看它是否需要看完全部元素：<code>Where/Select/SelectMany/Take</code> 可以边读边吐（流式）；
            <code>OrderBy/Reverse/GroupBy/Join/Distinct/Union</code> 需要建立内部结构或完整缓冲（缓冲式）。
            数据量极大且内存敏感时，优先使用流式运算符并尽早 <code>Take</code> 截断。
          </p>
        </aside>
      </section>

      <!-- 11. 常见错误与最佳实践 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与最佳实践
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          分组、连接、聚合写得多了，下面这些坑几乎每个人都会踩一遍，提前记住可以省下大量排查时间：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确写法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>groups.Where(g =&gt; g.Key == "书").First().Sum(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">按 key 从分组集合线性找；不存在时 First 抛异常</td>
                <td class="px-4 py-2 border border-slate-200">频繁按 key 查用 <code>ToLookup</code> 或 <code>ToDictionary</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">循环里 <code>orders.Where(o =&gt; o.CustomerId == c.Id).Sum(...)</code></td>
                <td class="px-4 py-2 border border-slate-200">O(n × m) 嵌套查找</td>
                <td class="px-4 py-2 border border-slate-200">先 <code>GroupBy(o =&gt; o.CustomerId).ToDictionary(...)</code>，再按 key 取</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy(...).Select(g =&gt; g.Sum())</code> 后在循环里又多次调用 <code>g.Sum()</code></td>
                <td class="px-4 py-2 border border-slate-200">每次枚举组都重新遍历</td>
                <td class="px-4 py-2 border border-slate-200">在 Select 中一次算好所有指标并物化</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">用 <code>Join</code> 关联后直接假设数据都在</td>
                <td class="px-4 py-2 border border-slate-200">内连接静默丢弃孤儿/未匹配行，报表总数偏小</td>
                <td class="px-4 py-2 border border-slate-200">需要保留全量一侧时用 <code>GroupJoin + SelectMany(DefaultIfEmpty)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">空集合直接 <code>Average()</code> / <code>Min()</code> / <code>Max()</code></td>
                <td class="px-4 py-2 border border-slate-200">抛 InvalidOperationException</td>
                <td class="px-4 py-2 border border-slate-200">先用 <code>Any()</code> 判断，或用可空重载 <code>?? 0m</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">把 <code>IQueryable</code> 先 <code>ToList()</code> 再 <code>GroupBy/Join</code></td>
                <td class="px-4 py-2 border border-slate-200">全部数据拉回内存，数据库索引失效</td>
                <td class="px-4 py-2 border border-slate-200">保持 <code>IQueryable</code>，在 SQL 侧分组/连接/聚合</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">循环中用 <code>List.Contains</code> 做黑名单过滤</td>
                <td class="px-4 py-2 border border-slate-200">O(n × m)</td>
                <td class="px-4 py-2 border border-slate-200"><code>ToHashSet()</code> 后 <code>Contains</code> 或直接 <code>Except</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">把 <code>IGrouping</code> 或延迟查询直接返回/序列化给外部</td>
                <td class="px-4 py-2 border border-slate-200">重复执行查询、难以序列化、语义泄露</td>
                <td class="px-4 py-2 border border-slate-200">投影成明确的 DTO / 匿名对象并 <code>ToList()</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
            <strong>多次枚举 + 分组嵌套</strong>是组合起来的隐形性能问题：比如 <code>groupBy</code> 是延迟查询，外层 <code>foreach</code> 每拿到一个组又去里面调
            <code>g.Average()</code>、<code>g.Max()</code>，看起来代码很干净，实际每个组被遍历了多次；如果再加上 <code>OrderBy</code> 对每个组重新排序，
            复杂度会迅速上升。在把逻辑写进循环之前，先问一句：这一步会触发几次枚举？能不能合并到同一次 <code>Select</code> 投影里？
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
            <ul class="mt-2 space-y-1 list-disc list-inside">
              <li><strong>先过滤再分组/连接</strong>：把不参与统计的数据提前剔除，减少分组与连接的工作量。</li>
              <li><strong>查找结构提到循环外</strong>：<code>ToLookup</code>（一对多）、<code>ToDictionary</code>（一对一）、<code>ToHashSet</code>（成员判断）。</li>
              <li><strong>聚合一次算全</strong>：一个 <code>Select</code> 里同时输出 Count、Sum、Average、Max，不把 <code>IGrouping</code> 泄露到外部。</li>
              <li><strong>连接前想清楚口径</strong>：内连接还是左连接？会不会丢数据？结果是父带子列表还是扁平明细？</li>
              <li><strong>数据库侧优先</strong>：EF Core 中保持 <code>IQueryable</code>，检查生成的 SQL，避免 N+1 和客户端求值。</li>
            </ul>
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这些坑在前端也一样：在 Vue 的 <code>computed</code> 里反复对同一大数组 <code>filter().reduce()</code> 而不缓存中间结果，
            或者在 <code>v-for</code> 的每一项里再 <code>list.find(...)</code>——都是同一类「重复计算 / 嵌套查找」问题。
            解决思路完全一致：先把查找结构（<code>Map</code>）建好，再一次性算出需要的指标。
          </p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          本页把 LINQ 从「过滤投影排序」扩展成了完整的数据分析工具箱，核心速查如下：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>GroupBy</strong>：延迟分组，返回 <code>IEnumerable&lt;IGrouping&lt;TKey, T&gt;&gt;</code>；组顺序按首次出现；<code>GroupBy + Where</code> ≈ HAVING；分组后集中算聚合。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>ToLookup</strong>：立即分组，返回可按 key 索引的 <code>ILookup</code>；不存在的 key 返回空序列；循环内按 key 查组时替代 O(n) 查找。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Join</strong>：内连接，未匹配丢弃；<strong>GroupJoin</strong>：外层每个元素配「匹配集合」，配合 <code>SelectMany(DefaultIfEmpty)</code> 实现左连接，配合 <code>Select</code> 做父子统计。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>聚合</strong>：<code>Sum / Min / Max / Average / Count</code> + 通用 <code>Aggregate</code>（可带 seed 与 resultSelector）；Sum 空序列为 0，Average/Min/Max 空序列抛异常。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>Zip 与集合运算</strong>：Zip 按位置配对；Union/Intersect/Except 去重、Concat 保留重复；Contains 配 HashSet 使用；<code>DistinctBy</code> 按属性去重。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>查询语法</strong>：<code>join ... equals</code>、<code>join ... into</code>、<code>let</code>、<code>group ... by ... into</code>，编译器翻译为 Join / GroupJoin / Select / GroupBy 等方法调用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>性能主线</strong>：哈希类运算符 O(n)、排序 O(n log n)、流式运算符 O(1) 额外内存；避免嵌套查找、重复枚举、大字符串拼接，数据库查询保持 IQueryable。</span>
          </li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">想做什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首选运算符</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SQL 近似</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">按分类统计总额</td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy + Select(Sum)</code></td>
                <td class="px-4 py-2 border border-slate-200">GROUP BY + SUM</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">过滤掉总额太小的组</td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupBy + Where(g =&gt; ...)</code></td>
                <td class="px-4 py-2 border border-slate-200">HAVING</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">循环里按 key 取一组数据</td>
                <td class="px-4 py-2 border border-slate-200"><code>ToLookup</code></td>
                <td class="px-4 py-2 border border-slate-200">索引查找</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">完整保留左表 + 右表列表</td>
                <td class="px-4 py-2 border border-slate-200"><code>GroupJoin + DefaultIfEmpty</code></td>
                <td class="px-4 py-2 border border-slate-200">LEFT JOIN</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">自定义累积（阶乘/状态机）</td>
                <td class="px-4 py-2 border border-slate-200"><code>Aggregate</code></td>
                <td class="px-4 py-2 border border-slate-200">无直接对应</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">两份名单比对</td>
                <td class="px-4 py-2 border border-slate-200"><code>Intersect / Except / Union</code></td>
                <td class="px-4 py-2 border border-slate-200">INTERSECT / EXCEPT / UNION</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 leading-relaxed">
          到目前为止，我们一直在说「查询是延迟执行的」：<code>Where</code> 返回的到底是什么？Lambda 为什么能变成 SQL？
          下一节「延迟执行与表达式树」会打开 LINQ 的黑盒：<code>IEnumerable</code> 与 <code>IQueryable</code> 的区别、
          <code>Expression</code> 表达式树的遍历与拼装、<code>Func</code> 与 <code>Expression&lt;Func&gt;</code> 的互转，
          以及如何自己写一个支持延迟执行与表达式树的自定义查询源。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between items-center text-sm">
      <Link :route="'csharp-4-5-linq-basics'" text="← 上一节：LINQ 基础（Where / Select / OrderBy）" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-7-linq-deferred'" text="下一节：延迟执行与表达式树 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要分组、连接与聚合" },
  { id: "sec-2", name: "GroupBy 分组" },
  { id: "sec-3", name: "ToLookup 查找表" },
  { id: "sec-4", name: "Join 与 GroupJoin" },
  { id: "sec-5", name: "聚合运算符" },
  { id: "sec-6", name: "Zip、集合运算与 Contains" },
  { id: "sec-7", name: "查询语法 join/group/let/into" },
  { id: "sec-8", name: "实战：订单统计看板" },
  { id: "sec-9", name: "实战：日志分析" },
  { id: "sec-10", name: "SQL 类比与性能注意点" },
  { id: "sec-11", name: "常见错误与最佳实践" },
  { id: "sec-12", name: "小结" },
]

const codeGroupBy = `using System;
using System.Collections.Generic;
using System.Linq;

var orders = new List<Order>
{
    new(1, "Alice", "书", 45m),
    new(2, "Bob", "游戏", 199m),
    new(3, "Alice", "游戏", 99m),
    new(4, "Carol", "书", 30m),
    new(5, "Bob", "电子", 599m),
    new(6, "Alice", "书", 60m),
    new(7, "Bob", "书", 25m),
};

// 1) 基本分组：每个分组是 IGrouping<TKey, TElement>，带 Key 且可遍历
var byCategory = orders.GroupBy(o => o.Category);

foreach (var group in byCategory)
{
    Console.WriteLine($"【{group.Key}】{group.Count()} 单，合计 ¥{group.Sum(o => o.Amount)}");
    foreach (var o in group)
        Console.WriteLine($"    #{o.Id} {o.Customer} ¥{o.Amount}");
}

// 2) 分组 + 投影：在 Select 里一次性算出所有统计指标
var summary = orders
    .GroupBy(o => o.Customer)
    .Select(g => new
    {
        Customer = g.Key,
        Orders = g.Count(),
        Total = g.Sum(o => o.Amount),
        Average = g.Average(o => o.Amount),
    })
    .OrderByDescending(x => x.Total);

Console.WriteLine("== 按客户汇总 ==");
foreach (var s in summary)
    Console.WriteLine($"{s.Customer}: {s.Orders} 单，合计 ¥{s.Total}，均价 {s.Average:F2}");

// 3) 分组后再过滤：等价于 SQL 的 HAVING
var bigSpenders = orders
    .GroupBy(o => o.Customer)
    .Where(g => g.Sum(o => o.Amount) >= 200m)
    .Select(g => $"{g.Key}({g.Sum(o => o.Amount)})");

Console.WriteLine($"消费 >= 200: {string.Join(", ", bigSpenders)}");

record Order(int Id, string Customer, string Category, decimal Amount);`

const outputGroupBy = `【书】4 单，合计 ¥160
    #1 Alice ¥45
    #4 Carol ¥30
    #6 Alice ¥60
    #7 Bob ¥25
【游戏】2 单，合计 ¥298
    #2 Bob ¥199
    #3 Alice ¥99
【电子】1 单，合计 ¥599
    #5 Bob ¥599
== 按客户汇总 ==
Bob: 3 单，合计 ¥823，均价 274.33
Alice: 3 单，合计 ¥204，均价 68.00
Carol: 1 单，合计 ¥30，均价 30.00
消费 >= 200: Alice(204), Bob(823)`

const codeLookup = `using System;
using System.Collections.Generic;
using System.Linq;

var orders = new List<Order>
{
    new(1, "Alice", "书", 45m),
    new(2, "Bob", "游戏", 199m),
    new(3, "Alice", "游戏", 99m),
    new(4, "Carol", "书", 30m),
    new(5, "Bob", "电子", 599m),
    new(6, "Alice", "书", 60m),
};

// ToLookup 立即执行：返回可按 key 直接索引的查找表 ILookup<TKey, TElement>
var customersByCategory = orders.ToLookup(o => o.Category, o => o.Customer);
var amountsByCategory = orders.ToLookup(o => o.Category, o => o.Amount);

Console.WriteLine($"书分类的客户: {string.Join(", ", customersByCategory["书"])}");
Console.WriteLine($"游戏分类金额: {string.Join(", ", amountsByCategory["游戏"])}");
Console.WriteLine($"不存在分类数量: {customersByCategory["不存在"].Count()}"); // 0，不抛异常
Console.WriteLine($"Lookup 分组数: {customersByCategory.Count}");

foreach (var g in customersByCategory)
    Console.WriteLine($"  {g.Key}: {g.Count()} 条");

record Order(int Id, string Customer, string Category, decimal Amount);`

const outputLookup = `书分类的客户: Alice, Carol, Alice
游戏分类金额: 199, 99
不存在分类数量: 0
Lookup 分组数: 3
  书: 3 条
  游戏: 2 条
  电子: 1 条`

const codeJoin = `using System;
using System.Collections.Generic;
using System.Linq;

var departments = new List<Department>
{
    new(1, "程序"),
    new(2, "美术"),
    new(3, "策划"),
    new(4, "运营"),   // 没有员工
};

var employees = new List<Employee>
{
    new(101, "张三", 1, 18000m),
    new(102, "李四", 1, 22000m),
    new(103, "王五", 2, 15000m),
    new(104, "赵六", 2, 16000m),
    new(105, "钱七", 3, 14000m),
    new(106, "孙八", 99, 12000m), // 引用了不存在的部门
};

// 1) 内连接 Join：只保留两边都匹配的记录
var inner = departments.Join(
    employees,
    d => d.Id,
    e => e.DeptId,
    (d, e) => $"{d.Name}/{e.Name} ¥{e.Salary}");

Console.WriteLine("== Join（内连接）==");
foreach (var line in inner)
    Console.WriteLine(line);

// 2) 左连接：GroupJoin + SelectMany + DefaultIfEmpty
var leftJoin = departments
    .GroupJoin(
        employees,
        d => d.Id,
        e => e.DeptId,
        (d, es) => new { Dept = d, Employees = es })
    .SelectMany(
        x => x.Employees.DefaultIfEmpty(),
        (x, e) => $"{x.Dept.Name}: {e?.Name ?? "（无员工）"}");

Console.WriteLine("== GroupJoin + DefaultIfEmpty（左连接）==");
foreach (var line in leftJoin)
    Console.WriteLine(line);

// 3) 分组连接统计：每个部门人数与总薪资（没有员工的部门为 0）
var deptStats = departments
    .GroupJoin(
        employees,
        d => d.Id,
        e => e.DeptId,
        (d, es) => new
        {
            d.Name,
            Count = es.Count(),
            Total = es.Sum(e => e.Salary),
        });

Console.WriteLine("== 部门统计 ==");
foreach (var s in deptStats)
    Console.WriteLine($"{s.Name}: {s.Count} 人, 总薪资 ¥{s.Total}");

record Department(int Id, string Name);
record Employee(int Id, string Name, int DeptId, decimal Salary);`

const outputJoin = `== Join（内连接）==
程序/张三 ¥18000
程序/李四 ¥22000
美术/王五 ¥15000
美术/赵六 ¥16000
策划/钱七 ¥14000
== GroupJoin + DefaultIfEmpty（左连接）==
程序: 张三
程序: 李四
美术: 王五
美术: 赵六
策划: 钱七
运营: （无员工）
== 部门统计 ==
程序: 2 人, 总薪资 ¥40000
美术: 2 人, 总薪资 ¥31000
策划: 1 人, 总薪资 ¥14000
运营: 0 人, 总薪资 ¥0`

const codeAggregate = `using System;
using System.Collections.Generic;
using System.Linq;

var nums = new[] { 1, 2, 3, 4, 5 };

// 无种子 Aggregate：用第一个元素作为初始累加器
var product = nums.Aggregate((acc, x) => acc * x);
Console.WriteLine($"1×2×3×4×5 = {product}");

var sentence = new[] { "LINQ", "让", "代码", "更", "简洁" };
var joined = sentence.Aggregate((acc, s) => acc + " " + s);
Console.WriteLine(joined);

// 带种子的 Aggregate：seed + func + resultSelector
var trace = nums.Aggregate(
    seed: "0",
    func: (acc, x) => acc + $" +{x}",
    resultSelector: acc => acc + " = 15");
Console.WriteLine(trace);

// 数值聚合：Sum / Min / Max / Average / Count
var scores = new[] { 88, 92, 76, 95, 61 };
Console.WriteLine($"总分={scores.Sum()} 最低={scores.Min()} 最高={scores.Max()} 平均={scores.Average():F1} 及格数={scores.Count(s => s >= 60)}");

// 空序列：Sum 返回 0；Average / Min / Max 抛 InvalidOperationException
var empty = Array.Empty<int>();
Console.WriteLine($"空集合 Sum={empty.Sum()}");
try
{
    Console.WriteLine(empty.Average());
}
catch (InvalidOperationException)
{
    Console.WriteLine("空集合 Average 抛 InvalidOperationException");
}

// 可空重载：空序列返回 null，不会抛异常
Console.WriteLine($"空集合 可空Average={scores.Where(s => s > 100).Average(s => (int?)s) ?? -1}");

// 找最大值对应的元素：MaxBy（.NET 6+）
var highest = scores.MaxBy(s => s);
Console.WriteLine($"最高分元素: {highest}");`

const outputAggregate = `1×2×3×4×5 = 120
LINQ 让 代码 更 简洁
0 +1 +2 +3 +4 +5 = 15
总分=412 最低=61 最高=95 平均=82.4 及格数=5
空集合 Sum=0
空集合 Average 抛 InvalidOperationException
空集合 可空Average=-1
最高分元素: 95`

const codeSetOps = `using System;
using System.Collections.Generic;
using System.Linq;

var names = new[] { "亚瑟", "后羿", "澜" };
var ranks = new[] { 1, 2, 3 };

// Zip：按位置一一配对，长度以较短序列为准
var podium = names.Zip(ranks, (n, r) => $"{r}. {n}");
Console.WriteLine($"领奖台: {string.Join(" | ", podium)}");

var teamA = new[] { "亚瑟", "后羿", "安琪拉", "后羿" };
var teamB = new[] { "后羿", "澜", "瑶" };

// Union：并集并自动去重
Console.WriteLine($"Union: {string.Join(", ", teamA.Union(teamB))}");

// Intersect：交集（去重）
Console.WriteLine($"Intersect: {string.Join(", ", teamA.Intersect(teamB))}");

// Except：差集（A 中有、B 中没有，去重）
Console.WriteLine($"Except(A-B): {string.Join(", ", teamA.Except(teamB))}");

// Concat：拼接，保留重复
Console.WriteLine($"Concat 数量: {teamA.Concat(teamB).Count()}");

// Contains：成员判断
Console.WriteLine($"Contains(澜 in A): {teamA.Contains("澜")}");
Console.WriteLine($"Contains(后羿 in A): {teamA.Contains("后羿")}");

// HashSet 加速大量 Contains，再配合 Distinct 去重
var banned = new HashSet<string>(teamB);
var safe = teamA.Where(n => !banned.Contains(n)).Distinct();
Console.WriteLine($"避开 B 后的名单: {string.Join(", ", safe)}");

// DistinctBy（.NET 6+）：按某个属性去重，保留每个 key 第一次出现的元素
var players = new[]
{
    new Player("亚瑟", "战士"),
    new Player("赵云", "战士"),
    new Player("后羿", "射手"),
    new Player("孙尚香", "射手"),
};
var onePerRole = players.DistinctBy(p => p.Role).Select(p => $"{p.Role}:{p.Name}");
Console.WriteLine($"每职业一人: {string.Join(", ", onePerRole)}");

record Player(string Name, string Role);`

const outputSetOps = `领奖台: 1. 亚瑟 | 2. 后羿 | 3. 澜
Union: 亚瑟, 后羿, 安琪拉, 澜, 瑶
Intersect: 后羿
Except(A-B): 亚瑟, 安琪拉
Concat 数量: 7
Contains(澜 in A): False
Contains(后羿 in A): True
避开 B 后的名单: 亚瑟, 安琪拉
每职业一人: 战士:亚瑟, 射手:后羿`

const codeQuerySyntax = `using System;
using System.Collections.Generic;
using System.Linq;

var customers = new List<Customer>
{
    new("c1", "Alice", "上海"),
    new("c2", "Bob", "北京"),
    new("c3", "Carol", "上海"),
    new("c4", "David", "广州"),
};

var orders = new List<Order>
{
    new(1, "c1", 120m),
    new(2, "c2", 300m),
    new(3, "c1", 80m),
    new(4, "c3", 250m),
    new(5, "c2", 150m),
    new(6, "c1", 400m),
    new(7, "c9", 999m), // 孤儿订单：客户表中不存在 c9
};

// 查询语法：join + let + group ... into + having 风格的 where
var report =
    from o in orders
    join c in customers on o.CustomerId equals c.Id
    let city = c.City
    group o by new { c.Name, city } into g
    where g.Sum(o => o.Amount) >= 300m
    orderby g.Sum(o => o.Amount) descending
    select new
    {
        Customer = g.Key.Name,
        g.Key.city,
        Count = g.Count(),
        Total = g.Sum(o => o.Amount),
    };

Console.WriteLine("== 消费 >= 300 的客户 ==");
foreach (var r in report)
    Console.WriteLine($"{r.Customer}（{r.city}）: {r.Count} 单, 合计 ¥{r.Total}");

// 等价的方法语法版本
var methodForm = orders
    .Join(customers, o => o.CustomerId, c => c.Id, (o, c) => new { o, c })
    .GroupBy(x => new { x.c.Name, x.c.City })
    .Where(g => g.Sum(x => x.o.Amount) >= 300m)
    .OrderByDescending(g => g.Sum(x => x.o.Amount))
    .Select(g => $"{g.Key.Name}（{g.Key.City}）: {g.Count()} 单, 合计 ¥{g.Sum(x => x.o.Amount)}");

var reportText = report.Select(r => $"{r.Customer}（{r.city}）: {r.Count} 单, 合计 ¥{r.Total}");
Console.WriteLine($"两种写法一致: {methodForm.SequenceEqual(reportText)}");

record Customer(string Id, string Name, string City);
record Order(int Id, string CustomerId, decimal Amount);`

const outputQuerySyntax = `== 消费 >= 300 的客户 ==
Alice（上海）: 3 单, 合计 ¥600
Bob（北京）: 2 单, 合计 ¥450
两种写法一致: True`

const codeOrderReport = `using System;
using System.Collections.Generic;
using System.Linq;

var orders = new List<Order>
{
    new(1, "Alice", "游戏", 199m, false),
    new(2, "Alice", "书", 45m, false),
    new(3, "Bob", "电子", 599m, false),
    new(4, "Bob", "游戏", 99m, true),
    new(5, "Carol", "书", 30m, false),
    new(6, "Alice", "电子", 1299m, false),
    new(7, "Bob", "书", 25m, false),
    new(8, "David", "游戏", 349m, false),
    new(9, "Carol", "电子", 799m, true),
};

// 1) 排除退款订单，按分类汇总
var categoryReport = orders
    .Where(o => !o.Refunded)
    .GroupBy(o => o.Category)
    .Select(g => new
    {
        Category = g.Key,
        OrderCount = g.Count(),
        Revenue = g.Sum(o => o.Amount),
        MaxOrder = g.Max(o => o.Amount),
        AvgOrder = g.Average(o => o.Amount),
    })
    .OrderByDescending(x => x.Revenue);

Console.WriteLine("== 分类营收（不含退款）==");
foreach (var r in categoryReport)
    Console.WriteLine($"{r.Category}: {r.OrderCount} 单, 营收 ¥{r.Revenue}, 均价 {r.AvgOrder:F1}, 最大单 ¥{r.MaxOrder}");

// 2) 用带种子的 Aggregate 拼出客户消费明细摘要
var customerDigest = orders
    .Where(o => !o.Refunded)
    .GroupBy(o => o.Customer)
    .OrderBy(g => g.Key, StringComparer.Ordinal)
    .Select(g => g.Aggregate(
        seed: $"客户 {g.Key}: ",
        func: (acc, o) => acc + $"[{o.Category} ¥{o.Amount}] ",
        resultSelector: acc => acc + $"合计 ¥{g.Sum(o => o.Amount)}"));

Console.WriteLine("== 客户消费摘要 ==");
foreach (var line in customerDigest)
    Console.WriteLine(line);

// 3) 客户消费 Top 3
var top3 = orders
    .Where(o => !o.Refunded)
    .GroupBy(o => o.Customer)
    .Select(g => new { Customer = g.Key, Total = g.Sum(o => o.Amount), Orders = g.Count() })
    .OrderByDescending(x => x.Total)
    .Take(3);

Console.WriteLine("== 客户消费 Top 3 ==");
foreach (var t in top3)
    Console.WriteLine($"  {t.Customer}: {t.Orders} 单, ¥{t.Total}");

record Order(int Id, string Customer, string Category, decimal Amount, bool Refunded);`

const outputOrderReport = `== 分类营收（不含退款）==
电子: 2 单, 营收 ¥1898, 均价 949.0, 最大单 ¥1299
游戏: 2 单, 营收 ¥548, 均价 274.0, 最大单 ¥349
书: 3 单, 营收 ¥100, 均价 33.3, 最大单 ¥45
== 客户消费摘要 ==
客户 Alice: [游戏 ¥199] [书 ¥45] [电子 ¥1299] 合计 ¥1543
客户 Bob: [电子 ¥599] [书 ¥25] 合计 ¥624
客户 Carol: [书 ¥30] 合计 ¥30
客户 David: [游戏 ¥349] 合计 ¥349
== 客户消费 Top 3 ==
  Alice: 3 单, ¥1543
  Bob: 2 单, ¥624
  David: 1 单, ¥349`

const codeLogAnalysis = `using System;
using System.Collections.Generic;
using System.Linq;

var logs = new List<LogEntry>
{
    new(new DateTime(2026, 12, 15, 10, 0, 1), "INFO",  "/api/users", 42),
    new(new DateTime(2026, 12, 15, 10, 0, 2), "WARN",  "/api/orders", 850),
    new(new DateTime(2026, 12, 15, 10, 0, 3), "ERROR", "/api/pay", 2300),
    new(new DateTime(2026, 12, 15, 10, 0, 4), "INFO",  "/api/users", 55),
    new(new DateTime(2026, 12, 15, 10, 0, 5), "ERROR", "/api/pay", 1800),
    new(new DateTime(2026, 12, 15, 10, 0, 6), "INFO",  "/api/orders", 120),
    new(new DateTime(2026, 12, 15, 10, 0, 7), "WARN",  "/api/orders", 920),
    new(new DateTime(2026, 12, 15, 10, 0, 8), "ERROR", "/api/users", 3100),
    new(new DateTime(2026, 12, 15, 10, 0, 9), "INFO",  "/api/pay", 88),
};

// 1) 按级别统计，出现次数多的排前面
var byLevel = logs
    .GroupBy(l => l.Level)
    .OrderByDescending(g => g.Count())
    .Select(g => $"{g.Key}: {g.Count()} 条");

Console.WriteLine($"按级别: {string.Join(", ", byLevel)}");

// 2) 每个接口的请求数、平均耗时、慢请求数、最慢耗时
var byEndpoint = logs
    .GroupBy(l => l.Endpoint)
    .Select(g => new
    {
        Endpoint = g.Key,
        Requests = g.Count(),
        AvgMs = g.Average(l => l.Milliseconds),
        Slow = g.Count(l => l.Milliseconds > 1000),
        MaxMs = g.Max(l => l.Milliseconds),
    })
    .OrderByDescending(x => x.AvgMs);

Console.WriteLine("== 接口性能 ==");
foreach (var e in byEndpoint)
    Console.WriteLine($"{e.Endpoint} 请求 {e.Requests} 平均 {e.AvgMs:F1}ms 最慢 {e.MaxMs}ms 慢请求 {e.Slow}");

// 3) ToLookup：按分钟桶查看错误端点
var errorsByMinute = logs
    .Where(l => l.Level == "ERROR")
    .ToLookup(l => l.Time.ToString("HH:mm"), l => l.Endpoint);

foreach (var bucket in errorsByMinute)
    Console.WriteLine($"分钟 {bucket.Key} 错误端点: {string.Join(", ", bucket)}");

// 4) Aggregate：拼出 Top3 最慢请求摘要
var slowest = logs
    .OrderByDescending(l => l.Milliseconds)
    .Take(3)
    .Aggregate("", (acc, l) => acc + $"{l.Endpoint}({l.Milliseconds}ms) > ");
Console.WriteLine($"Top3 慢请求: {slowest.TrimEnd(' ', '>')}");

record LogEntry(DateTime Time, string Level, string Endpoint, int Milliseconds);`

const outputLogAnalysis = `按级别: INFO: 4 条, ERROR: 3 条, WARN: 2 条
== 接口性能 ==
/api/pay 请求 3 平均 1396.0ms 最慢 2300ms 慢请求 2
/api/users 请求 3 平均 1065.7ms 最慢 3100ms 慢请求 1
/api/orders 请求 3 平均 630.0ms 最慢 920ms 慢请求 0
分钟 10:00 错误端点: /api/pay, /api/pay, /api/users
Top3 慢请求: /api/users(3100ms) > /api/pay(2300ms) > /api/pay(1800ms)`
</script>

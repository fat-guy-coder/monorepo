<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🗺️ Dictionary 与 HashSet</h1>
          <p class="text-sm text-slate-500 mt-1">哈希表原理解析、TryGetValue 惯用法、自定义 Key 相等性、HashSet 去重与集合运算</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段4 · 第2节</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要 Dictionary：哈希表原理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          List&lt;T&gt; 按「下标」存数据，值存在第几个位置是固定的；但业务里更常见的是「按 key 找值」——按玩家 ID 查等级、按物品名查价格、按技能 ID 查冷却时间。如果用 List 存，每次查都得从头遍历，<strong>O(n)</strong>；数据一多，循环里再套查询就成了 O(n²)。
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;TKey, TValue&gt;</code> 是 C# 的<strong>泛型哈希表</strong>，通过「先算哈希、再定位桶」把平均查找降到 <strong>O(1)</strong>。
          同样位于 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">System.Collections.Generic</code>，和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet&lt;T&gt;</code> 是「只存 key、不存 value」的兄弟结构。
        </p>

        <p class="text-slate-600 mb-2 font-medium">执行流程拆解：一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">dict[key]</code> 查找是怎么在 O(1) 内完成的？</p>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li>调用 <code>key.GetHashCode()</code> 得到一个 32 位整数哈希值（string / int 都有高质量实现）。</li>
          <li>用哈希值对桶数量取模（内部做了位运算优化），得到<strong>桶下标</strong>（bucket）。</li>
          <li>桶里保存的是 entry 链表的头下标；沿着链逐个比较：<strong>先比 hashCode</strong>（便宜），相同再调用 <code>Equals</code>（精确）。</li>
          <li>命中 → 直接返回 value 或覆盖；没命中 → 新增 entry 并挂到桶上，Count++。</li>
          <li>当条目数接近桶数时（装载因子约 0.72），触发 Resize：桶数量翻倍，<strong>所有 entry 重新分桶</strong>（这一步 O(n)）。</li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">操作</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">平均复杂度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>dict[key]</code> / <code>TryGetValue</code></td>
                <td class="px-4 py-2 border border-slate-200">O(1)</td>
                <td class="px-4 py-2 border border-slate-200">哈希定位；极端哈希冲突退化为 O(n)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Add</code> / 索引器写入 / <code>Remove</code></td>
                <td class="px-4 py-2 border border-slate-200">O(1)</td>
                <td class="px-4 py-2 border border-slate-200">扩容那次是 O(n)，均摊仍 O(1)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ContainsKey</code> / <code>ContainsValue</code></td>
                <td class="px-4 py-2 border border-slate-200">O(1) / O(n)</td>
                <td class="px-4 py-2 border border-slate-200">按 key 快；按 value 必须扫全部</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Keys</code> / <code>Values</code></td>
                <td class="px-4 py-2 border border-slate-200">O(1)</td>
                <td class="px-4 py-2 border border-slate-200">返回<strong>实时视图</strong>，不复制数据；遍历本身 O(n)</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>foreach</code> 遍历</td>
                <td class="px-4 py-2 border border-slate-200">O(n)</td>
                <td class="px-4 py-2 border border-slate-200">遍历顺序不保证</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 font-medium">对 key 的硬性要求：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不能为 null</strong>：引用类型的 key 传 null 会抛 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">ArgumentNullException</code>（C# 的可空注解会把 TKey 标成 notnull）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>哈希要稳定</strong>：同一个 key 每次 <code>GetHashCode()</code> 必须返回相同的值；<code>Equals</code> 返回 true 的两个对象哈希必须相同。所以 key 最好是不可变的（string、int、enum、record）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>相等性一致</strong>：Dictionary 用 <code>EqualityComparer&lt;TKey&gt;.Default</code>（调用类型的 Equals/GetHashCode），也可以在构造函数里传自定义的 <code>IEqualityComparer&lt;TKey&gt;</code>（比如 <code>StringComparer.OrdinalIgnoreCase</code>）。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeWhy" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputWhy" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          Dictionary 就像<strong>图书馆的索引柜</strong>：先按书名的哈希（类似拼音首字母）决定放进哪个抽屉（桶）；同一个抽屉里可能有多张索引卡（哈希冲突），要逐张核对完整书名（Equals）。找书时直接拉开对应抽屉翻一两张卡就到手了（O(1)），不需要从第一排书架一本本看过去（List 的 O(n)）。但如果索引卡上写的书名被改了（可变 key 发生变化），按旧索引就再也找不到那本书——书还在抽屉里，却成了「幽灵条目」。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>Dictionary&lt;TKey, TValue&gt;</code> 最接近 JS 的 <code>Map</code>：<code>dict[k]</code> ≈ <code>map.get(k)</code>，<code>dict[k] = v</code> ≈ <code>map.set(k, v)</code>，<code>ContainsKey(k)</code> ≈ <code>map.has(k)</code>，<code>Remove(k)</code> ≈ <code>map.delete(k)</code>，<code>Count</code> ≈ <code>map.size</code>。区别是：① JS 的 <code>map.get(k)</code> 找不到返回 <code>undefined</code>，C# 索引器读缺失 key 直接<strong>抛 KeyNotFoundException</strong>，所以要用 <code>TryGetValue</code>；② 普通 JS 对象 <code>obj[k]</code> 的 key 只能是 string/symbol，而 C# 的 key 可以是任意实现了相等性的类型（如 tuple、record）。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Dictionary 就是 Go 的 <code>map[string]int</code>：<code>new Dictionary&lt;string, int&gt;()</code> ≈ <code>make(map[string]int)</code>，<code>new Dictionary&lt;string, int&gt;(1000)</code> ≈ <code>make(map[string]int, 1000)</code>，<code>Remove(k)</code> ≈ <code>delete(m, k)</code>，<code>Keys</code>/<code>Values</code> ≈ <code>for k := range m</code>。最大的语法差异在读取：Go 用 <code>v, ok := m[k]</code> 一次拿到值和「存在吗」，C# 用 <code>dict.TryGetValue(k, out var v)</code> 一一对应；Go 直接 <code>m[k]</code> 读缺失 key 会返回<strong>零值</strong>，C# 索引器则会抛异常。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          创建与初始化：Add vs 索引器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Dictionary 的初始化有两条路：<strong>集合初始化器</strong>用索引器写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">["key"] = value</code>（存在就覆盖、不存在就新增）；<strong><code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add(key, value)</code></strong> 则严格要求 key 不存在，重复添加会抛异常。
          「覆盖还是报错」是二者最本质的区别，也是实际开发中最常见的选型点：<strong>幂等写入/配置覆盖用索引器，强调唯一性约束（如注册用户 ID）用 Add 或 TryAdd</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeCreateDict" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputCreateDict" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">key 不存在</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">key 已存在</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>dict[key] = value</code></td>
                <td class="px-4 py-2 border border-slate-200">新增</td>
                <td class="px-4 py-2 border border-slate-200"><strong>静默覆盖</strong>旧值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>dict.Add(key, value)</code></td>
                <td class="px-4 py-2 border border-slate-200">新增</td>
                <td class="px-4 py-2 border border-slate-200">抛 <code>ArgumentException</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>dict.TryAdd(key, value)</code></td>
                <td class="px-4 py-2 border border-slate-200">新增并返回 true</td>
                <td class="px-4 py-2 border border-slate-200">不修改并返回 false</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <strong>索引器写入会静默新增 key</strong>：想「读取」却手滑写成 <code>if (dict[key] == 1)</code> 这种误用，或拼错 key 名用索引器赋值，会在字典里悄悄多出一条脏数据。写入前想确认 key 是否存在，用 <code>ContainsKey</code> / <code>TryAdd</code>。<br/>
          (2) 集合初始化器 <code>{ ["a"] = 1, ["a"] = 2 }</code> 用索引器赋值，<strong>不会</strong>报重复异常（后者覆盖前者）；若想严格禁止重复 key，请初始化空字典后逐个 <code>Add</code> 或用 <code>ToDictionary</code>（重复 key 会抛 ArgumentException）。<br/>
          (3) key 不能是 null：<code>dict[null] = 1</code> 抛 <code>ArgumentNullException</code>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          已知条目数量时用容量构造函数 <code>new Dictionary&lt;string, int&gt;(1000)</code>，可以减少多次 Resize 带来的重新分桶。按「key 查重后写入」的常见模式，<code>dict.TryAdd(key, value)</code> 比 <code>if (!dict.ContainsKey(key)) dict.Add(key, value);</code> 少一次哈希查询，而且更简洁。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          读取与判断：TryGetValue / ContainsKey / 索引器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          初学者最常见的写法是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">if (dict.ContainsKey(k)) { var v = dict[k]; }</code>——能跑，但<strong>哈希查了两次</strong>。
          更地道的写法是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryGetValue(k, out var v)</code>：一次查找同时完成「判断存在 + 取出值」，是 C# 里出现频率最高的惯用法之一。
          另外，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">GetValueOrDefault(k)</code>（.NET Core 2.0+）适合「缺失时给默认值」的场景。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeRead" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputRead" title="📟 Terminal" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺失时</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">哈希次数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>TryGetValue(k, out v)</code></td>
                <td class="px-4 py-2 border border-slate-200">返回 false，v = default</td>
                <td class="px-4 py-2 border border-slate-200">1 次</td>
                <td class="px-4 py-2 border border-slate-200"><strong>首选</strong>（判断 + 取值）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ContainsKey(k)</code></td>
                <td class="px-4 py-2 border border-slate-200">返回 false</td>
                <td class="px-4 py-2 border border-slate-200">1 次</td>
                <td class="px-4 py-2 border border-slate-200">只判断存在</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>dict[k]</code></td>
                <td class="px-4 py-2 border border-slate-200">抛 <code>KeyNotFoundException</code></td>
                <td class="px-4 py-2 border border-slate-200">1 次</td>
                <td class="px-4 py-2 border border-slate-200">确定 key 一定存在时</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>GetValueOrDefault(k)</code></td>
                <td class="px-4 py-2 border border-slate-200">返回 default（如 0 / null）</td>
                <td class="px-4 py-2 border border-slate-200">1 次</td>
                <td class="px-4 py-2 border border-slate-200">缺失有合理默认值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ContainsKey + dict[k]</code></td>
                <td class="px-4 py-2 border border-slate-200">—</td>
                <td class="px-4 py-2 border border-slate-200"><strong>2 次</strong></td>
                <td class="px-4 py-2 border border-slate-200">不推荐，换成 TryGetValue</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <strong>不要用 try/catch 包裹索引器来「判断 key 是否存在」</strong>：异常在 .NET 里开销很大（要捕获调用栈），缺失 key 是正常业务分支，不是异常情况。<br/>
          (2) <code>GetValueOrDefault("火把")</code> 返回 0 时，你分不清「key 存在且值是 0」还是「key 不存在」——需要区分就换 <code>TryGetValue</code>。<br/>
          (3) <code>TryGetValue</code> 的 out 变量在返回 false 时是 <code>default(TValue)</code>（引用类型为 null、int 为 0），别拿到就无脑解引用。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          养成固定模板：<code>if (dict.TryGetValue(key, out var value)) { 使用 value; } else { 处理缺失; }</code>。读取配置、缓存查询、按 ID 找实体都按这个模式写；<code>GetValueOrDefault</code> 只用于统计类、累加类逻辑（如 <code>counts[word] = counts.GetValueOrDefault(word) + 1</code>）。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          修改、删除与 Keys / Values
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Dictionary 的 key 一旦插入就<strong>不能在原位改名</strong>：想改 key 只能 <code>Remove</code> 旧 key 再插入新 key（这也会改变遍历顺序）。
          value 则可以随时重新赋值。<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Keys</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Values</code> 返回的是<strong>实时只读视图</strong>——不会复制数据，字典变了视图也跟着变，所以不要在长期持有的视图上做「快照」假设。
          删除用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Remove(key)</code>（返回 bool），或者 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Remove(key, out value)</code> 同时取出被删的值。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeModify" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputModify" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          对外暴露内部字典时，返回类型用 <code>IReadOnlyDictionary&lt;TKey, TValue&gt;</code>（<code>Dictionary</code> 实现了该接口，转换是零成本的引用转换），而不是暴露可变 <code>Dictionary</code>。需要严格的只读包装用 <code>ReadOnlyDictionary&lt;TKey, TValue&gt;</code>（会阻止调用方强转回 Dictionary 修改，但仍是实时视图）。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code>prices[key]</code> 这种「按 key 改 value」不会改变字典的版本号，所以可以在 <code>foreach (string k in dict.Keys)</code> 里安全地执行 <code>dict[k] += 5</code>；<strong>新增 key</strong> 则一定会让枚举器抛异常。至于遍历中<strong>删除</strong>，.NET Core 3.0+ / .NET 5+ 允许继续遍历（.NET Framework 会抛异常），但为了兼容性、以及一次删多个时更稳妥，推荐先 <code>dict.Keys.ToList()</code> 复制出 key 列表再删。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          遍历与 KeyValuePair
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          遍历 Dictionary 时，每个元素是 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">KeyValuePair&lt;TKey, TValue&gt;</code>（属性 <code>Key</code>、<code>Value</code>）。C# 7+ 支持<strong>解构</strong>，可以直接写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">foreach (var (name, score) in dict)</code>，和 JS 的 <code>Object.entries()</code> / <code>Map</code> 解构很相似。
          需要排序输出时，Dictionary 本身不排序，用 LINQ 的 <code>OrderBy</code> / <code>OrderByDescending</code> 生成新序列即可。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeIterate" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputIterate" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <strong>不要依赖 Dictionary 的遍历顺序</strong>：规范不保证任何顺序。当前 .NET 实现在「只添加/覆盖、不删除」时通常保持插入顺序，但一旦 <code>Remove</code> 后再插入，新 entry 可能复用被释放的槽位，顺序就会变。需要语义上的顺序请用 <code>List&lt;T&gt;</code>、<code>SortedDictionary&lt;TKey, TValue&gt;</code>（按 key 排序），或 .NET 9 新增的 <code>OrderedDictionary&lt;TKey, TValue&gt;</code>。<br/>
          (2) 遍历中<strong>新增 key</strong> 必抛 <code>InvalidOperationException</code>；<strong>删除 key</strong> 在 .NET Core 3.0+ / .NET 5+ 中受支持（不会抛异常，继续遍历剩余元素），在 .NET Framework 中会抛异常——为了兼容与意图清晰，要边遍历边删时先对 <code>dict.Keys.ToList()</code> 遍历。<br/>
          (3) 解构遍历 <code>foreach (var (k, v) in dict)</code> 里的 <code>v</code> 是值拷贝（值类型），直接改 <code>v</code> 不会写回字典；必须 <code>dict[k] = ...</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>foreach (var (k, v) in dict)</code> ≈ <code>for (const [k, v] of map)</code> 或 <code>Object.entries(obj)</code>；<code>dict.Keys</code> ≈ <code>map.keys()</code>；<code>dict.Values</code> ≈ <code>map.values()</code>；<code>dict.OrderByDescending(kv =&gt; kv.Value)</code> ≈ <code>[...map].sort((a, b) =&gt; b[1] - a[1])</code>（JS 里要先展开成数组才能 sort）。注意 JS 的 Map 规范保证<strong>插入顺序</strong>，C# 的 Dictionary 则明确不保证——这是迁移时最容易想当然的地方。
          </p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          自定义 Key 的相等性：record / override / IEqualityComparer
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          string、int、enum 当 key 都没问题，因为它们已经正确实现了 Equals 和 GetHashCode。但当你用<strong>自定义类型</strong>当 key（例如用坐标 <code>(x, y)</code> 索引地图格子、用复合条件索引缓存），就要特别小心：
          普通 <code>class</code> 默认继承 <code>object</code> 的<strong>引用相等</strong>——两个 <code>new</code> 出来、字段一模一样的对象会被当成不同的 key，字典永远查不到。
          最省心的办法是使用 <strong><code>record</code></strong>：编译器自动按所有字段生成 <code>Equals</code> 和 <code>GetHashCode</code>，天然适合当 key。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果必须用普通 class，就要同时重写 <code>Equals</code> 和 <code>GetHashCode</code>（或实现 <code>IEquatable&lt;T&gt;</code>），并且遵守契约：<strong>Equals 为 true 的两个对象，GetHashCode 必须相等</strong>。
          另一条路是给字典传入 <code>IEqualityComparer&lt;TKey&gt;</code>——例如 <code>StringComparer.OrdinalIgnoreCase</code> 让字符串 key 忽略大小写；也可以自己实现 comparer 复用同一套规则。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codeKeyEq" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputKeyEq" title="📟 Terminal" />
        </div>

        <p class="text-slate-600 mb-2 font-medium">普通 class 正确实现相等性的写法：</p>
        <div class="mb-4">
          <Code language="csharp" :code="codeOverride" title="EnemyKey.cs" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <strong>可变对象绝对不能当 key</strong>：如果 GetHashCode 依赖的字段在插入后被修改，哈希值就变了——<code>ContainsKey</code>、索引器、<code>Remove</code> 全部找不到它，而旧条目还占着位置无法访问（内存泄漏 + 逻辑 bug）。<br/>
          (2) 只重写 <code>Equals</code> 不重写 <code>GetHashCode</code>（或反过来）会导致「看起来相等却查不到」：字典先按哈希分桶，哈希不同根本不会调用 Equals。<br/>
          (3) 用 <code>StringComparer.OrdinalIgnoreCase</code> 时，「HP」和「hp」是同一个 key，只能存在一条；如果你既想忽略大小写又需要保留原始大小写，需要把原始 key 存进 value 或单独保存。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          <code>IEqualityComparer</code> 就像给图书馆前台换一套「判定两本书是否相同」的规则：默认规则是「出版社 + 书名 + 版次完全一致才算同一本」；换成忽略大小写规则后，「C# 入门」和「c# 入门」会被归为同一本书。规则可以换，但必须<strong>前后一致</strong>——找书和放书用同一套规则，否则永远对不上。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 的 map 要求 key 类型是 <strong>comparable</strong>（可以用 <code>==</code> 比较）：int、string、struct（字段都可比较）可以；slice、map、function 不行（编译期报错）。C# 更宽松：任何类型都能当 key，运行时通过 <code>Equals</code>/<code>GetHashCode</code> 决定——所以 C# 里「普通 class 按引用比较」相当于 Go 里用指针当 key，而 <code>record</code> 按值比较才更接近 Go 的 struct key。
          </p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          HashSet&lt;T&gt;：去重与集合运算
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet&lt;T&gt;</code> 可以理解为「只有 key、没有 value 的 Dictionary」：它用同一套哈希机制保证元素唯一，<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Add</code> 返回 bool 表示是否真的新增（重复元素返回 false），<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Contains</code> 平均 O(1)。
          它最常出现在两个场景：<strong>去重</strong>（<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">new HashSet&lt;T&gt;(list)</code>）和<strong>集合运算</strong>（并集、交集、差集、子集判断）。
          注意所有 <code>UnionWith</code> 之类的方法都是<strong>原地修改</strong>调用方集合，不想改动原集合就先复制一份。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">是否修改当前集合</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>UnionWith(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">并集 A ∪ B（两边都算）</td>
                <td class="px-4 py-2 border border-slate-200">是</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>IntersectWith(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">交集 A ∩ B（两边都有）</td>
                <td class="px-4 py-2 border border-slate-200">是</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>ExceptWith(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">差集 A − B（A 有 B 没有）</td>
                <td class="px-4 py-2 border border-slate-200">是</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>SymmetricExceptWith(other)</code></td>
                <td class="px-4 py-2 border border-slate-200">对称差（只在一边出现）</td>
                <td class="px-4 py-2 border border-slate-200">是</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>IsSubsetOf / IsSupersetOf</code></td>
                <td class="px-4 py-2 border border-slate-200">子集 / 超集判断</td>
                <td class="px-4 py-2 border border-slate-200">否，返回 bool</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>Overlaps / SetEquals</code></td>
                <td class="px-4 py-2 border border-slate-200">是否有交集 / 是否完全相同</td>
                <td class="px-4 py-2 border border-slate-200">否，返回 bool</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><code>RemoveWhere(match)</code></td>
                <td class="px-4 py-2 border border-slate-200">删除所有满足条件的元素</td>
                <td class="px-4 py-2 border border-slate-200">是，返回删除数量</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="codeHashSet" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputHashSet" title="📟 Terminal" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          (1) <strong>去重优先 HashSet</strong>：<code>list.Distinct().ToList()</code> 也能去重，但只做一次；如果后续还要反复判断「这个元素在不在」，直接维护 <code>HashSet&lt;T&gt;</code> 更省事（Contains 是 O(1)）。<br/>
          (2) <strong>做集合运算前先复制</strong>：<code>new HashSet&lt;string&gt;(skillsA)</code> 后再 <code>UnionWith</code>，避免把业务数据 skillsA 改掉。<br/>
          (3) <strong>元素类型同样要求相等性正确</strong>：<code>HashSet&lt;Point&gt;</code> 用 record 没问题；<code>HashSet&lt;普通class&gt;</code> 按引用去重，结果往往不是你要的。<br/>
          (4) 需要「同时保留重复次数」时不要用 HashSet，用 <code>Dictionary&lt;T, int&gt;</code>（下一节词频统计）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code>HashSet&lt;T&gt;</code> 几乎就是 JS 的 <code>Set</code>：<code>new HashSet&lt;(raw)&gt;</code> ≈ <code>new Set(raw)</code>，<code>Add</code> ≈ <code>set.add()</code>，<code>Contains</code> ≈ <code>set.has()</code>，<code>Remove</code> ≈ <code>set.delete()</code>，<code>Count</code> ≈ <code>set.size</code>。差异是 JS 的 Set 没有内置集合运算（要自己基于 <code>has</code> 过滤），而 C# 的 HashSet 直接提供 <code>UnionWith / IntersectWith / ExceptWith</code>，并且集合运算类方法都是原地修改，用之前记得复制。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          Go 没有内置的 Set 类型，惯用 <code>set := map[string]struct{}{}</code> 来模拟：空结构体 <code>struct{}{}</code> 不占内存，只把 key 当集合元素。<code>_, ok := set[x]</code> ≈ <code>hashSet.Contains(x)</code>，<code>delete(set, x)</code> ≈ <code>hashSet.Remove(x)</code>。去重写成 <code>for _, v := range list { set[v] = struct{}{} }</code>；并集/交集/差集在 Go 里要手写循环，C# 的 HashSet 已经封装好了。
          </p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Dictionary vs Go map，与线程安全提示
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Dictionary 和 Go 的 map 是同一类数据结构，用法高度对应；但两者在「读缺失 key」「遍历顺序」「并发安全」上的约定不同，下面这张表可以当作迁移速查。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# Dictionary&lt;TKey, TValue&gt;</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Go map[K]V</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">创建</td>
                <td class="px-4 py-2 border border-slate-200"><code>new Dictionary&lt;string, int&gt;()</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>make(map[string]int)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">预设容量</td>
                <td class="px-4 py-2 border border-slate-200"><code>new Dictionary&lt;string, int&gt;(1000)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>make(map[string]int, 1000)</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">读缺失 key</td>
                <td class="px-4 py-2 border border-slate-200">索引器抛 <code>KeyNotFoundException</code></td>
                <td class="px-4 py-2 border border-slate-200">返回零值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">判断并取值</td>
                <td class="px-4 py-2 border border-slate-200"><code>dict.TryGetValue(k, out v)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>v, ok := m[k]</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">删除</td>
                <td class="px-4 py-2 border border-slate-200"><code>dict.Remove(k)</code> 返回 bool</td>
                <td class="px-4 py-2 border border-slate-200"><code>delete(m, k)</code> 无返回值</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">遍历</td>
                <td class="px-4 py-2 border border-slate-200"><code>foreach (var (k, v) in dict)</code></td>
                <td class="px-4 py-2 border border-slate-200"><code>for k, v := range m</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">遍历顺序</td>
                <td class="px-4 py-2 border border-slate-200">不保证</td>
                <td class="px-4 py-2 border border-slate-200">明确随机化（每次可能不同）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">key 相等规则</td>
                <td class="px-4 py-2 border border-slate-200">equals + GetHashCode，可传 IEqualityComparer</td>
                <td class="px-4 py-2 border border-slate-200">必须 comparable（== 可用）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">nil / null</td>
                <td class="px-4 py-2 border border-slate-200">字典变量 null → NullReferenceException；key 不能为 null</td>
                <td class="px-4 py-2 border border-slate-200">nil map 可读（返回零值），写入会 panic</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">并发写</td>
                <td class="px-4 py-2 border border-slate-200">不支持，可能数据损坏；用 <code>ConcurrentDictionary</code> / <code>lock</code></td>
                <td class="px-4 py-2 border border-slate-200">不支持，会 fatal error: concurrent map writes</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">Set 对应物</td>
                <td class="px-4 py-2 border border-slate-200"><code>HashSet&lt;T&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">无内置，用 <code>map[T]struct{}</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>线程安全提示</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary</code> 和 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet</code> 都<strong>不是线程安全</strong>的。哪怕「一个线程只读、一个线程写」也不安全（读的过程中内部数组可能正在 Resize）。常见方案：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>粗粒度锁</strong>：<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">lock (gate) { dict[key] = value; }</code>，简单可靠，适合写冲突不剧烈的场景。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>ConcurrentDictionary&lt;TKey, TValue&gt;</strong>（System.Collections.Concurrent）：为高并发读写设计，提供原子的 <code>AddOrUpdate</code>、<code>GetOrAdd</code>、<code>TryAdd</code>、<code>TryRemove</code>。注意复合操作（先查再判断再写）仍需要 <code>GetOrAdd</code> 这类原子方法或锁保护。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不可变快照</strong>：读多写少且需要定期发布配置/缓存时，用 <code>ImmutableDictionary&lt;TKey, TValue&gt;</code> 或 <code>ImmutableHashSet&lt;T&gt;</code>，每次更新生成新对象，读线程永远看到一致快照，无需加锁。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>线程局部 / 分片</strong>：先按 key 把数据分到多个字典（每个线程或每个分片一把锁），减少锁竞争——高并发计数器的常见优化。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="codeConcurrent" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputConcurrent" title="📟 Terminal" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) <code>ConcurrentDictionary</code> 不是「整本字典的事务锁」：<code>if (!d.ContainsKey(k)) d[k] = Compute();</code> 这种「先判断再写入」依然有竞态，两个线程可能都执行 Compute。要用 <code>d.GetOrAdd(k, _ =&gt; Compute())</code>（注意工厂函数可能被执行多次，但只有一次结果被存入）。<br/>
          (2) <code>foreach (var kv in concurrentDict)</code> 拿到的是<strong>弱一致快照</strong>：遍历期间其他线程的修改可能看不到，但不会抛异常，也不会卡死。<br/>
          (3) 不要用「拷贝一份普通 Dictionary 当只读快照」来省锁：拷贝过程本身读取原字典时，如果另一个线程正在写，同样不安全。要么用 <code>lock</code> 包住拷贝，要么用 immutable 集合。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          判断要不要上并发集合的经验法则：<strong>先确认数据是否真的跨线程共享</strong>。ASP.NET Core 一次请求内的局部 Dictionary 无需任何同步；跨请求共享的缓存才需要 <code>ConcurrentDictionary</code> 或 <code>IMemoryCache</code>。并发问题最好通过「避免共享」解决，其次才是「正确加锁」。
          </p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          实战：战斗日志统计与装备查询
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把本节知识点串起来：用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">TryGetValue</code> 做词频统计、<code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">OrderByDescending</code> 排名次、用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">Dictionary&lt;string, Weapon&gt;</code> 当装备表并用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">HashSet</code> 做白名单校验。注意「统计」场景用的是字典（保留次数），「去重/查重」场景才用 HashSet。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="codePractical" title="Program.cs" />
        </div>
        <div class="mb-4">
          <Code language="bash" :code="outputPractical" title="📟 Terminal" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          词频统计就像<strong>投票计票</strong>：每看到一张票（日志里一个技能名），先翻到对应候选人的计票卡（TryGetValue 找旧票数），在卡上加一；新候选人就开一张新卡。HashSet 则像<strong>签到表</strong>：只关心「这个人来过没有」，不记录来了几次，第二次签名会被直接拒绝（Add 返回 false）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          写「累加计数」时有两种等价写法：<code>dict[k] = dict.TryGetValue(k, out int c) ? c + 1 : 1;</code> 和 <code>dict[k] = dict.GetValueOrDefault(k) + 1;</code>（后者更短，.NET Core 2.0+）。若是并发环境，改用 <code>ConcurrentDictionary.AddOrUpdate(k, 1, (_, old) =&gt; old + 1)</code>，语义完全一致且原子。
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
            <p class="text-slate-700 font-medium mb-1">❌ 错误 1：索引器读缺失 key / ContainsKey + 索引器查两次 / 写入当检查</p>
            <Code language="csharp" :code="badDict1" title="Bad.cs" />
          </div>
          <div>
            <p class="text-slate-700 font-medium mb-1">❌ 错误 2：可变对象当 key / 依赖遍历顺序 / 普通 class 去重失效</p>
            <Code language="csharp" :code="badDict2" title="Bad.cs" />
          </div>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 警告：</strong>
          (1) 用 <code>string</code> 当 key 时注意用户输入的大小写与首尾空格：<code>"HP"</code> 和 <code>"hp"</code> 默认是两个不同的 key。配置文件/协议字段建议统一用 <code>StringComparer.OrdinalIgnoreCase</code> 或写入前 <code>Trim().ToUpperInvariant()</code>。<br/>
          (2) 不要用浮点数（double/float）当 key：精度误差导致「看起来相等」的值哈希不同；金额用 decimal，坐标用整数或 record。<br/>
          (3) 别把大对象直接当 key：哈希与相等性比较可能很慢；用对象的唯一 ID（int / string）当 key 更常见。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          1. <strong>读取一律 TryGetValue</strong>；确定存在才用索引器；<code>ContainsKey + 索引器</code> 改成一次 TryGetValue。<br/>
          2. <strong>key 用不可变且天然可比较的类型</strong>：string、int、enum、Guid、record；自定义 class 必须正确重写 Equals + GetHashCode 或改用 record。<br/>
          3. <strong>TryAdd / GetOrAdd 代替「先查后写」</strong>：既简洁又少一次哈希，并发下还能配合 ConcurrentDictionary 使用。<br/>
          4. <strong>不依赖遍历顺序</strong>：需要按 key 排序用 SortedDictionary，需要插入顺序用 List / OrderedDictionary，临时排版用 <code>OrderBy</code>。<br/>
          5. <strong>对外返回 IReadOnlyDictionary</strong>；只读包装用 ReadOnlyDictionary，真正不可变快照用 ImmutableDictionary。<br/>
          6. <strong>已知数量预设容量</strong>；大量查找/去重场景优先 Dictionary / HashSet，而不是 List 的 Contains。<br/>
          7. <strong>多线程共享必须同步</strong>：ConcurrentDictionary 或 lock；不可变数据直接跨线程共享。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          JS 里 <code>const m = new Map(); m.get(k)</code> 缺失返回 undefined，所以大家习惯 <code>const v = m.get(k) ?? 0</code>；C# 里对应的是 <code>dict.GetValueOrDefault(k, 0)</code>（或 <code>TryGetValue</code>）。注意不要把 C# 的 <code>dict[k]</code> 当 JS 的 <code>m.get(k)</code> 用——JS 是「安全读取」，C# 是「断言存在并读取」，缺失会抛异常。另一个差异：JS <code>Map</code> 永远保持插入顺序，C# <code>Dictionary</code> 明确不保证。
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
            <span>Dictionary&lt;TKey, TValue&gt; 是哈希表：<code>GetHashCode</code> 定位桶 → 桶内比较 hashCode 与 <code>Equals</code>；平均查找/增删 O(1)，遍历顺序不保证。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>写入：<code>dict[k] = v</code>（存在覆盖、不存在新增）vs <code>Add(k, v)</code>（重复抛 ArgumentException）vs <code>TryAdd</code>（重复返回 false）；集合初始化器用 <code>["k"] = v</code> 语法。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>读取：首选 <code>TryGetValue(k, out v)</code>，一次完成判断 + 取值；索引器读缺失 key 抛 <code>KeyNotFoundException</code>；<code>GetValueOrDefault</code> 适合有默认值的场景；<code>ContainsKey + dict[k]</code> 查两次，不推荐。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>删除与视图：<code>Remove(k)</code> 返回 bool，<code>Remove(k, out v)</code> 同时取值；<code>Keys</code>/<code>Values</code> 是实时只读视图；遍历中不能新增 key（抛 InvalidOperationException），删除在现代 .NET 受支持但推荐复制 Keys 后删，修改已有 key 的 value 始终安全。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>自定义 key：优先用 <code>record</code>（自动按值 Equals/GetHashCode）；普通 class 必须同时重写 Equals 与 GetHashCode；<code>IEqualityComparer</code>（如 <code>StringComparer.OrdinalIgnoreCase</code>）可定制比较规则；key 必须不可变、不能为 null。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>HashSet&lt;T&gt;：去重（<code>new HashSet&lt;T&gt;(list)</code>）、O(1) 存在性判断；集合运算 <code>UnionWith / IntersectWith / ExceptWith / SymmetricExceptWith</code> 均原地修改，先复制再运算；关系判断 <code>IsSubsetOf / Overlaps / SetEquals</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>线程安全：Dictionary / HashSet 非线程安全；并发方案 = lock、ConcurrentDictionary（AddOrUpdate / GetOrAdd 原子操作）或 ImmutableDictionary/ImmutableHashSet 快照。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span>与 Go map 对照：TryGetValue ≈ <code>v, ok := m[k]</code>、索引器读缺失会抛异常（Go 返回零值）、遍历顺序两者都不保证、并发写两者都会出大问题。</span>
          </li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节进入<strong>Queue / Stack / LinkedList</strong>：List 擅长按数组下标访问，Dictionary 擅长按 key 查找，而「先进先出、后进先出、任意位置插入」的队列、栈与链表各有自己的用武之地。学完它们，C# 常用集合的全景图就基本齐了。
        </p>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8 flex justify-between text-sm">
      <Link :route="'csharp-4-1-list'" text="← 上一节：List&lt;T&gt; 与集合初始化" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
      <Link :route="'csharp-4-3-queue-stack'" text="下一节：Queue / Stack / LinkedList →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要 Dictionary：哈希表原理" },
  { id: "sec-2", name: "创建与初始化：Add vs 索引器" },
  { id: "sec-3", name: "读取与判断：TryGetValue" },
  { id: "sec-4", name: "修改、删除与 Keys/Values" },
  { id: "sec-5", name: "遍历与 KeyValuePair" },
  { id: "sec-6", name: "自定义 Key 的相等性" },
  { id: "sec-7", name: "HashSet：去重与集合运算" },
  { id: "sec-8", name: "Dictionary vs Go map 与线程安全" },
  { id: "sec-9", name: "实战：战斗日志与装备查询" },
  { id: "sec-10", name: "常见错误与最佳实践" },
  { id: "sec-11", name: "小结" },
]

const codeWhy = `using System;
using System.Collections.Generic;

// 按玩家 ID 查等级：Dictionary 直接定位，List 只能线性查找
Dictionary<string, int> levels = new Dictionary<string, int>
{
    ["player_1001"] = 42,
    ["player_1002"] = 17,
    ["player_1003"] = 88
};

// 一次哈希查找：判断 + 取值
if (levels.TryGetValue("player_1002", out int level))
{
    Console.WriteLine($"player_1002 的等级: {level}");   // 17
}

// 对比：List 需要从头遍历，O(n)
List<(string Id, int Level)> list = new List<(string Id, int Level)>
{
    ("player_1001", 42),
    ("player_1002", 17),
    ("player_1003", 88)
};
var found = list.Find(p => p.Id == "player_1002");
Console.WriteLine($"List 找到的等级: {found.Level}");     // 17`

const outputWhy = `player_1002 的等级: 17
List 找到的等级: 17`

const codeCreateDict = `using System;
using System.Collections.Generic;

// 1) 集合初始化器：用索引器写法，最常用
Dictionary<string, int> stock = new Dictionary<string, int>
{
    ["铁剑"] = 1,
    ["治疗药水"] = 5,
    ["火把"] = 3
};

// 2) Add：只允许新增，key 已存在会抛 ArgumentException
stock.Add("面包", 2);
try
{
    stock.Add("铁剑", 99);      // 铁剑已存在
}
catch (ArgumentException)
{
    Console.WriteLine("Add 重复 key 失败: ArgumentException");
}

// 3) 索引器：key 存在则覆盖，不存在则新增
stock["铁剑"] = 2;              // 覆盖
stock["钥匙"] = 1;              // 新增
Console.WriteLine($"铁剑: {stock["铁剑"]}, 条目数: {stock.Count}");   // 2, 5

// 4) 从已有字典复制一份
Dictionary<string, int> copy = new Dictionary<string, int>(stock);
Console.WriteLine($"copy 条目数: {copy.Count}");                    // 5

// 5) 预设容量：1000 条以内少扩容；Count 仍是 0
Dictionary<int, string> names = new Dictionary<int, string>(1000);
names[1] = "亚瑟";
Console.WriteLine($"names[1] = {names[1]}, Count = {names.Count}"); // 亚瑟, 1

// 6) 目标类型 new（C# 9+）
Dictionary<string, int> gems = new() { ["红宝石"] = 10, ["蓝宝石"] = 20 };
Console.WriteLine($"红宝石: {gems["红宝石"]}");                    // 10`

const outputCreateDict = `Add 重复 key 失败: ArgumentException
铁剑: 2, 条目数: 5
copy 条目数: 5
names[1] = 亚瑟, Count = 1
红宝石: 10`

const codeRead = `using System;
using System.Collections.Generic;

Dictionary<string, int> stock = new Dictionary<string, int>
{
    ["铁剑"] = 2,
    ["药水"] = 5
};

// ❌ 索引器读不存在的 key：抛 KeyNotFoundException（不是返回 0）
string missingKey = "法杖";
try
{
    Console.WriteLine(stock[missingKey]);
}
catch (KeyNotFoundException)
{
    Console.WriteLine($"读取 {missingKey} 抛 KeyNotFoundException");
}

// ✅ 方式 1：TryGetValue —— 一次查找同时完成"判断 + 取值"
if (stock.TryGetValue(missingKey, out int count))
{
    Console.WriteLine($"法杖有 {count} 把");
}
else
{
    Console.WriteLine($"{missingKey} 不存在，按 0 处理");
}

// ✅ 方式 2：ContainsKey 只判断存在（哈希查询 1 次）
if (stock.ContainsKey("铁剑"))
{
    Console.WriteLine($"铁剑有 {stock["铁剑"]} 把");
}

// ✅ 方式 3：GetValueOrDefault —— 缺失时返回默认值（.NET Core 2.0+）
int fireCount = stock.GetValueOrDefault("火把");
int potionCount = stock.GetValueOrDefault("药水", -1);
Console.WriteLine($"火把: {fireCount}, 药水: {potionCount}");        // 0, 5

// ✅ 方式 4：只判断存在
Console.WriteLine($"是否存在法杖: {stock.ContainsKey(missingKey)}"); // False`

const outputRead = `读取 法杖 抛 KeyNotFoundException
法杖 不存在，按 0 处理
铁剑有 2 把
火把: 0, 药水: 5
是否存在法杖: False`

const codeModify = `using System;
using System.Collections.Generic;
using System.Linq;

Dictionary<string, int> prices = new Dictionary<string, int>
{
    ["剑"] = 120,
    ["盾"] = 80,
    ["药水"] = 30,
    ["戒指"] = 200
};

// 修改已有 value；key 不能原地改名，只能删旧插新
prices["药水"] = 35;
prices["剑"] += 10;
Console.WriteLine($"剑: {prices["剑"]}, 药水: {prices["药水"]}");  // 130, 35

// Keys / Values：实时只读视图（不是副本）
ICollection<string> keys = prices.Keys;
ICollection<int> values = prices.Values;
Console.WriteLine($"keys: [{string.Join(", ", keys)}]");
Console.WriteLine($"总价值: {values.Sum()}");                    // 130+80+35+200 = 445

// Remove(key)：删除并返回 bool
bool removedRing = prices.Remove("戒指");
Console.WriteLine($"删除戒指: {removedRing}, 剩余 {prices.Count} 条"); // True, 3

// Remove(key, out value)：同时取出被删的值（.NET Core 2.0+）
if (prices.Remove("盾", out int shieldPrice))
{
    Console.WriteLine($"卖出盾牌，回收 {shieldPrice} 金币");       // 80
}

// 批量更新已有 key 的 value：遍历 Keys 时修改值是安全的
foreach (string key in prices.Keys)
{
    prices[key] += 5;
}
Console.WriteLine($"涨价后: [{string.Join(", ", prices.Select(kv => kv.Key + "=" + kv.Value))}]");

// 只读接口暴露给外部
IReadOnlyDictionary<string, int> view = prices;
Console.WriteLine($"只读视图读取剑: {view["剑"]}");               // 135`

const outputModify = `剑: 130, 药水: 35
keys: [剑, 盾, 药水, 戒指]
总价值: 445
删除戒指: True, 剩余 3 条
卖出盾牌，回收 80 金币
涨价后: [剑=135, 药水=40]
只读视图读取剑: 135`

const codeIterate = `using System;
using System.Collections.Generic;
using System.Linq;

Dictionary<string, int> scores = new Dictionary<string, int>
{
    ["Alice"] = 90,
    ["Bob"] = 75,
    ["Cara"] = 88
};

// 1) 标准遍历：KeyValuePair<TKey, TValue>
foreach (KeyValuePair<string, int> kv in scores)
{
    Console.WriteLine($"{kv.Key}: {kv.Value}");
}

// 2) 解构写法（C# 7+）
foreach (var (name, score) in scores)
{
    if (score >= 85)
    {
        Console.WriteLine($"优秀: {name} ({score})");
    }
}

// 3) 只遍历 key 或 value
foreach (string name in scores.Keys)
{
    Console.WriteLine($"考生: {name}");
}

// 4) 需要排序：Dictionary 本身不排序，用 LINQ 生成有序序列
foreach (var kv in scores.OrderByDescending(kv => kv.Value))
{
    Console.WriteLine($"排名: {kv.Key} = {kv.Value}");
}

// 5) 遍历中修改已有 key 的 value 是允许的
foreach (string name in scores.Keys)
{
    scores[name] += 1;
}
Console.WriteLine($"加分后 Alice = {scores["Alice"]}");          // 91

// 6) 遍历中新增 key → InvalidOperationException（注意新增本身已生效）
try
{
    foreach (string name in scores.Keys)
    {
        if (name == "Alice") scores["Dave"] = 60;
    }
}
catch (InvalidOperationException)
{
    Console.WriteLine("遍历中新增 key 抛 InvalidOperationException");
}
Console.WriteLine($"异常后 Dave 已存在: {scores.ContainsKey("Dave")}"); // True

// 7) 遍历中删除 key：.NET Core 3.0+ 允许继续遍历（.NET Framework 会抛异常）
//    推荐先复制 Keys 再删：兼容旧框架，一次删多个也更清晰
foreach (string name in scores.Keys.ToList())
{
    if (name == "Bob") scores.Remove(name);
}
Console.WriteLine($"删除 Bob 后: [{string.Join(", ", scores.Keys)}]");   // Alice, Cara, Dave`

const outputIterate = `Alice: 90
Bob: 75
Cara: 88
优秀: Alice (90)
优秀: Cara (88)
考生: Alice
考生: Bob
考生: Cara
排名: Alice = 90
排名: Cara = 88
排名: Bob = 75
加分后 Alice = 91
遍历中新增 key 抛 InvalidOperationException
异常后 Dave 已存在: True
删除 Bob 后: [Alice, Cara, Dave]`

const codeKeyEq = `using System;
using System.Collections.Generic;

// 1) record：编译器自动按所有字段生成 Equals / GetHashCode
Dictionary<Point, string> tiles = new Dictionary<Point, string>
{
    [new Point(1, 2)] = "草地",
    [new Point(3, 4)] = "宝箱"
};

Point target = new Point(1, 2);    // 新实例，但字段值相同
Console.WriteLine($"找到 tile: {tiles[target]}");                             // 草地
Console.WriteLine($"ContainsKey(3,4): {tiles.ContainsKey(new Point(3, 4))}"); // True

// 2) 普通 class 没重写 Equals/GetHashCode：沿用 object 的引用比较
var a = new EnemyKey("史莱姆", 1);
var b = new EnemyKey("史莱姆", 1);
Console.WriteLine($"class 默认相等: {a.Equals(b)}");                          // False
Console.WriteLine($"同值对象哈希相同: {a.GetHashCode() == b.GetHashCode()}"); // False（通常）

// 3) IEqualityComparer：换一套比较规则（忽略大小写）
Dictionary<string, int> hp = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
{
    ["HP"] = 100,
    ["MP"] = 50
};
Console.WriteLine($"输入 hp 查到: {hp.TryGetValue("hp", out int value)} -> {value}"); // True -> 100

// 4) HashSet 同样依赖 Equals / GetHashCode
HashSet<Point> set = new HashSet<Point> { new Point(1, 2), new Point(1, 2) };
Console.WriteLine($"HashSet 去重后数量: {set.Count}");                        // 1

sealed record Point(int X, int Y);

sealed class EnemyKey
{
    public string Name { get; }
    public int Level { get; }
    public EnemyKey(string name, int level)
    {
        Name = name;
        Level = level;
    }
}`

const outputKeyEq = `找到 tile: 草地
ContainsKey(3,4): True
class 默认相等: False
同值对象哈希相同: False
输入 hp 查到: True -> 100
HashSet 去重后数量: 1`

const codeOverride = `#nullable enable
using System;

// 普通 class 要当 key：必须同时重写 Equals 和 GetHashCode
// 契约：Equals 为 true 的两个对象，GetHashCode 必须相等
public sealed class EnemyKey : IEquatable<EnemyKey>
{
    public string Name { get; }
    public int Level { get; }

    public EnemyKey(string name, int level)
    {
        Name = name;
        Level = level;
    }

    public bool Equals(EnemyKey? other) =>
        other is not null && Name == other.Name && Level == other.Level;

    public override bool Equals(object? obj) => Equals(obj as EnemyKey);

    public override int GetHashCode() => HashCode.Combine(Name, Level);
}

// 之后 new EnemyKey("史莱姆", 1) 与另一个同值实例就能互相命中字典`

const codeHashSet = `using System;
using System.Collections.Generic;
using System.Linq;

// 1) 去重：把 List 丢进 HashSet（重复项自动忽略）
List<string> raw = new List<string> { "火球", "冰箭", "火球", "雷击", "冰箭" };
HashSet<string> unique = new HashSet<string>(raw);
Console.WriteLine($"去重后: [{Dump(unique)}]");
Console.WriteLine($"unique.Count = {unique.Count}");

// 2) Add 返回 bool：是否真的新增了
Console.WriteLine($"再次 Add 火球: {unique.Add("火球")}");    // False
Console.WriteLine($"Add 治疗: {unique.Add("治疗")}");        // True

// 3) 存在性判断平均 O(1)
Console.WriteLine($"Contains 冰箭: {unique.Contains("冰箭")}"); // True

// 4) 集合运算（都原地修改调用方，所以先复制一份）
HashSet<string> skillsA = new HashSet<string> { "火球", "冰箭", "闪现" };
HashSet<string> skillsB = new HashSet<string> { "冰箭", "治疗", "闪现", "护盾" };

var union = new HashSet<string>(skillsA);
union.UnionWith(skillsB);
Console.WriteLine($"并集: [{Dump(union)}]");

var inter = new HashSet<string>(skillsA);
inter.IntersectWith(skillsB);
Console.WriteLine($"交集: [{Dump(inter)}]");

var except = new HashSet<string>(skillsA);
except.ExceptWith(skillsB);
Console.WriteLine($"A 独有: [{Dump(except)}]");

var sym = new HashSet<string>(skillsA);
sym.SymmetricExceptWith(skillsB);
Console.WriteLine($"只在一方: [{Dump(sym)}]");

// 5) 关系判断
HashSet<string> small = new HashSet<string> { "冰箭", "闪现" };
Console.WriteLine($"small 是 A 的子集: {small.IsSubsetOf(skillsA)}"); // True
Console.WriteLine($"A 和 B 有交集: {skillsA.Overlaps(skillsB)}");   // True

// 排序只为输出稳定（HashSet 本身不保证顺序）
static string Dump(IEnumerable<string> items) =>
    string.Join(", ", items.OrderBy(x => x, StringComparer.Ordinal));`

const outputHashSet = `去重后: [冰箭, 火球, 雷击]
unique.Count = 3
再次 Add 火球: False
Add 治疗: True
Contains 冰箭: True
并集: [冰箭, 护盾, 治疗, 火球, 闪现]
交集: [冰箭, 闪现]
A 独有: [火球]
只在一方: [护盾, 治疗, 火球]
small 是 A 的子集: True
A 和 B 有交集: True`

const codeConcurrent = `using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

// Dictionary 不是线程安全的：多线程同时写可能丢数据或破坏内部结构。
// 并发场景：用 lock，或换用 ConcurrentDictionary。

var hits = new ConcurrentDictionary<string, int>();

Task[] workers = new Task[4];
for (int t = 0; t < 4; t++)
{
    workers[t] = Task.Run(() =>
    {
        for (int i = 0; i < 1000; i++)
        {
            // AddOrUpdate 是原子操作：key 存在则更新，不存在则插入
            hits.AddOrUpdate("hit", 1, (key, oldValue) => oldValue + 1);
        }
    });
}
Task.WaitAll(workers);

Console.WriteLine($"并发累加结果: {hits["hit"]}");                 // 4000
bool foundMiss = hits.TryGetValue("miss", out int missValue);
Console.WriteLine($"TryGetValue miss: {foundMiss}");              // False
Console.WriteLine($"TryAdd hit（已存在）: {hits.TryAdd("hit", 1)}"); // False
Console.WriteLine($"字典条目数: {hits.Count}");                   // 1

// 其他常用方法：GetOrAdd("k", _ => new Value()) / TryRemove("k", out _)`

const outputConcurrent = `并发累加结果: 4000
TryGetValue miss: False
TryAdd hit（已存在）: False
字典条目数: 1`

const codePractical = `using System;
using System.Collections.Generic;
using System.Linq;

// ===== 场景 1：统计战斗日志中每个技能的释放次数 =====
string[] battleLog =
{
    "火球", "冰箭", "火球", "雷击", "火球",
    "冰箭", "治疗", "火球", "雷击", "护盾"
};

Dictionary<string, int> skillCounts = new Dictionary<string, int>();
foreach (string skill in battleLog)
{
    skillCounts[skill] = skillCounts.TryGetValue(skill, out int count) ? count + 1 : 1;
}

// 按次数降序（次数相同保持插入顺序）
foreach (var (skill, count) in skillCounts.OrderByDescending(kv => kv.Value))
{
    Console.WriteLine($"{skill}: {count} 次");
}

// ===== 场景 2：按名字查装备 + 白名单校验 =====
Dictionary<string, Weapon> weapons = new Dictionary<string, Weapon>
{
    ["钢剑"] = new Weapon("钢剑", 18, 1.2),
    ["法杖"] = new Weapon("法杖", 24, 1.8),
    ["匕首"] = new Weapon("匕首", 8, 0.4)
};
HashSet<string> allowed = new HashSet<string>(weapons.Keys);   // 直接用 Keys 初始化

string input = "法杖";
if (allowed.Contains(input) && weapons.TryGetValue(input, out Weapon weapon))
{
    Console.WriteLine($"装备 {weapon.Name}: 攻击 {weapon.Damage}, 冷却 {weapon.Cooldown}s");
}

// ===== 场景 3：统计掉落物品（保留数量用 Dictionary） =====
string[] drops = { "金币袋", "铁矿石", "金币袋", "宝石", "铁矿石", "金币袋" };
Dictionary<string, int> loot = new Dictionary<string, int>();
foreach (string item in drops)
{
    loot[item] = loot.GetValueOrDefault(item) + 1;
}
Console.WriteLine($"共掉落 {loot.Values.Sum()} 件，去重后 {loot.Count} 种");
Console.WriteLine($"其中金币袋: {loot["金币袋"]} 个");

sealed record Weapon(string Name, int Damage, double Cooldown);`

const outputPractical = `火球: 4 次
冰箭: 2 次
雷击: 2 次
治疗: 1 次
护盾: 1 次
装备 法杖: 攻击 24, 冷却 1.8s
共掉落 6 件，去重后 3 种
其中金币袋: 3 个`

const badDict1 = `using System;
using System.Collections.Generic;

Dictionary<string, int> stock = new Dictionary<string, int> { ["铁剑"] = 2 };

// ❌ 错误 1：读不存在的 key 抛异常
try
{
    int n = stock["法杖"];
}
catch (KeyNotFoundException)
{
    Console.WriteLine("读不存在的 key: KeyNotFoundException");
}

// ❌ 错误 2：先 ContainsKey 再索引器，哈希查了两次
if (stock.ContainsKey("铁剑"))
{
    Console.WriteLine(stock["铁剑"]);
}

// ✅ 正确：TryGetValue 一次完成
if (stock.TryGetValue("铁剑", out int swordCount))
{
    Console.WriteLine($"铁剑 {swordCount} 把");
}

// ❌ 错误 3：把写入当检查 —— 写索引器会自动新增 key
stock["法杖"] = 0;
Console.WriteLine($"写入后 Count = {stock.Count}（多了法杖=0）"); // 2

// ✅ 只想"不存在才初始化"：用 TryAdd（.NET Core 2.0+）
bool added = stock.TryAdd("火把", 1);
bool addedAgain = stock.TryAdd("火把", 99);
Console.WriteLine($"TryAdd 第一次: {added}, 第二次: {addedAgain}, 火把={stock["火把"]}");`

const badDict2 = `#nullable enable
using System;
using System.Collections.Generic;

// ❌ 错误 1：用可变对象当 key，改字段后哈希变了，查不到也删不掉
var key = new MutableKey { Id = 1 };
var map = new Dictionary<MutableKey, string> { [key] = "宝箱" };
key.Id = 2;                          // 哈希值从 1 变成 2
Console.WriteLine($"改 key 后 ContainsKey: {map.ContainsKey(key)}");   // False
Console.WriteLine($"Remove 原 key: {map.Remove(key)}");               // False

// ❌ 错误 2：依赖 Dictionary 的遍历顺序写业务逻辑
var ordered = new Dictionary<string, int> { ["a"] = 1, ["b"] = 2, ["c"] = 3 };
ordered.Remove("b");
ordered["b"] = 2;                    // 重新插入的 b 可能复用空槽，顺序不保证
// 需要顺序 → List / SortedDictionary，或遍历时 OrderBy

// ❌ 错误 3：普通 class 去重失效（没有重写 Equals / GetHashCode）
var seen = new HashSet<SimpleKey> { new(1), new(1) };
Console.WriteLine($"SimpleKey 去重后数量: {seen.Count}");             // 2，不是 1

sealed class MutableKey
{
    public int Id { get; set; }
    public override int GetHashCode() => Id;
    public override bool Equals(object? obj) => obj is MutableKey other && other.Id == Id;
}

sealed class SimpleKey
{
    public int Id { get; }
    public SimpleKey(int id) { Id = id; }
    // 未重写 Equals / GetHashCode → 引用相等，两个 new(1) 是不同的 key
}`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">组合模式 Composite</h1>
          <p class="text-sm text-slate-500 mt-1">把「部分」和「整体」装进同一棵树：客户端对单个对象和组合对象一视同仁</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-cyan-700 bg-cyan-50 px-3 py-1 rounded-full border border-cyan-200">结构型模式</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题：从「部分-整体」的层次结构说起
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>组合模式（Composite）</strong>是一种结构型设计模式：<strong>把对象组合成树形结构来表示「部分-整体」的层次关系，
          让客户端用一致的方式对待单个对象（叶子）和组合对象（容器）</strong>。
          文件夹里既能放文件也能放子文件夹、菜单里既能放页面也能放子菜单、场景树里节点既能是叶子也能再挂子节点——
          这些「容器里还能套容器」的结构，天生就是组合模式的用武之地。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          它真正解决的是<strong>「客户端被迫区分叶子与容器」</strong>的麻烦。没有组合模式时，你写一次「计算总大小」就要判断
          <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">item instanceof Folder</code>，
          再手写一层循环递归；树上每多一种操作、每多一层嵌套，都要重复这套判断。组合模式把「递归」封装进容器自己的方法里，
          客户端只调用一次 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">root.getSize()</code>，
          剩下的交给多态。
        </p>

        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🌳 部分-整体：同一接口，不同深度" :hiddenToolbar="true" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">✅ 组合模式给你的</p>
            <ul class="text-xs text-cyan-700 leading-relaxed space-y-1">
              <li>▸ 统一接口：客户端不用关心节点的具体类型</li>
              <li>▸ 递归组合：容器里可以再放容器，层次任意深</li>
              <li>▸ 开闭原则：新增一种节点类型不改调用方</li>
            </ul>
          </div>
          <div class="bg-rose-50 border border-rose-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-rose-800 mb-1">❌ 没有它时的典型代码</p>
            <p class="text-xs text-rose-700 leading-relaxed">到处写 <code class="bg-rose-100 px-1 rounded font-mono">if (node.type === 'folder') {...} else {...}</code>；
              每加一种操作就再来一遍类型判断和手写递归，改一处漏一处。</p>
          </div>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Vue / React 的组件树就是最熟悉的组合模式：<code class="bg-purple-100 px-1 rounded text-xs font-mono">App</code> 里可以放页面、页面里可以放布局、布局里还可以放组件，
            最终都能统一调用「渲染」。浏览器的 DOM 更是如此——<code class="bg-purple-100 px-1 rounded text-xs font-mono">div</code> 既可以包含文本节点，也可以包含更多 <code class="bg-purple-100 px-1 rounded text-xs font-mono">div</code>，
            而 <code class="bg-purple-100 px-1 rounded text-xs font-mono">element.textContent</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">remove()</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">cloneNode()</code>
            对叶子和容器一视同仁。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">go/ast</code> 就是组合模式的教科书实现：<code class="bg-teal-100 px-1 rounded text-xs font-mono">ast.BinaryExpr</code>
            是容器，左右各挂一个 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ast.Expr</code>；<code class="bg-teal-100 px-1 rounded text-xs font-mono">ast.Ident</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">ast.BasicLit</code> 是叶子。
            各种 Visitor / Walk 工具统一接收 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ast.Node</code> 接口，不需要先判断它是哪种节点。
            还有 <code class="bg-teal-100 px-1 rounded text-xs font-mono">filepath.WalkDir</code>、组织架构树、菜单权限树，都是同一套「接口 + 递归」思路。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            把公司组织架构想成一棵树：员工是叶子（有自己的工资），部门是容器（没有「自己的工资」，只有下属工资之和）。
            老板问「研发中心这个月人力成本多少？」，只需执行一次 <code class="bg-orange-100 px-1 rounded text-xs font-mono">Cost(研发中心)</code>——
            部门自动把问题继续抛给每个下属（不管是员工还是子部门），不需要老板逐层点名。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：组合模式不是「所有树都该套个模式」</strong><br/>
            如果只是一棵固定深度、只在两三个地方用到的数据结构，直接写普通对象 + 一个递归函数更简单。
            组合模式的价值在于<strong>客户端要反复用统一方式操作多种节点</strong>、且<strong>层次会扩展</strong>时；
            若你为每个操作都写一堆只为「看起来像模式」的类，反而增加阅读成本。先问：调用方是否经常被迫写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (isFolder)</code>？答案是「是」再上。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>一句话记住组合模式：<strong>容器和叶子实现同一个接口；容器的同名方法把调用转给所有子节点。</strong>
            「计算大小」「渲染」「遍历」「查找」这些操作一旦写成递归版本，客户端就再也不用知道树长什么样。</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：Component / Leaf / Composite
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          组合模式只有三个核心角色，外加一个调用方（Client）。关键点是：<strong>Leaf 和 Composite 都实现 Component 接口</strong>，
          而且 <strong>Composite 内部持有的子节点类型也是 Component</strong>——「组合 + 统一接口」由此形成递归结构。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-slate-800 mb-1">🧩 Component（抽象组件）</p>
            <p class="text-xs text-slate-600 leading-relaxed">声明所有节点共有的操作（如 <code class="bg-slate-200 px-1 rounded font-mono">getSize()</code>、<code class="bg-slate-200 px-1 rounded font-mono">render()</code>、<code class="bg-slate-200 px-1 rounded font-mono">find()</code>）。
              透明式中还会声明 <code class="bg-slate-200 px-1 rounded font-mono">add/remove</code>。接口要<strong>尽量小</strong>，只放客户端真正统一调用的方法。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🍃 Leaf（叶子节点）</p>
            <p class="text-xs text-emerald-700 leading-relaxed">没有子节点，操作直接返回自身结果（如文件返回自己的字节数）。
              在透明式里必须对 <code class="bg-emerald-100 px-1 rounded font-mono">add/remove</code> 给出安全处理（抛异常或静默忽略），因为接口要求它实现这些方法。</p>
          </div>
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">🗂️ Composite（容器节点）</p>
            <p class="text-xs text-cyan-700 leading-relaxed">维护一个 <code class="bg-cyan-100 px-1 rounded font-mono">Component[]</code> 子节点集合，提供 <code class="bg-cyan-100 px-1 rounded font-mono">add/remove/getChildren</code>；
              对业务方法（如 <code class="bg-cyan-100 px-1 rounded font-mono">getSize()</code>）的实现是<strong>遍历子节点并递归委托</strong>，再汇总结果。</p>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">👤 Client（客户端）</p>
            <p class="text-xs text-violet-700 leading-relaxed">只依赖 Component 接口操作整棵树。它的代码里不应出现 <code class="bg-violet-100 px-1 rounded font-mono">instanceof Folder</code> / <code class="bg-violet-100 px-1 rounded font-mono">type === 'dir'</code> 这类类型判断，
              新增节点类型时客户端无需改代码。</p>
          </div>
        </div>

        <!-- 静态结构图 -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 mb-4">
          <p class="text-xs font-semibold text-slate-500 mb-3">🧬 类结构示意</p>
          <div class="flex flex-col items-center gap-3">
            <div class="w-full max-w-md bg-white border-2 border-cyan-400 rounded-xl overflow-hidden shadow-sm">
              <div class="bg-cyan-500 text-white text-sm font-semibold px-4 py-2 text-center">interface Component</div>
              <div class="px-4 py-3 text-xs font-mono text-slate-600 space-y-1">
                <div>+ name: string</div>
                <div>+ getSize(): number</div>
                <div>+ render(indent?): string[]</div>
                <div class="text-slate-400">+ add?(c) / remove?(c)   // 透明式可选</div>
              </div>
            </div>
            <div class="text-slate-400 text-xl leading-none">↑ implements ↑</div>
            <div class="flex flex-col sm:flex-row gap-4 w-full max-w-2xl">
              <div class="flex-1 bg-white border-2 border-emerald-400 rounded-xl overflow-hidden shadow-sm">
                <div class="bg-emerald-500 text-white text-sm font-semibold px-4 py-2 text-center">Leaf（File）</div>
                <div class="px-4 py-3 text-xs font-mono text-slate-600 space-y-1">
                  <div>- size: number</div>
                  <div>+ getSize() → size</div>
                  <div>+ render() → 输出自己</div>
                </div>
              </div>
              <div class="flex-1 bg-white border-2 border-cyan-400 rounded-xl overflow-hidden shadow-sm">
                <div class="bg-cyan-600 text-white text-sm font-semibold px-4 py-2 text-center">Composite（Folder）</div>
                <div class="px-4 py-3 text-xs font-mono text-slate-600 space-y-1">
                  <div>- children: Component[]</div>
                  <div>+ getSize() → 子项之和</div>
                  <div>+ render() → 递归子项</div>
                  <div>◇─────&gt; Component</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">透明式 vs 安全式：add/remove 放在哪一层？</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">透明式（Transparent）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">安全式（Safe）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">接口声明</td>
                <td class="px-4 py-2 border border-slate-200">Component 上声明 <code class="bg-slate-100 px-1 rounded text-xs font-mono">add / remove / getChild</code>，Leaf 实现为空抛错或忽略</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">add / remove</code> 只在 Composite 上声明，Component 只管业务方法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">客户端体验</td>
                <td class="px-4 py-2 border border-slate-200">可以直接对任意 Component 调 <code class="bg-slate-100 px-1 rounded text-xs font-mono">add()</code>，代码最统一</td>
                <td class="px-4 py-2 border border-slate-200">需要先做类型守卫 / 向下转型（<code class="bg-slate-100 px-1 rounded text-xs font-mono">'add' in node</code>）或使用独立方法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">错误发现时机</td>
                <td class="px-4 py-2 border border-slate-200 text-amber-700">运行时（对叶子 add 才抛错）</td>
                <td class="px-4 py-2 border border-slate-200 text-emerald-700">编译期（类型系统阻止误用）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">适用场景</td>
                <td class="px-4 py-2 border border-slate-200">树结构在运行期动态构建、调用方主要做「统一操作」</td>
                <td class="px-4 py-2 border border-slate-200">类型安全优先、叶子与容器的职责界限清晰、强类型语言</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="ts" :code="transparentSafeCode" title="透明式 vs 安全式（接口设计差异）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：透明式不是「叶子也必须能加子节点」</strong><br/>
            透明式里 Leaf 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">add()</code> 应当是「拒绝」而不是「什么都没发生」——抛出一个明确错误（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Cannot add child to a file</code>）
            比静默忽略更容易发现调用方的逻辑错误。同时业务接口要尽量少：如果 Component 上塞了 20 个只有某种节点才支持的方法，透明式就变成了「每个叶子都要写 18 个空方法」的负担。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「统一操作」（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">getSize / render / find / walk</code>）放在 Component 接口，
            把「结构修改」（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">add / remove</code>）优先留给 Composite 的工厂或专用方法；
            TypeScript 中用可选方法或类型守卫即可兼顾两种风格，不必为了「纯模式」牺牲类型安全。</p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏开发 / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          判断一个场景是否适合组合模式，只需看三件事：<strong>它有「部分-整体」的树形层次吗？客户端需要统一操作整棵树吗？
          层次结构会增删或扩展吗？</strong>三者都满足时收益最大。下面按四个领域拆开讲，并附上「何时用 / 何时别用 / 常见误用」对照表。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">领域</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型树结构</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">前端</td>
                <td class="px-4 py-2 border border-slate-200">Vue/React 组件树、DOM 树、路由菜单树、文件目录树、评论回复树</td>
                <td class="px-4 py-2 border border-slate-200">递归渲染菜单/树控件、统一做权限过滤、计算可见节点、查找父级路径</td>
                <td class="px-4 py-2 border border-slate-200">扁平列表、仅两层且很少变动的表单数据、每帧全量重算的渲染热路径</td>
                <td class="px-4 py-2 border border-slate-200">过滤时直接改原树导致菜单数据被污染；递归组件没有终止条件；用数组下标当 key</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-teal-700">后端·Go</td>
                <td class="px-4 py-2 border border-slate-200">目录树、组织架构、权限树、菜单树、AST / 表达式树、配置合并树</td>
                <td class="px-4 py-2 border border-slate-200">递归汇总（大小/成本/权限并集）、权限过滤、AST 遍历、统一导出节点</td>
                <td class="px-4 py-2 border border-slate-200">单层扁平表（直接用 SQL 递归 CTE 或内存 map 更快）、需要高频原子更新的共享树</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">type switch</code> 绕开接口递归；递归里传值拷贝导致修改丢失；符号链接造成死循环</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">游戏 Godot+C#</td>
                <td class="px-4 py-2 border border-slate-200">场景节点树（Node/Node2D/Control）、UI 树、技能树、行为树、任务/对话树</td>
                <td class="px-4 py-2 border border-slate-200">技能树总花费计算、批量显隐/暂停/着色、组合式 UI 容器、行为树叶/组合节点</td>
                <td class="px-4 py-2 border border-slate-200">每帧遍历上千节点的场景树（改用分组/信号/缓存）、扁平实体（ECS）战斗系统</td>
                <td class="px-4 py-2 border border-slate-200">遍历子节点时 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code> 或修改场景树；把每帧逻辑写成深递归导致卡顿</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-orange-700">日常工程</td>
                <td class="px-4 py-2 border border-slate-200">文件系统、电商分类、BPMN 流程、JSON Schema、文档大纲、组织架构</td>
                <td class="px-4 py-2 border border-slate-200">任意深度的分类/目录、统一统计与导出、可嵌套的规则或模板</td>
                <td class="px-4 py-2 border border-slate-200">分类层级固定且扁平、数据结构仅为展示一次、增删节点极少</td>
                <td class="px-4 py-2 border border-slate-200">把「树」硬写成固定三层嵌套数组；忘记处理空容器；把唯一 ID 存在容器里却没有唯一性校验</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-purple-50 border border-purple-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-purple-800 mb-1">🔗 前端里的组合模式</p>
            <ul class="text-xs text-purple-700 leading-relaxed space-y-1">
              <li>▸ <strong>递归组件</strong>：Menu 组件里渲染 Menu，天然对应 Composite 递归 render</li>
              <li>▸ <strong>DOM 树</strong>：<code class="bg-purple-100 px-1 rounded font-mono">appendChild</code> / <code class="bg-purple-100 px-1 rounded font-mono">removeChild</code> / <code class="bg-purple-100 px-1 rounded font-mono">querySelectorAll</code> 统一处理元素与文本</li>
              <li>▸ <strong>路由菜单树</strong>：权限过滤 + 展开路径 + 扁平化为 tab 列表</li>
              <li>▸ <strong>树控件</strong>：勾选一个父节点 → 自动勾选/取消所有子节点</li>
            </ul>
          </div>
          <div class="bg-teal-50 border border-teal-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-teal-800 mb-1">⚙️ 后端·Go 里的组合模式</p>
            <ul class="text-xs text-teal-700 leading-relaxed space-y-1">
              <li>▸ <strong>文件/目录统计</strong>：目录大小 = 子项递归之和</li>
              <li>▸ <strong>权限树</strong>：部门节点权限 = 自身权限 ∪ 子节点权限</li>
              <li>▸ <strong>AST</strong>：<code class="bg-teal-100 px-1 rounded font-mono">go/ast</code> 的 Expr/Stmt 接口 + 组合节点</li>
              <li>▸ <strong>组织架构</strong>：成本/人数汇总，员工是叶子、部门是容器</li>
            </ul>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🎮 游戏里的组合模式</p>
            <ul class="text-xs text-emerald-700 leading-relaxed space-y-1">
              <li>▸ <strong>Godot 场景树</strong>：<code class="bg-emerald-100 px-1 rounded font-mono">Node</code> 本身就是组合模式的现成实现</li>
              <li>▸ <strong>UI 树</strong>：Container → Panel → Button/Text，统一显示/隐藏/禁用</li>
              <li>▸ <strong>技能树</strong>：单个技能 = 叶子，技能分支 = 容器，总点数 = 递归求和</li>
              <li>▸ <strong>行为树/任务树</strong>：Sequence/Selector 是容器，Condition/Action 是叶子</li>
            </ul>
          </div>
          <div class="bg-orange-50 border border-orange-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-orange-800 mb-1">🌍 日常工程里的组合模式</p>
            <ul class="text-xs text-orange-700 leading-relaxed space-y-1">
              <li>▸ <strong>文件系统</strong>：文件 + 文件夹，统计大小、搜索、展示树</li>
              <li>▸ <strong>电商分类</strong>：大类 → 子类 → 商品，统一导出/统计</li>
              <li>▸ <strong>流程/规则树</strong>：规则组里再套规则组，统一评估</li>
              <li>▸ <strong>评论回复</strong>：评论下嵌套回复，统一渲染/计数</li>
            </ul>
          </div>
        </div>

        <h3 class="text-base font-semibold text-slate-700 mb-2">容易混淆的模式对比</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心意图</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结构特征</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">与组合模式的边界</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">组合 Composite</td>
                <td class="px-4 py-2 border border-slate-200">统一处理单个对象与对象组合（部分-整体）</td>
                <td class="px-4 py-2 border border-slate-200">树形递归，容器持有子 Component 列表</td>
                <td class="px-4 py-2 border border-slate-200">—（本篇）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-700">享元 Flyweight</td>
                <td class="px-4 py-2 border border-slate-200">共享不可变的内在状态，减少大量对象的<strong>内存</strong></td>
                <td class="px-4 py-2 border border-slate-200">工厂缓存 + 外部状态由客户端传入，<strong>不是树</strong></td>
                <td class="px-4 py-2 border border-slate-200">组合解决「层次统一」，享元解决「数量太多」。二者常叠加：树的叶子节点共享同一种 Flyweight 类型（如文件图标缓存），但目的与结构完全不同</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-purple-700">装饰者 Decorator</td>
                <td class="px-4 py-2 border border-slate-200">在不改原类的情况下动态叠加职责</td>
                <td class="px-4 py-2 border border-slate-200">单链包装（Wrapper 持有 1 个同接口对象），通常不构成树</td>
                <td class="px-4 py-2 border border-slate-200">装饰者强调「一层层包装增强行为」，组合强调「容器聚合多个子节点」。一个 Composite 可以实现多个职责，但结构上是 1 对 N 的树；Decorator 是 1 对 1 的链条。渲染树中的「包装组件」两者形似，但 Composite 会遍历子节点</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">迭代器 Iterator</td>
                <td class="px-4 py-2 border border-slate-200">解耦集合结构与遍历方式</td>
                <td class="px-4 py-2 border border-slate-200">提供 next/hasNext 游标</td>
                <td class="px-4 py-2 border border-slate-200">组合常与迭代器搭配：Composite 暴露 <code class="bg-slate-100 px-1 rounded text-xs font-mono">iterator()</code> 让客户端用统一方式深度优先遍历整棵树，而不必写递归</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>组合模式非常适合和另外两个模式/工具搭配：
            ① 配 <strong>迭代器</strong>（上一篇）：把树的 DFS/BFS 遍历封装成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Iterator&lt;Component&gt;</code>；
            ② 配 <strong>缓存/记忆化</strong>：树很大且子树稳定时，容器可以缓存 <code class="bg-blue-100 px-1 rounded text-xs font-mono">getSize()</code> 结果并在子节点变更时失效；
            ③ 配 <strong>访问者</strong>：把「渲染、导出、校验」等操作从节点类里拆出去，避免 Component 接口无限膨胀。</p>
        </aside>
      </section>

      <!-- 4. 实现代码：TypeScript 文件系统 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实现代码：TypeScript 文件系统完整实现
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面用最经典的「文件 / 文件夹」例子把组合模式写完整：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FileSystemComponent</code> 是统一接口，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FileLeaf</code> 是叶子，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FolderComposite</code> 是容器。
          注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FolderComposite.getSize()</code> 只有一行核心逻辑：
          <strong>对子节点调用同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getSize()</code> 再求和</strong>。
          递归会自然停在叶子上，因为叶子直接返回自己的 size。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="compositeFullCode" title="filesystem.ts（可直接用 tsx / ts-node 运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="compositeOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>统一接口</strong>：客户端只拿到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FileSystemComponent</code>，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">root.getSize()</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">root.render()</code> 时不需要判断节点是文件还是文件夹。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>递归委托</strong>：容器把操作分发给每个子节点；由于子节点也可能是容器，递归会一直延续到叶子。树有几层，递归就自动走几层。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可选的结构方法</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">add?</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">remove?</code> 写成可选，是透明式与安全式的折中——FileLeaf 不实现也不会编译报错。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回新数组</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getChildren()</code> 返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[...this.children]</code>，避免调用方意外修改内部结构；遍历时也不会受到并发增删的影响。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：递归的两个边界——深度与环</strong><br/>
            ① <strong>深度溢出</strong>：畸形数据或用户输入可能造出上百万层嵌套的目录/菜单，递归会触发调用栈溢出。对深度不可信的外部数据（如上传的 JSON 树），
            应设置最大深度或改用显式栈迭代。<br/>
            ② <strong>循环引用</strong>：组合模式默认假设结构是一棵「树」。如果有人把父目录 add 进自己的子目录，就形成了环，<code class="bg-amber-100 px-1 rounded text-xs font-mono">getSize()</code> 会无限递归。
            结构修改入口里应检查「不能把祖先加入自己的后代」，或在遍历时用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">WeakSet</code> 记录 visited。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>如果「计算大小 / 渲染」需要被高频调用，给 Composite 加一个<strong>缓存 + 失效</strong>策略：
            在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">getSize()</code> 里缓存结果，<code class="bg-emerald-100 px-1 rounded text-xs font-mono">add/remove</code> 时把自身及祖先的缓存标记为脏。
            同时把「结构修改」集中到一个工厂/服务类里，保证每处修改都会触发缓存失效，避免父子节点算法与缓存状态不一致。
          </p>
        </aside>
      </section>

      <!-- 5. 前端实战：菜单树 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          前端实战：组件树、DOM 树与菜单树
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          前端几乎每天都在和组合模式打交道，只是平时未必这样称呼它：
          Vue 组件里放组件、React <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">props.children</code> 里放元素、DOM 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parentNode</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">childNodes</code>、
          路由菜单的递归渲染与权限过滤。下面这段代码实现学习网站管理后台常见的<strong>菜单树权限过滤 + 渲染 + 路径查找</strong>，
          它展示了组合模式在前端最实用的三个统一操作：过滤、渲染、查找。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="frontendMenuTreeCode" title="menuTree.ts（完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出示例：</p>
        <div class="mb-4">
          <Code language="bash" :code="frontendMenuOutput" title="📟 Output" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">前端对象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">容器（Composite）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">叶子（Leaf）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">统一操作</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">Vue / React 组件树</td>
                <td class="px-4 py-2 border border-slate-200">布局组件、列表组件、路由出口</td>
                <td class="px-4 py-2 border border-slate-200">按钮、文本、图标、输入框</td>
                <td class="px-4 py-2 border border-slate-200">挂载、卸载、更新、事件冒泡</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">DOM 树</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Element</code>（可含子节点）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Text</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Comment</code></td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">textContent</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">cloneNode</code>、<code class="bg-slate-100 px-1 rounded text-xs font-mono">remove</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">菜单树</td>
                <td class="px-4 py-2 border border-slate-200">带 <code class="bg-slate-100 px-1 rounded text-xs font-mono">children</code> 的目录节点</td>
                <td class="px-4 py-2 border border-slate-200">具体路由页面</td>
                <td class="px-4 py-2 border border-slate-200">权限过滤、递归渲染、路径查找</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：过滤菜单时别直接把原树改坏</strong><br/>
            很多 bug 来自权限过滤函数里直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">node.children = filtered</code>：结果用户切换角色后，原菜单数据已经被裁剪，管理员再也看不到完整菜单。
            组合结构的操作应当<strong>返回新树（structural sharing）</strong>，就像上面代码里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">{ ...node, children: kids }</code>；
            如果菜单来自接口且被多个标签页共享，这一点尤其重要。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            递归组件就是「Component 调自己的 render」：<code class="bg-purple-100 px-1 rounded text-xs font-mono">MenuItem.vue</code> 在模板里渲染 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;MenuItem v-for="child in item.children" /&gt;</code>，
            和 <code class="bg-purple-100 px-1 rounded text-xs font-mono">FolderComposite.render()</code> 调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">child.render()</code> 是同一件事。
            组件树会自己递归到叶子，正是因为组件结构符合组合模式；React 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">createElement(type, props, ...children)</code> 也把「元素可以是子元素数组」写进了 API 设计。
          </p>
        </aside>
      </section>

      <!-- 6. 后端·Go 实战 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          后端·Go：组织架构、权限树与 AST
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在 Go 里，组合模式靠<strong>小接口 + 递归</strong>实现：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Employee</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Department</code> 都实现
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Component</code> 接口，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Department</code> 的子节点切片也是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[]Component</code>。
          客户端调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">root.Cost()</code>，员工节点直接返回薪资，部门节点累加子节点——
          没有类型断言，没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch node.(type)</code>。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goOrgTreeCode" title="orgtree.go（go run orgtree.go）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="goOrgOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>小接口</strong>：Go 的接口只有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Name / Cost / Print</code> 三个方法。接口越小，越容易同时被叶子和容器实现，也越容易为测试写假实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>指针接收者</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Department.Add</code> 需要修改结构体，所以用指针接收者 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*Department</code>；若误用值接收者，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">children = append(...)</code> 写进副本，树永远为空。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>不要用 type switch 破坏统一性</strong>：如果 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Cost()</code> 里写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch n := c.(type)</code>，每新增一种节点就要修改所有汇总函数。组合模式的递归委托正是为了消灭这类分支。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>返回 error 的递归</strong>：生产代码里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Walk</code> 往往需要处理错误（读目录失败、节点字段非法），参考标准库的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">filepath.WalkDir</code> 回调签名，把 error 沿递归向上传递，而不是 panic。</span></li>
        </ul>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="bg-teal-50 border border-teal-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-teal-800 mb-1">⚙️ Go 标准库里的组合模式</p>
            <ul class="text-xs text-teal-700 leading-relaxed space-y-1">
              <li>▸ <code class="bg-teal-100 px-1 rounded font-mono">go/ast</code>：<code class="bg-teal-100 px-1 rounded font-mono">ast.BinaryExpr</code> 是容器，<code class="bg-teal-100 px-1 rounded font-mono">ast.Ident</code> 是叶子，统一实现 <code class="bg-teal-100 px-1 rounded font-mono">ast.Node</code></li>
              <li>▸ <code class="bg-teal-100 px-1 rounded font-mono">encoding/json</code>：<code class="bg-teal-100 px-1 rounded font-mono">Marshal</code> 递归处理对象/数组/基础值</li>
              <li>▸ <code class="bg-teal-100 px-1 rounded font-mono">filepath.WalkDir</code>：目录遍历天然递归</li>
              <li>▸ 权限/菜单服务：树形接口的输出也常先构造一棵 Composite 再统一序列化</li>
            </ul>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">⚠️ Go 实现的两个常见坑</p>
            <ul class="text-xs text-amber-700 leading-relaxed space-y-1">
              <li>▸ <strong>空接口 nil 陷阱</strong>：<code class="bg-amber-100 px-1 rounded font-mono">var c Component = (*Department)(nil)</code> 并不等于 <code class="bg-amber-100 px-1 rounded font-mono">c == nil</code>；树节点判空要判断具体值或避免放入 nil</li>
              <li>▸ <strong>并发修改</strong>：多个 goroutine 同时 <code class="bg-amber-100 px-1 rounded font-mono">Add</code> 子节点会触发 map/slice 竞态；共享树需要读写锁或快照</li>
              <li>▸ <strong>符号链接环</strong>：遍历目录时跟随时可能死循环，<code class="bg-amber-100 px-1 rounded font-mono">WalkDir</code> 默认不跟随 symlink，自己写要维护 visited</li>
            </ul>
          </div>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            组织架构树的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Cost()</code> 像后端的「权限树计算」：部门节点返回子节点权限的并集，员工节点返回自己的权限集合；
            也像「配置合并」：子配置递归覆盖父配置。它们的共同点是<strong>容器不关心子节点是叶子还是容器，只调用同一个接口</strong>。
            区别在于 Go 里通常让接口方法返回 <code class="bg-teal-100 px-1 rounded text-xs font-mono">(T, error)</code>，而且要考虑并发读取时的锁或不可变快照，而不是像示例里那样默认单线程。
          </p>
        </aside>
      </section>

      <!-- 7. 游戏开发：Godot+C# -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          游戏开发：Godot 场景树、UI 树与技能树
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的整个场景系统就是组合模式的现成实现：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 可以有任意多个子 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code>，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren()</code> 遍历子节点，节点路径 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">$UI/HUD/HealthBar</code> 就是树上的寻址。
          UI 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Control</code> 容器 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">VBoxContainer</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PanelContainer</code> 又能套按钮和文本，
          所以「统一设置整个 UI 禁用/变暗」只需递归遍历子节点。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          在玩法数据层面，「技能树 / 行为树 / 任务树」同样适合组合模式。下面给出两个版本：
          先是<strong>纯 TypeScript 的引擎无关技能树</strong>（便于存档、测试与跨引擎复用），
          再是<strong>Godot C# 中直接挂在节点树上的版本</strong>（利用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren()</code> 做递归）。
        </p>

        <div class="mb-4">
          <Code language="ts" :code="gameSkillTreeCode" title="skillTree.ts（纯 TS 数据模型，完整可运行）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">TS 版本的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="gameSkillTreeOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是 Godot 4 C# 版本。技能节点继承 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code>，
          分支 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillGroup</code> 重写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TotalCost()</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Describe()</code>，
          通过 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren()</code> 递归到子节点。实际项目中请按 Godot 规范把每个类拆到同名 .cs 文件。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotSkillTreeCode" title="SkillNode.cs / SkillGroup.cs / SkillTreeDemo.cs（Godot 4 .NET）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>引擎无关的数据层</strong>：既然树结构可以完全用 TS 表达，就把技能树的数值、解锁条件、存档序列化放在纯数据层。Godot 节点只负责显示和交互，测试技能树的总点数/解锁逻辑不需要启动引擎。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>玩家数据与场景树分离</strong>：不要在场景节点的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Export</code> 字段里存运行时状态（如是否解锁），因为场景切换会重建节点。存档写纯数据层，再映射回 UI 树。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>批量操作靠递归</strong>：Godot 里「隐藏整个 HUD」「禁用所有按钮」可以对容器节点递归调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Visible = false</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Disabled = true</code>；但如果只是显示隐藏，Godot 本身就有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Visible</code> 继承，不必手写递归。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：遍历场景树时不要直接增删节点</strong><br/>
            在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">foreach (Node child in GetChildren())</code> 里调用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> 是安全的（延迟到帧末释放），但直接 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RemoveChild()</code> 或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">AddChild()</code> 会改变正在遍历的集合，可能漏节点或崩溃。
            统一先收集到临时数组，或使用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree()</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">CallDeferred</code>。
            另外，场景树递归的代价与节点数成正比，别在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_Process</code> 里对上千节点反复深度遍历——可以用分组（Group）或维护扁平缓存列表。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在 Godot 里把「组合模式」分成两层用：
            ① <strong>场景层</strong>用引擎自带的 Node 树做显示与生命周期（不要重复造轮子）；
            ② <strong>数据层</strong>（技能树、任务树、行为树）写纯 C#/TS 类，节点接口小而清晰，方便存档、单元测试和热重载。
            当行为树需要每帧 Tick 时，只对激活的分支递归，尽量用扁平数组或迭代器避免深层递归的 GC 分配。</p>
        </aside>
      </section>

      <!-- 8. 动画演示一：遍历 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          🎬 动画演示一：getSize() 深度优先遍历
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          点击「执行 getSize()」，从根节点开始按<strong>深度优先（前序）</strong>顺序依次访问每个节点：容器节点亮起后继续向下，
          叶子节点亮起并把大小累加到总数。注意整个过程里<strong>没有出现任何类型判断</strong>——
          根节点和子文件夹调用的是同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getSize()</code>，叶子则直接返回自己的大小。
          连线变粗表示这条父子链路已经被访问。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📏 已访问: {{ compVisited.length }} / {{ compNodes.length }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">💰 累计大小: {{ compTotal }} bytes</span>
          <span class="bg-emerald-50 text-emerald-700 px-2 py-1 rounded-full">🎯 目标: 5600 bytes</span>
          <span class="bg-purple-50 text-purple-700 px-2 py-1 rounded-full font-mono">{{ compStatus }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-4">
          <button @click="runCompTraverse" :disabled="compRunning"
            class="px-4 py-2 rounded-xl bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            ▶ 执行 getSize()
          </button>
          <button @click="compReset"
            class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150">
            🔄 重置
          </button>
        </div>

        <div class="overflow-x-auto bg-linear-to-br from-slate-50 to-cyan-50 rounded-2xl border border-slate-200">
          <div class="relative mx-auto" style="width: 760px; height: 380px;">
            <svg class="absolute inset-0 pointer-events-none" width="760" height="380" viewBox="0 0 760 380">
              <line v-for="edge in compEdges" :key="edge.from + '-' + edge.to"
                :x1="compNodeMap[edge.from].x" :y1="compNodeMap[edge.from].y"
                :x2="compNodeMap[edge.to].x" :y2="compNodeMap[edge.to].y"
                :stroke="compVisited.includes(edge.to) ? '#06b6d4' : '#cbd5e1'"
                :stroke-width="compVisited.includes(edge.to) ? 3 : 2"
                stroke-linecap="round"
                class="transition-all duration-500" />
            </svg>

            <div v-for="node in compNodes" :key="node.id"
              :class="compNodeClass(node)"
              :style="{ left: node.x + 'px', top: node.y + 'px' }">
              <span>{{ node.kind === 'folder' ? '📁' : '📄' }}</span>
              <span>{{ node.name }}</span>
              <span v-if="node.kind === 'file'" class="ml-1 opacity-70">{{ node.size }}B</span>
              <span v-else-if="compActiveId === node.id" class="ml-1 opacity-80">…</span>
              <span v-else-if="compDone" class="ml-1 opacity-70">{{ node.total }}B</span>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3 mt-3 text-xs text-slate-500">
          <span><span class="inline-block w-3 h-3 rounded bg-cyan-500 mr-1 align-middle"></span>当前访问节点</span>
          <span><span class="inline-block w-3 h-3 rounded bg-emerald-100 border border-emerald-400 mr-1 align-middle"></span>已累加的叶子</span>
          <span><span class="inline-block w-3 h-3 rounded bg-cyan-50 border border-cyan-400 mr-1 align-middle"></span>已访问的容器</span>
          <span><span class="inline-block w-8 h-0.5 bg-cyan-500 mr-1 align-middle"></span>已走过的父子链路</span>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mt-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>真实实现里通常用 <strong>后序</strong>（先算完所有子节点再汇总）来计算大小，这里用前序是为了让「访问顺序」更直观。
            两种顺序都只是「对子节点递归调用同一个方法」的不同时机；你可以试着把动画想象成后序：<code class="bg-blue-100 px-1 rounded text-xs font-mono">utils</code> 会先等
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">math.ts</code> 和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">str.ts</code> 算完才显示 700B。
            复杂度都是 O(n)：每个节点恰好被访问一次。</p>
        </aside>
      </section>

      <!-- 9. 动画演示二：动态增删 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          🎬 动画演示二：动态增删子节点与重新计算
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          组合模式最舒服的地方之一，是<strong>修改树结构后不需要改任何调用方代码</strong>：给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">docs</code> 加一个文件、
          给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">assets</code> 加一个子目录，节点会平滑渐入、整棵树自动重新布局；
          再点「执行 getSize()」，一个新的递归遍历会给出更新后的总数。
          删除时节点先渐出，再从树里移除，父容器的大小也随子节点自动变化。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📁 节点数: {{ dynLayout.nodes.length }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">📦 当前递归总大小: {{ dynLiveTotal }} bytes</span>
          <span class="bg-emerald-50 text-emerald-700 px-2 py-1 rounded-full">🧮 本次 getSize(): {{ dynCalcTotal }} bytes</span>
          <span class="bg-purple-50 text-purple-700 px-2 py-1 rounded-full font-mono">{{ dynStatus }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-4">
          <button @click="addDynFile" :disabled="dynRunning || dynLeaving.length > 0"
            class="px-4 py-2 rounded-xl bg-cyan-600 text-white text-sm font-medium hover:bg-cyan-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            📄 给 docs 添加文件
          </button>
          <button @click="addDynFolder" :disabled="dynRunning || dynLeaving.length > 0"
            class="px-4 py-2 rounded-xl bg-teal-600 text-white text-sm font-medium hover:bg-teal-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            📁 给 assets 添加子目录
          </button>
          <button @click="removeLastDyn" :disabled="dynRunning || dynLeaving.length > 0 || dynHistory.length === 0 && !dynHasGuide"
            class="px-4 py-2 rounded-xl bg-rose-500 text-white text-sm font-medium hover:bg-rose-600 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            🗑 删除最后添加的节点
          </button>
          <button @click="runDynCalc" :disabled="dynRunning || dynLeaving.length > 0"
            class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-sm font-medium hover:bg-emerald-700 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            ▶ 执行 getSize()
          </button>
          <button @click="resetDynAll" :disabled="dynRunning || dynLeaving.length > 0"
            class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-medium hover:bg-slate-200 active:scale-95 transition-all duration-150 disabled:opacity-50 disabled:cursor-not-allowed">
            🔄 重置
          </button>
        </div>

        <div class="overflow-x-auto bg-linear-to-br from-slate-50 to-emerald-50 rounded-2xl border border-slate-200">
          <div class="relative mx-auto" style="width: 760px; height: 360px;">
            <svg class="absolute inset-0 pointer-events-none" width="760" height="360" viewBox="0 0 760 360">
              <line v-for="edge in dynLayout.edges" :key="edge.from + '-' + edge.to"
                :x1="dynPosMap[edge.from].x" :y1="dynPosMap[edge.from].y"
                :x2="dynPosMap[edge.to].x" :y2="dynPosMap[edge.to].y"
                :stroke="dynVisited.includes(edge.to) ? '#06b6d4' : '#cbd5e1'"
                :stroke-width="dynVisited.includes(edge.to) ? 3 : 2"
                stroke-linecap="round"
                class="transition-all duration-500" />
            </svg>

            <div v-for="node in dynLayout.nodes" :key="node.id"
              :class="dynNodeClass(node)"
              :style="{ left: node.x + 'px', top: node.y + 'px' }">
              <span>{{ node.kind === 'folder' ? '📁' : '📄' }}</span>
              <span>{{ node.name }}</span>
              <span v-if="node.kind === 'file'" class="ml-1 opacity-70">{{ node.total }}B</span>
              <span v-else-if="dynActiveId === node.id" class="ml-1 opacity-80">…</span>
              <span v-else class="ml-1 opacity-70">{{ node.total }}B</span>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3 mt-3 text-xs text-slate-500">
          <span>初始总大小 = 300 + 500 + 200 + 100 = 1100 bytes</span>
          <span>·</span>
          <span>新文件 400B；新子目录内含 250B 文件</span>
          <span>·</span>
          <span>增删后父容器大小自动跟着变</span>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mt-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：真实项目里「删除节点」要考虑引用与清理</strong><br/>
            动画里删除只是从 <code class="bg-amber-100 px-1 rounded text-xs font-mono">children</code> 数组里移除；工程中还要考虑：
            ① 父节点被缓存/索引时（如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">id → node</code> 的 Map）要同步删除，否则会<strong>内存泄漏</strong>或查到「幽灵节点」；
            ② 删除含子节点的容器时，要递归处理整棵子树；
            ③ 如果子节点被多个父节点共享引用，直接移除会影响另一方——要么保证树是严格所有权结构，要么用引用计数/显式归属。
            动画的「删除最后添加」用延迟 480ms 让 CSS 渐出播完，再真正修改树——这和 Vue <code class="bg-amber-100 px-1 rounded text-xs font-mono">&lt;TransitionGroup&gt;</code> / React 动画库的思路一致。
          </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与反模式
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>在客户端到处写类型判断</strong>：虽然定义了 Component 接口，但调用方仍然 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (node instanceof Folder)</code> 再决定怎么处理。这说明接口没有设计到位——把公共操作上移到 Component，递归委托放进 Composite，才能消灭分支。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>叶子节点的 add/remove 静默什么都不做</strong>：透明式下静默忽略会让调用方误以为添加成功，数据却丢了。要么抛明确错误，要么用安全式让编译器拦住。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把「容器」当成「数据」直接取值</strong>：例如在渲染时访问 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">folder.size</code> 却忘了递归求和，结果文件夹永远是 0。容器的大小必须通过子节点计算，或者明确维护并保证同步。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>递归结构里产生循环引用</strong>：把祖先节点 add 成自己的子节点，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">getSize()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">render()</code> 直接栈溢出。修改树结构时要做「目标不能是自身后代」的检查，遍历外部数据时也要防环。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>对深度不可信的外部数据直接递归</strong>：解析用户上传的 JSON、远程菜单、导入的分类可能嵌套极深；递归深度受调用栈限制，应设置最大深度（如 100 层）或改用显式栈迭代。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>遍历时同时修改子节点集合</strong>：在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">forEach</code> 里删除子节点、或在 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetChildren()</code> 循环里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RemoveChild</code>，容易漏处理或报错。遍历快照，删除用延迟/标记。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>每次访问都重新递归计算大树</strong>：树很大且 getSize / 渲染结果在一帧内被多次调用时，每次都 O(n) 递归会拖垮性能。加缓存并在修改时失效，或把树扁平化预计算。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把所有东西都硬套组合模式</strong>：数据结构只有一层、节点类型永不扩展、客户端从未因此产生重复 if 判断时，引入 Component/Leaf/Composite 三个类只是增加理解成本。模式服务于变化，不是装饰代码。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>树节点缺少唯一标识</strong>：前端用数组下标做递归渲染的 key、后端用名称当主键，一旦增删或重排就会出现状态错乱（勾选状态跑到别的节点、Vue 复用错节点）。每个节点都应有稳定唯一 ID。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：两个隐蔽的性能/正确性陷阱</strong><br/>
            ① <strong>子节点引用被外部修改</strong>：如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">getChildren()</code> 直接暴露内部数组，调用方一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">push</code> 就绕过了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">add()</code> 的校验和缓存失效逻辑。对外返回副本或只读视图。<br/>
            ② <strong>缓存失效只做了一半</strong>：只在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">add</code> 时清理自身缓存，却忘了通知祖先容器，父容器的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">getSize()</code> 会一直返回旧值。若要做缓存，给子节点保留 parent 指针或让修改操作从根节点统一走。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>为组合结构写一套「不变量测试」：① 叶子 getSize 等于自身大小；② 容器 getSize 等于所有子节点之和；
            ③ 任意节点 find(id) 能找到自己；④ 权限过滤后不修改原树；⑤ 增删子节点后父节点大小同步更新。
            这些测试对「文件夹 / 菜单树 / 技能树」都通用，几行断言就能挡住大多数回归。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>组合模式本身不规定「必须用类」。在 TypeScript / Go 这类语言里，用<strong>可辨识联合（discriminated union）</strong>或 Go 的接口 + 递归函数也能表达树；
            组合模式的核心不是类图，而是<strong>对外统一接口 + 对子节点递归委托</strong>。当节点类型和操作种类都很少时，一个带 <code class="bg-blue-100 px-1 rounded text-xs font-mono">kind</code> 字段的 discriminated union 往往更简洁；
            当操作多、需要扩展新节点类型、或希望调用方彻底不关心类型时，类/接口版的组合模式更合适。</p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：组合模式把对象组织成树来表达「部分-整体」，Leaf 和 Composite 实现同一个接口，Composite 把操作递归委托给子节点。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个角色</strong>：Component（统一接口）、Leaf（返回自身结果）、Composite（持有子 Component 列表并递归汇总）、Client（只认接口）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>透明式 vs 安全式</strong>：透明式把 add/remove 放进统一接口（调用统一、但叶子要处理不支持的操作）；安全式只在容器声明结构方法（编译期安全、但调用方需要类型守卫）。TypeScript 常用可选方法折中。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>四个领域</strong>：前端组件树/DOM/菜单树；后端 Go 组织架构/权限树/文件目录/AST；游戏 Godot 场景树/UI 树/技能树/行为树；日常文件系统/分类/回复树。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与别的模式划清界限</strong>：享元解决「对象太多占内存」，装饰者解决「动态叠加职责」，迭代器解决「统一遍历方式」；组合解决「层次结构的统一操作」。组合常与迭代器、享元、访问者搭配，但目的各不相同。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工程底线</strong>：防环、限深、返回子节点副本、遍历时不要直接改集合、节点有稳定唯一 ID；高频读的树加缓存并在修改时失效。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇是<Link :route="'Flyweight'" text="享元模式 Flyweight" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />——
          如果说组合模式关心的是「把树里的节点一视同仁地处理」，那享元模式关心的就是「当节点数量爆炸时，怎么让成千上万个对象共享同一份内部数据」。
          两者在游戏里经常同框出现：场景里成千上万棵树，树节点的层级由组合模式组织，而每种树的贴图与类型数据由享元模式共享。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把组合模式记成你每天都在写的<strong>递归组件</strong>：列表组件渲染列表项，列表项里还能再放列表组件；
            DOM 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">element.append(child)</code> 不在乎 child 是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">div</code> 还是文本节点，操作接口统一。
            当你发现自己在 React/Vue 里写「如果是目录就展开、否则渲染叶子」的分支时，那就是组合模式该出场的地方。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            记住 Go 版组合模式的三件套：<strong>小接口</strong>（<code class="bg-teal-100 px-1 rounded text-xs font-mono">Component</code> 只放公共方法）、<strong>指针接收者</strong>（容器修改自身子切片）、<strong>递归委托</strong>（容器方法里调用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">child.Cost()</code>）。
            它和 <code class="bg-teal-100 px-1 rounded text-xs font-mono">filepath.WalkDir</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">go/ast</code> 的思路完全一致；
            别忘了在真正会失败的地方返回 error，并考虑并发访问时的锁或不可变快照。
          </p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Iterator'" text="← 上一节：迭代器模式" animation="none" size="small"
          class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Flyweight'" text="下一节：享元模式 →" animation="none" size="small"
          class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '实现代码：TS 文件系统' },
  { id: 'sec-5', name: '前端实战：菜单树' },
  { id: 'sec-6', name: '后端·Go：组织架构与 AST' },
  { id: 'sec-7', name: '游戏开发：Godot+C#' },
  { id: 'sec-8', name: '🎬 动画一：DFS 遍历' },
  { id: 'sec-9', name: '🎬 动画二：动态增删' },
  { id: 'sec-10', name: '常见错误' },
  { id: 'sec-11', name: '小结' },
]

/* ------------------------------ 代码常量 ------------------------------ */

const conceptDiagram = `                 [Component]  ← 统一接口：getSize() / render() / find()
                      │
            ┌─────────┴─────────┐
            ▼                   ▼
      Leaf（File）       Composite（Folder）
      getSize() = 自身     getSize() = Σ child.getSize()
      render() = 一行       render() = 自己 + Σ child.render()
                                 │
                                 ├── Leaf（File）
                                 ├── Leaf（File）
                                 └── Composite（SubFolder）── Leaf / Composite ...
客户端：root.getSize()
        ├─ 不区分文件、文件夹、嵌套文件夹
        ├─ 树有多深，递归就走多深
        └─ 新增节点类型时，客户端代码不变`

const transparentSafeCode = `// 透明式：add/remove 写在统一接口里，调用方无需判断类型
interface ComponentT {
  operation(): void;
  add?(c: ComponentT): void;     // 可选：叶子不实现
  remove?(c: ComponentT): void;
}

// 安全式：add/remove 只在 Composite 上，编译器逼你先确认是容器
interface ComponentS {
  operation(): void;
}

interface CompositeS extends ComponentS {
  add(c: ComponentS): void;
  remove(c: ComponentS): void;
}

function safeDemo(node: ComponentS): void {
  // 安全式需要类型守卫，但误用会在编译期暴露
  if ('add' in node) {
    (node as CompositeS).add({ operation() {} });
  }
}

// 透明式的叶子必须明确「拒绝」而不是静默忽略
class FileLeafT implements ComponentT {
  operation(): void {}
  add(): void {
    throw new Error('Cannot add child to a file');
  }
  remove(): void {
    throw new Error('Cannot remove child from a file');
  }
}`

const compositeFullCode = `// 1. 抽象组件：统一叶子与容器的接口
interface FileSystemComponent {
  readonly name: string;
  getSize(): number;
  render(indent?: string): string[];
  add?(child: FileSystemComponent): void;      // 可选：透明式与安全式的折中
  remove?(child: FileSystemComponent): void;
  getChildren?(): FileSystemComponent[];
}

// 2. 叶子：文件，没有子节点
class FileLeaf implements FileSystemComponent {
  constructor(public readonly name: string, private readonly size: number) {}

  getSize(): number {
    return this.size;
  }

  render(indent = ''): string[] {
    return [indent + '[FILE] ' + this.name + ' (' + this.size + ' bytes)'];
  }
}

// 3. 容器：文件夹，持有子组件并递归委托
class FolderComposite implements FileSystemComponent {
  private children: FileSystemComponent[] = [];

  constructor(public readonly name: string) {}

  add(child: FileSystemComponent): void {
    this.children.push(child);
  }

  remove(child: FileSystemComponent): void {
    const i = this.children.indexOf(child);
    if (i >= 0) this.children.splice(i, 1);
  }

  getChildren(): FileSystemComponent[] {
    return [...this.children];
  }

  getSize(): number {
    return this.children.reduce((sum, child) => sum + child.getSize(), 0);
  }

  render(indent = ''): string[] {
    const lines = [indent + '[DIR] ' + this.name + '/'];
    for (const child of this.children) {
      lines.push(...child.render(indent + '  '));
    }
    return lines;
  }
}

// 4. 客户端：完全不需要知道手里是 File 还是 Folder
function buildProject(): FileSystemComponent {
  const root = new FolderComposite('project');

  const src = new FolderComposite('src');
  src.add(new FileLeaf('main.ts', 1200));
  src.add(new FileLeaf('app.ts', 800));

  const utils = new FolderComposite('utils');
  utils.add(new FileLeaf('math.ts', 400));
  utils.add(new FileLeaf('str.ts', 300));
  src.add(utils);

  const assets = new FolderComposite('assets');
  assets.add(new FileLeaf('logo.png', 1500));
  assets.add(new FileLeaf('bg.png', 900));

  root.add(src);
  root.add(assets);
  root.add(new FileLeaf('README.md', 500));
  return root;
}

const project = buildProject();
console.log('total =', project.getSize()); // 5600
project.render().forEach((line) => console.log(line));
// 输出:
// [DIR] project/
//   [DIR] src/
//     [FILE] main.ts (1200 bytes)
//     [FILE] app.ts (800 bytes)
//     [DIR] utils/
//       [FILE] math.ts (400 bytes)
//       [FILE] str.ts (300 bytes)
//   [DIR] assets/
//     [FILE] logo.png (1500 bytes)
//     [FILE] bg.png (900 bytes)
//   [FILE] README.md (500 bytes)`

const compositeOutput = `total = 5600
[DIR] project/
  [DIR] src/
    [FILE] main.ts (1200 bytes)
    [FILE] app.ts (800 bytes)
    [DIR] utils/
      [FILE] math.ts (400 bytes)
      [FILE] str.ts (300 bytes)
  [DIR] assets/
    [FILE] logo.png (1500 bytes)
    [FILE] bg.png (900 bytes)
  [FILE] README.md (500 bytes)`

const frontendMenuTreeCode = `interface MenuNode {
  id: string;
  name: string;
  route?: string;
  permission?: string;
  children?: MenuNode[];
}

const menuTree: MenuNode[] = [
  { id: 'home', name: '首页', route: 'home' },
  {
    id: 'cs',
    name: '计算机基础',
    children: [
      {
        id: 'dp',
        name: '设计模式',
        children: [
          { id: 'composite', name: 'Composite', route: 'Composite', permission: 'cs:dp' },
          { id: 'flyweight', name: 'Flyweight', route: 'Flyweight', permission: 'cs:dp' },
        ],
      },
    ],
  },
  { id: 'game', name: '游戏开发', route: 'game', permission: 'game:view' },
];

// 过滤：保留「自己有权限」或「有可见子节点」的节点，返回新树
function filterTree(nodes: MenuNode[], perms: Set<string>): MenuNode[] {
  const result: MenuNode[] = [];
  for (const node of nodes) {
    const kids = node.children ? filterTree(node.children, perms) : undefined;
    const selfOk = !node.permission || perms.has(node.permission);
    if (selfOk || (kids && kids.length > 0)) {
      result.push({ ...node, children: kids });
    }
  }
  return result;
}

// 统一渲染：容器递归调用自身，叶子只输出一行
function renderMenu(nodes: MenuNode[], depth = 0): string[] {
  const lines: string[] = [];
  for (const node of nodes) {
    const tag = node.children ? '[菜单] ' : '[页面] ';
    lines.push('  '.repeat(depth) + tag + node.name);
    if (node.children) {
      lines.push(...renderMenu(node.children, depth + 1));
    }
  }
  return lines;
}

// 统一计数：叶子算 1，容器算 1 + 子节点总和
function countNodes(nodes: MenuNode[]): number {
  return nodes.reduce(
    (sum, n) => sum + 1 + (n.children ? countNodes(n.children) : 0),
    0
  );
}

// 统一查找：返回从根到目标的路径
function findPath(nodes: MenuNode[], targetId: string, trail: string[] = []): string[] | null {
  for (const node of nodes) {
    const next = [...trail, node.name];
    if (node.id === targetId) return next;
    if (node.children) {
      const hit = findPath(node.children, targetId, next);
      if (hit) return hit;
    }
  }
  return null;
}

const perms = new Set(['cs:dp']);
const visible = filterTree(menuTree, perms);

renderMenu(visible).forEach((line) => console.log(line));
console.log('可见节点数 =', countNodes(visible));             // 可见节点数 = 5
console.log('Flyweight 路径 =', findPath(visible, 'flyweight')?.join(' / '));
// Flyweight 路径 = 计算机基础 / 设计模式 / Flyweight

// 原树没有被修改：管理员视图仍然能看到「游戏开发」
console.log('原树根节点数 =', menuTree.length);                // 原树根节点数 = 3`

const frontendMenuOutput = `[菜单] 首页
[菜单] 计算机基础
  [菜单] 设计模式
    [页面] Composite
    [页面] Flyweight
可见节点数 = 5
Flyweight 路径 = 计算机基础 / 设计模式 / Flyweight
原树根节点数 = 3`

const goOrgTreeCode = `package main

import "fmt"

// Component：部门与员工统一接口
type Component interface {
	Name() string
	Cost() int
	Print(indent string)
}

// 叶子：员工
type Employee struct {
	name   string
	salary int
}

func (e *Employee) Name() string { return e.name }
func (e *Employee) Cost() int    { return e.salary }
func (e *Employee) Print(indent string) {
	fmt.Printf("%s- 员工 %s (%d)\\n", indent, e.name, e.salary)
}

// 容器：部门，持有 []Component
type Department struct {
	name     string
	children []Component
}

func (d *Department) Name() string   { return d.name }
func (d *Department) Add(c Component) { d.children = append(d.children, c) }

func (d *Department) Cost() int {
	total := 0
	for _, c := range d.children {
		total += c.Cost() // 递归委托：员工返回薪资，子部门返回汇总
	}
	return total
}

func (d *Department) Print(indent string) {
	fmt.Printf("%s+ 部门 %s\\n", indent, d.name)
	for _, c := range d.children {
		c.Print(indent + "  ")
	}
}

func main() {
	root := &Department{name: "研发中心"}

	backend := &Department{name: "后端组"}
	backend.Add(&Employee{name: "张三", salary: 20000})
	backend.Add(&Employee{name: "李四", salary: 18000})

	game := &Department{name: "游戏组"}
	game.Add(&Employee{name: "王五", salary: 22000})

	root.Add(backend)
	root.Add(game)
	root.Add(&Employee{name: "CTO", salary: 50000})

	root.Print("")
	fmt.Println("总人力成本 =", root.Cost()) // 输出: 总人力成本 = 110000
}`

const goOrgOutput = `+ 部门 研发中心
  + 部门 后端组
    - 员工 张三 (20000)
    - 员工 李四 (18000)
  + 部门 游戏组
    - 员工 王五 (22000)
  - 员工 CTO (50000)
总人力成本 = 110000`

const gameSkillTreeCode = `// 游戏技能树：让「单个技能」和「技能分支」实现同一套接口
interface SkillComponent {
  readonly id: string;
  readonly name: string;
  totalCost(): number;
  describe(indent?: string): string[];
  find(id: string): SkillComponent | null;
}

class SkillLeaf implements SkillComponent {
  constructor(
    public readonly id: string,
    public readonly name: string,
    private readonly cost: number
  ) {}

  totalCost(): number {
    return this.cost;
  }

  describe(indent = ''): string[] {
    return [indent + '- ' + this.name + ' (' + this.cost + ' 点)'];
  }

  find(id: string): SkillComponent | null {
    return this.id === id ? this : null;
  }
}

class SkillGroup implements SkillComponent {
  private children: SkillComponent[] = [];

  constructor(public readonly id: string, public readonly name: string) {}

  add(skill: SkillComponent): void {
    this.children.push(skill);
  }

  totalCost(): number {
    return this.children.reduce((sum, s) => sum + s.totalCost(), 0);
  }

  describe(indent = ''): string[] {
    const lines = [indent + '[分支] ' + this.name + ' (合计 ' + this.totalCost() + ' 点)'];
    for (const child of this.children) {
      lines.push(...child.describe(indent + '  '));
    }
    return lines;
  }

  find(id: string): SkillComponent | null {
    if (this.id === id) return this;
    for (const child of this.children) {
      const hit = child.find(id);
      if (hit) return hit;
    }
    return null;
  }
}

// 构建技能树
const combat = new SkillGroup('combat', '战斗');
const fire = new SkillGroup('fire', '火焰系');
fire.add(new SkillLeaf('fireball', '火球术', 3));
fire.add(new SkillLeaf('meteor', '陨石', 5));
combat.add(fire);
combat.add(new SkillLeaf('slash', '斩击', 1));

const survival = new SkillGroup('survival', '生存');
survival.add(new SkillLeaf('herb', '采药', 2));

const root = new SkillGroup('root', '技能树');
root.add(combat);
root.add(survival);

root.describe().forEach((line) => console.log(line));
console.log('总花费 =', root.totalCost());               // 总花费 = 11
console.log('找到陨石:', root.find('meteor')?.name);    // 找到陨石: 陨石`

const gameSkillTreeOutput = `[分支] 技能树 (合计 11 点)
  [分支] 战斗 (合计 9 点)
    [分支] 火焰系 (合计 8 点)
      - 火球术 (3 点)
      - 陨石 (5 点)
    - 斩击 (1 点)
  [分支] 生存 (合计 2 点)
    - 采药 (2 点)
总花费 = 11
找到陨石: 陨石`

const godotSkillTreeCode = `using Godot;
using System.Collections.Generic;

// 基类：既可能是单个技能（叶子），也可能是技能分支（容器）
public partial class SkillNode : Node
{
    [Export] public string SkillName { get; set; } = "技能";
    [Export] public int Cost { get; set; } = 1;

    public virtual int TotalCost() => Cost;

    public virtual IEnumerable<string> Describe(string indent = "")
    {
        yield return indent + "- " + SkillName + " (" + Cost + " 点)";
    }

    public void UnlockAll()
    {
        // 统一对待叶子和容器：容器重写 TotalCost，递归自然发生
        GD.Print("解锁阶段: ", SkillName, " 费用=", TotalCost());
        foreach (Node child in GetChildren())
        {
            if (child is SkillNode skill)
            {
                skill.UnlockAll();
            }
        }
    }
}

// 容器：重写 TotalCost / Describe，把调用委托给子节点
public partial class SkillGroup : SkillNode
{
    public override int TotalCost()
    {
        int sum = 0;
        foreach (Node child in GetChildren())
        {
            if (child is SkillNode skill) sum += skill.TotalCost();
        }
        return sum;
    }

    public override IEnumerable<string> Describe(string indent = "")
    {
        yield return indent + "[分支] " + SkillName + " (合计 " + TotalCost() + " 点)";
        foreach (Node child in GetChildren())
        {
            if (child is SkillNode skill)
            {
                foreach (string line in skill.Describe(indent + "  "))
                {
                    yield return line;
                }
            }
        }
    }
}

// 使用：挂在场景根节点上即可
public partial class SkillTreeDemo : Node
{
    public override void _Ready()
    {
        var fire = new SkillGroup { SkillName = "火焰系", Cost = 0 };
        fire.AddChild(new SkillNode { SkillName = "火球术", Cost = 3 });
        fire.AddChild(new SkillNode { SkillName = "陨石", Cost = 5 });

        var combat = new SkillGroup { SkillName = "战斗", Cost = 0 };
        combat.AddChild(fire);
        combat.AddChild(new SkillNode { SkillName = "斩击", Cost = 1 });

        foreach (string line in combat.Describe())
        {
            GD.Print(line);
        }

        GD.Print("战斗分支总费用 = ", combat.TotalCost()); // 9
        combat.UnlockAll();
    }
}`

const summaryCard = `┌──────────────────────── 组合模式 Composite ────────────────────────┐
│ 意图：把对象组合成树形结构表示「部分-整体」，客户端统一操作单个对象与组合对象   │
│                                                                    │
│ 角色：Component（统一接口）                                         │
│       ├─ Leaf（叶子：返回自身结果）                                  │
│       └─ Composite（容器：持有子 Component[]，递归委托并汇总）        │
│                                                                    │
│ 核心操作：root.op() → 容器遍历子节点 → child.op() → … → 叶子返回      │
│ 成本：每次统一操作 O(n)（每个节点访问一次）；高频调用需缓存              │
│                                                                    │
│ 实现选择：透明式（add/remove 在接口上）/ 安全式（只在容器上）           │
│ 常见树：文件系统、菜单树、DOM/组件树、组织架构、权限树、AST、技能树       │
│                                                                    │
│ 陷阱：类型判断回流客户端、循环引用、递归过深、遍历时改集合、缓存失效不完整 │
│ 边界：享元（省内存）/ 装饰者（叠加职责）/ 迭代器（统一遍历）            │
└────────────────────────────────────────────────────────────────────┘`

/* ------------------------------ 动画一：DFS 遍历 ------------------------------ */

interface VizNode {
  id: string
  name: string
  kind: 'folder' | 'file'
  size: number
  total: number
  x: number
  y: number
}

const compNodes: VizNode[] = [
  { id: 'root', name: 'project', kind: 'folder', size: 0, total: 5600, x: 380, y: 36 },
  { id: 'src', name: 'src', kind: 'folder', size: 0, total: 2700, x: 175, y: 128 },
  { id: 'assets', name: 'assets', kind: 'folder', size: 0, total: 2400, x: 485, y: 128 },
  { id: 'readme', name: 'README.md', kind: 'file', size: 500, total: 500, x: 670, y: 128 },
  { id: 'main', name: 'main.ts', kind: 'file', size: 1200, total: 1200, x: 55, y: 226 },
  { id: 'app', name: 'app.ts', kind: 'file', size: 800, total: 800, x: 165, y: 226 },
  { id: 'utils', name: 'utils', kind: 'folder', size: 0, total: 700, x: 292, y: 226 },
  { id: 'logo', name: 'logo.png', kind: 'file', size: 1500, total: 1500, x: 470, y: 226 },
  { id: 'bg', name: 'bg.png', kind: 'file', size: 900, total: 900, x: 594, y: 226 },
  { id: 'math', name: 'math.ts', kind: 'file', size: 400, total: 400, x: 220, y: 324 },
  { id: 'str', name: 'str.ts', kind: 'file', size: 300, total: 300, x: 350, y: 324 },
]

const compEdges = [
  { from: 'root', to: 'src' },
  { from: 'root', to: 'assets' },
  { from: 'root', to: 'readme' },
  { from: 'src', to: 'main' },
  { from: 'src', to: 'app' },
  { from: 'src', to: 'utils' },
  { from: 'utils', to: 'math' },
  { from: 'utils', to: 'str' },
  { from: 'assets', to: 'logo' },
  { from: 'assets', to: 'bg' },
]

const compDfsOrder = [
  'root', 'src', 'main', 'app', 'utils', 'math', 'str',
  'assets', 'logo', 'bg', 'readme',
]

const compNodeMap = computed(() => {
  const map: Record<string, VizNode> = {}
  for (const n of compNodes) map[n.id] = n
  return map
})

const compActiveId = ref('')
const compVisited = ref<string[]>([])
const compTotal = ref(0)
const compRunning = ref(false)
const compDone = ref(false)
let compTimer: number | null = null

const compStatus = computed(() => {
  if (compRunning.value) return 'DFS 遍历中…'
  if (compDone.value) return '✅ 完成：总大小 ' + compTotal.value + ' bytes'
  if (compVisited.value.length > 0) return '⏸ 已停止，可重置后重跑'
  return '⏳ 待执行'
})

function stopCompTimer() {
  if (compTimer !== null) {
    clearTimeout(compTimer)
    compTimer = null
  }
}

function compReset() {
  stopCompTimer()
  compRunning.value = false
  compDone.value = false
  compActiveId.value = ''
  compVisited.value = []
  compTotal.value = 0
}

function runCompTraverse() {
  compReset()
  compRunning.value = true
  const order = compDfsOrder
  let i = 0

  const step = () => {
    if (i >= order.length) {
      compRunning.value = false
      compDone.value = true
      compActiveId.value = ''
      compTimer = null
      return
    }
    const id = order[i]
    const node = compNodeMap.value[id]
    compActiveId.value = id
    compVisited.value = [...compVisited.value, id]
    if (node.kind === 'file') {
      compTotal.value += node.size
    }
    i++
    compTimer = window.setTimeout(step, 380)
  }

  step()
}

function compNodeClass(n: VizNode) {
  const base = 'absolute -translate-x-1/2 -translate-y-1/2 px-3 py-1.5 rounded-xl border-2 text-xs font-medium whitespace-nowrap transition-all duration-500 select-none cursor-default '
  if (compActiveId.value === n.id) {
    return base + 'bg-cyan-500 border-cyan-600 text-white scale-110 shadow-lg shadow-cyan-200 z-20'
  }
  if (compVisited.value.includes(n.id) && n.kind === 'file') {
    return base + 'bg-emerald-100 border-emerald-400 text-emerald-800'
  }
  if (compVisited.value.includes(n.id)) {
    return base + 'bg-cyan-50 border-cyan-400 text-cyan-700'
  }
  return base + 'bg-white border-slate-200 text-slate-500'
}

/* ------------------------------ 动画二：动态增删 ------------------------------ */

interface DynNode {
  id: string
  name: string
  kind: 'folder' | 'file'
  size: number
  children: DynNode[]
}

interface LaidNode {
  id: string
  name: string
  kind: 'folder' | 'file'
  x: number
  y: number
  total: number
}

function makeInitialDynTree(): DynNode {
  return {
    id: 'root',
    name: 'project',
    kind: 'folder',
    size: 0,
    children: [
      {
        id: 'docs',
        name: 'docs',
        kind: 'folder',
        size: 0,
        children: [
          { id: 'readme', name: 'readme.md', kind: 'file', size: 300, children: [] },
          { id: 'guide', name: 'guide.md', kind: 'file', size: 500, children: [] },
        ],
      },
      {
        id: 'assets',
        name: 'assets',
        kind: 'folder',
        size: 0,
        children: [
          { id: 'icon', name: 'icon.png', kind: 'file', size: 200, children: [] },
        ],
      },
      { id: 'config', name: 'config.json', kind: 'file', size: 100, children: [] },
    ],
  }
}

const dynTree = ref<DynNode>(makeInitialDynTree())
let dynSeq = 1
const dynHistory = ref<string[]>([])
const dynEntering = ref<string[]>([])
const dynLeaving = ref<string[]>([])
const dynTimers: number[] = []

function countLeaves(n: DynNode): number {
  if (n.kind === 'file') return 1
  const sum = n.children.reduce((s, c) => s + countLeaves(c), 0)
  return Math.max(1, sum)
}

function subtreeSize(n: DynNode): number {
  if (n.kind === 'file') return n.size
  return n.children.reduce((s, c) => s + subtreeSize(c), 0)
}

function findDynNode(root: DynNode, id: string): DynNode | null {
  if (root.id === id) return root
  for (const c of root.children) {
    const hit = findDynNode(c, id)
    if (hit) return hit
  }
  return null
}

function removeDynById(root: DynNode, id: string): boolean {
  const idx = root.children.findIndex((c) => c.id === id)
  if (idx >= 0) {
    root.children.splice(idx, 1)
    return true
  }
  return root.children.some((c) => removeDynById(c, id))
}

function collectDynIds(node: DynNode | null): string[] {
  if (!node) return []
  const ids = [node.id]
  for (const c of node.children) ids.push(...collectDynIds(c))
  return ids
}

function collectPreorder(node: DynNode, out: DynNode[] = []): DynNode[] {
  out.push(node)
  for (const c of node.children) collectPreorder(c, out)
  return out
}

const dynLayout = computed(() => {
  const leafCount = Math.max(1, countLeaves(dynTree.value))
  const usable = 650
  const left0 = 55
  let leafIdx = 0
  const nodes: LaidNode[] = []
  const edges: { from: string; to: string }[] = []

  const place = (n: DynNode, depth: number, parentId: string | null): { id: string; x: number; total: number } => {
    const y = 34 + depth * 92
    if (n.kind === 'file') {
      const x = left0 + (leafIdx + 0.5) * (usable / leafCount)
      leafIdx++
      nodes.push({ id: n.id, name: n.name, kind: n.kind, x, y, total: n.size })
      if (parentId) edges.push({ from: parentId, to: n.id })
      return { id: n.id, x, total: n.size }
    }
    const kids = n.children.map((c) => place(c, depth + 1, n.id))
    const x = kids.length ? kids.reduce((s, k) => s + k.x, 0) / kids.length : 380
    const total = kids.reduce((s, k) => s + k.total, 0)
    nodes.push({ id: n.id, name: n.name, kind: n.kind, x, y, total })
    if (parentId) edges.push({ from: parentId, to: n.id })
    return { id: n.id, x, total }
  }

  place(dynTree.value, 0, null)
  return { nodes, edges }
})

const dynPosMap = computed(() => {
  const map: Record<string, LaidNode> = {}
  for (const n of dynLayout.value.nodes) map[n.id] = n
  return map
})

const dynOrder = computed(() => collectPreorder(dynTree.value).map((n) => ({ id: n.id, kind: n.kind, size: n.size })))
const dynLiveTotal = computed(() => subtreeSize(dynTree.value))
const dynHasGuide = computed(() => findDynNode(dynTree.value, 'guide') !== null)

const dynActiveId = ref('')
const dynVisited = ref<string[]>([])
const dynCalcTotal = ref(0)
const dynRunning = ref(false)
const dynDone = ref(false)
let dynCalcTimer: number | null = null

const dynStatus = computed(() => {
  if (dynRunning.value) return 'getSize() 递归遍历中…'
  if (dynDone.value) return '✅ 本次 getSize() = ' + dynCalcTotal.value + ' bytes'
  if (dynLeaving.value.length > 0) return '⏳ 节点正在渐出…'
  if (dynEntering.value.length > 0) return '✨ 新节点渐入…'
  return '可增删节点后重新计算'
})

function trackDynTimer(t: number) {
  dynTimers.push(t)
}

function markDynEntering(ids: string[]) {
  dynEntering.value = [...dynEntering.value, ...ids]
  const t = window.setTimeout(() => {
    dynEntering.value = dynEntering.value.filter((x) => !ids.includes(x))
  }, 30)
  trackDynTimer(t)
}

function addDynFile() {
  const docs = findDynNode(dynTree.value, 'docs')
  if (!docs) return
  const n = dynSeq++
  const id = 'note' + n
  docs.children.push({ id, name: 'note' + n + '.md', kind: 'file', size: 400, children: [] })
  markDynEntering([id])
  dynHistory.value.push(id)
}

function addDynFolder() {
  const assets = findDynNode(dynTree.value, 'assets')
  if (!assets) return
  const n = dynSeq++
  const folderId = 'sub' + n
  const fileId = 'pic' + n
  assets.children.push({
    id: folderId,
    name: 'sub' + n,
    kind: 'folder',
    size: 0,
    children: [{ id: fileId, name: 'pic' + n + '.png', kind: 'file', size: 250, children: [] }],
  })
  markDynEntering([folderId, fileId])
  dynHistory.value.push(folderId)
}

function removeDynNode(targetId: string) {
  const target = findDynNode(dynTree.value, targetId)
  if (!target) return
  const ids = collectDynIds(target)
  dynLeaving.value = [...dynLeaving.value, ...ids]
  const t = window.setTimeout(() => {
    removeDynById(dynTree.value, targetId)
    dynLeaving.value = dynLeaving.value.filter((x) => !ids.includes(x))
  }, 480)
  trackDynTimer(t)
}

function removeLastDyn() {
  if (dynRunning.value || dynLeaving.value.length > 0) return
  if (dynHistory.value.length > 0) {
    const id = dynHistory.value.pop()!
    removeDynNode(id)
    return
  }
  if (dynHasGuide.value) {
    removeDynNode('guide')
  }
}

function stopDynCalcTimer() {
  if (dynCalcTimer !== null) {
    clearTimeout(dynCalcTimer)
    dynCalcTimer = null
  }
  for (const t of dynTimers.splice(0)) clearTimeout(t)
}

function resetDynAll() {
  stopDynCalcTimer()
  dynTree.value = makeInitialDynTree()
  dynSeq = 1
  dynHistory.value = []
  dynEntering.value = []
  dynLeaving.value = []
  dynActiveId.value = ''
  dynVisited.value = []
  dynCalcTotal.value = 0
  dynRunning.value = false
  dynDone.value = false
}

function runDynCalc() {
  if (dynRunning.value || dynLeaving.value.length > 0) return
  stopDynCalcTimer()
  dynActiveId.value = ''
  dynVisited.value = []
  dynCalcTotal.value = 0
  dynDone.value = false
  dynRunning.value = true
  const order = dynOrder.value
  let i = 0

  const step = () => {
    if (i >= order.length) {
      dynRunning.value = false
      dynDone.value = true
      dynActiveId.value = ''
      dynCalcTimer = null
      return
    }
    const item = order[i]
    dynActiveId.value = item.id
    dynVisited.value = [...dynVisited.value, item.id]
    if (item.kind === 'file') {
      dynCalcTotal.value += item.size
    }
    i++
    dynCalcTimer = window.setTimeout(step, 340)
  }

  step()
}

function dynNodeClass(n: LaidNode) {
  const base = 'absolute -translate-x-1/2 -translate-y-1/2 px-3 py-1.5 rounded-xl border-2 text-xs font-medium whitespace-nowrap transition-all duration-500 select-none cursor-default '
  if (dynLeaving.value.includes(n.id)) {
    return base + 'opacity-0 scale-50 border-slate-200 bg-white text-slate-400'
  }
  if (dynEntering.value.includes(n.id)) {
    return base + 'opacity-0 scale-50 border-cyan-300 bg-cyan-50 text-cyan-700'
  }
  if (dynActiveId.value === n.id) {
    return base + 'bg-cyan-500 border-cyan-600 text-white scale-110 shadow-lg shadow-cyan-200 z-20'
  }
  if (dynVisited.value.includes(n.id) && n.kind === 'file') {
    return base + 'bg-emerald-100 border-emerald-400 text-emerald-800'
  }
  if (dynVisited.value.includes(n.id)) {
    return base + 'bg-cyan-50 border-cyan-400 text-cyan-700'
  }
  return n.kind === 'folder'
    ? base + 'bg-cyan-50 border-cyan-300 text-cyan-800'
    : base + 'bg-white border-slate-200 text-slate-600'
}

onUnmounted(() => {
  stopCompTimer()
  stopDynCalcTimer()
  if (dynCalcTimer !== null) {
    clearTimeout(dynCalcTimer)
    dynCalcTimer = null
  }
})
</script>

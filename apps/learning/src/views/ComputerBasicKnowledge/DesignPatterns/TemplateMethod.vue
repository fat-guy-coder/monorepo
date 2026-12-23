<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">模板方法模式 Template Method</h1>
          <p class="text-sm text-slate-500 mt-1">父类定义算法骨架，子类填充可变步骤——好莱坞原则「别找我们，我们找你」</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">行为型模式</span>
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
          概念与解决的问题
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>模板方法模式</strong>在一个抽象父类中定义算法的<strong>骨架（固定顺序）</strong>，
          把其中若干会变化的步骤声明为<strong>抽象方法</strong>延迟到子类实现；
          同时可以提供一个默认返回的<strong>钩子方法（hook）</strong>，让子类按需覆盖。
          子类能在<strong>不改变算法整体结构</strong>的前提下，重新定义某些特定步骤。
        </p>

        <div class="mb-4">
          <Code language="text" :code="structureDiagram" title="🧭 模板方法结构草图" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">它解决<strong>「同一件事，流程相同、细节不同」</strong>的四类痛点：</p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重复代码</strong>：每个子类都写一遍「初始化 → 打开 → 处理 → 清理」，改一个公共步骤要改 N 处。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>顺序易错</strong>：有人忘了关闭资源、有人没初始化就处理数据，流程约束靠口口相传。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>缺少扩展点</strong>：框架想提供标准生命周期，又不允许使用者改乱主流程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>控制反转</strong>：父类掌握「何时调用子类」，子类只负责「被调用时做什么」。</span></li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Vue 组件的生命周期 <code class="bg-purple-100 px-1 rounded text-xs font-mono">created → mounted → updated → unmounted</code>
            就是一套模板方法：Vue 框架（父类）锁定了调用时机和顺序，你只需要在
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted()</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">onUnmounted()</code>
            这些「钩子插槽」里写自己的逻辑。你从来没在组件里手动调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">mounted()</code>——是框架在调用你。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">net/http</code> 中间件链是典型的「骨架固定、业务可插」：
            请求进来先过日志/鉴权（固定前后置），再到你的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.HandlerFunc</code>（可变步骤），
            最后由统一封装写响应。Go 没有类继承，所以用<strong>高阶函数 / 接口回调</strong>实现同样的控制反转——
            本质上还是父流程调用你的函数。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            去医院做体检：挂号 → 登记 → <strong>抽血/拍片等检查（具体项目因人而异）</strong> → 领取报告 → 复诊。
            医院（父类）规定了体检流程的顺序，你（子类）决定具体做哪些检查项目；
            如果医生开了「是否需要空腹」这类可选项（钩子），你按情况配合即可，但流程不会乱。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>记住<strong>好莱坞原则（Hollywood Principle）</strong>——
            「Don't call us, we'll call you.」别来调用框架，框架会在合适的时机调用你。
            模板方法、观察者、依赖注入都体现了这个原则：<strong>高层模块控制流程，低层模块提供细节</strong>。</p>
        </aside>
      </section>

      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色：谁定骨架，谁填细节
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          模板方法模式只有两个主要角色：<strong>抽象父类</strong>和<strong>具体子类</strong>。
          父类内部再把方法分成三类：固定步骤、抽象步骤、钩子方法。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色 / 方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">能否被重写</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">AbstractClass（抽象父类）</td>
                <td class="px-4 py-2 border border-slate-200">定义算法骨架与公共步骤</td>
                <td class="px-4 py-2 border border-slate-200">—</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">DataProcessor</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">模板方法 templateMethod()</td>
                <td class="px-4 py-2 border border-slate-200">按固定顺序调用各步骤，对外暴露唯一入口</td>
                <td class="px-4 py-2 border border-slate-200 text-red-600 font-semibold">❌ 不可重写（final / 非虚）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">process()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">固定步骤（Concrete Operation）</td>
                <td class="px-4 py-2 border border-slate-200">所有子类共用的逻辑，一步到位</td>
                <td class="px-4 py-2 border border-slate-200 text-slate-500">通常不重写</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">initialize()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">抽象步骤（Abstract Operation）</td>
                <td class="px-4 py-2 border border-slate-200">算法中的可变点，子类必须实现</td>
                <td class="px-4 py-2 border border-slate-200 text-violet-600 font-semibold">✅ 必须实现</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">parse()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">钩子方法（Hook）</td>
                <td class="px-4 py-2 border border-slate-200">提供默认行为，子类按需覆盖以影响流程</td>
                <td class="px-4 py-2 border border-slate-200 text-amber-600 font-semibold">🪝 可选覆盖</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">needSummary()</code></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">ConcreteClass（具体子类）</td>
                <td class="px-4 py-2 border border-slate-200">实现抽象步骤，按需覆盖钩子</td>
                <td class="px-4 py-2 border border-slate-200">—</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">HTMLParser</code></td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">一次调用的执行流程</h3>
        <ol class="space-y-2 mb-4 text-sm">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><div class="text-slate-600">客户端只调用父类的模板方法 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">processor.process("data.html")</code>，不直接碰内部步骤。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><div class="text-slate-600">先执行<strong>固定步骤</strong>（初始化、打开资源），顺序写死在父类里。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><div class="text-slate-600">调用<strong>抽象步骤</strong>时动态分派到具体子类的实现（HTML 或 JSON）。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><div class="text-slate-600">调用<strong>钩子方法</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">needSummary()</code>，返回 <code>true</code> 才执行可选摘要步骤。</div></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span><div class="text-slate-600">最后执行<strong>固定收尾</strong>（清理、关闭资源），无论前面怎么变，资源一定被释放。</div></li>
        </ol>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：模板方法必须是「不可重写」的</strong><br/>
            如果子类能覆盖 <code class="bg-amber-100 px-1 rounded text-xs font-mono">process()</code>，它就可能跳过清理步骤或打乱顺序，
            「骨架」的约束就失效了。Java 用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">final</code>，C# 用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">sealed</code> 或非 <code class="bg-amber-100 px-1 rounded text-xs font-mono">virtual</code>，
            TypeScript 只能靠约定（模板方法不写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">protected</code> 之外的可覆盖声明 + 文档说明）。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「可能变化」的步骤设成抽象方法或钩子，
            「绝不该变化」的步骤（资源获取/释放、日志、错误处理）放在父类固定实现。
            抽象方法越少，子类越好写；能用带默认实现的钩子，就不要用强制实现的抽象方法。</p>
        </aside>
      </section>

      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏 / 日常工程
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          模板方法最强烈的信号是：<strong>「多个流程高度相似，只有中间一两步不同，而且步骤顺序有讲究」</strong>。
          下面按四个领域拆开看具体长什么样、该不该用、容易踩什么坑。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-5">
          <div class="bg-purple-50 border border-purple-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-purple-800 mb-1">🖥️ 前端：生命周期与请求封装</p>
            <p class="text-xs text-purple-700 leading-relaxed">Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted</code> / React 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useEffect</code> 清理函数本身就是模板方法：挂载/卸载顺序由框架保证。业务里常见「请求封装基类」：统一拼 URL、加 token、处理错误，子类只写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">transformResponse</code>；构建脚本也是固定流水线，Web 和 App 只换中间步骤。</p>
          </div>
          <div class="bg-teal-50 border border-teal-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-teal-800 mb-1">⚙️ 后端·Go：Handler 骨架与测试模板</p>
            <p class="text-xs text-teal-700 leading-relaxed">Go 没有继承，但用<strong>高阶函数 / 中间件 / 泛型骨架</strong>实现同样效果：统一响应格式、耗时统计、recover panic、鉴权，业务逻辑作为回调传入。测试里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">setup() → 子测试 → teardown()</code>、事务模板 <code class="bg-teal-100 px-1 rounded text-xs font-mono">withTx(func(tx) error)</code> 都是同一思想。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">🎮 游戏 Godot+C#：回合 / 关卡模板</p>
            <p class="text-xs text-emerald-700 leading-relaxed">回合制战斗：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">OnTurnStart → 检查能否行动 → 执行行动 → 结算效果 → 检查胜负</code>，攻击、治疗、逃跑回合只覆盖行动与部分钩子。关卡生命周期同理：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">Enter → SpawnEntities → StartLogic → Cleanup</code>，资源清理永远由基类兜底，避免切场景泄漏节点。</p>
          </div>
          <div class="bg-orange-50 border border-orange-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-orange-800 mb-1">🧰 日常工程：构建与数据处理管线</p>
            <p class="text-xs text-orange-700 leading-relaxed">CI/CD 流水线、ETL 数据导入、报表导出、文档生成、数据迁移脚本，都是「读入 → 校验 → 转换 → 输出 → 清理」的固定套路。只要多个脚本/任务共享同一套前后置逻辑，抽出基类模板就能消灭复制粘贴，还顺带保证「无论成功失败，临时文件都会被清理」。</p>
          </div>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">何时用 / 何时别用 / 常见误用</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">🚫 何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">⚠️ 常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">前端</td>
                <td class="px-4 py-2 border border-slate-200">多个请求/页面/脚本共享相同前后置流程，仅中间转换不同</td>
                <td class="px-4 py-2 border border-slate-200">只有一个实现，或整个算法都要运行时切换 → 用策略/组合</td>
                <td class="px-4 py-2 border border-slate-200">把每个小步骤都做成抽象方法，子类被迫写一堆空函数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">后端·Go</td>
                <td class="px-4 py-2 border border-slate-200">统一响应/鉴权/事务/耗时统计的骨架，业务作为回调或接口实现</td>
                <td class="px-4 py-2 border border-slate-200">用庞大接口+嵌入结构体硬套继承，导致调用链难跟踪</td>
                <td class="px-4 py-2 border border-slate-200">在中间件里偷偷修改 request 状态，后续回调依赖隐式顺序</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">游戏 Godot+C#</td>
                <td class="px-4 py-2 border border-slate-200">回合流程、关卡生命周期、UI 弹窗打开/关闭流程统一</td>
                <td class="px-4 py-2 border border-slate-200">每个角色行为差异极大（技能系统），用策略/状态/数据驱动更合适</td>
                <td class="px-4 py-2 border border-slate-200">子类在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 里重复初始化父子节点，忘了调用 base</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">日常工程</td>
                <td class="px-4 py-2 border border-slate-200">CI 流水线、导入导出、迁移脚本共享前后置步骤</td>
                <td class="px-4 py-2 border border-slate-200">步骤顺序经常动态变化 → 用可编排的 pipeline/策略组合</td>
                <td class="px-4 py-2 border border-slate-200">钩子方法命名含糊，覆盖后产生意想不到的副作用</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">与策略模式、工厂方法的区别</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模板方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">策略模式 Strategy</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂方法 Factory Method</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">变化的是什么</td>
                <td class="px-4 py-2 border border-slate-200">算法中的某几个<strong>步骤</strong></td>
                <td class="px-4 py-2 border border-slate-200"><strong>整个算法</strong>可替换</td>
                <td class="px-4 py-2 border border-slate-200">创建哪种<strong>产品对象</strong></td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">复用手段</td>
                <td class="px-4 py-2 border border-slate-200">继承：父类写骨架，子类填步骤</td>
                <td class="px-4 py-2 border border-slate-200">组合：客户端注入策略对象</td>
                <td class="px-4 py-2 border border-slate-200">继承：子类决定实例化哪个产品</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">控制方向</td>
                <td class="px-4 py-2 border border-slate-200">父类调用子类（控制反转）</td>
                <td class="px-4 py-2 border border-slate-200">客户端选择并调用策略</td>
                <td class="px-4 py-2 border border-slate-200">父类调用创建方法（常在模板方法里用）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">运行时可换吗</td>
                <td class="px-4 py-2 border border-slate-200">通常不行（对象创建后类型固定）</td>
                <td class="px-4 py-2 border border-slate-200">可以，运行时随时替换</td>
                <td class="px-4 py-2 border border-slate-200">随对象/产品族变化</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">典型信号</td>
                <td class="px-4 py-2 border border-slate-200">「流程一样，个别步骤不同，且顺序固定」</td>
                <td class="px-4 py-2 border border-slate-200">「同一问题有几种完全不同的算法，可配置切换」</td>
                <td class="px-4 py-2 border border-slate-200">「创建过程相似，但具体类型由子类决定」</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把「流程编排」也做成继承</strong><br/>
            如果步骤的<strong>顺序</strong>本身需要根据配置动态变化，模板方法就不合适了——继承在编译期就固定了调用顺序。
            这种情况应该用「步骤对象数组 / pipeline 配置 + 组合」或者策略模式。
            模板方法的最佳舞台是：<strong>骨架稳定、只有少数插槽可变</strong>。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>模板方法和工厂方法经常<strong>搭配使用</strong>：
            在模板方法的某个步骤里调用一个抽象工厂方法 <code class="bg-blue-100 px-1 rounded text-xs font-mono">createParser()</code>，
            子类既决定「算法部分步骤」，也决定「用哪个产品」。
            此时称之为「工厂方法」是模板方法的一种特化。</p>
        </aside>
      </section>

      <!-- 4. 动画演示一 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          动画演示一：步骤流水线（切换子类，骨架不变）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          点击「播放」或「单步」，观察高亮依次流过 1→5 步。固定步骤由父类实现（灰色 🔒），
          第 3、4 步标注为「子类实现」（紫色 🎨）。切换 HTML / JSON 解析器后，
          可变步骤的内容和日志输出改变，但<strong>调用顺序始终由父类锁定</strong>。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-4">
          <button @click="switchParser('html')" :class="parserType === 'html' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">HTML 解析器</button>
          <button @click="switchParser('json')" :class="parserType === 'json' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">JSON 解析器</button>
          <span class="bg-violet-50 text-violet-700 px-2 py-1 rounded-full text-xs font-mono">子类: {{ parserType === 'html' ? 'HTMLParser' : 'JSONParser' }}</span>
          <span :class="pipePlaying ? 'bg-emerald-50 text-emerald-700' : pipeIndex >= pipelineSteps.length - 1 ? 'bg-cyan-50 text-cyan-700' : 'bg-slate-100 text-slate-500'" class="px-2 py-1 rounded-full text-xs font-mono">{{ pipePlaying ? '▶ 播放中' : pipeIndex >= pipelineSteps.length - 1 ? '✓ 流程完成' : pipeIndex >= 0 ? '⏸ 已暂停' : '○ 等待播放' }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button @click="playPipe" class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150">▶ 播放</button>
          <button @click="stepPipe" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">⏭ 单步</button>
          <button @click="resetPipe" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">↺ 重置</button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-5 gap-2 items-stretch mb-4">
          <div
            v-for="(step, i) in pipelineSteps"
            :key="step.name"
            :class="[
              'relative rounded-xl border-2 p-3 transition-all duration-500',
              i === pipeIndex
                ? 'border-cyan-500 bg-cyan-50 -translate-y-1 shadow-lg scale-[1.02]'
                : i < pipeIndex
                  ? 'border-emerald-300 bg-emerald-50'
                  : 'border-slate-200 bg-slate-50 opacity-70'
            ]"
          >
            <div class="flex items-center justify-between mb-1">
              <span class="text-[11px] font-semibold text-slate-500">STEP {{ i + 1 }}</span>
              <span v-if="i < pipeIndex" class="text-emerald-500 text-xs font-bold">✓</span>
              <span v-else-if="i === pipeIndex" class="text-cyan-600 text-xs font-bold animate-pulse">●</span>
              <span v-else class="text-slate-300 text-xs">○</span>
            </div>
            <p class="text-sm font-bold text-slate-800 mb-1.5">{{ step.name }}</p>
            <span
              :class="step.kind === 'fixed' ? 'bg-slate-200 text-slate-600' : 'bg-violet-100 text-violet-700'"
              class="inline-block text-[10px] px-1.5 py-0.5 rounded-full font-medium"
            >{{ step.kind === 'fixed' ? '🔒 父类固定' : '🎨 子类实现' }}</span>
            <p class="text-[11px] text-slate-500 mt-1.5 leading-snug min-h-[32px]">{{ step.detail }}</p>
          </div>
        </div>

        <div class="rounded-xl bg-slate-900 text-slate-100 p-4 font-mono text-xs min-h-[150px]">
          <p class="text-slate-400 mb-2">// templateMethod() 执行日志（父类按固定顺序调用）</p>
          <p v-if="pipeIndex < 0" class="text-slate-500">等待调用 process() ...</p>
          <p
            v-for="(line, i) in pipeLogs"
            :key="i"
            class="transition-all duration-500 leading-6"
            :class="i === pipeIndex ? 'text-cyan-300 font-semibold' : 'text-slate-300'"
          >{{ line }}</p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：切换子类后，第 3、4 步的 <strong>内容和输出</strong>变了（HTML 扫描标签 / JSON.parse），
          但第 1→2→3→4→5 步的<strong>调用顺序</strong>、固定步骤和清理逻辑完全没变。
          这就是「父类控制流程，子类只填细节」。
        </p>
      </section>

      <!-- 5. 动画演示二 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          动画演示二：骨架 vs 钩子插槽（子类填充）
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">
          把模板方法想象成一张「流程骨架」：灰色带锁的是父类固定步骤，紫色虚线是<strong>必须由子类实现的抽象插槽</strong>，
          橙色虚线是<strong>可选覆盖的钩子插槽</strong>。点击「填充插槽」或切换子类 / 钩子开关，
          观察子类把自己的实现注入插槽，而固定步骤始终被锁住。
        </p>

        <div class="flex flex-wrap items-center gap-2 mb-4">
          <button @click="switchSlotParser('html')" :class="slotParser === 'html' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">HTML 子类</button>
          <button @click="switchSlotParser('json')" :class="slotParser === 'json' ? 'bg-cyan-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">JSON 子类</button>
          <button @click="toggleHook" :class="hookEnabled ? 'bg-amber-500 text-white shadow-sm' : 'bg-slate-100 text-slate-600'" class="px-3 py-1.5 rounded-lg text-xs font-medium active:scale-95 transition-all duration-150">🪝 钩子: {{ hookEnabled ? '开启' : '关闭' }}</button>
          <span class="bg-violet-50 text-violet-700 px-2 py-1 rounded-full text-xs font-mono">已填充 {{ fillCount }}/{{ fillTotal }}</span>
          <span :class="fillPlaying ? 'bg-emerald-50 text-emerald-700' : 'bg-slate-100 text-slate-500'" class="px-2 py-1 rounded-full text-xs font-mono">{{ fillPlaying ? '▶ 填充中' : fillCount >= fillTotal && fillTotal > 0 ? '✓ 插槽已填满' : '○ 待填充' }}</span>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button @click="playFill" class="px-4 py-2 rounded-lg bg-cyan-600 text-white text-sm font-medium active:scale-95 transition-all duration-150">▶ 填充插槽</button>
          <button @click="stepFill" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">⏭ 填一个</button>
          <button @click="resetFill" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-sm font-medium active:scale-95 transition-all duration-150">↺ 重置</button>
        </div>

        <div class="rounded-xl bg-slate-50 border border-slate-200 p-4 mb-4">
          <p class="text-xs font-semibold text-slate-500 mb-3">父类 templateMethod() 的调用顺序（骨架锁定）</p>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
            <div
              v-for="(node, i) in skeletonNodes"
              :key="node.id"
              :class="[
                'relative rounded-xl border-2 p-3 transition-all duration-500',
                node.type === 'fixed'
                  ? 'bg-slate-100 border-slate-300 text-slate-500'
                  : node.type === 'hook' && !hookEnabled
                    ? 'bg-slate-50 border-dashed border-slate-300 opacity-60'
                    : node.type === 'hook'
                      ? (isFilled(node.id)
                          ? 'bg-amber-50 border-amber-500 shadow-md scale-[1.02] text-amber-900'
                          : 'bg-amber-50/60 border-dashed border-amber-400 text-amber-800')
                      : (isFilled(node.id)
                          ? 'bg-violet-50 border-violet-500 shadow-md scale-[1.02] text-violet-900'
                          : 'bg-violet-50/60 border-dashed border-violet-400 text-violet-800')
              ]"
            >
              <div class="flex items-center justify-between mb-1">
                <span class="text-[11px] font-semibold">STEP {{ i + 1 }}</span>
                <span class="text-[11px] font-semibold">
                  {{ node.type === 'fixed' ? '🔒 固定' : node.type === 'hook' ? '🪝 可选钩子' : '🧩 抽象插槽' }}
                </span>
              </div>
              <p class="text-sm font-bold mb-1">{{ node.label }}</p>
              <p class="text-[11px] leading-snug">
                <template v-if="node.type === 'fixed'">{{ node.fixedDetail }}</template>
                <template v-else-if="node.type === 'hook'">
                  <template v-if="!hookEnabled">needSummary() 返回 false → 跳过</template>
                  <template v-else-if="isFilled(node.id)">{{ slotText(node) }}</template>
                  <template v-else>默认返回 true，等待子类覆盖…</template>
                </template>
                <template v-else>
                  <template v-if="isFilled(node.id)">{{ slotText(node) }}</template>
                  <template v-else>子类必须实现此抽象方法…</template>
                </template>
              </p>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2 text-xs mb-4">
          <span class="inline-flex items-center gap-1 bg-slate-100 text-slate-600 px-2 py-1 rounded-full">🔒 父类固定，子类不可改</span>
          <span class="inline-flex items-center gap-1 bg-violet-50 text-violet-700 px-2 py-1 rounded-full">🧩 抽象插槽，必须填写</span>
          <span class="inline-flex items-center gap-1 bg-amber-50 text-amber-700 px-2 py-1 rounded-full">🪝 钩子插槽，可选覆盖</span>
        </div>

        <div class="rounded-xl bg-slate-900 text-cyan-300 p-4 font-mono text-xs">
          <p class="text-slate-400 mb-1">// 当前实际执行的分支</p>
          <p>init() → open() → parse() → build() → {{ hookEnabled ? 'summary()' : '(跳过 summary)' }} → cleanup()</p>
          <p class="text-slate-400 mt-2">// 抽象插槽已填 {{ fillCount }} / {{ fillTotal }}，钩子 {{ hookEnabled ? '返回 true' : '返回 false' }}</p>
        </div>

        <p class="text-xs text-slate-500 mt-3 leading-relaxed">
          观察要点：固定步骤始终是灰色带锁状态，子类无法「抢方向盘」；
          抽象插槽从「虚线等待」变成「彩色已填充」，钩子开关则决定流程是否走可选分支。
          <strong>控制权在父类，扩展点在子类</strong>——这就是好莱坞原则的可视化。
        </p>
      </section>

      <!-- 6. 基础实现代码 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：从零写出模板方法
        </h2>

        <p class="text-slate-600 mb-4 leading-relaxed">先看最小可运行的 TypeScript 版本：抽象父类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DataProcessor</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">process()</code> 固定流程，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parse()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">buildResult()</code> 交给子类，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">needSummary()</code> 作为钩子控制可选步骤。</p>

        <div class="mb-4">
          <Code language="ts" :code="templateBasicCode" title="TemplateBasic.ts" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行后的预期输出（注意固定步骤与子类步骤的交替）：</p>
        <div class="mb-4">
          <Code language="bash" :code="templateBasicOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>模板方法只暴露一个入口</strong>：客户端只调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">process()</code>，不关心内部步骤，也不该手动调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parse()</code>。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>抽象方法 = 必答题</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parse()</code> 和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">buildResult()</code> 没有实现，子类不写就编译不过——用类型系统保证扩展点被填上。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>钩子 = 选答题</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">needSummary()</code> 有默认返回值，不覆盖也能跑；这个默认值会直接影响父类的流程分支。</span>
          </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">前端实战：请求封装基类</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">每个接口都需要「拼 URL → 构造请求选项 → 发请求 → 判断状态 → 转换响应 → 处理错误 → 收尾」。把不变的生命周期放进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseApiClient.request()</code>，子类只实现响应转换，必要时重写钩子或某个非抽象步骤。</p>

        <div class="mb-4">
          <Code language="ts" :code="apiClientCode" title="BaseApiClient.ts" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>请求基类里 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">try / catch / finally</code> 的结构由父类保证——
            不管业务转换是否抛错，<code class="bg-emerald-100 px-1 rounded text-xs font-mono">onFinally()</code> 一定执行。
            子类若覆盖 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">buildOptions()</code>，务必返回完整的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RequestInit</code>，
            别丢掉自定义 header。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：抽象方法不能太多</strong><br/>
            上面的请求基类只留了 1 个抽象方法（<code class="bg-amber-100 px-1 rounded text-xs font-mono">transformResponse</code>），
            其余都是可重写的默认实现。如果每加一种接口就被迫实现 5 个抽象方法，说明你把模板切得太碎了——
            能合并成钩子的就合并，能用默认实现的就别强制。</p>
        </aside>
      </section>

      <!-- 7. 实战：前后端与游戏 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          实战：构建脚本 / Go Handler / Godot 回合模板
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">1）构建发布流水线（TS 脚本）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">把 Web 和移动端的构建差异（装依赖、构建产物、部署目标、是否跑 lint）收进子类，父类固定「拉源码 → 装依赖 → 测试 → lint → 构建 → 部署 → 通知」的顺序。</p>

        <div class="mb-4">
          <Code language="ts" :code="buildPipelineCode" title="BuildPipeline.ts" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Vite / Webpack 的插件钩子（<code class="bg-purple-100 px-1 rounded text-xs font-mono">buildStart</code>、
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">transform</code>、
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">generateBundle</code>）和构建脚本模板是一回事：
            打包器控制流水线顺序，插件只填「某个阶段做什么」。
            甚至 Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">beforeCreate → mounted → unmounted</code>
            也是同一思路——框架调用你，而不是你调用框架。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2）后端·Go：用高阶函数模拟 Handler 骨架</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Go 没有继承，但可以用「包装函数 + 业务回调」实现同一效果：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">wrap(handler)</code> 固定记录耗时、设置响应头、统一 JSON 包装与错误处理，
          具体业务只返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(data, error)</code>。
        </p>

        <div class="mb-4">
          <Code language="go" :code="goHandlerCode" title="main.go" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">wrap()</code> 就是函数式模板方法：<strong>固定骨架</strong>（开始日志 → 设置 header → 调用业务 → 统一响应 → 耗时日志）写在高阶函数里，<strong>可变步骤</strong>是传入的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">APIHandler</code>。Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code> 中间件、<code class="bg-teal-100 px-1 rounded text-xs font-mono">database/sql</code> 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">BeginTx</code> 事务模板都是同款变体——区别是 Go 偏好<strong>组合与函数</strong>，而不是继承。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">3）游戏 Godot+C#：回合流程模板</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">回合制战斗里，所有回合都要经过「回合开始 → 判断能否行动 → 执行行动 → 结算持续效果 → 回合结束 → 检查胜负」。把这条骨架放进抽象基类，攻击回合、治疗回合只覆盖行动逻辑与需要的钩子。</p>

        <div class="mb-4">
          <Code language="csharp" :code="godotTurnCode" title="TurnTemplate.cs（Godot 4 .NET）" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            回合模板就像球赛的固定节拍：哨响开球（回合开始）→ 裁判确认能否发球（CanAct）→ 球员执行战术（PerformAction）→ 计分/判罚（结算）→ 终场哨（检查胜负）。不同战术只改变中间那一步，比赛基本规则不会因为战术变化而乱套。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot C# 重写钩子时别忘了 base 调用</strong><br/>
            子类重写了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ResolveEffects</code> 却不再 <code class="bg-amber-100 px-1 rounded text-xs font-mono">base.ResolveEffects(actor)</code>，父类的持续伤害/状态结算就被悄悄跳过了。钩子若承担「必须执行」的职责，应拆成<strong>固定私有步骤 + 真正可选的空钩子</strong>。
          </p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与反模式
        </h2>

        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>模板方法可被重写</strong>：写成普通虚方法后，子类一覆盖就可能跳过清理/校验步骤。Java/C# 用 final/sealed，TS 至少用私有入口或文档强约定。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>在父类构造函数里调用抽象方法</strong>：父类构造时子类字段尚未初始化，抽象方法里读到的是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">undefined</code>。初始化应放在模板方法内执行。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把钩子写成抽象方法</strong>：明明有可用默认值（如「默认不输出摘要」），却强制每个子类实现空方法。抽象方法只留给真正必须由子类决定的核心步骤。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>外部绕过模板方法直接调步骤</strong>：直接调 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">parse()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">cleanup()</code> 会绕乱资源释放与状态机。步骤用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">protected</code>，只暴露模板方法。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用继承处理「整个算法都要换」</strong>：例如支付方式（下单、签名、回调、对账）全不同，硬塞进模板会让子类覆盖一半步骤。整个算法变化应优先考虑组合/策略。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>钩子命名带副作用</strong>：叫 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">check()</code> 却在里面改数据或发请求。钩子应是「观察/开关型」纯逻辑，用 <code>shouldXxx</code> / <code>onXxx</code> 命名。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：父类步骤之间的隐式时序依赖</strong><br/>
            模板方法里很多步骤共享字段（例如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">this.parser</code> 在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">open()</code> 里初始化、<code class="bg-amber-100 px-1 rounded text-xs font-mono">parse()</code> 里使用）。子类覆盖 <code class="bg-amber-100 px-1 rounded text-xs font-mono">open()</code> 却忘了初始化这些字段，后续步骤就会空指针。把字段封装成受保护方法或由父类固定初始化，并在注释里写清前置条件。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：继承层级过深会变成「跳转地狱」</strong><br/>
            父类调子类、子类 <code class="bg-amber-100 px-1 rounded text-xs font-mono">super</code> 又调父类、父类再调另一个钩子……调试时在 3 层继承里跳来跳去。经验法则：模板方法继承层级尽量 ≤ 2 层（抽象父类 + 具体子类），需要更多变化时改用组合/策略。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>TypeScript 没有 <code class="bg-blue-100 px-1 rounded text-xs font-mono">final</code> 关键字，可以用「不声明为 abstract 也不建议覆盖 + 注释写明 + ESLint 约定」保障；另一种做法是把模板方法做成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">private</code>，外部只暴露 <code class="bg-blue-100 px-1 rounded text-xs font-mono">run()</code> 包装入口，子类想覆盖也访问不到内部步骤。</p>
        </aside>
      </section>

      <!-- 9. 最佳实践与相关模式 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          最佳实践与相关模式
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">六条落地准则</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-5 text-xs">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">1. 先找「不变」，再找「变化」</p><p class="text-slate-600 leading-relaxed">所有子类共享的步骤写进父类固定实现；只有真正不同的步骤才做成抽象方法或钩子。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">2. 模板方法锁死，步骤方法受保护</p><p class="text-slate-600 leading-relaxed">模板方法不可重写，步骤方法用 protected，外部只能看到唯一入口，流程完整性才有保障。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">3. 抽象方法最小化</p><p class="text-slate-600 leading-relaxed">每多一个 abstract 方法，每个子类就多一份负担。能用带默认实现的钩子，就不要强制抽象。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">4. 钩子命名体现意图</p><p class="text-slate-600 leading-relaxed">布尔开关用 <code class="bg-slate-100 px-1 rounded font-mono">shouldXxx()</code>，事件通知用 <code class="bg-slate-100 px-1 rounded font-mono">onXxx()</code>，避免有副作用的「伪判断」。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">5. 资源收尾放 finally / try 结构</p><p class="text-slate-600 leading-relaxed">JS/Go 里模板方法内部用 try-finally 确保 cleanup 必执行；C# 可用 using，别把清理交给子类。</p></div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4"><p class="text-sm font-semibold text-slate-700 mb-1">6. 步骤别太碎</p><p class="text-slate-600 leading-relaxed">5~7 步比较合适；超过 10 步说明这个「算法」可能该拆成多个协作者或用 pipeline 组合。</p></div>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">常见变体与模式组合</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">变体</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">钩子控制流程</td>
                <td class="px-4 py-2 border border-slate-200">布尔钩子决定可选步骤是否执行（如 <code class="bg-slate-100 px-1 rounded text-xs font-mono">needsSummary()</code>）</td>
                <td class="px-4 py-2 border border-slate-200">步骤可选，但默认配置要能直接跑</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">钩子插入前后置</td>
                <td class="px-4 py-2 border border-slate-200">在固定步骤之间留 <code class="bg-slate-100 px-1 rounded text-xs font-mono">onBeforeXxx</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">onAfterXxx</code></td>
                <td class="px-4 py-2 border border-slate-200">埋点、日志、权限校验等旁路逻辑</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">与工厂方法结合</td>
                <td class="px-4 py-2 border border-slate-200">模板步骤里调用抽象 <code class="bg-slate-100 px-1 rounded text-xs font-mono">createXxx()</code> 延迟实例化</td>
                <td class="px-4 py-2 border border-slate-200">算法骨架一致，但所需对象由子类决定</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">与策略模式结合</td>
                <td class="px-4 py-2 border border-slate-200">固定骨架 + 某个步骤委托给注入的策略对象</td>
                <td class="px-4 py-2 border border-slate-200">某个步骤需要在运行时动态切换算法</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold">函数式模板（Go / 回调）</td>
                <td class="px-4 py-2 border border-slate-200">高阶函数接收业务回调，不依赖继承</td>
                <td class="px-4 py-2 border border-slate-200">语言不支持继承，或希望组合更灵活</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写模板方法前先画一张「步骤表」：
            每一步标注「固定 / 抽象 / 钩子」以及「谁能改」。如果某一行的类型填不下去，往往说明这个流程里藏着另一个模式
            （例如整个算法可变 → 策略；对象创建可变 → 工厂方法；流程顺序可变 → 责任链 / pipeline）。
            设计模式不是非此即彼，<strong>按变化点选工具</strong>才是重点。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            把模板方法记成「<strong>骨架 + 插槽</strong>」：Vue 组件的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">template</code> 是骨架，
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">&lt;slot&gt;</code> 是抽象插槽，带默认内容的 slot 就是钩子；
            组合式 API 里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted</code> 回调是父类（Vue 运行时）在合适时机调用你。
            如果用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">defineExpose</code> 把内部方法暴露给外部随意调用，就相当于「绕过模板方法直接调步骤」，
            流程很容易失控。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：父类锁定算法骨架与调用顺序，子类只填抽象步骤、按需覆盖钩子——不改结构，只改细节。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三种方法</strong>：固定步骤（模板的一部分）/ 抽象步骤（必答，延迟到子类）/ 钩子（选答，有默认值，可控制流程分支）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>好莱坞原则</strong>：别找我们，我们找你。控制权在父类/框架，扩展点在子类，客户端只面对唯一入口。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>选型口诀</strong>：流程固定、个别步骤不同 → 模板方法；整个算法可切换 → 策略；创建哪种对象不同 → 工厂方法；三者常组合使用。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>跨语言落地</strong>：TS/Java/C# 用继承；Go 用高阶函数/中间件/接口回调实现同款控制反转；Godot C# 用于回合与关卡生命周期模板。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>避坑</strong>：模板方法别可重写、抽象方法最小化、钩子命名清晰、资源清理放固定收尾、继承层级别太深。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇进入<strong>迭代器模式</strong>：它和模板方法一样关注「流程控制」——
          只不过模板方法控制的是<strong>算法步骤的顺序</strong>，迭代器控制的是<strong>集合遍历的节奏</strong>，
          让你在不暴露集合内部结构的前提下逐个拿到元素。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            回到 Go 后端：你每天写的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">http.HandleFunc("/api/xxx", wrap(handler))</code>
            就是模板方法的函数式版本；<code class="bg-teal-100 px-1 rounded text-xs font-mono">testing.T.Run</code> 里的
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">setup / defer teardown</code> 也是同一个套路。
            记住重点不是「有没有继承」，而是<strong>谁掌握流程、谁提供可变步骤</strong>。</p>
        </aside>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'State'" text="← 上一节：状态模式" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
        <Link :route="'Iterator'" text="下一节：迭代器模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: "sec-1", name: "概念与问题" },
  { id: "sec-2", name: "结构与角色" },
  { id: "sec-3", name: "详细适用场景" },
  { id: "sec-4", name: "动画一：步骤流水线" },
  { id: "sec-5", name: "动画二：骨架与插槽" },
  { id: "sec-6", name: "基础实现代码" },
  { id: "sec-7", name: "实战：前后端与游戏" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "最佳实践" },
  { id: "sec-10", name: "小结" },
]

const structureDiagram = `┌──────────────────────────────────────────────┐
│            AbstractClass（抽象父类）           │
│  ┌────────────────────────────────────────┐  │
│  │ templateMethod()  ← 锁定，子类不可重写   │  │
│  │   1. initialize()        [固定步骤]      │  │
│  │   2. openResource()      [固定步骤]      │  │
│  │   3. parse()             [抽象 → 子类]   │  │
│  │   4. buildResult()       [抽象 → 子类]   │  │
│  │   5. if (needSummary())  [钩子 → 可选]   │  │
│  │        printSummary()                    │  │
│  │   6. cleanup()           [固定步骤]      │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
          △                            △
    HTMLParser                      JSONParser
    parse() / buildResult()         parse() / buildResult()
    needSummary() 可选覆盖           needSummary() 可选覆盖`

const templateBasicCode = `// 抽象父类：定义算法骨架（模板方法）
abstract class DataProcessor {
  // 模板方法：固定执行顺序，约定子类不要重写
  public process(filename: string): void {
    this.initialize();
    this.openResource(filename);
    this.parse();        // 抽象步骤：子类实现
    this.buildResult();  // 抽象步骤：子类实现
    if (this.needSummary()) {  // 钩子方法：子类可选择覆盖
      this.printSummary();
    }
    this.cleanup();
  }

  // 固定步骤：所有子类共用
  protected initialize(): void {
    console.log("[固定] 初始化解析器配置");
  }

  protected openResource(filename: string): void {
    console.log("[固定] 打开资源 " + filename);
  }

  // 抽象步骤：必须由子类实现
  protected abstract parse(): void;
  protected abstract buildResult(): void;

  // 钩子方法：默认返回 true，子类可覆盖
  protected needSummary(): boolean {
    return true;
  }

  protected printSummary(): void {
    console.log("[父类默认] 输出解析摘要");
  }

  protected cleanup(): void {
    console.log("[固定] 关闭资源并清理缓冲");
  }
}

// 具体子类 A：HTML 解析器
class HTMLParser extends DataProcessor {
  protected parse(): void {
    console.log("[HTML] 扫描标签 <div><p>Hello</p></div>");
  }
  protected buildResult(): void {
    console.log("[HTML] 生成 DOM 节点树（3 个节点）");
  }
}

// 具体子类 B：JSON 解析器
class JSONParser extends DataProcessor {
  protected parse(): void {
    console.log("[JSON] JSON.parse 解析字段");
  }
  protected buildResult(): void {
    console.log("[JSON] 生成普通对象 { name: 'Ada', level: 3 }");
  }
  protected needSummary(): boolean {
    return false; // 关闭可选摘要步骤
  }
}

new HTMLParser().process("data.html");
console.log("--- 切换到 JSONParser ---");
new JSONParser().process("data.json");`

const templateBasicOutput = `[固定] 初始化解析器配置
[固定] 打开资源 data.html
[HTML] 扫描标签 <div><p>Hello</p></div>
[HTML] 生成 DOM 节点树（3 个节点）
[父类默认] 输出解析摘要
[固定] 关闭资源并清理缓冲
--- 切换到 JSONParser ---
[固定] 初始化解析器配置
[固定] 打开资源 data.json
[JSON] JSON.parse 解析字段
[JSON] 生成普通对象 { name: 'Ada', level: 3 }
[固定] 关闭资源并清理缓冲`

const apiClientCode = `// 前端实战：请求封装基类（模板方法）
abstract class BaseApiClient<TResult> {
  protected baseUrl = "/api";

  // 模板方法：统一的请求生命周期
  public async request(path: string, payload?: unknown): Promise<TResult> {
    const url = this.buildUrl(path);
    const options = this.buildOptions(payload);
    this.onBeforeRequest(url, options);
    try {
      const res = await fetch(url, options);
      if (!res.ok) throw new Error("HTTP " + res.status);
      return this.transformResponse(await res.json());
    } catch (err) {
      this.handleError(err);
      throw err;
    } finally {
      this.onFinally();
    }
  }

  protected buildUrl(path: string): string {
    return this.baseUrl + path;
  }

  protected buildOptions(payload?: unknown): RequestInit {
    return {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: payload === undefined ? undefined : JSON.stringify(payload),
    };
  }

  protected abstract transformResponse(raw: any): TResult;

  // 钩子：默认空实现，子类按需覆盖
  protected onBeforeRequest(url: string, options: RequestInit): void {}
  protected onFinally(): void {}
  protected handleError(err: unknown): void {
    console.error("[API] 请求失败", err);
  }
}

// 普通 JSON 接口：只实现响应转换 + 一个钩子
class UserApi extends BaseApiClient<{ id: number; name: string }> {
  protected transformResponse(raw: any): { id: number; name: string } {
    return { id: raw.id, name: raw.nickname ?? raw.name };
  }
  protected onBeforeRequest(): void {
    console.log("[UserApi] 附加登录态校验");
  }
}

// 上传接口：重写 buildOptions 改传 FormData
class UploadApi extends BaseApiClient<{ url: string }> {
  protected buildOptions(payload?: unknown): RequestInit {
    const form = new FormData();
    form.append("file", payload as Blob);
    return { method: "POST", body: form };
  }
  protected transformResponse(raw: any): { url: string } {
    return { url: raw.data.url };
  }
  protected handleError(err: unknown): void {
    console.error("[UploadApi] 上传失败，保留本地临时文件", err);
  }
}`

const buildPipelineCode = `// 工程实战：构建发布流水线模板
abstract class BuildPipeline {
  public run(): void {
    this.checkout();
    this.installDeps();
    this.test();
    if (this.lintEnabled()) this.lint(); // 钩子控制可选步骤
    this.build();
    this.deploy();
    this.notify();
  }

  protected checkout(): void { console.log("[1] 拉取源码"); }
  protected test(): void { console.log("[3] 运行单元测试"); }
  protected notify(): void { console.log("[7] 发送构建完成通知"); }

  protected abstract installDeps(): void;
  protected abstract build(): void;
  protected abstract deploy(): void;

  protected lintEnabled(): boolean { return true; }
  protected lint(): void { console.log("[可选] 运行代码风格检查"); }
}

class WebBuild extends BuildPipeline {
  protected installDeps(): void { console.log("[2] npm ci 安装依赖"); }
  protected build(): void { console.log("[5] vite build 生成 dist"); }
  protected deploy(): void { console.log("[6] 上传 CDN"); }
}

class MobileBuild extends BuildPipeline {
  protected installDeps(): void { console.log("[2] Gradle / CocoaPods 安装依赖"); }
  protected lintEnabled(): boolean { return false; } // 移动端跳过 lint
  protected build(): void { console.log("[5] 打包 APK / IPA"); }
  protected deploy(): void { console.log("[6] 提交应用商店审核"); }
  protected notify(): void { console.log("[7] 私聊机器人发送审核链接"); }
}

new WebBuild().run();
console.log("--- 切换到移动端 ---");
new MobileBuild().run();`

const goHandlerCode = `package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

// 可变步骤：具体业务只返回 data 或 error
type APIHandler func(w http.ResponseWriter, r *http.Request) (any, error)

// 模板方法（函数式）：统一头尾逻辑，中间调用业务回调
func wrap(h APIHandler) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		fmt.Println("[固定] 开始处理", r.Method, r.URL.Path)
		w.Header().Set("Content-Type", "application/json")

		data, err := h(w, r) // 控制反转：骨架调用业务

		if err != nil {
			w.WriteHeader(http.StatusBadRequest)
			json.NewEncoder(w).Encode(map[string]any{
				"code": 1, "message": err.Error(),
			})
		} else {
			json.NewEncoder(w).Encode(map[string]any{
				"code": 0, "data": data, "message": "ok",
			})
		}
		fmt.Println("[固定] 耗时", time.Since(start))
	}
}

func getUser(w http.ResponseWriter, r *http.Request) (any, error) {
	return map[string]any{"id": 1, "name": "Ada"}, nil
}

func main() {
	http.HandleFunc("/api/user", wrap(getUser))
	http.ListenAndServe(":3000", nil)
}

// 输出（请求 /api/user 时）：
// [固定] 开始处理 GET /api/user
// {"code":0,"data":{"id":1,"name":"Ada"},"message":"ok"}
// [固定] 耗时 123.4µs`

const godotTurnCode = `using Godot;

// 抽象回合模板：骨架固定，具体回合逻辑交给子类
public abstract class TurnTemplate : Node
{
    public void ExecuteTurn(CharacterUnit actor, CharacterUnit target)
    {
        OnTurnStart(actor);                 // 钩子：默认空实现
        if (CanAct(actor))                  // 钩子：默认检查是否眩晕
            PerformAction(actor, target);   // 抽象步骤：子类必须实现
        ResolveEffects(actor);              // 默认结算，可重写
        OnTurnEnd(actor);                   // 钩子：默认空实现
        CheckVictory();                     // 固定步骤
    }

    protected virtual void OnTurnStart(CharacterUnit actor) { }
    protected virtual bool CanAct(CharacterUnit actor) => !actor.IsStunned;
    protected abstract void PerformAction(CharacterUnit actor, CharacterUnit target);

    protected virtual void ResolveEffects(CharacterUnit actor)
    {
        GD.Print("[固定] 结算持续效果（中毒/灼烧等）");
    }
    protected virtual void OnTurnEnd(CharacterUnit actor) { }
    private void CheckVictory() { GD.Print("[固定] 检查胜负条件"); }
}

public class AttackTurn : TurnTemplate
{
    protected override void PerformAction(CharacterUnit actor, CharacterUnit target)
    {
        GD.Print("[攻击回合] " + actor.Name + " 攻击 " + target.Name);
        target.TakeDamage(actor.Attack);
    }
}

public class HealTurn : TurnTemplate
{
    protected override bool CanAct(CharacterUnit actor) => actor.Mana >= 10;
    protected override void PerformAction(CharacterUnit actor, CharacterUnit target)
    {
        GD.Print("[治疗回合] " + actor.Name + " 恢复生命");
        actor.Heal(20);
    }
    protected override void OnTurnEnd(CharacterUnit actor)
    {
        GD.Print("[治疗回合] 扣除法力 10");
        actor.Mana -= 10;
    }
}`

const summaryCard = `┌────────────────── 模板方法模式 ──────────────────┐
│ 定义：父类定算法骨架，子类实现/覆盖可变步骤          │
│ 核心：控制反转（好莱坞原则）                        │
│                                                  │
│ 父类方法三类：                                    │
│   🔒 固定步骤  —— 父类实现，子类不改                │
│   🧩 抽象方法  —— 子类必须实现                      │
│   🪝 钩子方法  —— 有默认值，子类可选覆盖/影响分支    │
│                                                  │
│ 适用信号：流程相同、个别步骤不同、顺序有约束         │
│ 不适用：整个算法要换（→策略）/ 顺序动态可变（→组合） │
│ 常搭配：工厂方法（createXxx）、策略（单步委托）       │
│                                                  │
│ 落地：TS/Vue 请求基类与生命周期、Go wrap/中间件、    │
│      Godot C# 回合与关卡模板、CI 流水线             │
│ 避坑：模板方法不可重写、抽象方法要少、清理放固定收尾   │
└──────────────────────────────────────────────────┘`

// ---------------- 动画一：步骤流水线 ----------------
interface PipelineStep {
  name: string
  kind: 'fixed' | 'override'
  detail: string
  output: string
}

const parserType = ref<'html' | 'json'>('html')
const pipeIndex = ref(-1)
const pipePlaying = ref(false)
let pipeTimer: number | null = null

const pipelineSteps = computed<PipelineStep[]>(() => {
  const html = parserType.value === 'html'
  const ext = html ? 'html' : 'json'
  return [
    { name: '初始化', kind: 'fixed', detail: '读取配置、创建缓冲区', output: '[固定] 初始化解析器配置' },
    { name: '打开资源', kind: 'fixed', detail: '打开 data.' + ext + ' 文件句柄', output: '[固定] 打开资源 data.' + ext },
    { name: '处理内容', kind: 'override', detail: html ? 'HTMLParser.parse()：扫描标签' : 'JSONParser.parse()：JSON.parse', output: html ? '[子类] 解析 <div><p>Hello</p></div>' : '[子类] JSON.parse 解析字段' },
    { name: '输出结果', kind: 'override', detail: html ? 'HTMLParser.build()：生成 DOM 树' : 'JSONParser.build()：生成业务对象', output: html ? '[子类] 生成 DOM 节点树（3 个节点）' : '[子类] 生成对象 { name: "Ada", level: 3 }' },
    { name: '清理关闭', kind: 'fixed', detail: '关闭句柄、释放缓冲', output: '[固定] 关闭资源并清理' },
  ]
})

const pipeLogs = computed(() => pipelineSteps.value.slice(0, pipeIndex.value + 1).map(s => s.output))

const stopPipe = () => {
  if (pipeTimer !== null) { window.clearInterval(pipeTimer); pipeTimer = null }
  pipePlaying.value = false
}

const playPipe = () => {
  stopPipe()
  pipeIndex.value = -1
  pipePlaying.value = true
  pipeTimer = window.setInterval(() => {
    if (pipeIndex.value >= pipelineSteps.value.length - 1) { stopPipe(); return }
    pipeIndex.value++
  }, 750)
}

const stepPipe = () => {
  stopPipe()
  if (pipeIndex.value < pipelineSteps.value.length - 1) pipeIndex.value++
}

const resetPipe = () => { stopPipe(); pipeIndex.value = -1 }
const switchParser = (t: 'html' | 'json') => { resetPipe(); parserType.value = t }

// ---------------- 动画二：骨架 vs 钩子插槽 ----------------
interface SkeletonNode {
  id: string
  label: string
  type: 'fixed' | 'abstract' | 'hook'
  fixedDetail?: string
  htmlText?: string
  jsonText?: string
}

const slotParser = ref<'html' | 'json'>('html')
const hookEnabled = ref(true)
const fillCount = ref(0)
const fillPlaying = ref(false)
let fillTimer: number | null = null

const skeletonNodes = computed<SkeletonNode[]>(() => [
  { id: 'init', label: '初始化', type: 'fixed', fixedDetail: '构造配置对象、初始化缓冲区' },
  { id: 'open', label: '打开资源', type: 'fixed', fixedDetail: '按文件名打开资源句柄' },
  { id: 'parse', label: '处理内容', type: 'abstract', htmlText: '扫描标签，识别 DOM 结构', jsonText: 'JSON.parse 解析键值对' },
  { id: 'build', label: '输出结果', type: 'abstract', htmlText: '生成 DOM 节点树', jsonText: '组装业务对象' },
  { id: 'summary', label: '输出摘要（钩子）', type: 'hook', htmlText: '输出 HTML 节点数量摘要', jsonText: '输出 JSON 字段数量摘要' },
  { id: 'cleanup', label: '清理关闭', type: 'fixed', fixedDetail: '释放句柄与缓冲区' },
])

const slotText = (node: SkeletonNode): string => {
  if (node.type === 'fixed') return node.fixedDetail || ''
  return slotParser.value === 'html' ? (node.htmlText || '') : (node.jsonText || '')
}

const fillableIds = computed(() =>
  skeletonNodes.value.filter(n => n.type !== 'fixed' && !(n.type === 'hook' && !hookEnabled.value)).map(n => n.id)
)

const fillTotal = computed(() => fillableIds.value.length)
const isFilled = (id: string): boolean => {
  const idx = fillableIds.value.indexOf(id)
  return idx > -1 && idx < fillCount.value
}

const stopFill = () => {
  if (fillTimer !== null) { window.clearInterval(fillTimer); fillTimer = null }
  fillPlaying.value = false
}

const playFill = () => {
  stopFill()
  fillCount.value = 0
  fillPlaying.value = true
  fillTimer = window.setInterval(() => {
    if (fillCount.value >= fillTotal.value) { stopFill(); return }
    fillCount.value++
  }, 700)
}

const stepFill = () => {
  if (fillPlaying.value) stopFill()
  if (fillCount.value < fillTotal.value) fillCount.value++
}

const resetFill = () => { stopFill(); fillCount.value = 0 }
const switchSlotParser = (t: 'html' | 'json') => { resetFill(); slotParser.value = t }
const toggleHook = () => { resetFill(); hookEnabled.value = !hookEnabled.value }

onUnmounted(() => { stopPipe(); stopFill() })
</script>

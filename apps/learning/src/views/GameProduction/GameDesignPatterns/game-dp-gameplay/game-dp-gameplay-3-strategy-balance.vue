<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">策略与数值平衡（Strategy / 数值公式 / 难度）</h1>
          <p class="text-sm text-slate-500 mt-1">把可替换的算法抽成策略对象：伤害公式、难度调节、掉落与输入方案；用成长曲线、DPS/TTK 与模拟脚本把数值调到位</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 玩法与内容 · 3/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要策略模式 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要策略模式：把可替换的算法封装成对象
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 玩法代码里最常见的膨胀方式不是「功能多」，而是<strong>「同一种事情有很多种算法，而且分支散落在各处」</strong>： 物理伤害、魔法伤害、真实伤害各有公式；简单、普通、困难各有倍率；固定掉落、保底掉落、等级缩放掉落各有规则；键鼠、手柄、触屏各有输入映射。 如果全都写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch (type)</code>，每加一种变体就要回去改所有相关函数。 </p>

        <div class="mb-4">
          <Code language="text" :code="problemDiagram" title="🧭 分支散落 vs 策略对象" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> <strong>策略模式（Strategy）</strong>的做法很直接：把一种算法封装成独立对象（实现同一个接口），上下文（Context）只持有接口引用，调用时<strong>委托给当前策略</strong>； 运行时可以随时换一个策略对象，而上下文代码一行都不用改。四个角色： </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>策略接口</strong>：声明算法契约，例如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDamageStrategy.Calculate(ctx)</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>具体策略</strong>：每个类实现一种算法（减法防御、乘法减伤、真实伤害……），彼此独立、可单独测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>上下文</strong>：持有当前策略并对外提供稳定接口（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageCalculator</code>），负责把输入整理成上下文数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>切换来源</strong>：玩家设置、武器/技能配置、Buff、AI 状态、关卡数据——决定「这一下用哪个策略」。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> 策略模式就像<strong>导航 App 的路线规划</strong>：「从家到公司」是固定的上下文问题，但可以选择「驾车 / 公交 / 步行 / 骑行」几套完全不同的算法。 App 不需要为每种组合重写界面，只要在出发前换一个路线策略；到达后给出一份统一格式的「路线结果」。 如果换成把所有判断写死在一个函数里，就等于每次都要重新发明一遍导航。 </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 策略模式在前端到处都是：<code class="bg-purple-100 px-1 rounded text-xs font-mono">array.sort((a, b) =&gt; ...)</code> 把比较算法交给调用方； 表单校验 <code class="bg-purple-100 px-1 rounded text-xs font-mono">validators[field](value)</code>、请求重试策略、打包器里的压缩策略都是「同一接口、可替换实现」。 如果你写过 <code class="bg-purple-100 px-1 rounded text-xs font-mono">handlers[event.type](payload)</code> 或 React 里按类型渲染不同组件，那已经是策略思想的变体了。 </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> Go 的标准库就是策略模式的重度用户：<code class="bg-teal-100 px-1 rounded text-xs font-mono">sort.Interface</code>（Less/Swap 决定排序）、<code class="bg-teal-100 px-1 rounded text-xs font-mono">http.Handler</code>（路由处理）、<code class="bg-teal-100 px-1 rounded text-xs font-mono">io.Writer</code>（写到文件/网络/内存）。 游戏里 <code class="bg-teal-100 px-1 rounded text-xs font-mono">IDamageStrategy</code> 对应 Go 的接口；甚至更轻——Go 常用函数类型 <code class="bg-teal-100 px-1 rounded text-xs font-mono">type SortFunc</code> / 闭包替代接口，和本篇后面用 C# <code class="bg-teal-100 px-1 rounded text-xs font-mono">Func&lt;&gt;</code> 委托表是同一思路。 </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>策略模式的收益不只在「少写 if」：它让<strong>每种算法可独立测试</strong>（给一组输入断言输出）、<strong>可运行时切换</strong>（难度档位、状态效果、武器模组），还能把选择逻辑交给数据配置，而不必改核心战斗代码。 </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把所有分支都策略化</strong><br/> 只有两种实现且永远不变、逻辑只有两三行的分支，硬拆成接口 + 多个类反而增加阅读负担。策略模式适合「算法有<strong>多套可替换实现</strong>」「会随配置/模式/状态<strong>切换</strong>」「想让核心逻辑与具体算法<strong>解耦</strong>」的场合。 </p>
        </aside>
      </section>

      <!-- 2. 游戏中的策略场景 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          游戏中的策略：不只是伤害公式
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 策略模式在玩法层的身影远比想象中多。判断标准是：<strong>同一个问题，在不同武器/敌人/设置/关卡下需要换一套算法计算或决策</strong>。下面是最常见的五类： </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">策略抽象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可替换实现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">切换时机</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">伤害公式</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IDamageStrategy</code></td>
                <td class="px-4 py-2 border border-slate-200">减法防御、乘法减伤、真实伤害、元素易伤、护盾穿透</td>
                <td class="px-4 py-2 border border-slate-200">武器/技能类型、Buff、目标护甲类型</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">移动 / 攻击 AI</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IMoveBehavior</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">IAttackBehavior</code></td>
                <td class="px-4 py-2 border border-slate-200">直线追击、巡逻、绕后、拉开距离、风筝、齐射</td>
                <td class="px-4 py-2 border border-slate-200">距离/血量阶段、状态机切换、AI 难度</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">难度调节</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IDifficultyStrategy</code></td>
                <td class="px-4 py-2 border border-slate-200">休闲、标准、硬核、动态难度（DDA）</td>
                <td class="px-4 py-2 border border-slate-200">设置界面、关卡开始、局内指标变化</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">掉落策略</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Func&lt;DropContext, DropResult&gt;</code></td>
                <td class="px-4 py-2 border border-slate-200">固定概率、保底、等级衰减、权重池、活动加成</td>
                <td class="px-4 py-2 border border-slate-200">敌人类型、幸运值、活动配置</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">输入方案</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">IInputScheme</code></td>
                <td class="px-4 py-2 border border-slate-200">键鼠、手柄、触屏虚拟摇杆、自动战斗</td>
                <td class="px-4 py-2 border border-slate-200">设备变化、设置切换、无障碍选项</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 注意区分三个容易混淆的朋友：<strong>策略</strong>是「同样输入、不同算法算答案」；<strong>状态机</strong>管「对象当前处于哪个阶段、如何转移」； <strong>数据表</strong>是「同一算法、不同参数」。实际项目里经常组合使用——状态机决定何时切换、策略提供该阶段的算法、数据表提供数值。 </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：策略不是配置表本身</strong><br/> 如果「不同实现」只是几个数字倍率不同（0.8 / 1.0 / 1.3 倍），优先考虑用<strong>数据配置</strong>驱动同一个策略类，而不是写三个只有常量的类。 只有当算法结构真的不同（比如减法 vs 乘法、固定概率 vs 保底），才拆成多个策略实现。 </p>
        </aside>
      </section>

      <!-- 3. 三种写法 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          C# 的三种策略写法：接口 / 抽象类 / 委托表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 在 C#（以及 Godot C#）里，策略模式有三种落地方式。它们没有绝对优劣，区别在于<strong>复杂度、是否共享逻辑、是否带状态、是否需要在 Inspector 里挑实现</strong>。 </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">形态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点 / 注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">接口</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">interface IDamageStrategy</code> + 多个实现类</td>
                <td class="px-4 py-2 border border-slate-200">多实现、需运行时切换、需要 mock/单元测试、多方法策略（如 AI 同时有 Move 与 Attack）</td>
                <td class="px-4 py-2 border border-slate-200">每个实现一个类；共享公共逻辑要靠基类或组合</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">抽象类</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">abstract class DamageStrategyBase</code></td>
                <td class="px-4 py-2 border border-slate-200">多个策略共享「取整、保底、暴击前置」等模板步骤，子类只填核心公式</td>
                <td class="px-4 py-2 border border-slate-200">C# 单继承，策略不能再继承别的类；层级过深会变复杂</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">委托 / 函数表</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Func&lt;DamageContext, float&gt;</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">Dictionary</code></td>
                <td class="px-4 py-2 border border-slate-200">单一纯计算、轻量、需要按 id 动态注册/替换、想把实现写成静态方法或 lambda</td>
                <td class="px-4 py-2 border border-slate-200">没有类型名帮助调试；lambda 容易误捕获可变状态；多方法行为不适合</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 选型可以先从最简单的开始：<strong>如果只是「一个输入 → 一个输出」的纯计算，函数委托表足够</strong>；当策略需要携带配置或操作实体状态（比如「位移策略」需要每帧读速度、写位置），用接口或抽象类更清晰。 如果需要在 Inspector 里可视化选择并配置参数，则用「枚举/Resource 配置 + 工厂创建具体策略」把数据与策略对象连起来（本节难度示例就是这样）。 </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> TypeScript 里用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">interface PricingStrategy &#123; calc(...): number &#125;</code> 就是类策略； 写成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">const strategies = &#123; vip: fnA, normal: fnB &#125;</code> 就是委托表。 前者容易扩展成员和依赖注入，后者胜在简洁；前端状态管理里 reducer 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">switch</code> 改写成 action 映射表，也是同一个演进路径。 </p>
        </aside>
      </section>

      <!-- 4. 示例1 伤害计算策略 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          示例 1：Godot C# 伤害计算策略接口 + 多实现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 需求：游戏里同时存在「减法防御」（早期回合制常见）、「乘法减伤」（MOBA/MMO 常见）、「真实伤害」（无视防御）三种公式； 以后可能加「元素易伤」「护盾优先」等。目标是把公式从战斗流程里抽出来，让<strong>切换公式不影响调用方、暴击等正交修正不写进每个公式</strong>。 </p>

        <div class="mb-4">
          <Code language="csharp" :code="damageStrategyCode" title="DamageSystem.cs（策略接口 + 多实现 + 上下文）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行测试脚本，Output 输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="damageStrategyOutput" title="📟 Output" />
        </div>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span class="text-slate-600"><strong>输入统一成上下文</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageContext</code> 一次性带上攻击、防御、暴击率、暴击倍率，所有策略看同一份数据；以后加「元素抗性」只改这个结构体，不用改签名。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span class="text-slate-600"><strong>边界写在策略内部</strong>：减法公式用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Mathf.Max(1f, ...)</code> 保底 1 点；乘法公式先钳制 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">defense &gt;= 0</code>，且分母 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">K + def &gt;= K &gt; 0</code>，天然不会除零。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span class="text-slate-600"><strong>正交修正在上下文里做</strong>：暴击是所有公式都要的「最后乘一下」，放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DamageCalculator.Compute</code> 里统一处理；策略只负责「基础伤害怎么算」。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span class="text-slate-600"><strong>运行时切换</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">calc.SetStrategy(new TrueDamageStrategy())</code> 即可切换，调用方不需要知道具体类；测试时可注入确定性的假随机或固定暴击率 0。</span></li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 这就像前端的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Intl.NumberFormat</code>：调用方只传值和 locale（数据），格式化算法由运行时按配置选择； 或者把「价格计算规则」做成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">calcPrice[type](ctx)</code>，切换规则不改调用方。 </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>策略类尽量做成<strong>无状态</strong>的（字段只读、来自构造时注入的配置），这样多个角色可以安全共享同一个策略实例；输入用 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">in</code> 传只读上下文结构体还能减少拷贝。若需要为每个公式写单元测试，直接 new 出策略类喂参数断言即可，不用启动场景树。 </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：减伤公式的边界比你想的容易漏</strong><br/> 减法公式在防御 ≥ 攻击时会算出 0 或负数——一定要保底（例如至少 1 点或 5% 攻击力），否则高防敌人会完全无敌或给玩家「奶血」； 乘法公式的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">K</code> 是平衡旋钮：K 越大防御收益越低；同时要处理负数防御（减防 debuff）、NaN、上限百分比（减伤不能到 100%）。 </p>
        </aside>
      </section>

      <!-- 5. 数值平衡基础 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          数值平衡基础：成长曲线、伤害公式、DPS / TTK 与膨胀控制
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 策略决定「用哪种算法」，数值平衡决定「参数填多少」。这一节不追求写出一套永久适用的公式，而是建立几个能帮你<strong>说清楚问题、算得出来、验证得了</strong>的基本工具。 </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">① 成长曲线：数值随等级/时间怎么长</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">公式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手感 / 典型用途</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">坑</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">线性</td>
                <td class="px-4 py-2 border border-slate-200">a + k·(lv-1)</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">a + k * (lv - 1)</code></td>
                <td class="px-4 py-2 border border-slate-200">稳定、可预期；前期怪物血量、固定加成</td>
                <td class="px-4 py-2 border border-slate-200">后期相对成长型 DPS 会被拉开（成长感变弱）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">指数</td>
                <td class="px-4 py-2 border border-slate-200">a · r^(lv-1)</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">a * Math.Pow(r, lv - 1)</code></td>
                <td class="px-4 py-2 border border-slate-200">爆炸成长；放置/卡牌/大数字 RPG 的后期</td>
                <td class="px-4 py-2 border border-slate-200">极易数值膨胀、溢出、老内容瞬间报废</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对数</td>
                <td class="px-4 py-2 border border-slate-200">a + k·ln(lv)</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">a + k * Math.Log(lv)</code></td>
                <td class="px-4 py-2 border border-slate-200">前期收益高、后期递减；暴击率、稀有度曲线</td>
                <td class="px-4 py-2 border border-slate-200">lv=0 时 ln 无定义；后期增长太慢</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">幂函数</td>
                <td class="px-4 py-2 border border-slate-200">a · lv^p（0&lt;p&lt;1 递减）</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">a * Math.Pow(lv, 0.7)</code></td>
                <td class="px-4 py-2 border border-slate-200">比对数更好调；耐力/防御等软上限属性</td>
                <td class="px-4 py-2 border border-slate-200">p 选择靠模拟验证，低等级段手感差异大</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 关键原则：<strong>攻防成长速度要匹配</strong>。如果玩家 DPS 指数成长、敌人血量线性成长，到后期会秒杀一切；反过来玩家会觉得「越升级越打不动」（下一节模拟脚本会直观看到）。 </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">② 伤害公式：减法防御 vs 乘法减伤</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">攻击力 100 时的伤害</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防御 0</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防御 50</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防御 100</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防御 200</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">减法：max(1, atk - def)</td>
                <td class="px-4 py-2 border border-slate-200">100</td>
                <td class="px-4 py-2 border border-slate-200">50</td>
                <td class="px-4 py-2 border border-slate-200">1（触底）</td>
                <td class="px-4 py-2 border border-slate-200">1（触底）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">乘法：atk × 100 / (100 + def)</td>
                <td class="px-4 py-2 border border-slate-200">100</td>
                <td class="px-4 py-2 border border-slate-200">66.7</td>
                <td class="px-4 py-2 border border-slate-200">50</td>
                <td class="px-4 py-2 border border-slate-200">33.3</td>
              </tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>减法</strong>：直观、前期差异大；致命问题是防御堆到接近攻击后伤害触底，成长曲线断崖、高攻低攻体验两极。适合数值区间受控的游戏，且一定设保底/百分比穿透。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>乘法</strong>：伤害永远为正、防御每点收益递减但不会失效，容易扩展到高数值；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">K</code>（100/150/200）决定防御「多值钱」。适合长线、多装备成长。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>混合</strong>：如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">atk × (1 + bonus%) × K/(K+def) - flatShield</code>，最后仍要保底并限制减伤上限。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">③ DPS / TTK：把「打多久」算出来</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>期望单次伤害</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dmg × (1 + critChance × (critMult - 1))</code>。例如 100 伤害、30% 暴击、1.5 倍 → 期望 115。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DPS</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">期望伤害 × 每秒攻击次数</code>；有技能冷却/命中率/无敌帧时再乘有效输出时间占比。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>有效生命 EHP</strong>：对乘法减伤，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EHP = HP ÷ (K/(K+def)) = HP × (1 + def/K)</code>；防御越高，每点血越「耐打」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>TTK</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TTK = 有效生命 ÷ DPS</code>。例如 HP 400、def 50、K=100 → EHP 600；DPS 80 → TTK 7.5 秒。普通怪通常希望 2～5 秒，Boss 拉长到 30～90 秒并有阶段变化。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">④ 边际收益与膨胀控制</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>加法 vs 乘法叠加</strong>：多个 +10% 加成加法叠是 ×1.3；乘法叠是 1.1³ ≈ ×1.331。乘区多了会指数爆炸，常见做法是<strong>把加成分成少数几个乘区</strong>（基础 / 增伤 / 暴击 / 易伤）并限制同类来源。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>边际收益递减</strong>：防御、暴击率、冷却缩减都天然该递减——暴击率到 100% 就封顶，冷却缩减不能到 100%（否则技能无限放）。用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1 - 1/(1+x)</code> 之类的公式做软上限。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>控制数值膨胀</strong>：新内容不要简单比旧内容「全方位更强」，用横向差异（更快/更稳/更吃操作）、上限与衰减、分段公式（前 50 级线性、之后幂函数）控制；每次改公式都跑模拟看 TTK 是否仍落在目标带内。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>警惕「纸面最强」</strong>：平均 DPS 一样，方差大（高暴击、随机触发）的流派在短战斗里更强、长战斗里可能更差；需要用分布/模拟验证，而不是只算均值。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/> 数值公式和性能基准很像：DPS/TTK 就像接口的 QPS 与 P99 延迟——平均值（<code class="bg-teal-100 px-1 rounded text-xs font-mono">Benchmark</code> 的 ns/op）好看不代表体验好，还要看尾部与分布。 写模拟脚本就像写 Go 的 benchmark / 压测：把假设变成可重复运行的数据，改参数就能对比前后差异，避免「感觉变强了/变弱了」。 </p>
        </aside>
      </section>

      <!-- 6. 数值模拟脚本 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          数值模拟：用脚本代替感觉（BalanceSim）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 上面说「攻防成长要匹配」，到底匹配不匹配？口算十几个等级容易错，实战试玩又太慢。最省力的办法是写一个小模拟脚本：<strong>给定成长公式，批量打印每级的 DPS、血量与 TTK</strong>，一眼看出曲线是否跑偏。 下面这段是纯 .NET 控制台程序（不依赖 Godot，新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet new console</code> 即可跑），比较「玩家 DPS 每级 ×1.15」与「怪物血量每级 +40 基础值」： </p>

        <div class="mb-4">
          <Code language="csharp" :code="balanceSimCode" title="BalanceSim/Program.cs（可独立运行的数值模拟）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code>，输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="balanceSimOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>怎么读这张表</strong>：TTK 从 1 级 2.00 秒上升到 6 级约 2.98 秒，然后才回落——说明前中期玩家 DPS 增长略慢于怪物血量，体感是「升级了反而打得久一点」。如果目标是让 TTK 稳定在 2.5 秒附近，就该调低血量成长（如 +30%）或调高 DPS 成长。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模拟什么</strong>：TTK 曲线、DPS 对比（暴击/不暴击、有无装备）、不同防御值下每点防御的减伤收益、掉落期望次数（保底策略）、关卡通关时间分布。先算确定性期望，再上蒙特卡洛模拟随机。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>测试边界</strong>：把防御设成 0 / 极大 / 负数，等级设成 1 / 99 / 0，暴击率设成 0% / 100% / 超过 100%，攻击设成 0 → 检查公式是否有 NaN、除零、负数或离谱值。模拟脚本同样适合当回归测试。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「目标体验」写成可检查的约束（例如普通怪 TTK 2～4 秒、Boss 30～90 秒、单级 DPS 提升 10%～20%），在模拟脚本里直接断言并在 CI 里跑。改公式或填新装备后，模拟失败会立刻提醒你；试玩用来验证<strong>手感</strong>，模拟用来验证<strong>数值</strong>，两者互补。 </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 数值模拟有点像前端的<strong>性能预算 / bundle 分析脚本</strong>：不靠肉眼觉得「页面挺快」，而是跑脚本记录每次构建的指标，超过阈值就报警。数值的「性能预算」就是 TTK、DPS 增幅与掉落期望。 </p>
        </aside>
      </section>

      <!-- 7. 示例2 难度配置切换 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          示例 2：难度配置切换（策略对象 + 配置驱动）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 难度是策略模式最自然的应用：同一套战斗流程，不同难度档位改变敌人血量、伤害、玩家受伤倍率、掉落加成、初始金币。我们把静态倍率放进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DifficultyProfile</code>（数据）， 把「接收基础伤害/掉落率并返回修正值」封装成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDifficultyStrategy</code>（算法）；未来某个难度要加特殊规则（例如休闲模式无坠落伤害、硬核模式无自动瞄准）时，新建一个策略实现即可，不用在每个难度里堆 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if</code>。 </p>

        <div class="mb-4">
          <Code language="csharp" :code="difficultyStrategyCode" title="DifficultyManager.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">把它注册为 Autoload（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">/root/DifficultyManager</code>），设置界面或关卡脚本通过信号订阅切换结果：</p>
        <div class="mb-4">
          <Code language="csharp" :code="difficultyUsageCode" title="SettingsPanel.cs（使用方）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">切换到「硬核」后输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="difficultyOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么既有 Profile 又有 Strategy</strong>：三种预设的差异目前只有倍率，本可以用纯数据；抽象出 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IDifficultyStrategy</code> 是为了给「特殊规则」留口子——例如休闲难度的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ModifyIncomingDamage</code> 可以自带一次致命伤免疫，硬核难度可以取消复活。这正是接口相比单纯配置表的优势。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生效时机</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ApplyEnemyHp</code> 应在敌人生成时调用；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ApplyIncomingDamage</code> 在玩家受伤时实时读取当前策略。中途切难度时，已经生成的敌人血量怎么处理要明确设计（通常只影响新生成的，或提供显式重算接口）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>加配置/校验</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDifficulty</code> 要校验枚举合法性；倍率范围在加载配置时校验（例如伤害倍率必须 &gt; 0、掉落加成在 -1～1 之间），避免策划配出负数血量。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>存档</strong>：难度是玩家偏好，应持久化到设置文件；启动时在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 中读取存档并应用，而不是每次加载场景都重置为 Normal。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：难度倍率别互相打架</strong><br/> 示例里「敌人伤害倍率 1.25」和「玩家受伤倍率 1.4」是两套独立旋钮：如果它们都作用在同一次伤害上，实际就是 1.75 倍，很容易和预期不符。每个数值只能由一处乘区负责，并在配置表里写清含义（作用于敌人面板 / 作用于玩家结算 / 作用于最终伤害）。 </p>
        </aside>
      </section>

      <!-- 8. 示例3 委托表替代 switch -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          示例 3：用委托表替代 switch（掉落策略 / 纯函数策略）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 不是所有策略都需要一个类。像掉落判定这种「一个上下文结构体进、一个结果结构体出」的纯计算，用 <strong>静态方法 + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Func&lt;DropContext, DropResult&gt;</code> 委托表</strong>最轻量： 新增策略 = 写一个静态方法并注册一行，取代 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">switch (dropMode)</code>；需要参数（如保底次数）时用闭包工厂返回一个已绑定参数的委托。 </p>

        <div class="mb-4">
          <Code language="csharp" :code="dropDelegateCode" title="DropStrategies.cs（委托表）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">用固定的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Random(42)</code> 跑一次：</p>
        <div class="mb-4">
          <Code language="csharp" :code="dropDelegateUsageCode" title="LootTester.cs（使用方）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="dropDelegateOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>保底用闭包绑定参数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Pity(10)</code> 返回的 lambda 捕获的是不可变参数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pityCount</code>，多个调用共享它也不会互相干扰；这正是委托表适合纯策略的原因。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>依赖显式注入</strong>：随机源 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random</code> 放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DropContext</code> 里，而不是策略内部用静态全局随机——测试可固定种子，回放可记录种子。Godot 项目里也可以换成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 并同样通过上下文传入。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>什么时候升级成类</strong>：当某个策略需要多个方法（如「判定 + 展示描述 + 读取配置」）或需要序列化到 Resource 时，再从委托表里抽成接口实现；一开始不必过度设计。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>委托表里的函数保持<strong>纯函数</strong>：只读 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ctx</code>，不修改全局状态，返回值可预测。这样每个策略都能被单独测试（给定种子和上下文，结果唯一），也能放心地在多线程/联机环境中复用。 </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/> 这正是前端常见的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">const formatters = &#123; currency: formatCurrency, percent: formatPercent &#125;</code> 或 Redux 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">reducers[action.type]</code>： 用对象/字典查表代替 <code class="bg-purple-100 px-1 rounded text-xs font-mono">switch</code>，新增分支只需注册一个函数，还方便按 key 做测试。 </p>
        </aside>
      </section>

      <!-- 9. 动态难度 DDA -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          动态难度调整（DDA）：策略与注意点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed"> 固定三档难度（休闲/标准/硬核）解决了「不同玩家选不同档」，但同一个档位里，新手可能卡关、高手可能嫌无聊。 <strong>动态难度调整（Dynamic Difficulty Adjustment, DDA）</strong>就是再加一层策略：根据玩家的实时表现指标，在限定范围内微调参数，让体验更贴合当前玩家。 本质上它是「难度策略」的一个可切换实现——上下文不断收集指标，DDA 策略根据指标返回下一轮的修正。 </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">观察指标（信号）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可微调参数（旋钮）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">建议边界 / 频率</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">同一关连续失败、平均存活时间过短</td>
                <td class="px-4 py-2 border border-slate-200">敌人血量/伤害小幅下调、补给掉落略升、检查点更友好</td>
                <td class="px-4 py-2 border border-slate-200">倍率下限约 0.7～0.8；每个检查点或重试后才调；每次 ≤ 5%～10%</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">无伤通关、清波时间远快于目标</td>
                <td class="px-4 py-2 border border-slate-200">敌人血量/刷怪密度小幅上调、精英概率提升</td>
                <td class="px-4 py-2 border border-slate-200">倍率上限约 1.2～1.3；避免同时加伤害与密度造成陡增</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">命中率低、频繁空技能、资源长期溢出</td>
                <td class="px-4 py-2 border border-slate-200">轻微辅助瞄准、减少无效等待、增加资源消耗/合成渠道</td>
                <td class="px-4 py-2 border border-slate-200">只调辅助参数，不替玩家做决定；保留关闭选项</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">玩家主动选择高难度</td>
                <td class="px-4 py-2 border border-slate-200">关闭或大幅弱化 DDA 向下补偿</td>
                <td class="px-4 py-2 border border-slate-200">尊重玩家预期：选硬核就不要偷偷降难度</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed"> 实现 DDA 时，必须把它做成<strong>有界、渐进、可解释</strong>的铁律；对比「错误做法」与「推荐做法」： </p>

        <div class="mb-4">
          <Code language="csharp" :code="ddaSkeletonCode" title="DdaController.cs（DDA 骨架示意）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>调参数，不调结果</strong>：DDA 只能动「规则内的旋钮」（血量倍率、掉落率、刷新间隔、辅助瞄准强度），不能直接让敌人停手、让暴击必出、或隐藏伤害减免。玩家一旦察觉「系统在演我」，信任和成就感会一起崩塌。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>滞回与冷却</strong>：指标在阈值附近抖动时，别每帧上下调——设置<strong>滞回区间</strong>（例如连续 3 次失败才降档，连续 2 波轻松才升档）和<strong>冷却时间</strong>，并限制单次变化幅度（每次最多 5%～10%）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>有上下界与保留技巧空间</strong>：调整后仍要保证关卡「能输也能赢」；高端玩家不应被强行拉回平均（rubber-banding 惩罚高手），新手也不应被一路保送到毫无挑战。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>透明与可退出</strong>：至少提供关闭 DDA 的选项，或在设置里标明「动态难度」；竞技/PvP/排行榜模式必须关闭 DDA，保证规则一致。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>先验证再上线</strong>：把 DDA 规则放进前面写的模拟脚本，跑不同水平的虚拟玩家（低命中/高命中、不同死亡次数），观察 TTK、通关率与调整幅度是否振荡；上线后记录匿名指标（死亡次数分布、通关时间）继续调参。</span></li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/> DDA 像<strong>健身教练帮你调重量</strong>：你做不动时给你减一点配重、动作还标准时加一点，而不是亲自把你的杠铃举起来，也不是看你快成功了就突然把杠铃压下去。 教练调的是「重量」这个参数，坚持让你自己完成动作；如果教练暗中托举或干扰，锻炼效果和信任感都会消失。 </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：DDA 最常见的翻车是「按结果强行喂胜/喂败」</strong><br/> 例如检测到玩家残血就让敌人强制 Miss、玩家连胜就让 AI 突然反应超神——这种「橡皮筋」行为短期看似平衡，长期会让玩家发现规律：赢不是因为我变强，输不是因为我失误。 另外，对已经付费/养成投入很多的玩家，大幅下调难度可能被视为「贬值」，要结合游戏类型与玩家预期谨慎设计。 </p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误：策略与数值平衡的四个坑
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 1：策略对象共享可变状态</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 策略实例常常被当作单例共享给多个角色。如果策略内部存了「每次调用的临时数据」或可变的随机状态，并发/交错调用时就会互相污染，结果取决于调用顺序——测试时单角色没问题，实战多敌人同屏就出怪事。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeSharedStateCode" title="❌ 有状态策略被共享 vs ✅ 无状态策略" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 2：难度按结果强行喂胜</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 这是 DDA 和难度设计里最诱人也最危险的捷径：不调参数，直接改结果（强行让敌人空枪、取消伤害、必掉神装，或者反过来强制惩罚）。它破坏了玩家对规则稳定性的信任。正确做法是<strong>调输入参数并留在边界内</strong>，并且让玩家能选择关闭。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeForceWinCode" title="❌ 强行喂胜 vs ✅ 参数微调" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 3：公式缺少边界 / 除法除零</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 数值公式几乎一定会遇到异常输入：减防 debuff 把防御降到负数、等级为 0、暴击率超过 100%、攻击为 0、极大数值溢出、NaN 传播。公式里没有钳制与保底，轻则打出负伤害（变成给敌人回血），重则除零得到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Infinity/NaN</code> 污染整条伤害管线。 </p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeFormulaBoundaryCode" title="❌ 未做边界检查 vs ✅ 钳制 + 保底" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">错误 4：平衡只靠感觉，不写模拟脚本</h3>
        <p class="text-slate-600 mb-3 leading-relaxed"> 只靠试玩调数值有三个问题：<strong>试玩次数有限</strong>，很难覆盖 1 级到 50 级的所有组合；<strong>人的体感会适应</strong>，连续玩几小时后对强弱判断漂移；<strong>改公式后没人知道影响了哪些旧内容</strong>。模拟脚本能在几毫秒内跑完上千场组合，并把这些检查固化成回归测试。 </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>错误做法</strong>：策划在表格里改个数字，凭「差不多吧」上线；改了防御公式后只测了 10 级角色；暴击流只算平均 DPS 没看方差。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>推荐做法</strong>：把公式与目标（TTK 区间、每级 DPS 增幅、掉落期望）写进模拟脚本；每次改动对比改动前后的曲线；把关键指标纳入 CI；试玩只负责手感、节奏和乐趣，不负责覆盖长线数值。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：单位与取整也是数值 bug 来源</strong><br/> 百分比加成是「加算还是乘算」必须在配置字段名里写清楚（例如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">BonusPercent</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">BonusMultiplier</code> 分开）；伤害取整是在最后一步统一取整，还是每步都取整，会导致面板和实际伤害对不上；显示数值建议用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Mathf.RoundToInt</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">Mathf.FloorToInt</code> 明确规则并固定下来。 </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查数值问题的高效顺序是：① 在公式入口打印/断言输入（攻击、防御、倍率是否合理）→ ② 用模拟脚本复现 → ③ 单测具体策略实现（含边界值）→ ④ 最后再看场景里的调用链是否传错参数。先证明公式对，再怀疑集成。 </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结：策略 + 数据 + 模拟，才是可维护的玩法平衡
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>策略模式</strong>把可替换算法收进接口/委托，上下文只依赖抽象：伤害公式、AI 行为、难度、掉落、输入方案都能用同一思路解耦，新增变体不改核心流程。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>接口 / 抽象类 / 委托表</strong>按复杂度选：多方法或有状态用接口/抽象类，单输入单输出的纯计算用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Func&lt;&gt;</code> 表；难度这种「数据为主、规则可扩展」的组合用 Profile + Strategy。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>数值平衡的基本功</strong>：先选成长曲线并保证攻防匹配；伤害公式优先乘法减伤或混合式并处理边界；用期望 DPS / EHP / TTK 量化体验；用乘区与软上限控制膨胀。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>模拟脚本</strong>把假设变成可重复的数据：显式打印 TTK 曲线、边界值、随机分布；把目标区间写成断言；每次改公式都跑一遍，试玩负责手感。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>DDA 原则</strong>：只调有界参数不调结果；滞回 + 冷却 + 幅度限制；尊重高难度选择和竞技模式；保留玩家关闭权；绝不做「强行喂胜」的暗箱操作。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>工程卫生</strong>：策略无状态或隔离状态；随机源与上下文显式传入；公式入口统一钳制与保底；配置字段名标明加算/乘算与单位。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把每个策略写成可单测的纯逻辑、把每套数值公式配上模拟脚本和回归断言、把每个可调参数交回配置表——写完后你会发现，调平衡从「凭经验改代码再重启试玩」变成了「改配置 → 跑模拟 → 看曲线 → 再试玩确认手感」的可重复流程。 </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节 <Link :route="'game-dp-gameplay-4-behavior-tree'" text="行为树与 AI 决策" animation="none" size="small" class="p-0! text-blue-700! font-medium! underline! bg-transparent! border-none! inline!" /> 会把「策略」用在 AI 决策的组织上：行为树的节点本质上是一种可组合的行为策略，而移动/攻击的具体执行仍可复用本篇的策略接口。策略是砖，行为树是把砖搭成建筑。 </p>
        </aside>

        <p class="text-slate-600 leading-relaxed"> 下一节进入 AI 决策：用行为树（Behavior Tree）组织「条件 → 动作」的可组合逻辑，对比有限状态机与效用 AI 的适用场景，并实现一个可在 Godot C# 中运行的敌人行为树。 </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-gameplay-2-object-pool'" text="← 上一节：对象池与享元" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-gameplay-4-behavior-tree'" text="下一节：行为树与 AI 决策 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: 'sec-1', name: '为什么需要策略模式' },
  { id: 'sec-2', name: '游戏中的策略场景' },
  { id: 'sec-3', name: '接口 / 抽象类 / 委托表' },
  { id: 'sec-4', name: '示例：伤害计算策略' },
  { id: 'sec-5', name: '数值平衡基础' },
  { id: 'sec-6', name: '数值模拟脚本' },
  { id: 'sec-7', name: '示例：难度配置切换' },
  { id: 'sec-8', name: '示例：委托表替代 switch' },
  { id: 'sec-9', name: '动态难度 DDA' },
  { id: 'sec-10', name: '常见错误' },
  { id: 'sec-11', name: '小结' },
]

// 1. 分支散落 vs 策略对象
const problemDiagram = `【分支散落】
DamageSystem.Apply():
  if (type == Physical) ...
  else if (type == Magic) ...
  else if (type == True) ...
DifficultyManager.GetMultiplier():
  switch (level) { case Easy: ...; case Hard: ... }
DropSystem.Roll():
  if (mode == Fixed) ... else if (mode == Pity) ...

【策略对象】
DamageCalculator ──持有──▶ IDamageStrategy
                              ├─ SubtractiveDefenseStrategy
                              ├─ MultiplicativeDefenseStrategy
                              └─ TrueDamageStrategy
切换策略：calc.SetStrategy(newStrategy)
调用方：calc.Compute(ctx)  ← 始终一行，不关心具体公式`

// 4. 示例 1：伤害计算策略
const damageStrategyCode = `using Godot;
using System;

// 一次伤害结算的全部输入：所有策略读同一份上下文
public readonly record struct DamageContext(
    float Attack,
    float Defense,
    float CritChance,
    float CritMultiplier);

public interface IDamageStrategy
{
    string Name { get; }
    float Calculate(in DamageContext ctx);
}

// 实现 A：减法防御（攻击 - 防御），保底 1 点
public sealed class SubtractiveDefenseStrategy : IDamageStrategy
{
    public string Name => "减法防御";

    public float Calculate(in DamageContext ctx)
    {
        float defense = Mathf.Max(0f, ctx.Defense);
        return Mathf.Max(1f, ctx.Attack - defense);
    }
}

// 实现 B：乘法减伤（MOBA / MMO 常见），防御越高收益递减
public sealed class MultiplicativeDefenseStrategy : IDamageStrategy
{
    private const float K = 100f; // 平衡旋钮：K 越大，防御越不值钱
    public string Name => "乘法减伤";

    public float Calculate(in DamageContext ctx)
    {
        float defense = Mathf.Max(0f, ctx.Defense);
        float reduction = K / (K + defense); // K>0 且 defense>=0，分母恒 > 0
        return Mathf.Max(1f, ctx.Attack * reduction);
    }
}

// 实现 C：真实伤害，无视防御
public sealed class TrueDamageStrategy : IDamageStrategy
{
    public string Name => "真实伤害";

    public float Calculate(in DamageContext ctx)
        => Mathf.Max(0f, ctx.Attack);
}

// 上下文：持有当前策略，可运行时切换；暴击放在统一出口处理
public sealed class DamageCalculator
{
    private IDamageStrategy _strategy;

    public DamageCalculator(IDamageStrategy strategy)
    {
        _strategy = strategy;
    }

    public string StrategyName => _strategy.Name;

    public void SetStrategy(IDamageStrategy strategy)
    {
        _strategy = strategy;
    }

    public float Compute(in DamageContext ctx)
    {
        float raw = _strategy.Calculate(ctx);

        // 暴击是所有公式的正交修正：只写一次，不散落到各个策略里
        if (ctx.CritChance > 0f && GD.Randf() < ctx.CritChance)
            raw *= ctx.CritMultiplier;

        return Mathf.Max(0f, raw);
    }
}

public partial class CombatTest : Node
{
    public override void _Ready()
    {
        var calc = new DamageCalculator(new SubtractiveDefenseStrategy());
        var ctx = new DamageContext(
            Attack: 100f,
            Defense: 40f,
            CritChance: 0f,      // 关闭随机，保证输出可复现
            CritMultiplier: 1.5f);

        GD.Print($"[{calc.StrategyName}] 攻击={ctx.Attack} 防御={ctx.Defense} -> {calc.Compute(ctx):F2}");

        calc.SetStrategy(new MultiplicativeDefenseStrategy());
        GD.Print($"[{calc.StrategyName}] 攻击={ctx.Attack} 防御={ctx.Defense} -> {calc.Compute(ctx):F2}");

        calc.SetStrategy(new TrueDamageStrategy());
        GD.Print($"[{calc.StrategyName}] 攻击={ctx.Attack} 防御={ctx.Defense} -> {calc.Compute(ctx):F2}");
    }
}`

// 4. 示例 1：输出
const damageStrategyOutput = `[减法防御] 攻击=100 防御=40 -> 60.00
[乘法减伤] 攻击=100 防御=40 -> 71.43
[真实伤害] 攻击=100 防御=40 -> 100.00`

// 6. 数值模拟脚本
const balanceSimCode = `using System;

// 可独立运行：dotnet new console 后把这段放进 Program.cs
public static class BalanceSim
{
    public static void Main()
    {
        Console.WriteLine("Lv | 玩家DPS(×1.15/级) | 怪物HP(+40%/级) | TTK(秒)");

        for (int lv = 1; lv <= 10; lv++)
        {
            double playerDps = 50.0 * Math.Pow(1.15, lv - 1);
            double enemyHp = 100.0 * (1.0 + 0.4 * (lv - 1));
            double ttk = enemyHp / playerDps;

            Console.WriteLine($"{lv,2} | {playerDps,17:F1} | {enemyHp,17:F1} | {ttk,7:F2}");
        }
    }
}`

// 6. 数值模拟输出
const balanceSimOutput = `Lv | 玩家DPS(×1.15/级) | 怪物HP(+40%/级) | TTK(秒)
 1 |              50.0 |             100.0 |    2.00
 2 |              57.5 |             140.0 |    2.43
 3 |              66.1 |             180.0 |    2.72
 4 |              76.0 |             220.0 |    2.89
 5 |              87.5 |             260.0 |    2.97
 6 |             100.6 |             300.0 |    2.98
 7 |             115.7 |             340.0 |    2.94
 8 |             133.0 |             380.0 |    2.86
 9 |             152.9 |             420.0 |    2.75
10 |             175.8 |             460.0 |    2.62`

// 7. 示例 2：难度策略
const difficultyStrategyCode = `using Godot;
using System;
using System.Collections.Generic;

public enum DifficultyLevel
{
    Easy,
    Normal,
    Hard,
}

// 难度预设数据：数值旋钮集中在这里，策划可逐步替换成 Resource/JSON
public sealed record DifficultyProfile(
    DifficultyLevel Level,
    string Label,
    float EnemyHpMultiplier,
    float EnemyDamageMultiplier,
    float IncomingDamageMultiplier,
    float DropChanceBonus,
    int StartingGold);

public interface IDifficultyStrategy
{
    DifficultyProfile Profile { get; }
    float ModifyIncomingDamage(float baseDamage);
    float ModifyDropChance(float baseChance);
}

// 当前三种难度都只有常数倍率，共用这一个实现；
// 将来某个难度需要特殊规则时，再新增实现类即可
public sealed class FlatDifficultyStrategy : IDifficultyStrategy
{
    public DifficultyProfile Profile { get; }
    public FlatDifficultyStrategy(DifficultyProfile profile) => Profile = profile;

    public float ModifyIncomingDamage(float baseDamage)
        => Mathf.Max(0f, baseDamage * Profile.IncomingDamageMultiplier);

    public float ModifyDropChance(float baseChance)
        => Mathf.Clamp(baseChance + Profile.DropChanceBonus, 0f, 1f);
}

public partial class DifficultyManager : Node
{
    [Signal] public delegate void DifficultyChangedEventHandler(string label);

    private static readonly Dictionary<DifficultyLevel, DifficultyProfile> Presets = new()
    {
        [DifficultyLevel.Easy]   = new(DifficultyLevel.Easy,   "休闲", 0.8f, 0.70f, 0.70f,  0.10f, 200),
        [DifficultyLevel.Normal] = new(DifficultyLevel.Normal, "标准", 1.0f, 1.00f, 1.00f,  0.00f, 100),
        [DifficultyLevel.Hard]   = new(DifficultyLevel.Hard,   "硬核", 1.3f, 1.25f, 1.40f, -0.05f,   0),
    };

    private IDifficultyStrategy _strategy =
        new FlatDifficultyStrategy(Presets[DifficultyLevel.Normal]);

    public IDifficultyStrategy Current => _strategy;
    public DifficultyProfile Profile => _strategy.Profile;

    public void SetDifficulty(DifficultyLevel level)
    {
        if (!Presets.TryGetValue(level, out DifficultyProfile? profile))
            throw new ArgumentOutOfRangeException(nameof(level));

        _strategy = new FlatDifficultyStrategy(profile);
        EmitSignal(SignalName.DifficultyChanged, profile.Label);
    }

    public float ApplyEnemyHp(float baseHp)
        => Mathf.Max(1f, baseHp * Profile.EnemyHpMultiplier);

    public float ApplyEnemyDamage(float baseDamage)
        => Mathf.Max(0f, baseDamage * Profile.EnemyDamageMultiplier);

    public float ApplyIncomingDamage(float damage) => _strategy.ModifyIncomingDamage(damage);
    public bool RollDrop(float baseChance, RandomNumberGenerator rng)
        => rng.Randf() < _strategy.ModifyDropChance(baseChance);
}`

// 7. 示例 2：使用方
const difficultyUsageCode = `using Godot;

public partial class SettingsPanel : Node
{
    public override void _Ready()
    {
        var dm = GetNode<DifficultyManager>("/root/DifficultyManager");

        // 订阅信号：UI、HUD、音乐等系统各自响应，不用互相持有引用
        dm.DifficultyChanged += label => GD.Print($"[UI] 难度已切换: {label}");

        dm.SetDifficulty(DifficultyLevel.Hard);

        GD.Print($"敌人基础 HP 100 -> {dm.ApplyEnemyHp(100f):F1}");
        GD.Print($"玩家承受伤害 40 -> {dm.ApplyIncomingDamage(40f):F1}");
        GD.Print($"敌人伤害 20 -> {dm.ApplyEnemyDamage(20f):F1}");
    }
}`

// 7. 示例 2：输出
const difficultyOutput = `[UI] 难度已切换: 硬核
敌人基础 HP 100 -> 130.0
玩家承受伤害 40 -> 56.0
敌人伤害 20 -> 25.0`

// 8. 示例 3：委托表
const dropDelegateCode = `using System;
using System.Collections.Generic;

// 掉落判定的全部输入（随机源也显式传入，便于测试复现）
public readonly record struct DropContext(
    float BaseChance,
    float LuckBonus,
    int PlayerLevel,
    int KillsSinceLastDrop,
    Random Rng);

public sealed record DropResult(bool Dropped, int ItemTier, string Reason);

// 纯函数策略集合：只读 ctx，不碰任何全局状态
public static class DropStrategies
{
    // 固定概率：基础概率 + 幸运加成，上限 95%
    public static DropResult Fixed(DropContext ctx)
    {
        float chance = Math.Clamp(ctx.BaseChance + ctx.LuckBonus, 0f, 0.95f);
        return ctx.Rng.NextDouble() < chance
            ? new DropResult(true, 1, $"固定概率 {chance:P0}")
            : new DropResult(false, 0, $"未触发 {chance:P0}");
    }

    // 等级缩放：等级越高，基础掉落率越低
    public static DropResult LevelScaled(DropContext ctx)
    {
        float decay = 1f / (1f + ctx.PlayerLevel * 0.05f);
        float chance = Math.Clamp(ctx.BaseChance * decay + ctx.LuckBonus, 0f, 0.90f);
        return ctx.Rng.NextDouble() < chance
            ? new DropResult(true, 2, $"等级缩放 {chance:P0}")
            : new DropResult(false, 0, $"未触发 {chance:P0}");
    }

    // 保底策略：连续未掉落达到 N 次必掉，否则退回固定概率
    // 用闭包把 pityCount 绑定进 Func，调用方只需统一签名
    public static Func<DropContext, DropResult> Pity(int pityCount)
    {
        return ctx =>
        {
            if (ctx.KillsSinceLastDrop + 1 >= pityCount)
                return new DropResult(true, 1, $"保底触发 {pityCount} 次");

            return Fixed(ctx);
        };
    }
}

// 委托表：key -> Func<DropContext, DropResult>，替代 switch(dropMode)
public sealed class DropStrategyTable
{
    private readonly Dictionary<string, Func<DropContext, DropResult>> _table = new();

    public DropStrategyTable()
    {
        _table["fixed"] = DropStrategies.Fixed;
        _table["level"] = DropStrategies.LevelScaled;
        _table["pity"] = DropStrategies.Pity(10);
    }

    public void Register(string id, Func<DropContext, DropResult> strategy)
        => _table[id] = strategy;

    public DropResult Resolve(string id, DropContext ctx)
    {
        if (!_table.TryGetValue(id, out var fn))
            throw new KeyNotFoundException($"未注册掉落策略: {id}");

        return fn(ctx);
    }
}`

// 8. 示例 3：使用方
const dropDelegateUsageCode = `using System;
using Godot;

public partial class LootTester : Node
{
    public override void _Ready()
    {
        var table = new DropStrategyTable();
        var rng = new Random(42); // 固定种子：输出可复现

        // 玩家 10 级、基础掉落 25%、幸运 +5%、已连续 9 次未出货
        var ctx = new DropContext(
            BaseChance: 0.25f,
            LuckBonus: 0.05f,
            PlayerLevel: 10,
            KillsSinceLastDrop: 9,
            Rng: rng);

        var pity = table.Resolve("pity", ctx);
        var level = table.Resolve("level", ctx);

        GD.Print($"[pity ] Dropped={pity.Dropped} Tier={pity.ItemTier} Reason={pity.Reason}");
        GD.Print($"[level] Dropped={level.Dropped} Tier={level.ItemTier} Reason={level.Reason}");
    }
}`

// 8. 示例 3：输出
const dropDelegateOutput = `[pity ] Dropped=True Tier=1 Reason=保底触发 10 次
[level] Dropped=False Tier=0 Reason=未触发 22%`

// 9. DDA 骨架
const ddaSkeletonCode = `using Godot;

// DDA 只输出「有界参数」，不直接改伤害结算结果
public sealed class DdaController
{
    private const float MinHpScale = 0.80f, MaxHpScale = 1.20f, Step = 0.05f;
    private float _hpScale = 1.0f;
    private int _failStreak, _easyClearStreak;

    public void OnLevelFailed()
    {
        _easyClearStreak = 0;
        if (++_failStreak >= 3) // 连续失败 3 次才缓降，每次 5%
            _hpScale = Mathf.Max(MinHpScale, _hpScale - Step);
    }

    public void OnLevelCleared(float clearTime, float targetTime, float damageTaken)
    {
        _failStreak = 0;
        bool easy = clearTime <= targetTime && damageTaken <= 0.2f;
        _easyClearStreak = easy ? _easyClearStreak + 1 : 0;

        if (_easyClearStreak >= 2) // 连续 2 次轻松通关才缓升
            _hpScale = Mathf.Min(MaxHpScale, _hpScale + Step);
    }

    public float EnemyHpScale => _hpScale;
    public float ApplyToEnemyHp(float baseHp) => baseHp * _hpScale;
}`

// 10. 错误 1：共享可变状态
const mistakeSharedStateCode = `// ❌ 策略里存了「本次结算的临时数据」，多角色共享同一个实例时会串数据
public sealed class BadCritStrategy : IDamageStrategy
{
    public float LastRollDamage;   // 可变状态！
    public string Name => "暴击";

    public float Calculate(in DamageContext ctx)
    {
        LastRollDamage = ctx.Attack * (ctx.CritChance > 0.5f ? 2f : 1f);
        return LastRollDamage;
    }
}

// ✅ 策略只读配置、无状态；每次调用的数据只存在于栈上/返回值
public sealed class CritStrategy : IDamageStrategy
{
    private readonly float _critMultiplier;
    public CritStrategy(float critMultiplier) => _critMultiplier = critMultiplier;
    public string Name => "暴击";

    public float Calculate(in DamageContext ctx)
        => ctx.Attack * (1f + ctx.CritChance * (_critMultiplier - 1f));
}`

// 10. 错误 2：强行喂胜
const mistakeForceWinCode = `// ❌ 检测到玩家快输了，直接让敌人停手 / 必掉神装：玩家迟早会发现「系统在演我」
if (player.Hp < player.MaxHp * 0.2f && enemy.Hp < enemy.MaxHp * 0.2f)
{
    enemy.ForceMiss = true;          // 强制空枪
    enemy.Damage = 0f;               // 敌人突然不疼了
    GameObject.DropGuaranteedEpic(); // 强行发奖
}

// ✅ 只调规则内的有界参数，并且允许玩家关闭动态难度
float hpScale = Mathf.Clamp(currentHpScale - 0.05f, 0.8f, 1.2f);
float dropChance = Mathf.Clamp(baseDropChance + 0.05f, 0f, 0.95f);
// 战斗规则、敌人 AI、命中判定都保持不变`;

// 10. 错误 3：公式边界
const mistakeFormulaBoundaryCode = `// ❌ 没有边界处理：defense=-100 时分母为 0 → Infinity/NaN；
//    defense 更大或攻击为负时会算出负数伤害、甚至给敌人回血
float reduction = K / (K + defense);
float damage = attack * reduction;

// ✅ 入口钳制 + 分母保证 > 0 + 出口保底
float atk = Mathf.Max(0f, attack);
float def = Mathf.Max(0f, defense);      // K 为正常数，故 K + def >= K > 0
float reduction = K / (K + def);
float damage = Mathf.Max(1f, atk * reduction);

// 百分比字段同样要钳制：暴击率 [0,1]，减伤上限 < 1，倍率 > 0
float crit = Mathf.Clamp(critChance, 0f, 1f);`
</script>

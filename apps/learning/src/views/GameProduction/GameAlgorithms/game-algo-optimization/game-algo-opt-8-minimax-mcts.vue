<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">博弈搜索：Minimax / Alpha-Beta / MCTS</h1>
          <p class="text-sm text-slate-500 mt-1">从零和博弈模型出发，掌握 Minimax、Alpha-Beta 剪枝、局面缓存与蒙特卡洛树搜索，做出会思考的棋类 AI</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 优化算法 · 8/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 零和博弈模型 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          零和博弈模型：局面、评估与轮流行动
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          棋类 AI、回合制对战 AI 大多可以建模成<strong>完全信息、确定性、零和、轮流行动</strong>的博弈：
          双方都能看到全部局面，没有随机数，一方赢就是另一方输（或平局），每次只允许一方行动。
          用形式化语言说，一个博弈由四样东西组成：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>状态（局面）s</strong>：棋盘布局、双方棋子、轮到谁走。状态必须包含影响后续的所有信息。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>动作集合 A(s)</strong>：当前玩家所有合法走法。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>终局效用 u(s)</strong>：从 AI 视角看，AI 胜 +1、平 0、负 -1（或用更大分值区分快慢）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>评估函数 eval(s)</strong>：搜索无法走到终局时，用启发式打分估计当前局面对 AI 的有利程度。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="gameTreeDiagram" title="🌳 博弈树：MAX 与 MIN 轮流选" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">游戏类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特征</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常用方法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">井字棋 / 黑白棋 / 象棋</td><td class="px-4 py-2 border border-slate-200">完全信息、零和、轮流</td><td class="px-4 py-2 border border-slate-200">Minimax + Alpha-Beta + 评估函数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">围棋 / 复杂卡牌</td><td class="px-4 py-2 border border-slate-200">分支因子巨大、评估难写</td><td class="px-4 py-2 border border-slate-200">MCTS（可结合策略/价值网络）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">骰子棋 / 抽牌游戏</td><td class="px-4 py-2 border border-slate-200">含随机事件</td><td class="px-4 py-2 border border-slate-200">Expectimax / 期望评估</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">即时战略 / MOBA</td><td class="px-4 py-2 border border-slate-200">同时行动、连续空间</td><td class="px-4 py-2 border border-slate-200">行为树 + 效用系统 / 强化学习</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            博弈搜索像<strong>两个人轮流修改同一份 state 的 Redux 应用</strong>：你（MAX）想让最终评分最高，对手（MIN）想让评分最低；
            Minimax 就是把「对手每一步都会选最坏情况」写进嵌套分支推演，Alpha-Beta 则像 JavaScript 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">&amp;&amp;</code> 的短路求值——前面的结果已经足够下结论，后面的分支根本不用算。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            棋类 AI 很像<strong>服务端权威逻辑 + 客户端预测</strong>：服务端（裁判）掌握唯一真实局面并裁决胜负，客户端只能基于自己看到的局面试探未来。
            搜索树就是一次「对局树的深度优先遍历」，Alpha-Beta 剪枝像给递归加上 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context.WithTimeout</code> 的提前终止条件——已经确定不可能翻盘的分支立刻 return，省下 CPU。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            下棋时你会说：「我走这步，对手肯定走最恶心我的那步；那我要选一个就算他应对最强也仍然不亏的走法。」
            这就是 Minimax 的全部直觉：<strong>把对手当成最强的自己</strong>，而不是赌对手会失误。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：先固定评估视角，再写代码</strong><br/>
            本页所有评估分数都约定为<strong>「对 AI 越有利，分数越高」</strong>：AI 是 MAX 取最大，人类是对手 MIN 取最小。
            如果中途把某个函数写成「对当前行棋方有利」，记得在 MIN 层取反；两套视角混用，是搜索 AI 最常见的翻车原因。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>实战里几乎不可能一直搜到终局（象棋分支因子约 35，深度 10 就是 35<sup>10</sup> 级别）。
            AI 搜索永远是<strong>「限时 + 限深 + 评估函数」</strong>的组合：时间到就返回目前找到的最佳结果，所以下一节会看到迭代加深与随时可停设计。</p>
        </aside>
      </section>

      <!-- 2. Minimax -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Minimax：在对手的最坏应对里找最好
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Minimax 用深度优先搜索遍历博弈树，把终局评估值从叶子往回传：
          <strong>轮到 AI（MAX）时选子节点最大值，轮到对手（MIN）时选子节点最小值</strong>。
          如果树只展开有限深度，叶子节点就用评估函数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Evaluate(s)</code> 代替真实终局分数。
        </p>
        <div class="mb-4">
          <Code language="text" :code="minimaxRecurrence" title="🧮 Minimax 递推" :hiddenToolbar="true" />
        </div>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">终局判断：有胜负或棋盘下满，直接返回 ±WinScore（可加深度让「快赢」分更高）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">到达深度限制 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">depth == 0</code>：返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Evaluate(board)</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">否则枚举合法走法，递归计算每个子局面，MAX 层取 max、MIN 层取 min。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">回到根节点时，返回的那个走法就是 AI 的选择。</span> </li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="minimaxPseudo" title="Minimax 基础伪代码" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          朴素 Minimax 的时间复杂度是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">O(b^d)</code>（b = 平均分支因子，d = 搜索深度）。
          井字棋 3×3 还行，但五子棋、黑白棋或象棋不做优化几乎不可用。下一步的 Alpha-Beta 剪枝在不改变结果的前提下，平均能砍掉大量分支。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：深度限制会带来「地平线效应」</strong><br/>
            搜索只看到未来 d 步，恰好漏掉 d+1 步时才发生的丢子/被绝杀，AI 会以为自己安全。
            常见对策：终局/吃子层额外加深（静态搜索 Quiescence Search）、对刚发生吃子的叶子再多搜几层、或使用 MCTS。
          </p>
        </aside>

      </section>

      <!-- 3. Alpha-Beta -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Alpha-Beta 剪枝：用上下界砍掉无用分支
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Alpha-Beta 剪枝是 Minimax 的<strong>无损加速版</strong>：返回值与朴素 Minimax 完全一致，但跳过那些「已经不可能影响最终决策」的分支。
          它维护两个边界值（<strong>始终从 AI / MAX 视角计算</strong>）：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>α（alpha）</strong>：MAX 玩家在当前搜索路径上<strong>已经能保证拿到的最低分</strong>（下界）。初始为 -∞。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>β（beta）</strong>：MIN 玩家在当前搜索路径上<strong>最多愿意让 MAX 拿到的分</strong>（上界）。初始为 +∞。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>MAX 剪枝（β 剪枝）</strong>：若某个子节点得分 ≥ β，说明对手在上一层一定有更好的选择、不会让局面走到这里，立刻 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">break</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>MIN 剪枝（α 剪枝）</strong>：若某个子节点得分 ≤ α，说明我方在上一层已有至少同样好的选择，对手不必再考虑这条线，立刻 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">break</code>。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="alphaBetaDiagram" title="✂️ Alpha-Beta 剪枝示意（AI 是 MAX）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          剪枝效果<strong>极度依赖走法顺序</strong>：最理想情况下只需检查约 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">b^(d/2)</code> 个节点，
          相当于在同样时间内把可搜索深度翻倍；最坏情况（总是先搜到最差的走法）则退化成朴素 Minimax。
          所以工程上会做<strong>走法排序</strong>与<strong>迭代加深</strong>：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="alphaBetaCoreSnippet" title="Alpha-Beta 核心循环（C# 片段）" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优化手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">井字棋 / 棋类例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">走法排序</td><td class="px-4 py-2 border border-slate-200">先搜「看起来好」的走法，尽早收紧窗口</td><td class="px-4 py-2 border border-slate-200">中心 &gt; 角 &gt; 边；国际象棋吃子优先（MVV-LVA）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">迭代加深</td><td class="px-4 py-2 border border-slate-200">深度 1→2→3…逐层搜，上一层的 PV/最佳走法用于排序</td><td class="px-4 py-2 border border-slate-200">时间紧就用上一层结果，天然随时可停</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">杀手走法 / 历史启发</td><td class="px-4 py-2 border border-slate-200">优先尝试在兄弟节点引发过剪枝的走法</td><td class="px-4 py-2 border border-slate-200">快速找到好走法，减少节点数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">置换表 TT</td><td class="px-4 py-2 border border-slate-200">同一局面不同走法序到达时直接复用结果</td><td class="px-4 py-2 border border-slate-200">极大减少重复计算，见第 5 节</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>永远让 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">alpha</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">beta</code> 作为参数逐层传递并<strong>先更新、再判断剪枝</strong>；配合「中心/角优先 + 吃子优先」的排序，通常就能获得肉眼可见的节点数下降。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Alpha-Beta 最常见的两个 Bug</strong><br/>
            1. MIN 层把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">alpha</code> 更新错了——MIN 层只更新 <code class="bg-amber-100 px-1 rounded text-xs font-mono">beta = Math.Min(beta, best)</code>，然后判断 <code class="bg-amber-100 px-1 rounded text-xs font-mono">alpha &gt;= beta</code>。<br/>
            2. 递归调用仍传旧的 alpha/beta，或者剪枝用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">return</code> 代替 <code class="bg-amber-100 px-1 rounded text-xs font-mono">break</code> 却没把 best 返回——会出现「AI 突然走昏招」。
          </p>
        </aside>
      </section>

      <!-- 4. 评估函数、走法排序、迭代加深 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          启发式评估函数、走法排序与迭代加深
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">评估函数：给非终局局面打分</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          棋类无法总搜到终局，叶子节点需要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Evaluate(board)</code> 返回「对 AI 有多有利」的近似分数。
          一个实用的线性评估函数通常长这样：
        </p>
        <div class="mb-4">
          <Code language="text" :code="evalFunctionText" title="📊 线性评估函数模板" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>子力价值</strong>：车/马/炮/兵不同权重，先保证不会「丢子」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>位置价值</strong>：中心控制、过河兵、王的安全、机动性（合法走法数量）。位置分值通常远小于子力分值。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>一致性</strong>：同一局面从 AI 视角和人类视角分别评估，结果应互为相反数（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Evaluate(s)</code> 不依赖「谁在调它」，只依赖局面）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>归一化</strong>：权重调好后，用已知必胜/必败残局验证符号和量级是否合理，避免评估分压过终局胜负分。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">走法排序：让剪枝真正生效</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Alpha-Beta 剪得多的前提是「好走法先被搜到」。常见排序策略从便宜到精细：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">置换表里记录的「上次最佳走法」排第一（迭代加深时上游层留下的走法尤其有效）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">吃子走法优先，按「被吃子价值 − 吃子棋子价值」排序（MVV-LVA）。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">杀手走法（同一深度引发过剪枝的走法）与历史表（累计造成剪枝的次数）加分。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">井字棋这类小棋盘直接用静态顺序：中心 &gt; 角 &gt; 边。</span> </li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">迭代加深：先浅搜，再逐步加深</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          与其一上来就搜深度 8，不如按深度 1、2、3……逐层搜索，每层用上一层的「最佳走法」和置换表结果帮助排序；
          一旦时间预算耗尽，就返回<strong>上一层已完成</strong>的最佳走法。这样不仅剪枝率更高，还天然支持任意时间限制。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            评估函数像<strong>二手车估价师</strong>：不可能真把车拆成零件算成本，于是按「里程、车龄、事故记录、内饰」加权打一个近似分。
            权重定得越贴近真实，搜索 AI 的棋风就越合理；权重拍脑袋，AI 就会为了「多吃一个边兵」放掉将死。
          </p>
        </aside>

      </section>

      <!-- 5. Transposition Table + Minimax 完整示例 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          Transposition Table：局面哈希缓存与井字棋 AI
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          很多不同走法顺序会到达<strong>同一个局面</strong>（置换 / transposition）。例如井字棋先下角再下中心，与先下中心再下角，棋盘完全一样。
          朴素搜索会把同一棵子树重算很多遍。<strong>置换表（Transposition Table，TT）</strong>就是给搜索用的记忆化缓存：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Key</strong>：局面的哈希值，必须包含<strong>棋盘 + 轮到谁走</strong>；真实棋类用 Zobrist 哈希（增量异或更新），教学小棋盘可直接进制编码。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Value + Flag</strong>：Alpha-Beta 里节点可能被剪枝，所以分数不一定是精确值。按是否落在原始窗口内标记为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Exact</code>（精确）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Lower</code>（下界，≥ alpha）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Upper</code>（上界，≤ beta）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Depth</strong>：缓存值的搜索深度，命中时要求 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">entry.Depth &gt;= depth</code>，否则浅层结果不能替代更深搜索。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>内存控制</strong>：字典不能无限增长；实战可用固定大小的数组表按 key 取模覆盖，或每步/每局清理。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：井字棋 Minimax + Alpha-Beta + 置换表（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          棋盘用长度 9 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int[]</code> 表示：0 空、1 = AI、-1 = 人类。
          走法顺序固定为中心 → 四角 → 四边，评估分数统一从 AI 视角出发；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 中直接演示空棋盘开局与人类占角后的应手。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="ticTacToeAiCode" title="TicTacToeAI.cs（Godot Node 脚本）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（固定走法顺序下）：</p>
        <div class="mb-4">
          <Code language="bash" :code="ticTacToeAiOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：置换表 Key 漏掉「轮到谁走」会大错</strong><br/>
            同一个棋盘若轮到 AI 和轮到人类，评估值往往截然不同。Key 必须包含行棋方；
            另外不同深度/窗口的缓存要结合 Flag 与 Depth 判断，不能看到 key 命中就直接返回。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            置换表就是<strong>以「请求指纹」为 key 的内存缓存</strong>：像 Go 服务里对相同查询参数做 <code class="bg-teal-100 px-1 rounded text-xs font-mono">singleflight</code> + 结果缓存。
            区别是搜索里的缓存要处理「不完整结果」（被剪枝的上/下界），因此需要 Exact/Lower/Upper 三种标记——类似缓存里区分「完整结果」和「部分响应」。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>井字棋状态总共只有 3<sup>9</sup> × 2 ≈ 4 万物种，用哈希缓存意义有限，但这段代码结构可以直接迁移到黑白棋（Othello）、四子棋（Connect Four）等更大棋盘——只要替换棋盘表示、合法走法与评估函数即可。</p>
        </aside>
      </section>

      <!-- 6. MCTS 四阶段与完整示例 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          MCTS：选择 / 扩展 / 模拟 / 回传，以及井字棋实现
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          蒙特卡洛树搜索（Monte Carlo Tree Search，MCTS）不依赖人工评估函数：它反复做<strong>「从根节点出发，按统计信息选路，随机把一局下完，再把胜负回传」</strong>，
          让胜率高的走法获得越来越多访问。每轮迭代固定包含四个阶段：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>Selection（选择）</strong>：从根节点开始，在「已经扩展过」的节点中按 UCT 公式选择最值得尝试的子节点，一路下行，直到遇到还有未尝试走法的节点或终局。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>Expansion（扩展）</strong>：从该节点的未尝试走法中拿出一个，生成新子节点加入树中。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>Simulation（模拟 / 推演）</strong>：从新节点开始，双方都随机走合法步，一直走到终局，得到胜负或平局结果。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>Backpropagation（回传）</strong>：从当前节点沿父链一路回到根，更新每个节点的访问次数与胜场（注意视角翻转）。</span> </li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">UCB1 / UCT：利用与探索的平衡</h3>
        <div class="mb-4">
          <Code language="text" :code="uctFormula" title="🧮 UCT 选择公式" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>第一项 Q/N</strong>（利用 exploitation）：该子节点当前的平均胜率，胜率越高越容易被再次选中。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>第二项 C·√(ln N / n)</strong>（探索 exploration）：该子节点访问次数越少，加分越多；分母 ln N 用父节点访问次数。保证冷门走法也有机会被检验。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>探索常数 C</strong>：理论常用 √2 ≈ 1.414；C 大更偏探索（适合局面复杂、模拟噪声大），C 小更偏利用。棋类里常用 0.2~2 之间微调，并用同一批种子回放验证。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：MCTS 井字棋（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          每个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 保存局面副本、行棋方、父节点、子节点、未尝试走法、访问次数与胜场。
          胜场统一按「把棋子走到该节点的那一方」视角归一化到 [0, 1]，于是任何节点选子节点时都只需取 UCT 最大值。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="mctsCode" title="TicTacToeMcts.cs（Godot Node 脚本）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（固定随机种子，具体落点随种子/迭代次数可能略有不同）：</p>
        <div class="mb-4">
          <Code language="bash" :code="mctsOutput" title="📟 Output" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            MCTS 像前端<strong>A/B 实验平台</strong>：新方案先给少量流量（探索），点击率高的方案自动获得更多流量（利用）。
            UCB1 就是这个「流量分配策略」的经典公式；节点访问次数 = 曝光量，胜场 = 转化数。
          </p>
        </aside>

      </section>

      <!-- 7. MCTS 适用场景 + Negamax -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          MCTS 适用场景与 Negamax 简述
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">什么时候用 MCTS，什么时候用 Minimax</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Minimax + Alpha-Beta</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MCTS</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">需要评估函数吗</td><td class="px-4 py-2 border border-slate-200">需要，评估质量决定棋力</td><td class="px-4 py-2 border border-slate-200">不需要，只要「终局胜负 + 合法走法」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">分支因子</td><td class="px-4 py-2 border border-slate-200">适合中小分支（象棋、黑白棋）</td><td class="px-4 py-2 border border-slate-200">适合大分支（围棋、复杂卡牌）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">时间控制</td><td class="px-4 py-2 border border-slate-200">配合迭代加深可随时停</td><td class="px-4 py-2 border border-slate-200">天然 anytime：给多少模拟次数/时间都能出结果</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">战术精确度</td><td class="px-4 py-2 border border-slate-200">深搜下算杀精确</td><td class="px-4 py-2 border border-slate-200">短板是短战术；需更多模拟或结合策略网络</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内存</td><td class="px-4 py-2 border border-slate-200">深度优先，栈+置换表</td><td class="px-4 py-2 border border-slate-200">保存搜索树，节点多时需裁剪/复用</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          MCTS 的另一大优势是<strong>对随机性/不完全信息友好</strong>：卡牌游戏的抽牌、麻将的不确定手牌，都可以在模拟中随机发牌，统计平均胜率。
          典型应用：围棋（AlphaGo 用策略网络改进 Selection、价值网络改进 Simulation，但骨架仍是 MCTS）、五子棋、战棋、卡牌对战、甚至即时策略游戏的战术层决策。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">Negamax：换个视角写 Minimax</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          零和游戏里「AI 的得分 = 对手得分的相反数」。因此可以统一用<strong>当前行棋方视角</strong>写递归：
          不区分 MAX/MIN 两层，永远取 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">max(-Negamax(子局面))</code>，
          返回值表示「轮到走的这一方能获得多少优势」。Alpha-Beta 窗口也要取反传递：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(-beta, -alpha)</code>。
        </p>
        <div class="mb-4">
          <Code language="text" :code="negamaxSnippet" title="Negamax + Alpha-Beta 伪代码" :hiddenToolbar="true" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Negamax 代码更短、更容易接置换表和 MCTS 式的对称评估，但前提是：<strong>终局效用与评估函数都必须按「当前行棋方」给分</strong>。
          如果把 AI 视角的评估直接塞进 Negamax，符号会错乱——这也是常见错误之一。
        </p>

      </section>

      <!-- 8. 时间限制与异步/帧分摊 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          工程实战：AI 思考时间限制、异步与帧分摊
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里 AI 搜索最忌讳<strong>一口气同步跑完、把主线程卡住</strong>：画面冻结、输入丢失、Godot 甚至弹出「无响应」。
          正确的做法有三板斧：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>时间预算（deadline）</strong>：开始搜索时记下截止时间戳，搜索过程中周期性检查（不要每个节点都调系统时钟，每 1024 个节点查一次即可）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>迭代加深 + 随时可停</strong>：按深度 1→2→3 搜；被时间打断时，丢弃未完成层，保留上一层完整结果，保证总有一个合法落子。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>帧分摊 / 异步</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame)</code> 在每层之间让出一帧；或把纯计算丢进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Task.Run</code> 后台线程，计算完再回到主线程应用落子。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">完整示例：限时迭代加深 AI（Godot C#）</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把前面的井字棋 Alpha-Beta 改成「异步 + 帧间让出 + 截止时间中止」：每个深度之间 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">await</code> 一帧，
          节点计数每 1024 次检查一次时钟；超时则用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_aborted</code> 标志逐层退出。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="timeBoundedAiCode" title="TimeBoundedAI.cs（Godot Node 脚本）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（60 FPS、预算 200ms 下的典型结果）：</p>
        <div class="mb-4">
          <Code language="bash" :code="timeBoundedAiOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：后台线程绝不能碰 Godot 节点 API</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetNode</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">EmitSignal</code>、修改节点属性都只能在主线程执行。
            后台线程只操作纯 C# 数组/棋盘副本，算完用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">await Task.Run(...)</code> 回到主线程再应用结果；
            同时注意取消令牌与异常捕获，避免「线程里的异常把游戏静默搞崩」。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给 AI 留「安全余量」——预算 200ms 实际在 180ms 前停；必须在任何情况下保留一个合法兜底走法（例如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">FirstLegalMove</code>）；界面上显示「思考中…」并允许玩家取消/加速，避免玩家以为游戏卡死。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Alpha-Beta 参数传递错</td><td class="px-4 py-2 border border-slate-200">AI 强度反常、输给明显低级走法</td><td class="px-4 py-2 border border-slate-200">核对 MAX 只更新 alpha、MIN 只更新 beta；递归传最新窗口；Negamax 必须传 -beta, -alpha</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">评估函数符号反向</td><td class="px-4 py-2 border border-slate-200">AI 主动送子、逃避得分，或「帮对手下棋」</td><td class="px-4 py-2 border border-slate-200">固定 AI 正/对手负；用「AI 可一步获胜」的残局单元测试验证符号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MCTS 每步 new 大量节点</td><td class="px-4 py-2 border border-slate-200">GC 卡顿、帧率抖动、内存上涨</td><td class="px-4 py-2 border border-slate-200">复用节点池/数组、复用棋盘副本，避免每轮 LINQ/ToList/new Random</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在主线程长时间阻塞</td><td class="px-4 py-2 border border-slate-200">画面冻结、输入无响应</td><td class="px-4 py-2 border border-slate-200">时间预算 + 迭代加深；帧分摊或纯计算放后台线程</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机模拟未限深度</td><td class="px-4 py-2 border border-slate-200">复杂游戏单次 rollout 极慢甚至死循环</td><td class="px-4 py-2 border border-slate-200">限制 rollout 步数/深度，到达上限用评估函数或平局估值截断</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">置换表 Key 漏掉行棋方/深度</td><td class="px-4 py-2 border border-slate-200">结果随机变差、不同尺寸窗口表现不稳定</td><td class="px-4 py-2 border border-slate-200">Key 含棋盘+行棋方；存 Depth 与 Flag，命中时校验 Depth</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：MCTS 节点分配的隐形爆点</strong><br/>
              每次模拟都 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Node()</code>、克隆棋盘、创建 <code class="bg-amber-100 px-1 rounded text-xs font-mono">List&lt;int&gt;</code>，几千次/帧就会让 GC 疯狂工作。
              实战中可用节点池 + 固定容量数组 + <code class="bg-amber-100 px-1 rounded text-xs font-mono">struct</code>，并在每步结束后回收/重置整棵树；
              另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Random()</code> 千万别写在 Simulate 里——同一时间种子相同，所有模拟会走出完全一样的棋。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：随机模拟也要有终点</strong><br/>
              井字棋最多 9 步，但卡牌/战棋/围棋随机模拟可能几千步甚至因为规则循环不结束。给 rollout 设置<strong>最大步数</strong>（例如 100~200 步），
              超时视为平局或调用轻量启发式评估；否则一次 Simulation 就可能吃掉整个帧预算。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结与速查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          博弈搜索的选型可以浓缩成一句话：<strong>局面小、评估好写 → Minimax + Alpha-Beta；分支巨大、评估难写、时间不固定 → MCTS</strong>。
          两者不是替代关系，很多现代棋类 AI 会同时使用（搜索树里挂评估网络、用 MCTS 组织搜索）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">算法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">关键要点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Minimax</td><td class="px-4 py-2 border border-slate-200">对手总走最坏那步</td><td class="px-4 py-2 border border-slate-200">MAX/MIN 交替，叶子用评估函数，复杂度 O(b^d)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Alpha-Beta</td><td class="px-4 py-2 border border-slate-200">确定无用的分支直接剪掉</td><td class="px-4 py-2 border border-slate-200">α 下界 / β 上界；走法排序 + 迭代加深让剪枝最大化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Transposition Table</td><td class="px-4 py-2 border border-slate-200">同一局面只算一次</td><td class="px-4 py-2 border border-slate-200">Key 含棋盘+行棋方；Exact/Lower/Upper + Depth</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Negamax</td><td class="px-4 py-2 border border-slate-200">用「当前行棋方视角」统一单层递归</td><td class="px-4 py-2 border border-slate-200">子结果取反，窗口传 (-beta, -alpha)</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">MCTS</td><td class="px-4 py-2 border border-slate-200">随机模拟 + 统计选择</td><td class="px-4 py-2 border border-slate-200">Selection/Expansion/Simulation/Backprop + UCT 公式</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先为 AI 写「可复现的残局测试」（AI 能一步胜、必须挡对手一步胜、能识破双杀），再调评估权重和探索常数；
            所有搜索都带时间预算与兜底走法；上线前记录平均节点数、单步耗时和线程占用，别等玩家反馈「卡死」才想起性能。
          </p>
        </aside>

      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-opt-7-dp'" text="← 上一节：游戏中的动态规划" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-overview'" text="下一节：游戏设计模式总览 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "零和博弈模型" },
  { id: "sec-2", name: "Minimax" },
  { id: "sec-3", name: "Alpha-Beta 剪枝" },
  { id: "sec-4", name: "评估函数与排序" },
  { id: "sec-5", name: "置换表 + 井字棋 AI" },
  { id: "sec-6", name: "MCTS 与井字棋实现" },
  { id: "sec-7", name: "适用场景与 Negamax" },
  { id: "sec-8", name: "限时与异步帧分摊" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结与速查" },
]

// 博弈树示意图
const gameTreeDiagram = `                 MAX（AI 行棋）  选 max
          ┌──────────┼──────────┐
       走法 A      走法 B      走法 C
          │          │          │
       MIN（对手）   MIN        MIN     选 min
      ┌───┴───┐    ┌───┴───┐   ...
     +1      0   -1      0
    终局    终局  终局   终局

从叶子往回推：MIN 选较小的孩子，MAX 选较大的孩子；
根节点选出的走法就是 AI 在当前局面要走的那一步。`

// Minimax 递推
const minimaxRecurrence = `终局：V(s) = +WinScore（AI 胜） / -WinScore（AI 负） / 0（平）
深度耗尽：V(s) = Evaluate(s)          // 对 AI 有利为正

MAX 层（AI 走）：V(s) = max over a ∈ A(s)  V(next(s, a))
MIN 层（对手走）：V(s) = min over a ∈ A(s)  V(next(s, a))`

// Minimax 伪代码
const minimaxPseudo = `int Minimax(board, player, depth):
    if CheckWinner(board) == AI:    return +1000 + depth   # 越快赢越好
    if CheckWinner(board) == HUMAN: return -1000 - depth
    if depth == 0 or IsFull(board): return Evaluate(board)
    best = (player == AI) ? -INF : +INF
    for move in LegalMoves(board):
        Make(board, move)
        v = Minimax(board, opponent(player), depth - 1)
        Undo(board, move)
        best = (player == AI) ? max(best, v) : min(best, v)
    return best`

// Alpha-Beta 剪枝示意
const alphaBetaDiagram = `场景：MAX 根节点已经找到一条能保证 +10 的走法（alpha = 10）
      现在探索第二条走法 -> MIN 节点（轮到对手）

  MAX 根 (alpha=10)
    ├── 走法1 => 得分 +10（已知下界）
    └── 走法2 -> MIN 节点，开始枚举对手走法：
          ├── 对手走法 a -> MAX 子节点返回 +6
          │   beta = min(∞, 6) = 6
          └── 此时 alpha(10) >= beta(6) -> 立即剪枝！
              原因：对手在 MIN 节点不会让 MAX 拿到超过 6，
              而 MAX 根已经能保证 10，不会选这条走法2，
              后面的对手走法 b、c... 根本不用搜。`

// Alpha-Beta 核心片段
const alphaBetaCoreSnippet = `// MAX 层（AI）核心；MIN 层把 Math.Max 换成 Math.Min、更新 beta
int best = -INF;
foreach (int move in OrderedMoves(board))
{
    board[move] = Ai;
    int score = AlphaBeta(board, Human, depth - 1, alpha, beta);
    board[move] = 0;
    best = Math.Max(best, score);
    alpha = Math.Max(alpha, best);       // 1. 先更新自己的下界
    if (alpha >= beta) break;            // 2. 再判断是否能剪枝
}
return best;`

// 评估函数模板
const evalFunctionText = `Evaluate(board) =  100 * 子力差
                 +  10 * 位置分差（中心控制、兵的前进、王的安全）
                 +   1 * 机动性差（合法走法数量）

约定：返回值 > 0 表示对 AI 有利，< 0 表示对对手有利。
注意：位置分和机动性权重应远小于子力分，避免 AI 为了「站中心」白送棋子。
井字棋可直接返回：AI 已连成线 +1000、对手连成线 -1000、其他 0（配合终局判断）。`

// TicTacToe Minimax 完整代码
const ticTacToeAiCode = `using Godot;
using System;
using System.Collections.Generic;
public partial class TicTacToeAI : Node
{
    private const int Ai = 1, Human = -1, WinScore = 1000;
    private static readonly int[][] Lines =
    {
        new[] { 0, 1, 2 }, new[] { 3, 4, 5 }, new[] { 6, 7, 8 },
        new[] { 0, 3, 6 }, new[] { 1, 4, 7 }, new[] { 2, 5, 8 },
        new[] { 0, 4, 8 }, new[] { 2, 4, 6 },
    };
    // 走法排序：中心 > 角落 > 边；真实棋类按吃子/历史杀着排序
    private static readonly int[] MoveOrder = { 4, 0, 2, 6, 8, 1, 3, 5, 7 };
    private enum Bound : byte { Exact, Lower, Upper }
    private readonly Dictionary<long, (int Score, Bound Flag, int Depth)> _tt = new();
    public override void _Ready()
    {
        int[] board = new int[9];
        int opening = FindBestMove(board, 9, out int openingScore);
        GD.Print($"空棋盘 AI 首选: {opening}，评估分 {openingScore}");
        board[opening] = Ai;
        board[0] = Human; // 人类占一个角
        int reply = FindBestMove(board, 8, out int replyScore);
        GD.Print($"人类占角后 AI 应手: {reply}，评估分 {replyScore}");
    }
    // 返回 AI 的最佳落子；bestScore 为从 AI 视角看的搜索值
    private int FindBestMove(int[] board, int depth, out int bestScore)
    {
        _tt.Clear(); // 局面已变，清空缓存（实战可用固定容量表/按代清理）
        bestScore = -2000;
        int bestMove = -1, alpha = -2000, beta = 2000;
        foreach (int move in MoveOrder)
        {
            if (board[move] != 0) continue;
            board[move] = Ai;
            int score = AlphaBeta(board, Human, depth - 1, alpha, beta);
            board[move] = 0;
            if (score > bestScore) { bestScore = score; bestMove = move; }
            alpha = Math.Max(alpha, bestScore);
        }
        return bestMove;
    }
    private int AlphaBeta(int[] board, int player, int depth, int alpha, int beta)
    {
        int winner = CheckWinner(board);
        if (winner == Ai) return WinScore + depth;       // 越快赢分越高
        if (winner == Human) return -WinScore - depth;
        if (depth == 0 || Array.IndexOf(board, 0) < 0) return 0; // 和棋
        long key = Hash(board, player);
        int alphaOrig = alpha;
        if (_tt.TryGetValue(key, out var hit) && hit.Depth >= depth)
        {
            if (hit.Flag == Bound.Exact) return hit.Score;
            if (hit.Flag == Bound.Lower) alpha = Math.Max(alpha, hit.Score);
            else beta = Math.Min(beta, hit.Score);
            if (alpha >= beta) return hit.Score;
        }
        int best;
        if (player == Ai) // MAX 层
        {
            best = -2000;
            foreach (int move in MoveOrder)
            {
                if (board[move] != 0) continue;
                board[move] = Ai;
                best = Math.Max(best, AlphaBeta(board, Human, depth - 1, alpha, beta));
                board[move] = 0;
                alpha = Math.Max(alpha, best);
                if (alpha >= beta) break; // β 剪枝：对手不会走这条
            }
        }
        else // MIN 层
        {
            best = 2000;
            foreach (int move in MoveOrder)
            {
                if (board[move] != 0) continue;
                board[move] = Human;
                best = Math.Min(best, AlphaBeta(board, Ai, depth - 1, alpha, beta));
                board[move] = 0;
                beta = Math.Min(beta, best);
                if (alpha >= beta) break; // α 剪枝：我方不会走这条
            }
        }
        Bound flag = best <= alphaOrig ? Bound.Upper
                   : best >= beta ? Bound.Lower : Bound.Exact;
        _tt[key] = (best, flag, depth);
        return best;
    }
    // 把棋盘和行棋方压成一个 long 键（教学简化；真实棋盘用 Zobrist 哈希）
    private static long Hash(int[] board, int player)
    {
        long h = player == Ai ? 1L : 2L;
        for (int i = 0; i < 9; i++) h = h * 3 + (board[i] + 1);
        return h;
    }
    private static int CheckWinner(int[] b)
    {
        foreach (int[] line in Lines)
        {
            int v = b[line[0]];
            if (v != 0 && v == b[line[1]] && v == b[line[2]]) return v;
        }
        return 0;
    }
}`

const ticTacToeAiOutput = `空棋盘 AI 首选: 4，评估分 0
人类占角后 AI 应手: 2，评估分 0`

// UCT 公式
const uctFormula = `在每个节点（轮到某一方走），对每个已扩展子节点 i 计算：

                 Q_i          ┌──────────
UCT(i) =  ─────────  +  C * √ │ ln(N) / n_i
                  n_i         └──────────

  n_i : 子节点 i 被访问（模拟经过）的次数
  Q_i : 子节点 i 的胜场总和（按走到 i 的那一方视角，归一化到 [0,1]）
  N   : 父节点当前总访问次数
  C   : 探索常数，常取 √2 ≈ 1.414；越大越探索，越小越利用

选择 UCT 值最大的子节点继续下行。注意：根节点最终通常选「访问次数最多」的子节点。`

// MCTS 完整代码
const mctsCode = `using Godot;
using System;
using System.Collections.Generic;
public partial class TicTacToeMcts : Node
{
    private const int Ai = 1, Human = -1;
    private const double Exploration = 1.414; // 探索常数 C（√2）
    private static readonly int[][] Lines =
    {
        new[] { 0, 1, 2 }, new[] { 3, 4, 5 }, new[] { 6, 7, 8 },
        new[] { 0, 3, 6 }, new[] { 1, 4, 7 }, new[] { 2, 5, 8 },
        new[] { 0, 4, 8 }, new[] { 2, 4, 6 },
    };
    private readonly Random _rng = new Random(42);
    private class Node
    {
        public int[] Board = Array.Empty<int>();
        public int PlayerToMove;       // 轮到谁走：Ai=1 / Human=-1
        public int Move = -1;          // 从父节点走到这里的落子
        public Node Parent;
        public List<Node> Children = new();
        public List<int> UntriedMoves = new();
        public int Visits;
        public float Wins;             // 按「走这一步的一方」视角归一化到 [0,1]
    }
    public override void _Ready()
    {
        int[] board = new int[9];
        Node best = Search(board, 2000);
        GD.Print($"MCTS（2000 次模拟）空棋盘首选: {best.Move}");
        board[best.Move] = Ai;
        board[best.Move == 0 ? 2 : 0] = Human;
        Node reply = Search(board, 2000);
        GD.Print($"人类占角后 MCTS 应手: {reply.Move}");
    }
    private Node Search(int[] rootBoard, int iterations)
    {
        var root = new Node
        {
            Board = (int[])rootBoard.Clone(),
            PlayerToMove = Ai,
            UntriedMoves = LegalMoves(rootBoard),
        };
        for (int i = 0; i < iterations; i++)
        {
            Node node = root;
            int[] board = (int[])node.Board.Clone();
            // 1. Selection：沿 UCT 最优子节点下行，直到有未扩展走法或终局
            while (!IsTerminal(board) && node.UntriedMoves.Count == 0)
            {
                node = UctSelect(node.Children, node.Visits);
                board = (int[])node.Board.Clone();
            }
            // 2. Expansion：取一个未尝试走法生成新子节点
            if (!IsTerminal(board))
            {
                int move = node.UntriedMoves[^1];
                node.UntriedMoves.RemoveAt(node.UntriedMoves.Count - 1);
                board[move] = node.PlayerToMove;
                var child = new Node
                {
                    Board = board,
                    PlayerToMove = -node.PlayerToMove,
                    Move = move,
                    Parent = node,
                    UntriedMoves = LegalMoves(board),
                };
                node.Children.Add(child);
                node = child;
            }
            // 3. Simulation：随机下到终局，返回 AI 视角结果（1 / 0 / -1）
            float result = Simulate(node.Board, node.PlayerToMove);
            // 4. Backpropagation：沿父链回传
            for (Node p = node; p != null; p = p.Parent)
            {
                p.Visits++;
                if (p.Parent != null)
                {
                    // 节点按「把棋子走到 p 的那一方」统计 = 父节点行棋方
                    bool moverIsAi = -p.PlayerToMove == Ai;
                    float value = moverIsAi ? result : -result;
                    p.Wins += (value + 1f) * 0.5f; // -1/0/1 -> 0/0.5/1
                }
            }
        }
        // 选访问次数最多的子节点（比单看胜率更稳定）
        Node best = null;
        foreach (Node child in root.Children)
            if (best == null || child.Visits > best.Visits) best = child;
        return best;
    }
    private static Node UctSelect(List<Node> children, int parentVisits)
    {
        double logN = Math.Log(parentVisits), bestScore = double.NegativeInfinity;
        Node best = null;
        foreach (Node c in children)
        {
            double exploit = c.Wins / c.Visits;                        // 利用：当前胜率
            double explore = Exploration * Math.Sqrt(logN / c.Visits); // 探索：少访问加分
            double score = exploit + explore;
            if (score > bestScore) { bestScore = score; best = c; }
        }
        return best;
    }
    private float Simulate(int[] board, int playerToMove)
    {
        int[] b = (int[])board.Clone();
        List<int> empty = LegalMoves(b);
        int player = playerToMove;
        while (empty.Count > 0)
        {
            int move = empty[_rng.Next(empty.Count)];
            b[move] = player;
            empty.Remove(move);
            int winner = Winner(b);
            if (winner != 0) return winner == Ai ? 1f : -1f;
            player = -player;
        }
        return 0f; // 下满未分胜负 = 和棋
    }
    private static List<int> LegalMoves(int[] b)
    {
        var moves = new List<int>();
        for (int i = 0; i < 9; i++) if (b[i] == 0) moves.Add(i);
        return moves;
    }
    private static bool IsTerminal(int[] b)
    {
        if (Winner(b) != 0) return true;
        foreach (int cell in b) if (cell == 0) return false;
        return true;
    }
    private static int Winner(int[] b)
    {
        foreach (int[] line in Lines)
        {
            int v = b[line[0]];
            if (v != 0 && v == b[line[1]] && v == b[line[2]]) return v;
        }
        return 0;
    }
}`

const mctsOutput = `MCTS（2000 次模拟）空棋盘首选: 4
人类占角后 MCTS 应手: 2`

// Negamax 伪代码
const negamaxSnippet = `// 返回值从「当前行棋方」视角给分，越大越好
int Negamax(board, player, depth, alpha, beta):
    if terminal: return UtilityForPlayer(board, player)   # 赢 +1 / 输 -1
    if depth == 0: return EvaluateForPlayer(board, player) # 同样按当前行棋方
    best = -INF
    for move in LegalMoves(board):
        Make(board, move)
        # 子局面轮到对手：取反分数，窗口取反并交换
        score = -Negamax(board, opponent(player), depth - 1, -beta, -alpha)
        Undo(board, move)
        best = max(best, score)
        alpha = max(alpha, best)
        if alpha >= beta: break
    return best`

// 限时迭代加深完整代码
const timeBoundedAiCode = `using Godot;
using System;
using System.Threading.Tasks;
public partial class TimeBoundedAI : Node
{
    private const int Ai = 1, Human = -1, WinScore = 1000;
    [Export] public int ThinkingBudgetMs { get; set; } = 200;
    private static readonly int[][] Lines =
    {
        new[] { 0, 1, 2 }, new[] { 3, 4, 5 }, new[] { 6, 7, 8 },
        new[] { 0, 3, 6 }, new[] { 1, 4, 7 }, new[] { 2, 5, 8 },
        new[] { 0, 4, 8 }, new[] { 2, 4, 6 },
    };
    private static readonly int[] MoveOrder = { 4, 0, 2, 6, 8, 1, 3, 5, 7 };
    private ulong _deadlineMs;
    private int _nodes, _reachedDepth;
    private bool _aborted;
    public override void _Ready() => _ = RunSearchAsync(new int[9]);
    private async Task RunSearchAsync(int[] board)
    {
        int move = await ThinkAsync(board);
        GD.Print($"最终落子: {move}（完成到深度 {_reachedDepth}）");
    }
    private async Task<int> ThinkAsync(int[] board)
    {
        _deadlineMs = Time.GetTicksMsec() + (ulong)ThinkingBudgetMs;
        _nodes = 0;
        _reachedDepth = 0;
        int bestMove = FirstLegalMove(board); // 兜底：任何情况下都有合法走法
        for (int depth = 1; depth <= 9; depth++)
        {
            _aborted = false;
            if (!SearchRoot(board, depth, out int move, out int score))
            {
                GD.Print($"[AI] 深度 {depth} 在预算内未完成，丢弃结果");
                break;
            }
            bestMove = move;
            _reachedDepth = depth;
            GD.Print($"[AI] 完成深度 {depth}: 落子 {move}，分值 {score}");
            if (score > 900) break; // 已确认必胜，不必再深搜
            if (Time.GetTicksMsec() >= _deadlineMs) break;
            // 让出一帧：主线程继续渲染和响应输入，下一帧再搜更深一层
            await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
        }
        return bestMove;
    }
    private bool SearchRoot(int[] board, int depth, out int bestMove, out int bestScore)
    {
        bestMove = -1;
        bestScore = int.MinValue;
        int alpha = -2000;
        foreach (int move in MoveOrder)
        {
            if (board[move] != 0) continue;
            board[move] = Ai;
            int score = AlphaBeta(board, Human, depth - 1, alpha, 2000);
            board[move] = 0;
            if (_aborted) return false;
            if (score > bestScore) { bestScore = score; bestMove = move; }
            alpha = Math.Max(alpha, bestScore);
        }
        return true;
    }
    private int AlphaBeta(int[] board, int player, int depth, int alpha, int beta)
    {
        if (_aborted) return 0;
        _nodes++;
        // 每 1024 个节点检查一次时钟，避免频繁系统调用拖慢搜索
        if ((_nodes & 1023) == 0 && Time.GetTicksMsec() > _deadlineMs)
        {
            _aborted = true;
            return 0;
        }
        int winner = CheckWinner(board);
        if (winner == Ai) return WinScore + depth;
        if (winner == Human) return -WinScore - depth;
        if (depth == 0 || Array.IndexOf(board, 0) < 0) return 0;
        if (player == Ai)
        {
            int best = -2000;
            foreach (int move in MoveOrder)
            {
                if (board[move] != 0) continue;
                board[move] = Ai;
                int score = AlphaBeta(board, Human, depth - 1, alpha, beta);
                board[move] = 0;
                if (_aborted) return 0;
                best = Math.Max(best, score);
                alpha = Math.Max(alpha, best);
                if (alpha >= beta) break;
            }
            return best;
        }
        else
        {
            int best = 2000;
            foreach (int move in MoveOrder)
            {
                if (board[move] != 0) continue;
                board[move] = Human;
                int score = AlphaBeta(board, Ai, depth - 1, alpha, beta);
                board[move] = 0;
                if (_aborted) return 0;
                best = Math.Min(best, score);
                beta = Math.Min(beta, best);
                if (alpha >= beta) break;
            }
            return best;
        }
    }
    private static int FirstLegalMove(int[] board)
    {
        foreach (int move in MoveOrder) if (board[move] == 0) return move;
        return -1;
    }
    private static int CheckWinner(int[] b)
    {
        foreach (int[] line in Lines)
        {
            int v = b[line[0]];
            if (v != 0 && v == b[line[1]] && v == b[line[2]]) return v;
        }
        return 0;
    }
}`

const timeBoundedAiOutput = `[AI] 完成深度 1: 落子 4，分值 0
[AI] 完成深度 2: 落子 4，分值 0
[AI] 完成深度 3: 落子 4，分值 0
[AI] 完成深度 4: 落子 4，分值 0
[AI] 完成深度 5: 落子 4，分值 0
[AI] 完成深度 6: 落子 4，分值 0
[AI] 完成深度 7: 落子 4，分值 0
[AI] 完成深度 8: 落子 4，分值 0
[AI] 完成深度 9: 落子 4，分值 0
最终落子: 4（完成到深度 9）`

</script>

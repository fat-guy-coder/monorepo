<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">战斗随机：暴击闪避、PRD 伪随机分布与伤害浮动</h1>
          <p class="text-sm text-slate-500 mt-1">纯随机为什么手感差？用 Warcraft 3 风格 PRD 驯服连败连胜，并让每一场战斗可复现</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 6/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 纯随机暴击为什么手感差 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          纯随机暴击为什么「手感差」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最常见的战斗随机写法是每次攻击掷一次独立骰子：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if (rng.NextDouble() &lt; 0.25) crit = true;</code>。
          从数学上看它非常「公平」——长期暴击率精确等于 25%；但从<strong>玩家体验</strong>上看，独立同分布（i.i.d.）的随机有一个致命弱点：
          <strong>极端连串一定会发生</strong>。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          以 25% 暴击率为例，计算「连续 N 次不暴击」的概率（每次不暴击概率 0.75）：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">连续不暴击次数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯随机概率</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">玩家感受</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">5 次</td><td class="px-4 py-2 border border-slate-200 font-mono">0.75⁵ ≈ 23.7%</td><td class="px-4 py-2 border border-slate-200">几乎每 4 场战斗就遇到一次</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">10 次</td><td class="px-4 py-2 border border-slate-200 font-mono">0.75¹⁰ ≈ 5.6%</td><td class="px-4 py-2 border border-slate-200">「这暴击率是假的吧？」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">20 次</td><td class="px-4 py-2 border border-slate-200 font-mono">0.75²⁰ ≈ 0.32%</td><td class="px-4 py-2 border border-slate-200">每 300 场必有人摔键盘</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">连续暴击 5 次</td><td class="px-4 py-2 border border-slate-200 font-mono">0.25⁵ ≈ 0.1%</td><td class="px-4 py-2 border border-slate-200">Boss 一下秒人，玩家觉得「作弊」</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          玩家对概率的感知不是「长期均值」，而是<strong>最近的体验</strong>。连续几次没暴击就会怀疑数值系统；被敌人连续暴击就会觉得不公平。
          游戏设计上常用的解法有两种：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>伪随机分布（PRD, Pseudo-Random Distribution）</strong>：每次失败后下一次成功的概率递增，成功后重置。长期平均仍是名义概率 p，但极大压缩了「长连败 / 长连胜」的尾部。Warcraft 3、Dota 2 的暴击/闪避/眩晕都用了它。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>保底 / 计数触发</strong>：强制「最多 N 次必出一次」，简单粗暴但可能出现「卡保底」的节奏感（前 N-1 次几乎等于白给，第 N 次必出）。PRD 的曲线更平滑自然。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            纯随机暴击就像每次按钮点击都跑一遍 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random() &lt; 0.25</code>；PRD 则像手游抽卡的「保底机制」或 UI 库里的指数退避重试——
            <strong>失败会累积「好运值」</strong>，下一次更容易成功。抽卡页面会显示「再抽 N 次必出」，PRD 把这个思想平滑成了连续曲线。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 后端写重试/限流时也是同一种思路：固定 25% 成功率的重试在压力下会出现长串失败，于是引入<strong>指数退避 + 抖动</strong>（失败次数越多，下次等待/成功权重越大）；
            而 PRD 可看作「带状态的概率调度器」——把连击计数器当成状态机保存。测试里用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.New(rand.NewSource(seed))</code> 固定种子复现同一串骰子，和战斗回放完全同构。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            抓娃娃机：如果每次都独立按 5% 概率出奖，有人连抓 50 次空手而归；如果老板设置「连续抓不到，爪力逐次调大」，长期平均出货率还是 5%，
            但几乎没有玩家会连空几十次。PRD 就是给随机数装了一个「越挫越勇」的调节器。
          </p>
        </aside>
      </section>

      <!-- 2. 战斗判定流水线 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          战斗判定流水线：闪避、格挡与必中的顺序
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一次攻击往往同时涉及命中、闪避、格挡、暴击、伤害浮动。把这些判定<strong>顺序固定</strong>下来，比「每个都独立 roll 一下」重要得多：
          顺序决定了「闪避的攻击会不会推进暴击 PRD 计数」「格挡的伤害能不能暴击」等所有边界行为，也方便联机同步和数值平衡。
        </p>

        <div class="mb-4">
          <Code language="text" :code="pipelineDiagram" title="🧭 一次攻击的推荐判定顺序" :hiddenToolbar="true" />
        </div>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>必中标记（Guaranteed Hit）</strong>：若技能为必中，直接跳过「命中率 × 闪避」与「格挡」判定。必中不是「命中率 +100%」，而是<strong>短路</strong>后续闪避逻辑，否则「必中」和「100% 闪避」会互相打架。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>命中 / 闪避合成一次判定</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">hit = Accuracy × (1 - Evade)</code>，只掷一次骰子。不要先单独判 Accuracy 再单独判 Evade——那会让实际命中率变成乘积，且难以解释。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>格挡（Block）</strong>：命中后再判格挡，成功则乘一个减伤系数（如 ×0.5）。多个格挡来源用<strong>乘法叠加并设上限</strong>（例如最多减 80%），不要各自独立掷骰。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>暴击（Crit）</strong>：只在<strong>确认命中后</strong>才调用 PRD 判定。闪避掉的攻击不应推进暴击的失败计数，否则 PRD 的长期暴击率会被闪避率稀释。暴击/格挡无先后数值冲突（都是乘算），但顺序固定后日志与回放可复现。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <span class="text-slate-600"><strong>伤害浮动与取整</strong>：浮点乘算完成后再统一四舍五入并保底 1 点伤害。顺序建议：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">基础伤害 × 浮动 × 暴击倍率 × 格挡系数</code>。</span>
          </li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">叠不叠加</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">推荐做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">命中 + 闪避</td><td class="px-4 py-2 border border-slate-200">Roll 命中 90%，再 Roll 闪避 20% → 实际命中 72%</td><td class="px-4 py-2 border border-slate-200">合成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">0.9 × 0.8 = 0.72</code> 只 Roll 一次，数值一眼可算</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">双闪避词条</td><td class="px-4 py-2 border border-slate-200">20% 闪避 ×2 各 Roll 一次 = 36%</td><td class="px-4 py-2 border border-slate-200">按乘法合成混淆，明确显示「总闪避 36%（上限 60%）」</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">必中</td><td class="px-4 py-2 border border-slate-200">仍走闪避判定，只是把命中率加到 100%</td><td class="px-4 py-2 border border-slate-200">短路跳过闪避与格挡流程，结果确定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">暴击 PRD</td><td class="px-4 py-2 border border-slate-200">每次「发起攻击」就 Roll，包括被闪避的</td><td class="px-4 py-2 border border-slate-200">命中后才 Roll，暴击率不被闪避率稀释</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：连续独立判定会偷偷改变概率</strong><br/>
            每多一层独立判定，整体结果就多乘一次概率。三个来源各 20% 闪避，如果各 Roll 一次，实际闪避率是
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">1 - 0.8³ = 48.8%</code>，而不是设计表里的 20% 或 60%。
            更隐蔽的是「格挡 + 减伤 + 护盾」层层 Roll，最后 Boss 伤害趋近于 0。解决办法：<strong>合成一个最终概率，或固定乘法公式 + 上限</strong>，并在 UI 上展示真实值。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：多段攻击怎么共享 PRD 状态？</strong><br/>
            三连击技能有两种设计：<strong>整段技能 Roll 一次暴击</strong>（三下全暴击/全不暴击，节奏稳定）或<strong>每段独立 Roll</strong>（共享同一个 PRD 连击计数器，命中段数递增）。
            两种都合理，但必须事先约定并写进技能配置；如果每段新建一个 <code class="bg-amber-100 px-1 rounded text-xs font-mono">PrdChance</code>，PRD 就退化成纯随机了。
          </p>
        </aside>
      </section>

      <!-- 3. PRD 原理 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          Warcraft 3 风格 PRD：连败补偿的伪随机分布
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          PRD 的核心只有一个公式：设名义概率为 <strong>p</strong>（长期平均触发率，玩家面板上写的 25%），存在一个常数 <strong>C</strong>，
          第 n 次连续判定时的实际概率为：
        </p>

        <div class="mb-4">
          <Code language="text" :code="prdFormula" title="📐 PRD 公式" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>n 是「距上次触发后的第几次」</strong>：触发成功后 n 重置为 1（即下次判定概率回到 C）；失败则 n 递增 1。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>C 由 p 决定</strong>：让「触发一次所需的期望判定次数」等于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1 / p</code>。因为概率随 n 线性上升，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">C</code> 远小于 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">p</code>（例如 p=25% 时 C≈8.47%）。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>上限截断为 1</strong>：当 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">C × n ≥ 1</code> 时必定触发。例如 p=25% 时，最迟第 12 次必出（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0.084744 × 12 ≈ 1.017</code>），几乎没有无限连败。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>长期均值保持 p</strong>：补偿的是节奏分布，不是总伤害。1000 次攻击的总暴击数仍围绕 25% 波动。</span>
          </li>
        </ul>

        <p class="text-slate-600 mb-2 leading-relaxed">
          下面是社区长期使用、与 Warcraft 3 同源的标准常数表（节选常用档位，完整表可以按第 6 节的校准方法算任意 p）：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">名义概率 p</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常数 C（首次概率）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">第 2 次</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">第 3 次</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">第 4 次</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">5%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.003802</td><td class="px-4 py-2 border border-slate-200 font-mono">0.76%</td><td class="px-4 py-2 border border-slate-200 font-mono">1.14%</td><td class="px-4 py-2 border border-slate-200 font-mono">1.52%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">10%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.014746</td><td class="px-4 py-2 border border-slate-200 font-mono">2.95%</td><td class="px-4 py-2 border border-slate-200 font-mono">4.42%</td><td class="px-4 py-2 border border-slate-200 font-mono">5.90%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">15%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.032221</td><td class="px-4 py-2 border border-slate-200 font-mono">6.44%</td><td class="px-4 py-2 border border-slate-200 font-mono">9.67%</td><td class="px-4 py-2 border border-slate-200 font-mono">12.89%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">20%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.055705</td><td class="px-4 py-2 border border-slate-200 font-mono">11.14%</td><td class="px-4 py-2 border border-slate-200 font-mono">16.71%</td><td class="px-4 py-2 border border-slate-200 font-mono">22.28%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">25%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.084744</td><td class="px-4 py-2 border border-slate-200 font-mono">16.95%</td><td class="px-4 py-2 border border-slate-200 font-mono">25.42%</td><td class="px-4 py-2 border border-slate-200 font-mono">33.90%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">30%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.118933</td><td class="px-4 py-2 border border-slate-200 font-mono">23.79%</td><td class="px-4 py-2 border border-slate-200 font-mono">35.68%</td><td class="px-4 py-2 border border-slate-200 font-mono">47.57%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">50%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.302103</td><td class="px-4 py-2 border border-slate-200 font-mono">60.42%</td><td class="px-4 py-2 border border-slate-200 font-mono">90.63%</td><td class="px-4 py-2 border border-slate-200 font-mono">100%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">75%</td><td class="px-4 py-2 border border-slate-200 font-mono">0.602727</td><td class="px-4 py-2 border border-slate-200 font-mono">100%</td><td class="px-4 py-2 border border-slate-200 font-mono">100%</td><td class="px-4 py-2 border border-slate-200 font-mono">100%</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>经验近似</strong>：网上常见 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">C ≈ p × 0.05</code> 的粗略估计（p 用 0~1 的小数，如 0.05 → 0.0025）。
          它在低概率区间（5%~10%）量级接近，但对 p = 50% 会给出 2.5%（正确值约 30.2%），误差巨大。
          <strong>生产环境请用完整常数表或运行时校准</strong>，不要用这个近似拍脑袋。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>PRD 不是「伪随机数生成器（PRNG）」。PRNG 是 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Random</code> 产出伪随机序列的算法；
            PRD 是<strong>在随机数之上做概率调制</strong>的分布设计。两者可以叠加：用固定种子的 PRNG 驱动 PRD 判定，既有手感又可复现。
          </p>
        </aside>
      </section>

      <!-- 4. 实战一 PRD 判定类 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战一：PRD 判定类（常数表 + 插值 + 连击计数）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面把 PRD 封装成可复用的类。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PrdTable.Lookup</code> 做查表 + 线性插值，支持任意名义概率；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PrdChance.Roll</code> 维护一个失败连击数，成功后清零。整个文件可直接
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">dotnet run</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="prdClassCode" title="PrdChance.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          关键点解读：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_c * (_failStreak + 1)</code></strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_failStreak</code> 是「已经失败了几次」，所以本次是第 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_failStreak + 1</code> 次；失败后自增，成功后归零。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.Min(1.0, ...)</code></strong>：概率封顶 100%，否则 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextDouble() &lt; 1.2</code> 永远为真倒是没问题，但显式截断更清晰。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>线性插值</strong>：配置里如果填了 22% 这种表里没有的值，按前后档位线性混合常数 C。若项目只允许离散档位，可去掉插值直接取最近值。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PrdChance</code> 实例只服务一个判定上下文</strong>（某个攻击者的某个技能/目标），不要全局共享（详见第 8 节）。</span>
          </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把 PRD 概率配置和 PRD 状态分开：概率表是<strong>静态数据</strong>（可从 JSON/配置读取），
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_failStreak</code> 是<strong>运行时状态</strong>（随战斗存档/回放快照保存）。
            状态单独暴露 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">FailStreak</code> 的 getter/恢复方法，联机断线重连和战斗回放才能做到字节级一致。
          </p>
        </aside>
      </section>

      <!-- 5. 实战二 伤害计算 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战二：伤害计算——浮动 ±10%、暴击倍率与格挡
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把第 2 节的流水线写成完整可运行代码：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CombatResolver</code> 持有带种子的 RNG 与一个暴击 PRD 实例，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResolveDamage</code> 按固定顺序处理：必中短路 → 命中/闪避 → 格挡 → 暴击 → 浮动 → 取整。
          伤害浮动用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextDouble() * 2 - 1</code> 映射到 [-1, 1]，再乘浮动幅度，全程使用浮点。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="damageCalcCode" title="CombatResolver.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          运行输出类似（具体数字由 seed 2024 决定，每次运行完全一致）：
        </p>

        <div class="mb-4">
          <Code language="bash" :code="damageCalcOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          几个设计细节：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>浮动公式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1.0 + (rng.NextDouble() * 2 - 1) * Variance</code>。当 Variance = 0.10 时，倍率均匀分布在 [0.9, 1.1]，均值 1.0，不会系统性偏高或偏低。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>乘算顺序可交换但取整不可逆</strong>：暴击、格挡、浮动全是乘法，先后不影响实数结果；但从 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">double</code> 取整到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 只能做一次，所以所有倍率算完再统一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.Round(..., MidpointRounding.AwayFromZero)</code> 并保底 1。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>暴击倍率</strong>：常见 1.5×（克制型）或 2.0×（高爆发型）。如果是「暴击伤害 +50%」词条，则是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CritMultiplier += 0.5</code>，不要把 +50% 直接当倍率 0.5 用。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>概率全部用 0~1 小数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Accuracy = 0.95</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EvadeChance = 0.10</code>。如果策划表写的是 95 / 10，在配置加载层就除以 100 并校验范围，别留到战斗中。</span>
          </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：伤害浮动别用整数除法</strong><br/>
            典型错误：<code class="bg-amber-100 px-1 rounded text-xs font-mono">int delta = rng.Next(-10, 11) / 100;</code> —— 整数相除结果恒为 0，浮动直接失效；
            或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">damage * (100 + rng.Next(-10, 11)) / 100</code> 虽然能用，但每一步都截断，低伤害时会出现大量 0 或重复值。
            正确做法：先用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">double</code> 算完整倍率，最后一次取整。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这套流水线很像前端表单校验：<strong>短路优先</strong>（必中先 return）、<strong>单一真相源</strong>（只算一次 hitChance，不在模板里重复算），
            浮点处理则像金额计算——JS 里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.round(price * 1.1)</code> 也是一次取整，而不是每步 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.floor</code>。
          </p>
        </aside>
      </section>

      <!-- 6. 实战三 模拟统计验证 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战三：模拟统计与 PRD 校准——用数据证明手感
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数值改动不能只靠「感觉」。写完 PRD 后至少验证三件事：
          <strong>长期触发率是否等于名义概率 p</strong>、<strong>最长连空是否显著缩短</strong>、<strong>常数 C 是否正确</strong>。
          下面程序用解析公式计算期望触发间隔，并用二分查找校准任意 p 对应的 C，最后用 100 万次蒙特卡洛对比纯随机与 PRD。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="simulationCode" title="PrdCalibrator.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          运行输出（数值随平台浮点略有末位差异）：
        </p>

        <div class="mb-4">
          <Code language="bash" :code="simulationOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>校准公式推导</strong>：第 n 次才触发的概率是「前 n-1 次都失败 × 第 n 次成功」，
          期望判定次数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">E = Σ n × P(第 n 次成功)</code>。
          令 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">E = 1 / p</code>，由于 E 随 C 单调递减，用二分查找即可在 60 次迭代内得到高精度 C。
          本项目可以离线跑一次，把 [p, C] 结果导成 JSON 表发布，运行时只查表不校准。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>验证 PRD 时别只看「总暴击率」——纯随机和 PRD 的长期均值都是 25%，
            区别在于分布尾部。<strong>重点观测指标</strong>：最大连续未暴击次数、连续未暴击次数的 95 分位、连续暴击段长度。
            建议做成自动化单测：固定 seed、跑 10 万次，断言平均率在 p ± 1% 内、最长连空小于设计上限。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这就像 Go 里的基准测试 <code class="bg-teal-100 px-1 rounded text-xs font-mono">BenchmarkXxx</code> 或压测：改完算法后用固定 seed 跑大样本，
            用统计指标替代直觉。线上灰度也可以先让服务器回放历史战斗日志，对比新旧 PRD 下的伤害分布，再扩大流量。
          </p>
        </aside>
      </section>

      <!-- 7. 随机种子与可复现战斗 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          随机种子与可复现战斗（联机 / 回放 / 观战）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          战斗随机有一个硬约束：<strong>同一场战斗必须可复现</strong>。联机同步（帧同步/指令同步）、战斗回放、观战、客服查 Bug、反外挂校验都依赖这一点。
          可复现 = 确定性输入 + 确定性 RNG + 完整状态快照。
        </p>

        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>每场战斗一颗种子</strong>：开局生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed</code> 并写进战斗记录；所有战斗随机（命中、格挡、暴击、浮动）只用这一颗 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random</code>。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>禁止混用全局随机源</strong>：不要一边用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Random</code>，一边调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.RandRange</code> / 引擎全局随机 / 特效随机——后者调用次数受帧率和渲染影响，无法回放。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>随机调用次数与业务事件绑定</strong>：只根据「技能结算」等逻辑事件调用 RNG，不在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Process</code> 每帧里抠随机数，否则掉帧/暂停都会改变后续序列。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>保存 PRD 状态</strong>：纯 RNG 的种子只决定「下一步随机数」，已经累计的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_failStreak</code> 是额外状态。断线重连/中途存档必须把它一起序列化。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <span class="text-slate-600"><strong>记录算法版本</strong>：存档里写入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">battleVersion</code>。以后改了判定顺序或常数表，旧录像仍按旧版本回放，别让更新把历史回放全弄崩。</span>
          </li>
        </ol>

        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot C# 中的落地示例：继承 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 的战斗记录节点，集中管理种子、PRD 与日志，
          并提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">VerifyReplay</code> 校验。下面假定 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PrdChance</code> 来自第 4 节：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotReplayCode" title="BattleRecorder.cs（Godot）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          联机模式下的典型协作方式（权威服务器或帧同步都适用）：
        </p>

        <div class="mb-4">
          <Code language="text" :code="multiplayerFlow" title="🌐 可复现战斗的联机流程" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：跨运行时/跨版本别盲信 <code class="bg-amber-100 px-1 rounded text-xs font-mono">System.Random(seed)</code></strong><br/>
            .NET 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">new Random(seed)</code> 在同一个运行时版本内是确定的，但 .NET 6 曾调整过默认随机实现，
            不同引擎版本（Mono/.NET 8/.NET 9）也没有跨版本兼容承诺。长期存档/跨平台联机建议<strong>自带极简 PRNG</strong>（如 xorshift64* / PCG32），
            十几行代码，所有平台逐位一致；或者在存档中记录算法与版本并在服务端统一结算。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>用「动作日志 + 种子」回放而不是录视频：日志只存玩家输入（时间戳、操作类型、目标 ID），
            回放时用同一种子重跑战斗逻辑并校验关键帧哈希。日志小、可快进、可切视角，还能直接用于服务器反作弊复核。
          </p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          战斗随机的问题往往不是「算错了」，而是「状态放错了地方」或「概率单位不统一」。下面四个坑几乎每个项目都踩过：
        </p>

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
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">PRD 状态未按攻击者 / 技能 / 目标区分</td>
                <td class="px-4 py-2 border border-slate-200">玩家 A 的普攻未暴击会「垫」高玩家 B 或另一技能的暴击率；切目标后连败计数莫名继承；存档只存一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">failStreak</code> 导致回放不一致</td>
                <td class="px-4 py-2 border border-slate-200">按业务定义 key：常见是 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(attackerId, skillId)</code> 或 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(attackerId, targetId, skillId)</code>，用字典管理并随存档序列化</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概率单位混淆 0~1 vs 0~100</td>
                <td class="px-4 py-2 border border-slate-200">策划表填 25（表示 25%），代码直接 <code class="bg-slate-100 px-1 rounded text-xs font-mono">rng.NextDouble() &lt; 25</code> → 100% 暴击；或表填 0.25 但被除以 100 → 0.25% 永远不暴击</td>
                <td class="px-4 py-2 border border-slate-200">内部统一 0~1，配置边界显式转换 + 断言 <code class="bg-slate-100 px-1 rounded text-xs font-mono">0 ≤ p ≤ 1</code>；字段名写清 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Percent</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Chance</code> 并写单元测试</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">伤害浮动用整数除法</td>
                <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">rng.Next(-10, 11) / 100</code> 恒为 0；或每步取整导致低伤害只出现 1、2 两个值</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">double</code> 做 <code class="bg-slate-100 px-1 rounded text-xs font-mono">(NextDouble()*2-1)*Variance</code>，所有乘法结束后一次取整</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">连续判定叠加导致概率失真</td>
                <td class="px-4 py-2 border border-slate-200">命中、闪避、格挡、减伤各自独立 roll，实际坦度远超面板；必中技能仍被闪避；被闪避的攻击推进了暴击 PRD 计数</td>
                <td class="px-4 py-2 border border-slate-200">固定判定流水线，能合成概率的合成、能乘算的乘算并设上限；必中短路；暴击只在命中后 Roll</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别在表现层再抽随机</strong><br/>
            伤害飘字、命中特效、音效随机播放如果共用战斗 RNG，会让随机序列随特效数量漂移，回放直接错位；
            如果只想「看起来随机」，给表现层用独立的、不参与战斗结算的随机源（甚至用确定性哈希如 <code class="bg-amber-100 px-1 rounded text-xs font-mono">animHash + 次数</code>）。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：PRD 的「长期 25%」要说明白</strong><br/>
            玩家面板显示的 25% 是 PRD 的长期均值，不是每次攻击的概率。社区里常见的「暴击率暗改」争议，部分就源于玩家用 50 次样本去心算独立概率。
            如果是竞技向游戏，可以在设置/教程中说明使用了伪随机分布，或直接公开机制（Dota 2 就是这样做的）。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这几个错误在前端也似曾相识：单位混淆像把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">0.25</code> 当百分比传给 CSS <code class="bg-purple-100 px-1 rounded text-xs font-mono">opacity</code>；
            状态串台像多个组件共享同一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">setTimeout</code> 计时器 ID；表现层污染逻辑随机则像把埋点/动画的随机数混进业务状态，
            测试时用 mock 就复现不了。
          </p>
        </aside>
      </section>

      <!-- 9. 小结 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>纯随机的问题</strong>：均值正确但尾部极端（25% 暴击率下 10 连空有 5.6% 概率），破坏玩家体验与公平感。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>PRD 公式</strong>：第 n 次概率 = <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">min(1, C × n)</code>，成功后 n 归零；C 由名义概率 p 校准，使长期期望间隔 = 1/p。低概率可用 C≈p×0.05 粗估，生产用查表或校准。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>判定顺序</strong>：必中短路 → 命中/闪避合成 → 格挡 → 暴击（仅命中后）→ 浮动 → 一次取整。避免多层独立判定让概率乘积失真。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>伤害浮动</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1 + (NextDouble()*2-1)*Variance</code>，全程浮点计算，最后统一四舍五入并保底 1。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>可复现战斗</strong>：一场战斗一颗种子、单一随机源、逻辑事件驱动、PRD 状态随存档、记录算法版本；用「种子 + 输入日志」回放校验。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>验证</strong>：用固定种子的大样本模拟同时检查均值与尾部（最长连空），把 PRD 常数表和判定逻辑做成可测试的纯逻辑类。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="summaryDiagram" title="🧭 战斗随机设计口诀" :hiddenToolbar="true" />
        </div>

        <div class="flex flex-wrap gap-3">
          <Link :route="'game-algo-rng-5-deterministic'" text="回顾上一节：确定性随机（种子、PRNG 与可复现）" animation="none" size="small"
            class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
        </div>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'game-algo-rng-5-deterministic'" text="← 上一节：确定性随机" animation="none" size="small"
          class="p-0! text-sm! font-normal! text-slate-500! hover:text-cyan-600! bg-transparent! border-none! inline!" />
        <Link :route="'game-algo-rng-7-roguelike'" text="下一节：Roguelike 随机 →" animation="none" size="small"
          class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "纯随机为何手感差" },
  { id: "sec-2", name: "判定流水线与必中" },
  { id: "sec-3", name: "PRD 伪随机分布原理" },
  { id: "sec-4", name: "实战一：PRD 判定类" },
  { id: "sec-5", name: "实战二：伤害浮动与暴击" },
  { id: "sec-6", name: "实战三：模拟与校准" },
  { id: "sec-7", name: "随机种子与可复现战斗" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

// ===== 图示 / 伪代码 =====
const pipelineDiagram = `一次攻击 ResolveDamage(input)
        |
        v
  [1] IsGuaranteedHit ? ---- 是 ----> 跳过 [2] 闪避 与 [3] 格挡
        | 否
        v
  [2] hitChance = Accuracy * (1 - Evade)      // 一次骰子
      rng.NextDouble() >= hitChance ? ----> 返回 { Dodged = true, Amount = 0 }
        | 命中
        v
  [3] rng.NextDouble() < BlockChance ? -----> blockFactor = 1 - BlockReduction
        |
        v
  [4] CanCrit ? ----> critPrd.Roll(rng)       // 只有命中后才推进 PRD
        |
        v
  [5] raw = Base * (1 + (rand*2-1)*Variance) * (crit ? CritMul : 1) * blockFactor
        |
        v
  amount = max(1, round(raw))                 // 所有乘法后只取整一次`

const prdFormula = `PRD 公式（n = 距上次成功后的第几次判定，从 1 开始）

    P(n) = min(1, C * n)

    触发成功 --> n 重置为 0（下一次 n = 1）
    触发失败 --> n 加 1

校准目标（长期均值等于名义概率 p）：

    E[C] = Σ n * P(第 n 次才成功) = 1 / p

例：p = 25% 时 C = 0.084744
    n=1  8.47%
    n=2 16.95%
    n=3 25.42%
    ...
    n=12 100%（封顶，必定触发）
    长期平均暴击率仍为 25%，但最长连空被大幅压缩`

const damageCalcOutput = `第 1 击: 普通 伤害=93
第 2 击: 普通 伤害=109
第 3 击: 闪避 伤害=0
第 4 击: 普通 伤害=103
第 5 击: 暴击 伤害=205
第 6 击: 普通 伤害=91
第 7 击: 格挡 伤害=55
第 8 击: 普通 伤害=104
第 9 击: 暴击 伤害=192
第 10 击: 普通 伤害=97
10 击总伤害 = 1049
必中技能: 闪避=False 格挡=False 伤害=96`

const simulationOutput = `p=10% 校准 C=0.014746 粗略近似=0.005000 实测期望次数=10.00（目标 10.00）
p=25% 校准 C=0.084744 粗略近似=0.012500 实测期望次数=4.00（目标 4.00）
p=50% 校准 C=0.302103 粗略近似=0.025000 实测期望次数=2.00（目标 2.00）
p=75% 校准 C=0.602727 粗略近似=0.037500 实测期望次数=1.33（目标 1.33）
纯随机暴击率=24.99% 最长连空=47
PRD   暴击率=25.02% 最长连空=11
单次 10 连空的概率: 纯随机=5.63%`

const multiplayerFlow = `开局
  |-- 房主/服务器生成 seed（如 0x5F3759DF），随开局包广播
  |-- 双方用同一 seed 初始化 BattleRecorder + 各角色 PrdChance

战斗中
  |-- 服务器/客户端只同步「玩家指令」：{tick, actor, action, target}
  |-- 每端用同一套纯逻辑重放 -> 随机结果自然一致（无需同步每次暴击）

断线重连
  |-- 拉取最近一次状态快照：{seed, step, prdStates, rngDrawCount}
  |-- 继续重放后续指令

战斗结束
  |-- 存档保存 seed + 指令日志 + battleVersion（算法/常数表版本）
  |-- 回放/观战/客服复现都走 VerifyReplay`

const summaryDiagram = `战斗随机五句话

1. 别用纯随机硬扛手感 -> PRD 连败补偿
2. 判定顺序先定死   -> 必中短路、命中合成、命中后才暴击
3. 概率内部只用 0~1 -> 配置边界统一转换并断言
4. 浮动用浮点乘算   -> 全部算完最后取整一次
5. 每场一颗种子     -> 状态入档、版本入档，回放可验`

// ===== 实战一：PRD 判定类 =====
const prdClassCode = `using System;

// 与 Warcraft 3 同源的 PRD 常数表：名义概率 p -> 首次判定概率 C
public static class PrdTable
{
    private static readonly (double P, double C)[] Table =
    {
        (0.05, 0.003802),
        (0.10, 0.014746),
        (0.15, 0.032221),
        (0.20, 0.055705),
        (0.25, 0.084744),
        (0.30, 0.118933),
        (0.35, 0.157982),
        (0.40, 0.201548),
        (0.45, 0.249312),
        (0.50, 0.302103),
        (0.55, 0.357908),
        (0.60, 0.416024),
        (0.65, 0.476036),
        (0.70, 0.538694),
        (0.75, 0.602727),
        (0.80, 0.670157),
        (0.85, 0.740859),
        (0.90, 0.815501),
        (0.95, 0.894189),
        (1.00, 1.000000),
    };

    public static double Lookup(double p)
    {
        if (p <= 0.0) return 0.0;
        if (p >= 1.0) return 1.0;

        for (int i = 1; i < Table.Length; i++)
        {
            if (p <= Table[i].P)
            {
                var (p0, c0) = Table[i - 1];
                var (p1, c1) = Table[i];
                double t = (p - p0) / (p1 - p0); // 表里没有的档位做线性插值
                return c0 + (c1 - c0) * t;
            }
        }
        return 1.0;
    }
}

public sealed class PrdChance
{
    private readonly double _c;
    private int _failStreak; // 距上次触发连续失败了几次

    public PrdChance(double nominalP)
    {
        NominalP = Math.Clamp(nominalP, 0.0, 1.0);
        _c = PrdTable.Lookup(NominalP);
    }

    public double NominalP { get; }
    public int FailStreak => _failStreak;

    // 每次需要判定时调用一次；命中后调用方务必保证只 Roll 一次
    public bool Roll(Random rng)
    {
        int n = _failStreak + 1;
        double chance = Math.Min(1.0, _c * n);

        if (rng.NextDouble() < chance)
        {
            _failStreak = 0;       // 触发成功：连败计数归零
            return true;
        }

        _failStreak++;             // 失败：下次概率再加 C
        return false;
    }

    public void Reset() => _failStreak = 0;

    // 存档 / 回放恢复状态用
    public int ExportStreak() => _failStreak;
    public void ImportStreak(int streak) => _failStreak = Math.Max(0, streak);
}

public class Program
{
    public static void Main()
    {
        var rng = new Random(12345);
        var crit = new PrdChance(0.25);

        int crits = 0;
        int dry = 0, longestDry = 0;

        for (int i = 0; i < 100; i++)
        {
            if (crit.Roll(rng))
            {
                crits++;
                dry = 0;
            }
            else
            {
                dry++;
                if (dry > longestDry) longestDry = dry;
            }
        }

        Console.WriteLine($"100 次攻击：暴击 {crits} 次，当前连空 {crit.FailStreak}，最长未暴击 {longestDry}");
    }
}`

// ===== 实战二：伤害计算 =====
const damageCalcCode = `using System;

public readonly struct DamageInput
{
    public readonly double BaseDamage;
    public readonly bool CanCrit;
    public readonly bool IsGuaranteedHit;

    public DamageInput(double baseDamage, bool canCrit = true, bool isGuaranteedHit = false)
    {
        BaseDamage = baseDamage;
        CanCrit = canCrit;
        IsGuaranteedHit = isGuaranteedHit;
    }
}

public readonly struct DamageResult
{
    public readonly int Amount;
    public readonly bool Dodged;
    public readonly bool Blocked;
    public readonly bool Critical;

    public DamageResult(int amount, bool dodged, bool blocked, bool critical)
    {
        Amount = amount;
        Dodged = dodged;
        Blocked = blocked;
        Critical = critical;
    }
}

public sealed class CombatResolver
{
    private readonly Random _rng;
    private readonly PrdChance _critPrd;

    public CombatResolver(int seed, double critChance)
    {
        _rng = new Random(seed);
        _critPrd = new PrdChance(critChance);
    }

    // 概率全部使用 0~1 小数
    public double Accuracy { get; set; } = 1.0;
    public double EvadeChance { get; set; } = 0.0;
    public double BlockChance { get; set; } = 0.0;
    public double BlockReduction { get; set; } = 0.5;
    public double CritMultiplier { get; set; } = 2.0;
    public double Variance { get; set; } = 0.10; // ±10% 浮动

    public DamageResult ResolveDamage(DamageInput input)
    {
        // [1][2] 必中短路；否则把命中与闪避合成一个概率，只 Roll 一次
        if (!input.IsGuaranteedHit)
        {
            double hitChance = Math.Clamp(Accuracy * (1.0 - EvadeChance), 0.0, 1.0);
            if (_rng.NextDouble() >= hitChance)
                return new DamageResult(0, dodged: true, blocked: false, critical: false);
        }

        // [3] 格挡：命中后判定，伤害乘算减伤
        bool blocked = !input.IsGuaranteedHit && _rng.NextDouble() < BlockChance;
        double blockFactor = blocked ? 1.0 - Math.Clamp(BlockReduction, 0.0, 1.0) : 1.0;

        // [4] 暴击：仅在命中后推进 PRD 状态
        bool crit = input.CanCrit && _critPrd.Roll(_rng);

        // [5] 伤害浮动：NextDouble() 映射到 [-1, 1]，全程 double
        double varianceFactor = 1.0 + (_rng.NextDouble() * 2.0 - 1.0) * Variance;
        double raw = input.BaseDamage * varianceFactor;
        if (crit) raw *= CritMultiplier;
        raw *= blockFactor;

        // 所有乘法结束后统一取整，至少造成 1 点伤害
        int amount = (int)Math.Max(1.0, Math.Round(raw, MidpointRounding.AwayFromZero));
        return new DamageResult(amount, dodged: false, blocked, crit);
    }

    public int CurrentCritStreak => _critPrd.FailStreak;
}

public class Program
{
    public static void Main()
    {
        var combat = new CombatResolver(seed: 2024, critChance: 0.25)
        {
            Accuracy = 0.95,
            EvadeChance = 0.10,
            BlockChance = 0.20,
            BlockReduction = 0.5,
            CritMultiplier = 2.0,
            Variance = 0.10,
        };

        int total = 0;
        for (int i = 0; i < 10; i++)
        {
            var r = combat.ResolveDamage(new DamageInput(baseDamage: 100));
            total += r.Amount;

            string tag = r.Dodged ? "闪避"
                       : r.Critical ? "暴击"
                       : r.Blocked ? "格挡"
                       : "普通";
            Console.WriteLine($"第 {i + 1} 击: {tag} 伤害={r.Amount}");
        }
        Console.WriteLine($"10 击总伤害 = {total}");

        // 必中技能：跳过闪避和格挡；CanCrit=false 时不推进暴击 PRD
        var g = combat.ResolveDamage(new DamageInput(100, canCrit: false, isGuaranteedHit: true));
        Console.WriteLine($"必中技能: 闪避={g.Dodged} 格挡={g.Blocked} 伤害={g.Amount}");
    }
}`

// ===== 实战三：模拟统计与校准 =====
const simulationCode = `using System;

public static class PrdMath
{
    // 给定 C，计算「触发一次所需的期望判定次数」
    // E = sum( n * 前 n-1 次全失败的概率 * 第 n 次成功的概率 )
    public static double ExpectedTrials(double c, int maxN = 2000)
    {
        double stay = 1.0; // 前 n 次都失败的概率
        double expected = 0.0;

        for (int n = 1; n <= maxN; n++)
        {
            double p = Math.Min(1.0, c * n);
            expected += n * stay * p;
            stay *= 1.0 - p;
            if (stay < 1e-15) break;
        }
        return expected;
    }

    // 二分校准：寻找让 ExpectedTrials(c) == 1 / nominalP 的 C
    // ExpectedTrials 随 c 单调递减
    public static double Calibrate(double nominalP)
    {
        if (nominalP <= 0.0) return 0.0;
        if (nominalP >= 1.0) return 1.0;

        double target = 1.0 / nominalP;
        double lo = 0.0, hi = 1.0;

        for (int i = 0; i < 60; i++)
        {
            double mid = (lo + hi) * 0.5;
            if (ExpectedTrials(mid) > target)
                lo = mid; // 期望太慢（C 太小），往大调
            else
                hi = mid; // 期望太快（C 太大），往小调
        }
        return (lo + hi) * 0.5;
    }

    // 仅适合低概率的粗略近似，面试/快速估算可用，生产别用
    public static double ApproxC(double p) => Math.Min(1.0, p * 0.05);
}

public class Program
{
    public static void Main()
    {
        double[] samples = { 0.10, 0.25, 0.50, 0.75 };
        foreach (double p in samples)
        {
            double c = PrdMath.Calibrate(p);
            double expected = PrdMath.ExpectedTrials(c);
            Console.WriteLine(
                $"p={p:P0} 校准 C={c:F6} 粗略近似={PrdMath.ApproxC(p):F6} " +
                $"实测期望次数={expected:F2}（目标 {1.0 / p:F2}）");
        }

        // 蒙特卡洛：100 万次攻击对比纯随机与 PRD（名义 25%）
        const double nominal = 0.25;
        const int N = 1_000_000;
        double c25 = PrdMath.Calibrate(nominal);
        var rng = new Random(42);

        // --- 纯随机 ---
        int pureCrits = 0;
        int pureDry = 0, pureMaxDry = 0;
        for (int i = 0; i < N; i++)
        {
            if (rng.NextDouble() < nominal)
            {
                pureCrits++;
                pureDry = 0;
            }
            else
            {
                pureDry++;
                if (pureDry > pureMaxDry) pureMaxDry = pureDry;
            }
        }

        // --- PRD（自包含实现，避免跨示例依赖） ---
        int prdCrits = 0;
        int failStreak = 0;
        int prdDry = 0, prdMaxDry = 0;
        for (int i = 0; i < N; i++)
        {
            int n = failStreak + 1;
            double chance = Math.Min(1.0, c25 * n);
            if (rng.NextDouble() < chance)
            {
                failStreak = 0;
                prdCrits++;
                prdDry = 0;
            }
            else
            {
                failStreak++;
                prdDry++;
                if (prdDry > prdMaxDry) prdMaxDry = prdDry;
            }
        }

        Console.WriteLine($"纯随机暴击率={pureCrits / (double)N:P2} 最长连空={pureMaxDry}");
        Console.WriteLine($"PRD   暴击率={prdCrits / (double)N:P2} 最长连空={prdMaxDry}");
        Console.WriteLine($"单次 10 连空的概率: 纯随机={Math.Pow(1.0 - nominal, 10):P2}");
    }
}`

// ===== Godot：种子 + PRD + 回放 =====
const godotReplayCode = `using Godot;
using System;
using System.Collections.Generic;

// 挂在战斗场景根节点：所有随机都从这一个记录器走
public partial class BattleRecorder : Node
{
    [Export] public int FixedSeed { get; set; } = 0; // 0 表示开局随机生成

    private Random _rng = null!;
    private PrdChance _heroCrit = null!;             // 第 4 节的 PrdChance
    private readonly List<string> _log = new();
    private int _step;

    public int Seed { get; private set; }

    public override void _Ready()
    {
        // 正式项目应使用自带 PRNG（如 xorshift64*）保证跨版本一致
        Seed = FixedSeed != 0 ? FixedSeed : (int)(Time.GetTicksMsec() & 0x7fffffff);
        _rng = new Random(Seed);
        _heroCrit = new PrdChance(0.30);
        GD.Print($"[Battle] seed={Seed}");
    }

    public string Attack(string attacker, string target, double baseDamage)
    {
        _step++;

        // 命中判定（简化：假设 90% 命中）
        if (_rng.NextDouble() >= 0.90)
        {
            string miss = $"{_step}:{attacker}->{target} miss";
            _log.Add(miss);
            GD.Print(miss);
            return miss;
        }

        bool crit = _heroCrit.Roll(_rng);
        double variance = 1.0 + (_rng.NextDouble() * 2.0 - 1.0) * 0.10;
        double raw = baseDamage * variance * (crit ? 2.0 : 1.0);
        int dmg = (int)Math.Max(1.0, Math.Round(raw, MidpointRounding.AwayFromZero));

        string line = $"{_step}:{attacker}->{target} crit={crit} dmg={dmg}";
        _log.Add(line);
        GD.Print(line);
        return line;
    }

    public IReadOnlyList<string> GetLog() => _log;

    // 同一份输入 + 同一种子重跑，逐条比对日志
    public bool VerifyReplay(int seed, double baseDamage, IReadOnlyList<string> expected)
    {
        var rng = new Random(seed);
        var crit = new PrdChance(0.30);

        for (int i = 0; i < expected.Count; i++)
        {
            string line;
            if (rng.NextDouble() >= 0.90)
            {
                line = $"{i + 1}:Hero->Slime miss";
            }
            else
            {
                bool isCrit = crit.Roll(rng);
                double variance = 1.0 + (rng.NextDouble() * 2.0 - 1.0) * 0.10;
                double raw = baseDamage * variance * (isCrit ? 2.0 : 1.0);
                int dmg = (int)Math.Max(1.0, Math.Round(raw, MidpointRounding.AwayFromZero));
                line = $"{i + 1}:Hero->Slime crit={isCrit} dmg={dmg}";
            }

            if (line != expected[i])
            {
                GD.PushError($"回放不一致 @{i + 1}: 期望 [{expected[i]}] 实际 [{line}]");
                return false;
            }
        }

        GD.Print($"回放校验通过：{expected.Count} 条记录一致");
        return true;
    }
}`
</script>

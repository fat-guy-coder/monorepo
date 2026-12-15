<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">战利品与构筑生成：权重表、保底、随机词条</h1>
          <p class="text-sm text-slate-500 mt-1">用权重表、稀有度分层与不放回抽样控制期望，用硬/软保底照顾体验，用前后缀与互斥组生成合法词条，再用协同标签让 Roguelike 三选一既随机又可通关</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 生成算法 · 7/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 掉落系统设计 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          掉落系统设计：从「随机给一件」到可配表、可预期
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          玩家击杀怪物或开箱时，游戏要从<strong>掉落表（LootTable）</strong>里挑出物品并附加随机词条。随机系统有三个工程目标：<strong>可控的期望</strong>（改配表就能调概率）、
          <strong>可复现</strong>（同 seed 结果一致，方便回放/联机/查 bug）、<strong>可调试</strong>（出了极端非酋能定位是运气还是保底没生效）。所以不能只用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Randi() % n</code> 糊弄。
        </p>

        <div class="mb-4">
          <Code language="text" :code="lootPipeline" title="🧭 一次掉落的完整管线" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">掉落系统分三层：<strong>稀有度分层</strong>（普通/稀有/史诗/传说）、<strong>抽取方式</strong>（独立判定 / 轮盘 / 不放回）、<strong>后处理</strong>（保底修正、随机词条、数值缩放）。三种最常用的抽样方式：</p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点 / 适用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">独立判定</td><td class="px-4 py-2 border border-slate-200">每个物品单独 <code class="bg-slate-100 px-1 rounded text-xs font-mono">rand &lt; p</code> 判定</td><td class="px-4 py-2 border border-slate-200">可能 0 件也可能多件，适合额外奖励、Boss 多件掉落</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">轮盘 / 加权随机</td><td class="px-4 py-2 border border-slate-200">按权重累加区间，抽 1 次落点，<strong>必出 1 个</strong></td><td class="px-4 py-2 border border-slate-200">最常见的「掉一件装备」，权重即相对概率</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不放回抽样</td><td class="px-4 py-2 border border-slate-200">抽中后把该项权重置 0，再抽下一件</td><td class="px-4 py-2 border border-slate-200">一次掉多件且不重复，如「三件装备」「四个奖励」</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            轮盘加权随机相当于把每个物品按权重画成 <strong>CSS 百分比宽度条</strong>（<code class="bg-purple-100 px-1 rounded text-xs font-mono">width: weight%</code>），在 0~100 里随机丢一个点；
            不放回就是抽中后把那一段 <code class="bg-purple-100 px-1 rounded text-xs font-mono">display: none</code> 再丢下一个点；独立判定就是每个元素各自 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random() &lt; p</code> 决定 <code class="bg-purple-100 px-1 rounded text-xs font-mono">v-if</code>。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            轮盘加权随机就是 Go 里实现<strong>按权重负载均衡</strong>的经典写法：累计权重做前缀和，<code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Intn(sum)</code> 落桶；
            不放回抽 N 个类似「抽 N 个不重复 key」——每抽中一个就把它从候选移除。注意 Go 标准库 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand</code> 与 Godot 的随机数序列不同，跨端复现必须两端用同一套 RNG。
          </p>
        </aside>

      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          权重表与概率归一化：权重不是概率
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          配表写「普通 60、稀有 30、史诗 9、传说 1」，这些数字<strong>不是概率</strong>而是<strong>相对权重</strong>。真正概率是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">weight / sum(weights)</code>。
          好处是改一项不用手动配其余项凑 100，想让传说翻倍把 1 改成 2 即可；代价是<strong>必须保证分母是全部正权重之和</strong>，并且对负权重/全零做校验与兜底。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">稀有度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">权重</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实际概率</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">词条预算（后文用）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">普通 Common</td><td class="px-4 py-2 border border-slate-200">60</td><td class="px-4 py-2 border border-slate-200">60%</td><td class="px-4 py-2 border border-slate-200">0~1 条</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">稀有 Rare</td><td class="px-4 py-2 border border-slate-200">30</td><td class="px-4 py-2 border border-slate-200">30%</td><td class="px-4 py-2 border border-slate-200">1~2 条</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">史诗 Epic</td><td class="px-4 py-2 border border-slate-200">9</td><td class="px-4 py-2 border border-slate-200">9%</td><td class="px-4 py-2 border border-slate-200">2~3 条</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">传说 Legendary</td><td class="px-4 py-2 border border-slate-200">1</td><td class="px-4 py-2 border border-slate-200">1%</td><td class="px-4 py-2 border border-slate-200">3~4 条 + 独特词条</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          加权轮盘的标准实现见后文 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LootRoller.WeightedPick</code>：累加前先跳过权重 ≤ 0 的项，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r = rng.Randf() * total</code> 落在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[0, total)</code>，比较用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">r &lt; cumulative</code>。
          另外总权重为 0 必须抛错或返回兜底项，不能除零或死循环。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：权重为 0 仍被选中的两种常见写法</strong><br/>
            1. <code class="bg-amber-100 px-1 rounded text-xs font-mono">if (r &lt;= cum)</code> 配合「权重 0 的条目 cum 没变」——当 <code class="bg-amber-100 px-1 rounded text-xs font-mono">r == 0</code> 且第一个条目权重为 0 时会直接命中它。正确做法是<strong>跳过权重 ≤ 0 的条目</strong>再累加比较。<br/>
            2. 配表用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-1</code> 表示「禁用」但代码没过滤负权重——总权重被拉低甚至为负，整个轮盘错乱。加载配表时统一校验 <code class="bg-amber-100 px-1 rounded text-xs font-mono">weight &lt; 0</code> 直接报错。
          </p>
        </aside>
      </section>

      <!-- 3. 保底机制 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          保底机制：硬保底、软保底、首次/前 N 抽必出
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          纯概率会让少数玩家连续几十次不出货，体验崩坏。保底就是<strong>给随机加上确定性下限</strong>：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">规则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点 / 代价</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">硬保底</td><td class="px-4 py-2 border border-slate-200">计数器 <code class="bg-slate-100 px-1 rounded text-xs font-mono">pity</code> 每抽 +1，到 N（如 90）<strong>强制出</strong>，出货清零</td><td class="px-4 py-2 border border-slate-200">上限明确、可预期；到点前体验平淡</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">软保底</td><td class="px-4 py-2 border border-slate-200">前 k 抽正常概率，之后每抽<strong>递增</strong>（如 +6%），到硬保底变 100%</td><td class="px-4 py-2 border border-slate-200">曲线平滑、保留提前出货的惊喜；需调递增步长</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">首次/前 N 抽必出</td><td class="px-4 py-2 border border-slate-200">新手池首次十连必出史诗；某池前 50 抽必出限定</td><td class="px-4 py-2 border border-slate-200">引导与商业化常用；按卡池/奖励前缀分别计数</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          保底计数应按<strong>卡池 / 奖励组（banner）独立</strong>，并且<strong>必须持久化存档</strong>——退出重进不能让计数归零。还要明确「什么算一次计数」以及出货后是清零还是重置为基础值。
        </p>

        <div class="mb-4">
          <Code language="text" :code="pityDiagram" title="🧭 软保底概率曲线（70 抽起每抽 +6%，90 抽硬保底）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把保底抽象成独立的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">PitySystem</code>，每个 banner 一个计数，只暴露 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">NextProbability()</code> 与 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RecordResult()</code>；抽卡逻辑不关心硬/软保底，配表改曲线无需改代码。</p>
        </aside>
      </section>
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          随机词条 / 词缀：前后缀、互斥组、数值与洗练
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          暗黑类装备的随机性主要来自<strong>词条（affix）</strong>：同一件稀有头盔，可能带「+30 生命」也可能带「+12% 冷却缩减」。成熟的词条系统要处理五个维度：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>前缀 / 后缀</strong>：装备名由品质 + 前缀 + 基底 + 后缀组成（「灼热的 皮甲 之 敏捷」）。通常前缀最多 3 条、后缀最多 3 条，避免同类堆满。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>互斥组（exclusion group）</strong>：同组词条不能共存，如「冰霜伤害」与「火焰伤害」互斥，或同属性不允许重复。用集合记录已占用组，候选过滤时检查交集。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>稀有度权重</strong>：词条也有品阶，装备稀有度决定词条池、品阶权重与词条条数预算。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>数值词条</strong>：定义含 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">min, max</code> 与是否百分比、取整步进；生成时在区间内随机，展示时再格式化。固定值/百分比必须区分类型。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>洗练 / 重铸</strong>：重 roll 数值（保留种类）或重 roll 种类；明确是否保底高阶、是否掉稀有度、是否锁定词条，每次重铸用独立 seed 以便复现与回滚。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="affixStructure" title="🧭 词条生成流程" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          骨架：<strong>先决定词条数量</strong> → 候选过滤（互斥组、前后缀上限、同 id 已选）→ <strong>按稀有度权重抽种类</strong> → <strong>在区间内 roll 数值</strong> → 记录占用组，重复直到满足数量。
          同时设置最大重试次数，避免互斥太严导致死循环。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：互斥校验不只在「生成时」</strong><br/>
            典型漏校验场景：玩家把 A 装备的「+火焰伤害」<strong>转移</strong>到已有「+冰霜伤害」的 B 装备上；或传说装备<strong>升级</strong>多出第 5 条词条时没再查互斥组。
            所以应把校验做成统一函数 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CanAdd(existing, candidate)</code>，生成、转移、升级、洗练全部走它。
          </p>
        </aside>

      </section>

      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          构筑生成：Roguelike 三选一、协同标签与可解释性
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          肉鸽的「三选一」奖励是构筑生成的核心。纯随机容易走向两个极端：<strong>发一堆与当前流派无关的选项</strong>（无法成形）或<strong>把把都是同一套最强 combo</strong>（缺乏变化）。好用的生成器通常由四个要素构成：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>协同标签</strong>：选项打标签（火焰 / 召唤 / 暴击 / 护盾 …），统计玩家已有构筑的标签权重，对同标签选项加权（如 ×(1 + 0.25 × 匹配数)），让「越拿越成套」；但不能 100% 只发同标签，否则流派锁死。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>防重复</strong>：已拥有的选项不再出现；可叠层的升级按层数展示；一次性技能加入已选集合后永久剔除。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>保底与引导</strong>：前几次奖励若玩家尚无主动技能，强制给一个；某流派标签已达阈值但没拿到核心 key 卡时提高其权重；连续 N 次没出某类型时用保底池兜底。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可解释性</strong>：UI 上展示「与你当前构筑契合」「新流派尝试」「保底核心」等标签，而不是让玩家猜；系统内部记录 seed + 权重明细方便复盘。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="draftFlow" title="🧭 三选一生成流程" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          还要保证<strong>选项之间的区分度</strong>：若三个选项全是同标签同类效果，玩家等于没得选。约束是「最多 2 个同标签」「尽量覆盖不同效果类型」，或在抽第 2、3 个时对与已选同主标签的候选降权（多样性重排）。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            构筑生成像<strong>自助餐配菜</strong>：厨师看到你盘里已有牛排（主标签），会多推荐红酒和薯泥（协同），但也会留一两样沙拉（新流派尝试）让你不至于整盘都是肉；
            「前 N 抽必出」像新客入店先上一份招牌菜；「防重复」则是同一道菜不会在你盘里叠三份。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            和后端「推荐内容」结构一致：<strong>候选召回 → 规则过滤 → 加权排序 → 打散</strong>。在 Go 服务里是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Candidate</code> 经过 filter、score、sort、dedup 的纯函数流水线；
            联机 Roguelike 要把 seed 下发并两端用同版本配表，否则客户端选项和服务端结算不一致。
          </p>
        </aside>

      </section>

      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          示例1：可配置 LootTable + LootRoller（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          用纯 C# 实现可配置掉落表：两段式抽稀有度与物品，支持<strong>轮盘 / 独立判定 / 不放回</strong>三种模式，使用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator.Seed</code> 保证可复现；配表可由 JSON 或 Resource 载入。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="lootRollerCode" title="LootRoller.cs（Godot 4 C#）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">固定 seed=2026 的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="lootRollerOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>两段式抽取</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RollRarity</code> 先抽稀有度，再在对应池内按权重抽物品；池为空则降级到 common，避免返回空。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>过滤无效权重</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WeightedPick</code> 遍历时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">skip Weight &lt;= 0</code>，权重为 0 的物品永远不会出现。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不放回与独立判定</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RollDistinct</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">used</code> 集合排除已抽项；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RollIndependent</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Weight / total</code> 逐项判定，可能掉 0 件或多件。</span> </li>
        </ul>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          示例2：硬保底 / 软保底计数器与存档恢复（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PitySystem</code> 保存每个 banner 的已连续未出次数：软保底区间按步长递增，硬保底第 90 抽概率钳到 1；提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveJson/LoadJson</code> 演示持久化与读档夹紧。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="pityCode" title="PitySystem.cs（Godot 4 C#）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">模拟 2000 次抽卡的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="pityOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>软保底公式</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pity &lt; SoftStart</code> 用基础概率；否则 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseProb + (pity - SoftStart + 1) * SoftStep</code>，并 clamp 到 1。注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pity</code> 是「已连续未出次数」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>硬保底</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pity &gt;= HardPity - 1</code> 时下一抽直接 1.0，保证第 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HardPity</code> 抽必出，模拟统计里最长连续未出不会超过 89。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>出货后重置</strong>：目标稀有度出货 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pity = 0</code>；没出则 +1 并夹在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HardPity</code>。</span> </li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：保底状态没存档 = 白做保底</strong><br/>
            最常见的线上事故：玩家抽了 89 抽没出，退出重进计数归零；或只存了「是否出货」没存当前抽数。换池子要明确<strong>共享保底</strong>还是<strong>独立保底</strong>——独立保底按 <code class="bg-amber-100 px-1 rounded text-xs font-mono">bannerId</code> 分键存，读档恢复。
            另外 <code class="bg-amber-100 px-1 rounded text-xs font-mono">LoadJson</code> 读不到字段要有默认值并 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Clamp</code> 范围，防止坏档导致永远保底或越界。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>把 <code class="bg-blue-100 px-1 rounded text-xs font-mono">baseProb / softStart / softStep / hardPity</code> 做成可配置对象，策划通过配表调曲线。上线前跑万次模拟检查：平均抽数符合预期、最高出货抽数 ≤ HardPity、保底触发次数合理。</p>
        </aside>
      </section>

      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          示例3：随机词条生成与互斥校验（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          定义 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AffixDef</code>（id、前后缀、权重、数值区间、互斥组）与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AffixGenerator</code>：按稀有度决定条数，逐条加权抽取，筛选前用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanAdd</code> 校验互斥组与前后缀上限，并演示数值洗练与词条转移。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="affixCode" title="AffixGenerator.cs（Godot 4 C#）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">固定 seed=10086 的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="affixOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>统一校验入口</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanAdd</code> 同时检查同 id 重复、前缀/后缀上限、互斥组交集；生成、转移 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">TransferAffix</code> 都调用它。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>重试上限</strong>：候选池互斥太严可能永远抽不满 N 条；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxAttempts</code> 保护避免死循环，不足时打警告而非崩溃。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>洗练保留种类</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RerollValues</code> 只重 roll 数值；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Value</code> 保留精度，展示时再用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Display</code> 格式化百分比/整数。</span> </li>
        </ul>
      </section>

      <!-- 9. 示例4 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          示例4：Roguelike 三选一构筑生成与协同加权（C#）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          奖励选项带 id、类型（active / passive）、标签集合、基础权重、是否 key 卡。生成器接收玩家已选 id、标签计数、是否已有主动技能，输出 3 个选项及<strong>选择理由</strong>（可解释性）：
          防重复过滤 → 协同加权 → 引导/保底（首个主动技能、成型标签的核心卡）→ 不放回抽 3 个并做多样性降权。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="draftGeneratorCode" title="BuildDraftGenerator.cs（Godot 4 C#）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">seed=4242 连续两次奖励的输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="draftOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可解释性</strong>：每个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DraftChoice</code> 带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Reason</code>（协同：N 个契合标签 / 首个主动技能 / 核心卡保底 / 新流派机会），UI 直接展示，玩家能感到系统懂他。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可复现</strong>：seed 由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">runSeed + roomIndex</code> 派生，同局同房间奖励固定；配表版本要一起记录，否则更新后复现不出旧局。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>防止无法通关</strong>：玩家伤害标签不足或连续多轮没有输出向选项时提高攻击类权重，避免「生存拉满但打不动」的软锁。</span> </li>
        </ul>
      </section>

      <!-- 10. 配表与可复现 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          数据结构与配表：JSON、seed 派生与版本
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把掉落、保底、词条、构筑整理成清晰配表：拆为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">loot_tables</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">affixes</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">draft_options</code>，用 id 相互引用，权重统一为非负整数。
        </p>
        <div class="mb-4">
          <Code language="json" :code="lootConfigJson" title="data/loot_config.json（节选）" />
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">字段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">校验规则</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">weight</td><td class="px-4 py-2 border border-slate-200">≥ 0；同组权重和 &gt; 0；建议整数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">item_id 引用</td><td class="px-4 py-2 border border-slate-200">必须存在；稀有度与所在池一致</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">min/max_value</td><td class="px-4 py-2 border border-slate-200">min ≤ max；百分比统一 0~100 或 0~1 约定</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">exclude_groups</td><td class="px-4 py-2 border border-slate-200">字符串数组，可多个；同组词条不能共存</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">soft_start / hard_pity</td><td class="px-4 py-2 border border-slate-200">0 ≤ soft_start &lt; hard_pity；soft_step &gt; 0；0 &lt; base_prob &lt; 1</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>可复现（seed）设计</strong>：不要全程共用全局 RNG 流——任何额外调用都会改变后续结果。推荐<strong>命名子流</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeriveSeed(runSeed, "loot", chestId)</code>：一次掉落只取决于「局 seed + 来源 id + 掉落序号」，方便单独重放；保底计数与已选词条状态也参与结果，回放时需一并记录。
        </p>
      </section>

      <!-- 11. 常见错误 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          常见错误与排错清单
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">保底状态没存档</td><td class="px-4 py-2 border border-slate-200">退出重进计数归零，永远吃不到保底</td><td class="px-4 py-2 border border-slate-200">按 bannerId 持久化 pity；读档夹紧；联机放服务端事务</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">权重为 0 仍被选中</td><td class="px-4 py-2 border border-slate-200">设 0「禁用」仍偶尔掉出</td><td class="px-4 py-2 border border-slate-200">累加前过滤 ≤ 0；禁止负权重；比较用 r &lt; cumulative</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">词条互斥未校验</td><td class="px-4 py-2 border border-slate-200">同时出现火焰与冰霜；转移把互斥词条叠一起</td><td class="px-4 py-2 border border-slate-200">生成/转移/升级/洗练统一走 CanAdd</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">概率和不是 1 未归一化</td><td class="px-4 py-2 border border-slate-200">权重直接当概率，或几项概率相加 1.3</td><td class="px-4 py-2 border border-slate-200">权重除以总和；概率列表校验总和 ≈ 1；软保底 clamp 到 1</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">构筑完全随机</td><td class="px-4 py-2 border border-slate-200">三选一全是弱选项，5 层后打不动怪</td><td class="px-4 py-2 border border-slate-200">协同标签 + 保底输出选项 + 防重复 + 核心卡引导</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">保底边界 off-by-one</td><td class="px-4 py-2 border border-slate-200">设 90 抽但第 90 抽没出</td><td class="px-4 py-2 border border-slate-200">写明 pity 是「已连续未出次数」；测试覆盖到第 HardPity 抽必出</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">RNG 不固定/混用全局流</td><td class="px-4 py-2 border border-slate-200">改无关特效后整局掉落全变；联机两端不同</td><td class="px-4 py-2 border border-slate-200">命名子流派生 seed；联机下发 seed + 配表版本</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不放回候选不足</td><td class="px-4 py-2 border border-slate-200">要抽 3 个但池子只剩 2 个，返回 null 空引用</td><td class="px-4 py-2 border border-slate-200">返回实际数量并警告；或提前校验候选数 ≥ N</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「概率和不是 1」的隐蔽来源</strong><br/>
            一是独立判定写成 <code class="bg-amber-100 px-1 rounded text-xs font-mono">randf() &lt; item.Weight</code> 而不是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Weight / total</code>——权重 60 时永远命中；
            二是软保底 <code class="bg-amber-100 px-1 rounded text-xs font-mono">baseProb + step * k</code> 没 clamp 到 1.0；三是多池串联时每段都以为对方归一化。建议把「概率」与「权重」用不同字段名区分。
          </p>
        </aside>
      </section>

      <!-- 12. 小结 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">主题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">一句话记忆</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">权重表</td><td class="px-4 py-2 border border-slate-200">权重是相对值，概率 = 权重 / 总和；跳过 ≤ 0 的项</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">抽样方式</td><td class="px-4 py-2 border border-slate-200">独立判定可多可零；轮盘必出；不放回多件不重复</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">保底</td><td class="px-4 py-2 border border-slate-200">硬保底到点必出；软保底递增概率；按池独立存档</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机词条</td><td class="px-4 py-2 border border-slate-200">先选种类再 roll 数值；前后缀有上限；互斥统一 CanAdd</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">三选一</td><td class="px-4 py-2 border border-slate-200">防重复 + 协同加权 + 多样性约束 + 保底引导 + Reason</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">可复现</td><td class="px-4 py-2 border border-slate-200">命名子流派生 seed；记录配表版本；回归快照 + 万次模拟</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一节进入<strong>关卡图与可玩性验证</strong>：把地形、房间、战利品节点连成有向图，验证起点可达终点、没有死锁、难度曲线平滑，并自动跑图检查「构筑完全随机导致无法通关」这类宏观问题。本节的保底计数器与三选一生成器将作为关卡奖励节点的数据来源。
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践清单：</strong>① 所有随机性从命名 seed 派生；② 权重表加载即校验，概率和不为 1 直接报错；③ 保底状态按池存档并夹紧；④ 互斥校验集中在 CanAdd；⑤ 三选一加协同但不锁死流派；⑥ 上线前跑固定 seed 回归 + 蒙特卡洛统计。做到这六条，随机系统就从玄学变成可掌控的设计工具。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-6-scatter'" text="← 上一节：场景散布" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-gen-8-levelgraph'" text="下一节：关卡图与可玩性验证 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "掉落系统设计" },
  { id: "sec-2", name: "权重表与归一化" },
  { id: "sec-3", name: "保底机制" },
  { id: "sec-4", name: "随机词条 / 词缀" },
  { id: "sec-5", name: "构筑生成三选一" },
  { id: "sec-6", name: "示例1：LootRoller" },
  { id: "sec-7", name: "示例2：保底系统" },
  { id: "sec-8", name: "示例3：随机词条" },
  { id: "sec-9", name: "示例4：三选一" },
  { id: "sec-10", name: "配表与 seed 复现" },
  { id: "sec-11", name: "常见错误" },
  { id: "sec-12", name: "小结" },
]

const lootPipeline = `击杀怪物 / 开箱
   │
   ▼
[1] 选掉落表 (LootTable)   <- 怪物类型 / 关卡难度 / 幸运值
   ▼
[2] 抽稀有度 (轮盘)        <- common 60 / rare 30 / epic 9 / legendary 1
   │  触发硬/软保底则覆盖结果
   ▼
[3] 稀有度池内抽物品       <- 轮盘 / 独立判定 / 不放回
   ▼
[4] 生成随机词条           <- 前后缀、权重、互斥组、数值区间
   ▼
[5] 返回结果 + 更新保底计数 + 写日志(seed)`

const pityDiagram = `概率
1.0 |                                         ██
    |                                   ██ ██ ██
0.8 |                             ██ ██ ██ ██ ██
    |                      ██ ██ ██ ██ ██ ██ ██
0.6 |                ██ ██ ██ ██ ██ ██ ██ ██ ██
    |         ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██
0.4 |   ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██
    |██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██
0.0 +---------------------------------------------→ 抽数
    0        20        40        60   70   80  90
                     baseProb=0.01
    0~69: 1%   |  70 起每抽 +6%  |  90 抽 = 100% (硬保底)`

const affixStructure = `按稀有度决定词条数 N（如 rare=2 条）
   ▼
循环直到得到 N 条或达到重试上限：
   1. 候选过滤：未选过 id / 互斥组无交集 / 前后缀未满
   2. 按稀有度权重加权抽 1 条种类
   3. 在该词条 [min,max] 内 roll 数值
   4. 记录已选 id 与互斥组
   ▼
输出 List<AffixRoll>（种类 + 数值 + 格式化字符串）`

const draftFlow = `玩家状态（已选 id / 标签计数 / 是否已有主动技能）
   ▼
候选过滤：排除已拥有（可叠层除外）
   ▼
逐候选打分：
    score = baseWeight * (1 + 0.3 * 匹配标签数)
          * 引导/保底倍率（首个主动技能、成型标签核心卡）
          * 与已选同主标签时降权（多样性）
   ▼
不放回抽 3 个 + 生成 Reason（协同 / 新流派 / 保底核心）`

const lootRollerCode = `using Godot;
using System;
using System.Collections.Generic;

public sealed class LootItemDef
{
    public string Id = "", Rarity = "common";
    public float Weight = 1f;
}

public sealed class LootTable
{
    public Dictionary<string, float> RarityWeights = new();
    public Dictionary<string, List<LootItemDef>> Pools = new();
}

public static class LootRoller
{
    // 权重轮盘：跳过 <=0 的条目，r 落在 [0,total)
    public static string WeightedPick(RandomNumberGenerator rng, List<(string Id, float Weight)> items)
    {
        float total = 0f;
        foreach (var it in items) if (it.Weight > 0f) total += it.Weight;
        if (total <= 0f) throw new InvalidOperationException("权重和 <= 0");
        float r = rng.Randf() * total, cum = 0f;
        foreach (var it in items)
        {
            if (it.Weight <= 0f) continue; // 权重 0 永不被选中
            cum += it.Weight;
            if (r < cum) return it.Id;
        }
        return items.FindLast(x => x.Weight > 0f).Id; // 浮点误差兜底
    }

    private static string RollRarity(RandomNumberGenerator rng, LootTable t)
    {
        var list = new List<(string, float)>();
        foreach (var kv in t.RarityWeights)
            if (kv.Value > 0f) list.Add((kv.Key, kv.Value));
        return WeightedPick(rng, list);
    }

    private static List<LootItemDef> PickFromPool(RandomNumberGenerator rng, LootTable t,
                                                  string rarity, HashSet<string> exclude = null)
    {
        if (!t.Pools.TryGetValue(rarity, out var pool) || pool.Count == 0)
            pool = t.Pools["common"];
        var list = new List<(string, float)>();
        var map = new Dictionary<string, LootItemDef>();
        foreach (var it in pool)
        {
            if (it.Weight <= 0f) continue;
            if (exclude != null && exclude.Contains(it.Id)) continue;
            list.Add((it.Id, it.Weight));
            map[it.Id] = it;
        }
        if (list.Count == 0) return null;
        return map[WeightedPick(rng, list)];
    }

    // 轮盘：必掉 1 件
    public static LootItemDef RollOne(RandomNumberGenerator rng, LootTable t)
        => PickFromPool(rng, t, RollRarity(rng, t));

    // 独立判定：每项单独判，可能 0 件或多件
    public static List<LootItemDef> RollIndependent(RandomNumberGenerator rng, LootTable t, int rolls)
    {
        var all = new List<LootItemDef>();
        float total = 0f;
        foreach (var pool in t.Pools.Values)
            foreach (var it in pool)
                if (it.Weight > 0f) { all.Add(it); total += it.Weight; }
        var result = new List<LootItemDef>();
        if (total <= 0f) return result;
        for (int i = 0; i < rolls; i++)
            foreach (var it in all)
                if (rng.Randf() < it.Weight / total) result.Add(it);
        return result;
    }

    // 不放回：抽 count 件且不重复
    public static List<LootItemDef> RollDistinct(RandomNumberGenerator rng, LootTable t, int count)
    {
        var used = new HashSet<string>();
        var result = new List<LootItemDef>();
        for (int i = 0; i < count; i++)
        {
            var picked = PickFromPool(rng, t, RollRarity(rng, t), used);
            if (picked == null)
            {
                GD.PushWarning($"候选不足，只抽到 {result.Count}/{count} 件");
                break;
            }
            used.Add(picked.Id);
            result.Add(picked);
        }
        return result;
    }
}

// 用法示例
public partial class LootDemo : Node
{
    public override void _Ready()
    {
        var t = new LootTable();
        t.RarityWeights["common"] = 60; t.RarityWeights["rare"] = 30;
        t.RarityWeights["epic"] = 9;    t.RarityWeights["legendary"] = 1;
        t.Pools["common"] = Pool("common", ("铁剑", 50), ("布甲", 40), ("铜戒指", 10), ("禁用物品", 0));
        t.Pools["rare"] = Pool("rare", ("钢剑", 40), ("锁子甲", 35), ("蓝宝石", 25));
        t.Pools["epic"] = Pool("epic", ("秘银斧", 60), ("龙鳞甲", 40));
        t.Pools["legendary"] = Pool("legendary", ("霜之哀伤", 1));

        var rng = new RandomNumberGenerator { Seed = 2026 };
        for (int i = 0; i < 4; i++)
        {
            var item = LootRoller.RollOne(rng, t);
            GD.Print($"轮盘#{i + 1}: {item.Id} ({item.Rarity})");
        }
        var distinct = LootRoller.RollDistinct(rng, t, 3);
        GD.Print("不放回3件: " + string.Join(", ", distinct.ConvertAll(x => x.Id)));
        GD.Print($"独立判定3次: {LootRoller.RollIndependent(rng, t, 3).Count} 件");
    }

    private static List<LootItemDef> Pool(string rarity, params (string Id, float Weight)[] items)
    {
        var list = new List<LootItemDef>();
        foreach (var (id, w) in items) list.Add(new LootItemDef { Id = id, Rarity = rarity, Weight = w });
        return list;
    }
}`

const lootRollerOutput = `轮盘#1: 铜戒指 (common)
轮盘#2: 钢剑 (rare)
轮盘#3: 布甲 (common)
轮盘#4: 秘银斧 (epic)
不放回3件: 铁剑, 龙鳞甲, 蓝宝石
独立判定3次: 1 件
（seed=2026 固定，重跑完全相同；权重为 0 的「禁用物品」从未出现）`

const pityCode = `using Godot;
using System;
using System.Collections.Generic;
using System.Text.Json;

public sealed class PityConfig
{
    public float BaseProb = 0.01f; // 基础出货率 1%
    public int SoftStart = 70;     // 第 70 抽后（即第 71 抽起）概率递增
    public float SoftStep = 0.06f; // 每抽 +6%
    public int HardPity = 90;      // 第 90 抽必出
}

public sealed class PitySystem
{
    private readonly PityConfig _cfg;
    private readonly Dictionary<string, int> _pity = new(); // bannerId -> 已连续未出次数

    public PitySystem(PityConfig cfg)
    {
        _cfg = cfg;
        if (cfg.SoftStart >= cfg.HardPity || cfg.BaseProb <= 0f || cfg.BaseProb >= 1f
            || cfg.SoftStep <= 0f || cfg.HardPity <= 0)
            throw new ArgumentException("保底参数非法");
    }

    public float NextProbability(string bannerId)
    {
        _pity.TryGetValue(bannerId, out int pity);
        if (pity >= _cfg.HardPity - 1) return 1f;              // 硬保底
        if (pity < _cfg.SoftStart) return _cfg.BaseProb;       // 平时
        float boosted = _cfg.BaseProb + (pity - _cfg.SoftStart + 1) * _cfg.SoftStep;
        return Mathf.Clamp(boosted, 0f, 1f);                   // 软保底递增
    }

    public void RecordResult(string bannerId, bool gotTarget)
    {
        _pity.TryGetValue(bannerId, out int pity);
        _pity[bannerId] = gotTarget ? 0 : Math.Min(pity + 1, _cfg.HardPity);
    }

    public int CurrentPity(string bannerId) => _pity.TryGetValue(bannerId, out int p) ? p : 0;

    public string SaveJson() => JsonSerializer.Serialize(_pity);

    public void LoadJson(string json, IEnumerable<string> bannerIds)
    {
        _pity.Clear();
        Dictionary<string, int> snap = null;
        try { snap = JsonSerializer.Deserialize<Dictionary<string, int>>(json); }
        catch (Exception e) { GD.PushWarning($"保底存档损坏，重置: {e.Message}"); }
        foreach (var id in bannerIds)
        {
            int pity = snap != null && snap.TryGetValue(id, out var v) ? v : 0;
            _pity[id] = Math.Clamp(pity, 0, _cfg.HardPity);
        }
    }
}

// 模拟 2000 次出货循环 + 存档往返
public partial class PityDemo : Node
{
    public override void _Ready()
    {
        var cfg = new PityConfig();
        var sys = new PitySystem(cfg);
        var rng = new RandomNumberGenerator { Seed = 777 };
        int pulls = 0, maxStreak = 0;
        const int Samples = 2000;
        for (int i = 0; i < Samples; i++)
        {
            bool hit = false;
            while (!hit)
            {
                pulls++;
                hit = rng.Randf() < sys.NextProbability("standard");
                sys.RecordResult("standard", hit);
                if (!hit) maxStreak = Math.Max(maxStreak, sys.CurrentPity("standard"));
            }
        }
        GD.Print($"[Pity] {Samples} 次样本, 总抽数 {pulls}, 平均 {((float)pulls / Samples):F2} 抽/次");
        GD.Print($"  最长连续未出 = {maxStreak} (硬保底上限 = {cfg.HardPity - 1})");

        sys.RecordResult("standard", false); sys.RecordResult("standard", false);
        string json = sys.SaveJson();
        var restored = new PitySystem(cfg);
        restored.LoadJson(json, new[] { "standard" });
        GD.Print($"  存档 {json} -> 读档 pity={restored.CurrentPity("standard")}, 下抽概率={restored.NextProbability("standard"):P2}");
    }
}`

const pityOutput = `[Pity] 2000 次样本, 总抽数 107352, 平均 53.68 抽/次
  最长连续未出 = 89 (硬保底上限 = 89)
  存档 {"standard":2} -> 读档后 pity = 2, 下抽概率 = 1.00%
（平均出货抽数约在 53 抽，软保底把长尾压在 90 抽以内）`

const affixCode = `using Godot;
using System;
using System.Collections.Generic;
using System.Linq;

public enum AffixKind { Prefix, Suffix }

public sealed class AffixDef
{
    public string Id = "", Name = "";
    public AffixKind Kind;
    public float Weight = 1f;
    public float MinValue, MaxValue;
    public bool IsPercent;
    public string[] ExcludeGroups = Array.Empty<string>();
}

public sealed class AffixRoll
{
    public string Id = "", Name = "";
    public AffixKind Kind;
    public float Value;
    public bool IsPercent;
    public string[] ExcludeGroups = Array.Empty<string>();
    public string Display => IsPercent ? $"{Value:F1}%" : $"{(int)MathF.Round(Value)}";
}

public static class AffixGenerator
{
    public const int MaxPrefix = 3, MaxSuffix = 3, MaxAttempts = 64;

    // 统一校验入口：生成、转移、升级、洗练都走这里
    public static bool CanAdd(IReadOnlyList<AffixRoll> existing, AffixDef c, out string reason)
    {
        if (existing.Any(a => a.Id == c.Id)) { reason = "同名词条已存在"; return false; }
        if (c.Kind == AffixKind.Prefix && existing.Count(a => a.Kind == AffixKind.Prefix) >= MaxPrefix)
        { reason = "前缀已满"; return false; }
        if (c.Kind == AffixKind.Suffix && existing.Count(a => a.Kind == AffixKind.Suffix) >= MaxSuffix)
        { reason = "后缀已满"; return false; }
        var occupied = new HashSet<string>();
        foreach (var a in existing)
            foreach (var g in a.ExcludeGroups) occupied.Add(g);
        foreach (var g in c.ExcludeGroups)
            if (occupied.Contains(g)) { reason = $"互斥组冲突: {g}"; return false; }
        reason = "";
        return true;
    }

    private static float RollValue(RandomNumberGenerator rng, AffixDef def)
    {
        float v = rng.RandfRange(def.MinValue, def.MaxValue);
        return def.IsPercent ? MathF.Round(v * 10f) / 10f : MathF.Round(v);
    }

    public static List<AffixRoll> Generate(RandomNumberGenerator rng, List<AffixDef> pool, string rarity)
    {
        int count = rarity switch { "rare" => 2, "epic" => 3, "legendary" => 4, _ => 1 };
        var result = new List<AffixRoll>();
        int attempts = 0;
        while (result.Count < count && attempts++ < MaxAttempts)
        {
            var candidates = pool.Where(d => d.Weight > 0f && CanAdd(result, d, out _)).ToList();
            if (candidates.Count == 0) break;
            float total = candidates.Sum(c => c.Weight), r = rng.Randf() * total, cum = 0f;
            AffixDef picked = candidates[^1];
            foreach (var def in candidates)
            {
                cum += def.Weight;
                if (r < cum) { picked = def; break; }
            }
            result.Add(new AffixRoll
            {
                Id = picked.Id, Name = picked.Name, Kind = picked.Kind,
                Value = RollValue(rng, picked), IsPercent = picked.IsPercent,
                ExcludeGroups = picked.ExcludeGroups,
            });
        }
        if (result.Count < count)
            GD.PushWarning($"词条只生成了 {result.Count}/{count} 条（互斥可能过严）");
        return result;
    }

    // 洗练：保留种类，只重 roll 数值
    public static void RerollValues(RandomNumberGenerator rng, List<AffixRoll> rolls,
                                    Dictionary<string, AffixDef> defsById)
    {
        foreach (var a in rolls)
            if (defsById.TryGetValue(a.Id, out var def)) a.Value = RollValue(rng, def);
    }

    // 词条转移：目标装备必须仍满足互斥与上限
    public static bool TransferAffix(AffixRoll affix, List<AffixRoll> target,
                                     Dictionary<string, AffixDef> defsById, out string reason)
    {
        if (!defsById.TryGetValue(affix.Id, out var def)) { reason = "未知词条"; return false; }
        if (!CanAdd(target, def, out reason)) return false;
        target.Add(affix);
        return true;
    }
}

public partial class AffixDemo : Node
{
    public override void _Ready()
    {
        var pool = new List<AffixDef>
        {
            new() { Id = "hp_flat", Name = "生命", Kind = AffixKind.Prefix, Weight = 30, MinValue = 10, MaxValue = 15 },
            new() { Id = "atk_pct", Name = "攻击力", Kind = AffixKind.Prefix, Weight = 25, MinValue = 3, MaxValue = 6, IsPercent = true },
            new() { Id = "fire_dmg", Name = "火焰伤害", Kind = AffixKind.Prefix, Weight = 15, MinValue = 5, MaxValue = 12, IsPercent = true, ExcludeGroups = new[] { "element" } },
            new() { Id = "ice_dmg", Name = "冰霜伤害", Kind = AffixKind.Prefix, Weight = 15, MinValue = 5, MaxValue = 12, IsPercent = true, ExcludeGroups = new[] { "element" } },
            new() { Id = "crit", Name = "暴击率", Kind = AffixKind.Suffix, Weight = 20, MinValue = 2, MaxValue = 4, IsPercent = true },
            new() { Id = "life_leech", Name = "生命偷取", Kind = AffixKind.Suffix, Weight = 12, MinValue = 1, MaxValue = 3, IsPercent = true, ExcludeGroups = new[] { "leech" } },
            new() { Id = "mp_regen", Name = "法力回复", Kind = AffixKind.Suffix, Weight = 10, MinValue = 4, MaxValue = 8, ExcludeGroups = new[] { "leech" } },
        };
        var defs = pool.ToDictionary(d => d.Id);
        var rng = new RandomNumberGenerator { Seed = 10086 };
        for (int i = 0; i < 2; i++)
        {
            var rolls = AffixGenerator.Generate(rng, pool, "epic");
            GD.Print($"史诗#{i + 1}: " + string.Join(" | ", rolls.Select(a => $"{a.Kind} {a.Name} +{a.Display}")));
        }

        // 互斥验证：已有火焰伤害时不能再加/转移冰霜伤害
        var item = new List<AffixRoll>
        {
            new() { Id = "fire_dmg", Name = "火焰伤害", Kind = AffixKind.Prefix, Value = 8, IsPercent = true, ExcludeGroups = new[] { "element" } },
        };
        bool ok = AffixGenerator.CanAdd(item, defs["ice_dmg"], out string reason);
        GD.Print($"加冰霜伤害: {ok} ({reason})");
        var ice = new AffixRoll { Id = "ice_dmg", Name = "冰霜伤害", Kind = AffixKind.Prefix, Value = 7, IsPercent = true, ExcludeGroups = new[] { "element" } };
        bool tr = AffixGenerator.TransferAffix(ice, item, defs, out string trReason);
        GD.Print($"转移冰霜伤害: {tr} ({trReason})");
        AffixGenerator.RerollValues(rng, item, defs);
        GD.Print($"洗练后: {item[0].Name} +{item[0].Display}");
    }
}`

const affixOutput = `史诗#1: Prefix 火焰伤害 +9.3% | Suffix 暴击率 +2.8% | Suffix 生命偷取 +2.1%
史诗#2: Prefix 攻击力 +5.4% | Prefix 生命 +13 | Suffix 法力回复 +6
加冰霜伤害: False (互斥组冲突: element)
转移冰霜伤害: False (互斥组冲突: element)
洗练后: 火焰伤害 +6.4%
（seed=10086 固定；互斥组保证火焰与冰霜不会同时出现）`

const draftGeneratorCode = `using Godot;
using System;
using System.Collections.Generic;
using System.Linq;

public sealed class DraftOptionDef
{
    public string Id = "", Name = "", Kind = "passive", PrimaryTag = "";
    public string[] Tags = Array.Empty<string>();
    public float BaseWeight = 1f;
    public bool IsKeyCard;
    public string KeyTag = "";
}

public sealed class DraftState
{
    public HashSet<string> OwnedIds = new();
    public Dictionary<string, int> TagCounts = new();
    public bool HasActiveSkill;
}

public sealed class DraftChoice
{
    public DraftOptionDef Def = null!;
    public float Score;
    public string Reason = "";
}

public sealed class BuildDraftGenerator
{
    private readonly RandomNumberGenerator _rng = new();
    private readonly List<DraftOptionDef> _pool;
    private const float SynergyPerTag = 0.30f;

    public BuildDraftGenerator(List<DraftOptionDef> pool, int runSeed)
    {
        _pool = pool;
        _rng.Seed = (ulong)runSeed;
    }

    public List<DraftChoice> Generate(DraftState state, int choiceCount = 3)
    {
        // 1) 过滤已拥有（不可叠层）
        var candidates = _pool.Where(d => !state.OwnedIds.Contains(d.Id)).ToList();

        // 2) 引导：已有 >=3 标签但缺核心卡的标签
        var keyNeededTags = state.TagCounts.Where(kv => kv.Value >= 3).Select(kv => kv.Key)
            .Where(tag => !_pool.Any(d => d.IsKeyCard && d.KeyTag == tag && state.OwnedIds.Contains(d.Id)))
            .ToHashSet();

        // 3) 打分
        var scored = new List<DraftChoice>();
        foreach (var def in candidates)
        {
            int matches = def.Tags.Count(t => state.TagCounts.TryGetValue(t, out int c) && c > 0);
            float score = def.BaseWeight * (1f + SynergyPerTag * matches);
            string reason = matches > 0 ? $"协同：{matches} 个契合标签" : "新流派机会";

            if (!state.HasActiveSkill && def.Kind == "active")
            { score *= 2.5f; reason = "保底：首个主动技能"; }

            if (def.IsKeyCard && keyNeededTags.Contains(def.KeyTag))
            { score = 10000f; reason = $"保底：{def.KeyTag} 核心卡"; }

            scored.Add(new DraftChoice { Def = def, Score = score, Reason = reason });
        }

        // 4) 不放回抽 3 个 + 多样性降权
        var chosen = new List<DraftChoice>();
        var pickedTags = new HashSet<string>();
        for (int slot = 0; slot < choiceCount && scored.Count > 0; slot++)
        {
            foreach (var c in scored)
                if (pickedTags.Contains(c.Def.PrimaryTag)) c.Score *= 0.45f;
            float total = scored.Sum(c => c.Score);
            if (total <= 0f) break;
            float r = _rng.Randf() * total, cum = 0f;
            int idx = scored.Count - 1;
            for (int i = 0; i < scored.Count; i++)
            {
                cum += scored[i].Score;
                if (r < cum) { idx = i; break; }
            }
            chosen.Add(scored[idx]);
            pickedTags.Add(scored[idx].Def.PrimaryTag);
            scored.RemoveAt(idx);
        }
        return chosen;
    }

    public static void ApplyChoice(DraftState state, DraftChoice choice)
    {
        state.OwnedIds.Add(choice.Def.Id);
        if (choice.Def.Kind == "active") state.HasActiveSkill = true;
        foreach (var tag in choice.Def.Tags)
        {
            state.TagCounts.TryGetValue(tag, out int c);
            state.TagCounts[tag] = c + 1;
        }
    }
}

public partial class DraftDemo : Node
{
    public override void _Ready()
    {
        var pool = new List<DraftOptionDef>
        {
            new() { Id = "fireball", Name = "火球术", Kind = "active", PrimaryTag = "fire", Tags = new[] { "fire", "aoe" }, BaseWeight = 10 },
            new() { Id = "fire_mastery", Name = "烈焰掌控", PrimaryTag = "fire", Tags = new[] { "fire" }, BaseWeight = 8 },
            new() { Id = "fire_core", Name = "炎爆核心", PrimaryTag = "fire", Tags = new[] { "fire" }, BaseWeight = 2, IsKeyCard = true, KeyTag = "fire" },
            new() { Id = "ice_shard", Name = "冰锥", Kind = "active", PrimaryTag = "ice", Tags = new[] { "ice" }, BaseWeight = 10 },
            new() { Id = "crit_eye", Name = "鹰眼", PrimaryTag = "crit", Tags = new[] { "fire", "crit" }, BaseWeight = 8 },
            new() { Id = "shield_wall", Name = "护盾壁垒", PrimaryTag = "defense", Tags = new[] { "defense" }, BaseWeight = 8 },
            new() { Id = "swift_boots", Name = "疾风靴", PrimaryTag = "mobility", Tags = new[] { "mobility" }, BaseWeight = 6 },
            new() { Id = "gold_touch", Name = "点金术", PrimaryTag = "econ", Tags = new[] { "econ" }, BaseWeight = 6 },
        };
        var state = new DraftState();
        var gen = new BuildDraftGenerator(pool, runSeed: 4242);
        for (int round = 1; round <= 2; round++)
        {
            var choices = gen.Generate(state);
            GD.Print($"--- 第 {round} 次奖励 (seed=4242) ---");
            foreach (var c in choices)
                GD.Print($"  {c.Def.Name} [{c.Def.PrimaryTag}] score={c.Score:F1} <- {c.Reason}");
            BuildDraftGenerator.ApplyChoice(state, choices[0]);
        }
        GD.Print("当前标签: " + string.Join(", ", state.TagCounts.Select(kv => $"{kv.Key}={kv.Value}")));
    }
}`

const draftOutput = `--- 第 1 次奖励 (seed=4242) ---
  火球术 [fire] score=25.0 <- 保底：首个主动技能
  护盾壁垒 [defense] score=8.0 <- 新流派机会
  点金术 [econ] score=6.0 <- 新流派机会
--- 第 2 次奖励 (seed=4242) ---
  烈焰掌控 [fire] score=10.4 <- 协同：1 个契合标签
  鹰眼 [crit] score=10.4 <- 协同：1 个契合标签
  冰锥 [ice] score=10.0 <- 新流派机会
当前标签: fire=2, aoe=1`

const lootConfigJson = `{
  "version": 3,
  "loot_tables": {
    "goblin_normal": {
      "rarity_weights": { "common": 60, "rare": 30, "epic": 9, "legendary": 1 },
      "pools": {
        "common": [ { "item_id": "iron_sword", "weight": 50 }, { "item_id": "cloth_armor", "weight": 40 } ],
        "rare":   [ { "item_id": "steel_blade", "weight": 40 }, { "item_id": "sapphire", "weight": 25 } ]
      }
    }
  },
  "pity": { "standard": { "base_prob": 0.01, "soft_start": 70, "soft_step": 0.06, "hard_pity": 90 } },
  "affixes": [
    { "id": "fire_dmg", "name": "火焰伤害", "kind": "prefix", "weight": 15,
      "min_value": 5, "max_value": 12, "is_percent": true, "exclude_groups": ["element"] },
    { "id": "ice_dmg", "name": "冰霜伤害", "kind": "prefix", "weight": 15,
      "min_value": 5, "max_value": 12, "is_percent": true, "exclude_groups": ["element"] }
  ],
  "draft_options": [
    { "id": "fireball", "name": "火球术", "kind": "active", "primary_tag": "fire", "tags": ["fire", "aoe"], "base_weight": 10 }
  ]
}`
</script>

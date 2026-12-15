<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">公平性与防刷：保底、防连败与防重复</h1>
          <p class="text-sm text-slate-500 mt-1">真随机不等于体验公平：用保底、PRD、冷却池与服务端权威把概率变成玩家信得过的规则</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 8/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 真随机 ≠ 体验公平 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          真随机 ≠ 体验公平
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数学上的「公平随机」要求每次判定独立同分布；但玩家感受到的公平来自<strong>体验</strong>：付出了时间或金钱，应当得到符合预期的回报，
          连续倒霉不应该无休止，别人能遇到的好运我也有合理机会遇到。损失厌恶会放大负面体验——同样是一次小概率事件，
          「99% 命中却 miss」带来的愤怒远大于「1% 暴击成功」带来的快乐。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">情境</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">纯数学表现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">玩家感知</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见对策</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">95% 命中连续 miss 2 次</td><td class="px-4 py-2 border border-slate-200 font-mono">0.25%</td><td class="px-4 py-2 border border-slate-200">「这游戏命中率是假的」</td><td class="px-4 py-2 border border-slate-200">命中保底 / 防连空补偿</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">30% 暴击 8 次不暴</td><td class="px-4 py-2 border border-slate-200 font-mono">5.76%</td><td class="px-4 py-2 border border-slate-200">「脸黑，被针对了」</td><td class="px-4 py-2 border border-slate-200">PRD 伪随机分布</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">抽卡 300 抽不出最高稀有</td><td class="px-4 py-2 border border-slate-200 font-mono">(1-p)³⁰⁰</td><td class="px-4 py-2 border border-slate-200">挫败、流失、投诉</td><td class="px-4 py-2 border border-slate-200">硬保底 / 软保底 / 大保底继承</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">连续两局拿到同一张废牌</td><td class="px-4 py-2 border border-slate-200 font-mono">取决于池大小</td><td class="px-4 py-2 border border-slate-200">「随机好无聊、重复」</td><td class="px-4 py-2 border border-slate-200">不放回抽样 / 冷却池 / 禁用最近 N 个</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          「公平」至少有三层：<strong>结果公平</strong>（长期分布符合公布概率）、<strong>体验公平</strong>（极端坏运气被约束在可接受范围）、
          <strong>程序公平</strong>（规则透明、可验证、对所有玩家一致）。后两层往往比第一层更影响留存，因此需要保底、防连败、防重复与可解释性。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            纯随机像每次请求都独立 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 决定成败，连败后仍可能一直失败；
            保底/防连败像给请求加了「失败重试 + 最大重试次数 + 指数退避」：用户感受到的是「最坏情况下也会有个底」。
            概率公示与日志像在 DevTools 里把每次判定结果打出来，而不是只丢给用户一个「失败」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            纯随机像 Go 里不带重试的远程调用，尾部延迟（长连败）必然发生；保底像带重试上限的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">retry</code> 策略，
            但状态必须持久化——<code class="bg-teal-100 px-1 rounded text-xs font-mono">golang.org/x/time/rate</code> 令牌桶的状态放在进程内存，重启即清零；
            抽卡保底计数若也放内存/本地，玩家重登就丢，必须像账本一样落库并用事务保护。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            抓娃娃机的「保夹」、咖啡店集满 10 杯送 1 杯、演唱会抽选制的「落选保底」——商家并不是让每次结果更随机，
            而是给消费者一个<strong>可预期的最坏情况</strong>。大家心里有底，才愿意继续玩下去。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>上一节
            <Link :route="'game-algo-rng-6-combat-rng'" text="战斗随机（PRD 与可复现战斗）" animation="none" size="small"
              class="p-0! text-sm! font-normal! text-blue-700! underline! hover:text-blue-900! bg-transparent! border-none! inline!" />
            已经推导过 PRD 的连败压缩效果；这一节把它放回「公平性设计」全景：抽卡保底、战斗防连败、防重复与服务端防刷。</p>
        </aside>
      </section>

      <!-- 2. 保底机制 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          保底机制：硬保底、软保底、大保底继承与持久化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          抽卡是最典型的「概率不够、规则来凑」。保底不是一个开关，而是一组<strong>状态机 + 概率曲线</strong>：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">机制</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">规则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点 / 注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>硬保底</strong></td>
                <td class="px-4 py-2 border border-slate-200">第 N 抽概率强制为 100%</td>
                <td class="px-4 py-2 border border-slate-200">最坏情况明确；N 前体验偏平，需要配合软保底</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>软保底</strong></td>
                <td class="px-4 py-2 border border-slate-200">从第 S 抽起每抽概率递增，到第 N 抽到达 100%</td>
                <td class="px-4 py-2 border border-slate-200">曲线平滑，避免「前面白给、最后一抽才出」</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>大保底 / 定轨</strong></td>
                <td class="px-4 py-2 border border-slate-200">抽到最高稀有但「歪了」下一次必中 UP</td>
                <td class="px-4 py-2 border border-slate-200">独立于 SSR 计数之外的第二个布尔状态</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>继承 / 持久化</strong></td>
                <td class="px-4 py-2 border border-slate-200">计数与必中状态跨卡池或跨设备保存，角色/账号级</td>
                <td class="px-4 py-2 border border-slate-200">必须明确哪些池继承、何时清零，并同步服务端</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          以常见的「基础 0.6%、第 74 抽起每抽 +6%、第 90 抽必出」为例，单抽 SSR 概率曲线如下（示意）：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">第几抽</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">SSR 概率</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">1 ~ 73</td><td class="px-4 py-2 border border-slate-200 font-mono">0.6%</td><td class="px-4 py-2 border border-slate-200">基础概率</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">74</td><td class="px-4 py-2 border border-slate-200 font-mono">6.6%</td><td class="px-4 py-2 border border-slate-200">软保底开始：0.6% + 1 x 6%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">75</td><td class="px-4 py-2 border border-slate-200 font-mono">12.6%</td><td class="px-4 py-2 border border-slate-200">0.6% + 2 x 6%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">80</td><td class="px-4 py-2 border border-slate-200 font-mono">42.6%</td><td class="px-4 py-2 border border-slate-200">0.6% + 7 x 6%</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">89</td><td class="px-4 py-2 border border-slate-200 font-mono">96.6%</td><td class="px-4 py-2 border border-slate-200">0.6% + 16 x 6%，接近必出但未封顶</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">90</td><td class="px-4 py-2 border border-slate-200 font-mono">100%</td><td class="px-4 py-2 border border-slate-200">硬保底，保证最迟第 90 抽出</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          两个状态要分开维护：<strong>SSR 计数</strong>（距上次 SSR 的抽数，出货清零）和<strong>大保底标记</strong>（上次 SSR 是否歪了，歪了则下次 SSR 必中 UP，命中后清除）。
          两者都按「账号 + 卡池」持久化到服务端，客户端只展示「距大保底还差 N 抽」。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：计数器与保底状态是账本，不是临时变量</strong><br/>
            把保底计数放在场景节点、局内对象或本地 <code class="bg-amber-100 px-1 rounded text-xs font-mono">PlayerPrefs</code> 里，会出现：重登清零、换设备丢失、改系统时间重置、卡池切换状态串味。
            正确做法是服务端按 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(accountId, bannerId)</code> 存 <code class="bg-amber-100 px-1 rounded text-xs font-mono">pity</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">guaranteed</code>，
            抽取扣费、判定、落库与发奖在同一事务内完成。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            软保底像考试评分里的「过程分」——越接近最后期限，补救机会越大；硬保底像「最迟开学前一定能选到课」的兜底名额；
            大保底继承像会员权益的「上次没抢到，下次优先」——前提是系统真的把你的资格记在账号上，而不是记在一张会弄丢的便签纸。</p>
        </aside>
      </section>

      <!-- 3. SoftPityGacha 实战 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          实战一：SoftPityGacha 计数器与递增概率
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这个类把三种保底放在一起：<strong>软保底递增</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SsrRateAt</code>）、
          <strong>硬保底</strong>（第 90 抽 100%）、<strong>大保底继承</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_guaranteedByBanner</code>）。
          注意出货分支里两件事同时发生：SSR 计数清零 + 大保底标记按是否歪了更新。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="softPityCode" title="SoftPityGacha.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">用固定随机种子连续抽 100 次的输出示意：</p>
        <div class="mb-4">
          <Code language="text" :code="softPityOutput" title="📟 抽取日志（示意）" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">环节</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">该做什么</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见漏项</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">抽前</td>
                <td class="px-4 py-2 border border-slate-200">校验货币、读取脏数据保护后的 pity/guaranteed，计算 pullNo = pity + 1</td>
                <td class="px-4 py-2 border border-slate-200">先加计数再判定，或忘记限制 pity 上限</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">判定</td>
                <td class="px-4 py-2 border border-slate-200">按 pullNo 计算概率；SSR 时再判 50/50 或大保底</td>
                <td class="px-4 py-2 border border-slate-200">保底命中仍走 50/50；未命中提前重置计数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">抽后</td>
                <td class="px-4 py-2 border border-slate-200">SSR：pity=0，guaranteed=!featured；非 SSR：pity=pullNo，guaranteed 不变</td>
                <td class="px-4 py-2 border border-slate-200">出了 SSR 忘记清零；歪了忘记置 true；命中 UP 忘记清 false</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">展示</td>
                <td class="px-4 py-2 border border-slate-200">显示「再 N 抽必出」并在抽后刷新；隐藏内部概率曲线说明放规则页</td>
                <td class="px-4 py-2 border border-slate-200">用客户端自己算的计数显示，和服务端不一致</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把保底逻辑写成不依赖 Godot 节点的纯 C# 类，便于用固定种子做边界测试：
            检查「第 90 抽必出」「出 SSR 后下一抽回到 0.6%」「歪了之后下一次 SSR 必为 UP」「大保底命中后标记清除」「pity + guaranteed 导出再导入后结果一致」。
            服务端与客户端使用同一份规则表，但<strong>只以服务端判定为准</strong>。</p>
        </aside>
      </section>

      <!-- 4. 战斗防连败 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          战斗防连败与 Streak Breaker
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          PRD 解决的是「单条概率」的连败尾部；<strong>Streak Breaker（连败保护）</strong>则是更通用的补丁：
          某个判定连续失败 K 次后，下一次成功率获得线性提升，直到成功或达到上限；
          它不要求长期均值严格等于名义值，而是明确接受「额外补偿」，目标是最坏体验有底。
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>适用场景</strong>：低概率命中/闪避/掉落/控制抵抗；连续 miss 会让玩家产生「系统坏了」的错觉时。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>参数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxMissStreak</code>（从第几次连败开始补偿）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">liftPerMiss</code>（每败 +多少）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxLift</code>（补偿上限，防止变成必中）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态按攻击者独立</strong>：玩家角色一条、每个敌人各自一条，不要多个单位共用同一个计数器，否则 A 的连败会给 B 叠补偿。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>玩家/敌人对称性</strong>：PVP 必须对双方使用完全相同的规则与上限；PVE 可以只对玩家生效作为「新手保护」，但要在设计文档与概率说明里写明，Boss 特殊机制也不要悄悄破坏对称性。最稳的做法是同一套类，给玩家和敌人各自实例化。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="antiStreakCode" title="AntiStreakRng.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">固定参数模拟 100 万次（示意，实际数值以你的模拟为准）：</p>
        <div class="mb-4">
          <Code language="text" :code="antiStreakOutput" title="📟 纯随机 vs 防连败（base=25%）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            防连败像接口请求失败后的重试策略：前几次失败按原样重试，连续失败后放宽超时或切换备用线路，但有一个重试上限——
            既不保证每次都成功，也不允许无限失败。区别是游戏里要显式管理「按哪个角色/哪个技能」计数，并写进战斗日志。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：补偿过强会破坏难度与竞技公平</strong><br/>
            例如把「3 连 miss 后下一击必中」用于 80% 命中、每次攻击都触发的场景，实际命中率会被抬到 90% 以上，原本按 80% 设计的 Boss 战难度直接失守；
            PVP 里若只给连败方补偿，就成了隐形的「弱势追赶」，高段位玩家会感觉被系统针对。
            经验法则：补偿上限不超过基础概率的 1.5~2 倍，且用模拟把<strong>实际有效概率</strong>校准回设计目标附近。</p>
        </aside>
      </section>

      <!-- 5. PRD 伪随机分布 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          PRD 伪随机分布：Dota 暴击的 C 常数表
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Warcraft 3 / Dota 2 的暴击、闪避、眩晕等概率使用 <strong>PRD（Pseudo-Random Distribution）</strong>：
          每次失败后下一次成功概率按线性递增，成功后重置。它既有连败保护，又能保证<strong>长期平均恰好等于名义概率</strong>，
          所以比硬性「第 N 次必中」更适合战斗判定。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          形式化：设名义概率为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">p</code>，第 n 次失败后的下一次判定概率为
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">P(n) = min(1, C * n)</code>（n 从 1 开始）。
          常数 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">C</code> 通过「期望判定次数 = 1/p」解出，常见取值表如下：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">名义概率 p</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">5%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">10%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">15%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">20%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">25%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">30%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">40%</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">50%</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.003802</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.014746</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.032221</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.055704</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.084744</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.118949</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.201547</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">0.302103</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          以 p=25% 为例：第一次判定概率只有 8.47%，连续失败后依次变成 16.95%、25.42%……直到保底；成功后立刻回到 8.47%。
          这解释了为什么 Dota 里「连续暴击」很少见，而「很久不暴击」也几乎不会发生。
          注意 PRD 只适合<strong>频繁重复的单条判定</strong>（普攻暴击、闪避、被动触发），不要拿它当抽卡保底——两者对「第 90 抽必出」的语义完全不同。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="prdCode" title="PrdChance.cs（查表 + 数值求解）" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            PRD 像表单校验里的「连续失败后放宽策略」：第一次 8.47% 通过，失败次数越多下一次通过率越高，通过后重置；
            而线性同余的「保底必中」像 loading 进度条到 90% 直接完成——PRD 的曲线更平滑，玩家的体感更自然。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            PRD 的「失败递增、成功重置」很像 Go 客户端里的<strong>熔断/退避状态机</strong>（连续失败后调整策略，成功后恢复）；
            它天然是每个战斗单位一份的状态，需要随战斗存档/回放日志保存 <code class="bg-teal-100 px-1 rounded text-xs font-mono">failCount</code>，
            就像后端按 key 维护每连接的重试状态，不能全局共用一个计数器。</p>
        </aside>
      </section>

      <!-- 6. 防止连续重复 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          防止连续重复：不放回抽样、冷却池与禁用最近 N 个
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          人脑对「重复」极其敏感：同一张地图连出、同一敌人波次连刷、同一道具连续掉落，都会让随机显得廉价。
          三种常用防重复手段从强到弱：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">特点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>不放回抽样</strong></td>
                <td class="px-4 py-2 border border-slate-200">抽中即从可用池移除，抽完再洗牌重填（如俄罗斯方块 7-bag）</td>
                <td class="px-4 py-2 border border-slate-200">一轮内绝不重复，分布最整齐</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>冷却池</strong></td>
                <td class="px-4 py-2 border border-slate-200">某项抽中后进入 N 轮/秒冷却，期间权重为 0</td>
                <td class="px-4 py-2 border border-slate-200">允许不同项按权重交错，节奏自然</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>禁用最近 N 个</strong></td>
                <td class="px-4 py-2 border border-slate-200">维护最近 N 次结果队列，候选池排除队列内的项</td>
                <td class="px-4 py-2 border border-slate-200">简单通用；候选不足时需放宽限制</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HistoryPool</code> 把「禁用最近 N 个」和权重抽结合：
          先剔除最近窗口内的结果，再按权重落点；所有项都在窗口里（例如候选种类少于窗口大小）时自动放宽限制，避免死循环或返回空。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="historyPoolCode" title="HistoryPool.cs（通用防重复池）" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="historyPoolOutput" title="📟 window=2 的抽取序列（权重 A=50 B=30 C=20 D=10）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            单位食堂一周菜谱不会连做两天同一道菜（禁用最近 2 个），热门菜多出现几次（权重），但也不能天天有（冷却）。
            如果菜单上只剩 1 道菜，那就只能放宽规则——游戏里的「候选池不足」也要有同样的退让逻辑。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：防重复状态不持久化等于没做</strong><br/>
            最近历史、冷却剩余、已抽集合若只存在内存，玩家退出重进后立刻能抽到刚出过的稀有奖励，或者通过反复刷新界面刷出想要的组合。
            把最近 N 个 / 冷却表放进存档或服务端状态，并与随机种子一起绑定到账号/对局。</p>
        </aside>
      </section>

      <!-- 7. 匹配、ELO 与 MM 公平 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          匹配、ELO 与 MM 公平（简述）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          随机性不只存在于战斗与抽卡，匹配系统同样在回答「公平吗」。最经典的 ELO 评分：
        </p>
        <div class="mb-4">
          <Code language="text" :code="eloFormula" title="🧮 ELO 公式" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>期望胜率 E</strong> 由分差决定：分差 400 分时高分方 E ≈ 0.91；分差 0 时 E = 0.5。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>K 因子</strong>决定单局分数变动：新手用大 K（快速定位），高分段用小 K（稳定）；常见 K=16~32。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>团队赛</strong>先把两边评分取平均，再按 ELO 计算每个队员的增减；位置/角色对胜负影响大时应使用角色分或 Glicko 等更复杂模型。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可见分 vs 隐藏 MMR</strong>：可见段位负责奖励与成就感，隐藏 MMR 负责匹配；两者分离可避免「掉段故意炸鱼」并让匹配更准。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>匹配队列</strong>：按 MMR 排序取邻近对手/队友；等待时间越长逐步放宽分差窗口（例如每秒 +10 分，封顶 ±400），在排队时长与对局质量间权衡。双方胜率接近 50% 是目标，但不要为了「强行 50%」做暗箱操作。</span></li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例（K=32）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Ra / Rb</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Ea</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">A 胜 / A 负 分数变化</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">旗鼓相当</td><td class="px-4 py-2 border border-slate-200 font-mono">1200 / 1200</td><td class="px-4 py-2 border border-slate-200 font-mono">0.50</td><td class="px-4 py-2 border border-slate-200 font-mono">+16 / -16</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">高分方被挑战</td><td class="px-4 py-2 border border-slate-200 font-mono">1400 / 1200</td><td class="px-4 py-2 border border-slate-200 font-mono">0.76</td><td class="px-4 py-2 border border-slate-200 font-mono">+7.7 / -24.3</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            匹配服务像 Go 后端的「<strong>带权队列 + 定时重排</strong>」：玩家入队后写入按 MMR 排序的队列（可用 Redis ZSET 或内存有序结构），
            匹配器周期性从队首取窗口内的人；分数更新与对局结算需要事务/乐观锁，保证同一局双方加减分一致、不会重复结算。
            抽卡保底同理——服务端权威、按账号落库、幂等请求，别把关键状态交给客户端。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>匹配公平的核心指标不是「每局都势均力敌」，而是<strong>长期胜率与分段的匹配度</strong>：
            同分段对局胜率应围绕 50% 波动且方差可控；新号定位赛、回归玩家、组队加成、服务器区域延迟都会影响公平，需要单独监控而非只调一个 ELO 数。</p>
        </aside>
      </section>

      <!-- 8. 可解释性与防刷 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          可解释性与防刷：概率公示、战斗日志与服务端权威
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          公平感来自「规则可查、结果可解释」。概率公示不是把内部配置表一股脑贴出来，而是用玩家能理解的规则说明：
          基础概率、软保底起点与每抽增量、硬保底上限、UP 概率、大保底是否继承及继承范围、当前计数与「再 N 抽必出」。
          同时在规则页标注<strong>规则版本号与生效时间</strong>，版本变更走公告。
        </p>

        <p class="text-slate-600 mb-4 leading-relaxed">
          战斗日志则应记录「可验证的判定证据」：战斗开始时的 seed 与算法版本；每次判定记录
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">roll</code> 值、当次阈值/概率、是否命中、补偿后的有效概率、计数器变化。
          玩家能回看「为什么没暴击」，开发能回放复现 bug，客服能核查争议。
        </p>

        <div class="mb-4">
          <Code language="text" :code="combatLogOutput" title="📟 可解释的战斗日志（示意）" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">「防刷」要防的是利用随机/存档漏洞套利。常见威胁与对策：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">威胁</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对策</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>SL 抽卡 / 刷词条</strong></td>
                <td class="px-4 py-2 border border-slate-200">抽前杀进程或断网重试，直到出好结果</td>
                <td class="px-4 py-2 border border-slate-200">服务端先判定并落库、扣费、发奖再播放动画；请求带幂等 ID</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>改本地存档/时钟</strong></td>
                <td class="px-4 py-2 border border-slate-200">改 pity 计数、系统时间刷每日或重置冷却</td>
                <td class="px-4 py-2 border border-slate-200">保底、冷却、每日次数由服务端保存与计时；客户端只读展示</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>连点/脚本刷请求</strong></td>
                <td class="px-4 py-2 border border-slate-200">高并发抽卡、重放领取奖励请求</td>
                <td class="px-4 py-2 border border-slate-200">限流、货币扣减与发奖原子化、幂等键去重、对账告警</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>篡改概率或日志</strong></td>
                <td class="px-4 py-2 border border-slate-200">改客户端资源/内存伪造高稀有结果或隐藏概率</td>
                <td class="px-4 py-2 border border-slate-200">概率表与判定在服务端；结算校验结果签名/回放；客户端仅表现</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>多设备不同步</strong></td>
                <td class="px-4 py-2 border border-slate-200">换设备/清数据后保底与防重复记录丢失</td>
                <td class="px-4 py-2 border border-slate-200">账号级持久化（pity、guaranteed、history、冷却）；登录时拉取</td>
              </tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>所有随机判定都走统一入口（如服务端 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RollService</code> 或单机版的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RunContext</code>），
            入口负责：记录 seed/版本 → 读取并校验计数器 → 判定 → 更新状态 → 写日志 → 返回结果。
            客户端不直接决定「出没出」，只根据服务端结果做表现；单机游戏也应把关键状态原子写盘，避免崩溃导致结果与计数不一致。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要为了留存暗中改概率</strong><br/>
            「新玩家前 10 抽必出」「长时间不登录提高出货率」「付费后降低概率」这类暗改一旦被数据挖掘或玩家统计发现，信任损失远大于短期收益；
            多地法规也要求抽卡概率与保底规则公示。若要做新手保护或回归福利，请以<strong>明示规则</strong>（独立新手池、活动页写清概率）实现，并保留历史版本记录。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">公平性与保底相关的线上事故，绝大多数来自状态管理和边界条件：</p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>用时间/局内状态混淆保底计数</strong></td>
                <td class="px-4 py-2 border border-slate-200">重登清空、跨天重置、改时钟重置、局内换卡池串味</td>
                <td class="px-4 py-2 border border-slate-200">账号 + 卡池维度持久化；服务端时间与版本；登录拉取</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>保底后忘记重置</strong></td>
                <td class="px-4 py-2 border border-slate-200">连续两抽出 SSR 仍被判必出；或第 91 抽还在吃保底</td>
                <td class="px-4 py-2 border border-slate-200">判定与状态更新封装在同一方法；pity=0 与 guaranteed 同步更新</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>暗中修改概率不告知</strong></td>
                <td class="px-4 py-2 border border-slate-200">玩家统计打脸、投诉与合规风险、信任崩塌</td>
                <td class="px-4 py-2 border border-slate-200">概率公示 + 规则版本；任何调整走公告；按版本记录日志</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>防连败导致难度失衡</strong></td>
                <td class="px-4 py-2 border border-slate-200">有效命中率远超设计值，PVP 单边补偿破坏公平</td>
                <td class="px-4 py-2 border border-slate-200">补偿设上限并模拟校准；PVP 双方同规则；PVE 保护需明示</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>跨设备存档丢失保底</strong></td>
                <td class="px-4 py-2 border border-slate-200">手机/PC 切换后大小保底消失，或被重复领取</td>
                <td class="px-4 py-2 border border-slate-200">pity 与 guaranteed 一起存服务端；导入导出完整状态；幂等</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">一个经典的反例（保底判断顺序错乱，抽 90 和重置写在错误分支）：</p>
        <div class="mb-4">
          <Code language="text" :code="badPityPseudo" title="❌ 反例伪代码（不要这样写）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：边界测试必须覆盖「第 N 抽」与「出货后下一抽」</strong><br/>
            推荐单测清单：① 从 0 开始连续未出货，第 89 抽非必中、第 90 抽 SSR；② 第 50 抽提前出 SSR 后，第 51 抽概率回到基础值；
            ③ 歪了小保底后，下一次 SSR 必为 UP，命中后 guarantee 变 false；④ 大保底状态下提前出 SSR 仍为 UP；
            ⑤ 抽前导出状态、重建对象导入，连续 100 次结果与不中断完全一致。抽卡类逻辑用固定种子跑 100 万次校验长期出货率。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            保底计数像购物车的持久化：只放在组件 <code class="bg-purple-100 px-1 rounded text-xs font-mono">ref</code> 里，刷新就没了；放在 localStorage 里，换浏览器又没了。
            正确做法是登录后以服务端账户数据为准，本地只做缓存与展示；提交订单（抽卡）时必须由服务端校验并扣减，避免重复提交。</p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>公平分层</strong>：结果公平（长期分布）+ 体验公平（尾部有底）+ 程序公平（透明可验证），后两者靠保底、防连败、防重复与日志实现。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>抽卡保底</strong>：硬保底 N 抽必出、软保底从 S 抽起递增、大保底记录上次是否歪；SSR 计数与 guaranteed 按 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(account, banner)</code> 持久化，出货后两者正确重置/继承。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>战斗防连败</strong>：Streak Breaker 连续失败 K 次后逐次提升概率并封顶；每单位独立实例；PVP 必须双方对称，PVE 保护要明示；用模拟校准有效概率与难度。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>PRD</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">P(n)=min(1, C*n)</code>，C 查表或按期望 1/p 数值求解；成功重置、失败递增，长期均值等于名义概率，适合高频单条判定。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>防重复</strong>：不放回抽样、冷却池、禁用最近 N 个；候选不足时放宽限制而非空返回；最近历史与冷却也要持久化。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>匹配与防刷</strong>：ELO/Glicko + 隐藏 MMR + 随时间放宽的匹配窗口；抽卡与关键随机由服务端权威判定、事务落库、幂等限流、概率公示、战斗日志可回放。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="summaryDiagram" title="🧭 公平性与防刷设计口诀" :hiddenToolbar="true" />
        </div>

        <div class="flex flex-wrap gap-3">
          <Link :route="'game-algo-opt-1-pathfinding'" text="下一节：寻路基础：BFS / Dijkstra / A*" animation="none" size="small"
            class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
        </div>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'game-algo-rng-7-roguelike'" text="← 上一节：Roguelike 随机" animation="none" size="small"
          class="p-0! text-sm! font-normal! text-slate-500! hover:text-cyan-600! bg-transparent! border-none! inline!" />
        <Link :route="'game-algo-opt-1-pathfinding'" text="下一节：寻路基础：BFS / Dijkstra / A* →" animation="none" size="small"
          class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "真随机 ≠ 体验公平" },
  { id: "sec-2", name: "保底机制" },
  { id: "sec-3", name: "SoftPityGacha 实战" },
  { id: "sec-4", name: "战斗防连败" },
  { id: "sec-5", name: "PRD 伪随机分布" },
  { id: "sec-6", name: "防止连续重复" },
  { id: "sec-7", name: "匹配、ELO 与 MM" },
  { id: "sec-8", name: "可解释性与防刷" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// ===== 图示 / 公式 / 伪代码 =====
const eloFormula = `ELO 期望胜率与分数更新

  Ea = 1 / (1 + 10 ^ ((Rb - Ra) / 400))
  Eb = 1 - Ea

  赛后：
  Ra' = Ra + K * (S - Ea)
  Rb' = Rb + K * (1 - S - Eb)     // S=1 表示 A 胜，0 表示 A 负，0.5 平局

例（K=32）：
  Ra=1200, Rb=1200  -> Ea=0.50 -> A 胜 +16, A 负 -16
  Ra=1400, Rb=1200  -> Ea=0.76 -> A 胜 +7.7, A 负 -24.3

匹配队列（隐蔽 MMR）：
  mmrWindow(t) = baseWindow + growPerSecond * waitSeconds   // 封顶避免无限放宽
  从队列取 |mmr - myMmr| <= mmrWindow(t) 的对手/队友，时间越长窗口越大`

const softPityCode = `using System;
using System.Collections.Generic;

public enum GachaRarity { R, SR, SSR }

public sealed class GachaResult
{
    public string ItemId = "";
    public GachaRarity Rarity;
    public bool WasSoftPity;
    public bool WasHardPity;
    public bool Featured;      // 是否命中 UP
    public int PullNumber;     // 本池累计第几抽
    public int PityAfter;      // 抽后距硬保底还差几抽（展示用）
}

public sealed class SoftPityConfig
{
    public double BaseSsrRate = 0.006;   // 基础 0.6%
    public int SoftPityStart = 74;       // 第 74 抽起软保底
    public double SoftPityStep = 0.06;   // 每抽 +6%
    public int HardPity = 90;            // 第 90 抽必出
    public double FeaturedRate = 0.5;    // 50/50 UP
    public double SrRate = 0.051;
}

public sealed class SoftPityGacha
{
    private readonly SoftPityConfig _cfg;
    private readonly Random _rng;
    private readonly Dictionary<string, int> _pityByBanner = new();
    private readonly Dictionary<string, bool> _guaranteedByBanner = new();

    public SoftPityGacha(SoftPityConfig cfg, int seed)
    {
        _cfg = cfg;
        _rng = new Random(seed);
    }

    // 第 pull 抽的 SSR 概率（pull 从 1 开始）
    public double SsrRateAt(int pull)
    {
        if (pull >= _cfg.HardPity) return 1.0;
        if (pull < _cfg.SoftPityStart) return _cfg.BaseSsrRate;
        int softSteps = pull - _cfg.SoftPityStart + 1;
        return Math.Min(1.0, _cfg.BaseSsrRate + softSteps * _cfg.SoftPityStep);
    }

    public GachaResult Pull(string bannerId, string featuredId,
        IReadOnlyList<string> standardPool)
    {
        int before = _pityByBanner.GetValueOrDefault(bannerId, 0);
        int pullNo = before + 1;
        bool guaranteed = _guaranteedByBanner.GetValueOrDefault(bannerId, false);

        double rate = SsrRateAt(pullNo);
        bool ssr = _rng.NextDouble() < rate;

        var result = new GachaResult { PullNumber = pullNo };

        if (!ssr)
        {
            bool sr = _rng.NextDouble() < _cfg.SrRate;
            result.Rarity = sr ? GachaRarity.SR : GachaRarity.R;
            result.ItemId = sr ? "sr_weapon" : "r_weapon";
            _pityByBanner[bannerId] = pullNo;          // 计数 +1
            _guaranteedByBanner[bannerId] = guaranteed; // 大保底状态保持不变
            result.PityAfter = _cfg.HardPity - pullNo + 1;
            return result;
        }

        // 出了 SSR：先判定 UP（大保底直接命中）
        bool featured = guaranteed || _rng.NextDouble() < _cfg.FeaturedRate;
        result.Rarity = GachaRarity.SSR;
        result.Featured = featured;
        result.ItemId = featured
            ? featuredId
            : standardPool[_rng.Next(standardPool.Count)];
        result.WasSoftPity = pullNo >= _cfg.SoftPityStart && pullNo < _cfg.HardPity;
        result.WasHardPity = pullNo >= _cfg.HardPity;

        // 关键：出货后 SSR 计数清零，且大保底标记按结果更新
        _pityByBanner[bannerId] = 0;
        _guaranteedByBanner[bannerId] = !featured; // 歪了 -> 下次必 UP
        result.PityAfter = _cfg.HardPity;
        return result;
    }

    // 展示：再抽多少必出 SSR
    public int PullsUntilHardPity(string bannerId)
    {
        int pity = _pityByBanner.GetValueOrDefault(bannerId, 0);
        return Math.Max(0, _cfg.HardPity - pity);
    }

    // 跨设备同步：pity 与 guaranteed 必须一起导入导出
    public Dictionary<string, int> ExportPity() => new(_pityByBanner);
    public Dictionary<string, bool> ExportGuarantee() => new(_guaranteedByBanner);

    public void Import(string bannerId, int pity, bool guaranteed)
    {
        _pityByBanner[bannerId] = Math.Clamp(pity, 0, _cfg.HardPity - 1);
        _guaranteedByBanner[bannerId] = guaranteed;
    }
}`

const softPityOutput = `[Pull 1]   R    pity=1 -> 距硬保底 89 抽
[Pull 2]   SR   pity=2 -> 距硬保底 88 抽
...
[Pull 74]  R    rate=6.6%   soft pity 生效 (wasSoftPity 判定线)
[Pull 75]  R    rate=12.6%
...
[Pull 88]  SSR  item=standard_x  featured=false  pity复位=0  guaranteed=true
                (歪了：下次 SSR 必为 UP；本次 88 < 90，非 hard pity)
[Pull 1]   R    pity=1
...
[Pull 62]  SSR  item=featured_up   featured=true   guaranteed=false
                (大保底命中后清除标记；若未命中则恢复 50/50)
[Pull 90]  SSR  wasHardPity=true   (无论前面如何，第 90 抽必出)

边界：pity=89 时 PullsUntilHardPity() == 1；出货后第 91 抽 pullNo=1，重新按 0.6% 计算。`

const antiStreakCode = `using Godot;
using System;

// 连败/连空补偿：连续失败 maxMissStreak 次后，每次失败再提升 liftPerMiss
public sealed class AntiStreakRng
{
    private readonly RandomNumberGenerator _rng;
    private readonly double _baseChance;
    private readonly int _maxMissStreak;
    private readonly double _liftPerMiss;
    private readonly double _maxLift;

    public int ConsecutiveMisses { get; private set; }
    public int ConsecutiveHits { get; private set; }

    public AntiStreakRng(
        RandomNumberGenerator rng,
        double baseChance,
        int maxMissStreak = 5,
        double liftPerMiss = 0.10,
        double maxLift = 0.40)
    {
        _rng = rng;
        _baseChance = baseChance;
        _maxMissStreak = maxMissStreak;
        _liftPerMiss = liftPerMiss;
        _maxLift = maxLift;
    }

    // 当前这一掷实际使用的概率（写入战斗日志，便于解释）
    public double ChanceNow()
    {
        if (ConsecutiveMisses < _maxMissStreak) return _baseChance;
        int over = ConsecutiveMisses - _maxMissStreak + 1;
        double lift = Math.Min(_maxLift, over * _liftPerMiss);
        return Math.Min(1.0, _baseChance + lift);
    }

    public bool Roll(out double chanceUsed)
    {
        chanceUsed = ChanceNow();
        bool success = _rng.Randf() < (float)chanceUsed;

        if (success)
        {
            ConsecutiveHits++;
            ConsecutiveMisses = 0;
        }
        else
        {
            ConsecutiveMisses++;
            ConsecutiveHits = 0;
        }
        return success;
    }

    public void Reset()
    {
        ConsecutiveMisses = 0;
        ConsecutiveHits = 0;
    }
}

// 模拟时：纯随机用 rng.Randf() < base；防连败用 anti.Roll(out _)
// 各跑 100 万次，统计命中率、最长连空、10 连空次数（结果见下方输出）`

const antiStreakOutput = `纯随机 命中率=25.00% 最长连空=47 10连空次数=584
防连败 命中率=26.82% 最长连空=13 10连空次数=41

解读（示意数据，实际随参数变化）：
  - 名义 25% 不变，但最坏连空从 47 压到 13，长尾明显收敛
  - 代价是有效命中率略高于 25%（补贴失败者）
  - 若做 PVP，敌人/对手也用同一 AntiStreakRng 参数，保持对称
  - 若只给玩家补偿（PVE 新手保护），必须在规则说明里写明`

const prdCode = `using Godot;
using System;

// PRD：P(n) = min(1, C * n)；成功重置，失败递增
public sealed class PrdChance
{
    // 常见名义概率与 C 常数（按 期望次数 = 1/p 数值求解得到）
    private static readonly (double P, double C)[] Table =
    {
        (0.05, 0.003802), (0.10, 0.014746), (0.15, 0.032221), (0.20, 0.055704),
        (0.25, 0.084744), (0.30, 0.118949), (0.35, 0.157983), (0.40, 0.201547),
        (0.45, 0.249311), (0.50, 0.302103),
    };

    private readonly RandomNumberGenerator _rng;
    private readonly double _c;
    private int _failCount;

    public int FailCount => _failCount;

    public PrdChance(RandomNumberGenerator rng, double nominal)
    {
        _rng = rng;
        double bestDiff = double.MaxValue;
        _c = Table[0].C;
        foreach (var (p, c) in Table)
        {
            double d = Math.Abs(p - nominal);
            if (d < bestDiff) { bestDiff = d; _c = c; }
        }
    }

    // 下一次判定的概率（可用于日志展示，不消耗随机数）
    public double NextChance() => Math.Min(1.0, _c * (_failCount + 1));

    public bool Roll()
    {
        bool hit = _rng.Randf() < (float)NextChance();
        _failCount = hit ? 0 : _failCount + 1;
        return hit;
    }

    public int ExportState() => _failCount;
    public void ImportState(int n) => _failCount = Math.Max(0, n);
    public void Reset() => _failCount = 0;
}`

const historyPoolCode = `using Godot;
using System;
using System.Collections.Generic;

// 通用防重复池：禁用最近 recentWindow 个结果，再按权重抽取
public sealed class HistoryPool<T>
{
    private readonly IReadOnlyList<T> _items;
    private readonly Func<T, float> _weight;
    private readonly int _recentWindow;
    private readonly Queue<T> _recent = new();

    public HistoryPool(
        IReadOnlyList<T> items,
        Func<T, float> weight,
        int recentWindow = 2)
    {
        _items = items;
        _weight = weight;
        _recentWindow = Math.Max(0, recentWindow);
    }

    public IReadOnlyCollection<T> Recent => _recent;

    public T? Pick(RandomNumberGenerator rng)
    {
        var candidates = new List<T>();
        var weights = new List<float>();
        float total = 0f;

        // 第一轮：排除最近窗口内的项
        foreach (var item in _items)
        {
            if (_recent.Contains(item)) continue;
            float w = Math.Max(0f, _weight(item));
            if (w <= 0f) continue;
            candidates.Add(item);
            weights.Add(w);
            total += w;
        }

        // 候选不足（种类 <= 窗口）：放宽限制，允许所有正权重项
        if (candidates.Count == 0)
        {
            foreach (var item in _items)
            {
                float w = Math.Max(0f, _weight(item));
                if (w <= 0f) continue;
                candidates.Add(item);
                weights.Add(w);
                total += w;
            }
        }
        if (candidates.Count == 0) return default;

        float roll = rng.Randf() * total;
        T picked = candidates[candidates.Count - 1];
        for (int i = 0; i < candidates.Count; i++)
        {
            roll -= weights[i];
            if (roll <= 0f)
            {
                picked = candidates[i];
                break;
            }
        }

        _recent.Enqueue(picked);
        while (_recent.Count > _recentWindow) _recent.Dequeue();
        return picked;
    }

    public void Reset() => _recent.Clear();
}`

const historyPoolOutput = `items = [A(50), B(30), C(20), D(10)], recentWindow = 2

pick 1: B    recent=[B]        候选 A B C D
pick 2: A    recent=[B, A]     候选 B A C D
pick 3: D    recent=[A, D]     候选 A C D（B 被排除）
pick 4: B    recent=[D, B]     候选 A B C（A 被排除）
pick 5: C    recent=[B, C]     候选 A C D（B 被排除）
pick 6: A    recent=[C, A]     候选 A B D（C 被排除）

最近 2 次抽到的结果绝不会立刻重复；A 权重最高，长期出现次数最多。
若池子只有 [A, B] 且 recentWindow=2：第二轮全部被排除 -> 自动放宽为全候选。`

const combatLogOutput = `[BattleStart] seed=0xA17F03  version=rules-1.4.2  algorithm=PRD
[Turn 3] Hero 暴击判定: nominal=25%  failCount=0  C=0.084744
         nextChance=8.47%  roll=0.9132  result=MISS  -> failCount=1
[Turn 5] Hero 暴击判定: nominal=25%  failCount=1
         nextChance=16.95% roll=0.4021  result=MISS  -> failCount=2
[Turn 7] Hero 暴击判定: nominal=25%  failCount=2
         nextChance=25.42% roll=0.1877  result=CRIT  -> failCount=0  dmg=36
[Turn 4] Slime 命中判定: seed流=combat-enemy  chance=75%
         roll=0.4410  result=HIT (独立实例，不与 Hero 共用连败计数)`

const badPityPseudo = `// ❌ 错误写法：顺序与重置都混乱
pity += 1;                              // 先加计数
if (rng.NextDouble() < rate) {          // 用加过后的 pity 判概率
    if (pity == 90) { resetPity(); }    // 只有"刚好等于90"才重置
    // 第 90 抽前出了 SSR，pity 忘了清零 / guaranteed 忘了更新
    // 软保底用了旧的计数，导致第 90 抽仍按 0.6% 判定
    // 另外：guaranteed 状态没随存档走，换设备直接丢失
    return Ssr();
}
return NotSsr();

// ✅ 正确顺序：
// 1) pullNo = pity + 1
// 2) 用 pullNo 计算概率并判定
// 3) 若 SSR：pity = 0；guaranteed = !featured；否则 pity = pullNo
// 4) 同一方法返回结果 + 新状态，由服务端事务落库后再下发`

const summaryDiagram = `公平性与防刷口诀
  公平三层：结果公平（分布对）+ 体验公平（尾部有底）+ 程序公平（透明可查）
  抽卡：保底前看 pullNo = pity + 1；出货先判定 UP，再 pity=0 与 guaranteed 更新
  软保底：P(pull) = 基础 + (pull - S + 1) * 增量，硬保底封顶 100%，注意 89 抽边界
  持久化：按 (account, banner) 存 pity 与 guaranteed，导出/导入成对出现
  防连败：失败 K 次后逐次加成并封顶；每单位独立；PVP 对称，PVE 明示
  PRD：P(n)=min(1, C*n)；C 查表/数值求解；成功重置、失败递增
  防重复：最近 N 个禁用 + 权重；不放回；候选不足要放宽而不是返回空
  匹配：ELO/Glicko + 隐藏 MMR + 随时间放宽窗口；胜率接近 50%
  防刷：服务端判定 + 事务落库 + 幂等限流 + 概率公示 + 战斗日志可回放
  禁止：本地时间算保底、暗改概率、共享计数器、跨设备丢状态`
</script>

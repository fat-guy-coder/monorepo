<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">Roguelike 随机：事件池、房间顺序与地图种子</h1>
          <p class="text-sm text-slate-500 mt-1">用种子串联整局冒险：子 RNG 分流、不放回事件池、受约束的房间序列与可分享的每日挑战</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 7/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么 Roguelike 需要可控随机 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么 Roguelike 是「随机算法综合工程」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前几节分别讲了确定性随机、权重抽取、分布和战斗 PRD；到了 Roguelike，这些零件要<strong>在一整局（run）里协同工作</strong>。
          一局冒险的体验由三层随机叠加而成：<strong>结构随机</strong>（地图与房间顺序）、<strong>内容随机</strong>（事件、敌人组合）、<strong>奖励随机</strong>（卡牌、遗物、道具）。
          如果三层各写各的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Random()</code>，就会出现「玩家重开同一局，内容完全不同」「每天挑战排行榜人人一个样，唯独种子不同」这类问题。
        </p>

        <div class="mb-4">
          <Code language="text" :code="layerDiagram" title="🧭 一局 Roguelike 的随机分层" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          这一节遵循三条设计原则：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>可复现</strong>：种子 + 版本 + 玩家决策 = 完整一局。同一个种子，看地图、事件、奖励的顺序必须完全一致。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>子系统解耦</strong>：地图、事件、奖励各自一条随机流，互不干扰；加一个纯视觉抖动不会把 BOSS 房间挪走。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>给选项，不替玩家做决定</strong>：随机决定「货架上摆什么」，玩家决定「拿哪一件」。再叠加 skip / reroll 与信息透明，随机就会变成策略。</span>
          </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            地图种子就像 URL 里的 query 参数（<code class="bg-purple-100 px-1 rounded text-xs font-mono">?seed=BLZ-7F3A-2C9D</code>）：页面里所有状态都由它初始化，复制链接给别人能得到一模一样的界面。
            子 RNG 分流则像把全局单例 store 拆成按模块划分的命名空间——购物车乱改状态不会把用户资料页刷崩。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            整局就像一次<strong>带 request ID 的可重放请求链</strong>：Go 里不该多个 goroutine 抢同一个全局 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand</code>，
            而应每个模块用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.New(rand.NewSource(seed))</code> 独立实例，用派生 seed 保证顺序无关。
            每日挑战更像服务端每天用 UTC 日期生成的相同配置：<strong>种子由服务端下发</strong>，所有人同一份规则。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            Roguelike 像一位桌游主持人：他手里有一本剧本（种子），按章节抽出事件卡（事件池），在固定格子摆好必经的商店和 BOSS（房间序列）。
            玩家每回合的选择（去左边还是右边、买不买遗物）由玩家自己定，主持人不替玩家选，只负责把「可能性」摆上桌。
          </p>
        </aside>

      </section>

      <!-- 2. 地图种子 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          地图种子：输入、展示、分享与每日挑战
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          「种子」是整局随机的唯一根源。设计玩家能看见的种子时，要兼顾<strong>可输入、可展示、可分享、可复现</strong>：
          <strong>规范化</strong>（忽略大小写、空格与短横线，或统一按字母数字过滤）→ <strong>哈希</strong>（把任意文本变成 64 位整数，避免不同大小写映射到不同世界）
          → <strong>展示</strong>（开局画面、存档槽、结算页常驻显示）→ <strong>分享码</strong>（把整数拆成可读的 4 位 + 8 位十六进制）。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">种子来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200">普通开局</td>
                <td class="px-4 py-2 border border-slate-200">随机玩家输入 或 系统生成</td>
                <td class="px-4 py-2 border border-slate-200">输入先规范化再哈希；空输入视为随机</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">好友同图</td>
                <td class="px-4 py-2 border border-slate-200">分享码 / 种子文本</td>
                <td class="px-4 py-2 border border-slate-200">分享码与种子必须双向可转，复制即用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200">每日挑战</td>
                <td class="px-4 py-2 border border-slate-200">服务端固定 seed</td>
                <td class="px-4 py-2 border border-slate-200"><strong>UTC 日期 + 内容版本</strong>，不能依赖本地时钟</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          每日挑战是最容易出事故的地方：用本地时区 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DateTime.Now</code> 算种子会让东八区与 UTC 玩家零点不同步；
          更新改了事件权重却没把<strong>内容版本</strong>混进种子，同一天在更新前后也会变成两张图。正确做法是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DailySeed(UTC 日期, 内容版本)</code>，由服务端统一下发并在结算时校验。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：每日挑战别依赖本地时钟与未版本化的内容</strong><br/>
            1. <strong>用本地时间算日期</strong>：跨时区/改系统时间即可刷到不同图；应使用 UTC 日期或服务端下发的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">dailySeed</code>。
            2. <strong>不记录内容版本</strong>：平衡补丁改完权重，排行榜上旧记录与新记录不可比；种子里混入 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ContentVersion</code> 或把排行榜按版本分榜。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>开局即确定并展示种子，存档摘要、结算界面、回放文件都写同一条 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">seed + contentVersion</code>；
          种子输入框做实时规范化预览，分享码一键复制。玩家能「看到并复用随机」，可复现性就有了用户侧入口。</p>
        </aside>
      </section>

      <!-- 3. SeededRunContext：多子流 RNG -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          SeededRunContext：用多个子 RNG 给随机流分流
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最直觉但最危险的写法是：整局共享一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random</code>，谁要随机就 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Next()</code> 一下。
          问题是<strong>随机结果与调用顺序强耦合</strong>：今天你在战利品飘字上加了一次随机偏移，明天所有房间的事件就全变了；
          更糟的是，玩家多打一只小怪（多触发一次掉落随机）就会把后续宝箱内容全部推后。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          解法是 <strong><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SeededRunContext</code> + 派生种子</strong>：主种子不变，每个子系统用
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Derive(streamName, scope)</code> 独立算出一条子种子，彼此互不影响。
          进一步把 <strong>作用域</strong> 加进来（如「第 2 幕第 5 层」），重进同一层时重新按作用域派生，楼层内容天然稳定，不依赖玩家之前掷了多少次。
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 使用 PCG32，跨平台表现稳定，适合作为子流 RNG。
        </p>

        <div class="mb-4">
          <Code language="text" :code="streamDiagram" title="🧭 随机流分流示意" :hiddenToolbar="true" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="seededContextCode" title="SeededRunContext.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          使用方式非常直接：地图生成用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.Stream("map")</code>，
          第 1 幕第 3 层的房间序列用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.FloorStream("rooms", 1, 3)</code>，
          事件抽取用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.Stream("events")</code>，战利品用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.Stream("loot")</code>。
          就算将来在「loot」里多掷十次，也只会改变掉落，不会挪动 BOSS 房。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            单 RNG 就像在组件里到处调用同一个全局 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 拼 key 和业务值；
            子流像给每个模块注入独立的 faker 实例（<code class="bg-purple-100 px-1 rounded text-xs font-mono">fakerMap</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">fakerLoot</code>），
            你改一个模块的随机调用次数，不会让另一个模块的测试快照全部失效。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：所有系统共享一个 RNG，顺序一变全盘皆变</strong><br/>
            典型症状：加一个血条抖动随机，全服种子对应的地图和事件全改；修一个 bug 多调用一次随机，老存档读档后内容错位。
            一旦发现「改 A 导致 B 变」，首先检查是不是共用了一条随机流。把随机调用收口到子流里，并对同种子写一条「关键内容指纹」回归测试。</p>
        </aside>
      </section>

      <!-- 4. 事件池 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          事件池：类别权重、一次一局、冷却与条件解锁
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Roguelike 的事件池不是「每次按权重抽一个就完事」，而是四种规则叠加：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">规则</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">含义</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">实现字段</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>类别权重</strong></td>
                <td class="px-4 py-2 border border-slate-200">战斗、剧情、神龛、商店、诅咒按权重混合，事件自身也有权重</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">Category / Weight</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>一次一局</strong></td>
                <td class="px-4 py-2 border border-slate-200">关键剧情/特殊事件整局只出现一次，避免刷重复</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">OncePerRun + pickedOnce</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>冷却 / 历史排除</strong></td>
                <td class="px-4 py-2 border border-slate-200">抽到后至少隔 N 个房间才能再出现；最近历史不进候选</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">CooldownRooms + lastSeenRoom</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>条件解锁</strong></td>
                <td class="px-4 py-2 border border-slate-200">需要前置 flag、最小层数，或与已有遗物/条件互斥</td>
                <td class="px-4 py-2 border border-slate-200 font-mono text-xs">RequiredFlag / MinFloor</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          抽取时先<strong>筛选候选</strong>（去掉一次性的、冷却中的、条件不满足的），再在剩余候选上按权重求总和并用一次 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Randf() * total</code> 落点，
          因此这是「<strong>不放回 + 权重</strong>」的混合抽样。候选为空时<strong>绝不能抛异常或死循环</strong>：返回 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">null</code> 并打警告，由调用方走通用填充事件。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="eventPoolCode" title="EventPool.cs" />
        </div>

        <div class="mb-4">
          <Code language="text" :code="eventPoolOutput" title="📟 一次事件抽取示例（seed=4242）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            事件池像活动抽奖箱：稀有奖品每人只能中一次（once-per-run），抽中普通奖后要隔几轮再放回（冷却），
            有些奖券必须先集齐印章才能投（条件解锁）；如果箱子被抽空了，工作人员会递上一张固定安慰奖，而不是当场报错。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：事件池「用完崩溃」的两个根源</strong><br/>
            1. <strong>只抽不放回却不设兜底</strong>：把一次性事件全抽完后候选为空，代码里 <code class="bg-amber-100 px-1 rounded text-xs font-mono">candidates[rng.Next(count)]</code> 直接越界，或 <code class="bg-amber-100 px-1 rounded text-xs font-mono">while</code> 重抽死循环。
            2. <strong>冷却/条件过滤把候选筛空</strong>：条件过严（例如要求两个互斥 flag）时永远抽不出。池子返回 <code class="bg-amber-100 px-1 rounded text-xs font-mono">null</code> 只是第一步，调用方必须准备可重复的通用填充事件，并在编辑器测试里断言「任意楼层至少有一个候选」。
          </p>
        </aside>
      </section>

      <!-- 5. 房间顺序 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          房间顺序：按幕生成受约束的房间类型序列
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          房间序列决定了一局的节奏（pacing）。纯随机从房间类型池里抽，很容易出现「连续五个精英」「BOSS 前没有补给」「第一间就是 BOSS」。
          更稳的做法是<strong>骨架 + 约束填充 + 校验修复</strong>：
        </p>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>放固定骨架</strong>：第 1 间普通战斗、最后一间 BOSS、BOSS 前一间商店（保证补给点）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>放地标房间</strong>：宝藏房、休息点落在中段随机位置，且不覆盖骨架。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>放精英</strong>：限制在第 3 间之后、不与另一间精英相邻，且不紧贴 BOSS / 商店。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>填事件并修复</strong>：连续战斗（普通 + 精英）不超过上限（如 3 间），超出则把中间一间改为事件房；最后再强制一遍 BOSS 收尾与 BOSS 前商店。</span>
          </li>
        </ol>
        <p class="text-slate-600 mb-4 leading-relaxed">
          关键：生成器只接收<strong>该幕该层自己的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code></strong>（由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FloorStream("rooms", act, floor)</code> 派生），内部不做任何与外部状态相关的随机调用。
          这样同一幕同一层无论重进多少次、之前发生过什么，房间序列都一模一样。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="roomGeneratorCode" title="RoomSequenceGenerator.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">固定种子的生成结果（第 1 幕 10 间）：</p>
        <div class="mb-4">
          <Code language="text" :code="roomSequenceOutput" title="📟 房间序列输出" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            房间序列生成很像前端<strong>路由守卫 + 布局骨架</strong>：先固定 <code class="bg-purple-100 px-1 rounded text-xs font-mono">/</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">/404</code> 这类必经路由，
            再在中间动态挂载业务路由；约束就像守卫重定向——不满足「登录后」「角色等级」等条件时自动改道，而不是让用户点进去报错。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            类似 Go 后端的<strong>任务编排 + 校验器</strong>：先排固定节点（初始化、收尾钩子），再按规则插入可选项，
            最后跑一遍 invariant 校验（「任何任务链末尾前必须有清理步骤」「同类任务不得连续超过 N 个」）。
            生成器是纯函数式的（输入 seed + 参数 → 输出序列），方便写单元测试和回放。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>约束型生成的通用套路是「先生成，再校验，校验失败就修复或有限次重试」。
            修复规则写清楚后，生成器可以覆盖所有边界情况；上线前用固定种子批量跑 1 万次，统计连续战斗长度分布、商店缺失率、精英位置分布，确认没有违反约束的序列。</p>
        </aside>
      </section>

      <!-- 6. 卡牌/遗物/道具池与稀有度 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          卡牌 / 遗物 / 道具池：稀有度、去重与三选一
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          奖励池通常是「按稀有度分层 + 池内去重 + 条件过滤」的加权抽样。稀有度先抽层，再在层内抽具体物品，这样改单件物品权重不会破坏整体稀有感；
          同时按职业、已拥有（不可重复遗物）、当前幕数过滤掉不合法项。一局常见的三选一，则是在同一轮里<strong>不放回地抽 3 件</strong>，并允许玩家跳过或消耗重选次数。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">稀有度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">示例权重</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">出现节奏（设计参考）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">普通 Common</td><td class="px-4 py-2 border border-slate-200 font-mono">60</td><td class="px-4 py-2 border border-slate-200">每轮宝箱常客，构筑底座</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">稀有 Uncommon</td><td class="px-4 py-2 border border-slate-200 font-mono">25</td><td class="px-4 py-2 border border-slate-200">中期开始稳定出现</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">史诗 Rare</td><td class="px-4 py-2 border border-slate-200 font-mono">12</td><td class="px-4 py-2 border border-slate-200">精英 / BOSS 掉率更高</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">传说 Legendary</td><td class="px-4 py-2 border border-slate-200 font-mono">3</td><td class="px-4 py-2 border border-slate-200">可用第 3 幕加权或保底卡池控制</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>不放回三选一</strong>：一次抽 3 件时从候选里抽一个就移除一个，避免「三张一样的卡」；池子不足 3 件时抽满剩余数量即可，不要补重复项。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>池裁剪与随机流分离</strong>：升级后移除低阶卡、已拥有唯一遗物；商店刷新用独立子流，不能挪用事件或奖励流，否则刷新商店会改变未来奖励。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="rewardOfferCode" title="RewardOffer.cs（三选一抽出）" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>稀有度层与具体物品拆成两级表，所有概率、权重、候选数量都放配置表（可由后端/运营下发）；
          物品池在「奖励生成」时只读过滤，不修改原始配置；把「本次三选一」的最终结果写进战斗日志，便于复现与客服核查。</p>
        </aside>
      </section>

      <!-- 7. 随机性与策略的平衡 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          随机性与策略的平衡：给选项、给透明、给反悔
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Roguelike 的魅力不是「纯看脸」，而是<strong>在不完全信息下做决策</strong>。随机只负责制造变化，真正让玩家上头的是「我这样选是因为……」。
          设计上可以从四个维度把随机转化为策略：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">手段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防止的问题</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>路线可见</strong></td>
                <td class="px-4 py-2 border border-slate-200">开局展示整张地图节点与连线，玩家自己选下一间</td>
                <td class="px-4 py-2 border border-slate-200">避免「走到门口才知道是陷阱」的无力感</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>奖励预览</strong></td>
                <td class="px-4 py-2 border border-slate-200">宝箱/商店提前显示稀有度或商品列表</td>
                <td class="px-4 py-2 border border-slate-200">让资源分配成为决策而非盲盒</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>重选 / 跳过</strong></td>
                <td class="px-4 py-2 border border-slate-200">三选一可跳过拿金币；有限次重选（reroll）作为资源</td>
                <td class="px-4 py-2 border border-slate-200">降低「三个选项全是废牌」的挫败，同时保留代价</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>信息透明</strong></td>
                <td class="px-4 py-2 border border-slate-200">公示事件概率、稀有度权重、池子剩余；战斗日志记录每次判定</td>
                <td class="px-4 py-2 border border-slate-200">减少「系统针对我」的猜疑（详见下一节公平性）</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          还要防「随机毁掉策略」：连续无解事件或三张废牌会毁掉一局 40 分钟的心血。常见补救是软保底（如一定间隔内至少出现一次补给事件），且必须写进设计规则、保持可解释，而不是后台偷偷改概率。
        </p>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            自助餐的「随机」只是今天有哪些菜，但盘子在你手里：你可以先逛一圈看完整菜单（路线可见），
            可以跳过不合口味的菜（跳过），可以拿一张「换菜券」（有限重选）。体验好坏取决于<strong>选择权</strong>，而不是菜品是不是随机上的。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像 API 设计里的「<strong>返回候选集 + 让客户端决定</strong>」而不是服务端包办：后端仍掌握随机与风控（随机源、概率、日志），
            但把选择权暴露给前端（路线、奖励选项）。同时像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context</code> 传超时预算一样，把 reroll 次数作为明确资源随状态一起持久化。</p>
        </aside>
      </section>

      <!-- 8. 常见错误 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面五类问题在 Roguelike 项目里反复出现，排查时可以直接当成 checklist：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">症状</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>共享一个 RNG</strong></td>
                <td class="px-4 py-2 border border-slate-200">加视觉随机/改调用次数后，同种子地图、事件全变</td>
                <td class="px-4 py-2 border border-slate-200">SeededRunContext 按子系统 + 作用域派生子流</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>事件池用完崩溃</strong></td>
                <td class="px-4 py-2 border border-slate-200">抽到后期候选为空，数组越界或死循环</td>
                <td class="px-4 py-2 border border-slate-200">空池返回 null + 通用填充事件 + 候选数断言</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>每日挑战时钟/版本不一致</strong></td>
                <td class="px-4 py-2 border border-slate-200">同一天不同时区玩家地图不同；更新后排行榜混乱</td>
                <td class="px-4 py-2 border border-slate-200">UTC 日期 + 内容版本，服务端下发种子，按版本分榜</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>存档不保存 seed 与池状态</strong></td>
                <td class="px-4 py-2 border border-slate-200">读档后事件重复、冷却失效、可 SL 刷奖励</td>
                <td class="px-4 py-2 border border-slate-200">保存 seed、版本、子流作用域、pickedOnce、lastSeen、flags、重选次数</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200"><strong>种子未规范化</strong></td>
                <td class="px-4 py-2 border border-slate-200">分享码大小写/空格不同，好友进不去同一张图</td>
                <td class="px-4 py-2 border border-slate-200">输入统一规范化再哈希，分享码与种子双向可转</td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">一个最小的存档快照应该长这样（池状态和种子缺一不可）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="runSnapshotCode" title="RunSnapshot.cs（存档字段示例）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「读档后变了」多半是池状态没存</strong><br/>
            很多实现只存 <code class="bg-amber-100 px-1 rounded text-xs font-mono">seed</code> 和当前层数，重新进入游戏时重建 <code class="bg-amber-100 px-1 rounded text-xs font-mono">EventPool</code> 和奖励池，
            结果已经抽过的一次性事件再次出现、冷却被清空、奖励池重新放回——玩家可以靠退出重进刷稀有遗物。
            正确做法是：<strong>子流作用域锚定楼层</strong>（楼层内结构不依赖之前掷骰次数）+ <strong>持久化池状态</strong>（已抽集合、上次出现楼层、flags、重选次数），二者配合。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：改内容后旧种子行为变化要提前告知</strong><br/>
            调整事件权重、房间模板或 PRNG 算法都会让同一 seed 生成不同内容。发布说明里标注「本次更新后旧种子地图可能变化」，
            或通过 <code class="bg-amber-100 px-1 rounded text-xs font-mono">contentVersion</code> 区分规则集并保留回放能力；多人挑战/排行榜按版本隔离。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            只存 seed 不存池状态，就像前端只保存随机种子却丢了组件内部 state：页面刷新后表单回到初始值、已领取的优惠券又能再领一次。
            要完整复现一个会话，必须保存「随机源 + 交互产生的状态」，而不只是随机源本身。</p>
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
            <span><strong>种子是契约</strong>：规范化文本 → 64 位哈希；展示、存档、结算、分享码全链路使用同一份 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">seed + contentVersion</code>；每日挑战用 UTC 日期 + 版本并由服务端下发。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>子流隔离</strong>：SeededRunContext 通过 (主种子, 子流名, 作用域) 派生独立 RandomNumberGenerator；新增随机调用只影响本子系统。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>事件池</strong>：类别权重 + 事件权重混合，叠加 once-per-run、冷却/历史排除、条件解锁；空池安全返回并走通用兜底；池状态随存档。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>房间序列</strong>：骨架（首战、BOSS 收尾、BOSS 前商店）+ 随机地标 + 精英约束 + 连续战斗上限修复；每幕每层独立流。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>随机服务策略</strong>：路线可见、奖励预览、有限重选/跳过、概率透明；补偿规则写进设计而不是暗改。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-cyan-500 mt-1">▸</span>
            <span><strong>验证</strong>：固定种子批量生成做约束断言；存读档后校验关键内容指纹一致；分享码往返转换测试。</span>
          </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="summaryDiagram" title="🧭 Roguelike 随机设计口诀" :hiddenToolbar="true" />
        </div>

        <div class="flex flex-wrap gap-3">
          <Link :route="'game-algo-rng-8-fairness'" text="下一节：公平性与防刷（保底、防连败与防重复）" animation="none" size="small"
            class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
        </div>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <Link :route="'game-algo-rng-6-combat-rng'" text="← 上一节：战斗随机" animation="none" size="small"
          class="p-0! text-sm! font-normal! text-slate-500! hover:text-cyan-600! bg-transparent! border-none! inline!" />
        <Link :route="'game-algo-rng-8-fairness'" text="下一节：公平性与防刷 →" animation="none" size="small"
          class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要可控随机" },
  { id: "sec-2", name: "地图种子与每日挑战" },
  { id: "sec-3", name: "SeededRunContext 分流" },
  { id: "sec-4", name: "事件池" },
  { id: "sec-5", name: "房间顺序生成" },
  { id: "sec-6", name: "卡牌遗物池与稀有度" },
  { id: "sec-7", name: "随机与策略的平衡" },
  { id: "sec-8", name: "常见错误" },
  { id: "sec-9", name: "小结" },
]

// ===== 图示 =====
const layerDiagram = `一局 Run = seed + contentVersion + 玩家决策
          |
          +-- [结构层] 地图节点 / 房间类型序列 / 幕与层
          |       流：map, rooms
          |
          +-- [内容层] 事件池 / 敌人组合 / 商店库存
          |       流：events, encounters, shop
          |
          +-- [奖励层] 卡牌三选一 / 遗物 / 道具 / 金币
                  流：rewards, loot

每个子系统：  ctx.Stream(名字, 作用域)
              -> Derive(seed, name, scope) -> 独立 RandomNumberGenerator`

const streamDiagram = `主种子 Seed = Hash64("BLZ-7F3A-2C9D")

  Derive("map")          -> 0x91C2...  -> 地图节点布局
  Derive("rooms",1*1000+3) -> 0x4A77...  -> 第1幕第3层房间序列
  Derive("events")       -> 0xE03B...  -> 事件池抽取
  Derive("rewards")      -> 0x7781...  -> 卡牌/遗物三选一
  Derive("loot")         -> 0x0D9F...  -> 掉落与金币抖动

改动 loot 再多调用 10 次随机：
  map / rooms / events / rewards 的子种子与消费序列完全不变`

const eventPoolOutput = `[room 3, floor 1] 候选 7 个 / 总权重 640
  抽中: shrine_of_embers (权重 80, 进入冷却 4 间)
[room 7, floor 2] 候选 5 个 / 总权重 470   (shrine_of_embers 冷却中, once 事件已剔除)
  抽中: story_wanderer (权重 60, 标记 once-per-run)
[room 11, floor 2] 候选 4 个 / 总权重 410
  抽中: shrine_of_embers (冷却结束, 再次可抽)
[room 18, floor 3] 候选 0 个 -> 返回 null -> 调用方使用通用事件 "empty_room"
  (只在测试日志出现警告：EventPool 无可用事件)`

const roomSequenceOutput = `act=1, floor=3, totalRooms=10, seed=Derive("rooms",1003)
  [0] Combat   首间普通战斗（骨架）
  [1] Combat
  [2] Elite    第3间起才允许精英
  [3] Event    连续战斗修复
  [4] Treasure 幕中宝藏
  [5] Combat
  [6] Rest     休息点
  [7] Event
  [8] Shop     BOSS 前必有商店（骨架）
  [9] Boss     收尾（骨架）

校验：Boss 在末尾 OK / Boss 前是 Shop OK / 最长连续战斗 = 2 <= 3 OK`

const summaryDiagram = `Roguelike 随机口诀
  种子可见可分享：seed + contentVersion 写进存档与结算
  每日挑战不靠本地钟：UTC 日期 + 内容版本，服务端下发
  随机流按域拆分：map / rooms / events / rewards / loot 各走各的
  作用域锚定楼层：重进同一层结果稳定
  事件池先筛后抽：once + 冷却 + 条件 -> 权重落点 -> 空池兜底
  房间先骨后填：首战 + Boss 收尾 + Boss 前商店 + 连战上限
  奖励分层去重：稀有度权重 + 不放回 + 有限重选/跳过
  池状态进存档：pickedOnce / lastSeen / flags / 重选次数`

// ===== C# 示例 1：SeededRunContext =====
const seededContextCode = `using Godot;
using System;
using System.Collections.Generic;
using System.Text;

// 整局随机上下文：一个主种子派生出多条互不干扰的子随机流
public sealed class SeededRunContext
{
    private readonly Dictionary<string, RandomNumberGenerator> _streams = new();

    public ulong Seed { get; }
    public string SeedText { get; }
    public string ContentVersion { get; }

    public SeededRunContext(string seedText, string contentVersion)
    {
        SeedText = Normalize(seedText);
        Seed = Hash64(SeedText);
        ContentVersion = contentVersion;
    }

    // 玩家输入规范化：大写、只保留字母数字
    public static string Normalize(string raw)
    {
        var sb = new StringBuilder();
        foreach (char c in raw.Trim().ToUpperInvariant())
            if (char.IsAsciiLetterOrDigit(c)) sb.Append(c);
        return sb.Length == 0 ? "DEFAULT" : sb.ToString();
    }

    // FNV-1a 64 位哈希：同文本在不同平台结果一致
    public static ulong Hash64(string text)
    {
        ulong h = 14695981039346656037UL;
        foreach (char c in text)
        {
            h ^= (byte)c;
            h *= 1099511628211UL;
        }
        // final avalanche，打散低位
        h ^= h >> 33;
        h *= 0xff51afd7ed558ccdUL;
        h ^= h >> 33;
        return h;
    }

    // 派生：同一 (主种子, 子流名, 作用域) 永远得到同一子种子
    public ulong Derive(string streamName, int scope = 0)
    {
        ulong h = 14695981039346656037UL;
        h = Mix(h, Seed);
        h = Mix(h, (ulong)scope);
        foreach (char c in streamName)
        {
            h ^= (byte)c;
            h *= 1099511628211UL;
        }
        h ^= h >> 33;
        h *= 0xff51afd7ed558ccdUL;
        h ^= h >> 33;
        return h;
    }

    private static ulong Mix(ulong h, ulong v)
    {
        h ^= v + 0x9e3779b97f4a7c15UL + (h << 6) + (h >> 2);
        return h;
    }

    // 惰性创建并缓存子流；Godot RandomNumberGenerator 使用 PCG32
    public RandomNumberGenerator Stream(string name, int scope = 0)
    {
        string key = scope == 0 ? name : name + "@" + scope;
        if (!_streams.TryGetValue(key, out var rng))
        {
            rng = new RandomNumberGenerator();
            rng.Seed = Derive(name, scope);
            _streams[key] = rng;
        }
        return rng;
    }

    // 按层作用域取流：重进同一层不依赖之前掷了多少次
    public RandomNumberGenerator FloorStream(string name, int act, int floor)
    {
        return Stream(name, act * 1000 + floor);
    }

    // 每日挑战：UTC 日期 + 内容版本，所有玩家一致
    public static ulong DailySeed(DateOnly utcDate, string contentVersion)
    {
        string key = "DAILY:" + utcDate.ToString("yyyy-MM-dd") + ":" + contentVersion;
        return Hash64(key);
    }

    // 分享码：高位 4 位 + 低位 8 位十六进制
    public static string FormatShareCode(ulong seed)
    {
        return "BLZ-" + ((seed >> 32) & 0xFFFF).ToString("X4")
             + "-" + (seed & 0xFFFFFFFF).ToString("X8");
    }
}`

// ===== C# 示例 2：EventPool =====
const eventPoolCode = `using Godot;
using System;
using System.Collections.Generic;

public enum EventCategory { Combat, Story, Shrine, Merchant, Curse }

public sealed class EventDef
{
    public string Id = "";
    public EventCategory Category;
    public int Weight = 100;
    public bool OncePerRun;        // 整局只出现一次
    public int CooldownRooms;      // 出现后至少隔多少间房
    public int MinFloor = 1;       // 条件解锁：最小楼层
    public string? RequiredFlag;   // 条件解锁：需要的前置 flag
    public string[]? ForbiddenFlags;
}

public sealed class EventPool
{
    private readonly List<EventDef> _all;
    private readonly HashSet<string> _pickedOnce = new();
    private readonly Dictionary<string, int> _lastSeenRoom = new();
    private readonly Dictionary<string, bool> _flags = new();
    private readonly List<string> _history = new();

    private int _floor = 1;
    private int _roomIndex;
    private int _roomCounter; // 全局递增的"房间序号"，用于冷却比较

    public EventPool(IEnumerable<EventDef> events)
    {
        _all = new List<EventDef>(events);
    }

    public void EnterRoom(int floor, int roomIndex)
    {
        _floor = floor;
        _roomIndex = roomIndex;
        _roomCounter++;
    }

    public void SetFlag(string flag, bool value = true)
    {
        _flags[flag] = value;
    }

    // 返回 null 表示候选为空，调用方必须走通用兜底事件
    public EventDef? Pick(RandomNumberGenerator rng)
    {
        var candidates = new List<EventDef>();
        var weights = new List<float>();
        float total = 0f;

        foreach (var e in _all)
        {
            if (e.OncePerRun && _pickedOnce.Contains(e.Id)) continue;
            if (_lastSeenRoom.TryGetValue(e.Id, out int last)
                && _roomCounter - last <= e.CooldownRooms) continue;
            if (!MeetsCondition(e)) continue;

            candidates.Add(e);
            float w = e.Category == EventCategory.Combat ? e.Weight * 1.0f : e.Weight;
            weights.Add(w);
            total += w;
        }

        if (candidates.Count == 0)
        {
            GD.PushWarning("[EventPool] 无可用事件，交给调用方兜底");
            return null;
        }

        // 一次 Randf 落点：按权重区间选一个
        float roll = rng.Randf() * total;
        for (int i = 0; i < candidates.Count; i++)
        {
            roll -= weights[i];
            if (roll <= 0f)
            {
                Register(candidates[i]);
                return candidates[i];
            }
        }

        // 浮点误差兜底：取最后一个
        Register(candidates[candidates.Count - 1]);
        return candidates[candidates.Count - 1];
    }

    private bool MeetsCondition(EventDef e)
    {
        if (_floor < e.MinFloor) return false;
        if (e.RequiredFlag != null && !_flags.GetValueOrDefault(e.RequiredFlag, false))
            return false;
        if (e.ForbiddenFlags != null)
        {
            foreach (string f in e.ForbiddenFlags)
                if (_flags.GetValueOrDefault(f, false)) return false;
        }
        return true;
    }

    private void Register(EventDef e)
    {
        if (e.OncePerRun) _pickedOnce.Add(e.Id);
        _lastSeenRoom[e.Id] = _roomCounter;
        _history.Add(e.Id);
        if (_history.Count > 64) _history.RemoveAt(0);
    }

    // 存档需要持久化的部分
    public IEnumerable<string> PickedOnce => _pickedOnce;
    public IReadOnlyDictionary<string, int> LastSeenRoom => _lastSeenRoom;
    public IReadOnlyDictionary<string, bool> Flags => _flags;
    public IReadOnlyList<string> History => _history;
    public int RoomCounter => _roomCounter;
}`

// ===== C# 示例 3：RoomSequenceGenerator =====
const roomGeneratorCode = `using Godot;
using System.Collections.Generic;

public enum RoomType { Combat, Elite, Boss, Shop, Treasure, Rest, Event }

public sealed class RoomSequenceGenerator
{
    private readonly RandomNumberGenerator _rng;

    public RoomSequenceGenerator(RandomNumberGenerator rng)
    {
        _rng = rng;
    }

    // 每幕固定房间数，生成满足约束的房间类型序列
    public List<RoomType> GenerateAct(int act, int totalRooms)
    {
        var rooms = new List<RoomType>();

        // 1) 骨架：首间普通战斗、末尾 BOSS、BOSS 前一间商店
        for (int i = 0; i < totalRooms; i++) rooms.Add(RoomType.Combat);
        rooms[totalRooms - 1] = RoomType.Boss;
        rooms[totalRooms - 2] = RoomType.Shop;

        // 2) 地标：宝藏落在中段，休息点落中后段
        int treasure = _rng.RandiRange(2, 4);
        if (treasure < totalRooms - 2 && rooms[treasure] == RoomType.Combat)
            rooms[treasure] = RoomType.Treasure;

        int rest = _rng.RandiRange(totalRooms / 2, totalRooms / 2 + 1);
        if (rest < totalRooms - 2 && rooms[rest] == RoomType.Combat)
            rooms[rest] = RoomType.Rest;

        // 3) 精英：第 3 间起，不与其他精英相邻，不紧贴 BOSS/商店
        int eliteCount = act == 1 ? 1 : 2;
        int placed = 0;
        int guard = 0;
        while (placed < eliteCount && guard++ < 32)
        {
            int idx = _rng.RandiRange(2, totalRooms - 4);
            if (rooms[idx] != RoomType.Combat) continue;
            if (rooms[idx - 1] == RoomType.Elite || rooms[idx + 1] == RoomType.Elite) continue;
            rooms[idx] = RoomType.Elite;
            placed++;
        }

        // 4) 校验并修复：连续战斗上限 3，骨架不可被破坏
        Repair(rooms);
        return rooms;
    }

    private static void Repair(List<RoomType> rooms)
    {
        int n = rooms.Count;
        for (int i = 0; i < n; i++)
        {
            // 精英不能出现在前两间
            if (rooms[i] == RoomType.Elite && i < 2)
                rooms[i] = RoomType.Combat;

            // 连续战斗（普通 + 精英）超过 3 间 -> 当前这间改为事件
            if (i >= 3 && IsCombat(rooms[i]) && IsCombat(rooms[i - 1])
                && IsCombat(rooms[i - 2]) && IsCombat(rooms[i - 3]))
                rooms[i] = RoomType.Event;
        }

        // 骨架最后强制一遍
        rooms[n - 1] = RoomType.Boss;
        rooms[n - 2] = RoomType.Shop;
    }

    private static bool IsCombat(RoomType t)
    {
        return t == RoomType.Combat || t == RoomType.Elite;
    }

    // 约束校验器：可用于测试与生成后断言
    public static bool Validate(IReadOnlyList<RoomType> rooms, out string error)
    {
        int n = rooms.Count;
        if (rooms[n - 1] != RoomType.Boss) { error = "末尾不是 BOSS"; return false; }
        if (rooms[n - 2] != RoomType.Shop) { error = "BOSS 前不是商店"; return false; }

        int run = 0;
        for (int i = 0; i < n; i++)
        {
            if (rooms[i] == RoomType.Elite && i < 2) { error = "精英太靠前"; return false; }
            run = IsCombat(rooms[i]) ? run + 1 : 0;
            if (run > 3) { error = "连续战斗超过 3 间"; return false; }
        }
        error = "";
        return true;
    }
}`

// ===== C# 示例 4：RewardOffer =====
const rewardOfferCode = `using Godot;
using System.Collections.Generic;

public enum Rarity { Common, Uncommon, Rare, Legendary }

public sealed class RewardItem
{
    public string Id = "";
    public Rarity Rarity;
    public string ClassId = "any";   // 职业限定
    public bool Unique;              // 遗物不可重复获得
}

public static class RewardOffer
{
    private static readonly (Rarity R, int Weight)[] RarityWeights =
    {
        (Rarity.Common, 60), (Rarity.Uncommon, 25),
        (Rarity.Rare, 12), (Rarity.Legendary, 3),
    };

    // 不放回抽 count 件（三选一）
    public static List<RewardItem> RollThree(
        RandomNumberGenerator rng, IReadOnlyList<RewardItem> pool,
        string classId, IReadOnlySet<string> ownedUniques, int count = 3)
    {
        // 先按职业与已拥有唯一遗物裁剪候选池
        var candidates = new List<RewardItem>();
        foreach (var item in pool)
        {
            if (item.ClassId != "any" && item.ClassId != classId) continue;
            if (item.Unique && ownedUniques.Contains(item.Id)) continue;
            candidates.Add(item);
        }

        var result = new List<RewardItem>();
        while (result.Count < count && candidates.Count > 0)
        {
            // 第一级：稀有度权重抽层
            Rarity want = RollRarity(rng);
            var tier = new List<RewardItem>();
            foreach (var c in candidates)
                if (c.Rarity == want) tier.Add(c);

            RewardItem picked;
            if (tier.Count > 0)
                picked = tier[rng.RandiRange(0, tier.Count - 1)]; // 第二级：层内抽具体物品
            else
                picked = candidates[rng.RandiRange(0, candidates.Count - 1)]; // 该稀有度抽空则降级

            result.Add(picked);
            candidates.Remove(picked); // 不放回，避免三张一样
        }
        return result;
    }

    private static Rarity RollRarity(RandomNumberGenerator rng)
    {
        int total = 0;
        foreach (var (_, w) in RarityWeights) total += w;
        int roll = rng.RandiRange(0, total - 1);
        foreach (var (r, w) in RarityWeights)
        {
            if (roll < w) return r;
            roll -= w;
        }
        return Rarity.Common;
    }
}`

// ===== 存档字段示例 =====
const runSnapshotCode = `using System.Collections.Generic;

// 存档快照：只存 seed 不够，池状态与重选次数都要持久化
public sealed class RunSnapshot
{
    public string SeedText = "";
    public string ContentVersion = "";
    public int Act = 1, Floor = 1, RoomIndex = 0;
    // 事件池状态（与 EventPool 对应）
    public List<string> PickedOnce = new();
    public Dictionary<string, int> LastSeenRoom = new();
    public Dictionary<string, bool> Flags = new();
    public List<string> EventHistory = new();
    public int EventRoomCounter = 0;
    // 奖励 / 商店状态
    public List<string> OwnedUniques = new();
    public int RerollTokens = 2;
    public List<string> ShopStockIds = new();
    // 战斗 PRD / 保底状态（若战斗有跨房计数器）
    public int CritFailStreak = 0;
}`
</script>

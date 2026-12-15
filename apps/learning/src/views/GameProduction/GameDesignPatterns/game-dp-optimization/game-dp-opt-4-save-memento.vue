<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">备忘录与存档快照（Memento / Snapshot / 回滚）</h1>
          <p class="text-sm text-slate-500 mt-1">把运行时状态封存成不可变快照：存档读档、撤销重做、Boss 重试与回滚帧，配版本迁移与原子写入</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 优化与数据 · 4/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 备忘录模式 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          备忘录模式：三个角色、一条状态线
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>备忘录模式（Memento）</strong>在不破坏封装的前提下，捕获一个对象的内部状态并保存到外部，
          以便之后把对象恢复到这个状态。它把「状态怎么变」和「状态怎么留底」拆开，游戏里的存档、撤销、检查点、回滚帧都是它的变体。
          标准结构只有三个角色：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">职责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在游戏里是谁</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Originator 原发器</td><td class="px-4 py-2 border border-slate-200">拥有当前状态；负责<strong>创建快照</strong>与<strong>从快照恢复</strong></td><td class="px-4 py-2 border border-slate-200">Player / EnemyManager / 整局 Session，或一个组合根</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Memento 备忘录</td><td class="px-4 py-2 border border-slate-200"><strong>不可变</strong>的数据快照；只存数据，不放业务行为</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SaveSnapshot</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">GameSnapshot</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">FighterState</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Caretaker 负责人</td><td class="px-4 py-2 border border-slate-200">保管快照（存盘、栈、环形缓冲），<strong>不解读内容</strong></td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SaveService</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">CheckpointManager</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">FrameRingBuffer</code></td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>窄接口</strong>：Caretaker 只会把 Memento 原样存起来、原样交回去，不读里面的字段——这保证了状态只能由 Originator 合法恢复，避免外部乱改。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>快照不等于序列化</strong>：Memento 是「内存里的不可变数据」；存盘（JSON/二进制）、校验、版本迁移是 Caretaker 之外的<strong>持久化层</strong>，可以独立演进。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>代价是内存与复制成本</strong>：状态越大、快照越频繁，深拷贝与内存占用越高——所以才有「只存必要数据」「增量快照」「环形缓冲」这些优化（第 3、6、8 节）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>恢复顺序很重要</strong>：先恢复纯数据（血量、坐标、金币），再用数据重建/复用节点，最后恢复随机数与计时器；顺序反了会出现「数据对了但表现没变」。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            就是 <strong>Redux DevTools 的时间旅行</strong>：每次 action 后的 state 被存成一串不可变快照，点一下就能跳回任意一步。
            Caretaker 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">history</code> 栈，Memento 像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone(state)</code> 出来的副本，
            Originator 像 reducer——只有它能根据快照还原 state。浏览器里的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">localStorage.setItem</code> 存档则是持久化层。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像数据库事务里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">SAVEPOINT</code> 与 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ROLLBACK TO SAVEPOINT</code>：
            事务是 Originator，savepoint 记录的状态是 Memento，事务管理器是 Caretaker。存档的原子写入也和 Go 服务写配置文件一样：
            <strong>写临时文件 → <code class="bg-teal-100 px-1 rounded text-xs font-mono">Sync</code> → <code class="bg-teal-100 px-1 rounded text-xs font-mono">os.Rename</code> 原子替换</strong>，避免进程中途崩掉留下半截文件。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            像写长篇报告时不断「另存为 报告_v1 / v2」：正文是 Originator，每个版本文件是 Memento，硬盘里的版本文件夹是 Caretaker。
            保存时只记关键内容（标题、正文、字数统计的原始数据），而不是把「当前窗口大小、笔的位置、撤销历史」也塞进去；
            新版本软件打开旧版 .doc 时要能自动升级格式——这就是版本迁移。
          </p>
        </aside>
      </section>

      <!-- 2. 游戏里的四类快照 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          游戏里的四类快照：存档、撤销、回滚、检查点
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          备忘录模式在游戏里最常见的四个落点，<strong>结构相似但取舍完全不同</strong>：有的追求跨版本兼容，有的追求每帧速度，有的追求内存可控。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">应用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">载体 / 生命周期</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">核心要求</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型实现</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">存档 / 读档</td><td class="px-4 py-2 border border-slate-200">磁盘 <code class="bg-slate-100 px-1 rounded text-xs font-mono">user://</code>，跨版本长期存在</td><td class="px-4 py-2 border border-slate-200">稳定、可迁移、防损坏、体积小</td><td class="px-4 py-2 border border-slate-200">JSON + 版本号 + 校验 + 原子写入</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">撤销 / 重做</td><td class="px-4 py-2 border border-slate-200">内存栈，随会话结束销毁</td><td class="px-4 py-2 border border-slate-200">操作可逆、撤销栈有上限、新操作清空 redo</td><td class="px-4 py-2 border border-slate-200">命令对象（Command）或状态快照栈</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">回滚帧 / 物理预测</td><td class="px-4 py-2 border border-slate-200">内存环形缓冲，只留最近几十帧</td><td class="px-4 py-2 border border-slate-200">极小、固定分配、确定性、O(1) 读写</td><td class="px-4 py-2 border border-slate-200">定长 struct 数组 + 帧号取模</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">检查点 / Boss 重试</td><td class="px-4 py-2 border border-slate-200">内存快照栈，当前关卡内多次恢复</td><td class="px-4 py-2 border border-slate-200">恢复快、不重复加载场景、节点池复用</td><td class="px-4 py-2 border border-slate-200">快照出/入栈 + 对象池 + 重新初始化</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Boss 战重试</strong>是检查点的经典场景：在进 Boss 房门口存一份快照；玩家死亡时不要
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ReloadCurrentScene()</code> 整场景重来（慢，而且容易漏掉 UI、音频、对象池状态），
          而是从快照恢复玩家与敌人列表、重置技能冷却与投射物对象池、恢复随机种子，让战斗像「倒带」一样重新开始。
        </p>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>检查点快照必须包含<strong>「隐藏状态」</strong>：冷却计时器、无敌帧、buff 剩余时间、连击计数、AI 攻击计时器、随机数状态、对象池当前激活对象。
            只恢复血量和坐标，玩家就能带着「0 冷却火球」或「永久无敌帧」重打 Boss——这是重试 bug 的重灾区。</p>
        </aside>

      </section>

      <!-- 3. 快照设计与载体 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          快照设计：存什么、存成什么、用 Godot 哪个 API
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">只存必要数据：存「事实」，不存「表现」和「引用」</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>存稳定 ID，不存节点引用</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ConfigId = "slime"</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CheckpointId = "boss-gate"</code>；
            绝不存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 引用、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NodePath</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">InstanceId</code>——后两者会随场景重构或重启失效。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>存源数据，不存派生值</strong>：存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hp</code>，不存血条宽度；存等级与经验，不存战力评分；读档后由逻辑重算派生值，改公式时旧存档自动受益。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>存核心状态，也存隐藏状态</strong>：坐标、速度、血量、金币、背包、关卡进度、已触发事件；加上冷却、buff 计时、随机数状态、对象池激活列表、存档时间戳。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>版本号从第一天就有</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Version</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnvelopeVersion</code> 写进文件顶部；没有版本号的旧档是技术债。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>快照与运行时彻底脱钩</strong>：快照里的 list / 子对象都要独立副本，不能和运行时共享引用（第 7 节）。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">载体选择：Godot 的三种文件 API</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型写法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">注意</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FileAccess + JSON</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FileAccess.Open</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">System.Text.Json</code></td><td class="px-4 py-2 border border-slate-200">玩家存档、设置快照、需要调试/迁移的数据</td><td class="px-4 py-2 border border-slate-200">可读、好迁移；体积比二进制大、解析偏慢；注意别让运行时对象混进 DTO</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">FileAccess + 二进制</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">StoreVar</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">StoreBuffer</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">BinaryWriter</code></td><td class="px-4 py-2 border border-slate-200">紧凑存档、录像/回放、性能敏感记录</td><td class="px-4 py-2 border border-slate-200">不可读、字段顺序就是协议；必须自带版本头与长度校验</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ConfigFile</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">SetValue</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Save</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Load</code></td><td class="px-4 py-2 border border-slate-200">音量、按键、画质、语言等设置（<code class="bg-slate-100 px-1 rounded text-xs font-mono">user://settings.cfg</code>）</td><td class="px-4 py-2 border border-slate-200">键值 + 基础 Variant 友好；不适合复杂嵌套快照与大量记录，版本管理仍需自己加 key</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">ResourceSaver</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">ResourceSaver.Save</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">ResourceLoader.Load</code></td><td class="px-4 py-2 border border-slate-200">编辑器资产、同一构建内的内部缓存</td><td class="px-4 py-2 border border-slate-200">绑定类名/脚本路径：改类名、移文件或重构属性会让旧存档丢值甚至读不出；<strong>不要加载来历不明的敌方 .tres</strong></td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>回滚帧</strong>一般<strong>不落盘</strong>，更不用 JSON：它就在内存里用定长 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">struct</code> 数组按帧号取模存放，
          零 GC、O(1) 读写，只保留最近 32～128 帧（60fps 下约 0.5～2 秒）。<strong>玩家存档</strong>则优先选可迁移、可调试、可校验的方案，JSON 是默认起点；
          <strong>数据量大且已稳定</strong>时再考虑二进制 + 版本头。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：写路径只用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">user://</code></strong><br/>
            导出后 <code class="bg-amber-100 px-1 rounded text-xs font-mono">res://</code> 位于只读 PCK 中，写入会失败（编辑器里却能写，容易误判）。
            存档目录统一放 <code class="bg-amber-100 px-1 rounded text-xs font-mono">user://saves/</code>；需要拿到系统绝对路径时用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">ProjectSettings.GlobalizePath("user://saves")</code>。槽位名要白名单过滤（字母/数字/下划线），防止 <code class="bg-amber-100 px-1 rounded text-xs font-mono">../</code> 路径穿越。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>每次存档前把当前状态拍成<strong>新快照对象</strong>再交给 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SaveService.Save</code>；
            不要在存档过程中让游戏逻辑继续修改同一批列表（存档前暂停或同步拷贝）。旧版 JSON 样本放进测试夹具，
            每次改字段都跑一遍迁移测试：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">v1 → v3</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">v2 → v3</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">当前版 → 当前版</code>。</p>
        </aside>
      </section>

      <!-- 4. 实战一：存档快照 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战一：Godot 存档快照类（保存 / 读取 / 版本迁移 / 原子写入）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面这套实现覆盖生产存档的四个必备件：<strong>快照数据模型</strong>、<strong>带版本迁移</strong>、
          <strong>带信封校验和（SHA-256）</strong>、<strong>原子写入（tmp → 回读校验 → 旧档转 .bak → 替换）</strong>。
          读取时主档失败自动回退 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.bak</code>。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">数据模型 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveModels.cs</code>（纯 DTO，不含 Godot 节点）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="saveModelsCode" title="Scripts/Save/SaveModels.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          版本迁移 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveMigrator.cs</code>：v1 旧档把敌人类型写成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">type</code> 且没有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxHp</code>，v2 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">playTimeSeconds</code>，v3 统一成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayTime</code>（秒，double）；迁移后旧字段清空、版本号推进到 3：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="saveMigratorCode" title="Scripts/Save/SaveMigrator.cs" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">存档服务 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveService.cs</code>（保存返回成功/失败消息，读取自动回退备份）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="saveServiceCode" title="Scripts/Save/SaveService.cs" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">环节</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">防的是什么</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">信封 + SHA-256</td><td class="px-4 py-2 border border-slate-200">payload 序列化后哈希，与内容一起存</td><td class="px-4 py-2 border border-slate-200">截断、半写入、手工改坏导致的反序列化崩溃</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">临时文件 + 回读 + 替换</td><td class="px-4 py-2 border border-slate-200">写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.tmp</code> → 读回比对 → 旧档改 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.bak</code> → 重命名 tmp</td><td class="px-4 py-2 border border-slate-200">写到一半崩溃/断电把唯一存档写坏</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">主档 → 备份回退</td><td class="px-4 py-2 border border-slate-200">先试主档，校验失败再试 <code class="bg-slate-100 px-1 rounded text-xs font-mono">.bak</code></td><td class="px-4 py-2 border border-slate-200">主档损坏/被截断导致玩家丢档</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">版本迁移 + 校验</td><td class="px-4 py-2 border border-slate-200">先读版本、检查方向、链式迁移、再检查基本合法性</td><td class="px-4 py-2 border border-slate-200">旧档读不进、新档被旧程序误读、非法数据进游戏</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：校验和只保证「没坏/没被无意改」，不是反作弊</strong><br/>
            客户端存档的 SHA-256 也能被玩家重算后改写。单机可以防误改和损坏；竞技/排行榜/内购相关数据必须<strong>服务端权威</strong>或由服务器签名，
            客户端只缓存展示。想增加门槛可做混淆/加密，但不要把它当安全边界。</p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>每次存档前把当前状态拍成<strong>新快照对象</strong>再交给 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">SaveService.Save</code>；
            不要在存档过程中让游戏逻辑继续修改同一批列表（存档前暂停或同步拷贝）。旧版 JSON 样本放进测试夹具，
            每次改字段都跑一遍迁移测试：<code class="bg-emerald-100 px-1 rounded text-xs font-mono">v1 → v3</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">v2 → v3</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">当前版 → 当前版</code>。</p>
        </aside>
      </section>

      <!-- 5. 实战二：检查点与对象池 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex gap-2 items-center">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战二：Checkpoint 管理器 —— 撤销栈 + 对象池复用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这一例服务于<strong>关卡检查点与 Boss 战重试</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CheckpointManager</code> 是 Caretaker，
          维护一个<strong>有上限的快照历史栈</strong>（同时也是撤销/重做栈）和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">redo</code> 栈；
          恢复时不让 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyManager</code> 重新实例化节点，而是把现有敌人<strong>归还对象池再取出复用</strong>，
          避免频繁 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate</code> 造成卡顿与泄漏。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="checkpointCode" title="Scripts/Checkpoint/CheckpointSystem.cs" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>SaveCheckpoint 的语义是「操作前留底」</strong>：保存后玩家/敌人继续行动；Undo 弹栈并应用上一条快照，同时把「当前状态」压进 redo；新操作调用 SaveCheckpoint 时清空 redo（分支作废）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>RestoreLatest 不回退历史</strong>：Boss 重试会反复回到同一个检查点，所以它只是<strong>读取栈顶并应用</strong>，不弹栈；历史长度保持不变，玩家可以多次重试。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>对象池要完整重置</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForPool</code> 必须停物理、隐藏、清速度、重置碰撞层/计时器/信号连接；否则复用的敌人带着上一局的状态或残留回调。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>历史栈必须有上限</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MaxHistory</code> 满了丢最旧一条；否则长关卡里无限存快照会持续吃内存。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>真实项目还要恢复</strong>：冷却/无敌帧/buff 计时、投射物池、镜头位置、BGM/战斗状态机、随机数状态（示例里已存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RngState</code>）。</span> </li>
        </ul>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>「恢复」应当写成 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ApplySnapshot</code> 这种<strong>幂等</strong>操作：连续调用两次结果一致；
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">EnemyManager.Apply</code> 先把所有活跃敌人归还池再按快照取出，天然幂等。避免在恢复过程中发事件、加分数或触发动画回调造成二次副作用。</p>
        </aside>

      </section>

      <!-- 6. 实战三：回滚帧 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实战三：运行时回滚帧快照（环形缓冲 + 确定性重算）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          格斗/动作游戏的<strong>回滚网络同步（Rollback Netcode）</strong>是备忘录模式的最硬核用法：本地先按预测输入推进若干帧，
          收到服务器/对手的权威输入后发现不一致，就<strong>回滚到那一帧的已存状态</strong>，用正确输入重算，再重放后续帧。
          要求：状态极小、每帧保存、O(1) 读取、<strong>模拟完全确定性</strong>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="rollbackCode" title="Scripts/Rollback/RollbackSimulator.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">演示：本地先预测连续 5 帧向右走，随后确认第 3 帧其实是向左，触发回滚：</p>
        <div class="mb-4">
          <Code language="csharp" :code="rollbackDemoCode" title="Scripts/Rollback/RollbackDemo.cs" />
        </div>

        <div class="mb-4">
          <Code language="bash" :code="rollbackOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>槽位 = 帧号 % 容量</strong>：无需搬移数据，Push/TryGet 都是 O(1)；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">state.Frame == frame</code> 用来识别槽位是否已被更新的帧覆盖（超出回滚窗口就拒绝）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>存的是「帧开始时的状态」+「该帧输入」</strong>：回滚时先恢复帧开始状态，再用确认输入模拟这一帧，然后按记录输入重放后续帧。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>确定性铁律</strong>：模拟里禁止 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Randf()</code> 全局随机、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DateTime.Now</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Dictionary</code> 无序遍历、依赖引擎物理的浮点差异；随机数状态放在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FighterState</code> 里随快照保存与推进。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>指针压缩技巧</strong>：帧号可用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 存，状态里只放定长值类型（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">float/int/uint</code>），不要 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List</code> / 字符串 / 节点引用——避免每次 Push 分配堆内存与 GC。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>示例是简化版</strong>：生产实现还需要独立的「本地输入历史 + 确认输入历史」，重算后把纠正后的帧写回缓冲；跨机确定性常配合定点数或锁定浮点精度，并设输入延迟（input delay）减少回滚频率。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像前端<strong>乐观更新（optimistic UI）</strong>：点「点赞」先本地 +1，接口返回失败再回滚到请求前状态重渲染。
            要能回滚，就必须保存「请求前快照」并保证状态不可变/可重放；如果状态里混进了随机 ID 或当前时间，重放结果就会对不上。
            devtools 的时间旅行也是同一个原理。</p>
        </aside>
      </section>

      <!-- 7. 不可变性与深拷贝 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          不可变性与深拷贝：快照绝不能和运行时共享引用
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          备忘录模式最致命的 bug 是<strong>快照「活了」</strong>：你保存了一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GameSnapshot</code>，
          但它里面的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List</code> 或子对象和运行时是同一份引用，游戏继续运行把快照也改了，读档时「回到未来」。
          C# 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MemberwiseClone()</code>、对象初始化器直接赋引用、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToArray()</code> 共享元素，都会踩中。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="immutabilityCode" title="❌ 浅拷贝 vs ✅ 深拷贝与不可变" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每一层集合都要新建</strong>：外层 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">List</code> 新对象、每个元素也要 Clone/新建；嵌套的字典、数组、子条目同理。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>恢复时读快照，不改快照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Apply(snapshot)</code> 只读取快照字段写回运行时；不要为了省复制把快照对象直接赋给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_playerState</code>，否则下一次运行又会改脏历史快照。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不可变约束</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">init</code> / 私有 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">set</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">record</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">readonly</code> 结构明确表达「创建后不修改」；对 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IReadOnlyList</code> 暴露集合。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Godot 对象别进快照</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource.Duplicate(true)</code> 能深拷贝资源及其子资源，但它是资源模板用的；节点、信号连接、计时器不是资源，应该转换成 ID/数值放进纯 C# 快照类。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>隐藏状态清单</strong>：位置 + 速度 + 朝向、HP/MP/护盾/无敌帧、每个技能的冷却计时、buff/debuff 剩余时间、连击/蓄力、AI 状态机当前状态与计时、随机种子/状态、已拾取/已触发事件、对象池激活列表、关卡检查点。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：忘记随机种子和计时器，读档就「无法复现」</strong><br/>
            玩家 SL 大法刷暴击/掉落，本质就是存档里没保存随机数状态。只要存档或检查点里保存 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RngState</code>，
            读档时恢复它，重开战斗就会得到同样的随机序列（或者你也可以故意不存、重置为新种子）。同理，
            冷却/无敌帧/攻击计时器不存，读档后不是强到离谱就是原地发呆。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            快照像「给房间拍照片」：你必须真的拍下当时的样子，而不是在墙上挂一面镜子——房间继续变动，镜子里看到的也跟着变，那就不是快照。
            深拷贝 = 拍照冲印；浅拷贝 = 挂镜子。</p>
        </aside>
      </section>

      <!-- 8. 增量 vs 全量、存档安全 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          增量快照 vs 全量快照 &amp; 存档安全
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">全量还是增量？</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">全量快照（Full）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">增量快照（Delta）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内容</td><td class="px-4 py-2 border border-slate-200">当前完整状态</td><td class="px-4 py-2 border border-slate-200">相对上一个关键帧（Keyframe）的变化：改哪几个字段/增删哪些对象</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点</td><td class="px-4 py-2 border border-slate-200">实现简单、恢复单步、任意一条都能独立读</td><td class="px-4 py-2 border border-slate-200">内存/磁盘小，适合大世界、RTS 大量单位</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点</td><td class="px-4 py-2 border border-slate-200">每帧/每次快照复制全量，贵</td><td class="px-4 py-2 border border-slate-200">恢复需要回放链；链中一环损坏或迁移复杂；调试更难</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用</td><td class="px-4 py-2 border border-slate-200">存档、检查点、回滚帧（配合环形缓冲）</td><td class="px-4 py-2 border border-slate-200">大世界定时存盘、录像/回放、超长撤销历史</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          工程上常用<strong>「关键帧 + 增量」</strong>：每隔 N 帧/每 10 秒存一份全量关键帧，中间存 delta；恢复时找到最近关键帧再依次回放。
          每条 delta 都要带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BaseFrame</code>，链断了就拒绝或退回上一个关键帧。
          回滚网络同步通常<strong>不用 delta</strong>：它要 O(1) 跳到任意历史帧，所以用定长环形缓冲存全量小状态；
          存档也通常不急着上 delta，除非 profiling 证明快照复制真的成了瓶颈。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">存档安全：不丢档、不写坏、不怕旧版本</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>原子写入</strong>：永远先写同目录下的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tmp</code>，写完后 flush 并回读校验，再<strong>重命名</strong>覆盖目标。直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Open(path, Write)</code> 会在打开时立刻清空原文件，程序中途崩溃/断电就只剩半截。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>保留 .bak 并回退</strong>：替换前把旧主档改名为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.bak</code>；读取时主档失败自动尝试备份。更稳妥可保留最近两份轮转备份。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>完整性校验</strong>：小文件用 CRC32/FNV 快，大存档或防篡改用 SHA-256；通过后再反序列化，失败不要抛到主循环崩溃，而是回退备份/提示玩家。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600"><strong>输入防御</strong>：槽位名白名单、文件大小上限、反序列化后校验数值范围（血量、坐标、背包数量）、不要反序列化任意类型、不要加载不可信 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span> <span class="text-slate-600"><strong>版本策略</strong>：版本号必写；配表/存档版本高于程序支持时拒绝加载；旧版本走迁移函数；迁移后立刻校验结果合法性；迁移代码写单测。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">6</span> <span class="text-slate-600"><strong>服务器权威</strong>：联网游戏的进度/金币/掉落若由客户端存档说了算，必然可被改档；关键数据放服务端或使用服务端签名。</span> </li>
        </ol>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「保存」设计成<strong>可失败操作</strong>（示例返回 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">bool</code> + <code class="bg-emerald-100 px-1 rounded text-xs font-mono">message</code>）：
            磁盘满、权限不足、路径非法时告诉玩家「保存失败」，而不是抛异常打断游戏；UI 上区分「覆盖保存」「另存槽位」「读取备份」。
            再加一条自动存档（autosave）与手动存档分开的槽位，写坏了还有退路。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>存档里<strong>不要放节点路径</strong>（<code class="bg-blue-100 px-1 rounded text-xs font-mono">/root/Level/Enemies/Slime3</code>）或节点 <code class="bg-blue-100 px-1 rounded text-xs font-mono">InstanceId</code>：
            改一次场景结构、改个节点名、重启一次游戏（InstanceId 变化），旧档就找不到对象。存 <code class="bg-blue-100 px-1 rounded text-xs font-mono">ConfigId + 实例序号/坐标</code>，
            读档时由管理器按配置重新创建/从池中取出——对象是「重建」的，不是「找回」的。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">快照类 bug 的共同点是「当时看着正常，过一会儿/换个版本/重启一下才出问题」。下面六类最常踩：</p>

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
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">浅拷贝</td><td class="px-4 py-2 border border-slate-200">读档/撤销后数据没变回去，或历史快照被后续操作悄悄改了</td><td class="px-4 py-2 border border-slate-200">逐层新建集合与子对象；恢复时只读快照；用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">record/init</code> 表达不可变</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">漏存隐藏状态/随机种子</td><td class="px-4 py-2 border border-slate-200">读档后冷却归零、无敌帧永久、SL 刷暴击、AI 行为异常</td><td class="px-4 py-2 border border-slate-200">按清单存冷却、buff 计时、速度、AI 状态与计时、RNG 状态、对象池激活列表</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">版本升级读旧档崩溃</td><td class="px-4 py-2 border border-slate-200">更新后老玩家读档报错/进度清零</td><td class="px-4 py-2 border border-slate-200">首版就写 version；DTO 可空字段 + 默认值；链式迁移 + 迁移测试；未来版本拒绝</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">直接覆盖写</td><td class="px-4 py-2 border border-slate-200">崩溃/断电后存档变 0 字节或半截 JSON，主档丢失</td><td class="px-4 py-2 border border-slate-200">写 tmp → 回读 → 旧档转 bak → 重命名；读取回退 bak</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">存档里放节点路径</td><td class="px-4 py-2 border border-slate-200">重构场景后读档找不到节点、报错或对象丢失</td><td class="px-4 py-2 border border-slate-200">存 configId/逻辑 ID + 数值；读档由管理器重建或复用节点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">回滚模拟不确定</td><td class="px-4 py-2 border border-slate-200">回滚后位置/伤害与预期差一点，联机频繁抖动重算</td><td class="px-4 py-2 border border-slate-200">模拟内无时钟/全局随机/哈希顺序；RNG 状态入快照；定长 struct 环形缓冲</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：撤销栈的两类常见漏洞</strong><br/>
            1. <strong>不清 redo</strong>：Undo 后做新操作，旧 Redo 还留着，玩家按重做会跳到另一条时间线；每次新操作必须 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_redo.Clear()</code>。<br/>
            2. <strong>历史无限增长</strong>：每次操作都深拷贝整局状态且不设上限，长时间游玩内存持续上涨；给历史栈设上限并复用对象池，
            大状态考虑增量快照（delta）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：恢复只做了一半</strong><br/>
            把数值写回去不等于恢复完成：物理速度/重力、碰撞层与可碰撞状态、动画状态机、信号回调、定时器、UI 显示、音频切换、对象池里的投射物与特效都要一起重置。
            典型症状是「读档后角色穿墙」「Boss 卡在死亡动画」「场上残留上一局的子弹」——把 <code class="bg-amber-100 px-1 rounded text-xs font-mono">ApplySnapshot</code> 写成集中、幂等的一处，
            所有子系统都登记进去，比散落各处可靠。</p>
        </aside>

      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结：快照是「时间上的数据副本」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          备忘录模式看似只是「把状态存起来」，真正落地时考的是<strong>边界</strong>：什么该存、存成什么格式、什么时候存、存坏了怎么办、旧数据怎么办。
          把状态变成不可变数据、让 Caretaker 只负责保管、让 Originator 集中恢复，是四类应用（存档、撤销、回滚、检查点）共享的骨架。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>选型</strong>：长期持久化用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">user://</code> + JSON/二进制 + 版本迁移 + 校验 + 原子写入；设置用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ConfigFile</code>；每帧回滚用内存定长 struct 环形缓冲；检查点用快照栈 + 对象池。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>内容</strong>：只存事实（稳定 ID、数值、RNG 状态、计时器），不存派生值、节点引用、节点路径和 InstanceId；隐藏状态与随机种子决定读档后能否复现。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不可变</strong>：深拷贝每一层，恢复时只读快照；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">MemberwiseClone</code> 和共享 List 是头号陷阱。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>安全</strong>：临时文件 + 回读校验 + 备份回退；槽位白名单与范围校验；客户端校验和只防损坏，不防作弊。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>演进</strong>：版本号从第一版就有；只往前迁移；旧档样本进单测；配表与存档两套版本迁移思路一致——都是「让旧数据能被新代码安全消费」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>克制</strong>：小状态全量快照足够简单可靠；只有 profiling 证明复制成本痛了，再上增量快照/关键帧 + delta。</span> </li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            到这里可以把两篇串起来：<strong>数据驱动</strong>是把「外部内容」安全地读进来，<strong>备忘录</strong>是把「内部状态」安全地存出去——
            两者共用同一套工程纪律：强类型边界、版本迁移、校验、fail fast、原子写入、可测试的迁移夹具。
            就像 Go 服务的配置加载与状态持久化，只是游戏对每帧延迟和内存更敏感。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            写存档就像做前端表单草稿：<code class="bg-purple-100 px-1 rounded text-xs font-mono">structuredClone</code> 深拷贝草稿、<code class="bg-purple-100 px-1 rounded text-xs font-mono">version</code> 字段做迁移、写完再原子替换、
            旧数据兜底默认值；回滚帧是乐观更新的高级版，检查点是撤销栈的关卡版。核心永远是：<strong>快照是独立、不可变、可验证的数据</strong>。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-opt-3-data-driven'" text="← 上一节：数据驱动与配表" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-anti-patterns'" text="下一节：反模式与实战选型 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "备忘录模式" },
  { id: "sec-2", name: "四类快照" },
  { id: "sec-3", name: "快照设计与载体" },
  { id: "sec-4", name: "存档快照与迁移" },
  { id: "sec-5", name: "检查点与对象池" },
  { id: "sec-6", name: "回滚帧快照" },
  { id: "sec-7", name: "不可变与深拷贝" },
  { id: "sec-8", name: "增量 vs 全量 / 安全" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// 角色协作流程
// 四类快照对比
// 回滚时间线
// 存档 DTO
const saveModelsCode = `using System.Collections.Generic;
using System.Text.Json.Serialization;
public sealed class PlayerState
{
    public int Hp { get; set; } = 100;
    public int MaxHp { get; set; } = 100;
    public int Level { get; set; } = 1;
    public float X { get; set; }
    public float Y { get; set; }
    public int Gold { get; set; }
}
public sealed class EnemyState
{
    public string ConfigId { get; set; } = "";
    public int Hp { get; set; }
    public int MaxHp { get; set; } = 30;
    public float X { get; set; }
    public float Y { get; set; }
    // v1 旧字段：敌人类型字符串，迁移时转成 ConfigId
    [JsonPropertyName("type")] public string? LegacyType { get; set; }
}
public sealed class SaveSnapshot
{
    public const int CurrentVersion = 3;
    public int Version { get; set; } = CurrentVersion;
    public string LevelId { get; set; } = "forest-01";
    public string CheckpointId { get; set; } = "start";
    public PlayerState Player { get; set; } = new();
    public List<EnemyState> Enemies { get; set; } = new();
    public uint RngState { get; set; } = 1;
    public double PlayTime { get; set; }
    [JsonPropertyName("playTimeSeconds")] public int? LegacyPlayTimeSeconds { get; set; }
    public long SavedAtUnix { get; set; }
}
public sealed class SaveEnvelope
{
    public int EnvelopeVersion { get; set; } = 1;
    public string Payload { get; set; } = "";
    public string Sha256 { get; set; } = "";
}`

// 迁移器
const saveMigratorCode = `using System.IO;

public static class SaveMigrator
{
    public static SaveSnapshot Migrate(SaveSnapshot s)
    {
        if (s.Version > SaveSnapshot.CurrentVersion)
            throw new InvalidDataException(
                $"存档版本 {s.Version} 高于程序支持的 {SaveSnapshot.CurrentVersion}，请升级游戏");

        if (s.Version < 2)
        {
            // v1 -> v2：type -> configId，补 MaxHp 与随机种子
            foreach (var e in s.Enemies)
            {
                if (string.IsNullOrEmpty(e.ConfigId) && !string.IsNullOrEmpty(e.LegacyType))
                    e.ConfigId = e.LegacyType.Trim().ToLowerInvariant();
                if (e.MaxHp <= 0) e.MaxHp = 30;
            }
            if (s.RngState == 0) s.RngState = 1;
            s.Version = 2;
        }

        if (s.Version < 3)
        {
            // v2 -> v3：补检查点；旧秒数字段转到 PlayTime
            if (string.IsNullOrEmpty(s.CheckpointId)) s.CheckpointId = "start";
            if (s.LegacyPlayTimeSeconds.HasValue)
                s.PlayTime = s.LegacyPlayTimeSeconds.Value;
            s.LegacyPlayTimeSeconds = null;
            s.Version = 3;
        }
        return s;
    }
}`

// 存档服务
const saveServiceCode = `using System;
using System.IO;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using System.Text.Json.Serialization;
using Godot;
public static class SaveService
{
    private const string SaveDir = "user://saves";
    private static readonly JsonSerializerOptions Options = new()
    {
        WriteIndented = true,
        PropertyNameCaseInsensitive = true,
        DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,
    };
    private static readonly UTF8Encoding Utf8NoBom = new(false);
    public static string SlotPath(string slot) => $"{SaveDir}/{slot}.json";
    public static bool Save(string slot, SaveSnapshot snapshot, out string message)
    {
        try
        {
            snapshot.Version = SaveSnapshot.CurrentVersion;
            snapshot.SavedAtUnix = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
            string payload = JsonSerializer.Serialize(snapshot, Options);
            var envelope = new SaveEnvelope { Payload = payload, Sha256 = Sha256Hex(payload) };
            WriteAtomic(SlotPath(slot), JsonSerializer.Serialize(envelope, Options));
            message = $"已保存 {slot}（{snapshot.Enemies.Count} 个敌人）";
            return true;
        }
        catch (Exception ex)
        {
            message = $"保存失败: {ex.Message}";
            return false;
        }
    }
    public static bool TryLoad(string slot, out SaveSnapshot snapshot, out string message)
    {
        snapshot = new SaveSnapshot();
        string path = SlotPath(slot);
        string[] candidates = { path, path + ".bak" };
        foreach (string candidate in candidates)
        {
            if (!FileAccess.FileExists(candidate)) continue;
            try
            {
                snapshot = ReadAndVerify(candidate);
                message = $"已读取 {candidate}（已迁移到版本 {snapshot.Version}）";
                return true;
            }
            catch (Exception ex)
            {
                GD.PushWarning($"[Save] {candidate} 损坏，尝试下一个: {ex.Message}");
            }
        }
        message = "没有可用存档（主档和备份都缺失或损坏）";
        return false;
    }
    private static SaveSnapshot ReadAndVerify(string resLikePath)
    {
        string text = FileAccess.GetFileAsString(resLikePath);
        if (string.IsNullOrWhiteSpace(text)) throw new InvalidDataException("文件为空");
        SaveEnvelope? env = JsonSerializer.Deserialize<SaveEnvelope>(text, Options);
        if (env == null) throw new InvalidDataException("信封解析失败");
        if (!string.Equals(Sha256Hex(env.Payload), env.Sha256, StringComparison.Ordinal))
            throw new InvalidDataException("校验和不匹配（文件被截断或修改）");
        SaveSnapshot? snap = JsonSerializer.Deserialize<SaveSnapshot>(env.Payload, Options);
        if (snap == null) throw new InvalidDataException("快照解析失败");
        if (snap.Player.Hp < 0 || snap.Player.MaxHp <= 0)
            throw new InvalidDataException("玩家数值非法");
        return SaveMigrator.Migrate(snap);
    }
    private static void WriteAtomic(string resLikePath, string content)
    {
        string absDir = ProjectSettings.GlobalizePath(SaveDir);
        DirAccess.MakeDirRecursiveAbsolute(absDir);
        string absPath = ProjectSettings.GlobalizePath(resLikePath);
        string absTmp = absPath + ".tmp";
        string absBak = absPath + ".bak";
        using (var file = FileAccess.Open(resLikePath + ".tmp", FileAccess.ModeFlags.Write))
        {
            if (file == null) throw new IOException($"无法打开临时文件: {FileAccess.GetOpenError()}");
            file.StoreString(content);
            file.Flush();
        }
        if (FileAccess.GetFileAsString(resLikePath + ".tmp") != content)
            throw new IOException("临时文件回读校验失败");
        if (FileAccess.FileExists(resLikePath))
        {
            if (FileAccess.FileExists(resLikePath + ".bak"))
                DirAccess.RemoveAbsolute(absBak);
            if (DirAccess.RenameAbsolute(absPath, absBak) != Error.Ok)
                throw new IOException("旧档备份失败");
        }
        if (DirAccess.RenameAbsolute(absTmp, absPath) != Error.Ok)
        {
            if (FileAccess.FileExists(resLikePath + ".bak"))
                DirAccess.RenameAbsolute(absBak, absPath); // 替换失败则恢复旧档
            throw new IOException("替换主档失败");
        }
    }
    private static string Sha256Hex(string text)
    {
        byte[] hash = SHA256.HashData(Utf8NoBom.GetBytes(text));
        return Convert.ToHexString(hash);
    }
}`

// 检查点系统
const checkpointCode = `using System.Collections.Generic;
using Godot;
public sealed class PlayerSnapshot
{
    public int Hp { get; set; }
    public int MaxHp { get; set; }
    public int Gold { get; set; }
    public float X { get; set; }
    public float Y { get; set; }
    public float VelocityX { get; set; }
    public float VelocityY { get; set; }
    public PlayerSnapshot Clone() => (PlayerSnapshot)MemberwiseClone();
}
public sealed class EnemySnapshot
{
    public string ConfigId { get; set; } = "";
    public int Hp { get; set; }
    public float X { get; set; }
    public float Y { get; set; }
    public EnemySnapshot Clone() => (EnemySnapshot)MemberwiseClone();
}
public sealed class GameSnapshot
{
    public string CheckpointId { get; set; } = "";
    public string Label { get; set; } = "";
    public PlayerSnapshot Player { get; set; } = new();
    public List<EnemySnapshot> Enemies { get; set; } = new();
    public uint RngState { get; set; } = 1;
    // 深拷贝：快照和运行时对象彻底脱钩
    public GameSnapshot Clone()
    {
        var copy = new GameSnapshot
        {
            CheckpointId = CheckpointId, Label = Label, RngState = RngState,
            Player = Player.Clone(),
            Enemies = new List<EnemySnapshot>(Enemies.Count),
        };
        foreach (var e in Enemies) copy.Enemies.Add(e.Clone());
        return copy;
    }
}
public partial class Player : CharacterBody2D
{
    public int Hp { get; set; } = 100;
    public int MaxHp { get; set; } = 100;
    public int Gold { get; set; }
    public PlayerSnapshot Capture() => new()
    {
        Hp = Hp, MaxHp = MaxHp, Gold = Gold,
        X = GlobalPosition.X, Y = GlobalPosition.Y,
        VelocityX = Velocity.X, VelocityY = Velocity.Y,
    };
    public void Apply(PlayerSnapshot s)
    {
        Hp = s.Hp; MaxHp = s.MaxHp; Gold = s.Gold;
        GlobalPosition = new Vector2(s.X, s.Y);
        Velocity = new Vector2(s.VelocityX, s.VelocityY);
    }
}
public partial class Enemy : Node2D
{
    public string ConfigId { get; private set; } = "";
    public int Hp { get; private set; }
    public int MaxHp { get; private set; }
    public void Setup(string configId, int hp, int maxHp)
    {
        ConfigId = configId; Hp = hp; MaxHp = maxHp;
        Visible = true;
        SetPhysicsProcess(true);
    }
    public void ResetForPool()
    {
        Visible = false;
        SetPhysicsProcess(false);
        Position = Vector2.Zero;
    }
    public EnemySnapshot Capture() => new()
    {
        ConfigId = ConfigId, Hp = Hp,
        X = GlobalPosition.X, Y = GlobalPosition.Y,
    };
}
public partial class EnemyManager : Node2D
{
    [Export] public PackedScene EnemyScene { get; set; } = null!;
    [Export] public int DefaultMaxHp { get; set; } = 30;
    private readonly Stack<Enemy> _pool = new();
    private readonly List<Enemy> _active = new();
    public List<EnemySnapshot> Capture()
    {
        var list = new List<EnemySnapshot>(_active.Count);
        foreach (var enemy in _active) list.Add(enemy.Capture());
        return list;
    }
    public void Apply(IReadOnlyList<EnemySnapshot> snapshots)
    {
        foreach (var enemy in _active) Release(enemy);
        _active.Clear();
        foreach (var s in snapshots)
        {
            Enemy enemy = Acquire();
            enemy.GlobalPosition = new Vector2(s.X, s.Y);
            enemy.Setup(s.ConfigId, s.Hp, DefaultMaxHp);
            _active.Add(enemy);
        }
    }
    private Enemy Acquire()
    {
        if (_pool.Count > 0) return _pool.Pop();
        var enemy = EnemyScene.Instantiate<Enemy>();
        AddChild(enemy);
        return enemy;
    }
    private void Release(Enemy enemy)
    {
        enemy.ResetForPool();
        _pool.Push(enemy);
    }
}
public partial class CheckpointManager : Node
{
    [Export] public NodePath PlayerPath { get; set; } = "";
    [Export] public NodePath EnemyManagerPath { get; set; } = "";
    [Export] public int MaxHistory { get; set; } = 8;
    private Player _player = null!;
    private EnemyManager _enemies = null!;
    private readonly List<GameSnapshot> _history = new(); // 栈底 -> 栈顶
    private readonly Stack<GameSnapshot> _redo = new();
    public uint RngState { get; set; } = 1;
    public override void _Ready()
    {
        _player = GetNode<Player>(PlayerPath);
        _enemies = GetNode<EnemyManager>(EnemyManagerPath);
    }
    public void SaveCheckpoint(string id, string label)
    {
        _history.Add(new GameSnapshot
        {
            CheckpointId = id, Label = label, RngState = RngState,
            Player = _player.Capture(), Enemies = _enemies.Capture(),
        });
        _redo.Clear(); // 新操作分叉，旧 redo 作废
        if (_history.Count > MaxHistory) _history.RemoveAt(0);
        GD.Print($"[Checkpoint] 保存 '{label}'，历史深度={_history.Count}");
    }
    // Boss 战重试：反复恢复到最近检查点，不弹栈
    public bool RestoreLatest()
    {
        if (_history.Count == 0) return false;
        ApplySnapshot(_history[^1].Clone());
        return true;
    }
    public bool Undo()
    {
        if (_history.Count == 0) return false;
        var target = _history[^1];
        _history.RemoveAt(_history.Count - 1);
        _redo.Push(CaptureCurrent());
        ApplySnapshot(target.Clone());
        return true;
    }
    public bool Redo()
    {
        if (_redo.Count == 0) return false;
        var target = _redo.Pop();
        _history.Add(CaptureCurrent());
        ApplySnapshot(target.Clone());
        return true;
    }
    private GameSnapshot CaptureCurrent() => new()
    {
        RngState = RngState,
        Player = _player.Capture(),
        Enemies = _enemies.Capture(),
    };
    private void ApplySnapshot(GameSnapshot snap)
    {
        RngState = snap.RngState;
        _player.Apply(snap.Player);
        _enemies.Apply(snap.Enemies);
        GD.Print($"[Checkpoint] 恢复到 '{snap.Label}' HP={_player.Hp}");
    }
}`

// 回滚模拟
const rollbackCode = `using System;
using Godot;
public struct FighterState
{
    public int Frame;
    public float X;
    public float Y;
    public int Hp;
    public int Facing;
    public int HitstunFrames;
    public int ActiveMoveId;
    public int ActiveMoveFrame;
    public uint RngState;
}
public sealed class FrameRingBuffer
{
    private readonly FighterState[] _frames;
    private readonly int[] _inputs;
    private readonly int _capacity;
    private int _oldestFrame = -1;
    private int _latestFrame = -1;
    public FrameRingBuffer(int capacity = 64)
    {
        _capacity = capacity;
        _frames = new FighterState[capacity];
        _inputs = new int[capacity];
    }
    private static int Mod(int x, int m) => ((x % m) + m) % m;
    public int OldestFrame => _oldestFrame;
    public int LatestFrame => _latestFrame;
    public void Push(FighterState state, int input)
    {
        int slot = Mod(state.Frame, _capacity);
        _frames[slot] = state;
        _inputs[slot] = input;
        if (_oldestFrame < 0) _oldestFrame = state.Frame;
        _latestFrame = state.Frame;
        if (_latestFrame - _oldestFrame >= _capacity)
            _oldestFrame = _latestFrame - _capacity + 1;
    }
    public bool TryGet(int frame, out FighterState state, out int input)
    {
        state = default;
        input = 0;
        if (_latestFrame < 0 || frame < _oldestFrame || frame > _latestFrame) return false;
        int slot = Mod(frame, _capacity);
        state = _frames[slot];
        input = _inputs[slot];
        return state.Frame == frame; // 槽位已被新帧覆盖时返回 false
    }
}
public sealed class RollbackSimulator
{
    private readonly FrameRingBuffer _buffer = new(64);
    private FighterState _current = new() { Hp = 100, Facing = 1, RngState = 0x12345678u };
    private int _nextFrame = 1;
    public int LatestFrame => _nextFrame - 1;
    public FighterState Current => _current;
    public int OldestFrame => _buffer.OldestFrame;
    public void Step(int localInput)
    {
        int frame = _nextFrame++;
        _current.Frame = frame;
        _buffer.Push(_current, localInput); // 保存“帧开始时状态”+ 该帧输入
        Simulate(ref _current, localInput);
        _current.Frame = frame + 1;
    }
    // 收到 frame 的权威输入后回滚重算，再重放后续帧
    public bool RollbackAndResimulate(int frame, int confirmedInput)
    {
        if (!_buffer.TryGet(frame, out FighterState state, out _))
            return false; // 超出回滚窗口
        Simulate(ref state, confirmedInput);
        for (int f = frame + 1; f <= LatestFrame; f++)
        {
            if (!_buffer.TryGet(f, out _, out int oldInput)) return false;
            Simulate(ref state, oldInput);
        }
        state.Frame = LatestFrame + 1;
        _current = state;
        return true;
    }
    private static void Simulate(ref FighterState s, int input)
    {
        // 确定性规则：无时钟、无全局随机、无物理引擎、无哈希遍历
        if (s.HitstunFrames > 0) { s.HitstunFrames--; return; }
        float move = ((input & 1) != 0 ? -1f : 0f) + ((input & 2) != 0 ? 1f : 0f);
        s.X = Mathf.Clamp(s.X + move * s.Facing * 5f, 0f, 1000f);
        if ((input & 4) != 0 && s.ActiveMoveId == 0)
        {
            s.ActiveMoveId = 1;
            s.ActiveMoveFrame = 0;
        }
        if (s.ActiveMoveId != 0 && ++s.ActiveMoveFrame >= 3)
        {
            s.ActiveMoveId = 0;
            s.ActiveMoveFrame = 0;
        }
        if (move != 0f) s.Facing = move > 0f ? 1 : -1;
        uint x = s.RngState == 0 ? 1u : s.RngState; // xorshift32 随状态推进
        x ^= x << 13; x ^= x >> 17; x ^= x << 5;
        s.RngState = x;
    }
}`

const rollbackDemoCode = `using Godot;

public partial class RollbackDemo : Node
{
    public override void _Ready()
    {
        var sim = new RollbackSimulator();
        for (int i = 0; i < 5; i++) sim.Step(2); // 本地预测：连续 5 帧向右
        GD.Print($"[Rollback] 回滚前 latest={sim.LatestFrame}, X={sim.Current.X:F1}");
        bool ok = sim.RollbackAndResimulate(3, 1); // 确认第 3 帧实际向左
        GD.Print($"[Rollback] 回滚成功={ok}, latest={sim.LatestFrame}, X={sim.Current.X:F1}");
        GD.Print($"[Rollback] 可回滚窗口=[{sim.OldestFrame}, {sim.LatestFrame}]");
    }
}`

const rollbackOutput = `[Rollback] 回滚前 latest=5, X=25.0
[Rollback] 回滚成功=True, latest=5, X=0.0
[Rollback] 可回滚窗口=[1, 5]`

// 不可变性
const immutabilityCode = `// ❌ 浅拷贝：快照的列表和运行时是同一个 List
var bad = new GameSnapshot
{
    Player = _playerState,          // 引用共享：游戏继续改，快照跟着变
    Enemies = _activeEnemies,       // 同一个 List：新增敌人会“穿越”进旧快照
};

// ❌ MemberwiseClone 只复制第一层，Enemies 列表和元素仍是共享引用
public GameSnapshot Shallow() => (GameSnapshot)MemberwiseClone();

// ✅ 深拷贝：每一层都新建；恢复时只读快照
public sealed class GameSnapshot
{
    public int Frame { get; init; }
    public PlayerSnapshot Player { get; init; } = new();
    public IReadOnlyList<EnemySnapshot> Enemies { get; init; } = Array.Empty<EnemySnapshot>();
    public uint RngState { get; init; }
}

public static GameSnapshot Capture(int frame, PlayerSnapshot player, List<EnemySnapshot> live, uint rng)
{
    var enemies = new List<EnemySnapshot>(live.Count);
    foreach (var e in live)
        enemies.Add(new EnemySnapshot { ConfigId = e.ConfigId, Hp = e.Hp, X = e.X, Y = e.Y });
    return new GameSnapshot
    {
        Frame = frame,
        Player = new PlayerSnapshot { Hp = player.Hp, MaxHp = player.MaxHp, X = player.X, Y = player.Y },
        Enemies = enemies,
        RngState = rng,
    };
}`

// 原子写入示意
// 测试清单
</script>

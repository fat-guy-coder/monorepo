<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">数据驱动与配表（Data-Driven / Resource / ScriptableObject）</h1>
          <p class="text-sm text-slate-500 mt-1">把「数值与内容」从代码里搬出去：用 Resource、JSON、CSV 配表驱动玩法，配校验、版本迁移与热重载</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 优化与数据 · 3/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 逻辑与内容分离 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么要数据驱动：逻辑与内容分离
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>数据驱动（Data-Driven）</strong>的核心只有一句话：
          <strong>代码只描述「规则」，数据决定「数值与内容」</strong>。敌人有多少血、火球冷却几秒、第 3 关刷几只史莱姆——这些是数据；
          「血量归零死亡」「冷却结束才能再次施法」——这些是逻辑。
          传统写法把两者混在一起，改一个数值就要改代码、重新编译、重新发版；数据驱动把数值搬到
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> / JSON / CSV 里，策划改完配表立刻生效。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">硬编码在代码里</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">数据驱动（配表）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">改一个数值</td><td class="px-4 py-2 border border-slate-200">改 .cs → Build → 重跑 / 重发版</td><td class="px-4 py-2 border border-slate-200">改 .tres / JSON / CSV → 重载即可</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">谁来改</td><td class="px-4 py-2 border border-slate-200">只有程序员</td><td class="px-4 py-2 border border-slate-200">策划 / 美术也能在编辑器里改</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">加 50 种敌人</td><td class="px-4 py-2 border border-slate-200">加 50 个类或一大坨 switch</td><td class="px-4 py-2 border border-slate-200">加 50 个数据条目，代码一行不改</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">风险</td><td class="px-4 py-2 border border-slate-200">逻辑清楚、编译期检查强</td><td class="px-4 py-2 border border-slate-200">配错要等运行时才炸 → 必须加<strong>校验</strong></td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>快速调手感</strong>：战斗设计 80% 的时间在调数值（伤害、冷却、移速、掉落率），数据驱动让迭代周期从「几分钟编译」缩短到「几秒改表」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>内容规模化</strong>：100 个技能如果每个都写一个类，迟早变成复制粘贴地狱；配表 + 少量通用行为（策略）更容易扩展。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>内容热更 / 模组</strong>：JSON、CSV 天然适合打包后替换或做成 Mod 格式（需校验与防篡改）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>代价</strong>：配置本身也是一种「代码」——它需要 schema、默认值、校验、版本迁移和加载工具，不能把数据当草稿纸随便塞。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            数据驱动就像把「写死在组件里的文案和主题色」抽成 <code class="bg-purple-100 px-1 rounded text-xs font-mono">config.json</code> / 环境变量 / CMS 内容：
            组件只负责渲染逻辑，运营改配置就能上线新活动。Godot 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Resource</code> 则更像
            <strong>带类型、能在可视化面板里编辑的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">config</code></strong>，
            而 JSON 配表类似前端从接口拉回来的静态清单。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            和 Go 后端的<strong>配置外置</strong>一模一样：数值放 <code class="bg-teal-100 px-1 rounded text-xs font-mono">config.yaml</code> / JSON / 数据库配置表，启动时反序列化进强类型 struct，用
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">validate()</code> 校验，配置中心还能热更新。区别在于游戏配表的量级更大（几千条技能、掉落表），
            并且策划需要<strong>可视化编辑 + 表格批量导入</strong>，所以额外需要 Excel 流水线和逐条错误报告。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            代码是<strong>厨房设备与做菜步骤</strong>（怎么切、怎么炒），配表是<strong>今天的菜单和每道菜的克数</strong>。
            换菜单不需要改造灶台；但如果菜单上写了「生僻食材名」或「-50 克盐」，后厨要能在开餐前就发现并拒单，而不是端上桌才翻车——这就是校验。
          </p>
        </aside>
      </section>

      <!-- 2. 四种配置来源 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          四种配置来源：对象初始化、JSON、Godot Resource、CSV 表格
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          同一个「敌人配置」，在项目不同阶段可以用不同形态承载。没有银弹，按<strong>数据量、编辑者、是否需要跨版本兼容</strong>来选：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">形态</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点 / 坑</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">C# 对象初始化</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new EnemyConfig { ... }</code></td><td class="px-4 py-2 border border-slate-200">编译期检查、无 IO、可单测</td><td class="px-4 py-2 border border-slate-200">改数值要重编译；无法热更；策划改不动</td><td class="px-4 py-2 border border-slate-200">测试夹具、默认值、原型、程序内小常量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">JSON</td><td class="px-4 py-2 border border-slate-200">文本键值表</td><td class="px-4 py-2 border border-slate-200">通用、可 diff、跨引擎/跨语言、易热更与 Mod</td><td class="px-4 py-2 border border-slate-200">无语义类型（全是 string/number）；需手写校验；导出要配过滤器</td><td class="px-4 py-2 border border-slate-200">技能表、掉落表、关卡波次、存档与热更</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">Godot Resource</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">.tres</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">.res</code></td><td class="px-4 py-2 border border-slate-200">Inspector 可视化编辑、强类型、可拖拽引用、可嵌套子资源</td><td class="px-4 py-2 border border-slate-200">绑定 Godot 类名/脚本路径；重命名字段会静默丢值；共享实例注意别直接改</td><td class="px-4 py-2 border border-slate-200">敌人/武器/道具配置、美术引用（贴图/音效）、编辑器内调参</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">CSV / 表格导入</td><td class="px-4 py-2 border border-slate-200">Excel 导出 CSV</td><td class="px-4 py-2 border border-slate-200">策划最熟悉；批量编辑几十列很高效</td><td class="px-4 py-2 border border-slate-200">格式脆弱（引号、逗号、编码）；大多在<strong>构建期</strong>转成 JSON / Resource</td><td class="px-4 py-2 border border-slate-200">数值表、技能库、物品库、多语言文本</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          <strong>CSV 的推荐流水线</strong>：策划在 Excel / Google Sheets 维护 → 导出 UTF-8 CSV 提交进仓库 →
          导入脚本（Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EditorImportPlugin</code>，或独立 C# 工具）解析并校验 →
          生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 或 JSON → 游戏运行时只读最终产物。
          偶尔也会在运行时直接读 CSV（小工具、GM 命令），但正式内容不建议——CSV 没有类型信息，解析慢、转义规则繁琐。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">典型 CSV 长这样（UTF-8 无 BOM，首行是字段名，下面每行一条记录）：</p>
        <div class="mb-4">
          <Code language="text" :code="csvSample" title="Data/skills.csv" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          小规模读取可直接用 Godot 自带的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FileAccess.GetCsvLine()</code>（能正确处理带引号的字段），正式内容仍推荐构建期导入成强类型产物。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：CSV 的三个经典坑</strong><br/>
            1. <strong>编码</strong>：Excel 另存 CSV 常用 GBK，中文会乱码；统一 UTF-8，配合
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">FileAccess.GetCsvLine</code> 或导入工具显式检查。<br/>
            2. <strong>引号与逗号</strong>：字段里含逗号/换行必须加双引号，手写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">line.Split(',')</code> 必炸；用 CSV 解析器。<br/>
            3. <strong>空单元格</strong>：表格里的空格、空值、<code class="bg-amber-100 px-1 rounded text-xs font-mono">#N/A</code> 会被当成字符串，导入时按字段类型严格校验。
          </p>
        </aside>
      </section>

      <!-- 3. 实战一：Godot Resource -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          实战一：Godot Resource —— <code class="text-base">[GlobalClass] EnemyConfig : Resource</code>
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 是「可以被保存成文件、能在 Inspector 编辑、能被多处引用」的数据对象，
          对应 Unity 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ScriptableObject</code>。
          给它加上 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code> 后，它会被注册进「New Resource」对话框，
          策划在文件系统里右键新建就能得到一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 配置文件。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">第一步：定义数据类 EnemyConfig.cs</h3>
        <div class="mb-4">
          <Code language="csharp" :code="enemyConfigCode" title="Scripts/EnemyConfig.cs" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          几个要点：继承 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 的类仍要写
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">public partial</code>；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export]</code> 属性必须 public；
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[Export(PropertyHint.Range, "1,100000,1")]</code> 会在 Inspector 里变成带上下限的滑块/输入框，
          从<strong>编辑期</strong>就挡住一部分非法值。<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Validate()</code> 则留给加载期做兜底校验。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">第二步：在编辑器里创建 .tres 文件</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600">先 <strong>Build</strong>，否则新加的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[GlobalClass]</code> 不会出现在编辑器里。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600">在 FileSystem 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://Data/Enemies/</code> 目录右键 → <strong>New Resource</strong> → 搜索 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">EnemyConfig</code> → 保存为 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">slime.tres</code>。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600">选中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">slime.tres</code>，在 Inspector 填 Id、血量、移速、行为类型，保存。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span> <span class="text-slate-600">在敌人场景里把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">slime.tres</code> 拖进 Enemy 节点的 <strong>Config</strong> 槽位，或由生成器按 Id 加载。</span> </li>
        </ol>

        <div class="mb-4">
          <Code language="text" :code="enemyTresSample" title="Data/Enemies/slime.tres（文本资源，可读可 diff）" :hiddenToolbar="true" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">.tres</code> 是文本格式，能进 Git diff、方便 code review；
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">.res</code> 是二进制格式，加载稍快但不可读。项目内配置优先用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">.tres</code>；
            如果想把一个配置变体（如「精英史莱姆」）基于原配置改，直接复制 <code class="bg-blue-100 px-1 rounded text-xs font-mono">slime.tres</code> 改几项即可，不需要写子类。</p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">第三步：敌人读取配置并运行</h3>
        <div class="mb-4">
          <Code language="csharp" :code="enemyCode" title="Scripts/Enemy.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行场景，Output 面板类似：</p>
        <div class="mb-4">
          <Code language="bash" :code="enemyRunOutput" title="📟 Output" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要在共享 Resource 上存运行时状态</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Load&lt;EnemyConfig&gt;("res://.../slime.tres")</code>（以及 Inspector 拖拽的引用）拿到的是<strong>同一个共享实例</strong>。
            如果你写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Config.MaxHp -= damage;</code>，场上所有史莱姆会一起掉血，甚至编辑器里的资源也被改脏。
            正确做法：运行时状态放在 Enemy 自己的字段（<code class="bg-amber-100 px-1 rounded text-xs font-mono">_hp</code>），或者在需要修改副本时调用
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Config.Duplicate(true)</code> 深拷贝一份。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>Resource 只做<strong>只读模板</strong>——加载时校验、运行时读取；
            需要「每实例独立修改」的数据，复制到普通 C# 对象（如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">EnemyRuntime</code>）里。
            同时给所有 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">[Export]</code> 字段写合理默认值，避免新建时出现 0 血、0 攻击的怪。</p>
        </aside>
      </section>

      <!-- 4. 实战二：JSON 技能表 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          实战二：JSON 技能表加载、校验与版本迁移
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          技能、掉落、波次这类<strong>成百上千条同类记录</strong>，用 JSON 表更方便批量维护与热更。关键思路是三层分离：
          <strong>DTO（原始 JSON 形状，字段全可空）</strong> → <strong>迁移 + 校验</strong> → <strong>强类型运行时定义 SkillDef</strong>。
          校验失败就<strong>一次性</strong>把所有错误列出来并拒绝启动，而不是带病运行。
        </p>

        <p class="text-slate-600 mb-2 leading-relaxed">配表文件 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://Data/skills.json</code>：</p>
        <div class="mb-4">
          <Code language="json" :code="skillJsonSample" title="Data/skills.json" />
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="skillDatabaseCode" title="Scripts/SkillDatabase.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">加载、迁移与校验器 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SkillLoader.cs</code>（引用上一块的数据定义）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="skillLoaderCode" title="Scripts/SkillLoader.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">使用方：</p>
        <div class="mb-4">
          <Code language="csharp" :code="skillDemoCode" title="Scripts/SkillDemo.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">正常输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="skillRunOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">如果配表里写错两处（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">power</code> 超范围、某条缺 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">id</code>），加载器抛出的错误会一次列全：</p>
        <div class="mb-4">
          <Code language="text" :code="skillErrorOutput" title="📟 校验失败输出" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">校验要覆盖的类别，越靠前越容易在加载期发现：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">校验类别</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不校验的后果</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺字段</td><td class="px-4 py-2 border border-slate-200">没有 id / behavior</td><td class="px-4 py-2 border border-slate-200">空字符串进入字典，查表永远失败</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型错</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">"power": "35"</code></td><td class="px-4 py-2 border border-slate-200">反序列化直接抛 JsonException，整表读不进</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">枚举非法</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">"kind": "Explosion"</code></td><td class="px-4 py-2 border border-slate-200">静默落到默认枚举值，技能行为全错</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">重复 ID</td><td class="px-4 py-2 border border-slate-200">两条都是 fireball</td><td class="px-4 py-2 border border-slate-200">后一条覆盖前一条，策划以为改的是另一条</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">范围校验</td><td class="px-4 py-2 border border-slate-200">power = 0 或负数</td><td class="px-4 py-2 border border-slate-200">治疗/伤害计算出错，甚至除零</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跨表引用</td><td class="px-4 py-2 border border-slate-200">behavior 在策略注册表里不存在</td><td class="px-4 py-2 border border-slate-200">第一次施法才 KeyNotFound，战斗中途崩溃</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">版本检查</td><td class="px-4 py-2 border border-slate-200">配表 version 比程序新</td><td class="px-4 py-2 border border-slate-200">旧程序读新表，丢字段 / 行为错乱</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>JSON 里的<strong>数值不要加引号</strong>；Godot 也自带 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Json.ParseString()</code>（返回 Variant），但
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Text.Json</code> 有强类型 DTO、可空字段、特性名映射，还能脱离引擎跑单元测试，配表场景更顺手。
            注意导出时 JSON 属于<strong>非资源文件</strong>，要在导出预设里加 <code class="bg-blue-100 px-1 rounded text-xs font-mono">*.json</code> 过滤器（见第 6 节）。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别只校验单张表</strong><br/>
            单表校验只能保证「字段合法」，还要在启动时做<strong>跨表校验</strong>：技能表里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">behavior</code> 必须在行为注册表存在、
            敌人掉落表里的物品 <code class="bg-amber-100 px-1 rounded text-xs font-mono">itemId</code> 必须在物品表存在、关卡波次引用的敌人必须在敌人表存在。
            这类错误放到加载期集中拦截，成本最低。</p>
        </aside>
      </section>

      <!-- 5. 实战三：数据 + 策略 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          实战三：数据驱动数值 + 代码策略结合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          纯数据驱动覆盖不了所有变化：「暴击怎么算」「护甲是减法还是百分比减免」是<strong>算法差异</strong>，不是数值差异。
          把两者结合才是工程上最常用的形态：<strong>数据决定用哪套规则、给什么参数；代码实现有限套算法；注册表把字符串键映射到实现</strong>。
          策划改表就能换公式、调数值，程序员新增公式只需加一个类并注册。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="combatStrategyCode" title="Scripts/Combat/WeaponFormula.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">同一套代码，两个武器配置打出不同效果：</p>
        <div class="mb-4">
          <Code language="bash" :code="combatOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">分工表——哪些该进配表、哪些该留在代码：</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内容</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">放哪</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原因</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">基础伤害、暴击率、暴击倍率、攻击缩放</td><td class="px-4 py-2 border border-slate-200">配表（Resource / JSON）</td><td class="px-4 py-2 border border-slate-200">频繁调、每个武器不同、无需改代码</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">公式选择键 <code class="bg-slate-100 px-1 rounded text-xs font-mono">FormulaKey</code></td><td class="px-4 py-2 border border-slate-200">配表</td><td class="px-4 py-2 border border-slate-200">同一把武器可以换公式做 A/B 测试</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">减法公式 / 递减收益公式的具体计算</td><td class="px-4 py-2 border border-slate-200">代码（Strategy）</td><td class="px-4 py-2 border border-slate-200">是算法与边界规则，需要单测与调试</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">保底伤害 1、随机数来源、取整规则</td><td class="px-4 py-2 border border-slate-200">代码</td><td class="px-4 py-2 border border-slate-200">影响平衡与确定性，不该由表随意改坏</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">「新增一个公式」</td><td class="px-4 py-2 border border-slate-200">代码 + 注册表</td><td class="px-4 py-2 border border-slate-200">算法是能力，不是参数；加载期检查 key 是否存在</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            很像前端表单校验/主题系统里的<strong>策略注册表</strong>：配置里写 <code class="bg-purple-100 px-1 rounded text-xs font-mono">rule: "phone"</code>，
            代码里 <code class="bg-purple-100 px-1 rounded text-xs font-mono">rules.phone</code> 是校验函数；配置决定用哪个策略和阈值，函数本身还是 TS 代码。
            字符串键一定要在启动时校验存在，别等到用户提交才报错。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            就是 Go 里常见的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map[string]Handler</code> 注册表 + 配置里的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">handler</code> 字段：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">Register("linear", LinearHandler)</code>，启动时检查所有配置引用的 handler 都已注册。
            代码负责算法实现与事务边界，YAML 只负责「选哪个、传什么参数」。
          </p>
        </aside>
      </section>

      <!-- 6. 版本迁移、热重载与导出 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          版本迁移、热重载与导出
        </h2>

        <h3 class="text-md font-semibold text-slate-700 mb-2">配表版本迁移：永远只往前迁移</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          配表一旦发布或进入多人协作，schema 就会变：字段改名、单位从秒变毫秒、枚举增删。对策和数据库迁移一样：
          <strong>每张表带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">version</code> 字段</strong>；
          <strong>迁移函数按版本链式升级</strong>（v1→v2→v3），只增不删旧字段的读取代码，等所有旧表都升级完、留一个版本缓冲后再清理；
          <strong>先迁移、再校验、再构建运行时对象</strong>。旧表样本放进测试夹具，每次改表都跑一遍迁移测试。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>JSON</strong>：缺字段容易迁移（旧字段读进可空属性，迁移函数换算后补新字段）；不要复用同一个字段名表达新含义。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>Resource / .tres</strong>：字段改名后旧文件里的值会<strong>静默丢失</strong>（变成默认值），没有自动迁移钩子；要么保留旧属性名并在加载时迁移，要么写 EditorScript 批量重写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code>。枚举在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 里按<strong>整数</strong>存储——只能<strong>追加</strong>新值，不能重排顺序。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>版本方向检查</strong>：配表版本 &gt; 程序支持版本时直接报错拒绝加载，别试图硬读未来格式。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>校验放在迁移之后</strong>：迁移负责「把旧数据补成新形状」，校验负责「新形状是否合法」，两者分开更清晰。</span> </li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">热重载：只在开发构建里开</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          热重载让策划不重启游戏就能看到改表效果。典型做法：定时检查文件修改时间（或监听文件变化）→ 重新解析并<strong>完整校验</strong> →
          校验通过才原子替换运行时数据库；失败则保留旧数据并打印错误。发布版关闭轮询（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OS.IsDebugBuild()</code>）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="hotReloadCode" title="Scripts/HotReloadSkills.cs" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          热重载 Resource 时要留意缓存：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceLoader.Load</code> 默认走缓存，
          同一个路径多次加载拿到的是同一实例。想要读到磁盘上的新版本，可以传
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResourceLoader.CacheMode.Ignore</code>，但已经持有旧引用的节点不会自动更新——要么让节点每次通过 id 查最新配置，要么在重载后重新初始化。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">导出：别让配表在打包后消失</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>JSON / CSV 等非资源文件</strong>默认<strong>不会</strong>进 PCK。在导出预设 → Resources → <strong>Filters to export non-resource files/folders</strong> 里填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">*.json, *.csv</code>（或只写目录过滤），否则编辑器里好好的，导出后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FileAccess.FileExists</code> 返回 false。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>.tres / .res</strong>属于资源，默认随项目导出；但如果通过代码按路径加载、没有任何场景引用它，要确认导出模式是「导出所有资源」或加入依赖。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>运行时只读 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">res://</code></strong>：导出后它位于只读 PCK 内，写文件一律用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">user://</code>（存档、设置、Mod、热更缓存）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>启动自检</strong>：加载所有核心配表失败就显式报错并退出/回退内置默认表，别让玩家看到「空技能栏」。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「编辑器里能读，导出后读不到」九成是过滤器和路径问题</strong><br/>
            常见原因：JSON 没加导出过滤器；用了绝对路径而不是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">res://</code> / <code class="bg-amber-100 px-1 rounded text-xs font-mono">user://</code>；
            向 <code class="bg-amber-100 px-1 rounded text-xs font-mono">res://</code> 写入被静默拒绝。每次改导出配置后，<strong>实际跑一遍导出的可执行文件</strong>做冒烟测试。</p>
        </aside>
      </section>

      <!-- 7. 与其他模式的关系 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          与类型对象 / 工厂 / 策略模式的关系
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数据驱动不是孤立技巧，它经常和前面学过的模式组合出现。理解分工能避免「为了模式而模式」：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">模式</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">在数据驱动里的角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">例子</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">类型对象（Type Object）</td><td class="px-4 py-2 border border-slate-200">把「一类事物的共享属性」从实例里抽出来，成为一个对象</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyConfig</code> 就是「史莱姆」这个类型的定义，多个 Enemy 实例共享它</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">工厂（Factory）</td><td class="px-4 py-2 border border-slate-200">按 id 查配置并组装节点/组件，集中处理校验与缓存</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">EnemyFactory.Spawn("slime", pos)</code>：加载配置 → 实例化场景 → 注入配置 → 初始化运行时状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">策略（Strategy）</td><td class="px-4 py-2 border border-slate-200">数据选「哪套算法」，代码提供算法实现</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">FormulaKey</code> → <code class="bg-slate-100 px-1 rounded text-xs font-mono">IDamageFormula</code> 实现</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">享元（Flyweight）</td><td class="px-4 py-2 border border-slate-200">共享 Resource 省内存（同类敌人共用一份配置）</td><td class="px-4 py-2 border border-slate-200">1000 只史莱姆共享同一个 <code class="bg-slate-100 px-1 rounded text-xs font-mono">slime.tres</code>；<strong>只读共享</strong></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">组件（Component）</td><td class="px-4 py-2 border border-slate-200">配置描述「挂哪些能力、参数是多少」，组件实现能力</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">abilities = [Melee, BurnAura, Summon]</code> + 对应组件类</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">原型（Prototype）</td><td class="px-4 py-2 border border-slate-200">以一份配置为模板复制出变体</td><td class="px-4 py-2 border border-slate-200">复制 <code class="bg-slate-100 px-1 rounded text-xs font-mono">slime.tres</code> 成 <code class="bg-slate-100 px-1 rounded text-xs font-mono">elite_slime.tres</code> 改几项</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          类型对象模式的完整讲法在
          <Link :route="'game-dp-decouple-4-sandbox-typeobject'" text="沙盒与类型对象模式" animation="none" size="small" class="p-0! text-sm! font-normal! text-cyan-600! hover:text-cyan-700! bg-transparent! border-none! inline!" />
          ；简单记：<strong>数据负责「是什么样」，工厂负责「怎么造出来」，策略负责「怎么做」</strong>。
          复杂独占逻辑（比如某个 Boss 的三阶段演出）不必硬塞进配表，可以在配置里放一个脚本/场景引用，或者用专门的类实现该行为。
        </p>
      </section>

      <!-- 8. 什么时候不该数据驱动 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          什么时候不该数据驱动
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数据驱动有真实的成本：多一层 schema、多一套校验工具、调试时要在表与代码之间来回跳、重构字段还要写迁移。
          下列情况<strong>留在代码里反而更好</strong>：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>一次性小逻辑</strong>：开场的过场演出、教程里「按住 W 前进」的提示、某个只出现一次的特殊机关——配表带来的抽象收益远小于维护成本。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>强耦合的独特行为</strong>：Boss 每阶段切换演出、多步骤脚本化关卡事件，逻辑之间互相依赖，硬拆成「数据 + 通用解释器」会变成自己写一门 DSL，得不偿失。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>性能极热的内层循环</strong>：每帧遍历上千个实体时不要在循环里查字符串 key / 反复字典查找；应在加载期把配置编译成平坦数组或缓存引用。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>原型期设计还没稳定</strong>：字段天天变，过早建表只是给重构加阻力；先用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new Config { ... }</code> 快速试，玩法定型后再外置。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>只有一两个常量</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">const float Gravity = 980f;</code> 清楚又安全，不需要为它建一张表。经验法则：同一种东西出现 3 次以上、或非程序要改，再抽数据。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>需要编译期保证的规则</strong>：状态机转移合法性、资源生命周期、确定性模拟等，用代码和类型系统表达远比字符串表可靠。</span> </li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：混合而不是二选一</strong><br/>
            常见成熟做法是「<strong>数据描述参数 + 代码描述规则</strong>」：配表给数值、枚举选行为；少量特殊逻辑通过配置里的
            <code class="bg-emerald-100 px-1 rounded text-xs font-mono">behavior</code> / 场景引用交给专门的代码类。不要为了 100% 数据驱动把游戏做成「表格解释器」。</p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与排查清单
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">数据驱动的 bug 大多不是「逻辑写错」，而是「数据没按约定进来」或被运行时改脏。下面五类最高频：</p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">1. 字符串魔法值散落各处</h3>
        <div class="mb-4">
          <Code language="csharp" :code="magicStringBadCode" title="❌ 字符串魔法值 vs ✅ 集中解析" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          配表里的字符串 key 无法靠编译器检查：拼错、大小写不一致、表改了 key 代码没改，都只在运行时暴露。
          对策：所有 key 集中在一处解析成枚举或解析一次成函数引用；加载时校验 key 是否在注册表里；<strong>永远不要在业务分支里直接比较原始字符串</strong>。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">2. 配置字段没有默认值</h3>
        <div class="mb-4">
          <Code language="csharp" :code="noDefaultBadCode" title="❌ 缺默认值 vs ✅ 有默认值 + 校验" />
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 默认 0、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">string</code> 默认 null、对象引用默认 null。
          新建一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 或 JSON 漏写字段时，这些 0/null 会悄悄进入游戏：0 秒冷却变成每帧施法、null 配置导致空引用。
          每个字段都要有<strong>合法默认值</strong>，并在加载时校验，而不是相信「策划会填全」。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：3. 运行时修改共享 Resource</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">var cfg = GD.Load&lt;EnemyConfig&gt;("res://Data/Enemies/slime.tres");</code> 每次拿到的是同一个对象。
            在它上面写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">cfg.MaxHp -= 5</code> 会让<strong>所有史莱姆、甚至下一次进关的史莱姆</strong>一起变脆。
            Inspector 拖拽的配置引用同样共享。要么把运行时状态放实例字段，要么 <code class="bg-amber-100 px-1 rounded text-xs font-mono">cfg.Duplicate(true)</code> 后再改。
            另外注意 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Duplicate(true)</code> 是深拷贝，子资源也会复制，别每帧调用。
          </p>
        </aside>

        <h3 class="text-md font-semibold text-slate-700 mb-2">4. 配置与代码不同步</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>枚举重排</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 里枚举存的是整数，把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Chase=0, Ranged=1</code> 改成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Ranged=0, Chase=1</code>，所有旧资源的敌人行为悄悄对调。新增值只能往末尾加。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>字段改名 / 删除</strong>：旧 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">.tres</code> 里的值找不到对应属性，直接回退到默认值且不报错；改字段名必须配套迁移或批量脚本。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>JSON 与代码各改各的</strong>：JSON 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PropertyNameCaseInsensitive = true</code> 只是容错，不是契约；建议字段名集中成常量或代码生成，并在 CI 里跑 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">LoadFromJson</code> 校验全部真实配表。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>行为 key 未注册</strong>：代码删了某个策略实现但表里还引用它，直到玩家第一次放那个技能才崩。启动校验阶段调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FormulaRegistry.TryGet</code> 把问题提前。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：5. 校验缺失，问题留到运行时才炸</strong><br/>
            典型崩法：表里技能没有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">behavior</code>，战斗时查注册表 <code class="bg-amber-100 px-1 rounded text-xs font-mono">KeyNotFoundException</code>；
            冷却配成 0 导致 <code class="bg-amber-100 px-1 rounded text-xs font-mono">1 / cooldown</code> 除零；血量配成负数让敌人开局就死；
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">GD.Load&lt;EnemyConfig&gt;</code> 路径写错返回 null，下一行访问 <code class="bg-amber-100 px-1 rounded text-xs font-mono">cfg.MaxHp</code> 空引用。
            <strong>所有外部数据在边界处校验一次，失败就明确报错并停用该条目/回退默认表</strong>，比在几十处业务代码里判空便宜得多。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结：把配表当「有契约的数据」来管理
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          数据驱动不是「把 if 里的数字搬到文件里」这么简单，而是一整套小型数据管线：
          <strong>定义 schema → 选载体 → 加载 → 迁移 → 校验 → 只读消费 → 热重载 / 导出</strong>。任何一环缺失，都会在发布后以诡异方式还债。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>载体选择</strong>：编辑器里调参、带资源引用 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource (.tres)</code>；批量记录 / 热更 → JSON；策划批量维护 → CSV 构建期转产物。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>数据选策略，代码写算法</strong>：数值与开关放表里，算法与边界规则留在代码，用注册表把两边用 key 接起来，并在加载期验证 key。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>校验与迁移是必选项</strong>：缺字段、类型错、范围错、重复 ID、跨表引用、版本方向，全部在加载边界拦下；旧格式永远能迁到新格式。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>共享数据只读</strong>：Resource 实例共享，运行时状态复制到实例字段；要改模板先深拷贝。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>克制</strong>：一次性逻辑、独特 Boss 行为、性能内循环、原型期数值——该写代码就写代码。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          数据驱动解决的是「配置与内容」的外置；下一节我们看另一类快照问题——如何把<strong>运行时状态</strong>安全地保存、回滚和迁移，也就是备忘录模式与存档快照。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给配表写<strong>只测数据不测引擎</strong>的校验测试：读取真实 JSON / 真实 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">.tres</code> 路径列表，全部跑一遍 Load + Validate，纳入 CI。配表改动和代码改动一样，必须过构建与校验才能合并。</p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-opt-2-spatial-partition'" text="← 上一节：空间分区模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-opt-4-save-memento'" text="下一节：备忘录与存档快照 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么要数据驱动" },
  { id: "sec-2", name: "四种配置来源" },
  { id: "sec-3", name: "Resource 敌人配置" },
  { id: "sec-4", name: "JSON 技能表校验" },
  { id: "sec-5", name: "数值 + 策略结合" },
  { id: "sec-6", name: "迁移 / 热重载 / 导出" },
  { id: "sec-7", name: "与其他模式的关系" },
  { id: "sec-8", name: "什么时候不该用" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

// CSV 样例
const csvSample = `id,name,kind,target,cooldown_ms,mana_cost,power,behavior
fireball,火球术,Projectile,Enemy,1500,20,35,fireball
slash,斩击,Melee,Enemy,800,0,18,melee_arc
frost_nova,冰霜新星,Projectile,AllEnemies,4000,45,22,aoe_nova`

// 实战一：EnemyConfig
const enemyConfigCode = `using System.Collections.Generic;
using Godot;

public enum EnemyTier { Normal, Elite, Boss }
public enum EnemyBehaviorKind { Chase, Ranged, Patrol }

[GlobalClass]
public partial class EnemyConfig : Resource
{
    [Export] public string Id { get; set; } = "";
    [Export] public string DisplayName { get; set; } = "未命名敌人";
    [Export(PropertyHint.Range, "1,100000,1")] public int MaxHp { get; set; } = 30;
    [Export(PropertyHint.Range, "0,500,0.5")] public float MoveSpeed { get; set; } = 80f;
    [Export(PropertyHint.Range, "0,1000,1")] public int Attack { get; set; } = 5;
    [Export(PropertyHint.Range, "0.1,10,0.1")] public float AttackInterval { get; set; } = 1.2f;
    [Export(PropertyHint.Range, "0,1000,1")] public int Armor { get; set; } = 0;
    [Export] public EnemyTier Tier { get; set; } = EnemyTier.Normal;
    [Export] public EnemyBehaviorKind Behavior { get; set; } = EnemyBehaviorKind.Chase;

    // 加载期 / 导入期统一调用：把问题一次收集全
    public List<string> Validate()
    {
        var errors = new List<string>();
        if (string.IsNullOrWhiteSpace(Id)) errors.Add("Id 不能为空（其他表要靠它引用）");
        if (MaxHp <= 0) errors.Add($"MaxHp 必须大于 0，当前 {MaxHp}");
        if (MoveSpeed < 0) errors.Add($"MoveSpeed 不能为负，当前 {MoveSpeed}");
        if (AttackInterval <= 0) errors.Add($"AttackInterval 必须大于 0，当前 {AttackInterval}");
        if (Armor < 0) errors.Add($"Armor 不能为负，当前 {Armor}");
        return errors;
    }
}`
const enemyTresSample = `[gd_resource type="Resource" script_class="EnemyConfig" load_steps=2 format=3]

[ext_resource type="Script" path="res://Scripts/EnemyConfig.cs" id="1_cfg"]

[resource]
script = ExtResource("1_cfg")
Id = "slime"
DisplayName = "史莱姆"
MaxHp = 30
MoveSpeed = 80.0
Attack = 5
AttackInterval = 1.2
Armor = 0
Tier = 0
Behavior = 0`

const enemyCode = `using Godot;
public partial class Enemy : CharacterBody2D
{
    [Export] public EnemyConfig Config { get; set; } = null!;
    private int _hp;
    private float _attackTimer;

    public override void _Ready()
    {
        if (Config == null)
        {
            GD.PushError($"[Enemy] {Name} 没有配置 EnemyConfig，已禁用");
            SetPhysicsProcess(false);
            return;
        }
        var errors = Config.Validate();
        if (errors.Count > 0)
        {
            GD.PushError($"[Enemy] 配置 {Config.ResourcePath} 不合法: {string.Join("; ", errors)}");
            SetPhysicsProcess(false);
            return;
        }
        // 运行时状态从配置“复制”出来，绝不在 Config 上直接扣血
        _hp = Config.MaxHp;
        _attackTimer = Config.AttackInterval;
        GD.Print($"[Enemy] {Config.DisplayName} 登场 HP={_hp} 速度={Config.MoveSpeed} 行为={Config.Behavior}");
    }

    public override void _PhysicsProcess(double delta)
    {
        if (Config == null || _hp <= 0) return;
        var player = GetTree().GetFirstNodeInGroup("player") as Node2D;
        if (player == null) return;
        float dt = (float)delta;
        float distance = GlobalPosition.DistanceTo(player.GlobalPosition);
        bool needMove = Config.Behavior == EnemyBehaviorKind.Chase
            || (Config.Behavior == EnemyBehaviorKind.Ranged && distance > 220f);
        if (needMove)
            GlobalPosition = GlobalPosition.MoveToward(player.GlobalPosition, Config.MoveSpeed * dt);
        if (Config.Behavior == EnemyBehaviorKind.Ranged && distance <= 320f)
        {
            _attackTimer -= dt;
            if (_attackTimer <= 0f)
            {
                _attackTimer = Config.AttackInterval;
                GD.Print($"[Enemy] {Config.DisplayName} 远程攻击，伤害={Config.Attack}");
            }
        }
        // Patrol 的路径由 PatrolComponent 提供，配置这里只给参数
    }

    public void TakeDamage(int amount)
    {
        if (_hp <= 0 || Config == null) return;
        int finalDamage = Mathf.Max(1, amount - Config.Armor);
        _hp = Mathf.Max(0, _hp - finalDamage);
        GD.Print($"[Enemy] {Config.DisplayName} 受到 {finalDamage} 伤害，剩余 {_hp}/{Config.MaxHp}");
        if (_hp == 0)
            GD.Print($"[Enemy] {Config.DisplayName} 被击败，掉落按 Tier={Config.Tier} 查表");
    }
}`

const enemyRunOutput = `[Enemy] 史莱姆 登场 HP=30 速度=80 行为=Chase
[Enemy] 史莱姆 受到 9 伤害，剩余 21/30
[Enemy] 史莱姆 受到 9 伤害，剩余 12/30`

// 实战二：JSON 技能表
const skillJsonSample = `{
  "version": 2,
  "skills": [
    { "id": "fireball", "name": "火球术", "kind": "Projectile", "target": "Enemy",
      "cooldownMs": 1500, "manaCost": 20, "power": 35, "behavior": "fireball" },
    { "id": "slash", "name": "斩击", "kind": "Melee", "target": "Enemy",
      "cooldownMs": 800, "manaCost": 0, "power": 18, "behavior": "melee_arc" }
  ]
}`

const skillDatabaseCode = `using System.Collections.Generic;

public enum SkillKind { Projectile, Melee, Buff }
public enum SkillTarget { Self, Enemy, AllEnemies }

// 运行时强类型定义：只有校验通过的记录才会被构造
public sealed class SkillDef
{
    public string Id { get; init; } = "";
    public string Name { get; init; } = "";
    public SkillKind Kind { get; init; }
    public SkillTarget Target { get; init; }
    public int CooldownMs { get; init; }
    public int ManaCost { get; init; }
    public int Power { get; init; }
    public string BehaviorKey { get; init; } = "";
}

// JSON 原始 DTO：字段全可空，便于发现“缺字段”与兼容旧版本
public sealed class SkillTableDto
{
    public int Version { get; set; } = 1;
    public List<SkillDto>? Skills { get; set; }
}

public sealed class SkillDto
{
    public string? Id { get; set; }
    public string? Name { get; set; }
    public string? Kind { get; set; }
    public string? Target { get; set; }
    public int? CooldownMs { get; set; }
    public int? ManaCost { get; set; }
    public int? Power { get; set; }
    public string? Behavior { get; set; }
    public float? Cooldown { get; set; } // v1 遗留字段：冷却以秒为单位
}

public sealed class SkillDatabase
{
    public const int CurrentVersion = 2;
    private readonly Dictionary<string, SkillDef> _byId = new();
    public IReadOnlyDictionary<string, SkillDef> All => _byId;
    public int Count => _byId.Count;
    public bool TryGet(string id, out SkillDef? skill) => _byId.TryGetValue(id, out skill);
    public bool Contains(string id) => _byId.ContainsKey(id);
    public void Add(SkillDef def) => _byId[def.Id] = def;
}`

const skillLoaderCode = `using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;
using Godot;

public static class SkillLoader
{
    public static SkillDatabase LoadFromRes(string resPath)
        => LoadFromJson(FileAccess.GetFileAsString(resPath), resPath);
    public static SkillDatabase LoadFromJson(string json, string source = "inline")
    {
        if (string.IsNullOrWhiteSpace(json))
            throw new InvalidDataException($"[{source}] 文件不存在或为空");
        var options = new JsonSerializerOptions
        {
            PropertyNameCaseInsensitive = true,
            ReadCommentHandling = JsonCommentHandling.Skip,
            AllowTrailingCommas = true,
        };
        SkillTableDto? table;
        try { table = JsonSerializer.Deserialize<SkillTableDto>(json, options); }
        catch (JsonException ex) { throw new InvalidDataException($"[{source}] JSON 语法或类型错误: {ex.Message}", ex); }
        if (table == null || table.Skills == null)
            throw new InvalidDataException($"[{source}] 缺少 skills 数组");

        // 1) 版本检查 + 迁移：先升级形状，再严格校验
        if (table.Version > SkillDatabase.CurrentVersion)
            throw new InvalidDataException(
                $"[{source}] 配表版本 {table.Version} 高于程序支持的 {SkillDatabase.CurrentVersion}");
        Migrate(table);

        // 2) 逐条校验，把错误一次列全
        var db = new SkillDatabase();
        var errors = new List<string>();
        for (int i = 0; i < table.Skills.Count; i++)
        {
            var dto = table.Skills[i];
            int errorStart = errors.Count;
            string tag = $"{source} 第 {i + 1} 条(id={dto.Id ?? "?"})";
            if (string.IsNullOrWhiteSpace(dto.Id)) { errors.Add($"{tag}: 缺少 id"); continue; }
            if (db.Contains(dto.Id)) { errors.Add($"{tag}: id 重复"); continue; }
            if (string.IsNullOrWhiteSpace(dto.Name)) errors.Add($"{tag}: 缺少 name");
            if (string.IsNullOrWhiteSpace(dto.Behavior)) errors.Add($"{tag}: 缺少 behavior");
            if (!Enum.TryParse<SkillKind>(dto.Kind, true, out var kind))
                errors.Add($"{tag}: kind 非法值 '{dto.Kind}'");
            if (!Enum.TryParse<SkillTarget>(dto.Target, true, out var target))
                errors.Add($"{tag}: target 非法值 '{dto.Target}'");
            int cooldown = dto.CooldownMs ?? 0;
            int manaCost = dto.ManaCost ?? 0;
            int power = dto.Power ?? 0;
            if (dto.CooldownMs == null) errors.Add($"{tag}: 缺少 cooldownMs");
            if (cooldown < 0 || cooldown > 600_000) errors.Add($"{tag}: cooldownMs 超出 0~600000");
            if (manaCost < 0 || manaCost > 9_999) errors.Add($"{tag}: manaCost 超出 0~9999");
            if (power < 1 || power > 100_000) errors.Add($"{tag}: power 超出 1~100000");
            if (errors.Count > errorStart) continue; // 该条有错，不加入结果
            db.Add(new SkillDef
            {
                Id = dto.Id, Name = dto.Name!, Kind = kind, Target = target,
                CooldownMs = cooldown, ManaCost = manaCost, Power = power,
                BehaviorKey = dto.Behavior!,
            });
        }
        if (errors.Count > 0)
            throw new InvalidDataException($"{source} 校验失败({errors.Count} 处): " + string.Join(" | ", errors));
        if (db.Count == 0) throw new InvalidDataException($"[{source}] 技能表为空");
        GD.Print($"[SkillDB] 加载成功: {db.Count} 个技能, 表版本={SkillDatabase.CurrentVersion}");
        return db;
    }

    private static void Migrate(SkillTableDto table)
    {
        if (table.Version >= 2 || table.Skills == null) return;
        foreach (var dto in table.Skills)
            if (dto.CooldownMs == null && dto.Cooldown.HasValue)
                dto.CooldownMs = (int)MathF.Round(dto.Cooldown.Value * 1000f);
        table.Version = 2;
    }
}`

const skillDemoCode = `using System;
using System.IO;
using Godot;

public partial class SkillDemo : Node
{
    public override void _Ready()
    {
        try
        {
            var db = SkillLoader.LoadFromRes("res://Data/skills.json");
            if (db.TryGet("fireball", out SkillDef? skill) && skill != null)
                GD.Print($"[SkillDemo] {skill.Name}: 冷却 {skill.CooldownMs}ms, 消耗 {skill.ManaCost}, 威力 {skill.Power}");
        }
        catch (Exception ex) when (ex is InvalidDataException or InvalidOperationException)
        {
            GD.PushError($"[SkillDemo] 技能表加载失败: {ex.Message}"); // 可回退内置默认表
        }
    }
}`

const skillRunOutput = `[SkillDB] 加载成功: 2 个技能, 表版本=2
[SkillDemo] 火球术: 冷却 1500ms, 消耗 20, 威力 35, 行为 fireball`

const skillErrorOutput = `System.IO.InvalidDataException: skills.json 校验失败(2 处):
  skills.json 第 2 条(id=slash): power 超出 1~100000
  | skills.json 第 3 条(id=?): 缺少 id`

// 实战三：数据 + 策略
const combatStrategyCode = `using System;
using System.Collections.Generic;
using Godot;
// ---------- 1. 数据：数值与公式选择全部可在 Inspector / .tres 调整 ----------
[GlobalClass]
public partial class WeaponConfig : Resource
{
    [Export] public string Id { get; set; } = "";
    [Export(PropertyHint.Range, "1,100000,1")] public int BaseDamage { get; set; } = 10;
    [Export(PropertyHint.Range, "0,1,0.01")] public float CritChance { get; set; } = 0.15f;
    [Export(PropertyHint.Range, "1,5,0.05")] public float CritMultiplier { get; set; } = 1.5f;
    [Export] public string FormulaKey { get; set; } = "linear";
    [Export(PropertyHint.Range, "0.1,3,0.05")] public float AttackScaling { get; set; } = 1.0f;
}
public struct CombatStats
{
    public int Attack { get; init; }
    public int Defense { get; init; }
}
// ---------- 2. 代码：策略只负责“怎么算” ----------
public interface IDamageFormula
{
    string Key { get; }
    float Compute(WeaponConfig weapon, CombatStats attacker, CombatStats defender, bool isCrit);
}
public sealed class LinearFormula : IDamageFormula
{
    public string Key => "linear";
    public float Compute(WeaponConfig weapon, CombatStats attacker, CombatStats defender, bool isCrit)
    {
        float raw = Mathf.Max(1f, weapon.BaseDamage + attacker.Attack * weapon.AttackScaling - defender.Defense);
        return isCrit ? raw * weapon.CritMultiplier : raw;
    }
}
public sealed class DiminishingFormula : IDamageFormula
{
    public string Key => "diminishing";
    public float Compute(WeaponConfig weapon, CombatStats attacker, CombatStats defender, bool isCrit)
    {
        float attack = attacker.Attack * weapon.AttackScaling;
        float mitigated = attack * (100f / (100f + Mathf.Max(0, defender.Defense)));
        float raw = Mathf.Max(1f, weapon.BaseDamage + mitigated);
        return isCrit ? raw * weapon.CritMultiplier : raw;
    }
}
// ---------- 3. 注册表：数据 key -> 代码实现 ----------
public static class FormulaRegistry
{
    private static readonly Dictionary<string, IDamageFormula> Map = new();
    static FormulaRegistry()
    {
        Register(new LinearFormula());
        Register(new DiminishingFormula());
    }
    public static void Register(IDamageFormula formula) => Map[formula.Key] = formula;
    public static bool TryGet(string key, out IDamageFormula? formula) => Map.TryGetValue(key, out formula);
    public static IEnumerable<string> Keys => Map.Keys;
}
public static class CombatCalculator
{
    public static int ComputeDamage(WeaponConfig weapon, CombatStats attacker, CombatStats defender, float critRoll)
    {
        if (!FormulaRegistry.TryGet(weapon.FormulaKey, out IDamageFormula? formula) || formula == null)
            throw new KeyNotFoundException(
                $"武器 {weapon.Id} 引用了未知公式 '{weapon.FormulaKey}'，可用: {string.Join(", ", FormulaRegistry.Keys)}");
        bool isCrit = critRoll < weapon.CritChance;
        return Mathf.RoundToInt(formula.Compute(weapon, attacker, defender, isCrit));
    }
}
// ---------- 4. 使用：换配表就换手感，代码不动 ----------
public partial class CombatDemo : Node
{
    public override void _Ready()
    {
        var sword = new WeaponConfig { Id = "iron-sword", BaseDamage = 12, CritChance = 0.2f, CritMultiplier = 1.8f, FormulaKey = "linear" };
        var dagger = new WeaponConfig { Id = "shadow-dagger", BaseDamage = 6, CritChance = 0.35f, CritMultiplier = 2.2f, FormulaKey = "diminishing", AttackScaling = 0.6f };
        var hero = new CombatStats { Attack = 40, Defense = 10 };
        var slime = new CombatStats { Defense = 8 };
        var golem = new CombatStats { Defense = 120 };
        GD.Print($"[Combat] 铁剑打史莱姆 = {CombatCalculator.ComputeDamage(sword, hero, slime, 0.9f)}");
        GD.Print($"[Combat] 铁剑打魔像   = {CombatCalculator.ComputeDamage(sword, hero, golem, 0.9f)}");
        GD.Print($"[Combat] 匕首打史莱姆 = {CombatCalculator.ComputeDamage(dagger, hero, slime, 0.1f)}");
        GD.Print($"[Combat] 匕首打魔像   = {CombatCalculator.ComputeDamage(dagger, hero, golem, 0.9f)}");
    }
}`

const combatOutput = `[Combat] 铁剑打史莱姆 = 44
[Combat] 铁剑打魔像   = 1
[Combat] 匕首打史莱姆 = 62
[Combat] 匕首打魔像   = 17`

// 热重载
const hotReloadCode = `using System;
using Godot;
public partial class HotReloadSkills : Node
{
    [Export] public string TablePath { get; set; } = "res://Data/skills.json";
    public SkillDatabase Current { get; private set; } = null!;
    private ulong _lastModified;
    private double _timer;
    public override void _Ready()
    {
        _lastModified = FileAccess.GetModifiedTime(TablePath);
        Current = SkillLoader.LoadFromRes(TablePath);
    }
    public override void _Process(double delta)
    {
        if (!OS.IsDebugBuild()) return; // 发布版关闭轮询
        _timer += delta;
        if (_timer < 1.0) return;
        _timer = 0;
        if (FileAccess.GetModifiedTime(TablePath) != _lastModified) TryReload();
    }

    private void TryReload()
    {
        try
        {
            Current = SkillLoader.LoadFromRes(TablePath); // 校验通过才替换，失败保留旧表
            _lastModified = FileAccess.GetModifiedTime(TablePath);
            GD.Print($"[HotReload] 技能表已更新，共 {Current.Count} 条");
        }
        catch (Exception ex)
        {
            GD.PushError($"[HotReload] 新配表无效，继续使用旧版本: {ex.Message}");
        }
    }
}`

// 常见错误
const magicStringBadCode = `// ❌ 字符串比较散落业务代码：拼错、改名都只有运行时才发现
public void OnSkillCast(SkillDef skill)
{
    if (skill.BehaviorKey == "fireball") SpawnProjectile(skill);
    else if (skill.BehaviorKey == "melee_arc") SwingArc(skill);
    else GD.PushWarning("unknown skill");
}

// ✅ 加载时一次性校验，运行时查注册表
public sealed class SkillBehaviorRegistry
{
    private readonly Dictionary<string, Action<SkillDef>> _handlers = new();
    public void Register(string key, Action<SkillDef> handler) => _handlers[key] = handler;

    public void ValidateSkills(SkillDatabase db)
    {
        var missing = new List<string>();
        foreach (var skill in db.All.Values)
            if (!_handlers.ContainsKey(skill.BehaviorKey))
                missing.Add($"{skill.Id} -> {skill.BehaviorKey}");
        if (missing.Count > 0)
            throw new InvalidDataException("技能引用了未注册的行为: " + string.Join(", ", missing));
    }

    public void Execute(SkillDef skill)
    {
        if (!_handlers.TryGetValue(skill.BehaviorKey, out var handler))
            throw new KeyNotFoundException($"行为未注册: {skill.BehaviorKey}");
        handler(skill);
    }
}`

const noDefaultBadCode = `// ❌ 没有默认值，也没有校验：漏填 = 0 / null 悄悄进游戏
[GlobalClass]
public partial class EnemyConfigBad : Resource
{
    [Export] public int MaxHp { get; set; }            // 漏填就是 0 血
    [Export] public float AttackInterval { get; set; } // 漏填就是 0 秒冷却
    [Export] public string DisplayName { get; set; } = null!;
}

// ✅ 合法默认值 + 显式校验：漏填也能跑，非法值在加载期拦下
[GlobalClass]
public partial class EnemyConfigGood : Resource
{
    [Export(PropertyHint.Range, "1,100000,1")] public int MaxHp { get; set; } = 30;
    [Export(PropertyHint.Range, "0.1,10,0.1")] public float AttackInterval { get; set; } = 1.2f;
    [Export] public string DisplayName { get; set; } = "未命名敌人";

    public List<string> Validate()
    {
        var errors = new List<string>();
        if (MaxHp <= 0) errors.Add("MaxHp <= 0");
        if (AttackInterval <= 0) errors.Add("AttackInterval <= 0");
        if (string.IsNullOrWhiteSpace(DisplayName)) errors.Add("DisplayName 为空");
        return errors;
    }
}`

</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">确定性随机：坐标哈希、种子分区与可复现世界</h1>
          <p class="text-sm text-slate-500 mt-1">不靠随机状态而靠纯函数：用 Hash(x, y, seed) 生成可复现、与原位加载顺序无关的世界</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 5/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要确定性随机 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要确定性随机：同一个种子，同一个世界
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          前几节的随机算法默认「先拿一个全局 RNG，然后一路抽下去」。单机一次性玩法没问题，但只要出现下面任何一种需求，这种「按调用顺序消耗随机状态」的方式就会立刻翻车：
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>多人联机 / 帧同步</strong>：所有客户端必须算出完全一致的暴击、掉落、刷怪结果，不能各抽各的。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>回放（Replay）与录像</strong>：录下种子和输入，就能完整重演整局；如果结果依赖「中途读档顺序」，回放就对不上。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>程序化开放世界</strong>：《Minecraft》式无限地图：玩家走到哪里才生成哪里，而且<strong>离开再回来必须还是同一片地形</strong>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每日挑战 / 共享种子</strong>：全服玩家今天玩同一张随机地图；种子码发给朋友，对方得到同样的世界。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>自动化测试与关卡审查</strong>：固定种子 12345 生成的关卡可以反复跑、定位 bug、做回归测试。</span> </li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="determinismDiagram" title="🧭 两种随机消费方式" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          核心思想只有一句话：<strong>把「生成某个位置 / 某个实体的随机结果」写成一个纯函数</strong>——
          输入是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(seed, 坐标 / ID / 域标签)</code>，输出永远是同一个值。
          不保存 RNG 的「上一次状态」，也就不存在「谁先抽谁后抽」的问题。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">确定性随机的三条规则</h3>
        <ol class="space-y-2 mb-4">
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span> <span class="text-slate-600"><strong>输入必须完整</strong>：同样的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(worldSeed, chunkX, chunkY, systemTag)</code> 必然得到同一串随机数，不依赖任何外部可变状态。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span> <span class="text-slate-600"><strong>流必须隔离</strong>：地图生成、掉落判定、装饰物摆放各自独立种子；加一个新系统、改一个调用频率，不能改变别的系统结果。</span> </li>
          <li class="flex gap-3"> <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span> <span class="text-slate-600"><strong>运行期改动另存</strong>：基础世界由纯函数生成，玩家挖过/建过的方块作为「差异（delta）」持久化，加载时基础 + 差异叠加。</span> </li>
        </ol>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            确定性随机就是前端的<strong>纯函数 / 纯 computed</strong>：UI 里绝不在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">render()</code> 中调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code>，
            而是拿 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(props, index)</code> 算出稳定结果——刷新页面不应让列表项颜色乱跳。
            全局 RNG 像 Vuex/Pinia 里被各处偷偷写的全局计数器：组件挂载顺序一变，后面所有组件的值都变。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand</code> 全局源 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Intn</code> 和游戏里的全局 RNG 一样危险：<strong>并发调用顺序不确定</strong>。
            后端通常为每个请求新建 <code class="bg-teal-100 px-1 rounded text-xs font-mono">r := rand.New(rand.NewSource(seed))</code>，或者干脆用确定性哈希（如 <code class="bg-teal-100 px-1 rounded text-xs font-mono">hash/fnv</code>）做分片路由。
            Go 的 map 遍历顺序被故意随机化，也是为了逼你别依赖顺序——游戏里的「加载顺序」是同一个坑。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            坐标哈希像<strong>一张巨大的格子地图</strong>：每个格子的内容直接印在格子上，由「行号、列号、种子」唯一决定。
            不管你是从东边走过来还是从西边走过来、先看哪一格，每一格的内容都不会变。
            全局 RNG 则像<strong>一叠预先写好的纸条</strong>：抽一张少一张，换个人先抽，后面所有人拿到的纸条全都变了。
          </p>
        </aside>
      </section>

      <!-- 2. 全局 RNG 的陷阱 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          全局 RNG 的陷阱：加载顺序决定世界长什么样
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          假设世界生成器共享一个全局 RNG：生成每个区块都从它抽随机数。看起来没问题，直到玩家的<strong>探索路径</strong>发生变化：
        </p>

        <div class="mb-4">
          <Code language="text" :code="globalRngTrapDiagram" title="🧭 同一张地图，只因加载顺序不同，结果完全不同" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>路径 A</strong>（玩家先向北再向东）与<strong>路径 B</strong>（先向东再向北）最终到达同一个区块 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(1, -1)</code>，
          但因为全局 RNG 已经被之前加载的区块消耗了不同数量的随机数，(1,-1) 里的树和矿石位置完全不同。
          更糟的是：换一台加载更快的机器、改一下协程顺序、加一个新系统多抽一次随机数，老存档再打开就「地形变了」。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">四个典型翻车场景</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>区块加载顺序变化</strong>：异步加载 / 玩家传送 / 视野范围不同 → 同一个世界在不同设备上生成出不同内容。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>系统之间互相污染</strong>：地图生成抽了 3 次、掉落系统抽了 1 次；后来给掉落系统加了 1 次「幸运值」判定，地图地形跟着全变了。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>读档 / 卸载重开</strong>：离开区块再回来必须重新生成，但 RNG 状态早就不在了；除非存下每个区块的完整快照（可能很大），否则复现不了。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>多人不同步</strong>：客户端 A 先加载地图再加载 UI 动效（抽了随机数），客户端 B 顺序相反 → 同一场战斗的暴击结果分叉，直接 desync。</span> </li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「同一帧在主线程跑」不等于确定</strong><br/>
            很多开发者觉得单线程顺序固定就没问题，但<strong>逻辑随机必须和表现随机彻底分开</strong>：
            粒子特效、UI 抖动、音效变调可以随便用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Random.Shared</code> / 全局 RNG；
            伤害浮动、掉落、地图生成必须用独立子流或哈希。混用的话，调一个特效参数就可能把玩法结果改掉。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「表现随机」和「玩法随机」分成两个概念：<br/>
            · <strong>玩法 RNG</strong>：每个系统 / 每个区块 / 每个实体独立持有，种子由世界种子派生，结果可复现；<br/>
            · <strong>表现 RNG</strong>：可以共享一个不要求复现的 RNG，只影响视觉和听觉。<br/>
            在代码中把它们放进不同命名空间 / 类里，避免顺手混用。
          </p>
        </aside>
      </section>

      <!-- 3. 坐标哈希 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          坐标哈希：Hash(x, y, seed) 的整数混合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最直接的想法是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x * 73856093 ^ y * 19349663 ^ seed</code> 这种「乘一个大质数再异或」。它确实比相邻坐标相关好一些，但在 2D 网格上仍然容易出现<strong>低比特相关性</strong>（相邻格子的哈希值低位有规律、成片出现同一种装饰）。工程上需要的是<strong>雪崩效应（avalanche）</strong>：输入改变 1 个比特，输出约一半比特翻转，且分布统计均匀。
        </p>
        <p class="text-slate-600 mb-3 leading-relaxed">
          推荐直接借鉴 <strong>splitmix64 / xxHash 的整数混合思想</strong>：先把所有输入压进一个 64 位整数，再用几轮「异或右移 + 乘奇数常量」打散。下面是一个完整、无依赖、跨平台的实现：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="deterministicHashCode" title="DeterministicHash.cs（含可复用 RNG 流）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="text" :code="deterministicHashOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-3 leading-relaxed">
          观察输出里的低 8 位：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(0,0)</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0x3F</code>，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(1,0)</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0x3B</code>，
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(0,1)</code> 是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0x65</code>，相邻坐标之间看不出线性关系。
          如果直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x * 31 + y</code>，相邻坐标的哈希值只差 1，取模后大量落到相邻索引上，地图上会出现明显的条纹。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">实现要点逐条解释</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(ulong)(uint)x</code></strong>：把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">int</code> 转成 64 位时，如果直接转负数会被符号扩展成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0xFFFFFFFF...</code>；先转 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uint</code> 再转 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ulong</code> 得到稳定的无符号位模式，负坐标也能正常哈希。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>全部包进 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">unchecked</code></strong>：乘法溢出在 C# 默认 unchecked，但只要项目或文件开了 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">checked</code> 就会抛 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OverflowException</code>；哈希本来就要截断，显式标注更稳。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每一步都 Mix</strong>：把一个坐标乘常量后直接异或、不混合，高位变化传不到低位；先混合再拼下一个输入，才能避免「x 变了但低位像没变」。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>常量用 64 位奇数</strong>：乘法模 2^64 时，奇数乘数是可逆的（信息不丢失），这是 splitmix64 / MurmurHash 系列常量的选择依据。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>哈希当种子，再用标准流取数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicHash</code> 只负责「输入 → 一个 64 位种子」；要连续取多个随机值，把哈希结果交给 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicRng</code>（splitmix64 流）。</span> </li>
        </ul>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这种「整数混合」很像前端用到的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">hashCode</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">murmurhash</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">cyrb53</code>：把坐标和种子当作字符串输入哈希函数。
            但千万别用 shader 里那种 <code class="bg-purple-100 px-1 rounded text-xs font-mono">fract(sin(x * 12.9898 + y * 78.233) * 43758.5453)</code> 来生成玩法数据：
            不同 GPU / 平台对 <code class="bg-purple-100 px-1 rounded text-xs font-mono">sin</code> 精度实现不同，画面噪点可以，玩法数据会不同步。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            和 Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">hash/fnv</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">hash/maphash</code> 思路一致：
            把结构化输入压成固定长度的整数摘要。区别是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">maphash</code> 每个进程随机种子（防哈希碰撞攻击，<strong>不能</strong>用于跨进程复现），
            而游戏世界哈希必须写死算法和常量，保证所有平台、所有运行得到同一结果。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">GetHashCode()</code>，也不要哈希浮点数</strong><br/>
            · <code class="bg-amber-100 px-1 rounded text-xs font-mono">string.GetHashCode()</code> 在 .NET Core / .NET 5+ 默认<strong>每个进程随机化</strong>：这次运行算出 12345，下次运行可能变成 67890，联机和回放全崩。<br/>
            · <code class="bg-amber-100 px-1 rounded text-xs font-mono">float</code>/<code class="bg-amber-100 px-1 rounded text-xs font-mono">double</code> 的位模式受精度和运算顺序影响：<code class="bg-amber-100 px-1 rounded text-xs font-mono">0.1f + 0.2f</code> 在不同平台可能差 1 ULP，哈希结果天差地别。坐标先量化成整数格子再哈希。
          </p>
        </aside>
      </section>

      <!-- 4. 区块种子与负坐标 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          区块独立种子：Hash(worldSeed, chunkX, chunkY) 与加载顺序无关
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          开放世界通常把地图切成固定大小的 <strong>区块（chunk）</strong>（如 16×16 或 32×32 格）。每个区块的随机种子<strong>只由世界种子和区块坐标决定</strong>：
        </p>

        <div class="mb-4">
          <Code language="text" :code="chunkSeedDiagram" title="🧭 世界坐标 → 区块坐标 + 局部坐标" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          区块内部要生成多少棵树、矿石在哪一格、宝箱在哪，全部用这个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chunkSeed</code> 新建一个局部 RNG 流来生成。
          这样：
          <strong>先加载 (0,0) 再加载 (1,0)</strong> 与<strong>先加载 (1,0) 再加载 (0,0)</strong>，两个区块各自得到的种子完全相同；
          卸载后回来重新生成，结果也完全一致，不需要把整块地形完整存盘。
        </p>

        <h3 class="text-md font-semibold text-slate-700 mb-2">负坐标：除法和取模的地狱</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          世界不会只在第一象限。C# 的整数除法向零截断，对负数会给出<strong>错误方向的区块编号</strong>：
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-1 / 16 == 0</code>，于是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-1</code> 被分进了区块 0，
          而区块 0 的范围其实是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">0..15</code>。同时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">-1 % 16 == -1</code>，局部坐标也成了负数，
          接着用这个局部坐标当数组索引就会越界。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">世界坐标 x</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ <code>x / 16</code>（截断）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">❌ <code>x % 16</code></th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 向下取整区块号</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">✅ 局部坐标 <code>x - chunk * 16</code></th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">0</td> <td class="px-4 py-2 border border-slate-200">0</td> <td class="px-4 py-2 border border-slate-200">0</td> <td class="px-4 py-2 border border-slate-200 font-mono">0</td> <td class="px-4 py-2 border border-slate-200 font-mono">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">15</td> <td class="px-4 py-2 border border-slate-200">0</td> <td class="px-4 py-2 border border-slate-200">15</td> <td class="px-4 py-2 border border-slate-200 font-mono">0</td> <td class="px-4 py-2 border border-slate-200 font-mono">15</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">-1</td> <td class="px-4 py-2 border border-slate-200 text-rose-600">0（错！）</td> <td class="px-4 py-2 border border-slate-200 text-rose-600">-1</td> <td class="px-4 py-2 border border-slate-200 font-mono">-1</td> <td class="px-4 py-2 border border-slate-200 font-mono">15</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">-16</td> <td class="px-4 py-2 border border-slate-200 text-rose-600">-1（凑巧对）</td> <td class="px-4 py-2 border border-slate-200">0</td> <td class="px-4 py-2 border border-slate-200 font-mono">-1</td> <td class="px-4 py-2 border border-slate-200 font-mono">0</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">-17</td> <td class="px-4 py-2 border border-slate-200 text-rose-600">-1（错！）</td> <td class="px-4 py-2 border border-slate-200 text-rose-600">-1</td> <td class="px-4 py-2 border border-slate-200 font-mono">-2</td> <td class="px-4 py-2 border border-slate-200 font-mono">15</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="csharp" :code="floorDivCode" title="FloorDiv.cs（✅ 负数也正确的区块换算）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">输出：</p>
        <div class="mb-4">
          <Code language="text" :code="floorDivOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>向下取整的通用写法</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FloorDiv(a, b)</code> 当 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a</code> 为负且不能整除时再减 1；局部坐标统一用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a - FloorDiv(a, b) * b</code> 得到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[0, b)</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>区块大小是 2 的幂时可用算术右移</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chunk = x &gt;&gt; 4</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">local = x &amp; 15</code>（16 = 2⁴）。C# 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">&gt;&gt;</code> 对有符号 int 是算术右移，天然向下取整，负坐标也对。但别对浮点数直接位运算，先量化到整数格。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>区块种子要包含世界种子和系统域</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash2D(chunkX, chunkY, Derive(worldSeed, "decor"))</code>，不能只用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash2D(chunkX, chunkY, worldSeed)</code> 给所有系统复用，否则地图和装饰在同一区块共享种子。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>局部 RNG 不要跨区块复用</strong>：每个区块生成完就丢掉它的临时 RNG；之后要再生成某个子功能（例如该区块的矿脉数量），重新用同一 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chunkSeed</code> 新建流，或者使用不同域标签，不要接着上次的流继续抽。</span> </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            区块像<strong>书的分页</strong>：页码从 0 开始，第 0 页是第 1 页……那么第 0 页之前的「第 -1 页」应该存在才对（对应世界坐标 -1）。
            如果你用 C# 的截断除法，会把「第 -1 页」错当成「第 0 页」，导致两页内容混在一起。正确的向下取整保证每一格只属于一个区块，且区块编号连续。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>世界坐标可以是负的，但<strong>局部坐标永远在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[0, ChunkSize)</code></strong>。
            写一个 <code class="bg-blue-100 px-1 rounded text-xs font-mono">WorldToChunk(int x, int y)</code> 和 <code class="bg-blue-100 px-1 rounded text-xs font-mono">WorldToLocal(int x)</code> 工具方法，所有地形代码统一走它，
            比到处手写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">x / 16</code> 安全得多。单元测试一定加上 <code class="bg-blue-100 px-1 rounded text-xs font-mono">-1, -16, -17</code> 这几个边界值。
          </p>
        </aside>
      </section>

      <!-- 5. 子系统独立子流 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          子系统独立子流：地图 / 掉落 / 装饰互不干扰
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          坐标哈希解决了「加载顺序」，但还有一个隐性问题：如果所有系统共用同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">chunkSeed</code>，那么给装饰生成器加一棵树，后面掉落的 RNG 序列就全变了。做法是<strong>为每个子系统派生独立种子</strong>（domain separation）：
        </p>

        <div class="mb-4">
          <Code language="text" :code="seedTreeDiagram" title="🧭 种子分区：世界种子 → 子系统域 → 区块 / 实体" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>域标签（system tag）用稳定字符串</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"map"</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"decor"</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"loot"</code>，通过稳定哈希（如 FNV-1a）混入种子。千万别用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"map".GetHashCode()</code>，原因前面说过。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>层级派生</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">worldSeed → Hash(seed, "loot") → Hash(seed, chunkX, chunkY) → Hash(seed, enemyId)</code>。上层改动不影响不相关分支；同一敌人 ID 每次刷新掉落一致。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>实体级独立流</strong>：每个敌人的暴击 / 掉落用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash(seed, enemyId)</code>，这样敌人 A 死亡顺序变化不影响敌人 B 的掉落；如果需要「每次攻击都不同」则把攻击序号也拼进输入。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>可复现的消耗次数</strong>：同一子流里「先算暴击再算掉落」和「先算掉落再算暴击」会得到不同结果。要么给两者再分域（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"crit"</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">"drop"</code>），要么严格固定调用顺序并写进协议。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>什么时候用「流」而不是「哈希」？</strong>需要连续生成一长串值（例如一个区块里 50 棵树的坐标）时，先 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash2D(chunkX, chunkY, sysSeed)</code> 得到区块种子，
          再新建 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicRng</code> 流依次取数，比每一棵树都做一次哈希更清晰、也更快；
          而「查找某个坐标是不是树」「某个实体掉什么」这种<strong>单点查询</strong>，直接用坐标哈希最方便。
        </p>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这种域分隔很像微服务里的 <strong>namespace / key prefix</strong>：Redis 用 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map:</code>、<code class="bg-teal-100 px-1 rounded text-xs font-mono">loot:</code> 前缀隔离命名空间；
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context.WithValue</code> 也是把不同用途的数据分开传递，避免串台。
            密码学里 KDF 的「盐」也是同一个思路：主密钥不变，不同用途派生不同子密钥，一个子密钥泄露不牵连其他系统。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            就像前端按模块拆 Pinia store：用户 store 和购物车 store 各自维护状态，新增一个促销模块不应该改变用户信息的加载。
            全局 RNG 相当于所有模块共用一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> + 全局计数器；一旦某个模块多调一次，其他模块的「可复现快照」全乱。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：区分「每次都不同」和「可复现」</strong><br/>
            并不是所有掉落都要可复现。例如「开宝箱瞬间的暴击特效变体」可以随每次游玩变化，而奖励内容必须由种子确定。
            如果希望「同一个宝箱不同玩家开出不同东西，但每个玩家自己重登后结果不变」，种子要包含<strong>玩家存档 ID + 宝箱唯一 ID</strong>，
            而不是服务器的全局随机流——否则服务器重启 / 切换分线就可能刷新结果。
          </p>
        </aside>
      </section>

      <!-- 6. 运行期改动与持久化 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          运行期改动与持久化：基础世界 + 差异覆盖
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          确定性生成的世界是「只读基准」。玩家挖掉方块、种树、放箱子之后，不能直接修改基础生成函数（改了就会破坏「换个人也一样」的前提），也不能把整张地图全量存盘（无穷世界存不下）。标准方案是<strong>基础世界（base）+ 差异层（delta）</strong>：
        </p>

        <div class="mb-4">
          <Code language="text" :code="deltaOverlayDiagram" title="🧭 加载一个区块时：确定性 base 与持久化 delta 叠加" :hiddenToolbar="true" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>基础层必须纯函数</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetBaseBlock(worldSeed, x, y, genVersion)</code> 只依赖整数输入，生成任何坐标都不依赖之前生成过什么。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>只存玩家改过的格子</strong>：记录 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(localX, localY, blockId)</code>；同一格多次修改只保留最终值，避免档案无限膨胀。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>生成器版本号 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">genVersion</code></strong>：更新地形算法后旧存档的「未修改区域」会和以前不同。把版本号写进存档，要么禁止旧档、要么保留旧版本生成器兼容，要么做区域迁移。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>动态实体不放进 base</strong>：怪物、掉落物、NPC 等运行期生成的东西有生命周期，应该单独存实体列表或由「谁在什么时候生成」的事件流恢复；把它们混进区块差异会很难做刷新/销毁。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>delta 也要能跨版本校验</strong>：存档里带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">worldSeed</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">genVersion</code> 和区块坐标；种子不一致时拒绝加载，别默默叠到别的世界上。</span> </li>
        </ul>

        <p class="text-slate-600 mb-3 leading-relaxed">
          下面是 Godot C# 的差异存储实现，演示「玩家改一格 → 写入 JSON 存档 → 重新加载区块时叠加上去」：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="worldDeltaStoreCode" title="WorldDeltaStore.cs（基础世界 + 差异持久化）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="worldDeltaStoreOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          加载区块时的完整顺序应该是：<strong>先用确定性种子算出基础方块 → 再查该区块的 delta → 有记录覆盖，无记录用 base</strong>。
          注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetBlockId</code> 这类查询只做「读」，不要在查询里偷偷生成/修改 delta；
          写入统一走 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ApplyBlockChange</code>，便于做撤销、脏标记和网络同步。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「生成」和「修改」做成两个明确的层次：
            <br/>· <strong>Generator</strong>（纯函数，无状态）负责「世界原本长什么样」；
            <br/>· <strong>DeltaStore</strong>（有状态，可持久化）负责「玩家改变了什么」。
            <br/>这样单测 Generator 很简单（同参数断言相同输出），存档变更也只影响 DeltaStore，两者职责不纠缠。
          </p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别用「生成时改全局数组」来实现世界状态</strong><br/>
            如果在生成函数里顺手把树木记进某个全局 <code class="bg-amber-100 px-1 rounded text-xs font-mono">entities</code> 列表，加载顺序一变，
            列表顺序就变；如果再把这个列表存盘，下次读取时又叠加一遍，会出现「读档后树翻倍」。区块资源应该由 <code class="bg-amber-100 px-1 rounded text-xs font-mono">(seed, chunk)</code> 随时按需重建，
            持久化只保存增量。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong><code class="bg-blue-100 px-1 rounded text-xs font-mono">System.Text.Json</code> 在 Godot 编辑器里可直接用，
            但如果要导出到需要裁剪（trimming）或 AOT 的平台，反射式序列化可能失效，届时改用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">[JsonSerializable]</code> 源生成或 Godot 的
            <code class="bg-blue-100 px-1 rounded text-xs font-mono">ConfigFile</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">FileAccess.StoreVar</code>。存档路径用 <code class="bg-blue-100 px-1 rounded text-xs font-mono">user://</code>，不要写项目只读目录。
          </p>
        </aside>
      </section>

      <!-- 7. Godot C# 实战：Chunk 装饰生成器 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          Godot C# 实战：Chunk 确定性装饰生成器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把前面的工具组装成一个真正的区块生成节点：每个区块用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Coord(chunkX, chunkY, WorldSeed, "decor")</code> 派生独立种子，再建局部 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicRng</code> 流依次生成装饰的局部坐标、种类、缩放。下面代码依赖第 3 节的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicHash</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicRng</code>。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="chunkDecoratorCode" title="ChunkDecorator.cs（同一世界种子 → 同一批装饰）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（Seed = 12345）：</p>
        <div class="mb-4">
          <Code language="bash" :code="chunkDecoratorOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          试试把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GenerateChunk(-1, 0)</code> 挪到最前面，输出内容与顺序会换，但每个区块里的每一行都<strong>逐字不变</strong>——
          这就是区块独立种子带来的加载顺序无关性。如果想在场景里真的摆节点，把注释处替换为
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DecorScenes[index].Instantiate&lt;Node2D&gt;()</code>，设置 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Position</code> 后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild</code> 即可。
        </p>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>坐标换算</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">worldX = chunkX * ChunkSize + localX</code>；负区块 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(-1, 0)</code> 的局部 x=5 对应世界 x=-11，验证了第 4 节的区间划分。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>每个区块只建一次流</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">rng</code> 是局部变量，区块生成完即丢弃；不会影响其他区块，也不需要保存到磁盘。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>数量由配方决定</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DecorPerChunk</code> 是固定数量；如果想让数量也随机，用区块种子先抽数量，再抽位置——仍在同一个流里即可。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>冲突与避让</strong>：同一格可能被地形水/岩浆占住，可在生成时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetBaseBlock(worldX, worldY)</code> 检查；由于基础地形也是确定性的，检查结果同样可复现。</span> </li>
        </ul>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            区块生成器像<strong>按时钟和日期翻开的日书</strong>：每一页（区块）的内容只取决于「第几册、第几页」（chunkX, chunkY）和整套书的编号（WorldSeed）。
            你从哪一页开始读、读得快还是慢，都不会改变任何一页写好的内容。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            很像素数 / 分片任务的结果缓存键：<code class="bg-teal-100 px-1 rounded text-xs font-mono">cacheKey = fmt.Sprintf("%d:%d:%d", seed, chunkX, chunkY)</code>。
            在 Go 后端做像素地图瓦片服务时，同一套「seed + tile coords → 内容」纯函数可以直接水平扩容：任何一台机器算同一个瓦片的字节都一致，
            不需要共享随机状态。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            像基于坐标的<strong>虚拟列表 / 无限滚动</strong>：第 i 项的渲染内容只由 <code class="bg-purple-100 px-1 rounded text-xs font-mono">i</code> 和数据源决定，
            滚上去再滚回来，第 i 项还是原来的内容，不会因为「先渲染了第 100 项」而变成另一项。
            这里把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">i</code> 换成了 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(chunkX, chunkY)</code>。
          </p>
        </aside>
      </section>

      <!-- 8. Godot C# 实战：子系统 RNG 管理器 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          Godot C# 实战：子系统独立 RNG 管理器
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最后把「世界种子 → 子系统域 → 区块/实体」的派生逻辑收口到一个管理器里。它通常注册为 Autoload 或放在主场景根节点：任何系统需要随机数时都来<strong>申请一条按域隔离的流</strong>，而不是自己去读全局随机源。
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="subsystemRngManagerCode" title="SubsystemRngManager.cs（域隔离的种子管理）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（WorldSeed = 12345）：</p>
        <div class="mb-4">
          <Code language="bash" :code="subsystemRngManagerOutput" title="📟 Output" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>为什么是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Derive(RngSubsystem)</code> 而不是直接枚举值</strong>：用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashString(subsystem.ToString(), WorldSeed)</code> 把域标签也哈希一遍，相当于给每个域加盐；哪怕以后调整枚举顺序 / 数值，只要标签不变，已有系统的种子也不变（枚举名本身仍建议不要重命名）。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>实体流按 ID 派生</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Stream(Loot, enemyId)</code> 返回的流与位置、时间无关；同 ID 敌人每次掉落一致。如果同一敌人要多次掉落，可在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">entityId</code> 后再拼一次掉落序号，或给每次掉落分配新的唯一序号。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>不要把流对象长期缓存成字段</strong>：缓存 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">DeterministicRng</code> 并跨帧复用，就等于又回到了「依赖调用顺序」；推荐<strong>按需创建短命流</strong>，一个区块/一次判定用完即弃。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>表现层另开一个不受约束的 RNG</strong>：比如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RngSubsystem.Fx</code> 用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator.Randomize()</code>，明确它不参与回放校验。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>与存档对接</strong>：管理器的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WorldSeed</code> 与第 6 节 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">WorldDeltaStore</code> 的存档字段必须来自同一处初始化，加载旧档时先读种子再重建管理器，避免「地图按旧种子生成、掉落按新种子算」。</span> </li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          输出里注意最后两行：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map tile</code> 与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map again</code> 都是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">77</code>；
          三个子系统在同坐标 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(3,5)</code> 抽出的数各不相同（77 / 96 / 69），证明域是隔离的；在任何时候重新申请 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Map</code> 流都得到相同的第一个数。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">SubsystemRngManager</code> 像一个<strong>多租户工具服务</strong>：每个模块传入自己的「应用名 + 用户 ID」拿到独立数据源，
            不是一个全局 <code class="bg-purple-100 px-1 rounded text-xs font-mono">useRandom()</code> 随便调用。<code class="bg-purple-100 px-1 rounded text-xs font-mono">WorldSeed</code> 就像应用的持久化配置，每次启动读同一个值，计算结果自然一致。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把「系统需要哪条流」写成一个显式枚举或常量（不要散落的魔法字符串）。
            代码评审时检查三条规则：<br/>
            ① 玩法代码里出现 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Random.Shared</code> / 全局 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">GD.Randf()</code> 一律打回；<br/>
            ② 每个新系统必须声明自己的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RngSubsystem</code> 域；<br/>
            ③ 修改既有生成算法必须评估 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">genVersion</code> 兼容性。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Godot 自带的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 也支持 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Seed</code> + <code class="bg-blue-100 px-1 rounded text-xs font-mono">State</code>，
            可以用来保存「一条流抽到一半」的状态（例如跨帧的连续事件）。但跨引擎版本 / 导出模板是否保持同一算法需要验证，
            对强确定性要求高的玩法，纯 C# 的 splitmix64 实现更可控，且不依赖引擎内部实现。
          </p>
        </aside>
      </section>

      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误汇总
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          确定性随机 bug 往往「本机测不出来、换台机器或换条探索路线才炸」，下面按触发条件逐条排查：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象 / 根因</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">全局 RNG 生成世界</td> <td class="px-4 py-2 border border-slate-200">加载顺序不同 → 同一区块生成不同；多人不同步；无法回放。</td> <td class="px-4 py-2 border border-slate-200">Hash(chunkX, chunkY, seed) 独立种子；每个区块用局部短命流。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">浮点坐标直接哈希</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">x * 0.1</code> 等浮点误差在不同平台/编译器下产生 1 ULP 差异，哈希结果完全不同；<code class="bg-slate-100 px-1 rounded text-xs font-mono">sin</code> 哈希更不可移植。</td> <td class="px-4 py-2 border border-slate-200">先量化到整数格：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Mathf.FloorToInt(x / cellSize)</code>，再对 int 做整数混合哈希。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">用字符串 GetHashCode 当种子</td> <td class="px-4 py-2 border border-slate-200">.NET Core+ 每个进程随机化字符串哈希；同一局游戏重启后种子变了，存档对不上、联机不同步。</td> <td class="px-4 py-2 border border-slate-200">自己写稳定的 FNV-1a / xxHash（如示例的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">HashString</code>），跨进程跨平台一致。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">负坐标除法截断</td> <td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">-1 / 16 == 0</code>，局部坐标算出 -1 → 数组越界或两个区块内容重叠。</td> <td class="px-4 py-2 border border-slate-200">用向下取整 <code class="bg-slate-100 px-1 rounded text-xs font-mono">FloorDiv</code>（或 2 的幂用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">&gt;&gt; 4</code> + <code class="bg-slate-100 px-1 rounded text-xs font-mono">&amp; 15</code>），局部坐标始终在 [0, size)。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">子系统共用一个种子</td> <td class="px-4 py-2 border border-slate-200">新增/修改一个生成步骤，其他系统结果跟着变；调试时改一个参数导致地形全变。</td> <td class="px-4 py-2 border border-slate-200">按域派生：<code class="bg-slate-100 px-1 rounded text-xs font-mono">HashString(tag, worldSeed)</code> 再混入坐标/ID。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">把运行期修改写进基础生成</td> <td class="px-4 py-2 border border-slate-200">区块卸载后改动丢失；或重载时叠加两次导致资源翻倍 / 地形漂移。</td> <td class="px-4 py-2 border border-slate-200">base 纯函数只读；玩家改动进 delta 存档，加载时 base + delta 叠加。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">直接取模把哈希映射到索引</td> <td class="px-4 py-2 border border-slate-200">若哈希低位质量差或范围小，掉落/种类分布不均；<code class="bg-slate-100 px-1 rounded text-xs font-mono">hash % smallN</code> 在高位固定时尤其明显。</td> <td class="px-4 py-2 border border-slate-200">先经过充分混合（示例 Mix），64 位取模对几十种物品偏差可忽略；要求严格就做拒绝采样。</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">跨平台使用引擎/系统 RNG 当玩法流</td> <td class="px-4 py-2 border border-slate-200">不同引擎版本、不同平台可能改变 RNG 算法或浮点行为，回放/联机漂移。</td> <td class="px-4 py-2 border border-slate-200">核心玩法固定使用自己实现的 64 位整数哈希 / splitmix64，并纳入回归测试。</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：测试确定性要覆盖「顺序」和「版本」</strong><br/>
            除了断言「同一参数两次结果相同」，还要写测试：<br/>
            ① 交换加载顺序（先 A 后 B vs 先 B 后 A），区块结果一致；<br/>
            ② 在会话中途多调用几次某子系统的 RNG，另一个子系统结果不变；<br/>
            ③ 负坐标 <code class="bg-amber-100 px-1 rounded text-xs font-mono">-1, -16, -17</code> 和跨区块边界 <code class="bg-amber-100 px-1 rounded text-xs font-mono">15 / 16</code> 局部坐标合法；<br/>
            ④ 把示例输出哈希固定进测试（快照测试），算法一改立刻报警并评估要不要升 <code class="bg-amber-100 px-1 rounded text-xs font-mono">genVersion</code>。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            这和前端「hydration mismatch」是同一类问题：服务端渲染和客户端渲染必须输出相同 HTML，
            一旦某处用了 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Date.now()</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code>，两端就对不上。
            解决方案也一样：输入确定 + 纯函数，别依赖「谁先执行」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这类 bug 等价于 Go 后端里「依赖 map 遍历顺序拼出来的响应」：单测在本机某个进程碰巧过，上线后结果随机变动。
            Go 官方刻意随机化 map 遍历来暴露这种依赖；游戏里没有官方帮你随机化，只能靠<strong>代码约束 + 交换顺序测试</strong>自己兜底。
          </p>
        </aside>
      </section>

      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>确定性随机 = 纯函数</strong>：结果只由 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(seed, 坐标, ID, 域标签)</code> 决定，不依赖任何可变全局状态。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>坐标哈希</strong>：整数打包 + splitmix64 式雪崩混合（异或右移 + 乘奇数常量）；负数先转 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">uint</code>；别用浮点或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GetHashCode()</code>。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>区块种子</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Hash(chunkX, chunkY, domainSeed)</code>，每个区块用独立的短命 RNG 流；加载顺序不影响结果。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>负坐标</strong>：区块号用向下取整（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">FloorDiv</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">&gt;&gt; 4</code>），局部坐标用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x - chunk * size</code>，永远非负。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>子系统隔离</strong>：地图 / 装饰 / 掉落各用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">HashString(tag, worldSeed)</code> 派生种子，新增系统不干扰老系统。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>运行期改动</strong>：base 世界由纯函数按需重建，玩家修改作为 delta 持久化，加载时叠加；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">genVersion</code> 管算法升级兼容。</span> </li>
          <li class="flex items-start gap-2"> <span class="text-cyan-500 mt-1">▸</span> <span><strong>表现与玩法分离</strong>：特效、UI 动效可以共享随机；玩法结果必须留在确定性子流里。</span> </li>

        </ul>

        <div class="mb-4">
          <Code language="text" :code="deterministicChecklist" title="✅ 确定性世界自查清单" :hiddenToolbar="true" />
        </div>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先写出 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">DeterministicHash</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">DeterministicRng</code>、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">SubsystemRngManager</code> 三个基础件并配好测试，
            再开始写地形、掉落、事件等内容。地基打好后，每个新玩法只要「申请一条域流」，就天然获得可复现性。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            把整套设计搬回 Go 后端，就是「<strong>纯函数 + 确定性键 + 版本化</strong>」：
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">func Tile(seed uint64, x, y int) Tile</code> 无副作用、可缓存、可水平扩展。
            游戏只是把同样的原则用在了生成整个世界上。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>下一节 <Link :route="'game-algo-rng-6-combat-rng'" text="战斗随机" animation="none" size="small" class="p-0! text-sm! font-normal! text-blue-700! hover:text-cyan-600! bg-transparent! border-none! inline!" /> 会把权重随机、保底、确定性种子组合到实战战斗里：
            暴击、闪避、掉落如何拆分独立子流，以及「伪随机分布 PRD」如何让手感更公平。
          </p>
        </aside>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-rng-4-distributions'" text="← 上一节：随机分布" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-rng-6-combat-rng'" text="下一节：战斗随机 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "为什么需要确定性随机" },
  { id: "sec-2", name: "全局 RNG 的陷阱" },
  { id: "sec-3", name: "坐标哈希" },
  { id: "sec-4", name: "区块种子与负坐标" },
  { id: "sec-5", name: "子系统独立子流" },
  { id: "sec-6", name: "运行期改动与持久化" },
  { id: "sec-7", name: "Godot 实战：区块装饰" },
  { id: "sec-8", name: "Godot 实战：子系统管理" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const determinismDiagram = `全局 RNG（按调用顺序消费）
  RNG ──抽──▶「区块 (0,0) 用值 1」
      ──抽──▶「区块 (1,0) 用值 2」
      ──抽──▶「区块 (0,-1) 用值 3」
  结果取决于：先抽了谁、抽了几次、有没有别的新系统插队

坐标哈希（纯函数，按位置取值）
  Hash(0, 0, seed)   ──▶ 固定结果 A
  Hash(1, 0, seed)   ──▶ 固定结果 B
  Hash(0, -1, seed)  ──▶ 固定结果 C
  无论何时、以何种顺序调用，A / B / C 永远不变`

const globalRngTrapDiagram = `共享 1 个全局 RNG：next = 1, 2, 3, 4, 5, 6 ...
路径 A（先北后东）：(0,0) 用 1..3 → (0,-1) 用 4..6 → (1,-1) 用 7..9 → 树在 (8,9)
路径 B（先东后北）：(0,0) 用 1..3 → (1,0)  用 4..6 → (1,-1) 用 7..9 → 树在 (14,1)

同一区块 (1,-1)，只因之前加载过谁不同，结果就变了
结论：区块内容不应依赖「在此之前加载过哪些区块」`

const deterministicHashCode = `using System;

// 确定性哈希：跨进程、跨平台结果一致
public static class DeterministicHash
{
    // splitmix64 混合：输入变化 1 bit，输出约一半 bit 翻转（雪崩效应）
    public static ulong Finalize(ulong z)
    {
        unchecked
        {
            z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9UL;
            z = (z ^ (z >> 27)) * 0x94D049BB133111EBUL;
            return z ^ (z >> 31);
        }
    }

    public static ulong Mix(ulong x)
    {
        unchecked { return Finalize(x + 0x9E3779B97F4A7C15UL); }
    }

    // 二维坐标 + 种子 -> 64 位哈希
    public static ulong Hash2D(int x, int y, ulong seed)
    {
        unchecked
        {
            ulong h = seed;
            h ^= (ulong)(uint)x * 0x9E3779B97F4A7C15UL;
            h = Mix(h);
            h ^= (ulong)(uint)y * 0xC2B2AE3D27D4EB4FUL;
            h = Mix(h);
            return h;
        }
    }

    // 稳定字符串哈希：FNV-1a 64-bit，绝不用 string.GetHashCode()
    public static ulong HashString(string text, ulong seed = 0)
    {
        unchecked
        {
            ulong h = 14695981039346656037UL ^ seed;
            foreach (char c in text) { h ^= c; h *= 1099511628211UL; }
            return Mix(h);
        }
    }

    // 区块 + 子系统域 -> 区块种子
    public static ulong Coord(int chunkX, int chunkY, ulong worldSeed, string systemTag)
    {
        return Hash2D(chunkX, chunkY, worldSeed ^ HashString(systemTag));
    }
}

// 可复现 RNG 流：同一 seed 永远产生同一串数
public class DeterministicRng
{
    private ulong _state;
    public DeterministicRng(ulong seed) { _state = seed; }

    public ulong NextUlong()
    {
        unchecked
        {
            _state += 0x9E3779B97F4A7C15UL;
            return DeterministicHash.Finalize(_state);
        }
    }

    // [minInclusive, maxExclusive)
    public int NextInt(int minInclusive, int maxExclusive)
    {
        if (maxExclusive <= minInclusive)
            throw new ArgumentException("maxExclusive must be > minInclusive");
        ulong range = (ulong)((long)maxExclusive - minInclusive);
        return minInclusive + (int)(NextUlong() % range);
    }

    // [0, 1)
    public float NextFloat() => (NextUlong() >> 40) * (1.0f / (1 << 24));
    public float NextFloat(float min, float max) => min + (max - min) * NextFloat();
}

class Program
{
    static void Main()
    {
        ulong seed = 12345;
        (int x, int y)[] points = { (0, 0), (1, 0), (2, 0), (0, 1), (1, 1), (-1, 0), (0, -1) };
        foreach ((int x, int y) in points)
        {
            ulong h = DeterministicHash.Hash2D(x, y, seed);
            Console.WriteLine($"Hash2D({x,2},{y,2}) = 0x{h:X16}  low8=0x{(byte)h:X2}");
        }

        var rng = new DeterministicRng(seed);
        Console.Write("DeterministicRng(12345) 前 4 个 0..9: ");
        for (int i = 0; i < 4; i++) Console.Write($"{rng.NextInt(0, 10)} ");
        Console.WriteLine();

        var rngAgain = new DeterministicRng(seed); // 同种子 -> 同序列
        Console.WriteLine($"新建同种子第一个数: {rngAgain.NextInt(0, 10)}");
    }
}`

const deterministicHashOutput = `Hash2D( 0, 0) = 0x040D6020823FBD3F  low8=0x3F
Hash2D( 1, 0) = 0x62232DB6A75BDB3B  low8=0x3B
Hash2D( 2, 0) = 0x7A7F8A8C4D80AF6F  low8=0x6F
Hash2D( 0, 1) = 0xFC36090AF1ED1F65  low8=0x65
Hash2D( 1, 1) = 0xD5D6BFFB7F031017  low8=0x17
Hash2D(-1, 0) = 0x626D6191F6593D71  low8=0x71
Hash2D( 0,-1) = 0x6437EF51F3FE27F7  low8=0xF7
DeterministicRng(12345) 前 4 个 0..9: 4 7 5 0
新建同种子第一个数: 4

# 相邻坐标无线性规律；负坐标稳定；同一 seed 在任何机器上结果完全一致`

const chunkSeedDiagram = `世界坐标 → 区块坐标 + 局部坐标（ChunkSize = 16）

  chunkX = FloorDiv(worldX, 16)      chunkY = FloorDiv(worldY, 16)
  localX = worldX - chunkX * 16      // 永远在 0..15
  localY = worldY - chunkY * 16
  例：worldX = -1 → chunkX = -1，localX = -1 - (-1 * 16) = 15

       区块 (-1, ?)                 区块 (0, ?)
  ┌────────────────────┬────────────────────┐
  │ x = -16 .. -1      │ x = 0 .. 15        │
  │ localX = 0 .. 15   │ localX = 0 .. 15   │
  └────────────────────┴────────────────────┘
                 ▲ 分界线 x = 0

区块种子：chunkSeed = Hash(chunkX, chunkY, domainSeed)（加载顺序无关）`

const floorDivCode = `using System;

static class GridMath
{
    // 向下取整除法：C# 的 / 对负数向零截断，这里修正为 floor
    public static int FloorDiv(int a, int b)
    {
        int q = a / b;
        if ((a % b != 0) && ((a < 0) ^ (b < 0))) q--;
        return q;
    }

    // 局部坐标：保证落在 [0, size)
    public static int Local(int world, int size) => world - FloorDiv(world, size) * size;

    // size 是 2 的幂时更快的版本：算术右移 = 向下取整；& mask = 取局部坐标
    public static int FloorDivPow2(int a, int shift) => a >> shift;
    public static int LocalPow2(int a, int mask) => a & mask;
}

class Program
{
    static void Main()
    {
        const int size = 16;
        foreach (int x in new[] { 15, 16, -1, -16, -17 })
        {
            Console.WriteLine($"x={x,3}  chunk={GridMath.FloorDiv(x, size),3}  local={GridMath.Local(x, size),2}" +
                              $"  | shift={GridMath.FloorDivPow2(x, 4),3} mask={GridMath.LocalPow2(x, size - 1),2}");
        }
    }
}`

const floorDivOutput = `x= 15  chunk=  0  local=15  | shift=  0 mask=15
x= 16  chunk=  1  local= 0  | shift=  1 mask= 0
x= -1  chunk= -1  local=15  | shift= -1 mask=15
x=-16  chunk= -1  local= 0  | shift= -1 mask= 0
x=-17  chunk= -2  local=15  | shift= -2 mask=15`

const seedTreeDiagram = `worldSeed = 12345
  ├─ HashString("map",   seed) ──▶ Hash2D(cx, cy, ·) ──▶ MapChunk 流（高度、洞穴、河流）
  ├─ HashString("decor", seed) ──▶ Hash2D(cx, cy, ·) ──▶ DecorChunk 流（树、石头、花草）
  ├─ HashString("loot",  seed) ──▶ HashString("entity:42", ·) ──▶ 掉落流（同 ID 同结果）
  └─ HashString("crit",  seed) ──▶ HashString("atk:1007", ·) ──▶ 暴击判定流

特点：
  · 修改 decor 的生成代码 / 调用次数，不影响 map、loot、crit
  · 新增子系统只需加一个域标签，老系统种子保持不变
  · 所有派生都是显式输入的纯函数，可单独测试`

const worldDeltaStoreCode = `using Godot;
using System.Collections.Generic;
using System.Text.Json;

public class BlockChange
{
    public int LocalX { get; set; }
    public int LocalY { get; set; }
    public int BlockId { get; set; }
}

// 文件名与类名一致：WorldDeltaStore.cs
public partial class WorldDeltaStore : Node
{
    public const string SavePath = "user://world_delta.json";
    public ulong WorldSeed { get; private set; }
    public int GenVersion { get; set; } = 1;

    // 区块坐标 -> 该区块内玩家改过的格子
    private readonly Dictionary<Vector2I, List<BlockChange>> _deltas = new();

    public override void _Ready()
    {
        SetWorld(12345, 1);                                 // 实际项目从存档读取
        ApplyBlockChange(new Vector2I(0, 0), 3, 4, 0);      // 挖掉 (3,4) -> 空气 0
        Save();
        int block = GetBlockId(0, 0, 3, 4, baseBlockId: 5); // 基础地形是石头 5
        GD.Print($"区块 (0,0) 修改条数: {_deltas[new Vector2I(0, 0)].Count}");
        GD.Print($"格子 (0,0)+local(3,4): base=5 -> 实际={block}");
    }

    public void SetWorld(ulong worldSeed, int genVersion)
    {
        (WorldSeed, GenVersion) = (worldSeed, genVersion);
        _deltas.Clear();
        Load();
    }

    // 唯一写入口：同一格只保留最后一次修改
    public void ApplyBlockChange(Vector2I chunk, int localX, int localY, int blockId)
    {
        if (!_deltas.TryGetValue(chunk, out List<BlockChange> changes))
            _deltas[chunk] = changes = new List<BlockChange>();
        changes.RemoveAll(c => c.LocalX == localX && c.LocalY == localY);
        changes.Add(new BlockChange { LocalX = localX, LocalY = localY, BlockId = blockId });
    }

    // 读：基础值由调用方用确定性种子生成，再叠加差异
    public int GetBlockId(int chunkX, int chunkY, int localX, int localY, int baseBlockId)
    {
        if (_deltas.TryGetValue(new Vector2I(chunkX, chunkY), out List<BlockChange> changes))
            foreach (BlockChange c in changes)
                if (c.LocalX == localX && c.LocalY == localY)
                    return c.BlockId;
        return baseBlockId;
    }

    public void Save()
    {
        var save = new SaveData { WorldSeed = WorldSeed, GenVersion = GenVersion };
        foreach (KeyValuePair<Vector2I, List<BlockChange>> kv in _deltas)
            save.Deltas[$"{kv.Key.X},{kv.Key.Y}"] = kv.Value;

        using FileAccess file = FileAccess.Open(SavePath, FileAccess.ModeFlags.Write);
        if (file == null) { GD.PushError($"保存失败: {FileAccess.GetOpenError()}"); return; }
        file.StoreString(JsonSerializer.Serialize(save));
    }

    public void Load()
    {
        if (!FileAccess.FileExists(SavePath)) return;
        using FileAccess file = FileAccess.Open(SavePath, FileAccess.ModeFlags.Read);
        if (file == null) return;
        SaveData save = JsonSerializer.Deserialize<SaveData>(file.GetAsText());
        if (save == null) return;

        if (save.GenVersion != GenVersion)
            GD.PushWarning($"存档版本 {save.GenVersion} 与当前 {GenVersion} 不同");
        (WorldSeed, GenVersion) = (save.WorldSeed, save.GenVersion);
        _deltas.Clear();
        foreach (KeyValuePair<string, List<BlockChange>> kv in save.Deltas)
        {
            string[] p = kv.Key.Split(',');
            if (p.Length == 2)
                _deltas[new Vector2I(int.Parse(p[0]), int.Parse(p[1]))] = kv.Value;
        }
    }

    public class SaveData
    {
        public ulong WorldSeed { get; set; }
        public int GenVersion { get; set; }
        public Dictionary<string, List<BlockChange>> Deltas { get; set; } = new();
    }
}`

const worldDeltaStoreOutput = `区块 (0,0) 修改条数: 1
格子 (0,0)+local(3,4): base=5 -> 实际=0

# 存档 user://world_delta.json 里只记录玩家改过的格子
# 未修改区域下次进入仍由 (WorldSeed, 坐标, GenVersion) 确定性重建`

const chunkDecoratorCode = `using Godot;

// 依赖：DeterministicHash.cs 中的 DeterministicHash 与 DeterministicRng
// 文件名与类名一致：ChunkDecorator.cs
public partial class ChunkDecorator : Node2D
{
    [Export] public ulong WorldSeed = 12345;
    [Export] public int ChunkSize = 16;
    [Export] public int DecorPerChunk = 4;
    private static readonly string[] DecorKinds = { "Tree", "Rock", "Bush", "Flower" };

    public override void _Ready()
    {
        // 故意打乱加载顺序验证：每个区块的输出不受之前生成过谁影响
        GenerateChunk(1, 0); GenerateChunk(0, 0); GenerateChunk(-1, 0);
    }

    public void GenerateChunk(int chunkX, int chunkY)
    {
        // 1) 区块独立种子：世界种子 + 区块坐标 + 子系统域
        ulong chunkSeed = DeterministicHash.Coord(chunkX, chunkY, WorldSeed, "decor");
        GD.Print($"Chunk ({chunkX},{chunkY}) seed=0x{chunkSeed:X16}");

        // 2) 区块内用局部 RNG 流按固定顺序取数
        var rng = new DeterministicRng(chunkSeed);
        for (int i = 0; i < DecorPerChunk; i++)
        {
            int localX = rng.NextInt(0, ChunkSize);
            int localY = rng.NextInt(0, ChunkSize);
            string kind = DecorKinds[rng.NextInt(0, DecorKinds.Length)];
            float scale = rng.NextFloat(0.8f, 1.2f);
            int worldX = chunkX * ChunkSize + localX;
            int worldY = chunkY * ChunkSize + localY;
            GD.Print($"  #{i} {kind} local=({localX},{localY}) world=({worldX},{worldY}) scale={scale:F2}");
            // 实际项目：实例化装饰场景，设置 Position/Scale 后 AddChild
        }
    }
}`

const chunkDecoratorOutput = `Chunk (1,0) seed=0x08E8F3F8D6C01DFD
  #0 Tree local=(5,1) world=(21,1) scale=0.84
  #1 Tree local=(2,7) world=(18,7) scale=0.95
  #2 Flower local=(1,4) world=(17,4) scale=1.11
  #3 Tree local=(12,4) world=(28,4) scale=1.05
Chunk (0,0) seed=0x73E12F802B3ADAE2
  #0 Bush local=(14,10) world=(14,10) scale=1.14
  #1 Tree local=(14,0) world=(14,0) scale=1.09
  #2 Flower local=(6,13) world=(6,13) scale=0.98
  #3 Rock local=(0,11) world=(0,11) scale=1.10
Chunk (-1,0) seed=0x5AC34DE30302FEF1
  #0 Bush local=(5,13) world=(-11,13) scale=1.04
  #1 Rock local=(12,6) world=(-4,6) scale=1.20
  #2 Bush local=(6,0) world=(-10,0) scale=1.04
  #3 Flower local=(1,2) world=(-15,2) scale=0.99

# 先加载 (1,0) 再加载 (0,0)，各区块内容与先加载 (0,0) 时完全一致；负区块局部坐标仍为 0..15`

const subsystemRngManagerCode = `using Godot;

public enum RngSubsystem { Map = 0, Decor = 1, Loot = 2, Crit = 3 }

// 可注册为 Autoload（/root/SubsystemRngManager）或放主场景根
public partial class SubsystemRngManager : Node
{
    public static SubsystemRngManager Instance { get; private set; }
    [Export] public ulong WorldSeed = 12345;

    public override void _EnterTree() { Instance = this; }

    // 世界种子 + 域标签 -> 子系统根种子（加盐哈希）
    public ulong Derive(RngSubsystem subsystem) =>
        DeterministicHash.HashString(subsystem.ToString(), WorldSeed);

    // 区块级子流：同一子系统 + 同一区块 -> 同一条序列
    public DeterministicRng ChunkStream(RngSubsystem subsystem, int chunkX, int chunkY) =>
        new DeterministicRng(DeterministicHash.Hash2D(chunkX, chunkY, Derive(subsystem)));

    // 实体级子流：同一子系统 + 同一实体 ID -> 同一条序列
    public DeterministicRng EntityStream(RngSubsystem subsystem, int entityId) =>
        new DeterministicRng(DeterministicHash.HashString("entity:" + entityId, Derive(subsystem)));

    public override void _Ready()
    {
        // 演示：同一坐标下三个系统各自取数，互不干扰
        GD.Print($"Map   tile: {ChunkStream(RngSubsystem.Map, 3, 5).NextInt(0, 100)}");
        GD.Print($"Decor  id: {ChunkStream(RngSubsystem.Decor, 3, 5).NextInt(0, 100)}");
        GD.Print($"Loot   id: {ChunkStream(RngSubsystem.Loot, 3, 5).NextInt(0, 100)}");
        // 重新申请同一子流 -> 第一个数必须与上面相同
        GD.Print($"Map  again: {ChunkStream(RngSubsystem.Map, 3, 5).NextInt(0, 100)}");
        // 同 ID 敌人的掉落流（与位置无关）
        var a = EntityStream(RngSubsystem.Loot, 42);
        var b = EntityStream(RngSubsystem.Loot, 42);
        GD.Print($"Loot enemy 42: {a.NextInt(0, 1000)} vs {b.NextInt(0, 1000)}");
    }
}`

const subsystemRngManagerOutput = `Map   tile: 77
Decor  id: 96
Loot   id: 69
Map  again: 77
Loot enemy 42: 493 vs 493

# Map / Decor / Loot 使用不同域种子，同坐标的随机值彼此独立
# 重新申请同一子流得到相同首值，证明不依赖全局调用顺序
# 同实体 ID 的掉落流可复现`

const deterministicChecklist = `[ ] 玩法随机不调用 Random.Shared / 全局 GD.Randf / 未分域的 RNG
[ ] 哈希使用整数输入 + splitmix64 式雪崩混合，并包在 unchecked 里
[ ] 负坐标转哈希前先转为 uint，避免符号扩展
[ ] 不用 string.GetHashCode()，改用 FNV-1a / xxHash 等稳定哈希
[ ] 不哈希浮点坐标；先量化到整数格
[ ] 区块坐标用 FloorDiv 向下取整；局部坐标始终在 [0, ChunkSize)
[ ] 区块种子 = Hash(chunkX, chunkY, 域种子)；每个区块使用独立的短命 RNG 流
[ ] 地图 / 装饰 / 掉落 / 战斗各有独立域标签，互不干扰
[ ] 区块生成是纯函数：交换加载顺序输出不变（有自动化测试）
[ ] 玩家修改存为 delta（含 localX/localY/blockId），加载时 base + delta
[ ] 存档带 worldSeed + genVersion；算法升级有版本兼容策略
[ ] 表现层随机与玩法随机分开`

</script>

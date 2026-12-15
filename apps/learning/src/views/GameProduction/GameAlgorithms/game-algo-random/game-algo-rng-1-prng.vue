<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">伪随机数：Seed / LCG / PCG / Xorshift</h1>
          <p class="text-sm text-slate-500 mt-1">真随机与伪随机的差别、Seed 为什么是游戏的地基，以及三种经典 PRNG 的手写实现与封装</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏算法 · 随机算法 · 1/8</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          真随机 vs 伪随机：游戏为什么偏爱「可复现的随机」
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>真随机（TRNG）</strong>来自物理世界的不可预测现象：大气噪声、放射性衰变、操作系统采集的硬件熵池。
          <strong>伪随机（PRNG）</strong>则是一个<strong>确定的算法</strong>：一个内部状态 + 一个输出函数，给定初始状态（Seed）就能算出整条序列。
          它的输出看起来随机、统计性质也接近随机，但本质上是可复现的——而「可复现」正是游戏最想要的特性。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">真随机 TRNG</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">伪随机 PRNG</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">来源</td><td class="px-4 py-2 border border-slate-200">物理熵源（硬件噪声、系统熵池）</td><td class="px-4 py-2 border border-slate-200">确定性算法（状态 + 移位/乘加）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">可复现</td><td class="px-4 py-2 border border-slate-200">不能；每次都是新的</td><td class="px-4 py-2 border border-slate-200">能：同 seed → 同序列</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">速度</td><td class="px-4 py-2 border border-slate-200">慢（系统调用 / 阻塞）</td><td class="px-4 py-2 border border-slate-200">纳秒级，纯整数运算</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">游戏用途</td><td class="px-4 py-2 border border-slate-200">会话 token、防作弊密钥（用加密安全随机源）</td><td class="px-4 py-2 border border-slate-200">战斗、掉落、地图生成、AI 抖动、暴击</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">是否加密安全</td><td class="px-4 py-2 border border-slate-200">是（真正的熵）</td><td class="px-4 py-2 border border-slate-200">通常否；LCG/Xorshift 可被反推</td></tr>
            </tbody>
          </table>
        </div>

        <div class="mb-4">
          <Code language="text" :code="prngModelDiagram" title="🧭 PRNG 的工作模型" :hiddenToolbar="true" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code> 像<strong>没有记录随机数的联调环境</strong>——出 bug 时「上次那个牌面」再也复现不了。
            伪随机 + Seed 则像<strong>录制回放工具</strong>（Redux DevTools / Playwright trace）：给定同样的初始 seed 和同样的操作序列，每次回放的画面完全一致。
            测试里用固定 seed 生成假数据（faker seed）也是同一个道理。</p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand</code> 就是 PRNG：<code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.New(rand.NewSource(seed))</code> 是<strong>带种子的独立实例</strong>，适合可复现测试；包级 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Intn()</code> 共享全局流，Go 1.20 起还会自动随机化种子。
            而 <code class="bg-teal-100 px-1 rounded text-xs font-mono">crypto/rand</code> 是加密安全随机源，类似游戏里用来生成令牌 / 防作弊密钥的那一类，<strong>不要</strong>拿它做游戏玩法随机（慢且不可复现）。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-5">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            像掷骰子：真随机是每次真的用力掷出去，结果无法预测也无法重来；伪随机像<strong>提前印好的一本随机数表</strong>——你只要知道从第几页第几行开始读（seed），就能一字不差地重现之前读到的整串数字。桌游里的洗牌随机源（电子洗牌机）也常记录 seed 以便复盘比赛。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>「伪随机」不是贬义词。游戏玩法不需要密码学安全，反而<strong>必须能复现</strong>；真正危险的是<strong>用了不可控的随机源</strong>（时间、全局共享、未固定顺序的调用）导致 bug 无法复现、联机不同步、回放对不上。
            加密安全随机源只留给安全相关场景（账号 token、交易签名、反外挂密钥）。</p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          Seed 的意义：复现、联机、调试
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          Seed 是一个数字（常见为 32 位或 64 位无符号整数），它唯一决定 PRNG 的整条输出序列。游戏里 Seed 的价值体现在三个场景：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">场景</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">怎么用 Seed</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">没有 Seed 会怎样</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">复现 / 回放</td><td class="px-4 py-2 border border-slate-200">存档记录 seed + 已消耗的随机次数（或 RNG state）；录像回放保存 seed</td><td class="px-4 py-2 border border-slate-200">玩家遇到 bug 报「昨天打 Boss 莫名其妙闪退」，你完全无法重现现场</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">联机同步</td><td class="px-4 py-2 border border-slate-200">服务器把 seed 发给所有客户端；双方在相同操作顺序下得到相同的掉落/暴击/刷怪结果</td><td class="px-4 py-2 border border-slate-200">各端随机不同步：客户端看到暴击、服务器判定未暴击，或掉落物对不上</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">调试 / 测试</td><td class="px-4 py-2 border border-slate-200">QA 输入固定 seed 稳定复现低血量、空掉落、极端词条等边界情况</td><td class="px-4 py-2 border border-slate-200">测试只能靠运气，写自动化测试也无法断言输出</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">每日挑战 / 分享</td><td class="px-4 py-2 border border-slate-200">用日期生成 seed 并公开，所有玩家当天玩同一关卡</td><td class="px-4 py-2 border border-slate-200">无法做公平排行榜</td></tr>
            </tbody>
          </table>
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>展示格式要稳定</strong>：统一用<strong>固定 16 位小写十六进制</strong>（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0x0000000001352576</code>），解析用 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NumberStyles.HexNumber</code> + <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">CultureInfo.InvariantCulture</code>；不要用带千分位的 decimal 或本地化字符串。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Seed 分区（stream / substream）</strong>：别让整个游戏共用一个 RNG。掉落、战斗、AI、特效各自从主 seed 派生独立子 seed，互不影响。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Seed 是输入的一部分，算法版本也是</strong>：改了 PRNG 调用顺序、抽数次数、公式，旧 seed 的输出就会变；日志里同时记录 seed 与算法版本。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>玩家输入 vs 派生种子</strong>：玩家输入 6 位数字（如 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">20260214</code>）后，先用混合函数（SplitMix64 finalizer）打散再喂给 PRNG，避免相邻数字产生相关的关卡。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="text" :code="seedFlowText" title="🧭 Seed → 派生流 → 各系统" :hiddenToolbar="true" />
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>联机同步的关键不只是「同一个 seed」，还要保证<strong>各端消费随机数的顺序完全一致</strong>：
            同一个事件在所有端都调用同样次数的随机函数，不能让「客户端本地特效也顺手抽了个随机数」污染玩法 RNG。
            更稳的做法是：联机只同步 seed + 操作日志，每一方用独立子流复算；出问题时可对比每步的 RNG state。</p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          LCG：最简单也最经典的伪随机
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>线性同余生成器（Linear Congruential Generator）</strong>只有一行公式：
        </p>
        <div class="mb-4">
          <Code language="text" :code="lcgFormula" title="📐 LCG 公式" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">m</code> 通常取 2 的幂（如 2^32），此时取模可以用整数溢出自然完成，极快。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>达到<strong>满周期 m</strong> 的条件（Hull-Dobell 定理）：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">c</code> 与 m 互质（m 为 2 的幂时 c 为奇数）、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a - 1</code> 能被 m 的所有质因子整除（m=2^k 时 a ≡ 1 mod 4）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span>常见参数：Numerical Recipes <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">a=1664525, c=1013904223</code>；Java <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Random</code> 用 48 位 LCG；glibc <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">rand()</code> 用 31 位 LCG。</span></li>
        </ul>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">优点</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">缺点</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">实现只有一行；状态小（4/8 字节）；速度极快</td><td class="px-4 py-2 border border-slate-200"><strong>低位质量极差</strong>：m=2^32 时最低 k 位的周期只有 2^k，最低位严格交替 0101</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">数学性质可分析，易做跳跃（jump ahead）</td><td class="px-4 py-2 border border-slate-200">输出存在高维晶格相关性，统计测试（尤其高维育空）容易挂</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">适合教学、简单非关键用途、低端设备</td><td class="px-4 py-2 border border-slate-200">直接用低位 <code class="bg-slate-100 px-1 rounded text-xs font-mono">% n</code> 会暴露规律；不适合严肃的随机模拟</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">完整示例：包含输出序列、高/低位对比，以及<strong>用 Lemire 高位乘法做无偏范围映射</strong>（后面第 8 节细讲）：</p>
        <div class="mb-4">
          <Code language="csharp" :code="lcgCode" title="LcgDemo.cs（示例 1：LCG32 完整实现）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="lcgOutput" title="📟 Output" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          注意最右列 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">lowbit</code>：严格 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">1,0,1,0...</code>。
          而 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextBounded(100)</code> 走的是「64 位乘积取高 32 位」的 Lemire 方法，等价于消费高位，避开了低位周期问题。
        </p>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：别把 LCG 的低位当随机</strong><br/>
            如果你用 LCG 做 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Next() % 2</code> 做硬币、<code class="bg-amber-100 px-1 rounded text-xs font-mono">% 4</code> 做方向，结果会按固定周期循环，玩家很快能看出规律（「这游戏的暴击永远隔一次出一次」）。
            要么取高位（<code class="bg-amber-100 px-1 rounded text-xs font-mono">Next() &gt;&gt; 16</code>），要么直接用更好的 PRNG（PCG / Xorshift）。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            LCG 像一个极简的<strong>伪随机哈希函数</strong>：输入上一帧的值 <code class="bg-purple-100 px-1 rounded text-xs font-mono">x</code>，输出下一帧的值。像 <code class="bg-purple-100 px-1 rounded text-xs font-mono">(x * a + c) &gt;&gt;&gt; 0</code> 在 JS 里用 32 位无符号溢出模拟一样，一行就能复现；
            而低位交替问题类似用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">id % 2</code> 做颜色分配，遇到自增 id 时就永远红蓝红蓝交替，看起来「随机」其实完全确定。</p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          Xorshift 与 SplitMix64：更快、更干净
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>Xorshift</strong> 只用<strong>移位（shift）和异或（xor）</strong>推进状态，没有乘除取模，速度极快：
        </p>
        <div class="mb-4">
          <Code language="text" :code="xorshiftFormula" title="📐 Xorshift128 状态推进" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>周期</strong>：xorshift32 周期 2^32 - 1，xorshift128 周期 2^128 - 1（只要状态非全 0）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>全 0 吸收态</strong>：状态全 0 时，怎么移位异或都还是 0，必须保证至少有一位非 0。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>种子扩展</strong>：只有一个 64 位 seed 时要扩成 4 个 32 位状态，不能直接填 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(seed,0,0,0)</code>（前几千个输出质量差）。标准做法是用 <strong>SplitMix64</strong> 依次生成 4 个混合后的 32 位字。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>线性弱点</strong>：Xorshift 在 GF(2) 上是线性的，看到足够多输出可被数学反推状态；不适合加密，但做游戏随机没有问题。想要更好质量用 xoshiro / PCG。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>SplitMix64</strong> 是另一颗常青树：状态每次加一个奇数常量，再经过三层乘异或「终结器（finalizer）」打散输出。它既可作为独立的 64 位 PRNG，也常用来<strong>给其它 PRNG 播种</strong>（本示例就是用它初始化 Xorshift128）。</p>

        <div class="mb-4">
          <Code language="csharp" :code="xorshiftCode" title="Xorshift128Demo.cs（示例 2：Xorshift128 + SplitMix64 完整实现）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="xorshiftOutput" title="📟 Output" />
        </div>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            Go 标准库的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand</code> 在历史版本中用过线性同余 / 加法滞后等算法，Go 1.20 的全局随机源换成了 <strong>PCG 派生的 ChaCha8</strong> 一类更强实现——但<strong>带固定种子的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.NewSource(seed)</code> 仍保持稳定序列</strong>，这正是「算法版本与种子要一起记录」的活例子。
            从 LCG 升级到 Xorshift/PCG 的动机也一样：更快、统计更好、低位没有明显规律。</p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            LCG 像老式机械计数器：齿轮转得飞快，但最末几位齿轮有固定咬合节奏，盯着看就能发现规律。
            Xorshift 像把数字反复折纸再叠起来——每次只用翻转和错位，速度快且看不出明显的「个位数循环」；SplitMix64 则像把种子放进搅拌机充分打散，再分给四个杯子，避免几个杯子拿到相似的起始数字。</p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          PCG：好状态 + 输出置换
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <strong>PCG（Permuted Congruential Generator）</strong>的思路是「<strong>状态推进用 LCG，输出再用一个置换函数打散</strong>」：
          内部仍是 64 位 LCG（周期 2^64，状态推进极快），但对外输出的不是新状态本身，而是把旧状态经过 <strong>XSH-RR</strong> 变换：
        </p>
        <div class="mb-4">
          <Code language="text" :code="pcgFormula" title="📐 PCG32 两步走" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态推进</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">state = state * 6364136223846793005 + inc</code>，其中 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">inc</code> 必须是奇数（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(stream &lt;&lt; 1) | 1</code>），不同的 inc 就是不同的<strong>随机流（stream）</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>输出置换</strong>：取旧状态的异或移位结果，再按最高 5 位做循环右移旋转。它把 LCG 的线性结构隐藏在输出层，低位质量大幅改善，能通过主流统计测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>播种预热</strong>：标准 PCG 初始化会先推进两次（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextUInt()</code>、加 seed、再 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextUInt()</code>），避免种子直接暴露在第一个输出里。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>定位</strong>：游戏里「想自己实现一个质量够用的 PRNG」时，PCG32 通常是首选：代码十几行、状态 8 字节、周期 2^64、支持多流、质量远好于 LCG。它仍然<strong>不是加密安全</strong>的。</span></li>
        </ul>

        <div class="mb-4">
          <Code language="csharp" :code="pcgCode" title="Pcg32Demo.cs（示例 3：PCG32 完整实现）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出（同 seed 不同 stream 得到两条独立序列）：</p>
        <div class="mb-4">
          <Code language="bash" :code="pcgOutput" title="📟 Output" />
        </div>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            PCG 很像接口设计里的「<strong>内部状态与对外响应解耦</strong>」：内部 LCG 就像粗糙的自增主键，输出置换就像响应层做了一次哈希/格式化，外部看到的数据分布均匀，而内部仍然保持简单可预测的推进。
            不同 <code class="bg-purple-100 px-1 rounded text-xs font-mono">stream</code> 则像给不同模块分配独立命名空间（如 <code class="bg-purple-100 px-1 rounded text-xs font-mono">loot</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">combat</code>），互不串味。</p>
        </aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          自写 PRNG 的封装接口：别让业务直接摸状态
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          自己写 PRNG 之后，最重要的是<strong>把它包在一个稳定接口后面</strong>，让业务代码只依赖语义清晰的方法，而不知道底层是 LCG 还是 PCG。
          这样将来换算法、加子流、做回放快照都只改一处：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="interfaceCode" title="IRandom.cs（接口 + 适配器 + 扩展方法）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>只暴露粗粒度 API</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextUInt</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextFloat</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Range(min, maxExclusive)</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Fork(name)</code>，避免业务直接对内部状态做运算。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>区间语义统一</strong>：整数统一用<strong>半开区间</strong> <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[min, maxExclusive)</code>（像 JS 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Math.floor(r * n)</code> 语义），不要一会儿闭区间一会儿半开，否则边界 bug 层出不穷。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Fork 派生独立子流</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Fork("loot")</code> 用稳定字符串哈希 + 主 seed 混合出新种子，而不是推进父流；这样父流多抽一次不会让子流整体错位。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>浮点精度</strong>：用高 24 位生成 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[0, 1)</code> 浮点（除以 2^24），不要把 32 位直接除成 2^-32 精度造成不可移植的边界行为。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>接口里加 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">string AlgorithmTag { get; }</code>（例如 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">pcg32-2026.1</code>）与 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Snapshot() / Restore()</code> 状态存取：
            存档、回放、联机 debug 都能直接从快照继续，实现「<strong>存档读档后随机序列继续一致</strong>」。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>业务层统一 <code class="bg-blue-100 px-1 rounded text-xs font-mono">IRandom</code> 后，测试里可以塞一个「脚本化假随机」：按你的意图依次返回 0.99、0.01、0.5，精确测试暴击/闪避/掉落分支。
            这比反复调 seed 撞运气可靠得多。</p>
        </aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          System.Random 与 Godot RandomNumberGenerator 的陷阱
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          C# 自带 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">System.Random</code>，Godot 也提供 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>（C# 类）和全局的 GDScript <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">randi()</code>。它们用起来方便，但在「确定性玩法」里有几处必须小心：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">陷阱</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">表现</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">应对</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">默认种子来自时间/系统熵</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">new Random()</code> / 未设 <code class="bg-slate-100 px-1 rounded text-xs font-mono">rng.Seed</code> 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 每次都不一样</td><td class="px-4 py-2 border border-slate-200">构造后立刻显式设置 seed；不要依赖默认构造</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">平台 / 运行时 / 版本行为差异</td><td class="px-4 py-2 border border-slate-200">.NET Framework 与不同 .NET 版本、不同 Godot 版本的内部算法或播种细节可能变化；<code class="bg-slate-100 px-1 rounded text-xs font-mono">System.Random(seed)</code> 不保证跨大版本序列一致</td><td class="px-4 py-2 border border-slate-200">要长期稳定的存档/回放：自写 PRNG 或用封装固定算法，并在日志记录版本号</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 px-1 rounded text-xs font-mono">Random.Shared</code> 全局共享</td><td class="px-4 py-2 border border-slate-200">线程安全但<strong>不可控</strong>：其它系统随时消耗它，无法复现</td><td class="px-4 py-2 border border-slate-200">任何影响玩法的随机都禁止用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Random.Shared</code>；只允许非玩法特效使用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">GDScript 全局 RNG 与 C# RNG 混用</td><td class="px-4 py-2 border border-slate-200"><code class="bg-slate-100 px-1 rounded text-xs font-mono">randomize()</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">seed()</code> 操作的是全局流；C# 的 <code class="bg-slate-100 px-1 rounded text-xs font-semibold font-mono">RandomNumberGenerator</code> 是独立实例</td><td class="px-4 py-2 border border-slate-200">玩法统一走封装好的实例；不要把全局 <code class="bg-slate-100 px-1 rounded text-xs font-mono">randi()</code> 当同一序列</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold"><code class="bg-slate-100 px-1 rounded text-xs font-mono">RandiRange</code> 是闭区间</td><td class="px-4 py-2 border border-slate-200">Godot 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">RandiRange(1, 6)</code> 包含 6，和 C# 习惯的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Next(1, 6)</code>（不含 6）不同</td><td class="px-4 py-2 border border-slate-200">封装 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Range(min, maxExclusive)</code> 统一语义</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">字符串种子用 GetHashCode</td><td class="px-4 py-2 border border-slate-200">.NET 的 <code class="bg-slate-100 px-1 rounded text-xs font-mono">string.GetHashCode()</code> 每进程随机化，重启后种子全变</td><td class="px-4 py-2 border border-slate-200">用 FNV-1a 等稳定哈希，或直接把玩家输入的十六进制解析为数字</td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          下面是一个完整的 Godot C# 封装：<strong>显式设种子</strong>、<strong>按用途 Fork 独立流</strong>、<strong>半开区间 Range</strong>、<strong>状态快照存读档</strong>，并演示同种子重建回放一致：
        </p>

        <div class="mb-4">
          <Code language="csharp" :code="godotRngCode" title="SeededRandom.cs + RngDemo.cs（示例 4：Godot 种子化封装）" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">运行输出示意：</p>
        <div class="mb-4">
          <Code language="bash" :code="godotRngOutput" title="📟 Output（最终数值随 Godot 版本/内部 PRNG 实现而定）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：Godot 版本升级前先做回放回归</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">RandomNumberGenerator</code> 在当前 Godot 4 里是确定性的（设 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Seed</code> 后同种子同序列），但引擎内部 RNG 实现<strong>可能在未来的 Godot 版本调整</strong>，不同平台浮点转换也可能带来细微差异。
            如果游戏依赖旧种子复现关卡或回放，升级引擎前用一批金标 seed 跑回归；对稳定性要求极高的项目，直接用自己实现的 PCG32 + 固定 AlgorithmVersion。</p>
        </aside>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：存档要保存的是「seed + state」，不只是 seed</strong><br/>
            如果玩家在生成关卡后又抽了几次掉落再存档，读档时只恢复初始 seed 会从头重放，导致序列错位。
            正确做法：<code class="bg-amber-100 px-1 rounded text-xs font-mono">SaveState()</code> 保存当前 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_rng.State</code>（以及 Seed / 流名 / 算法版本），读档时先按 Seed 初始化再 <code class="bg-amber-100 px-1 rounded text-xs font-mono">RestoreState()</code> 恢复进度。</p>
        </aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          范围映射与取模偏差：modulo bias
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          这是最常见的隐形随机 bug：想生成 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">0..5</code> 的骰子，直接写 <code class="bg-slate-100 text-cyan-700 px-1.5 py-0.5 rounded text-xs font-mono">NextUInt() % 6</code>。
          因为 2^32 = 4294967296 <strong>不能被 6 整除</strong>（余 4），模 6 余 0、1、2、3 各多出 1 个输入值，所以这些结果出现的概率会略高——这就是<strong>取模偏差（modulo bias）</strong>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">随机源范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">目标范围</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">偏差直观程度</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">32 位 % 6</td><td class="px-4 py-2 border border-slate-200">骰子 1~6</td><td class="px-4 py-2 border border-slate-200">约 2.3e-10，几乎察觉不到，但数学上仍有偏</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">32 位 % 100</td><td class="px-4 py-2 border border-slate-200">0~99 百分比</td><td class="px-4 py-2 border border-slate-200">约 2.3e-8，对普通玩法可忽略</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">8 位 % 6</td><td class="px-4 py-2 border border-slate-200">小骰子</td><td class="px-4 py-2 border border-slate-200">0~3 比 4~5 多 1/43 ≈ 2.3%，可被玩家统计出来</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono">低位 % 2（LCG）</td><td class="px-4 py-2 border border-slate-200">硬币</td><td class="px-4 py-2 border border-slate-200">100% 偏差（严格交替）</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两个实用修正方法：<strong>拒绝采样（rejection sampling）</strong>是经典精确解；<strong>Lemire 乘法取高（multiply-high）</strong>是更快、几乎无浪费的现代写法（我们在示例 1 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">NextBounded</code> 里已经用了）。
          下面是两种写法的对比：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="rangeCode" title="UnbiasedRange.cs（两种无偏范围映射）" />
        </div>

        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么拒绝采样是对的</strong>：设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">threshold = 2^32 % bound</code>，只接受 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">x &gt;= threshold</code>。剩下 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">2^32 - threshold</code> 个值能整除 bound，每个余数出现次数完全相同。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么 Lemire 更快</strong>：一次 32×32→64 乘法取高 32 位就得到范围；只有极少数情况（低 32 位小于 bound）才进入拒绝分支，平均几乎不额外消耗随机数。它天然使用全部高位，避开 LCG 低位问题。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>浮点别踩坑</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">(int)(NextFloat() * n)</code> 也有极微小偏差（24 位精度除以 n）；对绝大多数游戏可接受，但精确概率（老虎机、抽卡公示概率）建议用整数无偏映射。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>范围别写反</strong>：所有封装统一用半开区间 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[min, maxExclusive)</code>；骰子 d6 就是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Range(1, 7)</code>。</span></li>
        </ul>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">IRandom</code> 的实现里<strong>一次性</strong>把无偏范围映射做对，所有业务只调用 <code class="bg-emerald-100 px-1 rounded text-xs font-semibold font-mono">Range</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">NextFloat</code>，禁止业务层自己写 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">rng.Next() % n</code>。
            代码评审里搜一下 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">%</code> 与随机数同框出现，就能抓掉大部分偏差隐患。</p>
        </aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">后果</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">正确做法</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">用 Random.Shared 做玩法随机</td><td class="px-4 py-2 border border-slate-200">无法复现、无法联机同步；任何代码改动都会改变结果</td><td class="px-4 py-2 border border-slate-200">使用注入的独立 RNG 实例，按系统 Fork 子流</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">同 seed 但调用顺序不同</td><td class="px-4 py-2 border border-slate-200">多抽一次特效随机、循环遍历顺序变化，后续整条序列错位</td><td class="px-4 py-2 border border-slate-200">固定调用顺序；不同系统用独立子流；把消费顺序写进算法契约</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">多系统共用一个 RNG 流</td><td class="px-4 py-2 border border-slate-200">AI 多抽一次，掉落、暴击、地图全乱；联机难定位谁多抽了</td><td class="px-4 py-2 border border-slate-200">按用途建子流（loot / combat / ai / vfx），子流互不干扰</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Next() % n / 低位取模</td><td class="px-4 py-2 border border-slate-200">modulo bias；LCG 低位还有明显周期规律</td><td class="px-4 py-2 border border-slate-200">拒绝采样或 Lemire 高、位乘法；封装在 Range 内部</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">new Random() / 不设 Seed</td><td class="px-4 py-2 border border-slate-200">默认用时间/系统熵做种，测试和回放随机漂移</td><td class="px-4 py-2 border border-slate-200">显式设置 seed / 使用 FromSeed 工厂方法</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">用 GetHashCode / Guid / DateTime 做种子</td><td class="px-4 py-2 border border-slate-200">跨进程、跨平台不可复现；字符串哈希每进程随机化</td><td class="px-4 py-2 border border-slate-200">固定 FNV-1a 哈希；玩家输入解析为固定格式数字</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">Xorshift 状态全 0 未处理</td><td class="px-4 py-2 border border-slate-200">输出永远是 0，游戏卡死/全零掉落</td><td class="px-4 py-2 border border-slate-200">用 SplitMix64 扩展种子 + 全 0 兜底非零常量</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-xs">把 System.Random / Godot RNG 当作永久稳定合同</td><td class="px-4 py-2 border border-slate-200">升级运行时/引擎后旧种子回放失效</td><td class="px-4 py-2 border border-slate-200">关键玩法用自写 PRNG + 版本号；升级前跑金标种子回归</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「多抽一次随机」是最隐蔽的确定性杀手</strong><br/>
            典型事故：策划在敌人受击时加了一个「暴击火花随机旋转角度」，它顺手调用了战斗 RNG。从那以后，战斗多抽一次，后面所有伤害/掉落序列全部错位——测试发现「同一个 seed 的伤害结果变了」却很难定位。
            规则：<strong>表现层随机（特效/音效/抖动）必须使用独立的 vfx 子流</strong>，绝不接触玩法流；并且任何改变调用次数的改动都要在 PR 里标记、升算法版本并更新快照。</p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>排查「同 seed 结果不一致」时可以给 RNG 加一层调试包装：每次调用记录「调用点（StackTrace 第一帧）+ 参数 + 返回值」，
            对比两次运行的日志，第一处出现差异的调用点就是污染源。正式构建关闭这层日志，只在 Debug 构建保留。</p>
        </aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">算法 / 来源</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">状态 / 周期</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">质量与速度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适用场景</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">LCG</td><td class="px-4 py-2 border border-slate-200 font-mono">4~8 字节 / 可达 2^32~2^64</td><td class="px-4 py-2 border border-slate-200">极快；低位差、高维相关性</td><td class="px-4 py-2 border border-slate-200">教学、简单非关键用途；不要直接用低位</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Xorshift128</td><td class="px-4 py-2 border border-slate-200 font-mono">16 字节 / 2^128 - 1</td><td class="px-4 py-2 border border-slate-200">快；线性、需避开全 0</td><td class="px-4 py-2 border border-slate-200">通用游戏随机；配 SplitMix64 播种</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">PCG32</td><td class="px-4 py-2 border border-slate-200 font-mono">8 字节 / 2^64</td><td class="px-4 py-2 border border-slate-200">快；质量好、支持多 stream</td><td class="px-4 py-2 border border-slate-200">推荐的自写 PRNG 默认选择</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">SplitMix64</td><td class="px-4 py-2 border border-slate-200 font-mono">8 字节 / 2^64</td><td class="px-4 py-2 border border-slate-200">极简、雪崩好；不是密码学安全</td><td class="px-4 py-2 border border-slate-200">给其它 PRNG 播种、派生流、小工具</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">System.Random</td><td class="px-4 py-2 border border-slate-200 font-mono">运行时实现</td><td class="px-4 py-2 border border-slate-200">方便；默认时间种子、跨版本不保证一致</td><td class="px-4 py-2 border border-slate-200">非确定性 UI/表现；确定性玩法慎用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Godot RNG</td><td class="px-4 py-2 border border-slate-200 font-mono">RandomNumberGenerator 实例</td><td class="px-4 py-2 border border-slate-200">方便；设 Seed 后当前版本内可复现</td><td class="px-4 py-2 border border-slate-200">原型、非长期存档玩法；长期回放要记录版本</td></tr>
            </tbody>
          </table>
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Seed 是契约</strong>：记录 seed + 算法版本 + 引擎版本 + 参数；固定十六进制格式；同一 seed 必须能重建同一世界。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>流要隔离</strong>：玩法、掉落、AI、特效各用独立子流（Fork），杜绝「表现层多抽一次把玩法结果带偏」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>范围映射要无偏</strong>：统一封装半开区间 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[min, maxExclusive)</code>，内部用拒绝采样或 Lemire 乘法取高。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>知道你在用什么</strong>：LCG 低位差、Xorshift 怕全 0、PCG 输出置换质量好、SplitMix64 适合打散种子与播种；需要长期稳定就自己封装固定算法。</span></li>
        </ul>
        <p class="text-slate-600 leading-relaxed">
          下一节会把这里的基础用到具体玩法上：<strong>权重随机</strong>——如何按概率表抽取掉落/词条，以及为什么「独立随机累加比较」和「别名法 / 前缀和二分」各有适用场景。
        </p>
      </section>
    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-algo-gen-8-levelgraph'" text="← 上一节：关卡图与可玩性验证" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-algo-rng-2-weighted'" text="下一节：权重随机 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: "sec-1", name: "真随机 vs 伪随机" },
  { id: "sec-2", name: "Seed 的意义" },
  { id: "sec-3", name: "LCG：线性同余" },
  { id: "sec-4", name: "Xorshift 与 SplitMix64" },
  { id: "sec-5", name: "PCG：状态 + 输出置换" },
  { id: "sec-6", name: "自写 PRNG 封装接口" },
  { id: "sec-7", name: "System.Random / Godot RNG 陷阱" },
  { id: "sec-8", name: "取模偏差与范围映射" },
  { id: "sec-9", name: "常见错误" },
  { id: "sec-10", name: "小结" },
]

const prngModelDiagram = `         ┌──────────────────────────────┐
seed ──▶ │ 初始化：state = f(seed)       │
         └──────────────┬───────────────┘
                        ▼
     ┌────────────────────────────────────┐
     │ 重复调用 Next()：                   │
     │   1. 用状态推进函数更新 state        │
     │   2. 用输出函数把 state 映射为随机数   │
     └──────────────┬─────────────────────┘
                    ▼
     输出序列：x1, x2, x3, x4, ...
     性质：同一个 seed + 同一个算法 + 同样的调用次数 → 同一串 xn
     不同 seed → 看起来彼此无关（前提是好的播种混合函数）`

const seedFlowText = `masterSeed = 0x0000000001352576（玩家输入 / 日期 / 存档）
  │
  ├─► Fork("loot")    ──▶ 掉落子流（掉率、品质、词条）
  ├─► Fork("combat")  ──▶ 战斗子流（暴击、闪避、伤害浮动）
  ├─► Fork("ai")      ──▶ AI 子流（巡逻、技能选择）
  └─► Fork("vfx")     ──▶ 表现子流（粒子、音效、抖动，不影响玩法）

Fork(purpose) = PRNG( Mix( masterSeed, StableHash(purpose) ) )
  · StableHash 用 FNV-1a，不能用 string.GetHashCode()（.NET 每进程随机化）
  · 子流从主 seed 派生，与父流已经消费了多少次无关 → 表现层加随机不会带偏玩法`

const lcgFormula = `x(n+1) = (a * x(n) + c) mod m
输出   = x(n+1)（或取高位）

参数示例（m = 2^32）：
  a = 1664525        (a ≡ 1 mod 4)
  c = 1013904223     (奇数，与 2^32 互质)
  x0 = seed

低位问题推导：
  m = 2^32，a、c 均为奇数
  => x(n+1) 的最低位 = (x(n) + 1) mod 2
  => 最低位严格 1, 0, 1, 0, 1, 0 ...
  同理最低 k 位周期只有 2^k`

const lcgCode = `using System;

public sealed class Lcg32
{
    public uint State { get; private set; }
    public Lcg32(uint seed) => State = seed;

    public uint Next()
    {
        State = unchecked(State * 1664525u + 1013904223u); // uint 溢出即 mod 2^32
        return State;
    }

    public uint NextHigh(int bits = 16) => Next() >> (32 - bits);

    // Lemire 无偏映射到 [0, bound)：32x32 -> 64 取高位
    public uint NextBounded(uint bound)
    {
        if (bound == 0) throw new ArgumentOutOfRangeException(nameof(bound));
        ulong product = (ulong)Next() * bound;
        uint low = (uint)product;
        if (low < bound)
        {
            uint threshold = unchecked(0u - bound) % bound;
            while (low < threshold)
            {
                product = (ulong)Next() * bound;
                low = (uint)product;
            }
        }
        return (uint)(product >> 32);
    }
}

public static class Program
{
    public static void Main()
    {
        var rng = new Lcg32(42);
        Console.WriteLine("LCG32 seed=42:");
        for (int i = 1; i <= 8; i++)
        {
            uint value = rng.Next();
            Console.WriteLine($"  #{i}: value={value,10} hex=0x{value:x8} lowbit={value & 1}");
        }

        var bounded = new Lcg32(42);
        Console.Write("NextBounded(100) x8:");
        for (int i = 0; i < 8; i++) Console.Write($" {bounded.NextBounded(100)}");
        Console.WriteLine();

        var dice = new Lcg32(42);
        Console.Write("Next() % 6 x12:");
        for (int i = 0; i < 12; i++) Console.Write($" {dice.Next() % 6}");
        Console.WriteLine();
    }
}`

const lcgOutput = `LCG32 seed=42:
  #1: value=1083814273 hex=0x4099b181 lowbit=1
  #2: value= 378494188 hex=0x168f5cec lowbit=0
  #3: value=2479403867 hex=0x93c8b35b lowbit=1
  #4: value= 955863294 hex=0x38f950fe lowbit=0
  #5: value=1613448261 hex=0x602b4445 lowbit=1
  #6: value= 110225632 hex=0x0691e8e0 lowbit=0
  #7: value=1921058495 hex=0x728106bf lowbit=1
  #8: value= 508781842 hex=0x1e536512 lowbit=0
NextBounded(100) x8: 25 8 57 22 37 2 44 11
Next() % 6 x12: 1 4 5 0 3 4 5 4 5 2 1 2   ← 低位规律被模运算放大`

const xorshiftFormula = `Xorshift128（Marsaglia）：状态 = (x, y, z, w) 四个 32 位字

t = x ^ (x << 11)
x = y ; y = z ; z = w
w = w ^ (w >> 19) ^ t ^ (t >> 8)
输出 = w

要点：
  · 只有移位、异或，没有乘法/取模 → 极快
  · 状态全 0 时永远输出 0 → 必须保证非全 0（初始化兜底）
  · 周期 2^128 - 1（状态非 0 时）
  · 常用 SplitMix64 把 64 位 seed 扩成 4 个 32 位状态

SplitMix64（播种 / 终结器）：
  state += 0x9E3779B97F4A7C15
  z = state
  z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9
  z = (z ^ (z >> 27)) * 0x94D049BB133111EB
  return z ^ (z >> 31)`

const xorshiftCode = `using System;

public sealed class Xorshift128
{
    private uint _x, _y, _z, _w;

    public Xorshift128(ulong seed)
    {
        // 用 SplitMix64 把 64 位种子扩成 4 个 32 位状态，避免零/弱种子
        ulong s = seed;
        _x = (uint)(SplitMix64.Next(ref s) >> 32);
        _y = (uint)(SplitMix64.Next(ref s) >> 32);
        _z = (uint)(SplitMix64.Next(ref s) >> 32);
        _w = (uint)(SplitMix64.Next(ref s) >> 32);
        if ((_x | _y | _z | _w) == 0u) _x = 0x9E3779B9u; // 全 0 是吸收态
    }

    public uint Next()
    {
        uint t = _x ^ (_x << 11);
        _x = _y;
        _y = _z;
        _z = _w;
        _w = _w ^ (_w >> 19) ^ t ^ (t >> 8);
        return _w;
    }

    public double NextDouble() => (Next() >> 8) * (1.0 / 16777216.0); // 24 位精度
}

public static class SplitMix64
{
    public static ulong Next(ref ulong state)
    {
        unchecked
        {
            ulong z = (state += 0x9E3779B97F4A7C15UL);
            z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9UL;
            z = (z ^ (z >> 27)) * 0x94D049BB133111EBUL;
            return z ^ (z >> 31);
        }
    }
}

public static class Program
{
    public static void Main()
    {
        var rng = new Xorshift128(42);
        Console.WriteLine("Xorshift128 seed=42:");
        for (int i = 1; i <= 8; i++)
            Console.WriteLine($"  #{i}: 0x{rng.Next():x8}");

        var dbl = new Xorshift128(42);
        Console.WriteLine($"NextDouble(42) = {dbl.NextDouble():0.000000}");
    }
}`

const xorshiftOutput = `Xorshift128 seed=42:
  #1: 0x5c5eaed8
  #2: 0x0bff281b
  #3: 0xdf439eec
  #4: 0x60ef8fe2
  #5: 0xc96ec549
  #6: 0x3b23938f
  #7: 0xf854def9
  #8: 0xe4d8ce8e
NextDouble(42) = 0.360820`

const pcgFormula = `状态推进（64 位 LCG，inc 必须为奇数）：
  old   = state
  state = old * 6364136223846793005 + inc
  inc   = (stream << 1) | 1

输出置换 XSH-RR（把 old 变成 32 位输出）：
  xorshifted = (uint)(((old >> 18) ^ old) >> 27)
  rot        = (int)(old >> 59)            // 0..31
  output     = rotr32(xorshifted, rot)      // 循环右移 rot 位

播种（标准做法，预热两次）：
  state = 0
  NextUInt()
  state += seed
  NextUInt()

特点：周期 2^64；同一 seed 配不同 stream 得到独立序列；输出经过置换，低位质量好`

const pcgCode = `using System;

public sealed class Pcg32
{
    private ulong _state;
    private readonly ulong _inc; // 必须为奇数，决定随机流
    public ulong State { get => _state; set => _state = value; } // 快照 / 读档

    public Pcg32(ulong seed, ulong stream = 0xDA3E39CB94B95BDBUL)
    {
        _inc = (stream << 1) | 1UL;
        _state = 0;
        NextUInt();
        _state += seed;
        NextUInt();
    }

    public uint NextUInt()
    {
        ulong old = _state;
        unchecked { _state = old * 6364136223846793005UL + _inc; }
        // 输出置换 XSH-RR：先异或右移，再按状态高位旋转
        uint xorshifted = (uint)(((old >> 18) ^ old) >> 27);
        int rot = (int)(old >> 59);
        return (xorshifted >> rot) | (xorshifted << ((-rot) & 31));
    }

    public ulong NextUInt64() => ((ulong)NextUInt() << 32) | NextUInt();

    // Lemire 无偏映射到 [0, bound)
    public uint NextBounded(uint bound)
    {
        if (bound == 0) throw new ArgumentOutOfRangeException(nameof(bound));
        ulong product = (ulong)NextUInt() * bound;
        uint low = (uint)product;
        if (low < bound)
        {
            uint threshold = unchecked(0u - bound) % bound;
            while (low < threshold)
            {
                product = (ulong)NextUInt() * bound;
                low = (uint)product;
            }
        }
        return (uint)(product >> 32);
    }

    public double NextDouble() => (NextUInt() >> 8) * (1.0 / 16777216.0);
}

public static class Program
{
    public static void Main()
    {
        var rng = new Pcg32(42);
        Console.WriteLine("PCG32 seed=42:");
        for (int i = 1; i <= 8; i++)
            Console.WriteLine($"  #{i}: 0x{rng.NextUInt():x8}");

        var bounded = new Pcg32(42);
        Console.Write("NextBounded(100) x8:");
        for (int i = 0; i < 8; i++) Console.Write($" {bounded.NextBounded(100)}");
        Console.WriteLine();

        // 相同种子 + 不同 stream：两条互不干扰的独立序列
        var stream1 = new Pcg32(42, stream: 1);
        var stream2 = new Pcg32(42, stream: 2);
        Console.WriteLine($"stream1=0x{stream1.NextUInt():x8} stream2=0x{stream2.NextUInt():x8}");
    }
}`

const pcgOutput = `PCG32 seed=42:
  #1: 0x713066ea
  #2: 0x3c7a0d56
  #3: 0xf424216a
  #4: 0x25c89145
  #5: 0x43e7ef3e
  #6: 0x90cff60c
  #7: 0x52320591
  #8: 0x53dfbcb8
NextBounded(100) x8: 44 23 95 14 26 56 32 32
stream1=0x4df1ccf9 stream2=0xff85ecc9   ← 同 seed 不同 stream，序列独立`

const interfaceCode = `using System;

public interface IRandom
{
    string AlgorithmTag { get; }                  // 例如 "pcg32-2026.1"
    uint NextUInt();                              // 原始 32 位输出
    double NextFloat();                           // [0, 1)
    int Range(int minInclusive, int maxExclusive); // 半开区间，内部无偏映射
    IRandom Fork(string purpose);                 // 按用途派生子流
    (ulong seed, ulong state) Snapshot();         // 存档 / 回放
    void Restore(ulong state);
}

// 把示例 3 的 Pcg32 适配成接口（SplitMix64 用示例 2 的）
public sealed class PcgRandom : IRandom
{
    private readonly Pcg32 _rng;
    private readonly ulong _seed;
    public string AlgorithmTag => "pcg32-2026.1";
    public PcgRandom(ulong seed) { _seed = seed; _rng = new Pcg32(seed); }

    public uint NextUInt() => _rng.NextUInt();
    public double NextFloat() => _rng.NextDouble();
    public int Range(int minInclusive, int maxExclusive)
    {
        if (maxExclusive <= minInclusive) throw new ArgumentOutOfRangeException(nameof(maxExclusive));
        uint span = (uint)(maxExclusive - minInclusive);
        return minInclusive + (int)_rng.NextBounded(span);
    }
    public IRandom Fork(string purpose) => new PcgRandom(Mix(_seed, StableHash(purpose)));
    public (ulong seed, ulong state) Snapshot() => (_seed, _rng.State);
    public void Restore(ulong state) => _rng.State = state;

    private static ulong StableHash(string text) // FNV-1a 64
    {
        ulong h = 14695981039346656037UL;
        foreach (char c in text) { h ^= c; h = unchecked(h * 1099511628211UL); }
        return h;
    }
    private static ulong Mix(ulong seed, ulong salt)
    {
        ulong s = unchecked(seed ^ salt);
        return SplitMix64.Next(ref s);
    }
}

public static class RandomExtensions
{
    public static bool Chance(this IRandom rng, double probability) => rng.NextFloat() < probability;
    public static bool NextBool(this IRandom rng) => (rng.NextUInt() & 1u) != 0;
}`

const godotRngCode = `using System;
using Godot;

public sealed class SeededRandom
{
    private readonly RandomNumberGenerator _rng;
    public ulong Seed { get; }

    private SeededRandom(ulong seed)
    {
        Seed = seed;
        _rng = new RandomNumberGenerator();
        _rng.Seed = seed; // 不显式设种子就会用时间/随机数做种
    }

    public static SeededRandom FromSeed(ulong seed) => new SeededRandom(seed);

    // 按用途派生独立流：与父流已抽了多少次无关
    public SeededRandom Fork(string purpose) => new SeededRandom(Mix(Seed, StableHash(purpose)));

    // Godot 的 RandiRange 是闭区间 [from, to]；封装成半开 [min, maxExclusive)
    public int Range(int minInclusive, int maxExclusive)
    {
        if (maxExclusive <= minInclusive) throw new ArgumentOutOfRangeException(nameof(maxExclusive));
        return _rng.RandiRange(minInclusive, maxExclusive - 1);
    }

    public uint NextUInt() => _rng.Randi();
    public float NextFloat() => _rng.Randf(); // [0, 1]
    public float RangeFloat(float min, float max) => _rng.RandfRange(min, max);
    public bool Chance(float probability) => _rng.Randf() < probability;

    public ulong SaveState() => _rng.State;
    public void RestoreState(ulong state) => _rng.State = state;

    // FNV-1a 64：稳定字符串哈希（不要用 string.GetHashCode）
    private static ulong StableHash(string text)
    {
        ulong hash = 14695981039346656037UL;
        foreach (char c in text) { hash ^= c; hash = unchecked(hash * 1099511628211UL); }
        return hash;
    }

    private static ulong Mix(ulong seed, ulong salt)
    {
        ulong z = unchecked(seed + salt + 0x9E3779B97F4A7C15UL);
        z = unchecked((z ^ (z >> 30)) * 0xBF58476D1CE4E5B9UL);
        z = unchecked((z ^ (z >> 27)) * 0x94D049BB133111EBUL);
        return z ^ (z >> 31);
    }
}

public partial class RngDemo : Node
{
    public override void _Ready()
    {
        var loot = SeededRandom.FromSeed(20260214);
        var combat = loot.Fork("combat");
        var drops = loot.Fork("loot");

        GD.Print($"loot seed=0x{loot.Seed:x16}");
        GD.Print($"drop rolls: {drops.Range(0, 100)}, {drops.Range(0, 100)}, {drops.Range(0, 100)}");
        GD.Print($"attack rolls: {combat.Range(1, 7)}, {combat.Range(1, 7)}");

        // 同种子重建：结果一致
        var replay = SeededRandom.FromSeed(20260214).Fork("loot");
        GD.Print($"replay first drop: {replay.Range(0, 100)}");

        // 存档快照：保存状态后可完整恢复序列
        ulong snapshot = drops.SaveState();
        int before = drops.Range(0, 100);
        drops.RestoreState(snapshot);
        int after = drops.Range(0, 100);
        GD.Print($"state restore ok: {before == after}");
    }
}`

const godotRngOutput = `loot seed=0x0000000001352576
drop rolls: 28, 99, 6
attack rolls: 1, 4
replay first drop: 28
state restore ok: True

# 说明：具体数值由 Godot 当前版本的 RandomNumberGenerator 内部实现决定；
# 结构上必然成立：replay first drop == 第一次 drop roll，state restore ok == True。`

const rangeCode = `using System;

public static class UnbiasedRange
{
    // 写法 A：经典拒绝采样（精确、直观，最坏情况可能多抽几次）
    public static uint RangeByRejection(Func<uint> nextUInt, uint bound)
    {
        if (bound == 0) throw new ArgumentOutOfRangeException(nameof(bound));
        uint threshold = unchecked(0u - bound) % bound; // 2^32 % bound
        while (true)
        {
            uint x = nextUInt();
            if (x >= threshold) return x % bound;       // 拒绝掉顶部不完整的一段
        }
    }

    // 写法 B：Lemire 乘法取高（一次乘法 + 极低概率的拒绝分支，推荐）
    public static uint RangeByMultiplyHigh(Func<uint> nextUInt, uint bound)
    {
        if (bound == 0) throw new ArgumentOutOfRangeException(nameof(bound));
        ulong product = (ulong)nextUInt() * bound;
        uint low = (uint)product;
        if (low < bound)
        {
            uint threshold = unchecked(0u - bound) % bound;
            while (low < threshold)
            {
                product = (ulong)nextUInt() * bound;
                low = (uint)product;
            }
        }
        return (uint)(product >> 32);
    }
}

// 用法示例（把随机源函数传进去，方便单测）
// var rng = new Pcg32(42);
// uint dice = UnbiasedRange.RangeByMultiplyHigh(rng.NextUInt, 6) + 1; // 1..6 均匀`

</script>

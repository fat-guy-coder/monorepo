<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">🎲 随机数与噪声</h1>
          <p class="text-sm text-slate-500 mt-1">randf / randi / 可复现随机 / 概率表 / FastNoiseLite</p>
        </div>
        <div class="flex items-center gap-3">
          <EditorLink file-path="apps/game/blitz/scripts/game/loot_table.gd" label="📝 loot_table.gd" :is-admin="userStore.isAdmin" />
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 7-6</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🎯</span>
          为什么游戏离不开随机数
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          伤害浮动、暴击、掉落、敌人巡逻路线、地砖纹理、镜头抖动、程序化背景——全都需要「不可预测但可控」的数值。
          难点不在「生成一个随机数」，而在<strong>让随机的结果符合设计意图</strong>：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>分布要对</strong>：稀有物品 1%、普通物品 30%，不能变成各 15%。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>边界要对</strong>：<code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">randf()</code> 返回的是 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">[0, 1)</code>，不是 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">[0, 1]</code>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>可测试</strong>：概率逻辑不能只能靠「跑一万次看统计」，要能把随机数当参数传进去逐段断言。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>可复现</strong>：复现 bug、重放录像、地图种子，都需要同一个 Seed 出同一串数。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          GDScript 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">randf()</code> ≈ JS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random()</code>；
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">randi_range(a, b)</code> ≈ 自己封装的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.floor(Math.random() * (b - a + 1)) + a</code>。
          区别是 Godot 把范围、洗牌、随机取元素都做成了内置 API，不用手写边界。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          对应 Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">math/rand</code>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Float64()</code> / <code class="bg-teal-100 px-1 rounded text-xs font-mono">rand.Intn(n)</code>。
          和 Go 一样，<strong>不要用随机数做安全决策</strong>（密码、令牌）—— 游戏掉落用伪随机就够了，安全场景要用加密级随机。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>
          全局随机 API 速查
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          Godot 4 提供一组全局函数，直接调用即可。全局随机数生成器在<strong>每次启动时自动随机播种</strong>，
          所以通常不需要再手动 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">randomize()</code>。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">API</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">范围 / 返回</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型用途</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border font-mono text-xs">randf()</td><td class="px-4 py-2 border font-mono text-xs">[0.0, 1.0)</td><td class="px-4 py-2 border">概率判断、插值系数</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">randf_range(a, b)</td><td class="px-4 py-2 border font-mono text-xs">[a, b]</td><td class="px-4 py-2 border">伤害浮动、抖动偏移</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">randi()</td><td class="px-4 py-2 border font-mono text-xs">32 位无符号整数</td><td class="px-4 py-2 border">随机哈希、装饰变化</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">randi_range(a, b)</td><td class="px-4 py-2 border font-mono text-xs">[a, b] 闭区间</td><td class="px-4 py-2 border">随机数量、随机索引</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">array.pick_random()</td><td class="px-4 py-2 border font-mono text-xs">数组元素 / null</td><td class="px-4 py-2 border">等概率抽一件</td></tr>
              <tr><td class="px-4 py-2 border font-mono text-xs">array.shuffle()</td><td class="px-4 py-2 border font-mono text-xs">原地打乱</td><td class="px-4 py-2 border">洗牌、随机顺序</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4"><Code language="gdscript" :code="basicCode" title="rng_basics.gd" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          <code class="bg-blue-100 px-1 rounded text-xs font-mono">pick_random()</code> 对空数组返回 <code class="bg-blue-100 px-1 rounded text-xs font-mono">null</code>；
          <code class="bg-blue-100 px-1 rounded text-xs font-mono">shuffle()</code> 会直接修改原数组。两者都不是「返回新数组」的纯函数，用在共享数据上要小心。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>
          可复现随机：RandomNumberGenerator
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          全局随机适合「每次玩都不一样」。但地图生成、录像回放、自检需要<strong>同一个 Seed 出同一串数</strong>——
          这时用独立的 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">RandomNumberGenerator</code>，不要动全局。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="seededCode" title="seeded_rng.gd" /></div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          Seed 就像一副<strong>洗好的扑克牌</strong>：同一副牌（同一个 Seed）按同样顺序发，结果永远一样；
          换一副牌（换 Seed）就得到另一局。程序里的「随机」其实是<strong>看起来乱、实际确定的数列</strong>。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          不要在每帧或每次调用前重设 Seed。种子一样、调用次序一样，得到的会是<strong>同一串数</strong>——
          「每帧 seed(time)」在快速帧里甚至会因为时间精度不够而连续重复。
          设一次 Seed，然后连续取值。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>
          概率表：一次随机数决定结果
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          这是游戏里最容易写错、也最值得写对的一段。假设掉落表是「35% 灵石、30% 灵芝、什么都不掉 35%」。
          <strong>错误写法</strong>是每个条目各抽一次：
        </p>
        <div class="mb-4"><Code language="gdscript" :code="wrongRollCode" title="❌ 每件独立抽奖 — 一只怪可能掉三件" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          三次独立抽奖的期望件数是 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">0.35 + 0.30</code> 件，
          而且可能同时掉两件——概率表从「掉落分布」变成了「每件各有一份抽奖」，总量失控。
          <strong>正确写法</strong>是把区间首尾相接，用同一个随机数做<strong>累减</strong>：
        </p>
        <div class="mb-4"><Code language="gdscript" :code="cumulativeCode" title="✅ 累减区间 — 一次随机数只落在一个区间" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          一次 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">randf()</code> 落在
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">[0, 0.35)</code> 就掉灵石，
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">[0.35, 0.65)</code> 掉灵芝，
          其余什么都不掉。所有区间互斥且覆盖完整分布。
        </p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          累减区间 ≈ 在一条长度为 1 的进度条上切段，然后拿 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Math.random() * 100</code>
          看落在哪个色块里。区别是这里不乘 100、不取整，直接拿 [0,1) 的小数减——少一次乘除，也少一次边界取整的坑。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          累减区间 ≈ Go 里按权重累加后二分查找（<code class="bg-teal-100 px-1 rounded text-xs font-mono">sort.Search</code>）。
          条目少时线性扫就够；条目上千时再换成前缀和 + 二分。Blitz 的掉落表每类只有 2~3 条，线性扫最直观。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">4</span>
          FastNoiseLite：连续而平滑的随机
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">randf()</code> 相邻两帧毫无关系，
          适合掉落；但地形高度、云层、火焰扰动需要<strong>相邻输入得到相邻输出</strong>——这就是噪声。
          Godot 内置 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">FastNoiseLite</code>。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="noiseCode" title="noise_terrain.gd" /></div>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          纯随机像<strong>收音机的雪花噪点</strong>，每个点都乱；噪声像<strong>连绵的山脉</strong>，
          走一步高度只变一点。把噪声采样点放大（调低 frequency），山就变得更平缓。
          </p>
        </aside>
      </section>

      <!-- 6 实战 -->
      <section id="sec-blitz" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100 border-l-4 border-l-blue-400">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>
          实战：Blitz 的掉落表与可测随机
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          Blitz v1.1 的 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">LootTable</code>
          就是「累减区间」的落地版：表按敌人类型分组，每组 2~3 条，概率总和压到 0.55~0.75，
          主要物品供给仍然交给宝箱（必掉会让玩家开始刷怪，而不是继续探索）。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzLootCode" title="apps/game/blitz/scripts/game/loot_table.gd（精简）" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          注意 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">roll_with(enemy_type, r)</code>：
          它把随机数当作<strong>参数</strong>，而不是在函数内部直接调 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">randf()</code>。
          自检因此可以逐段断言边界，而不需要跑一万次统计：
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzTestCode" title="smoke_test.gd — 概率边界断言（精简）" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          「随机逻辑」和「随机源」分开。<code class="bg-emerald-100 px-1 rounded text-xs font-mono">roll()</code> 负责在游戏里取随机数，
          <code class="bg-emerald-100 px-1 rounded text-xs font-mono">roll_with(r)</code> 负责纯逻辑。前者只有一行，后者 100% 可测。
          </p>
        </aside>
      </section>

      <!-- 7 常见错误 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>
          常见错误
        </h2>
        <div class="mb-4"><Code language="gdscript" :code="pitfallsCode" title="rng_pitfalls.gd" /></div>
        <div class="space-y-3">
          <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 坑 1：把 1.0 当成可能值。</strong>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">randf()</code> 永远小于 1.0。
            写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">if r &lt;= 0.35</code> 和 <code class="bg-amber-100 px-1 rounded text-xs font-mono">r &lt; 0.35</code>
            对结果几乎没差别，但做<strong>区间边界断言</strong>时会差一条用例。统一用「左闭右开」。
            </p>
          </aside>
          <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 坑 2：概率总和超过 1。</strong>
            表里 chance 加起来 1.2 时，排在最后的条目<strong>永远抽不到</strong>，而且不会报错。
            Blitz 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">problems()</code> 专门校验这一条，
            改表的人会在自检里立刻看到红。
            </p>
          </aside>
          <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 坑 3：用时间当 Seed。</strong>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">seed(Time.get_ticks_msec())</code> 在同一毫秒内会得到同一串数；
            而且每帧重设 Seed 会让随机变成周期性重复。要复现就用固定 Seed，不复现就交给全局 RNG。
            </p>
          </aside>
        </div>
      </section>

      <!-- 8 小结 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong><code class="bg-slate-100 px-1 rounded text-xs">randf()</code> 返回 [0, 1)</strong>，<code class="bg-slate-100 px-1 rounded text-xs">randi_range(a, b)</code> 是闭区间。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>概率表用累减区间</strong>：一次随机数决定唯一结果，杜绝「一只怪掉三件」。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>随机数当参数传</strong>：<code class="bg-slate-100 px-1 rounded text-xs">roll_with(r)</code> 让概率逻辑可逐段断言。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>可复现用 RandomNumberGenerator</strong> + 固定 Seed；不要每帧重设 Seed。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>连续平滑用 FastNoiseLite</strong>，离散事件用 <code class="bg-slate-100 px-1 rounded text-xs">randf()</code>——两者别混。</span></li>
        </ul>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <RouterLink to="/GameProduction/GotDot/godot-stage-7-gdscript-advanced/godot-7-5-timers-delays" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：计时器与延迟</RouterLink>
        <RouterLink to="/GameProduction/GotDot/godot-stage-7-gdscript-advanced/godot-7-7-object-pooling" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：对象池 →</RouterLink>
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, EditorLink } from 'components'
import { RouterLink } from 'vue-router'
import { useUserStore } from '@/stores/userProfle'

const userStore = useUserStore()

const navList = [
  { id: "sec-1", name: "为什么需要随机" },
  { id: "sec-2", name: "全局随机 API" },
  { id: "sec-3", name: "可复现随机" },
  { id: "sec-4", name: "概率表" },
  { id: "sec-5", name: "FastNoiseLite" },
  { id: "sec-blitz", name: "🕹️ Blitz 实战" },
  { id: "sec-6", name: "常见错误" },
  { id: "sec-7", name: "小结" },
]

const basicCode = `# 浮点：概率判断
var r: float = randf()              # [0.0, 1.0)
if r < 0.3:
    print("30% 概率命中")           # 输出: 约三成情况

# 浮点区间：伤害浮动
var damage: float = 10.0 * randf_range(0.9, 1.1)   # [9.0, 11.0]

# 整数：闭区间
var roll: int = randi_range(1, 6)   # 1~6，含 6
print("骰子: %d" % roll)            # 输出: 骰子: 3（示例）

# 从数组等概率取
var loot: Array[String] = ["herb", "ore", "pill"]
var one: String = loot.pick_random()  # 三选一
loot.shuffle()                        # 原地打乱

# 空数组：pick_random() 返回 null
var empty: Array[String] = []
print(empty.pick_random())            # 输出: <null>`

const seededCode = `## 独立随机源：不影响全局，也可复现
var rng: RandomNumberGenerator = RandomNumberGenerator.new()

func _ready() -> void:
    rng.seed = 20261123              # 同一个 Seed → 同一串数
    print(rng.randf())               # 输出: 每次启动都相同的 0.xxxxx
    print(rng.randi_range(1, 100))   # 输出: 每次启动都相同的整数

## 存档 / 回放：可以把 state 存下来
var saved_state: int = rng.state
rng.state = saved_state              # 从上次的位置继续

## ⚠️ 不要这样：每帧重设
func _process(_delta: float) -> void:
    # rng.seed = 20261123            # 每帧重设 = 每帧拿到同一个数
    pass`

const wrongRollCode = `## ❌ 每件独立抽奖：可能同时掉多件
func roll_wrong() -> Array[StringName]:
    var out: Array[StringName] = []
    if randf() < 0.35:
        out.append(&"ore")
    if randf() < 0.30:
        out.append(&"herb")
    return out
## 结果：一只怪可能掉 0~2 件，期望件数 = 0.65
## 如果表里有 5 件，期望件数会继续叠加 —— 总量失控`

const cumulativeCode = `## ✅ 累减区间：一次随机数只落在一个区间
const TABLE: Array[Dictionary] = [
    { id = &"ore",  chance = 0.35 },
    { id = &"herb", chance = 0.30 },
    # 剩下的 0.35 = 什么都不掉
]

func roll() -> StringName:
    return roll_with(randf())

## r ∈ [0, 1)：把区间首尾相接，依次减
func roll_with(r: float) -> StringName:
    var left: float = clampf(r, 0.0, 0.999999)
    for e: Dictionary in TABLE:
        left -= float(e.chance)
        if left < 0.0:
            return e.id
    return &""

## 边界：0.00~0.34 → ore；0.35~0.64 → herb；0.65~0.99 → 空`

const noiseCode = `## 连续的「随机」：相邻坐标得到相邻高度
var noise: FastNoiseLite = FastNoiseLite.new()

func _ready() -> void:
    noise.seed = 1337
    noise.noise_type = FastNoiseLite.TYPE_PERLIN
    noise.frequency = 0.01          # 越小越平缓

func height_at(x: float, y: float) -> float:
    var n: float = noise.get_noise_2d(x, y)   # 约 [-1, 1]
    return n * 40.0                            # 映射成 ±40 像素

## 画一条起伏的地面：相邻采样点高度连续变化
func _draw() -> void:
    for i: int in range(0, 640, 4):
        var y: float = height_at(float(i), 0.0)
        draw_circle(Vector2(i, y), 1.5, Color(0.4, 0.7, 1.0))`

const blitzLootCode = `## Blitz: 每类敌人一张掉落表（顺序 = 抽奖优先级）
const TABLE: Dictionary = {
    BlitzEnemy.Type.PATROL: [
        { id = &"ore",  chance = 0.35 },
        { id = &"herb", chance = 0.30 },
    ],
    BlitzEnemy.Type.CHASER: [
        { id = &"herb", chance = 0.35 },
        { id = &"pill", chance = 0.30 },
        { id = &"ore",  chance = 0.25 },
    ],
    BlitzEnemy.Type.STATIONARY: [
        { id = &"ore", chance = 0.50 },
    ],
}

## 不可格挡精英额外必掉一件残卷
const ELITE_BONUS: StringName = &"scroll"

## 游戏里用：取一个全局随机数
static func roll(enemy_type: int) -> StringName:
    return roll_with(enemy_type, randf())

## 自检用：随机数由调用方传入 —— 概率表因此可逐段断言
static func roll_with(enemy_type: int, r: float) -> StringName:
    var entries: Array = TABLE.get(enemy_type, [])
    var left: float = clampf(r, 0.0, 0.999999)
    for e: Dictionary in entries:
        left -= float(e.chance)
        if left < 0.0:
            return e.id
    return &""`

const blitzTestCode = `## 不用跑一万次：直接喂边界值
func _check_loot_table() -> void:
    # PATROL: ore 0~0.35, herb 0.35~0.65, 之后空
    assert(LootTable.roll_with(BlitzEnemy.Type.PATROL, 0.00) == &"ore")
    assert(LootTable.roll_with(BlitzEnemy.Type.PATROL, 0.34) == &"ore")
    assert(LootTable.roll_with(BlitzEnemy.Type.PATROL, 0.36) == &"herb")
    assert(LootTable.roll_with(BlitzEnemy.Type.PATROL, 0.70) == &"")

    # CHASER: herb 0~0.35, pill 0.35~0.65, ore 0.65~0.90
    assert(LootTable.roll_with(BlitzEnemy.Type.CHASER, 0.36) == &"pill")

    # 未知类型：没有表 → 空
    assert(LootTable.roll_with(9999, 0.1) == &"")

    # 表结构自洽：id 存在、chance ∈ (0,1]、总和 ≤ 1
    assert(LootTable.problems().is_empty())`

const pitfallsCode = `## ❌ 1. 误以为 randf() 能返回 1.0
if randf() <= 1.0:          # 永远为真，这一行等于没写
    pass

## ❌ 2. 概率总和 > 1：最后的条目永远抽不到
const BAD_TABLE: Array[Dictionary] = [
    { id = &"a", chance = 0.7 },
    { id = &"b", chance = 0.7 },   # 0.7 + 0.7 > 1 → b 永远抽不到
]

## ❌ 3. 每帧重设 Seed：随机退化成常数
func _process(_delta: float) -> void:
    seed(12345)                 # 每次调用都从同一串数的开头取
    var r: float = randf()      # 永远得到同一个值

## ✅ 4. 需要可复现时：设一次 Seed，然后连续取值
func _ready() -> void:
    seed(12345)
    for i: int in 3:
        print(randf())          # 输出: 三个确定但看起来随机的数`
</script>

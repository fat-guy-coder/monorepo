<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">数组与字典</h1>
          <p class="text-sm text-slate-500 mt-1">GDScript 的核心集合类型——Array 与 Dictionary</p>
        </div>
        <div class="flex items-center gap-3">
          <EditorLink file-path="apps/game/blitz/scripts/main.gd" label="📝 main.gd" :is-admin="userStore.isAdmin" />
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 1-4</span>
        </div>
      </div>
    </header>
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📦</span>概述</h2>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 三语对照：</strong> TS: <code class="bg-purple-100 px-1 rounded text-xs font-mono">let a: number[] = [1,2]</code> | Python: <code class="bg-purple-100 px-1 rounded text-xs font-mono">a: list[int] = [1,2]</code> | GDScript: <code class="bg-purple-100 px-1 rounded text-xs font-mono">var a: Array[int] = [1,2]</code><br/>TS: <code class="bg-purple-100 px-1 rounded text-xs font-mono">Record&lt;S,n&gt;</code> | Python: <code class="bg-purple-100 px-1 rounded text-xs font-mono">dict[str,int]</code> | GDScript: <code class="bg-purple-100 px-1 rounded text-xs font-mono">var d: Dictionary = {"{}"}</code></p>
        </aside>
        <p class="text-slate-600 leading-relaxed">Array（数组）和 Dictionary（字典）是游戏里出现频率最高的两种数据结构——敌人的列表、平台的配置、道具的背包、技能的字典。GDScript 的数组接口几乎和 JS 一样（filter/map/reduce），字典和 Python 一样灵活（键类型不限）。</p>
      </section>

      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>Array（数组）</h2>
        <div class="mb-4"><Code language="gdscript" :code="arrayCode" title="array.gd" /></div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">方法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">说明</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">TS 对应</th>
              </tr>
            </thead>
            <tbody class="text-slate-600 font-mono text-xs">
              <tr><td class="px-4 py-2 border">append(v)</td><td class="px-4 py-2 border">末尾追加</td><td class="px-4 py-2 border">push(v)</td></tr>
              <tr><td class="px-4 py-2 border">pop_back()</td><td class="px-4 py-2 border">移除末尾</td><td class="px-4 py-2 border">pop()</td></tr>
              <tr><td class="px-4 py-2 border">insert(i,v)</td><td class="px-4 py-2 border">索引 i 插入</td><td class="px-4 py-2 border">splice(i,0,v)</td></tr>
              <tr><td class="px-4 py-2 border">remove_at(i)</td><td class="px-4 py-2 border">移除索引 i</td><td class="px-4 py-2 border">splice(i,1)</td></tr>
              <tr><td class="px-4 py-2 border">find(v)</td><td class="px-4 py-2 border">查找索引</td><td class="px-4 py-2 border">indexOf(v)</td></tr>
              <tr><td class="px-4 py-2 border">has(v)</td><td class="px-4 py-2 border">是否包含</td><td class="px-4 py-2 border">includes(v)</td></tr>
              <tr><td class="px-4 py-2 border">size()</td><td class="px-4 py-2 border">长度</td><td class="px-4 py-2 border">length</td></tr>
              <tr><td class="px-4 py-2 border">filter(func)</td><td class="px-4 py-2 border">过滤</td><td class="px-4 py-2 border">filter(func)</td></tr>
              <tr><td class="px-4 py-2 border">map(func)</td><td class="px-4 py-2 border">映射</td><td class="px-4 py-2 border">map(func)</td></tr>
              <tr><td class="px-4 py-2 border">reduce(func,init)</td><td class="px-4 py-2 border">归约</td><td class="px-4 py-2 border">reduce(func,init)</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 好消息：</strong>Array 有 filter/map/reduce——和 JS 的函数式编程体验几乎一样。比 Python 的 list comprehension 更接近前端习惯。</p>
        </aside>
      </section>

      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>Dictionary（字典）</h2>
        <div class="mb-4"><Code language="gdscript" :code="dictCode" title="dictionary.gd" /></div>
      </section>

      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>Packed 数组</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">元素类型固定时用 Packed 数组可大幅降低内存。常用于顶点数据、网络传输。</p>
        <div class="mb-4"><Code language="gdscript" :code="packedCode" title="packed_array.gd" /></div>
      </section>

      <!-- 🕹️ 实战：Blitz -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>实战：Blitz 用集合组织关卡与战斗</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">Blitz 的关卡数据、掉落表、行囊计数全部靠 Array / Dictionary——<strong>整个「加一张图 / 加一件掉落 / 加一格背包」都只是往表里加一行</strong>：</p>
        <div class="mb-4"><Code language="gdscript" :code="blitzCollectionsCode" title="room_catalog.gd / loot_table.gd / inventory.gd（精简）" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          注意 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">TABLE.get(enemy_type, [])</code>：
          表里没有这类敌人时返回<strong>空数组</strong>而不是崩溃。掉落流程随后遍历空数组，自然落到「什么都不掉」——
          一个缺省值就把「新增敌人类型还没配掉落」变成了合法状态。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzLootDocCode" title="加内容 = 加一行数据" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ v1.7 + v1.8 实战补充：</strong>装备也没有另起一套系统 ——
          武器就是 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">ItemDB.ITEMS</code> 里多三个字段的一行
          （<code class="bg-emerald-100 px-1 rounded text-xs font-mono">equip_slot</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">quality</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">attack</code>）。
          随机词条则验证了<strong>数据结构的选择会反过来约束玩法</strong>：
          <code class="bg-emerald-100 px-1 rounded text-xs font-mono">id → 数量</code> 装不下「同名但词条不同」，
          所以 v1.8 把它拆成「可堆叠表 + <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Array[ItemInstance]</code>」——
          药水继续合并，装备各占一格。这就是 Dictionary 与 Array 分工的最直接例子。<br/>
          <strong>v1.9 再加一层：</strong>词条池本身也是「名字表 + 区间表」，
          加一种词条（暴击 / 击杀回血）只需在两张表各加一行；
          而自检的区间断言必须<strong>从表里读</strong>，写死「只认 attack/cdr」会在池子扩容当晚随机变红。</p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 v1.10 补充：Dictionary 还可以当「集合」用。</strong>
          舆图只画走过的房间，<code class="bg-blue-100 px-1 rounded text-xs font-mono">RoomManager._discovered</code>
          就是一张 <code class="bg-blue-100 px-1 rounded text-xs font-mono">房间 id → true</code> 的字典：
          进入房间时写一行，查询是 O(1)，重复进入也不会累计。<strong>值并不重要，键就是集合本身</strong>——
          这正好对应前端 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Set</code> 的
          <code class="bg-blue-100 px-1 rounded text-xs font-mono">add()</code> / <code class="bg-blue-100 px-1 rounded text-xs font-mono">has()</code>。
          舆图的位置不另存一份，而是回到 <code class="bg-blue-100 px-1 rounded text-xs font-mono">RoomCatalog</code>
          查 <code class="bg-blue-100 px-1 rounded text-xs font-mono">map_pos</code>：<strong>集合只回答「去过没」，表只回答「画在哪」</strong>。</p>
        </aside>
        <div class="mb-4"><Code language="gdscript" :code="blitzMapDocCode" title="room_manager.gd / room_catalog.gd — 已探索集合与舆图坐标" /></div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><code class="bg-purple-100 px-1 rounded text-xs font-mono">Array[Dictionary]</code> ≈ TS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">{"{"}pos: Vector2, size: Vector2{"}"}[]</code>（数组里放对象字面量）；<br/><code class="bg-purple-100 px-1 rounded text-xs font-mono">if body in _has_hit</code> ≈ TS 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">hitSet.has(body)</code>——用数组模拟"已处理集合"，防止同一帧重复命中。</p>
        </aside>
      </section>

      <!-- ⚠️ 常见错误 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>常见错误</h2>
        <div class="mb-4"><Code language="gdscript" :code="arrayPitfallsCode" title="array_dict_pitfalls.gd" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 铁律：</strong>访问字典前先想"键一定存在吗"——不确定就用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">.get()</code>；<br/>修改数组时先想"我正在遍历它吗"——是就改用 filter / 倒序删除；<br/>共享数组时先想"我改动会影响别人吗"——需要独立副本就用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">duplicate()</code>。</p>
        </aside>
      </section>

      <!-- 🎬 动画演示 -->
      <section id="sec-viz" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🎬</span>动画演示：数组操作</h2>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">点击按钮观察数组操作。注意 Push/Pop 只在<strong>末尾</strong>操作（O(1)），Insert/Remove 需要<strong>移动后续元素</strong>（O(n)），Search 需要逐个比较（O(n)）。</p>

        <!-- 动态信息标签 -->
        <div class="flex flex-wrap items-center gap-2 mb-2 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📏 长度: {{ bars.length }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full font-mono">{{ status }}</span>
          <span v-if="opLabel" class="bg-amber-50 text-amber-700 px-2 py-1 rounded-full">⏱️ 复杂度: {{ opLabel }}</span>
        </div>

        <!-- 控制按钮 -->
        <div class="flex flex-wrap items-center gap-2 mb-3">
          <button v-for="btn in ctrlBtns" :key="btn.label" @mousedown="btn.action" :disabled="busy"
            :class="[btn.cls, 'px-3 py-1.5 rounded-lg text-xs font-medium border transition-all duration-150',
                     'active:scale-95 active:shadow-inner',
                     'disabled:opacity-40 disabled:cursor-not-allowed disabled:scale-100']">{{ btn.label }}</button>
          <input v-if="showInp" v-model="inpVal" type="number"
            class="w-16 px-2 py-1.5 border border-slate-300 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-cyan-300 focus:border-cyan-400 transition-shadow" placeholder="值" />
          <input v-if="showIdx" v-model="inpIdx" type="number"
            class="w-14 px-2 py-1.5 border border-slate-300 rounded-lg text-xs focus:outline-none focus:ring-2 focus:ring-cyan-300 focus:border-cyan-400 transition-shadow" placeholder="索引" />
          <button v-if="showInp || showIdx" @click="confirmInp" :disabled="busy"
            class="px-2.5 py-1.5 bg-cyan-500 text-white rounded-lg text-xs font-medium hover:bg-cyan-600 active:scale-95 transition-all duration-150 disabled:opacity-40">确认</button>
          <button v-if="showInp || showIdx" @click="cancelInp" :disabled="busy"
            class="px-2 py-1.5 border border-slate-300 rounded-lg text-xs text-slate-500 hover:bg-slate-100 active:scale-95 transition-all duration-150 disabled:opacity-40">取消</button>
        </div>

        <!-- Canvas -->
        <div ref="box" class="w-full relative" :style="{height: H + 'px'}">
          <v-stage :config="{width: W, height: H}">
            <v-layer>
              <v-rect v-for="b in bars" :key="b.id" :config="rectCfg(b)" />
              <v-text v-for="b in bars" :key="'v' + b.id" :config="valCfg(b)" />
              <v-text v-for="(b, i) in bars" :key="'i' + b.id" :config="idxCfg(i)" />
            </v-layer>
          </v-stage>
        </div>
      </section>

      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span
            class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>小结</h2>
        <ul class="space-y-2 text-slate-600">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">Array[T]</code>——强类型数组，有 filter/map/reduce</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">Dictionary</code>——键值对，用 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">.get(key, default)</code> 安全取值</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>遍历：<code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">for item in array:</code>（和 Python 一样）</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>Array/Dictionary 是引用类型</strong>——赋值共享数据，独立副本用 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">duplicate()</code></span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span>Push/Pop O(1)，Insert/Remove/Search O(n)——末尾操作永远最快</span></li>
        </ul>
      </section>
    </main>
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <RouterLink to="/GameProduction/GotDot/godot-stage-1-gdscript-basics/godot-1-3-operators" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：运算符与表达式</RouterLink>
        <RouterLink to="/GameProduction/GotDot/godot-stage-1-gdscript-basics/godot-1-5-control-flow" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：控制流 →</RouterLink>
      </nav>
    </footer>
  </div>
</template>
<script setup lang="ts">
import { Code, Nav, EditorLink } from 'components'; import { RouterLink } from 'vue-router'
import { useUserStore } from '@/stores/userProfle'
import { ref, reactive, computed, onMounted, onUnmounted } from 'vue'

const userStore = useUserStore()
const navList = [{ id: "sec-1", name: "概述" }, { id: "sec-2", name: "Array" }, { id: "sec-3", name: "Dictionary" }, { id: "sec-4", name: "Packed数组" }, { id: "sec-5", name: "🕹️ 实战：Blitz" }, { id: "sec-6", name: "常见错误" }, { id: "sec-viz", name: "🎬 动画演示" }, { id: "sec-7", name: "小结" }]

// ===== 🎬 数组动画 =====
const C = { cyan:'#06b6d4', green:'#4ade80', red:'#ef4444', orange:'#f59e0b', text:'#1e293b', muted:'#64748b', ghost:'#e2e8f0' }
const H = ref(300), W = ref(700), BW = 54, G = 9, MXH = 220, BASE = 255
interface Bar { id: number; val: number; color: string; s?: number; _x?: number; _y?: number; _h?: number }
const bars = reactive<Bar[]>([])
const busy = ref(false), status = ref(''), nid = ref(100)
const showInp = ref(false), showIdx = ref(false), inpVal = ref(0), inpIdx = ref(0)
let pend = ''
const box = ref<HTMLDivElement>()
const sh = (v: number) => Math.max(4, v)

function init(d: number[] = [5,3,8,1,9,4]) {
  bars.length = 0; d.forEach((v,i) => bars.push({id:i+1, val:v, color:C.cyan, s:1}))
  layout()
}
function layout() {
  const total = bars.length*(BW+G)-G, sx = Math.max(10,(W.value-total)/2)
  const maxV = Math.max(...bars.map(b=>b.val),1)
  bars.forEach((b,i) => {
    b._x = sx+i*(BW+G)
    b._h = Math.max(30,(b.val/maxV)*MXH)
    b._y = BASE-(b._h||30)
  })
}
function rectCfg(b: any) {
  const s = b.s ?? 1; const isGhost = b.color===C.ghost
  return {
    x: b._x+(BW*(1-s))/2, y: b._y, width: BW*s, height: sh(b._h||30)*s,
    fill: b.color, cornerRadius: [4,4,0,0],
    stroke: isGhost?'transparent':'#94a3b8', strokeWidth: isGhost?0:1,
    shadowColor: isGhost?'transparent':'rgba(0,0,0,0.12)',
    shadowBlur: isGhost?0:6, shadowOffsetY: isGhost?0:2,
    opacity: isGhost?0:1,
  }
}
function valCfg(b: any) {
  const s = b.s ?? 1; const h = sh(b._h||30)*s
  return { x:b._x+(BW*(1-s))/2, y:b._y+2, width:BW*s, height:h-4, text:h>20?String(b.val):'', fontSize:Math.round(14*s), fontFamily:'monospace', fontStyle:'bold', fill:h>32?'#fff':C.text, align:'center', verticalAlign:'middle' }
}
function idxCfg(i: number) { return { x:(bars[i]as any)?._x||0, y:BASE+6, width:BW, text:'['+i+']', fontSize:10, fontFamily:'monospace', fill:C.muted, align:'center' } }
const d = (ms:number) => new Promise(r => setTimeout(r,ms))

async function act(msg: string, fn: () => Promise<void>) {
  if (busy.value) return; busy.value=true; status.value=msg
  try { await fn() } catch(_) {}
  finally { await d(250); busy.value=false; status.value='' }
}

function doPush() { act('Push  O(1)', async () => {
  const v = Math.floor(Math.random()*90+10)
  const nb: Bar = { id:nid.value++, val:v, color:C.green, s:0 }; bars.push(nb); layout()
  await d(80); nb.s=1; layout(); await d(500); nb.color=C.cyan
})}
function doPop() { if (!bars.length) return; act('Pop  O(1)', async () => {
  const lb = bars[bars.length-1]; lb.color=C.red; await d(400)
  lb.s=0; layout(); await d(350); bars.pop(); layout()
})}
function askIns() { showInp.value=true; showIdx.value=true; pend='ins' }
function askRem() { showInp.value=false; showIdx.value=true; pend='rem' }
function askSea() { showInp.value=true; showIdx.value=false; pend='sea' }

async function confirmInp() {
  showInp.value=false; showIdx.value=false
  if (pend==='ins') {
    const v = +inpVal.value, i = +inpIdx.value
    if (isNaN(v)||isNaN(i)||i<0||i>bars.length) return
    await act('Insert  O(n)', async () => {
      const nb:Bar={id:nid.value++,val:v,color:C.green,s:0}; bars.splice(i,0,nb); layout()
      await d(80); nb.s=1; layout(); await d(600); nb.color=C.cyan
    })
  } else if (pend==='rem') {
    const i = +inpIdx.value
    if (isNaN(i)||i<0||i>=bars.length) return
    await act('Remove  O(n)', async () => {
      bars[i].color=C.red; await d(400)
      bars[i].color=C.ghost; bars[i].s=0; layout(); await d(350); bars.splice(i,1); layout()
    })
  } else if (pend==='sea') {
    const t = +inpVal.value; if (isNaN(t)) return
    await act('Search  O(n)', async () => {
      for (let i=0;i<bars.length;i++) {
        bars[i].color=C.orange; bars[i].s=1.08; await d(280)
        if (bars[i].val===t) { bars[i].color=C.green; bars[i].s=1; return }
        bars[i].color=C.cyan; bars[i].s=1
      }
    })
  }
}
function cancelInp() { showInp.value=false; showIdx.value=false }
function doReset() { init(); status.value='' }

const opLabel = computed(() => {
  if (status.value.includes('Insert') || status.value.includes('Remove') || status.value.includes('Search')) return 'O(n)'
  if (status.value.includes('Push') || status.value.includes('Pop')) return 'O(1)'
  return ''
})

const ctrlBtns = computed(() => [
  { label:'Push', action:doPush, cls:'bg-cyan-50 text-cyan-700 border-cyan-200 hover:bg-cyan-100 hover:border-cyan-300 hover:shadow-sm' },
  { label:'Pop', action:doPop, cls:'bg-red-50 text-red-600 border-red-200 hover:bg-red-100 hover:border-red-300 hover:shadow-sm' },
  { label:'Insert', action:askIns, cls:'bg-green-50 text-green-600 border-green-200 hover:bg-green-100 hover:border-green-300 hover:shadow-sm' },
  { label:'Remove', action:askRem, cls:'bg-red-50 text-red-600 border-red-200 hover:bg-red-100 hover:border-red-300 hover:shadow-sm' },
  { label:'Search', action:askSea, cls:'bg-amber-50 text-amber-700 border-amber-200 hover:bg-amber-100 hover:border-amber-300 hover:shadow-sm' },
  { label:'↺ Reset', action:doReset, cls:'bg-slate-50 text-slate-500 border-slate-300 hover:bg-slate-100 hover:border-slate-400 hover:shadow-sm' },
])

let ro: ResizeObserver|null = null
onMounted(() => {
  init()
  if (box.value) { W.value = box.value.clientWidth; layout()
    ro = new ResizeObserver(e => { const w=e[0]?.contentRect.width; if(w&&w>100){W.value=w;layout()} })
    ro.observe(box.value)
  }
})
onUnmounted(() => ro?.disconnect())

const arrayCode = `# === 强类型数组（推荐）===
var scores: Array[int] = [100, 200, 300]
scores.append(400)                  # [100,200,300,400]
var idx: int = scores.find(200)     # 1（未找到返回 -1）
var has_it: bool = scores.has(100)  # true
var len: int = scores.size()        # 4

# === filter / map / reduce（和 JS 一样！）===
var big: Array[int] = scores.filter(func(s: int) -> bool: return s > 150)
var doubled: Array[int] = scores.map(func(s: int) -> int: return s * 2)
var total: int = scores.reduce(func(acc: int, s: int) -> int: return acc + s, 0)

# === 遍历 ===
for score: int in scores:
    print(score)`
const dictCode = `var player: Dictionary = { "name": "Hero", "health": 100 }
var hp: int = player["health"]             # 100（键不存在会报错！）
var hp_safe: int = player.get("health", 0)  # 安全取值，不存在返回 0
var has_key: bool = player.has("name")      # true
player["weapon"] = "sword"                  # 新键直接赋值即添加
player.erase("weapon")                      # 删除
for key: String in player.keys():
    print(key, ": ", player[key])`
const packedCode = `# Packed 数组——内存紧凑，固定元素类型
var bytes: PackedByteArray = [0x48, 0x65]          # 字节数组
var vecs: PackedVector2Array = [Vector2(0,0)]        # 向量数组
# 比普通 Array 省 2-4x 内存，但元素类型不可变`
const blitzCollectionsCode = `# 1) 一张图 = 一个字典；整个图录 = 一个 Dictionary（world/room_catalog.gd）
const ROOMS: Dictionary = {
    &"trail": {
        name = "山道",
        size = Vector2i(26, 12),
        enemies = [
            { type = BlitzEnemy.Type.PATROL, cell = Vector2i(8, 4) },
        ],
        chests = [
            { cell = Vector2i(13, 8), items = [&"herb", &"ore"] },
        ],
        exits = [
            { cell = Vector2i(25, 6), to = &"cave" },
        ],
    },
    # &"cave": { ... }, &"altar": { ... }
}

# 2) 掉落表 = Dictionary 当键索引 + Array[Dictionary] 当条目（game/loot_table.gd）
const TABLE: Dictionary = {
    BlitzEnemy.Type.PATROL: [
        { id = &"ore",  chance = 0.35 },
        { id = &"herb", chance = 0.30 },
    ],
}

func roll_with(enemy_type: int) -> StringName:
    var entries: Array = TABLE.get(enemy_type, [])  # 缺表 → 空数组，而不是崩溃
    for e: Dictionary in entries:
        print(e.id, e.chance)                       # 点号访问字典值
    return &""

# 3) 行囊 = Dictionary 当计数器（game/inventory.gd）
var _counts: Dictionary = {}                        # StringName → int
_counts[&"herb"] = int(_counts.get(&"herb", 0)) + 1
print(_counts.get(&"herb", 0))                       # 输出: 1`

const blitzLootDocCode = `## 加入一件新掉落：只加一行，不改任何代码
const TABLE: Dictionary = {
    BlitzEnemy.Type.PATROL: [
        { id = &"ore",  chance = 0.35 },
        { id = &"herb", chance = 0.30 },
        # 👇 新增
        { id = &"scroll", chance = 0.05 },
    ],
}

## 加一张新小图：也是加一个字典
const ROOMS: Dictionary = {
    # ... 原有 trail / cave / altar
    &"cliff": {
        name = "断崖",
        size = Vector2i(18, 9),
        enemies = [], chests = [], exits = [],
    },
}

## 加一件装备 (v1.7): 还是同一张表, 只是多三个字段
##   equip_slot 非空 = 可装备; quality 决定名字颜色; attack 是固定属性
&"iron_sword": {
    name = "铁剑",
    desc = "制式铁剑，比柴刀趁手。",
    equip_slot = &"weapon",
    quality = &"white",
    attack = 3,
},
## 储物袋 / 宝箱 / 掉落 / 颜色全部复用既有管线 —— 不需要第二个物品系统。

## v1.8: 随机词条要求「每件装备一个实例」—— 名字一样, 词条可以不一样
var inst := ItemInstance.new(&"fine_blade", [{ kind = &"attack", value = 3.0 }])
print(inst.display_name())   # 输出: 精铁剑
print(inst.total_attack())   # 输出: 8  (基础 5 + 词条 3)
print(inst.uid)              # 输出: 1  (运行时自增, 不跨会话)

## 行囊因此分成两条存储:
##   药水/材料 → _counts: id → 数量      (两株灵芝合成 ×2)
##   装备     → _instances: Array[ItemInstance]  (两把同名剑各占一格)
## ⚠️ 换装回包必须 add_instance(旧实例), 不能 add(旧id) —— 后者会重掷词条。

## v1.9: 词条池也是「表 + 字符串键」, 加一种词条 = 两张表各加一行
const AFFIX_ROLLS := {
    &"crit":      { &"green": Vector2(0.08, 0.12), &"blue": Vector2(0.12, 0.18) },
    &"kill_heal": { &"green": Vector2(1, 2),       &"blue": Vector2(2, 3) },
}
## ⚠️ 自检断言也要从表里读区间: 写死「只认 attack/cdr」的话,
##    池子扩容的当晚这条断言就会随机变红 —— 数据驱动, 断言也数据驱动。`
const blitzMapDocCode = `# === v1.10 舆图: 用 Dictionary 当「已探索集合」 ===
# room_manager.gd
var _discovered: Dictionary = {}          # 房间 id → true

func enter_room(id: StringName, spawn: Vector2i) -> void:
    ...
    _discovered[id] = true                # 来过就记一笔 (重复进入无害)

func discovered_rooms() -> Array[StringName]:
    var out: Array[StringName] = []
    for id: StringName in _discovered.keys():
        if bool(_discovered[id]):         # 值可能是 false —— 显式判一下
            out.append(id)
    # 稳定排序: 先按舆图行, 再按列 —— 同一个集合, 每次画出来顺序一致
    out.sort_custom(func(a: StringName, b: StringName) -> bool:
        var pa: Vector2i = RoomCatalog.map_pos_of(a)
        var pb: Vector2i = RoomCatalog.map_pos_of(b)
        if pa.y != pb.y:
            return pa.y < pb.y
        return pa.x < pb.x
    )
    return out

# === 表里的位置也只是一条数据 (room_catalog.gd) ===
&"trail": {
    display = "山道",
    map_pos = Vector2i(0, 1),             # 舆图格子坐标, 不是世界坐标
    cells = Vector2i(40, 18),
    ...
}
## ⚠️ map_pos 缺失时 map_pos_of() 退回 Vector2i.ZERO —— 舆图会把这张图
##    画在左上角, 一眼就能看出「这张图忘了写 map_pos」。
## ⚠️ 自检要断言「每张图都有 map_pos 且不重复」, 否则两张图会叠在一起。`
const arrayPitfallsCode = `# ⚠️ 错误 1：字典键不存在时直接下标访问会崩溃
var d: Dictionary = { "hp": 100 }
# print(d["mp"])             # ❌ KeyError！脚本直接报错
print(d.get("mp", 0))        # ✅ 安全取值，缺省返回 0

# ⚠️ 错误 2：Array 赋值是引用传递，不是复制！
var a: Array[int] = [1, 2, 3]
var b: Array[int] = a        # b 和 a 指向同一个数组
b.append(4)                  # a 也变成 [1,2,3,4]！（引用共享）
var c: Array[int] = a.duplicate()   # ✅ 复制一份独立数组

# ⚠️ 错误 3：遍历时删除元素会跳过/越界
var list: Array[int] = [1, 2, 3, 4]
for v in list:
    list.erase(v)            # ❌ 边遍历边改数组，行为不可预期
# ✅ 正确：用 filter 重建（或倒序遍历删除）
list = list.filter(func(x: int) -> bool: return x != 2)`
</script>

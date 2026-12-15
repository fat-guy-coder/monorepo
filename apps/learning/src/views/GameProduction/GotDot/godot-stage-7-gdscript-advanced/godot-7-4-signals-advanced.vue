<template>
  <div class="go-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">📡 信号进阶</h1>
          <p class="text-sm text-slate-500 mt-1">自定义信号 / 带参信号 / 解耦 / 事件总线 / 什么时候不该用信号</p>
        </div>
        <div class="flex items-center gap-3">
          <EditorLink file-path="apps/game/blitz/scripts/world/room_manager.gd" label="📝 room_manager.gd" :is-admin="userStore.isAdmin" />
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">阶段 7-4</span>
        </div>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🎯</span>
          为什么需要「进阶」信号
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          基础篇解决了「节点怎么通知节点」。真正做项目时会遇到三个新问题：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>带数据</strong>：不是「发生了」，而是「发生了什么、发生在哪、值是多少」。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>解耦</strong>：掉落系统不该 import 行囊；敌人死亡不该知道 HUD 长什么样。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>该不该用</strong>：不是所有变化都适合信号。连续变化的数值（冷却、血条）用信号反而更糟。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          Godot 信号 ≈ DOM 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener('custom-event', handler)</code>，
          也 ≈ Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">emit('loot-picked', id)</code>。
          发送方只负责「喊一声」，谁听、听了做什么，发送方完全不知道。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          信号 ≈ Go 里的 <strong>发布/订阅</strong>（channel + 一个分发 goroutine，或事件总线库）。
          区别是 Godot 的信号是<strong>同步回调</strong>：<code class="bg-teal-100 px-1 rounded text-xs font-mono">emit()</code>
          返回前，所有监听者都已经执行完了。所以监听者不能做重活，否则会卡住发出信号的那一帧。
          </p>
        </aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">1</span>
          声明、发出、连接：完整链路
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          信号必须在类顶部用 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">signal</code> 声明，
          <strong>参数类型可以写全</strong>。发出用 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">emit()</code>，
          接收用 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">connect()</code>。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="basicSignalCode" title="signal_basic.gd" /></div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>
          声明里写参数类型（<code class="bg-blue-100 px-1 rounded text-xs font-mono">signal loot_picked(item_id: StringName)</code>）
          不只是文档——Godot 编辑器会据此检查 <code class="bg-blue-100 px-1 rounded text-xs font-mono">emit()</code> 的参数，
          也能在 <code class="bg-blue-100 px-1 rounded text-xs font-mono">connect()</code> 时提示回调签名。
          </p>
        </aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">2</span>
          解耦：发送方不需要认识接收方
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          这是信号最重要的价值。Blitz 的 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">RoomManager</code>
          负责建图、掉东西、拾取判定，但它<strong>完全不知道行囊长什么样</strong>——它只发一个
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">loot_picked(item_id)</code>。
          加进行囊、刷新 HUD、飘字，全在 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">main.gd</code> 里接。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="decoupleCode" title="RoomManager 与 main.gd 的分工（精简）" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          如果反过来让 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">RoomManager</code>
          直接持有 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">Inventory</code>，
          会带来一串连锁问题：掉落逻辑没法单独测试、换一个背包界面要改掉落代码、
          以后「拾取时播个音效」又要再改一次 RoomManager。
        </p>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
          信号像<strong>餐厅的出菜铃</strong>：厨房（RoomManager）按铃并报菜名，服务员（main.gd）听到就去端。
          厨房不需要知道今天是谁值班、端到哪一桌；换一个服务员，厨房的流程完全不用改。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          解耦不是「什么都发信号」。同一个对象内部的私有步骤用函数调用更直接；
          信号适合<strong>跨模块、跨层级</strong>的通知，以及「以后可能增加监听者」的扩展点。
          </p>
        </aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">3</span>
          带参信号与一次性连接
        </h2>
        <div class="mb-4"><Code language="gdscript" :code="advancedCode" title="signal_advanced.gd" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>多个参数</strong>按声明顺序传给回调；回调可以少写末尾参数，但<strong>不能多写</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong><code class="bg-slate-100 px-1 rounded text-xs">CONNECT_ONE_SHOT</code></strong>：只触发一次就自动断开，适合「死亡后清场」这类事件。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>bind()</strong>：给回调追加固定参数。注意 bind 的参数排在信号参数<strong>之后</strong>。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>Lambda</strong>：就地写小回调，适合自检/临时监听；跨对象长期监听优先用具名函数，便于断开和调试。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">connect(fn, CONNECT_ONE_SHOT)</code> ≈
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">el.addEventListener('x', fn, {"{"} once: true {"}"})</code>；
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">bind(room_id)</code> ≈
          <code class="bg-purple-100 px-1 rounded text-xs font-mono">fn.bind(null, roomId)</code>。
          </p>
        </aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">4</span>
          事件总线：全局信号的取舍
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          当「谁发谁收」完全不固定时（任务系统、成就、音效、本地化），可以让一个 Autoload 单例持有信号，
          大家往它身上 connect。这就是事件总线（Event Bus）。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="busCode" title="event_bus.gd (Autoload)" /></div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：</strong>
          事件总线很容易变成「全局垃圾场」：任何两个模块都通过它说话，最后没人知道一条消息会触发多少副作用。
          经验法则：<strong>先试直接信号 + 上层编排（像 Blitz 的 main.gd）</strong>，确实有多个互不相关的监听者时才引入总线。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
          事件总线 ≈ 进程内消息队列。它让发送方和接收方解耦，但也让<strong>调用链从代码里消失</strong>——
          排查问题时不能靠「谁调用了谁」，只能靠日志和订阅表。这正是 Go 社区常说的「显式依赖优于隐式消息」。
          </p>
        </aside>
      </section>

      <!-- 6 实战 -->
      <section id="sec-blitz" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100 border-l-4 border-l-blue-400">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">🕹️</span>
          实战：Blitz 的 loot_picked 与「先状态、后通知」
        </h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          v1.1 的地面掉落拾取是一条完整信号链：
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">RoomManager._collect_drop()</code>
          → <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">loot_picked.emit(id)</code>
          → <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">main._on_loot_picked()</code>
          → 行囊 +1、HUD 刷新、飘字。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzLootCode" title="room_manager.gd + main.gd（精简）" /></div>
        <p class="text-slate-600 mb-3 leading-relaxed">
          敌人死亡也是同一套。注意 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">died</code>
          回调里的<strong>顺序</strong>：先把「已击败」写进持久化、再把掉落物生成出来，最后才
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">enemy_died.emit()</code>。
          通知永远放在状态更新之后——否则监听者读到的还是旧状态。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzDeathCode" title="room_manager.gd — 死亡回调的顺序（精简）" /></div>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>
          <strong>自己先改完，再喊。</strong>「先 emit 再改状态」的 bug 非常隐蔽：监听者拿到的是上一帧的数据，
          HUD 会永远慢一拍，而自检如果只看最终状态又发现不了。
          </p>
        </aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mt-3">
          <p class="text-sm text-amber-800"><strong>⚠️ 别用信号做连续数值。</strong>
          技能冷却每帧都在变，Blitz 的 HUD <strong>轮询</strong>
          <code class="bg-amber-100 px-1 rounded text-xs font-mono">player.cooldown_remaining()</code>，而不是让技能系统每帧发信号。
          信号适合「离散事件」（拾取、死亡、进房间），连续变化适合「读当前值 + 自己决定何时重绘」。
          </p>
        </aside>

        <h3 class="text-base font-semibold text-slate-700 mt-6 mb-2">🎬 v1.5 补充：用 await 做「一次性收尾」</h3>
        <p class="text-slate-600 mb-3 leading-relaxed">
          命中停顿没有用 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">Timer</code> 节点，也没有用信号——
          它 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">await</code> 一个
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">SceneTreeTimer</code> 的
          <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">timeout</code> 信号，
          醒来后把 <code class="bg-slate-100 text-blue-700 px-1 rounded text-xs font-mono">Engine.time_scale</code> 还原。
          这是「进 → 等 → 出」这种一次性流程最省事的写法：不需要节点、不需要自己管生命周期。
        </p>
        <div class="mb-4"><Code language="gdscript" :code="blitzAsyncCode" title="hit_stop.gd + sfx.gd（精简）" /></div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>第 4 个参数必须传 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">true</code></strong>（<code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">ignore_time_scale</code>）：否则计时器被自己拧慢，0.05 秒的停顿会拖成一秒。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>静态 <code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">_active</code> 守卫</strong>：一帧里多段命中（多目标、多段伤）只认第一下，否则后到的会提前把时间还原。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong><code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">await</code> 只适合「没人取消」的短流程</strong>：如果中途可能被切图/死亡打断，还是要用节点 + 显式状态，<code class="bg-slate-100 px-1 rounded text-blue-700 text-xs">await</code> 醒来时节点可能已经没了。</span></li>
        </ul>
      </section>

      <!-- 7 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">⚠️</span>
          常见错误
        </h2>
        <div class="mb-4"><Code language="gdscript" :code="pitfallsCode" title="signal_pitfalls.gd" /></div>
        <div class="space-y-3">
          <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 坑 1：重复 connect。</strong>
            每次进房间都 <code class="bg-amber-100 px-1 rounded text-xs font-mono">connect()</code> 一次，回调就会执行多次。
            用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">is_connected()</code> 判重，或者把连接放在只执行一次的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">_ready()</code>。
            </p>
          </aside>
          <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 坑 2：在对象销毁后才 emit / connect。</strong>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">queue_free()</code> 是延迟释放，节点这一帧还在；
            但如果你保存了引用、下一帧才用，它可能已经是无效对象。用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">is_instance_valid()</code> 检查。
            </p>
          </aside>
          <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4">
            <p class="text-sm text-amber-800"><strong>⚠️ 坑 3：监听者里做重活。</strong>
            Godot 信号是同步的，<code class="bg-amber-100 px-1 rounded text-xs font-mono">emit()</code> 会等所有回调跑完。
            在监听者里加载大场景/跑长循环，会直接卡住发出信号的那一帧。
            </p>
          </aside>
        </div>
      </section>

      <!-- 8 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-blue-100 text-blue-700 rounded-lg flex items-center justify-center text-sm">📋</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600">
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>信号 = 发送方只喊、接收方自己听</strong>，是跨模块解耦的首选。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>带类型的参数</strong>让 emit/connect 两端都被检查；能用强类型就别用无参信号 + 全局变量。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>先改状态，再 emit</strong>；顺序反了会让监听者永远读到旧数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>离散事件用信号，连续数值用轮询</strong>（冷却、血条），别让每帧都产生事件流。</span></li>
          <li class="flex items-start gap-2"><span class="text-blue-500 mt-1">▸</span><span><strong>事件总线慎用</strong>：它能解耦，也能让调用链消失；优先直接信号 + 上层编排。</span></li>
        </ul>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200 text-sm">
        <RouterLink to="/GameProduction/GotDot/godot-stage-7-gdscript-advanced/godot-7-3-tweens-code" class="text-slate-500 hover:text-blue-600 flex items-center gap-1">← 上一节：代码补间动画</RouterLink>
        <RouterLink to="/GameProduction/GotDot/godot-stage-7-gdscript-advanced/godot-7-5-timers-delays" class="text-blue-600 hover:text-blue-700 font-medium flex items-center gap-1">下一节：计时器与延迟 →</RouterLink>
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
  { id: "sec-1", name: "为什么进阶" },
  { id: "sec-2", name: "声明/发出/连接" },
  { id: "sec-3", name: "解耦" },
  { id: "sec-4", name: "带参与一次性" },
  { id: "sec-5", name: "事件总线" },
  { id: "sec-blitz", name: "🕹️ Blitz 实战" },
  { id: "sec-6", name: "常见错误" },
  { id: "sec-7", name: "小结" },
]

const basicSignalCode = `# 1) 声明：放在类顶部，参数写类型
signal loot_picked(item_id: StringName)
signal room_changed(display_name: String, spawn_pos: Vector2)

# 2) 发出：谁在什么时机喊
func _collect_drop(d: LootDrop) -> void:
    var id: StringName = d.item_id
    d.queue_free()
    loot_picked.emit(id)          # 同步：所有监听者立刻执行

# 3) 连接：接收方在 _ready() 里接一次
func _ready() -> void:
    room_manager.loot_picked.connect(_on_loot_picked)

func _on_loot_picked(item_id: StringName) -> void:
    print("拾取: %s" % item_id)   # 输出: 拾取: herb

# 4) 断开：对象被销毁前，或不想再听了
room_manager.loot_picked.disconnect(_on_loot_picked)

# 5) 判断是否已连接
if not room_manager.loot_picked.is_connected(_on_loot_picked):
    room_manager.loot_picked.connect(_on_loot_picked)`

const decoupleCode = `# === room_manager.gd — 只管「发生了什么」===
signal loot_picked(item_id: StringName)

var drops: Array[LootDrop] = []

func _collect_drop(d: LootDrop) -> void:
    var id: StringName = d.item_id
    drops.erase(d)
    d.queue_free()
    loot_picked.emit(id)          # 行囊是什么？不知道，也不想知道

# === main.gd — 决定「接下来做什么」===
func _create_room_manager() -> void:
    room_manager = RoomManager.new()
    add_child(room_manager)
    room_manager.loot_picked.connect(_on_loot_picked)

func _on_loot_picked(item_id: StringName) -> void:
    inventory.add(item_id)                     # 1. 进包
    _sync_inventory_hud()                      # 2. 刷新快捷栏
    _pop_text("+%s" % ItemDB.name_of(item_id),  # 3. 飘字
        player.global_position + Vector2(0, -40),
        ItemDB.color_of(item_id))`

const advancedCode = `# 多参数：按声明顺序传
signal hit(amount: int, from: Vector2, critical: bool)

func _on_hit(amount: int, from: Vector2, critical: bool) -> void:
    print("伤害 %d, 来自 %s, 暴击=%s" % [amount, from, critical])

hit.emit(3, Vector2(10, 20), true)
# 输出: 伤害 3, 来自 (10, 20), 暴击=true

# 只关心前两个参数：可以少写末尾参数
func _on_hit_short(amount: int, _from: Vector2) -> void:
    print(amount)

# 一次性连接：触发一次后自动断开
func _ready() -> void:
    enemy.died.connect(_on_died, CONNECT_ONE_SHOT)

# bind：追加固定参数（排在信号参数之后）
func _ready() -> void:
    enemy.died.connect(_on_enemy_died_in.bind(&"altar"))

func _on_enemy_died_in(value: int, room_id: StringName) -> void:
    print("%s 的敌人死亡，得分 %d" % [room_id, value])

# Lambda：就地监听（适合临时/自检）
enemy.died.connect(func(value: int) -> void:
    print("lambda 收到: %d" % value)
)`

const busCode = `# event_bus.gd — 注册为 Autoload（项目设置 → Autoload）
extends Node

signal loot_picked(item_id: StringName)
signal enemy_died(value: int)
signal room_entered(room_id: StringName)

# 发送方
EventBus.loot_picked.emit(&"herb")

# 接收方（任务系统、音效、成就……互不认识）
func _ready() -> void:
    EventBus.loot_picked.connect(_on_loot)

func _on_loot(item_id: StringName) -> void:
    print("成就系统看到：%s" % item_id)`

const blitzLootCode = `# === room_manager.gd ===
signal loot_picked(item_id: StringName)

func _update_loot_pickup() -> void:
    if player == null or player.health <= 0:
        return
    var picked: Array[LootDrop] = []
    for d: LootDrop in drops:
        if not is_instance_valid(d):
            continue
        if d.global_position.distance_to(player.global_position) <= LootDrop.PICKUP_RADIUS:
            picked.append(d)
    for d: LootDrop in picked:
        _collect_drop(d)

func _collect_drop(d: LootDrop) -> void:
    var id: StringName = d.item_id
    _remove_drop_entry(current_id, d.drop_uid)   # 先改持久化状态
    drops.erase(d)
    d.queue_free()
    loot_picked.emit(id)                         # 最后通知

# === main.gd ===
func _on_loot_picked(item_id: StringName) -> void:
    if inventory == null:
        return
    inventory.add(item_id)
    _sync_inventory_hud()
    _pop_text("+%s" % ItemDB.name_of(item_id),
        player.global_position + Vector2(0.0, -40.0),
        ItemDB.color_of(item_id))`

const blitzDeathCode = `# === room_manager.gd — 敌人死亡回调 ===
e.died.connect(func(v: int) -> void:
    var room_id: StringName = current_id
    # ① 先写「已击败」——切图回来不再生成这只怪
    var beaten: Dictionary = _defeated.get(room_id, {})
    beaten[key] = true
    _defeated[room_id] = beaten
    # ② 再生成掉落（此时 e 还活着，位置/类型都可靠）
    _spawn_drops_for(e, room_id)
    # ③ 最后才通知外部（分数、HUD…）
    enemy_died.emit(v)
)`

const blitzAsyncCode = `# === fx/hit_stop.gd — await SceneTreeTimer 做一次性收尾 ===
extends RefCounted
class_name HitStop

static var _active: bool = false

static func hit(tree: SceneTree, seconds: float = 0.05, scale: float = 0.08) -> void:
    if tree == null or _active:     # 多段命中只认第一下
        return
    _active = true
    Engine.time_scale = clampf(scale, 0.01, 1.0)
    # create_timer(秒, process_always, process_in_physics, ignore_time_scale)
    #                     ↑ 暂停时也走      ↑ 物理帧        ↑ 关键: 不被自己拧慢
    await tree.create_timer(seconds, true, false, true).timeout
    Engine.time_scale = 1.0
    _active = false

# === sfx.gd — 暂停期间也要出声 ===
func _ready() -> void:
    process_mode = Node.PROCESS_MODE_ALWAYS   # 轮盘音效发生在 paused = true 期间`

const pitfallsCode = `## ❌ 1. 每次进房间都连一次 → 回调执行 N 次
func enter_room(id: StringName) -> void:
    loot_picked.connect(_on_loot)      # 进 3 次房间就执行 3 次

## ✅ 修法：只连一次，或先判重
func _ready() -> void:
    if not loot_picked.is_connected(_on_loot):
        loot_picked.connect(_on_loot)

## ❌ 2. 先 emit 再改状态 → 监听者读到旧值
var defeated: bool = false
enemy_died.emit(1)          # 监听者此时查 defeated，还是 false
defeated = true

## ✅ 修法：先改完，再喊
defeated = true
enemy_died.emit(1)

## ❌ 3. 用信号传每帧变化的连续值 → 事件风暴
func _process(delta: float) -> void:
    cooldown_changed.emit(cooldown)    # 每帧一次，HUD 被迫每帧重绘

## ✅ 修法：需要的人自己读当前值
var remain: float = player.cooldown_remaining(&"lightning")`
</script>

<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">状态模式 State</h1>
          <p class="text-sm text-slate-500 mt-1">让对象的行为随内部状态改变而改变：每个状态接管合法行为与转移，而不是堆满 if/switch</p>
        </div>
        <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">行为型模式</span>
      </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span> 概念与解决的问题：为什么状态一多，代码就失控？</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          订单、播放器、角色、网络请求都有一个共同特征：<strong>同一动作在不同状态下，含义与结果完全不同</strong>。比如「播放按钮」：停止时是开始播放，播放时是暂停，暂停时是继续播放；「发货」：待支付时非法、已支付时合法、已发货时重复操作要被拒绝。多数人第一反应是在 Context 里写一个大 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">if / else if / switch</code>：
        </p>
        <div class="mb-4"><Code language="text" :code="conceptDiagram" title="🧭 状态模式一句话结构" :hiddenToolbar="true" /></div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4"><p class="text-sm font-semibold text-cyan-800 mb-1">🎭 状态即对象</p><p class="text-xs text-cyan-700 leading-relaxed">每种状态一个类，实现同一个 State 接口；状态类自己决定事件处理与下一个状态。</p></div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4"><p class="text-sm font-semibold text-violet-800 mb-1">🚫 消灭分支爆炸</p><p class="text-xs text-violet-700 leading-relaxed">Context 只负责把调用委托给 <code class="bg-violet-100 px-1 rounded font-mono">state</code>，不再写「当前是什么状态」的判断。</p></div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4"><p class="text-sm font-semibold text-emerald-800 mb-1">🔁 显式状态转移</p><p class="text-xs text-emerald-700 leading-relaxed">转移条件集中在状态类/转移表里，非法事件统一拒绝，容易画出状态机图与测试。</p></div>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">典型的问题代码</h3>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-4 font-mono text-xs text-slate-700 leading-relaxed">
          <p>if (state === '待支付') { if (event === 'pay') ... else if (event === 'cancel') ... }</p>
          <p>else if (state === '已支付') { if (event === 'ship') ... else if (event === 'cancel') ... }</p>
          <p>else if (state === '已发货') { ... }</p>
          <p class="text-rose-600 mt-1">// 新增「已冻结」状态：每个 if 块都要翻一遍；一个地方漏改就出现幽灵转移</p>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">状态模式怎么改</h3>
        <ol class="space-y-2 mb-4 text-slate-600">
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span><span><strong>定义 State 接口</strong>：把外部事件/动作（pay、ship、cancel 或 handle）声明为接口方法。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span><span><strong>每个状态一个 ConcreteState</strong>：合法事件执行副作用并让 Context 切换到下一个状态；非法事件拒绝/抛错。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span><span><strong>Context 只做委托</strong>：保存当前状态对象与共享数据，每个动作一行 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">this.state.pay(this)</code>。</span></li>
          <li class="flex gap-3"><span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span><span><strong>状态对象决定转移</strong>：调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.setState(new PaidState())</code>，Context 无需知道下一个是谁。</span></li>
        </ol>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>播放器的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">audio.play()/pause()</code> 本身就随状态变化：停止时 play 是开始、播放时 play 基本无效、暂停时 play 是续播。再如「请求加载状态」idle/loading/success/error，每个状态下按钮能不能点、显示什么，都应由状态决定。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>订单 / 工单 / 支付单是经典状态机：<code class="bg-teal-100 px-1 rounded text-xs font-mono">pending → paid → shipped → done</code>，任意状态可分支到 <code class="bg-teal-100 px-1 rounded text-xs font-mono">canceled</code>。用状态模式或状态转移表实现后，每个回调只写「合法则更新状态」，并发更新还能用「带旧状态条件的一条 UPDATE」做乐观锁。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>红绿灯：同一个「切换到下一灯」的动作，在红灯时执行变成绿灯、绿灯时变成黄灯、黄灯时变回红灯；每个灯只管自己接下来变什么，路口的控制器不需要写 if。再比如自动售货机：投币口在「待投币」「已投币」状态下对同一枚硬币的反应完全不同。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>判断是否需要状态模式，问两句：<strong>「是否有 3 个以上状态，且多数动作在不同状态下含义不同？」「是否想一眼看清合法转移图？」</strong>如果只有一个布尔开关（开/关），普通字段就够了；如果状态数很多但行为极简（如 20 个相似枚举），表驱动 FSM 更轻。</p></aside>
      </section>

      <!-- 2 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span> 结构与角色：Context、State 接口、ConcreteState</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          状态模式只有三个核心角色。关键在于<strong>双向协作</strong>：Context 把动作委托给当前状态对象；具体状态对象在需要时通过 Context 把当前状态替换成另一个具体状态对象。转移方向由状态对象（而不是 Context）掌握。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">角色</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">职责</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">订单例子</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">游戏/前端例子</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">Context 上下文</td><td class="px-3 py-2 border border-slate-200">持有当前 State 引用与共享数据；对一个动作提供入口，内部委托；提供 setState 供状态切换</td><td class="px-3 py-2 border border-slate-200">OrderContext（订单号、状态、操作历史）</td><td class="px-3 py-2 border border-slate-200">PlayerController、RequestContext</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-violet-700">State 接口</td><td class="px-3 py-2 border border-slate-200">声明当前状态下可响应的事件/动作；可提供默认「拒绝」实现</td><td class="px-3 py-2 border border-slate-200">OrderState：pay / ship / complete / cancel</td><td class="px-3 py-2 border border-slate-200">IPlayerState：Enter / Execute / Exit</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">ConcreteState 具体状态</td><td class="px-3 py-2 border border-slate-200">实现该状态下的全部行为；合法事件执行副作用并触发转移到下一个状态；非法事件拒绝</td><td class="px-3 py-2 border border-slate-200">PendingState、PaidState、ShippedState、DoneState、CanceledState</td><td class="px-3 py-2 border border-slate-200">IdleState、LoadingState、SuccessState</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">Client 客户端</td><td class="px-3 py-2 border border-slate-200">创建 Context 并注入初始状态；只调用 Context 的入口，不直接碰状态对象</td><td class="px-3 py-2 border border-slate-200">下单服务 new OrderContext()</td><td class="px-3 py-2 border border-slate-200">Vue 组件、Godot 场景脚本</td></tr>
            </tbody>
          </table>
        </div>
        <div class="mb-4"><Code language="text" :code="umlDiagram" title="🏗️ 状态模式类图（文本版）" :hiddenToolbar="true" /></div>
        <div class="mb-4"><Code language="ts" :code="skeletonCode" title="✅ 最小骨架（TypeScript）" /></div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">四条设计约束</h3>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>共享数据放 Context</strong>：只有 Context 真正持有的业务数据（金额、订单号、进度）放 Context；状态对象尽量无状态或只放该状态自己的临时数据。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>转移集中可查</strong>：状态对象的每个方法只允许调用合法的 setState；推荐额外维护状态转移表（下一节）用于校验与测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>非法事件显式处理</strong>：要么抛错让调用方处理（HTTP 409），要么返回 Result/记录日志；最忌静默忽略，调用方会以为成功了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态类不要反向依赖 UI</strong>：状态只改 Context 数据并返回结果；刷新界面、播放动画交给观察者/表现层，否则无法测试与复用。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 别把状态对象做成全局单例还偷偷加可变字段：</strong>若 <code class="bg-amber-100 px-1 rounded text-xs font-mono">PendingState</code> 被所有订单共享，又在实例上保存了 <code class="bg-amber-100 px-1 rounded text-xs font-mono">pendingSince</code>，不同订单的数据会互相覆盖。共享的无状态状态对象可以用单例，有状态的数据必须放 Context 或每次新建状态对象。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>状态模式常和<strong>转移表</strong>搭配：用表做「合法性校验/文档/测试」，用状态对象做「复杂副作用与行为」。只有状态数少且行为都简单时，纯表驱动即可（见第 3 节与实现代码二）。</p></aside>
      </section>

      <!-- 3 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span> 状态转移表、FSM 与策略/备忘录模式的关系</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          无论用状态对象还是表驱动实现，都建议先画出<strong>状态转移表</strong>：行是当前状态，列是事件，单元格是下一个状态（空 = 非法事件）。这张表是需求、代码、测试与文档的共同来源。下面以订单为例：
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse text-center">
            <thead><tr class="bg-slate-100"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">当前状态 \\ 事件</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">支付 pay</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">发货 ship</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">完成 complete</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">取消 cancel</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">待支付 pending</td><td class="px-3 py-2 border border-slate-200 bg-emerald-50 text-emerald-700">已支付</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 bg-amber-50 text-amber-700">已取消</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">已支付 paid</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 bg-emerald-50 text-emerald-700">已发货</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 bg-amber-50 text-amber-700">已取消</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-cyan-700">已发货 shipped</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 bg-emerald-50 text-emerald-700">已完成</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-slate-500">已完成 done</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-slate-500">已取消 canceled</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td><td class="px-3 py-2 border border-slate-200 text-slate-300">—</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">FSM、状态模式、策略模式、备忘录模式怎么区分？</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">状态 State / FSM</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">策略 Strategy</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">备忘录 Memento</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">封装物</td><td class="px-3 py-2 border border-slate-200">对象的一种状态及其下全部行为</td><td class="px-3 py-2 border border-slate-200">一种可替换的算法/做法</td><td class="px-3 py-2 border border-slate-200">对象某时刻的内部快照</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">谁决定切换</td><td class="px-3 py-2 border border-slate-200"><strong>内部</strong>：状态自己（或转移表）根据事件决定下一个状态</td><td class="px-3 py-2 border border-slate-200"><strong>外部</strong>：客户端/Context 选择哪种策略，策略之间互不知晓</td><td class="px-3 py-2 border border-slate-200">外部历史管理器存取快照</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">状态之间</td><td class="px-3 py-2 border border-slate-200">状态知道其他状态，形成有向图</td><td class="px-3 py-2 border border-slate-200">策略彼此独立，可互换</td><td class="px-3 py-2 border border-slate-200">快照之间无转移关系</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">核心目的</td><td class="px-3 py-2 border border-slate-200">消除状态判断分支，让行为随状态改变，保证合法转移</td><td class="px-3 py-2 border border-slate-200">让算法可替换，消除算法选择分支</td><td class="px-3 py-2 border border-slate-200">不破坏封装地保存/恢复状态（撤销、存档）</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">形态</td><td class="px-3 py-2 border border-slate-200">状态对象（OOP）或转移表（表驱动 FSM）；可扩展层次状态机 HSM</td><td class="px-3 py-2 border border-slate-200">接口 + 多个实现，通常无状态</td><td class="px-3 py-2 border border-slate-200">Caretaker + Memento 数据对象</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold">协作</td><td class="px-3 py-2 border border-slate-200">可用备忘录存状态历史；可用策略承载每个状态的算法</td><td class="px-3 py-2 border border-slate-200">状态对象内部可以委托给策略；但策略本身不管状态转移</td><td class="px-3 py-2 border border-slate-200">配合命令实现撤销；也可保存状态机快照用于存档</td></tr>
            </tbody>
          </table>
        </div>
        <p class="text-slate-600 mb-3 leading-relaxed"><strong>FSM 与状态模式的关系</strong>：FSM（有限状态机）是模型——有限个状态、有限个事件、确定的转移；状态模式是 OOP 实现手段之一，另一种是表驱动 FSM。<strong>表驱动</strong>写起来短、数据即逻辑，适合状态/事件多、行为简单、需要配置化或可视化编辑；<strong>状态对象</strong>适合每个状态有较复杂行为、需要复用/继承（如 HSM 的父状态默认行为）、或需要按状态注入依赖（音效、动画、网络）。两者可以混用：转移表定规则，状态对象执行副作用。</p>
        <p class="text-slate-600 mb-3 leading-relaxed"><strong>与策略模式一句话区别</strong>：策略是「换一种做法，调用方选」；状态是「换一个身份，行为跟着变且会自动转移到下一个身份」。策略按钮切换音效开关；状态机在角色落地后从 Jump 自动切回 Idle。两者类图几乎相同，区别在意图与转移权。</p>
        <p class="text-slate-600 mb-3 leading-relaxed"><strong>与备忘录模式一句话区别</strong>：备忘录负责「拍快照恢复」，状态模式负责「决定现在能做什么」。想给状态机加撤销（如编辑器、棋局、流程回退），可以让 Context 在每次转移前把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">{ state, data }</code> 存成备忘录；恢复时整组还原，避免手动反推上一个状态。</p>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 状态数量别和「业务数据」混在一起：</strong>状态机只描述「流程阶段」（待支付/已支付/已发货）；金额、商品列表、用户 ID 是 Context 数据，不构成状态。否则状态数会随数据组合爆炸（如「已支付-大额-VIP」），应为少量流程状态 + Context 字段/守卫条件。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>从转移表出发写测试：对每个 (状态 × 事件) 断言「下一状态」或「被拒绝」，这张表驱动的测试能覆盖全部合法/非法路径；状态对象和表驱动实现都应通过同一套表测试。</p></aside>
      </section>

      <!-- 4 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span> 详细适用场景（一）：前端工程</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">前端的状态机比想象中多，而且都和「按钮在什么时候能点、显示什么」直接相关：</p>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>播放器状态</strong>：stopped / playing / paused / buffering；同一「播放/暂停」按钮在不同状态下调用不同方法，进度条只在 playing 时推进。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>请求加载状态</strong>：idle → loading → success | error；loading 时禁用提交、忽略重复点击；error 时展示重试；成功后再提交开启新一轮请求，还要防过期响应覆盖新状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>表单/向导步骤</strong>：step1 → step2 → step3 → submitting → success | failure；每一步可前进/后退，submitting 不可后退，防止重复提交。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拖拽/上传/录制</strong>：idle → dragging → uploading → done | failed，或 recording → paused → stopped；和 UI 按钮、快捷键、计时器天然绑定。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">同一按钮在不同阶段行为不同；需要禁用/防重复提交/进度反馈；异步请求有取消、重试、过期响应；流程步骤多且转移规则明确。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">只有 loading 布尔值且页面很简单（一个 spinner 足够）；纯展示组件、无交互状态；状态之间无转移（仅一个展示枚举）。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">用多个布尔值（isLoading / isSuccess / isError）导致互斥状态同时为真；状态转换写在组件模板的 v-if 嵌套里；loading 时未禁用按钮造成重复提交；未取消旧请求导致旧响应覆盖新状态；状态对象持有组件 ref 无法复用与测试。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>Vue 里可以用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">shallowRef('idle')</code> + 转移表做轻量状态机，也可以用 XState 这类库。核心不变：<strong>把「当前状态」作为唯一事实来源</strong>，按钮事件触发 <code class="bg-purple-100 px-1 rounded text-xs font-mono">send('submit')</code>，由状态机拒绝非法事件，模板只根据 <code class="bg-purple-100 px-1 rounded text-xs font-mono">state</code> 与 <code class="bg-purple-100 px-1 rounded text-xs font-mono">state.matches(...)</code> 渲染。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 不要用布尔字段拼状态：</strong><code class="bg-amber-100 px-1 rounded text-xs font-mono">isLoading = true</code> 与 <code class="bg-amber-100 px-1 rounded text-xs font-mono">isSuccess = true</code> 可以同时成立，模板里的 v-if 就会打架。一个枚举 <code class="bg-amber-100 px-1 rounded text-xs font-mono">status: 'idle' | 'loading' | 'success' | 'error'</code> 或一个状态对象才能保证互斥。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>请求状态机里加一个「请求令牌/序号」：每次发起请求递增序号并记住当前令牌，响应回来时令牌不匹配直接丢弃。这样取消、快速重试、路由切换后的乱序响应都不会污染状态。</p></aside>
      </section>

      <!-- 5 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span> 详细适用场景（二）：后端 · Go（订单 / 工单流转）</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          后端的订单、工单、支付单、审批流本质都是状态机。Go 没有继承，但用接口 + 小 struct 实现状态对象非常自然。下面用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OrderState</code> 接口演示：每个状态决定接受或拒绝事件，接受时调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">o.setState(下一个状态)</code>。
        </p>
        <div class="mb-3"><Code language="go" :code="goStateCode" title="main.go（订单状态机）" /></div>
        <div class="mb-3"><Code language="bash" :code="goOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>并发一致性</strong>：状态判断与写回必须原子。生产代码常用一条带旧状态条件的 UPDATE：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">UPDATE orders SET status='paid' WHERE id=$1 AND status='pending'</code>，影响行数为 0 说明状态已变，返回冲突/重试。状态模式负责领域规则，SQL 条件负责并发守卫。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>转移带副作用</strong>：发货时扣库存、取消时释放库存/退款、支付时记账。把副作用放在服务层或状态对象的回调里，并用同一事务写状态与 outbox 事件，避免状态变了消息丢了。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>幂等与重复事件</strong>：支付回调可能重复投递。终态对同一事件应返回成功或「已处理」，而不是报错；例如已完成的订单再收到 complete 可幂等返回 nil。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态历史</strong>：记录 (order_id, from_state, event, to_state, operator, created_at)，前端可展示物流式时间线，也便于排查非法操作与回放。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">订单/工单/支付/审批有明确阶段与合法转移；需要按状态限制操作权限；需要状态历史、超时自动流转、对账与审计。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">简单 CRUD 的单个 status 字段（只在两三个地方赋值、没有复杂规则）；无转移约束的标签/分类；用状态模式重写所有业务实体只会增加大量样板代码。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">先查状态再更新但不在同一原子操作里（并发下两个请求都以为合法）；状态为字符串散落在各处没有常量/枚举；不同接口各自校验转移，规则不一致；取消订单忘记触发退款/释放库存补偿；对非法转移返回 200 + 空结果，调用方无法感知失败。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>在 Go 里状态对象也可以很轻：<code class="bg-teal-100 px-1 rounded text-xs font-mono">type OrderState interface { Name() string; Pay(*Order) error; ... }</code>，每个状态是无字段 struct，共享单例零分配；真正的数据（Order）放 Context。如果规则可配置（不同业务线不同流程），把转移表放进数据库/配置，用表驱动 FSM 解释执行。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 状态机和数据库事务要一起设计：</strong>「读订单 → 内存状态对象判断 → 写新状态」在并发下会出问题：两个发货请求都从内存读到 paid，都判断合法。正确做法是更新时带上旧状态条件（乐观锁），或在事务里 SELECT ... FOR UPDATE；业务规则在状态对象，一致性由数据库守卫。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>把「允许的操作列表」暴露给前端：<code class="bg-blue-100 px-1 rounded text-xs font-mono">GET /orders/:id</code> 返回 <code class="bg-blue-100 px-1 rounded text-xs font-mono">allowedActions: ['ship', 'cancel']</code>，前端据此渲染按钮，后端仍做最终校验。两边共用同一份转移表，就不必在页面里写 if (status === ...)。</p></aside>
      </section>

      <!-- 6 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span> 详细适用场景（三）：游戏开发 Godot + C#</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">
          游戏角色、敌人、UI 面板、关卡流程几乎都是状态机。Godot 里最经典的落地是<strong>角色状态机（Idle / Run / Jump / Attack）</strong>：每个状态负责进入时播动画、每帧执行逻辑、退出时清理；状态自己决定何时切到下一个状态。
        </p>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>AnimatedState 绑定动画</strong>：Enter() 里播放对应动画（idle/run/jump/attack），Execute() 里处理移动、跳跃落地、攻击计时，Exit() 里停止特效或重置参数。也可用 Godot 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AnimationTree</code> 状态机做表现层，逻辑状态机仍在 C# 中。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>玩家可控 + 锁定</strong>：攻击/受击时进入不可移动状态，持续时间结束自动回 Idle；避免在 _PhysicsProcess 里到处写 if (attacking) return。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>敌人 AI</strong>：Patrol → Chase → Attack → Stagger → Dead；不同敌人复用相同状态类，只是参数不同。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>GameManager / UI 流程</strong>：Menu → Loading → Playing → Paused → GameOver；暂停时只有 Playing 接受游戏输入。</span></li>
        </ul>
        <div class="mb-3"><Code language="csharp" :code="godotStateCode" title="PlayerStateMachine.cs（Godot 4 .NET 角色状态机）" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>状态对象不要持有节点引用</strong>：状态类通过传入的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerController</code> 访问节点；状态本身可以是无字段类/单例，方便复用与单元测试。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Enter / Execute / Exit 成对</strong>：进入时设置动画与参数，退出时清理（停计时器、复位速度修正），避免状态残留影响下一个状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>输入只在逻辑状态机里消费</strong>：_UnhandledInput 只记录意图或调用状态机方法，不在输入回调里直接改状态，便于回放和联网同步。</span></li>
        </ul>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">角色/敌人有多个行为阶段且互相切换；动画与逻辑对应状态；需要暂停、禁用输入、状态专属参数；行为复杂时强烈推荐分层状态机（HSM）。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">纯静态物体、纯数值连续变化（如移动公式、血量插值）；状态只有两个且逻辑一行（开门/关门）。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">在 _PhysicsProcess 里堆 if (isJumping) / if (isAttacking) / if (isHurt)；状态切换忘记调用 Exit 导致计时器/速度残留；状态类持有另一状态节点引用形成循环；动画事件名与状态名不一致导致播不出；在状态里直接改全局 UI 造成耦合。</td></tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>和 Vue 里的「页面/组件状态」同构：游戏 Idle/Run/Jump/Attack ≈ 前端 idle/loading/success/error；只是游戏每帧调用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Execute(delta)</code>，而前端由用户事件驱动。两者的 Exit 清理都同样重要（组件卸载清理 timer，状态退出清理计时器）。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 别忽略「落地判定」这样的边界条件：</strong>JumpState 只在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">IsOnFloor() &amp;&amp; Velocity.Y &gt;= 0</code> 时切回地面状态；如果起跳当帧就判定落地会立刻回 Idle。状态切换条件写错了，表现为角色抽搐、动画闪烁，通常不是渲染问题而是状态机边界问题。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>状态多了以后（Dead、Stagger、Dodge、Climb 都继承「地面状态」），用<strong>层次状态机 HSM</strong>：父状态统一处理重力/受击/死亡，子状态只写差异化逻辑；或直接用 Godot 的 AnimationTree + State 节点管理表现，避免把状态图做成面条。</p></aside>
      </section>

      <!-- 7 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span> 详细适用场景（四）：日常工程与模式关系</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">日常工程里的状态机同样常见：红绿灯、自动售货机、CI/CD 流水线（queued → running → success/failed → canceled）、审批流（草稿 → 待审批 → 已通过/已驳回 → 已归档）、发布系统（开发中 → 灰度 → 全量 → 回滚）、工单系统、支付对账。它们共同点是：<strong>流程有阶段、每个阶段允许的操作不同、需要留痕</strong>。</p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead><tr class="bg-slate-100 text-left"><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">维度</th><th class="px-3 py-2 border border-slate-200 font-semibold text-slate-700">说明</th></tr></thead>
            <tbody class="text-slate-600">
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-emerald-700">何时用</td><td class="px-3 py-2 border border-slate-200">流程可画成状态图；操作是否允许取决于当前阶段；需要拒绝非法操作、记录流转历史、自动超时流转。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-amber-700">何时别用</td><td class="px-3 py-2 border border-slate-200">一次性脚本、没有阶段约束的批处理；只是记录「最新一次结果」而非互斥阶段；需求尚未稳定且状态图天天改（先用简单枚举，等稳定后重构）。</td></tr>
              <tr><td class="px-3 py-2 border border-slate-200 font-semibold text-rose-700">常见误用</td><td class="px-3 py-2 border border-slate-200">把「状态」和「事件」命名混为一项（state = 'cancelled' 写成方法名 cancel 里改）；没有终态导致流程可被反复激活；多处重复写转移规则；只存当前状态不存历史无法审计；用一个大 switch 每次新增阶段都改同一函数。</td></tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">与其他模式的关系速览</h3>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>策略 Strategy</strong>：结构像，意图不同。策略由客户端选择、互不转移；状态由事件驱动、自动转移。若某个状态内部有多种算法（如 Idle 的「待机动作」随机策略），状态可以委托给策略对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>备忘录 Memento</strong>：为状态机增加「回退一步」或存档：每次转移前保存 Context 与当前状态对象的快照，恢复时直接还原，不必写反向转移。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>命令 Command</strong>：上一节讲过。命令描述动作，状态决定动作是否被接受；在游戏里命令触发事件，状态机处理状态转移，两者搭配可实现可回放输入。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>观察者 Observer</strong>：状态转移后通知 UI 刷新、写日志、发事件（订单已支付 → 通知仓库）；状态机负责「何时变」，观察者负责「变了之后通知谁」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>责任链 Chain of Responsibility</strong>：可作为状态机内部的事件处理链（审批流：金额大→经理审批→总监审批）；责任链横向分派请求，状态机纵向管理生命周期。</span></li>
        </ul>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-3"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把状态机画成图（Mermaid / 状态表）放进仓库，和代码一起评审；一旦需求新增状态，先改转移表与图，再改实现与测试。图和表比口头约定可靠得多。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>这和前端路由守卫/表单向导一样：<code class="bg-purple-100 px-1 rounded text-xs font-mono">/checkout</code> 在没有购物车时会被重定向，相当于状态机拒绝非法转移。与其在每个页面写 if (cart.length === 0) router.push('/')，不如把「当前阶段 + 允许事件」集中在状态机里。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>地铁闸机：进站前（无票）→ 刷票后（进站）→ 出站后（已出站），「进站」动作在已进站时会被闸机拒绝。每个阶段允许的动作不同，拒绝理由也明确；这就是一台现实中的状态机，状态模式就是把它写成代码的方式。</p></aside>
      </section>

      <!-- 8 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span> 动画演示一：交互式订单状态机（合法转移 / 非法拒绝）</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">当前高亮节点就是 Context 持有的状态对象。点击下方事件按钮：<strong>合法转移</strong>会让请求包沿路径移动、节点高亮切换、Context 行为描述同步变化；<strong>非法事件</strong>会弹出红色「不允许」提示并记录拒绝日志，状态不变。</p>
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">🧭 当前状态: {{ orderCurrentLabel }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">🔄 最近转移: {{ orderLastTransition || '—' }}</span>
          <span class="bg-violet-50 text-violet-700 px-2 py-1 rounded-full">📜 日志: {{ orderLog.length }} 条</span>
          <span class="bg-amber-50 text-amber-700 px-2 py-1 rounded-full">{{ orderAuto ? '🤖 自动演示中…' : '👆 点击事件按钮' }}</span>
        </div>
        <div class="flex flex-wrap gap-2 mb-3">
          <button v-for="ev in orderEvents" :key="ev.id" class="px-3 py-1.5 rounded-lg text-sm font-medium border transition-all duration-150 active:scale-95" :class="orderActiveEvent === ev.id ? 'bg-cyan-500 text-white border-cyan-500 shadow-md' : 'bg-white text-slate-700 border-slate-200 hover:border-cyan-400 hover:text-cyan-700'" :disabled="orderAuto" @click="dispatchOrder(ev.id)">{{ ev.label }}</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-white hover:bg-slate-700 active:scale-95 transition-all duration-150 disabled:opacity-40" :disabled="orderAuto" @click="autoOrder">▶ 自动演示</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 active:scale-95 transition-all duration-150" @click="resetOrder">↺ 重置</button>
        </div>
        <div v-if="orderError" class="mb-3 bg-rose-50 border border-rose-300 text-rose-700 rounded-xl px-3 py-2 text-sm font-medium animate-bounce">{{ orderError }}</div>
        <div class="relative bg-linear-to-br from-slate-50 to-blue-50 border border-slate-200 rounded-xl p-3 mb-4 h-62 overflow-hidden">
          <div v-for="node in orderNodes" :key="node.id" class="absolute rounded-xl border-2 p-2 text-center bg-white transition-all duration-500" :style="{ left: node.left + '%', top: node.top + '%', width: '18%' }" :class="orderState === node.id ? 'border-cyan-400 bg-cyan-50 shadow-lg scale-105 z-10' : (node.id === 'canceled' || node.id === 'done' ? 'border-slate-200 opacity-80' : 'border-slate-200')">
            <p class="text-xl leading-none">{{ node.icon }}</p>
            <p class="text-xs font-semibold text-slate-700 mt-1">{{ node.label }}</p>
            <span v-if="orderState === node.id" class="inline-block mt-1 text-[9px] bg-cyan-500 text-white px-1.5 py-0.5 rounded-full">当前状态</span>
          </div>
          <div class="absolute text-[10px] text-slate-400 text-center leading-tight transition-all duration-500" style="left: 21%; top: 30%; width: 6%">→<br>支付</div>
          <div class="absolute text-[10px] text-slate-400 text-center leading-tight transition-all duration-500" style="left: 47%; top: 30%; width: 6%">→<br>发货</div>
          <div class="absolute text-[10px] text-slate-400 text-center leading-tight transition-all duration-500" style="left: 73%; top: 30%; width: 6%">→<br>完成</div>
          <div class="absolute text-[10px] text-slate-400 leading-tight transition-all duration-500" style="left: 9%; top: 53%">取消 ↘</div>
          <div class="absolute text-[10px] text-slate-400 leading-tight transition-all duration-500" style="left: 35%; top: 53%">取消 ↘</div>
          <div class="absolute z-20 px-2 py-0.5 rounded-full bg-cyan-500 text-white text-[10px] font-semibold shadow transition-all duration-500 -translate-x-1/2 whitespace-nowrap" :style="{ left: orderTokenLeft + '%', top: orderTokenTop + '%' }">{{ orderTokenText }}</div>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-3"><p class="text-sm text-slate-700 leading-relaxed"><strong>Context 行为：</strong>{{ orderBehavior }}</p></div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-3">
          <p class="text-xs font-semibold text-slate-600 mb-1">📜 事件日志（新事件在最上面）</p>
          <div v-if="orderLog.length === 0" class="text-xs text-slate-400">还没有操作，点击「支付」试试；或先点「取消」再看终态下的拒绝。</div>
          <ul v-else class="space-y-1"><li v-for="(item, i) in orderLog" :key="i" class="text-xs font-mono" :class="item.startsWith('✓') ? 'text-emerald-700' : 'text-rose-600'">{{ item }}</li></ul>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 注意非法事件不是「什么都不做」：</strong>动画里非法事件会拒绝并写日志；真实业务中也要明确返回错误（如 409 Conflict + 当前状态），否则调用方会误以为操作成功，后续重试或对账都会出问题。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 观察点：</strong>试着在「已发货」点「取消」、在「已完成」点任何事件。终态没有任何出边，状态机天然保证已完成的订单不会被再次操作，也不需要到处写 <code class="bg-blue-100 px-1 rounded text-xs font-mono">if (status !== 'done')</code>。</p></aside>
      </section>

      <!-- 9 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span> 动画演示二：同一动作不同结果 + if/else 对比状态对象委派</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">点「播放 / 暂停」这个<strong>同一个按钮</strong>：停止态调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StoppedState.play()</code>，播放态调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayingState.pause()</code>，暂停态调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PausedState.play()</code>。右侧同时对比：if/else 写法如何高亮分支，以及 State 对象如何高亮被委派的类。点击「新增 Buffering 状态」看看两种写法要改多少。</p>
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">🧭 当前状态: {{ playerStateLabel }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">📊 进度: {{ playerProgress }}%</span>
          <span class="bg-violet-50 text-violet-700 px-2 py-1 rounded-full">🪄 委派: {{ playerActiveHandler || '—' }}</span>
          <span class="bg-amber-50 text-amber-700 px-2 py-1 rounded-full">{{ playerAuto ? '🤖 自动演示中…' : '👆 同一按钮，不同状态' }}</span>
        </div>
        <div class="flex flex-wrap gap-2 mb-3">
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-cyan-500 text-white hover:bg-cyan-600 active:scale-95 transition-all duration-150 disabled:opacity-40" :disabled="playerAuto" @click="playerPlayPause">▶ 播放 / ⏸ 暂停（同一动作）</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-rose-500 text-white hover:bg-rose-600 active:scale-95 transition-all duration-150 disabled:opacity-40" :disabled="playerAuto" @click="playerStop">⏹ 停止</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium border transition-all duration-150 active:scale-95" :class="playerBuffering ? 'bg-amber-100 border-amber-400 text-amber-800' : 'bg-white border-slate-200 text-slate-700 hover:border-amber-400'" @click="playerBuffering = !playerBuffering">🧪 新增 Buffering 状态：{{ playerBuffering ? '已开启' : '关闭' }}</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-800 text-white hover:bg-slate-700 active:scale-95 transition-all duration-150 disabled:opacity-40" :disabled="playerAuto" @click="autoPlayer">▶ 自动演示</button>
          <button class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 active:scale-95 transition-all duration-150" @click="resetPlayer">↺ 重置</button>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-4"><p class="text-sm text-slate-700 leading-relaxed">{{ playerResult }}</p></div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
            <p class="text-sm font-semibold text-slate-700 mb-2">🎧 Context · Player（只把动作委托给当前状态）</p>
            <div class="grid grid-cols-3 gap-2 mb-3">
              <div v-for="st in playerStates" :key="st.id" class="rounded-lg border-2 p-2 text-center bg-white transition-all duration-500" :class="playerState === st.id ? 'border-cyan-400 bg-cyan-50 shadow-md scale-105' : 'border-slate-200'">
                <p class="text-xl leading-none">{{ st.icon }}</p>
                <p class="text-[11px] font-semibold text-slate-700 mt-1">{{ st.label }}</p>
                <p class="text-[10px] text-slate-500">{{ st.desc }}</p>
              </div>
            </div>
            <div class="h-3 bg-slate-200 rounded-full overflow-hidden mb-2"><div class="h-full bg-linear-to-r from-cyan-400 to-violet-500 transition-all duration-300" :style="{ width: playerProgress + '%' }"></div></div>
            <p class="text-[11px] text-slate-500">进度 {{ playerProgress }}% · {{ playerState === 'playing' ? '播放中…' : playerState === 'paused' ? '已暂停（保留进度）' : '已停止' }} · 每次操作只改状态对象，不写 if/else。</p>
          </div>
          <div class="space-y-3">
            <div class="rounded-xl border p-3 transition-all duration-500" :class="playerBuffering ? 'border-amber-300 bg-amber-50' : 'border-slate-200 bg-white'">
              <div class="flex items-center justify-between mb-2"><p class="text-xs font-semibold text-rose-700">❌ if / else 分支写法</p><span class="text-[10px] px-1.5 py-0.5 rounded-full" :class="playerBuffering ? 'bg-rose-100 text-rose-700' : 'bg-slate-100 text-slate-500'">{{ playerBuffering ? '新增状态需改 4 处' : '3 个分支' }}</span></div>
              <div class="space-y-1">
                <div v-for="(b, i) in branchList" :key="i" class="font-mono text-[11px] px-2 py-1 rounded transition-all duration-500" :class="i === activeBranch ? 'bg-rose-200 text-rose-900 font-semibold' : (i === 3 ? 'bg-amber-100 text-amber-800 border border-dashed border-amber-400' : 'bg-slate-50 text-slate-600')"><span>{{ b.cond }}</span><span class="text-slate-400"> → </span><span>{{ b.body }}</span></div>
              </div>
            </div>
            <div class="rounded-xl border p-3 transition-all duration-500" :class="playerBuffering ? 'border-emerald-300 bg-emerald-50' : 'border-slate-200 bg-white'">
              <div class="flex items-center justify-between mb-2"><p class="text-xs font-semibold text-emerald-700">✅ State 对象委派</p><span class="text-[10px] px-1.5 py-0.5 rounded-full" :class="playerBuffering ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-500'">{{ playerBuffering ? '只需新增 1 个类' : '3 个状态类' }}</span></div>
              <div class="space-y-1">
                <div v-for="c in stateClasses" :key="c.name" class="flex items-center justify-between gap-2 font-mono text-[11px] px-2 py-1 rounded border transition-all duration-500" :class="playerActiveHandler.startsWith(c.name) ? 'bg-emerald-200 border-emerald-400 text-emerald-900 font-semibold' : (c.state === 'buffering' ? 'bg-amber-50 border-dashed border-amber-400 text-amber-800' : 'bg-white border-slate-200 text-slate-600')"><span>{{ c.name }}</span><span>{{ c.method }}</span></div>
              </div>
              <p class="text-[10px] text-slate-500 mt-2">新增 Buffering 时，Context 的 playPause() / stop() 零改动。</p>
            </div>
          </div>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 mb-3">
          <p class="text-xs font-semibold text-slate-600 mb-1">🗂️ 操作日志</p>
          <div v-if="playerLog.length === 0" class="text-xs text-slate-400">还没有操作记录</div>
          <ul v-else class="space-y-1"><li v-for="(item, i) in playerLog" :key="i" class="text-xs text-slate-600 font-mono">{{ item }}</li></ul>
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>这就是 UI 组件事件处理器「看起来是同一个 @click，实际行为取决于状态」的本质。把行为写进状态对象/转移表后，模板只需要 <code class="bg-purple-100 px-1 rounded text-xs font-mono">@click="player.toggle()"</code>；按钮文案也可以由状态决定（stopped/paused 显示「播放」，playing 显示「暂停」）。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-3"><p class="text-sm text-emerald-800"><strong>✅ 观察结论：</strong>if/else 写法在新增 Buffering 时要在 play / pause / stop / ended 四处补分支；State 写法只需新增一个 BufferingState 类并在它自己负责「什么时候离开 Buffering」，已有状态类与 Context 都不必修改——这就是开闭原则。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>注意进度条只在 playing 态由定时器推进，进入 paused 停止推进但不清零，stop 才清零；这与动画一「OrderContext 决定行为，状态对象决定转移」是同一个模型。</p></aside>
      </section>

      <!-- 10 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span> 实现代码一：State 模式订单状态机（TypeScript）</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">完整可运行程序（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">npx tsx order.ts</code>）：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OrderContext</code> 只持有当前状态与历史，所有规则下沉到五个状态类。非法事件由当前状态返回「不允许」，合法事件自行切换到下一个状态。</p>
        <div class="mb-3"><Code language="ts" :code="orderCode" title="OrderState.ts（完整可运行）" /></div>
        <div class="mb-3"><Code language="bash" :code="orderOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>每个状态类只关心自己</strong>：PendingState 写清「哪两个事件合法、各自去哪」；Done/Canceled 所有方法都拒绝，终态的封闭性一目了然。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Context 无 if/switch</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pay()</code> 只写 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">this.state.pay(this)</code>；新增状态无需修改 Context。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>转移记录在 Context</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">transition(next, action)</code> 统一写入历史；生产代码可在这里加日志、发领域事件、保存快照。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>可扩展为售货机</strong>：把状态换成 Idle / HasCoin / Sold / OutOfStock，事件换成 insertCoin / select / refund，结构完全一致。</span></li>
        </ul>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>真实项目里把「拒绝」从 console.log 换成抛出自定义 <code class="bg-blue-100 px-1 rounded text-xs font-mono">InvalidTransitionError</code>（带 from/to/event）或返回 Result，让上层映射成 HTTP 409/400；同时把状态名做成常量/枚举，避免字符串拼写错误。</p></aside>
      </section>

      <!-- 11 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span> 实现代码二：表驱动 FSM + 播放器（TypeScript）</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">同一个状态机也可以不写五个类，而是把所有转移写成一张表。下面把动画二的播放器做成表驱动 FSM：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">playPause</code> 动作在 stopped / playing / paused 三行分别映射到 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">play()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">pause()</code> / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">play()</code>，不同状态不同结果由数据直接表达。</p>
        <div class="mb-3"><Code language="ts" :code="playerFsmCode" title="PlayerFsm.ts（完整可运行）" /></div>
        <div class="mb-3"><Code language="bash" :code="playerOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>表驱动优点</strong>：新增状态 = 加一行；新增事件 = 加一列；整张表可导出为 JSON/数据库配置，甚至做成可视化编辑器；非法转移天然就是「表里没有这一格」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>表驱动代价</strong>：每个状态的行为都浓缩成字符串/回调，复杂副作用会撑爆表；需要动画/计时器/依赖注入时，转成 State 对象更清晰。实践中最常见是「表定规则，状态对象执行」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类型安全</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Record&lt;State, Partial&lt;Record&lt;Action, Transition&gt;&gt;&gt;</code> 在编译期约束状态与动作名，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Partial</code> 表示某些事件在该状态下无转移。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ effect 字段别变成迷你字符串语言：</strong>表里写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">'ctx.state = playing'</code> 再 eval 很危险；应当存纯数据 + 有限动作名，由解释器 switch 分发回调，或存函数引用（仅内存里可序列化问题需另处理）。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>写一个通用的 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">can(state, action)</code> 与 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">next(state, action)</code>，前端按钮禁用、后端权限校验、测试断言都基于同一张表，规则永远不会三处不一致。</p></aside>
      </section>

      <!-- 12 -->
      <section id="sec-12" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">12</span> 实现代码三：请求加载状态机——异步、取消与过期响应（TypeScript）</h2>
        <p class="text-slate-600 mb-3 leading-relaxed">这是前端最实用的一个状态机：<strong>空闲 → 加载中 → 成功 | 失败</strong>，并处理重试、取消和「过期响应」。关键是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AbortToken</code>：每次请求生成新令牌，响应回来时令牌不匹配或已取消就直接丢弃，防止旧请求污染新状态。基类 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">RequestState</code> 默认拒绝所有事件，各状态只重写自己允许的事件。</p>
        <div class="mb-3"><Code language="ts" :code="requestCode" title="RequestMachine.ts（完整可运行）" /></div>
        <div class="mb-3"><Code language="bash" :code="requestOutput" title="📟 Output" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>默认拒绝减少样板</strong>：基类给所有动作一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">invalid()</code> 实现，状态类只写合法事件；新增事件时也不会漏写某些状态的默认行为。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>loading 中重复 start 被拒</strong>：输出的 `<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">[reject] 加载中.start() 不允许</code>` 就是防重复提交的来源，而不是在组件里写 if (loading) return。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>取消后过期响应被忽略</strong>：第 4 步输出仍为「空闲」，说明取消令牌生效，旧 Promise 的 resolve/reject 不会把状态改回去；生产里还应真正 abort fetch（AbortController）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>重试是失败状态自己的事</strong>：ErrorState 允许 retry 与 start，二者都进入 begin('retry'/'start')；SuccessState 只允许 start 发起新一轮请求。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 异步回调里不能直接改状态：</strong>Promise.then 回调执行时，Context 可能已经被用户取消或开启了新请求。所以回调必须<strong>先验证令牌/版本</strong>，再通过状态对象的事件方法（<code class="bg-amber-100 px-1 rounded text-xs font-mono">this.state.success(...)</code>）流转；直接写 <code class="bg-amber-100 px-1 rounded text-xs font-mono">this.state = new SuccessState()</code> 会绕过状态校验，让旧响应覆盖新状态。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>同样的模式在后端表现为 <code class="bg-teal-100 px-1 rounded text-xs font-mono">context.Context</code> 取消与「请求版本号」：handler 启动子任务时带 ctx，上游断开后 ctx.Done 关闭，子任务检查 err 丢弃结果；数据库更新带 <code class="bg-teal-100 px-1 rounded text-xs font-mono">WHERE version = ?</code> 防止旧结果覆盖。</p></aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>在 Vue 里把 RequestContext 包进 <code class="bg-purple-100 px-1 rounded text-xs font-mono">shallowRef</code> 或放进 composable，暴露 <code class="bg-purple-100 px-1 rounded text-xs font-mono">state</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">data</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">error</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">submit()</code>、<code class="bg-purple-100 px-1 rounded text-xs font-mono">cancel()</code>；组件卸载时调用 cancel，模板只根据 <code class="bg-purple-100 px-1 rounded text-xs font-mono">state</code> 渲染，无需再拼 isLoading / isError 多个布尔值。</p></aside>
      </section>

      <!-- 13 -->
      <section id="sec-13" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">13</span> 常见错误：状态模式写错比不写更乱</h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>状态切换散落各处</strong>：有的地方 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ctx.state = new PaidState()</code> 写在 UI 组件里、有的写在 service 里，状态对象失去意义，规则无法统一校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用多个布尔值代替一个状态</strong>：isLoading、isSuccess、isError 可以同时为真，v-if 互相打架；永远只用一个状态字段或状态对象。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>状态对象持有业务数据或外部引用</strong>：PendingState 上存 orderId / DOM 引用，换订单或复用时数据串味；共享数据放 Context。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>非法事件静默忽略</strong>：既不抛错也不返回结果，调用方以为成功了；至少返回明确错误并记录日志，方便排查与对账。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>终态还能出去</strong>：completed 还能变 paid、canceled 还能发货；终态必须没有出边，否则对账、审计、权限全不可靠。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>把并发当顺序</strong>：内存里判断合法、写库时不带旧状态条件，两个请求都通过校验；数据库层用乐观锁或行锁守卫。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>异步回调直接改 state</strong>：旧请求回来直接覆盖新状态；必须校验请求令牌/版本，或由状态方法处理并忽略过期回调。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>状态爆炸不做层次化</strong>：Idle/Run/Jump/Attack × 是否受击/是否中毒/是否加速，组合成几十个状态；用层次状态机（父状态统一处理公共行为）或把正交特性拆成独立字段/组件。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>和策略模式傻傻分不清</strong>：选了策略后会互相转移，或者客户端调用方去手动转移状态——前者是状态，后者是策略，混用导致职责混乱。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>退场不清理</strong>：游戏退出攻击态没停计时器、播放器暂停没停进度定时器、组件卸载没取消请求与定时器——状态模式最容易漏的是 Exit/onUnmounted 清理。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 状态模式不是「每个字段都包一个类」：</strong>只有会改变对象行为、且转移规则重要的流程才值得建状态机。一个普通 CRUD 的 status 字段、一个单纯开关，用枚举 + 少量校验函数更直接；过度建模会让代码量翻倍且难以阅读。</p></aside>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-amber-800"><strong>⚠️ 转移规则要单一来源：</strong>前端按钮禁用一套 if、后端接口校验一套 if、测试再写一套，三套迟早不一致。把转移表作为唯一来源：前端读表渲染可操作按钮，后端执行前查同一张表（或共享同一份 JSON 配置），测试遍历这张表。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4 mb-3"><p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>三层测试：① 转移表测试（每个状态 × 每个事件，断言下一状态或拒绝）；② 状态对象测试（进入/退出副作用成对、非法事件不改变状态）；③ 异步竞态测试（loading 中取消后旧响应到达，状态仍为 idle/新状态）。</p></aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-xl p-4"><p class="text-sm text-blue-800"><strong>💡 提示：</strong>状态机与命令模式经常组合：命令负责「把用户意图对象化」（可撤销、可录制），状态机负责「此刻是否接受这个意图以及转移到哪」。游戏输入回放、订单审批撤销、表单向导都可以这样组合。</p></aside>
      </section>

      <!-- 14 -->
      <section id="sec-14" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2"><span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">14</span> 小结：状态模式速查卡</h2>
        <div class="mb-4"><Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" /></div>
        <ul class="space-y-1.5 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：把每种状态封装成实现同一接口的对象，Context 把动作委托给当前状态，状态自己决定接受/拒绝以及下一个状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三角色</strong>：Context（持有状态与共享数据、委托入口）、State 接口（当前状态可响应的事件）、ConcreteState（行为 + 转移 + 拒绝）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两种实现</strong>：状态对象（行为复杂、需要复用/注入）与表驱动 FSM（状态多、行为简单、需要配置化）；可混用「表定规则，对象执行」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三个邻居</strong>：策略是外部选算法、互不转移；备忘录拍快照、可给状态机加撤销/存档；命令对象化动作、由状态决定是否接受。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三条纪律</strong>：状态互斥用单一枚举/对象；非法事件显式拒绝并记录；转移表单一来源（前端、后端、测试共用）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>场景落地</strong>：前端播放器 / 请求加载 / 表单向导；Go 订单与工单流转（配合 SQL 乐观锁）；Godot 角色 Idle/Run/Jump/Attack 状态机；红绿灯、售货机、CI 流水线与审批流。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">状态模式与上一节<Link :route="'Command'" text="命令模式 Command" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />是一对好搭档：命令把一次动作对象化，状态机决定此刻能接受哪些动作、如何流转。再往下一个模式看<Link :route="'TemplateMethod'" text="模板方法模式 Template Method" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />，了解如何把算法骨架固定、把步骤留给子类。</p>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong>把状态模式记成「<strong>每个状态是一张岗位说明书</strong>」：同一件「来访者按铃」的事，在前台（Idle）是登记、在面试（Playing）是转接、在会议室（Paused）是通知等待；每张说明书自己写清「什么情况转去哪个岗位」，你不需要在大厅贴满 if/else 告示。</p></aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong>记三个要点：<code class="bg-teal-100 px-1 rounded text-xs font-mono">OrderState interface</code> 把规则下沉到小 struct；<code class="bg-teal-100 px-1 rounded text-xs font-mono">UPDATE ... WHERE status = 旧状态</code> 守并发；状态历史表留审计。前端拿同一张转移表渲染「允许的操作」，后端最终校验。</p></aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-3"><p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong>状态模式像机场登机流程：值机 → 安检 → 候机 → 登机 → 已起飞，每一站只处理自己该做的事，错过安检无法直接登机；每站都清楚下一站去哪，最终状态「已起飞」不再接受值机。</p></aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-xl p-4"><p class="text-sm text-emerald-800"><strong>✅ 下一步：</strong>回到<Link :route="'Command'" text="命令模式" animation="none" size="small" class="p-0! text-emerald-700! font-normal! bg-transparent! border-none! inline! hover:text-emerald-800!" />复习「动作如何对象化与撤销」，或继续下一节<Link :route="'TemplateMethod'" text="模板方法模式" animation="none" size="small" class="p-0! text-emerald-700! font-normal! bg-transparent! border-none! inline! hover:text-emerald-800!" />。</p></aside>
      </section>
    </main>

    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Command'" text="← 上一节：命令模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'TemplateMethod'" text="下一节：模板方法模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, computed, onUnmounted } from 'vue'

const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '状态转移表与模式关系' },
  { id: 'sec-4', name: '适用场景 · 前端' },
  { id: 'sec-5', name: '适用场景 · 后端 Go' },
  { id: 'sec-6', name: '适用场景 · 游戏 Godot+C#' },
  { id: 'sec-7', name: '适用场景 · 日常工程' },
  { id: 'sec-8', name: '动画一：订单状态机' },
  { id: 'sec-9', name: '动画二：同一动作不同状态' },
  { id: 'sec-10', name: '实现代码一：State 订单' },
  { id: 'sec-11', name: '实现代码二：表驱动 FSM' },
  { id: 'sec-12', name: '实现代码三：请求加载状态机' },
  { id: 'sec-13', name: '常见错误' },
  { id: 'sec-14', name: '小结' },
]

// ===================== 概念与结构文本 =====================
const conceptDiagram = `              事件 event（支付 / 发货 / 暂停 / 跳跃 / 请求完成）
                              │
                              ▼
   ┌────────────────────────────────────────────────────────┐
   │  Context（订单 / 播放器 / 角色 / 请求）                  │
   │  - state: State                                        │
   │  + pay() { this.state.pay(this) }   ← 只委托，无 if/switch│
   └────────────────────────────────────────────────────────┘
                              │ 委托当前状态对象
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌──────────────┐
   │PendingState │     │  PaidState  │     │ CanceledState│
   │ pay()  ──▶  │     │ ship() ──▶  │     │ 全部拒绝      │
   └─────────────┘     └─────────────┘     └──────────────┘
   每个状态类决定：事件在当前状态做什么 + 是否切换到下一个状态对象`

const umlDiagram = `┌──────────────┐  委托  ┌─────────────────────┐  实现  ┌──────────────────────┐
│   Context    │──────▶ │  State <<interface>> │◀──────│   ConcreteStateA     │
│ - state:State│        │ + pay()              │       │ + pay(ctx) { ...;    │
│ + pay()      │        │ + ship()             │       │   ctx.setState(B) }  │
│ + setState() │        └─────────────────────┘       └──────────────────────┘
└──────────────┘                 ▲                              │
                                 │                              │ 持有 Context 引用
                                 └──────────────────────────────┘
  转移权在 ConcreteState：合法事件调用 ctx.setState(next)；非法事件拒绝。
  Context 不认识任何具体状态类，只认识 State 接口。`

const skeletonCode = `interface State {
  readonly name: string
  handle(ctx: Context): void
}
class Context {
  private state: State
  constructor(initial: State) { this.state = initial }
  get current() { return this.state.name }
  setState(next: State) {
    console.log('状态: ' + this.state.name + ' -> ' + next.name)
    this.state = next
  }
  // Context 只做委托：不写 if (state === ...)
  handle() { this.state.handle(this) }
}
class IdleState implements State {
  readonly name = '空闲'
  handle(ctx: Context) {
    console.log('开始工作')
    ctx.setState(new WorkingState()) // 状态自己决定下一个状态
  }
}
class WorkingState implements State {
  readonly name = '工作中'
  handle(ctx: Context) {
    console.log('完成工作')
    ctx.setState(new IdleState())
  }
}
const ctx = new Context(new IdleState())
ctx.handle() // 空闲 -> 工作中
ctx.handle() // 工作中 -> 空闲
// 若动作非法，可以在状态里拒绝：
// class BusyState { handle(ctx: Context) { console.log('忙碌中，忽略 handle'); } }`

const goStateCode = `package main
import "fmt"
type OrderState interface {
	Name() string
	Pay(*Order) error
	Ship(*Order) error
	Cancel(*Order) error
}
type Order struct{ state OrderState }
func (o *Order) State() string          { return o.state.Name() }
func (o *Order) setState(s OrderState)  { o.state = s }
func (o *Order) Pay() error             { return o.state.Pay(o) }
func (o *Order) Ship() error            { return o.state.Ship(o) }
func (o *Order) Cancel() error          { return o.state.Cancel(o) }
type Pending struct{}
func (Pending) Name() string           { return "pending" }
func (Pending) Pay(o *Order) error     { o.setState(Paid{}); return nil }
func (Pending) Ship(o *Order) error    { return fmt.Errorf("ship not allowed in pending") }
func (Pending) Cancel(o *Order) error  { o.setState(Canceled{}); return nil }
type Paid struct{}
func (Paid) Name() string              { return "paid" }
func (Paid) Pay(o *Order) error        { return fmt.Errorf("pay not allowed in paid") }
func (Paid) Ship(o *Order) error       { o.setState(Shipped{}); return nil }
func (Paid) Cancel(o *Order) error     { o.setState(Canceled{}); return nil }
type Shipped struct{}
func (Shipped) Name() string           { return "shipped" }
func (Shipped) Pay(o *Order) error     { return fmt.Errorf("pay not allowed in shipped") }
func (Shipped) Ship(o *Order) error    { return fmt.Errorf("ship not allowed in shipped") }
func (Shipped) Cancel(o *Order) error  { return fmt.Errorf("cancel not allowed in shipped") }
type Canceled struct{}
func (Canceled) Name() string          { return "canceled" }
func (Canceled) Pay(o *Order) error    { return fmt.Errorf("pay not allowed in canceled") }
func (Canceled) Ship(o *Order) error   { return fmt.Errorf("ship not allowed in canceled") }
func (Canceled) Cancel(o *Order) error { return fmt.Errorf("cancel not allowed in canceled") }
func main() {
	o := &Order{state: Pending{}}
	fmt.Println("start:", o.State())
	if err := o.Ship(); err != nil { fmt.Println("reject:", err) }
	o.Pay()
	fmt.Println("after pay:", o.State())
	o.Ship()
	fmt.Println("after ship:", o.State())
	if err := o.Cancel(); err != nil { fmt.Println("reject:", err) }
}`

const goOutput = `start: pending
reject: ship not allowed in pending
after pay: paid
after ship: shipped
reject: cancel not allowed in shipped`

const godotStateCode = `using Godot;
public interface IPlayerState
{
    string Name { get; }
    void Enter(PlayerController p);
    void Execute(PlayerController p, float delta);
    void Exit(PlayerController p);
}
public sealed class IdleState : IPlayerState
{
    public string Name => "idle";
    public void Enter(PlayerController p) => p.PlayAnim("idle");
    public void Execute(PlayerController p, float delta)
    {
        if (p.AttackPressed()) { p.SetState(new AttackState()); return; }
        if (p.JumpPressed()) { p.SetState(new JumpState()); return; }
        if (p.MoveAxis != 0) p.SetState(new RunState());
    }
    public void Exit(PlayerController p) { }
}
public sealed class RunState : IPlayerState
{
    public string Name => "run";
    public void Enter(PlayerController p) => p.PlayAnim("run");
    public void Execute(PlayerController p, float delta)
    {
        p.Move(delta);
        if (p.AttackPressed()) { p.SetState(new AttackState()); return; }
        if (p.JumpPressed()) { p.SetState(new JumpState()); return; }
        if (p.MoveAxis == 0) p.SetState(new IdleState());
    }
    public void Exit(PlayerController p) { }
}
public sealed class JumpState : IPlayerState
{
    public string Name => "jump";
    public void Enter(PlayerController p) { p.PlayAnim("jump"); p.ApplyJumpImpulse(); }
    public void Execute(PlayerController p, float delta)
    {
        p.Move(delta);
        if (p.IsOnFloor() && p.Velocity.Y >= 0)
            p.SetState(p.MoveAxis != 0 ? new RunState() : new IdleState());
    }
    public void Exit(PlayerController p) { }
}
public sealed class AttackState : IPlayerState
{
    public string Name => "attack";
    public void Enter(PlayerController p) { p.PlayAnim("attack"); p.AttackTimer = 0.35f; }
    public void Execute(PlayerController p, float delta)
    {
        p.AttackTimer -= delta;
        if (p.AttackTimer <= 0) p.SetState(new IdleState());
    }
    public void Exit(PlayerController p) { }
}
public partial class PlayerController : CharacterBody2D
{
    [Export] public float MoveSpeed = 180f;
    public AnimatedSprite2D Anim = null!;
    public float AttackTimer;
    private IPlayerState _state = new IdleState();
    public float MoveAxis => Input.GetAxis("move_left", "move_right");
    public bool JumpPressed() => Input.IsActionJustPressed("jump");
    public bool AttackPressed() => Input.IsActionJustPressed("attack");
    public override void _Ready()
    {
        Anim = GetNode<AnimatedSprite2D>("AnimatedSprite2D");
        _state.Enter(this);
    }
    public override void _PhysicsProcess(double delta) => _state.Execute(this, (float)delta);
    public void SetState(IPlayerState next)
    {
        _state.Exit(this);
        _state = next;
        _state.Enter(this);
    }
    public void PlayAnim(string name) => Anim.Play(name); // idle / run / jump / attack
    public void ApplyJumpImpulse() => Velocity = new Vector2(Velocity.X, -420f);
    public void Move(float delta)
    {
        Velocity = new Vector2(MoveAxis * MoveSpeed, Velocity.Y + 1200f * delta);
        MoveAndSlide();
    }
}`

const orderCode = `// ===== 状态模式：订单状态机 =====
interface OrderState {
  readonly name: string
  pay(ctx: OrderContext): void
  ship(ctx: OrderContext): void
  complete(ctx: OrderContext): void
  cancel(ctx: OrderContext): void
}
class OrderContext {
  private state: OrderState = new PendingState()
  history: string[] = []
  get current() { return this.state.name }
  transition(next: OrderState, action: string) {
    this.history.push(this.state.name + ' --' + action + '--> ' + next.name)
    this.state = next
  }
  reject(action: string) {
    console.log('  [reject] ' + this.state.name + '.' + action + '() 不允许')
  }
  // Context 只做委托，没有任何 if / switch
  pay() { this.state.pay(this) }
  ship() { this.state.ship(this) }
  complete() { this.state.complete(this) }
  cancel() { this.state.cancel(this) }
}
class PendingState implements OrderState {
  readonly name = '待支付'
  pay(ctx: OrderContext) { ctx.transition(new PaidState(), 'pay') }
  ship(ctx: OrderContext) { ctx.reject('ship') }
  complete(ctx: OrderContext) { ctx.reject('complete') }
  cancel(ctx: OrderContext) { ctx.transition(new CanceledState(), 'cancel') }
}
class PaidState implements OrderState {
  readonly name = '已支付'
  pay(ctx: OrderContext) { ctx.reject('pay') }
  ship(ctx: OrderContext) { ctx.transition(new ShippedState(), 'ship') }
  complete(ctx: OrderContext) { ctx.reject('complete') }
  cancel(ctx: OrderContext) { ctx.transition(new CanceledState(), 'cancel') }
}
class ShippedState implements OrderState {
  readonly name = '已发货'
  pay(ctx: OrderContext) { ctx.reject('pay') }
  ship(ctx: OrderContext) { ctx.reject('ship') }
  complete(ctx: OrderContext) { ctx.transition(new DoneState(), 'complete') }
  cancel(ctx: OrderContext) { ctx.reject('cancel') }
}
// 终态：所有事件都拒绝
class DoneState implements OrderState {
  readonly name = '已完成'
  pay(ctx: OrderContext) { ctx.reject('pay') }
  ship(ctx: OrderContext) { ctx.reject('ship') }
  complete(ctx: OrderContext) { ctx.reject('complete') }
  cancel(ctx: OrderContext) { ctx.reject('cancel') }
}
class CanceledState implements OrderState {
  readonly name = '已取消'
  pay(ctx: OrderContext) { ctx.reject('pay') }
  ship(ctx: OrderContext) { ctx.reject('ship') }
  complete(ctx: OrderContext) { ctx.reject('complete') }
  cancel(ctx: OrderContext) { ctx.reject('cancel') }
}
// --- 使用示例 ---
const order = new OrderContext()
console.log('start:', order.current)
order.ship()      // 待支付不能发货
order.pay()
console.log('after pay:', order.current)
order.ship()
console.log('after ship:', order.current)
order.cancel()    // 已发货不能取消
order.complete()
console.log('after complete:', order.current)
order.pay()       // 已完成终态拒绝一切
console.log('history:')
order.history.forEach(h => console.log(' ', h))`

const orderOutput = `start: 待支付
  [reject] 待支付.ship() 不允许
after pay: 已支付
after ship: 已发货
  [reject] 已发货.cancel() 不允许
after complete: 已完成
  [reject] 已完成.pay() 不允许
history:
  待支付 --pay--> 已支付
  已支付 --ship--> 已发货
  已发货 --complete--> 已完成`

const playerFsmCode = `// ===== 表驱动 FSM：播放器 =====
type PlayerStateId = 'stopped' | 'playing' | 'paused'
type PlayerAction = 'playPause' | 'stop'
interface Transition {
  next: PlayerStateId
  effect: string
}
// 行 = 当前状态，列 = 动作；同一 playPause 在不同状态下走不同 effect
const table: Record<PlayerStateId, Partial<Record<PlayerAction, Transition>>> = {
  stopped: {
    playPause: { next: 'playing', effect: 'StoppedState.play()' },
    stop: { next: 'stopped', effect: 'StoppedState.stop() 无操作' },
  },
  playing: {
    playPause: { next: 'paused', effect: 'PlayingState.pause()' },
    stop: { next: 'stopped', effect: 'PlayingState.stop()' },
  },
  paused: {
    playPause: { next: 'playing', effect: 'PausedState.play()' },
    stop: { next: 'stopped', effect: 'PausedState.stop()' },
  },
}
class PlayerFsm {
  private current: PlayerStateId = 'stopped'
  get state() { return this.current }
  dispatch(action: PlayerAction) {
    const transition = table[this.current][action]
    if (!transition) {
      console.log('[' + this.current + '] ' + action + ' -> 拒绝（无转移）')
      return
    }
    console.log('[' + this.current + '] ' + action + ' -> ' + transition.next + ' | ' + transition.effect)
    this.current = transition.next
  }
}
const player = new PlayerFsm()
player.dispatch('playPause') // stopped -> playing
player.dispatch('playPause') // playing -> paused
player.dispatch('playPause') // paused -> playing
player.dispatch('stop')      // playing -> stopped
player.dispatch('stop')      // stopped -> stopped（无操作）`

const playerOutput = `[stopped] playPause -> playing | StoppedState.play()
[playing] playPause -> paused | PlayingState.pause()
[paused] playPause -> playing | PausedState.play()
[playing] stop -> stopped | PlayingState.stop()
[stopped] stop -> stopped | StoppedState.stop() 无操作`

const requestCode = `// ===== 请求加载状态机：空闲 / 加载中 / 成功 / 失败 =====
interface AbortToken { canceled: boolean }
type Fetcher = (token: AbortToken) => Promise<string>
// 基类：默认拒绝所有事件；子类只重写本状态允许的事件
abstract class RequestState {
  abstract readonly name: string
  start(_c: RequestContext) { _c.invalid('start') }
  retry(_c: RequestContext) { _c.invalid('retry') }
  cancel(_c: RequestContext) { _c.invalid('cancel') }
  success(_c: RequestContext, _data: string) { _c.invalid('success') }
  error(_c: RequestContext, _msg: string) { _c.invalid('error') }
}
class RequestContext {
  private state: RequestState = new IdleState()
  loading = false
  data: string | null = null
  error: string | null = null
  private token: AbortToken | null = null
  constructor(private readonly fetcher: Fetcher) {}
  get current() { return this.state.name }
  setState(next: RequestState, action: string) {
    console.log('  [' + this.state.name + '] ' + action + ' -> ' + next.name)
    this.state = next
  }
  invalid(action: string) { console.log('  [reject] ' + this.state.name + '.' + action + '() 不允许') }
  start() { this.state.start(this) }
  retry() { this.state.retry(this) }
  cancel() { this.state.cancel(this) }
  begin(action: string) {
    this.error = null
    this.data = null
    const token: AbortToken = { canceled: false }
    this.token = token
    this.setState(new LoadingState(), action)
    this.loading = true
    this.fetcher(token).then(
      data => { if (this.token === token && !token.canceled) this.state.success(this, data) },
      err => { if (this.token === token && !token.canceled) this.state.error(this, (err as Error).message) },
    )
  }
  abort() { if (this.token) this.token.canceled = true; this.loading = false }
}
class IdleState extends RequestState {
  readonly name = '空闲'
  start(ctx: RequestContext) { ctx.begin('start') }
}
class LoadingState extends RequestState {
  readonly name = '加载中'
  cancel(ctx: RequestContext) {
    ctx.abort()
    ctx.setState(new IdleState(), 'cancel')
  }
  success(ctx: RequestContext, data: string) {
    ctx.loading = false; ctx.data = data; ctx.setState(new SuccessState(), 'success')
  }
  error(ctx: RequestContext, message: string) {
    ctx.loading = false; ctx.error = message; ctx.setState(new ErrorState(), 'error')
  }
}
class SuccessState extends RequestState {
  readonly name = '成功'
  start(ctx: RequestContext) { ctx.begin('start') } // 成功后可发起新一轮
}
class ErrorState extends RequestState {
  readonly name = '失败'
  start(ctx: RequestContext) { ctx.begin('start') }
  retry(ctx: RequestContext) { ctx.begin('retry') }
}
// --- 演示：第 1 次超时，第 2 次成功，第 3 次被取消，第 4 次成功 ---
const sleep = (ms: number) => new Promise<void>(resolve => setTimeout(resolve, ms))
let calls = 0
const fetcher: Fetcher = token => new Promise((resolve, reject) => {
  const current = ++calls
  setTimeout(() => {
    if (token.canceled) reject(new Error('aborted'))
    else if (current === 1) reject(new Error('timeout'))
    else resolve('用户列表')
  }, 50)
})
async function main() {
  const ctx = new RequestContext(fetcher)
  ctx.start()
  await sleep(90)
  console.log('1) first call :', ctx.current, '| error =', ctx.error, '| loading =', ctx.loading)
  ctx.retry()
  ctx.start() // 加载中再次 start -> 被拒绝
  await sleep(90)
  console.log('2) retry      :', ctx.current, '| data =', ctx.data, '| loading =', ctx.loading)
  ctx.start()
  ctx.cancel()
  console.log('3) canceled   :', ctx.current, '| loading =', ctx.loading)
  await sleep(90) // 过期响应到达，应被令牌丢弃
  console.log('4) after stale:', ctx.current, '| data =', ctx.data, '| loading =', ctx.loading)
  ctx.start()
  await sleep(90)
  console.log('5) final      :', ctx.current, '| data =', ctx.data, '| loading =', ctx.loading)
}
main()`

const requestOutput = `  [空闲] start -> 加载中
  [加载中] error -> 失败
1) first call : 失败 | error = timeout | loading = false
  [失败] retry -> 加载中
  [reject] 加载中.start() 不允许
  [加载中] success -> 成功
2) retry      : 成功 | data = 用户列表 | loading = false
  [成功] start -> 加载中
  [加载中] cancel -> 空闲
3) canceled   : 空闲 | loading = false
4) after stale: 空闲 | data = null | loading = false
  [空闲] start -> 加载中
  [加载中] success -> 成功
5) final      : 成功 | data = 用户列表 | loading = false`

const summaryCard = `┌──────────────────────── 状态模式 State ─────────────────────────┐
│ 意图：对象行为随内部状态改变；每个状态一个类，消除状态判断分支     │
│ 角色：Context（委托/共享数据）→ State 接口 ← ConcreteState（行为）│
│ 转移：ConcreteState 调 ctx.setState(next)；非法事件显式拒绝         │
├────────────────────────────────────────────────────────────────┤
│ 实现：状态对象（复杂行为/注入）｜表驱动 FSM（状态多、行为简单）     │
│       可混用：转移表定规则，状态对象执行副作用                      │
├────────────────────────────────────────────────────────────────┤
│ 邻居：策略=外部选算法、互不转移；备忘录=拍快照（状态机撤销/存档）； │
│       命令=动作对象化（状态决定是否接受）；观察者=转移后通知         │
├────────────────────────────────────────────────────────────────┤
│ 铁律：① 单一互斥状态字段 ② 非法事件拒绝+记录 ③ 转移表单一来源       │
│       ④ 共享数据放 Context ⑤ 终态无出边 ⑥ 并发用旧状态条件更新      │
│       ⑦ 异步响应校验令牌 ⑧ 状态退出/组件卸载清理定时器             │
└────────────────────────────────────────────────────────────────┘`

// ===================== 动画一：订单状态机 =====================
type OrderStateId = 'pending' | 'paid' | 'shipped' | 'done' | 'canceled'
type OrderEventId = 'pay' | 'ship' | 'complete' | 'cancel'

interface OrderNode {
  id: OrderStateId
  label: string
  icon: string
  left: number
  top: number
}

const orderNodes: OrderNode[] = [
  { id: 'pending', label: '待支付', icon: '🕒', left: 2, top: 14 },
  { id: 'paid', label: '已支付', icon: '💳', left: 28, top: 14 },
  { id: 'shipped', label: '已发货', icon: '📦', left: 54, top: 14 },
  { id: 'done', label: '已完成', icon: '✅', left: 80, top: 14 },
  { id: 'canceled', label: '已取消', icon: '🚫', left: 54, top: 68 },
]

const orderEvents: Array<{ id: OrderEventId; label: string }> = [
  { id: 'pay', label: '💳 支付' },
  { id: 'ship', label: '📦 发货' },
  { id: 'complete', label: '✅ 完成' },
  { id: 'cancel', label: '🚫 取消' },
]

const orderTransitions: Record<OrderStateId, Partial<Record<OrderEventId, OrderStateId>>> = {
  pending: { pay: 'paid', cancel: 'canceled' },
  paid: { ship: 'shipped', cancel: 'canceled' },
  shipped: { complete: 'done' },
  done: {},
  canceled: {},
}

const orderState = ref<OrderStateId>('pending')
const orderActiveEvent = ref<OrderEventId | null>(null)
const orderError = ref('')
const orderLastTransition = ref('')
const orderLog = ref<string[]>([])
const orderAuto = ref(false)
let orderTimers: ReturnType<typeof setTimeout>[] = []
let orderAutoTimers: ReturnType<typeof setTimeout>[] = []

const orderCurrentNode = computed(() => orderNodes.find(n => n.id === orderState.value) || orderNodes[0])
const orderCurrentLabel = computed(() => orderCurrentNode.value.label)
const orderTokenLeft = computed(() => orderCurrentNode.value.left + 9)
const orderTokenTop = computed(() => (orderCurrentNode.value.id === 'canceled' ? 56 : 2))
const orderTokenText = computed(() => '事件 → ' + orderCurrentLabel.value)

const orderBehavior = computed(() => {
  const map: Record<OrderStateId, string> = {
    pending: '待支付（PendingState）：只允许「支付」→ 已支付，或「取消」→ 已取消；「发货 / 完成」会被当前状态对象拒绝。',
    paid: '已支付（PaidState）：允许「发货」→ 已发货，或「取消」→ 已取消（应触发退款/释放库存补偿）；「支付 / 完成」非法。',
    shipped: '已发货（ShippedState）：只允许「完成」→ 已完成；此时「取消」被拒绝，售后走退货/退款流程而不是直接取消。',
    done: '已完成（DoneState，终态）：没有任何出边，所有事件都返回「不允许」；重复「完成」也不会再次触发。',
    canceled: '已取消（CanceledState，终态）：订单已关闭，任何事件都拒绝；继续购买需要重新创建订单。',
  }
  return map[orderState.value]
})

const clearOrderTimers = () => { orderTimers.forEach(id => clearTimeout(id)); orderTimers = [] }
const clearOrderAutoTimers = () => { orderAutoTimers.forEach(id => clearTimeout(id)); orderAutoTimers = [] }

const dispatchOrder = (eventId: OrderEventId) => {
  clearOrderTimers()
  const ev = orderEvents.find(e => e.id === eventId)
  if (!ev) return
  const label = orderCurrentLabel.value
  const nextId = orderTransitions[orderState.value][eventId]
  orderActiveEvent.value = eventId
  orderTimers.push(setTimeout(() => { if (orderActiveEvent.value === eventId) orderActiveEvent.value = null }, 1200))
  if (!nextId) {
    orderError.value = '❌ 不允许：状态「' + label + '」不能执行事件「' + ev.label + '」'
    orderLastTransition.value = ''
    orderLog.value.unshift('✗ 拒绝：' + label + ' --' + ev.label + '--> (无转移)')
    if (orderLog.value.length > 8) orderLog.value.pop()
    return
  }
  const nextNode = orderNodes.find(n => n.id === nextId) || orderNodes[0]
  const transition = label + ' --' + ev.label + '--> ' + nextNode.label
  orderError.value = ''
  orderLastTransition.value = transition
  orderState.value = nextId
  orderLog.value.unshift('✓ ' + transition + '  [' + nextId + ']')
  if (orderLog.value.length > 8) orderLog.value.pop()
}

const resetOrder = () => {
  clearOrderTimers()
  clearOrderAutoTimers()
  orderAuto.value = false
  orderState.value = 'pending'
  orderActiveEvent.value = null
  orderError.value = ''
  orderLastTransition.value = ''
  orderLog.value = []
}

const autoOrder = () => {
  if (orderAuto.value) return
  resetOrder()
  orderAuto.value = true
  orderAutoTimers.push(setTimeout(() => dispatchOrder('pay'), 450))
  orderAutoTimers.push(setTimeout(() => dispatchOrder('ship'), 1350))
  orderAutoTimers.push(setTimeout(() => dispatchOrder('complete'), 2250))
  orderAutoTimers.push(setTimeout(() => dispatchOrder('cancel'), 3150))
  orderAutoTimers.push(setTimeout(() => { orderAuto.value = false }, 4200))
}

// ===================== 动画二：同一动作不同状态 + if/else vs 委派 =====================
type PlayerStateId = 'stopped' | 'playing' | 'paused'

const playerStates: Array<{ id: PlayerStateId; label: string; icon: string; desc: string }> = [
  { id: 'stopped', label: 'Stopped', icon: '⏹', desc: '未播放' },
  { id: 'playing', label: 'Playing', icon: '▶', desc: '播放中' },
  { id: 'paused', label: 'Paused', icon: '⏸', desc: '已暂停' },
]

const playerState = ref<PlayerStateId>('stopped')
const playerProgress = ref(0)
const playerBuffering = ref(false)
const playerActiveHandler = ref('')
const playerResult = ref('点击「播放 / 暂停」或「停止」，观察同一个动作在不同状态下如何得到不同结果。')
const playerLog = ref<string[]>([])
const playerAuto = ref(false)
let playerInterval: ReturnType<typeof setInterval> | null = null
let playerTimers: ReturnType<typeof setTimeout>[] = []
let playerAutoTimers: ReturnType<typeof setTimeout>[] = []

const playerStateLabel = computed(() => {
  const info = playerStates.find(s => s.id === playerState.value)
  return info ? info.label + '（' + info.id + '）' : playerState.value
})

const activeBranch = computed(() => {
  if (playerState.value === 'stopped') return 0
  if (playerState.value === 'playing') return 1
  return 2
})

const branchList = computed(() => {
  const list = [
    { cond: "if (state === 'stopped')", body: 'play() → 开始播放' },
    { cond: "else if (state === 'playing')", body: 'pause() → 记录进度并暂停' },
    { cond: "else if (state === 'paused')", body: 'resume() → 从断点继续' },
  ]
  if (playerBuffering.value) {
    list.push({ cond: "else if (state === 'buffering')", body: '/* 还要在 play / pause / stop / ended 四处补分支 */' })
  }
  return list
})

interface StateClassCard { name: string; method: string; state: string }
const stateClasses = computed<StateClassCard[]>(() => {
  const cards: StateClassCard[] = [
    { name: 'StoppedState', method: 'play() → PlayingState', state: 'stopped' },
    { name: 'PlayingState', method: 'pause() → PausedState', state: 'playing' },
    { name: 'PausedState', method: 'play() → PlayingState', state: 'paused' },
  ]
  if (playerBuffering.value) {
    cards.push({ name: 'BufferingState', method: 'play() → PlayingState（新增类）', state: 'buffering' })
  }
  return cards
})

const clearPlayerTimers = () => { playerTimers.forEach(id => clearTimeout(id)); playerTimers = [] }
const clearPlayerAutoTimers = () => { playerAutoTimers.forEach(id => clearTimeout(id)); playerAutoTimers = [] }
const clearPlayerInterval = () => { if (playerInterval) { clearInterval(playerInterval); playerInterval = null } }

const startPlayerProgress = () => {
  if (playerInterval) return
  playerInterval = setInterval(() => {
    playerProgress.value = playerProgress.value >= 96 ? 0 : playerProgress.value + 2
  }, 200)
}

const pushPlayerLog = (msg: string) => {
  playerLog.value.unshift(msg)
  if (playerLog.value.length > 8) playerLog.value.pop()
}

const playerPlayPause = () => {
  const s = playerState.value
  if (s === 'stopped') {
    playerState.value = 'playing'
    playerActiveHandler.value = 'StoppedState.play()'
    playerResult.value = '停止态调用 play()：开始播放，进度从 0 前进；Context 没有判断状态，只是委托给 StoppedState。'
    pushPlayerLog('▶ playPause → StoppedState.play() → 开始播放')
    startPlayerProgress()
  } else if (s === 'playing') {
    playerState.value = 'paused'
    playerActiveHandler.value = 'PlayingState.pause()'
    playerResult.value = '播放态再按同一个按钮：PlayingState.pause() 暂停并保留进度（' + playerProgress.value + '%）。'
    pushPlayerLog('⏸ playPause → PlayingState.pause() → 暂停 @' + playerProgress.value + '%')
    clearPlayerInterval()
  } else {
    playerState.value = 'playing'
    playerActiveHandler.value = 'PausedState.play()'
    playerResult.value = '暂停态再按同一个按钮：PausedState.play() 从断点继续播放，而不是重新开始。'
    pushPlayerLog('▶ playPause → PausedState.play() → 从 ' + playerProgress.value + '% 继续')
    startPlayerProgress()
  }
}

const playerStop = () => {
  const s = playerState.value
  if (s === 'stopped') {
    playerActiveHandler.value = 'StoppedState.stop()'
    playerResult.value = '已在停止态：StoppedState.stop() 是空操作，不产生任何副作用。'
    pushPlayerLog('⏹ stop → StoppedState.stop() → 无操作')
    return
  }
  playerActiveHandler.value = s === 'playing' ? 'PlayingState.stop()' : 'PausedState.stop()'
  playerState.value = 'stopped'
  playerProgress.value = 0
  clearPlayerInterval()
  playerResult.value = '在' + (s === 'playing' ? '播放态' : '暂停态') + '调用 stop()：停止播放并把进度清零。'
  pushPlayerLog('⏹ stop → ' + playerActiveHandler.value + ' → 停止并清零')
}

const resetPlayer = () => {
  clearPlayerTimers()
  clearPlayerAutoTimers()
  clearPlayerInterval()
  playerState.value = 'stopped'
  playerProgress.value = 0
  playerBuffering.value = false
  playerActiveHandler.value = ''
  playerResult.value = '已重置：停止态，进度 0%。点击「播放 / 暂停」观察同一动作在不同状态下的不同结果。'
  playerLog.value = []
  playerAuto.value = false
}

const autoPlayer = () => {
  if (playerAuto.value) return
  resetPlayer()
  playerAuto.value = true
  const steps: Array<() => void> = [playerPlayPause, playerPlayPause, playerPlayPause, playerStop]
  steps.forEach((fn, i) => {
    playerAutoTimers.push(setTimeout(fn, 400 + i * 1100))
  })
  playerAutoTimers.push(setTimeout(() => {
    playerAuto.value = false
    playerResult.value = '自动演示结束：同一个 playPause 动作，在 stopped / playing / paused 下分别调用了 play / pause / play。'
  }, 400 + steps.length * 1100 + 200))
}

onUnmounted(() => {
  clearOrderTimers()
  clearOrderAutoTimers()
  clearPlayerTimers()
  clearPlayerAutoTimers()
  clearPlayerInterval()
})
</script>

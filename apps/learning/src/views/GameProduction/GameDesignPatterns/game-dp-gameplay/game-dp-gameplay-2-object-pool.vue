<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">

    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">对象池与享元（Object Pool / Flyweight）</h1>
          <p class="text-sm text-slate-500 mt-1">复用实例、管好生命周期与重置协议；把共享的不变数据抽成享元，别让成百上千发子弹反复 new/delete</p>
        </div>
        <div class="flex items-center gap-3">
          <span class="text-xs text-slate-400 bg-slate-100 px-3 py-1 rounded-full">游戏设计模式 · 玩法与内容 · 2/4</span>
        </div>
      </div>
    </header>

    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />

      <!-- 1. 为什么需要对象池 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          为什么需要对象池：分配与销毁的隐性成本
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          射击游戏里一秒钟可能打出 30 发子弹，每发存活 2 秒，同时在场 60 发以上；如果每发都
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate()</code> + <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>，
          一局下来就是成千上万次节点创建与销毁。真正贵的不是那几行代码，而是创建背后的一整串动作：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>分配内存</strong>：实例化场景节点树、分配 C# 对象包装、初始化引擎 C++ 对象；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>进入场景树</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AddChild()</code> 触发 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_EnterTree</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code>，连接信号、加载贴图；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>销毁回收</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 把节点标记为待删除，帧末统一释放，同时 C# 侧产生待回收垃圾；</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>GC 尖峰</strong>：大量短命对象涌入托管堆，GC 一旦触发就在当前帧卡一下——玩家感觉到的是「掉帧 / 输入延迟」。</span></li>
        </ul>

        <p class="text-slate-600 mb-4 leading-relaxed">
          先看一个直观的反面写法——按需创建、用完销毁：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="naiveSpawnCode" title="❌ 反例：每发子弹都 Instantiate / QueueFree" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            对象池就像<strong>餐厅的餐具周转</strong>：客人走了不会把盘子扔进垃圾桶再买新的，而是收走、洗干净、放回消毒柜，下一位客人直接取用。
            「洗干净」就是 <strong>重置协议（Reset）</strong>；如果忘了洗就端上桌，就会串味——对应游戏里「上一条命的速度 / 信号还残留在对象上」。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            对象池就像前端<strong>虚拟列表的 DOM 复用</strong>：滚动时不会把 1000 行 DOM 全删了重建，而是复用屏幕内那几十个行节点，只换 textContent；
            也像 Node.js 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Buffer.allocUnsafe</code> 池 / 对象池库 <code class="bg-purple-100 px-1 rounded text-xs font-mono">generic-pool</code>（数据库连接复用）。
            核心都是「借 → 用 → 还 → 重置」。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            这是 Go 标准库最经典的模式之一：<code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code>。
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">pool.Get()</code> 取一个可复用对象，<code class="bg-teal-100 px-1 rounded text-xs font-mono">pool.Put(x)</code> 归还；
            Go 的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">Get()</code> 在池空时会调用你给的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">New</code> 函数自动创建，且<strong>归还时不自动清零</strong>——和游戏对象池一样，Reset 必须由使用者负责。
            区别是 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 随时可能被 GC 清空，而游戏对象池通常常驻整个关卡。
          </p>
        </aside>
      </section>

      <!-- 2. 三段式协议 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          对象池的三段式协议：取、用、还
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象池本质是一个<strong>生命周期管理器</strong>：它不改变对象的功能，只把「创建 / 销毁」替换成「取出 / 归还 + 重置」。一次完整循环固定分三段：
        </p>

        <div class="mb-4">
          <Code language="text" :code="lifecycleDiagram" title="🧭 对象池生命周期" :hiddenToolbar="true" />
        </div>

        <ol class="space-y-4 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <div class="text-slate-600"><strong>Rent（取）</strong>：优先从闲置栈弹出；栈空则按策略自动新建（或抛错）。池记录它已借出，然后调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnRent()</code> 让对象恢复可工作状态（开碰撞、开物理处理、显示）。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <div class="text-slate-600"><strong>Use（用）</strong>：调用方通过专属的重置入口（如 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn(position, direction, ...)</code>）写入本次业务的初始状态，然后交给引擎回调跑逻辑。</div>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-7 h-7 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <div class="text-slate-600"><strong>Return（还）</strong>：对象自然结束（超时、命中、出屏）后请求归还。池校验「确实借出过」，调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">OnReturn()</code> 清理（停处理、关碰撞、清速度、断临时订阅），再放回闲置栈；闲置区超限则丢弃。</div>
          </li>
        </ol>

        <h3 class="text-md font-semibold text-slate-700 mb-2">为什么「重置协议」必须显式化</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">new</code> 出来的对象天然是「干净」的；池里复用的对象<strong>带着上一次的残留</strong>。
          凡是「创建时默认值」能解决的事情，在对象池里都必须换成「归还/取出时显式清零」，否则就会出现幽灵速度、二次命中、重复触发信号等玄学 Bug。
          把它抽成接口 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IPoolable</code>，池就能强制每个类型实现自己的清理逻辑，而不是指望调用方记得。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">阶段</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">池负责</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象负责</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Rent</td><td class="px-4 py-2 border border-slate-200">选实例 / 必要时新建 / 登记借出 / 防重复借出</td><td class="px-4 py-2 border border-slate-200">恢复启用的状态（处理、碰撞、可见）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Use</td><td class="px-4 py-2 border border-slate-200">—（不干预玩法逻辑）</td><td class="px-4 py-2 border border-slate-200">通过 ResetForSpawn / 初始化方法写入本次参数</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">Return</td><td class="px-4 py-2 border border-slate-200">校验归属 / 放入闲置栈或淘汰 / 维护统计</td><td class="px-4 py-2 border border-slate-200">清速度、停处理、关碰撞、断临时信号、隐藏</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>重置放在 <strong>Return 还是 Rent</strong> 都可以，但最好<strong>两处都做防御性清理</strong>：Return 时清掉「离开玩法后不该保留」的状态（碰撞、处理、信号），
            Rent 时再确认一遍「该开的开关都打开了」。只靠一处会在「异常路径忘了归还」或「对象被外部释放」时暴露问题。</p>
        </aside>
      </section>

      <!-- 3. 泛型 ObjectPool<T> -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          示例一：泛型 ObjectPool&lt;T&gt;（预热 / 自动扩容 / 上限 / 防重复归还）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先写一个与引擎解耦的泛型池：只依赖工厂函数和 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IPoolable</code> 接口，既能管 Godot 节点，也能管纯数据对象。
          它包含五个关键能力：<strong>预热</strong>（启动时先造好）、<strong>自动扩容</strong>（不够时现场造）、<strong>容量上限</strong>（防止无上限增长）、
          <strong>闲置上限</strong>（多余的归还对象淘汰掉）、<strong>归属校验</strong>（用借出集合阻止重复归还）。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="objectPoolCode" title="Core/ObjectPool.cs" />
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程拆解</h3>
        <ol class="list-decimal list-inside space-y-1 text-slate-600 mb-4 text-sm leading-relaxed">
          <li><strong>构造</strong>：循环 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">prewarm</code> 次调用工厂，把实例压入闲置栈，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_created</code> 递增。</li>
          <li><strong>Rent</strong>：闲置栈非空 → <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Pop()</code>；否则检查是否允许扩容与容量上限，允许就 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CreateOne()</code>。</li>
          <li><strong>登记</strong>：把实例加入 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_rented</code> 集合，同一实例不可能同时在闲置栈与借出集合里。</li>
          <li><strong>Return</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_rented.Remove(item)</code> 返回 false → 说明是重复归还或外来对象，直接拒绝并警告。</li>
          <li><strong>淘汰</strong>：闲置栈已满 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_maxIdle</code> → 调用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">onDiscard</code>（Godot 里 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>），<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_created--</code>。</li>
        </ol>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">参数</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">作用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">典型取值（子弹）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">prewarm</td><td class="px-4 py-2 border border-slate-200">启动时预先创建的实例数，避免战斗开始瞬间卡顿</td><td class="px-4 py-2 border border-slate-200">64（≈ 同时在场峰值）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">maxCapacity</td><td class="px-4 py-2 border border-slate-200">池总共最多创建多少实例，0 = 不限</td><td class="px-4 py-2 border border-slate-200">512（硬上限，满了报错或丢请求）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">maxIdle</td><td class="px-4 py-2 border border-slate-200">战役结束后闲置区保留多少，多余的释放</td><td class="px-4 py-2 border border-slate-200">256</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-mono text-cyan-700">allowGrow</td><td class="px-4 py-2 border border-slate-200">闲置不足时是否允许现场创建</td><td class="px-4 py-2 border border-slate-200">true（超过上限后再抛异常）</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：上限满了不要静默返回 null</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">Rent()</code> 超上限时直接抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">InvalidOperationException</code> 比返回 <code class="bg-amber-100 px-1 rounded text-xs font-mono">null</code> 好——
            返回 null 会把问题推迟到调用方空引用崩溃，堆栈全在用法处；抛异常能立刻定位是哪类对象池、容量是多少。
            如果玩法允许「子弹太多就丢弃新请求」，在调用方 <code class="bg-amber-100 px-1 rounded text-xs font-mono">try/catch</code> 或先用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CanRent</code> 判断，而不是让池悄悄吐出 null。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>空闲实例用 <strong>Stack</strong>（后进先出）——最近归还的对象缓存最热、数据更可能还在 CPU cache；
            统计字段（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">IdleCount</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">RentedCount</code> / <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CreatedCount</code>）暴露出来，
            直接显示在调试 HUD 上，容量够不够一眼可见。
          </p>
        </aside>
      </section>

      <!-- 4. Godot 子弹池 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          示例二：Godot 子弹池（Bullet + ResetForSpawn）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把泛型池接到 Godot 上，关键是处理节点和普通 C# 对象不一样的两件事：
          <strong>1）节点进入场景树后 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready()</code> 只会执行一次</strong>，所以信号只能在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 里连一次，不能每次复用都连；
          <strong>2）归还时节点还留在场景树里</strong>，必须主动关闭物理处理、碰撞检测与可见性，而不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code>。
        </p>
        <p class="text-slate-600 mb-2 leading-relaxed">
          子弹脚本实现 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IPoolable</code>，并提供一个专属的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn</code> 负责写入本次发射参数：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletCode" title="Scripts/Bullet.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          池节点负责创建子弹、连一次归还事件、接收发射请求；注意 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Monitoring</code> 这类物理属性要在回调外修改时用
          <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SetDeferred</code>，避免在物理查询期间改碰撞状态触发引擎报错：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletPoolCode" title="Scripts/BulletPool.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">给池设 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PrewarmCount = 64</code>，连续发射 100 发并观察 HUD 输出：</p>
        <div class="mb-4">
          <Code language="text" :code="poolOutput" title="📟 Output" :hiddenToolbar="true" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          可以看到创建数在第 64 发之后才缓慢上涨，随后保持稳定——说明复用生效了。再发射到 600 发时，若容量上限是 512 且同时在场超过 512，就会命中上限异常，提醒你调参或限流。
        </p>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Godot 节点的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Ready()</code> ≈ Vue 的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted()</code>：在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">KeepAlive</code> 场景里组件被缓存后再激活，只会触发
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">onActivated()</code> 而不会重新 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onMounted()</code>。
            对象的 <code class="bg-purple-100 px-1 rounded text-xs font-mono">OnRent()</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">OnReturn()</code> 就是 <code class="bg-purple-100 px-1 rounded text-xs font-mono">onActivated()</code> / <code class="bg-purple-100 px-1 rounded text-xs font-mono">onDeactivated()</code>：
            一次性初始化留在 <code class="bg-purple-100 px-1 rounded text-xs font-mono">_Ready</code>，每次复用的开关注册放在生命周期钩子里。
          </p>
        </aside>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            归还子弹但不关 <code class="bg-orange-100 px-1 rounded text-xs font-mono">Monitoring</code>，就像把餐盘放回消毒柜却忘了贴「已消毒」封条，下一位客人拿到的是一个还在发光发热的盘子。
            归还但不重置 <code class="bg-orange-100 px-1 rounded text-xs font-mono">_velocity</code>，下一发子弹一取出就往旧方向飞——现实里就是「上一辆车的导航目的地还留在车载屏幕上」。
          </p>
        </aside>
      </section>

      <!-- 5. 生命周期策略 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          对象池的生命周期策略：预热、上限、扩容、释放
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          一个能上线的池，除了「借还」还要回答四个运营问题：什么时候造、造多少、不够怎么办、什么时候扔。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">策略</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">做法</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">适合 / 代价</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">预热 Prewarm</td><td class="px-4 py-2 border border-slate-200">关卡加载 / 战斗开始前一次性创建到峰值数量</td><td class="px-4 py-2 border border-slate-200">适合可预测峰值（清版弹幕）；代价是加载时间略增</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">自动扩容 Grow</td><td class="px-4 py-2 border border-slate-200">闲置为空且未到上限时现场创建</td><td class="px-4 py-2 border border-slate-200">适合峰值不可预测；代价是首次超标可能卡一帧</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">上限 Cap</td><td class="px-4 py-2 border border-slate-200">限制池总创建数或同时借出数</td><td class="px-4 py-2 border border-slate-200">防异常逻辑（刷怪 bug / 连发脚本）拖垮内存</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">闲置裁剪 Trim</td><td class="px-4 py-2 border border-slate-200">归还超过 maxIdle 就丢弃；换场景时清空整池</td><td class="px-4 py-2 border border-slate-200">战役高潮过后把多余内存还回去；<code class="bg-slate-100 px-1 rounded text-xs font-mono">Release()</code> 释放</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">上限满了怎么处理：三种常见策略</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>拒绝新请求（抛错/返回失败）</strong>：最安全，把决定权交给上层（如「火力全开」时暂停生成或覆盖最早子弹）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>复用最旧的活跃对象（覆盖）</strong>：适合弹幕/粒子这类「旧的不重要」的效果，但需要池维护一个活跃队列，归还顺序变复杂。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>调高上限或扩大池化范围</strong>：如果频繁触顶，说明数值配置/生成频率有问题，先查生成逻辑再调容量。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">释放：场景切换时的整池清理</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象池通常挂在关卡根节点下，随场景一起释放即可。但如果池是 Autoload 全局单例，就必须监听场景切换或在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_ExitTree</code> 里清空池并 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">QueueFree()</code> 所有节点，
          否则旧关卡的子弹会跟着你进入下一关——既是资源泄漏，也是逻辑串场。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="releaseCode" title="BulletPool.cs（释放与安全清理）" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：池不是「越大越好」</strong><br/>
            预热 10000 发子弹并不会更流畅，只会让开局加载变慢、常驻内存变大。预热值应来自<strong>实测峰值</strong>（在调试 HUD 上记录 <code class="bg-amber-100 px-1 rounded text-xs font-mono">CreatedCount</code> 的最大值），而不是拍脑袋。
            另外，如果 <code class="bg-amber-100 px-1 rounded text-xs font-mono">allowGrow=false</code> 且预热不足，战斗第一秒就会直接报错——固定容量池必须配套预热。
          </p>
        </aside>
      </section>

      <!-- 6. 享元模式 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          享元模式：把共享的「不变」抽出来
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象池优化的是<strong>实例的数量与创建频率</strong>；享元（Flyweight）优化的是<strong>每个实例里重复的数据</strong>。
          当你有 500 发「火焰弹」、500 发「冰霜弹」时，真正每发不同的只有位置、速度、剩余寿命、命中目标——这些叫<strong>外部状态（extrinsic state）</strong>；
          而伤害值、基础速度、寿命、贴图、材质对同一种子弹完全相同——这些叫<strong>内在状态（intrinsic state）</strong>，应该只存一份，被所有实例引用。
        </p>

        <div class="mb-4">
          <Code language="text" :code="flyweightDiagram" title="🧭 内在状态 vs 外部状态" :hiddenToolbar="true" />
        </div>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">维度</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">内在状态（Intrinsic）</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">外部状态（Extrinsic）</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">特点</td><td class="px-4 py-2 border border-slate-200">同一类型的所有实例都一样、只读、可共享</td><td class="px-4 py-2 border border-slate-200">每个实例都不同、会随运行变化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">存放位置</td><td class="px-4 py-2 border border-slate-200">享元对象 / Registry 缓存中，一份共享</td><td class="px-4 py-2 border border-slate-200">持有享元引用的实例自己身上</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">子弹例子</td><td class="px-4 py-2 border border-slate-200">Damage、Speed、Lifetime、Texture2D、Material、碰撞层配置</td><td class="px-4 py-2 border border-slate-200">GlobalPosition、Velocity、剩余寿命、目标、Modulate（染色）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">粒子例子</td><td class="px-4 py-2 border border-slate-200">粒子贴图、材质、Shader 参数默认值</td><td class="px-4 py-2 border border-slate-200">发射位置、速度、寿命、颜色渐变起点</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">图集例子</td><td class="px-4 py-2 border border-slate-200">一张合并后的大贴图 + UV 区域表</td><td class="px-4 py-2 border border-slate-200">当前帧、动画时间</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">常见享元载体：贴图、材质、图集、类型数据</h3>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>贴图</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">GD.Load&lt;Texture2D&gt;("res://...")</code> 对同一路径默认返回引擎缓存的同一个资源实例；500 个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Sprite2D</code> 应指向同一张贴图，而不是 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Duplicate()</code> 出 500 份。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>材质 / Shader</strong>：<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">StandardMaterial3D</code> 或 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanvasItemMaterial</code> 共享；如果每个实例改材质参数，GPU 状态切换开销也大。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>图集（Atlas）</strong>：把几十张小贴图合成一张大图，减少 draw call；<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AtlasTexture</code> 只是「大图 + 区域」的轻量视图，多个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">AtlasTexture</code> 共享同一张大图。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>类型数据</strong>：子弹类型、敌人原型、技能配置——从 JSON / <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 加载一次，缓存成不可变数据对象供所有实例引用。</span></li>
        </ul>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：享元必须是只读的</strong><br/>
            共享的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Material</code> 被实例改了一个参数，所有用它的子弹立刻一起变色；
            共享的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Texture2D</code> 上画一笔，全场贴图都脏了。享元对象一旦放进 Registry，<strong>不允许任何实例修改它</strong>；
            需要「每个实例不同」的东西，一律放到外部状态（比如用节点的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Modulate</code> 染色、用 <code class="bg-amber-100 px-1 rounded text-xs font-mono">SelfModulate</code> 或独立材质实例），或者对资源 <code class="bg-amber-100 px-1 rounded text-xs font-mono">Duplicate()</code> 一份再改。
          </p>
        </aside>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>Godot 的 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Resource</code> 默认按路径缓存：<code class="bg-blue-100 px-1 rounded text-xs font-mono">GD.Load</code> 同一路径两次得到的是同一个对象。这既是天然的「免费享元」，也是坑——想改独立的资源实例，要显式 <code class="bg-blue-100 px-1 rounded text-xs font-mono">Duplicate()</code>；想共享，就只用同一个资源或共享材质。</p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            享元就像前端<strong>设计系统的 token / 共享常量对象</strong>：1000 个按钮组件共享同一套 <code class="bg-purple-100 px-1 rounded text-xs font-mono">theme.colors.primary</code>，而不是每个实例各自拷贝一份配置；
            贴图图集 ≈ CSS sprite / 雪碧图；共享 <code class="bg-purple-100 px-1 rounded text-xs font-mono">Material</code> ≈ 多个 DOM 节点复用同一个 <code class="bg-purple-100 px-1 rounded text-xs font-mono">CSSStyleSheet</code> 规则。
            一旦某处直接改了共享 token，全站样式一起变——正是享元「必须只读」的原因。
          </p>
        </aside>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            享元 ≈ Go 里用 <strong>不可变共享数据 + 指针引用</strong>：比如从数据库/配置加载一次 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]GameItem</code> 原型表，所有玩家背包条目只存 <code class="bg-teal-100 px-1 rounded text-xs font-mono">ItemID + 数量</code>，展示时再查原型；
            也像 <code class="bg-teal-100 px-1 rounded text-xs font-mono">intern</code> 字符串或共享 <code class="bg-teal-100 px-1 rounded text-xs font-mono">*http.Client</code>（连接池本身既是享元又是池）。
            区别是服务端数据通常放只读 slice/map + 全局缓存，而游戏里还要与渲染资源（贴图/材质）的生命周期对齐。
          </p>
        </aside>
      </section>

      <!-- 7. 享元 Registry 示例 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          示例三：享元 Registry（共享贴图、材质与属性数据）
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下面实现一个子弹类型注册表 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletFlyweightRegistry</code>：
          启动时按 Id 注册一次，把配置表里的数值、贴图路径、材质整理成<strong>不可变的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletFlyweight</code></strong>；
          贴图按路径去重，材质按类型共享。运行时发射只需用字符串 Id 查出同一个享元引用，传给池里的子弹。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="flyweightCode" title="Core/BulletFlyweightRegistry.cs" />
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">
          子弹实例只保留「每次发射都不同」的外部状态，其余全部通过享元引用读取：
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="bulletFlyweightUseCode" title="Scripts/Bullet.cs（接入享元）" />
        </div>

        <p class="text-slate-600 mb-4 leading-relaxed">
          现在 500 发火焰弹共享同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">BulletFlyweight</code>、同一张 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Texture2D</code>、同一个 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">CanvasItemMaterial</code>，
          变化的只有各自的位置/速度/寿命与 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Modulate</code>。内存占用和渲染状态切换都会明显下降，而且改平衡数值时只要改一个配置。
        </p>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>把享元字段全部声明为只读（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">get;</code> 无 setter）或 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">record</code>；
            Registry 在 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">_Ready()</code> 或 Autoload 初始化阶段一次性 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">Register</code>，之后只读查询。
            热更新数值时用「清空 Registry 重新注册」或版本号替换，而不是原地改共享对象。
          </p>
        </aside>
      </section>

      <!-- 8. 对象池 vs 享元 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          对象池 vs 享元：区别与配合
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          两者经常被一起提到，因为都用于「大量同类对象」的性能优化，但解决的是不同的问题：对象池解决<strong>实例的创建/销毁开销</strong>，享元解决<strong>重复数据的内存与资源开销</strong>。它们可以独立使用，也可以叠加。
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对比项</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">对象池 Object Pool</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">享元 Flyweight</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">解决的问题</td><td class="px-4 py-2 border border-slate-200">反复 new/free 导致卡顿、GC 尖峰</td><td class="px-4 py-2 border border-slate-200">大量实例重复持有相同数据 / 资源</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">关注点</td><td class="px-4 py-2 border border-slate-200">时间（生命周期、回收、复用）</td><td class="px-4 py-2 border border-slate-200">空间（共享、去重、只读）</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">实例数</td><td class="px-4 py-2 border border-slate-200">创建 N 个实例，轮流复用</td><td class="px-4 py-2 border border-slate-200">共享对象只有 1 份，实例引用它</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">状态</td><td class="px-4 py-2 border border-slate-200">同一实例不同时刻可被复位重用</td><td class="px-4 py-2 border border-slate-200">共享部分只读不变；可变部分放实例</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">典型实现</td><td class="px-4 py-2 border border-slate-200">Stack/Queue + IPoolable + Reset</td><td class="px-4 py-2 border border-slate-200">Dictionary 缓存 + 不可变数据 + 资源引用</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">常见坑</td><td class="px-4 py-2 border border-slate-200">归还后仍使用、重复归还、未重置</td><td class="px-4 py-2 border border-slate-200">误改共享资源导致全场变化</td></tr>
            </tbody>
          </table>
        </div>

        <h3 class="text-md font-semibold text-slate-700 mb-2">配合方式：池里装的是「享元持有者」</h3>
        <p class="text-slate-600 mb-4 leading-relaxed">
          最典型的组合就是本文的子弹系统：<strong>对象池管理子弹节点实例</strong>（避免 100 发/秒的 Instantiate/QueueFree），
          <strong>享元管理每种子弹的共享数据与资源</strong>（避免每发子弹复制一份贴图、材质和数值）。
          子弹节点被池复用后，只需在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn</code> 时把享元引用重新指向新的类型即可，不需要为每个类型建一个独立的池。
        </p>

        <div class="mb-4">
          <Code language="text" :code="composeDiagram" title="🧭 池 + 享元协作关系" :hiddenToolbar="true" />
        </div>

        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            对象池像<strong>共享单车调度</strong>：车被反复借出、骑完归还、重新可用，重点是车的周转；
            享元像<strong>所有单车统一使用的模具和涂装规范</strong>：全城几百辆车共享同一套设计数据，重点是「不每辆车单独开模」。
            合起来就是：同一批车反复骑，而车型数据只维护一份。
          </p>
        </aside>
      </section>

      <!-- 9. 何时不该池化 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          何时不该池化
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象池不是免费午餐：它引入了生命周期管理、重置责任和状态污染风险。以下场景直接 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Instantiate / new</code> 更划算：
        </p>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>低频对象</strong>：Boss 每 40 秒出场一次、每关一个的存档点、一次性过场动画——创建一次的耗时远小于维护池的成本和出错概率。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>同时在场数量很少</strong>：整局同屏不超过十几个的对象（玩家、NPC、主敌方单位），GC/创建压力可以忽略，不值得池化。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>内存敏感平台</strong>：移动端/低配主机内存紧张。池会常驻一批闲置对象，如果峰值 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxIdle</code> 设置过大，反而是负担——要么调小闲置上限，要么换场景时彻底释放。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象持有大量独占资源</strong>：每个对象自带独立 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Image</code>、独立 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Resource</code> 或未清理的大数组，复用反而容易泄漏内存或残留状态。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>生命周期复杂、状态极多</strong>：对象有几十个互相依赖的子节点和订阅，<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Reset</code> 漏一项就出 bug——先拆小或用场景重载，别硬池化。</span></li>
        </ul>

        <h3 class="text-md font-semibold text-slate-700 mb-2">决策清单</h3>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">问题</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">如果是…</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">结论</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200">每秒创建次数 &gt; 10 或同屏 &gt; 50？</td><td class="px-4 py-2 border border-slate-200">是（子弹、粒子、飘字、敌人）</td><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-600">适合池化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">重置成本很低且字段少？</td><td class="px-4 py-2 border border-slate-200">是（位置/速度/生命值）</td><td class="px-4 py-2 border border-slate-200 font-semibold text-emerald-600">适合池化</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">大量实例共享同类配置/贴图？</td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-600">加一层享元</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">每个对象有独立资源或强状态依赖？</td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-600">谨慎，先拆状态</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200">低频/唯一对象？</td><td class="px-4 py-2 border border-slate-200">是</td><td class="px-4 py-2 border border-slate-200 font-semibold text-amber-600">不要池化</td></tr>
            </tbody>
          </table>
        </div>

        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>先用引擎的 Profiler / 帧时间统计确认瓶颈真的来自创建销毁，再上对象池。如果帧时间稳定 16ms，说明还没到需要池化的阶段——过早优化只会增加代码复杂度和 Bug 面。</p>
        </aside>
      </section>

      <!-- 10. 常见错误 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          常见错误与排查
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          对象池的 Bug 往往不是「池本身写错了」，而是<strong>调用方与对象之间没有遵守契约</strong>。下面这些几乎每个项目都会踩一遍：
        </p>

        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">错误</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">现象</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">根因 / 修复</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">归还后仍使用</td><td class="px-4 py-2 border border-slate-200">子弹已归还后又被别的发射取走，原持有者还在改它的位置/速度，导致子弹瞬移、双倍伤害</td><td class="px-4 py-2 border border-slate-200">归还即失效：<code class="bg-slate-100 px-1 rounded text-xs font-mono">Return</code> 后调用方立刻置空引用；对象内部 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_isActive</code> 守卫拒绝迟到回调；别把池对象存进事件闭包长期持有</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">重复归还</td><td class="px-4 py-2 border border-slate-200">同一实例两次入栈，之后被两次借出，同一颗子弹出现两个身份</td><td class="px-4 py-2 border border-slate-200">借出集合 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_rented.Remove()</code> 返回 false 就拒绝；<code class="bg-slate-100 px-1 rounded text-xs font-mono">_isActive</code> 守卫让 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Expire()</code> 幂等</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">未重置速度 / 信号订阅</td><td class="px-4 py-2 border border-slate-200">新子弹沿旧方向飞；或每次 &quot;取出&quot; 都 <code class="bg-slate-100 px-1 rounded text-xs font-mono">BodyEntered += ...</code>，第 N 次命中触发 N 次伤害</td><td class="px-4 py-2 border border-slate-200">信号只在 <code class="bg-slate-100 px-1 rounded text-xs font-mono">_Ready</code> 连一次；<code class="bg-slate-100 px-1 rounded text-xs font-mono">OnReturn</code> 清零速度、关处理；真要每次订阅，就成对 <code class="bg-slate-100 px-1 rounded text-xs font-mono">-=</code> 取消</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">池无限增长</td><td class="px-4 py-2 border border-slate-200">异常刷怪或弹幕脚本 bug 时内存持续上涨，最终 OOM</td><td class="px-4 py-2 border border-slate-200">设置 <code class="bg-slate-100 px-1 rounded text-xs font-mono">maxCapacity</code> 与 <code class="bg-slate-100 px-1 rounded text-xs font-mono">maxIdle</code>；暴露统计并监控 <code class="bg-slate-100 px-1 rounded text-xs font-mono">CreatedCount</code></td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">资源泄漏</td><td class="px-4 py-2 border border-slate-200">切场景后旧子弹仍在树里、或池持有已 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code> 节点的引用</td><td class="px-4 py-2 border border-slate-200">池随场景节点释放；Autoload 池在场景切换时清空队列并释放节点；不要绕过池 <code class="bg-slate-100 px-1 rounded text-xs font-mono">QueueFree</code> 子弹</td></tr>
              <tr><td class="px-4 py-2 border border-slate-200 font-semibold">误改共享资源</td><td class="px-4 py-2 border border-slate-200">改了一发子弹的颜色，所有同类型子弹一起变色</td><td class="px-4 py-2 border border-slate-200">享元只读；实例差异放 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Modulate</code> 等外部状态；需要独立材质就 <code class="bg-slate-100 px-1 rounded text-xs font-mono">Duplicate()</code></td></tr>
            </tbody>
          </table>
        </div>

        <p class="text-slate-600 mb-2 leading-relaxed">一个典型的「归还后仍使用」错误长这样：</p>
        <div class="mb-4">
          <Code language="csharp" :code="mistakeCode" title="❌ 典型错误：归还后继续操作引用" />
        </div>

        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：C# 事件是强引用</strong><br/>
            <code class="bg-amber-100 px-1 rounded text-xs font-mono">bullet.RequestReturn += ReturnBullet;</code> 让池持有子弹、子弹也持有池方法，只要池和子弹同生共死就没问题；
            但如果子弹会在池之外被销毁，事件订阅不会自动断开，形成悬挂引用。对象池的节点应统一由池管理生命周期，不要混用外部 <code class="bg-amber-100 px-1 rounded text-xs font-mono">QueueFree</code>。
          </p>
        </aside>

        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>给对象池写一份最小自测：预热 N 个 → 借出 N 个 → 归还 N 个 → 再借 N 个，断言 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">CreatedCount</code> 没有变化、<code class="bg-emerald-100 px-1 rounded text-xs font-mono">IdleCount == RentedCount == 0</code>；
            再额外归还一次断言返回 false。把这些检查做成 <code class="bg-emerald-100 px-1 rounded text-xs font-mono">#if DEBUG</code> 断言或单元测试，比在游戏里肉眼找幽灵子弹快得多。
          </p>
        </aside>

        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            「归还后仍使用」很像前端把 DOM 节点从列表移除后仍保留旧引用并修改其属性——它已经不显示，但内存不释放，还可能在复用后被另一个数据项接管；
            「重复归还」像对象 URL <code class="bg-purple-100 px-1 rounded text-xs font-mono">URL.revokeObjectURL</code> 调两次或事件监听重复 <code class="bg-purple-100 px-1 rounded text-xs font-mono">addEventListener</code>；
            所以前端框架用 keyed diff + 生命周期钩子，游戏里用 <code class="bg-purple-100 px-1 rounded text-xs font-mono">IPoolable</code> + 借出集合，思路一致：<strong>用显式状态机管理复用</strong>。
          </p>
        </aside>
      </section>

      <!-- 11. 小结 -->
      <section id="sec-11" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">11</span>
          小结
        </h2>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>对象池</strong>解决「高频创建/销毁」：借 → 用 → 还，核心是<strong>重置协议</strong>（<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">IPoolable</code>、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ResetForSpawn</code>）和<strong>生命周期管理</strong>（预热、上限、扩容、裁剪、释放）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>享元</strong>解决「大量实例重复持有相同数据」：共享只读内在状态（数值、贴图、材质、图集、类型配置），把可变外部状态（位置、速度、寿命、染色）留在实例上。享元绝不能被子类/实例改写。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两者互补</strong>：池管理实例、享元管理共享数据；「池里的子弹持有享元引用」是最常见组合，不需要为每种类型开一个池。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>自保手段</strong>：借出集合防重复归还、<code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_isActive</code> 幂等守卫、信号只在 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">_Ready</code> 连一次、统计上 HUD、DEBUG 自测。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>克制使用</strong>：低频对象、唯一对象、强状态对象不池化；内存敏感平台控制 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">maxIdle</code> 并随场景释放。先测量，再优化。</span></li>
        </ul>

        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go（回顾）：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 教你「归还前手动清零」，连接池教你「预热 + 上限 + 借还超时」；
            游戏对象池就是这两者的合体，再额外多了一条「渲染/物理状态也要重置」。
            写完本篇再回头看 <code class="bg-teal-100 px-1 rounded text-xs font-mono">sync.Pool</code> 的文档，会发现「池化不是缓存，而是生命周期复用」这句话是通用的。
          </p>
        </aside>

        <p class="text-slate-600 leading-relaxed">
          下一节我们把「可替换的算法」抽成策略对象：伤害公式、难度调节、掉落规则如何在运行时切换，以及数值平衡与动态难度（DDA）该怎么设计、怎么验证。
        </p>
      </section>

    </main>

    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'game-dp-gameplay-1-factory-prototype'" text="← 上一节：工厂与原型" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'game-dp-gameplay-3-strategy-balance'" text="下一节：策略与数值平衡 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { Code, Nav, Link } from 'components'

const navList = [
  { id: 'sec-1', name: '为什么需要对象池' },
  { id: 'sec-2', name: '三段式协议：取用还' },
  { id: 'sec-3', name: '泛型 ObjectPool<T>' },
  { id: 'sec-4', name: 'Godot 子弹池' },
  { id: 'sec-5', name: '生命周期策略' },
  { id: 'sec-6', name: '享元模式' },
  { id: 'sec-7', name: '享元 Registry' },
  { id: 'sec-8', name: '对象池 vs 享元' },
  { id: 'sec-9', name: '何时不该池化' },
  { id: 'sec-10', name: '常见错误' },
  { id: 'sec-11', name: '小结' },
]

// 1. 反例：每发子弹都创建销毁
const naiveSpawnCode = `using Godot;

public partial class NaiveGun : Node2D
{
    [Export] public PackedScene BulletScene { get; set; } = null!;
    [Export] public float FireInterval { get; set; } = 0.05f;

    private float _cooldown;

    public override void _PhysicsProcess(double delta)
    {
        _cooldown -= (float)delta;
        if (_cooldown <= 0f && Input.IsActionPressed("fire"))
        {
            _cooldown = FireInterval;
            Fire(GlobalPosition, Vector2.Right.Rotated(GlobalRotation));
        }
    }

    private void Fire(Vector2 pos, Vector2 dir)
    {
        // 每发都：实例化整棵节点树 -> 进树触发 _Ready -> 用完 QueueFree
        var bullet = BulletScene.Instantiate<Bullet>();
        AddChild(bullet);
        bullet.GlobalPosition = pos;
        bullet.Direction = dir;
        // 子弹自身在超时或命中后 QueueFree()
    }
}`

// 2. 生命周期示意图
const lifecycleDiagram = `           ┌──────────────── 闲置区 Stack（LIFO） ────────────────┐
           │   [子弹A] [子弹B] [子弹C] ...                        │
           └────────┬───────────────────────────────▲──────────────┘
                    │ Rent(): Pop()                 │ Return():
                    │ 栈空 -> 自动创建 / 抛上限     │ 校验归属 + OnReturn()
                    ▼                               │ 闲置满了 -> Discard
           ┌────────────────┐   ResetForSpawn   ┌───┴────────────┐
           │ 借出 (Rented)  │ ───────────────▶  │ 运行中 (Active) │
           │ OnRent() 开处理 │  写入本次参数      │ 碰撞/超时/出屏  │
           └────────────────┘                   └───────┬────────┘
                                                        │ 触发归还事件
                                                        ▼
                                              回到闲置区 or 被淘汰`

// 3. 泛型对象池
const objectPoolCode = `using System;
using System.Collections.Generic;
using Godot;

// 可池化对象实现这个接口：池只负责调度，重置与状态切换交给对象自己
public interface IPoolable
{
    void OnRent();      // 取出后：恢复工作状态（开处理/开碰撞/显示）
    void OnReturn();    // 归还前：清理状态（停处理/关碰撞/清速度/隐藏）
}

public sealed class ObjectPool<T> where T : class, IPoolable
{
    private readonly Func<T> _factory;
    private readonly Action<T>? _onDiscard;
    private readonly Stack<T> _idle = new();       // 闲置区：LIFO
    private readonly HashSet<T> _rented = new();   // 借出集合：防重复借出/归还
    private readonly int _maxIdle;                 // 闲置区保留上限
    private readonly int _maxCapacity;             // 总创建上限，0 = 不限
    private readonly bool _allowGrow;              // 闲置不足时是否现场创建
    private int _created;

    public int IdleCount => _idle.Count;
    public int RentedCount => _rented.Count;
    public int CreatedCount => _created;

    public ObjectPool(
        Func<T> factory,
        int prewarm = 0,
        int maxIdle = 64,
        int maxCapacity = 0,
        bool allowGrow = true,
        Action<T>? onDiscard = null)
    {
        _factory = factory ?? throw new ArgumentNullException(nameof(factory));
        _onDiscard = onDiscard;
        _maxIdle = Math.Max(0, maxIdle);
        _maxCapacity = Math.Max(0, maxCapacity);
        _allowGrow = allowGrow;

        // 预热：启动/加载阶段先造好，战斗中零分配
        for (int i = 0; i < prewarm; i++)
            _idle.Push(CreateOne());
    }

    private T CreateOne()
    {
        T item = _factory();
        _created++;
        return item;
    }

    public T Rent()
    {
        T item;
        if (_idle.Count > 0)
        {
            item = _idle.Pop();
        }
        else
        {
            if (!_allowGrow || (_maxCapacity > 0 && _created >= _maxCapacity))
            {
                throw new InvalidOperationException(
                    $"对象池已满：created={_created}, capacity={_maxCapacity}, rented={_rented.Count}");
            }
            item = CreateOne();
        }

        if (!_rented.Add(item))
            throw new InvalidOperationException("同一实例被重复借出，池状态已损坏");

        item.OnRent();
        return item;
    }

    public bool Return(T item)
    {
        if (item == null) return false;

        // 关键校验：不在借出集合里 = 不是本池的，或者已经归还过了
        if (!_rented.Remove(item))
        {
            GD.PushWarning("对象池：重复归还或归还了不属于本池的对象，已忽略");
            return false;
        }

        item.OnReturn();

        if (_idle.Count >= _maxIdle)
        {
            // 闲置区已满：不再保留，交给 onDiscard 释放（Godot 里是 QueueFree）
            _created--;
            _onDiscard?.Invoke(item);
            return true;
        }

        _idle.Push(item);
        return true;
    }

    // 整池清空（换场景 / 关闭关卡时调用）
    public void Clear()
    {
        while (_idle.Count > 0)
        {
            T item = _idle.Pop();
            _created--;
            _onDiscard?.Invoke(item);
        }
        _rented.Clear(); // 仍在使用的对象交给调用方/场景树释放
    }
}`

// 4. 子弹脚本
const bulletCode = `using Godot;
using System;

public partial class Bullet : Area2D, IPoolable
{
    [Export] public float DefaultSpeed { get; set; } = 900f;
    [Export] public float DefaultLifetime { get; set; } = 2.0f;

    private Vector2 _velocity;
    private float _lifeLeft;
    private int _damage;
    private bool _isActive;

    // 归还请求：子弹不直接知道池，只发事件，由池决定复用还是销毁
    public event Action<Bullet>? RequestReturn;

    public override void _Ready()
    {
        // 节点在池里反复使用，_Ready 只执行一次 -> 信号只连一次
        BodyEntered += OnBodyEntered;
    }

    // ---- IPoolable：取出 ----
    public void OnRent()
    {
        _isActive = true;
        Visible = true;
        SetDeferred(Area2D.PropertyName.Monitoring, true);
        SetPhysicsProcess(true);
    }

    // 每次发射必须调用：写入本次的位置/方向/伤害/速度
    public void ResetForSpawn(Vector2 position, Vector2 direction, int damage, float speed = -1f)
    {
        GlobalPosition = position;
        float v = speed > 0f ? speed : DefaultSpeed;
        _velocity = direction.Normalized() * v;
        _damage = damage;
        _lifeLeft = DefaultLifetime;
        Rotation = _velocity.Angle();
        Visible = true;
        SetPhysicsProcess(true);
    }

    public override void _PhysicsProcess(double delta)
    {
        if (!_isActive) return;

        GlobalPosition += _velocity * (float)delta;
        _lifeLeft -= (float)delta;
        if (_lifeLeft <= 0f)
            Expire();
    }

    private void OnBodyEntered(Node2D body)
    {
        if (!_isActive) return;
        if (body.HasMethod("TakeDamage"))
            body.Call("TakeDamage", _damage);
        Expire();
    }

    // 幂等：重复触发只处理一次，防止归还不能重复
    private void Expire()
    {
        if (!_isActive) return;
        _isActive = false;
        RequestReturn?.Invoke(this);
    }

    // ---- IPoolable：归还 ----
    public void OnReturn()
    {
        _isActive = false;
        _velocity = Vector2.Zero;
        _damage = 0;
        _lifeLeft = 0f;
        Visible = false;
        SetPhysicsProcess(false);
        SetDeferred(Area2D.PropertyName.Monitoring, false);
    }
}`

// 5. 子弹池
const bulletPoolCode = `using Godot;

public partial class BulletPool : Node
{
    [Export] public PackedScene BulletScene { get; set; } = null!;
    [Export] public int PrewarmCount { get; set; } = 64;
    [Export] public int MaxIdle { get; set; } = 256;
    [Export] public int MaxCapacity { get; set; } = 512;

    private ObjectPool<Bullet> _pool = null!;
    private Node _bulletRoot = null!;

    public int IdleCount => _pool.IdleCount;
    public int RentedCount => _pool.RentedCount;
    public int CreatedCount => _pool.CreatedCount;

    public override void _Ready()
    {
        // 用一个子节点收拢所有子弹，方便层级管理与取出时展示顺序
        _bulletRoot = new Node { Name = "Bullets" };
        AddChild(_bulletRoot);

        _pool = new ObjectPool<Bullet>(
            factory: CreateBullet,
            prewarm: PrewarmCount,
            maxIdle: MaxIdle,
            maxCapacity: MaxCapacity,
            allowGrow: true,
            onDiscard: b => b.QueueFree());

        GD.Print($"[BulletPool] 预热完成: created={_pool.CreatedCount} idle={_pool.IdleCount} rented={_pool.RentedCount}");
    }

    private Bullet CreateBullet()
    {
        var b = BulletScene.Instantiate<Bullet>();
        _bulletRoot.AddChild(b); // 触发一次 _Ready，连好 BodyEntered
        b.SetPhysicsProcess(false);
        b.SetDeferred(Area2D.PropertyName.Monitoring, false);
        b.Visible = false;
        b.RequestReturn += ReturnBullet; // 只订阅一次
        return b;
    }

    public Bullet? TryFire(Vector2 pos, Vector2 dir, int damage, float speed = -1f)
    {
        try
        {
            Bullet b = _pool.Rent();
            b.ResetForSpawn(pos, dir, damage, speed);
            _bulletRoot.MoveChild(b, _bulletRoot.GetChildCount() - 1); // 最新子弹画在最上层
            return b;
        }
        catch (System.InvalidOperationException ex)
        {
            // 容量上限保护：丢弃这次发射请求，而不是让游戏崩溃
            GD.PushWarning($"[BulletPool] {ex.Message}");
            return null;
        }
    }

    private void ReturnBullet(Bullet bullet)
    {
        _pool.Return(bullet);
    }

    public override void _ExitTree()
    {
        // 池节点随场景销毁时，确保闲置子弹也被释放
        _pool?.Clear();
    }
}`

// 5b. 释放与清理补充示例
const releaseCode = `// 方式一：池挂在关卡节点下（随场景销毁）
//   Level.tscn 释放 -> BulletPool._ExitTree() -> _pool.Clear() -> 闲置节点 QueueFree

// 方式二：池是跨场景单例时，手动在场景切换前释放
public void ReleaseAll()
{
    // 1) 先把还在飞行的子弹全部强制归还（或直接 QueueFree）
    foreach (var b in _pool.RentedSnapshot())
        b.QueueFree(); // 已释放的节点不再归还，避免池持有失效引用

    // 2) 清空闲置区
    _pool.Clear();
    GD.Print($"[BulletPool] 已释放，created={_pool.CreatedCount}");
}

// ObjectPool<T> 里补充：只读快照，便于安全清理
public IReadOnlyCollection<T> RentedSnapshot() => _rented;
// 注意：迭代时不要修改 _rented，先 ToArray() 拷贝
// foreach (var b in _pool.RentedSnapshot().ToArray()) { ... }`

// 6. 享元示意图
const flyweightDiagram = `                    ┌──────────────────────────────┐
                    │  BulletFlyweightRegistry     │
                    │  Id -> BulletFlyweight       │
                    └──────────────┬───────────────┘
                                   │ 只读引用
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
      ┌───────────────┐    ┌───────────────┐    ┌───────────────┐
      │ 子弹实例 #1   │    │ 子弹实例 #2   │    │ 子弹实例 #3   │
      │ pos / vel     │    │ pos / vel     │    │ pos / vel     │  <- 外部状态
      │ life / tint   │    │ life / tint   │    │ life / tint   │     （每发不同）
      └───────┬───────┘    └───────┬───────┘    └───────┬───────┘
              └────────────────────┼────────────────────┘
                                   ▼
                    共享：Damage / Speed / Lifetime / Texture / Material
                              （内在状态，只存一份）`

// 7. 享元 Registry
const flyweightCode = `using Godot;
using System.Collections.Generic;

// 配置资源：策划在 Inspector / 资源文件里填写
[GlobalClass]
public partial class BulletTypeConfig : Resource
{
    [Export] public int Damage { get; set; } = 10;
    [Export] public float Speed { get; set; } = 900f;
    [Export] public float Lifetime { get; set; } = 2f;
    [Export] public float Piercing { get; set; } = 0f;
    [Export] public string TexturePath { get; set; } = "res://art/bullet_default.png";
}

// 享元：只读内在状态，被所有同类型子弹共享
public sealed class BulletFlyweight
{
    public string Id { get; }
    public int Damage { get; }
    public float Speed { get; }
    public float Lifetime { get; }
    public float Piercing { get; }
    public Texture2D Texture { get; }
    public Material Material { get; }

    public BulletFlyweight(
        string id, int damage, float speed, float lifetime, float piercing,
        Texture2D texture, Material material)
    {
        Id = id;
        Damage = damage;
        Speed = speed;
        Lifetime = lifetime;
        Piercing = piercing;
        Texture = texture;
        Material = material;
    }
}

// 享元工厂 + 缓存：同一个 Id 永远返回同一个实例
public sealed class BulletFlyweightRegistry
{
    private readonly Dictionary<string, BulletFlyweight> _byId = new();
    private readonly Dictionary<string, Texture2D> _textures = new();
    private readonly Dictionary<string, Material> _materials = new();

    public void Register(string id, string configPath)
    {
        if (_byId.ContainsKey(id))
        {
            GD.PushWarning($"子弹类型 {id} 重复注册，已忽略");
            return;
        }

        var cfg = GD.Load<BulletTypeConfig>(configPath);
        Texture2D tex = GetSharedTexture(cfg.TexturePath);
        Material mat = GetSharedMaterial(cfg.TexturePath);

        _byId[id] = new BulletFlyweight(
            id, cfg.Damage, cfg.Speed, cfg.Lifetime, cfg.Piercing, tex, mat);
    }

    public BulletFlyweight Get(string id)
    {
        if (!_byId.TryGetValue(id, out var fw))
            throw new KeyNotFoundException($"未注册的子弹类型: {id}");
        return fw;
    }

    // 贴图按路径去重：多个类型引用同一张贴图时只加载/保存一份
    private Texture2D GetSharedTexture(string path)
    {
        if (!_textures.TryGetValue(path, out var tex))
        {
            tex = GD.Load<Texture2D>(path);
            _textures[path] = tex;
        }
        return tex;
    }

    // 材质按类型共享；需要每发不同颜色时用节点的 Modulate，不要改这个材质
    private Material GetSharedMaterial(string key)
    {
        if (!_materials.TryGetValue(key, out var mat))
        {
            mat = new CanvasItemMaterial();
            _materials[key] = mat;
        }
        return mat;
    }
}`

// 7b. 子弹接入享元
const bulletFlyweightUseCode = `// 在 Bullet.cs 中新增：共享部分来自享元，可变部分写入自身字段
private BulletFlyweight _flyweight = null!;
private Sprite2D _sprite = null!;

public override void _Ready()
{
    _sprite = GetNode<Sprite2D>("Sprite2D");
    BodyEntered += OnBodyEntered;
}

// 由 BulletPool 在 ResetForSpawn 时调用（可合并进 ResetForSpawn 参数）
public void ApplyFlyweight(BulletFlyweight fw, Color tint)
{
    _flyweight = fw;

    // 共享：贴图与材质（不改写它们）
    _sprite.Texture = fw.Texture;
    _sprite.Material = fw.Material;

    // 外部状态：这个子弹自己的颜色、伤害、速度、寿命
    Modulate = tint;
    _damage = fw.Damage;
    _velocity = _velocity.Normalized() * fw.Speed;
    _lifeLeft = fw.Lifetime;
}

// 发射处（BulletPool）
// var fw = _registry.Get("fire");
// var b = _pool.Rent();
// b.ResetForSpawn(pos, dir, fw.Damage, fw.Speed);
// b.ApplyFlyweight(fw, new Color(1f, 0.6f, 0.2f)); // 每发可不同，且不影响别人`

// 8. 协作关系
const composeDiagram = `BulletPool（对象池：管实例）
  ├── ObjectPool<Bullet>  idle stack / rented set / maxCapacity
  ├── Bullet #1 ──引用──▶ BulletFlyweight("fire")  ──▶ Texture2D(共享) + Material(共享)
  ├── Bullet #2 ──引用──▶ BulletFlyweight("fire")  ──▶ 同一份贴图/材质
  └── Bullet #3 ──引用──▶ BulletFlyweight("ice")   ──▶ 另一份共享配置

生命周期：池负责「什么时候造、什么时候还、还了怎么重置」
享元负责「同类型共享什么、哪些字段只读、资源去重」
两者正交：可以只池化不享元，也可以只享元不池化`

// 输出
const poolOutput = `[BulletPool] 预热完成: created=64 idle=64 rented=0
[BulletPool] 发射 60 发: created=64 idle=4 rented=60
[BulletPool] 第 65 发需要扩容: created=65 idle=0 rented=65
[BulletPool] 发射 200 发并等全部命中/超时后: created=96 idle=96 rented=0
[BulletPool] 再次连续发射 100 发: created=96 idle=0 rented=100  # 零创建
[BulletPool] 容量上限 512 生效: 第 513 个同时在场请求被拒绝并警告`

// 10. 常见错误示例
const mistakeCode = `// ❌ 错误：归还后仍持有并修改引用
public void OnBulletHitEnemy(Bullet bullet, Enemy enemy)
{
    enemy.TakeDamage(bullet.Damage);
    _pool.Return(bullet);

    // 错误 1：归还后继续访问 bullet —— 它可能已被下一发发射取走
    bullet.GlobalPosition = enemy.GlobalPosition; // 会把别人的子弹拽过来

    // 错误 2：把 bullet 存进协程/计时器/Tween 回调，稍后仍会操作它
    GetTree().CreateTimer(0.2).Timeout += () => bullet.Explode();

    // 正确做法：归还前完成所有结算；需要延迟效果就传数据而非对象引用
    // Vector2 hitPos = bullet.GlobalPosition;
    // _pool.Return(bullet);
    // SpawnExplosion(hitPos);
}

// ❌ 错误：每次取出都重复订阅信号
public void OnRent()
{
    BodyEntered += OnBodyEntered; // 第 2 次复用后一次命中会触发 2 次伤害
}

// ✅ 正确：只在 _Ready 时订阅一次，或用 bool 标记防止重复订阅`

</script>

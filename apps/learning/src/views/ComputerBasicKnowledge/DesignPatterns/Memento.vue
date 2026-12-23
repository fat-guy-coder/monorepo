<template>
  <div class="cs-doc min-h-screen bg-linear-to-br from-slate-50 to-blue-50">
    <!-- 页面头部 -->
    <header class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl font-bold text-slate-800">备忘录模式 Memento</h1>
          <p class="text-sm text-slate-500 mt-1">在不破坏封装的前提下捕获并恢复对象内部状态——撤销、草稿、存档与检查点的共同底座</p>
        </div>
        <div class="flex items-center gap-3 shrink-0">
          <span class="text-xs text-slate-500 bg-cyan-50 border border-cyan-200 px-3 py-1 rounded-full">行为型模式</span>
        </div>
      </div>
    </header>
    <!-- 主体内容 -->
    <main class="max-w-4xl mx-auto px-6 py-8 space-y-6">
      <Nav :list="navList" title="目录" position="top-right" :showBackToTop="true" :showChild="false" />
      <!-- 1. 概念与解决的问题 -->
      <section id="sec-1" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">1</span>
          概念与解决的问题
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          备忘录模式（Memento Pattern）解决一个非常具体的问题：<strong>「把对象的某一个历史状态存下来，之后能把对象恢复成那个样子，但又不让外部代码窥探对象的内部字段」</strong>。
          游戏里的存档点、Boss 战重来、编辑器的 Ctrl+Z、表单的「保存草稿」、后端任务的断点续跑，本质上都是同一件事。
        </p>
        <p class="text-slate-600 mb-4 leading-relaxed">
          如果没有这个模式，通常只有两条路，但都不理想：
        </p>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-red-50 border border-red-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-red-800 mb-1">❌ 让外部直接读写字段</p>
            <p class="text-xs text-red-700 leading-relaxed">Caretaker 为了保存状态，必须知道 Originator 有哪些私有字段、如何拷贝；一旦内部字段调整，历史记录逻辑全要改，封装被撕开。</p>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">❌ 让对象自己管历史</p>
            <p class="text-xs text-amber-700 leading-relaxed">把「撤销栈、版本列表、容量上限」塞进业务对象，业务逻辑和状态管理纠缠在一起，违反单一职责，也不方便给多个对象统一管理历史。</p>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-emerald-800 mb-1">✅ 用备忘录做中介</p>
            <p class="text-xs text-emerald-700 leading-relaxed">Originator 自己生成一张「不可变的快照」交给 Caretaker 保管；恢复时把快照交回 Originator，由它自己解读。外部只搬运盒子，不打开盒子。</p>
          </div>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 mb-4">
          <p class="text-sm font-semibold text-slate-700 mb-2">🎯 一句话定义</p>
          <p class="text-sm text-slate-600 leading-relaxed">
            在不破坏封装性的前提下，捕获一个对象的内部状态，并在该对象之外保存这个状态，以便之后将该对象恢复到原先保存的状态。
          </p>
        </div>
        <div class="mb-4">
          <Code language="text" :code="conceptDiagram" title="🧭 备忘录模式：问题与解法示意" :hiddenToolbar="true" />
        </div>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            就像 React 里每次更新都产出一个新的不可变 state 对象，Redux DevTools 把这些 state 存在时间线里，点击任意一条就能「时间旅行」回到当时的界面；
            也像富文本编辑器维护的 undo 栈：每次保存的是整篇文档的快照（而不是让 UI 组件自己去翻内部变量）。备忘录就是「一份不可变 state 快照 + 一个历史列表」。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            在 Go 后端里，备忘录类似数据库事务的 <strong>SAVEPOINT / 回滚</strong>，或一个可重试任务在每步成功后保存的 <strong>检查点（checkpoint）</strong>：
            任务执行到一半失败，从最近一次成功的检查点继续，而不是从头再来。差别在于，数据库保存的是事务内可见的数据页/日志，而备忘录保存的是应用层对象的内存状态，通常用拷贝或序列化实现。
          </p>
        </aside>
        <aside class="bg-orange-50 border-l-4 border-orange-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-orange-800"><strong>🌍 现实类比：</strong><br/>
            玩横版动作游戏时，经过篝火会「存档」，Boss 把你打死后从篝火复活——篝火记录的是<strong>角色此刻的位置、血量、金币、已开启的门</strong>；
            游戏系统只知道「有一个存档文件编号」，并不需要理解你背包里每件装备怎么用。备忘录就是这张存档卡，管理者是存读档菜单，角色本身负责「怎么生成/读回自己的状态」。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>备忘录模式的重点不是「保存数据」，而是<strong>「保存数据的责任边界」</strong>：
            Originator 决定存什么、怎么读回；Caretaker 决定存几份、何时存、何时回滚；外部代码无法直接修改快照内容。理解了这条边界，就不会把它写成「给对象加个 public history 数组」。
          </p>
        </aside>
      </section>
      <!-- 2. 结构与角色 -->
      <section id="sec-2" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">2</span>
          结构与角色
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          备忘录模式只有三个角色，但每个角色都有自己的「能做什么」和「绝对不能做什么」。真正把封装守住的关键，是 <strong>Memento 对外只暴露窄接口</strong>。
        </p>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
          <div class="bg-cyan-50 border border-cyan-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-cyan-800 mb-1">📝 发起人 Originator</p>
            <p class="text-xs text-cyan-700 leading-relaxed mb-2">拥有内部状态、拥有业务行为的对象。它<strong>自己创建</strong>备忘录保存当前状态，也<strong>自己从备忘录恢复</strong>状态。</p>
            <ul class="text-xs text-cyan-700 space-y-1">
              <li>▸ 提供状态修改方法（type、move、hit…）</li>
              <li>▸ <code class="bg-cyan-100 px-1 rounded">save()</code> 生成 Memento</li>
              <li>▸ <code class="bg-cyan-100 px-1 rounded">restore(m)</code> 读回 Memento</li>
            </ul>
          </div>
          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-amber-800 mb-1">💾 备忘录 Memento</p>
            <p class="text-xs text-amber-700 leading-relaxed mb-2">状态的只读载体。构造后<strong>不可改变</strong>，只有 Originator 能读懂它的内容，Caretaker 只能保存/传递它。</p>
            <ul class="text-xs text-amber-700 space-y-1">
              <li>▸ 保存状态字段或序列化数据</li>
              <li>▸ 对外是窄接口（不透明对象）</li>
              <li>▸ 不加任何业务逻辑</li>
            </ul>
          </div>
          <div class="bg-violet-50 border border-violet-200 rounded-xl p-4">
            <p class="text-sm font-semibold text-violet-800 mb-1">🗂️ 管理者 Caretaker</p>
            <p class="text-xs text-violet-700 leading-relaxed mb-2">历史的守护者。负责保存备忘录列表、维护当前指针、决定何时保存和恢复，<strong>但不检查也不修改备忘录内容</strong>。</p>
            <ul class="text-xs text-violet-700 space-y-1">
              <li>▸ 维护 Memento 列表 / 栈</li>
              <li>▸ 支持 undo / redo / 回滚到任意版本</li>
              <li>▸ 控制历史数量、清理过期快照</li>
            </ul>
          </div>
        </div>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">角色</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">应该做的事</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">不应该做的事</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Originator</td>
                <td class="px-4 py-2 border border-slate-200">创建快照、从快照恢复、维护自己的业务状态</td>
                <td class="px-4 py-2 border border-slate-200">保存历史列表（历史管理交给 Caretaker）</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Memento</td>
                <td class="px-4 py-2 border border-slate-200">冻结保存一份状态数据，保证不可变</td>
                <td class="px-4 py-2 border border-slate-200">对外暴露可写字段、放入业务方法、持有会变化的外部引用</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">Caretaker</td>
                <td class="px-4 py-2 border border-slate-200">存快照、维护顺序/指针、限制数量、触发回滚</td>
                <td class="px-4 py-2 border border-slate-200">读取快照里的业务字段、拼装/修改快照内容、替 Originator 更新状态</td>
              </tr>
            </tbody>
          </table>
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">执行流程拆解</h3>
        <ol class="space-y-3 mb-4">
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">1</span>
            <span class="text-slate-600"><strong>正常操作</strong>：用户/游戏循环通过 Originator 的业务方法改变状态（输入文字、扣血、移动到新位置）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">2</span>
            <span class="text-slate-600"><strong>保存</strong>：Caretaker 收到「保存」指令后向 Originator 要一份快照，Originator 生成 Memento 并返回；Caretaker 只看到不透明的快照对象，把它压入历史列表。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">3</span>
            <span class="text-slate-600"><strong>继续操作</strong>：状态继续变化，但快照中的值不会被影响（前提是快照做了深拷贝或使用了不可变数据）。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">4</span>
            <span class="text-slate-600"><strong>恢复</strong>：用户点击撤销/读档，Caretaker 选出一份 Memento 交还给 Originator；Originator 用它覆盖内部状态，界面/游戏世界随之刷新。</span>
          </li>
          <li class="flex gap-3">
            <span class="shrink-0 w-6 h-6 bg-cyan-500 text-white rounded-full flex items-center justify-center text-xs font-bold">5</span>
            <span class="text-slate-600"><strong>分支处理</strong>：如果是撤销历史（undo/redo），在恢复旧版本后再次保存新快照，通常要丢弃「当前指针之后的旧重做分支」，类似于浏览器前进历史被新导航覆盖。</span>
          </li>
        </ol>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：窄接口与宽接口</strong><br/>
            在经典 GoF 描述里，Memento 提供两种接口：<strong>宽接口</strong>只有 Originator 能用（读/写里面的状态），<strong>窄接口</strong>给 Caretaker 用（只能保存和传递，不能读）。
            TypeScript 没有真正的包级私有，但可以用「private 字段 + 只读类型 / 工厂函数 + 闭包」模拟；Go 则天然可以用小写未导出字段，把状态类型做成不透明结构体，只暴露给同包内的 Originator。
            无论语言怎么实现，判断标准是：<strong>Caretaker 的代码里不应该出现快照内部字段名</strong>。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>让 Memento 成为「值对象」——创建后不再变化。JS/TS 里最省心的做法是保存前做深拷贝（<code class="bg-emerald-100 px-1 rounded text-xs font-mono">structuredClone</code>），恢复时再深拷贝一次，
            避免把同一个嵌套对象引用同时交给 Originator 和历史列表；如果追求不可变数据流，也可以每次状态变化都产生新对象，让快照直接引用旧对象，省掉拷贝。
          </p>
        </aside>
      </section>
      <!-- 3. 详细适用场景 -->
      <section id="sec-3" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">3</span>
          详细适用场景：前端 / 后端·Go / 游戏开发 / 日常工程
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          备忘录模式最适合<strong>「状态可以完整快照、恢复必须精确复现、封装不能破」</strong>的场景。下面按四个领域分别给出使用方式、边界与误用。
        </p>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          <strong>前端</strong>：编辑器 undo/redo、表单草稿、画布图层快照、状态时间旅行——最常见的坑是把 Vue reactive 代理或浅拷贝直接存进历史。
          <strong>后端·Go</strong>：任务检查点、Saga 补偿中间状态、配置回滚、断点续跑——用结构体深拷贝或 JSON 序列化做快照，slice 做历史，并发写要加锁。
          <strong>游戏·Godot C#</strong>：存档/读档、篝火检查点、Boss 重试、录像关键帧——快照只存纯数据，恢复后刷新节点与物理体。
          <strong>日常工程</strong>：发布前备份配置、迁移前快照、修订记录——重点是可验证、可回滚，并注意敏感数据。
        </p>
        <div class="overflow-x-auto mb-4">
          <table class="w-full text-sm border-collapse">
            <thead>
              <tr class="bg-slate-100 text-left">
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">领域</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">何时别用</th>
                <th class="px-4 py-2 border border-slate-200 font-semibold text-slate-700">常见误用</th>
              </tr>
            </thead>
            <tbody class="text-slate-600">
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">前端</td>
                <td class="px-4 py-2 border border-slate-200">富文本/代码编辑器 undo/redo；表单草稿；画布操作历史；需要「时间旅行」的调试工具</td>
                <td class="px-4 py-2 border border-slate-200">状态极大且每秒变化（如大列表每次滚动都存整份）、可以用事件溯源只记录增量时</td>
                <td class="px-4 py-2 border border-slate-200">用 <code class="bg-slate-100 px-1 rounded text-xs font-mono">{ ...state }</code> 存嵌套对象；把 Vue reactive 代理塞进历史；忘限制历史条数导致内存暴涨</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">后端·Go</td>
                <td class="px-4 py-2 border border-slate-200">批处理任务重试；配置回滚；Saga 步骤补偿；审批状态；爬虫/同步任务断点续跑</td>
                <td class="px-4 py-2 border border-slate-200">真正需要 ACID 的业务数据交给数据库事务，别把内存快照当持久化；高并发写路径上频繁深拷贝</td>
                <td class="px-4 py-2 border border-slate-200">快照存了 map/slice 却没复制，后续修改污染检查点；大对象整份写日志导致内存/磁盘暴涨；并发写历史没加锁</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">游戏·Godot C#</td>
                <td class="px-4 py-2 border border-slate-200">篝火/关卡检查点；Boss 重试；多存档槽；关卡重置；录像回放关键帧</td>
                <td class="px-4 py-2 border border-slate-200">每帧都存整份世界（应改增量/事件日志）；物理引擎内部状态无法可靠重建时不要承诺精确回放</td>
                <td class="px-4 py-2 border border-slate-200">直接保存 Node 引用而非数据；恢复时只改数值忘了同步 UI/物理体；存档没有版本号，更新字段后老存档读不出</td>
              </tr>
              <tr>
                <td class="px-4 py-2 border border-slate-200 font-semibold text-cyan-700">日常工程</td>
                <td class="px-4 py-2 border border-slate-200">变更前的可回滚点；多版本对照；临时实验；危险操作前留底</td>
                <td class="px-4 py-2 border border-slate-200">已有 Git 等成熟版本控制时重复造轮子；快照含密钥等敏感信息且未加密</td>
                <td class="px-4 py-2 border border-slate-200">「备份」只是重命名原文件；恢复时未验证完整性；快照和原状态共享底层文件/链接导致一起被改</td>
              </tr>
            </tbody>
          </table>
        </div>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>选型时问三个问题：<strong>① 恢复时需要完整对象状态还是只需要几个字段？</strong>（只恢复少数字段可考虑命令模式的反向操作）
            <strong>② 状态是值类型还是带引用/资源句柄？</strong>（带引用就要明确深拷贝与重建策略）
            <strong>③ 历史要保留多久、多少份？</strong>（决定容量上限与落盘策略）。三个问题都答清楚，再决定用全量快照还是增量日志。
          </p>
        </aside>
      </section>
      <!-- 4. 动画演示一 -->
      <section id="sec-4" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">4</span>
          🎬 动画演示一：编辑 → 保存快照 → 撤销 / 恢复
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          左边是 Originator（游戏任务编辑器），右边是 Caretaker（快照时间线）。点「修改状态」改变任务文本/金币/位置；点「保存快照」会生成一张 Memento 卡片飞入时间线；
          点「恢复上一快照」会高亮差异，并让金币数值平滑回滚到快照值。试试连续保存多个快照再回滚。
        </p>
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📏 快照数: {{ memSnapshots.length }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">🧭 当前指针: {{ memPointer >= 0 ? '#' + memSnapshots[memPointer].seq : '无' }}</span>
          <span class="bg-amber-50 text-amber-700 px-2 py-1 rounded-full">🌿 分支状态: {{ memPointer < memSnapshots.length - 1 ? '有重做分支' : '最新分支' }}</span>
          <span class="px-2 py-1 rounded-full font-medium" :class="memPlaying ? 'bg-emerald-100 text-emerald-700 animate-pulse' : 'bg-slate-100 text-slate-600'">{{ memPlaying ? '▶ 自动播放中' : '⏸ 手动模式' }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">{{ memStatus }}</span>
        </div>
        <div class="flex flex-wrap gap-2 mb-4">
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-500 text-white hover:bg-cyan-600 active:scale-95 transition-all duration-150" @click="memModify">⏭ 修改状态（切换）</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-indigo-500 text-white hover:bg-indigo-600 active:scale-95 transition-all duration-150" @click="memSave">💾 保存快照</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-amber-500 text-white hover:bg-amber-600 active:scale-95 transition-all duration-150" @click="memRestorePrev">↩️ 恢复上一快照</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-500 text-white hover:bg-emerald-600 active:scale-95 transition-all duration-150" @click="memPlay">▶ 播放演示</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 active:scale-95 transition-all duration-150" @click="memReset">↺ 重置</button>
        </div>
        <div class="relative bg-slate-50 rounded-xl border border-slate-200 p-4 overflow-hidden">
          <!-- 飞入的 Memento 卡片 -->
          <div
            v-if="memFlying"
            class="pointer-events-none absolute left-4 top-10 z-20 w-44 rounded-lg bg-indigo-600 text-white px-3 py-2 text-xs shadow-xl transition-all duration-700 ease-out"
            :class="memFlyOut ? 'translate-x-64 md:translate-x-[320px] scale-75 opacity-0' : 'translate-x-0 scale-100 opacity-100'"
          >
            <p class="font-bold">Memento #{{ memFlying.seq }}</p>
            <p class="opacity-80 truncate">{{ memFlying.data.text }}</p>
            <p class="opacity-80">🪙 {{ memFlying.data.coins }} · {{ memFlying.data.pos }}</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <!-- Originator -->
            <div
              class="rounded-xl border-2 p-4 bg-white transition-all duration-500"
              :class="memRestoring ? 'border-amber-400 shadow-lg shadow-amber-100' : 'border-cyan-200'"
            >
              <div class="flex items-center justify-between mb-3">
                <p class="text-xs font-semibold text-cyan-700">📝 Originator · 任务编辑器</p>
                <span
                  class="text-[10px] px-2 py-0.5 rounded-full transition-all duration-500"
                  :class="memRestoring ? 'bg-amber-100 text-amber-700' : 'bg-cyan-50 text-cyan-600'"
                >{{ memRestoring ? '正在恢复快照…' : '可编辑状态' }}</span>
              </div>
              <div class="space-y-3">
                <div class="flex items-center justify-between gap-3">
                  <span class="text-xs text-slate-500 shrink-0">任务文本</span>
                  <span
                    class="text-xs font-mono text-right break-all px-2 py-1 rounded transition-all duration-500"
                    :class="memChanged.includes('text') ? 'bg-amber-100 text-amber-700 ring-2 ring-amber-300 scale-[1.02]' : 'bg-slate-50 text-slate-700'"
                  >{{ memState.text }}</span>
                </div>
                <div class="flex items-center justify-between gap-3">
                  <span class="text-xs text-slate-500 shrink-0">金币</span>
                  <span
                    class="text-lg font-bold font-mono px-3 py-1 rounded-lg transition-all duration-500"
                    :class="memChanged.includes('coins') ? 'bg-amber-100 text-amber-700 ring-2 ring-amber-300' : 'bg-slate-50 text-slate-700'"
                  >🪙 {{ memState.coins }}</span>
                </div>
                <div class="flex items-center justify-between gap-3">
                  <span class="text-xs text-slate-500 shrink-0">位置</span>
                  <span
                    class="text-xs font-mono px-2 py-1 rounded transition-all duration-500"
                    :class="memChanged.includes('pos') ? 'bg-amber-100 text-amber-700 ring-2 ring-amber-300' : 'bg-slate-50 text-slate-700'"
                  >📍 {{ memState.pos }}</span>
                </div>
              </div>
              <div class="mt-4 pt-3 border-t border-dashed border-slate-200 flex items-center justify-between text-[11px] text-slate-400">
                <span>save() 生成快照</span>
                <span>restore(m) 恢复快照</span>
              </div>
            </div>
            <!-- Caretaker -->
            <div class="rounded-xl border border-slate-200 p-4 bg-white">
              <div class="flex items-center justify-between mb-3">
                <p class="text-xs font-semibold text-violet-700">🗂️ Caretaker · 快照时间线</p>
                <span class="text-[10px] text-slate-400">只存不读</span>
              </div>
              <div v-if="memSnapshots.length === 0" class="h-36 flex items-center justify-center rounded-lg border border-dashed border-slate-200 text-xs text-slate-400">
                还没有快照，点「保存快照」试试
              </div>
              <div v-else class="space-y-2 max-h-60 overflow-y-auto pr-1">
                <div
                  v-for="(m, i) in memSnapshots"
                  :key="m.seq"
                  class="rounded-lg border p-2.5 flex items-center gap-2 transition-all duration-500"
                  :class="i === memPointer ? 'border-cyan-400 bg-cyan-50 ring-2 ring-cyan-200 translate-x-0' : 'border-slate-200 bg-slate-50 opacity-80 -translate-x-0'"
                >
                  <div
                    class="shrink-0 w-9 h-9 rounded-full flex items-center justify-center text-xs font-bold text-white transition-all duration-500"
                    :class="i === memPointer ? 'bg-cyan-500 scale-105' : 'bg-slate-400'"
                  >#{{ m.seq }}</div>
                  <div class="flex-1 min-w-0">
                    <p class="text-xs font-semibold text-slate-700 truncate">{{ m.data.text }}</p>
                    <p class="text-[11px] text-slate-500">🪙 {{ m.data.coins }} · 📍 {{ m.data.pos }} · {{ m.time }}</p>
                  </div>
                  <span v-if="i === memPointer" class="text-[10px] font-semibold text-cyan-600 shrink-0">当前</span>
                </div>
              </div>
            </div>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mt-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：快照必须是「冻结的副本」</strong><br/>
            动画里保存的是 <code class="bg-amber-100 px-1 rounded text-xs font-mono">{ ...memState }</code> 生成的新对象，所以之后修改 Originator 不会影响历史卡片。
            如果在真实项目里直接存了原对象的引用，时间线里所有卡片会一起变化——历史记录看起来还在，内容却全是「现在」。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>恢复前记录「差异字段」，恢复后短暂高亮发生变化的区域（就像动画里的橙色边框），
            玩家/用户能立刻感知「我回到了哪个状态、哪些数值变了」。对游戏来说，这比静默恢复更容易排查误操作。
          </p>
        </aside>
      </section>
      <!-- 5. 动画演示二 -->
      <section id="sec-5" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">5</span>
          🎬 动画演示二：多检查点 / 版本回滚
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          游戏里通常不止一个存档：v1 村庄、v2 森林、v3 Boss 房间。每个版本都是一份 Memento，Caretaker 用指针标记「当前所在版本」。
          点击任意版本卡片即可回滚，指针会平滑移动、Originator 同步变化；回滚不会删除后面的版本，你还可以再前进回去。
        </p>
        <div class="flex flex-wrap items-center gap-2 mb-3 text-xs">
          <span class="bg-slate-100 px-2 py-1 rounded-full">📏 版本数: {{ verVersions.length }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">🧭 当前指针: {{ verVersions[verPointer].label }}</span>
          <span class="bg-violet-50 text-violet-700 px-2 py-1 rounded-full">🗂️ 历史保留: {{ verVersions.length }} 份</span>
          <span class="px-2 py-1 rounded-full font-medium" :class="verPlaying ? 'bg-emerald-100 text-emerald-700 animate-pulse' : 'bg-slate-100 text-slate-600'">{{ verPlaying ? '▶ 自动播放中' : '⏸ 手动模式' }}</span>
          <span class="bg-cyan-50 text-cyan-700 px-2 py-1 rounded-full">{{ verStatus }}</span>
        </div>
        <div class="flex flex-wrap gap-2 mb-4">
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-500 text-white hover:bg-cyan-600 active:scale-95 transition-all duration-150" @click="verSave">💾 保存新版本</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-indigo-500 text-white hover:bg-indigo-600 active:scale-95 transition-all duration-150" @click="verPrev">◀ 回退一格</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-indigo-500 text-white hover:bg-indigo-600 active:scale-95 transition-all duration-150" @click="verNext">前进一格 ▶</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-500 text-white hover:bg-emerald-600 active:scale-95 transition-all duration-150" @click="verPlay">▶ 自动演示</button>
          <button class="px-3 py-1.5 rounded-lg text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:bg-slate-50 active:scale-95 transition-all duration-150" @click="verReset()">↺ 重置</button>
        </div>
        <div class="bg-slate-50 rounded-xl border border-slate-200 p-4">
          <!-- 版本时间线 -->
          <div class="relative mb-1 h-6">
            <div
              class="absolute top-0 -translate-x-1/2 transition-all duration-500 ease-out"
              :style="{ left: verPointerLeft }"
            >
              <span class="text-[11px] font-bold text-amber-600 whitespace-nowrap">▼ 当前版本指针</span>
            </div>
          </div>
          <div class="relative pt-2 pb-3">
            <div class="absolute left-2 right-2 top-6 h-1 bg-slate-200 rounded-full"></div>
            <div class="relative flex items-stretch gap-2">
              <button
                v-for="(v, i) in verVersions"
                :key="v.label"
                class="flex-1 min-w-0 text-left rounded-xl border-2 p-3 bg-white transition-all duration-500 active:scale-95"
                :class="i === verPointer ? 'border-cyan-400 bg-cyan-50 shadow-md -translate-y-1' : 'border-slate-200 hover:border-cyan-200'"
                @click="verRollback(i)"
              >
                <div class="flex items-center justify-between mb-1 gap-1">
                  <span class="text-xs font-bold" :class="i === verPointer ? 'text-cyan-700' : 'text-slate-600'">💾 {{ v.label }}</span>
                  <span class="text-[10px] text-slate-400">{{ v.time }}</span>
                </div>
                <p class="text-xs font-semibold text-slate-700 truncate">{{ v.state.scene }}</p>
                <p class="text-[11px] text-slate-500">❤️ {{ v.state.hp }} · 🪙 {{ v.state.coins }}</p>
                <p class="text-[11px] text-slate-500">🧪 {{ v.state.potions }}</p>
                <p v-if="i === verPointer" class="text-[10px] font-semibold text-cyan-600 mt-1">● 当前生效</p>
                <p v-else class="text-[10px] text-slate-400 mt-1">点击回滚到此版本</p>
              </button>
            </div>
          </div>
          <!-- Originator 当前状态 -->
          <div
            class="mt-3 rounded-xl border-2 p-4 bg-white transition-all duration-500"
            :class="verFlashing ? 'border-amber-400 shadow-lg shadow-amber-100' : 'border-slate-200'"
          >
            <div class="flex items-center justify-between mb-3">
              <p class="text-xs font-semibold text-cyan-700">📝 Originator · 玩家当前状态</p>
              <span
                class="text-[10px] px-2 py-0.5 rounded-full transition-all duration-500"
                :class="verFlashing ? 'bg-amber-100 text-amber-700' : 'bg-slate-100 text-slate-500'"
              >{{ verFlashing ? '正在同步到历史版本…' : '与指针版本一致' }}</span>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
              <div
                class="rounded-lg p-3 transition-all duration-500"
                :class="verChanged.includes('scene') ? 'bg-amber-100 ring-2 ring-amber-300' : 'bg-slate-50'"
              >
                <p class="text-[11px] text-slate-500">场景</p>
                <p class="text-sm font-semibold text-slate-700 truncate">{{ verOrigin.scene }}</p>
              </div>
              <div
                class="rounded-lg p-3 transition-all duration-500"
                :class="verChanged.includes('hp') ? 'bg-amber-100 ring-2 ring-amber-300' : 'bg-slate-50'"
              >
                <p class="text-[11px] text-slate-500">生命</p>
                <p class="text-sm font-semibold text-slate-700">❤️ {{ verOrigin.hp }}</p>
              </div>
              <div
                class="rounded-lg p-3 transition-all duration-500"
                :class="verChanged.includes('coins') ? 'bg-amber-100 ring-2 ring-amber-300' : 'bg-slate-50'"
              >
                <p class="text-[11px] text-slate-500">金币</p>
                <p class="text-sm font-semibold text-slate-700">🪙 {{ verOrigin.coins }}</p>
              </div>
              <div
                class="rounded-lg p-3 transition-all duration-500"
                :class="verChanged.includes('potions') ? 'bg-amber-100 ring-2 ring-amber-300' : 'bg-slate-50'"
              >
                <p class="text-[11px] text-slate-500">药水</p>
                <p class="text-sm font-semibold text-slate-700">🧪 {{ verOrigin.potions }}</p>
              </div>
            </div>
            <p class="text-[11px] text-slate-400 mt-3">
              💡 回滚只移动指针，不删除快照：历史版本依然保留在时间线上，方便再次前进或对比。
            </p>
          </div>
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mt-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：「回滚」不是「删除」</strong><br/>
            编辑器的 undo/redo 和游戏的读档有一个重要差异：编辑器在回滚后如果产生新输入，通常会截断「指针之后」的重做分支；
            而游戏的多存档槽则希望保留所有历史存档。动画采用的是<strong>多存档槽模型</strong>（不截断），做编辑器时你需要在 <code class="bg-amber-100 px-1 rounded text-xs font-mono">save()</code> 里主动 <code class="bg-amber-100 px-1 rounded text-xs font-mono">splice(pointer + 1)</code> 截断分支。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>注意动画里的版本状态用独立对象保存（不是引用同一个 reactive 对象）。
            真实项目里还可以给每个快照记录 <strong>schema 版本号</strong>，以后给「玩家状态」加字段时，老存档也能按版本迁移；这在游戏存档后端尤其重要。
          </p>
        </aside>
      </section>
      <!-- 6. 基础实现 -->
      <section id="sec-6" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">6</span>
          实现代码：文本编辑器的撤销 / 重做
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          先写一个最小可运行的 TypeScript 版本：<strong>TextEditor</strong> 是 Originator，<strong>Memento</strong> 用只读接口表示，
          <strong>History</strong> 是 Caretaker（内部维护 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">stack + pointer</code>）。
          注意 Memento 里的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">state</code> 是快照那一刻的普通对象，不持有编辑器内部引用。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="editorUndoRedoCode" title="editor-undo-redo.ts（可直接用 tsx / ts-node 运行）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="editorUndoRedoOutput" title="📟 Output" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么 Memento 只存数据、不存方法：</strong>备忘录不是「编辑器的副本」，而是「数据快照」。恢复时由 Originator 自己解释数据，Caretaker 从头到尾不关心 <code class="bg-slate-100 px-1 rounded text-xs font-mono">content</code> 和 <code class="bg-slate-100 px-1 rounded text-xs font-mono">cursor</code> 怎么拼接。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么 push 时要 <code class="bg-slate-100 px-1 rounded text-xs font-mono">slice(0, pointer + 1)</code>：</strong>这是编辑器的「分支截断」：撤销到旧版本后再输入新内容，旧的重做分支作废，否则 redo 会跳到一条不再存在的未来时间线。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>为什么 undo 返回 Memento 而不是直接改对象：</strong>把「恢复」动作交给 Originator 执行，保持职责清晰；Caretaker 只负责给出「哪个历史点」。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>当前状态放哪里：</strong>真实编辑器通常把「当前状态」也作为历史中的一项（初始空文档入栈），这样 undo 起点更统一；示例为了简洁只存保存点，undo 到最早就停住。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：不要把“引用”存进快照</strong><br/>
            示例里的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">state</code> 只含字符串和数字，所以直接复制就够。
            一旦状态里有 <code class="bg-amber-100 px-1 rounded text-xs font-mono">string[]</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Map</code>、嵌套对象，<code class="bg-amber-100 px-1 rounded text-xs font-mono">{ ...state }</code> 只是浅拷贝——快照的数组和编辑器指向同一块内存，后续 <code class="bg-amber-100 px-1 rounded text-xs font-mono">push</code> 会同时改写「历史」。
          </p>
        </aside>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            如果项目用 Pinia/Vuex 或 React 状态库，可以把 <code class="bg-purple-100 px-1 rounded text-xs font-mono">History&lt;T&gt;</code> 看成一个极简的「时间旅行插件」：
            <code class="bg-purple-100 px-1 rounded text-xs font-mono">push</code> 对应每次 action 后记一条 state 快照，<code class="bg-purple-100 px-1 rounded text-xs font-mono">undo/redo</code> 对应 DevTools 里拖动时间滑块。
            不同点是你需要自己决定何时记录（每次按键？每次失焦？定时合并？），否则历史会过于碎。
          </p>
        </aside>
        <aside class="bg-teal-50 border-l-4 border-teal-400 rounded-r-xl p-4">
          <p class="text-sm text-teal-800"><strong>⚙️ 后端类比·Go：</strong><br/>
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">History&lt;T&gt;</code> 像 Go 里一个带容量限制的 <code class="bg-teal-100 px-1 rounded text-xs font-mono">[]Snapshot</code> 切片 + 索引；
            <code class="bg-teal-100 px-1 rounded text-xs font-mono">undo()</code> 像把任务进度回退到上一个检查点。区别是 Go 切片里的结构体如果是值拷贝（不含指针/map），天然就是独立快照；
            一旦包含 <code class="bg-teal-100 px-1 rounded text-xs font-mono">map</code> 或切片，就必须手动复制，否则多个检查点共享底层数组。
          </p>
        </aside>
      </section>
      <!-- 7. 进阶实现 -->
      <section id="sec-7" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">7</span>
          进阶实现：深拷贝快照、容量上限与表单草稿
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          真实项目里状态往往包含嵌套对象和数组。下面这段代码实现一个通用的 <strong>DraftCaretaker</strong>：
          保存时用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">structuredClone</code> 做深拷贝，恢复时也返回新副本；
          同时支持容量上限（超出丢弃最旧快照）与「保存后产生新分支截断重做」。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="draftCaretakerCode" title="draft-caretaker.ts（通用深拷贝快照 + 容量上限）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出（只看关键行）：</p>
        <div class="mb-4">
          <Code language="bash" :code="draftCaretakerOutput" title="📟 Output" />
        </div>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：<code class="bg-amber-100 px-1 rounded text-xs font-mono">structuredClone</code> 的能力边界</strong><br/>
            它支持对象、数组、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Map</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Set</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">Date</code>、<code class="bg-amber-100 px-1 rounded text-xs font-mono">RegExp</code>、循环引用；
            但<strong>不能克隆函数、Promise、DOM 节点、类实例的方法</strong>（会丢掉原型或直接抛错）。Vue 的 <code class="bg-amber-100 px-1 rounded text-xs font-mono">reactive</code> 对象本身是 Proxy，直接传进去可能抛 <code class="bg-amber-100 px-1 rounded text-xs font-mono">DataCloneError</code>，
            必须先取出纯数据。老浏览器/老 Node 环境也需要检查运行版本。
          </p>
        </aside>
        <aside class="bg-blue-50 border-l-4 border-blue-400 rounded-r-xl p-4">
          <p class="text-sm text-blue-800"><strong>💡 提示：</strong>如果状态对象非常大（例如编辑器里含几千个图元），与其每次保存整份深拷贝，不如：
            ① 只在「值得撤销的操作」后保存；② 使用不可变数据结构（每次修改产生新根对象，旧版本自然保留，共享未修改子树，省内存）；
            ③ 或改成命令模式存「操作 + 反向操作」的增量日志。备忘录模式负责的是「恢复能力」，实现手段可以按体积和频率替换。
          </p>
        </aside>
      </section>
      <!-- 8. 游戏与后端落地 -->
      <section id="sec-8" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">8</span>
          游戏与后端落地：检查点、Boss 重试与 Godot C#
        </h2>
        <p class="text-slate-600 mb-4 leading-relaxed">
          把镜头切到游戏：一个 <strong>GameSession</strong> 持有玩家当前状态，<strong>CheckpointCaretaker</strong> 保存若干检查点（带 id、原因、发生帧）。
          Boss 击败你时回滚到「进入 Boss 房前」的检查点；手动存档时还可以回滚到任意命名检查点。下面先给完整的 TypeScript 逻辑，再看 Go 后端与 Godot C# 版本。
        </p>
        <div class="mb-4">
          <Code language="ts" :code="gameCheckpointCode" title="game-checkpoint.ts（检查点 + 回滚逻辑）" />
        </div>
        <p class="text-slate-600 mb-2 leading-relaxed">预期输出：</p>
        <div class="mb-4">
          <Code language="bash" :code="gameCheckpointOutput" title="📟 Output" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">⚙️ Go 版本：可重试任务的检查点</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          Go 里用一个独立的结构体保存快照，Originator 的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Snapshot()</code> 负责复制 map 等引用类型；Caretaker 是一个切片。
          下面的示例模拟「三步任务执行到第 2 步失败后，从第 1 步的检查点重试」：
        </p>
        <div class="mb-4">
          <Code language="go" :code="goCheckpointCode" title="main.go（Go 检查点 / 重试）" />
        </div>
        <h3 class="text-md font-semibold text-slate-700 mb-2">🎮 Godot + C#：存档与 Boss 重试</h3>
        <p class="text-slate-600 mb-3 leading-relaxed text-sm">
          在 Godot 里不要把 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Node</code> 或场景树直接塞进快照，而是保存纯数据的 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">PlayerState</code>。
          恢复时先还原数据，再让场景里的角色/UI 按数据刷新。写完后记得 Build；C# 不构建的话跑的还是旧 DLL。
        </p>
        <div class="mb-4">
          <Code language="csharp" :code="godotCheckpointCode" title="CheckpointManager.cs（Godot 4 .NET）" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>恢复后要同步世界：</strong>把玩家位置改回去之后，物理体、相机、仇恨列表、UI 血条都要刷新；快照只负责「数据回到过去」，表现层需要主动刷新。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>Boss 重试用命名检查点：</strong>在进入 Boss 房时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">SaveCheckpoint("boss-room", ...)</code>，死亡时 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">Rollback("boss-room")</code>，比整局重开体验好得多。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>背包等集合要复制：</strong>C# 里直接用 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">state.Inventory</code> 引用会让「旧存档」跟着新拾取变化，必须 <code class="bg-slate-100 text-cyan-700 px-1 rounded text-xs font-mono">ToArray()</code> / 手动复制。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>与场景重置的差别：</strong>切关卡重建场景是「重来」，检查点是「带着部分进度回去」。两者要区分：改掉的门、已拾取道具等世界状态也要纳入快照或明确不恢复。</span></li>
        </ul>
        <aside class="bg-purple-50 border-l-4 border-purple-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-purple-800"><strong>🔗 前端类比：</strong><br/>
            Godot 的存档/读档可以类比前端应用的「表单草稿 + 本地持久化」：
            状态必须先<strong>序列化成纯 JSON 数据</strong>（不能存组件实例），再交给 localStorage/IndexedDB；
            读档时把数据写回 store，由组件响应式渲染。直接把 Vue 组件实例塞进 localStorage 会失败，同理 Godot 不能直接保存 Node 引用。
          </p>
        </aside>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>单个对象的状态交给备忘录模式，多个对象的整体存档则再加一层「存档协调者」：
            遍历存档清单收集各自快照并编号版本，恢复时按清单顺序反向重建（先恢复世界状态，再恢复玩家，最后刷新 UI），避免半恢复状态导致不一致。
          </p>
        </aside>
      </section>
      <!-- 9. 常见错误 -->
      <section id="sec-9" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">9</span>
          常见错误与反模式
        </h2>
        <ul class="space-y-3 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>浅拷贝当快照</strong>：<code class="bg-slate-100 px-1 rounded text-xs font-mono">{ ...state }</code> / <code class="bg-slate-100 px-1 rounded text-xs font-mono">Object.assign</code> 只复制顶层；嵌套对象、数组、Map 仍共享引用，后续修改把历史记录也改了。解决：<code class="bg-slate-100 px-1 rounded text-xs font-mono">structuredClone</code> 或显式深拷贝。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>Caretaker 偷看/拼装快照</strong>：在 Caretaker 里写 <code class="bg-slate-100 px-1 rounded text-xs font-mono">memento.content</code>、或者在外部直接 new 一个 Memento 修改字段——封装被破坏，Originator 以后改内部结构会牵一发而动全身。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>快照里放可变的共享对象或资源句柄</strong>：把 Vue reactive 代理、DOM 元素、Node、数据库连接放进 Memento；轻则克隆失败，重则恢复后两份状态互相污染。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>历史没有上限</strong>：用户连续编辑几小时、游戏运行多天，几百 MB 快照堆在内存里；要设置容量上限、必要时落盘或降级为增量日志。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>恢复不彻底</strong>：只恢复了部分字段，或者忘记同步派生状态（如「金币变了但 UI 没刷新」「位置回退但物理体还在原地」）。恢复应由 Originator 原子地完成，并触发一次刷新/校验。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>撤销分支处理不一致</strong>：编辑器 undo 后输入新内容却不清除 redo 指针之后的历史，导致 redo 跳到「从未发生」的状态；或游戏读档错误地截断了其它存档槽。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>用备忘录保存「不可恢复的副作用」</strong>：发出去的 HTTP 请求、扣除的支付、已触发的成就和外部状态，回滚内存状态并不能撤回它们。涉及副作用时应配合幂等键/事务/补偿逻辑。</span></li>
          <li class="flex items-start gap-2"><span class="text-red-500 mt-1">✗</span><span><strong>不做版本迁移</strong>：存档/快照结构升级后直接反序列化老数据，缺字段导致 undefined 或崩溃；应携带版本号并在读取时迁移。</span></li>
        </ul>
        <aside class="bg-amber-50 border-l-4 border-amber-400 rounded-r-xl p-4 mb-4">
          <p class="text-sm text-amber-800"><strong>⚠️ 注意：并发与性能的两个隐藏坑</strong><br/>
            1. <strong>并发写历史</strong>：Go 里多个 goroutine 同时 <code class="bg-amber-100 px-1 rounded text-xs font-mono">append</code> 快照需要 <code class="bg-amber-100 px-1 rounded text-xs font-mono">sync.Mutex</code>；前端异步回调里保存快照时，要确认拿到的是同一时刻的完整状态，而不是被中间状态撕裂的对象。<br/>
            2. <strong>频繁深拷贝大对象</strong>：在每帧或每次输入事件上保存全量快照会显著卡顿；按操作合并（debounce）、限制大小、改不可变结构共享子树，或改存增量命令。
          </p>
        </aside>
      </section>
      <!-- 10. 小结 -->
      <section id="sec-10" class="bg-white rounded-2xl shadow-md p-6 border border-slate-100">
        <h2 class="text-lg font-semibold text-slate-800 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 bg-cyan-100 text-cyan-700 rounded-lg flex items-center justify-center text-sm">10</span>
          小结
        </h2>
        <div class="mb-4">
          <Code language="text" :code="summaryCard" title="📋 一页纸速查" :hiddenToolbar="true" />
        </div>
        <ul class="space-y-2 text-slate-600 mb-4">
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>一句话</strong>：Originator 自己拍快照（Memento）、自己读快照；Caretaker 只负责保管和调度历史；外部世界看不到快照内部字段。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三件套</strong>：Memento 只读数据、Caretaker 存而不读、Originator 创建与恢复；快照必须与活对象隔离（深拷贝/不可变）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三处落地</strong>：前端 = 编辑器 Undo/Redo、表单草稿；后端 Go = 任务检查点、配置回滚（配合 context/锁）；游戏 = 存档槽、关卡检查点、Boss 重试（Godot C# 存纯数据，恢复后刷新节点）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>两个关键决定</strong>：① 全量快照还是增量/不可变共享；② 历史容量与分支策略（编辑器截断重做，游戏存档保留多槽）。</span></li>
          <li class="flex items-start gap-2"><span class="text-cyan-500 mt-1">▸</span><span><strong>三条红线</strong>：不浅拷贝嵌套对象；不让 Caretaker 读快照字段；不指望回滚撤回外部副作用。</span></li>
        </ul>
        <p class="text-slate-600 mb-4 leading-relaxed">
          下一篇进入创建型模式里的<Link :route="'Prototype'" text="原型模式 Prototype" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! inline! hover:text-cyan-700!" />——
          你会发现「生成快照」本身就可以通过克隆来实现，而克隆又牵出浅拷贝与深拷贝这个经典陷阱。
        </p>
        <aside class="bg-emerald-50 border-l-4 border-emerald-400 rounded-r-xl p-4">
          <p class="text-sm text-emerald-800"><strong>✅ 最佳实践：</strong>先在项目里找一处「想撤销/想读档」的真实需求，按 <strong>Originator.save/restore → Memento 纯数据 → Caretaker 列表</strong> 三步拆开写，
            再补上深拷贝、容量上限与恢复后的 UI 刷新。写完后用「污染测试」确保历史不会被后续修改影响——这篇文档就真正落地了。
          </p>
        </aside>
      </section>
    </main>
    <!-- 底部导航 -->
    <footer class="max-w-4xl mx-auto px-6 py-8">
      <nav class="flex justify-between items-center pt-4 border-t border-slate-200">
        <Link :route="'Flyweight'" text="← 上一节：享元模式" animation="none" size="small" class="p-0! text-slate-500! font-normal! bg-transparent! border-none! hover:text-cyan-600!" />
        <Link :route="'Prototype'" text="下一节：原型模式 →" animation="none" size="small" class="p-0! text-cyan-600! font-normal! bg-transparent! border-none! hover:text-cyan-700!" />
      </nav>
    </footer>
  </div>
</template>
<script setup lang="ts">
import { Code, Nav, Link } from 'components'
import { ref, reactive, computed, onUnmounted } from 'vue'
const navList = [
  { id: 'sec-1', name: '概念与解决的问题' },
  { id: 'sec-2', name: '结构与角色' },
  { id: 'sec-3', name: '详细适用场景' },
  { id: 'sec-4', name: '动画一：保存与撤销' },
  { id: 'sec-5', name: '动画二：多检查点回滚' },
  { id: 'sec-6', name: '实现：编辑器撤销重做' },
  { id: 'sec-7', name: '进阶：深拷贝与容量' },
  { id: 'sec-8', name: '游戏与后端落地' },
  { id: 'sec-9', name: '常见错误' },
  { id: 'sec-10', name: '小结' },
]
/* ============================ 动画一：编辑 → 保存 → 撤销 ============================ */
type EditorSnapshot = { text: string; coins: number; pos: string }
type EditorMemento = { seq: number; time: string; data: EditorSnapshot }
function makeTimers() {
  const list: ReturnType<typeof setTimeout>[] = []
  return {
    later(fn: () => void, ms: number) {
      const id = setTimeout(() => {
        const i = list.indexOf(id)
        if (i >= 0) list.splice(i, 1)
        fn()
      }, ms)
      list.push(id)
    },
    clear() {
      list.forEach((id) => clearTimeout(id))
      list.length = 0
    },
  }
}
const memTimer = makeTimers()
const verTimer = makeTimers()
const memPresets: EditorSnapshot[] = [
  { text: '任务：击败史莱姆', coins: 120, pos: '村庄 (2,3)' },
  { text: '任务：击败史莱姆王', coins: 95, pos: '森林 (8,4)' },
  { text: '任务：击败史莱姆王（已完成）', coins: 150, pos: '洞穴 (12,9)' },
  { text: '任务：返回村庄交付', coins: 80, pos: '村庄 (2,3)' },
]
const memState = reactive<EditorSnapshot>({ ...memPresets[0] })
const memSnapshots = ref<EditorMemento[]>([])
const memPointer = ref(-1)
const memSeq = ref(0)
const memStep = ref(0)
const memStatus = ref('初始状态：尚未保存任何快照')
const memChanged = ref<string[]>([])
const memRestoring = ref(false)
const memDirty = ref(false)
const memFlying = ref<EditorMemento | null>(null)
const memFlyOut = ref(false)
const memPlaying = ref(false)
let memCoinTimer: ReturnType<typeof setInterval> | null = null
function memStopCoinTween() {
  if (memCoinTimer) { clearInterval(memCoinTimer); memCoinTimer = null }
}
function memLabel(field: string): string {
  return ({ text: '文本', coins: '金币', pos: '位置' } as Record<string, string>)[field] || field
}
function memTweenCoins(target: number) {
  memStopCoinTween()
  const from = memState.coins
  if (from === target) return
  let step = 0
  memCoinTimer = setInterval(() => {
    step += 1
    memState.coins = Math.round(from + (target - from) * (step / 10))
    if (step >= 10) { memState.coins = target; memStopCoinTween() }
  }, 50)
}
function memModify() {
  memStep.value = (memStep.value + 1) % memPresets.length
  const p = memPresets[memStep.value]
  memState.text = p.text
  memState.coins = p.coins
  memState.pos = p.pos
  memDirty.value = true
  memRestoring.value = false
  memChanged.value = ['text', 'coins', 'pos']
  memStatus.value = 'Originator 状态已修改：' + p.text
  memTimer.later(() => { memChanged.value = [] }, 900)
}
function memSave() {
  if (memPointer.value < memSnapshots.value.length - 1) memSnapshots.value.splice(memPointer.value + 1)
  memSeq.value += 1
  const m: EditorMemento = {
    seq: memSeq.value,
    time: new Date().toLocaleTimeString('zh-CN', { hour12: false }),
    data: { ...memState },
  }
  memSnapshots.value.push(m)
  memPointer.value = memSnapshots.value.length - 1
  memDirty.value = false
  memChanged.value = []
  memStatus.value = '已保存快照 #' + m.seq
  memFlying.value = m
  memFlyOut.value = false
  memTimer.later(() => { memFlyOut.value = true }, 30)
  memTimer.later(() => { memFlying.value = null; memFlyOut.value = false }, 800)
}
function memApplySnapshot(m: EditorMemento) {
  const diffs: string[] = []
  if (memState.text !== m.data.text) diffs.push('text')
  if (memState.coins !== m.data.coins) diffs.push('coins')
  if (memState.pos !== m.data.pos) diffs.push('pos')
  memChanged.value = [...diffs]
  memRestoring.value = true
  memState.text = m.data.text
  memState.pos = m.data.pos
  memTweenCoins(m.data.coins)
  const diffText = diffs.length > 0 ? '差异：' + diffs.map(memLabel).join('、') : '状态一致'
  memStatus.value = '已恢复到快照 #' + m.seq + '（' + diffText + '）'
  memTimer.later(() => { memRestoring.value = false }, 1000)
  memTimer.later(() => { memChanged.value = [] }, 1600)
}
function memRestorePrev() {
  if (memSnapshots.value.length === 0) { memStatus.value = '没有可恢复的快照，请先保存'; return }
  let target = memPointer.value < 0 ? 0 : memPointer.value
  if (!memDirty.value && target > 0) target -= 1
  memPointer.value = target
  memDirty.value = false
  memApplySnapshot(memSnapshots.value[target])
}
function memReset() {
  memTimer.clear()
  memStopCoinTween()
  Object.assign(memState, memPresets[0])
  memSnapshots.value = []
  memPointer.value = -1
  memSeq.value = 0
  memStep.value = 0
  memStatus.value = '已重置：尚无快照'
  memChanged.value = []
  memRestoring.value = false
  memDirty.value = false
  memFlying.value = null
  memFlyOut.value = false
  memPlaying.value = false
}
function memPlay() {
  memReset()
  memPlaying.value = true
  memStatus.value = '自动演示：修改 → 保存 → 修改 → 保存 → 修改 → 恢复'
  memTimer.later(() => memModify(), 350)
  memTimer.later(() => memSave(), 1500)
  memTimer.later(() => memModify(), 2600)
  memTimer.later(() => memSave(), 3700)
  memTimer.later(() => memModify(), 4800)
  memTimer.later(() => { memRestorePrev(); memPlaying.value = false }, 5900)
}
/* ============================ 动画二：多检查点版本回滚 ============================ */
type CheckpointState = { scene: string; hp: number; coins: number; potions: number }
type CheckpointVersion = { label: string; time: string; state: CheckpointState }
const verSeed: CheckpointVersion[] = [
  { label: 'v1', time: '09:00', state: { scene: '村庄', hp: 100, coins: 50, potions: 3 } },
  { label: 'v2', time: '09:20', state: { scene: '森林', hp: 72, coins: 95, potions: 2 } },
  { label: 'v3', time: '09:45', state: { scene: 'Boss 房间', hp: 35, coins: 220, potions: 1 } },
]
const verVersions = ref<CheckpointVersion[]>(verSeed.map((v) => ({ ...v, state: { ...v.state } })))
const verPointer = ref(2)
const verOrigin = reactive<CheckpointState>({ ...verSeed[2].state })
const verStatus = ref('当前位于 v3（Boss 房间），可回滚到任意历史版本')
const verChanged = ref<string[]>([])
const verFlashing = ref(false)
const verPlaying = ref(false)
const verNextSeq = ref(4)
const verFieldLabels: Record<string, string> = { scene: '场景', hp: '生命', coins: '金币', potions: '药水' }
const verPointerLeft = computed(() => {
  const n = verVersions.value.length
  return n === 0 ? '0%' : ((verPointer.value + 0.5) / n) * 100 + '%'
})
function verRollback(index: number) {
  if (index < 0 || index >= verVersions.value.length) return
  const target = verVersions.value[index]
  const diffs: string[] = []
  if (verOrigin.scene !== target.state.scene) diffs.push('scene')
  if (verOrigin.hp !== target.state.hp) diffs.push('hp')
  if (verOrigin.coins !== target.state.coins) diffs.push('coins')
  if (verOrigin.potions !== target.state.potions) diffs.push('potions')
  verPointer.value = index
  Object.assign(verOrigin, target.state)
  verChanged.value = diffs
  verFlashing.value = true
  const diffText = diffs.length > 0 ? diffs.map((f) => verFieldLabels[f] || f).join('、') : '无差异'
  verStatus.value = '已回滚到 ' + target.label + '（' + target.state.scene + '）· 变化：' + diffText
  verTimer.later(() => { verFlashing.value = false }, 900)
  verTimer.later(() => { verChanged.value = [] }, 1200)
}
function verSave() {
  const label = 'v' + verNextSeq.value
  verNextSeq.value += 1
  const snapshot: CheckpointVersion = {
    label,
    time: new Date().toLocaleTimeString('zh-CN', { hour12: false }).slice(0, 5),
    state: { ...verOrigin },
  }
  verVersions.value.push(snapshot)
  verPointer.value = verVersions.value.length - 1
  verChanged.value = []
  verStatus.value = '已保存新版本 ' + label + '（' + snapshot.state.scene + '）· 共 ' + verVersions.value.length + ' 个版本'
}
function verPrev() {
  if (verPointer.value <= 0) { verStatus.value = '已经是最早版本，无法继续回退'; return }
  verRollback(verPointer.value - 1)
}
function verNext() {
  if (verPointer.value >= verVersions.value.length - 1) { verStatus.value = '已经是最新版本'; return }
  verRollback(verPointer.value + 1)
}
function verReset(silent = false) {
  verTimer.clear()
  verVersions.value = verSeed.map((v) => ({ ...v, state: { ...v.state } }))
  verPointer.value = 2
  Object.assign(verOrigin, verSeed[2].state)
  verChanged.value = []
  verFlashing.value = false
  verPlaying.value = false
  verNextSeq.value = 4
  if (!silent) verStatus.value = '已重置为 v1/v2/v3，当前位于 v3'
}
function verPlay() {
  verReset(true)
  verPlaying.value = true
  verStatus.value = '自动演示：回滚 v1 → 前进 v2 → 保存 v4 → 回到 v2'
  verTimer.later(() => verRollback(0), 500)
  verTimer.later(() => verRollback(1), 1600)
  verTimer.later(() => verRollback(2), 2700)
  verTimer.later(() => {
    Object.assign(verOrigin, { scene: 'Boss 房间（Boss 已击败）', hp: 58, coins: 320, potions: 0 })
    verSave()
  }, 3700)
  verTimer.later(() => verRollback(1), 4800)
  verTimer.later(() => { verPlaying.value = false }, 5600)
}
onUnmounted(() => {
  memTimer.clear()
  memStopCoinTween()
  verTimer.clear()
})
/* ============================ 静态代码示例 ============================ */
const conceptDiagram = `            传统做法：封装被破坏
  ┌─────────────┐   读/写私有字段   ┌─────────────┐
  │  Editor     │ <─────────────── │  History    │
  │  private    │                  │  知道内部结构 │
  └─────────────┘                  └─────────────┘

            备忘录模式：封装被保护
  ┌─────────────┐  save() → 不可变快照 ┌─────────────┐
  │ Originator  │ ──────────────────→ │  Caretaker  │
  │  自己存/读   │ ←────────────────── │  只保管列表  │
  └─────────────┘  restore(memento)   └─────────────┘
        ▲                                   │
        │ 外部只看到「不透明的盒子」          │ 不读取内部字段
        └───────────── 封装边界 ──────────────┘`

const editorUndoRedoCode = `type EditorState = { content: string; cursor: number }

// Memento：只读快照（对 Caretaker 不透明）
interface Memento<T> {
  readonly createdAt: number
  readonly state: T
}

// Originator：自己保存/恢复状态
class TextEditor {
  private content = ''
  private cursor = 0

  type(text: string): void {
    this.content = this.content.slice(0, this.cursor) + text + this.content.slice(this.cursor)
    this.cursor += text.length
  }

  save(): Memento<EditorState> {
    return { createdAt: Date.now(), state: { content: this.content, cursor: this.cursor } }
  }

  restore(memento: Memento<EditorState>): void {
    this.content = memento.state.content
    this.cursor = memento.state.cursor
  }

  toString(): string {
    return 'content=' + JSON.stringify(this.content) + ', cursor=' + this.cursor
  }
}

// Caretaker：只保管快照与移动指针
class History<T> {
  private stack: Memento<T>[] = []
  private pointer = -1

  push(memento: Memento<T>): void {
    this.stack = this.stack.slice(0, this.pointer + 1) // 丢弃重做分支
    this.stack.push(memento)
    this.pointer = this.stack.length - 1
  }

  undo(): Memento<T> | null {
    if (this.pointer <= 0) return null
    this.pointer -= 1
    return this.stack[this.pointer]
  }

  redo(): Memento<T> | null {
    if (this.pointer >= this.stack.length - 1) return null
    this.pointer += 1
    return this.stack[this.pointer]
  }
}

const editor = new TextEditor()
const history = new History<EditorState>()
editor.type('备忘录模式')
history.push(editor.save())
editor.type('：保存对象状态')
history.push(editor.save())
editor.type('，随时回滚')

const undone = history.undo()
if (undone) editor.restore(undone)
console.log(editor.toString())

const redone = history.redo()
if (redone) editor.restore(redone)
console.log(editor.toString())`

const editorUndoRedoOutput = `content="备忘录模式：保存对象状态", cursor=12
content="备忘录模式：保存对象状态，随时回滚", cursor=17`

const draftCaretakerCode = `type FormDraft = { title: string; tags: string[]; address: { city: string; street: string } }

// 通用 Caretaker：深拷贝 + 容量上限 + 分支截断
class DraftCaretaker<T> {
  private snapshots: { id: number; data: T }[] = []
  private pointer = -1
  private nextId = 1

  constructor(private readonly maxSize: number = 20) {}

  save(data: T): number {
    this.snapshots = this.snapshots.slice(0, this.pointer + 1)
    this.snapshots.push({ id: this.nextId++, data: structuredClone(data) })
    if (this.snapshots.length > this.maxSize) this.snapshots.shift()
    this.pointer = this.snapshots.length - 1
    return this.snapshots[this.pointer].id
  }

  restoreLatest(): T | null {
    if (this.pointer < 0) return null
    return structuredClone(this.snapshots[this.pointer].data) // 返回副本
  }
}

const form: FormDraft = { title: '新游戏设定', tags: ['roguelike'], address: { city: '上海', street: '南京路' } }
const drafts = new DraftCaretaker<FormDraft>(3)
const id1 = drafts.save(form)

form.title = '新游戏设定 v2'
form.tags.push('像素风')
form.address.city = '杭州'
const id2 = drafts.save(form)

form.tags.push('多人联机')
form.address.street = '西湖路'

const restored = drafts.restoreLatest()
if (restored) Object.assign(form, restored)

console.log('saved ids:', id1, id2)
console.log('title:', form.title, '| tags:', form.tags.join(','))
console.log('city:', form.address.city, '| independent:', form.address !== restored?.address)`

const draftCaretakerOutput = `saved ids: 1 2
title: 新游戏设定 v2 | tags: roguelike,像素风
city: 杭州 | independent: true`

const gameCheckpointCode = `type GameState = { chapter: number; hp: number; coins: number; inventory: string[]; position: { x: number; y: number } }
type Checkpoint = { readonly id: string; readonly reason: string; readonly tick: number; readonly state: GameState }

// Originator：持有当前状态，负责创建 / 恢复检查点
class GameSession {
  state: GameState = { chapter: 1, hp: 100, coins: 0, inventory: ['木剑'], position: { x: 0, y: 0 } }

  createCheckpoint(id: string, reason: string, tick: number): Checkpoint {
    return { id, reason, tick, state: structuredClone(this.state) }
  }

  restoreCheckpoint(cp: Checkpoint): void {
    this.state = structuredClone(cp.state)
  }

  hit(damage: number): void {
    this.state.hp = Math.max(0, this.state.hp - damage)
  }
}

// Caretaker：按 id 保存检查点，带容量上限
class CheckpointCaretaker {
  private checkpoints: Checkpoint[] = []
  constructor(private readonly maxCheckpoints: number = 5) {}

  add(cp: Checkpoint): void {
    this.checkpoints.push(cp)
    if (this.checkpoints.length > this.maxCheckpoints) this.checkpoints.shift()
  }

  find(id: string): Checkpoint | null {
    return this.checkpoints.find((item) => item.id === id) ?? null
  }

  get list(): ReadonlyArray<Checkpoint> { return this.checkpoints }
}

const session = new GameSession()
const caretaker = new CheckpointCaretaker(3)

session.state.coins = 50
session.state.inventory.push('铁剑')
session.state.position = { x: 12, y: 4 }
caretaker.add(session.createCheckpoint('village', '离开村庄', 60))

session.state.chapter = 2
session.state.position = { x: 80, y: 40 }
session.state.inventory.push('药水')
session.hit(65)
caretaker.add(session.createCheckpoint('boss-door', '进入 Boss 房前', 120))

session.state.hp = 0
console.log('before retry:', session.state.hp, 'position:', session.state.position.x)

const target = caretaker.find('boss-door')
if (target) session.restoreCheckpoint(target)

console.log('after retry:', session.state.hp, 'coins:', session.state.coins)
console.log('inventory:', session.state.inventory.join(','))
console.log('checkpoints kept:', caretaker.list.map((c) => c.id).join(','))`

const gameCheckpointOutput = `before retry: 0 position: 80
after retry: 35 coins: 50
inventory: 木剑,铁剑,药水
checkpoints kept: village,boss-door`

const goCheckpointCode = `package main

import "fmt"

type Snapshot struct {
	step     int
	progress int
	done     []string
}

type Worker struct {
	step     int
	progress int
	done     []string
}

// 快照必须复制 slice，否则与活对象共享底层数组
func (w *Worker) Save() Snapshot {
	return Snapshot{w.step, w.progress, append([]string(nil), w.done...)}
}

func (w *Worker) Restore(s Snapshot) {
	w.step, w.progress = s.step, s.progress
	w.done = append([]string(nil), s.done...)
}

func main() {
	w := &Worker{}
	history := []Snapshot{}

	w.step, w.progress = 2, 50
	w.done = []string{"fetch", "parse"}
	history = append(history, w.Save()) // 保存检查点
	fmt.Println("checkpoint:", w.step, w.progress, len(w.done))

	w.progress += 10
	w.done = append(w.done, "partial-write") // 模拟第 3 步失败
	fmt.Println("failed:", w.step, w.progress, len(w.done))

	w.Restore(history[len(history)-1]) // 回滚到最近检查点
	fmt.Println("restored:", w.step, w.progress, len(w.done))

	w.step, w.progress = 3, 75
	w.done = append(w.done, "write")
	fmt.Println("finished:", w.step, w.progress, len(w.done))
}`

const godotCheckpointCode = `using Godot;
using System.Collections.Generic;
using System.Linq;

public partial class CheckpointManager : Node
{
    // 纯数据状态：不持有 Node / 场景引用
    public record PlayerState(int Hp, int Coins, Vector2 Position, string[] Inventory);
    public record Checkpoint(string Id, string Reason, PlayerState State);

    private readonly List<Checkpoint> _checkpoints = new();
    [Export] public int MaxCheckpoints { get; set; } = 3;

    public void SaveCheckpoint(string id, string reason, PlayerState state)
    {
        // 必须复制数组，否则旧快照会被后续拾取污染
        var copy = state with { Inventory = state.Inventory.ToArray() };
        _checkpoints.Add(new Checkpoint(id, reason, copy));
        if (_checkpoints.Count > MaxCheckpoints) _checkpoints.RemoveAt(0);
        GD.Print("Checkpoint saved: " + id + " HP=" + copy.Hp);
    }

    public bool TryRollback(string id, out PlayerState restored)
    {
        var cp = _checkpoints.FirstOrDefault(c => c.Id == id);
        if (cp == null) { restored = null; return false; }
        restored = cp.State with { Inventory = cp.State.Inventory.ToArray() };
        return true;
    }
}

// 使用：进入 Boss 房前存档，倒下后回滚并刷新玩家/UI
// manager.SaveCheckpoint("boss-door", "before boss", new PlayerState(100, 50, pos, new[] { "木剑" }));
// if (manager.TryRollback("boss-door", out var s)) { player.ApplyState(s); hud.Refresh(s); }`

const summaryCard = `┌──────────────── 备忘录模式速查 ────────────────┐
│ 目的：不破坏封装地保存 / 恢复对象内部状态                    │
│ 三角色：Originator（自存自读）→ Memento（只读快照）→         │
│         Caretaker（只存不读、管指针与容量）                  │
│ 关键：快照必须与活对象隔离（深拷贝 / 不可变数据）             │
│ 前端：编辑器 Undo/Redo、表单草稿、状态时间旅行               │
│ 后端·Go：任务检查点、配置回滚、Saga 中间状态（注意锁与拷贝）  │
│ 游戏·Godot C#：存档槽、关卡检查点、Boss 重试（存纯数据）     │
│ 易错：浅拷贝污染历史 / Caretaker 读快照 / 无限历史 /         │
│       恢复后忘同步 UI 与物理体 / 指望回滚撤回外部副作用        │
└──────────────────────────────────────────────┘`
</script>
